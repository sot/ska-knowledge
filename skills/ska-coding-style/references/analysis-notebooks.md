# Analysis notebook conventions

## What it's for

The shape of a `sot/skanb`-style exploratory notebook, and a worked before/after showing
what changes when generic Python is rewritten in team style.

## Links

- `sot/skanb` — the team's analysis notebook repo, the source for everything here.
- Conventions distilled in [../SKILL.md](../SKILL.md).

## Cell order at the top

1. **A markdown cell** describing the notebook: what it investigates and a summary of
   what it found.
2. **`%connect_info`** as the first code cell, on its own.
3. **The imports cell** ([below](#the-imports-cell)).

## The `%connect_info` cell

When Claude creates a notebook, the first code cell (normally the second cell, right
after the description) is just:

```python
%connect_info
```

Its output names the running kernel's connection file. With that file, Claude can run
code in the user's live kernel (see [Live kernel](#live-kernel-re-running-cells-without-the-whole-notebook)).

When Claude edits an existing notebook that has no `%connect_info` cell, it **asks the
user once per notebook** whether to add one before the first code cell. If the user says
no, Claude does not ask again and checks its work by running code outside the kernel.

## The imports cell

Every notebook's imports look the same: grouped stdlib → third-party → Ska, then the
style, then the magic.

```python
# Standard library imports
import functools
from pathlib import Path

# Third-party imports
import astropy.table as apt
import astropy.units as u
import kadi.commands as kc
from kadi import events
import matplotlib.pyplot as plt
import matplotlib.style
import numpy as np

# Ska/Chandra imports
from cheta import fetch_eng
from cxotime import CxoTime
from ska_matplotlib import plot_cxctime

matplotlib.style.use("bmh")

%matplotlib inline
```

When working against a dev checkout rather than the installed package, that goes first:

```python
sys.path.insert(0, (Path.home() / "git" / "chandra_aca").as_posix())
```

## Notebook-only conventions

These are notebook habits, not things to carry into a package:

- **Trailing semicolon** on the last plotting call of a cell, to suppress the repr:
  `plt.hist(earth_viols4["duration"], bins=50);`
- **A bare table or `tbl.info` as the last line** of a cell is the display idiom — not
  `print(tbl)`. `tbl.pprint_all()` when the default truncation gets in the way.
- `plt.rcParams["figure.dpi"] = 72` and `["savefig.dpi"] = 72` in notebooks that produce
  many figures.
- Successive cells reassigning the same name (`att_err = att_err[...]`) is normal and fine
  here; it is not fine in a module.

## Live kernel: re-running cells without the whole notebook

Analysis notebooks are slow to re-run from the top: cheta fetches, kadi commands and
mica archive reads all take time. In the user's kernel those results are already loaded.
So when a `%connect_info` cell is present, Claude runs only the cell it changed in that
kernel. This matters most for plot tweaks such as an axis scale, a marker line or a
legend: these need only the plotting code, run on variables that already exist.

### Finding the kernel

Read the `%connect_info` cell's saved output from the `.ipynb`. It contains a line like
`jupyter <app> --existing kernel-v39a7....json`. That file name is the connection file,
found in `jupyter --runtime-dir`. The output is in the file only after the user has run
the cell and saved the notebook. If it is not there, ask the user to do that.

After connecting, confirm it is the right kernel by printing a variable the notebook
defines, for example `print(time0, obsid)`. The runtime directory holds connection files
for many old kernels, so never just pick the newest one.

### Running code in it

```python
"""Run the code in file argv[1] in a live kernel. Print text output, save PNGs to argv[2]."""
import base64
import sys
from pathlib import Path

from jupyter_client import BlockingKernelClient, find_connection_file

CONNECTION_FILE = "kernel-v39a7....json"  # From the %connect_info output

out_dir = Path(sys.argv[2])
kc = BlockingKernelClient()
kc.load_connection_file(find_connection_file(CONNECTION_FILE))
kc.start_channels()
msg_id = kc.execute(Path(sys.argv[1]).read_text())
n_png = 0
while True:
    msg = kc.get_iopub_msg(timeout=300)
    if msg["parent_header"].get("msg_id") != msg_id:
        continue
    msg_type, content = msg["msg_type"], msg["content"]
    if msg_type == "stream":
        print(content["text"], end="")
    elif msg_type in ("execute_result", "display_data"):
        if "image/png" in content["data"]:
            path = out_dir / f"kernel_out_{n_png}.png"
            path.write_bytes(base64.b64decode(content["data"]["image/png"]))
            print(f"[saved {path}]")
            n_png += 1
        else:
            print(content["data"].get("text/plain", ""))
    elif msg_type == "error":
        print("\n".join(content["traceback"]))
    elif msg_type == "status" and content["execution_state"] == "idle":
        break
kc.stop_channels()
```

Keep this script in the session scratchpad, not in the user's project. Write the code to
run to a file and pass that file's path. Then open the saved PNG and look at the plot
before telling the user it works.

### Workflow for changing a cell

1. Read the notebook file again first. The user may have edited or saved it since Claude
   last looked.
2. Try the change in the kernel. For a plot change, run just the plotting lines on the
   existing variables and look at the PNG. Adjust until it is right.
3. Write the final cell source into the notebook with the notebook editing tool.
4. Run that exact final cell source in the kernel, so the kernel's variables match what
   the notebook now says.
5. Tell the user to re-run the cell to see the result. Output from Claude's kernel
   connection goes only to Claude: the cell's displayed output does not change.

### Gotchas

- **The editor can overwrite Claude's edits to the file.** If the notebook is open in
  VS Code or Jupyter and the user saves it, the editor writes its in-memory copy and drops
  changes Claude made on disk. Re-read the file before every edit, and after each edit
  check that earlier changes are still there.
- **A kernel restart makes a new connection file.** If connecting fails or the variables
  are missing, ask the user to re-run `%connect_info` and save.
- **Code run in the kernel changes the user's state.** Running only the plotting lines is
  harmless. Do not run cells that overwrite inputs the user set by hand, or that take a
  long time, without saying so first.

## Worked example: generic Python → team style

A script plotting `AOACMAG5` for a day, shading non-tracking intervals. Both versions run
and produce the same numbers; only the second reads like team code.

**Before** — nothing here is *wrong*, and that is the point:

```python
import matplotlib
matplotlib.use('Agg')
import matplotlib.pyplot as plt
import numpy as np
from cheta import fetch
from cxotime import CxoTime

start, stop = '2026:001:00:00:00', '2026:002:00:00:00'
dat = fetch.MSIDset(['aoacmag5', 'aoacfct5', 'cobsrqid'], start, stop)
mag, fct = dat['aoacmag5'], dat['aoacfct5']

# cheta string vals carry trailing spaces
func = np.char.strip(fct.vals)
t = CxoTime(mag.times).datetime64
trak = np.interp(mag.times, fct.times, (func == 'TRAK').astype(float)) > 0.5

fig, ax = plt.subplots(figsize=(12, 5))
edges = np.flatnonzero(np.diff(trak.astype(int))) + 1
for i0, i1 in zip(np.r_[0, edges], np.r_[edges, len(trak)]):
    if not trak[i0]:
        ax.axvspan(t[i0], t[i1 - 1], color='0.85', lw=0, zorder=0)
ax.plot(t[trak], mag.vals[trak], '.', ms=2, color='C0', zorder=3)
```

Six separate tells:

| Before | After | Why |
|---|---|---|
| `CxoTime(...).datetime64` + `ax.plot` | `plot_cxctime(times, vals, ".", ax=ax)` | the big one — time axes always go through `plot_cxctime` |
| `np.char.strip(fct.vals)` | `fct.vals != "TRAK"` | string MSIDs are not space-padded; the comment was simply wrong |
| hand-rolled `np.diff` / `flatnonzero` edge finding | `logical_intervals(times, bools)` | this exists precisely for this, and returns tstart/tstop/duration |
| `np.interp` to align the flag onto mag samples | `np.searchsorted` on interval edges | interp on a boolean cast to float is fragile at the transitions |
| `fetch.MSIDset` | `fetch.Msid` per MSID | `Msid` filters bad samples; `MSID` does not |
| single quotes, `matplotlib.use('Agg')`, no style | double quotes, `matplotlib.style.use("bmh")` | ruff formatting and the house plot style |

**After** — the core of it:

```python
matplotlib.style.use("bmh")

START = "2026:001"
STOP = "2026:002"
SLOT = 5


def get_tracking_mask(times, not_trak):
    """Bool mask of ``times`` samples outside the ``not_trak`` intervals."""
    ok = np.ones(len(times), dtype=bool)
    for interval in not_trak:
        i0, i1 = np.searchsorted(times, [interval["tstart"], interval["tstop"]])
        ok[i0:i1] = False
    return ok


mag = fetch.Msid(f"aoacmag{SLOT}", START, STOP)
fct = fetch.Msid(f"aoacfct{SLOT}", START, STOP)

not_trak = logical_intervals(fct.times, fct.vals != "TRAK")
ok = get_tracking_mask(mag.times, not_trak)

_, ax = plt.subplots(figsize=(12, 5))
for interval in not_trak:
    x0, x1 = cxctime2plotdate([interval["tstart"], interval["tstop"]])
    ax.axvspan(x0, x1, color="0.85", lw=0, zorder=0)

plot_cxctime(mag.times[ok], mag.vals[ok], ".", ms=2, color="C0", ax=ax, zorder=3)
```

Note `not_trak` is computed **once** and passed in, rather than recomputed inside the
helper — the DRY check from [self-code-review.md](self-code-review.md) applied to an
expression, not a block.

## Gotchas

- **`ax.axvspan` / `ax.axvline` on a `plot_cxctime` axis need plot-date x values.**
  `plot_cxctime` puts matplotlib date numbers on the axis (days since the 1970 epoch,
  so ~19500 for a recent date), not CXC seconds (~8e8). Passing raw `times` to a span or
  line puts it millions of days off-scale — the span vanishes rather than erroring, and
  date formatting can raise `OverflowError`. Convert with
  `ska_matplotlib.cxctime2plotdate`.
- `plot_cxctime`'s third positional argument is `fmt`, so `plot_cxctime(x, y, ".", ax=ax)`
  works but `plot_cxctime(x, y, ax, ".")` does not.

## Related

- [../SKILL.md](../SKILL.md) — the conventions themselves.
- [self-code-review.md](self-code-review.md) — the pre-review checklist.

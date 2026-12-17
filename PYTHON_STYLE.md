# Python Style Guide — Yu Gao (WHOI, adapted from Tom Farrar)

Follow these conventions when writing or editing Python code in this codebase.

---

## Creating new scripts

Write analysis scripts for interactive use in VS Code. Use the existing
workflow as the template; do not copy boilerplate that conflicts with the
rules below. Resolve paths from `__file__` or project configuration instead of
changing the working directory as a side effect.

## Script structure

Scripts run in VS Code's interactive window using `# %%` cell separators.
Keep setup and user-tunable settings near the top, then organize the workflow
into descriptive cells. A typical preamble is:

```python
# %% Imports
import numpy as np
import xarray as xr
import pandas as pd
import matplotlib.pyplot as plt
import datetime as dt
import os
import sys
from pathlib import Path

# %% Paths and configuration
REPO_ROOT = Path(__file__).resolve().parents[2]
FIG_DIR = REPO_ROOT / 'img' / 'PROJECT'
FIG_DIR.mkdir(parents=True, exist_ok=True)
savefig = True

# %% Matplotlib configuration
get_ipython_function = globals().get('get_ipython')
ip = get_ipython_function() if get_ipython_function is not None else None
if ip is not None:
    ip.run_line_magic('matplotlib', 'widget')

plt.rcParams['figure.figsize'] = (5, 4)
plt.rcParams['figure.dpi'] = 100
plt.rcParams['savefig.dpi'] = 400
```

- Use `# %%` for all cell separators — never `# In[N]:`
- Label cells descriptively: `# %% Load data`, `# %% Plot results`
- A useful order is imports, paths/configuration, plotting setup, data loading,
  analysis, then plots and outputs.
- Do not require command-line flags for VS Code Run Python File. Preserve CLI
  support when the workflow already has it.
- Do not wrap an interactive workflow in `main()` or an
  `if __name__ == '__main__'` guard; keep the run sequence in cells.
- Put paths, year ranges, domains, and other user-tunable settings near the top.
- Set save flags explicitly and preserve the workflow's existing output
  behavior. Production workflows that generate deliverables should default to
  saving.
- For scripts with multiple output types, use separate flags:
  ```python
  save_netcdf = True
  save_plots = True
  ```

---

## Imports

Always use these standard aliases:

```python
import numpy as np
import xarray as xr
import pandas as pd
import matplotlib.pyplot as plt
import datetime as dt
import gsw
from pathlib import Path
from glob import glob
import tqdm
```

For Tom_tools:
```python
sys.path.insert(0, str(Path.home() / 'Python/Tom_tools'))
import Tom_tools_v1 as tt
```

- Import only what the script uses; no wildcard imports (`from x import *`)
- No blank-line separation between stdlib and third-party imports
- Avoid small one-off helpers and orchestration wrappers when a readable cell
  can do the work directly. Keep useful domain-specific functions when they
  clarify or reuse substantial logic; put shared helpers in `src/util.py` or a
  focused domain core module.
- Use standard package aliases shown above when those packages are needed; do
  not add unused boilerplate imports.

---

## Path management

Use `pathlib.Path` for path operations:

```python
repo_root = Path(__file__).resolve().parents[2]
data_dir = repo_root / 'data' / 'external' / 'PROJECT'
fig_dir = repo_root / 'img' / 'PROJECT'
fig_dir.mkdir(parents=True, exist_ok=True)
```

- Never hardcode machine-specific absolute paths in Python scripts.
- Use project-relative defaults for repository data and outputs. Configure
  external archives through top-of-script settings or environment variables;
  Slurm launchers may supply cluster-specific defaults and should allow
  environment overrides.
- Use `/` operator for path joining, not `os.path.join()`
- Do not call `os.chdir()` just to make relative paths work; resolve paths from
  `__file__` so scripts behave consistently in VS Code, CLI, and Slurm runs.

---

## Figure saving

Guard every `savefig()` call with the `savefig` flag:

```python
if savefig:
    fig.savefig(fig_dir / 'filename.png', bbox_inches='tight')
```

- Do **not** call `plt.close()` — figures stay open for interactive inspection in VS Code's IPython window
- Use `fig.tight_layout()` before saving. For figures with manually positioned
  axes, preserve the explicit layout and use `subplots_adjust()` as needed.
- Save to the project's existing output directory (`img/` for figures); do not
  create a new output convention without a reason.
- For multi-panel figures: `fig, axs = plt.subplots(N, 1, figsize=(7, 3*N), sharex=True)`
- Figure width: 7 inches preferred, 9 inches maximum — never wider than 9

---

## xarray

Open datasets:
```python
ds = xr.open_dataset(data_path / 'file.nc', engine='netcdf4')
```

**Time dimension naming:** Always use explicit names in multi-rate datasets —
`time_1Hz`, `time_10Hz`, `time_1min`, `time_15min`. Never use generic `time`.

**Preserve `attrs`** when creating new DataArrays:
```python
xr.DataArray(data, dims=('time_1Hz',),
             coords={'time_1Hz': ds.time_1Hz},
             attrs=ds['varname'].attrs)
```

- Use `.sel()` / `.isel()` for indexing
- Use `.resample(time_1Hz=freq).mean(skipna=True)` for time resampling
- Use `.rolling(time_1Hz=N, center=True).mean()` for running means
- Use `ds.assign_coords(coord_name=values)` to update coordinates
- Remote access via OPeNDAP: `xr.open_dataset(thredds_dodsC_url)`

---

## NetCDF compression

Always apply compression encoding when writing NetCDF:

```python
encoding = {}
for var in list(ds.data_vars) + list(ds.coords):
    enc = {'zlib': True, 'complevel': 4}
    if np.issubdtype(ds[var].dtype, np.floating):
        enc['dtype'] = 'float32'
        enc['_FillValue'] = np.nan
    encoding[var] = enc
ds.to_netcdf(path, encoding=encoding)
```

---

## Parallel processing

CPU-bound tasks:
```python
from tqdm.contrib.concurrent import process_map
results = process_map(func, inputs, max_workers=os.cpu_count() // 2)
```

I/O-bound tasks (opening many files):
```python
from tqdm.contrib.concurrent import thread_map
results = thread_map(func, files, max_workers=os.cpu_count() // 2, chunksize=50)
```

The worker function must accept a single argument (use a tuple and unpack inside).

---

## Naming conventions

- `snake_case` for variables and functions
- `UPPER_CASE` for path constants: `BASEDIR`, `FILE_10Hz`, `PLOTS`
- `CamelCase` components in instrument variable names: `air_temperature_WXT`, `Gill_Ux`
- Processing scripts: `PROJECT_Lx_description.py` (e.g., `NORSE_L3_bulk_met_1min.py`)
- Inspection/exploratory scripts: `inspect_*.py`

---

## Docstrings and comments

`# %%` cell labels are the primary documentation in analysis scripts.

For reusable functions, use NumPy-style docstrings:
```python
def run_avg1d(f, N):
    """
    Calculate N-point running average of the 1D array f.

    Parameters
    ----------
    f : array-like
    N : int

    Returns
    -------
    result : ndarray
    """
```

Use `### Section title ###` with `###` separators for visual grouping within long files.

---

## Line length and wrapping

- Prefer lines up to 130 characters over wrapping single-line commands over many lines.
- Do not split function or method arguments onto separate lines when the call fits on one line.
- Keep expressions on one line whenever they fit within 130 characters, including arithmetic, boolean expressions, chained attribute access, and short assignments.
- Avoid vertical “one operator per line” formatting unless the expression would otherwise exceed 130 characters and cannot be clarified with intermediate variables.
- Keep calls and multi-term expressions on one line when they fit, and only wrap when needed.
- The 130-character figure is there to prevent over-wrapping, not a hard limit. Lines somewhat longer than 130 characters are fine; do not rewrap or restructure working code just to get under 130.

---

## General rules

- **No type hints** in this codebase
- **Use `print()`** for progress reporting — no `logging` module
- **f-strings** preferred in new code over `%`-formatting
- **No `try/except`** in analysis scripts; let errors surface. Use only narrow,
  justified exception handling in processing pipelines.
- **`import datetime as dt`** — use `dt.datetime`, `dt.timedelta`, `dt.date`
- Create directories with `Path.mkdir(parents=True, exist_ok=True)`; never
  `os.system('mkdir ...')`.
- **`from glob import glob`** — always sort results: `fnames = sorted(glob(pattern))`
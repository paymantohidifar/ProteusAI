# ProteusAI

ML-guided protein engineering library (`src/proteusAI`), a Shiny web app (`app/`), and demo
scripts (`demo/`). Core workflow: predict structure, predict mutational effects (zero-shot and
trained-model), design/optimize sequences.

## Environment: pixi (not conda)

This project used to depend on conda (`environment.yml`, `proteusEnvironment.yml`). It now uses
[pixi](https://pixi.sh), driven by `pixi.toml`/`pixi.lock`. The old conda files are kept for
reference only, under `temp/*.conda-backup` (gitignored, not maintained).

```bash
pixi install            # CPU environment (default) — installs proteusAI editable
pixi install -e gpu     # CUDA 12.1 environment
pixi install -e docs    # sphinx doc build environment

pixi run <task>          # test | lint | format | app
pixi run python ...      # run anything inside the env
pixi run -e gpu python ...
```

Key pins in `pixi.toml` and why (don't remove without checking the reason given inline):
- `numpy = "<2"` — the pinned `biotite` build's compiled extensions are numpy-1.x ABI only.
- `biotite = "<1"` — biotite 1.x renamed/removed APIs (`filter_backbone`) that
  `ml_tools/esm_tools` and `io_tools` still call.
- `markdown-it-py = "<4"` — `shiny` pulls in `rich`, which pulls this in unconstrained; left
  alone it resolves to a version incompatible with the docs env's myst-nb/myst-parser.
- `torch`/`torch-geometric`/`torch-scatter` are PyPI deps (not conda), pulled from PyTorch's and
  PyG's own wheel indexes (`feature.cpu.pypi-options` / `feature.gpu.pypi-options`) — the
  conda-forge/pyg-channel builds lag far behind torch 2.4.1 and fail to solve.
- `[activation.env] PYTHONNOUSERSITE = "1"` — without this, a `pip install --user` package on
  the host machine (e.g. `~/.local/lib/pythonX.Y/site-packages`) silently shadows the pixi env's
  own pinned versions.

The `gpu` environment resolves/locks fine but has not been runtime-tested on real GPU hardware
(none available in this dev environment) — verify on a CUDA box before relying on it.

CI (`.github/workflows/cicd.yaml`) and Read the Docs (`.readthedocs.yaml`) both drive pixi the
same way (`pixi run test` / `pixi run lint` / `pixi run -e docs sphinx-build ...`).

## Operation

- **Library/app**: `pixi run app` launches the Shiny app (`app/app.py`) locally. Production
  deployment is via Shiny Server, symlinking `app/app.py` into `/srv/shiny-server/` — see
  README for the full Shiny Server setup (it's VM/sysadmin-specific, not something you'll do
  from this repo in normal dev work).
- **Per-user data**: everything a `Protein`/`Library` object persists (representations, trained
  models) is written under `~/ProteusAI/usrs/<user>/` (see `USR_PATH` in `Protein/protein.py`
  and `Library/library.py`), not inside the repo. Default user is `"Guest"`.
- **Demos** (`demo/*.py`) are runnable scripts, not pytest tests — e.g. `pixi run python
  demo/zero_shot_demo.py`. `run_benchmark.sh` sweeps `demo/MLDE_benchmark.py` over
  representation/acquisition-function/model combinations.
- **Tests**: `tests/test_module.py` is a single smoke test (package imports, has `__version__`).
  There is no meaningful test coverage of the actual ML/data-flow code yet.

## Data flow

```
Protein  →  Library  →  Model
```

- **`Protein`** (`src/proteusAI/Protein/protein.py`): one sequence (+ optional structure via
  biotite `AtomArray`). Computes/caches its own representation (ESM embedding, one-hot, BLOSUM,
  etc.) to disk under the user's rep directory.
- **`Library`** (`src/proteusAI/Library/library.py`): a collection of `Protein`s plus labels,
  loaded from a CSV/Excel file (`seqs_col`/`names_col`/`y_col`). Drives batch representation
  computation (`library.compute(method=...)`, ESM models downloaded/cached via `fair-esm` on
  first use) and clustering/visualization (UMAP, t-SNE via `visual_tools`).
- **`Model`** (`src/proteusAI/Model/model.py`): takes a `Library` + representation type, trains
  a predictor (random forest, KNN, SVM, ridge, or a GP via `gpytorch`/`ml_tools/torch_tools`).
  Used both for mutational-effect prediction and as the surrogate in Bayesian-optimization-based
  design (`ml_tools/bo_tools`).
- **`design_tools`** (`MCMC.py`, `ZeroShot.py`, `Constraints.py`): sequence design/optimization
  on top of a `Model`'s predictions (simulated annealing / substitution sampling), optionally
  using `openmm`/`pdbfixer` (`struc.py`) for structure-based constraints.
- **`mining_tools`**: pulls external data (BLAST, UniProt, AlphaFold DB) to build a `Library`
  from scratch rather than a local file.

## Known pre-existing issues (not introduced by the pixi migration)

- `docs/tutorial/tutorial.py` fails sphinx/myst-nb execution: it loads
  `demo/demo_data/Nitric_Oxide_Dioxygenase_raw.csv` with column names that don't match that raw
  file, so `Library.seqs` ends up `None`. Needs a real fix in the tutorial script.
- `pixi run lint` / `pixi run format --check` currently fail (hundreds of pre-existing ruff
  findings, a few files not black-formatted) — this is existing debt, not something the
  tool-migration CI changes introduced.

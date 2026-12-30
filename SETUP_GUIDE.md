# Wine Quality ML — Environment Setup Guide (macOS Apple Silicon)

This guide documents the **verified** local setup for a notebook-first ML workflow.  
No ML project work was performed; this is environment setup/verification only.

## 1) System (verified)
- macOS: 15.8.2 (Build 24H232)
- Architecture: `arm64` (Apple Silicon)
- Machine: MacBook Pro (Mac16,8), Apple M4 Pro, 24 GB RAM
- Shell: `zsh`
- Homebrew: `/opt/homebrew/bin/brew` (7.0.21)

## 2) What was already installed (not changed)
- Python (Homebrew): `/opt/homebrew/bin/python3` → Python 3.15.3
- System Python (Apple): `/usr/bin/python3` → Python 3.9.6 (left untouched)
- pip (Homebrew Python): pip 26.3 (system-managed; packages not installed globally)
- Git: 2.56.1 (`/opt/homebrew/bin/git`)
- Node: v26.15.0 / npm 11.21.3
- VS Code: not detected by CLI/app path during audit (`code` not found). If you use VS Code, install/locate it and add the extensions below.

No existing software was uninstalled or reinstalled. No sudo/global pip installs were used.

## 3) Project folder
Project folder used:
- `/Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck`

Existing data file (unchanged):
- `wine-quality-white-and-red.csv`

## 4) Environment created (project-specific)
A virtual environment was created in the project:

```bash
cd /Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck
/opt/homebrew/bin/python3 -m venv .venv
```

Activate it (zsh):

```bash
cd /Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck
source .venv/bin/activate
python --version
```

After activation, use `python -m pip ...` for package management.

## 5) Packages installed (inside `.venv` only)
Upgraded pip in venv, then installed:

- numpy 2.5.5
- pandas 3.1.2
- scipy 1.18.1
- matplotlib 3.11.2
- seaborn 0.13.2
- scikit-learn 1.10.0
- jupyterlab 4.6.7
- notebook 7.6.6
- ipykernel 7.4.0

Commands used:

```bash
cd /Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install numpy pandas scipy matplotlib seaborn scikit-learn jupyterlab notebook ipykernel
```

## 6) Jupyter kernel registration
Registered a user-level Jupyter kernel for this venv:

```bash
cd /Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck
.venv/bin/python -m ipykernel install --user --name winequality-venv --display-name "Python (wine-quality .venv)"
```

Kernel location:
- `~/Library/Jupyter/kernels/winequality-venv`

In Jupyter/VS Code, select the kernel/interpreter named **"Python (wine-quality .venv)"** (or the `.venv/bin/python` interpreter).

## 7) Verification (completed)
Verified on 2026-12-12 by running imports/version checks and a small sanity check using the project CSV:

- All core packages imported successfully.
- Dataset loaded: `wine-quality-white-and-red.csv` (6497 rows, 13 columns).
- A tiny scikit-learn `DummyClassifier` train/test sanity check ran successfully (`dummy_accuracy ~0.4362`). This was only an environment check, not ML project work.

To re-run verification:

```bash
cd /Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck
.venv/bin/python - <<'PY'
import numpy, pandas, scipy, matplotlib, seaborn, sklearn, jupyterlab, notebook, ipykernel
print('numpy', numpy.__version__)
print('pandas', pandas.__version__)
print('scipy', scipy.__version__)
print('matplotlib', matplotlib.__version__)
print('seaborn', seaborn.__version__)
print('sklearn', sklearn.__version__)
print('jupyterlab', jupyterlab.__version__)
print('notebook', notebook.__version__)
print('ipykernel', ipykernel.__version__)
PY
```

## 8) How to start Jupyter (notebook-first)
```bash
cd /Users/addy/SunwaySem3/AI_ML/Projects/WineQualityCheck
source .venv/bin/activate
jupyter lab
# or: jupyter notebook
```

## 9) VS Code (optional but recommended)
VS Code was not detected during audit. If/when using VS Code:
- Install VS Code (if needed).
- Install extensions: `ms-python.python`, `ms-toolsai.jupyter`, `ms-python.vscode-pylance`.
- Select interpreter: `.venv/bin/python` in this project folder.
- Select notebook kernel: **Python (wine-quality .venv)**.

## 10) Notes / compatibility
- Python 3.15.3 is very new. A dry-run compatibility check confirmed the core ML/Jupyter stack resolves on this machine, and installation+imports were verified.
- **TensorFlow was intentionally not installed** (optional; compatibility can be uncertain on very new Python versions). For classic wine-quality ML (scikit-learn), TensorFlow is not required.
- If you later need maximum ecosystem compatibility, create a separate `.venv` using Python 3.12/3.13 (can be installed alongside 3.15.3 via Homebrew) without removing existing Python versions.
- Suggested (if you make this a git repo later): add `.venv/` to `.gitignore`.

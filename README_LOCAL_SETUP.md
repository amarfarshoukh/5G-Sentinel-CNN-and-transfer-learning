# 5G Sentinel — Local Day 1 dataset audit

## What was fixed
- The first notebook code cell checks the **actual Jupyter kernel** and installs missing dependencies (including `scikit-image`) using `sys.executable -m pip`. It does not assume that terminal `python` matches your notebook.
- All dataset paths resolve relative to a repository `data/` folder, with no Google Drive paths or Windows usernames.
- Supports a Git LFS-managed `data/neu_4f234r19m.zip` and detects unpulled LFS pointers. Extracts into `data/waldo_dataset/` once, or uses existing extracted files.
- Stale Colab outputs are cleared; the verified Day 1 statistics remain in Markdown for reference.
- Adds clear final integrity checks and keeps train/validation/test splitting for Day 2.

## Suggested project structure

```text
repo/
  data/neu_4f234r19m.zip        # Git LFS, if redistribution allowed
  notebooks/Day01_WALDO_Dataset_Audit_Local_Fixed.ipynb
  requirements.txt
  .gitignore
```

## Run locally in VS Code

1. Open the **repository folder** in VS Code.
2. Select **Python: Create Environment** (choose `.venv`), or in the project terminal run `python -m venv .venv`.
3. Select the `.venv` interpreter as the **notebook kernel** (top-right in the `.ipynb`).
4. Optional preinstall: `python -m pip install -r requirements.txt` using your selected Python. You can also skip this: the first notebook cell installs missing audit dependencies in the kernel.
5. If your team shared ZIP through Git LFS, run `git lfs pull` in the repo and confirm `data/neu_4f234r19m.zip` is ~215 MiB, not a pointer file.
6. Open `notebooks/Day01_WALDO_Dataset_Audit_Local_Fixed.ipynb` and choose **Run All**.

**Windows tip:** Once `.venv` exists, run `.venv\Scripts\python.exe -m pip install -r requirements.txt` from the repo root to guarantee you install into the correct environment, without activating PowerShell scripts.

**Internet:** Needed only when downloading the dataset or missing Python packages.

**Important:** This notebook has no training code and does not perform the data split. The historical results were: 1,229 matched image/XML pairs, 78 redundant copies removed, 1,151 unique spectrograms, 869 labeled 5G-present and 282 5G-absent. Re-run to verify them locally. The resizing comparison analyzes 1,151 images, so it is a substantive calculation rather than a trivial setup check.

**Dataset rights:** Do not redistribute the WALDO ZIP publicly without permission from the dataset author/license.

# Connections — notebook audit status

The tracked repository currently contains one Jupyter notebook, `Untitled4 (7).ipynb`. Despite the repository name, the notebook is a melting-point regression / model-ensemble experiment. Confirm whether this is the intended project artifact before renaming or reorganizing the repository.

## Required external data

The notebook references these files, none of which are tracked here:

- `/content/train (1).csv`
- `/content/test.csv`
- `/content/sample_submission (2).csv`
- Kaggle alternatives under `/kaggle/input/melting-point/`

The notebook also has synthetic-data fallback paths. These are marked as synthetic, and submission writers refuse to create a competition submission unless the active data provenance is marked `competition`. Synthetic metrics are not competition scores.

## Dependencies

Install the direct dependencies from `requirements-notebooks.txt` in the target Kaggle/Colab/Jupyter environment. This file is a direct-dependency manifest, not a resolved lock file. Exact versions and RDKit ABI compatibility must be pinned and verified for the target runtime.

## Current repairs

- Removed inline `pip install` commands in favor of the dependency manifest.
- Replaced the Jupyter-specific cell-ID execution command with a portable instruction.
- Added explicit synthetic-data provenance markers.
- Added fail-closed guards to all nine submission-writing cells.

## Outstanding

- The notebook has 232 cells and substantial repeated data-loading/training/ensemble code.
- The official train/test/sample-submission data are not tracked.
- The notebook has not had a clean end-to-end execution.
- Model scores and submission outputs have not been independently reproduced.
- Data leakage, group split validity, and molecule/family grouping need a separate review.

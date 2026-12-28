# Notebook, dataset, and model audit

**Audited source:** PR #1 head `c812e4291ab1a19ae7c409934f8580f1f6a525bd`  
**Disposition:** the only notebook is deliberately archived and execution-disabled.

| Artifact | Status | Boundary |
|---|---|---|
| `Untitled4 (7).ipynb` | ARCHIVED / DO NOT EXECUTE | 236 cells; code cells are guarded by an immediate RuntimeError. It is a legacy melting-point modelling scratchpad, not a current baseline or submission. |
| Real train/test dataset | NOT PRESENT IN REPOSITORY | No competition dataset is bundled or validated here. |
| Trained model/checkpoint | NOT PRESENT / NOT CERTIFIED | Historical tuning fragments do not establish a usable model artifact. |
| Submission output | NOT PRESENT / NOT CERTIFIED | No valid submission or evaluator result is established. |

## Required next steps

- Preserve the archive guard; do not remove it to make the notebook appear runnable.
- Use the separately reviewed hardened baseline in the `.isort.cfg` repository as the candidate implementation, while keeping its own dataset and execution gates.
- If a reusable experiment is extracted, move only reviewed cells into a new small module/notebook with license review, deterministic seed, actual data hashes, leakage-safe validation, and tests.
- Never treat synthetic fallback, stale outputs, or notebook cell history as competition evidence.

This is a source inventory, not execution or model certification.

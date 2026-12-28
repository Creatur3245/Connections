# Notebook status and deduplication decision

Snapshot: 2026-12-27

## Canonical policy

- Preserve historical research notebooks for provenance, but mark them archived and make Run-All fail immediately.
- Keep one active candidate notebook per project/revision. Do not copy an unexecuted baseline into another repository merely to make a duplicate appear current.
- Never infer a competition submission from a local CSV, notebook output, task ID, or ledger row.
- A notebook that passes nbformat validation is structurally valid only; it is not execution-, data-, model-, or submission-certified.

## This repository

| Artifact | Identity | Finding | Decision |
|---|---|---|---|
| `Untitled4 (7).ipynb` | Git blob `962fcb587b9d13bfce050fdde927614703cfe807` after archive patch | 234 historical cells before guard insertion; 128 original code cells; 15 repeated code-cell groups; synthetic-data fallback and submission-generation code; no executed outputs on current PR branch | ARCHIVED; Run-All guard added; all outputs cleared. Do not submit from it. |
| Candidate melting-point baseline | [`.isort.cfg/melting_point_hardened_baseline.ipynb`](https://github.com/Creatur3245/.isort.cfg/blob/d5a5f96235242d4c58fa0970c42554e6ea95d18d/melting_point_hardened_baseline.ipynb) | Separate repository candidate; 10 cells / 5 code cells; zero outputs; not executed against real inputs | Candidate reference only; not certified. |

The two notebooks are not byte-identical and are not counted as exact duplicate files. Their subject/task overlaps; the legacy Connections scratchpad is quarantined rather than silently deleted.

## Required before activating a replacement

1. Obtain the official competition slug/ID, current rules, evaluation metric and sample-submission file.
2. Record train/test/sample file SHA-256, licenses, acquisition date and schema.
3. Verify group/scaffold split and leakage controls using the actual dataset.
4. Reproduce validation from a clean kernel; record Python/dependency lock, seed, folds, metrics, runtime and memory.
5. Generate preview output with no upload; validate exact row count, ID order, uniqueness, nulls, finite values and sample schema.
6. Record model/weights SHA-256, source commit and inference environment.
7. Require explicit human authorization before any external submission; record the platform-generated submission ID only after platform confirmation.

Current competition ID, official sample schema, accepted submission ID and scorecard are UNKNOWN / NOT VERIFIED for this repository. No external submission is authorized.

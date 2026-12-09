# pavement-scratch

Local data store for the pavement papers. Everything except this README, the
.gitignore and the move log is git-ignored and stays on this machine.

Moved here from pavement-benchmark on 2026-12-09 (full list in MOVE_LOG_20261209.txt):

| Here | Was | Used by |
|---|---|---|
| `accuracy_benchmark_output/raw_accuracy`, `raw_runtime` | `pavement-benchmark/accuracy_benchmark/output/` | pavement-benchmark `accuracy_runtime.py` |
| `accuracy_benchmark_output/plots`, `import_audit_*`, `Figure_*.png` | same | archive |
| `ann_dataset/` | `pavement-benchmark/machine_learning/ann_dataset` | pavement-optimization `ann_network.py` |
| `publish/` | `pavement-benchmark/publish/` build outputs and zips | cluster uploads |
| everything else | `pavement-benchmark/scratch/` | all three papers |

The sibling repos find this folder at `../pavement-scratch`. Set `PAVEMENT_SCRATCH` to override.

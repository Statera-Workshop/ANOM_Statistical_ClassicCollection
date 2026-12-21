# ANOM_Statistical_ClassicCollection

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `monitoring.fault_health` |
| Learning paradigm (method) | unsupervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke (fitted here) |
| S verdict | **6/6 pass** (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3). One repository for a collection of classic
algorithms (registry v1.3 decision 12); every algorithm is a `--model` of `code/classic_unsup.py`.

| | |
| --- | --- |
| Check level | **S - first-pass check** on a small benchmark: it runs and its output beats a trivial reference. Not a performance claim; the detailed verification follows later. |
| Data | KITTI tracking OXTS windows (seq 0-15 fit, 16-20 test with injected faults) |
| Pass rule | window AUROC >= 0.6 (faults: bias, drift, stuck, noise, spike) |
| Compute | CPU |

## Results (algorithms that passed)

| Algorithm | Metric | Value | Reference | Verdict | Run |
| --- | --- | --- | --- | --- | --- |
| copod | window AUROC | **0.6753** | 0.5 | pass | `python code/classic_unsup.py --model copod` |
| ecod | window AUROC | **0.6656** | 0.5 | pass | `python code/classic_unsup.py --model ecod` |
| hbos | window AUROC | **0.7668** | 0.5 | pass | `python code/classic_unsup.py --model hbos` |
| isolation_forest | window AUROC | **0.7596** | 0.5 | pass | `python code/classic_unsup.py --model isolation_forest` |
| lof | window AUROC | **0.8043** | 0.5 | pass | `python code/classic_unsup.py --model lof` |
| ocsvm | window AUROC | **0.8577** | 0.5 | pass | `python code/classic_unsup.py --model ocsvm` |

Per-algorithm details (implementation notes, sample sizes) are in `results/<algorithm>.json`.

## Method and Workshop deviations

See the docstring and the NOTES table at the top of `code/classic_unsup.py`: it names the paper of every algorithm,
the library used or the own implementation, and every simplification.

## Licence

Code of this repository: MIT (see LICENSE). Datasets and third-party libraries keep their own licences.

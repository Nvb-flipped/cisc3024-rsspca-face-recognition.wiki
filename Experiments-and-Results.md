# Experiments and results

Recognition accuracy is computed on the same 80 clean views under each training condition. Entries at positive severity are mean ± sample SD in percentage points across five masks.

| Method | Coordinates | Clean | 25% training corruption | 50% training corruption |
| --- | ---: | ---: | ---: | ---: |
| Raw pixels | 256 | 86.25 | 76.50 ± 4.37 | 63.25 ± 4.20 |
| PCA | 16 | 82.50 | 68.25 ± 5.05 | 55.50 ± 5.42 |
| Fisher LDA | 16 | 83.75 | 81.50 ± 6.58 | 68.25 ± 8.46 |
| No smoothness | 16 | 82.50 | 68.00 ± 4.01 | 56.50 ± 4.37 |
| RSSPCA | 16 | 82.50 | 70.25 ± 2.24 | 58.25 ± 5.20 |

![Accuracy and paired within-mask differences under two positive training corruption levels](https://raw.githubusercontent.com/Nvb-flipped/cisc3024-rsspca-face-recognition/main/results/faces/figures/face_recognition.svg)

Graph smoothing reduced mean loading energy from 2.440 to 1.226 at 50% training corruption. RSSPCA's advantage over matched PCA at that severity ranged from −7.50 to +10.00 percentage points across masks. Fisher LDA achieved the higher mean among the 16-coordinate methods. RSSPCA lowered the clean-input reconstruction MSE from 5.513 to 4.162 on the scale of pixel MSE multiplied by $10^3$. Clean-training PCA had lower reconstruction error. [Per-fit data](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/final.json) · [Independent audit](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/prompt02_audit.json)

![Recognition and reconstruction at 8, 16 and 24 coordinates with sample SD over five masks](https://raw.githubusercontent.com/Nvb-flipped/cisc3024-rsspca-face-recognition/main/results/faces/figures/face_budget.svg)

The repeated masks estimate sensitivity on the fixed split. They do not sample new identities. Perturbations change both how the subspace is estimated and which training vectors vote. The tests use clean views of known people.

## Supplementary five-fold check

The single split has two held-out views per identity, so one face moves accuracy by 1.25 points. A [design committed before it was run](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/docs/face_repeated_folds_design.md) rotates each identity's ten views into five folds whose test sets tile all 400 images. Every fold repeats the locked protocol, including re-selecting the penalties on that fold's own fitting and validation views. Values are pooled over the 400 held-out views at 16 coordinates, in percentage points, with 95% bootstrap intervals that resample the 40 identities. Bold means the interval excludes zero.

| RSSPCA minus | Clean training | 25% corrupted | 50% corrupted |
| --- | ---: | ---: | ---: |
| PCA | −1.50 [−2.75, −0.50] | **+3.90** [+2.30, +5.65] | **+5.15** [+3.60, +6.80] |
| No smoothing | −1.25 [−2.75, +0.25] | **+1.85** [+0.55, +3.30] | **+2.70** [+1.60, +3.90] |
| Fisher LDA | +1.75 [−3.25, +6.75] | **−8.55** [−13.95, −3.65] | **−15.50** [−22.05, −9.00] |
| Raw pixels (256) | −3.50 [−5.25, −2.00] | **−6.85** [−9.35, −4.50] | **−8.15** [−10.75, −5.60] |

![Pooled five-fold accuracy and paired RSSPCA contrasts with identity-cluster bootstrap intervals](https://raw.githubusercontent.com/Nvb-flipped/cisc3024-rsspca-face-recognition/main/results/faces/figures/face_folds.svg)

Under corruption the advantage over PCA and over the no-smoothing arm is resolved and all five fold means favor RSSPCA, but Fisher LDA and raw pixels remain well ahead, and with clean training RSSPCA is slightly behind PCA. At 50% corruption the clean-image reconstruction MSE is 19.6% below PCA. In fold 4, where tuning picked the largest sparsity penalty, 47 of 528 robust directions reached the 100-update cap. The folds share training data and views of the same 40 people, so the intervals do not cover unseen people. [Summary](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/folds/summary.json) · [Driver](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/src/face_folds.py)

## Supplementary digits

Optdigits precedes the face pivot, uses different writers in the official holdout and has its own tuning and freeze. At eight coordinates and 50% training corruption, RSSPCA reached 90.76% versus 91.13% for PCA. The face and digit results should be read under their own protocols. [Optdigits report and replay](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/report/optdigits/README.md)

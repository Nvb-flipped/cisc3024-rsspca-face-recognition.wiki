# Figures and visualization

The report figures are generated as vector PDF and SVG from archived numerical evidence. The two workflow figures are diagrams of the study and solver.

| Figure | Scientific purpose |
| --- | --- |
| [Training masks](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/figures/face_protocol.svg) | Shows the first four archived seed-8301 placements and binary replacement values. Untouched elements are outside the patch. |
| [Recognition](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/figures/face_recognition.svg) | Separates accuracy at the three tested severities with point ranges. The 45–95% window includes every score. Paired contrasts retain all five masks and a visible zero reference. |
| [Loading maps](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/figures/face_loadings.svg) | Compares signed unit coefficients on a common scale and labels energy averaged over the first 16 directions. |
| [Diagnostics](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/figures/face_diagnostics.svg) | Shows mask-to-mask roughness, measured fit time and the number of updates to the direction-change threshold. |
| [Budget sensitivity](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/figures/face_budget.svg) | Shows accuracy and reconstruction MSE at 8, 16 and 24 coordinates. Offsets separate the method markers, and whiskers give the sample SD across severe-corruption masks. The accuracy window is 40–80%. |
| [Per-image reconstruction errors](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/figures/face_reconstruction.svg) | Reports error for the five prespecified source rows. The primary comparison uses all 80 held-out views. |
| [Five-fold check](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/figures/face_folds.svg) | Shows pooled accuracy over all 400 held-out views with identity-cluster bootstrap intervals, and the paired RSSPCA contrasts with the five fold means and a zero reference. |

Public figures use masks, learned coefficients and reconstruction errors. Locally downloaded face inputs enable the optional portrait galleries. [Figure source](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/src/face_figures.py) · [Five-fold figure source](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/src/face_folds_figure.py) · [Data and attribution](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/data/README.md)

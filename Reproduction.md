# Reproduction

Use Python 3.14.3 and the versions pinned in `requirements.txt` from a clean checkout. These commands fetch the pinned face source, run the fitting-only probe and reproduce the locked experiment into a new output directory.

```bash
python -m pip install -r requirements.txt
python -m src.face_study fetch
python -m scripts.face_gate
python -m src.face_study tune --out results/reproduction/wiki-face-replay
python -m src.face_study prepare --out results/reproduction/wiki-face-replay
python -m src.face_study final --out results/reproduction/wiki-face-replay
python -m src.face_study audit --out results/reproduction/wiki-face-replay --against results/faces
python -m scripts.review_face
```

The full replay reproduced 143 recognition arrays and 99 per-image reconstruction-error arrays in the pinned Windows environment. On Linux x86-64 with Python 3.14.4 it reproduced the split, selected penalties, masks and all prediction arrays exactly and the loadings to $1.8\times10^{-10}$. Bit-identical floating point is not expected across platforms, so compare a replay made elsewhere with `python -m scripts.compare_replay --replay results/reproduction/wiki-face-replay`. Set `LOKY_MAX_CPU_COUNT=1` if scikit-learn warns about the core count. [Cross-platform record](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/results/faces/cross_platform_replay.json) Measured fit times can vary. The separate digit archive has its own replay commands and metrics. [Face setup and Windows test launcher](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/README.md#reproduce-the-face-study) · [Digit replay](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/report/optdigits/README.md)

The supplementary five-fold study runs with `python -m src.face_folds run`, then `summarize`, `tables` and `python -m src.face_folds_figure`. `python -m src.face_summary` writes the report tables. `python -m src.face_figures` writes the public SVG/PDF figures from the numeric archives. To additionally generate the portrait-based illustrations from local Olivetti data, use `python -m src.face_figures --local-image-galleries`. Build the report from `report/` with `tectonic -X compile --untrusted report.tex`. The supplied Latin Modern fonts are loaded by both figure and report sources. [Report source](https://github.com/Nvb-flipped/cisc3024-rsspca-face-recognition/blob/main/report/report.tex)

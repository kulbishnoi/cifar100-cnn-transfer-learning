# CIFAR-100 — CNN from Scratch & Transfer Learning

Coursework Part A: convolutional neural networks for image classification on
[CIFAR-100](https://www.cs.toronto.edu/~kriz/cifar.html), with experiments on
robustness to additive Gaussian noise and a comparison against a frozen VGG-16
feature extractor.

## What's in this repo

| File | Purpose |
|---|---|
| `cifar100_partA.ipynb` | Full Colab notebook (Q-A1 through Q-A6) |
| `report_template.tex` | Standalone LaTeX template (manual fill-in backup) |
| `README.md` | This file |
| `.gitignore` | Keeps caches / checkpoints / large binaries out of git |

The notebook itself **auto-generates** a fully-populated `report.tex` (with
the actual numbers from your run) into Google Drive — the `.tex` file in this
repo is just a manual-fill backup.

## Questions answered

| Q  | Task |
|----|---|
| A1 | CNN trained from scratch (3-block VGG-style, ~3.3 M params) |
| A2 | Robustness: σ²=0.05 additive Gaussian noise on the test set |
| A3 | Noise-aware training (crop + flip + 30 % noise injection) |
| A4 | Transfer learning: frozen VGG-16 features + small MLP |
| A5 | Same noise schedule applied to the VGG-MLP |
| A6 | Comparison and discussion |

## How to run

1. Open `cifar100_partA.ipynb` in [Google Colab](https://colab.research.google.com/).
2. **Runtime → Change runtime type → T4 GPU**.
3. **Runtime → Run all**.
4. The notebook will mount your Google Drive at
   `/content/drive/MyDrive/cifar100_assignment/` and write all checkpoints,
   metrics, figures, and the LaTeX report there.

### Resuming after a Colab disconnection
Just re-run all cells. Each training cell looks for an existing checkpoint
on Drive and resumes from the next epoch; cached features (e.g. for VGG)
are reloaded rather than re-extracted.

## Time budget on a Colab T4

| Stage | Approx. wall time |
|---|---|
| Setup + data download | 3 min |
| A1 — train CNN (40 ep) | 30–35 min |
| A2 — noisy eval | 1 min |
| A3 — noise-aware CNN (40 ep) | 30–35 min |
| A4 — VGG features + MLP | 15–20 min |
| A5 — noisy VGG eval | 5–8 min |
| A6 — plots + report | 2 min |
| **Total** | **~ 90 – 110 min** |

## Outputs (written to your Google Drive)

```
cifar100_assignment/
├── checkpoints/        # resumable model checkpoints
├── history/            # per-epoch loss & accuracy curves (JSON)
├── figures/            # PNGs used in the report
├── features/           # cached VGG features
├── data/               # CIFAR-100 dataset cache
├── results.json        # final scalar metrics
├── noise_spec.json     # frozen noise schedule (for graders)
└── report/
    ├── report.tex      # auto-generated report with numbers filled in
    └── *.png
```

## Compiling the report

```bash
cd "/content/drive/MyDrive/cifar100_assignment/report"
pdflatex report.tex
```

Or upload that folder to [Overleaf](https://www.overleaf.com/) and compile
there — no local TeX install required.

## Frozen noise specification

For reproducibility, the additive Gaussian noise used in A2/A3/A5 is:

* zero-mean
* variance σ² = 0.05 (σ ≈ 0.2236)
* applied in the [0,1] image space, *after* `ToTensor`, *before* mean/std
  normalisation
* clamped back to [0,1] after addition
* per-image deterministic seed (so the noisy test set is bit-for-bit
  reproducible across runs)

The schedule is dumped to `noise_spec.json` after the first run.

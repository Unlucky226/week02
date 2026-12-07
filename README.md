# Project 2 — Image Compression with the SVD

Three greyscale images compressed by truncated SVD, with honest storage accounting and a reasoned rule for choosing k.

## Files

| File | What it is |
|---|---|
| REPORT.md | The written analysis. **Start here.** |
| project2_svd.ipynb | The analysis. Runs top to bottom on a fresh kernel. |
| images/ | The three source images, as PNG. |

## Images and licences

All three ship with scikit-image and are redistributed here under the terms below. Each was saved unmodified from skimage.data as a PNG.

| File | Subject | Source | Licence |
|---|---|---|---|
| images/cell.png | Microscopy cell, 660 x 550 | scikit-image sample data | CC0 / public domain |
| images/text.png | Chalk writing, 172 x 448 | Wikipedia, File:Corner.png, via scikit-image | Public domain, no known copyright restrictions |
| images/grass.png | Grass texture, 512 x 512 | linolafett on DeviantArt, via scikit-image | CC0 |

They were chosen for genuinely different character — smooth and low-detail, sharp high-contrast edges, and dense stochastic texture — and for differing shapes, since break-even k depends on m + n rather than on pixel count alone.

## Greyscale conversion

The loader converts any RGB input with the ITU-R BT.601 luminance weights:

    Y = 0.299 R + 0.587 G + 0.114 B

All three images are already single-channel, so no conversion occurs for them. Pixels are scaled to floats in [0, 1].

## Key definitions used

A rank-k truncation stores k columns of U, k rows of V transpose, and k singular values:

    numbers stored    = k(m + n + 1)
    compression ratio = mn / (k(m + n + 1))
    break-even k      = mn / (m + n + 1)
    relative error    = ||A - A_k||_F / ||A||_F
    energy retained   = sum of first k sigma^2 / sum of all sigma^2

The ratio is not mn/k. The basis vectors are specific to the image and have to be stored with it.

Break-even k is 300 for cell, 124 for text and 256 for grass. Past that point the decomposition is larger than the image it replaces.

## How to run

Python 3.9+. No network access needed — the images are in the repository.

    pip install numpy matplotlib pandas
    jupyter notebook project2_svd.ipynb

Then Kernel → Restart & Run All. About 40 seconds, 10 figures.

Verified on Python 3.13.9, numpy 2.3.5, matplotlib 3.11.0, pandas 3.0.5. The first cell prints the versions in use.

## Reproducibility

Runs clean top to bottom on a fresh kernel; no cell depends on anything defined later. SEED = 42 is set in the setup cell and used for the noise experiment, the only stochastic part. Images load from a relative path, so there are no absolute paths anywhere. All reconstructions are clipped to [0, 1] before display and left unclipped for measurement.

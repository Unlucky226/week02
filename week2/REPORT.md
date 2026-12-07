# Project 2 — Image Compression with the SVD

Three greyscale images compressed by truncated SVD. Notebook: project2_svd.ipynb. Sources and licences: README.md.

## What the SVD produces

The SVD factors A into U S Vᵀ, with U and V orthonormal and σ₁ ≥ σ₂ ≥ … on the diagonal. Read as a sum, A is Σ σᵢ uᵢ vᵢᵀ. Each term is an outer product — a full-size matrix built from one column and one row, constant along one direction and varying along the other. The SVD writes a picture as a stack of these separable patterns, most important first.

σᵢ measures how much pattern i accounts for. Since the uᵢ and vᵢ are orthonormal, ‖A‖²_F = Σσᵢ², so σᵢ² is the energy in component i. A fast-decaying spectrum means a few patterns carry nearly everything; a flat one means no small subset will do.

Truncating after k terms gives the best possible rank-k approximation in the Frobenius norm — the Eckart–Young theorem. That guarantee concerns approximation quality at a given rank, not storage, and the distinction is where SVD compression loses to JPEG.

## Measurement, and why the storage count is what it is

Rebuilding Aₖ requires the first k columns of U (k·m numbers), the first k rows of Vᵀ (k·n), and k singular values: **k(m + n + 1)** in total, so the ratio is **mn / (k(m + n + 1))**.

Reporting mn/k assumes the basis comes free. It does not — it is specific to this image and must travel with it. For grass at k = 50, mn/k claims 5,243× where the honest figure is 5.1× — a thousandfold overstatement.

This makes **break-even k = mn/(m + n + 1)** the clarifying number: past it the decomposition is larger than the image. It is 300 for cell (660×550), 124 for text (172×448), 256 for grass (512×512) — scaling with the smaller dimension rather than with pixel count, which is why the small text image runs out of room first.

Error is ‖A − Aₖ‖_F / ‖A‖_F and energy retained is Σᵢ≤ₖ σᵢ²/Σσᵢ². These are not independent: since ‖A − Aₖ‖²_F = Σᵢ>ₖ σᵢ², the relative error equals √(1 − energy) exactly. The notebook asserts this on a 4×5 test matrix, verifying both at once.

## Comparison across image types

At a 5% relative error target:

| image | character | k | ratio | % of break-even used |
|---|---|---|---|---|
| cell | smooth, low detail | 7 | 42.8× | 2% |
| text | sharp high-contrast edges | 39 | 3.2× | 31% |
| grass | dense stochastic texture | 246 | 1.04× | 96% |

The ordering follows from picture structure. **cell** is one bright blob on a near-uniform field — close to a sum of a few separable patterns, so seven suffice. **text** is mostly flat but carries long thin chalk strokes at assorted angles; an edge not aligned to the row or column axes is poorly described by any separable pattern, so each demands many components, and the residual shows as ringing parallel to the strokes rather than uniform softness. **grass** has no uniform regions, no axis alignment and no repeated structure, so its content spreads almost evenly across the spectrum — 96% of its storage budget buys 5% error, which is to say compression has failed.

The spectra show this directly: cell falls three orders of magnitude within thirty indices then flattens, while grass decays shallowly across hundreds.

**Noise.** Adding Gaussian noise to cell leaves σ₁ untouched — 162.98 clean, 162.81 at sd = 0.20 — while the mean singular value beyond index 300 rises from 0.014 to 2.29, a factor of 160. Independent noise has no preferred direction, so it spreads evenly across all components, raising a flat floor under the signal's decaying curve at roughly sd·(√m + √n) = 9.8, the standard random-matrix prediction.

So truncation denoises when the signal is low-rank. The noisy image sits 0.708 from the clean original; reconstructing at k = 3 cuts that to 0.108, a 6.5× improvement, after which error climbs again as noise-dominated components return. The caveat is structural: this works because cell's signal occupies a few components, so a rank exists that keeps signal and drops noise. On grass no such rank exists — signal and noise are equally spread. **SVD denoising works exactly when SVD compression works, for the same reason.**

## Choosing k

The **energy threshold** fails on raw images: 90% energy is reached at k = 1 for all three, including grass. A constant-brightness image c·1·1ᵀ is exactly rank 1, and every photograph carries a large positive offset of that kind simply because pixel values are positive and cluster around a mean. σ₁ is spent on it, which says nothing about content. Subtracting column means removes a rank-1 term and the picture changes completely: σ₁'s energy share falls from 90.7% to 2.9% for grass (k(90%) moves 1 → 141) and 97.5% to 17.1% for text, while cell moves only 91.7% → 84.3%, correctly, since cell genuinely is low-rank. This is the centring step PCA performs first, for the same reason.

The **elbow** — greatest distance from the chord joining the log-σ curve's endpoints — avoids choosing by eye but depends on axis scaling and guarantees nothing.

I would use the **quality target**: smallest k with relative error below 5%. It is stated in units someone cares about, needs no centring correction, and by the identity above is an energy criterion anyway — pinned at 99.75% rather than at 90%, which for images is almost always k = 1.

Its limitation is real. Frobenius error is a per-pixel average, blind to *where* error falls, scoring a uniformly soft reconstruction the same as one perfect except for ringing along every edge. At equal 5% error, cell is indistinguishable from its original while text shows visible artefacts. For perceptual agreement I would use SSIM; for a cheap reproducible rule the 5% target works — reported alongside break-even k, so a "good" k costing more than the original is visible as the failure it is.

## When SVD compression is a bad idea

Whenever a fixed basis would do. JPEG uses the DCT, which both encoder and decoder already know, so it stores only coefficients, works on 8×8 blocks, quantises to what the eye notices, and entropy-codes the result. The SVD must ship its own basis, and the k(m + n) numbers in U and Vᵀ dwarf the k singular values. SVD compression is not competitive with JPEG at equal file size, and that is the correct finding, not a failure of implementation.

It is especially bad for textured images, where the spectrum is flat and no rank helps; for small images, where break-even arrives quickly; and where decomposition cost matters, a full SVD being far more expensive than a block DCT.

Its value is adaptivity with a proof attached: for this matrix, no rank-k approximation beats it. For photographs that is not worth the price of the basis. For data where no fixed transform exists — most non-image data — it is exactly what is wanted, and it is the computation PCA performs. Which is the real reason to do this on images: the structure is visible here, and will not be on a 200-feature table.

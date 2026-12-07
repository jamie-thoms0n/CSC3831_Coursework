# General Coursework & Report Planning Notes (`cvai_coursework_2026-1.pdf`)

> **Last Updated:** 2026-12-07 (after Codex Step 06: Parts A + B implemented and executed; `24` code cells, `0` errors)  
> **Deadline:** 11th December 2026, 15:00 (NESS zip upload: `Report (PDF)` + executed `Code (ipynb)`).  
> **Current Project Status:** Parts A and B executed and verified (`44.38 s` total A+B wall time; `16` inline figures). Part C remains unimplemented (`0` CNN training runs, `0` classifier test evaluations).

---

## 1. Report Structure & Page Budget (Hard 5-Page Limit)
*Anything from page 6 onward receives 0 marks. Every Part must start on a new page.*

| Section | Weight | Max Pages | Key Formatting Rule |
| :--- | :--- | :--- | :--- |
| **Part A** (Preprocessing & EDA) | 30% | 1 page | Starts on page 1; every figure needs caption + 1-line takeaway |
| **Part B** (Unsupervised Learning) | 30% | 1 page | Starts on a new page; every figure needs caption + 1-line takeaway |
| **Part C** (Neural Networks for CV) | 40% | 2 pages | Starts on a new page; every figure needs caption + 1-line takeaway |
| **References** | — | 1 page | Starts on a new page; cite all libraries, datasets, papers, pretrained nets |

---

## 2. Reproducibility, Sampling & Global Setup Checklist
- [x] **Random seed:** `SEED = 40` (sum of student ID digits — state `40` in the report without publishing full ID).
- [x] **Dataset source & original split kept:** Official CIFAR-10 archive (`170,498,071` bytes, MD5 `c58f30108f718f92721af3b95e74349a`) downloaded from `https://cave.cs.toronto.edu/kriz/cifar-10-python.tar.gz`; official `50,000` train / `10,000` test pools preserved.
- [x] **Subsampling (`outputs/split_info.json`, `outputs/split_counts.csv`, `outputs/split_indices.npz`):**
  - **Train:** `5,000` images (`500` per class), stratified random sample from official `50,000` training pool.
  - **Validation:** `500` images (`50` per class), partitioned from a `5,500`-image (`550`/class) stratified draw from the official training pool (`train_validation_index_overlap = 0`).
  - **Test:** `500` images (`50` per class), stratified random sample from official `10,000` test pool.
- [x] **Environment & hardware (`outputs/environment.json`, `requirements-lock.txt`):**
  - Machine: Apple M1, `8` logical CPUs, `8 GiB` unified memory (`8,589,934,592` bytes), `macOS-15.3.1-arm64`, Python `3.13.0`, `torch_threads = 4`, PyTorch `device = "mps"` (`deterministic_algorithms = true`, `deterministic_warn_only = true`).
  - Key packages: `numpy 2.5.5`, `pandas 3.1.2`, `matplotlib 3.11.2`, `seaborn 0.13.2`, `scikit-learn 1.9.1`, `scipy 1.18.1`, `torch 2.15.0`, `torchvision 0.29.2`, `pillow 13.0.0`.
- [x] **Parts A + B execution state (`outputs/ab_execution_manifest.json`):**
  - `notebook.ipynb`: `24` code cells (`0` Markdown cells per user style choice), execution counts `1–24`, `0` errors, `16` inline PNG figures (`7` Part A + `9` Part B).
  - Wall time: `44.38 s` total (`24.34 s` Part B, of which `16.27 s` was raw-pixel full-SVD PCA and `3.56 s` clustering/scoring with Ward cache) — CPU/NumPy/scikit-learn runs, **not** CNN training time.
- [ ] **Final submission check (pending Part C):** Re-run full `notebook.ipynb` top-to-bottom on fresh kernel before submission; confirm ZIP contains **only** the `<= 5`-page PDF report and executed `notebook.ipynb`.
- [ ] **Reflections academic integrity:** Reflections at end of Parts A (`3` marks), B (`3` marks), and C (`4` marks) must be written **entirely in your own words** with no AI help.

---

## 3. Cross-Part Narrative Thread (How A → B → C Connect)
- **Part A → Part B (Verified):**
  - Part A's `a2_class_centroid_rmse.png` (`cat`/`dog` `0.0319`, `deer`/`frog` `0.0347` vs `airplane`/`frog` `0.1676`) and `a2_nearest_pairs.png` (blue-sky/green-grass background dominance) directly predicted what happened in Part B: both `3,072`-D raw pixels and `48`-D RGB histograms partitioned along **global brightness (`0.59` vs `0.40`) and background palette** rather than object identity (`k=2`, `ARI <= 0.017`).
- **Part A → Part C (Ready to Test):**
  - Training-only RGB normalisation (`mean = [0.4918, 0.4822, 0.4457]`, `std = [0.2469, 0.2430, 0.2613]`) and native `32×32` resolution carry forward cleanly.
  - Candidate training augmentation (`RandomHorizontalFlip(p=0.5)` + `RandomCrop(32, padding=4, padding_mode='reflect')`) directly addresses varied object framing (`a1_class_examples.png`) and fixes the black borders seen in `a3_augmentation_preview_zero_padding.png` — its validation benefit remains **to be tested** in Part C2.
- **Part B → Part C (Verified Hypotheses to Test):**
  - Part B proved that global appearance representations (`raw_pixels` PCA `99`-D and `rgb_histograms` PCA `27`-D) fail completely on spatial/fine-grained distinctions (`dog` splits `249/251`, `cat` `256/244`, `bird` `256/244` in histogram k-means; `automobile` merges into the dark-animal cluster in raw k-means). This motivates Part C's **custom CNN** to learn local spatial edge/shape filters—and flags `cat`/`dog`, `deer`/`frog`, `bird`/`cat`, and `airplane`/`ship` as key pairs to compare against Part C's eventual confusion matrix.

---

## 4. Figure Inventory & Page-Budget Tracker
*(Every figure in the PDF MUST have a figure number/caption AND a one-line takeaway. Keep PDF figures tight: ~2–3 in A, ~2–3 in B, ~3–4 in C.)*

| Part | Figure | File Ref | Priority for PDF | Draft 1-Line Takeaway (Adapt into Own Words) |
| :--- | :--- | :--- | :--- | :--- |
| A | Fig A1: 1×10 class grid | `figures/a1_class_examples.png` | **Required** | Native `32×32` CIFAR-10 images show coarse object structure alongside strong background colour and framing variation. |
| A | Fig A2: Nearest pairs (`RMSE`) | `figures/a2_nearest_pairs.png` | **High** | Visual review caught two likely within-train near-duplicates above `0.05` RMSE while flat sky/grass scenes scored lower. |
| A | Fig A3: Class centroid RMSE heatmap | `figures/a2_class_centroid_rmse.png` | **High** | Mean RGB centroids group animal classes (`cat`–`dog` `0.032`) far from sky/water vehicles (`airplane`–`frog` `0.168`). |
| A | Diagnostics (keep in notebook) | `a2_quality_distributions.png`, `a2_quality_examples.png`, `a2_ambiguity_candidates.png`, `a3_augmentation_preview.png` | Notebook / Optional | Summaries captured in `part_a.md` tables. |
| B | Fig B1: PCA variance (or 2-D scatter) | `figures/b1_pca_variance.png` / `figures/b1_pca_2d_posthoc_classes.png` | **High** | Retaining `90%` variance needs `99` pixel PCs vs `27` histogram PCs, while PC1–PC2 (`38.4%` / `31.8%`) show heavy class overlap. |
| B | Fig B2: Cluster selection sweep | `figures/b2_cluster_selection.png` | **Required/High** | Label-free silhouette peaks at `k=2` for all four representation–method pairs (`0.113–0.167`), with no `k=10` structure. |
| B | Fig B3: Class-cluster heatmap | `figures/b3_class_cluster_distributions.png` | **Required/High** | Every class splits across both clusters (`ARI <= 0.017`), separating bright sky/water scenes from darker earthy and car images. |
| B | Diagnostics (keep in notebook) | `b3_pca_cluster_projections.png`, `b3_representatives_*.png` | Notebook / Optional | `b3_pca_cluster_projections.png` shows k-means cutting vertically at `PC1 ≈ 0`; representatives illustrate brightness dominance. |
| C | Fig C1–C4: Curves, ablations, CM, errors + feature maps | `[TBD]` | `[TBD]` | `[TBD]` |

---

## 5. References Tracker (Page 5)
*(Verify exact citation details when assembling Page 5.)*
- **Dataset:** Krizhevsky, A. (2009). *Learning Multiple Layers of Features from Tiny Images*. University of Toronto. (`https://cave.cs.toronto.edu/kriz/cifar-10-python.tar.gz`)
- **Scientific & Unsupervised Stack (`outputs/environment.json`):**
  - NumPy `2.5.5`, pandas `3.1.2`, Matplotlib `3.11.2`, seaborn `0.13.2`, Pillow `13.0.0`, SciPy `1.18.1`
  - scikit-learn `1.9.1` (`StandardScaler`, `PCA`, `KMeans`, `AgglomerativeClustering`, `silhouette_score`, `adjusted_rand_score`, `normalized_mutual_info_score`)
- **Deep Learning Stack:** PyTorch `2.15.0` & torchvision `0.29.2` (transforms in Part A; planned custom `nn.Module` CNN in Part C)
- **Part C architecture/optimiser/metric references:** `[TBD — update once Part C is implemented]`

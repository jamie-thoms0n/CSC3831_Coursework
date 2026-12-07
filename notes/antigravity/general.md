# General Coursework & Report Planning Notes (`cvai_coursework_2026-1.pdf`)

> **Last Updated:** 2026-12-07 (after Codex Step 04: Phase 0 + Part A implemented and executed)  
> **Deadline:** 11th December 2026, 15:00 (NESS zip upload: `Report (PDF)` + executed `Code (ipynb)`).  
> **Current Project Status:** Phase 0 & Part A executed cleanly (`14` code cells, `0` errors); Part B and Part C remain unimplemented (`0` classifier training runs, `0` test-set classifier evaluations).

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
  - *Note for report:* Mention explicitly that **stratified** random sampling was chosen so all 10 classes stay balanced (`500 / 50 / 50` per class).
- [x] **Environment & hardware (`outputs/environment.json`, `requirements-lock.txt`):**
  - Machine: Apple M1, `8` logical CPUs, `8 GiB` unified memory (`8,589,934,592` bytes), `macOS-15.3.1-arm64`, Python `3.13.0`, `torch_threads = 4`, PyTorch `device = "mps"` (`deterministic_algorithms = true`, `deterministic_warn_only = true`).
  - Key packages: `numpy 2.5.5`, `pandas 3.1.2`, `matplotlib 3.11.2`, `seaborn 0.13.2`, `scikit-learn 1.9.1`, `scipy 1.18.1`, `torch 2.15.0`, `torchvision 0.29.2`, `pillow 13.0.0`.
- [x] **Part A execution state (`outputs/a_execution_manifest.json`):**
  - `notebook.ipynb`: `14` code cells (`0` Markdown cells per user style choice), execution counts `1–14`, `0` errors, `7` inline PNG figures.
  - Wall time: `11.35 s` (13-cell run), `12.63 s` (final 14-cell run) — Phase 0 + Part A only, **not** CNN training time.
- [ ] **Final submission check (pending Part B & Part C):** Re-run full `notebook.ipynb` top-to-bottom on fresh kernel before submission; confirm ZIP contains **only** the `<= 5`-page PDF report and executed `notebook.ipynb`.
- [ ] **Reflections academic integrity:** Reflections at end of Parts A (`3` marks), B (`3` marks), and C (`4` marks) must be written **entirely in your own words** with no AI help.

---

## 3. Cross-Part Narrative Thread (How A → B → C Connect)
- **Part A → Part B (Observed Evidence Ready):**
  - Part A's `a2_class_centroid_rmse.png` shows a clear **natural-animal vs sky/water-vehicle RGB separation**: `cat`/`dog` (`0.0319`), `deer`/`frog` (`0.0347`), `bird`/`cat` (`0.0350`), and `bird`/`horse` (`0.0354`) cluster tightly in mean pixel space, whereas `airplane`/`frog` (`0.1676`) and `ship`/`frog` (`0.1576`) sit far apart.
  - `a2_nearest_pairs.png` shows raw pixel RMSE pairs unrelated classes that share flat backgrounds (`bird 11650` vs `airplane 6738` at `0.0644` over blue sky; `bird 45320` vs `frog 49135` at `0.0675` over green grass).
  - *Expectation to test in Part B:* Unsupervised clustering on raw pixels (`3,072`-D) and 48-bin RGB histograms is likely to group images heavily by **background palette / global luminance** (sky/water vs green foliage vs road) rather than cleanly separating object categories like `cat` vs `dog`.
  - Also retain Part A's disclosure of `2` visually likely within-training near-duplicate pairs (`truck` `38226/4643`, `deer` `29738/9650`) when interpreting Part B cluster density.
- **Part A → Part C (Observed Evidence Ready):**
  - Training-only RGB normalisation (`mean = [0.4918, 0.4822, 0.4457]`, `std = [0.2469, 0.2430, 0.2613]`) standardises channel scales across `[0, 1]` pixels without validation/test leakage.
  - Preserving native `32×32×3` resolution avoids interpolation blur on already coarse objects.
  - Candidate training augmentation (horizontal flip `p=0.5` + `32×32` crop with `4 px` **reflection** padding) is directly motivated by varied object positions/orientations in `a1_class_examples.png` and avoiding the severe black border artefacts seen in `a3_augmentation_preview_zero_padding.png` — its actual validation effect remains **to be tested** in Part C.
- **Part B → Part C:** `[TBD — awaiting Part B clustering results]`

---

## 4. Figure Inventory & Page-Budget Tracker
*(Every figure in the PDF MUST have a figure number/caption AND a one-line takeaway. Part A is max 1 page, so pick only the highest-value 2–3 Part A figures for the PDF and leave the rest as executed diagnostics in `notebook.ipynb`.)*

| Part | Figure | File Ref | Priority for PDF | Draft 1-Line Takeaway (Adapt into Own Words) |
| :--- | :--- | :--- | :--- | :--- |
| A | Fig A1: 1×10 class grid | `figures/a1_class_examples.png` | **Required** | Native `32×32` CIFAR-10 images display strong background variation and limited fine detail, making coarse shape and colour dominant cues. |
| A | Fig A2: Nearest pairs (`RMSE`) | `figures/a2_nearest_pairs.png` | **High** (or combine with A2 summary) | Visual review uncovered two likely within-train near-duplicates above the `0.05` RMSE cutoff, while unrelated classes scored lower simply by sharing uniform sky or grass backgrounds. |
| A | Fig A3: Class centroid RMSE heatmap | `figures/a2_class_centroid_rmse.png` | **High** | Mean RGB centroids group animal classes tightly (closest: `cat`–`dog` at `0.032` RMSE) and separate green/brown animal scenes from blue sky/water vehicles (`airplane`–`frog` `0.168`). |
| A | Diagnostic: Quality histograms | `figures/a2_quality_distributions.png` | Notebook / compact stat table in PDF | Brightness and contrast are roughly symmetric across the `5,000` training images, whereas Laplacian variance is right-skewed (`median 0.030`, `max 0.163`). |
| A | Diagnostic: Quality extrema | `figures/a2_quality_examples.png` | Optional / Notebook | Extreme brightness, contrast, and low Laplacian variance often reflect uniform sky or dark backgrounds around recognisable objects rather than mislabelled or unusable images. |
| A | Diagnostic: Centroid-margin candidates | `figures/a2_ambiguity_candidates.png` | Notebook | Near-zero centroid margins can arise either from close-up lookalikes (`dog 7773` tying `cat`/`dog`) or unusual scenes far from every class mean (`ship 27541` at `0.231` RMSE). |
| A | Diagnostic: Reflection vs zero padding | `figures/a3_augmentation_preview.png` (vs `..._zero_padding.png`) | Optional / Notebook | Switching random-crop padding from zeros to `4 px` reflection eliminates artificial black borders while preserving recognisable object geometry. |
| B | Fig B1: 2-D PCA comparison | `[TBD]` | `[TBD]` | `[TBD]` |
| B | Fig B2: Cluster selection / comparison | `[TBD]` | `[TBD]` | `[TBD]` |
| C | Fig C1–C4: Curves, ablations, CM, errors + feature maps | `[TBD]` | `[TBD]` | `[TBD]` |

---

## 5. References Tracker (Page 5)
*(Verify exact citation details when assembling Page 5.)*
- **Dataset:** Krizhevsky, A. (2009). *Learning Multiple Layers of Features from Tiny Images*. University of Toronto. (Source URL used: `https://cave.cs.toronto.edu/kriz/cifar-10-python.tar.gz`)
- **Core Python / Scientific Stack (exact installed versions in `outputs/environment.json`):**
  - NumPy `2.5.5`, pandas `3.1.2`, Matplotlib `3.11.2`, seaborn `0.13.2`, scikit-learn `1.9.1`, SciPy `1.18.1`, Pillow `13.0.0`
  - PyTorch `2.15.0` & torchvision `0.29.2` (used for dataset utilities/transforms in Part A; planned for custom CNN in Part C)
- **Part B feature/clustering references:** `[TBD — update once Part B is implemented]`
- **Part C architecture/optimiser/metric references:** `[TBD — update once Part C is implemented]`

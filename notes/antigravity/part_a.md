# Part A: Preprocessing & EDA — Report Planning Notes (30% | Max 1 Page)

> **Last Updated:** 2026-12-07 (after Codex Step 04: `notebook.ipynb` 14 cells executed, `0` errors)  
> **Rubric:** A1 Data description & visualisation (`10`) | A2 Data quality investigation (`10`) | A3 Preprocessing pipeline & justification (`10`) | Reflection (`3/10` presentation).  
> **Page-Budget Reminder:** Part A gets **1 page maximum** (Page 1). Keep figures compact (`2–3` high-signal plots max, e.g., `a1_class_examples.png` + `a2_class_centroid_rmse.png` + `a2_nearest_pairs.png` or a compact table for quality stats) and keep all other diagnostics in `notebook.ipynb`.

---

## 1. A1 — Data Description & Visualisation

### Verified Split & Sampling (`data-splits`, `outputs/split_info.json`, `outputs/split_counts.csv`)
- **Source dataset:** Official CIFAR-10 (`60,000` colour images, `32×32×3` RGB, `uint8`, observed pixel range `0–255` in all splits; original `50,000` train / `10,000` test pools preserved).
- **Seed & method:** `SEED = 40` (sum of student ID digits). Used **stratified random sampling**:
  - Drew `5,500` (`550`/class) from the `50,000` training pool, then partitioned disjointly into **`5,000` training (`500`/class)** and **`500` validation (`50`/class)** (`train_validation_index_overlap = 0`).
  - Drew **`500` test (`50`/class)** from the `10,000` test pool.
  - All sampled images retained (`0` removals).

### Verified Training-Channel Statistics (`a1-channel-stats`, `outputs/a_channel_stats.csv`)
Computed on the **`5,000` training images only**, scaled to `[0, 1]` (`float32`), accumulated in `float64` across `(image, height, width)` with population std (`ddof=0`):

| Channel | Mean (`[0, 1]`) | Population Std (`[0, 1]`) | Vision / Data Interpretation |
| :--- | :---: | :---: | :--- |
| **R** | `0.4918` (`0.491848`) | `0.2469` (`0.246923`) | Slightly brighter mean and tighter spread than B; reflects warm skin/fur/ground tones. |
| **G** | `0.4822` (`0.482164`) | `0.2430` (`0.242982`) | Lowest spread (`0.2430`), close to R in outdoor grass/foliage and neutral scenes. |
| **B** | `0.4457` (`0.445695`) | `0.2613` (`0.261312`) | Lowest mean (`0.4457`) but **highest std (`0.2613`)** — likely driven by strong contrast between bright blue sky/water scenes (`airplane`, `ship`) and warm/dark indoor or earth scenes. |

### Class Grid Visual Inspection (`a1-class-grid`, `figures/a1_class_examples.png`, `outputs/a_example_indices.csv`)
- **Rule compliance:** 2×5 grid showing **exactly 1 example per class** (10 images total), selected with `np.random.default_rng(40)` and plotted at native `32×32` without smoothing.
  - Official train indices: `airplane=6313`, `automobile=41859`, `bird=7552`, `cat=49478`, `deer=4263`, `dog=15130`, `frog=5268`, `horse=41473`, `ship=36650`, `truck=30637`.
- **Visual observations from `figures/a1_class_examples.png`:**
  - Fine surface texture is heavily pixelated at `32×32` (e.g., `bird 7552` against a brown fence, `frog 5268` camouflaged body on white background, `dog 15130` dark-brown/white face close-up).
  - Framing and scale vary sharply across classes: tight head/face crops (`cat`, `deer`, `dog`, `horse`) vs full-body/scene views (`airplane`, `automobile`, `ship`, `truck`).
  - Background colours carry strong spurious cues (clouds/sky for `airplane`, flat sea/horizon for `ship`, foliage for `cat`/`deer`).

---

## 2. A2 — Data Quality Investigation (Quantitative + Visual)

### A. Exact & Near-Duplicate Audit (`a2-exact-duplicates`, `a2-near-duplicates`, `a2-pair-grid`)
- **Exact duplicates (`outputs/a_exact_duplicates.json`):** SHA-256 + pixel-equality check found **`0` within-training pairs** and **`0` train/test pairs**.
- **Near-duplicate numerical screen (`outputs/a_near_duplicates.json`, `outputs/a_nearest_pairs.csv`):**
  - Metric: per-value RMSE over `3,072` `[0, 1]` RGB values (`float64`), fixed predeclared screening threshold `RMSE <= 0.05` (`~12.75` intensity levels out of `255`).
  - Pairs checked: **`12,497,500`** distinct within-training pairs (`5000 × 4999 / 2`) and **`2,500,000`** train/test pairs (`5000 × 500`).
  - **Threshold counts (`RMSE <= 0.05`):** **`0` within-training** (`min = 0.066121`, `max = 0.925540`) and **`0` train/test** (`min = 0.064411`, `max = 0.908875`).
- **Visual inspection of closest pairs (`figures/a2_nearest_pairs.png`, `outputs/a_visual_pair_review.csv`) — CRITICAL FINDING:**
  1. `train 38226 (truck)` vs `train 4643 (truck)` — `RMSE = 0.066121`: **Visually the same red-and-white fire truck** from a slightly shifted/zoomed angle (**likely near-duplicate missed by `0.05` threshold**).
  2. `train 45320 (bird)` vs `train 49135 (frog)` — `RMSE = 0.067491`: **Distinct animals** sharing a large olive-green grass background.
  3. `train 29738 (deer)` vs `train 9650 (deer)` — `RMSE = 0.067683`: **Visually the same meadow/bush scene and deer** with slight pose/camera shift (**second likely near-duplicate missed by `0.05` threshold**).
  4. `train 11650 (bird)` vs `test 6738 (airplane)` — `RMSE = 0.064411` (**lowest overall RMSE**): **Distinct objects** (tiny silhouette vs small plane), low RMSE purely because ~90% of pixels are uniform blue sky.
  5. `train 21710 (ship)` vs `test 3912 (ship)` (`RMSE = 0.069694`) and `train 9664 (ship)` vs `test 3912 (ship)` (`RMSE = 0.076263`): **Distinct ships** sharing a flat grey-sky / grey-sea horizon layout.
- **Interpretation & ambiguity:** Raw pixelwise RMSE has **two opposite failure modes** at `32×32`: (1) small camera shifts/crops misalign edges and push genuine near-duplicates above `0.05`, and (2) large uniform sky/water/grass backgrounds pull completely unrelated images down to `~0.064–0.070`. Therefore, **do NOT claim "no near-duplicates"** in the report—state clearly that `0` candidates fell below `0.05`, while visual inspection of the top-3 shortlist identified `2` likely within-train near-duplicates and `0` confirmed train/test duplicates (noting that shortlisting top-3 pairs is not an exhaustive perceptual-hash guarantee).

### B. Brightness, Contrast & Sharpness Outliers (`a2-quality-metrics`, `a2-quality-plots`)
- **Definitions (`[0, 1]` grayscale `0.299R + 0.587G + 0.114B`):** `brightness` = image mean; `contrast` = image population std; `sharpness` = variance of grayscale Laplacian (`reflect` boundary).
- **Summary across `5,000` training images (`outputs/a_quality_summary.csv`, `figures/a2_quality_distributions.png`):**
  - **Brightness:** `mean = 0.4809`, `std = 0.1227` (`ddof=1`), `median = 0.4739`, range `0.0771 – 0.9894` (symmetric bell-like distribution; 1st/99th thresholds `0.2132` / `0.7926`).
  - **Contrast:** `mean = 0.1957`, `std = 0.0599`, `median = 0.1945`, range `0.0307 – 0.4206` (symmetric; 1st percentile `0.0683`).
  - **Laplacian variance:** `mean = 0.0340`, `std = 0.0195`, `median = 0.0303`, IQR `0.0197 – 0.0441`, range `0.000903 – 0.1630` (**noticeably right-skewed**; 1st percentile `0.00493`).
- **Tail flags:** `50` images in each 1% tail (`low_brightness`, `high_brightness`, `low_contrast`, `low_sharpness`); **`175` distinct images (`3.5%`)** triggered at least one flag (by construction, not measured defect prevalence).
- **Visual check of the 4 extrema (`figures/a2_quality_examples.png`, `outputs/a_quality_examples.json`):**
  - Min brightness (`automobile 44674`, `0.0771`): dark car front-on in near-black surroundings — **still recognisable**.
  - Max brightness (`airplane 9881`, `0.9894`): thin pale plane against near-white sky — **low foreground mass, still plausible**.
  - Min contrast (`airplane 26723`, `0.0307`): dark plane over muted teal background — **low foreground/background contrast**.
  - Min sharpness (`bird 11650`, `0.000903`): tiny bird silhouette against mostly empty blue sky — **low Laplacian variance here reflects sparse foreground/flat sky rather than optical blur** (crucial nuance!).

### C. Lookalike Classes & Centroid-Margin Ambiguity Screen (`a2-class-similarity`, `a2-ambiguity-screen`)
- **Inter-class centroid RMSE (`figures/a2_class_centroid_rmse.png`, `outputs/a_class_pair_ranking.csv`):**
  - Computed RMSE between the `10` class mean images (`32×32×3` `[0, 1]`).
  - **Closest pairs:** `cat`–`dog` (`0.0319`), `deer`–`frog` (`0.0347`), `bird`–`cat` (`0.0350`), `bird`–`horse` (`0.0354`), `cat`–`deer` (`0.0384`).
  - **Road-vehicle pair:** `automobile`–`truck` (`0.0694`, rank 18/45; closer than most animal-vs-vehicle pairs, though `automobile`–`bird` is slightly closer at `0.0678`).
  - **Sky/water pair:** `airplane`–`ship` (`0.0605`, rank 14/45).
  - **Most distant pairs:** `airplane`–`frog` (`0.1676`), `ship`–`frog` (`0.1576`), `airplane`–`deer` (`0.1504`), `deer`–`ship` (`0.1500`).
  - *Vision explanation:* The heatmap splits clearly into an **earthy/natural animal block** (`bird`, `cat`, `deer`, `dog`, `frog`, `horse` all within `0.032–0.067` of each other) vs **blue/grey sky-and-water vehicles** (`airplane`, `ship`). Note that `deer`–`frog` (`0.0347`) is closer than `deer`–`horse` (`0.0523`) because mean centroids capture shared green/brown foliage rather than shape!
- **Image-level centroid margin (`outputs/a_ambiguity_summary.json`, `figures/a2_ambiguity_candidates.png`):**
  - Relative margin `(d2 - d1) / d2`: `mean = 0.0454`, `median = 0.0345`, 1st-percentile cutoff `0.000594` (`50` flagged).
  - Visual review of the `6` lowest-margin images reveals **two distinct causes**:
    1. *Genuine visual closeness in appearance:* `dog 7773` (close-up beige fluffy face tying `cat`/`dog` at `0.1596` RMSE, margin `0.000013`) and camouflaged `frog` images (`41722`, `13589`, `3106` matching `bird`/`cat`/`deer` foliage).
    2. *High-RMSE background/composition outliers:* `ship 27541` (`nearest=automobile, second=dog`, margin `0.0000005`, `first_rmse=0.2308`) and `ship 38715` (`truck/ship`, `first_rmse=0.2739`) are clearly ships visually, but because they are far from *every* class centroid, two unrelated centroids sit at almost identical distance.

---

## 3. A3 — Preprocessing Pipeline & Evidence Links (`outputs/a_preprocessing.json`, `outputs/a_preprocessing_evidence.csv`)

| Pipeline Step | Exact Implementation | Linked EDA Evidence (A1/A2) | Link to Parts B & C |
| :--- | :--- | :--- | :--- |
| **Keep native resolution** | `32×32×3` RGB (no resizing) | Native images already show coarse detail (`a1_class_examples.png`); upsampling adds compute without new detail. | Keeps raw pixel dim `3,072` in Part B and lightweight `32×32` CNN inputs in Part C. |
| **Training-only channel normalisation** | Scale `[0, 255] → [0, 1]`, subtract `mean=[0.4918, 0.4822, 0.4457]`, divide `std=[0.2469, 0.2430, 0.2613]` | Measured R/G/B channel offset & slightly higher B variance (`a_channel_stats.csv`). Verified normalised train `mean ≈ 0`, `std ≈ 1`. | Reused identically on val/test (zero leakage). Distinct from Part B's per-feature `StandardScaler` before PCA. |
| **Retain all `5,000` training images** | `0` deletions (`500`/class preserved) | `0` exact duplicates; extrema in `a2_quality_examples.png` remain valid objects (`automobile 44674`, `bird 11650`, `ship 27541`). Only `2` likely near-duplicates in shortlist. | Preserves class balance; discloses slight within-train redundancy when interpreting Part B clusters and Part C generalisation. |
| **Candidate training augmentation (Part C only)** | `RandomHorizontalFlip(p=0.5)` + `RandomCrop(32, padding=4, padding_mode='reflect')` | Objects vary in left/right orientation and framing (`a1_class_examples.png`). Initial default zero-padding preview (`a3_augmentation_preview_zero_padding.png`) created harsh `4 px` black borders (`~23%` area), so switched to `reflect` (`a3_augmentation_preview.png`). | **Not** used in Part B, Part C baseline, or val/test. Benefit is a **hypothesis to test** in Part C2 (`Augmentation only` vs baseline); watch for minor boundary mirroring (`automobile`, `airplane`) or edge clipping (`deer`). |
| **Deterministic val/test transforms** | `ToTensor` + train channel normalisation only | Held-out evaluation sets must remain fixed and unperturbed. | Ensures valid comparison across Part C experiments and single test run. |

---

## 4. Candidate Claims & Draft One-Line Figure Takeaways
*(Adapt into your own words for Page 1 of the report; every figure in the PDF needs a caption + 1-line takeaway.)*

- **Suggested Page-1 Figure Selection (to fit comfortably in 1 page):**
  1. `figures/a1_class_examples.png` *(required by A1)*
  2. `figures/a2_class_centroid_rmse.png` *(compact visual summary of A2 lookalike structure)*
  3. `figures/a2_nearest_pairs.png` *(or crop/show top 3–4 pairs if space is tight — directly illustrates both the missed near-duplicates and the sky/grass background trap)*
  *(Put quality distribution numbers + A3 evidence mapping in compact tables/text; keep `a2_quality_examples.png`, `a2_ambiguity_candidates.png`, and `a3_augmentation_preview.png` as executed diagnostics in `notebook.ipynb`, or swap one in only if layout fits cleanly on 1 page.)*
  - *Minor figure polish note:* In `figures/a3_augmentation_preview.png`, the `"Augmented"` subplot titles sit very close to the bottom of Row 1; if you embed that figure in the PDF, keep `a3_augmentation_preview_zero_padding.png`'s cleaner row-label spacing in mind.

- **Draft One-Line Takeaways (adapt into your own prose):**
  - **Fig (`a1_class_examples.png`):** *At native `32×32` resolution, single examples per class already show coarse object boundaries alongside strong background colour and framing differences.*
  - **Fig (`a2_nearest_pairs.png`):** *Pixelwise RMSE missed two likely within-train near-duplicates above `0.05` (`0.066–0.068`) while ranking unrelated sky and grass scenes closer (`0.064–0.067`).*
  - **Fig (`a2_class_centroid_rmse.png`):** *Mean RGB centroids cluster natural animals tightly (`cat`–`dog` `0.032` RMSE) while separating green/brown animal classes from blue sky/water vehicles (`airplane`–`frog` `0.168`).*
  - **Fig (`a2_quality_distributions.png`, if used):** *Training brightness and contrast are symmetric across `5,000` images, whereas right-skewed Laplacian variance highlights low-texture sky backgrounds as well as edge-poor images.*
  - **Fig (`a3_augmentation_preview.png`, if used):** *Replacing zero padding with `4 px` reflection padding removes artificial black borders during random crops while preserving object recognisability.*

---

## 5. Rubric & Rule Checks (Part A)
- [x] **Seed & split documented:** `SEED = 40`, stratified `5,000 / 500 / 500` (`500 / 50 / 50` per class), `0` overlap.
- [x] **A1 items complete:** Per-class counts, `32×32×3` size, training RGB means/stds, and **only 1 example per class** in `a1_class_examples.png`.
- [x] **A2 quantitative checks complete:** Exact SHA-256 + pixel equality, chunked raw RMSE across `12,497,500` train/train and `2,500,000` train/test pairs, brightness/contrast/Laplacian-variance summary + 1% tail flags, 10×10 centroid RMSE ranking, and centroid-margin screening.
- [x] **A3 pipeline linked to evidence & no leakage:** Normalisation fit on training only; val/test deterministic; augmentation (`reflect` crop + flip) explicitly justified from `a3_augmentation_preview_zero_padding.png` vs `a3_augmentation_preview.png`.
- [ ] **Report prose guardrails when writing Page 1:**
  - Do **NOT** write "there are no near-duplicates" — explicitly disclose the `2` likely within-train pairs (`truck 38226/4643`, `deer 29738/9650`) caught visually above `RMSE = 0.05`.
  - Do **NOT** claim low Laplacian variance = blurry photos (explain `bird 11650` flat-sky example), nor claim low centroid margin = mislabelled images (`ship 27541` is clearly a ship, just far from all centroids).

---

## 6. Factual Notes for Your Own Reflection (Human-Only Writing)
*(Factual prompts only — write your Part A reflection paragraph completely in your own words without AI help.)*
- **What surprised / challenged the pixel-level audit:**
  - Predeclared `RMSE <= 0.05` returned `0` candidates, yet visual review caught `2` likely same-scene duplicates (`truck 38226/4643` at `0.0661`, `deer 29738/9650` at `0.0677`) shifted by a few pixels, while flat blue-sky (`bird 11650` vs `airplane 6738` at `0.0644`) scored lower RMSE.
  - Default `RandomCrop` zero padding produced stark `4 px` black strips (`a3_augmentation_preview_zero_padding.png`), forcing a switch to `padding_mode='reflect'` (which avoids black borders but introduces slight edge mirroring/cropping).
  - Simple global metrics (Laplacian variance, centroid RMSE margin) conflated background uniformity/unusual framing with blur or ambiguity.
- **What could be done differently & downstream effects on B and C:**
  - Using perceptual hashing / SSIM or spatial-shift-tolerant similarity in A2 might catch shifted near-duplicates better than unaligned pixel RMSE.
  - Keeping the `2` likely near-duplicate training pairs slightly increases train-set redundancy for Part B density and Part C overfitting (worth watching in C2).
  - Background colour dominance observed in `a2_class_centroid_rmse.png` foreshadows weak semantic separation in Part B's pixel/histogram space and potential sky/animal confusions in Part C.

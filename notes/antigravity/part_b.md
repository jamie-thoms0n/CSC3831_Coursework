# Part B: Unsupervised Learning — Report Planning Notes (30% | Max 1 Page)

> **Last Updated:** 2026-12-07 (after Codex Step 06: Part B implemented, executed, and verified; `notebook.ipynb` cells `15–24`, `0` errors)  
> **Rubric:** B1 Features & dimensionality reduction (`10`) | B2 Clustering & choosing `k` (`10`) | B3 Evaluation & interpretation of clusters (`10`) | Reflection (`3/10` presentation).  
> **Page-Budget Reminder:** Part B gets **1 page maximum** (Page 2, starting on a new page). Pick `2–3` high-signal figures (or compact 2-panel figures like `b1_pca_variance.png` + `b2_cluster_selection.png` + `b3_class_cluster_distributions.png` or `b1_pca_2d_posthoc_classes.png`) and keep representative grids/projections as notebook evidence.

---

## 1. B1 — Feature Representations & PCA Dimensionality Reduction (`b1-features`, `b1-pca`, `b1-variance-plot`)

### Representations Compared (Same `5,000` Training Images, Fixed Order, `SEED = 40`)
1. **Raw Pixels (`raw_pixels`):**
   - Part A channel-normalised `32×32×3` images flattened to **`3,072` features** (`float64`), then standardised per coordinate with a training-fitted `StandardScaler` (`0` constant features removed; verified post-scaler mean `≈ 0`, std `≈ 1` within `1e-10`).
   - *Note:* Per-coordinate `StandardScaler` gives every pixel position equal variance (unlike channel-wise CNN normalisation), keeping spatial layout intact while remaining completely sensitive to pixel shifts and background luminance.
2. **RGB Histograms (`rgb_histograms`):**
   - Built on original `[0, 1]` images (before channel normalisation): **`16` equal-width bins per R/G/B channel** (`[0, 0.0625, ..., 1]`), each channel divided by `1,024` pixels so each channel sums to `1` (48-vector sums to `3`), concatenated to **`48` features**, followed by a separate training-fitted `StandardScaler` (`0` constant features).
   - *Design contrast:* Completely discards spatial arrangement (`cat` vs `dog` shape/edges) and captures only global colour distribution. *(No pretrained network was used—if you want to compare against a pretrained embedding later, remember the brief requires naming the exact network and its pretraining dataset.)*

### PCA Compression (`whiten=False`, full SVD, `random_state=40`, Rule: smallest `#` PCs with cumulative variance `>= 90%`)

| Representation | Original Dim | Retained PCs (`>=90%`) | `(k-1)` Cum. Var | Retained Cum. Var | PC1 Var | PC2 Var | **2-D Plot Var (PC1+PC2)** | PCA Fit Time |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **`raw_pixels`** | `3,072` | **`99`** | `89.96%` (`0.899555`) | **`90.04%`** (`0.900353`) | `27.06%` | `11.34%` | **`38.41%`** | `16.10 s` |
| **`rgb_histograms`** | `48` | **`27`** | `89.79%` (`0.897910`) | **`90.60%`** (`0.906042`) | `17.79%` | `13.96%` | **`31.75%`** | `0.012 s` |

- **Visual inspection of `figures/b1_pca_variance.png`:**
  - Raw pixels rise steeply at the start (`PC1` alone captures `27.06%`, `PC1+PC2 = 38.41%`, first `25` PCs capture `~77%`) because adjacent CIFAR-10 pixels are strongly spatially correlated and share global brightness/sky-ground gradients—then the curve flattens into a long tail (`99` PCs needed for `90%`, vs `3,072` original dims = `~31×` compression).
  - RGB histograms start lower (`PC1 = 17.79%`, `PC1+PC2 = 31.75%`) and climb more steadily across `27` of `48` components (`~1.8×` compression), because `16` bins per channel already represent smoother, less redundant colour-band distributions (with `3` linear sum constraints making the last few components near-zero).
- **Visual inspection of `figures/b1_pca_2d_posthoc_classes.png` (Post-hoc true labels overlaid for display ONLY):**
  - Both 2-D scatter plots show **heavy overlap across all 10 classes**, with one subtle tendency: blue (`airplane`) and olive-yellow (`ship`) points appear slightly more toward the positive `PC1` tail in raw pixels and negative `PC1` / lower-left in histograms, while green/pink/purple (`bird`, `frog`, `deer`) sit toward the opposite `PC1` region.
  - **Crucial report distinction:** State explicitly that the 2-D plot only shows **`38.41%`** (raw) and **`31.75%`** (histograms) of variance—so 2-D overlap proves low-rank 2-D separability is weak, while actual clustering ran in **`99`-D** and **`27`-D** retained space.

---

## 2. B2 — Clustering & Label-Free `k` Selection (`b2-clustering`, `b2-selection-freeze`)

- **Strict label exclusion verified:** AST check confirmed cells `b1-features` through `b2-selection-freeze` never touch `y_train`, val/test data, or class names. Settings and assignment hashes were frozen (`outputs/b_selection_frozen.json`) before labels entered in `b3-external-evaluation`.
- **Methods & Sweep:** **`k = 2..15`** (`56` fits total):
  1. **`k`-means:** `init='k-means++'`, `n_init=10`, `max_iter=300`, `algorithm='lloyd'`, `random_state=40`.
  2. **Ward agglomerative clustering:** Euclidean metric, Ward linkage (cached tree).
  - **Label-free selection rule:** Maximise mean silhouette on the same fixed `1,000`-row seed-40 training sample (`outputs/b_silhouette_sample.csv`); all `56` fits had all `k` clusters populated on the `1,000` sample (zero fallback needed). K-means inertia plotted only as descriptive secondary evidence.

### Selected Models (`k = 2` in ALL Four Comparisons)

| Representation | Method | Selected `k` | Silhouette (`1,000` sample) | Next-Best `k` (Silh.) | Cluster Sizes (`5,000` total) | Post-Hoc ARI | Post-Hoc NMI |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`raw_pixels`** | `kmeans` | **`2`** | **`0.1658`** (`0.165767`) | `k=3` (`0.1184`) | `[2096, 2904]` | **`0.0173`** | **`0.0313`** |
| **`raw_pixels`** | `ward` | **`2`** | **`0.1671`** (`0.167103`) | `k=4` (`0.0755`) | `[3844, 1156]` | `0.0040` | `0.0120` |
| **`rgb_histograms`** | `kmeans` | **`2`** | **`0.1277`** (`0.127690`) | `k=4` (`0.1234`), `k=6` (`0.1231`) | `[2491, 2509]` | `0.0094` | `0.0167` |
| **`rgb_histograms`** | `ward` | **`2`** | **`0.1129`** (`0.112855`) | `k=3` (`0.0983`), `k=6` (`0.0906`) | `[2325, 2675]` | `0.0075` | `0.0134` |

- **Visual inspection of `figures/b2_cluster_selection.png`:**
  - **Raw pixels:** Both k-means and Ward drop sharply right after `k=2` (`0.166/0.167` down to `0.118/0.072` at `k=3`) and decline almost monotonically out to `k=15` (`0.048/0.026`). Inertia decreases smoothly with **no sharp elbow**—confirming raw pixel vectors form one continuous cloud split most cleanly only into 2 coarse halves, with no natural 10-cluster structure.
  - **RGB histograms:** Silhouettes are much flatter between `k=2..6` (`k-means`: `0.128` at `k=2`, `0.123` at `k=4`, `0.123` at `k=6`; `Ward`: local bump `0.091` at `k=6`) before dropping steeply at `k=7`. That near-tie at `k=2/4/6` means `k=2` won narrowly under the declared max-silhouette rule on this `1,000`-row sample, and small colour-palette subclusters around `k=4–6` are nearly as cohesive (without any peak near `k=10`).
  - **Caution across metrics/representations:** Raw Ward got a slightly higher silhouette (`0.1671`) than raw k-means (`0.1658`) solely by splitting off a smaller bright tail (`[3844, 1156]`), yet scored `4×` worse ARI (`0.0040` vs `0.0173`). Also, raw-pixel (`99`-D) vs histogram (`27`-D) silhouettes are on different geometric scales and must not be compared naively as "better feature quality."

---

## 3. B3 — Post-Selection Interpretation & Links to Parts A and C (`b3-*`)

### What the `k = 2` Clusters Actually Capture (Visual + Quantitative Proof)
1. **`figures/b3_pca_cluster_projections.png` reveals the split axis directly:**
   - In **both** `raw_pixels: kmeans` and `rgb_histograms: kmeans`, the cluster boundary in PC1–PC2 is an **almost vertical straight line near `PC1 ≈ 0`**! By contrast, Ward's `k=2` boundaries overlap horizontally across `PC1` (driven by variance in the remaining `97`/`25` retained PCs).
2. **Post-hoc appearance stats confirm a brightness/luminance split (`outputs/b_cluster_appearance.csv`):**
   - `raw_pixels / kmeans`: Cluster 0 (`2,096`) mean brightness **`0.590`** (`mean R/G/B = 0.591/0.591/0.578`) vs Cluster 1 (`2,904`) **`0.402`** (`0.420/0.404/0.350`). Notice Cluster 1 has noticeably lower blue (`0.350` vs `0.578`) — darker, warmer/greener outdoor scenes!
   - `raw_pixels / ward`: Splits off an even brighter tail Cluster 1 (`1,156`, mean brightness **`0.636`**, `mean B = 0.619`) vs a huge darker/mid-tone bulk Cluster 0 (`3,844`, mean brightness **`0.434`**).
   - `rgb_histograms / kmeans`: Cluster 0 (`2,491`) mean brightness **`0.389`** vs Cluster 1 (`2,509`) **`0.572`**.
   - `rgb_histograms / ward`: Cluster 0 (`2,325`) mean brightness **`0.572`** vs Cluster 1 (`2,675`) **`0.401`**.
   - Meanwhile `mean_contrast` (`0.185–0.211`) and `mean_laplacian_variance` (`0.033–0.036`) barely vary between clusters—confirming **global brightness & blue-vs-earth tone, not sharpness/edges, drives the unsupervised clusters**.

### Class Grouping, Splitting & Trap Warnings (`figures/b3_class_cluster_distributions.png`, `outputs/b_class_structure.csv`)
- **All 10 classes populate both clusters in every model** (`clusters_present = 2` everywhere), explaining the near-zero ARI (`0.004–0.017`) and NMI (`0.012–0.031`). Neither pixels nor RGB histograms recover CIFAR-10's semantic classes.
- **Which classes group together (and why, linking back to Part A):**
  - **`raw_pixels / kmeans`:**
    - *Bright/sky-grey Cluster 0:* **`airplane` (`70.8%`, `354/500`)**, **`ship` (`63.8%`, `319/500`)**, and weakly **`truck` (`54.6%`, `273/500`)** (bright sky/road/cab backgrounds).
    - *Darker/earthy Cluster 1:* **`frog` (`77.8%`, `389/500`)**, **`deer` (`71.6%`, `358/500`)**, **`dog` (`67.6%`, `338/500`)**, **`cat` (`64.0%`, `320/500`)**, **`bird` (`62.4%`, `312/500`)**, **`horse` (`62.0%`, `310/500`)** — **AND `automobile` (`64.6%`, `323/500`)**!
    - *Important claim check:* Because `automobile` (`64.6%`) groups with the animals (dark road/undercarriage/shadow tones) while `truck` (`54.6%`) leans toward `airplane`/`ship`, **do NOT describe this as an "animal vs vehicle" split**—it is a bright-background vs dark/earthy-tone split!
  - **`rgb_histograms / kmeans`:**
    - Still pulls bright-sky/water classes together into Cluster 1 (`airplane 72.4%`, `ship 68.6%`) and `frog` (`64.0%`), `automobile` (`60.4%`), `deer` (`57.2%`) into Cluster 0—**but completely splits `dog` (`249/251`, entropy `1.000` bits!), `bird` (`256/244`, `1.000` bits), `cat` (`256/244`, `1.000` bits), and `truck` (`262/238`, `0.998` bits) down the middle**. Losing spatial layout destroys the weak vehicle/animal separation that raw pixels still had.
  - **`raw_pixels / ward`:** Puts `55.8%–85.4%` of *every* class into Cluster 0 (`3,844` images), inflating cross-class coassignment scores (`deer`–`frog` `0.734`, `automobile`–`frog` `0.731`) purely via cluster-size imbalance.
- **Representative images (`b3_representatives_*.png`) — visual takeaways & trap to avoid:**
  - `raw_pixels / kmeans` Cluster 0 centrals (`ship 9648`, `airplane 23732`, `frog 8474`) all have **uniform light-grey/beige backgrounds** (even the frog!), whereas Cluster 1 centrals (`frog 23479`, `frog 47071`, `deer 6173`) sit on **dark green/brown foliage**.
  - `raw_pixels / ward` Cluster 1 centrals (`ship 41434`, `ship 9648`, `cat 29810`) show how a pale-blue background pulls a ginger `cat` into the bright `ship` cluster.
  - **CRITICAL TRAP in `rgb_histograms / kmeans`:** Cluster 1's 3 closest centrals are all pale-patched `dog`s (`27903`, `48048`, `10597`), yet `dog` is actually split `249/251` across the two clusters (`50.2%` dominant)! Never mistake 3 central samples for cluster purity. (Also note pale dogs `27903` and `48048` recur as central images in both histogram models.)

### Implications for Part C (Supervised Custom CNN)
1. **Why unsupervised global representations fail here & what Part C needs:** Both `3,072`-D raw pixels and `48`-D colour histograms under PCA + Euclidean clustering partition CIFAR-10 mostly by **global luminance and background palette** (`0.59` vs `0.40` brightness) rather than object structure (`ARI <= 0.017`). Even adding `48`-bin histograms loses spatial context and splits `cat`/`dog`/`bird` `~50/50`. This strongly motivates Part C's **convolutional neural network** learning local spatial edge/shape filters hierarchically across channels.
2. **Hypotheses / class pairs to monitor in Part C (without forcing agreement):**
   - Look at whether Part C's CNN learns to overcome global-brightness/background reliance (`airplane` vs `ship` coassignment `0.557` raw k-means / `0.583` hist k-means; `deer` vs `frog` `0.620` raw k-means) and whether fine-grained local shape classes that collapsed in Part B (`cat` vs `dog`, `automobile` vs `truck`) remain the top CNN confusions.
   - Because Part A/B showed strong background-brightness bias, Part C2's **random crop + horizontal flip augmentation** is a clear validation test for whether spatial jitter helps break background/position overfitting.

---

## 4. Candidate Claims & Draft One-Line Figure Takeaways
*(Page 2 max = 1 page; adapt into your own words and ensure every figure in the PDF has a caption + 1-line takeaway.)*

- **Suggested Page-2 Figure Selection (pick 2–3 compact panels to fit 1 page):**
  1. `figures/b1_pca_variance.png` *(or `figures/b1_pca_2d_posthoc_classes.png` — shows PCA retention & 2-D overlap)*
  2. `figures/b2_cluster_selection.png` *(shows label-free silhouette sweep selecting `k=2` + inertia curves across all 56 fits)*
  3. `figures/b3_class_cluster_distributions.png` *(shows exact per-class proportions across clusters for all 4 models—much higher information density for 1 page than the 4 representative grids; optionally pair with `b3_pca_cluster_projections.png` if layout fits)*

- **Draft One-Line Takeaways (adapt into your own prose):**
  - **Fig (`b1_pca_variance.png`):** *Retaining 90% variance compresses 3,072 raw pixels to 99 PCs (90.0%) and 48 histogram bins to 27 PCs (90.6%), while PC1–PC2 capture only 38.4% and 31.8% respectively.*
  - **Fig (`b1_pca_2d_posthoc_classes.png`):** *In the top two PCs of both raw pixels and RGB histograms, all 10 CIFAR-10 classes overlap heavily with only weak sky-versus-foliage separation.*
  - **Fig (`b2_cluster_selection.png`):** *Maximising label-free silhouette selects `k=2` across all four representation–method pairs (`0.113–0.167`), with no elbow or silhouette peak near `k=10`.*
  - **Fig (`b3_pca_cluster_projections.png`):** *K-means partitions both feature spaces almost vertically along `PC1 ≈ 0` (global brightness), whereas Ward cuts across higher PCs and creates an unbalanced raw-pixel split.*
  - **Fig (`b3_class_cluster_distributions.png`):** *Every CIFAR-10 class splits across both clusters (`ARI <= 0.017`), grouping bright-background planes/ships apart from darker earthy animals and cars.*

---

## 5. Rubric & Rule Checks (Part B)
- [x] **B1 complete:** Compared raw pixels (`3,072`-D) vs RGB histograms (`48`-D); `StandardScaler` + PCA (`99` and `27` PCs for `>=90%` variance) explained; 2-D PC1/PC2 plot distinguished from `99`-D/`27`-D clustering space. *(No pretrained network used, so no model/dataset disclosure required—verify if you ever add an embedding extension.)*
- [x] **B2 complete:** Compared `k`-means and Ward agglomerative clustering across `k = 2..15` (`56` fits) using label-free silhouette on a fixed `1,000`-row sample.
- [x] **LABEL LEAKAGE CHECK PASSED:** AST check + frozen manifest (`outputs/b_selection_frozen.json`) confirm `y_train` never entered feature scaling, PCA, or `k` selection; labels entered only in `b3-external-evaluation` after settings/assignments were frozen.
- [x] **B3 complete:** Post-hoc ARI/NMI, full `2×10` contingency tables, class entropy/coassignment, brightness/RGB cluster summaries, representative grids, and concrete Part C links documented.
- [ ] **Report prose guardrails when writing Page 2:**
  - Do **NOT** claim the 2-D PCA plot proves clusters/classes overlap in all `99` or `27` dimensions—note it shows `38.41%` / `31.75%` of variance.
  - Do **NOT** interpret `b3_representatives_rgb_histograms__kmeans.png` (3 pale dogs in Cluster 1) as Cluster 1 being a "dog cluster"—`dog` splits `249/251`.
  - Do **NOT** call raw k-means an "animal vs vehicle" split (`automobile` is `64.6%` in the animal-dominated dark cluster).

---

## 6. Factual Notes for Your Own Reflection (Human-Only Writing)
*(Factual prompts only — write your Part B reflection paragraph completely in your own words without AI help.)*
- **What the results revealed about CIFAR-10 & unsupervised limits:**
  - Under linear PCA (`90%` variance) and Euclidean clustering, global brightness (`0.59` vs `0.40`) and background colour dominated object identity (`ARI <= 0.017`), collapsing `k` to `2` rather than `10`.
  - Removing spatial structure via `48`-bin RGB histograms failed to separate texture/shape classes (`dog`, `cat`, `bird` each split `~50/50`) and showed shallow near-ties across `k=2, 4, 6`.
  - Single-seed (`40`), single `1,000`-row silhouette scoring (`fixed_1000`), and Ward's asymmetric cluster sizes (`3,844 / 1,156`) show how sensitive unsupervised partitions are to metric/linkage choice.
- **Concrete next steps you could note:**
  - Trying nonlinear/density clustering (e.g., cosine metric, HDBSCAN/DBSCAN, or spectral clustering) or pretrained convolutional/self-supervised embeddings (permitted in Part B if named + training data stated) vs hand-crafted colour histograms.

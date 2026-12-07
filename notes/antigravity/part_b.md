# Part B: Unsupervised Learning — Report Planning Notes (30% | Max 1 Page)

> **Last Updated:** 2026-12-07 (Part A executed; **Part B code not implemented or run yet**)  
> **Rubric:** B1 Features & dimensionality reduction (`10`) | B2 Clustering & choosing `k` (`10`) | B3 Evaluation & interpretation of clusters (`10`) | Reflection (`3/10` presentation).

---

## 0. Verified Inputs & Handoff from Part A (`notebook.ipynb` / `notes/codex/part_b.md`)
*All Part B clustering numbers remain `[TBD / not yet executed]`, but the exact Part A dataset and EDA priors are now locked in:*
- **Fixed dataset for Part B:** `5,000` training images (`500`/class), `SEED = 40`, `0` removals (`outputs/split_indices.npz`). Validation (`500`) and test (`500`) stay untouched.
- **Planned Part B scope (`plan.md`, not yet run):**
  - **Representation 1:** Flattened Part A normalised raw pixels (`3,072` features) + training-fitted `StandardScaler`.
  - **Representation 2:** `48`-D RGB histograms (`16` equal-width bins per channel over `[0, 1]`, normalised by pixel count per channel) + `StandardScaler`. *(Pretrained embeddings/DBSCAN remain optional extensions in `plan.md`; if added later, remember to name the exact network + its pretraining dataset.)*
  - **PCA:** Fit separately per representation; keep smallest `#` components reaching `>= 90%` cumulative explained variance; plot 2-D PC1/PC2 displays separately from clustering dimensions.
  - **Clustering:** `k`-means (`n_init=10`, `random_state=40`) and Ward agglomerative clustering (Euclidean), `k = 2..15`, choosing `k` strictly **without labels** by maximising mean silhouette on a fixed `1,000`-row seed-selected subset (ties -> smaller `k`).
- **Hypotheses from Part A to check when Part B runs:**
  - Part A's `a2_class_centroid_rmse.png` found `cat`/`dog` (`0.0319`), `deer`/`frog` (`0.0347`), `bird`/`cat` (`0.0350`), and `bird`/`horse` (`0.0354`) tightly clustered in mean RGB space, while `airplane`/`frog` (`0.1676`) and `ship`/`frog` (`0.1576`) were furthest apart.
  - Part A's `a2_nearest_pairs.png` showed uniform blue sky (`bird`/`airplane`) and green grass (`bird`/`frog`) driving low pixel distances.
  - **What to watch in Part B:** Do raw-pixel PCA/clusters and 48-D RGB histogram clusters mostly recover **background/colour regimes** (sky/water vs green/brown earth vs vehicles) and yield an optimal `k` far below `10`? Also note the `2` disclosed likely within-train near-duplicates (`truck 38226/4643`, `deer 29738/9650`) if any micro-cluster forms.

---

## 1. B1 — Feature Representations & PCA Dimensionality Reduction
- **Representation 1 (Baseline): Raw pixels (`3,072`-D + `StandardScaler`)**
  - `[TBD / check output]`
- **Representation 2 (Comparison): `[TBD — planned 48-D RGB histogram OR pretrained embeddings]`**
  - *If pretrained network is used:* Exact model name + exact pretraining dataset (required by brief): `[TBD / check output]`
  - Feature extraction details & matrix shape: `[TBD / check output]`
- **PCA Dimensionality Reduction:**
  - Components kept (`>= 90%` cumulative variance rule) and exact variance retained for each representation: `[TBD / check output]`
  - Variance captured by 2-D PC1 + PC2 plot for each representation: `[TBD / check output]`
  - Visual interpretation of 2-D PCA plots (colour/luminance gradient along PC1? class mixing? difference between pixel PCA and alternative representation): `[TBD / check output]`

---

## 2. B2 — Clustering & Unsupervised `k` Selection
*Critical rule: Choose number of clusters WITHOUT looking at labels.*

- **Method 1: k-means**
  - `k` range tested & selection metric(s) (silhouette on fixed `1,000`-row subset, inertia/elbow secondary): `[TBD / check output]`
  - Selected `k` for raw pixels & alternative representation: `[TBD / check output]`
- **Method 2: `[TBD — planned Ward agglomerative clustering]`**
  - Hyperparameters & label-free selection criterion: `[TBD / check output]`
  - Selected `k` (and cluster sizes): `[TBD / check output]`
- **Comparison between Method 1 and Method 2:** `[TBD / check output]`

---

## 3. B3 — Cluster Interpretation & Link to Part C
*(Join ground-truth training labels ONLY after clustering configurations and `k` are frozen.)*

- **Post-selection external metrics (interpretation only, never selection):**
  - ARI & NMI for each `(representation, method)`: `[TBD / check output]`
  - Cluster sizes & cluster-by-class contingency tables: `[TBD / check output]`
- **Which classes group together or split apart and why:** `[TBD / check output]`
- **Explicit implications for Part C (custom CNN):** `[TBD / check output]`

---

## 4. Draft Figure Captions & One-Line Takeaways
- **Figure B1 (2-D PCA / Cumulative Variance Comparison):** `[TBD / check output]`
- **Figure B2 (Label-Free `k` Selection — Silhouette / Elbow & Clustering Comparison):** `[TBD / check output]`
- **Figure B3 (Post-Selection Cluster Composition / Contingency, if space on Page 2):** `[TBD / check output]`

---

## 5. Rubric & Rule Checks (Part B)
- [ ] Compared **raw pixels** against **one other representation**.
- [ ] If pretrained network used in Part B, explicitly **named it** and stated **what data it was trained on**.
- [ ] Applied PCA, plotted in **2-D**, and explained **how many PCA components kept and why** (distinguishing 2-D plot from clustered PCA subspace).
- [ ] Used **k-means** AND **one other clustering method**.
- [ ] **LABEL LEAKAGE CHECK:** Number of clusters (`k`) and all representation/PCA settings chosen strictly **without** looking at `y_train` (Part A used labels only for centroid diagnostics; keep labels completely out of Part B B1/B2).
- [ ] Cluster findings explicitly linked to Part A observations and hypotheses/expectations for Part C.

---

## 6. Factual Notes for Your Own Reflection (Human-Only Writing)
*(Factual prompts only — write your Part B reflection paragraph completely in your own words without AI help.)*
- `[TBD — await Part B execution]`

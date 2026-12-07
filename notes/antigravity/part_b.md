# Part B: Unsupervised Learning — Report Planning Notes (30% | Max 1 Page)

> **Status:** Awaiting Codex Part B implementation / `notes/codex/` log.  
> **Rubric:** B1 Features & dimensionality reduction (10) | B2 Clustering & choosing `k` (10) | B3 Evaluation & interpretation of clusters (10) | Reflection (3/10 presentation).

---

## 1. B1 — Feature Representations & PCA Dimensionality Reduction
- **Representation 1 (Baseline): Raw pixels**
  - Shape/dimension (e.g. flattened `32×32×3 = 3072` normalised pixels, dataset split used): `[TBD / check output]`
- **Representation 2 (Comparison): `[TBD — e.g. colour histograms OR pretrained embeddings]`**
  - *If pretrained network:* Exact model name + exact pretraining dataset (required by brief): `[TBD / check output]`
  - Feature extraction details (layer/pooling, input resizing, output dimension): `[TBD / check output]`
- **PCA Dimensionality Reduction:**
  - Components kept (`n_components` or variance target) and cumulative explained variance (`%`) for each representation: `[TBD / check output]`
  - Justification for `#` components kept (scree/variance curve, noise removal, clustering distance behaviour): `[TBD / check output]`
  - 2-D PCA plot observations (variance captured by PC1+PC2, degree of separability, background/colour dominance in raw pixels vs semantic grouping in alt features): `[TBD / check output]`

---

## 2. B2 — Clustering & Unsupervised `k` Selection
*Critical rule: Choose number of clusters WITHOUT looking at labels.*

- **Method 1: k-means**
  - Range of `k` tested & selection metric(s) (silhouette score, elbow/inertia, etc.): `[TBD / check output]`
  - Chosen `k` and exact justification without labels: `[TBD / check output]`
- **Method 2: `[TBD — e.g., Agglomerative Clustering / DBSCAN]`**
  - Hyperparameters (linkage/metric or `eps`/`min_samples`) & label-free selection criterion: `[TBD / check output]`
  - Resulting `#` clusters (and noise points if DBSCAN): `[TBD / check output]`
- **Comparison between Method 1 and Method 2:** `[TBD / check output]`

---

## 3. B3 — Cluster Interpretation & Link to Part C
*(Now compare discovered clusters against ground-truth labels purely for interpretation.)*

- **Quantitative unsupervised-vs-label alignment (if computed for interpretation):** e.g., ARI, NMI, cluster purity, cluster-by-class contingency matrix — `[TBD / check output]`
- **Which classes group together and why (vision/data explanation):** `[TBD / check output]`
  - Do background-heavy classes (`airplane` + `ship` + `bird` via blue sky/water) merge in raw pixel/colour space? `[TBD / check output]`
  - Do semantically similar classes (`cat`/`dog`, `automobile`/`truck`, `deer`/`horse`) overlap or split by pose/colour? `[TBD / check output]`
- **Which classes split across multiple clusters and why:** `[TBD / check output]`
- **Explicit implications for Part C (supervised CNN):**
  - Why linear/global features (raw pixels / colour / PCA) fail to separate certain pairs, motivating learned spatial/hierarchical filters (convolutions) in Part C: `[TBD / check output]`
  - Specific class pairs predicted to be hardest / most confused in Part C: `[TBD / check output]`

---

## 4. Draft Figure Captions & One-Line Takeaways
- **Figure B1 (2-D PCA / Feature Comparison):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`
- **Figure B2 (Unsupervised `k` Selection — Elbow / Silhouette & Clustering Comparison):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`
- **Figure B3 (Cluster-vs-Class Contingency / Composition, if space allows within 1 page):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`

---

## 5. Rubric & Rule Checks (Part B)
- [ ] Compared **raw pixels** against **one other representation**.
- [ ] If pretrained network used in Part B, explicitly **named it** and stated **what data it was trained on**.
- [ ] Applied PCA, plotted in **2-D**, and explained **how many PCA components kept and why**.
- [ ] Used **k-means** AND **one other clustering method**.
- [ ] **LABEL LEAKAGE CHECK:** Number of clusters (`k` / DBSCAN params) chosen strictly **without** using `y_train` / labels (confirm `y` is only used in B3 interpretation).
- [ ] Cluster findings explicitly connected to expectations/recommendations for Part C.

---

## 6. Factual Notes for Your Own Reflection (Human-Only Writing)
*(Factual prompts only—write the reflection paragraph in your own words with no AI help.)*
- What Part B revealed about CIFAR-10 visual structure vs semantic classes: `[TBD / check output]`
- Practical limits encountered (e.g., PCA linearity, Euclidean distance in high dimensions, `k` ambiguity in silhouette/elbow, DBSCAN density sensitivity): `[TBD / check output]`
- Concrete ideas you would try next: `[TBD / check output]`

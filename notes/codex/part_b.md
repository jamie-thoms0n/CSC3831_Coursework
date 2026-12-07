# Part B development notes

## 2026-12-07 — Step 01: report evidence requirements

Source: `cvai_coursework_2026-1.pdf`, pp. 2–3; marking criteria p. 4. **Maximum 1 report page; 30%.** This is a requirements inventory; no clustering has been performed.

| Criterion | Required report evidence | Most useful details to retain in development notes |
| --- | --- | --- |
| B1: features and dimensionality reduction, 10 marks | Compare raw pixels with one alternative representation; apply PCA; plot in 2-D; explain retained component count | Samples/split used; raw and alternative feature shapes, extraction parameters/scaling; PCA fitting scope, solver/seed, retained components, individual/cumulative explained variance, selection rationale, plot paths |
| B2: clustering and cluster-count choice, 10 marks | K-means plus one other method; choose cluster count without looking at labels | Algorithms and all hyperparameters, candidate cluster counts/settings, exact label-free selection scores, elbow/silhouette outputs, selected configuration and rationale; noise/cluster counts if relevant |
| B3: evaluation and interpretation, 10 marks | Explain which classes group together or split, why, and implications for Part C | Cluster sizes; post-selection class composition and numerical comparisons; representative sample indices; observed structure versus hypotheses; links to Part A observations and potential Part C confusions |

- If using pretrained embeddings, the report must name the network and its training dataset (p. 2). Part B explicitly permits this representation; Part C prohibits off-the-shelf library models.
- Separate label-free fitting/selection from later label-based interpretation. Record when labels first enter the analysis; do not choose cluster settings using class labels.
- Distinguish a 2-D PCA display from the retained-dimensional space actually used for clustering; record both.
- Link each comparison to exact outputs and saved figures. Optional external cluster metrics, if used, must be identified as post-selection evaluation, not a selection criterion.
- Reflection requirement: what the results taught about the data, limitations and possible next steps. **Student alone must write it without AI help** (p. 4).
- Pending evidence: feature representations, PCA results, clustering settings/scores, cluster interpretations and figure paths are **not yet available**.

## 2026-12-07 — Step 02: core comparison simplified (not executed)

- `plan.md` now defines 5,000 training rows in fixed order: 3,072-D flattened normalised pixels versus 48-D RGB histograms (16 equal-width bins per channel over `[0,1]`, each channel normalised by pixel count). This replaces open-ended HSV/spatial/embedding alternatives; embeddings/DBSCAN remain optional.
- Each representation gets training-fitted feature-wise scaling and independent PCA, retaining the smallest number of components reaching 90% cumulative explained variance. Record constant-feature handling; PC1/PC2 displays are separate from clustering dimensions. No actual component count/variance has been measured.
- Planned methods/settings: k-means (`n_init=10`, `random_state=40`) and Ward agglomerative clustering with Euclidean distance; k=2–15. Select by maximum silhouette, tie by smaller k; inertia is supporting descriptive evidence only.
- Score on the same fixed 1,000-row seed-selected subset across candidates; record cluster coverage. If subsampling makes a score undefined, use a common full-data scoring scope for that comparison and disclose it. Do not compare representation geometries as if silhouette values were on an identical scale.
- Freeze configurations before label-based contingency tables, ARI/NMI and interpretation. All settings are prospective; no feature arrays, PCA fits, clusters, metrics or figures were produced.

## 2026-12-07 — Step 03: Part A inputs now available; Part B not run

- `notebook.ipynb` now executes Phase 0 / Part A. Available inputs are the fixed **5,000 training images (500/class)** and training-channel statistics, seed **40**, no cleaning removals. Raw image size **32×32×3 / 3,072 features**; actual array preparation in `data-splits` and `a1-channel-stats`.
- Relevant observed audit facts: closest class centroids cat/dog **0.03191163362770602 RMSE**, deer/frog **0.034729567017460196**; visually distinct bird/frog and bird/airplane examples have similar background colours. These support investigating the planned raw-pixel/histogram comparison, but are not clustering results.
- Two likely near-duplicate within-training pairs in reviewed shortlist are retained/disclosed; no exact duplicates. Keep this potential redundancy in mind when interpreting clusters.
- Part A uses labels for centroid diagnostics; Part B must continue to exclude labels from feature-setting/PCA/cluster-count selection. No PCA components/variance, clusters, silhouette, ARI or NMI have been measured yet.

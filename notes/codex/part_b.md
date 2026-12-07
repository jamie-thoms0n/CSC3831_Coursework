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

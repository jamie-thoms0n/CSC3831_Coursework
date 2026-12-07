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

## 2026-12-07 17:19 GMT — Step 04: implementation started

- User authorised Part B development. Append code cells to `notebook.ipynb`; retain all Part A cells and the code-only style. No report/reflection prose will be written.
- Follow the existing plan: same 5,000 training images/order, seed 40; 3,072 raw pixel features versus 48 RGB histogram features (16 bins/channel, channel frequencies sum to 1); feature-wise scaling; full-SVD PCA retaining at least 90% variance.
- Run k-means (`n_init=10`, `random_state=40`, k=2–15) and Ward clustering (Euclidean, full tree cached locally), on retained PCA dimensions. Cluster selection uses silhouette on the same fixed 1,000 training rows, tie by smaller k; no labels enter fitting/selection.
- Save selected settings and assignment checksums before class-based evaluation. Labels may then enter contingency tables, ARI/NMI, representative-image annotations and class grouping/splitting analysis. No validation/test fitting or classifier test evaluation.
- Execution, component counts, scores, selected k and plot outputs are pending; all settings above are prospective.

## 2026-12-07 — Step 05: Part B implemented, executed and verified

### Scope, files and cell order

- Added **10 code cells** to `notebook.ipynb`, giving **24 code cells / 0 Markdown cells**. All 24 execute in order, with no error outputs and **16 inline figures total (7 A + 9 B)**.
- New cells (execution counts 15–24): `b1-features`, `b1-pca`, `b1-variance-plot`, `b2-clustering`, `b2-selection-freeze`, `b3-external-evaluation`, `b3-pca-projections`, `b3-contingency-plots`, `b3-representative-images`, `b3-class-structure`.
- Fixed **5,000 training images**, **500/class**, seed **40**, same source-index order/checksum as Part A. No validation/test arrays enter Part B fitting or evaluation. Test classifier evaluation count remains **0**.
- Local Apple M1 CPU, BLAS limit **4 threads** for PCA/clustering. PyTorch MPS availability is unrelated to these NumPy/scikit-learn computations. Existing package versions retained; no new dependency installation.
- Configuration: `outputs/b_configuration.json`; complete 24-cell timings/outputs: `outputs/ab_execution_manifest.json`.

### B1 — representations, scaling and histogram checks

- Raw representation: Part A channel-normalised RGB images flattened in existing image order to 3,072 features. Histogram representation: 16 equal-width bins on `[0,1]` per R/G/B channel, normalised by 1,024 pixels per channel, concatenated to 48 features. Each channel's 16 frequencies sums to **1**, and each 48-vector therefore sums to **3**, not 1.
- Edges exactly `[0, 0.0625, 0.125, 0.1875, 0.25, 0.3125, 0.375, 0.4375, 0.5, 0.5625, 0.625, 0.6875, 0.75, 0.8125, 0.875, 0.9375, 1]`; NumPy includes the right endpoint 1 in the last bin.
- Separate training-fitted `StandardScaler` per representation; no constant features found, no features removed. Verified finite values and nonconstant scaled-feature means/stds close to 0/1 with tolerance `1e-10`. Histogram sum constraints create linear dependence even though no individual feature is constant.
- Per-coordinate scaling in Part B is distinct from channel scaling used by the CNN. For nonconstant raw coordinates, this further standardisation effectively supersedes the earlier per-channel affine normalisation; it is not additional semantic feature learning.
| representation | samples | features | constant_features | dtype | input_bytes |
| --- | --- | --- | --- | --- | --- |
| raw_pixels | 5000 | 3072 | 0 | float64 | 122880000 |
| rgb_histograms | 5000 | 48 | 0 | float64 | 1920000 |
- First-run feature construction: **0.34662866592407227 s**; final run: **0.3453455000417307 s**. Exact feature-shape source: `outputs/b_feature_summary.csv`.

### B1 — PCA dimensions and exact explained variance

- Cell `b1-pca`: full-SVD PCA, `whiten=False`, `random_state=40`; fit all components then retain the **smallest count with cumulative explained variance ≥0.90**. Threshold fixed before label-based interpretation; previous-component cumulative values verify minimality.
| representation | original_features | retained_components | previous_components_variance | retained_variance | pc1_variance | pc2_variance | pc1_pc2_variance | elapsed_seconds |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| raw_pixels | 3072 | 99 | 0.8995551046753817 | 0.9003525732939714 | 0.2706431641539334 | 0.11341633651352427 | 0.3840595006674577 | 16.101607625023462 |
| rgb_histograms | 48 | 27 | 0.8979098456726181 | 0.9060423602667004 | 0.1779069055769988 | 0.13962783948825744 | 0.31753474506525625 | 0.011556791025213897 |

- Raw pixels: **5,000×99** retained coordinates; histograms: **5,000×27**. The 2-D plots show only **38.40595006674577%** and **31.753474506525625%** variance, respectively; clustering uses all 99/27 retained dimensions, not just PC1/PC2.
- `outputs/b_pca_summary.csv` records these values; `outputs/b_pca_variance.csv` records all **3,120** individual/cumulative component variances (3,072 raw + 48 histogram). `outputs/b_pca_features.npz` is a local ignored binary output; notebook reconstructs it.
- Plot `figures/b1_pca_variance.png` (`b1-variance-plot`): 90% horizontal line and selected-count vertical line in both panels. Final plot focuses x range on 1–198 PCs for raw pixels and 1–48 for histograms, making the 99-PC crossing legible. Original full raw range retained in `figures/b1_pca_variance_full_range.png`.
- Variance retention is an unsupervised compression rule, not a guarantee that discriminative information was preserved or noise was removed.

### B2 — clustering settings, scoring sample and label exclusion

- K-means: `init='k-means++'`, `n_init=10`, `max_iter=300`, `tol=0.0001`, `algorithm='lloyd'`, `random_state=40`; other defaults unchanged. Ward: Euclidean metric, Ward linkage, no connectivity constraints, full tree computed/cached in `.cache/ward`, no distance threshold, `compute_distances=False`.
- **k=2–15**, both methods, both representations: **56 fits**. Ward's tree is reused across k values rather than rebuilt for every cut; cache excluded from Git.
- Same **1,000** seed-selected training rows for every silhouette score: `np.random.default_rng(40).choice(5000, 1000, replace=False)` sorted by training-row index. Exact row/source IDs: `outputs/b_silhouette_sample.csv`; exact row list also in configuration JSON.
- Euclidean distances computed once per scoring subset/representation; silhouette uses those distances via `metric='precomputed'`. Every candidate's scoring sample contained all of its k clusters, so **no fallback** to all-5,000 scoring was needed. All models fit on 5,000 images regardless of scoring scope.
- Selection: maximum silhouette within representation/method; exact score ties choose smaller k. Inertia is descriptive only and has no Ward counterpart. No class count, ARI/NMI, contingency table or true-label plot selects k.
- AST checks confirm cells `b1-features` through `b2-selection-freeze` do not reference `y_train`, validation/test arrays or class names. Part A labels/sampling were already available, but were not passed into this fitting/selection stage.
- Exact sweep values/timings below; all score scopes are `fixed_1000`. Full CSV: `outputs/b_cluster_selection_scores.csv`.

#### raw_pixels / kmeans — 14 candidate configurations

| k | silhouette | inertia | kmeans_iterations | min_cluster_size | max_cluster_size | fit_seconds | score_seconds |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 0.16576722865663154 | 11201425.074213058 | 9.0 | 2096 | 2904 | 0.12203825009055436 | 0.00840483303181827 |
| 3 | 0.11844909889224156 | 10361903.458226532 | 15.0 | 1194 | 2154 | 0.06431670789606869 | 0.005872042034752667 |
| 4 | 0.10607958445522539 | 9704819.619872633 | 31.0 | 918 | 1578 | 0.06134537502657622 | 0.004967416985891759 |
| 5 | 0.0906089072266258 | 9402270.199854273 | 47.0 | 727 | 1277 | 0.1023822498973459 | 0.004745125072076917 |
| 6 | 0.08018222185692281 | 9145146.004496684 | 91.0 | 508 | 1171 | 0.14001633308362216 | 0.004832416074350476 |
| 7 | 0.07820715490978906 | 8917957.317805093 | 36.0 | 471 | 903 | 0.1160886250436306 | 0.0045934999361634254 |
| 8 | 0.0704009954529722 | 8752117.842558209 | 88.0 | 409 | 880 | 0.1367224999703467 | 0.004407666041515768 |
| 9 | 0.06722761105190282 | 8614465.390502896 | 50.0 | 352 | 819 | 0.17264862498268485 | 0.004556209081783891 |
| 10 | 0.06832028987798788 | 8498414.580548532 | 113.0 | 349 | 751 | 0.18358337506651878 | 0.0043366249883547425 |
| 11 | 0.06414398899429824 | 8392855.718815325 | 39.0 | 288 | 685 | 0.20370600000023842 | 0.004172374960035086 |
| 12 | 0.059946810181341334 | 8300607.650613684 | 61.0 | 272 | 623 | 0.2497997919563204 | 0.00393649993930012 |
| 13 | 0.057698196630762 | 8225103.665144724 | 68.0 | 242 | 642 | 0.16979262500535697 | 0.004152416018769145 |
| 14 | 0.054266111019892614 | 8146350.665685113 | 107.0 | 185 | 578 | 0.2227881670696661 | 0.004011541954241693 |
| 15 | 0.04805498382121591 | 8071064.667272037 | 40.0 | 195 | 551 | 0.1862602080218494 | 0.00379395904019475 |

#### raw_pixels / ward — 14 candidate configurations

| k | silhouette | inertia | kmeans_iterations | min_cluster_size | max_cluster_size | fit_seconds | score_seconds |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 0.16710264000930386 |  |  | 1156 | 3844 | 0.033038833062164485 | 0.006199499941430986 |
| 3 | 0.0719879120463924 |  |  | 956 | 2888 | 0.011828833958134055 | 0.00568179099354893 |
| 4 | 0.0754873174822191 |  |  | 956 | 1704 | 0.011419750051572919 | 0.00483300001360476 |
| 5 | 0.055877321245500836 |  |  | 567 | 1184 | 0.011520375031977892 | 0.005071207997389138 |
| 6 | 0.052454224714014175 |  |  | 454 | 1156 | 0.011570292059332132 | 0.004736457951366901 |
| 7 | 0.05100111885134105 |  |  | 454 | 1137 | 0.01142379199154675 | 0.004490957944653928 |
| 8 | 0.04981375244487262 |  |  | 222 | 1137 | 0.01125595800112933 | 0.004351207986474037 |
| 9 | 0.039398391245382205 |  |  | 222 | 956 | 0.011504875030368567 | 0.004234874970279634 |
| 10 | 0.039438373022906106 |  |  | 222 | 956 | 0.011503041023388505 | 0.004364749998785555 |
| 11 | 0.04080001696538474 |  |  | 147 | 956 | 0.011866083950735629 | 0.004440749995410442 |
| 12 | 0.0319768920756271 |  |  | 147 | 831 | 0.011327708954922855 | 0.004513624939136207 |
| 13 | 0.033446832928495096 |  |  | 147 | 831 | 0.01110083400271833 | 0.004381207982078195 |
| 14 | 0.026355586580565946 |  |  | 147 | 831 | 0.010988709051162004 | 0.004563290975056589 |
| 15 | 0.02572316658646411 |  |  | 73 | 831 | 0.010897791013121605 | 0.00427183392457664 |

#### rgb_histograms / kmeans — 14 candidate configurations

| k | silhouette | inertia | kmeans_iterations | min_cluster_size | max_cluster_size | fit_seconds | score_seconds |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 0.12768952346940785 | 189299.50545195883 | 19.0 | 2491 | 2509 | 0.02565937500912696 | 0.0063744590152055025 |
| 3 | 0.12064505672671072 | 170698.72480728917 | 11.0 | 1424 | 1861 | 0.026133458013646305 | 0.005376207991503179 |
| 4 | 0.12335655185595137 | 159924.0795996718 | 29.0 | 726 | 1570 | 0.03054104105103761 | 0.005213833996094763 |
| 5 | 0.11562089513889924 | 150970.7960339497 | 31.0 | 688 | 1373 | 0.03857004106976092 | 0.004864041926339269 |
| 6 | 0.12307387485559608 | 144609.05731347215 | 25.0 | 272 | 1344 | 0.04961195797659457 | 0.004723291960544884 |
| 7 | 0.09441073679009207 | 138858.24993867902 | 57.0 | 266 | 1419 | 0.06365541589912027 | 0.004624082939699292 |
| 8 | 0.0953760840512423 | 133887.566610634 | 68.0 | 258 | 1386 | 0.05695041595026851 | 0.00468829192686826 |
| 9 | 0.09583952057292461 | 130193.52927579531 | 86.0 | 260 | 1353 | 0.06932537490502 | 0.004555166931822896 |
| 10 | 0.09749135639363668 | 126829.72697825823 | 37.0 | 187 | 1298 | 0.06748795905150473 | 0.0044287919299677014 |
| 11 | 0.09769158470693123 | 124265.61431027894 | 49.0 | 195 | 1235 | 0.07211841701064259 | 0.004347458016127348 |
| 12 | 0.09973771554096965 | 121691.07355675162 | 62.0 | 171 | 1218 | 0.0677546669030562 | 0.004425416933372617 |
| 13 | 0.08728825048256215 | 119324.99591535742 | 42.0 | 152 | 989 | 0.08699854207225144 | 0.004162083030678332 |
| 14 | 0.08438812881531933 | 117541.08154383006 | 49.0 | 141 | 896 | 0.07697887497488409 | 0.0040586250834167 |
| 15 | 0.08062769515271395 | 115620.57444730235 | 32.0 | 101 | 849 | 0.08825158304534853 | 0.00399300002027303 |

#### rgb_histograms / ward — 14 candidate configurations

| k | silhouette | inertia | kmeans_iterations | min_cluster_size | max_cluster_size | fit_seconds | score_seconds |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 2 | 0.11285488510964967 |  |  | 2325 | 2675 | 0.010227333987131715 | 0.0060678329318761826 |
| 3 | 0.09830918207071641 |  |  | 830 | 2675 | 0.005590749904513359 | 0.005644207936711609 |
| 4 | 0.07336456000360558 |  |  | 630 | 2045 | 0.005681375041604042 | 0.00516720802988857 |
| 5 | 0.08384225999130385 |  |  | 319 | 2045 | 0.005512333940714598 | 0.005327792023308575 |
| 6 | 0.09062867712811513 |  |  | 319 | 2045 | 0.005445999908261001 | 0.005195125006139278 |
| 7 | 0.07553062144304207 |  |  | 319 | 1545 | 0.005686459015123546 | 0.004734041984193027 |
| 8 | 0.07624094141772085 |  |  | 245 | 1545 | 0.005660458002239466 | 0.004956332966685295 |
| 9 | 0.0677406555788864 |  |  | 245 | 1545 | 0.005503583000972867 | 0.004780416958965361 |
| 10 | 0.04185639815236345 |  |  | 245 | 829 | 0.005708166980184615 | 0.004242957918904722 |
| 11 | 0.04228702186740718 |  |  | 114 | 742 | 0.0056542090605944395 | 0.004185041994787753 |
| 12 | 0.04329538300169406 |  |  | 114 | 716 | 0.005490666953846812 | 0.003978500026278198 |
| 13 | 0.047330257342429675 |  |  | 26 | 716 | 0.005601167096756399 | 0.003990750061348081 |
| 14 | 0.04654763963978979 |  |  | 26 | 716 | 0.005427624913863838 | 0.003891124972142279 |
| 15 | 0.0410618155129551 |  |  | 26 | 716 | 0.005396416992880404 | 0.0037959159817546606 |

### B2 — frozen selections and cluster-count rationale

- All four maxima occur at **k=2**, the lower boundary of the declared 2–15 search. This is an observed coarse partition, **not recovery of the known ten classes**. k=1 cannot have a defined silhouette. No k=10 substitution or post-label hyperparameter changes were made.
| representation | method | k | silhouette | cluster_sizes | ari | nmi |
| --- | --- | --- | --- | --- | --- | --- |
| raw_pixels | kmeans | 2 | 0.16576722865663154 | [2096, 2904] | 0.017274151130347738 | 0.031349203238515345 |
| raw_pixels | ward | 2 | 0.16710264000930386 | [3844, 1156] | 0.004042488754882683 | 0.011964163829862349 |
| rgb_histograms | kmeans | 2 | 0.12768952346940785 | [2491, 2509] | 0.009411831963630365 | 0.016709907385363727 |
| rgb_histograms | ward | 2 | 0.11285488510964967 | [2325, 2675] | 0.0075082303320186915 | 0.013365937462273415 |

- Next-highest scores: raw k-means at k=3; raw Ward at k=4; histogram k-means at k=4; histogram Ward at k=3 (exact sweep table above). Histogram k-means scores at k=2/4/6 are relatively close; one fixed scoring sample does not establish selection stability under resampling.
- K-means inertia decreases as k increases; no unambiguous elbow is claimed. Figure `figures/b2_cluster_selection.png` overlays both methods' silhouettes and marks declared maxima; inertia panels use representation-specific scales.
- Within raw pixels, Ward's slightly larger silhouette does **not** imply better class recovery: its post-hoc ARI/NMI are lower than raw k-means. Cross-representation intrinsic scores/inertias are not strictly comparable because geometries/scales differ.
- Freeze saved at **2026-12-07T17:24:24.184338+00:00**, before `b3-external-evaluation` (execution 20), to `outputs/b_selection_frozen.json`. Selected settings also in `outputs/b_selected_models.csv`. Checksums of fixed assignment vectors:
  - `raw_pixels__kmeans`: `d998c792e33cad6ef31fb213e060e96f5db7f64136809b06b5fc1f5202e71845`; cluster IDs/counts `[2096, 2904]`.
  - `raw_pixels__ward`: `f9fe59fac24446dbac31e31359c182e898e0bb633ed1f435a82e4ff4a327a732`; cluster IDs/counts `[3844, 1156]`.
  - `rgb_histograms__kmeans`: `78e1fde12268c19143461ad7e5cf37236f4303ed544956707c0acc0966b7b7dd`; cluster IDs/counts `[2491, 2509]`.
  - `rgb_histograms__ward`: `8011ebaf9b239a3babc630b6ac876d7d20a63bcbb53d69accd0c7a05be7fec15`; cluster IDs/counts `[2325, 2675]`.
- Selected assignments/class labels are saved in `outputs/b_selected_assignments.csv` (20,000 rows: 4×5,000). Candidate assignments are saved locally in ignored `outputs/b_candidate_assignments.npz` and are reconstructible.

### B3 — post-selection evaluation and class grouping/splitting

- Labels enter Part B first in `b3-external-evaluation`, after frozen settings were written. Assignment checksums rechecked before evaluating. ARI and arithmetic-average NMI above are **post-hoc diagnostics only**; these values do not select a new model/configuration.
- Each selected model has **both clusters populated by all ten classes**. Every class is split, so cluster IDs should not be relabelled as semantic categories. Raw k-means has the largest measured ARI/NMI among these four fixed configurations, but all show weak class agreement.
- Complete count tables follow; each true-class column sums to **500**. Corresponding `outputs/b_class_distribution_<representation>__<method>.csv` divides each column by 500; plotted fractions in `figures/b3_class_cluster_distributions.png` are class-to-cluster fractions, not class precision/purity.

#### raw_pixels__kmeans — exact contingency counts

| cluster | airplane | automobile | bird | cat | deer | dog | frog | horse | ship | truck |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 354 | 177 | 188 | 180 | 142 | 162 | 111 | 190 | 319 | 273 |
| 1 | 146 | 323 | 312 | 320 | 358 | 338 | 389 | 310 | 181 | 227 |

#### raw_pixels__ward — exact contingency counts

| cluster | airplane | automobile | bird | cat | deer | dog | frog | horse | ship | truck |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 279 | 413 | 367 | 389 | 415 | 407 | 427 | 392 | 359 | 396 |
| 1 | 221 | 87 | 133 | 111 | 85 | 93 | 73 | 108 | 141 | 104 |

#### rgb_histograms__kmeans — exact contingency counts

| cluster | airplane | automobile | bird | cat | deer | dog | frog | horse | ship | truck |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 138 | 302 | 256 | 256 | 286 | 249 | 320 | 265 | 157 | 262 |
| 1 | 362 | 198 | 244 | 244 | 214 | 251 | 180 | 235 | 343 | 238 |

#### rgb_histograms__ward — exact contingency counts

| cluster | airplane | automobile | bird | cat | deer | dog | frog | horse | ship | truck |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 0 | 331 | 173 | 262 | 212 | 209 | 210 | 181 | 222 | 310 | 215 |
| 1 | 169 | 327 | 238 | 288 | 291 | 290 | 319 | 278 | 190 | 285 |

- Raw k-means cluster 0 contains **354/500 airplanes (70.8%)**, **319/500 ships (63.8%)** and **273/500 trucks (54.6%)**; cluster 1 contains **389/500 frogs (77.8%)**, **358/500 deer (71.6%)**, **338/500 dogs (67.6%)**, **320/500 cats (64%)**, and **323/500 automobiles (64.6%)**. The automobile result rules out describing this as a clean animal/vehicle split.
- Raw Ward places a majority of **every** class into cluster 0 (3,844 images). For example, frogs **427/500 (85.4%)** and airplanes **279/500 (55.8%)**; this imbalance helps explain why similar silhouette can coexist with lower class agreement.
- Histogram k-means cluster 1 contains **362/500 airplanes (72.4%)** and **343/500 ships (68.6%)**, but dogs split **249/251** and bird/cat each **256/244**. Histograms provide little separation for those classes despite coarse appearance grouping.
- Histogram Ward cluster 0 contains **331/500 airplanes (66.2%)**, **310/500 ships (62%)**, while cluster 1 contains **327/500 automobiles (65.4%)** and **319/500 frogs (63.8%)**.
- Full per-class dominant fractions, clusters-present count, entropy (bits), and same-class pair coassignment: `outputs/b_class_structure.csv` (40 rows). Every class has `clusters_present=2`; high entropy here describes splitting between two coarse clusters, not classifier uncertainty.

### B3 — class-pair coassignment measurements

- `b3-class-structure` computes cross-class coassignment = sum over clusters of the product of the two class-specific cluster fractions. It measures the chance that one image from each class shares a cluster under these fixed assignments, **not semantic similarity or a classifier confusion probability**. Large clusters can inflate it.
- All 45 distinct class pairs per model (180 rows) are in `outputs/b_class_pair_coassignment.csv`; full matrices `outputs/b_class_coassignment_<representation>__<method>.csv`. Top five pairs per model:
| representation | method | class_a | class_b | cross_class_pair_coassignment |
| --- | --- | --- | --- | --- |
| raw_pixels | kmeans | deer | frog | 0.620096 |
| raw_pixels | kmeans | dog | frog | 0.597856 |
| raw_pixels | kmeans | automobile | frog | 0.581176 |
| raw_pixels | kmeans | cat | frog | 0.57784 |
| raw_pixels | kmeans | deer | dog | 0.576032 |
| raw_pixels | ward | deer | frog | 0.73364 |
| raw_pixels | ward | automobile | frog | 0.7308079999999999 |
| raw_pixels | ward | dog | frog | 0.7223119999999998 |
| raw_pixels | ward | automobile | deer | 0.71516 |
| raw_pixels | ward | deer | dog | 0.7072399999999999 |
| rgb_histograms | kmeans | airplane | ship | 0.5833280000000001 |
| rgb_histograms | kmeans | automobile | frog | 0.52912 |
| rgb_histograms | kmeans | deer | frog | 0.52016 |
| rgb_histograms | kmeans | automobile | deer | 0.514976 |
| rgb_histograms | kmeans | frog | horse | 0.5084 |
| rgb_histograms | ward | automobile | frog | 0.542504 |
| rgb_histograms | ward | airplane | ship | 0.53888 |
| rgb_histograms | ward | automobile | deer | 0.525256 |
| rgb_histograms | ward | automobile | dog | 0.52464 |
| rgb_histograms | ward | automobile | cat | 0.523408 |

- Additional fixed pair comparisons for linking observed Parts A/B structure to later evaluation:

| representation | method | class_a | class_b | cross_class_pair_coassignment |
| --- | --- | --- | --- | --- |
| raw_pixels | kmeans | deer | frog | 0.620096 |
| raw_pixels | kmeans | airplane | ship | 0.557408 |
| raw_pixels | kmeans | cat | dog | 0.54928 |
| raw_pixels | kmeans | automobile | truck | 0.48656800000000006 |
| raw_pixels | ward | deer | frog | 0.73364 |
| raw_pixels | ward | automobile | truck | 0.690384 |
| raw_pixels | ward | cat | dog | 0.674584 |
| raw_pixels | ward | airplane | ship | 0.525288 |
| rgb_histograms | kmeans | airplane | ship | 0.5833280000000001 |
| rgb_histograms | kmeans | deer | frog | 0.52016 |
| rgb_histograms | kmeans | automobile | truck | 0.504992 |
| rgb_histograms | kmeans | cat | dog | 0.49995199999999995 |
| rgb_histograms | ward | airplane | ship | 0.53888 |
| rgb_histograms | ward | deer | frog | 0.522632 |
| rgb_histograms | ward | automobile | truck | 0.52156 |
| rgb_histograms | ward | cat | dog | 0.51216 |

### B3 — quantified appearance and representative images

- Post-selection mean appearance summaries use training-only brightness/contrast/Laplacian metrics from Part A and per-image RGB means; these were **not** extra feature/selection inputs. Exact cluster means:
| representation | method | cluster | size | mean_brightness | mean_contrast | mean_laplacian_variance | mean_R | mean_G | mean_B |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| raw_pixels | kmeans | 0 | 2096 | 0.5895659868639059 | 0.21052042654049508 | 0.03443183486775135 | 0.5907688618656286 | 0.5911355827070413 | 0.5783289694690934 |
| raw_pixels | kmeans | 1 | 2904 | 0.40247280714944833 | 0.18508212010608013 | 0.033608873347079404 | 0.4204508582957956 | 0.40351281995447025 | 0.34996464525851995 |
| raw_pixels | ward | 0 | 3844 | 0.434281499544606 | 0.19170941640637454 | 0.03346178797340477 | 0.4471019151822086 | 0.4356273526160487 | 0.39372600838423755 |
| raw_pixels | ward | 1 | 1156 | 0.6359284223004149 | 0.20916807452494005 | 0.035590122070032426 | 0.6406410596893928 | 0.6369116496934679 | 0.6185052539869832 |
| rgb_histograms | kmeans | 0 | 2491 | 0.3888213004897839 | 0.19258703784788483 | 0.03413821055969173 | 0.4052136534154864 | 0.38987037204786057 | 0.3404254756744537 |
| rgb_histograms | kmeans | 1 | 2509 | 0.5723226308922651 | 0.19888201655554136 | 0.03377082964469244 | 0.577861146394329 | 0.5737960596773692 | 0.550209242699441 |
| rgb_histograms | ward | 0 | 2325 | 0.572337695381222 | 0.19284748283615638 | 0.03280563222800628 | 0.5784282852868281 | 0.5734792354569497 | 0.5504852574826842 |
| rgb_histograms | ward | 1 | 2675 | 0.4014303546420202 | 0.19826500681228817 | 0.03495185015050872 | 0.416596285483915 | 0.4027970796502176 | 0.3546155611927929 |

- Strong brightness differences accompany the coarse partitions: raw k-means mean brightness **0.5895659868639059 vs 0.40247280714944833**; raw Ward **0.434281499544606 vs 0.6359284223004149**; histogram k-means **0.3888213004897839 vs 0.5723226308922651**; histogram Ward **0.572337695381222 vs 0.4014303546420202**. This supports an appearance-based interpretation without proving a single causal factor determines each assignment.
- Representative-selection rule: three members nearest each empirical cluster mean in **retained PCA space**, tie by source index. Selection does not use true labels; labels are added only for display. All 24 selected images and exact distances:
| representation | method | cluster | rank | train_row | official_train_index | true_class | distance_to_empirical_centre |
| --- | --- | --- | --- | --- | --- | --- | --- |
| raw_pixels | kmeans | 0 | 1 | 3819 | 9648 | ship | 13.836023969443353 |
| raw_pixels | kmeans | 0 | 2 | 107 | 23732 | airplane | 17.69126737060793 |
| raw_pixels | kmeans | 0 | 3 | 2781 | 8474 | frog | 19.75992240776188 |
| raw_pixels | kmeans | 1 | 1 | 2291 | 23479 | frog | 13.621404343553406 |
| raw_pixels | kmeans | 1 | 2 | 940 | 47071 | frog | 14.336666475327984 |
| raw_pixels | kmeans | 1 | 3 | 1235 | 6173 | deer | 14.641407442560642 |
| raw_pixels | ward | 0 | 1 | 1928 | 48400 | frog | 13.289270008389638 |
| raw_pixels | ward | 0 | 2 | 3709 | 40841 | bird | 14.044978998066242 |
| raw_pixels | ward | 0 | 3 | 1208 | 49020 | bird | 14.3162455773361 |
| raw_pixels | ward | 1 | 1 | 514 | 41434 | ship | 18.846025129082683 |
| raw_pixels | ward | 1 | 2 | 3819 | 9648 | ship | 18.933376880571327 |
| raw_pixels | ward | 1 | 3 | 2912 | 29810 | cat | 21.316965874584056 |
| rgb_histograms | kmeans | 0 | 1 | 2594 | 37264 | automobile | 1.382534748281318 |
| rgb_histograms | kmeans | 0 | 2 | 989 | 15308 | automobile | 1.396747812798994 |
| rgb_histograms | kmeans | 0 | 3 | 3231 | 21221 | truck | 1.407007910724518 |
| rgb_histograms | kmeans | 1 | 1 | 3363 | 27903 | dog | 1.5057578847978104 |
| rgb_histograms | kmeans | 1 | 2 | 3359 | 48048 | dog | 1.5494567235064989 |
| rgb_histograms | kmeans | 1 | 3 | 3837 | 10597 | dog | 1.560574181792363 |
| rgb_histograms | ward | 0 | 1 | 80 | 35140 | bird | 1.4810180322134918 |
| rgb_histograms | ward | 0 | 2 | 3363 | 27903 | dog | 1.5543812166150004 |
| rgb_histograms | ward | 0 | 3 | 3359 | 48048 | dog | 1.5914831003387617 |
| rgb_histograms | ward | 1 | 1 | 3231 | 21221 | truck | 1.429084798476836 |
| rgb_histograms | ward | 1 | 2 | 989 | 15308 | automobile | 1.4634117120324177 |
| rgb_histograms | ward | 1 | 3 | 839 | 43662 | ship | 1.4686112890319558 |

- Figures `figures/b3_representatives_raw_pixels__kmeans.png`, `...raw_pixels__ward.png`, `...rgb_histograms__kmeans.png`, `...rgb_histograms__ward.png`; full numerical source `outputs/b_representatives.csv`.
- Visual observations: raw k-means cluster 0 representatives share grey backgrounds (ship, airplane, frog), cluster 1 includes green/brown animal scenes. Raw Ward's bright-cluster representatives include two ships and a cat with pale backgrounds. Histogram k-means has automobile/truck central examples versus three largely pale-coloured dogs; histogram Ward also mixes bird/dog central examples and vehicle/ship central examples. These are three **central** samples, not evidence of pure clusters: full contingency tables include every class in both clusters.
- Similar-looking pale dog examples (IDs 27903 and 48048) recur among histogram representatives; possible photographic redundancy is an observation to retain, not a newly verified duplicate or an excuse to change fitted data after selection.

### Plot inventory, interpretation scope and readability revision

- `b1-variance-plot` → `figures/b1_pca_variance.png`: exact component curves in `b_pca_variance.csv`; target/minimal counts in PCA summary.
- `b2-selection-freeze` → `figures/b2_cluster_selection.png`: all 56 scores and k-means inertias from selection CSV; selected k=2 in every comparison.
- `b3-pca-projections` → `figures/b1_pca_2d_posthoc_classes.png`: 5,000 points/representation, true-label colours only after selection, PC variance percentages on axes. Considerable overlap visible; the plot contains only 38.41%/31.75% of feature variance and is not a proof of overlap in every retained dimension.
- Same cell → `figures/b3_pca_cluster_projections.png`: four fixed cluster assignments projected to PC1/PC2; actual clustering remains in 99/27 dimensions. Cluster IDs arbitrary across methods; do not compare colour identity between panels as a semantic mapping.
- `b3-contingency-plots` → `figures/b3_class_cluster_distributions.png`: four exact count tables divided by 500/class; all class distributions spread across both clusters.
- `b3-representative-images` → four representative grids listed above, three images per each of two clusters per model, total 24 images. Images/IDs/labels visually inspected; plots are legible.
- First visual review showed a 20-colour continuous colourbar for two cluster IDs and the 99-PC target squeezed into a 3,072-component x range. Changed to a discrete k-colour map and a target-focused PCA x range; removed scatter marker outlines for legibility. Preserved originals as `figures/b3_pca_cluster_projections_initial_colours.png` and `figures/b1_pca_variance_full_range.png`.
- Rerun made **no change to representations, PCA settings, candidate k, seeds or scoring/selection rules**. Added post-selection appearance summaries to substantiate visual interpretation. Exact PCA variance values, selected settings, silhouettes and assignment SHA-256 hashes match run 1; readability changes do not constitute improved model results.

### Timings and verification

- First execution: full A+B notebook **36.06820187496487 s**; Part B **25.269282583030872 s**; clustering/scoring **4.492448374978267 s**.
- Final execution: full A+B notebook **44.37858183402568 s**; Part B **24.342253708047792 s**; clustering/scoring **3.5478851669467986 s**. Final PCA timings are in the table above; run-1 PCA timings are in `outputs/b_run1_pca_summary.csv`.
- Wall times include execution/plot overhead; these two runs are not a controlled hardware benchmark. Ward cache was populated during run 1 and reused later; fit timings are therefore cache-sensitive. Per-fit and score timings are saved for all candidates in both run-specific/current score CSVs.
- Preserved run 1: `outputs/b_run1_summary.json`, `b_run1_pca_summary.csv`, `b_run1_cluster_selection_scores.csv`, `b_run1_selection_frozen.json`. Current final summaries omit the `run1` infix.
- Verified schema, sequential counts, no errors, 16 inline figures, all scoring subsets cover every candidate cluster, declared selection maxima, saved label/assignment checksums, contingency totals (5,000; 500/class), normalised fractions and exact run-1/final PCA/selection equality.

### Links to Part C and limits to retain

- Histogram features discard spatial arrangement by construction; raw pixel coordinates retain layout but are sensitive to shifts/background variation. Both fixed pipelines provide only weak recovery of class labels under the declared 90%-variance/Euclidean clustering choices.
- Measured appearance differences, mixed clusters and Part A's background-similar pairs support testing the planned spatial CNN and augmentation on validation data. They do not prove that the CNN will avoid background reliance or predict exact test confusions.
- Retain cat/dog, deer/frog and airplane/ship training-data relationships for comparison with **later observed** validation/final confusion patterns; do not assume those confusions will occur or use test results to redesign the model.
- Fixed one-seed/one-scoring-subset study; no confidence intervals or multi-seed stability claim. Cluster selection favours coarse geometry here. Ninety-percent variance may discard useful class information. RGB histograms offer a simple handcrafted contrast, not a strong learned embedding.
- Part B is limited to **one report page**. Nine diagnostic figures are notebook evidence, not a requirement to paste every figure into that page. Student chooses a compact selection/PCA/cluster summary and writes all report prose/captions/takeaways/reflection independently.
- Core Part B requirements are now implemented/executed; no pretrained representation used, no labels used for fitting/selection, two clustering methods compared, all metrics saved. No report/reflection text drafted. Part C remains unimplemented; final classifier test count **0**.

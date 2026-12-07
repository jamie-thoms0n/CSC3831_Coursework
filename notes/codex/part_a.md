# Part A development notes

## 2026-12-07 — Step 01: report evidence requirements

Source: `cvai_coursework_2026-1.pdf`, p. 2; marking criteria p. 4. **Maximum 1 report page; 30%.** This is a requirements inventory; no data analysis has been performed.

| Criterion | Required report evidence | Most useful details to retain in development notes |
| --- | --- | --- |
| A1: description and visualisation, 10 marks | Images per class; image size; mean and standard deviation of each colour channel; grid with only one example per class | Exact class counts and which split they describe; shapes/dtypes/value ranges; RGB means/stds with scaling and calculation scope; example indices, labels and figure path |
| A2: data quality, 10 marks | Near-duplicates within training and between training/test; poor-quality or ambiguous images; look-alike classes; at least one numerical method, beyond visual inspection | Method/representation, thresholds, number of comparisons, numerical scores/counts, identified indices/pairs/classes, representative images, limitations and candidate false positives |
| A3: preprocessing and justification, 10 marks | Normalisation, any cleaning, and planned Part C augmentation; every pipeline step linked to findings | Exact transform parameters/order; training statistics used; decisions to retain/remove images and resulting counts; evidence supporting each choice; expected links to Parts B/C |

- Record both numerical evidence and visual context; a grid alone cannot satisfy the numerical data-quality requirement.
- Distinguish a measured near-duplicate candidate from a confirmed duplicate and an ambiguous image from a verified label error.
- Record whether test images were inspected for the required train/test duplicate audit, and avoid turning that audit into model selection or test-label tuning.
- Keep source figure paths, selected image IDs, caption requirements and numerical takeaways available for the student's report preparation; do not draft final report prose.
- Reflection requirement: short paragraph about what worked, what would change, and effects on Parts B/C. **Student alone must write it without AI help** (p. 4); do not supply reflection wording or personalised reflection content.
- Pending evidence: all actual counts, statistics, quality-check outputs, preprocessing decisions and figure paths remain **unverified / not yet available**.

## 2026-12-07 — Step 02: planned audit clarified (not executed)

- `plan.md` now distinguishes exact content duplicates, numerical near-duplicate candidates and visually confirmed matches. Planned near-duplicate score: RMSE over original `[0,1]` RGB pixels, computed in chunks, with a documented threshold frozen before train/test auditing.
- Planned full comparison scope: 5,000 training images produce 12,497,500 distinct within-train pairs; 5,000 × 500 yields 2,500,000 train/test pairs. These are combinatorial workload counts, not observed duplicate counts. Exclude diagonal and symmetric repetitions; retain threshold counts, score ranges and closest-three-pair IDs.
- Brightness/contrast tail flags (prospective 1% tails) are candidate-review tools, not automatic deletion rules. Blur needs a separate sharpness measure. Class-centroid distances describe average appearance rather than establishing semantic ambiguity.
- Planned normalisation: training-only population channel mean/std on `[0,1]` pixels. Planned augmentation candidate: horizontal flip p=0.5 and 32-pixel crop with 4-pixel padding, training only; baseline has no augmentation.
- Removed expected class-pair findings and suggested reflection content. Cleaning decisions and numerical thresholds require actual evidence; no images were audited, removed or plotted in this step.

## 2026-12-07 16:45 GMT — Step 03: Part A code added; execution pending

- Created code cells `a1-channel-stats`, `a1-class-grid`, `a2-exact-duplicates`, `a2-near-duplicates`, `a2-pair-grid`, `a2-quality-metrics`, `a2-quality-plots`, `a2-class-similarity`, `a3-preprocessing`, `a3-augmentation-preview` in `notebook.ipynb`.
- Fixed candidate RMSE threshold **0.05** before running comparisons (equivalent to 12.75 raw intensity levels); treat as a screening threshold, not a confirmed duplication boundary. Float64 RMSE distances are chunked with 32 MiB working-memory target and BLAS threads limited to 4. Closest distances are checked independently by direct pixel RMSE.
- Quality flags use training 1st/99th brightness percentiles and 1st percentiles for grayscale contrast and Laplacian variance; grayscale weights 0.299/0.587/0.114, Laplacian boundary mode `reflect`. Flags are retained for visual review, not automatic cleaning.
- Numerical results and visual interpretations remain pending. Planned outputs are under `outputs/a_*.json`, `outputs/a_*.csv` and `figures/a*.png`; actual files/results will be recorded after execution and inspection.

### Step 03a — image-level ambiguity screening added before execution

- Added code cell `a2-ambiguity-screen`; notebook now has **13 code cells / 0 Markdown cells**, superseding the initial 12-cell count. Updated `plan.md` to record this explicit screening method.
- For each training image, compute RMSE to all ten training class centroids on `[0,1]` RGB pixels; relative margin = `(second_smallest_distance - smallest_distance) / max(second_smallest_distance, 1e-12)`. Flag the bottom 1% of margins and plot six smallest-margin examples, breaking margin ties by source index.
- Reason: brightness/contrast/sharpness flags do not directly screen for ambiguity; this adds an image-level numerical appearance-similarity indicator. It uses training labels to construct class centroids for Part A only; no such labels will select Part B clustering settings.
- Limitations: centroid distances are dominated by average colour/layout and include each sample in its own class centroid. Low margin is neither a semantic-ambiguity finding nor proof of a wrong label. Candidate review and actual scores remain pending.

## 2026-12-07 — Step 04: executed Part A results and visual review

### Scope and execution

- Final notebook: **14 code cells, 0 Markdown cells**, execution counts 1–14 in order; no error outputs; **7 inline figures**. Cell IDs and exact durations are in `outputs/a_execution_manifest.json`.
- First successful 13-cell run: **11.350551832932979 s** total nbclient wall time. Final 14-cell run after visual-review recording and augmentation revision: **12.62731829204131 s**. These include kernel/plot work and are not training times.
- Scope is sampled subsets, not all 60,000 source images: **5,000 train / 500 validation / 500 test**, seed **40**, exactly **500 / 50 / 50 per class**. Every image is 32×32×3 RGB, uint8, observed range 0–255 in all splits. Train/validation source-index overlap **0**.
- All sampled images retained: **0 removals; 5,000 current training images**. Sampling source identities and index checksums are in `outputs/split_info.json`; local original indices in `outputs/split_indices.npz`; class-count table in `outputs/split_counts.csv`.

### A1 — measured training-channel statistics

- Cell `a1-channel-stats`; training pixels converted to float32 `[0,1]`, with mean and population std (`ddof=0`) accumulated in float64 across image/height/width axes. Validation/test pixels do not fit these statistics.
| channel | mean | population_std |
| --- | --- | --- |
| R | 0.4918481653922696 | 0.24692346831222395 |
| G | 0.482164282100348 | 0.24298188468818854 |
| B | 0.44569496996759234 | 0.2613121848487143 |

- Exact source: `outputs/a_channel_stats.csv`. Normalisation check in `outputs/a_preprocessing.json`:
- Normalised means: `[-9.646727860967985e-17, 2.3314683517128286e-19, 5.753175713607561e-17]`.
- Normalised population stds: `[1.0000000000000033, 1.0000000000000002, 1.0000000000000022]`.

### A1 — class grid

- Cell `a1-class-grid`; `np.random.default_rng(40)` selects one training row per class. Figure `figures/a1_class_examples.png` is a 2×5 grid containing exactly one example per class; no resizing/interpolation smoothing.
| class | train_row | official_train_index |
| --- | --- | --- |
| airplane | 2893 | 6313 |
| automobile | 3639 | 41859 |
| bird | 114 | 7552 |
| cat | 3491 | 49478 |
| deer | 2076 | 4263 |
| dog | 4766 | 15130 |
| frog | 142 | 5268 |
| horse | 254 | 41473 |
| ship | 1976 | 36650 |
| truck | 3316 | 30637 |

- Exact IDs also in `outputs/a_example_indices.csv`. Reviewed grid is labelled/legible; native 32×32 images visibly limit fine object detail. This is the required descriptive grid; subsequent diagnostic/augmentation figures are separate.

### A2 — exact and near-duplicate audit

- Cell `a2-exact-duplicates`: SHA-256 groups confirmed by pixel equality. Exact matches: **0 within-training pairs / 0 affected images; 0 train/test pairs / 0 affected training or test images** (`outputs/a_exact_duplicates.json`).
- Cell `a2-near-duplicates`: per-value RMSE over 3,072 raw RGB values scaled to `[0,1]`, float64, fixed screening threshold **0.05**. Compared **12,497,500** distinct within-training pairs and **2,500,000** train/test pairs; no self-pairs or symmetric repeats. Candidate counts below threshold: **0 in both scopes**.
- within_train: minimum RMSE **0.06612133838763332**, maximum **0.9255395665031397**; first-run audit **0.9362033749930561 s**, final-run audit **1.006867374991998 s**.
- train_test: minimum RMSE **0.06441051806379912**, maximum **0.9088748516991736**; first-run audit **0.10497691598720849 s**, final-run audit **0.11661870800890028 s**.

- Closest pairs displayed by `a2-pair-grid` in `figures/a2_nearest_pairs.png`; numerical details in `outputs/a_nearest_pairs.csv`, review decisions in `outputs/a_visual_pair_review.csv`:
| scope | left_source_index | right_source_index | left_class | right_class | rmse | visual_review |
| --- | --- | --- | --- | --- | --- | --- |
| train/train | 38226 | 4643 | truck | truck | 0.06612133838763332 | Likely near-duplicate: same truck/scene with small differences |
| train/train | 45320 | 49135 | bird | frog | 0.06749091723390865 | Distinct objects: bird/frog with similar green backgrounds |
| train/train | 29738 | 9650 | deer | deer | 0.06768279284946896 | Likely near-duplicate: same deer/scene with small differences |
| train/test | 11650 | 6738 | bird | airplane | 0.06441051806379912 | Distinct objects: bird/airplane against similar blue backgrounds |
| train/test | 21710 | 3912 | ship | ship | 0.06969373268173862 | Distinct ship scenes with similar horizon/background appearance |
| train/test | 9664 | 3912 | ship | ship | 0.07626288277518219 | Distinct ship scenes with similar horizon/background appearance |

- **Important false negatives:** the truck and deer within-training pairs visually appear to show the same scenes with small differences; both RMSE values exceed 0.05. Thus **2 likely near-duplicate pairs were identified among the 3 reviewed within-training pairs despite 0 numerical threshold candidates**. Do not report “no near-duplicates”. Original threshold/results are retained honestly, not retuned using test examples.
- Bird/frog pair shares green appearance but shows distinct objects. Bird/airplane train/test pair shares largely blue backgrounds but shows distinct objects. Reviewed ship train/test pairs differ in object/background geometry; none of the 3 reviewed cross-set pairs was judged a likely duplicate. This is limited shortlist review, not proof of no other semantic duplicates.
- Retained within-training likely duplicates because they are valid examples, only limited redundancy is documented, and no reviewed cross-set duplication was established. Disclose redundancy; preserving class balance alone would not justify retaining confirmed train/test leakage.
- Raw RMSE can miss spatially shifted/photometrically altered duplicates and can favour shared backgrounds. No exhaustive perceptual duplicate guarantee is claimed.

### A2 — quality metrics and inspection candidates

- Cell `a2-quality-metrics`: grayscale weights 0.299/0.587/0.114; brightness is grayscale image mean, contrast is grayscale population std; sharpness is variance of grayscale Laplacian with `reflect` boundary mode. Per-image metrics use `[0,1]` scale.
- Thresholds (pandas linear quantiles):
  - `brightness_low` = **0.2132199879730797**.
  - `brightness_high` = **0.7925881583072442**.
  - `contrast_low` = **0.06829404142730157**.
  - `sharpness_low` = **0.004929707146987138**.
- Counts: **low_brightness: 50**, **high_brightness: 50**, **low_contrast: 50**, **low_sharpness: 50**, **any_flag: 175**.
- Each of four 1% tail flags selects 50 images by construction; **175 distinct images (3.5%)** satisfy at least one. These are not measured bad-image prevalence or label-error counts.
- Complete 5,000-row metrics/flags: `outputs/a_quality_metrics.csv`; all flagged source IDs: `outputs/a_quality_flags.json`. Summary statistics in `outputs/a_quality_summary.csv`; across-image summary std uses pandas `ddof=1` (different from per-image population contrast).
|  | brightness | contrast | laplacian_variance |
| --- | --- | --- | --- |
| count | 5000.0 | 5000.0 | 5000.0 |
| mean | 0.480902268085749 | 0.1957458581633869 | 0.03395385881654509 |
| std | 0.12272039040383714 | 0.059940352785619634 | 0.019521904292115415 |
| min | 0.07708573352243775 | 0.030746355143964076 | 0.0009030511881400784 |
| 25% | 0.3998939429704933 | 0.15274027007236474 | 0.019697079175098435 |
| 50% | 0.4739330051434081 | 0.19453414344999456 | 0.030334999245050627 |
| 75% | 0.5556938038571388 | 0.23665878550706043 | 0.04412730838443015 |
| max | 0.9893993401783518 | 0.4206180142643933 | 0.16301163471583116 |

- Cells `a2-quality-plots`: `figures/a2_quality_distributions.png` shows 40-bin histograms of each metric; brightness/contrast are centrally concentrated, Laplacian variance has a longer right tail. All underlying values are retained in the metrics CSV.
- `figures/a2_quality_examples.png` displays the following deterministic extremes (`outputs/a_quality_examples.json`):
| reason | source_index | class | metric | value |
| --- | --- | --- | --- | --- |
| Minimum brightness | 44674 | automobile | brightness | 0.07708573352243775 |
| Maximum brightness | 9881 | airplane | brightness | 0.9893993401783518 |
| Minimum contrast | 26723 | airplane | contrast | 0.030746355143964076 |
| Minimum sharpness | 11650 | bird | laplacian_variance | 0.0009030511881400784 |

- Visual observations: automobile 44674 remains recognisable against a dark background; airplane 9881 is faint on a near-white background; airplane 26723 has low foreground/background contrast; bird 11650 is a small object against mostly blue sky. Low Laplacian variance here reflects limited structure/object occupancy as well as possible blur; it is not a blur diagnosis.
- Reviewed these four extrema, not every flagged image. No verified label errors or automatic deletions follow from these flags.

### A2 — class-centroid similarity

- Cell `a2-class-similarity`: one 32×32×3 training mean image per class; RMSE on `[0,1]` RGB centroids. Figure `figures/a2_class_centroid_rmse.png`; full 10×10 numerical matrix `outputs/a_centroid_rmse.csv`; all 45 off-diagonal pairs ranked in `outputs/a_class_pair_ranking.csv`.
- Exact ranked distances:
| class_a | class_b | centroid_rmse |
| --- | --- | --- |
| cat | dog | 0.03191163362770602 |
| deer | frog | 0.034729567017460196 |
| bird | cat | 0.03504999002382993 |
| bird | horse | 0.035355510504309975 |
| cat | deer | 0.03841540399427673 |
| deer | dog | 0.043717970079031186 |
| bird | deer | 0.0442640663214632 |
| cat | horse | 0.04477072119157739 |
| cat | frog | 0.05014240187546818 |
| bird | dog | 0.05042116058856466 |
| deer | horse | 0.05228823913216363 |
| dog | frog | 0.057123038515410535 |
| bird | frog | 0.05938507246734844 |
| airplane | ship | 0.06045076795301146 |
| dog | horse | 0.06262230890080815 |
| frog | horse | 0.06662810398393867 |
| automobile | bird | 0.06777811091816952 |
| automobile | truck | 0.06939523670465371 |
| ship | truck | 0.0742745074735618 |
| automobile | cat | 0.07640820532329051 |
| automobile | horse | 0.07711895486486685 |
| automobile | frog | 0.0874054868643049 |
| automobile | deer | 0.09043565704925989 |
| automobile | dog | 0.09351913960766316 |
| automobile | ship | 0.09608959032422879 |
| airplane | truck | 0.09670306220770057 |
| horse | truck | 0.09896757527167986 |
| bird | truck | 0.10163778248943287 |
| bird | ship | 0.11247039788762579 |
| airplane | bird | 0.1149550308100846 |
| cat | truck | 0.11606785312983886 |
| airplane | automobile | 0.1196379298861885 |
| airplane | horse | 0.11973815883854581 |
| horse | ship | 0.12233138345259986 |
| cat | ship | 0.12677991847102985 |
| airplane | cat | 0.12720467732568946 |
| dog | ship | 0.13397767806330924 |
| dog | truck | 0.13439439125122885 |
| airplane | dog | 0.13472657685146686 |
| deer | truck | 0.13606167140581704 |
| frog | truck | 0.13654674737547282 |
| deer | ship | 0.14996288305362093 |
| airplane | deer | 0.15044712660084664 |
| frog | ship | 0.15763791890203094 |
| airplane | frog | 0.1675993160477001 |

- Cat/dog is closest; deer/frog is second. These are observed mean-appearance similarities, not model confusions or proven semantic look-alikes. Do not substitute expected pairs such as deer/horse for the measured ranking.

### A2 — image-level centroid-margin ambiguity screen

- Cell `a2-ambiguity-screen`: `(second_centroid_RMSE - first_centroid_RMSE) / max(second_centroid_RMSE, 1e-12)`. The 1st-percentile threshold and counts below are outputs, not a semantic confidence estimate.
- Threshold **0.0005943244184924495**, flagged **50** training images. Margin summary: `{'count': 5000.0, 'mean': 0.04541355931707555, 'std': 0.04000704289911783, 'min': 5.18379318336686e-07, '25%': 0.015337658095428638, '50%': 0.03449796756001916, '75%': 0.06383315094013495, 'max': 0.31165847995557344}`.
- Complete values: `outputs/a_ambiguity_metrics.csv`; selected six examples and summary: `outputs/a_ambiguity_summary.json`; figure `figures/a2_ambiguity_candidates.png`.
| official_train_index | actual_class | nearest_centroid | second_centroid | first_rmse | second_rmse | relative_margin |
| --- | --- | --- | --- | --- | --- | --- |
| 27541 | ship | automobile | dog | 0.23083664720304775 | 0.2308367668640536 | 5.18379318336686e-07 |
| 7773 | dog | cat | dog | 0.15963756686489122 | 0.1596396579686416 | 1.3098898964001665e-05 |
| 38715 | ship | truck | ship | 0.273865063585208 | 0.27386924234086496 | 1.5258214545123187e-05 |
| 41722 | frog | frog | bird | 0.12447567228413399 | 0.12447854677039843 | 2.3092222226431665e-05 |
| 13589 | frog | cat | deer | 0.14014540250726848 | 0.14015166244552923 | 4.466545848636143e-05 |
| 3106 | frog | cat | bird | 0.1658492544859284 | 0.16585667876559443 | 4.4763224015302935e-05 |

- Visual review: the two displayed ship images remain recognisable as ships even when the nearest centroid labels include automobile/dog/truck. This demonstrates false semantic implications from average colour/layout. Dog 7773 has a cat/dog centroid tie and a close-up face; the frog examples have green/brown clutter and limited detail. These are candidate observations, not confirmed mislabels or a validated ambiguity detector.
- Includes each sample in its own class centroid; no held-out performance interpretation. Labels are used for this Part A audit only and must not select Part B parameters.

### A3 — preprocessing decisions and change from initial preview

- Cells `a3-preprocessing`, `a3-augmentation-preview`, `a3-review-decisions`; exact decisions/evidence in `outputs/a_preprocessing_evidence.csv` and transform/statistics configuration in `outputs/a_preprocessing.json`.
- Preserve native 32×32 RGB resolution. Apply ToTensor + measured training-channel normalisation to baseline/validation/test; no validation/test augmentation or fitting.
- Training augmentation candidate: horizontal flip **p=0.5**, random crop **32×32**, padding **4 pixels**, now **`padding_mode='reflect'`**. Preview uses a forked PyTorch RNG seeded 40 and the first five fixed class-grid examples (airplane through deer), avoiding changes to subsequent RNG state.
- First preview with default zero padding visibly introduced black strips. Preserved as `figures/a3_augmentation_preview_zero_padding.png`, with original configuration `outputs/a_preprocessing_initial.json`. Replaced padding by reflection to avoid those artificial black borders; revised figure `figures/a3_augmentation_preview.png` was visually inspected.
- Reflection removes black strips but may mirror boundary content; cropping can truncate edge objects (visible on the airplane). Candidate benefit remains **unmeasured** until Part C validation comparison; baseline remains augmentation-free.
- Both successful executions have identical split-derived RGB statistics and all duplicate-audit numerical values/counts (except elapsed time), checked programmatically. The update changes augmentation/visible review records, not sampling or data cleaning.
- Final review retains **5,000 training images**, removes **0**, and records two likely within-training near-duplicate pairs in the inspected shortlist. Quality/centroid candidates do not establish image/label errors. This stage does not finalise report figures/prose or write reflections.

## 2026-12-07 — Step 05: Part B development reran existing Part A

- Two fresh-kernel full A+B executions repeated the existing 14 Part A cells; Part A algorithms, subset, cleaning and augmentation settings unchanged. Current numerical audit outputs retain **0 exact duplicates**, **0 candidates at RMSE ≤0.05**, and the existing **2 visually likely within-training near-duplicate pairs** in the reviewed shortlist. Do not confuse threshold zero with absence of near-duplicates.
- Seed **40**; fixed **5,000/500/500**, **500/50/50 per class**, source train-index checksum unchanged. RGB statistics/quality flags/class-centroid metrics are unchanged. **175 quality flags**, **50 centroid-margin flags**, **0 removals**; report/reflection prose remains untouched.
- Current `outputs/a_near_duplicates.json` timing (within_train) **0.945608958019875 s**; minimum RMSE **0.06612133838763332**; maximum **0.9255395665031397**; comparisons **12497500**. These durations replace the file's prior run timings without changing audit scores/counts.
- Current `outputs/a_near_duplicates.json` timing (train_test) **0.10202804196160287 s**; minimum RMSE **0.06441051806379912**; maximum **0.9088748516991736**; comparisons **2500000**. These durations replace the file's prior run timings without changing audit scores/counts.
- Later Part B representative grids repeat pale dog IDs 27903/48048. They look similar in appearance; no additional perceptual duplicate check or cleaning was performed on that observation. Detailed record is in Part B notes. No classifier test evaluation occurred.

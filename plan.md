# CSC3831 coursework development plan

## Authority, scope and development style

- **Primary authority:** `cvai_coursework_2026-1.pdf` for assessed tasks, dataset splits, report requirements and submission rules.
- **Secondary, loose guidance:** the six notebooks in `Practicals/` and `Practicals/Practical_Session_1.pdf` / `Practicals/Practical_Session_2.pdf`. Borrow clear coding conventions and relevant techniques; do not copy their workflow when it conflicts with the coursework.
- Use one sequentially executable `notebook.ipynb`, with short, readable **code cells and concise inline comments**. **Do not alternate Markdown explanation sections with code cells or add tutorial-style Markdown sections.** The headings in this planning document do not prescribe notebook Markdown cells.
- Follow familiar `np`, `pd`, `plt`, `sns` conventions; direct NumPy/pandas/scikit-learn operations; visible shapes, numerical summaries, tables and labelled plots. Use small helper functions for genuinely repeated operations.
- For Part C, use PyTorch with a custom `nn.Module`, explicit `forward`, `DataLoader`, and simple training/validation functions. These match the neural-network PDFs. Avoid unnecessary framework scaffolding or a large class hierarchy.
- User clarification: coding, debugging and experimental development assistance is authorised; the student writes the report. Do not draft report prose or reflections. The brief's page 4 AI-use statement remains recorded in the notes and should be checked against any separate module clarification.
- Deadline in the brief: **11 December 2026, 15:00**. Deliver an executed notebook and a student-written PDF report in one ZIP containing those two files.

## Phase 0: reproducibility, environment and evidence

### Workspace

- `notebook.ipynb`: all assessed computation, outputs and plots; runnable in order from a fresh kernel.
- `figures/`: saved report candidates with informative filenames, tight layouts and legible labels; PNG at 300 DPI and/or vector PDF as appropriate. Keep all detailed diagnostics in the notebook, even when omitted from the report.
- `outputs/`: split indices, machine-readable metrics, run configurations, histories, selected checkpoints, final predictions and cached feature maps as needed. These are development artefacts; submitted code must not require unavailable local files.
- `notes/codex/part_a.md`, `part_b.md`, `part_c.md`, `general.md`: detailed timestamped development records. **Do not modify `notes/antigravity/`.**
- Keep downloaded data, credentials, caches and unnecessary large artefacts out of version control. Choose local CPU/GPU or Colab based on available compute; record the actual environment.

### Seeding and sampling

- **`SEED = 40`**, the sum of the supplied student-ID digits. Record the seed rather than the full ID in development notes.
- Seed Python, NumPy, PyTorch, stochastic scikit-learn operations and data-loader shuffling. Record deterministic settings and any device-dependent limitations; seeding alone is not a guarantee of identical results across hardware.
- Preserve CIFAR-10's official **50,000 training / 10,000 test** source split, with RGB images of **32 × 32 × 3** across **10 classes**.
- Use reproducible stratified random sampling as an explicit design choice; stratification is not an additional requirement of the brief.
- From the official training pool, select **5,500** images, **550 per class**, then partition that selected pool into disjoint **5,000 training / 500 validation** images: **500 / 50 per class**. Use the remaining source images only as unused data.
- Select **500 test** images from the official test pool, **50 per class**, independently of model performance.
- Save source indices and their source-pool identity. Assert expected counts, unique indices and zero train/validation overlap. Index values from different source pools are not directly comparable identifiers.
- Compute preprocessing statistics on training images only. Use training data only for Part B feature fitting, PCA and clustering.
- If compute requires a smaller training set, the brief permits a smaller class-balanced subset: record its exact size and reason before comparing models. Keep validation/test definitions fixed.

### Logging and practical checks

- Record package versions, OS, CPU, accelerator/device, available memory, seed, split sizes and saved index paths.
- For each experiment/plot record notebook cell ID or code-comment identifier, exact settings and outputs, file paths, previous-run differences and their rationale, elapsed time and caveats. Distinguish measured results from hypotheses.
- Use checks for shapes, finite values, class counts, split separation and inference/metric consistency. Avoid an unnecessary testing framework for simple notebook operations.
- Track sources for data, methods and software as they are used. Do not invent references or experimental outcomes.

## Part A: preprocessing and EDA — 30%, maximum 1 report page

### A1: data description and visualisation — 10 marks

- Display measured class counts for train/validation/test, image dimensions, dtype and range.
- Scale training pixels to `[0, 1]`. Compute population mean/std for each RGB channel across all training pixels; record values, calculation axes and scaling convention.
- Save a labelled grid with **exactly one example per class**. Choose examples reproducibly and record source indices. Report figures require a caption and a student-written one-line takeaway.

### A2: quantitative quality investigation — 10 marks

- **Exact duplicates:** compare image-content hashes, confirming any matches by pixel equality, within training and between training/test. Record unique pairs and affected-image counts separately.
- **Near-duplicates:** use raw `[0, 1]` pixels with an explicitly defined per-pixel/channel RMSE measure. Process comparisons in chunks; exclude self-pairs and count each within-training pair once. For 5,000 training images there are **12,497,500** distinct within-training pairs; train/test has **2,500,000** pairs.
- Before interpreting candidate matches, document a numerical candidate threshold and its rationale. If calibrated using training candidates, freeze it before the train/test audit and record that process. Report threshold, candidate counts, score range and the closest three pairs with indices. Inspect candidates visually; nearest pairs alone do not establish duplication.
- Keep exact duplicates, near-duplicate candidates and confirmed visual matches distinct. Zero exact matches does not imply zero near-duplicates; an imperfect similarity measure cannot prove their complete absence.
- **Quality/ambiguity:** compute brightness and grayscale contrast summaries, flagging predeclared tails such as the bottom/top 1% where applicable. If claiming blur, add a separately defined sharpness measure. Low contrast alone is not blur or a bad label. Review flagged images and record uncertainty; do not automatically remove unusual examples.
- **Look-alike classes:** calculate training class-centroid distances, stating feature scaling and metric. Rank measured closest pairs and inspect representative examples. A centroid comparison measures average appearance, including colour/layout; do not present it as proof of semantic ambiguity.
- **Ambiguity screening:** measure each training image's relative RMSE gap between its two nearest class centroids, flag the bottom 1% and inspect the six lowest-margin candidates. This adds image-level numerical screening; it is not a label-error detector and does not establish semantic ambiguity.
- Do not preselect expected confusing classes or write expected background effects as findings.
- Keep the required train/test duplicate audit separate from model selection. Log any training-only cleaning decisions; preserve the sampled validation/test sets and disclose any residual overlap concern.

### A3: preprocessing and justification — 10 marks

- Define training-channel normalisation using the measured training means/stds; reuse those values for validation/test.
- Retain valid but unusual images unless there is documented evidence for cleaning. Record every removal and revised class count. Check near-duplicate evidence as well as exact duplicates before deciding what to retain.
- Specify candidate training-only augmentation: horizontal flip `p=0.5` and random crop to `32 × 32` with `4` pixels of reflection padding. Reflection replaces default zero padding after the initial preview showed artificial black borders. Confirm label preservation and inspect transformed training examples. Add other transforms only if justified by observed evidence and tested on validation.
- Record a finding-to-decision table linking each normalisation, cleaning and augmentation choice to actual EDA evidence. Treat expected benefits as hypotheses until tested.
- Part C baseline uses normalisation **without augmentation**; augmentation is introduced as a controlled experiment. Validation/test use deterministic preprocessing only.
- Required reflection: student writes it independently, without AI assistance. Do not supply reflection content.

## Part B: unsupervised learning — 30%, maximum 1 report page

### B1: feature comparison and PCA — 10 marks

- Use the same 5,000 training samples and fixed sample order for both representations.
- **Raw pixels:** flatten the Part A normalised images to **3,072 features**.
- **Alternative:** compute three separate RGB histograms on original `[0, 1]` images, **16 equal-width bins per channel over `[0, 1]`**, normalise each channel histogram by its pixel count, and concatenate to **48 features**. This is the core handcrafted comparison; do not add HSV/spatial histograms or embeddings to the required scope.
- Apply a training-fitted `StandardScaler` to each representation before PCA; document that this is feature-wise scaling for Part B, distinct from channel-wise CNN normalisation. Record constant-feature handling and resulting matrix shapes.
- Fit PCA separately for each representation with a declared solver/seed. Retain the **smallest component count reaching at least 90% cumulative explained variance**; fix this rule before label-based interpretation. Record exact component counts and retained variance.
- Plot cumulative explained variance and PC1/PC2 displays. Distinguish the two-dimensional display from the retained-dimensional space actually clustered; report the variance shown by PC1/PC2.
- Pretrained embeddings are permitted by the brief in Part B if network/training data are named, but are an optional extension only. They do not relax Part C's prohibition on off-the-shelf models.

### B2: clustering and label-free selection — 10 marks

- Core methods: **k-means** and **Ward agglomerative clustering with Euclidean distance**, on each retained PCA representation.
- Evaluate `k = 2, …, 15`. Set k-means `n_init=10`, `random_state=SEED`; record all effective settings and algorithm versions.
- Primary cluster-count rule: maximise mean silhouette within each representation/method. Use the same fixed seed-selected subset of **1,000 training rows** for silhouette calculations across candidates to control cost; record row indices and cluster coverage. If a candidate's subsample makes silhouette undefined, use the same full-data scoring scope for all candidates in that comparison and disclose the change.
- Break exact score ties by smaller `k`. K-means inertia/elbow plots are secondary descriptive evidence; do not override the declared selection rule after inspecting labels.
- Compare the two algorithms within each representation. Treat cross-representation silhouette comparisons cautiously because the feature geometries differ.
- Do not use class labels to choose representation settings, PCA dimensions, `k` or clustering hyperparameters. Labels already used for sampling/Part A remain excluded from Part B selection.
- DBSCAN and its tuning are optional extensions, not required work.

### B3: post-selection evaluation and interpretation — 10 marks

- Freeze configurations and selected cluster counts before joining true training labels for interpretation.
- Record cluster sizes, cluster/class contingency counts, **ARI and NMI**, and representative sample indices. Cluster IDs are arbitrary and need not correspond one-to-one to class IDs.
- Examine which classes group or split, distinguishing observed patterns from hypotheses about colour, background, shape or texture.
- Link measured structure and limitations to Part A and to hypotheses that Part C can test. Do not assert that clustering proves a particular CNN design necessary or predicts its eventual errors.
- Required reflection: student writes it independently, without AI assistance.

## Part C: custom CNN — 40%, maximum 2 report pages

### C1: baseline and model design — 10 marks

- Define the network from basic PyTorch layers; **no off-the-shelf model architecture or pretrained weights**. Dataset/transformation utilities are allowed; do not import library model constructors for Part C.
- Planned baseline: `Conv2d(3,32,3,padding=1) → ReLU → MaxPool2d(2)`; `Conv2d(32,64,3,padding=1) → ReLU → MaxPool2d(2)`; flatten; `Linear(64*8*8,128) → ReLU → Linear(128,10)`. Print the model and parameter count and verify tensor dimensions.
- Core training settings: cross-entropy on logits, Adam `lr=1e-3`, batch size **64**, **25 epochs**, seed **40**. Keep these fixed across the baseline and isolated comparisons. Log effective defaults and any change prompted by a validation-only pilot before the core comparison starts.
- Use simple explicit training/validation loops, correct `train()`/`eval()` modes and gradient-disabled validation. Compute epoch losses weighted by sample count and accuracy from total correct predictions.
- Baseline gets deterministic normalisation without augmentation, batch normalisation or dropout. Keep validation/test transforms deterministic for every variant.
- Save epoch-level train/validation loss and accuracy, validation macro-F1, checkpoints and hardware/timing records. Plot baseline train/validation curves; additional variant curves stay available in the notebook.
- Fix the checkpoint/variant rule before training: highest validation accuracy, then highest validation macro-F1, then lowest validation loss. Within a run, remaining ties choose the earliest epoch; between variants, remaining ties choose fewer parameters, then the earlier predefined run ID. Test results never select a checkpoint.

### C2: controlled validation experiments — 10 marks

- Required core comparisons: **baseline**, **augmentation only** (Part A flip/crop), and **dropout only** (`p=0.3` after the classifier's hidden ReLU, before its final linear layer).
- Reset the seed, model and optimiser for each run; hold split, training budget, batch size and learning rate constant. Keep data-loader randomness controlled and record it. These controls reduce avoidable variation but do not replace repeated-seed uncertainty estimates.
- Evaluate each change independently against baseline on validation accuracy and macro-F1. Record actual increases or decreases; a proposed improvement need not succeed.
- Optional: test **batch normalisation only** separately. Do not attribute a combined batch-normalisation/dropout result to either component alone.
- Optional combined candidate: combine validation-supported changes; deeper layers/global average pooling may form an additional architectural variant if time allows. Such runs change several factors and must be described as combined candidates, not isolated ablations.
- Record run ID, exact configuration/change, parameter count, epoch selected, validation accuracy/macro-F1/loss, differences versus baseline and elapsed training time in a comparison table.
- Record accelerator-synchronised wall time where applicable, timing boundaries, per-run time and total experiment time. Choose the final saved checkpoint with the declared validation rule; do not automatically prefer a more complicated variant.

### C3/4: final test evaluation and interpretation — 10 marks

- Before opening final test results, freeze the selected checkpoint, transforms, class order, metrics, feature-map layers and example/channel selection rules.
- Perform **one final inference pass over the 500 test images** in evaluation mode. Collect logits/predictions, targets, source IDs and CPU-cached activations from one early and one deeper declared layer during that pass. Remove hooks afterward.
- Save the selected checkpoint identity, configuration and test-evaluation ledger. Recompute all metrics/plots from the cached outputs; do not run extra forward passes to obtain feature maps or retune using test results.
- Report exact test accuracy and macro-F1, confusion counts in a fixed 10-class order, per-class precision/recall/F1/support, and misclassified examples with true/predicted labels. State zero-division handling if a class is never predicted.
- Predeclare example rules: use the lowest-source-index correct prediction and lowest-source-index incorrect prediction for feature-map comparison; use up to the first six errors in that order for the error grid. If no correct or no incorrect examples exist, record the missing category rather than fabricate one or retune the model.
- Predeclare channel selection: show the first eight channels from each captured layer with a documented plotting scale. Any alternative selection must be defined before test inspection.
- Describe observed activation locations/patterns cautiously. Feature maps alone do not establish causal explanations of prediction failures.
- Compare measured confusions to Part A/B findings without forcing agreement. Retain hardware, selected-run time and total training-time facts for the student's own account.
- Required reflection: student writes it independently, without AI assistance.

## Final execution, report preparation and submission

- Complete exploratory development and validation comparisons before the final clean execution. Verify training/validation and activation capture using validation examples first; do not use trial test passes.
- Once frozen, restart the kernel and run all cells in order, with the final test pass occurring once at the end of that final execution. Save all outputs. After final testing, use cached predictions/activations for display changes; record any accidental repeat instead of silently claiming a single evaluation.
- Keep the notebook self-contained for the submitted workflow: recreate needed artefacts from preceding cells, provide dataset download instructions in code comments and record dependencies. Avoid reliance on a local absolute path or unsubmitted helper script.
- **Report budget:** Part A page 1; Part B page 2; Part C pages 3–4; References page 5 at most. No cover page consuming the limit. Each Part starts on a new page. These are maxima, not a requirement to fill every page.
- Prioritise compact report evidence: Part A one-example-per-class grid plus compact statistics/quality evidence; Part B paired PCA displays plus a compact selection/comparison summary; Part C curves, experiment table, final metrics/confusion/per-class results and error/feature-map panels. Combine related panels where legible; keep extra diagnostics in the notebook.
- Every report figure needs a caption and a student-written one-line takeaway. Check legibility at final PDF size. The student independently writes report prose and all three reflections.
- Reflection/presentation marks total **10**, apportioned **3/3/4** to A/B/C; the other nine rubric criteria each carry **10** marks.
- Check total PDF pages **≤5**, A **≤1**, B **≤1**, C **≤2**, References **≤1**, visible executed notebook outputs, and a ZIP containing **only the PDF report and executed `.ipynb`**.

## Revision record

### 2026-12-07 — Review revisions incorporated

- Corrected notes location and seed; specified disjoint stratified sampling and saved source indices.
- Added quantitative duplicate thresholds/counts, separate quality indicators and cautious centroid interpretation; removed predetermined findings.
- Simplified core Part B to raw pixels versus 48-bin RGB histograms, PCA at 90% retained variance, k-means and Ward clustering with declared label-free selection rules.
- Isolated augmentation and dropout comparisons; separated optional batch normalisation and combined architectural runs; specified validation checkpoint selection and timing.
- Planned one-pass test predictions/activation caching and predeclared interpretation examples; reduced report congestion and removed suggested reflection content.
- Reviewed both practical PDFs: Session 1 is a three-page MNIST neural-network exercise; Session 2 is a four-page CIFAR-10 CNN exercise. Their custom model/training-loop style supports PyTorch here.
- **Practical caveats:** Session 2 p. 1 incorrectly states 60,000 training plus 10,000 test images; use the coursework's 50,000/10,000 split. Its VGG16 extension is not part of this plan. Both PDFs contain illustrative pseudocode with inconsistent names/unfinished lines; adapt concepts rather than copy snippets verbatim. Their ≥10-epoch instruction belongs to those practical exercises, not a coursework-wide minimum.
- Applied the user's explicit style correction: coursework first, practicals secondary; code cells with concise comments, **no Markdown-section/code-cell teaching pattern**. No coursework experiments were run in this revision.

### 2026-12-07 — Phase 0 and Part A implemented and executed

- `notebook.ipynb` now contains 14 executed code cells and no Markdown cells, with seven inline figures, corresponding saved figures and machine-readable outputs. Full numerical details and caveats are in `notes/codex/`.
- Verified seed 40; balanced 5,000/500/500 subsets; disjoint train/validation indices; training-only RGB statistics; exact/near-duplicate, quality and centroid checks; proposed transforms and visual review records.
- Important finding: the RMSE ≤0.05 screen returned zero candidates, but visual inspection found two likely within-training near-duplicate pairs above that threshold. Preserve that limitation rather than claim duplicate-free data. All sampled images remain retained, with redundancy disclosed.
- Reflection padding replaces the zero-padding augmentation preview's artificial black borders. Candidate augmentation benefits remain untested.
- Part B and Part C remain to be implemented; classifier training and final test evaluations performed so far: zero. Report and reflections remain student-written.

### 2026-12-07 — Part B implemented and executed

- Notebook now contains **24 executed code cells / 0 Markdown cells**, with **16 inline figures** across Parts A/B. Part B adds nine current figures plus preserved initial plotting variants; full details are in `notes/codex/part_b.md` and `outputs/b_*.csv` / `b_*.json`.
- Training-only raw pixels **3,072→99 PCs (90.03525732939714% variance)** versus RGB histograms **48→27 PCs (90.60423602667004%)** under the fixed 90% rule; no pretrained features.
- Completed **56** k-means/Ward configurations over k=2–15, each fitted to 5,000 training images and scored on the same 1,000 rows. All candidate clusters were represented in that scoring subset; all four selected maxima occur at **k=2**.
- Selected settings/assignment checksums saved before class interpretation. Post-hoc ARI/NMI are weak; both clusters contain every class. Cluster brightness summaries and representative images support coarse appearance grouping rather than ten-class recovery. No parameter changes were made after inspecting class metrics.
- Two successful fresh-kernel executions; final Part B elapsed time **24.342253708047792 seconds** on the local CPU. Final notebook checks confirm sequential execution, no errors, consistent saved metrics and identical selected assignments across plotting revisions.
- Part C remains to implement. No classifier training or test evaluation has occurred; report prose and all reflections remain student work.

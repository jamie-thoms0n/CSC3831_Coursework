# General development notes

## 2026-12-07 — Step 01: coursework brief reviewed

- Authoritative source: `cvai_coursework_2026-1.pdf`, all four PDF pages read. These notes record requirements, not completed coursework or experimental findings.
- Report: maximum **5 pages total**; Part A **1 page / 30%**, Part B **1 page / 30%**, Part C **2 pages / 40%**, References **1 page** (PDF p. 1). Material from page 6 onwards is ignored.
- Required sections: Part A, Part B, Part C, References. Each Part starts on a new page; every figure needs a caption and a one-line takeaway (pp. 3–4).
- Submission: ZIP containing **two files**, the PDF report and an `.ipynb` with all code cells already executed and outputs clearly visible. No PDF means no marks (pp. 3–4).
- Deadline in brief: **11 December 2026, 15:00** (p. 1).
- Academic-integrity boundary (p. 4): reflections must be entirely the student's writing with no AI help; AI tools are allowed for learning purposes, not for solving the tasks. Do not draft reflections or solve assessed tasks. This requirements inventory is organisational support; no experiments were conducted.

### Reproducibility evidence to record in future authorised learning work

- Seed must be the sum of the digits of the student's ID; record the actual numerical seed in the report (p. 2). Actual seed: **not yet supplied or verified**. Do not publish the full ID in notes.
- CIFAR-10: **60,000 RGB images, 32 × 32 pixels, 10 classes**; preserve the official **50,000 train / 10,000 test** source split (p. 1).
- Randomly sample **5,000 training + 500 validation** images from the official training set, and **500 test** images from the official test set. State validation construction and seed in the report (p. 2).
- A smaller class-balanced training subset is permitted for limited compute; record its exact size and rationale. Actual subsets and counts: **not yet verified**.
- Engineering safeguards to document: disjoint train/validation indices; reproducible sampling; preprocessing statistics fitted to training data; no validation/test leakage. These support the brief rather than being separately quoted rubric items.
- Record package versions, framework, OS, CPU/GPU/device, random seeds, split index paths, hardware, training times, and any reproducibility limits.

### Evidence-record format

- For each code change, experiment or plot: timestamp/step; notebook cell ID and section or script path; purpose; exact settings and seed; split sizes; exact observed outputs; figure/output/checkpoint paths; change from previous run and reason; limitations and verification status.
- Separate observed results from hypotheses and unverified items. Never infer results from unexecuted code.
- Prioritise evidence that can support the short report: compact tables, informative figures, numerical comparisons, and links between Parts A, B and C. Track references as methods/data/tools are used.
- Mark allocation (p. 4): A1/A2/A3 **10 each**; B1/B2/B3 **10 each**; C1/C2/C3–4 **10 each**; reflection/presentation **10 total**, split A/B/C **3/3/4**.
- Preserve `notes/antigravity/` unchanged. Store these development notes only in `notes/codex/` as requested.

### Review status

- No coursework code, notebook, dataset, model or experiment has been created or run in this step. No metrics, figures or training times are available.
- PDF text extracted read-only using macOS PDFKit via temporary helper `/tmp/csc3831_extract.swift`. Helper and compiler cache are outside the coursework deliverables.

## 2026-12-07 — Step 02: development plan revision and practical PDF review

- Updated `plan.md` at the user's request; its existing filename is retained despite the message's `pla.md` typo. No notebook/model code or experiments were created or executed.
- Reviewed all six practical notebooks in the preceding review and now both PDFs in full: `Practicals/Practical_Session_1.pdf` (3 pages, MNIST shallow/deep networks) and `Practicals/Practical_Session_2.pdf` (4 pages, CIFAR-10 CNNs).
- Authority/style: coursework brief first; practicals secondary and loose. User explicitly rejects Markdown sections alternating with code cells. Use sequential code cells with concise comments, familiar aliases, direct library calls, visible outputs and small helpers. PyTorch custom `nn.Module`, explicit `forward`, `DataLoader` and simple training/validation functions follow the PDF examples.
- Practical caveats: Session 2 p. 1 gives an incorrect 60,000-training/10,000-test description; use official 50,000/10,000 source pools. VGG16 extension and practical-specific minimum epochs are not coursework requirements. PDF training snippets contain inconsistent identifiers and incomplete pseudocode; do not copy them literally.
- **Seed now established: 40**, the sum of the supplied student-ID digits; this supersedes Step 01's unknown-seed status. Full ID omitted from the revised plan and notes.
- Planned, not executed: stratified selection of 5,500 official training rows, partitioned into 5,000 train/500 validation (500/50 per class); 500 official test rows (50 per class). Save source-pool identities and indices and assert disjoint train/validation membership. Actual counts remain unverified until execution.
- User clarified coding/development assistance is authorised; report prose and reflections remain student-only. This records the user's scope clarification alongside the brief's previously recorded AI statement, not an inferred change to the PDF.
- Plan now includes final-run ordering, one-pass test output/activation caching, artefact independence for submission, compact report figures and separate required/optional experiments. No report or reflection prose was drafted.
- Code review utilities only read local notebook JSON and extracted PDF text; no dataset analysis/training occurred. All numerical experiment settings in the plan are prospective, not results. Test evaluations remain 0 in this session.

## 2026-12-07 16:45 GMT — Step 03: environment and Part A implementation

- User authorised development. Created `notebook.ipynb` with 12 code cells, stable IDs and inline comments; 0 Markdown cells. Initial scope is setup, reproducible sampling and Part A. No Part B/C fitting is implemented in this milestone.
- System interpreter: Python 3.13.0, macOS 15.3.1 arm64. Scientific/Jupyter packages were mostly absent, so created workspace-local `.venv/`; installed `requirements.txt` into it and captured exact resolved versions in `requirements-lock.txt`. `pip check`: no broken requirements.
- Registered `csc3831` kernel under `.venv/share/jupyter/kernels/`; display name `CSC3831 (.venv)`. No system Python packages modified. Initial sandbox install could not resolve package hosts; network-enabled retry succeeded.
- Added ignored paths for downloaded `data/`, local `.cache/`, and binary `outputs/*.pt`, `*.npz`, `*.npy`. Exact sampled indices will be regenerated from code and also saved locally; CSV/JSON outputs remain reviewable.
- Notebook format validated with nbformat; all 12 code-cell sources parsed successfully with Python AST. Dependency and syntax checks passed before execution.
- Running notebook through nbclient and the workspace kernel; saves outputs on completion/error. Full first execution results are pending. Temporary notebook-generation/execution helpers live under `/tmp`, not as submission dependencies.
- Future reruns need the notebook's selected interpreter and dependencies; direct setup cells use relative workspace paths and CIFAR-10 download utilities. Hardware, package versions and actual sampling checks are emitted by cells `setup` and `data-splits`.

### Step 03a — first execution failure and verified-download fix

- First execution completed `setup`, then `data-splits` failed downloading CIFAR-10 with `SSLCertVerificationError: unable to get local issuer certificate`. Elapsed execution 48.25848824996501 seconds; sampling/statistics cells did not run. No model/test evaluation occurred.
- Installed `certifi==2026.11.20`; setup sets `SSL_CERT_FILE` to its trusted bundle if unset. TLS certificate verification remains enabled. Added certifi to `requirements.txt` and regenerated `requirements-lock.txt`; retry underway.
- Actual hardware emitted by setup: **Apple M1, 8 logical CPUs, 8,589,934,592 bytes unified memory (8 GiB)**; PyTorch MPS available/selected; CPU thread count capped at 4. Part A's numerical audit uses CPU/NumPy/scikit-learn, not MPS training.
- Observed package versions: NumPy 2.5.5, pandas 3.1.2, Matplotlib 3.11.2, seaborn 0.13.2, scikit-learn 1.9.1, SciPy 1.18.1, torch 2.15.0, torchvision 0.29.2, Pillow 13.0.0, nbformat 5.11.1, nbclient 0.11.0, ipykernel 7.4.0. Complete environment JSON: `outputs/environment.json`; complete installed dependency versions: `requirements-lock.txt`.

### Step 03b — download transport and audit verification

- Verified the pair-audit function on synthetic two-feature arrays: within-set 3 distinct pairs / 1 candidate; cross-set 6 pairs / 2 candidates; minimum RMSE 0 and maximum 1 in both. This checks counting, diagonal exclusion, repeated-pair exclusion and the numerical scale; it is not a CIFAR-10 experiment.
- The certificate-fixed download was slow (1,048,576-byte direct range test: 94,264 bytes/s). Interrupted the second notebook attempt during download; no sampling or model evaluation completed. The interruption produced nbclient cleanup warnings, not data-analysis results.
- Switched to eight byte-range downloads from the coursework's explicit official URL, `https://cave.cs.toronto.edu/kriz/cifar-10-python.tar.gz`; advertised length 170,498,071 bytes. Assembly must pass torchvision's expected MD5 `c58f30108f718f92721af3b95e74349a` before use. Download parts live in ignored `data/` and are deleted after verified assembly.
- Plot readability fix before successful execution: nearest-pair titles now show RMSE explicitly; augmentation preview uses visible row labels. No prior successful figure outputs were replaced.

## 2026-12-07 — Step 04: Phase 0 / Part A execution verified

- Official CIFAR-10 archive assembled from eight ranges: **170,498,071 bytes**, MD5 **c58f30108f718f92721af3b95e74349a**, matching torchvision; download/assembly elapsed **214.9455695420038 s**. Download parts removed after successful verification. Raw data stays ignored in `data/`.
- Completed two successful development executions (13 cells, then 14 after recording review/augmentation changes), wall times **11.350551832932979 s** and **12.62731829204131 s**. No classifier inference or training in either run; **final classifier test-evaluation count = 0**. Test images/labels were accessed only for mandated descriptive/quality auditing.
- Final notebook has **14 code cells / 0 Markdown cells**, sequential execution counts **1–14**, **0 error outputs**, **7 inline PNG figures**. Schema and source syntax checks passed. Cell timings/outputs are in `outputs/a_execution_manifest.json`.
- Verified final RGB statistics and duplicate-audit values match the first successful run exactly apart from timing. Final sampled counts **5,000 train / 500 validation / 500 test**, **500/50/50 per class**, train/validation source overlap **0**, seed **40**.
- Split index checksums (SHA-256 of little-endian int64 source-index arrays):
  - train: `a8b8972deae861378fa9860e7a88a9076dfccc43ad4b38f6b79a15c9070b1305`.
  - validation: `aaa926632917b04a50b73414377f9f4f6fd1139c40d688c7ed23ef579c3b0779`.
  - test: `6be352c42ac2956380ef1c73ff61d11cde9f828a7771d30918fa135ef7ca5579`.
- Complete source identities/checksums: `outputs/split_info.json`; indices: ignored local `outputs/split_indices.npz`; class counts: `outputs/split_counts.csv`. Notebook recreates them without an external helper or pre-existing outputs.
- Actual package/device details remain in `outputs/environment.json` and pinned dependencies in `requirements-lock.txt`. Use the `.venv` Python environment / `CSC3831 (.venv)` kernel in VS Code. Project-local kernelspec resides under `.venv/share/jupyter/kernels/csc3831`.
- All seven current figures and the preserved initial zero-padding preview are under `figures/`; detailed numerical/visual findings are recorded in `notes/codex/part_a.md`. No report prose/reflections created.
- Material caveat: threshold screening returned zero candidates, but visual review identified two likely near-duplicate training pairs above threshold. Preserve this limitation in later development; do not claim duplicate-free data.
- Added image-level centroid-margin screening to `plan.md`; switched candidate crop padding to reflection after observing black borders. Benefit has not been validation-tested.
- `git diff --check` passed; `notes/antigravity/` has no changes. No commit/push performed for this development milestone.
- Outstanding coursework development: Part B feature/PCA/clustering experiments and Part C model/validation/final evaluation remain unimplemented; final report/submission remain student work.

## 2026-12-07 17:19 GMT — Step 05: Part B development started

- Working tree was clean at the start of this task. Implementing Part B in the existing notebook, with code cells/inline comments only, coursework brief primary and practicals secondary.
- Use existing local `.venv`, cached official CIFAR-10 data and Apple M1 CPU for NumPy/scikit-learn computations; no Colab setup or new dependency is required. Available API signatures were checked against the installed library.
- Parts A/B will be executed together from a fresh kernel after the additions. This repeats required descriptive/quality auditing but does not run a classifier on test data; classifier final-test count remains 0.

## 2026-12-07 — Step 06: Part B executed and verified

- Appended 10 code cells; full notebook now **24 executed code cells / 0 Markdown / 0 error outputs**, counts 1–24, **16 inline figures** (7 A + 9 B). Exact execution metadata/durations: `outputs/ab_execution_manifest.json`.
- Two complete A+B executions: **36.06820187496487 s** and **44.37858183402568 s** wall time. Part B itself: **25.269282583030872 s** and **24.342253708047792 s**. Raw full-SVD PCA dominates Part B compute; detailed per-PCA/fit/score times are saved. These are local CPU runs, not CNN training timings; second run reuses Ward caches.
- Same **5,000 training / 500 validation / 500 test**, seed **40**, unchanged source-index checksum. Part B uses only training images. New fit/selection cells statically checked for references to class labels/held-out arrays; none found. First Part B label use is `b3-external-evaluation`, after freeze JSON is saved.
- Raw pixels **3,072→99 PCA dimensions / 0.9003525732939714 variance**; RGB histograms **48→27 / 0.9060423602667004**. Fixed minimum 90% rule, full SVD, no whitening. Histogram bins 16/channel, per-channel unit sum, separate StandardScaler per representation.
- **56** candidate fits (two representations × two algorithms × 14 k values); same **1,000** training rows score every configuration, every candidate cluster represented, no fallback. All four silhouette maxima at **k=2**; no substitution of ten clusters after observing class labels.
- Selected assignment SHA-256 hashes and PCA values match exactly across both executions; settings saved before label-based metrics. Configuration `outputs/b_configuration.json`; frozen settings `outputs/b_selection_frozen.json`; numeric sweep `outputs/b_cluster_selection_scores.csv`; evaluation `outputs/b_external_metrics.csv`.
- Selected silhouette / ARI / NMI:
  - raw_pixels/kmeans: **0.16576722865663154 / 0.017274151130347738 / 0.031349203238515345**, k=2, cluster sizes [2096, 2904].
  - raw_pixels/ward: **0.16710264000930386 / 0.004042488754882683 / 0.011964163829862349**, k=2, cluster sizes [3844, 1156].
  - rgb_histograms/kmeans: **0.12768952346940785 / 0.009411831963630365 / 0.016709907385363727**, k=2, cluster sizes [2491, 2509].
  - rgb_histograms/ward: **0.11285488510964967 / 0.0075082303320186915 / 0.013365937462273415**, k=2, cluster sizes [2325, 2675].
- Weak class agreement and large brightness differences support a coarse appearance-group interpretation. Detailed class counts, representative IDs, figures and limitations logged in `notes/codex/part_b.md`; these are factual development records, not report/reflection prose.
- Visual-only revisions: discrete cluster colourbar instead of 20-colour scale, target-focused variance x range, no scatter outlines. Original plots and run-1 numerical summaries preserved. Added post-selection cluster appearance statistics; no fitting/selection settings changed after class inspection.
- Dataset/virtualenv/caches/binary arrays remain ignored. Notebook reconstructs required data/outputs from its code and official dataset; temporary `/tmp` orchestration is not a submission dependency. No new packages installed, no Git commit/push performed.
- Repeated Part A audit in the two full development runs; no classifier trained or inferred on test images. **Classifier final-test evaluation count remains 0**. Part C still to implement; report and all reflections remain student work.

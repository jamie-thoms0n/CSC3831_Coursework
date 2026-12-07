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

# General Coursework & Report Planning Notes (`cvai_coursework_2026-1.pdf`)

> **Status:** Initialized from `cvai_coursework_2026-1.pdf` (`notes/codex/` and coursework `.ipynb` not created yet).  
> **Deadline:** 11th December 2026, 15:00 (NESS zip upload: `Report (PDF)` + executed `Code (ipynb)`).

---

## 1. Report Structure & Page Budget (Hard 5-Page Limit)
*Anything from page 6 onward receives 0 marks. Every Part must start on a new page.*

| Section | Weight | Max Pages | Key Formatting Rule |
| :--- | :--- | :--- | :--- |
| **Part A** (Preprocessing & EDA) | 30% | 1 page | Starts on page 1; every figure needs caption + 1-line takeaway |
| **Part B** (Unsupervised Learning) | 30% | 1 page | Starts on a new page; every figure needs caption + 1-line takeaway |
| **Part C** (Neural Networks for CV) | 40% | 2 pages | Starts on a new page; every figure needs caption + 1-line takeaway |
| **References** | — | 1 page | Starts on a new page; cite all libraries, datasets, papers, pretrained nets |

---

## 2. Reproducibility, Sampling & Global Setup Checklist
- [ ] **Random seed:** Set to the **sum of student ID digits** and explicitly written in the report — `[TBD / check output]`
- [ ] **Dataset source & original split kept:** CIFAR-10 (`60,000` `32×32` colour images in `10` classes; `50,000` train / `10,000` test kept strictly separated) — `[TBD / check output]`
- [ ] **Subsampling:**
  - Train sample: `5,000` from original `x_train` (or smaller class-balanced subset if compute-limited; state exact count) — `[TBD / check output]`
  - Validation sample: `500` from original `x_train` (state exact method: stratified/random, disjoint from the `5,000` train) — `[TBD / check output]`
  - Test sample: `500` from original `x_test` — `[TBD / check output]`
- [ ] **Notebook execution check:** Single `.ipynb` (or submitted notebook) has all cells executed in order with outputs clearly displayed — `[TBD / check output]`
- [ ] **Reflections academic integrity:** Reflections at end of Parts A (3 marks), B (3 marks), and C (4 marks) written **entirely in your own words** with no AI help.

---

## 3. Cross-Part Narrative Thread (How A → B → C Connect)
- **Part A → Part B:** `[TBD / check output]` (e.g., colour/background variance, low `32×32` resolution, near-duplicates, and visually similar class pairs discovered in EDA explain why raw-pixel clustering struggles vs alternative features/PCA).
- **Part A → Part C:** `[TBD / check output]` (e.g., training-set channel normalisation stats, duplicate handling, and CIFAR-10 class/pose characteristics justify Part C data augmentation choices).
- **Part B → Part C:** `[TBD / check output]` (e.g., class pairs that merge in unsupervised clusters predict where the baseline/improved CNN will show off-diagonal confusion).

---

## 4. Figure Inventory & Page-Budget Tracker
*(Every figure in the PDF MUST have a figure number/caption AND a one-line takeaway.)*

| Part | Figure | File / Cell Ref | Draft Caption Idea | Draft 1-Line Takeaway |
| :--- | :--- | :--- | :--- | :--- |
| A | Fig A1: 1×10 class grid | `[TBD]` | `[TBD]` | `[TBD]` |
| A | Fig A2: Data quality / similarity plot | `[TBD]` | `[TBD]` | `[TBD]` |
| B | Fig B1: 2-D PCA comparison (raw vs alt) | `[TBD]` | `[TBD]` | `[TBD]` |
| B | Fig B2: Cluster selection (elbow / silhouette) | `[TBD]` | `[TBD]` | `[TBD]` |
| C | Fig C1: Baseline & improved train/val curves | `[TBD]` | `[TBD]` | `[TBD]` |
| C | Fig C2: Validation ablation comparison | `[TBD]` | `[TBD]` | `[TBD]` |
| C | Fig C3: Test confusion matrix (+ per-class) | `[TBD]` | `[TBD]` | `[TBD]` |
| C | Fig C4: Wrong predictions + feature maps | `[TBD]` | `[TBD]` | `[TBD]` |

---

## 5. References Tracker (Page 5)
*(Log sources actually used in code/report so Page 5 is fast to assemble.)*
- CIFAR-10 dataset: Krizhevsky (2009), *Learning Multiple Layers of Features from Tiny Images* — `[verify exact citation]`
- Framework(s) used (PyTorch / TensorFlow/Keras / scikit-learn / etc.): `[TBD / check output]`
- Pretrained network used in Part B (if any, plus its training dataset paper/docs): `[TBD / check output]`
- Any augmentation/architecture/metric references: `[TBD / check output]`

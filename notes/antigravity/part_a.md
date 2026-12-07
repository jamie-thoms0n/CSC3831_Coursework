# Part A: Preprocessing & EDA — Report Planning Notes (30% | Max 1 Page)

> **Status:** Awaiting first Codex implementation / `notes/codex/` log.  
> **Rubric:** A1 Data description & visualisation (10) | A2 Data quality investigation (10) | A3 Preprocessing pipeline & justification (10) | Reflection (3/10 presentation).

---

## 1. A1 — Data Description & Visualisation
- **Split & sampling method:** `[TBD / check output]`
  - Student ID sum seed: `[TBD / check output]`
  - Train / Val / Test counts (`5,000 / 500 / 500` target): `[TBD / check output]`
  - Class distribution (images per class in train, val, test — verify balanced/stratified vs uniform random): `[TBD / check output]`
- **Image dimensions & dtype:** `32 × 32 × 3` RGB (`uint8` `[0, 255]` initially?) — `[TBD / check output]`
- **Channel-wise Mean & Std (computed on training split):**
  - R: mean `[TBD]`, std `[TBD]`
  - G: mean `[TBD]`, std `[TBD]`
  - B: mean `[TBD]`, std `[TBD]`
- **Class example grid check:**
  - Must show **only 1 example image from each class** (10 images total). Verify grid layout and labels: `[TBD / check output]`
- **Interpretation & candidate report claims:** `[TBD / check output]`

---

## 2. A2 — Data Quality Investigation (Quantitative + Visual)
*Requirement: Check near-duplicates (within train AND between train & test), poor-quality/ambiguous images, and lookalike classes using at least one quantitative method.*

- **Near-duplicates (within training set):**
  - Quantitative method used (e.g., perceptual hash, cosine similarity, L2 pixel distance, SSIM): `[TBD / check output]`
  - Threshold & exact count / pairs found: `[TBD / check output]`
- **Near-duplicates (between training and test set — leakage check):**
  - Method, threshold, exact count found: `[TBD / check output]`
- **Poor-quality / blurry / low-contrast / ambiguous images:**
  - Quantitative metric used (e.g., Laplacian variance for sharpness, brightness/contrast stats, aspect/occlusion inspection): `[TBD / check output]`
  - Examples & findings: `[TBD / check output]`
- **Lookalike classes (inter-class similarity):**
  - Quantitative metric used (e.g., inter-class centroid distance, nearest-neighbour cross-class rate, colour histogram overlap): `[TBD / check output]`
  - Most similar pairs (expected vision intuition to check: e.g., `cat` vs `dog`, `deer` vs `horse`, `automobile` vs `truck`, `airplane` vs `bird`/`ship` sky/water backgrounds): `[TBD / check output]`

---

## 3. A3 — Preprocessing Pipeline & Evidence Links
*Every step in the pipeline must link directly back to findings in A1 & A2.*

| Pipeline Step | Exact Implementation | Linked EDA Evidence (A1/A2) | Impact on Part B & Part C |
| :--- | :--- | :--- | :--- |
| Normalisation | `[TBD / check output]` | `[TBD]` | `[TBD]` |
| Cleaning / Duplicate handling | `[TBD / check output]` | `[TBD]` | `[TBD]` |
| Part C Data Augmentation | `[TBD / check output]` | `[TBD]` | Applied to Part C training only (not val/test or Part B) — `[TBD]` |

---

## 4. Draft Figure Captions & One-Line Takeaways
- **Figure A1 (1×10 Class Grid):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`
- **Figure A2 (Data Quality / Similarity Plot):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`

---

## 5. Rubric & Rule Checks (Part A)
- [ ] Seed = sum of student ID digits explicitly documented.
- [ ] Validation set derivation explicitly explained (sampled from `x_train`, disjoint from train, `x_test` untouched for test sample).
- [ ] Example grid shows **only 1 image per class** (not a multi-row collage).
- [ ] Quantitative method (numbers, not just visual examples) used in A2.
- [ ] Near-duplicates checked **both** within train **and** between train & test.
- [ ] Normalisation stats (mean/std) fit on **training set only** (no val/test data leakage).
- [ ] Every preprocessing/augmentation choice explicitly justified from A1/A2 evidence.

---

## 6. Factual Notes for Your Own Reflection (Human-Only Writing)
*(Factual prompts only—write the reflection paragraph in your own words with no AI help.)*
- Challenges / surprises observed in EDA: `[TBD / check output]`
- Limitations of chosen duplicate/quality metrics at `32×32` resolution: `[TBD / check output]`
- What might change if re-running Part A (e.g., thresholds, cleaning vs keeping, augmentation scope) and downstream effect on B & C: `[TBD / check output]`

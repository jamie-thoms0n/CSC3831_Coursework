# Part C: Neural Networks for Computer Vision — Report Planning Notes (40% | Max 2 Pages)

> **Status:** Awaiting Codex Part C implementation / `notes/codex/` log.  
> **Rubric:** C1 Baseline & model design (10) | C2 Experiments & improvements (10) | C3/4 Evaluation & interpretability (10) | Reflection (4/10 presentation).  
> **HARD RULE:** **No off-the-shelf model from any library is allowed.** Every CNN must be built from scratch.

---

## 1. C1 — Baseline CNN (From Scratch)
- **Data used:** Part A prepared splits (`[TBD]` train / `[TBD]` val / `[TBD]` test; confirm exact preprocessing applied) — `[TBD / check output]`
- **Architecture details (from scratch):** layers, channels, kernel sizes, pooling, activations, FC head, parameter count — `[TBD / check output]`
- **Training setup:** optimiser, learning rate, batch size, epochs, loss function, early stopping/checkpointing — `[TBD / check output]`
- **Baseline results (Train & Validation only — do NOT tune on test set):**
  - Final/best train loss & acc: `[TBD / check output]`
  - Final/best val loss & acc: `[TBD / check output]`
  - Training/validation curve interpretation (underfitting vs overfitting gap, epoch where val loss diverges, noise on 500-image val set): `[TBD / check output]`

---

## 2. C2 — Controlled Improvements & Validation Comparisons
*Requirement: Make at least two changes (e.g., data augmentation, regularisation like dropout/batch norm, or a deeper/different architecture from scratch) and test each against baseline on the validation set.*

| Run | Change vs Baseline | Val Accuracy | Val Loss | Val Macro-F1 (if logged) | Train Time | Key Observation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Baseline | — | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| Exp 1 | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| Exp 2 | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| Chosen Model | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | Selected on validation performance |

- **Why each change worked or didn't (vision/optimisation reasoning):** `[TBD / check output]`
- **Link back to Part A:** Did Part A's augmentation choices reduce the train-val overfitting gap? `[TBD / check output]`

---

## 3. C3 — Final Test Evaluation (Run ONCE)
*Rule check: Chosen model must be run ONCE on the test set. Report accuracy and macro-F1.*

- **Test runs count check:** Confirmed test set evaluated once only? `[TBD / check output]`
- **Test Accuracy:** `[TBD / check output]`
- **Test Macro-F1:** `[TBD / check output]`
- **Gap vs Validation (generalisation / 500-sample variance):** `[TBD / check output]`

---

## 4. C4 — Deep Error Analysis & Interpretability
- **Confusion Matrix & Per-Class Results:**
  - Per-class precision / recall / F1 / accuracy table: `[TBD / check output]`
  - Strongest classes & why (distinctive silhouette/colour/textures): `[TBD / check output]`
  - Weakest classes & top off-diagonal confusions (compare directly against Part A lookalikes and Part B cluster overlaps!): `[TBD / check output]`
- **Wrong Prediction Examples:**
  - Specific misclassified test samples (true label, predicted label, confidence if shown, visual reason such as `32×32` blur, clutter, unusual pose, low contrast): `[TBD / check output]`
- **Feature Maps (Interpretability):**
  - Correct prediction example (which image, which layer, what activations highlight — edges, object contour, background suppression): `[TBD / check output]`
  - Incorrect prediction example (which image, which layer, what the CNN attended to instead — background texture, ambiguous shape, missing discriminative detail): `[TBD / check output]`

---

## 5. Draft Figure Captions & One-Line Takeaways
*(Part C has 2 pages — choose high-signal figures that directly earn C1, C2, C3/4 marks.)*
- **Figure C1 (Baseline + Improved Train/Val Curves):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`
- **Figure C2 (Confusion Matrix on Test Set):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`
- **Figure C3 (Misclassified Examples):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`
- **Figure C4 (Feature Maps: Correct vs Incorrect Prediction):**
  - *Caption idea:* `[TBD / check output]`
  - *Draft 1-line takeaway:* `[TBD / check output]`

---

## 6. Rubric & Rule Checks (Part C)
- [ ] **NO off-the-shelf model from any library** (confirm custom `nn.Module` / `Sequential` / `Model` built from scratch; no `torchvision.models` or `keras.applications`).
- [ ] Baseline small CNN trained on Part A prepared splits; train & val curves plotted.
- [ ] **At least 2 changes** made and tested on the **validation set** against baseline.
- [ ] Chosen model evaluated **ONCE** on the test set (flag if test set was checked after multiple experiments!).
- [ ] **Both Accuracy AND Macro-F1** reported on test set.
- [ ] **Confusion matrix** included.
- [ ] **Per-class results** included.
- [ ] **Wrong prediction examples** included and analysed.
- [ ] **Feature map** shown for **at least one correct AND one incorrect** prediction.
- [ ] **Hardware and training time** recorded for Part C reflection.

---

## 7. Factual Notes for Your Own Reflection (Human-Only Writing)
*(Factual prompts only—write the reflection paragraph in your own words with no AI help.)*
- **Hardware & training time used:** `[TBD — e.g. CPU / Apple Silicon MPS / Colab T4, exact seconds/minutes per run]`
- Observed limitations (e.g., 5,000-image training budget, `32×32` resolution ceiling, 500-image val/test variance, architecture depth): `[TBD / check output]`
- Concrete changes you would make back in Parts A and B (e.g., different sampling/augmentation/cleaning/feature choices based on what Part C struggled with): `[TBD / check output]`

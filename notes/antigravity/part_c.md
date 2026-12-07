# Part C: Neural Networks for Computer Vision — Report Planning Notes (40% | Max 2 Pages)

> **Last Updated:** 2026-12-07 (after Codex Step 06: Parts A + B executed; **Part C code not implemented or run yet**)  
> **Rubric:** C1 Baseline & model design (`10`) | C2 Experiments & improvements (`10`) | C3/4 Evaluation & interpretability (`10`) | Reflection (`4/10` presentation).  
> **HARD RULE:** **No off-the-shelf model from any library is allowed.** Every CNN must be built from scratch.  
> **Current Test-Evaluation Ledger:** **`0` classifier test evaluations performed** (test images accessed only for Part A's mandated train/test duplicate audit).

---

## 0. Verified Inputs, Environment & Handoff from Parts A & B (`notes/codex/part_c.md`)
*All CNN training/evaluation numbers remain `[TBD / not yet executed]`, with Parts A & B findings now verified:*
- **Prepared data splits (`SEED = 40`, `outputs/split_info.json`):** `5,000` train (`500`/class), `500` validation (`50`/class), `500` test (`50`/class); `0` train/validation overlap; `0` images removed.
- **Deterministic normalisation (`outputs/a_preprocessing.json`):** Scale `[0, 255] → [0, 1]`, subtract training RGB mean `[0.491848, 0.482164, 0.445695]`, divide training RGB std `[0.246923, 0.242982, 0.261312]`. Validation and test use deterministic normalisation only.
- **Candidate training augmentation from Part A:** `RandomHorizontalFlip(p=0.5)` + `RandomCrop(32, padding=4, padding_mode='reflect')` (switched from zero padding after `a3_augmentation_preview_zero_padding.png` showed black borders). **Baseline will NOT use augmentation**; augmentation will be isolated in C2 to measure whether it actually improves validation accuracy/macro-F1.
- **Motivating findings from Part B (`b1–b3`):**
  - Unsupervised `k`-means and Ward on both `3,072`-D raw pixels (`99` PCs) and `48`-D RGB histograms (`27` PCs) selected `k=2` and achieved `ARI = 0.0040–0.0173`, `NMI = 0.0120–0.0313`, partitioning mainly by **global brightness (`0.59` vs `0.40`) and background palette** (`airplane`/`ship` vs earthy animals + `automobile`).
  - Histogram k-means split `dog` (`249/251`), `bird` (`256/244`), and `cat` (`256/244`) nearly `50/50`.
  - **What to check once Part C runs:** Does a spatial CNN with local `3×3` filters overcome the global-brightness trap, and do Part A/B's overlapping relationships (`cat`/`dog`, `deer`/`frog`, `airplane`/`ship`, `automobile`/`truck`) show up as the CNN's main confusion-matrix errors?
- **Available hardware (`outputs/environment.json`):** **Apple M1**, `8` logical CPUs, `8 GiB` unified memory, PyTorch `2.15.0` with **`mps`** device selected (`deterministic_algorithms=True, warn_only=True`).
- **Planned Part C design (`plan.md`, prospective only):** Custom 2-conv-block CNN from scratch (`3→32→64`, `3×3` convs + ReLU + `2×2` max pool, `4096→128→10`), Adam `lr=1e-3`, batch size `64`, `25` epochs, isolated `Augmentation only` and `Dropout only (p=0.3)` comparisons vs baseline, optional `BatchNorm only` / combined candidate, then **one** frozen test evaluation capturing logits + early/deep feature maps.

---

## 1. C1 — Baseline CNN (From Scratch)
- **Architecture details (custom `nn.Module`, parameter count, tensor shapes):** `[TBD / check output]`
- **Training setup (loss, optimiser, lr, batch size, epochs, seed, transforms):** `[TBD / check output]`
- **Baseline train/validation curves & selected epoch:** `[TBD / check output]`

---

## 2. C2 — Controlled Improvements & Validation Comparisons
*Requirement: Make at least two changes and test each against baseline on the validation set.*

| Run | Change vs Baseline | Params | Best Epoch | Val Accuracy | Val Macro-F1 | Val Loss | Delta Val Acc vs Baseline | Wall Time |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Baseline | Normalisation only | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `—` | `[TBD]` |
| Exp 1 | `[TBD — Augmentation only]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| Exp 2 | `[TBD — Dropout only]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |
| Optional | `[TBD — BatchNorm / Combined]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` | `[TBD]` |

- **Interpretation of validation deltas & overfitting behaviour:** `[TBD / check output]`

---

## 3. C3 — Final Test Evaluation (Run ONCE)
*Rule check: Chosen model must be run ONCE on the test set. Report accuracy and macro-F1.*

- **Test runs count check:** Currently `0` (must become `1` at final frozen evaluation).
- **Selected model & checkpoint:** `[TBD / check output]`
- **Test Accuracy:** `[TBD / check output]`
- **Test Macro-F1:** `[TBD / check output]`

---

## 4. C4 — Deep Error Analysis & Interpretability
- **Confusion Matrix & Per-Class Metrics (precision, recall, F1, support):** `[TBD / check output]`
- **Comparison against Part A lookalikes (`cat`/`dog`, `deer`/`frog`, `automobile`/`truck`, `airplane`/`ship`) & Part B cluster overlaps:** `[TBD / check output]`
- **Wrong Prediction Examples (`ID`, true label, predicted label, visual cause):** `[TBD / check output]`
- **Feature Maps (at least 1 correct + 1 incorrect prediction; layer, channels, visual activation pattern):** `[TBD / check output]`

---

## 5. Draft Figure Captions & One-Line Takeaways
- **Figure C1 (Baseline + Improved Train/Val Curves):** `[TBD / check output]`
- **Figure C2 (Test Confusion Matrix):** `[TBD / check output]`
- **Figure C3 (Misclassified Test Examples):** `[TBD / check output]`
- **Figure C4 (Feature Maps: Correct vs Incorrect Prediction):** `[TBD / check output]`

---

## 6. Rubric & Rule Checks (Part C)
- [ ] **NO off-the-shelf model from any library** (confirm custom layers only; no `torchvision.models` / `keras.applications`).
- [ ] Baseline small CNN trained on Part A prepared splits; train & val curves plotted.
- [ ] **At least 2 changes** tested against baseline on the **validation set**.
- [ ] Chosen model evaluated **ONCE** on the test set (`0` runs so far).
- [ ] **Both Accuracy AND Macro-F1** reported on test set.
- [ ] **Confusion matrix** + **per-class results** included.
- [ ] **Wrong prediction examples** included and analysed.
- [ ] **Feature map** shown for **at least one correct AND one incorrect** prediction.
- [ ] **Hardware and training time** recorded for Part C reflection.

---

## 7. Factual Notes for Your Own Reflection (Human-Only Writing)
*(Factual prompts only — write your Part C reflection paragraph completely in your own words without AI help.)*
- **Hardware available so far:** Apple M1, `8` logical CPUs, `8 GiB` unified memory, PyTorch `2.15.0` (`mps`).
- **Training times:** `[TBD — awaiting Part C runs]`
- **Limitations / Part A & B revisit ideas:** `[TBD — awaiting Part C results]`

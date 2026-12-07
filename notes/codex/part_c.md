# Part C development notes

## 2026-12-07 — Step 01: report evidence requirements

Source: `cvai_coursework_2026-1.pdf`, p. 3; marking criteria p. 4. **Maximum 2 report pages; 40%.** This is a requirements inventory; no model training or test evaluation has occurred.

| Criterion | Required report evidence | Most useful details to retain in development notes |
| --- | --- | --- |
| C1: baseline and model design, 10 marks | Small CNN trained from scratch on prepared subsets; training and validation curves | Custom architecture/layers, parameter count, initialisation, loss, optimiser, learning rate/schedule, batch size, epochs/stopping rule, seeds, transforms; epoch-level train/validation metrics; checkpoint-selection rule and figure paths |
| C2: experiments and improvements, 10 marks | At least two changes; each tested against baseline using validation data | Run IDs; exact changes and reasons; controlled settings; exact validation metrics and differences versus baseline; best/selected epoch; training time/device per run; model-selection rationale |
| C3/4: evaluation and interpretability, 10 marks | Chosen model evaluated once on test; accuracy and macro-F1; confusion matrix; per-class results; wrong predictions; feature map for at least one correct and one incorrect prediction | Frozen selected checkpoint/configuration; test-run count/date; exact accuracy/macro-F1; class order/support and per-class metrics; confusion counts; sample IDs, true/predicted labels, output paths; feature-map layer/channel and plotting settings |

- **No off-the-shelf model from any library is allowed** in Part C. The CNN must be built from scratch; record architecture provenance.
- Preserve individual validation comparisons for each change. Isolating changes is a useful experimental safeguard for explaining their effects; the brief explicitly requires at least two changes tested against the baseline.
- Select the final model using validation results before the single test evaluation. Retain final predictions so required metrics and figures can be computed from that evaluation without repeated model selection on test.
- Report hardware and training time (p. 3); record whether a timing covers one run, the selected model or the full experiment set, and what operations it includes.
- Trace preprocessing to Part A and compare observed confusions to Part B findings, distinguishing supported observations from possible explanations.
- Reflection requirement: limitations, changes to Parts A/B, hardware and training time. **Student alone must write it without AI help** (p. 4).
- Pending evidence: all architectures, settings, curves, comparisons, test metrics, interpretation figures, hardware and timings are **not yet available**. Test-evaluation count for this session: **0**.

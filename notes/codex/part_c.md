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

## 2026-12-07 — Step 02: controlled runs and final evaluation planned (not executed)

- `plan.md` retains the proposed custom two-block CNN: Conv 3→32 and 32→64, 3×3/padding 1, ReLU and 2×2 pooling per block; flatten; Linear 4096→128→10 with hidden ReLU. No instantiated model or measured parameter count exists yet.
- Prospective core settings: seed 40; cross-entropy on logits; Adam lr=0.001; batch size 64; 25 epochs. Baseline uses normalisation only; independent augmentation-only and dropout-only (p=0.3 after classifier hidden ReLU) comparisons share the core settings and splits.
- Batch-normalisation-only is optional and separate. Deeper/GAP/combined candidates are optional multi-factor changes, not isolated effects. Reset models/optimisers and control shuffle randomness for comparisons; log all effective defaults.
- Selection rule: maximum validation accuracy, then macro-F1, then minimum loss; remaining within-run ties choose earliest epoch, between-variant ties choose fewer parameters then earlier predefined run ID. All reported values must come from the selected checkpoint.
- Planned final inference: freeze checkpoint and selection/plot rules, cache predictions/targets/IDs and early/deeper activations in one test pass, and derive all plots/metrics from that cache. Choose lowest-source-index correct and incorrect examples; error grid up to first six errors; display first eight channels per declared layer. Record missing categories honestly.
- Final clean execution follows validation-only debugging; log any repeated test pass rather than hide it. Feature maps describe observed activations and cannot alone establish causal failure explanations.
- Log per-run and total wall time, hardware, timing scope and device synchronisation. None has been measured; final test count remains 0. Both practical PDFs support explicit PyTorch loops but do not override coursework requirements.

## 2026-12-07 — Step 03: prepared data/device; Part C not run

- Executed Phase 0 / Part A in `notebook.ipynb`; fixed **5,000 train / 500 validation / 500 test**, seed **40**, exactly **500/50/50 per class**, **0 train/validation source-index overlap**, **0 removals**.
- Training normalisation: RGB means **[0.4918481653922696, 0.482164282100348, 0.44569496996759234]**; population stds **[0.24692346831222395, 0.24298188468818854, 0.2613121848487143]** on `[0,1]` training pixels.
- Candidate augmentation after visual preview: flip p=0.5, crop 32×32 with 4-pixel **reflection** padding (replaces default zero padding that produced black strips). Baseline/validation/test transforms remain deterministic and augmentation-free. Reflection/cropping risks and validation benefit remain to be assessed.
- Available hardware: **Apple M1 / 8 logical CPUs / 8 GiB unified memory**, PyTorch **MPS** selected, torch **2.15.0**, torchvision **0.29.2**. No model is constructed and no training/device timing is available; Part A wall times are not CNN training times.
- Test images were used for required Part A quality auditing; **classifier test inference/evaluation count remains 0**. No baseline curves, validation improvement metrics, test accuracy/macro-F1, confusion matrix or feature maps yet.

## 2026-12-07 — Step 04: Part B findings available; Part C not started

- Fixed inputs remain **5,000 train / 500 validation / 500 test**, **500/50/50 per class**, seed **40**, no removals, original training-only RGB normalisation and reflection-padded flip/crop candidate.
- Part B executed raw pixels + RGB histograms, PCA (99 PCs / 90.03525732939714% variance; 27 PCs / 90.60423602667004%), and k-means + Ward selected by label-free silhouette among k=2–15. All select k=2; post-hoc ARI spans **0.004042488754882683–0.017274151130347738**, NMI **0.011964163829862349–0.031349203238515345**. These are clustering metrics, not classifier accuracy/F1.
- Both clusters contain all ten classes for every selected model. Raw k-means: 354/500 airplanes and 319/500 ships in cluster 0; 389/500 frogs, 358/500 deer and 338/500 dogs in cluster 1; automobiles also predominantly cluster 1 (323/500), so this is not a clean animal/vehicle split. Histogram k-means splits dogs 249/251 and bird/cat each 256/244.
- Strong brightness differences accompany these coarse clusters (raw k-means means 0.5895659868639059 vs 0.40247280714944833). Treat shape/local structure versus background reliance as a validation-testable CNN/augmentation hypothesis, not an established causal explanation or guaranteed improvement.
- Compare later observed class confusions to training-data relationships (cat/dog, deer/frog, airplane/ship) without forcing agreement. Part B class metrics were only inspected after its settings were frozen; neither Part B nor C has been tuned on test results.
- No CNN model, baseline curves, validation ablations, training time, test metrics, confusion matrix or feature maps yet. Hardware availability unchanged (M1, 8 GiB, MPS available). **Classifier test-evaluation count remains 0**.

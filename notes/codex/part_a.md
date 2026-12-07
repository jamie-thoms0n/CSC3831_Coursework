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

# SURAD | Industrial defect localization

[All 26 tables](results/) · [GFLOPs, MACs, parameters, FPS and bank times](EFFICIENCY.md) · [Study design](EXPERIMENTS.md) · [Independent evaluation](MVTEC2019_RESULTS.md)

## Three datasets, 35 categories, 4,971 test images

| Dataset | Method | Pixel F1max (%) | Fixed F1 (%) | AU-PRO@0.05 (%) | Mean ms/image |
|---|---|---:|---:|---:|---:|
| VisA | B0 | 51.332 | 21.975 | 83.044 | 42.48 |
| | Color | 51.772 | 22.058 | 83.223 | 42.67 |
| | HiAD | 51.355 | 21.679 | 85.084 | 2754.32 |
| MVTec AD 2 public | B0 | 24.252 | 16.180 | 38.543 | 55.37 |
| | Color | 24.172 | 16.259 | 39.119 | 55.62 |
| | HiAD | 21.666 | 15.453 | 47.660 | 4937.57 |
| MVTec AD 2019 | B0 | 65.573 | 47.403 | 83.153 | 51.44 |
| | RGB | 65.622 | 47.444 | 83.190 | 51.69 |
| | Uniform | 65.367 | 47.503 | 83.059 | 51.67 |
| | Color | 65.380 | 47.523 | 83.082 | 51.58 |
| | HiAD | 64.877 | 45.214 | 80.254 | 1008.12 |

F1max uses the best observed threshold for each category. Fixed F1 uses thresholds set on healthy calibration images. Latency covers a separate panel of 175 healthy images on an RTX A4000. VisA and MVTec AD 2 were exploratory.

## Color refinement on MVTec AD 2019

| Comparison | F1max difference in percentage points | Paired 95% interval |
|---|---:|---:|
| Color − B0 | −0.193 | [−0.241, −0.134] |
| Color − Uniform | +0.013 | [−0.011, +0.036] |
| Color − RGB | −0.242 | [−0.284, −0.189] |
| Color − HiAD | +0.503 | [−0.00000827, +0.917] |

Neither primary comparison met the [registered criterion](MVTEC2019_REGISTRATION.md). The lower limit for Color versus HiAD also fell below zero. B0 took 51.44 ms per image against 1008.12 ms for HiAD. The B0 comparison is descriptive.

## Tables

| Measurement | Files |
|---|---|
| Five methods per dataset | [Summary](results/summary.csv) · [Paired differences](results/contrasts.csv) |
| Individual categories | [Cohorts](results/cohorts.csv) · [Scores](results/categories.csv) · [Paired differences](results/category_contrasts.csv) |
| Operating thresholds | [Calibration](results/calibration.csv) · [Confusion counts](results/threshold_budgets.csv) |
| Localization errors | [Regional totals](results/regional_totals.csv) · [Per-category tables](results/#regional-errors) |
| Inference cost | [Summary](results/timing_summary.csv) · [Paired differences](results/timing_contrasts.csv) · [Repeated measurements](results/timing_samples.csv) · [Memory](results/memory.csv) |
| Additional controls | [Color](results/color_controls_histogram.csv) · [VisA development](results/visa_synthetic_exact.csv) · [LOCO AD](results/loco_32ref.csv) · [Pixel AUROC](results/historical_pixel_auroc.csv) |

## Figures

| Dataset | Paired F1max differences | Pixel ROC curves |
|---|---|---|
| VisA and MVTec AD 2 | [F1max intervals](paired_f1.png) | [Four available series](pixel_roc.png) |
| MVTec AD 2019 | [All comparisons](results/contrasts.csv) | [Five methods](mvtec19_roc.png) |

Figure labels are in Turkish. [File checksums](SHA256SUMS.txt)

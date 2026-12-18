# Evaluation design

| Dataset | Healthy / defective test images | Reference | Scale | Calibration | Timing | Quality draws |
|---|---:|---:|---:|---:|---:|---:|
| [VisA](https://registry.opendata.aws/visa/) | 962 / 1200 | 4331 | 867 | 864 | 60 | 1000 |
| [MVTec AD 2 public](https://www.mvtec.com/research-teaching/datasets/mvtec-ad-2) | 379 / 705 | 2023 | 505 | 302 | 40 | 1000 |
| [MVTec AD 2019](https://www.mvtec.com/research-teaching/datasets/mvtec-ad) | 467 / 1258 | 2142 | 706 | 706 | 75 | 10000 |

VisA and MVTec AD 2 had been examined during development. The [MVTec AD 2019 protocol](MVTEC2019_REGISTRATION.md) fixed the five methods, healthy-data roles and success criteria before the independent test. Its 75 operating thresholds were locked before evaluation.

## Comparisons

| Label | Configuration |
|---|---|
| B0 | Single 768-pixel view, 384-dimensional descriptors, 4,096 healthy reference locations per category, nearest-neighbor distance and bilinear interpolation |
| RGB | B0 with equal contributions from bilinear and color-guided interpolation |
| Uniform | RGB with equal weights for valid neighboring cells |
| Color | RGB with larger weights for neighbors closer to healthy references |
| AlignedColor | Color with coordinate-aligned interpolation of third-stage features |
| DenseColor | Color with denser third-stage sampling |
| HiAD | [Reference implementation](https://github.com/cnulab/HiAD/tree/54f7c2e49956cffa231d1ec6e19a373c68a6254f), 768-pixel full view, 512-pixel local views, original fusion and five neighbors |

B0, Color and HiAD appear in all three comparisons. The exploratory panels add AlignedColor and DenseColor. The independent panel adds RGB and Uniform. Both neighbor variants exclude the center and conserve the original guided score total in each valid cell. Differences in the number of views, bank sizes and search settings contribute to latency.

## Measurement

All methods used the same native image and mask within a dataset. Category estimates have equal weight. F1max retains tied scores and searches the observed thresholds again in each paired draw. Fixed F1 uses one cutoff per method and category, with at most 1% positive pixels in the healthy calibration set. AU-PRO uses 8-connected components and a 65,536-bin grid. The normalized area ends at a background false-positive rate of 0.05.

Resampling preserved category and defect status. The units were images for VisA, 184 filename-derived lighting families for AD 2 and identical decoded image groups for MVTec AD 2019. Physical acquisition identities were unavailable. Intervals are conditional on the fixed reference banks.

Each latency panel used five healthy images per category. The AD 2 timing subset came from calibration images. VisA and MVTec AD 2019 used five repeats per image and method, AD 2 used four. Timing at batch size one ran from decoded RGB in host memory to the native score map on the CPU. Transfers and synchronization were included. File decoding, setup, warm-up and evaluation were excluded. Time differences use 2,000 paired image draws stratified by category.

[Results index](results/) · [Independent panel](MVTEC2019_RESULTS.md) · [Exploratory comparisons](paired_tables.md) · [Color controls](color_mechanism.md)

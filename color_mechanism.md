# Healthy-distance weighting of neighboring patch colors

This supplement provides a four-arm ablation of the standard color model in the five-arm study. Both neighbor variants use the same frozen Wide ResNet-50-2, 768-pixel input, two equally weighted CNN stages, 4,096 healthy descriptors per category and a single nearest-neighbor search. Both exclude the center cell, use at most eight valid immediate neighbors and conserve the same cellwise guided-score total before smoothing. The uniform control averages neighboring cell colors. NormalColor gives larger votes to cells whose CNN descriptors lie closer to healthy references. The other controls are the unrefined coarse CNN (B0, k=1) and the RGB-guided interpolation alone. All predictions use the image without its mask.

| Contrast | Synthetic VisA F1max, pp [95% CI] | Real AD 2 public F1max, pp [95% CI] | Synthetic VisA AU-PRO@0.05, pp [95% CI] | Real AD 2 public AU-PRO@0.05, pp [95% CI] |
|---|---:|---:|---:|---:|
| NormalColor − equal neighbors | +0.212 [+0.165, +0.258] | +0.068 [-0.100, +0.235] | +0.002 [-0.019, +0.022] | +0.099 [-0.025, +0.223] |
| NormalColor − RGB guide | +0.434 [+0.310, +0.558] | -0.199 [-0.458, +0.060] | +0.385 [+0.270, +0.500] | +0.518 [+0.122, +0.913] |
| NormalColor − coarse CNN | +0.583 [+0.462, +0.704] | -0.080 [-0.432, +0.271] | +0.420 [+0.301, +0.538] | +0.576 [+0.128, +1.024] |

VisA used 2,304 synthetic development views of 288 healthy sources, eight views per source, across 12 equally weighted categories. The original source-paired delete-one jackknife keeps those views together. This reused development comparison shows a positive incremental F1max difference over equal weighting. The fixed follow-up used 1,084 real MVTec AD 2 public images (705 anomalous, 379 normal) in eight categories. Its jackknife kept the lighting views of 184 filename-derived families together. The external F1max interval includes zero. The healthy target-domain bank and score calibration were prepared without public test labels. The full physical independence of the inferred families is unknown.

These two historical ablations used a common score histogram for pixel F1max, and image- or family-delete-one jackknife quality intervals. The primary five-arm analysis used full observed-score thresholds and a paired bootstrap, with timing on separate healthy panels. Their numerical intervals and timing protocols should be interpreted separately. The ablation timing covered all quality images, two repeats per arm, paired by source. The 2,000 timing bootstrap replicates and timing boundaries are documented in the JSON. MVTec AD 2019 was held out at this stage. The [subsequent preregistered independent evaluation](MVTEC2019_RESULTS.md) reports the final mechanism test.

[Machine-readable complete four-arm results, source SHA-256 receipts and controls](color_mechanism.json).

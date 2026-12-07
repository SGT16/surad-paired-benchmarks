# Experiment and reproduction guide

The earlier VisA and MVTec AD 2 comparison used five pre-specified scoring methods. All five see the same native image and mask within each dataset. The four single-pass CNN methods share the backbone, reference locations and native output geometry. The HiAD comparator uses its own feature banks and original fusion. The previously inspected VisA and MVTec AD 2 test cohorts support exploratory comparisons. MVTec AD 2019 was reserved at that stage for the subsequent independent evaluation.

## Independent MVTec AD 2019 evaluation

The independent panel compared B0, RGB guidance alone, uniform neighbor weights, the registered healthy-distance weighting and original HiAD 768/512. The dense-L3 arm belongs to the earlier exploratory panel. The independent panel used all 15 categories, 3,629 healthy training images and 1,725 official test images, with 10,000 paired bootstrap draws and a separate 75-image latency panel. The candidate did not meet either primary F1max criterion. [Independent results and full numeric archive](MVTEC2019_RESULTS.md) · [Pre-access registration](MVTEC2019_REGISTRATION.md)

## Exploratory experiment design

| Stage | Cohort | Role in the analysis |
|---|---|---|
| VisA development | 12 categories, 288 source images, eight synthetic views per source, 2,304 views | Compare B0, color, aligned color and dense L3 color. The promotion rule used the lower limits of the three paired dense-L3 F1 contrasts. Two thousand paired source draws kept eight views together. This cohort was reused during development. |
| VisA official | 12 categories, 962 normal and 1,200 anomalous images | Previously frozen candidate and controls with HiAD, native quality at optimal and healthy operating thresholds. Bootstrap within category and normal/anomalous stratum, using images. |
| MVTec AD 2 public | Eight categories, 379 normal and 705 anomalous images | Same four CNN scoring rules and HiAD, with normal target-dataset banks and calibration. Resample 184 filename-inferred acquisition families within category and normal/anomalous stratum. All illumination views of a family share a multiplicity. |
| MVTec LOCO AD | Five categories, with 32 healthy reference images per category | Separate supporting comparison of B0, color and original HiAD, with a corrected ROI control restricted to three categories. Dense L3 and aligned color were outside this comparison. |

For the main five-arm comparisons, the release includes the 3,246 official image/mask identifiers and byte digests, the 1,000 original paired multiplicities per category, the frozen 4,096 healthy bank coordinates per category, the full-precision healthy thresholds and the CNN scale parameters. The evaluation manifests contain paths relative to the provider's dataset root and no image content. Obtain the original image files from the respective providers. [VisA](https://github.com/amazon-science/spot-diff) · [MVTec AD 2](https://www.mvtec.com/research-teaching/datasets/mvtec-ad-2) · [MVTec LOCO AD](https://www.mvtec.com/research-teaching/datasets/mvtec-loco-ad)

## Four single-pass CNN methods

Each arm uses a frozen ImageNet-1K V1 Wide-ResNet-50-2. A native RGB image in [0,1] is downsampled, when necessary, to a maximum long edge of 768 by antialiased bilinear interpolation. Dimensions are rounded to the nearest integer and padded at the right and bottom by reflection to multiples of 32. The backbone applies the ImageNet channel means and standard deviations. Each 3×3 feature neighborhood is unfolded before interpolating or pooling. Per-layer adaptive average pooling produces 1,024 elements per stage. Concatenation and a second adaptive average pool produce a 384-dimensional descriptor at each stride-eight location. With 4,096 normal reference vectors, a category bank has a 6 MiB FP32 vector payload. Query scores are the square root of the minimum squared Euclidean distance. The bank and query always use the same feature variant. [PatchCore source revision](https://github.com/amazon-science/patchcore-inspection/tree/fcaa92f124fb1ad74a7acf56726decd4b27cbcad) · [TorchVision backbone](https://docs.pytorch.org/vision/main/models/generated/torchvision.models.wide_resnet50_2.html)

| Arm | Stage-3 features | Score reconstruction |
|---|---|---|
| b0 | Original stride 16. Upsample each patch-offset channel to the stride-eight layer-2 grid by half-pixel bilinear interpolation. | Bilinear upsampling. |
| color | Same features and bank as B0. | RGB-guided interpolation and local score redistribution. |
| aligned_color | Compute dense stage 3 and retain the even/even positions. Interpolate patch-offset channels through those anchors. Replicate the final edge when needed. | Same color rule. |
| dense_color | Remove the first stage-3 stride in both the 3×3 convolution and shortcut. Use dilation and padding two in later stage-3 3×3 convolutions. Sample the nine descriptor offsets two cells apart. | Same color rule. |

The color rule combines half-pixel bilinear interpolation with a normalized RGB-guided interpolation in equal parts. For each of the four contributing grid cells, multiply its bilinear weight by the greater of 0.0001 and exp(−||RGB − cell mean||²/(2 × 0.1²)). These interpolation-stage means cover the padded rectangle. For redistribution, calculate the mean RGB of **valid** pixels of each neighboring cell. Exclude the center and empty cells. Within the eight-neighbor window, assign a weight of 1 + 3 × (maximum − neighbor score)/(maximum − minimum), using weight one when the spread is at most 10⁻⁶. The reference color is their weighted mean and falls back to the center mean in the absence of neighbors. For each valid pixel, let e be its mean squared RGB difference from the reference color. Multiply its guided score by 1 + 0.5e/(e + 0.01). Rescale the valid pixels so the sum of their scores within the cell matches their original sum. Preserve the guided values in padding. All four arms apply Gaussian smoothing at σ = 4 resized pixels, with half-sample symmetric boundary handling and truncation at four standard deviations, before unpadding and bilinear restoration to native geometry.

The 4,096 reference rows originate from the historical normal-data coreset, which considered a reservoir of 100,000 candidates per category. Each arm re-encodes the same row identities with its own extractor. B0 and color share one matrix. The stored category scale uses the image-weighted healthy quantiles q50 and q99.5 of B0. Apply 4 × (s − q50)/(q99.5 − q50) − 4 to the native map. VisA used 4,331 REF, 867 SCALE and 864 FPR_CAL normal images. AD 2 used 2,023 training REF, 505 training SCALE and 302 validation/good FPR_CAL images. The operating thresholds target no more than 1% positive pixels pooled over each category's FPR_CAL images with inclusive thresholding. Crossing score ties are treated as a group.

## Replay from provider data

Install PyTorch and TorchVision for your hardware, plus NumPy, SciPy and Pillow. The original five-arm timing environment used PyTorch 2.7.1+cu126, TorchVision 0.22.1, CUDA 12.6 and an RTX A4000. The portable commands use Python 3.11 or newer and NumPy 2 or newer. The exact F1 engine requires a little-endian Linux environment with a C++17 compiler. Run the following from the repository root.

```sh
python -m unittest -v method.test_reference method.test_metrics
g++ -O3 -std=c++17 method/exact_f1.cpp -o exact_f1
```

Download the [official model weights](https://download.pytorch.org/models/wide_resnet50_2-95faca4d.pth). The code verifies SHA-256 `95faca4d11227dddf8633dbb5ff6c8a9003c1aa5b8945c73834b8007b10950b8`. Use a dataset root whose direct children are the provider's category directories. The following example rebuilds and evaluates a single arm on one whole category. Change the arm, category and dataset to obtain the other main-study CNN maps. Each score directory belongs to one arm.

```sh
python -m method.replay bank --dataset visa --category pcb3 --arm dense_color \
  --weights wide_resnet50_2-95faca4d.pth --device cuda --dataset-root /data/VisA --bank pcb3-dense.npy
python -m method.replay score-category --dataset visa --category pcb3 --arm dense_color \
  --weights wide_resnet50_2-95faca4d.pth --device cuda --dataset-root /data/VisA \
  --bank pcb3-dense.npy --output dense-scores
python -m method.evaluate --dataset visa --category pcb3 --arm dense_color \
  --dataset-root /data/VisA --scores dense-scores --solver ./exact_f1 --output pcb3-dense-metrics.json
```

`bank` verifies each source hash and emits a descriptor-hash receipt. `score-category` checks each official RGB file against its registered digest before inference. `score` can also score one supplied image with `--image IMAGE --output MAP.npy`. The CPU option serves as a reference for the numerical procedure. The reported latency was measured with the optimized original GPU implementation. Bank hashes can differ across convolution kernels, precision settings or decoder versions. Use `--require-archived-bank-hash` on bank generation or scoring to demand exact historical bank bytes.

The evaluator consumes the native score file at `<scores>/<image ID>.npy` and verifies each anomaly mask digest. It stages the sorted values one category at a time, requiring approximately eight bytes of scratch per native pixel plus the solver's RAM and storage for the original maps. Output element 0 of each array is the category point estimate. Elements 1 through 1,000 correspond to the same paired resampling draws for all methods. To recover category-macro results, average the same array position across categories. Subtract paired arm values before taking the 2.5th and 97.5th percentiles over positions 1 through 1,000. The operating threshold remains fixed. Exact F1max scans native score ties anew within each draw. AU-PRO uses 65,536 fixed arctangent bins, equal weight per 8-connected defect region, and the normalized trapezoidal area through background FPR 0.05.

## HiAD, diagnostics and measurement boundaries

The historical comparator uses the [HiAD reference revision](https://github.com/cnulab/HiAD/tree/54f7c2e49956cffa231d1ec6e19a373c68a6254f) with a 768×768 full-image view, 512×512 local views, original context crop geometry at scales 0 and 1 and five-neighbor search. It combines calibrated local views, merges the local and global maps by a pixelwise maximum and applies the native final Gaussian (σ = 4). VisA had 95 local task banks and 12 global banks. AD 2 had 144 local task banks and eight global banks. `method/manifests/hiad.json` contains bank checksums, original local task ranges and global score ranges, global bank sizes, and the fused healthy threshold for each category. The historical VisA global receipts provide bank hashes but do not bind every coreset selection index. A complete HiAD bank-construction and timing replay needs the upstream implementation and its environment. The evaluation command accepts externally generated native FP64 HiAD scores with `--arm hiad`. CNN maps use FP32.

The official region diagnostics compare the four pixel transitions both at the healthy threshold and at a diagnostic B0 F1-optimum false-positive budget. Boundaries extend five native pixels into a component. Exterior bands use Euclidean distances of up to 5, 10, 20 and 50 native pixels and beyond 50. Component area thresholds were frozen on development and are included in the manifests. The diagnostic budget was not used as an operating threshold. The VisA and AD 2 histories do not establish independence of physical acquisitions.

The archived latency session used 60 healthy VisA images with five rotated repeats and 40 healthy AD 2 images with four rotated repeats, at batch one. The timed interval begins with native decoded CPU RGB pixels and ends with the native CPU score map. Host/device transfers, active search and GPU/CPU synchronization are included. Decoding, model setup, bank loading, warm-up and metrics are outside that interval. Two thousand paired image draws stratified by category estimate latency uncertainty. GPU memory counters cover PyTorch allocations with co-resident scorers. FAISS and driver allocations are not represented by that counter.

## Files and validation

- `method/manifests/{visa,ad2}.json.gz` contains per-category healthy sources (`[relative_image_id, file_sha256, role]`), the ordered 4,096 sites (`[source_index, grid_row, grid_column]`), descriptor hashes, original score scales, operating thresholds, component size cutoffs and protocol bindings. All site coordinates are zero based.
- `method/manifests/official_test.json.gz` contains `[image_id, image_sha256, mask_path, mask_sha256, resampling_unit]` in evaluation order. An empty mask path denotes a healthy image with an all-zero mask.
- `method/manifests/paired_draws.npz` maps `visa_<category>` and `ad2_<category>` to a uint16 matrix. Each row is one draw and each column corresponds to an image in the category inventory. VisA uses the archived weights. AD 2 reconstructs the frozen family sampling with seed 61206 and verifies the archived source-family order.
- The Python reference implements CNN scoring and the three main quality metrics. Tests check coreset coordinate hashes, valid/padded geometry, phase alignment, Euclidean search, cell-wise score conservation, floating-point ties and the native-metric calculation on invented data. A synthetic CUDA operator check against the archival implementation found maximum absolute differences of 2.39 × 10⁻⁷ for color redistribution and 0 for all three descriptor aggregation geometries. These synthetic checks do not establish bitwise equality of all 3,246 public score maps. Run `--require-archived-bank-hash` and compare the released study values to audit a new installation.
- The release supplies aggregate study outcomes and the registered replay inputs. It does not redistribute provider images, defect masks, pretrained weights, archived score arrays or third-party model banks. The synthetic VisA development generator, historical hardware orchestration, and full LOCO/HiAD build pipelines are outside the scope of the portable CNN replay.

# Inference and reference bank costs

[Summary](results/efficiency.csv) · [Category results](results/efficiency_categories.csv) · [Timed blocks](results/throughput_blocks.csv) · [Bank tasks](results/bank_tasks.csv)

| Dataset | Method | CNN GMAC/image | CNN GFLOPs/image | Active parameters | Frames/s | Bank s/category | Bank h/dataset |
|---|---|---:|---:|---:|---:|---:|---:|
| VisA | B0 | 83.992 | 167.984 | 24,862,528 | 21.523 | 52.91 | 0.176 |
| VisA | Color | 83.992 | 167.984 | 24,862,528 | 21.387 | 52.91 | 0.176 |
| VisA | AlignedColor | 193.916 | 387.833 | 24,862,528 | 13.432 | 87.88 | 0.293 |
| VisA | DenseColor | 193.916 | 387.833 | 24,862,528 | 14.295 | 86.75 | 0.289 |
| VisA | HiAD | 867.917 | 1735.834 | 24,862,528 | 0.335 | 9138.05 | 30.460 |
| MVTec AD 2 | B0 | 77.055 | 154.110 | 24,862,528 | 17.688 | 102.52 | 0.228 |
| MVTec AD 2 | Color | 77.055 | 154.110 | 24,862,528 | 17.763 | 102.52 | 0.228 |
| MVTec AD 2 | AlignedColor | 177.901 | 355.802 | 24,862,528 | 12.375 | 176.38 | 0.392 |
| MVTec AD 2 | DenseColor | 177.901 | 355.802 | 24,862,528 | 13.087 | 176.03 | 0.391 |
| MVTec AD 2 | HiAD | 1835.825 | 3671.650 | 24,862,528 | 0.196 | 11893.79 | 26.431 |
| MVTec AD 2019 | B0 | 106.840 | 213.680 | 24,862,528 | 18.406 | 17.60 | 0.073 |
| MVTec AD 2019 | RGB | 106.840 | 213.680 | 24,862,528 | 18.386 | 17.60 | 0.073 |
| MVTec AD 2019 | Uniform | 106.840 | 213.680 | 24,862,528 | 18.367 | 17.60 | 0.073 |
| MVTec AD 2019 | Color | 106.840 | 213.680 | 24,862,528 | 18.372 | 17.60 | 0.073 |
| MVTec AD 2019 | HiAD | 491.953 | 983.906 | 24,862,528 | 0.938 | 772.54 | 3.219 |

## Counting convention

The tables give arithmetic counts per native input averaged equally over categories. We traced the executed Wide ResNet-50-2 stages through layer 3 using shape-only forward passes. A convolution contributes the output element count times kernel area times input channels per group. One multiply–accumulate counts as two floating-point operations. G denotes 10⁹. Repeated views incur repeated computation. Distinct active backbone parameters include affine normalization terms. Shared weights count once, and no parameters were fitted to these datasets.

HiAD processes one 768-pixel global view plus a 512-pixel crop and a 512-pixel context view per local task. The other methods use one aspect-preserving view padded to multiples of 32. Both dense-stage variants execute the dense stage before any subsampling.

The CNN counts exclude normalization arithmetic, activations, residual additions, pooling, descriptor processing, interpolation, color refinement, filtering, transfers and nearest-neighbor search. The category file reports exhaustive query–reference pairs within each matching bank and their product with descriptor dimension. These are search workload counts. The FPS measurement includes search and postprocessing.

## Serial throughput

The RTX A4000 processed one image at a time. Each method used the same five healthy images per category as the earlier timing study. The AD 2 panel reuses healthy calibration images. After one warm-up per method and category, five cycles rotated method order and input order. Each block used five predecoded native RGB images. GPU synchronization bracketed each block. Timing included preprocessing, transfers, feature extraction, bank search and native score maps returned to CPU memory. Decoding, model and bank initialization, warm-up, output checks and quality metrics were outside the timer.

We excluded all six completed VisA categories from the first timing session because of possible concurrent GPU use. We restarted the full timing panel and used only the second session. Across 175 images and five methods, 875 blocks contributed 4,375 timed predictions. FPS is the total timed frame count divided by the sum of block durations, separately for each method and dataset. The [individual latency results](results/timing_samples.csv) come from an earlier study and retain their original repeat counts.

## Building the banks

Construction uses only healthy reference images. Times cover image reads, feature computation, selection or gathering of registered sites, and saving the bank. They exclude normal score scaling, threshold calibration and inference index creation. Cost depends on storage, verification and implementation. Categories run sequentially on one workstation. Hours are sums of task durations. Each row estimates the work to prepare that method on its own. Shared rows must not be added together.

B0, Color, RGB and Uniform share the same bank where present. Each AlignedColor or DenseColor preparation includes the B0 fit that selects reference sites plus a separate extraction at those sites. The category table separates this prerequisite. All 75 CNN bank tasks were timed afresh. Bank verification used the frozen descriptor values. The number of derived matrices requiring the numerical tolerance of 0.0001 absolute and relative was 0.

HiAD totals combine 321 complete historical task timers with 13 fresh timings on the original references. The new tasks cover all 12 VisA global banks and the interrupted AD 2 fabric local task 006. The initial partial duration was excluded. Each rebuilt HiAD matrix was checked against its original digest. Local and global tasks can differ in initialization, disk caching and cleanup. The AD 2 global timers record uninterrupted selection but have no separate extraction resume flag. Construction times are descriptive. They do not form an interleaved, same-session speed comparison.

A separate full HiAD repeat on MVTec AD 2019 toothbrush took 94.680 s compared with 91.705 s in the original run. The five repeat tasks are labeled HiAD_repeat and excluded from dataset totals. The bank table contains one row per task, including those five checks.

[Evaluation design](EXPERIMENTS.md) · [Quality and latency](results/summary.csv) · [Memory](results/memory.csv)

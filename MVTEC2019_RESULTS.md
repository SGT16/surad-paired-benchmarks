# Independent MVTec AD 2019 evaluation

The preregistered distance-weighted color candidate failed both primary F1max criteria. The coarse CNN achieved higher F1max. The paired interval for the candidate's incremental effect over equal neighbor weights includes zero. The independent data support a comparison of inference cost and localization behavior. They do not establish that this weighting improves F1max.

All 15 official categories contributed equal weight. Quality was measured at native resolution on 467 healthy and 1,258 defective test images. Before any test image or mask was decoded, the study fixed the five scorers and locked 75 healthy operating thresholds. Of 3,629 healthy training images, 2,142 supplied references, 706 supplied the score scales, 706 supplied the operating thresholds and 75 were reserved for timing. The 1% false-positive budget applies to healthy calibration pixels. [Time-stamped registration](https://github.com/SGT16/surad-paired-benchmarks/tree/f956c7f14d6b7c285a2c6b5af452933248445fa8)

| Frozen arm | Exact pixel F1max (%) | F1 at healthy threshold (%) | AU-PRO@0.05 (%) | Mean / median / p95 (ms per image) |
|---|---:|---:|---:|---:|
| Coarse CNN (B0) | 65.573 | 47.403 | 83.153 | 51.44 / 51.67 / 52.89 |
| RGB guidance only | 65.622 | 47.444 | 83.190 | 51.69 / 52.03 / 53.49 |
| Uniform neighbor weights | 65.367 | 47.503 | 83.059 | 51.67 / 52.10 / 53.30 |
| Distance-weighted neighbors (candidate) | 65.380 | 47.523 | 83.082 | 51.58 / 52.03 / 53.22 |
| Original HiAD 768/512 | 64.877 | 45.214 | 80.254 | 1008.12 / 1014.86 / 1305.38 |

### Paired candidate-minus-comparator differences

Quality differences are in percentage points. Brackets give paired percentile 95% intervals. The two primary F1max comparisons had to pass together. Supporting and descriptive intervals are nominal.

| Comparator | Exact F1max | F1 at healthy threshold | AU-PRO@0.05 | Mean latency difference (ms) |
|---|---:|---:|---:|---:|
| B0 (primary) | −0.193 [−0.241, −0.134] | +0.120 [+0.072, +0.164] | −0.072 [−0.136, −0.012] | +0.147 [+0.009, +0.263] |
| Uniform (primary) | +0.013 [−0.011, +0.036] | +0.020 [+0.001, +0.039] | +0.022 [+0.001, +0.043] | −0.083 [−0.155, −0.012] |
| RGB (supporting) | −0.242 [−0.284, −0.189] | +0.078 [+0.034, +0.120] | −0.109 [−0.170, −0.051] | −0.103 [−0.260, +0.023] |
| HiAD (separate F1max and latency criterion) | +0.503 [−0.00000827, +0.917] | +2.309 [+1.810, +2.796] | +2.828 [+2.319, +3.318] | −956.535 [−959.610, −953.398] |

HiAD took 19.54 times as long as the candidate on the timing panel. The unrounded F1max lower limit is negative, so the joint claim of better F1max and lower latency was not supported. B0 and RGB guidance also had higher F1max point estimates than HiAD, with nominal paired differences of +0.697 [+0.182, +1.114] and +0.745 [+0.232, +1.158] points. These frozen control comparisons do not change the registered candidate decision.

### Where the errors moved

At the diagnostic B0 F1max false-positive budget across the 15 categories, the candidate recovered 275,976 previously missed defect pixels and lost 547,126 previously detected ones. It removed 968,158 false positives and introduced 968,147. Score ties left 11 of the 14,676,001 allowed background pixels unused. Of the net 271,150 additional false negatives, 230,306 occurred inside large defects. At the frozen healthy thresholds, the candidate had 1,744,369 fewer false positives and 400,726 more false negatives than B0. These are pooled counts. The quality estimates above weight categories equally. Regional thresholds were used only for diagnosis.

### Measurement and generalization

The same category- and health-stratified image multiplicities were used for all arms in each of 10,000 quality draws. Each draw reselected the exact F1max threshold within every category and arm, retaining score ties. Healthy operating thresholds stayed fixed. AU-PRO used the normalized partial area through 0.05 background FPR on a common 65,536-bin grid. The 1,725 distinct decoded test RGB hashes had no overlap with the training images. Physical acquisition identities are unknown. Intervals are conditional on this fixed backbone, bank recipe and seed.

Latency used an RTX A4000, batch size one, 75 reserved healthy images and five rotated repetitions per arm and image. Quantiles describe the per-image means. The clock runs from decoded RGB in host memory to the native CPU score map and includes transfers and synchronization. It excludes decoding, initialization, warm-up and metric computation. The latency intervals use 2,000 paired, category-stratified draws. Per-category bank payload was 6.00 MiB for the CNN and 329.98–2,320.00 MiB for HiAD. PyTorch peak allocations were 1,373.41–1,505.07 MiB for the candidate and 1,585.32–1,586.13 MiB for HiAD with both scorers loaded. These counters omit FAISS and driver allocations and cannot establish standalone peak VRAM.

### Reproducing the published numbers

Download and extract the [independent evidence package](mvtec2019_evidence.zip). With Python 3.10+ and NumPy installed, run the following from the extracted directory.

```sh
python verify_independent.py
```

The package contains full-precision arm and contrast tables, all 10,000 paired category-level draws, all 1,875 timing observations, regional error transitions, bank and memory receipts, healthy split and threshold records, test identities, and the frozen source for inspecting scoring and metric choices. The numerical verifier runs on CPU from the released observations. Full native-map inference additionally requires the provider images, pretrained weights, archived project dependencies and the upstream HiAD environment. Images, masks and pretrained weights are distributed by their providers. [Official MVTec AD dataset](https://www.mvtec.com/research-teaching/datasets/mvtec-ad)

For the native histogram audit, download all three archives to one directory. The separate script checks every category and arm against the published AU-PRO and pixel AUROC and reconstructs the inputs to the manuscript's ROC figure. [Categories 1–5](mvtec2019_histograms_1.npz) · [Categories 6–10](mvtec2019_histograms_2.npz) · [Categories 11–15](mvtec2019_histograms_3.npz)

```sh
python verify_native_curves.py /path/to/histograms
python figures/plot_mvtec19.py
```

The optional plot requires Matplotlib and NumPy 2 or later. Both plots and numeric tables are also supplied as outputs. [File checksums](SHA256SUMS.txt)

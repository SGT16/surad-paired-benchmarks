# Paired evaluation of single-pass CNN scoring and HiAD

The preregistered MVTec AD 2019 evaluation tested whether healthy-distance weighting improves pixel defect localization. Across all 15 categories and 1,725 official test images, the weighted candidate reached 65.380% exact pixel F1max, compared with 65.573% for the coarse CNN and 65.367% with uniform neighbor weights. Its two primary F1max superiority criteria were not met. Mean inference time was 51.58 ms for the candidate versus 1008.12 ms for original HiAD 768/512 on the same RTX A4000. The paired F1max interval versus HiAD includes zero. [Results, intervals and reproducibility instructions](MVTEC2019_RESULTS.md) · [Evidence ZIP](mvtec2019_evidence.zip) · [Preregistered protocol](MVTEC2019_REGISTRATION.md)

## Earlier exploratory comparisons

Earlier stages examined industrial anomaly segmentation on VisA and MVTec AD 2. Four frozen single-pass CNN scorers were evaluated against HiAD with a 768-pixel full-image view and 512-pixel local views. Each comparison uses the same images, masks and resampling draws within a dataset.

| Dataset | Dense L3 + color F1max | HiAD F1max | Difference in percentage points [95% CI] | Mean time, dense / HiAD |
|---|---:|---:|---:|---:|
| VisA official, 2,162 images | 51.903% | 51.355% | +0.548 [−0.452, +1.342] | 62.87 / 2754.32 ms |
| MVTec AD 2 public, 1,084 images | 24.109% | 21.666% | +2.443 [−1.460, +4.193] | 74.37 / 4937.57 ms |

Dense sampling reduced measured inference time relative to HiAD on both datasets. Its paired F1max intervals include zero. HiAD achieved higher AU-PRO at the 0.05 false-positive-rate limit on both datasets. The simple coarse CNN was faster than dense sampling. Both real test sets had been inspected in earlier experiments, so the comparisons are exploratory.

## Exploratory research package

[Download the exploratory source, numeric results and figure data](surad-paired-benchmarks-v1.zip). [Experiment protocols](EXPERIMENTS.md), [paired comparisons](paired_tables.md), [pixel ROC curves](pixel_roc.png), [paired F1 intervals](paired_f1.png) and [SHA-256 checksums](SHA256SUMS.txt) are also available directly. The full archive preserves all paths used by the code. Downloading and extracting the project ZIP once is sufficient.

## Reproduce the exploratory tables

Download [the complete research package](surad-paired-benchmarks-v1.zip), extract it, and run the commands from the extracted directory with Python 3.9 or later. The analysis uses the standard library and runs on a CPU.

```sh
python analysis/reproduce.py --output paired_tables.md
python -B -m unittest discover -s tests -p test_reproduce.py -v
```

The first command recomputes all five-arm category-macro estimates and paired percentile intervals from the released category-level bootstrap series. It verifies every category and reproduces timing summary statistics and intervals from anonymized per-image repeats. The second command checks the regenerated tables, pairing, coverage and pixel transitions.

See the [complete paired results](paired_tables.md) and evidence dictionary (`results/README.md` inside the ZIP). Supplementary records distinguish reused synthetic VisA development data and the separate 32-reference LOCO AD evaluation. The latter compares the simple color mechanism with B0 and HiAD in five categories; dense L3 was not evaluated on LOCO. Source SHA-256 receipts document which experimental archives supplied the reported values.

The underlying image collections are distributed by their providers. Obtain them under their respective terms: [VisA](https://registry.opendata.aws/visa/), [MVTec AD 2](https://www.mvtec.com/research-teaching/datasets/mvtec-ad-2) and [MVTec LOCO AD](https://www.mvtec.com/research-teaching/datasets/mvtec-loco-ad). The subsequent independent dataset is distributed by [MVTec AD](https://www.mvtec.com/research-teaching/datasets/mvtec-ad).

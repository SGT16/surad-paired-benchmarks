# Independent five-arm MVTec AD 2019 study

The following design was fixed on 7 December 2026 before evaluation on original MVTec AD test images. The previous VisA and MVTec AD 2 panels were exploratory. The independent study includes all fifteen original MVTec AD categories.

The primary endpoint is category-macro exact-threshold pixel F1max. The two primary contrasts are the healthy-distance-weighted color reconstruction minus the coarse CNN and minus uniform neighbor weighting. Joint success requires both paired 95% lower confidence bounds to exceed zero. The RGB-only comparison provides supporting evidence about the value over simpler guidance. HiAD 768/512 provides a separate quality and timing benchmark. Its joint criterion requires both F1max superiority and lower mean latency.

The full [frozen protocol](mvtec2019_protocol.json) defines normal reference, scaling and calibration roles, image grouping, timing, the protected test and the interpretation of partial success. Each of 10,000 stratified paired bootstrap draws reoptimizes the category F1max thresholds. The healthy operating thresholds stay fixed. The recorded archive digest is independently available in [Anomalib v2.1.0](https://github.com/open-edge-platform/anomalib/blob/v2.1.0/src/anomalib/data/datamodules/image/mvtecad.py). Dataset access and licensing are described by [MVTec](https://www.mvtec.com/research-teaching/datasets/mvtec-ad).

| Pre-access record | SHA-256 |
|---|---|
| Protocol file bytes | `64e186cf051bb788dbd16c21680f50f36de48eb3abc1742c3cf36c531cef3f4e` |
| Frozen code, model weight, reference, protocol and test manifest binding | `9d662ab24fc68b48a2f62c014d72cc03e401e8fab885fc9e880e964aa18088a6` |

Fourteen synthetic checks passed before release of the test set for this study. They covered the four CNN arms, original HiAD, native metrics, and the study workflow. The run must finish building all five healthy operating thresholds for all categories before the analysis decodes any test image or mask. The score maps and masks are evaluated at native resolution. The same decoded RGB inputs are used to measure all five methods on one GPU workstation.

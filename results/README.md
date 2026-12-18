# Results index

[Summary](summary.csv) and [paired contrasts](contrasts.csv) cover five methods and ten pairs per dataset. [Category estimates](categories.csv) and [category contrasts](category_contrasts.csv) use the same comparisons. [Cohorts](cohorts.csv) lists the image counts, component size limits and resampling units.

Quality estimates use percent. Differences use percentage points, in the order method minus reference. Interval limits are the paired 2.5th and 97.5th percentiles for differences and the marginal percentiles for single methods. Empty fields indicate unavailable or inapplicable measurements.

## Regional errors

| Dataset | B0 false-positive budget | Healthy calibration thresholds |
|---|---|---|
| VisA | [Matched](visa_matched_budget.csv) | [Fixed](visa_normal_operating.csv) |
| MVTec AD 2 | [Matched](ad2_matched_budget.csv) | [Fixed](ad2_normal_operating.csv) |
| MVTec AD 2019 | [Matched](mvtec2019_matched_budget.csv) | [Fixed](mvtec2019_normal_operating.csv) |

[Regional totals](regional_totals.csv) pool pixel counts and report equally weighted category rates. Only the disjoint regions can be summed. Summary regions overlap. Each row compares two methods on identical pixels. An undefined category rate leaves the corresponding macro rate empty.

[Threshold budgets](threshold_budgets.csv) supplies TP, FP, FN, TN, recall, F1, false-positive rate and unused allowance. The diagnostic budget matches each category's B0 false-positive count at F1max as closely as ties permit. [Calibration](calibration.csv) gives the separate operating cutoffs and observed rates as fractions.

## Timing and memory

[Counting and timing methods](../EFFICIENCY.md) · [Efficiency summary](efficiency.csv) · [Category costs](efficiency_categories.csv) · [Throughput blocks](throughput_blocks.csv) · [Bank tasks](bank_tasks.csv)

[Timing summary](timing_summary.csv) · [Paired differences](timing_contrasts.csv) · [Individual calls](timing_samples.csv) · [Memory](memory.csv)

Times are milliseconds per image. Medians and 95th percentiles use per-image averages. Memory is in bytes. Peak allocations include co-resident methods and exclude driver and FAISS allocations.

## Separate panels

- [Color controls](color_controls_histogram.csv) use histogram F1max and paired jackknife intervals on synthetic VisA and public AD 2. Timing intervals use paired resampling. The AD 2 panel reuses the same public images.
- [VisA development](visa_synthetic_exact.csv) uses exact F1max on 2,304 views of 288 sources. This panel is exploratory.
- [LOCO AD](loco_32ref.csv) uses 32 references per category. The adjusted crop comparison covers three categories. The main LOCO estimates cover five.
- [Historical pixel AUROC](historical_pixel_auroc.csv) contains the four available VisA and AD 2 series. MVTec AD 2019 AUROC appears in the main tables.

Each supplemental panel retains its original protocol. Rows with a reference give differences. Rows without a reference give absolute estimates.

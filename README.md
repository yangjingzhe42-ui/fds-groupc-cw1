# Group C experiment: KS vs PSI on synthetic blood pressure

COMP6235 Foundations of Data Science, group coursework, Topic 12 (Responsible AI Engineering).

This folder has the code and results behind the experiment part of our presentation *Watching the Data, Not the Patients* (slides 5, 6 and 8).

## What the experiment is about

In our case study a hospital uses a heart-risk model and pays an outside company to check it for data drift every month. A drift monitor needs a reference to compare new data with, so we wanted to know how much patient data the hospital actually has to send.

We made up systolic blood pressure data (2,000 reference records, then 150 a month for 12 months), added a known +6 mmHg shift from month 7, and checked whether two monitors catch it:

- **KS test on raw values:** needs every individual reading
- **PSI and binned KS on bin counts:** only need how many records fall in each of 7 fixed bins

Then we looked at what the counts still leak (differencing), what adding noise costs, and what per-feature tests miss (joint drift).

## How to run it

You need Python 3 with `numpy`, `pandas`, `scipy`, `matplotlib` and Jupyter.

1. Open `PSI_fds.ipynb` in Jupyter, VS Code or Colab.
2. Run all cells from top to bottom. It takes about 30 seconds.

The seeds are fixed, so you get exactly the same numbers as on the slides. The notebook creates `figures_simple/` and `results_simple/` if they are not there, and writes all outputs into them.

## What is in the folder

| File | What it is |
|---|---|
| `PSI_fds.ipynb` | The notebook (code, outputs and explanations) |
| `figures_simple/` | All figures made by the notebook |
| `results_simple/` | All tables and data made by the notebook |
| `psi_differencing.png`, `psi_noise_rates.png` | Copies of the two figures with the same names in `figures_simple/` |

The notebook parts, in order:

| Part of the notebook | What it does | Slide | Outputs |
|---|---|---|---|
| Intro and data | Makes the synthetic data | 5 | `synthetic_reference.csv`, `synthetic_monthly_data.csv` |
| PSI | Bins the data and computes monthly PSI from the saved reference counts | 5 | `reference_summary.json`, `monthly_psi.csv`, `raw_vs_summary.csv`, `psi_over_time.png` |
| A second monitor: KS | KS on raw values vs KS and PSI on bin counts, one example run | 5 (chart) | `monthly_ks.csv`, `ks_vs_psi_summary.csv`, `ks_vs_psi.png` |
| Repeating the comparison | The same experiment repeated 200 times | 5 (table) | `ks_repeated_runs.csv`, `ks_detection_rates.csv`, `ks_repeated_rates.png` |
| Changing the settings | Sample size, shift, alpha and number of bins | 5 (box) | `ks_sensitivity_summary.csv`, `ks_sensitivity.png` |
| What KS cannot see: joint drift | Correlation between two features goes from 0 to 0.8 | 8 | `multivariate_blind_spot.csv`, `multivariate_blind_spot.png` |
| Many features, many false alarms | 20 features with no drift, with and without Bonferroni | not on the slides | `multiple_testing.csv`, `multiple_testing.png` |
| Differencing | Removing one record from the reference shows its bin | 6 (chart), 7 | `differencing_example.csv`, `psi_differencing.png` |
| Noise | Laplace noise (ε = 0.1) on the reference counts | 6, 8 | `time_simulations.csv`, `noise_comparison.csv`, `psi_noise_rates.png` |

The names in the notebook are slightly different from the slides: "KS, raw reference values" (or `KS`) is "KS, raw values" on slide 5, and "KS, bin counts only" (or `binned KS`) is "KS, bin counts".

## Where each slide number comes from

| Slide | Number | File in `results_simple/` |
|---|---|---|
| 5 (table) | Detection 97% / 91% / 90% | `ks_detection_rates.csv`, column `detection per month` (0.9717 / 0.9075 / 0.8958) |
| 5 (table) | False alarms 3.4% / 0.8% / 1.3% | `ks_detection_rates.csv`, column `false alarm per month` (0.0342 / 0.0083 / 0.0133) |
| 5 (notes) | All 200 runs caught the drift | `ks_detection_rates.csv`, column `detection per run` (1.0 for all three) |
| 5 (notes) | First alarm in month 7 in 97%, 92% and 89% of runs | `ks_repeated_runs.csv`, share of runs where the `first` column is 7 (97.0%, 92.0%, 88.5%) |
| 5 (box) | KS, +3 mmHg: 21% at n = 50, 91% at n = 500 | `ks_sensitivity_summary.csv`, `KS detection`, shift 3, alpha 0.05, 7 bins |
| 5 (box) | PSI 0.1 rule: 74% false alarms at n = 50 with 10 bins | `ks_sensitivity_summary.csv`, `PSI false alarm`, n = 50, shift 3, 10 bins |
| 6, 7 | The 130-140 mmHg count goes from 426 to 425 | `differencing_example.csv` |
| 6, 8 | PSI false alarms 1.3% → 9.3% with noise | `noise_comparison.csv`, column `false alarm rate` |
| 8 | Correlation 0 → 0.8: per-feature tests 2.5-5%, joint test 100% | `multivariate_blind_spot.csv`, row `Correlation 0 -> 0.8` |

The slide 5 chart is `figures_simple/ks_vs_psi.png` and the slide 6 chart is `figures_simple/psi_differencing.png`.

## Main results

| Method (200 runs) | Raw records? | Detection | False alarms |
|---|---|---|---|
| KS, raw values | Yes | 97% | 3.4% |
| KS, bin counts | No | 91% | 0.8% |
| PSI, bin counts | No | 90% | 1.3% |

Detection is the share of months 7-12 that raised an alarm, and false alarms are the share of months 1-6.

- For one feature, counts were enough to detect drift, so patient records do not have to leave the hospital.
- Counts still leak. With two versions of the reference counts and one known removal, the 130-140 mmHg count goes from 426 to 425, which shows that record's bin.
- Noise increases false alarms, from 1.3% to 9.3% with ε = 0.1.
- Settings matter, so thresholds need to be calibrated locally.
- Joint drift is missed by per-feature tests, while a joint chi-square test catches it in 100% of runs.

## Limits

- All data is synthetic. There are no real patients, names or IDs.
- The main experiment uses one feature and a sudden +6 mmHg jump. The +6 and the 7 bins were our own choices, not clinical rules.
- Binned KS is an indicative check, not a formal test.
- We did not test any identity attack, any attack using the raw KS values, or any attack after adding noise.

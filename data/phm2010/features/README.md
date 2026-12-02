# PHM 2010 derived features

- [Download the feature table (CSV)](https://raw.githubusercontent.com/WSU-AI-in-ME/ai-in-me-1/main/data/phm2010/features/phm2010_features.csv)
- [Data dictionary](DATA_DICTIONARY.md)
- [PHM data overview](../README.md)

This compact ME 5995 dataset supports feature exploration, correlation, tool-wear
regression, wear-level classification, validation/generalization, tree/ensemble
models and PCA. **One row is one machining cut:** 315 cuts from each of `c1`,
`c4` and `c6`, totaling **945 rows and 56 columns**.

## Two data layers

- [Selected raw records](../c1_selected_cuts/): three complete c1 signals and the
  c1 wear table for waveform handling, feature extraction, FFT and STFT.
- [Derived feature table](phm2010_features.csv): scalar summaries of all 945
  labeled c1/c4/c6 cuts. The full raw corpus is not included in this repository.

## Features and targets

The table contains 8 metadata columns, 3 original flute-wear measurements,
2 derived continuous targets, 1 instructional class and **42 sensor features**:
28 core features (mean, sample SD, raw RMS and peak-to-peak on seven channels)
and 14 exploratory features (raw crest factor and Pearson kurtosis).

All 42 features are provided for learning; do not automatically use all columns
as model inputs. The course's initial **11 default predictors** are:

```python
default_features = [
    "force_x_mean", "force_x_sd", "force_y_mean", "force_y_sd",
    "force_z_mean", "force_z_sd", "vibration_x_sd", "vibration_y_sd",
    "vibration_z_sd", "ae_rms_mean", "ae_rms_sd",
]
```

This subset reflects physical interpretation and known redundancy, not predictive
performance optimization on the full dataset. Metadata (including `cut_number`)
and all wear measurements/targets are excluded from predictor inputs.
`wear_mean_um` is the primary regression target; `wear_max_um` is also provided.

| `wear_level` | Mean wear (µm) | c1 | c4 | c6 | Total |
|---|---|---:|---:|---:|---:|
| 0 | ≤75 | 27 | 75 | 17 | 119 |
| 1 | >75 and <150 | 259 | 194 | 210 | 663 |
| 2 | ≥150 | 29 | 46 | 88 | 163 |

These are course-defined instructional categories, **not official PHM benchmark
severity classes or universal tool-wear limits**.

## Processing and limitations

Deterministic processing used every sample of each full recorded signal, joined
to wear by cutter and cut. No inferred active-cut interval, filtering, clipping,
resampling or sample replacement was applied. Sample SD uses `ddof=1`; RMS
retains the mean; kurtosis is Pearson with `fisher=False, bias=True`. Equations,
units, source identifiers and all 56 column roles are in the dictionary.
The lower class boundary
was revised from 50 to 75 µm on September 22, 2026; 99 labels changed
from 1 to 0. Sensor features and continuous wear values are unchanged.
If you saved an earlier copy, download the current CSV before using `wear_level`
for classification. Each source signal's SHA-256
is retained; `source_file` is an original archive-relative identifier, not a link
to a file shipped with this table.

No train/validation/test split is provided. Define the evaluation goal before
splitting: unseen-cutter evaluation requires cutter separation. Keep windows of
one recording together and fit scaling, feature selection and PCA on training
data only. Three cutters are only three physical groups, not 945 independent
experiments. Wear levels are strongly imbalanced. Cut sequence can act as a wear
shortcut. Whole-record features mix unannotated acquisition/engagement states;
correlations do not establish causation. These course tasks do not reproduce the
original challenge benchmark.

## Source and reuse

The table derives from the [2010 PHM Society Conference Data Challenge](https://phmsociety.org/phm_competition/2010-phm-society-conference-data-challenge/). The Kaggle mirror’s CC0 label applies to its hosted copy. See the [course provenance and license notes](../README.md) before redistribution.

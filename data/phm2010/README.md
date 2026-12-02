# PHM Data Challenge 2010: course data

ME 5995 uses two complementary layers of PHM course data:

| Layer | Included material | Use |
|---|---|---|
| [Selected raw records](c1_selected_cuts/) | Three complete c1 signal records and 315-row c1 wear table | Waveforms, time-domain features, FFT, STFT and introductory signal analysis |
| [Derived features](features/README.md) | [945-row, 56-column table](features/phm2010_features.csv), c1/c4/c6, 315 cuts each | Feature exploration, correlation, regression, wear-level classification, validation/generalization, trees/ensembles and PCA |

## Files

| File | Description | Data rows |
|---|---|---:|
| [`c1_selected_cuts/c1_cut001.csv`](c1_selected_cuts/c1_cut001.csv) | Complete signal record for cut 1 | 127,399 |
| [`c1_selected_cuts/c1_cut158.csv`](c1_selected_cuts/c1_cut158.csv) | Complete signal record for cut 158 | 219,691 |
| [`c1_selected_cuts/c1_cut315.csv`](c1_selected_cuts/c1_cut315.csv) | Complete signal record for cut 315 | 252,492 |
| [`c1_selected_cuts/c1_wear.csv`](c1_selected_cuts/c1_wear.csv) | Flute-level wear measurements for cuts 1–315 | 315 |
| [`c1_selected_cuts/MANIFEST.csv`](c1_selected_cuts/MANIFEST.csv) | Source paths, checksums, dimensions, and transformations | 4 |

Cuts 1, 158, and 315 are the first, midpoint, and final sequence positions.
They are not organizer-defined low-, medium-, or high-wear classes.

## Signal data

The official challenge documentation specifies seven channels sampled at
50,000 samples/s per channel.

| Column | Quantity | Unit |
|---|---|---|
| `force_x_N` | Force in the X direction | N |
| `force_y_N` | Force in the Y direction | N |
| `force_z_N` | Force in the Z direction | N |
| `vibration_x_g` | Vibration in the X direction | g |
| `vibration_y_g` | Vibration in the Y direction | g |
| `vibration_z_g` | Vibration in the Z direction | g |
| `ae_rms_V` | Acoustic-emission RMS signal | V |

The last sample timestamp is `(N - 1) / 50,000`. Record durations differ
because the three files contain different numbers of samples.

## Wear data and processing

The wear CSV gives three flute measurements after each cut. The source unit of 10⁻³ mm is numerically equal to µm. All samples, rows and numeric values were preserved. Only column headers and line endings (LF) changed. The [feature dictionary](features/DATA_DICTIONARY.md) defines derived features and targets.

## Interpretation

Lab 2 compares cuts 1 and 315 on their own time axes. Whole-record means and standard deviations include all acquisition phases. Cut 1 has no established unworn baseline, and three cuts from one cutter cannot establish that wear caused the observed differences.

For later cuts on a known cutter, train on earlier cuts. For generalization to another cutter, hold out that cutter. Keep all windows from each cut together.

## Source and license

PHM Society, [2010 PHM Society Conference Data Challenge](https://phmsociety.org/phm_competition/2010-phm-society-conference-data-challenge/). The course subset (v1.0) uses rabah ba’s [Kaggle mirror, Version 1](https://www.kaggle.com/datasets/rabahba/phm-data-challenge-2010), dated November 21, 2021 and verified September 1, 2026. Cite the challenge and identify the course subset when reusing these files.

The mirror labels its copy [CC0](https://creativecommons.org/publicdomain/zero/1.0/). The reviewed PHM Society documentation gives no dataset-specific license. The repository’s [MIT license](../../LICENSE) covers course-authored code and documentation only.

The four source files matched the mirror by SHA-256. The manifest lists file-level source and output hashes. Source `c1.zip` SHA-256: `542B0D3EC78B322FEEC3C74B701143F730E9BBFDD00BB24B10CC8817CA1198C9`.

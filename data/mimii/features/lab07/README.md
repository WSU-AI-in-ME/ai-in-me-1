# Lab 7: MIMII fan features

The [feature table](lab07_features.csv) contains one row per ten-second recording from fan ID 06. Use the 16 log band-power columns as inputs. The [dictionary](LAB07_FEATURE_DICTIONARY.md) defines each 500 Hz band, the digital power reference and the metadata columns.

## Recording split

| Partition | Normal | Anomaly | Purpose |
|---|---:|---:|---|
| training | 30 | 0 | Fit scaler/PCA on normal recordings only |
| validation | 10 | 10 | Compare fixed training-percentile threshold candidates |
| test | 10 | 10 | Evaluate the selected threshold |

To reproduce the split, sort recording IDs within each class, permute with NumPy `default_rng` (seed 42 for normal, 43 for anomalous), then assign recordings in the order and counts above. Use the CSV’s `split` column. The test set measures performance on this fan with an artificial 50% anomaly fraction.

## Source and license

Purohit et al. (2019), [MIMII public 1.0](https://zenodo.org/records/3384388). The course extracted band powers from the [channel 1 WAVs](../../README.md) and assigned recording-level partitions. Source and license reviewed October 20, 2026. [CC BY-SA 4.0 attribution and data notice](LICENSE_DATA.txt)

CSV SHA-256: `55d899f437884f8964193117c30760717cc0f62bc45ce5b021cf5bf350f63891`.

# Course Datasets

This directory contains compact datasets prepared for ME 5995 course
activities. These subsets support instruction and are not replacements for the
complete source datasets or their original benchmark definitions.

| Dataset | Course use | Included material | Documentation and license |
|---|---|---|---|
| PHM Data Challenge 2010 | Signals, features, regression/classification, validation, trees and PCA | Selected c1 raw records and [945-cut derived feature table](phm2010/features/README.md) | [PHM 2010 README](phm2010/README.md): official provenance and third-party mirror rights note |
| MIMII audio and recording-level features | Explore machine sounds and detect anomalies in fan recordings | [Mono WAV subset and recording metadata](mimii/README.md), [Lab 7 spectral features](mimii/features/lab07/README.md) | [Data license](mimii/LICENSE_DATA.txt) |
| MIMII log-mel features | Classify normal recordings by machine type in Labs 8 and 9, Homework 5, and Practices 10, 12 and 13 | [8,000 one-second inputs from 800 recordings](mimii_logmel800/README.md), [feature dictionary](mimii_logmel800/FEATURE_DICTIONARY.md) | [Data license](mimii_logmel800/LICENSE_DATA.txt) |

## Use and redistribution

- Read the dataset-specific README before using a subset.
- Preserve the original attribution and license requirements.
- Do not interpret a course-specific task or split as the original benchmark.
- Split recordings at the documented physical grouping level to avoid data
  leakage.

The repository [MIT license](../LICENSE) covers course-authored software and
documentation. It does not replace the licenses or terms associated with
third-party datasets.

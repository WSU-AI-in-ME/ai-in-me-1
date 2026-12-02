# MIMII course audio

The [manifest](metadata.csv) lists 220 mono WAVs, their original paths, task memberships and SHA-256 hashes. The original MIMII benchmark studies anomalous sounds. This course uses two selections:

| Activity | Recordings |
|---|---|
| Machine-type classification | 160 normal recordings: 10 from each of four IDs (00, 02, 04, 06) for each type (fan, pump, slider, valve). |
| Anomaly detection | 50 normal and 20 anomalous recordings from fan ID 06. Ten normal recordings also belong to the classification set. |

## Audio and selection

The source archives are `0_dB_fan`, `0_dB_pump`, `0_dB_slider` and `0_dB_valve`. At 0 dB SNR, average machine-sound power equals adjusted factory-noise power. Each course WAV preserves all 160,000 samples from microphone channel 1 of the eight-channel original (10 s, 16 kHz, 16-bit PCM). Amplitude is unchanged. The source folder label `abnormal` appears as `anomaly` in the manifest.

The original selection of 145 WAVs was expanded by 75. Using Python random seed 42, the expansion sampled five normal files without replacement from sorted eligible paths per type and ID, in the order shown above. Previously selected files were excluded except for five normal fan ID 06 recordings reused from the anomaly pool. Use the manifest for the exact selection.

## Evaluation

Split by recording before windowing. Every window inherits its parent’s partition, and anomaly labels apply to the whole recording. To assess a new machine, hold out its ID within its type.

[Lab 7](features/lab07/README.md) supplies precomputed features for the 70 fan recordings. Training uses only normal recordings. Validation and test each include both conditions.

## Source and license

Harsh Purohit, Ryo Tanabe, Kenji Ichige, Takashi Endo, Yuki Nikaido, Kaori Suefusa and Yohei Kawaguchi (Hitachi, Ltd., 2019), *MIMII Dataset: Sound Dataset for Malfunctioning Industrial Machine Investigation and Inspection*. [MIMII public 1.0, DOI 10.5281/zenodo.3384388](https://zenodo.org/records/3384388) / [Paper](https://arxiv.org/abs/1909.09347)

The source and derived audio use CC BY-SA 4.0. Retain attribution, identify changes and follow the ShareAlike terms. Source reviewed September 1, 2026. [Data license](LICENSE_DATA.txt)

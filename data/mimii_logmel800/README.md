# MIMII log-mel features for machine-type classification

Use these features to distinguish four types of machines by sound. The course selected 800 normal MIMII public 1.0 recordings from fans, pumps, sliders and valves. Each type includes four local machine IDs with 50 recordings per ID. The original MIMII task is anomalous-sound detection.

## Files

| File | Contents |
|---|---|
| [Feature arrays](logmel.npz) | Unstandardized log-mel power for 8,000 one-second segments. `X` has shape (8000, 32, 61): segments, mel bands and time frames. |
| [Recording manifest](recordings.csv) | One row per ten-second recording, with original filename, checksums, machine type, local ID and partition. |
| [Feature dictionary](FEATURE_DICTIONARY.md) | Array keys, shapes, units and extraction settings. |
| [32-unit reference results](baseline32_summary.csv) | Reference model size, selected epoch, validation loss and recording-level test accuracy. |
| [Checksums](checksums.json) | SHA-256 hashes for verifying the distributed files. |

The integer labels in `y` are 0 (fan), 1 (pump), 2 (slider) and 3 (valve). Use `recording_index` to look up each segment's parent in the manifest. Only the log-mel values are model inputs. The notebooks cache the compressed feature archive after downloading it.

## How the features were made

Each original recording contains ten seconds of 16 kHz PCM16 audio from the 0 dB factory-background mixture. The course retained microphone channel 1 and divided each recording into ten nonoverlapping one-second segments. For each segment, processing used a 512-sample periodic Hann window, a 256-sample hop, no padding, squared real FFT magnitudes and 32 Slaney area-normalized mel filters spanning 0 to 8,000 Hz. The final transform was `10 * log10(max(mel_power, 1e-12) / 1.0)`. Values express digital log-power relative to a fixed reference. Measuring sound pressure level would require acoustic calibration.

To reproduce the selection, use the original paths in the manifest’s `source_file` column. Those paths identify source WAV files in the MIMII archive.

## Partitions and reference results

Use the manifest’s `partition` column to keep all segments from a recording together. With seed 20261026, each machine type and ID contributed 30 training, 10 validation and 10 test recordings. Across all groups, the partitions contain 480, 160 and 160 recordings, respectively. Compute the training mean and population standard deviation over the training elements and reuse them for validation and testing. Practice 13 specifies a smaller target training set and uses source-training statistics for its transfer comparison.

The reference classifier has 32 ReLU hidden units and four softmax outputs. It was trained for 40 epochs with Adam, a learning rate of 0.001, batch size 32 and seed 9. The selected checkpoint had the lowest validation loss. Its test accuracy describes recordings from machine IDs represented in training.

## Source and license

Harsh Purohit, Ryo Tanabe, Kenji Ichige, Takashi Endo, Yuki Nikaido, Kaori Suefusa and Yohei Kawaguchi (Hitachi, Ltd., 2019) created MIMII public 1.0. The course reviewed the source and license on October 29, 2026. [MIMII public 1.0, DOI 10.5281/zenodo.3384388](https://zenodo.org/records/3384388) / [Dataset paper](https://arxiv.org/abs/1909.09347)

The course selected normal recordings, retained one channel, segmented the audio, computed log-mel features and added machine-type labels and recording-level partitions. Retain attribution, identify changes and follow the ShareAlike terms when redistributing these data. [CC BY-SA 4.0 data notice](LICENSE_DATA.txt)

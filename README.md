[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001053-blue)](https://doi.org/10.82901/nemar.nm001053)

# Is infant neural sensitivity to vocal emotion associated with mother-infant relational experience?

This raw fNIRS dataset contains one continuous SNIRF recording per infant in the final sample of 29 six-month-olds. All 29 intensity exports from the anonymized PLOS supplement were converted. The ZIP and original text files are omitted to avoid duplicating the signals. The maternal interaction ratings workbook (MACI.xlsx) is outside this recording subset. The separately restricted mother–infant videos are excluded.

## Source

Chen Zhao, Georgia Chronaki, Ingo Schiessl, Ming Wai Wan and Kathryn M. Abel (2019). S1 File, “Dataset.”, [Figshare version 1](https://plos.figshare.com/articles/dataset/Is_infant_neural_sensitivity_to_vocal_emotion_associated_with_mother-infant_relational_experience_/7778555/1), [DOI 10.1371/journal.pone.0212205.s001](https://doi.org/10.1371/journal.pone.0212205.s001). The supplement is licensed under Creative Commons Attribution 4.0 International (CC-BY-4.0). See LICENSE for the terms.

The [study](https://doi.org/10.1371/journal.pone.0212205) reports that 40 infants participated and 11 did not meet the minimum usable trial count because of motion. The supplement provides recordings for the final sample only.

## Task and timing

The task label `vocalemotion` denotes listening to angry, happy and neutral vocalizations. The exports lack trial-level emotion labels. Each of 28 events tables contains a single synchronization marker (`sync_marker_1` or `sync_marker_2`). The remaining recording has no events table. These codes cannot be used to assign emotion conditions.

The SNIRF model label “NTS” comes from the converter. The paper identifies the laboratory that built the instrument without giving a model name. The Biomedical Optics Research Laboratory at University College London built the continuous-wave system. Acquisition and nominal recording rates are both 10 Hz. The median sample interval is 0.1 s in each file, but individual intervals range from 0.001 to 1.067 s. Use the SNIRF time vectors for timing. Their first-to-last spans total 3.2014 hours. Each sidecar includes one additional nominal sample interval in RecordingDuration. The automated report in `derivatives/neuralreport/` estimates durations from sample counts and reader-derived rates, giving a slightly different total (3.1928 hours).

## Conversion and limitations

The converter treated four rows per sample as four detectors and the 24 intensity columns as alternating wavelengths for 12 sources. It retained the 12 source–detector pairs per hemisphere at 780 and 850 nm, yielding 48 amplitude channels. Counting intensity column pairs from zero, the converter used pairs 0, 1, 4, 5, 8 and 9 for the first two detector rows and pairs 2, 3, 6, 7, 10 and 11 for the last two. It assigned the first column of each pair to 780 nm and the second to 850 nm. The supplement lacks a column key. The detector order, source assignments and wavelength order are inferred and should be verified before estimating haemoglobin changes. Physical units and optode coordinates are unavailable.

Two leading rows in one export formed an incomplete cycle and were omitted. The conversion retained continuous intensities without filtering or averaging. Acquisition date and clock time are replaced by placeholders.

### Weak channels

We compared the median intensity and the variation (standard deviation) of each channel with the median channel of the same recording. In `sub-08` and `sub-36`, all 12 channels of detector D1 have less than 2% of the typical intensity and less than 1% of the typical variation. The same holds for S11_D3 780 in `sub-10`. These 25 channels are marked `bad`, with the reason in the channel tables.

Detector D1 also received little light in ten more infants: `sub-03`, `sub-05`, `sub-07`, `sub-10`, `sub-15`, `sub-16`, `sub-23`, `sub-26`, `sub-29` and `sub-49`. There, between 3 and 12 of its 12 channels have less than 2% of the typical intensity. Four more D3 channels in `sub-10`, and six D4 channels and one D1 channel in `sub-37`, are as weak. In S7_D3 780 and S12_D3 850 of `sub-10` and in all D1 channels of `sub-23`, the variation is below 1% as well. These channels are not marked, so check them before use.

## Recording revisions

The current tree contains 29 SNIRF files. The initial commit referenced 29 earlier objects for the same recordings. The optode correction replaced zero coordinates with NaN, changing all 29 file hashes. The older objects remain referenced by Git history and do not represent additional participants or sessions.

## Ethics

The Methods section of the study states “The UK National Health Service ethics committee approved the study (ref: 15/NW/0684), and mothers provided consent for their infant’s involvement.”

## Directory Layout

This repository follows standard BIDS organization:
- `dataset_description.json`, `participants.tsv`, `participants.json`, `README`, `CHANGES`, `LICENSE`
- `sub-*/nirs/` containing the 29 live `.snirf` recordings and sidecar JSON/TSV files
- `derivatives/neuralreport/` containing the regular-Git QC report

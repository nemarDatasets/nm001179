[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001179-blue)](https://doi.org/10.82901/nemar.nm001179)

# Manual, SAE L2 and SAE L3 driving on a test track: EEG, ERP, and self-report data

## What this dataset is

BIDS (raw) EEG dataset: Manual, SAE L2 and SAE L3 driving on a test track: EEG, ERP, and self-report data. This deposit contains 30 subjects (`sub-01`..`sub-30`), 0 sessions, and 30 continuous BrainVision EEG recordings for task `bosch`. Source record: https://data.mendeley.com/datasets/yyndyf8wxb/1.
This dataset contains empirical data collected in a study conducted in a prototype automated vehicle on a test track. Drivers experienced manual driving, SAE L2 and SAE L3 driving. Continuously, they were presented with a passive auditory oddball task employing two types of beep tones and novel environmental sounds. Their electroencephalography (EEG) was recorded using a 32-channel cap with active electrodes and digitalised with a 1000 Hz sampling frequency. Moreover, we administered the NASA-TLX and the Karolinska Sleepiness Scale after each experimental condition. Thirty participants joined the experiment.

This BIDS dataset contains 30 continuous BrainVision recordings (`sub-*/eeg/sub-*_task-bosch_eeg.{vhdr,vmrk,eeg}`), converted from source EEGLAB `.set` files without altering signal values. Each recording has 35 channels: 32 scalp EEG channels (`Fp1`..`Fp2`) and 3 accelerometer channels (`ACC_X`, `ACC_Y`, `ACC_Z`). All 35 channels are stored with `type=EEG` in `*_channels.tsv`, and `EEGChannelCount=35` in `*_eeg.json`. The recordings are sampled at 1000 Hz (`1000.0` Hz), with 93,678,757 samples and 26.021877 h total.


## Citation and contact

Nikol Figalova. "Manual, SAE L2 and SAE L3 driving on a test track: EEG, ERP, and self-report data". https://data.mendeley.com/datasets/yyndyf8wxb/1. This deposit is a signal-identical BIDS conversion of that release.

## Source
Upstream record: Manual, SAE L2 and SAE L3 driving on a test track: EEG, ERP, and self-report data, https://doi.org/10.17632/yyndyf8wxb.1 (CC-BY-4.0), retrieved 2026-12-05.

## What was converted
- Every EEG/physiological recording in EEGLAB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.

- The source recordings were EEGLAB `.set` files. NEMAR does not distribute MATLAB containers, so each was converted to BrainVision (`.vhdr/.vmrk/.eeg`, IEEE float32) with MNE-Python and pybv. Sample values agree with the source to float32 precision (largest relative difference 6.0e-08) and the 56,230 event markers inside the recorded samples were preserved.

## What was left out
Everything that is not a raw recording is not part of this deposit. See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `raw`) with BIDS sidecars without altering the underlying signal values. Sidecar sampling frequency: 1000.0 Hz.

## Ethics

Informed consent was obtained from all participants, who received a financial compensation of 90 EUR for their involvement. The study was conducted in accordance with the Declaration of Helsinki (arXiv:2306.08477, Section 4.1); no institutional ethics committee name or protocol number is reported in the source deposit or preprint.

## Licence and ethics status (2026-12-22)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- `EthicsApprovals`: informed consent was obtained from all participants, who received a financial compensation of 90 EUR for their involvement. The study was conducted in accordance with the Declaration of Helsinki (arXiv:2306.08477, Section 4.1); no institutional ethics committee name or protocol number is reported in the source deposit or preprint.

## Privacy and identifier screening

All 60 BrainVision `.vhdr`/`.vmrk` files were checked: 0 identifier findings and 0 fine-date findings. All 30 `.eeg` files were verified: 30 unique SHA-256 checksums, 26.021877 h total, 0 NaN/Inf values, and 0 flat channels.

## Directory layout

```text
LICENSE
README
CHANGES
dataset_description.json
participants.tsv
participants.json
.bidsignore
.gitignore
.gitattributes
.github/workflows/{bids-validation.yml,pr-merge.yml,version-check.yml}
.nemar/metadata.json
derivatives/neuralreport/{README.md,dataset_description.json,report.html,summary.json}
sub-01..sub-30/{sub-*_scans.tsv,eeg/*}
```

## At a glance

- 30 subjects (`sub-01`..`sub-30`), 0 sessions, 30 continuous BrainVision EEG recordings; task: `bosch`; device (sidecar): Brain Products; sampling 1000.0 Hz; 35 channels per recording; 93,678,757 samples (26.021877 h total); 56,230 events across all 30 `*_events.tsv` files. Event `value` uses the canonical 1..11 mapping. `sub-29` contains 8 of the 11 event types and omits `Comment/111`, `Comment/222`, and `Comment/333`. Every `sub-*_scans.tsv` has `acq_time=n/a`.
- `task-bosch` is a test-track driving study conducted at Robert Bosch GmbH, Renningen, Germany (Figalová et al., `arXiv:2306.08477`).

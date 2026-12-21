# MuscleTracker-Hand-Movement

Surface electromyography dataset from different movements of the hand using a portable and a non-portable device. — A Surface Electromyography (sEMG) database of hand movements.

## Overview
This dataset contains surface EMG recordings from the right arm of 30 subjects performing five hand movements. It has 825 BDF recordings in total: 445 BIOPAC MP36 recordings and 380 MioTracker portable recordings. Every recording has exactly 2 EMG channels sampled at 1001 Hz.

Dataset counts: 30 subjects, 0 BIDS sessions (there are no `ses-*` directories), 825 recordings, 1,650 EMG channels, and a 1001 Hz sampling frequency.

The BIDS conversion was made from the upstream repository at https://github.com/emoralesv/MuscleTracker-Hand-Movement, commit f045f6e3a851b29ba0aadd4177fc3e3cb008b16c. The dataset is licensed CC0-1.0.

BIDS mapping:
- sub-01..sub-30 zero-padded distinct persons.
- acq-biopac vs acq-miotracker for device.
- task: pronationext, flexion, extension, pronationflex, relaxation from m1..m5.
- run: repetition.

## Directory layout

```text
.
├── dataset_description.json
├── participants.tsv
├── participants.json
├── CHANGES
├── LICENSE
├── README
├── README.md
└── sub-01/ ... sub-30/ (30 subjects; no ses-* session directories)
    ├── sub-XX_scans.tsv
    └── emg/
        ├── *_emg.bdf
        ├── *_emg.json
        └── *_channels.tsv
```

Each subject directory contains one scans table and an `emg/` directory. The `emg/` directory contains the BDF recording and its JSON sidecar and channels table for each recording. There are no processing scripts or source archives in this dataset.

Recording hours header-measured: 0.87210 h across 825 recordings, mean 3.81s.

There are no `*_events.tsv` event tables in this dataset because each BDF file represents a single trial recording (~3.8s) without internal stimulus/event markers.

Channels are 2 EMG per recording, in V. BIOPAC values were retained in V; MioTracker values were converted from µV to V.

## Ethics and reference

This research was carried out in accordance with the Declaration of Helsinki. Protocol ID 0013 was reviewed and approved by the Institutional Review Board of Centro de Retina Médica y Quirúrgica (Research ethics committee CONBIOETICA-14-CEI-0003-2019, Ethics committee 18 CI 14 120057), and informed consent was obtained from all subjects.

Reference: Fuentes-Aguilar et al., *Data in Brief* 57 (2024), article 111079, https://doi.org/10.1016/j.dib.2024.111079.

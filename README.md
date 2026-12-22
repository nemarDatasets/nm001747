[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001747-blue)](https://doi.org/10.82901/nemar.nm001747)

# emoralesv/MuscleTracker-Hand-Movement

Surface EMG recordings of five hand movements using BIOPAC MP36 and MioTracker devices from 49 healthy participants.

## Overview

The peer-reviewed *Data in Brief* report (Fuentes-Aguilar et al., 2024) documents 49 final subjects (ages 18–37) in the released archive: 30 BIOPAC MP36 subjects (`sub-01` through `sub-30`) and 19 MioTracker subjects (`sub-31` through `sub-49`). The upstream GitHub overview states 58 subjects; the *Data in Brief* article reports 52 acquired subjects (30 BIOPAC MP36 and 22 MioTracker) and 49 retained after three MioTracker quality exclusions, and does not explain the 58 figure. The released dataset contains 49 subjects and 825 recordings.

The 30 BIOPAC subjects contribute 445 recordings: `sub-01` through `sub-29` have 15 each and `sub-30` has 10 after one discarded repetition. The 19 MioTracker subjects contribute 380 recordings, 20 each, remaining from 22 acquired subjects after 3 quality exclusions. The five movements are extension, flexion, pronation with extended fingers, pronation with flexed fingers, and relaxation.

`Metadata.csv` contains independent MioTracker participant IDs 1–19, mapped to `sub-31` through `sub-49`; BIOPAC participants `sub-01` through `sub-30` therefore have `n/a` anthropometrics. This follows the *Data in Brief* Limitations statement that anthropometric measurements were only available for subjects recorded with MuscleTracker/MioTracker (PMC11648142).

Dataset counts: exactly 49 subjects (`sub-01` through `sub-49`), 0 BIDS sessions, 825 BDF recordings, and 1,650 channel rows. Every recording has 2 channels (`channel_counts=[2]`), the sampling frequency is 1001.0 Hz, and total recording time is 0.8721 h.

The BIDS conversion was made from the upstream repository at https://github.com/emoralesv/MuscleTracker-Hand-Movement, commit f045f6e3a851b29ba0aadd4177fc3e3cb008b16c. The dataset is licensed CC0-1.0.

## Directory layout

```text
.
├── dataset_description.json
├── participants.tsv
├── participants.json
├── CHANGES
├── LICENSE
├── README
└── sub-01/ through sub-49/ (49 subjects; no ses-* session directories)
    ├── sub-XX_scans.tsv
    └── emg/
        ├── *_emg.bdf
        ├── *_emg.json
        └── *_channels.tsv
```

Each subject directory contains one scans table and an `emg/` directory. The `emg/` directory contains the BDF recording and its JSON sidecar and channels table for each recording.

Recording hours header-measured: 0.8721 h across 825 recordings, mean 3.81s.

There are no `*_events.tsv` event tables in this dataset because each BDF file represents a single trial recording (~3.8s) without internal stimulus/event markers.

Channels are 2 EMG per recording, in V. BIOPAC values were retained in V; MioTracker values were converted from µV to V.

## Ethics and reference

This research was carried out in accordance with the Declaration of Helsinki. Protocol ID 0013 was reviewed and approved by the Institutional Review Board of Centro de Retina Médica y Quirúrgica (Research ethics committee CONBIOETICA-14-CEI-0003-2019, Ethics committee 18 CI 14 120057), and informed consent was obtained from all subjects.

Reference: Fuentes-Aguilar et al., *Data in Brief* 57 (2024), article 111079, https://doi.org/10.1016/j.dib.2024.111079.

[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001735-blue)](https://doi.org/10.82901/nemar.nm001735)

# Post-intervention high-beta synchronization tracks stable-manifold alignment  during stick-balancing learning

**Source:** https://zenodo.org/records/23858574
**DOI:** 10.5281/zenodo.23858574
**License:** CC BY 4.0

## Overview

This is a **derivative** BIDS dataset containing preprocessed EEG data from 7 healthy participants who performed a virtual stick-balancing task. The original data was deposited by the Nomura Lab, Graduate School of Informatics, Kyoto University.

The data corresponds to the publication:
Shimokado et al., "Post-intervention high-beta synchronization tracks stable-manifold alignment during stick-balancing learning" (Neuroscience Letters).

## Conversion scope

Preprocessed EEG EEGLAB .set files for the **Control** and **Skilled** task conditions were converted to BIDS. Behavioral dynamics data (.csv files) and the Delayed/Noisy task conditions (which had no corresponding EEG files in the source) were not included.

263 EEG trial files across 7 subjects and 2 conditions converted; approximately 10.1 h of EEG recorded.

## Task labels

| task | description |
|------|-------------|
| control | Baseline parameters (Delta_a=0 s, sigma_a=0 Nm) |
| skilled | Post-learning performance (same parameters as Control) |

Runs correspond to individual trial files (trial01, trial02, ...).

## Preprocessing (applied by depositing authors)

1. Line noise attenuation at 60 Hz via PREP pipeline and channel interpolation
2. Band-pass filtering 1–70 Hz
3. Downsampling to 200 Hz
4. Extended Infomax ICA; retaining ICLabel Brain-classified components
5. Re-reference to robust average

Source acquisition parameters and raw recordings are not included in this deposit.

## Events

No `*_events.tsv` files are included in this release because each EEGLAB `.set` file in the upstream Zenodo deposit represents an individual stick-balancing trial without separate event-marker tables.

## File Layout

- `sub-01/` through `sub-07/`: per-participant `eeg/` directories containing 263 preprocessed EEGLAB `.set`/`.fdt` recordings (`sub-*_task-{control,skilled}_run-*_eeg.set`) and companion `*_eeg.json` sidecars (200 Hz, 60 Hz power line frequency, robust average reference).
- Root metadata: `dataset_description.json`, `participants.tsv`, `participants.json`, `CHANGES`, `LICENSE`, and `README`.

## Ethics

As documented in the associated study by Shimokado et al. (`https://doi.org/10.64898/2026.10.27.762123`), the experimental protocol was approved by the Ethics Committee of the Graduate School of Informatics, Kyoto University (approval no. `KUIS-ERA-2025-009`), and all participating healthy young adults provided written informed consent prior to participation.

## Citation

Nomura, T. (10.5281/zenodo.23858574). Post-intervention high-beta synchronization tracks stable-manifold alignment  during stick-balancing learning. Zenodo. https://doi.org/10.5281/zenodo.23858574

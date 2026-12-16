[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001428-blue)](https://doi.org/10.82901/nemar.nm001428)

# Inner speech in motor cortex and implications for speech neuroprostheses

## Overview

Processed derivative intracortical electrophysiological (`ieeg`) BIDS conversion of binned spike-band power recordings (`30.303 Hz, 40 Hz, 50 Hz, 100 Hz`) from four human BrainGate2 clinical trial participants (`sub-T12`, `sub-T15`, `sub-T16`, `sub-T17`), converted from Dryad (`doi:10.5061/dryad.gf1vhhn1j`, version `2`, `CC0-1.0`) and Kunz et al. (2025, *Cell*, `doi:10.1016/j.cell.2025.06.015`; preprint `doi:10.1101/2024.10.04.616375`).

Upstream Dryad `.mat` archives provide denoised, binned `spikePow` (`250 Hz` high-pass filtered spike-band power at `10 ms` / `100 Hz` or `20 ms` / `50 Hz`) and `binnedTX` threshold crossings rather than raw 30 kHz broadband voltages. Across all 69 `.mat` files (split by contiguous `blockNum` segments where present), this conversion packages **174 continuous BrainVision iEEG recordings** totaling **27.6143 header-measured hours** across 4 participants and 21 session dates.

## Scope: Converted vs Omitted

- **Converted**: All 69 neural `.mat` files across all 11 tasks (chittychittybangbang, conjunctiveCounting, interleavedVerbalBehaviors, isolatedVerbalBehaviors, sentenceData, seqRecallSpeech, seqRecallUninstructed3ElementArrow, seqRecallUninstructed3ElementLines, seqRecallUninstructedSingleArrow, seqRecallVerbalMemory, seqRecallVisualMemory), yielding 174 continuous `spikePow` BrainVision recordings (27.6143 h, 128, 256 Utah-array channels at 30.303 Hz, 40 Hz, 50 Hz, 100 Hz) with cortical array labels (`*_electrodes.tsv` `group`) and trial timing/cue `*_events.tsv`.
- **Omitted**: Secondary `binnedTX` threshold crossings, redundant per-trial `sentenceFeatures` snippets, `__MACOSX` resource-fork files, and the single example stimulus image (`example_image_cue_right_up_right.png`); 0 audio or video files exist in this release.

## Ethics

> Data from four participants, referred to as T12, T15, T16, and T17, are reported in this study, all of whom gave informed consent and were enrolled in the BrainGate2 Neural Interface System pilot clinical trial (ClinicalTrials.gov Identifier: NCT00912041, registered June 3, 2009). Approval for this pilot clinical trial was granted under an Investigational Device Exemption (IDE) by the US Food and Drug Administration (Investigational Device Exemption #G090003), as well as the Institutional Review Boards of Stanford University (protocol #52060), University of California Davis, Emory University (protocol #STUDY00003070), and VA Providence Healthcare System (IRB-2011-009).

Source: Kunz et al. (2025), *Cell*, `doi:10.1016/j.cell.2025.06.015` (`PMC`).

## Limitations

- Signals are binned `spikePow` (`units = n/a`) at `30.303 Hz, 40 Hz, 50 Hz, 100 Hz` (`10 ms` or `20 ms` bins depending on participant/session as stored in `binSize`). 3D stereotactic electrode coordinates are not provided (`x/y/z = n/a`), with array region names recorded in `*_electrodes.tsv`.

## At a glance

- 4 participants (`T12, T15, T16, T17`); 21 sessions; 174 continuous BrainVision iEEG recordings; 128, 256 channels at 30.303 Hz, 40 Hz, 50 Hz, 100 Hz; 27.6143 h total.

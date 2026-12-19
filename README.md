[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001594-blue)](https://doi.org/10.82901/nemar.nm001594)

# Data and code for "Cortical responses to balance perturbations persist without active postural control"

Derivative epoched scalp EEG from Experiment 1 of the balance-perturbation study, converted from the source's combined EEGLAB arrays to BrainVision binary_float32.

Source release: https://dataverse.nl/dataset.xhtml?persistentId=doi:10.34894/JTBIBW&version=1.1
Source DOI: https://doi.org/10.34894/JTBIBW, version 1.1.
License: CC-BY-NC-4.0.

Scope: the 10 participant arrays in Experiment1/Combined/EEG_all.mat are included, comprising 80 epochs per participant and 800 epochs total. The source MakeFigure3.m labels these array entries S1 through S10. The deposited labels exp1s01 through exp1s10 identify only those Experiment 1 participants. Experiment 2 is excluded; no identities are inferred across experiments. Per-participant MATLAB tables, EMG, kinematics, kinetics, figures and upstream analysis code are omitted.

Acquisition and deposited sampling rate: 2048 Hz. Each stored epoch contains 5120 samples, spanning -1 to 1.49951171875 seconds relative to the source epoch origin. Stored EEG channel counts range from 57 to 62, reflecting upstream channel removal from the original 64-channel acquisition. Channel names and order are copied from each EEGLAB chanlocs structure. Units are microvolts, consistent with the source MakeFigure2.m EEG plotting labels and EEGLAB representation. The source ref value 'common' is retained without inferring a more specific reference.

The associated paper describes upstream filtering, channel rejection, epoching, baseline correction and ICA cleaning. Conversion performs no further signal processing. Epochs are concatenated in stored order without padding for BrainVision storage; these are not uninterrupted continuous recordings. RecordingType is epoched, EpochLength is 2.5 seconds, and epoch boundaries are in events.tsv. Retained sample duration is 0.555555555556 hours (2000 seconds total); this is stored epoch duration, not original session duration.

task-balanceperturbations describes the source protocol, which includes active Balance Control and passive No-Control trials. Condition assignments are not inferred from epoch ordering. Numerical source markers are preserved. Native structures containing paths and other free text are not copied.

Related publication: https://doi.org/10.1113/JP290280
Ethics statement quoted from that publication: The experimental protocol conformed to the Declaration of Helsinki and was approved by the Medical Research Ethics Committee Erasmus Medical Centre (NL76700.078.21, 14‐04‐2021).

All retained values were checked for finiteness. Every export was read back to verify channel order, sample count, rate and numerical agreement; signal hashes were checked for duplicates.

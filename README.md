[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm000609-blue)](https://doi.org/10.82901/nemar.nm000609)

# Gerber et al. 2016 PLOS ONE S1 Data: single-contact ECoG picture-naming recording (patient 2)

This BIDS release contains a single-contact ECoG picture-naming recording from patient 2 (`sub-02`, right primary motor contact with beta rhythm, 692,000 samples = 692 s, `task-naming`), converted from the two-recording PLOS ONE S1 Data supplement (`https://doi.org/10.1371/journal.pone.0167351.s001`, Figshare `4310282` v1, `S1 Data.zip`, CC BY 4.0) of Gerber EM, Sadeh B, Ward A, Knight RT, Deouell LY. Non-Sinusoidal Activity Can Produce Cross-Frequency Coupling in Cortical Signals in the Absence of Functional Interaction between Neural Sources. PLoS ONE 2016;11(12):e0167351.

Only patient 2 is converted in this deposit (`sub-02`). The upstream S1 Data supplement holds two epilepsy patients' subdural ECoG recordings from Stanford. Patient 1 (right primary somatosensory contact with mu rhythm, image-category viewing task) is not converted here. Its recording is part of the source archive only.

Per Gerber et al. (2016), the signal was recorded with Tucker-Davis Technologies (TDT) at 3051.76 Hz, re-referenced to the common average, resampled to 1000 Hz, and high-pass filtered at 0.5 Hz; the contact showed no epileptic activity. Units are not stated in the source file (amplitudes are consistent with microvolts, written as µV).

Not converted: three further upstream files (one additional patient recording, one 60 s scalp EEG of a healthy subject, and one simulated pink-noise file), all kept in the source archive only.


## Citation and contact

Edden M. Gerber, Boaz Sadeh, Andrew Ward, Robert T. Knight, Leon Y. Deouell. "Non-Sinusoidal Activity Can Produce Cross-Frequency Coupling in Cortical Signals in the Absence of Functional Interaction between Neural Sources" (PLoS ONE 2016;11(12):e0167351), S1 Data (`https://doi.org/10.1371/journal.pone.0167351.s001`, Figshare `4310282` v1). This deposit is a signal-identical BIDS conversion of the patient 2 picture-naming ECoG recording from that supplement.

## Source and provenance

- Source supplement: PLOS ONE S1 Data of Gerber et al. (2016), DOI `10.1371/journal.pone.0167351.s001` (Figshare record `4310282` v1: https://plos.figshare.com/articles/dataset/Non-Sinusoidal_Activity_Can_Produce_Cross-Frequency_Coupling_in_Cortical_Signals_in_the_Absence_of_Functional_Interaction_between_Neural_Sources/4310282).
- Scope: patient 2 (`sub-02`) picture-naming ECoG recording only.
- Licence: CC BY 4.0 (explicitly listed on `10.1371/journal.pone.0167351.s001` / Figshare `4310282` v1).
- Dates in `sourcedata/` (archive record publication and modification stamps, not recording dates) are given to year-month precision only.

## Conversion

Packaged as BIDS iEEG (`DatasetType`: `raw`) in BrainVision format (`sub-02_task-naming_ieeg.{vhdr,vmrk,eeg}`) with BIDS sidecars without altering the underlying signal values (1 ECoG channel, 1000.0 Hz, 692.0 s).

## Directory layout

Files present at this commit:

```
.bidsignore                          BIDS validator ignore list
.gitignore
.github/workflows/                   bids-validation.yml, pr-merge.yml, version-check.yml
.nemar/metadata.json                 NEMAR deposit metadata
CHANGES                              version history
LICENSE                              CC-BY-4.0 license text
README                               this file
dataset_description.json             BIDS dataset metadata
participants.json                    column definitions for participants.tsv
participants.tsv                     one row per participant (1 row, sub-02)
code/
  README.md                          short description of the code/ folder
  conversion_report.json             per-recording conversion check results
  summary.json                       conversion summary (1 subject, 1 run)
sourcedata/figshare/
  download_checksums.json            checksum check of the downloaded source archive
  record.json                        source record metadata (Figshare API response)
sub-02/ieeg/
  sub-02_space-Other_coordsystem.json
  sub-02_space-Other_electrodes.tsv
  sub-02_task-naming_channels.tsv
  sub-02_task-naming_ieeg.json
  sub-02_task-naming_ieeg.vhdr
  sub-02_task-naming_ieeg.vmrk
  sub-02_task-naming_ieeg.eeg
```


## Licence and ethics status

- Licence recorded for this deposit: CC-BY-4.0 (explicitly listed as CC BY 4.0 on the source record `https://doi.org/10.1371/journal.pone.0167351.s001`, Figshare `4310282` v1).
- Ethics approvals recorded in dataset_description.json: UC Berkeley Committee on Human Research and Stanford Institutional Review Board; written informed consent (Gerber et al. 2016).

## At a glance

- 1 participant (`sub-02`); 1 recording (`sub-02_task-naming_ieeg`); 1 channel per recording (`ECOG_rM1`, 1 ECoG channel); task: naming; sampling rate 1000 Hz (`1000.0 Hz`).

Events
------
No *_events.tsv tables are included because the upstream single-contact ECoG recording does not provide separate event timing or marker tables.

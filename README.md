[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001299-blue)](https://doi.org/10.82901/nemar.nm001299)

# CRYPTO and PROVIDE EEG Data_Infants and Children

Preprocessed baseline EEG from the CRYPTO and PROVIDE cohorts of infants and children, converted from EEGLAB to BrainVision as a derivative.

## What this dataset is

BIDS derivative EEG dataset converted from upstream Mendeley deposit `CRYPTO and PROVIDE EEG Data_Infants and Children`. This deposit contains 226 participant(s); 226 EEG recording(s); task(s): baseline. Source record: https://data.mendeley.com/datasets/xc9vr5s52g/1.
These are the EEG baseline data used in the study on the association between stunting and EEG brain functional connectivity in Bangladeshi children. Xie et al. (2019) Growth faltering is associated with altered brain functional connectivity and cognitive outcomes in urban Bangladeshi children exposed to early adversity. BMC Medicine. https://doi.org/10.1186/s12916-019-1431-5 The data are in BIDS M/EEG format. Data with an ID < 2000 were collected for a cohort of 36-month-old toddlers, and those with an ID > 2000 were collected for a cohort of 6-month-old infants. The children were watching screen savers for 2 minutes.

This BIDS dataset contains 226 BrainVision recordings (converted from 226 upstream EEGLAB files) from 226 subject labels, 7.7 h of data in total (measured from the file headers).


## Citation and contact

Wanze Xie. "CRYPTO and PROVIDE EEG Data_Infants and Children". https://data.mendeley.com/datasets/xc9vr5s52g/1. This deposit is a BIDS conversion of that release (EEGLAB signals rewritten as float32 BrainVision, see below).

## Source
Upstream record: CRYPTO and PROVIDE EEG Data_Infants and Children, https://doi.org/10.17632/xc9vr5s52g.1 (version 1, CC-BY-4.0)
Associated publication: https://doi.org/10.1186/s12916-019-1431-5, retrieved 2026-12-06.
Participant scope: this conversion includes the 226 recordings deposited in the pinned source. The paper reports 260 initially recruited children and a final analysis sample of 210 (92 infants and 118 toddlers), after exclusions for missing measurements and insufficient clean EEG. Deposited recording count and analyzed participant count therefore differ; this conversion does not infer which individual recordings belong to the final analysis sample.

## What was converted
- Every EEG/physiological recording in EEGLAB format found in the upstream record, one BIDS recording per upstream file. Subject, session, task and run labels come from the upstream file and folder names.

- The source recordings were EEGLAB `.set` files (226 converted). NEMAR does not distribute MATLAB containers, so each was rewritten as BrainVision (`.vhdr/.vmrk/.eeg`, IEEE float32) with MNE-Python and pybv. Sample values agree with the source to float32 precision (largest relative difference 6.0e-08) and the 13781 event markers inside the recorded samples were preserved.

## What was left out
Original source containers and metadata are not redistributed as source files after conversion: 679 .tsv file(s); 227 .json file(s); 226 .set file(s); 2 .(no extension) file(s). See the upstream record above for those files. No per-subject demographics were added: `participants.tsv` lists the subject labels only.

## Conversion

Packaged as BIDS EEG (`DatasetType`: `derivative`) with BIDS sidecars with signal values preserved (EEGLAB sources to float32 precision). Sidecar sampling frequency: 500.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approval recorded verbatim in dataset_description.json from Xie et al., BMC Medicine 2019, doi:10.1186/s12916-019-1431-5: Ethical approval for the study was obtained from research review and ethics review committees at the International Centre for Diarrheal Disease Research, Bangladesh, and Institutional Review Boards at Boston Children’s Hospital and was in accordance with local guidelines and regulations.

## At a glance

- 226 participant(s); 226 EEG recording(s); task(s): baseline; device (sidecar): Electrical Geodesics Inc., Net Amps 300; sampling 500.0 Hz (signal values preserved, EEGLAB sources to float32 precision; details in Conversion above).

## Ethics

Verbatim from Xie et al. (2019, BMC Medicine, doi:10.1186/s12916-019-1431-5):

> Ethical approval for the study was obtained from research review and ethics review committees at the International Centre for Diarrheal Disease Research, Bangladesh, and Institutional Review Boards at Boston Children’s Hospital and was in accordance with local guidelines and regulations.

## Upstream processing
The original deposited EEGLAB history records `pop_basicfilter` band-pass filtering at 1–50 Hz with an eighth-order Butterworth filter. This processing predates the NEMAR conversion; the deposited signals are therefore a derivative. The paper reports acquisition at 500 Hz and the deposited files are also 500 Hz. Conversion added no filtering or resampling.

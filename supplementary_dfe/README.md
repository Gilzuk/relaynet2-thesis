# Supplementary study: decision-feedback equalization (December 2026)

[RelayNet_DFE_Thesis_Supplement.pdf](RelayNet_DFE_Thesis_Supplement.pdf) is a standalone, 8-page post-submission addendum.
It compares LMS, LS and decision-feedback equalizers with the thesis MLP relay on the thesis channel models.
It also covers arithmetic complexity and decision delay.

**It is not part of the submitted thesis.** `main.tex`, `chapters/`, `thesis.pdf` and every other file in this
repository are unchanged by it. This folder is the only addition.

## Data and code

The scripts and saved CSVs behind every table and figure are in the simulation repository:
[`Gilzuk/relaynet2` `supplementary/dfe_study/` at commit `c5d8370`](https://github.com/Gilzuk/relaynet2/tree/c5d8370553a332aa23be839b597a12e86941183d/supplementary/dfe_study).
That folder's README gives the run order, and each experiment is registered in `provenance_audit.py`.

On 12 December 2026 every experiment was rerun independently from those scripts:

- the fixed-ISI and no-training results reproduce byte for byte;
- in the composite and robustness runs, eight MLP rows differ by a single bit error each;
- no value quoted in this supplement changes.

Tables 1–3, the 3.22 and 3.95 BER ratios, and the S-4 paired interval were checked against the committed CSVs.

## Build

The PDF is committed as supplied (pdfTeX, 8 pages, A4; SHA-256
`cc650688c1c24948da280e98a7dd245623e5c8a88318a7b9e8bcf2605c7addf8`). Its LaTeX source was not supplied, so it
cannot be rebuilt here. The three figures can be regenerated as PDF from the committed data with
`generate_publication_figures.py` in the simulation repository.

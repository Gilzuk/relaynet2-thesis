# Supplementary study: decision-feedback equalization (December 2026)

A standalone, 8-page post-submission addendum to Gil Zukerman's October 2026 M.Sc. thesis. It compares LMS, LS and
decision-feedback equalizers with the thesis MLP relay on the thesis channel models, and covers arithmetic complexity
and decision delay. It is additional work completed in December 2026, **not a revision of the submitted thesis**.
`main.tex`, `chapters/`, `thesis.pdf` and every other thesis file are untouched; this folder is the only addition.
Do not append the supplement to the submitted PDF.

| File | What it is |
|---|---|
| `supplement.tex` | LaTeX source, as supplied by the author |
| `figures/{linear_isi,pilot_sweep,sensitivity}.pdf` | the three figures, as supplied |
| `supplement.pdf` | built here from the two above |

## Build

    pdflatex supplement.tex
    pdflatex supplement.tex

Built here with pdfTeX 1.40.25 (TeX Live 2023): 8 pages, and its text is identical to the author's own build.
pdfTeX reports one overfull line of 69 pt, in section 8 (Reproducibility), where a script name runs into the right
margin. It is left as supplied.

## Data and code

The scripts and saved CSVs behind every table and figure are in the simulation repository,
[`Gilzuk/relaynet2` `supplementary/dfe_study/`](https://github.com/Gilzuk/relaynet2/tree/claude/porting-md-file-l6xzsr/supplementary/dfe_study)
(first committed in `c5d8370`). Each experiment is registered in that repository's `provenance_audit.py`.
The figures can be regenerated from the committed data with `generate_publication_figures.py` there.
Regenerated copies differ from the supplied ones only in font rendering.

- **Reproduction.** On 12 December 2026 every experiment was rerun from those scripts.
  - The fixed-ISI and no-training results reproduce byte for byte.
  - In the composite and robustness runs, eight MLP rows differ by one bit error each.
  - No value quoted in this supplement changes. Tables 1–3, the 3.22 and 3.95 BER ratios and the S-4 paired interval
    were checked against the committed CSVs.
- **Fresh-draw validation of the damped DFE.** The supplement (p. S-5) calls the damped feedback ratios (0.3, 0.2)
  exploratory, because they were chosen on the test blocks. A validation pre-registered in `e1d8b40` then tested them,
  frozen, on 1000 new composite blocks (`48a9f0c`).
  - BER is 0.03832, against the exploratory 0.03835, so no selection optimism is detectable.
  - Against the hard MLP the paired difference is −0.01334, 95% CI [−0.01387, −0.01281].
  - On 200 new blocks for each of the 21 sensitivity conditions, every comparison kept its sign.
  - The supplement text itself is unchanged and still says "exploratory".

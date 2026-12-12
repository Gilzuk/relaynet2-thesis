# Decision-Feedback Equalization versus a Learned Relay on Two-Hop Links with Channel Memory

`paper.pdf` (17 pages) is a self-contained paper on the decision-feedback equalizer (DFE) work done
after the thesis. It starts where the thesis ends: the thesis's Chapter 8 lists decision-feedback
equalization among the "unmeasured alternatives", and this paper measures it. The thesis is cited
only for that starting point. Every channel, detector, training setting and protocol is defined in
the paper itself.

It replaces the two earlier documents as the one text to read. They stay unchanged, for the record:

- the DFE supplementary study, `../dfe_study/`, written as an addendum to the thesis;
- the fresh-draw validation note, `../dfe_validation/`.

The paper reports the same experiments and the same numbers, plus one experiment the earlier texts do
not have: a check of the pilot-free comparisons at 0 and 5 dB per hop on new draws (Section 5.5,
Tables 8 and 9), pre-registered like the confirmatory run. Two other things differ:

- the fixed DFE's damped ratios are presented as chosen on development blocks and then confirmed by
  the pre-registered test, rather than as exploratory;
- a few observations that the earlier texts did not state are added, all from the same committed data:
  - on the fixed ISI channel the MLP is better at 6 dB and below and the DFEs from 8 dB;
  - without compression the family-midpoint ratios beat the damped ones;
  - the cold-start DFE needs 200 pilots to draw level with the MLP.

## Contents

| Path | What it is |
|---|---|
| `paper.tex` | LaTeX source |
| `paper.pdf` | compiled paper |
| `figures/fig_*.pdf` | Figures 2–6 (Figure 1 is drawn in TikZ in the source) |
| `generated/tab_*.tex` | Tables 2–10 (Table 1, the information each detector uses, is written in the source) |
| `generated/paper_values.tex` | every other number the prose quotes, as `\pv...` macros |
| `generated/values.tex` | the fresh-draw validation numbers, as `\v...` macros (same file as the validation note's) |

`figures/` and `generated/` are byte-identical copies of `supplementary/dfe_study/paper/` in
`Gilzuk/relaynet2` (commit 7d58fc0), written by `make_paper_assets.py` from the committed outputs of the
study. No simulation number in `paper.tex` is typed by hand. The numbers quoted from the thesis
(1.8–2.3 dB, 12 dB, 20 and 5 pilots, and the Chapter 8 quotations) are from its October 2026 PDF.

## Build

```
pdflatex -no-shell-escape paper.tex
pdflatex -no-shell-escape paper.tex
```

Built here with TeX Live 2023 (pdfTeX 1.40.25): no overfull boxes and one loosely spaced (underfull)
line. Building does not rerun any simulation.

## Provenance

- Simulations and data: `Gilzuk/relaynet2`, `supplementary/dfe_study/`. The README there gives the run
  order and the software versions.
- Pre-registered protocol of the confirmatory run: e1d8b40, committed and pushed before the run.
  Results: 48a9f0c.
- Low-SNR check (0 and 5 dB): protocol 4309725, committed and pushed before the run; results 1d3f402.
- Paper assets: 5b8e5a5, extended for the low-SNR check in 7d58fc0. They are registered in that repository's `provenance_audit.py`, which passes.

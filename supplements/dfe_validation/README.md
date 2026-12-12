# Fresh-draw validation of the fixed damped DFE: standalone note

`note.pdf` (8 pages) reports the pre-registered test of the fixed DFE feedback ratios
(0.3, 0.2) on channel realizations that played no part in choosing them. It is a separate
document. The DFE supplementary study (`supplements/dfe_study/` on branch
`claude/dfe-supplement`) and the submitted thesis are not changed by it, and this branch
touches nothing outside `supplements/dfe_validation/`.

## Contents

| Path | What it is |
|---|---|
| `note.tex` | LaTeX source |
| `note.pdf` | compiled note |
| `figures/fig_{blocks,grid,sweep}.pdf` | Figures 1-3 |
| `generated/tab_{part_a,tests,sweep}.tex` | Tables 1-3 |
| `generated/values.tex` | every number the prose quotes from the run, as `\newcommand` macros |

`figures/` and `generated/` are byte-identical copies of
`supplementary/dfe_study/validation_note/` in `Gilzuk/relaynet2` (commit 066b4db), written
by `make_validation_note_assets.py` from the committed outputs of the validation run. No
number from the run is typed by hand in `note.tex`. The few values quoted from the
supplement (0.10177, 0.03756, and the 50-block test seeds) are cited as such.

## Build

```
pdflatex -no-shell-escape note.tex
pdflatex -no-shell-escape note.tex
```

Built here with TeX Live 2023 (pdfTeX 1.40.25): no overfull boxes; three loosely spaced (underfull)
lines, two of them in the reference list. The build
does not rerun any simulation.

## Provenance

- Protocol: `validate_damped_dfe.py`, committed and pushed in `Gilzuk/relaynet2` e1d8b40
  before the fresh run.
- Results: 48a9f0c.
- Note assets: 066b4db.

All three are registered in that repository's `provenance_audit.py`.

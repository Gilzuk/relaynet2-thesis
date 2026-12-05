# Thesis excerpts for the defense slides

Each `pNNN.pdf` is pages NNN to NNN+3 of [`thesis.pdf`](../thesis.pdf) at commit
1d78b864b09a07bb4cd24cb4fdfcc821a021dd95, so a link from the defense slides opens at the
referenced page in every PDF viewer. (Safari, including on iPhone, ignores `thesis.pdf#page=N`.)

Generated with `pdftocairo -pdf -f NNN -l NNN+3 thesis.pdf pNNN.pdf` (poppler). Checked against the
original: the pages render the same, and the text of every first page matches, apart from the
Unicode mapping of a few math glyphs (√, Σ, a hyphenation mark). Content is unchanged; these are
copies, not a new version of the thesis.

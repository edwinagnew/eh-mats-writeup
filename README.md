# A Mechanistic Foundation for the Elicitation Hypothesis

Edwin Agnew (MATS), Lee Sharkey (Goodfire)

- [`paper.pdf`](paper.pdf): the paper (preprint).
- [`poster.pdf`](poster.pdf): the MATS Symposium poster.

## Building from source

- Paper: in `paper/`, run `pdflatex main.tex` twice (the bibliography is included as `main.bbl`; `refs.bib` is
  there too if you want to run `bibtex`).
- Poster: in `poster/`, run `pdflatex poster.tex` twice. It uses the `librebaskerville` and `carlito` font
  packages and falls back to Times and Helvetica when they are missing. It also reads one figure from
  `../paper/figures/`.

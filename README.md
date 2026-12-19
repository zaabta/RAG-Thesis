# RAG-Thesis

Modular LaTeX source for the existing master's thesis. This change reorganizes the draft without changing its academic content or title.

## Build
Install a full TeX Live distribution (MacTeX on macOS) with pdfLaTeX, latexmk, Turkish and English Babel support, TikZ/tikz-cd, geometry, amsmath/amssymb, multicol, booktabs, longtable, array, microtype and hyperref. From the repository root:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error main.tex
```

The output is `main.pdf`. Clean auxiliaries with `latexmk -c main.tex`.

## Structure
- `main.tex`: preamble, bilingual abstracts, contents and chapter inputs.
- `chapters/`: six original sections, kept in their original order.
- `bibliography/references.tex`: existing printed bibliography, unchanged.
- `references.bib`: migration inventory transcribed from the existing list; not independently verified and not used for typesetting yet. Verify each entry and convert the existing literal author/year citations to citation commands before switching to BibTeX/BibLaTeX.
- `appendices/appendix.tex`: existing appendix.

## Before submission
The original draft's claimed experimental results and citations are preserved for review, **not validated by this restructuring**. Confirm datasets, configurations, raw measurements and calculations; replace unsupported claims with measured results or clearly identified planned experiments. Verify all references against their primary sources, resolve duplicate entries and use the university's thesis template and AI disclosure requirements. Do not publish confidential company data or source code.

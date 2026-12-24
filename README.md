# RAG-Thesis

Master's thesis in Turkish with 14 sections, bilingual abstracts, automatic contents, tables and figures lists, terminology lists, bibliography and synthetic evaluation appendices.

## Build

Install MacTeX or a full TeX Live distribution. From the repository root:

```sh
latexmk -pdf -interaction=nonstopmode -halt-on-error -file-line-error main.tex
```

Output: `main.pdf`. GitHub Actions builds the same document on `thesis/latex-restructure`.

## Submission checks

The presentation layout is based on Istanbul Nişantaşı University's [2024 thesis writing guide](https://lee.nisantasi.edu.tr/wp-content/uploads/2024/12/aTEZ-YAZIM-KILAVUZU-2024-1.pdf). The PDF is a supervisor-review copy until the author confirms the official department, advisor name/title, exact institutional template, required approval/ethics pages and AI-use disclosure. The portable pdfLaTeX font is Times-compatible rather than guaranteed Microsoft Times New Roman. No signed declaration, approval or jury decision is asserted.

- `chapters/`: fourteen author-approved sections.
- `bibliography/references.tex`: printed author–date bibliography; unused legacy entries archived. The old `references.bib` is a historical inventory and is not compiled.
- `appendices/appendix.tex`: explicitly synthetic test examples and proposed record template.
- `research-archive/`: historical drafts, excluded from rendering.
- Chapter 13 reports only the documented archived experiments; current-architecture end-to-end evaluation is not claimed.

Before formal submission, the author must confirm the institution's current formatting and integrity policy, independently review every cited claim and approve the academic content. Do not publish confidential company data or source code.

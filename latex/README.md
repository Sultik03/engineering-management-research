# Managing Generative AI Adoption in Software Engineering

This project contains the Engineering Management report on developer productivity, code quality, and project performance. The manuscript, four tables, and title-page fields are in [final_report.tex](final_report.tex). The 28 sources are in [references.bib](references.bib).

## Editing

Replace the six bracketed values at the top of the manuscript. Keep the two source files together and save them in UTF-8. Use `\textcite{peng2023}` for a narrative citation and `\parencite{peng2023}` for a parenthetical citation. The document generates the APA 7 reference list, section numbers, table numbers, cross-references, and PDF bookmarks automatically.

## Overleaf

Upload the source ZIP as a new project or add both files to a blank project. Set the main document to `final_report.tex`, choose **XeLaTeX**, and recompile. The bibliography uses Biber. A current TeX Live distribution provides the TeX Gyre Termes fonts and the APA style.

## Local build

Run the following command from the folder containing both source files.

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error final_report.tex
```

With a manual build, run XeLaTeX once, Biber once, then XeLaTeX twice.

```sh
xelatex final_report.tex
biber final_report
xelatex final_report.tex
xelatex final_report.tex
```

The build produces `final_report.pdf`. Check the final log for unresolved citations or references after editing. The original build used TeX Live 2026 and Biber 2.24.

# Engineering Management report in the BIT template

The main document is [final_report.tex](final_report.tex). It contains the cover, abstract, linked contents, seven chapters, four editable tables, and an appendix with the seven search strings from the review log. [references.bib](references.bib) contains all 28 cited works.

## Before submission

Edit the six bracketed fields near the top of `final_report.tex` for your name, student number, class, department, email, and submission date. Escape special characters such as underscores with `\_`. Keep both cover PDFs in the `Figures` folder.

Use `\textcite{peng2023}` for a narrative citation or `\parencite{peng2023}` for a parenthetical citation. Biber generates the APA 7 reference list. Page links in brackets take readers back to each citation. To print without colored links, uncomment `\hypersetup{hidelinks}` in the preamble.

## Overleaf

Upload `latex_project.zip` as a new project. Choose **XeLaTeX** and set **final_report.tex** as the main document. Recompile. The project uses Biber and the TeX Gyre Termes and Heros fonts. It needs no shell escape.

## Local build

Use a TeX Live installation with XeLaTeX, latexmk, Biber, biblatex-apa, and the TeX Gyre fonts. Run this command from the directory containing `final_report.tex`.

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error final_report.tex
```

For a manual build, run these commands in order.

```sh
xelatex final_report.tex
biber final_report
xelatex final_report.tex
xelatex final_report.tex
```

The output is `final_report.pdf`. This edition used TeX Live 2026 and Biber 2.24. Recheck page breaks, references, and the title page after editing.

## Template credit

Charlie Li adapted the [BIT report template](https://github.com/CharlieLeee/BIT-Report-LaTeX) from STIMA. The BIT seal and wordmark come from the English template’s [Figures folder](https://github.com/CharlieLeee/BIT-Report-LaTeX/tree/master/English%20template/Figures). The upstream MIT notice is in [TEMPLATE-LICENSE](TEMPLATE-LICENSE).

This edition uses the template’s A4 book layout and chapter numbering. It adjusts the cover spacing for the full research title, darkens the link colors for printing, and uses APA 7 author–date citations. The sample Creative Commons declaration is omitted. The template notice applies to the template and grants no license to the research text.

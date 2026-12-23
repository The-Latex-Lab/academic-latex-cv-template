# Academic CV template in LaTeX

A multi-page academic CV in one `.tex` file, for PhD students, postdocs and faculty. Dates are on the left. It has sections for appointments, education, publications, grants, awards, teaching, talks, service and skills.

[![Open in Overleaf](docs/open-in-overleaf.svg)](https://www.overleaf.com/docs?engine=pdflatex&snip_uri=https://raw.githubusercontent.com/The-Latex-Lab/academic-latex-cv-template/main/cv.tex)

[Example PDF](cv.pdf) · [cv.tex](cv.tex) · [Fill it in online, no LaTeX needed](https://thelatexlab.com/latex-resume/academic-latex-cv-template/)

<a href="cv.pdf"><img src="preview.webp" alt="First page of the example CV" width="560"></a>

## Use it

- **On Overleaf:** the button above opens a copy in your own Overleaf account.
- **On your computer:** with TeX Live, MiKTeX or MacTeX:

  ```bash
  git clone https://github.com/The-Latex-Lab/academic-latex-cv-template.git
  cd academic-latex-cv-template
  pdflatex cv.tex
  ```

- **Without LaTeX:** [fill in a form](https://thelatexlab.com/latex-resume/academic-latex-cv-template/) on our site and download the PDF. What you type stays in your browser.

## Change it

**A4 paper.** Replace both `letterpaper` options near the top with `a4paper`.

**Add a position or a degree.** Copy this into a section, between `\begin{tllacad}{\tllentrygap}` and `\end{tllacad}`:

```latex
\item[{\tllacadleft{2023 -- Present}}]
\textbf{Assistant Professor}\par
\textit{Your University, Department of Biology}, City\par
\begin{tllbullets}
  \item What you did
\end{tllbullets}
```

**Add a publication.** Each one is an `\item[]` line, with your own name in bold:

```latex
\item[] \textbf{Doe, J.} and Osei, M. (2024). Title of the paper. \textit{Journal Name}, 9(1), 33-51.
```

If your publications are in a `.bib` file, [BibTeX to APA](https://thelatexlab.com/bibtex-to-apa/) writes them out as references you can paste in.

**Change the date column.** Its width is `\setlength{\tllacadcol}{1.05in}`.

**Remove a section.** Delete it from its `\section` line to its `\end{tllacad}`.

## Good to know

- One file and common packages only (`geometry`, `titlesec`, `enumitem`, `hyperref`, `lmodern`), so there is no class file to install.
- Compile it with pdfLaTeX.
- Long entries and long publication lists continue on the next page.
- The text in the PDF can be searched and copied, accents included.
- John Doe and the details in the example are placeholders.

## More templates

- [LaTeX resume builder](https://github.com/The-Latex-Lab/latex-resume-builder): this template and six others, with the code of the online editor
- [LaTeX resume and CV templates](https://thelatexlab.com/latex-resume/) on our site
- [LaTeXdiff online](https://thelatexlab.com/latexdiff-online/): see what changed between two versions of your CV

## Licence

MIT ([LICENSE](LICENSE)). Made by [TheLaTeXLab](https://thelatexlab.com/). The licence doesn't cover our name or logo ([TRADEMARKS.md](TRADEMARKS.md)).

Found a problem? [Open an issue](https://github.com/The-Latex-Lab/academic-latex-cv-template/issues) with the smallest `.tex` file that shows it, and made-up details.

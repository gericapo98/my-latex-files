# my-latex-templates

A personal collection of ready-to-use LaTeX templates. Each folder is
self-contained — copy it, rename the `.tex`, and start writing.

## Templates

| Folder | File | Use for |
| --- | --- | --- |
| [`article/`](article/article.tex) | `article.tex` | General-purpose single-column article |
| [`academic-paper/`](academic-paper/paper.tex) | `paper.tex` + `references.bib` | Two-column conference/journal paper with BibTeX |
| [`beamer-presentation/`](beamer-presentation/presentation.tex) | `presentation.tex` | Slides (16:9 Beamer) |
| [`cv-resume/`](cv-resume/cv.tex) | `cv.tex` | One-page CV / résumé |
| [`cover-letter/`](cover-letter/cover-letter.tex) | `cover-letter.tex` | Cover / motivation letter |
| [`homework/`](homework/homework.tex) | `homework.tex` | Problem sets with a `problem` environment |
| [`report/`](report/report.tex) | `report.tex` | Multi-chapter report / lab report with title page |
| [`lecture-notes/`](lecture-notes/notes.tex) | `notes.tex` | Notes with theorem/definition environments |
| [`thesis/`](thesis/thesis.tex) | `thesis.tex` | Thesis / dissertation (book class) |

## Compiling

Most templates compile with a single `pdflatex` run:

```sh
pdflatex article.tex
```

Templates with a bibliography or a table of contents need the usual
multi-pass sequence:

```sh
pdflatex paper.tex
bibtex   paper          # only if using references.bib
pdflatex paper.tex
pdflatex paper.tex
```

Or just use `latexmk`, which figures out the passes for you:

```sh
latexmk -pdf paper.tex
```

## Notes

- All templates target a standard TeX Live / MiKTeX install. The `cv-resume`
  template uses `fontawesome5` for contact icons — remove that package (and
  the `\fa...` commands) if it isn't installed.
- Build artifacts (`.aux`, `.log`, `.pdf`, …) are ignored via `.gitignore`.

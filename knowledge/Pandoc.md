---
created: "2026-09-07"
---

# Pandoc

## Convertir au propre un markdown en pdf 

```tex
\usepackage{float}
\let\origfigure\figure
\let\endorigfigure\endfigure
\renewenvironment{figure}[1][2] {
    \expandafter\origfigure\expandafter[H]
} {
    \endorigfigure
}
```

```bash
pandoc <markdown-file>.md -o <pdf-file>.pdf -V geometry:margin=2cm -H header.tex
```
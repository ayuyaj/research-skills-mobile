# LaTeX templates and error guide

## Template: report or paper (`article`)

```latex
\documentclass[11pt,a4paper]{article}
\usepackage[margin=2.5cm]{geometry}
\usepackage{amsmath}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{siunitx}
\usepackage[style=authoryear]{biblatex} % or style=numeric, apa (needs biber)
\addbibresource{references.bib}
\usepackage{hyperref}                   % load last

\title{Effect of Light Duration on Bean Seedling Growth}
\author{Student Name}
\date{\today}

\begin{document}
\maketitle

\begin{abstract}
One paragraph: aim, method, main result, conclusion.
\end{abstract}

\section{Introduction}
Background and aim. Earlier work \parencite{key2020} showed ...

\section{Method}
Seedlings were grown for \SI{14}{\day} under \SI{6}{\hour} or \SI{12}{\hour} of light.

\section{Results}
Mean heights are shown in Table~\ref{tab:heights} and Figure~\ref{fig:growth}.

\begin{table}[htbp]
  \centering
  \caption{Mean seedling height after 14 days.}
  \label{tab:heights}
  \begin{tabular}{lS[table-format=2.1]S[table-format=1.1]}
    \toprule
    {Light per day} & {Mean height (cm)} & {SD (cm)} \\
    \midrule
    6 h  & 8.4  & 1.2 \\
    12 h & 11.9 & 1.5 \\
    \bottomrule
  \end{tabular}
\end{table}

\begin{figure}[htbp]
  \centering
  \includegraphics[width=0.8\linewidth]{growth-plot.png}
  \caption{Seedling height over time for each light condition.}
  \label{fig:growth}
\end{figure}

The growth rate was modelled as
\begin{equation}
  h(t) = h_0 + r t,
  \label{eq:growth}
\end{equation}
where $h_0$ is the starting height and $r$ the daily growth rate.

\section{Discussion}
...

\printbibliography
\end{document}
```

The numbers in the table are placeholders for layout only; replace them with the student's data.

For BibTeX with `natbib` instead: replace the biblatex lines with `\usepackage{natbib}` and, before `\end{document}`, `\bibliographystyle{plainnat}` and `\bibliography{references}`; cite with `\citep{}` and `\citet{}`.

## BibTeX entry patterns

```bibtex
@article{key2020,
  author  = {Surname, Given and Surname2, Given2},
  title   = {Title of the Article},
  journal = {Journal Name},
  year    = {2020},
  volume  = {12},
  number  = {3},
  pages   = {45--67},
  doi     = {10.xxxx/xxxxx}
}

@book{key2019,
  author    = {Surname, Given},
  title     = {Book Title},
  publisher = {Publisher},
  year      = {2019}
}

@online{key2023,
  author  = {Organisation Name},
  title   = {Page Title},
  url     = {https://example.org/page},
  urldate = {2023-05-01},
  year    = {2023}
}
```

Fill these only with details from a real source. Leave a field out, or write `note = {TO CHECK}`, rather than guessing.

## Slides skeleton (`beamer`)

```latex
\documentclass{beamer}
\usetheme{default}
\title{Talk Title}
\author{Student Name}
\begin{document}
\frame{\titlepage}
\begin{frame}{Question}
  \begin{itemize}
    \item One idea per bullet
  \end{itemize}
\end{frame}
\end{document}
```

## Common compile errors

| Message (start) | Usual cause | Fix |
|---|---|---|
| `Undefined control sequence` | Misspelt command, or command from a package not loaded | Check spelling; add the package (e.g. `\SI` needs `siunitx`) |
| `Missing $ inserted` | Maths symbol (`_`, `^`, `\alpha`) outside maths mode, or unescaped `_` in text | Wrap in `$...$` or write `\_` |
| `Missing } inserted` / `Extra }, or forgotten $` | Unbalanced braces or dollar signs | Count braces on the reported line and the lines just above |
| `Environment xyz undefined` | Typo in `\begin{}` or package missing | Fix name or load package (`align` needs `amsmath`) |
| `\begin{x} ended by \end{y}` | Environments closed in the wrong order or one left open | Match every begin with its end, innermost first |
| `File 'name.png' not found` | Image not uploaded, wrong name, or wrong case (`Name.PNG` vs `name.png`) | Upload and match the name exactly, including folder |
| `Misplaced alignment tab character &` | `&` in normal text, or too many `&` in a table row | Use `\&` in text; one fewer `&` than the number of columns per row |
| `Extra alignment tab has been changed to \cr` | More cells in a row than columns declared | Add a column to the spec or remove a cell |
| `There's no line here to end` | `\\` on an empty line or straight after a heading | Remove it; use a blank line for a new paragraph |
| `Option clash for package x` | Package loaded twice with different options | Load once, combining options |
| `Citation 'key' undefined` (warning) | Key missing from .bib, or bibliography not yet processed | Check key spelling; recompile (bibliography tool must run) |
| `Reference 'label' undefined` (warning) | Label missing or only one compile so far | Check `\label`; recompile twice |
| `Overfull \hbox` (warning) | Line too long: long word, URL or wide table | Allow hyphenation, use `\url{}`, resize the table, or ignore if tiny |
| `Unicode character ... not set up for use with LaTeX` | Special symbol pasted from Word (e.g. µ, −, smart quotes) under pdfLaTeX | Replace with a LaTeX command (`\si{\micro\metre}`, `$-$`) or compile with XeLaTeX |

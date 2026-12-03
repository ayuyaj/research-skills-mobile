# TikZ pattern library

All patterns use the shared preamble. Put each `tikzpicture` between `\begin{document}` and `\end{document}`. Delete libraries you do not use.

## Shared preamble and styles

```latex
\documentclass[tikz,border=4pt]{standalone}
\usepackage{amsmath,amssymb}
\usetikzlibrary{positioning,arrows.meta,fit,backgrounds,shapes.geometric,shadows,calc}

% Colour-blind-safe colours (Okabe-Ito)
\definecolor{cblue}{HTML}{0072B2}
\definecolor{corange}{HTML}{E69F00}
\definecolor{cgreen}{HTML}{009E73}
\definecolor{cred}{HTML}{D55E00}
\definecolor{cpurple}{HTML}{CC79A7}
\definecolor{csky}{HTML}{56B4E9}

\tikzset{
  block/.style={draw=#1, fill=#1!15, thick, rounded corners=2pt,
                minimum width=2.2cm, minimum height=0.9cm, align=center,
                font=\small},
  block/.default=gray,
  arrow/.style={-{Stealth[length=2.5mm]}, thick},
  skip/.style={-{Stealth[length=2mm]}, dashed, gray},
  layer/.style={draw=#1, fill=#1!30, minimum width=4mm, inner sep=0pt},
  layer/.default=gray,
  neuron/.style={circle, draw=#1, fill=#1!20, minimum size=6mm, inner sep=0pt},
  neuron/.default=gray,
  conn/.style={-{Stealth[length=1.5mm]}, gray!70},
  op/.style={circle, draw, thick, inner sep=1pt, font=\small},
  lbl/.style={font=\scriptsize}
}

\begin{document}
% paste one tikzpicture here
\end{document}
```

## Block diagram (pipeline)

```latex
\begin{tikzpicture}[node distance=8mm and 12mm]
  \node[block=cblue]              (in)  {Input\\image};
  \node[block=corange, right=of in]  (enc) {Encoder};
  \node[block=cpurple, right=of enc] (z)   {$z$};
  \node[block=cgreen, right=of z]    (dec) {Decoder};
  \node[block=cblue, right=of dec]   (out) {Output\\mask};
  \draw[arrow] (in) -- (enc);
  \draw[arrow] (enc) -- (z);
  \draw[arrow] (z) -- (dec);
  \draw[arrow] (dec) -- (out);
\end{tikzpicture}
```

Branch: place a node `below=of enc` and draw `\draw[arrow] (enc) -- (aux);`. Merge: draw two arrows into one node, or into an `op` node.

## Encoder-decoder with skip connections

Bar height suggests feature-map size; labels under bars give channel counts (replace with real values).

```latex
\begin{tikzpicture}
  % --- encoder ---
  \node[layer=cblue, minimum height=3.0cm]                (e1) {};
  \node[layer=cblue, minimum height=2.2cm, right=6mm of e1] (e2) {};
  \node[layer=cblue, minimum height=1.4cm, right=6mm of e2] (e3) {};
  % --- bottleneck ---
  \node[layer=cpurple, minimum height=0.8cm, right=6mm of e3] (b) {};
  % --- decoder ---
  \node[layer=corange, minimum height=1.4cm, right=6mm of b]  (d3) {};
  \node[layer=corange, minimum height=2.2cm, right=6mm of d3] (d2) {};
  \node[layer=corange, minimum height=3.0cm, right=6mm of d2] (d1) {};
  % --- main flow ---
  \foreach \src/\dst in {e1/e2, e2/e3, e3/b, b/d3, d3/d2, d2/d1}
    \draw[arrow] (\src) -- (\dst);
  % --- skip connections ---
  \draw[skip] (e1.north) -- ++(0,0.4) -| (d1.north);
  \draw[skip] (e2.north) -- ++(0,0.4) -| (d2.north);
  \draw[skip] (e3.north) -- ++(0,0.4) -| (d3.north);
  % --- labels ---
  \foreach \nm/\ch in {e1/64, e2/128, e3/256, b/512, d3/256, d2/128, d1/64}
    \node[lbl, below=1mm of \nm] {\ch};
  \node[lbl, above=9mm of e1.north] {Encoder};
  \node[lbl, above=9mm of d1.north] {Decoder};
\end{tikzpicture}
```

## Layered network (fully connected)

```latex
\begin{tikzpicture}
  \foreach \i in {1,...,3} \node[neuron=cblue]   (I\i) at (0,-\i)      {};
  \foreach \j in {1,...,4} \node[neuron=corange] (H\j) at (2,-\j+0.5)  {};
  \foreach \k in {1,2}     \node[neuron=cgreen]  (O\k) at (4,-\k-0.5)  {};
  \foreach \i in {1,...,3} \foreach \j in {1,...,4} \draw[conn] (I\i) -- (H\j);
  \foreach \j in {1,...,4} \foreach \k in {1,2}     \draw[conn] (H\j) -- (O\k);
  \node[lbl, above=3mm of I1] {Input};
  \node[lbl, above=3mm of H1] {Hidden};
  \node[lbl, above=3mm of O1] {Output};
\end{tikzpicture}
```

To change layer sizes, edit the `{1,...,n}` ranges and shift the y offsets so each column stays centred (here all columns centre on y = −2).

## Training loop

```latex
\begin{tikzpicture}[node distance=10mm and 16mm]
  \node[block=cblue]                 (data)  {Training\\data};
  \node[block=corange, right=of data] (model) {Model};
  \node[block=cred, right=of model]   (loss)  {Loss};
  \node[block=cgreen, below=of loss]  (opt)   {Optimiser};
  \draw[arrow] (data) -- node[lbl, above] {batch} (model);
  \draw[arrow] (model) -- node[lbl, above] {prediction} (loss);
  \draw[arrow] (loss) -- node[lbl, right] {gradients} (opt);
  \draw[arrow] (opt) -| node[lbl, pos=0.25, below] {update weights} (model);
\end{tikzpicture}
```

## Grouping frame

Add after the grouped nodes exist. Needs `fit` and `backgrounds`.

```latex
  \begin{scope}[on background layer]
    \node[draw=gray, dashed, rounded corners, inner sep=3mm,
          fit=(enc)(z)(dec), label={[lbl]above:Autoencoder}] (grp) {};
  \end{scope}
```

The frame is a node (`grp`), so arrows can point to it: `\draw[arrow] (grp) -- (out);`.

## Icons

```latex
% Database (needs shapes.geometric)
\node[cylinder, shape border rotate=90, aspect=0.25, draw=cblue, fill=cblue!15,
      minimum height=1.1cm, minimum width=0.9cm] (db) {Data};

% Stacked feature maps (needs shadows)
\node[draw=corange, fill=corange!20, minimum size=1cm,
      double copy shadow={shadow xshift=3pt, shadow yshift=3pt}] (fm) {};

% Sum and concatenation operators
\node[op] (sum) {$+$};
\node[op] (cat) {$\oplus$};

% Trapezium for an encoder that narrows (needs shapes.geometric)
\node[trapezium, trapezium angle=70, shape border rotate=270, draw=cblue,
      fill=cblue!15, minimum height=1.2cm, align=center] (encT) {Encoder};

% Midpoint label between two nodes (needs calc)
\node[lbl] at ($(enc)!0.5!(dec)$) {latent};
```

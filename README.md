# Five-summand secp256k1 algorithm reconstruction

This directory contains a LaTeX document reconstructing the algorithm discussed in the supplied four-page summary. It describes the implicit hash factor bases, Boolean tensor relation finding, bipartite cycle elimination, sparse moment recovery, conditional asymptotic complexity, and concrete secp256k1 cost caveats.

The document is a surmised reconstruction, not the unpublished manuscript itself and not a claim of a practical secp256k1 break.

## Files

- `reconstructed-five-summand-algorithm.tex`: LaTeX source.
- `reconstructed-five-summand-algorithm.pdf`: compiled document.
- `source/`: supplied summary pages. See [source/README.md](source/README.md) for their provenance and copyright notice. These files are not needed to build the PDF.

## Install dependencies on Debian

```sh
sudo apt-get update
sudo apt-get install -y --no-install-recommends \
  texlive-latex-base \
  texlive-latex-recommended \
  texlive-fonts-recommended \
  lmodern
```

For optional PDF metadata inspection and page rendering, also install:

```sh
sudo apt-get install -y --no-install-recommends poppler-utils
```

## Build

Run two passes from this directory so that references and PDF bookmarks are stable:

```sh
pdflatex -interaction=nonstopmode -halt-on-error reconstructed-five-summand-algorithm.tex
pdflatex -interaction=nonstopmode -halt-on-error reconstructed-five-summand-algorithm.tex
```

The output is `reconstructed-five-summand-algorithm.pdf`.

The build also produces `.aux`, `.log`, and `.out` auxiliary files. They can be deleted without affecting the LaTeX source or compiled PDF.

## Inspect the PDF

With `poppler-utils` installed:

```sh
pdfinfo reconstructed-five-summand-algorithm.pdf
pdftotext reconstructed-five-summand-algorithm.pdf -
```

## Authoring information

This was written by Kimi K3.1 Pro.

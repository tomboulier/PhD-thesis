# Modelling active electrolocation in weakly electric fish

[![Build PDF](https://github.com/tomboulier/PhD-thesis/actions/workflows/build-pdf.yml/badge.svg)](https://github.com/tomboulier/PhD-thesis/actions/workflows/build-pdf.yml)

LaTeX sources of my PhD thesis in applied mathematics (École Polytechnique),
prepared at the Département de Mathématiques et Applications of the ENS, Paris,
under the supervision of Habib Ammari and Josselin Garnier, and defended on
21 June 2013. The French title is *Modélisation de l'électro-localisation active
chez les poissons faiblement électriques*.

## About

Weakly electric fish emit a low-intensity electric field and sense how nearby
objects distort it. From this signal they can tell the location, size, shape and
electrical parameters of a target: in mathematical terms, they solve an inverse
problem. This thesis proposes a model of the electric field around the fish, then
algorithms to locate targets (using multi-frequency measurements) and to
recognise their shape (using the movement of the fish).

## Get the PDF

GitHub Actions compiles the thesis on every push. To download the result, open the
latest successful run of the
[Build PDF workflow](https://github.com/tomboulier/PhD-thesis/actions/workflows/build-pdf.yml)
and pick `PhD-thesis` under *Artifacts* (you need to be signed in to GitHub).

## Build it yourself

### Requirements

`make` and a TeX Live distribution. On Ubuntu 24.04:

```sh
sudo apt-get install --no-install-recommends \
  make ghostscript cm-super \
  texlive-latex-extra texlive-science texlive-plain-generic \
  texlive-fonts-recommended texlive-fonts-extra texlive-font-utils
```

### Compile

```sh
make build-pdf
```

This produces `PhD.pdf` at the root of the repository.

## Repository layout

| Path | Content |
| --- | --- |
| `PhD.tex` | Main file, which includes all the others |
| `style.tex` | Packages, macros and page design |
| `front.tex`, `back.tex` | Title page, table of contents, back matter |
| `ack/`, `abst/` | Acknowledgements, abstracts (French and English) |
| `intro/` | Chapter 1: introduction |
| `model/` | Chapters 2 and 3: mathematical model, localization algorithm |
| `dico/` | Chapters 4 and 5: polarization tensors, dictionary matching |
| `tracking/` | Chapter 6: tracking of a mobile target |
| `pnas/` | Chapter 7: shape recognition and classification |
| `ccl/` | Conclusion |
| `app/` | Appendices |
| `PhD.bib` | Bibliography |

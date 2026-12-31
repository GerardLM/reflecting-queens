# A Solution to the Reflecting Queens Problem

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25831570.svg)](https://doi.org/10.5281/zenodo.25831570)

**Gerard Le-Marechal** · [ORCID 0009-0007-7028-8467](https://orcid.org/0009-0007-7028-8467) · 31 December 2026 · Preprint · Version 1.0.0

[Read the paper (PDF, 3 pages)](Reflecting_Queens.pdf) · [LaTeX source](Reflecting_Queens.tex) · [Citation](CITATION.cff)

Can you place $n$ queens on an $n$ by $n$ chessboard so that no two attack one another, even when a diagonal attack can bounce off a mirror along one edge?

**Theorem.** A reflecting configuration exists for every positive integer $n$ except 2, 3 and 6.

## The pairing problem

In 1963, Slater conjectured that these are precisely the exceptions to a pairing problem. Pair each of the first $n$ positive integers with a different one of the next $n$. Can all the sums and positive differences be distinct?

For $n=4$, one solution is

| Pair | Sum | Positive difference |
|---|---:|---:|
| 1 and 6 | 7 | 5 |
| 2 and 8 | 10 | 6 |
| 3 and 5 | 8 | 2 |
| 4 and 7 | 11 | 3 |

All eight results are different. Subtracting 4 from the larger number in each pair gives the queen columns 2, 4, 1 and 3 in row order.

Klarner showed in 1967 that the two problems are equivalent. In 2025, [Dai and Kelly](https://arxiv.org/abs/2407.12742) established existence for all sufficiently large orders.

## The proof

The construction groups rows by their remainders modulo three. Lengthening intervals of consecutive columns adds 18 or 36 queens at a time. The proof tracks where each diagonal meets the reflecting edge and shows that these indices remain distinct as the intervals grow.

Section 3 explains how to check the families in Table 1 by hand. The two conjectures in Section 4 concern the number of configurations and the completion of a given pair of queens. Both are separate from the theorem.

## Building the paper

With a full TeX Live installation, run the following commands in the repository directory. The source includes all seven figures and the references.

```sh
pdflatex -halt-on-error Reflecting_Queens.tex
pdflatex -halt-on-error Reflecting_Queens.tex
```

## Citation

Le-Marechal, Gerard (2026). *A Solution to the Reflecting Queens Problem*.
Zenodo. https://doi.org/10.5281/zenodo.25831570

## Use of AI

The author used ChatGPT and Claude to explore constructions, develop and run searches for interval arrangements, check the mathematics, and assist with drafting, editing and preparing the diagrams. The paper gives a self-contained proof that can be checked without running the search programmes.

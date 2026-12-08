# Resolution of Andrews–Berndt's Open Problem on Lost Notebook Entry 6.7.2, the |q| > 1 Phase Diagram of the Alternating Rogers–Ramanujan Continued Fraction, and Ramanujan's Struck-Out Footnote on Entry 27

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24988164.svg)](https://doi.org/10.5281/zenodo.24988164)

**Author:** Jouni Helminen (`jouni@helminen.co`)  
**Preprint PDF (18 pages):** [`main.pdf`](main.pdf)  
**Zenodo Archive (v1.0.0):** [10.5281/zenodo.24988164](https://zenodo.org/records/24988164) (Concept DOI: `10.5281/zenodo.24988163`)

## Summary

We resolve Andrews and Berndt's 21-year open problem on Lost Notebook Entry 6.7.2 (LN p. 200) by showing that the missing parent object is the two-parameter alternating Rogers-Ramanujan continued fraction $H(a,b;q)$ in the bifurcating regime $|q| > 1$: we determine exact even and odd convergent limits across all $(a,b) \in (\mathbb{C}^\times)^2$, prove $b = 1$ uniquely recovers $\mathrm{CF}_1$ and $\mathrm{CF}_2$, establish the complete three-regime $|q| > 1$ phase diagram, and unify Entry 6.7.2 with Zagier's (1987) Entry 13 theorem via an exact Casorati / Jacobi-theta factorization. In Part II, we rehabilitate Ramanujan's struck-out footnote on Notebooks Part I, Chapter 7, Entry 27 via an exact reflection factorization, closed-form Legendre multi-instanton tower, and real-axis principal-value Borel sum, and document a factorial divergence erratum in Berndt Part I, pp. 178-179.

## Reproducibility

To rebuild `main.pdf` from LaTeX source:

```bash
pdflatex main && bibtex main && pdflatex main && pdflatex main
```

## AI-Assistance Disclosure

AI-assisted symbolic checking, numerical verification, and drafting tools were used during preparation; all mathematical proofs, formalizations, citations, and numerical outputs were independently audited and verified by the author.

## License

The manuscript (`main.tex`, `main.pdf`) is distributed under **CC-BY-4.0** (matching the Zenodo archive). Code and formalization scripts, where included, are released under the [MIT License](LICENSE).

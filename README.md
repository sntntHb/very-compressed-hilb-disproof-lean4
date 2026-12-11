# Disproof of Jelisiejew's Very-Compressed Component Alternatives (`arXiv:2307.08777v2`)

[![Lean 4](https://img.shields.io/badge/Lean-4.36.0_(Init--only)-blue)](https://lean-lang.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![unsolved-science PR](https://img.shields.io/badge/unsolved--science-PR_%234795-purple)](https://github.com/Okidoki9903/unsolved-science/pull/4795)
[![Verify Lean 4](https://github.com/sntntHb/very-compressed-hilb-disproof-lean4/actions/workflows/verify.yml/badge.svg)](https://github.com/sntntHb/very-compressed-hilb-disproof-lean4/actions/workflows/verify.yml)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25076120.svg)](https://doi.org/10.5281/zenodo.25076120)

Standalone pure Lean 4 (`v4.36.0`, `Init`-only, zero external imports, zero custom axioms) characteristic-free disproof of **Problems #13 and #15** (and resolution of the $r > (n^2 - 1)/3 + 1$, $r(\binom{n}{2} - r) > n^2$ regime of **Problem #14**, Shafarevich's gap) from Joachim Jelisiejew, *Open problems in deformations of Artinian algebras, Hilbert schemes and around* (`arXiv:2307.08777v2`, `ARXM-30168`).

## Main Results

For **every field** $K$ (of arbitrary characteristic) and **every ambient dimension** $n \ge 3$, there exist infinitely many degrees $d$ such that the very compressed locus $\mathrm{VC}(n, d) \subseteq \mathrm{Hilb}(d)(\mathbb{A}^n_K)$ **neither lies in the smoothable component nor forms an irreducible component (not even a nonreduced one)**:

1. **Dimension Excess (`infinite_family_shafarevich_gap`, `infinite_family_every_dim_ge_3`):** $\dim \mathrm{VC}(n, d) = n + r(N_s - r) > nd = \dim \mathrm{Hilb}^{\mathrm{sm}}(d)(\mathbb{A}^n_K)$, ruling out inclusion in the smoothable component.
2. **Universal Explicit 1-Parameter Deformation (`main_deformation_theorem`):** Whenever $n(N_s - r + 1) < N_{s+1}$, every algebra $A = S / (I_s \oplus \mathfrak{m}^{s+1}) \in \mathrm{VC}(n, d)^\circ$ possesses an explicit flat 1-parameter deformation $I(t) \subseteq S[t]$ with free $K[t]$-module quotient $S[t]/I(t) \cong K[t]^d$, special fiber $I(0) = I_s \oplus \mathfrak{m}^{s+1}$, and general fiber $I(\lambda)$ ($\lambda \neq 0$) strictly outside $\mathrm{VC}(n, d)$ (even after any translation).
3. **Sharp Counterexamples (`counterexample_7_26`, `counterexample_3_148`, `master_disproof_very_compressed_alternative`):** Smallest degree $(n, s, r, d) = (7, 2, 18, 26)$ ($\dim \mathrm{VC} = 187 > 182 = nd$), smallest ambient dimension $(3, 8, 28, 148)$ in $\mathbb{A}^3$ ($479 > 444$), and infinite families for $s = 2, n \ge 7$ and all $n \ge 3, s \ge 5n$.

*Scope note:* Completely disjoint from open PRs `#2631` / `#3250` (Problem XXXV, smoothability defect) and `#4188` (Problem XIX, even-degree point-detaching deformations).

## Files

- [`VeryCompressedDeformation.lean`](VeryCompressedDeformation.lean) — 2,240-line standalone pure Lean 4 (`Init`-only) formalization (7 main exported theorems audited to standard axioms only).
- [`verify_all.py`](verify_all.py) — portable stdlib-only verifier (static audit, combinatorial families, and explicit $26 \times 26$ commuting matrix-algebra verification of $\mathrm{VC}(7, 26)$ over $\mathbb{Q}, \mathbb{F}_2, \mathbb{F}_3, \mathbb{F}_5, \mathbb{F}_7$).
- [`REPORT.md`](REPORT.md) — complete proof and verification summary.

## Verification

```bash
lean VeryCompressedDeformation.lean
python verify_all.py
```

Requires Lean 4 `v4.36.0` and Python 3.10+.

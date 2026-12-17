# Abelian Surfaces Match Random-Matrix Averages in Number Field Towers

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Release:** `v1` (December 18, 2026)

This repository contains the frozen manuscript (`v1`) and public LaTeX source for *Abelian Surfaces Match Random-Matrix Averages in Number Field Towers* (Part IV of a four-paper series on Chebotarev–Sato–Tate laws for abelian surfaces in number field towers).

## Summary

For every abelian surface over a totally real field, the means of `a₁`, `a₁²`, and `a₂` on each joint component in the towers `Y ⊆ M ⊆ YRK` of Part I match the Haar means. For generic surfaces, `(a₁, a₂ − 1)` has mean zero and identity covariance in every relative class, also jointly for finitely many pairwise geometrically nonisogenous generic surfaces. Each trace sign has conditional lower density at least `(6 − √6)/80`, the simultaneous splitting fields of `r` generic surfaces have degree `8ʳ` in conditional density one, and `H¹`, `H²`, and `(H¹)^⊗2` admit meromorphic continuation and completed functional equations. Over a mixed-signature ordering field, all moments `a₁ⁱ a₂ʲ` with `i + 2j ≤ 8` are determined on split and exchanging primes (including eighth trace moments `588` and `0`). Joint laws in arbitrary dimension for products with at most two independent binary factors and simultaneous potential modularity with avoidance are also proved.

## Repository Contents

| Path | Description |
| --- | --- |
| `paper/random_matrix_averages_abelian_surfaces_v1.pdf` | Frozen `v1` manuscript PDF (Part IV, 40 pages) |
| `paper/random_matrix_averages_abelian_surfaces.tex` | Public LaTeX source for Part IV `v1` |
| `SHA256SUMS` | SHA-256 checksums for the manuscript, source, and repository metadata |

## Lean 4 Verification Companion

The Lean 4 formalization covering this paper's verified deductions — Theorems F and G and Section 11.6 — is hosted in Part I's companion repository at [`https://github.com/david44hello/paper_chebotarev-sato-tate-abelian-surfaces/tree/v1/lean`](https://github.com/david44hello/paper_chebotarev-sato-tate-abelian-surfaces/tree/v1/lean). Given the stated character means, moment identities, and Weil bounds, the identity covariance and trace-sign lower-density bounds `1/32` and `(6 − √6)/80` of Theorem F, the moments of Theorem G through weight eight (including `588`), and — given integer limits agreeing within each exceptional pair — the vanishing of those integer orders in Section 11.6 for the trivial line are verified in Lean 4 (`v4.35.0`, Mathlib `v4.35.0`, checked with `lake comparator` using `nanoda 0.4.32`) from Lean's three standard axioms. The arithmetic theorems remain outside Lean.

## Rights

Manuscript (`paper/`) and repository documentation: Copyright (C) Dave Goel 2026–now. All rights reserved.

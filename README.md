# Abelian Surfaces Match Random-Matrix Averages in Number Field Towers

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Release:** `v3` (December 20, 2026; Lean scope wording clarified, mathematics unchanged; first version `v1`, December 17, 2026)  
**Preprint:** [Zenodo (`v3`): 10.5281/zenodo.25452182](https://doi.org/10.5281/zenodo.25452182) · [Zenodo (`v2`): 10.5281/zenodo.25388335](https://doi.org/10.5281/zenodo.25388335) · [Zenodo (`v1`): 10.5281/zenodo.25327834](https://doi.org/10.5281/zenodo.25327834) · [latest version: 10.5281/zenodo.25327833](https://doi.org/10.5281/zenodo.25327833)

This repository contains the frozen manuscript (`v3`, with `v1` preserved alongside) and public LaTeX source for *Abelian Surfaces Match Random-Matrix Averages in Number Field Towers* (Part IV of a four-paper series on Chebotarev–Sato–Tate laws for abelian surfaces in number field towers).

## Summary

For every abelian surface over a totally real field, the means of `a₁`, `a₁²`, and `a₂` on each joint component in the towers `Y ⊆ M ⊆ YRK` of Part I match the Haar means. For generic surfaces, `(a₁, a₂ − 1)` has mean zero and identity covariance in every relative class, also jointly for finitely many pairwise geometrically nonisogenous generic surfaces. Each trace sign has conditional lower density at least `(6 − √6)/80`, the simultaneous splitting fields of `r` generic surfaces have degree `8ʳ` in conditional density one, and `H¹`, `H²`, and `(H¹)^⊗2` admit meromorphic continuation and completed functional equations. Over a mixed-signature ordering field, all moments `a₁ⁱ a₂ʲ` with `i + 2j ≤ 8` are determined on split and exchanging primes (including eighth trace moments `588` and `0`). Joint laws in arbitrary dimension for products with at most two independent binary factors and simultaneous potential modularity with avoidance are also proved.

## Repository Contents

| Path | Description |
| --- | --- |
| `paper/random_matrix_averages_abelian_surfaces_v3.pdf` | Frozen `v3` manuscript PDF (Part IV, 41 pages) |
| `paper/random_matrix_averages_abelian_surfaces_v1.pdf` | Frozen `v1` manuscript PDF (Part IV, 40 pages, preserved) |
| `paper/random_matrix_averages_abelian_surfaces_v3.tex` | Public LaTeX source for Part IV `v3` |
| `SHA256SUMS` | SHA-256 checksums for the manuscript, source, and repository metadata |

## Lean 4 Verification Companion

Parts of the results are verified in Lean. Selected moment calculations, covariance deductions, trace-sign bounds, and a trivial-line saturation step — covering parts of Theorems F and G and Section 11.6 — are hosted in Part I's companion repository at [`https://github.com/david44hello/paper_chebotarev-sato-tate-abelian-surfaces/tree/v1/lean`](https://github.com/david44hello/paper_chebotarev-sato-tate-abelian-surfaces/tree/v1/lean). Given the stated character means, moment identities, and Weil bounds, the identity covariance and trace-sign lower-density bounds `1/32` and `(6 − √6)/80` of Theorem F, the moments of Theorem G through weight eight (including `588`), and — given integer limits agreeing within each exceptional pair — the vanishing of those integer orders in Section 11.6 for the trivial line are verified in Lean 4 (`v4.35.0`, Mathlib `v4.35.0`, checked with `lake comparator` using `nanoda 0.4.32`) from Lean's three standard axioms. The remaining average, multiplicity, and potential-modularity theorems remain outside Lean.

## Rights

Manuscript (`paper/`) and repository documentation: Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](timestamps/v3/SHA256SUMS.txt) (24 files: PDF, source archive, lean/) | RFC 3161 (DigiCert): `2026-12-20 14:09:58 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980939** (`2026-12-20 14:43:05 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->

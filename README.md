# Abelian Surfaces Match Random-Matrix Averages in Number Field Towers

**Author:** Dave Goel (ORCID: [0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** v4  
**Permanent record:** https://mathpreprints.org/ZXSFO.UHYGG  
**Preprint (Zenodo, v4):** https://doi.org/10.5281/zenodo.25568524  
**Zenodo (all versions):** https://doi.org/10.5281/zenodo.25327833  
**Hexagon:** https://hexagonmath.org/2612.04536  

## Summary

This is Part IV of a series on Chebotarev–Sato–Tate laws for abelian surfaces in towers of number fields. Let F be totally real and take the towers and intermediate fields Y ⊆ M ⊆ YRK of Part I, built from a totally real or CM Galois extension R/F and a metabelian Galois extension K/F. For every abelian surface over F the means of a₁, a₁² and a₂ on each joint component are the Haar means. For a generic surface the pair (a₁, a₂−1) has mean zero and identity covariance in every relative class, also jointly for finitely many pairwise geometrically nonisogenous generic surfaces. Each sign of the trace a₁ has conditional lower density at least (6−√6)/80, the simultaneous splitting fields of r generic surfaces have degree 8^r in conditional density one, and H¹, H² and (H¹)^⊗2 have meromorphic continuation and completed functional equations. When the quadratic field ordering the two independent planes of a two-plane surface has mixed signature, we determine every moment a₁^i a₂^j with i+2j ≤ 8 on split and exchanging primes, including the eighth trace moments 588 and 0. We also prove joint laws in arbitrary dimension for products with at most two independent binary factors, and simultaneous potential modularity with avoidance for finitely many generic or exchanged two-plane surfaces. Part IV of a series of four papers.

## Repository Contents

- `paper/random_matrix_averages_abelian_surfaces_v4.pdf` — Frozen `v4` manuscript PDF (40 pages).
- `paper/random_matrix_averages_abelian_surfaces_v4.tex` — Public LaTeX source for `v4`.
- Companion Lean 4 formalization: hosted in the Part I repository at [`v1/lean`](https://github.com/david44hello/paper_chebotarev-sato-tate-abelian-surfaces/tree/v1/lean).
- Earlier releases: tags [`v1`](https://github.com/david44hello/paper_random-matrix-averages-abelian-surfaces/tree/v1), [`v2`](https://github.com/david44hello/paper_random-matrix-averages-abelian-surfaces/tree/v2), [`v3`](https://github.com/david44hello/paper_random-matrix-averages-abelian-surfaces/tree/v3).

## Lean 4 Verification

Lean 4 source: https://github.com/david44hello/paper_chebotarev-sato-tate-abelian-surfaces/tree/v1/lean (checked with `lake comparator` using `nanoda` 0.4.32). 7 of 17 checked statements are proved unconditionally (semicircle probability mass and Catalan moments in Theorem B, the isogenous inert second moment in Theorem B, trace-support and root bounds in Section 10.4, dihedral generation of order eight in Section 10.4, and the explicit eighth and fourth moment values in Theorem G), and 10 (the split and inert semicircle laws of Theorem B, identity and joint covariance of Theorem F, general and explicit sign-density bounds of Section 10.2 and Theorem F, split and exchanging degree-eight moment averages of Theorem G, and untwisted integral-order saturation in Section 11.6) are proved from the Weil and Hasse bounds cited from Fite, Kedlaya, Rotger, and Sutherland, 2012 together with unformalized automorphic L-function, prime-mean vanishing, and germ pole-order results established in Sections 2–4, 10.2, and 11.2–11.6 of this series, additionally assuming eventually nonempty samples for the split and inert laws of Theorem B and the split and exchanging moment averages of Theorem G and eventually positive linear averages with the specified lower-mode and paired integer limits for saturation, passed as theorem inputs (not formalized in Lean, and not custom Lean axioms). Theorems A, C, D, E, H, and I, prime-counting and Chebotarev steps of Theorem B, automorphic L-functions and potential modularity of Section 10 and Theorem F, E7/E8 constant terms, twisted endoscopy, and twisted saturation of Theorem G, and the unconditional arithmetic statements of Theorems A–I are not formalized as stated.

## Rights

Manuscript (`paper/`) and repository documentation: Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v3`** — [`timestamps/v3/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_random-matrix-averages-abelian-surfaces/blob/main/timestamps/v3/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v3/SHA256SUMS.txt`](https://github.com/david44hello/paper_random-matrix-averages-abelian-surfaces/blob/main/timestamps/v3/SHA256SUMS.txt) (24 files: PDF, source archive, lean/) | RFC 3161 (DigiCert): `2026-12-20 14:09:58 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #980939** (`2026-12-20 14:43:05 UTC`)
- **`v4`** — [`timestamps/v4/TIMESTAMP_PROOF.md`](https://github.com/david44hello/paper_random-matrix-averages-abelian-surfaces/blob/main/timestamps/v4/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v4/SHA256SUMS.txt`](https://github.com/david44hello/paper_random-matrix-averages-abelian-surfaces/blob/main/timestamps/v4/SHA256SUMS.txt) (2 files: PDF, source archive) | RFC 3161 (DigiCert): `2026-12-23 14:36:00 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #981317** (`2026-12-23 15:06:02 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->

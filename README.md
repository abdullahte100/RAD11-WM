# Exact Memory–Query Tradeoffs for Adaptive Coordinate Recovery in the Boolean Cube

Author: Abdullah Alanazi (Independent Researcher)
Version: v0.4 (adversarial-review revision)
Resource type: Preprint and computational supplement
Date: 2026-12-31
Keywords: adaptive probe complexity, Boolean cube, memory-query tradeoffs, covering codes, Hamming codes, teaching dimension, extremal combinatorics, SAT verification, RAD11-WM
License: CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/)
Status: prepared for public preprint deposit; no DOI assigned at preparation.

## Abstract

We study deterministic sketches of binary strings that permit exact recovery of any subsequently specified set of $H$ coordinates using at most $q$ adaptive probes to the original string. We derive exact sketch lengths for $(H,q)=(3,2)$ and for $H\ge 2^q$, using trace bounds and a partition obtained by transforming perfect Hamming balls into threshold chains. For $(H,q)=(4,3)$ we give a computer-assisted determination at dimension seven (Z3 UNSAT, without an externally checked DRAT certificate) and bounds $34\le B^*(41,4,3)\le35$. We derive necessary constraints on saturated traces, decision-tree roots and teaching certificates for hypothetical 128-point classes. The dimension-41 gap remains unresolved.

## Reproduction

Run `pdflatex main.tex` twice. The clean CNF is in `cnf/independent.cnf`; the archived Z3 run and generator accompany it. No independent DRAT certificate is included. The historical archives listed below are not bundled; author approval is required before releasing them or the proprietary engine.

## Historical evidence SHA-256

| Archive | SHA-256 |
|---|---|
| RAD11-WM_cycle26_evidence.zip | `12d1a6f4ce26aeca9353af7ab1f50656bb0a6312115a4190708b3aab94718079` |
| RAD11-WM_cycle27_evidence.zip | `df9b8adb6629bdc3ad5d1bd8b7e62aa24d1b21e080877ab405f54251be875fcc` |
| RAD11-WM_cycle28_evidence.zip | `5f32a0a5566407399a0ad464b15bdb097fe5ef03bda94fc28ac266c7b028c773` |
| RAD11-WM_cycle29_evidence.zip | `e9c41773ed46447f3dfc09a83c5f1478b79eb091c5748f7d04a7ea6c43ef4228` |
| RAD11-WM_cycle30_evidence.zip | `198a7a08006881fb955134d90129cd25d314e8a6b57c6d4a2735f64b62879320` |
| RAD11-WM_cycle31_evidence.zip | `3b87b1cbcd66f43eecf7ea59cd7116be6b0198dda23775d029437c43bc35c0e1` |
| RAD11-WM_cycles01-25_backup.zip | `1507999d9e84181905d82aa9360fddec2430ec68fc2d98f5d008b05a1126c01e` |
| RAD11-WM_replay26-30.zip | `61af9dd192a6fda204f007952a1e31649f3839cb5d25985560ffab9b86baf86a` |
| RAD11-WM_replay_extension.zip | `c92c245ce2e6aec95b63915dd6c90fc2c58bba596822847ec52d492631a443e4` |

## Empirical audit

133,367 native calls across three campaigns; 8,038 campaign DP comparisons (not independent samples). The final extension covers 6,148 saturated targets across three stored invalid families, including 40 previously evaluated targets. Its 6,384 new comparisons include 6,108 saturated targets and 276 certificate-coordinate targets. No new solver or engine run was performed in revision 0.4.

Clean CNF: 29,202 variables, 65,601 clauses; SHA-256 `32f5ce21cb03ef51da8d5636d8e75e0833ad18d75e93d433f56940b528d4e3a8`.

## Deposit files

The following deposit files are byte-for-byte identical to the approved v0.4 artifacts. The archive is the original `RAD11-WM_v0.4_reviewed.zip`, renamed only. The standalone CNF is the original `cnf/independent.cnf`. The archive retains its historical README and audit records unchanged; this external README supersedes their pre-deposit license/status fields. The archive contains no proprietary engine source or wheel.

| Deposit file | Bytes | SHA-256 |
|---|---:|---|
| main.pdf | 254084 | `10eb372a7b14737eb9028c7c3d11e0e7edb87452a28361d9f449905cdc538c1b` |
| case_d_clean.cnf | 1099065 | `32f5ce21cb03ef51da8d5636d8e75e0833ad18d75e93d433f56940b528d4e3a8` |
| RAD11-WM_v0.4_archive.zip | 503699 | `aa95e8b25863c5b398a226d1726f7ac2269bac4e984b245fad3564122c0af630` |

The archive includes its original `SHA256SUMS` for all 15 listed payload files. All 15 matched at deposit preparation. The nine historical archive digests above also matched the SHA-256 metadata returned by Google Drive; those archives are not included in the public deposit.

The hash of this external README cannot be included in itself; it is recorded in the accompanying metadata file. No DRAT/LRAT proof independently checked by an external checker is supplied.


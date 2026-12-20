# QRMVL: Bounded-State Hash-Based Signatures for Bitcoin

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Status: research draft v2](https://img.shields.io/badge/Status-Research%20draft%20v2-orange.svg)](#status)
[![ePrint 2026/3380](https://img.shields.io/badge/IACR%20ePrint-2026%2F3380-green.svg)](https://eprint.iacr.org/2026/3380)

**Author:** Eunji (Karin) Lee, TrillionVolt (Seoul, South Korea)

**Paper:** IACR Cryptology ePrint Archive, Report 2026/3380 — <https://eprint.iacr.org/2026/3380>

| Version | English | 한국어 |
|---|---|---|
| ePrint 2026/3380, as published (December 15, 2026) | [PDF](paper/qrmvl_eprint_2026_3380.pdf) | [PDF](paper/ko/qrmvl_eprint_2026_3380_ko.pdf) |
| Revision (adds SHRINCS comparison and Proposition 3) | [PDF](paper/qrmvl_v2.pdf) | [PDF](paper/ko/qrmvl_v2_ko.pdf) |

The Korean PDFs are translations; where they differ from the English text, the English text prevails.

QRMVL studies what a Bitcoin **wallet** must do to use stateful hash-based signatures safely, and builds the "small stateful signature plus stateless fallback" output from standardized schemes only (LMS, RFC 8554, and SLH-DSA, FIPS 205).

The stateful-plus-fallback idea itself is not new: it is the shape of [SHRINCS](https://github.com/SHRINCS/shrincs-bip) (Nick and Kudinov, 2025; draft BIP 363), whose purpose-built signatures are about 2.5× smaller than ours. What this work adds:

- **The chain is not the signer's state.** Deriving the one-time key from the spent outpoint, or rebuilding a counter from confirmed history, reuses keys, because RBF replacements carry signatures that never confirm.
- **The price of one reuse.** Exact forgery probability after two signatures under one LM-OTS key: median cost 2^27 to 2^61 hash evaluations, depending on parameters.
- **Standards only.** Two script leaves on a P2MR output, no new signature scheme or key format.
- **A restore rule that gives stateful signing back** to keys created after the restore.
- **A proof at the level of the output**, against an adversary that chooses transactions, crashes the wallet and triggers restores.

## In one paragraph

Each output commits to a two-leaf script tree: a small LMS tree (32 one-time keys) for ordinary spends, and an SLH-DSA leaf as a stateless fallback. Four wallet rules (reserve before signing, never re-sign, a fresh one-time key for every signature, stateless-only after any restore from backup) ensure that no one-time key ever signs two digests. The first two follow the state-reservation guidance of McGrew et al. (2016) and RFC 10033. Under stated assumptions, output unforgeability then reduces to the security of LMS, SLH-DSA, the collision resistance of SHA-256 and the pseudorandomness of the key derivation. With the default parameters a post-quantum input costs **408 vB**, about **5× less than an SLH-DSA-128s input** (2,023 vB) and 7.1× a Schnorr input today.

## Key numbers

All figures come from [`analysis/qrmvl_numbers.py`](analysis/qrmvl_numbers.py); full output in [`analysis/results.md`](analysis/results.md).

| Spend path | Signature (B) | Input vsize (vB) | Inputs per block (max) | Verify, upper bound (hash calls) |
|---|---:|---:|---:|---:|
| Schnorr key path (today) | 64 | 57.5 | 17,391 | – |
| **LMS-SHA256/192-H5-W4 (default)** | **1,380** | **408.3** | **2,449** | **758** |
| LMS-SHA256/192-H5-W8 (compact) | 780 | 258.3 | 3,872 | 6,383 |
| SLH-DSA-SHA2-128s (fallback) | 7,856 | 2,023.3 | 494 | 3,831 |

**Why the state rules matter:** if one LM-OTS key signs two messages, the median cost of forging drops from at least 2^128 to between about 2^27 and 2^61 hash evaluations, depending on parameters (§3b of the results).

## Repository

```
paper/qrmvl_v2.tex, .pdf            v2 paper (IEEEtran LaTeX source and compiled PDF)
SPECS/01-output-and-parameters.md   output structure, opcodes, parameter tiers
SPECS/02-wallet-state-discipline.md wallet rules S1–S4 and assumptions
analysis/lms_ref.py                 reference LMS / LM-OTS (RFC 8554, SP 800-208)
analysis/test_lms_ref.py            tests, incl. RFC 8554 Test Case 2 known answers
analysis/test_numbers.py            checks the analysis (forgery DP vs exhaustive enumeration)
analysis/qrmvl_numbers.py           generates every number in the paper
analysis/results.md                 generated output
archive/v1/                         superseded v1 draft and its errata
```

## Reproduce

Python 3.10+ with no third-party packages:

```bash
python -m unittest analysis/test_lms_ref.py analysis/test_numbers.py   # ~3 s
python analysis/qrmvl_numbers.py > analysis/results.md   # ~20 s, deterministic
```

The compiled paper is [`paper/qrmvl_v2.pdf`](paper/qrmvl_v2.pdf). To rebuild it, compile `paper/qrmvl_v2.tex` with Tectonic (`tectonic -X compile paper/qrmvl_v2.tex`) or on Overleaf; it uses the IEEEtran class and the newtx fonts.

## Status

- Research draft. Nothing here is deployable until a soft fork defines LMS and SLH-DSA verification opcodes on BIP 360 (P2MR) outputs and lifts the 520-byte stack-element limit for their signatures.
- The reference implementation is for measurement only: not constant-time, state kept in memory. **Do not use it for real funds.**
- Version 1 (first public draft December 2025, last edited February 2026) contained errors in its core argument and figures. It is kept in [`archive/v1/`](archive/v1/) with a list of corrections.

## Related work

- BIP 360 — Pay-to-Merkle-Root (P2MR), an output type without a key-path spend.
- J. Nick, M. Kudinov, *SHRINCS: 324-byte stateful post-quantum signatures with static backups*, Delving Bitcoin, 2025; draft BIP 363 (conduition, Heilman, Kudinov, Kurbatov, Nick, remix7531).
- M. Kudinov, J. Nick, *Hash-based Signature Schemes for Bitcoin*, IACR ePrint 2025/2203.
- RFC 8554 (LMS), NIST SP 800-208 (stateful HBS), FIPS 205 (SLH-DSA), RFC 10033 (HBS state and backup management).

## Cite

```bibtex
@misc{cryptoeprint:2026/3380,
  author       = {Eunji (Karin) Lee},
  title        = {{QRMVL}: Bounded-State Hash-Based Signatures for Bitcoin with a Stateless Fallback},
  howpublished = {Cryptology {ePrint} Archive, Paper 2026/3380},
  year         = {2026},
  url          = {https://eprint.iacr.org/2026/3380}
}
```

The ePrint version is the December 15, 2026 text. [`paper/qrmvl_v2.pdf`](paper/qrmvl_v2.pdf) in this repository is a revision of it (same title and results, plus a comparison with SHRINCS and Proposition 3) that will replace it on ePrint.

## License

Apache License 2.0, see [LICENSE](LICENSE).

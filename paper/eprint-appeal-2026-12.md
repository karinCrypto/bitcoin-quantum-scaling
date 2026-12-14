# ePrint appeal draft (submission 113998)

To: eprint-editor@iacr.org
Subject: Appeal for submission 113998 (QRMVL) with a revised PDF

Dear ePrint editors,

Thank you for the decision on submission 113998 and for the note that ePrint requires claims to be supported by proofs or convincing arguments. I agree that the submitted version did not meet that bar: its main theorem was labelled a proof sketch, and the central quantitative claim (the cost of a forgery after one reuse of a one-time key) was described in prose rather than stated and proved. I have revised the paper to address exactly this, and I would like to appeal with the attached revised PDF.

What changed between the rejected version and the attached one:

1. Theorem 1 (output unforgeability) now has a complete game-based proof (Section 6). The section first fixes the objects the proof needs: the tagged-hash family and what a collision means for it, the script-tree commitment and the control block, the sighash as an injective serialization under a tagged hash, and the EUF-CMA experiments for SLH-DSA and for stateful LMS (index-ordered oracle, at most 2^h queries). Definition 1 states the winning condition precisely. The proof proceeds through games G0-G2 with two bad events, each bounded by a collision adversary B3, and then gives the reductions B1 (LMS) and B2 (SLH-DSA) in full, including how the reduction simulates one-time keys wasted by crashes with dummy oracle queries so that the oracle's index matches the wallet's.

2. A new Lemma 2 (Merkle binding) proves that any valid script-path opening of the output's root other than the two honest ones yields a collision, for paths of any length and across the TapLeaf/TapBranch tags.

3. Lemma 1 (one digest per one-time key) is strengthened to also state what the reductions use: indices are strictly increasing before any restore, and the LMS key is never used again after one.

4. The forgery-after-reuse claim is now Proposition 3, with a statement of (i) the attack and its cost and (ii) the exact per-try success probability as a sum over the checksum value, and a proof in the random-oracle model. Table III reports exactly this quantity, computed by the repository's script and cross-checked against exhaustive enumeration on reduced parameters.

5. Proposition 2 (index collisions) now has a proof; the abstract, contributions and conclusion no longer describe the security argument as a sketch.

Nothing else in the paper's claims or numbers changed. All figures remain reproducible from the public repository linked in the Artifacts section.

I believe the revised paper now satisfies the acceptance criteria: it is cryptologic in subject, in English, self-contained, and its claims are supported by proofs (Theorem 1, Lemmas 1-2, Propositions 1-3) and by a reproducible evaluation. If the editors prefer that I submit the revised version as a new submission rather than through an appeal, I will do so.

Thank you for your time.

Sincerely,
Eunji (Karin) Lee
TrillionVolt, Seoul

Attachment: QRMVL_v2_rev2.pdf

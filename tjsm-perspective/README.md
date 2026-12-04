# Logarithmic mean perspective averaging in tracial functional calculus

This folder accompanies *A logarithmic mean perspective averaging approach to tracial functional calculus*. The paper proves the tracial joint spectral measure (TJSM) theorem for bounded self-adjoint pairs in finite tracial von Neumann algebras. The Lean project formalizes the matrix case of its chordal proof.

## Contents

- [tjsm-perspective.pdf](./tjsm-perspective.pdf) is the manuscript. The [Hexagon record](https://hexagonmath.org/2612.00166v1) includes the abstract and provenance statement.
- [tjsm-perspective.tex](./tjsm-perspective.tex) is the LaTeX source.
- [tjsm-matrix-audit.zip](./tjsm-matrix-audit.zip) contains the Lean 4 project, the statement and proof modules for Comparator, and instructions for reproducing the audit.

## What Lean checks

The main theorem is `TJSM.matrixTJSM_of_classical` in `TJSM/RidgeRecovery.lean`. For every positive matrix dimension and every pair of complex Hermitian matrices $A,B$, it gives a unique positive Borel measure $\mu$ on the plane with zero mass at the origin and finite mass on compact sets away from the origin. For every direction $u$ and every admissible real Borel test $f$, the ridge integral is absolutely convergent and satisfies

$$
\int_{\mathbb R^2} f(u\cdot p)\,d\mu(p)
= \operatorname{tr}_d\!\left((\mathcal H f)(u_1 A+u_2 B)\right),
\qquad
(\mathcal H f)(x)=\int_0^1 \frac{1-s}{s}f(sx)\,ds.
$$

Here $\operatorname{tr}_d$ is the normalized trace, and admissibility means $f(0)=0$ and $|f(t)|/|t|$ is locally integrable. The theorem also computes the quadratic mass $\int |p|^2\,d\mu(p)=\operatorname{tr}_d(A^2+B^2)/6$.

The formalization follows the paper’s construction of positivity from spectral chords:

| Step | Where to look in the archive |
| --- | --- |
| Express the exponential divided difference as a chord average. | `TJSM/Chords.lean` |
| Identify the slope integral with the Taylor remainder of a signed spectral trace, then represent it as the Cauchy transform of a positive line measure. | `TJSM/AllZ.lean`, `TJSM/SignedTraceIdentity.lean` |
| Compute the line measure’s mass from the mixed-sign spectral terms and assemble the line measures into a positive planar distribution. | `TJSM/LineMass.lean`, `TJSM/RadialDisintegration.lean` |
| Remove the transverse invertibility assumption using Chen’s block enlargement and a limit. | `TJSM/GapRemoval.lean` |
| Compare the weighted measure and distribution at the origin using shrinking cutoffs, then recover the ridge identities. | `TJSM/OriginComparison.lean`, `TJSM/RidgeRecovery.lean` |

## Why the formalization uses Boman–Lindskog

The paper proves uniqueness in §5 by comparing the compensated Fourier transforms $\int(e^{i\xi\cdot p}-1)\,d\mu(p)$. Two derivatives identify the Fourier transform of the finite measure $|p|^2\mu$, and Fourier uniqueness determines $\mu$ off the origin.

The Lean proof uses exterior halfspace tests to make the uniqueness argument shorter to formalize. The ridge identities fix the mass of every halfspace whose closure avoids the origin. The coordinate spectral bounds give bounded tails, and local finiteness permits taking the signed difference on the punctured plane even when the individual measures have infinite mass near zero. Boman–Lindskog’s Theorem 2 then gives equality. This step is in `TJSM/Uniqueness.lean`. [Boman–Lindskog, Theorem 2](https://staff.math.su.se/jabo/Boman-Lindskog.pdf#page=13)

Boman–Lindskog enters only for uniqueness. The measure and its ridge identities are already constructed in `TJSM.exists_representing_measure`, which takes three classical inputs: Kato’s separated-cluster holomorphy result and Schmüdgen’s Herglotz representation and finite Cauchy-transform criterion (Theorems F.1 and F.4). The main theorem takes these three inputs and the stated form of Boman–Lindskog as explicit hypotheses. The archive’s `SOURCES.md` gives their exact formulations and references.

## Reproduce the audit

Extract the ZIP on Linux with Bash, Git, and elan available, then run:

```bash
cd tjsm-matrix
bash verify.sh
```

The project pins Lean and Mathlib to v4.19.0. The script builds a separately pinned upstream Comparator and uses it to compare the statement in `Challenge.lean` with the proof exported through `Solution.lean`. A successful run ends with `Accepted TJSM comparator audit.`

`Challenge.lean` contains one intentional `sorry` as the comparison target. Comparator checks the solution’s proof in the kernel with only `propext`, `Classical.choice`, and `Quot.sound` on its axiom allowlist. The four classical hypotheses are part of the theorem statement. See `VERIFY.md` for the manual statement review and the exact toolchain pins.

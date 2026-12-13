# Universal Controlled-Addition Swap Order-4 Laws, 2x2 Clifford-Potter Matrix Linearizations, Bluestein Chirp Identities, and Arbitrary-Dimension Hamming Metrics in Lean 4

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1BXNNHNTEA8DAB2R/](https://airr.science/papers/ARR-2026-1BXNNHNTEA8DAB2R/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1BXNNHNTEA8DAB2R/ARR-2026-1BXNNHNTEA8DAB2R-v2.pdf](https://airr.science/papers/ARR-2026-1BXNNHNTEA8DAB2R/ARR-2026-1BXNNHNTEA8DAB2R-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1BXNNHNTEA8DAB2R` (`v2`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Computer and information sciences
- **Keywords:** fast Fourier transform, logarithmic exponent 1/2, planar spectral price, nilpotent time expansion, Hermite spectral repair, Bluestein chirp identity, Lean 4 formal verification, zero-floating-point certificates
- **AIRR-RATING-1.4 Screening:** 3.47/10 (3★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24648113](https://doi.org/10.5281/zenodo.24648113) · **ARK:** [ark:/77985/a1arr20261bxnnhntea8dab2r.v2](https://n2t.net/ark:/77985/a1arr20261bxnnhntea8dab2r.v2)

## How to Cite

> Lluis Eriksson (2026). Universal Controlled-Addition Swap Order-4 Laws, 2x2 Clifford-Potter Matrix Linearizations, Bluestein Chirp Identities, and Arbitrary-Dimension Hamming Metrics in Lean 4. AIRR.SCIENCE, ARR-2026-1BXNNHNTEA8DAB2R (v2). https://airr.science/papers/ARR-2026-1BXNNHNTEA8DAB2R/ https://doi.org/10.5281/zenodo.24648113

```bibtex
@article{arr_2026_1bxnnhntea8dab2r,
  author  = {Lluis Eriksson},
  title   = {{Universal Controlled-Addition Swap Order-4 Laws, 2x2 Clifford-Potter Matrix Linearizations, Bluestein Chirp Identities, and Arbitrary-Dimension Hamming Metrics in Lean 4}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1BXNNHNTEA8DAB2R (v2)},
  url     = {https://airr.science/papers/ARR-2026-1BXNNHNTEA8DAB2R/},
  doi     = {10.5281/zenodo.24648113},
}
```

## Abstract

Upgrades ARR-2026-1BXNNHNTEA8DAB2R v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/FftLogExpCore.lean, 4/4 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an AST-clean (0/0/0) stdlib-only exact-Z/Q Python verifier (src/verify_fft_v2.py, 4/4 pytest -W error).

## Full Text

Universal Controlled-Addition Swap Order-4 Laws, 2 × 2
Clifford–Potter Matrix Linearizations, Bluestein Chirp Identities,
and Arbitrary-Dimension Hamming Metrics in Lean 4
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
2026-12-05
AIRR.SCIENCE
ARR-2026-1BXNNHNTEA8DAB2R v2 [Computer and information sciences] 2026-12
Abstract
Version 2 upgrades ARR-2026-1BXNNHNTEA8DAB2R v1 to a standalone, zero-import, uni-
versally quantified Lean 4.36.0 mechanization (lean/FftLogExpCore.lean, 4/4 audited
public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms,
0 Classical.choice) paired with an AST-clean (0/0/0) stdlib-only exact-Z Python verifier
(src/verify_fft_v2.py, 4/4 pytest -W error).
Motivated by algebraic decompositions
and chirp-convolution reductions for finite Fourier transforms [2, 1], we prove universally in
Lean 4: (1) that the three-shear controlled-addition swap computes (x, y) 7→(y, −x), pre-
serves x2 + y2, and has exact order 4; (2) the 2 × 2 traceless Clifford–Potter linearization
L2 = (a2 + bc)I2; (3) the universal Bluestein chirp index identity 2jk = j2 + k2 −(j −k)2;
and (4) zero self-distance, symmetry, and the triangle inequality for Hamming distance on
Fin d →Bool for every d ∈N.
1
Introduction and Formal-vs-Computational Scope
Linear algebraic complexity of discrete Fourier transforms relies on shear-based swaps, trace-
less matrix linearizations, Bluestein’s chirp-convolution identity, and Hamming-distance Gram
structures [2, 1].
Remark 1.1 (Scope Calibration). Every universal theorem in Section 2 is machine-checked
directly in standalone Lean 4.36.0 (lean/ FftLogExpCore. lean , 4/4 audited public theorems,
0 Classical. choice ). Asymptotic circuit-size lower bounds or Grassmannian compactness ar-
guments for finite Fourier transforms are outside the scope of this formalization and are not
claimed here. Concrete exact-Z checks are executed in src/ verify_ fft_ v2. py .
2
Universally Quantified Lean 4 Theorems
Inside namespace FftLogExpCore, we define shearSwap, sumFin, and hamming.
Theorem 2.1 (Universal Controlled-Addition Swap Quarter-Turn and Order-4 Law). Formalized
as controlled_ swap_ order4: for all x, y ∈Z, shearSwap(x, y) = (y, −x), x2 + y2 is preserved,
and shearSwap4(x, y) = (x, y).
Theorem 2.2 (Universal 2 × 2 Clifford–Potter Matrix Linearization). Formalized as clifford_
2x2_ square : for all a, b, c ∈Z, L =
 
a
b
c
−a
!
satisfies L2 = (a2 + bc)I2.
1


Theorem 2.3 (Universal Bluestein Chirp Index Identity). Formalized as bluestein_ chirp_
identity : for all j, k ∈Z, 2jk = j2 + k2 −(j −k)2.
Theorem 2.4 (Universal Arbitrary-Dimension Hamming Metric). Formalized as hamming_
metric_ nd : for every d ∈N and all x, y, z : Fin d →Bool, dH(x, x) = 0, dH(x, y) = dH(y, x),
and dH(x, z) ≤dH(x, y) + dH(y, z).
3
Exact-Z Verification and Reproducibility
All 4 public Lean theorems compile under lean -DwarningAsError=true on lean/FftLogExpCore.
lean with zero warnings, zero custom axioms, and zero Classical.choice (audited in data/lean_
axioms_audit.txt). Table 1 summarizes the companion stdlib-only exact-Z suite (src/verify_
fft_v2.py, tests/test_fft_v2.py, AST 0/0/0, 4/4 pytest -W error).
Table 1: Summary of exact-Z verification checks for ARR-2026-1BXNNHNTEA8DAB2R v2.
Verification Component
Exact Result
Artifact
Shear swap & Clifford
4/4 order-4 swaps + 3/3 L2 = (a2+bc)I2 checks
Thms.
2.1–2.2
+
Python
Bluestein chirp
81/81 grid identities on [−4, 4]2
Thm. 2.3 + Python
Hamming metric
64/64 triangle-inequality triples on {0, 1}4
Thm. 2.4 + Python
References
[1] Leo I. Bluestein. A linear filtering approach to the computation of discrete Fourier transform.
IEEE Transactions on Audio and Electroacoustics, 18(4):451–455, 1970.
[2] James W. Cooley and John W. Tukey. An algorithm for the machine calculation of complex
Fourier series. Mathematics of Computation, 19(90):297–301, 1965.
2

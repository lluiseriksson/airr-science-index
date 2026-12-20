# Complete Resolution of Audenaert's 2xN Diagonal-Block Norm-Compression Conjecture, Simultaneously Diagonalizable Block Conjectures, and the Exact Even-Integer M x N Rigidity Staircase

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-72VNR7WGZB8CGTC3/](https://airr.science/papers/ARR-2026-72VNR7WGZB8CGTC3/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-72VNR7WGZB8CGTC3/ARR-2026-72VNR7WGZB8CGTC3-v1.pdf](https://airr.science/papers/ARR-2026-72VNR7WGZB8CGTC3/ARR-2026-72VNR7WGZB8CGTC3-v1.pdf)
- **AIRR Identifier:** `ARR-2026-72VNR7WGZB8CGTC3` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional Analysis, math.SP
- **Keywords:** norm compression inequality, Schatten p-norm, Audenaert conjecture, King-Nathanson inequality, Hanner inequality, Haynsworth Schur complement, Stieltjes moment problem, path-with-loop Chebyshev spectrum, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.50/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202672vnr7wgzb8cgtc3.v1](https://n2t.net/ark:/77985/a1arr202672vnr7wgzb8cgtc3.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Audenaert's 2xN Diagonal-Block Norm-Compression Conjecture, Simultaneously Diagonalizable Block Conjectures, and the Exact Even-Integer M x N Rigidity Staircase. AIRR.SCIENCE, ARR-2026-72VNR7WGZB8CGTC3 (v1). https://airr.science/papers/ARR-2026-72VNR7WGZB8CGTC3/

```bibtex
@article{arr_2026_72vnr7wgzb8cgtc3,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Audenaert's 2xN Diagonal-Block Norm-Compression Conjecture, Simultaneously Diagonalizable Block Conjectures, and the Exact Even-Integer M x N Rigidity Staircase}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-72VNR7WGZB8CGTC3 (v1)},
  url     = {https://airr.science/papers/ARR-2026-72VNR7WGZB8CGTC3/},
}
```

## Abstract

We completely resolve Audenaert's 2008 2xN diagonal-block Schatten-p norm-compression conjecture for all N >= 1 and all p in [1, infinity), closing the entire open Hanner gap p in (4/3, 2) union (2, 4) for all N >= 3. Specifically, g_p(B) = ||B^{o(1/p)}||_p^p is globally convex on M_{2,N}(R_+) for 1 <= p <= 2 and globally concave for p >= 2, yielding ||T||_p >= ||C_p(T)||_p (1 <= p <= 2) and ||T||_p <= ||C_p(T)||_p (p >= 2) for all 2xN block matrices with simultaneously unitarily diagonalizable blocks. The proof combines diagonal-block Holder duality, a (2N+3)-block Haynsworth Schur complement with exact null-vector compression S_2(R) = D_2 + R M, degree-4 Stieltjes moment classification (Type I vs Type II), exact denominator cancellation into a concave quadratic P_2(t) = K_2 t^2 + K_1 t + K_0, a three-regime [1,1]-Pade proof of K_2 < 0 via an exact eigenbasis affine identity, and a four-line Jacobi double-root argument. As immediate corollaries we establish Audenaert's Conjectures 2 and 3 for all N >= 1, q >= 1/2, and simultaneously unitarily diagonalizable block PSD matrices, while proving exact p=1 boundary rigidity on (0, 1). Finally, for general M x N partitions we establish universal holding at all even integers p in 2Z_{>=1} union {infinity} and construct the closed-form path-with-loop family C_m whose Chebyshev spectrum and shortest-odd-walk vanishing determine the exact sign of (C_m^{[p-1]})_{11} via Descartes' rule of signs, refuting both g_p convexity/concavity and scalar entrywise-modulus monotonicity for every non-even p > 1 (and p = 1 for M >= 3). All core identities, 12 zero-float exact-Q certificates, 105 adversarial tests, and 21 pure-Init Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 native_decide) are machine-verified.

## Full Text

We completely resolve Audenaert's 2008 2xN diagonal-block Schatten-p norm-compression conjecture for all N >= 1 and all p in [1, infinity), closing the entire open Hanner gap p in (4/3, 2) union (2, 4) for all N >= 3. Specifically, g_p(B) = ||B^{o(1/p)}||_p^p is globally convex on M_{2,N}(R_+) for 1 <= p <= 2 and globally concave for p >= 2, yielding ||T||_p >= ||C_p(T)||_p (1 <= p <= 2) and ||T||_p <= ||C_p(T)||_p (p >= 2) for all 2xN block matrices with simultaneously unitarily diagonalizable blocks. The proof combines diagonal-block Holder duality, a (2N+3)-block Haynsworth Schur complement with exact null-vector compression S_2(R) = D_2 + R M, degree-4 Stieltjes moment classification (Type I vs Type II), exact denominator cancellation into a concave quadratic P_2(t) = K_2 t^2 + K_1 t + K_0, a three-regime [1,1]-Pade proof of K_2 < 0 via an exact eigenbasis affine identity, and a four-line Jacobi double-root argument. As immediate corollaries we establish Audenaert's Conjectures 2 and 3 for all N >= 1, q >= 1/2, and simultaneously unitarily diagonalizable block PSD matrices, while proving exact p=1 boundary rigidity on (0, 1). Finally, for general M x N partitions we establish universal holding at all even integers p in 2Z_{>=1} union {infinity} and construct the closed-form path-with-loop family C_m whose Chebyshev spectrum and shortest-odd-walk vanishing determine the exact sign of (C_m^{[p-1]})_{11} via Descartes' rule of signs, refuting both g_p convexity/concavity and scalar entrywise-modulus monotonicity for every non-even p > 1 (and p = 1 for M >= 3). All core identities, 12 zero-float exact-Q certificates, 105 adversarial tests, and 21 pure-Init Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 native_decide) are machine-verified.

# Exact Characterization, Commutator-Determinant Rigidity, and Dimension-3 Phase Transitions for Quantum Hockey-Stick f-Divergence Equality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PTT7YGFNC9N1T94/](https://airr.science/papers/ARR-2026-5PTT7YGFNC9N1T94/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PTT7YGFNC9N1T94/ARR-2026-5PTT7YGFNC9N1T94-v1.pdf](https://airr.science/papers/ARR-2026-5PTT7YGFNC9N1T94/ARR-2026-5PTT7YGFNC9N1T94-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5PTT7YGFNC9N1T94` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Linear Algebra, Functional Analysis
- **Keywords:** quantum hockey-stick f-divergence, measured vs maximal f-divergence, Jordan product positivity, commutator-determinant inequality, Bernstein matrix certificate, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.53/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265ptt7ygfnc9n1t94.v1](https://n2t.net/ark:/77985/a1arr20265ptt7ygfnc9n1t94.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Characterization, Commutator-Determinant Rigidity, and Dimension-3 Phase Transitions for Quantum Hockey-Stick f-Divergence Equality. AIRR.SCIENCE, ARR-2026-5PTT7YGFNC9N1T94 (v1). https://airr.science/papers/ARR-2026-5PTT7YGFNC9N1T94/

```bibtex
@article{arr_2026_5ptt7ygfnc9n1t94,
  author  = {Lluis Eriksson},
  title   = {{Exact Characterization, Commutator-Determinant Rigidity, and Dimension-3 Phase Transitions for Quantum Hockey-Stick f-Divergence Equality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PTT7YGFNC9N1T94 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5PTT7YGFNC9N1T94/},
}
```

## Abstract

In their recent study of quantum hockey-stick f-divergences (arXiv:2607.08760v2, December 2026, Proposition VII.6 and Section VII.C), Hiai, Mosonyi, and Tomamichel proved that the measured and maximal hockey-stick f-divergences coincide for all convex functions f on (0, infinity) if and only if rho - (rho - t*sigma)_+ >= 0 for all t > 0, noting that characterizing this equality cone E_n appears difficult even in finite dimensions. We resolve this problem completely for qubits (n = 2) and establish the sharp algebraic, spectral, and geometric phase transition at dimension n = 3 via five main theorems: (1) Universal C*-algebra Jordan-product sufficiency J_n subset E_n with an explicit perturbation radius and the sharp all-dimension unitary-orbit spectral spread law r(rho)^2 + r(sigma)^2 <= 1 (symmetric threshold kappa_* = 3 + 2*sqrt(2)); (2) Complete exact qubit characterization via a four-line proof showing E_2 = J_2 = S_2, ||[rho, sigma]||_1^2 <= 16 det(rho) det(sigma), an inscribed prolate Bloch ellipsoid of volume fraction 4 det(rho), and exact uniform Hilbert-Schmidt probability 2/5; (3) Universal all-dimension support-block rigidity [s(rho), sigma] = [s(sigma), rho] = 0 generalizing Hiai-Mosonyi-Tomamichel Example VII.8 to arbitrary ranks and closing rank(s(rho) wedge s(sigma)) <= 2; (4) Strict four-tier separation C_n subsetneq J_n subsetneq E_n subsetneq S_n for every n >= 3 certified unconditionally over exact Q by a 21-subinterval Bernstein-matrix certificate (147 exact 3x3 Sylvester checks) and a trace-normalized single-point breakdown witness; and (5) Positive ray star-shapedness (sigma + lambda*rho) contrasted with failure of convexity and non-star-shapedness with respect to commuting diagonal states for all n >= 3 via an exact rational dual lower certificate. All identities and witnesses are verified by a zero-float exact-Q Python verifier (12/12, AST=(0,0,0,0)), 39/39 adversarial pytest checks, and 22 pure Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 warnings).

## Full Text

In their recent study of quantum hockey-stick f-divergences (arXiv:2607.08760v2, December 2026, Proposition VII.6 and Section VII.C), Hiai, Mosonyi, and Tomamichel proved that the measured and maximal hockey-stick f-divergences coincide for all convex functions f on (0, infinity) if and only if rho - (rho - t*sigma)_+ >= 0 for all t > 0, noting that characterizing this equality cone E_n appears difficult even in finite dimensions. We resolve this problem completely for qubits (n = 2) and establish the sharp algebraic, spectral, and geometric phase transition at dimension n = 3 via five main theorems: (1) Universal C*-algebra Jordan-product sufficiency J_n subset E_n with an explicit perturbation radius and the sharp all-dimension unitary-orbit spectral spread law r(rho)^2 + r(sigma)^2 <= 1 (symmetric threshold kappa_* = 3 + 2*sqrt(2)); (2) Complete exact qubit characterization via a four-line proof showing E_2 = J_2 = S_2, ||[rho, sigma]||_1^2 <= 16 det(rho) det(sigma), an inscribed prolate Bloch ellipsoid of volume fraction 4 det(rho), and exact uniform Hilbert-Schmidt probability 2/5; (3) Universal all-dimension support-block rigidity [s(rho), sigma] = [s(sigma), rho] = 0 generalizing Hiai-Mosonyi-Tomamichel Example VII.8 to arbitrary ranks and closing rank(s(rho) wedge s(sigma)) <= 2; (4) Strict four-tier separation C_n subsetneq J_n subsetneq E_n subsetneq S_n for every n >= 3 certified unconditionally over exact Q by a 21-subinterval Bernstein-matrix certificate (147 exact 3x3 Sylvester checks) and a trace-normalized single-point breakdown witness; and (5) Positive ray star-shapedness (sigma + lambda*rho) contrasted with failure of convexity and non-star-shapedness with respect to commuting diagonal states for all n >= 3 via an exact rational dual lower certificate. All identities and witnesses are verified by a zero-float exact-Q Python verifier (12/12, AST=(0,0,0,0)), 39/39 adversarial pytest checks, and 22 pure Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 warnings).

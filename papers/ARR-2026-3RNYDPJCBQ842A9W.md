# Complete Necessary and Sufficient Characterization of Global Uniqueness for Multivariable Alternative Mean Equations, Topological Multiplicity (>= 3 Solutions), and Universal Bures-Wasserstein Trace Sandwiches

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3RNYDPJCBQ842A9W/](https://airr.science/papers/ARR-2026-3RNYDPJCBQ842A9W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3RNYDPJCBQ842A9W/ARR-2026-3RNYDPJCBQ842A9W-v1.pdf](https://airr.science/papers/ARR-2026-3RNYDPJCBQ842A9W/ARR-2026-3RNYDPJCBQ842A9W-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3RNYDPJCBQ842A9W` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Functional Analysis, Quantum Information
- **Keywords:** operator monotone functions, Bures-Wasserstein barycenter, Kubo-Ando geometric mean, Loewner representation, Brouwer degree, Daleckii-Krein Frechet derivative, multivariable matrix means, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.05/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263rnydpjcbq842a9w.v1](https://n2t.net/ark:/77985/a1arr20263rnydpjcbq842a9w.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Necessary and Sufficient Characterization of Global Uniqueness for Multivariable Alternative Mean Equations, Topological Multiplicity (>= 3 Solutions), and Universal Bures-Wasserstein Trace Sandwiches. AIRR.SCIENCE, ARR-2026-3RNYDPJCBQ842A9W (v1). https://airr.science/papers/ARR-2026-3RNYDPJCBQ842A9W/

```bibtex
@article{arr_2026_3rnydpjcbq842a9w,
  author  = {Lluis Eriksson},
  title   = {{Complete Necessary and Sufficient Characterization of Global Uniqueness for Multivariable Alternative Mean Equations, Topological Multiplicity (>= 3 Solutions), and Universal Bures-Wasserstein Trace Sandwiches}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3RNYDPJCBQ842A9W (v1)},
  url     = {https://airr.science/papers/ARR-2026-3RNYDPJCBQ842A9W/},
}
```

## Abstract

Let L denote the convex cone of normalized operator monotone functions g:(0,inf)->R satisfying g(1)=0 and g'(1)=1, represented by Loewner's integral g(x) = int_[0,1] (x-1)/(1-s+sx) dmu(s) for a Borel probability measure mu on [0,1]. For positive definite matrices A = (A_1,...,A_m) and probability weights w, Kim and Mer (arXiv:2605.16876, 2026) introduced the multivariable alternative mean equation Phi_g(X) = sum_i w_i g(A_i # X^-1) = 0 and asked in Section 4 to characterize all g in L that guarantee a unique positive definite solution. We completely resolve this open problem: global uniqueness holds if and only if g(x) = x - 1 (Bures-Wasserstein barycenter) or g(x) = 1 - x^-1 (its dual). For every other g in L, every m >= 3, and every n >= 2, there exist weights and a dense irreducible strictly positive definite tuple with at least three distinct solutions. Our proof combines a self-contained Loewner box bound giving Brouwer degree +1, an exact rational Sylvester-Daleckii-Krein Frechet Jacobian, parametric transversality, an asymptotic R->inf reduction M_g(B), and a unified rank-1 column decomposition that handles all unbounded g simultaneously via a two-line integral divergence lemma and a four-line power-law growth contradiction. We also discover a previously missed third solution in Kim-Mer Remark 2.7 (g = log x), exhibit pure-rational multi-solution witnesses across four distinct Loewner families plus a dense irreducible 3x3 interior witness, and prove an unconditional universal trace sandwich Tr(X) <= Tr(K(X)) <= Tr(Omega(w;A)) and Tr(X^-1) <= Tr(Omega(w;A^-1)) for every g in L and every solution X, strictly removing the X <= I restriction of Kim-Mer Proposition 3.9. All claims are certified by a zero-float exact-Q verifier (12/12 witnesses, AST=(0,0,0,0)), 22 adversarial tests up to 60 digits, and 22 Init-only Lean 4.36.0 theorems (0 warnings, 0 sorry, 0 Classical.choice).

## Full Text

Let L denote the convex cone of normalized operator monotone functions g:(0,inf)->R satisfying g(1)=0 and g'(1)=1, represented by Loewner's integral g(x) = int_[0,1] (x-1)/(1-s+sx) dmu(s) for a Borel probability measure mu on [0,1]. For positive definite matrices A = (A_1,...,A_m) and probability weights w, Kim and Mer (arXiv:2605.16876, 2026) introduced the multivariable alternative mean equation Phi_g(X) = sum_i w_i g(A_i # X^-1) = 0 and asked in Section 4 to characterize all g in L that guarantee a unique positive definite solution. We completely resolve this open problem: global uniqueness holds if and only if g(x) = x - 1 (Bures-Wasserstein barycenter) or g(x) = 1 - x^-1 (its dual). For every other g in L, every m >= 3, and every n >= 2, there exist weights and a dense irreducible strictly positive definite tuple with at least three distinct solutions. Our proof combines a self-contained Loewner box bound giving Brouwer degree +1, an exact rational Sylvester-Daleckii-Krein Frechet Jacobian, parametric transversality, an asymptotic R->inf reduction M_g(B), and a unified rank-1 column decomposition that handles all unbounded g simultaneously via a two-line integral divergence lemma and a four-line power-law growth contradiction. We also discover a previously missed third solution in Kim-Mer Remark 2.7 (g = log x), exhibit pure-rational multi-solution witnesses across four distinct Loewner families plus a dense irreducible 3x3 interior witness, and prove an unconditional universal trace sandwich Tr(X) <= Tr(K(X)) <= Tr(Omega(w;A)) and Tr(X^-1) <= Tr(Omega(w;A^-1)) for every g in L and every solution X, strictly removing the X <= I restriction of Kim-Mer Proposition 3.9. All claims are certified by a zero-float exact-Q verifier (12/12 witnesses, AST=(0,0,0,0)), 22 adversarial tests up to 60 digits, and 22 Init-only Lean 4.36.0 theorems (0 warnings, 0 sorry, 0 Classical.choice).

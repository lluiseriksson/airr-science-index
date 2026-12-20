# Global Joint Real Analyticity, Spectral Coercivity Phase Transitions, and Off-Locus Frechet Singularities for Matrix Karcher and Power Means

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2FJ4F5QK2B8AEADY/](https://airr.science/papers/ARR-2026-2FJ4F5QK2B8AEADY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2FJ4F5QK2B8AEADY/ARR-2026-2FJ4F5QK2B8AEADY-v1.pdf](https://airr.science/papers/ARR-2026-2FJ4F5QK2B8AEADY/ARR-2026-2FJ4F5QK2B8AEADY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2FJ4F5QK2B8AEADY` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Functional Analysis, Quantum Information
- **Keywords:** matrix Karcher mean, Lim-Palfia power means, global real analyticity, log-majorization, Riemannian Hessian coercivity, Loewner monotonicity phase transition, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.92/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262fj4f5qk2b8aeady.v1](https://n2t.net/ark:/77985/a1arr20262fj4f5qk2b8aeady.v1)

## How to Cite

> Lluis Eriksson (2026). Global Joint Real Analyticity, Spectral Coercivity Phase Transitions, and Off-Locus Frechet Singularities for Matrix Karcher and Power Means. AIRR.SCIENCE, ARR-2026-2FJ4F5QK2B8AEADY (v1). https://airr.science/papers/ARR-2026-2FJ4F5QK2B8AEADY/

```bibtex
@article{arr_2026_2fj4f5qk2b8aeady,
  author  = {Lluis Eriksson},
  title   = {{Global Joint Real Analyticity, Spectral Coercivity Phase Transitions, and Off-Locus Frechet Singularities for Matrix Karcher and Power Means}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2FJ4F5QK2B8AEADY (v1)},
  url     = {https://airr.science/papers/ARR-2026-2FJ4F5QK2B8AEADY/},
}
```

## Abstract

We resolve the open global real-analyticity problems posed by Fumio Hiai (Acta Sci. Math. (Szeged) 90 (2024), 527-549; arXiv:2402.16067, Section 6 Questions (A) and (B), Remark 6.1, and the missing equivalence (e) of Theorem 5.4) for the multivariable Karcher mean G_omega and the Lim-Palfia matrix power means P_{t,omega} on the cone P_m of m x m positive definite matrices, establishing five interlocking structural theorems: (1) Exact congruence-framed Frechet decomposition L_{t,omega}(X; A)[K] = H_{t,omega}(X; A)[K] - [Omega_X(K), F_{t,omega}(X; A)] where H_{t,omega} > 0 is self-adjoint with kernel kappa_t(lambda, mu) > 0, together with a sharp off-locus singularity dichotomy: D_X F_{pm 1,omega}(X) is globally invertible everywhere on P_m (yet has indefinite symmetric part off-locus), whereas for every t in (-1/2, 1/2) (including Hiai's Karcher map t = 0) and at exact rational witnesses t = 1/2 and t = 2, off-locus invertibility fails with det_{H_m} D_X F_{t,omega}(X_-) < 0 and ker D_X F_{t,omega}(X_*) != {0} for all m >= 2, n >= 2; (2) Unified strictly geodesically convex, radially coercive potential Phi_{t,omega} yielding global uniqueness of P_{t,omega} for all t in R and, via exact on-locus commutator cancellation L_{t,omega} = H_{t,omega} > 0 and Riesz-Dunford holomorphicity, joint global real analyticity of (t, omega, A) -> P_{t,omega}(A) on an open neighborhood of R x Delta_n x P_m^n (settling Question (B) and Remark 6.1); (3) Global real analyticity of s -> Tr G_omega(A_1^s,..., A_n^s) on R (settling Question (A)) and completion of Hiai Theorem 5.4(e); (4) Sharp spectral coercivity phase transition at |t| = 1 with exact universal floor inf lambda_min(L_t) = min(1, 1/|t|) pinned identically to 1 on [-1, 1] and sharply saturated for |t| > 1; and (5) Dual phase transition showing Loewner operator monotonicity holds if and only if |t| <= 1, with explicit negative-determinant Frechet breakdown for every |t| > 1, m >= 2, n >= 2, and interior weight omega, plus a finite-step certified counterexample at t = 2. All rational witnesses and algebraic identities are certified by a pure-stdlib zero-float exact-Q verifier (12/12, AST=(0,0,0,0)), 73/73 adversarial pytest checks, and 22 pure Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 warnings).

## Full Text

We resolve the open global real-analyticity problems posed by Fumio Hiai (Acta Sci. Math. (Szeged) 90 (2024), 527-549; arXiv:2402.16067, Section 6 Questions (A) and (B), Remark 6.1, and the missing equivalence (e) of Theorem 5.4) for the multivariable Karcher mean G_omega and the Lim-Palfia matrix power means P_{t,omega} on the cone P_m of m x m positive definite matrices, establishing five interlocking structural theorems: (1) Exact congruence-framed Frechet decomposition L_{t,omega}(X; A)[K] = H_{t,omega}(X; A)[K] - [Omega_X(K), F_{t,omega}(X; A)] where H_{t,omega} > 0 is self-adjoint with kernel kappa_t(lambda, mu) > 0, together with a sharp off-locus singularity dichotomy: D_X F_{pm 1,omega}(X) is globally invertible everywhere on P_m (yet has indefinite symmetric part off-locus), whereas for every t in (-1/2, 1/2) (including Hiai's Karcher map t = 0) and at exact rational witnesses t = 1/2 and t = 2, off-locus invertibility fails with det_{H_m} D_X F_{t,omega}(X_-) < 0 and ker D_X F_{t,omega}(X_*) != {0} for all m >= 2, n >= 2; (2) Unified strictly geodesically convex, radially coercive potential Phi_{t,omega} yielding global uniqueness of P_{t,omega} for all t in R and, via exact on-locus commutator cancellation L_{t,omega} = H_{t,omega} > 0 and Riesz-Dunford holomorphicity, joint global real analyticity of (t, omega, A) -> P_{t,omega}(A) on an open neighborhood of R x Delta_n x P_m^n (settling Question (B) and Remark 6.1); (3) Global real analyticity of s -> Tr G_omega(A_1^s,..., A_n^s) on R (settling Question (A)) and completion of Hiai Theorem 5.4(e); (4) Sharp spectral coercivity phase transition at |t| = 1 with exact universal floor inf lambda_min(L_t) = min(1, 1/|t|) pinned identically to 1 on [-1, 1] and sharply saturated for |t| > 1; and (5) Dual phase transition showing Loewner operator monotonicity holds if and only if |t| <= 1, with explicit negative-determinant Frechet breakdown for every |t| > 1, m >= 2, n >= 2, and interior weight omega, plus a finite-step certified counterexample at t = 2. All rational witnesses and algebraic identities are certified by a pure-stdlib zero-float exact-Q verifier (12/12, AST=(0,0,0,0)), 73/73 adversarial pytest checks, and 22 pure Init-only Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, 0 warnings).

# Complete Resolution of Bourin-Zhang's Power-Mean Symmetric Modulus Conjecture, Exact Subadditivity Constants, and Weak Log-Majorization Dichotomies

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3SF00MJFXJ81ZA83/](https://airr.science/papers/ARR-2026-3SF00MJFXJ81ZA83/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3SF00MJFXJ81ZA83/ARR-2026-3SF00MJFXJ81ZA83-v1.pdf](https://airr.science/papers/ARR-2026-3SF00MJFXJ81ZA83/ARR-2026-3SF00MJFXJ81ZA83-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3SF00MJFXJ81ZA83` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Linear Algebra, Functional Analysis, Operator Theory
- **Keywords:** matrix triangle inequalities, power-mean symmetric modulus, weak log-majorization, symmetric norms, Bourin-Zhang conjecture, subadditivity constants, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 7.12/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263sf00mjfxj81za83.v1](https://n2t.net/ark:/77985/a1arr20263sf00mjfxj81za83.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Bourin-Zhang's Power-Mean Symmetric Modulus Conjecture, Exact Subadditivity Constants, and Weak Log-Majorization Dichotomies. AIRR.SCIENCE, ARR-2026-3SF00MJFXJ81ZA83 (v1). https://airr.science/papers/ARR-2026-3SF00MJFXJ81ZA83/

```bibtex
@article{arr_2026_3sf00mjfxj81za83,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Bourin-Zhang's Power-Mean Symmetric Modulus Conjecture, Exact Subadditivity Constants, and Weak Log-Majorization Dichotomies}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3SF00MJFXJ81ZA83 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3SF00MJFXJ81ZA83/},
}
```

## Abstract

We resolve three open problems posed by Jean-Christophe Bourin and Teng Zhang (Matrix Triangle Inequalities: Past, Present, and Future, arXiv:2610.30538, October 2026) concerning the power-mean symmetric modulus |X|_{p,sym} = ((|X|^p + |X*|^p)/2)^{1/p} on M_n(C) for p in (0, infinity). First (Theorem 1, settling Conjecture 8.7), for every n >= 2 and every p in (0, infinity), the functional X -> |||X|_{p,sym}|| defines a norm for all symmetric norms (and even for the operator norm ||.||_infty alone) if and only if p = 2. For p in (0, 2) we prove strict local concavity along a smooth path in the anti-commuting involution subspace S subset M_2(R), with g''(0+) = (p - 2) s^2 < 0; for p in (2, infinity) we establish strict Hessian indefiniteness (det M -> -4^{p-2} < 0 as d -> 0+) on a smooth open region in S, supplemented by explicit algebraic counterexamples across p in {1/2, 1, 3/2, 3, 4} and Schatten-q obstructions for every p > 2q (Proposition 1). Second (Theorem 2, resolving Problem 8.6), we establish the universal operator-norm subadditivity bound tau_{p,infty}(m, n) <= 2^{|1/p - 1/2|} for all p > 0 (and for all symmetric norms when 0 < p <= 1), prove exact sharpness tau_{p,infty}(m, n) = 2^{1/p - 1/2} for all p in (0, 2], m >= 2, and n >= 4 via a single {0, +-1} 4x4 witness pair (A_4, B_4), and establish a strict p = 1 dimension ladder: 1 (n=1), >= sqrt(5)/2 (n=2), >= 5/4 (n=3), and = sqrt(2) (n >= 4). Third (Theorem 3, resolving Problem 8.3), we establish a complete weak log-majorization dichotomy: (A1) |sum A_k| <_{wlog} 2^{1/p} sum |A_k|_{p,sym} holds for all p >= 1, m, n >= 1 with sharp constant 2^{1/p}; (A2) |sum A_k|_{sym} <_{wlog} sum |A_k|_{sym} holds with sharp constant 1 whenever the sum is polar-Hermitian; whereas (B1) right-modulus weak log-majorization fails without any finite constant for n >= 2, and (B2) symmetric-modulus weak log-majorization fails without any finite constant for every p > 0 and n >= 3. All 12 exact-Q algebraic witnesses are certified by a pure-stdlib zero-float verifier (AST=(0,0,0,0)), 76/76 adversarial pytest checks (60-digit mpmath + AST red controls), and 17 pure Init-only Lean 4.36.0 kernel theorems (0 sorry, 0 Classical.choice, 0 native_decide, 0 warnings).

## Full Text

We resolve three open problems posed by Jean-Christophe Bourin and Teng Zhang (Matrix Triangle Inequalities: Past, Present, and Future, arXiv:2610.30538, October 2026) concerning the power-mean symmetric modulus |X|_{p,sym} = ((|X|^p + |X*|^p)/2)^{1/p} on M_n(C) for p in (0, infinity). First (Theorem 1, settling Conjecture 8.7), for every n >= 2 and every p in (0, infinity), the functional X -> |||X|_{p,sym}|| defines a norm for all symmetric norms (and even for the operator norm ||.||_infty alone) if and only if p = 2. For p in (0, 2) we prove strict local concavity along a smooth path in the anti-commuting involution subspace S subset M_2(R), with g''(0+) = (p - 2) s^2 < 0; for p in (2, infinity) we establish strict Hessian indefiniteness (det M -> -4^{p-2} < 0 as d -> 0+) on a smooth open region in S, supplemented by explicit algebraic counterexamples across p in {1/2, 1, 3/2, 3, 4} and Schatten-q obstructions for every p > 2q (Proposition 1). Second (Theorem 2, resolving Problem 8.6), we establish the universal operator-norm subadditivity bound tau_{p,infty}(m, n) <= 2^{|1/p - 1/2|} for all p > 0 (and for all symmetric norms when 0 < p <= 1), prove exact sharpness tau_{p,infty}(m, n) = 2^{1/p - 1/2} for all p in (0, 2], m >= 2, and n >= 4 via a single {0, +-1} 4x4 witness pair (A_4, B_4), and establish a strict p = 1 dimension ladder: 1 (n=1), >= sqrt(5)/2 (n=2), >= 5/4 (n=3), and = sqrt(2) (n >= 4). Third (Theorem 3, resolving Problem 8.3), we establish a complete weak log-majorization dichotomy: (A1) |sum A_k| <_{wlog} 2^{1/p} sum |A_k|_{p,sym} holds for all p >= 1, m, n >= 1 with sharp constant 2^{1/p}; (A2) |sum A_k|_{sym} <_{wlog} sum |A_k|_{sym} holds with sharp constant 1 whenever the sum is polar-Hermitian; whereas (B1) right-modulus weak log-majorization fails without any finite constant for n >= 2, and (B2) symmetric-modulus weak log-majorization fails without any finite constant for every p > 0 and n >= 3. All 12 exact-Q algebraic witnesses are certified by a pure-stdlib zero-float verifier (AST=(0,0,0,0)), 76/76 adversarial pytest checks (60-digit mpmath + AST red controls), and 17 pure Init-only Lean 4.36.0 kernel theorems (0 sorry, 0 Classical.choice, 0 native_decide, 0 warnings).

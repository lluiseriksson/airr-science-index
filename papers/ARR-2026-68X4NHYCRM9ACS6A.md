# C^1 Hausdorff Continuity and 2x2 Corner Discontinuity for Crouzeix's Constants

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-68X4NHYCRM9ACS6A/](https://airr.science/papers/ARR-2026-68X4NHYCRM9ACS6A/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-68X4NHYCRM9ACS6A/ARR-2026-68X4NHYCRM9ACS6A-v1.pdf](https://airr.science/papers/ARR-2026-68X4NHYCRM9ACS6A/ARR-2026-68X4NHYCRM9ACS6A-v1.pdf)
- **AIRR Identifier:** `ARR-2026-68X4NHYCRM9ACS6A` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional Analysis, math.SP, math.CV
- **Keywords:** Crouzeix's conjecture, numerical range, K-spectral sets, Hausdorff continuity, completely bounded functional calculus, Crouzeix 2016 Open Problem 12, AIM Crouzeix Problem 7.1, AIM Crouzeix Problem 2.2
- **AIRR-RATING-1.4 Screening:** 8.15/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202668x4nhycrm9acs6a.v1](https://n2t.net/ark:/77985/a1arr202668x4nhycrm9acs6a.v1)

## How to Cite

> Lluis Eriksson (2026). C^1 Hausdorff Continuity and 2x2 Corner Discontinuity for Crouzeix's Constants. AIRR.SCIENCE, ARR-2026-68X4NHYCRM9ACS6A (v1). https://airr.science/papers/ARR-2026-68X4NHYCRM9ACS6A/

```bibtex
@article{arr_2026_68x4nhycrm9acs6a,
  author  = {Lluis Eriksson},
  title   = {{C^1 Hausdorff Continuity and 2x2 Corner Discontinuity for Crouzeix's Constants}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-68X4NHYCRM9ACS6A (v1)},
  url     = {https://airr.science/papers/ARR-2026-68X4NHYCRM9ACS6A/},
}
```

## Abstract

We establish a boundary-regularity dichotomy addressing the Hausdorff continuity problem for Crouzeix's d x d constants C(Omega, d) and C_cb(Omega, d) posed by Crouzeix (2016, Section 11, Open Problem 12) and the AIM Workshop on Crouzeix's Conjecture (2017, Problem 7.1), together with shape-dependent non-convergence in the line-segment degeneration problem (AIM 2017, Problem 2.2). First, for every integer d >= 2 and every bounded convex open domain Omega subset C with C^1 boundary, both Omega' -> C(Omega', d) and Omega' -> C_cb(Omega', d) are continuous at Omega in the Hausdorff metric (in particular yielding convergence to 2 at the unit disk independently of Crouzeix's conjecture), and both constants are attained by a d x d matrix with spectrum in Omega and numerical range in closure(Omega) (resolving Crouzeix 2016, Open Problem 11 for all C^1 domains). Second, for circular lenses L_alpha we prove lim_{alpha->0+} C(L_alpha, d) = C(S_0, d) and lim_{alpha->0+} C_cb(L_alpha, d) = C_cb(S_0, d) for all d >= 2, give a self-contained proof via Phragmen-Lindelof, an explicit 2x2 orthogonal-diagonal contraction similarity, and Mittag-Leffler monotonicity that C(S_0, 2) = C_cb(S_0, 2) = max_{t>0} (tanh(pi*t/4)/t)*(1 + sqrt(1+t^2)) in [1.587659298101, 1.587659298118], and construct truncated lenses L_{alpha,eps} -> L_alpha and C^1 inner smoothings Omega^{sm}_{alpha,eps} -> L_alpha with liminf C(Omega^{sm}_{alpha,eps}, 2) >= Phi(alpha) -> H* = pi/(2*tanh(pi/2)) in [1.712688574959, 1.712688574960], proving Hausdorff discontinuity of C(., 2) and C_cb(., 2) at L_alpha for small alpha > 0 even along C^1 approximants, with asymptotic jump exceeding H* - C(S_0, 2) > 1/8. Third, for line-segment degeneration Omega_n -> [-1, 1], Crouzeix's universal 3/2 bound rules out convergence to 1, and thin lenses versus thin rectangles and C^1 stadia have asymptotic 2x2 bounds separated by more than 1/8. Backed by AST-pure exact-Q certification, 50-digit mpmath verification, pytest adversarial tests, and an Init-only Lean 4.36.0 formalization of 13 core algebraic lemmas over Int.

## Full Text

We establish a boundary-regularity dichotomy addressing the Hausdorff continuity problem for Crouzeix's d x d constants C(Omega, d) and C_cb(Omega, d) posed by Crouzeix (2016, Section 11, Open Problem 12) and the AIM Workshop on Crouzeix's Conjecture (2017, Problem 7.1), together with shape-dependent non-convergence in the line-segment degeneration problem (AIM 2017, Problem 2.2). First, for every integer d >= 2 and every bounded convex open domain Omega subset C with C^1 boundary, both Omega' -> C(Omega', d) and Omega' -> C_cb(Omega', d) are continuous at Omega in the Hausdorff metric (in particular yielding convergence to 2 at the unit disk independently of Crouzeix's conjecture), and both constants are attained by a d x d matrix with spectrum in Omega and numerical range in closure(Omega) (resolving Crouzeix 2016, Open Problem 11 for all C^1 domains). Second, for circular lenses L_alpha we prove lim_{alpha->0+} C(L_alpha, d) = C(S_0, d) and lim_{alpha->0+} C_cb(L_alpha, d) = C_cb(S_0, d) for all d >= 2, give a self-contained proof via Phragmen-Lindelof, an explicit 2x2 orthogonal-diagonal contraction similarity, and Mittag-Leffler monotonicity that C(S_0, 2) = C_cb(S_0, 2) = max_{t>0} (tanh(pi*t/4)/t)*(1 + sqrt(1+t^2)) in [1.587659298101, 1.587659298118], and construct truncated lenses L_{alpha,eps} -> L_alpha and C^1 inner smoothings Omega^{sm}_{alpha,eps} -> L_alpha with liminf C(Omega^{sm}_{alpha,eps}, 2) >= Phi(alpha) -> H* = pi/(2*tanh(pi/2)) in [1.712688574959, 1.712688574960], proving Hausdorff discontinuity of C(., 2) and C_cb(., 2) at L_alpha for small alpha > 0 even along C^1 approximants, with asymptotic jump exceeding H* - C(S_0, 2) > 1/8. Third, for line-segment degeneration Omega_n -> [-1, 1], Crouzeix's universal 3/2 bound rules out convergence to 1, and thin lenses versus thin rectangles and C^1 stadia have asymptotic 2x2 bounds separated by more than 1/8. Backed by AST-pure exact-Q certification, 50-digit mpmath verification, pytest adversarial tests, and an Init-only Lean 4.36.0 formalization of 13 core algebraic lemmas over Int.

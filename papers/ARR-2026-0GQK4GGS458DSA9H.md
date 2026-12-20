# Spectral Constants, Harmonic Dichotomies, and Obstructions for Polynomials on the Joint Numerical Range

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0GQK4GGS458DSA9H/](https://airr.science/papers/ARR-2026-0GQK4GGS458DSA9H/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0GQK4GGS458DSA9H/ARR-2026-0GQK4GGS458DSA9H-v1.pdf](https://airr.science/papers/ARR-2026-0GQK4GGS458DSA9H/ARR-2026-0GQK4GGS458DSA9H-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0GQK4GGS458DSA9H` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Functional Analysis, Operator Algebra, math.SP
- **Keywords:** joint numerical range, Crouzeix conjecture, AIM Crouzeix Problem 12.1, harmonic polynomials, Clifford algebras, noncommutative quadratics, radial shell inequality, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.00/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260gqk4ggs458dsa9h.v1](https://n2t.net/ark:/77985/a1arr20260gqk4ggs458dsa9h.v1)

## How to Cite

> Lluis Eriksson (2026). Spectral Constants, Harmonic Dichotomies, and Obstructions for Polynomials on the Joint Numerical Range. AIRR.SCIENCE, ARR-2026-0GQK4GGS458DSA9H (v1). https://airr.science/papers/ARR-2026-0GQK4GGS458DSA9H/

```bibtex
@article{arr_2026_0gqk4ggs458dsa9h,
  author  = {Lluis Eriksson},
  title   = {{Spectral Constants, Harmonic Dichotomies, and Obstructions for Polynomials on the Joint Numerical Range}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0GQK4GGS458DSA9H (v1)},
  url     = {https://airr.science/papers/ARR-2026-0GQK4GGS458DSA9H/},
}
```

## Abstract

Motivated by Problem 12.1 of the 2017 AIM Workshop on Crouzeix's Conjecture, we investigate which noncommutative or symmetrically ordered polynomials p(x_1,...,x_m) admit a finite spectral constant C(p) such that ||p(A_1,...,A_m)|| <= C(p) sup_{a in W(A_1,...,A_m)} |p_c(a)| across all m-tuples of n x n Hermitian matrices, where W(A_1,...,A_m) is the joint numerical range and p_c is the commutative symbol. We completely classify the degree <= 2 case in two variables and determine sharp constants, asymptotic blow-ups, and geometric obstructions across four natural families: (1) Harmonic Crouzeix Dichotomy: for real harmonic polynomials Re q(A) = (q(A)+q(A)*)/2, Berger's unitary 2-dilation yields an upper bound 3 over the unit disk in all dimensions (with exact sharp supremum 1/3 + 2*sqrt(3)/pi on J_2), the exact sharp 2x2 constant across all A in M_2(C) is 1 + pi/2 (strict whenever sup_{W(A)} |Re q| > 0), and no dimension-free constant exists across all n as a Daleckii-Krein thin-strip perturbation yields an Omega(log n) lower bound (2/pi)(H_{m-1} - 1 + 1/m) in dimension n = 2m, first exceeding 1 + pi/2 at n = 174 (> 2.5775) and 3 at n = 340 (> 3.0022); (2) Clifford-Weyl Pochhammer Blow-Up: standard ordering on Pauli matrices gives 4^k and 2^k blow-up at n = 2, while complete Weyl symmetrization of (x_1^2 +... + x_d^2)^k on d anticommuting Hermitian involutions equals the exact Pochhammer ratio (d/2)_k / (1/2)_k I; (3) Complete Classification of Noncommutative Quadratics in C<x,y>_{<=2}: a finite constant exists iff either kappa = 0 (with universal bounds 33 + 16*sqrt(2) < 56 real and 65 + 32*sqrt(2) < 111 complex, via a sharp convex-set product lemma with exact constant 3 + 2*sqrt(2)) or kappa != 0 and q_2 is not of the form lambda*(alpha*x + beta*y)^2 for real (alpha, beta); (4) Three and More Matrices: under convexity of W(A_1,...,A_m), the radial-shell bound ||sum A_k^2 - I|| <= (2m-1) sup_W | ||v||^2 - 1 | holds with exact sharp constant 2m - 1, producing an exact phase transition for m = 3 (+infinity at n = 2 via the Pauli sphere S^2 vs. exact 5 for all n >= 3), a 4x4 Dirac dichotomy (W = B^4 sharp 7 for m = 4 vs. hollow S^4 obstruction for m = 5), and a general su(n) Casimir obstruction at m = n^2 - 1 with gap n - 1.

## Full Text

Motivated by Problem 12.1 of the 2017 AIM Workshop on Crouzeix's Conjecture, we investigate which noncommutative or symmetrically ordered polynomials p(x_1,...,x_m) admit a finite spectral constant C(p) such that ||p(A_1,...,A_m)|| <= C(p) sup_{a in W(A_1,...,A_m)} |p_c(a)| across all m-tuples of n x n Hermitian matrices, where W(A_1,...,A_m) is the joint numerical range and p_c is the commutative symbol. We completely classify the degree <= 2 case in two variables and determine sharp constants, asymptotic blow-ups, and geometric obstructions across four natural families: (1) Harmonic Crouzeix Dichotomy: for real harmonic polynomials Re q(A) = (q(A)+q(A)*)/2, Berger's unitary 2-dilation yields an upper bound 3 over the unit disk in all dimensions (with exact sharp supremum 1/3 + 2*sqrt(3)/pi on J_2), the exact sharp 2x2 constant across all A in M_2(C) is 1 + pi/2 (strict whenever sup_{W(A)} |Re q| > 0), and no dimension-free constant exists across all n as a Daleckii-Krein thin-strip perturbation yields an Omega(log n) lower bound (2/pi)(H_{m-1} - 1 + 1/m) in dimension n = 2m, first exceeding 1 + pi/2 at n = 174 (> 2.5775) and 3 at n = 340 (> 3.0022); (2) Clifford-Weyl Pochhammer Blow-Up: standard ordering on Pauli matrices gives 4^k and 2^k blow-up at n = 2, while complete Weyl symmetrization of (x_1^2 +... + x_d^2)^k on d anticommuting Hermitian involutions equals the exact Pochhammer ratio (d/2)_k / (1/2)_k I; (3) Complete Classification of Noncommutative Quadratics in C<x,y>_{<=2}: a finite constant exists iff either kappa = 0 (with universal bounds 33 + 16*sqrt(2) < 56 real and 65 + 32*sqrt(2) < 111 complex, via a sharp convex-set product lemma with exact constant 3 + 2*sqrt(2)) or kappa != 0 and q_2 is not of the form lambda*(alpha*x + beta*y)^2 for real (alpha, beta); (4) Three and More Matrices: under convexity of W(A_1,...,A_m), the radial-shell bound ||sum A_k^2 - I|| <= (2m-1) sup_W | ||v||^2 - 1 | holds with exact sharp constant 2m - 1, producing an exact phase transition for m = 3 (+infinity at n = 2 via the Pauli sphere S^2 vs. exact 5 for all n >= 3), a 4x4 Dirac dichotomy (W = B^4 sharp 7 for m = 4 vs. hollow S^4 obstruction for m = 5), and a general su(n) Casimir obstruction at m = n^2 - 1 with gap n - 1.

# Complete Classification of Interval Domains for Schur Polynomial Ratio Minimization: Unbounded Rigidity, sl_N Casimir Phase Transitions, and Bounded-Interval Non-Rigidity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1QZ01SRJ1D8ZR8C4/](https://airr.science/papers/ARR-2026-1QZ01SRJ1D8ZR8C4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1QZ01SRJ1D8ZR8C4/ARR-2026-1QZ01SRJ1D8ZR8C4-v1.pdf](https://airr.science/papers/ARR-2026-1QZ01SRJ1D8ZR8C4/ARR-2026-1QZ01SRJ1D8ZR8C4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1QZ01SRJ1D8ZR8C4` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, math.RT, Mathematical Analysis
- **Keywords:** Schur polynomials, majorization, weak majorization, total positivity, quadratic Casimir, Bernstein polynomials, AIM Problem List totalpos/1 Problem 1.45, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.85/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261qz01srj1d8zr8c4.v1](https://n2t.net/ark:/77985/a1arr20261qz01srj1d8zr8c4.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Classification of Interval Domains for Schur Polynomial Ratio Minimization: Unbounded Rigidity, sl_N Casimir Phase Transitions, and Bounded-Interval Non-Rigidity. AIRR.SCIENCE, ARR-2026-1QZ01SRJ1D8ZR8C4 (v1). https://airr.science/papers/ARR-2026-1QZ01SRJ1D8ZR8C4/

```bibtex
@article{arr_2026_1qz01srj1d8zr8c4,
  author  = {Lluis Eriksson},
  title   = {{Complete Classification of Interval Domains for Schur Polynomial Ratio Minimization: Unbounded Rigidity, sl_N Casimir Phase Transitions, and Bounded-Interval Non-Rigidity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1QZ01SRJ1D8ZR8C4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1QZ01SRJ1D8ZR8C4/},
}
```

## Abstract

We resolve Problem 1.45 of the AIM Problem List on Total Positivity (totalpos/1, posed by Apoorva Khare and Alan Sokal), characterizing when the Schur polynomial ratio s_lambda(x)/s_mu(x) is minimized at (1,...,1) over I^N for arbitrary intervals I in (0,infty). For unbounded or zero-touching intervals containing 1, we prove a complete three-way rigidity classification: interior intervals yield exact majorization lambda > mu, (0,1] yields -lambda >_w -mu, and [1,infty) yields lambda >_w mu by inversion duality. For bounded interior intervals I=[a,b] (a<1<b, aspect ratio R=b/a), we derive the exact sl_N quadratic Casimir Hessian c_2(lambda)/(2(N^2-1)) and cubic cumulant via flat differential operators, and prove via Vandermonde harmonicity and Green's second identity that R*_int(lambda,mu) > 1 iff c_2(lambda) > c_2(mu) strictly for all N >= 2, ruling out local minimization at every Casimir tie. At the minimal N=3 witness (5,1,1) vs (4,3,0), a two-box rational Bernstein proof certifies R*_int = R* approx 1.340453 (unique real root of 5R^3 - 6R - 4 = 0). For all N >= 3, the incomparable family ((N-1)m, 1^{N-1}) vs ((m+1)^{N-1}, 0) satisfies R*_int -> infty via a Dirichlet-simplex cyclic-shift Jensen theorem, proving no bounded interval characterizes majorization. For bounded endpoint intervals [rho,1] and [1,R], we prove gradient dominance, N=2 strict unimodality via z/sinh(z), all-N endpoint non-rigidity, and a continuous partial-order filtration interpolating between majorization and the Casimir/degree order. All 12 exact-Q certificates, 25 pytest checks, and 26 pure-Init Lean 4.36.0 theorems (including proven-sound semantic bivariate Bernstein verification) pass with zero sorry, zero Classical.choice, and zero warnings.

## Full Text

We resolve Problem 1.45 of the AIM Problem List on Total Positivity (totalpos/1, posed by Apoorva Khare and Alan Sokal), characterizing when the Schur polynomial ratio s_lambda(x)/s_mu(x) is minimized at (1,...,1) over I^N for arbitrary intervals I in (0,infty). For unbounded or zero-touching intervals containing 1, we prove a complete three-way rigidity classification: interior intervals yield exact majorization lambda > mu, (0,1] yields -lambda >_w -mu, and [1,infty) yields lambda >_w mu by inversion duality. For bounded interior intervals I=[a,b] (a<1<b, aspect ratio R=b/a), we derive the exact sl_N quadratic Casimir Hessian c_2(lambda)/(2(N^2-1)) and cubic cumulant via flat differential operators, and prove via Vandermonde harmonicity and Green's second identity that R*_int(lambda,mu) > 1 iff c_2(lambda) > c_2(mu) strictly for all N >= 2, ruling out local minimization at every Casimir tie. At the minimal N=3 witness (5,1,1) vs (4,3,0), a two-box rational Bernstein proof certifies R*_int = R* approx 1.340453 (unique real root of 5R^3 - 6R - 4 = 0). For all N >= 3, the incomparable family ((N-1)m, 1^{N-1}) vs ((m+1)^{N-1}, 0) satisfies R*_int -> infty via a Dirichlet-simplex cyclic-shift Jensen theorem, proving no bounded interval characterizes majorization. For bounded endpoint intervals [rho,1] and [1,R], we prove gradient dominance, N=2 strict unimodality via z/sinh(z), all-N endpoint non-rigidity, and a continuous partial-order filtration interpolating between majorization and the Casimir/degree order. All 12 exact-Q certificates, 25 pytest checks, and 26 pure-Init Lean 4.36.0 theorems (including proven-sound semantic bivariate Bernstein verification) pass with zero sorry, zero Classical.choice, and zero warnings.

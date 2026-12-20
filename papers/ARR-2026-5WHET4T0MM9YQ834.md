# Recursive Positive-Operator Truncation Closure and Unconditional Ehrhart Positivity for Laminar Matroids and Two-Sided Laminar Polypositroids

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5WHET4T0MM9YQ834/](https://airr.science/papers/ARR-2026-5WHET4T0MM9YQ834/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5WHET4T0MM9YQ834/ARR-2026-5WHET4T0MM9YQ834-v1.pdf](https://airr.science/papers/ARR-2026-5WHET4T0MM9YQ834/ARR-2026-5WHET4T0MM9YQ834-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5WHET4T0MM9YQ834` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, math.MG, math.AC
- **Keywords:** Ehrhart positivity, positroids, polypositroids, laminar matroids, integral operators, binomial transform, matroid polytopes, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 7.88/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265whet4t0mm9yq834.v1](https://n2t.net/ark:/77985/a1arr20265whet4t0mm9yq834.v1)

## How to Cite

> Lluis Eriksson (2026). Recursive Positive-Operator Truncation Closure and Unconditional Ehrhart Positivity for Laminar Matroids and Two-Sided Laminar Polypositroids. AIRR.SCIENCE, ARR-2026-5WHET4T0MM9YQ834 (v1). https://airr.science/papers/ARR-2026-5WHET4T0MM9YQ834/

```bibtex
@article{arr_2026_5whet4t0mm9yq834,
  author  = {Lluis Eriksson},
  title   = {{Recursive Positive-Operator Truncation Closure and Unconditional Ehrhart Positivity for Laminar Matroids and Two-Sided Laminar Polypositroids}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5WHET4T0MM9YQ834 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5WHET4T0MM9YQ834/},
}
```

## Abstract

We introduce a self-contained algebraic-analytic framework of recursive positive-operator truncation closure on the formal commutative algebra R = Q[t][Z, Y] (embedded via Z -> z^t, Y -> (1-z)^(-1)) and its subspace R_I. For the 1-periodic piecewise-affine integral operator D_{m_x} g(u) = m_x(u)g(u) + t int_u^inf g(w) dw and unit shift S g(u) = g(u+1), we derive an explicit closed-form resolvent kernel for (I - mu D_{m_x})^(-1) and prove: (1) a rootless boundary extraction identity extracting [z^(kt)] P(t,z) = lim_{z -> k^-} K_{Phi_{m_0}(P)}(0,z)/t without a distinguished root coordinate or auxiliary integration; (2) a master positive-operator closure theorem showing that the positive cone P_+ is closed under box generators A^(u), composition, upper truncation C_{<= k} at arbitrary nesting depth, and an exact Cauchy-resolvent reversal involution iota_M on continuous slab-wise polynomial generating functions S_cont, hence under shifted two-sided interval truncations C_{[l,r]}^shift; and (3) unconditional Ehrhart positivity for all two-sided laminar polypositroids (of arbitrary laminar depth, integer box capacities, and two-sided bounds l_F <= x(F) <= r_F), yielding as immediate corollaries unconditional Ehrhart positivity for all laminar matroids, co-laminar matroids, and two-sided laminar slice and independence polytopes. We construct an explicit infinite family M_{m,b}^(k) (k >= 3, m >= k+2, b >= 2) of laminar matroids lying strictly outside paving, co-paving, series-parallel, and lattice path matroids (indeed outside all transversal matroids), highlighted by M_{5,2}^(3) (n=10, k=3, 80 bases, normalized volume 6513), and contrast with the non-laminar Graham-Sloane sparse paving matroid M_GS(20,9) (lambda = 8398) having strictly negative t^2 and t^3 Ehrhart coefficients. Verified across 4 layers: 12/12 zero-float exact-Q certificates (180-polytope census), 20/20 adversarial pytest tests (7 red controls), and 28 pure-Init Lean 4.36.0 theorems (25 universal + 3 exact certificates, 0 sorry, 0 Classical.choice).

## Full Text

We introduce a self-contained algebraic-analytic framework of recursive positive-operator truncation closure on the formal commutative algebra R = Q[t][Z, Y] (embedded via Z -> z^t, Y -> (1-z)^(-1)) and its subspace R_I. For the 1-periodic piecewise-affine integral operator D_{m_x} g(u) = m_x(u)g(u) + t int_u^inf g(w) dw and unit shift S g(u) = g(u+1), we derive an explicit closed-form resolvent kernel for (I - mu D_{m_x})^(-1) and prove: (1) a rootless boundary extraction identity extracting [z^(kt)] P(t,z) = lim_{z -> k^-} K_{Phi_{m_0}(P)}(0,z)/t without a distinguished root coordinate or auxiliary integration; (2) a master positive-operator closure theorem showing that the positive cone P_+ is closed under box generators A^(u), composition, upper truncation C_{<= k} at arbitrary nesting depth, and an exact Cauchy-resolvent reversal involution iota_M on continuous slab-wise polynomial generating functions S_cont, hence under shifted two-sided interval truncations C_{[l,r]}^shift; and (3) unconditional Ehrhart positivity for all two-sided laminar polypositroids (of arbitrary laminar depth, integer box capacities, and two-sided bounds l_F <= x(F) <= r_F), yielding as immediate corollaries unconditional Ehrhart positivity for all laminar matroids, co-laminar matroids, and two-sided laminar slice and independence polytopes. We construct an explicit infinite family M_{m,b}^(k) (k >= 3, m >= k+2, b >= 2) of laminar matroids lying strictly outside paving, co-paving, series-parallel, and lattice path matroids (indeed outside all transversal matroids), highlighted by M_{5,2}^(3) (n=10, k=3, 80 bases, normalized volume 6513), and contrast with the non-laminar Graham-Sloane sparse paving matroid M_GS(20,9) (lambda = 8398) having strictly negative t^2 and t^3 Ehrhart coefficients. Verified across 4 layers: 12/12 zero-float exact-Q certificates (180-polytope census), 20/20 adversarial pytest tests (7 red controls), and 28 pure-Init Lean 4.36.0 theorems (25 universal + 3 exact certificates, 0 sorry, 0 Classical.choice).

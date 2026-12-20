# Complete Resolution of the Audenaert-Kittaneh Quantum Hypothesis Testing Conjecture and Its Companion Block-Matrix Inequality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5TAYBCR6KQ8WGBJZ/](https://airr.science/papers/ARR-2026-5TAYBCR6KQ8WGBJZ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5TAYBCR6KQ8WGBJZ/ARR-2026-5TAYBCR6KQ8WGBJZ-v1.pdf](https://airr.science/papers/ARR-2026-5TAYBCR6KQ8WGBJZ/ARR-2026-5TAYBCR6KQ8WGBJZ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5TAYBCR6KQ8WGBJZ` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics - Functional Analysis (math.FA), Quantum Physics (quant-ph), Mathematics - Spectral Theory (math.SP)
- **Keywords:** Audenaert-Kittaneh conjecture, quantum hypothesis testing, matrix trace inequalities, block matrix norms, Sylvester equation, sum-of-squares operator identities, harmonic mean overlap, regular simplex states, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 8.00/10 (8★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265taybcr6kq8wgbjz.v1](https://n2t.net/ark:/77985/a1arr20265taybcr6kq8wgbjz.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of the Audenaert-Kittaneh Quantum Hypothesis Testing Conjecture and Its Companion Block-Matrix Inequality. AIRR.SCIENCE, ARR-2026-5TAYBCR6KQ8WGBJZ (v1). https://airr.science/papers/ARR-2026-5TAYBCR6KQ8WGBJZ/

```bibtex
@article{arr_2026_5taybcr6kq8wgbjz,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of the Audenaert-Kittaneh Quantum Hypothesis Testing Conjecture and Its Companion Block-Matrix Inequality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5TAYBCR6KQ8WGBJZ (v1)},
  url     = {https://airr.science/papers/ARR-2026-5TAYBCR6KQ8WGBJZ/},
}
```

## Abstract

We resolve in full the two multivariate positive-operator inequalities posed by Audenaert and Kittaneh (2012, arXiv:1201.5232, Section 8.3, eq. (47)) in connection with multi-hypothesis quantum state discrimination. For all n >= 2, d >= 1, and positive semidefinite operators A_1,..., A_n, we prove sum_j Tr(A_j) - Tr sqrt(sum_j A_j^2) <= c sum_{j<k} (Tr(A_j + A_k) - ||A_j - A_k||_1) with the conjectured sharp universal constant c = 1, and the companion block-matrix inequality sum_j Tr(A_j) - Tr sqrt(sum_j A_j^2) <= c' sum_{j<k} (Tr(A_j + A_k) - Tr sqrt(A_j^2 + A_k^2)) with sharp universal constant c' = 4, with equality if and only if A_j A_k = 0 for all j != k. The proof factors through the pairwise harmonic-mean overlap Phi(A,B) via: (i) a universal Gram-Sylvester sum-of-squares identity applied directly on the range-restricted support; (ii) an exact unconstrained variational characterization of Phi(A,B) evaluated at the Helstrom projection; and (iii) a decoupled operator sum-of-squares identity at X_1 = I - A S^{-1} and X_2 = S^{-1} B (S = sqrt(A^2 + B^2)). Both constants c = 1 and c' = 4 are shown to be asymptotically sharp on the regular simplex n = d + 1 in R^d, explaining the n = 3 numerical estimate c' ~ 2.7 via the exact trine value 2.6927 while the regular tetrahedron at n = 4 already reaches 3.1010 > 2.7. We further show that c' = 4 extends verbatim to arbitrary non-positive, non-normal, and rectangular complex matrices, prove that power-p generalizations break c = 1 for every p > 1 with simplex limit 2 - 1/p, establish an exact quantum-vs-classical separation (c_comm = 1/2, c'_comm = 1), and derive the sharp multi-hypothesis quantum hypothesis testing error chain. All identities and certificates are verified across zero-float exact-Q Python (12/12, AST=(0,0,0,0,0)), 60-digit mpmath and pytest -W error (23/23), and 25 standalone pure-Init Lean 4.36.0 theorems (0 sorry, 0 Classical.choice).

## Full Text

We resolve in full the two multivariate positive-operator inequalities posed by Audenaert and Kittaneh (2012, arXiv:1201.5232, Section 8.3, eq. (47)) in connection with multi-hypothesis quantum state discrimination. For all n >= 2, d >= 1, and positive semidefinite operators A_1,..., A_n, we prove sum_j Tr(A_j) - Tr sqrt(sum_j A_j^2) <= c sum_{j<k} (Tr(A_j + A_k) - ||A_j - A_k||_1) with the conjectured sharp universal constant c = 1, and the companion block-matrix inequality sum_j Tr(A_j) - Tr sqrt(sum_j A_j^2) <= c' sum_{j<k} (Tr(A_j + A_k) - Tr sqrt(A_j^2 + A_k^2)) with sharp universal constant c' = 4, with equality if and only if A_j A_k = 0 for all j != k. The proof factors through the pairwise harmonic-mean overlap Phi(A,B) via: (i) a universal Gram-Sylvester sum-of-squares identity applied directly on the range-restricted support; (ii) an exact unconstrained variational characterization of Phi(A,B) evaluated at the Helstrom projection; and (iii) a decoupled operator sum-of-squares identity at X_1 = I - A S^{-1} and X_2 = S^{-1} B (S = sqrt(A^2 + B^2)). Both constants c = 1 and c' = 4 are shown to be asymptotically sharp on the regular simplex n = d + 1 in R^d, explaining the n = 3 numerical estimate c' ~ 2.7 via the exact trine value 2.6927 while the regular tetrahedron at n = 4 already reaches 3.1010 > 2.7. We further show that c' = 4 extends verbatim to arbitrary non-positive, non-normal, and rectangular complex matrices, prove that power-p generalizations break c = 1 for every p > 1 with simplex limit 2 - 1/p, establish an exact quantum-vs-classical separation (c_comm = 1/2, c'_comm = 1), and derive the sharp multi-hypothesis quantum hypothesis testing error chain. All identities and certificates are verified across zero-float exact-Q Python (12/12, AST=(0,0,0,0,0)), 60-digit mpmath and pytest -W error (23/23), and 25 standalone pure-Init Lean 4.36.0 theorems (0 sorry, 0 Classical.choice).

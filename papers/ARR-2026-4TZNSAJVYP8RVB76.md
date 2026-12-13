# Quantized 1/q Uhlmann-Fidelity and 1/sqrt(q) Chordal Phase Transitions, Exact Linear-in-q Spectral Overlap Law, and General Mixed-State Thresholds for Quantum Antidistinguishability on Grassmannians Gr(q, F^d)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4TZNSAJVYP8RVB76/](https://airr.science/papers/ARR-2026-4TZNSAJVYP8RVB76/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4TZNSAJVYP8RVB76/ARR-2026-4TZNSAJVYP8RVB76-v1.pdf](https://airr.science/papers/ARR-2026-4TZNSAJVYP8RVB76/ARR-2026-4TZNSAJVYP8RVB76-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4TZNSAJVYP8RVB76` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Mathematics, Mathematical Physics, Probability Theory
- **Keywords:** quantum antidistinguishability, mixed quantum states, Grassmannian subspaces, Uhlmann fidelity, chordal overlap, Stiefel manifold packing, Sudakov-Fernique inequality, semidefinite programming duality, Welch-Grassmannian bound, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.23/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264tznsajvyp8rvb76.v1](https://n2t.net/ark:/77985/a1arr20264tznsajvyp8rvb76.v1)

## How to Cite

> Lluis Eriksson (2026). Quantized 1/q Uhlmann-Fidelity and 1/sqrt(q) Chordal Phase Transitions, Exact Linear-in-q Spectral Overlap Law, and General Mixed-State Thresholds for Quantum Antidistinguishability on Grassmannians Gr(q, F^d). AIRR.SCIENCE, ARR-2026-4TZNSAJVYP8RVB76 (v1). https://airr.science/papers/ARR-2026-4TZNSAJVYP8RVB76/

```bibtex
@article{arr_2026_4tznsajvyp8rvb76,
  author  = {Lluis Eriksson},
  title   = {{Quantized 1/q Uhlmann-Fidelity and 1/sqrt(q) Chordal Phase Transitions, Exact Linear-in-q Spectral Overlap Law, and General Mixed-State Thresholds for Quantum Antidistinguishability on Grassmannians Gr(q, F^d)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4TZNSAJVYP8RVB76 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4TZNSAJVYP8RVB76/},
}
```

## Abstract

We establish the complete, 100% self-contained theory of quantum antidistinguishability for mixed quantum states and q-dimensional Grassmannian subspaces Gr(q, F^d) (F in {R, C}, d_R = 1, d_C = 2), uncovering a sharp metric bifurcation across the three canonical Grassmannian overlaps: Uhlmann fidelity F(rho_i, rho_j) = (1/q)||Pi_{V_i} Pi_{V_j}||_1, chordal overlap c_HS(V_i, V_j) = sqrt((1/q) Tr(Pi_{V_i} Pi_{V_j})), and spectral overlap s_max(V_i, V_j) = ||Pi_{V_i} Pi_{V_j}||_op. Combining conic SDP duality, explicit Moore-Penrose linear right-inverse contraction, a 4-line subspace-overlap inequality for variable-dimension subspaces, and self-contained Sudakov-Fernique / Gordon-Komatsu-Mills Gaussian comparison, we prove that F and c_HS shatter into exact quantized walls lim F_opt^F(n; q) = 1/q and lim c_{HS,opt}^F(n; q) = 1/sqrt(q) approached within a rank-independent Theta(1/ln n) corridor [L^F(1), d_F/2] (width ratio < 4.835 for all q >= 1) enforced by rank-1 spectral concentration lambda_1 >= 1 - 5 d_F (q-1)/ln n. In contrast, s_max stays unquantized (limit 1) with both corridor endpoints scaling linearly in q ([q L^F(1), (d_F/2) q], strictly separating from F and c_HS at q >= 5 over C), proved via greedy Haar packing on St(q, F^D) at exact contraction radius b_D^2 = q(1-gamma)/(q(1-gamma)+D). We further extend the quantized wall to arbitrary non-uniform mixed states with minimum nonzero eigenvalue >= alpha (exposing an exact discontinuous jump from alpha on (0, 1/2] to 1 on (1/2, 1)), prove hyperplane radial-isotropy Parseval-frame duality at d = q+1, and establish the rank-independent Welch-Grassmannian feasibility floor c_{HS,opt}^F(n, k; q; d <= qk) >= sqrt((n-k)/(k(n-1))) under full-spark k-collapse (d <= qk). The algebraic, rational, and numerical skeleton is verified by 30 zero-import constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure zero-float exact-Q checks (C01-C16), and 43 adversarial tests.

## Full Text

We establish the complete, 100% self-contained theory of quantum antidistinguishability for mixed quantum states and q-dimensional Grassmannian subspaces Gr(q, F^d) (F in {R, C}, d_R = 1, d_C = 2), uncovering a sharp metric bifurcation across the three canonical Grassmannian overlaps: Uhlmann fidelity F(rho_i, rho_j) = (1/q)||Pi_{V_i} Pi_{V_j}||_1, chordal overlap c_HS(V_i, V_j) = sqrt((1/q) Tr(Pi_{V_i} Pi_{V_j})), and spectral overlap s_max(V_i, V_j) = ||Pi_{V_i} Pi_{V_j}||_op. Combining conic SDP duality, explicit Moore-Penrose linear right-inverse contraction, a 4-line subspace-overlap inequality for variable-dimension subspaces, and self-contained Sudakov-Fernique / Gordon-Komatsu-Mills Gaussian comparison, we prove that F and c_HS shatter into exact quantized walls lim F_opt^F(n; q) = 1/q and lim c_{HS,opt}^F(n; q) = 1/sqrt(q) approached within a rank-independent Theta(1/ln n) corridor [L^F(1), d_F/2] (width ratio < 4.835 for all q >= 1) enforced by rank-1 spectral concentration lambda_1 >= 1 - 5 d_F (q-1)/ln n. In contrast, s_max stays unquantized (limit 1) with both corridor endpoints scaling linearly in q ([q L^F(1), (d_F/2) q], strictly separating from F and c_HS at q >= 5 over C), proved via greedy Haar packing on St(q, F^D) at exact contraction radius b_D^2 = q(1-gamma)/(q(1-gamma)+D). We further extend the quantized wall to arbitrary non-uniform mixed states with minimum nonzero eigenvalue >= alpha (exposing an exact discontinuous jump from alpha on (0, 1/2] to 1 on (1/2, 1)), prove hyperplane radial-isotropy Parseval-frame duality at d = q+1, and establish the rank-independent Welch-Grassmannian feasibility floor c_{HS,opt}^F(n, k; q; d <= qk) >= sqrt((n-k)/(k(n-1))) under full-spark k-collapse (d <= qk). The algebraic, rational, and numerical skeleton is verified by 30 zero-import constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice), 16 AST-pure zero-float exact-Q checks (C01-C16), and 43 adversarial tests.

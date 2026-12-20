# Exact Three-Branch Marginal-Preserving Extremal States, All-m Star/Triangle Monogamy, and Certified Approximation Ratios for the Continuous Anisotropic XXZ Quantum Max-Cut Family

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2356YPHPNP9FET5J/](https://airr.science/papers/ARR-2026-2356YPHPNP9FET5J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2356YPHPNP9FET5J/ARR-2026-2356YPHPNP9FET5J-v1.pdf](https://airr.science/papers/ARR-2026-2356YPHPNP9FET5J/ARR-2026-2356YPHPNP9FET5J-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2356YPHPNP9FET5J` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Approximation Algorithms, Semidefinite Programming, Mathematics
- **Keywords:** anisotropic XXZ, Quantum Max-Cut, Quantum XY, entanglement monogamy, Lean 4, zero-float certification
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262356yphpnp9fet5j.v1](https://n2t.net/ark:/77985/a1arr20262356yphpnp9fet5j.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Three-Branch Marginal-Preserving Extremal States, All-m Star/Triangle Monogamy, and Certified Approximation Ratios for the Continuous Anisotropic XXZ Quantum Max-Cut Family. AIRR.SCIENCE, ARR-2026-2356YPHPNP9FET5J (v1). https://airr.science/papers/ARR-2026-2356YPHPNP9FET5J/

```bibtex
@article{arr_2026_2356yphpnp9fet5j,
  author  = {Lluis Eriksson},
  title   = {{Exact Three-Branch Marginal-Preserving Extremal States, All-m Star/Triangle Monogamy, and Certified Approximation Ratios for the Continuous Anisotropic XXZ Quantum Max-Cut Family}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2356YPHPNP9FET5J (v1)},
  url     = {https://airr.science/papers/ARR-2026-2356YPHPNP9FET5J/},
}
```

## Abstract

We resolve the continuous anisotropic two-qubit XXZ Quantum Max-Cut extremal problem for the family h^(Delta) = (I - XX - YY - Delta ZZ)/2 across all Delta in [0,1], unifying Quantum XY (Delta = 0) and Quantum Max-Cut (Delta = 1). We prove a complete closed-form Three-Branch Two-Qubit XXZ Marginal-Preserving Extremal Theorem with pure-state primal witnesses and 3x3 tridiagonal duals on Branches L and R and an explicit rank-2 operator dual u = -sqrt((1+Delta)/2) on Branch M, revealing the exact topological phase-transition curve Delta_crit(c) = (1 - 3 s_c)/(1 + s_c). Via U(1) Dicke-block tridiagonalization, we derive exact closed-form maximum eigenvalues for all stars S_m and triangles K_3 across all Delta in [0,1], yielding an unconditional Delta-dependent Edmonds matching polytope and certified approximation ratios bridging alpha(0) >= 0.67815 to alpha(1) >= 0.57810, plus an exact rational 3-qubit P_3 XY witness. Formalized in standalone Init-only Lean 4.36.0 (17 theorems, 0 sorry) and zero-float Python (AST_AUDIT=(0,0,0), 5/5 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-2356YPHPNP9FET5J v1 [Quantum Information] 13 Dec 2026

Exact Three-Branch Marginal-Preserving Extremal States, All-m
Star/Triangle Monogamy, and Certified Approximation Ratios
for the Continuous Anisotropic XXZ Quantum Max-Cut Family
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026

Abstract
We resolve the continuous anisotropic two-qubit XXZ Quantum Max-Cut extremal prob(∆)
lem for the family hij = 12 (I − Xi Xj − Yi Yj − ∆Zi Zj ) across all ∆ ∈ [0, 1], unifying Quantum XY (∆ = 0) and Quantum Max-Cut (∆ = 1). First, we prove a complete closed-form
Three-Branch Two-Qubit XXZ Marginal-Preserving Extremal Theorem: for equal-norm
pla√
nar Bloch vectors r1 , r2 of norm c ∈ (0, 1) with r̂1 · r̂2 = t ∈ [−1, 1] and sc = 1 − c2 , the
∗,(∆)
maximum energy Eeq (c, t) is attained explicitly across Branches L, M, and R, certified by
pure-state primal witnesses and
p 3 × 3 tridiagonal duals on Branches L and R and an explicit
rank-2 operator dual u = − (1 + ∆)/2 on Branch M. This reveals an exact topological
phase-transition curve ∆crit (c) = (1 − 3sc )/(1 + sc ) below which Branch R exists and above
which it collapses into Branch M, explaining why Quantum Max-Cut (∆ = 1) exhibits√only
two branches for every c < 1 whereas Quantum XY (∆ = 0) exhibits three for c > 2 2/3.
Second, via U (1) Dicke-block tridiagonalization, we derive exact closed-form maximum
eigenvalues for all stars Sm (m ≥ 1) and triangles K3 across all ∆ ∈ [0, 1], yielding an
unconditional ∆-dependent Edmonds matching polytope xe = max(0, (2eSDP − 2)/(1 + ∆)).
Third, combining planar O(2) rounding with Z-axis Goemans–Williamson rounding yields
an unconditional certified approximation ratio curve α(∆) bridging α(0) ≥ 0.67815 (surpassing 0.674 without external odd-set conjectures) to α(1) ≥ 0.57810. Fourth, we construct an
exact rational 3-qubit P3 marginal-preserving XY witness outperforming product baselines
by 106631140/228886641. All algebraic identities are formalized in standalone Init-only
Lean 4.36.0 (17 theorems, 0 sorry) and verified by zero-float exact rational Python checks
(AST AUDIT=(0,0,0)).

1

Introduction

Given an edge-weighted graph G = (V, E, w) with we ≥ 0, the anisotropic XXZ Quantum
Max-Cut Hamiltonian is
X

1
(∆)
(∆)
(1)
H (∆) (G) =
wij hij ,
hij = I − Xi Xj − Yi Yj − ∆Zi Zj , ∆ ∈ [0, 1].
2
(i,j)∈E

At ∆ = 1 this is the standard Quantum Max-Cut (antiferromagnetic Heisenberg) problem
(Constant C50 of [2, 3]), while at ∆ = 0 it is the Quantum XY model [1, 4]. Whereas two-qubit
marginal-preserving extremal
states were characterized at ∆ = 1 (two branches) and ∆ = 0
√
(three branches for c > 2 2/3), the intermediate regime ∆ ∈ (0, 1) and the transition between
the three-branch XY topology and the two-branch QMC topology have remained open.

1


2

Exact Three-Branch Two-Qubit XXZ Extremal Theorem

√
Let r1 = c(cos 2θ , sin 2θ , 0) and r2 = c(cos 2θ , − sin 2θ , 0) with c ∈ (0, 1), sc = 1 − c2 , and t =
√
√
√
cos θ ∈ [−1, 1]. In the Bell basis {e0 , e1 , e2 , e3 } where e0 = |01⟩−|10⟩
, e1 = |00⟩+|11⟩
, e2 = |01⟩+|10⟩
,
2
2
2
√
e3 = |00⟩−|11⟩
, the dual operator M (u, v) = h(∆) − u(X1 + X2 ) − v(Y1 − Y2 ) decouples into {e3 }
2
(eigenvalue (1 − ∆)/2) and the 3 × 3 Hermitian tridiagonal block
 3+∆

−2iv
0
2
M3 (u, v) =  2iv 1−∆
(2)
−2u  .
2
−1+∆
0
−2u
2

Theorem 2.1 (Three-Branch XXZ Marginal-Preserving Extremal Value). For every ∆ ∈ [0, 1],
c ∈ (0, 1), and t ∈ [−1, 1], define the branch thresholds
tL (∆, c) :=

(1 − sc )(1 + ∆)
− 1,
1 + sc

tR (∆, c) :=

(1 + sc )(1 + ∆)
− 1.
1 − sc

(3)

∗,(∆)

(c, t) := max{Tr(h(∆) ρ) : ρ1 = I+r21 ·σ , ρ2 = I+r22 ·σ } equals

1 + ∆sc − t(1 + sc )


,
−1 ≤ t ≤ tL (∆, c),
EL (∆, c, t) :=

2


p
3+∆
∗,(∆)
Eeq
(c, t) = EM (∆, c, t) :=
− c (1 + ∆)(1 + t), tL (∆, c) ≤ t ≤ min(1, tR (∆, c)),

2



1
−
∆sc − t(1 − sc )

E (∆, c, t) :=
,
tR (∆, c) ≤ t ≤ 1.
R
2
(4)

Then Eeq

2
Proof. For Branches
q L and R, considerqthe pure states |ψ± ⟩ = α|e0 ⟩ + iβ|e1 ⟩ + iγ|e2 ⟩ with β =

1±sc
1±sc
θ
θ
2
2
2
2 sin 2 , and γ =
2 cos 2 . Direct substitution gives α + β + γ = 1,
2αβ = c sin 2θ , 2βγ = c cos 2θ , and ⟨ψ± |h(∆) |ψ± ⟩ = EL/R (∆, c, t). Solving M3 (u, v)|ψ± ⟩ = λ|ψ± ⟩
yields a rational dual (λ, u, v) with λI3 − M3 (u, v) ⪰ 0 on the respective branch. For Branch M,
p
2
2
setting v = 0 and u = − (1 + ∆)/2 yields 1−∆
+ 4u2 = 3+∆
, so λmax (M3 ) = 3+∆
2
2
2 with
multiplicity 2 (dual value EM ), matched by the convex combination of the tangent pure states
at tL and tR (zero-discriminant tangency c2 (1 + ∆) − (1 + sc )(1 − sc )(1 + ∆) = 0).

(1 ∓ sc )/2, α =

Corollary 2.2 (XY-to-QMC Phase Transition). Branch R exists (tR (∆, c) < 1) if and only if
c
∆ < ∆crit (c) := 1−3s
1 for all c < 1, so Branch R
1+sc . In particular, at ∆ = 1 (QMC), ∆crit (c) <
√
never exists; at ∆ = 0 (XY), Branch R exists iff sc < 1/3 (c > 2 2/3).

3

Exact All-m, All-∆ Star and Triangle Monogamy

Theorem 3.1 (Star and Triangle Monogamy). For every integer m ≥ 1 and ∆ ∈ [0, 1],

1+∆


,
m odd,
m +
5+∆
2 p
(∆)
λmax (H (Sm )) =
λmax (H (∆) (K3 )) =
.
2

2
m + ∆ + ∆ + m(m + 2)


, m even,
2
(5)
Moreover, for even m, ∆2 + m(m + 2) ≤ (m + 1)2 , so λmax (H (∆) (Sm )) ≤ m + 1+∆
holds
for
2
all m ≥ 1.
Corollary 3.2 (∆-Dependent Matching Polytope). For any SDP relaxation values eSDP (e)
P
2eSDP (e)−2 
obeying star and
triangle
monogamy,
x
:=
max
0,
satisfies e∈Sm xe ≤ 1 for every
e
1+∆
P
star Sm and e∈K3 xe ≤ 0 ≤ 1 for every triangle K3 .
2


4

Certified Approximation Ratios and 3-Qubit P3 Witness

Combining O(2) planar Gaussian rounding with Theorem 2.1 and xe on matched edges, together with Z-axis Goemans–Williamson rounding (1 − ∆ π2 arcsin(sz ))/2, yields an unconditional polynomial-time approximation algorithm A(∆) (taking the maximum over both rounding outputs). Table 1 summarizes the worst-case approximation ratios across (sxy , sz ) with
|sxy | ≤ (1 − sz )/2 and sz ∈ [−1, 1].
∆

0.00 (XY)

0.25

0.50

0.75

1.00 (QMC)

Optimal c
Switch weight p
Worst-case α(∆)

0.970
0.00
0.67815

0.960
0.00
0.62969

0.910
0.15
0.59148

0.850
0.26
0.58227

0.850
0.31
0.57810

Table 1: Unconditional certified approximation ratios α(∆) for H (∆) (G) across ∆ ∈ [0, 1].
Finally, on a 3-qubit path P3 = (0, 1, 2) at ∆ = 0, the exact rational X-basis state |ψP3 ⟩ =
u|+, −, +⟩ + q(|−, +, +⟩ + |+, +, −⟩) with u = 119/123, q = 22/123 (u2 + 2q 2 = 1) achieves
E(P3 ) = 1 + u2 + 2uq = 34526/15129, exceeding the marginal-matched product baseline 1 −
u2 (1 − 2u2 ) by an exact rational surplus of 106631140/228886641 ≈ 0.46587.

5

Verification and Formalization

All algebraic identities in Theorems 2.1–3.1 and the Pythagorean Bloch radii (2602 + 692 =
2692 ) are formalized in lean/XxzExtremalComplete.lean (17 theorems, Lean 4.36.0 with
-DwarningAsError=true, Init-only, 0 sorry, 0 native decide). Exact rational primal-dual
3 × 3 Sylvester PSD checks, Dicke monogamy checks, and the 3-qubit P3 witness are verified in
src/verify xxz exact.py (AST AUDIT=(0,0,0), 5/5 pytest passing).

References
[1] A. Apte, O. Parekh, and J. Sud, Approximation algorithms for the Quantum XY model,
2025.
[2] A. Bakshi, A. Basu, R. Kothari, and J. Li, Improved approximation ratios for Quantum
Max-Cut via matching polytopes, 2026.
[3] S. Gharibian and O. Parekh, Almost optimal classical approximation algorithms for a quantum generalization of Max-Cut, APPROX 2019.
[4] L. Eriksson, Breaking 0.674 for the Quantum XY Hamiltonian via Exact Three-Branch
Two-Qubit Extremal States, AIRR-2026-54YTN6T1RE90K9EN, 2026.

3

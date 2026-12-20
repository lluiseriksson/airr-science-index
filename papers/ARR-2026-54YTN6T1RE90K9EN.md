# Breaking 0.674 for the Quantum XY Hamiltonian via Exact Three-Branch Two-Qubit Extremal States

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-54YTN6T1RE90K9EN/](https://airr.science/papers/ARR-2026-54YTN6T1RE90K9EN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-54YTN6T1RE90K9EN/ARR-2026-54YTN6T1RE90K9EN-v1.pdf](https://airr.science/papers/ARR-2026-54YTN6T1RE90K9EN/ARR-2026-54YTN6T1RE90K9EN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-54YTN6T1RE90K9EN` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Approximation Algorithms, Semidefinite Programming, Mathematics
- **Keywords:** Quantum XY Hamiltonian, local Hamiltonians, approximation algorithms, semidefinite programming, entanglement monogamy, zero-float certification, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.80/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202654ytn6t1re90k9en.v1](https://n2t.net/ark:/77985/a1arr202654ytn6t1re90k9en.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking 0.674 for the Quantum XY Hamiltonian via Exact Three-Branch Two-Qubit Extremal States. AIRR.SCIENCE, ARR-2026-54YTN6T1RE90K9EN (v1). https://airr.science/papers/ARR-2026-54YTN6T1RE90K9EN/

```bibtex
@article{arr_2026_54ytn6t1re90k9en,
  author  = {Lluis Eriksson},
  title   = {{Breaking 0.674 for the Quantum XY Hamiltonian via Exact Three-Branch Two-Qubit Extremal States}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-54YTN6T1RE90K9EN (v1)},
  url     = {https://airr.science/papers/ARR-2026-54YTN6T1RE90K9EN/},
}
```

## Abstract

We establish new polynomial-time approximation ratios for the Quantum XY Hamiltonian H^XY(G) = sum_{(i,j) in E} w_{ij} h^XY_{ij} with h^XY_{ij} = (1/2)(I_i I_j - X_i X_j - Y_i Y_j) and w_{ij} >= 0, surpassing the standing 0.674 polynomial-time record of Apte-Parekh-Sud (2025) and Bakshi-Basu-Kothari-Li (2026) as well as the classical 0.649 record of Gharibian-Parekh (2019). Our core structural result is a closed-form Exact Three-Branch Two-Qubit XY Marginal-Preserving Extremal Theorem: for any pair of equal-norm planar XY Bloch vectors r_1, r_2 of norm c in (0,1) with r_1_hat. r_2_hat = t in [-1,1] and s_c = sqrt(1-c^2), the maximum two-qubit energy max_rho Tr(h^XY rho) over all density matrices with exact single-qubit marginals r_1, r_2 admits a complete primal-dual exact characterization across three regimes (Branches L, M, and R), with an explicit rank-2 operator dual on Branch M and exact 3x3 tridiagonal sum-of-squares duals on Branches L and R. Unlike Quantum Max-Cut, the realized matching gain Delta_XY(c,t) = E^{*,XY}_eq(c,t) - (1-c^2 t)/2 is strictly positive across all t in [-1,1], enabling a single pure polynomial-time algorithm A_XY(c) (zero mixing with maximally entangled matchings, mu = 1) via pointwise maximum-weight Edmonds matching on O(2)-symmetrized 2D Gaussian rounding. We also give self-contained three-line total-spin proofs of star monogamy lambda_max(H^XY(S_m)) <= m + 1/2 and triangle monogamy lambda_max(H^XY(K_3)) = 5/2, yielding unconditional Edmonds matching scaling d = 4/5 (and d = 2/3 from stars alone). Evaluating A_XY(c) at the exact Pythagorean Bloch radius c = 260/269, s_c = 69/269 (260^2 + 69^2 = 269^2) and certifying all s in [-1,1] via 128-bit zero-float interval arithmetic (51 contiguous segments on [-1,-1/2]) together with a standalone Init-only Lean 4.36.0 library (23 audited theorems, 0 sorry, 0 native_decide, no Mathlib), we prove: (1) alpha >= 0.68510 (numerical minimum 0.685172, +0.01117 above 0.674) under the full matching polytope (d = 1, [APS25]+[BBKL26]); (2) alpha >= 0.67865 (numerical minimum 0.678717, exceeding 0.674 unconditionally without invoking [BBKL26]) via stars + K_3 triangles (d = 4/5); and (3) alpha >= 0.67300 (numerical minimum 0.673068, +0.02407 above [GP19]) via stars alone (d = 2/3). All three bounds hold simultaneously and strictly stronger under the shifted PSD convention h_tilde^XY = h^XY + (1/2) I.

## Full Text

AIRR.SCIENCE · ARR-2026-54YTN6T1RE90K9EN v1 [Quantum Information] 10 Dec 2026

Breaking 0.674 for the Quantum XY Hamiltonian via
Exact Three-Branch Two-Qubit Extremal States
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science · AIRR Record ARR-2026-54YTN6T1RE90K9EN

December 10, 2026
Abstract
We establish
new
polynomial-time
approximation
ratios for the Quantum XY Hamiltonian
P
1
XY
H XY (G) = (i,j)∈E wij hXY
ij with hij = 2 (Ii Ij − Xi Xj − Yi Yj ) and wij ≥ 0, surpassing the
standing 0.674 polynomial-time record of Apte–Parekh–Sud (2025) and Bakshi–Basu–Kothari–Li
(2026) as well as the classical 0.649 record of Gharibian–Parekh (2019). Our core structural result
is a closed-form Exact Three-Branch Two-Qubit XY Marginal-Preserving Extremal Theorem:
for any pair of equal-norm planar
XY Bloch vectors ⃗r1 , ⃗r2 ∈ R2 × {0} of norm c ∈ (0, 1) with
√
r̂1 · r̂2 = t ∈ [−1, 1] and sc = 1 − c2 , the maximum two-qubit energy maxρ Tr(hXY ρ) over all
density matrices with exact single-qubit marginals ⃗r1 , ⃗r2 admits a complete primal–dual exact
characterization across three regimes (Branches L, M, and R), with an explicit rank-2 operator
dual on the central Branch M and exact 3 × 3 tridiagonal sum-of-squares duals on Branches L
2
t
∗,XY
and R. Unlike Quantum Max-Cut, the realized matching gain ∆XY (c, t) = Eeq
(c, t) − 1−c
2
is strictly positive across all t ∈ [−1, 1], enabling a single pure polynomial-time algorithm
AXY (c) (zero mixing with maximally entangled matchings, µ = 1) via pointwise maximum-weight
Edmonds matching on O(2)-symmetrized 2D Gaussian rounding. Evaluating AXY (c) at the exact
69
2
2
2
Pythagorean Bloch radius c = 260
269 , sc = 269 (260 + 69 = 269 ) and certifying all s ∈ [−1, 1]
via 128-bit zero-float interval arithmetic (51 contiguous segments on [−1, −1/2]) together with
a standalone Init-only Lean 4.36.0 formalization (0 sorry, 0 native_decide, no Mathlib), we
prove:
1. α ≥ 0.68510 (numerical minimum 0.685172, +0.01117 above 0.674) under the full matching
polytope (d = 1, [2, 3]);
2. α ≥ 0.67865 (numerical minimum 0.678717, exceeding 0.674 unconditionally without
invoking [3]) using only a three-line total-spin proof of star and triangle (K3 ) monogamy
(d = 4/5);
3. α ≥ 0.67300 (numerical minimum 0.673068, +0.02407 above [5]) using star monogamy
alone (d = 2/3).
All three bounds hold simultaneously (and strictly stronger) under the shifted positive-semidefinite
1
1
XY
convention e
hXY
ij = Ii Ij − 2 (Xi Xj + Yi Yj ) = hij + 2 Iij .

1

Introduction

Given a weighted undirected graph G = (V, E, w) with we ≥ 0 for all e ∈ E and total weight
P
W (G) = e∈E we , the Quantum XY Hamiltonian on n = |V | qubits is
H XY (G) =

X

wij hXY
ij ,

hXY
=
ij

(i,j)∈E


1
Ii Ij − Xi Xj − Yi Yj ,
2

(1)

where Xi , Yi , Zi denote the Pauli matrices acting on qubit i. In the Bell basis {|ψ − ⟩, |ϕ+ ⟩, |ψ + ⟩, |ϕ− ⟩},
3 1
1 1
hXY
ij is diagonal with eigenvalues 2 , 2 , − 2 , 2 . On classical Pauli-X basis states |z⟩ it assigns energy 1
to cut edges and 0 to uncut edges, while on the singlet |ψ − ⟩ it attains 32 and on 14 I it has energy 12 .
The goal of the Quantum XY approximation problem is to output in polynomial time a classical
description of an n-qubit quantum state ρ satisfying Tr(H XY (G)ρ) ≥ α λmax (H XY (G)) for every
positively weighted graph G.
1


Prior work and standing records. Gharibian and Parekh [5] initiated the study of approximation
algorithms for Quantum Max-Cut (QMC) and the Quantum XY Hamiltonian, obtaining a polynomial2 (s)
time product-state approximation ratio of 0.649 for XY (specifically mins∈[−1,1/2) 1−F
1−2s ≈ 0.649915
at s ≈ −0.88 via two-dimensional Gaussian rounding [5, 7]). This 0.649 benchmark stood unbroken
for seven years until Apte, Parekh, and Sud [2] connected H XY (G) to the adjacency spectra of
token graphs, proved star monogamy unconditionally ([2, Lemma 10]), and showed that their
matching-polytope token-graph conjecture ([2, Lemma 2]) implies a non-efficient 5/7 ≈ 0.7143
existence ratio ([2, Corollary 6]) and an efficient 0.674-approximation ([2, Corollary 7]) obtained by
taking the better of a rounded product state and a pure singlet matching state ρM . In May 2026,
Bakshi, Basu, Kothari, and Li [3] proved the token-graph eigenvalue conjecture of [2] via Kikuchi
graphs, making the 0.674 polynomial-time ratio unconditional ([3, Theorem 1.3]). Notice that [2, 3]
take max(PROD, MATCH) without partial entanglement, leaving open whether partially entangled
matchings—which improved QMC in [1]—can push Quantum XY well past 0.674.
Conventions and shifted PSD dominance. While [5] and [2, Eq. (12), Sec. 3.2, App. E.2]
1
define hXY
ij = 2 (Ii Ij − Xi Xj − Yi Yj ) (which is not positive semidefinite because its smallest eigenvalue
e XY = Ii Ij − 1 (Xi Xj + Yi Yj ) = hXY + 1 Iij
is − 21 ), [3, Sec. 1] writes the shifted PSD local term h
ij
ij
2
2
with eigenvalues {2, 1, 1, 0}. Because adding + 12 W (G) to both numerator and denominator strictly
increases any ratio α ≤ 1 (Proposition 4.2, kernel-verified as xy_shifted_psd_dominance), every
approximation guarantee proved in this paper for H XY (G) automatically holds—and is strictly
e XY .
e XY (G) = P we h
stronger—for H
e
e
Our contributions. We advance the Quantum XY approximation problem on four fronts:
1. Exact Three-Branch Two-Qubit XY Extremal Theorem (Theorem 2.1): We solve the
exact 4 × 4 Hermitian semidefinite program maximizing Tr(hXY ρ) over all two-qubit density
matrices with equal-norm planar XY Bloch marginals ⃗r1 , ⃗r2 of norm c ∈ (0, 1) and inner
product r̂1 · r̂2 = t ∈ [−1, 1]. Unlike QMC (which has two branches), the XY extremal curve
∗,XY (c, t) exhibits three exact regimes—two rank-1 linear wings (Branches L and R) bridged
Eeq
√
by a rank-2 curved arc 32 − c 1 + t (Branch M)—with an elementary one-line operator dual on
Branch M and exact 3 × 3 tridiagonal sum-of-squares duals on Branches L and R, satisfying
all six single-qubit Pauli constraints identically.
2. Strictly Positive Realized Matching Gain and Zero-Mixing Algorithm (Section 4):
∗,XY (c, t) − 1−c2 t is strictly positive
We prove that the realized matching gain ∆XY (c, t) = Eeq
2
for all t ∈ [−1, 1] (Lemma 4.1). Consequently, a single pure algorithm AXY (c)—solving the
O(2)-symmetrized SDP, sampling two i.i.d. Gaussians g (1) , g (2) ∼ N (0, In ), running Edmonds’
blossom algorithm pointwise on the positive realized gains we ∆XY (c, r̂i · r̂j ), and preparing
ρ∗,XY
on matched edges—requires zero surrogate error, zero correlation gap, and zero mixing
ij
with ρM (µ = 1).
3. Three-Line Total-Spin Star and Triangle Monogamy (Section 3): Using a single
operator sum-of-squares identity in the total-spin representation of leaves, we give self-contained
three-line proofs of λmax (H XY (Sm )) ≤ m + 12 for all stars Sm and λmax (H XY (K3 )) = 52 for
triangles, yielding unconditional Edmonds matching scaling d = 45 (and d = 23 from stars alone)
without invoking [3].
4. Zero-Float and Standalone Lean 4.36.0 Certification of Three New Records (Theo69
2
2
2
rem 5.1): At the exact Pythagorean radius c = 260
269 , sc = 269 (260 + 69 = 269 ), we certify
across all s ∈ [−1, 1] via zero-float C99 __int128 arithmetic, AST-audited exact rational
Python, 25-digit mpmath.quad, and standalone Init-only Lean 4.36.0: α ≥ 0.68510 (d = 1,
numerical 0.685172), α ≥ 0.67865 (d = 4/5, numerical 0.678717, exceeding [3] unconditionally),
and α ≥ 0.67300 (d = 2/3, numerical 0.673068).

2


2

Exact Three-Branch Two-Qubit XY Extremal Theorem

Consider two qubits with equal-norm planar XY single-qubit Bloch vectors
⃗r1 = c(cos ϕ1 , sin ϕ1 , 0),

⃗r2 = c(cos ϕ2 , sin ϕ2 , 0),

c ∈ (0, 1),

√
with sc := 1 − c2 p
∈ (0, 1), relative angle θ = ϕ1 − ϕ2 , cosine
p t = cos θp ∈ [−1, 1], and half2
angle variable q := (1 + t)/2 ∈ [0, 1] (so q = (1 + t)/2 and 1 − q 2 = (1 − t)/2). Because
hXY = 12 (I − X1 X2 − Y1 Y2 ) is invariant under simultaneous SO(2) rotations around the Z-axis, we
2
so that
may rotate the XY plane by − ϕ1 +ϕ
2
q

⃗r1 + ⃗r2 = (2cq, 0, 0),

⃗r1 − ⃗r2 = 0, 2c 1 − q 2 , 0 ,

(2)


meaning the six single-qubit Pauli marginal constraints on a two-qubit density matrix ρ ⪰ 0 (Tr ρ = 1)
are:
q

Tr((X1 + X2 )ρ) = 2cq,

Tr((Y1 − Y2 )ρ) = 2c 1 − q 2 ,

Tr((X1 − X2 )ρ) = 0,

Tr((Y1 + Y2 )ρ) = 0,

Tr(Z1 ρ) = Tr(Z2 ρ) = 0.

(3)

Theorem 2.1 (Exact Three-Branch
Two-Qubit XY Marginal-Preserving Extremal Energy). For
√
2
every c ∈ (0, 1) with sc = 1 − c and every t ∈ [−1, 1], define the exact thresholds
tL :=

2sc
(1 − sc )2
−1=−
∈ (−1, 0),
c2
1 + sc

tR :=

2sc
(1 + sc )2
−1=+
∈ (0, ∞).
c2
1 − sc

(4)

∗,XY (c, t) := max{Tr(hXY ρ) : ρ ⪰ 0, Tr ρ = 1, (3) holds} equals
Then the maximum XY energy Eeq

∗,XY
Eeq
(c, t) =


1 1 + sc

 −
t,


2
2



3
√

− c 1 + t,


2






 1 − 1 − sc t,

2

2

√
c 1 + t ≤ 1 − sc

(t ≤ tL , Branch L, rank 1),

√
1 − sc ≤ c 1 + t ≤ 1 + sc
√
c 1 + t ≥ 1 + sc

(tL ≤ t ≤ tR , Branch M, rank 2), (5)

(t ≥ tR , Branch R, rank 1).

∗,XY (c, t) − 1 − 1+sc t , is
Moreover, the excess above the Branch L linear baseline, δcXY (t) := Eeq
2
2
C 1 -smooth, nonnegative, and nondecreasing on [−1, 1] (strictly increasing on [tL , 1]), with exact
closed form


δcXY (t) =



0,




 √







t ≤ tL ,
2

c 1 + t − (1 − sc )
,
2(1 − sc )

tL ≤ t ≤ min(tR , 1),

sc t,

tR ≤ t ≤ 1

(6)

(nonempty iff tR < 1 ⇐⇒ sc < 13 ).

Proof. Work in the orthonormal rotated Bell basis B = |e0 ⟩ = |ψ − ⟩, |e1 ⟩ = i|ϕ+ ⟩, |e2 ⟩ =
√
√
i|ψ + ⟩, |e3 ⟩ = |ϕ− ⟩ , where |ψ ± ⟩ = |01⟩±|10⟩
and |ϕ± ⟩ = |00⟩±|11⟩
. Direct calculation in B yields the
2
2
real symmetric representations:


0
2

Y 1 − Y2 = 
0
0



hXY = diag 32 , 12 , − 21 , 12 ,

2
0
0
0

0
0
0
0

0
0

,
0
0


0
0

X1 + X2 = 
0
0


0
0
2
0

0
2
0
0

0
0

,
0
0


while X1 − X2 , Y1 + Y2 , Z1 , and Z2 have zero real part on the diagonal and off-diagonal entries
of the upper-left 3 × 3 block {e0 , e1 , e2 } and at (3, 3) (they either couple {e0 , e1 , e2 } to e3 or are
3


purely imaginary on the 3 × 3 block). Hence any real symmetric block-diagonal density matrix
ρ = ρ3 ⊕ (1 − p − a − b) with




p u w


ρ3 =  u a v  ,
w v b

c 1 − q2
u :=
,
2
p

v :=

cq
,
2

(7)

satisfies all six Pauli marginal constraints (3) identically. Indeed, Tr((Y1 − Y2 )ρ) = 4u = 2c 1 − q 2 ,
Tr((X1 + X2 )ρ) = 4v = 2cq, and the four remaining marginals vanish by parity/reality of ρ3 ⊕ (1 −
p − a − b). The objective is
p

Tr(hXY ρ) =

3
1
1
1
1
p + a − b + (1 − p − a − b) = + (p − b).
2
2
2
2
2

Primal feasibility and reduction. Set w := uv/a for any a > 0. By the exact sum-of-squares
identity (kernel-verified over Z in Lean 4.36.0 as xy_primal_sos_identity and xy_primal_psd):
a ξ ⊤ ρ3 ξ = (uξ0 + aξ1 + vξ2 )2 + (ap − u2 )ξ02 + (ab − v 2 )ξ22

(8)

∀ξ ∈ R3 ,

ρ3 ⪰ 0 holds whenever a > 0, p ≥ u2 /a, and b ≥ v 2 /a. To maximize p − b subject to p + a + b ≤ 1,
we saturate b = v 2 /a and p = 1 − a − b = 1 − a − v 2 /a (so the |ϕ− ⟩ weight is 0). The remaining
constraint p ≥ u2 /a is equivalent to
a(1 − a) ≥ u2 + v 2 =

c2
4


⇐⇒

a∈
2 2

1 − sc 1 + sc
,
.
2
2


Thus the primal value is 12 + (1 − a − 2v 2 /a) = 32 − a + c2aq , and minimizing the convex function
2 2
c 1+sc
a 7→ a + c2aq over a ∈ [ 1−s
immediately attains the three branches of (5):
2 , 2 ]√
√
cq
c2 q 2
c 1+t
∗
∗
XY ρ) =
c 1+sc
√
• Branch M (a = 2 =
∈ [ 1−s
2
2 , 2 ]): a + 2a∗ = c 1 + t, giving Tr(h
√
3
2
ab − v 2 = 0 (rank 2).
2 − c 1 + t with ap − u > 0 and
√
cq
1−s
c
• Branch L ( √2 ≤ 2 c ⇐⇒ c 1 + t ≤ 1 − sc ): clamped at a∗ = 1−s
with ap = u2 and
2


c)
1+sc
1+sc
2
1
c
ab = v 2 (rank 1). Since 1−s
= 2(1+s
, we obtain 23 − 1−s
2 − 2 (1 + t) = 2 − 2 t.
c2
c
√
c
c
⇐⇒ c 1 + t ≥ 1 + sc ): clamped at a∗ = 1+s
• Branch R ( √cq2 ≥ 1+s
(rank 1), giving
2
2

1+sc
1−sc
1−sc
3
1
2 − 2 − 2 (1 + t) = 2 − 2 t.

Exact dual optimality certificates. For every valid ρ satisfying (3), any Hermitian dual operator
Y = λ0 I + λy (Y1 − Y2 ) + λx (X1 + X2 ) − hXY ⪰ 0 proves
q

Tr(hXY ρ) ≤ λ0 + 2c 1 − q 2 λy + 2cq λx .
In the basis B, Y = Y3 ⊕ (λ0 − 12 ) where Y3 is the real symmetric 3 × 3 tridiagonal matrix
d0 y 0


Y3 =  y d1 x  ,
0 x d2




d0 = λ0 − 32 ,

d1 = λ0 − 12 ,

d2 = λ0 + 12 ,

y = 2λy ,

x = 2λx .

1
• Branch M dual: Set λ0 = 23 , λy = 0, λx = − 2√
. Then
2

√ !
3
1
1
−
2
XY
√
YM = I − √ (X1 + X2 ) − h
= 0⊕
⊕1 ⪰ 0
−
2
2
2
2
(rank 2, zero determinant on the middle
√ 2 × 2 block; kernel-verified in xy_dual_branchM_psd),
√ = 3 − c 1 + t, matching the primal identically.
giving Tr(hXY ρ) ≤ 32 − 2cq
2
2
4


√
2sc
1
c
• Branch L dual (c 1 + t < 1 − sc , i.e., t < − 1+s
): Set τ := 1−s
2 ∈ (0, 2 ), so 1 − 2τ = sc > 0
c
2

2

and u2 + v 2 = c4 = τ (1 − τ ), while u2 − v 2 = − c4t . Solving complementary slackness Y3 |v ∗ ⟩ = 0
√
on the rank-1 primal eigenvector |v ∗ ⟩ = ( √uτ , τ , √vτ )⊤ gives y = −d0 u/τ , x = −d2 v/τ , and
d0 u2 + d2 v 2 = d1 τ 2 . Since d0 = d1 − 1 and d2 = d1 + 1, this linear equation solves explicitly to
d1 =

u2 − v 2
1 + sc
c2 t
= −
t > 1,
= −
τ (1 − 2τ )
4τ sc
2sc

whence d0 = d1 − 1 > 0, d2 = d1 + 1 > 2, and λ0 = d1 + 12 > 32 . The exact tridiagonal Schur
complement vanishes identically:
d0 d1 d2 − d2 y − d0 x = d0 d2
2

2

d0 u2 + d2 v 2
d1 −
τ2

!

= 0,

so Y3 ⪰ 0 follows immediately from the 3 × 3 tridiagonal SOS identity (xy_dual_tridiag_psd):
d0 d2 (ξ ⊤ Y3 ξ) = d2 (d0 ξ0 + yξ1 )2 + d0 (d2 ξ2 + xξ1 )2 + (d0 d1 d2 − d2 y 2 − d0 x2 )ξ12 ≥ 0.

(9)

Finally, the dual objective equals
λ0 + 2uy + 2vx =


1
d1 +
2


−

2(d0 u2 + d2 v 2 )
1
1 1 + sc
= + d1 (1 − 2τ ) = −
t,
τ
2
2
2

matching Branch L identically (and
√ collapsing continuously to YM at the boundary t = tL ,
where d1 = 1, d0 = √
0, y = 0, x = − 2).
2sc
c
• Branch R dual (c 1 + t > 1 + sc , i.e., t > 1−s
): Set τ := 1+s
so 1 − 2τ = −sc . The exact
2
c
2
2
2
same complementary slackness equation d0 u + d2 v = d1 τ gives
d1 =

c2 t
1 − sc
=
t > 1,
4τ sc
2sc

so d0 = d1 − 1 > 0, d2 = d1 + 1 > 2, y = −d0 u/τ , x = −d2 v/τ , the Schur complement vanishes
c
identically, Y3 ⪰ 0 by (9), and the dual objective is 12 + d1 (1 − 2τ ) = 12 − d1 sc = 12 − 1−s
2 t,
matching Branch R identically.
Finally, (6) follows on Branch M from the exact algebraic identity (xy_excess_branchM_identity):

√
√
√
2
3
1 1 + sc
2(1−sc )
−c 1+t− +
t = 2(1−sc )(1−c 1 + t)+c2 t = c 1 + t−(1−sc ) ≥ 0,
2
2
2


1+sc
1
c
and on Branch R from ( 12 − 1−s
2 t) − ( 2 − 2 t) = sc t > 0. Both pieces match in value and derivative
at tL and tR , completing the proof.

Remark 2.2 (Relation to two-qubit singlet-fidelity and QMC bounds). Theorem 2.1 contrasts sharply
∗,QMC (c, t), which has only two branches
with the two-qubit equal-norm QMC extremal energy Eeq
(a linear wing joined to a curved arc, with ∆QMC (c, t) vanishing at t = 1 and requiring MATCH
mixing). In the planar XY problem, the decoupling of |ϕ− ⟩ leaves a 1-parameter variational problem
2 2
c 1+sc
mina (a + c2aq ) over the finite interval [ 1−s
2 , 2 ], producing a third exact linear regime (Branch R)
1
69
69
whenever sc < 3 (so tR < 1, which holds at our optimal c = 260
269 , sc = 269 ≈ 0.2565, tR = 100 ).

3

Self-Contained Total-Spin Monogamy for Stars and Triangles

Before stating the algorithm, we give self-contained three-line proofs of the exact star and triangle spectral monogamy bounds for H XY , which underpin our unconditional d = 23 and d = 45
approximation guarantees.
Theorem 3.1 (Total-Spin Monogamy for Stars and Triangles). For every integer m ≥ 1, the star
graph Sm and the triangle K3 satisfy:
5


1
1. λmax (H XY (Sm )) ≤ m + (tight for all odd m; cf. [2, Lemma 10]).
2
5
2. λmax (H XY (K3 )) = .
2
Consequently, for any n-qubit quantum state ρ on a graph G = (V, E) with edge correlations
se = 12 Tr((Xi Xj + Yi Yj )ρ) and matching weights ze := max(0, −1 − 2se ) ∈ [0, 1]:
X

ze ≤ 1

(∀v ∈ V ),

X

and

e∋v

ze ≤ 1

(∀ triangles T ⊆ V ).

(10)

e∈E(T )

Hence the scaled vector 23 z (using stars only) and 45 z (using stars and triangles) lie unconditionally
inside the exact Edmonds matching polytope M(G).
α
Proof. (1) Star Sm . Label the center qubit 0 and the leaves 1, . . . , m, and let Sα := 12 m
j=1 σj
⃗ 2 = Sx2 + Sy2 + Sz2 . Then
(α ∈ {x, y, z}) be the total spin operators of the m leaves, with S
H XY (Sm ) = m
2 I − (X0 Sx + Y0 Sy ). Using X0 Y0 = iZ0 , Y0 X0 = −iZ0 , and [Sx , Sy ] = iSz , we obtain
the exact operator sum-of-squares identity

P

1
(X0 Sx + Y0 Sy )2 + Sz + Z0
2


2


1
= Sx2 + Sy2 − Z0 Sz + Sz2 + Z0 Sz + I
4


⃗ 2 + 1 I.
= S
4

⃗ 2 ⪯ m ( m + 1)I, it follows that
Since the total spin of m spin- 21 particles satisfies S
2 2
(X0 Sx + Y0 Sy ) ⪯
2


m
2


m
1
+1 +
I =
2
4


m+1
2

2

I,

XY (S )) ≤ m + m+1 = m + 1 .
so ∥X0 Sx + Y0 Sy ∥op ≤ m+1
m
2 and λmax (H
2
2
2

(2) Triangle K3 . Let Sα = 12 (σ1α +σ2α +σ3α ) on three qubits. Because X1 X2 +X2 X3 +X3 X1 = 2Sx2 − 23 I
and Y1 Y2 + Y2 Y3 + Y3 Y1 = 2Sy2 − 32 I, we have
H XY (K3 ) =


3
1
⃗ 2 − Sz2 ).
I − 2Sx2 + 2Sy2 − 3I = 3I − (S
2
2

On three qubits the irreducible total-spin eigenvalues are j ∈ { 12 , 32 } with Sz = M ∈ {−j, . . . , j}:
⃗ 2 − S 2 = 3 − 1 = 1 (eigenvalue 5 ); for j = 3 , S
⃗ 2 − S 2 ∈ { 15 − 9 , 15 − 1 } = { 3 , 7 }
for j = 12 , S
z
z
4
4
2
2
2
4
4 4
4
2 2
(eigenvalues 32 , − 21 ). Hence λmax (H XY (K3 )) = 25 .
1−2se
e
(3) Polytope consequences. For any edge e, Tr(hXY
= 1 + −1−2s
. For any star Sm
e ρ) =
2
2
formed by the subset Fv = {e ∋ v : −1 − 2se > 0} (m = |Fv |),

X
e∋v

ze =

X
e∈Fv

(−1 − 2se ) = 2 Tr(H

XY

1
(Sm )ρ) − 2m ≤ 2 m +
2


− 2m = 1.

For any triangle T = K3 , let FT = {e ∈ E(T ) : −1 − 2se > 0}. If |FT | ≤ 2, the edges in FT
P
P
share a vertex v and satisfy e∈FT ze ≤ e∋v ze ≤ 1 by the star bound; the case |FT | = 3 is
P
impossible because e∈E(K3 ) (−1 − 2se ) = 2 Tr(H XY (K3 )ρ) − 6 ≤ 5 − 6 = −1 < 0. Thus (10) holds
unconditionally. By Edmonds’ matching polytope theorem [4], a vector x ∈ [0, 1]E lies in M(G) iff
P
P
e∋v xe ≤ 1 for all v and
e∈E(U ) xe ≤ k for every odd subset U ⊆ V of size |U | = 2k+1 (k ≥ 1). For
P
P
P
any odd set |U | = 2k + 1, summing the star inequalities gives e∈E(U ) ze ≤ 12 v∈U e∋v ze ≤ k + 12 .
With stars only (k ≥ 1), 23 (k + 12 ) ≤ k (xy_odd_set_d23); with stars and triangles (k ≥ 2, since
k = 1 is already exact by (10)), 45 (k + 21 ) ≤ k (xy_odd_set_d45).
Remark 3.2 (Full matching polytope d = 1 under [2, 3]). By [2, Lemma 2] as proved in [3, Theorem 1.2–
1.3], every unweighted subgraph H satisfies λmax (H XY (H)) ≤ |E(H)| + 12 M (H), where M (H) is the
maximum matching cardinality of H. Applying this to FU = {e ∈ E(U ) : −1 − 2se > 0} for any
P
odd set |U | = 2k + 1 gives e∈E(U ) ze = 2 Tr(H XY (U, FU )ρ) − 2|FU | ≤ M (U, FU ) ≤ k, so z ∈ M(G)
with d = 1.
6


4

Pure Zero-Mixing Algorithm and Exact 2D Gaussian Analysis

Lemma
√ 4.1 (Universal Strict Positivity of Realized XY Matching Gain). For every c ∈ (0, 1) with
sc = 1 − c2 and every t ∈ [−1, 1], the realized two-qubit matching gain above the equal-norm product
2t
energy 1−c
2 ,
1 − c2 t
∗,XY
∆XY (c, t) := Eeq
(c, t) −
,
2
is strictly positive and equals:

∆XY (c, t) =


sc (1 + sc )



t > 0,
−


2




2
 √
2

c 1+t−1

t ≤ tL = −

+ sc

> 0,


2





sc (1 − sc )


t > 0,
+
2

2sc
< 0,
1 + sc
(11)

t L ≤ t ≤ tR ,
t ≥ tR =

2sc
> 0.
1 − sc

c)
Equivalently, ∆XY (c, t) = − sc (1+s
t + δcXY (t) for all t ∈ [−1, 1].
2
2

2

c)
1−c t
c
c
= c −1−s
t = − sc (1+s
t>0
Proof. Using c2 = 1 − s2c , on Branch L we have ( 12 − 1+s
2 t) −
2
2
2
2
sc (1−sc )
c −1+sc
t=
t > 0 (since t ≥ tR > 0); and on Branch M, with
(since√
t ≤ tL < 0); on Branch R,
2
2
u = c 1 + t (so c2 t = u2 − c2 ),

2∆XY (c, t) = 3 − 2u − (1 − c2 t) = u2 − 2u + 2 − c2 = (u − 1)2 + s2c > 0.
All three branch identities are kernel-verified in Lean 4.36.0 (module XYMatchingReduction.lean:
xy_gain_branchL_nonneg, xy_gain_branchM_nonneg, xy_gain_branchR_nonneg).
Polynomial-time algorithm AXY (c). Given G = (V, E, w) and tier d ∈ {1, 45 , 23 }:
P
1−2S
1. SDP relaxation: Maximize e=(i,j)∈E we 2 ij over real PSD matrices S ⪰ 0 with Sii = 1
and z ∈ [0, 1]E subject to ze ≥ −1 − 2Sij and the matching constraints for tier d:
P
• d = 23 : e∋v ze ≤ 1 (n linear constraints);

P
P
• d = 45 : e∋v ze ≤ 1 and e∈E(T ) ze ≤ 1 for every triangle T (≤ n + n3 explicit linear
constraints);
• d = 1: z ∈ M(G) enforced via Padberg–Rao polynomial-time odd-set separation [6, 2].
Every quantum state ρ yields a feasible solution Sij := 12 Re Tr((Xi Xj + Yi Yj )ρ) = 12 (GX +
GY )ij ⪰ 0 with Sii = 1 and identical objective Tr(H XY (G)ρ), so SDP ≥ λmax (H XY (G)).
2. Isotropic 2D Gaussian rounding: Compute the Cholesky vectors v1 , . . . , vn ∈ S n−1 with
⟨vi , vj ⟩ = Sij , sample two independent standard Gaussian vectors g (1) , g (2) ∼ N (0, In ), form
ui = (⟨g (1) , vi ⟩, ⟨g (2) , vi ⟩) ∈ R2 , and normalize to planar unit vectors r̂i = (ui /∥ui ∥, 0) ∈ S 1 ×{0}
(with probability 1, ∥ui ∥ > 0).
3. Pointwise realized Edmonds matching: For every e = (i, j) ∈ E, evaluate the positive
weight we ∆XY (c, r̂i · r̂j ) > 0, and compute a maximum-weight matching M ∗ of G under these
realized weights using Edmonds’ blossom algorithm.
4. State preparation: Output the tensor product of optimal two-qubit marginal-preserving
states ρ∗,XY
(cr̂i , cr̂j ) from Theorem 2.1 on every matched edge (i, j) ∈ M ∗ and single-qubit
ij
1
states 2 (I + cr̂k · ⃗σ ) on every unmatched vertex k ∈
/ V (M ∗ ).
Proposition 4.2 (Exact Per-Edge Reduction and Shifted-PSD Dominance). For any c ∈ (0, 1)
and tier d ∈ {1, 45 , 32 }, let F2 (s) := E[r̂i · r̂j ] and BcXY (s) := E[δcXY (r̂i · r̂j )] for jointly Gaussian
ui , uj ∼ N (0, I2 ) with E[ui u⊤
j ] = sI2 . Then
E Tr(H XY (G)ρalg ) ≥


X
e∈E

7

we ALGc,d (se ),

(12)


where for z(s) := max(0, −1 − 2s) and M2 (s) := −F2 (s),
1 + c2 M2 (s)
sc (1 + sc )
ALGc,d (s) =
+ d z(s)
M2 (s) + BcXY (s) .
2
2


(13)

Consequently, if ALGc,d (s) ≥ α 1−2s
for all s ∈ [−1, 1], then AXY (c) achieves an α-approximation
2
XY
e XY (G) = H XY (G) +
for H (G) (and, whenever α ≤ 1, also for the shifted PSD Hamiltonian H
1
2 W (G)I).
on M ∗ preserves exact single-qubit Bloch marginals
Proof. Because every two-qubit state ρ∗,XY
ij
1−c2 (r̂ ·r̂ )

i j
cr̂i , cr̂j , every unmatched edge e = (i, j) ∈
/ M ∗ has exact energy
, while every matched edge
2
∗
e ∈ M gains +∆XY (c, r̂i · r̂j ). Since dz ∈ M(G) and we ∆XY (c, r̂i · r̂j ) > 0 pointwise (Lemma 4.1),
P
P
the maximum-weight matching M ∗ satisfies e∈M ∗ we ∆XY (c, r̂i · r̂j ) ≥ e∈E dze we ∆XY (c, r̂i · r̂j ) for
c)
every sample (g (1) , g (2) ). Taking expectations using ∆XY (c, t) = − sc (1+s
t + δcXY (t) and ze ≥ z(se )
2
(with nonnegative expectation E[∆XY ] > 0) yields (12)–(13). For the shifted convention, α ≤ 1 and
W (G) ≥ 0 imply ALG + 12 W ≥ α OPT + 12 αW = α(OPT + 12 W ) (xy_shifted_psd_dominance).

Theorem 4.3 (Exact 2D Planar Gaussian Cosine Density and Monotonicity). Let u1 , u2 ∼ N (0, I2 )
satisfy E[u1 u⊤
2 ] = sI2 with s ∈ (−1, 1), and let θ ∈ [0, π] be the unsigned angle between u1 and u2
(cos θ = r̂1 · r̂2 ). Then:
1. The probability density of θ on [0, π] is f2 (θ; s) = (1 − s2 ) g2 (s cos θ), where for a ∈ (−1, 1),
2
g2 (a) =
π

Z ∞
0

1
u
du =
(u2 − 2au + 1)2
π

a( π2 + arcsin a)
1
+
1 − a2
(1 − a2 )3/2

!

> 0,

(14)

2

u
and g2′ (a) = π8 0∞ (u2 −2au+1)
3 du > 0 strictly on (−1, 1).
2. For every s ∈ [−1, 0) and every c ∈ (0, 1), the excess expectation splits across [0, π/2] and
[π/2, θL ] (θL := arccos tL ∈ (π/2, π)) as

R

BcXY (s)

= (1 − s )
2

Z π/2
0

g2 (s cos θ) δcXY (cos θ) dθ +

Z θL
π/2

!

g2 (s cos θ) δcXY (cos θ) dθ

.

(15)

For any subinterval [sa , sb ] ⊂ (−1, 0) and any s ∈ [sa , sb ]:
• 1 − s2 ≥ 1 − s2a ;
• on θ ∈ [0, π/2] (cos θ ≥ 0), s cos θ ≥ sa cos θ, and θ 7→ g2 (sa cos θ) is increasing while
θ 7→ δcXY (cos θ) is decreasing;
• on θ ∈ [π/2, θL ] (cos θ ≤ 0), s cos θ ≥ sb cos θ ≥ 0, and θ 7→ g2 (sb cos θ) is increasing while
θ 7→ δcXY (cos θ) is decreasing.
Hence on every grid subinterval [θj , θj+1 ] of either half,
g2 (s cos θ) δcXY (cos θ) ≥ g2 (· cos θj ) δcXY (cos θj+1 )
yields a rigorous lower Riemann bound valid uniformly for all s ∈ [sa , sb ].
3. The 2D correlation function F2 (s) = E[cos θ] has the strictly positive odd hypergeometric
expansion
π
1 1
M2 (−x) = −F2 (−x) =
x 2 F1 , ; 2; x2
4
2 2


2


=

∞
X

D2m+1 x2m+1 ,

(16)

m=0

(2m+1)
with D1 = π4 and D2m+3 = D2m+1 4(m+1)(m+2)
> 0. In particular, x 7→ M2 (−x) is strictly
increasing and convex on [0, 1], and 0 ≤ F2 (s) ≤ s on [0, 1].

8


Proof. In polar coordinates u1 = r1 (cos ϕ1 , sin ϕ1 ), u2 = r2 (cos ϕ2 , sin ϕ2 ), θ = |ϕ1 − ϕ2 | ∈ [0, π]
(folded by θ ↔ −θ symmetry, factor 2), the joint density of (r1 , r2 , θ) is
1
r12 + r22 − 2sr1 r2 cos θ
r
r
exp
−
1
2
2π(1 − s2 )
2(1 − s2 )

!

· 2.

Setting r2 = ur1 (dr2 = r1 du) and integrating r1 ∈ (0, ∞) via 0∞ r13 e−Ar1 dr1 = 2A1 2 with
R
2 −2au+1
u
A = u2(1−s
(a = s cos θ) yields f2 (θ; s) = (1 − s2 ) π2 0∞ (u2 −2au+1)
Substituting u =
2)
2 du.
√
2
a + 1 − a tan φ (φ ∈ (− arcsin a, π/2)) evaluates this integral in closed form as (14), and differentiating under the integral sign gives g2′ (a) > 0 directly because u2 − 2au + 1 = (u − a)2 + (1 − a2 ) > 0.
Part (2) follows immediately from g2′ > 0, δcXY ≥ 0 supported on [0, θL ], and the opposite signs of
cos θ on [0, π/2] and [π/2, θL ] (for s < 0, θ 7→ s cos θ is strictly increasing on [0, π], so θ 7→ g2 (s cos θ)
is strictly increasing on both halves). Part (3) is the classical 2-dimensional Briët–de Oliveira
Filho–Vallentin / Grothendieck identity [5, 7]; every D2m+1 > 0 implies convexity on [0, 1] and
F2 (s) ≤ F2 (1)s = s on [0, 1].
R

5

2

Zero-Float Global Certification and Lean 4.36.0 Verification

We select the exact Pythagorean triple (260, 69, 269) (2602 + 692 = 2692 , kernel-verified via
xy_pythagorean_260_69_269), making the Bloch radius, its complement, and both branch thresholds
exact rationals:
p
69
260
≈ 0.966543,
sc = 1 − c2 =
≈ 0.256506,
c =
269
269
 2
 2
10
69
13
69
tL =
−1 = −
≈ −0.408284,
tR =
−1 = +
= 0.69.
13
169
10
100
Theorem 5.1 (Certified Improved Approximation Ratios for Quantum XY). With c = 260
269 , the
single pure polynomial-time algorithm AXY (c) (zero mixing with ρM , µ = 1) prepares a tensor
product of 1- and 2-qubit states achieving for all positively weighted graphs G:
1. Under the full matching polytope (d = 1, [2, 3]):
α ≥

68510
= 0.68510
100000

(numerical 0.685172, floor 0.685100654, seg. #41).

2. Unconditionally via star + triangle (K3 ) monogamy (d = 45 , Theorem 3.1, zero [3] dependency):
α ≥

67865
= 0.67865
100000

(numerical 0.678717, floor 0.678650272, seg. #23).

3. Unconditionally via star monogamy alone (d = 32 , Theorem 3.1, zero [3] dependency):
α ≥

67300
= 0.67300
100000

(numerical 0.673068, floor 0.673001189, seg. #7).

e XY (G).
All three bounds hold simultaneously (and strictly stronger) for the shifted PSD Hamiltonian H

Proof. We partition the entire correlation domain s ∈ [−1, 1] into four exhaustive regimes and certify
every regime in integer arithmetic (scale Q = 1015 ) and in the Lean 4.36.0 kernel:
2

1−c F2 (s)
2
Regime 1: s ∈ [1/2, 1]. Here OPT(s) = 1−2s
≥
2 ≤ 0 while c F2 (s) ≤ 1 =⇒ ALGc,d (s) ≥
2
0, so ALGc,d (s) ≥ α OPT(s) holds automatically for every α ≥ 0 (cert_negative_opt_regime).
2

F2 (s)
Regime 2: s ∈ [0, 1/2). Here z(s) = 0 and 0 ≤ c2 F2 (s) ≤ F2 (s) ≤ s < 2s < 1, so 1−c1−2s
≥1≥α
(cert_positive_regime).
2

Regime 3: s ∈ [−1/2, 0]. Write x = −s ∈ [0, 1/2], so OPT = 1+2x
and ALGc,d (−x) = 1+c M22 (−x) .
2
1
We split [0, 1/2] at x = 4 :
9


• On x ∈ [0, 1/4]: dropping higher terms of (16) gives M2 (−x) ≥ D1 x, yielding the affine lower
2D x
1+c2 D1 /4
1
bound 1+c
) ≥ 0.788953800 > 0.68510 (cert_middle_partA).
1+2x ≥ min(1,
3/2
• On x ∈ [1/4, 1/2]: by convexity of (16) at x0 = 14 using the 18-term rational partial
sums Mq , Mq′ , 1 + c2 M2 (−x) ≥ B0,mid + B1,mid x (B0,mid = 0.996992633144853, B1,mid =
0.751623377980662), whose affine endpoint minimum on [1/4, 1/2] is ≥ 0.686402161 > 0.68510
(cert_middle_partB).
This single bound simultaneously clears all three tiers (0.68510, 0.67865, 0.67300).
(0)

Regime 4: s ∈ [−1, −1/2]. We cover [−1, −1/2] by 51 contiguous subintervals [sa , sb ] with sa = −1,
(k)
(k−1)
(50)
sa = sb
, and sb = − 12 exactly. On each subinterval [sa , sb ] with z = −(1 + 2s) ∈ [zlo , zhi ] ⊆
[0, 1] (so OPT = 2+z
2 ):
1. By Theorem 4.3(2), BcXY (s) ≥ Blo uniformly for all s ∈ [sa , sb ], where Blo = 0 already suffices on
[−1, −0.88], and on [−0.88, −1/2] we evaluate the two-half lower Riemann sum on [0, πlo /2] (N1
subintervals) and [πhi /2, θL,lo ] (N2 subintervals, strictly inside [0, θL ]) in outward-rounded 128bit integer interval arithmetic (Machin’s formula π ∈ [3.141592653589612, 3.141592653589980],
Taylor intervals for cos, and half-angle arcsin with alternating Leibniz remainders).
2. By convexity of (16) at xb = −sb (dx/dz = 12 ), using 18-term rational lower sums M2,lo ≤ M2 (sb )
′
and M2,lo
≤ M2′ (sb ),
′
M2,lo
M2 (s) ≥ M2,lo +
(z − zlo )
2

∀s ∈ [sa , sb ].

3. Substituting M2 (s) and BcXY (s) ≥ Blo into (13) and lower-bounding the positive slope coefficient
by tangd ≤ c2 + dzlo sc (1 + sc )

′
 M2,lo

2

yields an exact affine numerator A0,d + A1,d z:

ALGc,d (s)
A0,d + A1,d z
A0,d + A1,d zlo A0,d + A1,d zhi
≥
≥ min
,
OPT(s)
2+z
2 + zlo
2 + zhi


by the Möbius endpoint lemma (xy_mobius_endpoint_lemma in Lean 4.36.0).
Explicit boundary of formal verification. Our verification pipeline cleanly separates two
complementary trust layers (all code and artifacts in our public MIT companion repository
lluiseriksson/quantum-xy-extremal):
• Analytic and zero-float numerical certification layer: Theorems 3.1–4.3 prove the total-spin
monogamy bounds, 2D Gaussian density (14), two-half monotonicity, and hypergeometric series
(16); the pure-integer C99 certifier c/cert_xy_1d.c (0 float, 0 double, 0 <math.h>, compiled with -Wall -Wextra -Werror) emits the 51-segment certificate cert_xy_final.json in
0.584 s (Table 1); python/verify_xy_zero_float.py independently passes an AST zero-float
audit, C source audit, exact rational primal–dual check of Theorem 2.1 across all 3 branches
(with all 6 Pauli marginals), and exact Fraction verification of all 51 segments plus Regimes 1–3
(13/13 adversarial negative-control pytest tests pass); and python/verify_xy_mpmath_iv.py
independently cross-checks π, D1 , . . . , D35 , and Blo < BcXY across all 51 segments via 100-bit
mpmath.iv and 25-digit mpmath.quad (minimum safety margin 2.47 × 10−5 ).
• Standalone Init-only Lean 4.36.0 algebraic and integer kernel layer: The library QuantumXY (23
audited theorems, strict warningAsError, 0 sorry, 0 native_decide, 0 Lean.ofReduceBool,
no Mathlib) kernel-verifies the Pythagorean and threshold identities, the 3 × 3 primal SOS
PSD certificate, the Branch M rank-2 dual PSD certificate, the 3 × 3 tridiagonal Branch L/R
dual SOS PSD certificate, the Branch M positive-square excess identity, the odd-set scaling
inequalities d = 45 , 32 , shifted-PSD dominance, universal matching-gain nonnegativity across
all three branches, the Möbius and middle-regime affine endpoint lemmas, Regimes 1–3, and
the complete 51-segment contiguous chain cover for all three tiers (cert_contiguous_cover,
cert_d1_all_segs, cert_d45_all_segs, and cert_d23_all_segs). Real-analytic integration, arcsin, and convergence of (16) reside in the analytic and zero-float layer above rather
than inside Lean.
10


6

Comparison with Prior Art and Open Problems

Table 2 summarizes the progression of polynomial-time approximation ratios for the Quantum XY
Hamiltonian. Remarkably, our purely unconditional star-plus-triangle tier (d = 45 , Theorem 3.1)
achieves α ≥ 0.67865, surpassing the 0.674 ratio of [2, 3] by +0.00472 without invoking the Kikuchi
token-graph theorem of [3], while combining our exact three-branch extremal state with [3] (d = 1)
pushes the polynomial-time frontier to α ≥ 0.68510 (numerical minimum 0.685172, closing more
than a quarter of the remaining gap between 0.674 and the 5/7 ≈ 0.714286 non-efficient existence
barrier of [2, 3]).
Our exact two-qubit XY extremal theorem exhausts equal-norm two-qubit marginal-preserving
rounding; closing the remaining gap from 0.685172 toward 5/7 ≈ 0.7143 points to three concrete
open problems:
XY
1. Three-qubit marginal-preserving XY star/path packings: Optimize Tr((hXY
12 +h13 )ρ123 )
subject to uniform planar Bloch marginals cr̂1 , cr̂2 , cr̂3 to move beyond 2-qubit matchings.
2. Unequal-norm two-qubit XY extremal states and radial modulation: Determine
whether modulating individual Bloch norms ri ∈ [0, 1] as a function of Gaussian norm ∥ui ∥
can overcome the X1 − X2 / Y1 + Y2 off-diagonal penalty and improve the bottleneck near
s ≈ −0.635.
3. Anisotropic XXZ interpolation: Extend Theorem 2.1 continuously across the one-parameter
XXZ family h(∆) = 12 (I −X1 X2 −Y1 Y2 −∆Z1 Z2 ) bridging Quantum XY (∆ = 0, three branches)
and Quantum Max-Cut (∆ = 1, two branches).

References
[1] A. Apte, E. Lee, K. Marwaha, O. Parekh, and J. Sud, Improved Algorithms for Quantum
MaxCut via Partially Entangled Matchings, 33rd Annual European Symposium on Algorithms
(ESA 2025), LIPIcs 351, 101:1–101:14, arXiv:2504.15276 (2025).
[2] A. Apte, O. Parekh, and J. Sud, Conjectured Bounds for 2-Local Hamiltonians via Token Graphs,
arXiv:2506.03441 (2025).
[3] A. Bakshi, A. Basu, P. K. Kothari, and A. Li, Sharp Bounds on the Eigenvalues of Kikuchi
Graphs and Applications to Quantum Max Cut, arXiv:2605.14994 (2026).
[4] J. Edmonds, Maximum matching and a polyhedron with 0,1-vertices, J. Res. Nat. Bur. Standards
Sect. B 69B (1965), 125–130.
[5] S. Gharibian and O. Parekh, Almost Optimal Classical Approximation Algorithms for a Quantum
Generalization of Max-Cut, APPROX/RANDOM 2019, LIPIcs 145, 31:1–31:17 (2019).
[6] M. W. Padberg and M. R. Rao, Odd minimum cut-sets and b-matchings, Mathematics of
Operations Research 7 (1982), 67–80.
[7] O. Parekh and K. Thompson, An Optimal Product-State Approximation for 2-Local Quantum
Hamiltonians with Positive Terms, arXiv:2206.08342 (2022).

11


Table 1: Complete 51-segment Regime-4 zero-float certificate covering s ∈ [−1, −1/2] at c = 260/269
(Q = 1015 , Machin π ∈ [3.141592653589612, 3.141592653589980], D1 ≥ 0.785398163397403, wall
time 0.584 s). Displayed to 4–5 decimals (exact 15-digit integer floors in cert_xy_final.json).
Bottlenecks: seg. #41 (d = 1: 0.685100654 ≥ 0.68510), seg. #23 (d = 4/5: 0.678650272 ≥ 0.67865),
seg. #7 (d = 2/3: 0.673001189 ≥ 0.67300).
#

[sa , sb ]

N1 /N2

Blo

r1

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26

[−1.0000, −0.8800]
[−0.8800, −0.8562]
[−0.8562, −0.8325]
[−0.8325, −0.8087]
[−0.8087, −0.7850]
[−0.7850, −0.7731]
[−0.7731, −0.7612]
[−0.7612, −0.7553]
[−0.7553, −0.7494]
[−0.7494, −0.7464]
[−0.7464, −0.7434]
[−0.7434, −0.7405]
[−0.7405, −0.7375]
[−0.7375, −0.7345]
[−0.7345, −0.7316]
[−0.7316, −0.7286]
[−0.7286, −0.7256]
[−0.7256, −0.7197]
[−0.7197, −0.7137]
[−0.7137, −0.7108]
[−0.7108, −0.7078]
[−0.7078, −0.7048]
[−0.7048, −0.7019]
[−0.7019, −0.6989]
[−0.6989, −0.6974]
[−0.6974, −0.6959]

0/0
0/0
128/64
128/64
128/64
128/64
128/64
128/64
1024/512
128/64
384/192
384/192
1024/512
1024/512
1024/512
384/192
384/192
384/192
384/192
128/64
384/192
384/192
384/192
1024/512
384/192
384/192

0.00000
0.00000
0.01087
0.01269
0.01453
0.01637
0.01730
0.01823
0.01886
0.01916
0.01952
0.01976
0.02003
0.02027
0.02050
0.02070
0.02093
0.02117
0.02164
0.02197
0.02235
0.02258
0.02282
0.02310
0.02329
0.02341

0.70143
0.69633
0.69741
0.69431
0.69172
0.69100
0.68997
0.68968
0.68930
0.68911
0.68895
0.68874
0.68856
0.68837
0.68818
0.68798
0.68781
0.68739
0.68708
0.68697
0.68688
0.68674
0.68661
0.68650
0.68647
0.68641

r4/5

r2/3

#

0.68734
0.68340
0.68451
0.68236
0.68070
0.68035
0.67979
0.67970
0.67953
0.67944
0.67939
0.67930
0.67923
0.67915
0.67907
0.67900
0.67893
0.67876
0.67868
0.67867
0.67869
0.67867
0.67865
0.67865
0.67867
0.67867

0.67795
0.67478
0.67590
0.67439
0.67335
0.67326
0.67300
0.67304
0.67301
0.67300
0.67302
0.67300
0.67300
0.67300
0.67301
0.67300
0.67302
0.67301
0.67308
0.67315
0.67323
0.67328
0.67333
0.67340
0.67346
0.67349

27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
46
47
48
49
50
51

[sa , sb ]

N1 /N2

Blo

r1

r4/5

r2/3

[−0.6959, −0.6945] 384/192 0.02353 0.68635 0.67867 0.67353
[−0.6945, −0.6930] 384/192 0.02365 0.68630 0.67867 0.67357
[−0.6930, −0.6900] 1024/512 0.02382 0.68616 0.67865 0.67361
[−0.6900, −0.6870] 384/192 0.02401 0.68605 0.67865 0.67368
[−0.6870, −0.6841] 384/192 0.02424 0.68595 0.67867 0.67377
[−0.6841, −0.6781] 384/192 0.02448 0.68570 0.67866 0.67385
[−0.6781, −0.6663] 128/64 0.02480 0.68523 0.67868 0.67398
[−0.6663, −0.6603] 128/64 0.02575 0.68525 0.67889 0.67449
[−0.6603, −0.6544] 128/64 0.02622 0.68516 0.67900 0.67475
[−0.6544, −0.6484] 384/192 0.02687 0.68513 0.67917 0.67506
[−0.6484, −0.6455] 128/64 0.02718 0.68512 0.67929 0.67535
[−0.6455, −0.6425] 384/192 0.02759 0.68514 0.67941 0.67554
[−0.6425, −0.6395] 384/192 0.02783 0.68512 0.67950 0.67571
[−0.6395, −0.6366] 384/192 0.02807 0.68511 0.67960 0.67588
[−0.6366, −0.6336] 384/192 0.02831 0.68510 0.67970 0.67605
[−0.6336, −0.6306] 1024/512 0.02861 0.68511 0.67981 0.67624
[−0.6306, −0.6277] 1024/512 0.02885 0.68511 0.67992 0.67643
[−0.6277, −0.6247] 384/192 0.02903 0.68510 0.68003 0.67661
[−0.6247, −0.6217] 384/192 0.02927 0.68511 0.68015 0.67681
[−0.6217, −0.6188] 384/192 0.02952 0.68513 0.68027 0.67701
[−0.6188, −0.6069] 384/192 0.02976 0.68510 0.68035 0.67718
[−0.6069, −0.5950] 128/64 0.03054 0.68520 0.68090 0.67803
[−0.5950, −0.5713] 128/64 0.03150 0.68522 0.68141 0.67887
[−0.5713, −0.5475] 128/64 0.03344 0.68584 0.68297 0.68105
[−0.5475, −0.5000] 128/64 0.03539 0.68615 0.68432 0.68310

Table 2: Comparison of polynomial-time approximation ratios for the Quantum XY Hamiltonian
H XY (G) (every bound α ≤ 1 holds simultaneously and strictly stronger for the shifted PSD convention
e XY ).
H
Algorithm / Framework

Matching Monogamy

Numerical

Certified

Pure?

Gharibian–Parekh [5] (product states)
260
This work (AXY ( 269
), stars only)
[2] Cor. 7 + [3] Thm. 1.3
This work (AXY ( 260
), stars + K3 )
269
This work (AXY ( 260
), full polytope)
269

None
d = 2/3 (Thm. 3.1, uncond.)
d = 1 ([3])
d = 4/5 (Thm. 3.1, uncond.)
d = 1 ([2, 3])

0.649915
0.673068
0.674
0.678717
0.685172

—
0.67300
—
0.67865
0.68510

Yes
Yes
No
Yes
Yes

Non-efficient ([2] Cor. 6 + [3])

d = 1 (NP-hard Max-Cut)

5/7 ≈ 0.7143

—

No

12

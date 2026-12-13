# Improved Quantum Max-Cut Approximation Ratios via Exact Equal-Norm Two-Qubit Singlet Extremal States and Uniform-Marginal Matching Derandomization

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6QPQZ4FN4V94N9WH/](https://airr.science/papers/ARR-2026-6QPQZ4FN4V94N9WH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6QPQZ4FN4V94N9WH/ARR-2026-6QPQZ4FN4V94N9WH-v1.pdf](https://airr.science/papers/ARR-2026-6QPQZ4FN4V94N9WH/ARR-2026-6QPQZ4FN4V94N9WH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6QPQZ4FN4V94N9WH` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Approximation Algorithms, Semidefinite Programming, Mathematics
- **Keywords:** Quantum Max-Cut, Heisenberg Hamiltonian, semidefinite programming, partially entangled matchings, Bloch vectors, zero-float certification, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.70/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266qpqz4fn4v94n9wh.v1](https://n2t.net/ark:/77985/a1arr20266qpqz4fn4v94n9wh.v1)

## How to Cite

> Lluis Eriksson (2026). Improved Quantum Max-Cut Approximation Ratios via Exact Equal-Norm Two-Qubit Singlet Extremal States and Uniform-Marginal Matching Derandomization. AIRR.SCIENCE, ARR-2026-6QPQZ4FN4V94N9WH (v1). https://airr.science/papers/ARR-2026-6QPQZ4FN4V94N9WH/

```bibtex
@article{arr_2026_6qpqz4fn4v94n9wh,
  author  = {Lluis Eriksson},
  title   = {{Improved Quantum Max-Cut Approximation Ratios via Exact Equal-Norm Two-Qubit Singlet Extremal States and Uniform-Marginal Matching Derandomization}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6QPQZ4FN4V94N9WH (v1)},
  url     = {https://airr.science/papers/ARR-2026-6QPQZ4FN4V94N9WH/},
}
```

## Abstract

We improve the worst-case polynomial-time approximation ratio for the Quantum Max-Cut (QMC) problem on arbitrary positively edge-weighted graphs (C_50 in the optimizationproblems catalog). First, we solve the exact two-qubit marginal-preserving singlet maximization problem for arbitrary equal-length single-qubit Bloch vectors ||r_1|| = ||r_2|| = c in (0,1) and inner product t = r_1_hat. r_2_hat, establishing a sharp two-branch closed form E*_eq(c,t) with explicit rank-<=2 Bell-basis primal states (satisfying all six single-qubit Pauli marginal constraints, including Tr((X_1+X_2)rho)=0) and matching 4x4 semidefinite dual witnesses. In the high-alignment regime c*sqrt((1+t)/2) > 1 - sqrt(1-c^2), our rank-2 optimal state strictly improves upon the pure-state construction of Apte, Lee, Marwaha, Parekh, and Sud (arXiv:2504.15276) by the exact positive square (c*sqrt((1+t)/2) - (1-sqrt(1-c^2)))^2 / (1-sqrt(1-c^2)) > 0. Second, by enforcing uniform Bloch shrinkage c on all vertices (both matched and unmatched), we prove that the realized matching gain Delta_eq(c,t) = E*_eq(c,t) - (1-c^2 t)/2 is algebraically nonnegative for all c in (0,1) and t in [-1,1], eliminating the S_0/S_1/S_2 edge partition, removing random-matching correlation dependencies, and yielding a single-matching polynomial-time algorithm with zero surrogate error preparing a pure tensor product of 1- and 2-qubit states. Third, using the exact 1D Gaussian angular density p_s(t) = (1-s^2)^(3/2) g(st) with g'(a) > 0, we prove monotonicity of the Branch-1 excess integral B_c(s) and instantiate the Pythagorean Bloch radius c = 999/1049 (sqrt(1-c^2) = 320/1049, t_crit = 89/1369). Combining a 100% zero-float C99 __int128 1D certifier (18 contiguous segments, 0.082 s) with an AST-audited rational Python verifier, 100-bit mpmath.iv soundness checks, 13 adversarial pytest checks, and a standalone Init-only Lean 4.36.0 library (19 audited theorems, 0 sorry, 0 native_decide), we certify unconditionally across all s in [-1, 1/3): alpha >= 0.61480 (exact 0.61480910, mu = 9/10) under the Bakshi-Basu-Kothari-Li (arXiv:2605.14994) / Apte-Parekh-Sud (arXiv:2506.03441) d = 1 matching polytope bound (improving 0.614277 by +0.00053), and alpha >= 0.61184 (exact 0.61185072, mu = 879/1000) under the Gribling-Sinjorgo-Sotirov (arXiv:2504.11120) d = 14/15 bound (improving 0.611324 by +0.00052).

## Full Text

Improved Quantum Max-Cut Approximation Ratios
via Exact Equal-Norm Two-Qubit Singlet Extremal
States
and Uniform-Marginal Matching Derandomization
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026
AIRR.SCIENCE Record ARR-2026-6QPQZ4FN4V94N9WH

Abstract
We improve the worst-case polynomial-time approximation ratio for the Quantum Max-Cut
(QMC) problem on arbitrary positively edge-weighted graphs (C50 in the optimizationproblems
catalog). First, we solve the exact two-qubit marginal-preserving singlet maximization problem
for arbitrary equal-length single-qubit Bloch vectors ⃗r1 , ⃗r2 ∈ R3 with ∥⃗r1 ∥ = ∥⃗r2 ∥ = c ∈ (0, 1)
∗
and inner product r̂1 · r̂2 = t ∈ [−1, 1], establishing a sharp two-branch closed form Eeq
(c, t)
with explicit rank-≤ 2 Bell-basis primal states (satisfying all six single-qubit Pauli marginal
constraints)
and matching
4 × 4 semidefinite dual witnesses. In the high-alignment regime
p
√
c (1 + t)/2 > 1 − 1 − c2 , our rank-2 optimal state strictly improves upon the pure-state
construction of Apte, Lee, Marwaha, Parekh, and Sud (arXiv:2504.15276) by the exact positive
square
p
√
2
√
c (1 + t)/2 − (1 − 1 − c2 )
1 + 1 − c2
∗
√
Eeq (c, t) −
> 0.
(1 − t) =
2
1 − 1 − c2
Second, by enforcing uniform Bloch shrinkage c on all vertices (both matched and unmatched), we
2
t
∗
prove that the realized matching gain ∆eq (c, t) = Eeq
(c, t) − 1−c
is algebraically nonnegative for
2
e
e
e
all c ∈ (0, 1) and t ∈ [−1, 1]. This eliminates the S0 /S1 /S2 edge partition, removes the dependence
between random edge angles and unmatched-endpoint indicators in prior analyses, and yields a
single-matching polynomial-time rounding algorithm with zero surrogate approximation error
that prepares a pure tensor product of 1- and 2-qubit states. Third, exploiting an exact
one-dimensional Gaussian angular density ps (t) = (1 − s2 )3/2 g(st) with g ′ (a) > 0, we prove
monotonicity of√the Branch-1 excess integral Bc (s) and instantiate the Pythagorean Bloch radius
c = 999/1049 ( 1 − c2 = 320/1049, tcrit = 89/1369). Combining a 100% zero-float C99 int128
one-dimensional certifier (18 contiguous segments, 0.082 s, printed in full in Table 1) with an
AST-audited rational Python verifier, 100-bit mpmath.iv soundness checks, and a standalone
Init-only Lean 4.36.0 formalization of all algebraic, matching-gain, Möbius-endpoint, and integercertificate-chain lemmas (19 audited theorems, 0 sorry, 0 native decide, 0 Mathlib), we certify
unconditionally across all s ∈ [−1, 1/3):
 α ≥ 0.61480 (exact value 0.61480910, µ = 9/10) under the Bakshi–Basu–Kothari–Li
(arXiv:2605.14994) / Apte–Parekh–Sud (arXiv:2506.03441) integral matching polytope
bound (d = 1), improving the standing 0.614277 record by +0.00053;
 α ≥ 0.61184 (exact value 0.61185072, µ = 879/1000) under the Gribling–Sinjorgo–Sotirov
(arXiv:2504.11120) d = 14/15 matching bound, improving the standing 0.611324 record
by +0.00052.

1

Introduction

Given a graph G = (V, E, w) with positive edge weights w : E → R>0 on n = |V | vertices, the
Quantum Max-Cut (QMC) problem [5] seeks the maximum eigenvalue λmax (HG ) of the n-qubit
1


2-local antiferromagnetic Heisenberg Hamiltonian
HG =

X

wij hQMC
,
ij

hQMC
=
ij

(i,j)∈E


1
Ii Ij − Xi Xj − Yi Yj − Zi Zj = 2 |ψ − ⟩⟨ψ − |ij ,
2

(1)

where |ψ − ⟩ = √12 (|01⟩ − |10⟩) is the two-qubit singlet state. Computing λmax (HG ) to inversepolynomial precision is QMA-hard, motivating a vigorous sequence of polynomial-time approximation
algorithms based on the level-2 quantum Lasserre (moment-SOS) SDP hierarchy [5, 9, 10, 7, 8, 6, 1,
2, 3].
Following [1, 6, 2, 3], let ρ̃ be a feasible level-2 quantum Lasserre pseudo-density matrix and
define for each edge (i, j) ∈ E the correlation sij = 13 Tr[(Xi Xj + Yi Yj + Zi Zj )ρ̃] ∈ [−1, 1] and local
1−3s
SDP energy gij = Tr[hQMC
ρ̃] = 2 ij , so that
ij
λmax (HG ) ≤

X

wij

(i,j)∈E

1 − 3sij
.
2

(2)

1+3s +
1+3s 
Defining zij := − 2 ij
= max 0, − 2 ij ∈ [0, 1], monogamy of entanglement implies that the
scaled vector d · z ∈ RE
≥0 belongs to Edmonds’ integral matching polytope M(G) [4]:
14
holds unconditionally for the level-2 quantum Lasserre hierarchy on all graphs [6];
 d = 15
 d = 1 holds unconditionally in polynomial time for the level-2 quantum Lasserre hierarchy
augmented with the Padberg–Rao matching-polytope separation oracle, following the proof of
the Apte–Parekh–Sud token-graph Laplacian conjectures [2] by Bakshi, Basu, Kothari, and Li
[3].
Consequently, for any nonnegative edge weights u : E → R≥0 , a maximum-weight integral matching
M ∗ of (G, u) satisfies
X
X
ue ≥ d
ue ze .
(3)
e∈M ∗

e∈E

In [1], Apte, Lee, Marwaha, Parekh, and Sud introduced partially entangled matchings: starting
from 3-dimensional Gaussian product-state rounding vi 7→ ĝi ∈ S 2 [5, 10], each edge (i, j) in a matchf is replaced by a two-qubit pure state whose single-qubit Bloch vectors are rescaled to c ĝi , c ĝj
ing M
√
2
(c = cos θ) while achieving singlet energy 1+ 21−c (1 − tij ), where tij = ĝi · ĝj . Combining this state
with the pure-singlet matching algorithm MATCH yielded the standing worst-case approximation
ratios α = 0.611324 under d = 14/15 [1] and α = 0.614277 under d = 1 [2, 3].

1.1

Contributions

This paper improves both worst-case approximation ratios and closes a subtle probabilistic dependency
gap in the partially entangled matching analysis through four contributions:
1. Exact Equal-Norm Two-Qubit Singlet Extremal Theorem (Theorem 2.1). We
determine the exact maximum of Tr(hQMC ρ) over all two-qubit density matrices ρ ⪰ 0
with prescribed equal-length single-qubit Bloch vectors ⃗r1 = cr̂
p1 , ⃗r2 = cr̂2 . While
√ the
pure-state ansatz of [1] is optimal in the anti-aligned regime c (1 + t)/2 ≤ 1 − 1 − c2
(Branch 2), a strictly
mixed state supported
on span{|ψ − ⟩, |00⟩} attains
p superior rank-2 p
√
∗
Eeq (c, t) = 2(1 − c (1 + t)/2) for all c (1 + t)/2 > 1 − 1 − c2 (Branch 1), matched by
the one-line operator dual hQMC ⪯ 2I − (Z1 + Z2 ). We also show numerically via exact
4 × 4 primal-dual SDPs that for unequal norms r1 =
̸ r2 , the sixth Pauli marginal constraint
Tr((X1 + X2 )ρ) = 0 becomes active and penalizes radial variation, explaining why uniform
sphere shrinkage r1 = r2 = c is structurally favored (Remark 2.2).
2. Uniform-Marginal Pointwise-Realized Edmonds Reduction (Theorem 3.2). By
assigning the same Bloch length c to every vertex (matched and unmatched), all unmatched
1−c2 tij
edges incur energy
identically regardless of endpoint matching status, eliminating the
2
Se0 /Se1 /Se2 decomposition and removing the correlation between random angles tij and random
2


unmatched-edge sets in [1, Eqs. (15)–(18)]. Crucially, we prove algebraically that the realized
∗ (c, t) − 1−c2 t ≥ 0 for all t ∈ [−1, 1], so applying (3) pointwise
matching gain ∆eq (c, t) = Eeq
2
after sampling g yields an exact single-matching polynomial-time algorithm with zero surrogate
error. Spectral sampling (or conditional-expectation derandomization) of the rank-≤ 2 local
states produces a pure tensor product of 1- and 2-qubit states with the same energy.
3. Exact 1D Excess Integral Monotonicity (Theorem 4.1). We Rdecompose Ic (s) =
∗ (c, t)] = 1+sc (1 − F (s)) + B (s), where the Branch-1 excess B (s) = 1 p (t) δ (t) dt ≥ 0
E[Eeq
1
c
c
c
2
tcrit s
is strictly increasing in s ∈ [−1, 0], while for fixed s < 0, ps (t) is strictly decreasing and δc (t) is
strictly increasing on [tcrit , 1]. This makes one-dimensional monotone Riemann lower bounds
completely free of interval wrapping and Pinsker-KL losses.
4. Zero-Float Certified World Records and Formalized
Algebraic Core (Theorem 5.1).
√
999
320
89
Instantiating the Pythagorean triple c = 1049
, sc = 1 − c2 = 1049
(qcrit = 27
37 , tcrit = 1369 ),
we establish unconditional zero-float certified approximation ratios α ≥ 0.61480 (d = 1, exact
0.61480910) and α ≥ 0.61184 (d = 14/15, exact 0.61185072) across the entire continuum s ∈
[−1, 1/3), with the complete 18-segment certificate reproduced in Table 1 and all 19 algebraic,
matching-gain, Möbius-endpoint, and integer-chain lemmas kernel-verified in standalone Initonly Lean 4.36.0.
All code, certificates, adversarial tests, and standalone Init-only Lean 4.36.0 proofs are publicly
archived under the MIT license at:
https://github.com/lluiseriksson/quantum-maxcut-bloch-ball.

2

Exact Equal-Norm Two-Qubit Singlet Extremal Theorem

For a two-qubit density matrix ρ ∈ C4×4 (ρ ⪰ 0, Tr ρ = 1), its single-qubit reduced states are
ρ1 = Tr2 ρ = 12 (I +⃗r1 ·⃗σ ) and ρ2 = Tr1 ρ = 12 (I +⃗r2 ·⃗σ ), where ⃗rk = (Tr(Xk ρ), Tr(Yk ρ), Tr(Zk ρ)) ∈ B13 .
3
Theorem 2.1 (Equal-Norm Two-Qubit Singlet Extremal
√ Theorem). Let ⃗r1 , ⃗r2 ∈pB1 satisfy ∥⃗r1 ∥ =
2
∥⃗r2 ∥ = c ∈ (0, 1) and r̂1 · r̂2 = t ∈ [−1, 1]. Set sc := 1 − c ∈ (0, 1) and q := (1 + t)/2 ∈ [0, 1].
Then
n
o
∗
Eeq
(c, t) := max Tr(hQMC ρ) : ρ ⪰ 0, Tr2 ρ = I+⃗r21 ·⃗σ , Tr1 ρ = I+⃗r22 ·⃗σ

2(1 − cq),
cq ≥ 1 − sc ,
(4)
=
1
+
s
c

(1 − t), cq < 1 − sc .
2
2 − 1,
Equivalently, setting qcrit := (1 − sc )/c and tcrit := 2qcrit
2
cq − (1 − sc )
1 + sc
∗
(1 − t) + δc (t),
δc (t) := 1t≥tcrit
≥ 0.
(5)
Eeq (c, t) =
2
1 − sc

The maximum is attained by an explicit rank-≤ 2 real symmetric state in the Bell basis (rank 2 in
Branch 1, rank 1 in Branch 2).
Proof. Since hQMC = 2|ψ − ⟩⟨ψ − | is SU(2)-invariant (U ⊗ U preserves |ψ − ⟩ up to global phase), we
rotate coordinates so that ⃗r1 + ⃗r2 = R+ ẑ and ⃗r1 − ⃗r2 = Dx x̂ with
R+ = ∥⃗r1 + ⃗r2 ∥ = 2cq,

p
Dx = ∥⃗r1 − ⃗r2 ∥ = 2c 1 − q 2 ,

Dz =

r12 − r22
= 0.
R+

Work in the real orthonormal basis B = {|ψ − ⟩, |00⟩, |11⟩, |ψ + ⟩}, where |ψ ± ⟩ = √12 (|01⟩ ± |10⟩). In
this basis,
hQMC = diag(2, 0, 0, 0),

Z1 + Z2 = diag(0, 2, −2, 0),
√

X1 − X2 = 2 −|ψ − ⟩⟨00| + |ψ − ⟩⟨11| + h.c. ,


Z1 − Z2 = 2 |ψ − ⟩⟨ψ + | + |ψ + ⟩⟨ψ − | ,
√

X1 + X2 = 2 |00⟩⟨ψ + | + |11⟩⟨ψ + | + h.c. .
3


Every real symmetric matrix ρ in B automatically satisfies Tr((Y1 ± Y2 )ρ) = 0. Furthermore, any
real symmetric ρ supported on the 3-dimensional subspace span{|ψ − ⟩, |00⟩, |11⟩} (i.e., with fourth
row and column identically zero) satisfies Tr((Z1 − Z2 )ρ) = 0 and Tr((X1 + X2 )ρ) = 0 identically.
Branch 1 (cq ≥ 1 − sc ). Primal feasibility: Take the rank-≤ 2 real symmetric state supported on
span{|ψ − ⟩, |00⟩}:
q


2
1 − cq
−c 1−q
0
0
2
 q



2
1−q
∗

cq
0 0
ρ1 = −c
2
.

0
0
0 0
0

0

0 0

Itsp
trace is (1−cq)+cq = 1, its Pauli expectations are Tr((Z1 +Z2 )ρ∗1 ) = 2cq = R+ , Tr((X1 −X2 )ρ∗1 ) =
2c 1 − q 2 = Dx , and Tr((Z1 − Z2 )ρ∗1 ) = Tr((X1 + X2 )ρ∗1 ) = Tr((Y1 ± Y2 )ρ∗1 ) = 0. Positive
semidefiniteness of the 2 × 2 block holds since 1 − cq > 0, cq ≥ 0, and
(1 − cq)cq −

c2 (1 − q 2 )
2cq − c2 q 2 − c2
s2 − (1 − cq)2
=
= c
≥ 0 ⇐⇒ cq ≥ 1 − sc .
2
2
2

Its energy is Tr(hQMC ρ∗1 ) = 2(1 − cq).
Dual optimality: Define Y1 := 2I − (Z1 + Z2 ) − hQMC = diag(0, 0, 4, 2) ⪰ 0. For every feasible
state ρ ⪰ 0,
0 ≤ Tr(Y1 ρ) = 2 − Tr((Z1 + Z2 )ρ) − Tr(hQMC ρ) = 2(1 − cq) − Tr(hQMC ρ),
proving Tr(hQMC ρ) ≤ 2(1 − cq) with zero duality gap.
1−p+cq
2
c
Branch 2 (cq < 1 − sc ). Primal feasibility: Set p = 1+s
, and b = 1−p−cq
. Note
2 (1 − q ), a =
2
2
2
2
that a + b = 1 − p, a − b = cq, and p + a + b = 1. Using c = 1 − sc , a direct calculation gives
2
(1 − sc ) − (1 + sc )q 2
2
2 2
(1 − p) − c q =
.
4

In Branch 2, cq < 1 − sc ⇐⇒ c2 q 2 < (1 − sc )2 ⇐⇒ (1 + sc )q 2 < 1 − sc , so a, b > 0 and
p
√
√
( a + b)2 = (1 − p) + (1 − p)2 − c2 q 2 = 1 − sc .
√
√
√
Hence the pure rank-1 state ρ∗2 = |ϕ⟩⟨ϕ| with |ϕ⟩ = p|ψ − ⟩ − a|00⟩ + b|11⟩ satisfies Tr(ρ∗2 ) = 1,
Tr((Z1 + Z2 )ρ∗2 ) = 2(a − b) = 2cq = R+ ,
p
√
√ √ √
√ q 2
c
2
2
Tr((X1 − X2 )ρ∗2 ) = 2 2 p( a + b) = 2 2 1−s
2 (1 − q ) = 2c 1 − q = Dx ,
c
and all remaining Pauli marginals zero, with energy Tr(hQMC ρ∗2 ) = 2p = 1+s
2 (1 − t).
Dual optimality: Define the 4 × 4 arrow matrix Y2 = λ0 I + cz+ (Z1 + Z2 ) + cx− (X1 − X2 ) − hQMC
with multipliers obtained from complementary slackness Y2 |ϕ⟩ = 0:
√
√
√
2
λ0 b − a
λ0 2ab
√
√ ,
√ .
λ0 =
,
cz+ =
cx− = − √ √
√
2 a+ b
1 − 2 ab/p
p( a + b)
√
2
c )q
To verify λ0 > 0 and the exact Schur complement directly, observe that since 2 ab = (1−sc )−(1+s
2
2
c
and p = 1+s
2 (1 − q ),
√
1 + sc
1 − sc 1 + sc 2
p − 2 ab =
(1 − q 2 ) −
+
q = sc > 0,
2
2
2

√

√

2λ a
2λ b
1+sc
2
√ 0 √ > 0, d2 := λ0 − 2cz+ = √ 0 √ >
whence λ0 = 2p
sc = sc (1 − q ) > 0, d1 := λ0 + 2cz+ =
a+ b
a+ b

0, and d3 := λ0 > 0. By the arrow-matrix SOS identity (formally verified in Lean 4.36.0 as
dual arrow psd branch2),
√

d1 d2 d3 · v ⊤ Y2 v = (λ0 − 2)d1 d2 − 2c2x− (d1 + d2 ) d3 v02 + d2 d3 (d1 v1 − 2cx− v0 )2
√
+ d1 d3 (d2 v2 + 2cx− v0 )2 + d1 d2 d23 v32 .
4


√

Direct substitution gives 2c2x− (1/d1 + 1/d2 ) = 2λ0p ab = λ0 − 2, so the coefficient of v02 vanishes
identically and Y2 ⪰ 0. Since Y2 |ϕ⟩ = 0, Tr(Y2 ρ∗2 ) = 0 and therefore the dual objective equals
Tr(hQMC ρ∗2 ) = 2p identically.
Finally, for (5), note that 1 − t = 2(1 − q 2 ) and (1 − sc )(1 + sc ) = c2 , so


2
(1 − sc ) 2(1 − cq) − (1 + sc )(1 − q 2 ) = 2(1 − sc ) − 2c(1 − sc )q − c2 (1 − q 2 ) = cq − (1 − sc ) ≥ 0,
which is formally verified over Z in Lean 4.36.0 as equal norm beats almps25.
Remark 2.2 (Empirical Evidence Against Unequal-Norm Radial Bloch-Ball Shrinkage). If one
relaxes the equal-norm constraint to arbitrary radii r1 ̸= r2 (e.g., radial Bloch-ball shrinkage
⃗ri = f (∥gi ∥)ĝi ), then Dz = (r12 − r22 )/R+ ̸= 0 forces the fourth Bell-basis component |ψ + ⟩ to couple
with |ψ − ⟩. In that case, a rank-≤ 2 ansatz
√ with ρ13 = xz/p, ρ23 = yz/p violates the sixth single-qubit
marginal constraint Tr((X1 +X2 )ρ) = 2 2(ρ13 +ρ23 ) = 0. Numerical primal-dual 4×4 SDP solutions
enforcing all six Pauli constraints show that the dual multiplier cx+ of X1 + X2 becomes strictly
nonzero whenever r1 ̸= r2 and t ∈
/ {±1} (for instance, at (r1 , r2 , t) = (0.95, 0.70, −0.70), the true
six-constraint SDP optimum is 1.026456 versus 1.238608 when the X1 + X2 constraint is omitted;
similarly, Monte Carlo evaluation of rational radial profiles f (∥g∥) at the bottleneck s = −0.42 yields
strictly lower E[E ∗ ] than uniform r1 = r2 = c). While we do not prove a general no-go theorem
for arbitrary radial profiles f , this numerical evidence motivates focusing on uniform Bloch-sphere
shrinkage r1 = r2 = c, where Dz = 0 makes Tr((X1 + X2 )ρ∗ ) = 0 hold identically; determining the
exact closed-form optimum for general r1 ̸= r2 remains an open problem.

3

Uniform-Marginal Pointwise-Realized Matching Reduction

We now show that assigning the same Bloch length c ∈ (0, 1) to every vertex—matched and
unmatched alike—simplifies and strengthens the partially entangled matching rounding algorithm.
Lemma 3.1 (Universal Nonnegativity of Realized Matching Gain). For every c ∈ (0, 1) and every
t ∈ [−1, 1], the realized matching gain
1 − c2 t
2
p
√
is strictly positive. Explicitly, writing q = (1 + t)/2 and sc = 1 − c2 :
∗
∆eq (c, t) := Eeq
(c, t) −

(1 − c2 ) + 2(1 − cq)2
> 0
2

sc 
3s2c
≥
∆eq (c, t) =
3sc + 2 (1 − sc ) − (1 + sc )q 2
> 0
2
2

∆eq (c, t) =

if cq ≥ 1 − sc (Branch 1),
if cq < 1 − sc (Branch 2).

Proof. Substitute t = 2q 2 − 1 and c2 = 1 − s2c . In Branch 1,

4(1 − cq) − 1 − c2 (2q 2 − 1) = 3 − 4cq + 2c2 q 2 − c2 = (1 − c2 ) + 2(1 − cq)2 > 0.
In Branch 2, (1 + sc )q 2 < 1 − sc , and


2(1 + sc )(1 − q 2 ) − 1 + (1 − s2c )(1 − 2q 2 ) = sc 2 + sc − 2(1 + sc )q 2

= sc 3sc + 2((1 − sc ) − (1 + sc )q 2 ) ≥ 3s2c .
Both identities are formally verified over Z in Lean 4.36.0
(matching gain branch1 nonneg and matching gain branch2 nonneg).

5


Algorithm A(c) (Uniform-Marginal Extremal Partial Matching). Given a graph G =
(V, E, w), a level-2 Lasserre SDP solution with Cholesky vectors v1 , . . . , vn ∈ S n−1 satisfying vi · vj =
sij , and c ∈ (0, 1):
1. Sample an i.i.d. standard Gaussian matrix Grnd ∈ R3×n and set ĝi = (Grnd vi )/∥Grnd vi ∥ ∈ S 2
(almost surely well defined) and tij = ĝi · ĝj .
2. Assign positive edge weights uij (g) := wij ∆eq (c, tij ) > 0 and compute a maximum-weight
integral matching M ∗ (g) of (G, u(g)) via Edmonds’ polynomial-time algorithm [4].
3. Prepare the tensor-product mixed state
O

ρ(g, M ∗ (g)) =

ρ∗eq (cĝi , cĝj ) ⊗

(i,j)∈M ∗ (g)

O
i∈V
/ (M ∗ (g))

I + c ĝi · ⃗σ
,
2

and (optionally) sample an independent eigenstate from the rank-≤ 2 spectral decomposition
of each 1- and 2-qubit factor to obtain a pure tensor product of 1- and 2-qubit states with
identical expected energy.
Theorem 3.2 (Uniform-Marginal Pointwise-Realized Reduction). Let d ∈ (0, 1] satisfy (3) (so
∗ (c, ĝ · ĝ )]
d = 1 under [2, 3] and d = 14/15 under [6]). Let F1 (s) := E[ĝi · ĝj ] and Ic (s) := E[Eeq
i
j
for correlated 3-dimensional Gaussians with correlation s. Then A(c) runs in polynomial time and
achieves expected energy
X wij h


i
Eg Tr(HG ρ(g, M ∗ (g))) ≥
1 − c2 F1 (sij ) + d zij 2Ic (sij ) − 1 + c2 F1 (sij ) ,
(6)
2
(i,j)∈E

where zij = max 0, −

1+3sij 
.
2

Proof. Fix any realization g and any matching M . Because every vertex i ∈ V has single-qubit
reduced density matrix 12 (I + c ĝi · ⃗σ ) whether i is matched or unmatched, every unmatched edge
1−c2 t

I+cĝ ·⃗
σ

σ
i ·⃗
(i, j) ∈
/ M has reduced state I+cĝ
⊗ 2 j and exact energy 2 ij . Every matched edge (i, j) ∈ M
2
∗ (c, t ). Therefore, with zero S
e0 /Se1 remainder terms,
has exact energy Eeq
ij


Tr HG ρ(g, M ∗ (g)) =

X

wij

(i,j)∈E

1 − c2 tij
+
2

X

wij ∆eq (c, tij ).

(i,j)∈M ∗ (g)

By Lemma 3.1, uij (g) = wij ∆eq (c, tij ) > 0 for every edge. Applying Edmonds’ matching polytope
inequality (3) pointwise for this fixed realization g yields

Tr HG ρ(g, M ∗ (g)) ≥

X

wij

(i,j)∈E

h 1 − c2 t
2

ij

i
+ d zij ∆eq (c, tij ) .

Taking expectations over g and using linearity of expectation directly gives (6), with zero correlation
between M ∗ (g) and unmatched edges and zero surrogate error in ∆eq .
Remark 3.3 (Trade-Off of Uniform Shrinkage Relative to [1]). In [1], unmatched vertices retain
Bloch length 1, so unmatched edges in Se0 and Se1 achieve higher expected energies 1−F21 (s) and

2
1−cF1 (s)
than 1−c 2F1 (s) when s < 0. However, in the worst-case single-edge analysis [1, Eqs. (19)–(22)],
2

the binding lower bound on s ∈ [−1, 0] is already governed by the Se2 class (where both endpoints
belong to distinct matched edges and thus already incur the shrunk factor c2 ), while on s ∈ [0, 1/3)
the ratio exceeds 1 for every shrinkage factor c ∈ (0, 1]. Consequently, applying uniform shrinkage
c to unmatched vertices sacrifices zero worst-case approximation guarantee relative to [1], while
eliminating the Se0 /Se1 /Se2 edge partition and its random-matching correlation dependency entirely.
All numerical gain over [1] therefore comes strictly from replacing the pure-state Branch-2 energy by
∗ (c, t) in Theorem 2.1.
the exact rank-2 Branch-1 energy Eeq
6


Combining A(c) with the standard deterministic maximum-weight matching algorithm MATCH
(which places singlets |ψ − ⟩ on aP
maximum-weight matching of (G, w) and maximally mixed states
elsewhere, achieving energy ≥ e∈E w2e (1 + 3dze ) [8, 1]) and outputting the higher-energy state
yields, for any mixing parameter µ ∈ [0, 1], worst-case approximation ratio
α(c, µ; d) ≥

inf
s∈[−1,1/3)

Rc,µ,d (s),

(7)

where for s ∈ [−1, 1/3), y = z(s) = max(0, −(1 + 3s)/2), and M1 (s) := −F1 (s),

µ 1 + c2 M1 (s) + dy 2Ic (s) − 1 − c2 M1 (s) + (1 − µ)(1 + 3dy)
Rc,µ,d (s) :=
.
1 − 3s

(8)

c
Substituting the Branch-1 excess decomposition Ic (s) = 1+s
2 (1 + M1 (s)) + Bc (s) from (5) simplifies
the numerator on s ∈ [−1, −1/3] (where 1 − 3s = 2(1 + y)) to

1 + µ d(sc + 2Bc (s)) y + (c2 + dsc (1 + sc ) y) M1 (s) + 3d(1 − µ) y
.
(9)
Rc,µ,d (s) =
2(1 + y)

Crucially, the coefficient c2 + dsc (1 + sc )y multiplying M1 (s) is strictly positive and increasing in y.

4

Exact 1D Angular Density, Hypergeometric Series, and Monotonicity

Theorem 4.1 (Exact 1D Density and Branch-1 Excess Monotonicity). Let g1 , g2 ∼ N (0, I3 ) be
correlated standard 3-dimensional Gaussian vectors with E[g1 g2⊤ ] = sI3 (s ∈ (−1, 1)), and let
t = ĝ1 · ĝ2 ∈ [−1, 1]. Then:
1. The probability density of t on (−1, 1) is
ps (t) = (1 − s2 )3/2 g(st),
√

Z
(10)
(1 + 2a2 ) π2 + arcsin a + 3a 1 − a2
u2
8 ∞
du =
.
g(a) =
2
3
5/2
2
π 0 (u − 2au + 1)
π(1 − a )
R∞
u3
2. g ′ (a) = 48
π 0 (u2 −2au+1)4 du > 0 for all a ∈ (−1, 1). Consequently, for every t ∈ (0, 1]:
 Rs 7→ ps (t) is strictly increasing on [−1, 0], so the Branch-1 excess integral Bc (s) =
1
tcrit ps (t) δc (t) dt is strictly increasing on [−1, 0];
 for every fixed s ∈ (−1, 0), t 7→ ps (t) is strictly decreasing on (0, 1], while t 7→ δc (t) is
strictly increasing on [tcrit , 1].
3. The correlation F1 (s) = E[t] satisfies the exact hypergeometric expansion [5, 10]
∞

M1 (−x) = −F1 (−x) =

X

8
x 2 F1 21 , 12 ; 52 ; x2 =
C2m+1 x2m+1 ,
3π

(11)

m=0

2

(2m+1)
8
where C1 = 3π
and C2m+3 = C2m+1 (2m+2)(2m+5)
> 0. In particular, x 7→ M1 (−x) is strictly
increasing and strictly convex on [0, 1], and 0 ≤ F1 (s) ≤ s < 3s for all s ∈ (0, 1/3).

Proof. In spherical coordinates (r1 , r2 , θ) with t = cos θ, the joint density of (r1 , r2 , t) is
 2

1
r1 + r22 − 2str1 r2
2 2
r r exp −
.
2(1 − s2 )
π(1 − s2 )3/2 1 2
R∞
2
Setting r2 = ur1 (u ∈ (0, ∞), dr2 = r1 du) and integrating over r1 ∈ (0, ∞) using 0 r15 e−Ar1 dr1 = A13
2 −2au
with A = 1+u
(a = st) directly yields
2(1−s2 )
8
ps (t) = (1 − s2 )3/2
π

Z ∞
0

7

u2
du.
(u2 − 2au + 1)3


√
Substituting u = a + b tan φ (b = 1 − a2 , φ ∈ (− arcsin a, π/2)) evaluates the elementary integral
in closed form as (10). Differentiating the integral representation with respect to a ∈ (−1, 1) gives
R∞
u3
2 3/2 and a = st strictly increase with s ∈ [−1, 0]
g ′ (a) = 48
π 0 (u2 −2au+1)4 du > 0. Since both (1 − s )
for every t > 0, s 7→ ps (t) and Bc (s) strictly increase on [−1, 0]. At fixed s < 0, a = st strictly
decreases with t, so t 7→ ps (t) strictly decreases on (0, 1], while δc′ (t) > 0 on (tcrit , 1) directly from
(5). Finally, (11) is the classical 3-dimensional Grothendieck–Briët–de Oliveira Filho–Vallentin
formula [5, 10]; positivity of every C2m+1 implies convexity on [0, 1], and F1 (s) ≤ F1 (1)s = s < 3s
on (0, 1/3).

5

Zero-Float Global Certification and Lean 4.36.0 Verification

We choose the Pythagorean triple (999, 320, 1049) (9992 + 3202 = 10492 ), giving exact rational
parameters:
p
999
320
c =
1 − c2 =
≈ 0.952336,
sc =
,
1049
1049
27
89
1 − sc
2
=
,
tcrit = 2qcrit
−1 =
.
qcrit =
c
37
1369
Theorem 5.1 (Certified World-Record Approximation Ratios for Quantum Max-Cut). With
c = 999/1049, the polynomial-time algorithm taking the better of A(c) and MATCH prepares a tensor
product of 1- and 2-qubit pure states achieving:
9
1. Under the [2, 3] matching polytope bound (d = 1, µ = 10
):
α ≥

61480
= 0.61480
100000

(exact value 0.61480910, certified floor 0.614800991).

879
2. Under the [6] level-2 Lasserre matching bound (d = 14
15 , µ = 1000 ):

α ≥

61184
= 0.61184
100000

(exact value 0.61185072, certified floor 0.611841087).

Proof. We partition s ∈ [−1, 1/3) into three regimes and verify each unconditionally in integer
arithmetic (scale Q = 1015 ) and in the Lean 4.36.0 kernel:
2

F1 (s)
Regime 1: s ∈ [0, 1/3). Here y = 0, 0 ≤ F1 (s) ≤ s < 3s, and c2 < 1, so Rc,µ,d (s) = 1−µc
≥
1−3s
1−F1 (s)
1−3s ≥ 1 (cert positive d1, cert positive d14).

Regime 2: s ∈ [−1/3, 0]. Here y = 0 and x = −s ∈ [0, 1/3]. Dropping all higher-order positive
terms of (11) yields the linear bound M1 (−x) ≥ C1 x. Since µc2 C1 < 3, the linear-fractional lower
2C x
1
bound 1+µc
is strictly decreasing on [0, 1/3] and attains its minimum at x = 1/3:
1+3x
(
0.615475571 > 0.61480 (d = 1, µ = 9/10),
1 + µc2 C1 /3
Rc,µ,d (s) ≥
≥
2
0.612781141 > 0.61184 (d = 14/15, µ = 879/1000),
kernel-verified in Lean 4.36.0 via middle s regime exact (cert middle d1, cert middle d14).
(0)

Regime 3: s ∈ [−1, −1/3]. We cover [−1, −1/3] by 18 contiguous subintervals [sa , sb ] with sa = −1,
(k)
(k−1)
(17)
sa = sb
, and sb = −333333333333333/1015 > −1/3 (strict overlap at −1/3, zero boundary
gap). On each subinterval [sa , sb ] with y = −(1 + 3s)/2 ∈ [ylo , yhi ]:
1. By Theorem 4.1(2), Bc (s) ≥ Bc (sa ) ≥ Blo , where on [−1, −0.72] the trivial bound Blo = 0
already suffices, and on [−0.72, −1/3] (Nt ∈ {128, 512, 2048}),
Bc (sa ) ≥

N
t −1
X

(tj+1 − tj ) psa (tj+1 ) δc (tj ) ≥ Blo ,

j=0

computed with outward-rounded 128-bit integer
interval arithmetic (Machin’s formula for π,
√
half-angle arcsin(−x) = −2 arctan(x/(1 + 1 − x2 )) with alternating Leibniz remainders).
8


2. By convexity of (11) at x = −sb , using the 16-term rational partial sums M1,lo ≤ M1 (sb ) and
′
M1,lo
≤ M1′ (sb ),
′
M1 (s) ≥ M1,lo + 32 M1,lo
(y − ylo )
∀s ∈ [sa , sb ].
3. Lower-bounding the positive coefficient of (y − ylo ) ≥ 0 in (9) by c2 + dsc (1 + sc )ylo produces
an exact affine numerator A0 + A1 y:


A0 + A1 y
A0 + A1 ylo A0 + A1 yhi
Rc,µ,d (s) ≥
≥ min
,
2(1 + y)
2(1 + ylo )
2(1 + yhi )
by the Möbius linear-fractional endpoint lemma (mobius endpoint lemma in Lean 4.36.0).
The pure-integer C99 certifier c/cert qmc 1d.c (0 float, 0 double, 0 <math.h>) produces the
18-segment certificate cert final.json in 0.082 s (Table 1). To maintain an exact boundary of
formal trust, the verification is split cleanly into two complementary layers:
 Analytic and zero-float numerical certification layer: Theorems 4.1–5.1 prove the real-analytic
Gaussian density (10), excess monotonicity, and hypergeometric series (11); c/cert qmc 1d.c
computes the outward-rounded 128-bit integer Machin π, coefficients C1 , . . . , C31 , and 1D
Riemann sums Blo ; python/verify zero float.py independently checks the C source audit, exact rational Theorem 2.1 witnesses, Machin π and C1 , . . . , C31 , contiguity, and every
Möbius bound in pure int/Fraction arithmetic (13/13 adversarial pytest checks pass); and
python/verify mpmath iv.py cross-checks Blo < Bc (sa ) via 25-digit mpmath.quad across all
18 segments.
 Standalone Init-only Lean 4.36.0 algebraic and integer kernel layer: The library QmcBlochBall
(19 audited theorems, warningAsError = true, 0 sorry, 0 native decide, 0 Lean.ofReduceBool,
no Mathlib) kernel-verifies the exact integer SOS/PSD identities of Theorem 2.1, the Branch-1
dominance square (5), the realized matching-gain nonnegativity of Lemma 3.1, the Möbius
linear-fractional endpoint lemma, the Regime-1 and Regime-2 inequalities, and the complete
18-segment integer certificate chain (cert contiguous cover, cert d1 every segment valid,
and
cert d14 every segment valid). It does not formalize real-analytic integration, arcsin, or
the hypergeometric convergence of (11), which reside in the analytic and zero-float layer above.

Table 1: Complete 18-segment Regime-3 zero-float certificate (c = 999/1049, scale Q = 1015 ,
Machin π ∈ [3.141592653589612, 3.141592653589980], C1 ≥ 0.848826363156724). Table entries are
displayed to 6 decimal places (exact 15-digit integer floors in cert final.json). Global minima
across [−1, −1/3] are αd=1 ≥ 0.614800991 > 0.61480 (seg. 8) and αd=14/15 ≥ 0.611841087 > 0.61184
(seg. 6).
Seg.

sa

sb

Nt

Blo

M1,lo (sb )

αd=1,lo

αd=14/15,lo

0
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

−1.000000
−0.720000
−0.526667
−0.478333
−0.454167
−0.442083
−0.436042
−0.433021
−0.430000
−0.423958
−0.420937
−0.417917
−0.414896
−0.411875
−0.405833
−0.393750
−0.381667
−0.357500

−0.720000
−0.526667
−0.478333
−0.454167
−0.442083
−0.436042
−0.433021
−0.430000
−0.423958
−0.420937
−0.417917
−0.414896
−0.411875
−0.405833
−0.393750
−0.381667
−0.357500
−0.333333

0
0
128
128
128
128
128
512
2048
512
512
512
128
128
128
128
128
128

0.000000
0.000000
0.004225
0.004968
0.005362
0.005564
0.005667
0.005783
0.005852
0.005941
0.005994
0.006047
0.006033
0.006086
0.006193
0.006411
0.006632
0.007085

0.649933
0.460723
0.416078
0.394045
0.383093
0.377633
0.374907
0.372184
0.366744
0.364027
0.361313
0.358602
0.355893
0.350481
0.339686
0.328925
0.307503
0.286204

0.632535
0.616494
0.615469
0.615021
0.614890
0.614849
0.614834
0.614825
0.614801
0.614801
0.614802
0.614805
0.614804
0.614807
0.614812
0.614935
0.615020
0.615662

0.627502
0.613084
0.612273
0.611939
0.611860
0.611844
0.611841
0.611844
0.611842
0.611851
0.611859
0.611871
0.611881
0.611895
0.611924
0.612086
0.612214
0.612912

9


Table 2: Comparison of polynomial-time worst-case approximation ratios for Quantum Max-Cut
on general positively edge-weighted graphs (C50 ). All bounds prepare a tensor product of 1- and
2-qubit states.

6

Algorithm / Framework

Matching Bound

Exact Value

Certified

Gharibian–Parekh [5] (product states)
Parekh–Thompson [9] / Lee–Parekh [8]
Gribling–Sinjorgo–Sotirov [6] (general)
Apte–Lee–Marwaha–Parekh–Sud [1]
879
999
) + MATCH, µ = 1000
)
This work (A( 1049

None
d = 1/2 → 2/3
d = 14/15
d = 14/15 [6]
d = 14/15 [6]

0.498
0.531 → 0.599
0.60328
0.611324
0.611851

—
—
—
—
0.61184

Gribling–Sinjorgo–Sotirov [6] (triangle-free)
[1] + [2] + [3]
999
9
This work (A( 1049
) + MATCH, µ = 10
)

Triangle-free
d = 1 [3]
d = 1 [3]

0.61383
0.614277
0.614809

—
—
0.61480

Discussion and Open Problems

Our exact equal-norm two-qubit theorem (Theorem 2.1) exhausts the optimal 2-qubit marginalpreserving singlet energy on uniform Bloch spheres, while Remark 2.2 reveals that unequal-norm
radial variation is penalized by the active Tr((X1 + X2 )ρ) = 0 constraint. Pushing C50 further toward
the 5/8 = 0.625 structural ceiling [2, 3] therefore points cleanly to three concrete open directions:
1. Three-qubit marginal-preserving extremal states: Replace 2-qubit matchings by vertexdisjoint 3-qubit star or path packings, optimizing Tr((h12 + h13 )ρ123 ) subject to uniform
single-qubit Bloch marginals cĝ1 , cĝ2 , cĝ3 .
2. Non-Gaussian / coupled SO(3)-equivariant product rounding: Determine whether a
non-Gaussian spherical rounding map from SDP vectors vi ∈ S n−1 to r̂i ∈ S 2 increases the
∗ (c, r̂ · r̂ )] near the bottleneck s ≈ −0.42 without losing too much
convex expectation E[Eeq
i
j
correlation −F (s) at s = −1/3.
3. Tighter k-qubit local SDP hierarchies beyond matching polytopes: Combining the
[3] token-graph spectral bounds with higher-order star/odd-cycle entanglement monogamy
inequalities to narrow the gap between 0.614809 and 5/8 = 0.625.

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
[6] S. Gribling, L. Sinjorgo, and R. Sotirov, Improved approximation ratios for the Quantum
Max-Cut problem on general, triangle-free and bipartite graphs, arXiv:2504.11120 (2025).
[7] R. King, An Improved Approximation Algorithm for Quantum Max-Cut, Quantum 7 (2023),
1180, arXiv:2209.02589.

10


[8] E. Lee and O. Parekh, An improved Quantum Max Cut approximation via Maximum Matching,
arXiv:2401.03616 (2024).
[9] O. Parekh and K. Thompson, Application of the Level-2 Quantum Lasserre Hierarchy in
Quantum Approximation Algorithms, ICALP 2021, LIPIcs 198, 102:1–102:20 (2021).
[10] O. Parekh and K. Thompson, An Optimal Product-State Approximation for 2-Local Quantum
Hamiltonians with Positive Terms, arXiv:2206.08342 (2022).

11

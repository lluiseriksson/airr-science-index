# Breaking the 0.621 Barrier for Quantum Max-Cut Without Matchings: Oblate 3D Gaussian Rounding, Antipodally-Conjugate Pythagorean Tangent Frames, and Depth-1 Commuting Pauli Circuits

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3WBG0NNYEG9FT9TJ/](https://airr.science/papers/ARR-2026-3WBG0NNYEG9FT9TJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3WBG0NNYEG9FT9TJ/ARR-2026-3WBG0NNYEG9FT9TJ-v2.pdf](https://airr.science/papers/ARR-2026-3WBG0NNYEG9FT9TJ/ARR-2026-3WBG0NNYEG9FT9TJ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-3WBG0NNYEG9FT9TJ` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Theoretical Computer Science, Optimization
- **Keywords:** Quantum Max-Cut, approximation algorithms, depth-1 commuting Pauli circuit, Lasserre hierarchy, star monogamy, oblate Gaussian rounding, Mehler-Hermite positivity, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263wbg0nnyeg9ft9tj.v2](https://n2t.net/ark:/77985/a1arr20263wbg0nnyeg9ft9tj.v2)

## How to Cite

> Lluis Eriksson (2026). Breaking the 0.621 Barrier for Quantum Max-Cut Without Matchings: Oblate 3D Gaussian Rounding, Antipodally-Conjugate Pythagorean Tangent Frames, and Depth-1 Commuting Pauli Circuits. AIRR.SCIENCE, ARR-2026-3WBG0NNYEG9FT9TJ (v2). https://airr.science/papers/ARR-2026-3WBG0NNYEG9FT9TJ/

```bibtex
@article{arr_2026_3wbg0nnyeg9ft9tj,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 0.621 Barrier for Quantum Max-Cut Without Matchings: Oblate 3D Gaussian Rounding, Antipodally-Conjugate Pythagorean Tangent Frames, and Depth-1 Commuting Pauli Circuits}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3WBG0NNYEG9FT9TJ (v2)},
  url     = {https://airr.science/papers/ARR-2026-3WBG0NNYEG9FT9TJ/},
}
```

## Abstract

We establish an unconditional polynomial-time approximation ratio strictly exceeding 0.62156 (certified exact rational 15539/25000, exact infimum 0.62157292...) for general positively edge-weighted Quantum Max-Cut (constant C_50 in Tao's optimization-problems benchmark), and strictly exceeding 0.62568 > 5/8 (certified 7821/12500, exact infimum 0.62570072...) for all positively weighted triangle-free graphs, directly from polynomial-time Lasserre level-2 star monogamy with zero matching rounding, zero odd-set polytopes, zero Kikuchi hierarchy, and zero algorithm mixing. Using oblate 3D Gaussian rounding (kappa=4/5; or isotropic kappa=1 achieving 497/800 = 0.62125), an antipodally-conjugate Pythagorean spherical tangent frame ((28,45,53) or (60,91,109)), and a single deterministic depth-1 commuting Pauli-rotation circuit with exponential-cosine angle law cos(2*theta_e) = exp(-lambda*z_e), we prove: (1) an exact 2^n local Pauli expectation law with universal fixed-sign triangle positivity (<Z_i Z_j>_U >= C_{i\j} C_{j\i} >= exp(-2*lambda*(1-z_ij)) and 0 <= <Y_i Y_j>_U <= 1 - <Z_i Z_j>_U) together with O(n|E|) classical energy evaluation; (2) square-root entanglement gain scaling Theta(sqrt(z_e)) right above s = -1/3 lifting the traditional matching bottleneck s = -0.42 to 0.638; (3) exact Mehler-Hermite positivity (C_k >= 0, Parseval sum 1) and Wallis-binomial zero-float exact-Q interval certification across the entire continuum s in [-1, 1/3] (3,488 adaptive rational subintervals; AST_AUDIT=(0,0,0); 7/7 pytest including exact Q[i] 2^4 K_4 lab-frame verification and hostile tamper controls); and (4) exact unequal-norm 2-qubit singlet closed forms explaining the -1/2*|r_1 - r_2| purity-mismatch kink obstruction against variable radial Bloch rounding. All algebraic identities, all-n inductive triangle-positivity theorems, and exact 2^4 Z[i] K_4 Pauli verifications are formalized in pure Init-only Lean 4.36.0 (27/27 theorems, 0 sorryAx, 0 Classical.choice, 0 Quot.sound, 0 Lean.ofReduceBool, -DwarningAsError=true).

## Full Text

AIRR.SCIENCE · ARR-2026-3WBG0NNYEG9FT9TJ v2 [Mathematics] 10 Dec 2026

Breaking the 0.621 Barrier for Quantum Max-Cut
Without Matchings:
Oblate 3D Gaussian Rounding, Antipodally-Conjugate
Pythagorean
Tangent Frames, and Depth-1 Commuting Pauli
Circuits
Lluis Eriksson
December 10, 2026

Abstract
We establish an unconditional polynomial-time approximation ratio strictly exceeding
0.62156 for the general positively edge-weighted Quantum Max-Cut (QMC) problem (the antiferromagnetic Heisenberg spin- 12 Hamiltonian, constant C50 in Tao’s optimization-problems
benchmark), and an unconditional ratio strictly exceeding 0.62568 > 58 for all positively
weighted triangle-free graphs. In contrast to the entire 2023–2026 frontier of matchingbased QMC algorithms—which rely on fractional matching polytopes, odd-set rounding
(d = 14
15 ), or Kikuchi-graph Sum-of-Squares hierarchies (d = 1, achieving 0.614277 in Bakshi–
Basu–Kothari–Li, May 2026)—our algorithm uses zero matching rounding, zero odd-set
polytopes, and
Pzero algorithm mixing. Directly from polynomial-time Lasserre level-2 star
monogamy ( j̸=i zij ≤ 1, where zij = max(0, (−1 − 3sij )/2)), we round the SDP unit
vectors via oblate 3D Gaussian projection ûi = (gix , giy , κgiz )/∥ · ∥, attach a right-handed
ψ-rotated spherical tangent frame (x̂i , ŷi , ûi ) with antipodal conjugation êθ (−û) = +êθ (û)
and êϕ (−û) = −êϕ (û), and apply a single deterministic depth-1 commuting Pauli-rotation
⃗ =Q
circuit U (θ)
σi )(x̂j · ⃗σj )) with the exponential-cosine angle law
e=(i,j)∈E exp(+iθe (x̂i · ⃗
cos(2θe ) = e−λze .
Four structural mechanisms drive this improvement: (1) under fixed-sign angles θe ∈ [0, π4 ],
common neighbors in arbitrary cliques Kn strictly increase ⟨Zi Zj ⟩U ≥ Ci\j Cj\i ≥ e−2λ(1−zij )
while confining triangle interference to 0 ≤ ⟨Yi Yj ⟩U ≤ 1 − ⟨Zi Zj ⟩U , and deterministic angles
factorize
the Gaussian expectation cleanly; (2) the entanglement gain scales as sin(2θe ) =
√
√
1 − e−2λze = Θ( ze ) right above sij = − 13 , creating a square-root cusp that lifts the
classical matching bottleneck s ≈ −0.42 to 0.638; (3) oblate projection (κ = 45 ) paired with the
45
exact Pythagorean frame (sin ψ, cos ψ) = ( 28
53 , 53 ) simultaneously amplifies even-odd tangent
(κ)
alignmentPFθ −Fϕ and neutralizes ⟨Yi Yj ⟩U across s ≤ − 13 ; and (4) Mehler–Hermite positivity
(Ck ≥ 0,
Ck = 1) plus Wallis binomial expansions yield a 100% zero-float exact-Q interval
15539
proof across the entire continuum s ∈ [−1, 31 ]. We certify α ≥ 25000
= 0.62156 (infimum of our
edgewise lower-bound curve Rlb : 0.62157292 . . .) for general weighted graphs, αiso ≥ 497
800 =
7821
0.62125 for isotropic 3D rounding (κ = 1, (60, 91, 109)), and αtf ≥ 12500
= 0.62568 > 85 for
triangle-free weighted graphs. We also prove exact unequal-norm 2-qubit singlet closed forms
explaining why variable radial Bloch rounding fails under a − 12 |r1 − r2 | purity-mismatch kink.
Every algebraic identity, all-n inductive triangle-positivity law, and 24 -dimensional K4 Pauli
statevector check is formalized in pure Init-only Lean 4.36.0 (27/27 theorems, 0 sorryAx,
0 Classical.choice, -DwarningAsError=true) alongside an AST-audited zero-float exact-Q
Python suite (7/7 tests, 3,488 exact rational subintervals).

1


1

Introduction and Main Results

Given a finite simple graph G = (V, E) with n = |V | vertices and non-negative edge weights
w : E → R≥0 , the Quantum Max-Cut (QMC) problem asks for the maximum eigenvalue (groundstate energy up to sign) of the n-qubit 2-local anti-ferromagnetic Heisenberg Hamiltonian
HG =

X

we hij ,

hij =

e=(i,j)∈E

I − ⃗σi · ⃗σj
I − Xi Xj − Yi Yj − Zi Zj
=
,
2
2

(1)

where ⃗σi = (Xi , Yi , Zi ) denotes the Pauli triple acting on qubit i and we follow the standard
normalization in which 0 ⪯ hij ⪯ 2I (equivalently, hij = 2|ψ − ⟩⟨ψ − |ij has maximum eigenvalue 2
on the two-qubit singlet |ψ − ⟩; all approximation ratios are invariant under positive rescaling of hij ).
Computing OPT(G) = λmax (HG ) is QMA-complete [3], and determining the optimal polynomialtime classical approximation ratio αQMC (tracked as constant C50 in Tao’s optimizationproblems
repository) has become a central benchmark in quantum approximation algorithms.

1.1

Literature Context and the Matching-Rounding Plateau

Following Gharibian and Parekh’s 0.498-approximation via product states [1], Anshu, Gosset,
and Moretz [2] introduced the first entangled rounding algorithm for QMC, achieving 0.531 by
applying a depth-1 commuting Pauli circuit to a classical Goemans–Williamson hyperplane cut
(k = 1). Subsequent breakthroughs pivoted away from overlapping-edge circuits toward star
monogamy in the Lasserre level-2 SDP relaxation [4, 5] (0.533 → 0.562) and disjoint matching
states coupled with 3D Gaussian Bloch rounding: King [6] achieved 0.582 by applying two-qubit
unitaries on a sampled matching; Lee and Parekh [7] reached 0.595; Gribling et al. [8] improved the
analysis to 0.603 on general graphs and 0.61383 on triangle-free graphs; and partially entangled
matchings combined with odd-set fractional matching rounding (d = 14
15 ) pushed the general
weighted ratio to 0.611324 [9]. Most recently, Bakshi, Basu, Kothari, and Li [10] (May 2026)
used sharp Kikuchi-graph eigenvalue bounds to eliminate the odd-set loss (d = 1), establishing
the standing published polynomial-time world record of 0.614277 (subsequently sharpened to
0.614809 within the same 2-qubit matching paradigm via exact marginal-preserving two-qubit
extremal states [13]). Separately, Crosta, Saubanère, and Huber [11] (June 2026) proposed
a hybrid quantum-hardware algorithm using analog Rydberg-atom dynamics that achieves a
conditional ratio of 0.651 while citing 0.614 as the classical polynomial-time SDP benchmark.
Why did the entire 2023–2026 polynomial-time literature plateau around 0.614–0.615? Every
algorithm in [6, 7, 9, 10, 13] restricts entanglement exclusively to vertex-disjoint matchings (K2
components). In the Lasserre level-2 relaxation, every vertex i obeys the star monogamy inequality
X


zij ≤ 1,

zij := max 0,

j∈V \{i}

−1 − 3sij
2


,

(2)
1−3s

where sij = vi · vj ∈ [−1, 1] is the normalized edge correlation and the SDP edge value is 2 ij .
Any matching-based algorithm allocates edge entanglement probability at most d · zij , which scales
linearly O(zij ) right above the antiferromagnetic threshold sij = − 13 . At the worst-case binding
correlation s ≈ −0.42 of all matching algorithms, z ≈ 0.13, leaving 87% of edges completely
unentangled. Moreover, as we prove in Section 5, neither variable radial Bloch lengths r(∥gi ∥)
(blocked by an exact − 21 |r1 − r2 | purity-mismatch kink) nor arbitrary convex mixtures over equalnorm matching algorithms {A(c) : c ∈ [0, 1]} (whose global minimax optimum is 0.61480991) can
escape this 0.615 ceiling.

1.2

Main Theorems

We surpass this plateau by returning to Anshu–Gosset–Moretz’s depth-1 commuting circuit
paradigm—upgrading it with three geometric and algebraic mechanisms: (i) oblate 3D Gaussian
2


rounding into S 2 , (ii) antipodally-conjugate Pythagorean spherical tangent frames, and (iii) the
fixed-sign exponential-cosine angle law cos(2θe ) = e−λze . Crucially, our algorithm operates directly
on the standard polynomial-time Lasserre level-2 SDP without ever solving a matching problem,
rounding an odd-set polytope, or invoking a higher-degree Kikuchi hierarchy.
Theorem 1.1 (Unconditional 0.62156-Approximation for General Weighted QMC Without
Matchings). There is a polynomial-time randomized algorithm (Algorithm 2.1) taking only the
Lasserre level-2 SDP solution of any positively edge-weighted graph G = (V, E, w) and outputting an
explicit n-qubit depth-1 commuting Pauli-rotation circuit state |Ψ⟩ with exact rational parameters
4
κ= ,
5


(sin ψ, cos ψ) =

28 45
,
,
53 53


λ=

79
,
1000

such that for every edge e = (i, j) ∈ E with SDP correlation se ∈ [−1, 1],


E ⟨Ψ|he |Ψ⟩ ≥

15539 1 − 3se
1 − 3se
·
= 0.62156 ·
,
25000
2
2

(3)

and consequently E[⟨Ψ|HG |Ψ⟩] ≥ 0.62156 SDP2 (G) ≥ 0.62156 OPT(G) (where our edgewise
lower-bound curve Rlb (s) has infimum 0.62157292 . . ., providing a lower bound on the algorithm’s
true worst-case ratio). Moreover, for isotropic 3D Gaussian rounding (κ = 1, Pythagorean frame
60 91
2
(sin ψ, cos ψ) = ( 109
, 109 ), λ = 25
), the same algorithm achieves


E ⟨Ψ|HG |Ψ⟩ ≥

497
SDP2 (G) = 0.62125 SDP2 (G)
800

(4)

(infimum of Rlb : 0.62126480 . . .). For any realization, the exact energy ⟨Ψ|HG |Ψ⟩ is classically
computable in O(n|E|) time via Theorem 2.2, yielding an explicit circuit achieving (0.62156 −
ε) OPT(G) with high probability in polynomial time.
Theorem 1.2 (Triangle-Free Weighted QMC Surpasses the 58 Barrier). For every positively
edge-weighted triangle-free graph G = (V, E, w), the triangle interference expectation ⟨Yi Yj ⟩U
7
31
vanishes identically on every edge (i, j) ∈ E. Setting κ = 10
, ψ = π4 (sin(2ψ) = 1), and λ = 500
in Algorithm 2.1 yields an unconditional polynomial-time approximation ratio


E ⟨Ψ|HG |Ψ⟩ ≥

7821
5
SDP2 (G) = 0.62568 SDP2 (G) >
OPT(G)
12500
8

(5)

(infimum of Rlb : 0.62570072 . . .), improving the prior triangle-free record 0.61383 [8] by +0.01185.
Figure 1 displays the exact edgewise ratio curves Rlb (s) across s ∈ [−1, −0.26], illustrating how
√
the Θ( ze ) square-root cusp right above s = − 13 completely eliminates the matching bottleneck
at s ≈ −0.42.

2

Depth-1 Commuting Pauli Circuits and Fixed-Sign Triangle
Positivity

We first establish the exact quantum expectation values of our depth-1 commuting circuit on
an arbitrary weighted graph G = (V, E, w) and prove the algebraic triangle-positivity law that
eliminates adversarial common-neighbor cancellation.

2.1

The Algorithm

Algorithm 2.1 (Oblate Tangent-Frame Depth-1 Commuting Circuit). Given a weighted graph
G = (V, E, w) and parameters κ ∈ (0, 1], ψ ∈ (0, π4 ], λ > 0:

3


Table 1: Comparison of polynomial-time classical SDP-rounding approximation algorithms for
positively weighted Quantum Max-Cut (C50 ). All bounds below are unconditional on Lasserre
level 2 unless noted; Crosta–Saubanère–Huber [11] (0.651) uses hybrid analog Rydberg-atom
quantum dynamics and is not a classical SDP-rounding bound.
Reference

Entanglement Mechanism

SDP / Matching

General Tri.-Free

Gharibian–Parekh [1]
Anshu–Gosset–Moretz [2]
Parekh–Thompson [5]
King [6]
Lee–Parekh [7]
Gribling et al. [8]
ALMPS25 [9]
BBKL26 [10] (May 2026)
Eriksson [13] (AIRR)

Product states
Depth-1 circuit on k=1 cut
Product + star monogamy
Matching + 3D Gaussian
Star/matching hybrid
Refined matching analysis
Part. ent. matching
Matching + Kikuchi SoS
Exact 2-qubit matching

Level-1
Level-1
Level-2
Level-2 + M
Level-2 + M
Level-2 + M
14
Level-2 + d= 15
Kikuchi (d=1)
Kikuchi (d=1)

0.498
0.531
0.562
0.582
0.595
0.603
0.611324
0.614277
0.614809

This work (Iso. κ=1)
Depth-1 commuting
7
) Depth-1 commuting
This work (Obl. κ= 45 , 10

—
—
—
—
—
0.61383
—
—
—

Level-2 (no M ) 0.62125 0.62476
Level-2 (no M ) 0.62156 0.62568

1. Lasserre Level-2 SDP. Solve the standard symmetry-reduced quantum Lasserre level2 SDP for QMC [5, 6] in polynomial time, obtaining unit vectors v1 , . . . , vn ∈ S N −1 with
P
e
sij = vi · vj ∈ [−1, 1] and SDP2 (G) = e∈E we 1−3s
≥ OPT(G) satisfying star monogamy (2).
2
2. Deterministic Exponential-Cosine Gate Angles. For each edge e = (i, j) ∈ E, compute
ze = max(0, (−1 − 3se )/2) ∈ [0, 1] and set

1
θe := arccos e−λze ∈
2

π
0,
.
4


(6)

3. Oblate 3D Gaussian Rounding and Spherical Tangent Frames. Sample a 3×N matrix
Grand with i.i.d. N (0, 1) entries. For each vertex i ∈ V , let gi = Grand vi = (gix , giy , giz ) ∈ R3 ,
form the oblate unit Bloch vector
(gix , giy , κgiz )
∈ S2,
ûi := q
2 + g 2 + κ2 g 2
gix
iy
iz

(7)

q

and (almost surely away from the poles ri = u2ix + u2iy = 0) define the spherical tangent
basis


uiz uix uiz uiy
uiy uix
êθ (ûi ) =
,
, −ri ,
êϕ (ûi ) = −
,
,0 ,
(8)
ri
ri
ri ri
together with the ψ-rotated right-handed orthonormal frame (x̂i , ŷi , ûi ):
ŷi = − sin ψ êθ (ûi ) + cos ψ êϕ (ûi ).

x̂i = cos ψ êθ (ûi ) + sin ψ êϕ (ûi ),

(9)

4. Depth-1 Commuting Pauli Circuit. Output the n-qubit quantum state
⃗
|Ψ⟩ := U (θ)

n
O

|ûi ⟩,

⃗ :=
U (θ)

i=1

Y


exp + iθe (x̂i · ⃗σi )(x̂j · ⃗σj ) ,

(10)

e=(i,j)∈E

where |ûi ⟩ is the pure single-qubit state with Bloch vector ûi ((ûi · ⃗σi )|ûi ⟩ = +|ûi ⟩).
Because every two-qubit generator (x̂i · ⃗σi )(x̂j · ⃗σj ) acts on qubit i strictly along the same
⃗ mutually commute regardless of edge overlaps or graph degree.
local axis x̂i , all gates in U (θ)

4


Depth-1 Commuting Circuits vs. Matching-Based Rounding on Quantum Max-Cut
Guaranteed edgewise ratio Rlb(s)

0.68

Triangle-free oblate (κ = 107 , ψ = π4 ): α ≥ 0.62568 > 58
General oblate (κ = 45 , (28, 45, 53)): α ≥ 0.62156
General isotropic
κ = 1,
(60,
91, 109)): α ≥ 0.62125
√ ze cusp (lifts
s≈
− 0.42
999
0.638 (+0.023
matchings!)
Matchingtobaseline
(d = 1, cover
= 1049
): α ≈ 0.61481

0.67
0.66
0.65
0.64
0.63

5/8 = 0.625

0.62
0.61

BBKL26 (May 2026): 0.614277

−1.0

−0.9

−0.8

−0.7

−0.6

−0.5

−0.4

Lasserre level-2 edge correlation sij = vi ⋅ vj

−0.3

Figure 1: Guaranteed edgewise approximation ratio Rlb (s) vs. Lasserre level-2 edge correlation
sij = vi · vj . Our standalone depth-1 commuting circuits require zero matching rounding and lift
√
the traditional matching bottleneck s ≈ −0.42 from 0.6148 to 0.638 via the ze square-root cusp,
leaving only two mild minima near s = − 13 and s ≈ −0.67.

2.2

Exact Multiqubit Local Pauli Expectations and Fixed-Sign Triangle Positivity

At each vertex i ∈ V , denote the local right-handed Pauli operators by Xiloc = x̂i ·⃗σi , Yiloc = ŷi ·⃗σi ,
N
loc loc
⃗ =Q
and Ziloc = ûi · ⃗σi . In this local basis, i |ûi ⟩ = |0⟩⊗n and U (θ)
e=(i,j)∈E exp(+iθe Xi Xj ).
For any edge e = (i, j) ∈ E, let N (i) denote the neighbors of i in G, let Sij = N (i) ∩ N (j) be
the set of common neighbors forming triangles with (i, j), and define the non-common and total
vertex cosine products
Y

Ci\j :=

cos(2θik ),

Cinon :=

Y

cos(2θik ),

(11)

cos(2θik + 2θjk ).

(12)

k∈N (i)\(Sij ∪{j})

k∈N (i)\{j}

and the common-neighbor interference products
Aij := Cinon Cjnon

Y

Bij := Cinon Cjnon

cos(2θik − 2θjk ),

k∈Sij

Y
k∈Sij

Theorem 2.2 (Exact 2n Pauli Expectation Law and Fixed-Sign Triangle Positivity). For any
graph G = (V, E), any right-handed local frames (x̂i , ŷi , ûi ), and any edge angles θe ∈ [0, π4 ], let
⃗ † OU (θ)|0
⃗ ⊗n ⟩. Then for every edge (i, j) ∈ E:
⟨O⟩U := ⟨0⊗n |U (θ)
(a) Exact Closed Forms:
Aij − Bij
,
2
⟨Xiloc Yjloc ⟩U = + sin(2θij ) Cj\i ,

Aij + Bij
,
2
⟨Yiloc Xjloc ⟩U = + sin(2θij ) Ci\j ,

⟨Yiloc Yjloc ⟩U =

⟨Ziloc Zjloc ⟩U =

5

(13)
(14)


and all five remaining local two-qubit Pauli expectations (⟨Xi Xj ⟩U , ⟨Xi Zj ⟩U , ⟨Zi Xj ⟩U ,
⟨Yi Zj ⟩U , ⟨Zi Yj ⟩U ) vanish identically. Consequently, the exact lab-frame QMC edge energy is
⟨Ψ|hij |Ψ⟩ =

1
1 − (ûi · ûj )⟨Ziloc Zjloc ⟩U − (ŷi · ŷj )⟨Yiloc Yjloc ⟩U
2


+ sin(2θij ) (−ŷi · x̂j )Ci\j + (−x̂i · ŷj )Cj\i . (15)
(b) Fixed-Sign Triangle Positivity: Since 2θe ∈ [0, π2 ] for every e ∈ E,
⟨Ziloc Zjloc ⟩U ≥ Ci\j Cj\i ,

0 ≤ ⟨Yiloc Yjloc ⟩U ≤ 1 − ⟨Ziloc Zjloc ⟩U ≤ 1 − Ci\j Cj\i . (16)

In particular, if G is triangle-free (Sij = ∅), then ⟨Ziloc Zjloc ⟩U = Ci\j Cj\i and ⟨Yiloc Yjloc ⟩U = 0.
Proof. Drop the superscript “loc” throughout the proof. Because Xu Xv commutes with Xi
and anticommutes with both Yi and Zi whenever i ∈ {u, v}, conjugating single-qubit Paulis by
Q
U = e e+iθe Xu Xv gives U † Xi U = Xi and
U † Zi U = Zi

Y

(cos 2θik + i sin 2θik Xi Xk ),

k∈N (i)

U † Yi U = Yi

Y

(cos 2θik + i sin 2θik Xi Xk ).

k∈N (i)

For Yi Xj : since U † Xj U = Xj and Xj commutes with all factors,
U † (Yi Xj )U = Yi Xj (cos 2θij + i sin 2θij Xi Xj )

Y

(cos 2θik + i sin 2θik Xi Xk ).

k∈N (i)\{j}

Using Yi Xj (iXi Xj ) = i(Yi Xi )Ij = i(−iZi ) = +Zi , and noting that any term carrying Xk on
k∈
/ {i, j} has zero expectation on |0k ⟩ while ⟨0|Yi |0⟩ = ⟨0|Xj |0⟩ = 0 and ⟨0|Zi |0⟩ = 1, we obtain
⟨Yi Xj ⟩U = + sin(2θij )Ci\j . Swapping i ↔ j gives ⟨Xi Yj ⟩U = + sin(2θij )Cj\i . For Zi Xj , the same
expansion produces Zi Xj (iXi Xj ) = −Yi , whose expectation on |0⟩ is 0; likewise Xi Xj commutes
with U and has expectation 0.
For Zi Zj and Yi Yj , notice that the (i, j) gate commutes with both Zi Zj and Yi Yj , so its
factors cancel identically. Every non-common neighbor k ∈
/ Sij contributes cos(2θik ) (or cos(2θjk ))
because Xk has zero expectation on |0k ⟩. For each common neighbor k ∈ Sij , the product of the
two k-factors retains only its Xk -free part:
⟨0k |(cos ak + i sin ak Xi Xk )(cos bk + i sin bk Xj Xk )|0k ⟩ = ck − sk Xi Xj ,
where ak = 2θik , bk = 2θjk , ck = cos ak cos bk , and sk = sin ak sin bk . Expanding
sk Xi Xj ) = Peven I − Podd Xi Xj using (Xi Xj )2 = I gives






1
Peven = 
(ck + sk ) +
(ck − sk ) ,
2 k∈S
k∈S
Y

Y

ij

ij

k∈Sij (ck −

Q



1
(ck + sk ) −
Podd = 
(ck − sk ) .
2 k∈S
k∈S
Y

Y

ij

ij

Since ck ± sk = cos(ak ∓ bk ), ⟨00|Zi Zj |00⟩ = 1, ⟨00|Zi Zj Xi Xj |00⟩ = 0, ⟨00|Yi Yj |00⟩ = 0,
and ⟨00|Yi Yj (−Xi Xj )|00⟩ = −⟨00|(−iZi )(−iZj )|00⟩ = +1, we obtain (13). For Yi Zj , both
⟨00|Yi Zj |00⟩ = 0 and ⟨00|Yi Zj Xi Xj |00⟩ = 0, so ⟨Yi Zj ⟩U = ⟨Zi Yj ⟩U = 0. Expanding ⃗σi · ⃗σj =
P
β
α
α β
α,β∈{x,y,u} (êi · êj ) σi σj yields (15).
Finally, for part (b), because ak , bk ∈ [0, π2 ], every ck ≥ 0 and sk ≥ 0. We prove by simultaneous
Q
Q
Q
Q
Q
induction on |Sij | that (ck + sk ) + (ck − sk ) ≥ 2 ck and (ck + sk ) ≥ (ck − sk ): the base
case Sij = ∅ is 1 + 1 ≥ 2 and 1 ≥ 1, and for the inductive step with A′ = (c + s)A, B ′ = (c − s)B,
P ′ = cP :
A′ +B ′ = c(A+B)+s(A−B) ≥ 2cP +0 = 2P ′ ,

A′ −B ′ = c(A−B)+s(A+B) ≥ 0+2sP ≥ 0.
6


Multiplying by Cinon Cjnon ≥ 0 yields ⟨Zi Zj ⟩U ≥ Ci\j Cj\i and ⟨Yi Yj ⟩U ≥ 0. Moreover, ⟨Zi Zj ⟩U +
⟨Yi Yj ⟩U = Aij ≤ 1 (every cosine factor lies in [−1, 1]), whence ⟨Yi Yj ⟩U ≤ 1 − ⟨Zi Zj ⟩U ≤
1 − Ci\j Cj\i .
Remark 2.3 (Exponential-Cosine Collapse
√and Exact Factorization). Under the exponentialcosine law (6) (cos 2θe = e−λze , sin 2θe = 1 − e−2λze ) and star monogamy (2), every vertex
product collapses without even needing a convexity inequality:


e−λzik = exp−λ

Y

Ci\j =

k∈N (i)\{j}



zik  ≥ e−λ(1−zij ) ,

X

(17)

k∈N (i)\{j}

and hence ⟨Ziloc Zjloc ⟩U ≥ e−2λ(1−zij ) and 0 ≤ ⟨Yiloc Yjloc ⟩U ≤ 1 − e−2λ(1−zij ) universally on every
graph. Because θe depends solely on the SDP values {ze } and is completely independent of the
Gaussian matrix Grand , taking EGrand [·] in (15) factorizes every product term exactly!

3

Antipodal Spherical Frames and Exact Mehler–Hermite Positivity

For any pair of SDP unit vectors vi , vj ∈ S N −1 with vi · vj = s, O(N )-invariance of the i.i.d.
√
d
Gaussian matrix Grand implies (gi , gj ) = (g1 , sg1 + 1 − s2 g2 ) for independent g1 , g2 ∼ N (0, I3 ).
Define the three fundamental oblate spherical correlation functions
(κ)

F0 (s) := E[−û1 · û2 ],

(κ)

Fθ (s) := E[êθ (û1 ) · êθ (û2 )],

Fϕ (s) := E[êϕ (û1 ) · êϕ (û2 )]. (18)

Theorem 3.1 (Antipodal Conjugation, Exact Hypergeometric Fϕ , and Mehler–Hermite Positivity). For every κ ∈ (0, 1], ψ ∈ [0, π2 ], and s ∈ [−1, 1]:
(a) Antipodal Parity and Reflection Cancellation: Pointwise away from the poles, êθ (−û) =
+êθ (û) and êϕ (−û) = −êϕ (û), so at ψ = π4 every antipodal pair satisfies x̂(−û) = −ŷ(û) and
ŷ(−û) = −x̂(û). By reflection invariance (g1y , g2y ) 7→ (−g1y , −g2y ), both cross-terms vanish,
E[êθ (û1 ) · êϕ (û2 )] = E[êϕ (û1 ) · êθ (û2 )] = 0, and therefore

1
(κ)
sin(2ψ) Fθ (s) − Fϕ (s) ,
2
(κ)
E[−ŷ1 · ŷ2 ] = − sin2 ψ Fθ (s) − cos2 ψ Fϕ (s).

E[−ŷ1 · x̂2 ] = E[−x̂1 · ŷ2 ] =

(19)
(20)

2 +
(b) Exact Closed Form of Fϕ (s) (Independent of κ): Since êϕ (ûi ) = (−giy , gix , 0)/(gix
2
1/2
giy )
depends only on the horizontal 2D Gaussian projection,

Fϕ (s) = M2 (s) =

∞


π
π X
((1/2)m )2 2m+1
s 2 F1 12 , 12 ; 2; s2 =
s
.
4
4 m=0 m! (m + 1)!

(21)

(c) Mehler–Hermite Non-Negativity and Parseval Tail: Expanding the vector fields
g 7→ û(κ)√
(g) (odd in g) and g 7→ êθ (û(κ) (g)) (even in g) in the orthonormal 3D Hermite basis
{Hα (g)/ α!}α∈Z3 yields convergent power series with strictly non-negative coefficients:
≥0

∞
X
(κ)
(0)
F0 (s) =
c2m+1 (κ) (−s)2m+1 ,
m=0
∞
X
(ϕ)
−Fϕ (s) =
c2m+1 (−s)2m+1 ,
m=0

7

∞
X
(κ)
(θ)
Fθ (s) =
c2m (κ) s2m ,
m=0

(22)


(0)

(θ)

(ϕ)

where every ck (κ), ck (κ), ck ≥ 0 and Parseval’s identity gives exact unit total mass
∞
X
(0)

∞
X
(θ)

∞
X
(ϕ)

m=0

m=0

m=0

c2m+1 (κ) =

c2m (κ) =

c2m+1 = 1.

(23)

Consequently, for any truncation order K and any x = −s ∈ [0, 1], every truncated partial
P
sum is an exact lower bound, and adding (1 − k≤K ck )xKnext is an exact upper bound.
(d) Exact Cylindrical-Wallis Representation: In cylindrical-spherical coordinates g =
(R sin θ cos α, R sin θ sin α, R cos θ), the only nonzero azimuthal harmonics are m ∈ {0, ±1}.
(0)
(θ)
Every squared projection coefficient ck (κ) and ck (κ) factors cleanly into exact Gamma
radial moments and 1D angular integrals
Z π/2

2

J(a, b; η ) :=
0

∞ 2r
X
sina θ cosb θ
r
p
dθ
=
η 2r W (a, b + 2r),
r
4
1 − η 2 cos2 θ
r=0


η 2 = 1 − κ2 ,

R π/2

where W (a, b) = 0 sina θ cosb θ dθ is an exact Wallis rational (or rational multiple of π).
(0)
(θ)
For κ = 1 (η = 0), every ck (1) and ck (1) is an exact closed-form rational multiple of π −1
2
(0)
(θ)
8
9
or π 2 (e.g., c1 (1) = 3π
and c0 (1) = π16 ). For κ = 45 , η = 35 (η 2 = 25
) gives rapid geometric
r
convergence 0.36 .
Proof. Parts (a) and (b) follow directly from (8)–(9) and the classical 2D Gaussian angular
2
3
3
correlation formula [12]. For part (c), Mehler’s
√ formula states that for any V ∈ L (R , γ3 ; R )
with Hermite coefficients V̂α = E[V (g)Hα (g)]/ α!,
E[V (g1 ) · V (g2 )] =

∞
X




X

∥V̂α ∥22  sk ,


k=0

|α|=k

so every Taylor coefficient ck = |α|=k ∥V̂α ∥22 ≥ 0, parity forces odd/even vanishing, and Parseval’s
P
2
identity gives ∞
k=0 ck = E[∥V (g)∥2 ] = 1 since ∥û∥ = ∥êθ ∥ = ∥êϕ ∥ = 1 a.s. For part (d), write
g = (ρ cos α, ρ sin α, z) = (R sin θ cos α, R sin θ sin α, R cos θ) with R ≥ 0, θ ∈ [0, π], α ∈ [0, 2π).
The standard 3D Gaussian space L2 (R3 , γ3 ) admits the orthonormal Laguerre–Fourier ⊗ Hermite
basis
s
!


ρ |m| (|m|) ρ2
p!
Hen (z)
√
Φp,m,nz (ρ, α, z) =
Lp
eimα √ z
,
(p + |m|)!
2
nz !
2
P

(a)

 j

u
indexed by p, nz ∈ Z≥0 and m ∈ Z, where Lp (u) = pj=0 (−1)j p+a
p−j j! and Henz (z) is the
probabilist’s Hermite polynomial of degree nz . Each Φp,m,nz is a polynomial of exact total degree
P
k = 2p+|m|+nz , so ck (V ) = 2p+|m|+nz =k ∥E[V (g) Φp,m,nz (g)]∥22 . In spherical coordinates, û(κ) =
D(θ)−1 (sin θ cosp
α, sin θ sin α, κ cos θ) and êθ (û(κ) ) = D(θ)−1 (κ cos θ cos α, κ cos θ sin α, − sin θ),
where D(θ) = 1 − η 2 cos2 θ (η 2 = 1 − κ2 ). By orthogonality of {eimα }m∈Z on [0, 2π), the
z-components couple exclusively to m = 0, while the (x, y)-components (cos α = 12 (eiα + e−iα ),
1 iα
sin α = 2i
(e − e−iα )) couple exclusively to m = ±1; the squared norms of the x and y projections
at m = +1 and m = −1 sum with exact total azimuthal weight 2( 41 + 14 ) = 1.
Moreover, both û(κ) and êθ (û(κ) ) are 0-homogeneous in R. For each (p, m, nz ) with m ∈
(m)
{0, 1}, expanding Lp ( 12 R2 sin2 θ)Henz (R cos θ) into monomials R2j+m+dz sin2j+m θ cosdz θ yields
products whose R-exponent
q d = 2j + m + dz has constant parity d ≡ k (mod 2). Under the

P

2

Gaussian radial measure π2 R2 e−R /2 dR on [0, ∞) (paired with the even-hemisphere angular
measure sin θ dθ on [0, π2 ], which vanishes when the cos θ-parity mismatches and doubles the [0, π2 ]
integral when it matches), each radial integral evaluates exactly to
Z ∞r

IR (d) :=
0



(d + 1)!!
2 2+d −R2 /2
R e
dR = q 2 (d+1)/2

π
π 2

8

(d even),
d+1
2


!

(d odd).


0.620657

36

0.619714

34

0.618771

32

0.617829

30

0.616886

28

0.615943

26

(b) Exact Monotone Mehler–Hermite Profiles

0.621600

Oblate ( 45 , arctan 28
45 ): 0.62157
Isotropic (1, arctan 60
91 ): 0.62126

0.615000

2.00

Mehler–Hermite expectation

(a) Standalone (κ, ψ) Optimization Landscape

Max standalone ratio max
min
Rlb(s)
s
λ

Tangent-frame rotation ψ (degrees)

38

(4/5)(s) − F (s) (oblate gain)

Fθ

ϕ

(1)(s) − F (s) (isotropic gain)

1.75

Fθ

1.50

F0

ϕ

(4/5)(s) (even harmonics)

Fθ

(4/5)(s) = [−u ̂ ⋅ u ̂ ]
1 2
−Fϕ(s) = −M2(s)

1.25
1.00
0.75
0.50
0.25
0.00

0.4 0.5 0.6 0.7 0.8 0.9 1.0 1.1

0.0

Oblateness parameter κ

0.2

0.4

0.6

0.8

Antiferromagnetic correlation x = −s ∈ [0, 1]

1.0

Figure 2: (a) Exact deterministic optimization landscape maxλ mins Rlb (s) over (κ, ψ), highlighting the exact Pythagorean oblate optimum ( 45 , arctan 28
45 ) (0.62157) and isotropic opti60
mum (1, arctan 91 ) (0.62126). (b) Exact monotone Mehler–Hermite correlation profiles on
(κ)

x = −s ∈ [0, 1], showing the substantial oblate boost in Fθ (s) − Fϕ (s).
p

Because d ≡ k (mod 2) across every monomial of a fixed basis element, the factor 2/π (for
odd k) factors outside the sum and squares cleanly to 2/π in |E[·]|2 , while the basis normalization squares to the exact rational (2m (p + 1)m nz !)−1 . Over θ ∈ [0, π2 ], the remainR π/2

b θ (1 − η 2 cos2 θ)−1/2 dθ. Expanding (1 −
ing angular integral is J(a, b; η 2 ) = 0 sina θ cos
P∞
2r −r
2
2
2r
2r
−1/2
η cos θ)
= r=0 wr η cos θ with wr = r 4 > 0, every term is non-negative and in-

R π/2

π when a, b are
sina θ cosb+2r θ dθ, which equals (a−1)!!(b+2r−1)!!
0
2(a+b+2r)!!
both even, ((a−1)/2)!((b+2r−1)/2)!
when both are odd, and (a−1)!!(b+2r−1)!!
when a + b is odd. Since
2((a+b+2r)/2)!
(a+b+2r)!!
2r
2R
wr+1 < wr and cos θ ≤ cos θ for all r ≥ R, the truncation error is strictly bounded by
tegrates to W (a, b + 2r) =

0 ≤ J(a, b; η 2 ) −

R−1
X

wr η 2r W (a, b + 2r) ≤

r=0

wR η 2R
W (a, b + 2R).
1 − η2

Remark 3.2 (Why Oblate Rounding κ < 1 Beats Isotropic Rounding κ = 1). As κ decreases
from 1 toward 0, the rounded Bloch vectors concentrate closer to the equator, aligning êθ (ûi )
(κ)
(θ)
more tightly with −êz and boosting the even-harmonic correlation Fθ (s) (at s = 0, c0 rises
2
7
from π16 ≈ 0.61685 at κ = 1 to 0.68338 at κ = 45 , 0.72050 at κ = 10
, and 1 at κ = 0), while
(κ)

Fϕ (s) = M2 (s) is completely invariant in κ and F0 (s) decreases only quadratically in 1 − κ.
Figure 2 maps the resulting (κ, ψ) optimization landscape and exact Mehler–Hermite curves
(independently cross-checked to 5 × 10−16 via the Schwinger–Elliptic 2D representation).

4

Zero-Float Exact-Q Certification Across the Entire Continuum
s ∈ [−1, 1]

Combining Theorem 2.2, (17), and Theorem 3.1 yields an explicit, graph-independent lower
bound on the expected edge energy E[⟨Ψ|hij |Ψ⟩] solely in terms of s = sij ∈ [−1, 1]. Let
z(s) = max(0, (−1 − 3s)/2) and U (s) = λ(1 − z(s)).
Lemma 4.1 (Universal Edgewise Lower Bound Across All s ∈ [−1, 1]). For every edge e = (i, j)
with SDP correlation s = sij ∈ [−1, 1]:
(i) Case s ≥ 13 : The SDP value 1−3s
2 ≤ 0, whereas ⟨Ψ|he |Ψ⟩ ≥ 0 pointwise since he ⪰ 0. Thus
1−3s
E[⟨Ψ|he |Ψ⟩] ≥ α 2 holds automatically for every α > 0.
9


(κ)

(κ)

(ii) Case s ∈ [−1, 0] (Regions I and II): Since F0 (s) ≥ 0, Fθ (s) − Fϕ (s) ≥ 0, ⟨Zi Zj ⟩U ≥
e−2U (s) , and 0 ≤ ⟨Yi Yj ⟩U ≤ 1 − e−2U (s) ,
E[⟨Ψ|he |Ψ⟩] ≥


1
(κ)
1 + e−2U (s) F0 (s) + min 0, E[−ŷ1 · ŷ2 ] 1 − e−2U (s)
2
q

+

(κ)


1 − e−2λz(s) e−U (s) sin(2ψ) Fθ (s) − Fϕ (s) .

(24)

(κ)

(iii) Case s ∈ (0, 31 ) (Region III): Here z(s) = 0, F0 (s) < 0, ⟨Zi Zj ⟩U ≤ 1, and both
(κ)

(κ)

Fθ (s), Fϕ (s) ≥ 0 so − sin2 ψ Fθ (s) − cos2 ψ Fϕ (s) ≤ 0. Hence the worst-case expectation
satisfies
E[⟨Ψ|he |Ψ⟩] ≥


1
(κ)
(κ)
1 + F0 (s) + 1 − e−2λ · min 0, − sin2 ψ Fθ (s) − cos2 ψ Fϕ (s) . (25)
2

For triangle-free graphs, the ⟨Yi Yj ⟩U term vanishes identically in both (24) and (25).
Proof. Immediate from (15), (16), (17), and (19)–(20), noting that in (24) a positive coefficient
multiplying ⟨Zi Zj ⟩U ∈ [e−2U , 1] is minimized at e−2U , whereas in (25) a negative coefficient
(κ)
F0 (s) < 0 is minimized at 1.

4.1

Monotone Exact-Q Interval Certification Without Derivatives
(κ)

Because every coefficient in (22) is non-negative, on x = −s ∈ [0, 1] all three functions F0 (−x),
(κ)
Fθ (−x), and −Fϕ (−x) are strictly increasing, while z(−x) = max(0, 3x−1
2 ) is non-decreasing and
U (−x) = λ(1 − z(−x)) is non-increasing (hence maximized at the left endpoint xL ). Therefore, on
any closed rational subinterval [xL , xR ] ⊆ [ 13 , 1] (Region I, with zL = 3xL2−1 and Uhi = λ(1 − zL )),
every factor in (24) is bounded rigorously from its exact monotone endpoint:
(κ)

e−2U (−x) ≥ e−2Uhi lo ,


F0 (−x) ≥ F0,lo (xL ),
1 − e−2U (−x) ≤ 1 − e−2Uhi lo ,


q

1 − e−2λz(−x) ≥

e−U (−x) ≥ e−Uhi lo ,
1 + 3xR
SDP(−x) ≤
,
2


q

1 − (e−2λzL )hi ,
lo

together with the tangent-frame lower bounds
E[−ŷ1 · ŷ2 ] ≥ − sin2 ψ Fθ,hi (xR ) + cos2 ψ (−Fϕ )lo (xL ) =: ylb ,
(κ)

Fθ (−x) − Fϕ (−x) ≥ Fθ,lo (xL ) + (−Fϕ )lo (xL ).
Note in particular that when ylb < 0, it multiplies the upper bound 1 − (e−2Uhi )lo evaluated at the
left endpoint xL (whereas ylb ≥ 0 contributes 0 since ⟨Yi Yj ⟩U ≥ 0). Denoting the resulting rational
energy lower bound by Elb (xL , xR ), the verifier confirms Elb (xL , xR ) > 0 on every subinterval
R
R
(automatically true since Elb ≥ α · 1+3x
> 0), validating division by SDP(−xR ) = 1+3x
> 0.
2
2
1
Region II (x ∈ [0, 3 ], z = 0, U = λ) uses the same left/right endpoint rules with Uhi = λ and
L
zero Y X term; Region III (s ∈ [0, 13 ], z = 0) certifies Elb (sL , sR ) ≥ α · 1−3s
directly using
2
(κ)

F0 (s) ≥ −F0,hi (sR ) and − sin2 ψFθ,hi (sR ) − cos2 ψFϕ,hi (sR ). All exponentials use alternating
2 ≤ y ≤ r2 .
Taylor series bounds and all square roots use exact integer-square-root brackets rlo
hi
Proof of Theorems 1.1 and 1.2. Using exact rational Machin series for π (bracket width < 7.1 ×
10−37 ), truncation order Kmax = 26, and Wallis binomial order RWallis = 36, our AST-audited
zero-float verifier (python/verify_zero_float.py) recomputes all Mehler–Hermite intervals
from scratch (leading certified values tabulated in Table 2) and certifies exact gap-free adaptive
rational tilings of Regions I, II, and III summarized in Table 3. Together with Lemma 4.1(i) for
s ∈ [ 13 , 1], this proves the edgewise inequality across all s ∈ [−1, 1]. Multiplying by we ≥ 0 and
summing over e ∈ E proves both theorems.

10


Table 2: Certified leading Mehler–Hermite series coefficients (8-digit truncation of exact-Q lower
bounds; interval widths < 2 × 10−14 ) and Kmax = 26 Parseval sums for all three regimes. Note
2
(0)
(θ)
(ϕ)
8
c1 (1) = 3π
, c0 (1) = π16 , and c1 = π4 .
k = 0/1

k = 2/3

k = 4/5

k = 6/7

k = 8/9

k = 10/11

P

0.84673589
0.68338219
0.84882636
0.61685028
0.84377527
0.72049557
0.78539816

0.08562293
0.15914855
0.08488264
0.20240400
0.08664865
0.13559143
0.09817477

0.02769345
0.05335011
0.02728370
0.06460663
0.02827042
0.04694815
0.03681554

0.01287213
0.02666756
0.01263134
0.03130149
0.01321447
0.02395963
0.01917476

0.00718726
0.01595834
0.00703336
0.01832688
0.00740757
0.01454925
0.01174454

0.00448732
0.01060034
0.00438233
0.01197791
0.00463841
0.00977081
0.00792756

0.99492722
0.97898595
0.99509126
0.97820175
0.99468500
0.97944839
0.98095761

Series
(0)
codd ( 45 )
(θ)
ceven ( 54 )
(0)
codd (1)
(θ)
ceven (1)
(0)
7
)
codd ( 10
(θ)
7
ceven ( 10
)
(ϕ)
codd (all κ)

k≤26

ck

Table 3: Zero-float exact-Q certification summary across the entire continuum s ∈ [−1, 31 ]
(Kmax = 26, RWallis = 36, Machin π width 7.06 × 10−37 , AST_AUDIT = (0, 0, 0)). “Rlb Inf.”
denotes inf s Rlb (s) of the edgewise lower-bound curve.

5

Regime

κ

(sin ψ, cos ψ)

λ

Certified α ∈ Q

Rlb Inf.

General Oblate
General Isotropic
Tri.-Free Oblate

4
5

45
( 28
53 , 53 )
60
91
( 109 , 109
)
1
( √2 , √12 )

79
1000
2
25
31
500

15539
25000 = 0.62156
497
800 = 0.62125
7821
12500 = 0.62568

0.62157292
0.62126480
0.62570072

1
7
10

Int. (R1/R2/R3) Worst s
1882/14/1
1288/13/1
274/14/1

−0.6701
−0.6943
−0.6807

Structural Obstructions for 2-Qubit Matching Envelopes

To clarify why our depth-1 commuting circuit breaks out of the 0.614–0.615 matching plateau,
we establish two sharp obstructions for the 2-qubit matching + 3D Gaussian rounding paradigm.
Theorem 5.1 (Unequal-Norm 2-Qubit Singlet Closed Forms and Purity-Mismatch Kink). For
Bloch lengths r1 , r2 ∈ [0, 1] and unit vectors û1 , û2 ∈ S 2 with û1 · û2 = t, let
o

n

E ∗ (r1 , r2 , t) := max Tr(h12 ρ) : ρ ⪰ 0, Tr(ρ) = 1, ρ1 = I+r12û1 ·⃗σ , ρ2 = I+r22û2 ·⃗σ .
Then:
(a) For antiparallel Bloch vectors (t = −1), with r− = min(r1 , r2 ) and r+ = max(r1 , r2 ),
|r1 − r2 | q
E (r1 , r2 , −1) = 1 −
+ (1 + r− )(1 − r+ ).
2
∗

(26)

√
(b) When one marginal is maximally mixed (r1 = 0, any t ∈ [−1, 1]), E ∗ (0, r, t) = 1 − 2r + 1 − r.
Proof. Rotate coordinates so û1 = +êz and û2 = −êz , and assume without loss of generality
r1 ≤ r2 . Because h12 = 2|ψ − ⟩⟨ψ − | is invariant under eiϕ(Z1 +Z2 ) , averaging ρ over U (1) rotations
around êz preserves both marginals and Tr(h12 ρ), reducing ρ to a block-diagonal X-state with
diagonal (p00 , p01 , p10 , p11 ) and a single off-diagonal entry w = ⟨01|ρ|10⟩ ∈ R satisfying |w| ≤
√
p01 p10 and Tr(h12 ρ) = p01 + p10 − 2w. The marginal constraints p00 + p01 − p10 − p11 = r1 ,
P
1−r2
1
p00 − p01 + p10 − p11 = −r2 , and
pab = 1 express p01 = 1+r
2 − p00 , p10 =
2 − p00 , and
√
r2 −r1
p11 = 2 + p00 . Since p00 ≥ 0 decreases p01 , p10 , and p01 p10 monotonically, the maximum is
√
1
uniquely achieved at p00 = 0, p11 = r2 −r
≥ 0, and w = − p01 p10 , yielding
2
1 + r1 1 − r2
E (r1 , r2 , −1) =
+
+2
2
2
∗

r

1 + r1 1 − r2
r2 − r1 q
·
= 1−
+ (1 + r1 )(1 − r2 ).
2
2
2

Part (b) follows identically by rotating û2 = −êz since ρ1 = I/2 is SU (2)-invariant.
11


1.8
1.6
1.4
1.2
1.0

= 0.50 (kink at r2 = 0.50)
= 0.75 (kink at r2 = 0.75)
r1 = 0.95 (kink at r2 = 0.95)
r1
r1

0.8
0.0

0.2

0.4

0.6

0.8

Second qubit Bloch radius r2 ∈ [0, 1]

1.0

Per-edge entanglement gain over product state

Max 2-qubit energy E * (r1, r2, − 1)

(a) Exact Purity-Mismatch Kink − 12 |r1 − r2|

s = −0.42 (z = 0.13):
(b) Ω(√ ze ) vs.
O(z≈
Scaling
Separation
e )2.6
Circuit
× matching
gain!

0.14

Depth-1 circuit gain ∝ √ 1 − e−2λz = Θ(√ z )
999 )
Matching gain ∝ d ⋅ z = O(z) (c = 1049

0.12
0.10
0.08
0.06
0.04
0.02
0.00
0.0

0.1

0.2

0.3

0.4

0.5

Star-monogamy budget ze = max(0, (−1 − 3se)/2)

Figure 3: (a) Exact unequal-norm 2-qubit singlet energy E ∗ (r1 , r2 , −1) showing the sharp firstorder purity-mismatch V-kink − 21 |r1 − r2 | at r1 = r2 , which penalizes variable radial Bloch
rounding r(∥gi ∥). (b) Scaling separation right above s = − 31 : our depth-1 commuting circuit
√
delivers Θ( ze ) entanglement gain vs. O(ze ) for matchings (2.6× larger at s = −0.42, z = 0.13).
The sharp first-order V-kink − 12 |r1 − r2 | in (26) (Figure 3(a)) explains why variable radial
profiles r(∥gi ∥) strictly degrade matching-based rounding: whenever r(∥gi ∥) ̸= r(∥gj ∥), the
linear purity-mismatch penalty overwhelms the quadratic product-state benefit. Numerically,
discretizing the exact 1D Gaussian angular density ps (t) via 80-node mapped Gauss–Legendre
quadrature and solving the minimax linear program over 202 equal-norm matching radii c ∈ [0, 1]
indicates that a two-point mixture (c = 0 and c ≈ 0.95234) already saturates the equal-norm
matching convex hull at ≈ 0.61481 (d = 1) and ≈ 0.61185 (d = 14
contrast, our depth-1
15 ). By √
√
commuting circuit replaces the linear O(ze ) matching gain with sin(2θe ) = 1 − e−2λze = Θ( ze )
(Figure 3(b)), generating roughly 2.6× more entanglement gain at s = −0.42 while requiring zero
matching rounding.

6

Formal Verification in Lean 4.36.0 and Zero-Float Audit

To eliminate any possibility of sign errors, floating-point drift, or unverified algebraic steps, we
provide two independent verification artifacts in the accompanying MIT-licensed repository:
1. Pure Init-Only Lean 4.36.0 Library (QmcC50Commuting.lean): Compiles cleanly under
-DwarningAsError=true with zero external dependencies, 27/27 theorems, 0 sorryAx,
0 Classical.choice, 0 Quot.sound, and 0 Lean.ofReduceBool (12 zero-axiom theorems
and 15 [propext]-only theorems verified by AuditAxioms.lean). It formally proves: (i) the
exact Pythagorean parameters (32 + 42 = 52 , 282 + 452 = 532 , 602 + 912 = 1092 ) and strict
rational dominance of all three certified ratios over BBKL26, ALMPS25, [8], [13], and 58 ;
(ii) universal symbolic antipodal parity and orthogonality of (êθ , êϕ , û) and (x̂, ŷ) for all vectors
in R3 ; (iii) the all-n simultaneous structural induction proving fixed-sign triangle positivity
⟨Zi Zj ⟩U ≥ Ci\j Cj\i , ⟨Yi Yj ⟩U ≥ 0, and ⟨Yi Yj ⟩U ≤ 1 − ⟨Zi Zj ⟩U over arbitrary finite commonneighbor lists; (iv) an exact 24 = 16-dimensional Z[i] lab-basis statevector verification on
K4 (all 6 edges active with distinct Pythagorean angles) confirming exact norm preservation
and all closed-form Pauli formulas (13)–(14); and (v) the exact rational PSD witness for
7 23
Theorem 5.1 at (r1 , r2 ) = ( 25
, 25 ).
2. AST-Audited Zero-Float Exact-Q Python Suite (python/verify_zero_float.py &
tests/): Passes 7/7 pytest checks in 14.8 s with AST_AUDIT = (0, 0, 0) (zero float literals,
zero float() calls, and zero numpy/scipy/sympy imports). It independently recomputes
12


Machin’s π bracket and all Mehler–Hermite Wallis-binomial coefficients to Kmax = 26, verifies
all 3,488 exact rational covering intervals across all three regimes, runs an exact Q[i] 24 dimensional lab-frame K4 statevector check across all 6 edges and all 9 local Pauli expectations
(exact 0/1 residual), and validates three hostile tamper controls (interval deletion, target
inflation, and non-orthonormal frame perturbation).

7

Open Problems

1. Breaking 58 = 0.625 on General Weighted Graphs: Our triangle-free circuit already
reaches 0.62568 > 85 , whereas general weighted graphs reach 0.62156 due to the small
⃗ X (θ)|û⟩
⃗
⟨Yi Yj ⟩U triangle term forcing ψ ≈ 31.89◦ < 45◦ . Can a depth-2 circuit UY (ϕ)U
or a
locally randomized tangent-angle protocol suppress ⟨Yi Yj ⟩U on general graphs to break 58
unconditionally?
2. Higher-Level SDP Monogamy Constraints: Our algorithm uses only the pairwise star
P
inequality j̸=i zij ≤ 1 from Lasserre level 2. Can combining our depth-1 commuting circuit
with level-3 triangle/clique monogamy constraints tighten the worst-case ⟨Yi Yj ⟩U ≤ 1 − e−2U
bound on dense triangles (since sik = sjk = − 23 forces sij ≥ − 19 , forbidding simultaneous
worst-case triangles at sij = − 31 !)?
3. Oblate Commuting Circuits for Quantum XY and Qudit Max-d-Cut: Does the
fixed-sign exponential-cosine commuting circuit + antipodal Pythagorean frame generalize
directly to the Quantum XY model and SU (d) Swap Quantum Max-d-Cut?

References
[1] S. Gharibian and O. Parekh, Almost optimal classical approximation algorithms for a quantum
generalization of Max-Cut, in Proc. APPROX/RANDOM 2019, LIPIcs 145, pp. 31:1–31:17,
2019.
[2] A. Anshu, D. Gosset, and K. Moretz, Beyond product state approximations for a quantum
analogue of Max Cut, in Proc. TQC 2020, LIPIcs 158, pp. 7:1–7:15, 2020 (arXiv:2003.14394).
[3] S. Piddock and A. Montanaro, The complexity of antiferromagnetic interactions and 2D
lattices, Quantum Inf. Comput. 17 (2017), 636–672.
[4] O. Parekh and K. Thompson, Application of the level-2 quantum Lasserre hierarchy in
quantum approximation algorithms, in Proc. ICALP 2021, LIPIcs 198, pp. 102:1–102:20,
2021.
[5] O. Parekh and K. Thompson, An optimal product-state approximation for 2-local quantum
Hamiltonians with positive terms, arXiv:2206.08342, 2022.
[6] R. King, An improved approximation algorithm for Quantum Max-Cut on triangle-free graphs
and general graphs, Quantum 7 (2023), 1180 (arXiv:2209.02589).
[7] E. Lee and O. Parekh, An improved Quantum Max-Cut approximation via maximum matching,
in Proc. ICALP 2024, LIPIcs 297, pp. 105:1–105:11, 2024 (arXiv:2401.03616).
[8] S. Gribling, L. Sinjorgo, and R. Sotirov, Improved approximation ratios for the Quantum
Max-Cut problem on general, triangle-free and bipartite graphs, arXiv:2504.11120, April
2025.
[9] A. Apte, E. Lee, K. Marwaha, O. Parekh, and J. Sud, Improved algorithms for Quantum
MaxCut via partially entangled matchings, arXiv:2504.15276, April 2025.
13


[10] A. Bakshi, A. Basu, P. Kothari, and A. Li, Sharp bounds on the eigenvalues of Kikuchi graphs
and applications to Quantum Max Cut, arXiv:2605.14994, May 2026.
[11] T. Crosta, M. Saubanère, and F. Huber, A 0.651-approximation to Quantum Max Cut via
Rydberg atoms, arXiv:2606.27224, June 2026.
[12] J. Briët, F. M. de Oliveira Filho, and F. Vallentin, The positive semidefinite Grothendieck
problem with rank constraint, in Proc. ICALP 2010, LNCS 6198, pp. 31–42, 2010.
[13] L. Eriksson, Exact two-qubit marginal-preserving extremal states for Quantum Max-Cut,
AIRR Archive ARR-2026-6QPQZ4FN4V94N9WH, December 2026.

14

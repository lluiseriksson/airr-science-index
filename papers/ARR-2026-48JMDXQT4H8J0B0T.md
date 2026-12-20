# Hook-Irrep Graph-Laplacian Duality for Quantum Max-d-Cut: Breaking 2/3 for Qutrits, Universal All-d >= 3 Improvements, and the High-Girth b-Matching Barrier

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-48JMDXQT4H8J0B0T/](https://airr.science/papers/ARR-2026-48JMDXQT4H8J0B0T/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-48JMDXQT4H8J0B0T/ARR-2026-48JMDXQT4H8J0B0T-v1.pdf](https://airr.science/papers/ARR-2026-48JMDXQT4H8J0B0T/ARR-2026-48JMDXQT4H8J0B0T-v1.pdf)
- **AIRR Identifier:** `ARR-2026-48JMDXQT4H8J0B0T` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Representation Theory, Approximation Algorithms, Mathematics
- **Keywords:** Quantum Max-d-Cut, SU(d) Heisenberg model, hook representation, graph Laplacian, Frieze-Jerrum rounding, simple 2-matching, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202648jmdxqt4h8j0b0t.v1](https://n2t.net/ark:/77985/a1arr202648jmdxqt4h8j0b0t.v1)

## How to Cite

> Lluis Eriksson (2026). Hook-Irrep Graph-Laplacian Duality for Quantum Max-d-Cut: Breaking 2/3 for Qutrits, Universal All-d >= 3 Improvements, and the High-Girth b-Matching Barrier. AIRR.SCIENCE, ARR-2026-48JMDXQT4H8J0B0T (v1). https://airr.science/papers/ARR-2026-48JMDXQT4H8J0B0T/

```bibtex
@article{arr_2026_48jmdxqt4h8j0b0t,
  author  = {Lluis Eriksson},
  title   = {{Hook-Irrep Graph-Laplacian Duality for Quantum Max-d-Cut: Breaking 2/3 for Qutrits, Universal All-d >= 3 Improvements, and the High-Girth b-Matching Barrier}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-48JMDXQT4H8J0B0T (v1)},
  url     = {https://airr.science/papers/ARR-2026-48JMDXQT4H8J0B0T/},
}
```

## Abstract

We establish an exact graph-Laplacian duality for the hook irreducible representation S^{(2,1^{d-1})} of the SU(d)-Heisenberg antiferromagnet (Quantum Max-d-Cut), H^(d)(G) = sum_e w_e (I - SWAP_e)/2, breaking the 2/3 barrier for qutrits (d=3), improving all standing approximation ratios for every d >= 3, and explaining the large-d barrier for O(d)-size block packings. First, for every d >= 2 and every centered unit vector x in R^{d+1}, we construct explicit pure states |Phi_a(x)> = sqrt(d/(d+1)) sum_k (-1)^k x_k |a>_k tensor |det>_{[d+1]\k} whose uniform mixture rho_x has exact maximally mixed single-qudit marginals I_d/d and exact pairwise energy 1 - (1/2)(x_i - x_j)^2, proving H^(d)(H)|_{S^{(2,1^{d-1})}} = |E(H)| I_d - (1/2) L(H)|_{1^perp} and the exact chord-safety diameter criterion diam(X)^2 <= (d+1)/d. Second, combining regular (d+1)-gon hook cycles, a clamped 1D hook path on P_4, and the (2,2,1)-irrep C_5 state with simple 2-matchings yields zero-SDP combinatorial algorithms attaining exact alpha_3 >= 2/3 (0.666667, up from 17/27) and alpha_d >= ((d-1)(d^2-d+1)(d+2)+2d^2(d+1))/(2d(d^2-d+1)(d+2)) for all d >= 4 (exact gain +2/((d^2-d+1)(d+2)), e.g. 197/312 = 0.631410 at d=4 and 148/245 = 0.604082 at d=5). Third, deriving an exact Plackett-Sheppard closed-form formula for the Frieze-Jerrum 3-coloring cut probability P_FJ(3, gamma) in terms of arcsin(gamma) and arcsin(gamma/2), we pair this with Frieze-Jerrum rounding on the star-monogamy-constrained Level-1 SDP to prove purely analytically (zero numerical quadrature) alpha_3^{hybrid} >= 671/1000 = 0.671 > 2/3 (numerical optimum 0.67160). Finally, using Littlewood-Richardson dominance and Schur-convexity, we prove the exact bipartite spectrum lambda_max(H^(d)(K_{d,d})) = 3d^2/4 (d even) and (3d^2-3)/4 (d odd), and note an exact high-girth b-matching edge-counting cancellation for O(d)-block packings. All scalar, dominance, chord-safety, cycle-decomposition, and hybrid-ratio inequalities are kernel-verified in standalone Init-only Lean 4.36.0 (29 audited theorems, 0 sorry, 0 native_decide).

## Full Text

AIRR.SCIENCE · ARR-2026-48JMDXQT4H8J0B0T v1 [Quantum Information] 10 Dec 2026

Hook-Irrep Graph-Laplacian Duality for Quantum
Max-d-Cut:
Breaking 2/3 for Qutrits, Universal All-d ≥ 3 Improvements,
and the High-Girth b-Matching Barrier
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 10, 2026

·

AIRR ID: ARR-2026-48JMDXQT4H8J0B0T

Abstract
We construct explicit chord-safe SU (d)-invariant block states on (Cd )⊗(d+1) via a graphd−1
Laplacian duality for the hook irreducible representation S (2,1 ) of the SU (d)-Heisenberg
P
(d)
(d)
antiferromagnet (Quantum Max-d-Cut), H (d) (G) = e∈E we he with he = 12 (Id2 − SWAPe ) =
PΛ2 (Cd ) and we ≥ 0, breaking the 2/3 barrier for qutrits (d = 3), improving all standing
approximation ratios for every local dimension d ≥ 3, and establishing exact bipartite spectral and
high-girth edge-counting barriers. First, for every d ≥ 2 and every centered
unit vector x ∈ Rd+1
q
P
Pd
d
k
( k xk = 0, ∥x∥2 = 1), we define explicit pure states |Φa (x)⟩ :=
k=0 (−1) xk |a⟩k ⊗
d+1
P
d−1
|det⟩[d+1]\{k} ∈ (Cd )⊗(d+1) whose uniform mixture ρx = d−1 a=0 |Φa (x)⟩⟨Φa (x)| has exact
(d)

maximally mixed single-qudit marginals Id /d and exact pairwise energy Tr(hij ρx ) = 1 −
1
2
(d)
(H) S (2,1d−1 ) = |E(H)| Id − 12 L(H) 1⊥ for every graph H on d + 1
2 (xi − xj ) . Thus H
vertices, and any centered unit-variance embedding X ⊂ Rr defines a chord-safe SU (d)-invariant
block state if and only if diam(X)2 ≤ (d + 1)/d. Second, giving a completely self-contained
derivation of Jucys–Murphy star monogamy and Edmonds–Johnson simple 2-matching blossom
scalings s∗2 (3) = 8/9 and s∗2 (d) = 2d/(d2 − d + 1) (d ≥ 4), we combine regular (d + 1)-gon
hook cycles, a clamped 1D hook path on P4 , and the (2, 2, 1)-irrep C5 state to obtain zeroSDP combinatorial algorithms attaining exact α3 ≥ 2/3 ≈ 0.666667 (with S = W endpoint
2
−d+1)(d+2)+2d2 (d+1)
19/27 ≈ 0.703704) and αd ≥ (d−1)(d2d(d
for all d ≥ 4 (197/312 ≈ 0.631410 at
2 −d+1)(d+2)
d = 4, 148/245 ≈ 0.604082 at d = 5). Third, deriving an exact closed-form Plackett–Sheppard
formula for the Frieze–Jerrum 3-coloring cut probability PFJ (3, γ) in terms of arcsin γ and
arcsin(γ/2), we pair the zero-SDP hook-Laplacian algorithm with Frieze–Jerrum rounding on
the star-monogamy-constrained Gell-Mann level-1 SDP to prove purely analytically (with zero
numerical quadrature) α3hybrid ≥ 671/1000 = 0.671 > 2/3 (numerical optimum 0.67160). Finally,
using Littlewood–Richardson dominance and Schur-convexity of content sums, we prove the exact
bipartite spectrum λmax (H (d) (Kd,d )) = 3d2 /4 (d even) and (3d2 − 3)/4 (d odd), and note an
exact high-girth b-matching edge-counting cancellation for O(d)-size block-packing schemes. All
scalar, dominance, chord-safety, cycle-decomposition, and hybrid-ratio inequalities are kernelverified in standalone Init-only Lean 4.36.0 (29 audited theorems, 0 sorry, 0 native decide),
while the Hilbert-space and representation-theoretic derivations reside in the analytic proofs and
full-Hilbert-space Python tests.

1

Introduction

P
For an edge-weighted simple graph G = (V, E, w) (we ≥ 0, W := e∈E we > 0) and local Hilbertspace dimension d ≥ 2, the Quantum Max-d-Cut (or SU (d)-Heisenberg antiferromagnet) Hamiltonian
on (Cd )⊗n (n = |V |) is
X
I 2 − SWAPij
(d)
H (d) (G) =
we h(d)
hij := d
= PΛ2 (Cd ) ,
(1)
e ,
2
e=(i,j)∈E

1


with optimum OPT(G) := λmax (H (d) (G)). Following the semidefinite rounding framework of Carlson,
Jorquera, Kolla, Kordonowy, and Wayland [1] (0.372996 at d = 3, 0.388478 at d = 4, and 1−1/d
+ 2d13
2
asymptotically), subsequent studies established monogamy bounds for general qudit Hamiltonians
[6] and noncommutative polynomial swap-algebra relaxations [7] without raising the worst-case
Quantum Max-d-Cut approximation ratios above [1]. Our prior working paper [4] broke the 1/2
barrier for every d ≥ 3 using simple 2-matchings paired with totally antisymmetric Slater blocks
3 −1
σΛk (Cd ) (2 ≤ k ≤ d), obtaining α3 ≥ 17/27 ≈ 0.629630 and αd ≥ 2d(dd2 −d+1)
for d ≥ 4. Because Slater
blocks have size at most d, partitioning a (d + 1)-cycle Cd+1 into Slater blocks required deleting two
edges and capped the cycle surplus at η(d) = d−1
d+1 .
To keep the present manuscript completely self-contained (relying only on published classical
theorems [3, 5, 8]), we include complete self-contained proofs of Jucys–Murphy star monogamy and
the simple 2-matching blossom scalings in Section 3, and make four new contributions:
1. Explicit Hook-Irrep Block Gadgets and Diameter Chord-Safety Criterion (Theorem 2.1): While the identification of the standard representation of SN with the graph Laplacian is classical in the one-magnon and interchange-process literature [2], we lift its sign-twisted
d−1
hook sector S (2,1 ) ∼
= sgn ⊗ Vstd into explicit normalized pure states |Φa (x)⟩ ∈ (Cd )⊗(d+1)
whose mixture ρx has exact single-qudit marginals Id /d, exact pairwise energy 1 − 12 (xi − xj )2 ,
and the exact geometric chord-safety criterion diam(X)2 ≤ (d + 1)/d.
2. Universal Zero-SDP Records and Exact 2/3 for Qutrits (Theorem 3.3): Using
regular (d + 1)-gon hook cycles, a clamped 1D hook path on P4 , and the (2, 2, 1) state on
d
C5 , we raise the weighted cycle surplus to 58 (d = 3) and d+2
(d ≥ 4), proving unconditional
zero-SDP ratios α3 ≥ 2/3 ≈ 0.666667 (with S = W endpoint 19/27 ≈ 0.703704) and
2 −d+1)(d+2)+2d2 (d+1)
2
αd ≥ (d−1)(d2d(d
for all d ≥ 4 (improving [4] by exact + (d2 −d+1)(d+2)
for every
2 −d+1)(d+2)
d ≥ 4).
3. Breaking Strictly Past 2/3 for Quantum Max-3-Cut (Theorem 4.1): Deriving an exact
closed-form Plackett–Sheppard formula for PFJ (3, γ), we pair the zero-SDP hook-Laplacian
algorithm with Frieze–Jerrum 3-coloring on the star-monogamy-constrained Gell-Mann level-1
SDP to prove purely analytically (with zero numerical quadrature) α3hybrid ≥ 671/1000 =
0.671 > 2/3 (numerical optimum 0.67160).
4. Exact Kd,d Spectrum and High-Girth b-Matching Barrier (Theorem 5.1): We
prove λmax (H (d) (Kd,d )) = 3d2 /4 (d even) and (3d2 − 3)/4 (d odd) jointly over all Littlewood–
Richardson triples via conjugate-partition dominance and Schur-convexity, and exhibit an
exact high-girth edge-counting cancellation showing why b-matching O(d)-block packings do
not gain over O(1/d) surplus as d → ∞.

2

Hook-Irrep Graph-Laplacian Duality

P
Let |det⟩S := (d!)−1/2 π∈Sd sgn(π)|π(0), . . . , π(d − 1)⟩S ∈ Λd (Cd ) denote the unique normalized
totally antisymmetric Slater determinant on an ordered d-element subset S of sites.
Theorem 2.1 (Explicit Hook-Irrep
Duality). Fix d ≥ 2. For any centered unit
P Graph-Laplacian
P
vector x = (x0 , . . . , xd ) ∈ Rd+1 ( dk=0 xk = 0, dk=0 x2k = 1) and any basis label a ∈ {0, . . . , d − 1},
define the pure state in (Cd )⊗(d+1)
r
d
d X
(−1)k xk |a⟩k ⊗ |det⟩[d+1]\{k} ,
(2)
|Φa (x)⟩ :=
d+1
k=0

where [d + 1] := {0, . . . , d} inherits the natural order on [d + 1] \ {k}, and define the mixed state
d−1

ρx :=

1X
|Φa (x)⟩⟨Φa (x)|.
d
a=0

Then:
2

(3)


1. Exact normalization and inner product: For any centered vectors x, y ∈ 1⊥ ⊂ Rd+1 ,
⟨Φa (x)|Φa (y)⟩ = ⟨x, y⟩; in particular, ∥|Φa (x)⟩∥ = 1 and Tr(ρx ) = 1.
2. Exact transposition action: For every pair 0 ≤ i < j ≤ d, SWAPij |Φa (x)⟩ = −|Φa (Pij x)⟩,
where Pij swaps coordinates xi and xj .
3. Exact pairwise energy and Laplacian duality: For every 0 ≤ i < j ≤ d,
(d)

(d)

⟨Φa (x)|hij |Φa (x)⟩ = Tr hij ρx


1
= 1 − (xi − xj )2 .
2
d−1 )

Consequently, on the hook irreducible representation S (2,1
([d + 1], E(H)) satisfies
H (d) (H)

d−1 )
S (2,1

= |E(H)| Id −

(4)

∼
= sgn ⊗ Vstd , every graph H =

1
L(H) ⊥ ,
2
1

(5)

P
where L(H) = (i,j)∈E(H) (ei − ej )(ei − ej )⊤ is the classical graph Laplacian.
4. Exact single-qudit marginals: Every 1-qudit reduced density matrix of ρx is maximally
mixed: Tr[d+1]\{k} (ρx ) = Id /d for all k ∈ [d + 1].
5. Vector embeddings and chord-safety
unit-variance Euclidean
Pdcriterion: For
Pd any centered
r
2
embedding X = (x0 , . . . , xd ) ⊂ R ( k=0 xk = 0,
1), writing X’s coordik=0 ∥xk ∥2 = P
nate vectors asP
x(t) ∈ 1⊥ (t = 1, . . . , r) with norms pt := ∥x(t) ∥22 ( t pt = 1), the convex
mixture ρX := t:pt >0 pt ρx(t) /√pt has exact single-qudit marginals Id /d and pairwise energy
(d)

(d)

Tr(hij ρX ) = 1 − 12 ∥xi − xj ∥22 . In particular, ρX is chord-safe (Tr(hij ρX ) ≥ d−1
̸ j)
2d for all i =
if and only if
d+1
diam(X)2 := max ∥xi − xj ∥22 ≤
.
(6)
0≤i<j≤d
d
Proof. (1) Every computational basis ket in |Φa (x)⟩ contains label a at exactly two distinct positions
i < j and each label b ∈ {0, . . . , d − 1} \ {a} at one of the remaining d − 1 positions in some
permutation π. In term k = i of (2), label a occupies position j inside [d + 1] \ {i}, which is slot
j − 1, contributing (−1)i xi · (−1)j−1 times the common sign σ(π) of the other d − 1 labels. In
term k = j, label a occupies
slot i of [d + 1] \ {j}, contributing (−1)j xj · (−1)i σ(π). Their sum is
q

d
(−1)i+j σ(π)(xj − xi ) (d+1)
d! . Summing over all (d − 1)! permutations π of the other d − 1 labels

d+1
and all 2 pairs i < j gives

d · (d − 1)! X
(xj − xi )(yj − yi )
(d + 1) d!
0≤i<j≤d
X X 
1 
=
(d + 1)⟨x, y⟩ −
= ⟨x, y⟩
xk
yk
d+1

⟨Φa (x)|Φa (y)⟩ =

k

P

k

P

since k xk = k yk = 0.
(2) Fix 0 ≤ i < j ≤ d. For any k ∈
/ {i, j}, swapping sites i and j acts inside |det⟩[d+1]\{k}
,

multiplying it by −1 while preserving xk = (Pij x)k . For k = i, SWAPij |a⟩i ⊗ |det⟩[d+1]\{i} moves
site j to slot i; aligning the natural orderings of [d + 1] \ {i} and [d + 1] \ {j} requires j − i − 1
adjacent transpositions, giving sign (−1)j−i−1 . Since (−1)i (−1)j−i−1 = −(−1)j , the k = i term
maps to −(−1)j xi |a⟩j ⊗ |det⟩[d+1]\{j} , and symmetrically k = j maps to −(−1)i xj |a⟩i ⊗ |det⟩[d+1]\{i} .
Thus SWAPij |Φa (x)⟩ = −|Φa (Pij x)⟩.
(3) Combining (1) and (2),
(d)

⟨Φa (x)|hij |Φa (x)⟩ =

1 + ⟨x, Pij x⟩
∥x∥2 − ⟨x, Pij x⟩
1
= 1−
= 1 − (xi − xj )2 .
2
2
2
d−1 )

Because span{|Φa (x)⟩ : x ∈ 1⊥ } realizes the d-dimensional irrep S (2,1
over (i, j) ∈ E(H) yields (5).
3

∼
= sgn ⊗ Vstd , summing


⊗(d+1)

P

(4) Every diagonal phase unitary Uθ = diag(eiθ0 , . . . , eiθd−1 ) satisfies Uθ
|Φa (x)⟩ = ei(θa + b θb ) |Φa (x)⟩,
⊗(d+1)
so ρx is invariant under Uθ
, forcing every 1-qudit marginal to be diagonal. Any computationalbasis permutation τ ∈ Sd sends |Φa (x)⟩ 7→ sgn(τ )|Φτ (a) (x)⟩, leaving ρx invariant and forcing all
diagonal entries of each 1-qudit marginal to be equal, hence Id /d.
(d)
(5) Linearity yields Tr(hij ρX ) = 1 − 12 ∥xi − xj ∥22 , and 1 − 21 D2 ≥ d−1
⇐⇒ D2 ≤ d+1
2d
d
(hook chord safety criterion).
Corollary 2.2 (Three Chord-Safe Hook-Laplacian Gadgets). Theorem 2.1 immediately yields three
explicit chord-safe (d + 1)-qudit block states with exact single-qudit marginals Id /d:

2πk
2πk
1. Regular (d+1)-gon Hook Cycle ρhook (Cd+1 ) (all d ≥ 3): Setting xk = (d+1)−1/2 cos d+1
, sin d+1
∈
R2 (k = 0, . . . , d) gives exact pairwise energy

2πr
d + cos d+1

(d)
Tr hk,k+r ρhook (Cd+1 ) =
(7)
d+1
at cyclic distance r. Every cycle edge (r = 1) attains d+cos(2π/(d+1))
, and every chord (r ≥ 2)
d+1
d−1
d−1
satisfies ≥ d+1 > 2d (hook cycle strictly chord safe). For d = 3 (C4 ), every edge
receives 3/4 (surplus η = 5/8) and both chords receive 1/2 > 1/3 √
(hook C4√d3 exact).
√
√ 
2. Clamped 1D Hook Path ρclamp (P4 ) (d = 3): Setting x = −1/ 3, −1/ 6, 1/ 6, 1/ 3 ∈
1⊥ ⊂ R4 (∥x∥2 = 1) gives diam(x)2 = √
4/3 = (d + 1)/d: chord (0, 3) has exact energy 1/3,
3
chords (0, 2) and (1, 3) have energy 4 − 62 ≈ 0.5143 > 1/3, outer path edges (0, 1), (2, 3) have
√

energy 34 + 62 ≈ 0.9857, and middle edge (1, 2) has energy 2/3. The total surplus above baseline
√

1/3 summed over the three edges of P4 is 7+24 2 > 49
P4 d3 clamped 1D).
20 = 2.45 (hook
q
12
3. Equally-Spaced 1D Hook Path (d ≥ 8): Setting xk =
d(d+1)(d+2) (k − d/2) yields
6
12d
energy 1 − d(d+1)(d+2)
on every path edge and diam(x)2 = (d+1)(d+2)
≤ d+1
d for all d ≥ 8
(hook path equally spaced chord safe).

For d = 3, one additional 5-qutrit gadget handles C5 :
Proposition 2.3 (Chord-Safe (2, 2, 1) State on C5 for d = 3). Inside the S5 -isotypic component
(3)
(2,2,1)
V(2,2,1) ⊗ S (2,2,1) ⊂ (C3 )⊗5 (where H (3) (K5 ) = 6I), the D5 -invariant uniform mixture ρC5
over
√

the top eigenspace of H (3) (C5 ) has exact single-qutrit marginals I3 /3, exact energy 6+10 5 ≈ 0.823607
√

√

5
≈ 0.735410 > 58 ), and exact energy 6−10 5 ≈ 0.376393 > 31 on all
on every cycle edge (surplus 8+3
20
five chords.

Proof. In the 5-dimensional Specht module S (2,2,1) ∼
= sgn ⊗ S (3,2) , the content sum is C(2, 2, 1) =
10−(−2)
−2, so H (3) (K5 )|(2,2,1) =
I5 = 6I5 . Let P5 := H (3) (C5 ) and P 5 := H (3) (C 5 ) = 6I5 −
2
P5 on S (2,2,1) . Because the graph automorphism i 7→ 2i (mod 5) swaps C5 with its isomorphic
complement C 5 , the spectrum of P5 is symmetric about 3, and the 5-cycle shift σ = (0 1 2 3 4) has
eigenvalues {1, ζ, ζ 2 , ζ 3 , ζ 4 } (ζ = e2πi/5 ) with multiplicity 1 each (since χ(2,2,1) (σ) = 0). On the
1-dimensional σ = 1 eigenspace, the graph automorphism fixes the line so P5 has eigenvalue 3;
on the two conjugate Fourier pairs {ζ, ζ 4 } and {ζ 2 , ζ 3 } swapped by i 7→ 2i, computing the trace
Tr(P52 ) = 5 Tr(h201 ) + 10 Tr(h01 h12 ) + 10 Tr(h01 h23 ) directly from S5 characters (χ(e) = 5, χ(τ ) = −1,
χ(3-cyc) = −1, χ((2, 2)) = 1) gives Tr(h01 ) = 3, Tr(h01 h12 ) = 5+2−1
= 32 , Tr(h01 h23 ) = 5+2+1
= 2,
4
4
2
so Tr(P5 ) = 15 + 15 + 20 = 50. Writing the two
symmetric
conjugate
eigenvalues
as
3
± δ,
√
2
2
2
2
3 +√2(3 + δ)√+ 2(3 − δ) = 45 + 4δ = 50 gives δ = 5/2
identically. Hence the largest
eigenvalue
is
√
√
√

3 + 25 = 6+2 5 (multiplicity 2), giving edge energy 6+10 5 and chord energy 6−(6+5 5)/2 = 6−10 5 > 13
by D5 -invariance (irrep 221 C5 d3 chord safe and surplus). SU (3)-invariance guarantees singlequtrit marginals I3 /3.

4


3

Self-Contained Preliminaries and Universal Zero-SDP Records

To make all downstream bounds completely self-contained without relying on unrefereed preprints,
we first record the star-monogamy and simple 2-matching polytope lemmas in full.
Lemma 3.1 (Self-Contained Star Monogamy and Simple 2-Matching Scaling). Let ρ∗ be any n-qudit

(d)
state P
on G = (V, E, w) (d ≥ 3), and define edge excesses ye := max 0, 2 Tr(he ρ∗ ) − 1 ∈ [0, 1] and
S := e∈E we ye ∈ [0, W ]. Then:
P
1. Jucys–Murphy star monogamy: For every vertex v ∈ V , e∋v ye ≤ d−1 and Tr(H (d) (G)ρ∗ ) ≤
W +S
2 .
2d
(d ≥ 4), the
2. Simple 2-matching membership: Defining s∗2 (3) := 89 and s∗2 (d) := d2 −d+1
scaled vector s∗2 (d) y lies in the Edmonds–Johnson simple 2-matching polytope Msimple
(G).
2
∗
∗
∗
Consequently, a maximum-weight simple 2-matching H satisfies w(H ) ≥ s2 (d) S.
Pm
1
Proof. (1) For any m-leaf star Sm , H (d) (Sm ) = m
j=1 SWAP0j is the (m+
2 I − 2 Xm+1 where Xm+1 =
1)-th Jucys–Murphy element in C[Sm+1 ]. By Schur–Weyl duality, every irreducible Specht module S λ
occurring in (Cd )⊗(m+1) has at most d rows, and in the Young–Yamanouchi basis Xm+1 acts diagonally
with eigenvalue equal to the content col(□m+1 ) − row(□m+1 ) ≥ 1 − min(m + 1, d) = − min(m, d − 1)
(d)
[8]. Thus λmax (H (d) (Sm )) = m+min(m,d−1)
. Summing over Fv = {e ∋ v : 2 Tr(he ρ∗ ) > 1} (m = |Fv |)
2
P
gives e∋v ye = 2 Tr(H (d) (Sm )ρ∗ ) − m ≤ min(m, d − 1) ≤ d − 1 (jm star excess bound), while
(d)

e
gives Tr(H (d) (G)ρ∗ ) ≤ W 2+S .
Tr(he ρ∗ ) ≤ 1+y
2
P
(2) By Edmonds–Johnson [3], x ∈ [0, 1]E lies in Msimple
(G) iff e∋v xe ≤ 2 for all v and every
2
P
P
blossom pair (U, F ) (U ⊆ V , F ⊆ δ(U ), |F | odd) satisfies E(U ) xe + F xf ≤ |U | + |F |−1
2 . Set
P
P
P
1P
ỹe := (2/(d−1))ye , so e∋v ỹe ≤ 2 and E(U ) ỹ + F ỹ ≤ |U |+ 2 F ỹf . For d = 3 (ỹ = y ∈ [0, 1]E ),
small blossoms (|U | ≤ 2 or |U | = 3, |F | = 1) hold directly at ratio 1 via degree sums and ye ≤ 1;
every remaining odd-|F | blossom has N := 2|U | + |F | ≥ 9, so 89 · N2 ≤ N 2−1 (s2 star d3 blossom).
For d ≥ 4, ỹe ≤ 2/(d − 1): if |F | ≥ 3, |U | + |F |/(d − 1) ≤ |U | + (|F | − 1)/2 holds at ratio 1; if |F | = 1
2
1
≤ |U | holds at ratio 1; if |F | = 1 and |U | ≥ d, multiplying |U | + d−1
and |U | ≤ d − 1, ( |U2 | + 1) d−1

d(d−1)
simple
∗
by dd(d−1)
(G).
2 −d+1 yields at most |U | (s2 star ge4 blossoms). Hence s2 (d) y = d2 −d+1 ỹ ∈ M2

Whenever every connected component (path or cycle) of H ∗ is partitioned into vertex-disjoint
chord-safe blocks with exact single-qudit marginals Id /d capturing an effective surplus fraction at
least ηeff (d) of w(H ∗ ), the tensor-product block state ρblock satisfies
Tr H (d) (G) ρblock


≥

d−1
d+1
W + s∗2 (d) ηeff (d)
S,
2d
2d

(8)

because every crossing edge receives d−1
2d (exact Id /d marginals) and every intra-block chord receives
at least d−1
(chord
safety).
2d
Lemma 3.2 (Derandomized Hook-Laplacian Weighted Cycle Decomposition). For any positively
weighted simple 2-matching H, one can deterministically partition V (H) in O(|V |) time into vertexdisjoint chord-safe blocks (equipped with Slater states σΛk (Cd ) for k ≤ d, hook-Laplacian states of
(2,2,1)

Corollary 2.2, or for d = 3, C5 the state ρC5
at least

of Proposition 2.3) achieving effective surplus fraction

5

d = 3,
 ,
8
ηeff (d) =
(9)

 d , d ≥ 4.
d+2
Proof. Process each connected component independently. On any path Pℓ , deleting the lightest
5
mod-d edge residue class leaves Slater blocks of size ≤ d retaining fraction d−1
d , which exceeds 8
d
at d = 3 and exceeds d+2 for all d ≥ 4. On any cycle Cℓ with ℓ ≤ d, the single Slater block σΛℓ (Cd )
achieves surplus 1. For ℓ ≥ d + 1, write ℓ = qd + r with q ≥ 1 and 0 ≤ r ≤ d − 1:
Case d = 3 (target ηeff (3) = 5/8):
5


 ℓ = 4: ρhook (C4 ) gives surplus√5/8 on every individual edge (hook C4 d3 exact).
(2,2,1)
5
gives surplus 8+3
 ℓ = 5: ρC5
> 5/8 on every individual edge (irrep 221 C5 d3 chord safe and surplus
20
2
5
 ℓ = 3q (q ≥ 2): cyclic averaging of q blocks of P3 retains 2q
3q = 3 > 8 (d3 cycle mod0).
5
 ℓ = 3q + 2 (q ≥ 2): cyclic averaging of q blocks of P3 and one P2 retains 2q+1
3q+2 ≥ 8
(d3 cycle mod2).
 ℓ = 3q + 1 (q ≥ 2): cyclic averaging
of (q − 1) Slater blocks P3 and one clamped 1D Hook
√
2(q−1)+49/20
7+2 2
block ρclamp (P4 ) (total surplus 4 > 49
> 58 (d3 cycle mod1).
20 ) retains at least
3q+1
Choosing the best of the ℓ cyclic shifts deterministically achieves ≥ 58 w(Cℓ ) for every w ≥ 0.

Case d ≥ 4 (target ηeff (d) = d/(d + 2)):
d
 r = 0 (ℓ = qd): q Slater blocks Pd retain d−1
d > d+2 .
d
≥ d+2
 r ≥ 2 (ℓ = qd + r, q ≥ 1): cyclic averaging of q blocks Pd and one Pr retains q(d−1)+(r−1)
qd+r
(d ge4 cycle r ge2).
 ℓ = d + 1: ρhook (Cd+1 ) gives surplus ηhook (d) = 1 − 2d(1−cos(2π/(d+1)))
on every edge. For d = 4,
(d+1)2
√

309
2
cos(2π/5) = 5−1
> 1000
gives ηhook (4) > 19472
4
25000 > 3 (d4 hook cycles beat two thirds).
d
2π
2π 2
20
40d
For all d ≥ 5, cos d+1 ≥ 1 − (d+1)2 > 1 − (d+1)2 gives ηhook (d) > 1 − (d+1)
4 ≥ d+2
(d ge5 hook C d plus 1).
 ℓ = qd + 1 (q ≥ 2): cyclic averaging of (q − 1) Slater blocks Pd and one (d + 1)-vertex block
ηhook (d)
d
≥ d+2
equipped with ρhook (Cd+1 ) retains (q−1)(d−1)+d
for d = 4 (d4 hook cycles beat two thirds)
qd+1
and all d ≥ 5 (d ge5 hook C qd plus 1).

Theorem 3.3 (Universal Zero-SDP Records for All d ≥ 3 and Exact 2/3 for Qutrits). The zeroSDP polynomial-time algorithm computing a maximum-weight simple 2-matching H ∗ and applying
Lemma 3.2 achieves the unconditional approximation ratio
α3zero-SDP ≥

2
≈ 0.666667,
3

αdHook ≥

(d − 1)(d2 − d + 1)(d + 2) + 2d2 (d + 1)
2d(d2 − d + 1)(d + 2)

(∀d ≥ 4).

(10)
3 −1
For every d ≥ 4, αdHook strictly exceeds the Slater-only bound 2d(dd2 −d+1)
of [4] by exact gain
2
.
(d2 −d+1)(d+2)

Proof. Substitute Lemma 3.2 into (8) and compare against OPT ≤ W 2+S for 0 ≤ S ≤ W . At d = 3,
9W +10S
s∗2 (3) ηeff (3) 23 = 10
. Since 2(9W +10S)·3−2·27(W +S) = 6S ≥ 0, ALG/OPT ≥ 23
27 , so ALG ≥
27
2
(ratio d3 exact two thirds), with S = 0 endpoint 23 and S = W endpoint 19
27 ≈ 0.703704 > 3 .
d(d+1)
aW +bS
At d ≥ 4, s∗2 (d) ηeff (d) d+1
with a = (d − 1)(d2 − d + 1)(d + 2),
2d = (d2 −d+1)(d+2) , so ALG ≥
D
b = 2d2 (d + 1), D = 2d(d2 − d + 1)(d + 2). Expanding a − b = d4 − 2d3 − 4d2 + 3d − 2 gives
a − b ≥ 74 > 0 for all d ≥ 4, hence 2(aW + bS) − (a + b)(W + S) = (a − b)(W − S) ≥ 0
(ratio 2matching hook ge4). Finally, (a + b) − (d3 − 1)(d + 2) = 4d, yielding exact improvement
4d
2
D = (d2 −d+1)(d+2) (hook strictly beats slater all d ge4).

4

Breaking Strictly Past 2/3 for Qutrit Quantum Max-3-Cut

Theorem 3.3 hits the S = 0 Möbius ceiling 2/3 at d = 3 while achieving 19/27 ≈ 0.703704 at
S = W . Pairing the zero-SDP hook-Laplacian state with Frieze–Jerrum 3-coloring [5] on the
star-monogamy-constrained Gell-Mann level-1 SDP breaks strictly past 2/3.
Theorem 4.1 (Breaking 2/3 for Quantum Max-3-Cut). Solve the polynomial-time semidefinite
relaxation of H (3) (G) over real unit vectors v1 , . . . , vn ∈ Rn (γij := ⟨vi , vj ⟩) and auxiliary edge

6


variables ye ∈ [0, 1]:
max

we

1 − 4γij
3

1
γij ≥ − ,
2

ye ≥ 0,

X
e=(i,j)∈E

s.t.

(11)
ye ≥ 2 ·

1 − 4γij
− 1,
3

X

ye ≤ 2

(∀v ∈ V ).

e∋v

Returning the better of (a) the Frieze–Jerrum 3-coloring product state ρFJ rounded from (vi ) and (b)
the zero-SDP hook-Laplacian state ρ2M-Hook of Theorem 3.3 achieves an unconditional polynomialtime approximation ratio
α3hybrid ≥

671
2
= 0.671 >
1000
3

(exact analytic proof; numerical optimum 0.67160). (12)
P
Proof. Let {Ga }8a=1 be thePorthonormalized Gell-Mann basis of su(3) (Tr(Ga Gb ) = 2δab , a G2a =
16
1
1
a Ga ⊗ Ga ). For any n-qutrit state ρ, the operator vectors wi :=
3 I3 , SWAP = 3 I9 + 2
p
(i) 1/2 8
( 3/16 Ga ρ )a=1 have unit Hilbert–Schmidt norm and real symmetric PSD Gram matrix Mij =
1−4Mij
(3)
≤ 1, whence Mij ≥ − 12 . By
⟨wi , wj ⟩F = ⟨vi , vj ⟩ (vi ∈ Rn , ∥vi ∥ = 1), giving Tr(hij ρ) =
3
P
(3)
Lemma 3.1(1), ye := max(0, 2 Tr(he ρ) − 1) satisfies e∋v ye ≤ 2, so (11) is a valid polynomial-time
SDP relaxation with SDP ≥ OPT(G) (standard ellipsoid/interior-point solvers achieve additive error
ε in time poly(n, log(1/ε)), absorbed by the strict slack > 4 × 10−4 below). Applying
Lemma 3.1(2)
P
1
(3)
and Lemma 3.2 to the SDP solution’s y-vector yields Tr(H (G)ρ
) ≥ e we ( 3 + 10
27 ye ), while
P 2M-Hook
11
Frieze–Jerrum 3-coloring on (vi ) achieves expected energy e we 21 PFJ (3, γij ). Hence for θ = 100
,
max(ALGFJ , ALG2M-Hook )/SDP ≥ inf γ∈[−1/2,1/4) Rθ (γ), where

2(1−4γ)
θ 12 PFJ (3, γ) + (1 − θ) 13 + 10
− 1)
27 max(0,
3
.
Rθ (γ) :=
(1 − 4γ)/3
We derive an exact closed-form formula for PFJ (3, γ) via Plackett’s differential identity [9].
Let (Xa , Ya√
) (a = 1, 2, 3) be i.i.d. √
bivariate standard normals
with correlation
√
√ γ, and set U1 :=
(X1 − X2 )/ 2, U2 := (X1 − X3 )/ 2, V1 := (Y1 − Y2 )/ 2, V2 := (Y1 − Y3 )/ 2. By symmetry,
1 − PFJ (3, γ) = 3F (γ), where F (γ) := Pr[U1 > 0, U2 > 0, V1 > 0, V2 > 0] is the 4D Gaussian orthant

1 1/2 
probability with correlation matrix Σ(γ) = 1/2 1 ⊗ γ1 γ1 and F (0) = 1/9. Differentiating with
respect to γ via Plackett’s identity sums over the four γ-dependent pairs:
p
dρ
 The two pairs (U1 , V1 ) and (U2 , V2 ) have ρ = γ, dγ
= 1, density ϕγ (0, 0) = (2π 1 − γ 2 )−1 , and
Schur-complement conditional correlation γ on the remaining pair, contributing √2 2 41 +
2π 1−γ
arcsin γ 
by Sheppard’s 2D orthant formula.
2π
dρ
 The two cross pairs (U1 , V2 ) and (U2 , V1 ) have ρ = γ/2, dγ
= 1/2, density ϕγ/2 (0, 0) =
p
1 −γ/2 
3(1−γ 2 )
−1
2
(2π 1 − γ /4) , and Schur complement S = 4(1−γ 2 /4) −γ/2 1
with conditional correla
2·(1/2)
1
tion −γ/2, contributing √
− arcsin(γ/2)
.
2π
2π 1−γ 2 /4 4
R
R arcsin(t/2)
t
1
2 and
√
√ 2 dt = (arcsin(t/2))2
Integrating F ′ (γ) from 0 to γ directly via arcsin
dt
=
(arcsin
t)
2
2
1−t
1−t /4

yields the exact closed-form identity

2
3 
γ
3 
γ 2 
PFJ (3, γ) = −
arcsin γ + arcsin
− 2 (arcsin γ)2 − arcsin
.
(13)
3 4π
2
4π
2
Now set x := −γ ∈ [0, 1/2]. By convexity of arcsin on [0, 1/2], x ≤ arcsin x ≤ π3 x and x2 ≤ arcsin(x/2),
9
358
1
3
65
2
while π < 31416
10000 and π < 10 give 8π > 1000 and 12 − 16π 2 < 1000 (hybrid d3 analytic coeff bounds).
Substituting into (13) gives the elementary polynomial lower bound
PFJ (3, −x) ≥

2
358
65 2
+
x−
x
3 1000
1000

∀x ∈ [0, 1/2].

11
671
At θ = 100
, clearing denominators in Numθ (−x) − 1000
SDP(−x) yields two exact nonnegative
quadratic decompositions:

7


671
 On x ∈ [0, 1/8] (y = 0): 600000(Numθ − 1000
SDP) = 65800(1−8x)+1414x(1−8x)+9167x2 > 0
(hybrid d3 interval 0 to 1 8).
671
 On x ∈ [1/8, 1/2] (y = (8x − 1)/3): 36 · 16200000(Numθ − 1000
SDP) = 59241(8x − 1)2 +
2
247509(1 − 2x) + 429150(8x − 1)(1 − 2x) > 0 (hybrid d3 interval 1 8 to 1 2).
89
671
Finally, on γ ∈ [0, 1/4), (1 − 4γ)/3 ≤ 1/3 and PFJ ≥ 0 give Rθ (γ) ≥ 1 − θ = 100
> 1000
.

5

Exact Bipartite Spectrum and High-Girth b-Matching Barrier

Theorem 5.1 (Exact Kd,d Spectrum and High-Girth b-Matching Barrier).
trum of Kd,d : For every d ≥ 2,
 2
3d


,
d even,


4
λmax H (d) (Kd,d ) =
2


 3d − 3 , d odd.
4

1. Exact SU (d) spec-

(14)

For even d = 2k, partitioning Kd,d into two balanced d-vertex Slater blocks σΛd (Cd ) (k vertices
1
from each side) attains energy (3d−1)d
, a 3d−1
4
3d = 1 − 3d fraction of OPT(Kd,d ).
2. High-girth b-matching edge-counting barrier: Let H be any b-regular graph (1 ≤ b ≤ d−1)
of girth g > d. Every partition of V (H) into vertex-disjoint blocks of size at most d induces
a forest inside each block and therefore captures at most a 2(d−1)
fraction of the edges of H.
bd
b
∗
Consequently, any fractional simple b-matching scaling sb (d) ≤ d−1 combined with an O(d)-size
block packing cancels b identically:

s∗b (d) ·

2(d − 1)
b
2(d − 1)
2
≤
·
= .
bd
d−1
bd
d

Proof. (1) Let A, B be the two d-vertex parts of Kd,d . By Schur–Weyl duality on
P
P
P
K2d SWAPe −
K(A) SWAPe −
K(B) SWAPe ,
λmax H (d) (Kd,d )


=

d2 1
+
2
2

max

λA ,λB ⊢d, λAB ⊢2d
λ
ℓ(λAB )≤d, cλAB
,λ >0
A

(15)
P

Kd,d SWAPe =


C(λA ) + C(λB ) − C(λAB ) .

B

Pass to conjugate partitions µA := λ′A , µB := λ′B , µAB := λ′AB , so C(λ′ ) = −C(λ), µA , µB ⊢ d,
λAB
µAB ⊢ 2d, µAB,1 ≤ d, and cµµAB
A ,µB = cλA ,λB > 0; we must maximize ∆ := C(µAB ) − C(µA ) − C(µB ).
Since
cµµAB
A ,µP
B > 0, highest-weight dominance gives µAB ⊴ µA + µB (componentwise sum), and C(µ) =
P
1
1
2
j µj −
j (j − 2 )µj is strictly Schur-convex in µ (moving one box from row j to row i < j changes
2
C by (µi − µj ) + (j − i) + 1 > 0). Let aj := µA,j , bj := µB,j , and e := max(0, a1 + b1 − d) ≥ 0. Since
µAB,1 ≤ d and µAB ⊴ µA + µB , µAB is dominated by the partition ν ∗ := (d, a2 + b2 + e, a3 + b3 , . . . )
whenever e > 0 (note a2 + b2 + e ≤P(2d − a1 − b1 ) + e = d), and by µA + µB when e = 0. Computing
C(µA + µB ) − C(µA ) − C(µB ) = j≥1 aj bj and C(ν ∗ ) − C(µA + µB ) = −e(d − a2 − b2 + 1) yields
X
∆ ≤
aj bj − e(d − a2 − b2 + 1).
j≥1

Now split into two cases:
P
P
 Case e = 0 (a1 + b1 ≤ d): WLOG a1 ≤ b1 , so 2a1 ≤ d and j aj bj ≤ a1 j bj = a1 d ≤ ⌊d/2⌋d,
which is at most d2 /2 (d even, kdd dominance case1 even) and (d2 − d)/2 ≤ (d2 − 3)/2 (d ≥ 3
odd, kdd dominance case1 odd).
 CaseP
e ≥ 1 (a1 + b1 = d + e): Since a2 ≤ d − a1 and b2 ≤ d − b1 , we have d − a2 − b2 + 1 ≥ e + 1
and j≥2 aj bj ≤ (d − a1 )(d − b1 ), whence

2∆ ≤ 2 a1 b1 + (d − a1 )(d − b1 ) − e(e + 1) = d2 − 3 − (a1 − b1 )2 − (e − 1)(e + 3) ≤ d2 − 3
for all d ≥ 2 and e ≥ 1 (kdd dominance case2).
8


Equality is attained by µA = µB = (d/2, d/2), µAB = (d, d) (d even) and µA = µB = ((d + 1)/2, (d −
(d,d)
1)/2), µAB = (d, d) (d odd), both having cµA ,µB = 1 > 0, proving (14). For even d = 2k, two
balanced Slater blocks capture 2k 2 internal edges at energy 1 and 2k 2 crossing edges at d−1
2d , totaling
(3d−1)d
(Kdd two slater blocks energy).
4
(2) On any (d − 1)-regular graph with y ≡ 1, every simple b-matching has at most 2b |V | edges out
d−1
b
of 2 |V |, proving s∗b (d) ≤ d−1
. Since girth(H) > d, every block Bt of size kt ≤ d induces a forest
d−1
with at most kt − 1 ≤ d kt edges. Summing over blocks gives at most d−1
d |V (H)| internal edges out
2(d−1)
b
of 2 |V (H)|, an edge fraction at most bd , yielding (15) (high girth b matching cancellation).
This is an edge-counting scope remark for O(d)-vertex block-packing algorithms on high-girth excess
graphs, not an instance-level quantum hardness theorem.

6

Formal Verification and Quantitative Summary

Table 1 summarizes the progression of polynomial-time approximation ratios for Quantum Max-d-Cut
across d ∈ {3, 4, 5, 6, 10, 100}. All artifacts are archived in the public MIT companion repository
lluiseriksson/quantum-max-d-cut-hook:
 Standalone Init-only Lean 4.36.0 (QuditHookLaplacian, 29 audited theorems, strict warningAsError,
0 sorry, 0 native decide, no Mathlib): Kernel-verifies all scalar, dominance, chord-safety,
cycle-decomposition, and analytic hybrid-ratio inequalities (α3hybrid ≥ 671/1000).
 Zero-float Python and full-Hilbert-space test layer: verify hook qmc.py (AST-audited pure
int/Fraction) checks all exact rational identities up to d = 100; test hook qmc.py verifies
explicit |Φa (x)⟩ density matrices on (Cd )⊗(d+1) (d = 2, 3, 4), exact (2, 2, 1) C5 on (C3 )⊗5 , exact
K2,2 and K3,3 diagonalization, the unclamped P4 negative control, derandomized weighted cycle
decompositions, and the exact Plackett–Sheppard formula (13) against 80-node quadrature to
10−13 .
Table 1: Polynomial-time approximation ratios for Quantum Max-d-Cut (H (d) (G) =
d

1−1/d
2

3
4
5
6
10
100

0.333333
0.375000
0.400000
0.416667
0.450000
0.495000

[1]

Slater 2-Match [4]

0.372996
17/27 ≈ 0.629630
0.388478 63/104 ≈ 0.605769
0.406129 62/105 ≈ 0.590476
0.422284 215/372 ≈ 0.577957
0.450614 999/1820 ≈ 0.548901
0.495001
0.504999

P

e we

I−SWAPe
).
2

Hook 2-Match (Thm. 3.3) Hybrid SDP (Thm. 4.1) Gain vs [1]
2/3 ≈ 0.666667
197/312 ≈ 0.631410
148/245 ≈ 0.604082
109/186 ≈ 0.586022
3007/5460 ≈ 0.550733
0.505001

671/1000 (opt 0.67160)
—
—
—
—
—

+0.2980
+0.2429
+0.1980
+0.1637
+0.1001
+0.0100

References
[1] C. Carlson, Z. Jorquera, A. Kolla, S. Kordonowy, and S. Wayland, Approximation Algorithms
for Quantum Max-d-Cut, arXiv:2309.10957 (2023).
[2] P. Caputo, T. M. Liggett, and T. Richthammer, Proof of Aldous’ spectral gap conjecture, Journal
of the American Mathematical Society 23, 831–851 (2010).
[3] J. Edmonds and E. L. Johnson, Matching: A well-solved class of integer linear programs, in
Combinatorial Structures and Their Applications, Gordon and Breach, pp. 89–92 (1970).
[4] L. Eriksson, Breaking the 1/2 Barrier for Quantum Max-d-Cut for All d ≥ 3 via
Jucys–Murphy Star Monogamy and SU (d)-Invariant Slater-Block Packings, AIRR.SCIENCE
ARR-2026-4367SFRYCS9TP9SF (2026).
[5] A. Frieze and M. Jerrum, Improved approximation algorithms for MAX k-CUT and MAX
BISECTION, Algorithmica 18, 67–81 (1997).
9


[6] Z. Jorquera, A. Kolla, S. Kordonowy, J. S. Sandhu, and S. Wayland, Monogamy of Entanglement
Bounds and Improved Approximation Algorithms for Qudit Hamiltonians, arXiv:2410.15544
(2024).
[7] I. Klep, T. Štrekelj, and J. Volčič, Quantum Max d-Cut via qudit swap operators, Quantum
(2026), arXiv:2503.20942.
[8] A. Okounkov and A. Vershik, A new approach to representation theory of symmetric groups,
Selecta Mathematica (N.S.) 2, 581–605 (1996).
[9] R. L. Plackett, A reduction formula for normal multivariate integrals, Biometrika 41, 351–360
(1954).

10

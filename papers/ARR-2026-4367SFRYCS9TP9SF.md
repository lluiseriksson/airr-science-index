# Breaking the 1/2 Barrier for Quantum Max-d-Cut for All d >= 3 via Jucys-Murphy Star Monogamy and SU(d)-Invariant Slater-Block Packings

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4367SFRYCS9TP9SF/](https://airr.science/papers/ARR-2026-4367SFRYCS9TP9SF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4367SFRYCS9TP9SF/ARR-2026-4367SFRYCS9TP9SF-v1.pdf](https://airr.science/papers/ARR-2026-4367SFRYCS9TP9SF/ARR-2026-4367SFRYCS9TP9SF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4367SFRYCS9TP9SF` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Information, Approximation Algorithms, Combinatorial Optimization, Mathematics
- **Keywords:** Quantum Max-d-Cut, SU(d) Heisenberg model, Jucys-Murphy elements, entanglement monogamy, simple 2-matching, Slater determinants, Lean 4
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264367sfrycs9tp9sf.v1](https://n2t.net/ark:/77985/a1arr20264367sfrycs9tp9sf.v1)

## How to Cite

> Lluis Eriksson (2026). Breaking the 1/2 Barrier for Quantum Max-d-Cut for All d >= 3 via Jucys-Murphy Star Monogamy and SU(d)-Invariant Slater-Block Packings. AIRR.SCIENCE, ARR-2026-4367SFRYCS9TP9SF (v1). https://airr.science/papers/ARR-2026-4367SFRYCS9TP9SF/

```bibtex
@article{arr_2026_4367sfrycs9tp9sf,
  author  = {Lluis Eriksson},
  title   = {{Breaking the 1/2 Barrier for Quantum Max-d-Cut for All d >= 3 via Jucys-Murphy Star Monogamy and SU(d)-Invariant Slater-Block Packings}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4367SFRYCS9TP9SF (v1)},
  url     = {https://airr.science/papers/ARR-2026-4367SFRYCS9TP9SF/},
}
```

## Abstract

We establish unconditional polynomial-time approximation algorithms for the Quantum Max-d-Cut problem (SU(d)-Heisenberg antiferromagnet) H^(d)(G) = sum_{(i,j) in E} w_{ij} h^(d)_{ij} with h^(d)_{ij} = (1/2)(I_{d^2} - SWAP_{ij}) and w_{ij} >= 0, breaking the 1/2 barrier for every local dimension d >= 3 and substantially surpassing all standing bounds of Carlson-Jorquera-Kolla-Kordonowy-Wayland (arXiv:2309.10957). First, via Schur-Weyl duality and the Jucys-Murphy element X_{m+1} in C[S_{m+1}], we establish exact star monogamy lambda_max(H^(d)(S_m)) = (m + min(m, d-1))/2 for all d >= 2 and m >= 1. Second, we introduce chord-safe SU(d)-invariant totally antisymmetric Slater-block states sigma_{Lambda^k(C^d)} = C(d,k)^{-1} P_{Lambda^k(C^d)} (2 <= k <= d), which attain exact maximum energy 1 on every internal pair (including chords) while maintaining exact maximally mixed single-qudit marginals I_d/d. Combining star monogamy with optimal odd-set 1-matching scaling m*(d) = 1/d (d odd) and d/(d^2-1) (d even), a pure O(n^3) combinatorial matching algorithm using only 2-qudit states achieves alpha_d^(1M) = 1/2 + 1/(2d^2) (d >= 3 odd) and 1/2 + 1/(2d(d-1)) (d >= 4 even) > 1/2 for all d >= 3. Third, proving exact simple 2-matching blossom scalings s_2*(3) = 8/9 and s_2*(d) = 2d/(d^2-d+1) (d >= 4) together with a sharp weighted cycle-deletion lemma eta(d) = (d-1)/(d+1), we obtain a zero-SDP combinatorial algorithm preparing tensor products of Slater determinants of size k <= d that achieves alpha_3 >= 17/27 (approx 0.629630) and alpha_d >= (d^3-1)/(2d(d^2-d+1)) = 1/2 + 1/(2d) - 1/(d(d^2-d+1)) for all d >= 4, improving the standing records from 0.372996 to 0.629630 (d=3, +0.2566), 0.388478 to 0.605769 (d=4, +0.2173), 0.406129 to 0.590476 (d=5, +0.1843), and boosting the asymptotic surplus above trivial (1-1/d)/2 from 1/(2d^3) to 1/d (a 2d^2-fold improvement). Finally, applying Frieze-Jerrum rounding directly to the Quantum Max-d-Cut SDP (augmented with the valid constraint gamma_{ij} >= -1/(d-1)) eliminates the spectraplex insphere 1/(d-1)^2 penalty, improving pure product-state ratios to (1/2) alpha_FJ(d) = (1-1/d)/2 + Omega(ln(d)/d^2) (0.418004 at d=3). All algebraic, polytope, cycle-deletion, and global-ratio proofs are kernel-verified in standalone Init-only Lean 4.36.0 (19 audited theorems, 0 sorry, 0 native_decide, no Mathlib).

## Full Text

AIRR.SCIENCE · ARR-2026-4367SFRYCS9TP9SF v1 [Quantum Information] 10 Dec 2026

Breaking the 1/2 Barrier for Quantum Max-d-Cut for
All d ≥ 3
via Jucys–Murphy Star Monogamy and SU (d)-Invariant
Slater-Block Packings
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science · AIRR Record ARR-2026-4367SFRYCS9TP9SF

December 10, 2026

Abstract
We establish unconditional polynomial-time approximation algorithms for the Quantum MaxP
(d)
(d)
d-Cut problem (SU (d)-Heisenberg antiferromagnet) H (d) (G) = (i,j)∈E wij hij with hij =
1
2
2 (Id − SWAPij ) = PΛ2 (Cd ) and wij ≥ 0, breaking the 1/2 barrier for every local dimension
d ≥ 3 and substantially surpassing all standing bounds of Carlson–Jorquera–Kolla–Kordonowy–
Wayland (arXiv:2309.10957). First, via Schur–Weyl duality and the Jucys–Murphy element
Xm+1 ∈ C[Sm+1 ], we establish exact star monogamy λmax (H (d) (Sm )) = m+min(m,d−1)
for all
2
d ≥ 2 and m ≥ 1. Second, we introduce chord-safe SU (d)-invariant totally antisymmetric
−1
Slater-block states σΛk (Cd ) = kd
PΛk (Cd ) (2 ≤ k ≤ d), which attain exact maximum energy 1
on every internal pair (including chords) while maintaining exact maximally mixed single-qudit
marginals Id /d. Combining star monogamy with optimal odd-set 1-matching scaling m∗ (d) = d1
(d odd) and d2d−1 (d even), a pure O(n3 ) combinatorial matching algorithm using only 2-qudit
1
states already achieves αd1M = 12 + 2d12 (d ≥ 3 odd) and 12 + 2d(d−1)
(d ≥ 4 even) > 21 for all
2d
d ≥ 3. Third, proving exact simple 2-matching blossom scalings s∗2 (3) = 89 and s∗2 (d) = d2 −d+1
(d ≥ 4) together with a sharp weighted cycle-deletion lemma η(d) = d−1
d+1 , we obtain a zero-SDP
combinatorial algorithm preparing tensor products of Slater determinants of size k ≤ d that
achieves:
α3 ≥

17
≈ 0.629630,
27

αd ≥

d3 − 1
1
1
1
=
+
−
2
2
2d(d − d + 1)
2 2d d(d − d + 1)

(∀d ≥ 4),

improving the standing records from 0.372996 to 0.629630 (d = 3, +0.2566), 0.388478 to 0.605769
(d = 4, +0.2173), 0.406129 to 0.590476 (d = 5, +0.1843), and boosting the asymptotic surplus
above trivial 12 (1 − 1/d) from 2d13 to d1 (a 2d2 -fold asymptotic improvement). Finally, we show
that applying Frieze–Jerrum rounding directly to the Quantum Max-d-Cut SDP (with the valid
1
1
constraint γij ≥ − d−1
) eliminates the spectraplex insphere (d−1)
2 penalty, proving a pure productstate ratio αdprod ≥ 12 αFJ (d) = 12 (1 − 1/d) + Ω( lnd2d ) (0.418004 at d = 3). All algebraic, polytope,
cycle-deletion, and global-ratio proofs are kernel-verified in standalone Init-only Lean 4.36.0 (19
audited theorems, 0 sorry, 0 native_decide, no Mathlib).

1

Introduction

For a positively edge-weighted simple undirected graph G = (V, E, w) (n = |V |, we ≥ 0, total weight
P
W (G) = e∈E we ) and local Hilbert space dimension d ≥ 2, the Quantum Max-d-Cut Hamiltonian
(SU (d)-Heisenberg antiferromagnet) on (Cd )⊗n is
H (d) (G) =

X

(d)

wij hij ,

(d)

hij

(i,j)∈E

1

=


1
(i,j)
Id2 − SWAPij = PΛ2 (Cd ) ,
2

(1)


(d)

where SWAPij |a⟩i |b⟩j = |b⟩i |a⟩j swaps qudits i and j, so hij is the orthogonal projector onto

the d2 -dimensional antisymmetric subspace Λ2 (Cd ) ⊂ Cd ⊗ Cd with eigenvalues {0, 1}. For d = 2,
(2)

hij = 14 (I −Xi Xj −Yi Yj −Zi Zj ) recovers standard Quantum Max-Cut (QMC) [7]; for d ≥ 3, H (d) (G)
defines a higher-dimensional non-Abelian spin model whose algebraic swap-operator hierarchy and
exact solutions on complete multipartite graphs were recently studied by Klep, Štrekelj, and Volčič
[9].
Prior work and standing bounds. The algorithmic approximation of Quantum Max-d-Cut for
d ≥ 3 was initiated by Carlson, Jorquera, Kolla, Kordonowy, and Wayland [3]. On any graph G,
1
(d) (G)). Because
the maximally mixed state (Id /d)⊗n attains energy d−1
2d W (G) ≥ 2 (1 − 1/d) λmax (H
the generalized Bloch body of D(Cd ) is no longer a Euclidean ball for d ≥ 3, [3] rounded the level-1
SDP onto the inscribed sphere of the spectraplex (radius (d − 1)−1 relative to pure states), incurring
a (d − 1)−2 correlation penalty and obtaining polynomial-time approximation ratios αdCJK satisfying:
CJK
≈ 0.450614, αdCJK − 1−1/d
α3CJK ≈ 0.372996, α4CJK ≈ 0.388478, α5CJK ≈ 0.406129, α10
∼ 2d13 .
2

In particular, every bound in [3] remains strictly below 1/2—indeed, on a single edge K2 any product
state achieves at most 1/2 while λmax (H (d) (K2 )) = 1, so breaking the 1/2 barrier for any d ≥ 2
strictly requires entanglement. Subsequent qudit monogamy work [8] studied rank-1 maximally
entangled projectors (where random assignment achieves 1/d2 and matching achieves 1/d), leaving
the standing Quantum Max-d-Cut bounds of [3] unbroken for all d ≥ 3.
Our contributions. We resolve the approximation of Quantum Max-d-Cut for all d ≥ 3 on four
fronts:
1. Exact Jucys–Murphy Star Monogamy (Theorem 2.1): Using Schur–Weyl duality and
the (m + 1)-th Jucys–Murphy element in C[Sm+1 ], we prove λmax (H (d) (Sm )) = m+min(m,d−1)
2
(d)

for all d ≥ 2 and m ≥ 1. Thus the excess vector ye := max(0, 2 Tr(he ρ) − 1) ∈ [0, 1] satisfies
P
e∋v ye ≤ d − 1 at every vertex v ∈ V .
2. Tight Odd-Set 1-Matching Scaling Breaking 1/2 for All d ≥ 3 (Theorem 2.4):
Balancing the star cap against the edge cap ye ≤ 1 on odd sets |U | = 2k + 1, we derive the
sharp matching-polytope scaling (relative to the star and edge-cap constraints) m∗ (d) = d1 (d
odd) and m∗ (d) = d2d−1 (d even). Preparing the SU (d)-invariant 2-qudit antisymmetric state
σΛ2 (Cd ) on a maximum-weight matching yields an O(n3 ) combinatorial algorithm (zero SDP)
1
with ratio 12 + 2d12 (d ≥ 3 odd) and 12 + 2d(d−1)
(d ≥ 4 even), strictly exceeding 1/2 for all d ≥ 3
5
(e.g., 9 ≈ 0.5556 for d = 3).
3. Simple 2-Matching Integrality and Chord-Safe Slater-Block Packings (Theorems 3.1–
2d
3.4): We prove exact simple 2-matching blossom scalings s∗2 (3) = 89 and s∗2 (d) = d2 −d+1
(d ≥ 4)
d−1
and a sharp weighted cycle/path deletion bound η(d) = d+1 . Replacing each resulting block of
k ≤ d vertices by the chord-safe SU (d)-invariant Slater state σΛk (Cd ) (energy 1 on every internal
edge and every chord, exact single-qudit marginal Id /d) gives a zero-SDP polynomial-time
d3 −1
1
1
−3
algorithm achieving α3 ≥ 17
27 ≈ 0.629630 and αd ≥ 2d(d2 −d+1) = 2 + 2d − O(d ) for all d ≥ 4
(a 2d2 -fold asymptotic surplus gain over [3]).
4. Pure Product-State Improvement via Frieze–Jerrum Rounding (Theorem 4.1):
1
Including the valid constraint γij ≥ − d−1
in the Quantum Max-d-Cut level-1 SDP makes
its Gram matrix directly feasible for the Frieze–Jerrum Max-d-Cut SDP [6], eliminating the
(d − 1)−2 insphere penalty of [3] and proving αdprod ≥ 12 αFJ (d) = 12 (1 − 1/d) + Ω( lnd2d ) (0.418004
for d = 3, surpassing even [3]’s 5/12 mixed-state bound).

2


2

Jucys–Murphy Star Monogamy and O(n3 ) 1-Matching Bounds

Theorem 2.1 (Exact Jucys–Murphy Star Monogamy). For every local dimension d ≥ 2 and every
integer m ≥ 1, the star graph Sm with center vertex 0 and leaves 1, . . . , m satisfies
m + min(m, d − 1)
.
2

λmax H (d) (Sm ) =


(2)
(d)

Consequently, for any n-qudit state ρ on a graph G = (V, E), defining ye := max(0, 2 Tr(he ρ) − 1) ∈
[0, 1] yields
X
ye ≤ d − 1
∀v ∈ V.
(3)
e∋v
m
1
d ⊗(m+1) )
Proof. Write H (d) (Sm ) = m
j=1 SWAP0j is the image in End((C )
2 I− 2 Xm+1 , where Xm+1 :=
of the (m + 1)-th Jucys–Murphy element in the group algebra C[Sm+1 ] (labeling the center vertex as
L
(d)
m + 1 and the leaves as 1, . . . , m). By Schur–Weyl duality, (Cd )⊗(m+1) ∼
= λ⊢m+1, ℓ(λ)≤d Vλ ⊗ S λ ,
where every irreducible Specht module S λ occurring with nonzero multiplicity has a Young diagram
λ ⊢ m + 1 with ℓ(λ) ≤ d rows. In the Young–Yamanouchi (Gelfand–Tsetlin) orthonormal basis of
S λ indexed by standard Young tableaux T of shape λ, Xm+1 acts diagonally with eigenvalue equal
to the content c(□m+1 ) = col(□m+1 ) − row(□m+1 ) of the unique removable corner box containing
m + 1 [10]. Since col(□m+1 ) ≥ 1 and row(□m+1 ) ≤ min(m + 1, d), every eigenvalue of Xm+1 on
(Cd )⊗(m+1) satisfies

P

c(□m+1 ) ≥ 1 − min(m + 1, d) = − min(m, d − 1),
with equality attained at the removable corner (r, 1) (r = min(m + 1, d)) of the single-column
diagram (1m+1 ) when m ≤ d − 1 and of the hook diagram (m + 2 − d, 1d−1 ) when m ≥ d. Therefore
(d)
λmax (H (d) (Sm )) = m−λmin2(Xm+1 ) = m+min(m,d−1)
. For (3), let Fv = {e ∋ v : 2 Tr(he ρ) − 1 > 0}
2
(m = |Fv |); if m = 0 the sum is 0, and if m ≥ 1,
X

ye = 2 Tr H (d) (Sm )ρ − m ≤ min(m, d − 1) ≤ d − 1


e∋v

(kernel-verified as jm_star_excess_bound).
Proposition 2.2 (Chord-Safe SU (d)-Invariant Slater-Block States). For any d ≥ 2 and any block
size 2 ≤ k ≤ d, define the k-qudit state
σΛk (Cd ) :=

1
d
k

PΛk (Cd ) =

1 X
d
k S⊂[d]
|S|=k

| det⟩⟨det |,
S

S

1 X
| det⟩ := √
sgn(π) |Sπ(1) · · · Sπ(k) ⟩. (4)
S
k! π∈Sk

Then:
(d)
1. For every unordered pair {u, v} ⊂ [k], Tr(huv σΛk (Cd ) ) = 1 (including all chords if [k] induces
a non-complete subgraph).
2. Every single-qudit reduced density matrix equals Tr[k]\{u} (σΛk (Cd ) ) = Idd exactly.
3. Consequently, if V is partitioned into disjoint blocks B1 , . . . , Br of sizes 1 ≤ |Bt | ≤ d and we
N
prepare rt=1 σΛ|Bt | (Cd ) (with σΛ1 := Id /d), then every edge inside any block Bt achieves energy
1 and every edge between distinct blocks achieves exact energy d−1
2d .
(d)

Proof. (1) Every | detS ⟩ is totally antisymmetric, so SWAPuv | detS ⟩ = −| detS ⟩ and huv | detS ⟩ =
| detS ⟩ for every pair {u, v} ⊂ [k]. (2) In the computational basis, fixing the k − 1 labels of
qudits [k] \ {u} uniquely determines the k-th distinct label in S, so all off-diagonal entries of
Tr[k]\{u} (| detS ⟩⟨detS |) vanish, while each a ∈ S appears on qudit u in (k − 1)! of the k! permutations,

giving diagonal weight k1 for a ∈ S and 0 for a ∈
/ S. Averaging over all kd subsets S (each a ∈ [d] lies
(d−1)
d−1
in k−1
subsets) gives diagonal entry k−1
= d1 , hence Tr[k]\{u} (σΛk (Cd ) ) = Idd . (3) For any cross-block
k(kd)
edge (i, j), the two-qudit marginal is (Id /d) ⊗ (Id /d), whose h(d) -energy is 12 (1 − d1 ) = d−1
2d .
3


Remark 2.3 (Pure-state sampling). Since σΛk (Cd ) is a uniform convex mixture of pure Slater determinants | detS ⟩, sampling a uniform random k-subset S ⊂ [d] independently for each block Bt prepares
a pure tensor product of k-qudit states (k ≤ d) achieving the exact same expected energy (and can
be derandomized deterministically by conditional expectations if desired). Notice that preparing
√
a single fixed basis singlet |01⟩−|10⟩
on d ≥ 3 would yield biased marginals 12 (|0⟩⟨0| + |1⟩⟨1|) and
2
degrade cross-block energy to 41 ; averaging over all

d
2 pairs restores the exact Id /d marginal.

Theorem 2.4 (Universal O(n3 ) 1-Matching Ratio Breaking 1/2 for All d ≥ 3). Define the optimal
1-matching odd-set scaling

1


d ≥ 3 odd,
 ,
d
∗
(5)
m (d) :=

d


,
d
≥
2
even.
d2 − 1
Then for every quantum state ρ, the scaled excess vector m∗ (d) y lies inside the exact Edmonds
matching polytope M(G). Consequently, computing a maximum-weight matching M ∗ of (G, w) in
O(n3 ) time (no SDP) and preparing σΛ2 (Cd ) on e ∈ M ∗ and Id /d on unmatched vertices achieves
Tr H (d) (G) ρM ∗

λmax H (d) (G)


 2

d + 1 = 1 + 1 ,

 2d2
2 2d2
≥
 d2 − d + 1
1



= +

2d(d − 1)

2

d ≥ 3 odd,

1
,
2d(d − 1)

(6)
d ≥ 4 even,

which is strictly greater than 12 for every d ≥ 3 (e.g., 59 ≈ 0.5556 for d = 3, 13
24 ≈ 0.5417 for d = 4,
13
=
0.5200
for
d
=
5).
25
Proof. By Edmonds’ matching polytope theorem [4], x = m∗ (d)y ∈ M(G) iff e∋v xe ≤ 1 for
P
all v and e∈E(U ) xe ≤ k for every odd subset |U | = 2k + 1 (k ≥ 1). The star bound follows
from m∗ (d)(d − 1) < 1 (odd_d_1matching_star and even_d_1matching_star). For any odd set
P
P
|U | = 2k + 1, combining the star bound e∈E(U ) ye ≤ 2k+1
e∈E(U ) ye ≤
2 (d − 1) with the edge cap
2k+1
= k(2k + 1) yields
2
P

2k + 1
ye ≤ m (d) min k(2k + 1),
(d − 1)
m (d)
2
e∈E(U )
∗

∗

X


≤ k

(∀k ≥ 1).

r(2k+1)
Indeed, for d = 2r+1 odd, k ≤ r uses 2k+1
2r+1 k ≤ k and k ≥ r uses 2r+1 ≤ k (odd_d_1matching_odd_set).
2r(2k+1)
For d = 2r even, k < r implies 2k + 1 ≤ 2r − 1, so (2r−1)(2r+1)
k < k, while k ≥ r uses r(2k+1)
2r+1 ≤ k
∗
(even_d_1matching_odd_set). Notice that m (d) is tight on Kd (d odd) and Kd+1 (d even) with
y ≡ 1.
P
Now let ρ∗ achieve OPT = λmax (H (d) (G)), with S := e∈E we ye ∈ [0, W (G)]. Since every edge
(d)
W +S
∗
e
satisfies Tr(he ρ∗ ) ≤ 1+y
2 , we have OPT ≤
2 . On the other hand, m (d)y ∈ M(G) implies
∗
∗
w(M ) ≥ m (d)S, so by Proposition 2.2(3),

Tr H (d) (G) ρM ∗


=

d−1
d+1
d−1
d+1
W+
w(M ∗ ) ≥
W + m∗ (d)
S.
2d
2d
2d
2d

As a linear-fractional (Möbius) function of S ∈ [0, W ], the ratio ALG/OPT attains its global
minimum at an endpoint S ∈ {0, W } (mobius_SW_global). At S = 0 the ratio is 1 − d1 ≥ 23 , while
at S = W it equals the right-hand side of (6), which is strictly smaller than 1 − d1 for all d ≥ 3
(ratio_1matching_odd_d, ratio_1matching_even_d).

3

Simple 2-Matching Integrality and Slater-Block Packings

While 1-matchings already break 1/2 for all d ≥ 3, their surplus above 1/2 decays as Θ(d−2 ) because a
1-matching can only capture O(1/d) of a (d−1)-regular star excess. By passing to simple 2-matchings
4


(subgraphs of maximum degree at most 2, i.e., vertex-disjoint unions of paths and cycles, solvable in
polynomial time via Edmonds–Johnson [5]) and partitioning each component into chord-safe Slater
blocks σΛk (Cd ) (k ≤ d), we amplify the surplus above 1/2 from Θ(d−2 ) to Θ(d−1 ).
Theorem 3.1 (Exact Simple 2-Matching Blossom Scaling). Let Msimple
(G) denote the convex hull
2
of incidence vectors of simple 2-matchings of G. For any d ≥ 3 and any vector y ∈ [0, 1]E satisfying
P
e∋v ye ≤ d − 1 for all v ∈ V , define

8

 ,


d = 3,

9

s∗2 (d) :=





2d
,
2
d −d+1

(7)

d ≥ 4.

Then s∗2 (d) y ∈ Msimple
(G) unconditionally.
2
(G) iff e∋v xe ≤ 2
Proof. By the Edmonds–Johnson characterization [5], x ∈ [0, 1]E lies in Msimple
2
for all v ∈ V and every blossom pair (U, F ) with U ⊆ V , F ⊆ δ(U ), and |F | odd satisfies
P

X

xe +

X

xf ≤ |U | +

f ∈F

e∈E(U )

|F | − 1
.
2

(8)

Set ỹe := (2/(d − 1)) ye , so 0 ≤ ỹe ≤ 2/(d − 1) and e∋v ỹe ≤ 2. Summing degree constraints over
P
P
v ∈ U always gives 2 e∈E(U ) ỹe + f ∈F ỹf ≤ 2|U |, hence
P

X
e∈E(U )

ỹe +

X

ỹf ≤ |U | +

f ∈F

1 X
ỹf .
2 f ∈F

(9)

Case 1: d = 3 (ỹ = y ∈ [0, 1]E , scaling 89 ). Clearly 89 e∋v ye ≤ 16
9 < 2. We check small blossoms
(|U |, |F |) directly at unscaled ratio 1:
P
for all odd |F | ≥ 1.
• |U | = 1: E(U ) = ∅, and f ∈F yf ≤ min(2, |F |) ≤ 1 + |F |−1
2
• |U | = 2: E(U ) = {e0 }. If |F | = 1, ye0 + yf1 ≤ 2 = |U |. If |F | = 3, by pigeonhole one vertex
u ∈ U is incident to at least two edges f1 , f2 ∈ F , so ye0 + yf1 + yf2 ≤ 2 and yf3 ≤ 1, giving
P
sum ≤ 3 = |U | + 1. If |F | ≥ 5, ye0 + f ∈F yf ≤ 4 ≤ 2 + |F |−1
2 .
• |U | = 3, |F | = 1: the unique edge f1 ∈ F meets some u1 ∈ U , so yu1 u2 + yu1 u3 + yf1 ≤ 2 and
yu2 u3 ≤ 1, giving sum ≤ 3 = |U |.
Every remaining blossom (U, F ) with |F | odd satisfies 2|U | + |F | ≥ 9 (either |U | = 3, |F | ≥ 3
P
P
P
|
or |U | ≥ 4, |F | ≥ 1). By (9) and f ∈F yf ≤ |F |, we have e∈E(U ) ye + f ∈F yf ≤ 2|U |+|F
, so
2
P

|
|−1
multiplying by 89 gives 89 · 2|U |+|F
≤ 2|U |+|F
because 8(2|U | + |F |) ≤ 9(2|U | + |F | − 1) for
2
2
2|U | + |F | ≥ 9 (simple_2matching_d3_blossom). (This 89 factor is tight on K3 with three pendant
edges, y|K3 = 12 , y|F = 1.)
2d(d−1)
2
2d
∗
Case 2: d ≥ 4 (s∗2 (d) = d−1
· dd(d−1)
2 −d+1 = d2 −d+1 ). The star bound holds since s2 (d)(d−1) = d2 −d+1 < 2
(simple_2matching_ge4_star). For any blossom (U, F ) with |F | odd:
P
P
• Subcase |F | ≥ 3: Since ỹf ≤ 2/(d − 1), (9) gives E(U ) ỹ + F ỹ ≤ |U | + |F |/(d − 1) ≤
|U | + (|F | − 1)/2 already at ratio 1, because 2|F | ≤ (d − 1)(|F | − 1) for all d ≥ 4 and |F | ≥ 3
(theorem simple_2matching_ge4_case_F_ge3).
2
• Subcase |F | = 1 and 1 ≤ |U | ≤ d − 1: If |U | = 1, ỹf1 ≤ d−1
≤ 1. If 2 ≤ |U | ≤ d − 1, every edge
|−1)+2
2
2
is capped by d−1
, so E(U ) ỹ + ỹf1 ≤ |U2 | + 1 d−1
= |U |(|Ud−1
≤ |U | at ratio 1 (theorem
simple_2matching_ge4_case_F1_small_U).
P
1
• Subcase |F | = 1 and |U | ≥ d: By (9), E(U ) ỹ + ỹf1 ≤ |U | + d−1
. Multiplying by dd(d−1)
2 −d+1 yields
at most |U | because d(d − 1)(|U |(d − 1) + 1) ≤ |U |(d − 1)(d2 − d + 1) for all |U | ≥ d ≥ 4
(simple_2matching_ge4_case_F1_large_U).
simple
Thus s∗2 (d) y = dd(d−1)
(G) in all cases.
2 −d+1 ỹ ∈ M2

P


5


Lemma 3.2 (Weighted Path and Cycle Deletion into Blocks of Size ≤ d). For any d ≥ 3 and
any positively edge-weighted simple 2-matching H (a vertex-disjoint union of paths and cycles),
one can partition V (H) in O(|V |) deterministic time into vertex-disjoint blocks B1 , . . . , Br of sizes
1 ≤ |Bt | ≤ d such that the edges of H lying inside the blocks have total weight at least η(d) w(H),
where
d−1
η(d) :=
.
(10)
d+1
Proof. Process each connected component of H independently:
• Path Pℓ (ℓ − 1 edges e1 , . . . , eℓ−1 ): Partition the edges into d residue classes Rr = {ei : i ≡ r
(mod d)} (r = 0, . . . , d − 1). Deleting the lightest class Rr∗ removes weight at most d1 w(Pℓ )
and leaves subpaths of at most d − 1 edges (at most d vertices), covering at least d−1
d w(Pℓ ) >
d−1
d+1 w(Pℓ ) (path_deletion_dominates).
• Short cycle Cℓ (ℓ ≤ d): Keep the entire cycle as one block of size ℓ ≤ d, covering 100% of
w(Cℓ ).
• Long cycle Cℓ (ℓ ≥ d + 1): Let q := ⌈ℓ/d⌉ ≥ 2, so (q − 1)d + 1 ≤ ℓ ≤ qd. Partition the ℓ
vertices around Cℓ into q consecutive arcs of sizes ⌊ℓ/q⌋ and ⌈ℓ/q⌉; since ℓ ≤ qd, every arc has
size at most ⌈ℓ/q⌉ ≤ d. Let D0 be the q boundary edges between these arcs. Averaging over
all ℓ cyclic rotations of D0 , each edge of Cℓ is deleted in exactly q rotations, so the lightest
rotation deletes weight at most qℓ w(Cℓ ). Since 2ℓ − q(d + 1) ≥ 2((q − 1)d + 1) − q(d + 1) =
(q − 2)(d − 1) ≥ 0 (cycle_deletion_bound), the remaining internal edges have weight at least
2
)w(Cℓ ) = d−1
(1 − qℓ )w(Cℓ ) ≥ (1 − d+1
d+1 w(Cℓ ).
This bound is tight on the unweighted cycle Cd+1 , where breaking into blocks of size ≤ d must delete
at least 2 of the d + 1 edges.
Remark 3.3 (Why chord-safety matters: the C4 counterexample). For d = 3, one might be tempted
to place an SU (3)-twirled maximum eigenstate of H (3) (C4 ) (λmax = 3, average 3/4 per cycle edge)
directly on a 4-cycle component of H. However, inside the S4 -irrep λ = (2, 2) ⊢ 4 (sum of box
contents 0 + 1 − 1 + 0 = 0), the complete-graph operator satisfies H (3) (K4 )|(2,2) = 6−0
2 I = 3I, and the
(2,2)
unique vector in S
invariant under the diagonal transpositions
SWAP02 and SWAP13 satisfies

H (3) (diags)|ψ⟩ = 0, hence H (3) (C4 )|ψ⟩ = H (3) (K4 ) − H (3) (diags) |ψ⟩ = 3|ψ⟩. Thus this maximum
eigenstate assigns exact energy 0 < 13 to both chords (0, 2) and (1, 3) (also corroborated numerically
in test_negative_control_chord_penalty_c4_eigenstate), so chords of G across C4 would lose
energy relative to the baseline 1/3. By contrast, every Slater block σΛk (Cd ) achieves energy 1 > d−1
2d
on every internal pair, making Lemma 3.2 100% chord-safe on arbitrary graphs G.
Theorem 3.4 (Main Zero-SDP Approximation Ratios for Quantum Max-d-Cut). For every local
dimension d ≥ 3, the polynomial-time combinatorial algorithm that:
1. computes a maximum-weight simple 2-matching H ∗ of (G, w) via Edmonds–Johnson [5]
(O(|E|2 log |V |) time, zero SDP),
2. partitions V (H ∗ ) into blocks B1 , . . . , Br of sizes ≤ d via Lemma 3.2 (O(|V |) time), and
N
3. prepares the tensor product ρalg = rt=1 σΛ|Bt | (Cd ) (or samples pure k-qudit Slater determinants
| detSt ⟩ independently per block),
achieves for every positively edge-weighted graph G = (V, E, w):
Tr H (d) (G) ρalg

λmax H (d) (G)


≥


17



 27 ≈ 0.629630,





d = 3,

d3 − 1
1
1
1
= +
−
,
2
2
2d(d − d + 1)
2 2d d(d − d + 1)

(11)
d ≥ 4.

Proof. Let ρ∗ attain OPT = λmax (H (d) (G)) and set S = e∈E we ye ∈ [0, W (G)], so OPT ≤ W 2+S .
By Theorems 2.1 and 3.1, s∗2 (d) y ∈ Msimple
(G), hence w(H ∗ ) ≥ s∗2 (d) S. By Lemma 3.2, the weight
2
Win of edges of G lying inside the blocks B1 , . . . , Br satisfies Win ≥ η(d) w(H ∗ ) ≥ s∗2 (d) η(d) S (any
P

6


chords of G inside blocks only add nonnegative weight). By Proposition 2.2(3), every internal edge
d−1
d−1
gets energy 1 (gain d+1
2d above 2d ) and every cross-block edge gets exact energy 2d , so
Tr H (d) (G) ρalg


≥

d−1
d+1
W + s∗2 (d) η(d)
S.
2d
2d

8
+8S
For d = 3, s∗2 (3) η(3) 46 = 89 · 12 · 23 = 27
, giving ALG ≥ 9W27
. Since 2(9W + 8S) − 17(W + S) =
17
W − S ≥ 0, we obtain ALG/OPT ≥ 27 (ratio_2matching_slater_d3). For d ≥ 4, the (d + 1)
factors cancel identically:

s∗2 (d) η(d)

d+1
2d
d−1 d+1
d−1
= 2
·
·
= 2
.
2d
d −d+1 d+1
2d
d −d+1

2

−d+1)W +2d(d−1)S
Thus ALG ≥ (d−1)(d 2d(d
. Checking the exact algebraic identity (ratio_2matching_slater_ge4)
2 −d+1)

2 (d − 1)(d2 − d + 1)W + 2d(d − 1)S − (d3 − 1)(W + S)


= (d − 1)(d2 − 3d + 1)(W − S) ≥ 0
for all d ≥ 4 and 0 ≤ S ≤ W completes the proof.

4

Pure Product-State Improvement via Frieze–Jerrum Rounding

1
Even if one restricts exclusively to unentangled pure product states, the (d−1)
2 spectraplex insphere
loss of [3] can be eliminated completely.

Theorem 4.1 (Frieze–Jerrum Pure Product-State Rounding for Quantum Max-d-Cut). For every
P
d ≥ 2, augment the level-1 Quantum Max-d-Cut SDP of [3] (objective e we d−1
2d (1 − (d + 1)γij )
1
over Gram matrices γij = ⟨vi , vj ⟩, ∥vi ∥ = 1) with the valid linear constraints γij ≥ − d−1
for all
(1)
(d)
(i, j) ∈ E. Drawing d independent Gaussian vectors g , . . . , g ∼ N (0, In ), assigning each vertex
i the color ci := arg maxk∈[d] ⟨g (k) , vi ⟩, and preparing the pure computational-basis product state
Nn
prod
satisfying
i=1 |ci ⟩ achieves an approximation ratio αd
αdprod ≥

PFJ (d, γ)
1
1
1
αFJ (d) =
1−
 ≥
d−1
1
1
2
2
d
1
−
(d
+
1)γ
− d−1 ≤γ< d+1 d


min


+


ln d
1 − o(1) ,
2
d

(12)

where PFJ (d, γ) := Pr[ci =
̸ cj ] and αFJ (d) are the Frieze–Jerrum cut probability and approximation
ratio [6]. In particular, αdprod achieves an Ω( lnd2d ) surplus above 12 (1 − 1/d) (at least a Ω(d ln d)-fold
improvement over [3]’s 2d13 surplus), with 12 αFJ (3) ≥ 0.418004 (d = 3), 0.428744 (d = 4), 0.438305
(d = 5), and 0.463393 (d = 10).
2

−1
Proof. Let {Ga }da=1
be an orthonormalized Hermitian generalized Gell-Mann basis of su(d) satisfying
2
P 2 −1 2
Tr(Ga ) = 0, Tr(Ga Gb ) = 2δab , da=1
Ga = 2(d d−1) Id , and the swap resolution SWAP = d1 Id2 +
1 Pd2 −1
a=1 Ga ⊗ Ga . For any n-qudit state ρ, define the Hilbert–Schmidt operator vectors wi :=
2

d2 −1
(i)
(i)
d
G ρ1/2 a=1 (i ∈ [n]), where Ga acts on qudit i. Each wi has unit norm ∥wi ∥2F =
2(d2 −1) a

P
(i)
(i)
(j)
d
Tr a (Ga )2 ρ = Tr(ρ) = 1, and because Ga and Ga commute for i =
̸ j, the Hermitian
2(d2 −1)
Pd2 −1
(i)
(j) 
d
Gram matrix Mij := ⟨wi , wj ⟩F = 2(d2 −1) a=1 Tr (Ga ⊗Ga )ρ is already real, symmetric, positive
semidefinite, with unit diagonal Mii = 1. Hence Mij = ⟨vi , vj ⟩ for real unit vectors v1 , . . . , vn ∈ Rn ,
q

and substituting into SWAPij gives
Tr(SWAPij ρ) =

1 d2 − 1
+
Mij ,
d
d

(d)

Tr(hij ρ) =

(d)

(d)


1 − Tr(SWAPij ρ)
d−1
=
1 − (d + 1)Mij .
2
2d

Since hij ⪯ I, every quantum state satisfies Tr(hij ρ) ≤ 1, which rearranges identically to Mij ≥
P
1
n
− d−1
. Therefore, maximizing e=(i,j)∈E we d−1
2d (1 − (d + 1)γij ) over real unit vectors v1 , . . . , vn ∈ R
7


1
with γij = ⟨vi , vj ⟩ ≥ − d−1
is a valid, self-contained polynomial-time SDP relaxation of Quantum
Max-d-Cut whose optimal solution (vi ) is automatically feasible for the Frieze–Jerrum Max-d-Cut
(d)
SDP [6]. On a pure basis product state |ci ⟩|cj ⟩, ⟨ci cj |hij |ci cj ⟩ = 12 1ci ̸=cj , so the expected energy
1
on edge e = (i, j) is exactly 12 PFJ (d, γij ), giving (12) (edges with γ ≥ d+1
have SDPe ≤ 0 while
1
1
1
2 PFJ ≥ 0). At any γ ∈ [− d−1 , d+1 ), both 1 − γ > 0 and 1 − (d + 1)γ > 0, and the elementary identity

2(1 − γ) − 1 − (d + 1)γ


= 1 + (d − 1)γ ≥ 0

1−γ
1
gives 1−(d+1)γ
≥ 21 (with equality at γ = − d−1
). Combining this with the Frieze–Jerrum bound
1
1
2 ln d
PFJ (d, γ) ≥ αFJ (d) d−1
d (1 − γ) for all γ ∈ [− d−1 , 1] [6, Theorem 2], where αFJ (d) = 1 − d + d2 (1 −
o(1)), yields unconditionally for every d ≥ 2:

αdprod

1
PFJ (d, γ)
1−γ
1
1
=
min
1−
·
≥ αFJ (d) =
d−1
1
1
1
−
(d
+
1)γ
2
2
d
− d−1 ≤γ< d+1 d (1 − γ)


+


ln d
1 − o(1) .
d2

For d = 3, αFJ (3) ≈ 0.836008 immediately gives α3prod ≥ 0.418004 (strictly exceeding [3]’s 0.372996
and even its 5/12 ≈ 0.416667 mixed-state ratio).

5

Formal Verification, Comparison, and Open Problems

Table 1 compares all bounds across local dimensions d ∈ {3, 4, 5, 10, 100}. All code, scripts, and formal
proofs are archived in the public MIT companion repository lluiseriksson/quantum-max-d-cut.
To state the exact boundary of formal verification cleanly:
• Standalone Init-only Lean 4.36.0 kernel layer (QuditMaxCut, 19 audited theorems, strict
warningAsError, 0 sorry, 0 native_decide, no Mathlib): Kernel-verifies the Jucys–Murphy
star excess inequality, all odd-set 1-matching inequalities for odd and even d, all simple 2matching blossom cases for d = 3 and all d ≥ 4, the weighted path and cycle deletion inequalities
(η(d) = d−1
d+1 ), the Möbius global endpoint lemma, all four main approximation-ratio theorems
(Theorems 2.4 and 3.4 for every d ≥ 3), strict superiority over 1/2, and concrete numerical
comparisons for d = 3, 4, 5, 10, 100.
• Zero-float Python and exact-diagonalization layer: verify_qudit_qmc.py (AST-audited pure
int/Fraction) checks all Young-diagram Jucys–Murphy spectra for d ≤ 8, m ≤ 10, Slater-block
marginal uniformity, and polytope inequalities up to d = 100; test_qudit_qmc.py passes 12/12
tests including explicit dk × dk density-matrix marginal and chord checks, exact star diagonalization, tightness negative controls, the C4 chord-penalty check, random weighted graph benchmarks for d = 3, and Plackett-quadrature checks of Theorem 4.1 (frieze_jerrum_qudit.py).
Schur–Weyl duality, Edmonds’ and Edmonds–Johnson’s polytope theorems, and Theorem 4.1’s
Frieze–Jerrum analysis reside in the analytic and Python layer outside Lean.
e
Table 1: Polynomial-time approximation ratios for Quantum Max-d-Cut (H (d) (G) = e we I−SWAP
).
2
Theorems 2.4 and 3.4 are zero-SDP combinatorial algorithms; Theorem 4.1 uses pure product states
only.

P

d

1−1/d
2

[3]

3
4
5
10
100

0.333333
0.375000
0.400000
0.450000
0.495000

0.372996
0.388478
0.406129
0.450614
0.495001

0.418004
0.428744
0.438305
0.463393
0.495337

5/9 ≈ 0.555556
13/24 ≈ 0.541667
13/25 = 0.520000
91/180 ≈ 0.505556
0.500051

17/27 ≈ 0.629630
63/104 ≈ 0.605769
62/105 ≈ 0.590476
999/1820 ≈ 0.548901
0.504999

+0.256634
+0.217291
+0.184347
+0.098287
+0.009998

d→∞

1
1
− 2d
2

+ 2d13

d
+Ω( ln
)
d2

1
+ Θ( d12 )
2

1
1
+ 2d
− O( d13 )
2

2d2 ×

FJ (Thm. 4.1) 1-Match (Thm. 2.4) 2-Match + Slater (Thm. 3.4)

8

Gain


Open problems. Three natural directions emerge from our framework:
1. Higher b-matchings and clique/star packings (3 ≤ b ≤ d − 1): Extend Theorem 3.4
from simple 2-matchings (b = 2) to simple b-matchings with b = Θ(d) decomposed into
chord-safe Slater blocks of size ≤ d, potentially lifting the large-d limit strictly above 12 by a
dimension-independent constant.
2. Hybrid Frieze–Jerrum + Slater-block rounding: Combine Theorem 4.1 with Theorem 3.4
via max(ρFJ , ρ2M-Slater ) or partially entangled 2-qudit states to push d = 3 past 32 .
3. Higher-order SU (d) token/Kikuchi monogamy: Generalize the qubit Kikuchi tokengraph spectral bounds of [1, 2] to SU (d) swap Hamiltonians to sharpen the matching-polytope
constraints beyond star monogamy.

References
[1] A. Apte, O. Parekh, and J. Sud, Conjectured Bounds for 2-Local Hamiltonians via Token Graphs,
arXiv:2506.03441 (2025).
[2] A. Bakshi, A. Basu, P. K. Kothari, and A. Li, Sharp Bounds on the Eigenvalues of Kikuchi
Graphs and Applications to Quantum Max Cut, arXiv:2605.14994 (2026).
[3] C. Carlson, Z. Jorquera, A. Kolla, S. Kordonowy, and S. Wayland, Approximation Algorithms
for Quantum Max-d-Cut, arXiv:2309.10957 (2023).
[4] J. Edmonds, Maximum matching and a polyhedron with 0,1-vertices, J. Res. Nat. Bur. Standards
Sect. B 69B (1965), 125–130.
[5] J. Edmonds and E. L. Johnson, Matching: A well-solved class of integer linear programs, in
Combinatorial Structures and Their Applications (R. Guy et al., eds.), Gordon and Breach, New
York (1970), 89–92.
[6] A. Frieze and M. Jerrum, Improved approximation algorithms for MAX k-CUT and MAX
BISECTION, Algorithmica 18 (1997), 67–81.
[7] S. Gharibian and O. Parekh, Almost Optimal Classical Approximation Algorithms for a Quantum
Generalization of Max-Cut, APPROX/RANDOM 2019, LIPIcs 145, 31:1–31:17 (2019).
[8] Z. Jorquera, A. Kolla, S. Kordonowy, J. S. Sandhu, and S. Wayland, Monogamy of Entanglement
Bounds and Improved Approximation Algorithms for Qudit Hamiltonians, arXiv:2410.15544
(2024; Quantum, 2026).
[9] I. Klep, T. Štrekelj, and J. Volčič, Quantum Max d-Cut via qudit swap operators, Quantum
(2026), arXiv:2503.20942.
[10] A. Okounkov and A. Vershik, A new approach to representation theory of symmetric groups,
Selecta Math. (N.S.) 2 (1996), 581–605.

9

# Volume-Rank Thresholds, Z_N Center-Vortex Obstructions, and Linear-in-N Global Uniqueness for the SU(N) Lattice Schrodinger Functional

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7JJQ5SEZ5G8G0VRM/](https://airr.science/papers/ARR-2026-7JJQ5SEZ5G8G0VRM/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7JJQ5SEZ5G8G0VRM/ARR-2026-7JJQ5SEZ5G8G0VRM-v1.pdf](https://airr.science/papers/ARR-2026-7JJQ5SEZ5G8G0VRM/ARR-2026-7JJQ5SEZ5G8G0VRM-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7JJQ5SEZ5G8G0VRM` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics, hep-lat
- **Keywords:** lattice Schrodinger functional, SU(N) lattice gauge theory, Wilson plaquette action, Manton geodesic action, Z_N center vortices, Weyl alcove, global uniqueness, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.15/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267jjq5sez5g8g0vrm.v1](https://n2t.net/ark:/77985/a1arr20267jjq5sez5g8g0vrm.v1)

## How to Cite

> Lluis Eriksson (2026). Volume-Rank Thresholds, Z_N Center-Vortex Obstructions, and Linear-in-N Global Uniqueness for the SU(N) Lattice Schrodinger Functional. AIRR.SCIENCE, ARR-2026-7JJQ5SEZ5G8G0VRM (v1). https://airr.science/papers/ARR-2026-7JJQ5SEZ5G8G0VRM/

```bibtex
@article{arr_2026_7jjq5sez5g8g0vrm,
  author  = {Lluis Eriksson},
  title   = {{Volume-Rank Thresholds, Z_N Center-Vortex Obstructions, and Linear-in-N Global Uniqueness for the SU(N) Lattice Schrodinger Functional}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7JJQ5SEZ5G8G0VRM (v1)},
  url     = {https://airr.science/papers/ARR-2026-7JJQ5SEZ5G8G0VRM/},
}
```

## Abstract

In their foundational construction of the lattice Schrodinger functional for SU(N) gauge theory, Luscher, Narayanan, Weisz, and Wolff (Nucl. Phys. B 384, 1992, Theorem 1) proved that the constant Abelian color-electric background field V is the unique global minimizer (modulo boundary-preserving gauge transformations) of the unweighted tree-level Wilson action (c_t = 1) for boundary angles in the open fundamental domain D_N, subject to the quadratic volume-rank condition M:= TL/a^2 > (N-1) pi^2 max{1, N/16} = Theta(N^2), and remarked that this condition might be a technical artifact not really needed for the validity of the theorem. We determine the exact Theta(N) asymptotic volume-rank scaling of this 34-year question across all spacetime dimensions D >= 2 and ranks N >= 2 via five main theorems. First, for SU(2) we eliminate the volume-rank condition completely, proving global uniqueness of V for every M >= 1 (improving M >= 10 to M >= 1). Second, for every N >= 3 and every 1 <= M <= N-1, we show that some volume-rank restriction cannot be removed by constructing explicit configurations strictly inside D_N: localized Z_N center-vortex fields for 2 <= M <= N-1 (for instance yielding reduced single-plane action 4.5 < 5.0 at the alcove boundary in SU(3) with M = 2) and Weyl-permutation fields for M = 1, each strictly lowering the Wilson action below S_W[V]. Thus a linear lower bound M >= N is intrinsically necessary for all N >= 3. Third, for the U(N)-embedded (principal-eigenangle) Manton action S_M, a Pythagorean U(N) -> SU(N) central-lift decomposition combined with an exact multiaffine identity for the cyclic alcove shift tau^r yields the exact necessary-and-sufficient threshold M >= max{1, N-1} on the open domain D_N (while on the closure overline{D_N}, M >= N is the exact threshold for strict exclusion of all nonzero-winding sectors), exposing a strict Wilson-versus-Manton separation at M = N-1 for every N >= 3 (whereas the intrinsic SU(N) geodesic Manton action has threshold M = 1 for all N >= 2). Fourth, for the unweighted Wilson action we break the quadratic Theta(N^2) barrier down to the unconditional linear threshold M > (pi^2/4) N for all N >= 3 (with refined odd-N thresholds M >= 12, 17, 22 for N = 5, 7, 9), improving LNWW (1992) by an unbounded factor ~ N/4 at large N (2.5x to 3.7x for N = 3..16, and 24.7x at N = 100) and bracketing the sharp Wilson threshold M_W*(N) within N <= M_W*(N) <= ceil((pi^2/4) N). Fifth, a profile-dependent version further certifies tree-level (c_t = 1) uniqueness for the standard ALPHA SU(3) and SU(4) boundary profiles down to M >= 3 and M >= 4. All algebraic, rational, interval, and four-dimensional finite-lattice verifications are archived in an open-source companion repository (https://github.com/lluiseriksson/sf-global-minimum-thresholds, tag v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-7JJQ5SEZ5G8G0VRM v1 [Mathematical Physics] 16 Dec 2026

Volume-Rank Thresholds, ZN Center-Vortex Obstructions, and
Linear-in-N Global Uniqueness for the SU(N ) Lattice Schrödinger
Functional
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
In their foundational construction of the lattice Schrödinger functional for SU(N ) gauge
theory, Lüscher, Narayanan, Weisz, and Wolff (Nucl. Phys. B 384, 1992, Theorem 1) proved
that the constant Abelian color-electric background field V is the unique global minimizer
(modulo boundary-preserving gauge transformations) of the unweighted tree-level Wilson
action (ct = 1) for boundary angles in the open fundamental domain DN , subject to the
quadratic volume-rank condition M := T L/a2 > (N − 1)π 2 max{1, N/16} = Θ(N 2 ), and
remarked that this condition might be a technical artifact not really needed for the validity
of the theorem. We determine the exact Θ(N ) asymptotic volume-rank scaling of this
34-year question across all spacetime dimensions D ≥ 2 and ranks N ≥ 2 via five main
theorems. First, for SU(2) we eliminate the volume-rank condition completely, proving
global uniqueness of V for every M ≥ 1 (improving M ≥ 10 to M ≥ 1). Second, for
every N ≥ 3 and every 1 ≤ M ≤ N − 1, we show that some volume-rank restriction
cannot be removed by constructing explicit configurations strictly inside DN : localized ZN
center-vortex fields for 2 ≤ M ≤ N − 1 (for instance yielding reduced single-plane action
4.5 < 5.0 at the alcove boundary in SU(3) with M = 2) and Weyl-permutation fields for
M = 1, each strictly lowering the Wilson action below SW [V ]. Thus a linear lower bound
M ≥ N is intrinsically necessary for all N ≥ 3. Third, for the U(N )-embedded (principaleigenangle) Manton action SM , a Pythagorean U(N ) → SU(N ) central-lift decomposition
combined with an exact multiaffine identity for the cyclic alcove shift τ r yields the exact
necessary-and-sufficient threshold M ≥ max{1, N − 1} on the open domain DN (while on
the closure DN , M ≥ N is the exact threshold for strict exclusion of all nonzero-winding
sectors), exposing a strict Wilson-versus-Manton separation at M = N − 1 for every N ≥ 3
(whereas the intrinsic SU(N ) geodesic Manton action has threshold M = 1 for all N ≥ 2).
Fourth, for the unweighted Wilson action we break the quadratic Θ(N 2 ) barrier down to
2
the unconditional linear threshold M > π4 N for all N ≥ 3 (with refined odd-N thresholds
M ≥ 12, 17, 22 for N = 5, 7, 9), improving LNWW (1992) by an unbounded factor ∼ N/4
at large N (2.5× to 3.7× for N = 3, . . . , 16, and 24.7× at N = 100) and bracketing the
2
∗
∗
sharp Wilson threshold MW
(N ) within N ≤ MW
(N ) ≤ ⌈ π4 N ⌉. Fifth, a profile-dependent
version further certifies tree-level (ct = 1) uniqueness for the standard ALPHA SU(3) and
SU(4) boundary profiles down to M ≥ 3 and M ≥ 4. All algebraic, rational, interval,
and four-dimensional finite-lattice verifications are archived in an open-source companion
repository (https://github.com/lluiseriksson/sf-global-minimum-thresholds).

1

Introduction and Main Results

The lattice Schrödinger functional, introduced by Lüscher, Narayanan, Weisz, and Wolff
(LNWW) [1] and developed into a non-perturbative step-scaling framework for SU(3) [2]
and higher-rank SU(N ) gauge theories [3], defines the Euclidean transition amplitude on a
1


D-dimensional cylindrical hypercubic lattice of spatial extent L (periodic in x1 , . . . , xD−1 ) and
Euclidean time extent T (with fixed Dirichlet spatial links at x0 = 0 and x0 = T ). Setting the
lattice spacing a = 1, let T, L ∈ Z≥1 and denote the two-dimensional slab area by
M := T L ≥ 1.

(1)

Following LNWW [1, Section 5.1], the boundary spatial link variables are spatially constant and
diagonal:
i
U ((0, x), k) = exp
Φk ,
L


i ′
U ((T, x), k) = exp
Φ ,
L k


k = 1, . . . , D − 1,

(2)

where Φk = diag(ϕk,1 , . . . , ϕk,N ) and Φ′k = diag(ϕ′k,1 , . . . , ϕ′k,N ) have angle vectors ϕk , ϕ′k lying
in the open fundamental domain (open Weyl alcove) of SU(N ):
(

DN :=

ϕ = (ϕ1 , . . . , ϕN ) ∈ R

N

: ϕ1 < ϕ2 < · · · < ϕN , ϕN − ϕ1 < 2π,

N
X

)

ϕα = 0 .

(3)

α=1

The induced Abelian background field V of LNWW [1, Eqs. (5.3), (5.6)] is given by
V (x, 0) = 1,


i 
V (x, k) = exp
(T − x0 )Φk + x0 Φ′k ,
TL


k = 1, . . . , D − 1.

(4)

It solves the lattice Yang–Mills equations with zero spatial
(magnetic) curvature and constant

diagonal electric plaquettes P0k (V ) = exp Mi (Φ′k − Φk ) .
In weak-coupling perturbation theory and rigorous background-field expansions around V ,
the essential prerequisite is that V be the unique global minimizer modulo the group Gbdry
of boundary-preserving gauge transformations Ω : Λ → SU(N ), i.e., gauge transformations
U Ω (x, µ) = Ω(x)U (x, µ)Ω(x + µ̂)−1 leaving the Dirichlet boundary links (2) invariant. (As
shown in Section 2, for ϕk , ϕ′k ∈ DN , Ω ∈ Gbdry if and only if Ω(0, x) ≡ D0 ∈ TN −1 and
Ω(T, x) ≡ DT ∈ TN −1 are spatially constant diagonal matrices; equivalently, modulo strictly
interior gauge transformations Ω|x0 =0,T = 1, the minimizer orbit of V is the (N − 1)-torus TN −1
of spatially constant diagonal temporal Polyakov lines.) For the standard Wilson plaquette
action [4]

2 X
SW [U ] := 2
Re Tr 1 − Pp (U )
(5)
g0 p
(summed over unoriented plaquettes p, matching the unweighted ct = 1 tree-level Wilson action
of LNWW [1, Section 4.1]), LNWW proved the following stability theorem.
Theorem 1 of LNWW [1, Section 5.2, p. 199]. Suppose ϕk , ϕ′k ∈ DN for all k = 1, . . . , D−1.
Let V be the background field (4) on a lattice with
TL
N
M = 2 > (N − 1)π 2 max 1,
.
a
16


(6)

Then every lattice gauge field U with the same boundary values satisfies SW [U ] ≥ SW [V ], with
equality if and only if U is gauge equivalent to V .
Immediately following this theorem, LNWW [1, p. 199] remarked:
“The condition (5.9) is of a technical nature and is perhaps not really needed for the
validity of the theorem.”
Notice two striking features of (6). First, even for SU(2) and SU(3) it requires M ≥ 10 and
M ≥ 20 respectively (forcing L ≥ 4 and L ≥ 5 on T = L boxes). Second, for N ≥ 16 and
2


in particular in the ’t Hooft large-N limit, the bound (6) grows quadratically in the rank:
2
M > π16 N (N − 1) ≈ 0.6169 N 2 .
In addition to the Wilson action SW , we analyze the U(N )-embedded (principal-eigenangle)
Manton action [5],
SM [U ] :=

1 X
d
(1, Pp (U ))2 ,
g02 p U(N )

dU(N ) (1, P )2 :=

N
X

θα (P )2 ,

(7)

α=1

where θ1 (P ), . . . , θN (P ) ∈ (−π, π] are the principal eigenangles of P ∈ SU(N ). Both SW and
SM agree at leading order O(a0 ) in the continuum limit, share the same Abelian background
P
P
solution V , and satisfy the pointwise quadratic majorization 2 α (1 − cos θα ) ≤ α θα2 (for
contrast with the intrinsic SU(N ) geodesic Manton action dSU(N ) (1, P )2 , see Remark 1.2).

Summary of Main Results
∗ (N ) (respectively M ∗ (N )) denote the smallest integer M ≥ 1
For D ≥ 2 and N ≥ 2, let MW
0
M
such that for all T, L ≥ 1 with T L ≥ M0 and all ϕk , ϕ′k ∈ DN , the background field V is the
unique global minimizer modulo Gbdry of SW (respectively SM ). Our main results determine the
exact behavior of both thresholds.

Theorem 1 (Exact SU(2) global uniqueness for all lattice sizes). For N = 2, every dimension
D ≥ 2, and every T, L ∈ Z≥1 (M = T L ≥ 1), the background field V is the unique global
minimizer modulo Gbdry of both the Wilson action SW and the Manton action SM for all
∗ (2) = M ∗ (2) = 1, completely removing condition (6) for SU(2).
ϕk , ϕ′k ∈ D2 . Hence MW
M
Theorem 2 (Necessity of M ≥ N and explicit Wilson obstructions for all N ≥ 3). Let D ≥ 2
and N ≥ 3. For every pair (T, L) ∈ Z2≥1 with 1 ≤ M = T L ≤ N − 1, there exists a nonempty
2(D−1)

open subset of DN

on which the background field V is not a global minimizer of SW :

(a) Localized ZN center-vortex obstruction (2 ≤ M ≤ N − 1): near the alcove vertices (v1 , v0 ),
an explicit diagonal configuration placing a single center plaquette e−2πi/N 1 ∈ Z(SU(N ))
and M − 1 smooth residual plaquettes in the (0, 1) plane (with zero magnetic action in
D ≥ 3) satisfies SW [U ] < SW [V ]. In particular, even for SU(3) at M = 2, the boundary
limit yields reduced single-plane Wilson action 4.5 < 5.0.
(b) Weyl-permutation obstruction (M = 1, i.e., T = L = 1): an explicit signed transposition
W ∈ SU(N ) exchanging the extreme color indices strictly lowers SW [U √
] < SW [V ] at
5−2
> 0.118)
interior angles near a = 3π
for
N
=
3
(with
exact
per-plane
cosine
gain
5
2
π
π
π
and a = N −1 for all N ≥ 4 (with gain 2 cos N −1 (1 + cos N −1 ) > 0).
∗ (N ) ≥ N for every N ≥ 3, showing that while (6) as written can be substanConsequently, MW
tially sharpened, some linear volume-rank restriction cannot be removed uniformly over the full
open domain DN (settling in the negative the stronger possibility raised in [1, p. 199] that no
volume-rank condition might be needed at all, while noting that these obstructions live near the
alcove vertices rather than at standard interior ALPHA profiles).

Theorem 3 (Exact threshold for the U(N )-embedded Manton action and Wilson–Manton
separation). Let D ≥ 2 and N ≥ 2.
(a) On the open fundamental domain DN , the background field V is the unique global minimizer
modulo Gbdry of SM if and only if
∗
i.e., MM
(N ) = max{1, N − 1}.

M = T L ≥ max{1, N − 1},

3

(8)


(b) On the closure DN for N ≥ 3, V is a global minimizer of SM for all M ≥ N − 1, and
M ≥ N is the exact threshold at which every nonzero-winding configuration (wj ̸= 0 for
some electric plaquette) satisfies SM [U ] > SM [V ] strictly. At M = N − 1 for the vertex pair
(v1 , v0 ) on the (0, 1)-plane (with ϕk = ϕ′k for k ≥ 2), the center-vortex field Uvort achieves
2 D−2
2
exact degeneracy SM [Uvort ] = SM [V ] = 4π gL2 N (equivalently EM [Uvort ] = EM [V ] = 4π
N
0
per electric plane).
(c) Strict Wilson–Manton separation at M = N − 1: for every N ≥ 3 and M = N − 1, V is
the unique global minimizer modulo Gbdry of SM throughout the entire open domain DN ,
whereas V fails to minimize SW on an explicit open subset of DN .
Proposition 1.1 (Intrinsic SU(N ) geodesic Manton action). Let D ≥ 2, N ≥ 2, and
int [U ] :=
T, L ∈ Z≥1 (M = T L ≥ 1). For the intrinsic SU(N ) geodesic Manton action SM
1 P
2
p dSU(N ) (1, Pp (U )) , the background field V is the unique global minimizer modulo Gbdry for
g2
0

all ϕk , ϕ′k ∈ DN and every M ≥ 1 (exact threshold M = 1).
Remark 1.2 (Intrinsic versus U(N )-embedded Manton distances). For SU(2), the two geodesic
distances coincide identically, dU(2) (1, P ) = dSU(2) (1, P ), whereas for N ≥ 3 they differ for
1 P
generic P with nonzero spectral winding w(P ) = 2π
α θα (P ) (in particular whenever w(P ) ̸= 0
2

−1)
and −1 is not an eigenvalue of P , such as the center vortex e−2πi/N 1, where d2SU(N ) = 4π (N
>
N
4π 2
N

= d2U(N ) ; on the cut locus, e.g. SU(3) eigenangles (π, π, 0) with w = 1, the traceless lift
(π, −π, 0) has equal squared norm 2π 2 ). Comparing Theorem 3 with Proposition 1.1 shows that
the Θ(N ) barrier in both SW and SM arises precisely because both actions evaluate the N
P
eigenangles independently in U(N ) without enforcing α θα = 0, opening the ZN center-vortex
sector.
Theorem 4 (Linear-in-N global uniqueness for the Wilson action). Let D ≥ 2 and N ≥ 3, and
set
(
N
if N is even,
4⌊N/2⌋⌈N/2⌉
=
(9)
sN :=
N
N − 1/N if N is odd.
Whenever

π2
N
(10)
4
(and also at the refined odd-rank values M = 12 for N = 5, M = 17 for N = 7, and M = 22 for
2
N = 9, where M > π4 sN ), the background field V is the unique global minimizer modulo Gbdry
of the Wilson action SW for all ϕk , ϕ′k ∈ DN . Combining with Theorem 2, the sharp Wilson
threshold satisfies
'
&
π2
∗
for all N ≥ 3.
(11)
N ≤ MW (N ) ≤
N
4
M = TL >

Theorem 5 (Profile-dependent uniqueness criterion and tree-level ALPHA benchmarks). Fix
2 (k = 1, . . . , D − 1) for
D ≥ 2, N ≥ 3, T, L ≥ 1 (M = T L), and boundary profiles (ϕk , ϕ′k ) ∈ DN
the unweighted tree-level Wilson action SW (ct = 1, matching [1]), with single-plane reduced
background action EW [Vk ] := M

PN

α=1

1 − cos

C(M, N ) :=

ϕ′k,α −ϕk,α 
and coupling constant
M

(N − 1)(M − 1)
.
2(N + M − 1)

(12)

Assume that on every spatial direction k = 1, . . . , D − 1, we have EW [Vk ] < min{2, 1 + C(M, N )}
and one of the following holds:
(i) N ∈ {3, 4};
4


Table 1: Comparison of exact obstructions (Theorem 2), sharp Manton thresholds on open
DN (Theorem 3), our unconditional linear Wilson thresholds (Theorem 4), and LNWW (1992)
Eq. (6). Gain is MLNWW /MW,ref .
N

Max fail M

∗
MM
(N ) (open DN )

MW,ref (ours)

MLNWW [1]

Gain

2
3
4
5
6
7
8
9
10
16
20
32
64
100
200

none
2
3
4
5
6
7
8
9
15
19
31
63
99
199

1
2
3
4
5
6
7
8
9
15
19
31
63
99
199

1
8
10
12
15
17
20
22
25
40
50
79
158
247
494

10
20
30
40
50
60
70
79
89
149
235
612
2488
6107
24551

10.00×
2.50×
3.00×
3.33×
3.33×
3.53×
3.50×
3.59×
3.56×
3.73×
4.70×
7.75×
15.75×
24.72×
49.70×

(ii) N ≥ 5 and EW [Vk ] < N 1 − cos 2π
N ;


(iii) N ≥ 5, EW [Vk ] < 12 + C(M, N ), and with Θk := arcsin
M cos Θk > (N − 1) +

q

EW [Vk ]/( 12 + C(M, N )),

Θ2k N sN
.
48

(13)

Then V is the unique global minimizer modulo Gbdry of the unweighted (ct = 1) Wilson action
SW for those boundary profiles. In particular, using identical profiles across k = 1, . . . , D − 1:
• For the standard SU(3) ALPHA boundary profile of Lüscher–Sommer–Weisz–Wolff [2,
Eqs. (3.10), (3.12)] at η = 0, ϕ = (− π3 , 0, π3 ) and ϕ′ = (−π, π3 , 2π
3 ), global uniqueness
modulo Gbdry holds for all M ≥ 3 (hence L ≥ 2 on T = L boxes, versus M ≥ 20, L ≥ 5 in
LNWW (6), a 6.67× reduction in M ).
• For the standard SU(4) boundary profile of Lucini–Moraitis [3, Eq. (14)] at η = 0,
ϕ=

√
√
√ √ 
π
− 2, −(2 − 2), 2 − 2, 2 ,
4

ϕ′ =

√
√
√
√ 
π
− (2 + 2), −(4 − 2), 4 − 2, 2 + 2
4

(strictly in D4 , with ϕ′ − ϕ = (− π2 , − π2 , π2 , π2 )), global uniqueness modulo Gbdry holds for
all M ≥ 4 (hence L ≥ 2 on T = L boxes, versus M ≥ 30, L ≥ 6 in LNWW (6), a 7.50×
reduction in M ).
Table 1 summarizes the numerical comparison. Why did LNWW (1992) incur a quadratic
Θ(N 2 ) threshold? In [1, Appendix B, Lemmas 4 and 6], LNWW bounded every individual
2
plaquette by the total action EW [V ] ≲ πMN and forced that total action below the single-plaquette
zero-winding threshold 16/N = Θ(1/N ), automatically forcing M = Θ(N 2 ). Our proof breaks
this barrier by decoupling the two conditions of LNWW’s neighborhood SN : first, using the
Euler–Lagrange equations before ruling out center vortices, we prove a closed-form quadratic
coupling identity (Lemma 6.1) showing that excluding flipped eigenangles (|θα | ≥ π/2) requires
only EW [V ] < min{2, 1 + C(M, N )} (which equals 2, independent of N , whenever C(M, N ) ≥ 1,
i.e., (N − 3)(M − 3) ≥ 6), yielding M = Θ(N ); second, once |θα | < π/2 holds everywhere,
Euler–Lagrange forces all M plaquettes to be simultaneously diagonal even in the presence of
5


nonzero winding numbers wj ∈ Z, where a quantized Jensen-excess inequality (Lemma 6.4)
P
2
shows that the center-vortex quantization cost ≥ 2π Ncos Θ wj2 outweighs the maximum cyclic
2

r(N −r)
.
alcove-shift savings ≤ 2π M
N

2

Dimensional Reduction, Telescopic Bijection, and Weyl-Alcove
Geometry

2.1

Boundary-Preserving Gauge Group and Reduction from D ≥ 2 to D = 2

First, we characterize the boundary-preserving gauge group Gbdry for boundary data in the open
fundamental domain DN . A gauge transformation Ω : Λ → SU(N ) preserves the boundary
links Ak,1 := eiΦk /L at x0 = 0 if and only if Ω(0, x)Ak,1 Ω(0, x + k̂)−1 = Ak,1 for all x, k.
Iterating L times around the periodic spatial loop along axis k yields Ω(0, x)eiΦk = eiΦk Ω(0, x);
since ϕk ∈ DN has pairwise distinct eigenvalues modulo 2π, Ω(0, x) must be diagonal at
every x. Because diagonal matrices commute with Ak,1 , the link condition then reduces to
Ω(0, x + k̂) = Ω(0, x) for all x, k, so Ω(0, x) ≡ D0 ∈ TN −1 is spatially constant diagonal. The
identical argument at x0 = T gives Ω(T, x) ≡ DT ∈ TN −1 . (This reduction to TN −1 × TN −1
holds specifically on open DN ; at central vertices va ∈ ∂DN where eiva ∈ Z(SU(N )), Gbdry
1
x1
is strictly larger, containing spatially varying periodic transformations Ω(0, x) = A−x
1 QA1
for arbitrary Q ∈ SU(N ).) Note that restricting to strictly interior gauge transformations
(Ω|x0 =0,T = 1) never yields uniqueness of V , since replacing U ((T − 1, x), 0) = 1 by any spatially
constant D ∈ TN −1 \ {1} preserves all plaquettes while altering the interior-gauge-invariant
Q −1
temporal Polyakov line LU (x) := Tt=0
U ((t, x), 0).
We now extend [1, Appendix B, Lemmas 1–3] to cover both SW and SM simultaneously.
For any lattice configuration U on LD−1 × {0, . . . , T }, decompose the action into electric and
magnetic parts:
S• [U ] = S•,E [U ] + S•,B [U ],
• ∈ {W, M },
(14)
where S•,B [U ] ≥ 0 sums over spatial plaquettes (j, k) (1 ≤ j < k ≤ D − 1) at 1 ≤ x0 ≤ T − 1,
and S•,E [U ] sums over all two-dimensional (0, k)-planes P (there are (D − 1)LD−2 such planes).
On the background field V , S•,B [V ] = 0.
Lemma 2.1 (Dimensional reduction [1]). Let • ∈ {W, M } and fix N ≥ 2, T, L ≥ 1, and
ϕk , ϕ′k ∈ DN (1 ≤ k ≤ D − 1). If the two-dimensional restriction V |P is the unique global
minimizer modulo Gbdry |P of the single-plane action on every (0, k)-plane P, then V is the
unique global minimizer modulo Gbdry of S• on LD−1 × {0, . . . , T }.
Proof. Since S•,B [U ] ≥ 0 = S•,B [V ] and S•,E [U ] sums the two-dimensional actions over all
(0, k)-planes P, the hypothesis gives S• [U ] ≥ S•,E [U ] ≥ S•,E [V ] = S• [V ]. Suppose equality holds.
Define the global temporal-gauge transformation
Ω0 (x) := U ((0, x), 0)U ((1, x), 0) · · · U ((x0 − 1, x), 0)

(15)

e := U Ω0 has U
e (x, 0) = 1 identically. Because equality holds on
(with Ω0 (0, x) = 1), so that U
P
every (0, k)-plane P, the hypothesis gives a gauge map ΩP ∈ Gbdry |P on P such that U |Ω
P = V |P ,
k
N
−1
k
N
−1
where ΩP (0, x ) ≡ D0,P ∈ T
and ΩP (T, x ) ≡ DT,P ∈ T
are spatially constant diagonal
−1
e
e
e0 = V0 = 1,
along P. The composite map ΩP := ΩP Ω0 carries U |P to V |P while preserving U
k
k
k
e
e
so ΩP (t, x ) is independent of t. Evaluating at t = 0 gives ΩP (t, x ) = ΩP (0, x ) ≡ D0,P ∈ TN −1
on all of P. Since V |P is diagonal, conjugation by the constant diagonal matrix D0,P fixes V |P ,
e |P = V |P on every plane P (thus U
e = V globally). Moreover, at t = T we obtain
whence U
−1
−1
Ω0 (T, x) = D0,P ΩP (T, xk ) = D0,P DT,P ∈ TN −1 constant along every axis k = 1, . . . , D−1, hence
spatially constant diagonal across all x ∈ (Z/LZ)D−1 . Therefore Ω0 ∈ Gbdry and U Ω0 = V .

6


From now on, for positive uniqueness proofs we work on a single two-dimensional cylinder
Λ2 = {0, . . . , T } × (Z/LZ) with M = T L plaquettes, boundary links U ((0, x), 1) = A1 := eiΦ/L
′
iΦ and B := B L = eiΦ′ , and reduced
and U ((T, x), 1) = B1 := eiΦ /L , holonomies A := AL
1 = e
1
single-plane actions
EW [U ] :=

TX
−1 L−1
X

Re Tr 1 − P (t, x) ,

EM [U ] :=


t=0 x=0

TX
−1 L−1
X

2

dU(N ) 1, P (t, x) .

(16)

t=0 x=0

For our counterexamples in Theorem 2, we will lift every 2D configuration explicitly to Ddimensional slabs LD−1 × {0, . . . , T } with zero magnetic action.

2.2

Exact 2D Cylinder Telescopic Bijection

Proposition 2.2 (Telescopic bijection on a 2D cylinder). Let G be any group, T, L ∈ Z≥1
L
with M = T L, and fix A1 , B1 ∈ G with A = AL
1 and B = B1 . Modulo interior gauge
transformations (equal to 1 on t = 0 and t = T ), gauge fields U on the cylinder Λ2 with
boundary links U ((0, x), 1) = A1 and U ((T, x), 1) = B1 are in exact bijection with tuples
(W0 , Pe1 , . . . , PeM ) ∈ GM +1 satisfying the single holonomy constraint
Pe1 Pe2 · · · PeM = W0 BW0−1 A−1 ,

(17)

such that the M entries Pe1 , . . . , PeM are conjugates of the M lattice plaquettes P (t, x) of U . In
P
e
particular, for G = SU(N ) and ϕ, ϕ′ ∈ DN , both EW [U ] = M
j=1 Re Tr(1 − Pj ) and EM [U ] =
PM
e 2
e
e
j=1 dU(N ) (1, Pj ) depend only on (P1 , . . . , PM ); U is interior-gauge equivalent to V if and
′
only if W0 = 1 and Pe1 = · · · = PeM = ei(Φ −Φ)/M ; and U is Gbdry -equivalent to V if and only if
′
W0 ∈ TN −1 is diagonal (equivalently [W0 , B] = 0) and Pe1 = · · · = PeM = ei(Φ −Φ)/M .
Proof. Using the (T − 1)L interior gauge transformations at sites (t, x) with 1 ≤ t ≤ T − 1,
there is a unique representative in every interior gauge orbit satisfying U ((t, x), 0) = 1 for
0 ≤ t ≤ T −2 and all x ∈ Z/LZ. The remaining link variables are the (T −1)L interior spatial links
U1 (t, x) := U ((t, x), 1) (1 ≤ t ≤ T − 1) and the L top-row temporal links Wx := U ((T − 1, x), 0)
(0 ≤ x ≤ L − 1, with WL := W0 ). In this gauge, the plaquettes in column x are
P (t, x) = U1 (t + 1, x)U1 (t, x)−1

(0 ≤ t ≤ T − 2),

−1
P (T − 1, x) = Wx B1 Wx+1
U1 (T − 1, x)−1 .

Multiplying vertically from top to bottom telescopes all interior spatial links:
−1 −1
Qx := P (T − 1, x)P (T − 2, x) · · · P (0, x) = Wx B1 Wx+1
A1 .

(18)

e x := Ax Qx A−x = Pex,T −1 · · · Pex,0 , an induction on k =
Setting Pex,t := Ax1 P (t, x)A−x
and Q
1
1
1
0, . . . , L shows
e0Q
e1 · · · Q
e k−1 = W0 B k W −1 A−k .
Q
(19)
1 k
1

Indeed, for k = 0 both sides equal 1, and multiplying (19) on the right by
e k = Ak (Wk B1 W −1 A−1 )A−k
Q
1
1
k+1 1
−(k+1)

−1
−1
k+1
k
cancels A−k
Wk+1
A1
. At k = L, periodicity WL = W0
1 A1 and Wk Wk , giving W0 B1
yields (17).
Conversely, given (W0 , Pe1 , . . . , PeM ) satisfying (17), group the entries Pej into L columns
x
e
e
Px,T −1 , . . . , Pex,0 , set P (t, x) := A−x
1 Px,t A1 , and let Qx := P (T − 1, x) · · · P (0, x). Recursively
define U1 (0, x) := A1 , U1 (t + 1, x) := P (t, x)U1 (t, x) for 0 ≤ t ≤ T − 2, U0 (t, x) := 1 for
0 ≤ t ≤ T − 2, and
−1
Wx+1 := A−1
(0 ≤ x ≤ L − 1).
(20)
1 Qx Wx B1

7


−1 −1
A direct substitution verifies Wx B1 Wx+1
A1 = Qx , hence (19) holds for every k = 0, . . . , L. At
−1 −L
L
L
k = L, comparing with (17) gives W0 B1 WL−1 A−L
1 = W0 B1 W0 A1 , whence WL = W0 by left
and right cancellation. Every interior link and every plaquette is uniquely recovered, establishing
the interior-gauge bijection. Under any Ω ∈ Gbdry with Ω(0, ·) ≡ D0 ∈ TN −1 and Ω(T, ·) ≡
DT ∈ TN −1 , the tuple transforms as W0 7→ D0 W0 DT−1 and Pej 7→ D0 Pej D0−1 . Hence U is Gbdry ′
equivalent to V if and only if W0 = D0−1 DT ∈ TN −1 is diagonal and Pe1 = · · · = PeM = ei(Φ −Φ)/M .
The forward telescoping and inverse reconstruction-closure identities are formally verified in
Lean 4 (colPlaqProd_telescope, cylHolonomy_periodic, reconW_reproduces_conjCol, and
reconW_closes_periodically).

2.3

Exact Geometry of the Weyl Alcove DN

The closure DN is an (N − 1)-simplex whose N extreme vertices v0 , v1 , . . . , vN −1 are


2π(N − k)
2π(N − k)
2πk
2πk 
,...,−
, +
,...,+
∈ DN ,
N
N
N}
|
{z
} | N {z

vk := −

k = 0, 1, . . . , N −1. (21)

N −k

k

Notice that exp(ivk ) = e2πik/N 1 ∈ Z(SU(N )) runs over all N elements of the center of SU(N ).
Lemma 2.3 (Exact alcove geometry and background energy ceiling). Let N ≥ 2 and ϕ, ϕ′ ∈ DN .
(a) For every index α ∈ {1, . . . , N },
−

2π(N − α)
2π(α − 1)
< ϕα <
,
N
N

|ϕ′α − ϕα | < 2π

N −1
.
N

(22)

(b) For any two vertices va , vb (0 ≤ a ≤ b ≤ N − 1) with q := b − a,
∥vb − va ∥22 =

4π 2
q(N − q).
N

(23)

Consequently, with sN as in (9),
sup ∥ϕ′ − ϕ∥22 = π 2 sN ≤ π 2 N,

(24)

ϕ,ϕ′ ∈DN

2 .
with strict inequality ∥ϕ′ − ϕ∥22 < π 2 sN for every (ϕ, ϕ′ ) ∈ DN
2 ,
(c) For every M ≥ 1 and (ϕ, ϕ′ ) ∈ DN

EW [V ] = M

N 
X
α=1

ϕ′ − ϕα
1 − cos α
M


≤

1
π 2 sN
∥ϕ′ − ϕ∥22 <
,
2M
2M

(25)

with strict first inequality whenever ϕ′ =
̸ ϕ. Moreover, whenever M ≥ 4(N − 1)/N (hence
M ≥ 4 for all N ≥ 2, M ≥ 3 for N = 3, and M ≥ 2 for N = 2), every coordinate satisfies
2
2 ), so (ϕ, ϕ′ ) 7→ E [V ] is convex on D 2 (and
|ϕ′α − ϕα |/M ≤ π/2 on DN (strictly on DN
W
N
2 equals its maximum
strictly convex in the difference ϕ′ − ϕ) and its supremum over DN
2
over the closure DN , attained at the boundary vertex pairs (v0 , vq ):
2π(N − q)
sup EW [V ] = max M q 1 − cos
MN
1≤q≤⌊N/2⌋
ϕ,ϕ′ ∈DN
 

8


2πq
+ (N − q) 1 − cos
MN


. (26)


Proof. (a) Since ϕ1 < · · · < ϕα and ϕβ < ϕα + 2π for β > α, summing over β gives 0 =
PN
β=1 ϕβ < αϕα + (N − α)(ϕα + 2π) = N ϕα + 2π(N − α), whence ϕα > −2π(N − α)/N .
Similarly, ϕβ > ϕα − 2π for β < α gives 0 > (α − 1)(ϕα − 2π) + (N − α + 1)ϕα = N ϕα − 2π(α − 1),
whence ϕα < 2π(α − 1)/N . Subtracting the two bounds yields (22).
(b) In vb − va , exactly q = b − a entries (indices a + 1, . . . , b) equal −2π(N − q)/N , while the
remaining N − q entries equal +2πq/N . Hence
∥vb − va ∥22 = q


2π(N − q)
N

2

+ (N − q)


2πq
N

2

4π 2
q(N − q).
N

=

Since (ϕ, ϕ′ ) 7→ ∥ϕ′ − ϕ∥22 is convex on the compact polytope DN × DN , its maximum is attained
at a pair of vertices (va , vb ). Moreover, it cannot attain its maximum at an interior point
2 : choosing any nonzero h in the zero-sum hyperplane such that (ϕ ± h, ϕ′ ∓ h) ∈ D 2 ,
(ϕ, ϕ′ ) ∈ DN
N
the restriction t 7→ ∥(ϕ′ − ϕ) − 2th∥22 is strictly convex in t and therefore cannot have a local
maximum at t = 0. Maximizing 4q(N − q) over q ∈ Z gives N 2 for even N and N 2 − 1
for odd N (formally verified in Lean 4: vertex_diff_norm_sq, four_q_N_minus_q_le_sq,
four_q_N_minus_q_odd_le), proving (24).
(c) Using 1 − cos x ≤ x2 /2 (strict for x =
̸ 0) gives (25). When M ≥ 4(N − 1)/N , part (a)
2
ensures |ϕ′α − ϕα |/M ≤ π/2 on DN , where x 7→ 1 − cos x has second derivative cos x ≥ 0 (strictly
2
positive on (−π/2, π/2)); thus EW [V ] is convex on DN (and strictly convex in ϕ′ − ϕ) and its
2
maximum on DN is attained at vertex pairs (va , vb ), yielding (26) by symmetry q ↔ N − q.
Note that Lemma 2.3(b) already improves LNWW’s estimate
Eq. (B.21)] by an asymptotic factor of 2.

3

2
′
2
α (ϕα − ϕα ) < 2(N − 1)π [1,

P

Exact SU(2) Global Uniqueness for All T L/a2 ≥ 1

Proof of Theorem 1. By Lemma 2.1 and Proposition 2.2, it suffices to prove that for any ϕ =
(−α, α) and ϕ′ = (−β, β) in D2 (meaning 0 < α < π and 0 < β < π), and any W, P1 , . . . , PM ∈
SU(2) satisfying P1 · · · PM = W BW −1 A−1 with A = diag(e−iα , eiα ) and B = diag(e−iβ , eiβ ), we
have


M
M
X
X

|β − α|
2(β − α)2
,
2 θ(Pj )2 ≥
,
(27)
2 1 − cos θ(Pj ) ≥ 2M 1 − cos
M
M
j=1
j=1
where θ(P ) ∈ [0, π] is the unique half-trace angle defined by 12 Tr(P ) = cos θ(P ), with equality in
either inequality if and only if W is diagonal and P1 = · · · = PM = diag(e−i(β−α)/M , ei(β−α)/M ).
Identify SU(2) isometrically with the unit 3-sphere S 3 ⊂ R4 via U = x0 1 + ix · σ, under
which θ(U ) = dS 3 (1, U ) ∈ [0, π] is the exact bi-invariant spherical geodesic distance. Write
A = cos α 1 − i sin α σ3 and W BW −1 = cos β 1 − i sin β (n̂ · σ) with n̂ ∈ S 2 . Then
cos θ(W BW −1 A−1 ) =

1
Tr(W BW −1 A−1 ) = cos α cos β + n3 sin α sin β ≤ cos(β − α),
2

(28)

because sin α > 0, sin β > 0, and n3 ≤ 1, with equality if and only if n3 = 1, i.e., W is diagonal.
Since cos is strictly decreasing on [0, π] and |β − α| ∈ [0, π), it follows that
∆ := θ(W BW −1 A−1 ) ≥ |β − α|,

(29)

with equality if and only if W is diagonal.
By the spherical triangle inequality on S 3 applied to P1 · · · PM = W BW −1 A−1 ,
Σ :=

M
X

θj ≥ ∆ ≥ |β − α|,

j=1

9

θj := θ(Pj ) ∈ [0, π],

(30)


with equality Σ = ∆ if and only if P1 , . . . , PM lie sequentially along a minimizing geodesic from 1
to W BW −1 A−1 (in particular, all Pj commute with W BW −1 A−1 and have the same unit axis).
P
2
2 2
2
For the Manton action SM , Cauchy–Schwarz immediately gives M
j=1 2θj ≥ M Σ ≥ M (β −
2
α) , with equality if and only if W is diagonal and θ1 = · · · = θM = |β − α|/M along the common
diagonal geodesic.
For the Wilson action SW , if M = 1 then θ1 = ∆ ≥ |β − α| and 1 − cos is strictly increasing
on [0, π], giving 2(1 − cos θ1 ) ≥ 2(1 − cos |β − α|) with equality if and only if W is diagonal. Now
P
suppose M ≥ 2. We claim that for any θ1 , . . . , θM ∈ [0, π] satisfying M
j=1 θj ≥ |β − α| ∈ [0, π),
M
X

|β − α|
,
(1 − cos θj ) ≥ M 1 − cos
M
j=1


(31)

with equality if and only if θ1 = · · · = θM = |β − α|/M . Indeed, if Σ > |β − α| then radially
PM ′
′
rescaling θj′ := |β−α|
j=1 θj = |β − α| < π,
Σ Pθj satisfies 0 ≤ θj ≤ θj (strictly for every θj > 0) with
M
strictly decreasing j=1 (1 − cos θj ) because 1 − cos is strictly increasing on [0, π]. Thus it suffices
P
M : PM θ = c} for a fixed
to minimize M
j=1 (1 − cos θj ) over the compact simplex {θ ∈ [0, π]
j=1 j
θ +θ

c ∈ [0, π). For any pair (i, j), we have 0 ≤ θi + θj ≤ c < π, hence cos i 2 j > 0, and the exact
identity
θi + θ j
(1 − cos θi ) + (1 − cos θj ) − 2 1 − cos
2


θi + θ j
= 2 cos
2


θ i − θj
1 − cos
2


≥ 0 (32)

shows that replacing (θi , θj ) by their average strictly lowers the sum whenever θi =
̸ θj . By compactness, the unique global minimizer on the simplex is θ1 = · · · = θM = c/M , establishing (31)
and the equality characterization.

4

Obstructions for All N ≥ 3 and 1 ≤ T L/a2 ≤ N − 1

We now prove Theorem 2, showing that the condition M ≥ N is strictly necessary for every
N ≥ 3.

4.1

Localized ZN Center-Vortex Obstruction for 2 ≤ M ≤ N − 1
2

−1) 2π
, N , . . . , 2π
Consider the boundary vertex pair (v1 , v0 ) ∈ DN , where v1 = (− 2π(N
N
N ) and
−2πi/N
v0 = (0, . . . , 0). For this pair, exp(iv0 ) exp(−iv1 ) = e
1 ∈ Z(SU(N )). The reduced
single-plane Wilson action of the LNWW background field V at (v1 , v0 ) is

2π
FN (M ) := M (N − 1) 1 − cos
MN


2π(N − 1)
+ 1 − cos
MN


,

(33)

whereas placing a single localized center-vortex plaquette Pe1 = e−2πi/N 1 and M − 1 identity
plaquettes Pe2 = · · · = PeM = 1 satisfies Pe1 · · · PeM = e−2πi/N 1 and has Wilson action


Evort (N ) := N 1 − cos

2π
.
N


(34)

Lemma 4.1 (Strict center-vortex dominance at the alcove boundary). For every integer N ≥ 3
and every integer M with 2 ≤ M ≤ N − 1,
Evort (N ) < FN (M ).
Proof. We treat M = 2 and 3 ≤ M ≤ N − 1 separately.

10

(35)


π
π
2 π
Case 1: M = 2 (N ≥ 3). Since cos(π − N
) = − cos N
and 1 − cos 2π
N = 2(1 − cos N ), we
compute directly:

π
π
+ 2 1 + cos
FN (2) − Evort (N ) = 2(N − 1) 1 − cos
N
N


π
π
= 2 cos
N cos
− (N − 2) .
N
N


2 π


− 2N 1 − cos


N

2

π
π
For N = 3, this equals 2 · 12 ( 32 − 1) = 21 > 0. For all N ≥ 3, cos N
> 1 − 2N
2 , whence

N cos

π2
π2
π
− (N − 2) > 2 −
≥2−
> 0.35 > 0,
N
2N
6

π
and cos N
≥ 12 > 0, proving FN (2) > Evort (N ).
Case 2: 3 ≤ M ≤ N − 1 (N ≥ 4). Consider h(x) := (1 − cos x)/x on (0, 2π/3]. Its derivative
is

x sin x − (1 − cos x)
2 sin(x/2)
h′ (x) =
=
x cos(x/2) − sin(x/2) .
2
2
x
x

Set g(x) := x cos(x/2) − sin(x/2). Then g(0) = 0, g ′ (x) = 12 cos(x/2) − x2 sin(x/2), and
g ′′ (x) = − 34 sin(x/2) − x4 cos(x/2) < 0 on (0, π), so g ′ is strictly decreasing on (0, 2π/3] and
vanishes at a unique point (where tan(x/2) = 1/x). Thus√g increases
from g(0) = 0 to a
√
3
3
2π 1
π
positive maximum and then decreases to g(2π/3) = 3 · 2 − 2 = 3 − 2 > 1.047 − 0.867 > 0.
−1)
Therefore g(x) > 0 and h′ (x) > 0 on (0, 2π/3]. Since both arguments M2πN and 2π(N
lie in
M
N
2π(N −1) 
2π(N −1) 
2π
(0, 2π/3) for M ≥ 3, and FN (M ) =
h( M N ) + h( M N ) , it follows that M 7→ FN (M )
N
is strictly decreasing on [3, N − 1]. Thus it suffices to verify (35) at M = N − 1. Setting
π
π
α := N (Nπ−1) ∈ (0, 12
] so that (N − 1)α = N
∈ (0, π4 ], we obtain the exact cancellation
2π
FN (N − 1) − Evort (N ) = (N − 1) 1 − cos
N (N − 1)


2π
2π
+ (N − 1) 1 − cos
− N 1 − cos
N
N
2


h

= 2 (N − 1)2 sin2 α − sin2 (N − 1)α

i

> 0,

(36)

since 0 < sin(kα) < k sin α for every integer k = N − 1 ≥ 2 and α ∈ (0, π/k) (by induction via
sin((j + 1)α) = sin(jα) cos α + cos(jα) sin α < sin(jα) + sin α).
Proof of Theorem 2(a). Fix D ≥ 2, N ≥ 3, and T, L ≥ 1 with 2 ≤ M = T L ≤ N − 1. Let
1
δreg ∈ RN be the strictly increasing zero-sum vector δreg,α := 10N
α − N 2+1 . For any ϵ ∈ (0, 1),
define
ϕ1 (ϵ) := (1 − ϵ)v1 + ϵδreg ,

ϕ′1 (ϵ) := ϵδreg ,

ϕk (ϵ) = ϕ′k (ϵ) := ϵδreg

(2 ≤ k ≤ D − 1). (37)

Direct inspection verifies that ϕk (ϵ), ϕ′k (ϵ) ∈ DN strictly for every ϵ ∈ (0, 1) (all gaps are positive
−1
′
and the total span is at most (1 − ϵ)2π + ϵ N
10N < 2π). Note that ϕ1 (ϵ) − ϕ1 (ϵ) = −(1 − ϵ)v1 .
In the two-dimensional (0, 1)-cylinder, define the M diagonal plaquette targets
Pe1 (ϵ) := e−2πi/N 1,
Since

Pe2 (ϵ) = · · · = PeM (ϵ) := exp


iϵ
v1 ∈ SU(N ).
M −1


α v1,α = 0, every Pj (ϵ) lies in SU(N ), and their product is

P

e

Pe1 (ϵ) · · · PeM (ϵ) = e−2πi/N eiϵv1 = e−i(1−ϵ)v1 = exp(iΦ′1 (ϵ)) exp(−iΦ1 (ϵ)).

11

(38)


Applying Proposition 2.2 with W0 = 1 produces an explicit 2D configuration U (2D) (ϵ) in
(2D)
(2D)
which every link variable U0 (t, x1 ) and U1 (t, x1 ) is diagonal. We embed U (2D) (ϵ) into the
D-dimensional slab LD−1 × {0, . . . , T } by setting
(2D)

(2D)

U (x, 0) := U0

(x0 , x1 ),

iϵ
U (x, k) := exp
δreg
L

U (x, 1) := U1


(x0 , x1 ),

(2 ≤ k ≤ D − 1).

(39)

Because every link matrix is diagonal and U (x, k) for k ≥ 2 is independent of x, every magnetic
plaquette (j, k) (1 ≤ j < k ≤ D − 1) and every electric plaquette (0, k) for k ≥ 2 equals 1
identically. Consequently,
2πϵ
g02
SW [U (ϵ)] = Evort (N ) + (M − 1)(N − 1) 1 − cos
2LD−2
(M − 1)N


2π(N − 1)ϵ
+ (M − 1) 1 − cos
= Evort (N ) + O(ϵ2 ),
(M − 1)N


(40)

g2

0
SW [V (ϵ)] → FN (M ) continuously as ϵ ↓ 0. By Lemma 4.1, Evort (N ) < FN (M ),
whereas 2LD−2
so SW [U (ϵ)] < SW [V (ϵ)] for all sufficiently small ϵ > 0. Fixing such an ϵ > 0, for any
2(D−1)
e by setting
nearby boundary tuple (ϕek , ϕe′k ) ∈ DN
we construct a diagonal competitor U

e′ − Φ
e 1 + v1 ) in the (0, 1)-plane (which still
Pe1 = e−2πi/N 1 and Pe2 = · · · = PeM = exp Mi−1 (Φ
1
e ,ϕ
e′ )(x, k) for k ≥ 2
e (x, k) = V (ϕ
satisfies (17) with W0 = 1 since e−iv1 = e−2πi/N 1) and U
k
k
e
e
(which is diagonal and commutes with U (x, 0) and U (x, 1), keeping all magnetic plaquettes trivial
e ]−SW [V ],
and matching V ’s transverse electric action in directions k ≥ 2). By continuity of SW [U
e
the strict inequality SW [U ] < SW [V ] holds on a nonempty open neighborhood of (ϕ(ϵ), ϕ′ (ϵ)) in
2(D−1)
DN
.

4.2

Weyl-Permutation Obstruction for M = 1 (T = L = 1)

Proof of Theorem 2(b). Set T = L = 1 (M = 1). For a parameter a ∈ (0, 2π/N ), define the
boundary vectors in DN :
ϕ′(0) := − (N − 1)a, a, . . . , a ,

ϕ(0) := −a, . . . , −a, (N − 1)a ,


|

{z

N −1

(41)


}

| {z }
N −1

both having sum 0 and total span N a < 2π. Let W ∈ SU(N ) be the signed transposition matrix
swapping color indices 1 and N with W1,N = 1, WN,1 = −1, and Wα,α = 1 for 2 ≤ α ≤ N − 1 (so
′
det W = +1). Setting U (0, 0) := W and U (0, k) := eiΦk , U (1, k) := eiΦk with identical profiles
ϕk = ϕ(0) + ϵδreg and ϕ′k = ϕ′(0) + ϵδreg across all k = 1, . . . , D − 1 (note there are no interior
′
magnetic plaquettes at T = 1), each (0, k)-plaquette is P = W eiΦ W −1 e−iΦ , whose eigenvalues
are the permuted differences ϕ′σ(α) − ϕα with σ = (1 N ). At ϵ = 0, the per-plane action difference
EW [V ] − EW [U ] affects only indices α = 1 and α = N :
∆cos (N, a) := EW [V ] − EW [U ]
= cos(2a) + cos 2(N − 1)a − 2 cos (N − 2)a .


(42)


For N ≥ 4, choose a := Nπ−1 . Note that N a = NN−1 π < 2π since N ≥ 3, so ϕ(0) , ϕ′(0) lie well
away from the span-2π face. Substituting 2(N − 1)a = 2π and (N − 2)a = π − Nπ−1 into (42)
yields


∆cos N,

π
N −1


= cos

2π
π
π
π
+ 1 + 2 cos
= 2 cos
1 + cos
N −1
N −1
N −1
N −1


12


> 0,

(43)


since Nπ−1 ≤ π3 < π2 for all N ≥ 4.

√

1+ 5
9π
6π
12π
2π
For N = 3, choose a := 3π
5 , so 3a = 5 < 2π. Using cos 5 = − 4 , cos 5 = cos 5 =

√
√
5−1
1− 5
3π
,
and
cos
=
4
5
4 , equation (42) evaluates exactly to

∆cos


3π
3,
5

√
√
√
√
1+ 5
5−1
1− 5
5−2
=−
+
−2
=
> 0.
4
4
4
2


(44)

By continuity, for sufficiently small ϵ > 0 we have ϕk , ϕ′k ∈ DN strictly and SW [U ] < SW [V ]
2(D−1)
(and hence on an open subset of DN
).

5

Pythagorean U(N ) → SU(N ) Decomposition and Sharp Manton
Thresholds

To prove Theorem 3, we first give a short self-contained proof of the adjoint-orbit geodesic
distance identity in SU(N ) and the exact multiaffine cyclic-shift identity on DN .
Lemma 5.1 (Quadratic combinatorial descent on DN ). Let ϕ, ϕ′ ∈ DN . For any permutation
P
σ ∈ SN and integers m = (m1 , . . . , mN ) ∈ ZN with N
α=1 mα = 0,
N
X

(ϕ′σ(α) + 2πmα − ϕα )2 ≥

α=1

N
X

(ϕ′α − ϕα )2 ,

(45)

α=1

with equality if and only if σ = id and m = 0.
Proof. Because the objective is coercive in m, a minimizer (σ, m) exists. If m =
̸ 0, since
P
=
0
there
exist
indices
α,
β
with
m
≥
1
and
m
≤
−1,
hence
m
−m
≥
2.
Define
(σ̃, m̃)
m
α
α
β
β
α α
by swapping σ(α) ↔ σ(β) and setting (m̃α , m̃β ) := (mβ + 1, mα − 1) (keeping all other entries
fixed). Writing x1 := ϕ′σ(α) + 2πmα − ϕα , x2 := ϕ′σ(β) + 2πmβ − ϕβ , y1 := ϕ′σ(β) + 2π(mβ + 1) − ϕα ,
and y2 := ϕ′σ(α) + 2π(mα − 1) − ϕβ , we have x1 + x2 = y1 + y2 and hence the exact identity
(x21 + x22 ) − (y12 + y22 ) = 2(x1 − y1 )(x1 − y2 ).

(46)

Since ϕ, ϕ′ ∈ DN and mα −mβ −1 ≥ 1, both factors x1 −y1 = (ϕ′σ(α) −ϕ′σ(β) )+2π(mα −mβ −1) > 0
and x1 − y2 = 2π + (ϕβ − ϕα ) > 0 are strictly positive, contradicting minimality. Hence m = 0.
If σ ̸= id, there exist α < β with σ(α) > σ(β); swapping σ(α) ↔ σ(β) reduces the sum
by 2(ϕ′σ(α) − ϕ′σ(β) )(ϕβ − ϕα ) > 0, again contradicting minimality. Both descent identities
have integer-scaled algebraic surrogates checked in Lean 4 (winding_swap_strict_descent,
order_inversion_strict_descent).
Lemma 5.2 (Adjoint-orbit geodesic distance in SU(N )). Equip SU(N ) with the bi-invariant
Riemannian metric induced by the Hilbert–Schmidt inner product ⟨X, Y ⟩ = Tr(X † Y ) on su(N ),
and let dSU(N ) denote the resulting geodesic distance. For any ϕ, ϕ′ ∈ DN and any W ∈ SU(N ),
′
setting A = eiΦ and B = eiΦ ,
dSU(N ) (A, W BW −1 ) ≥ ∥ϕ′ − ϕ∥2 ,

(47)

with equality if and only if W is diagonal.
Proof. (Inequality (47) is the classical adjoint-orbit geodesic distance identity on compact Lie
groups; we include a short self-contained proof for completeness.) Let γ : [0, 1] → SU(N ) be a
minimizing geodesic from A to W BW −1 . Since bi-invariant geodesics on SU(N ) are translated
one-parameter subgroups, γ(t) = AeitX for some traceless Hermitian matrix X ∈ isu(N ) with
∥X∥2 = dSU(N ) (A, W BW −1 ). Around any t0 ∈ [0, 1], choosing ω ∈ S 1 outside the spectrum
13


of γ(t0 ), the local Cayley transform K(t) := i(ω1 + γ(t))(ω1 − γ(t))−1 is a real-analytic oneparameter family of Hermitian matrices sharing the eigenbasis of γ(t). By compactness of
[0, 1], covering [0, 1] by finitely many closed subintervals 0 = t0 < t1 < · · · < tK = 1 on
each of which Rellich’s theorem for real-analytic Hermitian families [6, Ch. II, §6.2] applies to
K(t), and matching the continuous eigenphase branches at the partition points tj (possibly
relabeling the orthonormal eigenbasis across each tj ), yields continuous, piecewise real-analytic
phase functions ψ1 (t), . . . , ψN (t) and a piecewise real-analytic orthonormal eigenbasis {uα (t)}N
α=1
such that γ(t)uα (t) = eiψα (t) uα (t) for all t ∈ [0, 1], with ψα (0) = ϕα . Differentiating on each
open subinterval (tj−1 , tj ) gives γ̇uα + γ u̇α = iψ̇α eiψα uα + eiψα u̇α . Taking the inner product
with γ(t)uα (t) = eiψα (t) uα (t) and using unitarity of γ(t) (⟨γuα , γ u̇α ⟩ = ⟨uα , u̇α ⟩) together with
γ(t)† γ̇(t) = iX yields
i⟨uα (t), Xuα (t)⟩ + ⟨uα (t), u̇α (t)⟩ = iψ̇α (t) + ⟨uα (t), u̇α (t)⟩,

(48)

so ψ̇α (t) = ⟨uα (t), Xuα (t)⟩ on each (tj−1 , tj ). By the Bessel / Frobenius diagonal inequality in
the orthonormal basis {uα (t)},
N
X

ψ̇α (t)2 =

α=1

N
X

|⟨uα (t), Xuα (t)⟩|2 ≤ Tr(X 2 ) = ∥X∥22 ,

(49)

α=1

with equality at t if and only if X is diagonal in {uα (t)}. Integrating piecewise over [0, 1] gives
∥X∥2 ≥

Z 1

∥ψ̇(t)∥2 dt ≥ ∥ψ(1) − ψ(0)∥2 .

0
′

′

Since γ(1) = W eiΦ W −1 has eigenvalues eiϕα , there exist σ ∈ SN and m ∈ ZN such that ψα (1) =
P
PN
ϕ′σ(α) + 2πmα . Moreover, N
α=1 ψ̇α (t) = Tr(X) = 0 on every subinterval, so
α=1 mα = 0 by
continuity. Lemma 5.1 therefore yields ∥X∥2 ≥ ∥ψ(1) − ϕ∥2 ≥ ∥ϕ′ − ϕ∥2 . If equality holds, then
σ = id, m = 0, and equality in (49) holds almost everywhere on [0, t1 ]; by continuity of the
P
2
real-analytic branch t 7→ N
α=1 ψ̇α (t) on [0, t1 ], equality holds at t = 0, forcing X to be diagonal
in the eigenbasis of A = eiΦ (the standard basis, since ϕ ∈ DN has distinct eigenvalues). Hence
′
′
′
W eiΦ W −1 = eiΦ eiX = eiΦ , and because eiΦ has distinct eigenvalues, W must be diagonal.
Next, for each r ∈ {0, 1, . . . , N − 1}, define the cyclic alcove shift τ r : DN → DN by


τ r (ϕ) := ϕr+1 −

2πr
2πr
2πr
2πr 
, . . . , ϕN −
, ϕ1 + 2π −
, . . . , ϕr + 2π −
.
N
N
N
N

(50)

One checks immediately that τ r (ϕ) ∈ DN (its entries are strictly increasing, sum to 0, and have
span (ϕr + 2π) − ϕr+1 < 2π), that exp(i τ r (ϕ)) is conjugate by a cyclic permutation matrix to
e−2πir/N exp(iϕ), and that on vertices τ r (vb ) = v(b−r) mod N .
Lemma 5.3 (Multiaffine cyclic-shift norm drop identity). For every N ≥ 2 and every r ∈
{1, . . . , N − 1}, the functional Dr (ϕ, ϕ′ ) := ∥ϕ′ − ϕ∥22 − ∥τ r (ϕ′ ) − ϕ∥22 is multiaffine on DN × DN
and satisfies


4π 2
sup
∥ϕ′ − ϕ∥22 − ∥τ r (ϕ′ ) − ϕ∥22 =
r(N − r),
(51)
N
ϕ,ϕ′ ∈DN
2

′
with strict inequality Dr (ϕ, ϕ′ ) < 4π
N r(N − r) for every interior pair (ϕ, ϕ ) ∈ DN × DN .

Proof. Expanding Dr (ϕ, ϕ′ ) = ∥ϕ′ ∥22 − ∥τ r (ϕ′ )∥22 + 2⟨ϕ, τ r (ϕ′ ) − ϕ′ ⟩ and using
quadratic terms ∥ϕ′ ∥22 cancel identically:
∥τ r (ϕ′ )∥22 = ∥ϕ′ ∥22 + 4π

r
X
α=1

14

ϕ′α +

4π 2
r(N − r)
N

′
α=1 ϕα = 0, the

PN

(52)


(the integer-scaled polynomial identity on the zero-sum hyperplane is checked in Lean 4 by
cyclic_shift_norm_sq_identity; since integer points are Zariski-dense in the hyperplane
P ′
′
α ϕα = 0, this polynomial identity transfers directly to R). Hence Dr (ϕ, ϕ ) is affine in
′
′
ϕ for fixed ϕ and affine in ϕ for fixed ϕ. Its maximum over the compact simplex product
DN × DN is therefore achieved at a vertex pair (va , vb ). Letting q := (b − a) mod N and
q ′ := (b − r − a) mod N = (q − r) mod N , Lemma 2.3(b) gives
Dr (va , vb ) =


4π 2 
q(N − q) − q ′ (N − q ′ ) .
N

If q ≥ r, then q ′ = q − r and q(N − q) − q ′ (N − q ′ ) = r(N − r) − 2r(q − r) ≤ r(N − r),
with equality if and only if q = r. If q < r, then q ′ = q − r + N and q(N − q) − q ′ (N −
q ′ ) = r(N − r) − 2(N − r)(r − q) < r(N − r) (Lean 4: cyclic_shift_vertex_drop_le,
cyclic_shift_vertex_drop_attained).
To see strictness on the open product DN × DN , express any interior points as strictly
P −1
P −1
P
positive barycentric combinations ϕ = N
λa = 1) and ϕ′ = N
a=0 λa va (λa > 0,
b=0 µb vb
P
(µb > 0, µb = 1). Because Dr is multiaffine,
Dr (ϕ, ϕ′ ) =

N
−1 N
−1
X
X

λa µb Dr (va , vb ).

a=0 b=0

Every coefficient λa µb is strictly positive, and for each a the index b = a has q = 0 ̸= r, hence
2
4π 2
Dr (va , va ) = − 4π
N r(N − r) < N r(N − r). Therefore the weighted average is strictly less than
2
4π
N r(N − r).
∗ (2) = 1 was already proved in Theorem 1. Assume now
Proof of Theorem 3. For N = 2, MM
N ≥ 3.
Sufficiency (M ≥ N − 1 on open DN , and winding-sector stability for M ≥ N on DN ).
By Lemma 2.1 and Proposition 2.2, consider any (W, P1 , . . . , PM ) ∈ SU(N )M +1 satisfying
P1 · · · PM = W BW −1 A−1 . Since M ≥ N − 1 ≥ 2, Lemma 2.3(a) guarantees |ϕ′α − ϕα |/M ≤
2
2π(N −1)
1
< π on all of DN , so no eigenangle wrapping occurs in V and EM [V ] = M
∥ϕ′ − ϕ∥22
MN
holds identically. For each j = 1, . . . , M , let θj,1 , . . . , θj,N ∈ (−π, π] be the principal eigenangles
1 PN
of Pj , and define the integer spectral winding number wj := 2π
α=1 θj,α ∈ Z. Define the central
lift
Pbj := e−2πiwj /N Pj ∈ SU(N ),
(53)
2πw

2πw

whose eigenvalues are exp i(θj,α − N j ) with angles summing to 0. Because θj,α − N j defines
b j ∈ isu(N ) with exp(iH
b j ) = Pbj , the geodesic distance in
a traceless Hermitian logarithm H
SU(N ) satisfies the Pythagorean U(N ) → SU(N ) inequality
dU(N ) (1, Pj ) =
2

N
X
α=1

Let Wtot :=

2
θj,α
=


N
4π 2 wj2 X
2πwj
+
θj,α −
N
N
α=1


2

≥

4π 2 wj2
+ dSU(N ) (1, Pbj )2 .
N

(54)

j=1 wj ∈ Z. Since central factors commute with SU(N ),

PM

Pb1 Pb2 · · · PbM = e−2πiWtot /N W BW −1 A−1 .

(55)

Let r ∈ {0, 1, . . . , N − 1} satisfy Wtot ≡ r (mod N ). Choose a signed cyclic permutation matrix
Cr ∈ SU(N ) (det Cr = +1, obtained by inserting the sign (−1)r(N −1) in one column of the cyclic
permutation) so that Cr (e−2πir/N B)Cr−1 = exp(iτ r (Φ′ )) with τ r (Φ′ ) ∈ DN . By the triangle
inequality for dSU(N ) , Cauchy–Schwarz over j = 1, . . . , M , and Lemma 5.2 applied to A = eiΦ

15


and (W Cr−1 ) exp(iτ r (Φ′ ))(W Cr−1 )−1 , we obtain
EM [U ] =

M
X

dU(N ) (1, Pj )2 ≥

j=1

≥

M
2

4π 2 X
1
wj2 +
dSU(N ) A, W (e−2πir/N B)W −1
N j=1
M
M
4π 2 X
1 r ′
wj2 +
∥τ (ϕ ) − ϕ∥22 .
N j=1
M

(56)

1
We now compare (56) with EM [V ] = M
∥ϕ′ − ϕ∥22 :

• If wj = 0 for all j = 1, . . . , M , then r = 0 and (56) gives EM [U ] ≥ EM [V ]. On the
2 , equality forces equality in Lemma 5.2 (W ∈ TN −1 diagonal) and
open domain DN
equality in the triangle and Cauchy–Schwarz inequalities along a minimizing geodesic
from 1 to eiX , where X := Φ′ − Φ = diag(∆1 , . . . , ∆N ). We verify that X is the unique
minimizing traceless Hermitian logarithm of eiX (so eiX does not lie on the cut locus of 1 in
SU(N )): let Y ∈ isu(N ) satisfy eiY = eiX and ∥Y ∥2 ≤ ∥X∥2 . Because ϕ, ϕ′ ∈ DN satisfy
ϕβ − ϕα , ϕ′β − ϕ′α ∈ (0, 2π) for α < β, every pair satisfies |∆α − ∆β | < 2π; hence ei∆α = ei∆β
if and only if ∆α = ∆β . Thus X is a scalar multiple of the identity on every eigenspace of
eiX . Since Y commutes with eiY = eiX , it preserves each such eigenspace and therefore
commutes with X. In a common orthonormal eigenbasis, Y has eigenvalues yα = ∆α +2πkα
P
P
P
with k ∈ ZN and α kα = 0, giving ∥Y ∥22 − ∥X∥22 = 4π α kα ∆α + 4π 2 α kα2 . If k =
̸ 0,
P
P
setting K := kα >0 kα = kβ <0 (−kβ ) ≥ 1, pairing positive and negative units of k
P
P
using |∆α − ∆β | < 2π yields α kα ∆α > −2πK strictly, whereas α kα2 ≥ 2K, forcing
∥Y ∥22 > ∥X∥22 , a contradiction. Therefore k = 0, so Y and X share the same scalar
′
eigenvalue on every eigenspace of eiX , whence Y = X. Consequently Pbj = Pj = ei(Φ −Φ)/M
for all j, and U is Gbdry -equivalent to V by Proposition 2.2.
• If some wj ̸= 0 and r = 0, then
4π 2
N

0 ′
′
2
j=1 wj ≥ 1 while τ (ϕ ) = ϕ , giving EM [U ] − EM [V ] ≥

PM

> 0.

• If 1 ≤ r ≤ N − 1, set s := min{r, N − r} ∈ {1, . . . , ⌊N/2⌋}. Since Wtot ≡ r (mod N )
P
2
implies either Wtot ≥ r ≥ s or Wtot ≤ −(N − r) ≤ −s, we have M
j=1 wj ≥ |Wtot | ≥ s,
while r(N − r) = s(N − s) in Lemma 5.3. Combining (56) with the strict interior inequality
2 ,
of Lemma 5.3 yields, for all (ϕ, ϕ′ ) ∈ DN
EM [U ] − EM [V ] >


4π 2
4π 2
4π 2 s
s−
s(N − s) =
M − (N − s) ≥ 0
N
MN
MN

(57)
2

whenever M ≥ N − 1 (since s ≥ 1 implies N − s ≤ N − 1). On the closure DN (by
2 ), the strict > in (57) becomes ≥, so E [U ] ≥ E [V ] holds
continuity of (56) from DN
M
M
for all M ≥ N − 1, and strict positivity EM [U ] > EM [V ] for every nonzero-winding
configuration (w ̸= 0) holds if and only if M ≥ N (Lean 4 integer-arithmetic check:
manton_sharp_open_iff, manton_sharp_closed_iff). (At central boundary vertex pairs
2 , the boundary stabilizer G
N −1 × TN −1 to include
(va , vb ) ∈ ∂DN
bdry enlarges beyond T
−x
the spatially varying periodic gauge transformations Ω(t, x) = A1 QAx1 (0 ≤ t ≤ T − 1),
Ω(T, x) = B1−x QB1x for arbitrary Q ∈ SU(N ), which map V to the Q-rotated minimizers
Pej = Qei(vb −va )/M Q−1 ; hence Theorem 3(b) is stated strictly in terms of global minimality
and strict exclusion of all nonzero-winding sectors.)
Necessity (1 ≤ M ≤ N − 2 on open DN , and degeneracy at M = N − 1 on DN ). For
2 ≤ M ≤ N − 2 (when N ≥ 4), consider the localized center-vortex witness U (ϵ) of (37)–
(38). Because M ≥ 2, every eigenangle of V (ϵ) lies strictly inside (−π, π) and EM [V (ϵ)] =
2 (N −1)
2 (N −1)
2
4π 2 (N −1)
4π 2
2
(1 − ϵ)2 4π M
→ 4π M
, whereas EM [U (ϵ)] = 4π
. Thus
N
N
N + O(ϵ ) → N <
MN
16


SM [U (ϵ)] < SM [V (ϵ)] strictly inside DN (and on an open neighborhood by the same perturbation
2
construction as in Theorem 2(a)). At M = N − 1 on the boundary (v1 , v0 ) ∈ DN (with ϕk = ϕ′k
2
4π 2 LD−2
for k ≥ 2), EM [Uvort ] = EM [V ] = 4π
N per electric plane, hence SM [Uvort ] = SM [V ] =
g02 N
exactly.
For M = 1 (T = L = 1) and every N ≥ 3, the diagonal (v1 , v0 ) witness degenerates because
−iv
e 1 = e−2πi/N 1 already wraps in V ; instead we use a signed cyclic shift W ∈ SU(N ). Set
−9
1
(0) := (1 − t)v , ϕ′(0) := tv
t := 5N
1
N −1 ∈ DN (with spans 2π(1 − t) <
10N ∈ (0, 2 ) and define ϕ
(0)
2π and 2πt < π). For small ϵ > 0, set ϕk (ϵ) := ϕ + ϵδreg and ϕ′k (ϵ) := ϕ′(0) + ϵδreg in
DN (1 ≤ k ≤ D − 1), and define U (ϵ) by U (0, 0) := W , where W eN = (−1)N −1 e1 and
W eα = eα+1 (1 ≤ α ≤ N − 1, so det W = +1). Conjugation by W shifts diag(λ1 , . . . , λN ) to
diag(λN , λ1 , . . . , λN −1 ), mapping tvN −1 to −tv1 ; thus at ϵ = 0 the plaquette of U (0) is the exact
′(0)
(0)
center vortex W eiΦ W −1 e−iΦ = e−iv1 = e−2πi/N 1, with principal eigenangles all equal to
(0) ] = 4π 2 . Meanwhile, ϕ′(0) − ϕ(0) has entries
− 2π
N ∈ (−π, π) and action EM [U
N
1
θ1 = π 1 −
5N


,

2π
θ2 = · · · = θN −1 = − ,
N

19
θN = π 1 −
5N


,

all lying strictly in (−π, π) for every N ≥ 3 (since N = 3 gives θN = − 4π
15 and N ≥ 4 gives
(0)
θN ∈ (0, π)). Hence no wrapping occurs in V , and a direct calculation gives
EM [V (0) ] − EM [U (0) ] =

2π 2 (25N 2 − 100N + 81)
12π 2
≥
>0
25N 2
25N 2
2

(58)

2

81π
for every N ≥ 3 (Lean 4: manton_M1_gap_pos; e.g., 4π
75 at N = 3 and 200 at N = 4). Because
every eigenangle of both V (0) and U (0) lies strictly inside (−π, π) (away from the cut ±π), EM
is continuous at (ϕ(0) , ϕ′(0) ), so SM [U (ϵ)] < SM [V (ϵ)] strictly for all sufficiently small ϵ > 0 (and
2(D−1)
on an open neighborhood in DN
).
Finally, part (c) follows immediately by combining Theorem 2(a) (SW fails at M = N − 1
on an open subset of DN ) with part (a) (SM has unique global minimizer modulo Gbdry on all of
DN at M = N − 1).
int ) and PropoProof of Proposition 1.1. By Lemma 2.1 (whose proof applies verbatim to SM
PM
int
2
sition 2.2, it suffices to bound EM [U ] =
j=1 dSU(N ) (1, Pj ) on a single 2D cylinder for
−1
−1
P1 · · · PM = W BW A . Since |∆α − ∆β |/M ≤ |∆α − ∆β | < 2π for every M ≥ 1 and
ϕ, ϕ′ ∈ DN , the unique minimal-logarithm argument in the proof of Theorem 3 applies
′
to X/M = (Φ′ − Φ)/M directly, giving dSU(N ) (1, ei(Φ −Φ)/M )2 = ∥ϕ′ − ϕ∥22 /M 2 and hence
int [V ] = 1 ∥ϕ′ − ϕ∥2 . By the triangle inequality for d
EM
SU(N ) , Cauchy–Schwarz, and Lemma 5.2,
2
M
int
EM
[U ] =

M
X
j=1

dSU(N ) (1, Pj )2 ≥

1 ′
1
int
d
(A, W BW −1 )2 ≥
∥ϕ − ϕ∥22 = EM
[V ].
M SU(N )
M

Equality forces equality in Lemma 5.2 (W ∈ TN −1 diagonal) and equal geodesic steps along the
′
unique minimizing geodesic from 1 to ei(Φ −Φ) (established by the same unique minimal-logarithm
′
argument for X = Φ′ − Φ), forcing P1 = · · · = PM = ei(Φ −Φ)/M . By Proposition 2.2, U is
Gbdry -equivalent to V .

6

Euler–Lagrange Spectral Reduction and Linear-in-N Wilson
Uniqueness

We now establish Theorems 4 and 5. Throughout this section, fix N ≥ 3, T, L ≥ 1 (M = T L),
2 , and let U be a global minimizer of E
and (ϕ, ϕ′ ) ∈ DN
W on the two-dimensional cylinder Λ2
(which exists by compactness of SU(N )), so EW [U ] ≤ EW [V ].
17


6.1

Euler–Lagrange Coupling Identity and Flipped-Plaquette Exclusion

Recall our lower-left-based plaquette convention
P (t, x) := U0 (t, x)U1 (t + 1, x)U0 (t, x + 1)−1 U1 (t, x)−1
on Λ2 (0 ≤ t ≤ T − 1, x ∈ Z/LZ), where the free dynamical link variables are all temporal links
U0 (t, x) (0 ≤ t ≤ T − 1) and all interior spatial links U1 (t, x) (1 ≤ t ≤ T − 1), while the boundary
′
links U1 (0, x) = eiΦ/L and U1 (T, x) = eiΦ /L are held fixed. Define the traceless anti-Hermitian
part of each plaquette:
H(t, x) :=


1
1
P (t, x) − P (t, x)† −
Tr P (t, x) − P (t, x)† 1 ∈ isu(N ).
2i
N


(59)

Because U minimizes EW [U ] = t,x Re Tr(1 − P (t, x)), the first variation vanishes for every free
link (cf. [1, Section 4.3 and Appendix B, Lemma 7]):
P

• Varying a free temporal link U0 (t, x) 7→ eiϵX U0 (t, x) (X ∈ isu(N ), 0 ≤ t ≤ T − 1): this link
enters P (t, x) on the left and P (t, x − 1) as U0 (t, x)−1 immediately preceding U1 (t, x − 1)−1 ,
giving δP (t, x) = iϵXP (t, x) and δP (t, x − 1) = −iϵP (t, x − 1)U1 (t, x − 1)XU1 (t, x − 1)−1 .
d
Re Tr P (t, x) + P (t, x − 1) = 0 for all X ∈ isu(N ) yields
Setting dϵ
0
H(t, x − 1) = U1 (t, x − 1) H(t, x) U1 (t, x − 1)−1

(0 ≤ t ≤ T − 1, x ∈ Z/LZ).

(60)

(In the wrapped case L = 1, varying the single temporal link U0 (t, 0) generates both terms
from P (t, 0), giving the identical relation H(t, 0) = U1 (t, 0)H(t, 0)U1 (t, 0)−1 .) Notice that
at t = 0, the fixed boundary link U1 (0, x − 1) = eiΦ/L is not varied; it appears solely as
the parallel transporter between the two adjacent bottom-row plaquettes:
H(0, x) = e−iΦ/L H(0, x − 1)eiΦ/L

(x ∈ Z/LZ).

(61)

• Varying a free interior spatial link U1 (t, x) 7→ eiϵX U1 (t, x) (X ∈ isu(N ), 1 ≤ t ≤ T −
1): this link enters P (t, x) on the right as U1 (t, x)−1 and P (t − 1, x) after U0 (t − 1, x),
giving δP (t, x) = −iϵP (t, x)X and δP (t − 1, x) = iϵU0 (t − 1, x)XU0 (t − 1, x)−1 P (t − 1, x).
Stationarity for all X ∈ isu(N ) yields
H(t − 1, x) = U0 (t − 1, x) H(t, x) U0 (t − 1, x)−1

(1 ≤ t ≤ T − 1, x ∈ Z/LZ).

(62)

In particular, (60) and (62) show that H is covariantly constant across the entire dual lattice, so
P
its spectrum {h1 , . . . , hN } ( N
α=1 hα = 0) is independent of (t, x). Iterating (61) L times around
the periodic spatial circle shows that H(0, 0) commutes with eiΦ . Since ϕ ∈ DN has pairwise
distinct eigenvalues, H(0, 0) must be diagonal, and (61) then forces H(0, x1 ) = H(0, 0) =: H0 =
e = U Ω0 of (15) (which leaves x0 = 0
diag(h1 , . . . , hN ) for all x1 . Passing to the temporal gauge U
e
e
unchanged and sets U (x, 0) = 1), equation (62) forces H(t, x1 ) = H0 for all (t, x1 ), i.e.,
Pe (x) − Pe (x)†
= H0 + t(x)1,
2i

t(x) :=


1
Tr Pe (x) − Pe (x)† ∈ R,
2iN

(63)

for every plaquette x ∈ Λ2 . Crucially, (63) holds for every global minimizer U without any
smallness assumption on M or P (x).
Lemma 6.1 (Variational flip-coupling identity and angle ceiling). Let U be any critical point
of EW on Λ2 satisfying (63), and enumerate the M plaquettes by j = 1, . . . , M with scalars
tj := t(xj ). Since Pe (xj ) is unitary (hence normal), it commutes with its anti-Hermitian part
H0 + tj 1, so we may choose a common unitary eigenbasis (arbitrary within any degenerate
eigenspace of H0 ) labeling the eigenangles θj,α ∈ (−π, π] of Pe (xj ) so that sin θj,α = hα + tj for
−1)(M −1)
α = 1, . . . , N . Recall C(M, N ) = (N
2(N +M −1) .
18


(a) For every plaquette j and color α, letting x := sin θj,α = hα + tj ∈ [−1, 1], the action of the
remaining N − 1 eigenangles of plaquette j plus the remaining M − 1 plaquettes satisfies
X
β̸=α

(1 − cos θj,β ) +

N
XX

(1 − cos θl,β ) ≥ C(M, N ) x2 .

(64)

l̸=j β=1

(b) Flipped-plaquette exclusion: if there exists even a single plaquette j and color α with
|θj,α | ≥ π/2, then

EW [U ] ≥ min 2, 1 + C(M, N ) .
(65)
Consequently, if EW [V ] < min{2, 1 + C(M, N )}, then every plaquette of every global
minimizer U satisfies |θj,α | < π/2 for all j = 1, . . . , M and α = 1, . . . , N .
(c) Uniform angle ceiling: whenever |θj,α | < π/2 for all j, α and EW [U ] ≤ EW [V ], the
maximum angle Θ := maxj,α |θj,α | < π/2 satisfies
EW [V ]
.
2 + C(M, N )

sin2 Θ ≤ 1

(66)

Proof. (a) For every θ ∈ R, 1 − cos θ − 12 sin2 θ = 12 (1 − cos θ)2 ≥ 0, so 1 − cos θ ≥ 21 sin2 θ. For
P
each l ̸= j, because N
β=1 hβ = 0, orthogonality and Cauchy–Schwarz give
N
X

N
N
1X
1X
N
1
(−hα )2
2
(1 − cos θl,β ) ≥
(hβ + tl ) =
h2β + t2l ≥
h2α +
2 β=1
2 β=1
2
2
N −1
β=1

For the remaining N −1 eigenangles β =
̸ α of plaquette j, since
(N − 1)x − N hα , Cauchy–Schwarz gives

!

=

N
h2 .
2(N − 1) α

β̸=α (hβ +tj ) = −hα +(N −1)tj =

P

(N − 1)x − N hα
1 X
(1 − cos θj,β ) ≥
(hβ + tj )2 ≥
2 β̸=α
2(N − 1)
β̸=α

2

X

.

Summing both lower bounds over the M − 1 plaquettes l ̸= j and completing the square in hα
yields the exact polynomial identity (unconditional integer-scaled polynomial identity checked in
Lean 4: flip_coupling_complete_square, flip_coupling_lower_bound):
2

(N − 1)x − N hα + (M − 1)N h2α
(N − 1)(M − 1) 2
=
x
2(N − 1)
2(N + M − 1)
N (N + M − 1)hα − (N − 1)x
+
2(N − 1)(N + M − 1)

2

≥ C(M, N ) x2 .
(67)

√
(b) If |θj,α | ≥ π/2, then cos θj,α = − 1 − x2 =: −s with s ∈ [0, 1] and x2 = 1−s2 . Combining
1 − cos θj,α = 1 + s with part (a) gives
EW [U ] ≥ 1 + s + C(M, N )(1 − s2 ) =: φ(s).
Since φ′′ (s) = −2C(M, N ) ≤ 0, φ is concave on [0, 1] and attains its minimum at the endpoints
s ∈ {0, 1}, where φ(1) = 2 and φ(0) = 1 + C(M, N ) (the C ≥ 1 branch φ(s) ≥ 2 has an
integer-scaled surrogate checked in Lean 4: flip_concave_endpoint_ge_two). This yields (65).
(c) Adding 1−cos θj,α ≥ 12 sin2 θj,α = 12 x2 to (64) yields EW [V ] ≥ EW [U ] ≥ ( 12 +C(M, N ))x2 ,
giving (66).
19


6.2

Spectral Reduction to the Abelian-with-Vortices Sector

Proposition 6.2 (Abelian spectral reduction without zero-winding assumption). Let U be a
global minimizer of EW on Λ2 such that every plaquette P (x) satisfies |θα (P (x))| < π/2 for all
e = U Ω0 , every plaquette Pe (x) is diagonal,
α = 1, . . . , N . Then in temporal gauge U
Pe (x) = diag eiθ1 (x) , . . . , eiθN (x) ,

θα (x) ∈ (−π/2, π/2),


(68)

N
1
with integer winding numbers w(x) := 2π
α=1 θα (x) ∈ Z, and there exist a permutation σ ∈ SN
and integers m = (m1 , . . . , mN ) ∈ ZN such that

P

X

N
X

θα (x) = ϕ′σ(α) − ϕα + 2πmα =: ∆α ,

mα =

α=1

x∈Λ2

X

w(x) =: Wtot ∈ Z.

(69)

x∈Λ2

e
Proof. Since |θα (Pe (x))| < π/2
q for all α, the real part of every eigenvalue of P (x) is strictly

positive, so cos θα (Pe (x)) = + 1 − sin2 θα (Pe (x)). By the spectral theorem applied to the unitary
matrix Pe (x) and (63),
Pe (x) =

q

1 − H0 + t(x)1

2

+ i H0 + t(x)1 ,

(70)


where the positive square root is taken. Because H0 = diag(h1 , . . . , hN ) is diagonal, every Pe (x)
e (x, 0) = 1 (defined by the unconstrained gauge change Ω0 (x)
is diagonal. In temporal gauge U
of (15), which leaves the action and plaquette spectra invariant while conjugating the top bound′
e ((t + 1, x1 ), 1) = Pe (t, x1 )U
e ((t, x1 ), 1)
ary holonomy eiΦ by Ω0 (T, 0)), the plaquette recursion U
1
iΦ/L
e
e
with diagonal base U ((0, x ), 1) = e
implies that U (x, 1) is diagonal for all x. Taking the
0
spatial Wilson loop at x = T gives


Ω0 (T, 0) e

iΦ′

Ω0 (T, 0)−1 = 


Y

Pe (x) eiΦ .

x∈Λ2

Equating the eigenvalues of both sides yields a permutation σ ∈ SN and integers mα ∈ Z
P
P
P
P
satisfying (69); summing over α = 1, . . . , N gives α mα = x w(x) since α ϕα = α ϕ′α =
0.

6.3

Generalized LNWW Lemma 9 and Quantized Jensen-Excess Inequality

Lemma 6.3 (Canonical minimum in any fixed winding sector Wtot ∈ Z). Let ϕ, ϕ′ ∈ DN , M ≥ 1,
and fix Wtot ∈ Z≥0 written as Wtot = qN + r with q ∈ Z≥0 and r ∈ {0, 1, . . . , N − 1}. For
P
′
(σ, m) ∈ SN ×ZN with N
α=1 mα = Wtot , write ∆α := ϕσ(α) +2πmα −ϕα and χα := ∆α /M . Over
all admissible pairs satisfying |χα | < π/2 for all α, the function s(σ, m) := M N
α=1 (1 − cos χα )
is uniquely minimized by the canonical cyclic configuration (σWtot , mWtot ) given by
P

tot )
∆(W
= τ r (ϕ′ ) − ϕ α +
α


(W

2πWtot
,
N

α = 1, . . . , N,

(71)

)

provided (σWtot , mWtot ) is admissible (|∆α tot /M | < π/2). Moreover, starting from any admissible (σ, m) with maxα |χα | ≤ Θ < π/2, every descent step preserves the bound |χα | ≤ Θ and
(W )
reaches (σWtot , mWtot ) monotonically, so in particular |∆α tot /M | ≤ Θ.
Proof. Let (σ, m) be admissible with maxα |χα | ≤ Θ < π/2. For any two indices α, β and any
replacement (χα , χβ ) 7→ (χ̃α , χ̃β ) conserving χα + χβ = χ̃α + χ̃β , LNWW’s exact trigonometric
identity [1, Eq. (B.40)] gives
(1 − cos χα ) + (1 − cos χβ ) − (1 − cos χ̃α ) − (1 − cos χ̃β )


χα + χβ
χα − χ̃β
χα − χ̃α
= 4 cos
sin
sin
.
2
2
2
20

(72)


Whenever χα − χ̃α > 0 and χα − χ̃β > 0, conservation of the sum implies χβ < χ̃α , χ̃β < χα ,
so BOTH new angles remain strictly inside [−Θ, Θ] ⊂ (−π/2, π/2), all three trigonometric
χ −χ̃
factors in (72) are strictly positive (since |χα + χβ |/2 < π/2 and 0 < α 2 γ < π2 ), and s strictly
decreases. We apply three such sum-conserving swaps:
1. If mα − mβ ≥ 2: swap σ(α) ↔ σ(β) and set (m̃α , m̃β ) = (mβ + 1, mα − 1). Then
1
1
χα − χ̃α = M
[ϕ′σ(α) − ϕ′σ(β) + 2π(mα − mβ − 1)] > 0 and χα − χ̃β = M
[2π + ϕβ − ϕα ] > 0.
Thus at the minimum max m − min m ≤ 1, so m has r entries equal to q + 1 and N − r
entries equal to q.
2. If mα = q + 1 and mβ = q:
1
(ϕ′σ(α) − ϕ′σ(β) ) > 0
• If σ(α) > σ(β), swap σ(α) ↔ σ(β) keeping m fixed: χα − χ̃α = M
1
and χα − χ̃β = M
(2π + ϕβ − ϕα ) > 0. Thus the r entries with mα = q + 1 must be
paired with the r smallest values ϕ′1 , . . . , ϕ′r .
1
(ϕ′σ(β) + 2πq − ϕα )
• If α < β, swap the pairs (σ(α), mα ) ↔ (σ(β), mβ ), giving χ̃α = M
1
1
and χ̃β = M
(ϕ′σ(α) + 2π(q + 1) − ϕβ ). Then χα − χ̃α = M
(2π + ϕ′σ(α) − ϕ′σ(β) ) > 0
1
and χα − χ̃β = M
(ϕβ − ϕα ) > 0. Hence the r entries with mα = q + 1 must occur at
the r largest indices α ∈ {N − r + 1, . . . , N }.

3. Finally, among indices with equal mα = mβ , any inversion α < β with σ(α) > σ(β) is
1
strictly reduced by swapping σ(α) ↔ σ(β), since χα − χ̃α = M
(ϕ′σ(α) − ϕ′σ(β) ) > 0 and
1
χα − χ̃β = M
(ϕβ − ϕα ) > 0.
The unique terminal configuration has σWtot (α) = α + r with mWtot (α) = q for 1 ≤ α ≤ N − r,
and σWtot (α) = α − (N − r) with mWtot (α) = q + 1 for N − r + 1 ≤ α ≤ N . Comparing with (50)
+r)
yields ϕ′σW (α) + 2πmWtot (α) = τ r (ϕ′ )α + 2π(qN
, proving (71).
N
tot

Lemma 6.4 (Quantized Jensen-excess inequality for center vortices). Suppose every plaquette
of the global minimizer U satisfies |θj,α | ≤ Θ < π/2, so Proposition 6.2 applies with winding
P
numbers w1 , . . . , wM ∈ Z and Wtot = M
j=1 wj . If at least one wj ̸= 0, then
2π 2
N −1
EW [U ] − EW [V ] >
cos Θ −
N
M


−

π 2 Θ2 sN
24M

provided M cos Θ ≥ N − 1.

(73)

Proof. By Euclidean time reflection (t, x1 ) 7→ (T − t, x1 ) (sending U ((t, x1 ), 0) 7→ U ((T − 1 −
t, x1 ), 0)−1 and U ((t, x1 ), 1) 7→ U ((T − t, x1 ), 1)), which exchanges ϕ ↔ ϕ′ , maps every plaquette
to a conjugate of its inverse (negating every θj,α , every wj , and Wtot ), and leaves EW [U ], EW [V ],
and all hypotheses invariant, we may assume Wtot ≥ 0 and write Wtot = qN + r with q ∈ Z≥0
∆α
1 PM
and r ∈ {0, . . . , N − 1}. Set θ̄α := M
j=1 θj,α = M ∈ [−Θ, Θ] and δj,α := θj,α − θ̄α . Then
PM
PN
j=1 δj,α = 0 for each α, while
α=1 δj,α = 2π(wj − Wtot /M ) for each j. Since g(u) := 1 − cos u
satisfies g ′′ (u) = cos u ≥ cos Θ > 0 on [−Θ, Θ], Taylor’s theorem with integral remainder around
θ̄α gives
cos Θ 2
g(θj,α ) ≥ g(θ̄α ) + g ′ (θ̄α )δj,α +
δj,α .
2
Summing over j = 1, . . . , M and α = 1, . . . , N cancels the linear term identically, and Cauchy–
Schwarz over α = 1, . . . , N yields
EW [U ] ≥ M

N 
X
α=1

1 − cos

∆α
M


+

21

2π 2 cos Θ



N



M
X

j=1



wj2 −

2
Wtot


M

.

(74)


(W

)

Applying Lemma 6.3 to the first term gives M α (1−cos(∆α /M )) ≥ M α (1−cos(∆α tot /M ))
2
2
2
2
(W )
with |∆α tot /M | ≤ Θ. Since 1 − cos u ≥ u2 (1 − u12 ) ≥ u2 (1 − Θ12 ) for |u| ≤ Θ, and since
P

α (τ

P

P

2

2

r (ϕ′ ) − ϕ) = 0 implies ∥∆(Wtot ) ∥2 = ∥τ r (ϕ′ ) − ϕ∥2 + 4π Wtot , we obtain
α
2
2
N

M

N
X
α=1

(W

∆α tot
1 − cos
M

)

!

1
≥
2M

Θ2
1−
12

!

∥τ

r

2
4π 2 Wtot
(ϕ ) − ϕ∥22 +

!

′

N

.

(75)

1
2 /(M N ) terms combine
Substituting into (74) and subtracting EW [V ] ≤ 2M
∥ϕ′ − ϕ∥22 , the Wtot
with coefficient

Θ2
1−
− cos Θ =
12

Z Θ
0

u
sin u −
du > 0
6


∀ Θ ∈ (0, π/2]

(76)

2 term and using ∥τ r (ϕ′ ) −
(indeed, sin u ≥ π2 u > 16 u on (0, π/2]). Dropping this nonnegative Wtot
ϕ∥22 < π 2 sN (Lemma 2.3(b)) yields

EW [U ] − EW [V ] >

M
 π 2 Θ2 s
2π 2 cos Θ X
1  ′
N
∥ϕ − ϕ∥22 − ∥τ r (ϕ′ ) − ϕ∥22 −
wj2 −
.
N
2M
24M
j=1

(77)

Now consider two cases:
• If r = 0, then τ 0 (ϕ′ ) = ϕ′ so the middle term vanishes; since some wj ̸= 0,
fact ≥ 2 if Wtot = 0, and ≥ N if Wtot ≥ N ), giving EW [U ] − EW [V ] >
which is strictly stronger than (73).
• If 1 ≤ r ≤ N − 1, then

2
j=1 wj ≥ 1 (in
2 Θ2 s
N
− π 24M
,
N

PM

2π 2 cos Θ

2
j=1 wj ≥ Wtot ≥ r, and Lemma 5.3 bounds the middle term by

PM

2π 2

M N r(N − r), whence
M
2π 2 r(N − r)
2π 2 cos Θ X
2π 2 r
N −r
wj2 −
≥
cos Θ −
N
M
N
N
M
j=1


2π 2
N −1
cos Θ −
,
N
M


≥


because r ≥ 1 and cos Θ − NM−r ≥ cos Θ − NM−1 ≥ 0. This proves (73).

6.4

Proof of Theorems 4 and 5

Proof of Theorem 5. By Lemma 2.1, it suffices to prove single-plane uniqueness modulo Gbdry
2 . Let U be a global minimizer of
on a two-dimensional cylinder Λ2 for a fixed pair (ϕ, ϕ′ ) ∈ DN
EW . Since EW [V ] < min{2, 1 + C(M, N )}, Lemma 6.1(b) guarantees |θj,α | < π/2 for all j, α,
so Proposition 6.2 applies. We show that wj = 0 for all j = 1, . . . , M under each of the three
hypotheses:
• Under (i) (N ∈ {3, 4}): |
vanish for every j.

π
1 P
α=1 θj,α | < N · 2 ≤ 2π, so the integer wj = 2π
α θj,α must

PN

• Under (ii) (N ≥ 5 and EW [V ] < N (1 − cos 2π
N )): if some wj ̸= 0, then |wj | ≥ 1 and
|θj,α | < π/2 force 2π|wj |/N < π/2, so convexity of 1 − cos on (−π/2, π/2) gives by Jensen’s
inequality
N
X

2πwj
EW [U ] ≥
(1 − cos θj,α ) ≥ N 1 − cos
N
α=1


a contradiction.
22


2π
≥ N 1 − cos
N


> EW [V ],


• Under (iii): Lemma 6.1(c) gives maxj,α |θj,α | ≤ Θ < π/2. Condition (13) implies M cos Θ >
N −1 and makes the right-hand side of (73) strictly positive, contradicting EW [U ] ≤ EW [V ]
if any wj ̸= 0.
Thus wj = 0 (hence Wtot = 0) and |θj,α | < π/2 for every plaquette j. Since u 7→ 1 − cos u is
strictly convex on (−π/2, π/2), Jensen’s inequality across j = 1, . . . , M for each fixed color α
yields

N X
M
N 
X
X
∆α
EW [U ] =
(1 − cos θj,α ) ≥ M
1 − cos
≥ EW [V ],
M
α=1 j=1
α=1
where the second inequality is Lemma 6.3 at Wtot = 0 (making the proof completely selfcontained). Equality EW [U ] = EW [V ] forces σ = id, m = 0, and θ1,α = · · · = θM,α =
′
(ϕ′α − ϕα )/M for every α, so every diagonal plaquette equals Pe (x) = ei(Φ −Φ)/M . By the Wilson′
loop identity at x0 = T in Proposition 6.2, Ω0 (T, 0) commutes with eiΦ and is therefore diagonal,
so U is Gbdry -equivalent to V by Proposition 2.2.
For the ALPHA SU(3) profile of [2, Eqs. (3.10), (3.12)] at η = 0, we have ϕ = (− π3 , 0, π3 )
2π π π
′
and ϕ′ = (−π, π3 , 2π
3 ), both strictly in D3 , with ϕ − ϕ = (− 3 , 3 , 3 ). At M = 3, EW [V ] =
2π
π
7
3[(1 − cos 9 ) + 2(1 − cos 9 )] ≈ 1.06371 < 5 = 1 + C(3, 3) (and EW [V ] decreases while
C(M, 3) increases with M ), so case (i) applies for all M ≥√3. For the
profile
√ SU(4) √
√ of [3,
Eq. (14)] at η = 0, the explicit boundary vectors ϕ = π4 (− 2, −(2 − 2), 2 − 2, 2) and
√
√
√
√
√
ϕ′ = π4 (−(2 + 2), −(4 − 2), 4 − 2, 2 + 2) satisfy ϕ1 < ϕ2 < ϕ3 < ϕ4 , ϕ4 − ϕ1 = 22 π < 2π,
√

ϕ′1 < ϕ′2 < ϕ′3 < ϕ′4 , and ϕ′4 − ϕ′1 = 2+2 2 π < 2π (so both lie strictly in D4 ), with ϕ′ − ϕ =
(− π2 , − π2 , π2 , π2 ). At M = 4, EW [V ] = 16(1 − cos π8 ) ≈ 1.21793 < 23
14 = 1 + C(4, 4), so case (i)
applies for all M ≥ 4.
Proof of Theorem 4. By Lemma 2.1, it suffices to verify the hypotheses of Theorem 5 uniformly
2 . Recall from Lemma 2.3(c) that E [V ] < π 2 sN ≤ π 2 N . Using the certified
over (ϕ, ϕ′ ) ∈ DN
W
2M
2M
2 < 98697 :
<
π
bracket 98696
10000
10000
2
Case 1: N = 3 (M > 3π4 ≈ 7.402, hence M ≥ 8). Since s3 = 8/3, for all M ≥ 8 we have
4π 2
π2
98697
17
≤
<
<
= 1 + C(8, 3) ≤ 1 + C(M, 3)
3M
6
60000
10
(Lean 4: su3_M8_no_flip_rational) and EW [V ] < 2. Theorem 5(i) applies.
2
2
Case 2: 4 ≤ N ≤ 9. Suppose M > π4 sN (which holds whenever M > π4 N , and also
at the refined odd-rank integers M = 12 for N = 5, M = 17 for N = 7, and M = 22 for
2s
N
N = 9). Then EW [V ] < π2M
< 2. Moreover, 5M ≥ 12N holds for every such pair (checking
N = 4 ⇒ M ≥ 10; N = 5 ⇒ M ≥ 12; N = 6 ⇒ M ≥ 15; N = 7 ⇒ M ≥ 17, where
14
C(17, 7) = 48
23 > 1; N = 8 ⇒ M ≥ 20; N = 9 ⇒ M ≥ 22, where C(22, 9) = 5 > 1; for
all 5M ≥ 12N with N ≥ 4, Lean 4 flip_coupling_ge_one proves C(M, N ) ≥ 1). Thus
EW [V ] < 2 = min{2, 1 + C(M, N )}. For N = 4, Theorem 5(i) applies immediately. For
2π
N ∈ {5, 6, 7, 8, 9}, since N 7→ N (1 − cos 2π
N ) = 2π h( N ) is strictly decreasing for N ≥ 5 (by
h′ (x) > 0 on (0, 2π/3] proved in Lemma 4.1) and 9(1 − cos 2π
9 ) > 2.105 > 2 > EW [V ] (verified
rationally in Layer 2 and by Arb in Layer 3), Theorem 5(ii) applies.
2
Case 3: All N ≥ 10 with M > π4 N . We have 40000M > 98696N , hence in particular
2
5M ≥ 12N . Thus EW [V ] < π2MN < 2 and C(M, N ) ≥ 1 (flip_coupling_ge_one), so EW [V ] <
min{2, 1 + C(M, N )}. Furthermore, for all N ≥ 10 and 5M ≥ 12N ,
EW [V ] <

1
NM
12
+ C(M, N ) =
>
N
2
2(N + M − 1)
35

(78)

(formally verified in Lean 4: coupling_plus_half_linear_lb). Therefore (66) gives
EW [V ]
2
35
7
<
=
≤ .
(12/35)N
6N
12
+
C(M,
N
)
2

u := sin2 Θ ≤ 1

23

(79)


35
9
Since 1 −
(Lean 4: cos_theta_gt_three_fifths), we obtain
√u > 1 − 36N > 25 for all N ≥ 10
arcsin t
cos Θ = 1 − u > 5 . Next, because t 7→ t is strictly increasing on (0, 1), for all u ∈ (0, 7/12]
we have
p
√ !2
arcsin u
3
Θ2
arcsin( 7/12)2
√
=
≤
< ,
(80)
u
u
7/12
2

where the last inequality is equivalent to sin( 7/8) > 7/12, i.e., cos( 7/2) < − 61 (verified
exactly in Q in Layer 2 and by 256-bit Arb in Layer 3: the ratio is 1.294926 < 1.5). Combining (80)
35
with u < 6N
and sN ≤ N gives
p

p

p

Θ2 N sN
(3/2)(35/(6N ))N 2
35
<
=
N.
48
48
192
Finally, since 40000M ≥ 98696N and N ≥ 10, we have
M cos Θ >

3
35
Θ2 N sN
M > (N − 1) +
N > (N − 1) +
,
5
192
48

(81)

where the middle rational inequality 5(192(N − 1) + 35N ) < 3 · 192M is formally proved for
all N ≥ 10 in Lean 4 (universal_vortex_closure_N_ge_10). Thus Theorem 5(iii) applies
uniformly for every N ≥ 10, completing the proof.

7

Discussion and Open Conjecture

Our theorems determine the exact asymptotic scaling of the LNWW stability condition (6):
the sharp threshold is neither O(1) (ruled out for all N ≥ 3 by localized ZN center vortices
2
and Weyl permutations) nor Θ(N 2 ) (broken by our linear bound M > π4 N ), but strictly linear
Θ(N ), governed physically by the competition between a uniform Abelian color-electric flux of
2
2π 2
action ∼ 2π
M and a localized ZN center vortex of action ∼ N .
This flux-versus-vortex competition mirrors classical energy-sector analyses in SU(N ) gauge
theories with ’t Hooft twisted boundary conditions on tori [7], where ZN center fluxes label
competing classical minima. In the lattice Schrödinger functional [1, 2, 3], fixed Dirichlet
boundary links in the open Weyl alcove DN select a unique Abelian classical background V , but
our obstructions show that on small two-dimensional areas M ≤ N − 1 the ZN center-vortex
sector still undercuts V near the alcove vertices, while Theorems 3 and 4 show that M = Θ(N )
suffices to exclude all non-trivial winding sectors.
For large-N studies of the Schrödinger functional running coupling [3], replacing M = Θ(N 2 )
by M = Θ(N ) removes the artificial quadratic growth in the rigorous uniqueness bound for the
tree-level (ct = 1) background expansion. Similarly, for SU(3) and SU(4), Theorem 5 certifies
the standard ALPHA boundary profiles down to L/a = 2 (T = L) for the unweighted tree-level
Wilson action (ct = 1, matching [1] and the tree-level expansion of [2, 3]). We emphasize that
non-perturbative O(a)-improved simulations with ct (g02 ) ̸= 1 modify the weights of boundaryadjacent temporal plaquettes and shift the classical minimizer at O(g02 ), and therefore lie outside
the scope of the present ct = 1 theorems.
∗ (N ) ≤ ⌈ π 2 N ⌉ for all
A narrow constant-factor gap remains for the Wilson action: N ≤ MW
4
2s
π2
N
N ≥ 3. The factor 4 ≈ 2.467 enters through our global flip-exclusion bound EW [V ] < π2M
< 2.
Limited numerical probes via Riemannian gradient descent in the reduced two-dimensional (W, Pj )
variables on selected near-vertex pairs at (N, M ) ∈ {(2, 1), (2, 2), (3, 3), (3, 4), (4, 4), (4, 5), (5, 5)}
(Appendix A) did not uncover any counterexample, offering modest heuristic support for the
following sharp conjecture.
Conjecture 7.1 (Sharp Wilson threshold). For every N ≥ 3 and every dimension D ≥ 2, the
sharp global-uniqueness threshold of the unweighted Wilson action on the open fundamental
∗ (N ) = N .
domain DN is MW
24


A

Four-Layer Verification Bundle and Scope Concordance

To ensure full reproducibility, the algebraic, rational, interval, and finite-lattice calculations
accompanying this manuscript are organized in four independent verification layers at https:
//github.com/lluiseriksson/sf-global-minimum-thresholds:
1. Layer 1 (Lean 4.36.0 pure-Init): Under the toolchain leanprover/lean4:v4.36.
0, the source file lean/SFGlobalMin.lean proves 28 machine-checked declarations (25
structural/algebraic lemmas plus 3 elementary integer arithmetic checks) that compile cleanly under lake build –wfail with zero warnings, zero Mathlib, zero sorry,
zero native_decide, and zero Classical.choice. Every declaration audited by lean/
AuditAxioms.lean depends solely on {propext, Quot.sound} or no axioms (verbatim output archived in certs/lean_axioms.txt). The real-valued analytic steps (Euler–Lagrange,
Rellich/Schur–Horn, spectral reduction, Jensen excess, and transfer of constrained or inequality integer surrogates to R) are proved in the manuscript rather than in Lean.
2. Layer 2 (Zero-float exact Q verifier): The script src/verify_zero_float.py is
self-audited by Python ast with (0, 0, 0) float literals, float casts, and floating-point
imports. It certifies Machin rational bounds on π 2 , alternating Taylor bounds for cos
checking the closed-form obstruction inequalities of Theorem 2 (boundary margins for
2≤p
M ≤ N − 1 and explicit interior-ϵ bounds at M = N − 1) and (58) across 3 ≤ N ≤ 32,
cos( 7/2) < −1/6 for (80), cmin (N ) > 2 for 5 ≤ N ≤ 9, Table 1 through N = 200, and
both ALPHA profiles.
3. Layer 3 (Like-for-like outward-rounded intervals): The script src/certify_
intervals.py executes the same certification algorithm in both 256-bit√Arb ball arithmetic (python-flint) and 85-dps mpmath.iv (with arcsin(x) = atan2(x, 1 − x2 )), using
native outward-rounded floor/ceiling brackets and asserting flip and vortex exclusion over
every vertex pair q = 1, . . . , ⌊N/2⌋. Both backends produce identical integer thresholds
and overlapping 15-decimal outward enclosures on all margins, closed-form obstruction
expressions (3 ≤ N ≤ 20, with interior-ϵ bounds at M = N − 1), and ALPHA profiles.
4. Layer 4 (Non-tautological 4D/2D finite-lattice suite): The modules src/lattice_
verify.py and tests/test_suite.py pass 19/19 tests under pytest -v -W error. The
suite constructs explicit SU(N ) link configurations on L3 × T slabs with genuine Dirichlet
boundaries, checks random interior 4D gauge invariance to < 10−12 (for all T ≥ 2 slabs),
verifies the 2D telescopic reconstruction to < 4 × 10−15 , evaluates explicit 4D centervortex link fields (consistent with Wilson failure and non-failure of that witness for SM at
M = N − 1, and joint failure at M ≤ N − 2; Table 3), evaluates explicit 4D M = 1 Wilson
transposition and Manton cyclic-shift link fields (N = 3, . . . , 6, matching the analytical
gap to < 10−7 ), and runs limited Riemannian gradient-descent probes in the reduced 2D
(W, Pj ) variables at (N, M ) ∈ {(2, 1), (2, 2), (3, 3), (3, 4), (4, 4), (4, 5), (5, 5)}.
Table 2 records the exact scope of each verification layer, distinguishing machine-checked
algebraic/integer components from paper analytic proofs.

References
[1] M. Lüscher, R. Narayanan, P. Weisz, and U. Wolff, The Schrödinger functional: a
renormalizable probe for non-Abelian gauge theories, Nucl. Phys. B 384 (1992) 168–228,
hep-lat/9207009.
[2] M. Lüscher, R. Sommer, P. Weisz, and U. Wolff, A precise determination of the running coupling in the SU(3) Yang–Mills theory, Nucl. Phys. B 413 (1994) 481–502, hep-lat/9309005.
25


Table 2: Exact scope concordance between manuscript results and verification layers.
Manuscript Result

Layer 1 (Lean 4.36.0 pure-Init)

Layers 2–4 (Exact Q / Arb+iv
/ 4D Lattice)

Prop. 2.2 (2D bijection)

Forward telescoping & inverse
reconstruction-closure (7 decls);
orbit bijection in paper
Integer-scaled vertex sum, norm,
sN bounds (4 decls)
Paper proof (S 3 geometry +
Eq. (32))
Arithmetic leaf 22 < 5 (1 decl);
paper analytic proof for all N ≥ 3

Inverse 2D link/plaquette
match (< 4 × 10−15 )

Lem. 2.3 (alcove
norm/ceil)
Thm. 1 (SU(2), M ≥ 1)
Thm. 2 (obstructions)

Thm. 3 (Manton exact)

Thms. 4–5 (Wilson linear)

Integer-scaled surrogates for τ r ,
vertex drop, integer iff, quad
descent, M = 1 gap
25N 2 − 100N + 81 ≥ 6 (8 decls);
Rellich/Bessel in paper
Integer-scaled flip coupling, C ≥ 1
concave branch, C ≥ 1,
C + 12 > 12
35 N , N ≥ 10 closure,
SU(3) M = 8 leaf (8 decls); EL &
Jensen in paper

Exact Q + Arb/iv vertex
maxima
Reduced-variable (W, Pj )
probes (M = 1, 2)
Closed-form Q (N ≤ 32),
Arb/iv (N ≤ 20, interior ϵ at
M = N − 1); explicit 4D links
(N ≤ 6, Table 3)
Closed-form Q/Arb (M = 1);
explicit 4D link checks at
M = N − 1, M ≤ N − 2, and
M = 1 (N ≤ 6)
p
Q (π 2 , cos 7/2 < −1/6,
cmin (5..9) > 2, ALPHA
profiles); Arb256 + iv85
cross-check

Table 3: Selected 4D L3 × T finite-lattice center-vortex witnesses (ϵ = 10−4 , strictly inside DN ,
zero magnetic action) illustrating both the strict Wilson-versus-Manton separation at M = N − 1
and joint failure at M ≤ N − 2.
N

T

L

M

4D
EW
[U ]

4D
EW
[V ]

4D
EM
[U ]

4D
EM
[V ]

3
3
4
4
5
5
6
6

2
1
3
2
2
3
5
2

1
2
1
1
2
1
1
2

2 (N − 1)
2 (N − 1)
3 (N − 1)
2 (N − 2)
4 (N − 1)
3 (N − 2)
5 (N − 1)
4 (N − 2)

4.500000
18.000001
4.000000
4.000000
13.819660
3.454915
3.000000
12.000000

4.999274
19.997098
4.205065
5.170906
14.185578
4.350336
3.045748
14.582264

13.159473
52.637891
9.869605
9.869605
31.582735
7.895684
6.579736
26.318946

13.156841
52.627363
9.867631
14.801446
31.576418
10.525473
6.578420
32.892102

26


[3] B. Lucini and G. Moraitis, The running of the coupling in SU(N ) pure gauge theories, Phys.
Lett. B 668 (2008) 226–232, arXiv:0805.2913.
[4] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974) 2445–2459.
[5] N. S. Manton, An alternative action for lattice gauge theories, Phys. Lett. B 96 (1980)
328–330.
[6] T. Kato, Perturbation Theory for Linear Operators, 2nd ed., Springer, Berlin (1995).
[7] G. ’t Hooft, A property of electric and magnetic flux in non-Abelian gauge theories, Nucl.
Phys. B 153 (1979) 141–160.

27

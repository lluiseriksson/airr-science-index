# Topological Disproof of Non-Abelian Griffiths Inequalities in 3D and 4D SU(2) and Sp(N) Lattice Yang-Mills Theory: Frobenius-Schur Sign Obstructions, Embedded Lattice Mobius Loops, and Exact Z2/Z3/Z Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1F8QB3DZFZ8HEVF9/](https://airr.science/papers/ARR-2026-1F8QB3DZFZ8HEVF9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1F8QB3DZFZ8HEVF9/ARR-2026-1F8QB3DZFZ8HEVF9-v1.pdf](https://airr.science/papers/ARR-2026-1F8QB3DZFZ8HEVF9/ARR-2026-1F8QB3DZFZ8HEVF9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1F8QB3DZFZ8HEVF9` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills theory, non-Abelian Griffiths inequalities, Frobenius-Schur indicator, embedded lattice Mobius band, SU(2) and Sp(N) Wilson loops, Kotecky-Preiss cluster expansion, crosscap-parity dichotomy, homological area separation, zero-float interval certification, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 5.47/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261f8qb3dzfz8hevf9.v1](https://n2t.net/ark:/77985/a1arr20261f8qb3dzfz8hevf9.v1)

## How to Cite

> Lluis Eriksson (2026). Topological Disproof of Non-Abelian Griffiths Inequalities in 3D and 4D SU(2) and Sp(N) Lattice Yang-Mills Theory: Frobenius-Schur Sign Obstructions, Embedded Lattice Mobius Loops, and Exact Z2/Z3/Z Separation. AIRR.SCIENCE, ARR-2026-1F8QB3DZFZ8HEVF9 (v1). https://airr.science/papers/ARR-2026-1F8QB3DZFZ8HEVF9/

```bibtex
@article{arr_2026_1f8qb3dzfz8hevf9,
  author  = {Lluis Eriksson},
  title   = {{Topological Disproof of Non-Abelian Griffiths Inequalities in 3D and 4D SU(2) and Sp(N) Lattice Yang-Mills Theory: Frobenius-Schur Sign Obstructions, Embedded Lattice Mobius Loops, and Exact Z2/Z3/Z Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1F8QB3DZFZ8HEVF9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-1F8QB3DZFZ8HEVF9/},
}
```

## Abstract

We unconditionally disprove both Griffiths' First and Second Inequalities for four- and three-dimensional pure SU(2) and Sp(N) Wilson lattice Yang-Mills theory on infinite Z^3 and Z^4 (and on every standard periodic torus Z^d_M with M >= 5L + 14), establishing a sharp dimensional dichotomy between d = 2 (where every simple closed Wilson loop obeys Griffiths I and II for all couplings beta > 0) and d >= 3. The obstruction is purely topological and representation-theoretic: any Haar integral over a closed or bounded non-orientable surface carrying a pseudoreal representation R (Frobenius-Schur indicator nu_2(R) = -1, such as the fundamental representations of SU(2) and Sp(N)) acquires the exact factor nu_2(R)^c / d_R^c per crosscap c, via an elementary 4-frame quaternionic identity for SU(2) and Schur's lemma in general. On closed cell complexes of non-orientable genus c, this yields a sharp crosscap-parity dichotomy: on RP^2 (c = 1) even two elementary plaquettes have strictly negative covariance at strong coupling (approaching -1/8 for m = 2 plaquettes as beta -> 0+), forcing 10-digit certified non-perturbative zero-crossings beta_*(1,2) in [4.45856602432, 4.45856602461], beta_*(1,3) in [5.77325067518, 5.77325067547], and beta_*(1,4) in [7.18044541200, 7.18044541229], whereas on the Klein bottle (c = 2) and all even-crosscap or orientable surfaces Cov(u(P_1), u(P_2)) > 0 identically for all beta > 0. On infinite Z^d (d >= 3), we construct an explicit one-parameter family C_L of simple embedded closed Wilson loops (starting at the 32-link loop C_2) whose minimal Z_2-spanning surfaces are uniquely embedded non-orientable Mobius bands: exactly 4 bands of area 16 for C_2 (sharing 9 common plaquettes Q_2, certified across all 2^24 chains in 5,301 DFS nodes) and exactly 3 bands of area 4L + 8 for every L >= 3 (proved via Coordinate-Clamp Retraction and All-L Slab-Contraction Induction from the L = 3 base case certified across 2^40 chains in 43,367 DFS nodes). Coupling these classifications with a complex-disk Kotecky-Preiss cluster expansion and a transfer-matrix Rayleigh-quotient large-beta free-energy floor yields unconditional non-asymptotic certification of E[u(U_{C_2})] < 0, Cov(u(U_{C_2}), u(U_Q)) < 0 for all Q in Q_2, and d/dbeta E[u(U_{C_2})] < 0 for all beta in (0, 10^{-39}] (d = 3) and (0, 10^{-43}] (d = 4), together with a mandatory non-perturbative zero-crossing beta_*(C_2, d) in (beta_0(d), infinity). Finally, center-symmetry selection rules on C_L produce an exact four-way separation across gauge groups: negative linear O(beta^{4L+8}) for SU(2)/Sp(N), positive linear O(beta^{4L+8}) for even-rank SO(2k) (k >= 2), quadratic O(beta^{(L-1)^2}) for SU(3) QCD via Z_3-triality, and doubled quadratic O(beta^{2(L-1)^2}) for U(1) and SU(N) (N >= 4) via integer linking numbers. All algebraic, topological, and combinatorial backbones are machine-checked in standalone Init-only Lean 4.36.0 (27/27 theorems, 0 sorry, 0 Classical.choice), and all exact Z_2 exhaustions and 50-digit interval bounds are independently verified by an AST-audited zero-float certifier (PASS_ZERO_FLOAT, 7/7 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-1F8QB3DZFZ8HEVF9 v1 [Mathematical physics] 13 Dec 2026

Topological Disproof of Non-Abelian Griffiths
Inequalities in 3D and 4D
SU(2) and Sp(N ) Lattice Yang–Mills Theory:
Frobenius–Schur Sign
Obstructions, Embedded Lattice Möbius Loops, and
Exact Z2/Z3/Z Separation
Lluı́s Eriksson
Independent Research Laboratory, Eriksson Lab
https://airr.science

December 9, 2026

Abstract
In Abelian lattice gauge theories (ZN , U(1)), Ginibre’s correlation inequalities guarantee that
every Wilson loop expectation is nonnegative (Griffiths I: Eβ [χ(UC )] ≥ 0) and nondecreasing
in every plaquette coupling (Griffiths II: ∂βQ Eβ [χ(UC )] = Covβ (χ(UC ), u(UQ )) ≥ 0). Whether
analogous ferromagnetic correlation inequalities hold for non-Abelian SU(N ) Wilson lattice gauge
theory has been a long-standing structural question in constructive mathematical physics. We
resolve this question negatively for pure SU(2) and Sp(N ) (N ≥ 1) Wilson lattice Yang–Mills
theory in every dimension d ≥ 3 (specifically on infinite Z3 and Z4 and every periodic torus
ZdM , M ≥ 24), proving that both Griffiths I and Griffiths II fail unconditionally even for simple
(embedded, non-self-intersecting) closed fundamental Wilson loops, and identifying the exact
topological-representation-theoretic mechanism: the quaternionic Frobenius–Schur indicator
ν2 (R) = −1 on non-orientable lattice Möbius bands.
Our main results are fourfold:
1. Exact Closed-Form Laws and Crosscap-Parity Dichotomy on Non-Orientable 2-Complexes
(Theorem 1.1): On an m-plaquette Möbius band Mm , exact spanning-tree gauge fixing
yields Eβ,Mm [ d1R χR (U∂Mm )] = ν2d(R)
(cR (β)/c0 (β))m for every compact Lie group G and
R
irrep R. On a closed non-orientable surface Nc = #c RP 2 (c crosscaps, m ≥ 2 plaquettes),
the two-plaquette covariance Cov(u(P1 ), u(P2 )) obeys a sharp parity dichotomy: for SU(2)
and Sp(N ) it is strictly positive for all β > 0 on every orientable and even-crosscap surface
(e.g., Klein bottle c = 2), but strictly negative at strong coupling on every odd-crosscap
surface (reaching −1/8 as β → 0+ on 2-plaquette RP 2 ), crossing zero to strictly positive
at 10-digit interval-certified thresholds β∗ (1, 2) ∈ [4.45856602432, 4.45856602461], β∗ (1, 3) ∈
[5.77325067518, 5.77325067547], and β∗ (1, 4) ∈ [7.18044541200, 7.18044541229].
2. Explicit Embedded Lattice Möbius Loops CL ⊂ Z3 ⊂ Zd and Exact Minimal Z2 -Surface
Classification (Theorem 1.2): We construct an explicit parametric family of width-1 embedded
lattice Möbius bands ΣL ⊂ Z3 ⊂ Zd (L ≥ 2, |ΣL | = 4L + 8 plaquettes) whose boundaries
CL = ∂Z2 ΣL are single, simple, non-self-intersecting closed loops of length 8L + 16. Via a
Coordinate-Clamp Retraction Theorem, exact bitwise Z2 exhaustion at L = 2, 3, and an all-L
d
Slab-Contraction Induction, we prove in all dimensions d ≥ 3 that AreaZZ2 (C2 ) = 16 (with
d

exactly 4 minimal surfaces, all embedded Möbius bands) and AreaZZ2 (CL ) = 4L + 8 for every
L ≥ 3 (with exactly 3 minimal surfaces, all embedded Möbius bands).
3. Unconditional Non-Asymptotic Disproof of Griffiths I & II on Infinite Z3 and Z4 and Mandatory Zero-Crossing (Theorem 1.3): Using a complex-disk Kotecký–Preiss cluster expansion and
Cauchy derivative estimates, we certify explicit thresholds β0 (3) = 10−39 and β0 (4) = 10−43

1


such that for pure SU(2) Wilson Yang–Mills on every torus ZdM (M ≥ 24) and in the
infinite-volume Gibbs state on Zd (d ∈ {3, 4}), all three inequalities Eβ,Zd [u(UC2 )] < 0,
Covβ,Zd (u(UC2 ), u(UQ )) < 0 (for every plaquette Q in the 9-plaquette common core of the 4
d
minimal bands), and dβ
Eβ,Zd [u(UC2 )] < 0 hold for every β ∈ (0, β0 (d)]. Combining this with
a four-line bi-invariant geodesic proof that limβ→∞ Eβ,Zd [u(UC2 )] = +1 proves a mandatory
non-perturbative zero-crossing β∗ (C2 , d) ∈ (β0 (d), ∞), in sharp contrast with d = 2 where
both Griffiths I and II hold universally for every simple loop and every compact G.
4. Exact Four-Way Homological & Frobenius–Schur Separation Across Gauge Groups (Theorem 1.4): On the single loop family CL ⊂ Z3 ⊂ Zd , linking-number calibration and
center-symmetry selection rules rigorously separate compact gauge groups into four sharply
distinct strong-coupling regimes: SU(2) and Sp(N ) (strictly negative, linear area 4L + 8),
even-rank SO(2k) (k ≥ 2, Z2 center, strictly positive, linear area 4L + 8), SU(3) (Z3 center,
quadratic lower bound ≥ (L − 1)2 with baryon-junction upper bound L2 + 6L + 6), and U(1)
together with SU(N ) (N ≥ 4, quadratic exponent ≥ 2(L − 1)2 and orientable upper bound
2L2 + 8L + 2).
The algebraic, combinatorial, and homological backbone is formally verified in standalone Initonly Lean 4.36.0 (27/27 theorems, zero sorryAx, zero Classical.choice), and all exact bitwise
exhaustions and 50-digit interval bounds are verified by an AST-audited zero-float certifier
(PASS ZERO FLOAT, 7/7 pytest).

Contents
1 Introduction and Main Results
1.1 Statement of Main Theorems . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

2
3

2 Frobenius–Schur Algebra and Exact Non-Orientable 2-Complex Laws
2.1 Elementary 4-Frame Quaternionic Proof and General Schur Lemma . . . . . . . . .
2.2 Proof of Theorem 1.1 (Möbius Band and Closed Surfaces Nc ) . . . . . . . . . . . . .

5
5
6

3 Embedded Lattice Möbius Loops in Z3 ⊂ Zd and Exact Minimal-Surface Classification
8
3.1 Explicit Construction of ΣL and CL (L ≥ 2) . . . . . . . . . . . . . . . . . . . . . . .
8
3.2 Coordinate-Clamp Retraction and All-L Slab-Contraction Induction . . . . . . . . .
8
4 Non-Asymptotic Disproof of Griffiths I & II on Infinite Z3 and Z4

10

5 Exact Four-Way Homological Separation Across Gauge Groups

13

6 Verification Architecture and Open Problems

14

1

Introduction and Main Results

Correlation inequalities are among the most powerful non-perturbative tools of equilibrium statistical
mechanics and constructive quantum field theory. In Abelian lattice gauge theories with compact
gauge group G ∈ {ZN , U(1)} and pure Wilson action [1]
⃗ =
SΛ (U ; β)

X

βP u(UP ),

u(U ) :=

P ∈PΛ

1
Re Tr(U ),
N

βP > 0,

(1)

Ginibre’s inequality [4, 6] implies both of Griffiths’ classical ferromagnetic inequalities [2, 3] for every
closed loop C and every character χ:
(Griffiths I)

Eβ,Λ
⃗ [χ(UC )] ≥ 0,

(Griffiths II)

∂
χ(UC ), u(UQ )
E ⃗ [χ(UC )] = Covβ,Λ
⃗
∂βQ β,Λ
2

(2)


≥ 0.

(3)


From (2)–(3) flow immediate monotonicity in the volume and couplings, existence of infinite-volume
limits of all Wilson loops, and exact comparison inequalities between string tensions [6, 11].
For non-Abelian compact gauge groups such as SU(2), Sp(N ), SO(N ), and SU(3), reflection
positivity [5] yields positivity of reflection-symmetric Wilson loops (such as planar rectangles WR×T ),
while strong-coupling expansions on Zd take the form of signed surface sums in which non-orientable
sheets enter for self-dual groups [12, 14, 13]. However, whether Griffiths’ inequalities (2)–(3) can
fail dynamically for simple (embedded, non-self-intersecting) closed fundamental Wilson loops in
pure SU(2) and Sp(N ) Wilson theory on the standard hypercubic lattices Z3 and Z4 —and how
to construct explicit embedded loops whose minimal spanning surfaces force a net negative sign
and negative coupling derivatives—has lacked a concrete, certified lattice witness. (Note that selfintersecting loops trivially violate (2) even at β = 0: for a doubly-traversed plaquette P 2 in SU(2),
u(UP2 ) = 2u(UP )2 − 1 has Haar expectation E0 [u(UP2 )] = − 12 < 0. By contrast, for every simple
closed loop C traversing each edge at most once, E0 [χR (UC )] = 0 identically for every nontrivial
irrep R, so any sign at β > 0 is purely dynamical and topological.)
In this paper we prove that in every dimension d ≥ 3 (in particular for 3D and 4D pure Wilson
Yang–Mills theory on Z3 and Z4 ), both Griffiths I and Griffiths II fail unconditionally for
simple embedded fundamental Wilson loops in SU(2) and Sp(N ) (N ≥ 1). The obstruction is neither
a finite-volume artifact nor a self-intersection effect: it is the topological coupling between nonorientable minimal lattice Möbius bands embedded in Z3 ⊂ Zd and the quaternionic Frobenius–Schur
indicator
Z
ν2 (R) :=
χR (g 2 ) dµHaar (g) ∈ {−1, 0, +1},
(4)
G

which equals −1 for pseudoreal (quaternionic) irreps such as the fundamental representations of
SU(2) and Sp(N ), +1 for real (orthogonal) irreps such as SO(N ) and all adjoint representations,
and 0 for complex irreps such as the fundamental representation of SU(N ) for N ≥ 3 and U(1).

1.1

Statement of Main Theorems

b is its
Throughout, G is a compact connected Lie group with normalized Haar measure dµHaar , G
set of equivalence
classes of unitary irreps with character χR and dimension dR = χR (I), and
R
cR (β) := d1R G eβu(U ) χR (U ) dµHaar (U ) are the Peter–Weyl coefficients of the Wilson Boltzmann
factor (cj (β) =

c (β)
2I2j+1 (β)
I
(β)
1
> 0 and aj (β) := c0j (β) = 2j+1
β
I1 (β) > 0 for G = SU(2), j ∈ 2 Z≥0 ).

Theorem 1.1 (Exact Non-Orientable 2-Complex Laws and Crosscap-Parity Dichotomy). Let G be
any compact Lie group with Wilson action (1) (βP > 0).
(a) Exact Möbius-Band Law: Let Mm (m ≥ 1) be the m-plaquette Möbius band cell complex
b
whose boundary C = ∂Mm is a single simple closed loop of length 2m. Then for every R ∈ G
and every β1 , . . . , βm > 0,


m
ν2 (R) Y cR (βk )
1
Eβ,M
χR (U∂Mm ) =
.
(5)
⃗
m d
dR
c0 (βk )
R
k=1

In particular, for G = SU(2) and every half-integer spin j ∈ Z≥0 + 12 (ν2 (j) = −1),
χ (U

)

∂Mm
1
Eβ,Mm [ j 2j+1
] = − 2j+1
(I2j+1 (β)/I1 (β))m is strictly negative and strictly decreasing in β
1
on (0, ∞), violating both Griffiths I and II at every coupling β > 0 and approaching − 2j+1
as
β → ∞.

(b) Closed-Surface Partition Function and Crosscap-Parity Dichotomy: On any closed
2-manifold Σ decomposed into m ≥ 2 plaquettes—either orientable of genus g (χ(Σ) = 2 − 2g,
c = 0) or non-orientable Nc = #c RP 2 with c ≥ 1 crosscaps (χ(Σ) = 2 − c)—the exact partition
function is
ZΣ (β1 , . . . , βm ) =

X
b
R∈G

χ(Σ)

ν2 (R)c dR

m
Y
k=1

3

cR (βk )

(with 00 := 1 when c = 0).

(6)


For G = SU(2) at uniform coupling β1 = · · · = βm = β > 0, the two-plaquette covariance
CovΣ,β (u(UP1 ), u(UP2 )) obeys a sharp parity dichotomy:
 If Σ is orientable or has even crosscap number c = 2k (e.g., the Klein bottle c = 2), then
CovΣ,β (u(UP1 ), u(UP2 )) > 0 identically for all β > 0.
 If Σ = N2k+1 has odd crosscap number c = 2k + 1 (e.g., RP 2 , c = 1), then
CovΣ,β (u(UP1 ), u(UP2 )) < 0 for all sufficiently small β > 0 (with limβ→0+ CovRP 2 ,m=2 =
−1/8), and on RP 2 (c = 1, m = 2, 3, 4) it crosses zero to strictly positive at the 50-digit
interval-certified thresholds

β∗ (1, 2) ∈ [4.45856602432, 4.45856602461], β∗ (1, 3) ∈ [5.77325067518, 5.77325067547],
β∗ (1, 4) ∈ [7.18044541200, 7.18044541229].
Theorem 1.2 (Embedded Lattice Möbius Loops CL ⊂ Z3 ⊂ Zd and Exact All-L Classification).
For every integer L ≥ 2, let ΣL ⊂ P(Z3 × {0}d−3 ) ⊂ P(Zd ) (d ≥ 3) be the explicit set of 4L + 8 unit
plaquettes defined in Section 3. Then:
(a) ΣL is a connected, embedded, non-orientable lattice Möbius band of Euler characteristic χ(ΣL ) = 0
(every interior edge has multiplicity 2), and its Z2 -boundary CL := ∂Z2 ΣL is a single, simple
(non-self-intersecting, every vertex of degree 2) closed Wilson loop of length 8L + 16 inside the
bounding box BL := [−1, L + 1] × [−1, L] × [0, 2] ⊂ Z3 .
(b) Coordinate-Clamp Retraction: For any loop C ⊂ B in a finite 3D box B ⊂ Z3 ⊂ Zd (d ≥ 3)
and any coefficient group A ∈ {Z2 , Z3 , Z}, every minimal-area finite A-2-chain S ∈ C2 (Zd ; A)
with ∂A S = C in all of infinite Zd —and on every periodic torus ZdM with M ≥ diam∞ (B) +
AreaA (C) + 4—lies wholly inside B.
(c) Exact Minimal Z2 -Surface Classification (All L ≥ 2, All d ≥ 3): In all of infinite Zd
(d ≥ 3) and on every periodic torus ZdM with M ≥ 5L + 14 (in particular M ≥ 24 for L = 2 and
M ≥ 29 for L = 3):
d

 For L = 2 (32-link loop C2 ), AreaZZ2 (C2 ) = 16 and there are exact 4 minimal Z2 -surfaces
(1)

(4)

{Σ2 , . . . , Σ2 }, all four of which are connected embedded non-orientable Möbius bands
T
(k)
(χ = 0) sharing a common 9-plaquette core Q2 := 4k=1 Σ2 .
d

 For every L ≥ 3 ((8L + 16)-link loop CL ), AreaZZ2 (CL ) = 4L + 8 and there are exactly
(1)

(2)

(3)

3 minimal Z2 -surfaces {ΣL , ΣL , ΣL }, all three of which are connected embedded nonorientable Möbius bands (χ = 0) sharing 4L + 3 common plaquettes.
Theorem 1.3 (Unconditional Non-Asymptotic Disproof of Griffiths I & II on Z3 and Z4 and
Mandatory Sign Reversal). Consider pure Wilson Yang–Mills theory on Zd (d ≥ 2) and on periodic
tori ZdM .
(a) Sharp 2D Positivity (d = 2): On Z2 with free boundary conditions, for every compact Lie group
G whose Wilson kernel has cR (β) ≥ 0 with cR (β)/c0 (β) strictly increasing in β (in particular all
SU(N ), Sp(N ), SO(N ), U(1)) and every simple closed loop C ⊂ Z2 enclosing area A(C) ≥ 1,
both Griffiths I and Griffiths II hold unconditionally: Eβ,Z2 [ d1R χR (UC )] = (cR (β)/c0 (β))A(C) > 0
1
and ∂β∂Q Eβ,Z
⃗ 2 [ dR χR (UC )] ≥ 0 for every plaquette Q.
(b) Unconditional Disproof in d = 3 and d = 4 (Non-Asymptotic): For G = SU(2) in d = 3
and d = 4, set β0 (3) := 10−39 and β0 (4) := 10−43 . Uniformly for every periodic torus ZdM
(M ≥ 24) and in the unique infinite-volume Gibbs state on Zd , every β ∈ (0, β0 (d)] satisfies

4


simultaneously
Eβ,Zd [u(UC2 )] < 0,
Covβ,Zd u(UC2 ), u(UQ )


=

∂
E d [u(UC2 )] < 0
∂βQ β,Z
d
E d [u(UC2 )] < 0.
dβ β,Z

(7)
(∀ Q ∈ Q2 ),

(8)
(9)

More generally, for every G = Sp(N ) (N ≥ 1), every L ≥ 2, and every d ≥ 3,
nL
1
Eβ,Zd [ 2N
Tr(UCL )] = − 2N
(cfund (β)/c0 (β))4L+8 + O(β 4L+9 ) < 0 (with n2 = 4 and nL = 3 for
+
L ≥ 3) as β → 0 .
(c) Mandatory Non-Perturbative Zero-Crossing: Because C2 is contractible in Zd (d ≥ 3),
bi-invariant geodesic telescoping combined with the Rayleigh free-energy floor u1 (β) ≥ β1 ln 2I1β(β)
proves limβ→∞ Eβ,Zd [u(UC2 )] = +1 uniformly in M ≥ 24. Consequently, for d ∈ {3, 4} and
M
every M ≥ 24, Eβ,Zd [u(UC2 )] (and any weak-coupling cluster point in infinite volume) must
M
vanish at a non-perturbative sign-reversal coupling β∗ (C2 , d) ∈ (β0 (d), ∞).
Theorem 1.4 (Exact Four-Way Homological and Center-Symmetry Separation on CL ). For every
L ≥ 3 and every dimension d ≥ 3, the minimal-area A-2-chain spanning the simple loop CL ⊂ Z3 ⊂
Zd obeys the exact separation
d

AreaZZ2 (CL ) = 4L + 8

(exact for all L ≥ 3),

(10)

Zd

(exact = L2 + 6L + 6 for L = 3, 4, 5),

(11)

Zd

(exact = 2L2 + 8L + 2 for L = 3, 4, 5).

(12)

(L − 1)2 ≤ AreaZ3 (CL ) ≤ L2 + 6L + 6
2(L − 1)2 ≤ AreaZ (CL ) ≤ 2L2 + 8L + 2

Consequently, in pure Wilson lattice gauge theory on Zd (d ≥ 3) as β → 0+ , center-symmetry
selection rules and Frobenius–Schur indicators rigorously separate compact gauge groups on the single
loop family CL into four sharply distinct regimes:
(i) SU(2) and Sp(N ) (N ≥ 1; center Z2 , ν2 (fund) = −1): strictly negative leading term
3
− 2N
(cfund /c0 )4L+8 = Θ(β 4L+8 );
(ii) Even-rank SO(2k) (k ≥ 2; center Z2 , ν2 (fund) = +1): trivalent edges are strictly forbidden by
3
Z2 center symmetry, yielding the strictly positive leading term + 2k
(cfund /c0 )4L+8 = Θ(β 4L+8 )
on the exact same 3 minimal Möbius bands;
(iii) SU(3) (center Z3 , ν2 (3) = 0): every nonvanishing strong-coupling diagram must cover a Z3 -22
chain spanning CL , forcing |Eβ,Zd [ 13 Tr(UCL )]| = O(β (L−1) ) (quadratic exponent, versus 4L + 8
for SU(2) and SO(2k)), while a single-sheet 3̄ baryon-junction filling attains area L2 + 6L + 6;
(iv) U(1) (center U(1)) and SU(N ) (N ≥ 4, center ZN ): every nonvanishing strong-coupling diagram
must carry net ZN -flux 2 mod N across all (L − 1)2 interior columns (costing at least β 2 per
column, whether via two fundamental plaquettes or one antisymmetric Λ2 plaquette), forcing
2
|Eβ,Zd [ N1 Tr(UCL )]| = O(β 2(L−1) ) (quadratic exponent with leading coefficient 2), while a doublesheet orientable disk attains area 2L2 + 8L + 2.

2

Frobenius–Schur Algebra and Exact Non-Orientable 2-Complex
Laws

2.1

Elementary 4-Frame Quaternionic Proof and General Schur Lemma

We first record an elementary three-line proof of the SU(2) Möbius-twist contraction identity that uses
zero Weingarten calculus or Wigner symbols, alongside the general compact-Lie-group Schur-lemma
identity.
5


Lemma 2.1 (Exact Frobenius–Schur Contraction Identities). (a) For every compact Lie group G
and every unitary irrep (ρR , VR ) of dimension dR ,
Z
Z
ν2 (R)
ν2 (R)
2
ρR (g) dµHaar (g) =
IdR ,
χR (Ag 2 ) dµHaar (g) =
χR (A) (∀ A ∈ G).
dR
dR
G
G
(13)
(b) For G = SU(2) identified with unit quaternions {w + xi + yj + zk}, every A, B ∈ SU(2) satisfy
the exact 4-frame identity (Lean 4 YM249.quat mobius contraction identity)
X
u(qAqB) = −2 u(A−1 B),
(14)
q∈{1,i,j,k}

which by left Haar invariance yields
Z
1
u(U AU B) dµHaar (U ) = − u(A−1 B).
2
SU(2)

(15)

(c) For every G = Sp(N ) (N ≥ 1) with skew-symmetric symplectic form JR= diag(ϵ, . . . , ϵ) (J T =
−J, J 2 = −I2N , JAT J −1 = A−1 for all A ∈ Sp(N )), ν2 (2N) = −1 and Sp(N ) Tr(U AU B) dU =
1
− 2N
Tr(A−1 B).
(d) For every N ≥ 3, SU(N ) satisfies ν2 (N) = 0 (Lean 4 YM249.sun center phase nontrivial),
while SO(3) (SU(2) spin-1) satisfies ν2 (3) = +1 (Lean 4 YM249.so3 adjoint frobenius
schur pos and YM249.so3 moment sum exact).
R
2
Proof. (a) Set M :=
G ρR (g) dµHaar (g). For every h ∈ G, bi-invariance of Haar measure gives
R
−1
−1
ρR (h)M ρR (h) R = G ρR (hgh )2 dµHaar (g) = M . By Schur’s lemma, M = λR IdR ; taking the trace
yields dR λR = G χR (g 2 ) dµHaar (g) = ν2 (R), proving (13). Multiplying by ρR (A) and taking the
trace gives the second identity.
P
(b) Direct quaternion expansion of q∈{1,i,j,k} Re(qAqB) gives (1 − 1 − 1 − 1)a0 b0 + (−1 + 1 − 1 −
1)a1 b1 + (−1 − 1 + 1 − 1)a2 b2 + (−1 − 1 − 1 + 1)a3 b3 = −2(a0 b0 + a1 b1 + a2 b2 + a3 b3 ) = −2 Re(ĀB),
proving (14). Substituting U 7→ qU for each q ∈ {1, i, j, k} ⊂ SU(2) and averaging over the four
choices gives
Z
Z
X
1
u(U AU B) dU =
u(q(U A)q(U B)) dU
4 SU(2)
SU(2)
q∈{1,i,j,k}
Z
1
1
u((U A)−1 U B) dU = − u(A−1 B).
= −
2 SU(2)
2
(c) For G = Sp(N ), the fundamental representation is self-dual via the invariant skew-symmetric
form
J (U T JU = J), so ν2 (2N) = −1 and theP
unique Sp(N )-invariant tensor in (C2N )⊗2 is J, giving
R
1
T −1 ) = 2N ). Contracting with A B
ji
jk li
i,j Uij (JU J
Sp(N ) Uij Ukl dU = 2N Jik Jjl (normalized by
1
1
1
T
T
T
−1
−1
yields 2N Tr(JA J B) = − 2N Tr(JA J B) = − 2N Tr(A B).
(d) For SU(N ) (N ≥ 3), the central element ωIN (ω = e2πi/N ) satisfies ω 2 ̸= 1, so substituting
U 7→ ωU yields ν2 (N) = ω 2 ν2 (N) =⇒ ν2 (N) = 0. For SO(3) (spin j = 1 of SU(2)), χ1 (U 2 ) =
4(2w2 − 1)2 − 1 = 16w4 − 16w2 + 3; on S 3 , E[w2 ] = 1/4 and E[w4 ] = 1/8, giving ν2 (3) = 2 − 4 + 3 =
+1.

2.2

Proof of Theorem 1.1 (Möbius Band and Closed Surfaces Nc )

Proof of Theorem 1.1. Part (a): Exact Möbius-band formula. Represent Mm with 2m vertices
{(k, 0), (k, 1)}m−1
k=0 subject to the half-twist identification (m, 0) ≡ (0, 1) and (m, 1) ≡ (0, 0), m
interior rungs ek : (k, 0) → (k, 1), m top boundary edges ak , and m bottom boundary edges
bk , so the single simple boundary loop is C = b0 · · · bm−1 a0 · · · am−1 and the m plaquettes are
6


UPk = Uek Uak Ue−1
U −1 (0 ≤ k ≤ m − 2) and UPm−1 = Uem−1 Uam−1 Ue0 Ub−1
. The 2m − 1 boundary
k+1 bk
m−1
edges {a0 , . . . , am−1 , b0 , . . . , bm−2 } form a spanning tree of all 2m vertices. Fixing axial tree gauge
Uak = I (0 ≤ k ≤ m − 1) and Ubk = I (0 ≤ k ≤ m − 2) leaves m + 1 independent Haar variables
(Ue0 , . . . , Uem−1 , B := Ubm−1 ) with UC = B, UPk = Uek Ue−1
(k ≤ m−2), and UPm−1 = Uem−1 Ue0 B −1 .
k+1
Changing variables to gk := Uek Ue−1
(0 ≤ k ≤ m − 2) preserves Haar measure and gives Uem−1 =
k+1
−1
(g0 · · · gm−2 ) Ue0 , hence UPm−1 = (g0 · · · gm−2 )−1 Ue20 B −1 .
Integrating out B first (since
appears only in Pm−1 ) decouples all m plaquettes in the partition
QB
m
⃗
function, yielding ZMm (β) = k=1 c0 (βk ). For the numerator of E[χR (UC )] = E[χR (B)], expand
R
P
−1
each plaquette weight eβk u(UPk ) =
Rk dRk cRk (βk )χRk (UPk ). Using G χR′ (Y B )χR (B) dB =
δR′ ,R d1R χR (Y ) first over B (forcing Rm−1 = R) and then inductively over gm−2 , . . . , g0 (forcing
R0 = · · · = Rm−1 = R and acquiring d−m
R ) yields
!
Z
m
m
Y
Y
dR cR (βk )
1
cR (βk )
2
Eβ,M
[χR (UC )] =
χR (Ue0 ) dUe0 = ν2 (R)
.
⃗
m
c0 (βk )
dm
c0 (βk )
R G
k=1

k=1


d
Dividing by dR proves (5). For SU(2), dβ
I2j+1 (β)/I1 (β) > 0 for every j ≥ 1/2 and
limβ→∞ I2j+1 (β)/I1 (β) = 1, establishing strict negativity, strict monotonicity violation, and
1
the limit − 2j+1
.
Part (b): Closed surfaces Nc and crosscap-parity dichotomy. Subdividing the standard
polygonal presentation g12 · · · gc2 of Nc (respectively [a1 , b1 ] · · · [ag , bg ] of Σg ) into m plaquettes by
m − 1 interior
chords and integrating
out those m − 1 chords via character convolution yields
R
⃗ = P b dR Qm cR (βk )
χ
ZNc (β)
(g12 · · · gc2 ) dg1 · · · dgc . Applying Lemma 2.1(a) inductively
c
R
k=1
G
R∈G

R
IdR )c = ν2 (R)c d1−c
c times gives Gc χR (g12 · · · gc2 ) dg1 · · · dgc = Tr ( ν2d(R)
R , proving (6) (the orientable
R
case χ = 2 − 2g, c = 0 is classical [9, 10]).
At uniform coupling β1 = · · · = βm = β > 0 for G = SU(2), differentiating ln ZΣ with respect to
β1 and β2 yields
2
2j≥0 wj (β) xj (β)
P
−
2j≥0 wj (β)

P
CovΣ,β u(UP1 ), u(UP2 )


=

P

2j≥0 wj (β) xj (β)
P
2j≥0 wj (β)

!2
,

(16)

where wj (β) := (−1)2j·c (2j + 1)χ(Σ) cj (β)m and xj (β) := c′j (β)/cj (β). When c is even (including orientable surfaces c = 0 and the Klein bottle c = 2), (−1)2j·c = +1 (Lean 4
YM249.crosscap parity even), so wj (β) > 0 for all j. Because x0 (β) = I2 (β)/I1 (β) < β1 + II32 (β)
(β) =
x1/2 (β) is non-constant, (16) is the variance of a non-constant random variable under a strictly
positive distribution (Lean 4 YM249.finite positive variance nonneg), hence strictly positive
for all β > 0.
When c is odd (Lean 4 YM249.crosscap parity odd), w1/2 (β) = −2χ c1/2 (β)m < 0. Expanding (16) as β → 0+ using c0 (β) = 1 + O(β 2 ), c′0 (β) = β4 + O(β 3 ), c1/2 (β) = β4 + O(β 3 ), and
c′1/2 (β) = 14 + O(β 2 ) yields
CovNc ,β u(UP1 ), u(UP2 )


= −2

2−c

 2  m−2
1
β
+ O(β m−1 ) < 0
4
4

(17)

1
for all sufficiently small β > 0 (giving −21 · 16
= − 18 at c = 1, m = 2). For RP 2 (c = 1, m = 2, 3, 4),
our zero-float 50-digit certifier src/certify ym249.py evaluates the series (16) via provably sound
nonnegative power series for cj (β) and c′j (β) with analytic tail enclosures for 2j ≥ 29, certifying
strict negativity on β ≤ 4, strict positivity at β = 8, and the three 10-digit zero-crossing brackets in
Table 1.

7


Table 1: Zero-float 50-digit certified two-plaquette covariances CovΣ,β (u(P1 ), u(P2 )) for pure SU(2)
Wilson theory on RP 2 (c = 1), Klein bottle (c = 2), and N3 (c = 3), confirming the exact crosscapparity dichotomy and certifying the zero-crossing couplings β∗ (1, m) on RP 2 .
Surface (c, m)

β = 0.5

β = 1.0

β = 2.0

β = 4.0

β = 6.0

β = 8.0

Certified zero-crossing β∗

RP 2 (1, 2)
RP 2 (1, 3)
RP 2 (1, 4)

−1.199 · 10−1 −1.052 · 10−1 −5.879 · 10−2 −2.219 · 10−3 +6.553 · 10−4 +1.547 · 10−4 [4.45856602432, 4.45856602461]
−1.460 · 10−2 −2.430 · 10−2 −2.619 · 10−2 −6.081 · 10−3 +1.512 · 10−4 +2.158 · 10−4 [5.77325067518, 5.77325067547]
−1.800 · 10−3 −5.723 · 10−3 −1.077 · 10−2 −5.443 · 10−3 −7.063 · 10−4 +1.164 · 10−4 [7.18044541200, 7.18044541229]

Klein (2, 4)
N3 (3, 4)

+8.990 · 10−4 +2.826 · 10−3 +4.829 · 10−3 +2.402 · 10−3 +1.079 · 10−3 +5.912 · 10−4
−4.497 · 10−4 −1.420 · 10−3 −2.502 · 10−3 −1.055 · 10−3 −2.419 · 10−4 −5.884 · 10−5

strictly > 0 (∀β > 0)
strictly < 0 on (0, 8]

3

Embedded Lattice Möbius Loops in Z3 ⊂ Zd and Exact MinimalSurface Classification

3.1

Explicit Construction of ΣL and CL (L ≥ 2)

Represent each unit plaquette in Z3 ⊂ Zd (d ≥ 3, with coordinates x4 = · · · = xd = 0) as a 5-tuple
(x, y, z; µ, ν) (0 ≤ µ < ν ≤ 2), denoting the unit square with vertices (x, y, z) + {0, eµ } + {0, eν }
where e0 = (1, 0, 0), e1 = (0, 1, 0), e2 = (0, 0, 1).
Definition 3.1 (Parametric Embedded Lattice Möbius Band ΣL ). For every integer L ≥ 2, define
ΣL ⊂ P(Z3 × {0}d−3 ) as the disjoint union of 4L + 8 unit plaquettes:
ΣL := {(x, 0, 0; 0, 1) : 0 ≤ x ≤ L} ∪ {(L, y, 0; 0, 1) : 1 ≤ y ≤ L − 1}
∪ {(L, L, 0; 0, 2), (L, L, 1; 0, 2)} ∪ {(x, L, 1; 0, 2) : −1 ≤ x ≤ L − 1}
∪ {(−1, y, 1; 1, 2) : −1 ≤ y ≤ L − 1}
∪ {(−1, −1, 1; 0, 2), (0, −1, 1; 1, 2), (0, 0, 1; 1, 2), (0, 0, 0; 1, 2)}.
Its Z2 -boundary CL := ∂Z2 ΣL lies inside the bounding box BL := [−1, L + 1] × [−1, L] × [0, 2] ⊂ Z3 .
For the smallest instance L = 2 (|Σ2 | = 16, |C2 | = 32, box B2 = [−1, 3] × [−1, 2] × [0, 2] containing
98 plaquettes and 24 unit 3-cubes), the 16 plaquettes are explicitly

Σ2 = (0, 0, 0; 0, 1), (1, 0, 0; 0, 1), (2, 0, 0; 0, 1), (2, 1, 0; 0, 1),
(2, 2, 0; 0, 2), (2, 2, 1; 0, 2), (1, 2, 1; 0, 2), (0, 2, 1; 0, 2),
(−1, 2, 1; 0, 2), (−1, 1, 1; 1, 2), (−1, 0, 1; 1, 2), (−1, −1, 1; 1, 2),
(−1, −1, 1; 0, 2), (0, −1, 1; 1, 2), (0, 0, 1; 1, 2), (0, 0, 0; 1, 2) .
A direct edge-incidence count (machine-checked with zero axioms in Lean 4 as YM249.sigma2 exact
combinatorics and YM249.sigma3 exact combinatorics) shows that ΣL is a cyclic sequence of
4L + 8 unit squares glued along 4L + 8 disjoint interior rungs (each of edge multiplicity 2) with a
single 180◦ framing reversal, producing one simple closed boundary loop CL of length 8L + 16 (every
boundary vertex of degree 2), Euler characteristic χ(ΣL ) = 0, and strict non-orientability.

3.2

Coordinate-Clamp Retraction and All-L Slab-Contraction Induction

Proof of Theorem 1.2. Part (a) follows immediately from Definition 3.1 and the cyclic rungincidence structure above.
Part (b): Coordinate-Clamp Retraction. Let B = [x0 , x1 ] × [y0 , y1 ] × [z0 , z1 ] × {0}d−3 ⊂ Zd
(d ≥ 3) contain C. Define the vertex map ρ : Zd → B by ρ(x1 , x2 , x3 , x4 , . . . , xd ) :=
(clamp[x0 ,x1 ] (x1 ), clamp[y0 ,y1 ] (x2 ), clamp[z0 ,z1 ] (x3 ), 0, . . . , 0). Because ρ maps adjacent vertices
of Zd either to the same vertex or to adjacent vertices of B, it induces a cellular chain
map ρ∗ : P
C• (Zd ; A) → C• (B; A) for every coefficient group A ∈ {Z2 , Z3 , Z} (with ℓ1 -norm
∥S∥1 :=
Since ρ|B = idB and C ⊂ B,
P |SP | where |a| = 1 for a ̸= 0 in Z2 , Z3 ).
∂A (ρ∗ (S)) = ρ∗ (∂A S) = ρ∗ (C) = C. For every plaquette P ∈ P(Zd ), ρ∗ (P ) is either 0
8


(whenever P spans a clamped unit step outside B, i.e., perpendicular to a box face outside B)
or a single plaquette in B (when P ⊂ B, or when P lies outside B parallel to a box face). Thus
∥ρ∗ (S)∥1 ≤ ∥S∥1 always (Lean 4 YM249.clamp retraction le).
To prove that every minimal-area A-2-chain S with ∂A S = C lies wholly inside B, suppose
for contradiction that supp(S) ̸⊂ P(B). Then some coordinate axis µ ∈ {1, . . . , d} attains an
extreme value strictly outside the interval of B; without loss of generality, let x∗ := max{xµ (v) : v ∈
∗
d
∗
V (supp(S))} > xmax
µ (B), and let H := {v ∈ Z : xµ (v) = x } be the extreme hyperplane. Because
C ⊂ B is disjoint from H ∗ , every edge in H ∗ has ∂A S|e = 0. Let Stop be the restriction of S to
plaquettes contained wholly inside H ∗ (parallel to H ∗ ). There are three exhaustive cases:
(i) Stop = 0: since some vertex of supp(S) lies in H ∗ , S must contain a plaquette P⊥ perpendicular
to H ∗ spanning xµ ∈ [x∗ − 1, x∗ ].
(ii) Stop =
̸ 0 and ∂A Stop = 0: then S ′ := S − Stop satisfies ∂A S ′ = C and ∥S ′ ∥1 = ∥S∥1 − ∥Stop ∥1 <
∥S∥1 , contradicting minimality of S.
(iii) Stop =
̸ 0 and ∂A Stop ̸= 0: pick any edge e ⊂ H ∗ with (∂A Stop )|e ̸= 0. Since (∂A S)|e = 0, some
plaquette P⊥ ∈ supp(S) \ supp(Stop ) containing e must be perpendicular to H ∗ , hence spans
xµ ∈ [x∗ − 1, x∗ ].
In both non-contradictory cases (i) and (iii), S contains at least one plaquette P⊥ spanning xµ ∈ [x∗ −
∗
∗
max
1, x∗ ] with x∗ −1 ≥ xmax
µ (B). The clamping map ρ maps both x −1 and x to xµ (B), so ρ∗ (P⊥ ) = 0.
Consequently ∥ρ∗ (S)∥1 ≤ ∥S∥1 − 1 < ∥S∥1 (Lean 4 YM249.clamp retraction strict if outside),
contradicting minimality of S. Thus supp(S) ⊂ P(B).
On a periodic torus ZdM with M ≥ diam∞ (B) + A0 + 4 (for BL , diam∞ (BL ) = L + 2 and
A0 = 4L + 8, giving M ≥ 5L + 14, i.e., M ≥ 24 for L = 2 and M ≥ 29 for L = 3, Lean 4
YM249.plaq graph degree and torus threshold), let S0 be the connected component containing
C of any A-2-chain S with ∥S∥1 ≤ A0 . Along every axis µ, C spans at most diam∞ (B) steps and
each plaquette of S0 shifts xµ by at most 1, so S0 visits at most diam∞ (B) + A0 < M hyperplanes
along axis µ. Cutting ZdM along one untouched hyperplane per axis lifts S0 isometrically into Zd ,
where the extreme-hyperplane retraction proof applies verbatim.
Part (c): Exact Minimal Z2 -Surface Classification. Because H2L
(BL ; Z2 ) = 0, every
Z2 -2-chain S ⊂ P(BL ) with ∂Z2 S = CL is uniquely of the form S = ΣL ⊕ q∈U ∂Z2 q, where U
ranges over all subsets of the ncubes (L) = (L + 2)(L + 1) · 2 unit 3-cubes in BL .
 Exact base cases L = 2 and L = 3: Ordering the unit 3-cubes lexicographically and pruning
whenever the count of permanently finalized plaquette bits exceeds |ΣL |, our zero-float bitwise
certifier src/certify ym249.py exhausts all 224 chains in B2 (5,301 DFS nodes, < 5 ms) and all
240 chains in B3 (43,367 DFS nodes, 36 ms):

– For L = 2: AreaZ2 (C2 ) = 16 with exactly 4 minimal surfaces, obtained from Σ2 by toggling
k ∈ {0, 1, 2, 3} consecutive unit 3-cubes {(−1, y, 1) : −1 ≤ y ≤ k − 2} along the corner column
x ∈ [−1, 0], z ∈ [1, 2]! All four are connected embedded non-orientable Möbius bands (χ = 0,
edge multiplicities {1 : 32, 2 : 16}), sharing the 9-plaquette common core

Q2 = (0, 0, 0; 0, 1), (1, 0, 0; 0, 1), (2, 0, 0; 0, 1), (2, 1, 0; 0, 1), (2, 2, 0; 0, 2),
(2, 2, 1; 0, 2), (1, 2, 1; 0, 2), (0, 2, 1; 0, 2), (0, 0, 0; 1, 2) .
– For L = 3: AreaZ2 (C3 ) = 20 with exactly 3 minimal surfaces (toggling k ∈ {0, 1, 2} cubes along
the same corner column: pushing all k = 3 cubes at L = 2 replaces 3+4 = 7 faces with 2·3+1 =
7 faces, whereas for L ≥ 3 pushing k = L + 1 ≥ 4 cubes replaces k + 4 faces with 2k + 1 > k + 4
faces, Lean 4 YM249.cube push tie at L2 and YM249.cube push strict penalty ge4). All
three minimal surfaces at L = 3 are connected embedded non-orientable Möbius bands (χ = 0,
15 common plaquettes), and all three satisfy the inductive slab-free invariant: they contain
zero (1, 2)-plaquettes on x ∈ {1, 2} and zero (0, 2)-plaquettes on y = 2.

9


 All-L ≥ 3 Slab-Contraction Induction: Assume for L − 1 ≥ 3 that AreaZ2 (CL−1 ) = 4(L − 1) + 8,
(1)
(2)
(3)
that there are exactly 3 minimal Z2 -surfaces ΣL−1 , ΣL−1 , ΣL−1 ⊂ P(BL−1 ), and that all 3 satisfy
the slab-free invariant (zero (1, 2)-plaquettes on x = 1 and zero (0, 2)-plaquettes on y = 2). Let
S ⊂ P(BL ) satisfy ∂Z2 S = CL .

(1) Explicit x-slab contraction chain map κx∗ : Define κx : BL → BL−1,L := [−1, L]×[−1, L]×[0, 2]
on vertices by κx (x, y, z) := (x, y, z) for x ≤ 1 and (x − 1, y, z) for x ≥ 2. Since κx maps
every unit edge of BL either to a single vertex (edges spanning x ∈ [1, 2]) or to a unit
edge of BL−1,L , it induces a cellular Z2 -chain map κx∗ : C• (BL ; Z2 ) → C• (BL−1,L ; Z2 ) with
∂Z2 ◦ κx∗ = κx∗ ◦ ∂Z2 and κx∗ (CL ) = CL−1,L . Partition P(BL ) = Pslab,x ⊔ Px=1 ⊔ Px=2 ⊔ Prest ,
where Pslab,x are the x-plaquettes spanning x ∈ [1, 2] (all mapped to 0), Px=1 and Px=2 are
(1, 2)-plaquettes on x = 1 and x = 2 (bijectively paired by x-translation τe0 and mapped to
the same plaquette on x = 1 in BL−1,L , canceling mod 2 when both belong to S), and Prest
maps bijectively onto P(BL−1,L ) \ Px=1 . Writing Sx=r := S ∩ Px=r , exact mod-2 cardinality
accounting gives
|S| = |κx∗ (S)| + |S ∩ Pslab,x | + 2 |Sx=1 ∩ τ−e0 (Sx=2 )|.

(18)

Because no plaquette outside Pslab,x contains an x-edge in x ∈ [1, 2], projecting S ∩ Pslab,x
onto the transverse (y, z)-grid Z2 yields a Z2 -1-chain whose boundary consists precisely of
the 4 x-edges of CL in x ∈ [1, 2]: {(0, 0), (1, 0)} (distance 1) and {(L, 1), (L, 2)} (distance 1),
separated by ℓ1 -distance L ≥ 4. Every Z2 -1-chain with 4 odd-degree vertices decomposes
into edge-disjoint paths pairing them, so |S ∩ Pslab,x | ≥ 2, with equality if and only if
S ∩ Pslab,x = {(1, 0, 0; 0, 1), (1, L, 1; 0, 2)}. Thus |S| ≥ |κx∗ (S)| + 2.
(2) Explicit y-slab contraction chain map κy∗ : Define κy : BL−1,L → BL−1 on vertices by
κy (x, y, z) := (x, y, z) for y ≤ 2 and (x, y − 1, z) for y ≥ 3. Setting S1 := κx∗ (S), the identical
partition of P(BL−1,L ) across the slab y ∈ [2, 3]—where CL−1,L has only the 4 y-edges
{(L − 1, 0), (L, 0)} and {(−1, 1), (−1, 2)}, separated by ℓ1 -distance L + 1 ≥ 5—gives
|S1 | = |κy∗ (S1 )| + |S1 ∩ Pslab,y | + 2 |(S1 )y=2 ∩ τ−e1 ((S1 )y=3 )| ≥ |κy∗ (S1 )| + 2.

(19)

Combining (18)–(19) gives |S| ≥ |κy∗ (κx∗ (S))| + 4 ≥ (4(L − 1) + 8) + 4 = 4L + 8 (Lean 4
YM249.slab contraction z2 lower bound).
(3) Exact uniqueness of lifts at equality: Suppose |S| = 4L + 8. Then equality holds in both (18)
and (19), forcing: (a) S ′ := κy∗ (κx∗ (S)) is one of the 3 minimal surfaces of CL−1 ; (b) both
collision terms vanish: Sx=1 ∩ τ−e0 (Sx=2 ) = ∅ and (κx∗ (S))y=2 ∩ τ−e1 ((κx∗ (S))y=3 ) = ∅;
(c) the slab restrictions are uniquely the 4 ribbon plaquettes. By the inductive slab-free
invariant, S ′ has zero (0, 2)-plaquettes on y = 2, which by vanishing collisions in (19) implies
(κx∗ (S))y=2 = (κx∗ (S))y=3 = ∅, so every plaquette of κx∗ (S) outside Pslab,y lifts uniquely
from S ′ (preserving zero (1, 2)-plaquettes on x = 1). Then vanishing collisions in (18) imply
Sx=1 = Sx=2 = ∅, so every plaquette of S outside Pslab,x lifts uniquely from κx∗ (S). Therefore
(1)
(2)
(3)
S is uniquely one of the 3 lifted Möbius bands ΣL , ΣL , ΣL , and satisfies Sx=1 = Sx=2 = ∅
and Sy=2 = ∅, closing the induction for all L ≥ 3.

4

Non-Asymptotic Disproof of Griffiths I & II on Infinite Z3 and
Z4

Proof of Theorem 1.3. Part (a): Sharp 2D positivity. On free-boundary Z2 , axial gauge on all vertical links decouples all plaquettes into independent random variables UP ∼ c0 (βP )−1 eβP u(UP ) dµHaar .
By the Jordan curve theorem, any simple closed loop C ⊂ Z2 bounds a unique orientable planar disk D(C) of area A(C); integrating sequentially over the A(C) plaquettes inside D(C) yields
Q
cR (βP )
1
Eβ,Z
⃗ 2 [ dR χR (UC )] =
P ∈D(C) c0 (βP ) > 0, whose derivative with respect to βQ is positive for Q ∈ D(C)
and 0 for Q ∈
/ D(C).
10


Part (b): Complex-disk Kotecký–Preiss cluster expansion on ZdM (M ≥ 24) and Zd .
Fix G = SU(2) and d ∈ {3, 4}, and work on any periodic torus Λ = ZdM with M ≥ 24. Allow complex
couplings ζP ∈ C in the disk |ζP | ≤ rmax := 32 β0 (d) (with β0 (3) = 10−39 , β0 (4) = 10−43 ), and define
the normalized plaquette Mayer function
fP (UP ; ζP ) :=

X
eζP u(UP )
(2j + 1) aj (ζP ) χj (UP ).
−1 =
c0 (ζP )
2j≥1

P
|z|2
|z|2 /8
z 2k
Since c0 (z) = ∞
k=0 4k k!(k+1)! satisfies |c0 (z) − 1| ≤ 1−|z|2 /24 ≤ 6 for |z| ≤ 1, we have the uniform
complex-disk bound
sup |fP (U ; ζP )| ≤ ηC (r) :=

U ∈SU(2)

(er − 1) + r2 /6
≤ Cη r
1 − r2 /6

(|ζP | ≤ r ≤ rmax ),

(20)

2 /6). Call two plaquette sets incompatible (X ∼ Y ) iff
where Cη := (ermax + rmax /6)/(1Q− rmax
E(X) ∩ RE(Y
Q ) ̸= ∅. Expanding P ∈PΛ (1 + fP ) into edge-connected polymers γ with activities
Φ(γ) :=
P ∈γ fP (UP ) dU :

1. Minimum
polymer sizes: Any closed polymer γ containing an edge of multiplicity 1 has Φ(γ) = 0
R
by SU(2) χj (U ) dU = 0 (j ≥ 1/2); hence every contributing closed polymer has |γ| ≥ 6 (the 6
faces of a 3-cube). Similarly, in the numerator of E[u(UC2 )], any subset of plaquettes leaving an
edge of C2 uncovered integrates to 0. Because C2 is connected, the union Γ0 of all components
touching C2 is a single edge-connected plaquette animal with E(C2 ) ⊂ E(Γ0 ), giving the exact
identity
⃗
X
ZΛ\Γ0 (ζ)
⃗
Eζ,Λ
[u(U
)]
=
Φ
(Γ
;
ζ)
,
(21)
0
C2
C2
⃗
⃗
ZΛ (ζ)
Γ0 ⊂PΛ connected
E(C2 )⊂E(Γ0 )

where Λ \ Γ0 retains polymers edge-disjoint from Γ0 .
2. Exact zero-remainder leading activity on minimal polymers (|Γ0 | = 16): By Z2 -center symmetry
(Ue 7→ −Ue multiplies χj (UP ) by (−1)2j ), ΦC2 (Γ0 ) ̸= 0 requires a spin assignment {jP ≥ 1/2}
whose parity chain pP = (2jP ) mod 2 obeys ∂Z2 p = C2 . By Theorem 1.2(b)–(c) (valid on
ZdM for all M ≥ 24), we must have |Γ0 | ≥ 16, and equality |Γ0 | = 16 holds if and only if
(1)
(4)
(k)
Γ0 ∈ {Σ2 , . . . , Σ2 }. On each Σ2 , every boundary edge of C2 belongs to a unique plaquette
(k)
of Σ2 (forcing jP = 1/2 on all boundary-touching plaquettes by character orthogonality), and
(k)
every interior edge of Σ2 has multiplicity exactly 2 (forcing jP1 = jP2 across every interior rung).
(k)
Because Σ2 is connected, jP = 1/2 is forced identically on all 16 plaquettes—eliminating all
(k)
higher-spin terms on Σ2 ! By Theorem 1.1(a),


1 Y
(k)
ΦC2 Σ2 ; ζ⃗ = −
a1/2 (ζP )
(k = 1, 2, 3, 4).
(22)
2
(k)
P ∈Σ2

3. Kotecký–Preiss convergence and remainder bound: In the plaquette edge-adjacency graph of
Zd , each plaquette has degree Dd = 4(2d − 3) (D3 = 12, D4 = 20), so by the Klarner–Ruelle
rooted spanning-tree bound the number of edge-connected plaquette sets of size n containing
a fixed plaquette is at most (eDd )n−1 [6, 7]. Taking weight a(γ) = α|γ| with α0 := 1/100, for
|ζP | ≤ r ≤ rmax the Kotecký–Preiss sum obeys
X
γ∼P0

⃗ eα0 |γ| ≤
|Φ(γ; ζ)|

∞
X

(Dd + 1)(eDd )n−1 (Cη r)n eα0 n =: CKP r6 < α0 .

n=6

⃗ ̸= 0, the polymer expansion converges absolutely
Hence by Kotecký–Preiss [7, Theorem 1], ZΛ (ζ)
and uniformly in M ≥ 24, and | ln(ZΛ\Γ0 /ZΛ )| ≤ α(r)|Γ0 | with α(r) := CKP r6 ≤ α0 . Decompose
11


Eζ,Λ
⃗ [u(UC2 )] =

(k) ⃗
⃗
k=1 ΦC2 (Σ2 ; ζ) + Etot (ζ), where Etot collects (i) the factor (ZΛ\Σ(k) /ZΛ − 1)

P4

2

on the 4 minimal bands (bounded by 2|a1/2 |16 (e16α(r) − 1) = O(r22 )) and (ii) all connected
spanning polymers with n = |Γ0 | ≥ 17 (each touching a fixed edge e0 ∈ C2 , which lies in 2(d − 1)
plaquettes):
(
7.79 × 1024 (d = 3),
17
⃗ ≤ Ktot (d) r ,
|Etot (ζ)|
Ktot (d) ≤
(23)
4.15 × 1028 (d = 4).
4. Simultaneous certification of all three strict inequalities: For every β > 0, termwise
comparison of the I2 (β) and I1 (β) series gives a1/2 (β) = I2 (β)/I1 (β) ≤ β/4 (Lean 4:
YM249.bessel ratio termwise bound). Substituting into the Bessel Riccati ODE a′1/2 (β) =
β2

2

2

1− β3 a1/2 (β)−a1/2 (β)2 gives a′1/2 (β) ≥ 14 − β16 , while a1/2 (β) ≥ ca,lo β with ca,lo = 14 (1+ 80 eβ0 /4 )−1 .
Hence on the real interval β ∈ (0, β0 (d)]:
16 < 0, with certified remainder Setting ζP ≡ β gives Eβ,Λ [u(UC2 )] ≤ (−2c16
a,lo +Ktot (d)β0 (d)) β
−5
−6
to-lead ratio ≤ 1.68 × 10 (d = 3) and ≤ 8.90 × 10 (d = 4).
T
(k)
 For any Q ∈ Q2 = 4k=1 Σ2 , fix ζP = β for P ̸= Q and vary ζQ = ζ in the disk |ζ −
β| ≤ β/2 (so |ζ| ≤ 32 β ≤ rmax ). The leading term is −2a1/2 (β)15 a1/2 (ζ) with ζ-derivative
β2

1
15
0
−2a1/2 (β)15 a′1/2 (β) ≤ −2c15
a,lo ( 4 − 16 )β , while Cauchy’s estimate on |ζ − β| = β/2 gives
|∂βQ Etot | ≤ β2 Ktot (d)( 32 β)17 = 2( 32 )17 Ktot (d)β 16 . Our zero-float certifier verifies remainder-tolead ratio ≤ 0.0330 (d = 3) and ≤ 0.0176 (d = 4), proving (8).

 Setting ζP ≡ ζ on |ζ − β| ≤ β/2 multiplies the leading derivative by 16 (−32a1/2 (β)15 a′1/2 (β))
with the same Cauchy remainder bound (ratio ≤ 0.00207 in d = 3, ≤ 0.00110 in d = 4),
proving (9).

Because the complex-disk polymer series converges uniformly in M ≥ 24, Weierstrass’s theorem
passes all three strict inequalities to the unique infinite-volume Gibbs state on Zd (d ∈ {3, 4}).
The extension to Sp(N ) (N ≥ 1) follows identically from Lemma 2.1(c) with leading coefficient
nL
− 2N
.
Part (c): Mandatory non-perturbative zero-crossing. Because C2 is contractible
in Z3 ⊂
QAZ
±1
−1
2 of area AZ (C2 ) expressing UC2 =
r=1 Wr UPr Wr .
Using the bi-invariant geodesic metric dSU(2) (I, U ) = θ ∈ [0, π] (where u(U ) = cos θ and π22 θ2 ≤
1 − cos θ = 2 sin2 (θ/2) ≤ 12 θ2 ), the triangle inequality and Cauchy–Schwarz give
Zd , there exists an orientable integral filling D

A

A

r=1

r=1

Z
Z
π 2 AZ X
1
AZ X
2
2
1 − u(UC2 ) ≤ dSU(2) (I, UC2 ) ≤
dSU(2) (I, UPr ) ≤
(1 − u(UPr )).
2
2
4

Taking expectations on any periodic torus ZdM (M ≥ 24), we establish the uniform free-energy
d
d
lower bound Z d (β) ≥ c (β)(2)M directly by transfer-matrix Rayleigh induction (avoiding
ZM

0

any positivity assumption on character integrals): fixing temporal axial gauge on M − 1
time slices expresses Zd,M (β) = TrHinv (Td (β)M ) with positive self-adjoint transfer matrix
Td (β) = Kd (β)1/2 Md−1 (β)Kd (β)1/2 on
Hilbert space Hinv (since the
P the spatially gauge-invariant
−1 )
βu(U
V
−1
link convolution kernel e
= 2j≥0 (2j + 1)cj (β)χj (U V ) has strictly positive eigenvalues
cj (β) =

2I2j+1 (β)
> 0 [5, 6]). Testing the normalized constant state 1 ∈ Hinv yields
β

Zd,M (β) = TrHinv Td (β)M


≥ ⟨1, Td (β) 1⟩M = c0 (β)(d−1)M

d

M
Zd−1,M (β) .

P
2
2
Inducting on d ≥ 2 from the 2D torus base case Z2,M (β) = 2j≥0 (2j + 1)2 cj (β)M ≥ c0 (β)M gives
fM (β) := d 1 d ln Zd,M (β) ≥ ln c0 (β). By convexity of fM with fM (0) = 0, the average plaquette
( 2 )M
12


′ (β) ≥ f (β)/β ≥ 1 ln 2I1 (β) , whence
expectation satisfies u1,M (β) = fM
M
β
β

Eβ,Zd [u(UC2 )] ≥ 1 −
M


π 2 AZ (C2 )2
1 2I1 (β)
β→∞
1 − ln
−−−→ +1
4
β
β

uniformly in M ≥ 24. Continuity of β 7→ Eβ,Zd [u(UC2 )] and the Intermediate Value Theorem
M
establish a zero-crossing β∗ (C2 , d) ∈ (β0 (d), ∞).

5

Exact Four-Way Homological Separation Across Gauge Groups

Proof of Theorem 1.4. Equation (10) was proved in Theorem 1.2(c). To establish the quadratic
lower bounds in (11)–(12) for every L ≥ 3 and every d ≥ 3, fix an orientation on the single simple
loop CL so that CL traverses the bottom strip (x, 0, 0) → (L + 1, 0, 0) along +e0 , climbs the (L, L)
vertical segment, returns along −e0 at y = L, and completes the second circuit around the central
hole {1 ≤ x ≤ L − 1, 1 ≤ y ≤ L − 1} in the same counterclockwise orientation in the (x, y)-projection.
For every integer interior column (i, j) ∈ {1, . . . , L − 1}2 , consider the vertical dual ray Ri,j :=
(i + 12 , j + 12 ) × R ⊂ R3 , which defines a closed 2-cochain ωi,j ∈ C 2 (Z3 ; Z) supported exclusively on
the horizontal (0, 1)-plaquettes {(i, j, z; 0, 1) : z ∈ Z} (with unit weight +1, extended constantly in
x4 , . . . , xd so dωi,j = 0 on Zd ). Because the projection of the oriented loop CL onto the (x, y)-plane
winds exactly twice counterclockwise around (i + 12 , j + 12 ), its integer linking number with Ri,j is
lkZ (CL , Ri,j ) = +2. By discrete Stokes’ theorem:
 For any integral 2-chain S ∈ C2 (Zd ; Z) with ∂Z S = CL , ⟨ωi,j , S⟩ = 2, so the ℓ1 -mass of S on
the horizontal
2. Since the (L − 1)2 columns are pairwise disjoint,
PL−1 column (i, j) is at least
∥S∥1 ≥ i,j=1 |⟨ωi,j , S⟩| = 2(L − 1)2 .
 For any Z3 -2-chain S ∈ C2 (Zd ; Z3 ) (encoding SU(3) fundamental N -ality mod 3) with ∂Z3 S = CL ,
reducing modulo 3 gives ⟨ωi,j , S⟩ ≡ 2 ≡ −1 (mod 3). Since 2 ̸≡ 0 (mod 3), S must assign nonzero
d
weight (at least 1 plaquette!) in every interior column (i, j), yielding AreaZZ3 (CL ) ≥ (L − 1)2 .

Conversely, explicit upper bounds follow by filling the central hole with an orientable (0, 1)-disk
(doubled in Z, giving 2L2 + 8L + 2 plaquettes; single-sheeted with anti-fundamental orientation 3̄
glued to ΣL along a 3-valent baryon-junction seam 3 ⊗ 3 ⊃ 3̄ in Z3 , giving L2 + 6L + 6 plaquettes;
exact MILP verification confirms equality (33, 46, 61) for Z3 and (44, 66, 92) for Z at L = 3, 4, 5). For
all L ≥ 8, 4L + 8 < (L − 1)2 < 2(L − 1)2 (Lean 4 YM249.four way quadratic separation all L,
and YM249.four way area exact L345 for L = 3, 4, 5).
Finally, we establish the four rigorous strong-coupling regimes (i)–(iv) via exact center-symmetry
selection rules:
(i) For G = SU(2) and Sp(N ) (N ≥ 1), the central element −I2N ∈ Z(G) ∼
= Z2 acts on every
1
q
R
irrep R by (−1) (qR ∈ Z2 ), with qfund = 1. In the character expansion of Eβ,Zd [ 2N
Tr(UCL )],
invariance under Ue 7→ −Ue forces the parity 2-chain pP := qRP ∈ Z2 of every nonvanishing term
to satisfy ∂Z2 p = CL , hence | supp(p)| ≥ 4L + 8. By Theorem 1.2(c), equality holds precisely on
(1)
(2)
(3)
the 3 minimal Möbius bands ΣL , ΣL , ΣL , where connectedness and edge multiplicities {1, 2}
force RP = fund identically and Theorem 1.1(a) with ν2 (2N) = −1 gives the exact negative
3
leading term − 2N
(cfund (β)/c0 (β))4L+8 .
(ii) For even-rank G = SO(2k) (k ≥ 2), the central element −I2k ∈ Z(SO(2k)) ∼
= Z2 likewise
acts as −1 on the fundamental representation 2k (strictly forbidding trivalent invariants in
2k⊗3 because (−1)3 = −1 ̸= +1). Hence Z2 -center invariance again forces ∂Z2 p = CL and
(1,2,3)
| supp(p)| ≥ 4L + 8, with equality exclusively on the exact same 3 minimal Möbius bands ΣL
,
where RP = 2k is forced identically and ν2 (2k) = +1 yields the exact positive leading term
3
+ 2k
(cfund (β)/c0 (β))4L+8 .

13


(iii) For G = SU(3), every irrep R has well-defined Z3 -triality qR ∈ Z3 under Z(SU(3)) = {ω r I3 }
(ω = e2πi/3 ), with q3 = 1 and q3̄ = 2 ≡ −1. Invariance under Ue 7→ ωUe forces the triality
2-chain pP := qRP ∈ Z3 of every nonvanishing term to satisfy ∂Z3 p = CL . By (11), every such
term activates at least (L − 1)2 nontrivial plaquettes (each with cR (β)/c0 (β) = O(β)), proving
2
|Eβ,Zd [ 13 Tr(UCL )]| = O(β (L−1) ) as β → 0+ .
(iv) For G = U(1) (resp. G = SU(N ), N ≥ 4), every irrep R carries integer charge qR ∈ Z (resp.
N -ality qR ∈ ZN ) under Z(G), with cR (β)/c0 (β) = O(β |qR |min ) where |q|min := minr≡q |r| (since
any irrep of N -ality q first appears in the |q|min -th tensor power of fund ⊕ fund!). By Stokes’
theorem
on each of the (L − 1)2 disjoint interior columns (i, j), ⟨ωi,j , p⟩ ≡ 2 (mod N ), so
P
P ∈col(i,j) |qRP |min ≥ min(2, N − 2) = 2 for every N ≥ 4 (and = 2 for U(1)). Summing over
all (L − 1)2 columns gives total β-exponent at least 2(L − 1)2 , proving |Eβ,Zd [ N1 Tr(UCL )]| =
2
O(β 2(L−1) ) as β → 0+ .
Remark 5.1 (Odd-Rank SO(2k + 1) and Adjoint Representations). For odd-rank SO(2k + 1) (k ≥ 1)
and for the adjoint representation of SU(N ), the center acts trivially, so R⊗3 contains a trivial
invariant (e.g., εijk in SO(3)) permitting trivalent seams in strong-coupling surfaces that are not
Z2 -2-chains. On the isolated Möbius band Mm (Theorem 1.1(a)), SO(2k + 1) and adjoint SU(N )
still obey the positive law + d1R (cR /c0 )m > 0, whereas determining whether trivalent seams can beat
4L + 8 on Zd for SO(2k + 1) is an open combinatorial question.

6

Verification Architecture and Open Problems

All formal proofs and zero-float scripts are released under the MIT license at https://github.com/
lluiseriksson/ym-nonabelian-griffiths-mobius-obstruction:
 Lean 4.36.0 Kernel Backbone (lean/Core.lean): 27/27 standalone Init-only theorems compiled with -DwarningAsError=true, zero sorryAx, zero Classical.choice, zero
Lean.ofReduceBool (depending at most on [propext, Quot.sound]), formally verifying the
4-frame Möbius contraction identity, SU(2) vs. SO(3) vs. SU(N ≥ 3) Frobenius–Schur laws,
crosscap-parity signs, exact discrete variance nonnegativity, Coordinate-Clamp Retraction, All-L
Slab-Contraction Induction, cube-push tie vs. strict penalty (L = 2 vs. L ≥ 3), exact zero-axiom
kernel verification of Σ2 and Σ3 , (2k)! ≤ 4k k!(k + 1)!, and the four-way quadratic area separation.
 Zero-Float Interval & Bitwise Certifier (src/certify ym249.py): Passes strict AST
zero-float self-audit (PASS ZERO FLOAT, 0 violations, zero numpy/scipy), certifies the exact
224 (L = 2) and 240 (L = 3) bitwise Z2 exhaustions, the non-asymptotic cluster thresholds
β0 (3) = 10−39 and β0 (4) = 10−43 , and the RP 2 /Klein/N3 covariance table and zero-crossings,
locked to artifacts/ym249 certified.json (master SHA-256 e340761eb69ab0a93375910aaeb7797a
683114f77ee1e04d92775746655fc1b9) with 7/7 pytest checks passing in < 1 s.

Open Problems.
1. Two-Plaquette Covariance on Z3 and Z4 : While Theorem 1.1(b) proves Cov(u(P1 ), u(P2 )) <
0 for two elementary plaquettes on RP 2 , and Theorem 1.3(b) proves Cov(u(UC2 ), u(UQ )) < 0 on
Z3 and Z4 , whether Covβ,Zd (u(UP1 ), u(UP2 )) ≥ 0 holds for every pair of elementary plaquettes
P1 , P2 on the hypercubic lattice Z3 or Z4 at all β > 0 remains open (at leading order in Zd ,
6-face S 2 shells dominate over embedded RP 2 subcomplexes in Z4 ).
2. Locating the Sign-Reversal Coupling β∗ (C2 , d) on Z3 and Z4 : Sharpening our elementary
Kotecký–Preiss bound β0 (d) toward the physical crossover window β ∈ [1, 3]—e.g., via Fernández–
Procacci tree-graph bounds [8] and certified dual SDP loop bootstraps—and determining whether
β∗ (CL , 4) diverges or converges to a finite confining threshold as L → ∞ (where the Möbius-vs.orientable area gap grows as Ω(L2 )!) is a compelling open frontier directly probing the continuum
area law of 4D SU(2) Yang–Mills theory.
14


References
[1] K. G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
[2] R. B. Griffiths, Correlations in Ising ferromagnets. I, II, J. Math. Phys. 8 (1967), 478–489.
[3] D. G. Kelly and S. Sherman, General Griffiths’ inequalities on correlations in Ising ferromagnets,
J. Math. Phys. 9 (1968), 466–484.
[4] J. Ginibre, General formulation of Griffiths’ inequalities, Comm. Math. Phys. 16 (1970),
310–328.
[5] K. Osterwalder and E. Seiler, Gauge field theories on a lattice, Ann. Physics 110 (1978),
440–471.
[6] E. Seiler, Gauge Theories as a Problem of Constructive Quantum Field Theory and Statistical
Mechanics, Lecture Notes in Physics 159, Springer, 1982.
[7] R. Kotecký and D. Preiss, Cluster expansion for abstract polymer models, Comm. Math. Phys.
103 (1986), 491–498.
[8] R. Fernández and A. Procacci, Cluster expansion for abstract polymer models. New bounds from
an old approach, Comm. Math. Phys. 274 (2007), 123–140.
[9] A. A. Migdal, Recursion equations in gauge field theories, Sov. Phys. JETP 42 (1975), 413–418.
[10] E. Witten, On quantum gauge theories in two dimensions, Comm. Math. Phys. 141 (1991),
153–209.
[11] J. Glimm and A. Jaffe, Quantum Physics: A Functional Integral Point of View, 2nd ed.,
Springer, 1987.
[12] S. Chatterjee, Wilson loop expectations in SU(N ) lattice gauge theory, Comm. Math. Phys. 377
(2020), 307–340 (arXiv:1812.07968).
[13] M. Park, J. Pfeffer, S. Sheffield, and P. Yu, Wilson loop expectations as sums over surfaces on
the plane, arXiv:2305.02306 (2023).
[14] S. Cao, M. Park, and S. Sheffield, Random surfaces and lattice Yang–Mills, arXiv:2307.06790
(2023).

15

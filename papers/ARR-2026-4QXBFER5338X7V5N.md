# The S3-Triality Square-Triangle Duality, Positive-Weight F^4 Isotropy, and Optical-Mode Kinematics in 4D D4 Lattice Yang-Mills

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4QXBFER5338X7V5N/](https://airr.science/papers/ARR-2026-4QXBFER5338X7V5N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4QXBFER5338X7V5N/ARR-2026-4QXBFER5338X7V5N-v1.pdf](https://airr.science/papers/ARR-2026-4QXBFER5338X7V5N/ARR-2026-4QXBFER5338X7V5N-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4QXBFER5338X7V5N` (`v1`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** lattice Yang-Mills, D4 root lattice, body-centered hypercubic lattice, S3 triality, Osterwalder-Schrader reflection positivity, optical modes, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.65/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264qxbfer5338x7v5n.v1](https://n2t.net/ark:/77985/a1arr20264qxbfer5338x7v5n.v1)

## How to Cite

> Lluis Eriksson (2026). The S3-Triality Square-Triangle Duality, Positive-Weight F^4 Isotropy, and Optical-Mode Kinematics in 4D D4 Lattice Yang-Mills. AIRR.SCIENCE, ARR-2026-4QXBFER5338X7V5N (v1). https://airr.science/papers/ARR-2026-4QXBFER5338X7V5N/

```bibtex
@article{arr_2026_4qxbfer5338x7v5n,
  author  = {Lluis Eriksson},
  title   = {{The S3-Triality Square-Triangle Duality, Positive-Weight F^4 Isotropy, and Optical-Mode Kinematics in 4D D4 Lattice Yang-Mills}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4QXBFER5338X7V5N (v1)},
  url     = {https://airr.science/papers/ARR-2026-4QXBFER5338X7V5N/},
}
```

## Abstract

We analyze the structural interplay between the two elementary W(F_4)-invariant 2-cell families of four-dimensional D_4 (body-centered hypercubic) lattice Yang-Mills theory--equilateral K_3 triangles (32 distinct triangles per vertex, 96 origin incidences) and orthogonal squares (18 distinct squares per vertex, 72 origin incidences)--organized by Cartan's S_3-triality partition E(D_4) = B_1 U B_2 U B_3 into three complementary coordinate-plane pairs. First, we prove S_3-triality square-triangle orthogonality: all 72 origin-incident orthogonal squares (24 planar plus 48 cross-foliation) lie inside a single block B_a (0 inter-block squares), decoupling the pure 72-square Wilson action into six non-interacting rotated 4D hypercubic (sqrt(2) Z)^4 gauge theories; conversely, every K_3 triangle has one edge in each block (0 intra-block triangles), with 6x6 foliation-coupling matrix M = 24 A(K_{2,2,2}) (spectrum {96^1, 0^3, (-48)^2}) and sharp chromatic number chi_tri(D_4) = 3 (16-regular), while an explicit periodic F_4-valued edge coloring proves sharp chi_sq(Z^4) = 4 (halving the 2d = 8 checkerboard). Second, we prove exact Osterwalder-Schrader site-reflection positivity across the entire positive cone beta_tri >= 0, beta_sq >= 0 on finite even periodic tori Lambda_L = D_4/(2L Z^4) (L >= 2) and their symmetric infinite-volume weak limits. Third, we record the exact classical continuum normalization Q_2^tri / Q_2^{Z^4} = 2 and a constructive k-projection alternating-sweep estimate. Fourth, we prove that within the two-family triangle-plus-square action space, O(4)-invariance of the Abelian constant-field quartic form Q_4(F) in the 4-dimensional W(B_4) quartic space has the unique, strictly positive, automatically W(F_4)-symmetric, OS-reflection-positive solution w_fol = w_cross = 1/24 (Q_4^iso = (I_1^2 - Pf^2)/4, Q_2^iso = (9/4) I_1, zero rectangles); and we solve the exact 12x12 Abelian quadratic optical-mode kinematics on D_4, proving M_0^tri = 24 P_opt (8 degenerate massive optical modes; M_0^sq = 0), P_opt b_tri^(1,1) = P_opt b_sq = 0, and--via D_4's spherical 4-design gauge-orbit property and Schur elimination--the closed-form O(a^2)-isotropic effective kernel K_eff(p, eps; w_sq) = (2 + 6 w_sq)(p^2 eps^2 - (p.eps)^2) - ((9 w_sq + 1)/36) p^2 (p^2 eps^2 - (p.eps)^2) + O(p^6) for all w_sq >= 0 (off-shell ratios 1/72 at w_sq = 0 and 11/648 at w_sq = 1/24). Finite combinatorial, F_4-coloring, linear-system, optical mass-projection, and discrete Cauchy-Schwarz cores are machine-checked in standalone Lean 4.36.0 (9/9 theorems, 0 sorry, 0 warnings) alongside an AST-audited zero-float SymPy suite (8/8 exact certificates). Code: https://github.com/lluiseriksson/d4-triality-ym-symanzik-dichotomy (v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-4QXBFER5338X7V5N v1 [Mathematical Physics] 5 Dec 2026

The S3-Triality Square–Triangle Duality,
Positive-Weight F 4 Isotropy, and Optical-Mode
Kinematics in 4D D4 Lattice Yang–Mills
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 5, 2026

Abstract
We analyze the structural interplay between the two elementary W (F4 )-invariant 2-cell
families of four-dimensional D4 (body-centered hypercubic) lattice Yang–Mills theory—
equilateral K3 triangles (32 distinct triangles per vertex, 96 origin incidences) and orthogonal
squares (18 distinct squares per vertex, 72 origin incidences)—organized by Cartan’s
S3 -triality partition of the edge set E(D4 ) = B1 ⊔ B2 ⊔ B3 into three complementary
coordinate-plane pairs B1 = F(0,1) ⊔ F(2,3) , B2 = F(0,2) ⊔ F(1,3) , and B3 = F(0,3) ⊔ F(1,2) .
First, we establish S3 -triality square–triangle orthogonality and sharp plaquette-coincidence
chromatic numbers on D4 and Z4 . All 72 origin-incident orthogonal squares (24 planar
plus 48 cross-foliation, a W (B4 )-invariant split of index 3 inside W (F4 )) lie inside a single
block Ba (0 inter-block squares), so the √
pure 72-square Wilson action decouples into six
non-interacting rotated 4D hypercubic ( 2Z)4 gauge theories (two vertex-disjoint cosets
per block). Conversely, every K3 triangle has one edge in each block (B1 , B2 , B3 ) (0
intra-block triangles), with 6 × 6 foliation-coupling matrix M = 24 A(K2,2,2 ) and spectrum
{961 , 03 , (−48)2 }. Thus the K3 plaquette-coincidence graph on E(D4 ) is 16-regular with
sharp chromatic number χ△ (D4 ) = 3, yielding exact single-link conditional independence
within each block Ba for any compact gauge group G and β△ ≥ 0. On hypercubic Z4 , we
P3
construct an explicit periodic F4 -valued edge coloring c(v, µ) = µ+ω k=0 (vk mod 2)(µ+k)
proving the sharp chromatic number χ□ (Z4 ) = 4 (halving the standard 2d = 8 axis-parity
checkerboard), so χ△ (D4 ) = 3 < 4 = χ□ (Z4 ).
Second, we prove exact Osterwalder–Schrader site-reflection positivity under θ0 :
(x0 , x) 7→ (−x0 , x) on finite even periodic tori ΛL = D4 /(2LZ4 ) (L ≥ 2) and their
θ0 -symmetric infinite-volume weak limits across the entire positive cone β△ ≥ 0, β□ ≥ 0:
zero K3 triangles straddle the reflection planes and all 3 distinct straddling squares per
boundary-pair site (6 origin-incident squares straddling {x0 = 0} across x0 ∈ {−1, 0, +1},
plus 3 + 3 lying in {0, 1, 2} and {−2, −1, 0}; 0 asymmetric) are θ0 -invariant.
Z4
Third, we record the exact classical continuum normalization Q△
2 /Q2 = 2 (β△ =
1
4
2 βbare (Z )) and a constructive k-projection alternating-sweep contraction estimate.
Fourth, we resolve the classical Abelian rotational-isotropy structure across dimensions
8 and 6: (i) at dimension 8 (O(a4 )) for Abelian constant fields Fµν , we prove that the
W (B4 )-invariant parity-even quartic space has exact dimension 4 and that within the twofamily triangle-plus-square action space, O(4)-invariance of Q4 (F ) has the unique, strictly
1
positive, automatically W (F4 )-symmetric,
solution wfol = wcross = 24
,
 OS-reflection-positive
1
9
iso
iso
2
2
yielding Q4 (F ) = 4 I1 (F ) − Pf(F ) and Q2 (F ) = 4 I1 (F ) with zero rectangles; (ii)
at dimension 6 (O(a2 )) in the Abelian quadratic gluon sector on 12-link D4 , we compute
the exact 12 × 12 optical-mode kinematics: K3 triangles generate the degenerate scalar
optical mass matrix M0△ = 24 Popt = 24(I12 − 31 S̃ S̃ T ) for all 8 optical link modes (whereas
M0□ = 0), and the 72-square acoustic–optical coupling satisfies Popt b□ (p, ε) ≡ 0 identically.
Combining W (F4 ) symmetry, D4 ’s spherical 4-design property (which keeps the projected

1


O(p3 ) lattice gauge shift parallel to p), and exact Schur-complement elimination of the
8 massive optical modes yields a self-contained analytic derivation of the exact Abelian
quadratic effective kernel for all w□ ≥ 0:
 9w□ + 1 2 2 2

Keff (p, ε; w□ ) = (2 + 6w□ ) p2 ε2 − (p · ε)2 −
p p ε − (p · ε)2 + O(p6 ).
36
Because the unique W (F4 )-invariant gauge-invariant dimension-6 tensor p2 (p2 ε2 − (p · ε)2 )
corresponds to the on-shell-vanishing equation-of-motion operator Tr(Dµ Fµν )2 , every
W (F4 )-symmetric action with β△ > 0, β□ ≥ 0 exhibits exact Abelian quadratic O(a2 )
propagator isotropy (and automatic tree-level on-shell O(a2 ) improvement strictly within
the Abelian quadratic gluon propagator, with off-shell coefficients 1/72 at w□ = 0 and
11/648 at w□ = 1/24; full non-Abelian on-shell improvement additionally requires treating
the Tr F 3 three-gluon vertex, which is not analyzed here). In contrast, the frozen truncation
η = 0 breaks O(p4 ) lattice gauge invariance, and pure 72-squares
(w△ = 0) leaves all 8
√
optical modes massless across six decoupled anisotropic ( 2Z)4 gluons.
Finite combinatorial, F4 -coloring, linear-system, optical mass-projection, and discrete
Cauchy–Schwarz cores are machine-checked in standalone Lean 4.36.0 (9 theorems, 0
sorry, 0 warnings, standard kernel axioms only) alongside an AST-audited zero-float
rational/SymPy suite (8/8 certificates). Code: https://github.com/lluiseriksson/
d4-triality-ym-symanzik-dichotomy (v1.0.0).

Honest Scope. This paper proves exact fixed-lattice geometric, chromatic, site-reflectionpositivity, classical bare-coupling normalization, Abelian constant-field F 4 , and Abelian
quadratic 12 × 12 tree-level gluon-kernel theorems on the 4D D4 and Z4 lattices. It does not
treat non-Abelian dimension-6 Tr F 3 three-gluon vertices, non-Abelian dimension-8 Baker–
Campbell–Hausdorff or (D2 F )2 operators, 1-loop quantum ΛD4 /ΛZ4 scale matching or radiative
shifts δw□ , non-perturbative Dobrushin or spectral-gap improvements, the 4D continuum limit,
or the Yang–Mills mass gap.

1

Introduction

Four-dimensional lattice field theory on the root lattice D4 —also called the body-centered
hypercubic (BCH) or F4 lattice—was introduced in lattice gauge theory by Celmaster [1,
2, 3] and extensively analyzed for rotational-symmetry restoration in scalar ϕ4 theories by
Neuberger [4] and Bhanot, Bitar, Heller, and Neuberger [5]. Its defining geometric feature is
its maximal crystallographic point symmetry, the Weyl group W (F4 ) of order 1152 (index 3
over the hyperoctahedral group W (B4 ) of order 384), whose absence of an independent quartic
polynomial invariant suppresses leading lattice rotational-symmetry breaking. Unlike Z4 , which
carries 4 undirected link directions per vertex and a single square plaquette family, D4 carries
12 undirected nearest-neighbor link directions per vertex and two minimal W (F4 )-invariant
2-cell families: equilateral K3 triangles and elementary orthogonal squares.
This geometry raises four concrete structural questions:
1. Sharp chromatic edge colorings for parallel heat-bath updates: Parallel Monte
Carlo heat-bath sweeps [6, 7] and block functional-inequality decompositions partition the
edge set E(Λ) into plaquette-disjoint color classes C1 , . . . , Ck so that within each class, the
Q
conditional expectation ECa = e∈Ca Ee factors into commuting single-link updates. On
4D Z4 , the standard direction-times-parity checkerboard scheme uses 2d = 8 colors (see
e.g. [6, 13]). What are the sharp plaquette-coincidence chromatic numbers χ△ (D4 ) and
χ□ (Z4 )?
2. Site-reflection positivity of mixed triangle-plus-square actions: On Z4 , tree-level
O(a2 ) Symanzik improvement via Lüscher–Weisz [10] adds 1 × 2 rectangles with negative
weight −1/12, breaking Osterwalder–Schrader (OS) reflection positivity [8, 9]. Which
2


mixed positive-weight actions combining K3 triangles and orthogonal squares on D4 satisfy
exact OS site-reflection positivity?
3. Constant-field dimension-8 (F 4 ) isotropy within the two-cell family: Within the
two-family space of K3 triangles and orthogonal squares on D4 , is there a strictly positive
OS-reflection-positive weight ratio w□ = β□ /β△ > 0 that makes the Abelian constant-field
quartic form Q4 (F ) exactly O(4)-invariant without rectangles?
4. Exact 12 × 12 optical-mode kinematics in the Abelian quadratic gluon sector:
Because D4 carries 12 link variables per site rather than 4, its Abelian quadratic action
splits into 4 massless acoustic gluon modes and 8 optical link modes. What is the exact
p = 0 optical mass matrix M0 , how do the 8 optical modes couple to squares vs. triangles,
and how does Schur-complement elimination combine with W (F4 ) symmetry and D4 ’s
spherical 4-design property to determine the exact Abelian quadratic O(a2 ) gluon kernel?
The geometric organizer unifying all four questions is Cartan’s S3 -triality partition of the
24 roots of D4 (Section 2), which separates squares (intra-block) from triangles (rainbow).
In Section 3 we establish exact site-reflection positivity across β△ , β□ ≥ 0; Sections 4 and 5
record the classical continuum normalization and a constructive k-projection bound; and
Section 6 presents self-contained analytic derivations of both the unique positive constant-field
F 4 -isotropic point w□ = 1/24 and the exact 12 × 12 dynamical optical-mode Schur complement.

2

S3 -Triality Square–Triangle Orthogonality and Sharp Chromatic Numbers on D4 and Z4

Let D4 = {x ∈ Z4 : x0 + x1 + x2 + x3 ≡ 0 (mod 2)} be the four-dimensional root lattice with
24 nearest-neighbor roots
Φ(D4 ) = ±ei ± ej : 0 ≤ i < j ≤ 3 ,


∥r∥2 = 2.

The 24 roots partition into 6 coordinate-plane 2D square foliations F(i,j) = {±ei ± ej } (0 ≤
i < j ≤ 3), each spanning an orthogonal 2D square sublattice generated by ei + ej and ei − ej .
Pairing complementary orthogonal planes defines the three Cartan S3 -triality blocks:
B1 = F(0,1) ⊔ F(2,3) ,

B2 = F(0,2) ⊔ F(1,3) ,

B3 = F(0,3) ⊔ F(1,2) .

(1)

Each
block Ba contains 8 roots (4 undirected mutually orthogonal edge directions of length
√
2). Because the sublattice generated by B1 consists of all x ∈ Z4 with x0 + x1 ≡ 0 (mod 2)
and x2 + x3 ≡ 0 (mod 2), it has index 2 in D4 ; thus the edge
√ subgraph (D4 , Ba ) is the disjoint
union of two vertex-disjoint rotated 4D hypercubic lattices ( 2Z)4 (the even-even and odd-odd
cosets).
At every vertex x ∈ D4 , there are two minimal W (F4 )-invariant families of elementary
2-cells:
• Elementary K3 triangles P△ (D
√ 4 ): unordered root pairs {u, v} ⊂ Φ(D4 ) with v − u ∈ Φ(D4 )
(equilateral triangles of side 2, u · v = 1).
• Elementary orthogonal squares P□ (D4 ): unordered orthogonal root pairs
√ {u, v} ⊂ Φ(D4 )
with u · v = 0, forming {x, x + u, x + u + v, x + v} (squares of side 2 and diagonal 2).
Under the index-3 hyperoctahedral subgroup W (B4 ) ⊂ W (F4 ) preserving the coordinate
axes, these split into planar foliation squares (u, v ∈ F(i,j) ) and cross-foliation squares (u, v
in distinct foliations), whereas full W (F4 ) acts transitively on all orthogonal squares.

3


Theorem 2.1 (S3 -Triality Square–Triangle Orthogonality & Sharp Chromatic Numbers). On
the infinite lattices D4 and Z4 , and on every even periodic torus ΛL = D4 /(2LZ4 ) or Z4 /(2LZ4 )
(L ≥ 2):
(a) Complete block orthogonality on D4 : At every vertex there are 96 origin-incident
K3 triangles (32 distinct triangles per vertex) and 72 origin-incident orthogonal squares
(24 planar + 48 cross-foliation; 18 distinct squares per vertex). Every orthogonal square
has both edge directions inside the same triality block Ba (0 inter-block squares), whereas
every K3 triangle has its three edges distributed one per block (B1 , B2 , B3 ) (0 intra-block
triangles; every triangle is rainbow).
(b) Octahedral foliation spectrum: Counting unordered pairs of distinct foliations coupled
by the 96 origin-incident K3 triangles yields the 6 × 6 foliation-coupling matrix
M = 24 A(K2,2,2 ),

spec(M ) = {961 , 03 , (−48)2 },

whose zero off-diagonal entries are precisely the three complementary plane pairs (0, 5),
(1, 4), (2, 3).
(c) Sharp 3-color disintegration on D4 (K3 ) and 6-copy decoupling of D4 (□): Let
G△ (D4 ) be the plaquette-coincidence graph on E(D4 ) in which two edges are adjacent iff
they share a K3 triangle. Then G△ (D4 ) is 16-regular (every edge lies in 8 K3 triangles,
touching 16 distinct neighbor edges) and has sharp chromatic number
χ△ (D4 ) = 3.
For any compact gauge group G and any β△ ≥ 0, the pure K3 Wilson Gibbs measure
µβ△ disintegrates across (B1 , B2 , B3 ) into three block conditional expectations EBa :=
Q
E[· | FE\Ba ] = e∈Ba Ee that are exact commuting products of conditionally independent
single-link updates. Conversely, at β△ = 0 and √
any β□ ≥ 0, the pure 72-square Wilson
action decouples into six non-interacting rotated ( 2Z)4 Wilson lattice gauge theories (two
vertex-disjoint cosets per block Ba ; on finite ΛL = D4 /(2LZ4 ), six tilted periodic 4-tori of
4L4 vertices each). Hence the measure factorizes into six independent factors (two per
block Ba ), so the block conditional expectations EBblk
:= E[· | FE\Ba ] (which do not factor
a
into single-link updates within a block) commute pairwise: EBblk
E blk = EBblk
EBblk
.
a Bb
a
b
(d) Sharp 4-color disintegration of 4D Z4 via F4 : Let G□ (Z4 ) be the square-plaquette
∼
coincidence graph on E(Z4 ) (18-regular). Fix the bijection ϕ : {0, 1, 2, 3} −
→ F4 =
{0, 1, ω, ω 2 } (ω 2 = ω + 1) sending (0, 1, 2, 3) 7→ (0, 1, ω, ω 2 ), and identify indices with their
images in F4 . Then the explicit periodic edge coloring
c(v, µ) = ϕ(µ) + ω

3
X

(vk mod 2) ϕ(µ) + ϕ(k) ∈ F4


(v ∈ Z4 , µ ∈ {0, 1, 2, 3}) (2)

k=0

assigns all 4 distinct colors to the 4 edges of every elementary square of Z4 (and every
even torus Z4 /(2LZ4 )). Since every square is a 4-clique in G□ (Z4 ), the chromatic number
is sharp:
χ□ (Z4 ) = 4 < 8 (axis-aligned parity coloring),

compared with χ△ (D4 ) = 3.

Proof. For (a), let u, v ∈ B1 = F(0,1) ⊔ F(2,3) be distinct roots. If u, v ∈ F(0,1) , then v − u ∈
{(±2, 0, 0, 0), (0, ±2, 0, 0), (±2, ±2, 0, 0)} has ∥v − u∥2 ∈ {4, 8} =
̸ 2. If u ∈ F(0,1) and v ∈ F(2,3) ,
then v − u = (±1, ±1, ±1, ±1) has ∥v − u∥2 = 4 ̸= 2. By S3 -triality symmetry, no block Ba
4


contains two edges of any K3 triangle, so every K3 triangle is rainbow across (B1 , B2 , B3 ).
Conversely, if u ∈ Ba and v ∈ Bb with a ̸= b, their coordinate supports share exactly one
index, forcing u · v = ±1 ̸= 0; hence u · v = 0 implies a = b, so all 72 orthogonal squares are
intra-block. On ΛL = D4 /(2LZ4 ) (L ≥ 2), ±1 ̸≡ 0 (mod 2L) preserves root support pairs
globally, yielding 0 non-rainbow
triangles.

For (b), among the 63 − 3 · 4 = 8 triples of pairwise non-complementary foliations, exactly
4 are “star” triples sharing one coordinate index (such as {F(0,1) , F(0,2) , F(0,3) }), which carry 0
K3 triangles because three roots on those supports cannot satisfy u + (v − u) = v (the three
non-shared indices would appear only once each). The remaining 4 triples are three-index triples
(such as {F(0,1) , F(0,2) , F(1,2) }): choosing a sign for each of the 3 indices gives 8 sign choices,
and choosing which two of the three foliations provide the edges (u, v) incident to the origin
gives 3 unordered pairs per sign choice, yielding 8 × 3 = 24 origin-incident triangles per active
triple (4 × 24 = 96 total). Each pair of non-complementary foliations {F(i,j) , F(i,k) } determines
the third index uniquely and hence lies in exactly 1 active triple, giving Mab = 1 · 24 = 24 for
a ̸= b, a + b ̸= 5 and 0 otherwise. Applying M to the six linearly independent eigenvectors
(1, 1, 1, 1, 1, 1) (λ = 96), e0 −e5 , e1 −e4 , e2 −e3 (λ = 0), and (1, −1, 0, 0, −1, 1), (1, 0, −1, −1, 0, 1)
(λ = −48) establishes the spectrum.
For (c), every K3 triangle is a 3-clique in G△ (D4 ), so χ△ (D4 ) ≥ 3, while (B1 , B2 , B3 ) is
a valid 3-coloring. For r = (1, 1, 0, 0), solutions u ∈ Φ(D4 ) to u − r ∈ Φ(D4 ) match r in
one coordinate (0 or 1) and put ±1 in coordinate 2 or 3, giving 8 triangles and 16 distinct
neighbor edges. Because no two links in Ba share a K3 triangle, the Boltzmann weight
conditioned on UE\Ba factorizes over e ∈ Ba , so single-link conditional expectations commute
Q
and EBa = e∈Ba Ee . For the pure√72-square action, each block Ba has no inter-block squares
and splits into two vertex-disjoint ( 2Z)4 cosets, decoupling into 3 × 2 = 6 independent rotated
Z4 Wilson theories; hence the Gibbs measure is a product measure across B1 , B2 , B3 , so the
block projections commute (EBa EBb = EBb EBa ).
For (d), consider any elementary square (v, µ, ν) in Z4 (µ ̸= ν in F4 ). From (2):
c(v, µ) + c(v + eν , µ) = ω(µ + ν) ̸= 0,
c(v, ν) + c(v + eµ , ν) = ω(ν + µ) = ω(µ + ν),


c(v, µ) + c(v, ν) = (µ + ν) 1 + ω

3
X


(vk mod 2) .

k=0

Let p = 3k=0 (vk mod 2) ∈ F2 = {0, 1}. If p = 0, 1 + ωp = 1 ∈
/ {0, ω}; if p = 1, 1 + ωp =
1 + ω = ω2 ∈
/ {0, ω}. In both cases, {c(v, µ), c(v + eν , µ)} and {c(v, ν), c(v + eµ , ν)} are the two
disjoint cosets of {0, ω(µ + ν)} in F4 , so all 4 edges receive all 4 distinct colors. Since c(v, µ)
depends only on v mod 2, it descends to every even torus Z4 /(2LZ4 ).
P

Corollary 2.2 (Quenched Conditioned Bipartite Reduction). Conditioning the pure K3 D4
Wilson measure µβ△ on a fixed configuration UB3 of one triality block (1/3 of all links) leaves a
conditional Gibbs measure on B1 ⊔ B2 (2/3 of all links) whose interaction graph is 8-regular and
bipartite between B1 and B2 (every triangle now pairs one link in B1 with one link in B2 via the
fixed link in B3 ), governed by the two orthogonal projections (EB1 , EB2 ). By the standard twoprojection Friedrichs-angle identity (von Neumann–Halmos–Deutsch), the quenched alternating
operator norm on M ⊥ = (Im EB1 ∩ Im EB2 )⊥ satisfies ∥EB2 EB1 |M ⊥ ∥ = c(EB1 , EB2 ), where
c(EB1 , EB2 ) is the Friedrichs cosine.

5


3

Exact Osterwalder–Schrader Site-Reflection Positivity

Consider the mixed W (F4 )-invariant lattice Wilson action on a finite even periodic torus
ΛL = D4 /(2LZ4 ) (L ≥ 2):
SΛL (β△ , β□ ; U ) = β△

Re Tr(1 − Uτ ) + β□

X
τ ∈P△ (ΛL )

X

Re Tr(1 − Up ).

(3)

p∈P□ (ΛL )

Let θ0 : ΛL → ΛL be the coordinate site reflection θ0 (x0 , x1 , x2 , x3 ) = (−x0 mod 2L, x1 , x2 , x3 ),
(0)
with two antipodal fixed hyperplanes Λ0 = {x0 ≡ 0} and ΛL = {x0 ≡ L}, partitioning ΛL
into closed half-tori Λ+ = {0 ≤ x0 ≤ L} and Λ− = {L ≤ x0 ≤ 2L} with common boundary
(0)
∂Λ+ = Λ0 ∪ ΛL . Define the antilinear reflection involution Θ0 on bounded measurable complex
observables F by complex conjugation composed with pullback:
∗

†
(θ0∗ U )(x,y) := U(θ0 (x),θ0 (y)) = U(θ
,
0 (y),θ0 (x))

(Θ0 F )(U ) := F (θ0∗ U ) ,

where z ∗ denotes the complex conjugate of z ∈ C, and the unitary link variables U(x,y) ∈ G ⊂
†
U (N ) satisfy U(y,x) = U(x,y)
.
Theorem 3.1 (Site-Reflection Positivity Across the Entire Positive Cone). On every finite
even periodic torus ΛL = D4 /(2LZ4 ) (L ≥ 2) and for every weak limit of the θ0 -symmetric
torus Gibbs measures µΛL ;β△ ,β□ as L → ∞:
(a) No link of D4 connects {x0 = −1} directly to {x0 = +1}, and zero K3 triangles straddle
(0)
Λ0 or ΛL : every τ ∈ P△ (ΛL ) lies completely in Λ+ or completely in Λ− .
(b) Every orthogonal square p ∈ P□ (ΛL ) intersecting both the interior of Λ+ and the interior of
Λ− is strictly θ0 -invariant: for each site (−1, y) adjacent to Λ0 (and analogously (L − 1, y)
(0)
adjacent to ΛL ), there are exactly 3 distinct straddling squares (one per spatial axis
i ∈ {1, 2, 3}, with 2 vertices on Λ0 ; among the 72 origin-incident unordered squares,
6 straddle Λ0 directly across x0 ∈ {−1, 0, +1}, while 3 lie in {0 ≤ x0 ≤ 2} and 3 in
{−2 ≤ x0 ≤ 0}), and 0 asymmetric straddling squares.
(c) Consequently, for every compact matrix gauge group G ⊂ U (N ) and all β△ ≥ 0, β□ ≥ 0,
the Gibbs measure µ = µΛL ;β△ ,β□ satisfies exact Osterwalder–Schrader site-reflection
positivity:
Z
Eµ F · (Θ0 F ) =


∗

F (U ) F (θ0∗ U )

dµ(U ) ≥ 0

for all bounded measurable observables F supported on links in Λ+ (and hence for every
weak limit of µΛL ;β△ ,β□ as L → ∞).
Proof. Every root r ∈ Φ(D4 ) satisfies r0 ∈ {−1, 0, 1}, so no link changes x0 by ±2. In any
K3 triangle {x, y, z}, all three pairwise differences are roots, so the x0 -span is at most 1;
(0)
hence no triangle can contain sites on both sides of Λ0 (or ΛL ). For an orthogonal square
{x, x+u, x+v, x+u+v} to intersect both sides of Λ0 , its x0 -span must be 2, forcing x = (−1, y)
and u0 = v0 = +1 (up to relabeling). Because u, v ∈ Φ(D4 ) with u0 = v0 = 1 and u · v = 0,
we must have u = (1, sei ) and v = (1, −sei ) for a unique spatial axis i ∈ {1, 2, 3} (changing
s = ±1 swaps u ↔ v, giving 3 distinct squares per site (−1, y)). Then u + v = (2, 0, 0, 0), so
the four vertices are (−1, y), (0, y + sei ), (0, y − sei ), and (1, y): two vertices lie on Λ0 (giving
6 origin-incident unordered squares straddling Λ0 , namely {0, (1, sei ), (−1, sei ), (0, 2sei )} for
i ∈ {1, 2, 3}, s ∈ {±1}, while 3 more lie in {0 ≤ x0 ≤ 2} and 3 in {−2 ≤ x0 ≤ 0}, accounting
for all 12 origin-incident squares of x0 -span 2), and θ0 leaves every straddling square invariant
by exchanging (−1, y) ↔ (1, y) and fixing both vertices on Λ0 (the identical argument holds at
(0)
ΛL ).
Splitting the Boltzmann weight into three factors yields:
6


(i) plaquettes strictly in Λ+ (not contained in ∂Λ+ ) and their θ0 -images in Λ− , contributing
e−S+ Θ0 (e−S+ );
(ii) plaquettes contained entirely in ∂Λ+ , where θ0 fixes all vertices and links pointwise, so
e−S∂ = e−S∂ /2 Θ0 (e−S∂ /2 ) because S∂ is real;
(iii) each θ0 -invariant straddling square p, decomposed into its upper two-link path γ+ from
(0, y − sei ) via (1, y) to (0, y + sei ) in Λ+ and its lower two-link return path γ− from
(0, y + sei ) via (−1, y) to (0, y − sei ) in Λ− . By path reversal and unitarity, Uγ− = (θ0∗ Uγ+ )† ,
whence
Tr(Up ) = Tr Uγ+ Uγ− = Tr Uγ+ (θ0∗ Uγ+ )†


=

N
X

(Uγ+ )αβ (θ0∗ Uγ+ )αβ

α,β=1

∗

=


N
X

(Uγ+ )αβ Θ0 (Uγ+ )αβ .


α,β=1

Since β□ ≥ 0, expanding exp β□ Re Tr Up = exp β2□ (Tr Up + (Tr Up )∗ ) in its convergent
power series expresses the straddling factor as a convergent sum of positive-type terms
Gm · Θ0 (Gm ) with Gm supported in Λ+ . Integrating against the product Haar measure
(which factorizes across Λ+ \ ∂Λ+ , Λ− \ ∂Λ+ , and ∂Λ+ , and is θ0 -invariant) yields Eµ [F ·
(Θ0 F )] ≥ 0 [8, 9]. Passing to any weak limit as L → ∞ preserves the inequality first
on bounded continuous local observables supported in Λ+ , and hence on all bounded
measurable observables in L2 (FΛ+ , µ) by density.


4

Classical Continuum Normalization on Scaled D4

√
Scale D4 by
vectors
√ 1/ 2 so that every nearest-neighbor edge has length a = 1: the scaled
√ root
4
are r̃ = r/ 2 with ∥r̃∥ = 1, and the 4-volume per vertex is vol4 (D4 ) = det(D4 )/( 2) = 2/4 =
1/2 (versus vol4 (Z4 ) = 1). Let Fµν (0 ≤ µ < ν ≤ 3) be a constant Abelian antisymmetric
2-form. For a K3 triangle spanned by (ũ, ṽ) and an orthogonal square spanned by (ũ, ṽ), the
projected signed areas give exact plaquette fluxes
Φ△ (u, v; F ) =

1X
(uµ vν − uν vµ )Fµν ,
4 µ<ν

Φ□ (u, v; F ) =

1X
(uµ vν − uν vµ )Fµν .
2 µ<ν

Because each distinct triangle is incident to 3 vertices and each distinct square to 4 vertices,
summing over all distinct plaquettes per unit 4-volume multiplies the origin-incident sum by
1/4
2
1
c△ = 1/3
1/2 = 3 for triangles and c□ = 1/2 = 2 for squares.
Definition 4.1 (Classical Per-Unit-Volume Moment Forms Q2 and Q4 ). For each plaquette
family F ∈ {△, (□, fol), (□, cross), (□, all)} on scaled D4 (a = 1, vol4 = 1/2), define the
per-unit-4-volume quadratic and quartic flux sums
QF
2 (F ) := cF

X

QF
4 (F ) := cF

Φp (F )2 ,

p∈F0

X

Φp (F )4 ,

(4)

p∈F0

where F0 is the set of origin-incident plaquettes of family F. For a constant Abelian field, the
P
classical Wilson action density LF (F ) = cF p∈F0 (1 − cos(a2 Φp (F ))) expands as
LF (F ) =

a4 F
a8 F
Q2 (F ) −
Q (F ) + O(a12 ).
2
24 4
7


Proposition 4.2 (Scale-Invariant Classical Normalization; cf. [1]). Let I1 (F ) =
Then:
4
QZ2 (F ) = I1 ,
Q△
2 (F ) = 2 I1 ,

2
0≤µ<ν≤3 Fµν .

P

(5)
Q□,all
(F ) = 6 I1 .
2
√
In particular, Q□,all
= 6I1 reflects the decoupling into six rotated ( 2Z)4 copies (Theo2
rem 2.1(c)), and matching the classical continuum Yang–Mills action density 2g12 I1 (F ) at
Q□,fol
(F ) = 2 I1 ,
2

Q□,cross
(F ) = 4 I1 ,
2

equal bare coupling g0 requires β△ = 12 βbare (Z4 ) for the pure K3 action.

0

Proof. By W (F4 ) transitivity on the 6 coordinate planes, QF
2 (F ) is proportional to I1 (F ), so
setting F01 = 1 (all other Fµν = 0) suffices. Direct summation over the 96 triangles, 24 planar
P
squares, and 48 cross-foliation squares yields exact integer sums (u0 v1 − u1 v0 )2 = 48, 16, 32
respectively (certified in Lean 4 Theorem d4_scale_invariant_continuum_amplification).
□,fol
1
1
1 1
1
Multiplying by 23 · 16
= 24
gives Q△
= 16/8 = 2
2 = 48/24 = 2; multiplying by 2 · 4 = 8 gives Q2
□,cross
and Q2
= 32/8 = 4, totaling 6.
Remark 4.3 (Incidence Counts vs. Renormalized and Non-Perturbative Physics). For reference,
at equal bare coupling β△ = 12 βbare (Z4 ), the per-link incidence counts (16 neighbor edges
and 8 incident triangles on D4 vs. 18 neighbor edges and 6 incident squares on Z4 ) give raw
16β
8β
classical bare-coupling ratios 18βbare△(Z4 ) = 49 and 6βbare△(Z4 ) = 23 . Because D4 has twice the
vertex density of Z4 at equal edge length and because rigorous Dobrushin uniqueness regions,
cluster-expansion radii, and physical crossover locations also depend on holonomy Hessians
and the 1-loop renormalization-group scale ratio ΛD4 /ΛZ4 , these raw incidence ratios carry no
standalone physical or constructive implication (see Open Problem 8.1).

5

Constructive k-Projection Alternating Heat-Bath Estimate

For any k-color chromatic disintegration of a lattice gauge measure into conditional expectations E1 , . . . , Ek on H = L2 (GE , µ) (orthogonal projections with common fixed subT
space V0 = ka=1 Im(Ea ), equal to C1 for ergodic finite-volume Wilson measures), let λGl =
P
inf ∥x∥=1, x∈V ⊥ k1 ka=1 ∥(I − Ea )x∥2 denote the additive k-block Glauber spectral gap and
0
Talt = Ek · · · E1 the systematic-scan alternating heat-bath sweep.
Proposition 5.1 (Elementary k-Projection Contraction Bound; cf. [11, 12]). For every k ≥ 1
and any k orthogonal projections E1 , . . . , Ek on a Hilbert space H with common fixed subspace
T
V0 = ka=1 Im(Ea ),
2
2
Ek · · · E1 |V ⊥
≤ 1−
λGl .
(6)
0
k+1
Proof. Fix a unit vector x0 ∈ V0⊥ and set xa = Ea xa−1 and ua = ∥(I − Ea )xa−1 ∥ ≥ 0 for
P
a = 1, . . . , k. By orthogonality of Ea , ∥xa−1 ∥2 = ∥xa ∥2 +u2a , telescoping to 1−∥xk ∥2 = ka=1 u2a .
By the triangle inequality and ∥I − Ea ∥ ≤ 1,
∥(I − Ea )x0 ∥ ≤ ∥(I − Ea )xa−1 ∥ + ∥x0 − xa−1 ∥ ≤ ua +

a−1
X
j=1

∥xj−1 − xj ∥ =

a
X

uj .

j=1

Squaring and summing over a = 1, . . . , k,
k λGl ≤

k
X
a=1

∥(I − Ea )x0 ∥2 ≤

k X
a
X

uj

2

a=1 j=1

≤

k

k(k + 1)
k(k + 1) X
u2j =
1 − ∥xk ∥2 ,
2
2
j=1

where the discrete triangular Cauchy–Schwarz inequality 2 ka=1 ( aj=1 uj )2 ≤ k(k + 1) kj=1 u2j
is proved constructively without Classical.choice in Lean 4.36.0 (k_projection_triangular_
P

8

P

P


cauchy_schwarz_universal). Dividing by k(k + 1)/2 yields (6). By comparison, the sharp
Xu–Zikatanov identity [12] expresses ∥Ek · · · E1 |V ⊥ ∥2 = 1 − (1 + c0 )−1 in terms of an infimum
0
over subspace splittings, and even within the triangle-inequality proof the constant k(k + 1)/2 is
π
slightly looser than the exact lower-triangular matrix norm (4 sin2 ( 2(2k+1)
))−1 (e.g. ≈ 5.05 < 6
at k = 3). Because λGl depends on the lattice, action, and 1/k normalization, (6) is an abstract
Hilbert-space estimate rather than a direct physical comparison across lattices.

6

Constant-Field F 4 Isotropy at w□ = 1/24 and 12 × 12 OpticalMode Kinematics

We now analyze classical Abelian rotational isotropy at both dimension 8 (O(a4 ) constant-field
F 4 ) and dimension 6 (O(a2 ) Abelian quadratic gluon kernel).

6.1

Unique Positive Constant-Field F 4 Isotropy in the Two-Cell Family

Splitting the 72 origin-incident orthogonal squares of D4 into 24 planar foliation squares and
48 cross-foliation squares is invariant under the hyperoctahedral subgroup W (B4 ) ⊂ W (F4 )
(order 384, index 3). Define the four W (B4 )-invariant parity-even quartic polynomials in Fµν
(0 ≤ µ < ν ≤ 3):
S4 :=

X

4
Fµν
,

comp
2 2
2 2
2 2
S22
:= F01
F23 + F02
F13 + F03
F12 ,

µ<ν
adj
S22
:=

X

Fα2 Fβ2 ,

comp
Pf cross := Pf(F )2 − S22
,

α<β
|α∩β|=1

where Pf(F ) = F01 F23 − F02 F13 + F03 F12 .
Lemma 6.1 (Dimension Count for W (B4 )- and O(4)-Invariant Parity-Even Quartics in F ).
Let Q4 (F ) = Sym4 (Λ2 R4 ). Then:
(a) The subspace Q4 (F )W (B4 ) of W (B4 )-invariant (hence automatically parity-even) quartic
comp
adj
polynomials has dimension exactly 4, with basis {S4 , S22
, S22
, Pf cross }.
(b) The subspace Q4 (F )O(4) has dimension exactly 2, with basis {I1 (F )2 , Pf(F )2 }.
adj
comp
(c) A polynomial aS4 + bS22
+ cS22
+ d Pf cross ∈ Q4 (F )W (B4 ) lies in Q4 (F )O(4) if and only
if c = 2a and b − 2a = d, in which case it equals a I1 (F )2 + d Pf(F )2 .

Proof. For (a), view any degree-4 monomial Fα1 Fα2 Fα3 Fα4 as a 4-edge multigraph H on
{0, 1, 2, 3}. Coordinate sign flip σk : ek 7→ −ek in W (B4 ) multiplies this monomial by
(−1)degH (k) , so W (B4 )-invariance requires degH (k) ∈ {0, 2, 4} for all k. If every edge of H
has even multiplicity, the S4 coordinate-permutation subgroup yields exactly three orbits:
a quadruple edge (6 monomials, spanning S4 ), two disjoint double edges (3 monomials,
comp
adj
spanning S22
), and two adjacent double edges (12 monomials, spanning S22
). If some
edge has odd multiplicity, deleting any double edge leaves an Eulerian simple graph with
2 or 4 edges on 4 vertices; since no 2-edge simple graph is Eulerian, H must be a simple
4-cycle on {0, 1, 2, 3}. The three 4-cycles correspond to F01 F23 F02 F13 , F01 F23 F03 F12 , and
F02 F13 F03 F12 , which form a single signed S4 -orbit under W (B4 ) (swapping e1 ↔ e2 exchanges
F01 F23 ↔ F02 F13 and negates F03 F12 ), so their W (B4 )-invariant span is 1-dimensional and
comp
generated by Pf cross = Pf(F )2 − S22
. Thus dim Q4 (F )W (B4 ) = 4.
For (b), every skew-symmetric matrix F ∈ so(4) is O(4)-conjugate to block-diagonal
form with eigenvalues ±iλ1 , ±iλ2 ; hence O(4)-invariant polynomials in F are symmetric
9


polynomials in (λ21 , λ22 ), whose degree-2 homogeneous subspace is 2-dimensional and spanned
comp
adj
by (λ21 + λ22 )2 = I1 (F )2 and λ21 λ22 = Pf(F )2 . Part (c) follows from I1 (F )2 = S4 + 2S22
+ 2S22
comp
and Pf(F )2 = S22
+ Pf cross .
Theorem 6.2 (Unique Positive Two-Cell Constant-Field F 4 Isotropy at w□ = 1/24). Within
the two-family triangle-plus-square D4 action space (excluding larger loops), assign weights
(w△ , wfol , wcross ) = (1, wfol , wcross ) to the K3 triangles, planar foliation squares, and crossfoliation squares. Then:
(a) Per unit 4-volume at edge length a = 1, the exact quartic forms (4) are
1
3 adj
Q△
4 = S4 + S22 ,
8
8

Q□,fol
= 2S4 ,
4

comp
adj
Q□,cross
= S4 + 6S22
+ 3S22
− 6 Pf cross .
4

□,fol
(b) Requiring Q△
+ wcross Q□,cross
∈ Q4 (F )O(4) has the unique solution
4 + wfol Q4
4

wfol = wcross =

1
> 0,
24

Qiso
4 (F ) =


1
I1 (F )2 − Pf(F )2 ,
4

Qiso
2 (F ) =

9
I1 (F ). (7)
4

Notably, wfol = wcross emerges automatically without being imposed, preserving full W (F4 )
symmetry and exact OS site-reflection positivity (Theorem 3.1) with strictly positive
weights and zero rectangles. (At O(a4 ), w□ = 1/24 removes constant-field F 4 anisotropy
only; O(p6 ) Abelian propagator anisotropy persists because W (F4 ) admits an independent
degree-6 invariant.)
Proof. By Lemma 6.1(a), each QF
4 is uniquely determined by evaluating (4) at four test
comp
configurations: (F01 = 1) fixes the S4 coefficient; (F01 = F23 = 1) fixes S22
; (F01 = F02 = 1)
adj
fixes S22 ; and (F01 = F23 = F02 = F13 = 1) fixes Pf cross . Direct evaluation (independently
cross-checked symbolically in 6 variables by verify_zero_float.py, Certificate 6) yields
comp
adj
(a). Multiplying the (S4 , S22
, S22
, Pf cross ) coordinates by 24 and setting wfol = wf /24,
wcross = wc /24, Lemma 6.1(c) gives the linear system 9 + 3wc = 2(3 + 2wf + wc ) and
6wc − 2(3 + 2wf + wc ) = −6wc , whose unique solution is wf = wc = 1 (certified in Lean 4
Theorem d4_unique_positive_f4_isotropy_linear_system), giving c1 = 1/4 and c2 =
−1/4.

6.2

Exact 12 × 12 Optical-Mode Kinematics and Abelian Quadratic O(a2 )
Isotropy

We now compute the exact tree-level Abelian quadratic gluon kernel on scaled D4 (a = 1).
Let Φ+ (D4 ) = {r1√
, . . . , r12 } be the 12 positive roots (rj ∈ Φ(D4 ) with first nonzero coordinate
+1) and r̃j = rj / 2 the corresponding unit link vectors (∥r̃j ∥ = 1). Each vertex x ∈ D4
carries 12 real link variables Aj (x + r̃j /2) (j = 1, . . . , 12) with Fourier amplitude Â(p) ∈ C12 .
Define the 12 × 4 unit-length acoustic embedding matrix S̃jµ := (r̃j )µ (so S̃ T S̃ = 3I4 , as
P12
j=1 (r̃j )µ (r̃j )ν = 3δµν ), and the orthogonal projector onto the 8-dimensional optical-mode
subspace ker(S̃ T ) ⊂ R12 :
Popt := I12 −

1
1
S̃ S̃ T = I12 − SS T ,
3
6

rank(Popt ) = 8,

(8)

√
where S = 2 S̃ has integer entries Sjµ = (rj )µ . Every 12-component link polarization
decomposes uniquely into a 4-component acoustic gluon field ε ∈ R4 and an 8-component
optical link displacement η ∈ Im(Popt ):
Â(p) = S̃ε + η,
10

S̃ T η = 0.

(9)


Zero-Momentum Link-Mode Spectrum (D4 K3 vs. 72-Squares)

(0,1)

0

0

24

24

24

24

(2,3)

0

0

24

24

24

24

(0,2)

24

24

0

0

24

24

(1,3)

24

24

0

0

24

24

(0,3)

24

24

24

24

0

0

(1,2)

24

24

24

24

0

0

Zero-momentum mass eigenvalue λk(M0)

K3 Foliation Matrix M = 24 A(K2, 2, 2)

24

18

Acoustic gluon Im(S)̃ (4 modes)
Optical link modes Im(Popt) (8 modes)
2
K3 action: M0tri = 24 Popt (mopt
= 24)

12

sq

72-square action: M0 = 0 (decoupled)

6

0
1

(0,1)
(2,3)
(0,2)
(1,3)
(0,3)
(1,2)
Red boxes: S3-triality blocks B1, B2, B3 (0 internal K3)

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

Eigenmode index k ∈ {1, … , 12} of 12 × 12 link space at p = 0

Figure 1: Left: The 6 × 6 K3 foliation-coupling matrix M = 24 A(K2,2,2 ) reordered by the
three S3 -triality blocks B1 , B2 , B3 (red 2 × 2 zero boxes). Right: Exact p = 0 link-mode
mass spectrum of M0△ = 24 Popt (4 massless acoustic gluon modes in Im(S̃) and 8 degenerate
massive optical modes at m2opt = 24) compared with M0□ = 0 (all 12 modes massless across six
√
decoupled ( 2Z)4 sublattices).
In Fourier space, the per-unit-4-volume Abelian quadratic action density is L(2) (p; Â) =

1
†
△
□
2 Â(p) M (p; w□ )Â(p) with M (p; w□ ) = M (p) + w□ M (p), where

M △ (p) :=

2 X
r△ (p)† r△ (p),
3 △=(u,v,d)

M □ (p) :=

1 X
r□ (p)† r□ (p).
2 □=(u,v)

(10)

Here r△ (p) and r□ (p) are the 1 × 12 linear holonomy row vectors (shifting triangle edge
midpoints relative to edge d = v − u):
r△ (p) · Â := su e−ip·ṽ/2 Âiu + sd Âid − sv e−ip·ũ/2 Âiv ,
 p · ũ 
 p · ṽ 
r□ (p) · Â := 2i sin
sv Âiv − 2i sin
su Âiu ,
2
2

(11)
(12)

where sr ∈ {±1} and ir ∈ {1, . . . , 12} are uniquely defined by r = sr rir .
Before solving the 12 × 12 Schur complement, we record the exact dimension of the W (F4 )invariant gauge-invariant dimension-6 polynomial space, which structurally governs the Abelian
quadratic kernel once optical modes are massive.
Lemma 6.3 (Uniqueness of the W (F4 )-Invariant Gauge-Invariant Dimension-6 Kernel). Let
V4,2 be the space of polynomials homogeneous of degree 4 in p ∈ R4 and degree 2 in ε ∈ R4 that
are invariant under continuum gauge shifts ε 7→ ε + c p.
W (B )

(a) The W (B4 )-invariant subspace V4,2 4 has dimension 2, spanned by T4iso (p, ε) := p2 (p2 ε2 −
P
(p · ε)2 ) and B2 (p, ε) := µ<ν (p2µ + p2ν )(pµ εν − pν εµ )2 .
W (F4 )

(b) The W (F4 )-invariant subspace V4,2
T4iso (p, ε).

has dimension exactly 1, spanned uniquely by

Proof. Under coordinate sign flips in W (B4 ), every monomial pa εb with ak = 4, bk = 2
must satisfy ak + bk ≡ 0 (mod 2) for each k ∈ {0, 1, 2, 3}. Under coordinate permutations
P

11

P


S4 ⊂ W (B4 ), such monomials fall into exactly 6 orbits:
O1 =

X

O4 =

X

O2 =

p4i ε2i ,

i

X

p4i ε2j ,

O3 =

X

O6 =

X X

i̸=j

p2i p2j (ε2i + ε2j ),

O5 =

i<j

p3i pj εi εj ,

i̸=j

X

p2i p2j ε2k ,

i<j
k̸=i,j

i

p2i pj pk εj εk .

j<k
j,k̸=i

Imposing ε 7→ ε + c p (equivalently setting the O(c) and O(c2 ) variations to 0) yields four
independent linear constraints on (c1 , . . . , c6 ): c1 = 0, c3 = −2c2 , c4 = c2 , and c6 = −c5 , leaving
a 2-dimensional subspace spanned by T4iso = O2 −2O3 +O4 +2O5 −2O6 and B2 = O2 −2O3 +O4 .
To check linear independence and impose full W (F4 ) invariance simultaneously, let sh ∈ W (F4 )\
P
W (B4 ) be reflection across h = 12 (1, 1, 1, 1), sending x 7→ x − 12 ( k xk )(1, 1, 1, 1). Evaluating
at (p, ε) = ((1, 0, 0, 0), (0, 1, 0, 0)) gives (T4iso , B2 ) = (1, 1), whereas at (p′ , ε′ ) = (sh (p), sh (ε)) =
( 12 (1, −1, −1, −1), 21 (−1, 1, −1, −1)) every (p′k )2 = 1/4, giving (T4iso , B2 ) = (1, 1/2). Because
1 1 
iso
iso
1 1/2 is invertible, T4 and B2 are linearly independent; and because T4 is O(4)-invariant
W (F )

while B2 (p′ , ε′ ) ̸= B2 (p, ε), V4,2 4 = R · T4iso . (Without gauge invariance, the W (F4 )-invariant
degree-(4, 2) space has dimension 3.)
(0)

(1)

(2)

(1)

Expanding (11)–(12) as r△ (p) = r△ + r△ (p) + r△ (p) + O(p3 ) and r□ (p) = r□ (p) + O(p3 ),
the O(p2 ) acoustic–optical coupling vector M (2) (p)(S̃ε) ∈ R12 receives three contributions:
(0,2)
(0)† (2) (1,1)
(1)† (1)
(1)† (1)
b△ (p, ε) from r△ r△ , b△ (p, ε) from r△ r△ , and w□ b□ (p, ε) from r□ r□ , where
(0,2)

b△ (p, ε) :=
(1,1)

b△ (p, ε) j :=


 1

2 X
v△ · − (p · ṽ)2 (ũ · ε) − (p · ũ)2 (ṽ · ε) ,
3 △=(u,v,d)
8

(13)


1 X
(p · w̃)2 (r̃j · ε) − (p · r̃j )(p · w̃)(w̃ · ε) ,
3 w∈Φ(D )

(14)

4

rj ·w=1

b□ (p, ε) j :=


X

(p · w̃)2 (r̃j · ε) − (p · r̃j )(p · w̃)(w̃ · ε) ,

(15)


w∈Φ(D4 )
rj ·w=0

with v△ := su eiu + sd eid − sv eiv ∈ R12 denoting the p = 0 triangle holonomy vector.
Theorem 6.4 (Exact 12×12 Optical-Mode Kinematics and Abelian Quadratic O(a2 ) Isotropy).
For the mixed W (F4 )-invariant action (3) on scaled D4 (a = 1) with w△ = 1 and arbitrary
w□ = β□ /β△ ≥ 0 (wfol = wcross = w□ ):
(a) Exact degenerate scalar optical mass matrix: At p = 0,


M0△ = 24 Popt = 24 I12 −


1
S̃ S̃ T ,
3

M0□ = 0.

(16)

Thus all 8 optical link modes acquire a uniform strictly positive mass m2opt = 24 β△
whenever β△ > 0, leaving a single massless 4-component acoustic gluon,
√ whereas at β△ = 0
all 8 optical modes are massless (reflecting the six decoupled rotated ( 2Z)4 gauge theories).
(b) Identical vanishing of the r(1)† r(1) optical couplings: For all (p, ε) ∈ R4 × R4 , both
(1,1)
b△ and b□ lie strictly in Im(S̃) = ker(Popt ):
(1,1)

b△ (p, ε) =


2
S̃ p2 ε − (p · ε)p ,
3

(1,1)

b□ (p, ε) = 2 S̃ p2 ε − (p · ε)p ,

whence Popt b△ (p, ε) ≡ 0 and Popt b□ (p, ε) ≡ 0 identically.
12


(17)


(c) Exact Abelian quadratic effective kernel via 12 × 12 Schur complement: Minimizing Â† M (p; w□ )Â over the 8 massive optical modes η ∈ Im(Popt ) adds the w□ (0,2)
1
independent Schur-complement shift K4△,Schur (p, ε) = − 24
∥Popt b△ (p, ε)∥2 , yielding for
all (p, ε) ∈ R4 × R4 and all w□ ≥ 0:
Keff (p, ε; w□ ) = (2 + 6w□ ) p2 ε2 − (p · ε)2 −


9w□ + 1 2 2 2
p p ε − (p · ε)2 + O(p6 ). (18)
36

(d) Physical interpretation (Abelian on-shell propagator improvement vs. frozen
truncation and w△ = 0): Because T4iso (p, ε) = p2 (p2 ε2 − (p · ε)2 ) corresponds to the onshell-vanishing equation-of-motion operator Tr(Dµ Fµν )2 , every W (F4 )-symmetric mixed
action with β△ > 0, β□ ≥ 0 achieves exact Abelian quadratic O(a2 ) rotational isotropy
and automatic tree-level on-shell O(a2 ) improvement strictly in the Abelian quadratic
gluon propagator (realizing on D4 gauge links the spherical-design isotropy mechanism
of [1, 4, 5]; full non-Abelian on-shell improvement additionally requires treating the Tr F 3
three-gluon vertex), with off-shell ratio
K eff (p, ε; w□ )
9w□ + 1
− 24
=
,
p K2 (p, ε; w□ )
72 (3w□ + 1)

(19)

evaluating to 1/72 for pure K3 (w□ = 0) and 11/648 at the unique positive constant-field
F 4 -isotropic point w□ = 1/24 (Theorem 6.2). By contrast:
• Freezing η = 0 breaks exact lattice gauge invariance at O(p4 ) (giving K4△,bg (p, p) = +1/8
at p = (1, 1, 0, 0)), landing in the 3-dimensional non-gauge-invariant W (F4 ) space and
producing a spurious K3 dispersion spread (1/96 vs. 5/384);
• Setting w△ = 0 leaves M0□
preventing optical-mode elimination: the theory
√ = 0,
4
decouples into six rotated ( 2Z) copies, each carrying an anisotropic W (B4 ) gluon
(spread 1/16).
Proof. For (a), at p = 0 each square gives r□ (0) = 0, so M0□ = 0, while each triangle (u, v, d)
T . Every positive root r lies in 24 origin-incident triangles (contributing
gives r△ (0) = v△
j
P
T
24 to the diagonal of △ v△ v△ ), and every pair of non-orthogonal roots (rj · rk = ±1)
shares 6 origin-incident triangles with opposite relative orientation (sign ∓1), while orthogonal
P
T
T = 36I
pairs share 0. Since (SS T )jk = rj · rk ∈ {2, ±1, 0}, we have △ v△ v△
12 − 6SS
(certified entrywise in Lean 4 Theorem d4_optical_mass_matrix_scalar_projection), and
multiplying by c△ = 2/3 yields M0△ = 24I12 − 4SS T = 24Popt .
For (b), fix a positive root rj ∈ Φ+ (D4 ) (by W (F4 ) transitivity, take rj = (1, 1, 0, 0)).
First, the 6 orthogonal roots w ∈ Φ(D4 ) with rj · w = 0 form three antipodal pairs along
P
an orthonormal basis of rj⊥ ⊂ R4 , giving the completeness identity w⊥rj w̃α w̃β = 2 δαβ −

(r̃j )α (r̃j )β . Substituting into (15) eliminates the cubic (p · r̃j )2 (r̃j · ε) terms identically:
b□ (p, ε) j = 2 p2 − (p · r̃j )2 (r̃j · ε) − 2(p · r̃j ) p · ε − (p · r̃j )(r̃j · ε)


= 2 r̃j · p2 ε − (p · ε)p .


Second, the 8 acute roots w ∈ Φ(D4 ) with rj · w = 1 are (1, 0, ±1, 0), (1, 0, 0, ±1), (0, 1, ±1, 0),
P
(0, 1, 0, ±1); direct coordinate summation gives rj ·w=1 w̃α w̃β = 2 δαβ (each diagonal entry
sums four terms of 1/2, while off-diagonal entries either have disjoint support or cancel pairwise
in sign). Substituting into (14) immediately yields
(1,1)

b△ (p, ε) j =


1 2
2
2p (r̃j · ε) − 2(p · r̃j )(p · ε) = r̃j · p2 ε − (p · ε)p ,
3
3

13


proving (17) identically over all (p, ε) ∈ R4 × R4 .
For (c), by inversion symmetry (u, v) 7→ (−u, −v) the Hermitian matrix M (p; w□ ) =
(1)
M (−p; w□ ) is real symmetric and even to all orders in p (in particular Msf = 0 and no
(1,1)

odd powers of p enter the small-p expansion), and by (b) both b△ and b□ vanish upon
projection by Popt . Hence, in the small-momentum regime where Popt M (p; w□ )Popt = 24Popt +
O(p2 ) is strictly positive definite on Im(Popt ), minimizing Â† M (p; w□ )Â over η ∈ Im(Popt )
(0,2)
sets η∗ = −(24Popt )+ Popt b△ (p, ε) + O(p4 ), shifting the O(p4 ) acoustic kernel strictly by
(0,2)

1
∥Popt b△ (p, ε)∥2 .
− 24
To prove that K4eff (p, ε; w□ ) is invariant under continuum gauge shifts ε 7→ ε + c p, consider
i
an exact Abelian lattice gauge transformation δ Âj (p) = 2i sin(p · r̃j /2)χ̂(p) = i(p · r̃j )χ̂ − 24
(p ·
3
5
†
r̃j ) χ̂ + O(p ), under which Â M (p; w□ )Â is strictly invariant. Projecting onto the acoustic
coordinate ε = 13 S̃ T Â uses the spherical 4-design identity of D4 (equivalent to the absence of a
quartic W (F4 ) invariant):
12
X

(r̃j )µ (p · r̃j )3 =

j=1

3 2
p pµ
2

(µ = 0, 1, 2, 3),

verified
immediately on the coordinate axes (6 positive roots with r0 = 1 each contribute
√
(1/ 2)4 = 1/4, total 6/4 = 3/2). Hence the projected acoustic gauge orbit is


δεµ (p) = i 1 −

p2 
pµ χ̂(p) + O(p5 ),
48

which remains strictly parallel to p through order O(p3 ). Because the quadratic O(p2 ) kernel
K2 (p, ε) = (2 + 6w□ )(p2 ε2 − (p · ε)2 ) has null vector p, its bilinear variation under δ (3) ε ∝ p2 p
vanishes identically; therefore minimizing out η preserves exact invariance of K4eff (p, ε; w□ )
W (F )
under continuum shifts ε 7→ ε + c p. Since M (p; w□ ) is W (F4 )-invariant, K4eff ∈ V4,2 4 , so
Lemma 6.3(b) forces K4eff (p, ε; w□ ) = c(w□ ) T4iso (p, ε) for a single scalar c(w□ ).
Finally, we compute c(w□ ) analytically by evaluating at the single axis mode p= (1, 0, 0, 0),
P
1
ε = (0, 1, 0, 0), where T4iso = 1. Expanding |r△ (p) · (S̃ε)|2 to O(p4 ) gives 23 △ − 48
(ṽ1 ũ0 −

△,bg
1
1
1
1
3
3
2
2
2
ũ1 ṽ0 )(ṽ1 ũ0 − ũ1 ṽ0 ) + 64 (ṽ1 ũ0 − ũ1 ṽ0 ) = − 12 + 16 = − 48 for K4
(the 48 triangles touching
coordinates 0 and 1). Evaluating (13) at p = (1, 0, 0, 0), ε = (0, 1, 0, 0) in the standard ordering
of Φ+ (starting with (1, ±1, 0, 0), (1, 0, ±1, 0), (1, 0, 0, ±1), (0, 1, ±1, 0), (0, 1, 0, ±1), (0, 0, 1, ±1))
gives
1
(0,2)
b△ = √ (2, −2, 0, 0, 0, 0, −1, −1, −1, −1, 0, 0)T ,
6 2
(0,2)

which already satisfies S̃ T b△

(0,2)

= 0, so Popt b△

(0,2)

= b△

(0,2)

1
and ∥Popt b△ ∥2 = 72
(4 + 4 + 1 + 1 +

1
1
1 + 1) = 16 . Hence K4△,Schur = − 24
· 61 = − 144
, and

K4△,eff = −

1
1
1
−
=− .
48 144
36

For the 72 squares at p = (1, 0, 0, 0), ε = (0, 1, 0, 0), expanding 4 sin2 (p · ũ/2)(ṽ · ε)2 yields
K4□ = − 41 (matching the 3-block average of the Z4 face-diagonal ratio 1/24 times K2□ = 6).
1
□ +1
Combining gives c(w□ ) = − 36
− w4□ = − 9w36
, proving (18) (independently cross-checked
over all 9 free variables (p, ε, w□ ) and via full 12 × 12 matrix inversion at p = (1, 2, 3, 5) in
Certificate 8).

14


Lattice Action (a = 1 edge)

Axis
(1, 0, 0, 0)

Face diag.
(1, 1, 0, 0)

Body diag.
(1, 1, 1, 1)

Spread
(Max − Min)

Z4 Wilson squares (dynamical)
D4 72-sq (w△ = 0, 1 coset)
D4 pure K3 (frozen η = 0)

1/12
1/24
1/96

1/24
1/12
5/384

1/48
1/24
1/96

1/16 (aniso.)
1/16 (6 × Z4 )
1/384 (spurious)

D4 pure K3 (dyn., w□ = 0)
D4 w□ = 1/24 (dyn. + F 4 -iso)

1/72
11/648

1/72
11/648

1/72
11/648

0 (exact iso.)
0 (exact iso.)

Table 1: Exact normalized tree-level Abelian O(a2 ) gluon-kernel ratios −k4 /(p2 k2 ) at edge
length a = 1 across
modes (polarizations (0, 1, 0, 0), (0, 0, 1, 0), (1, −1, 0, 0)). For a
√ transverse
4
single rotated ( 2Z) coset of pure 72-squares (w△ = 0), (1, 1, 0, 0) is a rotated coordinate axis
(1/12), (1, 0, 0, 0) and (1, 1, 1, 1) are face diagonals (1/24), and (1, 0, 1, 0) is a body diagonal
(1/48), reproducing the full Z4 spread 1/16. For any w△ = 1, w□ ≥ 0, eliminating the 8 massive
optical modes yields exact Abelian quadratic O(a2 ) isotropy.
Positive-Weight O(a 4) Constant-Field F 4 Isotropy
|cadj − 2cS4 | (F 4 defect)

Normalized O(a 2) ratio −k4/(p 2k2) (a = 1)

Quartic F 4 O(4)-breaking amplitude

0.175

Abelian Quadratic O(a 2) Gluon Kernel (a = 1)

Unique zero: wsq = 1/24

0.150
0.125
0.100
Exact F 4 + Abelian O(a 2)
wsq = 1/24 > 0
(OS-RP, 0 rect.)

0.075
0.050
0.025
0.000
0.00

0.02

0.04

0.06

0.08

0.10

ℤ 4 Wilson (anisotropic, spread 1/16)

0.08

D4 K3 frozen η = 0 (gauge-breaking)
D4 K3 dynamical (1/72, exact iso.)

0.07

D4 wsq = 1/24 dyn. (11/648, exact iso.)

0.06
0.05
0.04
0.03
0.02
0.01
0.00

Square-to-triangle weight ratio wsq = βsq/βtri

Axis
(1, 0, 0, 0)

Body diag.
(1, 1, 1, 1)

Face diag.
(1, 1, 0, 0)

Figure 2: Left: Exact zero crossing of the dimension-8 constant-field F 4 O(4)-anisotropy defect
at the unique strictly positive OS-reflection-positive weight wsq = 1/24 (within the two-cell
family). Right: Normalized Abelian quadratic O(a2 ) gluon-kernel ratios −k4 /(p2 k2 ) at edge
length a = 1, contrasting anisotropic Z4 Wilson, gauge-breaking frozen K3 (η = 0), and exact
optical-mode-eliminated dynamical isotropy for pure K3 (1/72) and wsq = 1/24 (11/648).

7

Three-Layer Verification Summary

All machine verifications were executed on OVH Limburgo (x86_64 Linux, Lean 4.36.0,
Python 3.12.3/SymPy). Exact full SHA-256 digests of the verified artifacts are:
• lean/D4TrialityDualityAndSymanzikDichotomy.lean:
059e26522839f8d0706d768aa2086af515096c48da7d3de49c097109511b9ef5

• verify/verify_zero_float.py (ZERO_FLOAT_AST_CLEAN = True, 8/8 certs, pytest pass):
c81ef8d344e822ffda57ffcd65dd32f91955c0aeef26d86233f56e338578b82f

• data/d4_triality_exact_certificate.json:
2db8fb858c66b78b0c35966588c04717dbc3ccf067742a52a8071e37e5abfab5

8

Open Problems for Future Work

Open Problem 8.1 (One-Loop ΛD4 /ΛZ4 Matching for Pure K3 and w□ = 1/24). Extend
Celmaster’s 1-loop perturbative analysis on the BCH/D4 lattice [1, 2] to compute the exact
15


Result

Layer 1 (Lean 4.36.0 aux.)

Layer 2 (Zero-Float SymPy)

Layer 3

Thm. 2.1(a)–(c) (S3 , χ△ = 3)
Thm. 2.1(d) (χ□ (Z4 ) = 4)
Thm. 3.1 (OS θ0 geometry)
Prop. 4.2 (Q2 , bare norm.)
Prop. 5.1 (discrete CS)
Thm. 6.2 (w□ = 1/24, Qiso
4 )
Thm. 6.4 (M0△ , Keff )

d4_s3_triality_..., d4_foliation_...
z4_f4_sharp_four_coloring (0 CC)
d4_unconditional_os_...
d4_scale_invariant_...
k_projection_... (0 CC)
d4_unique_positive_f4_...
d4_optical_mass_matrix_...

Certs 1–3 (L = 2, 3 tori, M )
Cert 7 ((Z/4Z)4 torus)
Cert 4 (0 tri, 3/12 sym sq)
Cert 5 (Q2 = 2, 2, 4, 6)
Cert 7 (constructive bound)
Cert 6 (6-var F 4 solve)
Cert 8 (9-var + p = (1, 2, 3, 5))

Sec. 2
Sec. 2
Sec. 3
Sec. 4
Sec. 5
Sec. 6
Sec. 6

Table 2: Three-layer verification matrix. Layer 1 (lean -DwarningAsError=true) machinechecks 9/9 finite combinatorial, F4 -coloring, linear-system, optical mass-matrix, and discrete
Cauchy–Schwarz declarations with 0 sorry, 0 warnings, and standard axioms only (0 CC
denotes 0 Classical.choice). All main theorems are proved analytically in Layer 3 and
cross-checked symbolically in Layer 2.
w=1/24

3
scale ratios ΛK
/ΛZ4 , incorporating the 8 massive optical link modes (m2opt =
D4 /ΛZ4 and ΛD4
24 β△ ), to determine the renormalized scaling behavior of the w□ = 1/24 action across the
crossover.

Open Problem 8.2 (Non-Abelian Tr F 3 , Dimension-8 Operators, and 1-Loop Radiative Shift).
Compute the non-Abelian tree-level three-gluon (Tr F 3 ) and dimension-8 commutator/(D2 F )2
coefficients of the w□ = 1/24 action on D4 after optical-mode elimination, together with the
1-loop radiative shift δw□ = O(g02 ) of the F 4 -isotropy point.
Open Problem 8.3 (Quenched Bipartite Transfer Contraction on 4D D4 SU(2)). Exploiting
Corollary 2.2 (3-color S3 -triality disintegration) and Theorem 3.1(a) (0 straddling K3 triangles
across Λ0 ), determine whether uniform bounds on the quenched Friedrichs cosine c(EB1 , EB2 |
UB3 ) < 1 yield improved rigorous strong-coupling one-slab transfer contraction rates on 4D D4
SU(2) lattice gauge theory.

References
[1] W. Celmaster, Gauge theories on the body-centered hypercubic lattice, Phys. Rev. D 26
(1982), 2955–2963.
[2] W. Celmaster, Average plaquette of SU(2) gauge theory on a body-centered hypercubic
lattice, Phys. Rev. D 28 (1983), 2076–2078.
[3] W. Celmaster, Evidence for improved scaling of SU(2) gauge theory on a body-centered
hypercubic lattice, Phys. Rev. Lett. 52 (1984), 403–406.
[4] H. Neuberger, Lattice-corrected universality, the F4 lattice, and scaling in four-dimensional
Φ4 theories, Phys. Lett. B 199 (1987), 536–540.
[5] G. Bhanot, K. Bitar, U. M. Heller, and H. Neuberger, ϕ4 on F4 : Analytical results, Nucl.
Phys. B 343 (1990), 467–506.
[6] M. Creutz, Monte Carlo study of quantized SU(2) gauge theory, Phys. Rev. D 21 (1980),
2308–2315.
[7] N. Cabibbo and E. Marinari, A new method for updating SU(N ) matrices in computer
simulations of gauge theories, Phys. Lett. B 119 (1982), 387–390.
[8] K. Osterwalder and R. Schrader, Axioms for Euclidean Green’s functions, Commun. Math.
Phys. 31 (1973), 83–112; 42 (1975), 281–305.
16


[9] E. Seiler, Gauge Theories as a Problem of Constructive Quantum Field Theory and
Statistical Mechanics, Lecture Notes in Physics 159, Springer, 1982.
[10] M. Lüscher and P. Weisz, On-shell improved lattice gauge theories, Commun. Math. Phys.
97 (1985), 59–77.
[11] J. H. Bramble, J. E. Pasciak, J. Wang, and J. Xu, Convergence estimates for product
iterative methods with applications to domain decomposition, Math. Comp. 57 (1991),
1–21.
[12] J. Xu and L. Zikatanov, The method of alternating projections and the method of subspace
corrections in Hilbert space, J. Amer. Math. Soc. 15 (2002), 573–597.
[13] zxpeng2007, yang-mills-lean4-phase1: Kernel-verified Lean 4.36.0 multiscale 4D SU(N )
lattice Yang–Mills,
https://github.com/zxpeng2007/yang-mills-lean4-phase1
(2026).

17

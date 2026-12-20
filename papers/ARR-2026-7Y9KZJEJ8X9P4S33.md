# Eight-Dimensional Hadamard Polar Sub-Duality of the Full CHSH Quantum Body Q_{2,2,2,2}: Exact Local to No-Signaling Duality, a Four-Line Frobenius-Schmidt Proof, and Sharp Separation from NPA_1 cap NS

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7Y9KZJEJ8X9P4S33/](https://airr.science/papers/ARR-2026-7Y9KZJEJ8X9P4S33/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7Y9KZJEJ8X9P4S33/ARR-2026-7Y9KZJEJ8X9P4S33-v1.pdf](https://airr.science/papers/ARR-2026-7Y9KZJEJ8X9P4S33/ARR-2026-7Y9KZJEJ8X9P4S33-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7Y9KZJEJ8X9P4S33` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif4c34
- **AIRR-RATING-1.4 Screening:** 5.90/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267y9kzjej8x9p4s33.v1](https://n2t.net/ark:/77985/a1arr20267y9kzjej8x9p4s33.v1)

## How to Cite

> Lluis Eriksson (2026). Eight-Dimensional Hadamard Polar Sub-Duality of the Full CHSH Quantum Body Q_{2,2,2,2}: Exact Local to No-Signaling Duality, a Four-Line Frobenius-Schmidt Proof, and Sharp Separation from NPA_1 cap NS. AIRR.SCIENCE, ARR-2026-7Y9KZJEJ8X9P4S33 (v1). https://airr.science/papers/ARR-2026-7Y9KZJEJ8X9P4S33/

```bibtex
@article{arr_2026_7y9kzjej8x9p4s33,
  author  = {Lluis Eriksson},
  title   = {{Eight-Dimensional Hadamard Polar Sub-Duality of the Full CHSH Quantum Body Q_{2,2,2,2}: Exact Local to No-Signaling Duality, a Four-Line Frobenius-Schmidt Proof, and Sharp Separation from NPA_1 cap NS}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7Y9KZJEJ8X9P4S33 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7Y9KZJEJ8X9P4S33/},
}
```

## Abstract

While Le, Meroni, Sturmfels, Werner, and Ziegler established exact polar self-duality for the four-dimensional zero-marginal correlator slice of the minimal Bell scenario, the polar-dual geometry of the full eight-dimensional CHSH bodies ^8 retaining all four single-party marginals (a_0, a_1, b_0, b_1) and all four correlators (c_00, c_01, c_10, c_11) has remained open. We resolve this structure completely. First, we construct the explicit symmetric Hadamard operator T_8 = - (H_2, H_2, H_2 H_2) (T_8 = 2^-6, T_8^2 = (12^4, 14^4)) and prove that it maps bijectively onto and bijectively onto, yielding the exact Mahler equality M_0() = M_0() and proving rigidity in the (2,n,2,2) family: L_2,n NS_2,n^ fails for every n 3. Second, we derive an exact all-(n_A, n_B) fiber-integral formula for (NS_n_A,n_B) (giving closed forms for n_A = 2, n_B = 1 6 up to dimension 20) and an exact eight-corner PR-box decomposition (each corner of volume 16/315), establishing _8() = 2176/315, _8() = 2048/315, _8() = 34/315, _8() = 32/315, ratio 16/17, and M_0() = M_0() = 69632/99225 > 9^9/(8!)^2. Third, we prove strict eight-dimensional quantum polar sub-duality T_8(): reducing via Masanes' two-qubit theorem, local dephasing, and real Schmidt decomposition to a Frobenius-Schmidt bilinear form yields a four-line proof resting on the ring identity (1 + c(x+y) + xy)^2 - (1-c^2)(1-x^2)(1-y^2) = (c + x + y + cxy)^2, while strictness is certified purely over via an exact 2 2 block bound on the tilted-CHSH extreme point at = 6/ 41. This yields the unconditional Mahler sandwich 1617 M_0() < M_0() < 1716 M_0(). Fourth, we prove that T_8(K) K^ fails sharply for every standard outer relaxation: _ = 2 (PR-box, with h_ (T_8 p_PR) = 2), _ 32 (exact rank-2 equilateral-triangle witness paired with a local vertex), and _ 6860762500 = 1.097712 > 1 via a strictly positive-definite, strictly no-si

## Full Text

AIRR.SCIENCE · ARR-2026-7Y9KZJEJ8X9P4S33 v1 [Mathematics] 18 Dec 2026

Eight-Dimensional Hadamard Polar Sub-Duality
of the Full CHSH Quantum Body Q2,2,2,2:
Exact Local to No-Signaling Duality, a Four-Line
Frobenius-Schmidt Proof,
and Sharp Separation from NPA1 ∩ N S
Lluis Eriksson
editor@airr.science

December 2026

Abstract
While Le, Meroni, Sturmfels, Werner, and Ziegler established exact polar self-duality for the
four-dimensional zero-marginal correlator slice of the minimal Bell scenario, the polar-dual geometry of the full eight-dimensional CHSH bodies L2,2 ⊂ Q2,2 ⊂ N S 2,2 ⊂ R8 retaining all four
single-party marginals (a0 , a1 , b0 , b1 ) and all four correlators (c00 , c01 , c10 , c11 ) has remained open.
We resolve this structure completely. First, we construct the explicit symmetric Hadamard oper4
4
ator T8 = − blkdiag(H2 , H2 , H2 ⊗ H2 ) (det T8 = 2−6 , T82 = diag( 12 , 14 )) and prove that it maps
◦
◦
L2,2 bijectively onto N S 2,2 and N S 2,2 bijectively onto L2,2 , yielding the exact Mahler equality
∼ N S ◦ fails for
M0 (L2,2 ) = M0 (N S 2,2 ) and proving rigidity in the (2, n, 2, 2) family: L2,n =
2,n
every n ≥ 3. Second, we derive an exact all-(nA , nB ) fiber-integral formula for Vol(N S nA ,nB )
(giving closed forms for nA = 2, nB = 1 . . . 6 up to dimension 20) and an exact eight-corner
PR-box decomposition (each corner of volume 16/315), establishing Vol8 (N S 2,2 ) = 2176/315,
Vol8 (L2,2 ) = 2048/315, Vol8 (L◦2,2 ) = 34/315, Vol8 (N S ◦2,2 ) = 32/315, ratio 16/17, and M0 (L2,2 ) =
M0 (N S 2,2 ) = 69632/99225 > 99 /(8!)2 . Third, we prove strict eight-dimensional quantum polar
sub-duality T8 (Q2,2 ) ⊊ Q◦2,2 : reducing via Masanes’ two-qubit theorem, local dephasing, and real
Schmidt decomposition to a Frobenius-Schmidt bilinear form yields a four-line proof resting on the
ring identity (1+c(x+y)+xy)2 −(1−c2 )(1−x2 )(1−y 2 ) = (c+x+y+cxy)2 , while strictness is certi√
fied purely over Z via an exact 2×2 block bound on the tilted-CHSH extreme point at α = 6/ 41.
16
This yields the unconditional Mahler sandwich 17
M0 (L2,2 ) < M0 (Q2,2 ) < 17
16 M0 (L2,2 ). Fourth, we
◦
prove that T8 (K) ⊆ K fails sharply for every standard outer relaxation: maxN S 2,2 = 2 (PR-box,
√
with hQ2,2 (T8 pPR ) = 2), maxNPA1 ≥ 32 (exact rank-2 equilateral-triangle witness paired with a
local vertex), and maxNPA1 ∩N S 2,2 ≥ 68607
62500 = 1.097712 > 1 via a strictly positive-definite, strictly
no-signaling rational witness pair passing the Tsirelson-Landau-Masanes inequality and all tiltedCHSH inequalities. All algebraic, geometric, and separation claims are machine-certified across
four layers including six exact-Q degree-1 oriented manifolds in R5 and R8 and 20 constructive
theorems in pure-Init Lean 4.36.0 with zero classical choice.

1

Introduction and Main Results

The minimal bipartite Bell scenario (2, 2, 2, 2), in which two spatially separated parties Alice and
Bob each perform two dichotomic measurements A0 , A1 and B0 , B1 with outcomes in {±1}, is the
foundational arena of quantum nonlocality [1, 2, 3, 4]. In expectation coordinates, a no-signaling
behavior is represented by an eight-dimensional vector
p = (a0 , a1 , b0 , b1 , c00 , c01 , c10 , c11 ) ∈ R8 ,
where ai = ⟨Ai ⟩, bj = ⟨Bj ⟩, and cij = ⟨Ai Bj ⟩ for i, j ∈ {0, 1}. The classical (local hidden-variable)
polytope L2,2 , the quantum correlation body Q2,2 , and the no-signaling polytope N S 2,2 form a nested
1


chain of full-dimensional compact convex bodies L2,2 ⊊ Q2,2 ⊊ N S 2,2 ⊂ [−1, 1]8 containing the origin
in their interiors.
In a landmark paper, Le, Meroni, Sturmfels, Werner, and Ziegler [8] studied the four-dimensional
zero-marginal correlator slice Qcorr ⊂ R4 (fixing ai = bj = 0) and proved that it is exactly polar
self-dual: an orthogonal Hadamard rotation maps Qcorr bijectively onto Q◦corr while swapping the
4D cross-polytope Lcorr and the 4D hypercube N S corr . When the four single-party marginals are
restored, the symmetry changes dramatically: L2,2 , Q2,2 , and N S 2,2 are no longer centrally symmetric, the local polytope has 16 vertices and 24 facets while the no-signaling polytope has 24 vertices
and 16 facets, and tilted CHSH inequalities [7] couple marginals non-trivially to correlators.
A natural question arises: does an explicit eight-dimensional Hadamard duality survive for the
full (2, 2, 2, 2) Bell bodies, and if so, is Q2,2 polar self-dual, strictly polar sub-dual, or neither?
We answer this question completely and unconditionally, showing that the full 8D symmetric
Hadamard map T8 swaps L2,2 and N S 2,2 under polarity, sends Q2,2 strictly inside Q◦2,2 , and provides
a surprisingly sharp necessary condition for membership in Q2,2 that rejects strictly positive-definite,
strictly no-signaling behaviors passing both the Tsirelson-Landau-Masanes (TLM) correlator bound
and every tilted-CHSH inequality.
Definition 1.1 (Full (2, n, 2, 2) Bell Bodies, Polar Duals, and Mahler Volume). For integers nA , nB ≥
1, let d = nA + nB + nA nB and write vectors in Rd as p = (a0 , . . . , anA −1 , b0 , . . . , bnB −1 , (cij )i,j ).
(a) The local polytope LnA ,nB is the convex hull of the 2nA +nB deterministic vectors with ai , bj ∈
{±1} and cij = ai bj .
(b) The no-signaling polytope N S nA ,nB is defined by the 4nA nB positivity inequalities
1 + αai + βbj + αβcij ≥ 0

(0 ≤ i < nA , 0 ≤ j < nB , α, β ∈ {±1}).

(c) The quantum body QnA ,nB is the closure of {(⟨Ai ⟩ρ , ⟨Bj ⟩ρ , ⟨Ai ⊗Bj ⟩ρ )} over all bipartite quantum
states ρ and Hermitian involutions A2i = Bj2 = I.
(d) For (nA , nB ) = (2, 2), we write L2,2 , Q2,2 , N S 2,2 ⊂ R8 . Their polar duals are K ◦ := {W ∈ R8 :
hK (W ) ≤ 1} where hK (W ) := supp∈K ⟨W, p⟩, and their origin-centered Mahler volume [9] is
M0 (K) := Vol8 (K) Vol8 (K ◦ ).
(e) The level-1 NPA relaxation [6] NPA1 ⊂ R8 is the set of vectors p for which there exist x, y ∈
[−1, 1] such that the 5 × 5 moment matrix
1 a0 a1 b0 b1
a
x c00 c01 
 0 1



1 c10 c11  ⪰ 0.
Γ(p; x, y) := a1 x


 b0 c00 c10 1
y 
b1 c01 c11 y
1




(f) Define the symmetric Hadamard matrices
1 1 1
H2 :=
,
2 1 −1
!

H4 := H2 ⊗ H2 ,

T8 := − blkdiag(H2 , H2 , H4 ) ∈ R8×8 .

Note that although L2,2 , Q2,2 , N S 2,2 are not centrally symmetric, flipping all outcomes of Alice
sends (ai , bj , cij ) 7→ (−ai , bj , −cij ) and flipping all outcomes of Bob sends (ai , bj , cij ) 7→ (ai , −bj , −cij ).
Both involutions preserve L2,2 , Q2,2 , N S 2,2 , and the intersection of their +1-eigenspaces is {0}. Thus
the origin is the unique fixed point, centroid, and Santaló point of all three bodies, so M0 (K) equals
the intrinsic affine-invariant Mahler volume [10].
We now state our five main theorems.
Theorem 1.1 (Exact Eight-Dimensional Hadamard Polar Duality and n = 2 Rigidity). The operator
T8 ∈ R8×8 is symmetric with T82 = diag( 21 , 12 , 12 , 12 , 14 , 14 , 41 , 14 ) and det T8 = 2−6 , and satisfies:
2


(a) T8 maps the 16 vertices of L2,2 bijectively onto the 16 positivity facet normals of N S 2,2 , and
Q
maps the 8 Popescu-Rohrlich (PR) vertices (0, 0, 0, 0, c00 , c01 , c10 , c11 ) ( cij = −1) bijectively
onto the 8 CHSH facet normals of L2,2 . Consequently,
T8 (L2,2 ) = N S ◦2,2 ,

T8 (N S 2,2 ) = L◦2,2 ,

1
Vol8 (N S ◦2,2 ) = 64
Vol8 (L2,2 ),

1
Vol8 (L◦2,2 ) = 64
Vol8 (N S 2,2 ),

and therefore M0 (L2,2 ) = M0 (N S 2,2 ) identically.
(b) In the infinite bipartite family (2, n, 2, 2) (R3n+2 ), the trivial case n = 1 has L2,1 = N S 2,1 with
exact duality T5 (L2,1 ) = N S ◦2,1 for T5 = − blkdiag(H2 , 1, H2 ) (det T5 = − 41 ). For every n ≥ 3,
|Facet(N S 2,n )| = 8n < 2n+2 = |Vert(L2,n )|, so L2,n and N S ◦2,n are not linearly isomorphic.
Thus n = 2 is the unique non-trivial (2, n, 2, 2) scenario exhibiting local to no-signaling polar
duality.
Theorem 1.2 (Exact All-n No-Signaling Volumes and PR-Box Corners). (a) For all nA , nB ≥ 1,
with d = nA + nB + nA nB , the no-signaling volume is
Vol(N S nA ,nB ) = 2

nA +nB +nA nB

nY
A −1 nY
B −1

Z

[0,1]nA +nB i=0

1 − max(xi , yj ) dx dy.


j=0

In particular, for nA = 2, exact piecewise-polynomial integration yields Vol5 (N S 2,1 ) = 64
15 ,
19456
383008768
109969408
Vol8 (N S 2,2 ) = 2176
,
Vol
(N
S
)
=
,
Vol
(N
S
)
=
,
Vol
(N
S
)
=
11
2,3
14
2,4
17
2,5
315
1485
14189175
1879605 ,
1082547503104
and Vol20 (N S 2,6 ) = 8249586345 .
(b) The complement N S 2,2 \ L2,2 is the disjoint union of 8 congruent PR-box corner regions, each
16
of exact volume 315
. Hence
Vol8 (L2,2 ) =

2048
,
315

Vol8 (N S 2,2 ) =

2176
,
315

Vol8 (N S ◦2,2 ) =

32
,
315

Vol8 (L◦2,2 ) =

34
,
315

16
with exact volume ratio Vol8 (L2,2 )/ Vol8 (N S 2,2 ) = 17
and exact Mahler volume

M0 (L2,2 ) = M0 (N S 2,2 ) =

69632
99
≈ 0.701759 >
≈ 0.238310.
99225
(8!)2

Theorem 1.3 (Strict Eight-Dimensional Quantum Polar Sub-Duality). The full eight-dimensional
CHSH quantum body Q2,2 ⊂ R8 satisfies the strict polar sub-duality inclusion
T8 (L2,2 ) = N S ◦2,2 ⊊ T8 (Q2,2 ) ⊊ Q◦2,2 ⊊ T8 (N S 2,2 ) = L◦2,2 .
Equivalently, ⟨T8 q, p⟩ ≤ 1 for all q, p ∈ Q2,2 , while there exist boundary points q ∈√ ∂Q2,2 with
hQ2,2 (T8 q) < 1 strictly (in particular, the tilted-CHSH extreme point qAMP at α = 6/ 41 satisfies
hQ2,2 (T8 qAMP ) < 1 by a pure-integer 2 × 2 block certificate). As an immediate corollary,
16
1
1
17
M0 (L2,2 ) =
Vol8 (L2,2 )2 <
Vol8 (Q2,2 )2 < M0 (Q2,2 ) <
M0 (L2,2 ).
17
64
64
16
Theorem 1.4 (Equality Locus and Sharp Separation from N S 2,2 , NPA1 , and NPA1 ∩ N S 2,2 ). The
polar sub-duality inequality ⟨T8 q, p⟩ ≤ 1 is sharp on Q2,2 × Q2,2 (attained on both the zero-marginal
CHSH locus and all 16 local positivity facets), yet fails strictly on every standard outer relaxation of
Q2,2 :
(a) No-signaling polytope N S 2,2 : for the PR-box√pPR = (0, 0, 0, 0, −1, −1, −1, 1) ∈ N S 2,2 , we have
⟨T8 pPR , −pPR ⟩ = 2 > 1 and hQ2,2 (T8 pPR ) = 2 > 1.
(b) Level-1 NPA relaxation NPA1 : the exact rank-2 rational vector qtri = ( 12 , 12 , 1, − 21 , 12 , 21 , 12 , 12 ) ∈
NPA1 (whose 5 × 5 Gram matrix realizes the equilateral triangle) paired with the local deterministic vertex ptri = (−1, −1, 1, −1, −1, 1, −1, 1) ∈ L2,2 satisfies ⟨T8 qtri , ptri ⟩ = 23 > 1 (reflecting
the exact positivity violation pqtri (1, 0|0, 1) = − 18 < 0).
3


(c) Intersecting with positivity (NPA1 ∩ N S 2,2 ): there exist explicit pure-Q vectors qnpa , pnpa ∈ R8
whose 5 × 5 moment matrices are strictly positive definite (all five exact Sylvester minors > 0)
149
and whose 16 probabilities are strictly positive (mini,j,α,β (1 + αai + βbj + αβcij ) = 5000
> 0),
yet
68607
⟨T8 qnpa , pnpa ⟩ =
= 1.097712 > 1.
62500
P
Moreover, pnpa satisfies the Tsirelson-Landau-Masanes correlator inequality (max arcsin <
2.98 < π) and every tilted-CHSH inequality (worst gap < −0.03), proving that T8 (Q2,2 ) ⊆ Q◦2,2
strictly cuts off behaviors surviving NPA1 ∩ N S 2,2 ∩ TLM ∩ tilted-CHSH.
Theorem 1.5 (Zero-Float Exact-Q/Z, Eight-Dimensional Manifold, and Lean 4.36.0 Certification).
All finite-dimensional algebraic, volumetric, and separation claims above are machine-certified with
zero floating-point arithmetic:
(a) Six pulling-triangulated polytopes [12] in dimensions 5 and 8, namely L2,1 (16 simplices), N S ◦2,1
(16 simplices), L2,2 (248 simplices), N S ◦2,2 (248 simplices), N S 2,2 (344 simplices), and L◦2,2 (416
simplices), pass all four exact-Q degree-1 oriented (d − 1)-manifold axioms (positive Bareiss determinants [11], zero unbalanced ridges, facet containment, and generic super-increasing prime
ray-cast degree 1).
(b) Eight exact-Q/Z certificates (C01 to C08) verified by scripts/verify_zero_float.py (with
zero float literals, zero float calls, and zero scientific-library imports) confirm T8 and T5 bijections, exact all-n volumes (n = 1 . . . 6), Frobenius-Schmidt polynomial identities over 726
rational triples, pure-Z strictness bounds, all 31 principal minors of Γqtri ⪰ 0, strict Sylvester
positivity of Γqnpa , Γpnpa ≻ 0, and four negative red controls.
(c) Twenty constructive theorems in pure-Init Lean 4.36.0 (HadamardSubDuality8D.lean) verify
the master Frobenius-Schmidt polynomial identities over Z, the 3-term Lagrange identity, the
pure-Z strictness inequalities, the full 8 × 8 and 5 × 5 matrix bijections, all-n ≥ 3 rigidity, exact
8D volumes and Mahler bounds, and all three separation witnesses with zero external libraries,
zero sorry, and zero classical choice.

2

Exact Hadamard Polar Duality and n = 2 Rigidity

Proof of Theorem 1.1. Since H2 is symmetric with H22 = 21 I2 and det H2 = − 12 , the tensor product
H4 = H2 ⊗ H2 is symmetric with H42 = 41 I4 and det H4 = 14 . Therefore T8 = − blkdiag(H2 , H2 , H4 )
4
4
is symmetric with T82 = diag( 21 , 14 ) and det T8 = (− 12 )2 · 14 = 2−6 .
For any deterministic local vertex v = (a0 , a1 , b0 , b1 , a0 b0 , a0 b1 , a1 b0 , a1 b1 ) ∈ Vert(L2,2 ) with
a0 , a1 , b0 , b1 ∈ {±1}, observe that
H2

a0
a1

!

1 a0 + a1
=
2 a0 − a1

!

= αei ,

H2

b0
b1

!

= βej ,

where (i, α) ∈ {0, 1} × {±1} is determined uniquely by a0 = a1 = α (i = 0) or a0 = −a1 = α (i = 1),
and (j, β) ∈ {0, 1} × {±1} is determined identically from (b0 , b1 ). Because the correlator block is the
Kronecker product (a0 , a1 )T ⊗ (b0 , b1 )T , we obtain
H4 (a0 , a1 )T ⊗ (b0 , b1 )T = (αei ) ⊗ (βej ) = αβ eij .


Applying the minus sign yields T8 v = (−αei , −βej , −αβeij ), which is precisely the normal vector of
the positivity inequality −αai − βbj − αβcij ≤ 1 defining N S 2,2 . Since the map (a0 , a1 , b0 , b1 ) 7→
(i, j, α, β) is a bijection between two sets of cardinality 16, T8 (Vert(L2,2 )) = Vert(N S ◦2,2 ) and hence
T8 (L2,2 ) = N S ◦2,2 .
Q
Next, let p = (0, 0, 0, 0, c00 , c01 , c10 , c11 ) be any of the 8 PR-box vertices ( cij = −1). Every
row of H4 is an even-parity sign vector divided by 4. Since c has odd parity, c disagrees with
4


any even-parity row in an odd number of coordinates (1 or 3), so the inner product is ±2, giving
(−H4 c)r ∈ {± 21 } for all r. Checking the product of the four entries directly (or via the exact
Q
1
integer identity checked in thm12), (−H4 c)r = − 16
, so −H4 c lies in 12 {±1}4 with odd parity.
Since T8 is invertible, it maps the 8 PR-box vertices bijectively onto the 8 CHSH facet normals of
L2,2 , yielding T8 (N S 2,2 ) = L◦2,2 . The volume identities follow from | det T8 | = 2−6 , and multiplying
gives M0 (L2,2 ) = Vol8 (L2,2 ) Vol8 (L◦2,2 ) = Vol8 (L2,2 ) · 2−6 Vol8 (N S 2,2 ) = Vol8 (N S ◦2,2 ) Vol8 (N S 2,2 ) =
M0 (N S 2,2 ).
For (b), when n = 1 the scenario (2, 1, 2, 2) in R5 has 8 local vertices (a0 , a1 , b0 , a0 b0 , a1 b0 ) and 8
positivity facets −αai − βb0 − αβci0 ≤ 1, which define the same polytope L2,1 = N S 2,1 ; the identical
Kronecker calculation shows T5 = − blkdiag(H2 , 1, H2 ) (det T5 = − 41 ) maps Vert(L2,1 ) bijectively
onto Vert(N S ◦2,1 ). For all n ≥ 3, L2,n has 2n+2 vertices while N S 2,n has exactly 4 · 2n = 8n positivity
facets (hence N S ◦2,n has at most 8n vertices). An immediate induction shows 8n < 2n+2 for every
n ≥ 3 (base n = 3: 24 < 32; step n → n + 1: 8(n + 1) ≤ 16n < 2n+3 ), ruling out any linear
isomorphism L2,n ∼
= N S ◦2,n .

3

Exact All-n Volumes and PR-Box Corner Decomposition

Proof of Theorem 1.2. For any fixed marginal vector (a, b) ∈ [−1, 1]nA +nB , the four positivity inequalities for each pair (i, j) read
−1 + |ai + bj | ≤ cij ≤ 1 − |ai − bj |.
These constraints decouple completely across all nA nB pairs (i, j), and the length of the feasible
interval for cij is

2 − |ai + bj | − |ai − bj | = 2 1 − max(|ai |, |bj |) ≥ 0.
Integrating first over all correlators cij and then exploiting evenness in each coordinate |ai | = xi , |bj | =
yj ∈ [0, 1] (factor 2nA +nB ) yields the exact formula in (a). When nA = 2, ordering 0 ≤ x0 ≤ x1 ≤ 1
(factor 2) decouples all nB integrals over yj :
g(x0 , x1 ) :=

Z 1
0

(1 − max(x0 , y))(1 − max(x1 , y)) dy =

1 x21 x31 x20 x20 x1
−
+
−
+
.
3
2
6
2
2

Thus Vol(N S 2,n ) = 23+3n 01 0x1 g(x0 , x1 )n dx0 dx1 , whose exact polynomial evaluations for n =
R R
1
1 . . . 6 (computed in pure Q via 01 0x1 xa0 xb1 dx0 dx1 = (a+1)(a+b+2)
) give all six closed forms in (a).
For (b), recall that N S 2,2 \ L2,2 is the union of the 8 open CHSH corner regions Uσ := {p ∈
P
Q
N S 2,2 : i,j σij cij > 2} indexed by odd-parity σ ∈ {±1}4 ( σij = −1). First, the 8 regions are
pairwise disjoint: distinct odd σ, τ differ on a subset D of size |D| ≥ 2, and adding the two strict
P
inequalities yields 2 (i,j)∈D
/ σij cij > 4, impossible since |D| ≥ 2 leaves at most 2 terms each bounded
by 1.
By symmetry, all 8 corners have equal volume, so consider σ = (+1, +1, +1, −1): c00 + c01 + c10 −
c11 > 2. For fixed (a, b) ∈ [−1, 1]4 , introduce the non-negative slack variables
R R

z00 := 1−|a0 −b0 |−c00 ,

z01 := 1−|a0 −b1 |−c01 ,

z10 := 1−|a1 −b0 |−c10 ,

z11 := 1−|a1 +b1 |+c11 .

Setting Sdef (a, b) := |a0 − b0 | + |a0 − b1 | + |a1 − b0 | + |a1 + b1 |, the CHSH violation reads
E(a, b) := 2 − Sdef (a, b). Whenever Sdef (a, b) < 2, the triangle inequality gives

P

i,j zij <

2|a0 | = (a0 − b0 ) + (a0 − b1 ) − (a1 − b0 ) + (a1 + b1 ) ≤ Sdef (a, b) < 2,
and by symmetry all four marginals satisfy |ai |, |bj | < 1 automatically; likewise, 2 max(|ai |, |bj |) ≤
Sdef (a, b), so every box width satisfies 2(1 − max(|ai |, |bj |)) ≥ E(a, b), ensuring that the simplex
P
{z ≥ 0 :
zij < E(a, b)} never clips the opposite wall of the no-signaling fiber! Thus the corner
volume is exactly
Z
max(0, 2 − Sdef (a, b))4
Vol8 (Uσ ) =
da0 da1 db0 db1 .
4!
R4
5


The linear change of variables (d1 , d2 , d3 , d4 ) = (a0 − b0 , a0 − b1 , a1 − b0 , a1 + b1 ) has Jacobian
determiR
4
P
nant −2 (| det | = 2). Using orthant symmetry (factor 2 ) and the Dirichlet integral dk ≥0, dk ≤2 (2 −
P

4!
dk )4 dd = 28 · 8!
, we obtain

Vol8 (Uσ ) =

1 1
28 · 4!
27
16
·
· 24 ·
=
=
.
2 24
8!
5·6·7·8
315

16
2176
2048
Subtracting 8 · 315
= 128
315 from Vol8 (N S 2,2 ) = 315 gives Vol8 (L2,2 ) = 315 . Theorem 1.1(a) imme◦
32
16
69632
34
◦
diately supplies Vol8 (N S 2,2 ) = 315 , Vol8 (L2,2 ) = 315 , ratio 17 , and M0 (L2,2 ) = M0 (N S 2,2 ) = 99225
,
9
2
which exceeds the 8D simplex bound 9 /(8!) by exact integer arithmetic (thm16).

4

Four-Line Frobenius-Schmidt Proof of Strict Polar Sub-Duality

Proof of Theorem 1.3. We first prove the inclusion T8 (Q2,2 ) ⊆ Q◦2,2 , i.e., ⟨T8 q, p⟩ ≤ 1 for all q, p ∈
Q2,2 . By bilinearity, it suffices to check all pairs of extreme points q, p ∈ ext(Q2,2 ).
Step 1: Reduction to real pure two-qubit states and Frobenius matrices. By Masanes’
theorem [5], every extreme point of Q2,2 is achieved by measuring four rank-1 projective dichotomic
observables A0 , A1 , B0 , B1 on a pure two-qubit state |ψ⟩ ∈ C2 ⊗ C2 . Since two traceless Hermitian
involutions on C2 span at most a two-dimensional real subspace, local SU (2) rotations on Alice and
Bob place the Bloch vectors of A0 , A1 and B0 , B1 inside span{Z, X} and align their angle bisectors:
A0 + A1
= cos α Z,
2

B0 + B1
= cos β Z,
2

A0 − A1
= sin α X,
2

B0 − B1
= sin β X,
2
!

1 1
, we have (A0 , A1 )T =
for angles α, β ∈ [0, π/2]. Setting Dα := diag(cos α, sin α) and H :=
1 −1
HDα (Z, X)T . Because Z, X, Z ⊗ Z, Z ⊗ X, X ⊗ Z, X ⊗ X are all real symmetric matrices, replacing
ρ = |ψ⟩⟨ψ| by its real dephasing 21 (ρ + ρ∗ ) leaves all eight expectations unchanged while expressing ρ
as a convex combination of real pure two-qubit states. By bilinearity, we may assume both |ψ⟩ and
|ϕ⟩ are real pure two-qubit states.
By real singular value decomposition of the 2 × 2 amplitude matrix, there exist t, t′ ∈ [0, π/4] and
′ , R′ ∈ O(2) such that the {Z, X}-plane reduced Bloch vectors and
orthogonal matrices RA , RB , RA
B
2 × 2 correlation matrices take the exact Schmidt form
r = c RA e1 ,

s = c RB e1 ,

T
T = RA diag(1, sψ ) RB
,

and analogously for p with c′ = cos(2t′ ), s′ = sin(2t′ ) (where we write c = cos(2t), sψ = sin(2t) ∈
[0, 1]). Direct substitution into T8 = − blkdiag(H2 , H2 , H2 ⊗ H2 ) yields the exact identity (using
H2 H = I2 ):
−⟨T8 q, p⟩ = rT (Dα HDα′ )r′ + sT (Dβ HDβ ′ )s′ + Tr T T (Dα HDα′ )T ′ (Dβ HDβ ′ )T .


T D HD ′ R′ and V := RT D HD ′ R′ , orthogonality preserves Frobenius norms:
Setting U := RA
α
α A
β B
B β

∥U ∥2F = ∥Dα HDα′ ∥2F = (cos2 α + sin2 α)(cos2 α′ + sin2 α′ ) = 1,

∥V ∥2F = 1.

Writing the entries of U and V as unit vectors u = (u0 , u1 , u2 , u3 ) ∈ S 3 (for (U11 , U21 , U12 , U22 )) and
v = (v0 , v1 , v2 , v3 ) ∈ S 3 (for (V11 , V21 , V12 , V22 )), the inequality 1 − ⟨T8 q, p⟩ ≥ 0 simplifies identically
to
1 + cc′ (u0 + v0 ) + u0 v0 + sψ u1 v1 + s′ u2 v2 + sψ s′ u3 v3 ≥ 0.
(1)

6


Step 2: Three-line algebraic proof of (1). By symmetry between (c, sψ ) and (c′ , s′ ), assume
without loss of generality that 0 ≤ c ≤ c′ ≤ 1, so 0 ≤ s′ ≤ sψ ≤ 1 and 0 ≤ sψ s′ ≤ sψ . By
Cauchy-Schwarz (the 3-term Lagrange identity, thm04),
′

′

q

|sψ u1 v1 + s u2 v2 + sψ s u3 v3 | ≤ sψ |u1 ||v1 | + |u2 ||v2 | + |u3 ||v3 | ≤ sψ (1 − u20 )(1 − v02 ).


Next, since 0 ≤ cc′ ≤ c, setting (x, y) := (u0 , v0 ) if u0 + v0 ≤ 0 and (x, y) := (−u0 , −v0 ) if u0 + v0 > 0
gives cc′ (u0 + v0 ) ≥ c(x + y) while preserving u0 v0 = xy and (1 − u20 )(1 − v02 ) = (1 − x2 )(1 − y 2 ).
Thus it suffices to prove
q

1 + c(x + y) + xy ≥ sψ (1 − x2 )(1 − y 2 )

∀ x, y ∈ [−1, 1], c, sψ ∈ [0, 1], c2 + s2ψ = 1.

From the exact ring identity (1+xy)2 −(x+y)2 = (1−x2 )(1−y 2 ) ≥ 0 (thm01), we have 1+xy ≥ |x+y|,
so 1 + c(x + y) + xy ≥ (1 − c)|x + y| ≥ 0. Squaring both sides and applying the master ring identity
(thm02) gives
1 + c(x + y) + xy

2

− (1 − c2 )(1 − x2 )(1 − y 2 ) = (c + x + y + cxy)2 ≥ 0.

Taking square roots proves (1), hence T8 (Q2,2 ) ⊆ Q◦2,2 .
Step 3: Pure-integer proof of strict inclusion T8 (Q2,2 ) ⊊ Q◦2,2 . Consider the Acín-Massar√
Pironio tilted-CHSH extreme point [7] at α = 6/ 41, for which c := cos(2t) = 35 , s := sin(2t) = 45 ,
cµ := cos µ = √541 , and sµ := sin µ = √441 (tan µ = s). Here qAMP = (c, 0, ccµ , ccµ , cµ , cµ , ssµ , −ssµ ) ∈
√
∂Q2,2 attains the exact tilted-CHSH bound αa0 + c00 + c01 + c10 − c11 = 8 + 2α2 = √2041 . Applying
T8 yields
c
ss
c
ss 
T8 qAMP = − 2c , − 2c , −ccµ , 0, − 2µ , − 2µ , − 2µ , + 2µ .
A′ +A′

A′ −A′

For any pair of Alice’s projective observables written in rotated Pauli basis as 0 2 1 = xX, 0 2 1 =
√
yZ (x ∈ [0, 1], y = 1 − x2 ≥ 0) and any Bob observables B0′ , B1′ with ∥B0′ ∥ = ∥B1′ ∥ = 1, the Bell
operator splits in the X-eigenbasis {|+⟩, |−⟩} ⊗ C2 as
!

B(T8 qAMP ) =

−cx − cµ (c + x)B0′
−ssµ yB1′
.
′
−ssµ yB1
cx − cµ (c − x)B0′

For any unit vector (ψ+ , ψ− ) ∈ C2 ⊕ C2 with ∥ψ+ ∥2 = p and ∥ψ− ∥2 = 1 − p, operator-norm bounds
√ √
√ √
on B0′ , B1′ give ⟨B(T8 qAMP )⟩ ≤ ( p, 1 − p)M (x)( p, 1 − p)T ≤ λmax (M (x)), where
!

M (x) :=

a(x) b(x)
,
b(x) d(x)

a(x) = cµ (c + x) − cx,

d(x) = cµ |c − x| + cx,

p

b(x) = ssµ 1 − x2 .

25
256
1
2
Now invoke the two pure-integer bounds c2µ = 41
< 16
25 (625 < 656, thm05) and (ssµ ) = 1025 < 4
4 3
3
12
1
13
1
8
(1024 < 1025, thm06). Thus a(x) < 5 ( 5 + x) − 5 x = 25 + 5 x (so 1 − a(x) > 25 − 5 x ≥ 25 > 0) and
b(x)2 < 14 (1 − x2 ). Splitting [0, 1] at x = 53 :
13
51
21 2
• On x ∈ [0, 35 ]: 1 − d(x) > 25
+ 15 x > 0, and (1 − a(x))(1 − d(x)) − b(x)2 > 2500
+ 100
x >0
(thm07).
7
2
• On x ∈ [ 53 , 1]: 1 − d(x) > 37
25 − 5 x ≥ 25 > 0, and

2500 (1 − a(x))(1 − d(x)) − b(x)2 > 1325x2 − 2560x + 1299 =


(1325x − 1280)2 + 82775
>0
1325

identically for every x ∈ R (thm08).
By Sylvester’s criterion, I2 − M (x) ≻ 0 for all x ∈ [0, 1], so compactness yields hQ2,2 (T8 qAMP ) ≤
maxx∈[0,1] λmax (M (x)) < 1 (≈ 0.9683). Since T8 is invertible, T8 (qAMP ) ∈ ∂(T8 (Q2,2 )) ∩ int(Q◦2,2 ),
proving T8 (Q2,2 ) ⊊ Q◦2,2 .
Finally, T8 (Q2,2 ) ⊊ Q◦2,2 implies Vol8 (Q◦2,2 ) > 2−6 Vol8 (Q2,2 ), hence
2
2
◦
16
1
1
17
17 M0 (L2,2 ) = 64 Vol8 (L2,2 ) < 64 Vol8 (Q2,2 ) < M0 (Q2,2 ) < Vol8 (N S 2,2 ) Vol8 (L2,2 ) = 16 M0 (L2,2 ).

7


5

Equality Locus and Sharp Separation from Outer Relaxations

Proof of Theorem 1.4. Inspecting the proof of Theorem 1.3, equality ⟨T8 q, p⟩ = 1 holds on two notable families: (i) on the zero-marginal CHSH slice (c = c′ = 0), where (c+x+y+cxy)2 = (x+y)2 = 0
forces u0 = −v0 and matched tail vectors (recovering exact 4D self-duality [8]); and (ii) on all 16
deterministic local vertices (c = c′ = 1, u0 = v0 = −1), where T8 (L2,2 ) = N S ◦2,2 touches every
positivity facet of N S 2,2 .
For the outer relaxations, all three separations are exact rational identities certified in C06, C07,
and Lean (thm18 to thm20):
(a) For pPR = (0, 0, 0, 0, −1, −1, −1, 1) ∈ N S 2,2 , we have T8 pPR = (0, 0, 0, 0, 21 , 12 , 12 , − 12 ), giving
√
√
⟨T8 pPR , −pPR ⟩ = 2 > 1 (with −pPR ∈ N S 2,2 ), while hQ2,2 (T8 pPR ) = 21 · 2 2 = 2 > 1 by
Tsirelson’s bound [2].
√

√

(b) Take the five unit vectors in R2 given by v0 = b0 = (1, 0), a0 = a1 = ( 12 , 23 ), and b1 = (− 21 , 23 ).
Their Gram matrix Γqtri ∈ Q5×5 is exact rank-2 positive semidefinite (all 31 principal minors ≥ 0,
certified in C06) and yields qtri = ( 12 , 12 , 1, − 21 , 12 , 12 , 12 , 12 ) ∈ NPA1 . Pairing with the deterministic
local vertex ptri = (−1, −1, 1, −1, −1, 1, −1, 1) ∈ L2,2 gives T8 qtri = (− 21 , 0, − 14 , − 34 , − 12 , 0, 0, 0)
and ⟨T8 qtri , ptri ⟩ = 23 > 1, directly exposing the negativity pqtri (1, 0|0, 1) = 14 (1 − 12 − 12 − 12 ) =
− 81 < 0.
(c) Define the two rational vectors (listed explicitly with their moment parameters (x, y) in Appendix A):
3069
3069
693
7227
6633 7227 6633
qnpa = − 10000
, − 10000
, − 1250
, 0, 10000
, − 10000
, 10000 , 10000 ,


1881
1881
1881 297
297
99
, 0, 1881
pnpa = − 625
5000 , 5000 , − 2500 , − 2500 , 500 , − 500 ,


(x, y) =

99
1000 , 0 ,


693
(x, y) = 0, 2500
.


Exact Bareiss elimination verifies that all five leading principal minors of both Γ(qnpa ; x, y)
and Γ(pnpa ; x, y) are strictly positive (so both lie strictly inside NPA1 ), and all 16 positivity
149
expressions satisfy 1 + αai + βbj + αβcij ≥ 5000
> 0 (so both lie strictly inside N S 2,2 ). Direct
68607
rational multiplication gives ⟨T8 qnpa , pnpa ⟩ = 62500 = 1.097712 > 1. Independent checks in
P
test_18 confirm that pnpa satisfies all odd-parity TLM arcsin bounds (max arcsin < 2.98 < π)
and every tilted-CHSH inequality (α ∈ [0, 2], worst gap < −0.03), while hQ2,2 (T8 pnpa ) > 1.01 >
1.

6

Visual Diagnostics, Exact Certificates, and Scope Boundaries

Figure 1 visualizes the two central structural discoveries: panel (a) compares the exact supremum
supK×K ⟨T8 q, p⟩ across the hierarchy L2,2 ⊂ Q2,2 ⊂ NPA1 ∩ N S 2,2 ⊂ N S 2,2 and NPA1 , showing
how T8 (K) ⊆ K ◦ holds tightly on L2,2 and Q2,2 while failing sharply on every standard outer
relaxation; panel (b) plots the exact 2 × 2 block upper bound maxx∈[0,1] λmax (M (x)) for the tilted√
CHSH boundary point qAMP (α), highlighting our pure-Z strictness certificate at α = 6/ 41 (c =
3
4
5 , s = 5 , bound < 0.9683 < 1). Table 1 summarizes all six exact-Q degree-1 oriented manifolds, and
Table 2 states the exact verification tier of every claim.

7

Discussion

The transition from exact 4D self-duality [8] to strict 8D Hadamard polar sub-duality illuminates
a subtle structural phenomenon in quantum foundations. Restoring single-party marginals breaks
self-duality between Q2,2 and Q◦2,2 , yet preserves the one-sided polarity inclusion T8 (Q2,2 ) ⊊ Q◦2,2 for
a deeply algebraic reason: under real Schmidt decomposition, the quantum-mechanical correlation
constraint contracts the exact Frobenius norm ∥U ∥F = ∥V ∥F = 1 onto the single ring identity
(1 + c(x + y) + xy)2 − (1 − c2 )(1 − x2 )(1 − y 2 ) = (c + x + y + cxy)2 . Conversely, any outer relaxation

8


supq,p∈K ⟨T8 q, p⟩

λmax bound on hQ2,2 (T8 qAMP )

Exact duality (≤ 1)
√
Sub-duality (≤ 1)
2
Violation (> 1)
Threshold = 1

1.6
1.4

≥ 1.500

Dual boundary hQ2,2 = 1

1.00

0.98
1.2

≥ 1.098
1.000

1.000

0.96

1.0

Pure-Z √
cert.
α = 6/ 41
(< 0.9683)

Block UB
Cert. (< 1)

K

0.8
L2,2

Q2,2

α

0.94
0.0

NPA1 PR in NPA1
∩ N S 2,2 Q◦2,2

(a) T8 polar duality vs. outer relaxations

0.4

0.8

1.2

1.6

(b) Strictness certificate on ∂Q2,2

Figure 1: (a) Exact and certified lower bounds on supq,p∈K ⟨T8 q, p⟩ across the nested 8D hierarchy:
T8 preserves duality on L2,2 and Q2,2 (≤ 1), while failing strictly on NPA1 ∩ N S 2,2 (≥ 68607
62500 ), the
√
3
PR-box (hQ2,2 (T8 pPR ) = 2, and ⟨T8 pPR , −pPR ⟩ = 2 on N S 2,2 ), and NPA1 (≥ 2 ). (b) Exact 2 × 2
block upper bound on hQ2,2 (T8 qAMP (α)) across the tilted-CHSH boundary ∂Q2,2 , highlighting the
√
pure-Z strictness certificate at α = 6/ 41 (c = 35 , s = 45 , bound ≈ 0.9683 < 1).

Table 1: Six exact-Q pulling-triangulated degree-1 oriented (d − 1)-manifold certificates verified by
scripts/verify_zero_float.py (zero floats; all pass Bareiss positive-determinant, zero-bad-ridge,
facet-containment, and generic prime ray-cast degree-1 checks).
Polytope

d

Verts

Facets

Simplices

L2,1
N S ◦2,1
L2,2
N S ◦2,2
N S 2,2
L◦2,2

5
5
8
8
8
8

8
8
16
16
24
24

8
8
24
24
16
16

16
16
248
248
344
416

Exact Volume Vold

Role in Proof

64/15
16/15
2048/315
32/315
2176/315
34/315

Thm. 1.1(b), 1.2(a) (n = 1 primal)
Thm. 1.1(b) (n = 1 polar)
Thm. 1.2(b) (n = 2 local primal)
Thm. 1.1(a), 1.2(b) (n = 2 NS polar)
Thm. 1.2(b) (n = 2 NS primal)
Thm. 1.1(a), 1.2(b) (n = 2 local polar)

Table 2: Honest Scope Boundary Table detailing exact verification tiers across all claims.
Claim / Component

Verification Tier

Exact Scope and Boundary

T8 , T5 Hadamard duality &
all-n ≥ 3 rigidity (Thm. 1.1)
All-n N S 2,n volumes & 8D
PR-box corners (Thm. 1.2)

Analytical + Lean
+ Exact Q
Analytical + Lean
+ Exact Q

Strict 8D quantum polar
sub-duality T8 (Q2,2 ) ⊊ Q◦2,2
(Thm. 1.3)

Analytical + Lean
+ Exact Q

Sharp separation from N S 2,2 ,
NPA1 , NPA1 ∩ N S 2,2
(Thm. 1.4)

Analytical + Lean
+ Exact Q

Exact values of Vol8 (Q2,2 ),
Vol8 (Q◦2,2 ), and M0 (Q2,2 )
Exact global maxNPA1 = 23
and maxNPA1 ∩N S 2,2

Open problem

Unconditional exact bijections on all 16/8/8 vertices
(thm09 to thm14) and C01; rigidity proved for all n ≥ 3.
Exact fiber integral (n = 1 . . . 6) in C02 + SymPy; 6
exact-Q manifolds in R5 and R8 (C05); Mahler
equality and simplex bound in thm15, thm16.
Complete 4-line Frobenius-Schmidt proof (relying on
Masanes [5] for extreme points); core identities in
thm01 to thm04; pure-Z strictness in thm05 to thm08;
Mahler sandwich in thm17.
Pure-Q exact witnesses in C06, C07, thm18 to thm20
(all 31 minors of Γqtri , strict Sylvester PD of
Γqnpa , Γpnpa ); TLM and tilted-CHSH checks in pytest
(test_18).
Remain open; only the unconditional sandwich
17
16
M0 (L2,2 ) < M0 (Q2,2 ) < 16
M0 (L2,2 ) is proved here.
17
Exact rational witnesses prove ≥ 32 and ≥ 68607
; exact
62500
upper optimality over NPA1 ∩ N S 2,2 is numerical only.

Lower bounds
proved

9


that decouples positivity from two-qubit realizability (such as NPA1 ∩ N S 2,2 ∩ TLM ∩ tilted-CHSH)
immediately violates T8 (K) ⊆ K ◦ .
Two compelling open questions remain: (1) determine whether M0 (Q2,2 ) exceeds or falls below
16 17
M0 (L2,2 ) inside [ 17
, 16 ]M0 (L2,2 ), and compute Vol8 (Q2,2 ) and Vol8 (Q◦2,2 ); (2) characterize the maximal self-dual or sub-dual operator family connecting multipartite (N, 2, 2) full-marginal Bell bodies
to their polar duals.

A

Exact Certificates, Witnesses, and Reproduction

A.1

Exact All-n No-Signaling Volumes (n = 1 . . . 6)

From Theorem 1.2(a), verified independently by pure-Q polynomial integration (C02) and symbolic
integration in SymPy (test_09):
64
,
15
383008768
Vol14 (N S 2,4 ) =
,
14189175

2176
,
315
109969408
Vol17 (N S 2,5 ) =
,
1879605

Vol5 (N S 2,1 ) =

A.2

Vol8 (N S 2,2 ) =

19456
,
1485
1082547503104
Vol20 (N S 2,6 ) =
.
8249586345
Vol11 (N S 2,3 ) =

Explicit Rational Moment Matrices for NPA1 and NPA1 ∩ N S 2,2

The rank-2 equilateral-triangle witness qtri ∈ NPA1 \ N S 2,2 (C06, thm19) has exact moment matrix


1

 1
 2

Γqtri =  12

 1

− 21

1
2

1
1
1
2
1
2

1
2

1
1
1
2
1
2

1
1
2
1
2

1
− 21

− 21



1 
2 
1 
⪰ 0,
2 
1

−2

ptri = (−1, −1, 1, −1, −1, 1, −1, 1) ∈ L2,2 ,

1

achieving ⟨T8 qtri , ptri ⟩ = 32 . The strictly positive-definite, strictly no-signaling pair (qnpa , pnpa ) ∈
99
693
NPA1 ∩ N S 2,2 (C07, thm20) has moment parameters (xq , yq ) = ( 1000
, 0) and (xp , yp ) = (0, 2500
), with
−4
−4
exact determinants det Γqnpa ≈ 4.2348 × 10 > 0 and det Γpnpa ≈ 1.5813 × 10 > 0, minimum
149
68607
positivity slack 5000
> 0, and exact pairing ⟨T8 qnpa , pnpa ⟩ = 62500
.

A.3

Reproduction Commands and Cryptographic Fingerprints
python3 scripts/verify_zero_float.py
pytest -v -W error tests/test_suite.py
cd lean && lake clean && lake build --wfail && lake env lean AuditAxioms.lean
&& lake env leanchecker --fresh HadamardSubDuality8D

Key SHA-256 digests:
• data/exact_c34_certs.json:
412b46c514f41f00e87162bedae618ddbbfb0557a2d19c7b8ae8267e2699e167

• certs/MANIFEST.json:
bc16e77b6d6b8b1ffdfe13efd89eb1648a0a5ed989f47a7dbb22e15d124ba5b9

• lean/HadamardSubDuality8D.lean:
15b151de55ab446a44c97adb02e90cba5d5e797e2c3d66f3434b5338b8ef0fe8

10


References
[1] J. F. Clauser, M. A. Horne, A. Shimony, and R. A. Holt, “Proposed experiment to test local
hidden-variable theories,” Physical Review Letters, vol. 23, pp. 880 to 884, 1969.
[2] B. S. Cirel’son, “Quantum generalizations of Bell’s inequality,” Letters in Mathematical Physics, vol. 4,
pp. 93 to 100, 1980.
[3] B. S. Tsirel’son, “Quantum analogues of the Bell inequalities: The case of two spatially separated
domains,” Journal of Soviet Mathematics, vol. 36, pp. 557 to 570, 1987.
[4] S. Popescu and D. Rohrlich, “Quantum nonlocality as an axiom,” Foundations of Physics, vol. 24,
pp. 379 to 385, 1994.
[5] Ll. Masanes, “Extremal quantum correlations for N parties with two dichotomic observables per site,”
arXiv:quant-ph/0512100, 2005.
[6] M. Navascués, S. Pironio, and A. Acín, “A convergent hierarchy of semidefinite programs characterizing
the set of quantum correlations,” New Journal of Physics, vol. 10, 073013, 2008.
[7] A. Acín, S. Massar, and S. Pironio, “Randomness versus nonlocality and entanglement,” Physical
Review Letters, vol. 108, 100402, 2012.
[8] T. P. Le, C. Meroni, B. Sturmfels, R. F. Werner, and T. Ziegler, “Quantum correlations in the minimal
scenario,” Quantum, vol. 7, 947, 2023.
[9] K. Mahler, “Ein Übertragungsprinzip für konvexe Körper,” Časopis pro pěstování matematiky a fysiky,
vol. 68, pp. 93 to 102, 1939.
[10] J. Bourgain and V. D. Milman, “New volume ratio properties for convex symmetric bodies in Rn ,”
Inventiones Mathematicae, vol. 88, pp. 319 to 340, 1987.
[11] E. H. Bareiss, “Sylvester’s identity and multistep integer-preserving Gaussian elimination,”
Mathematics of Computation, vol. 22, no. 103, pp. 565 to 578, 1968.
[12] C. W. Lee and F. Santos, “Subdivisions and triangulations of polytopes,” in Handbook of Discrete and
Computational Geometry, 3rd ed., CRC Press, pp. 415 to 447, 2017.

11

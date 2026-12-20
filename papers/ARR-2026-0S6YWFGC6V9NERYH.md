# Circulant Slices of the Copositive, Completely Positive and Cut Cones: an Explicit Two-Gram Certificate along the Hildebrand Curve, the Exact Boundary of CP_5^{circ}, and When Circulant CUT Equals PSD cap MET

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0S6YWFGC6V9NERYH/](https://airr.science/papers/ARR-2026-0S6YWFGC6V9NERYH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0S6YWFGC6V9NERYH/ARR-2026-0S6YWFGC6V9NERYH-v1.pdf](https://airr.science/papers/ARR-2026-0S6YWFGC6V9NERYH/ARR-2026-0S6YWFGC6V9NERYH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0S6YWFGC6V9NERYH` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif7c9v2
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260s6ywfgc6v9neryh.v1](https://n2t.net/ark:/77985/a1arr20260s6ywfgc6v9neryh.v1)

## How to Cite

> Lluis Eriksson (2026). Circulant Slices of the Copositive, Completely Positive and Cut Cones: an Explicit Two-Gram Certificate along the Hildebrand Curve, the Exact Boundary of CP_5^{circ}, and When Circulant CUT Equals PSD cap MET. AIRR.SCIENCE, ARR-2026-0S6YWFGC6V9NERYH (v1). https://airr.science/papers/ARR-2026-0S6YWFGC6V9NERYH/

```bibtex
@article{arr_2026_0s6ywfgc6v9neryh,
  author  = {Lluis Eriksson},
  title   = {{Circulant Slices of the Copositive, Completely Positive and Cut Cones: an Explicit Two-Gram Certificate along the Hildebrand Curve, the Exact Boundary of CP_5^{circ}, and When Circulant CUT Equals PSD cap MET}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0S6YWFGC6V9NERYH (v1)},
  url     = {https://airr.science/papers/ARR-2026-0S6YWFGC6V9NERYH/},
}
```

## Abstract

We study unit-diagonal symmetric circulant matrices C_n(1,x_1,,x_m), m= n/2, and three questions about the slices of classical matrix cones in the lag coordinates x. (i) Along the one-parameter curve C_5(1,u,2u^2-1), u, which consists of the circulant members of Hildebrand's family T() of exceptional extreme copositive matrices, we give an explicit Parrilo level-1 certificate whose Gram matrices have rank two and are written in closed form, together with a cubic remainder with the factored coefficient 2(1-u)(2u+3)(4u^2+2u-1). Membership of these matrices in Parrilo's cone _5^(1) is not new: it follows from the theorem of Dickinson, D\"ur, Gijben and Hildebrand that every 5 5 copositive matrix with unit diagonal lies in _5^(1); what we add is the explicit identity. (ii) We determine the circulant completely positive body _5^ by a self-contained argument, obtaining (_5^)= 54+ 28 2(7- 5)33, and the dual body _5^, which exceeds _5^ by two parabolic regions of total area 2- 5 56 inside [-1,1]^2. (iii) For the circulant cut polytope _n^, the circulant metric polytope _n^ and the circulant PSD simplex _n^+, we prove that _n^ = _n^+ _n^ holds if and only if n \3,4,6\; for n=3,4 this is the classical equality =, while for n=6 the PSD constraints are needed. The proof for all n combines odd hypermetric inequalities, three explicit rational witnesses and a lifting lemma along divisors of n. All vertex and facet lists used in the proofs are printed in the appendices; a zero-float Python verifier, floating-point cross-checks and a Mathlib-free Lean~4 development check the finite and algebraic steps, and their exact scope is stated in Section~ sec:verify.

## Full Text

AIRR.SCIENCE · ARR-2026-0S6YWFGC6V9NERYH v1 [Mathematics] 19 Dec 2026

Circulant Slices of the Copositive, Completely Positive
and Cut Cones: an Explicit Two-Gram Certificate
along the Hildebrand Curve, the Exact Boundary of
CP circ
5 , and When Circulant CUT Equals PSD ∩ MET
Lluis Eriksson
editor@airr.science

December 2026

Abstract
We study unit-diagonal symmetric circulant matrices Cn (1, x1 , . . . , xm ), m = ⌊n/2⌋, and
three questions about the slices of classical matrix cones in the lag coordinates x. (i) Along the
one-parameter curve C5 (1, u, 2u2 −1), u ∈ [−1, −ϕ/2], which consists of the circulant members of
Hildebrand’s family T (ψ) of exceptional extreme copositive matrices, we give an explicit Parrilo
level-1 certificate whose Gram matrices have rank two and are written in closed form, together
with a cubic remainder with the factored coefficient 2(1 − u)(2u + 3)(4u2 + 2u − 1). Membership
(1)
of these matrices in Parrilo’s cone K5 is not new: it follows from the theorem of Dickinson, Dür,
(1)
Gijben and Hildebrand that every 5 × 5 copositive matrix with unit diagonal lies in K5 ; what
we add is the explicit identity. (ii) We determine the circulant completely
positive
body CP circ
5
√
√
√
√
2(7− 5)
5
2
by a self-contained argument, obtaining Area(CP circ
,
and
the
dual
5 ) = 4 + 8 arcsin
33
√
circ
body COP circ
by two parabolic regions of total area 2 − 5 6 5 inside
5 , which exceeds SPN 5
circ
[−1, 1]2 . (iii) For the circulant cut polytope CUTcirc
n , the circulant metric polytope METn
circ
circ
+
+
and the circulant PSD simplex Cn , we prove that CUTn = Cn ∩ METn holds if and only if
n ∈ {3, 4, 6}; for n = 3, 4 this is the classical equality CUT = MET, while for n = 6 the PSD
constraints are needed. The proof for all n combines odd hypermetric inequalities, three explicit
rational witnesses and a lifting lemma along divisors of n. All vertex and facet lists used in the
proofs are printed in the appendices; a zero-float Python verifier, floating-point cross-checks
and a Mathlib-free Lean 4 development check the finite and algebraic steps, and their exact
scope is stated in Section 6.

1

Introduction

For n ≥ 3 and m := ⌊n/2⌋, a unit-diagonal real symmetric circulant matrix is determined by its
lags: (Cn (1, x))ij = xdn (i,j) with dn (i, j) = min(|i − j|, n − |i − j|) and x0 := 1. Every cone of
symmetric matrices that is invariant under simultaneous cyclic permutation of rows and columns
meets this affine slice Rm in a convex body that is often small enough to be described completely.
This paper treats three such bodies.
The 5 × 5 copositive and completely positive cones. By Maxfield and Minc [16], Diananda
[6] and Hall and Newman [11], CP n = DN N n and COP n = SPN n for n ≤ 4, while the Horn
(r)
matrix H5 = C5 (1, −1, 1) shows SPN 5 ⊊ COP 5 . Parrilo [18] introduced the cones Kn and
(1)
certified H5 ∈ K5 . Hildebrand [12] described all extreme rays of COP 5 ; the exceptional ones
P
beyond the Horn orbit are the matrices T (ψ), ψ ∈ R5>0 , ψi < π. Dickinson, Dür, Gijben and
Hildebrand [7] proved that every 5 × 5 copositive matrix with diagonal entries in {0, 1} belongs
(1)
(1)
to K5 , and that every matrix in COP 5 can be diagonally scaled into K5 . Laurent and Vargas
1


[14, 15] and Schweighofer and Vargas [19] studied exactness of Parrilo’s hierarchy and of related
sum-of-squares hierarchies on COP 5 , including the Horn and T (ψ) matrices and their scalings. For
general background see [2, 20, 4].
The circulant matrices in Hildebrand’s family are exactly T (ψ, . . . , ψ) = C5 (1, u, 2u2 − 1) with
u = − cos
ψ, ψ ∈ [0, π/5] (we include the Horn endpoint ψ = 0), that is u ∈ [−1, −ϕ/2] with
√
(1)
1+ 5
ϕ = 2 . By [7] they lie in K5 . Our first result (Theorem 3.1) is an explicit certificate of
this membership, valid as a polynomial identity in u; we are not aware of it in closed form in
the literature, but we stress that the membership statement itself is a special case of [7]. Our
second result (Theorem 4.1) uses the certificate to determine CP circ
and COP circ
exactly, with a
5
5
closed-form area.
Cut and metric polytopes. The cut polytope CUTn = conv{yy ⊤ : y ∈ {±1}n } (in correlation
form), its metric relaxation METn and the elliptope are classical [5, 13]; CUTn = METn exactly
for n ≤ 4. In the circulant slice the PSD condition becomes linear, and we ask when CUTcirc
n =
circ
+
Cn ∩ METn . Theorem 5.1 answers this for every n: exactly when n ∈ {3, 4, 6}.
What is not claimed. Several facts used below are classical and are recalled with references, not
claimed: the eigenvalue description of circulants and the simplex structure of Cn+ (Proposition 2.4),
the averaging argument (Lemma 2.3), and the validity of odd hypermetric inequalities (Lemma 5.2).
Remark 2.5 lists further elementary circulant facts that are known or folklore.
Conventions. All volumes and areas are Lebesgue measure in the lag coordinates x =
(x1 , . . . , xm ) ∈ Rm , not in the Frobenius metric on matrices.

2

Preliminaries

Definition 2.1 (Circulant slices). For a cone K of symmetric n × n matrices write Kcirc := {x ∈
circ
circ
circ
+
m
Rm : Cn (1, x) ∈ K}. We use Cn+ := PSDcirc
and SPN circ
n , CP n , DN N n = Cn ∩ R≥0 , COP n
n ,
n×n
where SPN n = PSDn + R≥0 (symmetric nonnegative part). For n = 5 we write the lags as (x, y)
on the primal side and (u, w) on the dual side.
Definition 2.2 (Circulant cut and metric polytopes). For y ∈ {±1}n let rj (y) := n1 i∈Zn yi yi+j ,
j = 1, . . . , m, and CUTcirc
:= conv{r(y) : y ∈ {±1}n } ⊂ Rm . Let METcirc
be the set of x ∈ Rm
n
n
1
such that dij := 2 (1 − xdn (i,j) ) is a semimetric on Zn satisfying the perimeter inequalities, that is,
for all pairwise distinct i, j, k ∈ Zn with lags p = dn (i, j), q = dn (i, k), r = dn (j, k):
P

xq + xr − xp ≤ 1,

xp + xr − xq ≤ 1,

xp + xq − xr ≤ 1,

−(xp + xq + xr ) ≤ 1.

(1)

These are the inequalities dij ≤ dik + djk (three rotations) and dij + dik + djk ≤ 2 of the metric
polytope [5], restricted to the circulant slice.
Since Cn (1, r(y)) = n1 k∈Zn (σ k y)(σ k y)⊤ for the cyclic shift σ, every r(y) lies in Cn+ ∩ METcirc
n ,
+ ∩ METcirc ⊆ METcirc .
so CUTcirc
⊆
C
n
n
n
n
P

Lemma 2.3 (Averaging; standard). Let K be a convex cone of symmetric matrices invariant
under X 7→ P XP ⊤ for cyclic permutation matrices P . Then K ∩ {circulants} is the image of K
P
under the averaging map X 7→ n1 k P k XP −k . Consequently CUTcirc
= CUTn ∩ {circulants} in
n
lag coordinates, and for a circulant M : M ∈ COP n if and only if ⟨M, X⟩ ≥ 0 for all circulant
X ∈ CP n .
Proof. Averaging fixes circulants and maps K into itself. For the last claim, ⟨M, X⟩ = ⟨M, X̄⟩ for
the average X̄ of X, and COP n = CP ∗n .

2


Proposition 2.4 (Circulant PSD simplex; classical). The eigenvalues of Cn (1, x) are λk (x) =
P
2πjk
1+ m
j=1 wn (j) xj cos n , k = 0, . . . , m, where wn (j) = 1 if 2j = n and wn (j) = 2 otherwise. Hence
2πml
Cn+ = {x : λk (x) ≥ 0, k = 0, . . . , m} is an m-simplex with vertices v (l) = (cos 2πl
n , . . . , cos n ),
l = 0, . . . , m.
Proof. The DFT diagonalizes circulants [9]; λk = λn−k gives the stated list. Cn (1, v (l) ) is the
normalized projection onto the real span of the Fourier modes ±l, so λk (v (l) ) = 0 for k ̸= l and
λl (v (l) ) > 0. The m + 1 affine functions λk are affinely independent, so their nonnegativity set is a
simplex with these vertices. (This is the finite version of the Carathéodory-Toeplitz description of
positive definite sequences [10].)
Remark 2.5 (Elementary circulant facts, not claimed as new). The following facts are elementary
or known; we record them for orientation and do not claim them. (a) Vol(Cn+ ) and the volume
product of Cn+ follow from Proposition 2.4 and the standard formula for the polar of a simplex.
(b) For circulants, scaled diagonal dominance coincides with diagonal dominance, because the
comparison matrix Cn (1, −|x|) has smallest eigenvalue λ0 (use [3]). (c) On the cycle ray In +tA(Cn ),
complete positivity holds if and only if t ≤ 12 for n ≥ 4; this follows from the triangle-free criteria of
Berman and Hershkowitz [1] and Drew, Johnson and Loewy [8], while Jn − (1 + t)A(Cn ) ∈ COP n
if and only if t ≤ 1 is a direct consequence of the Motzkin-Straus theorem [17].

3

An explicit two-Gram certificate along the circulant Hildebrand
curve
(1)

Recall [18] that M ∈ Kn if ( i zi2 ) i,j Mij zi2 zj2 is a sum of squares of polynomials. With yi = zi2 ,
P
P
P
it suffices to write ( i yi ) y ⊤ M y = i yi y ⊤ Pi y + i<j<k cijk yi yj yk with Pi ⪰ 0 and cijk ≥ 0, since
then each term is a sum of squares in z.
P

P

Theorem 3.1 (Two-Gram certificate). Let u ∈ R, w := 2u2 − 1, e := (1, u, w, w, u)⊤ , o :=
(0, 1, 2u, −2u, −1)⊤ , P0 := ee⊤ + (1 − u2 ) oo⊤ , and let Pk be P0 with indices shifted cyclically by k.
Then, for all y ∈ R5 (indices modulo 5),
4
X
i=0


⊤

yi y C5 (1, u, w) y =

4
X

⊤

yk y Pk y + c(u)

4
X

(2)

yi yi+1 yi+3 ,

i=0

k=0

where c(u) := 2(1 − u)(2u + 3)(4u2 + 2u − 1) and
2

y ⊤ Pk y = yk + u(yk+1 + yk−1 ) + w(yk+2 + yk−2 )

2

+ (1 − u2 ) yk+1 − yk−1 + 2u(yk+2 − yk−2 ) .
(1)

For u ∈ [−1, −ϕ/2] one has 1−u2 ≥ 0 and c(u) ≥ 0, so (2) certifies C5 (1, u, 2u2 −1) ∈ K5 ⊆ COP 5 .
Moreover:
(a) at u = −1 (Horn matrix) P0 = ee⊤ has rank one and c = 4, which is Parrilo’s identity for H5 ;
1
(b) at u = −ϕ/2 the cubic coefficient vanishes and (u, w) = (− ϕ2 , 2ϕ
) is the vertex v (2) of C5+ ;

(c) ker P0 contains (1, −2u, 1, 0, 0), (1, 0, 0, 1, −2u) and (−2u, 1, 0, 0, 1); every cyclic shift of z (0) =
(1, −2u, 1, 0, 0) is a zero of the quadratic form of C5 (1, u, w);
(d) for u ∈ [−1, −ϕ/2), C5 (1, u, 2u2 − 1) is not PSD, since (u, 2u2 − 1) ∈
/ C5+ .
Proof. Identity (2) is a polynomial identity in Z[u, y0 , . . . , y4 ] of degree 5 in u and 3 in y; it can be
checked by expanding both sides, and it is checked symbolically (certificate C01) and in Lean as
a polynomial identity (Appendix B). We explain how it was found, since this explains its shape.
Every shift of z (0) is a zero: z (0)⊤ C5 (1, u, w)z (0) = 2 + 4u2 − 8u2 + 2w = 0. For a certificate of the
above form, the term y0 y ⊤ P0 y must vanish at every nonnegative zero with y0 > 0, which forces P0
3


to annihilate the three zeros listed in (c) whose support contains 0; they span a 3-dimensional space
whose orthogonal complement is spanned by e and o. The ansatz P0 = ee⊤ + β oo⊤ reproduces
all quadratic-times-linear monomial orbits of the left-hand side for β = 1 − u2 , and the only
P
remaining orbit is i yi yi+1 yi+3 , with coefficient c(u). For the signs on [−1, −ϕ/2]: 1 − u ≥ 0,
2u + 3 ≥ 1, and the roots of 4u2 + 2u − 1 are −ϕ/2 and 1/(2ϕ), so 4u2 + 2u − 1 ≥ 0 for u ≤ −ϕ/2.
2
2
1
Parts (a) and (b) are substitutions (4 · ϕ4 − ϕ − 1 = 0 and 2 · ϕ4 − 1 = ϕ−1
2 = 2ϕ ). For (d),
ϕ
4π
1
u
Proposition 2.4 with cos 2π
5 = 2ϕ and cos 5 = − 2 gives λ1 (u, w) = 1 + ϕ − ϕw, and on the curve

λ1 (u, 2u2 − 1) = 2ϕ(1 − u)(u + ϕ2 ), which is negative for u ∈ [−1, − ϕ2 ).
Remark 3.2 (Position relative to the literature). The matrices C5 (1, u, 2u2 − 1), u ∈ [−1, −ϕ/2],
(1)
have unit diagonal and are copositive [12], so their membership in K5 already follows from [7].
Theorem 3.1 adds an explicit closed form valid uniformly in u: the Gram matrices have rank two,
their kernels are forced by the zeros of the form, and the single cubic remainder carries the factor
4u2 + 2u − 1 that vanishes exactly where the curve enters C5+ . The identity holds for every real u.
1
Both coefficients 1 − u2 and c(u) are nonnegative exactly for u ∈ [−1, − ϕ2 ] ∪ [ 2ϕ
, 1]; on the second
interval the matrices are already in SPN 5 (Theorem 4.1(c): u ≥ 0, w ≥ − ϕ2 and u + 2u2 − 1 ≥ − 12
there), and for u < −1 the matrix is not copositive (test vector (1, 1, 0, 0, 0) gives 2 + 2u < 0).

4

The exact bodies CP circ
and COP circ
5
5
√

√

5 7− 5
2
Theorem 4.1. Let (x∗ , y∗ ) := ( 1+3
11 , 22 ) and let K5 ⊂ [0, 1] be the compact region whose
boundary in the wedge {0 ≤ y ≤ x} consists of

(i) the segment from (0, 0) to ( 21 , 0);
(ii) the segment of the line 1 − 2x + 2y = 0 from ( 12 , 0) to ( 23 , 16 );
(iii) the arc E3 = {x = 2 y(1 − 2y)} from ( 32 , 16 ) to (x∗ , y∗ );
p

(iv) the segment of the line λ2 = 1 − ϕx + ϕ−1 y = 0 from (x∗ , y∗ ) to (1, 1),
together with the mirror image of (i) to (iv) under x ↔ y.
(a) CP circ
= K5 .
5
−1 =
(b) Area(DN N circ
5 )=ϕ

√

5−1
and
2

√

√
√
√
5
2
2(7 − 5) h 5953629 5953630 i
+
arcsin
∈
, 107 ,
107
8 √
√4
√33
√
5−2
2
2(7 − 5) h 226710 226711 i
circ
Area(DN N circ
\
CP
)
=
−
arcsin
∈ 107 , 107 .
5
5
4
8
33
Area(CP circ
5 )=

(3)

(c) With the pairing 15 ⟨C5 (1, u, w), C5 (1, x, y)⟩ = 1 + 2ux + 2wy,
SPN circ
= C5+ + R2≥0 = {(u, w) : u ≥ − ϕ2 , w ≥ − ϕ2 , u + w ≥ − 12 },
5
′
COP circ
= SPN circ
5
5 ∪F ∪F ,

where F = {(u, w) : −1 ≤ u ≤ − ϕ2 , w ≥ 2u2 − 1} and F ′ is its mirror image. In particular
√

circ
2 = 2 − 5 5.
Area (COP circ
5 \ SPN 5 ) ∩ [−1, 1]
6


5
⊤ over cyclic shifts,
Proof. (a), inclusion K5 ⊆ CP circ
5 . For v ∈ R≥0 \ {0}, the average of vv
P
P
circ
2
normalized to unit diagonal, is the point
(Lemma 2.3). The
i vi vi+1 ,
i vi vi+2 /∥v∥ ∈ CP 5
√ √
√
1
vectors (1,
0,
0,
0,
0),
(1,
1,
0,
0,
0),
(1,
1,
1,
1,
1)
give
(0,
0),
(
,
0),
(1,
1),
and
(
y,
1 − 2y, y, 0, 0)
2
p
gives (2 y(1 − 2y), y) ∈ E3 . Applying the permutation i 7→ 2i of Z5 , which swaps the two lags,
gives the mirror points. Since CP circ
is convex and K5 is the convex hull of these points, K5 ⊆ CP circ
5
5 .

4


(a), inclusion CP circ
⊆ K5 . Since the boundary of K5 is a closed convex curve made of the
5
pieces (i) to (iv) and their mirror images, K5 is the intersection of the half-planes bounded by
the lines carrying the segments and by the tangent lines of the arcs. Each of these is x ≥ 0,
y ≥ 0, or of the form 1 + 2ux + 2wy ≥ 0 with C5 (1, u, w) ∈ COP 5 , and by Lemma 2.3 each is
valid on CP circ
5 . Indeed: along (i), the line is y = 0. Along (ii), the line 1 − 2x + 2y = 0 is the
Horn inequality (u, w) = (−1, 1), and H5 ∈ COP 5 ; tangency with E3 at ( 23 , 16 ) is the identity

4 ( 12 + y)2 − 4y(1 − 2y) = (6y − 1)2 . Along (iv), the line is λ2 ≥ 0, i.e. (u, w) = v (2) ∈ C5+ ⊆ COP 5 ;
it is tangent to E3 at (x∗ , y∗ ) (certificate C02). Along (iii), for u ∈ [−1, − ϕ2 ] eliminating x between
1 + 2ux + 2(2u2 − 1)y = 0 and x2 = 4y(1 − 2y) gives
1 + 2(2u2 − 1)y

2

2

− 16u2 y(1 − 2y) = 1 − 2(2u2 + 1)y ,

(4)

so the line touches E3 exactly at yu = 2(2u12 +1) , xu = 2 yu (1 − 2yu ). As u runs over [−1, − ϕ2 ],
p

yu runs over [ 16 , y∗ ] (y−1 = 16 , y−ϕ/2 = ϕ21+2 = y∗ ), so these lines are all tangent lines of the arc
(iii), and they are valid on CP circ
by Theorem 3.1. The mirror pieces are handled by the mirror
5
symmetry.
(b). DN N circ
is the quadrilateral with vertices (0, 0), (ϕ−1 , 0), (1, 1), (0, ϕ−1 ), of area ϕ−1 . By
5
R
R 1/6
R
1
symmetry Area(K5 ) = 2 01 (xright (y)−y) dy = 2(I1 +I2 +I3 ) with I1 = 0 12 dy = 12
, I3 = y1∗ (ϕ−1 +
√

y∗
5−10
ϕ−2 y − y) dy = 25 242
and I2 = 1/6
(2 y(1 − 2y) − y) dy. With t = 4y − 1, an antiderivative of
q
√
√
p

1
2 y(1 − 2y) is F (y) = 8√2 t 1 − t2 + arcsin t . At y = 16 : t1 = − 13 , 1 − t21 = 2 3 2 ; at y = y∗ :
√
√
√ q
1
√

y∗2 − 36
t2 1−t22 −t1 1−t21
3−2 5
2
√
t2 = 11 , 1 − t2 = 2 x∗ . Multiplying the algebraic part 2 I1 +
−
+ I3
2
8 2
by 8712 gives
√
√
√
√ 
√
1452 + 18(3 − 2 5)(1 + 3 5) + 484 + 242 − 18(7 − 5)2 + 72(25 5 − 10) = 2178 5,

R

p

√
√
√
2(7− 5)
5
2
2
√
.
The
angular
part
is
(arcsin
t
−
arcsin
t
)
=
arcsin
,
2
1
4
8
33
q
q 8 2
√
√
√
√
√

5)
because sin(arcsin t2 − arcsin t1 ) = t2 1 − t21 − t1 1 − t22 = 332 2(3 − 2 5) + (1 + 3 5) = 2(7−
33
π
π π
and both arcsines lie in (− 2 , 0), so their difference lies in (− 2 , 2 ). The rational enclosures follow
√
√
< 5 < 2236067978
from 2236067977
, the analogous bounds for 2, and the arcsine series with a
109
109

so the algebraic part equals

√

geometric tail bound (certificate C02).
(c). SPN circ
5 : if C5 (1, u, w) = P + N with P ⪰ 0, N ≥ 0, averaging (Lemma 2.3) makes P, N
circulant; P has diagonal s ∈ [0, 1] and lags s p with p ∈ C5+ , and sp ∈ C5+ since 0 ∈ C5+ . Hence
1
1
SPN circ
= C5+ + R2≥0 ; its description follows from the vertices (1, 1), ( 2ϕ
, − ϕ2 ), (− ϕ2 , 2ϕ
) of C5+ and
5
ϕ
1
1
2ϕ − 2 = − 2 .

For COP circ
5 , the inclusion “⊇” holds since SPN 5 ⊆ COP 5 and, for (u, w) ∈ F ,
2
C5 (1, u, w) = C5 (1, u, 2u − 1) + C5 (0, 0, w − 2u2 + 1) is copositive by Theorem 3.1. Conversely
1
1
let (u, w) ∈ COP circ
5 . By (a) and Lemma 2.3, 1 + 2ux + 2wy ≥ 0 on K5 . The points ( 2 , 0), (0, 2 )
ϕ
give u, w ≥ −1, and (1, 1) gives u + w ≥ − 12 . If u, w ≥ − ϕ2 , then (u, w) ∈ SPN circ
5 . If u < − 2 ,
ϕ
then u ∈ [−1, − 2 ) and the point (xu , yu ) ∈ K5 of (4) satisfies 1 + 2uxu + 2(2u2 − 1)yu = 0, hence
0 ≤ 1 + 2uxu + 2wyu = 2yu (w − 2u2 + 1) and (u, w) ∈ F ; the case w < − ϕ2 is symmetric. Finally
1
F ∩ F ′ = ∅ because 2u2 − 1 ≥ 2ϕ
> − ϕ2 on F , and F ∩ SPN circ
has measure zero, so the excess
5
R −ϕ/2

area in [−1, 1]2 is 2 −1

5

−ϕ/2

1 − (2u2 − 1) du = 2 2u − 32 u3 −1


√

= 2 − 565.

When does circulant CUT equal PSD ∩ MET?

circ
+
Theorem 5.1. Let n ≥ 3. Then CUTcirc
if and only if n ∈ {3, 4, 6}. Moreover
n = Cn ∩ METn
circ
circ
CUTn = METn if and only if n ∈ {3, 4}, and for n = 6 one has CUTcirc
= C6+ ∩ METcirc
⊊
6
6
circ
MET6 .

The proof uses three ingredients.
5


circ
(a) Primal 5 × 5 circulant circ
5 ⊊ 5

1.0

circ
5

circ
(b) Conic polar dual circ
5 ⊊ 5

Horn H5 = (−1, 1)

0.75
0.50

Dual lag-2 entry w

Lag-2 correlation y

1.00

Missing gap  ∖  ( ≈ 0.02267)
circ
(Area = ϕ −1)
5
circ
(Area = √45 + √82 arcsin √ 2 (733− √ 5 ) )
5
Horn facet 1 − 2x + 2y = 0
circ
5

0.8
0.6
0.4

0.00

−0.25

−0.75

Golden tangency

−1.00

0.0
0.0

0.2

0.4

0.6

0.8

Lag-1 correlation x

−

v (2) = ( ϕ2 , 21ϕ )

−0.50

Horn tangency ( 23 , 16 )

0.2

0.25

2
circ
5 ∩ [−1, 1]

PSD simplex 5+
Hildebrand-Horn fins (Area 2 − 5√65 )

−1.00 −0.75 −0.50 −0.25 0.00 0.25 0.50 0.75 1.00

1.0

Dual lag-1 entry u

Figure 1: (a) CP circ
⊊ DN N circ
in lag coordinates, with the Horn segment, the arc E3 and the
5
5
tangency points of Theorem 4.1. (b) SPN circ
⊊ COP circ
in [−1, 1]2 ; the shaded regions are F and
5
5
F ′.
Lemma 5.2 (Odd hypermetric inequalities; [5]). If b ∈ Zn has odd coordinate sum, then
b⊤ Cn (1, x) b ≥ 1 for every x ∈ CUTcirc
n .
Proof. For y ∈ {±1}n , b · y ≡
is odd, so (b · y)2 ≥ 1. Since Cn (1, r(y)) =
i bi (mod 2) P
1 P
1
k
k
⊤
⊤
k 2
k (σ y)(σ y) , we get b Cn (1, r(y)) b = n
k (b · σ y) ≥ 1, and the inequality is linear
n
in x. (The parity step is formalized in Lean as hypermetric_parity.)
P

circ
Lemma 5.3 (Witnesses). Each of the following points lies in (Cn+ ∩ METcirc
n ) \ CUTn .
1
(a) n = p odd, p ≥ 5: x = − p−1
(1, . . . , 1). Hypermetric vector b = (1, . . . , 1), b⊤ Cp (1, x) b = 0.
√ 5 13 √ 5
2, 9 , 9 + 2, 9 ); b =
(b) n = 8: w8 = (− 12 , 0, 12 , − 94 ). Eigenvalues (λ0 , . . . , λ4 ) = ( 59 , 13
9 −
7
⊤
(1, 1, 1, 0, 0, −1, −1, 0), b C8 (1, w8 ) b = 9 .
√

√

(c) n = 12: w12 = ( 59 , 19 , − 31 , − 31 , 19 , 19 ). Eigenvalues (λ0 , . . . , λ6 ) = ( 43 , 43 + 4 9 3 , 83 , 0, 0, 34 − 4 9 3 , 0);
b = (1, −1, 0, 0, 0, 0, 0, −1, 1, 0, −1, 0), b⊤ C12 (1, w12 ) b = 19 .
p
(d) (Lifting.) If p | n, p ≥ 3, and x′ ∈ (Cp+ ∩ METcirc
p ) violates the hypermetric inequality of b ∈ Z
(odd sum), then x̃j := x′dp (j mod p, 0) (with x′0 = 1), j = 1, . . . , ⌊n/2⌋, lies in Cn+ ∩ METcirc
and
n

violates the hypermetric inequality of b̃ = (b, 0, . . . , 0) ∈ Zn .
Proof. In each of (a) to (c), non-membership in CUTcirc
follows from Lemma 5.2, since b has odd
n
sum and the displayed value is < 1.
p
1
1
(a) Cp (1, x) = p−1
I − p−1
J ⪰ 0. In (1) every triangle row equals − p−1
≤ 1 and every perimeter
3
1
⊤
row equals p−1 ≤ 1 because p ≥ 4. Finally b Cp (1, x)b = p + p(p − 1) · (− p−1
) = 0.
2

(b) The eigenvalues follow from Proposition 2.4 and are nonnegative because 13
> 2. Member92
circ
circ
ship in MET8 is checked against the 12 facets of MET8 listed in Appendix A. The value 79 is a
direct computation.
√
(c) The eigenvalues are nonnegative since 4 9 3 < 34 . For METcirc
12 : the coordinates satisfy
− 31 ≤ xj ≤ 59 , so every perimeter row is ≤ 1. A triangle row xq + xr − xp can exceed 1 only
if xq = xr = 59 , i.e. q = r = 1; but a triangle with two sides of lag 1 has third lag p = 2, and
2 · 59 − 19 = 1. All other triangle rows are at most 59 + 91 + 13 = 1.
(d) Let π : Zn → Zp be reduction mod p. Since dn (i, j) ≡ ±(i − j) (mod p), we have
Cn (1, x̃)ij = Cp (1, x′ )π(i)π(j) , i.e. Cn (1, x̃) = Π⊤ Cp (1, x′ )Π for the 0/1 matrix Π of π; hence it is
PSD. The semimetric d˜ij = d′π(i)π(j) is a pullback of a semimetric; for triples whose images are
6


distinct, (1) is inherited; if two images coincide, the inequalities reduce to 0 ≤ 2d′ and 2d′ ≤ 2, which
hold because −1 ≤ x′j ≤ 1 on METcirc
(add two triangle rows or a triangle and a perimeter row).
p
⊤
⊤
′
Finally b̃ Cn (1, x̃)b̃ = b Cp (1, x ) b < 1, because the indices 0, . . . , p − 1 have distinct images.
Proposition 5.4 (The case n = 6). In lag coordinates (x1 , x2 , x3 ), λ0 = 1 + 2x1 + 2x2 + x3 ,
λ1 = 1 + x1 − x2 − x3 , λ2 = 1 − x1 − x2 + x3 , λ3 = 1 − 2x1 + 2x2 − x3 . The 64 sign vectors give 8
cut points, of which the following 6 are the vertices of CUTcirc
6 :
(1, 1, 1)
y = (+, +, +, +, +, +) (−1, 1, −1) y = (+, −, +, −, +, −)
1
1
1
( 3 , − 3 , − 3 ) y = (+, +, +, +, −, −) ( 31 , − 13 , −1) y = (+, +, +, −, −, −)
(− 31 , − 31 , 13 ) y = (+, +, −, +, −, −) (− 31 , − 13 , 1) y = (+, +, −, +, +, −)
and CUTcirc
= H6 , where H6 is defined by the two PSD inequalities λ0 ≥ 0, λ3 ≥ 0 and the five
6
rows of (1) (for n = 6)
2x1 − x2 ≤ 1,

−2x1 − x2 ≤ 1,

−x1 + x2 + x3 ≤ 1,

x1 + x2 − x3 ≤ 1,

−3x2 ≤ 1.

Proof. (1) Each of the seven inequalities holds at all 64 cut points (for the metric rows and λ0 , λ3
this is automatic; the explicit check is part of C05 and of the Lean theorem cut6_certificate).
Hence CUTcirc
⊆ H6 . (2) H6 is bounded: with a0 , . . . , a6 the normals in the order (−2, −2, −1),
6
(−2, −1, 0), (−1, 1, 1), (0, −3, 0), (1, 1, −1), (2, −2, 1), (2, −1, 0) (each row written as a · x ≤ 1), one
has a0 + 2a2 + 2a4 + a5 = 0 and det(a0 , a2 , a4 ) = 6 ̸= 0, so ai · d ≤ 0 for all i forces d = 0. (3) Every
vertex of the bounded
polyhedron H6 is the unique solution of three of its inequalities taken with

equality. Of the 73 = 35 triples, 3 are singular, 14 give points violating another inequality, and 18
give one of the six listed points (the full list is in C05 and is rechecked by cut6_certificate). Thus
circ
H6 = conv(vertices of H6 ) ⊆ conv{listed points} ⊆ CUTcirc
= H6 ,
6 . Together with (1), CUT6
+
+
circ
circ
circ
and since each inequality of H6 is valid on C6 ∩ MET6 , also C6 ∩ MET6 ⊆ CUT6 .
Lemma 5.5 (Covering). If n ≥ 3 and n ∈
/ {3, 4, 6}, then n has an odd divisor p ≥ 5, or 8 | n, or
n = 12.
Proof. If n has no odd divisor ≥ 5 then n = 2a 3b with b ≤ 1 (else 9 | n). If a ≥ 3 then 8 | n;
otherwise n ∈ {1, 2, 4, 3, 6, 12}.
Proof of Theorem 5.1. For n ∈
/ {3, 4, 6}, n ≥ 3, Lemma 5.5 gives a divisor p ∈ {p odd ≥ 5}∪{8, 12},
circ
and Lemma 5.3(a) to (c), lifted by (d) when p < n, gives a point of (Cn+ ∩METcirc
n )\CUTn . For n =
circ
circ
3, 4, CUTn = METn [5], hence CUTcirc
= METcirc
=
n = METn by Lemma 2.3 (explicitly: CUT3
3
circ
circ
1
[− 3 , 1] and CUT4 = MET4 = conv{(−1, 1), (0, −1), (1, 1)}), and the PSD intersection is
sandwiched. For n = 6 use Proposition 5.4; the point (− 13 , − 31 , − 13 ) ∈ METcirc
has λ0 = − 23 , so
6
+
circ
circ
circ
circ
C6 ∩ MET6 =
̸ MET6 . Finally, CUTn ̸= METn for every n ≥ 5, by the first part for n ̸= 6
and by the last sentence for n = 6.
Remark 5.6 (Volumes). Table 1 lists exact data for n ≤ 8; the vertex and facet lists are in
Appendix A. CUTcirc
and METcirc
are rational polytopes and their volumes are exact rationals,
n
n
computed by an exact triangulation and cross-checked in floating point. Cn+ ∩ METcirc
is a rational
n
polytope for n = 5 (only λ0 ≥ 0 cuts METcirc
,
because
λ
,
λ
≥
0
at
the
four
vertices
of METcirc
1 2
5
5 )
and for n = 6 (all λk are rational), but for n = 7, 8 facets with irrational normals, e.g. λ1 ≥ 0, are
active; we do not compute these volumes. They lie strictly between the neighbouring entries of
the table because a strict inclusion of full-dimensional convex bodies forces a strict inequality of
volumes.

7


Table 1: Exact data in lag coordinates (m = ⌊n/2⌋). “#V /#F ” are numbers of vertices and facets.
Vertex and facet lists: Appendix A; certificate C04.
circ
+
circ
n m cut pts CUTcirc
n : #V /#F , Vol METn : #V /#F , Vol Vol(Cn ∩ METn )

3
4
5
6
7
8

1
2
2
3
3
4

2
4
4
8
9
18

2/2, 43
3/3, 2
24
3/3, 25
112
6/7, 81
8/10, 32
49
14/11, 56

2/2, 34
3/3, 2
4/4, 16
15
6/7, 128
81
8/9, 32
35
9/12, 11
9

4
3

2
41
40
112
81

not computed
not computed

0.75

CUTcirc
(Area = 24/25)
5

5+ ∩ METcirc
(Area = 41/40)
5

0.50
0.25
0.00

−0.25
−0.50
−0.75

Pentagonal facet x1 + x2 ≥ − 25

Base order p ∣ n of the witness (0 = collapse)

Lag-2 correlation x2

(Area = 16/15)

1.00

yes (= MET)
yes (= MET)
no
yes
no
no

+
circ
(b) CUTcirc
n = n ∩ METn iff n ∈ {3, 4, 6}

(a) n = 5: lag coordinates (x1, x2)
METcirc
5

collapse?

35
30

collapse (n ∈ {3, 4, 6})
witness lifted from odd p ≥ 5 (Lemma 5.3(a))
witness lifted from w8 (Lemma 5.3(b))
witness lifted from w12 (Lemma 5.3(c))

25
20
15
10

−0.75 −0.50 −0.25 0.00 0.25 0.50 0.75 1.00

5
0
5

Lag-1 correlation x1

10

15

20

Circulant order n

25

30

35

41
16
Figure 2: (a) n = 5: CUTcirc
⊊ C5+ ∩ METcirc
⊊ METcirc
(exact areas 24
5
5
5
25 < 40 < 15 ). (b)
Theorem 5.1 for 3 ≤ n ≤ 36: the divisor p of n from which the non-collapse witness of Lemma 5.3
is lifted; stars mark the three collapse orders.

6

Verification: what is checked, and how

Every proof above is meant to be checkable by hand from the data printed in this paper. Software
was used to find and to double-check the identities and the finite data. We state precisely what
each component checks.
1. Exact verifier (scripts/verify_zero_float.py, scripts/exact_polytope.py). Uses only
sympy and Python’s fractions; a self-audit with the ast module confirms that the two files
contain no float literal, no float/evalf/N call and no import of a numerical module. It writes
seven JSON certificates: C01 (identity (2) by symbolic expansion, kernel of P0 , endpoint
√ values,
√
λ1 on the curve), C02 (tangencies, (4), the area computation of Theorem 4.1(b) in Q( 2, 5),
rational enclosures), C03 (part (c)), C04 (exact facet enumeration of CUTcirc
by testing all
n
m-subsets of cut points, exact vertex enumeration of METcirc
by
testing
all
m-subsets of
n
rows, exact volumes by a pulling triangulation, n ≤ 8), C05 (all data of Proposition 5.4),
C06 (Lemma 5.3(a) for 5 ≤ p ≤ 41, the witnesses (b), (c), and the lifted witnesses for every
5 ≤ n ≤ 40, n ̸= 6, each checked against all rows (1), for positive semidefiniteness by exact
symmetric Gaussian elimination, and for the hypermetric value; Lemma 5.5 checked for
n ≤ 104 ), and a summary C07.
2. Floating-point cross-checks (tests/test_adversarial.py, 33 tests under pytest -W
error). Independent re-implementations with NumPy and SciPy: random evaluations of (2),
sampling of copositivity on the curve, quadrature of the areas, random completely positive
matrices against the boundary of K5 , the dual description of COP circ
by sampling, ConvexHull
5
volumes for n = 5 to 8, linear programs showing that the witnesses lie outside the convex hull
8


of the cut points (including n = 12), and negative controls (parameter outside [−1, −ϕ/2];
even-sum b; no violated facet of CUTcirc
over C6+ ∩ METcirc
6
6 ).
3. Lean 4 (lean/, Lean 4.36.0 core only, no Mathlib; lake build --wfail, no sorry,
no native_decide; #print axioms reports only subsets of propext, Classical.choice,
Quot.sound). Without Mathlib there are no real numbers, matrices, eigenvalues, integrals or
arcsin in the development, and nothing analytic or geometric is formalized. What is formalized
is exactly the following, with the statements printed verbatim in Appendix B: identity (2) as
a polynomial identity over Z (homogenized in an extra variable q, via a verified polynomial
normalizer); its nonnegativity at integer points with u/q ∈ [−1, −ϕ/2] (which covers rational
parameters and rational y ≥ 0, not
√ the real statement); the zero vector and identity (4); four
identities in a hand-built ring Z[ 5] that are the algebraic steps of Theorem 4.1(b),(c) after
clearing denominators (the integration and the arcsine step are not formalized); the parity
lemma behind Lemma 5.2 for all n; and kernel evaluations of the finite data of Proposition 5.4
and of the witnesses (metric rows and hypermetric values; not positive semidefiniteness).
Availability. The scripts, certificates and Lean sources form the supplementary bundle of this
submission; their SHA-256 digests are listed in Appendix C. The replay commands are:
• python scripts/verify_zero_float.py
• pytest -v -W error tests/test_adversarial.py
• cd lean; lake build --wfail

References
[1] A. Berman and D. Hershkowitz, Combinatorial results on completely positive matrices, Linear
Algebra Appl. 95 (1987), 111 to 125.
[2] A. Berman and N. Shaked-Monderer, Completely Positive Matrices, World Scientific, River
Edge, NJ, 2003.
[3] E. G. Boman, D. Chen, O. Parekh and S. Toledo, On factor width and symmetric H-matrices,
Linear Algebra Appl. 405 (2005), 239 to 248.
[4] I. M. Bomze, W. Schachinger and G. Uchida, Think co(mpletely) positive! Matrix properties,
examples and a clustered bibliography on copositive optimization, J. Global Optim. 52 (2012),
423 to 445.
[5] M. M. Deza and M. Laurent, Geometry of Cuts and Metrics, Algorithms and Combinatorics 15,
Springer, Berlin, 1997.
[6] P. H. Diananda, On non-negative forms in real variables some or all of which are non-negative,
Proc. Cambridge Philos. Soc. 58 (1962), 17 to 25.
[7] P. J. C. Dickinson, M. Dür, L. Gijben and R. Hildebrand, Scaling relationship between the
copositive cone and Parrilo’s first level approximation, Optim. Lett. 7 (2013), 1669 to 1679.
[8] J. H. Drew, C. R. Johnson and R. Loewy, Completely positive matrices associated with
M-matrices, Linear Multilinear Algebra 37 (1994), 303 to 310.
[9] R. M. Gray, Toeplitz and circulant matrices: a review, Found. Trends Commun. Inf. Theory 2
(2006), 155 to 239.
[10] U. Grenander and G. Szegő, Toeplitz Forms and Their Applications, University of California
Press, Berkeley, 1958.
9


[11] M. Hall, Jr. and M. Newman, Copositive and completely positive quadratic forms, Proc.
Cambridge Philos. Soc. 59 (1963), 329 to 339.
[12] R. Hildebrand, The extreme rays of the 5 × 5 copositive cone, Linear Algebra Appl. 437 (2012),
1538 to 1547.
[13] M. Laurent and S. Poljak, On a positive semidefinite relaxation of the cut polytope, Linear
Algebra Appl. 223/224 (1995), 439 to 461.
[14] M. Laurent and L. F. Vargas, On the exactness of sum-of-squares approximations for the cone
of 5 × 5 copositive matrices, Linear Algebra Appl. 651 (2022), 26 to 50.
[15] M. Laurent and L. F. Vargas, Exactness of Parrilo’s conic approximations for copositive
matrices and associated low order bounds for the stability number of a graph, Math. Oper. Res.
48 (2023), 1017 to 1043.
[16] J. E. Maxfield and H. Minc, On the matrix equation X ′ X = A, Proc. Edinburgh Math. Soc.
(2) 13 (1962), 125 to 129.
[17] T. S. Motzkin and E. G. Straus, Maxima for graphs and a new proof of a theorem of Turán,
Canad. J. Math. 17 (1965), 533 to 540.
[18] P. A. Parrilo, Structured Semidefinite Programs and Semialgebraic Geometry Methods in
Robustness and Optimization, Ph.D. thesis, California Institute of Technology, 2000.
[19] M. Schweighofer and L. F. Vargas, Sum-of-squares certificates for copositivity via test states,
SIAM J. Appl. Algebra Geom. 8 (2024), 797 to 820.
[20] N. Shaked-Monderer and A. Berman, Copositive and Completely Positive Matrices, World
Scientific, Hackensack, NJ, 2021.

A

Vertex and facet lists for 5 ≤ n ≤ 8

All inequalities are in lag coordinates. The metric facets are among the rows (1) (each with
right-hand side 1). This appendix is generated from certificate C04.
circ
24
16
n = 5 (m = 2). 4 distinct cut points; Vol(CUTcirc
5 ) = 25 , Vol(MET5 ) = 15 (6 distinct metric rows, 4

facets).
Vertices of CUTcirc
(3): (− 35 , 15 ), ( 15 , − 35 ), (1, 1).
5
circ
Facets of CUT5 (3): −5x1 − 5x2 ≤ 2, −x1 + 2x2 ≤ 1, 2x1 − x2 ≤ 1.
Vertices of METcirc
(4): (− 35 , 15 ), (− 13 , − 13 ), ( 15 , − 53 ), (1, 1).
5
Facets of METcirc
(4): −2x1 − x2 ≤ 1, −x1 − 2x2 ≤ 1, −x1 + 2x2 ≤ 1, 2x1 − x2 ≤ 1.
5
Vertices of C5+ ∩ METcirc
= METcirc
∩ {λ0 ≥ 0}: (− 53 , 51 ), (− 12 , 0), (0, − 21 ), ( 15 , − 35 ), (1, 1); area 41
5
5
40 .

circ
112
128
n = 6 (m = 3). 8 distinct cut points; Vol(CUTcirc
6 ) = 81 , Vol(MET6 ) = 81 (8 distinct metric rows, 7

facets).
Vertices of CUTcirc
(6): (−1, 1, −1), (− 13 , − 31 , 13 ), (− 13 , − 31 , 1), ( 31 , − 13 , −1), ( 13 , − 31 , − 13 ), (1, 1, 1).
6
Facets of CUTcirc
(7): −2x1 − 2x2 − x3 ≤ 1, −2x1 − x2 ≤ 1, −x1 + x2 + x3 ≤ 1, −3x2 ≤ 1,
6
x1 + x2 − x3 ≤ 1, 2x1 − 2x2 + x3 ≤ 1, 2x1 − x2 ≤ 1.
Vertices of METcirc
(6): (−1, 1, −1), (− 31 , − 13 , − 13 ), (− 31 , − 13 , 1), ( 31 , − 13 , −1), ( 31 , − 13 , 13 ), (1, 1, 1).
6
circ
Facets of MET6 (7): −2x1 − x2 ≤ 1, −x1 − x2 − x3 ≤ 1, −x1 + x2 + x3 ≤ 1, −3x2 ≤ 1, x1 − x2 + x3 ≤ 1,
x1 + x2 − x3 ≤ 1, 2x1 − x2 ≤ 1.

10


circ
32
32
n = 7 (m = 3). 9 distinct cut points; Vol(CUTcirc
7 ) = 49 , Vol(MET7 ) = 35 (13 distinct metric rows, 9

facets).
Vertices of CUTcirc
(8): (− 57 , 37 , − 17 ), (− 17 , − 57 , 37 ), (− 71 , − 17 , − 17 ), (− 71 , − 17 , 37 ), (− 71 , 37 , − 17 ), ( 37 , − 17 , − 75 ),
7
3
1
1
( 7 , − 7 , − 7 ), (1, 1, 1).
Facets of CUTcirc
(10): −7x1 − 7x2 − 7x3 ≤ 3, −7x1 + 7x3 ≤ 4, −3x1 + x2 + 4x3 ≤ 2, −x1 + 2x3 ≤ 1,
7
2x2 − x3 ≤ 1, 7x2 − 7x3 ≤ 4, x1 + 4x2 − 3x3 ≤ 2, 2x1 − x2 ≤ 1, 4x1 − 3x2 + x3 ≤ 2, 7x1 − 7x2 ≤ 4.
Vertices of METcirc
(8): (− 75 , 37 , − 17 ), (− 35 , 15 , 15 ), (− 31 , − 13 , − 13 ), (− 71 , − 57 , 37 ), ( 51 , − 35 , 15 ), ( 15 , 15 , − 53 ),
7
1
5
3
( 7 , − 7 , − 7 ), (1, 1, 1).
Facets of METcirc
(9): −2x1 − x2 ≤ 1, −x1 − 2x3 ≤ 1, −x1 + 2x3 ≤ 1, −x1 + x2 + x3 ≤ 1, −2x2 − x3 ≤ 1,
7
2x2 − x3 ≤ 1, x1 − x2 + x3 ≤ 1, x1 + x2 − x3 ≤ 1, 2x1 − x2 ≤ 1.

circ
5
11
n = 8 (m = 4). 18 distinct cut points; Vol(CUTcirc
8 ) = 6 , Vol(MET8 ) = 9 (16 distinct metric rows, 12

facets).
Vertices of CUTcirc
(14): (−1, 1, −1, 1), (− 12 , 0, 0, 0), (− 21 , 0, 12 , −1), (− 21 , 0, 21 , − 12 ), (0, −1, 0, 1), (0, − 12 , 0, 0),
8
1
(0, 0, − 2 , 0), (0, 0, 0, 1), (0, 0, 12 , 0), (0, 12 , 0, 0), ( 12 , 0, − 12 , −1), ( 21 , 0, − 12 , − 12 ), ( 12 , 0, 0, 0), (1, 1, 1, 1).
Facets of CUTcirc
(11): −3x1 + 3x3 + 2x4 ≤ 2, −2x1 − 2x2 − 2x3 − x4 ≤ 1, −2x1 − x2 ≤ 1,
8
−x1 + x2 + x3 ≤ 1, −x2 − 2x3 ≤ 1, −x2 + 2x3 ≤ 1, 2x2 − x4 ≤ 1, x1 + x2 − x3 ≤ 1,
2x1 − 2x2 + 2x3 − x4 ≤ 1, 2x1 − x2 ≤ 1, 3x1 − 3x3 + 2x4 ≤ 2.
(9): (−1, 1, −1, 1), (− 21 , 0, 21 , −1), (− 12 , 0, 21 , 0), (− 13 , − 13 , − 13 , − 13 ), (0, −1, 0, 1),
Vertices of METcirc
8
1 1
1
1
1
( 3 , − 3 , 3 , − 3 ), ( 2 , 0, − 12 , −1), ( 12 , 0, − 12 , 0), (1, 1, 1, 1).
Facets of METcirc
(12): −2x1 − x2 ≤ 1, −x1 − x3 − x4 ≤ 1, −x1 + x3 + x4 ≤ 1, −x1 + x2 + x3 ≤ 1,
8
−2x2 − x4 ≤ 1, −x2 − 2x3 ≤ 1, −x2 + 2x3 ≤ 1, 2x2 − x4 ≤ 1, x1 − x3 + x4 ≤ 1, x1 + x3 − x4 ≤ 1,
x1 + x2 − x3 ≤ 1, 2x1 − x2 ≤ 1.

B

Lean statements

The statements below are copied verbatim from the Lean sources by a script in the bundle
(scripts/). The only change is the ASCII transcription of Unicode symbols (≤ as <=, ∀ as forall,
∧ as /\, ∨ as \/, ∈ as in). Proofs are omitted (:= √...). yAt, isum5, shiftFin5 index and sum
over Z5 ; ZSqrt 5 is the ring of pairs ⟨a, b⟩ = a + b 5; inMetScaled n D X states a · X ≤ D for
every row a of (1) generated from all triples of Zn ; quadScaled n D X b is D · b⊤ Cn (1, X/D) b.
theorem hildebrand_horn_two_square_parrilo_identity (u q y0 y1 y2 y3 y4 : Int) :
let y := yAt y0 y1 y2 y3 y4
let w := 2 * u * u - q * q
q * q * (isum5 y) *
(q * q * isum5 (fun i => y i * y i)
+ 2 * (u * q) * isum5 (fun i => y i * y (shiftFin5 i 1))
+ 2 * w * isum5 (fun i => y i * y (shiftFin5 i 2)))
= isum5 (fun i =>
let lin := q * q * y i
+ u * q * (y (shiftFin5 i 1) + y (shiftFin5 i 4))
+ w * (y (shiftFin5 i 2) + y (shiftFin5 i 3))
y i * (lin * lin))
+ (q * q - u * u) * isum5 (fun i =>
let lin := q * (y (shiftFin5 i 1) - y (shiftFin5 i 4))
+ 2 * u * (y (shiftFin5 i 2) - y (shiftFin5 i 3))
y i * (lin * lin))
+ 2 * (q - u) * (2 * u + 3 * q) * (4 * u * u + 2 * u * q - q * q)
* isum5 (fun i => y i * (y (shiftFin5 i 1) * y (shiftFin5 i 3))) := ...
theorem hh_form_nonneg_integer_points (u q y0 y1 y2 y3 y4 : Int)
(hlo : -q <= u) (hu0 : u <= 0) (hgold : 0 <= 4 * u * u + 2 * u * q - q * q)
(hy0 : 0 <= y0) (hy1 : 0 <= y1) (hy2 : 0 <= y2) (hy3 : 0 <= y3) (hy4 : 0 <= y4) :
let y := yAt y0 y1 y2 y3 y4
let w := 2 * u * u - q * q
0 <= q * q * (isum5 y) *
(q * q * isum5 (fun i => y i * y i)
+ 2 * (u * q) * isum5 (fun i => y i * y (shiftFin5 i 1))
+ 2 * w * isum5 (fun i => y i * y (shiftFin5 i 2))) := ...
theorem hildebrand_zero_vector_annihilation (u q : Int) :
q * q * (q * q + (-2 * u) * (-2 * u) + q * q)
+ 2 * (u * q) * (q * (-2 * u) + (-2 * u) * q)
+ 2 * (2 * u * u - q * q) * (q * q) = 0 := ...

11


theorem cp5_envelope_perfect_square (u y : Int) :
(1 + 2 * (2 * u * u - 1) * y) * (1 + 2 * (2 * u * u - 1) * y)
- 16 * u * u * y * (1 - 2 * y)
= (1 - 2 * (2 * u * u + 1) * y) * (1 - 2 * (2 * u * u + 1) * y) := ...
theorem cp5_area_algebraic_terms_sum :
let term_i1 : ZSqrt 5 := ofInt 5 1452
let term_t2s2 : ZSqrt 5 := smul 18 (mul (<|3, -2|> : ZSqrt 5) (<|1, 3|> : ZSqrt 5))
let term_t1s1 : ZSqrt 5 := ofInt 5 484
let term_tri : ZSqrt 5 := sub (ofInt 5 242) (smul 18 (pow (<|7, -1|> : ZSqrt 5) 2))
let term_i3 : ZSqrt 5 := smul 72 (<|-10, 25|> : ZSqrt 5)
add (add (add (add term_i1 term_t2s2) term_t1s1) term_tri) term_i3 = (<|0, 2178|> : ZSqrt 5)
:= ...
theorem cp5_sine_numerator_identity :
let a : ZSqrt 5 := <|3, -2|>
let b : ZSqrt 5 := <|1, 3|>
add (smul 2 a) b = (<|7, -1|> : ZSqrt 5) := ...
theorem cop5_excess_antiderivative_value :
let p : ZSqrt 5 := <|1, 1|>
add (add (smul (-96) p) (smul 2 (pow p 3))) (ofInt 5 256) = (<|192, -80|> : ZSqrt 5) := ...
theorem golden_point_on_ellipse_and_dnn_line :
let x22 : ZSqrt 5 := <|2, 6|>
let y22 : ZSqrt 5 := <|7, -1|>
let phi2 : ZSqrt 5 := <|1, 1|>
let invphi2 : ZSqrt 5 := <|-1, 1|>
pow x22 2 = smul 4 (mul y22 (sub (ofInt 5 22) (smul 2 y22)))
/\ add (sub (ofInt 5 44) (mul phi2 x22)) (mul invphi2 y22) = zero 5 := ...
theorem hypermetric_parity (b y : List Int) (hy : forall t in y, t = 1 \/ t = -1)
(hlen : y.length = b.length) (hodd : lsum b % 2 = 1) :
1 <= dot b y * dot b y := ...
theorem cut6_certificate : check6 = true := ...
theorem w8_certificate :
inMetScaled 8 18 [-9, 0, 9, -8] = true /\
quadScaled 8 18 [-9, 0, 9, -8] [1, 1, 1, 0, 0, -1, -1, 0] = 14 /\
lsum [1, 1, 1, 0, 0, -1, -1, 0] % 2 = 1 := ...
theorem w12_certificate :
inMetScaled 12 9 [5, 1, -3, -3, 1, 1] = true /\
quadScaled 12 9 [5, 1, -3, -3, 1, 1] [1, -1, 0, 0, 0, 0, 0, -1, 1, 0, -1, 0] = 1 /\
lsum [1, -1, 0, 0, 0, 0, 0, -1, 1, 0, -1, 0] % 2 = 1 := ...
theorem odd_witness_certificate :
([5, 7, 9, 11].all fun p =>
inMetScaled p (p - 1 : Nat) (constList (p / 2) (-1))
&& quadScaled p (p - 1 : Nat) (constList (p / 2) (-1)) (constList p 1) == 0) = true := ...
The Boolean check6 unfolds to the following conjunction (verbatim, comment lines removed):
def check6 : Bool :=
((signVectors 6).all fun y => facets6.all fun f => decide (dot f.1 (cutScaled 6 y) <= 6 *
f.2))
&& (verts6x3.all fun v => (signVectors 6).any fun y => cutScaled 6 y == v.map (2 * .))
&& (verts6x3.all fun v => facets6.all fun f => decide (dot f.1 v <= 3 * f.2))
&& ((triples facets6).all fun (f0, f1, f2) => tripleOK f0 f1 f2)
&& (facets6.all fun f => (f.2 == 1 && (metRows 6).contains f.1) || f == lambda0Row || f ==
lambda3Row)
&& (facets6.filter fun f => (metRows 6).contains f.1).length == 5
&& ((natRange 3).all fun t =>
[-2, -2, -1].getD t 0 + 2 * [-1, 1, 1].getD t 0 + 2 * [1, 1, -1].getD t 0
+ [2, -2, 1].getD t 0 == 0)
&& (det3 [-2, -2, -1] [-1, 1, 1] [1, 1, -1] != 0)
&& inMetScaled 6 3 [-1, -1, -1] && (3 + 2 * (-1) + 2 * (-1) + (-1) == -2)

12


C

SHA-256 digests of the supplementary files

certificates/C01_two_gram_parrilo_identity.json
5bab82a0572f855cddb26500081e83f2642f6b92b46b03fefd2bd7e0ed7a7447
certificates/C02_cp5_boundary_and_area.json
b896c9e70b4f992cfb771bdb20d775a0c81e24afec8b35db7f31fbbe525ff4a5
certificates/C03_cop5_dual_and_excess.json
611d22215a7c61643f39f4b105314a1456274e5f482634d12fc5d15544e18f07
certificates/C04_cut_met_atlas_n3_to_8.json
ab0045438c5dd6fd51e2569c95a1916e898d32d5fa86ee255b194ffbb37a8051
certificates/C05_n6_collapse.json
a37cc4c7f88d0bfc493ed61ca4bdc2ffadd0eaee76e70a6dab0cab4498914ee9
certificates/C06_noncollapse_witnesses.json
628e318f684de3bb60db23ad437910e795610a1f7343123256e6c5107cec80eb
certificates/C07_summary.json
99649387b8360976eba3241872f2b790f7bd0560c7088daf5ad084416e498ef5
certificates/MANIFEST.json
b147c6ea855683e615aaa28078767de6d897cd37ed59a16442dfbe9a8700618e
lean/EqPuzzleF7C9.lean
d82ebd410151df59f316031fba76f7a7b4e8045289e739e7daf4915646b4f507
lean/EqPuzzleF7C9/AuditAxioms.lean
d2dc32a2d1e6f3330a572fa2105124e79f687c03c14a11da7200663d8e028de7
lean/EqPuzzleF7C9/CutMet.lean
e2988a9df6c4c8b9d8b517119c3375574646faebba7af5668ea32364f7b85ca8
lean/EqPuzzleF7C9/HildebrandHornSOS.lean
8926b61c3914a28a71ccc9ee9a7b290381ee81a1a91b38914eff19267e14285e
lean/EqPuzzleF7C9/PolyReflect.lean
d71e3d7803db3e22fc7212db3a1201a4cda4754d4c1a107e36bcd9fb6b6d57a7
lean/EqPuzzleF7C9/ZSqrt.lean
a5a8109498bfd78338976a8071f683b076b7520023692758dc4982082a0ff667
lean/lake-manifest.json
27d6512c53f93a6ed9f309823ab2e17d094635f393dbb894e9887a8de90b7c09
lean/lakefile.toml
2d43077f034e8805a3d5707414b8eaa290eb23ab7af9c7fb397158fafebe2fd2
lean/lean-toolchain
582a63f8f9c5128067b688778c1051cf1464c3ca9d57b9325025c051c29b774a
scripts/exact_polytope.py
e980e102315bd3e9fadfa631b98e3bf3683d28aab9f37f64f1de01dee3866eca
scripts/extract_lean_and_hashes.py
d3ee5fbcdf19d9f4cc3ace175cdfddb98a1b892119ea2657f6eda28659eb1e70
scripts/generate_figures.py
0fc5e13145c2bcbeef5ca0ea9d306fada4c93dea737235a763461f69e998c022
scripts/verify_zero_float.py
f9c22d75d071bab9fd0f40da6d93077cae1c5193bb15185ee87ccbb28a068660
tests/test_adversarial.py
50f22c4b0e77ffdf7855af98ef52ede28591bff063b18fe95debffb885187e64

13

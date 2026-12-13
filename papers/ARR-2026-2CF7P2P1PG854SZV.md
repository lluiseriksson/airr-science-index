# Exact Blundon-Gerretsen-Pedoe, Brahmagupta-Bretschneider-Parameshvara, and Cayley-Menger Metric Simplex Geometry: Fundamental R-r-s Cubic Discriminant Envelopes, Two-Triangle Neuberg-Pedoe SOS Factorizations, Cyclic-Quadrilateral Area & Circumradius Deficits, Tartaglia-Euler Disphenoid and Orthocentric Tetrahedron Laws, and All-N Gram-Cayley-Menger Distance-Matrix Deficits

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2CF7P2P1PG854SZV/](https://airr.science/papers/ARR-2026-2CF7P2P1PG854SZV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2CF7P2P1PG854SZV/ARR-2026-2CF7P2P1PG854SZV-v1.pdf](https://airr.science/papers/ARR-2026-2CF7P2P1PG854SZV/ARR-2026-2CF7P2P1PG854SZV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2CF7P2P1PG854SZV` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Metric Geometry, Euclidean Geometry
- **Keywords:** Blundon fundamental inequality, Gerretsen inequality, Kooi inequality, Euler-Chapple inequality, Neuberg-Pedoe inequality, Weitzenbock inequality, Brahmagupta formula, Bretschneider formula, Parameshvara circumradius, Ptolemy inequality, Cayley-Menger determinant, disphenoid isoperimetric inequality
- **AIRR-RATING-1.4 Screening:** 5.97/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262cf7p2p1pg854szv.v1](https://n2t.net/ark:/77985/a1arr20262cf7p2p1pg854szv.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Blundon-Gerretsen-Pedoe, Brahmagupta-Bretschneider-Parameshvara, and Cayley-Menger Metric Simplex Geometry: Fundamental R-r-s Cubic Discriminant Envelopes, Two-Triangle Neuberg-Pedoe SOS Factorizations, Cyclic-Quadrilateral Area & Circumradius Deficits, Tartaglia-Euler Disphenoid and Orthocentric Tetrahedron Laws, and All-N Gram-Cayley-Menger Distance-Matrix Deficits. AIRR.SCIENCE, ARR-2026-2CF7P2P1PG854SZV (v1). https://airr.science/papers/ARR-2026-2CF7P2P1PG854SZV/

```bibtex
@article{arr_2026_2cf7p2p1pg854szv,
  author  = {Lluis Eriksson},
  title   = {{Exact Blundon-Gerretsen-Pedoe, Brahmagupta-Bretschneider-Parameshvara, and Cayley-Menger Metric Simplex Geometry: Fundamental R-r-s Cubic Discriminant Envelopes, Two-Triangle Neuberg-Pedoe SOS Factorizations, Cyclic-Quadrilateral Area & Circumradius Deficits, Tartaglia-Euler Disphenoid and Orthocentric Tetrahedron Laws, and All-N Gram-Cayley-Menger Distance-Matrix Deficits}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2CF7P2P1PG854SZV (v1)},
  url     = {https://airr.science/papers/ARR-2026-2CF7P2P1PG854SZV/},
}
```

## Abstract

Classical Euclidean metric inequalities for triangles, cyclic quadrilaterals, and metric simplices are traditionally established using trigonometric identities, irrational radicals, or compactness arguments that obscure their exact algebraic deficits. We develop a unified, division-free algebraic-deficit architecture across five geometric pillars and machine-check all 26 constituent theorems in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, core axioms only), backed by an AST-audited zero-float SymPy and pytest verification suite. First, in Ravi variables (x,y,z) we exhibit exact sum-of-squares (SOS) and degree-3 Schur certificates for the entire five-level R-r-s triangle envelope: Euler-Chapple (R >= 2r), Gerretsen's lower bound via Schur_3(x,y,z), Gerretsen's upper bound via a dual quadratic-plus-Schur_3(xy,yz,zx) identity, Blundon's fundamental cubic discriminant s^3((x-y)(y-z)(z-x))^2 >= 0 (equality iff isosceles), and exact cleared dominance gaps with unsquared sign certificates connecting Blundon, Kooi, and Gerretsen—including the degree-6 perfect square (r(R-2r)(4R+r))^2 separating Blundon's upper bound from Kooi's bound. Second, we prove a two-square coordinate SOS identity for the Neuberg-Pedoe two-triangle inequality (equality iff directly similar), recover the quartic Weitzenbock SOS on the equilateral slice, and establish the all-N planar Leibniz-Apollonius centroid-moment identity. Third, we derive a universal polynomial master identity showing that the Brahmagupta-over-Bretschneider area excess equals four times the squared Ptolemy deficit, prove complex planar and rational stereographic Ptolemy identities, establish a radical-free cleared Parameshvara circumradius identity bridged directly from the shoelace double-area 4*K_{2,shoelace}^2 = 64*f_1*f_2*f_3, and certify the four-variable cyclic quadrilateral isoperimetric inequality via a three-term SOS with full equality biconditional. Fourth, via explicit 4x4 and 5x5 cofactor expansions we prove the 2D Heron, 3D Tartaglia-Euler disphenoid (det(CM_3^disp) = 4*u*v*w = 288*V^2), and orthocentric tetrahedron Cayley-Menger laws, together with an exact cubic AM-GM SOS certifying the disphenoid isoperimetric theorem A_tot^6 >= 139,968*V^4 (equality iff regular). Fifth, we prove the explicit Cayley-Menger-Gram determinant bridge det(CM_n) = (-1)^(n+1)*2^n*det(G_n) for n in {1,2,3}, the all-N Schoenberg-Menger negative-type identity, an all-N circumradius-to-edge-sum bound, and an exact factorization A_tot^6 - 27*(72*V^2)^2 = 4*p^6*(p-q)^2*(p+q)^2*(16*q^2 - 7*p^2) >= 0 for the one-parameter disphenoid family (q,q,p), pinpointing the unique regular isoperimetric minimum at tau = p/q = 1 in contrast to the volume maximum at tau = 2/sqrt(3).

## Full Text

AIRR.SCIENCE · ARR-2026-2CF7P2P1PG854SZV v1 [Metric Geometry] 7 Dec 2026

Exact Blundon–Gerretsen–Pedoe,
Brahmagupta–Bretschneider–Parameśvara, and
Cayley–Menger Metric Simplex Geometry
Fundamental R–r–s Cubic Discriminant Envelopes, Two-Triangle Neuberg–Pedoe SOS
Factorizations, Cyclic-Quadrilateral Area & Circumradius Deficits, Tartaglia–Euler
Disphenoid and Orthocentric Tetrahedron Laws, and All-N Gram–Cayley–Menger
Distance-Matrix Deficits
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
Classical Euclidean metric inequalities for triangles, cyclic quadrilaterals, and metric simplices
are traditionally established using trigonometric identities, irrational radicals, or compactness
arguments that obscure their exact algebraic deficits. We develop a unified, division-free algebraicdeficit architecture across five geometric pillars and machine-check all 26 constituent theorems
in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, core axioms
only), backed by an AST-audited zero-float SymPy and pytest verification suite. First, in Ravi
variables (x, y, z) we exhibit exact sum-of-squares (SOS) and degree-3 Schur certificates for the
entire five-level R–r–s triangle envelope: Euler–Chapple (R ≥ 2r), Gerretsen’s lower bound via
Schur3 (x, y, z), Gerretsen’s upper bound via a dual quadratic-plus-Schur3 (xy, yz, zx) identity,
Blundon’s fundamental cubic discriminant s3 ((x−y)(y −z)(z −x))2 ≥ 0 (equality iff isosceles), and
exact cleared dominance gaps connecting Blundon, Kooi, and Gerretsen—including the degree-6
perfect square (r(R−2r)(4R+r))2 separating Blundon’s upper bound from Kooi’s bound. Second,
we prove a two-square coordinate SOS identity for the Neuberg–Pedoe two-triangle inequality
(equality iff directly similar), recover the quartic Weitzenböck SOS on the equilateral slice, and
establish the all-N planar Leibniz–Apollonius centroid-moment identity. Third, we derive a
universal polynomial master identity showing that the Brahmagupta-over-Bretschneider area
excess equals exactly four times the squared Ptolemy deficit, prove complex planar and rational
stereographic Ptolemy identities, establish a radical-free cleared Parameśvara circumradius identity
2
4K2,num
= 64f1 f2 f3 , and certify the four-variable cyclic quadrilateral isoperimetric inequality via
a three-term SOS. Fourth, via explicit 4 × 4 and 5 × 5 cofactor expansions we prove the 2D Heron,
3D Tartaglia–Euler disphenoid (det(CMdisp
) = 4uvw = 288V 2 ), and orthocentric tetrahedron
3
Cayley–Menger laws, together with an exact cubic AM–GM SOS certifying the disphenoid
isoperimetric theorem A6tot ≥ 139,968V 4 (equality iff regular). Fifth, we prove the explicit Cayley–
Menger–Gram determinant bridge det(CMn ) = (−1)n+1 2n det(Gn ) for n ∈ {1, 2, 3}, the all-N
Schoenberg–Menger negative-type identity, an all-N circumradius-to-edge-sum bound, and an
exact factorization A6tot − 27(72V 2 )2 = 4p6 (p − q)2 (p + q)2 (16q 2 − 7p2 ) ≥ 0 for the one-parameter
disphenoid family (q, q, p), pinpointing the unique
√ regular isoperimetric minimum at τ = p/q = 1
in contrast to the volume maximum at τ = 2/ 3.

Keywords: Blundon fundamental inequality; Gerretsen and Kooi bounds; Neuberg–Pedoe inequality; Brahmagupta–Bretschneider–Parameśvara formulas; Cayley–Menger determinants; disphenoid
isoperimetric inequality; Schoenberg negative type; Lean 4 formal verification.

1


1

Introduction

The metric geometry of Euclidean triangles, quadrilaterals, and simplices rests on a tightly interwoven
hierarchy of sharp polynomial inequalities [12, 3, 15, 9]. For a plane triangle with side lengths (a, b, c),
semiperimeter s = (a + b + c)/2, area ∆, circumradius R, and inradius r, Chapple [6] and Euler [8]
proved d2 = R(R − 2r) ≥ 0, while Gerretsen [10], Kooi [13], and Blundon [2] determined progressively
sharper quadratic, rational, and radical envelopes bounding s2 as a function of (R, r). In parallel,
Neuberg [16] and Pedoe [17] discovered a symmetric bilinear inequality coupling two arbitrary
triangles (generalizing Weitzenböck’s inequality [19]) with equality exclusively under similarity;
Brahmagupta [7], Parameśvara [11], and Bretschneider [4] characterized the area and circumradius
of cyclic and general quadrilaterals; and Cayley [5], Menger [14], Schoenberg [18], and Blumenthal
[1] unified n-simplex volumes and Euclidean embeddability through bordered distance determinants
and conditionally negative-definite quadratic forms.
Although these results span more than two centuries of literature, standard textbook proofs rely
on case-split trigonometry, square roots, or transcendental compactness arguments that conceal the
exact algebraic deficit between left- and right-hand sides. In formal theorem proving—and especially
in standalone kernel-level verification without large real-analysis libraries—eliminating divisions
and radicals in favor of explicit sum-of-squares (SOS), Schur-polynomial, and cofactor-determinant
identities achieves three simultaneous objectives:
1. Every inequality becomes a constructive exact identity whose nonnegative remainder explicitly classifies all equality cases (equilateral, isosceles, directly similar, concyclic, or regular
configurations).
2. All theorems compile in a compact, standalone, zero-Mathlib Lean 4.36.0 module (-Dwarn
ingAsError=true, zero sorry, strictly core axioms propext, Classical.choice, Quot.sound),
independently cross-checked by an AST-audited zero-float SymPy and pytest pipeline with
zero division operators (/ or /=).
3. Because every identity is an explicit polynomial equality over Z and every inequality is backed
by an explicit SOS, Schur, or positive-factor decomposition, all identities, inequalities, and
equality biconditionals hold identically over R while cleanly separating kernel-certified algebra
from classical coordinate interpretations (Section 7).
The paper is organized into five mathematical sections corresponding directly to Sections 2–6 of
lean/BlundonPedoeCayleyMengerGeometry.lean: Section 2 establishes the five-level R–r–s triangle

envelope (Theorems 1–7); Section 3 proves the Neuberg–Pedoe two-square SOS and all-N centroid
identity (Theorems 8–12); Section 4 develops the Brahmagupta–Bretschneider–Parameśvara–Ptolemy
quadrilateral framework (Theorems 13–17); Section 5 computes explicit 4×4 and 5×5 Cayley–Menger
determinants for Heron, disphenoid, and orthocentric simplices together with the exact disphenoid
isoperimetric law (Theorems 18–22); Section 6 bridges Cayley–Menger and Gram determinants,
proves Schoenberg negative type and the all-N circumradius bound, and analyzes the one-parameter
disphenoid family (q, q, p) (Theorems 23–26). Section 7 summarizes our dual verification architecture,
explicit scope boundaries, and the complete 1:1 theorem audit table (Table 1).

2

The Five-Level R–r–s Triangle Envelope

For any nondegenerate triangle with sides (a, b, c), the Ravi substitution sets
x = s − a,

y = s − b,

z = s − c,

(1)

so that a = y + z, b = z + x, c = x + y, and s = x + y + z with x, y, z > 0. By Heron’s formula
∆2 = sxyz, together with ∆ = rs and abc = 4R∆, the classical quadratic and bilinear radius
√
invariants r2 , Rr, R2 become exact rational functions of (x, y, z) (with R = abc/(4 sxyz)):
r2 =

xyz
,
s

abc
R= √
,
4 sxyz

Rr =
2

abc
,
4s

4R2 =

a2 b2 c2
.
4sxyz

(2)


Clearing positive denominators turns every classical R–r–s inequality into a homogeneous symmetric
polynomial identity in (x, y, z). We define the degree-3 Schur polynomial
Schur3 (u, v, w) := u(u − v)(u − w) + v(v − w)(v − u) + w(w − u)(w − v).

(3)

Theorem 2.1 (Euler–Chapple Ravi SOS; Lean Thm 1). (eu le r_ ch ap pl e_ ra vi _s os ) For all
integers x, y, z > 0 with a = y + z, b = z + x, c = x + y,
abc − 8xyz = x(y − z)2 + y(z − x)2 + z(x − y)2 ≥ 0,

(4)

with abc = 8xyz if and only if x = y = z. Since R/(2r) = abc/(8xyz) by (2), this certifies
Euler–Chapple’s inequality R ≥ 2r with equality exclusively for equilateral triangles.
Theorem 2.2 (Degree-3 Schur Nonnegativity; Lean Thm 2). (sc hu r_ de gr ee _t hr ee _n on ne g )
For all u, v, w ≥ 0, Schur3 (u, v, w) ≥ 0.
Proof. By complete S3 -symmetry of Schur3 (u, v, w), permute (u, v, w) into nonincreasing order
a ≥ b ≥ c ≥ 0. Then
Schur3 (a, b, c) = (a − b)2 (a + b − c) + c(a − c)(b − c) ≥ 0,
since a + b − c ≥ a ≥ 0, a − c ≥ 0, and b − c ≥ 0.
Theorem 2.3 (Gerretsen Lower & Upper Dual Schur-SOS Identities; Lean Thms 3–4). For all
x, y, z ≥ 0 with a = y + z, b = z + x, c = x + y, s = x + y + z:
1. (ge rr et se n_ lo we r_ sc hu r_ id en ti ty ) Clearing s2 − (16Rr − 5r2 ) by s gives
s3 − (4abc − 5xyz) = Schur3 (x, y, z) ≥ 0.

(5)

2. (ge rr et se n_ up pe r_ du al _s ch ur _s os ) Clearing (4R2 + 4Rr + 3r2 ) − s2 by 4sxyz gives the
exact dual Schur-SOS decomposition
a2 b2 c2 + 4abc xyz + 12x2 y 2 z 2 − 4s3 xyz = x4 (y − z)2 + y 4 (z − x)2 + z 4 (x − y)2
+ 2 Schur3 (xy, yz, zx) ≥ 0.

(6)

Gerretsen’s bounds [10] 16Rr − 5r2 ≤ s2 ≤ 4R2 + 4Rr + 3r2 are polynomial in (R, r), whereas
Blundon [2] observed that (a, b, c) are the three positive roots of the cubic t3 − 2st2 + (s2 + 4Rr +
r2 )t − 4Rrs = 0, whose nonnegative discriminant yields the sharpest possible (R, r)-envelope for s2 :
q

q

2R2 + 10Rr − r2 − 2(R − 2r) R(R − 2r) ≤ s2 ≤ 2R2 + 10Rr − r2 + 2(R − 2r) R(R − 2r). (7)
Equivalently, B(R, r, s) := −s4 + 2(2R2 + 10Rr − r2 )s2 − r(4R + r)3 ≥ 0. Clearing B by 4s2 xyz
reveals a single exact square.
Theorem 2.4 (Blundon Fundamental Cubic Discriminant Square; Lean Thm 5). (bl un do n_ fu nd
am en ta l_ di sc ri mi na nt _s qu ar e ) For all x, y, z with s = x + y + z > 0 and a = y + z, b = z + x,
c = x + y, define
B(x, y, z) := −4s6 xyz + (abc)2 s3 + 20abc s3 xyz − 8s3 x2 y 2 z 2 − 4(abc + xyz)3 .
Then identically

2

B(x, y, z) = s3 (x − y)(y − z)(z − x)

≥ 0,

with B(x, y, z) = 0 if and only if x = y, y = z, or z = x (i.e., the triangle is isosceles).

3

(8)


Between Blundon’s upper bound and Gerretsen’s upper bound lies Kooi’s [13] rational bound
2

s2 ≤ R(4R+r)
2(2R−r) . The next two theorems certify the exact algebraic dominance gaps across the full
five-level hierarchy
Glo ≤ Blo ≤ s2 ≤ Bup ≤ Kup ≤ Gup .

(9)

Theorem 2.5 (Blundon Lower vs. Gerretsen Lower; Lean Thm 6). (bl un do n_ lo we r_ be at s_ ge rr
et se n_ lo we r ) For all R, r with r > 0,
2

2(R − 2r)(R − r)

2

− 4R(R − 2r)3 = 2r(R − 2r)

≥ 0,

(10)

with strict inequality whenever R > 2r, and whenever R ≥ 2r the
p unsquared term satisfies 2(R −
2r)(R − r) ≥ 0. Since Blo − Glo = 2(R − 2r)(R − r) − 2(R − 2r) R(R − 2r), identity (10) together
with 2(R − 2r)(R − r) ≥ 0 proves Glo ≤ Blo for all R ≥ 2r > 0 (strict for R > 2r).
Theorem 2.6 (Kooi Sandwich Between Blundon Upper and Gerretsen Upper; Lean Thm 7).
(ko oi _s an dw ic h_ be tw ee n_ bl un do n_ an d_ ge rr et se n ) For all R, r satisfying R ≥ 2r > 0, we
have 2R − r > 0 and:
1. Kooi beats Gerretsen upper:
2(2R − r)(4R2 + 4Rr + 3r2 ) − R(4R + r)2 = 3r2 (R − 2r) ≥ 0.

(11)

2. Unsquared Blundon–Kooi sign certificate:
R(4R + r)2 − 2(2R − r)(2R2 + 10Rr − r2 ) = (R − 2r)(8R2 − 12Rr + r2 )
= (R − 2r) 8(R − 2r)2 + 20r(R − 2r) + 9r2 ≥ 0.
(12)


3. Blundon upper beats Kooi via a degree-6 perfect square:
2

R(4R+r)2 −2(2R−r)(2R2 +10Rr−r2 ) −16(2R−r)2 R(R−2r)3 = r(R−2r)(4R+r)

2

≥ 0.
(13)

Since 2R − r > 0 and the unsquared numerator (12) is nonnegative on R ≥ 2r > 0, taking square
roots in (13) yields Bup ≤ Kup ≤ Gup .

3

Neuberg–Pedoe Two-Triangle and All-N Centroid Geometry

Writing squared side lengths A = a2 , B = b2 , C = c2 , define the Heron quadratic form and
Neuberg–Pedoe bilinear invariant [16, 17]
Heron(A, B, C) := 2AB + 2BC + 2CA − A2 − B 2 − C 2 ,

(14)

Pedoe(A1 , B1 , C1 ; A2 , B2 , C2 ) := A1 (−A2 + B2 + C2 ) + B1 (A2 − B2 + C2 ) + C1 (A2 + B2 − C2 ).
(15)
Theorem 3.1 (Dual Heron Factorizations & Coordinate Shoelace; Lean Thms 8–9). For all integers
x, y, z, A, B, C, c, p, q:
1. (he ro n_ ra vi _f ac to ri za ti on ) Heron (y + z)2 , (z + x)2 , (x + y)2 = 16(x + y + z)xyz and
Heron(A, B, C) = uv + vw + wu, where u = B + C − A, v = C + A − B, w = A + B − C.


2. (he ro n_ co or di na te _s ho el ac e_ id en ti ty ) Placing a triangle at (0, 0), (c, 0), (p, q) gives
squared side lengths A = (p − c)2 + q 2 , B = p2 + q 2 , C = c2 , and
Heron (p − c)2 + q 2 , p2 + q 2 , c2 = 4c2 q 2 .


4

(16)


Placing two arbitrary triangles T1 , T2 in normalized base coordinates Ti = (0, 0), (ci , 0), (pi , qi )
collapses Pedoe’s [17] inequality into a two-term sum of squares.

Theorem 3.2 (Neuberg–Pedoe Two-Square Coordinate SOS; Lean Thm 10). (ne ub er g_ pe do e_ tw
o_ sq ua re _s os ) For any c1 , p1 , q1 , c2 , p2 , q2 ∈ Z, let
H := Pedoe (p1 − c1 )2 + q12 , p21 + q12 , c21 ; (p2 − c2 )2 + q22 , p22 + q22 , c22 .


Then identically
H − 4c1 q1 c2 q2 = 2(c1 p2 − c2 p1 )2 + 2(c1 q2 − c2 q1 )2 ≥ 0,

(17)

with H = 4c1 q1 c2 q2 if and only if c1 p2 = c2 p1 and c1 q2 = c2 q1 . For positively oriented nondegenerate
triangles (ci > 0, qi > 0), 4c1 q1 c2 q2 = 16∆1 ∆2 and the equality condition is exact direct similarity
(p1 /c1 , q1 /c1 ) = (p2 /c2 , q2 /c2 ).
Theorem 3.3 (Equilateral Neuberg–Pedoe Slice / Quartic Weitzenböck SOS; Lean Thm 11).
(ne ub er g_ pe do e_ sq ua re d_ si de _n on ne g ) Specializing T2 to an equilateral triangle with squared
side L2 gives, for all A, B, C, L,
Pedoe(A, B, C; L2 , L2 , L2 )2 − Heron(A, B, C) Heron(L2 , L2 , L2 )
= 2L4 (A − B)2 + (B − C)2 + (C − A)2 ≥ 0,


(18)

2 2

which for L = 1 reduces to (a2 + b2 + c2 )2 − 48∆2 = 2 (a2 − b2 )2 + (b2 − c2 )2 + (c2 − a )
√
yielding Weitzenböck’s inequality [19] a2 + b2 + c2 ≥ 4 3 ∆ with exact quartic deficit.

≥ 0,

Theorem 3.4 (All-N Planar Leibniz–Apollonius Centroid-Moment Identity; Lean Thm 12). (al
l_ N_ me di an _a po ll on iu s_ ce nt ro id _i de nt it y ) For any N ∈ N, any planar points (xi , yi )
P
PN
(1 ≤ i ≤ N ) with coordinate sums Sx = N
i=1 xi , Sy =
i=1 yi , and any reference point (P, Q),
N

N
X

(xi − P )2 + (yi − Q)2 = (N P − Sx )2 + (N Q − Sy )2 +


i=1

X

(xi − xj )2 + (yi − yj )2 , (19)


1≤i<j≤N

PN

whence N i=1 ((xi − P )2 + (yi − Q)2 ) ≥ 1≤i<j≤N ((xi − xj )2 + (yi − yj )2 ), uniquely minimized (for
N ≥ 1) at the centroid (P, Q) = (Sx /N, Sy /N ).

4

P

Brahmagupta–Bretschneider–Parameśvara–Ptolemy Geometry

For a planar quadrilateral with consecutive sides (a, b, c, d), diagonals (p, q), and semiperimeter
2
s = (a + b + c + d)/2, Brahmagupta’s formula [7] asserts 16KBrah
= (a + b + c − d)(a + b − c + d)(a −
b + c + d)(−a + b + c + d) for cyclic quadrilaterals, while Bretschneider’s general area formula [4]
reads 16K 2 = 4p2 q 2 − (b2 + d2 − a2 − c2 )2 . Their exact algebraic gap is governed solely by Ptolemy’s
defect.
Theorem 4.1 (Brahmagupta–Bretschneider–Ptolemy Master Identity; Lean Thm 13). (br ah ma gu
pt a_ br et sc hn ei de r_ pt ol em y_ ma st er _i de nt it y ) For all a, b, c, d, p, q ∈ Z,
(a+b+c−d)(a+b−c+d)(a−b+c+d)(−a+b+c+d)− 4p2 q 2 −(b2 +d2 −a2 −c2 )2 = 4 (ac+bd)2 −p2 q 2 .
(20)
2
Consequently, KBrah
≥ K 2 holds if and only if Ptolemy’s inequality pq ≤ ac + bd holds, with equality
precisely at Ptolemy equality pq = ac + bd (concyclicity).


Theorem 4.2 (Complex Planar Ptolemy Identity & Deficit; Lean Thm 14). (pt ol em y_ co mp
le x_ id en ti ty _a nd _d ef ic it ) For four planar points zk = xk + iyk (k = 1, 2, 3, 4), define
u = (z1 − z2 )(z3 − z4 ), v = (z1 − z4 )(z2 − z3 ), and w = (z1 − z3 )(z2 − z4 ) with real and imaginary
parts (ur , ui ), (vr , vi ), (wr , wi ). Then wr = ur + vr , wi = ui + vi , and
2

4(u2r + u2i )(vr2 + vi2 ) − (wr2 + wi2 ) − (u2r + u2i ) − (vr2 + vi2 )

= 4(ui vr − ur vi )2 ≥ 0.

(21)

Since |w|2 − |u|2 − |v|2 ≤ 2|u||v| follows immediately from (21), we obtain |w| ≤ |u| + |v| (Ptolemy’s
inequality), with equality whenever Im(uv̄) = ui vr − ur vi = 0 and Re(uv̄) ≥ 0.
5


Parameterizing four points on the unit circle via rational stereographic projection zk =

(1−t2k )+2itk
1+t2k

(wk = 1 + t2k ) eliminates all radicals from both Ptolemy equality and Parameśvara’s c. 1430
circumradius formula 16K 2 R2 = (ab + cd)(ac + bd)(ad + bc) [11].
Theorem 4.3 (Stereographic Unit-Circle Ptolemy & Parameśvara Identities; Lean Thms 15–16).
For all t1 , t2 , t3 , t4 ∈ Z, let wk = 1 + t2k :
1. (pt ol em y_ ra ti on al _c ir cl e_ eq ua li ty ) The chord-parameter identity (t3 − t1 )(t4 − t2 ) =
Q
(t2 −t1 )(t4 −t3 )+(t3 −t2 )(t4 −t1 ) holds, and for the cleared circle vertices xk = (1−t2k ) j̸=k wj ,
Q
yk = 2tk j̸=k wj , the cross-imaginary defect ui vr − ur vi vanishes identically.
2. (pa ra me sh va ra _c yc li c_ ci rc um ra di us _i de nt it y ) Define the cleared shoelace double-area
K2,shoelace = 2K · w1 w2 w3 w4 directly from the four unit-circle vertices zk = ((1 − t2k ), 2tk )/wk :
K2,shoelace :=

X

(1 − t2k )(2tk+1 ) − (2tk )(1 − t2k+1 ) wk+2 wk+3 ,


cyc

K2,num := −4(t1 − t3 )(t2 − t4 )(t1 t2 t3 − t1 t2 t4 + t1 t3 t4 + t1 − t2 t3 t4 − t2 + t3 − t4 ),
and for cyclically ordered parameters t1 < t2 < t3 < t4 (so chord lengths satisfy |zj − zk | =
√
√
2|tj − tk |/ wj wk , the chord-product factors satisfy ab + cd = 4f1 /(w2 w4 w1 w3 ), ac + bd =
√
√
4f2 / w1 w2 w3 w4 , and ad + bc = 4f3 /(w1 w3 w2 w4 ), and their product satisfies (ab + cd)(ac +
bd)(ad + bc) = 64f1 f2 f3 /(w1 w2 w3 w4 )2 ), set
f1 := w4 (t2 − t1 )(t3 − t2 ) + w2 (t4 − t3 )(t4 − t1 ),
f2 := (t2 − t1 )(t4 − t3 ) + (t3 − t2 )(t4 − t1 ),
f3 := w3 (t2 − t1 )(t4 − t1 ) + w1 (t3 − t2 )(t4 − t3 ).
Then identically K2,shoelace = K2,num and the cleared Parameśvara circumradius identity for
R = 1 holds:
2
4K2,shoelace
= 64f1 f2 f3 .
(22)
Theorem 4.4 (Cyclic Quadrilateral Isoperimetric 4-Variable SOS; Lean Thm 17). (cy cl ic _q ua dr
il at er al _i so pe ri me tr ic _s qu ar e_ ma x ) For all X1 , X2 , X3 , X4 ≥ 0,
(X1 + X2 + X3 + X4 )4 − 256X1 X2 X3 X4
= (X1 + X2 − X3 − X4 )2 (X1 + X2 + X3 + X4 )2 + 4(X1 + X2 )(X3 + X4 )
+ 16(X1 − X2 )2 (X3 + X4 )2 + 64X1 X2 (X3 − X4 )2 ≥ 0,


(23)

with exact biconditional equality (X1 + X2 + X3 + X4 )4 = 256X1 X2 X3 X4 if and only if X1 = X2 =
X3 = X4 (machine-checked directly in Lean Theorem 17). Setting X1 = 2(s−a), . . . , X4 = 2(s−d) ≥ 0
P
Q
Xi = 2(a + b + c + d) and Xi = 16K 2 , certifying 16K ≤ (a + b + c + d)2 with equality
gives
uniquely for the square a = b = c = d.

5

Cayley–Menger 2D/3D Determinants, Disphenoids, and Orthocentric Tetrahedra

For an n-simplex with squared pairwise edge lengths dij = ∥vi − vj ∥2 , the (n + 2) × (n + 2) Cayley–
Menger matrix [5, 14, 1] borders the distance matrix D = (dij ) by a leading zero and border ones,
satisfying det(CMn ) = (−1)n+1 2n (n!)2 Vn2 . We define exact recursive cofactor determinants det2,
det3, det4, det5 and explicit matrix constructors cm2Mat, cm3Mat directly over Z.
Theorem 5.1 (Explicit 4 × 4 Heron and 5 × 5 Tartaglia–Euler Disphenoid Determinants; Lean
Thms 18–19). For all squared edge parameters A, B, C ∈ Z:
6


1. (ca yl ey _m en ge r_ 2d _h er on _d et er mi na nt ) − det4 (cm2Mat(A, B, C)) = Heron(A, B, C) =
16∆2 .
2. (ca yl ey _m en ge r_ 3d _d is ph en oi d_ vo lu me ) For any disphenoid (isosceles tetrahedron) whose
three pairs of opposite edges have squared lengths (A, B, C),
det(cm3Mat(A, B, C, A, B, C)) = 4(B + C − A)(C + A − B)(A + B − C) = 288V 2 .
5

(24)

For any acute-face disphenoid with u = B + C − √
A > 0, v = C + A − B > 0, w = A + B − C > 0,
1
all four congruent triangular faces have area ∆ = 4 uv + vw + wu (by Theorem 3.1), so the total
surface area satisfies A2tot = (4∆)2 = uv + vw + wu while 72V 2 = uvw by (24). Coupling these
identities through an exact cubic AM–GM SOS proves the sharp 3D disphenoid isoperimetric theorem
without calculus.
Theorem 5.2 (Exact Cubic AM–GM SOS & Disphenoid Isoperimetric Law; Lean Thms 20–21).
The following exact deficit identities hold over Z:
1. (cu bi c_ am gm _e xa ct _s os _d ef ic it ) For all X, Y, Z ≥ 0,
2 (X + Y + Z)3 − 27XY Z = (X + Y + Z)


X

(X − Y )2

cyc
2

+ 6 Z(X − Y ) + X(Y − Z)2 + Y (Z − X)2 ≥ 0,


(25)

and whenever X + Y + Z > 0, equality holds if and only if X = Y = Z.
2. (di sp he no id _i so pe ri me tr ic _d ef ic it ) For all u, v, w > 0,
27(uvw)2 ≤ (uv + vw + wu)3 ,

(26)

with equality if and only if u = v = w. Substituting A2tot = uv
+ vw + wu and 72V 2 = uvw
√
yields A6tot ≥ 27 · 722 V 4 = 139,968V 4 (equivalently A3tot ≥ 216 3 V 2 ), attained uniquely by the
regular tetrahedron.
Theorem 5.3 (Orthocentric Tetrahedron 5 × 5 Cayley–Menger Law; Lean Thm 22). (or th oc en tr
ic _t et ra he dr on _c ay le y_ me ng er ) A tetrahedron is orthocentric (its four altitudes concur) if and
only if opposite squared edges share a constant sum d01 + d23 = d02 + d13 = d03 + d12 = K. For all
K, ℓ1 , ℓ2 , ℓ3 , S ∈ Z,
det cm3Mat(ℓ1 , ℓ2 , ℓ3 , K −ℓ1 , K −ℓ2 , K −ℓ3 ) = 2 4ℓ1 ℓ2 ℓ3 −K(ℓ1 +ℓ2 +ℓ3 )2 +2K 2 (ℓ1 +ℓ2 +ℓ3 )−K 3 ,


5

(27)
and specializing to the regular tetrahedron ℓ1 = ℓ2 = ℓ3 = S, K = 2S yields det5 = 4S 3 (V 2 = S 3 /72).

6

Gram–Cayley–Menger Bridge, Negative Type, and Parametric
Disphenoids

Writing v0 = 0 and Gram inner products gij = ⟨vi , vj ⟩ gives d0i = gii and dij = gii + gjj − 2gij .
Explicit cofactor expansion proves the exact bridge det(CMn ) = (−1)n+1 2n det(Gn ) across dimensions
n = 1, 2, 3.
Theorem 6.1 (Explicit Cayley–Menger–Gram Bridge (n = 1, 2, 3); Lean Thm 23). (ca yl ey _m en
ge r_ gr am _b ri dg e_ 1d _2 d_ 3d ) For all g11 , g22 , g33 , g12 , g13 , g23 ∈ Z:
det(cm1Mat(g11 )) = 2g11 ,
3

det(cm2Mat(g11 + g22 − 2g12 , g22 , g11 )) = −4 det(g11 , g12 ; g12 , g22 ),
4

2


det cm3Mat(g11 , g22 , g33 , d23 , d13 , d12 ) = 8 det(G3 ),
5

3

where dij = gii + gjj − 2gij for 1 ≤ i < j ≤ 3.
7


Theorem 6.2 (All-N Schoenberg–Menger Negative-Type Identity; Lean Thm 24). (al l_ N_ eu
cl id ea n_ di st an ce _m at ri x_ ne ga ti ve _t yp e ) For every N ∈ N, any x1 , . . . , xN ∈ Z, and any
P
zero-sum weight vector w1 , . . . , wN ∈ Z with N
i=1 wi = 0,
N X
N
X

2

X
N

wi wj (xi − xj ) = −2

i=1 j=1

2

wi x i

≤ 0.

(28)

i=1

Summing (28) over coordinates 1, . . . , d recovers Schoenberg’s [18] necessary condition that every
P
Euclidean distance matrix in Rd is conditionally negative semidefinite on the hyperplane wi = 0.
Theorem 6.3 (All-N Circumradius-to-Pairwise-Edge-Sum Bound; Lean Thm 25). (al l_ N_ si mp
le x_ ba ry ce nt ri c_ ci rc um ra di us _b ou nd ) If N planar points (xi , yi ) lie inside a closed disc of
squared radius R2 centered at (cx , cy ), i.e. (xi − cx )2 + (yi − cy )2 ≤ R2 for all 1 ≤ i ≤ N , then
X

(xi − xj )2 + (yi − yj )2 + (N cx − Sx )2 + (N cy − Sy )2 ≤ N 2 R2 .


(29)

1≤i<j≤N

Finally, we isolate the one-parameter
disphenoid family with opposite edge lengths (q, q, p)
√
and aspect ratio τ = p/q ∈ (0, 2), where u = v = p2 , w = 2q 2 − p2 > 0, √
A2tot = p2 (4q 2 − p2 ),
2 2 − τ 2 achieves its
and 72V 2 = p4 (2q 2 − p2 ). Although
the normalized volume V (τ )/V (1)
√
p =τ
strict maximum at τ = 2/ 3 ≈ 1.154700538 (where √
V /Vreg = 4/(3 3/2) ≈ 1.088662108 > 1),
the dimensionless isoperimetric ratio I(τ ) = A3tot /(216 3 V 2 ) attains its unique global minimum
I(1) = 1 at the regular tetrahedron!
Theorem 6.4 (Parametric Disphenoid Family (q, q, p) Exact Factorization; Lean Thm 26). For
all integers p, q > 0 with p2 < 2q 2 (di sp he no id _t au _f am il y_ re gu la r_ mi ni mu m ), setting
A2 = p2 (4q 2 − p2 ) and V72 = p4 (2q 2 − p2 ),
2
A32 − 27V72
= 4p6 (p − q)2 (p + q)2 (16q 2 − 7p2 ) ≥ 0,

(30)

2 if and only if p = q (τ = 1, regular tetrahedron).
with equality A32 = 27V72

Proof. Expanding both sides gives the exact polynomial identity (30). Since p > 0, q > 0, and
p2 < 2q 2 , we have 16q 2 − 7p2 > 16q 2 − 14q 2 = 2q 2 > 0, so 4p6 (p + q)2 (16q 2 − 7p2 ) > 0. Thus the
right-hand side is nonnegative and vanishes if and only if (p − q)2 = 0, i.e. p = q.

8


Gerretsen upper Gup
Kooi upper Kup
Blundon upper Bup
Blundon lower Blo
Gerretsen lower Glo

150

100

(B) Disphenoid (1, 1, τ ) Isoperimetric vs. Volume
Isop. ratio I(τ )
Norm. vol. V (τ )/Vreg

3

Dimensionless ratio

Normalized s2 /r2

(A) Five-Level R–r–s Triangle Envelope (t = R/r)

50

√
max V (τ = 2/ 3)

2

1
Min I(1) = 1

2

3

4

5

0

6

t = R/r

0.4

0.6

0.8

1

Aspect ratio τ = p/q ∈ (0,

1.2

√

1.4

2)

Figure 1: High-precision (35-digit mpmath) geometric envelopes certified by our algebraic deficit
theorems. (A) Five-level normalized s2 /r2 triangle envelope as a function of t = R/r ∈ [2, 6],
showing the exact ordering Glo ≤ Blo ≤ Bup ≤ Kup ≤ Gup coalescing at the equilateral point
(t, s2 /r2 ) = (2, 27) (Theorems 2.1–2.6). At t = 4, Glo = 59.0 < Blo ≈ 59.6863 < Bup ≈√
82.3137 <
Kup ≈ 82.5714 < Gup = 83.0. (B) One-parameter
disphenoid
family
(1,
1,
τ
)
on
τ
∈
(0,
2): while
√
normalized volume V (τ )/Vreg peaks √
at τ = 2/ 3 ≈ 1.1547 (V /Vreg ≈ 1.0887), the dimensionless
isoperimetric ratio I(τ ) = A3tot /(216 3 V 2 ) achieves its unique global minimum I(1) = 1 at the
regular tetrahedron τ = 1 (Theorem 6.4).

7

Verification Architecture, Scope Boundaries, and Theorem Audit

Every mathematical statement in Sections 2–6 is backed by a two-layer machine-checked verification
pipeline:
1. Standalone Zero-Mathlib Lean 4.36.0 Kernel: The module lean/BlundonPedoeCayleyMen
gerGeometry.lean proves all 26 public theorems under -DwarningAsError=true with zero sorry
and zero unused private lemmas. The companion audit file lean/AuditAxioms.lean executes
#print axioms on every theorem, and CI programmatically verifies all 26 declarations depend
exclusively on Lean 4 core axioms (propext, Classical.choice, Quot.sound) or zero axioms.
2. Maximally Hardened Zero-Float SymPy & pytest: Both scripts/verify_zero_float.py
and tests/test_simplex_geometry.py pass a strict Python AST gate (ZERO_FLOAT_AST_CLEAN)
banning float/complex literals, all division operators (/ and /=), negative integer powers, and
numerical solvers (N, evalf, nsolve, nroots, mpmath). High-precision visualization coordinates
for Figure 1 are strictly isolated in scripts/compute_fig1_coords.py.
Remark 7.1 (Scope Boundary and Real-Extension Lifting). The Lean 4.36.0 kernel certifies all 26 theorems directly over the exact integer ring Z (with finite sums indexed by N in Theorems 3.4, 6.2, and
6.3), without importing Mathlib’s real-number or Euclidean-space libraries. Every polynomial identity
proved over Z holds identically in the polynomial ring R[. . . ] (an integer-coefficient polynomial vanishing on Zk is identically zero, whether homogeneous or non-homogeneous as in Theorems 4.3(1)–(2)).
Consequently, every non-strict inequality, strict inequality, and equality biconditional (Theorems 2.1,
2.4, 2.5, 3.2, 4.4, 5.2, and 6.4) lifts directly to R because its certified SOS, Schur, or positivefactor polynomial decomposition holds over R and a sum of nonnegative real terms vanishes if and
only if every summand vanishes (rather than by topological density alone). Classical geometric
bridges—including Ravi’s radius formulas (2), Heron’s area identity, rational stereographic circle parameterization, and the Cayley–Menger volume normalization det(CMn ) = (−1)n+1 2n (n!)2 Vn2 —are
cited from the primary geometric literature [6, 8, 7, 5, 4, 16, 19, 14, 18, 17, 12, 1, 10, 13, 2, 11]. Likewise, Theorems 3.4 and 6.2 extend identically to Rd (d ≥ 1) by summing their exact 1D coordinate

9


identities across coordinates, from which the d-dimensional ball bound generalizing Theorem 6.3
follows immediately whenever ∥pi − c∥2 ≤ R2 .
Table 1: Complete 1:1 audit of all 26 public theorems in our standalone Lean 4.36.0 module (verified
via AuditAxioms.lean, zero sorry, core axioms only).
#

Lean 4 Theorem Identifier

1

euler_chapple_ravi_sos

2
3
4
5

schur_degree_three_nonneg
gerretsen_lower_schur_identity
gerretsen_upper_dual_schur_sos
blundon_fundamental_discriminant_square

6
7

blundon_lower_beats_gerretsen_lower

8

heron_ravi_factorization

9

heron_coordinate_shoelace_identity

10
11
12

neuberg_pedoe_two_square_sos

kooi_sandwich_between_blundon_and_gerretsen

neuberg_pedoe_squared_side_nonneg
all_N_median_apollonius_centroid_identity

13
14

brahmagupta_bretschneider_ptolemy_master_identity

15

ptolemy_rational_circle_equality

16

parameshvara_cyclic_circumradius_identity

17
18
19
20

cyclic_quadrilateral_isoperimetric_square_max

cubic_amgm_exact_sos_deficit

21

disphenoid_isoperimetric_deficit

22
23
24
25

orthocentric_tetrahedron_cayley_menger

26

ptolemy_complex_identity_and_deficit

cayley_menger_2d_heron_determinant
cayley_menger_3d_disphenoid_volume

cayley_menger_gram_bridge_1d_2d_3d
all_N_euclidean_distance_matrix_negative_type
all_N_simplex_barycentric_circumradius_bound
disphenoid_tau_family_regular_minimum

Certified Mathematical Result
P
abc − 8xyz = cyc x(y − z)2 ≥ 0 (eq. iff
x = y = z)
Schur3 (u, v, w) ≥ 0 for u, v, w ≥ 0
s3 − (4abc
P 4− 5xyz)2 = Schur3 (x, y, z) ≥ 0
Dual
x (y − z) + 2 Schur3 (xy, yz, zx) ≥ 0
B(x, y, z) = s3 ((x − y)(y − z)(z − x))2 ≥ 0 (iff
isosc.)
(2r(R − 2r))2 gap & unsquared sign ≥ 0
3r2 (R − 2r), unsquared sign,
(r(R − 2r)(4R + r))2
Heron = 16sxyz (Ravi) and uv + vw + wu
(dot vars)
Coordinate
Heron((p − c)2 + q 2 , p2 + q 2 , c2 ) = 4c2 q 2
H −4c1 q1 c2 q2 = 2(c1 p2P
−c2 p1 )2 +2(c1 q2 −c2 q1 )2
4
2
Equilateral slice: 2L
cyc (A − B) ≥ 0
All-N planar Leibniz–Apollonius centroid
identity
2
2
16KBrah
− 16KBret
= 4((ac + bd)2 − p2 q 2 )
Complex Ptolemy identity &
4(ui vr − ur vi )2 ≥ 0
Chord identity & stereographic circle defect
=0
Shoelace bridge K2,shoelace = K2,num ,
4K22 = 64f1 f2 f3
4-var cyclic SOS ≥ 0 (eq. iff X1 = · · · = X4 )
− det4 (cm2Mat(A, B, C)) = Heron(A, B, C)
det5 (cm3Mat(A, B, C, A, B, C)) = 4uvw
2((X + Y + Z)3 − 27XY Z) exact weighted
SOS
27(uvw)2 ≤ (uv + vw + wu)3 (eq. iff
u = v = w)
Explicit orthocentric det5 & regular 4S 3
n+1 n
det(CM
2 det(G
n ) = (−1)
P
P n ) for2 n = 1, 2, 3
2
w
w
(x
−
x
)
=
−2(
wi xi ) ≤ 0
i
j
i
j
i,j
All-N disc circumradius-to-edge-sum
inequality
2
= 4p6 (p−q)2 (p+q)2 (16q 2 −7p2 ) ≥ 0
A32 −27V72

Acknowledgments and Transparency
This manuscript is released under CC-BY-4.0, and the companion Lean 4.36.0 formalization and
Python verification suite are released under the MIT License at https://github.com/lluiserikss
on/exact-blundon-pedoe-brahmagupta-cayley-menger-simplex-geometry. Formal verification
engineering, symbolic verification scripts, and manuscript typesetting were prepared with assistance
from Google Antigravity, with every mathematical theorem independently machine-checked by the
Lean 4.36.0 kernel and exact rational/integer SymPy algebra.

10


References
[1] Leonard Mascot Blumenthal. Theory and Applications of Distance Geometry. Clarendon Press,
Oxford, 1953.
[2] William John Blundon. Inequalities associated with the triangle. Canadian Mathematical
Bulletin, 8(5):615–626, 1965.
[3] Oene Bottema, Radosav Ž. Ðorđević, Radovan R. Janić, Dragoslav S. Mitrinović, and Petar M.
Vasić. Geometric Inequalities. Wolters-Noordhoff, Groningen, 1969.
[4] Carl Anton Bretschneider. Untersuchung der trigonometrischen relationen des geradlinigen
viereckes. Archiv der Mathematik und Physik, 2:225–261, 1842.
[5] Arthur Cayley. On a theorem in the geometry of position. Cambridge Mathematical Journal,
2:267–271, 1841.
[6] William Chapple. An essay on the properties of triangles inscribed in, and circumscribed about
two given circles. Miscellanea Curiosa Mathematica, 1(4):117–124, 1746.
[7] Henry Thomas Colebrooke. Algebra, with Arithmetic and Mensuration, from the Sanscrit of
Brahmegupta and Bháscara. John Murray, London, 1817.
[8] Leonhard Euler. Solutio facilis problematum quorundam geometricorum difficillimorum. Novi
Commentarii Academiae Scientiarum Imperialis Petropolitanae, 11:103–123, 1767. Pro Anno
1765; Eneström index E325.
[9] Miroslav Fiedler. Matrices and Graphs in Geometry, volume 139 of Encyclopedia of Mathematics
and its Applications. Cambridge University Press, Cambridge, 2011.
[10] Johan Cornelis Hendrik Gerretsen. Ongelijkheden in de driehoek. Nieuw Tijdschrift voor
Wiskunde, 41(1):1–7, 1953.
[11] Radha Charan Gupta. Parameśvara’s rule for the circum-radius of a cyclic quadrilateral. Historia
Mathematica, 4(1):67–74, 1977.
[12] Godfrey Harold Hardy, John Edensor Littlewood, and George Pólya. Inequalities. Cambridge
University Press, Cambridge, 2nd edition, 1952.
[13] O. Kooi. Inequalities for the triangle. Simon Stevin, 32:97–101, 1958.
[14] Karl Menger. Untersuchungen über allgemeine metrik. Mathematische Annalen, 100:75–163,
1928.
[15] Dragoslav S. Mitrinović, Josip E. Pečarić, and Vladimir Volenec. Recent Advances in Geometric
Inequalities. Kluwer Academic Publishers, Dordrecht, 1989.
[16] Joseph Jean Baptiste Neuberg. Sur les projections et contre-projections d’un triangle fixe, et
sur le système de trois figures directement semblables. Mémoires couronnés et autres mémoires
publiés par l’Académie royale des sciences, des lettres et des beaux-arts de Belgique, 44:1–87,
1891. Two-triangle inequality on pp. 31–33.
[17] Daniel Pedoe. An inequality for two triangles. Proceedings of the Cambridge Philosophical
Society, 38(4):397–398, 1942.
[18] Isaac Jacob Schoenberg. Remarks to Maurice Fréchet’s article “Sur la définition axiomatique
d’une classe d’espaces vectoriels distanciés applicables vectoriellement sur l’espace de Hilbert”.
Annals of Mathematics, 36(3):724–732, 1935.
[19] Roland Weitzenböck. Über eine Ungleichung in der Dreiecksgeometrie. Mathematische Zeitschrift,
5:137–146, 1919.

11

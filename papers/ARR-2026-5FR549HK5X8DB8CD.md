# Exact Apollonian-Descartes-Soddy Sphere Packings, Mobius-Darboux-Lie Inversive Cones, and Ptolemy-Casey-Pappus-Fuss Circle Geometry

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5FR549HK5X8DB8CD/](https://airr.science/papers/ARR-2026-5FR549HK5X8DB8CD/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5FR549HK5X8DB8CD/ARR-2026-5FR549HK5X8DB8CD-v1.pdf](https://airr.science/papers/ARR-2026-5FR549HK5X8DB8CD/ARR-2026-5FR549HK5X8DB8CD-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5FR549HK5X8DB8CD` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Inversive Geometry, Formal Verification, Circle and Sphere Packings, Algebraic Geometry
- **Keywords:** Descartes circle theorem, Apollonian gasket, Soddy-Gosset sphere packing, Soddy hexlet, Darboux polyspherical coordinates, Lie sphere geometry, Ptolemy inequality, Casey four-circle theorem, Miquel four-circle theorem, Pappus arbelos chain, Steiner porism, Ford circles
- **AIRR-RATING-1.4 Screening:** 6.35/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265fr549hk5x8db8cd.v1](https://n2t.net/ark:/77985/a1arr20265fr549hk5x8db8cd.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Apollonian-Descartes-Soddy Sphere Packings, Mobius-Darboux-Lie Inversive Cones, and Ptolemy-Casey-Pappus-Fuss Circle Geometry. AIRR.SCIENCE, ARR-2026-5FR549HK5X8DB8CD (v1). https://airr.science/papers/ARR-2026-5FR549HK5X8DB8CD/

```bibtex
@article{arr_2026_5fr549hk5x8db8cd,
  author  = {Lluis Eriksson},
  title   = {{Exact Apollonian-Descartes-Soddy Sphere Packings, Mobius-Darboux-Lie Inversive Cones, and Ptolemy-Casey-Pappus-Fuss Circle Geometry}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5FR549HK5X8DB8CD (v1)},
  url     = {https://airr.science/papers/ARR-2026-5FR549HK5X8DB8CD/},
}
```

## Abstract

We unify five pillars of classical circle and sphere geometry under a single division-free polynomial, Gaussian-integer, and Minkowski-Lorentz algebraic framework, formalized standalone in zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, core axioms only) across 26 audited theorems and cross-verified by an AST-audited zero-float SymPy and pytest suite. The formalization certifies: (1) Descartes d=2 Vieta involution and discriminant, Lagarias-Mallows-Wilks Complex Descartes and mixed bilinear invariance, Soddy d=3 integral involution, universal all-d cleared Soddy-Gosset involution, an unconditional closed finite-state modular obstruction proving every curvature in (-1,2,2,3) lies in {2,3,6,11} mod 12 ({2,3,6,11,14,15,18,23} mod 24), and Apollonian O(Q_D; Z) symmetric bilinear isometry with the universal all-N Coxeter-Wilker Gram inverse; (2) all-d Darboux polyspherical Minkowski isometries O(d+1,1), all-d Lie sphere oriented-contact null cones O(d+1,2), all-d sphere inversion distance invariance, Mobius complex cross-ratio invariance over Z[i], and the all-d Apollonius orthogonal sphere pencil; (3) complex Ptolemy-Euler SOS and concyclic biconditional, the 4x4 concyclic lifting determinant identity, Casey 4x4 Heron determinant factorization, rational stereographic Casey theorem, and Miquel four-circle cross-ratio product; (4) all-n Pappus arbelos chain tangency and height law y_n = 2 n r_n, Archimedes twin circles, Soddy 1936 hexlet period-6 closure and opposite-sum conservation, Steiner porism rational closures (n=3,4,6), and Ford-Farey tangency with mediant Descartes closure; and (5) Euler-Chapple (n=3) and Fuss (n=4,6) bicentric bounds via explicit positive-coefficient polynomial identities, Monge radical-axis linearity/concurrence and coaxal pencil conservation, all-d Stewart-Apollonius midpoint-power and orthogonal sphere criterion, and the 5x5 planar Cayley-Menger syzygy.

## Full Text

AIRR.SCIENCE · ARR-2026-5FR549HK5X8DB8CD v1 [Inversive Geometry] 7 Dec 2026

Exact Apollonian–Descartes–Soddy Sphere Packings,
Möbius–Darboux–Lie Inversive Cones, and
Ptolemy–Casey–Pappus–Fuss Circle Geometry
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
Classical theorems of circle and sphere packings, inversive geometry, concyclic configurations, and
bicentric polygons are commonly treated through separate synthetic, trigonometric, or complexanalytic arguments. We unify five pillars of classical circle and sphere geometry under a single
division-free polynomial, Gaussian-integer, and Minkowski–Lorentz algebraic framework, formalized
standalone in zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, core axioms only)
across 26 audited theorems and cross-verified by an AST-audited zero-float SymPy and pytest suite.
Specifically: (1) for Descartes–Soddy–Gosset packings, we certify the d = 2 Vieta involution and
discriminant, Lagarias–Mallows–Wilks Complex Descartes and mixed bilinear invariance, d = 3 integral bowl-of-integers involution, universal all-d cleared Soddy–Gosset involution, an unconditional
closed finite-state modular obstruction proving every curvature in the fundamental Apollonian gasket
(−1, 2, 2, 3) lies in {2, 3, 6, 11} (mod 12) (and {2, 3, 6, 11, 14, 15, 18, 23} (mod 24)), and the Apollonian O(QD ; Z) matrix isometry paired with the universal all-N Coxeter–Wilker Gram operator
inverse; (2) we prove universal all-d Darboux polyspherical Minkowski isometries O(d + 1, 1), all-d
Lie sphere oriented-contact null quadrics O(d + 1, 2), all-d sphere inversion distance/cross-ratio invariance, Möbius complex cross-ratio invariance over Z[i], and the all-d Apollonius orthogonal sphere
pencil; (3) we prove the complex Ptolemy–Euler SOS and concyclic biconditional,
equate the 4 × 4

lifting determinant directly to Im (z1 − z2 )(z3 − z4 )(z1 − z4 )(z2 − z3 ) , factor Casey’s 4 × 4 tangent
determinant into a Heron product, prove Casey’s theorem rationally via stereographic parameterization, and establish Miquel’s four-circle cross-ratio product identity; (4) we certify the all-n ∈ Z Pappus arbelos chain tangency and height law yn = 2nrn , Archimedes’ twin circles, Soddy’s 1936 hexlet
period-6 recurrence and opposite-sum conservation h1 + h4 = h2 + h5 = h3 + h6 = 2(A + B + C),
Steiner porism rational closures (n = 3, 4, 6), and Ford–Farey tangency with mediant Descartes
closure; and (5) we prove Euler–Chapple (n = 3), Fuss (n = 4, 6) bicentric bounds via explicit
positive-coefficient polynomial identities, Monge’s radical center and coaxal pencil conservation, alld Stewart–Apollonius midpoint-power laws, and the 5 × 5 planar Cayley–Menger syzygy.

Keywords: Descartes circle theorem; Apollonian gasket; Soddy–Gosset sphere packing; Soddy hexlet;
Darboux polyspherical coordinates; Lie sphere geometry; Ptolemy inequality; Casey theorem; Miquel
four-circle theorem; Pappus arbelos chain; Steiner porism; Ford circles; Fuss bicentric closure; Lean 4
formal verification.

1

Introduction

Circle and sphere configurations sit at the crossroads of Euclidean metric geometry, indefinite orthogonal
groups O(d + 1, 1) and O(d + 1, 2), complex projective transformations, and quadratic Diophantine
arithmetic [3, 19, 14, 2]. When expressed in division-free polynomial form over Z and Z[i], seemingly
disparate geometric theorems collapse into compact algebraic identities: Vieta reflections of quadratic
forms, Minkowski inner products of Darboux–Lie coordinate lifts, determinant factorizations, and finitestate modular invariants.
This paper builds and formally verifies a cohesive 26-theorem corpus spanning five classical pillars:
1


1. Descartes–Soddy–Gosset packings, Apollonian O(3, 1; Z), and mod-12/mod-24 obstructions (Section 2): Descartes (d = 2) [5], Complex Descartes [11], Soddy (d = 3) [16, 17],
universal all-d Gosset [9], unconditional finite-state modular obstructions for (−1, 2, 2, 3) [10, 7],
and the all-N Coxeter–Wilker Gram inverse [3, 19].
2. Darboux–Lie inversive cones, sphere inversion, Möbius, and Apollonius pencils (Section 3): All-d Darboux polyspherical coordinates [4], all-d Lie sphere oriented contact [12, 2],
all-d sphere inversion, Möbius cross-ratio invariance, and all-d Apollonius orthogonal pencils.
3. Ptolemy, concyclic determinants, Casey’s theorem, and Miquel’s four-circle theorem
(Section 4): Complex Ptolemy–Euler SOS, the exact 4 × 4 lifting determinant, Casey’s 4 × 4
Heron factorization and stereographic proof [1], and Miquel’s four-circle cross-ratio product [13].
4. Pappus chains, Archimedes twins, Soddy’s hexlet, Steiner porism, and Ford circles
(Section 5): All-n Pappus arbelos tangencies, Archimedes’ twin circles, Soddy’s 1936 hexlet [15,
17], Steiner’s porism (n = 3, 4, 6) [18], and Ford–Farey circles [6].
5. Fuss bicentric closure, Monge radical axes, power-of-a-point, and Cayley–Menger
syzygy (Section 6): Euler–Chapple (n = 3), Fuss (n = 4, 6) [8], Monge radical axes, all-d
Stewart–Apollonius midpoint power, and the 5 × 5 planar Cayley–Menger determinant.
Every theorem is machine-checked standalone in zero-Mathlib Lean 4.36.0 (lean/ApollonianDesca
rtesCaseyGeometry.lean) with -DwarningAsError=true, zero sorry, and core axioms only, paired with
an AST-audited zero-float SymPy and pytest suite. Section 7 specifies the exact scope boundary and
real-extension lifting.

2

Descartes–Soddy–Gosset Packings and O(3, 1; Z) Arithmetic

For signed bends (curvatures) b1 , . . . , bd+2 , the Descartes–Soddy–Gosset quadratic form is
Qd (b1 , . . . , bd+2 ) = d

d+2
X

b2i −

d+2
X

!2

bi

.

i=1

i=1

Theorem 1 (Descartes d = 2 Vieta Involution and Discriminant). (descartes_d2_vieta_involution_and_disc
P4
P4
2
′
2
riminant) Writing Q2 (b1 , b2 , b3 , b4 ) = 2
i=1 bi − ( i=1 bi ) [5] and b4 = 2(b1 + b2 + b3 ) − b4 ,
2(b1 + b2 + b3 ) − b′4 = b4 ,

Q2 (b1 , b2 , b3 , b′4 ) = Q2 (b1 , b2 , b3 , b4 ),

b4 b′4 + Q2 (b1 , b2 , b3 , b4 ) = 2(b21 + b22 + b23 ) − (b1 + b2 + b3 )2 ,
Q2 (b1 , b2 , b3 , b4 ) = b4 − (b1 + b2 + b3 )

2

− 4(b1 b2 + b2 b3 + b3 b1 ).

Theorem 2 (Complex Descartes and Mixed Bilinear Invariance). (complex_descartes_and_mixed_biline
ar_invariance) For complex curvature-centers wk = uk + ivk (k = 1, . . . , 4) [11], simultaneous Vieta

P
P
P
reflection (b′4 , u′4 , v4′ ) = 2 3k=1 bk − b4 , 2 3k=1 uk − u4 , 2 3k=1 vk − v4 preserves identically both real
P
P4
and imaginary parts of 2 k=1 wk2 − ( 4k=1 wk )2 as well as both components of the mixed bilinear form
P
P
P
2 4k=1 bk wk − ( 4k=1 bk )( 4k=1 wk ).
Theorem 3 (Soddy d = 3 Integral Sphere Involution and Discriminant). (soddy_d3_sphere_involution
_and_discriminant) Writing S4 = b1 + b2 + b3 + b4 and b′5 = S4 − b5 [16, 17], we have S4 − b′5 = b5 ,
Q3 (b1 , b2 , b3 , b4 , b′5 ) = Q3 (b1 , b2 , b3 , b4 , b5 ), and
2 Q3 (b1 , b2 , b3 , b4 , b5 ) = (2b5 − S4 )2 + 3

4
X
i=1

b2i − 6

X

bi bj .

1≤i<j≤4

Theorem 4 (Universal All-d Soddy–Gosset Cleared Involution). (all_d_soddy_gosset_cleared_involution)
P
PN 2
For every N ∈ N, arbitrary d ∈ Z, sequence b : N → Z, and b∗ ∈ Z, writing S = N
i=1 bi , S2 =
i=1 bi ,
num
and b∗ = 2S − (d − 1)b∗ [9],
d (d − 1)2 S2 + (bnum
)2 − (d − 1)S + bnum
∗
∗


2

2

= (d − 1)2 d(S2 + b2∗ ) − (S + b∗ )2 .


Theorem 5 (Fundamental Apollonian Mod-12/Mod-24 Obstruction). (apollonian_fundamental_mod12_mod24
_obstruction)
1. Every integer solution of Q2 (a, b, c, d) = 0 satisfies a + b + c + d ≡ 0 (mod 2).
2. Define the modular state predicate F(a, b, c, d) requiring that {a, b, c, d} mod 4 consists of two 2’s
and two 3’s (all entries ∈ {2, 3} with sum 10) and {a, b, c, d} mod 3 has all entries ∈ {0, 2}
with sum 4 or 6. Then F(−1, 2, 2, 3) holds, F is invariant under all four Apollonian generators
S1 , S2 , S3 , S4 , and every entry x in any state satisfying F obeys x mod 12 ∈ {2, 3, 6, 11} (hence
x mod 24 ∈ {2, 3, 6, 11, 14, 15, 18, 23}), unconditionally excluding 16 of 24 residue classes across
the entire infinite packing [10, 7].
Theorem 6 (Apollonian O(QD ; Z) Bilinear Isometry and All-N Coxeter–Wilker Gram Inverse). (apol
lonian_o31_matrix_isometry_and_coxeter_gram) For QD = 2I4 − J4 , we have Q2
D = 4I4 , and all four Apollonian
P
generators Sk (each replacing bk 7→ 2 j̸=k bj −bk ) preserve both Q2 (v) = v T QD v and the full symmetric
P
P
bilinear form BQD (u, v) = uT QD v = 2⟨u, v⟩ − ( uj )( vj ) for all u, v ∈ Z4 (certifying SkT QD Sk = QD
P
directly). Moreover, for every N ∈ N and any sequence x : N → Z, defining (Gx)i = 2xi − N
j=1 xj and
PN
(Gadj y)i = (N −2)yi − j=1 yj [3, 19], both compositions satisfy (Gadj (Gx))i = (G(Gadj x))i = 2(N −2)xi
identically.

3

Darboux–Lie Inversive Cones, Sphere Inversion, and Möbius Geometry

Associating a d-sphere (c, r) with cleared Darboux polyspherical coordinates [4] v = (t0 , t1 , 2c) =
(1 − ∥c∥2 + r2 , 1 + ∥c∥2 − r2 , 2c) linearizes tangency, orthogonality, and inversive distance in Rd+1,1 .
Theorem 7 (All-d Darboux Polyspherical Minkowski Isometry). (all_d_darboux_polyspherical_inversive_
distance) For every d ∈ N and any two spheres (c(1) , r1 ), (c(2) , r2 ) in Zd , with Minkowski quadratic form
L(v) = t20 + 4∥c∥2 − t21 and bilinear form BL (v (1) , v (2) ) = t01 t02 + 4⟨c(1) , c(2) ⟩ − t11 t12 ,
L(v (1) ) = 4r12 ,

BL (v (1) , v (2) ) = 2 r12 + r22 − ∥c(1) − c(2) ∥2 ,


certifying external tangency (BL = −4r1 r2 ⇐⇒ ∥c(1) − c(2) ∥2 = (r1 + r2 )2 ), internal tangency
(BL = 4r1 r2 ⇐⇒ ∥c(1) − c(2) ∥2 = (r1 − r2 )2 ), and orthogonality (BL = 0 ⇐⇒ ∥c(1) − c(2) ∥2 = r12 + r22 ).
Theorem 8 (All-d Lie Sphere Oriented-Contact Null Cone). (all_d_lie_sphere_oriented_contact_null
_cone) Appending the signed radius 2r embeds every oriented d-sphere onto the Lie null quadric in
Rd+1,2 [12, 2]: L(v (1) ) − (2r1 )2 = 0, and the Lie inner product BLie = BL − 4r1 r2 = 2 (r1 − r2 )2 −

∥c(1) − c(2) ∥2 vanishes if and only if ∥c(1) − c(2) ∥2 = (r1 − r2 )2 .

Theorem 9 (All-d Sphere Inversion Distance and Cross-Ratio Law). (all_d_sphere_inversion_distance_
and_cross_ratio) For every d ∈ N, inversion radius R, and vectors x, y ∈ Zd , writing nx = ∥x∥2 and
ny = ∥y∥2 ,
d
X

R2 ny xi − R2 nx yi

2

= R 4 nx ny

i=1

d
X

(xi − yi )2 ,

i=1

certifying exact invariance of the squared absolute cross-ratio under sphere inversion in all dimensions.
Theorem 10 (Möbius Complex Cross-Ratio Invariance). (mobius_complex_cross_ratio_invariance) Over Z[i],
for any α, β, γ, δ, z1 , z2 , z3 , z4 with ∆ = αδ − βγ, the cleared Möbius difference satisfies (αzi + β)(γzj +
δ) − (αzj + β)(γzi + δ) = ∆(zi − zj ), and both the cleared cross-ratio numerator and denominator scale
identically by ∆2 .
Theorem 11 (All-d Apollonius Orthogonal Sphere Pencil). (all_d_apollonius_orthogonal_circle_pencil)
For every d ∈ N, ratio k, and A, B, C0 ∈ Zd , the cleared orthogonality deficit between the Apollonius
sphere ∥P − A∥2 = k 2 ∥P − B∥2 and the sphere centered at C0 through A satisfies
(A − k 2 B) − (1 − k 2 )C0

2

− k 2 ∥A − B∥2 − (1 − k 2 )2 ∥C0 − A∥2 = −k 2 (1 − k 2 ) ∥C0 − B∥2 − ∥C0 − A∥2 ,


vanishing identically for every sphere passing through both A and B (∥C0 − A∥2 = ∥C0 − B∥2 ).
3


4

Ptolemy, Concyclic Determinants, Casey, and Miquel Theorems

Theorem 12 (Complex Ptolemy–Euler SOS and Concyclic Biconditional). (complex_ptolemy_euler_sos_
and_concyclic_iff) For z1 , z2 , z3 , z4 ∈ Z[i], setting u = (z1 − z2 )(z3 − z4 ), v = (z1 − z4 )(z2 − z3 ), and
w = (z1 −z3 )(z2 −z4 ), we have u+v = w, |u|2 |v|2 −Re(uv̄)2 = Im(uv̄)2 ≥ 0, |w|2 −|u|2 −|v|2 = 2 Re(uv̄),
and
(|w|2 − |u|2 − |v|2 )2 = 4|u|2 |v|2 ⇐⇒ Im(uv̄) = 0.
Theorem 13 (4 × 4 Concyclic Determinant Equals Im of Cross-Ratio). (concyclic_four_by_four_det_equal
s_im_cross_ratio) For all (xk , yk ) ∈ Z2 (k = 1, . . . , 4) with zk = xk + iyk ,
 2

x1 + y12
x2 + y 2

2
det  22
x3 + y32
x24 + y42

x1
x2
x3
x4

y1
y2
y3
y4



1


1

 = Im (z1 − z2 )(z3 − z4 )(z1 − z4 )(z2 − z3 ) .
1
1

Theorem 14 (Casey 4 × 4 Tangent-Length Determinant Heron Factorization). (casey_four_by_four_tan
gent_determinant_heron_factorization) For the symmetric 4 × 4 matrix Tij = t2
ij (Tii = 0) and a = t12 t34 ,
b = t13 t24 , c = t14 t23 [1],
det(T ) = −(a + b + c)(−a + b + c)(a − b + c)(a + b − c).
Theorem 15 (Rational Stereographic Proof of Casey’s Four-Circle Theorem). (casey_rational_stere
ographic_tangent_theorem) For circles of radii rk internally tangent to (0, 0; R) at stereographic points
R(1 − s2k , 2sk )/(1 + s2k ) with dk = 1 + s2k and cleared centers Ckcl = (R − rk )(1 − s2k , 2sk ),
∥d2 C1cl − d1 C2cl ∥2 − d21 d22 (r1 − r2 )2 = 4d1 d2 (R − r1 )(R − r2 )(s1 − s2 )2 .
Since the vertex prefactors separate completely, Casey’s identity t12 t34 + t14 t23 = t13 t24 along s1 ≤ s2 ≤
s3 ≤ s4 reduces identically to Euler’s identity (s2 − s1 )(s4 − s3 ) + (s4 − s1 )(s3 − s2 ) = (s3 − s1 )(s4 − s2 ).
Theorem 16 (Miquel Four-Circle Cross-Ratio Product Identity). (miquel_four_circle_cross_ratio_product
_identity) For any eight complex points A1 , . . . , A4 , B1 , . . . , B4 ∈ Z[i] [13],
(A1 − B1 )(B2 − A2 )(A3 − B3 )(B4 − A4 ) = (A2 − B2 )(B3 − A3 )(A4 − B4 )(B1 − A1 ),
(A −B )(B

−A

)

k
k+1
k+1
and writing Nk /Dk for the four Miquel-circle cross-ratios mk = (Akk −Ak+1
)(Bk+1 −Bk ) (mod 4), the cleared
alternating product satisfies

N1 N3 D2 D4 ·(A1 −A2 )(A3 −A4 )(B1 −B2 )(B3 −B4 ) = D1 D3 N2 N4 ·(A1 −A4 )(A2 −A3 )(B1 −B4 )(B2 −B3 ),
certifying (m1 m3 )/(m2 m4 ) = CR(A1 , A2 , A3 , A4 ) · CR(B1 , B2 , B3 , B4 ).

5

Pappus Chains, Archimedes Twins, Soddy’s Hexlet, Steiner
Porism, and Ford Circles

Theorem 17 (All-n Pappus Arbelos Chain Tangency and Height Law). (pappus_arbelos_chain_all_n_tange
ncy_and_height_law) In an arbelos with inner diameters a, b (outer diameter a+b), set Dn = a2 +ab+b2 n2 ,
2Dn rn = ab(a + b), 2Dn xn = a(a + b)(2a + b), and yn = 2nrn . Then for EVERY n ∈ Z, the circle Cn is
simultaneously internally tangent to the outer semicircle, externally tangent to the left inner semicircle,
and externally tangent to Cn+1 (all three cleared polynomial equations vanish identically).
Theorem 18 (Archimedes Twin Circles Equal Radius and Altitudes). (archimedes_twin_circles_equal_
radius_and_altitude) Both left and right Archimedes twin circles in an arbelos of diameters a, b share
ab
identical radius rA = 2(a+b)
(cleared by 2(a + b)), satisfying exact tangency to the dividing line x = a,
a2 b
2 = ab2 , and
outer semicircle, and their respective inner semicircles, with squared altitudes yL2 = a+b
, yR
a+b
2 = ab.
yL2 + yR

4


Theorem 19 (Soddy 1936 Hexlet Period-6 and Opposite-Sum Conservation). (soddy_hexlet_period_six_
and_opposite_sum_conservation) Iterating the 3D Soddy–Gosset recurrence hk+2 = A + B + C + hk+1 − hk
around three mutually tangent core spheres (A, B, C) [15, 17]: (i) preserves Q3 (A, B, C, hk , hk+1 ) =
Q3 (A, B, C, h1 , h2 ) at every step; (ii) closes identically with period 6 (h7 = h1 and h8 = h2 ); and
(iii) conserves all three opposite-pair curvature sums h1 + h4 = h2 + h5 = h3 + h6 = 2(A + B + C).
Theorem 20 (Steiner Porism Rational Inversive Closures n = 3, 4, 6). (steiner_porism_rational_inve
rsive_closures_n3_n4_n6) For nested circles of radii R, r and center separation d, the Steiner porism
2
2 −d2
inversive-distance condition δ = R +r
= 1 + 2 tan2 (π/n) [18] at n = 3, 4, 6 takes the exact cleared
2Rr

forms
n = 3 (δ = 7) :

R2 + r2 − d2 = 14Rr ⇐⇒ (R − r)2 = d2 + 12Rr,

n = 4 (δ = 3) :

R2 + r2 − d2 = 6Rr ⇐⇒ (R − r)2 = d2 + 4Rr,
3(R2 + r2 − d2 ) = 10Rr ⇐⇒ 3(R − r)2 = 3d2 + 4Rr,

n = 6 (δ = 5/3) :

and for n = 6 with d = 0 and 0 < r < R, necessarily R = 3r.
Theorem 21 (Ford–Farey Tangency and Mediant Descartes Identity). (ford_circle_farey_tangency_and
2 )), radii 1/(2q 2 )),
_mediant_descartes) For Ford circles F (p1 /q1 ) and F (p2 /q2 ) [6] (centers (pk /qk , 1/(2qk
k
the cleared tangency deficit satisfies
2q1 q2 (p1 q2 − p2 q1 )

2

+ (q22 − q12 )2 − (q22 + q12 )2 = 4q12 q22 (p1 q2 − p2 q1 )2 − 1 ,


vanishing for q1 , q2 ̸= 0 iff |p1 q2 − p2 q1 | = 1. Moreover, the Farey mediant bend 2(q1 + q2 )2 satisfies
Descartes’ equation with the real axis (b0 = 0) identically: Q2 0, 2q12 , 2q22 , 2(q1 + q2 )2 = 0.

6

Fuss Bicentric Closure, Radical Axes, and Planar Cayley–Menger
Syzygy

Theorem 22 (Euler–Chapple (n = 3) and Fuss (n = 4) Bicentric SOS). (euler_chapple_and_fuss_n4_bice
ntric_sos) For R > 0:
1. If R2 − 2Rr = d2 , then 2r ≤ R, with equality iff d = 0.
2. (R2 − 2r2 )(R2 + d2 ) − d2 (3R2 − d2 ) = (R2 − d2 )2 − 2r2 (R2 + d2 ); hence whenever Fuss’s bicentric
quadrilateral relation (R2 − d2 )2 = 2r2 (R2 + d2 ) [8] holds with 0 ≤ d ≤ R, we have 2r2 ≤ R2 , with
equality iff d = 0.
Theorem 23 (Fuss n = 6 Bicentric Hexagon Normal Form and Sharp Bound). (fuss_n6_bicentric_hexago
n_exact_bound) Setting F6 (R, r, d) = 3(R2 − d2 )4 − 4r 2 (R2 + d2 )(R2 − d2 )2 − 16r 4 d2 R2 [8] and t = R2 − d2 ,
4F6 (R, r, d) + 12d2 6t3 + 11t2 d2 + 9td4 + 3d6


= (3R2 − 4r2 ) 4(R2 + d2 )t2 + 4d2 R2 (3R2 + 4r2 ) ,


and under R = u + v, d = u − v, r = 2uv (so u = r/(R − d), v = r/(R + d)), F6 = 256u4 v 4 3 − 2(u2 +
v 2 ) − (u2 − v 2 )2 . Consequently, if F6 (R, r, d) = 0 and 0 ≤ d < R, then 4r2 ≤ 3R2 , with equality iff
d = 0.
Theorem 24 (Monge Radical-Axis Linearity, Concurrence, and Coaxal Pencil Conservation). (radical_
2,
axis_concurrence_and_coaxal_power_pencil) For three circles with powers Pk (x, y) = (x−ckx )2 +(y −cky )2 −rk
the quadratic terms cancel identically to give the linear radical-axis equation P1 − P2 = 2(c2x − c1x )x +
2(c2y − c1y )y + ((c21x + c21y − r12 ) − (c22x + c22y − r22 )); furthermore (P1 − P2 ) + (P2 − P3 ) = P1 − P3 (proving
concurrence of radical axes), and w1 P1 + w2 P2 = (w1 + w2 )P1 + w2 (P2 − P1 ), so every point on P1 = P2
retains identical power P1 across every affine coaxal combination w1 + w2 = 1.

5


Theorem 25 (All-d Stewart–Apollonius Midpoint-Power and Orthogonal Sphere Criterion). (all_d_po
wer_of_point_and_orthogonal_circle_criterion) For every d ∈ N, P, A, B ∈ Zd , and radii r, r2 ∈ Z,
2 ∥P − A∥2 + ∥P − B∥2 = ∥2P − (A + B)∥2 + ∥A − B∥2 ,


2 (∥P − A∥2 − r2 ) + (∥P − B∥2 − r2 ) = ∥2P − (A + B)∥2 − 4r2 + ∥A − B∥2 ,


and spheres (P ; r) and (A; r2 ) are orthogonal (∥P − A∥2 = r2 + r22 ) iff the power of A with respect to
(P ; r) equals r22 (equivalently, the power of P with respect to (A; r2 ) equals r2 ).

Inradius-to-circumradius ratio r/R

Normalized ratio rn /R and yn /R

Theorem 26 (Four-Point Planar Cayley–Menger Syzygy). (ptolemaic_cayley_menger_six_edge_identity) For
arbitrary planar points (x1 , y1 ), . . . , (x4 , y4 ) ∈ Z2 with squared distances dij = (xi − xj )2 + (yi − yj )2 ,
the 5 × 5 Cayley–Menger determinant det(CM4 (dij )) vanishes identically.
A. Pappus Arbelos Chain (a/b ∈ {1, 2})
rn /R (a/b = 1)
yn /R (a/b = 1)
rn /R (a/b = 2)
yn /R (a/b = 2)

0.8
0.6
0.4
0.2
0

0

2

4

6

8

10

Pappus chain index n

B. Bicentric Fuss & Steiner Porism Curves
Fuss n = 6 (≤

√

3/2)
√
Fuss n = 4 (≤ 1/ 2)
Euler n = 3 (≤ 1/2)
Steiner n = 6 (≤ 1/3)

0.8
0.6
0.4
0.2
0

0

0.2

0.4

0.6

0.8

1

Normalized eccentricity d/R

Figure 1: High-precision diagnostic curves computed verbatim by compute_fig1_coords.py (35-digit
mpmath). Panel A: Continuous rational envelope interpolating the discrete Pappus arbelos chain
(n ∈ Z), plotting normalized radius √r(n)/R (solid) and altitude
y(n)/R = 2nr(n)/R (dashed) for
√
a/b = 1 (envelope
peak
y
/R
=
1/
2
≈
0.7071
at
n
=
2
≈
1.4142)
and a/b = 2 (envelope peak
max
∗
√
p
ymax /R = 2/3 ≈ 0.8165 at n∗ = 6 ≈ 2.4495). Panel B: Exact bicentric closure curves r/R versus
eccentricity d/R for Fuss n = 6, Fuss n = 4, Euler n = 3, and the Steiner n = 6 porism ring, each
descending monotonically from its concentric maximum (d = 0) to 0 as d/R → 1− .

7

Formal Verification Audit, Scope Boundary, and Reproducibility

All 26 theorems are verified in standalone zero-Mathlib Lean 4.36.0 (lean/ApollonianDescartesCaseyG
eometry.lean) compiled under -DwarningAsError=true and audited 1:1 in lean/AuditAxioms.lean (core
axioms propext, Classical.choice, Quot.sound only; zero sorry, zero native_decide, zero dead private
lemmas). Exact symbolic and finite-state verification is provided by scripts/verify_zero_float.py and
tests/test_inversive_circle_geometry.py, both enforced by a strict AST zero-float and zero-division
gate banning every / and /= operator, float/complex literal, negative integer exponent, and numerical
solver.
Remark 27 (Scope Boundary and Real-Extension Lifting). The Lean 4.36.0 development works natively over Z and Z[i] (represented as Int × Int) with zero Mathlib dependency. Every algebraic
identity in Theorems 1–4 and 6–26 is a universal polynomial identity over Z, hence holds identically
in every commutative ring (in particular R and C). Every inequality and biconditional in Theorems 7,
8, 12, 20, 21, 22, 23, and 25 uses purely ordered-domain and characteristic-̸= 2 reasoning (explicit
squares, positive-factor products, factor-2 cancellation, and zero-divisor cancellation) with zero reliance
on integer discreteness, hence lifts directly to any ordered field including R. Theorem 5 is intrinsically
an integer modular-arithmetic theorem over Z. Classical geometric corollaries noted in prose invoke
standard external bridge steps outside the Lean Z-kernel: real square roots for tangent/chord lengths
6


(Theorems 12, 15), nonzero-denominator division for ratios, centers, and inversive distances (Theorems 7, 9, 10, 11, 16, 17, 18, 21, 23), and trigonometric verification of 1 + 2 tan2 (π/n) for Steiner
chains (Theorem 20). Conversely, we do not claim results on the local-to-global principle for integral
Apollonian packings (cf. [7], where higher reciprocity obstructions are now known to arise) or Poncelet’s
full elliptic-curve closure theorem for general n.
Table 1: Complete 1:1 Verification Matrix matching Theorems 1–26 to the standalone Lean 4.36.0 module (26/26 coreaxiom audited, zero Mathlib).
#

Lean 4.36.0 Theorem Identifier

Domain

Exact Algebraic
Certificate

1
2
3
4

descartes_d2_vieta_involution_and_discriminant

Q2 invariance, Vieta, disc.
Complex Q2 + mixed form
3D Q3 involution + disc.
Cleared (d − 1)2 Qd inv.

5

apollonian_fundamental_mod12_mod24_obstruction

b1 , . . . , b4 ∈ Z
bk , uk , vk ∈ Z
b1 , . . . , b5 ∈ Z
∀N ∈ N, d ∈
Z
a, b, c, d ∈ Z

6
7
8
9
10
11
12
13
14

apollonian_o31_matrix_isometry_and_coxeter_gram

complex_descartes_and_mixed_bilinear_invariance
soddy_d3_sphere_involution_and_discriminant
all_d_soddy_gosset_cleared_involution

all_d_darboux_polyspherical_inversive_distance
all_d_lie_sphere_oriented_contact_null_cone
all_d_sphere_inversion_distance_and_cross_ratio
mobius_complex_cross_ratio_invariance
all_d_apollonius_orthogonal_circle_pencil
complex_ptolemy_euler_sos_and_concyclic_iff
concyclic_four_by_four_det_equals_im_cross_ratio
casey_four_by_four_tangent_determinant_heron_factoriza

∀N ∈ N
∀d ∈ N
∀d ∈ N
∀d ∈ N
Z[i]8
∀d ∈ N
Z[i]4
(Z2 )4
tij ∈ Z

Parity + closed mod-12/24
FSM
Q2D = 4I4 , BQD , Gram inv.
O(d + 1, 1) L = 4r2 , BL iff
O(d + 1, 2) null + contact iff
Cleared R4 nx ny ∥x − y∥2
∆2 cross-ratio scaling
−k 2 (1 − k 2 )(dCB − dCA )
Ptolemy–Euler + Im = 0 iff
det4 = Im(uv̄)
det(T ) = −(a + b + c) · · ·

tion

15
16
17
18
19
20

casey_rational_stereographic_tangent_theorem

21
22
23

ford_circle_farey_tangency_and_mediant_descartes

24
25
26

radical_axis_concurrence_and_coaxal_power_pencil

miquel_four_circle_cross_ratio_product_identity
pappus_arbelos_chain_all_n_tangency_and_height_law
archimedes_twin_circles_equal_radius_and_altitude
soddy_hexlet_period_six_and_opposite_sum_conservation
steiner_porism_rational_inversive_closures_n3_n4_n6

euler_chapple_and_fuss_n4_bicentric_sos
fuss_n6_bicentric_hexagon_exact_bound

all_d_power_of_point_and_orthogonal_circle_criterion
ptolemaic_cayley_menger_six_edge_identity

R, rk , sk ∈ Z
Z[i]8
∀a, b, n ∈ Z
a, b ∈ Z
A, B, C, h1 , h2
R, r, d ∈ Z
pk , qk ∈ Z
R > 0, r, d
R, r, d, u, v ∈
Z
Z13
∀d ∈ N
(Z2 )4

Vertex-factored t2ij + Euler
Core cancel + CR product
Outer, inner, Cn ∼ Cn+1
2 = ab
Equal rA + yL2 + yR
Q3 inv., period 6, 2S sums
n = 3, 4, 6 closures +
R = 3r
Farey iff + mediant Q2 = 0
2r ≤ R & 2r2 ≤ R2 iff
Pos-coeff 4r2 ≤ 3R2 iff
Linear axis, Monge, coaxal
All-d Stewart + orth. power
5 × 5 det(CM4 ) = 0

Acknowledgments and Verification Provenance. This research was directed by Lluis Eriksson
using Google Antigravity agentic workflows for algebraic synthesis, Lean 4.36.0 proof engineering, and
symbolic validation. All 26 theorems are independently machine-checked by the standalone Lean 4.36.0
kernel (-DwarningAsError=true) and by the zero-float SymPy/pytest artifact suite archived at https:
//github.com/lluiseriksson/exact-apollonian-descartes-soddy-ptolemy-casey-inversive
-geometry.

7


References
[1] John Casey. On the equations and properties: (1) of the system of circles touching three circles
in a plane; (2) of the system of spheres touching four spheres in space; (3) of the system of circles
touching three circles on a sphere; (4) of the system of conics inscribed to a conic, and touching
three inscribed conics in a plane. Proceedings of the Royal Irish Academy, 9:396–423, 1866.
[2] Thomas E. Cecil. Lie Sphere Geometry: With Applications to Submanifolds. Universitext. Springer,
New York, 2nd edition, 2008.
[3] Harold Scott MacDonald Coxeter. The problem of Apollonius. The American Mathematical
Monthly, 75(1):5–15, 1968.
[4] Gaston Darboux. Sur les relations entre les groupes de points, de cercles et de sphères dans le plan
et dans l’espace. Annales Scientifiques de l’École Normale Supérieure (2e série), 1:323–392, 1872.
[5] René Descartes. Letter to Princess Elisabeth of Bohemia, November 1643. In Charles Adam and
Paul Tannery, editors, Œuvres de Descartes, volume 4, pages 37–42. Léopold Cerf, Paris, 1901.
Original correspondence dated November 1643.
[6] Lester R. Ford. Fractions. The American Mathematical Monthly, 45(9):586–601, 1938.
[7] Elena Fuchs and Katherine Sanden. Some experiments with integral Apollonian circle packings.
Experimental Mathematics, 20(4):380–399, 2011.
[8] Nikolaus Fuss. De polygonis symmetrice irregularibus circulo simul inscriptis et circumscriptis.
Nova Acta Academiae Scientiarum Imperialis Petropolitanae, 13:166–189, 1802. Presented to the
St. Petersburg Academy in 1798.
[9] Thorold Gosset. The kiss precise. Nature, 139(3506):62, 1937.
[10] Ronald L. Graham, Jeffrey C. Lagarias, Colin L. Mallows, Allan R. Wilks, and Catherine H. Yan.
Apollonian circle packings: Number theory. Journal of Number Theory, 100(1):1–45, 2003.
[11] Jeffrey C. Lagarias, Colin L. Mallows, and Allan R. Wilks. Beyond the Descartes circle theorem.
The American Mathematical Monthly, 109(4):338–361, 2002.
[12] Sophus Lie. Ueber Complexe, insbesondere Linien- und Kugel-Complexe, mit Anwendung auf die
Theorie partieller Differential-Gleichungen. Mathematische Annalen, 5:145–256, 1872.
[13] Auguste Miquel. Théorèmes de géométrie. Journal de Mathématiques Pures et Appliquées, 3:485–
487, 1838.
[14] Daniel Pedoe. Geometry: A Comprehensive Course. Dover Publications, New York, 1988.
[15] Frederick Soddy. The hexlet. Nature, 138(3501):958, 1936.
[16] Frederick Soddy. The kiss precise. Nature, 137(3477):1021, 1936.
[17] Frederick Soddy. The bowl of integers and the hexlet. Nature, 139:77–79, 1937.
[18] Jakob Steiner. Einige geometrische Betrachtungen. Journal für die reine und angewandte Mathematik, 1:161–184, 252–288, 1826.
[19] John B. Wilker. Inversive geometry. In Chandler Davis, Branko Grünbaum, and F. A. Sherk,
editors, The Geometric Vein: The Coxeter Festschrift, pages 379–442. Springer, New York, 1981.

8

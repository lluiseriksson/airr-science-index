# Exact Polar-Dual Volumes, Santalo Points and Isotropic Thresholds for Birkhoff-Type Polytopes and Spectrahedra

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5DT5G81ESE9VZS88/](https://airr.science/papers/ARR-2026-5DT5G81ESE9VZS88/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5DT5G81ESE9VZS88/ARR-2026-5DT5G81ESE9VZS88-v1.pdf](https://airr.science/papers/ARR-2026-5DT5G81ESE9VZS88/ARR-2026-5DT5G81ESE9VZS88-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5DT5G81ESE9VZS88` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c9v2
- **AIRR-RATING-1.4 Screening:** 5.20/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265dt5g81ese9vzs88.v1](https://n2t.net/ark:/77985/a1arr20265dt5g81ese9vzs88.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Polar-Dual Volumes, Santalo Points and Isotropic Thresholds for Birkhoff-Type Polytopes and Spectrahedra. AIRR.SCIENCE, ARR-2026-5DT5G81ESE9VZS88 (v1). https://airr.science/papers/ARR-2026-5DT5G81ESE9VZS88/

```bibtex
@article{arr_2026_5dt5g81ese9vzs88,
  author  = {Lluis Eriksson},
  title   = {{Exact Polar-Dual Volumes, Santalo Points and Isotropic Thresholds for Birkhoff-Type Polytopes and Spectrahedra}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5DT5G81ESE9VZS88 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5DT5G81ESE9VZS88/},
}
```

## Abstract

We study seven sets of d d doubly stochastic type (five of them convex): the Birkhoff polytope B_d, the alternating-sign-matrix polytope ASM_d, the symmetric Birkhoff polytope B_d^sym, the involution polytope I_d = \P S_d: P^2 = I\, the spectrahedron PSD_d^sym of positive semidefinite symmetric doubly stochastic matrices, and the symmetric unistochastic and orthostochastic sets U_d^sym, O_d^sym. For the low-dimensional cases B_3^sym, I_3 (3D), B_3, ASM_3 (4D) and I_4, B_4^sym (6D) we give closed forms for the volume of the polar body (K - z)^ along the symmetry axis, the resulting Santal\'o points and Mahler products, and the volume _3(PSD_3^sym) = (3 - 2 2)/27. The derivations are analytic and short. They rest on two structural observations, both elementary: I_4 and ASM_3 are (up to a unimodular map) _1-type sums of three, respectively two, unit squares, so the support-function (Laplace) integral for the polar volume factorizes; and B_4^sym, B_3 differ from these by cuts at simple vertices, whose effect on polar volume is a single explicit simplex. We obtain, for instance, t^*(I_4) = (3 - 3)/6 and M_S(I_4) = 209/150 + 181 3/225; the value M_S(B_3) = 243/32 is, as we explain, immediate from the classical free-sum structure of B_3. Along the isotropic line (1 - dt)I_d + tJ_d we determine the exact thresholds of B_d^sym, PSD_d^sym and I_d for all d 3 (with a parity dichotomy for I_d) and of U_3^sym, and give explicit witnesses showing that U_d^sym, O_d^sym are incomparable with PSD_d^sym and I_d for every d 3. An accompanying artifact contains an exact-rational Python checker, a numerical test suite, and a Lean~4 file that certifies the integer-polynomial identities used in the proofs (and nothing more).

## Full Text

AIRR.SCIENCE · ARR-2026-5DT5G81ESE9VZS88 v1 [Mathematics] 19 Dec 2026

Exact Polar-Dual Volumes, Santaló Points and
Isotropic Thresholds for Birkhoff-Type Polytopes and
Spectrahedra
Lluis Eriksson
editor@airr.science
December 2026

Abstract
We study seven sets of d × d doubly stochastic type (five of them convex): the Birkhoff polytope Bd , the alternating-sign-matrix polytope ASMd , the symmetric Birkhoff polytope Bdsym , the
involution polytope Id = conv{P ∈ Sd : P 2 = I}, the spectrahedron PSDsym
of positive semidefd
inite symmetric doubly stochastic matrices, and the symmetric unistochastic and orthostochastic
sets Udsym , Odsym . For the low-dimensional cases B3sym , I3 (3D), B3 , ASM3 (4D) and I4 , B4sym
(6D) we give closed forms for the volume of the polar body (K −z)◦ along the symmetry axis, the
resulting Santaló points and Mahler products, and the volume Vol3 (PSDsym
3 ) = (3 − 2 ln 2)/27.
The derivations are analytic and short. They rest on two structural observations, both elementary: I4 and ASM3 are (up to a unimodular map) ℓ1 -type sums of three, respectively two, unit
squares, so the support-function (Laplace) integral for the polar volume factorizes; and B4sym ,
B3 differ from these by cuts at simple vertices, whose
√ effect on polar volume is a single√explicit
simplex. We obtain, for instance, t∗ (I4 ) = (3 − 3)/6 and MS (I4 ) = 209/150 + 181 3/225;
the value MS (B3 ) = 243/32 is, as we explain, immediate from the classical free-sum structure
of B3 . Along the isotropic line (1 − dt)Id + tJd we determine the exact thresholds of Bdsym ,
PSDsym
and Id for all d ≥ 3 (with a parity dichotomy for Id ) and of U3sym , and give explicit
d
witnesses showing that Udsym , Odsym are incomparable with PSDsym
and Id for every d ≥ 3. An
d
accompanying artifact contains an exact-rational Python checker, a numerical test suite, and a
Lean 4 file that certifies the integer-polynomial identities used in the proofs (and nothing more).

1

Introduction, Prior Work, and Scope of the Contribution

The Birkhoff polytope Bd of d × d doubly stochastic matrices has the permutation matrices as
vertices [6, 26]. Its symmetric slice Bdsym = {B ∈ Bd : B = B T } is not integral: Katz [15] and Cruse
[9] showed that its extreme points are the matrices 21 (P + P T ) with P a permutation matrix whose
cycles of length at least 3 are all odd. Cutting off the fractional vertices by Edmonds’ odd-set
inequalities [10] gives the involution (matching-with-loops) polytope Id = conv{P ∈ Sd : P 2 =
I} ⊆ Bdsym , with strict inclusion for d ≥ 3. We also consider the alternating-sign-matrix polytope
ASMd ⊋ Bd [20, 3, 25]; the spectrahedron PSDsym
= {B ∈ Bdsym : B ⪰ 0}; and the unistochastic
d
2 ) : O ∈ O(d)} [13, 1, 5], with
and orthostochastic sets Ud = {(|Uij |2 ) : U ∈ U (d)}, Od = {(Oij
sym
sym
sym
sym
Ud = Ud ∩ Bd and Od = Od ∩ Bd .
For a convex body K ⊂ Rn and z ∈ int K, the polar of K about z is (K − z)◦ = {y : ⟨y, x − z⟩ ≤
1 ∀x ∈ K}. The map z 7→ Vol((K − z)◦ ) is strictly convex on int K and has a unique minimizer, the
Santaló point s(K) [24, 17]; the Mahler (volume) product is MS (K) = Vol(K) Vol((K − s(K))◦ ),
an affine invariant [16, 24, 7]. Volume products of polytopes have a substantial literature, including
the Mahler conjecture for polytopes with few vertices [18], for unconditional bodies [23, 19], for
zonoids [22], and in dimension three [14]; see the survey [11].
What is and is not new. The combinatorics of all polytopes considered here is classical. Several
of our numerical values follow immediately from known structure, and we say so explicitly:
1


• B3 is the free sum of the triangle of even permutation matrices and the triangle of odd permutation matrices, which lie in complementary 2-planes through the barycenter J3 /3 (see e.g.
k! l!
[8]). Since (K ⊕ L)◦ = K ◦ × L◦ and Vol(K ⊕ L) = (k+l)!
Vol(K) Vol(L) [11], one gets at once
MS (B3 ) = 2!4!2! ·


27 2
= 243
4
32 (Remark 5.2).

• I4 and ASM3 are ℓ1 -type sums of unit squares (Lemma 2.2); this structure is what makes their
polar volumes computable in closed form, and we use it as the main tool rather than presenting
the formulas as surprising.
We were not able to find in the literature the explicit polar-volume functions along the symmetry axes, the Santaló points and Mahler products of B3sym , ASM3 , I4 and B4sym , the value of
Vol3 (PSDsym
3 ), or the collected isotropic thresholds of Section 6; but we make no stronger priority
claim than that. Our contribution is a uniform, short, fully analytic derivation of these quantities
together with an exact-arithmetic artifact. Table 1 summarizes the relation to prior work.
Table 1: Relation to prior work. “Immediate” marks results that follow at once from the cited
structure.
Reference

Known result used

This paper

[6, 26, 8]

Vertices of Bd ; B3 is a free sum
of two triangles.

[10, 15, 9]

Half-integral vertices of Bdsym ;
odd-set facets of Id .

[20, 3, 25]

Facets of ASMd (partial-sum
inequalities).

[13, 1, 5]

Orthostochastic and
unistochastic matrices; for
d = 3, O3 ⊊ U3 ⊊ B3 and the
triangle (“chain-link”) criterion.
Santaló point;
Laplace-transform formula for
polar volume; volume products
of polytopes.

MS (B3 ) = 243/32 (immediate); polar
volume of B3 along the D4 axis
(Thm. 5.1).
ℓ1 -sum description of I4 ; polar
volumes, Santaló points and Mahler
products of I4 , B4sym , B3sym ; isotropic
parity dichotomy for Id .
ASM3 is unimodularly an ℓ1 -sum of
two squares; Vol4 = 1/6; polar volume
and cubic Santaló equation.
Isotropic d = 3 threshold t = 4/9
(immediate from the chain-link
criterion); incomparability witnesses for
all d ≥ 3; Vol3 (PSDsym
3 ).
Applied to the bodies above; no new
general inequality is claimed.

[24, 17, 18, 11]

2

Tools: Laplace Formula, ℓ1 -Sums of Squares, and Vertex Cuts

All polar volumes in this paper are computed with the following four lemmas. Throughout, P ⊂ Rn
is a full-dimensional polytope P = {x : ⟨ui , x⟩ ≤ ci , i ∈ F } with irredundant facets, and for
z ∈ int P we write hi (z) = ci − ⟨ui , z⟩ > 0 for the facet slacks.
Lemma 2.1 (Laplace formula). If RK is a convex body with 0 ∈ int K and Rsupport function hK (y) =
1
−hK (y) dy. Likewise Vol(K) = 1
−∥x∥K dx with ∥ · ∥
maxx∈K ⟨y, x⟩, then Vol(K ◦ ) = n!
K
Rn e
n! Rn e
the gauge of K.
Proof. hK is positively 1-homogeneous and {hK ≤ r} = rK ◦ , so e−hK = 0∞ e−r d(rn Vol(K ◦ )) =
n! Vol(K ◦ ). The second identity is the same computation with {∥x∥K ≤ r} = rK.
R

R

Lemma 2.2 (ℓ1 -sums of unit squares). For m ≥ 1 let Sk ⊂ R2m be the unit square in the coordinates
(x2k−1 , x2k ) and Qm = conv(S1 ∪ · · · ∪ Sm ). Then:
m
(i) Qm = {x ∈ R2m
k=1 max(x2k−1 , x2k ) ≤ 1}. Its vertices are 0, the 2m unit vectors and the
≥0 :
m vectors e2k−1 + e2k ; its facets are the 2m nonnegativity constraints and the 2m “transversal”
P
constraints k xjk ≤ 1, jk ∈ {2k − 1, 2k}.

P

2


(ii) hQm (y) = maxk (y2k−1 )+ + (y2k )+ .


(iii) Vol2m (Qm ) = 2m /(2m)!.
(iv) For 0 < t < 1/m and z = t1,
m
X
m
1
j! tj
.
=
(2m)! t2m j=0 j (1 − mt)j+1

!

Vol2m (Qm − t1)

◦

(1)

Proof. (i) Since 0 ∈ Sk for all k, a point of conv( Sk ) has the form k λk qk with qk ∈ Sk ,
P
λk ≥ 0, k λk ≤ 1. The gauge of Sk on the closed positive quadrant is max(x2k−1 , x2k ), so
P
x = (x(1) , . . . , x(m) ) ≥ 0 lies in Qm if and only if k max(x2k−1 , x2k ) ≤ 1 (take λk equal to the k-th
gauge). Writing max(p, q) ≤ µ as p ≤ µ, q ≤ µ and expanding gives the transversal inequalities.
Every vertex of Qm is a vertex of some Sk , and conversely every listed point is a 0/1 vector in
Qm ⊆ [0, 1]2m , hence a vertex. Each inequality is a facet: xi ≥ 0 is tight at 0 and the 2m − 1 other
unit vectors, and the transversal inequality for (j1 , . . . , jm ) is tight at the 2m linearly independent
vectors ejk , e2k−1 + e2k (k = 1, . . . , m), which lie on a hyperplane avoiding 0; in both cases 2m
affinely independent vertices. (ii) hSk (y) = max(0, y2k−1 , y2k , y2k−1 + y2k ) = (y2k−1 )+ + (y2k )+ ≥ 0,
and the support function of a convex hull P
of a union is the maximum of the support functions. (iii)
m
R
R
− k max(x2k−1 ,x2k )
By Lemma 2.1, (2m)! Vol(Qm ) = R2m e
dx = R2 e− max(p,q) dp dq = 2m . (iv)
S

P

≥0

≥0

Put H(y) = RhQm (y) ≥ 0. By Lemma 2.1 with hQm −z (y) = H(y) − t⟨1, y⟩, and by Tonelli applied
∞
to e−H(y) = H(y)
e−s ds,
(2m)! Vol (Qm − t1)

◦

=

Z

e

t⟨1,y⟩ −H(y)

e

R2m

dy =

Z ∞

−s

e
0

F (s) ds,

F (s) =

Z

et⟨1,y⟩ dy.

{H≤s}

By (ii) the sublevel set {H ≤ s} is the product over k of the planar
sets Rs = {(p, q) : p+ + q+ ≤ s},
R
m
and the integrand factorizes, so F (s) = G(s) with G(s) = Rs et(p+q) dp dq. Splitting Rs by
quadrants:
the quadrant p, q ≤ 0 contributes t−2 ; each of the twoR mixed quadrants contributes
R s tp
s
−1
ts
−2
tu
ts
−2
t
0 e dp = (e −1)t ; the triangle p, q ≥ 0, p+q ≤ s contributes 0 ue du = (e (ts−1)+1)t .
Hence G(s) = ets (1 + ts)/t2 and
(2m)! Vol (Qm − t1)

◦

= t−2m

Z ∞
0

e−(1−mt)s (1 + ts)m ds = t

!
m
X
m
−2m
j

j

j=0

t

j!
,
(1 − mt)j+1

the integral converging exactly when mt < 1.
Lemma 2.3 (Cutting a simple vertex). Let z ∈ int P and let H = {x : ⟨u, x⟩ ≤ c} with z ∈ int H.
Suppose exactly one vertex w of P violates H, and that w is simple, lying on the facets ⟨ui , x⟩ ≤ ci ,
P
i = 1, . . . , n. Put U = (u1 , . . . , un ), δ = ⟨u, w⟩ − c > 0, hu = c − ⟨u, z⟩, and write u = i λi ui . Then
Vol (P ∩ H − z)◦ = Vol (P − z)◦ +


| det U | δ
Q
,
n! hu ni=1 hi (z)

all λi > 0, and the removed cap has volume Vol(P \ H) = δ n /(n! | det U |

(2)

i λi ).

Q

Proof. Let Q = (P − z)◦ = conv{ui /hi : i ∈ F}. Its facets are Fv = {y ∈ Q : ⟨y, v − z⟩ = 1}, one
for each vertex v of P . The polar of H − z is the segment [0, p] with p = u/hu , so (P ∩ H − z)◦ =
conv(Q ∪ {p}). The point p lies beyond Fv if and only if ⟨p, v − z⟩ > 1, i.e. ⟨u, v⟩ > c; so p is
beyond Fw only, and by the beneath-beyond description of conv(Q∪{p}) [12, §5.2], conv(Q∪{p}) =
Q∪conv(Fw ∪{p}) with disjoint interiors. Since w is simple, Fw is the simplex with vertices ui /hi , and
Q
Vol conv(Fw ∪ {0}) = | det U |/(n! i hi ). The distances of 0 and of p from aff Fw = {⟨y, w − z⟩ = 1}
are in the ratio 1 : (⟨p, w − z⟩ − 1), and ⟨p, w − z⟩ − 1 = (⟨u, w⟩ − ⟨u, z⟩ − hu )/hu = δ/hu . This
gives (2). For the cap, use the slack coordinates si = ci − ⟨ui , x⟩, an affine bijection with Jacobian
P
| det U |, in which the tangent cone of P at w is {s ≥ 0} and ⟨u, x⟩ = ⟨u, w⟩ − i λi si . The i-th
3


edge of P at w is the segment {s = σei : 0 ≤ σ ≤ σi } ending at a vertex that satisfies H, i.e.
λi σi ≥ δ > 0; hence λi > 0 and the edge meets {⟨u, x⟩ = c} inside P . Therefore P \ H is the
P
simplex {s ≥ 0,
i λi si < δ} (it lies in the tangent cone, and its vertices lie in P ), with volume
Q
δ n /(n! | det U | i λi ).
Lemma 2.4 (Vertex-cone formula). Triangulating each normal cone Nv = cone{ui : ⟨ui , v⟩ =
ci } into simplicial cones σ spanned by facet normals gives, for every z ∈ int P , Vol((P − z)◦ ) =
Q
1 P P
v
σ⊂Nv | det Uσ |/ i∈σ hi (z), because Fv is the cross-section of Nv by {⟨y, v − z⟩ = 1} and
n!
ui /hi is exactly where the ray through ui meets it. The polytope P is fixed; only the scalars hi (z)
depend on z, so the formula holds on all of int P and is a polynomial of degree n in the reciprocal
slacks. In particular there is no change of combinatorial type along any path in int P , and when the
slacks take only two values τ1 (z), τ2 (z) the polar volume is a homogeneous polynomial of degree n
in (1/τ1 , 1/τ2 ), as in (7) and (8).
Proof. Q = (P − z)◦ is the union of the pyramids conv(Fv ∪ {0}) over its facets Fv , with disjoint
interiors. The cone over Fv from 0 is Nv , and Fv = Nv ∩ {⟨y, v − z⟩ = 1}; for each facet normal
ui of Nv we have ⟨ui , v − z⟩ = ci − ⟨ui , z⟩ = hi (z), so the ray through ui meets aff Fv at ui /hi . A
triangulation of Nv by simplicial cones σ spanned by facet normals therefore induces a triangulation
Q
of conv(Fv ∪ {0}) into the simplices conv({0} R∪ {ui /hi : i ∈ σ}), of volume | det Uσ |/(n! i∈σ hi ).
1
−⟨y,v−z⟩ dy is the exponential integral of a cone
Summing gives the formula. (Equivalently, n!
Nv e
[2], and the formula is Lemma 2.1 split over the normal fan.)

3

The 3D Hierarchy PSDsym
⊊ I3 ⊊ B3sym and the Volume of PSDsym
3
3

Every 3 × 3 symmetric doubly stochastic matrix is determined by its off-diagonal entries (x, y, z):
1−x−y
x
y


x
1−x−z
z
B(x, y, z) = 
,
y
z
1−y−z

(3)

B3sym = {(x, y, z) ≥ 0 : x + y ≤ 1, x + z ≤ 1, y + z ≤ 1}.

(4)





B3sym has 6 facets and 5 vertices: the involutions I3 7→ (0, 0, 0), (12) 7→ (1, 0, 0), (13) 7→ (0, 1, 0),
(23) 7→ (0, 0, 1), and the half-integral vertex 12 (J3 − I3 ) 7→ ( 12 , 12 , 12 ). The involution polytope I3 is
the simplex conv{0, e1 , e2 , e3 }.
Theorem 3.1 (3D polar duals and the volume of PSDsym
3 ).
(a) I3 = B3sym ∩ {x + y + z ≤ 1}, and x + y + z ≤ 1 is equivalent to Tr(B) − 1 = 2(1 − x − y − z) ≥ 0.
Moreover Vol3 (I3 ) = 1/6 and Vol3 (B3sym ) = 1/4.
(b) For z(t) = (t, t, t), 0 < t < 1/2,
Vol3 (B3sym − z(t))◦ =


1 − 3t + 3t2
,
6 t3 (1 − 2t)3


d
8t3 − 11t2 + 6t − 1
Vol3 (B3sym − z(t))◦ =
. (5)
dt
2 t4 (2t − 1)4

The Santaló point of B3sym is (t∗ , t∗ , t∗ ) with t∗ ∈ (0.2839, 0.2840) the unique real root of 8t3 −
11t2 + 6t − 1, and MS (B3sym ) ≈ 8.798557 > MS (I3 ) = 64/9.
(c) PSDsym
= {(x, y, z) ∈ I3 : det B(x, y, z) ≥ 0} with det B = 1 − 2(x + y + z) + 3(xy + yz + zx),
3
and

1 2 ln 2
3 − 2 ln 2
Vol3 PSDsym
= −
=
≈ 0.0597668755.
(6)
3
9
27
27
Proof. (a) The only vertex of B3sym violating x+y +z ≤ 1 is w = ( 12 , 12 , 12 ), so B3sym ∩{x+y +z ≤ 1} =
conv{0, e1 , e2 , e3 } = I3 . The vertex w is simple (tight facets x + y ≤ 1, x + z ≤ 1, y + z ≤ 1), and
(1, 1, 1) = 21 [(1, 1, 0) + (1, 0, 1) + (0, 1, 1)], so Lemma 2.3 with δ = 12 , | det U | = 2, λi = 12 gives a cap
4


1
of volume ( 12 )3 /(3! · 2 · 81 ) = 12
. Equivalently, the cap is the tetrahedron conv{e1 , e2 , e3 , w}: its base
√
√
√
triangle has area 3/2 and w lies at distance ( 32 − 1)/ 3 = 1/(2 3) above the plane x + y + z = 1,
√

1
1
1
giving 13 · 23 · 2√
= 12
. Hence Vol3 (B3sym ) = 16 + 12
= 41 .
3
(b) Put a = 1/t, b = 1/(1 − 2t); the nonnegativity facets have slack t and the three facets
x + y ≤ 1 etc. have slack 1 − 2t. We use Lemma 2.4. The vertex 0 is simple with normals
−e1 , −e2 , −e3 : contribution a3 /6. The vertex w is simple with | det U | = 2: contribution 2b3 /6.
The vertex (1, 0, 0) has the four facet normals −e2 , −e3 , (1, 1, 0), (1, 0, 1), which in cyclic order are
−e2 , −e3 , (1, 1, 0), (1, 0, 1); the diagonal plane through −e2 and (1, 1, 0) splits their cone into the
unimodular cones {−e2 , −e3 , (1, 1, 0)} and {−e2 , (1, 1, 0), (1, 0, 1)}: contribution (a2 b + ab2 )/6, and
likewise for (0, 1, 0) and (0, 0, 1). Summing, Vol3 = (a3 +3a2 b+3ab2 +2b3 )/6 = (a+2b)(a2 +ab+b2 )/6.
Since a + 2b = 1/(t(1 − 2t)) and a2 + ab + b2 = (1 − 3t + 3t2 )/(t2 (1 − 2t)2 ), (5) follows; the
derivative is a direct computation. (Cross-check for t < 31 : I3 is a simplex with Vol3 ((I3 − z(t))◦ ) =
(a3 + 3a2 /(1 − 3t))/6, and Lemma 2.3 applied to B3sym ∩ {x + y + z ≤ 1} = I3 with the data of (a)
and hu = 1 − 3t gives Vol3 ((I3 − z(t))◦ ) − Vol3 ((B3sym − z(t))◦ ) = 1/(6(1 − 3t)(1 − 2t)3 ), in agreement
with (5).) The coordinate permutations are symmetries of B3sym (simultaneous permutation of rows
and columns), and the Santaló point is fixed by every affine symmetry, so it lies on the fixed line
{(t, t, t)}; the restriction of the strictly convex function z 7→ Vol((K − z)◦ ) to this line has a unique
critical point, the unique root of 8t3 − 11t2 + 6t − 1 in (0, 21 ) (the cubic is increasing, as its derivative
24t2 −22t+6 has negative discriminant). For the simplex I3 , MS = (n+1)n+1 /(n!)2 = 44 /36 = 64/9.
(c) Since B1 = 1, the eigenvalues of B are 1, λ1 , λ2 with λ1 + λ2 = Tr(B) − 1 and λ1 λ2 = det B;
so B ⪰ 0 if and only if x + y + z ≤ 1 and det B ≥ 0. Put s = x + y + z ∈ [0, 1]. The identity
(x − 3s )2 + (y − 3s )2 + (z − 3s )2 = 23 (1 − s)2 − 23 det B shows that the slice {x + y + z = s} of
sym
of the equilateral triangle ∆(s) = p
{x, y, z ≥ 0, x + y + z = s} (inradius
PSD
√ 3 is the intersection
p
s/ 6, circumradius 2/3 s) with the disk of radius R(s) = 2/3(1 − s) about its center. With
dV = √13 Area(s) ds there are three regimes:

• 0 ≤ s ≤ 12 : R(s) ≥

R 1/2

2

1
2/3 s, the disk contains ∆(s), and V1 = 0 s2 ds = 48
.
√
√
R1
2 ds = 2 3 π .
√
• 23 ≤ s ≤ 1: R(s) ≤ s/ 6, the disk lies in ∆(s), and V3 = 32π
(1
−
s)
729
3 2/3

p

√

6
• 12 ≤ s ≤ 23 : the disk minus three congruent circular caps of half-angle arccos u, u = s/
R(s) =
s
1
2u
2
2
2(1−s) ∈ [ 2 , 1]. Substituting s = 1+2u , (1 − s) ds = (1+2u)4 du,
√

Z 1
π − 3 arccos u − u 1 − u2
4
du.
V2 = √
(1 + 2u)4
3 3 1/2
√
2
Integrating arccos u (1 + 2u)−4 by parts and substituting u = 1−y
, y ∈ [0, 1/ 3], reduces the
1+y 2
remaining integrals to
√
√
Z 1/√3 2
Z 1/√3
3(8 ln 2 − 3)
3(51 − 64 ln 2)
2(1 + y 2 )2
8y (1 − y 2 )
dy =
,
dy =
,
2
3
2
4
(3 − y )
72
(3 − y )
1728
0
0
√

3π
13
ln 2
and collecting terms gives V2 = 144
− 2 27
− 2 729
.
1
13
ln 2
ln 2
The π-terms cancel and V1 + V2 + V3 = 48
+ 144
− 2 27
= 91 − 2 27
.

4

6D: I4 ⊊ B4sym

Symmetric 4 × 4 doubly stochastic matrices are parametrized by the off-diagonal entries xe = Bij ,
P
e = {i, j} ∈ E(K4 ). B4sym has 10 facets (xe ≥ 0 and the four star constraints e∋v xe ≤ 1) and
14 vertices: the 10 involutions of S4 and the four half-integral vertices wT (xe = 12 for the three
edges of a triangle T , 0 otherwise). I4 is obtained by adding the four triangle (odd-set) inequalities
P
x(T ) = e⊂T xe ≤ 1; it has 10 vertices and 14 facets [10].
5


√
Figure 1: (a) Three-regime slicing of PSDsym
along s = x + y + z; the ±2 3π/729 contributions of
3
Regimes II and III cancel. (b) Polar volumes of B3sym and I3 along z(t) = (t, t, t).
I4 as an ℓ1 -sum of three squares. The six edges of K4 split into the three perfect matchings
{12, 34}, {13, 24}, {14, 23}. Ordering coordinates as (x12 , x34 , x13 , x24 , x14 , x23 ), the vertices of I4
(the matchings of K4 : the empty one, 6 single edges, 3 perfect matchings) are exactly the vertices of
Q3 in Lemma 2.2(i). Hence I4 = Q3 = {x ≥ 0 : max(x12 , x34 ) + max(x13 , x24 ) + max(x14 , x23 ) ≤ 1};
its 8 transversal facets are the 4 star and the 4 triangle constraints.
Theorem 4.1 (6D polar volumes and the Santaló point of I4 ). Let z(t) = t1 ∈ R6 , 0 < t < 1/3,
and a = 1/t, b = 1/(1 − 3t).
(a) Vol6 (I4 ) = 1/90 and Vol6 (B4sym ) = 1/72; each of the four triangle inequalities removes a simplex
cap of volume 1/1440.
(b) The polar volumes are
a2 (a + 3b)(a3 + 3a2 b + 6ab2 + 6b3 )
1 − 6t + 15t2 − 12t3
=
,
720
720 t6 (1 − 3t)4

1 − 6t + 15t2 − 16t3
a2 (a + 3b)(a3 + 3a2 b + 6ab2 + 2b3 )
Vol6 (B4sym − z(t))◦ =
=
,
720
720 t6 (1 − 3t)4
Vol6 (I4 − z(t))◦ =


(7)
(8)

both homogeneous of degree 6 in (a, b), and their difference is
Vol6 (I4 − z(t))◦ − Vol6 (B4sym − z(t))◦ =


2

4
720 t3 (1 − 3t)4

=

1
180 t3 (1 − 3t)4

.

(9)

2

−4t+1)
d
(c) dt
, and the Santaló point and Mahler product of I4 are
Vol6 ((I4 − z(t))◦ ) = (6t −6t+1)(7t
120 t7 (3t−1)5

√
3− 3
t (I4 ) =
≈ 0.211325,
6

√
209 181 3
MS (I4 ) =
+
≈ 2.786672.
150
225

∗

(10)

For B4sym the derivative numerator is the quartic 56t4 − 68t3 + 37t2 − 10t + 1 (irreducible over
Q, though this is not used), whose unique root in (0, 13 ) is t∗ ≈ 0.218298 ∈ (0.2182, 0.2183), and
MS (B4sym ) ≈ 2.998172.
Proof. (b) for I4 . The coordinate permutation above preserves volume and fixes the point t1. Hence
Lemma 2.2(iv), applied with m = 3 and κ = 1 − 3t, gives
Vol6 (I4 − z(t))◦ =


1 1
3t
6t2 6t3  κ3 + 3tκ2 + 6t2 κ + 6t3
+
+
+ 4 =
,
720 t6 κ κ2
κ3
κ
720 t6 κ4
6


and κ3 + 3tκ2 + 6t2 κ + 6t3 = 1 − 6t + 15t2 − 12t3 . In terms of a, b this reads (a6 b + 3a5 b2 + 6a4 b3 +
6a3 b4 )/720 = a3 b (a3 + 3a2 b + 6ab2 + 6b3 )/720, and since κ + 3t = 1 means a + 3b = ab, this equals
the degree-6 form a2 (a + 3b)(a3 + 3a2 b + 6ab2 + 6b3 )/720 in (7). (For example, at t = 1/6 both sides
equal 1872/5.)
(b) for B4sym and (9). Let T1 , . . . , T4 be the four triangles, P0 = B4sym and Pk = Pk−1 ∩ {x(Tk ) ≤
1}, so P4 = I4 . We apply Lemma 2.3 to each step. The vertex wTk is the only vertex of Pk−1 violating
x(Tk ) ≤ 1: involutions satisfy it (a matching has at most one edge in a triangle); x(Tk )(wTj ) = 21 for
j ̸= k (two triangles of K4 share exactly one edge); and every vertex of Pk−1 created by an earlier
cut lies on some {x(Tj ) = 1}, j < k, where x(Tk ) ≤ 1 follows from the identity x(Tj ) + x(Tk ) =
star(i) + star(i′ ) for the shared edge {i, i′ } and the star constraints. Moreover wTk satisfies the
earlier cuts strictly, so it is still a simple vertex of Pk−1 with the same six tight facets: the three
constraints xe ≥ 0 for the edges leaving Tk (slack t) and the three star constraints at the vertices
of Tk (slack
 1 − 3t). For T = {1, 2, 3}, eliminating the columns −e14 , −e24 , −e34 reduces det U to
110
det 1 0 1 = −2; further u = 1T = 21 (star1 + star2 + star3 ) + 21 (−e14 − e24 − e34 ), so λi = 12 , and
011

δ = 32 − 1 = 12 , hu = 1 − 3t. Each step therefore adds
2 · 12
1
=
3
3
3
720 (1 − 3t) t (1 − 3t)
720 t (1 − 3t)4
to the polar volume, which gives (9), and (8) follows by subtraction: the numerators differ by 4t3 ,
and in (a, b) form the excess is 4a3 b4 /720 = a2 (a + 3b) · 4b3 /720, using ab = a + 3b again.
(a) By Lemma 2.2(iii), Vol6 (I4 ) = 23 /6! = 1/90. By Lemma 2.3 each cap has volume ( 12 )6 /(6! ·
2 · ( 21 )6 ) = 1/1440, and the caps are disjoint (by the identity above, x(Tj ) > 1 forces x(Tk ) < 1 on
1
4
1
B4sym ). Hence Vol6 (B4sym ) = 90
+ 1440
= 72
.
(c) Differentiating (7) gives the numerator 42t4 −66t3 +37t2 −10t+1 = (6t2 −6t+1)(7t2 −4t+1),
and 7(7t2 − 4t + 1) = (7t − 2)2 + 3 > 0. The group S4 acts on I4 and B4sym by permuting edges, and
its fixed subspace in R6 is the line R1; hence both Santaló points lie on {t1}, where
√ they are the
unique critical points of the strictly convex restrictions. For I4 this is the root (3 − 3)/6 ∈ (0, 13 )
√
√
181 3
1
of 6t2 − 6t + 1 (the other root exceeds 13 ). Evaluating 90
·(7) at t∗ in Q( 3) gives 209
+
150
225 . For
B4sym the derivative of (8) is (56t4 − 68t3 + 37t2 − 10t + 1)/(120t7 (3t − 1)5 ); the quartic has exactly
two real roots, ≈ 0.2183 and ≈ 0.3988, and a sign change in (0.2182, 0.2183).

5

4D: B3 ⊊ ASM3

Matrices with all row and column sums 1 form a 4-dimensional affine space, which we coordinatize
by (b11 , b12 , b21 , b22 ). For n = 3 the partial-sum inequalities defining ASM3 [3, 25] reduce to nonnegativity of the eight
entries, so ASM3 has 8 facets and 7 vertices: the six permutation
 0 1boundary

0
matrices and A = 1 −1 1 7→ (0, 1, 1, −1); and B3 = ASM3 ∩ {b22 ≥ 0}. The dihedral group D4
0 1 0
of the 3 × 3 grid acts on both polytopes; its fixed set is the line of matrices with equal corners a,
equal edge entries 1 − 2a and center 4a − 1:
z(a) = (a, 1 − 2a, 1 − 2a, 4a − 1),

(11)

which lies in int ASM3 for a ∈ (0, 12 ) and in int B3 for a ∈ ( 41 , 21 ).
ASM3 as an ℓ1 -sum of two squares. The corner coordinates (b11 , b33 , b13 , b31 ) are obtained from
(b11 , b12 , b21 , b22 ) by an affine map of determinant ±1 (e.g. b13 = 1 − b11 − b12 , b31 = 1 − b11 − b21 ,
b33 = b11 + b12 + b21 + b22 − 1), and the edge and center entries are b12 = 1 − b11 − b13 , etc., and
b22 = b11 + b13 + b31 + b33 − 1. In corner coordinates the eight facets of ASM3 read: corners
≥ 0, and c + c′ ≤ 1 for each pair of corners sharing a side of the grid. These pairs are the edges
of the 4-cycle (equivalently K2,2 ) with sides {b11 , b33 } and {b13 , b31 }, so ASM3 ∼
= Q2 = {c ≥ 0 :
max(b11 , b33 ) + max(b13 , b31 ) ≤ 1}, with A 7→ 0, the identity and the anti-diagonal permutation
7


mapped to e1 + e2 and e3 + e4 , and the remaining permutations to unit vectors. The point z(a)
maps to a1.
Theorem 5.1 (4D polar volumes of ASM3 and B3 ).
(a) Vol4 (ASM3 ) = 1/6 and Vol4 (B3 ) = 1/8; the inequality b22 ≥ 0 removes a simplex of volume
1/24.
(b) For 0 < a < 21 ,

d
5a3 − 7a2 + 5a − 1
Vol4 (ASM3 − z(a))◦ =
.
da
6 a5 (2a − 1)4
(12)
∗
∗
The Santaló point of ASM3 is z(a ) with a ≈ 0.297681 ∈ (0.2976, 0.2977) the unique real root
of 5a3 − 7a2 + 5a − 1, and MS (ASM3 ) ≈ 7.767048.

Vol4 (ASM3 − z(a))◦ =


1 − 2a + 2a2
,
24 a4 (1 − 2a)3

(c) For 14 < a < 21 ,
Vol4 (B3 − z(a))◦ =


1 − 2a + 2a2
1
1
+
=
,
24 a4 (1 − 2a)3 24 a4 (4a − 1)
12 a2 (1 − 2a)3 (4a − 1)

(13)

minimized at a = 13 (the barycenter J3 /3), where Vol4 (B3◦ ) = 243/4 and MS (B3 ) = 243/32 <
MS (ASM3 ).
Proof. (a), (b) By Lemma 2.2 with m = 2 (the unimodular map preserves volumes of bodies and
of their polars), Vol4 (ASM3 ) = 22 /4! = 1/6 and, with κ = 1 − 2a,
Vol4 (ASM3 − z(a))◦ =


1  1 2a 2a2  κ2 + 2aκ + 2a2
1 − 2a + 2a2
+
+
=
=
.
24 a4 κ κ2
κ3
24 a4 κ3
24 a4 (1 − 2a)3

The derivative is a direct computation. The Santaló point lies on the D4 -fixed line, and 5a3 − 7a2 +
5a − 1 is increasing (its derivative 15a2 − 14a + 5 has negative discriminant) with a sign change
in (0.2976, 0.2977). (c) The only vertex of ASM3 with b22 < 0 is A, which in corner coordinates
is the origin, a simple vertex with tight facets ci ≥ 0; so U = −I, | det U | = 1, all slacks hi = a.
P
P
The cut b22 ≥ 0 reads − i ci ≤ −1: u = −1 = i 1 · (−ei ), λi = 1, δ = 1, hu = 4a − 1.
Lemma 2.3 gives the added polar volume 1/(24a4 (4a − 1)) and the cap volume 1/4! = 1/24, whence
1
Vol4 (B3 ) = 61 − 24
= 18 . The sum in (13) simplifies because (4a − 1)(1 − 2a + 2a2 ) + (1 − 2a)3 = 2a2 .
1 1
6
4
On ( 4 , 2 ) the logarithmic derivative of (13) is − a2 + 1−2a
− 4a−1
, which vanishes only at a = 13 ;
1
4
1 243
243
there 12 · 19 · 27
· 13 = 243
, so Vol4 (B3◦ ) = 243
4 and MS (B3 ) = 8 · 4 = 32 .
Remark 5.2 (Free-sum check of 243/32). Let ∆+ , ∆− be the triangles of even and odd 3 × 3 permutation matrices. Both have centroid J3 /3, and the linear spans of ∆± − J3 /3 are complementary
(indeed orthogonal for the trace inner product) 2-planes, so B3 −J3 /3 = (∆+ −J3 /3)⊕(∆− −J3 /3) is a
k! l!
free sum. The polar of a free sum is the product of the polars, and Vol(K⊕L) = (k+l)!
Vol(K) Vol(L),
k! l!
so M(K ⊕ L) = (k+l)!
M(K)M(L) [11]. With M(triangle about its centroid) = 27/4, this gives
1 729
243
MS (B3 ) = 6 · 16 = 32 directly. The content of Theorem 5.1(c) beyond this value is the whole
function (13) along the D4 axis.

6

Isotropic Thresholds for All d ≥ 3 and Unistochastic Incomparability

For d ≥ 3 consider the Sd -invariant line
Bd (t) = 1 − (d − 1)t Id + t(Jd − Id ) = (1 − dt)Id + tJd .


(14)

The sets Bdsym , PSDsym
and Id are convex and contain Bd (0) = Id , so their intersections with the
d
ray {Bd (t) : t ≥ 0} are intervals [0, tmax ]. The sets Udsym and Odsym are in general not convex; for
d = 3 the interval property of U3sym on this ray is proved directly in Theorem 6.2(a).
8


sym
◦
Figure
along t1, with t∗ (I4 ) =
√ 2: (a) Mahler curves Vol(K) Vol((K − z(t)) ) of I4 and B4
(3 − 3)/6. (b) Mahler curves of B3 and ASM3 along the D4 axis; the minimum 243/32 for B3 is
at a = 1/3.

Theorem 6.1 (Isotropic thresholds). Let d ≥ 3.
1
], and Bd (t) ∈ PSDsym
if and only if t ∈ [0, d1 ].
(a) Bd (t) ∈ Bdsym if and only if t ∈ [0, d−1
d

(b) If d = 2m + 1 is odd, Bd (t) ∈ Id if and only if t ∈ [0, d1 ]. If d = 2m is even, Bd (t) ∈ Id if and
1
only if t ∈ [0, d−1
].
(c) The half-integral vertex C (d) = 12 (J3 − I3 ) ⊕ Id−3 of Bdsym violates its triangle inequality ( 23 > 1),
has eigenvalue − 12 , and is not unistochastic.
Proof. (a) The spectrum of (1−dt)Id +tJd is {1, (1−dt)(d−1) }; entrywise nonnegativity is 1−(d−1)t ≥
0. (b) Let d = 2m + 1. Every involution, viewed as
a matching of Kd , has at most m edges, so
P
2m+1
x
≤
m
is
valid
on
I
;
at
B
(t)
it
reads
t
≤ m, i.e. t ≤ d1 . Conversely Bd ( d1 ) = d1 Jd is
d
d
i<j ij
2
the average of the d reflections of a regular d-gon (each fixes one vertex and pairs the others; every
vertex is fixed by exactly one reflection and every pair of vertices is swapped by exactly one). For
d = 2m, the circle-method 1-factorization of K2m (round r = 0, . . . , 2m − 2 pairs r with 2m − 1
and r − k with r + k modulo 2m − 1, k = 1, . . . , m − 1) gives 2m − 1 fixed-point-free involutions
1
1
whose average is 2m−1
(J2m − I2m ) = B2m ( 2m−1
). Convexity and (a) give both claims. (c) The
(d)

characteristic polynomial is (x − 1)d−2 (x + 12 )2 . If |Uij |2 = Cij for a unitary U , rows 1 and 2 have
P
exactly one column (column 3) where both are nonzero, so | k U1k U2k | = |U13 ||U23 | = 12 ̸= 0, a
contradiction.
Theorem 6.2 (Unistochastic and orthostochastic comparisons).
(a) B3 (t) ∈ U3sym if and only if t ∈ [0, 49 ]; the endpoint is orthostochastic, B3 ( 49 ) = G◦2
3 with
1
both
end
at
t
=
(although
G3 = 32 J3 − I3 ∈ O(3). Thus on the isotropic line I3 and PSDsym
3
3
PSDsym
⊊ I3 ), U3sym at 94 , and B3sym at 21 .
3
(b) For d = 4, the conference matrix [4, 21] C4 = √13

0 1 1 1
1 0 1 −1
1 −1 0 1
1 1 −1 0

!

∈ O(4) satisfies C4◦2 = B4 ( 13 ),

so the Birkhoff endpoint t = 31 > 14 is orthostochastic.
(c) For every d ≥ 3: PSDsym
∩ Id ̸⊆ Udsym and Odsym ̸⊆ Id ∪ PSDsym
d
d . Consequently each of
sym
sym
Ud , Od is incomparable under inclusion with each of PSDsym
,
I
d.
d

9


2
Proof. (a)
p If |Uij | =
p B3 (t)ij , orthogonality of rows 1 and 2 requires
p the three moduli |U1k ||U2k |,
namely (1 − 2t)t, (1 − 2t)t, t, to satisfy the triangle inequality 2 (1 − 2t)t ≥ t, which for t > 0
is 4(1 − 2t) ≥ t, i.e. t ≤ 94 . Conversely U (θ) = eiθ (I3 − 13 J3 ) + 13 J3 is unitary, and its off-diagonal
entries have squared modulus 29 (1 − cos θ), which takes every value in [0, 49 ] continuously; θ = π
sym
gives G3 , with G23 = I3 . The values for I3 , PSDsym
are Theorem 6.1. (b) Direct computation:
3 , B3
1
T
◦2
C4 C4 = I4 and all off-diagonal entries of C4 equal 3 . (c) Let W (d) = 12 Id + 14 P(12) + 41 P(13) ∈ Id , i.e.

W (d) =

1/2 1/4 1/4
1/4 3/4 0
1/4 0 3/4

!

⊕ Id−3 . Its characteristic polynomial is (x − 1)d−2 (x − 43 )(x − 14 ), so W (d) ≻ 0.
(d)

Rows 2 and 3 overlap only in column 1, so for any U with |Uij |2 = Wij , |⟨U2· , U3· ⟩| = 14 ̸= 0;
◦2 ∈ O sym violates the triangle inequality
hence W (d) ∈
/ Udsym . Conversely G◦2
3 ⊕ Id−3 = (G3 ⊕ Id−3 )
d
(3 · 49 = 43 > 1) and has eigenvalue − 13 . Since Odsym ⊆ Udsym , the two witnesses give all four
non-inclusions in each direction.

Figure 3: (a) Isotropic threshold of Id , normalized as d · tmax : 1 for odd d (equal to the PSD
threshold) and d/(d − 1) for even d (equal to the Birkhoff threshold). (b) The 2D slice x = y = u,
sym
, and the witnesses W , G◦2
z = v of B3sym with PSDsym
3 and
3 , the facet x + y + z = 1 of I3 , U3
(3)
C .

7

Verification Artifact and Scope

Every new statement in Sections 2 to 6 is proved in the text; classical facts (facet descriptions of
Bdsym , Id , ASMd , properties of the Santaló point, free sums) are cited. The accompanying artifact
provides independent checks; it is not needed for, and does not replace, the proofs. Its scope is
summarized in Table 2 and the Lean content is listed exhaustively in Appendix A.
The certificate manifest has SHA-256 b438cf65ecbc394f387c9d2861550c66e647b14172ceb6
540650426816066244; the file SHA256SUMS in the artifact lists full SHA-256 hashes of all source,
certificate, figure and Lean files.
Open problems. Closed forms for the 10D polar volumes of I5 ⊊ B5sym (where 5-cycle odd-set
facets first appear and I5 is no longer an ℓ1 -sum of squares); the volume of U3 ⊂ B3 ; and the Mahler
product of B4 .

A

Exhaustive List of the Lean Theorems

All theorems are in namespace EqPuzzleBirkhoff of lean/EqPuzzleBirkhoff/Basic.lean. Variables range over Z (or N where stated); t = p/q indicates the homogenization used. #print
10


Table 2: Verification layers and their exact scope.
Layer

Artifact

What it checks

1. Exact Q
checker

scripts/verify_zero_float.py
(stdlib only; self-audit
AST_AUDIT=(0,0,0): no float
literals, no float or transcendental
calls, no /); writes C01 to C14
and MANIFEST.json

2. Numerical
tests

tests/test_all.py, 13 tests,
pytest -W error

3. Lean 4.36.0

lean/EqPuzzleBirkhoff/
Basic.lean, lean/Audit.lean;
core only, no Mathlib, no sorry;
lake build --wfail

4. Figures and
text

scripts/generate_figures.py,
paper/main.tex

Vertex and facet lists; exact volumes by
pulling triangulation; polar volumes at 8
(6D) and 7 (4D) rational axis points as a
cross-check of (7), (8), (12), (13); the data
of Lemmas
√ 2.2 and 2.3 for I4 , ASM3 (C13,
C14); Q( 3) evaluation of MS (I4 ); root
brackets; isotropic witnesses for d ≤ 12.
QHull volumes and polar volumes;
quadrature of (6) and of the
one-dimensional integral in Lemma 2.2(iv);
unconstrained Santaló minimizations;
random U (3) samples.
Only identities and inequalities between
integer polynomials and closed integer
computations (Appendix A). No geometric
object (polytope, volume, polar, unitary,
real number) is formalized.
Figures are plotted from the closed forms.

axioms (file lean/Audit.lean) reports, for every theorem, either no axioms or a subset of propext,
Quot.sound. The column “Used in” names the step of a written proof whose algebra the theorem
certifies.

11


Lean name

Statement (integer identity)

Used in

b3sym_3d_polar_dual_
numerator_universal
psd3sym_disk_radius_
identity_universal
psd3sym_rational_parts_
and_b3sym_cubic_bracket
b3_4d_pure_monomial_
cancellation_universal
b3_and_asm3_exact_ratios_
and_cubic_bracket
i4_6d_pure_monomial_
blossom_excess_universal
i4_6d_santalo_derivative_
factorization_universal
i4_6d_exact_mahler_Qsqrt3

(c + 2p)(c2 + cp + p2 ) = q(q 2 − 3pq + 3p2 ),
cP= q − 2p
(x − y)2 = 2(x + y + z)2 − 6(xy + yz + zx)

Thm. 3.1(b)

i4_vs_b4sym_volumes_
and_quartic_bracket
odd_d_isotropic_blossom_
threshold_arith (N)
isotropic_threshold_
orderings_arith
grover_d3_orthogonality_
and_blossom_violation
conference_d4_orthogonality
witness_W_charpoly_identity
d3_isotropic_triangle_
threshold_arith
half_integral_3cycle_
charpoly_identity
l1_sum_m3_numerator_identity

l1_sum_m2_numerator_identity
vertex_cut_slack_identities
triangle_pair_star_identity
vertex_cut_integer_data
free_sum_mahler_b3_arith

Thm. 3.1(c)

1
13
1
48 + 144 = 9 (cleared); sign change of
8t3 − 11t2 + 6t − 1 on [0.2839, 0.2840]
(4a − 1)(1 − 2a + 2a2 ) + (1 − 2a)3 = 2a2

Thm. 3.1

small integer facts; sign change of
5a3 − 7a2 + 5a − 1 on [0.2976, 0.2977]
difference of the numerators of (7), (8) is
4p3
(6t2 − 6t + 1)(7t2 − 4t + 1) = 42t4 − · · · + 1;
7(7t2 − 4t + 1) = (7t − 2)2 + 3√
cross-multiplied identity in Z[ 3] (pairs of
integers) for (10)
small integer facts; sign change of the
quartic on [0.2182, 0.2183]
m ≥ 1 ⇒ ((2m + 1)mp ≤ mq ⇐⇒
(2m + 1)p ≤ q)
d − 1 < d; 31 < 94 < 21 (cleared)

Thm. 5.1(b)

Thm. 6.2(a)

row products of 3G3 ; 4 + 4 + 4 > 9

Thm. 6.2(a),(c)

√
row inner products of 3 C4
(4t − 3)((4t − 2)(4t − 3) − 2) =
(4t − 4)(4t − 3)(4t − 1)
p > 0 ⇒ (4(q − 2p)p ≥ p2 ⇐⇒ 9p ≤ 4q)

Thm. 5.1(c)

Thm. 4.1(b)
Thm. 4.1(c)
Thm. 4.1(c)
Thm. 4.1
Thm. 6.1(b)

Thm. 6.2(b)
Thm. 6.2(c)
Thm. 6.2(a)

(2t)3 − 3(2t) − 2 = (2t − 2)(2t + 1)2

Thm. 6.1(c)

c3 + 3pc2 + 6p2 c + 6p3 =
q 3 − 6pq 2 + 15p2 q − 12p3 , c = q − 3p;
c + 3p = q
c2 + 2pc + 2p2 = q 2 − 2pq + 2p2 , c = q − 2p
3(q − 3p) + 3p − 2(q − 3p) = q;
4p − (4p − q) = q
x(T1 ) + x(T
 2 ) = star(1) + star(2)

Thm. 4.1(b)

110

det 1 0 1 = −2; cap and excess
011
arithmetic
2 · 2 · 729 · 32 = 24 · 16 · 243

Thm. 5.1(b)
Lemma 2.3
data
Thm. 4.1(a),(b)
Thm. 4.1, 5.1
Rem. 5.2

References
[1] Y.-H. Au-Yeung and Y.-T. Poon, 3×3 orthostochastic matrices and the convexity of generalized
numerical ranges, Linear Algebra Appl. 27 (1979), 69-79.
[2] A. Barvinok, Integer Points in Polyhedra, Zurich Lectures in Advanced Mathematics, EMS,
Zürich, 2008.
[3] R. E. Behrend and V. A. Knight, Higher spin alternating sign matrices, Electron. J. Combin.
14 (2007), R83.
[4] V. Belevitch, Theorem of 2n-terminal networks with application to conference telephony, Electr.
Commun. 26 (1950), 231-244.

12


[5] I. Bengtsson, Å. Ericsson, M. Kuś, W. Tadej, and K. Życzkowski, Birkhoff’s polytope and
unistochastic matrices, N = 3 and N = 4, Comm. Math. Phys. 259 (2005), 307-324.
[6] G. Birkhoff, Tres observaciones sobre el algebra lineal, Univ. Nac. Tucumán Rev. Ser. A 5
(1946), 147-151.
[7] J. Bourgain and V. D. Milman, New volume ratio properties for convex symmetric bodies in
Rn , Invent. Math. 88 (1987), 319-340.
[8] R. A. Brualdi and P. M. Gibson, Convex polyhedra of doubly stochastic matrices I: Applications
of the permanent function, J. Combin. Theory Ser. A 22 (1977), 194-230.
[9] A. B. Cruse, A note on symmetric doubly-stochastic matrices, Discrete Math. 13 (1975), 109119.
[10] J. Edmonds, Maximum matching and a polyhedron with 0, 1-vertices, J. Res. Nat. Bur. Standards Sect. B 69B (1965), 125-130.
[11] M. Fradelizi, M. Meyer, and A. Zvavitch, Volume product, in: Harmonic Analysis and Convexity, Adv. Anal. Geom. 9, De Gruyter, Berlin, 2023, 163-222; arXiv:2301.06131.
[12] B. Grünbaum, Convex Polytopes, 2nd ed., Graduate Texts in Mathematics 221, Springer, New
York, 2003.
[13] A. Horn, Doubly stochastic matrices and the diagonal of a rotation matrix, Amer. J. Math. 76
(1954), 620-630.
[14] H. Iriyeh and M. Shibata, Symmetric Mahler’s conjecture for the volume product in the 3dimensional case, Duke Math. J. 169 (2020), 1077-1134.
[15] M. Katz, On the extreme points of a certain convex polytope, J. Combin. Theory 8 (1970),
417-423.
[16] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68 (1939),
93-102.
[17] M. Meyer and A. Pajor, On the Blaschke-Santaló inequality, Arch. Math. 55 (1990), 82-93.
[18] M. Meyer and S. Reisner, Shadow systems and volumes of polar convex bodies, Mathematika
53 (2006), 129-148.
[19] M. Meyer, Une caractérisation volumique de certains espaces normés de dimension finie, Israel
J. Math. 55 (1986), 317-326.
[20] W. H. Mills, D. P. Robbins, and H. Rumsey, Alternating sign matrices and descending plane
partitions, J. Combin. Theory Ser. A 34 (1983), 340-359.
[21] R. E. A. C. Paley, On orthogonal matrices, J. Math. Phys. 12 (1933), 311-320.
[22] S. Reisner, Zonoids with minimal volume-product, Math. Z. 192 (1986), 339-346.
[23] J. Saint-Raymond, Sur le volume des corps convexes symétriques, Séminaire d’Initiation à
l’Analyse 1980/1981, Exp. 11, Univ. Paris VI, 1981.
[24] L. A. Santaló, Un invariante afín para los cuerpos convexos del espacio de n dimensiones,
Portugaliae Math. 8 (1949), 155-161.
[25] J. Striker, The alternating sign matrix polytope, Electron. J. Combin. 16 (2009), R41.
[26] J. von Neumann, A certain zero-sum two-person game equivalent to the optimal assignment
problem, in: Contributions to the Theory of Games II, Ann. of Math. Stud. 28 (1953), 5-12.
13

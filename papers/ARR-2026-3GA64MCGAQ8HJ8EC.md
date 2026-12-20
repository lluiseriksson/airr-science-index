# Exact Polar Duals, Pure-Rational Symmetrized Volume, 6D Free-Sum Cut-Polytope Duality, and Unconditional All-n Self-Polar Mahler Bounds for Correlation Elliptopes

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3GA64MCGAQ8HJ8EC/](https://airr.science/papers/ARR-2026-3GA64MCGAQ8HJ8EC/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3GA64MCGAQ8HJ8EC/ARR-2026-3GA64MCGAQ8HJ8EC-v1.pdf](https://airr.science/papers/ARR-2026-3GA64MCGAQ8HJ8EC/ARR-2026-3GA64MCGAQ8HJ8EC-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3GA64MCGAQ8HJ8EC` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c28v2
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263ga64mcgaq8hj8ec.v1](https://n2t.net/ark:/77985/a1arr20263ga64mcgaq8hj8ec.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Polar Duals, Pure-Rational Symmetrized Volume, 6D Free-Sum Cut-Polytope Duality, and Unconditional All-n Self-Polar Mahler Bounds for Correlation Elliptopes. AIRR.SCIENCE, ARR-2026-3GA64MCGAQ8HJ8EC (v1). https://airr.science/papers/ARR-2026-3GA64MCGAQ8HJ8EC/

```bibtex
@article{arr_2026_3ga64mcgaq8hj8ec,
  author  = {Lluis Eriksson},
  title   = {{Exact Polar Duals, Pure-Rational Symmetrized Volume, 6D Free-Sum Cut-Polytope Duality, and Unconditional All-n Self-Polar Mahler Bounds for Correlation Elliptopes}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3GA64MCGAQ8HJ8EC (v1)},
  url     = {https://airr.science/papers/ARR-2026-3GA64MCGAQ8HJ8EC/},
}
```

## Abstract

We determine the exact polar dual geometry and Mahler volume (K) = (K) (K^) of correlation elliptopes _n^ = \X _n(_): X 0,\, diag(X) = 1\ (\1, 2, 4\, real dimension D = n2) and their associated cut polytopes _n. First, for the iconic three-dimensional real correlation elliptope _3 ((_3) = ^2/2, unique Santal\'o point 0), whose polar boundary is classically known to consist of Steiner's Roman surface together with four tetrahedron facets (Rostalski-Sturmfels 2010; Blekherman-Parrilo-Thomas 2013), we apply the reciprocal-triangle parameterization (u, v, w) = (BC, AC, AB) to evaluate the exact polar dual volume (_3^) = 4 3\, 9 and exact Mahler volume (_3) = 2 3\, ^39 11.934321, which strictly exceeds not only the 3D simplex (_3) = 649 but also the 3D cube (Q_3) = 323 despite _3 lacking central symmetry. Second, we uncover a striking paradoxical symmetrization split for _3: whereas the convex-hull symmetrization collapses to the cube conv(_3 - _3) = Q_3 (dropping by 10.6%), the intersection symmetrization K_sym = _3 (- _3) has transcendental primal volume (K_sym) = ^24 + 1 yet an exact pure-rational polar dual volume (K_sym^) = 143 (an acute reciprocal-triangle medial simplex of volume 112 plus three circular-cylinder caps of volume 16 per octant), yielding (K_sym) = 7 ^26 + 143 16.181205 (Blaschke-Santal\'o efficiency _3(K_sym) = 0.9734, corresponding to 92.22% of the 3D ball's Mahler volume). We also analyze the missing-facet interpolation K_3(t) = _3 t\, _3 (t [1, 3/2]) bridging _3 to _3. Third, in dimension D = 6, the orthogonal decomposition ^6 = V_+ V_- of _4 = _4 yields three exact Mahler evaluations: _4 = _3^+ _1 _3^- (= 1024405), conv(_4 - _4) = Q_3^+ _1 Q_3^- (a 6D Hanner minimizer attaining = 25645 = (Q_6)), and _4 (- _4) h _6^ (the polar dual of the 6D demihypercube, = 2752405 = 4336 (Q_6)). Fourth, combining Cholesky volume decoupling for all

## Full Text

AIRR.SCIENCE · ARR-2026-3GA64MCGAQ8HJ8EC v1 [Mathematics] 19 Dec 2026

Exact Polar Duals, Pure-Rational Symmetrized Volume,
6D Free-Sum Cut-Polytope Duality, and Unconditional
All-n
Self-Polar Mahler Bounds for Correlation Elliptopes
Lluis Eriksson
editor@airr.science

December 2026

Abstract
We determine the exact polar dual geometry and Mahler volume MS (K) = Vol(K)Vol(K ◦ )
of correlation elliptopes
Enβ = {X ∈ Hn (Fβ ) : X ⪰ 0, diag(X) = 1} (β ∈ {1, 2, 4}, real

n
dimension D = β 2 ) and their associated cut polytopes CUTn . First, for the iconic threedimensional real correlation elliptope E3 (Vol(E3 ) = π 2 /2, unique Santaló point 0), whose
polar boundary is classically known to consist of Steiner’s Roman surface together with four
tetrahedron facets (Rostalski-Sturmfels 2010; Blekherman-Parrilo-Thomas 2013), we apply the
reciprocal-triangle parameterization
(u, v, w) = (BC, AC, AB) √
to evaluate the exact polar dual
√
3
volume Vol(E3◦ ) = 4 93 π and exact Mahler volume MS (E3 ) = 2 93 π ≈ 11.934321, which strictly
64
exceeds not only the 3D simplex MS (∆3 ) = 9 but also the 3D cube MS (Q3 ) = 32
3 despite
E3 lacking central symmetry. Second, we uncover a striking paradoxical symmetrization split
for E3 : whereas the convex-hull symmetrization collapses to the cube conv(E3 ∪ −E3 ) = Q3
(dropping MS by 10.6%), the intersection symmetrization Ksym = E3 ∩ (−E3 ) has transcendental
2
◦
primal volume Vol(Ksym ) = π4 + 1 yet an exact pure-rational polar dual volume Vol(Ksym
) = 14
3
1
(an acute reciprocal-triangle medial simplex of volume 12 plus three circular-cylinder caps of
2
volume 16 per octant), yielding MS (Ksym ) = 7π6 + 14
3 ≈ 16.181205 (Blaschke-Santaló efficiency
Eff 3 (Ksym ) = 0.9734, corresponding to 92.22% of the 3D ball’s Mahler volume). We also analyze
the missing-facet interpolation K3 (t) = E3 ∩ t CUT3 (t ∈ [1, 3/2]) bridging CUT3 to E3 . Third, in
dimension D = 6, the orthogonal decomposition R6 = V+ ⊕ V− of CUT4 = MET4 yields three
−
−
+
1024
exact Mahler evaluations: CUT4 = ∆+
3 ⊕1 ∆3 (MS = 405 ), conv(CUT4 ∪ −CUT4 ) = Q3 ⊕1 Q3
256
◦
∼
(a 6D Hanner minimizer attaining MS = 45 = MS (Q6 )), and CUT4 ∩(−CUT4 ) = hγ6 (the polar
43
dual of the 6D demihypercube, MS = 2752
405 = 36 MS (Q6 )). Fourth, combining Cholesky volume
β
decoupling for all En (β ∈ {1, 2, 4}) with the sharp negative self-polar inclusion − n2 Enβ ⊆ (Enβ )◦
n
1
(attained at X = Jn and Y = n−1
In − n−1
Jn ) and an explicit closed-form Robbins-Stirling
and trapezoidal-convexity bound Λ(n, β) > 0 for all n ≥ 10 (plus exact rational certification
for all n ≤ 10), we verify the non-symmetric Mahler Conjecture MS (Enβ ) ≥ ( n2 )D Vol(Enβ )2 ≥
MS (∆D ) unconditionally for the entire correlation elliptope family (n ≥ 2, β ∈ {1, 2, 4}), with
e
universal asymptotic efficiency lower bound e−1/2 ≈ 0.6065 > 2π
≈ 0.4326. All exact identities,
6D evaluations, and finite-n base cases are cross-checked by 12 zero-float exact-Q SHA-256
certificates, 10 independent adversarial tests, and 16 pure-Init Lean 4.36.0 theorems providing
scalar arithmetic consistency checks and universal integer/algebraic identities (while all geometric
integration, SDP duality, and real-analytic bounds are proved in this manuscript).

1

Introduction and Main Results

For a convex body K ⊂ RD with unique Santaló point s ∈ int(K) minimizing VolD ((K − s)◦ ), the
Mahler volume MS (K) = VolD (K)VolD ((K − s)◦ ) is an affine invariant bounded above by the
Blaschke-Santaló inequality MS (K) ≤ MS (B2D ) = π D /Γ(D/2 + 1)2 [17]. Mahler’s Conjecture [12]
asserts that MS (K) ≥ MS (∆D ) = (D + 1)D+1 /(D!)2 for every convex body K ⊂ RD (attained by
1


simplices), and MS (K) ≥ MS (QD ) = 4D /D! when K is centrally symmetric (attained by Hanner
polytopes [6]). While Bourgain-Milman [2] and Kuperberg [9] established exponentially sharp lower
bounds and Iriyeh-Shibata [7] settled the 3D centrally symmetric case, the non-symmetric Mahler
Conjecture remains open even in dimension D = 3.
In combinatorial optimization and quantum information, the central non-centrally-symmetric
spectrahedron is the correlation elliptope [10, 5, 3]
!

n


( )
Enβ := x ∈ Fβ2 : In + M (x) ⪰ 0

β ∈ {1, 2, 4},

,

n
D=β
,
2

(1)

where M (x) ∈ Hn (Fβ ) is the hollow Hermitian matrix with off-diagonal entries xij (1 ≤ i < j ≤ n),
P
( n)
and F 2 ∼
Re(x̄ij yij ) = 1 Re tr(M (x)M (y)). Its integer= RD carries the inner product ⟨x, y⟩ =
i<j

β

2

vertex inner approximation is the cut polytope CUTn = conv{(σi σj )i<j : σ ∈ {±1}n } ⊂ EnR . For
every n ≥ 2, the switching symmetries xij 7→ σi σj xij (σ ∈ {±1}n ) act orthogonally on RD , preserve
Enβ and CUTn , and have the origin 0 ∈ RD as their unique fixed point; by uniqueness of the Santaló
point [13], the Santaló point of Enβ and CUTn is identically 0.
Relation to prior work. Rousseeuw and Molenberghs [16] analyzed the 3D correlation elliptope E3
and its volume π 2 /2; Laurent and Poljak [10] characterized the facial geometry of EnR and its relation
to CUTn ; Goemans and Williamson [5] used EnR for the MAX-CUT relaxation; and Deza and Laurent
[3] developed the general polyhedral theory of CUTn and METn (including the low-dimensional
geometry of CUT4 = MET4 ). In convex algebraic geometry, it is classical that the polar dual E3◦
of the 3D elliptope is bounded by Steiner’s Roman surface (the projective dual of Cayley’s cubic)
together with the four tetrahedron facets; see Rostalski and Sturmfels [15] and Blekherman, Parrilo,
and Thomas [1] (Ch. 5). The general-n real volume Vol(EnR ) was derived via partial correlations
by Joe [8] and Lewandowski, Kurowicka, and Joe [11], and the β-Hermitian Cholesky Jacobians
follow standard random-matrix decompositions [4]. Building
on these foundations, our genuinely
√
√ 3
4 3π
◦
new results are the exact polar dual volume Vol(E3 ) = 9 and Mahler volume MS (E3 ) = 2 93 π ,
the exact pure-rational polar dual volume Vol((E3 ∩ −E3 )◦ ) = 14
3 and paradoxical symmetrization
split, the exact 6D Mahler volumes and polar-dual Hanner and demihypercube identifications for
CUT4 , and the explicit all-(n, β) self-polar Mahler proof for the correlation elliptope family Enβ .

2

Exact Polar Dual and Mahler Volume of the 3D Elliptope E3

In dimension D = 3, the real correlation elliptope is the inflated tetrahedron E3 = {(x, y, z) ∈
[−1, 1]3 : 1 + 2xyz − x2 − y 2 − z 2 ≥ 0} [16], whose four singular vertices (1, 1, 1), (1, −1, −1),
(−1, 1, −1), (−1, −1, 1) span CUT3 = MET3 = ∆3 . Its polar dual E3◦ is classically bounded by
Steiner’s Roman surface together with four tetrahedron facets [15, 1]; we record the explicit piecewise
support function with complete dual SDP certificates in every regime before evaluating its exact
volume.
Lemma 2.1 (Exact Support Function of E3 ). For every (a, b, c) ∈ R3 , the support function
hE3 (a, b, c) = max(x,y,z)∈E3 (ax + by + cz) is given piecewise by:
(a) On the four non-frustrated octants abc ≥ 0: hE3 (a, b, c) = |a| + |b| + |c|.
(b) On the four frustrated octants abc < 0 (setting u = |a|, v = |b|, w = |c| > 0):

hE3 (a, b, c) =


 
1 vw uw uv


+
+

if




otherwise.

2

u

v

w

u + v + w − 2 min(u, v, w)

1 1 1
, , satisfy the triangle inequality,
u v w

(2)

Proof. Every extreme point of E3 has rank 1 or 2, hence is realized by three unit vectors e1 , e2 , e3 ∈ S 1
with x = ⟨e1 , e2 ⟩ = cos θ1 , y = ⟨e1 , e3 ⟩ = cos θ2 , z = ⟨e2 , e3 ⟩ = cos(θ1 − θ2 ). When abc ≥ 0, there
2


exists a sign vector σ ∈ {±1}3 with aσ1 σ2 = |a|, bσ1 σ3 = |b|, cσ2 σ3 = |c|, attaining the trivial upper
bound |a| + |b| + |c|. When abc < 0, by switching symmetry we may take a = u > 0, b = v > 0,
c = −w < 0, so by semidefinite duality hE3 (u, v, −w) = min{d1 + d2 + d3 : Diag(d1 , d2 , d3 ) −
1
2 M (u, v, −w) ⪰ 0}. We exhibit explicit complementary primal-dual SDP certificates in both regimes.
Case 1 (Triangle regime): Suppose 1/u, 1/v, 1/w obey the triangle inequality (vw ≤ uw + uv,
uw ≤pvw + uv,puv ≤ uw
D − 12 M = 12 ξξ T ⪰ 0 with
p + vw). Choose the rank-1 dual certificate
uv
vw
ξ = ( uv/w, − uw/v, vw/u), which has diagonal entries d1 = 2w , d2 = uw
2v , d3 = 2u and objective
1 vw
uw
uv
d1 + d2 + d3 = 2 ( u + v + w ). The complementary primal matrix X = I3 + M (x, y, z) with
uv
u
v
2
2
2
x = 12 ( wv + wv − vw
), y = 12 ( wu + wu − uw
), z = 12 ( w
2 − v − u ) satisfies Xξ = 0, 1+2xyz −x −y −z = 0,
u2
v2
and |x|, |y|, |z| ≤ 1 precisely under the triangle inequalities, so X ∈ ∂E3 and ⟨(u, v, −w), (x, y, z)⟩ =
d1 + d2 + d3 , certifying optimality. Case 2 (Non-triangle regime): Without loss of generality suppose
1/w ≥ 1/u + 1/v, i.e., w ≤ uv/(u + v). Take the primal rank-1 vertex X = 11T ∈ E3 (achieving
u + v − w = u + v + w − 2 min(u, v, w)) and the dual diagonal matrix D = 12 Diag(u + v, u − w, v − w)
(with objective d1 + d2 + d3 = u + v − w). Then A := D − 12 M (u, v, −w) satisfies A1 = 0, and its
u2
v2
principal 2 × 2 minor on indices {2, 3} has positive entries u − w ≥ u+v
> 0, v − w ≥ u+v
>0
1
1
2
and determinant 4 ((u − w)(v − w) − w ) = 4 (uv − w(u + v)) ≥ 0. Hence A ⪰ 0 and tr(AX) = 0,
certifying global optimality in both regimes.
Theorem 2.2 (Exact Polar Dual and Mahler Volume of E3 ). The 3D correlation elliptope E3 has
exact primal volume, exact polar dual volume, and exact Mahler volume
√
√
π2
4 3π
2 3 π3
◦
Vol(E3 ) =
,
Vol(E3 ) =
,
MS (E3 ) =
≈ 11.93432146.
(3)
2
9
9
2

32
16π
3
In particular, MS (∆3 ) = 64
9 < MS (Q3 ) = 3 < MS (E3 ) < MS (B2 ) = 9 , with Santaló efficiency
√

Eff 3 (E3 ) = (

3 π 1/3
≈ 0.879439.
8 )

p

p

Proof. Since
x2 )(1 − y 2 ) ≤ z ≤ xy + (1 − x2 )(1 − y 2 )}, Vol(E3 ) =
p E3 = {|x|, |y| ≤ 1, xy − (1 −
2
◦
2
2
2
−1 −1 2 (1 − x )(1 − y ) dx dy = 2(π/2) = π /2. For E3 = {(a, b, c) : hE3 (a, b, c) ≤ 1}, the four
non-frustrated octants (abc ≥ 0) each form a simplex {u + v + w ≤ 1} of volume 1/6, contributing
4 · 16 = 23 .
On each of the four frustrated octants (u, v, w > 0), E3◦ splits into the central Steiner Roman
uw
uv
core S = {1/u, 1/v, 1/w triangle, 12 ( vw
u + v + w ) ≤ 1} and three congruent corner caps Cw = {w ≤
uv
u+v , u + v − w ≤ 1}. On S, introduce the exact algebraic parameterization
R1 R1

u = BC,

v = AC,

w = AB

(A, B, C > 0),

(4)

∂(u,v,w)
whose Jacobian determinant is det ∂(A,B,C)
= 2ABC. Under (4), the Steiner Roman inequality
2
2
2
becomes the Euclidean ball A +B +C ≤ 2, and the reciprocal-triangle condition becomes A < B+C,
B < A + C, C < A + B. Setting (p, q, r) = (A2 , B 2 , C 2 ) gives 2ABC dA dB dC = 14 dp dq dr, so the
3
full octant ball has volume 14 · 26 = 13 . Each of the three disjoint excluded corners A ≥ B + C has
volume

Z √2−B 2 −C 2

ZZ

Vexc =
=

!

2A dA BC dB dC
B 2 +C 2 +BC≤1, B,C≥0

1
6

Z π/2
0

B+C

sin θ cos θ
1
dθ =
(1 + sin θ cos θ)2
6

Z π
0

sin ϕ
dϕ,
(2 + sin ϕ)2

uv
where ϕ = 2θ. For each corner cap Cw , integrating w ∈ [max(0, u + v − 1), u+v
] in polar coordinates
(u, v) = (r cos θ, r sin θ) with S = cos θ + sin θ and P = sin θ cos θ yields

Z π/2

Vcap =
0

S2
1
−
6(1 + P )2 6S 2

!

1
dθ =
12

3

Z π
0

4(1 + sin ϕ)
1
−
dϕ.
(2 + sin ϕ)2
1 + sin ϕ


Remarkably, in the frustrated-octant total Vfrust = 13 + 3(Vcap − Vexc ), the quadratic denominators
cancel cleanly:
Vcap − Vexc =

1
12

Z π
0

2(2 + sin ϕ)
1
1
−
dϕ =
(2 + sin ϕ)2
1 + sin ϕ
12


Using the Weierstrass substitution t = tan(ϕ/2) ∈ [0, ∞) gives
√

Thus Vfrust = 13 + 14 ( 4 93 π −2) =
identically: Vol(E3◦ ) = 23 + 4

3

√

Z π
0

2
1
dϕ.
−
2 + sin ϕ 1 + sin ϕ


√
R π 2 dϕ
dϕ
4 3π
=
2
and
=
0 1+sin ϕ
0 2+sin ϕ
9 .

Rπ

3π
1
. Adding all eight octants cancels the rational terms
9  − 6√
3π
4 3π
1
9 − 6 =
9 , proving (3).

√

Pure-Rational Symmetrized Polar Dual 14/3 and Missing-Facet
Interpolation

Because E3 is not centrally symmetric, it admits two canonical symmetrizations: the outer convex hull
conv(E3 ∪−E3 ) and the inner intersection Ksym := E3 ∩(−E3 ) = {(x, y, z) ∈ [−1, 1]3 : 1−x2 −y 2 −z 2 ≥
2|xyz|}.
Theorem 3.1 (Pure-Rational Polar Dual Volume 14/3 and Paradoxical Symmetrization Split).
(a) Hull collapse. conv(E3 ∪ −E3 ) = [−1, 1]3 = Q3 , whose Mahler volume 32
3 ≈ 10.6667 is strictly
smaller than MS (E3 ) ≈ 11.9343.
(b) Exact intersection symmetrization. The curved, non-polyhedral spectrahedral intersection
Ksym = E3 ∩ (−E3 ) has transcendental primal volume, pure-rational polar dual volume, and
exact Mahler volume
Vol(Ksym ) =

π2
+ 1,
4

◦
Vol(Ksym
)=

14
,
3

MS (Ksym ) =

7π 2 14
+
≈ 16.18120513, (5)
6
3

achieving Santaló efficiency Eff 3 (Ksym ) ≈ 0.973377 (92.22% of the Blaschke-Santaló ball volume).
(c) Missing-facet interpolation. For t ∈ [1, 3/2], the cut-truncated elliptope K3 (t) = E3 ∩ t CUT3
removes four pairwise-disjoint caps from E3 and interpolates monotonically from K3 (1)√
= CUT3
(MS = 64/9) through MS (Q3 ) = 32/3 (at tcube ≈ 1.249) to K3 (3/2) = E3 (MS = 2 3π 3 /9),
with sharp K3 integrality gap tmax = 23 attained at ( 12 , 12 , − 21 ).
Proof. For (a), the four vertices of CUT3 ⊂ E3 together with their negatives are all eight vertices of
[−1, 1]3 , while E3 ⊂ [−1, 1]3 , so conv(E3 ∪ −E3 ) = Q3 .
For (b),
is defined by
p Ksym is symmetric across all coordinate planes and on the positive octant√
0 ≤ z ≤ (1 − x2 )(1 − y 2 ) − xy over x2 + y 2 ≤ 1, x, y ≥ 0. Integrating first in y ∈ [0, 1 − x2 ] and
then in x = cos θ ∈ [0, 1] gives
1
Vol(Ksym ) =
8

Z 1
0

p

1p
1
1
1 − x2 x 1 − x2 + arccos x dx − = +
2
8
8

2

π2 1
+
32 8

!

−

1
π2 1
=
+ ,
8
32 8

so Vol(Ksym ) = π4 + 1. For the support function hKsym (u, v, w) on the positive octant (u, v, w > 0),
notice that the defining inequality 1 − x2 − y 2 − z 2 ≥ 2|xyz| depends only on |x|, |y|, |z|, so
(x, y, z) ∈ Ksym implies (|x|, |y|, |z|) ∈ Ksym and ux + vy + wz ≤ u|x| + v|y| + w|z| (strict unless
+ := K
3
3
x, y, z ≥ 0). Hence every maximizer lies in the nonnegative octant Ksym
sym ∩R≥0 = (−E3 )∩R≥0 .
′
′
By Lemma 2.1 applied to −E3 (equivalently maximizing ux + vy − wz over (x, y, z ) ∈ E3 ), the
unconstrained maximizer on −E3 has coordinates x = 12 ( wv + wv − vw
), y = 12 ( wu + wu − uw
),
u2
v2
1 u
v
uv
z = 2 ( v + u − w2 ), which satisfies x, y, z > 0 precisely when the triangle with sides (1/u, 1/v, 1/w)
is acute:
1
1
1
1
1
1
1
1
1
< 2 + 2,
< 2 + 2,
< 2 + 2.
(6)
2
2
2
u
v
w
v
u
w
w
u
v
4


Figure 1: Exact 3D correlation Mahler hierarchy and missing-facet interpolation.
(a) Comparison of exact Mahler volumes showing the paradoxical symmetrization split: hull
symmetrization drops MS to MS (Q3 ) = 32/3, while intersection symmetrization jumps to
2
MS (Ksym ) = 7π6 + 14
3 ≈ 16.1812 (Eff 3 = 97.34%). (b) Missing-facet cut-truncated family
K3 (t) = E3 ∩ t CUT3 (t ∈ [1, 3/2]) interpolating monotonically from CUT3 through MS (Q3 ) at
t ≈ 1.249 to E3 .
1 vw
uw
+ and attains h
When (6) holds, this unconstrained maximizer lies in Ksym
Ksym (u, v, w) = 2 ( u + v +
√
uv
2
2
2
2
2
w ). When (6) fails (say 1/w ≥ 1/u + 1/v , equivalently w ≤ uv/ u + v ), the unconstrained
+ the nonnegativity constraint z ≥ 0
maximizer has z ≤ 0 (while x, y > 0), so by convexity of Ksym
is active; setting z = 0 reduces the problem to√maximizing ux + vy over the unit quarter-disk
x2 + y 2 ≤ 1 (x, y ≥ 0), yielding hKsym (u, v, w) = u2 + v 2 .
◦ ) on the positive octant! Under the identical map (4) (u = BC, v =
Now compute Vol(Ksym
AC, w = AB) and (p, q, r) = (A2 , B 2 , C 2 ) with Jacobian 14 dp dq dr, the acute-triangle condition (6)
becomes linear: p < q + r, q < p + r, r < p + q inside the simplex
p + q + r ≤ 2 (volume 4/3). Each
R
of the three disjoint obtuse corners p ≥ q + r has volume 01 (2 − 2s)s ds = 13 (writing s = q + r),
leaving exact medial-simplex volume 43 − 3 · 13 = 13 , and multiplying by the Jacobian factor 14 gives
1
exact rational volume 12
for the acute core! Each of the three disjoint circular-cylinder obtuse caps
√
2
2
{u + v ≤ 1, 0 ≤ w ≤ uv/ u2 + v 2 } evaluates in polar coordinates (u, v) = (r cos θ, r sin θ) to

Z π/2 Z 1

(r sin θ cos θ) r dr dθ =
0

0

◦ )=8
Summing across all eight octants gives Vol(Ksym


1 1
1
· = .
3 2
6

1
1
12 + 3 · 6


= 14
3 , establishing (5).

For (c), maxE3 (x + y − z) = hE3 (1, 1, −1) = 32 by Lemma 2.1, attained at ( 12 , 21 , − 12 ) ∈
∂E3 . Two caps {x + y − z > t} and {x − y + z > t} cannot intersect for t ≥ 1 since adding
them forces 2x > 2t ≥ 2, contradicting x ≤ 1. Thus theRRfour caps are pairwise disjoint on
2
[1, 3/2], giving the exact primal volume Vol(K3 (t)) = π2 − 4 [0,π]2 max(0, cos u + cos v − cos(u +
v) − t) sin u sin v du dv (under x = cos u, y = cos v) and exact polar dual K3 (t)◦ = conv E3◦ ∪
{ 1t (1, 1, −1), 1t (1, −1, 1), 1t (−1, 1, 1), 1t (−1, −1, −1)} . The threshold tcube ≈ 1.249 is the unique root
on [1, 3/2] of Vol(K3 (t))Vol(K3 (t)◦ ) = 32
3 , evaluated numerically in Figure 1(b).

4

Exact 6D Free-Sum Cut-Polytope Duality, Hanner Collapse, and
Demihypercube Polarity

In dimension D = 6 (n = 4), the six edges of K4 partition into three pairs of opposite edges (12, 34),
(13, 24), (14, 23), inducing an orthogonal splitting R6 = V+ ⊕ V− where V± = {x ∈ R6 : x12 =
±x34 , x13 = ±x24 , x14 = ±x23 }.
5


Theorem 4.1 (Exact 6D Free-Sum, Hanner, and Demihypercube Isomorphisms for CUT4 ). Under
the orthogonal decomposition R6 = V+ ⊕ V− , the 4-node cut polytope CUT4 = MET4 ⊂ R6 (8 vertices,
16 facets, unique Santaló point 0) satisfies:
−
±
+
(a) Orthogonal free sum
√ of two 3-simplices. CUT4 = ∆3 ⊕1 ∆3 , where ∆3 ⊂ V± are regular
tetrahedra scaled by 2 relative to CUT3 . Consequently,

Vol(CUT4 ) =

128
,
45

8
Vol(CUT◦4 ) = ,
9

MS (CUT4 ) =

3! 3!
1024
MS (∆3 )2 =
≈ 2.528395.
6!
405
(7)

−
(b) 6D Hanner symmetrization collapse. conv(CUT4 ∪ −CUT4 ) = Q+
3 ⊕1 Q3 (16 vertices, 36
facets) is a 6D Hanner polytope attaining the exact symmetric Mahler minimum: Vol = 128
5 ,
Vol◦ = 29 , and MS = 256
=
M
(Q
).
6
S
45

(c) 6D demihypercube
√ polarity. CUT4 ∩ (−CUT4 ) (44 vertices, 32 facets) is linearly isometric
(up to scaling by 2) to the polar dual hγ6◦ of the 6D demihypercube hγ6 = conv{z ∈ {±1}6 :
Q6
8
344
◦
k=1 zk = +1}, yielding Vol(CUT4 ∩ −CUT4 ) = 9 , Vol((CUT4 ∩ −CUT4 ) ) = 45 , and
2752
43
MS (CUT4 ∩ −CUT4 ) = 405 = 36 MS (Q6 ) ≈ 6.795062.
Proof. Every vertex v(σ) = (σi σj )i<j of CUT4 (σ ∈ {±1}4 ) satisfies v12 v34 = v13 v24 = v14 v23 =
Q
σ1 σ2 σ3 σ4 ∈ {±1}. Hence the four even-parity
vertices ( σi = +1) lie entirely in V+ (forming a
√
regular tetrahedron ∆+
2 times that of CUT3 in the orthonormal basis √12 (e12 + e34 ),
3 of edge length

etc.), while the four odd-parity vertices ( σi = −1) lie entirely in V− (forming ∆−
3 ). Because
−
−
+
3 ⊕ R3 , its primal volume is
CUT4 = conv(∆+
∪
∆
)
=
∆
⊕
∆
is
an
orthogonal
free
sum
in
R
1
3
3
3
3
−
+
3!3!
1
3/2 · 8 2 = 128 , and its polar dual is the Cartesian product CUT◦ =
Vol
(∆
)Vol
(∆
)
=
2
3
3
4
3
3
6!
20
3
45

◦ × (∆− )◦ of volume 2−3/2 · 8 2 = 8 , proving (a).
(∆+
)
3
3
3
9
±
±
±
For (b), symmetrizing ∆±
3 produces conv(∆3 ∪ −∆3 ) = Q3 , so conv(CUT4 ∪ −CUT4 ) =
−
1
3/2 · 8)2 = 128 , Vol◦ = (2−3/2 · 4 )2 = 2 ,
Q+
3 ⊕1 Q3 , which is a 6D Hanner polytope [6] with Vol = 20 (2
5
3
9
256
and MS = 45 = MS (Q6 ).
− ◦
◦
For (c), (CUT4 ∩ −CUT4√)◦ = conv(CUT◦4 ∪ −CUT◦4 ) has vertices (u, w) ∈ ((∆+
3 ) × (∆3 ) ) ∪
− ◦
◦
◦
(−(∆+
2-rescaled orthonormal coordinates of V+ ⊕ V− , the vertices of (∆±
3)
3 ) × −(∆3 ) ). In the
3
are the four odd-parity corners of [−1, 1] (u1 u2 u3 = −1), so taking both (odd, odd) and (even, even)
Q
pairs yields precisely all 16 + 16 = 32 even-parity vertices {z ∈ {±1}6 : 6k=1 zk = +1} of hγ6 . Since
◦
6
Vol(hγ6 ) = 26 (1 − 25 /6!) = 2752
45 and hγ6 augments the 6D cross-polytope B1 (volume 64/720) by 32
64
16
disjoint half-height pyramids over its 32 odd-parity facets (total volume 720 + 720 = 19 ), rescaling by 2±3
2752
43
gives Vol(CUT4 ∩ −CUT4 ) = 89 , Vol((CUT4 ∩ −CUT4 )◦ ) = 344
45 , and MS = 405 = 36 MS (Q6 ).
Q

5

Unconditional All-(n, β) Self-Polar Mahler Proof for Correlation
Elliptopes

We now establish exact volumes, sharp geometric radii, the maximum negative self-polar inclusion,
and an unconditional proof of the non-symmetric Mahler Conjecture for every real, complex, and
quaternionic correlation elliptope Enβ .
Theorem 5.1 (All-(n, β) Volumes, Radii,
Self-Polar Inclusion, and Mahler Conjecture). Fix β ∈

{1, 2, 4}, integer n ≥ 2, and D = β n2 . Then:
(a) Exact Cholesky volume formula (uniform β-Hermitian formulation following Joe [8], LKJ
[11], and Forrester [4]):


βj
n−2
Y Γ 2 +1

.
VolD (Enβ ) = π D/2
(8)
β(n−1)
Γ
+
1
j=0
2

6


Figure 2: Octant dual phase diagram and exact 6D cut-polytope hierarchy. (a) Barycentric
octant phase diagram on a + b + c = 1 contrasting the Steiner Roman region of E3◦ (reciprocal-triangle
◦
boundary, solid red) with the nested acute reciprocal-triangle medial simplex of Ksym
(dashed
1
green, volume 12 per octant). (b) Complete 6D Mahler hierarchy displaying MS (∆6 ) < LB(E4 ) <
−
◦
6
MS (CUT4 ) < MS (Q6 ) = MS (Q+
3 ⊕1 Q3 ) < MS (hγ6 ) < MS (B2 ).
(b) Exact inradius and circumradius. The largest inscribed and smallest circumscribed
Euq
clidean balls centered at 0 have exact radii rin (Enβ ) =

q

n
β
2(n−1) and Rout (En ) =

n(n−1)
, giving
2

the universal β-independent radius ratio Rout /rin = n − 1.
(c) Sharp negative self-polar inclusion. For every n ≥ 2 and β ∈ {1, 2, 4},
2
− Enβ ⊆ (Enβ )◦ ,
n

(9)

n
1
In − n−1
Jn ∈ Enβ .
and the constant n2 is sharp, attained at X = Jn ∈ Enβ and Y = n−1

(d) Unconditional non-symmetric Mahler Conjecture for the correlation elliptope family.
For every n ≥ 2 and β ∈ {1, 2, 4},
MS (Enβ ) ≥ LB(n, β) :=

 D

2
n

VolD (Enβ )2 ≥ MS (∆D ) =

(D + 1)D+1
,
(D!)2

(10)

with equality if and only if (n, β) = (2, 1) and strict exponential separation for all other pairs.
Asymptotically as n → ∞,
lim inf Eff D (Enβ ) ≥ e−1/2 ≈ 0.606531 >
n→∞

e
≈ 0.432583 = lim Eff D (∆D ),
D→∞
2π

(11)

providing an unconditional exponential Mahler margin of at least (2π/e3/2 )D ≈ (1.4020)D .
Proof. For (a), write every positive-definite correlation matrix X = In + M (x) ∈ int(Enβ ) in unique
Cholesky
form X = LL∗ where L is lower triangular over Fβ with positive real diagonal Lii =
q
β(i−1)

1 − ∥vi ∥22 > 0 and strictly lower row vectors vi = (Li,1 , . . . , Li,i−1 ) ∈ B2
(i = 2, . . . , n). In
row order, Xi,1 , . . . , Xi,i−1 depend linearly on vi via the lower-triangular leading (i − 1) × (i − 1)
Q
β
block of L, whose real Jacobian determinant is i−1
k=1 Lkk . Multiplying over Ri = 2, . . . , n yields
Qn
2
β(n−i)/2
dx = i=2 (1 − ∥vi ∥2 )
dvi , which decouples completely across rows! Using B d (1 − ∥v∥22 )a dv =
2

π d/2 Γ(a + 1)/Γ(d/2 + a + 1) with d = β(i − 1) and a = β(n − i)/2 (so d/2 + a + 1 = β(n−1)
+ 1) and
2
re-indexing j = n − i gives (8).

7


For (b), every X ∈ Enβ satisfies |Xij | ≤ 1 by 2×2 principal minors, hence ∥x∥22 = i<j |Xij |2 ≤ n2 ,
p
attained at X = Jn , giving Rout = n(n − 1)/2. For the inradius, every hollow Hermitian matrix
2
M (x) has tr(M (x)) = 0 and ∥M (x)∥2F =
q2∥x∥2 . Since the minimum eigenvalue of any traceless


P

Hermitian matrix satisfies λmin (M ) ≥ −

n−1
n ∥M ∥F (by Cauchy-Schwarz on the remaining n − 1

q

n
2(n−1) guarantees λmin (M (x)) ≥ −1, i.e., In + M (x) ⪰ 0. Equality holds at

n
1
n
Y = n−1
In − n−1
Jn ∈ ∂Enβ , whose off-diagonal vector has squared norm n2 (n − 1)−2 = 2(n−1)
.
β
For (c), let X = In + M (x), Y = In + M (y) ∈ En . Since X, Y ⪰ 0, we have Re tr(XY ) ≥ 0,
whence ⟨x, − n2 y⟩ = − n1 Re tr(M (x)M (y)) = n1 (n − Re tr(XY )) ≤ 1, proving − n2 Enβ ⊆ (Enβ )◦ . At
n
1
X = Jn = 11T and Y = n−1
In − n−1
Jn , we have Y 1 = 0, so tr(XY ) = 0 and ⟨x, − n2 y⟩ = 1, proving

eigenvalues), ∥x∥2 ≤

sharpness.
For (d), (9) immediately gives Vol((Enβ )◦ ) ≥ ( n2 )D Vol(Enβ ), establishing the first inequality in (10).
Set L = β(n−1)
(so D = nL = βn(n−1)
), m = n − 2, and Q(n, β) = LB(n, β)/MS (∆D ), so
2
2
m
X
2π
βj
ln Q(n, β) = D ln
+2
ln Γ
+ 1 − 2(n − 1) ln Γ(L + 1) + 2 ln(D!) − (D + 1) ln(D + 1).
n
2
j=1


By Binet’s/Robbins’s explicit Stirling bounds [14], valid for every real x > 0 (including half-integers
1
xj = j/2 when β = 1), x ln x − x + 12 ln(2πx) < ln Γ(x + 1) < x ln x − x + 12 ln(2πx) + 12x
. Applying
βj
the lower bound at xj = 2 (j = 1, . . . , m) yields
2

m
X
j=1


ln Γ

m
X
m(m + 1)
βj
m(m + 1) β
j ln j − β
+1 >β
ln + β
+ m ln(πβ) + ln(m!).
2
2
2
2
j=1


Because t 7→ t ln t is strictly convex on [1, ∞), the trapezoidal rule on the integers j = 1, . . . , m
P
2
m(m+1)
gives m
ln m − m 4−1 , while Robbins’s lower bound gives ln(m!) > m ln m − m +
j=1 j ln j ≥
2
β(m+1)
1
1
and n−1
2 ln(2πm). Applying the upper bound to 2(n − 1) ln Γ(L + 1) (noting L =
2
6L = 3β )
1
yields 2(n − 1) ln Γ(L + 1) < β(m + 1)2 ln β(m+1)
− β(m + 1)2 + (m + 1) ln(πβ(m + 1)) + 3β
. Finally,
2
1
1
1
2 ln(D!) − (D + 1) ln(D + 1) > D ln D − 2D + ln(2π) − 1 − D (using (D + 1) ln(1 + D ) < 1 + D ), where
D ln D = D ln β2 + D ln n + D ln(m + 1). Substituting all four bounds into ln Q(n, β), the coefficients
2
− m 4−1 + (m +
of ln(β/2) and ln n cancel identically, the polynomial terms simplify via − m(m+1)
2
3
1)2 − (m + 2)(m + 1) = − 34 (m + 1)2 = − 32 D
β + 4 (m + 1), and the ln m and ln(m + 1) terms pair cleanly
m
m
1
1
as ( βm(m+1)
+ m) ln m+1
= − ln(1 + m
) > −m
).
− ln(m + 1) > − β(m+1)
− 1 − ln(n − 1) (using ln m+1
2
2

Collecting every term gives the explicit closed-form lower bound valid for all n ≥ 3 and β ∈ {1, 2, 4}:
β
(n − 1) − (n − 2) − ln(πβ) − ln(n − 1)
4

1
1
1
+ ln 2π(n − 2) + ln(2π) − 2 −
−
.
2
D 3β


ln Q(n, β) > Λ(n, β) := D ln(2π) −

3
2


+

(12)

We now prove Λ(n, β) > 0 explicitly for every n ≥ 10 and β ∈ {1, 2, 4}. For n ≥ 10 (D ≥
33
45β ≥ 45), we have: (i) ln(2π) − 32 > 100
(since e0.33 < 1.4019 < 2π/e3/2 , Certificate C11); (ii)
1
1
7
7
− ln(πβ) + ln(2π) + 2 ln(2π) = 2 ln(8π) − ln β > 23 − 20
β (since 8π > e3 and ln β < 20
β for
1
1
1
1
1
1
β ∈ {1, 2, 4}); (iii) − ln(n − 1) + 2 ln(n − 2) = − 2 ln(n − 1) − 2 ln(1 + n−2 ) > − 5 (n − 1) − 16 (using
1
1
1
1
ln x ≤ x/e for all x > 0 with 2e > 5, and 2(n−2)
≤ 16
); and (iv) 32 − 2 − 16
− 45
− 13 > −1 (Lean
Theorem robbins_lambda_constant_checks). Multiplying (12) by 200 therefore gives, for every
n ≥ 10 and β ∈ {1, 2, 4},
200 Λ(n, β) > 33βn2 + (17β − 240)n − 120β + 240 ≥ 33n2 − 223n + 120 > 0,
verified unconditionally for all n ≥ 10, β ≥ 1 in Lean Theorem all_n_beta_robbins_lambda_
quadratic_positive. All 27 finite cases (n ∈ {2, . . . , 10}, β ∈ {1, 2, 4}) are certified in exact zero-float
rational arithmetic in Certificate C10 (with base cases n ≤ 5 also checked in Lean Theorems 12
to 14), completing the unconditional proof of (10) and (11).

8


Table 1: Exact Cholesky volumes VolD (Enβ ) and unconditional self-polar Mahler lower bounds
LB(n, β) = (2/n)D VolD (Enβ )2 across β ∈ {1, 2, 4} (Theorem 5.1).
Algebra (β)

n

D

VolD (Enβ )

LB(n, β)

LB/MS (∆D )

Eff LB

R (β = 1)
R (β = 1)
R (β = 1)
R (β = 1)
R (β = 1)

2
3
4
5
6

1
3
6
10
15

2
π 2 /2
32π 2 /27
3π 6 /128
8192π 6 /253125

4
2π 4 /27
16π 4 /729
12
9π /(16 · 510 )
26 12
2 π /(327 · 512 )

1.0000
1.0147
1.3458
2.4571
6.2542

1.0000
0.7436
0.6565
0.6185
0.5994

C (β = 2)
C (β = 2)
C (β = 2)

2
3
4

2
6
12

3

π
π /4
π 6 /108

6

π2
4π /729
π 12 /(212 · 1082 )

1.4622
3.3206
14.6555

1.0000
0.7631
0.6859

H (β = 4)
H (β = 4)

2
3

4
12

π 2 /2
π 6 /288

π 4 /4
2 π /(312 · 2882 )

4.4886
65.0622

1.0000
0.7767

12 12

Figure 3: Unconditional all-(n, β) self-polar Mahler lower bounds for Enβ . (a) Self-polar
efficiency lower bound Eff LB (Enβ ) versus n ∈ [3, 40], displaying the finite-n minimum at n = 12
for β = 1 before ascending to the universal limit e−1/2 ≈ 0.6065, well above the simplex limit
e/(2π) ≈ 0.4326. (b) Exponential separation log10 (LB(Enβ )/MS (∆D )) versus dimension D (solid
curves) together with the explicit Robbins-Stirling/trapezoidal lower bound Λ(n, β) (dotted curves)
and asymptotic slope (2π/e3/2 )D .

6

Verification Architecture and Honest Formalization Scope

Every quantitative claim in this paper is backed by four independent verification layers:
1. Layer 1 (Zero-Float Exact-Q Certificates). scripts/verify_zero_float.py passes
AST_AUDIT=(0,0,0) (zero float literals, zero float() calls, zero floating-point
imports) and
√
emits 12 SHA-256
certificates
(C01
through
C12)
covering
the
exact
Q(
3)[π]
cancellation
for
√
4 3π
14
◦
◦
Vol(E3 ) = 9 , the pure-rational 3 decomposition of Ksym , first-principles exact 6D construc−
◦
tions of CUT4 , Q+
3 ⊕1 Q3 , and hγ6 , Cholesky volumes for n = 2, . . . , 8, sharp witness and
radii checks for n = 2, . . . , 20, and all 27 pairs (n ≤ 10, β ∈ {1, 2, 4}) of the self-polar Mahler
dominance bound.
2. Layer 2 (Adversarial Independent Testing). tests/test_all.py runs 10 independent
tests under pytest -v -W error, including 2D numerical quadrature, direct coordinate Monte
◦ , E R , and E C , independent 6D ConvexHull verification, missing-facet K (t)
Carlo for E3◦ , Ksym
3
4
3
monotonicity checks, explicit analytic Λ(n, β) verification up to n = 60, and 50-digit mpmath
constant audits.

9


Table 2: Honest scope of all 16 pure-Init Lean 4.36.0 theorems (EqPuzzleElliptope.Basic): 5
universal identities and 11 scalar arithmetic checks (zero Classical.choice).
Lean Theorem

Exact Scalar / Algebraic Statement Checked in Lean

Category

all_n_triNum_identity
all_n_self_polar_witness_
arithmetic
all_n_radii_ratio_arithmetic
all_n_beta_robbins_lambda_
quadratic_positive
asymptotic_self_polar_margin_
all_d
elliptope3_dual_cancellation_
arithmetic
elliptope3_mahler_ordering_
arithmetic
sym_elliptope3_dual_and_
split_arithmetic
sym_elliptope3_eff_gt_973_
arithmetic
cut4_free_sum_arithmetic

∀n, 2 triNum(n) = n(n + 1)
∀n ≥ 2, witnessRowSum(n) = 0 &
2 triNum(n − 1) = n(n − 1)
∀n ≥ 2, 2(n − 1) triNum(n − 1) = n(n − 1)2
∀n ≥ 10, β ≥ 1, 33βn2 + (17β − 240)n − 120β + 240 > 0

Universal
Universal
Universal
Universal

4π 2 /e3 ∈ (1.40192 , 1.40202 ) & ∀d ≥ 1, 10000d < 14019d

Universal

Scalar identity 2/3 + 4(1/3 − 1/2) = 0 & 4(1/9) = 4/9

Scalar check

√
Bracketed check 64/9 < 32/3 < (2/9) 3π 3 < (16/9)π 2

Bracketed Q

cut4_hanner_and_demihypercube_
arithmetic
elliptope_real_n3_n4_n5_
arithmetic
elliptope_complex_n2_n3_n4_
arithmetic
elliptope_quat_n2_n3_arithmetic
hierarchy_6D_strict_chain_
arithmetic
robbins_lambda_constant_checks

8(1/12
√ + 3/6) = 14/3 &
(2/9) 3π 3 < 7π 2 /6 + 14/3 < 16π 2 /9
Bracketed check
((7/6)π 2 + 14/3)/((16/9)π 2 ) > (973/1000)3
Computable det3 = 16 & scalar checks
(128/45)(8/9) = 1024/405
Scalar checks (128/5)(2/9) = 46 /6! &
(8/9)(344/45) = (43/36)(256/45)
Bracketed checks for β = 1, n ∈ {3, 4, 5}

Bracketed Q

Bracketed Q

Bracketed checks for β = 2, n ∈ {2, 3, 4}

Bracketed Q

Bracketed Q
Scalar check
Scalar check

Bracketed checks for β = 4, n ∈ {2, 3}
Bracketed Q
Bracketed 6D ordering check
Bracketed Q
∆6 < LB(E4 ) < CUT4 < Q6 < hγ6◦ < B26
Bracketed checks 8π > e3 , 2e > 5, 1/16 + 1/45 + 1/3 < 1/2 Bracketed Q

3. Layer 3 (Pure-Init Lean 4.36.0 Arithmetic Consistency Checks & Universal Identities). The file lean/EqPuzzleElliptope/Basic.lean compiles under Lean 4.36.0 with warnings
treated as errors, zero sorry, zero Classical.choice, zero custom axioms, and passes independent kernel replay via leanchecker. Table 2 lists all 16 theorems. Honest scope boundary:
Lean mechanizes 5 universal all-n, all-(n, β), and all-d integer and algebraic identities (including
the quadratic positivity 33βn2 + (17β − 240)n − 120β + 240 > 0 backing Theorem 5.1(d) for all
n ≥ 10) plus 11 scalar arithmetic consistency checks (exact fraction cancellations, computable
det3 = 16, and cleared-denominator rational-bracket inequalities). Lean does not formalize
elliptopes, PSD matrices, Cholesky integration, Steiner Roman surface integration, SDP polarity,
6D polytope geometry, or Robbins-Stirling real analysis, all of which are proved analytically in
Sections 2 to 4 and cross-checked numerically in Layers 1 and 2.
4. Layer 4 (Visual, Checksum, and Build Audit). All three 300-DPI figures are generated
directly from exact formulas and visually inspected; the PDF compiles cleanly with zero warnings,
and SHA256SUMS records integrity hashes for every repository file.

References
[1] G. Blekherman, P. A. Parrilo, and R. R. Thomas (eds.), Semidefinite Optimization and Convex
Algebraic Geometry, MOS-SIAM Series on Optimization, Vol. 13, SIAM, Philadelphia, 2013
(Ch. 5).
[2] J. Bourgain and V. D. Milman, New volume ratio properties for convex symmetric bodies in Rn ,
Invent. Math. 88 (1987), 319-340.
[3] M. M. Deza and M. Laurent, Geometry of Cuts and Metrics, Algorithms and Combinatorics,
Vol. 15, Springer, Berlin, 1997.

10


[4] P. J. Forrester, Log-Gases and Random Matrices, London Math. Soc. Monogr. Ser., Vol. 34,
Princeton Univ. Press, Princeton, 2010.
[5] M. X. Goemans and D. P. Williamson, Improved approximation algorithms for maximum cut
and satisfiability problems using semidefinite programming, J. ACM 42 (1995), no. 6, 1115-1145.
[6] O. Hanner, Intersections of translates of convex bodies, Math. Scand. 4 (1956), 65-87.
[7] H. Iriyeh and M. Shibata, Symmetric Mahler’s conjecture for the volume product in the three
dimensional case, Duke Math. J. 169 (2020), no. 6, 1077-1134.
[8] H. Joe, Generating random correlation matrices based on partial correlations, J. Multivariate
Anal. 97 (2006), no. 10, 2177-2189.
[9] G. Kuperberg, From the Mahler conjecture to Gauss linking integrals, Geom. Funct. Anal. 18
(2008), 870-892.
[10] M. Laurent and S. Poljak, On a positive semidefinite relaxation of the cut polytope, Linear
Algebra Appl. 223/224 (1995), 439-461.
[11] D. Lewandowski, D. Kurowicka, and H. Joe, Generating random correlation matrices based on
vines and extended onion method, J. Multivariate Anal. 100 (2009), no. 9, 1989-2001.
[12] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68 (1939),
93-102.
[13] M. Meyer and A. Pajor, On the Blaschke-Santaló inequality, Arch. Math. 55 (1990), 82-93.
[14] H. Robbins, A remark on Stirling’s formula, Amer. Math. Monthly 62 (1955), no. 1, 26-29.
[15] P. Rostalski and B. Sturmfels, Dualities in convex algebraic geometry, arXiv:1006.4894 (2010).
[16] P. J. Rousseeuw and G. Molenberghs, The shape of correlation matrices, Amer. Statist. 48
(1994), no. 4, 276-279.
[17] L. A. Santaló, Un invariante afín para los cuerpos convexos del espacio de n dimensiones,
Portugaliae Math. 8 (1949), 155-161.

11

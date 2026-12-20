# Exact Polar Duals of Truncated Hausdorff and Caratheodory-Toeplitz Moment Bodies: 3D Twisted Cubic Reversal, All-Dimension Fejer-Riesz Boundary Recursion, Golden-Ratio Elliptic 6D Dual, and Elementary Constant-Efficiency Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3JZCJ3RDFE9EJA7Z/](https://airr.science/papers/ARR-2026-3JZCJ3RDFE9EJA7Z/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3JZCJ3RDFE9EJA7Z/ARR-2026-3JZCJ3RDFE9EJA7Z-v1.pdf](https://airr.science/papers/ARR-2026-3JZCJ3RDFE9EJA7Z/ARR-2026-3JZCJ3RDFE9EJA7Z-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3JZCJ3RDFE9EJA7Z` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c30
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263jzcj3rdfe9eja7z.v1](https://n2t.net/ark:/77985/a1arr20263jzcj3rdfe9eja7z.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Polar Duals of Truncated Hausdorff and Caratheodory-Toeplitz Moment Bodies: 3D Twisted Cubic Reversal, All-Dimension Fejer-Riesz Boundary Recursion, Golden-Ratio Elliptic 6D Dual, and Elementary Constant-Efficiency Bounds. AIRR.SCIENCE, ARR-2026-3JZCJ3RDFE9EJA7Z (v1). https://airr.science/papers/ARR-2026-3JZCJ3RDFE9EJA7Z/

```bibtex
@article{arr_2026_3jzcj3rdfe9eja7z,
  author  = {Lluis Eriksson},
  title   = {{Exact Polar Duals of Truncated Hausdorff and Caratheodory-Toeplitz Moment Bodies: 3D Twisted Cubic Reversal, All-Dimension Fejer-Riesz Boundary Recursion, Golden-Ratio Elliptic 6D Dual, and Elementary Constant-Efficiency Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3JZCJ3RDFE9EJA7Z (v1)},
  url     = {https://airr.science/papers/ARR-2026-3JZCJ3RDFE9EJA7Z/},
}
```

## Abstract

The primal volumes of the two classical finite moment bodies, the truncated Hausdorff moment body M_d([-1,1]) and the Carath\'eodory-Toeplitz trigonometric moment body T_2m C^m R^2m, have been known for decades through Karlin and Shapley (1953) and the canonical/Verblunsky moment theory of Chang, Kemperman, and Studden (1993), Dette and Studden (1997), and Simon (2005). By contrast, their polar dual bodies, which correspond to cones of nonnegative algebraic and trigonometric polynomials via the Markov-Lukacs and Fej\'er-Riesz theorems, have resisted exact Mahler volume evaluation even in low dimensions. We resolve the polar dual geometry and Santal\'o volume product M_S(K) across both families in five main theorems. First, for the 2D parabolic cap M_2([-1,1]), we derive the exact polar dual area A(t) = 1t^2(1-t^2) + (1/t)t^3 along (0,t^2), yielding M_S(M_2) = 8.1187819574 > 8 = M_S(Q_2) (beating the square despite lacking central symmetry), together with its exact parabolic-lens symmetrization M_S(L_2) = (16+4)/3. Second, for the 3D twisted cubic moment body M_3([-1,1]), we prove that every boundary point of (M_3-(0,y,0))^ lies either on one ruled surface or on two congruent teardrop endpoint faces whose unique external apex is (1-x)(1-x^2), yielding the exact three-term closed-form volume \[ V_3(y) = 23y^2(1-y)^2 + y+36y^5/2(1-y)^3/2\! (- \! (2 y1-y)) + 112y^3 \! (1+3y1-y). \] Its Santal\'o minimum at y_3^* = 0.5838809898 gives M_S(M_3) = 10.2805198012 < 32/3 = M_S(Q_3), revealing a sharp d=2 to d=3 hypercube reversal while staying 1.4457 times above the 3-simplex _3. Third, for every even dimension 2m 4, we prove by a six-line block-triangular row reduction that the Fej\'er-Riesz root factorization P(t) = (1- (t-a))Q(t) has exact 2m 2m cone-volume Jacobian J_2m(u) = 4(1+ _k=1^m-1u_k)/(2- u_1)^2m, yielding the universal polar dual volume recursion \[ _2m(T_2m^

## Full Text

AIRR.SCIENCE · ARR-2026-3JZCJ3RDFE9EJA7Z v1 [Mathematics] 19 Dec 2026

Exact Polar Duals of Truncated Hausdorff and
Carathéodory-Toeplitz Moment Bodies: 3D Twisted
Cubic Reversal, All-Dimension Fejér-Riesz Boundary
Recursion, Golden-Ratio Elliptic 6D Dual, and
Elementary Constant-Efficiency Bounds
Lluis Eriksson
editor@airr.science
December 18, 2026

Abstract
The primal volumes of the two classical finite moment bodies, the truncated Hausdorff moment
body Md ([−1, 1]) and the Carathéodory-Toeplitz trigonometric moment body T2m ⊂ Cm ∼
= R2m ,
have been known for decades through Karlin and Shapley (1953) and the canonical/Verblunsky
moment theory of Chang, Kemperman, and Studden (1993), Dette and Studden (1997), and
Simon (2005). By contrast, their polar dual bodies, which correspond to cones of nonnegative
algebraic and trigonometric polynomials via the Markov-Lukacs and Fejér-Riesz theorems, have
resisted exact Mahler volume evaluation even in low dimensions.
We resolve the polar dual geometry and Santaló volume product MS (K) across both families in
five main theorems. First, for the 2D parabolic cap M2 ([−1, 1]), we derive the exact polar dual area
arctan(1/t)
1
A(t) = t2 (1−t
along (0, t2 ), yielding MS (M2 ) = 8.1187819574 . . . > 8 = MS (Q2 )
2) +
t3
(beating the square despite lacking central symmetry), together with its exact parabolic-lens
symmetrization MS (L2 ) = (16 + 4π)/3. Second, for the 3D twisted cubic moment body
M3 ([−1, 1]), we prove that every boundary point of (M3 − (0, y, 0))◦ lies either on one ruled
surface or on two congruent teardrop endpoint faces whose unique external apex is (1 − x)(1 − x2 ),
yielding the exact three-term closed-form volume


 r y 
2
y+3
1 + 3y
1
V3 (y) = 2
+
π
−
arctan
2
ln
.
+
3y (1 − y)2
1−y
12y 3
1−y
6y 5/2 (1 − y)3/2
Its Santaló minimum at y3∗ = 0.5838809898 . . . gives MS (M3 ) = 10.2805198012 . . . < 32/3 =
MS (Q3 ), revealing a sharp d = 2 to d = 3 hypercube reversal while staying 1.4457 times above
the 3-simplex ∆3 . Third, for every even dimension 2m ≥ 4, we prove by a six-line block-triangular
row reduction that the Fejér-Riesz root factorization P (t) = (1−cos(t−a))Q(t) has exact 2m×2m
Pm−1
cone-volume Jacobian J2m (u) = 4(1 + Re k=1 uk )/(2 − Re u1 )2m , yielding the universal polar
dual volume recursion

P
m−1
Z
1
+
Re
u
k
k=1
4π
◦
Vol2m (T2m
)=
dλ2m−2 (u).
◦
m T2m−2
(2 − Re u1 )2m
Fourth,
applying this√recursion at m = 2 and m = 3 yields the exact 4D polar dual Vol4 (T4◦ ) =
√
2 3 2
2 3 4
9 π (MS (T4 ) = 27 π >√MS (Q4 )) and, via an explicit two-step exact algebraic reduction
certificate over Q[B] and Q( 5)[c] with zero numerical guessing, the exact 6D spectrahedral dual
volume
√

√
51/4 π 2 
5− 5
◦
2
2
2
Vol6 (T6 ) =
22 E(k ) − (11 − 5) K(k ) ,
k =
,
90
10
giving MS (T6 ) = 5.8056372321 . . . > 256/45 = MS (Q6 ). Fifth, a three-line Fejér-Toeplitz
◦
positive semidefinite congruence proves Diag(2ρk (c))T2m ⊆ T2m
for every unit vector c ∈ S m ,
establishing the unconditional elementary all-m Blaschke-Santaló efficiency barrier Eff 2m (T2m ) >

1


2
1 (m+1)e 1/(2m)
> 1e without Fourier analysis and certifying the non-symmetric Mahler inequality
e
2
MS (T2m ) > MS (∆2m ) over exact Q for all m = 1, . . . , 12 (d = 2, 4, . . . , 24). All algebraic

certificates, 12 zero-float exact-Q JSON checks, 10 independent numerical/Monte Carlo tests, and
16 pure-Init Lean 4.36.0 algebraic and scalar-consistency theorems are archived reproducibly.

1

Introduction and Classical Prior Art

For a convex body K ⊂ Rd with nonempty interior, its polar dual with respect to an interior point
z ∈ int(K) is K z = (K − z)◦ = {u ∈ Rd : ⟨u, x − z⟩ ≤ 1 for all x ∈ K}, and its affine-invariant
Mahler volume (Santaló volume product) is
MS (K) =

min Vold (K) Vold (K − z)◦ ,

(1)


z∈int(K)

attained at the unique Santaló point zS (K) [10]. The Blaschke-Santaló inequality bounds MS (K) ≤
MS (B2d ) = π d /Γ(d/2 + 1)2 , while Mahler’s conjecture [9] predicts MS (K) ≥ MS (∆d ) = (d +
1)d+1 /(d!)2 for general convex bodies and MS (K) ≥ MS (Qd ) = 4d /d! for centrally symmetric
bodies. Dimension-independent lower bounds on the Blaschke-Santaló efficiency
Eff d (K) =

MS (K)
MS (B2d )

!1/d

(2)

were established by Bourgain and Milman [1] and sharpened by Kuperberg [8] via deep analytic
methods.
In convex algebraic geometry, two canonical non-polytopal families of convex bodies arise from
the finite moment problem on a compact interval and on the unit circle [6, 7]:
1. The truncated Hausdorff moment body on [−1, 1]:
Md ([−1, 1]) = conv (s, s2 , . . . , sd ) ∈ Rd : s ∈ [−1, 1] .


Its primal volume was computed in closed form by Karlin and Shapley [6] (rescaled from [0, 1]
to [−1, 1] by Jacobian 2d(d+1)/2 ):
Vold Md ([−1, 1]) =


d
Y
2k ((k − 1)!)2

(2k − 1)!

k=1

(3)

.

In particular, Vol1 (M1 ) = 2, Vol2 (M2 ) = 4/3, and Vol3 (M3 ) = 16/45.
2. The Carathéodory-Toeplitz trigonometric moment body in Cm ∼
= R2m :
T2m = conv (eiθ , e2iθ , . . . , emiθ ) ∈ Cm : θ ∈ [0, 2π] = z ∈ Cm : Tm (1, z1 , . . . , zm ) ⪰ 0 ,


where Tm (1, z1 , . . . , zm ) is the (m + 1) × (m + 1) Hermitian Toeplitz matrix with entry zb−a
(z0 = 1, z−k = z̄k ). Via the Schur/Verblunsky canonical parameterization (α1 , . . . , αm ) ∈ Dm
Q
2 2(m−k) , giving the classical primal volume
[3, 4, 11], the complex Jacobian is m−1
k=1 (1 − |αk | )
Vol2m (T2m ) =

m  Z 1
Y

π

j=1

0

(1 − u)

2(j−1)


du =

πm
2m m! m
=
π .
(2m − 1)!!
(2m)!

(4)

In particular, Vol2 (T2 ) = π, Vol4 (T4 ) = π 2 /3, and Vol6 (T6 ) = π 3 /15.
Neither Md ([−1, 1]) (d ≥ 2) nor T2m (m ≥ 2) is centrally symmetric, yet T2m carries an exact
SO(2) phase symmetry (z1 , . . . , zm ) 7→ (eiα z1 , . . . , eimα zm ) whose unique fixed point is the origin
0 ∈ int(T2m ). By the uniqueness of the Santaló point, zS (T2m ) = 0 for every m ≥ 1. Under polarity,
n

(Md ([−1, 1]) − z)◦ = u ∈ Rd : 1 +

d
X

uk zk −

k=1

n

◦
T2m
= w ∈ Cm : 1 + Re

o

uk sk ≥ 0 ∀s ∈ [−1, 1] ,

(5)

k=1
m
X
k=1

2

d
X

o

wk eikθ ≥ 0 ∀θ ∈ [0, 2π] ,

(6)


where in (6) we use the sign convention w 7→ −w, which preserves volume since det(−I2m ) = 1
P
◦ ). We identify T ◦ with this negated copy throughout
(explicitly, {w : 1 + Re wk eikθ ≥ 0} = −T2m
2m
for notational transparency with nonnegative trigonometric polynomials.
Contributions. This paper establishes five results spanning both moment families:
• Theorem 2.1 (2D Parabolic Cap and Lens): Exact polar dual area A(t) of M2 ([−1, 1]),
exact transcendental Santaló equation giving MS (M2 ) = 8.1187819574 . . . > 8 = MS (Q2 ),
and exact symmetrized parabolic lens Mahler volume MS (L2 ) = (16 + 4π)/3.
• Theorem 2.3 (3D Twisted Cubic and Sharp Hypercube Reversal): Complete MarkovLukacs boundary decomposition of (M3 ([−1, 1]) − (0, y, 0))◦ into one ruled surface and two
congruent teardrop endpoint faces, exact three-term closed-form volume V3 (y), and exact
Santaló optimum MS (M3 ) = 10.2805198012 . . . < 32/3 = MS (Q3 ).
• Theorem 3.1 (All-m Fejér-Riesz Boundary Recursion): Elementary six-line blocktriangular determinant proof for all m ≥ 2 establishing the exact integral recursion for
◦ ) over T ◦
Vol2m (T2m
2m−2 .
• Theorem 4.1√(Exact 4D and Golden-Ratio Elliptic 6D Duals): Closed-form evaluations
√
√
1/4 2
Vol4 (T4◦ ) = 2 9 3 π 2 and Vol6 (T6◦ ) = 5 90π (22E(k 2 ) − (11 − 5)K(k 2 )) at k 2 = (5 − 5)/10,
√
proved rigorously via two exact algebraic reduction certificates over Q[B] and Q( 5)[c], showing
persistent hypercube dominance MS (T2m ) > MS (Q2m ) for m = 1, 2, 3.
• Theorem 5.1 (Elementary All-m Efficiency Barrier and d ≤ 24 Mahler Certificates):
A three-line Fejér-Toeplitz positive semidefinite congruence proving Eff 2m (T2m ) > 1/e unconditionally for every m ≥ 1 and certifying MS (T2m ) > MS (∆2m ) over exact Q for every even
dimension d = 2, 4, . . . , 24.

2

2D Parabolic Cap M2 ([−1, 1]) and 3D Twisted Cubic M3 ([−1, 1])

2.1

Exact Polar Dual of the 2D Parabolic Cap and Parabolic Lens

Theorem 2.1 (2D Parabolic Cap and Lens Symmetrization). Let M2 ([−1, 1]) = {(x, y) ∈ R2 : x2 ≤
y ≤ 1}, with Vol2 (M2 ([−1, 1])) = 4/3.
(a) By reflection symmetry (x, y) 7→ (−x, y), the Santaló point lies on the vertical axis (0, y0 ) with
y0 = t2 , t ∈ (0, 1). For every t ∈ (0, 1), the polar dual (M2 ([−1, 1]) − (0, t2 ))◦ has exact area
A(t) = Vol2 (M2 ([−1, 1]) − (0, t2 ))◦ =


1
arctan(1/t)
+
.
t2 (1 − t2 )
t3

(7)

(b) The unique Santaló minimum occurs at the unique root t∗ ∈ (0, 1) of
3(1 − t2 )2 (1 + t2 ) arctan(1/t) = t(3t4 + 4t2 − 3),

(8)

namely t∗ = 0.796189798928 . . . (y2∗ = (t∗ )2 = 0.633918195957 . . .), yielding
Vol2 (M2 − (0, y2∗ ))◦ = 6.0890864681 . . . ,


MS (M2 ([−1, 1])) = 8.1187819574 . . . > 8 = MS (Q2 ).
(c) The centrally symmetric parabolic lens L2 = {(x, z) ∈ R2 : |z| ≤ 1 − x2 } (affinely equivalent
to (M2 − (0, 21 )) ∩ (−(M2 − (0, 21 )))) satisfies Vol2 (L2 ) = 8/3, Vol2 (L◦2 ) = 2 + π/2, and
MS (L2 ) = (16 + 4π)/3 = 9.5221235381 . . . (96.48% of the disk π 2 ).

3


Proof. For part (a), a supporting line ⟨u, (s, s2 − t2 )⟩ ≤ 1 corresponds to a nonnegative quadratic
P (s) = (1 + u2 t2 ) − u1 s − u2 s2 ≥ 0 on [−1, 1]. The extreme rays are the top edge y = 1, giving
the single vertex vtop = (0, 1/(1 − t2 )), together with the tangents at (s, s2 ) for s ∈ [−1, 1], namely
P (s) ∝ (s − r)2 = s2 − 2rs + r2 , which after normalizing r2 + t2 = 1 + u2 t2 yields the smooth
boundary arc


2r
−1
γ(r) =
,
,
r ∈ [−1, 1].
r2 + t2 r2 + t2
Thus (M2 − (0, t2 ))◦ decomposes into the sector swept by γ(r) from the origin plus two congruent
2
triangles with vertices (0, 0), vtop , and γ(±1). Since det(γ(r), γ ′ (r)) = (r2 +t
2 )2 , the sector over
r ∈ [−1, 1] has area
1
Aarc (t) =
2

2 dr
1
r
1
r 1
arctan(1/t)
= 2
=
+
arctan
+
.
2 + t2 )2
2 (r 2 + t2 )
3
2)
(r
2t
2t
t
t
(1
+
t
t3
−1
−1

Z 1


1
2
−1
The two congruent triangles with vertices (0, 0), vtop = (0, 1−t
2 ), and γ(±1) = (± 1+t2 , 1+t2 ) have
combined area
!
2
0
1
2
2
1+t
Atri (t) = 2 · det
=
.
1
−1
2 )(1 + t2 )
2
(1
−
t
1−t2
1+t2
2

2

1
2
1−t +2t
1
Because t2 (1+t
2 ) + (1−t2 )(1+t2 ) = t2 (1−t2 )(1+t2 ) = t2 (1−t2 ) , summing Aarc (t) + Atri (t) yields (7) identically.
For part (b), differentiating (7) gives

A′ (t) =

t(3t4 + 4t2 − 3) − 3(1 − t2 )2 (1 + t2 ) arctan(1/t)
.
t4 (1 − t2 )2 (1 + t2 )

Since y0 7→ Vol2 ((M2 − (0, y0 ))◦ ) is strictly convex on (0, 1) and diverges as y0 → 0+ or 1− , its unique
minimum is the unique root t∗ ∈ (0, 1) of (8). Certificate C01 brackets t∗ ∈ [0.796189, 0.796190] over
exact Q and proves MS (M2 )R> 8.1187 > 8.
1
For part (c), Vol2 (L2 ) = 2 −1
(1 − x2 ) dx = 8/3. By fourfold symmetry, (u, v) ∈ L◦2 with u, v ≥ 0
satisfies ux + v(1 − x2 ) ≤ 1 for all p
x ∈ [0, 1]. The maximum occurs at x = u/(2v) when u ≤ 2v
(giving v + u2 /(4v) ≤ 1, i.e., u ≤ 2 v(1 − v) for v ∈ [1/2, 1]) Rand at
(giving
p x = 1 when u1≥ 2v
1
1
π
u ≤ 1 for v ∈ [0, 1/2]). Thus the first-quadrant area is 2 + 1/2 2 v(1 − v) dv = 2 + 8 , giving
Vol2 (L◦2 ) = 2 + π/2 and MS (L2 ) = (16 + 4π)/3.

2.2

Exact 3D Twisted Cubic Polar Dual and Sharp d = 2 to d = 3 Reversal

The 3D truncated Hausdorff moment body M3 ([−1, 1]) = conv{(s, s2 , s3 ) : s ∈ [−1, 1]} is invariant
under (x1 , x2 , x3 ) 7→ (−x1 , x2 , −x3 ), so its Santaló point lies on the symmetry axis (0, y, 0) with
y ∈ (0, 1). By (5), u = (u1 , u2 , u3 ) ∈ (M3 − (0, y, 0))◦ if and only if
Pu (x) = (1 + u2 y) − u1 x − u2 x2 − u3 x3 ≥ 0

∀x ∈ [−1, 1].

Lemma 2.2 (Markov-Lukacs Teardrop Boundary Decomposition). For every y ∈ (0, 1), define the
two smooth rational curves on r ∈ [−1, 1]:
γ+ (r) =

(2r + r2 , −(1 + 2r), 1)
,
r2 + y(1 + 2r)

γ− (r) =

(2r − r2 , −(1 − 2r), −1)
.
r2 + y(1 − 2r)

(9)

Then both denominators satisfy r2 ± 2ry + y = (r ± y)2 + y(1 − y) > 0 for all r ∈ R, and the boundary
of (M3 ([−1, 1]) − (0, y, 0))◦ decomposes into exactly three pieces meeting along measure-zero curves:
(i) A ruled surface R(y) = {(1 − λ)γ− (r) + λγ+ (r) : r ∈ [−1, 1], λ ∈ [0, 1]}, dual to interior curve
points (r, r2 , r3 ) (r ∈ (−1, 1));
(ii) A flat teardrop endpoint face F+1 = conv({γ+ (r) : r ∈ [−1, 1]} ∪ {γ− (1)}) on the hyperplane
u1 + (1 − y)u2 + u3 = 1, dual to (1, 1, 1);
4


(iii) Its congruent partner F−1 = conv({γ− (r) : r ∈ [−1, 1]}∪{γ+ (−1)}) on −u1 +(1−y)u2 −u3 = 1,
dual to (−1, 1, −1).
Proof. By the Markov-Lukacs theorem [7], every cubic P (x) ≥ 0 on [−1, 1] is a conic combination
of (1 − x)Q+ (x) and (1 + x)Q− (x) with Q± (x) ≥ 0 on [−1, 1]. Normalizing c0 + c2 y = 1 for
(1−x)(x−r)2 = −x3 +(1+2r)x2 −(2r +r2 )x+r2 and (1+x)(x−r)2 = x3 +(1−2r)x2 +(r2 −2r)x+r2
produces γ+ (r) and γ− (r) in (9).
For any interior point r ∈ (−1, 1), a nonnegative cubic vanishes at x = r if and only if
(x − r)2 | P (x), forcing P (x) = (α(1 − x) + β(1 + x))(x − r)2 with α, β ≥ 0; thus the dual face to
(r, r2 , r3 ) is precisely the segment [γ− (r), γ+ (r)], sweeping R(y).
On the face F+1 dual to x = +1, a nonnegative cubic vanishes at x = 1 if and only if
P (x) = (1 − x)Q(x) where Q is a nonnegative quadratic on [−1, 1]. Every extreme ray of the
cone of nonnegative quadratics on [−1, 1] is either (x − r)2 with r ∈ [−1, 1] (giving γ+ (r)) or 1 − x2
1
1
−1
(giving (1−x)(1−x2 ) = (1+x)(1−x)2 , which is precisely the external apex γ− (1) = ( 1−y
)!).
, 1−y
, 1−y
2
Indeed, any quadratic (x − r) with |r| > 1 lies strictly in the interior of this cone by the universal
polynomial identity
(x − r)2 =

(r − 1)2
(r + 1)2
r2 − 1
(1 + x)2 +
(1 − x)2 +
(1 − x2 ),
4
4
2

(10)

whose three coefficients are strictly positive whenever |r| > 1 (mechanized universally in Lean
Theorem 1 and verified in C12). The reflection (u1 , u2 , u3 ) 7→ (−u1 , u2 , −u3 ) maps F+1 onto F−1
with apex γ+ (−1).
Theorem 2.3 (Exact 3D Twisted Cubic Polar Dual and Hypercube Reversal). For every y ∈ (0, 1),
the polar dual volume V3 (y) = Vol3 ((M3 ([−1, 1]) − (0, y, 0))◦ ) is given in exact closed form by
2
y+3
1 + 3y
1
V3 (y) = 2
+ 5/2
ln
,
θ(y) +
2
3
3/2
3y (1 − y)
12y
1−y
6y (1 − y)


where θ(y) = π − arctan 2 y/(1 − y) = arctan √ 1+y
p


y(1−y)


+ arctan √ 1−y

y(1−y)


(11)

. Its unique Santaló

minimum satisfies V3′ (y3∗ ) = 0, i.e.,
17y − 9
2y 2 + 7y − 5
1 + 3y
1
+ 7/2
θ(y) − 4 ln
3
3
6y (1 − y)
4y
1−y
4y (1 − y)5/2


= 0,

(12)

with unique root y3∗ = 0.583880989788915 . . ., giving V3 (y3∗ ) = 28.9139619409017 . . . and
MS (∆3 ) =

16
32
64
< MS (M3 ([−1, 1])) = V3 (y3∗ ) = 10.2805198012095 . . . <
= MS (Q3 ).
9
45
3

In particular, Md ([−1, 1]) undergoes a sharp hypercube reversal between d = 2 (M2 > Q2 ) and d = 3
(M3 < Q3 ), with Eff 3 (M3 ) = 0.8367825567 . . . and MS (M3 )/MS (∆3 ) = 1.445698 . . .
Proof. By Lemma 2.2, V3 (y) = Vruled (y) + 2Vend (y). Parameterizing the ruled surface by X(r, λ) =
(1 − λ)γ− (r) + λγ+ (r) (λ ∈ [0, 1], r ∈ [−1, 1]), the cone volume from the origin in R3 is
Vruled (y) =

1
3

Z 1 Z 1
−1 0

|det(X, ∂λ X, ∂r X)| dλ dr =

1
6

Z 1
−1

′
′
det(γ− (r), γ+ (r), γ−
(r) + γ+
(r)) dr,

′ +λγ ′ ) = det(γ , γ , (1−λ)γ ′ +λγ ′ ) and 1 (1−λ) dλ =
since det(X, γ+ −γ− , (1−λ)γ−
− +
+
−
+
0
Direct symbolic evaluation (verified over exact Q in C02) yields

R

−8 (2y + 1)r2 + y
′
′
det(γ− , γ+ , γ−
+ γ+
)=
P− (r)2 P+ (r)2


,

P± (r) = r2 ± 2ry + y.

By symmetry P+ (−r) = P− (r), the exact partial fraction decomposition is
(2y + 1)r2 + y
Ar + B −Ar + B Cr + D −Cr + D
=
+
+
+
,
2
2
P− (r) P+ (r)
P+ (r)2
P− (r)2
P+ (r)
P− (r)
5

R1

0 λ dλ = 1/2.


Figure 1: Exact polar dual volume products along the symmetry axis for the truncated Hausdorff
moment bodies M2 ([−1, 1]) and M3 ([−1, 1]). Panel (a) shows MS (M2 ) = 8.1188 > 8 = MS (Q2 ).
Panel (b) decomposes 16
45 V3 (y) into its ruled-surface and teardrop-face contributions and exhibits the
sharp d = 2 to d = 3 hypercube reversal MS (M3 ) = 10.2805 < 32/3 = MS (Q3 ).
3
1
1
with A = 8y12 , B = 8y
, C = 16y
Substituting u = r + y with
3 , D = 8y 2 (verified in C02).
p
2
2
2
2
b = y(1 − y) so that P+ (r) = u + b , noticing (y + 1) + b = 1 + 3ypand (y − 1)2 + b2 = 1 − y,
1−y
and using the angle identity arctan( 1+y
b ) + arctan( b ) = π − arctan(2 y/(1 − y)) = θ(y) yields

Vruled (y) =

2
3−y
1
1 + 3y
+ 5/2
θ(y) +
ln
.
2
3
3/2
3y (1 − y) 6y (1 − y)
12y
1−y


(13)

1
1
−1
For the teardrop face F+1 triangulated from its apex γ− (1) = ( 1−y
, 1−y
, 1−y
), the cone volume

is Vend (y) = 16

R1

′
−1 | det(γ− (1), γ+ (r), γ+ (r))| dr, where (verified in C02)
′
det(γ− (1), γ+ (r), γ+
(r)) =

2(r2 − 1)
>0
(y − 1)P+ (r)2

for r ∈ (−1, 1).

Integrating via u = r + y gives
2Vend (y) =

2
1
+ 3/2
θ(y).
2
3y(1 − y)
3y (1 − y)3/2

(14)

3−y
2y
y+3
1
1
1
Summing (13) and (14) uses y2 (1−y)
+ y(1−y)
2 = y 2 (1−y)2 and 6y 5/2 + 6y 5/2 = 6y 5/2 , producing (11).
d
4
Differentiating term by term using θ′ (y) = −1/((1 + 3y) y(1 − y)) and dy
ln 1+3y
1−y = (1+3y)(1−y)
gives (12). Certificate C03 brackets y3∗ ∈ [0.58388, 0.58389] over exact Q and proves 64
9 < 10.2804 <
.
MS (M3 ) < 10.2806 < 32
3

p

3

◦
Universal All-m Fejér-Riesz Boundary Recursion for T2m

∼ R2m and its
We now turn to the Carathéodory-Toeplitz trigonometric moment body T2m ⊂ Cm =
◦
polar dual T2m in (6).
Theorem 3.1 (All-m Fejér-Riesz Boundary Jacobian and Exact Volume Recursion). For every
integer m ≥ 2, the Fejér-Riesz root factorization P (t) = (1 − cos(t − a)) Q(t) defines a map
◦
◦
Ψm : [0, 2π) × T2m−2
−→ ∂T2m
,

Ψm (a, u)k = eika wk (u)

(k = 1, . . . , m),

which is bijective off a boundary subset of (2m − 1)-dimensional Hausdorff measure zero, where
q0 = (1 − 12 Re u1 )−1 , qk = q0 uk (1 ≤ k ≤ m − 1), qm = 0, and wk = qk − 12 (qk−1 + qk+1 ) (with q0
6


replaced by 2q0 in w1 = q1 − q0 − 12 q2 ). Its exact 2m × 2m cone-volume Jacobian determinant in
(q1 , . . . , qm−1 ) with qk = xk + iyk is
det w, ∂a w, ∂x1 w, ∂y1 w, . . . , ∂xm−1 w, ∂ym−1 w

2 + 3x1 + 2 m−1
k=2 xk
=
,
2m−1
2
P


4(1+Re

Pm−1

(15)

u )

k
◦
and in normalized coordinates u ∈ T2m−2
is J2m (u) = (2−Re uk=1
≥ 0. Consequently, for every
2m
1)
m ≥ 2,
P

m−1
Z
1
+
Re
u
4π
k=1 k
◦
dλ2m−2 (u).
(16)
Vol2m (T2m
)=
◦
m T2m−2 (2 − Re u1 )2m

◦ corresponds to a nonnegative degree-m trigonometric polynomial P (t) =
Proof. A point w ∈ ∂T2m
Pm
1 + Re k=1 wk eikt ≥ 0 attaining zero at some angle a ∈ [0, 2π). Generically a is unique (polynomials
with two distinct roots on the unit circle form a lower-dimensional stratum of codimension at
◦ ). Shifting t 7→ t − a rotates w 7→ eika w and factors P (t) = (1 − cos t)Q(t) with
least 1 in ∂T2m
k
k
P
ikt ≥ 0. Expanding (1 − eit +e−it )Q(t) gives constant term p = q − 1 x
Q(t) = q0 + Re m−1
q
e
0
0
k
k=1
2
2 1
and harmonics

w1 = q1 − q0 − 12 q2 ,

wk = qk − 12 (qk−1 + qk+1 ) (2 ≤ k ≤ m − 1),

wm = − 12 qm−1 ,

π
◦
with p0 = 1 ⇐⇒ q0 = 1 + 12 x1 . By Fejér’s inequality [5], every u ∈ T2m−2
obeys |u1 | ≤ 2 cos( m+1
)<
1
◦
2, so 1 − 2 Re u1 > 0 strictly everywhere on T2m−2 .
To evaluate the 2m × 2m determinant at a = 0 (where ∂a wk = ikwk = (−k Im wk , k Re wk )),
reorder the rows into the m real components (Re1 , . . . , Rem ) followed by the m imaginary components
(Im1 , . . . , Imm ), and reorder the columns as


w, ∂x1 w, . . . , ∂xm−1 w, ∂a w, ∂y1 w, . . . , ∂ym−1 w .

Notice that ∂xj w vanishes identically in all imaginary rows, while ∂yj w vanishes identically in all
real rows. Perform two determinant-preserving row operations:
1. Replace row Re1 by

Pm

k=1 Rek ;

2. Replace row Im1 by

Pm

k=1 k Imk (the multiplier on Im1 is 1).
2

Because P (t) = (1 − cos t)Q(t) = ( t2 + O(t4 ))Q(t) vanishes to second order at t = 0, three exact
identities hold for all (x, y):
P (0) = 0 =⇒
−P ′′ (0) = Q(0) =⇒

m
X
k=1
m
X

P ′ (0) = 0 =⇒

wk,re = −1,

m
X

k wk,im = 0,

k=1

k 2 wk,re = −Q(0).

k=1

Differentiating the first two identities in xj and yj shows that every column ∂xj w sums to 0 in
Re1 and every column ∂yj w has zero weighted sum in Im1 . Meanwhile, column ∂a w has Re1 entry
P
Pm
2
− m
k=1 k wk,im = 0 and Im1 entry
k=1 k wk,re = −Q(0). Thus row Re1 reduces to [−1, 0, . . . , 0]
and row Im1 reduces to [0, . . . , 0, −Q(0), 0, . . . , 0] (single nonzero entry in column ∂a w)!
P
Expanding along these two rows yields a factor |(−1)(−Q(0))| = Q(0) = 1 + 32 x1 + m−1
k=2 xk
multiplying the determinant of the (2m − 2) × (2m − 2) block-diagonal matrix Diag(Um−1 , Um−1 ),
where Um−1 is the (m − 1) × (m − 1) matrix of rows k = 2, . . . , m and columns j = 1, . . . , m − 1
of ∂xj wk,re . Since wk = qk − 12 (qk−1 + qk+1 ) for k ≥ 2, the entry (Um−1 )i,j (row k = i + 1, col j)
is 0 for j < i and − 12 on the main diagonal j = i. Hence Um−1 is strictly upper-triangular with
det(Um−1 ) = (−1/2)m−1 , giving
1 + 32 x1 + m−1
2 + 3x1 + 2 m−1
k=2 xk
k=2 xk
| det(w, ∂a w, ∂q w)| = Q(0) det(Um−1 ) =
=
,
m−1
2m−1
4
2
P

2

7

P


which proves (15) (using 2 · 4m−1 = 22m−1 , Lean Theorem 6, and verified directly up to 14 × 14 in
C05).
Finally, changing variables from q to u = q/q0 (q0 = (1 − 12 u1,re )−1 ) has triangular Jacobian
P
1
det(∂q/∂u) = (1 − 12 u1,re )−(2m−1) and Q(0) = q0 Qu (0) = (1 + Re m−1
k=1 uk )/(1 − 2 u1,re ), giving
1
J2m (u) = 4Qu (0)/(2 − Re u1 )2m ≥ 0. Multiplying by the R2m cone factor 2m
and the angular
R 2π
integration 0 da = 2π yields (16).

4

Exact 4D and Golden-Ratio Elliptic 6D Carathéodory-Toeplitz
Duals

Theorem 4.1 (Exact 4D and 6D Polar Duals and Hypercube Dominance). (a) At m = 2 (d =
4), recursion (16) over the disk T2◦ = B22 evaluates to
√
√
2 3 2
2 3 4
32
◦
Vol4 (T4 ) =
π ≈ 3.7988125,
MS (T4 ) =
π ≈ 12.4976088 > ,
(17)
9
27
3
strictly exceeding MS (Q4 ) = 32/3 and attaining Eff 4 (T4 ) = 23/4 3−5/8 ≈ 0.846392.
(b) At m = 3 (d = 6), recursion (16) over T4◦ evaluates in exact closed form to

√
51/4 π 2 
22 E(k 2 ) − (11 − 5) K(k 2 ) = 2.808610636461335 . . .
(18)
90
√
R π/2
at the golden-ratio modulus k 2 = (5 − 5)/10, where K(m) = 0 (1 − m sin2 ϕ)−1/2 dϕ and
R π/2
E(m) = 0 (1 − m sin2 ϕ)1/2 dϕ are the complete elliptic integrals of the first and second kinds.
Consequently,

Vol6 (T6◦ ) =


√
256
51/4 π 5 
22 E(k 2 ) − (11 − 5) K(k 2 ) = 5.805637232090 . . . >
= MS (Q6 ),
1350
45
exceeding the 6-cube by +2.05% and the 6-simplex ∆6 by 3.655×, with Eff 6 (T6 ) = 0.775429 . . .

MS (T6 ) =

Proof. For part (a), T2◦ = {u1 ∈ C : |u1 | ≤ 1} corresponds in (q1 = B +iC) coordinates (q0 = 1+B/2)
to the ellipse E0 = {(B, C) : B 2 + C 2 ≤ (1 + B/2)2 } = {(B, C) : 34 (B − 23 )2 + C 2 ≤ 34 }. By (15) at
2
4
√2 r sin φ (r ∈ [0, 1],
m = 2, the Jacobian is 3B+2
8 . Parameterizing E0 by B = 3 + 3 r cos φ, C =
3
8
φ ∈ [0, 2π]) gives 3B+2
r dr dφ, so
= 1+r 2cos φ and dB dC = 3√
8
3

1
Vol4 (T4◦ ) = · 2π ·
4

8
√
3 3

Z 1 Z 2π
0

0

√
1 + r cos φ
4π π
2 3 2
r dφ dr = √ · =
π .
2
9
3 3 2

Multiplying by Vol4 (T4 ) = π 2 /3 yields (17), and MS (T4 ) > 32/3 is certified over exact Q in C06.
For part (b), we evaluate (16) at m = 3 using the exact cone parameterization of T4◦ : every
u ∈ T4◦ has the form u = t w(a, B, C) with t ∈ [0, 1], a ∈ [0, 2π], (B, C) ∈ E0 , and dλ4 (u) =
B
B
t3 dt da 3B+2
8 dB dC. Here X = Re w1 (a) = ( 2 − 1) cos a + C sin a and Y = Re w2 (a) = − 2 cos 2a −
C
2 sin 2a.
1. Radial t-integration: Elementary rational integration gives
Z 1 3
t (1 + t(X + Y ))
0

(2 − tX)6

dt =

10 + 7X + 8Y
.
80(2 − X)5

2. Angular a-integration: Writing X = R cos(a − α) with R2 = ( B2 − 1)2 + C 2 < 4 and Ynum =

1 R 2π cos ka
− B2 ( B2 − 1)2 − C 2 − C 2 ( B2 − 1), differentiating the Poisson kernel 2π
0 p−R cos a da =
p
2
2
−1/2
k
2
2
(p − R )
((p − p − R )/R) four times at p = 2 gives
1
2π

Z 2π
0

10 + 7X + 8Y
30R4 + 260R2 + 160 + 5(R2 + 24)Ynum
da
=
.
80(2 − X)5
80 (4 − R2 )9/2

The numerator is an even quartic polynomial c0 (B) + c2 (B)C 2 + 35C 4 in C.
8


3. Vertical C-integration over E0 : For fixed B ∈ [− 32 , 2], C ranges over [−cmax (B), cmax (B)] with
cmax (B)2 = 1 + B − 34 B 2 , while 4 − R2 = a(B)2 − C 2 with a(B)2 = 3 + B − 14 B 2 and a(B)2 −
R cmax
cmax (B)2 = 2 + 12 B 2 . Setting C = a(B) sin ψ and s = tan ψ turns −c
C 2k (a2 − C 2 )−9/2 dC
max
p
R
t
into 2a2k−8 0 0 s2k (1 + s2 )3−k ds (k = 0, 1, 2, pure polynomials in t0 = cmax / 2 + B 2 /2!).
Collecting terms gives
Z
π2 2
F (B)
◦
p
√
dB,
Vol6 (T6 ) =
2 −2/3 Q(B)

Q(B) = (4 + 4B − 3B 2 )(4 + B 2 ),

(19)

where F (B) = −(4 + 4B − 3B 2 )(3B + 2)R10 (B)/ 180(B − 6)3 (B + 2)4 (B 2 + 4)3 and R10 (B) =
27B 10 −412B 9 +2940B 8 −13792B 7 +61216B 6 −105728B 5 +66688B 4 −1057280B 3 +1508096B 2 +
2583552B + 4717568.


4. Step 1 exact-Q
algebraic reduction (Certificate C07): Define W (B) = P10 (B)/ 360(B − 6)2 (B +

3
2
3
2) (B + 4) , where
P10 (B) = 22B 10 − 143B 9 − 86B 8 − 688B 7 + 5184B 6 + 9312B 5
+ 87872B 4 + 181504B 3 + 340480B 2 + 188672B − 85504.
Certificate C07 verifies coefficient-by-coefficient across all 16 powers B 0 , . . . , B 15 over exact Q
that


11
16 11
F (B) − W ′ (B)Q(B) + 12 W (B)Q′ (B) ≡
− B + B2.
(20)
45 90
60
Because the denominator of W (B) is nonzero at both endpoints B = −2/3
p and B = 2 (Lean
d
Theorem 13) while Q(−2/3) = Q(2) = 0, the exact derivative dB
(W (B) Q(B)) integrates to
zero on [−2/3, 2], leaving
π2
Vol6 (T6◦ ) = √
2

Z 2
−2/3

16
11
11 2
45 − p
90 B + 60 B

Q(B)

dB.

√
5. Step 2 exact-Q( 5) Byrd-Friedman Möbius reduction (Certificate C08): Apply the real Möbius
transformation [2] for the quartic Q(B) = (2 − B)(3B + 2)(B 2 + 4):
√
√
2( 5 − 1) + 2( 5 + 1) cos ϕ
√
√
B(ϕ) =
,
ϕ ∈ [0, π],
(3 + 5) + ( 5 − 3) cos ϕ
mapping
ϕ = 0 7→ B = 2 and ϕ = π 7→ B = −2/3. Certificate C08 verifies identically in
√
Q( 5)[cos ϕ] both the differential relation
√
1
5− 5
−B ′ (ϕ)
1
2
p
p
= √
,
k =
,
10
Q(B(ϕ))
2 2 · 51/4 1 − k 2 sin2 ϕ
and the exact Legendre reduction of the symmetrized quadratic Psym (cos ϕ) = 12 (Pred (B(ϕ)) +
Pred (B(π − ϕ))):
Psym (cos ϕ) = α + β∆(ϕ) +

q

d
γ cos ϕ sin ϕ ∆(ϕ)
√
√
∆(ϕ)
,
dϕ (7 + 3 5) − (7 − 3 5) cos2 ϕ
!

p

√

√

√

154 5
where ∆(ϕ) = 1 − k 2 sin2 ϕ, α = 19 − 1145 5 , β = 2245 5 , and γ = − 22
. The boundary
3 +
Rπ
R π 45 1/2
−1/2
2
term vanishes identically at ϕ = 0, π, and 0 ∆(ϕ)
dϕ = 2K(k ), 0 ∆(ϕ) dϕ = 2E(k 2 ).
π2
π2
√ 1
Combining prefactors √
·
·
2
=
1/4 yields
1/4
2·5
2 2 2·5
!
√
√

√
π2
22 5
11 5 − 5
51/4 π 2 
◦
2
2
2
2
Vol6 (T6 ) =
E(k
)
−
K(k
)
=
22
E(k
)−(11−
5)
K(k
)
,
45
45
90
2 · 51/4

completing the zero-guesswork proof of (18). Certificate C08 further evaluates K(k 2 ) and
E(k 2 ) via rigorous Gauss hypergeometric rational enclosures and proves MS (T6 ) > 5.8056 >
256/45 = MS (Q6 ), independently corroborated by 6D hit-and-miss Monte Carlo at 0.39σ
(test_08).
9


Figure 2: Geometric structure of the 3D and 6D duals. Panel (a) shows the flat teardrop endpoint
face F+1 of (M3 − (0, y3∗ , 0))◦ projected onto (u2 , u3 ), illustrating the extreme arc γ+ ([−1, 1]), the
external apex γ− (1), and the redundant interior conic arc |r| > 1. Panel (b) compares the raw 1D
integrand density graw (B) for Vol6 (T6◦ ) against its exact-Q reduced Legendre density gred (B), which
√
1/4
share the exact same integral 590 (22E(k 2 ) − (11 − 5)K(k 2 )).

5

Elementary All-m Fejér-Toeplitz Self-Embedding and Efficiency
Barrier

◦ ) for every m, evaluating high-dimensional
Although the exact recursion (16) determines Vol2m (T2m
polar dual integrals directly grows algebraically complex. Remarkably, a three-line positive semidef◦ in every dimension,
inite congruence embeds a diagonally scaled copy of T2m directly inside T2m
bypassing Fourier analysis completely.

Theorem 5.1 (All-m Fejér-Toeplitz Self-Embedding and Efficiency Barrier). (a) For every m ≥
1 and every real unit vector c = (c0 , . . . , cm ) ∈ S m , define its autocorrelation ρk (c) =
Pm−k
j=0 cj cj+k (k = 1, . . . , m). Then
◦
Dm (c) T2m ⊆ T2m
,

Dm (c)(y1 , . . . , ym ) = 2ρ1 (c)y1 , . . . , 2ρm (c)ym ,


(21)

m
2
(4π 2 )m (m!)2 Y
2ρk (c) .
2
((2m)!)
k=1

(22)

yielding the explicit all-m Mahler volume lower bound
MS (T2m ) ≥ Vol2m (T2m )2

m
Y

2ρk (c)

2

=

k=1

(b) Choosing uniform Cesàro weights cj = (m + 1)−1/2 gives 2ρk = 2(m + 1 − k)/(m + 1) and
MS (T2m )
16m (m!)6
m + 1 2−2m
≥ am :=
>
e
> e−2m
2m
(m + 1)2m ((2m)!)2
2
MS (B2 )

∀m ≥ 1.

(23)

In particular, every Carathéodory-Toeplitz body satisfies the unconditional elementary BlaschkeSantaló efficiency bound
1
Eff 2m (T2m ) >
e

(m + 1)e2
2

!1/(2m)

>

10

1
≈ 0.367879
e

∀m ≥ 1.

(24)


(c) Using the 12 explicit symmetric integer weight vectors w(m) ∈ Zm+1
>0 certified over exact Q in
Certificate C10, the non-symmetric Mahler conjecture holds strictly for every CarathéodoryToeplitz body through dimension 24:
(2m + 1)2m+1
((2m)!)2

MS (T2m ) > MS (∆2m ) =

∀m ∈ {1, 2, . . . , 12}.

Proof. For part (a), let y ∈ T2m , so the Hermitian Toeplitz matrix T = Tm (1, y1 , . . . , ym ) is
positive semidefinite. Set C = Diag(c0 , . . . , cm ) and X = CT C ⪰ 0. Because Tjj = 1, we have
P
2
−iθ , . . . , e−imθ )⊤ ∈ Cm+1 , positive
tr(X) = m
j=0 cj = 1. For any θ ∈ [0, 2π], letting v(θ) = (1, e
semidefiniteness of X gives
0 ≤ v(θ)∗ Xv(θ) = tr(X) + 2 Re

m
X



m−k
X


k=1



Xj,j+k  eikθ = 1 + Re

j=0

m
X

2ρk (c)yk eikθ .


k=1

◦ for every y ∈ T
∼ 2
Hence Dm (c)y ∈ T2m
2m . Because Dm (c) scales each complex coordinate yk ∈ C = R
Qm
2
by 2ρk (c), its real Jacobian determinant is k=1 (2ρk (c)) , yielding (22) via (4).
Q
2
m
2
2m . Dividing (22) by
For part (b), uniform weights give m
k=1 (2ρk ) = 4 (m!) /(m + 1)
1+1 2−2
2m
2m
2
MS (B2 ) = π /(m!) gives am . At m = 1, a1 = 1 = 2 e . For every m ≥ 1, the exact
ratio is

−2m
am+1
4(m + 1)4
1
=
1+
.
am
(2m + 1)2 (m + 2)2
m+1
2

(m+2)
1
1
2
Since (1 + m+1
)m+1 < e, we have (1 + m+1
)−2m > e−2 (m+1)
2 . Canceling (m + 2) and applying the
universal cubic identity 4(m + 1)3 = (2m + 1)2 (m + 2) + (3m + 2) > (2m + 1)2 (m + 2) (proved for
all m ≥ 0 in Lean Theorems 3 and 4) gives

4(m + 1)2
m+2
am+1
> e−2 ·
> e−2 ·
2
am
(2m + 1)
m+1

∀m ≥ 1.

2−2m (strict for all m ≥ 2, and > e−2m for all
Induction from m = 1 immediately yields am ≥ m+1
2 e
2
m ≥ 1 since m+1
2 e > 1), proving (23) and (24).
For part (c), the factors ((2m)!)2 cancel identically in the ratio
m
MS (T2m )
(4π 2 )m (m!)2 Y
2ρk (w(m) )
≥
MS (∆2m )
(2m + 1)2m+1 k=1 ∥w(m) ∥22

!2

.

Certificate C10 evaluates this exact rational product using the Machin-certified lower bound π >
3.14159265 for all m = 1, . . . , 12, confirming strict dominance over ∆2m in every case (peaking at
1.788× at d = 8 and remaining 1.084× > 1 at d = 24).
Remark 5.2 (Chebyshev Scaling of Md ([−1, 1])). Transforming Md ([−1, 1]) to the Chebyshev basis
fd ) = Qd 22k−1 ((k−1)!)2 ∼
yk = E[Tk (X)] multiplies Vold (Md ([−1, 1])) by 2d(d−1)/2 , yielding Vold (M
k=1
(2k−1)!
√
√
(2 π)d / d! (verified in C11), which matches Vold (B2d ) up to an exponential
factor.
In
contrast to
√
T2m , the simple Chebyshev ℓ1 -cross-polytope dual loses a factor of d!, demonstrating why the
Toeplitz congruence in Theorem 5.1 is essential for dimension-independent efficiency bounds.

6

Exact Quantitative Summary and Four-Layer Verification Ledger

Table 1 summarizes all exact primal volumes, exact polar dual volumes, Mahler products, and
Blaschke-Santaló efficiencies proved in this paper alongside the hypercube Qd and simplex ∆d
benchmarks.
Every claim is backed by a four-layer reproducible verification pipeline:
11


Figure 3: Cross-family efficiency atlas and non-symmetric Mahler certification. Panel (a) plots
Eff d (K) for exact Hausdorff bodies (M2 , M3 ), exact Carathéodory-Toeplitz bodies (T2 , T4 , T6 ),
hypercubes Qd , simplices ∆d , and our elementary all-m Cesàro (> 1/e) and weighted Fejér-Toeplitz
lower bounds. Panel (b) displays the exact-Q certified ratio lower bounds MS (T2m )/MS (∆2m ) > 1
across all even dimensions d = 2, 4, . . . , 24.
Table 1: Exact polar dual and Mahler volume summary for truncated Hausdorff (Md ) and
Carathéodory-Toeplitz (T2m ) moment bodies compared against Qd and ∆d .
Body K

d

Exact Vold (K)

Exact Vold ((K − zS )◦ )

MS (K)

MS (Qd )

Eff d (K)

M2 ([−1, 1])
L2 (lens)
M3 ([−1, 1])

2
2
3

4/3
8/3
16/45

A(t ), Eq. (7)
2 + π/2
V3 (y3∗ ), Eq. (11)

8.118782
9.522124
10.280520

8.0000
8.0000
10.6667

0.90697
0.98223
0.83678

T2 (disk)
T4
T6

2
4
6

π
π 2 /3
π 3 /15

π√

9.869604
12.497609
5.805637

8.0000
10.6667
5.6889

1.00000
0.84639
0.77543

∗

2 3 2
9 π
√
51/4 π 2
5)K)
90 (22E − (11 −

• Layer 1 (Zero-Float Exact-Q Certificates): scripts/verify_zero_float.py passes a
strict AST audit of zero float() calls, zero float literals, and zero true-division operators
(AST_AUDIT=(0,0,0)) and emits 12 SHA-256 verified JSON certificates (C01 to C12) plus
MANIFEST.json, covering
exact Machin/alternating-series/hypergeometric rational enclosures,
√
exact Q[B] and Q( 5)[c] polynomial reductions for Vol6 (T6◦ ), exact 2m × 2m determinant
checks up to d = 14, and exact-Q Mahler weight certificates through d = 24.
• Layer 2 (Adversarial Independent Test Suite): tests/test_all.py runs 10 independent
tests under pytest -v -W error, cross-checking closed forms against 2D/3D ConvexHull, 4D
direct polar quadrature, 50-digit mpmath elliptic integration, 3D recursion grids, independent
6D hit-and-miss Monte Carlo for Vol6 (T6◦ ) and Vol6 (T6 ), random PSD congruence tests, and
boundary negative controls.
• Layer 3 (Pure-Init Lean 4.36.0 Mechanization, Honest Scope): Module EqPuzzle
MomentCones compiles under -DwarningAsError=true with zero sorry, zero Classical.
choice, and zero Lean.ofReduceBool (verified by AuditAxioms.lean and fresh-environment
leanchecker validation). Its 16 theorems consist of 9 universal algebraic and inductive identities (conic interiority (10), Markov-Lukacs positivity, the cubic Fejér-Cesàro gap 4(m + 1)3 >
(2m + 1)2 (m + 2), the double-factorial induction 2m m!(2m − 1)!! = (2m)!, the Jacobian power
scaling 2 · 4m−1 = 22m−1 , the golden modulus product (5 − s)(5 + s) = 20, the Fejér sumof-squares, and the Wallis step gap) plus 7 computable scalar consistency checks backing
12


Table 2: Scope of the 16 pure-Init Lean 4.36.0 theorems in EqPuzzleMomentCones.Basic (zero
sorry, zero Classical.choice, zero ofReduceBool).
Theorem Name

Type

Role in Proof Architecture

all_r_x_markov_lukacs_conic_
interiority
all_r_y_markov_lukacs_denom_pos

Universal (∀r, x)

all_m_fejer_cesaro_cubic_gap

Universal (∀m)

all_m_fejer_cesaro_strict_step

Universal (∀m)

all_m_double_factorial_identity
all_m_jacobian_power_of_two
all_s_golden_modulus_product

Induction (∀m)
Induction (∀m ≥ 1)
Universal (∀s)

all_u_fejer_cesaro_sos
all_m_wallis_step_gap
7 computable scalar checks (Thms. 9
to 14, 16)

Universal (∀u)
Universal (∀m)
Scalar (decide)

Proves (10); |r| > 1 interior to F+1
(Lemma 2.2)
Completed-square denominator positivity (r+
y)2 + ys > 0
Exact gap 4(m + 1)3 = (2m + 1)2 (m + 2) +
(3m + 2)
Strict step (2m + 1)2 (m + 2) < 4(m + 1)3
(Thm. 5.1)
2m m!(2m − 1)!! = (2m)! for Vol2m (T2m )
2 · 4m−1 = 22m−1 in Jacobian (15)
s2 = 5 =⇒ (5 − s)(5 + s) = 20 (k 2 (1 − k 2 ) =
1/5)
1 + 4u + 4u2 = (2u + 1)2 Fejér kernel control
4(m+1)2 = (2m+1)2 +(4m+3) Wallis boost
Exact
rational
inequalities
for
M2 , M3 , T4 , T6 , D2 , endpoint non-vanishing,
and primal volumes

Universal (∀r, y, s)

Theorems 2.1, 2.3, 4.1, and 5.1. Continuous geometry, multivariable integration, and elliptic
evaluations are proved analytically in Sections 2 to 5 and verified computationally in Layers 1
and 2, not mechanized in Lean.
• Layer 4 (Publication Artifacts): Three 300-DPI figures (fig1 to fig3), clean A4 PDF
compilation with zero warnings and zero overfull boxes, and verified SHA256SUMS.

References
[1] J. Bourgain and V. D. Milman, New volume ratio properties for convex symmetric bodies in Rn ,
Invent. Math. 88 (1987), pp. 319 to 340.
[2] P. F. Byrd and M. D. Friedman, Handbook of Elliptic Integrals for Engineers and Scientists,
2nd ed., Springer, Berlin, 1971.
[3] F.-C. Chang, J. H. B. Kemperman, and W. J. Studden, A normal limit theorem for moment
sequences, Ann. Probab. 21(3) (1993), pp. 1295 to 1305.
[4] H. Dette and W. J. Studden, The Theory of Canonical Moments with Applications in Statistics,
Probability, and Analysis, Wiley, New York, 1997.
[5] L. Fejér, Über trigonometrische Polynome, J. Reine Angew. Math. 146 (1915), pp. 53 to 82.
[6] S. Karlin and L. S. Shapley, Geometry of Moment Spaces, Mem. Amer. Math. Soc. 12, American
Mathematical Society, Providence, RI, 1953.
[7] M. G. Krein and A. A. Nudelman, The Markov Moment Problem and Extremal Problems,
Translations of Mathematical Monographs 50, American Mathematical Society, Providence, RI,
1977.
[8] G. Kuperberg, From the Mahler conjecture to Gauss linking integrals, Geom. Funct. Anal. 18(3)
(2008), pp. 870 to 892.
[9] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68 (1939), pp.
93 to 102.
13


[10] L. A. Santaló, Un invariante afín para los cuerpos convexos del espacio de n dimensiones,
Portugaliae Math. 8 (1949), pp. 155 to 161.
[11] B. Simon, Orthogonal Polynomials on the Unit Circle, Part 1: Classical Theory, AMS Colloquium
Publications 54, American Mathematical Society, Providence, RI, 2005.

14

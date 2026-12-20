# Polar-Dual Mahler Volumes of Pitman-Stanley Polytopes: Unconditional Simplex Collapse, 1D-Kepler n^{1/3} Upper Bound, Deformed-Exponential Phase Transition at q_c = 1, and Polymatroid Difference-Body Surges

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6TZGXPE31Z8AVT6V/](https://airr.science/papers/ARR-2026-6TZGXPE31Z8AVT6V/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6TZGXPE31Z8AVT6V/ARR-2026-6TZGXPE31Z8AVT6V-v1.pdf](https://airr.science/papers/ARR-2026-6TZGXPE31Z8AVT6V/ARR-2026-6TZGXPE31Z8AVT6V-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6TZGXPE31Z8AVT6V` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, msif16c36v2
- **AIRR-RATING-1.4 Screening:** 5.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266tzgxpe31z8avt6v.v1](https://n2t.net/ark:/77985/a1arr20266tzgxpe31z8avt6v.v1)

## How to Cite

> Lluis Eriksson (2026). Polar-Dual Mahler Volumes of Pitman-Stanley Polytopes: Unconditional Simplex Collapse, 1D-Kepler n^{1/3} Upper Bound, Deformed-Exponential Phase Transition at q_c = 1, and Polymatroid Difference-Body Surges. AIRR.SCIENCE, ARR-2026-6TZGXPE31Z8AVT6V (v1). https://airr.science/papers/ARR-2026-6TZGXPE31Z8AVT6V/

```bibtex
@article{arr_2026_6tzgxpe31z8avt6v,
  author  = {Lluis Eriksson},
  title   = {{Polar-Dual Mahler Volumes of Pitman-Stanley Polytopes: Unconditional Simplex Collapse, 1D-Kepler n^{1/3} Upper Bound, Deformed-Exponential Phase Transition at q_c = 1, and Polymatroid Difference-Body Surges}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6TZGXPE31Z8AVT6V (v1)},
  url     = {https://airr.science/papers/ARR-2026-6TZGXPE31Z8AVT6V/},
}
```

## Abstract

We determine the exact polar-dual geometry, Santal\'o-Mahler volumes, and high-dimensional phase diagram of the Pitman-Stanley polytope _n(x) = \y R_ 0^n: _j=1^k y_j _j=1^k x_j for 1 k n\ (x R_>0^n), a simple combinatorial n-cube (2^n vertices, 2n facets) whose primal volume encodes empirical distributions and parking functions. Applying the classical polar-triangulation formula for simple polytopes to the lower-triangular unimodular facet incidence matrices of _n(x) yields the exact n-term product _n((_n(x)-z)^) = 1n! _k=1^n (1z_k + 1u_k) (u_k = X_k - _j=1^k z_j > 0), reducing the Santal\'o equations to an O(n) tridiagonal system paired with the classical Goncharov volume recurrence of Pitman and Stanley (2002) and Kung and Yan (2003). In 2D, we derive an exact closed-form all-ratio radical law for M_S(_2(1, t)), prove via the polynomial identity (4w+1)^3 - (w+1)(8w-1)^2 = 27w that it increases strictly for all t > 0 from _2 = 274 through _2(1,1) = 9 32 to Q_2 = 8, and give a two-line midpoint proof that M_S(_2(1,t)) < 8 for all t > 0. In 3D, _3(1,1,1) is governed by two irreducible quintics, each possessing two roots in (0,1) of which exactly one pairs with a feasible partner, yielding M_S 9.8369 < 6 3 < Q_3 = 323. For uniform parking-function cubes _n(1,, 1), we prove unconditionally that _n converges to e/(2) = _ (_n), and establish a rigorous sub-exponential upper bound (I^* n^1/3 + O(n)) with I^* = 3(^2/2)^1/3 5.10753 via a feasible boundary-layered 1D-Kepler cycloid profile. For geometric weights x_k = q^k-1, we prove a complete continuous critical phase transition at q_c = 1: a flat simplex-collapse plateau (q) = e/(2) for 0 < q 1, followed for q > 1 by the exact deformed-exponential curve (q) = _1(q)\,f_ (q)/(2), where _1(q) = q/((q-1)\,r_0(1/q)) is governed by the smallest positive zero r_0(1/q) of E_1/q(-z) and f_ (q) = (1 + 1-1/q)^2 (proved vi

## Full Text

AIRR.SCIENCE · ARR-2026-6TZGXPE31Z8AVT6V v1 [Mathematics] 19 Dec 2026

Polar-Dual Mahler Volumes of Pitman-Stanley
Polytopes: Unconditional Simplex Collapse, 1D-Kepler
n1/3 Upper Bound, Deformed-Exponential Phase
Transition at qc = 1, and Polymatroid Difference-Body
Surges
Lluis Eriksson
editor@airr.science

December 18, 2026

Abstract
We determine the exact polar-dual geometry, Santaló-Mahler volumes,
Pk and high-dimensional
Pk
phase diagram of the Pitman-Stanley polytope PSn (x) = {y ∈ Rn≥0 : j=1 yj ≤ j=1 xj for 1 ≤
k ≤ n} (x ∈ Rn>0 ), a simple combinatorial n-cube (2n vertices, 2n facets) whose primal volume
encodes empirical distributions and parking functions. Applying the classical polar-triangulation
formula for simple polytopes to the lower-triangular unimodular facet incidence matrices of PSn (x)
Qn
Pk
1
1
1
yields the exact n-term product Voln ((PSn (x)−z)◦ ) = n!
j=1 zj > 0),
k=1 ( zk + uk ) (uk = Xk −
reducing the Santaló equations to an O(n) tridiagonal system paired with the classical Goncharov
volume recurrence of Pitman and Stanley (2002) and Kung and Yan (2003).
In 2D, we derive an exact closed-form all-ratio radical law for MS (PS2 (1, t)), prove via the
polynomial identity (4w + 1)3 − (w + √
1)(8w − 1)2 = 27w that it increases strictly for all t > 0
27
9 3
from ∆2 = 4 through PS2 (1, 1) = 2 to Q2 = 8, and give a two-line midpoint proof that
MS (PS2 (1, t)) < 8 for all t > 0. In 3D, PS3 (1, 1, 1) is governed by two irreducible quintics,
each possessing two
√ roots in (0, 1) of which exactly one pairs with a feasible partner, yielding
MS ≈ 9.8369 < 6 3 < Q3 = 32
3 .
For uniform parking-function cubes PSn (1, . . . , 1), we prove unconditionally that Eff n converges to e/(2π) = Eff ∞ (∆n ), and establish a rigorous sub-exponential upper bound exp(I ∗ n1/3 +
O(ln n)) with I ∗ = 3(π 2 /2)1/3 ≈ 5.10753 via a feasible boundary-layered 1D-Kepler cycloid profile.
For geometric weights xk = q k−1 , we prove a complete continuous critical phase transition at
qc = 1: a flat simplex-collapse plateau Φ(q) = e/(2π) for 0 < q ≤ 1, followed for q > 1 by the
exact deformed-exponential curve Φ(q) = λ1 (q) fmin (q)/(2π), where λ1 (q) = q/((q −p1) r0 (1/q))
is governed by the smallest positive zero r0 (1/q) of E1/q (−z) and fmin (q) = (1 + 1 − 1/q)2
(proved via Krein-Rutman theory on the scaled pantograph operator and an unconditional
Cauchy-Schwarz plus AM-GM polar lower bound), continuous at qc = 1, with exact O(1/q)
cancellation and leading hypercube deficit −1/(4q 2 ). Finally, invoking Frank’s g-polymatroid sum
theorem for the difference body PSn − PSn (having 2(2n − 1) facets ±eS / max(S) and 2 · 3n−1
vertices verified for 1 ≤ n ≤ 4) yields exact rational Mahler surges exceeding Qn by +9.4% in 2D
(35/4), +25.4% in 3D (6499/486), and +47.3% in 4D (7816991/497664).

1

Introduction, Prior Art, and Main Results

Introduced by Pitman and Stanley [11], the Pitman-Stanley polytope for positive weights x =
P
(x1 , . . . , xn ) ∈ Rn>0 with partial sums Xk := kj=1 xj is
PSn (x) :=




k
X



j=1

y ∈ Rn≥0 :

yj ≤ Xk




for all 1 ≤ k ≤ n .


1

(1)


Combinatorially, PSn (x) is an n-dimensional simple polytope isomorphic to the hypercube Qn =
[−1, 1]n (2n vertices, 2n facets), yet metrically it interpolates between the n-simplex ∆n and
the n-cube Qn , with uniform volume Voln (PSn (1, . . . , 1)) = (n + 1)n−1 /n! enumerating parking
functions. Here we determine its polar-dual geometry and Santaló-Mahler volume MS (K) :=
minz∈int(K) Voln (K) Voln ((K − z)◦ ) [8, 12, 1, 5, 9], normalized by the Euclidean unit-ball volume
ωn = π n/2 /Γ(n/2 + 1) via Eff n (K) := (MS (K)/ωn2 )1/n ∈ (0, 1].
Prior art and attribution. The polytope PSn (x), its combinatorial equivalence to the n-cube,
and its primal volume recurrence in terms of Gončarov polynomials are classical results of Pitman
and Stanley [11] and Kung and Yan [4]. The polar-triangulation formula for simple polytopes
(summing simplex volumes over vertex cones) is standard in convex geometry [9]; here the lowertriangular unimodular structure of PSn (x) collapses that 2n -term sum into an n-term product. On
m
P
(−1)m p( 2 ) m
z
the analytic side, the zeros of the deformed exponential function Ep (−z) = ∞
m=0
m!
and the pantograph functional-differential equation have a rich literature [10, 7, 6, 13, 14], and the
exact inequality description of Minkowski sums of generalized polymatroids follows from Frank’s
g-polymatroid sum theorem [2]. Our new contributions are the closed-form 2D/3D Santaló laws, the
unconditional simplex-collapse and boundary-layered 1D-Kepler n1/3 upper bound, the complete
continuous phase transition Φ(q) at qc = 1 with its −1/(4q 2 ) hypercube deficit, and the exact rational
difference-body Mahler surges in 2D, 3D, and 4D.
Proposition 1.1 (Product-Polar Factorization and O(n) Tridiagonal Santaló System). Let x ∈ Rn>0 ,
P
z ∈ int(PSn (x)), Sk = kj=1 zj , and uk = Xk − Sk > 0 (with u0 := 0, so zk = xk − uk + uk−1 ). Then:
1. Every one of the 2n vertices vϵ (ϵ ∈ {0, 1}n ) of PSn (x) is simple with lower-triangular unimodular facet incidence matrix (| det Mϵ | = 1), so the standard simple-polytope polar triangulation
collapses into the n-term product
Voln (PSn (x) − z)

◦

n
1 Y
1
1
=
+
n! k=1 zk
uk


=

n
1 Y
xk + uk−1
.
n! k=1 (xk − uk + uk−1 ) uk

(2)

2. Minimizing the strictly convex function log Voln ((PSn (x) − z)◦ ) over u ∈ Rn (uk > 0, xk −
uk + uk−1 > 0) yields the exact tridiagonal Euler-Lagrange equations
1
1
−
+ 1j<n
zj
uj

1
1
−
xj+1 + uj
zj+1

!

=0

(1 ≤ j ≤ n),

(3)

with final coordinate pinned at u∗n = zn∗ = 12 (xn + u∗n−1 ).
3. As established by Pitman and Stanley [11] and Kung and Yan [4], the primal volume sequence Vk = Volk (PSk (x1 , . . . , xk )) satisfies the O(n2 ) Gončarov recurrence V0 = 1 and
P
k−1−j V X k−j /(k − j)!.
Vk = k−1
j j+1
j=0 (−1)
Theorem 1.2 (Exact 2D Strictly Monotone Radical Law and 3D Irreducible Quintic Santaló Law).
For low-dimensional Pitman-Stanley polytopes, the tridiagonal system (3) solves explicitly:
1. 2D All-Ratio Law: For t > 0, PS2 (1, t) has unique Santaló slack u∗1 (t) = 13 (1−t+(t2 +t+1)1/2 )
and exact Mahler volume

27(2t + 1)
MS PS2 (1, t) =
2(t2 + t + 1)3/2 − (2t + 1)(t + 2)(t − 1)
(2t + 1) 2(t2 + t + 1)3/2 + (2t + 1)(t + 2)(t − 1)
=
,
t2 (t + 1)2


(4)

d
+
which satisfies dt
MS (PS2 (1, t)) > 0 for every t > 0, increasing strictly from ∆2 = 27
4 (t → 0 )
√

through PS2 (1, 1) = 9 2 3 to Q2 = 8 (t → +∞). Evaluating (2) at the non-stationary midpoint
u1 = 12 yields Vol2 · Vol◦2 ( 12 ) = 8 identically with g ′ ( 12 ) = 14 ̸= 0, giving a direct proof that
MS (PS2 (1, t)) < 8 for all t > 0.
2


2. 3D Uniform Quintic Law: For PS3 (1, 1, 1) (Vol3 = 83 ), eliminating u2 and u1 from (3)
yields the two irreducible quintics
8u51 + 13u41 + u31 − 11u21 − u1 + 2 = 0,

36u52 + 21u42 − 31u32 − 24u22 + 2 = 0.

(5)

Each quintic has two roots in (0, 1) (extraneous roots near 0.4768 and 0.2583 whose partner
slacks are infeasible, and unique feasible Santaló partners u∗1 ≈ 0.610119, u∗2 ≈ 0.963680,
1+u∗
u∗3 = 2 2 ≈ 0.981840, with uniqueness guaranteed by strict convexity of the polar volume),
√
32
+
certifying ∆3 = 64
9 < MS (PS3 (1, 1, 1)) ≈ 9.8369 < PS3 (0 , 1, 1) = 6 3 < Q3 = 3 .
Theorem 1.3 (Unconditional Simplex Collapse and Rigorous 1D-Kepler n1/3 Upper Bound). For
n−1
uniform parking-function cubes PSn (1, . . . , 1) (Voln = (n+1)
):
n!
1. Unconditional Exact Limit: For every n ≥ 1,
√ 

1
(n + 1)n−1
(n + 1)n−1
n) ,
M
(∆
)
=
<
M
PS
(1,
.
.
.
,
1)
≤
exp
O(
n
n
S
S
(n + 1)2
(n!)2
(n!)2

(6)

e
proving unconditionally that limn→∞ Eff n (PSn (1, . . . , 1)) = 2π
= Eff ∞ (∆n ) < π2 = Eff ∞ (Qn ).
θ
2. Rigorous Boundary-Layered 1D-Kepler n1/3 Upper Bound: Let s(θ) = θ−sin
and
2π
θ
2
′′
−2
ϕ(θ) = M sin 2 be the exact cycloid solution of ϕ = −ϕ (ϕ(0) = ϕ(1) = 0) with peak M =
R
3
(2/π 2 )1/3 ≈ 0.587368 and virial action I ∗ = 01 ( 12 (ϕ′ )2 + ϕ1 ) ds = M
= 3(π 2 /2)1/3 ≈ 5.10753.
Matching uk = n2/3 ϕ(k/n) on the interior K < k ≤ n − K (K = 40) to feasible linear boundary
ramps on 1 ≤ k ≤ K and n − K < k ≤ n yields an unconditionally feasible profile for all
n ≥ 100 proving

MS PSn (1, . . . , 1) ≤


(n + 1)n−1
exp I ∗ n1/3 + C1 ln n + C0 .
2
(n!)

(7)

Remark 1.4 (Matching Lower Bound). Discrete Newton solutions of (3) up to n = 64,000 exhibit
Q
ln nk=1 ( z1∗ + u1∗ ) − I ∗ n1/3 ≈ −4.71 and u∗max /n2/3 → 0.587, indicating that I ∗ is also the exact
k

k

leading constant in the lower bound; proving a matching finite-n lower bound ≥ exp((I ∗ − o(1))n1/3 )
remains an open variational problem.
Theorem 1.5 (Continuous Deformed-Exponential Phase Transition Φ(q) at qc = 1 and −1/(4q 2 )
Deficit). For the geometric family PSn (1, q, . . . , q n−1 ) (q > 0), let Φ(q) denote the n → ∞ limit
of Eff n (PSn (1, q, . . . , q n−1 )). Let r0 (p) (0 < p < 1) be the smallest positive zero of the deformed
m
P
m ( 2 ) z m /m! [10, 7, 6, 14]. Then Φ(q) exists for every q > 0, is
exponential Ep (−z) := ∞
m=0 (−1) p
continuous at qc = 1, and obeys the exact phase-transition law

Φ(q) =

 e

 ,

 2π

0 < q ≤ 1,

2π

(8)

2

1 − 1/q
,
2π (q − 1) r0 (1/q)


q 1+
λ1 (q) fmin (q)



=

p

q > 1,

n
where λ1 (q) = limn→∞ (Voln /q ( 2 ) )1/n = (q−1)rq0 (1/q) ≤ e is the simple Krein-Rutman dominant

R q/(q−1)

eigenvalue of the pantograph integral operator (Tq f )(s) = s/q
f (t) dt, and fmin (q) = (1 +
p
n
1 − 1/q)2 satisfies the strict finite-n polar lower bound q ( 2 ) n! Vol ((PS −z)◦ ) > f (q)n for every
n

n

min

n ≥ 1 and z ∈ int(PSn ). As q → ∞ (p = 1/q → 0+ ), the O(1/q) terms cancel identically and
λ1 (q) fmin (q) = 4 −

1
1
23
1
301
−
−
−
−
+ O(q −7 ).
4q 2 12q 3 192q 4 24q 5 4608q 6
3

(9)


Figure 1: (a) Dimension-normalized Mahler efficiency Eff n of uniform parking-function cubes
PSn (1, . . . , 1) plunging from near Qn (2/π) to the simplex limit ∆n (e/(2π)). (b) Rescaled
Santaló upper-slack profile u∗k /n2/3 (n = 50 to 3000) matching the 1D-Kepler cycloid arch
(s(θ), ( π22 )1/3 sin2 2θ ).
Proposition 1.6 (Polymatroid Difference-Body Symmetrization Surges PSn − PSn ). For uniform
PSn := PSn (1, . . . , 1), by Frank’s g-polymatroid sum theorem [2] the centrally symmetric difference
body PSn − PSn equals
(

PSn − PSn =

)

w ∈ Rn :

X

wi ≤ max(S) for all ∅ =
̸ S ⊆ [n] ,

i∈S

having 2(2n − 1) facets (polar vertices ±eS / max(S)) and 2 · 3n−1 extreme vertices for 1 ≤ n ≤ 4
(also verified numerically at n = 5, V = 162). Writing Z(Cn+1 ) for the Mahler volume of the
175
n-dimensional cycle-graph zonotope (Z(C4 ) = 40
3 , Z(C5 ) = 12 ) and Πn+1 for the n-dimensional
128
625
permutohedron (Π3 = 9, Π4 = 9 , Π5 = 36 ), the exact rational Santaló-Mahler volumes of
PSn − PSn exceed both Qn and Z(Cn+1 ):

2

n

V

F

Voln

Vol◦n

Exact MS (PSn − PSn )

vs. Qn

vs. PSn

2
3
4

6
18
54

6
14
30

7
97/3
2119/12

5/4
67/162
3689/41472

35/4 = 8.750 > Q2
6499/486 ≈ 13.372 > Z(C4 ) > Q3
7816991/497664 ≈ 15.707 > Z(C5 ) > Q4

+9.4%
+25.4%
+47.3%

+12.3%
+35.9%
+73.0%

Proofs of Proposition 1.1, Theorems 1.2 and 1.3, and Proposition 1.6

Proof of Proposition 1.1 and Theorem 1.2. At each index k ∈ {1, . . . , n}, a vertex vϵ of PSn (x)
satisfies either the lower facet yk = 0 (outward normal −ek , slack zk ) or the upper partial-sum
P
P
facet kj=1 yj = Xk (outward normal kj=1 ej , slack uk ). Stacking these n row normals in order
k = 1, . . . , n produces a lower-triangular matrix Mϵ whose k-th diagonal entry is (−1)1−ϵk ∈ {−1, +1},
hence | det Mϵ | = 1 for all 2n vertices (Certificate C01). Because PSn (x) is simple, (PSn (x) − z)◦
1−ϵk ϵk −1
1 Qn
is triangulated from the origin into 2n simplices of volume n!
uk ) ; summing over ϵ ∈
k=1 (zk
P
n
n
{0, 1} factors identically into (2). Differentiating k=1 (log(xk + uk−1 ) − log(xk − uk + uk−1 ) − log uk )
with respect to uj yields (3), where j = n gives 1/zn = 1/un , i.e., u∗n = 12 (xn + u∗n−1 ). Part (3) is
the Gončarov recurrence of [11, 4] (verified in Certificate C02 and Lean Theorem 11 for k = 1 to 8).
1
For n = 2 with x = (1, t), Vol2 = t + 12 and u∗2 = t+u
reduce (2) to Vol◦2 = u1 (1−u12)(t+u1 ) .
2
Maximizing g(u
) = u1 (1 − u1 )(t + u1 ) gives 3u21 − 2(1 − t)u1 − t = 0, whose unique root in (0, 1) is
√ 1
1−t+ t2 +t+1
∗
u1 (t) =
. Expanding 27g(u∗1 ) = 2(t2 + t + 1)3/2 − (2t + 1)(t + 2)(t − 1) and rationalizing
3
4


via 4(t2 + t + 1)3 − (2t + 1)2 (t + 2)2 (t − 1)2 = 27t2 (t + 1)2 (Lean Theorem 4) yields (4). To prove strict
2
3/2
monotonicity in t > 0, write 27/MS (PS2 (1, t)) = h(t) := 2(t +t+1)
− (t + 2)(t − 1). Differentiating
2t+1
gives
√
t2 + t + 1 (8t2 + 8t − 1) − (2t + 1)3
′
h (t) =
.
(2t + 1)2
If 8t2 + 8t − 1 ≤ 0 then h′ (t) < 0 immediately; if 8t2 + 8t − 1 > 0, setting w := t2 + t > 0 gives
(2t + 1)6 − (t2 + t + 1)(8t2 + 8t − 1)2 = (4w + 1)3 − (w + 1)(8w − 1)2 = 27w > 0 (Lean Theorem 3),
d
so h′ (t) < 0 and dt
MS (PS2 (1, t)) > 0 for every t > 0. At u1 = 12 , Vol2 · Vol◦2 ( 12 ) = 8 identically while
g ′ ( 12 ) = 41 ̸= 0 (Lean Theorem 5), proving MS (PS2 (1, t)) < 8 for all t > 0.
For n = 3 with x = (1, 1, 1), eliminating u2 and u1 from (3) (Lean Theorem 6) yields (5).
Sign-change brackets (Certificate C04, Lean Theorem 13) isolate both roots in (0, 1) of each quintic:
2u3 +3u2 −1
for u1 ≈ 0.4768, the partner u2 = u21+2u 1−1 ≈ −0.559 < 0 is immediately infeasible, while for
1
1
u2 ≈ 0.2583 the partner u1 is infeasible. By strict convexity of the polar volume, the unique feasible
Santaló pair is (u∗1 , u∗2 ) ≈ (0.610119, 0.963680).
Proof of Theorem 1.3. (1) For every z ∈ int(PSn (1, . . . , 1)), nk=1 zk = Sn < n. By AM-GM on
positive zk ,


n
n 
n
Y
Y
1
1
1
n
+
>
≥ Pn
> 1,
zk
uk
z
k=1 zk
k=1
k=1 k
P

n−1

giving MS (PSn (1, . . . , 1)) > (n+1)
(n!)2

= (n + 1)−2 MS (∆n ). For the upper bound in (6), evaluate

(2) at the explicit feasible tent profile uk = min( k2 , n+1−k
, H) with H = max(1, ⌊ n/2⌋): on
2
the up-ramp (k ≤ 2H), zk = 12 so z1k + u1k ≤ 4; on the plateau (2H < k ≤ n − 2H), zk = 1
and uk = H so ln( z1k + u1k ) ≤ H1 ; on the down-ramp (k > n − 2H), zk = 32 so z1k + u1k ≤ 83 .
√
Q
n
Summing yields ln nk=1 ( z1k + u1k ) ≤ 2H ln 4 + H
+ 2H ln 38 = O( n) (Certificate C06), sealing
e
limn→∞ Eff n (PSn (1, . . . , 1)) = 2π
.
θ−sin θ
(2) Let (s(θ), ϕ(θ)) = ( 2π , M sin2 2θ ) (M = ( π22 )1/3 ), which satisfies ϕ(1 − s) = ϕ(s), ϕ′′ =
R
1
3
−ϕ−2 < 0, 12 (ϕ′ )2 − ϕ1 = − M
, and virial action I ∗ = 01 ( 12 (ϕ′ )2 + ϕ1 ) ds = M
. Near s = 0,
p

3

θ
9 1/3 2/3
4 1/3
2
2
s(θ) = 12π
(1 + O(θ2 )) and ϕ(θ) = M
s
and 0 < ϕ′ (s) ≤ ( 3s
)
4 θ (1 + O(θ )) yield ϕ(s) ≤ ( 2 )
1
on (0, 2 ]. Fix K := 40 and let n ≥ 100. Define the boundary-layered profile u0 = 0 and

uk :=


k 2/3



n ϕ(K/n),



K

1 ≤ k ≤ K,

n2/3 ϕ(k/n),

K < k ≤ n − K,





n − k 2/3
k − (n − K)



n ϕ(K/n) +
,

2K

K

We verify feasibility and bound ln
inequalities:

n − K < k ≤ n.

1
1
k=1 ( 1−∆k + uk ) (∆k = uk − uk−1 ) with explicit elementary

Qn

• Feasibility: Because ϕ is strictly concave, for every K < k ≤ n − K, |∆k | ≤ n−1/3 ϕ′ (K/n) ≤
2/3
4 1/3
1 1/3
( 3K
) = ( 30
) < 21 . On the up-ramp (1 ≤ k ≤ K), ∆k = n ϕ(K/n)
≤ ( 92 )1/3 K −1/3 < 12 , so
K
1
zk = 1 − ∆k > 2 > 0. On the down-ramp (n − K < k ≤ n), ∆k < 0 so zk = 1 − ∆k > 1 and
uk ≥ 12 . Hence z ∈ int(PSn (1, . . . , 1)) unconditionally.
• Boundary layers (1 ≤ k ≤ K and n − K < k ≤ n): Only 2K = 80 terms with zk ≥ 12
and uk ≥ 12 (after k = 1 where u1 ≥ c0 > 0), contributing at most a constant C0′ = O(1)
independent of n.
• Interior (K < k ≤ n − K): Because |∆k | ≤ 12 , the elementary bounds − ln(1 − ∆) ≤
∆ + 12 ∆2 + |∆|3 (since
ln


1
1
+
1 − ∆k
uk


P

j≥3

|∆|j
2
3
j ≤ 3 |∆| ) and ln(1 + w) ≤ w (w > 0) give


= − ln(1 − ∆k ) + ln 1 +
5

1 − ∆k
uk


1
1
|∆k |
≤ ∆k + ∆2k +
+ |∆k |3 +
.
2
uk
uk


Figure 2: (a) Exact continuous critical phase transition curve Φ(q) of PSn (1, q, . . . , q n−1 ): flat
simplex-collapse plateau Φ(q) = e/(2π) for 0 < q ≤ 1, continuous transition at qc = 1, and deformedexponential rise via E1/q (−z) toward 2/π. (b) Log-log verification of exact O(1/q) cancellation and
the −1/(4q 2 ) hypercube deficit law.
Summing over K < k ≤ n − K: (i) ∆k = un−K − uK = 0 by symmetry ϕ(1 − s) = ϕ(s); (ii)
since ϕ is symmetric and both (ϕ′ )2 and 1/ϕ are strictly decreasing on (0, 12 ], the mean-value
P

R
1 2
1
1/3 1−(K−1)/n ( 1 (ϕ′ )2 +
k=K+1 ( 2 ∆k + uk ) ≤ n
2
(K−1)/n
|∆k |
4
C
1
∗
1/3
3
+ O(1); (iii) on K < k ≤ n/2, |∆k | ≤ 3k and uk ≤ k , so summing
ϕ ) ds + O(1) ≤ I n
over both halves yields ≤ C1 ln n.

theorem and right-endpoint monotonicity give

Pn−K

Combining all three regions proves (7) unconditionally.
Proof of Proposition 1.6. The function b(S) := max(S) (∅ =
̸ S ⊆ [n], b(∅) := 0) is monotone
and submodular (since max(A ∪ B) + max(A ∩ B) ≤ max(A) + max(B), Lean Theorem 10), so
PSn = Q(0, b) is a polymatroid and hence a g-polymatroid, and − PSn = Q(−b, 0) is a g-polymatroid.
By Frank’s g-polymatroid sum theorem [2, Theorem 14.2.15], their Minkowski sum is the exact
g-polymatroid
(

PSn − PSn = Q(0, b) + Q(−b, 0) = Q(−b, b) =

)

w∈R :
n

X

wi ≤ max(S) ∀ ∅ ̸= S ⊆ [n] ,

i∈S

whose 2(2n − 1) defining inequalities give (PSn − PSn )◦ = conv{±eS / max(S) : ∅ =
̸ S ⊆ [n]}. ExactQ rank-based extreme-vertex enumeration and recursive pyramid integration in Certificate C11
(independently verified via ConvexHull in Layer 2 and Lean Theorem 16) establish the exact 2D,
3D, and 4D values and gains.

3

Proof of Theorem 1.5 (Complete Phase Transition at qc = 1)

Proof of Theorem 1.5. We treat the subcritical plateau (0 < q < 1), the supercritical phase (q > 1),
continuity at qc = 1, and the large-q expansion in turn.
k

1
1. Subcritical plateau (0 < q < 1). Here Xk = 1−q
1−q ∈ [1, 1−q ) (Lean Theorem 8). For the primal
n

3 ln n
volume, PSn (x) ⊆ Xn ∆n gives Voln (PSn (x)) ≤ Xn!n . Conversely, set m := ⌈ ln(1/q)
⌉ so q m ≤ n−3 .
Pm
Because Xk ≥ 1 for 1 ≤ k ≤ m and Xk ≥ Xm for k > m, the set {y ∈ Xm ∆n : j=1 yj ≤ 1} lies
P
mXm
inside PSn (x). For y uniform on Xm ∆n , E[ m
j=1 yj ] = n+1 , so Markov’s inequality yields

Voln (PSn (x)) ≥

n
Xm
mXm
1−
n!
n+1


=


Xnn
Xn
1 − O(n−2 ) 1 − O( lnnn ) = (1 − o(1)) n .
n!
n!

6


1
For the polar lower bound, nk=1 zk < Xn and AM-GM give Voln ((PSn −z)◦ ) > n!
(n/Xn )n . For the
Xn
matching polar upper bound, evaluate (2) at the uniform point zk = n+1 (1 ≤ k ≤ n). Because
k
k
k 7→ 1 − q k is strictly concave, Xk ≥ nk Xn for all 1 ≤ k ≤ n, hence uk = Xk − n+1
Xn > 0
Xn ≥ n(n+1)

P

′

2 ln n
(strictly feasible, certified in Certificate C10). Let m′ := ⌈ ln(1/q)
⌉ (q m ≤ n−2 ). For 1 ≤ k ≤ m′ ,
1
1 + uzkk ≤ 1 + nk ≤ n + 1; for m′ < k ≤ n and large n, Xk ≥ Xn (1 − 2(n+1)
) gives uk ≥ n+1−k
2(n+1) Xn and
zk
2
hence 1 + uk ≤ 1 + n+1−k . Taking logarithms yields

ln

n 
Y
1
k=1

zk

+

1
uk


≤ n ln


n+1
Xn


+ m′ ln(n + 1) +

n
X
2
j=1

j

= n ln


n+1
Xn


+ O (ln n)2 .


e
Multiplying primal and polar bounds proves Eff n (PSn (1, q, . . . , q n−1 )) → 2π
for every 0 < q < 1
(and q = 1 by Theorem 1.3(1)).

2. Supercritical primal rate (q > 1). In cumulative variables Sk =

j=1 yj (unit Jacobian),
n
k−1
PSn (x) = {0 ≤ S1 ≤ · · · ≤ Sn , Sk ≤ Xk }. Rescaling tk := Sk /q
(Jacobian q ( 2 ) ) gives 0 ≤ tk ≤
1−k
q
bk := q−q
q−1 ↑ b∞ := q−1 and tk ≥ tk−1 /q, so

Voln (PSn (x))
=
n
q(2)

Z b2

Z b1

dt1

dt2 · · ·

Z bn
tn−1 /q

t1 /q

0

Pk

dtn = ⟨1[0,b1 ] , A2 A3 · · · An 1⟩,

bk
b∞
where (Ak f )(s) = s/q
f (t) dt and (Tq f )(s) = s/q
f (t) dt on C([0, b∞ ]). The integral operator Tq is
q
1
compact on C([0, b∞ ]) by Arzelà-Ascoli. Moreover, because b∞ /q = q−1
< q−1
= b∞ , every nonzero
2
nonnegative f ∈ C([0, b∞ ]) satisfies (Tq f )(s) > 0 on [0, b∞ ) and hence (Tq f )(s) ≥ c > 0 uniformly
on the entire closed interval [0, b∞ ]. By the Krein-Rutman theorem [3], Tq has a unique simple
dominant eigenvalue λ1 (q) R> 0 with a strictly positive eigenfunction f1 ∈ C([0, b∞ ]).
b∞
Extending f1 (s) := λ11 s/q
f1 (t) dt to [0, qb∞ ] yields f1 (s) > 0 on the entire half-open interval
[0, qb∞ ) (since s/q ∈ [0, b∞ ) and f1 > 0 on [0, b∞ ]) together with f1 (qb∞ ) = 0. Differentiating
gives λ1 f1′ (s) = − 1q f1 (s/q), whose unique analytic solution with f1 (0) = 1 is the entire order-0
series f1 (s) = E1/q (−s/(qλ1 )). Because f1 is strictly positive on [0, qb∞ ) and vanishes at qb∞ , the
q
∞
point z = qb
qλ1 = (q−1)λ1 is automatically the smallest positive zero r0 (1/q) of E1/q (−z), proving
λ1 (q) = (q−1)rq0 (1/q) without any auxiliary root-separation hypothesis. Finally, Ak ≤ Tq gives
n
lim sup(Voln /q ( 2 ) )1/n ≤ λ1 (q); conversely, for any ε ∈ (0, 1), bk ≥ (1 − ε)b∞ for all k ≥ k0 (ε), and
n
scaling [0, (1 − ε)b∞ ] rescales Tq by (1 − ε), giving lim inf(Voln /q ( 2 ) )1/n ≥ (1 − ε)λ1 (q) for every
n
ε > 0. Thus (Vol /q ( 2 ) )1/n → λ (q).

R

R

n

1

3. Supercritical polar rate (q > 1): exact Cauchy-Schwarz lower bound and ramp upper
bound. Set p := 1/q ∈ (0, 1) and vk := uk /q k−1 > 0 (v0 := 0), so zk /q k−1 = 1 + pvk−1 − vk > 0
and

n 
Y
n
1
1
◦
(
)
2
q n! Voln (PSn −z) =
+
.
1 + pvk−1 − vk
vk
k=1
For each k, applying Cauchy-Schwarz X1 + Y1 (a2 X + b2 Y ) ≥ (a + b)2 (Lean Theorem 1) with
√
X = 1 + pvk−1 − vk , Y = vk , a = 1, and b = 1 − p yields


1

1
+
1 + pvk−1 − vk
vk


1 + p(vk−1 − vk ) ≥ 1 +


p

1−p

2

= fmin (q),

where every factor wk := 1 + p(vk−1 − vk ) = (1 + pvk−1 − vk ) + (1 − p)vk is strictly positive. By
P
Q
telescoping (Lean Theorem 2), nk=1 wk = n − pvn < n, so AM-GM gives nk=1 wk < 1 and hence
n
the strict finite-n lower bound q ( 2 ) n! Voln ((PSn −z)◦ ) > fmin (q)n for every n ≥ 1 and z ∈ int(PSn ).
7


∗ (q)
√
1
For the matching upper bound, let v ∗ (q) := ((1 − p) + 1 − p)−1 < 1−p
and θ := 1+(1−p)v
∈
2
1
θ
θ
∗
k
k
( 2 , 1), and set vk := min(v (q), 1−p (1 − p )). Because ak := 1−p (1 − p ) satisfies ak = θ + pak−1
θ
> v ∗ (q), there is a finite index k0 (q) independent of n such that
and increases strictly to 1−p
1 + pvk−1 − vk ≥ 1 − θ > 0 for k ≤ k0 (q) + 1 and vk = vk−1 = v ∗ (q) for every k > k0 (q) + 1, where the
n
factor equals fmin (q) identically. Thus fmin (q)n < q ( 2 ) n! Voln ((PSn −z ∗ )◦ ) ≤ C(q)fmin (q)n , proving
the polar rate fmin (q). Multiplying primal and polar rates and dividing by ωn2 ∼ (2πe/n)n proves
(8).

4. Continuity at qc = 1 and large-q deficit series. In the reflected coordinate u = b∞ − s ∈
R 1+u/q
g(v) dv. Testing the strictly positive function g(u) = eu gives
[0, b∞ ], Tq becomes (Teq g)(u) = 0
1+u/q
u
(Teq g)(u) = e
− 1 < e · e for all u ≥ 0, so Collatz-Wielandt monotonicity gives λ1 (q) ≤ e for
0
every q > 1. Conversely, fix any ω ∈ (0, 12 ), set ϕ0 := arctan ω ∈ (0, ω) and Lω := π−ϕ
ω , and choose
0
< ω 2 . Define gω (v) := sin(ωv + ϕ0 )ev ≥ 0
q > 1 small enough that Lω < b∞ and (1 − 1/q)Lω ≤ ω−ϕ
2ω
√
d
on [0, Lω ] and 0 on (Lω , b∞ ]. Because dv [sin(ωv)ev ] = 1 + ω 2 sin(ωv + ϕ0 )ev , for every u ∈ [0, Lω ]
U

)e
√
with U := min(Lω , 1 + u/q) we have (Teq gω )(u) = sin(ωU
:
1+ω 2
sin(ωU )
• If 1 + u/q ≤ Lω , then U ≥ u + 1 − ω 2 , ωu + ϕ0 < ωU ≤ π − ϕ0 , and sin(ωu+ϕ
≥ ϕω0 , giving
0)
1−ω 2

(Teq gω )(u) ≥ ωe √1+ωϕ02 gω (u).
• If 1 + u/q > Lω , then U = Lω and x := Lω − u ∈ [0, 1] satisfies sin(ωu + ϕ0 ) = sin(ωx) ≤ ωx,
x
ω
e
sin(ωLω ) = √1+ω
, and ex ≥ e, giving (Teq gω )(u) ≥ 1+ω
2 gω (u).
2
1−ω 2

e
+
Hence lim inf q→1+ λ1 (q) ≥ min( ωe √1+ωϕ02 , 1+ω
2 ) → e as ω → 0 . Combined with λ1 (q) ≤ e and

e
fmin (q) → 1, this proves limq→1+ Φ(q) = 2π
. (As noted in [14], (1 − p)r0 (p) = e−1 (1 + O((1 − p)2/3 ))
as p → 1− , which explains why λ1 (1.02) ≈ 2.43 still sits noticeably below e while fmin (q) =
√
1 + 2 q − 1 + O(q − 1) drives the steep rise near qc = 1.) Finally, solving Ep (−r0 (p)) = 0 order-by√
order over Q and convolving with (1 − p)−1 and (1 + 1 − p)2 (derived from scratch in Certificate C08
and Lean Theorem 12) proves (9).

4

Parameter Curves, Surges, and Four-Layer Verification Ledger

Figure 3 displays the low-dimensional parameter curves alongside the 2D, 3D, and 4D symmetrization
surges. All computational and algebraic claims are verified across four reproducible layers (Table 1
states the exact formalization scope of Layer 3 honestly):
1. Layer 1 (scripts/verify_zero_float.py): Pure integer and fractions.Fraction suite
with strict self-AST audit AST_AUDIT=(0, 0, 0), emitting 12 SHA-256 JSON certificates
(C01 to C12) and MANIFEST.json, including the subcritical uniform-zk polar excess (C10) and
finite-n supercritical Cauchy-Schwarz polar check (C09).
2. Layer 2 (tests/test_all.py): 10 independent adversarial tests (pytest -v -W error,
10/10 passed) cross-checking via scipy.spatial.ConvexHull, SymPy, 45-digit mpmath, tridiagonal Newton up to n = 2000, and negative controls.
3. Layer 3 (EqPuzzlePitmanStanley.lean, AuditAxioms.lean): Pure-Init Lean 4.36.0 library
compiled with warnings as errors (16/16 theorems, zero sorry, zero Classical.choice, zero
ofReduceBool, fresh-environment leanchecker PASS).
4. Layer 4 (paper/main.pdf, SHA256SUMS): Visually audited 300-DPI PNG figures, clean A4
PDF, and verified SHA-256 manifest.

8


Figure 3: (a) Exact
√ 2D strictly monotone radical curve MS (PS2 (1, t)) (27/4 ↑ 8) and 3D curve
MS (PS3 (t, 1, 1)) (6 3 ↓ 64/9), both staying strictly below Qd . (b) Complete 2D, 3D, and 4D ladders
contrasting the non-symmetric Pitman-Stanley deficit against the polymatroid difference-body surges
PSd − PSd > Qd (+9.4%, +25.4%, +47.3% vs Qd ).

References
[1] J. Bourgain and V. D. Milman, New volume ratio properties for convex symmetric bodies in Rn ,
Invent. Math. 88 (1987), no. 2, 319 to 340.
[2] A. Frank, Connections in Combinatorial Optimization, Oxford Lecture Series in Mathematics
and its Applications, Vol. 38, Oxford University Press, Oxford, 2011.
[3] M. G. Krein and M. A. Rutman, Linear operators leaving invariant a cone in a Banach space,
Uspekhi Mat. Nauk 3 (1948), no. 1(23), 3 to 95 (English transl., Amer. Math. Soc. Transl. 26,
1950).
[4] J. P. S. Kung and C. H. Yan, Gončarov polynomials and parking functions, J. Combin. Theory
Ser. A 102 (2003), no. 1, 16 to 37.
[5] G. Kuperberg, From the Mahler conjecture to Gauss linking integrals, Geom. Funct. Anal. 18
(2008), no. 3, 870 to 892.
[6] J. K. Langley, A certain functional-differential equation, J. Math. Anal. Appl. 244 (2000), no. 2,
564 to 567.
[7] Y. Liu, On some conjectures by Morris et al. about zeros of an entire function, J. Math. Anal.
Appl. 226 (1998), no. 1, 1 to 5.
[8] K. Mahler, Ein Übertragungsprinzip für konvexe Körper, Časopis Pěst. Mat. Fys. 68 (1939), 93
to 102.
[9] M. Meyer and S. Reisner, Shadow systems and volumes of polar convex bodies, Mathematika 53
(2006), no. 1, 129 to 148.
[10] G. R. Morris, A. Feldstein, and E. W. Bowen, The Phragmén-Lindelöf principle and a class of
functional differential equations, in Ordinary Differential Equations, Academic Press, New York,
1972, pp. 513 to 540.
[11] J. Pitman and R. P. Stanley, A polytope related to empirical distributions, plane trees, parking
functions, and the associahedron, Discrete Comput. Geom. 27 (2002), no. 4, 603 to 634.

9


Table 1: Honest scope boundary of the pure-Init Lean 4.36.0 formalization (16/16 theorems, zero
Classical.choice, fresh-environment leanchecker PASS).
Lean Group

Mechanized Scope (Pure Init)

Analytic / Layer-1 Companion

Part I (Theorems 1 to 10): Cleared Cauchy-Schwarz polar step
Universal algebra &
(X + Y )(a2 X + b2 Y ) ≥ (a + b)2 XY ;
duality engines
arbitrary-length telescoping weight
sum; 2D monotonicity identity
(4w + 1)3 − (w + 1)(8w − 1)2 = 27w;
2D rationalization and midpoint
identities; 3D resultant step; ±1
diagonal sign product; geometric-sum
telescoping; facet growth; submodular
max identity.

Simple-polytope polar
triangulation, strict convexity of
Santaló points, continuum Kepler
cycloid ODE, Krein-Rutman
spectral theory, and Frank’s
g-polymatroid sum theorem
(Sections 2 and 3; C01 to C11).

Part II (Theorems 11 to
16): Derived series, roots
& ladders

Exact-Q convex gradient atlas
n = 2..10 (C05), feasible tent and
cycloid trials (C06, C07),
subcritical uniform-zk excess
(C10), exact pyramid integration
(C11), and ConvexHull checks
(Layer 2).

Recursive Gončarov-Cayley volumes
k = 1..8; order-by-order Hensel solver
of Ep (−r0 (p)) = 0 deriving r0 (p) and
the p6 deficit series from scratch; both
roots in (0, 1) of each 3D quintic;
Kepler constant brackets; alternating
E1/2 (−z) bracket; 2D/3D/4D
difference-body ladders and gains vs
Qn .

[12] L. A. Santaló, Un invariante afín para los cuerpos convexos del espacio de n dimensiones,
Portugaliae Math. 8 (1949), 155 to 161.
[13] A. D. Sokal, The leading root of the partial theta function, Adv. Math. 229 (2012), no. 5, 2603
to 2621.
[14] L. Wang and C. Zhang, Zeros of the deformed exponential function, Adv. Math. 332 (2018),
311 to 348.

10

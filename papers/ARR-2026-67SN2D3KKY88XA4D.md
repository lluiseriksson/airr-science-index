# Exact High-Dimensional Sharpness, Universal Fixed-Dimension Gap, and Non-Gaussian Extremality in the Renyi Entropy Power Inequalities

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-67SN2D3KKY88XA4D/](https://airr.science/papers/ARR-2026-67SN2D3KKY88XA4D/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-67SN2D3KKY88XA4D/ARR-2026-67SN2D3KKY88XA4D-v1.pdf](https://airr.science/papers/ARR-2026-67SN2D3KKY88XA4D/ARR-2026-67SN2D3KKY88XA4D-v1.pdf)
- **AIRR Identifier:** `ARR-2026-67SN2D3KKY88XA4D` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability theory, Mathematical analysis, Information theory
- **Keywords:** Renyi entropy power inequality, Bobkov-Chistyakov constant, Ram-Sason inequality, Bobkov-Marsiglietti-Li power exponent, Wishart-Gram density, Sherman-Morrison duality, Young inequality, Carlen-Loss Nash inequality, interval arithmetic, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.22/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202667sn2d3kky88xa4d.v1](https://n2t.net/ark:/77985/a1arr202667sn2d3kky88xa4d.v1)

## How to Cite

> Lluis Eriksson (2026). Exact High-Dimensional Sharpness, Universal Fixed-Dimension Gap, and Non-Gaussian Extremality in the Renyi Entropy Power Inequalities. AIRR.SCIENCE, ARR-2026-67SN2D3KKY88XA4D (v1). https://airr.science/papers/ARR-2026-67SN2D3KKY88XA4D/

```bibtex
@article{arr_2026_67sn2d3kky88xa4d,
  author  = {Lluis Eriksson},
  title   = {{Exact High-Dimensional Sharpness, Universal Fixed-Dimension Gap, and Non-Gaussian Extremality in the Renyi Entropy Power Inequalities}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-67SN2D3KKY88XA4D (v1)},
  url     = {https://airr.science/papers/ARR-2026-67SN2D3KKY88XA4D/},
}
```

## Abstract

For independent random vectors X_1,..., X_n in R^d and Renyi order r in (1, infinity), the Renyi entropy power inequalities (EPIs) of Bobkov and Chistyakov (2015), Ram and Sason (2016), Bobkov and Marsiglietti (2017), and Li (2018) establish dimension-free lower bounds via the sharp Young inequality of Beckner, Brascamp, and Lieb combined with Holder interpolation. First (Theorem 1), for every r in (1, infinity), every n >= 2, and every positive weight vector w in Delta_{n-1}, independent uniform distributions on centered Euclidean balls in R^d achieve the Ram and Sason Theorem 2 bound identically as d -> infinity, proved via a Holder small-ball bound, the exact Wishart and Gram density, and an explicit Sherman and Morrison inverse Gram matrix built from the Ram and Sason KKT maximizer. Consequently, the Bobkov and Chistyakov constant c_r = e^{-1} r^{1/(r-1)}, the Ram and Sason constant c_r^{(n)}, and the Li power exponent alpha_Li(r) = log 2 / log(2 c_r^{(2)}) are all exact in the dimension-free regime, closing the factor-of-two asymptotic gap between Bobkov and Marsiglietti (2017) and Li (2018). Second (Theorem 2), for collision entropy r = 2 in dimension d = 1 and all independent real random variables X, Y of arbitrary scales, we prove N_2(X+Y) >= (171/200)(N_2(X) + N_2(Y)) and N_2(X+Y)^{259/200} >= N_2(X)^{259/200} + N_2(Y)^{259/200}, strictly improving 27/32 = 0.84375 to 0.855 and log 2 / log(27/16) = 1.32470... to 1.295 via rearrangement, quantitative Holder stability, an antiderivative Dirichlet and Poincare lemma, Plancherel cross-term reduction, and zero-float FLINT-Arb interval certification; we also prove analytically that c_r^{(2)}(1) > c_r^{(2)} and alpha*(r, 1) < alpha_Li(r) for every real r in (1, infinity). Third (Theorems 3 and 4), we evaluate the exact rational Epanechnikov ratio 53361/55778 < 1, construct a degree-6 rational polynomial certifying c_2^{(2)}(1) < 0.954175 and alpha*(2, 1) > 1.072587, and integrate the sharp Carlen and Loss Nash inequality along the heat flow to obtain the sharp dimensional constant kappa_d = j_{d/2,1}^2 |B_d|^{2/d} / (4 pi (1 + d/2)^{1+2/d}) -> e/4 in N_2(X+Y) >= N_2(X) + kappa_d N_2(Y), with kappa_1 = 8 pi / 27 excluding Gaussian summands of weight w_Y in (0, 0.662] union [0.955, 1) from attaining c_2^{(2)}(1).

## Full Text

AIRR.SCIENCE · ARR-2026-67SN2D3KKY88XA4D v1 [Mathematics] 13 Dec 2026

Exact High-Dimensional Sharpness, Universal Fixed-Dimension
Gap,
and Non-Gaussian Extremality in the Rényi Entropy Power
Inequalities
Lluı́s Eriksson
December 2026
Abstract
For independent random vectors X1 , . . . , Xn in Rd and Rényi order r ∈ (1, ∞), the Rényi
entropy power inequalities (EPIs) of Bobkov and Chistyakov (2015), Ram and Sason (2016),
Bobkov and Marsiglietti (2017), and Li (2018) establish dimension-free lower bounds via the
sharp Young inequality of Beckner, Brascamp, and Lieb combined with Hölder interpolation.
Three questions concerning the sharpness of these inequalities remain central: whether the
dimension-free constants and power exponents are exact as d → ∞, whether fixed dimension
d = 1 exhibits a strict gap above the Young and Hölder barrier, and how far the optimal
one-dimensional constants lie from Gaussian values.
We answer these questions as follows. First (Theorem 1.1), for every r ∈ (1, ∞), every
n ≥ 2, and every positive weight vector w ∈ ∆n−1 , independent uniform distributions on
centered Euclidean balls in Rd achieve the Ram and Sason Theorem 2 bound identically as
d → ∞. The proof pairs a Hölder small-ball bound with the exact Wishart and Gram density
and an explicit Sherman and Morrison inverse Gram matrix constructed from the Ram and
Sason KKT maximizer. Consequently, the Bobkov and Chistyakov constant cr = e−1 r1/(r−1) ,
(n)
(2)
the Ram and Sason constant cr , and the Li power exponent αLi (r) = log 2/ log(2cr ) are
all exact in the dimension-free regime, closing the factor-of-two asymptotic gap between the
lower bound of Bobkov and Marsiglietti (2017) and the upper bound of Li (2018).
Second (Theorem 1.3), we prove a quantitative strict improvement over the Young and
Hölder barrier in d = 1 for collision entropy r = 2: for all independent real random variables
X, Y with finite L2 densities and arbitrary scales,

171
N2 (X + Y ) ≥
N2 (X) + N2 (Y ) ,
200
N2 (X + Y )259/200 ≥ N2 (X)259/200 + N2 (Y )259/200 ,
strictly improving 27/32 = 0.84375 to 0.855 and log 2/ log(27/16) ≈ 1.32470 to 1.295. The
proof combines Riesz symmetric decreasing rearrangement, a quantitative Hölder-deficit
stability lemma, an antiderivative Dirichlet and Poincaré spectral inequality on level sets,
a Plancherel cross-term identity, an explicitly stated upper-bound functional, and zerofloat FLINT-Arb interval certification (accompanied by standalone Init-only Lean 4.36.0
proofs of the underlying integer and algebraic identities). We further prove analytically that
(2)
(2)
cr (1) > cr and α∗ (r, 1) < αLi (r) hold strictly for every real r ∈ (1, ∞).
Third (Theorems 1.4 and 1.5), evaluating the one-dimensional Epanechnikov counterexample noted in Bobkov and Marsiglietti (2017), we compute its exact rational value
N2 (X + X ′ )/(2N2 (X)) = 53361/55778 ≈ 0.956668 and construct a degree-6 rational
(2)
polynomial certifying c2 (1) < 0.954175 and α∗ (2, 1) > 1.072587. Finally, integrating the sharp Carlen and Loss Nash inequality along the heat flow yields the explicit
2
sharp constant κd = jd/2,1
|Bd |2/d /(4π(1 + d/2)1+2/d ) → e/4 in the Gaussian-summand
Rényi-2 EPI N2 (X + Y ) ≥ N2 (X) + κd N2 (Y ) for every d ≥ 1. In d = 1, κ1 = 8π/27
yields (1 + κ1 )/2 > 0.965421 > 0.954175, excluding any Gaussian summand of weight
(2)
wY ∈ (0, 0.662] ∪ [0.955, 1) (in particular, any equal-scale pair) from attaining c2 (1).

1


1

Introduction and Main Results

For a random vector X in Rd with Lebesgue density fX and order r ∈ (1, ∞), the Rényi entropy
and Rényi entropy power are defined by


Z
− 2r
2
1
r
fX (x) dx,
Nr (X) := exp
hr (X) :=
log
hr (X) = ∥fX ∥r d(r−1) .
1−r
d
Rd
R
As r → 1+ , hr (X) converges to the Shannon differential entropy h1 (X) = − fX log fX , and
the classical entropy power inequality (EPI) of Shannon (1948) and Stam (1959) asserts that for
independent random vectors X, Y in Rd ,
N1 (X + Y ) ≥ N1 (X) + N1 (Y ),
with equality if and only if X and Y are Gaussian with proportional covariance matrices.
For Rényi orders r > 1, unit-constant additivity Nr (X + Y ) ≥ Nr (X) + Nr (Y ) fails in general.
Bobkov and Chistyakov [2] established the universal multiplicative Rényi EPI in all dimensions:
for independent X1 , . . . , Xn in Rd ,
Nr (X1 + · · · + Xn ) ≥ cr

n
X

Nr (Xk ),

cr :=

k=1

1
1 r−1
r .
e

(1)

Ram and Sason [12] refined (1) for a fixed number n ≥ 2 of summands by optimizing the
exponents in the sharp Young inequality of Beckner [1] and Brascamp and Lieb [5] (see also
Rioul [13] for a transport proof), obtaining both a symmetric constant
 ′

n
X
1
1 nr −1
(n)
r−1
,
(2)
Nr (X1 + · · · + Xn ) ≥ c(n)
N
(X
),
c
:=
r
1
−
r
k
r
r
nr′
k=1

where r′ := r/(r − 1) is the Hölder conjugate of r, and a scale-dependent bound (Ram and
Sason [12, Theorem 2]; re-derived directly in Section 2 for self-containment):
for any positive
P
weights w = (w1 , . . . , wn ) ∈ ∆n−1 defined by wk := Nr (Xk )/ nj=1 Nr (Xj ),
!
Nr (X1 + · · · + Xn )
(n)
Pn
(3)
f0 (t; w) ,
≥ cr (w) := exp max
t∈∆◦n−1
k=1 Nr (Xk )
where


n
n 
X
log r X
tk
tk
tk
′
f0 (t; w) :=
−
tk log
+r
1 − ′ log 1 − ′ .
r−1
wk
r
r
k=1

(4)

k=1

In the limiting case r = ∞ (maxima of densities, where c∞ = 1/e), the asymptotic sharpness
of 1/e for uniform distributions on high-dimensional Euclidean balls and related Rogozin-type
bounds were previously established by Bobkov and Chistyakov [3] and Madiman, Melbourne, and
Xu [10]; further Rényi EPI refinements for structured classes were explored by Li, Marsiglietti,
and Melbourne [8]. To our knowledge, exact pointwise and uniform dimension-free sharpness for
finite Rényi orders r ∈ (1, ∞) has not previously been established.
To restore additivity with unit coefficient, Bobkov and Marsiglietti [4, Theorem 1] introduced
the power-modified Rényi EPI
Nr (X + Y )α ≥ Nr (X)α + Nr (Y )α

(5)

+
and proved (5) for all α ≥ r+1
2 (which recovers α = 1 as r → 1 ). Jiange Li [7, Theorem 2.1]
improved the universal dimension-free exponent in (5) to


−1
log 2
log r
r+1
r+1
1
αLi (r) :=
= 1+
+
log
,
(6)
(2) 
log 2 r − 1 r − 1
2r
log 2cr

2


(2)

log 2
log 2
which satisfies log(2cr ) = log r+1−2
+ O(r−2 log r) and hence grows as αLi (r) ∼ rlog
r
r as
r → ∞. By testing one-dimensional uniform distributions on [0, 1], Bobkov and Marsiglietti [4,
(r−1) log 2 
2
∼ r2 log
Proposition 3] proved the lower bound α∗ (r, d) ≥ max 1, 2 log((r+1)/2)
log r , leaving a factorof-two asymptotic gap (and an unknown exact value at every finite r) noted in Li [7, Remark 2.2].
For each dimension d ≥ 1, order r ∈ (1, ∞), and n ≥ 2, define the optimal dimensional
constants

Nr (X1 + · · · + Xn )
Pn
,
c(n)
r (d) := inf
k=1 Nr (Xk )
n
o
α∗ (r, d) := inf α > 0 : Nr (X + Y )α ≥ Nr (X)α + Nr (Y )α ,
where the infima range over all independent random vectors with finite Rényi entropies in Rd .
Define the dimension-free constants
α∗ (r, ∞) := sup α∗ (r, d).

(n)
c(n)
r (∞) := inf cr (d),
d≥1

d≥1

For every d ≥ 1 and α ≥ 1, convexity of u 7→ uα gives minw∈(0,1) (wα + (1 − w)α )1/α = 21/α−1 ;
since α∗ (r, d) > 1 (Bobkov and Marsiglietti [4, Section V]; also directly for r = 2 and every d ≥ 1
(n)
(n)
by tensorizing d independent copies of Theorem 1.4(a), which gives cr (kd) ≤ cr (d)), this
∗
(2)
(2)
yields cr (d) ≥ 21/α (r,d)−1 , or equivalently α∗ (r, d) ≥ log 2/ log(2cr (d)). (We do not assume
(n)
(n)
(n)
monotonicity of d 7→ cr (d); rather, the existence of the limits limd→∞ cr (d) = cr (∞) and
limd→∞ α∗ (r, d) = α∗ (r, ∞) follows directly from the sandwich in Theorem 1.1 and Corollary 1.2.)

Main Theorems
Our first theorem proves that the Ram and Sason Theorem 2 bound (3) is asymptotically exact
pointwise for every finite order r ∈ (1, ∞), every n ≥ 2, and every weight vector w ∈ ∆n−1 ,
attained by independent uniform distributions on centered Euclidean balls Bd (0, ρk ) ⊂ Rd .
Theorem 1.1 (Exact dimension-free sharpness). Let r ∈ (1, ∞), n ≥ 2, and w = (w1 , . . . , wn ) ∈
(d)
(d)
∆n−1 with wk > 0 for all k. For each d ≥ n + 1, let X1 , . . . , Xn be independent random

P
√
(d)
(d)
(d)
vectors with Xk ∼ Unif Bd (0, wk ) so that Nr (Xk )/ nj=1 Nr (Xj ) = wk . Then
(d)

(d) 

Nr X1 + · · · + Xn
lim
Pn
(d) 
d→∞
k=1 Nr Xk

!
= c(n)
r (w) = exp

max f0 (t; w) .

t∈∆◦n−1

(7)

Corollary 1.2 (Sharpness of Bobkov and Chistyakov, Ram and Sason, and Li). For every
r ∈ (1, ∞) and every n ≥ 2:
nr′ −1
1
(n)
(n)
(n)
1. limd→∞ cr (d) = cr (∞) = cr = r r−1 1 − nr1 ′
, so Ram and Sason [12, Theorem 1]
is exact in the dimension-free regime.
(n)

(n)

1

2. inf n≥2 cr (∞) = limn→∞ cr (∞) = 1e r r−1 = cr , so Bobkov and Chistyakov [2] is exact in
the dimension-free and unbounded-summand regime.
3. limd→∞ α∗ (r, d) = α∗ (r, ∞) = αLi (r) =

log 2
(2) , so the Li [7] power exponent is exact in
log(2cr )

the dimension-free regime, closing the factor-of-two asymptotic gap of [4, 7].
In fixed dimension d = 1, our second theorem proves that a strict dimensional gap separates
d = 1 from the Young and Hölder barrier for every r ∈ (1, ∞), with certified quantitative bounds
for r = 2.
3


Theorem 1.3 (Fixed-dimension improvement and universal gap in d = 1).
(a) Certified bounds for collision entropy (r = 2). For all independent real random
variables X, Y with finite L2 densities (of arbitrary scales),
N2 (X + Y ) ≥


171
N2 (X) + N2 (Y )
200

(8)

and
N2 (X + Y )259/200 ≥ N2 (X)259/200 + N2 (Y )259/200 .
(2)

(9)

(2)

27
259
∗
In particular, c2 (1) ≥ 171
200 = 0.855 > 32 = 0.84375 = c2 (∞) and α (2, 1) ≤ 200 =
log 2
1.295 < log(27/16)
≈ 1.32470 = α∗ (2, ∞).

(b) Universal strict gap for all orders. For every real r ∈ (1, ∞),
(2)
(2)
c(2)
r (1) > cr = cr (∞)

and

α∗ (r, 1) < αLi (r) = α∗ (r, ∞).

Bobkov and Marsiglietti [4, Section V] noted (without computing its numerical value) that
the Epanechnikov (Beta) density fEp (x) = 34 (1 − x2 )1[−1,1] (x) violates the unit-constant Rényi-2
EPI in d = 1. Our third theorem evaluates this counterexample in exact rational arithmetic and
(2)
constructs a degree-6 rational polynomial witness giving sharper upper bounds on c2 (1) and
lower bounds on α∗ (2, 1).
(2)

Theorem 1.4 (Exact rational bounds on c2 (1) and α∗ (2, 1)).
(a) If X, X ′ are independent copies with the Epanechnikov density fEp (x) = 34 (1 − x2 )1[−1,1] (x),
then ∥fEp ∥22 = 35 , ∥fEp ∗ fEp ∥22 = 167
385 , and
N2 (X + X ′ )
53361
=
≈ 0.9566675 < 1,
2N2 (X)
55778

α∗ (2, 1) ≥

log 2
≈ 1.068274.
log(106722/55778)

(b) If X, X ′ are independent copies with normalized degree-6 rational polynomial density
9
2 2
2 3
proportional to (1 − x2 ) + 27
73 (1 − x ) + 74 (1 − x ) on [−1, 1], then
R6 :=

∥f ∗ f ∥22
570989921896927167885869
,
=
788782631073997529690133
∥f ∥22

giving the exact rational ratio
(2)

N2 (X + X ′ )
1
=
2N2 (X)
2R62
622178039084018093318443079360088114838997557689
< 0.954175
=
652058981815717974544580998288927669582019770322

c2 (1) ≤

log 2
and α∗ (2, 1) ≥ log(1/R
2 ) > 1.072587.
6

Finally, integrating the sharp Carlen and Loss Nash inequality [6] along the heat flow (a
classical mechanism, used locally at α = 1 in Bobkov and Marsiglietti [4, Section V]) yields the
explicit sharp dimensional constant κd in the Gaussian-summand Rényi-2 EPI for every d ≥ 1,
together with a scale-explicit exclusion of Gaussian summands in d = 1.
Theorem 1.5 (Exact sharp Gaussian-summand Rényi-2 EPI in all dimensions). For every
dimension d ≥ 1, every random vector X in Rd with fX ∈ L1 ∩ L2 (Rd ), and every independent
nondegenerate Gaussian vector Y ∼ N (m, Σ) in Rd ,
N2 (X + Y ) ≥ N2 (X) + κd N2 (Y ),
4

κd :=

2
jd/2,1
|Bd |2/d

4π (1 + d/2)1+2/d

,

(10)


where jν,1 denotes the first positive zero of the Bessel function Jν and |Bd | = π d/2 /Γ(d/2 + 1) is
the volume of the Euclidean unit ball in Rd . The constant κd is optimal: it is attained in the
limit of the increment ratio (N2 (X + Y ) − N2 (X))/N2 (Y ) as Σ → 0 when X has the compactly
supported Carlen and Loss radial Bessel density. Moreover:
1. limd→∞ κd = 4e ≈ 0.679570.
2. In d = 1, κ1 = 8π
27 ≈ 0.930842. For any independent real X, Y with Y Gaussian and
relative Gaussian weight wY := N2 (Y )/(N2 (X) + N2 (Y )),

N2 (X + Y )
≥ max wY , 1 − (1 − κ1 )wY .
N2 (X) + N2 (Y )
In particular, whenever wY ∈ (0, 0.662]∪[0.955, 1) (including the equal-scale case wY = 1/2,
where the bound is (1 + κ1 )/2 = (27 + 8π)/54 > 0.965421), the ratio strictly exceeds
(2)
0.954175 > c2 (1). Thus no pair (X, Y ) with a Gaussian summand in this weight range
(2)
can attain c2 (1).
Table 1 summarizes the resulting landscape for collision entropy r = 2.
Table 1: Summary of exact values and certified bounds for the Rényi-2 entropy power inequalities
(r = 2, n = 2).
Quantity

Prior Best (2015 to 2018)

This Paper

c2 (∞)
(n)
c2 (∞) = inf n c2 (∞)
α∗ (2, ∞)

(2)

≥ 27/32 = 0.84375 [12]
≥ 2/e ≈ 0.73576 [2]
log 2
≈ 1.32470 [7]
≤ log(27/16)

= 27/32 = 0.84375 (exact, Thm. 1.1)
= 2/e ≈ 0.73576 (exact, Cor. 1.2)
log 2
= log(27/16)
≈ 1.32470 (exact, Cor. 1.2)

(2)

∈ [0.84375, 1) [12, 4]
∈ (1, 1.32470] [4, 7]
Local α = 1 test [4, 6]

∈ [0.855, 0.954175) (Thms. 1.3, 1.4)
∈ (1.072587, 1.295] (Thms. 1.3, 1.4)
Sharp κd , κ1 = 8π/27, κd → e/4 (Thm. 1.5)

c2 (1)
α∗ (2, 1)
Gaussian-summand κd

2

Proof of Theorem 1.1: Wishart and Gram Small-Ball Duality

Let r ∈ (1, ∞), r′ = r/(r − 1), n ≥ 2, and w = (w1 , . . . , wn ) ∈ ∆n−1 with wk > 0.

2.1

Self-Contained Derivation of the Ram and Sason Lower Bound

For completeness, we verify that (3) with f0 given by
random
P (4) holds for all independent
◦
vectors X1 , . . . , Xn in Rd with weights wk = Nr (Xk )/ j Nr (X
).
Fix
any
t
∈
∆
and
define
n−1
Pjn
′
′
′
′
exponents pk ∈ (1, r) by 1/pk := tk /r , so 1/pk = 1−tk /r and k=1 1/pk = n−1/r = n−1+1/r.
By the sharp n-fold Young inequality [1, 5],
 Qn
∥f1 ∗ · · · ∗ fn ∥r ≤

k=1 Cpk

d Y
n

Cr

∥fk ∥pk ,

Cq :=

k=1

q 1/(2q)
.
(q ′ )1/(2q′ )

1−tk
By Hölder interpolation ∥fk ∥pk ≤ ∥fk ∥P
∥fk ∥trk = ∥fk ∥trk (since 1/pk = (1 − tk ) + tk /r). Raising
1
′
to the power −2r /d and dividing by j Nr (Xj ) gives

Nr (X1 + · · · + Xn )
Pn
≥
j=1 Nr (Xj )


Cr

2r′ Y
n

Qn

k=1 Cpk

5

k=1

wktk .


Taking logarithms and substituting


tk
tk
r′
log r
′
′
′
2r log Cr =
− log r ,
−2r log Cpk = r 1 − ′ log 1 − ′ + tk log ,
r−1
r
r
tk

Pn
P
P
and using k=1 tk log r′ = log r′ , we obtain log Nr ( Xk )/ Nr (Xk ) P
w) for every
≥ f0 (t; P
◦
d ≥ 1. Maximizing over t ∈ ∆n−1 gives the Ram and Sason lower bound Nr ( Xk )/ Nr (Xk ) ≥
′

(n)

cr (w) in every dimension d ≥ 1. It therefore suffices to prove the matching upper bound

√
(n)
(d)
lim supd→∞ ≤ cr (w) for Xk ∼ Unif Bd (0, wk ) . (We note that Ram and Sason [12] used
rank-one perturbations of diagonal matrices solely to analyze the Hessian eigenproblem of their
lower-bound optimization, whereas Section 2.3 constructs an explicit positive-definite inverse
Gram matrix G−1
∗ directly from the KKT system to establish the matching high-dimensional
upper bound.)

2.2

Hölder Small-Ball Bound and Wishart and Gram Density
(d)

Let ωd := |Bd (0, 1)| = π d/2 /Γ(d/2 + 1). Since Xk
computation gives
(d) 
d/2 
hr Xk = log ωd wk ,

d/2

has density (ωd wk )−1 1Bd (0,√wk ) , direct
n
X

(d) 
2/d
Nr Xk = ωd wk ,

(d) 

Nr Xk

2/d

= ωd ,

k=1
(d)

(d)

(d)

independently of r. Let Sn := X1 + · · · + Xn and let fS (d) be its density. For any radius
n
R > 0, Hölder’s inequality yields
Z

1/r′
1/r′
− d
(d)
fS (d) (x) dx ≤ ωd Rd
∥fS (d) ∥r = ωd Rd
Nr Sn(d) 2r′ .
P ∥Sn ∥2 ≤ R =
n

Bd (0,R)

n

Raising both sides to the power −2r′ /d and dividing by
every R > 0 and every d ≥ 1 the small-ball upper bound

(d)
2/d
k=1 Nr (Xk ) = ωd , we obtain for

Pn

(d) 

Nr Sn
Pn

2

(d)

≤ R P ∥Sn ∥2 ≤ R
(d) 

− 2r′
d

.

(11)

k=1 Nr Xk
(d)

(d)

Now let d ≥ n + 1, stack X1 , . . . , Xn as the columns of the random d × n matrix Y , and
n . The constraint X (d) ∈ B (0, √w ) for all
consider the n × n Gram matrix G := Y T Y ∈ S+
d
k
k
(d) 2
T
T
k is equivalent to Gkk ≤ wk for all k, and ∥Sn ∥2 = 1 G1, where 1 = (1, . . . , 1) ∈ Rn . By
the Stiefel and Wishart polar decomposition [11, Theorem 2.1.14], the pushforward of Lebesgue
measure on Rd×n under Y 7→ G = Y T Y is


n
Y
d−n−1
π dn/2
d−j+1
n(n−1)/4
dY =
(det G) 2 dG,
Γn (d/2) := π
Γ
,
Γn (d/2)
2
j=1

Q
Qn
d/2
n . Dividing by
where dG = 1≤i≤j≤n dGij is Lebesgue measure on S+
k=1 (ωd wk ), the exact
n
probability density of G on Ω(w) := {G ∈ S+ : Gkk ≤ wk ∀k} is
d−n−1

(det G) 2
pd,n (G) = Cd,n Q
,
d/2
n
k=1 wk

Cd,n :=

Γ(d/2 + 1)n
.
Q
π n(n−1)/4 nj=1 Γ (d − j + 1)/2

(12)

By Stirling’s formula, for fixed n, Γ(d/2 + 1)/Γ((d − j + 1)/2) ∼ (d/2)(j+1)/2 , so Cd,n grows
−2r′ /d
polynomially in d, and hence limd→∞ Cd,n
= 1.
6


n
Lemma 2.1 (Asymptotic variational upper bound). For any positive-definite matrix G∗ ∈ S+
satisfying (G∗ )kk ≤ wk for all k ∈ {1, . . . , n} and R∗2 := 1T G∗ 1 > 0,
(d) 

Nr Sn

≤ R∗2
lim sup P
(d) 
n
d→∞
k=1 Nr Xk


det G
Qn ∗
k=1 wk

−r′
.

(13)

n . Then (G )
Proof. Fix any ε ∈ (0, 1/4) and define Gε := (1−ε)G∗ ∈ S+
ε kk ≤ (1−ε)wk < wk for all
T
2
2
k and 1 Gε 1 = (1−ε)R∗ < R∗ . By continuity of the eigenvalues, diagonal entries, quadratic form
n
G 7→ 1T G1, and determinant, there exists δ = δ(ε) > 0 such that the Euclidean ball Uδ (Gε ) ⊂ S+
T
2
n
lies entirely inside {G ∈ Ω(w) : 1 G1 < R∗ } and satisfies both det G ≥ (1 − 2ε) det G∗
and det G ≤ det G∗ on Uδ (Gε ). Writing (det G)(d−n−1)/2 = (det G)d/2 (det G)−(n+1)/2 and
integrating (12) over Uδ (Gε ) gives, for all d ≥ n + 1,

P ∥Sn(d) ∥2 ≤ R∗


n+1
≥ Cd,n Vol Uδ (Gε ) (det G∗ )− 2


(1 − 2ε)n det G∗
Qn
k=1 wk

d/2
.

Substituting into (11) with R = R∗ and letting d → ∞ (with fixed ε > 0) eliminates every factor
−2r′ /d
independent of d as well as Cd,n
→ 1, yielding
(d) 

Nr Sn

lim sup P
≤ R∗2
(d) 
n
d→∞
k=1 Nr Xk


(1 − 2ε)n det G∗
Qn
k=1 wk

−r′
.

Letting ε → 0+ establishes (13).

2.3

Explicit Sherman and Morrison Construction from Ram and Sason KKT

Consider the continuous function f0 (t; w) of (4) on the compact simplex ∆n−1 . Because tk ∈ [0, 1]
and r′ > 1, every term 1 − tk /r′ is bounded away from zero on ∆n−1 , and as tk → 0+ we have
∂f0 /∂tk = − log(tk /wk ) − 2 − log(1 − tk /r′ ) → +∞. Consequently, f0 (·; w) attains its global
maximum at some interior point t∗ = (t∗1 , . . . , t∗n ) ∈ ∆◦n−1 satisfying the first-order KKT condition:
there exists a multiplier µ > 0 such that


t∗k
∗
tk 1 − ′ = µwk
for all k = 1, . . . , n.
(14)
r
Define positive scalars λk := t∗k /µ > 0 (k = 1, . . . , n) and β := (r − 1)µ > 0, and let
λ := (λ1 , . . . , λn )T . Then
S :=

n
X
k=1

n

1X ∗
1
λk =
tk = ,
µ
µ

1 + βS = 1 + (r − 1)µ ·

k=1

1
= r.
µ

Define the symmetric positive-definite inverse Gram matrix

−1
−1
G−1
+ β 11T ≻ 0.
∗ := diag λ1 , . . . , λn
By the Sherman and Morrison formula and the matrix determinant lemma,
G∗ = diag(λ1 , . . . , λn ) −
and

β
(r − 1)µ T
λλT = diag(λ1 , . . . , λn ) −
λλ ≻ 0,
1 + βS
r
Qn

n

1 Y t∗k
det G∗ =
=
.
1 + βS
r
µ
k=1 λk

k=1

We verify the three structural identities for G∗ :
7

(15)


1. Diagonal feasibility: Using 1/r′ = (r − 1)/r and (14),


t∗k
t∗k
µwk
(r − 1)µ 2
1− ′ =
(G∗ )kk = λk −
λk =
= wk
r
µ
r
µ

for all k = 1, . . . , n.

2. Squared radius R∗2 = 1T G∗ 1:
R∗2 = 1T G∗ 1 = S −

S
1
β
S2 =
=
.
1 + βS
1 + βS
rµ

3. Determinant ratio: Substituting µwk = t∗k (1 − t∗k /r′ ) from (14),

n
n 
t∗k −1
det G∗
1 Y t∗k
1Y
Qn
=
1− ′
.
=
r
µwk
r
r
k=1 wk
k=1

k=1

Taking the logarithm of the right-hand side of (13) for this G∗ ,
" 
 ′#


n
X
t∗k
det G∗ −r
2 Q
′
′
log R∗
=
−
log
r
−
log
µ
+
r
log
r
+
r
log
1
−
n
r′
k=1 wk
k=1


n
n
X
t∗k
log r X ∗
′
−
tk log µ + r
log 1 − ′ ,
=
r−1
r
k=1

k=1

P
1
where we used r′ − 1 = r−1
and nk=1 t∗k = 1. Substituting log µ = log(t∗k /wk ) + log(1 − t∗k /r′ )
from (14) in the middle sum gives
" 

 ′#

n
n
X
t∗k
t∗k
det G∗ −r
log r X ∗
′
∗
2 Q
log
)
log
1
−
−
t
+
(r
−
t
log R∗
=
n
k
k
r−1
wk
r′
k=1 wk
k=1

k=1

= f0 (t∗ ; w).
(d)

Applying Lemma 2.1 yields lim supd→∞ Nr (Sn )/
the proof of Theorem 1.1.

(d)
∗
k=1 Nr (Xk ) ≤ exp(f0 (t ; w)), completing

Pn

Remark 2.2 (Global maximality of every interior KKT point). The Sherman and Morrison
construction above uses only the first-order KKT system (14), not global maximality of t∗ .
Consequently, for any interior KKT point t̂ ∈ ∆◦n−1 of f0 (·; w), the lower bound (3) and
Lemma 2.1 give exp(maxt f0 (t; w)) ≤ lim inf ≤ lim sup ≤ exp(f0 (t̂; w)). Thus every interior
KKT point of f0 (·; w) is automatically a global maximizer, even when r > 2 and f0 is not
concave.
Proof of Corollary 1.2. Setting w = weq := (1/n, . . . , 1/n) in Theorem 1.1, symmetry implies that t̂ = weq is an interior KKT point of f0 (·; weq ). By Remark 2.2, maxt f0 (t; weq ) =
(n)
(n)
(n)
(d)
(d)
f0 (weq ; weq ) = log cr . Hence for every d ≥ n + 1, cr ≤ cr (d) ≤ Nr (Sn )/(nNr (X1 )), whose
(n)
(n)
(n)
(n)
right-hand side converges to cr as d → ∞, proving limd→∞ cr (d) = cr (∞) = cr .
′
For part 2, writing x := nr > 1, the function g(x) := (x − 1) log(1 − 1/x) has derivative
(n)
′
g (x) = log(1 − 1/x) + 1/x < 0 for all x > 1. Hence n 7→ cr is strictly decreasing and
(n)
(n)
inf n≥2 cr = limn→∞ cr = e−1 r1/(r−1) = cr .
(d)
(d)
(d)
For part 3, let ρd := Nr (X1 + X2 )/(2Nr (X1 )) for equal-radius balls (w1 = w2 = 1/2).
∗
(d)
(d)
Testing (5) on (X1 , X2 ) gives (2ρd )α (r,d) ≥ 2, so αLi (r) ≥ α∗ (r, d) ≥ log 2/ log(2ρd ) →
(2)
log 2/ log(2cr ) = αLi (r) as d → ∞, proving limd→∞ α∗ (r, d) = α∗ (r, ∞) = αLi (r).

8


(d)

(d)

(d)

(d)

(d)

Table 2: 50-digit quadrature convergence of N2 (X1 + X2 )/(2N2 (X1 )) for X1 , X2 ∼
(2)
Unif(Bd (0, 1)) via the exact spherical-cap convolution integral, approaching c2 = 27/32 =
0.84375.
d

1

2

4

8

16

32

64

Ratio

1.125000

1.087854

1.039279

0.988171

0.943267

0.908648

0.884298

3

Proof of Theorem 1.3: Fixed-Dimension Gap in d = 1

3.1

Symmetric Decreasing Rearrangement and Scale Normalization

Let X, Y be independent real random variables with densities f, g ∈ L1 ∩ Lr (R) (r ∈ (1, ∞)),
and let f ∗ , g ∗ denote their symmetric decreasing rearrangements.
Lemma 3.1 (Rearrangement reduction). For every r ∈ (1, ∞) and nonnegative f, g ∈ L1 ∩Lr (R),
∥f ∗ g∥r ≤ ∥f ∗ ∗ g ∗ ∥r , with ∥f ∗ ∥1 = ∥f ∥1 , ∥f ∗ ∥r = ∥f ∥r , and similarly for g ∗ .
Proof. By equimeasurability of rearrangement, Lq norms are preserved for all q ≥ 1. For any
′
nonnegative h ∈ Lr (R) with ∥h∥r′ = 1, Riesz’s three-function rearrangement inequality [9,
Theorem 3.7] (applied with g̃(y) = g(−y), noting g̃ ∗ = g ∗ ) gives
Z
ZZ
(f ∗ g)(z) h(z) dz =
f (x) g(y) h(x + y) dx dy
2
R
Z ZR
≤
f ∗ (x) g ∗ (y) h∗ (x + y) dx dy ≤ ∥f ∗ ∗ g ∗ ∥r ∥h∗ ∥r′ = ∥f ∗ ∗ g ∗ ∥r .
R2

Taking h = (f ∗ g)r−1 /∥f ∗ g∥r−1
yields ∥f ∗ g∥r ≤ ∥f ∗ ∗ g ∗ ∥r .
r
For Theorem 1.3(a) (r = 2), Lemma 3.1 allows us to assume without loss of generality that
f = f ∗ , g = g ∗ are even and non-increasing on [0, ∞). Swapping X and Y if necessary and
rescaling both random variables by ∥f ∥22 , we normalize
∥f ∥1 = ∥g∥1 = 1,

∥f ∥22 = 1,

∥g∥22 = s ≥ 1.

Define the unit-normalized profile g̃(x) := s−1 g(s−1 x), so that g̃ = g̃ ∗ , ∥g̃∥1 = ∥g̃∥22 = 1, and
g(x) = sg̃(sx). In these coordinates, N2 (X) = 1, N2 (Y ) = s−2 , and N2 (X + Y ) = ∥f ∗ g∥−4
2 .
Thus (8) is equivalent to proving ∥f ∗ g∥22 ≤ Rmult (s; c) := (c(1 + s−2 ))−1/2 with c = 171/200,
and (9) is equivalent to proving ∥f ∗ g∥22 ≤ Rpow (s; α) := (1 + s−2α )−1/(2α) with α = 259/200.

3.2

Quantitative Hölder-Deficit Stability Lemma

For p ∈ (1, 2) and x ≥ 0, define the pointwise Hölder-deficit function
Φp (x) := (2 − p)x + (p − 1)x2 − xp .
Lemma 3.2 (Quantitative Hölder stability). Let p ∈ (1, 2) and τ ∈ (0, 1). Define
Cin (p, τ ) :=

(1 − τ )2
> 0,
Φp (τ )

mη (p, τ ) := (2 − p) + (p − 1)τ − τ p−1 > 0.

For every
probability
h ≥ 0 on
R
R density
R R 2with ∥h∥1 = ∥h∥2 =p 1, set A := {x ∈ R : h(x) ≥ τ },
2 :=
2 , δ 2 :=
η := Ac h, δin
(h
−
1)
out
A
Ac h , and ε := 1 − ∥h∥p . Then
Z
2
2
ε=
Φp (h(x)) dx ≥ Cin (p, τ )−1 δin
+ mη (p, τ ) η,
δout
≤ τ η.
(16)
R

9


R
Proof. Since ∥h∥1 = ∥h∥22 = 1, integrating Φp (h) yields Φp (h) = (2 − p) + (p − 1) − ∥h∥pp = ε.
p−3 > 0 for all y > 0. By Taylor’s
Observe that Φp (1) = Φ′p (1) = 0 and Φ′′′
p (y) = p(p − 1)(2 − p)y
theorem with integral remainder around 1, for every x > 0,
Z 1

Φp (x)
(1 − θ) Φ′′p 1 + θ(x − 1) dθ.
Qp (x) :=
=
2
(x − 1)
0
Since Φ′′p is strictly increasing on (0, ∞), θ(x − 1) is increasing in x for every θ ∈ (0, 1),
and 1 − θ > 0, the quotient Qp (x) is strictly increasing on (0, ∞). Hence for all x ≥ τ ,
Φp (x) ≥ Qp (τ )(x − 1)2 = Cin (p, τ )−1 (x − 1)2 .
On the complement x ∈ (0, τ ], set ψp (x) := Φp (x)/x = (2 − p) + (p − 1)x − xp−1 . Then
ψp′ (x) = (p − 1)(1 − xp−2 ) < 0 for all x ∈ (0, 1) since p − 2 < 0. Thus ψp is strictly decreasing
on (0, 1), giving Φp (x) ≥ ψp (τ )x = mη (p, τ )x on [0, τ ]. Integrating both bounds over
R A and
2
ARc establishes the first inequality in (16). Finally, 0 ≤ h < τ on Ac implies δout
= Ac h2 ≤
τ Ac h = τ η.

3.3

Level-Set Decomposition and Antiderivative Dirichlet and Poincaré
Lemma

Let h = h∗ be even and non-increasing on [0, ∞) with ∥h∥1 = ∥h∥2 = 1, and let A = {h ≥ τ }.
Since ess sup h ≥ ∥h∥22 /∥h∥1 = 1 > τ , the set A has
v := |A| > 0, and up
R positive measure
2 + δ2 =
2 . Expanding the square gives
to null sets A = [−v/2, v/2]. Set δ 2 := δin
(h
−
1
)
A
out
R
δ 2 = 1 − 2(1 − η) + v, whence the exact level-set identities
Z
1−η
η − δ2
1
2
h=
,
ζ := γ − 1 =
.
(17)
v = 1 + δ − 2η,
γ :=
v A
v
v
R
Decompose h = γ1A + ξ with ξ = h0 + hout , where h0 := (h − γ)1A satisfies A h0 = 0 and
hout := h1Ac ≥ 0 satisfies ∥hout ∥1 = η. By orthogonality of h0 to constants on A,
√
2
∥ξ∥22 = δ 2 − ζ 2 v,
∥ξ∥1 ≤ v ∥h0 ∥2 + η.
∥h0 ∥22 = δin
− ζ 2 v,
(18)
Lemma 3.3 (Antiderivative Dirichlet and Poincaré lemma). Let a, b > 0, u := 1[−a,a] , and let
Rb
h ∈ L2 ([−b, b]) be an even function with −b h = 0, extended by zero outside [−b, b].
√

1. If a ≥ b, then ∥u ∗ h∥2 ≤

2b
π ∥h∥2 .


2. If a < b, then always ∥u ∗ h∥2 ≤ min 2b
,
2a
∥h∥2 , and if additionally a ≥ b/2, then
π
 2

2b
16(b − a)2
2
∥u ∗ h∥2 ≤
+
∥h∥22 .
(19)
π2
π2
Rx
Proof. Define H(x) := −b h(t) dt for x ∈ [−b, b] and H(x) := 0 for |x| > b. Since h is even and
Rb
−b h = 0, we have H(−b) = H(0) = H(b) = 0, H is odd, and (u ∗ h)(x) = H(x + a) − H(x − a)
Rb
2 Rb
for all x ∈ R. Applying the sharp 1D Dirichlet Poincaré inequality 0 H 2 ≤ πb 2 0 (H ′ )2 on both
2
[−b, 0] and [0, b] gives ∥H∥22 ≤ πb 2 ∥h∥22 .
When a ≥ b, the supports [−a − b, −a + b] and [a − b, a + b] of H(· + a) and H(· − a) intersect
2
in at most one point, so ∥u ∗ h∥22 = 2∥H∥22 ≤ 2b
∥h∥22 .
π2
When a < b, the triangle inequality gives ∥u ∗ h∥2 ≤ 2∥H∥2 ≤ 2b
π ∥h∥2 , while Young’s
inequality gives ∥u ∗ h∥2 ≤ ∥u∥1 ∥h∥2 = 2a∥h∥2 . If b/2 ≤ a < b, the overlap of the two supports
is [a − b, b − a], on which x + a ∈ [2a − b, b] ⊂ [0, b] and x − a ∈ [−b, b − 2a] ⊂ [−b, 0]. By the
AM-GM inequality 2|H(x + a)H(x − a)| ≤ H(x + a)2 + H(x − a)2 and oddness of H,
Z b−a
Z b
2
2
2
∥u ∗ h∥2 = 2∥H∥2 − 2
H(x + a)H(x − a) dx ≤ 2∥H∥2 + 2
H(y)2 dy.
a−b

2a−b

10


On the interval [2a − b, b] of length L := 2(b − a) we have H(b) = 0. By the sharp single-endpoint
RL
2 RL
Dirichlet and Neumann Poincaré inequality 0 F 2 ≤ 4L
(F ′ )2 and evenness of h,
π2 0
Z b
Z
4L2 b
8L2 1
16(b − a)2
2
2
H(y) dy ≤ 2 · 2
h(y)2 dy ≤ 2 · ∥h∥22 =
∥h∥22 ,
2
π
π
2
π
2a−b
2a−b
yielding (19).
In terms of the full interval widths V = 2b ≥ v = 2a > 0, define the Poincaré dispatch factor
!

r
2
2

4(V
−
v)
V
V


+
, if v ≥ V /2,
,
min
π
2π 2
π2
(20)
Λ(V, v) :=



V


min
, v ,
if v < V /2.
π
2
Then Lemma 3.3 yields ∥u1 ∗ h2,0 ∥2 ≤ √v2π
∥h2,0 ∥2 and ∥u2 ∗ h1,0 ∥2 ≤ Λ(v1 , v2 )∥h1,0 ∥2 whenever
v1 ≥ v2 , and symmetrically with indices 1 and 2 interchanged whenever v2 ≥ v1 .

3.4

Explicit Certified Upper-Bound Functional and Tail Regimes

Apply the level-set decomposition (17) to f (width v1 , parameters η1 , δ1 , γ1 , ζ1 , perturbation
ξ1 = h1,0 + h1,out ) and to g̃ (width ṽ2 , parameters η2 , δ2 , γ2 , ζ2 , perturbation ξ˜2 = h̃2,0 + h̃2,out ).
Rescaling g̃ back to g(x) = sg̃(sx) gives g = (γ2 s)u2 + ξ2 with u2 = 1[−v2 /2,v2 /2] , v2 := ṽ2 /s,
√
√
∥h2,0 ∥2 = s∥h̃2,0 ∥2 , ∥ξ2 ∥2 = s∥ξ˜2 ∥2 , ∥ξ2 ∥1 = ∥ξ˜2 ∥1 , and ∥h2,out ∥1 = η2 . Writing f ∗ g =
A + B + C with
A := γ1 (γ2 s)(u1 ∗ u2 ),

B := γ1 (u1 ∗ ξ2 ) + (γ2 s)(ξ1 ∗ u2 ),

C := ξ1 ∗ ξ2 ,

we expand
∥f ∗ g∥22 = ∥A∥22 + 2⟨A, B⟩ + ∥B∥22 + 2⟨A, C⟩ + 2⟨B, C⟩ + ∥C∥22 .
Since u1 , u2 , ξ1 , ξ2 are all even real functions, their Fourier transforms are real, so Plancherel’s
theorem yields the exact cross-term identity
⟨u1 ∗ u2 , ξ1 ∗ ξ2 ⟩ = ⟨u1 ∗ ξ2 , ξ1 ∗ u2 ⟩ ≤ ∥u1 ∗ ξ2 ∥2 ∥ξ1 ∗ u2 ∥2 .
Proposition 3.4 (Explicit upper-bound functional). Set V := max(v1 , v2 ) and v := min(v1 , v2 ),
and define W2 := u1 ∗ u1 ∗ u2 and W1 := u2 ∗ u2 ∗ u1 . For v1 ≥ v2 (V = v1 , v = v2 ), define:
v 5/2
v2
v2
Osc2 := √ ,
S2 := V v − ,
S1 := ,
2
2
6 5
 5

V


1 − z 3 (20 − 30z − 6z 2 + 20z 3 ) , if 21 ≤ Vv ≤ 1, z := 1 − Vv ,

180
Osc21 :=
5


 v (9V − 10v) ,
if 0 < Vv ≤ 12 ,
90V
√
√
v
M12 := √ ∥h2,0 ∥2 + V η2 ,
M21 := Λ(V, v)∥h1,0 ∥2 + v η1 ,
2π
and for v2 ≥ v1 (V = v2 , v = v1 ), define (Osc1 , S1 , Osc2 , S2 , M21 , M12 ) by swapping indices 1
and 2 in the formulas above. Set
3V − v
T0 := (1 − η1 )2 (1 − η2 )2
,
3V 2
h

i
T 1 := 2γ1 (γ2 s) γ1 Osc2 ∥h2,0 ∥2 + S2 η2 + (γ2 s) Osc1 ∥h1,0 ∥2 + S1 η1 ,
2

B := γ1 M12 + (γ2 s)M21 ,
T 2 := B + 2γ1 (γ2 s)M12 M21 ,
2 p
C := 3/4 ∥ξ1 ∥1 ∥ξ1 ∥2 ∥ξ2 ∥1 ∥ξ2 ∥2 .
3
11


2

Then ∥f ∗ g∥22 ≤ B := T0 + T 1 + T 2 + 2B C + C .
Proof. Direct integration of the trapezoidal convolution u1 ∗ u2 gives ∥u1 ∗ u2 ∥22 = v 2 (3V − v)/3,
so ∥A∥22 = γ12 (γ2 s)2 v 2 (3V − v)/3 = T0 . For 2⟨A, B⟩ = 2γ1 (γ2 s)[γ1 ⟨W2 , ξ2 ⟩ + (γ2 s)⟨W1 , ξ1 ⟩],
each Wi is symmetric decreasing on R (as a convolution of symmetric log-concave indicators),
hi,0 has zero mean on [−vi /2, vi /2], and hi,out ≥ 0 is supported on {|x| ≥ vi /2}, so ⟨Wi , ξi ⟩ ≤
∥Wi − W̄i ∥L2 ([−vi /2,vi /2]) ∥hi,0 ∥2 + Wi (vi /2)ηi . In the case v1 ≥ v2 , direct piecewise-polynomial
integration gives W2 (x) = V v −
v 2 /4 − x2 on [−v/2, v/2] (hence Osc22 = v 5 /180 and W2 (v/2) =
R
v
V v − v 2 /2 = S2 ), W1 (V /2) = 0 (v − z) dz = v 2 /2 = S1 , and the stated two-branch formula for
Osc21 ; thus 2⟨A, B⟩ ≤ T 1 .
√
For the outer-mass convolutions, Young’s inequality ∥ui ∗ hj,out ∥2 ≤ ∥ui ∥2 ∥hj,out ∥1 = vi ηj
combined with Lemma 3.3 and the triangle inequality gives ∥u1 ∗ξ2 ∥2 ≤ M12 and ∥ξ1 ∗u2 ∥2 ≤ M21 .
Hence ∥B∥2 ≤ B and, by the Plancherel cross-term identity, ∥B∥22 + 2⟨A, C⟩ ≤ T 2 . For ∥C∥2 =
2 = 2/33/4 ) and Hölder
∥ξ1 ∗ ξ2 ∥2 , the sharp Beckner and Young inequality with p = q = 4/3 (C4/3
1/2

1/2

interpolation ∥ξi ∥4/3 ≤ ∥ξi ∥1 ∥ξi ∥2

2

give ∥C∥2 ≤ C. Finally 2⟨B, C⟩ + ∥C∥22 ≤ 2B C + C .

Elimination of interval wrapping in T0 and γi . For ∆ ≥ 0 and η ∈ [0, min(1, (1 + ∆)/2)),
define Q(η, ∆) := (1 − η)2 /(1 + ∆ − 2η) and R(η, ∆) := (1 − η)/(1 + ∆ − 2η). Both are strictly
decreasing in ∆, and
∂Q
2(1 − η)(η − ∆)
=
,
∂η
(1 + ∆ − 2η)2

∂R
1−∆
=
.
∂η
(1 + ∆ − 2η)2

Thus for fixed ∆, Q(·, ∆) is unimodal with a unique minimum at η = ∆ (so its maximum on
[ηL , ηR ] is attained at an endpoint), while R(·, ∆) is monotone on [ηL , ηR ] (so both its maximum
and minimum are attained at endpoints). Using


(1 − η2 )2 Q(η1 , δ 2 ) − v2 R(η1 , δ 2 )2 ,
v 1 ≥ v2 ,
1
1
3
T0 =

2v
s
(1 − η1 )2 sQ(η2 , δ 2 ) − 1 R(η2 , δ 2 )2 , v2 ≥ v1 ,
2
2
3
and γi = R(ηi , δi2 ) eliminates first-order interval wrapping in ηi .
Tail regimes (s ≥ 3/2 for (8) and s ≥ 2 for (9)). For any t ∈ (0, 1), setting p = 2/(2 − t)
and q = 2/(1 + t) in the sharp Young and Hölder bound gives ∥f ∗ g∥42 ≤ Cp4 Cq4 s2(1−t) . With
w1 := s2 /(1 + s2 ) ∈ [1/2, 1), this reads
N2 (X + Y )
wt (1 − w1 )1−t
.
≥ FRS (t; w1 ) := 1
N2 (X) + N2 (Y )
Cp4 Cq4
At any interior critical point t∗ (w1 ) ∈ (0, 1), the KKT equation is ϕ2 (t∗ ) = w1 /(1 − w1 ), where
t(2−t)
1
1
ϕ2 (t) := (1−t)(1+t)
. Direct differentiation gives (log ϕ2 )′ (t) = t(1+t)
+ (1−t)(2−t)
> 0 on (0, 1), so
ϕ2 is strictly increasing from 0 to +∞ with ϕ2 (1/2) = 1. Hence t∗ (w1 ) is the unique, C ∞ -smooth
global maximizer of FRS (·; w1 ), and w1 ∈ (1/2, 1) implies t∗ (w1 ) > 1/2. On (1/2, 1) we have
w1
t∗
∗
2 − t∗ < 1 + t∗ , so 1−w
< 1−t
∗ and hence t (w1 ) > w1 . By the envelope theorem,
1
 t∗ (w1 ) − w1
d
log FRS t∗ (w1 ); w1 =
>0
dw1
w1 (1 − w1 )

for all w1 ∈ (1/2, 1).

Hence s 7→ FRS (t∗ (w1 (s)); w1 (s)) is strictly increasing on [1, ∞). At s = 3/2 (w1 = 9/13),
choosing t = 3/4 gives FRS (3/4; 9/13) ≈ 0.87271 > 171/200, proving (8) for all s ≥ 3/2.
For the power inequality (9) at α = 259/200 and s ≥ 2, let ϵ := 1 − w1 = (1 + s2 )−1 ∈ (0, 1/5]
and choose t = 1 − ϵ/2 (so 1/p = 1/2 + ϵ/4 and 1/q = 1 − ϵ/4). The logarithmic margin
12


Ψα (ϵ) := α log FRS (1 − ϵ/2; 1 − ϵ) − log((1 − ϵ)α + ϵα ) undergoes an exact cancellation of log ϵ
and α log(1 − ϵ):


ϵ
ϵ 
ϵ
Ψα (ϵ) = α − log(1 − ϵ) + ϵ log 2 + 2 1 −
log 1 −
2
4
4

1 ϵ  1 ϵ 
 ϵ α 
 1 ϵ   1 ϵ 
+2
− log 1 +
.
+
log
+
−2
−
log
−
2 4
2 4
2 4
2 4
1−ϵ
Using − log(1 − ϵ) ≥ ϵ, (1 − x) log(1 − x) ≥ −x, log(1 + y) ≤ y, and the geometric series majorant
for y = ϵ/2 ∈ (0, 1/10],
1 y  1 y 
1 y  1 y 
2
+
log
+
−2
−
log
−
2 2
2 2
2 2
2 2
∞
X
y 2m+1
ϵ3
= 2(1 − log 2)y − 2
≥ (1 − log 2)ϵ −
,
2m(2m + 1)
24(1 − ϵ2 /4)
m=1

the log 2 terms cancel identically and yield, for all ϵ ∈ (0, 1/200],
α
αϵ2
ϵα−1
Ψα (ϵ)
≥ −
−
.
ϵ
2
24(1 − ϵ2 /4) (1 − ϵ)α
Because α > 1, both subtracted terms are strictly increasing in ϵ ∈ (0, 1), so the right-hand side
is strictly decreasing in ϵ; evaluating at ϵ0 = 1/200 gives > 0.436 > 0, proving Ψα (ϵ) > 0 for
all ϵ ∈ (0, 1/200]. On the compact intermediate tail ϵ ∈ [1/200, 1/5], adaptive 1D FLINT-Arb
interval arithmetic certifies Ψα (ϵ) > 0 globally. This proves (9) for all s ≥ 2.
Compact regimes (s ∈ [1, 3/2] and s ∈ [1, 2]) via zero-float FLINT-Arb certification.
Suppose toward a contradiction that ∥f ∗g∥22 ≥ Rtgt (s) for some s in the compact regime. Partition
the compact s-range into adaptive rational strips [sL , sR ] and fix a rational exponent t ∈ [1/2, 1)
on each strip, with p = 2/(2 − t) and q = 2/(1 + t). Since both Rmult (·; c) and Rpow (·; α)
are strictly increasing in s, we have Rtgt (s) ≥ Rtgt (sL ) on [sL , sR ]. By Young and Hölder,
∥f ∥2p ∥g̃∥2q ≥ ρ(s) := Rtgt (s)/(Cp2 Cq2 s1−t ), where ρ(s) is enclosed on [sL , sR ] via the direct interval
√ √
expressions (Cp2 Cq2 c s2−2t + s−2t )−1 (multiplicative) and (Cp2 Cq2 (s2α(1−t) + s−2αt )1/(2α) )−1
(power). If the interval enclosure satisfies ρ([sL , sR ]) > 1, the strip is impossible. Otherwise let
ρmin ∈ (0, 1] be a rigorous lower bound on ρ([sL , sR ]). Then there exists θ ∈ [0, 1] such that
θp/2
(1−θ)q/2
∥f ∥2p ≥ ρθmin and ∥g̃∥2q ≥ ρ1−θ
. By
min , giving ε1 ≤ ε̄1 (θ) := 1 − ρmin and ε2 ≤ ε̄2 (θ) := 1 − ρmin
4
Lemma 3.2 with τ = 1/4, there exist (σ1 , σ2 , ρ1 , ρ2 ) ∈ [0, 1] such that


σi ε̄i
τ
2
2
2
δi,in
≤ min δi2 , Ci ε̄i (1 − σi ) .
ηi =
,
δi = ρi ε̄i Ci (1 − σi ) +
σi ,
mi
mi
On each five-dimensional sub-box of [0, 1]5 , using the exact lower and upper bounds ε̄i ≤
ε̄i (θ) ≤ ε̄i across [θL , θR ] so that ηi ∈ [σi,L ε̄i /mi , σi,R ε̄i /mi ] and δi2 ∈ [ρ2i,L ε̄i Bi,lo , ρ2i,R ε̄i Bi,hi ],
all quantities in (17) and (18) are enclosed in 35-digit FLINT-Arb arithmetic, with v2 =
√
√
ṽ2 /s ∈ [ṽ2 /sR , ṽ2 /sL ], ∥h2,0 ∥2 ≤ sR ∥h̃2,0 ∥2 , ∥ξ2 ∥2 ≤ sR ∥ξ˜2 ∥2 , every positive factor of s in
T0 (specifically sQ(η2 , δ22 )), T 1 , B, and T 2 bounded by sR , and the subtracted −s2 v1 in T0
(when v2 ≥ v1 ) bounded via s2L v1 . On boxes straddling the breakpoint v/V = 1/2, Osc21 takes
the maximum over both branches and Λ uses the globally valid bound min(V /π, v) whenever
v < V /2. Boxes violating v1 > 1/4, ṽ2 > 1/4, η1 < 1/2, or η2 < 1/2 are never pruned and are
forced to subdivide; boxes with ∥hi,0 ∥22 < 0 or ∥ξi ∥22 < 0 are infeasible and pruned; otherwise
both order branches v1 ≥ v2 and v2 ≥ v1 (whenever their interval intersections are nonempty)
are evaluated via Proposition 3.4, taking the maximum B, and a box is certified if B < Rtgt (sL ).
13


Because forced-subdivide boxes are never discarded, termination of the branch-and-bound tree
with every leaf either certified or proved infeasible guarantees exhaustive coverage of [0, 1]5 .
Our zero-float FLINT-Arb certifier (verify/verify zero float.py, AST gate (0, 0, 0))
certifies (8) on s ∈ [1, 3/2] at c = 171/200 in 56 strips and 78,461 leaves, and (9) on s ∈ [1, 2] at
α = 259/200 in 71 strips and 76,251 leaves. This contradiction proves Theorem 1.3(a).

3.5

Proof of Theorem 1.3(b): Universal Strict Gap for Every r ∈ (1, ∞)

We first record a self-contained lemma giving strict monotonicity and unique maximality of the
exponent quotient in Li [7].
Lemma 3.5 (Strict monotonicity of Li’s quotient). Fix r ∈ (1, ∞) with r′ = r/(r − 1) > 1. For
λ ∈ (0, 1), define the binary entropy H(λ) := −λ log λ − (1 − λ) log(1 − λ) and


 


1
1
λ
λ
′
A(λ) := r
1 − ′ log 1 − ′ − 1 − ′ log 1 − ′
r
r
r
r


1−λ
1−λ
− 1−
log 1 −
.
r′
r′
Then the ratio A(λ)/H(λ) is strictly increasing on (0, 1/2], symmetric about 1/2, tends to 0 as
λ → 0+ , and attains its unique global maximum on (0, 1) at λ = 1/2, with


A(1/2) −1
1−
= αLi (r).
H(1/2)
Proof. Symmetry about 1/2, A(0) = H(0) = 0, and A′ (1/2) = H ′ (1/2) = 0 are immediate. On
(0, 1/2) we have
A′ (λ) = log
and
A′′ (λ) =

r′ − λ
> 0,
r′ − 1 + λ

1 − 2r′
< 0,
(r′ − λ)(r′ − 1 + λ)

H ′ (λ) = log

1−λ
> 0,
λ

H ′′ (λ) = −

1
< 0.
λ(1 − λ)

Therefore


λ(1 − λ)
r′ (r′ − 1) −1
A′′ (λ)
′
′
= (2r − 1) ′
= (2r − 1) 1 +
.
H ′′ (λ)
(r − λ)(r′ − 1 + λ)
λ(1 − λ)
Because r′ (r′ − 1) > 0 and λ(1 − λ) is strictly increasing on (0, 1/2], the ratio A′′ /H ′′ is strictly
increasing on (0, 1/2]. For any λ ∈ (0, 1/2), since −H ′′ > 0 and A′′ (y)/H ′′ (y) > A′′ (λ)/H ′′ (λ)
for all y ∈ (λ, 1/2),
R 1/2
′′
A′ (λ)
A′′ (λ)
λ (−A (y)) dy
=
>
,
R
1/2
H ′ (λ)
H ′′ (λ)
(−H ′′ (y)) dy
λ

Since H ′ > 0 and H ′′ < 0, this rearranges to (A′ /H ′ )′ (λ) = (A′′ H ′ − A′ H ′′ )/(H ′ )2 > 0, so A′ /H ′
is strictly increasing on (0, 1/2). Repeating the same integral comparison on (0, λ) using A(0) =
H(0) = 0 and H ′ > 0 gives A(λ)/H(λ) < A′ (λ)/H ′ (λ), so (A/H)′ (λ) = (A′ H − AH ′ )/H 2 > 0
strictly on (0, 1/2). By L’Hôpital’s rule,
A(λ)
A′ (λ)
= lim
= 0.
λ→0+ H(λ)
λ→0+ H ′ (λ)
lim

(2)

Direct evaluation at λ = 1/2 yields H(1/2)−A(1/2) = log(2cr ), hence (1−A(1/2)/H(1/2))−1 =
(2)
log 2/ log(2cr ) = αLi (r).
14


(2)

Proof of Theorem 1.3(b). Fix r ∈ (1, ∞) and suppose first toward a contradiction that cr (1) =
(2)
cr . By Lemma 3.1 and scaling, there exist symmetric decreasing probability densities (fk , gk )
on R with ∥fk ∥1 = ∥gk ∥1 = 1, ∥fk ∥r = 1 (so Nr (Xk ) = 1), and Nr (Yk ) = θk ∈ (0, 1] (so
−(r−1)/(2r)
(k)
(2)
∥gk ∥r = θk
and w1 = 1/(1 + θk ) ∈ [1/2, 1)) such that Nr (Xk + Yk )/(1 + θk ) → cr .
Step 1 (Scale localization θk → 1). For n = 2 and any r ∈ (1, ∞), the Ram and Sason KKT
t(r′ −t)
condition (14) at w = (w1 , 1 − w1 ) reads ϕr (t∗ ) = w1 /(1 − w1 ), where ϕr (t) := (1−t)(r
′ −1+t) .
Differentiating log ϕr (t) gives
 


1
r′ − 1
1
1
1
r′ − 1
+
=
(log ϕr )′ (t) =
− ′
− ′
+
>0
t
r −1+t
1−t r −t
t(r′ − 1 + t) (1 − t)(r′ − t)
for all t ∈ (0, 1) (since r′ > 1). Thus ϕr is strictly increasing from 0 to +∞ with ϕr (1/2) = 1,
so t∗ (w1 ) is the unique, C ∞ -smooth global maximizer of f0 (·; w), and w1 ∈ (1/2, 1) forces
t∗ (w1 ) > 1/2. Then (r′ − 1 + t∗ ) − (r′ − t∗ ) = 2t∗ − 1 > 0, so w1 /(1 − w1 ) < t∗ /(1 − t∗ ) and
hence t∗ (w1 ) > w1 . By the envelope theorem, dwd 1 f0 (t∗ (w1 ); w1 ) = (t∗ − w1 )/(w1 (1 − w1 )) >
(2)

0 on (1/2, 1), so w1 7→ cr (w1 , 1 − w1 ) attains its unique minimum at w1 = 1/2. Since
(2)
(k)
(k)
(k)
Nr (Xk + Yk )/(1 + θk ) ≥ cr (w1 , 1 − w1 ), we must have w1 → 1/2, hence θk → 1 and
∥gk ∥r → 1.
Step 2 (Strong L1 convergence to u := 1[−1/2,1/2] ). Set p := 2r/(r + 1) ∈ (1, r), so 1/p + 1/p =
1 + 1/r and 1/p = 1/2 + 1/(2r). By the sharp Young inequality and Hölder interpolation,
∥fk ∗ gk ∥r ≤
′

Cp2
Cp2
∥fk ∥p ∥gk ∥p ≤
∥fk ∥r1/2 ∥gk ∥r1/2 .
Cr
Cr

(2)

Because (Cp2 /Cr )−2r = 2cr , our assumption forces ∥fk ∥p → 1 and ∥g̃k ∥p → 1, where g̃k (x) :=
−1/2

−1
s−1
k gk (sk x) is normalized to ∥g̃k ∥1 = ∥g̃k ∥r = 1 with sk = θk

Φr,p (x) :=

r−p
p−1 r
x+
x − xp
r−1
r−1

→ 1. Define

(x ≥ 0).

By weighted Young’s inequality, Φr,p (x) > 0 for all x ∈ (0, ∞) \ {1}, with Φr,p (x)/x →
(r
x → 0+ and Φr,p (x)/xr → (p − 1)/(r − 1) > 0 as x → ∞. Since
R − p)/(r − 1) > 0 as
p
R Φr,p (fk ) = 1 − ∥fk ∥p → 0, for every δ ∈ (0, 1/2) the set Ak (δ) := {x : |fk (x) − 1| < δ} satisfies
Z

1 − o(1)
1
fk (x) + fk (x)r dx → 0,
≤ |Ak (δ)| ≤
.
1+δ
1−δ
R\Ak (δ)
Because fk is symmetric decreasing, ARk (δ) = [−bk , −ak ] ∪ [ak , bk ] up to null sets, where fk ≥ 1 + δ
on [−ak , ak ]. Thus 2ak (1 + δ) ≤ Ak (δ)c fk → 0, so ak → 0 and 2bk = |Ak (δ)| + 2ak ∈
1
+
[ 1−o(1)
1+δ , 1−δ + o(1)]. Sending k → ∞ and then δ → 0 yields ∥fk − u∥1 → 0, and identically
∥g̃k − u∥1 → 0, hence ∥gk − u∥1 → 0 since sk → 1.
Step 3 (Contradiction via the uniform convolution ratio). By Young’s inequality,

∥fk ∗ gk − u ∗ u∥r ≤ ∥fk − u∥1 ∥gk ∥r + ∥u∥r ∥gk − u∥1 → 0,
1/r
R1
so ∥fk ∗ gk ∥r → ∥u ∗ u∥r = 2 0 (1 − x)r dx
= (2/(r + 1))1/r . Therefore
c(2)
r =

Nr (Xk + Yk )
1
lim
=
k→∞
1 + θk
2


r+1
2
(2)

On the other hand, substituting 2r′ = 2r/(r − 1) gives cr
simplifies identically to
 2
1
1 r+1 r−1
r r−1
2
2
=
.
(2)
1 + 1/r
cr
15

 2

r−1

.
r

= r− r−1

r+1
2

 r+1

r−1

, so the ratio


1/(r−1)

Taking logarithms and multiplying by r − 1 > 0, strict inequality r1+1/r > 1 is equivalent to
(r − 1) log(1 + 1/r) < log r, which holds for every r ∈ (1, ∞) by the elementary chain


1
r−1
1
(r − 1) log 1 +
<
= 1 − < log r.
r
r
r
(2)

(2)

This contradiction proves cr (1) > cr .
Now suppose toward a contradiction that α∗ (r, 1) = αLi (r). Then there exist αk ↑ αLi (r)
and independent random variables (Xk , Yk ) on R with Nr (Xk + Yk )αk < Nr (Xk )αk + Nr (Yk )αk .
Set λk := Nr (Xk )αk /(Nr (Xk )αk + Nr (Yk )αk ) ∈ (0, 1); by swapping Xk and Yk if needed, assume
λk ∈ (0, 1/2]. Applying Lemma 3.1 and a common rescaling so that Nr (Xk ) = 1, we obtain
symmetric decreasing probability densities (fk , gk ) with ∥fk ∥1 = ∥gk ∥1 = 1, ∥fk ∥r = 1, and
1

λk
∥gk ∥r = ( 1−λ
) 2αk r′ (so Nr (Yk )αk = (1 − λk )/λk and Nr (Xk )αk + Nr (Yk )αk = λ−1
k ). Substituting
k
−1
α
k
into Nr (Xk + Yk ) < λk yields directly (compare Li [7, Eq. (6)])


1
 1
H(λk )
2αk r ′
λk
1−λk 2αk r′
1−λk
λk
k
.
= exp −
∥fk ∥λr k ∥gk ∥1−λ
∥fk ∗ gk ∥r > λk
= λk (1 − λk )
∥fk ∥r ∥gk ∥r
r
2αk r′

On the other hand, setting 1/p′1,k := λk /r′ and 1/p′2,k := (1 − λk )/r′ , the sharp Young and
Hölder inequality yields


Cp1,k Cp2,k
H(λk ) − A(λk )
k
∥fk ∗ gk ∥r ≤
∥fk ∥p1,k ∥gk ∥p2,k ≤ exp −
∥fk ∥λr k ∥gk ∥1−λ
.
r
Cr
2r′
Comparing the two bounds forces
1
1
A(1/2)
A(λk )
<
−→
=1−
,
H(λk )
αk
αLi (r)
H(1/2)

k)
k gives
∥fk ∥λr k ∥gk ∥1−λ
and dividing the two bounds by exp − H(λk )−A(λ
′
r
2r


∥fk ∥p1,k ∥gk ∥p2,k
A(λk )
1
H(λk )
1≥
1−
−
.
·
≥ exp
k
2r′
H(λk ) αk
∥fk ∥λr k ∥gk ∥1−λ
r
1−

By Lemma 3.5, A(λ)/H(λ) is strictly increasing on (0, 1/2] with limit 0 at 0, so we must
have λk → 1/2. Consequently p1,k , p2,k → 2r/(r + 1) ∈ (1, r), ∥gk ∥r → 1, and the right-hand
side above tends to 1, forcing both Hölder ratios (each ≤ 1) to satisfy ∥fk ∥p1,k → 1 and
′
k → 1. Rescaling g̃ (x) := s−1 g (s−1 x) with s := ∥g ∥r = ( λk )1/(2αk ) → 1
∥gk ∥p2,k /∥gk ∥1−λ
k
k k
k
k r
r
k
1−λk
k → 1.
normalizes ∥g̃k ∥1 = ∥g̃k ∥r = 1 while preserving the Hölder ratio ∥g̃k ∥p2,k = ∥gk ∥p2,k /∥gk ∥1−λ
r
Fix a compact interval [p− , p+ ] ⊂ (1, r) containing 2r/(r + 1) in its interior; for all large k,
p1,k , p2,k ∈ [p− , p+ ]. For every δ ∈ (0, 1/2), (x, p) 7→ Φr,p (x)/(x + xr ) is jointly continuous
and strictly positive on (R≥0 \ (1 − δ, 1 + δ)) × [p− , p+ ] with strictly positive uniform limits
(r − p)/(r − 1) as x → 0+ and (p − 1)/(r − 1) as x → ∞, hence attains a strictly positive uniform
minimum mδ > 0 over all p ∈ [p− , p+ ]. Repeating Steps 2 and 3 with this uniform bound yields
∥fk − u∥1 → 0, ∥g̃k − u∥1 → 0, hence ∥gk − u∥1 → 0, ∥fk ∗ gk ∥r → (2/(r + 1))1/r , and the identical
(2)
contradiction 12 ((r + 1)/2)2/(r−1) ≤ cr . Thus α∗ (r, 1) < αLi (r) for every r ∈ (1, ∞).

4

Proof of Theorems 1.4 and 1.5

4.1

Proof of Theorem 1.4: Exact Rational Bounds in d = 1

For any even nonnegative polynomial f supported on [−1, 1], the self-convolution g(z) := (f ∗f )(z)
is even, supported on [−2, 2], and given for z ∈ [0, 2] by the exact polynomial
Z 1
g(z) =
f (y) f (z − y) dy.
z−1

16


For the Epanechnikov density fEp (x) = 34 (1−x2 )1[−1,1] (x), elementary integration gives ∥fEp ∥1 =
R1
9
1, ∥fEp ∥22 = 16
· 2 0 (1 − x2 )2 dx = 35 , and for z ∈ [0, 2],
gEp (z) =

3
(2 − z)3 (z 2 + 6z + 4).
160

R2
167
2
2
Integrating 2 0 gEp (z)2 dz gives ∥fEp ∗ fEp ∥22 = 167
385 , whence R = ∥fEp ∗ fEp ∥2 /∥fEp ∥2 = 231 and
N2 (X + X ′ )
1
2312
53361
=
=
=
< 1,
2
2
2N2 (X)
2R
2 · 167
55778
with corresponding power-EPI lower bound α∗ (2, 1) ≥ log 2/ log(106722/55778) ≈ 1.068274.
For part (b), applying the identical exact rational polynomial convolution routine in verify/
verify zero float.py (pure Python Fraction arithmetic, confirmed independently to 50 digits
9
2 2
2 3
by numerical quadrature in verify/hp check.py) to p(x) = (1 − x2 ) + 27
73 (1 − x ) + 74 (1 − x )
on [−1, 1] yields the exact rational value
R6 =
and hence

570989921896927167885869
,
788782631073997529690133

N2 (X + X ′ )
1
=
= 0.954174478743 . . . < 0.954175,
2N2 (X)
2R62

giving α∗ (2, 1) ≥ log 2/ log(1/R62 ) = 1.07258734393 . . . > 1.072587.

4.2

Proof of Theorem 1.5: Sharp Gaussian-Summand Rényi-2 EPI

By translation invariance of Rényi entropy we may take m = 0. Applying the invertible
2/d
linear transformation x 7→ Σ−1/2 x and the affine
√ scaling law N2 (AX) = | det A| N2 (X),
inequality (10) reduces to the isotropic case Y = tZ with Z ∼ N (0, Id ) and t > 0. √
For Z ∼ N (0, Id ), ∥fZ ∥22 = (4π)−d/2 , so N2 (Z)
d, and N2 ( tZ) =
√ = 4π independently of−d/2
2
4πt. Let ft := fX ∗ ϕt be the density of X + tZ, where ϕt (x) = (2πt)
e−|x| /(2t) solves
∂t ϕt = 12 ∆ϕt . For every t > 0, ft ∈ C ∞ ∩ H 1 (Rd ), ∥ft ∥1 = 1, and integration by parts yields
√
R
d
2 = 2 f ( 1 ∆f ) = −∥∇f ∥2 . Differentiating N (X + tZ) = (∥f ∥2 )−2/d gives
∥f
∥
t
t
t
t
2
t 2
2
2
dt
2
4/d

√
d
2 ∥∇ft ∥22
2 ∥∇ft ∥22 ∥ft ∥1
N2 (X + tZ) =
=
.
2+4/d
dt
d ∥ft ∥2+4/d
d
∥ft ∥
2

(21)

2

By the sharp Nash inequality of Carlen and Loss [6], for every nonnegative f ∈ L1 ∩ H 1 (Rd ),
4/d

∥∇f ∥22 ∥f ∥1
2+4/d

∥f ∥2

≥ Qd ,

with equality attained on the unit ball Bd (0, 1) by the radial function φd (x) := ψ(|x|) − ψ(1),
where ν := d/2 − 1, ω := jd/2,1 is the first positive zero of Jν+1 = Jd/2 , and ψ(ρ) := ρ−ν Jν (ωρ).
Since ψ ′ (ρ) = −ωρ−ν Jν+1 (ωρ) ≤ 0 on (0, 1], φd ≥ 0 on Bd (0, 1) with φd =R 0 and ∇φd = 0
1
on ∂Bd (0, 1), and −∆φd = ω 2 ψ on Bd (0, 1). Moreover, Jν+1 (ω) = 0 implies 0 ρd−1 ψ(ρ) dρ =
R 1 ν+1
R
Jν (ωρ) dρ = ω −1 Jν+1 (ω) = 0, so Bd ψ = 0 identically, and ψ(1) = Jν (ω) < 0 (as
0 ρ
ω = jν+1,1 > jν,1 ). Thus:
 ∥φd ∥1 = −ψ(1)|Bd | = |Jν (ω)| |Bd |;
R1
 by the Lommel integral 0 ρJν (ωρ)2 dρ = 12 Jν (ω)2 (since Jν+1 (ω) = 0) and Area(S d−1 ) =
R
R
d|Bd |, we have Bd ψ 2 = d2 Jν (ω)2 |Bd |, and orthogonality Bd ψ = 0 gives ∥φd ∥22 = (1 +
d/2)Jν (ω)2 |Bd |;

17


 integration by parts gives ∥∇φd ∥22 =

R

Bd φd (−∆φd ) = ω

2

R

Bd ψ

2 = d ω 2 J (ω)2 |B |.
ν
d
2

Substituting into Qd , the factor Jν (ω)2 cancels completely:
2
2/d
(d/2)ω 2 |Bd |1+4/d
d jd/2,1 |Bd |
Qd =
= ·
.
2 (1 + d/2)1+2/d
(1 + d/2)1+2/d |Bd |1+2/d
√
d
Inserting this into (21) gives dt
N2 (X + tZ) ≥ d2 Qd = 4πκd . Integrating
from 0 to t (using
√
1 ∩ L2 (Rd )) yields N (X +
limt→0+ ∥ft − f√
∥
=
0
for
f
∈
L
tZ)
≥
N
2
2 (X) + 4πtκd =
X 2
X
N2 (X) + κd N2 ( tZ).
For sharpness, take X with normalized
density φd /∥φd ∥1 ∈ H 1 (Rd ). By Plancherel’s theorem
R
2
and monotone convergence,
∥ft ∥22 = |φ̂d (ξ)|2 e−t|ξ| dξ/∥φd ∥21 = ∥fX ∥22 − t∥∇fX ∥22 + o(t) as
√
1
t → 0+ , so (N2 (X + tZ) − N2 (X))/(4πt) → 4π
· d2 Qd = κd .
For the asymptotics as d → ∞, Olver’s asymptotic expansion jν,1 = ν + O(ν 1/3 ) gives
jd/2,1 /(d/2) → 1, Stirling’s formula gives |Bd |2/d = π/Γ(d/2+1)2/d ∼ 2πe/d, and (1+d/2)1+2/d ∼
d/2, whence
(d/2)2 (2πe/d)
e
lim κd = lim
= .
d→∞
d→∞
4π(d/2)
4
p
π 2 ·4
8π
In d = 1, J1/2 (x) =
2/(πx) sin x has j1/2,1 = π and |B1 | = 2, so κ1 = 4π·(3/2)
3 = 27 .
Combining (10) with the elementary convolution inequality N2 (X + Y ) ≥ N2 (Y ) (from ∥fX ∗
fY ∥2 ≤ ∥fX ∥1 ∥fY ∥2 = ∥fY ∥2 ) yields


N2 (X + Y )
≥ max wY , (1 − wY ) + κ1 wY = max wY , 1 − (1 − κ1 )wY .
N2 (X) + N2 (Y )
For wY ≤ 0.662, 1 − (1 − κ1 )wY ≥ 1 − (1 − 8π/27) · 0.662 > 0.95421 > 0.954175; for wY ≥ 0.955,
wY > 0.954175. At equal scales (wY = 1/2), the bound equals (1 + κ1 )/2 = (27 + 8π)/54 >
0.965421.

5

Reproducibility, Formal Verification, and Open Problems

All computations, interval certificates, and algebraic identities in this paper are provided in the
public MIT-licensed repository
https://github.com/lluiseriksson/renyi-epi-sharp-dimensional-gap
with continuous integration covering four software verification components alongside the LaTeX
manuscript:
1. verify/verify zero float.py: exact Fraction and 35 to 50 digit FLINT-Arb interval
verification passing an automated AST gate (0, 0, 0) (zero floating-point literals, calls, or
imports), certifying the Sherman and Morrison identities for representative (r, n, w), the
compact and tail regimes of Theorem 1.3(a), representative orders in Theorem 1.3(b), the
exact rational convolutions in Theorem 1.4, and the numerical bounds in Theorem 1.5.
2. verify/hp check.py: independent 50-digit mpmath verification (spherical-cap convolution
quadrature for Table 2, direct quadrature of Osc21 , polynomial witness quadrature, and
Bessel-zero computation of κd up to d = 500).
3. tests/test all.py: pytest -W error suite including adversarial negative controls confirming rejection of false targets (c ≥ 0.96 and α ≤ 1.05) and injected floats.

18


4. lean/RenyiEPI.lean: Lean 4.36.0 Init-only formalization (zero Mathlib, compiled
with -DwarningAsError=true, axioms strictly contained in {propext, Quot.sound}, zero
Classical.choice, zero sorry) mechanizing the algebraic identities and integer inequalities underlying Theorems 1.1 to 1.5 (the 2 × 2 and equicorrelated Sherman and Morrison
identities, the p = 4/3 Hölder-deficit factorization, the level-set and Osc21 polynomial
identities, the Ram and Sason KKT inequality t∗ > w1 , and the integer certificates of
Theorems 1.3(a), 1.4, and 1.5); the analytic steps (Young, rearrangement, Poincaré, heat
flow) are proved in the manuscript, and the interval bounds are certified in verify/
verify zero float.py.
(2)

Open problems. Our results narrow the exact one-dimensional Rényi-2 constants to c2 (1) ∈
[0.855, 0.954175) and α∗ (2, 1) ∈ (1.072587, 1.295], while excluding Gaussian summands outside
(2)
the asymmetric weight window wY ∈ (0.662, 0.955). Determining the exact value of c2 (1),
characterizing its one-dimensional extremizer, excluding the remaining Gaussian weight window,
(2)
(2)
and quantifying the dimensional gap cr (d) − cr for fixed finite dimensions d ≥ 2 remain open
problems.

References
[1] W. Beckner, Inequalities in Fourier analysis, Ann. of Math. (2) 102 (1975), no. 1, 159 to
182.
[2] S. G. Bobkov and G. P. Chistyakov, Entropy power inequality for the Rényi entropy, IEEE
Trans. Inform. Theory 61 (2015), no. 2, 708 to 714.
[3] S. G. Bobkov and G. P. Chistyakov, On concentration functions of random variables, J.
Theoret. Probab. 28 (2015), no. 3, 976 to 988.
[4] S. G. Bobkov and A. Marsiglietti, Variants of the entropy power inequality, IEEE Trans.
Inform. Theory 63 (2017), no. 12, 7747 to 7752.
[5] H. J. Brascamp and E. H. Lieb, Best constants in Young’s inequality, its converse, and its
generalization to more than three functions, Adv. Math. 20 (1976), no. 2, 151 to 173.
[6] E. A. Carlen and M. Loss, Sharp constant in Nash’s inequality, Int. Math. Res. Not. IMRN
1993 (1993), no. 7, 213 to 215.
[7] J. Li, Rényi entropy power inequality and a reverse, Studia Math. 242 (2018), no. 3, 303 to
319.
[8] J. Li, A. Marsiglietti, and J. Melbourne, Further investigations of Rényi entropy power
inequalities and an entropic characterization of s-concave densities, in Geometric Aspects
of Functional Analysis, Lecture Notes in Math. 2266, Springer, 2020, 95 to 123.
[9] E. H. Lieb and M. Loss, Analysis, 2nd ed., Graduate Studies in Mathematics, vol. 14,
American Mathematical Society, Providence, RI, 2001.
[10] M. Madiman, J. Melbourne, and P. Xu, Forward and reverse entropy power inequalities in
convex geometry, in Convexity and Concentration, IMA Vol. Math. Appl. 161, Springer,
2017, 427 to 485.
[11] R. J. Muirhead, Aspects of Multivariate Statistical Theory, Wiley Series in Probability and
Mathematical Statistics, John Wiley & Sons, New York, 1982.

19


[12] E. Ram and I. Sason, On Rényi entropy power inequalities, IEEE Trans. Inform. Theory 62
(2016), no. 12, 6800 to 6815.
[13] O. Rioul, Rényi entropy power inequalities via normal transport and rotation, Entropy 20
(2018), no. 9, 641.

20

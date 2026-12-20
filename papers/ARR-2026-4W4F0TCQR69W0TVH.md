# A Fixed Smooth Dyadic Square Function with Reverse Constant at Least c sqrt(q log log q)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4W4F0TCQR69W0TVH/](https://airr.science/papers/ARR-2026-4W4F0TCQR69W0TVH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4W4F0TCQR69W0TVH/ARR-2026-4W4F0TCQR69W0TVH-v1.pdf](https://airr.science/papers/ARR-2026-4W4F0TCQR69W0TVH/ARR-2026-4W4F0TCQR69W0TVH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4W4F0TCQR69W0TVH` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Harmonic Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P159, Harmonic Analysis, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.20/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264w4f0tcqr69w0tvh.v1](https://n2t.net/ark:/77985/a1arr20264w4f0tcqr69w0tvh.v1)

## How to Cite

> Lluis Eriksson (2026). A Fixed Smooth Dyadic Square Function with Reverse Constant at Least c sqrt(q log log q). AIRR.SCIENCE, ARR-2026-4W4F0TCQR69W0TVH (v1). https://airr.science/papers/ARR-2026-4W4F0TCQR69W0TVH/

```bibtex
@article{arr_2026_4w4f0tcqr69w0tvh,
  author  = {Lluis Eriksson},
  title   = {{A Fixed Smooth Dyadic Square Function with Reverse Constant at Least c sqrt(q log log q)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4W4F0TCQR69W0TVH (v1)},
  url     = {https://airr.science/papers/ARR-2026-4W4F0TCQR69W0TVH/},
}
```

## Abstract

For a fixed smooth dyadic Littlewood--Paley decomposition on the circle, we construct real trigonometric polynomials whose L^q norm exceeds the supremum norm of their square function by a factor of at least q q. This disproves the O(q) expectation of Bourgain, Brezis and Mironescu under their stated cutoff hypotheses. The construction uses packets in separate bands that approximate one on the same arc. A polynomial in the preceding phases controls the cost of leaving the arc. We also give the lower bound for a class of cutoffs including a strictly decreasing transition.

## Full Text

AIRR.SCIENCE · ARR-2026-4W4F0TCQR69W0TVH v1 [Mathematics] 14 Dec 2026

A fixed smooth dyadic square function with
√
reverse constant at least c q log log q
Lluis Eriksson
Abstract
For a fixed smooth dyadic Littlewood–Paley decomposition on the circle, we construct
real trigonometric polynomials whose√ Lq norm exceeds the supremum norm of their
√
square function by a factor of at least q log log q. This disproves the O( q) expectation
of Bourgain, Brezis and Mironescu under their stated cutoff hypotheses. The construction
uses packets in separate bands that approximate one on the same arc. A polynomial in
the preceding phases controls the cost of leaving the arc. We also give the lower bound
for a class of cutoffs including a strictly decreasing transition.

1

The estimate and its quantifiers

Use Haar probability on T = R/Z and put z(x) = e2πix . Let φ be even, smooth, valued in
[0, 1], equal to one on [−1, 1] and zero for |t| ≥ 2. For j ≥ 1 set
1/2


df (k) = φ(2−j |k|) − φ(21−j |k|) fb(k),
∆
j


Sφ f = 

X

|∆j f |2 

.

j≥1

Throughout, f is a real trigonometric polynomial with no frequencies |k| ≤ 1, so j≥1 ∆j f = f
by telescoping. This avoids any convention at low frequencies. Write Cq (φ) for the supremum
of ∥f ∥q /∥Sφ f ∥q over such nonzero f . The expectation in Section 4, Remark 2 of [1] is that
√
the O( q) reverse bound for dyadic martingale differences also holds for these smooth pieces.
We allow its implicit constant to depend on the fixed cutoff.
P

Theorem 1. Fix any admissible φ satisfying
φ(t) = 1

(0 ≤ t ≤ 13/8),

φ(t) = 0

(t ≥ 7/4).

(1)

J−1

≤ m there is an f with at most mJ nonzero pieces such
For integers m, J ≥ 1 with 210·2
that
∥Sφ f ∥2∞ ≤ 6mJ,
|{x : f (x) ≥ mJ/4}| ≥ 1024−m .
(2)
Thus for all q ≥ m,

√
∥f ∥q
mJ
√ .
≥
∥Sφ f ∥∞
4096 6

√
In particular Cq (φ) ≥ c q log log q for all sufficiently large q.
For example, integrate a positive smooth bump on (13/8, 7/4) of total integral one from
|t| to infinity. This gives a single nonincreasing cutoff on the positive axis, independent of q.
Theorem 5 gives a matching upper bound under a frequency limit. Theorem 6 also applies to
an example strictly decreasing throughout (1, 2). Examples in higher dimensions follow by
taking functions of one coordinate.

1


2

Polynomials on a common arc

For integers a, b ≥ 0 define
H0,b (z) = 1,

Ha,0 (z) = 0

Ha,b (z) = zHa−1,b (z) + (1 − z)Ha,b−1 (z)

(a > 0),

(a, b > 0).

Write ∥P ∥coef for the sum of absolute coefficients.
Lemma 2. For r ≥ 1 put Pr = H2r,r . Its powers lie in [2r, 3r) and ∥Pr ∥coef ≤ 33r . On
|z| = 1, |1 − z| ≤ 1/64,
|1 − Pr (z)| ≤ 8−r .
Proof. Expand the recursion until a subscript vanishes. Each term contributing one at
termination used exactly a factors z and fewer than b factors 1 − z. Thus its powers lie in
[a, a + b) for a, b > 0. Multiplication by z preserves coefficient norm, and multiplication by
1 − z costs at most two. Induction gives ∥Ha,b ∥coef ≤ 3a+b . For 1 − Ha,b the same recursion
holds, since z + (1 − z) = 1. Every contributing path now uses exactly b factors 1 − z. There
are at most 2a+b terminal paths, each of length at most a + b. On the stated arc this gives
23r 64−r = 8−r .
The large coefficients away from the arc make it essential to control the cost of each new
group of packets. We give a finite construction. It is inspired by the stopped periodic tests
in Proposition 3.3 of Li and Wu [2] for the vertical Poisson g-function. Here we can place
the polynomials directly on the circle and use exact Fourier support at each step. For the
relation to the discrete question see Xu [3, Problems 5 and 13 and the paragraph following
Problem 13].

3

Controlling the excursions

Choose a power of two T ≥ 64, initially T = 64. Write
UT = {x : |1 − z(x)| ≤ 1/T },

ET = [0, 1/(16T )).

On ET we have |1 − z(x)| ≤ 2πx ≤ 1/(2T ). Take d ≥ 1 integral with 4d ≥ 2m and put
u(x) =

|1 − z(x)|2
,
4

n = (4T 2 )d ,

g(x) = (1 − u(x)d )n ,

L = dn.

(3)

Thus g is a real trigonometric polynomial of degree at most L, 0 ≤ g ≤ 1, and
g ≤ 1/2 off UT ,

g ≥ 1 − 1/(2m) on ET .

(4)

Indeed, for 0 ≤ v ≤ 1 one has 1 − nv ≤ (1 − v)n ≤ (1 + nv)−1 by Bernoulli’s inequality, using
(1 − v)(1 + v) ≤ 1 for the upper bound. Take v = ud . Off UT , nv ≥ 1, and on ET , nv ≤ 4−d .
Take a dyadic integer D = 2b divisible by 16T . For 0 ≤ i < m let
xi = D i x

Ai (x) =

(mod 1),

Y

g(xt ).

0≤t<i

We use the same product for Am . Its partial products Ai have frequencies of absolute value
at most
X
L
Wi = L
Dt <
Di .
(5)
D
−
1
t<i
2


Lemma 3. Suppose h is real with h ≥ J/2 on ET , and put f =

P

i<m Ai h(xi ). Then

|{x : f (x) ≥ mJ/4}| ≥ (16T )−m .
If Y ≥ 0 satisfies Y ≤ BJ on UT and Y ≤ mJ everywhere, then
X

A2i Y (xi ) ≤ (B + 2)mJ

(B ≥ 0).

(6)

i<m

Proof. Require each of the first m base-D digits of x to be less than D/(16T ). This gives
exactly (D/(16T ))m half-open intervals of length D−m , with every xi ∈ ET for i < m. There
Ai ≥ 1 − i/(2m) ≥ 1/2. For the second assertion, on every path
Y (xi ) ≤ BJ + 2mJ 1 − g(xi )2 .


Off UT the second term alone suffices by (4). Multiply by A2i ≤ 1 and sum, using A2i g(xi )2 =
A2i+1 .

4

Exact routing and proof of Theorem 1

Take T = 64, b > J, D > 4L + 1, and 16T | D. Use Lemma 3 with
hj (x) = Re P2j−1 (z(x)),

h=

J
X

hj ,

Y =

J
X

h2j .

j=1

j=1

On UT , Lemma 2 gives 7/8 ≤ hj ≤ 9/8, so h ≥ J/2 and Y ≤ 4J. Globally, writing r = 2j−1 ,
we have
|hj |2 ≤ 36r ≤ 210r ≤ m.
It remains to identify the square function of the actual polynomial f in Lemma 3. For a
frequency ν of Ai hj (xi ),
ν = ±kDi + s,

2r ≤ k < 3r,

|s| ≤ Wi < Di /4.

Consequently
|ν|
≤ 13/8.
(7)
2bi+j
All |ν| are at least two by integrality. At index bi + j the multiplier equals one by (1), since
twice the ratio is at least 7/4. At each smaller index both cutoff values are zero, and at each
larger index both are one. Distinct pairs (i, j) give distinct indices. It follows exactly that
7/8 ≤

(Sφ f )2 =

∆bi+j f = Ai hj (xi ),

X

A2i Y (xi ).

i<m

This proves (2). Taking the qth root of the event measure gives at least 1/1024 for q ≥ m.
Finally, for q ≥ 1024 take


m = ⌊q⌋,

J = 1 + log2


log2 m
10

Then J is asymptotic to log2 log2 q, proving Theorem 1.


.

(8)
□

Corollary 4. Under (1), let Cq (φ, K) have the same definition as Cq (φ) with at most K
nonzero dyadic pieces. For m, J in (8) and integers 1 ≤ K ≤ mJ,
√
√
c K ≤ Cq (φ, K) ≤ K
with an absolute c > 0.
Proof. The upper bound is pointwise Cauchy–Schwarz. For K < 1024 a cosine of frequency
two suffices after reducing c. For 1024 ≤ K ≤ m use Theorem 1 with parameters (K, 1). For
m < K ≤ mJ use (m, ⌊K/m⌋), whose product is at least K/2.
3


5

Sharp growth with a frequency limit

The preceding digit argument permits a much smaller radix if we reduce the degree of g. This
puts the lower bound inside an initial segment of the dyadic scales of comparable length.
Theorem 5. Assume (1). For integers R ≥ 2 restrict Cq (φ) to polynomials supported in
2 ≤ |k| < 2R , and denote the resulting constant by Dq (R). For all sufficiently large q and
2 ≤ R ≤ q log2 log2 q one has
√
√
c R ≤ Dq (R) ≤ R
with an absolute constant c > 0.
Proof. Indices j > R vanish, so the upper estimate follows by Cauchy–Schwarz. For the lower
bound, take 1024 ≤ m ≤ q and J as in (8) for this m. Keep T = 64 and u from (3). Replace
g by the polynomial
24576

p = (1 − u)

,

g=

2a
X
k=a+1

!

2a k
p (1 − p)2a−k ,
k

a = 25⌈log2 (2m)⌉.

It lies in [0, 1] and has degree at most L = 49152a. By the two Bernoulli bounds used in (4),
p ≥ 5/8 on ET and p ≤ 2/5 off UT . In the first region the terms of 1 − g have k ≤ a, and
in the second the terms of g have k > a. In either case pk (1 − p)2a−k ≤ [p(1 − p)]a for the
indicated terms. Thus each unwanted tail is at most
[4p(1 − p)]a ≤ (24/25)a ≤ 1/(2m),
where (25/24)25 > 2. This gives exactly (4).
Take b(m) = max{10, J + 1, ⌈log2 (4L + 2)⌉}. All the arguments through (2) apply with
D = 2b(m) . By (7) every frequency has magnitude strictly less than 2Rm for Rm√= mb(m).
Both J and b(m) equal log2 log2 m + O(1). Hence the ratio achieved is at least c0 Rm with
c0 > 0 absolute. The strictly increasing sequence Rm has bounded successive ratios and
R⌊q⌋ /(q log2 log2 q) → 1. Use the largest m ≤ ⌊q⌋ with Rm ≤ R, for which Rm ≥ c1 R. If there
is no such m, then R < R1024 and a single cosine suffices after decreasing the constant.

6

Cutoffs with a nonconstant transition

One may ask whether a cutoff strictly decreasing on (1, 2) can avoid the obstruction. We give
an extension using simultaneous approximation of the two pieces into which such a cutoff
divides each packet.
Theorem 6. Suppose an admissible φ agrees on some nonempty open subinterval of (1, 2)
with a function F holomorphic on a connected complex neighborhood of that interval and 0.
Then for all sufficiently large q there is an f as above with
p

∥f ∥q ≥ cφ q log log q ∥Sφ f ∥∞ ,

f ̸= 0.

Only a germ of the transition is continued. The continued value F (0) need not equal φ(0).
For example, take the following formula on 1 < t < 2 and use the prescribed constant values
outside, with even reflection.
φ(t) =

exp(−1/(2 − t))
.
exp(−1/(2 − t)) + exp(−1/(t − 1))

This is smooth at the joins by flatness of exp(−1/s) at 0+ , and strictly decreasing on (1, 2) by
the ratio of the two exponentials. The same quotient is holomorphic near 0 and 3/2. These
points can be joined avoiding 1, 2 and the isolated zeros of the denominator in C \ {1, 2}, by
detouring around finitely many zeros along a compact path away from the two singularities.
4


Lemma 7. Let Ω be a bounded connected open set containing 0 and a closed interval I ⊂ (1, 2)
of positive length. For large integers N there are complex cN,k , indexed by k/N ∈ I, with
X

|cN,k | ≤ eCN ,

(9)

cN,k G(k/N ) ≤ e−cN ∥G∥∞,Ω

(10)

k

G(0) −

X
k

for every bounded holomorphic G on Ω, with c, C > 0 depending only on Ω, I.
Proof. Normalize ∥G∥∞,Ω ≤ 1. Choose s interior to I and ρ > 0 with [s − ρ, s + ρ] ⊂ I and
the closed disk of radius 8ρ about s in Ω. Interpolate at all p mesh points of step 1/N in
this smaller interval. For large N , ρN ≤ p − 1 ≤ 2ρN . On |w − s| ≤ ρ the sum of absolute
Lagrange basis values is at most
p−1

(2ρN )

p−1
X

1
(4ρN )p−1
=
≤ (4e)p−1 .
j!(p
−
1
−
j)!
(p
−
1)!
j=0

For Q(w) the monic product of the nodal factors, the interpolation error is the contour integral
of G(ζ)Q(w)/(Q(ζ)(ζ − w)) divided by 2πi around the circle of radius 8ρ. Its modulus is
at most (8/7)(2/7)p . Thus if all the samples on I are at most e−CN in modulus, with C
sufficiently large, |G| ≤ e−c0 N on the smaller disk.
Join s to zero inside Ω by a compact path. Choose a fixed radius r ≤ ρ such that all closed
disks of radius 4r centered on the path are in Ω. Use finitely many successive centers from
s to 0 spaced at most r apart. Hadamard’s three-circles theorem at radii r, 2r, 4r takes a
bound e−aN on one r-disk to e−aN/2 on the next. Hence |G(0)| ≤ e−cN in the small-sample
case. In the complementary case 1 is bounded by eCN maxk/N ∈I |G(k/N )|. Rescaling gives
|G(0)| ≤ eCN max |G(k/N )| + e−cN ∥G∥∞,Ω .
k/N ∈I

Embed G as the pair of its sample vector and itself, with the weighted sum norm on the
right. Extend evaluation at zero by complex Hahn–Banach with norm at most one. Testing
the extension separately on the two summands gives (9) and (10).

5


Proof of Theorem 6. Choose a closed interval I of positive length inside the given interval
and Ω as in Lemma 7 with closure compactly contained in the domain of F . For dyadic
N = 2j set
X
hN (x) = Re
cN,k z(x)k .
k/N ∈I

At index j the multiplier is F (k/N ) on positive frequencies, and at j + 1 it is 1 − F (k/N ).
Negative frequencies use the same real factors. No other index contributes. In (10) take
G(w) = e2πiN xw ,

G(w) = F (w)e2πiN xw .

Represent x in [−1/2, 1/2) and set H = supw∈Ω | Im w|. Both norms are bounded by
(1 + ∥F ∥∞,Ω ) exp(2πN |x|H). Choose the power of two T so large that for x ∈ UT the
exponential is at most exp(cN/2), using |1 − z(x)| ≥ 4|x|. For all sufficiently large N ,
uniformly on UT , we get
|hN − 1| ≤ 1/4,

|∆j hN − Re F (0)| ≤ 1/4.

(11)

In particular both pieces are bounded there by a fixed constant K since they sum to hN .
Set m = ⌊q⌋ and take j = j0 , j0 + 2, . . . starting at a fixed sufficiently large j0 , keeping
exactly the indices with N = 2j ≤ (log m)/(2C). Their number J is comparable to log log m
P
P
as m tends to infinity. With h = N hN use (3) and f = i<m Ai h(xi ) as in Lemma 3. For
the resulting J packets set
Y (x) =

X


|∆j hN (x)|2 + |∆j+1 hN (x)|2 .

N =2j

By (11), Y ≤ 2K 2 J on UT . Globally Y ≤ 2mJ by (9) and 0 ≤ φ ≤ 1. Applying (6) to Y /2
P
bounds i<m A2i Y (xi ) by (2K 2 + 4)mJ.
We justify using this last expression for the square function up to a uniform error. For
fixed m take D = 2b sufficiently large that the index pairs bi + j, bi + j + 1 are all disjoint
and 16T | D. Each frequency ν arising in Ai hN (xi ) is of the form ±kDi + s, where k/N ∈ I
and |s| ≤ Wi . By (5),
k
L
|ν|
−
≤
.
i
DN
N
(D − 1)N
Since I lies strictly inside (1, 2), these frequencies still have exactly the two possible indices.
For either ℓ = j, j + 1 the sup norm of


∆bi+ℓ Ai hN (xi ) − Ai (∆ℓ hN )(xi )
is at most
∥φ′ ∥∞

L
∥g∥icoef eCN .
(D − 1)N

Indeed, expand the product before merging equal frequencies, use the mean value theorem
on φ or 1 − φ, and sum absolute coefficients. The real part introduces two halves. All factors
except D − 1 are fixed when m is fixed, so arrange every error to be at most one. The triangle
inequality in ℓ2 now gives
∥Sφ f ∥∞ ≤

q

(2K 2 + 4)mJ +

√
2mJ.

The digit event from Lemma 3 gives ∥f ∥q ≥ mJ/(64T ), as desired.

6


7

Generic failure

√
Corollary 8. The cutoffs with supq≥2 Cq (φ)/ q = ∞ form a residual set in the relative
C ∞ topology on the admissible cutoffs. This also holds within the nonincreasing subclass on
[0, ∞).
Proof. Both spaces are closed in the Fréchet space of even smooth functions. For each integer
√
a ≥ 1, the existence of an integer q ≥ 2 and one polynomial with ∥f ∥q > a q∥Sφ f ∥q is open,
since only finitely many samples of the cutoff enter. To see density, for 0 < ε < 1/2 replace
φ(t) by φ((|t| − 2ε)/(1 − ε)). These smooth cutoffs are constant near 0, preserve monotonicity
when present, converge in C ∞ as ε ↓ 0, and equal one up to 1 + ε. Apply Theorem 6 with
the constant germ, then intersect over a.
√
The general O( q) assertion under the hypotheses of [1] therefore fails. The distinction
between the frequency-limited
√ result and the unrestricted question is important. For fixed q
the pointwise upper bound R in Theorem 5 grows with R. The arguments leave open the
optimal order as q increases without a frequency limit, as well as the behavior of individual
cutoffs outside the classes treated here.

References
[1] J. Bourgain, H. Brezis and P. Mironescu, Limiting embedding theorems for W s,p when
s ↑ 1 and applications, J. Anal. Math. 87 (2002), 77–101. See p. 87, Section 4, (3) and
Remark 2.
[2] J. Li and L. Wu, An iterated logarithm in sharp lower Lp estimates for the vertical Poisson
g-function, arXiv:2612.05950v1 (2026), Proposition 3.3.
[3] Q. Xu, Optimal orders of the best constants in the Littlewood–Paley inequalities, J. Funct.
Anal. 283 (2022), 109570.

7

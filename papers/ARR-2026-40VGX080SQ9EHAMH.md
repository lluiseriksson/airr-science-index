# Sharp rates for Cauchy limits of harmonic means

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-40VGX080SQ9EHAMH/](https://airr.science/papers/ARR-2026-40VGX080SQ9EHAMH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-40VGX080SQ9EHAMH/ARR-2026-40VGX080SQ9EHAMH-v1.pdf](https://airr.science/papers/ARR-2026-40VGX080SQ9EHAMH/ARR-2026-40VGX080SQ9EHAMH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-40VGX080SQ9EHAMH` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave96
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202640vgx080sq9ehamh.v1](https://n2t.net/ark:/77985/a1arr202640vgx080sq9ehamh.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp rates for Cauchy limits of harmonic means. AIRR.SCIENCE, ARR-2026-40VGX080SQ9EHAMH (v1). https://airr.science/papers/ARR-2026-40VGX080SQ9EHAMH/

```bibtex
@article{arr_2026_40vgx080sq9ehamh,
  author  = {Lluis Eriksson},
  title   = {{Sharp rates for Cauchy limits of harmonic means}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-40VGX080SQ9EHAMH (v1)},
  url     = {https://airr.science/papers/ARR-2026-40VGX080SQ9EHAMH/},
}
```

## Abstract

A continuous density positive at zero can have sample harmonic means converging to zero in probability. We give such a density and answer the rate question of Diaconis whenever a Cauchy limit exists. A single integral against the input density detects every rate that changes by a bounded factor on comparable scales. Its signed error approximates the full error to quadratic order in total variation. We prove the converse estimate by splitting a product Stein equation into two blocks. We also classify and realize all nonzero limiting error profiles, give sharp higher corrections, and identify the cancellation that controls the rate at a differentiable density. For uniform observations on [ 1,1] the leading constant in total variation is 3 3(^2 4)/(8 ^3). 7pt

## Full Text

AIRR.SCIENCE · ARR-2026-40VGX080SQ9EHAMH v1 [Mathematics] 19 Dec 2026

Sharp rates for Cauchy limits of harmonic means
Lluis Eriksson
Abstract. A continuous density positive at zero can have sample harmonic means converging to
zero in probability. We give such a density and answer the rate question of Diaconis whenever a
Cauchy limit exists. A single integral against the input density detects every rate that changes by
a bounded factor on comparable scales. Its signed error approximates the full error to quadratic
order in total variation. We prove the converse estimate by splitting a product Stein equation
into two blocks. We also classify and realize all nonzero limiting error profiles, give sharp higher
corrections, and identify the cancellation that controls the rate at a differentiable
density. For
√
uniform observations on [−1, 1] the leading constant in total variation is 3 3(π 2 − 4)/(8π 3 ).

1 A rate test using one observation
Let Xi be independent with common density f on R. Write Yi = 1/Xi , Sn =
Hn = 1/Sn . Put P = L(Y1 ) and let G have Cauchy density
g(x) = ga,b (x) =

a
,
π((x − b)2 + a2 )

a > 0,

∑n

i=1 Yi /n and

b ∈ R.

Inversion J(x) = 1/x preserves the variation norm of measures without an atom at zero. In
particular J∗ G has scale a/(a2 + b2 ) and location b/(a2 + b2 ). We use full variation ∥·∥, so
dTV (P, G) = ∥P − G∥/2. For n ≥ 2 put hn = ga(1−1/n),b(1−1/n) and define
[∫

Dn = L(Sn ) − G,

(

hn x −

En (x) = n
R

1
f (u) du − g(x) .
nu
)

]

(1)

We identify densities with measures. Put E1 = P − G, dn = ∥Dn ∥ and en = ∥En ∥. Call rn > 0
admissible if rn → 0 and rm ≤ Arn for n/4 ≤ m ≤ n, for some fixed A.
Theorem 1. For every density f and every admissible rate,
dn = O(rn )

⇐⇒

en = O(rn ).

Either bound gives ∥Dn − En ∥ = O(rn2 ). The equivalence holds also with o in place of O. In
particular, if En /rn → L in variation then
dTV (L(Hn ), J∗ G) = 12 ∥L∥rn + o(rn ).
The test uses no convolution of the unknown density with itself. For instance en → 0 gives the
intrinsic admissible scale rn = n−1 max(1, maxm≤n mem ). The maximum allows cancellations at
individual indices.
Three consequences. Here J∗ G is chosen by Proposition 2 in the last two rows. All three
examples have a positive continuous density at zero.
Input

Behaviour of Hn

Section

Odd tents on dyadic intervals
Symmetric inputs with fixed f (0)
Uniform input on [−1, 1]

Collapse to zero
No common rate to the limit
Exact leading term of order 1/n

2
7
9


Lluis Eriksson

Cauchy limits of harmonic means

2 The obstruction in the question of Diaconis
Problem 1.05 in the AIM list [1] asks for a Stein proof of a Cauchy limit for Hn and for its rate
under positivity of f near zero. The choice of centre matters. Define
f (x)
dx,
|x|≥1/R x

∫

B(R) =

c = a/π.

Proposition 2. Weak convergence Hn ⇒ J∗ G, convergence in total variation to that law, and
en → 0 are equivalent. They hold precisely when
1
lim
u↓0 u

∫ u

f (±x) dx = c

for both signs,

B(R) −→ b.

(2)

0

At a positive continuity point only the last test remains. It asks for a symmetric principal value
of the reciprocal mean.
A continuous counterexample. Use a base density 1/3 on [−1, 1], decreasing linearly to zero
at ±2 and zero beyond. Its mass is one. For 2−j ≤ |x| ≤ 21−j , j = 1, 2, . . ., let s = 2j |x| and set
f (x) =

1 sgn(x)
+
s min(s − 1, 2 − s).
3
4j

(3)

Keep the base value at zero and outside [−1, 1]. The additions vanish at the endpoints of each
annulus and are odd. Their magnitudes are at most 1/(4j), so f is continuous and at least 1/12
on [−1, 1]. The tent has area 1/4. Thus
B(2m ) =

m
∑
1
j=1

8j

,

B(22m ) − B(2m ) ≥

1
.
16

In fact B(n) → +∞ by monotonicity. The truncated average of Yi 1|Yi |≤n has mean B(n) and
bounded variance since P(|Y1 | > t) = O(1/t). The number of discarded terms is tight by its
expectation, and maxi |Yi |/n is tight by the union bound. Their product bounds the discarded
absolute contribution. Hence Sn = B(n) + OP (1) and Hn → 0 in probability.
Earlier results. Komarova and Rivin [5] studied harmonic means including positive inputs with
logarithmic normalization. Chen, Nourdin, Xu, Yang and Zhang [3, Example 3] explicitly take up
the Diaconis question. They subtract a truncated centre before inversion and give Kolmogorov
bounds for examples. For a continuous distribution function F of a variable Z, inversion gives
F (0) − F (1/x) + 1x>0 at x ̸= 0. Thus comparisons of distribution functions must retain the
difference at zero. We use the exact variation isometry throughout.
Li, Xu and Yang [6, Theorems 1.1 and 1.2] give stable approximation bounds in total variation
under quantitative tail conditions and prove the optimal order for Pareto laws. In particular the
order 1/n for symmetric Pareto inputs is known. De Haan and Peng [4] study exact uniform
rates under second order hypotheses. The new issue here is an equivalence with a linear test
for arbitrary densities, including a converse and sharp signed corrections. We give the classical
attraction argument explicitly to distinguish it from the rate argument.

2


Lluis Eriksson

Cauchy limits of harmonic means

3 Convergence before rates
Write Ts for pushforward under multiplication by s > 0. Products of measures mean convolution,
with unit δ0 . Write Gt = Tt G for t > 0 and G0 = δ0 . The transform convention is Pb (v) =
∫ ivy
b
e P ( dy), so G(v)
= exp(ibv − a|v|) and Gt Gu = Gt+u . Put ∆ = P − G. Then
Dn = T1/n (P n − Gn ),

En = nT1/n (∆Gn−1 ).

Necessity. Inversion is continuous off zero and the proposed limits have no atom there. If
b
Sn ⇒ G, the characteristic functions Pb (v/n)n converge locally uniformly to G(v).
Taking the
continuous logarithm fixed at zero on each compact interval about zero gives
n(Pb (v/n) − 1) −→ ibv − a|v|.

(4)

b stays near one, and the continuous logarithms agree there after normalization.
Indeed the ratio to G
bn (v) =
The exponential expansion then gives (4). If en → 0, the same conclusion follows from E
n−1
b
b
n(Pb (v/n) − G(v/n))
G(v/n)
.

For νn = nT1/n P , integrating 1 − cos(vz) in v over [0, 1] gives 1 − sin(z)/z, bounded below
away from zero for |z| ≥ 1. Thus (4) implies P(|Y1 | > t) ≤ C/t by taking t = n and then rounding
down for general t. In particular
νn {|z| > R} ≤ C/R,

∫
|z|≤ϵ

z 2 νn ( dz) ≤ 2Cϵ.

(5)

For smooth compactly supported tests away from zero, Fourier inversion in (4) gives vague
convergence νn → c dz/z 2 there. To see the domination, write v = mw with m = 1 + ⌊|v|⌋. For
|u| = 1, |um − 1 − m(u − 1)| ≤ m(m − 1)|u − 1|2 /2 by telescoping. This gives a uniform O(1 + v 2 )
bound from (4) on [−1, 1]. The limit is identified by subtracting the identical calculation for G,
whose rescaled density converges directly. Now (5) allows unbounded tail intervals. Taking z > 1
and z < −1 and squeezing between consecutive integers gives the two limits at zero in (2).
The integral of sin z − z1|z|≤1 against νn tends to zero by symmetry of the limiting measure,
vague convergence and (5). The imaginary part of (4) at v = 1 therefore gives B(n) → b. For
n ≤ R < n + 1 the absolute change is bounded by (n + 1)P(n < |Y1 | ≤ n + 1) = o(1) from the tail
limits.
Sufficiency for the linear test. Conversely (2) gives the same vague convergence by differencing
tails, and (5). Both hold also for G, for which the truncated centre tends to b by direct integration.
In the integral of hn (· − z) against nT1/n ∆, subtract hn and add z1|z|≤1 h′n . The added term tends
to zero in L1 . The compensated kernel has norm O(min(z 2 , 1)) by Taylor’s formula. On compact
annuli it converges uniformly in L1 to the corresponding kernel for g, since hn → g with all fixed
derivatives in L1 . Approximate there by step functions in z with endpoints including ±1. The
limiting measures have no atoms there. Using (5) on the rest proves en → 0.

3


Lluis Eriksson

Cauchy limits of harmonic means

4 Smoothing and the Stein equation
Completion of Proposition 2. It remains to pass from (4) to total variation. Write P =
pU + (1 − p)V where 0 < p < 1 and U is a bounded density on a bounded set. This follows by
truncating the density and taking a fraction of that mass. In P n discard terms with fewer than
two U factors. The lost mass bn is exponentially small. Let Fn be the transform of the retained
subprobability after scaling by 1/n.
On |v| ≤ ϵn, |Fn (v)| ≤ e−a|v|/2 + bn for small fixed ϵ. Indeed (4) holds uniformly for bounded v,
b (v/n)| ≤ q < 1 by
and implies |Pb (t)| = 1 − a|t| + o(|t|) by choosing n = ⌊1/|t|⌋. On the rest, |U
absolute continuity and decay at infinity. Integrating each retained term gives
∫
|v|>ϵn

b ∥2 q −2 (1 − p + pq)n ,
|Fn (v)| dv ≤ n∥U
2

b in L1 , since
where we take 0 < q < 1. Plancherel makes the constant finite. Thus Fn → G
convergence is uniform on compact sets. Fourier inversion gives uniform convergence of the
retained densities. Integrating their minimum with g gives convergence in L1 , and the discarded
mass tends to zero. This proves Proposition 2.
□

A product Stein operator. We use the generator approach of Barbour [2]. For a bounded
test F of k variables let Qi integrate coordinate i against G. Set
A=

k
∑

(Qi − I),

i=1

Kt =

k
∏
(

)

Qi + t(I − Qi ) ,

UF = −

∫ 1

(Kt F − K0 F )

0

i=1

dt
.
t

Each coordinate survives independently with probability t. The projections commute and AKt =
−tKt′ , so AUF = F − K0 F . These are polynomial identities. The solution is bounded, as the
integrand after division extends to zero.
Test the equation under Ps⊗k , where Ps = G + s∆, 0 ≤ s ≤ 1. In each summand the refreshed
coordinate contributes −s∆ and the remaining coordinates have law Pst . For a test of the sum,
with an independent noise law W , this gives the signed measure identity
(Psk − Gk )W = k

∫ s
0

∆Puk−1 W du.

(6)

The same formula holds for signed W by linearity. In particular the linear contribution at s = 1,
k = n, W = δ0 is exactly (1) after scaling.
Lemma 3. For integers r ≥ 1, k, j, l ≥ 0 with l ≥ rj and k ≥ r,
‖
‖ ( )
( )
‖
‖
r−1
∑ k
‖ k l
‖
k
′
′
j
k+l−j ‖
‖P G −
∆
G
≤
∥∆Gj ∥r .
‖
‖
′
j
r
‖
‖
j ′ =0

The remainder vanishes for k < r when terms with index above k are omitted.
Iterate (6) inside the integral, separating the constant term at u = 0 each time. At depth r
the remaining integrand is ∆r Puk−r Gl times k!/(k − r)! over an ordered simplex of volume 1/r!.
Allocate j copies of G to each ∆. Convolution by the remaining probability contracts variation. □

4


Lluis Eriksson

Cauchy limits of harmonic means

5 Two blocks give the converse
Direct use of Lemma 3 with k = n leaves no smoothing for the remainder. Split n = k + l,
k = ⌊n/2⌋, and let j = ⌊n/4⌋. Write Ak = P k − Gk and Rk = Ak − k∆Gk−1 . The exact identity
Rn = Rk Gl + Rl Gk + Ak Al
leaves a whole block of smoothing on each linear occurrence of a remainder. Lemma 3 therefore
gives, for n ≥ 4,
(k ) ( l )
+ 2 2
∥Dn − En ∥ ≤ 2
e
+ dk dl ≤ 16e2j+1 + dk dl .
(7)
(j + 1)2 j+1
All norms are unchanged by dilation. In particular, this bound requires no tail smoothness.
Proof of Theorem 1. Let tn be either dn or en and suppose tn = O(rn ). By Proposition 2,
Mn = max(dn , en ) → 0. Take i maximizing Mi among k, l, j + 1. Then n/4 ≤ i < n and
Mn ≤ tn + 17Mi2 .
Choose N ≥ 4 so that 17AMi ≤ 1/2 for all such indices when n ≥ N . Choose B to give tn ≤ Brn
everywhere and Mn ≤ 2Brn below N . The latter inequality propagates by induction, since
17Mi2 ≤ Mi /(2A) ≤ Brn . Returning to (7) proves the quadratic bound. The reverse triangle
inequality now also proves the statement for o(rn ).
Further corrections. Write Cn,p = np T1/n (∆p Gn−p ), with Cn,0 = G. In particular Cn,1 = En .
Each term can be formed from integrals over at most p observations. For instance Cn,2 uses the
difference between smoothing two observations together and smoothing them separately, with the
Cauchy baseline restored. The expansion keeps these finite corrections even when the first one
oscillates.
( )

Theorem 4. Under either rate bound of Theorem 1, for each fixed r ≥ 2,
‖
‖
‖
‖
r−1
∑
‖
‖
r
‖L(Sn ) −
Cn,p ‖
‖
‖ = O(rn ).
‖
‖
p=0

(8)

Proof. Divide n into r blocks of lengths ki differing by at most one. For a nonempty subset I let
∑
sI = i∈I ki . Use the identity
Pn =

(−1)|I|+1 P n−sI GsI .

∏

∑

i

I̸=∅

(P ki − Gki ) +

The product has norm at most i dki = O(rnr ), by iterating admissibility a bounded number of
times. In each summand apply Lemma 3 with j = ⌊mini ki /r⌋. Since j + 1 is comparable to n, each
remainder is O(nr (ej+1 /(j + 1))r ) = O(rnr ). The retained terms sum to the asserted polynomial.
Indeed replacing P by G + t∆ makes the first product divisible by tr , so the coefficients below
degree r agree.
∏

5


Lluis Eriksson

Cauchy limits of harmonic means

6 Which signed profiles can occur?
The scaling of the sample size determines the possible limiting shapes. No regular variation
assumption is needed in the next theorem.
Theorem 5. Suppose rn > 0 tends to zero and either Dn /rn or En /rn tends in variation to
L ̸= 0. Then both do, and there are ρ ≥ 0 and real u, w with u2 + w2 > 0 such that
rm
→ c−ρ
rn

b
L(v)

(m/n → c > 0),

b
G(v)

= Ψ(v) = (u + iw sgn v)|v|1+ρ .

(9)

For each fixed p ≥ 1 the first omitted term after degree p − 1 is sharp. In variation,


rn−p L(Sn ) −

p−1
∑



Cn,j  −→ Lp ,

b p = GΨ
b p /p!.
L

(10)

j=0

b G
b and An (v) = n(Pb (v/n)/G(v/n)−1).
b
Proof. Put F = L/
Then An /rn → F uniformly on compact
n equals 1 + r (F (v) + o(1)).
b
b
sets. This is immediate from En . For Dn , the ratio (P (v/n)/G(v/n))
n
Its continuous logarithm fixed at zero is rn (F (v) + o(1)). Dividing by n and exponentiating proves
the assertion. This argument excludes ambiguity from roots of unity.

If m/n → c > 0, then Am (v) = (m/n)An (nv/m). Choose v with F (v) ̸= 0. Evaluating this
identity and also interchanging m, n shows that both rm /rn and its reciprocal have finite limits.
Thus the limit h(c) is positive and
h(c)F (v) = cF (v/c) for every v.
The equation gives continuity and multiplicativity of h. Taking logarithms gives h(c) = c−ρ , and
rn → 0 rules out h(2) > 1 by iteration. The shape follows from conjugate symmetry and F (0) = 0.
The sequential limit implies admissibility by compactness of [1/4, 1], so Theorem 1 transfers either
signed limit to the other.
Take p lengths ki summing to n and differing by at most one. Exactly,
Cn,p
=
rnp

( ) p
n ∏ rk

i

p

i=1

ki rn

·

p

∗ Tki /n

i=1

(

Eki
rki

)

.

The scalar tends to pp(1+ρ) /p!. The convolution tends in variation to (T1/p L)p because L has a
p.
b
density and dilation is continuous in L1 by compact approximation. Its transform is L(v/p)
Equation (9) now gives the formula for Lp , which is nonzero. Apply Theorem 4 at order p + 1.
Applying J∗ gives the full signed expansion for Hn . For each p the error after degree p − 1 therefore
has asymptotic variation norm rnp ∥Lp ∥.

6


Lluis Eriksson

Cauchy limits of harmonic means

7 Realization and arbitrarily slow convergence
Proposition 6. Every profile in (9) occurs for a density f continuous and positive at zero. One
may use rn = n−ρ for ρ > 0 and rn = 1/ log n for ρ = 0, starting at n = 2. Even within symmetric
continuous densities with the same positive value at zero there is no universal rate tending to zero.
Proof. Choose an even smooth function χ between zero and one supported on [−1, 1] and equal
to one on [−1/2, 1/2]. For 0 < δ < 1/4 prescribe
b
Pb (t) = G(t)
+ Bδ (t),

Bδ (t) = χ(t/δ)Ψ(t)ℓ(t),

ℓ(t) =


1

ρ > 0,

1/ log(1/|t|)

ρ = 0.

Use the formula only on the support of the cutoff and set Bδ (0) = 0. This perturbation has
an integrable second weak derivative. Near zero the derivative of the uncut function tends to
zero on both sides. Its second derivative is bounded by a constant times |t|ρ−1 for ρ > 0, or by
1/(|t| log2 (1/|t|)) times a constant for ρ = 0. On δ/2 ≤ |t| ≤ δ, derivatives of the cutoff of orders
one and two cost O(δ −1 ) and O(δ −2 ). Consequently
∥Bδ ∥1 + ∥Bδ′′ ∥1 =


O(δ ρ )

ρ > 0,

O(1/ log(1/δ))

ρ = 0.

The real inverse transform bδ has integral zero. By two integrations by parts, (1 + y 2 )|bδ (y)|
is bounded by this sum divided by 2π, and y 2 bδ (y) → 0 at infinity by Fourier decay. Since
inf y (1 + y 2 )g(y) > 0, taking δ small gives a strictly positive density g + bδ . Its reciprocal density
extends continuously at zero with value a/π.
bn (v)/rn is
Now E
b
G((1
− 1/n)v)χ(v/(nδ))Ψ(v)

ℓ(v/n)
.
ℓ(1/n)

b and its derivative. Indeed in the logarithmic
It converges with its first weak derivative in L2 to GΨ
case the ratio is bounded by 1 + log+ |v| on the support, and its derivative times |v| satisfies the
same bound. All terms are dominated for n ≥ 2 by a polynomial times e−a|v|/2 . Plancherel and
Cauchy Schwarz with weight 1 + y 2 give convergence of the inverse transforms in L1 .

Finally fix b = 0 and any sn ↓ 0. Choose nj ↑ ∞ with snj ≤ 4−j and nj ≥ 2/δ. Replace Bδ by
a small positive constant times
∑
χ(t/δ)
2−j |t|1+1/ log nj .
j≥1

The same inverse bound holds uniformly in the summands since 0δ (1 + q)qtq−1 dt = (1 + q)δ q for
b n (1) ≥ E
bn (1) ≥ C2−j by the
0 < q ≤ 1. The density is symmetric, so (2) holds. At v = 1, D
j
j
binomial formula, with C > 0 independent of j. Thus dn is not O(sn ).
∫

7


Lluis Eriksson

Cauchy limits of harmonic means

8 Local formulae at zero
We now evaluate the test without convolution asymptotics. Let f (x) → c > 0 at zero and assume
|f (x) − c| = O(|x|β ) there, 0 < β ≤ 1. Then B(R) has a finite limit b. Use a = πc, and let q
denote the density of ∆,
q(y) = y

−2

f (1/y) − g(y),

∫ n

M (n) =

y 2 q(y) dy.

−n

The bounds q(y) = O(|y|−2−β ) at infinity and
choice of b. With Kh (z) = h(· − z) − h + zh′ ,
∫

En = n

Khn (y/n)q(y) dy,

∫

yq(y) dy = 0 follow from the Cauchy tail and the

∥Khn (z)∥1 ≤ C min(z 2 , |z|).

(11)

Proposition 7. If 0 < β < 1, then dn = O(n−β ). If also f (±x) = c + d± xβ + o(xβ ) as x ↓ 0,
then in variation
∫ ∞
d+ Kg (z) + d− Kg (−z)
nβ Dn −→
dz.
z 2+β
0
The limit is nonzero unless both coefficients vanish.
Proof. A bounded range of y in (11) contributes O(1/n). In the tails set y = nz. After
multiplication by nβ the norm of the integrand is bounded by C min(z 2 , |z|)|z|−2−β . Apply
b
dominated convergence and Theorem 1. In the transform at v = 1, after division by G(1),
the
real and imaginary parts are respectively d+ + d− and d+ − d− times strictly negative integrals,
with numerators cos z − 1 and sin z − z.
Theorem 8. For β = 1 the following estimate holds in variation,
nDn = 12 M (n)g ′′ + O(1).

(12)

In particular dn = O(1/n) exactly when M (n) is bounded. If f is differentiable at zero, put
d = f ′ (0) − 2bc. Then
′
(13)
nDn = 12 M (n)g ′′ − πd
2 ∂a g + o(1).
Thus nDn converges in variation exactly when M (n) converges, and dn = o(1/n) exactly when
M (n) → 0 and d = 0.
To see (12), subtract 12 z 2 h′′n 1|z|≤1 from Khn (z), calling the result Vn (z). Its norm is O(|z|3 ) for
∫
|z| ≤ 1 and O(|z|) otherwise. Hence n2 Vn (y/n)q(y) dy is bounded, using |q(y)| ≤ C|y|−3 in the
tails. Also M (n) = O(log n) and ∥h′′n − g ′′ ∥1 = O(1/n) by differentiating the rational density in
its parameters. This gives (12) for En . Theorem 1 with rate log(n + 1)/n transfers it to Dn with
additional error O(log2 (n + 1)/n) = o(1) after multiplication by n.

8


Lluis Eriksson

Cauchy limits of harmonic means

9 The critical constant
For differentiable f , expansion at zero gives q(y) = d/y 3 + o(|y|−3 ) at both ends of the line.
In the compensated integral on the preceding page, the range |y| ≤ R contributes OR (1/n)
after multiplication by n2 . Outside this range use y = nz and the integrable majorant
C min(|z|3 , |z|)/|z|3 . Pairing the two signs cancels the subtracted second derivatives. We obtain
n2

∫

Vn (y/n)q(y) dy −→ d

∫ ∞
0

g(· − z) − g(· + z) + 2zg ′
dz
z3

in L1 .

b
After division by G(v)
the transform on the right is
∫ ∞

2id
0

sin(vz) − vz
iπd
dz = −
v|v|.
z3
2

Indeed integration by parts reduces the positive unit frequency integral to − 12 0∞ (1−cos z)z −2 dz =
∫
∫
−π/4. The cosine integral follows by writing z −2 = 0∞ te−tz dt, giving 0∞ (1 + t2 )−1 dt. Since
b
′
∂d
a g = iv|v|G, this proves (13). The two derivatives are nonzero and respectively even and odd
about b, proving the last assertions of Theorem 8.
□
∫

A formula for the distance. When M (n) → M , set z = x − b + ia. The limiting density for
nDn is (πd Re z −3 − M Im z −3 )/π. Substitution x − b = a cot θ yields
lim ndTV (L(Hn ), J∗ G) =
n

1
2πa2

∫ π

|M sin(3θ) + πd cos(3θ)| sin θ dθ.

(14)

0

√
√
2
′′
′′
′
For
√ d = 0 2the value is 3 3|M |/(8πa ), since g changes sign at b ± a/ 3 and ∥g ∥1 = 4 max |g | =
3 3/(2πa ).
Uniform observations. For f = 12 1[−1,1] , b = d = 0 and a = π/2. We have
1
M=
2

∫ (
R

a2
− 1|y|<1
y 2 + a2

)

dy = π 2 /4 − 1.

This gives the constant in the abstract. Symmetry makes the difference of the distribution
functions at zero vanish. Integrating
the signed limit M g ′′ /2 and using inversion therefore gives
√ 2
the Kolmogorov constant 3 3(π − 4)/(16π 3 ) at the same rate 1/n.
When a logarithm survives. If f (±x) = c + d± x + o(x)
√ as x ↓ 0, then2 M (n) = (d+ +
d− ) log n + o(log n). The sharp constant at rate (log n)/n is 3 3|d+ + d− |/(8πa ) by (12). Even
differentiability alone allows a loss. Add ϵ|x|/ log(1/|x|) near zero to the uniform density, for
0 < |x| < 1/4, compensating the mass evenly on 1/2 < |x| < 1. For small positive ϵ this gives
d = 0 and M (n) = 2ϵ log log n + O(1). Equation (13) detects this slower rate as well.

9


Lluis Eriksson

Cauchy limits of harmonic means

10 Exponential rates and the limit of linearization
Admissibility excludes exponential decay. This distinction is essential even for symmetric densities
smooth near zero. The following argument also gives a test for exponential decay directly from
the input.
b
Proposition 9. Let U = {v : Pb (v) ̸= G(v)},
assume P ̸= G, and put τ = inf v∈U |v|. Then
(

= e−aτ ,
lim e1/n
n n

lim d1/n
= max
n
n

)
−aτ

e

, sup |Pb (v)| .

(15)

v∈U

In particular dn decays exponentially exactly when the two transforms agree in a neighbourhood of
zero.
c |. The lower bound
Proof. For any integrable signed density W , one has limn ∥W n ∥1/n = sup |W
is immediate. For smooth compactly supported W the upper bound follows from
(

)

c n ∥2 + ∥(W
c n )′ ∥2 ≤ C∥W
c ∥n−1 (∥W
c ∥2 + n∥(W
c )′ ∥2 ).
∥W n ∥1 ≤ C ∥W
∞

Here the prime on the last transform denotes differentiation in frequency. This uses Plancherel
and the weight 1 + x2 . For general W , take such an approximation V with ∥W − V ∥1 < ϵ.
c | + 2ϵ)k for every k ≥ 0, with a constant depending on V . Expand
Then ∥V k ∥ ≤ Cϵ (sup |W
n
n
c | + 3ϵ.
W = (V + (W − V )) to get the upper root bound sup |W
If τ > 0, choose a smooth even multiplier m in [0, 1] equal to zero on |v| ≤ τ − ϵ and to one
on |v| ≥ τ , with 0 < ϵ < τ . Its inverse transform K is a unit mass plus an integrable function.
Fourier uniqueness gives
P n − Gn = (KP )n − (KG)n ,

∆Gn−1 = ∆(KG)n−1 .

On the transition region the transforms coincide. The preceding root bound and ϵ ↓ 0 give both
upper bounds. When τ = 0 the upper bounds follow from dn ≤ 2, en ≤ 2n.
b
At any fixed v ∈ U the transform gives the lower root bound |G(v)|
for en . For dn it gives
b
max(|Pb (v)|, |G(v)|)
whenever the moduli differ. This suffices if the second supremum in (15)
exceeds e−aτ , or if points with different moduli approach τ from above. Otherwise, by conjugate
b has modulus one, starts at one, and is
symmetry, on some interval [τ, τ + ϵ] the quotient Pb /G
nonconstant on every shorter such interval. A continuous argument starting at zero therefore
reaches π/n or −π/n there for all sufficiently large n. This gives dn ≥ 2e−na(τ +ϵ) . Let ϵ ↓ 0.
Absolute continuity and Fourier decay give sup|v|≥τ |Pb (v)| < 1 when τ > 0.
b
To separate the limits, take b = 0 and add ϵ[χ(t − T ) + χ(t + T )] to G(t)
with the cutoff of Section
7. The inverse addition is a fixed rapidly decreasing function times 2ϵ cos(T y), so small ϵ > 0
works uniformly for T > 2. Its reciprocal density is smooth near zero. At T the new transform
exceeds ϵ, while e−aτ ≤ e−a(T −1) . Taking T large gives a strict gap.

10


Lluis Eriksson

Cauchy limits of harmonic means

11 Scope and verification
What the rate test adds. The finite signed expansion itself has a general antecedent. In
Roos [7, Theorem 2.1], taking all input laws equal to P gives exactly the partial sums of Cn,p
after dilation. That theorem uses a maximum over the degrees of the expansion. At degree n its
quantity ηℓ,0 includes the undamped term ∥P − G∥2 for n > ℓ. It need not tend to zero in this
problem. In (7) only the two actual block errors occur without smoothing. This is what permits
both the converse and the estimates of arbitrary fixed order using only comparable sample sizes.
The proof of (7) and the induction are independent of the Cauchy density. For two laws on any
commutative group with convolution of finite measures, the same argument applies to ∥P n − Gn ∥
and n∥(P − G)Gn−1 ∥ once both tend to zero. Proposition 2 supplies this starting point here. The
proof does not give a pointwise relative error bound when en vanishes or is exceptionally small.
Proposition 9 shows why a general relative assertion would fail.
Independent checks. The estimates above use no numerical approximations. The accompanying
rational calculations test the Stein equation on all states of small product spaces, the block identities
on cyclic groups and the constants in the density formulae. In the table, a block instance counts a
choice of laws, length, split and smoothing index. A higher order instance counts a choice of laws,
length and order.
Calculation
Product states
Higher order instances

Count
425
472

Calculation

Count

Block instances
Rational kernel values

7168
4104

The Lean development proves the block decomposition and quadratic estimate in an abstract
commutative algebra with a rational valued size satisfying stated inequalities. It checks the scalar
induction for rational sequences and a lower bound for the dyadic drift sums. These formal results
do not construct real measures. The analytic passage to limits, Fourier arguments, integrations
and applications to probability are mathematical proofs in this paper.

References
[1] P. Diaconis. Problem 1.05 in Stein’s method and applications in high dimensional statistics. American
Institute of Mathematics, 2018. AIM problem list, Section 1.
[2] A. D. Barbour. Stein’s method for diffusion approximations. Probability Theory and Related Fields 84
(1990), 297 to 322. Article.
[3] P. Chen, I. Nourdin, L. Xu, X. Yang and R. Zhang. Nonintegrable stable approximation by Stein’s
method. arXiv 1903.12315, version 2 (2019), Section 5.
[4] L. de Haan and L. Peng. Exact rates of convergence to a stable law. Journal of the London Mathematical
Society 59 (1999), 1134 to 1152. Article.
[5] N. L. Komarova and I. Rivin. Harmonic mean, random polynomials and stochastic matrices. arXiv
math/0105236, version 2 (2001).
[6] X. Li, L. Xu and H. Yang. Stable central limit theorem in total variation distance. arXiv 2312.04001,
version 1 (2023).
[7] B. Roos. Closeness of convolutions of probability measures. arXiv 0811.0622, version 1 (2008).

11

# Positive vertices in a permutation walk

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2QW2A1XQEM9DDVC4/](https://airr.science/papers/ARR-2026-2QW2A1XQEM9DDVC4/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2QW2A1XQEM9DDVC4/ARR-2026-2QW2A1XQEM9DDVC4-v1.pdf](https://airr.science/papers/ARR-2026-2QW2A1XQEM9DDVC4/ARR-2026-2QW2A1XQEM9DDVC4-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2QW2A1XQEM9DDVC4` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave56
- **AIRR-RATING-1.4 Screening:** 6.10/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262qw2a1xqem9ddvc4.v1](https://n2t.net/ark:/77985/a1arr20262qw2a1xqem9ddvc4.v1)

## How to Cite

> Lluis Eriksson (2026). Positive vertices in a permutation walk. AIRR.SCIENCE, ARR-2026-2QW2A1XQEM9DDVC4 (v1). https://airr.science/papers/ARR-2026-2QW2A1XQEM9DDVC4/

```bibtex
@article{arr_2026_2qw2a1xqem9ddvc4,
  author  = {Lluis Eriksson},
  title   = {{Positive vertices in a permutation walk}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2QW2A1XQEM9DDVC4 (v1)},
  url     = {https://airr.science/papers/ARR-2026-2QW2A1XQEM9DDVC4/},
}
```

## Abstract

We study the strictly positive partial sums of the walk of ascents and descents of a uniform permutation. We compute the leading error in the arcsine approximation to their proportion. On the probability scale the entire quantile curve shifts by a sine divided by the square root of the permutation size. This gives sharp constants for all Wasserstein distances, including infinity. In distance of order one we also compute the next term. The distribution function has a constant leading correction even at points tending to either endpoint, provided their distance in lattice units diverges. The proof conditions a symmetric walk on its exact number of positive sums. Local observations then have a common Rayleigh limit, with a scale determined by the two occupation counts. We prove this conditional result for independent identically distributed symmetric increments with a compactly supported Lipschitz density.

## Full Text

AIRR.SCIENCE · ARR-2026-2QW2A1XQEM9DDVC4 v1 [Mathematics] 19 Dec 2026

Positive vertices in a permutation walk
Lluis Eriksson
Abstract
We study the strictly positive partial sums of the walk of ascents and descents of a
uniform permutation. We compute the leading error in the arcsine approximation to their
proportion. On the probability scale the entire quantile curve shifts by a sine divided by
the square root of the permutation size. This gives sharp constants for all Wasserstein
distances, including infinity. In distance of order one we also compute the next term. The
distribution function has a constant leading correction even at points tending to either
endpoint, provided their distance in lattice units diverges. The proof conditions a symmetric
walk on its exact number of positive sums. Local observations then have a common Rayleigh
limit, with a scale determined by the two occupation counts. We prove this conditional result
for independent identically distributed symmetric increments with a compactly supported
Lipschitz density.

1

A rate question of Diaconis

Let π1 , . . . , πn be a uniform permutation of {1, . . . , n}. Write
S0 = 0,

Sj =

j
X

sgn(πi+1 − πi ),

Vn =

i=1

n−1
X

1{Sj >0} ,

Xn = Vn /n.

j=1

Complementing the ranks gives the convention with descents positive. We take the sum in
AIM Problem 1.1 [1] to run over successive increments. Diaconis asks for convergence to the
arcsine law and its rate. Fang and collaborators [2, Corollary 2.2 and Question 2.3] give the
limit and ask for error bounds for several statistics. We treat the strict occupation statistic at
the uniform parameter.
√
Write Fn for the distribution function of Xn and F (x) = 2 arcsin(
x)/π on [0, 1]. Their
p
left quantiles are Qn and Q(u) = sin2 (πu/2) on (0, 1). Put c = 3/(2π). We use Wp for the
Wasserstein distance between the indicated laws, with the essential supremum convention at
infinity.
Theorem 1. As n → ∞,
sup

√

n{Qn (u) − Q(u)} +

0<u<1

πc
sin(πu) −→ 0,
2

√
πc
n Wp (Fn , F ) −→
∥ sin(πu)∥Lp (0,1)
2

(1 ≤ p ≤ ∞).

(1)
(2)

The Kolmogorov distance is of order n−1/2 . For any sequence x = xn ∈ [0, 1] with n min(x, 1 −
x) → ∞,
√
n{Fn (x) − F (x)} −→ c.
(3)
At zero the corresponding limit is
Theorem 2. With aj = 4
uniforms on (−1/2, 1/2),

p

( )
−j 2j
j

2/π.

and pr the density at zero of the sum of 2r independent

c
β
W1 (Fn , F ) = √ + + O(n−3/2 ),
n n

β=

∞
√
1X
(pr − 3 ar−1 ),
2 r=1

1

−0.7942 < β < −0.7331. (4)


√
p
For example, the leading constants for p = 1, 2, ∞ are c, 3π/4, 3π/8. Equations (1) and
(2) retain these constants if the divisor is changed to n − 1. The second term in (4) uses n.
The distinction between edges and vertices matters here. For n = 3 there are three
permutations with no positive vertex, two with one and one with two. The number of edges
above zero takes only the values zero and two. Tang [5] proved the conjectured discrete arcsine
law for edges, using a modular representation which we recall below. Together with the known
discrete arcsine approximation [2, Theorem 2.4], this already gives an O(1/n) error in W1 for
the edge fraction at even walk lengths. For vertices, the first term of (4) alone also follows by
comparing means and using that approximation. The further issue is to locate the loss in the
distribution, including at the singular ends. Our argument gives the full quantile expansion and
a remainder smaller than the second term for W1 . We do not determine the sharp Kolmogorov
constant.

2

Where a vertex is lost

Generate the ranks by independent uniforms U1 , . . . , Un on (0, 1). Set B1 = U1 and Bi =
{Ui − Ui−1 } for i > 1, using fractional part. Each new value is conditionally uniform given
P
the preceding U ’s, so the Bi are independent uniforms. Set Zi = 1/2 − Bi and Yj = ji=1 Zi .
Counting wraps gives Tang’s identity in centred form
2Yj+1 = Sj + 1 − 2Uj+1 .
Thus S2l−1 > 0 exactly when Tl = Y2l > 0, and S2l > 0 exactly when Tl +Z2l+1 > 1/2. Equalities
P
at the continuous thresholds have probability zero. Put m = ⌊n/2⌋ and Km = m
l=1 1{Tl >0} .
The increments of T are independent with density (1 − |t|)+ and variance 1/6.
Throughout this construction take n ≥ 2. An odd positive vertex accounts for two strictly
positive vertices in its pair unless the walk returns to zero or the second vertex is missing. In
particular
Vn = 2Km − Rn ,
Rn =

m−1
X

0 ≤ Rn ≤ Km ,

(5)
0 ≤ en ≤ 1.

1{0<Tl ≤1/2−Z2l+1 } + en ,

(6)

l=1

For odd n, en is the same indicator at l = m. For even n it is 1{Tm >0} . With n odd the two
edges meeting an odd vertex are above zero precisely when that vertex is positive. Thus for
odd n, 2Km is the edge count in Tang’s theorem.
The classical splitting argument for the law of Sparre Andersen [4] gives
P(Km = i) = ai am−i .

(7)

The next result will describe the loss even under conditioning on one atom of (7). Write L for
the variable with P(L > t) = exp(−t2 ) for t ≥ 0. This normalization gives ELr = Γ(1 + r/2).
Theorem 3. Let (ξl ) be independent copies of a random element and Tl = lk=1 g(ξk ), with
g(ξ1 ) having a symmetric compactly supported Lipschitz density and variance σ 2 > 0. Define
Km as above. For bounded measurable real b vanishing for |x| > C in its first argument put
P

Bm (b) =

m−1
X

Z

b(Tl , ξl+1 ),

Ib =

Eb(x, ξ1 ) dx.
R

l=1

Condition on Km = i, and write j = m − i, s = 1 + min(i, j), h = ij/m for m ≥ 1. As s → ∞,
√
Bm (b)
2 2
√
=⇒
Ib L.
(8)
σ
h
2


The convergence holds jointly for every fixed finite list with the same L and in all moments.
More precisely, for each fixed positive integer r,
( √
)r
(
)
2 2h
r
E[Bm (b) | Km = i] =
Ib Γ(1 + r/2) + Or s(r−1)/2 log2 (2s) ,
(9)
σ
E[|Bm (b)|r | Km = i] ≤ Cr sr/2 .

(10)

Both bounds include the axes. Constants may depend on the law and the observation.
In (6) take ξl+1 = (Z2l+1 , Z2l+2 ) and g the sum of the two coordinates. The interval in the
mark has mean length 1/2, so Ib = 1/2. Hence
√
Rn / 12h =⇒ L given Km = i,
E[Rnr | Km = i] ≤ Cr sr/2
(11)
with the limit taken as s → ∞. The bounded last observation requires no independence. The
Rayleigh shape is consistent with the classical joint Brownian laws for local and occupation
times [3]. The exact lattice conditioning and the regime i/j → 0 or ∞ require more than weak
convergence of the rescaled walk.

3

Two kernels at a moving boundary

We prove Theorem 3 in the general setting of that theorem. Let f be the density of an increment
and fl = f ∗l . Use a pair of formal variables z, w and give a visit to t weight q(t) = z for t > 0
and w otherwise. Let H(x, y) sum the transition densities from x to y over lengths l ≥ 1, with
the l − 1 internal vertices weighted. Let G(x) sum over lengths l ≥ 0 from x with all arrivals
weighted and the terminal point integrated out. Thus H(x, y) = H(y, x) by reversal. Write
[i, j] for taking the coefficient of z i wj . Introduce
A= √

1
√
,
1−z 1−w

D=√

1
√
,
1−z+ 1−w

Aij = ai aj ,

Dij = ai+j − ai+j+1 .

These are the coefficient arrays of A, D respectively, by rationalizing the latter. We use A, D
also as arrays under discrete convolution. Uniformly,
ai ≍ (i + 1)−1/2 ,

Dij =

ai+j
≍ (i + j + 1)−3/2 .
2(i + j + 1)

Lemma 4. We have G(0) = A and, for y in any fixed bounded interval,
√
√
fi+j+1 (0)
2
[i, j]H(0, 0) =
,
[i, j]H(0, y) =
Dij + O(Dij / s).
i+j+1
σ

(12)

(13)

Proof. Sort the increments of a path into two lists in their original order by the sign of the sum
just after the increment. All partial sums of the first list are positive and those of the second
negative. Indeed the lists so far sum to the current height, and only the list of its sign has
changed. Conversely the sign of the combined total identifies the list from which to remove
the last increment. Repeat to recover the path. All nonempty subset sums are nonzero almost
surely. This rearrangement is a permutation of coordinates on each piece and preserves product
density. If Ml is the endpoint measure for l strictly positive partial sums in l steps, M0 = δ0 ,
the endpoint measure with counts i, j is Mi convolved with the reflection of Mj . By symmetry
the generating series of the masses of Ml squares to (1 − z)−1 . This proves (7) and G(0) = A.
For a bridge from zero to zero in l steps, cyclic rotation gives each possible number of
positive internal sums once among the l rotations. The starting heights of the rotations are
the l distinct heights before the final point, except on a set of zero volume in the first l − 1

3


increments. The last increment is minus their sum. Rotation preserves this volume and the
density product, proving the first identity without division by a bridge probability.
We give details of the uniform estimate needed when the counts are very unequal. Write
ml (x) for the density of Ml on x > 0, set it to zero on x < 0, and take the right limit at zero.
We claim
ml (0+) = fl (0)/l,
Lip[0,∞) (ml ) ≤ Cl−3/2
(l ≥ 1).
(14)
The value follows by continuity from the bridge formula with all internal sums positive. For the
other assertion let τ be first entrance into the negative half line from zero and let −U be the
entrance point. Then 0 ≤ U ≤ C, P(τ > k) = ak and P(τ = k) = ak−1 − ak . For x > 0,
ml (x) = fl (x) −

l−1
X

E[1{τ =k} fl−k (x + U )].

k=1

We detail the Fourier bounds used to differentiate this formula. For large l and k ≤ l/2,
fl (0) = (2πlσ 2 )−1/2 + O(l−3/2 ),

∥fl′ ∥∞ ≤ C/l,

′
∥fl′ − fl−k
∥∞ ≤ Ck/l2 ,

∥fl′′ ∥∞ ≤ Cl−3/2 ,

|fl′ (x)| ≤ C min{|x|l−3/2 , l−1/2 /x2 }.
2

Indeed the characteristic function ϕ satisfies ϕ(t) = 1 − σ 2 t2 /2 + O(t4 ) and |ϕ(t)| ≤ e−ct near
zero for some c > 0. Off a neighbourhood of zero its modulus is uniformly below one, and ϕ and
its first two derivatives are O(1/|t|) at infinity by integration by parts. Fourier inversion gives
′ 2
the first line by integrating the Gaussian approximation with error O(lt4 e−c lt ) near zero and
using the factors |t|, t2 for derivatives. For the difference use |1 − ϕk | ≤ Ckt2 . The last bound
follows from evenness and two integrations by parts, since the integral of |(tϕl )′′ | is O(l−1/2 ) by
the same bounds and ϕ′ (t) = O(t) near zero.
P
Consequently r≥1 ess sup0≤u≤C |fr′ (x + u)| is uniformly bounded for x ≥ 0. Split at
r = (1 + x)2 for x ≥ 1 and use Lipschitz continuity for the finitely many small powers. In
the derivative of the subtraction formula the terms k > l/2 thus cost O(l−3/2 ). Pair the
earlier terms with their share of fl′ . Translation costs O(l−3/2 ), and the time difference costs
P
O(l−2 k≤l/2 kP(τ = k)) = O(l−3/2 ). The unpaired mass is O(l−1/2 ). This proves (14) by
absolute continuity on positive intervals.
For y > 0 the arrival at y supplies one additional positive count, so [i, j]H(0, y) is the density
of Mi+1 convolved with reflected Mj at y. Put the translation by y on the factor with the larger
index. Its variation over any bounded displacement is O((i + j + 1)−3/2 ) even across zero by
(14). The other factor has mass O(s−1/2 ). Compare with the limit at 0+ using continuity of
the unweighted final transition. Reflection treats y < 0. Now use the estimate for fl (0) and
Stirling’s formula in (12).
√
Lemma 5. Uniformly for x, y in compact sets, with λ = 2/σ,
√ )
(
[i, j]H(x, y) = λDij + O Dij log(2s)/ s ,
(15)
√
[i, j]G(x) = Aij + O(Aij / s).
(16)
Proof. Set δ = z − w. Shifting a path, including both endpoints of a bridge, across the visits at
zero gives
H(x, y) = H(0, y − x) + δ

Z x

H(0, t)H(0, t + y − x) dt,

(17)

0

G(x) = A + δ

Z x

H(0, t)A dt.

(18)

0

Indeed for each fixed length work in coordinates relative to the starting point. As the shift t
increases, each weighted position crossing zero changes its weight by δ. The density at that
4


crossing factors at the pinned vertex, omitting its weight. The first factor is H(t, 0) = H(0, t)
and the remaining segment begins at zero. This argument integrates the jumps against the
position densities. Simultaneous crossings have zero measure, and negative shifts reverse the
integral.
We detail the coefficient bounds because taking absolute values before using δ would give
√
√
an extra factor of order s. Define Eij = Dij / s, bi = (1 + i)−3/2 . Products of arrays below
are convolutions, with negative indices zero. Direct splitting gives
X

j
X

Euv ≤ C/(u + 1),

j
X

Euv aj−v ≤ Caj /(u + 1),

(19)

v=0

v≥0

(

Duv aj−v ≤ C min

v=0

)
√
j+1
aj
√
.
,
u + 1 (u + 1)3/2

(20)

For the first sum split at v = u. For the second, when u ≥ j, use Euv ≤ Cbu av and av aj−v = 1.
When u < j, use the first sum for v ≤ j/2 and Euv ≤ Cbj au for v > j/2. For (20) use Duv ≤ Cbu
P
if u ≥ j and split at√j/2 otherwise,
using v Duv = au .
√
We have δD = 1 − w − 1 − z and δDA = (1 − z)−1/2 − (1 − w)−1/2 , supported on the
axes. Moreover
|[i, j]δA| ≤ C(bi aj + ai bj ).
P

In fact ai−1 − ai = O(bi ) for i ≥ 1. With (19), the convolution of E against the first term is
P
at most Caj u≤i bi−u /(u + 1) ≤ Caj /(i + 1), by splitting at i/2. The transposed estimate
handles the second term. Applying Lemma 4 in (18) now proves (16).
For (17), write each factor as λD plus a series bounded coefficientwise in modulus by CE.
For the bounds suppose i ≤ j by symmetry, so s = i + 1. The nonconstant coefficients of δD are
dr = ar−1 − ar at (r, 0) and −dr at (0, r) for r ≥ 1. In δD2 the two contributions cancel exactly
for r ≤ i because Dij depends only on the sum. The terms i < r ≤ j/2 are bounded together by
P
P
CDij r>i dr = O(Eij ). For r > j/2 the remaining sum costs at most Cbj v Div = O(Eij ).
With one error factor, it suffices to convolve the absolute axis coefficients with E. In the
first coordinate use
Cbj

i
X

br ai−r ≤ Cbj ai .

r=1

In the second, r ≤ j/2 costs O(Eij ) and r > j/2 costs O(bj /(i + 1)) by (19). Finally in EE at
least one of the two second indices is at least j/2. For that factor Eu,v ≤ Cbj au since u ≤ j.
Thus
(EE)ij ≤ Cbj

i
X

au /(1 + i − u) ≤ CEij log(2s).

u=0

A shift by one from δ changes this bound by at most a constant factor. Inserting these estimates
into (17) proves (15).

4

Conditioning on a single occupation count

We first compute the model convolution exactly.
Lemma 6. For each integer r ≥ 0 and N = i + j,
Cr (i, j) = [i, j]Dr A =

2r Γ(1 + r/2) Γ(i + (r + 1)/2)Γ(j + (r + 1)/2) Γ(N + 1 + r/2)
.
πr!
i! j!
Γ(N + 1 + r)

In particular C1 (i, j) = ai+j+1 . Uniformly Cr (i, j) ≤ C(r)Aij sr/2 , and as s → ∞,
Cr (i, j) = Aij

2r Γ(1 + r/2) r/2
h (1 + Or (1/s)).
r!
5

(21)


r
Proof. For r√ = 0 the
√ identity is immediate. Otherwise write D as the integral of
r−1
t
exp(−t( 1 − z + 1 − w))/(r − 1)! over t > 0. Use twice the elementary Gaussian
integral
√
Z ∞ −ux−t2 /(4x)
e−t u
e
√
√
=
dx (u > 0).
u
πx
0

For example, the right side satisfies the differential equation J ′′ = uJ on t > 0 by integration
√
by parts and has J(0) = 1/ u, J(∞) = 0. Taking coefficients from ezx+wy supplies xi y j /(i!j!)
with nonnegative integrands. Integrating in t supplies 2r−1 Γ(r/2)(xy/(x + y))r/2 before the
factorial divisor. The substitution (x + y, x/(x + y)) gives a gamma and a beta integral, yielding
(21). The uniform bounds follow from the fixed shift gamma ratio estimate Γ(k + α)/Γ(k + β) =
k α−β (1 + O(1/k)) for positive shifts. At zero use the exact finite value.
Lemma 7. For r ≥ 1, the coefficient of a product of r kernels H and one G, at arbitrary
arguments in a fixed compact set, is
λr Cr (i, j) + Or (Aij s(r−1)/2 log2 (2s)).

(22)

The same holds after multiplication by z u wv for nonnegative bounded u, v, allowing dependence
on the bound.
Proof. Both kernels are bounded by constant multiples of their model arrays by Lemma 5.
Replace factors one at a time. For an H error, the remaining convolution is bounded by a
constant times Cr−1 . Taking i ≤ j by symmetry and using (19), the error is bounded by
Cs(r−1)/2 log(2s) aj

i
X
ai−u

u+1
u=0

≤ Cs(r−1)/2 log2 (2s) Aij .

√
For the G error convolve D first with Aij / s, which is bounded by a constant times aj /(i +
1) + ai /(j + 1). For the first term (20) gives
1
C
min
1
+
i−u
u≤i
X

(

)
√
j+1
aj
√
,
≤ CAij log(2s).
u + 1 (u + 1)3/2

Indeed for u ≤ i/2 the first entry gives O(Aij ). For u > i/2 one gets O(Aij log(2 + i) min(1, (j +
1)/(i + 1))), sufficient also when i > j. The second term follows by symmetry. Convolve with
the remaining r − 1 copies of D and apply Lemma 6. Finally bounded shifts change the leading
coefficient relatively by O(1/s) for large s by (21), and for bounded s a missing coefficient is
absorbed by the error.
Proof of Theorem 3. In the expansion of Bm (b)r , sort the distinct times and keep their
multiplicities. Group consecutive marked times into maximal blocks. For a block of length p
with multiplicities r1 , . . . , rp , integrate against
dx0

p
Y

b(xa−1 , ξa )ra dP (ξa ),

xa = xa−1 + g(ξa ).

a=1

Here P is the law of each innovation. Use independent variables for successive blocks and
Q
multiply by the visit weights pa=0 q(xa ). These weights form one monomial of bounded degree.
The measure before weighting has bounded total variation and all positions are in a fixed
compact interval, since the increments have bounded support. The first marked time is at
least one, so attach H(0, x0 ) to the first block. The gap from the end position of each block
to the start of the next has at least one step, hence contributes H between those arguments.
Attach G to the last end position, allowing zero steps. All visits are now weighted exactly once.
6


Coefficient [i, j] selects both the count and the length m = i + j. This calculation just integrates
the independent increments in the unmarked intervals.
For d blocks the resulting contribution is Or (Aij sd/2 ) by the model bound, also after the
bounded shifts. There are finitely many block patterns depending only on r because the gap
lengths have been summed. Only r separate single marks can have d = r. Their ordering gives
r! and each unweighted block has mass Ib . By Lemma 7 the leading term of the moment on the
event is therefore
r!λr Cr (i, j)Ibr .
All errors have the order in (22). Divide by (7) and use Lemma 6 to obtain (9). Applying the
model bound to |b| gives (10). As s → ∞, h ≍ s. The limiting moments determine the law
since L has finite exponential moments of every order. Applying the same argument to linear
combinations proves joint convergence, and polarization gives mixed moments.

5

Crossings and quantiles

We first record the error from replacing the discrete edge law by F . For m ≥ 1, k = ⌊mx⌋ and
s0 = 1 + min(k, m − k),
C
|P(Km /m ≤ x) − F (x)| ≤ √
.
(23)
ms0
p

Indeed, for 0 ≤ x ≤ 1/2 replace am−i by 1/ π(m − i) in the sum (7) at a total cost O(1/m)
by Stirling’s formula. For t ≥ 0, with l = ⌊t⌋,
X

q

ai = (2l + 1)al = 2 t/π + O((1 + t)−1/2 ).

i≤t

The identity telescopes by the ratio of successive
coefficients. Integrate the difference of these
p
cumulative functions by parts against 1/ π(m − t) on [0, mx], including the atom at zero. The
R m/2
terminal term is O((ms0 )−1/2 ) and the derivative term is at most Cm−3/2 0 (1 + t)−1/2 dt =
O(1/m). The continuous integral gives F (x). By symmetry the estimate holds on the other
half, since a single atom at a rounding boundary is O((ms0 )−1/2 ).
Proof of Theorem 1. Write ϵ = n − 2m ∈ {0, 1}. By (5), Xn ≤ Km /m. With y = mx the
additional mass at x is
Fn (x) − P(Km /m ≤ x) =

m−k
X

ak+t am−k−t Pt ,

(24)

t=1

Pt = P{Rn ≥ 2(k + t − y) − ϵx | Km = k + t}.
√
For st = 1 + min(k + t, m − k − t) the summands after multiplication by m are bounded by
√
3/2
C/ st . For t ≥ 3 they are also at most Cst /t4 by (11). Thus for B ≥ 3 the scaled tail with
√
t > B s0 is at most
X (s0 + t)3/2
C
≤ C(B −3 + B −3/2 ).
4
t
√
t>B s
0

√
For t ≤ B s0 and fixed B, st is comparable to s0 when s0 is large. Bounded s0 permits only
√
boundedly many such terms. This proves a uniform O(1/ m) upper bound for (24). The
atom at zero is exactly am because Km ≤ Vn . Together with (23) this proves the Kolmogorov
assertion and the limit at zero.
√
Now take any sequence with s0 → ∞ and put H0 = k(m − k)/m. On 1 ≤ t ≤ B H0 ,
ht = (k + t)(m − k − t)/m satisfies ht /H0 → 1 uniformly. Stirling’s formula yields
p

mH0 ak+t am−k−t −→ 1/π.
7


√
2
Whenever t/ H0 → v in this interval, (11) and continuity yield Pt → e−v /3 . This gives a
2
uniform approximation by e−t /(3H0 ) , since any violating sequence has a subsequence with a
limiting v. As H0 ≍ s0 , the tail estimate and a Riemann sum give
√
Z
√
1 ∞ −v2 /3
3
e
dv = √ .
m{Fn (x) − P(Km /m ≤ x)} −→
π 0
2 π
Equation (3) follows from (23) and n/m → 2.
For inversion, (3) is uniform on compact subintervals of (0, 1), by the sequential formulation.
√
There Fn lies between F + (c ± o(1))/ n. Consequently on compact interior probability intervals
√
Qn lies between Q(u − (c ± o(1))/ n), using slightly larger compact intervals for the distribution
functions. Taylor expansion gives (1) there. Globally, the Kolmogorov bound sandwiches Qn (u)
√
between Q(u ± C/ n) with arguments clipped to [0, 1]. Since Q′ (u) = (π/2) sin(πu) vanishes
at both ends, the scaled difference is uniformly small near them. This proves (1) on the whole
interval. The quantile formula Wp = ∥Qn − Q∥p follows by monotone matching on the line.
Indeed swapping a crossed pair cannot increase the convex power cost or the maximum cost,
and approximation by ordered quantile samples gives the formula for finite p. At infinity the
existence of a coupling with displacement at most d forces both quantiles to differ by at most d
by comparing distribution functions at translated arguments. This proves (2).

How the convention at zero affects the result
The same calculation isolates the effect of ties. Give each zero at times 1 to n − 1 weight
θ ∈ [0, 1] in Vn and denote the resulting fraction by Xn (θ). Its quantiles satisfy (1) with c
replaced by (1 − 2θ)c. When ties receive half weight we have the further bound
W2 (L(Xn (1/2)), F ) = O(n−3/4 log n).

(25)

Indeed a return from below has mark 1{−1/2−Z2l+1 <Tl <0} , with the same integral as the mark
in (6). In 2Km − nXn (θ) the two marks enter with weights 1 − θ and −θ, up to a bounded last
term. Thus (11) holds with limiting variable (1 − 2θ)L and the bound on absolute moments.
In (24) add the contributions for t ≤ 0, with a minus sign and the complementary event, since
these atoms may now move to the right. The tail estimates apply in both directions
with |t| in
√
place of t. On the positive side the limiting integral uses P((1 − 2θ)L > v/ 3) for v > 0, and
on the negative side it subtracts the same expression with the variable negated. At θ = 1/2 one
√
−1/2
may omit |t| ≤ η H0 at scaled cost O(η + H0
) and let η decrease to zero. This proves the
claimed quantile formula by the same inversion.
For (25) the combined mark has integral zero. Equation (9) at r = 2 gives E[(2Km −
√
nXn (1/2))2 ] = O( n log2 n). The coupling with Km /m therefore has the stated cost. Finally
(23) gives W∞ (L(Km /m), F ) = O(1/m). Indeed at the atom k/m both ends of its probability
√
interval are within C/ ms0 of F (k/m), since
p the atom itself has that order. On this interval
and up to F (k/m) the derivative of Q is O( s0 /m) by its endpoint zeros and bounded second
derivative. This proves the bound.

6

A second term from the central return probabilities

Proof of Theorem 2. By (3) there are constants M, n0 such that Fn (x) ≥ F (x) if n ≥ n0 and
n min(x, 1 − x) ≥ M . Otherwise there would be a contradicting sequence with both parameters
diverging. The two remaining intervals have total length O(1/n) and the discrepancy there
is O(n−1/2 ). Integrating the area between the quantile graphs, equivalently between the
distribution functions by Fubini, gives
Z 1

W1 (Fn , F ) =
0

(Fn − F ) dx + O(n−3/2 ) = 21 − EXn + O(n−3/2 ).
8

(26)


Symmetry gives P(Sj > 0) = (1 − P(Sj = 0))/2 and odd times cannot tie. For even times
P(S2l = 0) = P(|Y2l+1 | < 1/2) = pl+1 by convolution with one more uniform. This includes
l = 0. Hence with Mn = ⌈n/2⌉,
Mn
1 X
1
pr .
(27)
−
EX
=
n
2
2n r=1
We give elementary bounds that certify the sign and size of the second term. Fourier inversion
and a comparison with beta integrals give
√

3 ar−1

2r − 1
2
≤ pr =
2r + 1
π

Z ∞(
0

sin t
t

)2r

dt <

√

3 ar−1 .

(28)
2

For the upper bound use (sin t/t)2 ≤ (1+t2 /3)−1 . On 0 < t < π this follows from sin t/t ≤ e−t /6 ,
P
by Euler’s product for sine and l≥1 l−2 = π 2 /6. For t ≥ π use | sin t| ≤ 1. For the lower
√
2
bound on [0, 3] use sin
and square to get 1 − t2 /3 as a lower bound. After
√t/t ≥ 1 − t /6
√
integration this yields 3 Γ(r + 1)/( π Γ(r + 3/2)). The comparison in (28) follows from
Γ(r + 1/2)2 ≤ Γ(r)Γ(r + 1).
√
In particular the absolute tail after M in β is p
at most 3 aM , since ar−1 /(2r) = ar−1 − ar .
P
−1/2 ). Substituting these into
The partial sums satisfy M
r=1 ar−1 = 2M aM = 2 M/π + O(M
(27) and (26) gives (4) for both parities.
For reproducibility, inclusion and exclusion on the cube, or differentiation of the volume
below a given sum, gives
r−1
X
2r
1
(r − l)2r−1 .
(−1)l
pr =
l
(2r − 1)! l=0

(

)

M
19 and b′ = b + 10−19 . Squaring
Set M = 256,
r=1 pr , b = 17320508075688772935/10
√ P =
′
checks b < 3 < b . The finite rational comparisons are

P

−

P
P
7331
7942
<
− b′ (M + 1)aM <
− bM aM < −
.
10000
2
2
10000

The two inner quantities enclose β by the signed tail bound.

References
[1] P. Diaconis. Problem 1.1 in Stein’s method and applications in high dimensional statistics.
American Institute of Mathematics, San Jose, 2018. AIM Problem Lists, steinhd.
[2] X. Fang, H. L. Gan, S. Holmes, H. Huang, E. Peköz, A. Röllin and W. Tang. Arcsine laws for
random walks generated from random permutations with applications to genomics. Journal
of Applied Probability 58 (2021), 851 to 867. doi 10.1017/jpr.2021.14.
[3] I. Karatzas and S. E. Shreve. Trivariate density for Brownian motion, its local and occupation
times, with application to stochastic control. Annals of Probability 12 (1984), 819 to 828.
[4] E. Sparre Andersen. On the number of positive sums of random variables. Scandinavian
Actuarial Journal (1949), 27 to 36.
[5] W. Tang. The occupation time of a random walk generated by the uniform random
permutation. A GPT 6 Astra proof. arXiv 2609.25102 (2026), Theorem 0.1.

9

# Replica overlap in the continuum directed polymer

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1K7Y5FDZY184MVYV/](https://airr.science/papers/ARR-2026-1K7Y5FDZY184MVYV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1K7Y5FDZY184MVYV/ARR-2026-1K7Y5FDZY184MVYV-v1.pdf](https://airr.science/papers/ARR-2026-1K7Y5FDZY184MVYV/ARR-2026-1K7Y5FDZY184MVYV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1K7Y5FDZY184MVYV` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave147v2
- **AIRR-RATING-1.4 Screening:** 6.67/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261k7y5fdzy184mvyv.v1](https://n2t.net/ark:/77985/a1arr20261k7y5fdzy184mvyv.v1)

## How to Cite

> Lluis Eriksson (2026). Replica overlap in the continuum directed polymer. AIRR.SCIENCE, ARR-2026-1K7Y5FDZY184MVYV (v1). https://airr.science/papers/ARR-2026-1K7Y5FDZY184MVYV/

```bibtex
@article{arr_2026_1k7y5fdzy184mvyv,
  author  = {Lluis Eriksson},
  title   = {{Replica overlap in the continuum directed polymer}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1K7Y5FDZY184MVYV (v1)},
  url     = {https://airr.science/papers/ARR-2026-1K7Y5FDZY184MVYV/},
}
```

## Abstract

Two paths sampled independently from the same continuum polymer spend a predictable amount of time in contact. In one space dimension with unit white noise we show that their intersection local time divided by the duration converges to 1/6 in every finite moment, for bridges and for polymers with a free endpoint. This conclusion is conditional on two theorems of a 2026 preprint of Dauvergne and Syed, the down the middle representations of the KPZ sheet and of the Airy sheet, which we quote with their hypotheses in Section 5 and which have not yet been refereed. The main step is a joint localization theorem. At any finite set of distinct interior time fractions, the centered joint density converges to a product of independent random densities built from Bessel processes. Independently of those inputs, we give the conditional law of contact at finite time by a convergent series, compute all moments of the limiting profile, and identify the distribution of the density seen by a typical path. Under the same inputs, any fixed repulsion between replicas reduces the limiting contact rate to zero. An appendix states every machine checked finite identity, with toolchain and axiom audit.

## Full Text

AIRR.SCIENCE · ARR-2026-1K7Y5FDZY184MVYV v1 [Mathematics] 19 Dec 2026

Probability

/

Random media

Replica overlap in the
continuum directed polymer
Lluis Eriksson
Abstract Two paths sampled independently from the same continuum polymer spend
a predictable amount of time in contact. In one space dimension with unit white noise
we show that their intersection local time divided by the duration converges to 1/6 in
every finite moment, for bridges and for polymers with a free endpoint. This conclusion
is conditional on two theorems of a 2026 preprint of Dauvergne and Syed, the down the
middle representations of the KPZ sheet and of the Airy sheet, which we quote with their
hypotheses in Section 5 and which have not yet been refereed. The main step is a joint
localization theorem. At any finite set of distinct interior time fractions, the centered
joint density converges to a product of independent random densities built from Bessel
processes. Independently of those inputs, we give the conditional law of contact at finite
time by a convergent series, compute all moments of the limiting profile, and identify
the distribution of the density seen by a typical path. Under the same inputs, any fixed
repulsion between replicas reduces the limiting contact rate to zero. An appendix states
every machine checked finite identity, with toolchain and axiom audit.

1 Two paths in the same noise
Problem 2.08 of the 2011 AIM workshop on KPZ [1] asks for the distribution of intersection
local time under the quenched polymer measure and for the behavior of replica overlap at
strong and intermediate disorder. Take the stochastic heat equation
∂t Z = 21 ∂xx Z + βZξ,

β ≥ 0,

in the Itô convention on R, driven by space time white noise ξ. Use its fundamental
solution to run a polymer from 0 for time T , ending at 0 or with the end free. Write ⟨·⟩ for
expectation over independent paths X 1 , X 2 , . . . in the given noise and E for expectation
over the noise. Our normalization is occupation per unit of spatial length,
∫ T

Lij
T = lim
ϵ↓0 0

1{|Xsi − Xsj | < ϵ}
ds,
2ϵ

i ̸= j.

(1)

The limit exists in every finite Lp under the joint law. This is proved in Section 4.
Standing hypothesis We write (DS) for the assumption that the two statements quoted
as Input A and Input B in Section 5 hold. Both are theorems of the preprint [7]. Every
result below which uses (DS) says so.
Theorem 1. Assume (DS). Let β depend on T . If β 4 T → ∞, then for fixed m ≥ 2 and
1 ≤ p < ∞,
⟨
p⟩
Lij
1
T
E
max
−
−→ 0.
(2)
1≤i<j≤m β 2 T
6
1


Lluis Eriksson

Replica overlap in the continuum directed polymer

Thus the conditional overlap array converges in probability to a point mass. We use replica
symmetry in this precise sense. No almost sure assertion across environments is made.
Status of the results The article has three layers, and we keep them apart.
First, the results which do not use (DS). These are the density bounds of Section 3, the
series (7) for the conditional law at finite time and its scaling limit at intermediate disorder
in Section 4, the unbounded support statements of Section 13, the moment formula (14),
and the weighted identity (19). They rest on the published literature [2, 3] only.
Second, the results which assume (DS). These are Theorems 1, 2 and 7 and Corollary 6.
The preprint [7] was posted on 22 September 2026. On 18 December 2026 its first version
was still the only one, and that is the version we quote. The companion preprint [8], of
6 February 2026, is used only for the definition and the Gibbs property of the KPZ line
ensemble, both of which go back to published work cited there. Section 5 isolates exactly
what is imported and checks that the two sources use the same lines. If a later version of
[7] changes Input A or Input B, the second layer must be checked again. The first layer is
unaffected.
Third, the machine checked material. Appendix A lists every Lean theorem with its
statement and every exact computation. These concern finite algebra and exact rational
arithmetic. They do not formalize the probabilistic arguments, and no theorem of this
article is claimed to be formally verified.

2 Local densities and the disorder scale
Let Zβ (a, x; b, y) denote the kernel. For 0 < s1 < · · · < sk < T the conditional density ps
of the positions of one path is
ps (x) =

i=0 Zβ (si , xi ; si+1 , xi+1 )

∏k

Zβ (0, 0; T, 0)

,

(s0 , x0 ) = (0, 0),

(sk+1 , xk+1 ) = (T, 0).

(3)

For a free end integrate numerator and denominator separately over the last endpoint. We
use the continuum polymer construction [2]. Moving the terminal point of a bridge adds a
linear function to the paths in law, by shearing the noise. All assertions about overlaps
therefore hold for any deterministic bridge endpoints.
For d > 0 define a two sided process Rd by independent copies on the two halves of the
line of the norm of a three dimensional Brownian motion of coordinate variance rate d,
started at zero. Put
exp(−Rd (x))
rd (x) = ∫
.
R exp(−Rd (y)) dy
A hat on a density translates each marginal median to zero. This removes any ambiguity
about the choice of a center. We use the unique median for strictly positive densities.
Theorem 2. Assume (DS). Take β = 1 and fix 0 < u1 < · · · < uk < 1. As T → ∞, in
distribution in L1 (Rk ),
pbT u =⇒

k
⨂

rb2,i ,

(4)

i=1

with independent copies on the right. For a free end one may append uk+1 = 1, with an
additional independent factor rb1 .
2


Lluis Eriksson

Replica overlap in the continuum directed polymer

Relation to one time localization Das and Zhu [3, Theorems 1.4 and 1.5] prove, for a
single fraction, that the density recentered at its mode converges in law to r2 for a bridge
and to r1 at a free terminal point, uniformly on compact sets. For k = 1, Theorem 2 is the
same limit in the stronger L1 topology with median centering, and our proof of that case
is a different route to their result which depends on (DS). It should not be read as new.
Dunlap, Gu and Li [4, Theorem 1.1] prove that the separation of two replica endpoints at
a free end converges in law after averaging over the noise, with an explicit limiting density.
The new content of Theorem 2 is the case k ≥ 2, namely joint convergence at several times
with independent factors. The difference is quantitative. The first moment E ⟨LT ⟩ /T
∫
involves only the one time quantities E p2s , and is governed by one time information. The
∫
∫
second moment of LT /T is an integral over pairs of fractions of E p2s,t , and p2s,t need not
∫
∫
equal p2s p2t . The densities at different times share noise, and the same paths must be
followed through those times. A finite example in Appendix A has uniform marginals at
two times and joint agreement probability 5/16 in place of the product 1/4. Concentration
in (2) needs the value 1/36 at k = 2, which is exactly independence of the two limiting
profiles.
Gu and Komorowski [5] prove a central limit theorem for an integral of endpoint
expectations with a varying horizon in spatially smooth disorder. They distinguish the
fixed horizon observable in their equation (1.6). Our paths keep the full horizon and have
equal temperatures. For temperature chaos see [6], which is not used in any proof here. In
other settings, Bates and Chatterjee [11] and Bates [12] obtain localization around finitely
many paths.
Relation to the physics literature and to Problem 2.08 Parisi [13] studied directed
polymers on a lattice by replica computations, which are not rigorous, and suggested
on p. 1603 that the overlap has a single limiting atom at zero coupling, together with a
discontinuous response to a coupling between replicas. Theorems 1 and 7 are statements
of this type for the continuum model in one space dimension, proved under (DS). They
say nothing about lattice models and are not a derivation of the replica computation.
As for Problem 2.08, formula (7) describes the conditional law of the intersection local
time at every finite time without any hypothesis, and Theorem 1 answers the question of
concentration at strong disorder under (DS). We do not claim more than this.
√
Intermediate disorder If βT 1/4 → b < ∞, the natural scale in (1) is T . Section 4 gives
a series for the limiting conditional law. Its support is unbounded, even for a fixed typical
noise sample. The extensive normalization alone would miss this behavior.

3 Density estimates on short intervals
Write gt for the standard heat kernel and W = Zβ /gb−a (y − x) on (a, x; b, y). For every
fixed D, B < ∞ and q > 0 we have
sup

0<b−a≤D, 0≤β≤B, x,y∈R

E(W q + W −q ) < ∞.

(5)

Indeed the law of W depends only on β(b − a)1/4 , by shear and scaling [2, Theorem 3.1].
The upper end of this parameter range has all moments of both signs by [3, Proposition
2.8(b)] applied at a fixed positive
time. Smaller parameters are obtained by conditioning.
√
2
Replace the noise by ρξ + 1 − ρ ξ ′ for independent ξ ′ and 0 ≤ ρ ≤ 1. In the normalized
3


Lluis Eriksson

Replica overlap in the continuum directed polymer

chaos series each term of degree j acquires ρj after conditional expectation given ξ. Hence
W at the parameter reduced by the factor ρ is a conditional expectation of a copy of W at
the upper end. The functions w 7→ wq for q ≥ 1 and w 7→ w−q for every q > 0 are convex
on (0, ∞), so conditional Jensen bounds their expectations by the values at the upper end.
The remaining case is W q with 0 < q < 1. There EW q ≤ (EW )q = 1 by Jensen for the
concave power, since EW = 1. This proves (5) for all q > 0.
Lemma 3. For a fixed number k of interior times let
DT (s) =

k
∏

(1 ∧ (si+1 − si ))−1/2 .

i=0

For T ≥ 1, bounded β and integers q ≥ 2,
∫

E

Rk

pqs ≤ Ck,q,B DT (s)q−1 .

(6)

In particular the bound is uniform for separated times far from the ends.
Proof Join successive observations into a group when their gap is at most one. Surround
each group by an interval extending a third of a unit past its extreme observations, clipped
to [0, T ]. These intervals are disjoint, of length at most k + 1. Let E be the sigma field of
the noise outside these time intervals. If the inside kernels are replaced by heat kernels, (3)
defines a reference probability ν on the vector a of path positions at the endpoints of the
intervals, including a free final endpoint when relevant. The measure ν is E measurable.
Given a, let ha be the density of the observations under independent Brownian bridges
across the intervals. Inside an interval of length ℓ its supremum is bounded by
j
√ ∏
−1/2
(2π)−j/2 ℓ di ,
i=0

where j is the observation count and di are the gaps including the margins. This follows
by completing squares, uniformly in the two endpoint values. Consequently supa,x ha (x) ≤
Ck DT (s).
Let Va be the product of the ratios W over the whole intervals, with endpoints a, and let
Ua,x be the product of the ratios W over all the pieces into which the observations divide
the intervals. Splitting each inside kernel as heat kernel times W in (3) gives the exact
formula
N (x)
ps (x) =
,
D

N (x) =

∫

ha (x)Ua,x dν(a),

D=

∫

Va dν(a).

Write E′ and ∥·∥r for conditional expectation and conditional Lr norm given E. For fixed
a and x the factors of Ua,x and of Va come from disjoint time intervals of length at most
k + 1. They are independent of each other and of E. There are at most 2k + 1 factors.
By (5) and Hölder there is a constant C depending only on k, q, B with ∥Ua,x ∥2q ≤ C and
E′ Va−2q ≤ C, uniformly in a and x.
Minkowski’s integral inequality for the probability measure ν gives
∥N (x)∥2q ≤

∫

ha (x)∥Ua,x ∥2q dν(a) ≤ C h̄(x),

h̄(x) =

∫

ha (x) dν(a).

4


Lluis Eriksson

Replica overlap in the continuum directed polymer

Jensen for the convex function w 7→ w−2q gives D−2q ≤
the Cauchy Schwarz inequality,
)1/2 (

(

E′ ps (x)q ≤ E′ N (x)2q

E′ D−2q

)1/2

∫

Va−2q dν(a), so E′ D−2q ≤ C. By

≤ C q+1/2 h̄(x)q .

The function h̄ is a probability density on Rk , being a mixture of the probability densities
ha , and sup h̄ ≤ supa,x ha ≤ Ck DT (s). Therefore
∫

h̄ dx ≤ (sup h̄)
q

Rk

q−1

∫

)q−1

(

Rk

h̄ dx ≤ Ck DT (s)

.

Integrate the previous display over x and take expectations. This proves (6).

□

4 The conditional distribution at finite time
Set L = L12
T and write A0 = 1. The law is specified by the entire transform
⟨

e

zL

⟩

=

∑

k

z Ak ,

k≥0

Ak =

∫

∫

0<s1 <···<sk <T

Rk

ps (x)2 dx ds.

(7)

This expression uses only a single realization of the stochastic heat kernel. Nothing in this
section uses (DS).
Construction In a mixed moment of k approximations from (1), order the times. The
integrand for a given ordering is the inner product of ps and its convolution with a product
∫
of probability densities on small intervals. It is at most p2s and converges to that value
by continuity of translation in L2 . The majorant has finite integral almost surely and
in expectation by (6) and the simplex integral for powers −1/2. For T < 1 the same
argument works with constants depending on T . Expanding even powers of differences
proves the Cauchy property at every
⟨ ⟩even order, conditionally almost surely and under
the joint law. This gives (1) and Lk = k!Ak .
Convergence for all z Multiply Ak by the square of the denominator in (3) and take
expectation. Each of the k + 1 kernels contributes at most a fixed constant times the
squared heat kernel, by independence and (5). For a free end the last integrated kernel
has bounded second moment by Jensen. The spatial integral of the squared Brownian
observation density is bounded by its supremum. The simplex integral then gives, for fixed
T, β and denominator Z,
E[Z 2 Ak ] ≤ C k+1 /Γ((k + 1)/2).
∏ −1/2

Here the bridge integral of di √is T (k−1)/2 π (k+1)/2 /Γ((k + 1)/2), and for a free end a
missing final factor costs at most T . Sum at positive integers, use Z > 0 and apply
monotone convergence and then absolute convergence.
√
Scaling Under Brownian rescaling the conditional law of L/ T as a random measure
has the law given by (7) at duration one and strength b = βT 1/4 . It varies continuously
in distribution with b. Indeed on common unit noise each fixed kernel is continuous
in the strength in L2 by its orthogonal series, uniformly dominated in that norm on
compact strength ranges after division by g. For fixed k, integrate the squared numerator
using this convergence, (5), and the same Brownian majorant. This gives L1 continuity
5


Lluis Eriksson

Replica overlap in the continuum directed polymer

before division. The tail bound above is uniform on compact strength ranges. Division
by the positive squared denominator yields convergence in probability of characteristic
functions, locally uniformly, hence weak convergence of the random laws in probability in
this coupling.
For example, at b = 0 the two unit time densities of L on r > 0 are 2re−r for a bridge
2 √
and 2e−r / π for a free end. Section 17 derives both and gives a check at every b using a
change of environment measure. Section 13 proves nondegeneracy.
2

5 Imported statements and their normalization
This section lists what the proof of Theorem 2 takes from [7] and [8]. Quotations
reproduce the wording and the formulas of the first arXiv versions. The only alterations
are typographic. Compound words which the sources join by a hyphen are printed here as
separate words, and the equation numbers of the sources are kept in parentheses.
Definitions used in the quotations From [7, Section 1.1]. For continuous functions
f = (fi : R → R, i ∈ Z), x ≤ y and m ≥ n, a path π from (x, m) to (y, n) is a nonincreasing
cadlag function from [x, y] to {n, . . . , m}. With ti = inf{t ∈ [x, y] : π(t) ≤ i} its length
and the last passage value are
∥π∥f =

m
∑

fi (ti−1 ) − fi (ti ),

f [(x, m) → (y, n)] = sup∥π∥f .
π

i=n

From [7, Section 3.1]. For continuous g = (gi : R → (0, ∞), i ∈ Z), with jump times
x = tm ≤ · · · ≤ tn−1 = y defined in the same way, the weight of a path and the partition
function are
g(π) =

m
∏
gi (ti−1 )
i=n

gi (ti )

,

g{(x, m) → (y, n)} =

∫

g(π) dµ(π),

where µ is Lebesgue measure on the set of possible jump times in Rm−n . From [7, Section
3]. The stochastic heat equation is ∂t Z = 12 ∂x2 Z + Zξ, its Green’s function is Z(x, s; y, t)
with Z(x, s; ·, s) = δx , the SH sheet at time t is Z t (x, y) = Z(x, 0; y, t), and the KPZ sheet
is its logarithm. This is our kernel at β = 1.
Input A [7, Theorem 1.4].
Let {Hn(t) }n∈N be the KPZ line ensemble (normalized with the homogeneous Gibbs
property), and let H(t) (x, y) be the KPZ sheet (see Section 3 for precise definitions).
Let
(t)
(t)
Zn(t) = eHn ,
M (t) (x, y) = eH (x,y)
denote the corresponding stochastic heat (SH) line ensemble and SH sheet. Then
there exists a coupling between the SH line ensemble and the SH sheet such that,
for every x, y ≥ 0,
M (t) (x, y) =

∑

(t)

Z̃ (t) {(0, k) → (x, 1)} · Zk (0) · Z (t) {(0, k) → (y, 1)},

(1.3)

k∈N

where Z̃n(t) (x) = Zn(t) (−x), and Z (t) {(· · · ) → (· · · )} denotes a partition function
across the SH line ensemble.
6


Lluis Eriksson

Replica overlap in the continuum directed polymer

The hypotheses are t > 0 fixed and x, y ≥ 0. The identity holds for all such x, y
simultaneously, since [7, Theorem 3.2], of which this is the one path case, is stated for
every pair of ordered vectors with nonnegative first entries. The same theorem specifies
the lines: for x ≥ 0,
M t (0n , xn )
Zn(t) (x) = ((n − 1)!)2 t n−1 n−1 ,
M (0 , x )
with the mirror formula M t (|x|n , 0n )/M t (|x|n−1 , 0n−1 ) for x < 0. Here xn = (x, . . . , x),
M t (00 , x0 ) = 1, and M t (x, y) = K t (x, y)/(∆(x)∆(y)) is the extended SH sheet, with ∆
the Vandermonde product and K t the multi path kernel of Input C.
Input B [7, Theorem 1.1].
Let B = (B1 , . . . , Bn ) be a family of independent two sided Brownian motions, and
define
(

)

Sn (x, y) = n−1/3 B[(2xn2/3 , n) → (n + 2yn2/3 , 1)] − 2n − 2(y − x)n2/3 .
Then Sn converges in law, in the uniform on compact topology, to a limit S,
called the Airy sheet. The law of S is uniquely characterized by the following two
properties:
d

(Stationarity) For all c ∈ R, S(· + c, · + c) = S(·, ·).
(Down the middle isometry) S can be coupled to a parabolic Airy line ensemble A
so that for all x, y ≥ 0:
S(x, y) = max Ã[(0, k) → (x, 1)] + Ak (0) + A[(0, k) → (y, 1)].
k∈N

(1.2)

Here Ã is a simple reflection of A, Ãi (x) := Ai (−x), and the maximum above is
almost surely attained for all x, y ≥ 0.
In [7] the parabolic Airy line ensemble is ordered as A1 > A2 > · · · and x 7→ A(x) + x2 is
stationary. We use from Input B only the second property, in the following form. If A
is any parabolic Airy line ensemble, the right side of (1.2) defines a random function on
[0, ∞)2 which has the law of the Airy sheet there, is continuous, and whose maximum is
attained at all points simultaneously, almost surely.
Input C The two path determinant. This input is published. For ordered pairs x1 < x2
and y1 < y2 the two path kernel of the multi layer stochastic heat equation satisfies
(

)2

K t (x, y) = det K t (xi , yj )

i,j=1

,

which is the case k = 2 of O’Connell and Warren [15, Theorem 5.3], quoted as (3.8) in
[7]. By Lun and Warren [16, Theorem 1.3], quoted as Lemma 3.1 in [7], the ratio M t has
almost surely a continuous and strictly positive extension to all weakly ordered vectors. We
use only the consequence that the two by two minor of the one path kernel is nonnegative.
Input D The line ensemble and its Gibbs property. From [8, Definitions 2.2 and 2.3
and Theorem 2.6]. The KPZ line ensemble H(t) at time t is the limit of the recentered
O’Connell Yor line ensembles in [8, (2.7) and (2.8)]. It has the Brownian Gibbs property
with Hamiltonian ex . That is, for indices k1 ≤ k2 and an interval [a, b], conditionally
on everything outside, the lines k1 , . . . , k2 on [a, b] are independent standard Brownian
7


Lluis Eriksson

Replica overlap in the continuum directed polymer

bridges between their endpoint values, reweighted by the normalized Boltzmann factor
exp

{

−

∫ b
k2
∑
i=k1 −1 a

}

exp{Hi+1 (s) − Hi (s)} ds ,

where the term with i = 0 is omitted. Moreover x 7→ Hn(t) (x) + x2 /(2t) is stationary. These
facts are due to Corwin and Hammond and to Nica, as recalled in [8] after Theorem 2.6.
The shift [8, Remark 2.7] records that a second convention exists.
Note that our definition of the KPZ line ensemble as the scaling limit of the line
ensembles Ht,N coincides with that of [Nic21] and the originally published version
of [CH16]. However, in the most recent arXiv version of [CH16], the KPZ line
ensemble was redefined as the scaling limit H̃t of the line ensembles H̃t,N , given
(

)

H̃nt,N (x) = Hnt,N (x) − log t1−n (n − 1)! .

(2.9)
(

)

The scaling limits differ by the line index dependent shift log t1−n (n − 1)! . The
advantage of working with H̃t is that it yields a simpler connection to the multi
layer stochastic heat equation due to (1.6). However, introducing the line index
dependent shift does not preserve the H Brownian Gibbs property with H(x) = ex
and instead results in a line ensemble with a Gibbs property with a vector of
Hamiltonians of changing strength from line to line.
(

)

(

)

t
Equation (1.6) of [8] reads Hn(t) = log Znt /Zn−1
+ log t1−n (n − 1)! , where Znt (x) is the
n layer partition function, equal to p(t, x)n times the Wick exponential chaos series over n
nonintersecting Brownian bridges from 0 to x [8, (1.5)], and p is the Gaussian kernel.

Lemma N. The lines log Zn(t) of Input A are the lines Hn(t) of Input D. In particular
the lines which appear in the representation (1.3) are exactly the lines which satisfy the
homogeneous Gibbs property, and both include the term log(t1−n (n − 1)!) relative to the
t
multi layer convention log(Znt /Zn−1
).
Proof The assertion is made in [7] itself, in the words of Input A and in [7, Section 3],
where the two ensembles are defined simultaneously and the equivalence with the scaling
limit definition is attributed to Nica. We verify that the constants agree with (1.6) of [8],
so that the two preprints cannot be using lines which differ by a shift.
Let x ≥ 0 and let x = ϵ(a1 , . . . , an ) and y = xn + ϵ(b1 , . . . , bn ) with fixed strictly increasing
a and b. The kernel in [7, (3.6) and (3.7)] is K t (x, y) = p∗n (t, x, y) times a chaos series
which, by the continuity in Input C and the definition of the multi layer partition function
in [15], converges as ϵ → 0 to the series in [8, (1.5)]. Here p∗n = det(p(t, xi −yj )). Expanding
the squares,
p(t, yj − xi ) = p(t, x) ϕi ψj exp{ϵ2 ai bj /t},
with factors ϕi , ψj which depend on one index only and tend to one. The determinant of
∏n−1
exp{ϵ2 ai bj /t} is asymptotic to ∆(ϵa)∆(ϵb) t−n(n−1)/2 / j=1
j!, by the standard expansion
of such a determinant at small argument. For x = 0 this evaluation is displayed in [7] in
the proof of Corollary 3.20. Dividing by the Vandermonde products gives
M (0 , x
t

n

n

t−n(n−1)/2
t
) = Zn (x) ∏n−1 .
j=1 j!
8


Lluis Eriksson

Replica overlap in the continuum directed polymer

t
The ratio for n and n − 1 is (Znt /Zn−1
) t−(n−1) /(n − 1)!. Multiplying by the factor ((n − 1)!)2
of Input A gives
Z t (x) 1−n
Zn(t) (x) = t n
t (n − 1)!,
Zn−1 (x)

whose logarithm is the right side of (1.6). The factorial identity used here is the Lean
theorem shiftFactor of Appendix A. The case x < 0 is the mirror image.
□
What is and is not checked Lemma N is a consistency check between the sources. It
does not prove Input A or Input B. The proof of Input A in [7] occupies its Section 3 and
uses a tail bound from [8, Theorem 1.1]. We have read these arguments but an independent
verification is beyond the scope of this article, and we do not claim one.

6 Representing the noise between observations
We now begin the proof of (4). Put β = 1, λ = (T /2)1/3 and S = 2λ2 . Restrict the
scaled positions to a compact interval and translate all spatial coordinates, fixed ends
included, so it lies in (0, ∞). We use stationarity under common translations. The
observation times divide [0, T ] into slabs. For a slab of length aT , denote its kernel in
scaled space by KT (x, y), with physical arguments Sx, Sy. Suppress the slab index. The
kernels of distinct slabs are independent. For each slab take the coupling of Input A with
(aT )
t = aT , independently over slabs, and write Hj = Hj . Put Hj− (x) = Hj (−Sx) and
Hj+ (y) = Hj (Sy). For either sign define
U1± (x) = 1,

Uj± (x) =

j−1
∏

∫

0<vj−1 <···<v1 <x i=1

±
exp{Hi+1
(vi ) − Hi± (vi )} S dvi .

Then, as processes on the positive quadrant,
−

+

KT (x, y) = eH1 (x)+H1 (y)

∑

e−Hj (0) Uj− (x)Uj+ (y).

(8)

j≥1

Derivation of (8) from Input A In the partition function Z{(0, j) → (y, 1)} the path
occupies line i between the jump times ti ≤ ti−1 , with tj = 0 and t0 = y. Its weight is
j
∏
i=1

exp{Hi (ti−1 ) − Hi (ti )} = exp{H1 (y) − Hj (0)}

j−1
∏

exp{Hi+1 (ti ) − Hi (ti )},

i=1

by collecting the two terms at each jump time. Integration over 0 ≤ tj−1 ≤ · · · ≤ t1 ≤ y
+
in physical units, followed by the substitution ti = Svi , gives eH1 (y)−Hj (0) Uj+ (y) in scaled
−
units. The reflected half gives eH1 (x)−Hj (0) Uj− (x). Multiplying the two halves by the central
weight eHj (0) of (1.3) gives the term of index j in (8). The two halves of one slab belong
to the same ensemble. The sheet in (1.3) is the kernel Z(x, 0; y, t) in a particular coupling
with the lines. Only its law as a process on the quadrant matters, because the density (3)
restricted to the translated box is a function of the slab kernels on the quadrant.
The Gibbs weight in scaled variables Write hT,j (x) = (Hj (Sx) + aT /24)/λ and kT =
(log KT + aT /24)/λ. Physical Brownian bridges of unit rate become, after this scaling,
bridges of variance rate S/λ2 = 2. By Input D with k1 = 1 and k2 = m, the Gibbs weight
9


Lluis Eriksson

Replica overlap in the continuum directed polymer

on a fixed interval for the top m curves is proportional to
⎧
⎨

m ∫
∑

⎩

j=1

exp −S

exp{λ(hT,j+1 − hT,j )}

⎫
⎬

(9)

⎭

relative to independent bridges of rate two, with curve m + 1 fixed. The factor S is the
Jacobian of the spatial scaling.
Consistency of (8) and (9) Formula (8) is Input A and formula (9) is Input D. By
Lemma N they concern the same lines Hj . Explicitly, in both formulas the line of index j
aT
equals the multi layer ratio log(ZjaT /Zj−1
) plus log((aT )1−j (j − 1)!). Had one used the
lines without this term in (8), the summand of index j would be multiplied by a power of
aT and a factorial. Had one used them in (9), the exponential interaction would acquire
coefficients which depend on the line. Neither occurs.
Scaling facts The line ensemble hT,· tends on compact sets, for every fixed number of lines,
to hj (x) = a1/3 Aj (x/a2/3 ) for the parabolic Airy ensemble [9, Theorem 1.8], [3, Proposition
2.7]. For a fixed line index the term log((aT )1−j (j − 1)!) is of order log T and disappears
after division by λ, so this limit holds in either convention. The limiting lines are strictly
ordered and have the Brownian Gibbs property with hard avoidance and bridges of rate
two [14]. Wu [10, Theorem 1.7] gives the corresponding sheet limit a1/3 S(x/a2/3 , y/a2/3 )
for kT , uniformly on compact sets. Both limits use the parabola −x2 /a for a section from
zero. For the limit, S = 21/3 T 2/3 and 1/λ = 21/3 T −1/3 , in agreement with [10, (1.8)]. In
particular S/λ2 = 2.

7 The limiting sheet and a maximizing position
The sheet is a function of the lines Consider any joint subsequential limit in law of the
scaled curves and the scaled sheet of one slab. Such limits exist since both families are
tight. Call the limits h and k. Define on the positive quadrant
k ◦ (x, y) = sup h̃[(0, j) → (x, 1)] + hj (0) + h[(0, j) → (y, 1)],
j≥1

h̃i (x) = hi (−x),

in the notation of Section 5. We claim k = k ◦ almost surely.
By the Skorokhod representation take the convergence to be almost sure, uniformly on
compact sets, for each line and for the sheet. Fix j and a point (x, y). All terms of (8)
are positive, so KT is at least its term of index j. In that term the ordered integrals are
integrals of exp{λ ·} of functions which converge uniformly on the compact simplex, by
the telescoping identity of Section 6 written in scaled lines. The volume factors are powers
of S with exponent at most 2j − 2, and log S = o(λ). By the Laplace principle, 1/λ times
the logarithm of the term, centered by aT /24, converges to the summand of index j in
k ◦ (x, y). Hence k(x, y) ≥ k ◦ (x, y) for all j and all points of a countable dense set, almost
surely. This uses convergence of each fixed line and positivity. It needs no estimate on the
tail of the series in (8).
By Input B and Brownian scaling, k ◦ has the law of a1/3 S(x/a2/3 , y/a2/3 ) on the quadrant,
which is the law of k by the sheet limit of Section 6. It is continuous and its supremum is
attained simultaneously at all points. At each fixed point, k − k ◦ is a nonnegative random
variable whose two terms have the same law with finite mean, since the one point law of
10


Lluis Eriksson

Replica overlap in the continuum directed polymer

the Airy sheet is a shifted GUE Tracy Widom law. A nonnegative variable with mean
zero vanishes. Thus k = k ◦ on the dense set, and everywhere by continuity of both sides.
In particular the limiting sheet of each slab is a measurable function of its limiting lines,
and the whole family converges jointly, with independent slabs.
Increasing differences Each sheet has increasing differences. For r ≤ x and v ≤ b,
(10)

k(r, b) − k(x, b) ≤ k(r, v) − k(x, v).

Indeed KT (r, v)KT (x, b) ≥ KT (r, b)KT (x, v) by Input C, and we pass to the scaled
logarithmic limit. Also k(x, v) − h1 (−x) is nondecreasing in x by (8), since Uj− is
nondecreasing, with the corresponding assertion in the second coordinate. These statements
hold simultaneously for all arguments by continuity.
A coordinate of a maximum On a product of intervals [l, b], 0 < l < b, maximize the
sum Φ of the limiting sheets between successive observations, fixing prescribed endpoints
in [l, b]. Include the terminal position among the variables for a free end. At one variable
x write A1 , A2 , . . . for the limiting lines of one incident slab, read outwards from zero on
the half which carries this variable. Write B1 , B2 , . . . for the lines of the other incident slab
on its half which carries this variable, or take B1 to be the zero function when there is no
other slab. For a variable incident to two slabs we allow either choice of the first one. Set
P = A1 + B1 ,

Q = A2 + B1 .

Let C(x) be the sum of the incident sheets with every opposite argument set to b. Suppose x
is the coordinate of a maximizer of Φ, the other coordinates being held at their maximizing
values. By (10) the difference C(r) − C(x) is at most the corresponding difference of Φ
for r ≤ x. Extending attaining paths along the top lines shows that the difference of Φ
between z ≥ x and x is at least P (z) − P (x). Therefore
C(r) ≤ C(x) (l ≤ r ≤ x),

P (z) ≤ P (x) (x ≤ z ≤ b).

(11)

We next show that Q must rise strictly to the right of such an x. This extra rise is useful
because a path arriving on line two can delay its jump to line one. Were the jump at x,
the gain from such a delay would be precisely the rise of Q. The third line and all higher
indices drop out of this comparison.

8 A Brownian cone at a record
Lemma 4. Almost surely, at every point x ∈ (l, b) satisfying (11), there is a z ∈ (x, b)
with Q(z) > Q(x).
The proof compares two laws. The set of left records of C is small under the true law.
The event that P and Q both stay below their current values is unlikely under a Brownian
reference law. We must test for records in a way which is adapted under the reference
law. We give the argument in seven steps. Fix η > 0 with 4η < b − l, and let δ < η be the
mesh size, with cells [s, t], t = s + δ, of a deterministic mesh.
Step 1. The sigma fields Let G be generated by the following limiting data: all lines of
the incident ensembles on their opposite halves, including the values at zero; the lines Aj
for j ≥ 3 and Bj for j ≥ 2 on [0, ∞); and A1 , A2 , B1 on [0, l] ∪ [b + η, ∞). For l ≤ r ≤ b let
(

)

Fr = G ∨ σ A1 (u), A2 (u), B1 (u) : l ≤ u ≤ r .
11


Lluis Eriksson

Replica overlap in the continuum directed polymer

When there is no second slab, delete all mention of B.
Step 2. The reference law and absolute continuity The two incident ensembles are
independent. By the Brownian Gibbs property, conditionally on G the pair (A1 , A2 ) on
[l, b + η] consists of two independent Brownian bridges of rate two between the values given
at l and at b + η, conditioned on the event A1 > A2 > A3 on that interval. Independently,
B1 is a bridge of rate two conditioned on B1 > B2 . The endpoint values are strictly
ordered almost surely, so these events have positive conditional probability πG under the
unconditioned bridges. Hence the conditional law has density at most 1/πG relative to
three independent bridges. The restriction to [l, b] of a bridge of rate two on [l, b + η] from
α to ω has, relative to Brownian motion of rate two started from α, the density
g2η (ω − w(b))
w 7−→
≤
g2(b+η−l) (ω − α)

s

b+η−l
(ω − α)2
exp
.
η
4(b + η − l)
{

}

This is finite because the reference bridge ends at b + η, strictly beyond b. Let µG denote
the law of three independent Brownian motions of rate two on [l, b] started from the values
of A1 , A2 , B1 at l, and νG the true conditional law of (A1 , A2 , B1 ) on [l, b] given G. We
have shown
dνG
νG ≪ µG ,
= f G ≤ cG < ∞
dµG
for almost every value of the conditioning, with cG a G measurable constant. Under µG
the increments of (A1 , A2 , B1 ) after time r are Brownian and independent of Fr . We call
µG the reference law. All the data in G, including the entire history up to l, are kept fixed
under this change of law.
Step 3. The record test is adapted By Section 7, under the true law
C(r) = sup{. . .}A + sup{. . .}B ,
j

j

where each brace is the expression of k ◦ for the corresponding ensemble with the variable
argument r and the opposite argument b. The last passage value from (0, j) to (r, 1) on
the variable half involves the lines of index at most j on [0, r] only. The opposite half
enters up to b only, together with the central values. Therefore each brace at argument
r ∈ [l, b] is a measurable function of the data in G and of the paths A1 , A2 , B1 on [l, r].
Use this same function to define C(r) ∈ (−∞, ∞] for arbitrary continuous paths. Then
C(r) is Fr measurable under both laws, and under νG it is the true continuous process.
Fix a countable dense set D ⊂ [l, b] containing all mesh points. Call a cell [s, t] eligible if
sup C = sup C.

D∩[s,t]

D∩[l,t]

This event belongs to Ft . It is decided at the right end of the cell. Under the true law C
is continuous, so the cell is eligible exactly when max[s,t] C = max[l,t] C. In particular a
cell which contains a point x with C(r) ≤ C(x) for all l ≤ r ≤ x is eligible.
The opposite arguments of C were fixed at b before revealing the curves. Using a maximizing
neighbor there instead would let future increments enter the test. The price for fixing
them is only the one sided comparison (10), which is what gave the first half of (11).
Step 4. Few eligible cells under the true law Let Nδ be the number of eligible cells
[s, t] with s ≥ l + η. We claim P(Nδ > δ −5/8 ) → 0 as δ → 0.
12


Lluis Eriksson

Replica overlap in the continuum directed polymer

By Step 2 applied to the top line alone, the law of A1 − A1 (l) on [l, b] is a mixture of laws
absolutely continuous with respect to Brownian motion of rate two, and hence is itself
absolutely continuous with respect to it. The section r 7→ k(r, b) of a limiting sheet is
a section of a scaled Airy sheet. By the stationarity in Input B and the case of a zero
argument in (1.2), it is equal in law, after a deterministic shift and a reflection of the
argument, to the top line of a scaled parabolic Airy ensemble. So its increments from l
on [l, b] are absolutely continuous with respect to Brownian motion of rate two. The two
incident sheets are independent. Hence the law of C − C(l) on [l, b] is absolutely continuous
with respect to the law of a Brownian motion w of rate four from zero. Eligibility depends
only on C − C(l).
For w and a cell with s ≥ l + η, let ∆s = max[l,s] w − w(s) and m = max[s,t] w − w(s).
The cell is eligible if and only if m ≥ ∆s . By the reflection principle ∆s has the law of
|w(s)|, with density at most (2πη)−1/2 , and it is q
independent of m. Thus the probability
of eligibility is at most (2πη)−1/2 Em = (2πη)−1/2 8δ/π. Summing over at most (b − l)/δ
cells, the expected number of eligible cells for w is at most cη δ −1/2 , and by Markov’s
inequality it exceeds δ −5/8 with probability at most cη δ 1/8 . Events whose probability tends
to zero under a law keep this property under any fixed law absolutely continuous with
respect to it. This proves the claim. The count requires no control of a density in Lp for
p > 1.
Step 5. The wedge estimate Let (P̃ , Q̃) be a planar Brownian motion from the origin
whose coordinates have variance rate four and correlation ρ ∈ {0, 1/2}. There is a constant
cη such that for all small r > 0,
(

)

P P̃ (u) ≤ r and Q̃(u) ≤ r for all 0 ≤ u ≤ η/2 ≤ cη r11/8 .
To see this, whiten the coordinates by a linear map. The quadrant with corner (r, r)
becomes a wedge with opening angle θ0 = arccos(−ρ), that is π/2 or 2π/3, and the starting
point is within distance c r of its vertex. Then π/θ0 ≥ 3/2 > 11/8. Enlarge the wedge
symmetrically to an angle θ > θ0 and choose ϵ > 0 with (1 − ϵ)π/θ > 11/8. In polar
coordinates (ϱ, α) of the larger wedge the function ϱπ/θ sin(πα/θ) is positive and harmonic,
and on the old wedge its angular factor is bounded below by a positive constant. Stop
the motion on leaving the old wedge or the disk of radius R about the vertex. Optional
stopping bounds the probability of leaving through the arc by c(r/R)π/θ . The probability
of staying in the disk for time η/2 is at most c exp(−c′ η/R2 ) by independence of increments
over successive time intervals of length R2 . Take R = rϵ .
Under the reference law the processes P = A1 + B1 and Q = A2 + B1 have increments of
this type, with ρ = 1/2 when B1 is present, since the three motions are independent of
rate two. Otherwise they have rate two and ρ = 0, and the same proof gives the bound.
√
Step 6. The union bound under the reference law Put rδ = δ log(1/δ) and
nδ = ⌊δ −5/8 ⌋. Let Oδ be the event that the oscillations of P and of Q on every cell
in [l, b] are at most rδ . By the Gaussian tail of the oscillation of Brownian motion and
a union bound over at most (b − l)/δ cells, µG (Oδc ) ≤ c δ −1 exp{− log2 (1/δ)/32}, which
tends to zero at a rate independent of the conditioning.
For a cell [s, t] with l + η ≤ s and t ≤ b − η let
{

}

Wt = P (u) − P (t) ≤ rδ and Q(u) − Q(t) ≤ rδ for all t ≤ u ≤ t + η/2 .
13


Lluis Eriksson

Replica overlap in the continuum directed polymer

By Step 5 and the independence of future increments under the reference law, µG (Wt |
11/8
Ft ) ≤ cη rδ . Let Et be the event that this cell is eligible and that at most nδ cells up to
and including it, with left ends at least l + η, are eligible. By Step 3, Et ∈ Ft . Let Badδ be
the union of Et ∩ Wt over these cells. The events Et occur for at most nδ cells. Therefore
µG (Badδ ) ≤

∑∫

11/8

1Et µG (Wt | Ft ) dµG ≤ cη nδ rδ

≤ cη δ 11/16−5/8 log11/8 (1/δ),

t

which tends to zero since 11/16 > 5/8. The bound does not depend on the conditioning.
Step 7. Transfer and conclusion For almost every value of the conditioning, νG (Badδ ∪
Oδc ) ≤ cG µG (Badδ ∪ Oδc ) → 0 by Step 2. These conditional probabilities are bounded by
one. By dominated convergence over the conditioning, the true probability of Badδ ∪ Oδc
tends to zero. With Step 4, the true probability of
Badδ ∪ Oδc ∪ {Nδ > nδ }
tends to zero as δ → 0.
Now let Failη be the event that some x ∈ [l + 2η, b − 2η] satisfies (11) and Q(z) ≤ Q(x) for
all z ∈ [x, b]. On this event take the cell [s, t] containing x. Since δ < η, it satisfies s ≥ l + η
and t + η/2 ≤ b. It is eligible by the first half of (11) and Step 3. For t ≤ u ≤ t + η/2 we
have u ∈ [x, b] and so
P (u) − P (t) ≤ P (x) − P (t),

Q(u) − Q(t) ≤ Q(x) − Q(t).

On Oδ the right sides are at most rδ , so Wt occurs. If moreover Nδ ≤ nδ , then Et occurs.
Hence
Failη ⊂ Badδ ∪ Oδc ∪ {Nδ > nδ }
for every small δ, and P(Failη ) = 0. Taking η along a sequence decreasing to zero proves
Lemma 4.
□
Summary of the transfer The record count of Step 4 is a statement about the true law
of C alone and is proved by comparison with one Brownian motion. The wedge bound of
Step 6 is a statement about the reference law of (A1 , A2 , B1 ) given G, and passes to the
true law through the bounded density of Step 2. The two are linked only through the
event Et , which is measurable with respect to Ft under both laws by Step 3. No joint
absolute continuity of C and (P, Q) with respect to a Brownian family is used.

9 Uniqueness and removal of the final jump
The processes C and P have increments absolutely continuous with respect to Brownian
increments, by Steps 2 and 4 above. Thus the endpoints of [l, b] and every prescribed
countable set are excluded as maximizing coordinates almost surely.
Uniqueness on a box At a maximizing vector, no attaining path in an incident half
can make its final jump from line two at the observation itself. Otherwise extend on line
two to the z of Lemma 4, jump there, and extend the other half incident to the same
observation on its top line. The gain is Q(z) − Q(x) > 0.
Suppose two maximizing vectors differ in this coordinate. Choose a smooth bump on the
first top line supported strictly after the smaller coordinate, equal to one at the larger,
14


Lluis Eriksson

Replica overlap in the continuum directed polymer

and supported after the last jump of an attaining path for the larger. There is a countable
family of such bumps with rational support and plateau parameters. The maximum as a
function of bump amplitude is convex, being a supremum of affine path scores, and finite
since a top segment uses at most two bump values. The two attaining scores have slopes
zero and one. Almost surely every such function is differentiable at amplitude zero. Indeed,
condition on the other lines and exterior of a larger interval. For an unrestricted bridge
split off the Gaussian coefficient in the Cameron Martin direction of the bump. Conditional
on the remainder, nondifferentiability occurs on a Lebesgue null set of coefficients, and
conditioning the bridge on avoidance preserves null sets. Finiteness for all amplitudes
follows from finiteness at one. This proves uniqueness. Denote the maximizing vector by
x∗ .
Good and bad parts of a kernel Return to finite T . Let I = Ii be a product of
intervals, with αi = inf Ii . Consider a slab and its half which carries the variable xi , say
the plus half, with lines Hj+ . For y ∈ Ii and j ≥ 2 split the ordered integral according to
the position of the final jump v1 ,
∏

Uj+ (y) = Ujg + Ujb (y),

Ujb (y) =

∫
αi ≤v1 <y

+

+

e(H2 −H1 )(v1 ) Ψj (v1 ) S dv1 ,

where Ψ2 = 1 and, for j ≥ 3, Ψj (v) is the integral over 0 < vj−1 < · · · < v2 < v of the
remaining factors. The good part Ujg is the integral over v1 < αi and does not depend on
y ∈ Ii . Put U1g = 1 and U1b = 0. Define the bad kernel of this half by replacing Uj+ with
Ujb in (8).
Lemma J. Let J be a closed interval of positive length to the right of Ii and let z lie to
the right of J. Let Aj,T denote the scaled lines hT,j of this half, B1,T the scaled top line of
the other half incident to xi , or zero if there is none, and
{

}

γT = inf A1,T (z) − A1,T (y) + B1,T (z) − B1,T (y) + (A2,T − A1,T )(w) − (A2,T − A1,T )(v) ,
the infimum being over y, v in the closure of Ii and w ∈ J. Then for every vector x with
xi ∈ Ii , the product of the slab kernels at x, with the kernel of this slab replaced by its
bad kernel, is at most
|Ii | −λγT
e
× the product of the slab kernels at x with xi replaced by z.
|J|

(12)

This holds for every T , with no error term.
Proof Write N (y) for the kernel of the other slab incident to xi , as a function of
this variable with its other argument fixed, or N = 1 if there is none. By (8) and
the monotonicity of the ordered integrals, N (y)e−λB1,T (y) is nondecreasing, so N (y) ≤
exp{−λ(B1,T (z) − B1,T (y))}N (z) for y ≤ z. Fix j ≥ 2, y ∈ Ii , v1 ∈ [αi , y) and w ∈ J.
Since differences of H + are λ times differences of the scaled lines, the definition of γT gives
+

+

+

+

+

+

N (y) eH1 (y) e(H2 −H1 )(v1 ) ≤ e−λγT N (z) eH1 (z) e(H2 −H1 )(w) .
Also v1 < w, so Ψj (v1 ) ≤ Ψj (w), because the domain of integration grows and the integrand
is positive. Multiply the two inequalities, integrate over v1 ∈ [αi , y), an interval of length

15


Lluis Eriksson

Replica overlap in the continuum directed polymer

at most |Ii |, and average over w ∈ J:
+

∫
+
+
+
|Ii | −λγT
e
N (z) eH1 (z) e(H2 −H1 )(w) Ψj (w) S dw
|J|
J
+
|Ii | −λγT
e
N (z) eH1 (z) Uj+ (z).
≤
|J|

N (y) eH1 (y) Ujb (y) ≤

The last step uses J ⊂ (0, z) and positivity. The factor in front is the same for every j.
−
Multiply by eH1 (x)−Hj (0) Uj− (x) ≥ 0 and sum over j ≥ 2. The left side becomes N (y) times
the bad kernel at (x, y), and the right side is at most the factor times N (z)KT (x, z). The
remaining slabs do not involve xi . Multiply by their kernels.
□
On uniformity over entrance levels The index j in (8) is the level at which a path enters
at zero. Lemma J compares, for each j separately, a set of paths with final jump in Ii to a
set of paths with final jump in J, with the same entrance level and the same earlier jumps.
The comparison factor involves only lines one and two of the half and the top line of the
neighbor. It is the same for all j, and the inequality is exact at each T . Thus the sum
over j requires no uniformity and no count of the levels. The only asymptotic statements
used below concern the three scaled lines in γT and the total mass of the box, and both
are controlled by the uniform convergence of finitely many continuous functions.
Lemma L. Work on a probability space where, along a sequence of T , the scaled lines
of every fixed index and the scaled sheets converge uniformly on compact sets, almost
surely. Fix a sample point in the almost sure set, and a product I of intervals, relatively
open in the box, which contains x∗ in its interior. Suppose that for each half incident to
each variable xi there are z ∈ (x∗,i , b) and a closed interval J of positive length between
Ii and z such that the limit γ of γT , defined with the limiting lines and the closure of Ii ,
is strictly positive. Then the total variation distance between the normalized law of the
positions on the box and the normalized product of the densities
1Ii (x) exp{λPi,T (x)},

Pi,T = A1,T + B1,T ,

(13)

tends to zero along the sequence.
Proof Write FT for the product of the slab kernels on the box, so that FT = eλΦT up
∫
to a constant factor, where ΦT is the sum of the kT . Let MT = FT over the box and
mT = max ΦT .
Lower bound for the mass. Let ϵ > 0. The limit Φ is continuous, so there is a cube of
side ϱ > 0 in the box on which Φ ≥ max Φ − ϵ/3. For large T , |ΦT − Φ| ≤ ϵ/3 on the box.
Hence MT ≥ ϱk exp{λ(mT − ϵ)} in the centered weights.
Outside I. By uniqueness of the maximizer and compactness there is κ > 0 with
Φ ≤ max Φ − 3κ on the box outside I. For large T the integral of FT over that set is at
most |box| exp{λ(mT − κ)}.
Bad parts. Let FTg be the product of the kernels with every ordered integral on a half incident
to a variable replaced by its good part. Since U − U + − U −,g U +,g ≤ U −,b U + + U − U +,b , each
kernel minus its good version is at most the sum of its two bad kernels. Telescoping over
the slabs, FT − FTg on I is at most the sum over the incident halves of the products in
Lemma J. For large T each γT ≥ γ/2 by uniform convergence of three lines per half. By
(12), on I,
∑ |Ii |
0 ≤ FT − FTg ≤
e−λγ/2 exp{λmT }.
|J|
halves
16


Lluis Eriksson

Replica overlap in the continuum directed polymer

There are at most 2k + 1 halves. A half attached to a fixed endpoint has a constant ordered
integral and needs no treatment.
Conclusion. Choose ϵ < min(κ, γ/2)/2 for all halves. The three displays give (FT −
1I FTg ) = o(MT ). For integrable F ≥ G ≥ 0 the normalized densities differ in L1 by at
∫
∫
most 2 (F − G)/ F . On I the good parts do not depend on the variables, so by (8) the
function FTg is a constant times the product of the factors exp{H1 } of the two halves at
each variable, which is the product of the densities (13).
□
∫

Ii
A1
A2

J
x

v

z

w

Moving the final jump from v to w leaves all earlier jumps available.

The hypothesis of Lemma L holds for fine meshes Fix a sequence of deterministic
meshes of the box with mesh size tending to zero, and let cm
∗ be the cell of the mesh of
index m which contains x∗ . Almost surely x∗ lies on no mesh boundary. For each half
incident to xi take z from Lemma 4 and J = [z − ϵ′ , z − ϵ′ /2]. As y, v → x∗,i and ϵ′ → 0
the expression in γ tends to Q(z) − Q(x∗,i ) > 0 by continuity of the limiting lines. Hence,
almost surely, the cell cm
∗ satisfies the hypothesis of Lemma L for all large m. Let Gm be
the event that it does. Then P(Gm ) → 1.
The selection issue The cell cm
∗ depends on all slabs. A one time localization limit alone
does not justify replacing the factors of (13) by independent limits. Sections 10 and 11
prove convergence jointly with the data used to choose the cell.

10 The profile inside a deterministic cell
First take a Brownian bridge V of variance rate σ 2 on a fixed interval, with fixed endpoints.
Normalize eλV there, move the maximum to zero and multiply horizontal distances by
S = 2λ2 . The new density converges in law in L1 to rσ2 /2 , jointly with the original bridge,
with the limit profile independent of the bridge.
Indeed condition on the location and value of its maximum. The two downward gaps are
independent scaled three dimensional Bessel bridges [3, Proposition 4.8]. Each can be
realized as the norm of a vector bridge from zero to a vector of prescribed length. For
fixed duration d and terminal vector v, the zoom on that vector bridge Y is λY (u/S). It
tends on compact intervals to Brownian motion of variance rate σ 2 /2 independently of Y .
This follows from Gaussian covariances, since the cross covariances are O(1/λ) at fixed
times, with tightness by Brownian scaling.
For u ≤ dS/2, the variance per component is at least σ 2 u/4. The Gaussian density bound
gives
E exp{−λ|Y (u/S)|} ≤ Cσ (1 + u)−3/2 .
On the remaining half the original norm has strictly positive minimum almost surely
since v ̸= 0 and the bridge avoids zero there. These bounds give tight tails in L1 for
17


Lluis Eriksson

Replica overlap in the continuum directed polymer

the unnormalized weights. Normalization is continuous at the positive finite limiting
integral. The argument for fixed maximum data integrates by bounded convergence. In
particular one may include bounded continuous tests of the original path. Conditional
on the maximum data, the full path is reconstructed continuously from the two gaps.
The zoom law depends on neither the maximum height nor its location. It proves the
joint assertion, also for independent bridges, and permits replacing maximum centering by
median centering. Indeed L1 convergence gives convergence of medians for the limiting
strictly positive densities, and translations act continuously on L1 .
Passing through Gibbs resampling For one deterministic choice of a cell per variable,
condition on the exterior of the corresponding top line intervals, keeping all lower lines.
The two intervals for any one slab are on opposite sides of zero. Their conditional bridge
weights factor by (9), by resampling successively. On the interior each sum in (13) is
thus a sum of two fresh bridges under the reference law, with variance rate four, or one
bridge of rate two at a free terminal point. Distinct sums use disjoint bridges. The zoom
statement holds jointly with every constituent bridge by independence of the centered
sums and differences. It also holds with varying endpoints converging to finite limits, as
we now show.
Converging endpoints For converging endpoints couple unrestricted bridges by adding
affine functions to the same centered bridges. Restrict each to an interval shortened at
both ends by ϵ. The laws of the restricted bridges converge in total variation, since their
two new endpoint values have converging nonsingular Gaussian densities and the internal
bridge kernels are identical. Thus the fixed endpoint assertion on this shorter interval
holds jointly with the full bridges. To reconstruct the discarded parts attach independent
bridges from the new endpoints to the old ones, a weakly continuous kernel realized with
common centered bridges. The maximum of each limiting sum lies strictly inside almost
surely. With probability tending to one as ϵ ↓ 0, the excluded parts have a strict loss,
which persists along the coupling. Their relative mass then tends to zero by the Laplace
principle. This proves the claimed joint convergence, first with centering at the maximum
and then at the median.
The change of measure Couple the exterior data by their weak convergence from Section
6. At almost every limiting exterior, the weights in (9) on fresh bridges converge to the
avoidance indicator. A strictly positive gap on the compact interval gives weight tending
to one, and a crossing gives zero in the limit. A touch without crossing has probability
zero. For example, on any strictly interior closed interval the minimum gap has no atom
at zero by splitting off a Gaussian bridge direction constant there. The endpoints have
strictly positive gaps. The limiting normalization is positive by full bridge support. Hence
the conditional change of measure preserves independence of the limiting profiles from the
full limiting lines. In detail the weights are bounded by one and the limiting indicator is
continuous almost surely in the unrestricted bridges. Divide by the converging conditional
normalizations and integrate bounded tests over the coupled exteriors. Section 7 then
gives joint convergence with the sheets as well, since their limits are measurable functions
of the lines.
We record the outcome. Let ΞT denote the collection of all scaled lines and scaled sheets of
all slabs, a random element of a countable product of spaces of continuous functions with
the topology of uniform convergence on compact sets, and Ξ its limit. For a deterministic
product cell c let πT,c be the normalized product of the densities (13) on c, and let Θ
18


Lluis Eriksson

Replica overlap in the continuum directed polymer

denote the operation which expresses a density on Rk in physical units and translates its
marginal medians to zero. Then
(ΞT , ΘπT,c ) =⇒ (Ξ, ϱc ),

ϱc independent of Ξ,

d

ϱc =

k
⨂

rb2,i ,

(13a)

i=1

with the factor rb1 at a free terminal variable. The convergence is in law on the product of
that space with L1 (Rk ).

11 Independence after selection
Lemma S. Let pbox
be the normalized density of the scaled positions on the box. Then
T
N
box
ΘpT converges in law in L1 (Rk ) to i rb2,i , with the factor rb1 at a free terminal variable.
Proof Let Π denote the limit law and let F be a bounded continuous function on
L1 (Rk ). It suffices to show that every sequence Tn → ∞ has a subsequence along which
∫
EF (Θpbox
T ) → F dΠ.
Step 1. A common coupling. The index set of pairs (m, c), with c a product cell of the
mesh of index m, is countable. Each coordinate of the family
(

ΞT , (ΘπT,c )(m,c)

)

converges in law by (13a), so the family is tight in the countable product of Polish spaces.
Pass to a subsequence along which the family converges in law, to a limit (Ξ, (ϱc )(m,c) ).
By (13a), for each (m, c) the pair (Ξ, ϱc ) has ϱc independent of Ξ with law Π. By the
Skorokhod representation we may realize the subsequence and the limit on one probability
space with almost sure convergence of every coordinate. The density pbox
and the densities
T
πT,c are fixed measurable functions of ΞT , by (3) and (8). Define them on the new space
by the same functions. Their joint law with ΞT is unchanged.
Step 2. Convergence on a good event. The maximizer x∗ , the cell cm
∗ and the event Gm of
Section 9 are functions of Ξ. On Gm , Lemma L applies with I = cm
∗ and gives
∥pbox
∥L1 −→ 0
T − πT,cm
∗
almost surely along the subsequence. On the same event ΘπT,cm
→ ϱ cm
in L1 , since
∗
∗
box
there are finitely many cells for each m. We claim that then ΘpT → ϱcm
in L1 . Indeed
∗
let pT , πT be probability densities with ∥pT − πT ∥1 → 0 and suppose that πT translated
by its marginal medians converges in L1 to a strictly positive density ϱ with marginal
medians zero. Translate pT by the medians of πT . The result converges to ϱ in L1 , because
translation is an isometry. Its marginals converge in L1 to the strictly positive marginals
of ϱ, so its marginal medians converge to zero. Translation by a vector tending to zero is
continuous on L1 . Hence pT translated by its own medians converges to ϱ.
Step 3. The estimate. Let ϵ > 0 and choose m with P(Gcm ) < ϵ. By Step 2 and bounded
convergence,
lim sup EF (Θpbox
) ≤ 2∥F ∥∞ P(Gcm ) ≤ 2∥F ∥∞ ϵ
T ) − EF (ϱcm
∗
along the subsequence. The cell cm
∗ takes finitely many values and is a function of Ξ, while
each ϱc is independent of Ξ with law Π. Therefore
EF (ϱcm
)=
∗

∑ h

i

E F (ϱc )1{cm
∗ = c} =

c

∑∫

F dΠ P(cm
∗ = c) =

∫

F dΠ.

c

19


Lluis Eriksson

Replica overlap in the continuum directed polymer

The subsequence was chosen before ϵ and m. Hence lim sup|EF (Θpbox
T )− F dΠ| ≤ 2∥F ∥∞ ϵ
∫
for every ϵ > 0 along it, and the limit is F dΠ.
□
∫

The order of quantifiers in this proof is as follows. First the sequence and its subsequence,
which serves all meshes at once. Then ϵ, then the mesh index m depending on ϵ through
P(Gcm ) only, and finally T → ∞ along the subsequence at fixed m. No interchange of
limits in m and T occurs. This proves (4) on a box.

12 The whole line
The scaled variables are tight under the joint law. For a bridge this follows directly at
each interior time from (3). The two log kernels have independent narrow wedge laws read
in opposite time directions. By the parabolic upper tail in [3, Proposition 2.8(c)], their
centered sum in scaled coordinates is bounded above by a tight random constant minus
cx2 , with c > 0 depending on the fraction. Its minimum on [0, 1] is tight by compact
convergence. These two bounds in the normalized exponential density give the assertion.
The same proof with one kernel treats the free endpoint.
For an internal point of a free polymer condition on its endpoint. The distribution is
stochastically increasing in this endpoint by the kernel minor inequality of Input C, since
the ratio of densities is increasing. On the event that the endpoint belongs to [−M S, M S],
the upper tail is bounded using the bridge to M S and the lower tail using the bridge to
−M S. Take expectations and apply shear invariance for those two deterministic bridges.
This proves tightness, also jointly at any finite set of fractions.
Consequently, for every ϵ > 0 there is a box such that the expected conditional probability
outside it is at most ϵ for all large T . Conditioning on the box changes the law by
exactly that probability in total variation. Let F be bounded and Lipschitz on L1 (Rk ).
By the median argument in Step 2 of Lemma S, applied along almost surely convergent
∫
subsequences, and by Lemma S on the box, the upper limit of |EF (pbT u ) − F dΠ| is
bounded by a quantity which tends to zero with ϵ. This completes the proof of Theorem
2.
□

13 The law at intermediate disorder
This section does not use (DS). We return to (7) at duration one and any fixed b ≥ 0. For
almost every noise sample the conditional law has unbounded support. To see this, choose
a compact set of continuous paths having conditional mass at least 1/2. Suppose they are
bounded by M and have common modulus of continuity ω. Use k disjoint time intervals
of length 1/(2k) at the centers of the k equal subintervals of [0, 1]. Two successive chosen
times differ by at most 3/(2k) ≤ 2/k. At any choice of one time from each interval, the
first observation of a path in the set lies in an interval of length 2M , and each later one
lies within ω(2/k) of its predecessor. So the possible observation vectors have volume at
most
(
)k−1
2M 2ω(2/k)
,
by integrating successive increments. By the Cauchy Schwarz inequality, p2s is at least
the square of the mass 1/2 divided by this volume. The set of admissible time vectors has
∫

20


Lluis Eriksson

Replica overlap in the continuum directed polymer

measure (2k)−k . With (7),
⟨

⟩

Lk = k! Ak ≥

k!
1
·
.
k
(2k) 8M (2ω(2/k))k−1
⟨

Since (k!/(2k)k )1/k → 1/(2e) and ω(2/k) → 0, this proves Lk
variable cannot have this property.

⟩1/k

→ ∞, and a bounded

For b > 0 the conditional mean itself has unbounded support over the noise. Shift the
noise by cψ(x) on the unit time interval with ψ smooth, supported on (−ϵ, ϵ), between
zero and one and equal to one near zero. This finite energy shift tilts the path law by
∫
exp{bc ψ(Xs ) ds} after normalization. The identity follows by inserting the potential in
the heat equation and iterating the integral equation, using (3). The bounded potential
expansion used here converges absolutely by the semigroup identity, since its term of order
j is bounded by the original kernel times (bc)j /j! for c ≥ 0.
For the shift argument an event of positive environment probability suffices. The path has
positive conditional chance to stay where ψ = 1 on such an event, because the path law
averaged with its partition function is Brownian motion or the corresponding unnormalized
bridge, by (3) and independence. On that event, as integer c → ∞ the tilted expected
time inside (−ϵ, ϵ) tends to one by bounded convergence after removing ebc . By Cauchy
Schwarz in time and space the tilted mean contact is at least the square of this expectation
divided by 2ϵ. For some deterministic c the bound exceeds 1/(4ϵ) on a set of positive
probability. Equivalence of the shifted and original Gaussian measures proves the claim.

14 Computing the bulk constant
This section does not use (DS).
Lemma 5. For each integer q ≥ 1,
∫

E

r2q =

R

((q − 1)!)3
.
(2q − 1)!

(14)

Proof Take a standard Brownian bridge B of length t from zero to zero, and let ρt (s) =
∫
eBs / 0t eBu du be its normalized exponential.
Step 1. A cyclic identity. For fixed s the process u 7→ B(s+u) mod t − Bs is again a standard
∫
bridge of length t. Since ρt (s)−1 = 0t eBu −Bs du is the integral of the exponential of that
process,
∫ t

E

0

ρqt = t E

(∫ t

e

Bs

)−q

ds

.

0

Step 2. Convergence in law. Rotate the bridge to start at the time of its maximum and
reflect. By Vervaat’s theorem [17] the result e = (es )0≤s≤t is a Brownian excursion of
∫
length t, and ρt becomes ρ̃t (s) = e−es / 0t e−eu du, read cyclically. Integrals of powers are
unchanged
by rotation. The bridge zoom of Section 10 applies to the unit bridge with
√
λ = t by Brownian scaling, with horizontal factor t in place of 2t. It shows that ρt
centered at its maximum converges in law in L1 (R) to r1 .
Step 3. A uniform bound on the peak. The excursion of length t is a three dimensional
Bessel bridge from zero to zero. Applying to each coordinate the representation of a
21


Lluis Eriksson

Replica overlap in the continuum directed polymer

Brownian bridge of length t as (1 − s/t) w(s/(1 − s/t)) with a Brownian motion w, we
may write
(
)
es = (1 − s/t) R1 s/(1 − s/t) ,
0 ≤ s < t,
with R1 the norm of a standard three dimensional Brownian motion. For t ≥ 2 and
0 ≤ s ≤ 1 the time argument is at most 2 and the prefactor at most one. Hence
sup[0,1] e ≤ sup[0,2] R1 and
1

1

)

(

sup ρt = ∫ t −e
≤ ∫ 1 −e
≤ exp sup R1 .
u du
u du
[0,2]
0 e
0 e
The right side does not depend on t and has all moments, because the supremum of
the norm of a Brownian motion on a bounded interval has Gaussian tails. Since ρt is a
∫
probability density, ρqt ≤ (sup ρt )q−1 . Therefore
sup E
t≥2

and the family

∫

(∫ t
0

ρqt

)2

(

)

≤ E exp 2(q − 1) sup R1 < ∞,
[0,2]

ρqt , t ≥ 2, is uniformly integrable.

Step 4. Passage to the limit. For M > 0 the functional p 7→ min(p, M )q on probability
densities is invariant under translation and Lipschitz in L1 with constant qM q−1 . By Step
∫
2 its expectation at ρt converges to its expectation at r1 . It differs from ρqt only on the
event sup ρt > M , whose probability is at most P(exp(sup[0,2] R1 ) > M ) uniformly in t ≥ 2.
With the uniform integrability of Step 3, and monotone convergence in M for the limit,
∫

lim t E

t→∞

(∫ t

Bs

e
0

)−q

ds

=E

∫

r1q < ∞.

R

Step 5. A differential system. Write Fq (t, x) = gt (x)E0,x ( 0t eBs ds)−q with the bridge now
ending at x. Reversal and the forward equation give
∫

Fq (t, −x) = eqx Fq (t, x),

∂t Fq = 12 ∂xx Fq − qex Fq+1 .

(15)

For the latter use Brownian motion and differentiate the additive functional against a
compactly supported test function by Itô’s formula away from time zero. All needed
√
derivatives of the bridge expression are justified on compact sets by writing Btu = ux+ tBu0
with a unit bridge. The bounds are polynomial times exponential in its absolute supremum.
Substitute reflection into the forward equation and subtract. This gives
2∂x Fq + qFq = −2(ex − 1)Fq+1 .
Differentiate at zero and eliminate the second derivative by (15). For mq (t) = Fq (t, 0)/gt (0),
4(2q + 1)mq+1 = (q 2 + 4/t)mq − 8m′q ,

m1 = 1/t.

(16)

The value m1 = 1/t is Step 1 with q = 1. Inductively the mq are polynomials in 1/t
without constant term. Thus lim t mq (t) is the product over 1 ≤ j < q of j 2 /(4(2j + 1)),
which equals ((q − 1)!)3 /((2q − 1)! 2q−1 ). Since r2 (x) has the law of 2r1 (2x) as a process,
multiplication by 2q−1 gives (14).
□
√
∫
An independent test of (16) By Brownian scaling tq mq (t) = E( 01 exp{ t bu } du)√−q for
a unit bridge b. The coefficients of the expansion of the right side in powers of t are
22


Lluis Eriksson

Replica overlap in the continuum directed polymer

Gaussian moments of the bridge and can be computed exactly by Wick’s formula, with
no reference to (15). The artifact does this through order t3 for q ≤ 8. All coefficients
agree with those generated by (16), including the vanishing of the odd orders and of every
coefficient beyond degree q − 1. For q ≤ 4 this recovers the whole polynomial, and hence
the values 1/6, 1/15 and 3/70 of (14) for q = 2, 3, 4, from Gaussian moments alone. The
first correction is tq mq = 1 + q(q − 1)t/24 + · · · . See Appendix A.

15 Concentration of the full path overlap
Proof of Theorem 1 Assume (DS) and work first with β = 1. At distinct interior
∫
fractions put JT (u) = p2T u . Theorem 2 yields
EJT (u) −→ E

k ∫
∏

2
r2,i
= 6−k .

(17)

i=1

Indeed truncate the squared density by using min(p, M )2 . Its integral is Lipschitz in L1 ,
∫
and the discarded expectation is bounded by M −1 E p3 , uniformly for large T by (6).
The same truncation works for the limit by (14). For example, at two distinct times (17)
gives 1/36 even though either individual squared density integral has a random limit. This
is where the use of the joint density enters.
For T ≥ 1, (6) also bounds EJT by a constant times ki=0 (ui+1 − ui )−1/2 on the unit
simplex with u0 = 0 and uk+1 = 1. Therefore (7) and dominated convergence give
∏

⟨

E (L/T )

k

⟩

−→ k!

∫
0<u1 <···<uk <1

6−k du = 6−k .

Expansion of even powers about 1/6 proves convergence in every finite moment. At general
positive strength the law of LT is that of β −2 Lβ 4 T at unit strength by Section 4. Use a
finite sum to bound the maximum in (2).
□
A process version Keep the same paths and integrate (1) only up to vT . The identical
calculation on the shorter simplex gives limit v/6 after division by β 2 T . Monotonicity and
a finite uniform mesh upgrade this to uniform convergence in joint Lp on [0, 1], taking the
increasing version from rational times. For this last assertion take simultaneous limits at
rational fractions along one subsequence. Extend monotonically by right limits, keeping
the final value at one. For each fixed time the extension agrees almost surely with the
integral limit by the first moment formula on shrinking intervals. On each mesh interval
the supremum of the error is bounded by the maximum endpoint error plus the mesh size
divided by six. In particular the result controls a whole window inside the polymer and
retains both endpoint conditions.

16 What a typical path sees
At unit strength let fs = p(s) be the marginal density of the polymer of duration T . Observe
the density at the position of one sampled path. There is an explicit limiting histogram
even though the path keeps returning to regions favored by the same environment.
Corollary 6.

Assume (DS). Let U be uniform on [0, 1] and let E be an independent
23


Lluis Eriksson

Replica overlap in the continuum directed polymer

exponential variable of mean one. For each bounded continuous function F ,
1∫T
F (fs (Xs1 )) ds −→ EF (EU (1 − U ))
T 0

(18)

in joint L2 . The same result holds for the conditional expectation of the left side.
Proof For a probability density p on Rk , with marginals pi , the functional
p 7−→

∫

p(x)

k
∏

F (pi (xi )) dx

i=1

is invariant under translation and continuous in L1 . Replace the leading density by the
limit at a cost bounded by the norm difference times ∥F ∥k∞ . Marginals converge in L1 , so
every subsequence admits a further subsequence with almost everywhere convergence, and
bounded convergence finishes the argument. Use (4) for one and two times and integrate
over the fractions. The two limits factor, giving vanishing variance and mean tending to
∫
E r2 F (r2 ).
The probability measure described by that mean has moments (n!)3 /(2n + 1)! by (14).
These agree with the moments of EU (1 − U ) by the beta integral and determine the law
since EU (1 − U ) ≤ E/4. Conditional expectation contracts the L2 norm.
□
Relative locations More generally the time average of any bounded continuous function
of the differences (Xs2 − Xs1 , . . . , Xsm − Xs1 ) tends in joint L2 to its mean for m independent
draws conditional on one common r2 . Indeed the corresponding functional of the one
or two time density involves its m fold tensor product, continuous in L1 . The argument
for (18) applies directly. For a pair this gives the limiting spatial separation density
∫
E r2 (y)r2 (y + x) dy, whose value at zero is 1/6. This is the interior counterpart of the
endpoint result of [4].
The last observation by itself would give only a weak limit of spatial occupation measures.
The bounds in Section 3 and the moment identity in Section 4 are what permit taking
contact at exactly zero.
As a normalization check, the mean in (18) for the identity function would be 1/6. The
equality for this unbounded test holds as well. In fact (6) bounds the expected integral of
√
the squared marginal over the end strips of relative length η by O( η) after time averaging.
On the complement the cubic integral is bounded uniformly for large T . Truncation then
gives convergence in joint L1 for the identity test.

17 A check under a weighted noise law
Here is a direct normalization check on (7). It does not use (DS). Fix duration one and
strength b. Write Z for the partition function and Z0 for its value at zero strength under
the same endpoint convention. Then
"

#

∫ ∞
Z2 ⟨ ⟩
2
e(z+b )r f (r) dr,
(19)
E 2 ezL =
Z0
0
2
2 √
where f (r) = 2re−r for a bridge and f (r) = 2e−r / π for a free end. Thus weighting
environments in proportion to Z 2 yields a simple exponential tilt. The conditional series
(7) requires no such weighting.

24


Lluis Eriksson

Replica overlap in the continuum directed polymer

Proof Take two ordinary independent Brownian paths with the required endpoint
condition. Their difference has variance rate two. Let an denote the simplex integral of its
density at zero at all n observation times, with a0 = 1. Give these times gaps d0 , . . . , dn .
In the bridge case the density is
(4π)−n/2

n
∏
−1/2

di

.

i=0

√
In the free case the last gap factor is absent. Integrating gives an = 2−n π/Γ((n + 1)/2)
and an = 2−n /Γ(1 + n/2) respectively. The gamma duplication identity gives an =
∫ n
r f (r) dr/n! in both cases.
On any slab the second moment of the kernel is the following sum, with each insertion
costing b2 . Integrate over ordered insertion times and a common position at each,
multiplying the squared heat kernels on the resulting subintervals. This is simply the Itô
isometry applied to the ordered chaos expansion [2, (13)]. With free terminal integration
the last factor is one, since each terminal heat kernel integrates to one.
Apply this expansion separately between the k observations in Z 2 Ak . Each observation
already
the two spatial positions. After inserting j further identifications there
( identifies
)
are k+j
interlacings,
all with the same integral after division by Z02 . Independence,
k
positivity and then the rapid decay of an give
∑
k+j
ak+j =
(z + b2 )n an .
k
n≥0

(
∑
k,j≥0

k 2j

z b

)

This proves (19), including absolute convergence for complex z.

□

18 Repelling the two paths
⟨

⟩

At unit strength write FT (h) = T −1 log ehL for real h. Then FT′ (h) is mean overlap per
unit time under the tilted path law. A small negative h has a large effect, despite (2).
Theorem 7. Assume (DS). For every ϵ > 0 the random variables
(

T −1/3 − log ⟨1{L ≤ ϵT }⟩

)

(20)

are bounded in probability as T → ∞, with − log 0 = +∞. For each fixed h < 0, both
FT (h) and FT′ (h) tend to zero in L1 over the noise. At h = 0 the derivative tends to 1/6
in L1 , and for every h > 0 it is at least FT′ (0). Thus the response jumps at zero in the
large time limit. We need no existence result for a positive coupling pressure.
Proof As in Section 6 put S = 2(T /2)2/3 . Restrict the two midpoint positions divided by
S to [M, M + 1] and [−M − 1, −M ] respectively. For a free end also restrict each terminal
position divided by S to [0, 1]. At fixed M , the infimum of the joint density of these
scaled positions on this box is at least exp(−CT,M T 1/3 ) for some nonnegative CT,M tight
as T → ∞. Indeed the centered slab log kernels divided by T 1/3 are tight on compacts
by Section 6. The same upper bound for the centered log denominator with a free end
follows by integrating the parabolic bound of Section 12. The linear centerings cancel and
log S = o(T 1/3 ).
25


Lluis Eriksson

Replica overlap in the continuum directed polymer

Now sample the specified positions uniformly on that box of volume one, keeping the
conditional bridges on both halves. The mixture is absolutely continuous with respect to
the original law, so (1) still holds in probability. Its mean contact divided by T , averaged
over noise, tends to zero as T then M grow. Indeed, fix the positions. At any fraction u
other than the ends and midpoint, let f, g be the two bridge marginals in physical units.
∫
The argument of Section 4 gives mean contact density E f g, with uniform integrability
from (6) on each half by shear and Cauchy Schwarz. Each marginal is tight on scale S
about its own linear interpolation by shear and Section 12. These centers are separated by
at least (4M min(u, 1 − u) − 1)S. On the half line D closer to the second center,
∫

E

2

f ≤

D

((

∫

E

D

f

)( ∫

E

f

3

))1/2

.

The first factor tends to zero uniformly in the chosen positions in the iterated limit. The
cubic integral stays bounded in expectation by (6) and shear. Apply Cauchy Schwarz to
∫
f g on both half lines. For domination, (6) bounds E f g by a constant times the inverse
square root of the product of the distances in fraction to the two ends of the relevant half.
This proves the assertion by integration.
Given δ > 0, take M large. By Markov twice, for large T with probability at least 1 − δ
over the noise, the mixture gives L ≤ ϵT probability at least half. The infimum bound
gives (20). Thus, for h < 0,
0 ≥ FT (h) ≥ hϵ + T −1 log ⟨1{L ≤ ϵT }⟩ ,
and by (20) the last term tends to zero in probability. Sending ϵ to zero shows FT (h) → 0
in probability. To upgrade to L1 we need a lower bound which is uniformly integrable.
Jensen’s inequality for the logarithm gives
FT (h) ≥ h ⟨L⟩ /T = h FT′ (0),

so

|FT (h)| ≤ |h| ⟨L⟩ /T.

The variables ⟨L⟩ /T are bounded in L2 over the noise by (2), hence uniformly integrable.
Convergence in probability together with this domination gives FT (h) → 0 in L1 . Convexity
of FT and FT (0) = 0 give 0 ≤ FT′ (h) ≤ FT (h)/h ≤ FT′ (0) for h < 0, so FT′ (h) → 0 in L1 as
well. At h = 0, FT′ (0) = ⟨L⟩ /T → 1/6 in L1 by (2). Convexity gives FT′ (h) ≥ FT′ (0) for
h > 0.
□

19 Proof dependencies
The use of line ensembles in this article is confined to the joint localization argument
of Sections 6 to 12. Input A, in the form (8), and Input B, in the form of the limiting
maximum formula of Section 7, are essential there. We use the results of [7] for the
quadrant with both arguments positive only, and [10] only for the marginal law of a scaled
sheet. Input C and Input D are published. The record argument requires no assertion of
independence between its two axes.
The table lists what each result depends on.

26


Lluis Eriksson

Replica overlap in the continuum directed polymer

Result

Depends on

(5), (6), (7), scaling at fixed b
Unbounded support, Section 13
Lemma 5, formula (14)
Identity (19)
Lemma N
Theorem 2
Theorem 1, Corollary 6
Theorem 7

[2], [3, Proposition 2.8(b)]
(7)
[17], [3, Proposition 4.8], elementary stochastic calculus
[2]
[15], [16], reading of [7] and [8]
(DS), Inputs C and D, [3], [9], [10], [14]
Theorem 2, (6), (7), (14)
Theorem 1, Sections 6 and 12

A Verification artifact
The manuscript is accompanied by an archive, Wave147v2artifact.zip, in the review
bundle. This appendix states what it contains and what it proves, so that the claims can
be checked against the files. Nothing in the archive formalizes probability theory. The
stochastic analysis and all limiting arguments are the written proofs of this article.
Contents and toolchain The Lean sources are Contact.lean, with the theorems, and
Audit.lean, which prints the axioms of each. The toolchain file pins
leanprover/lean4:v4.36.0. The only import is Init. Mathlib is not used and the Lake
manifest has no packages. The build is lake build with the option wfail, under which
any warning fails the build, followed by lake env lean Audit.lean with warnings as
errors and two kernel replays with leanchecker. The exact computations are exact.py,
verify.py and test_exact.py, run with Python 3.12.3 and pytest 9.2.0 under the
option that turns warnings into errors. They use integers and the Fraction type only. A
syntax scan in verify.py counts floating or complex literals, true divisions, and calls to a
list of floating functions in the three files, and must report (0, 0, 0). The script check.sh
runs everything and compares the outputs with the recorded files checks/exact.log and
checks/axioms.txt.
Audit The file Contact.lean contains 32 theorems. A textual scan finds no occurrence
of sorry, admit, axiom, native_decide, unsafe, partial, implemented_by, extern or
set_option. The command #print axioms reports for upperRecord, firstArm and
secondArm the axioms propext and Quot.sound; for secondPower and thirdPower no
axioms; and for the remaining 27 theorems propext, Classical.choice and
Quot.sound. These are the three standard axioms of Lean. No other axiom appears.
Lean statements Integer valued functions on natural numbers model log scores, and
rational valued functions model weights. For a list s of natural numbers and f : N → Q
∑
put mass(f, s) = i∈s f (i), with multiplicity. Say that k : N2 → Z has the minor property
if k(x, a) + k(y, b) ≥ k(x, b) + k(y, a) whenever x ≤ y and a ≤ b, and that x is a record of
f if f (u) ≤ f (x) for all u ≤ x. Put [a, b]ij = ai bj − bi aj . Each item gives the Lean name
and the statement proved, for all values of the variables.
Records, for (10) and (11).
• upperRecord. If k, l have the minor property, a, b ≤ m, and x is a record of
u 7→ k(u, a) + l(u, b), then x is a record of u 7→ k(u, m) + l(u, m).
• firstArm. If f (y) + d(y) ≤ f (x) + d(x) and d(x) ≤ d(y), then f (y) ≤ f (x).
27


Lluis Eriksson

Replica overlap in the continuum directed polymer

• secondArm. If f (z)+e(z)+(g(z)−f (z)) ≤ f (x)+e(x)+(g(x)−f (x)) and e(x) ≤ e(z),
then g(z) ≤ g(x).
• exponentMargin. For a natural number u > 0, 9u < 10u < 11u < 12u. With
u = 1/16 in mind this is 5/8 < 11/16 and 11/8 < 3/2.
Sums and the last jump, for Lemma J and (13).
• massMono. If f (i) ≤ g(i) for all i ∈ s, then mass(f, s) ≤ mass(g, s).
• massConst, massScale, massAdd, massAppend, massRight, massNonneg. The mass
of a constant c is the length of s times c; mass is linear in f , with scalars on either
side; it is additive over concatenation of lists; and it is nonnegative for nonnegative
f.
• moveJump. If γ w(u) ≤ w(v) for all u in a list e and v in a list l, then |l| γ mass(w, e) ≤
|e| mass(w, l). This is the discrete form of the averaging step in Lemma J.
• jumpBudget. If moreover mass(w, l) ≤ π, then |l| γ mass(w, e) ≤ |e| π.
• armComparison. For rationals with 0 ≤ p ≤ q, 0 ≤ e ≤ f , 0 ≤ b and ga ≤ b:
g(ape) ≤ bqf .
• freeze. With kernel(x, y) = i∈s ℓi ui (x)vi (y), if ui (x) = ui (a) and vi (y) = vi (b) for
all i ∈ s, then kernel(x, y) = kernel(a, b). This is the statement that the good part
of a kernel is constant on a rectangle.
∑

• detZero. (ack)(bdk) = (adk)(bck).
• normalise. (p + e)z − p(z + r) = ez − pr.
• variation. If mass(p, s) = z and mass(e, s) = r, then

i∈s (ei z + pi r) = 2rz.

∑

Finite sums and minors, for Input C in finite models and for (7).
• swap.

∑

• expand.

i∈s

∑

j∈t f (i, j) =

∑

i∈s

∑

j∈t

i∈s f (i, j).

∑

(∑

j∈s [a, b]ij [c, d]ij = 2

∑

ai c i

∑

bj d j −

∑

ai d i

∑

)

b j cj .

• mixtureMinor. If [a, b]ij ≥ 0 and [c, d]ij ≥ 0 for all i ≤ j, then
∑
∑
ai ci bj dj .

∑

ai d i

∑

bj c j ≤

• oneLabel. If s has no repetitions, κ ∈ s and v(a) = 0 for a ̸= κ, then mass(v, s) =
v(κ).
• collision. For a list of paths with weights pi and labels obs(i) in a list
)2
∑ (∑
of labels without repetitions which contains every label, a
=
i: obs(i)=a pi
i

⟨

⟩

k
= k!Ak .
j 1{obs(i) = obs(j)} pi pj . This is the finite form of L

∑ ∑

Moments, for (15), (16), (14) and Lemma N.
• reflectPDE. If 2h = π − 2kn and 2h = π + 2kσ + k 2 m − 2kn, then k(2σ + km) = 0.
• eliminate. If 2h = c − 2kn, 2σ = −km and 2c + kσ = −2n, then 4(2k + 1)n =
k 2 m − 8h.
28


Lluis Eriksson

Replica overlap in the continuum directed polymer

• recurrence. If 4(2k + 1)n = k 2 m − 8(d − um/2), then 4(2k + 1)n = (k 2 + 4u)m − 8d.
With u = 1/t and d = m′ this is (16).
• factorialStep. 2(2n + 3) ((n + 1)!)3 (2n + 1)! = (n + 1)2 (n!)3 (2n + 3)! for all natural
n.
• secondPower, thirdPower. 6 · (1!)3 = 3! and 15 · (2!)3 = 5!, the values 1/6 and 1/15.
• firstCorrection. q(q + 1) − 2q = q(q − 1) for rational q. Divided by 24 this is the
first small time coefficient from the two Gaussian moments 1/6 and 1/12.
• smallTimeStep. 4(2q + 1)(q + 1)q = 24q 2 + (4 + 8(q − 1)) q(q − 1). So the coefficient
q(q − 1)/24 is propagated by (16).
• shiftFactor. With sf(n) =
in Lemma N.

j<n j!: n! n! sf(n) = n! sf(n + 1), the factorial identity

∏

In reflectPDE, eliminate and recurrence the hypotheses are the analytic identities of
Section 14 evaluated at a point, taken as assumptions. Lean checks only that the conclusion
follows from them by algebra. The same remark applies to every item: the theorems
are about finite sums and polynomial identities, and their relevance to the continuum
statements is explained by the written proofs.
Exact computations The recorded output of verify.py is as follows.
• Ordered integrals and minors. For 512 arrays of positive step weights, the transfer
matrix evaluation of the discrete form of (8) is compared with direct enumeration of
ordered jump positions with their simplex volumes, and all 18432 two by two minors
are strictly positive.
• Records. 29245 comparisons transfer a left record to the maximal neighboring
arguments, as in (11).
• Last jump. For 42875 triples of arrays the hypotheses of the discrete form of Lemma
J are checked and then its conclusion. Tests confirm that the conclusion fails to be
reached when a hypothesis is violated.
• Recurrence (16), solution. For q = 1, . . . , 32 the polynomial mq in 1/t generated
by iterating (16) from m1 = 1/t is compared, coefficient by coefficient, with the
closed form in which the coefficient of t−i is the elementary symmetric polynomial
∏
∏
of degree q − i in 12 , . . . , (q − 1)2 times l<i 4(2l + 1)/ j<q 4(2j + 1). The leading
coefficient is compared with (14) and with the alternating sum for the moments of
EU (1 − U ). This checks the solution of (16), not its derivation. It prints the values
1, 1/6, 1/15, 3/70, 4/105, 10/231 of (14) for q ≤ 6.
• Recurrence (16), derivation.
The function expansions computes the 56 coefficients
√
∫ 1 √t b −q
of orders 0 to 6 in t of E( 0 e ) for q ≤ 8, by Wick’s formula for the unit bridge
and exact integration of polynomials over ordered simplices, and compares them
with (16). All agree.
• Collisions. 1024 factorial moments of the number of meetings of two independent finite
paths are compared with sums of squared joint masses over subsets of observation
times, the finite form of (7). One test exhibits joint masses proportional to the rows
(3, 1) and (1, 3), with uniform marginals, agreement probability 5/16 and product of
marginal agreement probabilities 1/4.
29


Lluis Eriksson

Replica overlap in the continuum directed polymer

The test file contains 56 tests, including negative tests of the input validation and of the
syntax scan. Checksums of all files are in SHA256SUMS in the archive.

References
[1] American Institute of Mathematics. The Kardar Parisi Zhang equation and universality
class. 2011. Open problems, 2.08.
[2] T. Alberts, K. Khanin and J. Quastel. The continuum directed random polymer. Journal of
Statistical Physics 154 (2014), 305 to 326. arXiv 1202.4403.
[3] S. Das and W. Zhu. Localization of the continuum directed random polymer. Probability
Theory and Related Fields 191 (2025), 1323 to 1399. arXiv 2203.03607.
[4] A. Dunlap, Y. Gu and L. Li. Localization length of the 1 + 1 continuum directed random
polymer. Annales Henri Poincaré 24 (2023), 2537 to 2555. arXiv 2211.07318.
[5] Y. Gu and T. Komorowski. Gaussian fluctuations of replica overlap in directed polymers.
Electronic Communications in Probability 27 (2022), 1 to 12. arXiv 2201.07097.
[6] S. Ganguly, V. Ginsburg and Z. Himwich. Temperature chaos in directed polymers. Preprint,
version 1 of 20 July 2026. arXiv 2607.18194.
[7] D. Dauvergne and F. Syed. Down the middle isometries for the Airy and KPZ sheets.
Preprint, version 1 of 22 September 2026, not refereed. arXiv 2609.26902.
[8] D. Dauvergne and F. Syed. Bulk heights of the KPZ line ensemble. Preprint, version 1 of 6
February 2026, not refereed. arXiv 2602.06876.
[9] X. Wu. Convergence of the KPZ line ensemble. International Mathematics Research Notices
2023, 18901 to 18957. arXiv 2106.08051.
[10] X. Wu. The KPZ equation and the directed landscape. Annals of Probability 54 (2026),
1212 to 1257. arXiv 2301.00547.
[11] E. Bates and S. Chatterjee. Localization in Gaussian disordered systems at low temperature.
Annals of Probability 48 (2020), 2755 to 2806. arXiv 1906.05502.
[12] E. Bates. Full path localization of directed polymers. Electronic Journal of Probability 26
(2021), paper 74. arXiv 1910.12012.
[13] G. Parisi. On the replica approach to random directed polymers in two dimensions. Journal
de Physique 51 (1990), 1595 to 1606.
[14] I. Corwin and A. Hammond. Brownian Gibbs property for Airy line ensembles. Inventiones
Mathematicae 195 (2014), 441 to 508. arXiv 1108.2291.
[15] N. O’Connell and J. Warren. A multi layer extension of the stochastic heat equation.
Communications in Mathematical Physics 341 (2016), 1 to 33. arXiv 1104.3509.
[16] C. H. Lun and J. Warren. Continuity and strict positivity of the multi layer extension
of the stochastic heat equation. Electronic Journal of Probability 25 (2020), paper 109. arXiv
1506.09030.
[17] W. Vervaat. A relation between Brownian bridge and Brownian excursion. Annals of
Probability 7 (1979), 143 to 149.

Lluis Eriksson

30

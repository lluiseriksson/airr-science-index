# The sharp stability region of the entropy power inequality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6PWAKJ5PV48CASDP/](https://airr.science/papers/ARR-2026-6PWAKJ5PV48CASDP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6PWAKJ5PV48CASDP/ARR-2026-6PWAKJ5PV48CASDP-v1.pdf](https://airr.science/papers/ARR-2026-6PWAKJ5PV48CASDP/ARR-2026-6PWAKJ5PV48CASDP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6PWAKJ5PV48CASDP` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave88
- **AIRR-RATING-1.4 Screening:** 7.74/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266pwakj5pv48casdp.v1](https://n2t.net/ark:/77985/a1arr20266pwakj5pv48casdp.v1)

## How to Cite

> Lluis Eriksson (2026). The sharp stability region of the entropy power inequality. AIRR.SCIENCE, ARR-2026-6PWAKJ5PV48CASDP (v1). https://airr.science/papers/ARR-2026-6PWAKJ5PV48CASDP/

```bibtex
@article{arr_2026_6pwakj5pv48casdp,
  author  = {Lluis Eriksson},
  title   = {{The sharp stability region of the entropy power inequality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6PWAKJ5PV48CASDP (v1)},
  url     = {https://airr.science/papers/ARR-2026-6PWAKJ5PV48CASDP/},
}
```

## Abstract

If a weighted sum barely increases entropy, how far can each summand be from a Gaussian? We determine the full limiting region for independent vectors in every fixed dimension, with finite entropies as the only assumption. For two equal weights the mean squared Hellinger distance to Gaussians of common covariance is at most the entropy deficit to first order, with sharp constant one in the convention used here. For R\'enyi divergence of order below one, the boundary has both flat and curved parts. Removing a small set accounts for the flat parts. The third Hermite degree accounts for the curvature. We also obtain the exact joint cost of relative entropy and quadratic transport under a standardized moment bound of any order above two. The proof separates large density ratios before expanding the convolution and localizes the estimate by Gaussian smoothing.

## Full Text

AIRR.SCIENCE · ARR-2026-6PWAKJ5PV48CASDP v1 [Mathematics] 19 Dec 2026

The sharp stability region of the
entropy power inequality
Lluis Eriksson
Abstract
If a weighted sum barely increases entropy, how far can each summand be from a
Gaussian? We determine the full limiting region for independent vectors in every fixed
dimension, with finite entropies as the only assumption. For two equal weights the mean
squared Hellinger distance to Gaussians of common covariance is at most the entropy deficit
to first order, with sharp constant one in the convention used here. For Rényi divergence
of order below one, the boundary has both flat and curved parts. Removing a small set
accounts for the flat parts. The third Hermite degree accounts for the curvature. We also
obtain the exact joint cost of relative entropy and quadratic transport under a standardized
moment bound of any order above two. The proof separates large density ratios before
expanding the convolution and localizes the estimate by Gaussian smoothing.

1

The question

Let m ≥ 2, d ≥ 1, wi > 0,
densities on Rd put
S=

X

Pm

ai Xi ,

i=1 wi = 1 and ai =

∆ = h(S) −

i

X

√

wi . For independent vectors Xi with

h(f ) = −

wi h(Xi ),

Z

f log f.

(1)

i

All displayed entropies in (1) are finite. Logs are natural. The Shannon entropy power inequality
gives ∆ ≥ 0, with equality for Gaussians of common covariance. Courtade, Fathi and Pananjady
[1, pp. 1 and 2] asked for a quantitative bound on simultaneous Gaussian approximation near
equality. One difficulty is that a tiny part of a distribution can carry most of its variance. A
second is that an arbitrarily fine pattern of gaps can disappear after one convolution.
Write G for the nonsingular Gaussian laws. Use the distances
2

H (f, g) =

Z p

( f−

√

log f r g 1−r
Dr (f ∥g) =
r−1
R

2

g) ,

(0 < r < 1).

In particular D1/2 = −2 log(1 − H 2 /2). The entropy in (1) is always Shannon entropy. Our
P
first conclusion is easy to state. Set b = 1 − i wi2 .
Theorem 1. For fixed d, m, w, r, as ∆ ↓ 0,
inf

Gi ∈G of common covariance

X


wi Dr (Xi ∥Gi ) ≤ max{1, r/b} + o(1) ∆.

(2)

i

The constant is optimal even for separate Gaussian fits. For squared Hellinger distance the
constant is max{1, 1/(2b)}.
The remainder is uniform in the laws for fixed parameters. No uniformity in dimension or at
a vanishing weight is implied.

1.1

The entire region

Fix orders 0 < ri < 1. Set Ri = inf G∈G Dri (Xi ∥G). For z ∈ [0, ∞)m define
(

F (z) =

min

0≤ri ui ≤zi

)
X

wi (zi − ri ui ) + Q(u) ,

i

Q(u) =

X
i

1

wi ui −

X 3/2 √

wi

i

!2

ui

.

(3)


Here ui measures the size of a smooth perturbation and zi − ri ui can be supplied by a hole in
P
the density. Cauchy gives Q(u) ≥ b i wi ui . Thus F is positive away from zero. It is continuous
by substituting ri ui = si zi , si ∈ [0, 1].
Theorem 2. The set of all limits of (Ri /∆)i along sequences with 0 < ∆ → 0 is
{z ≥ 0 : F (z) ≤ 1}.

(4)

Its polar, the set of all real c with c · z ≤ 1 throughout (4), is exactly
ci ≤ wi

X

(1 ≤ i ≤ m),

i

For c ≥ 0 in this polar, even the infimum of
at most ∆ + o(∆).

wi3
≤ 1.
wi − ri ci

(5)

i ci Dri (Xi ∥Gi ) over fits of common covariance is

P

z2

c2
1
2

2

5
5
( 12
, 12
)

( 65 , 65 )

z1

2

Nonnegative polar

Attainable errors

1
2

c1

Figure 1: Equal weights and r1 = r2 = 3/5. The curved part on the left ends at (5/3, 3/5) and
its reflection. The supporting vector there is (1/2, 5/18). A hole in the first density moves the
contact point towards (2, 0).

1.2

A moment constraint and the cost of distant mass
−1/2

Suppose now that each input has finite covariance Vi . Let Zi = Vi
standard Gaussian with density φ, and write
Ki = KL(Zi ∥γ),

Wi2 = inf E|Zi − G|2

where Rthe infimum is over couplings with G ∼ γ. Here KL(f ∥g) =
mp = |x|p dγ(x), and fix Bi > 0. Assume


E|Zi |p ≤ mp + Bi ,

(Xi − EXi ), let γ be

θ = 1 − 2/p,

A(s) =

R

f log(f /g). Take p > 2,

s
log(1/s)

θ

.

(6)

Theorem 3. Under (6), the vectors


(Ri /∆)i , (2Ki /A(∆))i , (Wi2 /A(∆))i


remain bounded as 0 < ∆ → 0. Their set of limits is exactly the set of (z, y, y) with z, y ≥ 0 and
F (z) +

X

yi

i

Bi

(1 − wi )

2

2/p

!1/θ

≤ 1.

(7)


2/p

For example, the sharp leading upper bound on Ki is 12 Bi (1−wi )−θ A(∆).
the scalar case
p Inp
with two equal weights and fourth moment at most 3 + B this becomes B/2 ∆/ log(1/∆).
Without the moment control, relative entropy can diverge at vanishing deficit. Take one input
to be a standard normal translated by L with independent probability q, keeping all others
standard normal. The deficit is at most the binary entropy of q, while the variance grows by
q(1 − q)L2 and the entropy grows by at most that same binary entropy. Send q to zero and
take L = 1/q.

1.3

Relation to earlier estimates

Courtade, Fathi and Pananjady [1] obtain transport stability under regularity assumptions and
give a variance obstruction. Eldan and Mikulincer [3] prove estimates for log concave measures.
Gavalakis, Kontoyiannis and Madiman [5, Theorem 6] study small entropic doubling under tail
and covariance control. Gavalakis and Kontoyiannis [4] study equality and weak stability. For
two equal weights, El Fartass, Gavalakis and Kontoyiannis [2, Theorem 1.4] prove qualitative
L1 approximation with common covariance and no moments. That result already treats the
difficult issue of compactness. We give an independent route from local estimates to arbitrary
input laws. Our claims concern the sharp quantitative boundary, including the coexistence of
different types of perturbation.
The upper bound has three steps. We charge large density ratios to the deficit using a label
visible in the sum. This permits a quadratic calculation on the remaining densities. Heat flow
then makes the local calculation applicable without any preliminary approximation hypothesis.
Finally we combine explicit perturbations to realize the boundary.

2

Separating large density ratios

All local arguments concern sequences. Write e ↓ 0, t =
Suppose
X
H 2 (fi , φ) = O(e)

√

e, L = log(1/e) and T =

√

2L.
(8)

i

for the densities fi of the Xi . Constants may depend on the bound here and the fixed parameters.
Choose κ > 0 with ai (1 + κ) < 1 for every i and fix R > 1 + κ so large that ai R > 2 for all i.
Use a fixed K > 4. The part where fi ≤ Kφ is the core. Split the rest into three sets by radius,
Ni : |x| ≤ (1 + κ)T,

Mi : (1 + κ)T < |x| ≤ RT,

Pi : |x| > RT.

Let ni , li , qi denote their masses, pi = ni + li +√qi and fi0 the conditional core density. Then
√
pi = O(e) since on the discarded set fi ≤ 4( fi − φ)2 . Write ∆0 for the deficit of the
independent cores. For a single exceptional label E at i, write ∆iE for the deficit with this
conditional input and all others in their cores. Zero mass terms are omitted.
Lemma 4. Given any fixed C∗ > 0, one can choose K large enough and η > 0 so that
∆ ≥ ∆ 0 + C∗

X
i

+

ni + 12

X

Z

wi

fi log(fi /φ) + ηL

X

Ni

i

X

X

i

i

(1 − wi − o(1))Lqi + 21

li

i

(li ∆iMi + qi ∆iPi ) − o(e).

(9)

Here the coefficient of Lqi can be taken to tend to 1 − wi from below.
Proof. Let J be the vector of the independent labels. The mixture identity for entropy gives
∆ = E∆J + I(S; J) −

X
i

3

wi H(Ji )

(10)


where H denotes discrete entropy and I mutual information. The identity follows by integrating
the logarithm of the mixture and subtracting the component entropies. Indeed a component
of mass p has likelihood ratio at most 1/p against the mixture, hence finite relative entropy.
The mixture logarithm is absolutely integrable under every component. Thus all conditional
entropies here are finite, even without moments. Each ∆J ≥ 0 by the entropy power inequality.
We use its usual finite entropy version. Equivalently, one can condition every input on a ball and
pass to the limit. The resulting conditional densities of each input and the sum converge in L1 ,
are bounded by twice the respective original densities for large balls, and their relative entropies
to those densities tend to zero by the likelihood bound. Truncating the original logarithms then
gives entropy convergence.
The probability of two or more exceptional labels is O(e2 ). Condition the sum on at most
one exception and denote its density by g. By the chain rule, I(S; J) is at least the sum over
single exceptions of their original probabilities times KL(giE ∥g), where giE is the corresponding
conditional output. This avoids any bound on a convolution of two exceptional densities. Write
p for the input probability of E. Each single probability is p(1 − O(e)). Also
H(Ji ) =

X

p log(1/p) + 1 + O(e2 ).


E=Ni ,Mi ,Pi

We may factor a common 1 − O(e) out of the lower estimate of the nonnegative terms in (10).
Replacing the label costs inside that factor costs O(e2 L). The core ratios fi0 /φ are bounded by
2K and H 2 (fi0 , φ) = O(e). Thus KL(fi0 ∥φ) = OK (e) by comparison of the two scalar integrands
on [0, 2K]. Their means are OK (t) by Cauchy. The same ratio and distance bounds, with
changed constants, hold for their sum by conditioning the product of ratios on the Gaussian
sum and contraction of Hellinger distance. Consequently ∆0 = OK (e) by writing each entropy
relative to φ and cancelling the individual second moments.
A bound on the output density. For a constant C independent of K and a finite CK ,
g(s) ≤ Cφ(s) + CK e.

(11)

q
√
In the core convolution use fi0 ≤ 2φ + 2( fi0 − φ)2 . Each error has integral O(e) and bounded
supremum depending on K. Every product term with an error has another factor available for
the supremum bound, including the term with only errors since m ≥ 2. In the terms with one
exceptional input use any core for the supremum and the exceptional probability O(e) for the
mass. Normalization costs at most a factor two.

Near exceptions. Write Y for the weighted sum of the other cores. Its density is bounded
by CK times the centered Gaussian with covariance (1 − wi )Id , and |EY | = OK (t). For
|x| ≤ (1 + κ)T , (11) implies
E[− log g(ai x + Y )] ≥ wi |x|2 /2 − C ′ − oK (1)

(12)

with C ′ independent of K. Indeed, choose ai (1 + κ) < v < 1. On |s| ≤ vT the second term of
(11) is oK (φ(s)). Outside, − log g is bounded below by a fixed constant for small e, and the
discarded second moment of ai x + Y is oK (1) by the Gaussian tail beyond (v − ai (1 + κ))T .
The cross term in the full moment is OK (tT ).
In ∆iE + KL(giE ∥g) the output entropy cancels. For E = Ni the remaining exceptional
contribution after subtracting the label cost is
−wi h(fi 1E /p) − wi (log(1/p) + 1) = wi E[log fi (Xi ) | E] − wi .
The other core entropies are bounded above independently of K for sufficiently small e, since
they tend to h(φ). Combining with (12) gives at least wi E[log(fi /φ) | E] − C ′′ per unit mass,

4


with C ′′ independent of K. Take K sufficiently large. This pays both near terms in (9) with
slack to absorb the common probability factor.
More distant exceptions. The law with density g has squared Hellinger distance OK (e) to
γ, by its mixture weights and the core estimate. Hence its probability outside vT is at most
2γ{|s| > vT } + OK (e). For E = Mi choose ai < v < ai (1 + κ). The conditional output is
outside vT with probability tending to one uniformly in the exceptional value. Binary data
processing gives
KL(giE ∥g) ≥ (v 2 − o(1))L
since a binary relative entropy at probabilities u, s is at least u log(1/s) − log 2. For E = Pi
choose 1 < v < ai R and obtain (1 − o(1))L. In both cases p log(1/p) ≤ p(L + 2 log L) + O(e/L2 )
by maximizing the difference over p. Subtracting the label costs leaves a positive multiple of
Lli and the indicated term for qi . We retain half of the two nonnegative conditional deficits. In
particular the loss in replacing each single probability by the common lower factor is harmless
even if an individual conditional deficit grows without bound. This proves (9).

3

The cost of a perturbation

Assume (8) and ∆ = O(e). Pass to subsequences whenever necessary. All function spaces in
this section use γ. Let
q
t−1 ( fi /φ − 1) ⇀ hi in L2 (γ).
(13)
The hi have mean zero by normalization. Replacing fi by fi0 has no effect on the weak limits.
The discarded sets have Gaussian mass O(e), their contributions are bounded in the scaled
norm, and renormalization costs O(e) before scaling. We choose coordinates so that
X

hi,1 = 0,

wi hi,2 = 0,

(14)

i

where the second index denotes projection onto the Hermite polynomials of that total degree.
We justify this choice in Section 4.
For each i take subsequential limits
di = lim e−1 KL(fi0 ∥φ),

νi = lim ni /e,

ρi = lim Lqi /e,

si = di − 2∥hi ∥22 .

These numbers are finite by Lemma 4 and the core estimates. In particular li + qi = O(e/L).
We give the analytic details behind the component si .
Lemma 5. One has si ≥ 0. With Ui = 2

2
k≥3 ∥hi,k ∥2 and Ci = ri /(1 − ri ),

P

ri Ui ≤ lim inf Ri /e ≤ lim sup Ri /e ≤ ri Ui + si + Ci νi ,
lim sup Dri (fi ∥φ)/e ≤ 2ri ∥hi ∥22 + si + Ci νi ,
lim sup H 2 (fi , φ)/e ≤ ∥hi ∥22 + si + νi .

(15)
(16)
(17)

Proof. For u, v ≥ 0 put
Jr (u, v) =

ru2 + (1 − r)v 2 − u2r v 2−2r
,
1−r

J1 (u, v) = u2 log(u2 /v 2 ) − u2 + v 2 .

Use continuous or extended values at zero. Then 0 ≤ Jr ≤ J1 by weighted arithmetic and
geometric means and exp x ≥ 1 + x. Also J1/2 = (u − v)2 and Jr is comparable to (u − v)2 for
fixed 0 < r < 1, by homogeneity and continuity of the quotient at u = v > 0. Integrated at
square roots of densities, J1 gives relative entropy, and Jr gives (1 − exp(−(1 − r)Dr ))/(1 − r).
Thus for errors O(e) the latter integral and Dr differ by O(e2 ).
5


Suppose (u − 1)/t ⇀ h, (v − 1)/t → k strongly, with u, v square roots of densities against
γ. On |u − 1| + |v − 1| ≤ δ, the ratio Jr /(u − v)2 equals 2r + oδ (1), also for r = 1. The
complement has vanishing measure. Removing it preserves weak limits of bounded sequences in
L2 . Nonnegativity and weak lower semicontinuity therefore give
lim inf e−1
For u =

q

Z

Jr (u, v) dγ ≥ 2r∥h − k∥22 .

(18)

fi0 /φ and 0 < r < 1 we further have
lim sup e−1

Z

Jr (u, v) dγ ≤ 2r∥hi − k∥22 + si .

(19)

Indeed, on the good set subtract Jr (u, v) from J1 (u, 1). The quadratic part after division by e is
2(1 − r)A2 + 4rAB − 2rB 2 for A = (u − 1)/t, B = (v − 1)/t. Its integrated lower limit dominates
the same expression at hi , k by strong convergence of B and weak lower semicontinuity. The
Taylor error is oδ (1) after integration. Off the good set use J1 (u, 1) ≥ Jr (u, 1). The change from
Jr (u, 1) to Jr (u, v) there costs o(e) in integral. To see this, on |v − 1| ≤ α|u − 1| it is at most
ωr (α)(u − 1)2 , with ωr (α) → 0. This follows by scaling all three arguments u, v, 1 by |u − 1|
and using uniform continuity on bounded sets and the quadratic expansion when the scaled
arguments tend to infinity. Elsewhere it is bounded by Cr,α (v − 1)2 , whose integral on that
exceptional set is o(e) by strong convergence. Let α and δ decrease to zero. This proves (19),
and (18) gives si ≥ 0.
Gaussian square roots relative to γ are differentiable in L2 in mean and covariance near
(0, Id ). Their derivative at increments (b, M ) is b · x/2 + (xT M x − tr M )/4, by differentiation
with Gaussian domination. The image is exactly degrees one and two. Every Gaussian fit
within O(t) in Hellinger distance of γ has parameters within O(t) of (0, Id ). Indeed its affinity
with γ is


det(V )1/4
−1
1 T
b
(I
+
V
)
b
exp
−
d
4
det((Id + V )/2)1/2
for mean b and covariance V . Each eigenvalue factor has a strict quadratic maximum at one and
vanishes at zero and infinity. Consequently fits within o(e) of Ri have subsequential derivatives
in these degrees, since the standard fit costs O(e) by comparability. Equation (18) for the
original density gives the lower bound in (15).
r
log(1 − pi ). Use (19)
For any Gaussian g, fi ≥ (1 − pi )fi0 gives Dr (fi ∥g) ≤ Dr (fi0 ∥g) − 1−r
first with k = hi,2 and then with zero. This proves the upper bounds, including (17) by setting
r = 1/2.
Lemma 6. In the coordinates (14), with C∗ > 1 + maxi Ci , put B = 2
lim inf ∆/e ≥ B + Q(U ) +

X

2
i wi ∥hi,2 ∥2 . Then

P


wi si + C∗ νi + (1 − wi )ρi .

(20)

i

Proof. Write b0i = fi0 /φ. Then (b0i − 1)/t ⇀ 2hi in L2 . The quotients are bounded there
since b0i ≤ 2K, and the square of the root increment divided by t tends to zero in L1 . Let
P
Gi be independent standard normals and G = i ai Gi . The density ratio of the core sum to
Q 0
φ is E[ i bi (Gi ) | G]. On expanding the product, terms with two or more increments have
norm OK (t2 ) by independence and contraction. On degree k, the map u 7→ E[u(Gi ) | G] is
multiplication by aki after identifying the Gaussian spaces. This follows by conditioning the
generating function exp(v · Gi − |v|2 /2) and comparing powers of v. The Hermite polynomials
are complete, for orthogonality to all polynomials makes the entire Gaussian Laplace transform
vanish identically. Each degree has finite dimension and ai < 1, so these maps are compact.
P
P
Thus the output ratio minus one divided by t converges strongly to 2 k≥1 i aki hi,k . Its
P P k
relative entropy divided by e tends to 2 k ∥ i ai hi,k ∥22 . Indeed the ratio is bounded by (2K)m
6


and the squared scaled increments are uniformly integrable. The core means are o(t) by (14).
Expressing the entropies relative to φ cancels the second moments up to products of these
means. It follows that
X
X X
lim ∆0 /e =
wi di − 2
∥ aki hi,k ∥22 .
(21)
i

k≥3

i

In the direct sum of degrees at least three, the triangle inequality bounds the subtracted term
P 3/2 √
by ( i wi
Ui )2 . Apply (9).

4

From local to unrestricted estimates

Define D∗ = inf i wi H 2 (fi , gi ) over Gaussians of common covariance. This distance squared is
invariant under separate translations and a common invertible linear transformation, as is (1).
When D∗ is sufficiently small, the infimum is attained. In fact a minimizing sequence is close to
any one good fit by the triangle inequality for the weighted product distance. Transform that
fit to the standard one. The affinity formula in Lemma 5 then confines the parameters to a
compact set of nonsingular fits. At a minimizer transform again so that the fitting Gaussians
are standard. Differentiating the squared distances as in Lemma 5 makes the root differences
orthogonal to the separate linear directions and, after weighted summation, to the common
quadratic directions. This gives (14).
P

A uniform local estimate. For all sufficiently small D∗ we have
∆ ≥ 21 min(1, 2b)D∗ .

(22)

Otherwise take a violating sequence with e = D∗ ↓ 0. The normalized inputs satisfy (8),
∆ = O(e) and (14). By (17),
1 ≤ (B +

X

wi Ui )/2 +

i

Now (20) and Q(U ) ≥ b

X

wi (si + νi ).

i

P

i wi Ui give a lower limit of ∆/e at least min(1, 2b), a contradiction.

√
Gaussian smoothing. For bounded inputs add independent uGi for u ≥ 0. The deficit is
nonincreasing by the usual heat proof of the entropy power inequality [6]. Indeed at positive u
the entropy derivative is half the Fisher information by integration by parts. The output score
is the conditional expectation of the sum of input scores multiplied by ai , by differentiating
P
the convolution and using a2i = 1. Jensen and independence give the sign. Bounded input
supports justify differentiation for u > 0 by Gaussian bounds. At zero, convolution increases
entropy by concavity, and lower semicontinuity of relative entropy to γ together with second
moment convergence gives the reverse limiting inequality. The same applies to the sum.
These bounded inputs need only be bounded in support. Indeed at positive times the
logarithm of each smoothed density grows at most quadratically since the input lies in a fixed
ball, and the density derivatives decay at Gaussian rates locally uniformly in time. No such tail
condition is used at time zero.
√
Along this path D∗ is continuous by L1 continuity of Gaussian smoothing and the distance
√
inequality. It tends to zero at infinity by dividing all inputs by u and using translation
continuity of the Gaussian density. Fix a positive level within the range of (22). If the initial
deficit is smaller than the right side at that level, D∗ can never cross the level. This proves (22)
for sufficiently small deficit. Conditioning on balls as in the proof of Lemma 4 gives the same
conclusion for all inputs in (1). Here the level is fixed before conditioning. Neither the gap nor
the threshold for applying it depends on the supporting balls. In particular we now have (8)
with e = ∆ after fitting.

7


Consequences. Set e = ∆ henceforth unless specified. Take limits zi = lim Ri /e on a
subsequence. By Lemma 5 these ratios are bounded and 0 ≤ zi − ri Ui ≤ si + Ci νi . Lemma 6
therefore yields
X
F (z) +
(1 − wi )ρi ≤ 1.
(23)
i

The polar of (4) follows directly by homogeneity. The independent nonnegative variables
zi − ri ui demand ci ≤ wi . The other requirement is
!2
X 3/2

wi x i

i

≤

X

(wi − ri ci )x2i

(xi ≥ 0).

i
3/2

All diagonal entries are positive since ri < 1. Cauchy with equality at xi = wi /(wi − ri ci )
gives exactly (5). For nonnegative c the common standard fit in the chosen coordinates suffices
by (16), since ci ri ≤ wi also pays for B. For ri = r, substituting ci = λwi gives λ ≤ min(1, b/r).
This proves the upper bounds in Theorems 1 and 2. The Hellinger assertion follows by the local
equivalence with D1/2 , since any fit of cost O(e) has each error O(e).

5

Relative entropy and transport

We establish the upper inclusion in Theorem 3. Both the moment condition and the errors
computed after standardizing each input are invariant under the preceding transformations.
Indeed the standardized laws change only by orthogonal transformations.
Control of the fitted coordinates. In these coordinates the means tend to zero and the
covariances tend to Id . To see this, project onto any unit vector. The resulting scalar has the
form µ + σZ with EZ = 0, EZ 2 = 1, E|Z|p ≤ mp + Bi . If a sequence of projection deviations σ
tends to infinity, tightness forces Z + µ/σ → 0 in probability. The shifts must be bounded by
tightness of Z. Uniform integrability of Z 2 then contradicts unit variance. Thus all deviations
are bounded, as are the means by tightness. This gives bounded p moments in the fitted
coordinates. Total variation convergence now yields the claimed first and second moments, and
lim sup E|Xi |p ≤ mp + Bi by convergence of the affine standardizations to the identity.
Fix an input, suppress its index, and write P = Pi , q = qi , f = fi . The contribution of the
complement of P to
the p moment has lower limit at least mp by integrating first on fixed balls.
R
Hence with EP = P |x|2 f ,
EP ≤ q θ (Bi + o(1))2/p ,

2/p

lim sup EP /A(e) ≤ Bi ρθi .

(24)

Lemma 7. For each input under (6),
Wi2 = EPi + o(A(e)).

2Ki = EPi + o(A(e)),

Proof. We claim KL(f ∥φ) ≤ EP /2 + O(e). The core contributes at most KL(f 0 ∥φ) = O(e) by
its normalization, and the near contribution is O(e) by (9). On either remaining set E of mass
p′ the conditional output entropy is bounded below independently of e: convolving with one
scaled core gives a uniformly bounded density. The other core entropies are bounded above.
Hence
Z
wi
f log f ≤ p′ ∆iE + O(p′ ) + wi p′ log p′ ≤ O(e)
E

by (9). On Mi the second moment costs O(Lli ) = O(e). These estimates prove the claim.
The Gaussian matching mean and covariance minimizes relative entropy over Gaussians, by
integrating the quadratic log densities. Thus 2Ki ≤ EP + O(e). Talagrand’s Gaussian transport
inequality [7] gives Wi2 ≤ 2Ki . Conversely in every coupling of Zi with G ∼ γ, let E denote the
8


event that the corresponding Xi lies in P . Then E[|G|2 1E ] = O(e), by splitting at |G| = 2T
and using q = O(e/L). The second moment of Zi on E is EP + o(A(e)) p
by the convergence
of its affine transformation, (24) and Cauchy. The cross term on E is O( eA(e)) = o(A(e)).
Restricting the transport cost to E gives the lower bound.
Combining Lemma 7 with (24) and (23) proves the required necessity. In particular the
logarithm in (6) comes from the information visible about a rare input in the sum.

6

Realizing every point

Choose z, y in (7) and a minimizer u in (3). Set
vi = zi − ri ui ,

2/p

X

ρi ≥ (yi /Bi )1/θ ,

(1 − wi )ρi = 1 − F (z).

i

Such ρi exist by assigning any slack to one input. We construct a sequence with parameter
e and ∆/e → 1. To obtain (4) alone simply use y = 0. All perturbations can act in the first
coordinate alone, leaving independent standard normals in the other coordinates.
√
Smooth part and holes. Let H∗ (x) = (x31 − 3x1 )/ 6. Choose bounded functions H of
unit L2 (γ) norm orthogonal to degrees zero through two, tending in L2 to H∗ . For example,
truncate H∗ to |x1 | ≤ j, subtract a multiple of x1 1|x1 |≤1 to remove the linear component, and
normalize. With H fixed, start with likelihood ratios
√
√
1 + t 2ui H,
t = e.
These are positive for small e. Delete the slab |x1 | ≤ bi (e) of Gaussian probability evi and
renormalize. Call the resulting independent variables Yi . Their density ratios are bounded, the
normalizing denominators are 1 − evi + OH (et), and
KL(Yi ∥γ)/e → ui + vi ,

Ri (Yi )/e → ri ui + vi .

(25)

For the first identity expand before deletion and integrate the normalization term. For the
second, the standard fit has Dri /e → ri ui + vi by integrating Jri . On
p the slab Jr (0, 1) = 1
and on its complement the root increment divided by t differs from ui /2 H by OH (t). For
any competing fit of cost O(e) its root increment divided by t converges along a subsequence
in L2 to a Gaussian tangent k as above. The fitted probability of the slab is evi + o(e) by
strong
p convergence and Cauchy. On the complement the argument of (18) gives at least
2ri ∥ ui /2 H − k∥22 in the scaled integral, which is at least ri ui . This proves (25) for the
infimum.
p
The scaled root increments converge weakly to ui /2 H. The calculation of (21) applies
directly to these bounded ratios and yields
lim ∆(Y )/e =

e→0

X

wi (ui + vi ) −

i

X
k≥3

X k/2 √

wi

!2

ui

∥Hk ∥22 ,

i

where Hk denotes the degree k projection of H. As H approaches the normalized cubic, the
right side tends to F (z). This uses continuity in L2 of the displayed quadratic form.
Distant translates. For each ρi > 0 independently translate Yi in the first coordinate with
probability qi = ρi e/L, independently of the Yi . Take the shift to be
Mi′ = d′i (L/e)1/p ,

0 < d′i < (Bi /ρi )1/p .

9


Choose these constants so p
the ai d′i are distinct. Indices with ρi = 0 undergo no shift. Each
coefficient d′i can approach yi /ρi , including zero, by the choice of ρi . Use the resulting Xi in
(1).
For fixed positive distinct weighted coefficients, each input reveals its shift indicator with
error o(e2 ) by nearest center decoding. The output reveals the whole vector of indicators with
error O(e2 /L2 ) + o(e2 ) by decoding just the zero and single shifts. Indeed multiple shifts have
this probability bound and the unshifted sum has density bounded by a fixed multiple of φ.
The separation of the selected centers is a positive constant times (L/e)1/p . The conditional
label entropies are consequently o(e), by first recording whether decoding failed and then the
label on failure. Since the binary entropy at qi is ρi e + o(e), the mixture identity for these
translations gives
X
∆(X) = ∆(Y ) + e (1 − wi )ρi + o(e).
(26)
i

The shifts do not change (25) for the Ri at scale e. Indeed the two root densities differ in
√
norm by O( qi ) = o(t). For a Gaussian fit within O(t) of one root, both Jr integrals differ by
o(e). Pointwise, varying the first argument by at most α times the gap between the arguments
changes Jr by at most ωr (α) times the squared gap, by the same scaling argument as in (19).
Elsewhere use a constant times the squared change, with constant depending on α. This applies
to approximate minimizers in either direction by comparability to squared Hellinger distance.
For fixed H, d′i the means and covariances of the unshifted variables are OH (e) and Id + OH (e)
respectively, by orthogonality and the slab construction. Their entropies differ from h(γ) by
OH (e). The shifted covariances gain qi (1 − qi )(Mi′ )2 in the first direction, their means still
tend to zero and their entropies change by O(e). Thus the standardized p moments tend to
mp + ρi (d′i )p by conditioning on the shift and using the Gaussian domination of the base laws.
The bounds in (6) hold with strict inequality eventually. From the log determinant in the
entropy of the matching Gaussian,
2Ki /A(e) → ρi (d′i )2 .
The transport cost has the same limit by Talagrand and the restriction argument of Lemma 7
on the shift event. In that argument a coupling can be extended by drawing the shift indicator
from its conditional law given the input. The limit for an unshifted index is zero.
Finally let the bounded functions tend to the cubic and the constants tend to their desired
values. At each stage take e sufficiently small for all the preceding estimates to have errors
tending to zero in their stated scales and for the moment bounds to hold. Equation (26) gives
∆/e → 1 and hence A(∆)/A(e) → 1. This proves sufficiency in Theorems 2 and 3. Sharpness in
Theorem 1 also follows from the polar. Explicitly, holes alone attain the coefficient one and
√
√
ui proportional to wi attains r/b after normalization. For equal weights either construction
can use identical laws without any distant translates.

7

Computing the boundary

The minimization in (3) requires only a sort and onepscalar equation. Discard zero coordinates
of z without changing the other weights. Put ti = zi /(ri wi ) on the retained indices. Write
P
ui = wi x2i so that 0 ≤ xi ≤ ti . After subtracting wi zi the expression to minimize becomes
!2
X

wi2 (1 − ri )x2i −

i

X

wi2 xi

.

i

Replace the last term by mina≥0 (a2 − 2a i wi2 xi ). For given a the minimum in each coordinate
is attained at
X
xi = min{ti , a/(1 − ri )},
a=
wi2 xi
(27)
P

i

10


where the second relation imposes stationarity in a. Indeed the minimized expression as a
P
function of a has derivative 2(a − i wi2 xi ), including at the breakpoints by continuity. If
P 2
P 2
i wi /(1 − ri ) ≤ 1 take a = 0. Otherwise there is a unique positive root since
i wi xi /a starts
above one, decreases strictly after the first breakpoint and tends to zero. This root gives the
global minimum. Sorting (1 − ri )ti locates it by linear equations on successive intervals. In
particular rational ti , wi , ri require only rational arithmetic.
For positive zi and a > 0, set ci = wi (1 − a/xi )/ri . Then ci ≤ wi , the curved constraint in (5)
is tight by (27), and ci = wi whenever vi = zi − ri ui > 0. Equality holds in the polar Cauchy
√
3/2
inequality because ui = awi /(wi − ri ci ). Thus c · z = F (z). When a = 0 take c = w on the
retained indices. These statements give certificates on the coordinate subspace if some zi = 0.

7.1

Two consequences

√
For two independent copies with common law X in fixed dimension, write J = h((X +X ′ )/ 2)−
h(X). Then
inf Dr (X∥G) ≤ (max{1, 2r} + o(1))J.
G∈G

√
In particular inf G∈G ∥fX − fG ∥1 ≤ (2 + o(1)) J by Cauchy. We make no sharp constant
claim for this last conversion. The square root order is necessary, for a fixed bounded nonzero
perturbation orthogonal to degrees through two has positive L1 (γ) distance from the finite
dimensional Gaussian tangent space. Indeed a Gaussian within O(t) in L1 of the standard law
has parameter changes O(t), by evaluating its characteristic function on a fixed ball to control
covariance and then mean. Its density has the resulting linear expansion in L1 .
For a concrete way to see the need for the two constraints in (5), return to Figure 1. Testing
only degrees of smooth perturbations would permit c = (11/20, 0), since 1/(4 − 24c1 /5) + 1/4 < 1
there. A hole in the first input gives z = (2, 0), violating that estimate. Conversely c = (1/2, 1/2)
survives every test by holes alone and fails at z = (6/5, 6/5). The lost information in a small
set and the attenuation of a smooth cubic are both needed for the sharp answer.

References
[1] T. A. Courtade, M. Fathi and A. Pananjady. Wasserstein stability of the entropy power
inequality for log concave densities. arXiv 1610.07969v1 (2016).
[2] N. El Fartass, L. Gavalakis and I. Kontoyiannis. L1 stability of the entropy power inequality
in Rd without moment assumptions. arXiv 2611.27790 (2026).
[3] R. Eldan and D. Mikulincer. Stability of the Shannon Stam inequality via the Föllmer
process. arXiv 1903.07140 (2019).
[4] L. Gavalakis and I. Kontoyiannis. Conditions for equality and stability in Shannon’s and
Tao’s entropy power inequalities. arXiv 2509.14021 (2025).
[5] L. Gavalakis, I. Kontoyiannis and M. Madiman. The entropic doubling constant and
robustness of Gaussian codebooks for additive noise channels. arXiv 2403.07209 (2024).
[6] O. Rioul. Information theoretic proofs of entropy power inequalities. arXiv 0704.1751 (2007).
[7] M. Talagrand. Transportation cost for Gaussian and other product measures. Geometric
and Functional Analysis 6 (1996), 587 to 600.

11

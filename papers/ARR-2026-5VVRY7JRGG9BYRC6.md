# Sharp local bounds for Gaussian replacement

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5VVRY7JRGG9BYRC6/](https://airr.science/papers/ARR-2026-5VVRY7JRGG9BYRC6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5VVRY7JRGG9BYRC6/ARR-2026-5VVRY7JRGG9BYRC6-v1.pdf](https://airr.science/papers/ARR-2026-5VVRY7JRGG9BYRC6/ARR-2026-5VVRY7JRGG9BYRC6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5VVRY7JRGG9BYRC6` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave164v2
- **AIRR-RATING-1.4 Screening:** 7.28/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265vvry7jrgg9byrc6.v1](https://n2t.net/ark:/77985/a1arr20265vvry7jrgg9byrc6.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp local bounds for Gaussian replacement. AIRR.SCIENCE, ARR-2026-5VVRY7JRGG9BYRC6 (v1). https://airr.science/papers/ARR-2026-5VVRY7JRGG9BYRC6/

```bibtex
@article{arr_2026_5vvry7jrgg9byrc6,
  author  = {Lluis Eriksson},
  title   = {{Sharp local bounds for Gaussian replacement}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5VVRY7JRGG9BYRC6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5VVRY7JRGG9BYRC6/},
}
```

## Abstract

6pt sea 8pt Does adding a Gaussian give more entropy than adding an independent copy? We prove a sharp local comparison at the Gaussian law. If the sum of two independent copies is log concave, replacing one copy by a Gaussian of matching variance leaves at most a quarter of the entropy deficit to leading order. The same constant holds for excess Fisher information. A second version uses a Laplace transform bound and permits irregular densities. For n copies, retaining k<n of them gives a sharp factor k^2/n^2. The proof separates the frequencies that survive replacement from those that can contribute only to the original sum.

## Full Text

AIRR.SCIENCE · ARR-2026-5VVRY7JRGG9BYRC6 v1 [Mathematics] 18 Dec 2026

PROBABILITY

/

INFORMATION THEORY

Sharp local bounds for Gaussian replacement
Lluis Eriksson
Does adding a Gaussian give more entropy than adding an independent copy? We prove a
sharp local comparison at the Gaussian law. If the sum of two independent copies is log
concave, replacing one copy by a Gaussian of matching variance leaves at most a quarter of
the entropy deficit to leading order. The same constant holds for excess Fisher information.
A second version uses a Laplace transform bound and permits irregular densities. For
n copies, retaining k < n of them gives a sharp factor k 2 /n2 . The proof separates the
frequencies that survive replacement from those that can contribute only to the original
sum.

1 The comparison
Let X1 , . . . , Xn be independent copies of a real random variable X of mean zero and
variance one. Take G standard Gaussian, independent throughout. Write γ for its law, ϕ
for its density and h for differential entropy in nats. Put
√
)
(
)
(
X1 + · · · + Xk + n − k G
X1 + · · · + Xn
√
√
,
Tk = L
(1 ≤ k < n).
P =L
n
n
Write p = dP/dγ when it exists. For a standardized law Q with relative density q = dQ/dγ
write
D(Q) = h(G) − h(Q) =

Z

q log q dγ,

J(Q) = I(Q) − 1 =

Z

|q ′ |2
dγ.
q

Here I denotes translation Fisher information. Use weak derivatives, with J =
R √
4 |( q)′ |2 dγ and infinite cost outside that Sobolev space. The Fisher identity follows by
integration by parts with cutoffs. Set both costs to infinity for a law without density.
Theorem 1. Fix n ≥ 2. Suppose either that P has a log concave density or that, for fixed
M ≥ 1,
Z
2
etx dP (x) ≤ M et /2
(t ∈ R).
(1)
As 0 < D(P ) → 0, for H = D and also for H = J when J(P ) < ∞,
(

H(Tk ) ≤

)

k2
+ o(1) H(P ).
n2

(2)

If J(P ) = ∞, then J(Tk ) < ∞ and we set the Fisher ratios to zero.
For each cost separately the set of all limit vectors of H(Tk )/H(P ) is
⎧(
⎨

k2
α 2
⎩
n

)

⎫
⎬

:0≤α≤1 .
1≤k<n

⎭

All points are attained with finite costs by smooth, even, strongly log concave inputs
satisfying (1) for the sum with M = 1.


Lluis Eriksson

Gaussian replacement

The original question. For n = 2, Nayar’s AIM Problem 4.6 [1] asks for D(T1 ) ≤ D(P )
and J(T1 ) ≤ J(P ) with only a variance assumption. Centering and scaling the two sums
preserves both comparisons. Eskenazis, Nayar and Tkocz [2, Question 11] pose the entropy
question and give a positive result for Gaussian scale mixtures. For unequal laws even
symmetric log concave inputs can fail the entropy comparison [3]. For independent copies,
Gavalakis, Kontoyiannis and Madiman [4, arXiv version, Theorem
√ 4] give the global bound
D(T1 ) ≤ D(P ) + 12 log(2/φ) in dimension one, where φ = (1 + 5)/2.
Theorem 1 gives both strict inequalities throughout a punctured neighborhood under
either hypothesis. The size of this neighborhood is qualitative. Every standardized log
concave input sufficiently close in relative entropy to the Gaussian qualifies, by closure
under convolution and D(P ) ≤ nD(L(X)) by data processing. No lower bound on the
density, control of its derivatives or symmetry is required. Theorem 8 gives a separate
explicit result with density bounds. The general comparisons remain open here. Section 9
shows why the sharp local factor in Theorem 1 cannot extend to arbitrary laws.
Theorem 2. Under the log concavity hypothesis, on any sequence as in Theorem 1,
J(Tk )
D(Tk )
≤
+ o(1).
J(P )
D(P )
Entropy along sums. Artstein, Ball, Barthe and Naor [5] proved monotonicity of
entropy for normalized sums of independent copies. Ball, Barthe and Naor [6] quantified
the entropy jump under a spectral gap, and Johnson and Barron [7] used Fisher information
inequalities to study rates of Gaussian approximation. For sums with a growing number of
terms, the Edgeworth expansions of Bobkov, Chistyakov and Götze [8, 9] express leading
entropy and Fisher costs through Gaussian polynomial corrections. Here n stays fixed
while the input varies. The quadratic expansions and Hermite norms below are classical
tools. The issue is their accuracy relative to the small deficit of the sum.
What makes the constant sharp. In a regular perturbation of a Gaussian input,
the first variation of the sum has n identical contributions. Replacement retains k of
them. Squaring predicts (2). This reasoning misses sequences on which the linear term is
exponentially suppressed. We will see sequences with any limiting fraction of the predicted
entropy deficit. Luo [10, Appendices C and D] uses oscillatory perturbations for the
distinct problem of entropy concavity in the weights. Here we tune two frequencies to
balance different orders of the convolution. The output deficit can be arbitrarily small
compared with the input deficit.
Plan. The transform of the original sum has the form 1 + F = B n . After replacement
it is B k . On an inner disk B is close to one. Farther out B k − 1 is small in a Gaussian
integral relative to the available error. A narrow annulus separates these regions. An
entire function of finite Gaussian square norm can put only a small fraction of its mass
there. For log concave densities we have to work on a strip. We obtain its required width
by applying a theorem on convolution roots to distributions tilted at the boundary of the
region where small entropy controls the density. Throughout the proof n is fixed and limits
are sequential. We use o(1) for a quantity tending to zero along any sequence satisfying
the stated conditions. Constants can depend on n and on M in (1).
2


Lluis Eriksson

Gaussian replacement

2 Tilting at the edge
Write N (0, s2 ) for the centered Gaussian law of variance s2 and ϕs for its density. For a
positive measure Q on R and real a define its translated tilt
2

Qa (dy) = ea(y+a)−a /2 Q(d(y + a)).
Its mass may be infinite. Direct substitution gives (Qa )b = Qa+b . Also γa = γ, and if
Q = qγ then Qa (dy) = q(a + y)ϕ(y) dy.
For a positive, locally finite measure ν and 1 ≤ k ≤ n write ν [k] for the image of the k fold
√
product of ν under the map (x1 , . . . , xk ) 7→ (x1 + · · · + xk )/ n. We call ν [n] the normalized
sum of n copies of ν. Let λ = L(X). Then P = λ[n] and Tk = λ[k] ∗ N (0, (n − k)/n). The
√
√
2
2
factor eax−a /2 at x = (x1 + · · · + xn )/ n is the product of the factors e(a/ n)xi −a /(2n) ,
√
and a shift of every coordinate by a/ n shifts x by a. By Tonelli’s theorem, as identities
between positive measures,
Pa = (λa/√n )[n] ,

(Tk )a = (λa/√n )[k] ∗ N (0, (n − k)/n).

(3)

The Gaussian factors are unchanged since γa/√n = γ. We keep all masses in these formulas.
The half line question goes back to Kolmogorov. See Titov [11] and Le Cam [12]. We
need the following version with unspecified mass.
Lemma 3. Let ν be a finite positive measure and n ≥ 2. If the normalized sum of n
copies of ν agrees with γ on x < 0, then ν = γ.
2

Proof. Write f (z) = ezx dν and g(z) = ez /2 . All negative real exponential moments exist
by taking the nth power. In the closed left half plane |f n − g n | ≤ C, since the difference
of the convolution measures before normalization is supported on [0, ∞). We claim f − g
is bounded there. Indeed, where |g| ≤ K this is immediate. The region |g| > K > 1 in
√
this half plane is connected, being given for z = u + iv by u < − v 2 + 2 log K. For large
K, f /g lies in disjoint small disks about the nth roots of unity. Positivity on the real axis
selects the disk about one. Factoring the difference of powers gives
R

|f − g| ≤ Cn C|g|1−n
there. This also gives faster than exponential decay on the negative real ray.
Let η = ν − γ. For a smooth test ψ compactly supported in x < 0, pair e−tx η with
etx ψ for t > 0. The Fourier transform of the first factor is uniformly bounded. That of the
second tends to zero in L1 , by two integrations by parts and the exponential decay on the
support. Hence η is supported on [0, ∞). Push it forward by x 7→ e−x to ρ on [0, 1]. Its
moments mj = f (−j) − g(−j) decay faster than exponentially, so its Cauchy transform
P
agrees off [0, 1] with j≥0 mj z −j−1 by continuation from |z| > 1. This extends through
the positive axis with real values. Stieltjes inversion gives zero measure there. No mass
maps to zero.
3


Lluis Eriksson

Gaussian replacement

The range of the tilts. Fix n ≥ 2 and let λ range over all standardized input laws
for which P = λ[n] has a log concave density and 0 < E = 2D(P ) < 1. Define R > 0 by
2
E = e−R /2 . Choose a log concave version of the Lebesgue density pϕ of P . No shape or
density condition is imposed on λ itself. Write Tk = (1 + vk )γ and put
fa (y) = p(a + y)ϕ(y),

lk,a (y) = (1 + vk (a + y))ϕ(y),

νa = λa/√n .

Thus fa and lk,a are the densities in (3). For b ≥ 0 use
Nb (g) = sup eb|y| |g(y)| +
y∈R

Z

eb|y| |g(y)| dy.

R

Lemma 4 (Tilting at the entropy edge). For every fixed L, b ≥ 0 and ϵ > 0 there is
R0 (n, L, b, ϵ) such that for every such input with R ≥ R0 , every |a| ≤ R + L and every
1 ≤ k < n, the tilts in (3) and νa are finite and
′
Nb (fa − ϕ) + Nb (lk,a − ϕ) + Nb (lk,a
− ϕ′ ) ≤ ϵ,

sup

Z

2

etx dνa (x) − et /2 ≤ ϵ.

(4)

|t|≤b

In particular Pa and (Tk )a tend to γ in total variation, including convergence of their
masses. Along every such sequence νa converges weakly to γ as well.
The obstacle occurs near a = R. Entropy alone gives local information on just one side
of the translated origin. We first work at R − 2, where this information controls two tails
at a single exponential rate. The convolution identity then lets Lemma 3 identify the limit
on the missing half line. Only after this step can we use arbitrary fixed rates.
Sublemma 4.1 (Local entropy estimate). For any a ∈ R and compact interval K, put
θ = 12 exp((a2 − R2 )/2 + supy∈K ay). Then
Z

q

2

( p(a + y) − 1) ϕ(y) dy ≤ θ,

K

Z
K

√
|fa − ϕ| dy ≤ θ + 2 θ.

√
Proof. The scalar inequality ( t − 1)2 ≤ t log t − t + 1 for t ≥ 0 follows by writing the
√ √
√ √
R √
difference as 2 t ( t log t − t + 1) and using continuity at zero. Thus ( p − 1)2 dγ ≤
2
D(P ). On substituting x = a + y, the ratio ϕ(y)/ϕ(x) = eay+a /2 bounds the first integral
√
√
by θ. Use |p − 1| ≤ ( p − 1)2 + 2| p − 1| and Cauchy Schwarz with γ(K) ≤ 1 for the
second.
Sublemma 4.2 (Local uniform convergence). Let I be an open interval and f a continuous,
strictly positive function on I. Let fj be nonnegative log concave functions on R such that
R
R
K fj → K f for every compact interval K ⊂ I. Then fj → f uniformly on every compact
subset of I.
Proof. Fix [α, β] ⊂ I with α < β and choose α2 < α1 < α and β < β1 < β2 in I. Put
c=

1
min f > 0,
2 [α2 ,β2 ]

m=1+

Z β2
α2

f,

ℓ=

β1 − α1
.
2
4


Lluis Eriksson

Gaussian replacement

For all large j the integrals of fj over [α2 , α1 ] and [β1 , β2 ] exceed c times the lengths of these
intervals, and the integral over [α2 , β2 ] is at most m. Hence there are points y1 ∈ [α2 , α1 ]
and y2 ∈ [β1 , β2 ] with fj (yi ) ≥ c for i = 1, 2. By log concavity fj ≥ c on [y1 , y2 ], which
contains [α1 , β1 ].
For an upper bound let x ∈ [α1 , β1 ] and suppose H = fj (x) ≥ c. One of the points
y1 , y2 , call it y, has distance at least ℓ from x. For θ ∈ [1/2, 1],
√
fj (θx + (1 − θ)y) ≥ H θ c1−θ = c (H/c)θ ≥ cH.
√
These points fill a segment of length at least ℓ/2 inside [α2 , β2 ]. Therefore (ℓ/2) cH ≤ m,
that is H ≤ 4m2 /(ℓ2 c). Thus for all large j the concave functions uj = log fj satisfy
|uj | ≤ M on [α1 , β1 ], with M independent of j.
For α ≤ x < y ≤ β, monotonicity of the slopes of a concave function gives
−

2M
uj (β1 ) − uj (y)
uj (y) − uj (x)
uj (x) − uj (α1 )
2M
≤
≤
≤
≤
.
β1 − β
β1 − y
y−x
x − α1
α − α1

So the uj are uniformly bounded and uniformly Lipschitz on [α, β]. By the theorem of
Arzelà and Ascoli every subsequence has a further subsequence along which uj converges
R
R
uniformly on [α, β] to a continuous u. Then fj → eu uniformly there, so K eu = K f for
every interval K ⊂ [α, β], and eu = f by continuity. Since the limit does not depend on
the subsequence, the whole sequence converges uniformly on [α, β].
The hypothesis of Sublemma 4.2 holds if fj → f in L1 (K) for each such K. It also
holds if the fj are densities of finite measures converging weakly to a measure which has
density f on I, because the limit gives no mass to the endpoints of K.
Sublemma 4.3 (Exponential weights). Let fj be nonnegative log concave functions on R.
(a) If fj → ϕ uniformly on compact subsets of (−∞, 2), then for all large j
fj (y) ≤ e−(|y|−1)/2

(|y| ≥ 1).

(b) If fj → ϕ uniformly on compact subsets of R, then for every b ≥ 0
Nb (fj − ϕ) −→ 0.
Proof. Let uj = log fj , a concave function with values in [−∞, ∞). If x1 < x2 and uj is
finite at both points, then concavity gives the secant bound
uj (y) ≤ uj (x2 ) +

uj (x2 ) − uj (x1 )
(y − x2 )
x2 − x1

(y ≥ x2 ),

by expressing x2 as a convex combination of x1 and y. This includes fj (y) = 0. Applying
the bound to fj (−y) controls the other tail.
(a) Take x1 = 1/2 and x2 = 1. Since log ϕ(1) − log ϕ(1/2) = −3/8, the secant slope
tends to −3/4, and fj (1) → ϕ(1) < 1. For large j the slope is at most −1/2 and fj (1) ≤ 1,
which gives the bound for y ≥ 1. The points −1 and −1/2 give it for y ≤ −1.
5


Lluis Eriksson

Gaussian replacement

(b) Fix b ≥ 0 and 0 < ϵ < 1. Choose an integer L ≥ b + 1 with 2eb(L+1) ϕ(L + 1) ≤ ϵ.
The function eby ϕ(y) decreases for y ≥ b, so eb|y| ϕ(y) ≤ ϵ/2 for |y| ≥ L + 1. Take x1 = L
and x2 = L + 1. Here log ϕ(L + 1) − log ϕ(L) = −L − 1/2. For large j the secant slope is
at most −L ≤ −(b + 1) and fj (L + 1) ≤ 2ϕ(L + 1). The secant bound gives, for y ≥ L + 1,
eby fj (y) ≤ 2ϕ(L + 1)eb(L+1) e−(y−L−1) ≤ ϵ.
The same holds for y ≤ −L−1. Two numbers in [0, ϵ] differ by at most ϵ, so eb|y| |fj −ϕ| ≤ ϵ
for |y| ≥ L + 1. On |y| ≤ L + 1 the weight is bounded by eb(L+1) and fj → ϕ uniformly.
This proves convergence in the weighted supremum norm. The integral tends to zero by
R
the same supremum estimate with b + 1 in place of b, since e−|y| dy = 2.
Sublemma 4.4 (Tightness of the summands). Let νj be positive locally finite measures.
[n]
Suppose Sj = νj are tight with masses in [c, C] ⊂ (0, ∞). Then νj are finite and tight.
[k]
Every subsequence has a further subsequence on which νj ⇒ ν and νj ⇒ ν [k] for all
1 ≤ k ≤ n. If Sj converge against continuous tests compactly supported in (−∞, 0) to γ,
then νj ⇒ γ and Sj ⇒ γ on the whole line.
Proof. Tonelli gives mj = νj (R) = Sj (R)1/n ∈ [c1/n , C 1/n ]. If all n coordinates are at least
√
t > 0, their normalized sum is at least n t. The product measure of this event gives the
first of the bounds
√
√
νj ([t, ∞))n ≤ Sj ([ n t, ∞)),
νj ((−∞, −t])n ≤ Sj ((−∞, − n t]).
For the second use the event that all coordinates are at most −t. Thus supj νj {|x| ≥
√
t} ≤ 2(supj Sj {|y| ≥ n t})1/n → 0. The probabilities νj /mj are tight as well. From any
subsequence select a further one with mj → m > 0 and νj /mj ⇒ ρ by compactness of the
mass interval and Prokhorov’s theorem. Put ν = mρ. The characteristic functions of the
√ k
normalized sums of k terms under the probabilities are ν\
j /mj (ξ/ n) . They converge to
the corresponding powers for ρ. The continuity theorem and mkj → mk prove the asserted
product limits with masses retained.
Under the test hypothesis, for each such test ψ we have ψ dν [n] = limj ψ dSj = ψ dγ.
Thus ν [n] agrees with γ on x < 0. Lemma 3 forces ν = γ, whence ν [n] = γ. Every
subsequence has these same further limits, so both sequences converge.
R

R

R

Sublemma 4.5 (Gaussian smoothing). Fix σ > 0 and a nonzero finite positive measure
R
µ. Let l = µ ∗ ϕσ . For β ≥ 0 put mβ (µ) = eβ|u| dµ(u). Then
l(y) + |l′ (y)| +

|l′ (y)|2
≤ Cσ,β mβ (µ)e−β|y| .
l(y)

If µj ⇒ µ and mb+1 (µj ) are eventually bounded for fixed b ≥ 0, then lj = µj ∗ ϕσ satisfies
Nb (lj − l) + Nb (lj′ − l′ ) → 0.
Proof. The Gaussian density and all its derivatives are bounded, so differentiation under
the integral is valid. Since l > 0, Cauchy Schwarz with weight ϕσ (y − u) gives
|l′ (y)|2 Z |ϕ′σ (y − u)|2
≤
dµ(u).
l(y)
ϕσ (y − u)
6


Lluis Eriksson

Gaussian replacement

The three kernels are bounded in sum at w by (1 + |w|/σ 2 + w2 /σ 4 )ϕσ (w). Its product
with eβ|w| has finite supremum Cσ,β . Apply |y| ≤ |y − u| + |u|.
Weak convergence gives pointwise convergence of lj , lj′ by bounded continuity of the
kernels. The masses are bounded, so the first two derivatives are uniformly bounded. A
finite mesh on each compact interval gives uniform convergence there. With β = b + 1 the
first bound gives a common multiple of e−|y| after weighting by eb|y| , also for the limits
by pointwise convergence. Its supremum and integral outside [−H, H] tend to zero as
H → ∞. This proves both norm limits.
Proof of Lemma 4. Consider any sequence of admissible inputs with R → ∞ and |a| ≤
R + L, suppressing the sequence index. It suffices to find a further subsequence of every
subsequence along which the stated errors tend to zero. Reflection of λ and reversal of
a reflect all the tilted measures, preserving the errors in (4). We may take a ≥ 0. Since
s = R − a ≥ −L, pass to a subsequence on which either s → ∞ or s stays bounded. Every
fa is log concave, since it is the translated density of P multiplied by the exponential of
an affine function.
Inside the edge. If s → ∞, the exponent in Sublemma 4.1 on [−H, H] for any fixed
H > 0 is eventually at most
−s(R + a)/2 + aH ≤ −R(s/2 − H) −→ −∞.
Thus fa → ϕ locally in L1 on R. Sublemmas 4.2 and 4.3(b) give Nβ (fa − ϕ) → 0 for every
fixed β ≥ 0.
At the edge. If s is bounded, first take r = R −2. For any compact interval K ⊂ (−∞, 2)
the exponent in Sublemma 4.1 is, for R > 2,
(r2 − R2 )/2 + r sup K = −2 − r(2 − sup K) −→ −∞.
By Sublemmas 4.1 and 4.2 we obtain local uniform convergence of fr to ϕ on this half line.
Sublemma 4.3(a) now gives uniform integrable tails. In particular Pr are eventually finite
and tight, with masses bounded above and at least γ([−1, 1])/2 by convergence on [−1, 1].
By (3), Pr = νr[n] . The convergence on y < 2 supplies all the negative half line tests in
Sublemma 4.4. Hence Pr ⇒ γ on R. This is where the identical summands enter. Every
compact interval is a continuity set for γ, so Sublemmas 4.2 and 4.3(b) give Nβ (fr − ϕ) → 0
for every fixed β ≥ 0.
To return to a put d = a − r = 2 − s and take H with |d| ≤ H on this subsequence.
For x = y + d the tilt identity gives
2

(

)

fa (y) − ϕ(y) = edx−d /2 fr (x) − ϕ(x) .
Since |y| ≤ |x| + H, both parts of the norm obey
Nβ (fa − ϕ) ≤ eβH Nβ+H (fr − ϕ) −→ 0.
Thus we have finiteness at the displaced tilt as a consequence of the weighted estimate.
7


Lluis Eriksson

Gaussian replacement

The retained terms. In either case Pa are eventually finite and tight with masses tending
to one. Sublemma 4.4 gives νa ⇒ γ and νa[k] ⇒ N (0, k/n). For every fixed B ≥ 0, Tonelli
gives
(Z
)
etx dνa (x)

sup

n

2

− ent /2 ≤ N√nB (fa − ϕ) −→ 0,

|t|≤B

√
since the power is the moment of Pa at n t. Taking positive roots is uniformly continuous
on bounded nonnegative intervals. This proves the second estimate of (4) eventually and
bounds both signed exponential moments at every fixed order. In particular for µ = νa[k]
and fixed β,
mβ (µ) ≤

X (Z

√
ηβx/ n

e

)k

dνa (x)

.

η=±1

Apply Sublemma 4.5 with β = b + 1 in this moment bound and σ 2 = (n − k)/n. By
(3) the smoothed density is lk,a and the limiting one is ϕ. This proves the first estimate
eventually, simultaneously for the finitely many k.
If the claimed threshold failed at fixed n, L, b, ϵ, one could choose violations with
R ≥ j for every positive integer j. The subsequence just obtained contradicts that choice.
Uniqueness of the weak limit on all such subsequences also proves the last assertion of the
lemma.
One choice of width. The strip will use R + A. We reserve a further distance A + 2
for the derivative cutoff and for moments near the strip.
Sublemma 4.6 (Diagonal choice). There are R∗ and a nondecreasing positive integer
valued function A = A(R) → ∞ on [R∗ , ∞), both depending only on n, such that (4) holds
for every admissible law with R ≥ R∗ , simultaneously for
|a| ≤ R + 2A + 2,

0 ≤ b ≤ A,

ϵ = 1/A,

1 ≤ k < n.

Proof. Set r0 = 0 and for integers m ≥ 1 choose
rm = max{rm−1 + 1, m2 , R0 (n, 2m + 2, m, 1/m)}.
Put R∗ = r1 and A(R) = max{m : rm ≤ R}. This maximum exists, is finite, and tends to
infinity since every rm is finite. With m = A(R) we have R ≥ rm , so Lemma 4 applies
with the displayed parameters at b = m. Both errors are nondecreasing in b, giving the full
range. In particular for each fixed b and tolerance ϵ > 0 one may take any R ≥ rm with
m ≥ max(1, b, 1/ϵ). Finiteness of moments of all orders at a single R is never required.
Sublemma 4.7 (Bounds at both edges). Use A from Sublemma 4.6 and abbreviate vk to
v. Uniformly over the admissible laws and 1 ≤ k < n,
sup

(|p(x) − 1| + |v(x)| + |v ′ (x)|) ≤

√

2π/A = o(1).

(5)

|x|≤R+2A+2

8


Lluis Eriksson

Gaussian replacement

For each fixed b > 0 there are finite Cb , Rb depending only on n, b such that for every such
law with R ≥ Rb , every 1 ≤ k < n, every R ≤ ρ ≤ R + A(R), every h ≥ 0 and either sign,
at x = ±(ρ + h),
|v ′ |2
2
p + 1 + |v| + |v ′ | +
≤ Cb eh /2−bh .
(6)
1+v
In particular the same Cb works at ρ = R and ρ = R + A(R). Also J(Tk ) → 0.
Proof. Take a = x and evaluate the three density errors of (4) at zero. Since ϕ′ (0) = 0,
their absolute values sum to ϕ(0)(|p(x) − 1| + |v(x)| + |v ′ (x)|). This gives (5). The integral
part of (4) also gives
Z

|Pa (R) − 1| ≤ 1/A,

2

et|y| dPa (y) ≤ 2et /2 + 1/A (0 ≤ t ≤ A)

throughout the widened interval.
Fix b > 0 and put β = b + 1, Rb = r⌈β⌉ . For R ≥ Rb we have A ≥ β. Set a = ±ρ and
y = ±h with matching signs. By (4), fa (y) ≤ ϕ(y) + e−βh /A ≤ Cβ e−βh . For µ = νa[k] the
same estimate on the summand moments gives
(

2

mβ (µ) ≤ 2 eβ /(2n) + 1

)k

√
by using t = ±β/ n. Thus Sublemma 4.5 bounds l + |l′ | + |l′ |2 /l at y by Cn,β e−βh , where
l = lk,a and we take the maximum over the finitely many k. We have
p(x) =

fa (y)
,
ϕ(y)

1 + v(x) =

l(y)
,
ϕ(y)

v ′ (x) =

l′ (y) + yl(y)
.
ϕ(y)

In particular
|l′ (y) + yl(y)|2
2
|v ′ (x)|2
=
≤
1 + v(x)
l(y)ϕ(y)
ϕ(y)

(

|l′ (y)|2
+ h2 l(y) .
l(y)
)

2

The left side of (6) is at most 2 + Cn,β (1 + h2 )eh /2−βh . Use suph≥0 (1 + h2 )e−h < ∞ and
2
2
1 ≤ eb /2 eh /2−bh . The resulting Cb is independent of ρ and R. Both choices of edge use
the original entropy radius R and the same value of A(R).
Finally (5) bounds the Fisher integral on |x| ≤ R by o(1), since 1+v is eventually at least
R
1/2 there. Taking ρ = R and b = 1 in (6) bounds the rest by 2C1 ϕ(R) 0∞ e−(R+1)h dh =
o(1).
Bounds under the Laplace hypothesis. Under (1), Pa (R) ≤ M for every real a,
so νa (R) ≤ M 1/n by (3). For each integer i ≥ 0, the bounded Gaussian derivatives in
(i)
(3) control lk,a (0) uniformly. Differentiating 1 + vk (a + y) = lk,a (y)/ϕ(y) at zero gives
global bounds for vk and each fixed derivative. As D(P ) → 0, the square root estimate in
Sublemma 4.1 gives P ⇒ γ without any shape assumption. Sublemma 4.4 at a = 0 yields
λ ⇒ γ. Gaussian convolution then gives local uniform convergence of the density of Tk and
every fixed derivative to the Gaussian ones by the bounded kernel and finite mesh argument
of Sublemma 4.5. Thus vk and its derivatives tend to zero locally uniformly. Taylor’s
inequality for the nonnegative function 1 + vk gives |vk′ |2 ≤ 2∥vk′′ ∥∞ (1 + vk ). Dominated
convergence proves J(Tk ) → 0 here too.
9


Lluis Eriksson

Gaussian replacement

3 A transform on a strip
2

For a signed measure µ put Bµ(z) = ezx−z /2 dµ(x). For z = u + iy take the strip
S = {|2u| ≤ R + A} in the log concave case, and the whole plane under (1). Use inner
products with measure
R

2

dω = π −1 e−|z| du dy,

w(x) = Pr{|x + G| ≤ R + A}

with w = 1 for the whole plane. The map f 7→ B(f γ) is the Segal Bargmann transform
in Gaussian coordinates. The full plane isometry and the monomial norms below are
classical Fock space identities [13]. See also [14] for complex integral methods in Gaussian
approximation. We give the strip calculation to track its width.
Lemma 5. For f with the transforms defined on the strip,
Z

|B(f γ)|2 dω =

Z

(B(f γ))′ = B(f ′ γ).

w|f |2 dγ,

(7)

S

The first identity allows both sides to be infinite for measurable f with absolutely convergent
transforms. The second holds with weak derivative and absolute exponential integrability of
both measures in a slightly larger strip. For f, f ′ ∈ L2 (γ), on the full plane,
Z

2

2

|z| |B(f γ)| dω =

Z

(|f |2 + |f ′ |2 ) dγ.

(8)

C

For an entire H and l > 2d > 0, with l ≥ 2,
Z

2

||z|2 −l|≤d

|H| dω ≤ Cd l

−1/2

Z

|H|2 dω.

(9)

C
2

Proof. Fourier Plancherel in y leaves 2 e−2u +2ux |f (x)ϕ(x)|2 dx at u. Integration in u
gives (7). The derivative formula follows by parts since differentiation in z inserts x − z
into the integral. The first identity also holds on the complement of the strip with weight
1 − w whenever the transforms exist there. Angular orthogonality gives full squared
P
P
norm j!|hj |2 for hj z j . Multiplication by z increases this by the squared norm of the
derivative, giving (8). In s = |z|2 the normalized radial contribution of each power has
density e−s sj /j!. Its supremum over j occurs at ⌊s⌋ by consecutive ratios and is at most
√
C/ s for s ≥ 1 by Stirling’s bound. This proves (9).
R

Use the notation
√

2

B(z) = EezX/ n−z /(2n) ,

F = B(P − γ) = B n − 1,

Vk = B(vk γ) = B k − 1.

For any input, apply Sublemma 4.5 with µ = λ[k] and σ 2 = (n − k)/n. Integrating its
R
Cauchy Schwarz inequality gives I(Tk ) ≤ (ϕ′σ )2 /ϕσ dx = 1/σ 2 = n/(n − k). In particular
the convention for J(P ) = ∞ in Theorem 1 always has a finite numerator.
We argue twice, with index j = 0 for entropy and j = 1 for Fisher information. Set
E0 (Q) = 2D(Q),

E1 (Q) = J(Q),

δ = Ej (P ), W = F

(j)

(j)
, Uk = Vk , x2k =

Z
S

|Uk |2 dω.

In each argument suppose 0 < δ → 0. For Fisher information sequences bounded away
from zero the result already follows from J(Tk ) → 0. Gross’s Gaussian logarithmic Sobolev
inequality [15] gives E0 (P ) ≤ E1 (P ).
10


Lluis Eriksson

Gaussian replacement

Lemma 6. In the log concave case, writing E = E0 (P ) as before,
Z

|W |2 dω ≤ (1 + o(1))δ,

x2k = (1 + o(1))Ej (Tk ) + o(E).

S

(10)

√
Both Uk and W may be approximated in strip norm to error o( δ) by entire functions
√
√
with full norms at most xk + o(xk + δ) and (1 + o(1)) δ, respectively. For j = 0 the
squared norm of W on the strip is (1 + o(1))E.
Proof. Use (7). On |x| ≤ R, the weight w is uniformly 1 + o(1) and (5) permits the
quadratic entropy approximation
2Ψ(1 + t) = (1 + o(1))t2 ,

Ψ(y) = y log y − y + 1.

For |x| > R the entropy integrals are O(E/R) by (6) with ρ = R and b = 1, because the
2
factor ϕ(R + h) cancels eh /2 and leaves a multiple of Ee−Rh , while the positive logarithm
costs at most C(1 + h2 ). The same bound applies to the Fisher integral of Tk . Moreover
sup w(x)p(x) ≤ 1 + o(1),

sup w(x)(1 + v(x)) ≤ 1 + o(1).

x

x
2

Indeed for |x| = R + A + h with h ≥ 0 we have w ≤ e−h /2 . Apply (6) at ρ = R + A with
b = 1. Both products are at most C1 e−h , using 1 + v ≤ 1 + |v|. For h ≥ A this is o(1),
while on |x| ≤ R + 2A use (5) and w ≤ 1.
Thus the weighted squared integrals of p − 1 and v on |x| > R are O(E/R) as well, by
bounding one factor with w. For the derivative use w|p′ |2 ≤ (1 + o(1))|p′ |2 /p and similarly
for v ′ . For q = p or 1 + v and j = 1 the bound
Z

eux |q ′ | dγ ≤

(Z

|q ′ |2 /q dγ

)1/2 (Z

e2ux q dγ

)1/2

2

justifies integration by parts with cutoffs in (7). The last integral is e2u times the tilt
mass at 2u, finite by Sublemma 4.6 even for |2u| ≤ R + A + 2. This proves (10).
For the entire approximations truncate the functions being transformed to |x| ≤ R.
For p′ retain |x| ≤ R + 2A. There p = 1 + o(1) by (5), so the full squared norm is at
most (1 + o(1))J(P ) by (7). On the discarded part sup wp ≤ C1 e−A as just proved, giving
squared strip error at most C1 e−A J(P ). For the other truncations the squared strip errors
are O(E/R) by the preceding estimates. Since w = 1 + o(1) uniformly on |x| ≤ R, their
full norms satisfy the stated bounds as well.
The Laplace alternative. Under (1) each Uk is already entire with finite full norm.
We record two estimates with respect to γ, for v = vk ,
Z

3

|v| = o

(Z

v

2

)

,

Z

′ 4

|v | = o

(Z

′ 2

|v |

)

,

Ej (Tk ) = (1 + o(1))x2k .

(11)

Indeed, for uniformly bounded and uniformly Lipschitz functions f converging to zero
R
R
locally uniformly, |f |>η f 2 = o( f 2 ) for every fixed η > 0. Translate that set a fixed small
11


Lluis Eriksson

Gaussian replacement

distance toward zero on each half line. Then |f | stays above η/2 and the ratio of the
translated to the original Gaussian density tends uniformly to infinity. This applies to v, v ′
by the bounds after Lemma 4. It proves the moment estimates and the entropy expansion,
since Ψ(1 + t)/t2 stays bounded on the allowed range. For Fisher information, the cost
on |v| > η is at most a constant times its Gaussian measure by the Taylor bound there.
R
R
This is o( v 2 ), hence o( |v ′ |2 ) by Gaussian Poincaré. On the complement take η ↓ 0 after
taking limits.
We make no square integrability assumption on p under (1). The pairing used below
still satisfies
Z
Z
(j)
W Uk dω = (p − 1)(j) vk dγ.
(12)
C
(j)

2

To justify (12), write µ = (p − 1)(j) γ and g = vk . We have eux d|µ|(x) ≤ Ceu
by (1) for j = 0 and by Cauchy Schwarz with J(P ) and the moment at 2u for j = 1.
R
2
2
2
Hence |ezx−z /2 | d|µ|(x) ≤ Ce|z| /2 . Also |B| ≤ M 1/n ey /(2n) . The measures νu have
R
uniformly bounded first absolute moments, since e±x dνu (x) = e1/2 νu±√n (R) ≤ e1/2 M 1/n .
√ √
Differentiating B inserts (X − u/ n)/ n − iy/n, so
R

2

|Uk | ≤ C(1 + |z|)ek|z| /(2n) .
Consequently the absolute integrand after opening W and integrating in |µ|, including the
Gaussian weight in dω, is at most
(

)

n−k 2
|z| .
C(1 + |z|) exp −
2n
This is integrable in (u, y) because k < n, so Fubini applies.
At fixed u, gu (x) = eux ϕ(x)g(x) is a Schwartz function by the derivative bounds
R
2
above. With gbu (y) = eiyx gu (x) dx we have Uk = e−z /2 gbu (y). The two transform
2
factors and dω leave the weight π −1 e−2u outside the Fourier pairing. Inversion gives
R iyx
e gbu (y) dy = 2πgu (x) since gu is real. The resulting integral is
Z Z
R

2

2e−2u +2ux ϕ(x)g(x) dµ(x) du.

R

R
2
For each x, 2ϕ(x) e−2u +2ux du = 1 by completing the square. Since g is bounded and µ
R

finite, the last integral is absolutely convergent and equals

g dµ, proving (12).

4 The transition in frequency
The following estimates apply under both hypotheses. Write s = |z|2 . Uniformly on the
strip and also within distance 1/2 of it,
√
√
√
|W (z)| ≤ C δ es/2 ,
|F (z)| ≤ C δ es/2 (1 + s)−j .
(13)
√
√
For j = 0, factor p − 1 = ( p − 1)( p + 1) and use Cauchy Schwarz. For j = 1, integrate
the relative score against the kernel and use Cauchy Schwarz with J(P ). In both cases
the squared kernel integral against P is
s

e

Z

2

e2ux−2u dP (x) ≤ Ces
12


Lluis Eriksson

Gaussian replacement

by the tilt mass bound at 2u, since |2u| ≤ R + A + 1 in the enlarged strip, or by (1)
on the full plane. When j = 1, integrate F ′ from zero on the radial segment and use
R r t2 /2
2
dt ≤ Cer /2 /(1 + r), obtained by r2 − t2 ≥ r(r − t).
0 e
Let l be the large solution of exp(l)δ = lj . Fix a large number d. In s ≤ l − d, (13)
makes |F | ≤ C exp(−d/2) for large l by checking the endpoints of the radial bound. Indeed
exp(r2 /2)/(1 + r)j has no interior maximum for r > 0. The intersection with the strip is
connected and B(0) = 1. Hence B is the branch near one and
|W − (n/k)Uk | ≤ C exp(−d/2)|Uk |.

(14)

This follows by factoring the powers for j = 0 and differentiating them for j = 1.
For s ≥ l, |B|n ≤ 1 + |F | gives, with c > 0 depending only on n,
√
|Uk | exp(−s/2) ≤ C δ exp(−c(s − l)).

(15)

√
In the derivative case apply Cauchy’s estimate to B k − 1 on a circle of radius 1/(2 + 2 s).
The squared radius variable changes by a bounded amount. The resulting bound is
C(1 +

√

[

s)j 1 +

]k/n
√
√
exp(−s/2).
δ exp(s/2)(1 + s)−j

√
Divide by δ and use exp(l)δ = lj . A polynomial in 1 + s − l is absorbed by taking
c = 1/(4n).
Lemma 7. With xk as above,
Z
S

W Uk dω = (n/k)x2k + o(δ + x2k ),

∥Uk − kU1 ∥2L2 (S,ω) = o(δ + x2k + x21 ).

(16)
(17)

Proof. For fixed d the annulus |s − l| ≤ d contributes o(δ + x2k ) to the squared norm of Uk ,
by (9) applied to the entire approximation of Lemma 6, or directly in the whole plane case.
The integral of |W |2 there is O(dδ) by (13), since dω = exp(−s) ds dθ/(2π). Thus the
pairing on the annulus is negligible by Cauchy Schwarz. Beyond it (15) and (13) bound
the pairing and the squared norm by Cδ exp(−cd). Inside, (14) gives an error bounded by
C exp(−d/2)x2k . Take limits first in the sequence and then in d. The same decomposition,
subtracting the two inner approximations, gives (17).
Conclusion for log concavity. By (10), (16) and Cauchy Schwarz,
√
(n/k)x2k ≤ (1 + o(1)) δ xk + o(δ + x2k ).
√
This first gives xk = O( δ) and then x2k ≤ ((k/n)2 + o(1))δ. Equation (17) supplies the
common parameter in Theorem 1. Attainability is proved in Section 6.
Conclusion under the Laplace bound. For entropy apply the variational lower bound
on D(P ) with test (n/k)v, writing a = n/k. It follows by nonnegativity of relative entropy
13


Lluis Eriksson

Gaussian replacement

to the tilted probability with density proportional to exp(av) relative to γ. Boundedness,
centering and (11) give
δ ≥ 2a

Z

pv dγ − 2 log

Z

exp(av) dγ = a2 x2k + o(δ + x2k ),

using (12) and (16). For j = 1 the squared distance between the relative score and av ′
gives
Z
Z
′ ′
2
δ ≥ 2a p v dγ − a
p(v ′ )2 dγ.
Here p(v ′ )2 = x2k + o(δ + x2k ) with Gaussian integration
understood. Indeed the term
q
R ′4
√
linear in p − 1 in the difference is bounded by 2 D(P )( |v | dγ)1/2 by Cauchy Schwarz.
For the quadratic term we need
R

Z

√
( p − 1)2 (v ′ )2 dγ = o(δ).

(18)

R
R
R
R
√
Set h = p − 1. Then h2 dγ ≤ δ/2 and |h′ |2 dγ = δ/4, so x2 h2 dγ ≤ 2 h2 dγ +
R
4 |h′ |2 dγ by Gaussian integration by parts and 2|xhh′ | ≤ x2 h2 /2 + 2|h′ |2 . One may
first apply this to smooth compact approximations by cutoff and mollification. Thus the
measures h2 γ/δ are tight. Boundedness and local convergence of v ′ prove (18). Applying
(12) and (16) gives the same conclusion as for entropy. With (11) and (17) this proves the
required upper bounds and proportionality.

5 Comparing the two fractions
We prove Theorem 2. Assume log concavity and use the entropy scale E = 2D(P ),
l = log(1/E) = R2 /2. Again let a = n/k. Truncate p − 1 and v = vk by multiplication by
a smooth cutoff equal to one on |x| ≤ R, vanishing for |x| ≥ R + 1, between zero and one
and with uniformly bounded derivative. Denote the transforms of the resulting relative
functions by H and K. Write ∥ · ∥ for the full norm in L2 (ω). By (5), (6) and Theorem
1’s upper bound,
∥H∥2 = E + o(E),

∥K∥2 = 2D(Tk ) + o(E) = O(E).

√
On the strip these transforms differ from F, Vk in norm by o( E) as in Lemma 6.
Outside the strip their squared norms are o(E) by (7) with weight 1 − w and the cutoff
support. Consequently
∥aK − 1s≤l H∥2 = o(E),

Z

s|K|2 dω = o(lE).

(19)

s>l

For the first assertion use (14) up to l − d, (9) for H, K on the annulus and (15) beyond,
sending d to infinity last.
Here are details on the unbounded weight in the second assertion. The same proof gives
R∞
2
S∩{s>l} s|Vk | dω = o(lE), since l+d s exp(−2c(s − l)) ds = O((l + d + 1) exp(−2cd)). For
multiplication by z one has
R

zB(f γ) = B((xf − f ′ )γ).
14


Lluis Eriksson

Gaussian replacement

For the difference between Vk and K, the squared strip norm after multiplication by
R
z is o(lE). Indeed (7) bounds it by a constant times |x|>R w((1 + x2 )v 2 + |v ′ |2 ) dγ =
O((1 + R2 )E/R) by (6) and bounded w(1 + v). Outside the strip the squared norm of zK
is at most
(
)
o(1) (R + 1)2 ∥K∥2 + ∥K ′ ∥2
by the same formula, since 1 − w = o(1) on the cutoff support. By (8), ∥K ′ ∥2 ≤ ∥zK∥2 .
The part where s ≤ l costs O(lE), so absorption gives the second assertion of (19).
Choose a subsequence giving limits b, c as follows.
E

−1

Z

2

|H| dω → b,

−1

(lE)

Z

s≤l

s|H|2 dω → c,

0 ≤ c ≤ b ≤ 1.

s≤l

By (19), a2 D(Tk )/D(P ) → b and a2 ∥zK∥2 /(lE) → c. The latter gives a2 J(T
q k )/(lE) → c
by (8). Indeed the norm of the differentiated cutoff function agrees with J(Tk ) up to a
√
relative o(1) and an additive o( E) by (5) and (6).
For finite J(P ), (8) likewise gives
(1 + o(1))J(P ) + o(lE) ≥ ∥zH∥2 ≥ (c + 1 − b + o(1))lE.
√
Here the derivative falling on q
the cutoff costs o( E) in norm and the remaining derivative
has norm at most (1 + o(1)) J(P ) by (5). If b < 1 the upper limit of a2 J(Tk )/J(P ) is
at most c/(c + 1 − b) ≤ b, since (b − c)(1 − b) ≥ 0. If b = 1 use Theorem 1. This proves
Theorem 2.

6 Attainable ratios
We construct strongly log concave inputs that saturate the bounds or realize any smaller
fraction separately for the two costs. Fix n ≥ 2 and a constant c > 0. For frequency
m → ∞ set
r = exp(−m2 /(8n)),

(

)

gm (x) = 1 + cr4 −6r4n + 8r3n cos(mx/2) − 2 cos(mx) .

Take X with density ϕgm . For every real t,
Z

2

gm (x)etx−t /2 dγ(x) = 1 − 4cr4+4n (1 − cos(mt/2))2 .

(20)

Thus the mass, mean and variance are exact and (1) holds with M = 1. The density is
positive for large m and the second derivative of its logarithm converges uniformly to
−1, since each fixed derivative of gm − 1 tends uniformly to zero. This also shows that
D(P ) → 0.
The complete frequency calculation. Expand the product of k relative densities in
complex exponentials and condition on the normalized Gaussian sum, with n − k further
unperturbed factors. This gives the relative density of Tk , using Tn = P in this section.
If j ≥ 1 factors are perturbed, choose one digit di from {−2, −1, 0, 1, 2} for each. The
2
corresponding complex coefficient is c adi r4+n(4−di ) , with
a0 = −6,

a1 = a−1 = 4,

a2 = a−2 = −1.
15


Lluis Eriksson

Gaussian replacement

√
P
Write
S
=
d
.
The
conditional
phase
is
exp(imSx/(2
n)) and the damping factor is
i
P 2 2
rn di −S by the Gaussian conditional covariance I − 11T /n on the selected coordinates.
The total exponent and its exact gap are therefore
L = 4j(n + 1) − S 2 ,

L − 4n = 4(j − 1)(n − j) + (2j − S)(2j + S).

(21)

Both summands are nonnegative. Equality requires j = 1 or j = n and all digits equal to
2 or all equal to −2. Thus the relative perturbation is
)
(
√
√
r4n −2kc cos(mx/ n) + 1k=n 2(−c)n cos(m n x) + O(r4n+1 )

(22)

uniformly in x, with derivative error O(mr4n+1 ). This is a finite expansion for fixed n.
The two frequencies are distinct. Their cosine and sine cross integrals under γ vanish in
the limit by the Gaussian Fourier formula, and their squared integrals tend to 1/2. Taylor
expansion in (22) now gives, for k < n,
lim

n2
n2 D(Tk )
=
,
k 2 D(P )
n2 + c2n−2

lim

n2 J(Tk )
1
=
.
2
k J(P )
1 + c2n−2

(23)

Both expressions sweep the open unit interval. Take diagonal sequences with c → 0 or
c → ∞ for its endpoints. This completes the proof of Theorem 1. We have described the
individual limit sets and an ordering of paired limits. We do not assert that (23) lists all
paired limits.
Two copies. When n = 2 and c = 1, the ordered pair of unscaled ratios in (23) is
(1/5, 1/8). For the entropy computation the two surviving terms in P have amplitudes
−4 and 2 after division by r8 , and T1 has amplitude −2. For the Fisher computation
differentiation doubles the relative weight in amplitude of the second mode. Equivalently,
√
writing q = r2 and Z = exp(imx/(2 2)), the coefficients at q 4 of the two respective
relative perturbations are
Z −4 Z −2 Z 2 Z 4
P
1 −2 −2 1
T1
0 −1 −1 0
and all lower orders vanish. No numerical evaluation of a differential entropy is needed.

7 Two finite examples
For n = 2 set r = 1/100 and m2 = 16 log 100 in Section 6. In the table N means that the
ratio lies strictly between N/1012 and (N + 1)/1012 . Both inputs are strongly log concave
and satisfy the Laplace bound with M = 1.
c

D(T1 )/D(P )

J(T1 )/J(P )

1 199999998400 124999998750
1/100 249993750180 249975002548

16


Lluis Eriksson

Gaussian replacement

′′
Here is a rational verification. For c ≤ 1 positive, |gm −1| ≤ 16r4 and |gm
| ≤ 16m2 r4 . Since
the first seven terms of the exponential series at 5 sum to more than 100, we have m2 < 80.
In particular (log(ϕgm ))′′ < −1/2. Identity (20) checks the remaining hypotheses.
√
P
Write the relative perturbation of Tk as s bs Z s , where Z = exp(imx/(2 2)). The
signed digits have Laurent polynomial −Z −2 (1 − Z)4 . Equivalently, by (21), use

( )

bs =

X
1≤j≤k
|s|≤2j

Put ρk =

(

)

4j
k j
2
c (−1)j+s
r12j−s .
j
2j + s

s |bs |. For i = 0, 1 calculate

P

Qi,k =

2k
X

2

bs bt (−st)i r(s+t)

s,t=−2k

using 00 = 1. These are Gaussian squared norms, with the factor m2 /8 removed for
the derivative. The density ratio lies in [1 − ρk , 1 + ρk ], with ρk < 1. Integrate the
second derivative of Ψ from one for entropy, or bound the denominator directly for Fisher
information. This gives
Ei (T1 )
Qi,1 (1 + ρ2 )
Qi,1 (1 − ρ2 )
≤
≤
.
Qi,2 (1 + ρ1 )
Ei (P )
Qi,2 (1 − ρ1 )
Substitution and integer cross multiplication give the displayed intervals. This calculation
concerns individual sums and supplies no uniform radius in Theorem 1.

8 An explicit neighborhood for two copies
For the original comparison one can also give concrete hypotheses which require no
asymptotic threshold. Here the control is on the input. All norms in this section are in
L2 (γ).
Theorem 8. Let n = 2. If the standardized input has density f with
3
5
ϕ ≤ f ≤ ϕ,
4
4
then

147
6627
D(T1 ),
J(P ) ≥
J(T1 ).
100
6400
In particular both original comparisons are strict unless the input is Gaussian. No
smoothness or log concavity is assumed. The entropy comparison alone also holds strictly
for any nonnormal standardized input satisfying only f ≤ (9/8)ϕ.
D(P ) ≥

Proof. Put g = f /ϕ − 1, v = v1 , h = p − 1. Write gi for the coefficients of g in the
orthonormal probabilists’ Hermite basis. The coefficients through degree two vanish. In
this basis
( )
s−3
X s 1/2
−i/2
vi = 2
gi ,
hs = 2vs +
vi vs−i .
i=3 i
17


Lluis Eriksson

Gaussian replacement

√
P
Indeed B(gγ)(z) = gi z i / i! by the generating function, and F = 2V1 + V12 . The basis
and norm identities also follow directly from Lemma 5 by angular orthogonality. For
derivative norms the coefficient of degree i has squared weight i, by differentiation of the
transform. Here h, v are bounded by conditioning, and for the derivative proof we can
take J(P ) < ∞, hence h′ ∈ L2 (γ).
For j = 0, 1, set bi = ij/2 vi for i ≥ 3. Then the absolute value of the cross term
⟨h(j) , v (j) ⟩ − 2∥v (j) ∥2
is at most Cj ∥g∥ ∥v (j) ∥2 , where one can take C0 = 1, C1 = 17/8. To see this, expand the
term as
( )1/2
X s−3
X
sj
−s/2 s
gs
2
bi bs−i .
i
(i(s − i))j/2
i=3
s≥6
Cauchy Schwarz first in i and then in s gives the assertion provided
−s

2

s−3
X
i=3

( )(

s
i

s2
i(s − i)

)j

≤ Cj2

(24)

since s,i b2i b2s−i = ∥v (j) ∥4 . This proves absolute convergence as well. The bound for j = 0
is immediate. For j = 1, symmetry changes the multiplier inside the sum to 2s/i. Use
P

1
5
1
≤
+
i
i + 1 3(i + 1)(i + 2)

(i ≥ 3).

Extend the sum of this upper bound to 0 ≤ i ≤ s. Shifting the binomial coefficient once
and twice gives
40s
9
4s
+
≤
(s ≥ 15).
s + 1 3(s + 1)(s + 2)
2
The last comparison reduces to 3s2 − 47s + 54 = (s − 15)(3s − 2) + 24 ≥ 0. For 6 ≤ s ≤ 14
the following( entries
are the integer parts of 1000 times the left side of (24), obtained by
)
s
summing 2s i /i and scaling by 1000/2s .
1250, 2233, 2960, 3469, 3809, 4024, 4153, 4226, 4261.
Thus 9/2 < (17/8)2 suffices throughout.
It follows that ∥h(j) ∥ ≥ (2 − Cj ∥g∥)∥v (j) ∥. Under the two density bounds ∥g∥ ≤ 1/4.
Conditioning on the Gaussian sum gives p ≤ 25/16 and 1 + v ≥ 3/4. The scalar entropy
Hessian is Ψ′′ (t) = 1/t. Integrating from one for j = 0 and using the relative score formula
for j = 1 gives
16
12
Ej (P ) ≥ ∥h(j) ∥2 ≥ (2 − Cj /4)2 Ej (T1 ).
25
25
These are the stated constants. A Gaussian T1 forces a Gaussian input by division of
characteristic functions.
Finally, if f ≤ (9/8)ϕ, then ∥g∥2 ≤ 1/8 by integration and p ≤ 81/64. Use Ψ(1+v) ≤ v 2
from log y ≤ y − 1. We get
√
32
D(P ) ≥ (2 − 1/ 8)2 D(T1 ) > D(T1 )
81
√
for a nonnormal input, since 1/ 8 < 3/8 and 32(13/8)2 > 81.
18


Lluis Eriksson

Gaussian replacement

9 A limitation from rare shifts
We show that the factor 1/4 would be false with no shape or tail control, even locally for
smooth inputs. More generally, fix n and let ϵ ↓ 0, a = ϵ−1/4 . Set
X = σG + a(B − ϵ),

σ 2 = 1 − a2 ϵ(1 − ϵ),

with B an independent Bernoulli variable of mean ϵ. With Tn = P , for 1 ≤ k ≤ n the
law Tk is a mixture of translates of a Gaussian of variance s2k = 1 − (k/n)a2 ϵ(1 − ϵ). Its
entropy exceeds the component entropy by the mutual information with the shift label,
between zero and k times the binary entropy. The latter is O(ϵ log(1/ϵ)) = o(a2 ϵ). Hence
2D(Tk ) ∼ (k/n)a2 ϵ.
Write the observation as Y = L + sk G with L the independent shift. Differentiating the
finite mixture gives its score at Y as E[−(Y − L)/s2k | Y ]. The component score has mean
zero and variance s−2
k , so total variance gives
−4
I(Tk ) = s−2
k − sk E Var(L | Y ).

√
The possible shifts are a(j − kϵ)/ n for 0 ≤ j ≤ k. Decoding by the nearest shift can
√
err only if sk |G| ≥ a/(2 n), and even then the squared error is at most k 2 a2 /n. Since
conditional expectation minimizes mean squared error,
(

2k 2 a2
a2
exp −
E Var(L | Y ) ≤
n
8ns2k

)

= o(a2 ϵ).

Here a2 = ϵ−1/2 and s2k → 1. Hence J(Tk ) ∼ (k/n)a2 ϵ as well. As Tn = P , it follows that
D(Tk )
J(Tk )
k
= lim
= .
ϵ↓0 D(P )
ϵ↓0 J(P )
n

lim

For 1 ≤ k < n this exceeds k 2 /n2 and is strictly less than one. In particular, for n = 2
these examples obey Nayar’s comparisons for all sufficiently small ϵ. The example separates
the two local scales without identifying the optimal unrestricted one.

19


Lluis Eriksson

Gaussian replacement

References
[1] P. Nayar. Problem 4.6 in Entropy power inequalities. American Institute of Mathematics,
May 2017. Online problem list, Section 4.
[2] A. Eskenazis, P. Nayar and T. Tkocz. Gaussian mixtures: entropy and geometric inequalities.
Annals of Probability 46 (2018), 2908 to 2945.
[3] M. Madiman, P. Nayar and T. Tkocz. Two remarks on generalized entropy power inequalities.
In Geometric Aspects of Functional Analysis, Lecture Notes in Mathematics 2266, Springer
(2020), 169 to 185.
[4] L. Gavalakis, I. Kontoyiannis and M. Madiman. The entropic doubling constant and
robustness of Gaussian codebooks for additive noise channels. IEEE Transactions on
Information Theory 70 (2024), 8467 to 8477. arXiv 2403.07209v2, Theorem 4, p. 9.
[5] S. Artstein, K. M. Ball, F. Barthe and A. Naor. Solution of Shannon’s problem on the
monotonicity of entropy. Journal of the American Mathematical Society 17 (2004), 975 to
982.
[6] K. Ball, F. Barthe and A. Naor. Entropy jumps in the presence of a spectral gap. Duke
Mathematical Journal 119 (2003), 41 to 63.
[7] O. Johnson and A. Barron. Fisher information inequalities and the central limit theorem.
Probability Theory and Related Fields 129 (2004), 391 to 409.
[8] S. G. Bobkov, G. P. Chistyakov and F. Götze. Rate of convergence and Edgeworth type
expansion in the entropic central limit theorem. Annals of Probability 41 (2013), 2479 to
2512.
[9] S. G. Bobkov, G. P. Chistyakov and F. Götze. Fisher information and the central limit
theorem. Probability Theory and Related Fields 159 (2014), 1 to 59.
[10] C. Luo. Near Gaussian counterexamples to the Ball Nayar Tkocz entropy concavity
conjecture. arXiv 2609.11418v2 (2026), Appendices C and D.
[11] A. N. Titov. On determining the convolution of identical distribution functions by its values
on the half axis. Theory of Probability and Its Applications 26 (1982), 599 to 600.
[12] L. Le Cam. Harald Cramér and sums of independent random variables. Berkeley Technical
Report 103, Section 2.
[13] V. Bargmann. On a Hilbert space of analytic functions and an associated integral transform,
Part I. Communications on Pure and Applied Mathematics 14 (1961), 187 to 214.
[14] S. G. Bobkov, G. P. Chistyakov and F. Götze. Rényi divergence and the central limit
theorem. Annals of Probability 47 (2019), 270 to 323.
[15] L. Gross. Logarithmic Sobolev inequalities. American Journal of Mathematics 97 (1975),
1061 to 1083.

20

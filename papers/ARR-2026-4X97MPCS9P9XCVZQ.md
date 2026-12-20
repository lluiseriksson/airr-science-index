# Sidon Subsystems of Size at Least (1-eps)n in Uniformly Bounded Subgaussian Orthonormal Systems

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4X97MPCS9P9XCVZQ/](https://airr.science/papers/ARR-2026-4X97MPCS9P9XCVZQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4X97MPCS9P9XCVZQ/ARR-2026-4X97MPCS9P9XCVZQ-v1.pdf](https://airr.science/papers/ARR-2026-4X97MPCS9P9XCVZQ/ARR-2026-4X97MPCS9P9XCVZQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4X97MPCS9P9XCVZQ` (`v1`) · **Date:** `2026-12-15` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Harmonic Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P367, Harmonic Analysis, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.30/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264x97mpcs9p9xcvzq.v1](https://n2t.net/ark:/77985/a1arr20264x97mpcs9p9xcvzq.v1)

## How to Cite

> Lluis Eriksson (2026). Sidon Subsystems of Size at Least (1-eps)n in Uniformly Bounded Subgaussian Orthonormal Systems. AIRR.SCIENCE, ARR-2026-4X97MPCS9P9XCVZQ (v1). https://airr.science/papers/ARR-2026-4X97MPCS9P9XCVZQ/

```bibtex
@article{arr_2026_4x97mpcs9p9xcvzq,
  author  = {Lluis Eriksson},
  title   = {{Sidon Subsystems of Size at Least (1-eps)n in Uniformly Bounded Subgaussian Orthonormal Systems}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4X97MPCS9P9XCVZQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-4X97MPCS9P9XCVZQ/},
}
```

## Abstract

We answer Problem 10.1 of Bourgain and Lewko affirmatively. For any prescribed fraction of deletions, a bounded subgaussian orthonormal system admits a Sidon subsystem containing all but that fraction of its functions. The key estimate gives a dimension-independent lower bound on the volume to the power 1/d of the convex hull of the support of a bounded isotropic subgaussian random vector in ^d. We construct an injective map into this hull by combining smoothed conditional means at several scales. A weighted count of lattice patterns then selects the coordinates.

## Full Text

AIRR.SCIENCE · ARR-2026-4X97MPCS9P9XCVZQ v1 [Mathematics] 15 Dec 2026

Sidon subsystems of size at least (1 − ε)n
in uniformly bounded subgaussian
orthonormal systems
Lluis Eriksson
15 December 2026
Abstract
We answer Problem 10.1 of Bourgain and Lewko affirmatively. For any prescribed fraction of deletions, a bounded subgaussian orthonormal system admits a Sidon subsystem
containing all but that fraction of its functions. The key estimate gives a dimensionindependent lower bound on the volume to the power 1/d of the convex hull of the
support of a bounded isotropic subgaussian random vector in Rd . We construct an
injective map into this hull by combining smoothed conditional means at several scales.
A weighted count of lattice patterns then selects the coordinates.

1

The result

Let (Ω, µ) be a probability space and write

∥ f ∥ψ2 = inf{u > 0 :

Z
Ω

exp(| f |2 /u2 ) dµ ≤ 2}.

All function suprema below are essential suprema. Bourgain and Lewko [1, Theorem 1.7]
obtained a Sidon subsystem of some positive proportion. They asked in [1, Problem 10.1]
whether the proportion can be prescribed arbitrarily close to one.
Theorem 1. Suppose ϕ1 , . . . , ϕn are orthonormal in L2 (µ; C), ∥ϕj ∥∞ ≤ M, and for all a ∈ Cn ,
n

∑ a j ϕj

≤ C ∥ a ∥2 .

j =1

ψ2

For 0 < ε < 1, put
B = ⌈2M ⌉,

H = ⌈16384C2 ⌉,

m = ⌈2/ε⌉,

r = ((1 + 2B) H )m .

There is a set A ⊆ {1, . . . , n} with | A| ≥ (1 − ε)n such that for every a ∈ C A ,

∑ a j ϕj

j∈ A

≥
∞

1
| a j |.
4r j∑
∈A

(1)

We make no claim of optimality for the constant. The proof selects A before the coefficients
are given. It uses both real coordinates of each selected complex function. This accounts for
the factor two in the definition of m.
The argument has two parts. First we bound the volume of a convex hull from below
by the integral of a Jacobian. A single scale could have many small eigenvalues. We use
successively smaller scales and show that the sum of the indices needed to recover all
directions is at most twice the dimension on a set of positive Gaussian measure. Then a
lattice count converts this volume bound into a lower bound for widths in all directions
supported on a fixed set of coordinates.
1


Sidon subsystems of size at least (1 − ε)n

Lluis Eriksson

2

Conditional means in a convex hull

Use γd for standard Gaussian measure on Rd , I for the identity matrix and ∥·∥HS for the
Hilbert–Schmidt norm. The following estimate is the main analytic step.
Theorem 2. Let X be a bounded random vector in Rd , d ≥ 1, with mean zero, EXX T = I, and
E exp(⟨u, X ⟩) ≤ exp( L2 |u|2 /2)

( u ∈ Rd , L ≥ 1 ).

(2)

For the closed convex hull K of the support of its law,
vold (K )1/d ≥ (4096L2 )−1 .
Here and below |·| on Euclidean space is the Euclidean norm. The law of X may have
atoms. Write ν for that law, G for an independent standard Gaussian vector, and Y = sX + G,
where 0 < s ≤ 1/4. The conditional law and its mean at Y = y are
exp(s⟨y, x ⟩ − s2 | x |2 /2)
dν( x ),
dνy ( x ) =
Z (y)

b(y) =

Z

x dνy ( x ).

Here Z (y) normalizes the measure and is the density of Y relative to γd . For each y, b(y)
belongs to K. Differentiating the quotient gives
Db(y) = s Covνy ( X ).

(3)

Bounded support justifies differentiation and bounds the derivative uniformly in y. This
matrix is positive definite since νy and ν are equivalent and isotropy excludes support in an
affine hyperplane.
Lemma 3. For Ds = E[b(Y )b(Y )T ] we have 0 ⪯ Ds ⪯ I and tr Ds ≤ L2 s2 d.
Proof.
The covariance decomposition gives E CovνY ( X ) = I − Ds . Write D (ρ∥ν) =
R
log(dρ/dν) dρ for relative entropy. Jensen’s inequality applied to exp(⟨u, x ⟩) dν/dνy under
νy , followed by (2), gives
D (νy ∥ν) ≥ ⟨u, b(y)⟩ − L2 |u|2 /2.
Use u = b(y)/L2 . On averaging, the density formula yields
tr Ds
≤ ED (νY ∥ν) = E[s⟨Y, X ⟩ − s2 | X |2 /2 − log Z (Y )]
2L2
Z

= s2 d/2 −

Z log Z dγd ≤ s2 d/2.

The last integral is nonnegative by convexity. Boundedness of X bounds |log Z (y)| by a
constant times 1 + |y|, so all expectations are finite.

2


Sidon subsystems of size at least (1 − ε)n

Lluis Eriksson

3

Smoothing at one scale

Average over an independent copy X ′ of X and set
Fs ( g) = EX ′ b( g + sX ′ ),

Ts ( g) = Ps Fs ( g) =

Z

Fs (sg +

p

1 − s2 z) dγd (z).

Both functions take values in K. Each derivative is symmetric positive definite by (3). The
distribution of G + sX ′ and Lemma 3 give
E| Fs ( G )|2 ≤ tr Ds ,

EDFs ( G ) = s( I − Ds ),

EDTs ( G ) = s2 ( I − Ds ).

(4)

The first
√ estimate is Jensen’s inequality. For the last identity, differentiate Ps and use that
sG + 1 − s2 Z0 is standard Gaussian for an independent standard Z0 .
Lemma 4. With Us ( g) = s−2 DTs ( g),
E∥Us ( G ) − I ∥2HS ≤ 3L2 s2 d.

(5)

Proof. For a bounded C1 vector function F with bounded derivative, let Fk denote its orthogonal projection onto Gaussian Hermite degree k, with the norm in L2 (γd ; Rd ). We use the
identity
E∥ DPs F ( G ) − EDPs F ( G )∥2HS = ∑ ks2k ∥ Fk ∥22 .
(6)
k ≥2

For completeness, write
2

e⟨t,g⟩−|t| /2 =

√

∑ hα ( g)tα / α!

α ∈Nd

for the normalized Hermite polynomials. Integrating a product of two generating functions
gives e⟨t,u⟩ for parameters t, u, which proves orthonormality by coefficient comparison. They
span all polynomials and are complete. Indeed, the Gaussian Laplace transform of an L2
function orthogonal to all polynomials is entire by Cauchy–Schwarz, and all its derivatives
vanish at zero. Fourier uniqueness on imaginary arguments gives that the function vanishes
almost everywhere.
|α|
√ Averaging the generating function gives Ps hα = s hα . The joint law of G and sG +
2
1 − s Z0 is exchangeable, so Ps is self-adjoint. Gaussian integration by parts gives, for a
scalar component f and coordinate i,
p
⟨∂i Ps f , h β ⟩ L2 = β i + 1 s| β|+1 ⟨ f , h β+ei ⟩ L2 .
p
Here gi h β − ∂i h β = β i + 1 h β+ei follows from the same generating function. Excluding
β = 0 removes the mean. Parseval and summation over i and the components prove (6).
For k ≥ 2, ks2k−4 ≤ 2, since the ratio of successive terms is (1 + 1/k )s2 < 1. Thus the
variance of Us ( G ) is at most 2E| Fs ( G )|2 . By (4), the squared norm of its mean error is
∥ Ds ∥2HS ≤ tr Ds . Adding the two estimates proves (5).

3


Sidon subsystems of size at least (1 − ε)n

Lluis Eriksson

4

Several scales and the determinant

Proof of Theorem 2. For 0 ≤ j ≤ 2d, use the scales and weights
sj =

1
,
4L 2 j

2d

T ( g) = ∑ w j Ts j ( g).

w j = 2− j −1 ,

j =0

Since 0 = EX ∈ K and ∑ j w j < 1, we have T (Rd ) ⊆ K. The Jacobian DT is symmetric
positive definite at every point. For g ̸= h, integration along the segment from h to g gives
⟨ T ( g) − T (h), g − h⟩ > 0, hence T is injective.
Define the nonnegative function
2d

Q( g) = 4 ∑ ∥Us j ( g) − I ∥2HS .
j =0

By Lemma 4,
2d

3d
< d.
j +1
j =0 4

EQ( G ) ≤ ∑

Consequently E = { g : Q( g) ≤ 2d} has Gaussian measure at least 1/2.
Fix g ∈ E. Choose an orthonormal eigenbasis vi of DT ( g) with eigenvalues λi . Put
zij = ⟨Us j ( g)vi , vi ⟩. The diagonal entries in this basis satisfy
4 ∑(1 − zij )2 ≤ Q( g) ≤ 2d,
i,j

2d

λi = ∑ wℓ s2ℓ ziℓ ≥
ℓ=0

zij
32L2 8 j

for every j.

(7)

The first inequality drops off-diagonal squares. The second uses positivity of each summand.
In particular the individual Jacobians may have different eigenbases.
For each i, let ji be the first j for which zij ≥ 1/2. Every preceding entry contributes more
than one to the left side of (7). There are 2d + 1 scales, so ji exists and ∑i ji ≤ 2d. It follows
that
det DT ( g) = ∏ λi ≥ (64L2 )−d 8− ∑i ji ≥ (4096L2 )−d .
(8)
i

This is the reason for combining the scales before taking the determinant.
The inverse function theorem and injectivity give a C1 inverse on the open image. By
change of variables, using the Gaussian density bound (2π )−d/2 ,
vold (K ) ≥

Z
E

det DT ( g) dg ≥ (4096L2 )−d (2π )d/2 γd ( E) ≥ (4096L2 )−d .

This completes the proof.

4


Sidon subsystems of size at least (1 − ε)n

Lluis Eriksson

5

A weighted count of coordinate patterns

We prove the lattice estimate we need, a form of Vershynin’s integer cell inequality [2,
Theorem 2.4]. Given S ⊆ {0, . . . , q}d , a pattern p ∈ {0, . . . , q}d ignores coordinates with
pi = 0. At each other coordinate choose one of the two conditions
xi < pi

or

xi ≥ pi .

Call p realized if every simultaneous choice has a witness x ∈ S. Write P (S) for the realized
patterns and h( p) for the number of ignored coordinates.
Lemma 5. One has |P (S)| ≥ |S|.
Proof. In dimension zero the unique empty pattern is realized exactly when S is nonempty.
For the induction, take the slices Sx at first coordinate x. If a tail pattern p′ occurs in the
slices with first coordinates x1 < · · · < xℓ , ℓ > 0, then S realizes

(0, p′ ), ( x2 , p′ ), . . . , ( xℓ , p′ ).
Indeed, for a cut xi with i > 1 the slice at x1 supplies the lower witnesses and the slice
at xi the upper ones. Different tail patterns give disjoint lists. Summing yields |P (S)| ≥
∑ x |P (Sx )| ≥ ∑ x |Sx |.
Lemma 6. Let K ⊆ [− B, B]d be compact with vold (K ) ≥ H −d , where B, H are positive integers. For
a positive integer m, set k = (1 + 2B) H and r = km . There is I0 ⊆ {1, . . . , d} with m(d − | I0 |) ≤ d
such that, for every real vector b supported on I0 ,
d

sup ⟨b, u − v⟩ ≥ r −1 ∑ |bi |.

u,v∈K

(9)

i =1

Proof. Translate rK by rB1 into [0, q]d , q = 2Br. For t ∈ [0, 1)d , take S = (rK + rB1 − t) ∩ Zd .
It lies in the indicated grid. Integrating |S| over t tiles Rd by unit cubes and gives r d vold (K ),
so choose t with |S| ≥ (r/H )d .
The weight r h( p) summed over all patterns is (r + q)d = kd (r/H )d . If every realized pattern
had mh( p) > d, each would have weight kmh( p) > kd . Lemma 5 would then give total weight
greater than kd |S|, a contradiction. Fix a realized pattern with mh( p) ≤ d, and take its
nonzero coordinates for I0 .
For each bi ≥ 0 on I0 take the upper side for x and the lower for y, interchanging the sides
if bi < 0. The two witnesses in S satisfy ⟨b, x − y⟩ ≥ ∑i |bi | by integrality. The translation
cancels in x − y, proving (9).

5


Sidon subsystems of size at least (1 − ε)n

Lluis Eriksson

6

Complex coefficients and complete pairs

Proof of Theorem 1. Assume n ≥ 1, the empty case being immediate. Let ζ be independent of
ω and uniform on {1, −1, i, −i }. In dimension d = 2n define the real random vector
√
X = 2(ℜ(ζϕ1 ), ℑ(ζϕ1 ), . . . , ℜ(ζϕn ), ℑ(ζϕn )).
√
For b ∈ R2n , put a j = b2j−1 − ib2j and f = ∑ j a j ϕj . Then W = ⟨b, X ⟩ = 2ℜ(ζ f ) is symmetric,
R
and averaging first in ζ gives EW 2 = | f |2 dµ = |b|2 . Thus X is centered isotropic.
For b ̸= 0, the Orlicz bound gives E exp(W 2 /(2C2 |b|2 )) ≤ 2, using monotone convergence
at the endpoint of the defining infimum. Hence for integers ℓ ≥ 1,
EW 2ℓ
2 (ℓ!)
(2C2 |b|2 )ℓ
≤
(2C2 |b|2 )ℓ ≤
,
(2ℓ)!
(2ℓ)!
ℓ!
since (2ℓℓ) ≥ 2. Symmetry and summation give (2) with L = 2C. In fact C ≥ 1 by orthonormality and e x ≥ 1 + x.
The closed convex hull K of the support lies in [− B, B]d . By Theorem 2 it has volume at
least H −d . Apply Lemma 6 and take
A = { j : 2j − 1 ∈ I0 , 2j ∈ I0 }.
Every discarded pair costs at least one omitted coordinate, so n − | A| ≤ d − | I0 | ≤ 2n/m ≤ εn.
Given complex coefficients on A, extend by zero and take b2j−1 = ℜ a j , b2j = −ℑ a j . The
√
bound |⟨b, X ⟩| ≤ 2∥ f ∥∞ holds almost surely and therefore throughout the support and its
closed convex hull. Now
√
∑ |a j | ≤ ∑|bi | ≤ r sup ⟨b, u − v⟩ ≤ 2 2 r∥ f ∥∞ .
j∈ A

i

u,v∈K

This implies (1).
Verification scope. The companion Lean file proves the finite Hermite and geometric sum
bounds, the implication from (7) to (8), and the grid count, selection, pair loss and width
inequality on integer witnesses. The use of probability, calculus and the spectral theorem,
the passage from volume to lattice points and the complex reduction are detailed in this
paper.

References
[1] J. Bourgain and M. Lewko, Sidonicity and variants of Kaczmarz’s problem, Ann. Inst. Fourier 67
(2017), 1321–1352. doi:10.5802/aif.3111.
[2] R. Vershynin, Integer cells in convex sets, Adv. Math. 197 (2005), 248–273.
doi:10.1016/j.aim.2004.10.005.

6

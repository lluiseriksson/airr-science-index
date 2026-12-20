# Sparse Phase Exceptions and Winding Number Rigidity for Continuous Circle-Valued Functions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-661T1SYYZ48Q8VYP/](https://airr.science/papers/ARR-2026-661T1SYYZ48Q8VYP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-661T1SYYZ48Q8VYP/ARR-2026-661T1SYYZ48Q8VYP-v1.pdf](https://airr.science/papers/ARR-2026-661T1SYYZ48Q8VYP/ARR-2026-661T1SYYZ48Q8VYP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-661T1SYYZ48Q8VYP` (`v1`) · **Date:** `2026-12-14` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Harmonic Analysis, Formal verification
- **Keywords:** Jean Bourgain open problems, P206, Harmonic Analysis, Lean 4, exact rational verification
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=1 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026661t1syyz48q8vyp.v1](https://n2t.net/ark:/77985/a1arr2026661t1syyz48q8vyp.v1)

## How to Cite

> Lluis Eriksson (2026). Sparse Phase Exceptions and Winding Number Rigidity for Continuous Circle-Valued Functions. AIRR.SCIENCE, ARR-2026-661T1SYYZ48Q8VYP (v1). https://airr.science/papers/ARR-2026-661T1SYYZ48Q8VYP/

```bibtex
@article{arr_2026_661t1syyz48q8vyp,
  author  = {Lluis Eriksson},
  title   = {{Sparse Phase Exceptions and Winding Number Rigidity for Continuous Circle-Valued Functions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-661T1SYYZ48Q8VYP (v1)},
  url     = {https://airr.science/papers/ARR-2026-661T1SYYZ48Q8VYP/},
}
```

## Abstract

A periodic Fourier multiplier of modulus one, changed at finitely many frequencies, preserves winding whenever the input and output are continuous circle maps. Under any unbounded nondecreasing counting budget, we construct one exceptional set and fix nonreal phases with rational real and imaginary parts on it. Every assignment of signs on the complement then gives a multiplier realizing every pair of winding numbers. All Fourier coefficients can be made nonzero. The proof uses a two-harmonic perturbation and a transport of squared modulus on a cyclic grid. The question of Bourgain and Kozma with signs at every frequency remains open.

## Full Text

AIRR.SCIENCE · ARR-2026-661T1SYYZ48Q8VYP v1 [Mathematics] 14 Dec 2026

Sparse phase exceptions and the winding number
Lluis Eriksson
14 December 2026
Abstract
A periodic Fourier multiplier of modulus one, changed at finitely many frequencies, preserves
winding whenever the input and output are continuous circle maps. Under any unbounded
nondecreasing counting budget, we construct one exceptional set and fix nonreal phases with
rational real and imaginary parts on it. Every assignment of signs on the complement then
gives a multiplier realizing every pair of winding numbers. All Fourier coefficients can be made
nonzero. The proof uses a two-harmonic perturbation and a transport of squared modulus on a
cyclic grid. The question of Bourgain and Kozma with signs at every frequency remains open.

1

The threshold

Write T = R/Z, S1 =R {z ∈ C : |z| = 1}, e(x) = exp(2πix) and en (x) = e(nx). Use normalized
measure and fb(n) = T f en . A phase sequence is a map λ : Z → S1 . We say that f, g ∈ C(T, S1 )
realize λ if
gb(n) = λn fb(n)
(n ∈ Z).
(1)
Full spectrum means fb(n) ̸= 0 for every n. Bourgain and Kozma [1] obtained different winding
numbers with equal Fourier magnitudes. They asked whether one can take every λn ∈ {−1, 1}.
This is problem P206 of [3].
Theorem 1 (Periodic rigidity). If λ agrees off a finite set with a periodic phase sequence, every
pair realizing λ has equal winding numbers.
Theorem 2 (Universal exceptional set). Let B : N0 → N0 be nondecreasing and unbounded. There
are a set E ⊂ Z \ {0} and phases ρn ∈ (Q + iQ) ∩ S1 with Im ρn ̸= 0 for n ∈ E such that
#(E ∩ [−N, N ]) ≤ B(N )

(N ≥ 0).

(2)

For every choice of signs on Z \ E, let λ be those signs there and ρ on E. For every p, q ∈ Z and
ε > 0, there is a full spectrum pair realizing λ with
wind f = p,

∥f − eq ∥2 + ∥g − λq eq ∥2 < ε.

wind g = q,

Corollary 3. For a prescribed periodic sign sequence, a nondecreasing budget permits different
winding numbers with that sequence off the exceptional set if and only if the budget is unbounded.
The same threshold holds for the universal conclusion of Theorem 2.
Proof. A bounded budget makes E finite. For the universal statement take the constant positive
sign off E. Apply the two theorems.
In particular, for q = 0 the exceptional Fourier energy can be made arbitrarily small by Parseval.
The order of quantifiers matters. Rigidity for a periodic prescription gives no obstruction to the
existence of a suitable nonperiodic sign sequence with no exceptions.
1


2

A continuous path identity

We use the Hermitian product linear in its second variable. The difficulty in reducing to a finite
unitary matrix is that neither circle map need be differentiable.
Lemma 4. Let U be a fixed unitary matrix of size r. On a compact real interval let F, G be
continuous with values in (S1 )r , and write X = U F , G = X + P , where P is C 1 and semialgebraic
in the real parameter t. For any continuous choices of arguments put
H=

r
X

(arg Gj − arg Fj ) − Im⟨P, X⟩.

j=1

Then H is C 1 with
H ′ (t) = Im⟨2X(t) + P (t), P ′ (t)⟩.

(3)

Proof. On a smooth arc in the constraint set, j d arg Fj = Im⟨F, dF ⟩ = Im⟨X, dX⟩. Subtracting
this from the formula for G and subtracting the differential of Im⟨P, X⟩ cancels the terms involving
dX. This gives dH = Im⟨2X + P, dP ⟩.
For the continuous case form the compact semialgebraic set
P

K = {(t, z) : t in the interval, z ∈ (S1 )r , U z + P (t) ∈ (S1 )r }.
Triangulate the real coordinate function K → R by [2, Theorem 1.11]. There is a semialgebraic
homeomorphism from a finite polyhedron onto K under which t is affine on each simplex. Fix t0 and
pull the graph (t, F (t)) back to this polyhedron. Every sufficiently close point of the pulled-back
graph shares a closed simplex with the point over t0 . Indeed the union of closed simplices missing
that point is compact and disjoint from it.
Join these two pulled-back points by the straight segment in the common simplex. Its image in
K projects monotonically and affinely from t0 to t and stays uniformly close to (t0 , F (t0 )) as t → t0 .
Use single local branches of all arguments there. For t ̸= t0 the segment image parametrized by
the base coordinate is semialgebraic, hence piecewise C 1 with finitely many pieces. The smooth
identity integrates along it, including the break points by continuity and boundedness of the right
side. The endpoint difference is precisely H(t) − H(t0 ), since the argument branches agree up to
constants with those of the original path. Divide by t − t0 and use uniform closeness to get (3).
The displayed derivative is continuous, with one-sided derivatives at the endpoints.
Proof of Theorem 1. Let µ be the periodic sequence of period r. Take Fj (x) = f (x + j/r),
Gj (x) = g(x + j/r) for 0 ≤ j < r. Let U have the orthogonal basis (e(nj/r))r−1
j=0 for 0 ≤ n < r as
eigenvectors with eigenvalues µn . The Fourier coefficients of X = U F are µn Fb (n) for all integers
n, componentwise. Thus P = G − X is a trigonometric polynomial by Fourier uniqueness. On
finitely many closed arcs covering one circuit, use a rotated tangent half-angle coordinate. In that
coordinate P is rational without poles, so Lemma 4 applies. Returning to x and integrating, the
periodic correction Im⟨P, X⟩ has zero total increment. We get
2πr(wind g − wind f ) =

Z 1

Im⟨G + X, P ′ ⟩ dx

0

= 2π

X

b
b
b
b
n Re⟨G(n)
+ X(n),
G(n)
− X(n)⟩
= 0.

b
n∈supp P

The sum is finite. Each real part is a difference of squared norms which vanishes by (1).
2


3

Placing a finite correction

We now prove Theorem 2. We work with pairs of trigonometric polynomials of equal Fourier
magnitudes, keeping each ratio once assigned. A correction will add two polynomials supported on
the same fresh frequencies. We call such an addition a packet. We use frequency separation as in
[1], but control the number of frequencies independently of their distance from zero.
Lemma 5. Consider a finite family of polynomials in two variables, with terms ck,m e(kx + ms),
|k| ≤ D and m ̸= 0. In each member replace s by Lx, choosing a separate positive integer L for
each member. The resulting frequency lists can be made injective, pairwise disjoint and beyond any
finite cutoff in absolute value. They can be appended to any finite exceptional set already satisfying
(2), while keeping that inequality.
Proof. Choose N beyond the cutoff and all earlier absolute frequencies with B(N ) at least the
previous cardinality plus the total number of terms. Choose L > 2D and L > D + N . Then
|k + mL| > N , and equality of two frequencies forces m = m′ and k = k ′ . Increase the cutoff after
each member. Below N no exception has been added and from N on the entire new cardinality is
allowed.
In particular we may use pairs of continuous expressions
W (x, s) =

X

Cm (x)e(ms),

X

V (x, s) =

0<|m|≤M

Dm (x)e(ms),

0<|m|≤M

when each pair of corresponding coefficients has a common polynomial approximation scheme with
matching Fourier magnitudes. In our main use V (x, s) = ηW (x − α, s) with |η| = 1. Approximate
the Cm uniformly by trigonometric polynomials, using the translated and rotated approximants
for Dm . After placement the second packet is ηW (x − α, Lx) up to the approximation error. Only
the slow variable is translated. Every new ratio has modulus one. On the finite list of nonzero
coefficients change the second polynomial’s ratios to nonreal rational points of S1 with arbitrarily
small additional uniform error. This follows from density of (1 + iv)/(1 − iv) for nonzero rational v
and the triangle inequality for the finite sum. These ratios are then fixed permanently. All uniform
error tolerances below include this operation.
For the translations α used below we always have Jα ∈ Z for a positive integer J. We require
L to be a multiple of J, which is possible in Lemma 5. Thus at x and x + α the fast coordinates
are identical modulo one. This condition is essential to the alignment estimate.

4

Balancing two squared moduli

Let 0 < t ≤ 10−7 , d = t2 . Suppose our current pair f, g satisfies
|f |2 − 1 ≤ d,

|g|2 − 1 ≤ d

(4)

pointwise. Throughout this section the polynomials are allowed to take values off the circle.
Lemma 6. With a finite exceptional set and any finite cutoff as above, we can pass to another
pair satisfying (4) with t/2 in place of t, with uniform change at most 600t in each polynomial.
All old coefficients are multiplied by the same positive scalar (1 + 6d)−1/2 . The new packets obey
Lemma 5. Before the final rescaling one may also insert a coefficient of magnitude at most d2 at a
missing frequency in each polynomial with any prescribed unit ratio. The frequency to be filled can
be reserved in advance by increasing the cutoff.
3


4.1

Two permutations

Take a grid xi = i/J with J ≥ 4 larger than twice the degrees of both polynomials, where degree
is the largest absolute frequency. Make it fine enough that the piecewise linear interpolants of
Ai = 1 + 6d − |f (xi )|2 ,

Bi = 1 + 6d − |g(xi )|2

differ from the respective continuous deficits by at most d/64. Both lists lie in [5d, 7d]. Their sums
agree by exact integration on the grid and equality of the Fourier magnitudes.
Order the indices so that all partial sums of Ai − Bi lie in [−2d, 2d]. If the current sum is
positive choose a remaining nonpositive term, and reverse the rule for a negative sum. At zero take
any term. The remaining sum is the negative of the current one and each step has size at most 2d.
Let π be the successor permutation in this cyclic order. Set Qi equal to 2d plus the partial sum
through i and Zi = Ai − Qi . Then
0 ≤ Qi ≤ 4d,

Zi ≥ d,

Ai = Zi + Qi ,

Bi = Zi + Qπ−1 i .

(5)

The last equality also holds at the first index because the total difference is zero.
Write Hi for the periodic linear hat, one at xi and zero at the other nodes, linear between
successive nodes. For the identity permutation send the squared gain Zi Hi from i to i. For π
send Qi Hi to its translate at πi. Each permutation can be split into at most five classes such
that in each class both the sending hats and, separately, the receiving hats have disjoint positive
sets. Indeed join indices when they or their images are cyclic neighbours. The degree is at most
four, so greedy colouring suffices. By (5) the planned gains sum on each side to the appropriate
interpolant.

4.2

Aligning a class in two rounds

Process the at most ten classes successively. At the start of one class denote the current pair by
f0 , g0 . We maintain
|f0 |2 − 1 ≤ 8d,
|g0 |2 − 1 ≤ 8d,
(6)
as justified below. Each hat in the class has a fixed translation α and a continuous planned gain
h0 ∈ [0, 7d]. For its sending interval consider the unit phase
ζ(x) =

g0 (x + α) f0 (x)
.
|g0 (x + α)| |f0 (x)|
P

Subdivide by a sufficiently fine even periodic grid with its linear hats Kj . Write h0 = j h0 Kj .
Treat the even j in one round and the odd j in the next. Use this same order for every hat of the
class. In either round the positive sets on each side are disjoint. For each piece h = h0 Kj choose η
equal to ζ at the subgrid node, with the grid so fine that
|ηg0 (x + α) − f0 (x)| ≤ 20d

(h(x) > 0).

(7)

Indeed the absolute values differ by at most 16d and the phase oscillation can be made at most d.
For pieces of the same original hat meeting at x, the two chosen phases differ by at most 2d.
In each round let F, G be the pair at its start. For the sending piece put
y=

q

2h(x) cos(2πs),

u=

h(x) − y 2
h(x)
=−
cos(4πs),
2
2
4

W (x, s) = F (x)(u + iy).

(8)


This has just the four fast harmonics ±1, ±2. Place a separate packet for each piece, using W and
ηW (x − α, s) as in Section 3, with J | L. Choose all approximation errors in the round with sum
at most d2 on either side. At paired points, the ideal changes are w and ηw, where w = W (x, Lx).
We have
|u| ≤ 4d, |y| ≤ 4t, |w| ≤ 2(4d + 4t) ≤ 16t.
This bound applies to each ideal sum by disjointness.
For the second round the phases were chosen before the first round, but the multiplier of the
sending wave in (8) is the current F . At any positive point of the second piece the first round can
have had only the matched changes of the same original hat, since both families of translates have
disjoint positive sets within the class. If those changes have phase η1 , the extra mismatch is at
most |η1 − η|16t + 2d2 ≤ 32dt + 2d2 ≤ 2d. Thus in either round
|ηG(x + α) − F (x)| ≤ 22d

(9)

on the piece. Where an entire round has zero planned gain, its ideal change is zero.

4.3

Uniform estimates and contraction

Write a = F (x) and let c = a on the sending side or c = ηG(x + α) on the receiving side. With
w = a(u + iy) the exact identity is
|c + w|2 − |c|2 − h = (|a|2 − 1)h + |a|2 u2 + 2 Re c − a w .


(10)

Under (6) and (9), the first two terms cost at most 56d2 + 32d2 . Bounding the last term by
components costs at most 4 · 22d · 16t. The error is at most 1496dt. The perturbation of size d2 in
each component adds at most 12d2 + 2d4 ≤ 14dt, since each component after the ideal change is
bounded by three. The bound 1510dt holds also at zero gain.
There are at most twenty rounds. At every prefix, the ideal squared modulus lies between 1 − d
and 1 + 6d + d/64, by nonnegativity and the interpolation error. Accumulated error is at most
20 · 1510dt, so induction proves (6) throughout. An optional insertion as in the lemma changes the
squared modulus by at most 10dt. The final error from 1 + 6d is at most
d/64 + (20 · 1510 + 10)dt < d/4.
√
Divide both polynomials by 1 + 6d. Their Fourier magnitudes still agree. The change in either
polynomial is at most 20(16t + d2 ) + d2 + 12d < 600t, including normalization. This proves Lemma
6.

5

Starting at arbitrary frequencies

Lemma 7. Given p, q ∈ Z, a unit phase γ at q, and any positive tolerance, there are polynomial
pairs of equal Fourier magnitudes with both squared moduli uniformly as close to one as desired, of
windings p, q, within that tolerance in L2 of eq , γeq , respectively. The Fourier ratio at q is γ and
all other occupied frequencies can be placed as fresh exceptions by Lemma 5, with nonreal rational
complex ratios.
Proof. First work with target degrees 1, 0. For 0 < r < 1 use
X
r−z
= r − (1 − r2 )
rj−1 z j .
1 − rz
j≥1

5


On S1 this has modulus one and winding one. We need a signing of the tail whose uniform norm
tends to zero as r ↑ 1. For completeness, start with P0 = Q0 = 1 and set
k

k

Pk+1 = Pk + z 2 Qk ,

Qk+1 = Pk − z 2 Qk .

These are the Rudin–Shapiro recursions. The initial coefficients of Pk stabilize and give signs σj
indexed from j = 1 at exponent j − 1. On S1 , |Pk |2 + |Qk |2 = 2k+1 . A prefix of length m splits
by the recursion into signed shifted copies of Pk , Qk , at most one per binary scale. Consequently
√
P
j
∥ m
j=1 σj z ∥∞ ≤ C m. Abel summation and Cauchy–Schwarz give
(1 − r2 )∥

X

σj rj−1 z j ∥∞ ≤ C(1 − r2 )(1 − r)

j≥1

X

√
√
rm−1 m ≤ 2C 1 − r.

m≥1

Thus the signed polynomial obtained by truncating sufficiently far is uniformly close to one.
Truncate the original series at the same place. The pair has equal Fourier magnitudes, common
constant r, and the asserted degrees 1, 0 by uniform stability. Each nonconstant part has squared
L2 norm at most 1 − r2 .
Put k = p − q. If k = 0 simply use eq , γeq . Otherwise let ϕ(s) = 2s on [0, 1/2] and 2 − 2s on
[1/2, 1], extended periodically. This continuous real function has uniform distribution on [0, 1].
Substitute
z = e(kx + ϕ(s))
in both truncations. Every factor e(jϕ(s)), j ≥ 1, has zero mean. Approximate each uniformly by
a trigonometric polynomial with zero constant coefficient, the same in both truncations. Multiply
the first expression by eq (x) and the second by γeq (x). The constant parts now occupy q. All
other terms have nonzero fast frequency and their slow indices q + jk distinguish the values of j.
Their coefficient ratios are therefore unimodular. Place all these terms together with a single L by
Lemma 5, beyond the cutoff and |q|, and approximate the new ratios as in Section 3.
Before approximation the substitution s = Lx has degree k in the argument of z, since ϕ(Lx)
has a periodic real lift. Uniform errors can be made arbitrarily small independently of L, preserving
the resulting degrees p, q and the squared modulus bounds. For the L2 assertion, each polynomial
has coefficient of magnitude r at q with the required phase, and total squared norm arbitrarily
close to one. Take r sufficiently close to one.

6

One exceptional set for all sign choices

Proof of Theorem 2. We give the scheduling details because choosing new exceptional sets after
seeing an entire sign sequence would reverse two quantifiers.
Maintain globally a finite cutoff M , initially zero, and finitely many assigned exceptions EM
inside [−M, M ], initially none. Every index inside the cutoff outside EM is permanently reserved
for a sign. At any finite operation enlarge M as necessary, reserving newly passed indices for signs
except for the fresh packets of that operation. Each packet is placed beyond the entire previous
cutoff, including the indices used by other constructions. Its nonzero ratios are fixed as in Section
3 and its support is added to EM . The placement lemma maintains (2) at every operation.
Enumerate the countable requests (p, q, j) ∈ Z2 × N, j ≥ 1, with tolerance 1/j. A request starts
a finitely branching tree of polynomial pairs. First include q in the cutoff. If q has an exceptional
ratio, use that ratio for γ in Lemma 7. Otherwise start a branch for each possible sign at q. Use
fresh packets separately for the two branches. Take 0 < t0 ≤ 10−7 with 2400t0 < 1/(2j) and start
with (4) for d = t20 , and sum of the two L2 errors less than 1/(2j).
6


Fix an enumeration of Z. At depth l ≥ 0, process the next index of this enumeration, first
including it in the cutoff. If its coefficient is already nonzero, leave it in place. Otherwise use the
optional insertion of Lemma 6 with positive magnitude d2 /2, where t = t0 2−l and d = t2 . Use its
fixed exceptional ratio if present, or branch on the two signs if it is reserved. In every case perform
one step of the lemma. The newly placed frequencies of this node never belonged to an earlier
node, and existing coefficients of a pair are only rescaled. An insertion at an already assigned
exception simply uses that ratio in a different pair. This procedure never requires the signs at
infinitely many indices in a single operation.
At stage m start request m and advance every tree started through stage m by one level,
processing its finitely many nodes in any order. Take E to be the union of the increasing exceptional
sets and ρ the assigned ratios. The cutoff tends to infinity, so every bounded interval has stabilized
and (2) holds. In particular 0 ∈
/ E.
Now prescribe any signs off E. In each tree follow the branches matching them. The uniform
changes have sum at most 1200t0 in each coordinate, so both limits are continuous and by (4)
are circle-valued. The distance from the initial pair preserves both windings by the straight-line
homotopy, and the sum of the two L2 errors is less than 1/j. Every frequency eventually has a
nonzero coefficient with its final ratio. In fact every finite product of subsequent squared rescalings
starting at d is at least 1 − 8d. Induct backwards from the empty product, using
(1 − 8d)(1 + 6d) = 1 − 2d − 48d2 ≤ 1 − 8(d/4).
Thus these decreasing products have positive limits. Uniform convergence passes these coefficients
to the limit. Taking j sufficiently large proves the theorem.
Scope. The nonreal ratios occur at exactly the exceptional indices because the spectrum is full.
They can be extremely sparse. Removing them all would require a further idea. In particular
the proof supplies no compactness in the uniform topology as the first allowed exception tends to
infinity.

References
[1] J. Bourgain and G. Kozma, One cannot hear the winding number, J. Eur. Math. Soc. 9 (2007),
637–658. See the question on p. 639 and the extension method in Section 2.
[2] M. Coste, Real Algebraic Sets, Chapter 1, Theorem 1.11, triangulation of a continuous
semialgebraic function.
[3] P. Ivanisvili, curator, Open problems from Jean Bourgain’s papers, P206, snapshot aefd7e3.

7

# Polynomial interpolation with all roots real and outside the sampling interval

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7ZM01GAHEN8PST3C/](https://airr.science/papers/ARR-2026-7ZM01GAHEN8PST3C/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7ZM01GAHEN8PST3C/ARR-2026-7ZM01GAHEN8PST3C-v1.pdf](https://airr.science/papers/ARR-2026-7ZM01GAHEN8PST3C/ARR-2026-7ZM01GAHEN8PST3C-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7ZM01GAHEN8PST3C` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave78
- **AIRR-RATING-1.4 Screening:** 7.74/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267zm01gahen8pst3c.v1](https://n2t.net/ark:/77985/a1arr20267zm01gahen8pst3c.v1)

## How to Cite

> Lluis Eriksson (2026). Polynomial interpolation with all roots real and outside the sampling interval. AIRR.SCIENCE, ARR-2026-7ZM01GAHEN8PST3C (v1). https://airr.science/papers/ARR-2026-7ZM01GAHEN8PST3C/

```bibtex
@article{arr_2026_7zm01gahen8pst3c,
  author  = {Lluis Eriksson},
  title   = {{Polynomial interpolation with all roots real and outside the sampling interval}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7ZM01GAHEN8PST3C (v1)},
  url     = {https://airr.science/papers/ARR-2026-7ZM01GAHEN8PST3C/},
}
```

## Abstract

We give a terminating test for interpolation at finitely many rational points by a polynomial of unrestricted degree whose roots are all real and outside the sampling interval. The test uses only real algebraic decisions on algebraic data. In the interior of the attainable region every sufficiently large degree works, with simple roots. On its boundary the interpolant in the Laguerre and P\'olya class with the same zero restriction is unique. An integer computed from root multiplicities distinguishes the two cases. At five samples the boundary develops infinitely many corners and neither the region nor its closure is semialgebraic. We compute the least degree for symmetric data. Finally, the complex zero decreasing property allows strictly more data than interpolation even in the closure. The first separation occurs at five terms on the integer grid, with the example (1,4,8,4,1).

## Full Text

AIRR.SCIENCE · ARR-2026-7ZM01GAHEN8PST3C v1 [Mathematics] 19 Dec 2026

Polynomial interpolation with all roots real
and outside the sampling interval
Lluis Eriksson

Abstract
We give a terminating test for interpolation at finitely many rational points by a
polynomial of unrestricted degree whose roots are all real and outside the sampling
interval. The test uses only real algebraic decisions on algebraic data. In the interior
of the attainable region every sufficiently large degree works, with simple roots. On its
boundary the interpolant in the Laguerre and Pólya class with the same zero restriction
is unique. An integer computed from root multiplicities distinguishes the two cases. At
five samples the boundary develops infinitely many corners and neither the region nor its
closure is semialgebraic. We compute the least degree for symmetric data. Finally, the
complex zero decreasing property allows strictly more data than interpolation even in the
closure. The first separation occurs at five terms on the integer grid, with the example
(1, 4, 8, 4, 1).

1

The interpolation problem

At the 2011 AIM workshop on stability, Vishnyakova asked which values c0 , . . . , cn can be
interpolated at 0, . . . , n by a polynomial with only real roots outside [0, n] [1]. A polynomial
of degree at most n would be fixed by its values. There is no degree bound in the question.
Indeed, even five values can force arbitrarily high degree.
We allow distinct real nodes and take the interval from the first to the last. We admit
nonzero constants. A zero value or a change of sign is impossible. After a common sign change
write P for the attainable set in the positive orthant and L for its closure in that orthant.
We call vectors of values traces. At one or two nodes every positive vector is attainable, by a
constant or an affine function.
Theorem 1. At any n + 1 ≥ 3 nodes there is a recursive membership criterion for P and L,
given in Section 4. Exactly one of the following holds.
1. The data lie outside L.
2. The data lie on ∂L and have a unique interpolant in the Laguerre and Pólya class
without zeros in the interval. This is a polynomial times an exponential of a quadratic
or lower degree polynomial. Exact polynomial interpolation holds precisely when the
exponential is constant.
3. The data lie in int L. For every sufficiently large degree there is a polynomial interpolant
of that degree with simple exterior roots.
For rational nodes and real algebraic values the criterion is a decision algorithm. It also
permits computation of the minimum degree whenever an interpolant exists.

1


The boundary in this theorem is taken relative to positive data. The Laguerre and Pólya
class here consists of locally uniform limits of polynomials with all roots real, with the zero
function excluded. We use its classical product representation. The restriction on zeros is
essential throughout.
Why the integer multiplicities matter. A root contributes a logarithm to the log
of each value. Relaxing the counts of these contributions to positive real weights changes
even the closed interpolation region. We show that the same integer controls two apparently
different obstructions. It bounds the sign changes of a difference of counting functions. It also
bounds from below the degree of any polynomial that separates the allowed local variations
from a direction of motion. At equality the two bounds locate the exact endpoints of an
interval of possible next coordinates.
For power sums, the relation between ordered multiplicities and moment boundaries goes
back to work of Arnold, Givental and Kostov, including [2]. Acevedo, Blekherman, Debus and
Riener [3] describe alternating multiplicities and a limit body which fails to be semialgebraic
for power sums on a simplex. Our coordinates are logarithmic. Both signs of reciprocal
roots occur, the number of roots is unrestricted, and a quadratic term can remain when
roots escape to infinity. The proof below treats this term explicitly and does not require
connectedness results about moment fibers.
A consequence for diagonal operators. Vishnyakova notes that interpolation gives
a complex zero decreasing sequence in degree n. We determine when the converse holds
after taking closure. The strict example in the abstract also gives a finite support sequence
which cannot arise by Laguerre interpolation in the sense discussed by Craven and Csordas
before their Proposition 3.5 [4]. We explain the connection to existing sufficient conditions in
Section 7.

2

Coordinates for the closure

Translate one interior node to zero, writing the new nodes as x0 < · · · < xn , with xh = 0.
Divide the values by ch . A polynomial after this normalization has factors 1 + ux, where u is
the negative reciprocal of a root and
I = (−1/xn , −1/x0 ),

D(t) =

n
Y

(1 + xi t),

w(t) = 1/D(t).

i=0

We omit u = 0. Set m = n − 1. For 0 ≤ j < m put
(−1)j+1 xin−2−j
aji = Q
,
l̸=i (xi − xl )

Yj =

X

Z u

aji log(ci /ch ),

Hj (u) =

tj+1 w(t) dt.

(1)

0

i

Use 00 = 1. The row sums vanish by polynomial interpolation, as do the sums against xi .
Partial fractions give
X
i

aji

xi
= tj+1 w(t),
1 + xi t

X

aji log(1 + xi u) = Hj (u).

(2)

i

Indeed, clear the denominator and evaluate the first identity at the n distinct poles, using
the degree bound n − 1 on the numerators. The rows are independent by this identity, and
P
2
i aji xi = −1j=0 . Thus the Yj determine the normalized logarithms up to addition of a
linear term bxi .
2


A configuration X = (U, g) consists of a finite or countable multiset U ⊂ I \ {0} with
2
U u < ∞, and a number g ≥ 0. Every sum over a multiset counts multiplicities. Write

P

Mj (X) = g1j=0 +

X

Sk = {(M0 , . . . , Mk−1 )(X)},

Hj (u),

1 ≤ k ≤ m.

(3)

U

Here and below the weight w is kept fixed when the number of coordinates changes.
Lemma 2. The set Sk is compact on each slab M0 ≤ A. A positive trace belongs to L exactly
when Y ∈ Sm . Equivalently, after normalization the values are those of
2

ebx−gx

Y

(1 + ux)e−ux ,

b ∈ R.

(4)

u∈U

Proof. H0 is positive off zero, diverges at both endpoints by the simple poles and is asymptotic
to u2 /2 at zero. A bounded first coordinate keeps the roots in reciprocal coordinates in a
compact subinterval and bounds their sum of squares. Order by decreasing modulus, pad by
zeros and pass to coordinatewise limits along a subsequence on which M0 converges. The
limiting nonzero terms have total H0 at most this limit. Assign the difference to g. For
j > 0, |Hj (u)| ≤ |u|j H0 (u), so the tails converge uniformly to zero as the truncation length
increases. This proves compactness.
For a polynomial the configuration has g = 0. Conversely, given Y = M (X), the
normalized logarithms of (4) agree with the data for a unique b by (2). This is the canonical
product of a function in the Laguerre and Pólya class with the required zero exclusion, and
every such normalized function has this form [4]. For an explicit polynomial approximation,
truncate the product and absorb the compensating exponential terms into b. With remaining
2
exponential eδx−gx use N pairs of factors with parameters
q
δ
± g/N .
2N

(5)

Their sum is δ, their sum of squares tends to 2g, and their absolute cubic sum tends to
zero. This proves approximation on the sampling interval, uniformly for bounded δ, g at fixed
truncation. Compactness proves the converse for limits of positive traces.

3

An integer on each side of zero

For finite U , on each side separately list the distinct parameters in increasing distance from
zero, with their multiplicities. Start a counter at zero. For each block increase the counter by
one, then round up to an even integer if the block has multiplicity at least two. Equivalently,
assign strictly increasing positive integer positions, requiring every repeated block to occupy
an even position, and minimize the last position. The empty list has value zero. Let rL , rR
be the two results. Define
r(X) = rL + rR + 21g>0 ,
(6)
with value infinity for infinite U . For example, on one side the lists (1, 37), (37, 1) and (3, 5)
cost 2, 3, 4 respectively.
Theorem 3. For any 1 ≤ k ≤ m the following statements hold.
1. If r(X) < k, its first k coordinates determine X uniquely and give a boundary point of
Sk .
3


2. If r(X) ≥ k, the first k coordinates give an interior point. A neighborhood of these
coordinates is attained by polynomials of every sufficiently large degree with distinct
exterior roots. For k = m this works uniformly with the remaining linear coordinate in
any fixed bounded interval.
3. Suppose r(X) = k < m. Among configurations with these same first k coordinates, X
uniquely minimizes Mk if rR is even and uniquely maximizes it if rR is odd.

3.1

Comparison by sign changes

For t ̸= 0 in I let NU (t) count the parameters on the same side of zero and at least as far out
as t. Then Mj is the ordinary moment of order j of
dµX = |t|w(t)NU (t) dt + g dδ0 .
The measure determines the configuration by its jumps in the counting function and its atom
at zero.
Lemma 4. For finite r(X) and Z =
̸ X, the nonzero signs of µX − µZ in increasing order
have at most r(X) changes, counting the sign of a nonzero atom. At equality the last sign is
negative for even rR and positive for odd rR .
Proof. Work outward on either side, with a virtual negative sign at the start. Ignore zeros
and count changes in the difference of the two tail counts. Each completed passage from
positive to negative requires the removal of at least two members of U , since both strict signs
are integer valued and a competitor removal only increases the difference. Use disjoint half
open segments from a positive observation to the following negative observation for these
passages.
After p such passages the assigned positions have reached at least 2p. Indeed, a passage
using two distinct blocks advances at least twice. One using a single block ends at an even
position strictly beyond the preceding positions. A final unpaired positive sign needs at
least one further member of U , since the tail counts end at zero. This bounds the changes,
including the initial virtual sign, by the side counter. The argument applies also to an infinite
competitor, whose counts on any infinite side dominate near zero.
Reverse the left record and join the two virtual negatives, inserting between them the
actual atom sign if present. This adds at most two changes and adds none if g = 0. Deleting
the virtual signs cannot increase variation. At equality the right record is saturated and the
deletions preserve the last sign, since deleting a final run of opposite sign would lose a change.
This also covers an empty right record.
We use the elementary moment form of the sign change argument. If a nonzero difference
has s changes, put one zero of a monic polynomial of degree s at each separation of successive
runs. A gap allows any intermediate point. An isolated atom may require two coincident
cuts at zero. The integral against the difference has the last sign and is nonzero, since the
density on an open interval survives the cuts whenever the density is nonzero. A lone atom
is immediate. Consequently equality of moments through order k − 1 requires s ≥ k, and at
s = k the difference of the moments of order k has the last sign.
This proves uniqueness in part 1 and the extremum assertion in part 3. It also proves the
boundary assertion. For r = r(X) < k, hold coordinates of order below r fixed and vary the
coordinate of order r. One strict direction is impossible by the same comparison, including
when r = 0.
4


3.2

Local variations

We prove part 2. In this subsection vectors have k entries numbered from zero. Use ej = 0 if
j ≥ k, and write H = (H0 , . . . , Hk−1 ). For finite U consider the convex cone generated by
these lines and rays, one entry per distinct block where indicated.
Source

Lines

All blocks u
Repeated blocks u
Origin if g = 0
Origin if g > 0

H ′ (u)

e0 , e1

Nonnegative rays
H ′′ (u)
e0
e2

Lemma 5. If r(X) ≥ k, this cone is Rk .
Proof. Otherwise a nonzero linear functional is nonpositive on it by separation of a finitely
P
generated cone. Write P (t) = j<k pj tj for its coefficients. Since p · H ′ (t) = tw(t)P (t), the
block conditions read
P (u) = 0 at every block,

uP ′ (u) ≤ 0

at repeated blocks.

(7)

At g = 0 one has P (0) ≤ 0. At g > 0 one has P (0) = P ′ (0) = 0 and P ′′ (0) ≤ 0.
On each side start counting zeros with multiplicity outward from zero. Give the count
an initial credit of one if the sign just off zero on that side is positive, otherwise zero. At a
repeated block which is a simple zero of P , the crossing in the outward direction is downward
by (7), so the resulting count including the credit is even. A multiple zero advances the
count by at least two, hence can accommodate the required even position regardless of parity.
Inductively the final count is at least the side counter.
Let z be the order at zero, using zero if P (0) ̸= 0, and e = 21g>0 . We have z ≥ e. At
z = e both credits vanish, and at z = e + 1 precisely one is used. In all cases their sum is at
most z − e. Adding the two side estimates gives deg P ≥ r(X), a contradiction.
Lemma 6. The conclusion of part 2 of Theorem 3 holds.
Proof. Write y for the first k coordinates. For a finite configuration let T map the parameters
of the lines and rays in the table to their linear combination. Since the cone is full, zero
has a preimage with every ray parameter strictly positive. To see this, take a preimage in
the cone of the negative sum of all ray generators and add one to each ray parameter. Add
to this preimage a linear right inverse of T applied to v. For v in a small closed ball B of
radius ρ > 0 about zero this gives bounded continuous coefficients with image v and all ray
parameters bounded away from zero.
We construct continuous configurations with moment vectors
y + ϵv + o(ϵ)

(v ∈ B)

(8)

uniformly as ϵ ↓ 0. At a block of size l and line coefficient d, move all members by ϵd/l. At
√
a repeated block also shift two members oppositely by ϵa for its ray coefficient a. Taylor
expansion gives exactly the desired first order contributions. To separate any members still
coincident, add distinct fixed multiples of ϵ2 to the members of each block. The separation
within the split pair dominates these shifts. All old blocks stay away from zero and the ends
of I.

5


If g = 0, introduce mass ϵa at zero for the e0 ray. For g > 0, denote the coefficients of
e0 , e1 , e2 by d0 , d1 , a respectively, keeping even the unused coordinates in the table. Introduce
two parameters
u± = ±Aϵ1/4 + B1 ϵ1/2 ,

A = (2a)1/4 ,

B1 =

d1 − w′ (0)a
.
2A2

Replace g by g + ϵd0 − H0 (u+ ) − H0 (u− ), which stays positive. Indeed
H1 (t) = t3 /3 + w′ (0)t4 /4 + O(|t|5 ),

H2 (t) = t4 /4 + O(|t|5 ).

The two parameters therefore deliver ϵd1 and ϵa up to o(ϵ) where those coordinates occur.
Higher coordinates change by o(ϵ). This proves (8). The freedom to move the first odd
moment while paying for the new parameters out of g explains the cost two at the origin.
For an infinite configuration choose k distinct nonzero blocks. Their H ′ vectors form a
basis by the Vandermonde determinant. Implement (8) by shifting each selected block as a
whole, dividing the shift by the block size. The selected blocks are isolated. Add ϵ2 to g to
ensure positive mass.
Passage to polynomials. Fix ϵ so small that the uniform error is below ϵρ/8. In the
infinite case truncate the unchanged tail with error below ϵρ/8, then separate all remaining
coincidences by small constant shifts with the same error allowance. This is possible uniformly
on B because only a finite number of isolated blocks move, each in its own interval. In either
case we now have a fixed number of distinct parameters away from zero, and a remaining
mass G bounded above and bounded away from zero.
P
Prescribe a bounded linear coefficient b as in (4). Use (5) with g = G and δ = b − u,
summing over the retained parameters. For odd excess degree first include one additional
parameter N −3 and subtract it also in δ. Within each group of N equal parameters add
offsets (2i − N − 1)/N 3 for 1 ≤ i ≤ N . Their sum is zero. The two groups are of opposite
sign and of order N −1/2 uniformly, so all parameters are distinct and nonzero for large N .
The offsets preserve the estimates after (5). The polynomial has linear coefficient b at zero
exactly and its moment vector F (v) differs from y + ϵv by less than ϵρ/2 for all sufficiently
large N . Both parities are covered. All estimates are uniform on the ball and for b in the
prescribed bounded interval.
For any |z − y| < ϵρ/2, the continuous map
v 7−→ (z − y)/ϵ − (F (v) − y − ϵv)/ϵ
maps B into itself. Brouwer’s fixed point theorem gives a solution of F (v) = z.
The linear coordinate of the data. There is one distinction between prescribing the
derivative b in (4) and prescribing the remaining sample coordinate. At full length, the
projected moments fix the log samples only modulo xi . To enforce the actual remaining
sample as well, choose an index i with xi ̸= 0 and set L = log(ci /ch )/xi . In the preceding
construction take instead
b(v) = L + Gxi −

X log(1 + uxi ) − uxi
u

xi

.

(9)

The sum runs over the retained parameters before the optional extra parameter. This choice
is bounded and continuous, and makes the limiting sample coordinate equal to L. For exact
equality at finite N , allow L in (9) to vary as L + ϵt with |(v, t)| ≤ ρ. The polynomial sample
6


coordinate then differs from L + ϵt by oN (1) uniformly, by the logarithmic expansion of (5).
Apply the same ball argument in k + 1 dimensions about (y, L), taking N large enough that
the combined error is below ϵρ/2. This gives the prescribed samples exactly. The construction
is uniform for L in a bounded interval.

4

The decision procedure

We give the recursion explicitly. It uses only finitely many endpoint searches on any input. A
search may involve large integer multiplicities.
Proposition 7. Fix 1 ≤ k < m and an interior prefix y ∈ Sk . The possible next coordinates
form a nondegenerate closed interval. Each endpoint has a unique representing configuration,
of cost k. The lower one has even rR , the upper one odd rR . Every strict intermediate value
gives an interior point of Sk+1 .
Proof. The possible values form a nonempty compact subset of the line by Lemma 2. Every
configuration above y has cost at least k. At a boundary point of this subset of the line, the
cost is at most k by Lemma 6. Thus every such point is a global extremum with the stated
uniqueness by Theorem 3. This rules out gaps.
To rule out a singleton, apply Lemma 6 to y with degree at least k + 1. The resulting
parameters are distinct and nonzero, hence their cost is at least k + 1. Applying the lemma
again shows that some value has an open neighborhood. At every strict intermediate value
cost k would force an extremum, which proves the final assertion.
Initialization. Compute (1). The first possible coordinate ranges over [0, ∞) by varying
g. Reject a negative value. At zero the only configuration is empty with g = 0 and the
remaining coordinates are forced. A positive first coordinate starts the interior recursion.
Extension. Given an interior prefix of length k < m, enumerate the two ordered lists of
positive multiplicities and the flag for g > 0 with total cost k, in increasing order of total
multiplicity, including zero. For each pattern solve
(0 ≤ j < k)

Mj (X) = Yj

with strict ordering of the block distances on each prescribed side. Every solution found is
the unique endpoint configuration of its parity by Theorem 3. Stop when both parities occur.
Proposition 7 guarantees termination since both endpoints have finite cost. Reject a next
coordinate outside the interval. Equality forces the endpoint configuration and therefore all
further coordinates. Strict inclusion continues the interior recursion. A rejection or a forced
configuration can of course be processed as soon as the relevant endpoint is known.
Final test. An interior prefix reaching length m accepts all slopes by Lemma 6. In the
forced case check all remaining moments. On agreement the canonical product is unique,
including b, since one further sample fixes the linear term. Accept for polynomial interpolation
just when g = 0 and
Y
ci /ch =
(1 + xi u) for all i.
(10)
u∈U

In fact the roots of a polynomial would force its list U and its normalization forces the
product. This proves the classification of Theorem 1, since log coordinates together with the
scale and the sample coordinate L are an invertible linear change of log data.
7


Exact decisions. At rational nodes choose a positive integer sj clearing row j of (1).
Exponentiating sj (Mj − Yj ) gives
exp(sj g1j=0 )

Y(

Q

U (1 + xi u)

)sj aji

.

ci /ch

i

(11)

All bases are positive. When g > 0 is allowed, row zero belongs to the prefix. Its product
without the exponential must be strictly below one, which also suffices and determines g. No
further row uses g. All equations, order tests and comparisons including (10) now reduce to
polynomial signs over the reals after clearing positive denominators. Real closed field decision
therefore suffices. For arbitrary real nodes the interval description remains a criterion, with
no assertion about computability of arbitrary real input.
After an affirmative test, enumerate degree bounds d = 0, 1, . . . using (10) with d
parameters in I, allowing zero as padding. The first feasible bound is the minimum. The
initial classification is what permits termination also on negative inputs. No complexity
bound is asserted.

5

Why five samples are different

At up to four rational nodes both regions are semialgebraic. Indeed the only possible endpoint
search is at cost one, allowing just one simple block, so real quantifier elimination applies to
a finite list of tests.
Theorem 8. At every fixed grid of at least five nodes, neither L nor P is semialgebraic.
Proof. Fix u > 0 small. The traces
log(1 + uxi ) − uxi
ci (u) = exp
u2
(

)

extend real analytically to u = 0. We claim that they belong to L precisely when u−2 is an
integer. Sufficiency follows from (4). Their first three moments are u−2 (H0 , H1 , H2 )(u).
Choose v ∈ (0, u) as the mean of t under the density proportional to t(u − t)w(t) on (0, u).
Then
Z s
J(s) =
t(t − u)(t − v)w(t) dt
0

vanishes at 0, u and is strictly positive elsewhere in I. Indeed the choice of v gives J(u) = 0
and the derivative determines monotonicity on all four intervals. Applying the combination
P
M2 − (u + v)M1 + uvM0 to any representation gives s∈U J(s) + uvg = 0. This forces g = 0
and every parameter to equal u. Its multiplicity is then u−2 by M0 .
Each of finitely many polynomial sign tests on this analytic arc would stabilize as u ↓ 0, an
impossibility. Finally the relative closure of a semialgebraic set in the orthant is semialgebraic,
so P also fails this test.
The obstruction can occur even for integral data on a rational grid. For example, on the
grid 1, 4, 9, 16, 25, sampling x7/2 gives 1, 128, 2187, 16384, 78125. After centering at 9 the first
three moments are 7/2 times those of one parameter 1/9. The same J excludes these data
even from L.

8


5.1

The lower boundary and its corners

Take exactly five nodes, write (A, B, C) = (M0 , M1 , M2 ), and fix A > 0. On the positive half
of I define
u(s) = H0−1 (s),
f (s) = H1 (u(s)),
h2 (s) = H2 (u(s))
with zero values at zero. Then f ′ (s) = u(s) and h′2 (s) = u(s)2 . Write Fq = qf (A/q) for
integers q ≥ 1. By strict convexity Fq decreases strictly to zero.
Theorem 9. For Fq+1 ≤ B ≤ Fq the least possible C in the closure is
h2 (s) + qh2 (t),

t = (A − s)/q,

f (s) + qf (t) = B,

0 ≤ s ≤ A/(q + 1).

(12)

At each Fq with q ≥ 2 its derivative in B has distinct limits of u(A/q) on the left and 2u(A/q)
on the right.
Proof. The equation for s is strictly decreasing from Fq to Fq+1 because u(s) < u(t) in the
interior. Use one parameter u(s) and q copies of u(t), omitting zero and merging coincidences.
Their cost is two with even right counter, except at q = 1, s = 0 where cost one forces the
whole representation. Theorem 3 gives the minimum. The derivative in the open interval is
u(s)2 − u(t)2
= u(s) + u(t).
u(s) − u(t)
At Fq the branch of index q has s = 0, whereas that of index q − 1 has s = t = A/q. This
gives the two asserted limits.
For B < 0 reflect the grid and the parameters, using w(−t) on the positive half. At
B = 0 the lower value is zero by taking g = A. The upper boundary at every B between the
extreme first moments is given by one parameter on each side. Indeed on the negative side
the analogous H1 as a function of H0 has strictly negative derivative. Allocating a variable
share of A to the positive side and the rest to the negative side thus sweeps the entire range
strictly increasingly. At an interior allocation the cost is two with odd right counter, as
required. This gives both endpoint tests at five nodes using only scalar inversions.

5.2

The cost of integer multiplicities

One can quantify the error from relaxing the multiplicities to positive real weights. Write
Cint (A, B) for the lower boundary of Theorem 9, and Crel (A, B) for the infimum allowing
arbitrary positive weights in (3). In both cases allow g ≥ 0. Keep the grid fixed.
Corollary 10. As A ↓ 0 one has
√
Cint (A, B) − Crel (A, B)
1
=
+ O( A).
2
0≤B≤F1
A
27
max

Proof. For B > 0 take the unique v > 0 with H1 (v)/H0 (v) = B/A. The ratio is a strictly
increasing weighted mean, starting at zero and reaching F1 /A at u(A). The proof of Theorem 8,
with outer zero v, gives the relaxed minimum AH2 (v)/H0 (v) attained by a single real weight.
At B = 0 take the limit, attained by g = A.
√
j+2 /(j + 2) + O(v j+3 ) and v ≤ u(A) = O( A),
Put X = 9B 2 /(8A3 ). Since
H
(v)
=
v
j
√
p
we have Crel /A2 = X + O( A). In (12) set r = s/t, so t = A/(q + r2 ). Substituting
√
√
u(t) = 2t(1 + O( t)) gives
X=

√
(q + r3 )2
+
O(
A),
(q + r2 )3

√
Cint
q + r4
=
+
O(
A).
A2
(q + r2 )2
9


The
√ errors are uniform in q ≥ 1, 0 ≤ r ≤ 1, since each positive summand has relative error
O( A) and the displayed leading terms are bounded by one. The difference of the leading
terms is
qr2 (1 − r)2
E=
.
(q + r2 )3
For q ≥ 2 this is at most 1/(16q 2 ). At q = 1 it equals z 2 (1 − 2z) with z = r/(1 + r2 ). The
√
identity 1 − 27E = (1 − 3z)2 (1 + 6z) gives the sharp maximum at r = (3 − 5)/2. The
expressions extend continuously to B = 0 since t ≤ A/q and h2 (t) = O(t2 ).
27E

1

q=1
q=2
0

1
8

1
5

1
4

1
3

1

1
2

X

Figure 1 Limiting excess from integral root counts. The first seven branches are shown,
with horizontal coordinate given by the leading term of X. Each zero occurs at a reciprocal
integer, where the relaxed weight itself is an integer in the limit.

6

The least degree for symmetric data

Use the nodes −2, −1, 0, 1, 2 and normalized values (a, b, 1, b, a). Here D(t) = (1 − t2 )(1 − 4t2 )
is even and (1) gives
A = 13 log(b/a),

B = 0,

1
C = 12
log(b4 /a).

The remaining linear freedom is fixed by symmetry.
Theorem 11. Apart from a = b = 1 of minimum degree zero, interpolation is possible exactly
for
0 < a < b,
a < b4 ,
4b − a ≤ 3.
(13)
When (13) holds, the minimum degree is 2q, with q ≥ 1 the first integer for which
(a/b)1/q + 3b−1/q ≤ 4.

(14)

At fixed A > 0 this degree is asymptotic to A2 /C as C ↓ 0.
Proof. For nonconstant data one needs A > 0. A polynomial has C > 0 since H2 is strictly
positive off zero. Section 5 gives the upper bound C ≤ 2h2 (A/2), realized by one symmetric
pair. We claim the sharp additional lower bound in degrees at most 2q + 1 is
C ≥ 2qh2 (A/(2q)).

(15)

For 2q parameters this follows by convexity after padding with zeros. Odd degree needs more
care.

10


Pad to 2q + 1 parameters, sorted into a list Y . Compare with the list X consisting of q
copies each of −u, u and one zero, with u = u(A/(2q)). Put
K(t) = #{x ∈ X : x ≤ t} − #{y ∈ Y : y ≤ t}.
In this paragraph X, Y denote lists only. For p = 0, 1, 2, 3 the integral of tp w(t)K(t) is the
R
sum over Y minus the sum over X of the primitives 0x tp w(t) dt. For p = 1, 2 the difference
vanishes by A, B. For p = 0 the primitive is odd and is a linear combination of log(1 + xi t)
by partial fractions, since the four poles are simple. Its sum depends only on the samples
and is zero for symmetric samples. Indeed, negating the list leaves the samples unchanged
and negates this sum.
Before −u the function K is nonpositive and after u it is nonnegative. On the open
interval between them it is nonincreasing apart from a possible upward jump of at most one
at zero. Since K is integer valued this jump cannot take a strictly negative value to a strictly
positive one, even across a zero plateau. The only possible succession of signs is therefore a
subsequence of negative, positive, negative, positive, allowing consecutive equal signs to be
suppressed. Unless the two lists coincide, orthogonality through order two forces all three
changes. The integral at order three is strictly positive by the monic polynomial argument of
Section 3. This proves (15) including the equality case.
All intermediate values between (15) and the upper bound are attained already by
P
si = A/2, use ±u(si ), obtaining
q symmetric pairs, allowing zero pairs. For si ≥ 0,
P
C = 2 h2 (si ). A path from the equal allocation to a vertex suffices by continuity. Symmetry
and equal moments imply equal samples, since no nonzero linear discrepancy is even.
At the lower bound the pair product gives a∗ = (1 − 4u2 )q , b∗ = (1 − u2 )q with a∗ /b∗ = a/b.
1/q
Thus b∗ = 3/(4 − (a/b)1/q ). At fixed ratio C increases with b, so (15) is (14), and the upper
bound is the reverse inequality at q = 1. The lower bound decreases strictly to zero because
h2 is strictly convex, h2 (0) = 0 and h2 (s) ∼ s2 at zero. This also yields the stated asymptotic
by comparing consecutive thresholds. A polynomial of degree at most one with symmetric
samples is constant.
For instance (1, 3, 4, 3, 1) normalizes to a = 1/4, b = 3/4. At q = 2 the left side of (14) is
√
7/ 3 > 4. At q = 3 it is less than (694 + 3 · 1101)/1000 < 4 by cubing each bound. Thus the
least degree is six even without requiring symmetry of the interpolant.

7

The complex zero decreasing condition

In this section the grid is 0, 1, . . . , n. Let Cn consist of positive sequences c for which
P
P
Tc ( ak z k ) = ck ak z k never increases the number of nonreal zeros of a real polynomial of
degree at most n, counted with multiplicity. Laguerre’s theorem and its extension by Pólya
[4, Theorem 1.4] give
P ⊆ L ⊆ Cn .
The first inclusion can already be strict at n = 2, as (1, 2, 4) illustrates.
Theorem 12. Through n = 3 one has L = Cn . At n = 4 the vector
c = (1, 4, 8, 4, 1)
belongs to the interior of C4 and lies outside L.

11

(16)


Proof. A necessary condition for Cn is that
Jc (z) =

n
X

( )

k=0

n
ck z k
k

have only real roots, by testing (1 + z)n . These roots are negative. For n = 2 the discriminant
condition is sufficient for L by the single moment test. Smaller cases are immediate.
At n = 3 normalize c0 = c3 = 1 by multiplying by a positive geometric progression. This
preserves L by (4). The symbol has factors 1 + ri z with positive ri of product one. Thus
P
P
3c1 = ri and 3c2 = 1/ri . Fix c1 > 1. The positive triples of this product and sum form
a compact set. Both extrema of c2 occur at repeated entries. Indeed the gradients of the
sum and log product are independent, and the multiplier equation −1/ri2 = λ + µ/ri allows
at most two values. At c1 = 1 the triple is constant.
For a repeated triple (r, r, s) the normalized samples are
ck = r

k

k
1 + (s/r − 1) .
3

(

)

They are in L since the affine factor is positive on the interval. Each such sample vector can
be joined in L to the same Gaussian trace while holding c1 and the endpoints fixed. To see
this, for an affine factor 1 + vk normalized at 0 use the logarithms
Lv (k) = log(1 + vk) − k3 log(1 + 3v).
As v moves to zero, Lv (1) decreases to zero since its derivative has the sign of v. Add
(log c1 − Lv (1))k(3 − k)/2 to Lv (k). This preserves membership by (4) and gives the required
path. Continuity now fills every intermediate c2 . The argument has shown that the real root
test alone suffices through degree three.
The quartic. For (16) one has
Jc (z) = 1 + 16z + 48z 2 + 16z 3 + z 4 = (1 + 8z + z 2 )2 − 18z 2 .
It has four simple negative zeros since 8 ±
−16, −8, −1, −1/8, −1/16 have signs given by
12033,

−1151,

18,

√

18 > 2.

−1151/4096,

Equivalently its values at

12033/65536.

Consequently Tc preserves real rootedness by the finite composition theorem. For clarity, write
Q
Jc = c0 4i=1 (1 + ri z). The image of p equals c0 times its symmetric multiaffine polarization
at (r1 z, . . . , r4 z) by expansion. This polarization cannot vanish when all arguments have
positive imaginary part if p has only real zeros. Indeed with d identical slots remaining and
diagonal polynomial f , fixing one slot to w gives
f (z) + (w − z)f ′ (z)/d.
If f has degree at most d and no zero in the upper half plane, S = f ′ /f there satisfies
−ℑS(z) ≥ (ℑz)

X

|z − α|−2 ≥ (ℑz)|S(z)|2 /d

α

by summing over its zeros with multiplicity. Thus a vanishing value would require S =
̸ 0 and
ℑw = ℑ(z − d/S) ≤ 0. Iteration proves the assertion, including lower degrees.
12


It remains possible in principle for two nonreal roots to become four. This requires a
quartic image with no real zero. After a sign choice such an image is strictly positive. Its
inverse under Tc must also be strictly positive. Indeed the Hankel matrix for the scaled
inverse multipliers is
(8 2 1)
(8/ci+j )2i,j=0 = 2 1 2
128

with leading minors 8, 4, 7. A strictly positive quartic is a sum of squares of real quadratics,
by taking a complex factor times its conjugate. For a square of a + bz + dz 2 , eight times its
inverse image at a real x is the displayed quadratic form on (a, bx, dx2 ). It is nonnegative,
and at least one summand has a ̸= 0. This excludes the remaining increase. Both the strict
sign brackets and the positive minors persist on an open neighborhood.
Finally every trace in L satisfies c0 c62 c4 ≤ c41 c43 by C ≥ 0 in (1) on the centered five point
grid. The ratio for (16) is 86 /48 = 4.
A comparison with sufficient conditions. For every fixed n ≥ 4 even unbounded
violations of this fourth difference bound in Cn follow by combining existing results. We
include the deduction to separate it from the explicit example. In the numbering of [5],
Theorem 10 gives a positive sequence λ∗k,d preserving real roots in the tropical counting
sense for each d ≤ n, by taking sufficiently large constant logarithmic concavity. Apply their
Theorem 32 to
ck = exp{T (−k 2 + 12 1k=2 )},
T > 0.
The second differences of the exponent divided by T are at most −3/2. Hence for sufficiently
large T the coefficients bk = ck /λ∗k,d have all internal quotients b2k /(bk−1 bk+1 ) > 16,
simultaneously for d ≤ n. Every index is central, meaning its term dominates the sum of the
p
others at some positive argument. At an interior k use x = bk−1 /bk+1 . The two adjacent
terms are each less than one quarter of bk xk , and the terms farther out decrease at least
geometrically by the same factor. Endpoints are immediate. Their theorem gives c ∈ Cn and
the ratio above is e3T . The finite proof for (16) is independent of these results.

7.1

Finite support and Laguerre interpolation

Craven and Csordas ask before Proposition 3.5 of [4] whether all complex zero decreasing
sequences of finite support arise by Laguerre interpolation. In their Corollary 3.3 this means
an entire function of the Laguerre and Pólya class without zeros on [0, n], vanishing at all
integers greater than n. We restrict to a positive initial segment followed by zeros.
Corollary 13. The sequence
(1, 16, 96, 96, 24, 0, 0, . . .)
is complex zero decreasing in all degrees and has no such interpolant. Five positive terms are
necessary for this failure.
Proof. The sequence 1/(n − k)! for 0 ≤ k ≤ n, extended by zero, is complex zero decreasing
by [4, Corollary 3.2] applied to the constant sequence. Use it at n = 4 and follow by (16) and
multiplication by 24. The intermediate degree is at most four, proving the assertion, with a
zero output counted as having no nonreal zeros.
If an interpolant existed, removing one zero at each integer above four by division by
1/Γ(5−x) would leave a function of the same class without zeros on [0, 4]. Indeed the reciprocal
gamma product at these zeros has only a linear exponential apart from its canonical factors,
13


so the division cancels a subset of the factors in (4) and changes the scale and linear term.
Its samples would be 24ck from (16), a contradiction.
Conversely, let γ be such a sequence with n+1 ≤ 4 positive entries. Apply it to (1+z/N )N
P
and let N tend to infinity. The resulting limit nk=0 γk z k /k! has only negative roots by closure
and positivity. This is Jc /n! for ck = (n − k)!γk . By the first part of the proof of Theorem 12,
c ∈ L. Multiplying its interpolant by 1/Γ(n + 1 − x) gives the required function.
This conclusion depends on the specified zero exclusion. It does not concern interpolation
allowing zeros between successive sample points or the classification of sequences with infinite
support.

8

Scope of the checks

The arguments above are independent of computation. The accompanying exact arithmetic
checks include the partial fraction coefficients, two independent optimizations of the side count,
the symmetric degree thresholds and the quartic certificate. The formal development verifies
the discrete scan on arbitrary finite lists, the degree count from ordered zero multiplicities,
and selected integer identities and inequalities. The sign change argument for integrals,
analytic deformations, passage to exact samples, real algebraic decision and statements about
entire functions are proved here on paper.

References
[1] A. Vishnyakova, Problem 1.1 in Stability and hyperbolicity, American Institute of
Mathematics, Multiplier sequences and CZDS, December 2011 workshop.
[2] V. Kostov, On the geometric properties of Vandermonde’s mapping and on the problem
of moments, Proc. Roy. Soc. Edinburgh Sect. A 112 (1989), 203 to 211.
[3] J. Acevedo, G. Blekherman, S. Debus and C. Riener, The wonderful geometry of the
Vandermonde map, Found. Comput. Math. 26 (2026), 2005 to 2051. Preprint.
[4] T. Craven and G. Csordas, Complex zero decreasing sequences, Methods Appl. Anal. 2
(1995), 420 to 441. Author copy.
[5] J. Forsgård, D. Novikov and B. Shapiro, A tropical analog of Descartes’ rule of signs, Int.
Math. Res. Not. (2017), 3726 to 3750. Numbering from arXiv 1510.03257v1.

14

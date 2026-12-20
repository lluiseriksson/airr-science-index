# Chromatic roots at fixed corank

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5FDT2JYMVZ8R4BQ1/](https://airr.science/papers/ARR-2026-5FDT2JYMVZ8R4BQ1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5FDT2JYMVZ8R4BQ1/ARR-2026-5FDT2JYMVZ8R4BQ1-v1.pdf](https://airr.science/papers/ARR-2026-5FDT2JYMVZ8R4BQ1/ARR-2026-5FDT2JYMVZ8R4BQ1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5FDT2JYMVZ8R4BQ1` (`v1`) · **Date:** `2026-12-20` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave24
- **AIRR-RATING-1.4 Screening:** 7.90/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265fdt2jymvz8r4bq1.v1](https://n2t.net/ark:/77985/a1arr20265fdt2jymvz8r4bq1.v1)

## How to Cite

> Lluis Eriksson (2026). Chromatic roots at fixed corank. AIRR.SCIENCE, ARR-2026-5FDT2JYMVZ8R4BQ1 (v1). https://airr.science/papers/ARR-2026-5FDT2JYMVZ8R4BQ1/

```bibtex
@article{arr_2026_5fdt2jymvz8r4bq1,
  author  = {Lluis Eriksson},
  title   = {{Chromatic roots at fixed corank}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5FDT2JYMVZ8R4BQ1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-5FDT2JYMVZ8R4BQ1/},
}
```

## Abstract

Among graphs of corank k, the largest distance of a chromatic root from 1 is asymptotic to k/ k. This proves Conjecture 6.4 of Brown, Hickman, Sokal and Wagner. For all sufficiently large k the unique extremal core is K_2,k+1. The second largest radius comes from adding one edge inside the large part of K_2,k, and the gap is asymptotic to 1/ k. We also give a formula for the radius of each graph up to o(k/ k) and a limit law giving sharp bounds for every root of rank O(k) in decreasing order of distance from 1. The proof groups the high degree vertices by colour. Each identification costs one power of the colour variable, while the benefit is controlled by a count of repeated incidences. A local estimate on forbidden colours makes the comparison uniform in the number of vertices.

## Full Text

AIRR.SCIENCE · ARR-2026-5FDT2JYMVZ8R4BQ1 v1 [Mathematics] 20 Dec 2026

Chromatic roots at fixed corank
Lluis Eriksson
Abstract
Among graphs of corank k, the largest distance of a chromatic root from 1 is asymptotic
to k/ log k. This proves Conjecture 6.4 of Brown, Hickman, Sokal and Wagner. For all
sufficiently large k the unique extremal core is K2,k+1 . The second largest radius comes
from adding one edge inside the large part of K2,k , and the gap is asymptotic to 1/ log k.
We also give a formula for the radius of each graph up to o(k/ log k) and a limit law giving
sharp bounds for every root of rank O(log k) in decreasing order of distance from 1. The
proof groups the high degree vertices by colour. Each identification costs one power of the
colour variable, while the benefit is controlled by a count of repeated incidences. A local
estimate on forbidden colours makes the comparison uniform in the number of vertices.

1

The extremal problem

Let G be a finite nonempty loopless graph with chromatic polynomial PG . Write κ(G) for the
number of components and put
k = |E(G)| − |V (G)| + κ(G),

ρ(G) = max |q − 1|,
PG (q)=0

Rj = ρ(K2,j ).

We allow parallel edges and count them in k. Suppress duplicate edges and repeatedly delete
vertices of degree at most one to obtain the simple core H. This leaves every root outside
|q − 1| ≤ 1 unchanged, since the only discarded factors are q and q − 1. The corank of H is at
most k. We use natural logarithms and write L = log k throughout asymptotic statements.
Brown proved the bound ρ(G) ≤ k for k ≥ 1 [1]. Brown, Hickman, Sokal and Wagner [2]
proved Rk+1 ∼ k/L and a matching asymptotic upper bound for generalized theta graphs with
k + 1 paths. They asked for this asymptotic over all graphs of corank k in Conjecture 6.4.
Their stronger Conjecture 6.3 proposes the exact comparison with Rk+1 , subject to a small
exceptional case. We give an eventual exact result. We leave the finite range in that stronger
question untreated.
Theorem 1. For all sufficiently large k,
max
corank(G)=k

ρ(G) = Rk+1 ∼ k/L.

Equality holds precisely when H = K2,k+1 up to isomorphism. Among the remaining graphs the
maximum is attained precisely when H is K2,k with one edge added in the part of size k. The
two maxima differ by (1 + o(1))/L.
For a nonadjacent pair in H its codegree is the number of common neighbours. Let c be
the largest such codegree, or zero if there is no pair. Since K2,c has corank c − 1 for c ≥ 1, the
integer D = k + 1 − c is nonnegative.
Theorem 2. As k → ∞, one has ρ(G) ∼ k/L if and only if c ∼ k. In this regime, when D > 0,
Rk+1 − ρ(G) = (1 + o(1))D/L.
For D ≤ k/L2 one has the finer estimate ρ(G) = Rc + O(D/k).
Theorem 3. Suppose D3 L = o(k). For all sufficiently large k along such a sequence,
the

maximizers at fixed k, D have precisely the following cores. Take K2,c , write D = a2 + b with
0 ≤ b < a, and add a clique of size a inside the large part. Join one further vertex in that part
to b clique vertices. For b = 1 the last edge may instead be disjoint from the clique.
1


D=0

D=1

D=4

Extremal cores at three deficits. Six common neighbours are shown.

Sokal [3, Theorem 6.3] treats exceptional vertices forming a clique, which forces distinct
colours. Here the exceptional vertices may induce any graph. The key is to compare the
extensions of different assignments of colours to these vertices. Even for a fixed k, a cycle
can have arbitrary length. A bound on the error per vertex would therefore be insufficient.
Section 2 bounds the cost of changing one forbidden colour. Section 3 gives a short proof of the
conjectured asymptotic. We then derive a formula for individual graphs, locate the leading pair
of roots, and distinguish nearby extremizers by two further coefficients.

2

Changing a forbidden colour

Consider a simple graph J of maximum degree at most ∆. At vertex u forbid a subset Au
of h named colours. Let Z(A) count the resulting proper colourings, first for integers q ≥ h.
It is a polynomial by inclusion and exclusion over the edges. Write au = |Au |, Q = |q| and
du = degJ (u).
Lemma 4. If Q ≥ 64(∆ + h + 1) then Z(A) ̸= 0. For an insertion or deletion of one forbidden
colour at u taking A to A′ ,
log

Z(A′ )
q − a′u
= log
+ O(du /Q2 ).
Z(A)
q − au

Both logarithms vanish at infinity. The constant is absolute.
Proof. For a vertex set T , let τ (T ) be the sum of (−1)|F | over connected spanning edge sets
of J[T ], with singleton value one. Its absolute value is at most the number of spanning trees.
Indeed, order the edges and toggle the first edge whose ends are connected by strictly earlier
selected edges. The choice is invariant under the toggle, which preserves connectivity. Every
survivor is a tree. Grouping by the component of u gives
Z(A) =

X


τ (T ) q −

T ∋u

[


Av

ZJ\T (A).

(1)

v∈T

All restrictions of A to subgraphs are implicit.
We prove simultaneously for every induced subgraph and every vertex u of it that the
modulus of its ratio to the graph with u deleted is at least Q/2. The empty graph has
polynomial 1. In (1) divide by ZJ\u (A). For |T | = j + 1 the inductive bound on successive
deletions is (2/Q)j . For j ≥ 1, the number of trees in the sum at that size is at most 4j du ∆j−1 .
Root at u, order children by vertex labels and encode the shape by its 2j contour steps. The
first edge has at most du choices and each later edge at most ∆. Thus for du > 0 the sum of
the absolute multipliers of the colour factors over j ≥ 1 is at most
Bu =

8du /Q
1
≤ .
1 − 8∆/Q
7

Take Bu = 0 for an isolate. The ratio is q − au + E with |E| ≤ (Q + h)Bu . This proves the
claim and nonvanishing.

2


In the same division the denominator is unchanged by the list edit. The new remainder
E ′ satisfies |E ′ − E| ≤ Bu , since every union size changes by at most one. Dividing the two
ratios and then removing (q − a′u )/(q − au ) leaves 1 + O(Bu /Q), by the lower bound just proved.
More explicitly the distance from 1 is at most 2Bu (1 + (Q + h)/(Q − h))/Q < 1/2. Taking the
series logarithm gives error at most 100du /Q2 , since Bu ≤ (64/7)du /Q and h/Q ≤ 1/64.

3

The upper bound at fixed corank

Write w = q − 1. Choose the set X of vertices of H with degree greater than ∆ = k/L10 and
put h = |X|, J = H \ X. All the following estimates are uniform as k → ∞. Since H has
minimum degree at least two when nonempty,
X

(degH (v) − 2) ≤ 2k,

h = O(L10 ),

v∈H

X

degH (v) ≤ 2k + 2h.

v∈X

We call the vertices of X pins. A partition π of X is allowed if its blocks are independent. Put
dπ = h − |π| and define
Sπ =

XX

(|NH (v) ∩ B| − 1)+ ,

y+ = max(y, 0).

v∈J B∈π

Each block is assigned its own colour, forbidden at every vertex of J adjacent to the block. The
number of extensions is Zπ , a polynomial independent of the chosen names. Denote the discrete
Q
partition by 0 and let (q)i = i−1
j=0 (q − j). Grouping colourings by partition for all sufficiently
large integers q proves the identity
F =

X
PH (q)
=
Wπ ,
(q)h Z0
π

Wπ =

(q)h−dπ Zπ
,
(q)h Z0

W0 = 1.

(2)

Lemma 5. For each fixed M > 0 the denominator in (2) is nonzero for |w| ≥ k/(M L) and
large k. There


Wπ = w−dπ exp Sπ /w + OM (L−8 ) ,
Sπ ≤ k + h.
(3)
The number of terms of rank d is at most h2d for d ≥ 1.
Proof. Use Lemma 4. Changing from the discrete lists to the new lists takes at most 2(2k + 2h)
single edits. The total drop in their sizes is Sπ . Each logarithmic main term is (au − a′u )/w +
O((h + 1)/|w|2 ) by integrating the reciprocal between consecutive list sizes. The total error is
O((k + h)(∆ + h + 1)/|w|2 ), and replacing the falling factorial ratio by w−dπ costs O(h2 /|w|) in
the exponent. Both errors have the stated bound.
Keep only edges from X to J and discard untouched vertices of J. With e edges and t
touched vertices we have Sπ ≤ e − t ≤ k + h by monotonicity of corank under taking subgraphs.
This monotonicity follows by adding missing vertices as isolates and then adding edges. Finally
a partition of rank d is encoded by d pairs joining each block into a tree, listed in any fixed
canonical order.
Proof of Conjecture 6.4. For fixed ε > 0 and |w| ≥ (1 + ε)k/L, the total absolute contribution
apart from W0 is bounded by
exp((k + h)/|w| + O(L−8 ))

X

(h2 /|w|)d ≤ k 1/(1+ε)−1+o(1) = o(1).

d≥1

Thus F cannot vanish there. The lower bound follows from K2,k+1 by [2, Corollary 5.2], or
independently by Lemma 7 below. This proves ρk ∼ k/L for the extremal radius ρk .

3


An explicit finite test. The constants above give an integer certificate that can also be used
without asymptotic notation. Here the cutoff ∆ is free. Take integers ∆ ≥ 3, p, M ≥ 0, n > M ,
r > 0 with
r ≥ max{64(∆ + p + 1) + 1, 2p2 },

2k ≤ p(∆ − 2),

2p2 nn < r(n − M )n .

(k + p + 2p(p + 1))r + 2048(k + p)(∆ + p + 1) ≤ M r2 ,

Then ρ(G) < r. Indeed h ≤ p for the pins of degree above ∆. For |w| ≥ r Lemma 4 bounds the
error per edit by 400∆/r2 . The main term differs from (au − a′u )/w by at most 2(p + 1)/r2 ,
since every point of the integration segment for the reciprocal lies within p + 1 of w. There
are at most 4(k + p) edits. The factorial correction costs at most 2p(p + 1)/r by the logarithm
series. Thus |Wπ | ≤ r−dπ eM . Since eM ≤ (n/(n − M ))n , the total outside the discrete term
is at most 2p2 eM /r < 1. For instance k = 10100 , ∆ = 1088 , p = 3 · 1012 , r = k/160, M = 161,
n = 4096 satisfy the test. The large example is included to make the integer side of the uniform
estimate reproducible.

4

The radius of an individual graph

For an independent set A of the core with |A| ≥ 2 put
s(A) =

X

(|NH (v) ∩ A| − 1)+ ,

m = max

v∈H

A

s(A)
,
|A| − 1

with empty maximum zero. A single block contributes one unit of saving for each incident
edge after the first at each neighbour. The cost of giving that block one colour is |A| − 1
identifications. The incidence subgraph as in Lemma 5 gives
s(A) ≤ k + |A| − 1,

c ≤ m ≤ max(c, k/2 + 1),

Sπ ≤ mdπ .

(4)

Indeed, for s(A) there is at least one component including isolates, and summing over the blocks
gives the last bound.
Theorem 6. Uniformly over graphs of corank k,
ρ(G) = m/L + o(k/L).

(5)

More precisely set z = k/(Lw) and


Uk (x) = max xSπ /k − dπ .
π

Along any subsequence on which Uk converges locally uniformly to U , the measures
1 X
δ
L P (q)=0 k/(L(q−1))
G

−→


1 X ′
U+ (ξ) − U−′ (ξ) δξ ⊗ dy
2π ξ

(6)

q̸=1

converge against continuous functions of compact support on C, counting multiplicities. Here
z = x + iy, and ξ ranges over the corners of the locally piecewise linear function U . Every
sequence has such a subsequence.
Proof. On |x| ≤ M the maximum needs only dπ ≤ 2M + 1 for large k, by (3) and the discrete
term. For each rank only the largest saving matters for x ≥ 0, and Uk = 0 on x ≤ 0. The slopes
are bounded by 1 + h/k. These observations give subsequential compactness and local piecewise
linearity of every limit.

4


Regard F in (2) as a holomorphic function of z on each fixed disk for sufficiently large k,
with F (0) = 1 by removal. Set uk = L−1 log |F |. The first bound below is uniform on compact
sets.
uk (z) ≤ Uk (x) + o(1),
uk (x) = Uk (x) + o(1) for each fixed real x > 0.
(7)
Indeed, on |z| ≤ M the terms with d > 2M + 2 have total modulus at most
k M +o(1)

X

(M Lh2 /k)d = o(1).

d>2M +2

For bounded d, the factors (Lz)d and the counts h2d cost at most k o(1) . At a fixed positive real
z every weight is eventually positive, since the list polynomials are monic and nonzero from the
corresponding q to positive infinity. Retaining a maximizing term gives the reverse inequality.
We give details that justify taking the Laplacian in this argument. On a disk containing
any fixed compact set in its interior, choose ηk → 0 so vk = U (Re z) + ηk − uk (z) ≥ 0. In each
open vertical strip of linearity, vk is superharmonic. By (7) it tends to zero at a positive real
point of that strip, using that the first strip contains (0, 1). The area mean inequality gives
convergence to zero in integral on every closed disk in the strip centred there. This propagates
to any compact subset of the strip. In detail, follow a polygonal path by steps shorter than r/4,
with the disks of radius 2r inside the strip. From vanishing integral on a disk of radius r find a
point within r/4 of the next centre where vk = o(1), then apply the inequality with radius 3r/2.
Start with an ambient disk large enough for these paths and the compact set being treated.
For a bounded segment of a boundary line, use O(1/r) centres on a parallel segment at
distance 2r, spaced at most r apart. For fixed small r, choose points within r/4 of those
centres with vk = o(1) by the strip result. Disks of radius 5r there cover the r neighbourhood
of the segment, including its ends. Their averages of vk are at most o(1) + O(r), by the
submean inequality for uk and the Lipschitz bound for U . The limsup of the integral on this
neighbourhood is O(r2 ). There are only finitely many relevant lines. Letting r decrease proves
uk → U (Re z) locally in L1 .
The distributional Laplacian of log |F | is 2π times its zero measure, by local factorization
and ∆ log |z| = 2πδ0 . On compact sets the denominators are nonzero and the discarded roots
at q = 0 eventually lie outside. Integrating the piecewise linear limit by parts now gives (6) for
smooth tests. Positivity and smooth majorants of compact sets extend it to continuous tests.
Finally pass to a subsequence with m/k → α and Uk → U . If α|z| < 1 on a compact
disk centred at zero, (4) and (3) give F = 1 + o(1) there by a geometric sum with ratio
h2 M Lk mM/k /k, where M is its radius. This proves the upper bound in (5) and handles α = 0.
If α > 0, a maximizing A has bounded size by (4). Every vertex in A has degree at least m,
since removing it costs at most its degree and the remaining saving is at most m(|A| − 2), also
for a singleton. Thus A ⊆ X. Giving A one colour and leaving the other pins separate yields
Sπ ≥ s(A) − h|A|. Consequently U is zero up to 1/α and is at least αx − 1 beyond it. The
corner at 1/α forces zeros in every neighbourhood by (6). This proves the lower bound. The
subsequence argument proves uniformity.
For example, take three independent pins and for each pair add n vertices adjacent just to
that pair. Here k = 3n − 2, c = n for large n, and the three pins together give m = 3n/2. The
limiting profile is max(0, x − 2), since the rank one line x/3 − 1 never wins. Thus pair codegrees
alone miss a factor 3/2 in the leading radius. For K2,k+1 the profile is max(0, x − 1). The first
assertion of Theorem 2 follows at once from (4) and (5).
How many roots can be large? For 0 < a < 1 let NG (a) count the roots with |w| ≥ ak/L,
with multiplicity. For j ≥ 1 let ρ[j] (G) be the jth largest |w|, padded with zeros if necessary.
Then
√
NG (a)
a−2 − 1
Lρ[j] (G)
1
≤
+ o(1),
≤p
+ o(1) if j/L → β ∈ [0, ∞). (8)
L
π
k
1 + π2β 2
5


In each bound the left side tends to the stated constant precisely for sequences with c ∼ k.
Indeed, along a subsequence as in Theorem 6, the disk |z| ≤ 1/a has boundary of limit
measure zero because each vertical line meets its circle in at most two points. The limit of
NG (a)/L is therefore
q
1X ′
U+ (ξ) − U−′ (ξ) (a−2 − ξ 2 )+ .
π ξ
All jumps are nonnegative, occur at ξ ≥ 1 and sum to at most one. When c ∼ k, the pair
term forces U (x) = (x − 1)+ by the slope bound, so the first inequality is attained in the limit.
Conversely if c/k stays below 1 by a fixed amount, so does m/k by (4). All jumps then occur
a fixed distance to the right of 1, by Sπ ≤ mdπ . This gives a strict loss. For β > 0 the right
side of the counting bound decreases continuously through β at a = (1 + π 2 β 2 )−1/2 . Taking
thresholds on both sides proves the rank bound and attainment. The strict loss persists on
a neighbourhood of this threshold along any subsequence with a fixed codegree loss, giving
necessity. For β = 0 use Theorem 2 for the first root and the positive limiting count divided by
L at each a < 1 when c ∼ k.

5

The outermost roots of the model

We need more precision than a first order estimate for Rc . Conditioning on equality of the
colours at the two terminals gives
PK2,c (q) = q{wc + w(w − 1)c }.
Thus for large |w| the relevant equation, in the variable t = c/w, is
t
exp(fc (t)) = 0,
fc (t) = −c log(1 − t/c).
(9)
c
Use the series at zero in fc . Allow real c tending to infinity, put ℓ = log c, and in the right half
plane set gc (t) = fc (t) + log t − ℓ, using the principal logarithm.
1+

Lemma 7. For |y| ≤ 2ℓ the equation gc (t) = iy has a unique solution Tc (y) in |t − (ℓ + iy)| ≤
3 log ℓ for large c. The two solutions of (9) of smallest modulus are Tc (±π). Their modulus is
ℓ − log ℓ + o(1). For integer c, Rc = c/|Tc (π)|. This last expression, as a function of real c, has
derivative (1 + o(1))/ℓ.
Proof. On the indicated disk fc (t) = t + O(ℓ2 /c) and | log t| ≤ log ℓ + O(1). Rouché’s theorem
applied to t − (ℓ + iy) proves the first assertion. In the region Re t ≥ ℓ/2, |t| ≤ 4ℓ we have
gc′ (t) = 1 + O(1/ℓ),

gc′′ (t) = O(1/ℓ2 ).

Thus Tc′ (y) = i/gc′ (Tc (y)) and Tc′′ (y) = O(1/ℓ2 ). The even function |Tc (y)|2 has second derivative
2+O(1/ℓ). In particular its value at any odd multiple of π other than ±π exceeds its value at π by
at least a positive constant on the stated interval. Substitution gives Tc (π) = ℓ − log ℓ + iπ + o(1).
Every root with |t| ≤ 3ℓ/2 satisfies Re t = ℓ − log |t| + O(ℓ2 /c) ≥ ℓ/2. Hence gc (t) = iy for an
odd multiple y of π with |y| ≤ 2ℓ, and rearranging this identity puts t in the indicated disk. This
proves the assertion about the smallest moduli and hence about Rc . Finally ∂c fc (t) = O(ℓ2 /c2 )
at fixed t in this region, by its series. Implicit differentiation gives ∂c Tc (π) = O(1/c), proving
the derivative estimate.
We next quantify how analytic errors affect this comparison.
Lemma 8. Suppose B is holomorphic on |t| ≤ 3ℓ/2, satisfies B(t̄) = B(t), and throughout this
disk


B(t) − 1 + (t/c)efc (t) ≤ δ 1 + |(t/c)efc (t) | ,
0 < δ = o(1/ℓ).
Then the zeros of B of smallest modulus consist of a simple conjugate pair within O(δ) of
Tc (±π). In particular the associated maximum c/|t| changes by O(cδ/ℓ2 ).
6


Proof. At any zero with |t| ≤ 3ℓ/2, the exponential term including t/c is −1 + O(δ). The real
part estimate of Lemma 7 still applies with an additional O(δ). Hence gc (t) = iy + O(δ) for
one of the same odd multiples. Integrating gc′ = 1 + O(1/ℓ) on the straight segment to Tc (y)
yields |t − Tc (y)| = O(δ). The separation in modulus from the next candidate is at least a
constant times 1/ℓ, by the squared modulus estimate. On the circles of radius 20δ about Tc (±π)
the unperturbed function has modulus (20 + o(1))δ by Taylor expansion and its linear term
dominates the remainder. The error is at most (2 + o(1))δ. Rouché gives one simple zero in
each circle. The same Taylor expansion at any nearby zero gives distance at most (2 + o(1))δ,
so no other zero can compete.

6

Resolving the loss of a common neighbour

Assume c ∼ k and fix a nonadjacent pair u, v with c common neighbours. Both are pins. For
any two different pairs of pins the sum of their codegrees in J is at most k + h. Indeed, join
each pair into one class, taking the transitive closure even if a class is not independent. In each
row the number of these two pairs present is at most the saving, since two distinct edges form a
forest. The incidence argument of Lemma 5 applies. Thus the chosen pair is unique for large k,
and every other pair of pins has codegree o(k) in J.
On |t| ≤ 3ℓ/2 the weight of the partition identifying just u, v is (t/c) exp(fc (t) + O(L−8 )) by
(3), since at most h common neighbours were omitted and fc (t) = t + O(L2 /k). All other rank
one terms sum in absolute value to k −1+o(1) or less. The sum for ranks at least two is at most
k 3/2+o(1)

X

(2h2 ℓ/c)d = k −1/2+o(1) .

d≥2

Applying Lemma 8 to (2) therefore gives
ρ(G) = Rc + O(k/L10 ).

(10)

For D ≤ k/L2 we can instead use just u, v as pins. Let C denote their common neighbours
and A, B the vertices adjacent only to u, respectively only to v, among the two pins. Write
J ′ = H \ {u, v} and b0 = |A| + |B|. The degree excess identity gives
X

(degH (x) − 2) + b0 ≤ 2D,

x∈J ′

X

degJ ′ (x) ≤ 2D.

(11)

x∈A∪B∪C

For the first inequality subtract 2c + b0 − 4 from at most 2k − 2. For the second, each vertex
of A ∪ B contributes its excess plus one and each vertex of C contributes only its excess. In
particular the maximum degree of J ′ is at most 2D + 2.
Let Z= and Z̸= be the extension polynomials for the same and distinct terminal colours.
Take the first colour at u in both. In passing from distinct to equal, delete a forbidden colour
at each vertex of C and exchange colours on B by two edits per vertex. By Lemma 4 and (11),
for |w| ≥ 400(D + 1),
w
log(Z= /Z̸= ) = c log
+ E(w),
|E(w)| ≤ KD/|w|2
(12)
w−1
for an absolute K, with the logarithm defined at infinity. In this region PH = q(Z= + wZ̸= ).
Since c/(2ℓ) > 400(D + 1) eventually, on |t| ≤ 2ℓ the exact root equation becomes
1 + (t/c) exp(fc (t) + E(c/t)) = 0
with a removable value at zero. For D > 0 Lemma 8 now gives ρ(G) = Rc + O(D/k), since
δ = O(DL2 /k 2 ) suffices. If D = 0, the copy of K2,c uses the entire corank. Any additions
preserving the corank consist of trees attached at most once to it and separate forests, which
disappear from the core.
By Lemma 7, Rk+1 − Rc ∼ D/L whenever 0 < D = o(k). For D > k/L2 in this range the
error in (10) is o(D/L), and for smaller D we have the finer bound just proved. This completes
the proof of Theorem 2.
7


7

Edges among common neighbours

We determine the winners at each fixed deficit in the range of Theorem 3. With the notation of
Section 6 let eC count edges inside C and eAB count edges between A and B.
Lemma 9. For D ≥ 1 and |w| ≥ 800(D + 1) the error in (12) satisfies
E(w) = (eC − eAB )/w2 + O(D2 /|w|3 ).
Its displayed coefficient is at most D, with equality precisely when H is K2,c with D edges added
inside C. If these edges form a graph JC with T triangles, then
E(w) = D/w2 + (2D + 2T )/w3 + O(D3 /|w|4 ).
Proof. Divide the list polynomial by x (q − ax ). In inclusion and exclusion a connected
component on s vertices has order q 1−s and leading coefficient independent of the lists, apart
from the sign of the chosen edge set. For one edge xy its unsigned factor is
Q

q − |Ax ∪ Ay |
= q −1 + |Ax ∩ Ay |q −2 + O(q −3 ).
(q − ax )(q − ay )
Hence in the logarithm through order two the only part depending on the lists is − xy |Ax ∩
Ay |/q 2 . Products of two first order coefficients are independent of them. The removed singleton
factors give exactly the main term in (12). Going from distinct to equal colours decreases the
intersection by one for edges inside C, increases it by one for edges from A to B, and leaves it
unchanged otherwise. This gives the first coefficient also in powers of 1/w.
The eC edges already cost that much corank beyond c−1. If eC = D, the resulting connected
subgraph uses the entire corank, so it is the core. In this case Z= /Z̸= = PJC (w)/PJC (w − 1),
including
isolates in JC . The first two coefficients below the leading one of PJC are −D and
D
2 − T by inclusion and exclusion. Thus
P

log(PJC (w)/wc ) = −D/w − (D/2 + T )/w2 + OJC (|w|−3 ).
Subtract the series at w − 1 to get the claimed cubic coefficient. Terms from order three onwards
in the last display affect only order four onwards in the difference.
These coefficient calculations were for fixed graphs. To make both remainders uniform,
apply Cauchy’s estimate to E(1/s)/s2 on |s| = 1/(400(D + 1)). Its modulus is bounded by KD
from (12). On the disk of half that radius, summing the geometric tails after one or two terms
gives exactly the two asserted error bounds.
Lemma 10. At fixed k, D with D3 L = o(k) a strictly larger value of eC − eAB gives a strictly
larger radius for sufficiently large k. Among graphs with value D, a strictly larger T gives a
strictly larger radius.
Proof. Interpolate linearly between errors E0 , E1 , writing Es = (1 − s)E0 + sE1 for 0 ≤ s ≤ 1.
For each s use the simple root near Tc (π) from Lemma 8, denoted by ts . The branch is
continuous by uniqueness and differentiable by simplicity. Its equation is gc (ts ) + Es (c/ts ) = iπ,
since the left side is within o(1) of iπ and is an odd multiple of iπ. Differentiating yields
c
ts
(E1 − E0 )(c/ts )
d c
=
Re
2
′
ds |ts |
|ts |
|ts | gc (ts ) + ∂t Es (c/t)|t=ts

!

.

(13)

The denominator is 1 + o(1) by Lemma 7 and the Cauchy derivative estimate on a circle of
radius ℓ/4 about ts , using (12). Also ts /ℓ → 1 uniformly.
Order the candidates by the coefficient under comparison. In the first case the error difference
at w = c/ts is Jw−2 (1 + o(1)) with a positive integer J, because D2 /|w| = o(1). In the second
it is Jw−3 (1 + o(1)) with J ≥ 2 because D3 /|w| = o(1). Thus the real part in (13) is strictly
positive in both cases. Integrating gives respective gains (1 + o(1))J/c and (1 + o(1))JL/c2 .
The endpoint roots give the respective radii by Lemma 8.
8


We include the elementary triangle argument, a special case of the Kruskal and Katona
bound, to keep track of ties.
Lemma 11. For D = a2 + b, 0 ≤ b < a, the most triangles in a simple graph with D edges is
a
b
3 + 2 . Up to isolates its equality cases are the added graphs described in Theorem 3.


Proof. The displayed constructions attain the count. Induct on D, the cases D ≤ 2 being
immediate. Discard isolates. If the graph is a clique the assertion holds. Otherwise a ≥ 3
and the order n is at least a + 1. The minimum degree d is at most a − 1 by the degree sum.
Removing a vertex of degree d costs at most d2 triangles. Subtract the inductive bound for
D − d and this cost from the proposed bound. The remainder is
(

d(b − d),
(d − b)(a − 1 − d),

d ≤ b,
d > b.

In the second line D − d = a−1
+ (a − 1 + b − d). Equality requires the deleted neighbourhood
2
to be a clique. For d = b, induction leaves a clique of order a and isolates, giving the stated
options. Otherwise d = a − 1, so n(a − 1) ≤ a(a − 1) + 2b gives n ≤ a + 2. For n = a + 1
the vertex with its neighbours forms a clique of size a and the last vertex has degree b. For
n = a + 2 the graph is regular of degree a − 1. Every vertex could have been deleted, so every
neighbourhood is a clique. The graph is a union of cliques of size a, impossible since a does not
divide a + 2.


Proof of Theorem 3. The case D = 0 was proved
√ in Section 6. Otherwise all the proposed
constructions are feasible since c ∼ k and a = O( D + 1). Their terminal pair is maximal since
every other pair involves a vertex of degree at most D + 2. Lemmas 9 and 10 first force all D
edges into C, then force the largest triangle count. Apply Lemma 11. When b = 1 the two
possibilities give the same PJC , since either placement of the extra edge multiplies the count for
the clique with its isolates by (q − 1)/q.
Proof of Theorem 1. The proposed second graph has D = 1 and radius Rk+1 − (1 + o(1))/L
by Theorem 2. If graphs with D ≥ 2 reached that radius for arbitrarily large k, their radii
would be asymptotic to k/L by the upper bound. Then Theorem 2 would force a loss of at least
(2 − o(1))/L, a contradiction. Theorems 3 and 2 settle D = 0, 1 and the claimed gap. In fact the
second maximum is Rk + (1 + o(1))/k by (13) with E0 = 0 and E1 from one added edge.

8

Finite checks and the asymptotic qualification

The comparisons above need no numerical root finder or finite search. The following examples
illustrate the size and even the sign of the differences at moderate corank. Each row gives the
strict interval (j, j + 1) for 105 ρ(G) when the indicated graph is added to the large part of K2,c .
A forest with the stated number of edges may have any shape.
k

c

Added graph

16
16
15
16
16
16

17
16
16
15
14
14

Empty
One edge
Empty
Forest with two edges
Triangle
Forest with three edges

j
611995
585962
583980
559794
531105
533557

In particular the triangle loses to the forest in the last two rows. The asymptotic restriction in
Lemma 10 matters.
9


Here is a short specification for reproducing the table. Take p(w) = PJC (w) + wPJC (w − 1).
The roots of PJC are c zeros with one zero replaced by 1 per forest edge, or with two replaced
by 1, 2 for the triangle. For s = j, j + 1 form f (X) = 105 deg p p(sX/105 ). For degree n > 0 with
constant and leading coefficients a, b, put
g(X) = (bf (X) − aX n f (1/X))/X.
Reject |a| = |b|. Stop at nonzero constants with count zero. If g has r roots inside the unit
disk, return 1 + r when |b| > |a| and n − 1 − r otherwise. Common integer factors can be
removed. Indeed, successful recursion excludes boundary zeros upwards because a boundary
zero of the real polynomial f would be one of g. Rouché on the numerator now compares with
f or its reversal. The reversed polynomial has n minus the interior count of f inside, also when
f vanishes at zero. In every row the two calls leave respectively two and zero roots outside. The
other factor q is harmless.
The accompanying Python code also compares two list polynomial computations on all
16384 choices of a graph on four labelled free vertices and their incidences to two terminals.
It checks the quadratic coefficient in Lemma 9 and the cubic one when all four vertices are
common neighbours. The Lean files check the integer recursion for the six intervals, the finite
test parameters, the incidence and geometric sum inequalities and arithmetic in the triangle
argument. The graph interpretations, complex analysis including the disk counting rule, and
asymptotic theorems are proved here on paper.

References
[1] J. I. Brown. Chromatic polynomials and order ideals of monomials. Discrete Mathematics
189 (1998), 43 to 68.
[2] J. I. Brown, C. A. Hickman, A. D. Sokal and D. G. Wagner. On the chromatic roots of
generalized theta graphs. Journal of Combinatorial Theory, Series B 83 (2001), 272 to 297.
Preprint of 2000, Section 5 and Conjectures 6.3 and 6.4 on page 23.
[3] A. D. Sokal. Bounds on the complex zeros of (di)chromatic polynomials and Potts model
partition functions. Combinatorics, Probability and Computing 10 (2001), 41 to 77. Theorem
6.3 in the preprint of December 2000.

10

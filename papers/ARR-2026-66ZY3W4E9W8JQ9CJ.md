# The maximum cover and return time of regular graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-66ZY3W4E9W8JQ9CJ/](https://airr.science/papers/ARR-2026-66ZY3W4E9W8JQ9CJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-66ZY3W4E9W8JQ9CJ/ARR-2026-66ZY3W4E9W8JQ9CJ-v1.pdf](https://airr.science/papers/ARR-2026-66ZY3W4E9W8JQ9CJ/ARR-2026-66ZY3W4E9W8JQ9CJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-66ZY3W4E9W8JQ9CJ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave209
- **AIRR-RATING-1.4 Screening:** 8.25/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202666zy3w4e9w8jq9cj.v1](https://n2t.net/ark:/77985/a1arr202666zy3w4e9w8jq9cj.v1)

## How to Cite

> Lluis Eriksson (2026). The maximum cover and return time of regular graphs. AIRR.SCIENCE, ARR-2026-66ZY3W4E9W8JQ9CJ (v1). https://airr.science/papers/ARR-2026-66ZY3W4E9W8JQ9CJ/

```bibtex
@article{arr_2026_66zy3w4e9w8jq9cj,
  author  = {Lluis Eriksson},
  title   = {{The maximum cover and return time of regular graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-66ZY3W4E9W8JQ9CJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-66ZY3W4E9W8JQ9CJ/},
}
```

## Abstract

Aldous and Fill conjectured that the largest expected time for a random walk on a regular graph to visit every vertex and return to its start is asymptotic to 3n^2/2. We prove this at even orders. At odd orders the sharp leading term is n^2. We also determine the leading constant at each fixed degree and give an additive estimate uniform in growing degree. In the dense range the answer can jump on adding two vertices. The proof uses local times to show that one crossing covers the interior of a region whose resistance metric approaches an interval. An Euler circuit determines how many crossings to charge. Repeating a region in series converts a spectral gap theorem into the required local resistance bound.

## Full Text

AIRR.SCIENCE · ARR-2026-66ZY3W4E9W8JQ9CJ v1 [Mathematics] 19 Dec 2026

The maximum cover and return time
of regular graphs
Lluis Eriksson
Abstract
Aldous and Fill conjectured that the largest expected time for a random walk on
a regular graph to visit every vertex and return to its start is asymptotic to 3n2 /2.
We prove this at even orders. At odd orders the sharp leading term is n2 . We also
determine the leading constant at each fixed degree and give an additive estimate
uniform in growing degree. In the dense range the answer can jump on adding two
vertices. The proof uses local times to show that one crossing covers the interior of a
region whose resistance metric approaches an interval. An Euler circuit determines how
many crossings to charge. Repeating a region in series converts a spectral gap theorem
into the required local resistance bound.

1 The conjecture
Let G be a finite connected simple graph on n vertices. For simple random walk (Xj )j≥0
started at x, put
C + = min{j ≥ C : Xj = x}.

C = min{j : {X0 , . . . , Xj } = V (G)},

Write M (n, d) for the maximum of Ex C + over all d regular graphs of order n and all their
vertices x. We use admissible pairs, so 2 ≤ d < n and nd is even. Put M (n) = maxd M (n, d).
Theorem 1. As n tends to infinity,
M (n) =

⎧
⎨(3/2 + o(1))n2

n even,

⎩(1 + o(1))n2

n odd.

If Ex C + /M (n) → 1, the degree eventually equals three at even orders and four at odd
orders.
This answers the third assertion of Open Problem 6.14 of Aldous and Fill [3, p. 217].
The chapter dates from 1994. The predicted constant 3/2 comes from the cubic necklace.
The parity condition is necessary. The two questions there concerning C without return
remain separate.

2 The answer by degree
For d ≥ 3 define
cd =

⎧
⎨d − 1

d odd,

⎩2(d − 2)

d even.

Theorem 2. For every fixed d ≥ 3,
M (n, d)
d
= .
2
n→∞
n
cd
lim

In degree two, M (n, 2) = (2n2 − n)/3.
1


Lluis Eriksson

Cover and return on regular graphs

For the uniform estimate set k = ⌊n/(d + 1)⌋ and define

B(n, d) =

⎧
⎪
(k − 1)/2
⎪
⎪
⎨

d even,

⎪
⎪
⎪
⎩max{(k − 1)/2, k − 2}

d odd, n = k(d + 1).

k−1

d odd, n > k(d + 1),

Theorem 3. For an absolute constant A and all d ≥ 3,
0≤

q
M (n, d) d
log(2d)/d.
−
B(n,
d)
≤
A
n2
n

If n/d ≤ K, the upper error improves to OK (log(2d)/d).
For example, take odd d → ∞. At n = 3(d + 1) the ratio tends to 1/3, whereas at
n = 3(d + 1) + 2 it tends to 2/3. When d → ∞ and d = o(n) the ratio tends to one in
odd degree and one half in even degree. The estimate is additive and gives no equivalent
on a smaller scale when B = 0. The improved error for bounded n/d has optimal order as
∑
a uniform bound, since Kd+1 alone requires d dj=1 1/j steps in expectation to cover, by
coupon collection.
Deduction of Theorem 1. Along any sequence one can pass to constant degree or to
degrees tending to infinity. In the latter case the upper constants are at most one, and at
most one half for even degrees. At odd orders every degree is even. For fixed degrees the
largest constants in the two order classes are attained strictly at three and four respectively.
The constructions in Section 11 supply both degrees throughout the corresponding tails.
This also proves the necessity statement.
Why the exceptional case occurs. At large degree the walk can be routed through at
most about k small sets in the resistance metric. If there are exactly k sets of size d + 1 and
d is odd, all have even size. The graph on these sets is then Eulerian. A single tour suffices,
saving half of the usual tree bound. Using fewer sets can avoid this restriction.

3 From hitting to covering
The bound of Feige [6], recorded as Theorem 6.15 in [3], gives M (n) ≤ 13n2 /6. The recent
work of Zhu [8] and Huang, Liao and Tang [7] addresses hitting or commute times. In
particular [7] gives exact maxima for commute time beyond small orders and exhibits the
same parity split. Those maxima give lower bounds here. An upper bound for visiting one
prescribed vertex and returning does not by itself control the time to visit all the vertices.
Give each edge resistance one. Write R for effective resistance, L for the graph Laplacian
and w for the sum of degrees. Let Tb denote first hitting time of b, allowing time zero. We
use standard network identities [3, Chapters 2 and 3]. In particular
Ea Tb + Eb Ta = wR(a, b).
Here R is a metric. The triangle inequality follows from the nonnegativity of the grounded
Green kernel in Section 5. A flow on a single edge gives R(a, b) ≤ 1 for neighbors. We
measure expected time in units of w and call the resulting quantity cost. For a closed

2


Lluis Eriksson

Cover and return on regular graphs

list starting at x, walk to each successive waypoint. The mean of the costs in the two
orientations is
∑
1
R(a, b).
(1)
2
successive a,b

We will insert extra trips which start and finish at the same waypoint. The strong Markov
property adds their expected costs, even if an insertion depends on the preceding segment.
Once the resulting list has covered the graph its completion bounds C + from above.
The main difficulty. Consider an Euler circuit at fixed even degree. Visiting all its
vertices in order can be expensive. After dividing resistance by n we obtain a limiting curve.
Around almost every point of positive length, all its passages follow the same interval up to
vanishing relative error. We replace them by one passage if their number is odd and two if it
is even. The latter case allows a stronger bound on resistance. A local time argument makes
the cost of any missed vertices negligible. The remaining parts of the curve may carry many
vertices but have small total length. We handle them by a separate covering estimate.
Relation to local time methods. Resistance nets and local times play a central role
in cover time estimates, including [5, 4]. We give the estimates needed below, including a
finite dimensional version of the first local time theorem of Ray and Knight on an interval.
This avoids any assumption that cover time is continuous under metric convergence. The
only extremal input is a theorem on algebraic connectivity stated in Section 6.

4 Local time estimates
Insert independent exponential holding times of mean one. The expected elapsed time to
complete a task defined by the jump chain is unchanged. For a vertex a of degree da let
ℓa (t) be the time spent there by time t divided by da . At inverse local time A > 0 at the
starting vertex the expected elapsed time is wA. Indeed the number of departures there is
Poisson with mean da A, independent of the successive excursions away. The mean duration
away per excursion is w/da − 1 by the mean recurrence formula.
For any finite stopping time T , any start, distinct a, b and u > v ≥ 0,
P{ℓa (T ) ≥ u2 , ℓb (T ) ≤ v 2 } ≤ exp − (u − v)2 /R(a, b) .
(

)

(2)

Start counting at first hitting a. Departures leading to b before returning occur at rate
1/R(a, b) in the local time at a, by Poisson thinning and the escape probability 1/(da R(a, b)).
On each such excursion the local time at b before returning to a is exponential of mean R(a, b)
by the reverse escape formula. These marks are independent by regeneration. Thus at inverse
local time u2 the accumulated marks have Laplace transform exp(−u2 s/(1 + sR(a, b))). Any
earlier time at b can only help. Apply the exponential bound with s = (u/v − 1)/R(a, b),
taking a limit at zero.
Propagation on nets. A net of radius r covers a set by closed resistance balls of radius r
about the net points. Suppose a finite set S admits nets in S of size at most K2j at radii
D2−j , j ≥ 0, with K ≥ 1 and D > 0. Join every point at level j ≥ 1 to a parent within the
preceding radius, eventually taking all points. Set
bj =

q

(

)

D21−j log(4K) + 2j + z ,
3

z ≥ 0.


Lluis Eriksson

Cover and return on regular graphs

p

p

If every point at level m has ℓ(T ) ≥ u, all points of S have ℓ(T ) ≥ u − j>m bj , except
on an event of probability at most e−z . Indeed this bounds the joint event of the premise
and failure. For positive final threshold use (2) on each link at the deterministic thresholds
obtained by successive subtraction. Sum K2j e−2j−z /(4K) over j > m. Repeated vertices
on a link need no estimate.
∑

Lemma 4. Under the net assumption above, if diamR S ≤ D, a trip from any point in S
covering S and returning has cost at most A0 D log(2K) for an absolute constant A0 . In
particular, if S is listed along a walk of length l edges and has resistance diameter D, the
√
cost is at most A1 Dl.
Proof. The case of a singleton is immediate. Take the start alone at level zero and z = log 2.
∑
At inverse local time (2 j>0 bj )2 = O(D log(2K)) every point has been visited with
probability at least half. Restart there on failure. The expectation bound follows by the
p
∑
geometric series and the inverse time formula, since j≥1 j2−j < ∞. The first actual
cover and return occurs no later than completion of this procedure. For a list of positive
diameter use K = 1 + l/D by partitioning its times into intervals of length D2−j . Use D ≤ l
√
and log(2 + 2t) = O( t) for t ≥ 1.

5 What one crossing covers
Consider a sequence of finite networks as above. Write H > 0 for a scale varying with the
network. A set S containing a, b has coordinates s : S → [0, 1] with s(a) = 1, s(b) = 0.
Suppose
sup |R(x, y)/H − |s(x) − s(y)|| → 0,
(3)
x,y∈S

and suppose that for 0 < t ≤ 1 it has a net of radius tH with at most K/t points for fixed
K.
Lemma 5. Start at a and stop on first hitting b. For each fixed δ > 0 the probability of
missing any vertex of S with s ≥ δ tends to zero. A trip from b covering the missed vertices
and returning to b can be inserted at expected cost o(H).
Proof. We first compute the limiting law of finitely many local times. Kill the walk at b. Its
expected local time kernel is
G(x, y) = 21 R(x, b) + R(y, b) − R(x, y) .
(

)

Indeed the kernel inverts L grounded at b, by first step conditioning. Its diagonal gives
resistance to b, and polarization gives the identity.
Choose a bounded number of points xi other than b whose coordinates converge to ti . For
∑
λi ≥ 0 write Λ = diag(λi ) and let f (x) be the expectation from x of exp(− i λi ℓxi (Tb )/H).
∑
The holding time formula gives Lf (x) = − i:xi =x λi f (x)/H off b, with f (b) = 1. Hence
f (a) = 1 − gΛ(I + QΛ)−1 1,

gi = G(a, xi )/H,

Qij = G(xi , xj )/H.

The limit is obtained by replacing gi by ti and Qij by min(ti , tj ). The inverse is continuous
√ √
there since the limiting Q is positive semidefinite and det(I + QΛ) = det(I + ΛQ Λ) ≥ 1.
4


Lluis Eriksson

Cover and return on regular graphs

Order the limits increasingly. By the determinant lemma the numerator over this
determinant is det(I + (Q − 1g)Λ) in the limit. The matrix inside is upper triangular with
unit diagonal. Thus the limit is the Laplace transform of
(

)

2
1
2 |W (ti )| i

for standard planar Brownian motion W from the origin, by Gaussian integration in the two
coordinates. This proves convergence in distribution, including repeated coordinates. Almost
surely minδ≤t≤1 |W (t)| > 0 for 0 < δ ≤ 1. Indeed from a nonzero point the probability
to hit a circle of radius r before exiting a concentric circle of radius M around zero is
log(M/|x|)/ log(M/r) by harmonicity. Send r to zero and then M to infinity, starting at
time δ.
Uniformity over the vertices. Fix η > 0. Choose u > 0 so that this Brownian minimum
√
divided by 2 exceeds 2u except with probability below η. Restrict nets to the set s ≥ δ,
recentering each meeting ball inside the set at twice the radius. Use Section 4 with D = 2H,
√
∑
the same K, and e−z < η. Choose m fixed so j>m bj < u H. The probability that
√
p
any point at level m has ℓ(Tb ) < 2u H has upper limit at most η. Otherwise extract
a subsequence of constant net cardinality with convergent coordinates and use the finite
dimensional result on the closed failure event with weak inequality. Propagation and then
η ↓ 0 prove the first assertion.
To repair, first cover {s < δ} from b and return. For fixed small δ its diameter is
eventually at most 2δH. Recentered nets as above and Lemma 4 bound this cost by
O(δH log(2K/δ)). On the failure event of the first assertion cover all of S from b and return,
at conditional cost O(H log(2K)) by the strong Markov property. The expected cost of
simply waiting to cover the missing points and return is no larger. Let δ decrease to zero.

6 A resistance bound from a spectral theorem
We use Theorem 1.1 of Zhu [8], also Corollary 1.4 of [1] and Corollary 1.2 of [2]. For fixed
d ≥ 3 the second smallest Laplacian eigenvalue of any connected simple graph of order N
and minimum degree at least d is at least
(d − 1 − o(1))π 2 /N 2 .
For regular graphs of even degree d the coefficient improves to 2(d − 2) − o(1). We need the
latter bound even for a portion of a graph whose two ends have been wired.
Lemma 6. Let m vertices induce a simple graph with additional edges to two poles, allowing
repeated edges to poles. Each of the m vertices has total degree d. The network is connected,
with no direct edge between poles. Edges have unit resistance. Let p, q count the edges to
the respective poles. Then the resistance R∗ between poles satisfies
R∗ ≤ (m + d + 1 + p + q)/c,
where c = d − 1 in general and c = 2(d − 2) if d, p, q are all even.
Proof. Retain the pole edges as free incidences. Take r copies of the interior in series,
reversing every second copy. Replace the poles at each joint by a connected graph on which
5


Lluis Eriksson

Cover and return on regular graphs

test functions will be constant. An internal joint has 2p or 2q incident edges and an outer
joint has p or q. For s incidents in the minimum degree case use a clique of order d + 1 + s,
attaching to distinct vertices. In the even case take the graph on a circle of d + 1 + s vertices
with cyclic distances one through d/2 as edges. Remove s/2 disjoint edges of length one
and attach at the exposed vertices. It stays connected since each removed edge has a detour
of lengths two and one. The resulting graph is simple and connected, and regular in the
even case.
Index joints by 0, . . . , r and give them values cos(πj/r). Extend harmonically in each
copy. The energy is
R∗−1

r
∑
(

cos(πj/r) − cos(π(j − 1)/r)

j=1

)2

∼

π2
.
2rR∗

Hold the network fixed and send r to infinity. The new order is N = rM + O(1) where
M = m + d + 1 + p + q. The empirical mean tends to zero and the second moment to 1/2.
Indeed each copy lies between its joint values and the joint sizes alternate, so the two parity
classes give the same Riemann integral. Comparing the Rayleigh quotient after centering
with the spectral lower bound gives cR∗ ≤ M .

7 The limiting circuit
Fix d ≥ 3 and an arbitrary sequence of graphs and starts, with orders tending to infinity.
For even d list an Euler circuit starting at the prescribed vertex, and for odd d use an Euler
circuit after doubling all edges. This is only a list. All resistances and walk probabilities
use the original graph. Write a0 = d/2 or d, respectively. Each vertex occurs a0 times as a
departure. Give each step duration 1/n on I = [0, a0 ] and let vn (t) be the vertex with index
⌊nt⌋, including the final return.
The functions R(vn (s), vn (t))/n have a uniformly convergent subsequence. Indeed
adjacent vertices have resistance at most one, so each argument has modulus at most
|s − s′ | + 1/n. Use a diagonal subsequence on rational times. The limiting pseudometric is
realized by a surjective Lipschitz curve γ : I → X into the compact metric quotient, with
metric ρ. Write λ for Lebesgue measure on I.
Lemma 7. There is a measurable speed v ∈ [0, 1] with ρ(γ(s), γ(t)) ≤ st v dλ for s < t. Put
ν = γ∗ (vλ). For ν almost every y, its preimages are finitely many interior times t1 , . . . , tb
with positive speeds vi = v(ti ). For suitable signs σi , uniformly for bounded u, u′ and all i, j,
R

ρ γ(ti + σi hu/vi ), γ(tj + σj hu′ /vj ) = h|u − u′ | + o(h)
(

)

(h ↓ 0).

(4)

Proof. Take distance functions along γ to a countable dense subset of X. Set v equal to the
supremum of the absolute derivatives where all exist and zero on the null exception. The
integral bound follows by absolute continuity and the distance formula using the dense set.
At a Lebesgue point t of v where all derivatives exist, uniformly for |s − t|, |s′ − t| ≤ Ch
with fixed C,
ρ(γ(s), γ(s′ )) = v(t)|s − s′ | + o(h).
The integral gives the upper estimate. For the lower one take a single coordinate with
absolute derivative arbitrarily close to v(t) and use differentiability at t.
6


Lluis Eriksson

Cover and return on regular graphs

The image of the exceptional times and of {v = 0} has zero Hausdorff length. Indeed
cover them by an open set with arbitrarily small integral of v, and use the integral bound on
its intervals, subdividing to small mesh. The regular times of positive speed can be covered
up to a null set by countably many compact sets on each of which γ is Lipschitz with a
Lipschitz inverse. To see this, group times t with ρ(γ(s), γ(t)) ≥ |s − t|/j for all |s − t| ≤ 1/j,
for a fixed integer j. Subdivide into intervals shorter than 1/j and use inner regularity.
Thus sets of zero Hausdorff length are ν null by the inverse maps. We may discard also the
images of the endpoints and of the uncovered times. Every remaining fiber is finite because
it is compact with isolated points.
For each pair of these compact sets P, Q, discard images of times in P ∩ γ −1 (γ(Q)) which
are not density points of that intersection. These images again have zero length. Fix a
remaining fiber and use its first time as reference. Every time within O(h) of ti lies within
o(h) of a time in its compact set whose image is also on the reference set. This follows from
density, since a gap of relative size bounded below is impossible. By the inverse Lipschitz
bound, the corresponding reference time is within O(h) of t1 .
For clarity, the side of the reference time can be chosen consistently. For a displacement
z at ti tending to zero, a matching reference displacement z ′ as just constructed satisfies
v1 |z ′ | = vi |z| + o(|z|).
Two positive displacements with ratio between 1/2 and 2 must match on the same side for
all sufficiently small scales. Otherwise their distance on the reference set would use the
sum instead of the difference of the two magnitudes, contradicting the single time estimate.
Chaining comparable scales fixes this side. Equal displacements of opposite signs must
match on opposite sides.
Consequently with σ1 = 1 the signs in (4) can be fixed. The errors are uniform on
bounded rescaled intervals by the Lipschitz bound and finite nets of the parameters, proving
the lemma.
Intervals of passage. At such a y, for small h > 0 take the b windows
Ji = [ti − h/vi , ti + h/vi ].
The coordinate u = σi vi (t − ti )/h runs between −1 and 1. All times whose images lie within
2h of y satisfy |u| ≤ 3 in one of the enlarged windows. Indeed compactness first confines
them near the fiber and the single time estimate gives the stated bound. In particular
Z

ν(B(y, h)) ∼ 2bh,

v dλ ∼ 2bh.

(5)

∪Ji

Here one uses that each ti is a Lebesgue point. We always take the enlarged windows disjoint
and away from the endpoints of I.
t1
L

R
L

t2
R

L
t3

L

y

R

=⇒
2h + o(h)

R

Figure 1. Three windows with a common limiting interval. The outside pieces attach at the
two ends. Retaining one crossing preserves the parity at each end.

7


Lluis Eriksson

Cover and return on regular graphs

Finite approximation. Round the ends of the windows to the nearest step times. Denote
by S all the vertices in the resulting lists, and by l and r two representatives for the left and
right ends, chosen from the endpoints at coordinates −1, 1 of the first window. Labels left
and right always refer to u. Assign one occurrence to each vertex, clipping u to [−1, 1] after
rounding. Repeated occurrences agree up to o(1) by (4). In what follows errors at a fixed
fiber tend to zero first in upper limit as n → ∞ and then as h ↓ 0. Equivalently one can
take h ↓ 0 and n sufficiently large depending on h, so uniform distance errors and rounding
are o(h) in the scaled metric.

8 Charging a crossing
Write J =

S

Ji , and set e = 1 for odd b, e = 2 for even b.

Lemma 8. With the preceding order of limits,
eR(l, r)
λ(J)
≤
+ o(h).
2n
a0 cd
Replacing the b lists by e crossings between representatives, at least one of which is used to
cover S, adds only o(nh) in expected repairs and in connections from the old endpoints to
their representatives.
Proof. For the second assertion, (4) gives (3) with H = 2hn, s = (1 − u)/2 for a crossing
from left to right, interchanging coordinates for the other direction. Use exact endpoint
coordinates for the representatives. The b lists have total length Oy (H), so partitioning each
list into time intervals of tH steps supplies the required nets for all 0 < t ≤ 1. Lemma 5
applies in either direction. Each old endpoint has resistance o(nh) to its representative, and
b is fixed here.
Finding two ends with few edges. Fix 0 < α < 1/10 and take z = vn (t1 ). Choose the
interior U by
R(z, x) < θhn,
1 − 2α < θ < 1 − α.
There are at most d/(αh) boundary edges for a suitable choice of θ. Indeed each edge
changes R(z, ·) by at most one, so integration over θ gives a total at most d/(2h). Avoid
vertex ties. For fixed small h this number is bounded independently of n.
Every occurrence in U lies inside the windows and their rounded endpoints are outside
U for small h and sufficiently large n. This follows from the confinement before (5) and (4).
In particular
a0 |U | ≤ nλ(J) + Oy (1).
(6)
Both ends of every crossing edge of the boundary have |u| = θ + o(1) and the same sign.
This sign is consistent over occurrences by (4). Wire the exterior ends of these edges to two
poles by sign, retaining the subgraph induced by U and its boundary edges.
Every component inside touches a pole by connectedness of G. Within each window the
walk in the list starts and ends outside, on opposite sides, and changes of side outside are
impossible. Indeed the outside times in the window have |u| ≥ θ − o(1) and consecutive
parameters differ by o(1). Hence at least one interior segment connects opposite poles, so
the wired graph is connected. Each window contributes an odd number of left boundary
8


Lluis Eriksson

Cover and return on regular graphs

traversals, since the indicator of being outside on the left changes between its endpoints and
can change only over such an edge. In even degree the Euler circuit uses every original edge
once. All boundary traversals lie in the windows. Thus when b is even both pole degrees
are even.
Removing the wiring. Let c = 2(d − 2) for even d and even b, and c = d − 1 otherwise.
Lemma 6 and (6) give
R∗ /n ≤ λ(J)/(a0 c) + on (1)
for fixed α, h. Every exterior end used on the left has resistance to l at most (2α + o(1))hn,
and likewise on the right. Lift the wired unit current to the original edges. At each pole the
boundary currents have the same weak sign by the maximum principle and their magnitudes
sum to one. Connect their exterior ends to the representative with those weights, using
optimal flows in G. The triangle inequality for the Euclidean norm of edge currents yields
q

q

R(l, r)/n ≤

q

R∗ /n + 2 (2α + o(1))h.

This bound allows the connecting flows to overlap. Since λ(J)/h is fixed at the fiber, taking
upper limits and then letting α ↓ 0 gives R(l, r)/n ≤ λ(J)/(a0 c) + o(h). Finally ecd ≤ 2c.
In the case d even and b odd this is the inequality 2(d − 2) ≤ 2(d − 1).
Why the two limits suffice. For each fiber and any tolerance ξ > 0, all sufficiently
small h give the lemma with errors at most ξnh in cost for all sufficiently large n depending
on h. For the crossing assertion, failure of this statement would give a sequence hj ↓ 0 on
which we could choose arbitrarily large nj with the asserted failure and with the distance
and rounding errors below hj /j. This contradicts Lemma 5. No uniformity over fibers is
required.

9 Assembling the route
Fix a small ξ > 0. We select finitely many groups of windows at distinct fibers, disjoint in
time, such that Lemma 8 has errors at most ξnh in cost per group and
Z

S v dλ ≤ ξ.

I\

J

Here and below the union runs over the selected groups.
Selection details. Fix 0 < β < 1/4 with 2βa0 < ξ/2. At each typical center take
arbitrarily small closed balls B of radius (1 + β)h containing the images of their windows.
Restrict radii so that the tolerance holds and
ν(5B) ≤ 10ν(B),

Z

v dλ ≥ (1 − 2β)ν(B).

J

Here 5B uses five times the radius. These requirements follow from (4) and (5), since the
ratio in the second comparison tends to 1/(1 + β).
In the open complement of any finite collection already chosen take only balls contained
there. A finite disjoint family captures at least 1/20 of the remaining measure when it
is positive. Indeed successively take a ball of radius greater than half the supremum still
9


Lluis Eriksson

Cover and return on regular graphs

available, discarding balls meeting it. If infinitely many are chosen their radii tend to zero
by compactness, so every candidate is selected or discarded. The fivefold enlargements
therefore cover the eligible centers. The first comparison above gives at least 1/10 in the
full selection. Take a sufficiently large finite initial segment.
Repeat until the mass outside the balls is below ξ/2. The loss inside is at most
∑
2βν(X) ≤ 2βa0 . This gives the desired groups, with h ≤ a0 since λ(J) ≥ 2h. If ν = 0
take none.
The residual intervals. Round as above. Each complementary interval of length L′ in
the original time parameter gives a list of nL′ + O(1) steps. Its resistance diameter divided
by n is at most D′ + o(1), where D′ is the integral of v over that interval. Cover this list on
a return trip from either end. By Lemma 4 and the inequality of Cauchy and Schwarz, the
total cost divided by n in upper limit is at most
A1

∑√

p

D′ L′ ≤ A1 ξa0 .

Keep time zero as a division point, so that the original start is available. The list consisting
of the whole circuit is allowed here.
The new closed list. Use a formal vertex for each representative, and one for the original
start. Each residual interval gives an edge between the corresponding vertices. At its ends
include short trips between the actual endpoints and their representatives as part of this
edge. Add e parallel edges per group between its two representatives. Before reducing b to e
this connected multigraph has a closed traversal in the original order. After the reduction it
is still connected and all degrees are even. Take an Euler circuit starting at the original start,
expanding each residual edge into the connections and the step between its actual endpoints.
Loops are permitted. Physical vertices shared by several lists require no identification in
this construction.
Use (1), choosing the cheaper orientation before any repairs. Residual endpoint steps
contribute at most ξn/2 + o(n) in that bound. The short connections, crossing repairs and
∑
errors in the main estimate have total cost O(ξa0 n) for sufficiently large n, since h ≤ a0 .
Insert the residual return trips on reaching their first endpoints and the crossing repairs
immediately on completion of the first crossing of each group. All vertices are now accounted
for and the route ends at the prescribed start. Consequently
lim sup

p
p
Ex C + ∑ λ(J)
1
≤
+ Od (ξ + ξ) ≤
+ Od (ξ + ξ).
wn
a0 cd
cd
J

This works on a further subsequence of every sequence. Sending ξ to zero and recalling
w = dn proves the fixed degree upper bound.

10


Lluis Eriksson

Cover and return on regular graphs

10 Growing degree
The remaining argument is finite. We use the spectrum to count edges of large resistance.
Regard G as embedded by x 7→ fx = (L† )1/2 ex , where the operator is the positive square
root of the inverse Laplacian on the orthogonal complement of the constants and zero on
constants. Then
∥fx − fy ∥2 = R(x, y),

∑

(fx − fy )(fx − fy )T = I − 11T /n.

(7)

xy∈E

These follow by the resistance formula and the edge decomposition of L. The trace gives
∑
Foster’s identity xy∈E R(x, y) = n − 1.
Lemma 9. For h ≥ 8/d the number F of graph edges with R(x, y) > h is at most 8n/(dh).
Proof. Let P project onto the Laplacian eigenspaces of eigenvalues strictly between zero and
d/2. These correspond to adjacency eigenvalues larger than d/2. The adjacency matrix has
sum of squared eigenvalues nd, so rank(P ) ≤ 4n/d. On the remaining positive eigenspaces
the inverse Laplacian has norm at most 2/d. Hence
∥(I − P )(fx − fy )∥2 ≤ (2/d)∥ex − ey ∥2 = 4/d.
Every edge counted by F contributes more than h/2 to the trace after projection by P . The
total projected trace is exactly the rank by (7).
A packing with the correct integer cutoff. For h ≥ 8/d take a maximal set of p
centers mutually more than 4h apart in R. Assign each vertex to a nearest center, breaking
ties arbitrarily. Each cell has diameter at most 8h. The closed balls of radius 2h are disjoint
and lie in their own cells. Call a ball deficient if it has fewer than d + 1 vertices. Their
number s satisfies
s ≤ 4F/d ≤ 32n/(d2 h),
p ≤ k + s.
(8)
Indeed, if at least d/2 edges incident to the center have resistance greater than h, charge
their incidences there. Otherwise more than d/2 neighbors are within h. Each has some
neighbor outside the deficient ball by simplicity, giving an incidence of an edge of resistance
greater than h. The charged incidences of different balls are disjoint. The remaining balls
each have size at least d + 1, giving the floor in (8).
Covering each cell. For cell sizes mi , one return trip per cell covering it from any of its
vertices has total cost at most
(

O h

)
∑

log(2mi )

(

= O (hp log(2n/p)) = O

i

n
h log(2d) .
d
)

(9)

Use Lemma 4 with all cell vertices as a net at every level, and concavity. In the last step
p = O(n/d) by (8) and t log(1/t) is bounded above for t = pd/n > 0.
Routing between cells. Contract the cells and discard loops, keeping parallel edges.
Connectedness is preserved even if cells are disconnected.
Use a doubled spanning tree on the cells. Each traversal uses the actual graph edge,
with connections inside cells costing O(h) per step in resistance. Start and finish at the
11


Lluis Eriksson

Cover and return on regular graphs

prescribed vertex, inserting the trips in (9) on first arrival. By (1) the cost apart from (9) is
at most p − 1 + O(hp).
If the quotient is Eulerian the cost apart from (9) is at most
(p − 1)/2 + O(hp).

(10)

Keep a spanning tree and remove cycles among the remaining edges until those remaining
form a forest, counting parallel pairs as cycles. The retained graph is connected with even
degrees and at most 2(p − 1) edges. Its Euler tour uses distinct original edges. Project as in
Lemma 9, this time using differences of centers. The squared perpendicular part on each
edge is at most 16h, since the cell radius is 4h. Thus the sum of original resistances on
the retained edges is at most p − 1 + 32h(p − 1). Include the connections as before. Both
constructions allow p = 1, when only the return trip is needed.
Combining the cases. Even d implies even quotient degrees. For odd d use the tree
estimate unless n = k(d + 1). In that case if s = 0 and p = k, every cell has size d + 1, hence
even degree in the quotient by summing degrees. If p < k, the tree costs at most k − 2
before errors. If s ≥ 1, use p − 1 ≤ k − 2 + 2s. Thus in every case the total cost is at most
n
B(n, d) + O s + h log(2d) .
d
(

)

Choosing the radius. Multiplying by d/n gives the normalized estimate, with error
1
+ h log(2d)
O
dh
(

)

p

by (8). Take h = 8/ d log(2d), which is at least 8/d for d ≥ 3. When n/d ≤ K we can
instead take h = 64K/d. Then (8) gives s ≤ 1/2, hence s = 0. Dropping its contribution
before substituting the radius gives the stronger error in Theorem 3.

11 Matching constructions
Starting at one specified vertex, covering and returning takes at least the commute time
to any other. Thus a pair at resistance R gives M (n, d) ≥ dnR. We detail the orders and
parities for this use of the known chains in [3, 8, 7].
Odd degree. A block of odd size m ≥ d + 2 with one free incidence is obtained on a circle
with edges at cyclic distances one through (d − 1)/2. Number the vertices 0, . . . , m − 1. Add
the matching joining i to i + (m − 1)/2 for 1 ≤ i ≤ (m − 1)/2. Only vertex zero still needs
an edge. Take two such ends, and between them use copies of Kd+1 with one edge deleted,
joining successive blocks by single bridges using the free incidences. In each middle copy
the resistance between ports is 2/(d − 1) by symmetry. A chain with j ≥ 2 blocks therefore
has resistance between its end ports
j − 1 + (j − 2)

2
.
d−1

For n > k(d + 1) take j = k if k ≥ 2. The surplus is even and at least two, so start the
ends at d + 2 each and assign all remaining vertices to one end. For n = k(d + 1) take
12


Lluis Eriksson

Cover and return on regular graphs

j = k − 1 when k ≥ 3. At fixed odd degree this proves the required asymptotic since
j = n/(d + 1) + O(1). It gives the k − 1 and k − 2 branches in the growing estimate whenever
positive.
Two edges at each join. For even d ≥ 4 use k blocks of sizes at least d + 1, adding the
surplus to the first block. Use the regular circle graph of degree d as in Lemma 6. Delete
one edge of length one for each neighboring block, keeping deleted edges disjoint within each
block. Join the exposed pairs across each interface by a matching. This construction also
works for odd d ≥ 3 when n = k(d + 1) by starting with cliques of size d + 1. The blocks
remain connected. A unit flow between the end blocks spends at least 1/2 in energy on each
interface by the net current there. This gives the (k − 1)/2 branch. A zero lower bound
needs no construction. Together the examples prove the lower estimate of Theorem 3.
Fixed even degree. Use a row of four cliques with sizes 1, 2, d − 2, 1 and all edges between
successive cliques. The singleton terminals have degrees 2, d − 2 and all other vertices have
degree d. Identify the last terminal of each copy with the first of the next. The resistance
per copy and number of vertices added after the first terminal are
1
1
1
d+1
+
+
=
,
2 2(d − 2) d − 2
2(d − 2)

d + 1.

Indeed the voltage is constant on each clique. At each end fill the missing s incidences,
s = d − 2 or 2, from a separate regular circle graph on any m ≥ d + 1 vertices by deleting
s/2 disjoint edges of length one and attaching their endpoints. Taking ⌊(n − 1)/(d + 1)⌋ − 2
copies for large n leaves room for both ends, with the surplus absorbed in one of them.
Series addition gives R = n/cd + Od (1).
Cycles. With j consecutive vertices visited, the expected time to extend from the current
end is j, by the exit time formula i(j + 1 − i) on [0, j + 1] started at i = 1 or j. For any
specified noninitial vertex, cut the cycle there to obtain [0, n]. After hitting the first of
1, n − 1, the probability of reaching the other before exit is 1/(n − 1) by gambler’s ruin.
This is precisely the probability the cut vertex is last. The mean return time after covering
is therefore
∑
n(n + 1)
1 n−1
i(n − i) =
.
n − 1 i=1
6
Adding n(n − 1)/2 proves the formula in Theorem 2.

13


Lluis Eriksson

Cover and return on regular graphs

12 Finite checks and their scope
The proof above is independent of computation. All the accompanying calculations use
integers or exact fractions. We describe two checks that are sensitive to normalization.
Return to the initial vertex. For each connected regular graph on three through seven
vertices we computed Ex C + for every starting vertex of an isomorphism representative.
There are 14 such graphs up to isomorphism and 990 with labels, counted across these
orders. The first computation conditions on the next step, with state the visited set and the
current vertex. When the visited set is full the remaining expectation is the hitting time of
x.
For a second computation let TA be the first hitting time of a nonempty set A excluding
x and H(y, x) = Ey Tx . Use
Ex C + =

∑

(−1)|A|+1 Ex [TA + H(XTA , x)].

∅̸=A⊆V \{x}

Indeed, order the other vertices by first visit. Group terms by the earliest vertex of A in
this order. The coefficient is zero unless that vertex is the last in the order, in which case
it is one. Take expectations and apply the Markov property at C. The two computations
agree for all 79 starts. For instance the triangular prism has value 28263/1540 and K3,3 has
value 2469/140.
A perturbed interval. On a path from 0 to 3t add one leaf at each of t, 2t for integer
t ≥ 1. Start at 3t, stop at zero and use parameters 2/t, 3/t for the leaf local times. On the
two leaves the matrix Q in Section 5, with H = t, has diagonal 1 + 1/t, 2 + 1/t and both
other entries one. Since g = (1, 2) the transform is
t2 + 5t + 6
.
15t2 + 23t + 6
The limit 1/15 already holds without the leaves when measuring at the attachment vertices.
We checked the fraction by solving the holding time equations at six sizes, as well as 1,736
path transforms without leaves.
Dense graphs. For an odd regular degree d the inertia of dI − 2A for the adjacency
matrix A can be computed without pivoting, since every leading principal minor is odd.
Its negative index less one counts eigenvalues of L in (0, d/2). In 15 bridge chains with
9 ≤ d ≤ 17 this count and the number of edges having R > 8/d both equal the number of
bridges. The checks also solve for terminal resistance in 350 construction instances and test
the routing inequalities on 78,000 integer cases.
Formal scope. The Lean proofs cover passage parity, integer inequalities for the crossing
costs, the dense case split for lists of cell sizes, triangular products in the determinant and
other finite arithmetic. The probability, geometry, spectral input and graph arguments
are on paper. The accompanying certificate guide gives the correspondence and replay
commands.

14


Lluis Eriksson

Cover and return on regular graphs

References
[1] M. Abdi and E. Ghorbani. Graphs with minimum algebraic connectivity I. Proofs
of Aldous and Fill and Guiduli and Mohar conjectures. arXiv 2609.26699v1 (2026),
Corollary 1.4.
[2] M. Abdi and E. Ghorbani. Graphs with minimum algebraic connectivity II. Regular
graphs of even degree. arXiv 2609.26700v1 (2026), Corollary 1.2.
[3] D. Aldous and J. Fill. Reversible Markov Chains and Random Walks on Graphs.
Unfinished monograph, 2002, recompiled 2014. Chapters 2, 3, 5 and 6, especially
Example 5.13 and Open Problem 6.14.
[4] D. A. Croydon. Moduli of continuity of local times of random walks on graphs in terms
of the resistance metric. Transactions of the London Mathematical Society 2 (2015), 57
to 79. doi 10.1112/tlms/tlv003.
[5] J. Ding, J. R. Lee and Y. Peres. Cover times, blanket times, and majorizing measures.
Annals of Mathematics 175 (2012), 1409 to 1471.
[6] U. Feige. Collecting coupons on trees, and the cover time of random walks.
Computational Complexity 6 (1996/97), 341 to 356.
[7] J. Huang, X. Liao and J. Tang. The maximum commute time of regular graphs. arXiv
2610.25800v1 (2026).
[8] H. Zhu. The maximum relaxation time of a random walk on regular graphs. arXiv
2609.06818v2 (2026), Theorems 1.1 and 6.3 and Figure 1.

15

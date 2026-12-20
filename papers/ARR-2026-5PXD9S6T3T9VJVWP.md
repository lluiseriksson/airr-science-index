# Sharp risk for graph localization on an interval

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PXD9S6T3T9VJVWP/](https://airr.science/papers/ARR-2026-5PXD9S6T3T9VJVWP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PXD9S6T3T9VJVWP/ARR-2026-5PXD9S6T3T9VJVWP-v1.pdf](https://airr.science/papers/ARR-2026-5PXD9S6T3T9VJVWP/ARR-2026-5PXD9S6T3T9VJVWP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5PXD9S6T3T9VJVWP` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave110
- **AIRR-RATING-1.4 Screening:** 6.30/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265pxd9s6t3t9vjvwp.v1](https://n2t.net/ark:/77985/a1arr20265pxd9s6t3t9vjvwp.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp risk for graph localization on an interval. AIRR.SCIENCE, ARR-2026-5PXD9S6T3T9VJVWP (v1). https://airr.science/papers/ARR-2026-5PXD9S6T3T9VJVWP/

```bibtex
@article{arr_2026_5pxd9s6t3t9vjvwp,
  author  = {Lluis Eriksson},
  title   = {{Sharp risk for graph localization on an interval}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PXD9S6T3T9VJVWP (v1)},
  url     = {https://airr.science/papers/ARR-2026-5PXD9S6T3T9VJVWP/},
}
```

## Abstract

How accurately can we recover all squared distances if we see noisy values only for nearby pairs? For uniform points on a unit interval with Gaussian noise we determine the optimal mean squared error, including its constant. At a fixed radius up to one half the risk is of order n^ 3/2. Above one half the risk rises to order 1/n. We identify the transition on the radius scale 1/ n. The pattern of observed pairs, or mask, compares the remainders of coordinates modulo the radius. Pooling these comparisons yields an order statistic problem. A tangent field on the simplex of spacings supplies a matching information bound.

## Full Text

AIRR.SCIENCE · ARR-2026-5PXD9S6T3T9VJVWP v1 [Mathematics] 19 Dec 2026

MATHEMATICAL STATISTICS

/

RANDOM GEOMETRY

Sharp risk for graph localization
on an interval
Lluis Eriksson
Abstract. How accurately can we recover all squared distances if we see noisy values only for
nearby pairs? For uniform points on a unit interval with Gaussian noise we determine the optimal
mean squared error, including its constant. At a fixed radius up to one half the risk is of order
n−3/2 . Above one half the risk rises to order 1/n. We identify the transition on the radius scale
√
1/ n. The pattern of observed pairs, or mask, compares the remainders of coordinates modulo
the radius. Pooling these comparisons yields an order statistic problem. A tangent field on the
simplex of spacings supplies a matching information bound.

1 The experiment and the answer
Consider the interval case of Montanari’s graph localization problem [1]. Let Xi be independent
uniform points of [0, 1]. For i < j write Dij = (Xi − Xj )2 . We observe the graph G of pairs with
Dij ≤ r2 and, precisely on its edges,
Yij = Dij + σZij ,

Zij independent standard normals, independent of X.

The radius 0 < r ≤ 1 and noise scale σ > 0 are known. With one observation per unordered edge
and all pairs as targets, set
( )−1

Rn (r) = inf
b
D

n
2

E

X

b ij − Dij )2 .
(D

i<j

The infimum is over functions of the observations. No embedding constraint
√ is imposed. Put
w = (2r − 1)+ and let M (a) be the mean conditional variance of S given S + 3σZ, for S uniform
on [−a/2, a/2] and Z an independent standard normal. Set M (0) = 0.
Theorem 1. For fixed σ and any r0 > 0, uniformly for r0 ≤ r ≤ 1,
Rn (r) =

(
)
√
σC(min(r, 1/2)) 2w
−3/2
M
(
n
w)
+
o
n
+
w/n
.
+
3n
n3/2

(1)

The function C is given in (2). In particular
lim n3/2 Rn (1/2) = σ

n→∞

(

5
1
+
log 3 ,
2 24
)

lim nRn (r) = 2σ 2 (2r − 1)

n→∞

The coefficient of n−3/2 in (1) is a leading term only for bounded
cost of discarding all the noisy values in Section 10.

1

√

(r > 1/2 fixed).

n w. We also determine the


Lluis Eriksson

Graph localization on an interval

2 Why the observation radius matters
For r ≤ 1/2, cut [0, r] at s = 1 − r⌊1/r⌋, omitting empty intervals. For each resulting interval I
and t in its interior, the lifts xk = t + kr in [0, 1] have indices 0 ≤ k < m = mI . The multiplicity
is constant on I. Ignore endpoints of measure zero. Define
Z

(x − y)2 dy,

db (x) = 4
[0,1]∩[x−b,x+b]

m−1
X

1
d¯b (t) =
db (t + kr).
m k=0

Here dr measures information from the observed edges and d1 measures sensitivity of the full
target. The constant is
X Z d¯1 (t)
q
(2)
C(r) =
dt.
I
d¯r (t)
I
Writing u = t − (1 − (m − 1)r)/2 and v = (1 − (m − 1)r)/2 gives
d¯1 (t) = 4u2 + {1 + (m2 − 1)r2 }/3,
4
d¯r (t) =
{(2m − 2)r3 + 2v 3 + 6vu2 }.
3m
Indeed only the two extreme lifts have truncated neighborhoods. These formulas give continuity,
including at apchange of multiplicity where one
interval disappears. At r = 1/2
√ the integrand is
p
2
2
2
(4u + 7/12)/ u + 3/16. A primitive is 2u u + 3/16 + (5/24) arsinh(4u/ 3). Evaluation at
±1/4 gives Theorem 1.
lift 2
lift 1
lift 0

0

1/5

2/5

At r = 2/5 the first interval has three
copies and the second has two. Of the
two indicated comparisons only the
upper one is an edge.

Proof strategy. The graph nearly determines the pooled ranks within each interval. Conditional
on the exact ranks, the spacings have a uniform simplex law. Its inverse covariance penalizes
first differences with strength of order n2 . Observed values supply information of order n per
√
coordinate. About n modes survive in the leading risk. A linear estimate attains this risk. For a
converse we reveal additional ranks and use vector fields that preserve all the inequalities defining
the graph.
For r > 1/2 the interval (1 − r, r) consists of universal vertices. The graph gives no ordering
√
inside it. When its width is comparable with 1/ n, each such point contributes a bounded
scalar estimation problem. For greater widths a growing number of ordinary location parameters
determines the risk.

2


Lluis Eriksson

Graph localization on an interval

3 Recovering the folded ranks
√
We work along sequences with r ≥ r0 and w n bounded until Section 9. For r > 1/2 take just
I = (0, 1 − r) with two lifts. Call (1 − r, r) the centre in this case and use an empty centre
otherwise. A vertex is universal if it sees every other vertex. Write U for the indices in the centre.
Write H for all vertices adjacent to every other vertex when r > 1/2, and set H = ∅ otherwise.
Thus H is observable, U ⊆ H and |H \ U | = O(log n) with high probability. Indeed the extra
width is at most the sum of the two empty end gaps.
The word records membership of U , and for each I the ordered list of labels outside U in
increasing remainder, with their lift indices. It determines G. Within a lift all pairs are edges,
lifts two or more apart have no edges, and adjacent lifts have an edge exactly when the upper
remainder is at most the lower one. Conditional on the word, the ordered remainders on I are the
order statistics of NI independent uniforms on I, independently across intervals and independently
of the centre positions. This follows by the constant joint density. Given counts and pooled order
of labels within each I, the lift indices are independent uniform choices from mI possibilities.
Lemma 1. From G one can construct a proxy word on H c with these properties, after a possible
common reflection of the true sample. With probability 1 − O(n−8 ) only O(log n) labels are omitted
from outside U or assigned to a wrong copy. Correct assignments have pooled rank error O(log n).
For a wrong assignment both ranks are within O(log n) of endpoints whose physical separation is
O(log n/n).
Proof. Except on a set of probability O(n−10 ), the largest gap including end gaps is at most
δ = K log n/n, and every interval of length O(δ) has O(log n) points. Use a grid of spacing δ/3,
the empty interval bound and binomial tails
with K large. We also use uniform convergence of
p
empirical interval frequencies with error O( log n/n), by the same grid and Hoeffding’s inequality.
Constants may depend on r0 .
Here is an elementary way to get the spatial order up to reflection and permutations of vertices
with identical closed neighborhoods. A vertex of minimum degree is a twin of an endpoint vertex,
allowing a vertex to be its own twin. Indeed a point whose neighborhood reaches neither end
of [0, 1] has strictly larger degree by the interval bound. A point reaching an end contains the
extreme vertex’s closed neighborhood. Start breadth first search at a minimum degree vertex,
moved by a twin permutation to the leftmost position after reflection if needed. Each new layer
runs from just beyond the previous right frontier to the last point within r of that frontier. It is a
clique. Within the layer sort by decreasing number of neighbors in the preceding layer and then
increasing number in the next. The two sets are nested in their respective directions and ties are
twins. No edges skip a layer. Connectivity follows from the gap bound.

3


Lluis Eriksson

Graph localization on an interval

For r ≤ 1/2 twins are within 2δ of one another. Their two clipped neighborhood endpoints agree
to within δ, and the sum of the lengths swept by the two endpoints is at least their separation.
Thus in the order obtained, each point is within 2δ of the coordinate at its true sorted slot. For
a vertex i let R(i) and L(i) be the last and first positions of its closed neighborhood. Moving
to either frontier changes the coordinate to Xi ± r, clipped to [0, 1], with error O(δ). The same
bound holds after any bounded number of iterations, with the corresponding multiple of r.
Use these frontier positions from the extreme vertices to cut the ordered list at all internal
multiples kr and 1 − kr. For a cut take the prefix through its estimated position. Replace the
estimated prefix lengths in increasing order of cuts by their running maxima to remove inversions.
Each differs from the true prefix length by O(log n), also after this correction. For duplicate
descriptions of the same cut use either one. In spatial units the cut errors remain O(δ) by the
frontier construction and monotonicity of the true cuts. Hence errors of assignment occur only
within O(δ) of a cut. A point assigned across several very short pieces is near the adjoining
ends of the old and new copies, possibly separated by these short pieces. For r > 1/2 simply
take the closed neighborhood of the first vertex excluding H as the left copy and the remaining
nonuniversal vertices as the right. This is exact on H c since the first vertex is a twin of the
minimum and every nonuniversal point to the right of the centre misses the minimum.
For i assigned to copy k of I, score it by the sum over copies l of I of the number of labels
assigned there up to the position
Rl−k (i) (l > k),

i (l = k),

Lk−l (i) (l < k).

For r > 1/2 only one step is needed. The count on the right is the number of neighbors there, and
the prefix on the left through the first neighbor counts the nonneighbors there up to one place.
Thus arbitrary ordering within H is harmless. By the gap and count bounds, each score for a
correct label differs from its true pooled rank by O(log n). For an incorrect label its remainder in
the assigned copy is within O(δ) of a boundary, so its score is within O(log n) of the corresponding
end. Sorting scores within I proves the assertion. Indeed correct ranks separated by more than
twice the error cannot invert and there are only O(log n) exceptions.
All these conclusions about ranks and counts can be imposed on the word alone. The orientation
used in the proof is a function of the word, since the word orders the outer labels in space and
determines the graph. Use label order to settle all algorithmic ties. Reflection takes each remainder
interval to itself with order reversed and permutes its lifts. In estimates below we may thus
condition on the original word, applying this fixed reflection if needed. No spacing is conditioned
to be small.

4


Lluis Eriksson

Graph localization on an interval

4 Two designs for the same sample
For a list on I = (a, a + b) of size N , put g = N + 1. The mean coordinate at rank j and lift k is
pj = a + kr + bj/g. For the exact word the centred coordinates e = X − p have covariance
Cij =

)
b2 (
min(i, j)/g − ij/g 2 ,
g+1

C −1 =

g(g + 1)
∆N .
b2

(3)

Here ∆N has diagonal 2 and adjacent entries −1, with zero boundary values at 0, g. Indeed the g
spacings divided by b are uniform on the simplex, by the constant density of the ordered sample
and the constant Jacobian of the spacing map. Their second moments are (1 + 1i=j )/[g(g + 1)],
and second differences invert the displayed kernel. We use p′ and C ′ for the same formulas on
proxy lists, extending by direct sum.
Call an interval long if b ≥ n−1/3 . On shorter intervals give the proxy estimator zero covariance,
keeping its mean formula. On long intervals we shall also use an oracle design. Subdivide each
such interval into ⌈bn1/3 ⌉ equal cells, revealing the list in each cell. Use (3) within cells with their
own length, left endpoint and count. The oracle can additionally know all other positions. In both
designs retain only long lists as variable coordinates. Write P for their block precision in (3).
Lemma 2. Outside an event of word probability O(n−8 ) the following statements hold.
1. On each variable list of length in space b and multiplicity m, N = (1 + o(1))mnb uniformly.
Every consecutive stretch of between n1/6 and 3n1/6 ranks has lift frequencies 1/m + o(1)
uniformly. The design points on variable lists have empirical distribution tending uniformly
in cumulative frequencies to Lebesgue measure on [0, 1], with normalization 1/n.
2. For the upper design, condition on the exact word. For all linear risk calculations on H c , one
may couple a centred surrogate e′ of covariance C ′ to centred errors of the same covariance
as e, so that
E∥(p + e)H c − (p′ + e′ )∥2 = o(n−1/2 ).
(4)
Only the first two moments of e are asserted in this coupling.
Proof. Use binomial concentration for counts and the independent lift choices for all stretches,
with a union bound, for example with errors in the frequencies and relative count errors of order
n−1/16 . The rank errors in Lemma 1 change counts on stretches by O(log n). The cell version
uses the finer word before conditioning on the positions in the other cells. The frequency bounds
and uniform grids give the cumulative assertion by summing stretches and discarding at most
O(n1/3 n1/6 ) residual places.

5


Lluis Eriksson

Graph localization on an interval

For the coupling use one independent standard Gaussian bridge B per interval, so errors at rank
√
j are represented for second moments by bB(j/g)/ g + 1, with covariance kernel min(s, t) − st
for B. Evaluate the same bridge on the proxy grid. For correct labels in long intervals the time
change is O(log n/N ), and the squared change of scale is O(b2 log2 n/N 3 ). Since bridge increments
have variance at most the time change, the per label mean square discrepancy including means is
O(log2 n/n2 ). For incorrect labels in long intervals use the same bounds relative to their nearby
endpoints. On a short interval N = O(n2/3 ) and b = O((N + log n)/n) by binomial tails. Its total
true variance is O(b2 ). The grid mean discrepancy is O(log n/n) even for short intervals, by the
rank bound when N exceeds a sufficiently large multiple of log n and the length bound otherwise.
This also handles changes between short and long intervals. Summing proves (4).

5 A trace estimate
For positions p let B be the derivative of all squared distances, with row 2(pi − pj )(ei − ej )T for
i < j. Let A keep only edges. In this section use the variable labels for columns and all pairs
among them for rows before restricting to edges. Write
T = B T B/n,

Q = AT A/n,

J = P/n + Q/σ 2 .

For the oracle the edge mask is exact at the grid means by the word comparison. For the proxy
the mask may disagree there, but only within o(1) of the radius in distance. Indeed using the
exact means gives the same comparisons and their maximum change is O(log n/n).
Lemma 3. Under the uniform design properties of Lemma 2, for either design and any ηn ≥ 0
tending to zero,
√
√
σ n
−1
tr{T (J + ηn Id) } =
C(min(r, 1/2)) + o( n).
(5)
2
The same holds if the upper design includes rows to the other labels in H c with their columns fixed
at zero displacement, for both matrices.
Proof. Both normalized Laplacians have bounded norm. The observed one dominates a constant
times the projection off the constant vectors. To see this, divide [0, 1] into q equal parts for a
fixed q > 6/r0 + 6. Join parts two or three places apart. Each contains order n points, every such
join is complete with weights bounded below, and the graph on parts is connected. Sum squared
differences across each join. This controls within part variances and differences of part means
along a fixed connected graph, proving the bound.

6


Lluis Eriksson

Graph localization on an interval

The same argument on the full design before fixing columns proves T ⪯ cQ also after fixing.
The additional rows change each form by o(1) in norm since only o(n) labels were fixed. In what
follows constants denoted by c may change.
For positive definite J∗ and 0 ⪯ T∗ ⪯ cJ∗ , restricting both forms to a subspace of codimension
k changes tr(T∗ J∗−1 ) by at most ck. In coordinates with J∗ equal to the identity this just drops k
diagonal entries in an adapted orthonormal basis. We may therefore impose mean zero. On this
subspace the denominator controls Id + P/n and so does the diagonal model below.
The diagonal entries of T, Q are uniformly d1 (pi ), dr (pi ) up to o(1) by cumulative convergence,
including the thin band of possible mask errors. Off the diagonal the entries are O(1/n), so the
sum of squares is bounded. Delete the eigenspaces of each off diagonal part with eigenvalues
greater in modulus than n−1/8 . This costs O(n1/4 ) dimensions. On the common subspace we may
replace T, Q by their indicated diagonals with o(1) error in operator norm.
√
Here and below the resulting trace errors are o( n). Indeed
√
tr(Id + P/n)−1 = O( n),
since the jth eigenvalue of ∆N is 4 sin2 (πj/(2g)) ≥ 4j 2 /g 2 and P/n has multiplier (1 + o(1))m2 n.
√
Sum O(g/ n) per list by integral comparison. An o(1)(Id + P/n) error in the denominator suffices
by relative order and inversion. For the numerator take the trace against the inverse. Since
tr((P/n)(Id + P/n)−1 ) ≤ n, it suffices to bound the error by
o(1)Id + o(n−1/2 )P/n

(6)

in both directions. The diagonal replacements just made meet this bound.
For clarity, if J∗ controls Id + P/n and E satisfies (6), the absolute trace error is bounded by
√
| tr(EJ∗−1 )| ≤ o(1) tr(J∗−1 ) + o(n−1/2 ) tr((P/n)J∗−1 ) = o( n).
The same estimate holds on any restriction by the trace comparison above.
Averaging the lifts. The oscillation of the diagonal along a list needs some care for the
numerator. For either b∗ = r, 1, replace db∗ (pj ) by d¯b∗ (tj ) at the corresponding grid remainder tj .
Split the list into stretches of length between n1/6 and 3n1/6 . The difference has mean o(1) on
each stretch by lift frequencies and bounded derivatives of the functions within each copy. Its
entries are bounded. Subtract the stretch mean and sum by parts against h2j . The total error of
the replacement is at most
√
o(1)∥h∥2 + cn1/6 ∥h∥ hT ∆h,
(7)
where ∆ is the direct sum of the list matrices. Indeed the centred partial sums are bounded by a
constant times stretch length, and |h2j+1 − h2j | = |hj+1 − hj ||hj+1 + hj |.

7


Lluis Eriksson

Graph localization on an interval

Applying 2xy ≤ x2 +y 2 with x = n−1/24 ∥h∥ makes the second coefficient in (7) at most O(n5/12 )
on ∆, as required by (6). This proves the averaging step. Restore the deleted dimensions in the
√
averaged diagonal problem at cost o( n) by the same restriction argument. The new denominator
controls the identity everywhere since dr is bounded below.
Evaluation. Pin one coordinate every ⌊n2/3 ⌋ places to zero, at cost O(n1/3 ) in the trace.
Between pins the averaged diagonals vary by o(1), so freeze them at any grid point there. Replace
the precision multiplier in P/n by m2 n with relative error o(1). For a resulting piece of L ranks
put a = d¯r /σ 2 and f = d¯1 at the chosen point. The contribution is
L
X

1
f dx
f
= (L + 1)
+ O(1)
2
2
2
2
a + 4m n sin (πj/(2(L + 1)))
0 a + 4m n sin (πx/2)
j=1

Z

(L + 1)f
=p
+ O(1).
a(a + 4m2 n)
Use monotonicity and then z = tan(πx/2). There are O(n1/3 ) pieces. The rank density in
remainder space is (1 + o(1))mn. The factors m cancel and Riemann summation proves (5). Short
intervals have vanishing total length. When r > 1/2 here, the two lifts converge to those at 1/2,
and the centre has vanishing length.

6 Estimation from the observed graph
Write F (x) for the vector of all squared distances among H c and FG for its edge restriction.
Evaluate B, A at p′ with columns only for the variable lists. Extend their displacement vectors by
zero on short lists. Set
L = (P + AT A/σ 2 )−1 AT /σ 2 ,

b = L(Y − FG (p′ )),
h

b
b = F (p′ ) + B h.
D

(8)

Use just the indicated edges in Y . Clip final distance estimates to [0, 1]. On malformed input or a
disconnected graph the procedure may return zeros.
Under the surrogate model with error e′ on variable lists and data residual Ae′ + σZ, the
covariance of e′ − L(Ae′ + σZ) equals (P + AT A/σ 2 )−1 by multiplication. Indeed with W =
(P + AT A/σ 2 )−1 we have Id − LA = W P , and the two terms in the error covariance are W P W
and W AT AW/σ 2 . Thus the total squared prediction risk for the linear target is exactly the trace
in Lemma 3. This calculation uses no Gaussian assumption about the spacings.

8


Lluis Eriksson

Graph localization on an interval

To transfer the result, AL is a contraction by singular value decomposition of AP −1/2 , so BL
√
has bounded norm by T ⪯ cQ. The full derivatives before fixing any columns have norms O( n).
The coupling (4) therefore changes the prediction error in root mean square Euclidean norm by
o(n1/4 ) for the linearized problem, by using the same noise on both sides. Replacing the bridge of
the exact word by the actual centred errors leaves this linear risk unchanged.
The error in each linearization is exactly the squared difference of the two coordinate errors.
Conditional on good words,
maxc E|Xi − p′i |4 = O(n−2 ).
i∈H

Indeed the error in the means is O(log n/n), and for uniform order statistics the fourth moment
about the mean is O(b4 /(N + 1)2 ) by integrating the binomial tail bound at each rank. Use
b = O((N + log n)/n). Thus both quadratic remainders cost O(1) in root mean square norm,
including application of BL. Bad words cost o(1) in squared loss after clipping. We have proved
an upper bound for total loss among H c of
√
√
σ n
(9)
C(min(r, 1/2)) + o( n).
2
Locating the outer sample absolutely. We need one extra consequence for r > 1/2 in this
b By the same
range. Here H c has just one long list. In the chosen orientation let z = p′ + h.
prediction estimate before clipping on good words and the lower bound on T off constants,
E∥z − X − ē1∥2 = O(n−1/2 ),

ē = |H c |−1

X

(zi − Xi ).

i∈H c

All positions in this display are restricted to H c . Subtract from z the average of zi − p′i over the
first k = ⌊n3/4 ⌋ proxy ranks. The discrepancy between this shift and ē has second moment
(

)

O n−1/2 /k + (k + log2 n)/n2 = o(1/n).
The first term follows by Cauchy Schwarz. For the other, these ranks are within k + O(log n) of
the start in the true list and (3) bounds the variance there. After clipping coordinates to [0, 1]
this gives observable anchors X̃ with
E

X

|X̃j − Xj |2 = o(1).

(10)

j∈H c

This holds unconditionally, with arbitrary orientation on bad words. No data incident to H have
been used beyond the mask.

9


Lluis Eriksson

Graph localization on an interval

7 Information inside a simplex
For a lower bound give the observer the oracle design of Section 4, including all positions outside
its variable lists. Retain the noisy values on every edge, also those incident to fixed positions. Use
as targets only pairs among variable coordinates. These are all outside U .
Work conditionally on the oracle information. In one cell of length b with g − 1 ranks, let Wl
for 1 ≤ l ≤ g be the spacings divided by b. For any deterministic displacement h on the ranks put
h0 = hg = 0 and define
al =

g+1
(hl − hl−1 ),
b

A0 =

X

Wl al ,

Ẇl = Wl (al − A0 ),

Vj = b

l

X

Ẇl .

(11)

l≤j

The field is tangent to the simplex since its sum vanishes and it has zero normal component on
each face. It acts on physical coordinates by V . Its divergence in the first g − 1 spacing coordinates
P
P
is al − gA0 = −gA0 , using Wg = 1 − l<g Wl . This is unchanged by the affine transformation
to positions. From the first two spacing moments,
EV = h,

E(gA0 )2 =

g(g + 1) X
(hl − hl−1 )2 = hT P h.
b2
l

In detail, for a of sum zero we have EWl A0 = al /[g(g + 1)] and EA20 =
factor g + 1 makes both identities exact.

2
l al /[g(g + 1)].

P

(12)
The

There is also a fluctuation bound. Put Dh = l (hl − hl−1 )2 . Both b l≤j Wl al and bA0 have
P
variance at most (g + 1)Dh /g by the same moments. The latter is centred and l≤j Wl ≤ 1, so
Var(Vj ) ≤ 8Dh . Summing over ranks and then independent cells yields
P

nE∥V − h∥2 ≤ cn−1/3 hT P h,

P

(13)

since g ≍ nb and b ≤ n−1/3 . This small relative error is the reason for the extra subdivisions in
the converse.
Denote the edge derivative at the actual positions by AX including rows to fixed positions. The
directional score is the sum of the divergences and σ −1 Z T AX V , using the edge noise vector. Its
second moment is
hT J h = hT P h + σ −2 E∥AX V ∥2 .
Here independence and centring kill all cross terms. The score is linear in h, so this defines a
positive definite matrix J .

10


Lluis Eriksson

Graph localization on an interval

The information bound. For a target linear in the unknown coordinates with derivative B,
integration by parts gives
b − Dlin ) score(h)] = Bh.
E[(D
Indeed at fixed data the score times the density is the divergence of the density weighted field,
namely div(V f ) for conditional likelihood f . There is no flux on the boundary and the mask is
constant throughout the open product of simplices. The derivative of the estimator at fixed data
is zero. Integrate first for bounded estimators and pass by truncation for finite risk. Subtracting
BJ −1 times the score vector from the error and taking its expected squared norm now gives the
lower bound tr(B T BJ −1 ). More explicitly, writing S for the score vector and E for the estimation
error, we have
0 ≤ E∥E − BJ −1 S∥2 = E∥E∥2 − tr(BJ −1 B T )
since EES T = B and ESS T = J .
Use the linearization at the cell grid means. The derivative A among variable labels is as in
Lemma 3. Because |Xi − pi | ≤ n−1/3 and the mask is fixed, its difference from the corresponding
√
part of AX has norm O( n n−1/3 ). To see this, bound each squared row action by a constant
times n−2/3 (hi − hj )2 and sum. Rows to known positions contribute o(n)∥h∥2 in squared norm
√
because there are o(n) such positions. Finally ∥AX ∥ = O( n) and (13) bounds the effect of
replacing V by h. Together these imply, for some ηn ↓ 0,
J ⪯ (1 + o(1))n(J + ηn Id).
√
√
Indeed in root mean square the perturbation to Ah, padded by zeros, is o(1)( hT P h + n∥h∥).
Use the squared triangle inequality with a vanishing relative slack larger than the error coefficient.
Lemma 3 therefore gives (9) as a lower bound for the linear target. The fourth moment
argument of Section 6, now with cell means, shows that the root mean square norm of the target
remainder is O(1). Applying the triangle inequality before squaring proves the same asymptotic
lower bound for actual distances. Averaging over the good oracle words suffices. In particular this
proves Theorem 1 throughout r ≤ 1/2.
What the oracle costs. The extra cuts are separated by order n2/3 ranks. Pinning at this
spacing costs only O(n1/3 ) trace units. Within the smaller cells the directional score for the
positions can be made nearly as efficient as if the spacings had a Gaussian law. The proof uses
the simplex identities directly, avoiding a distributional approximation in growing dimension.

11


Lluis Eriksson

Graph localization on an interval

8 The transition above one half
√
Suppose r > 1/2 and an = n w remains bounded. By passing to a subsequence take an → a.
√
For i ∈ U let Si = n(Xi − 1/2) and set bj = 2(1/2 − Xj ). For every j ̸= i,
√
Yij = (1/2 − Xj )2 + bj Si / n + Si2 /n + σZij .

(14)

Use symmetric indexing of unordered observations. The empirical second moment of bj converges
to 1/3.
Lower bound. For each i ∈ U score only targets to U c , giving the estimator all other positions
and membership of U . Different rows may use different oracles since these target sets are disjoint,
also from the lower bound already proved. Conditional on i ∈ U , its scaled coordinate has the
uniform prior of width an even after this information. No further restriction comes from the graph.
Deleting the quadratic shift in (14) costs O(n−1/2 ) in total variation uniformly, by the Euclidean
size of the Gaussian shift divided by σ. The target shift has the same order in norm. The optimal
row risks thus differ by o(1). In detail, after subtracting known baselines each possible target is
in a fixed Euclidean ball. Projection there bounds the loss, and the change in target costs o(1)
uniformly.
P
√
The linear experiment has the sufficient observation Si + σZ/ qi where qi = n−1 j̸=i b2j . Its
P
2
optimal row risk is the scalar mean conditional variance times n−1 j ∈U
/ bj . Both factors converge
in mean to M (a) and 1/3 respectively, by boundedness and continuity of bounded uniform prior
Gaussian regression. Continuity follows by writing the prior as an times a fixed uniform variable
and using dominated convergence in the posterior mean formula and then in its risk. Consequently
the additional lower bound is
nw{M (a)/3 + o(1)}.
(15)
Upper bound. Use the anchors in (10) and only measurements to H c for each i ∈ H. Put
P
b̃j = 2(1/2 − X̃j ) and q = n−1 j∈H c b̃2j . If q ≥ 1/6 form
1 X
Ti = √
b̃j {Yij − (1/2 − X̃j )2 }.
q n j∈H c
Use the posterior mean for the uniform prior of width an with Gaussian noise variance σ 2 /q at Ti .
Otherwise use zero. Call this estimate Sbi .

12


Lluis Eriksson

Graph localization on an interval

√
Predict cross distances by squaring differences between 1/2 + Sbi / n and the anchors. On good
√
words and the end gap event, |H| = O( n) and all Si in H are bounded. The O(log n) extra
√
rows in H \ U thus cost o( n) in expectation. Indeed the squared error per row is bounded by a
constant times one plus the sum of squared anchor errors. Within H simply return zero, at total
cost O(1/n). Clip final estimates as before on all inputs.
For true centre rows, q → 1/3 in probability. On q ≥ 1/6, conditionally on the positions and
the anchors, the statistic equals
)
(
√
Si + σZi′ / q + O n−1/2 + ∥X̃ − X∥H c

with standard normal Zi′ from fresh edges. This follows by Cauchy Schwarz in (14). The error
is uniform over the rows. The Gaussian posterior mean is uniformly Lipschitz here since its
derivative is the posterior variance times q/σ 2 . The prior conditional on outside positions and
centre membership is still uniform, also after the orientation chosen from the graph. The choices
of H and of the anchors do not use the internal coordinates. Thus the scalar mean squared
√
errors give M (a) + o(1) on average when weighted by |U |/ n, in the sense that their sum is
√
nwM (a) + o( n). This follows also for a = 0 by boundedness. The contribution from q < 1/6 is
√
negligible by boundedness and |H| = O( n) on the good event.
Replacing the anchors by the true outer positions in the final predictions costs o(1) in mean
P
squared norm per row by (10). Linearizing in the centre error now gives the factor n−1 j∈H c b2j →
√
1/3 exactly as in the lower bound. Thus (15) is attained up to o( n). Together with (9) this
proves (1) in the bounded window.

9 A wider centre
√
Suppose an = n w → ∞. We prove that the optimal total squared loss is (1 + o(1))nwσ 2 . This
suffices since M (a) → 3σ 2 as a → ∞. Indeed the scalar posterior is a normal of variance 3σ 2
truncated at the prior endpoints. With probability tending to one the observation is far from both
endpoints, giving the lower limit by nonnegativity. The observation itself gives the upper bound.
Converse. Give the observer the set U and the positions outside. Further split the centre into
kn equal intervals of length b = w/kn , revealing interval membership, where kn → ∞ so slowly
√
that b n → ∞. The remaining coordinates are independent uniforms on their own intervals. Let
p use the midpoints there and exact positions elsewhere. Let B be the full distance derivative at
p with columns for U alone. Every row that can change is observed.

13


Lluis Eriksson

Graph localization on an interval

With probability tending to one |U | ∼ nw and the design has uniform cumulative limit. Hence
B T B/n is bounded below on displacements whose sum is zero, by the parts argument in Lemma 3.
This spectral assertion is measurable from the oracle design. Use fields Vi = hi ϕi (Xi ) for i ∈ U ,
zero elsewhere. Take ϕi equal to one except for linear ramps to zero on the two end fractions ϵn
of its interval, rescaled to have mean one. Choose ϵn ↓ 0 with nb2 ϵn → ∞. Then
E(ϕi − 1)2 = O(ϵn ),

E(ϕ′i )2 = O(1/(b2 ϵn )) = o(n).

The mean derivative vanishes. The mean derivative of the target along the field is exactly Bh,
by symmetry about the midpoints and independence. Using the full nonlinear target in the
integration by parts of Section 7, the divergence costs o(n)∥h∥2 . The likelihood contribution is
bounded by
√
(
)2
√
σ −2 ∥Bh∥ + O( n)(b + ϵn )∥h∥
by the derivative norm estimates there. Restrict the score to the subspace of sum zero. Its
information is at most (1 + o(1))B T B/σ 2 there. Thus the total risk is at least (1 − o(1))σ 2 (|U | − 1)
on the good designs. Averaging proves the converse.
Attainment when the outside has positive limiting length. Pass to a subsequence on
which w converges. First suppose its limit is less than one. The order and spacing arguments in
Section 3 still apply outside H. There is just one list on (0, 1 − r), with multiplicity two, and the
proof for this case uses only that 1 − r stays bounded below. Formula (8) on H c still gives total
√
risk O( n) and a position estimate z with
E∥z − X − ē1∥2 = O(n−1/2 ).

(16)

Here and in (16) work on good words before clipping. To justify this use without a uniform limit
on the full interval, each of the two outer intervals is a clique. Split each into a fixed number of
equal parts as in the trace lemma. The parts on the inner ends have a complete join of positive
length with distances bounded below. Indeed the gap w is less than r by 1 − r, and one may use
subintervals a fixed small distance back from the two ends. This gives the same spectral lower
√
bound off constants. The trace is O( n) by the sine bound after removing the constant direction.
The coupling, linearization and coercivity arguments are unchanged. In particular only outer
edges have been used.

14


Lluis Eriksson

Graph localization on an interval

To estimate distances incident to H, split their Gaussian data into two independent observations
√
√
conditionally on the sample. Add σ log n Z ∗ to the first copy and subtract σZ ∗ / log n from the
second with the same fresh standard normal on each edge. The second variance is (1 + o(1))σ 2 .
This randomization can be averaged out under squared loss.
Make provisional positions p using the proxy means on H c . For i ∈ H use the first copy to
estimate its position from two groups of outer anchors with separated mean positions. For instance
(1)
take the left and right copies. Subtract the group averages of Yij − p2j and divide by −2 times
the difference of the group averages of pj . Clip to [0, 1]. With probability 1 − O(n−8 ),
√
max |pi − Xi | = O(log n/ n).
i

Indeed the outer means have this accuracy by uniform order statistic tails and the rank estimate.
The two groups have linear size and their means stay separated. The added noise obeys the bound
by Gaussian tails. On exceptional inputs use bounded final outputs.
Let BH , BO be the derivatives at these provisional positions for rows incident to H, with
columns respectively in H and outside. For these rows predict
F (p) + BO (z − pO ) + Π{Y (2) − F (p) − BO (z − pO )},

Π = orthogonal projection onto im BH .
(17)
Here O = H c and F uses just the indicated rows. Conditional on the sample and first stage data
the noise contributes at most (1 + o(1))σ 2 |H| in expected squared norm. Outside the projection,
the unknown shift in (16) disappears because BO 1 = −BH 1. The remaining squared error from
√
the anchors is O( n) in expectation by (16), and the nonlinear remainder costs O(log4 n) by the
√
provisional accuracy. Neither affects the leading term since nw ≫ n. The outer predictions
√
already cost O( n), and E|H| = nw + O(log n). This proves attainment in this case.

Attainment as w → 1. Now |H| = n − o(n) with overwhelming probability. Split the data on
all edges as above. We give details of a provisional estimate to cover even the complete graph,
where the order is absent. On H use the negative of one half the first distance matrix with
rows and columns centred, using zero diagonal. It equals xxT + E, where x is the centred true
coordinate vector on H. With probability 1 − O(n−8 ), ∥x∥2 ≍ n by empirical convergence and
√
∥E∥ = O( n log n). For the latter bound, before centring each unit quadratic form has Gaussian
variance O(log n). Take a union bound on a 1/4 net of size at most 9n and use the net bound for
the norm.

15


Lluis Eriksson

Graph localization on an interval

Let u be a top unit eigenvector with sign aligned to x for analysis, and λ the top eigenvalue.
The perturbation of λ is at most ∥E∥ by the variational
formula. Projecting the eigenvector
p
equation perpendicular to x gives ∥u − x/∥x∥∥ = O( log n/n). In that same equation,
√

Ex
E(u − x/∥x∥)
xT u
√
+
.
λu = x √ + √
λ
λ∥x∥
λ

p
√
The first coefficient differs from one by O( log n/n). The middle term is O(log n/ n) uniformly
in coordinates by Gaussian
tails conditional on X. The last obeys this bound even in Euclidean
√
√
norm. Thus pH = λ u is accurate to O(log n/ n) in maximum norm up to a common translation
and reflection. Use the same coordinate system to fit any remaining points from first copy edges
to H using the two groups above and below the median of pH . They have separated means and
their incident noises are independent of this split. The preceding accuracy therefore holds on the
whole sample.

With all columns free let B be the full derivative at p and A its edge restriction. The estimate
F (p) + B(AT A)† AT (Y (2) − FG (p))
uses the inverse on the orthogonal complement of constants and zero on constants. By the same
spectral bound B T B dominates cn there. Missing rows contribute o(n) in squared operator norm,
since all their endpoints are among o(n) labels outside H. Hence B T B ⪯ (1 + o(1))AT A. The noise
costs at most (1 + o(1))nσ 2 by taking the trace on this complement. The first order displacement
is fitted exactly in the absence of noise. The squared norm cost of both remainders is O(log4 n)
by the uniform accuracy and bounded prediction operator. Clip final predictions and return zero
if a required fit is undefined. This finishes the case w → 1.
√
Every sequence with r ≥ r0 has a subsequence on which w converges and n w has a limit in
[0, ∞]. The arguments apply on each such subsequence, passing also to one side of 1/2. Division
( )
by n2 proves the uniform claim in Theorem 1.
□
√
Scale of the transition. At r = (1 + a/ n)/2 for fixed a > 0, the extra coefficient in n3/2 Rn
is 2aM (a)/3. As a ↓ 0, M (a) ∼ a2 /12 by rescaling the prior to unit width in the posterior mean
formula. Thus the onset is cubic, with coefficient 1/18. The loss eventually grows linearly in
a with asymptotic ratio 2σ 2 to a. Increasing the radius changes the mask itself, so there is no
nesting of experiments that would force risk to decrease.

16


Lluis Eriksson

Graph localization on an interval

10 The value of the measurements
Let RnG denote the same risk with only the graph observed. For fixed r ≤ 1/2, define a kernel on
physical positions. If x, y have remainders t, u in the same interval I = (a, a + b) set
1
K(x, y) =
mI

(

(t − a)(u − a)
min(t − a, u − a) −
.
b
)

Set it to zero otherwise.
Proposition 1. For fixed 0 < r ≤ 1/2,
lim nRnG = 4

Z 1Z 1
0

(x − y)2 {K(x, x) + K(y, y) − 2K(x, y)} dx dy.

0

At r = 1/2 this equals 7/240. For fixed r > 1/2,
lim RnG =

w3 (1 − w3 ) w5 (1 − w) 7w6
+
+
.
18
90
180

Proof. For the first limit reveal the exact word. Conditional on it the linearized target has mean
F (p) and error covariance BCB T . The nonlinear remainder has bounded root mean square norm
as in Section 6. On good words nCij = K(pi , pj ) + o(1) uniformly, including the diagonal, by (3).
The normalized trace gives the displayed integral by empirical convergence since the bounded
kernel is continuous away from finitely many cuts. This lower bound is attained by F (p′ ) from
the graph alone, since the mean discrepancy is uniformly O(log n/n) in coordinates. At one half,
summing over the four combinations of lifts reduces the integral to
Z 1/2

2

(1/2 − t)(16t2 + 2)t(1 − 2t) dt/2 = 7/240.

0

For the second limit reveal all outside positions and U . The centre variables remain independent
uniforms. For one centre point and an outside point x, the conditional variance of the squared
distance is
w2 (x − 1/2)2 /3 + w4 /180.
For two centre points it is 7w4 /180 by the second and fourth moments of their difference. Integrating
gives the stated polynomial. Conversely, use H for U and estimate outside positions in the chosen
orientation by their overall ranks divided by n, sorting twins arbitrarily. For r < 1 the order
argument of Section 3 applies, outside twins have width O(log n/n), and empirical convergence
gives vanishing maximum error there. Plugging into the conditional means attains the limit
because |H \ U |/n → 0. For r = 1 the unconditional mean suffices.

17


Lluis Eriksson

Graph localization on an interval

11 Context and scope
Montanari’s problem [1] specifies a uniform spatial sample, a distance cutoff, noisy squared
distances on the resulting graph and the goal of recovering all squared distances. It leaves the
noise law and loss open. Theorem 1 gives a sharp answer in one dimension for an interval with
independent Gaussian errors under average squared loss. Rescaling any interval of length L divides
the radius by L and the noise scale by L2 , and multiplies the resulting risk by L4 .
Javanmard and Montanari [2] study localization with bounded errors through semidefinite
programming. Their performance bounds for that procedure use a different noise criterion. Dani,
Díaz, Hayes and Moore [3] study recovery from adjacency with a geometric displacement objective.
Work on line embeddings by Janssen and Smith [4] and Janssen, Lin and Smith [5] distinguishes
ordering from estimation of the positions. Our use of a spatial order is consistent with that
distinction. Even exact knowledge of the spatial order would leave fluctuations in the gaps. The
additional order used here pools remainders from several parts of the interval. Its conditional
covariance and the derivative of the noisy observation map together determine the constant.
The results concern the random design risk, averaged over the points as well as the observations.
They give no worst case guarantee for fixed clouds. Nor do the estimates here cover radii tending
to zero, unknown radii, higher dimensions or general noise. At shrinking radii both the number of
folds and the inverse of the spectral bound used for prediction can grow. In higher dimensions
there need not be a common spatial order at all.

Sources
[1] A. Montanari. Graph localization, Problem 1.3. AIM Problem Lists, Connecting communities
via the block model, May 2017.
[2] A. Javanmard and A. Montanari. Localization from incomplete noisy distance measurements.
Foundations of Computational Mathematics, arXiv:1103.1417.
[3] V. Dani, J. Díaz, T. P. Hayes and C. Moore. Reconstruction of random geometric graphs:
Breaking the Ω(r) distortion barrier. arXiv:2107.14323.
[4] J. Janssen and A. Smith. Reconstruction of line embeddings of graphons. Electronic Journal
of Statistics 16 (2022), 331 to 407.
[5] J. Janssen, N. Lin and A. Smith. Convergence rates of ordering, testing and estimation
procedures for graphons with fast boundary decay rates. arXiv:2605.27172 (2026).

18

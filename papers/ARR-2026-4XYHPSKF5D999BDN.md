# Coarse universality for graphs with Property A

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4XYHPSKF5D999BDN/](https://airr.science/papers/ARR-2026-4XYHPSKF5D999BDN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4XYHPSKF5D999BDN/ARR-2026-4XYHPSKF5D999BDN-v1.pdf](https://airr.science/papers/ARR-2026-4XYHPSKF5D999BDN/ARR-2026-4XYHPSKF5D999BDN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4XYHPSKF5D999BDN` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave97
- **AIRR-RATING-1.4 Screening:** 7.42/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264xyhpskf5d999bdn.v1](https://n2t.net/ark:/77985/a1arr20264xyhpskf5d999bdn.v1)

## How to Cite

> Lluis Eriksson (2026). Coarse universality for graphs with Property A. AIRR.SCIENCE, ARR-2026-4XYHPSKF5D999BDN (v1). https://airr.science/papers/ARR-2026-4XYHPSKF5D999BDN/

```bibtex
@article{arr_2026_4xyhpskf5d999bdn,
  author  = {Lluis Eriksson},
  title   = {{Coarse universality for graphs with Property A}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4XYHPSKF5D999BDN (v1)},
  url     = {https://airr.science/papers/ARR-2026-4XYHPSKF5D999BDN/},
}
```

## Abstract

0.8pt. Given countably many spaces of bounded geometry, we construct one connected graph of maximum degree three, asymptotic dimension one and uniform subexponential growth that coarsely embeds into none of them. This answers Braga's question about Property A. We also determine how much subdivision restores universality for arbitrary finite graphs of maximum degree three attached successively to a ray. If the host has at most (Cr^a) points in every ball of radius r 1, where 0<a 1, the threshold for blocks of order at most n is edge length (n)^1/a. At this scale the optimal universal compression is t^1/(1+a). A single graph of asymptotic dimension one attains this bound. A countable family of hosts cannot improve its order, even with separate controls for each embedding.

## Full Text

AIRR.SCIENCE · ARR-2026-4XYHPSKF5D999BDN v1 [Mathematics] 19 Dec 2026

METRIC GEOMETRY

Coarse universality for graphs
with Property A
Lluis Eriksson

Abstract. Given countably many spaces of bounded geometry, we construct one connected
graph of maximum degree three, asymptotic dimension one and uniform subexponential
growth that coarsely embeds into none of them. This answers Braga’s question about Property
A. We also determine how much subdivision restores universality for arbitrary finite graphs
of maximum degree three attached successively to a ray. If the host has at most exp(Cr a )
points in every ball of radius r ≥ 1, where 0 < a ≤ 1, the threshold for blocks of order at
most n is edge length (log n)1/a . At this scale the optimal universal compression is t1/(1+a) . A
single graph of asymptotic dimension one attains this bound. A countable family of hosts
cannot improve its order, even with separate controls for each embedding.

1 The universality question
Can a single bounded geometry space with Property A contain a coarse copy of every bounded
geometry space with Property A? This is the second part of Bruno de Mendonça Braga’s
Problem 2.5 at the AIM workshop on metric embeddings [1]. Even allowing arbitrary bounded
geometry targets leaves the answer negative.
Theorem 1. For every countable family of bounded geometry metric spaces there is a connected

subcubic graph X of asymptotic dimension one and uniform subexponential growth admitting no
coarse embedding into any member. One may require | BX ( x, r )| ≤ exp(Cϵ r1/2+ϵ ) simultaneously for
all ϵ > 0 and all r ≥ 1.
The unrestricted negative answer in the first part already follows from Petrunin’s Theorem
15 [2], by taking nets and graphs at integer scales. The point here is control of the source.
It has Property A and can be chosen from a single family fixed before the targets are
specified. Theorem 5 even realizes inclusion modulo finite sets inside this family under
coarse embeddability. Theorem 9 preserves this order while making every finite distance
pattern common to all examples.
The quantitative problem is delicate in the other direction. Encoding an edge by a route
through binary trees controls the degrees but can create shortcuts between distant vertices.
We use a Euclidean approximation of each block to control these shortcuts. A converse uses
many independent matchings at a fixed set of centres. For general
bounded degree hosts it
√
forces, at logarithmic subdivision, the precise loss from t to t.

1


Coarse universality for graphs with Property A

Lluis Eriksson

2 A threshold and the best compression
Use graph distance on vertices. A map f is a coarse embedding if for each t the image
distances of pairs at distance at most t are bounded and
ρ f (t) = inf{d( f x, f y) : d( x, y) ≥ t} −→ ∞.
On connected graphs the first condition is equivalent to being Lipschitz. A regular map here is
Lipschitz with uniformly bounded point fibres. A coarse embedding of a connected bounded
degree graph is regular, since each fibre has bounded diameter. On discrete targets with
uniformly bounded ball sizes this agrees with the version using preimages of unit balls [3].
Write βY (r ) = supy | BY (y, r )| for closed balls. We work first with targets for which βY (r )
is finite at every radius. More generally bounded geometry may mean the existence of
a net of this kind at bounded distance from every point. Projection to that net changes
distances by a bounded additive amount, preserving coarse embeddability. A nonempty
net is countable by exhaustion by balls. For growth constraints we impose them on the net.
Uniform subexponential growth means log βY (r ) = o (r ). Logs in estimates are to base two.
The family. Fix positive integers Ln , n ≥ 2. At vertex n of a ray starting at 0, attach by a path
of length Ln a finite rooted connected simple subcubic graph Gn with at most n vertices and
root degree at most two, after replacing every edge of Gn by a path of length Ln . All interiors
are disjoint. The choices of Gn are independent, and a single vertex is allowed. Write X ( L)
for all resulting graphs. The order bound precedes subdivision.
Theorem 2. Let 0 < a ≤ 1. There exists a single host with log βY (r ) ≤ Cr a for r ≥ 1 admitting

coarse embeddings of all members of X ( L) if and only if
inf Lna / log n > 0.

n ≥2

(1)

If this fails, one member has no regular map to any of a prescribed countable family of such discrete
targets, each with its own constant. If it holds, the host can be a connected subcubic graph of asymptotic
dimension one. There are uniform constants c, C ′ > 0 and injective maps into it satisfying
c d( x, y)1/(1+a) ≤ d( f x, f y) ≤ C ′ d( x, y).

(2)

If Ln ≍ (log n)1/a , for every countable family of these targets some X ∈ X ( L) satisfies ρ f (t) =
O f (t1/(1+a) ) for every Lipschitz map from X to any member, for all sufficiently large t.
The upper estimate on ρ f for a general metric target follows by projection as well. A host
of bounded geometry alone may have arbitrarily fast growth, but a connected graph with a
Lipschitz map sees only a single scale of that host. This observation will let us use a = 1 for
Theorem 1.

2


Coarse universality for graphs with Property A

Lluis Eriksson

3 Keeping the source small
The following observation applies twice, including to a host whose branching vertices need
not become widely separated.
Lemma 3. Start with a forest and add paths with ends in the forest and fresh disjoint interiors.

Suppose only finitely many added paths have length below any given bound. If the result is connected,
unbounded and of bounded degree, its asymptotic dimension is one and it has Property A.
Proof. Fix an integer R ≥ 1. We give two colours so that components formed by steps of

length at most R within one colour have uniformly bounded diameter. First omit the added
paths of length below 8R. Take a root in each tree. Colour vertices by the parity of the depth
divided by 2R and rounded down. Within a tree, steps of one colour stay in one band of
depths, say starting at b. Their endpoints have a common ancestor at depth max(0, b − R),
as follows by following their tree geodesic. That ancestor is fixed throughout a component,
which thus has diameter at most 6R.
On each remaining path colour the first R interior vertices at either end like that end. Divide
the remaining interval into consecutive runs of lengths from R to 2R, alternating colours,
starting with the opposite colour to the first end. The final run may merge with the last end
run. Such division is possible by adding a remainder to one full run. Each end run has length
at most 3R and they stay separated by at least R vertices. A step of length at most R leaving a
path interior through an endpoint can start only in its end run. Projecting such runs to their
respective ends takes steps between different runs via the forest to tree steps of length at most
R. No such step traverses a whole added path. Thus each component meeting the forest has
diameter at most 12R, and internal runs cannot jump a run of the other colour. Restoring the
finitely many omitted paths with arbitrary colours affects only finitely many components, by
bounded degree. Connectedness and unboundedness rule out dimension zero.
For completeness, Property A asks for probability vectors ξ x with uniformly bounded
support radii about x and arbitrarily small variation in ℓ1 on pairs at any prescribed bounded
distance. At scale 6s, take the monochromatic components U just constructed. Give one
representative of U weight max(0, 2s − d( x, U )) at x. At most two weights are positive and
their sum is at least 2s. Normalizing gives support radius bounded by 2s plus the diameter
bound. The unnormalized vectors differ in norm by at most 4d( x, y), so after normalization
the difference is at most 4d( x, y)/s. Let s grow.
In particular every member of X ( L) has these properties when Ln → ∞. Use the ray, the
attaching paths and isolated original vertices as forest. Inside a block, a ball of radius r ≥ 1
has size at most
C (1 + r ) min{n, 2 r/Ln +3 }.
Indeed, from an interior point one can start at either adjacent original vertex, reach only that
many original vertices up to a constant by subcubic branching, and visit at most O(1 + r )
points per incident path. The block containing the centre and at most 2r + 1 others contribute,
with at most O((1 + r )2 ) additional points on the ray and attachments.

3


Coarse universality for graphs with Property A

Lluis Eriksson

4 Counting at the centres
Let m ≥ 1, D = 2h with h ≥ 0. Use 3m centres in path order, first m left and then 2m right.
Join each centre by one edge to the root of its own complete binary tree of height h. Label
its leaves by 1, . . . , D. A message is a list of D injections σj : {1, . . . , m} → {1, . . . , 2m}. Join
leaf j at left centre i to leaf j at right centre σj (i ). This graph is simple and subcubic with 6mD
vertices. It is rooted at the first centre. After subdivision to length L, consecutive centres are
within L, and all prescribed pairs of centres are within PL, where P = 2h + 3.

L1

L2

R1

R2

R3

R4

Figure 1. The two rows (3, 1) and (2, 4) on six centres. Every drawn edge represents L steps. The

number of rows can grow without increasing the distances along the path of centres.

Lemma 4. Suppose every message admits a tuple of centre images in a metric space Y, with the first

image in a set of size A, consecutive distances at most KL and prescribed distances at most KPL.
Suppose each left image has at most Q right indices within KPL, counting repeated images with
multiplicity. With B = βY (KL),
mmD ≤ A B3m−1 QmD .
(3)
Even without coverage of every message, the right side bounds the number meeting these conditions.
Proof. There are at least m choices at each successive entry of an injection. Recording the
centres in order gives at most AB3m−1 tuples. Fix one tuple that occurs. Each of the mD
entries must be chosen from a list of at most Q indices determined by that tuple. Dropping
the injectivity restrictions only increases this bound. This counts labelled messages, so no
division by a number of labellings is needed.

Two ways to bound the number of choices. In both applications Y has uniformly finite
balls. For a given tuple count indices, even when several centres coincide in the target. For
maps of fibre size at most M one can take MβY (KPL). If instead every pair of centres at
source distance at least qL has image distance greater than KPL, one can take 3 · 2q for positive
integer q. Indeed such a list is contained in a ball of radius q in the original subcubic graph,
using any one realization of the tuple. Subdivision multiplies original distances by L and the
single attachment creates no shortcut.

4


Coarse universality for graphs with Property A

Lluis Eriksson

5 Obstructions and the order of the examples
Suppose (1) fails. Use indices tending to infinity along which Lna = o (log n). For one nonempty
target take a basepoint o, positive integer bounds K, M for the Lipschitz constant and fibre
size, and allow the image of the ray origin to be within K of o. Set D = 1, m = ⌊n/6⌋ and
L = Ln . The first centre lies in the ball of radius K (1 + n + L) around o. Thus for a target as in
Theorem 2,

log A = OK (n),
log B = o (log n),
log MβY (3KL) = o (log n)
where constants may depend on the target. These bounds violate (3) for all sufficiently large
indices in the subsequence. Choose a failing block for each target and each pair of bounds
in turn, always at a fresh index. Fill all unused positions by single vertices. This proves the
negative assertion in Theorem 2.
Proof of Theorem 1. For every target net and each positive integer k join distinct points at
distance at most k. Each connected component is a bounded degree graph, hence has at most
exponential ball growth. There are countably many such components over all nets and scales.
A coarse embedding of a connected subcubic graph, projected to the net, would give a regular
map to one component by choosing k to bound image distances along edges.
Apply the preceding obstruction with a = 1 and


log n
Ln =
.
log(2 + log n)
Then Ln → ∞, so Lemma 3 applies. For 0 < δ < 1, Ln ≳δ (log n)1−δ . Writing u = log n, the
block estimate of Section 3 controls the log of its ball size by Oδ (log(2 + r ) + min{u, r/u1−δ }).
Splitting at u = r1/(2−δ) gives Oδ (r1/(2−δ) ), even after summing over the blocks met. Taking δ
small proves the claim.
Theorem 5. For the same L there are graphs XS ∈ X ( L) indexed by S ⊆ N such that a regular map

XS → XT exists exactly when S \ T is finite. The same holds for coarse embeddings.
Proof. At stage j test against the 2 j−1 graphs obtained by retaining any subset of the previous

special blocks, all other slots trivial. Use the ray origin as basepoint, K = M = j and the
uniform subcubic bound Q = 3j · 23jL for right indices. With D = 1 the counting argument
above still works after multiplying the right side of (3) by 2 j−1 for fixed j. Choose a large slot
n j and one block excluding all those centre tuples.
Choose the next special slot beyond j(1 + n j + 3mL) with m = ⌊n j /6⌋, L = Ln j . Indeed
the first image lies within j(1 + n j + L) of the target origin, and the remaining 3m − 1 steps
cost at most jL each. Future attachments cannot affect this ball or shorten distances among
its points. Retain the chosen blocks at stages j ∈ S, taking N = {1, 2, . . .}. Infinitely many
j ∈ S \ T exclude any regular map. In the other direction collapse the finitely many extra
blocks to their roots, then include isometrically. Distances change by a bounded amount.

5


Coarse universality for graphs with Property A

Lluis Eriksson

6 An upper bound on every compression function
We now assume Ln ≍ (log n)1/a . The previous fibre bound is ineffective here. Indeed
βY (KPLn ) could already exceed the number of labels. We control the list size by separation in
the source and use many matchings to overcome a large Lipschitz constant.
Fix Y, o, K as before, omitting the fibre constraint. For each fixed D = 2h set m = ⌊n/(6D )⌋,
L = Ln , and take q = ⌊(log m)/4⌋. For large n we have
log A = OK (n),

log B ≤ b log n,

log(3 · 2q ) ≤ 12 log m.

Here b depends on Y, K, a, L• but is independent of D because consecutive centres remain
adjacent before subdivision. If every message had a map separating all centre pairs at distances
at least qL to more than KPL, then Lemma 4 would give
1
2 mD log m ≤ OK ( n ) + 3mb log n.

Choose D > 6b and then let n grow. Dividing by m log n gives a contradiction. Thus for every
large n a block can be chosen forcing
ρ f (qL) ≤ K (2h + 3) L

(4)

for every such map, regardless of the other blocks. Indeed the counting argument only needs
the position and distance constraints at its centres.
Enumerate the countably many tests (Y, o, K ) with one basepoint per nonempty target. At
each integer j ≥ 1 give test i ≤ j the slot n = 2 j + i. Use its failing block whenever available.
These slots are distinct and all remaining slots can be trivial. For a fixed test this gives, for
all large j, arguments qL ≍ j1+1/a in (4), with right side O( j1/a ). For every sufficiently large t
take j the least integer with c0 j1+1/a ≥ t, using a lower comparison constant c0 for this test.
Monotonicity of ρ f gives
ρ f (t) ≲ f t1/(1+a) .
Every Lipschitz map is covered by some test. This proves sharpness in Theorem 2, subject to
the construction below.
A distribution independent of the target. The same conclusion holds almost surely against
each fixed countable family for one law on X ( L). Assign the slot 2 j + i to h = i − 1 instead
of a test. Use a uniform random message of that height whenever m ≥ 1, independently
between slots, and trivial blocks elsewhere. For each fixed test choose D > 6b as above. The
fraction of messages allowing the separated tuples is at most
AB3m−1 (3 · 2q )mD /mmD ≤ 2−cm log m
for large n and some c > 0, by the same strict inequality. This is summable along its slots.
Almost surely all sufficiently late slots of that height force (4). Intersect these events over the
tests. The exceptional set can depend on the target family.

6


Coarse universality for graphs with Property A

Lluis Eriksson

7 A finite graph for routing
We give the Euclidean input for completeness. It combines Bourgain’s embedding with
dimension reduction by Johnson and Lindenstrauss [4, 5]. Constants in the next two lemmas
are absolute.
Lemma 6. Put k = ⌈log(2n)⌉. Any metric space V of size at most n embeds into R p , p = ⌈Ck ⌉, by

a map F with
d( x, y)/(Ck) ≤ ∥ F ( x ) − F (y)∥2 ≤ d( x, y).
Proof. For 0 ≤ j < k include each point independently in S j with probability 2−( j+1) . Map x

to the direct sum of the random variables d( x, S j ) in their probability L2 spaces, taking zero
√
when S j is empty. This costs at most k in Lipschitz constant.
Fix two points at distance b > 0. Let r j be the smaller of b/3 and the least radius of a
closed ball at either point containing 2 j points, using infinity if necessary. Then r0 = 0 and
rk = b/3. Whenever r j+1 > r j , a closed ball of radius r j at one point has at least 2 j points,
and the open ball of radius r j+1 at the other has fewer than 2 j+1 . These balls are disjoint.
The probability of hitting the former and missing the latter is at least (1 − e−1/2 )/4, since
(1 − 1/s)s ≥ 1/4 for s ≥ 2. The squared norm of the difference is therefore at least a constant
times ∑ j (r j+1 − r j )2 ≥ b2 /(9k ).
On the finite span use a matrix with independent centred normal entries of variance
1/p. The squared length ratio for a fixed nonzero difference has law Z/p for Z a sum of p
independent squared standard normals. Markov’s inequality and EeuZ = (1 − 2u)− p/2 at u =
1/4 and u = −1/2 bound the probability of leaving [1/2, 2] by (2/e) p/2 + (e1/2 /2) p/2 . For
large absolute C the union bound over pairs is less than one. Rescaling gives the assertion.
Lemma 7. There is a finite connected rooted graph Un with β Un (s) ≤ n(1 + 32s) p for s ≥ 1. Each

allowed Gn has a root preserving injection ϕ sending edges to edges and satisfying dGn (u, v) ≤
C1 k dUn (ϕu, ϕv).
Proof. Take a maximal 1/8 separated set including zero in the closed Euclidean ball of radius

n. Make n labelled copies of every site, root at the first copy of zero and join distinct copies
whose sites are at distance at most two. Following a segment to zero in steps of length at most
one and rounding proves connectivity. Balls of graph radius s lie over a Euclidean ball of
radius 2s, so packing balls of radius 1/16 gives the stated bound. Translate F to send the root
to zero, round to sites and give distinct labels. Edges survive. For distinct images at graph
distance s ≥ 1 the original Euclidean distance is at most 2s + 1/4. Apply Lemma 6.

7


Coarse universality for graphs with Property A

Lluis Eriksson

8 Building the common host
Assume (1). In slot n use U = Un , L = Ln , k as above. Its maximum degree ∆ is at most n 33 p .
Define
h = ⌈log(3∆)⌉, s = ⌈ L/(h + 1)⌉, H = (h + 1)s, W = 2H + L.
Thus h + 1 = O(k), L ≤ H < L + h + 1 and W ≤ C2 L with C2 independent of the slot, since
k = O ( L a ).
Replace each vertex of U by a centre with three ports, except for two ports at its root. A
port consists of a full binary tree of height h joined to the centre by one edge, all these edges
including the joining edge replaced by paths of length s. For every edge of U and every pair
of ports at its endpoints, put a bridge of length L between a leaf in each port. Use a fresh leaf
for every incidence. There are enough since each port needs at most 3∆ leaves. Attach the
root centre to vertex n of a new ray by a path of length L.
depth H

depth H
bridge L

W = 2H + L
Figure 2. One port at each of two centres. The selected route uses one branch in each port. Other

leaves can lead to different centres. Distinct edges used at a common centre must take distinct ports.

The resulting host is connected, subcubic and independent of all Gn . Removing the bridges
with their interiors leaves a forest. Since Ln tends to infinity, Lemma 3 gives asymptotic
dimension one.
Selecting the routes. Send original vertices to the centres given by ϕ from Lemma 7. At
each selected centre assign distinct ports to the incident edges of Gn . Take the bridge for the
assigned pair, including its branches, to realize each edge by a path of length W. Routes
have disjoint interiors. Along a subdivided edge map position i to position ⌊iW/L⌋ with
either orientation fixed. Gaps are between one and ⌈W/L⌉. Use the identity along the ray
and attaching paths. This defines an injection with uniform Lipschitz constant. The ambient
distance still has to be estimated since the host contains all the unselected bridges.
Size of the construction. A set of sites has size at most (1 + 16n) p by packing inside the
Euclidean ball of radius n + 1/16. Charge each bridge to just one end. The number of vertices
allocated to one centre, including these charges, is at most C2h (1 + L) since s ≤ L. Thus the
entire host block has size at most
2

(1 + L) 2O((log n) ) .
At critical length this is much smaller than the mm labelled choices already present in Section
4 with D = 1 and m = ⌊n/6⌋. The construction reuses centres across different inputs.

8


Coarse universality for graphs with Property A

Lluis Eriksson

9 Shortcuts and growth
Consider points in a single subdivided block. Write t for their source distance and r for the
distance in the host. A shortest path can stay inside this block of the host, since there is just
one attachment. We claim
r ≥ min(t, L).
(5)
Suppose r < L. A geodesic between the two images cannot traverse a full unused bridge.
Its endpoints are on selected routes, so it cannot use part of an unused bridge either. Within
any centre tree the selected branches form a connected subtree if present. This is where the
distinct ports matter. Each chosen branch runs all the way to its centre, and there is at most
one chosen branch per port. An excursion into the other branches must return to the same
vertex. Consequently the path stays on the selected subdivision. Distances there dominate t
by the gap bound, proving (5).
For two centres every change of vertex of U costs at least L along a bridge. Thus the original
distance after subdivision is at most C1 k times the host distance for selected centres. Moving
each endpoint to an incident centre costs at most L in the source and W in the host, so
t ≤ C1 k(r + 2W ) + 2L.
For r ≥ L this gives t ≲ kr ≲ L a r ≤ r1+a . For 0 < r < L, (5) gives the same conclusion
since r ≥ 1. Distances across blocks split additively at their roots and along the ray with its
attachments. As ∑ ri1+a ≤ (∑ ri )1+a , the bound holds globally. This proves (2).
Uniform ball estimates. For 1 ≤ r < L a ball in the block meets at most two centre trees.
The second is possible when starting inside a bridge. In a tree the number of vertices seen is
at most C (1 + r )2C(1+r/s) , by counting branch points along paths and the available lengths
on the links. A bridge contributes at most 2r + 1 vertices per end seen, plus an interval if
the ball starts on it. Hence the log of the size is O(log(2 + r ) + r/s), which is Oa (r a ) since
r/s ≤ r (h + 1)/L ≲ rL a−1 ≤ r a .
For r ≥ L project a path onto the successive vertices of U visited. Every tree reached
lies over a ball of radius 2 + r/L about an initial vertex, taking either end if starting on a
bridge. Charge incident bridges to those trees as well, adding the starting bridge separately if
necessary. A tree with its incident bridges has at most C (1 + L)2h+1 vertices since s ≤ L. By
Lemma 7 the log of the size is at most

C3 log(2 + L) + k log(2 + r/L) ≲a r a ,
using log(2 + x ) ≲a x a for x ≥ 1. The ray and attachments cost only a polynomial factor as in
Section 3. This completes the proof of Theorem 2.

9


Coarse universality for graphs with Property A

Lluis Eriksson

10 Consequences and comparison
Corollary 8. A single host of uniform subexponential growth admits coarse embeddings of the entire

family X ( L) exactly when Ln / log n → ∞. It can then be chosen connected, subcubic and of
asymptotic dimension one.
Proof. If the condition fails, take a subsequence with Ln = O(log n). The estimates in Section

5 with D = 1 still hold since log βY (CLn ) = o (log n) along this subsequence for every fixed
C, whether or not Ln tends to infinity. Hence there is no such host. Conversely use the
construction with a = 1. In slots tending to infinity we have k/L → 0, hence 1/s → 0. For
r < L the logarithmic ball bound of Section 9 divided by r is at most O(log(2 + r )/r + 1/s).
For r ≥ L it is at most O(log(2 + r )/r + k/L) since log(2 + x ) = O( x ) for x ≥ 1. Discarding
finitely many finite blocks and then letting their number grow proves uniform subexponential
growth.
For the larger class of all bounded geometry hosts, condition (1) with a = 1 is exact by the
component reduction of Section 5. At critical length a similar reduction preserves the sharp
upper bound on compression. To see this, project to the net and choose k so each edge maps
to a step in the k scale graph. The original image distance is bounded by k times that graph
distance plus a constant. Apply Section 6 simultaneously to all components at all integer
scales.
Examples. For all logarithmic comparisons in this table the estimates are up to positive
constant factors. The middle column gives a bound for the log of the host ball size. The last
column is the best universal compression for hosts subject to that bound.
Ln

log βY (r ) at most

Compression

⌈log n⌉
⌈(log n)3/2 ⌉
⌈(log n)2 ⌉

r
r2/3
r1/2

t1/2
t3/5
t2/3

Relation to earlier obstructions. Lehner’s Theorem 1.2 [6] rules out a countable bounded
degree graph containing all subcubic graphs as subgraphs. Petrov [7] gave a direct argument
using a path and matchings. Petrunin [2] handles regular maps into countably many targets.
The proof of Theorem 1 adapts precisely that counting idea, recording only original vertices
while lengthening all edges. The group result [8] uses additional symmetry of the targets
and produces finitely generated groups. Our sources need no homogeneity. Dranishnikov
and Zarichnyi [9] rule out a universal target of the same positive asymptotic dimension and
bounded geometry. Here the targets in Theorem 1 have no dimension restriction.

10


Coarse universality for graphs with Property A

Lluis Eriksson

11 Identical finite subspaces and distinct coarse types
Counting finite obstructions uses a restriction on the location of their images. Without it, even
perfect agreement on finite subspaces gives little information. Compare the finite universality
in Proposition 4.1 of Dranishnikov, Gong, Lafforgue and Yu [10].
Theorem 9. Given any countable family of bounded geometry spaces, there are connected subcubic

graphs ZS , S ⊆ N, with all the conclusions of Theorem 1 for that family, such that
1. every finite subspace of each ZS occurs isometrically in every ZT ,
2. a regular map ZS → ZT exists exactly when S \ T is finite, equivalently when a coarse embedding
exists.
Proof. Use the lengths of Theorem 1. Extend the ray backwards to a line. Its positive side

carries any member of X ( L), and its negative side will be identical for all choices. Enumerate
all pairs of a positive integer b and an allowed choice of the positive blocks through b, by
increasing b, up to rooted isomorphism. At step j the pair has b < j if we leave the first
negative position vacant and number the steps starting at two. Indeed every previous length
occurs at least once.
At position − j attach a copy of the segment from −b to b with all its attachments, using the
listed positive choices and the already constructed negative attachments. Join the free end at
−b of the copy to position − j by a path as long as the number of vertices in the copy. This
respects the degree bound. Every finite subset is contained in some such decorated segment.
Its copy is isometric because all exits are separate attachments to a line or an endpoint, and
none can shorten distances within the segment.
To check dimension at scale R, delete every original positive block with Ln < 8R in every
copy, retaining its root and attaching path. The deleted pieces hang at single vertices and have
uniformly bounded diameter for this R, since only finitely many n qualify. The remaining
graph consists of a forest with paths of length at least 8R added. Indeed the nested segments
are attached by single paths. Apply the colouring in Lemma 3 and pull it back under the
projection collapsing the deleted pieces. This projection is nonexpanding, moves points a
uniformly bounded distance at this scale and preserves distances on its image.
For growth, remove the interiors of joining paths of length greater than 2r, marking those
paths. A ball of radius r can meet at most one of the resulting pieces away from the long
paths. In that piece the outer line or segment has at most 2r + 1 visible attachment sites. Each
unmarked copy, with all descendants, and its joining path cost at most 4r vertices together.
Visible parts of marked paths, including a possible incoming path, cost O((1 + r )2 ) in total.
The positive side has the bound in Theorem 1. A ball wholly on a joining path also satisfies
that bound.
Run the proof of Theorem 5 on the positive side, with the fixed negative side included in
every test target. Before choosing n j reserve one new common slot defeating the jth external
test from Section 5, skipping it if there are no tests. Choose this slot beyond the preceding
exclusion radius and include it in all current targets. All later changes are outside that radius.
The same argument for the optional slots proves both directions, since all graphs retain the
common slots and the same negative side.

11


Coarse universality for graphs with Property A

Lluis Eriksson

12 Finite verification and scope
All infinite statements above follow from the proofs in the text. The accompanying Lean
development checks a finite obstruction with arbitrary natural number parameters. It uses
only Init.
Interface to the counting lemma. In Universality.lean, messages enumerates D rows of
m distinct indices from a pool of 2m, with indices starting at zero. Theorems message_valid,
message_unique and message_count verify row constraints, absence of repeated messages
and the lower bound. The lists of starts and next positions in walks represent the allowed
first images and the balls of radius KL. Given a tuple, the relation near holds on valid index
pairs whose images are within KPL. The list menu may depend on one witness message for
that tuple.
The theorem terminal_bound derives (3) under coverage, a bound on next positions and
a bound on the lists for valid witnesses. The theorem obstruction negates coverage for a
strict numerical gap. The theorem slot_radius bounds the entire walk in Theorem 5. The
final arithmetic lemmas check the exponent comparison, absorption of the errors in Section
9 and the power calculation for rational a. The formal development leaves the geometric
interpretation of the lists, the infinite selections, Property A, the Euclidean lemma and the
construction of the host to the paper.
Reproducible checks. The integer verifier constructs all 282 messages in four small
parameter sets. It separately enumerates 707 walks of five steps on five sites with holding
allowed, under four different list tests. It checks every pair in three finite routings. For
example, take the path on labels 0, . . . , 29, using site ⌊i/5⌋ for label i, and join all different
labels at site distance at most two. At L = 4 the host uses H = 8. In this case 4430 of 6786
pairs become strictly closer and the largest ratio of source distance to image distance is 14/5.
This illustrates why the local estimate (5) needs its cutoff.

References
[1] B. de Mendonça Braga. Problem 2.5 in Metric embeddings, American Institute of Mathematics,
workshop of July 2025.
[2] A. Petrunin. Tubed embeddings. Theorem 15. arXiv:2402.16195.
[3] D. Hume, J. M. Mackay and R. Tessera. Poincaré profiles of groups and spaces. arXiv:1707.02151.
[4] J. Bourgain. On Lipschitz embedding of finite metric spaces in Hilbert space. Israel Journal of
Mathematics 52 (1985), 46 to 52.
[5] W. B. Johnson and J. Lindenstrauss. Extensions of Lipschitz mappings into a Hilbert space.
Contemporary Mathematics 26 (1984), 189 to 206.
[6] F. Lehner. A note on classes of subgraphs of locally finite graphs. Journal of Combinatorial Theory B
161 (2023), 52 to 62. arXiv:2205.12824.
[7] F. Petrov. Answer to Universal graph. MathOverflow, question 462660, January 2024.
[8] Obstructions to coarse universality for finitely generated groups. Preprint, July 2026. arXiv:2607.00963.
[9] A. Dranishnikov and M. Zarichnyi. Universal spaces for asymptotic dimension. Theorem 3.15.
arXiv:math/0211069.
[10] A. N. Dranishnikov, G. Gong, V. Lafforgue and G. Yu. Uniform embeddings into Hilbert space
and a question of Gromov. Canadian Mathematical Bulletin 45 (2002), 60 to 70.

12

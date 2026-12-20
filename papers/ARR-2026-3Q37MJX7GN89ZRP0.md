# The barbell conjecture for the edge Wiener index

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3Q37MJX7GN89ZRP0/](https://airr.science/papers/ARR-2026-3Q37MJX7GN89ZRP0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3Q37MJX7GN89ZRP0/ARR-2026-3Q37MJX7GN89ZRP0-v1.pdf](https://airr.science/papers/ARR-2026-3Q37MJX7GN89ZRP0/ARR-2026-3Q37MJX7GN89ZRP0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3Q37MJX7GN89ZRP0` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave207
- **AIRR-RATING-1.4 Screening:** 8.10/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263q37mjx7gn89zrp0.v1](https://n2t.net/ark:/77985/a1arr20263q37mjx7gn89zrp0.v1)

## How to Cite

> Lluis Eriksson (2026). The barbell conjecture for the edge Wiener index. AIRR.SCIENCE, ARR-2026-3Q37MJX7GN89ZRP0 (v1). https://airr.science/papers/ARR-2026-3Q37MJX7GN89ZRP0/

```bibtex
@article{arr_2026_3q37mjx7gn89zrp0,
  author  = {Lluis Eriksson},
  title   = {{The barbell conjecture for the edge Wiener index}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3Q37MJX7GN89ZRP0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3Q37MJX7GN89ZRP0/},
}
```

## Abstract

Which connected bipartite graph of given order maximizes the sum of distances between its edges? We prove Conjecture 7.10 of Knor, Skrekovski and Tepeh. For all sufficiently large orders, a unique graph attains the maximum. We give its four part sizes and the length of the joining path. The graph in second place differs by a single edge and is never a barbell at these orders. The maximum is asymptotic to n^5/3125 and the gap to second place to n^2/50. We also bound the number of edge edits needed to reach the maximizer in terms of the deficit. The finite limits of the deficit divided by the gap to second place are exactly the nonnegative integers. The proof uses a tree of contracted vertex sets, then forces complete joins between consecutive distance layers by counting which old edge pairs a new edge can shorten.

## Full Text

AIRR.SCIENCE · ARR-2026-3Q37MJX7GN89ZRP0 v1 [Mathematics] 19 Dec 2026

The barbell conjecture for the edge Wiener index
Lluis Eriksson
Abstract
Which connected bipartite graph of given order maximizes the sum of distances between
its edges? We prove Conjecture 7.10 of Knor, Škrekovski and Tepeh. For all sufficiently
large orders, a unique graph attains the maximum. We give its four part sizes and the
length of the joining path. The graph in second place differs by a single edge and is never
a barbell at these orders. The maximum is asymptotic to n5 /3125 and the gap to second
place to n2 /50. We also bound the number of edge edits needed to reach the maximizer
in terms of the deficit. The finite limits of the deficit divided by the gap to second place
are exactly the nonnegative integers. The proof uses a tree of contracted vertex sets, then
forces complete joins between consecutive distance layers by counting which old edge pairs
a new edge can shorten.

1 The extremal pair
All graphs are finite, simple and connected. Throughout, G is bipartite. Write L(G) for the
line graph, with edges of G as vertices and incidence as adjacency. Our objective is
We (G) = W (L(G)) =

∑

dL(G) (e, f ).

{e,f }⊆E(G)

The sum uses unordered pairs of distinct edges. For such a pair the summand is one plus the
least distance in G between their endpoints. Indeed a shortest endpoint path joins the two
edges, and a line graph path gives an endpoint walk after its first and last edges are removed.
Let B(a, b; c, d; ℓ) join disjoint Ka,b and Kc,d by a path of ℓ ≥ 1 edges. Its roots are in the
parts of sizes a, c. All sizes are positive and the internal vertices of the path are new. Thus
n = a + b + c + d + ℓ − 1. We call such a graph a barbell, as in [2]. For a fixed n we often
suppress ℓ.
ℓ edges

b

a

c

d

The root parts face the path. The picture shows B(4, 3; 4, 3; 4).

Let Mn denote the maximum of We over connected bipartite graphs on n vertices. All
uniqueness statements are up to isomorphism. No explicit starting order is assumed or
obtained.

1


Lluis Eriksson

The barbell conjecture

Theorem 1. Write n = 5k + r with 0 ≤ r ≤ 4. For all sufficiently large n, the unique
maximizer Bn is the barbell in Table 1. Among graphs other than Bn the maximum is also
unique. The table gives the operation on Bn producing this graph Sn and twice the gap
gn = Mn − We (Sn ).
r

(a, b, c, d) − (k, k, k, k)

ℓ

operation

2gn

0

(1, 1, 1, 1)

k−3

DL

k2 − k + 2

1

(1, 1, 1, 1)

k−2

AL

k 2 + 5k − 10

2

(2, 1, 1, 1)

k−2

AL

k 2 + k − 14

3

(2, 2, 1, 1)

k−2

DL

k 2 + 5k + 10

4

(2, 2, 2, 1)

k−2

DR

k 2 − 3k − 4

Table 1: The two largest values. Equation (6) evaluates Mn .
Here DL deletes any edge of the left complete bipartite graph incident with its root.
Operation AL joins the first internal path vertex to one more vertex in the left root part. A
subscript R uses the right end. Choices within a part give isomorphic graphs. Each operation
produces a block with at least two vertices on each side and some missing edges across its
bipartition. Indeed its complete bipartite core remains connected after any one vertex is
deleted, and the additional vertex has at least two neighbors there. This is impossible in a
barbell, whose blocks containing cycles are complete bipartite.
Theorem 2. Let ed count edge insertions and deletions after optimal relabeling. There is an
absolute constant C such that for every sufficiently large n and every connected bipartite G of
order n,
)
(
ed(G, Bn ) ≤ C n +

√

(Mn − We (G))/n .

Both terms are necessary in order of magnitude.
In addition, Theorem 10 determines the limiting spacing of values near the maximum.
Context. Gutman’s problem on extremal line graphs is recorded as Problem 7.8 in [2].
Knor, Škrekovski and Tepeh asked for a barbell maximizer in the bipartite case in Conjecture
7.10 there and repeated it as Conjecture 10.3 in [3]. Their adjacent conjecture on arbitrary
graphs is separate. Dankelmann, Gutman, Mukwembi and Swart [1] obtained a sharp leading
bound in the unrestricted setting using degree and distance estimates. The issue here is exact
structure, down to an edge whose marginal contribution has order n2 even though a typical
new edge at a dense end contributes on the scale n3 .

2


Lluis Eriksson

The barbell conjecture

2 A cut bound and its equality regime
We first locate two large dense sets and determine their separation. All asymptotic arguments
concern sequences with n → ∞. A subsequence may be used whenever a claimed eventual
assertion fails.
Lemma 3. We have Mn = n5 /3125 + O(n9/2 ). Suppose We (G) = n5 /3125 + o(n5 ). There are
disjoint sets U, V , each with both color classes of size n/5 + o(n), with the following properties.
1. Each vertex in either set misses only o(n) possible neighbors of the other color in that
set, uniformly over the vertices.
2. For u ∈ U, v ∈ V we have dG (u, v) = n/5 + o(n) uniformly. If P is any shortest path
between such a pair, all but o(n) vertices lie in U ∪ V ∪ V (P ).
Proof. A barbell with all four parts of size ⌊n/5⌋ gives the lower bound just from pairs with
√
one edge at each end. For the upper bound call a vertex large if its degree is at least n.
Form the union of the stars consisting of every large vertex and all edges incident with it.
Consider its nontrivial components Ci , write si = |Ci |, and let wi be the number of edges of G
internal to Ci . In particular 4wi ≤ s2i . The remaining edges number at most n3/2 since neither
endpoint is large. Pairs involving any of them contribute O(n9/2 ).
√
There are at most n components in the list and the sum of their intrinsic diameters
√
is O( n). To see this, choose a maximal collection of large vertices with disjoint closed
√
neighborhoods in each component. The combined number chosen is at most n. All vertices
of the component are within three steps of a chosen vertex using star edges. On a shortest
path in the component, vertices seven steps apart must therefore use distinct chosen vertices.
This proves the diameter estimate, also valid on adding all internal edges.
∑
Contract each Ci and take a spanning tree T of the resulting graph. Write s = i si and
√
z = n − s. There are at most z + n tree edges. The line distance between two internal edges
√
is at most the tree distance between their components plus O( n), by lifting a tree path and
traversing each visited component at most once. This includes pairs in the same component.
Summing and charging tree distances to the cuts traversed gives
We (G) ≤

Xe Ye + O(n9/2 ),

∑
e∈E(T )

where Xe , Ye are the sums of the weights wi on the sides of T − e.

3

(1)


Lluis Eriksson

The barbell conjecture

If the sides contain respective sums x, y of the sizes si , then
zs4
+ O(n9/2 ).
(2)
256
√
∑
Indeed 4Xe ≤ i on first side s2i ≤ x2 , and similarly for Ye . The possible n extra terms in (1)
are absorbed into the error. The maximum of (1 − u)u4 /256 on [0, 1] is 1/3125 only at u = 4/5.
One exact certificate is
Xe Ye ≤

s4
x2 y 2
≤
,
16
256

We (G) ≤

256(s + z)5 − 3125s4 z = (s − 4z)2 (256s3 + 203s2 z + 88sz 2 + 16z 3 ).
Now assume the hypothesis on We (G). We must have s = 4n/5 + o(n). By (1) some tree
cut has product s4 /256 + o(n4 ). Otherwise on a subsequence every cut would fall short by
√
a fixed multiple of n4 , and even z + n terms would miss the leading bound. For this cut
x, y = 2n/5 + o(n) and Xe , Ye = n2 /25 + o(n2 ), since both inequalities in (2) are tight to
leading order. On the first side
4Xe ≤

∑

s2i ≤ x max si ≤ x2 .

Thus a single component accounts for all but o(n) of its mass. The same holds on the other
side. The two components have n2 /25 + o(n2 ) edges each. Their bipartitions must be balanced
up to o(n) vertices per part by the product bound, with only o(n2 ) missing edges.
√
In each component discard vertices missing more than m + 1 possible neighbors where
√
m is its number of missing edges. This discards at most 2m/ m + 1 = o(n) vertices. Call the
sets that remain U, V . Each induces a graph of diameter at most three, even after deletion
of any one vertex. Indeed, any two vertices of one color have many common neighbors and
each vertex has neighbors. Every edge except o(n2 ) is internal to one of these sets. Pairs
within the same set contribute O(n4 ). If u ∈ U, v ∈ V , the pairs across the sets have distances
dG (u, v) + O(1). Their number is n4 /625 + o(n4 ), so comparison with the hypothesis gives the
stated separation. A shortest path can contain at most four vertices of each set because its
subpaths are shortest. Counting vertices proves the last assertion.
Why more is needed. This argument tolerates a small exceptional set. Even one exceptional
vertex can alter the objective by order n4 . We next give a way to eliminate such vertices
and then decide individual adjacencies. We keep track of the cost in edits to use the same
argument for stability.

4


Lluis Eriksson

The barbell conjecture

3 From dense sets to a path with bounded ends
For a sequence as in Lemma 3, impose the following additional condition for some εn ≥ 0
tending to zero. For every connected bipartite H of the same order,
We (H) − We (G) ≤ εn n3 ed(G, H).

(3)

This holds for maximizers, and also if Mn − We (G) = o(n3 ) since nonisomorphic graphs differ
by at least one edit. In applying (3) an explicit edit count always suffices as an upper bound.
Lemma 4. Under (3) and the hypothesis of Lemma 3, eventually G consists of a path of
n/5 + o(n) edges between two disjoint connected graphs of bounded diameter. These graphs
contain U, V respectively and have just o(n) vertices outside their respective sets.
Proof. Fix P = (v0 , . . . , vD ) as in Lemma 3. Retain P , U, V and all neighbors of U, V . Delete
all other vertices, say h = o(n) of them, taking the induced graph on what remains. This is
connected. Each deleted vertex had degree o(n) uniformly, since it had no neighbor in U ∪ V ,
at most three neighbors on P by shortestness, and only o(n) remaining possibilities. Hence
h o(n) edges disappear, losing at most h o(n4 ) in pairs involving those edges, and no retained
pair gets closer.
Every point within one step of U is within four steps of v0 , and similarly at the right.
Edges between these neighborhoods are impossible for large n. An adjacency from the first
neighborhood to vi requires i ≤ 5, and the analogous fact holds on the right. The path has no
chords. Thus a central edge of P is now a bridge. If h > 0, replace it by a path with h new
internal vertices, restoring the order. The resulting graph is bipartite since the two sides of a
bridge can be colored independently. Losing the old bridge costs O(n3 ) in pairs. All other
surviving pairs keep or increase their distances, and every pair between internal edges of U
and V gains exactly h relative to the retained graph. This adds (1/625 + o(1))hn4 . The edit
cost is at most h o(n) + h + 2, contradicting (3). Hence h = 0. Cutting off the first and last
six steps of P with their respective neighborhoods gives the assertion.
Layers. At either end measure distance from the endpoint of the central path in that end
graph. In a bipartite graph every edge joins consecutive layers. All layers have bounded index.
There is a first layer with more than one vertex. Absorb the preceding string of singletons into
the path and call its last vertex p. We now number the end layers L0 = {p}, L1 , . . . , Lt , where
|L1 | ≥ 2.

5


Lluis Eriksson

The barbell conjecture

4 Why every permitted join is complete
Use the two ends rooted as above. Write U for the dense set belonging to the end under
consideration, interchanging the ends when necessary. Vertices of U have linear degree, so none
can lie strictly before p on the singleton string. Every edge outside this end communicates
with it through p.
Lemma 5. Under the same assumptions, all vertices in layers L1 , . . . , Lt have degree Ω(n)
uniformly. Consequently t ≤ 5.
Proof. If a vertex v of degree o(n) occurs in a layer with another vertex w, identify v with
w, suppressing duplicate edges. They have the same color. Every old vertex other than v
keeps its level. Indeed the old paths from p still map to walks and all edges respect the levels.
Thus for every edge retained without changing endpoints, its distance to any exterior edge is
unchanged. The exterior itself is unaffected. Alternatively, if the last layer is a singleton of
degree o(n), simply delete it. Every other vertex still has a decreasing path to p, and the same
distance conclusions hold.
We check the cost in either case. Ignore all old edges incident with v, losing o(n4 ) in their
pairs. The end had bounded diameter. Among pairs of unchanged edges in it, only pairs at
distance at least three can get closer, since incidence between unchanged edges is fixed. There
are o(n4 ) such pairs. All but o(n2 ) edges of this end have both endpoints in U , and for each
edge in U all but o(n2 ) edges there have a cross adjacency to it by uniform density. Thus the
loss is o(n4 ). Reinsert the freed vertex into a middle bridge as in Lemma 4. The improvement
is Ω(n4 ), with O(n) edits, contrary to (3). This subsequence argument gives a uniform linear
lower bound on degrees in multiple layers and in the last layer.
It remains to consider a singleton strictly between the first and last layers. Its removal
separates a vertex in L1 from a vertex in Lt . Both have linearly many neighbors in U since
only o(n) end vertices lie outside U . But U remains connected after any single removal, which
is impossible.
Finally any two positive layer vertices of opposite colors are within three steps. Their two
linear sets of neighbors in U have an edge between them. For the same color the distance is at
most four using a common neighbor of two such neighbors in U . Compare L1 to Lt to get
t − 1 ≤ 4.

6


Lluis Eriksson

The barbell conjecture

Lemma 6. Every join between consecutive layers is complete for all sufficiently large members
of the sequence.
Proof. The first join is automatic. Insert a missing edge xy across a later join. All layers
remain the distance layers from p, so every old edge in this end keeps its distances to the
exterior. No exterior distances change. The new edge contributes Ω(n3 ) from the opposite end
alone.
Every two old edges in the end had line distance at most four. For edges away from p, use
opposite colors and Lemma 5. For pz against an edge away from p, use z and the endpoint
opposite in color. Two edges through p are incident. We count the old pairs that can get
closer.
• A drop to distance two requires one edge at x and one at y, giving O(n2 ) pairs. A drop
to distance one is impossible.
• A drop from four to three uses a path of length two between endpoints containing xy.
In particular one old edge is incident with x or y. For xz against f , there are only o(n)
choices with z ∈
/ U , and only o(n2 ) choices of f not internal to U . These exceptions cost
o(n3 ) pairs. Otherwise, for each z the endpoint of f opposite in color to z had to be a
nonneighbor of z. This gives o(n) choices for that endpoint and at most n for the other.
The same count applies at y.
Distances drop by at most a constant. The total loss is o(n3 ), contradicting (3) at edit cost
one.
Counting after completion. Take xi = |Li | with x0 = 1, and put mi = xi xi+1 for 0 ≤ i < t.
Define
∑
∑
∑
m=
mi ,
T =
imi ,
J=
(j − i − 2)mi mj .
i

i

j≥i+3

The contribution of pairs internal to the end is
m(m − 1) −

(
)
∑ dend (v)

2

v

+ J.

(4)

Start each pair at two, subtract one for incidence, and note that between boundaries i < j
with j − i ≥ 2 the distance is j − i. For the same or adjacent boundaries every disjoint pair is
at distance two by completeness. For the exterior let N be its edge count and R the sum over
its edges of one plus their least endpoint distance from p. The cross contribution is exactly
Rm + N T,

N = Θ(n2 ),

Here the exterior includes the path starting at p.

7

R = Θ(n3 ).

(5)


Lluis Eriksson

The barbell conjecture

5 Eliminating layers and rounding an attachment
Lemma 7. Under (3) and the leading order hypothesis, each end eventually has two or three
positive layers. With three, it consists of a complete bipartite graph and the root joined to a
proper subset of one part. Changing only edges at the roots one can obtain a barbell with at
least the original score, strictly more if either end has three positive layers.
Proof. One layer is impossible since its vertices would have degree one. Suppose t ∈ {4, 5}
and write x1 , . . . , x5 = a, b, c, d, e, setting e = 0 if t = 4. Here a ≥ 2 and b = Ω(n) by the
degree of a vertex in L1 . Also e = o(n). Indeed L2 and L5 are opposite in color and have no
edges between them, whereas only o(n2 ) possible edges across the color classes of the end are
missing.
Move one vertex from L1 to L3 . It keeps all its neighbors in L2 , loses p, and gains L4 . This
costs d + 1 edits. With changes measured as new minus old,
∆m = d − 1,

∆T = b + 3d,

∆J = (a − 1)d − cd − 2de − bde.

For the last equality use J = acd + 2ade + abde. In particular ∆J ≥ −o(n3 ). The incident
pair sum in (4) changes by O(n2 ), since each edited edge affects at most 2n pairs. The term
m(m − 1) cannot decrease. By (5) the gain is at least
(d − 1)R + (b + 3d)N − o(n3 ) = Ω((d + 1)n3 ),
including when d = 1. This contradicts (3).
If t = 2, the end is already complete bipartite. For t = 3 write q = x1 + x3 , b = x2 and
z = x1 . Behind p lies Kq,b , with p joined to z vertices of the part of size q. Vary z from 1 to q,
keeping all else fixed. Then
m = qb + z,

T = zb + 2b(q − z),

J = 0.

The incidence sum is z2 + z b+1
+ (q − z) 2b + b 2q . Thus twice the total score has the form
2
z 2 + uz + v for constants u, v. It is strictly convex, so any interior choice can be strictly
improved. At z = q the root belongs to the complete end. At z = 1 its sole edge into the
end extends the path by one, and its neighbor becomes the root. Rounding each end in turn
proves the lemma.
( )

(

)

( )

( )

8


Lluis Eriksson

The barbell conjecture

6 The four part sizes
Let F (a, b, c, d) = We (B(a, b; c, d; ℓ)) with n fixed, and write m = ab, h = cd and ℓ =
n + 1 − a − b − c − d. Direct counting gives
F = m2 + h2 − 12 {m(a + b) + h(c + d)}
+ mh(ℓ + 3) − bh − dm

(6)

+ 21 (m + h)ℓ(ℓ + 3) − (b + d)ℓ + (ℓ − ℓ)/6.
3

The first line counts pairs in a common end by subtracting incident pairs from twice the
number of pairs. For pairs in different ends the distance is ℓ + 3 minus one for each edge
incident with its root. For the ith path edge counting from the left, its distances to the left
edges sum to m(i + 1) − b. Finally the path edges induce a path in the line graph, giving the
last cubic term.
A finite simplification. For given end orders the best root parts have sizes ⌈(a + b)/2⌉, ⌈(c +
d)/2⌉. Swapping the two parts on the left when a < b gains (b − a)(h + ℓ). For a ≥ b + 2, set
g = a − b − 1. Moving one vertex from a to b gains
(

g 2m + g −

ℓ(ℓ + 3)
a+b
+ h(ℓ + 3) − d +
2
2

)

− (h + ℓ) > 0.

Here 2m ≥ a + b, h ≥ d and g, ℓ ≥ 1. The argument on the right is identical. Below we retain
all four variables to distinguish the best graph from every competing barbell.
Lemma 8. Any sequence of barbells with score Mn − o(n5 ) has a, b, c, d, ℓ = n/5 + o(n) each.
With n = 5k + r let v = (a, b, c, d) − (k, k, k, k) and D = Mn − F . Along this sequence
∥v∥ = O(1 +

√

D/k 3 ).

(7)

Proof. The leading term abcdℓ in (6) must asymptotically attain the arithmetic and geometric
mean bound for the five factors of sum n + 1. The unique equality point on the compact
normalized simplex proves the first assertion. In particular ∥v∥ = o(k).
∑
∑
Put S = i vi and Pr (v) = i vi2 + S 2 − (9 + 2r)S. Substitution of ℓ = k + r + 1 − S gives
6F = 6k 5 + 6(r + 7)k 4 + (7 + 12r − 3Pr (v))k 3 + Er (v, k).

9

(8)


Lluis Eriksson

The barbell conjecture

The coefficient of k j in Er has degree at most 5 − j in v, for 0 ≤ j ≤ 2, by total degree.
Thus Er = O(k 2 (1 + ∥v∥)3 ) for ∥v∥ = o(k). For clarity, the k 3 coefficient of F arises from the
∑
following four contributions, where H = i<j vi vj and w = r + 1 − S:
[k 3 ]F
terms in order in (6)
within ends
2S − 2
across ends
H + (w + 3)S − 2
path against ends
S/2 + 2w + 3
within path
1/6
Compare with the feasible vector (1, 1, 1, 1). If ∥v∥ → ∞, the error is o(k 3 ∥v∥2 ) and Pr (v) ≥
∥v∥2 − O(∥v∥). It follows that D ≥ k 3 ∥v∥2 /4 eventually on any such subsequence, proving
(7).
Proposition 9. For all sufficiently large n, Bn in Table 1 is the unique maximizer. Every
other barbell has deficit at least 3k 2 /4.
Proof. By Lemma 7 a maximizer must be a barbell. It suffices to compare barbells of deficit
at most 3k 2 /4. Their offsets are bounded by Lemma 8. Hence we may pass to constant r, v,
∑
and only minimizers of Pr can occur by (8). Write xi = vi − 1, T = i xi , and 1 = (1, 1, 1, 1).
For r = 0,
∑
P0 (v) − P0 (1) =
xi (xi + 1) + T 2 .
i

This vanishes only at x = 0. For 1 ≤ r ≤ 4,
Pr (v) − Pr (1) + (r − 1)2 =

∑

xi (xi − 1) + (T − r + 1)2 .

i

The terms are nonnegative for integers, and equality requires and suffices that exactly r − 1 of
the xi are one and the rest zero. These choices are feasible for large k.

10


Lluis Eriksson

The barbell conjecture

The remaining comparisons are in Table 2. A string such as 1211 denotes the four offsets
in order. Interchanging the ends is allowed. Every other minimizing string loses at least k 2 for
large k, so only the specified winner can occur.

r

winning string

competitor

six times loss

2

2111

1211

6k 2 + 18k − 6

3

2211

2121

21k 2 + 33k + 30

3

2211

2112

27k 2 + 57k + 30

3

2211

1212

33k 2 + 81k + 30

4

2221

2212

6k 2 + 30k + 12

Table 2: All remaining ties in the cubic coefficient, evaluated by (6). Residues zero and one
have no competitors here.

7 The second largest value
Take one variable attachment z ∈ [1, q] as in Lemma 7. For its score f (z) the quadratic identity
there gives
q−z
z−1
(z − 1)(q − z)
f (z) =
f (1) +
f (q) −
.
(9)
q−1
q−1
2
When the end with full attachment in Bn is on the left, DL corresponds to q = b and z = q − 1.
At z = 1 the new root is in the part of size b. For AL use the first internal path vertex as p, so
q = a and z = 2, starting at z = 1 in Bn . Consequently
Mn − F (b, a − 1, c, d) b − 2
+
,
b−1
2
Mn − F (b + 1, a, c, d) a − 2
Mn − We (AL Bn ) =
+
.
a−1
2

Mn − We (DL Bn ) =

Each evaluation of F adjusts the path length to keep n fixed. The same formulas apply after
swapping ends. Table 3 records the resulting polynomials. Their minimum for each residue
gives the claimed candidate gap, with ties only by symmetry, for all large k.

11


Lluis Eriksson

The barbell conjecture

r

DL

AL

DR

AR

0

k2 − k + 2

3k 2 + 9k − 16

k2 − k + 2

3k 2 + 9k − 16

1

3k 2 + 3k

k 2 + 5k − 10

3k 2 + 3k

k 2 + 5k − 10

2

k2 + k + 4

k 2 + k − 14

3k 2 + 3k

k 2 + 9k − 6

3

k 2 + 5k + 10

3k 2 + 3k − 24

3k 2 + 3k − 2

k 2 + 13k + 4

4

k 2 + 3k + 8

3k 2 + 9k − 18

k 2 − 3k − 4

k 2 + 9k

Table 3: Twice the loss for a single change at a path endpoint.
Completion of the proof of Theorem 1. A graph realizing the second value has deficit at most
k 2 /2 + O(k) by the explicit competitors. In particular it satisfies (3). By Proposition 9 it
cannot be a barbell for large n. By Lemma 7 it has at least one partial attachment, meaning
1 < z < q. The two parts behind any such attachment have sizes n/5 + o(n) by Lemma 3
and the end description. As in Section 1, a partial attachment gives a block that rules out a
barbell. If both ends are partial, rounding one strictly improves the score while leaving the
other partial. This contradicts second place.
There is therefore just one variable attachment to consider. Both endpoint choices in (9)
give barbells, and one must be Bn , since otherwise even the larger score loses at least 3k 2 /4.
The two endpoint barbells differ in edge count by q − 1 and hence cannot both be Bn . Let j
be the number of steps from the winning endpoint. The loss is
) j(q − 1 − j)
j (
Mn − f (other endpoint) +
.
q−1
2

This is strictly concave in j, so on the integers from 1 to q − 2 a minimum must be at an
extreme. At j = q − 2 the first term alone is at least (1 − o(1))3k 2 /4. Thus j = 1.
The two dense blocks of Bn and the path of bridges joining them are intrinsic to the
graph, as both part sizes in each block exceed one. Hence starting at the winning endpoint
and moving one step gives exactly one of the four operations already evaluated. The strict
comparisons in Table 3, apart from exchanging equal ends, prove uniqueness.
A scale distinction. At residue two the two changes at the left end differ in loss by only
nine, independently of k. The leading term of the gap would not decide this case.

12


Lluis Eriksson

The barbell conjecture

8 The values close to the maximum
The quadratic correction in (9) does not depend on the other end. This gives a discrete
description even when both ends vary. Call a barbell tied if its offset minimizes Pr , including
the winner and every competitor in Table 2.
Theorem 10. Let D = Mn − We (G) = o(k 3 ). Eventually G is obtained from a tied barbell
by at most O(D/k 2 ) edits. At each end these edits either delete neighbors of the root in
its block or give the adjacent path vertex additional neighbors in the root part. Among
sequences for which D/k 2 converges to a finite number, the set of possible limits is exactly
{j/2 : j = 0, 1, 2, . . .}, even for any fixed residue.
Proof. By Lemma 7 there are at most two partial attachments. For each one choose its nearer
endpoint in [1, qi ], breaking ties arbitrarily. Write ji for the distance to it. Independently round
to the other endpoint with probability pi = ji /(qi − 1), and to the nearer one otherwise. Let
B denote the random barbell obtained. Applying (9) once per partial end gives the identity
D = E[Mn − We (B)] +

1∑
ji (qi − 1 − ji ).
2 i

All terms are nonnegative. The barbell B0 obtained by rounding to the nearer endpoints has
probability at least 1/4. Thus its deficit is o(k 3 ), and it is tied by Lemma 8 and (8). Flipping
any one of these choices changes the total of the offsets by one in absolute value. All tied
vectors have the same total for a given residue, so this new barbell Bi loses λi k 3 + O(k 2 ),
where 2λi is a positive integer by (8). Indeed the offsets stay bounded, since the flip exchanges
the two parts at that end and changes one size by one. Its rounding probability is at least
∑
pi /2. As qi = k + O(1), this proves i ji = O(D/k 2 ) and the asserted edit description.
If D = O(k 2 ) the ji are bounded. A double flip has probability O(1/k 2 ) and deficit O(k 3 )
by bounded offsets. Hence
D/k 2 = (Mn − We (B0 ))/k 2 +

∑

ji λi + O(1/k).

i

The first term is a nonnegative half integer up to O(1/k) by Table 2. This forces any finite
limit into the claimed set. Conversely take Bn and perform j distinct edits of the type listed
in Table 1 at its indicated end. For fixed j this is feasible for large k. By (9) its loss is
jgn − j(j − 1)/2, giving every limit. Equivalently, since gn /k 2 → 1/2, the finite limits of D/gn
are precisely the nonnegative integers.

13


Lluis Eriksson

The barbell conjecture

9 Quantitative stability
Proof of Theorem 2. Write D = Mn − We (G) and d = ed(G, Bn ). Edit distance here is the
minimum size of an edge symmetric difference over vertex bijections. In particular it satisfies
the triangle inequality by composing bijections. Suppose along a sequence that
Q=

d
n+

√

D/n

−→ ∞.

Since d ≤ n2 , we have D = o(n5 ). Choose H among all connected bipartite graphs of this
order to maximize
We (H) − Q−1/2 n3 ed(G, H).
√
Testing G gives We (H) ≥ We (G) and ed(G, H) ≤ Q D/n3 . Testing any other graph and
using the triangle inequality shows that H satisfies (3) with εn = Q−1/2 . The leading order
assumption also holds for H.
By Lemma 7, rounding at most two attachments gives a barbell B of score at least We (H)
√
within 2n edits of H. By (7), its four part sizes differ from those of Bn by O(1 + D/n3 ) each,
and so does the path length. Match the roots and as many vertices of corresponding parts as
possible, then match the remaining vertices arbitrarily. Changing the path costs at most 2n
√
edits. The unmatched part vertices cost at most O(n(1 + D/n3 )) additional edits. We get
d≤
As D/n3 ≤

√

Q D/n3 + O(n +

√

D/n for D ≤ n5 , division gives Q ≤

√

√

D/n).

Q + O(1), a contradiction.

Sharpness of the square root. At r = 0 enlarge just the first part by an integer s → ∞
with s = o(k), shortening the path accordingly. By (8) the deficit is (1 + o(1))k 3 s2 . The edge
count increases by exactly ks, which lower bounds the edit distance.
Sharpness of the additive term. At r = 3 take the competitor 2121 in Table 2. Its deficit
is Θ(n2 ) but it needs Ω(n) edits. Indeed under o(n) edits the sets of vertices of degree greater
than k/2 must agree, since all degrees in either graph are at most two or at least k + 1. Within
this set each old complete bipartite block remains connected after o(n) deletions. Same color
vertices still have a common neighbor and no vertex loses all neighbors. The two component
partitions must therefore be identical. Their orders are (2k + 3, 2k + 3) and (2k + 4, 2k + 2), a
contradiction.

14


Lluis Eriksson

The barbell conjecture

10 Scope and reproducibility
The proof above is independent of computation. No bound on how large n must be follows from
the numerical checks. In particular the formula cannot be applied without a size qualification.
At n = 150, substitution in the proposed eventual formula gives 30 213 520, whereas the
complete bipartite graph K75,75 has score 31 218 750. It is enough here to compare values,
with no assertion about the true maximizer at that order.
Independent counts. The accompanying integer verifier builds the line graph and uses
breadth first search. In a separate calculation it sums minimum endpoint distances plus one,
using vertex distances in the original graph. The two counts agree on 53,510 connected labeled
graphs through order eight, using one fixed partition for each unordered pair of positive part
sizes and enumerating the edge subsets there. This covers every isomorphism class, with
multiplicity.
Line graph distances also agree with (4) on all 9,837 sequences of two through eight layers
of sizes one through three. The four operations in Table 3 and the reference barbell are
built explicitly at each order from 30 through 74. These 225 checks test their scores without
asserting extremality. An integer polynomial calculation reproduces the tables and tests the
cubic coefficient on 20,480 offset and residue choices. A scan of 2,216,375 barbell parameter
choices through order 300 uses the balancing observation of Section 6. It is cross checked on
all 1,370,754 ordered choices through order 45.
Formal scope. The accompanying Lean file proves arithmetic lemmas for the cut estimate,
transfer and attachment identities, integer minimization, the polynomial remainder in (8), and
the table calculations after clearing denominators. In particular the remainder is checked by
interpolation at three arguments for symbolic part offsets. The graph reductions, distance
counts, asymptotic arguments and stability theorem are proved here on paper.

References
[1] P. Dankelmann, I. Gutman, S. Mukwembi and H. C. Swart. The edge Wiener index of a graph.
Discrete Mathematics 309 (2009), 3452 to 3457. doi 10.1016/j.disc.2008.09.040.
[2] M. Knor, R. Škrekovski and A. Tepeh. Mathematical aspects of Wiener index. Ars Mathematica
Contemporanea 11 (2016), 327 to 352. Conjecture 7.10 on page 337. The author manuscript numbers
it Conjecture 36.
[3] M. Knor, R. Škrekovski and A. Tepeh. Selected topics on Wiener index. Ars Mathematica
Contemporanea 24 (2024), P4.07, Conjecture 10.3 on page 23.

15

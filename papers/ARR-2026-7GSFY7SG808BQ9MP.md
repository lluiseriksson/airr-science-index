# Trees with the fewest homomorphisms

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7GSFY7SG808BQ9MP/](https://airr.science/papers/ARR-2026-7GSFY7SG808BQ9MP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7GSFY7SG808BQ9MP/ARR-2026-7GSFY7SG808BQ9MP-v1.pdf](https://airr.science/papers/ARR-2026-7GSFY7SG808BQ9MP/ARR-2026-7GSFY7SG808BQ9MP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7GSFY7SG808BQ9MP` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave129v2
- **AIRR-RATING-1.4 Screening:** 7.50/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267gsfy7sg808bq9mp.v1](https://n2t.net/ark:/77985/a1arr20267gsfy7sg808bq9mp.v1)

## How to Cite

> Lluis Eriksson (2026). Trees with the fewest homomorphisms. AIRR.SCIENCE, ARR-2026-7GSFY7SG808BQ9MP (v1). https://airr.science/papers/ARR-2026-7GSFY7SG808BQ9MP/

```bibtex
@article{arr_2026_7gsfy7sg808bq9mp,
  author  = {Lluis Eriksson},
  title   = {{Trees with the fewest homomorphisms}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7GSFY7SG808BQ9MP (v1)},
  url     = {https://airr.science/papers/ARR-2026-7GSFY7SG808BQ9MP/},
}
```

## Abstract

Fix a finite target graph. We determine all minimizing source trees of each order by a polynomial size family of subdivisions, with explicit exceptions where a bipartition test suffices. For a connected irregular nonbipartite target, the answer eventually consists of a finite list of pairs of fixed rooted trees joined by one long path. The same holds at even orders for connected bipartite targets with varying degrees on at least one side. At odd orders two long paths can be necessary. For a tree target on 78 vertices we find the unique minimizer at every order. Its branch point, when present, stays within five edges of the middle of a long path. We also construct connected simple targets for which the path loses at any prescribed finite set of odd orders from seven onwards and wins uniquely at all sufficiently large orders.

## Full Text

AIRR.SCIENCE · ARR-2026-7GSFY7SG808BQ9MP v1 [Mathematics] 18 Dec 2026

EXTREMAL COMBINATORICS

/

GRAPH COLORINGS

Trees with the fewest homomorphisms
Lluis Eriksson
Abstract. Fix a finite target graph. We determine all minimizing source trees of each order
by a polynomial size family of subdivisions, with explicit exceptions where a bipartition test
suffices. For a connected irregular nonbipartite target, the answer eventually consists of a finite
list of pairs of fixed rooted trees joined by one long path. The same holds at even orders for
connected bipartite targets with varying degrees on at least one side. At odd orders two long
paths can be necessary. For a tree target on 78 vertices we find the unique minimizer at every
order. Its branch point, when present, stays within five edges of the middle of a long path. We
also construct connected simple targets for which the path loses at any prescribed finite set of
odd orders from seven onwards and wins uniquely at all sufficiently large orders.

1 A moving branch point
For graphs T, H, write hom(T, H) for the number of maps of vertices taking edges to edges. Fix
H and minimize over trees T on n vertices. This is Galvin’s question at the American Institute
of Mathematics [1]. Trees are considered up to isomorphism. Target graphs are undirected and
finite, with loops allowed and no multiple edges. Each loop gives one neighbor.
Let G have a root with seven children, each with one child, each of those with nine leaves.
Write Y (a, b, c) for three paths of positive edge lengths a, b, c starting at a common vertex and
otherwise disjoint.
Theorem 1. For H = G the unique minimizer is the path Pn for every even n and for n ≤ 11.
For odd n ≥ 13 it is
Y (1, 2 + 2i, n − 4 − 2i),
n = 13

n = 21

2

i = ⌊(n − 13)/4⌋ .

9

6

13

The two longer arms differ by seven or nine edges.
Verification. This PDF contains the Python verifier, its data and the Lean sources as file attachments.
Appendices A and B give the finite algorithms and replay instructions.

1


Lluis Eriksson

Trees with the fewest homomorphisms

2 The general answer
Call a connected component ordinary if it is regular or is bipartite with constant degree on
each side. Call the other components irregular components in what follows. In particular a star
counts as ordinary. The imbalance of a tree is the absolute difference between its class sizes. A
balanced tree has imbalance at most one.
Theorem 2. For every fixed H the following rule determines all minimizers.
1. If every component is regular, every tree wins. If every component is ordinary and some
component is nonregular, precisely the balanced trees win.
2. Otherwise there is a computable L = L(H) given in Section 3. Use all trees on 2 through
2L − 2 vertices with at most L leaves and no vertices of degree two. Replace the edges by
paths of positive lengths totaling n − 1. Keep exactly those subdivisions with the least score
in (1). For n ≥ 2 there are OH (n2L−4 ) candidates. The one vertex tree is automatic.
3. If H is connected and irregular, then for all sufficiently large even n a finite list of pairs of
fixed rooted trees gives precisely the winners. Join the roots by a path of the length required
for order n. If H is nonbipartite the same holds at odd orders, possibly with a different
list. Both lists and the corresponding thresholds are computable whenever asserted.
Part 2 is an exact algorithm, with a possibly very large exponent depending on the target.
Part 3 eliminates the search in the lengths. Theorem 1 rules out that strengthening for general
bipartite targets at odd orders. For targets with an irregular component, Section 4 gives
algebraic leading constants with exponential error at both parities.
Prior results. Sidorenko [5] proved that the star maximizes the count. Csikvári and Lin [2,
Problem 6.2] ask for a classification of targets on which paths minimize at every order, and
suggest an eventual variant. Their entropy estimate already contains the leaf term used below.
Galvin, McMillon, Nir and Redlich [3, Theorem 1.4] proved that Y (1, 2, n − 4) beats the path
into G for sufficiently large odd orders. They also gave a looped example beating paths at all
large orders. For G their competitor wins at 13 and 15 and loses at every larger order. The
comparison with all trees requires controlling the location and number of branches.
Galvin, Marmorino, McMillon, Nir and Redlich [4, Problem 6.2] ask a different question
with the same number. Can a finite failure coexist with eventual path optimality? Theorem 3
answers this existence question.

2


Lluis Eriksson

Trees with the fewest homomorphisms

3 Bounding the number of leaves
Let AH be the adjacency matrix of H. For a tree S and positive lengths ke , the exact integer
score of its subdivision is
X
Y
(AkHuv )ϕ(u),ϕ(v) .
(1)
ϕ:V (S)→V (H) uv∈E(S)

Indeed, once the original vertices are colored, the interiors of the paths are independent walks.
Rooted counts obey the equivalent recursion of multiplying the incoming vectors coordinatewise
after applying AH along each edge.
A regular component of degree a contributes its order times an−1 . In a nonregular ordinary
component let the two degrees be a, b and let m be its edge count. If the class sizes of the
source are s, t, rooting on the first class gives the contribution
√
(
)
m(at−1 bs−1 + as−1 bt−1 ) = 2m( ab)n−2 cosh (s − t) log(a/b)/2 .
Here n ≥ 2. The minimum occurs exactly at balance. Write Bn for the sum of the ordinary
contributions on a path. Thus for any minimizer the sum on the remaining components is at
most that for a path.
Choose an irregular component of largest spectral radius r among the irregular components.
Write A for its adjacency matrix, v for the positive unit Perron vector, and put
πi = vi2 ,

Pij = Aij vj /(rvi ),

µ=

X

πi log(1/vi ),

δ=

i

X

πi log(deg(i)/r).

i

The chain is stationary under π. Its mean row entropy is log r by cancellation of the two log
vector terms. The difference δ from uniform neighbor entropy is positive. Equality forces all
neighbors of each vertex to have the same v value. Even walks then force v constant globally or
on the two classes, making the component ordinary.
For n ≥ 3 and ℓ leaves the count on this component is at least
rn−1 exp(2µ + ℓδ).
This specializes Csikvári and Lin [2, Theorem 4.1, p. 15] (preprint Theorem 3.1). Root at a
nonleaf with law π. Use P toward internal children and uniform neighbor choices toward leaves.
The root entropy is 2µ. The n − 1 − ℓ internal transitions have mean entropy log r and the
remaining ℓ have mean entropy log r + δ. Their sum with the root entropy is at most the log
count.
If M is the total order of irregular components, their path count is at most M rn−1 by the
spectral norm. Choose any integer L ≥ 2 with Lδ > log M , so every minimizer has at most L
leaves. To compute one, enclose δ until its lower endpoint is positive and use that endpoint
against an upper bound on log M . Suppressing degree two vertices gives at most ℓ − 2 branching
vertices by the degree sum. The composition count proves part 2, including the path. Integer
entries have OH (n) bits, so the bit cost is polynomial as well.

3


Lluis Eriksson

Trees with the fewest homomorphisms

4 Sharp leading constants after ordinary contributions
Suppose there is an irregular component. We give a variational formula for two positive real
algebraic constants C0 , C1 such that, for some 0 < η < 1,
min hom(T, H) = Bn + rn−1 Cn mod 2 + OH (η n ) .
(

|T |=n

)

(2)

The minimum is over trees. The formula permits computation to arbitrary absolute precision.
We leave open the problem of finding the algebraic numbers symbolically in general.
Use the finite skeletons of Theorem 2, fixing the parity of each edge length consistently with
n. The imbalance is fixed by these data, since adding √
two vertices to an edge adds one to each
side. If an ordinary nonregular component has radius ab > r, discard all unbalanced patterns.
n−1 , so for large n those patterns
On those patterns its excess over the path grows
√ faster than r
cannot win. For each ordinary component with ab = r and unequal degrees add its excess over
the path divided by rn−1 , a constant for this pattern. Smaller ordinary radii give exponentially
small excess since the imbalance is bounded. Regular components have zero excess.
For each irregular component C of radius r, use (1) with AC /r in place of AH and add the
scores. Components of smaller radius rC have normalized contribution at most |C|2L−2 (rC /r)n−1
by the spectral norm. Extend each allowed length set by a point ∞ at its prescribed parity.
There replace the power by the sum of the spectral projections at 1 and −1, weighting the
latter by the parity sign. Absent projections are zero. These matrices are algebraic. Choose
one θ < 1 strictly above zero and every nonperipheral eigenvalue modulus of all the finitely
many AC /r at radius r. The entrywise error at length k is then at most θk .
Formula. Minimize this continuous sum on the finite union of patterns with at least one
infinite coordinate. Each length set is compact, with neighborhoods of infinity containing all
but finitely many lengths. The constraint is closed and the path supplies a point. A minimizing
point therefore exists, and its score is algebraic since every coordinate is finite or a parity limit.
For the lower bound in (2) send a longest edge of an actual minimizer to infinity. Its length
is at least (n − 1)/(2L − 3). For the upper bound keep the finite coordinates of a minimizing
point and split the remaining length as evenly as parity allows among the infinite coordinates.
Each receives length linear in n. Both errors are exponentially small. The entropy bound makes
each constant positive.
For approximation replace all lengths above K by infinity, retaining at least one infinity.
Each factor has modulus at most one. Telescoping the product on e edges bounds the total
P
error by eθK C |C|e+1 , summed over the radius r irregular components. Take the maximum
over 1 ≤ e ≤ 2L − 3. This is uniform in the pattern and leaves a finite algebraic comparison.

4


Lluis Eriksson

Trees with the fewest homomorphisms

5 The cost of branching between two ends
For Sections 5 and 6 take H connected and irregular in the sense of Section 2. Use r, v, π, P, µ, δ
from Section 3. Put D = A/r. For a tree U with p distinguished vertices called ports, repetitions
allowed, let
X Y
Y
Z(U ) =
Dϕ(x),ϕ(y)
vϕ(x) .
ϕ xy∈E(U )

x port

A port records a future attachment. Count leaves using degrees augmented by the number of
ports there. For p = 1 the isolated port vertex is one leaf. For p = 2 an isolated vertex has
no leaf. Define Z∗ (U ) = Z(U ) in the nonbipartite case. In the bipartite case separate the two
orientations of the coloring according to the image side of a chosen vertex. If their sums are
√
Z0 , Z1 , put Z∗ (U ) = 2 Z0 Z1 .
Lemma 5.1. For p = 1, 2 and ℓ augmented leaves,
log Z∗ (U ) ≥ (2 − p)µ + ℓδ,
except that the isolated single port has the bound µ.
Proof. Root at a port and use the stationary tree law with transition P and with the uniform
rule on edges to augmented leaves. For a nontrivial tree the root is not an augmented leaf
and no changed transition ends at a port. Each port therefore has law π. Entropy plus
expected log weight is a lower bound for log total weight by Jensen’s inequality. Entropy is
2µ + |E(U )| log r + ℓδ, and expected log weight is −|E(U )| log r − pµ. The isolated cases follow
directly from the same reasoning with no transitions. In the bipartite case condition on the two
equiprobable orientations and average the resulting bounds. Conditioning subtracts log 2 from
entropy on average, which is exactly restored in log Z∗ .
A segment is a maximal path of actual edges with augmented degree two at each interior
vertex. We use this terminology when the augmented degrees of the endpoints differ from two.
Cutting out a segment deletes its edges and interior and places a port at each exposed endpoint.
For a segment of length k, replacing Dk by its parity limit gives an exact product rule. In the
nonbipartite case the limit is vv T . In the bipartite case it has entry 2vi vj for compatible sides
and zero otherwise. For a cut of a piece carrying one port, the new value of Z∗ using the limit
is the product of the two resulting Z∗ values. Indeed each oriented term becomes twice the
product of its two compatible terms, and the other orientation uses both complementary terms.

5


Lluis Eriksson

Trees with the fewest homomorphisms

6 A finite list of ends
Choose 0 < ε < 1 so that γ = (1 − ε) exp(δ) > 1. Compute K so that every Dk with k ≥ K lies
entrywise between 1 − ε and 1 + ε times its parity limit. This follows from the spectral error in
Section 4 and the smallest positive limit entry. Incompatible entries vanish identically.
For a rooted tree U with one port at its root write m(U ) = Z∗ (U ). Removing an initial stem
up to the first branching vertex or the far leaf leaves m unchanged, by Dv = v and the possible
exchange of sides. Call the result a reduced end. Let m be the infimum of m(U ). Lemma 5.1
makes m positive.
Effective reduction. In a nontrivial reduced end the root has at least two children. If it
contains a segment of length at least K, cutting it gives a distal end V and a piece with two
ports and at least one augmented leaf, since another root branch survives. By the product rule
and Lemma 5.1,
m(U ) ≥ (1 − ε) exp(δ)m(V ) ≥ γm.
Also, beyond a computable leaf count the lemma gives m(U ) > 2m(•), where • denotes the
isolated port. With bounded leaves and all segments shorter than K there are only finitely many
reduced ends, by adding an external leaf at the port and using the degree sum. Consequently the
infimum is a minimum on a computable finite set. Every other reduced end has m(U ) ≥ (1+ξ)m
for some computable ξ > 0, using the preceding two bounds and the finite list of algebraic
values.
Joining the ends. Cut a longest segment of a minimizing tree. Its length goes to infinity
at least linearly. The exposed ends are reduced. The normalized count differs by a relative
exponentially small error from the limit contraction. The latter is at least m(U )m(V ) by the
product rule and the arithmetic and geometric mean inequality. Explicitly, in the bipartite case
the limit is
p
(
)
2 U0 Va + U1 V1−a ≥ 4 U0 U1 V0 V1 ,
where Ui , Vi denote oriented sums indexed by the root side and a is the parity of the joining
length. Two identical minimizing ends attain m2 in the limit at every applicable parity. For a
bipartite target and even n the joining length n − 2|U | + 1 is odd, pairing opposite sides.
Thus eventually both ends minimize m(U ) and the limit contraction is m2 , by the uniform
gap and then a finite comparison. All cutoffs are computable by the spectral estimates. For each
surviving pair the exact count is a bilinear form in An−|U |−|V |+1 . Along one parity, differences
are eventually sums of powers of distinct positive algebraic bases, with algebraic coefficients,
after any zero eigenvalue disappears. The leading nonzero coefficient fixes the sign beyond an
effective index, by bounding the other terms by half its magnitude. Identical sums give ties.
This proves part 3.
Decision. A path corresponds to the two isolated ends. Testing their presence in the eventual
lists decides eventual path optimality for connected nonbipartite targets, with regular targets
handled separately. Checking the finitely many earlier orders then decides universal path
optimality in this class.

6


Lluis Eriksson

Trees with the fewest homomorphisms

7 Four coordinates suffice for the target of order 78
We now prove Theorem 1. Use indices 0, 1, 2, 3 for the levels of G. In this part Q denotes the
operator on vectors constant on levels, and N the level sizes. Thus
Q(a, b, c, d)T = (7b, a + c, b + 9d, c)T ,

N = (1, 7, 7, 63)T .

This is the orbit reduction of [3]. For a rooted source the four entries count colorings for one
specified root image at each level. The vector for one vertex is 1. Moving the root across a
new edge applies Q. Identifying roots multiplies the vectors coordinatewise, denoted by ⊙.
Summing with weights N gives the count. We use normalized messages f obtained by replacing
Q with D = Q/r, so the score N T f is the count divided by rn−1 .
A direct multiplication gives Q4 = 17Q2 − 63I. Put
√
q = (17 − r2 )/r2 ,
v ∝ (7(r2 − 9), r(r2 − 9), r2 , r)T .
r2 = (17 + 37)/2,
Take r > 0 and
Ni vi2 = 1. The displayed vector satisfies Qv = rv and is positive. Let
2
πi = Ni vi , and write E = {0, 2}, O = {1, 3}. Each side has mass 1/2. Let J be the even limit
of the powers of D, so
X
(Jf )i = 2vi
Nj vj fj .
P

j on the side of i

This follows from Section 4 on the full target or directly by projecting for the inner product
with weights N . The quartic gives two eigenvalues 1, q for D2 , with 0 < q < 1. In particular
Da+2k = q k Da + (1 − q k )Da J

(a, k ≥ 0).

(3)

Independent choices on segments. Take the least allowed length a of a given parity on a
segment. Even if the order is fixed, its normalized score is a convex combination of the scores
at the shorter length and the infinite limit. The simultaneous assertion for all segments follows
by multilinearity of (1). We use this relaxation only for lower bounds. For positive lengths the
four matrices, in the order used below, are
D,

D2 ,

DJ,

J.

At a limit the length still has a parity. For example, the score for a path on 2j + 2 vertices is
q j N T D1 + (1 − q j )N T DJ1.
At a branching vertex several such interpolations interact. The next step retains the order
constraint to determine how the total length splits between arms.

7


Lluis Eriksson

Trees with the fewest homomorphisms

8 Optimizing a tree with one short arm
Suppose the order is odd and Y has a unit arm. The other lengths must be even and odd.
Write n = 2h + 5 and consider the integer counts
F (i, j) = hom Y (1, 2 + 2i, 1 + 2j), G ,
(

)

i + j = h,

W (h) = hom(P2h+5 , G).

To see how a branch point moves, compare neighboring choices by
L(i, j) = F (i + 1, j) − F (i, j + 1).
The quartic gives uk+2 = 17uk+1 − 63uk separately in each index of F , and also for W . Applying
it in both indices gives
L(i + 1, j + 1) = 63L(i, j).
The two axes of L and the path difference obey the same recurrence. Here are all the initial
comparisons we need, from multiplying the vectors of Section 7.
k

L(0, k)

L(k, 0)

W (k) − F (0, k)

0
1
2
3
4
5
6

1512
7938
39690
174636
468342
−3040254
−81189864

1512
17766
206766
2395764
27701730
319996278
3694727736

−126
−630
−2772
−7434
48258
1288728
18868122

If uk+1 ≥ 11uk > 0 then uk+2 ≥ 11uk+1 because 6 · 11 > 63. Apply this to L(k, 0) from zero,
to −L(0, k) from five and to the last column from four. Thus for h ≥ 4 even F (0, h) beats
W (h). Further, L(i, j) is positive for j ≤ i + 4 and negative for j ≥ i + 5.
Moving from (i, j) to (i + 1, j − 1) improves the count precisely for j − i ≥ 6. Moving the
other way improves it for j − i ≤ 3 if i > 0. Hence for h ≥ 4 the unique winning pair has
j − i ∈ {4, 5}, as in Theorem 1. At n = 13 this gives 161161476 maps, saving 48258 relative to
the path. At n = 17 it gives 21424703622 maps with arm lengths 1, 4, 11.

8


Lluis Eriksson

Trees with the fewest homomorphisms

9 Excluding trees with three or four leaves
Write yn for the normalized score of the winning pair of Section 8. By (3) the normalized score
of any pair is
a + bq i + cq j + dq i+j .
(4)
Evaluate at the four choices i, j ∈ {0, ∞} to recover the coefficients by subtraction. In particular
a = N T (D1 ⊙ J1 ⊙ DJ1). The interval calculation in Appendix A gives
67.963300 < a < 67.963301, 0.064001 < b < 0.064002,
1.930103 < c < 1.930104,

1.301994 < d < 1.301995.

Both optimal indices are nondecreasing in h, so yn decreases to a and 68.002 < y21 < 68.003.
The normalized path score varies affinely in a power of q at each parity. Evaluating at order 12
and the odd length limit gives an upper bound of 44 for even n ≥ 12. Order 13 and the even
length limit give 68.3 for odd n ≥ 13.
Every tree with three leaves is a Y . Every tree with four leaves is a pair of vertices joined
by a segment of length m ≥ 0, with two positive arms at each. The case m = 0 identifies the
vertices. Use I, D, DJ, J at the middle segment, allowing zero. On an odd order Y without unit
arms use D3 , D2 , DJ, J. All other arms use Section 7. Appendix A gives the parity tests and
witnesses for these strict bounds.
Shape and order
Three leaves, even
Three leaves, odd, no unit arm
Four leaves, even
Four leaves, odd

Choices tested

Score exceeds

32
32
512
512

44.611
69.159
45.494
68.016

The last bound suffices from order 21. At 13, 15, 17, 19 evaluate all n−1
ordered length
4
choices for four leaves with total n − 1. The least integer excesses over the winning pair are
respectively 274932, 1419264, 9847026 and 107491356.
(

)

For 1 ≤ n ≤ 12 attach a leaf in every possible way to the preceding order, discarding
duplicates. This is exhaustive by removing a leaf. Take the least rooted parentheses encoding
over all roots, sorting children recursively. The numbers of distinct trees are
1, 1, 1, 2, 3, 6, 11, 23, 47, 106, 235, 551.
The path is the unique winner throughout by integer evaluation. It remains to exclude at least
five leaves at larger orders.

9


Lluis Eriksson

Trees with the fewest homomorphisms

10 An entropy estimate that retains the two sides
For s = E, O, write s̄ for the opposite side and Es for expectation under 2π on s. Set
µs = Es log(1/v). A rooted tree has signed imbalance t equal to the number on the root side
minus the number on the other side. Adding two vertices on a segment leaves t fixed, so its
parity choice suffices even at infinity. In particular t and the order have the same parity. For a
normalized message define
Cs (f, t) = Es log f − (t − 1)(µs − µs̄ ).
The entries are positive for all messages here. A single vertex has t = 1 and zero costs.
Identifying roots adds the costs, since tnew = t1 + t2 − 1.
Lemma 10.1. On extending the root by one edge, t becomes 1 − t, and
Cs (Df, 1 − t) ≥ Cs̄ (f, t).
Thus any segment preserves or increases the two costs after the parity permutation, including at
the limits in (3).
Proof. The chain Pij = Dij vj /vi takes the conditional law on one side to that on the other.
From Df = v ⊙ P (f /v), Jensen gives Es log(Df ) ≥ −µs + Es̄ log f + µs̄ . Rearrange and iterate.
Passage to the limit follows by positivity.
At the final root, Jensen applied to N T f = 21

2
s Es (f /v ) gives the lower bound

P

(
)
1X
exp µE + µO + t(µs − µs̄ ) + Cs (f, t) .
2 s

(5)

At any order the geometric mean gives log score at least µE + µO + (CE + CO )/2. Each leaf
contributes at least 0.0279 to the average cost by checking the first edge D1 and rooting
internally. For five leaves this already gives a score exceeding 44, enough at even orders.
At odd orders |t| ≥ 1. Put g = µO − µE > 0. Give weight 4/5 to the term with +|t|g and 1/5
to the other in the weighted arithmetic and geometric mean inequality, dividing each summand
by its weight first. The log score is at least
B + min{(CE + 4CO )/5, (4CE + CO )/5},

B = µE + µO + 3g/5 − log 2 + log 5 − (4/5) log 4.

The minimum here can be taken separately on disjoint branches for a lower bound. This will
allow many branches to be discarded before evaluating the root.

10


Lluis Eriksson

Trees with the fewest homomorphisms

11 A finite certificate for all larger leaf counts
Work in units of 1/10000 for costs. Here b denotes a nonnegative integer lower bound on both
weighted costs of Section 10 in these units. Use the conservative bound b = 168 for an unselected
leaf. Since log(68.3) − B < 1961/10000, twelve or more leaves force a score above 68.3. For
five through eleven leaves use (3), testing only the four choices per positive segment. The next
computation concerns those choices, with no bound on order.
Choose a vertex such that every component after removal contains at most half the leaves.
To find one, move toward a component containing more than half until none exists. The reverse
component cannot then have a majority. This vertex is internal. If it has degree two, split its
segment there before applying (3). An arm at this vertex consists of a positive segment followed
by a leaf or a group of at least two arms.
Arm lists. For k = 1, . . . , 5 in increasing order set l = max(5, 2k). Take all unordered
multisets of previously listed arms with leaf counts totaling k. At k = 1 use instead a single
P
vertex. Combine their top vertices by multiplication, taking t = 1 + (ti − 1) and adding their
bounds. Start with bound zero for a single vertex. Extend by each of the four segment choices
in Section 7. Use 1 − t for either odd choice. For the resulting message take as b the maximum
of
• the combined bound, and 168k,
• the floor of 10000 times the smaller weighted cost at this new root. The enclosures
determine every such floor uniquely.
Keep this entry only if its bound plus 168(l − k) is below 1961. Append once per surviving
description, even when messages coincide. Appendix B fixes the order. Any actual total number
of leaves is at least l because even a nested arm lies within one centroid component.
Root lists. For each l from 5 through 11 combine multisets totaling l with arm sizes at most
⌊l/2⌋. Apply no further segment. Test N T f directly for odd t and combined bound below 1961.
Why the lists suffice. For either list, during combination discard any partial group with
j leaves and bound b if b + 168(l − j) ≥ 1961. All other leaves contribute at least the stated
lower bound. At every ancestor a parity change may swap the two costs, but the same bound
applies to both. Thus if a corner score were at most 68.3, none of its required entries could be
discarded. This argument uses the additive lower bound at the identified root, even for partial
groups. No inequality for a fractional choice of arm length is needed at this stage.

11


Lluis Eriksson

Trees with the fewest homomorphisms

12 Reproducing the certificate
The first two rows below the heading count the groups before extension and the retained arms,
respectively. We also record the smallest slack b − 169k − 83(t + k − 1) on each nonempty list.
Leaves k

1

2

3

4

5

Groups
Retained arms
Minimum slack

1
4
0

10
36
0

142
171
122

276
10
247

12
0

The score column gives the minimum over surviving odd groups rounded down to three places.
The last column identifies one group within that interval of width 0.001, numbering all surviving
groups from zero at each size as in Appendix B.
Leaves

Root groups

Odd

Least |t| for odd t

Score exceeds

Index

5
6
7
8
9
10
11

1775
5309
2040
452
87
12
2

887
2670
1015
226
43
6
1

1
1
1
1
3
7
9

69.217
70.589
75.188
81.600
509.260
34808.303
327467.991

695
1919
137
159
19
11
1

Why the scores jump. The table concerns only groups that survive the budget test. At
high leaf counts this test forces large imbalance. Summing the arm slack inequality gives
169ℓ + 83(t + ℓ − 1) ≤

X

bi ≤ 1960.

i

At ℓ = 9, 10, 11 this forces odd t to be at most −3, −7, −9, respectively. In (5) one exponent
grows by g > 0.94 per unit of |t|, before adding the nonnegative costs. In fact the weighted
bound of Section 10 retains an extra 3(|t| − 1)g/5 if we keep |t| in that calculation. Already
B + 6g/5 > log(68.3), so the last three rows can be excluded without using their large numerical
scores. At eleven leaves the only odd survivor has ten arms of length one and one of length two,
with total bound 10 · 169 + 261 = 1951. Its exact score is N T ((D1)⊙10 ⊙ D2 1).
Conclusion. Every surviving odd corner exceeds 68.3. The discarded corners have the same
strict bound by Section 11. Convex interpolation preserves it for all actual lengths. This
completes the proof of Theorem 1 with Sections 8 through 10. Appendices A and B specify the
finite checks, including independent ways to count the groups.

12


Lluis Eriksson

Trees with the fewest homomorphisms

13 Prescribing when the path loses
Section 6 gives eventual lists at each parity for connected irregular nonbipartite targets. We can
prescribe two different choices at finitely many odd orders before stabilization. This answers
the existence question of Galvin and coauthors [4, Problem 6.2].
Theorem 3. Fix any finite set of odd orders at least seven. At each such order independently
choose either the path or the tree given by the formula in Theorem 1, using i = 0 below 13.
There is a connected simple nonbipartite target with exactly that unique minimizer at every
indicated order and the path as unique minimizer at all sufficiently large orders.
Proof. First take K to be the complete graph on five vertices with one edge deleted. Its Perron
√
radius is ρ = 1 + 7. Its unit vector is proportional to (3/ρ, 3/ρ, 1, 1, 1), listing the nonadjacent
vertices first. With the notation of Section 3 and s = 1T v, we have
0.0011 < 2µ + 3δ − log(s2 + 1/1000) < 0.0014.
Substitution and the logarithm bounds of Appendix A give this comparison. On the two level
subspace the other eigenvalue is 2 − ρ, with modulus below ρ/2. Thus the normalized path
count differs from s2 by at most (5 − s2 )21−n < 1/1000 for n ≥ 13. Every other tree has at least
three leaves, proving strict path optimality there.
For the second choice at orders 7, 9, 11, use trees of the form of G with successive child counts
(x, y, z). Section 9 used all trees through order 12. Repeating that census with the operator
(a, b, c, d) 7→ (xb, a + yc, b + zd, c) and sizes (1, x, xy, xyz) gives the following strict minima at
Y (1, 2, j − 4), with the gap to the next count. The first example is from [3, Theorem 1.3 and
Section 4].
j

(x, y, z)

Minimum

Gap

7
9
11

(18, 3, 32)
(10, 1, 14)
(10, 1, 14)

81548856
10886000
178966000

9234
3350
34000

The path is second at 7 and 9. At 11 the unique second tree has arms 1, 2 at each end of a path
of length four. Its count is 179000000 (Appendix A).
For order j choose Hj = K for a path, and for the second choice use the table or G from
order 13 onwards. For path choices below 13 the check for K is given in Section 15. Append an
integer m larger than all the orders and at least 14, with Hm = K. For an integer b form a
disjoint union U by using for each index j
2

bm −j

2

copies of the blowup of Hj

by a factor of b2j .

A blowup replaces each vertex by an independent set and each edge by all edges between the
corresponding sets. For prescribed n the contribution from index j is
2

2

2

bm +n −(j−n) hom(T, Hj ),
since the source is connected and every image has independent choices of copies at each vertex.
The unique largest exponent occurs at j = n. Strict inequalities on finitely many trees persist
for all sufficiently large b. Also the single component indexed by m has strictly largest spectral
radius since blowup scales each radius by its factor. Fix such a b.
13


Lluis Eriksson

Trees with the fewest homomorphisms

14 Connecting the components
Blow up the fixed U once more by a factor t. Connect its components in a chain with one edge
between consecutive components. This gives a connected simple graph containing triangles. For
fixed n, each added edge contributes at most 2(n − 1)(t|U |)n−2 extra maps, by marking one use
of that edge. The former strict gaps grow as tn , so the finitely many prescriptions persist.
Let v0 be the unit Perron vector of U , supported on its unique top component, and let w
√
repeat each entry t times divided by t. Before adding edges the top spectral gap in descending
order is at least ct for a constant c > 0, since the other eigenvalues are scaled or zero. Write M0
for the old matrix and E for the bridges. Since U is fixed, ∥E∥ ≤ 2 by the row sum bound. The
new radius λ differs from the old by at most two. Decompose the new positive unit vector as
vt = q
αw + z with z ⊥ w. Projecting (λI − M0 )vt = Evt onto w⊥ gives (ct − 2)∥z∥2 ≤ 2. Thus
α=

1 − ∥z∥22 and ∥vt − w∥2 = O(1/t).

It follows that (1T vt )2 /t → (1T v0 )2 . The new squared coordinates differ from those of w in
total absolute mass by O(1/t) by Cauchy and Schwarz. Their entropy differs by o(1), since two
laws on M points at variation distance u differ in entropy by at most the binary entropy of
u plus u log M . To see this, couple with mismatch probability u and reveal the mismatch bit
before the missing symbol. Here M = t|U |. Each degree is t times the old degree plus at most
two. All old degrees are positive, so log degree to radius ratios converge uniformly with error
OU (1/t). Hence
2µt − log t → 2µ0 ,
δt → δ0 ,
with the subscript zero referring to the top component of U . A blowup by a adds log a to both
2µ and log((1T v)2 ) and fixes δ. Hence the top component inherits the strict inequality of K,
giving 2µt + 3δt > log((1T vt )2 ) for large fixed t. Its normalized path count tends to (1T vt )2 by
primitivity. Section 3 now excludes every nonpath eventually.
Consequence. In fact the construction combines any finite collection of strict minimizers
individually realizable at distinct orders by connected simple targets with an edge. The proof
uses each Hj only through a finite strict comparison, with the final component always chosen
as K. This permits arbitrarily many changes before stabilization, even on the odd subsequence
alone.
Sharp starting order. No target admits a strict path failure at an earlier odd order. Only
five needs proof. Besides the path and star there is Y (1, 1, 2). With degree vector d and ordered
adjacent pairs, the three counts in increasing order are
X(X
j

i∼j

)2

di

≤

XX
j

i∼j

dj d2i ≤

X

d4i .

i

The first inequality is Cauchy and Schwarz. For the second, average a term with its reversal
and use xy 2 + yx2 ≤ x3 + y 3 .

14


Lluis Eriksson

Trees with the fewest homomorphisms

15 The initial range and the scope of the answer
For completeness one can use the same K for every earlier index 4 ≤ j < 13. Applying the
recursion of Section 7 with two coordinates, replace the operator by (a, b) 7→ (3b, 2a + 2b) and
the level sizes by (2, 3). The census of Section 9 gives the following differences between the least
nonpath count and the path count.
Order
Excess

4
6

5
12

6
24

7
48

Order
Excess

9
768

10
2976

11
10560

12
38976

8
240

There is only one tree at each smaller order. The construction of Sections 13 and 14 works
without change when these earlier indices and all intervening even orders are included with
target K. Thus a first strict failure can occur at any prescribed odd order from seven onwards,
even with eventual uniqueness of the path.
Independent check. As a check on the change of shape, enumeration by a vertex centroid
gives 3490529 unlabelled trees of orders one through 21 in total. For each rooted branch incident
to a centroid we generated its messages on the full adjacency lists of G. At each order the
unique optimum agrees with Theorem 1. This larger check is supplementary.
Remaining question. The general rule in Section 3 also applies at odd orders for bipartite
targets. It leaves a polynomial search over lengths, and the formula for G shows why a list of
fixed ends around a single long path cannot always replace this search. It would be interesting
to know whether a finite list with lengths affine on residue classes suffices in general. Our result
does not give the full classification sought by Csikvári and Lin [2, Problem 6.2].

References
[1] D. Galvin. Graph Homomorphisms, Problem 3.6. AIM Problem Lists, Structural properties and
connections, American Institute of Mathematics workshop, July 2024.
[2] P. Csikvári and Z. Lin. Graph homomorphisms between trees. Electronic Journal of Combinatorics
21 (2014), P4.9. Theorem 4.1 and Problem 6.2 in the journal version correspond to Theorem 3.1 and
Problem 7.2 in arXiv 1307.6721.
[3] D. Galvin, E. McMillon, JD Nir and A. Redlich. Long paths need not minimize H colorings among
trees. arXiv 2510.18770 (2025).
[4] D. Galvin, P. Marmorino, E. McMillon, JD Nir and A. Redlich. Hoffman London graphs, when paths
minimize H colorings among trees. arXiv 2512.23828 (2025).
[5] A. Sidorenko. A partially ordered set of functionals corresponding to graphs. Discrete Mathematics
131 (1994), 263 to 277.

15


Lluis Eriksson

Trees with the fewest homomorphisms

A Exact numerical checks
Interval conventions. Represent [l/U, h/U ] by integers l, h with U = 1022 . Add endpoints
and negate by reversing them. For multiplication divide the least and greatest of the four
endpoint products by U , taking floor and
respectively. For positive inversion use
√ ceiling, √
2
2
⌊U /h⌋, ⌈U /l⌉. For square roots use ⌊ lU ⌋, 1 + ⌊ hU ⌋ by integer square root. Evaluate
logarithms on the two endpoints. Write each argument exactly as 2a x with 1 ≤ x < 2, and use
a log 2 + log x. For x and for 2, enclose z = (x − 1)/(x + 1) directly by floor and ceiling at scale
U , then use
19
X
z 2j+1
2
+ [0, 3z 41 ].
2j
+
1
j=0
Start at z and multiply by the enclosure of z 2 after each term. The tail is at most 2z 41 /(1 − z 2 ),
so the bound follows from 0 ≤ z ≤ 1/3. For a minimum use the minima of the respective
endpoints. A reported floor m at scale s requires mU < sl ≤ sh < (m + 1)U .
Coefficients and corners. Set u = D1, p = D2 1, w = DJ1, z = J1, and S(x, y) =
N T (u ⊙ x ⊙ y). Then a = S(z, w), b = S(p, w) − a, c = S(z, u) − a and d = S(p, u) − a − b − c.
The floors at scale 109 are respectively
67963300492,

64001153,

1930103044,

1301994032.

Use digits 0, 1, 2, 3 for the ordered arm list (u, p, w, z), replacing u by D3 1 only in the odd three
leaf test. For a triple take N T (f1 ⊙ f2 ⊙ f3 ). For a quadruple take
N T (f1 ⊙ f2 ) ⊙ M (f3 ⊙ f4 ) ,
(

)

M ∈ (I, D, DJ, J).

Loop over all digit strings of length three or five, the fifth digit selecting M . Count one
odd edge length for each arm digit in {0, 2} and for a middle digit in {1, 2}. An even
count selects odd order. In the order of the Section 9 table the minima have floors at
scale 106 of 44611705, 69159117, 45494489, 68016547. Witnesses in the respective intervals
are 011, 012, 01011, 01033.
Short lengths. In the same four arm formula take fi = Qai 1, M = Qm , with all ai ≥ 1 and
P
m = n − 1 − ai ≥ 0. At n = 13, 15, 17, 19 the 495, 1001, 1820, 3060 choices give minima
161436408,

1859120256,

21434550648,

247262784888.

Each is attained at (1, 2, 1, 2, n − 7). Subtract F (i, h − i) of Section 8 for the excesses.
Order eleven. Use the operator Q′ and sizes N ′ of Section 13 at (10, 1, 14). With f =
Q′ 1 ⊙ (Q′ )2 1 the second count is (N ′ )T (f ⊙ (Q′ )4 f ). The first four of the 235 counts, sorted
with multiplicities, are 178966000, 179000000, 179253000, 179336750. The fourth is the path.

16


Lluis Eriksson

Trees with the fewest homomorphisms

B Reconstructing the lists
Costs. In units of 10−4 , the raw CE , CO of D1 at t = 0 lie in (463, 464), (95, 96). The
two weighted costs lie in (169, 170), (389, 390). Their mean is in (279, 280). The reserve of
168 per missing leaf is deliberately conservative. The two µs are in (1.356001, 1.356002) and
(2.298926, 2.298927), and 10000(log(68.3) − B) lies in (1959, 1961).
Multiset generator. Give each retained arm the pair (s, i) of leaf count and index starting
at zero within its list. Write G(x, c, a, r) for the following ordered generator. The arguments
are leaves needed, size cap, first allowed index at the cap, and leaves still unselected including
those outside the group. Carry a prefix, initially empty, with sum of bounds b = 0.
1. If x = 0, emit the prefix and return.
2. Loop s downwards from min(x, c) to 1. Loop i upwards from a if s = c and zero otherwise,
through the last index of list s.
3. If b + bs,i + 168(r − s) < 1961, append (s, i) and add its bound. Visit G(x − s, s, i, r − s)
immediately. Restore the prefix and bound before continuing.
The recursive call allows the same index again. Thus every multiset has one possible sorted
traversal. A passing complete group has passing prefixes since each added bound is at least 168
times its size.
For k = 1 take the single vertex. For k = 2, . . . , 5 call G(k, k − 1, 0, max(5, 2k)). For each
P
emitted group multiply messages in prefix order, starting at 1, and take t = 1+ (ti −1). Extend
in order D, D2 , DJ, J, applying Section 11 after each separate choice. Append immediately on
acceptance. The first list has bounds 169, 261, 326, 326. For roots use G(ℓ, ⌊ℓ/2⌋, 0, ℓ) and no
extension. For instance the odd histogram at nine leaves is 3, 28, 12 at t = −3, −5, −7. At ten
leaves it is 4, 2 at −7, −9.
Replay from this PDF. Save all attachments together in an empty directory, for example
with Poppler’s pdfdetach in its save all mode. Run python3 verify.py there (Python 3.12,
standard library). It recomputes certificate.json and trace.tsv before comparing them.
The trace records all 1764 attempted extensions and 9677 surviving root groups. As a second
Q
count, test_minima.py expands s,i (1 − X s Y bs,i )−1 over eligible indices. Sum coefficients at
leaf degree x and cost degree below 1961 − 168(r − x) for the initial call.
Formal scope. In Lean 4.36.0, TreeMinima.lean proves the quotient recurrence, strict
minimizing split and path comparison for the unit arm family, and integer lemmas on parity and
budgets. The kernel computes all seven triples of Section 8 in seed_rows. The last imbalance
lemma assumes the summed arm inequality. Audit.lean reports dependencies. The graph
interpretation, analysis, interval bounds and exhaustive lists are outside this formalization.

17

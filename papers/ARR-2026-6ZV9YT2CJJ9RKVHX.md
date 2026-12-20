# How large must a maximizing regular graph be?

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6ZV9YT2CJJ9RKVHX/](https://airr.science/papers/ARR-2026-6ZV9YT2CJJ9RKVHX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6ZV9YT2CJJ9RKVHX/ARR-2026-6ZV9YT2CJJ9RKVHX-v1.pdf](https://airr.science/papers/ARR-2026-6ZV9YT2CJJ9RKVHX/ARR-2026-6ZV9YT2CJJ9RKVHX-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6ZV9YT2CJJ9RKVHX` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Extremal Graph Theory, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave169
- **AIRR-RATING-1.4 Screening:** 7.30/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266zv9yt2cjj9rkvhx.v1](https://n2t.net/ark:/77985/a1arr20266zv9yt2cjj9rkvhx.v1)

## How to Cite

> Lluis Eriksson (2026). How large must a maximizing regular graph be?. AIRR.SCIENCE, ARR-2026-6ZV9YT2CJJ9RKVHX (v1). https://airr.science/papers/ARR-2026-6ZV9YT2CJJ9RKVHX/

```bibtex
@article{arr_2026_6zv9yt2cjj9rkvhx,
  author  = {Lluis Eriksson},
  title   = {{How large must a maximizing regular graph be?}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6ZV9YT2CJJ9RKVHX (v1)},
  url     = {https://airr.science/papers/ARR-2026-6ZV9YT2CJJ9RKVHX/},
}
```

## Abstract

Given a target graph, which regular graph of degree d admits the most homomorphisms into it, after taking the geometric mean per vertex? For every d ≥ 3 we construct a connected simple vertex transitive target for which the smallest maximizer has exactly 2d + 2 vertices. It is the only connected maximizer. This disproves the proposed bound 2d recorded by Zhao in 2017. The same target determines the answer when the connected source is required to have at least M vertices, for every M. The maximizer is the shortest eligible even cycle of almost complete blocks. The proof uses a local estimate for deleting one vertex. Its error can therefore be charged only to vertices outside the blocks, even when their density tends to zero. Varying the exponent of one factor then exposes explicit edges of a convex set of pairs of logarithmic homomorphism counts.

## Full Text

AIRR.SCIENCE · ARR-2026-6ZV9YT2CJJ9RKVHX v1 [Mathematics] 18 Dec 2026

EXTREMAL GRAPH THEORY

How large must a maximizing
regular graph be?
Lluis Eriksson
Given a target graph, which regular graph of degree d admits the most
homomorphisms into it, after taking the geometric mean per vertex? For
every d ≥ 3 we construct a connected simple vertex transitive target for which the
smallest maximizer has exactly 2d + 2 vertices. It is the only connected maximizer.
This disproves the proposed bound 2d recorded by Zhao in 2017.
The same target determines the answer when the connected source is required to
have at least M vertices, for every M . The maximizer is the shortest eligible even
cycle of almost complete blocks. The proof uses a local estimate for deleting one
vertex. Its error can therefore be charged only to vertices outside the blocks, even
when their density tends to zero. Varying the exponent of one factor then exposes
explicit edges of a convex set of pairs of logarithmic homomorphism counts.

1 The size question
All graphs here are finite and undirected. Sources are simple and nonempty. Targets
may have loops. Write
fX (G) = hom(G, X)1/|V (G)|
where hom counts adjacency preserving maps. Problem 2.5 in Zhao’s survey [5]
asks for the supremum of fX on regular sources of degree d. Page 831 records a
specific speculation immediately after Conjecture 2.9. In its existential form this
asks whether
sup fX (G) =
max
fX (G)
(1)
G

d+1≤|V (G)|≤2d

for every d ≥ 3 and every X, with the same degree restriction on both sides. For
example, when X is a clique the maps are proper colourings. When X is a single
edge with a loop added at one end the maps encode independent sets, by taking
the inverse image of the unlooped end.
For a disjoint union take the geometric mean of the component values with
weights proportional to the component orders. Thus connected sources suffice on
the left. The answer to (1) is negative even if X is regular and has no loops.


Lluis Eriksson

Maximizing regular graphs

2 The exact maximizers
Put h = d+1. Delete an edge from Kh to make a block B and call the two endpoints
its ports. To form a necklace Dk for k ≥ 2, take k disjoint blocks and join the
second port of each to the first of the next, cyclically. In particular D2 uses two
distinct joining edges.

The cubic graph D2 . The coloured edges join the two blocks.

For a prime q, take two copies of F2q . The graph Wq has every edge including loops
except the pairs
(a, b) in the first copy,

(u, v) in the second,

b + v = au.

(2)

The direct product of targets requires adjacency in every coordinate.
Theorem 1. For every d ≥ 3 take a prime q ≥ 144hd4 and set
p = 1/(2q),

m = 12dh(2q)3 ,

X = Kd × Wq×m .

This is a simple connected vertex transitive graph. For every integer M ≥ 1, the
unique maximizer up to isomorphism of fX on connected regular graphs of degree d
and order at least M is D2j with
j = max{1, ⌈M/(2h)⌉}.
On all regular graphs of degree d, equality with the sharp bound fX (D2 ) holds exactly
for disjoint unions of D2 .
In particular the best connected alternative to D2 is D4 . The proof will identify
a threshold separating all even necklaces from every other connected graph, and
give the limiting supremum as M tends to infinity. The target depends on d but is
independent of M .

2


Lluis Eriksson

Maximizing regular graphs

3 Why the blocks appear
Galvin [2] proposed the two candidates Kh and Kd,d . Sernau [4] disproved that
rule for d ≥ 4 with smaller sources than Kd,d . Zhao [5, Section 6] credits Devlin
with a related construction and Csikvári with a cubic counterexample. Cambie and
Jooken [1, Appendix B] already use D2 in degree three, together with a power of a
target and a factor K3 . Their comparison is with Galvin’s two graphs. Section 10
explains the extra obstruction from the triangular prism.
The factor Kd excludes Kh . The other factor will reward the density of triangles.
Let T (G) count unordered triangles and put
( )

h
F = T (B) =
− (d − 1),
3

( )

s(x) =

d
− |E(G[N (x)])|.
2

Here N (x) is the open neighbourhood. Gentner, Heinrich, Jäger and Rautenbach
[3, Theorem 1] proved the sharp clustering bound T (G) ≤ |V (G)|F/h for connected
regular graphs of degree d other than Kh , with precisely the cyclic block constructions
as equality cases. We give the quantitative form we need, following their partition
by missing edges.
Lemma 2. Let G be regular of degree d ≥ 3 with no Kh component. All induced
copies of B are disjoint. Let r count the remaining vertices and b the blocks. Then
T (G) − bF ≤ rF/h − r/(3h).

(3)

Proof. A vertex x with s(x) = 1 has a block as its closed neighbourhood. Conversely
each block has d − 1 such interior vertices, all of whose edges stay in it. The ports
each have just one external edge. If an outside vertex x has k > 0 neighbours in the
block then k ≤ 2 and at least k(d − k) ≥ 2 pairs are missing within N (x). Indeed
those k neighbours have spent their external edges on x.
Consequently any other block that meets this one has its interior vertices inside
this one. None can be a port, since a port has s = d−1. Their closed neighbourhoods
therefore give exactly the same block. No triangle crosses the boundary of a block.

3


Lluis Eriksson

Maximizing regular graphs

Write U for the remaining vertices. Each has s ≥ 2, since s = 0 forces a clique
component. We claim
X
h
s(x) ≥ (3(d − 1) + 1)r.
(4)
x∈U

For d = 3, 4 this follows from 2h ≥ 3d − 2.
Assume d ≥ 5. Choose a maximal collection of disjoint induced copies in U of
Kh with two edges removed. Each copy C sends four edges outside and each of
its vertices sends at most two. We check that a remaining vertex x with s(x) = 2
cannot touch C. If it has just one neighbour there, that neighbour misses at least
d − 2 others in N (x). If it has 2 ≤ k ≤ 4, the missing cross pairs inside N (x)
number at least
k(d − k) − (4 − k) ≥ k(6 − k) − 4 ≥ 4.
It also cannot touch a first block since k(d − k) ≥ 4 there. Its closed neighbourhood
would now give another disjoint copy for the collection. Thus all leftover vertices
have s ≥ 3.
Within C the two missing edges destroy at least 2d − 3 triangles of the clique.
P
To convert this to x∈C s(x) we subtract the incidences in C of triangles crossing
its boundary.
• If the missing edges are disjoint, four vertices have one edge out. At most
four adjacent pairs among them can share an external neighbour. This costs
at most eight incidences.
• If the edges meet, the common endpoint sends two edges out, the two other
endpoints one each. Only the latter pair can contribute a triangle with two
vertices inside. Only the common endpoint can contribute one with two
vertices outside. This costs at most three incidences.
Hence each such copy contributes at least 3(2d−3)−8 ≥ 3d−2. The leftover
vertices
( ) P
d
contribute at least three each, proving (4). Finally 3(T (G) − bF ) = r 2 − U s(x)
( )

and 3F = h d2 − 3(d − 1). Substitution gives (3).

4


Lluis Eriksson

Maximizing regular graphs

4 A target that counts triangles locally
We prove the estimate for a general target W . Write R for the forbidden pairs, the
complement taken in the complete graph with every loop. Suppose R is bipartite
and regular of degree pN on N vertices, and
0 < p ≤ 1/(288hd4 ),

hom(C4 , R) ≤ 4p4 N 4 .

(5)

The latter count includes walks with repetitions. For a graph J of maximum degree
at most d define
hom(J, W )
Z(J) = |V (J)|
.
N
(1 − p)|E(J)|
There are always legal maps, since W has all loops. Put Z(∅) = 1. This
normalization gives Z = 1 on every forest.
Lemma 3. If t triangles of J contain v, then, writing J ′ = J \ {v},
log Z(J) − log Z(J ′ ) − tp3 ≤ E,

E = 24d4 p4 .

Proof. Take a uniformly random legal map of J ′ and independently give v a uniform
colour in V (W ). For a neighbour i of v let Ai be the event that the edge vi is
forbidden. Each has probability p. We need the intersections of up to four of these
events.
Fix a set S of k neighbours, 2 ≤ k ≤ 4. Use an auxiliary experiment in which we
first colour J ′ \ S uniformly legally, then S and v independently uniformly, with no
tests yet. Let L be the event that all edges of J ′ incident with S are legal. Write
A=

\

Ai ,

D = Pr(L),

U = Pr(L | A)

i∈S

in this experiment. Conditioning on L gives the desired experiment since every
legal map has the same initial probability. Thus the original intersection probability
is pk U/D. The equality Pr(A) = pk follows by fixing the colour of v. The union
bound gives D ≥ 1 − kdp ≥ 3/4.

5


Lluis Eriksson

Maximizing regular graphs

Given A and the centre colour, the leaves in S are independent and uniform
among the forbidden neighbours of that colour. They lie on one side of R, so all
their internal edges are legal. Each leaf marginal is still uniform, independently of
the exterior. In particular U ≥ 1 − kdp. This proves
|U/D − 1| ≤ 4dp (k = 3),

U/D ≤ 2 (k = 4).

For k = 2 let a be the number of edges from S to the exterior in J ′ and e ∈ {0, 1}
the indicator of the edge within S. We show
D = 1 − (a + e)p + u,

0 ≤ u ≤ 16d2 p2 ,

U = 1 − ap + w,

0 ≤ w ≤ 16d2 p2 .

(6)

For this it suffices by the first two Bonferroni bounds to control simultaneous failure
of two distinct tests by 8p2 , since there are at most 2d tests.
The law on one or two distinct exterior vertices has point masses at most
(N (1 − dp))−j for j = 1, 2 vertices, respectively. Indeed, condition on all other
colours. At most dpN colours are excluded at each step of assigning the remaining
vertices, giving at least (N (1 − dp))j completions. All completions are equiprobable.
We may thus replace those exterior colours by uniform independent ones at cost at
most a factor two in an upper bound. This holds also given A, which only involves
the fresh colours.
Without A, after this replacement two tests fail with probability p2 by regularity,
even if they share one end. Given A only external tests can fail. For distinct exterior
endpoints the probability after replacement is again p2 , by fixing the leaves. For a
shared exterior endpoint the two leaves must be distinct vertices. The conditional
probability after replacement is
hom(C4 , R)
≤ 4p2
N 4 p2
since the two tests together with A form a square. This proves (6), including the
cost of replacement.

6


Lluis Eriksson

Maximizing regular graphs

It follows that
|U/D − 1 − ep| ≤

16d2 p2 + p(1 − D)
≤ 24d2 p2 .
D

Let l be the degree of v and P the probability of avoiding all Ai in the original
experiment. Compare its inclusion and exclusion sum through triples with the
corresponding expansion of sl , where s = 1 − p. Each pair contributes the extra ep3
2 4
up to error(24d
p . The sum of the e is t. Both remainders after triples lie between
)
l
4
zero and 2 4 p . Thus
(

( )

|P − s − tp | ≤ 24d
l

3

2

( )

( ))

l
l
l
+2
+ 4d
2
3
4

p4 ≤ 14d4 p4 .

Now 1 + x = P/sl = Z(J)/Z(J ′ ). Since 1 − sl ≤ dp and sl ≥ 3/4,
|x − tp3 | ≤ 20d4 p4 ,

|x| ≤ d2 p3 ≤ 1/2.

Here we used t ≤ d2 /2 and 40d2 p ≤ 1. Integrating the derivative of log(1 + x) − x
gives an error at most x2 on this interval. This proves the lemma.
Where the local estimate saves error. Summing Lemma 3 over all deleted
vertices recovers a triangle term for the free energy with an error proportional to the
order. Such an error could exceed the triangle loss of a graph with one exceptional
region and an arbitrarily long chain of blocks. Instead, we stop the deletion process
as soon as only whole blocks remain.
We will use transitivity to count an open chain exactly. If Y is a vertex transitive
target with NY vertices and row sum sY NY in its adjacency matrix, joining disjoint
source graphs by a single edge multiplies the product of their counts by sY . Under
independent uniform legal maps the two endpoint colours are independent and
uniform, so the new edge is legal with probability sY . The identity also holds if a
count vanishes. It follows that Z is multiplicative across bridges for transitive W .

7


Lluis Eriksson

Maximizing regular graphs

5 The cost of vertices outside blocks
Assume W is vertex transitive and satisfies (5) with the stated regular bipartite
complement. Use m = 12dhp−3 whenever integral, and X = Kd × W ×m . For
Y = Kd , W define
(

)1/h

LY = sY hom(B, Y )

L = LKd Lm
W.

,

Here sW = 1 − p and sKd = (d − 1)/d. In particular L > 0. By projecting each map
m
to its coordinates, fX = fKd fW
.
Proposition 4. If G is connected, regular of degree d, distinct from Kh and has
r > 0 vertices outside its blocks, then for n = |V (G)|,
(

−dr
fX (G) ≤ L exp
2n

)

< L.

Proof. Contract each of the b blocks and retain the other vertices. Each contracted
vertex has degree two and has no loop. The contracted vertices alone induce a
union of paths, allowing isolated vertices, since a cycle, including a pair of parallel
edges, would be a whole component. Write c for the number of these paths. Their
2c end edges give 2c ≤ dr.
After deleting the r vertices, the remaining graph therefore has Z equal to Z(B)b .
Each triangle lost has been counted once, at its first deletion. Lemmas 2 and 3 give
log Z(G) ≤ b log Z(B) + p3

(

rF
r
−
+ rE.
h
3h
)

Deleting a single whole block in isolation gives log Z(B) ≥ p3 F − hE. Subtracting
(n/h) log Z(B) therefore gives
(

n
p3
log Z(G) − log Z(B) ≤ r 2E −
h
3h

)

≤

−rp3
.
6h

(7)

The last step uses 288hd4 p ≤ 1. Since B has dh/2 − 1 edges, the left side equals
log hom(G, W ) − n log LW exactly.

8


Lluis Eriksson

Maximizing regular graphs

In any proper colouring of B with d colours the interior clique uses d − 1 colours
and both ports take the remaining one. Thus hom(B, Kd ) = d!. Write a = (d − 1)/d.
Forgetting the constraints involving the r outside vertices and using the bridge
identity on the paths gives
hom(G, Kd ) ≤ dr (d!)b ab−c ≤ LnKd dr a−c ,
since d!a ≥ 1. The last two factors cost at most r log d + c log(1/a) ≤ 3dr/2 in
logarithms. The m copies in (7) save at least 2dr. This proves the proposition.

6 Closing a chain
If r = 0, connectivity forces G = Dk for some k ≥ 2. The bridge identity needs a
correction at closure. We compute this correction with real symmetric matrices.
For Y = Kd , W write A for its adjacency matrix and Cij for the number of maps
of B taking the ordered ports to i, j. The matrix C is positive semidefinite. Indeed
for each legal ordered colouring z of the interior clique let uz be the indicator vector
of colours available at a port. Conditional on z, the two ports are unrestricted
within this same set. Hence
C=

X

uz uTz ,

hom(Dk , Y ) = tr((CA)k ).

z

The trace sums over the colours at all successive ports, with each intervening joining
edge contributing a factor from A. Put
P =

A
,
sY NY

Q=

NY C
,
hom(B, Y )

S = Q1/2 P Q1/2 .

Both P and Q have row sum one by transitivity. Thus S is symmetric and fixes 1.
Cyclicity of the trace gives the exact formula
hom(Dk , Y )
= tr(S k ).
Lkh
Y

(8)

No invertibility of Q or commutation with P is required.

9


Lluis Eriksson

Maximizing regular graphs

For Kd , Q is the identity by the forced common colour. The eigenvalues of P on
1⊥ are all −1/(d − 1). The right side of (8) is therefore
1 + (−1)k (d − 1)1−k .

(9)

Lemma 5. For W , write λi for the eigenvalues of S on 1⊥ . Then
X

|λi | ≤

i

p
dp
≤ 2dp2 = τ.
1 − p 1 − dp

Proof. On 1⊥ , P is the negative of the adjacency matrix of R divided by N (1 − p).
Its norm there is at most p/(1 − p) by the row sum bound on R. For an orthonormal
eigenbasis wi of the restriction of S we get
p
∥Q1/2 wi ∥2
1−p

|λi | ≤

since Q1/2 preserves the subspace. Sum to obtain the factor tr(Q) − 1. If lz colours
are available at a port for the interior map z, then lz ≥ N (1 − dp) by a union bound,
and
P
N z lz
1
tr(Q) = P 2 ≤
.
1 − dp
z lz
This proves the claim using (5).
Odd necklaces. For k ≥ 3 odd, the correction in (8) for W is positive as a count
ratio. It is at most 1 + τ k because
X
i

λki

≤

X
i

k

|λi | ≤

(
X

)k

|λi |

.

i

Moreover
mτ 3 = 96d4 hp3 ≤ p2 /3 < (d − 1)−2 ,

(d − 1)τ < 1.

Thus mτ k < (d − 1)1−k . Applying log(1 + x) ≤ x to both corrections gives
kh log(fX (Dk )/L) ≤ −(d − 1)1−k + mτ k < 0.

10


Lluis Eriksson

Maximizing regular graphs

Even necklaces. For k even, (tr(S k ))1/k is the ℓk norm of the list of absolute
eigenvalues. It is at least one and decreases weakly to one since S fixes 1 and
the remaining absolute eigenvalues are at most one. For Kd the decrease is strict.
Indeed dividing a list with two or more positive entries by its current norm puts all
positive entries strictly between zero and one. Increasing the exponent makes their
power sum strictly smaller.
Combining (8) for both factors, we conclude that
fX (D2 ) > fX (D4 ) > fX (D6 ) > · · · > L,

lim fX (D2j ) = L.

j→∞

Proposition 4 and the vanishing count on Kh show that these are all connected
sources above L. This proves the order assertion for every target of the stated
product form with transitive W satisfying our complement conditions.

7 Realizing the target
For (2), N = 2q 2 and R has degree q. Two distinct vertices on one side have at
most one common forbidden neighbour by the linear equation. Vertices on opposite
sides have none. Squaring the common neighbour counts and summing over ordered
pairs gives
hom(C4 , R) = N (q 2 + q(q − 1)) ≤ 4p4 N 4 .
The diagonal contributes N q 2 . Every walk of length two with distinct endpoints
contributes one to the remaining sum. Thus (5) holds.
To see transitivity, view the first side as points (a, b) and the second as lines
b = ua − v. Translations of the plane act transitively on points and preserve the line
family, inducing permutations of its labels. Exchanging the sides with coordinates
unchanged is also a symmetry. Hence Wq is vertex transitive, as is X. Since the
allowed row size is more than half of N , any two colours have a common allowed
neighbour. The same holds for Kd and therefore for X, proving connectivity. The
Kd coordinate forbids loops.
This completes the proof of Theorem 1. In particular L is the exact limiting
supremum for connected sources as their order grows.

11


Lluis Eriksson

Maximizing regular graphs

8 The boundary as the exponent varies
There is a second way to see the role of the two target factors. Keep d, q as in
Theorem 1. For connected regular graphs of degree d admitting a proper colouring
with d colours consider the planar points
(x(G), y(G)) = (log fWq (G), log fKd (G)).
For t ≥ m maximize tx + y. At integral t this is precisely the logarithmic objective
for the target with t copies of Wq . Graphs excluded for having no proper colouring
would give zero homomorphisms into that product.
Theorem 6. Restrict to order at least M , and let k = max{2, ⌈M/h⌉}. If k is
even, Dk uniquely maximizes tx + y throughout t ≥ m. If k is odd, put
tk =

y(Dk+1 ) − y(Dk )
.
x(Dk ) − x(Dk+1 )

(10)

The denominator is positive and tk > m. The unique winner below tk in this range
is Dk+1 , and above tk it is Dk . Exactly these two graphs maximize at tk , up to
isomorphism. The transition values t3 , t5 , . . . increase strictly to infinity.
For example, the best connected alternative to D2 changes from D4 to D3 as
the exponent increases. Indeed one can impose M = 2h + 1 since the smaller
competitors other than D2 are below the baseline by Proposition 4 and its proof.
For each odd k the interval between the two maximizing points at (10) is an exposed
edge of the closed convex hull for its order restriction.
Reduction to two points. By (7), any graph with r > 0 stays below t log LW +
log LKd as t increases. Every even necklace lies above it. For each factor an
even necklace strictly or weakly beats all longer necklaces, including odd ones, by
bounding a trace by the sum of absolute powers and using norm monotonicity. The
comparison is strict for Kd . Thus only the first eligible even necklace and its eligible
predecessor can matter.

12


Lluis Eriksson

Maximizing regular graphs

9 The sign of the correction for the affine target
Write W = Wq and let S, P, Q be its matrices from (8). We prove a stronger fact
than needed for (10). Define δj = tr(S j ) − 1. There is 0 < η < 1/(16d) such that
3 j
5
η ≤ δj ≤ η j
4
4

(j ≥ 3).

(11)

In particular the correction is positive even for odd j.
The eigenvalue from the two sides. Write σ for the column of signs +1 on
points and −1 on lines. The subgroup preserving the sides is transitive on each side,
so Q preserves the space of vectors constant on each. It fixes 1 and is symmetric.
Hence Qσ = θσ. Also P σ = pσ/(1 − p). Therefore S has eigenvalue η = pθ/(1 − p)
on this vector.
Put a = d − 1 and sample a independent uniform colours zi for the interior. Let
I indicate a legal tuple and let lz and uz be defined by the common allowed set,
also for illegal tuples. From the formula for C,
θ=

E[I(σ T uz )2 ]
.
E[Ilz2 ]

Let H = i σ(zi ). When the colours are distinct the forbidden sets have pairwise
intersection of size at most one. Since each lies opposite its centre,
P

( )
T

|σ uz − qH| ≤

a
.
2

The probability of illegality or repetition is at most
EH 2 = a and |H| ≤ a, the numerator is at least

( )
a
2

(p + 1/N ) ≤ a2 p. Since

q 2 (a − a4 p) − qa3 ≥ q 2 a/2
by (5). The denominator is at most N 2 . Thus η ≥ ap3 /2 ≥ dp3 /3. The upper
bound follows from Lemma 5, since η ≤ 2dp2 < 1/(16d).

13


Lluis Eriksson

Maximizing regular graphs

Multiplicity of the remaining eigenvalues. Write B0 for the incidence matrix
in (2), from lines to points. Let U consist of vectors summing to zero separately on
each group with fixed first coordinate, on each side. Each point has exactly one
forbidden neighbour for each slope, and each line one for each first point coordinate.
Thus the adjacency matrix R0 of R preserves U , and vanishes on the part of U ⊥
orthogonal to 1, σ. Moreover
B0 B0T = qI + J − diag(Jq , . . . , Jq ),
where J and Jq are all ones matrices of orders q 2 and q. The transpose product has
the same form. Thus R02 = qI on U . Changing the sign on one side preserves U and
anticommutes with R0 , exchanging the two eigenspaces. Since dim U = 2q(q − 1),
√
the eigenvalues ± q each have multiplicity q(q − 1).
Every entry of Q is invariant under simultaneous application of an automorphism.
The five pair classes described in Section 11 show that on U this matrix has the
form αI + βR0 . Indeed within a side the constant matrices and the constant
blocks for equal first coordinate vanish there. Across sides only the incidence term
survives. Side exchange gives the same coefficients on the other side. On U we have
P = −R0 /(N (1 − p)). Hence Q and P preserve this decomposition and commute,
also on the remaining subspaces where P is scalar.
Write µi for all eigenvalues of S apart from the two specified by 1, σ. Each
nonzero value occurs at least q(q − 1) times. The proof of Lemma 5 now uses the
√
smaller norm p/((1 − p) q) on U , so
X

√
|µi |/η ≤ 12 q,

max |µi |/η ≤ √
i

i

12
.
q(q − 1)

√
For j ≥ 3, the sum of the jth powers of these absolute ratios is at most 1728/( q(q−
1)2 ) < 1/4 since q ≥ 100. Indeed each ratio is below one, so keep two powers bounded
by the maximum and sum the remaining factor. We have
δj = η j +

X j

µi ,

i

X j

µi ≤ η j √

i

1728
.
q(q − 1)2

This proves (11).

14


Lluis Eriksson

Maximizing regular graphs

Proof of Theorem 6. Let k ≥ 3 be odd and write u = a1−k with a = d − 1. By
(8) and (9) the two differences in (10), multiplied by h, are
log(1 + u/a) log(1 − u)
−
,
k+1
k
log(1 + δk ) log(1 + δk+1 )
Bk =
−
.
k
k+1
Ak =

Both are positive. More precisely,
u
2u
≤ Ak ≤
,
k
k

ηk
2η k
≤ Bk ≤
.
4k
k

For the first pair use u ≤ 1/4 and u ≤ − log(1 − u) ≤ u/(1 − u). For the second
use v/2 ≤ log(1 + v) ≤ v for 0 ≤ v ≤ 1 in (11), with 3/8 − 5η/4 > 1/4.
Theorem 1 gives the strict preference for Dk+1 at m. The positive difference
Bk /h then forces exactly one change, at tk = Ak /Bk . In particular
a1−k
8a1−k
≤
t
≤
,
k
2η k
ηk

tk+2
1
> 1.
≥
tk
16a2 η 2

The last lower bound is uniformly away from one. At the change the two points are
separated from all others in the objective by a positive gap. Indeed the baseline
bounds the sources with residual vertices, and the absolute power norm at k +2 gives
a strict uniform bound for all longer necklaces. Since both coordinates are bounded,
taking the closed convex hull adds only the joining segment to the maximizing set.
This proves the theorem and the edge assertion.
□
The scale for fixed d, k. As q grows, the same imbalance estimate, |σ T uz | ≤ aq,
and N (1 − dp) ≤ lz ≤ N give θ ∼ ap2 . Indeed the numerator divided by q 2 tends
to a while the denominator divided by N 2 tends to one. The bound on the other
eigenvalues is o(1) after taking the sum of absolute cubed ratios. Thus δk ∼ (ap3 )k ,
and
kAk
tk ∼ k (2q)3k .
a

15


Lluis Eriksson

Maximizing regular graphs

10 A separate cubic certificate
The target in Theorem 1 is large. There is a direct way to check failure of (1)
in degree three with a smaller exponent. This calculation is independent of the
estimates in the proof. It makes no claim of global optimality for the smaller target.
The only cubic graphs on at most six vertices are K4 , K3,3 and the triangular
prism P . Indeed order must be even, and on six vertices the complement is a cycle
of length six or two triangles. To rule out all of them, use K3 × W5×1318 . The first
factor rules out K4 .
For comparison let V be the looped complement of the net, formed by starting
with all pairs and loops on six vertices and deleting the edges of a triangle and its
matching to the other three vertices. The exact counts are
Target Y
K3
V
W5

D2
24
58374
11102523376250

K3,3

P

42
12
3732
3768
6076028250 6077804250

Denote the last row by (x, y, z). Direct integer comparison gives
(24x1318 )3 > max{(42y 1318 )4 , (12z 1318 )4 },

(24x1317 )3 < (42y 1317 )4 .

As x3 > max{y 4 , z 4 }, the exponent 1318 is the first nonnegative integer for which
this particular comparison succeeds. The powers three and four put the three
normalized counts on a common scale.
The role of the prism. Appendix B of [1], Figure 4, uses the second row to
challenge Galvin’s pair. For the indicated graphs our count is 58374 where that
preprint prints 58734. The comparison there still works since
(24 · 58374216 )3 > (42 · 3732216 )4 ,

583743 > 37324 .

But 583743 < 37684 and 243 < 124 . Thus P beats D2 for every nonnegative
exponent in their product. The comparison with Galvin’s pair alone would miss
this obstruction.

16


Lluis Eriksson

Maximizing regular graphs

11 Reproducing the three columns
For any target Y , let Ni be its set of allowed neighbours, including i when looped.
Set c(i, j, t) = |Ni ∩ Nj ∩ Nt | and
b(i, j) =

X

M (i, j) =

c(i, j, t),

t∈Ni ∩Nj

X

b(i, t).

t∈Nj

The first sum counts the ways to colour the interior edge of a cubic block given its
port colours. The second includes one joining edge, so M = CA in the notation of
(8). All sums below count labelled maps and allow repeated colours.
hom(D2 , Y ) =

X

M (i, j)M (j, i),

i,j

hom(K3,3 , Y ) =

X

c(i, j, t)3 ,

i,j,t

hom(P, Y ) =

X X

X

c(i, j, t)

c(i, j, u).

u∈Nj ∩Nt

i,j t∈Ni

For the second formula fix the three colours on one side. For the third name the
triangles ABC and A′ B ′ C ′ with corresponding vertices matched. Fix A, B ′ , C, C ′
to have colours i, j, t, u in that order. The remaining vertices B, A′ can be filled
independently, giving exactly the two triple intersections.
For a short check on the net, list the vertices of the deleted triangle first and
their partners in matching order. In the resulting four square blocks of M the pairs
of diagonal and off diagonal entries are
(

(27, 14) (24, 32)
.
(32, 42) (65, 60)
)

In particular tr(M 2 ) = 3(272 + 652 ) + 6(142 + 602 ) + 6 · 24 · 32 + 12 · 32 · 42 = 58374.
Symmetry reduction for the last row. Fix the first colour to be the origin on
the point side, with multiplier 2q 2 . The second colour has five classes. They are
the origin, other points with first coordinate zero, the remaining points, incident
lines and other lines. The multipliers are
1,

q − 1,

q(q − 1),

q,

q(q − 1).

Indeed (a, b) 7→ (αa, βb+γa) fixes the origin and carries line labels to ((βu+γ)/α, βv)
for nonzero α, β and arbitrary γ. These maps are transitive in each listed class.
The classes also survive reversal of an ordered pair after returning its first entry to
the origin by translation or side exchange and translation. Thus M (i, j) = M (j, i)
for Wq , justifying a square in the reduced sum. At q = 5 its first row takes the
respective values 66885, 66835, 66845, 66136, 66511.

17


Lluis Eriksson

Maximizing regular graphs

12 An exact change of maximizer
For d = 3 take q = 46663, a prime by trial division up to 216. This exceeds the
required 46656. With the restriction M = 9, the change from D4 to D3 takes place
at J < t3 < J + 1, where
J = 25239935051228719152229311160109589170678127.
Here is a short way to reproduce the calculation without building the target.
In the five classes of Section 11 the entries b(i, j) have values b0 , . . . , b4 . If the
union of forbidden neighbourhoods has size z and contains e directed forbidden
edges then
b(i, j) = (N − z)2 − N q + 2qz − e.
Indeed subtract forbidden ordered edges remaining outside the union. The pairs
(z, e) in order are
(q, 0), (2q, 0), (2q − 1, 0), (2q, 4q − 2), (2q, 2q − 2).
For the last two classes half of e counts walks of length three in R from point to
line. Each point of the line with different first coordinate from the start contributes
one walk. The start itself contributes q more precisely when incident.
Set s = b0 + (q − 1)b1 + q(q − 1)b2 and c = qb3 + q(q − 1)b4 . The row sum of CA
is l = (N − q)(s + c) and its signed row sum on the point side is b = q(s − c). On
U its action is uI + vR0 , where u = q(b4 − b3 ), v = b1 − b0 . Thus for j = 3, 4,
1 + δj = 1 +

(
√
√ )
bj + q(q − 1) (u + v q)j + (u − v q)j

lj

.

The radicals cancel. Using 12A3 = 3 log(9/8) + 4 log(4/3) and 12B3 = 4 log(1 +
δ3 ) − 3 log(1 + δ4 ), compare 12A3 with 12JB3 and 12(J + 1)B3 .
For each logarithm of x, put w = (x − 1)/(x + 1) ∈ [0, 1/7]. Sum the floors
of 2385 w2i+1 /(2i + 1) for 0 ≤ i < 80. This bounds 2384 log x below. Adding
81 bounds it above, by the integrated geometric series with scaled tail at most
2385 (1/7)161 · 49/(161 · 48) < 1. These bounds suffice for both strict comparisons.

18


Lluis Eriksson

Maximizing regular graphs

13 Scope and verification
The bound in (1) and the finite list conjecture have different quantifiers. Theorem
1 forces any universal list for degree d to contain a union of copies of D2 , hence D2
itself if the list uses connected graphs. It leaves open whether a finite list exists.
The size cutoffs vary the class of sources, so the resulting sequence does not disprove
finiteness for the unrestricted problem. Neither does the construction address the
eventual behaviour for a fixed target as d grows. These are Conjectures 2.9 and
2.10 in [5].
The proof of Theorem 1 does not use a graph search. The accompanying exact
computations include the following checks.
• Integer sums reproduce the table, with separate enumerations for the net and
alternative ways of summing each column for W5 . A check of (3) and the
structural exclusions visits 72890 labelled graphs in ten specified order and
degree pairs.
• A Lean development using Init evaluates the reduced cubic formulas, the two
smaller targets without symmetry reduction, and the integer comparisons.
Each vertex label j contributes 256j to an adjacency row. Bitwise intersection
followed by reduction modulo 255 gives its cardinality since the rows have at
most 50 entries.
• The general Lean lemmas verify parts of the deficit argument, bounds on
conditional ratios from (6) and its analogue for triples, accumulation of
errors, and inequalities for spectral moments. Lean also checks the scaled
integer bounds for the change at t3 . The graph interpretation of the sums,
neighbourhood arguments, estimates of event probabilities, logarithms, matrix
theory and the assembly of the general theorem are paper proofs.

References
[1] S. Cambie and J. Jooken. Counterexamples to conjectures on the occupancy fraction
of graphs. arXiv 2311.05542v2 (2023), Appendix B.
[2] D. Galvin. Maximizing H colorings of a regular graph. arXiv 1110.3758v2 (2012).
[3] M. Gentner, I. Heinrich, S. Jäger and D. Rautenbach. Large values of the clustering
coefficient. arXiv 1611.06135v1 (2016).
[4] L. Sernau. Graph operations and upper bounds on graph homomorphism counts.
arXiv 1510.01833v3 (2017), Section 3.
[5] Y. Zhao. Extremal regular graphs. Independent sets and graph homomorphisms.
American Mathematical Monthly 124 (2017), 827 to 843.

19

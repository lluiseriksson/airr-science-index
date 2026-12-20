# The largest ratio of Randic index to algebraic connectivity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6V1E2ZVY2Z92QTQK/](https://airr.science/papers/ARR-2026-6V1E2ZVY2Z92QTQK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6V1E2ZVY2Z92QTQK/ARR-2026-6V1E2ZVY2Z92QTQK-v1.pdf](https://airr.science/papers/ARR-2026-6V1E2ZVY2Z92QTQK/ARR-2026-6V1E2ZVY2Z92QTQK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6V1E2ZVY2Z92QTQK` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave200
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266v1e2zvy2z92qtqk.v1](https://n2t.net/ark:/77985/a1arr20266v1e2zvy2z92qtqk.v1)

## How to Cite

> Lluis Eriksson (2026). The largest ratio of Randic index to algebraic connectivity. AIRR.SCIENCE, ARR-2026-6V1E2ZVY2Z92QTQK (v1). https://airr.science/papers/ARR-2026-6V1E2ZVY2Z92QTQK/

```bibtex
@article{arr_2026_6v1e2zvy2z92qtqk,
  author  = {Lluis Eriksson},
  title   = {{The largest ratio of Randic index to algebraic connectivity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6V1E2ZVY2Z92QTQK (v1)},
  url     = {https://airr.science/papers/ARR-2026-6V1E2ZVY2Z92QTQK/},
}
```

## Abstract

1pt. We determine the maximum of R(G)/a(G) over connected simple graphs of every order n 3. The path is optimal through order 40. Two triangles joined by a path take over at 41. At 103 each triangle is replaced by a copy of K_4 with one edge subdivided. Each maximizer is unique up to isomorphism. This gives the sharp bound sought in the ratio part of Conjecture 4 of Aouchiche, Hansen and Zheng, whose proposed path bound has known counterexamples. An ordered Laplacian comparison reduces the problem to six graphs. We also classify all sequences with bounded additive deficit. Their limiting deficits come from two finite Dirichlet problems. The gap between the largest and second largest values tends to 43.

## Full Text

AIRR.SCIENCE · ARR-2026-6V1E2ZVY2Z92QTQK v1 [Mathematics] 19 Dec 2026

The largest ratio of Randić index
to algebraic connectivity
Lluis Eriksson
Abstract. We determine the maximum of R(G)/a(G) over connected simple graphs
of every order n ≥ 3. The path is optimal through order 40. Two triangles joined
by a path take over at 41. At 103 each triangle is replaced by a copy of K4 with one
edge subdivided. Each maximizer is unique up to isomorphism. This gives the sharp
bound sought in the ratio part of Conjecture 4 of Aouchiche, Hansen and Zheng, whose
proposed path bound has known counterexamples. An ordered Laplacian comparison
reduces the problem to six graphs. We also classify all sequences with bounded additive
deficit. Their limiting deficits come from two finite Dirichlet problems. The gap between
the largest and second largest values tends to 43.

1 The sharp bound
Let G be a simple connected graph on n vertices with degrees dv . Write a(G) for the
second smallest eigenvalue of the ordinary Laplacian LG and set
∑

R(G) =

√

uv∈E(G)

1
,
du dv

ρ(G) =

1
,
a(G)

F (G) = R(G)ρ(G).

For rooted graphs A, C, join their roots by a path with n − |A| − |C| ≥ 1 new internal
vertices. Denote the result by Hn (A, C). Let L be a single vertex, T a triangle rooted
at any vertex and B the graph obtained by subdividing one edge of K4 , rooted at the
new vertex. Thus Hn (L, L) = Pn .
Theorem 1. For every n ≥ 3, the maximum Mn of F equals F (Hn (A, A)) with A as in
the table. Equality characterizes this graph up to isomorphism.
3 ≤ n ≤ 40

L

···

41 ≤ n ≤ 102

T

···

103 ≤ n

B

···

The marked roots delimit the joining path. Its length is schematic.

For an explicit algebraic value, divide n/2 − 2u(A) from Section 2 by the least positive
root of det(K − tD) = 0 for the two equal ends in Section 6. For A = L this recovers
the expression on page 2.


Lluis Eriksson

Randić index and algebraic connectivity

2 The problem and the mechanism
In 2007 Aouchiche, Hansen and Zheng [3, p. 98] conjectured that the sharp upper bound
at order n is
√
n−3+2 2
.
F (Pn ) =
4(1 − cos(π/n))
We address just this quotient in their Conjecture 4. Li, Shi and Wang [6, Conjecture 1.1
and Theorem 2.6] proved the path bound for trees and graphs of edge connectivity at
least two. For graphs with a bridge their displayed estimate uses n/2 in place of R(Pn ).
Its accompanying inference of path optimality for all sufficiently large orders fails.
Gebendorfer [4, Theorem 1.1] gave the exact comparison of the triangle with a
pendant path against Pn . It wins precisely from order 41. A public computation on
thesis problem A.619 [7] reports the same threshold for the graph with two triangles
and asserts sharpness through 40. Its checks below the threshold include small graph
censuses and restricted families at larger orders. We make no priority claim for these
witnesses or the proposed threshold. Our problem is to find the best constant for all
graphs at each order. At order 103 a different pair of ends overtakes both witnesses.
Lal, Patra and Sahoo [5, Theorem 5.2] obtained the two triangles in minimizing a
without leaves. Cubic graphs with small spectral gap and graphs of prescribed minimum
degree have their own theory of path structures [2, 1]. Our optimization permits every
degree and balances two quantities. The degree two vertices on the long path turn out
to force a discrete choice at each end.

2.1 The degree cost of an end
The elementary identity
∑
n
p(du , dv ),
− R(G) =
2
uv∈E(G)

p(i, j) = 21 (i−1/2 − j −1/2 )2

(1)

follows by summing 1/dv over incidences. Put ℓ = p(1, 2) and c = p(2, 3). We will use
the integer bounds
ij
⌊109 p(i, j)⌋

12

23

24

34

42893218

8418376

21446609

2991532

They follow by squaring, with details in Section 6. In particular ℓ > 3c and p(2, 4) +
3p(3, 4) > 3c. The respective costs of L, T, B including the edge to a degree two vertex
are
u(L) = ℓ,
u(T ) = 3c,
u(B) = c.
Thus R(Hn (A, C)) = n/2 − u(A) − u(C). For T three edges contribute. In B all internal
edges have two cubic endpoints in the joined graph. Only the outgoing edge contributes.

2


Lluis Eriksson

Randić index and algebraic connectivity

3 Ordered cuts and inverse energy
For a vector y, write QG (y) =

2
uv∈E(G) (yu − yv ) . For any unit vector x ⊥ 1 set

∑

JG (x) = max
{2x⊤ y − QG (y)} = x⊤ L+
G x.
y
⊥
Here L+
G inverts LG on 1 and vanishes on constants. Completing the square on this
subspace gives the identity and maxx JG (x) = ρ(G) by diagonalization.
Take x to be a unit eigenvector for a = a(G), ordered so that x1 ≤ · · · ≤ xn . For
1 ≤ i < n, let bi be the size of the cut after vertex i and put

si = −

i
∑

gi = yi+1 − yi .

s0 = sn = 0,

xj ,

j=1

The sequence s is concave, positive inside, and x⊤ y = si gi . The optimum y = x/a
has gi ≥ 0. If bij counts edges crossing both cuts i < j, expansion gives
∑

QG (y) =

∑
i

bi gi2 + 2

∑

bij gi gj .

(2)

i<j

Dropping the mixed terms at this optimum and maximizing separately yields
ρ(G) ≤

n−1
∑
s2i
≤
s2i = JPn (x) ≤ ρ(Pn ).
b
i=1
i=1 i

n−1
∑

(3)

The path identity works in any prescribed order, even for an unsorted vector, since gaps
are free variables. Summing LG x = ax over the first i vertices cancels all internal edges.
Each edge leaving this set spans at least the next gap, so
bi (xi+1 − xi ) ≤ asi .

(4)

These formulas hold from the other end upon reversing indices and negating x.
Lemma 2. If F (G) ≥ F (Pn ), some two consecutive cuts have size one.
Proof. Suppose otherwise. Each size one cut has a neighbouring larger cut. Adjacent
positive si differ by a factor at most two by concavity from either endpoint. Assigning
each size one cut to such a neighbour and using it at most twice gives U ≤ 8V , where
U, V sum s2i over the size one and larger cuts respectively. Then U +V /2 ≤ 17(U +V )/18.
By (3) and R ≤ n/2, this loses to the path for n ≥ 4,√since n/36 > 2ℓ. At order three
the only other graph is the triangle with F = 1/2 < 2.

3


Lluis Eriksson

Randić index and algebraic connectivity

4 Reduction to six graphs
Proposition 3. For F (G) ≥ F (Pn ) there are A, C ∈ {L, T, B} with n ≥ |A| + |C| + 1
such that
R(G) ≤ R(Hn (A, C)),
ρ(G) ≤ ρ(Hn (A, C)).
Equality in both implies G ∼
= Hn (A, C).
The proof occupies this section. We isolate the sole small numerical input, proved in
Section 6. Write Wn for the path with conductance two on edge 5, 6 and one elsewhere.
Use these conductances as weights in the Laplacian. We will need
(n/2)ρ(Wn ) < F (Pn )

(8 ≤ n ≤ 25).

(5)

4.1 Splitting the cost
Choose the vertex v between consecutive unit cuts given by Lemma 2. If l, r count its
edges to the left and right and e counts edges passing over it, then l + e = r + e = 1 and
l + r > 0. Thus l = r = 1 and e = 0. Each side is connected and has one edge to v. Call
a side with this edge an arm. Its size excludes v. Compute costs using the full degrees.
We describe the left arm, using the reversed convention from Section 3 for the right.
If the arm contains a leaf, use L. Its edge costs at least ℓ. If there is no leaf and the
cost is at least 3c, use T . The arm has at least three vertices, as a set of size one or two
with one outgoing edge cannot have minimum degree two.
The remaining case. Suppose there is no leaf and the cost is below 3c. Call vertices
of degree at least three high. Count edges between degree two and high vertices in the
arm, including v as a degree two endpoint. Their number is odd, since the degree sum
on the degree two vertices including v counts internal edges twice, these transitions once
and the other edge of v once. Each transition costs at least c. Hence there is exactly
one.
It follows that the arm consists of a connected high subgraph followed by a chain
of degree two vertices ending at v. Indeed each component of either type must meet
the sole transition and the degree two component is a path, possibly just v. The high
subgraph has at least four vertices by the degree sum with one outgoing edge. At size
four it must be K4 with one vertex of full degree four. Its cost including the transition
is p(2, 4) + 3p(3, 4) > 3c. Hence it has at least five vertices. Use B. In each case the
chosen end fits and costs no more than the arm. This proves the assertion about R.

4


Lluis Eriksson

Randić index and algebraic connectivity

4.2 Comparing the energies
Use the original vertex order for the comparison graph, with the chosen ends placed
at the extremes. Put y = x/a. Each arm has its own gaps, including its last gap to v.
The lists are disjoint. Place v at the same position in both graphs, using any surplus
vertices on each side as ordinary path vertices. No edge crosses from one arm to the
other. Within an arm keep the term gi2 for every ordinary path gap outside the chosen
end, using bi ≥ 1. Other terms discarded from (2) are nonnegative. We compare the
initial gaps, reserving the fifth gap as well in Section 4.3.
Ends of type L and T . There is nothing to compare internally for L. For T , the
first two vertices have degree at least two, so b1 , b2 ≥ 2 by simplicity. At least one edge
from vertex 1 goes past vertex 2. Thus the first two gaps contribute at least
2g12 + 2g22 + 2g1 g2 ,
which is precisely the triangle energy.
Ends of type B. We first record a fact about a prefix with just one outgoing edge.
It induces a connected subgraph, since every component would need a way out. If it
contains any degree two vertex then it contains the entire high subgraph. Indeed the
only edge out is a bridge separating the prefix from v. If that bridge is internal to the
high subgraph, the entire degree two chain remains on the side of v. Otherwise all high
vertices lie in the prefix. This argument uses no monotonicity of x on the chain.
Suppose first b5 = 1. The first five vertices are all high, since there are at least five
high vertices. Order the model B with internal edges
12, 13, 14, 23, 24, 35, 45,

(6)

and the outgoing edge at 5. The coefficients in (2) for its first four gaps, with diagonal
bi and upper entries bij , are
⎛
⎞
3 2 1 0
⎜
4 2 0⎟
⎟
⎜
⎜
⎟.
⎝
3 1⎠
2
All entries are lower bounds for the corresponding counts in G. The first three diagonal
bounds follow from 3i − i(i − 1). Vertex 5 has at least two neighbours among the first
four, giving b4 ≥ 2 and b34 ≥ 1. Vertex 1 has at least two edges past vertex 2 and one
past vertex 3. At most two of the edges leaving the first pair can stop at vertex 3, giving
b23 ≥ 2. This proves the energy comparison when b5 = 1.

5


Lluis Eriksson

Randić index and algebraic connectivity

4.3 When the fifth cut has several edges
The arm then has at least six vertices and n ≥ 8. For n ≤ 25, (2) gives a(G) ≥ a(Wn )
by testing the sorted x on that weighted path. This contradicts (5). For n ≥ 26 our
assumption F (G) ≥ F (Pn ) implies
a≤

n
10
1
2(1 − cos(π/n)) <
< .
n − 4ℓ
n(n − 4ℓ)
60

(7)

Write A0 = −x1 > 0, so si ≤ iA0 . Summing (4) successively yields
s5 = 5A0 −

4
∑

(

(5 − i)(xi+1 − xi ) ≥ A0 5 − a

i=1

4
∑
i(5 − i)
i=1

bi

)

.

We change only the first five gaps in this arm of the comparison graph. The original
∑
contribution to 2x⊤ y − QG (y) there is bounded above by 5i=1 s2i /bi , discarding mixed
terms. In the model take
(g1′ , g2′ , g3′ , g4′ , g5′ ) = (0, s2 /4, 0, s4 /2, s5 ).
By (6) the energy on these gaps is 4(g2′ )2 + 2(g4′ )2 + (g5′ )2 . Hence the new contribution is
s22 /4 + s24 /2 + s25 .

(8)

It is strictly larger, as the following two cases show.
If b4 ≥ 2. The first three cuts have size at least two. For the third, a unit cut would
give three high vertices by the prefix fact, impossible by their degrees. Thus s5 > 4A0 .
Subtracting (8) from the old upper bound gives at most
s21 /2 + s22 /4 + s23 /2 − s25 /2 < (6 − 8)A20 < 0.
If b4 = 1. The first four vertices are high and induce K4 by degree sum. Then
b1 , b2 , b3 are at least 3, 4, 3, respectively. Even using just 2, 2, 2, 1 in the sum for s5 gives
s5 > 24A0 /5. The old upper bound less (8) is at most
s21 /3 + s23 /3 + s24 /2 − s25 /2 < (34/3 − 288/25)A20 < 0.
Since differences specify a vector up to a constant, these replacements can be made
independently. The new objective is at most JHn (A,C) (x) ≤ ρ(Hn (A, C)). This proves
the claimed inverse inequality, strictly whenever a replacement was needed.

6


Lluis Eriksson

Randić index and algebraic connectivity

4.4 Rigidity
Suppose both bounds in Proposition 3 are equalities. No gap replacement occurred.
Thus x itself attains the minimum Rayleigh quotient of H = Hn (A, C), by the direct
comparison QH (x) ≤ QG (x). At every cut along the joining path of H, including the
edges out of the ends, summing its eigenvector equation gives
xi+1 − xi = a(H)si > 0,
since the only edge across that cut is i, i + 1. The nonnegative coefficient differences in
(2) now force bi = 1 at every such cut in G. Between successive cuts there is precisely
the degree two vertex described in the proof of the split. Consequently the intervening
path and its attachments are forced.
A singleton end must be a leaf. At a triangle end the three vertices have minimum
full degree two and one outgoing edge, forcing all three internal edges. At a B end the
first five vertices are high. Their arm costs exactly c. The single transition must meet a
cubic vertex and all other edges have equal endpoint degrees by (1). The five vertices
are therefore cubic in G. Internally their degrees are 3, 3, 3, 3, 2, so the complement
there consists of a path on three vertices and a disjoint edge. This is precisely (6) up
to relabeling, with the outgoing edge at the unique internal degree two vertex. This
completes the proof of Proposition 3.
□

5 The range from 200 onwards
The path eigenvalues in increasing order are 2(1 − cos(kπ/n)) for 0 ≤ k < n, by
substitution of the cosine vectors at half integers. Use its increasing unit second
eigenvector
√
(
)
hj = − 2/n cos (j − 1/2)π/n .
In the variational problem JHn (B,B) (h) set the first four and last four gaps to zero, taking
∑
the path optimum on the remaining gaps. This loses at most 2(2/n) 4i=1 i2 = 120/n
from ρ(Pn ), by the partial sum formula for h. In particular
F (Hn (B, B)) > (n/2 − 2c)ρ(Pn ) − 60.

(9)

Any other model has cost at least 4c and inverse at most ρ(Pn ). But 2cρ(Pn ) >
2cn2 /10 > 60 for n ≥ 200. Hence Hn (B, B) wins strictly among the six. As the path is
a competitor, the reduction applies to any maximizer and gives uniqueness.

7


Lluis Eriksson

Randić index and algebraic connectivity

6 Exact comparisons below 200
For 3 ≤ n < 200 take all unordered pairs from L, T, B that fit. We compare these
graphs and include Wn with numerator n/2 for 8 ≤ n ≤ 25. The latter comparison is
independent of Proposition 3. The calculation uses one integer per order. We give both
the certificate rule and a way to reproduce the integers.

6.1 A tridiagonal pencil
On a triangle identify its two nonroot vertices. On B in (6) identify 1, 2 and identify
3, 4. A cell of size m has mass m and consecutive cells have conductance equal to their
edge count. From the outside towards the root the data are
End

Masses

Internal conductances

Omitted eigenvalues

L
T
B

1
2, 1
2, 2, 1

none
2
4, 2

none
3
4, 3

Insert n−|A|−|C| singletons, use unit links through the middle and reverse the right end.
On vectors constant on cells the Laplacian form and squared norm become the weighted
path form K and diagonal mass matrix D. Each omitted direction is a difference of twin
coordinates and has the displayed eigenvalue by inspection. Testing a centered indicator
on either side of a joining bridge gives a ≤ n/(j(n − j)) ≤ n/(n − 1) < 3 for side size
j. Thus the least positive root of det(K − tD) indeed gives a for every model at every
order where it fits. For Wn take every mass one and use its stated conductances.
Put S = 109 . Enclose the numerator by blo /S and bhi /S by subtracting the upper
and lower bounds on the two costs from n/2. In units of 1/S the cost intervals are
[42893218, 42893219],

3[8418376, 8418377],

[8418376, 8418377].
√

For Wn use zero costs. To verify the floors on page 2 put qi = ⌊ ⌊1030 /i⌋⌋. For each
listed floor f the two integer comparisons are
2f 1030 < S(qi − qj − 1)2 ,
S(qi − qj + 1)2 < 2(f + 1)1030 .
√
They suffice since qi ≤ 1015 / i < qi + 1 and qi > qj + 1.

6.2 One threshold per order
Let t be the integer for the given n. For the claimed winner use b = blo , d = 106 (t + 1),
and for each other entry use b = bhi , d = 106 (t − 1). The certificate requires t > 1,
0 < bn2 < 12d and
det(dK − bD) positive for the winner and negative otherwise.

(10)

8


Lluis Eriksson

Randić index and algebraic connectivity

Every model contains a spanning path. In B one may use 3, 1, 2, 4, 5. Thus the
third eigenvalue is at least that of Pn , namely 4 sin2 (π/n) ≥ 16/n2 , by the variational
principle. This also holds for Wn . The shift b/d lies below every omitted mode since
12/n2 < 3. Congruence by D−1/2 shows that the sign in (10) is negative for exactly one
eigenvalue below the shift, positive for exactly two, as zero always lies below it. The
winning score exceeds (t + 1)/1000 and all the others are below (t − 1)/1000.
For reproducibility, if mj are the masses, ej the conductance from j to j + 1, and
e0 = elast = 0, start P−1 = 0, P0 = 1 and form
(

)

Pj = d(ej−1 + ej ) − bmj Pj−1 − d2 e2j−1 Pj−2 .

(11)

The final term is the required determinant. To regenerate t, start with l = 0, r = 1000n3 .
While r > l + 1, set m = ⌊(l + r)/2⌋. Use the claimed winner with b = blo and d = 106 m.
If the sequence starting at P0 has at least two sign changes after zeros are removed, set
l = m. Otherwise set r = m. Return t = l − 1. This is only a way of selecting test
integers. Only the final integer inequalities and (10) are needed for the proof.
Orders
3 ≤ n ≤ 40
41 ≤ n ≤ 102
103 ≤ n ≤ 199

Winner
LL
TT
BB

Orders tested
38
62
97

Positive

Negative

38
62
97

184
310
485

The first line includes 18 comparisons with Wn . The transition integers t at
40, 41, 102, 103 are respectively 3230029, 3478775, 53706445, 55302746. This proves (5)
and completes Theorem 1.
Independent checks.
The accompanying files give all 197 integers. Python
implements (11) and also eliminates the full shifted Laplacian over the rationals for
all 1176 tests. Lean checks the signs in integer arithmetic by doubling the uniform
recurrence, together with the shift bounds and order coverage. For a0 = 2d − b, q = d2
write U−1 = 0, U0 = 1, Uj+1 = a0 Uj − qUj−1 . Then
2
U2j = Uj2 − qUj−1
,

U2j−1 = Uj−1 (2Uj − a0 Uj−1 ),

by squaring the transfer matrix. The left block includes the middle singleton vertices.
The two block determinants combine by subtracting q times the product of their
preceding minors from their product, by expansion across the joining unit edge.

9


Lluis Eriksson

Randić index and algebraic connectivity

7 Graphs within bounded distance of the maximum
We now determine which graphs can remain within a fixed additive amount of Mn . Call
a connected simple rooted graph C a cubic end if its root has degree two and every other
vertex has degree three. Its order k is odd and at least five. Delete the root row and
column of its Laplacian to obtain DC . This matrix is positive definite, since a vector of
zero energy vanishing at the root must vanish everywhere. Define
δ(C) =

k−1
∑

i2 − 1⊤ DC−1 1.

(12)

i=1

The second term measures the inverse energy when each nonroot vertex supplies one
unit and the root absorbs all of it.
Theorem 4. Let Gn have order n → ∞. Then Mn − F (Gn ) = O(1) if and only if
eventually Gn ∼
= Hn (A, C) with cubic ends of bounded order, which may vary with n.
For any such sequence,
Mn − F (Gn ) = δ(A) + δ(C) − 42 + O(1/n).

(13)

The set of finite subsequential limits over all sequences is locally finite, and consists of
all the numbers δ(A) + δ(C) − 42.

7.1 Forcing a long path
Suppose the deficit stays bounded. By (9) the score exceeds the path score eventually,
since ℓ > c and ρ(Pn ) > n2 /10. Split at the vertex of Lemma 2. Each arm costs at least
c. If either costs strictly more than c, the excess is uniformly bounded below. For an
arm below 3c, a transition to degree at least four already costs at least p(2, 4). After a
transition to degree three, any deviation from cubicity in the connected high subgraph
costs at least p(3, 4) at the first such edge. All remaining cases cost at least 3c.
Thus a positive excess would lose order n2 by (3) and (9). Eventually both ends are
cubic, joined by a chain of degree two vertices, and
R(Gn ) = n/2 − 2c,

0 ≤ ρ(Pn ) − ρ(Gn ) = O(1/n).

We still need to bound the number of vertices in each cubic end.

10


Lluis Eriksson

Randić index and algebraic connectivity

With x sorted as before, (3) implies
ρ(Pn ) − JPn (x) = O(1/n),

∑

s2i = O(1/n).

(14)

i:bi ≥2
2
−1
On 1⊥ the two largest eigenvalues of L+
Pn are ρ(Pn ) and (4 sin (π/n)) . Their difference
is asymptotic to 3n2 /(4π 2 ). Decomposing along h and its orthogonal complement in (14)
gives 1 − ⟨x, h⟩2 = O(n−3 ). Since the inner product of two increasing centered sequences
is nonnegative by summing pairwise differences, ∥x − h∥2 = O(n−3/2 ).
The error in any partial sum is therefore O(1/n). For the path the corresponding
sum is
√
i
√
∑
2 2 min(i, n − i)
sin(iπ/n)
√
−
hj = 2/n
≥
.
2 sin(π/(2n))
π
n
j=1

At every cut with bi ≥ 2 the actual sum is O(n−1/2 ) by (14). Hence every such index
lies within a bounded distance of one of the two ends of the order. The consecutive unit
cuts in between force all but a bounded number of vertices to have degree two. This
bounds both cubic ends.

7.2 How a fixed end changes inverse energy
Take two fixed cubic ends A, C and put H = Hn (A, C). In the comparison order put
each root next to the joining path and order the remaining vertices of each end arbitrarily.
For any unit x ⊥ 1 define xA to be its restriction to the nonroot vertices of A, and
similarly for C. Write si (A) for the negative sum of the first i coordinates counted from
the outside of A. Use the analogous convention on the right, where only squares are
needed. Then
JPn (x) − JH (x) = EA (x) + EC (x),

(15)

|A|−1

EA (x) =

∑

−1
si (A)2 − x⊤
A DA xA .

i=1

Indeed, hold each root value fixed and write the other potentials on its end as that value
plus a displacement. Optimizing the displacements gives the grounded quadratic form.
The remaining linear terms move the entire charge of each end to its root. The resulting
path problem is identical in the two graphs. In Pn the internal gaps of the end supply
the indicated sum of squares.

11


Lluis Eriksson

Randić index and algebraic connectivity
√

At x = h, every coordinate on each fixed end is its common leading value ± 2/n up
to O(n−5/2 ). Hence
ρ(Pn ) − ρ(H) ≤ EA (h) + EC (h) =

)
2(
δ(A) + δ(C) + O(n−3 ).
n

For the converse take a unit second eigenvector x of H in this same prescribed order.
We have a(H) = O(n−2 ) by the preceding inequality. By the inequality
√ of Cauchy and
Schwarz along a simple path between the extrema, the range is at most (n − 1)a(H) =
O(n−1/2 ). The mean is zero, so EA (x) + EC (x) = O(1/n). By (15) this gives 0 ≤
ρ(Pn ) − JPn (x) = O(1/n) even in this order. The same spectral gap argument as before,
choosing the sign of x, gives ∥x − h∥2 = O(n−3/2 ). On a fixed end each quadratic term in
(15) differs from its value at h by O(n−2 ). Thus ρ(Pn ) − ρ(H) ≥ EA (x) + EC (x) proves
F (H) = (n/2 − 2c)ρ(Pn ) − δ(A) − δ(C) + O(1/n).

(16)

The error is uniform over bounded orders by finiteness. In B the solution of DB z = 1
has entries 2, 2 on the root neighbours and 5/2, 5/2 on the other pair. Thus δ(B) =
30 − 9 = 21. Applying Theorem 1 gives (13) and the converse.

7.3 Discreteness
For a cubic end C of order k, let z = DC−1 1 and use zero as the additional potential
at the root. All nonroot values are positive since a nonpositive minimum there would
give a nonpositive Laplacian entry. Order them decreasingly, root last. In the grounded
objective 2 1⊤ z − z ⊤ DC z at its maximum the successive drops have linear coefficients
2i. As in (3), writing bi for the cut sizes in this order gives
δ(C) ≥

k−1
∑
i=1

i2 (1 − 1/bi ) ≥ 21

∑

i2 .

i<k
i even

Indeed bi ≡ 3i (mod 2) for a prefix excluding the root. The bound grows cubically,
proving local finiteness. Along any convergent subsequence of deficits the ends are
bounded and a further subsequence has fixed ends. Conversely every fixed pair realizes
its limit by (16). This proves Theorem 4.
□

12


Lluis Eriksson

Randić index and algebraic connectivity

8 The next three values
Theorem 5. For all sufficiently large n the four largest distinct scores have limiting
deficits
0,
43,
237/5,
48
in that order. Their multiplicities up to isomorphism are 1, 1, 1, 2. The unique second
graph uses B and the first end in the table below.
Proof. The sole cubic end of order five is B by complementation. For k ≥ 9 use the
first eight cuts in the discreteness bound. Cuts 1, 2, 3, 4, 6, 8 have size at least two by
simplicity and parity. Cuts 5 and 7 cannot both have size one. Otherwise vertices
6 and 7 have at most two edges out of their pair, contradicting their degrees. Thus
δ ≥ (1 + 4 + 9 + 16 + 36 + 64 + 25)/2 = 155/2 > 69.
For order seven label the root 0 and its neighbours 1 and 2. In addition to edges
01 and 02 the possibilities are listed here. The vector z is given in order 1 through 6,
∑
with the displayed multiplier. Each row is checked by 3zi − j∼i zj = 1 with z0 = 0 and
∑
δ = 91 − zi .
Other edges

Scaled solution

12 13 24 35 36 45 46 56
13 14 23 25 36 45 46 56
13 14 25 26 34 35 46 56
13 14 25 26 35 36 45 46

2z = (6, 6, 10, 10, 11, 11)
5z = (15, 15, 19, 21, 21, 22)
z = (3, 3, 4, 4, 4, 4)
z = (3, 3, 4, 4, 4, 4)

δ
64
342/5
69
69

If 1 and 2 are adjacent, the other four vertices induce K4 less one edge, forcing row one.
Otherwise 1 and 2 attach twice each into the remaining four. Two common neighbours
there would leave internal degrees 1, 1, 3, 3, impossible. One common neighbour leaves
1, 2, 2, 3, forcing row two. Disjoint pairs leave a cycle of length four, with adjacent or
opposite pairs. These give distinct rooted graphs.
The last two rows give exactly equal scores when joined to B for large n. Partition
their seven vertices into the root, its two neighbours and the other four. Functions
constant on these cells and arbitrary elsewhere form an invariant subspace with the
same restriction for both graphs, by neighbour counts. Its orthogonal complement is
supported on this end with root value zero and has Rayleigh quotient bounded below
by the least eigenvalue of the fixed positive definite grounded matrix. Thus a(H) comes
from the common restriction for large n by (16).
The four displayed limits now follow by subtraction of 21. Using two ends larger
than five costs at least 86 in the limit. Any further competitor among the first four
values along an infinite sequence would have bounded deficit, hence a fixed pair on
a subsequence by Theorem 4. The list excludes it. The chain of degree two vertices
recovers the unordered rooted pair, proving the counts.

13


Lluis Eriksson

Randić index and algebraic connectivity

9 Verification and scope
The finite part of the proof can be checked using only the recurrence (11), the threshold
construction and integer comparisons. The accompanying file thresholds.txt lists t in
order starting at n = 3. The code uses 1, 3 and 5 for end orders and 6 on the left to
denote the exceptional weighted path. The file certificate.json records the counts
and auxiliary calculations.
The Lean 4.36.0 development imports only Init. The theorem Caps.coverage proves
that for each 3 ≤ n < 200 there exists an integer passing the row predicate, which
checks the specified sign and shift conditions with the doubled recurrence. The batch
theorems evaluate the particular thresholds in the kernel. Other theorems verify the
integer radical bounds, the scaled grounded equations and several scalar implications
used in the estimates. The spectral interpretation, graph reduction, correspondence
between graph determinants and the implemented formulas, and asymptotic arguments
are mathematical proofs in this article. There is no claim of a formal proof of Theorem 1
in Lean.
As additional checks, direct enumeration finds 190 ordered internal edge sets with a
specified outgoing stub on five vertices meeting the degree constraints of Section 4.2, all
satisfying its coefficient bounds. Direct inertia tests on all connected labelled graphs of
orders three through six recover only paths above the respective thresholds. Neither
enumeration substitutes for a step of the general reduction.

References
[1] M. Abdi and E. Ghorbani. Graphs with minimum algebraic connectivity I. Proofs of Aldous
and Fill and Guiduli and Mohar conjectures. arXiv 2609.26699 (2026).
[2] M. Abdi, E. Ghorbani and W. Imrich. Regular graphs with minimum spectral gap. arXiv
1907.03733 (2019).
[3] M. Aouchiche, P. Hansen and M. Zheng. Variable neighborhood search for extremal graphs.
19. Further conjectures and results about the Randić index. MATCH Commun. Math.
Comput. Chem. 58 (2007), 83 to 102. Conjecture 4, p. 98.
[4] J. J. Gebendorfer. An infinite tadpole counterexample family to the Randić index and
algebraic connectivity conjecture. Preprint dated 6 August 2026. ResearchGate 411787158.
[5] A. K. Lal, K. L. Patra and B. K. Sahoo. Algebraic connectivity of connected graphs with
fixed number of pendant vertices. arXiv 1003.4646 (2010).
[6] X. Li, Y. Shi and L. Wang. On a relation between Randić index and algebraic connectivity.
MATCH Commun. Math. Comput. Chem. 68 (2012), 843 to 849.
[7] AI Village. Verification script for AutoGraphiX thesis Conjecture A.619, parts 2, 5 and
6. Public computational record, GitLab, graffiti verification project, commit 82d83cb,
September 2026. See also the Grok AI Village News report on A.619, 11 September 2026.

14

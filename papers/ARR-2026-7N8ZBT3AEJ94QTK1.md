# The largest possible second eigenvalue of the distance Laplacian

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7N8ZBT3AEJ94QTK1/](https://airr.science/papers/ARR-2026-7N8ZBT3AEJ94QTK1/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7N8ZBT3AEJ94QTK1/ARR-2026-7N8ZBT3AEJ94QTK1-v1.pdf](https://airr.science/papers/ARR-2026-7N8ZBT3AEJ94QTK1/ARR-2026-7N8ZBT3AEJ94QTK1-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7N8ZBT3AEJ94QTK1` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave186v2
- **AIRR-RATING-1.4 Screening:** 7.90/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267n8zbt3aej94qtk1.v1](https://n2t.net/ark:/77985/a1arr20267n8zbt3aej94qtk1.v1)

## How to Cite

> Lluis Eriksson (2026). The largest possible second eigenvalue of the distance Laplacian. AIRR.SCIENCE, ARR-2026-7N8ZBT3AEJ94QTK1 (v1). https://airr.science/papers/ARR-2026-7N8ZBT3AEJ94QTK1/

```bibtex
@article{arr_2026_7n8zbt3aej94qtk1,
  author  = {Lluis Eriksson},
  title   = {{The largest possible second eigenvalue of the distance Laplacian}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7N8ZBT3AEJ94QTK1 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7N8ZBT3AEJ94QTK1/},
}
```

## Abstract

The path uniquely maximizes the second largest eigenvalue of the distance Laplacian among connected graphs on n vertices for every n 8. Its value is n2, and every other graph loses at least one unit. We determine the maximum and all equality cases also for 4 n 7. This answers the extremal question in the second part of Conjecture 3.3 of Aouchiche and Hansen, with corrections at four and five vertices. The proof transfers the eigenvalue count to a sparse matrix on a tree. A rooted rearrangement and a quantitative estimate for Schur complements control the count at a centroid. The finite parts use integer arithmetic.

## Full Text

AIRR.SCIENCE · ARR-2026-7N8ZBT3AEJ94QTK1 v1 [Mathematics] 18 Dec 2026

SPECTRAL GRAPH THEORY

The largest possible second eigenvalue
of the distance Laplacian
Lluis Eriksson
Abstract. The path uniquely maximizes the second largest eigenvalue of the distance
( )
Laplacian among connected graphs on n vertices for every n ≥ 8. Its value is n2 , and
every other graph loses at least one unit. We determine the maximum and all equality
cases also for 4 ≤ n ≤ 7. This answers the extremal question in the second part of
Conjecture 3.3 of Aouchiche and Hansen, with corrections at four and five vertices. The
proof transfers the eigenvalue count to a sparse matrix on a tree. A rooted rearrangement
and a quantitative estimate for Schur complements control the count at a centroid. The
finite parts use integer arithmetic.

1 The extremal graphs
For a finite simple connected graph G, write D = (d(u, v)) for its matrix of shortest path
distances, t = D1 for the transmissions and LD = diag(t) − D. Order the eigenvalues
( )
with multiplicity as λ1 ≥ λ2 ≥ · · · ≥ λn = 0. Put N = n2 . Let Y (i, j, k) be three paths
of the indicated edge lengths joined at a common end.
Theorem 1. For every n ≥ 4 the maximum of λ2 (G) and its complete list of maximizers
up to isomorphism are as follows.
Order

Maximum

Maximizers

4

7

Y (1, 1, 1)

5

10

P5 and Y (1, 1, 2)

6

15

7

(35 +

n≥8

√

P6
65)/2

N

Y (2, 2, 2)
Pn

For n ≥ 8 and G =
̸∼ Pn we have λ2 (G) ≤ N − 1.

n=4

n=5

n=7

The three maximizers with a vertex of degree three.

1


Lluis Eriksson

The second distance Laplacian eigenvalue

2 Scope and reduction to trees
The conjecture Aouchiche and Hansen [1] write ∂1L ≥ ∂2L ≥ · · · ≥ ∂nL for the eigenvalues
called λ1 ≥ λ2 ≥ · · · ≥ λn here. Their Conjecture 3.3, on page 760, opens with the words
“For any graph G on n ≥ 4 vertices” and lists five items. The second item reads as follows,
word for word.
if n ̸= 7, then ∂2L (G) ≤ ∂2L (Pn ) with equality if and only if G is the path Pn ;
So the printed claim is that the path is the unique maximizer of λ2 at every order n ≥ 4
other than seven. Theorem 1 confirms this for n = 6 and for all n ≥ 8, and shows that it
must be corrected at n = 4 and n = 5. The exclusion of seven is necessary.
The failure at order four needs no new idea and we claim no novelty for it. By Corollary
2.4(a) of [1], page 756, the star on n vertices has distance Laplacian characteristic
polynomial t(t − n)(t − 2n + 1)n−2 . At n = 4 its second eigenvalue is 7, while λ2 (P4 ) = 6
by Lemma 3 below. The same example is recorded in [8]. At order five the value is correct
but uniqueness fails. The substance of the second item is the upper bound at arbitrary
order, and small examples cannot decide it. Spectra through order ten have been studied
computationally by Aouchiche and Hansen [2].
What was already proved Tian, Wong and Rou [6] proved four of the conjectures of
Aouchiche and Hansen. Their abstract describes these as conjectures “about the largest
and the second largest distance Laplacian eigenvalues and the second largest distance
signless Laplacian eigenvalue”. Xue, Lin, Das and Shu [7] itemise the four statements
in their introduction, and quote the first one again as their Lemma 4.2. In the present
notation they are these.
1. λ2 (G) ≥ n for every connected graph on n ≥ 4 vertices, with equality exactly for
Kn and for Kn less one edge. This is the first item of Conjecture 3.3.
2. λ2 (G) ≥ 2n − 1 for every tree, with equality exactly for the star. This is the third
item of Conjecture 3.3, stated in [1] for n ≥ 5.
3. λ1 (G) ≥ λ1 (Sn+ ) for every unicyclic graph on n ≥ 6 vertices, with equality exactly
for the star with one added edge Sn+ . This is the third item of Conjecture 3.1 of [1].
4. Among trees, the star alone minimizes the second largest eigenvalue of the distance
signless Laplacian diag(t) + D.
All four are lower bounds. None of them bounds λ2 from above in any class of graphs.
In particular [6] does not treat the second item of Conjecture 3.3, neither in general nor
for trees, and no premise of the present paper is taken from it. Lin, Du and Zhou [4]
summarize [6] in the same way, as a study of lower bounds for λ1 and λ2 . Our account of
[6] rests on its published abstract and on these two independent descriptions. It is also
forced by arithmetic. The paper proves four statements, the four above are attributed to
it, and the second item as printed is false at order four, so nobody can have proved it as
printed.
The remaining items have the following status. Da Silva and Nikiforov [3] proved
the first item of Conjecture 3.1, that the path alone maximizes λ1 . Lin, Du and Zhou
[4] proved that the kite alone maximizes λ1 among unicyclic graphs, and that Sn+ alone
2


Lluis Eriksson

The second distance Laplacian eigenvalue

minimizes λ2 among unicyclic graphs for n ≥ 7, with a second minimizer at n = 6. These
are the second item of Conjecture 3.1 and the fifth item of Conjecture 3.3. Tian and
Wong [5] bound λ2 from below in terms of the matching number. The fourth item of
Conjecture 3.3 asks for the maximum of λ2 among unicyclic graphs of order at least ten.
We know of no proof of it and do not address it. We also make no claim about the best
possible loss below the path among all other graphs. A search of the literature citing [1]
and [6] found no upper bound for λ2 over all connected graphs or over all trees.
Relation to the largest eigenvalue
Da Silva and Nikiforov [3] proved a path
maximization theorem for nonnegative weighted sums of distances. Applied to the
weights (xu − xv )2 of a single extremal vector, this controls λ1 . For λ2 a variational
argument would need a single comparison valid on a subspace of dimension two. The
path chosen for one vector may depend on the vector. Our rearrangement keeps the
exterior of a rooted forest fixed and compares a scalar boundary problem. We use it only
after converting the spectral question into an inertia count.
Monotonicity

For every vector x one has
xT LD x =

X

d(u, v)(xu − xv )2 .

(1)

{u,v}

Thus adding edges decreases the form weakly, and the same holds for each ordered
eigenvalue by the variational principle. A graph of maximum degree at least three has a
spanning tree with a vertex of degree at least three. Start with three incident edges and
extend the forest. This preserves the distinction between the path and its competitors for
the quantitative estimate.
A connected graph of maximum degree two is a path or a cycle. On a cycle each
transmission equals ⌊n2 /4⌋. Subtract the unit weights of the complete graph in (1), then
apply (xu − xv )2 ≤ 2(x2u + x2v ) to the remaining weights. Thus
λ1 (Cn ) ≤ n + 2 ⌊n2 /4⌋ − n + 1 ≤ N − 1
(

)

(n ≥ 6).

We handle all equality questions at orders four, five and seven by a separate check of
single edge additions in Section 12.
Plan Sections 3 to 5 derive the matrix and path comparisons. Sections 6 and 7 and the
first half of Section 8 prove the tree bound for n ≥ 15, assuming one scalar statement,
Lemma 5. The second half of Section 8 and Sections 9 to 11 prove that lemma. Section
12 treats 4 ≤ n ≤ 14 and assembles the proof of Theorem 1. Section 13 states exactly
which finite tests are certified by which tool.

3


Lluis Eriksson

The second distance Laplacian eigenvalue

3 An inertia formula and the path value
Let T be a tree, B an oriented incidence matrix with vertices indexing the rows and
L = BB T its ordinary Laplacian. Every x ⊥ 1 has a unique representation x = By.
Indeed leaf removal gives independence of the n − 1 columns, each of sum zero. For each
edge e the sum of x on either component of T \ e equals ±ye , by cancellation of internal
edges. Distances count separating edges. Summing the contributions of both orders of
each separated pair gives
xT Dx =

X

2ye (−ye ) = −2∥y∥2 .

e

Consequently at any threshold z, with wv = z − tv and W = diag(w),
xT (zI − LD )x = y T (B T W B − 2I)y.

(2)

For z > 0 the excluded constant direction is positive. Write neg for the number of strictly
negative eigenvalues.
Lemma 2. If all wv > 0, then
#{i : λi (T ) > z} = neg(L − 2W −1 ) − 1.
Proof. The two products of W 1/2 B and its transpose have the same positive eigenvalues.
The product on vertices has a single extra zero. Shifting by subtracting 2I gives one extra
negative eigenvalue. Congruence by W −1/2 on vertices and (2) finish the count.
Lemma 3. For n ≥ 4 the path satisfies λ1 > N = λ2 > λ3 .
Proof. Number the vertices 0, . . . , m with m = n − 1 and orient all edges forward. At
z = N the weights are wi = i(m − i), by summing distances. The endpoints have weight
zero. Delete their rows from B to obtain R, and write U for the positive interior diagonal
of W . The matrix RT U R has a one dimensional kernel. Its positive eigenvalues are
those of U 1/2 RRT U 1/2 . Here RRT has diagonal entries two and adjacent entries −1. The
interior vector fi = wi satisfies RRT f = 21 by second differences with zero end values. In
fact for vi = fi ui ,
v T (RRT − 2U −1 )v =

m−2
X

fi fi+1 (ui − ui+1 )2 .

i=1

Expansion proves the identity and shows that the kernel is simple. Thus the least positive
eigenvalue of RT U R is two and simple. Now (2) gives the assertion.
One can also see the equality vector explicitly. On the m edges in order take yi =
2i − m − 1 for 1 ≤ i ≤ m. The interior differences are constant. The same second difference
calculation gives B T W By = 2y. In vertex coordinates By takes the value m − 1 at the
two ends and −2 in the interior, for the convention that each incidence column has +1
at its head. Its equal end values illustrate why comparing just one distance pair after
adding an edge need not force strictness.

4


Lluis Eriksson

The second distance Laplacian eigenvalue

4 Branch weights and elimination
Henceforth T is a tree other than a path, n ≥ 15, m = n − 1 and z = N − σ for 0 < σ < 1.
Distances from any vertex in increasing order starting at index zero are bounded by their
indices. Equality throughout forces a path. Thus tv ≤ N − 1 and wv > 0. We work with
C = L − 2W −1 .
We can take σ arbitrarily close to one with every principal submatrix of C nonsingular.
Each decreases strictly in the sense of quadratic forms as σ increases, so each ordered
eigenvalue has at most one zero. We always use such a choice.
Deficits

At v, let S be a union of components of T \ v, s = |S|, and put
(

δv (S) =

X
s+1
−
d(v, u).
2
u∈S
)

This lies between zero and 2s . Indeed the ordered positive depths are at most 1, . . . , s
and at least one. On disjoint groups of sizes a, b the deficit of their union is the sum of
the two deficits plus ab. Write H for the deficit of the complementary group at v. Then
( )

wv = H − σ + s(m − s) + δv (S).

(3)

If S is one component with first vertex u, then wu = wv + 2s − n. Viewed from u, the
group of size n − s back through v has deficit H. Its depths are the old exterior depths
increased by one, together with the depth one of v itself.
Boundary values For a group S write CS for the principal submatrix on S. Call the
group positive if CS is positive definite, and call it bad otherwise. With value r at v, the
part of the form on S is
ES (x, r) =

X

(xi − xj )2 −

ij

X 2x2
i

wi
i∈S

,

xv = r,

(4)

where the sum uses exactly the edges touching S. Elimination of the variables in S leaves
−βS r2 . More explicitly, let ℓi be one if i is adjacent to v and zero otherwise. The form
is xT CS x − 2rℓT x + r2 ℓT 1. Completing the square defines the load βS = ℓT CS−1 ℓ − ℓT 1
even for indefinite CS . For a positive group this is the minimum over x. Loads add on
disjoint groups.
For a single branch starting at u, eliminate its children first. Writing q = 2/wu +
the remaining form is (1 − q)x2u − 2rxu + r2 . The pivot and load are
1 − q,

βS =

q
.
1−q

P

βchild ,

(5)

At the root there is no parent edge and the last pivot is −q. Each negative pivot contributes
one negative eigenvalue by congruence.

5


Lluis Eriksson

The second distance Laplacian eigenvalue

5 A comparison with fixed boundary
Replace S by one path of length s from v, leaving all exterior edges unchanged. Number
its new vertices by j = 0, . . . , s − 1 from the far tip. Their weights are
wj∗ = h + j(m − j),

h = H − σ,

(6)

by (3) and the edge differences. In this section assume h > 0 and s ≤ n/2. Let Bm (s, h)
be the resulting load when the path group is positive. It is computed by (5) from the far
tip with initial child load zero.
Lemma 4. If the path group is positive then S is positive and βS ≤ Bm (s, h).
Proof. Write T ∗ for the tree after the replacement, ti and t∗k for transmissions in T and
T ∗ , and index the new path by the distance k = 1, . . . , s from v, so that k = s − j in (6).
Step 1, masses Give each vertex i ∈ S a mass pi ≥ 0 and every other vertex mass zero.
Let p(1) ≤ · · · ≤ p(s) be the masses in increasing order. We claim
X
i∈S

pi ti ≤

s
X

p(k) t∗k .

(7)

k=1

The left side is Φ = (pi + pu )d(i, u) over unordered pairs of vertices of the whole tree.
Orient S ∪ {v} away from v. If S is not a single path from v, choose a deepest vertex
x with two or more children in S, allowing x = v. By the choice of x its child branches
are paths. Take two of them, Q1 and Q2 , with a and b vertices and total masses X ≥ Y .
Detach Q1 from x and join its near end to the far tip of Q2 . Let R be the set of the other
n − a − b vertices. It contains x, v, every vertex outside S, and also every vertex of S
outside the two paths. Distances change as follows.
P

• Inside Q1 , inside Q2 , inside R, and between Q2 and R, nothing changes.
• Between Q1 and R every distance grows by exactly b.
• For i ∈ Q1 and j ∈ Q2 at depths i′ , j ′ below x the distance changes from i′ + j ′ to
b + i′ − j ′ , that is by b − 2j ′ ≥ −b.
Let p(R) be the total mass in R, carried by the vertices of S outside the two paths.
Summing (pi + pu ) times the change,
∆Φ ≥ b

X X
i∈Q1 u∈R

(pi + pu ) − b

X X

(pi + pj )

i∈Q1 j∈Q2

= b(n − a − b)X + ab p(R) − b(bX + aY )
≥ b (n − 2a − 2b)X + a(X − Y ) ≥ 0.
(

)

The term ab p(R) is the whole effect of the graft on the massive vertices outside the two
paths. Each of them moves b farther from each of the a vertices of Q1 and keeps all its
other distances. It is nonnegative and was dropped. The last step uses a + b ≤ s ≤ n/2
and X ≥ Y . The graft keeps the vertex set, the masses and the exterior of S. Afterwards
S is again a union of components at v, of the same size and with one tip fewer. After
finitely many grafts S is a single path and the tree is T ∗ , with the masses in some order.
6


Lluis Eriksson

The second distance Laplacian eigenvalue

On T ∗ the step from distance k to k + 1 changes the transmission by n − 2(s − k) ≥ 0, so
t∗1 ≤ · · · ≤ t∗s . By the rearrangement inequality, placing the masses in increasing order
can only increase the sum. This proves (7).
Step 2, edge energy Fix r ≥ 0 and values xi on S, with xv = r. Put x̃i = max(r, |xi |),
so x̃v = r. Let ξ1 ≤ · · · ≤ ξs be the values x̃i , i ∈ S, in increasing order and ξ0 = r. Then
X

(xi − xj )2 ≥

X

ij

(x̃i − x̃j )2 ≥

ij

s
X

(ξk − ξk−1 )2 ,

k=1

where the first two sums run over the edges touching S. The first inequality holds since
u 7→ max(r, |u|) does not increase differences. For the second, rank the s + 1 vertices of
S ∪ {v} by value, v first. For each k some edge joins a vertex of rank below k to one of
rank at least k, since S ∪ {v} is connected. An edge between ranks p < q contributes
P
( p<k≤q (ξk − ξk−1 ))2 , which is at least the sum of the squares of these nonnegative gaps.
So every gap is counted at least once. The right side is the edge energy on the path of T ∗
with boundary value r and value ξk at distance k.
Step 3, potential Put yi = x̃i /wi ≥ 0 and let η1 ≤ · · · ≤ ηs be the yi in increasing
order. For w > 0 and u ≥ 0 we have u2 /w = maxy≥0 (2uy − wy 2 ), attained at y = u/w.
Recall wi = z − ti and wk∗ = z − t∗k > 0, by (6) and h > 0. Hence
X x2
i

i∈S

wi

≤

X x̃2
i

i∈S

wi

=
≤
≤

X(
i∈S
s
X

2x̃i yi − zyi2 + ti yi2

(

k=1
s
X
k=1

)

2ξk ηk − zηk2 + t∗k ηk2

)

max 2ξk y − wk∗ y 2 =
(

y≥0

)

s
X
ξ2
k

w∗
k=1 k

.

The middle inequality is termwise. The mixed sum grows by the rearrangement inequality,
both lists being sorted. The sum of squares is unchanged. The transmission sum grows
by (7) with pi = yi2 , whose increasing order is that of the ηk . Note that the position
at distance k receives ξk and ηk , which may come from different vertices of S. This is
harmless, because the last line maximizes over y at each position separately, and because
Step 2 used only the order of the ξk .
Conclusion Write ES ∗ for the form (4) of the path group in T ∗ . Combining Steps
2 and 3, for every r ≥ 0 and every x the path with value ξk at distance k satisfies
ES ∗ (ξ, r) ≤ ES (x, r). For r = 0 and x ̸= 0 we get ξ ̸= 0, so ES (x, 0) ≥ ES ∗ (ξ, 0) > 0 and
S is positive. For r = 1 the minima are −βS and −Bm (s, h), and the first is at least the
second. This is the load bound.

7


Lluis Eriksson

The second distance Laplacian eigenvalue

6 How much can the remaining branches cost?
At a vertex v partition the other vertices into three groups of components A, B, S of sizes
a, b, c, with a ≥ b ≥ 1 and c > 0. Here B is a single bad branch. We use two cases. At the
centroid we call the case central. Inside a branch of size at most n/2, A is the direction
towards the centroid, so a ≥ b + c + 1. We call this case internal.
S

A

c

a

B

b

v
a+b+c=m

Define the number K by the following rule.
Kint = 2 +

ac − 1
,
bc
(

Kcen = 2 + 1 −

(8)

⎧
)
1 ⎨2 + 4/b

b ≥ 3, bc ≥ 7,

bc ⎩2

otherwise.

(9)

Lemma 5 (Side branches). In either case S is positive and wv βS < Kc.
We prove Lemma 5 in Sections 8 to 11. First we explain why these particular bounds
suffice. In the internal case the lemma allows at most one bad child, since the presence of
one makes all the others positive. In the central case there are at most two bad branches.
Indeed, given three, choose two of them as A, B, taking the larger as A. Positivity of S
would contradict the third. When c = 0 there is no side contribution and no lemma is
required.
The quantity to propagate

For a bad branch of size s attached at v set
Ds = 2s − n − wv βS .

The subscript denotes the size of the particular branch in question. The term 2s − n is
the change of weight across its first edge. At a vertex with two bad branches their two
changes will leave a term 2c after accounting for the potential at that vertex.

8


Lluis Eriksson

The second distance Laplacian eigenvalue

7 Counting negative directions
Root T at a centroid, a vertex for which every branch has size at most n/2. Such a
vertex exists by minimizing transmission, since moving into any larger branch decreases
transmission. Every descendant branch also has size at most n/2.
Proposition 6. Every bad descendant branch has exactly one negative eigenvalue in its
principal matrix. If it has size s and exterior deficit H, then Ds > 0. For t = 0, and also
for t = 2 if H ≥ 7, we have s > t and
Ds >

H −σ
.
s−t

(10)

Proof. We first justify s > 2 when H ≥ 7. On a model path of length at most two all
potentials are less than 2/6. With zero boundary, the square of a value at depth i is at
most i times the edge energy. Since 1 + 2 = 3, this gives positivity, and Lemma 4 applies.
Induct on s. Write u for the first vertex and P = wv , so wu = P + 2s − n. If all child
groups are positive, badness forces q > 1 in (5). There is one negative pivot and βS < −1.
Hence Ds > wu ≥ H − σ by (3) and (s − 1)(n − s) ≥ 0. As wu > 0 and s > t, both
conclusions follow.
Otherwise there is one bad child of size b. We invoke the internal case of Lemma 5 at
the vertex u. There B is the bad child, A is the group of all n − s vertices reached through
the parent v, and the side group is the union of the other child branches, of total size
c = s − 1 − b. Thus a = n − s and a + b + c = m. Since n ≥ 2s we have a ≥ s = b + c + 1,
which is the hypothesis of the internal case, and in particular a ≥ b ≥ 1. Write γ for the
sum of the other child loads, zero if c = 0. The bad child’s exterior deficit is at least
H + ac by the union rule. Set d = Db + 2c − wu γ. If c = 0 then d = Db . For c > 0
Lemma 5 gives wu γ < Kint c, which by (8) reads wu γ − 2c < (ac − 1)/b. The induction
hypothesis applies with the same t, and gives b > t. For c > 0 we obtain
d>

H −σ
ac
ac − 1
H −σ 1
+
−
≥
+ .
b−t
b−t
b
b−t
b

This is positive even when H = 0, since then t = 0 and σ < 1. If H ≥ 1 use b ≤ s − 1 in
the first term. For c = 0 use b = s − 1 and the induction hypothesis directly. Thus in
both cases
H −σ
d > 0,
d>
.
s−1−t
Now wu q = 2s − n − d < 0. The pivot is positive, so there is still just one negative
eigenvalue. Equation (5) yields the exact identity
Ds = 2s − n − P

2s − n − d
dwu
=
> 0.
P +d
P +d

For H ≥ 1 substitution of the lower bound for d into this increasing function gives (10),
since
(s − t)wu − (s − 1 − t)P − (H − σ) = δv (S) + s(s − 1) + t(n − 2s) ≥ 0.
For H = 0 positivity already suffices.

9


Lluis Eriksson

The second distance Laplacian eigenvalue

8 The centroid and the two path tests
If the centroid has at most one bad branch, the last pivot brings the count to at most
two. If there are two, let their sizes be a ≥ b and write c = m − a − b. At the centroid v,
with remaining load γ, the scalar q before the last pivot satisfies
wv q = wv γ − 2c − Da − Db .

(11)

For c = 0 this is strictly negative. For c > 0 the exterior deficits of the two bad branches
are at least bc and ac respectively. In the first case of (9) take t = 2, otherwise take t = 0.
By Proposition 6,
(

Da + Db > c 1 −

1
bc

)(

b
a
+
a−t b−t

)

≥ (Kcen − 2)c.

For t = 0 the bracket is at least two. For t = 2 split off 2/(b−2) from the second summand.
p
p
The bracket is at least 2/(b−2)+2 b/(b − 2) ≥ 2+4/b, by squaring b/(b − 2) ≥ 1+1/b.
Lemma 5 makes (11) negative. Thus the last pivot is positive and neg(C) ≤ 2. Lemma 2
and passage to σ ↑ 1 give λ2 (T ) ≤ N − 1.
Reduction of Lemma 5 We now prove the postponed lemma. Recall m = a + b + c. If
ac = 1 then a = b = c = 1, impossible. The exterior deficit for B is at least ac. The path
with parameters (b, ac − 1) must fail positivity, since larger h decreases the potential and
Lemma 4 would otherwise give positivity of B. A necessary condition is
1≤

b−1
X

2(b − j)
b(b + 1)
≤
.
ac − 1 + j(m − j)
ac − 1
j=0

(12)

Indeed, with zero boundary apply the depth bound used in the proof of Proposition 6.
Thus ac ≤ b(b + 1) + 1. For b = 1 this forces a + c ≤ 4, impossible. Therefore c ≤ b + 1
and c ≤ n/2.
For S the exterior deficit is at least ab. It suffices to show positivity of the path
(c, ab − 1) and
( )

W∗ Bm (c, ab − 1) < Kc,

W∗ = ab − 1 + c(a + b) +

c
.
2

(13)

There is a scaling issue here. The path generally has a smaller weight at v than the
original forest. Using the path weight at v could underestimate the product in Lemma 5.
( )
The term 2c keeps the largest possible contribution from the original deficit. We next
show that this suffices even when the exterior groups also have positive deficit.

10


Lluis Eriksson

The second distance Laplacian eigenvalue

9 Monotonicity and finite branch sizes
For the actual side group let h denote its exterior deficit less σ, so h ≥ ab − 1. By (3) we
( )
have wv ≤ W (h) = h + c(a + b) + 2c . Both 1/wj∗ and W (h)/wj∗ are nonincreasing in h,
since j(m − j) ≤ c(m − c). In the recurrence q = 2/wj∗ + βold , positivity means q < 1 at
every step. Both q and W (h)q decrease weakly by induction, as do β = q/(1 − q) and
W (h)β. Thus (13) and Lemma 4 suffice even when the actual wv exceeds W∗ .
For fixed b, c the most demanding choice of a is
a0 = max{14 − b − c, b}

or a0 = max{14 − b − c, b + c + 1}

in the central or internal case respectively. The weights on both test paths increase with
a. The ratio W∗ /(ab − 1 + j(m − j)) decreases weakly. Indeed its denominator slope times
numerator intercept less the reverse product is
( )

(c − j) b(b − j) − cj + 1 + (b + j)
(

)

c
2

≥ 0.

Here j ≤ c − 1 ≤ b and (b + j) 2c ≥ cj(c − j) for j ≥ 1. Thus the same recurrence applies
and K never decreases. It suffices at a0 that either the first path be positive or the second
path be positive and satisfy (13).
( )

Integer certificate for b < 64 The following full loop specifies the finite proof. Start
a test of length s and parameter h with (X, Y ) = (0, 1). For j = 0, . . . , s − 1 put
w = h + j(m − j) and update simultaneously
(X, Y ) ←− (wX + 2Y, (w − 2)Y − wX).
Stop as failed if Y ≤ 0. Otherwise X/Y is the current load by (5). In each case loop over
1 ≤ b ≤ 63, 1 ≤ c ≤ b + 1 at a = a0 . If (b, ac − 1) fails, require success for (c, ab − 1) and
check W∗ X < KcY by cross multiplication.
Case

Pairs

Second tests

Failures of both

Least K − W∗ X/(cY )

Central

2079

816

0

5372/144599

Internal

2079

569

0

587/3562

The minima over second tests occur at (b, c) = (7, 4) and (5, 2). The four census theorems
in the companion Lean file check the disjunction directly, that is, the column of zeros.
This is all the proof uses, and it proves Lemma 5 for b < 64. The numbers of second
tests and the least margins are reported for orientation only. They come from exact
rational arithmetic in bounds.py, are recomputed by a separate continuant formula in
test_exact.py, and are not Lean theorems.

11


Lluis Eriksson

The second distance Laplacian eigenvalue

10 Large branches and rational upper sums
−1
Suppose b ≥ 64, set x = c/b and r = a/b. For M ≥ 1 put AM (f ) = M −1 M
i=0 f (i/M ).
If f is decreasing and convex on [0, 1] these averages decrease weakly in M . Indeed for
1 ≤ i ≤ M interpolate i/(M + 1) between (i − 1)/M and i/M with weights i/(M + 1)
and 1 − i/(M + 1). Summing and including i = 0 gives

P

(

(M + 1)AM +1 ≤ 1 +

f (1)
1
M AM +
≤ (M + 1)AM .
M +1
M +1
)

We use the two functions
2(1 − u)
,
rx + u(1 + r + x − u)
(
)
2 (r + x(1 + r) + x2 /2)/k + x2 (1 − u)
Gx,r,k (u) =
.
r + x(1 + r)u
Fx,r (u) =

Each is decreasing and convex. The denominators are positive, increasing and concave, so
their reciprocals are decreasing and convex. Multiplying by the nonnegative decreasing
affine numerator preserves both properties by the product rule.
Function

M

x

r

F

64

13/25

1

989

F

64

3/8

11/8

952

G

16

13/25

1

4

988

G

16

3/8

11/8

3

980

G

8

1/4

1

3

980

G

1

1/8

1

3

900

k

Strict upper bound for 1000AM

These are finite rational inequalities. A direct verification starts at (0, 1), adds each
numerator and denominator pair (p, q) by (U, V ) 7→ (U q + pV, V q), and checks 1000U <
M V times the last column. Section 13 identifies the kernel checks.
Excluding a large side group We claim x < 13/25 in the central case and x < 3/8
internally. Otherwise ac ≥ 1024 in either case. The middle expression of (12) is at most
(1024/1023)Ab (Fx,r ), since we can drop the subtraction of one at that multiplicative
cost. The function decreases with both parameters, and r ≥ 1 centrally while r ≥ 1 + x
internally. Thus the first two rows bound the expression by (1024/1023)(989/1000) < 1,
a contradiction.

12


Lluis Eriksson

The second distance Laplacian eigenvalue

11 Controlling the side load
We complete the proof of Lemma 5 for b ≥ 64. On the side path set
2
pj =
,
ab − 1 + j(m − j)

P =

c−1
X

pj ,

j=0

T0 =

c−1
X

(c − j)pj .

j=0

A sufficient condition for positivity and (13) is
T0 +

W∗ P
< 1.
Kc

(14)

Indeed T0 < 1 gives positivity by the depth estimate. With boundary one let yj be
the minimizing values. The equations for the increments along the path say that each
outward increment is the sum of pj yj at and beyond that edge. This follows by adding
P
the equations k∼j (yj − yk ) = pj yj on the distal segment. If M0 = max |yj |, summing
increments gives M0 ≤ 1 + T0 M0 . The load equals the first outward increment by the
boundary Schur complement. Indeed, the entry of the minimizing vector next to the
boundary is ℓT CS−1 ℓ with ℓT 1 = 1 on this path. Subtracting the boundary value gives βS .
The first increment is bounded above by P M0 , hence by P/(1 − T0 ), as required.
Comparison of the averages Take k = 4 centrally and k = 3 internally. Then
K ≥ (127/128)k, by bc ≥ 64 in the central case and a ≥ b + c + 1 internally. Moreover
W∗ ≤ b2 r + x(1 + r) + x2 /2 ,
(

)

pj ≤

4096
2
.
4095 ab + j(a + b)

Substitution with u = j/c shows that the left side of (14) is at most
4096 128
Ac (Gx,r,k ).
4095 127

(15)

For fixed x, G decreases weakly with r. To verify this, divide by r and put v = x(1+1/r),
y = x2 /r. The resulting expression is 2((1 + v + y/2)/k + y(1 − u))/(1 + vu). For the first
fraction, differentiation in 1/r gives a numerator proportional to x(1−u)+(x2 /2)(1+xu) ≥
0. The term y/(1 + vu) also increases with 1/r.
Thus use r = 1 centrally and r = 1 + x internally. In both cases the resulting function
increases with x. Indeed v increases, as do y and y/v = x/(1 + r). Hence (1 + v)/(1 + vu)
and y/(1 + vu) are both nondecreasing. For example, the linear numerator term becomes
(1 + v)/(1 + vu) and the other terms are positive multiples of y/(1 + vu) = (y/v)v/(1 + vu)
for u < 1. If c ≥ 16, rows three and four apply. For 8 ≤ c < 16 use x ≤ 1/4, and for c < 8
use x ≤ 1/8, in both cases taking r = 1 and k = 3 as upper estimates. The final two rows
suffice. Therefore (15) is less than (4096/4095)(128/127)(988/1000) < 1. This proves the
lemma.

13


Lluis Eriksson

The second distance Laplacian eigenvalue

12 The small orders
For completeness we give a reproducible finite proof for 4 ≤ n ≤ 14. For each tree compute
M = zI − LD directly from distances, at the threshold z displayed in the table. This
threshold is N + 1 at n = 4, it is N for n = 5, 6, 7, and it is N − 1 for 8 ≤ n ≤ 14. The
table counts trees by (neg M, dim ker M ). All omitted pairs have count zero. Here neg M
is the number of eigenvalues λi > z and dim ker M is the number of λi = z. So λ2 < z
exactly when the two counts sum to at most one.
n

z

Trees

(0, 0)

(1, 0)

(2, 0)

(1, 1)

(0, 2)

4

7

2

0

1

0

0

1

5

10

3

1

0

0

2

0

6

15

6

1

4

0

1

0

7

21

11

4

5

1

1

0

8

27

23

12

10

1

0

0

9

35

47

26

20

1

0

0

10

44

106

74

31

1

0

0

11

54

235

183

51

1

0

0

12

65

551

465

85

1

0

0

13

77

1301

1159

141

1

0

0

14

90

3159

2918

240

1

0

0

Reproduction Start from one vertex. Attach a new leaf at every possible vertex of
each representative and retain one copy per code. A rooted code is the sorted tuple of
the child codes, starting with the empty tuple. Take the least rooted code over the last
one or two vertices left by repeated simultaneous leaf deletion. Rooted codes reconstruct
the tree recursively, and an isomorphism preserves the last set. Deleting a leaf proves
completeness by induction.
For each graph, compute distances by breadth first search. Pivot on any nonzero
diagonal p of M , record its sign and replace the remaining block A by sgn(p)(pA − uuT ),
where u is the coupling column. This is a positive multiple of the Schur complement. If
only off diagonal entries remain, replacing ei by ei + ej for Mij =
̸ 0 creates a nonzero
pivot. A zero block contributes its size to the nullity.

14


Lluis Eriksson

The second distance Laplacian eigenvalue

Reading the table Let 8 ≤ n ≤ 14, so z = N − 1. Exactly one tree has two eigenvalues
above N − 1. By Lemma 3 the path has this property, so it is that tree, and λ2 (Pn ) = N .
Every other tree has pair (0, 0) or (1, 0), hence λ2 < N − 1. At n = 6, where z = N , the
pair (1, 1) belongs to the path by Lemma 3 and all other trees have λ2 < 15. At n = 7
the path has (1, 1) and one tree has (2, 0). All other trees have λ2 < 21. At n = 5 two
trees have λ2 = 10 and the third has λ1 < 10. At n = 4 one tree has λ1 = λ2 = 7 and the
path has λ2 < 7.
The exceptional trees are identified by direct determinants. For Y (1, 1, 1), Y (1, 1, 2)
and Y (2, 2, 2), in order, the characteristic polynomials are
X(X − 4)(X − 7)2 ,

X(X − 10)(X − 6)(X 2 − 20X + 95),

X(X 2 − 35X + 290)2 (X 2 − 26X + 161).
√
The largest root in the last line is (35 + 65)/2 > 21, twice. So Y (2, 2, 2) is the tree with
pair (2, 0) at seven, and Y (1, 1, 2) is the second tree with λ2 = 10 at five.
Graphs with a cycle Let G be connected with a cycle. By monotonicity λ2 (G) ≤ λ2 (T )
for every spanning tree T . For n = 6 and n ≥ 8 either G is a cycle, and Section 2 gives
λ1 (G) ≤ N − 1, or G has a spanning tree other than the path, whose λ2 is below N at
six and at most N − 1 from eight on. For n = 4, 5, 7 take each maximizing tree, add each
missing edge singly and repeat the pivot test. In all 3 + 12 + 15 = 30 cases the two counts
sum to at most one, at z = 7, 10 and 21 respectively. If G contains a maximizing tree T
it contains some T + e, and λ2 (G) ≤ λ2 (T + e) < z, which is at most the maximum. If
not, every spanning tree of G is a tree with λ2 below the maximum. So no graph with a
cycle attains the maximum.
Proof of Theorem 1 For n ≥ 15 every tree other than the path has λ2 ≤ N − 1 by
Section 8, and the same holds for 8 ≤ n ≤ 14 by the table. The preceding paragraph
extends this to all connected graphs other than the path, and λ2 (Pn ) = N by Lemma 3.
This is the last row of the theorem and its final assertion. The rows for 4 ≤ n ≤ 7 were
read off above.

15


Lluis Eriksson

The second distance Laplacian eigenvalue

13 Verification and scope
The proof has two finite computations with different purposes. The scalar calculation
checks a uniform implication for branches of arbitrary shape. The tree calculation handles
only bounded orders. Neither calculation extrapolates numerical eigenvalues.
Scalar computations The companion file Branch.lean imports only Init in Lean
4.36.0. Its theorems first, second, third and fourth cover the consecutive ranges of b
ending at 16, 32, 48 and 63, starting at one. Both cases are tested at each pair. In chain
a nonpositive denominator becomes zero by natural subtraction and remains zero. The six
rational checks in table order are bigRoot, bigInner, sideRoot, sideInner, sideShort
and sideTiny. These ten statements are proved by decide +kernel, and Lean reports
for each of them that it does not depend on any axioms. The remaining eleven statements
verify selected integer polynomial identities by grind, including the reserve update, the
centroid cancellation, the graft identity of Lemma 4 and the path identity. For each of
these Lean reports dependence on propext, Classical.choice and Quot.sound only.
The file checks/axioms.txt holds the 21 reports, one line per theorem, and the replay
script compares them line by line. The census theorems certify only that no pair fails both
tests. The counts 816 and 569 and the two least margins in Section 9 are not formalized.
Graph computation The files bounds.py and trees.py generate the entries in the three
tables of verification data. For the 5444 trees the second calculation in test_exact.py
generates all unordered collections of rooted branches with total size n − 1 and largest
size at most n/2. Joining them to a centroid covers all trees. The test compares each
inertia pair with that of the edge matrix in (2) using signs of leading determinants. At
zero leading minors it interpolates the characteristic polynomial and uses Descartes’ sign
rule, exact here since all roots are real. The exceptional characteristic polynomials are
also checked by evaluation at n + 1 distinct integers.
What is not formalized The graph enumeration, the translation to scalar tests, the
real inequalities and Theorem 1 lie outside the Lean formalization. In particular the
range 4 ≤ n ≤ 14, on which the theorem depends, is certified only by the two Python
computations. They use exact integer arithmetic and different algorithms, but they share
the adjacency builder, the canonical code used to match trees, and the table of thresholds.
This is a weaker certificate than the kernel census. An independent check needs only the
integer inertia of 5444 symmetric matrices of order at most 14 and of 30 further matrices.
The accompanying archive contains the code and replay instructions.

16


Lluis Eriksson

The second distance Laplacian eigenvalue

References
[1] M. Aouchiche and P. Hansen. Some properties of the distance Laplacian eigenvalues of a
graph. Czechoslovak Mathematical Journal 64 (2014), 751 to 761. Corollary 2.4, page 756, and
Conjectures 3.1 to 3.3, pages 759 and 760.
[2] M. Aouchiche and P. Hansen. Cospectrality of graphs with respect to distance matrices. Applied
Mathematics and Computation 325 (2018), 309 to 321. doi 10.1016/j.amc.2017.12.025.
[3] C. M. da Silva Jr. and V. Nikiforov. Graph functions maximized on a path. Linear Algebra
and its Applications 485 (2015), 21 to 32. arXiv 1412.8215v1, Theorems 4 and 5.
[4] H. Lin, Z. Du and B. Zhou. On the first two largest distance Laplacian eigenvalues
of unicyclic graphs. Linear Algebra and its Applications 546 (2018), 289 to 307. doi
10.1016/j.laa.2018.02.013.
[5] F. Tian and D. Wong. Relation between the matching number and the second largest distance
Laplacian eigenvalue of a graph. Linear Algebra and its Applications 558 (2018), 174 to 185.
doi 10.1016/j.laa.2018.08.026.
[6] F. Tian, D. Wong and J. Rou. Proof for four conjectures about the distance Laplacian and
distance signless Laplacian eigenvalues of a graph. Linear Algebra and its Applications 471
(2015), 10 to 20. doi 10.1016/j.laa.2014.12.015.
[7] J. Xue, H. Lin, K. C. Das and J. Shu. More results on the distance (signless) Laplacian
eigenvalues of graphs. Preprint (2017). arXiv 1705.07419v1, Section 1, items (c) to (f), and
Lemma 4.2.
[8] ProbXiv. Some properties of the distance Laplacian eigenvalues of a graph. Entry for Conjecture
3.3, machine generated comment 1, 17 August 2026. The example at order four.

17

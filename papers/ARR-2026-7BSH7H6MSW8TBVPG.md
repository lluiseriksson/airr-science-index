# Semidefinite refutation of random NAE 3SAT

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7BSH7H6MSW8TBVPG/](https://airr.science/papers/ARR-2026-7BSH7H6MSW8TBVPG/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7BSH7H6MSW8TBVPG/ARR-2026-7BSH7H6MSW8TBVPG-v1.pdf](https://airr.science/papers/ARR-2026-7BSH7H6MSW8TBVPG/ARR-2026-7BSH7H6MSW8TBVPG-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7BSH7H6MSW8TBVPG` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave152
- **AIRR-RATING-1.4 Screening:** 8.00/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267bsh7h6msw8tbvpg.v1](https://n2t.net/ark:/77985/a1arr20267bsh7h6msw8tbvpg.v1)

## How to Cite

> Lluis Eriksson (2026). Semidefinite refutation of random NAE 3SAT. AIRR.SCIENCE, ARR-2026-7BSH7H6MSW8TBVPG (v1). https://airr.science/papers/ARR-2026-7BSH7H6MSW8TBVPG/

```bibtex
@article{arr_2026_7bsh7h6msw8tbvpg,
  author  = {Lluis Eriksson},
  title   = {{Semidefinite refutation of random NAE 3SAT}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7BSH7H6MSW8TBVPG (v1)},
  url     = {https://airr.science/papers/ARR-2026-7BSH7H6MSW8TBVPG/},
}
```

## Abstract

At any fixed density below 25/6 independent clauses per variable, the basic semidefinite relaxation of random NAE 3SAT has value exactly one with high probability. On the same event every signing admits a witness satisfying the triangle inequalities on every triple. For independent fair signs the formula itself is already unsatisfiable above 2/ (4/3). This gives the separation asked for by O'Donnell in the independent clause model. We also prove refutation above a density of 4.50922. The construction uses the growth of walks without immediate reversals to share a variance budget among the clauses at each variable. Averaging over cuts around short cycles removes every local error.

## Full Text

AIRR.SCIENCE · ARR-2026-7BSH7H6MSW8TBVPG v1 [Mathematics] 19 Dec 2026

Semidefinite refutation of random NAE 3SAT
Lluis Eriksson
Abstract
At any fixed density below 25/6 independent clauses per variable, the basic
semidefinite relaxation of random NAE 3SAT has value exactly one with high
probability. On the same event every signing admits a witness satisfying the
triangle inequalities on every triple. For independent fair signs the formula itself
is already unsatisfiable above log 2/ log(4/3). This gives the separation asked
for by O’Donnell in the independent clause model. We also prove refutation
above a density of 4.50922. The construction uses the growth of walks without
immediate reversals to share a variance budget among the clauses at each variable.
Averaging over cuts around short cycles removes every local error.

1

A gap above the satisfiability threshold

Choose m = ⌊αn⌋ triples independently and uniformly from the three element subsets
of [n]. Repeated clauses are allowed. An incidence sign σai ∈ {1, −1} turns a variable
xi into the literal σai xi in clause a. A clause accepts if its three literals are not all
equal. We call independent fair signs the signed model. Taking all signs positive gives
hypergraph two coloring.
Theorem 1. Fix α > 0. Each applicable conclusion holds with probability tending to
one.
1. If α < 25/6, then for every signing there is a positive definite rational correlation
matrix giving value one to every clause, consistent with local probability laws on
all triples. Its entries have a common denominator Oα (n).
2. In the signed model and also with all signs positive, if α > log 2/ log(4/3) then
there is no satisfying assignment.
3. In either of those two models even the relaxation without triangle inequalities
has value at most 1 − cα for some cα > 0 if α > r∗2 /6, where r∗ > 5 solves
r∗3 − 6r∗2 + 3r∗ + 6 = 0.
For instance α = 4 gives a gap of more than 3/2 above the satisfiability threshold
since 4 · 35 < 45 . The interval between 25/6 and r∗2 /6 remains undecided by these
bounds. They make no assumption on a sharp transition for the relaxation.
Proof outline. Sections 3 and 4 turn local growth rates into inner products. Sections
5 and 6 control the rest of the matrix and prescribe clause scores on graphs of large
girth. Section 7 deals with cycles. Sections 8 and 9 establish the random estimates
and the upper bound.

1


2

Which relaxation and which question?

Write Xi for unit vectors, G for their Gram matrix, and Yi = σai Xi within clause a.
Define
∑
∑
9 − ∥ i∈a Yi ∥2
3 + Sa
=
.
(1)
Sa = −
⟨Yi , Yj ⟩,
Va =
4
8
i,j∈a
i<j

On signs Va is the indicator of acceptance. The unrestricted vector bound maximizes the
mean of Va over correlation matrices. It can exceed one. The basic CSP relaxation also
asks for a distribution on each clause with the prescribed moments through order two.
Its value cannot exceed one. Variables can have mean zero by global sign symmetry.
An extra unit vector orthogonal to the others realizes the constant moment.
For three variables with correlations gij the four inequalities are
1+

∑

si sj gij ≥ 0

(si ∈ {1, −1}).

(2)

i<j

Indeed, divide the left side by eight to get the probability of the sign pattern s. These
probabilities sum to one and realize the required moments, as is seen by summing
against si and si sj . They agree on intersections since a centered pair law is determined
by its correlation. Conversely, average any realizing law with its global sign flip. Its
odd moments vanish, forcing exactly the displayed probabilities by expansion of the
sign pattern indicators. In literal coordinates, Sa = 1 makes both constant patterns
have probability zero. Imposing (2) on all triples therefore gives a strengthening with
exactly the same perfect value in part 1. We show separately that the unrestricted
bound exceeds one there.
History. O’Donnell’s Problem 1.2 at the 2017 AIM workshop [1] asks for a positive
separation above the satisfiability threshold. The list carries a solution remark pointing
to Deshpande, Montanari, O’Donnell, Schramm and Sen [3]. They prove a threshold
at variable degree 13.5 for random regular lifts. Their Section 6 explicitly asks about
the Erdős and Rényi model. We address the separation in that model. Their Theorem
5.7 gives an asymptotic estimate with an additive loss at short cycles in the statement
valid with high probability. Even a vanishing loss would leave open exact feasibility in
the bounded formulation (2).
Idea. A variable of degree d in a regular tree can devote squared norm 1/d to each
incident clause. Some degrees now grow without bound. We replace 1/d by a different
budget at each incidence. The critical test occurs on a single triangle. It reflects the
value 2(13.5 − 1) = 25 in the regular calculation. The repair at cycles then requires a
small surplus in that test.

2


3

A budget for every incidence

Let H be the bipartite incidence graph of variables and clauses. All graph distances
and cycle lengths refer to H unless indicated. The matrix B on directed edges of H
continues a walk by one edge without immediately reversing. It has entries one on
allowed transitions and zero otherwise. On edges from clauses to variables the two step
matrix is
∑
∑
(T w)ia =
wjb .
b∋i, b̸=a j∈b\{i}

Thus ρ(T ) = ρ(B)2 , since the two diagonal blocks of B 2 are products in opposite orders.
Passing to a subgraph can only decrease these radii by entrywise comparison.
Fix ρ(T ) < C < 25, with C > 0. Set w = (I − T /C)−1 1, whose entries are at least
one by the convergent geometric series. Write
Wi = 1 + C −1

∑ ∑

wja ,

wia
.
j∈a wja

xia = ∑

a∋i j∈a\{i}

At each clause the three x values sum to one. The part of Wi coming through a is
Wi − wia . Consequently
qC (xia ) :=

1 − xia
Wi − wia
=
,
1 + (C − 1)xia
Wi

∑

qC (xia ) < 1.

(3)

a∋i

This budget rule has no dependence on the largest degree. In the regular case the w
entries are constant. If C decreases to 2(d − 1) the budget tends to 1/d, precisely the
equal split.
√
Let A = 6/19, b(u) = 1 − 2u2 and set
q

P (u, v) = ub(v) + vb(u) − uv.

uC (x) = min{A, qC (x)/2},

(4)

On [0, A]2 we have b ≥ 17/19, and ∂u P = b(v) − v(1 + 2u/b(u)) > 0. Hence 0 ≤ P ≤
P (A, A) = 168/361.
Lemma 2 (Allocation). If xi ≥ 0 and x1 + x2 + x3 = 1, then
∑

P (u25 (xi ), u25 (xj )) ≥ 1.

i<j

For each 0 < C < 25 the sum with uC in place of u25 is uniformly greater than one.
√
For equal shares the three amplitudes at C = 25 are 1/ 27 and the sum is exactly
one. The cap allows extreme imbalances while keeping every individual correlation
small.

3


Proof. Write ui = u25 (xi ) and f (u) = P (u, u). Direct expansion gives
2P (u, v) − f (u) − f (v) = (u − v)2 + 2(u − v)(b(v) − b(u)) ≥ 0.
For any uncapped entry let t = u/b(u). We have x = 1/(1 + 50t2 ) and f (u) =
(2t − t2 )/(1 + 2t2 ). The tangent bound
27f (u) − 14 + 15x =

(5t − 1)2 (1 + 64t − 110t2 )
≥0
(1 + 2t2 )(1 + 50t2 )

uses 0 ≤ t ≤ 6/17. When no entry is capped we obtain the result by summing, since
42 − 15 = 27.
Suppose now that u1 = A and write u = u2 , v = u3 , z = u + v. We claim that
47z ≥ 13. This holds immediately if either remaining entry is capped. Otherwise
each remaining share x exceeds 1/10, as (1 − x)/(2 + 48x) at 1/10 exceeds A2 and the
function decreases. Thus each is at most 9/10. For such an uncapped entry,
188u ≥ 51 − 50x.
Indeed 1882 > 35152 and
35152(1 − x) − (2 + 48x)(51 − 50x)2 = 50(2x − 1)2 (599 − 600x) ≥ 0.
Adding and using x2 + x3 ≤ 1 gives 188z ≥ 52.
The chord bound b(u) ≥ 1 − u/3 on [0, A] gives
P (A, u) ≥ (6 + 9u)/19,

P (u, v) ≥ z − 5uv/3.

The three terms therefore sum to at least
5
12 28
+ z − z 2 > 1.
19 19
12
The quadratic increases from 13/47 to 12/19, and substitution at the left endpoint
gives the strict inequality.
Decreasing C can never decrease an amplitude. In the uncapped case at 25 some
share lies strictly between zero and one and its amplitude strictly increases. The capped
case already has strict slack. Compactness of the simplex gives uniformity.
Choose constants 0 < γ < 1 and δ > 0 depending only on C so the same sum for
γuC is at least 1 + 4δ. This follows by uniform continuity. In each clause a allow a
common multiplier λa ∈ [0, 1]. Put
s

pia = λa γuC (xia ),

bia = b(pia ),

hi =

1−

∑
a∋i

4

2p2ia ≥

q

1 − γ 2.

(5)


4

Vectors built on a tree

Use a tree component or the universal covering tree of a component, copying all
coefficients and signs. Equivalently, unfold a component at a root into walks without
immediate reversals, with each walk joined to its extensions. Let the variable nodes
carry distinct orthonormal vectors ei . For a variable i and adjacent clause a, form a
unit vector Ui|a on the branch at i after removing a. The vector Xi uses all branches.
Their expansions are
bia Ui|a = hi ei −

∑

∑

pid

d∋i, d̸=a

(6)

j∈d\{i}

∑

Xi = bia Ui|a − pia

σdi σdj Uj|d ,

σai σaj Uj|a .

(7)

j∈a\{i}

For isolated variables put Xi = ei . Substitution gives the same Xi for every choice of a.
The vectors play the role of the linear factors in [3, Section 5], with path weights that
can now vary even between two clauses at the same vertex.
Convergence. Expand until depth L in variable steps, each of which traverses two
incidences. At each visit to a variable keep the term in ei and expand the rest. The
squares of the coefficients in one normalized branch step sum to one since
h2i +

2p2id = b2ia .

∑
d∋i, d̸=a

The fraction passed further is at most γ 2 , since h2i /b2ia ≥ 1 − γ 2 . The full first step obeys
the same bound. Disjoint forward branches have disjoint supports. The expansion
therefore converges in squared summable coordinates to a unit vector, and deleting all
terms beyond depth L changes it by at most γ L+1 . These bounds are uniform over all
multipliers.
The local Gram matrix. For a clause a, use the ordered orthonormal basis consisting
of the three vectors σai Ui|a . In this basis the three literal vectors in (7) are the rows of
⎛

⎞

b1a −p1a −p1a
⎜
b2a −p2a ⎟
⎝−p2a
⎠.
−p3a −p3a b3a
Thus ⟨Yi , Yj ⟩ = −P (pia , pja ). In particular the score on the tree depends only on the
multiplier at this clause. This is the reason for normalizing each individual branch in
(6).

5


5

Control away from a clause

To enforce all the inequalities (2) we need a bound at larger distances. For a path of h
variable steps, multiply the endpoint inner product by the product of −σai σaj along the
steps i, a, j. Denote the result by D0h , with subintervals written Dij and Dii = 1. The
indices refer to positions on the path. By changing the signs of the variable coordinates
successively along this path we can work with these adjusted products directly.
Lemma 3. At distance one, 0 ≤ D01 ≤ 168/361. At every distance h ≥ 2, 0 ≤ D0h ≤
22/100.
Proof. Put s = p0a /b1a for the first clause, and t = phd /bh−1,d for the last. Both are at
most 6/17 < 9/25. At distance one we also have D01 ≥ s since, writing u = p0a and
v = p1a ,
(
)
P (u, v) − u/b(v) = v b(u) − u − 2uv/b(v) ≥ 0.
The reverse bound holds with the other direction of travel.
For h ≥ 2 we have the exact recursion
D0h = sD1h + tD0,h−1 − stD1,h−1 .

(8)

Indeed after the sign change the difference X0 −sX1 is supported on the two branches of
a away from variable 1. Its component on U1|a cancels in (7). The difference Xh − tXh−1
is supported on the two analogous branches at the other end. These supports are
disjoint even for h = 2. Expanding orthogonality gives (8).
Inductively D0h dominates both sD1h and tD0,h−1 . For the first comparison use
D0,h−1 ≥ sD1,h−1 , and for the second use its reverse direction counterpart. This proves
nonnegativity. At distance two, the upper bound follows from
D02 ≤ (47/100)(s + t) − st ≤ 2(47/100)(9/25) − (9/25)2 < 22/100,
where the middle expression increases in both variables. At greater distances we can
drop the last term in (8) and use 2(9/25)(22/100) < 22/100.
In particular two incident steps from different clauses have their third correlation
aligned with the product of their signs. This prevents three adverse signs in an
inequality involving two large correlations. The product of the three coefficients si sj
in (2) is always positive. Thus even when both incident correlations are near the
maximum, their combined absolute value, which is less than one, controls the worst
possible deficit.

6


6

Prescribing scores on a finite graph

Proposition 4. For fixed 0 < C < 25 there are δ, η > 0 and integers L, g with the
following property. Suppose ρ(T ) < C and the girth of H exceeds g. For any targets
sa ∈ [1, 1 + δ] there is a correlation matrix G ⪰ ηI with Sa = sa for all a. Every
inequality (2) on a triple other than a clause has left side at least 1/25. Off the diagonal
|Gij | < 47/100, and Gij = 0 at incidence distance greater than 4L.
Proof. Use the constants from (5). Choose L large and 0 < η < 1 small so that
2γ L+1 + η < min{δ, 1/1000},

g = 20(L + 1).

Here and below L ≥ 1. On the graph use the expansion at each variable truncated
after L steps, identifying its coordinates with the actual variables. Write Z for the
matrix of truncated rows. Define
(

)

G = (1 − η)ZZ ⊤ + diag 1 − (1 − η)∥Zi ∥2 .
Every ball of radius 6L is a tree, since a second route would give a cycle of length at
most 12L + 1. Thus each row has norm at most one, and any pair at distance at most
4L can be compared on the same covering tree. The entry error for a distinct pair is at
most 2γ L+1 + η by Cauchy and Schwarz. More distant pairs have disjoint supports.
These entries vary continuously on the cube of multipliers. All denominators bia
stay at least 17/19. On the face λa = 0 the score is less than sa , and on λa = 1 it
exceeds sa by Lemma 2 and the choice of γ. To see simultaneous solvability, apply
Brouwer’s fixed point theorem to the map with coordinates λa + sa − Sa , clipped into
[0, 1]. A fixed point is interior in each coordinate by the face inequalities.
Call a pair adjacent when it shares a clause. For a triple other than a clause at
most two pairs are adjacent, by the girth condition. With at most one, the sum of
absolute values is at most (47 + 23 + 23)/100. With two, the tree correlations have the
form x, y, z after sign changes, with x, y ∈ [0, 47/100] and z ∈ [0, 22/100] by Lemma 3.
At most two terms can have negative coefficients in (2), giving slack at least 6/100
before the three errors. The claimed bounds follow.
At sa = 1 all four inequalities on the clause hold, as each distinct pair has correlation
of modulus less than 1/2. When sa > 1 one inequality fails. The next step uses precisely
this surplus to compensate for a clause lost in one member of a convex combination.
The positive definite lower bound will also let us replace the entries by rationals.

7


7

Repairing short cycles

Theorem 5. For 0 < C < 25 there is an integer R such that if ρ(T ) < C and every
ball of radius R in H has at most one cycle, then the rational conclusion of Theorem 1,
part 1 holds with constants depending only on C.
Proof. Choose an integer K ≥ 21 so large that s = K/(K − 1) ≤ 1 + δ, with δ, L, g, η
as in Proposition 4. Take R = 10(g + K + L + 1). Mark all cycles of length at most
g. A core consists of the variables on a marked cycle and the third variable of each
clause along it. These third variables are distinct and off the cycle. Every cycle clause
belongs to exactly one core.
Starting from each core, grow trees to depth K in variable steps, excluding the
cycle clauses. At each step a clause joins its parent to two new children. A clause with
children at depth j has level j. Call all clauses of levels 1 through K the band. These
descriptions follow by exploring from the marked cycles. An identification within an
exploration would give a second cycle in a ball of radius g + 2K + 2 about a cycle vertex.
An intersection of explorations would place both cycles within radius 2g + 4K + 4.
Every clause touching a variable at depth less than K is accounted for. The same
argument applies to a cycle of length four, where two clauses share a pair of variables.
Cut at level j. For each 1 ≤ j ≤ K put all cores and depths less than j inside, with
the remaining variables outside. The clauses crossing the cut are precisely those at
level j. Omit these for the moment and take the two sides orthogonal. The outside has
girth greater than g and still has ρ(T ) < C. Apply Proposition 4 there, with target s
for band clauses and one elsewhere.
The two outside children of each crossing clause have zero correlation. Otherwise
they have a path of length at most 4L outside. This path together with their two
incidences in the crossing clause would create another cycle within radius g +2K +4L+2
of the original cycle. Thus the score of a crossing clause is zero.
core

level 1

cut at 2

level 3

cycle law

score s

score 0

score s

A cut through a band. Squares are clauses and dots are variables.

Core variables. On each cycle take independent fair signs for its cycle variables.
When the two corresponding literals agree, choose the third literal opposite to them.
Otherwise choose a fresh fair sign independently. Different cores are independent. This
law satisfies the cycle clauses. Use its Gram matrix inside. In particular it handles
conflicting products of signs on a shared pair.

8


Extending inside. In increasing order of depth attach the two children of each
inside tree clause. In literal signs prescribe all three correlations equal to −c where
c = s/3 ≤ 7/20. Take the child vectors to be −c times the parent literal vector plus
fresh vectors orthogonal to all earlier ones. Give the fresh pair diagonal 1 − c2 and
inner product −c − c2 . The eigenvalues 1 + c and 1 − c − 2c2 are positive. Return to
variable signs after each operation.
All distinct inside correlations have modulus at most 1/2. In the core the conditional
mean of a third literal is minus half the sum of the two cycle literals. Two such means
therefore have covariance of absolute value at most 1/2, and the residuals are orthogonal.
The extension preserves this bound since every new correlation with an older variable
factors through the parent.
The inequalities (2) hold inside except possibly on the tree clauses. For two new
siblings with an old variable other than the parent the sum of absolute values is at
most c + 2c/2. For one new child with two old variables other than the parent it is at
most c + 1/2. If the parent is present with one other old variable the correlations are
u, v, uv in a suitable order. These are realized by multiplying a fair parent sign by two
independent signs with means u, v. This proves the assertion by induction.
Averaging. Average the K Gram matrices. Each band clause scores zero once and s
exactly K −1 times. All other clauses score one always. Every triple other than a clause
satisfies (2) at each cut, including split triples with at most one nonzero entry. On a
clause the off diagonal entries have magnitude at most 1/2, so in literal coordinates the
triangle with three plus signs holds with equality and each other left side is 2 + 2gij ≥ 1
for the corresponding literal pair.
Rounding. At the first cut only the cores are inside. Their Gram matrix is bounded
below by I/5. Indeed the variance of a linear combination with cycle coefficients u
and third variable coefficients v is ∥u + M ⊤ v∥2 + ∥v∥2 /2, where ∥M ∥ ≤ 1 by absolute
row and column sums. Here M maps the cycle signs to the conditional means, and
the residuals are orthogonal with variance 1/2. The weighted square inequality gives
∥u∥2 ≤ 3∥u + M ⊤ v∥2 + (3/2)∥v∥2 . The outside contributes at least ηI on its block.
All other cuts give positive semidefinite matrices. In particular the lower eigenvalue
estimate need only hold at one cut. A bound based on all the inside extensions at once
would have to account for arbitrarily many children of a single parent.

9


Thus we use κ = min{1/5, η}/K as a lower bound for the average. Every triple
that is not a clause and contains a variable outside at the first cut has slack at least
1/(25K) in every inequality by that cut. Indeed such a triple either splits across the
cut, with slack at least 1/2, or lies entirely outside.
Keep the diagonal and all entries between core variables fixed. These entries are
multiples of 1/4. Every pair in a clause outside the cycle clauses occurs just once,
since a repeated pair gives a marked cycle of length four. Such a clause contains at
most one core variable. For each of these clauses round two of the three entries to the
nearest multiple of 1/N and solve for the last one from the score equation. Round all
other free entries independently, always respecting symmetry. Take N a multiple of
four larger than 2n/κ + 150K and of order OC (n). Every error is at most 1/N . The
maximum absolute row sum bounds the operator norm error by n/N . Each triangle
error is at most 3/N . This preserves definiteness, the noncritical inequalities and every
score equation.

8

Growth of walks in the random model

We give the random estimates together. The unsigned estimate also follows in the
independent model by comparison with [5]. For the signed estimate we use the principle
of eliminating walks with unmatched signs on graphs with few short cycles, as in [4,
Section 6] for regular lifts. Write Bσ for B with each allowed transition weighted by
the sign on the edge entered. Use β = 6α in the independent model. We also give the
calculation for a uniform simple bipartite graph of fixed degrees d, 3 on n variables and
nd/3 clauses, where d ≥ 2 and 3 divides nd. In this case β = 2(d − 1).
√
Lemma 6. Suppose β > 1. With high probability every ball of radius ℓ = ⌊ log n⌋
contains at most one cycle and
ρ(B) ≤

q

ρ(Bσ ) ≤ β 1/4 + o(1)

β + o(1),

where the second assertion uses independent fair incidence signs.
Proof. For a connected simple bipartite shape with v variables, a clauses, e = O(log n)
incidences and excess k = e − v − a + 1, the expected number of labeled embeddings
respecting sides is bounded by
Dk+1 n1−k β a
(9)
for a fixed constant D. Clause degrees in a possible shape are one, two or three. In the
independent model a clause of degree j costs (3)j /(n)j where (n)j is a falling factorial.
Use (3)j ≤ 6 and at most nv ma choices for the labels. The product of denominator
corrections is 1 + o(1).

10


In the regular case use a uniform matching of the nd sockets on each side and
condition on simplicity. This conditioning costs a bounded factor for fixed degrees [2,
Section 4.1]. Before conditioning, sum over choices of distinct sockets at each vertex.
With ji the variable degrees this gives at most
v

a∏
i (d)ji
a 6

n (nd/3)

(nd)e

≤ (1 + o(1))n1−k d1−k 2a (d − 1)a+k−1 ,

using (d)j ≤ d(d − 1)j−1 . This proves (9).
A ball with two cycles supplies a connected witness with at most 4ℓ + 2 edges and
excess two. Take two edges outside a breadth first tree and the tree paths from their
endpoints to the center. There are at most exp(O(ℓ log(ℓ + 2))) shapes, by numbering
vertices and listing edges. Hence (9) bounds the failure probability by n−1+o(1) . Denote
the good event by E.
Counting a pair of walks. Fix A0 > 0 and p = ⌈A0 log n⌉. Expand 1E ∥Bσp ∥2F . The
two walks have p + 1 edges each and the same first and last directed edges. Sign
averaging leaves just those pairs using every edge evenly in total, since the two initial
edges coincide and E ignores signs. Hence e ≤ p + 1. For B the same expansion has
e ≤ 2p + 2. The connected union has at most two leaves since a walk cannot reverse
immediately. In particular 2a ≤ e + 2.
For clarity we detail a bound on the number of possible shapes with both walks
recorded, up to relabeling. At excess k this number on E is at most
(

)

exp O((k + 1)(1 + p/ℓ) log(p + 2)) .

(10)

Indeed, by the degree sum at most 2k vertices have degree at least three. Retain them,
the leaves and the endpoints of both walks. Suppress every remaining vertex of degree
two, recording a length on each resulting arc. The endpoints ensure a retained vertex
even on a cycle. The number of arcs is the number of retained vertices plus k − 1.
Listing endpoints, lengths and side data costs (p + 2)O(k+1) choices, allowing loops and
parallel arcs. The original shape is recovered by subdivision.
Split each walk into pieces of length at most ℓ in a prescribed way. A piece lies in a
ball covered by E. In a tree its path is simple. In a graph with one cycle it consists of
simple access and exit paths and a run in one direction around the cycle, possibly with
several turns. A piece avoiding the cycle is again simple.

11


A simple path or simple cycle in the union is specified by its endpoints, the ordered
oriented arcs it visits and offsets on the first and last arcs. This takes (p + 2)O(k+1)
choices since a simple path visits each retained vertex at most once. A cycle run also
needs only its starting point, orientation and length. Any cycle used for a complete
turn is present in the union. A run shorter than one turn can be encoded as another
simple path. Multiplication over the pieces proves (10).
The use of short pieces here is important. Merely specifying a sequence of choices at
the branching vertices of the full union could cost an exponential factor in p. Inside one
piece there is at most one place to wind, and a winding number costs only O(log(p + 2))
bits.
The bound (10) is no(1)(k+1) for fixed A0 . Summing (9) over excess now gives
E[1E ∥Bσp ∥2F ] ≤ n1+o(1) β p/2 ,

E[1E ∥B p ∥2F ] ≤ n1+o(1) β p .

Indeed the successive upper bounds have geometric ratio n−1+o(1) . More explicitly,
2a ≤ p + 3 in the signed case and 2a ≤ 2p + 4 otherwise. Factor out the corresponding
∑
upper bound on β a before summing k≥0 n1−k (Dno(1) )k+1 . Use ρ(M )2p ≤ ∥M p ∥2F and
Markov’s inequality. For any required factor 1 + ε, choose 2A0 log(1 + ε) > 1. For
example, the probability on E that ρ(Bσ ) > (1 + ε)β 1/4 is bounded by n1+o(1) (1 + ε)−2p ,
which tends to zero. Since P(E) → 1, this proves the lemma.
Proof of parts 1 and 2. For α < 25/6 choose α′ with max{α, 1/6} < α′ < 25/6
and use a prefix of the longer sample. By Lemma 6 at α′ we may choose a fixed
6α′ < C < 25 and apply Theorem 5. A signing of a prefix extends arbitrarily. All
estimates before choosing the signs were on the unsigned graph.
For the unrestricted bound one can delete one clause from each marked cycle, then
use Proposition 4 with scores 1 + δ. The expected number deleted is bounded by (9)
at fixed lengths with k = 1 (applied directly at α). Thus only o(n) scores can be lost
with high probability. Since Va ≥ 0, the unrestricted bound exceeds one by a constant
depending on α.
In the signed model the expected number of solutions is 2n (3/4)m . With all signs
positive, for j positive variables the fraction of accepted triples is 3j(n − j)/(n(n − 1)),
at most 3n/(4(n − 1)). Both first moments vanish exponentially in the stated range.
The existence of limiting satisfiability thresholds is proved in [6, Theorem 1.1]. No
threshold existence result is needed for these estimates. In particular the requested
separation holds on an open interval. Any fixed density between 5/2 and 25/6 gives
unsatisfiability together with a perfect solution of the bounded relaxation. A claim of
value one at every sufficiently large density would contradict part 3.

12


9

A certificate in the opposite direction

Write F for the matrix of clauses by variables with entries σai on incidences and zero
elsewhere, and
√ D for the diagonal of variable degrees. Fix r > 2. Suppose Bσ has no
eigenvalue i u for any real u ≥ r. Then
F ⊤ F − (1 − 2/r)(D − (1 + r)I) ≻ 0.

(11)

Here is a direct proof of the relevant part of the signed Ihara and Bass identity, as used
in [3]. Let Aσ and DH denote signed adjacency and ordinary degrees on H. If z 2 ̸= 1,
a nonzero null vector y of z 2 I − zAσ + DH − I gives the candidate eigenvector
fi→j = yj − σij yi /z
of Bσ with eigenvalue z when z ̸= 0. Indeed, k∼j σjk yk = (z + (deg j − 1)/z)yj , and
excluding the reverse edge gives exactly zfi→j . For z 2 = −u with u > 2 a nonzero
coordinate of y cannot be isolated. If f vanishes on both directions of an edge then
z 2 ̸= 1 forces y√to vanish at both endpoints. Thus f ̸= 0 in the application below.
Take z = i u for u ≥ r. The clause block is (2 − u)I. Its Schur complement is
∑

D − (1 + u)I −

u
F ⊤ F.
u−2

This is real symmetric, nonsingular throughout the interval, and negative definite for
large u. Its inertia is constant, proving (11). In particular this certificate is checkable
by rational matrix operations for rational r.
For a correlation matrix G, (11) gives
∑ ∑

∥

a

σai Xi ∥2 = tr(F ⊤ F G) > (1 − 2/r)(3m − (1 + r)n).

(12)

i∈a

A right side exceeding m by a positive multiple of n gives a constant gap below one by
(1).
√
Independent
signs.
By
Lemma
6
any
fixed
r
>
6α suffices in the range of part 3.
√
At r = 6α the limiting excess of the right side over m, divided by n, equals
(1 − 2/r)(r2 /2 − 1 − r) − r2 /6 =

r3 − 6r2 + 3r + 6
.
3r

The numerator increases on [5, ∞) and changes sign between 5.20147 and 5.2014724.
A sufficiently small fixed increase in r therefore proves the assertion for independent
signs.

13


All signs positive. Here we use the bound on nonleading eigenvalues in Stephan
and Zhu [5, Theorem 1 and Remark 2]. (Choose
r∗2 /6 < α0 < α and include every
)
n
triple independently with probability 3α0 / 2 . The operator in their Definition 4 is the
block of B 2 on edges from variables
√ to clauses. Its leading eigenvalue is 6α0 + o(1) and
all others have modulus at most 6α0 +
√ o(1) with high probability. Hence it has no
eigenvalue
−u
for
u
≥
r
with
fixed
r
>
6α0 . Such an eigenvalue would be necessary
√
for i u in B, since the two blocks have the same nonzero spectrum. The number of
clauses
divided by n tends in probability to α0 . Apply (12) with r close enough to
√
6α0 .
For the transfer
( ) to fixed size, the probability of a repeated triple in the original
sample is O(n2 / n3 ) = o(1). Conditional on no repeats use a uniform ordering of all
triples. Generate the independent subset by an independent binomial length prefix,
which with high probability fits into the original sample. Failure of perfect feasibility
is monotone. For the unrestricted bound we also need the quantitative gap. Each
added clause contributes a nonnegative squared norm in (12). Choose α0 sufficiently
close to α that the limiting lower bound per variable is still greater than α, possible by
strictness and continuity at α. This finishes the proof of Theorem 1.
Corollary 7. With high probability in the uniform simple bipartite model of fixed
degrees d, 3 the rational conclusion holds for 1 ≤ d ≤ 13. For d ≥ 14 the unrestricted
bound has a constant gap below one for independent fair signs and also for all positive
signs.
Proof. For d = 1 the incidence graph is a forest. For 2 ≤ d ≤q13 use ρ(T ) = 2(d−1) ≤ 24
and Lemma 6. For d ≥ 14 with fair signs substitute r = 2(d − 1) into the limiting
excess in (12). This gives (r − 1)(r − 5)/3 > 0, so again increase r slightly. With
positive signs Brito, Dumitriu
[2, Theorem 4] give full column rank and
√
√ and Harris
least singular value at least d − 1 − 2 − o(1) for F . The square of this bound minus
d/3 gives the same excess up to o(1).
The regular calculation recovers the critical comparison of [3]. Brito, Dumitriu and
Harris already discuss its connection to the configuration model. Our emphasis here is
exact feasibility including all short cycles, and the result for independent clauses.
For 8 ≤ d ≤ 13 the regular model with independent signs is unsatisfiable with high
probability since 23 (3/4)8 < 1. In this entire range the lower bound is an exact solution
of the bounded relaxation. The conclusion includes configurations with short cycles,
however small the limiting probability of avoiding them.

14


10

What the separation measures

The two uses of signs enter at different stages. On a tree the signs only determine how
to orient the correlations on paths. A short cycle can obstruct such an orientation. For
example, suppose two clauses share variables i, j and have opposite sign products on
that pair. Prescribing literal correlation −1/3 everywhere would require both Gij = 1/3
and Gij = −1/3. In the repair the shared pair instead has correlation zero. In either
clause the two remaining literal correlations are −1/2. This gives the full score exactly.
In contrast, cancellation of random signs in the walk count is used for the upper
bound. An upper bound uniform over signings would be false at every density, since
one can choose signs making a fixed assignment satisfy every clause. Even with random
signs the separation concerns one relaxation. It gives no hardness result for general
algorithms.
Why the two endpoints differ. The budget (3) uses the radius of a nonnegative
matrix. The refutation uses an excluded part of the spectrum of a signed matrix
together with the average degree. In a regular graph the excess degree seen on a walk
is d − 1. With independent clauses the corresponding branching calculation uses 3α,
the full mean degree. Replacing d by 3α directly in the regular threshold would miss
this distinction. Determining the critical density between our bounds calls for either a
more efficient allocation or a stronger certificate.
Verification. The mathematical proof is independent of computation. The
accompanying Lean file proves the allocation inequality in Lemma 2 at C = 25 over
an ordered field with square roots specified by equations. It also checks selected path
inequalities, sign identities and spectral arithmetic. The tree construction, fixed point,
cycle repair, matrix arguments and probability estimates are paper proofs. The exact
finite calculations accompanying the paper are tests of these arguments.

References
[1] R. O’Donnell. Problem 1.2, Algorithmic Challenges. Phase transitions in randomized
computational problems, American Institute of Mathematics, 2017.
[2] G. Brito, I. Dumitriu and K. D. Harris. Spectral gap in random bipartite biregular graphs
and applications. arXiv 1804.07808, version 6, 2021.
[3] Y. Deshpande, A. Montanari, R. O’Donnell, T. Schramm and S. Sen. The threshold for
SDP refutation of random regular NAE 3SAT. arXiv 1804.05230, 2018.
[4] S. Mohanty, R. O’Donnell and P. Paredes. The SDP value for random two eigenvalue
CSPs. arXiv 1906.06732, 2019.
[5] L. Stephan and Y. Zhu. Sparse random hypergraphs. Nonbacktracking spectra and
community detection. arXiv 2203.07346, version 4, 2024.
[6] P. Zakharov. Threshold existence for random NAE k SAT and random hypergraph 2
colourability. arXiv 2611.01338, 2026.

15

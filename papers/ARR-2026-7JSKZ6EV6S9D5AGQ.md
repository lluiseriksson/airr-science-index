# The most reliable networks with six redundant edges

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7JSKZ6EV6S9D5AGQ/](https://airr.science/papers/ARR-2026-7JSKZ6EV6S9D5AGQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7JSKZ6EV6S9D5AGQ/ARR-2026-7JSKZ6EV6S9D5AGQ-v1.pdf](https://airr.science/papers/ARR-2026-7JSKZ6EV6S9D5AGQ/ARR-2026-7JSKZ6EV6S9D5AGQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7JSKZ6EV6S9D5AGQ` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave170v2
- **AIRR-RATING-1.4 Screening:** 7.85/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267jskz6ev6s9d5agq.v1](https://n2t.net/ark:/77985/a1arr20267jskz6ev6s9d5agq.v1)

## How to Cite

> Lluis Eriksson (2026). The most reliable networks with six redundant edges. AIRR.SCIENCE, ARR-2026-7JSKZ6EV6S9D5AGQ (v1). https://airr.science/papers/ARR-2026-7JSKZ6EV6S9D5AGQ/

```bibtex
@article{arr_2026_7jskz6ev6s9d5agq,
  author  = {Lluis Eriksson},
  title   = {{The most reliable networks with six redundant edges}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7JSKZ6EV6S9D5AGQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-7JSKZ6EV6S9D5AGQ/},
}
```

## Abstract

A connected network has six spare edges if deleting six edges can leave a tree. We determine every network of this kind that maximizes the probability of remaining connected under independent edge failures. For each size there are at most two contenders. When there are two, the optimum changes exactly once as the survival probability varies. This resolves the corank six case of the existence conjecture of Ath and Sobel and proves Conjecture 2 of Landgren and Steif. The proof uses tangents to matroid polynomials to compare entire sets of integer lengths at once. A finite integer computation certifies the comparisons. We also obtain sharp bounds on connected deletion counts and a stability estimate for the number of spanning trees.

## Full Text

AIRR.SCIENCE · ARR-2026-7JSKZ6EV6S9D5AGQ v1 [Mathematics] 18 Dec 2026

NETWORK DESIGN

The most reliable networks
with six redundant edges
Lluis Eriksson
Abstract. A connected network has six spare edges if deleting six edges can leave
a tree. We determine every network of this kind that maximizes the probability of
remaining connected under independent edge failures. For each size there are at
most two contenders. When there are two, the optimum changes exactly once as
the survival probability varies. This resolves the corank six case of the existence
conjecture of Ath and Sobel and proves Conjecture 2 of Landgren and Steif. The
proof uses tangents to matroid polynomials to compare entire sets of integer lengths
at once. A finite integer computation certifies the comparisons. We also obtain
sharp bounds on connected deletion counts and a stability estimate for the number
of spanning trees.

1 When can one design serve every probability?
Let G have n ≥ 1 vertices and m = n + 5 edges. We allow loops and parallel edges.
Each edge survives independently with probability p ∈ (0, 1), and every vertex stays.
Write RG (p) for the probability that the surviving graph is connected. A uniform
optimum maximizes this probability simultaneously for all p. We count graphs up
to isomorphism. The following conclusion holds also among simple graphs whenever
they exist, that is, for n ≥ 5.
Theorem 1. The optimum is unique and independent of p except when
m ∈ {11, 20, 22}

or m = 15q + 6, 15q + 9

(q ≥ 1).

At each displayed size there is no uniform optimum. Two graphs share first place
at a single probability. At every other probability the optimum is unique. All the
optima are balanced weak subdivisions of the Petersen graph, specified in Sections 2
and 3.
Romero [11] established nonexistence for simple graphs in the second infinite
family. The first failure in the range n ≥ 10 of Ath and Sobel is at n = 15. For
large sizes the exceptional orders have density 2/15. At m = 22, one extra spanning
tree suffices to change the optimal design at small p. Brand, Cohen, Haber and
Barzel [6, 4] already give the Petersen placements used here near zero failure at
large orders. Section 4 compares their probability scale and enumeration with our
switching rule.

1


Lluis Eriksson

Network reliability in corank six

2 An explicit design for each size
Label the Petersen graph P by the following list of edges, starting at index zero. A
pair of digits denotes its endpoints.
01, 02, 03, 14, 15, 26, 27, 38, 39, 46, 48, 57, 59, 69, 78.
Write m = 15q + r with 0 ≤ r < 15. For a mask a take the length of edge i to be
q plus bit i of a, with the least significant bit first. Contract edges of length zero
and replace each positive edge by a path of the indicated length with fresh internal
vertices. Zero edges must form a forest. Such a construction is a weak subdivision.
It is balanced when lengths differ by at most one, counting zeros.
r

0

1

2

3

4

5

6

7

A for q ≥ 1

0

1

48

176

596

3361

977

986

724∗

504

1016∗

683

2032

B for q ≥ 1
A for q = 0
r
A for q ≥ 1

8

9

10

11

12

13

14

3002

3957

12243

8171

8190

8191

16383

12243

8171

8190

8191

16383

B for q ≥ 1

3068

A for q = 0

2812

3957

B for q = 0

12247

A star restricts the entry to q = 1. A blank in a B row leaves A alone. The six
initial blanks at q = 0 are outside the range m ≥ 6.
0

0
3
2

3

7

1

5
9

2

7

8

1

5
9

8

6

4

6

4

A

mask 977

B

mask 504

Figure 1. The two designs for m = 15q + 6, q ≥ 1. Thick edges give the six longer
paths. On the left every vertex meets a long path. On the right three pairs of long
paths meet at vertices 1, 2, 3. Unlabelled crossings are not vertices.

2


Lluis Eriksson

Network reliability in corank six

3 The switching rule
Let Cj (G) be the number of sets of j edges whose deletion preserves connectivity.
Only 0 ≤ j ≤ 6 can contribute. Thus
RG (p) =

6
X

Cj (G)pm−j (1 − p)j .

(1)

j=0

The two designs have identical counts through j = 2. Put s = p/(1 − p) and write
(a, b, c, −d) for the difference Cj (A) − Cj (B) in order from j = 3 to 6. Dividing the
reliability difference by pm−6 (1 − p)6 gives
as3 + bs2 + cs − d.

(2)

The following entries specify every comparison.
m

a

b

c

d

11
20
22

0
1
1

1 2
11 33
11 39

1
43
1

For m = 15q + 6 and q ≥ 1 they are
a = q, b = 6q 2 + 2q, c = 11q 3 + 6q 2 ,
d = 20q 4 + 36q 3 + 13q 2 − 2q − 1.
For m = 15q + 9 and q ≥ 1 they are
a = q + 1,

b = 6q 2 + 10q + 4,

c = 11q 3 + 27q 2 + 21q + 5,

d = 20q 4 + 44q 3 + 25q 2 − 2.
All entries except the first zero are strictly positive. Formula (2) is strictly increasing
for s ≥ 0, with a unique positive root s∗ . Choose B below p∗ = s∗ /(1 + s∗ ), and A
√
above it. For m = 11 this gives p∗ = 1 − 1/ 2.
The limiting threshold. In both infinite families s∗ /q → λ, where λ3 + 6λ2 +
11λ = 20. Indeed, substitute s = qz in (2) and divide by q 4 . At any two positive
arguments bracketing λ the limiting signs are opposite, so the roots converge.
Consequently q(1 − p∗ ) → 1/λ. At any fixed survival probability below one, the
tree count eventually decides both families.

4 Relation to the conjectures and prior work
Ath and Sobel [5] proposed four families of uniformly optimal simple networks. We
address their Petersen family. In the existence form recorded as Conjecture 2 of
Romero and Safe [13], one asks for a uniform optimum when the corank m − n + 1
3


Lluis Eriksson

Network reliability in corank six

lies between five and eight and the order is at least 2c − 2 for corank c. Romero
and Safe disproved this statement at corank five. At corank six the order condition
is n ≥ 10, or m ≥ 15. Theorem 1 gives the exact exceptions in that range.
Romero [11] proved that for n = 15q + 4, q ≥ 1, there is no uniform optimum
among simple graphs of corank six. This is precisely m = 15q + 9. Our contribution
in this family is the classification at each probability, including ties and the extension
to multigraphs. The full result also gives the other infinite family n = 15q + 1, the
two isolated exceptions within the order condition, and a positive existence theorem
for every remaining size in that range.
The prescribed sequence of Petersen subdivisions was already known to fail.
Landgren and Steif [7, Section 10.2] showed this for residues five and ten. This
leaves open the possibility of a different uniform optimum. For instance, for
m = 15q + 10 one always exists. For m = 15q + 5 with q ≥ 1, the only failure of
existence is q = 1.
Landgren and Steif asked in their Conjecture 2 whether every optimum at every
probability must be a balanced weak subdivision of P , allowing multigraphs of all
orders. We prove this and identify the subdivisions. The case m = 15 for simple
graphs was known [10]. Myrvold and colleagues [9] found the obstruction at m = 11
for simple graphs. Proposition 10.5 of [7] treats multigraphs and gives the tree
counts 224 and 225. Our argument also certifies the full comparison there.
Smaller coranks. Trees, cycles and balanced theta graphs give uniform optima
at coranks zero, one and two, respectively, allowing contractions at small orders.
At corank three the core is K4 [7, Theorem 8.3]. At corank four Boesch, Li and
Suffel [3] proposed successive subdivisions along perfect matchings of K3,3 . Wang
[8] claimed a proof. Landgren and Steif [7, Sections 9.1 and 9.4] corrected the
choices for m ≡ 5 (mod 9), m ≥ 14, retaining the core K3,3 . For simple graphs at
corank five, Romero and Safe [13] gave infinitely many failures of existence and
Romero [12] proved finiteness of the uniform optima. At corank six both existence
and nonexistence recur infinitely often.
The probability scale in Brand, Cohen, Haber and Barzel. Let f denote
their failure probability, so f = 1 − p. At redundancy six their equation (4) reads
n = 10 + 15(c − 1) + r, so their short chain length c is our q ≥ 1. Their λ counts long
chains and equals our integer residue r. Their Definition 2.2 concerns an interval
near f = 0 for each fixed size. Their Theorem 2.9 characterizes the optimum there
for n > n0 (6) by lexicographic minimization of marked cut coefficients [6]. The
order cutoff is unspecified.
The failure scale 1/q already occurs in [6]. In the discussion of their (12) and the
proof of Lemma 4.1, their variable s corresponds to u = cf /(1 − f ) = q/s, where
the last s is our survival odds. Their (25) gives a comparison interval with upper
endpoint u0 /(q + u0 ) for sufficiently small u0 . This yields a necessary condition for
uniform optimality. It does not locate a Petersen crossing.

4


Lluis Eriksson

Network reliability in corank six

For either infinite family, write Dq (s) for (2). At fixed u > 0,
u3
Dq (q/u) −→ 1 + 6u + 11u2 − 20u3 .
q4
The positive zero is 1/λ from Section 3. Neither the constant defined by λ3 + 6λ2 +
11λ = 20 nor the switch limit q(1 − p∗ ) → 1/λ is given in [6, 4].
Which designs were already listed. Algorithm 1 and the integer program (29)
of [6] test candidate placements. In [4] the Petersen graph ranks first near zero
among the nineteen connected cubic graphs of order ten. For each r = 1, . . . , 14
both the recorded A5 placement and the separation placement give the orbit of
our A for q ≥ 1. For example, their six marked edges encode 18732 in our edge
order. Its least image under the 120 automorphisms is 977. For r = 0 no marking is
needed. Thus the enumeration already supplies P at m = 15 and, on setting c = 1,
all our A designs for 16 ≤ m ≤ 29. These are specializations of marked cores. The
rows do not certify optimality at each such size.
m

n

r

recorded A

competing B

20

15

5

3361

724

22

17

7

986

1016

15q + 6

15q + 1

6

977

504

15q + 9

15q + 4

9

3957

3068

Neither Petersen placement column lists the corresponding B orbit. The tree tests
in [6, Lemmas 4.8 and 4.9] do not exclude P , which is edge transitive and has the
maximum of 2000 trees. Section 5.5 of [6] leaves redundancy six open. Neither [6]
nor [4] identifies these rows as failures of uniform optimality. Here the last two rows
switch for every q ≥ 1, whereas residues five and seven switch only at q = 1.
Their assumption c ≥ 1 excludes 6 ≤ m ≤ 14, including m = 11. If we extend
their Petersen placements ourselves by contracting all short edges at c = 0, we
recover the graphs A at m = 6 and 8 ≤ m ≤ 14, but miss A at 7 and B at 11. At 7
this contraction has two loops. At 11 the recorded placement has orbit minimum
8171, while B uses 12247. The orbit and contraction checks for commit b6143fb
are in checks/brand_compare.py and checks/brand_overlap.log. We claim the
full comparison over sizes and probabilities, including ties, without claiming priority
for the recorded placements or the choice of scale.
Theorem 2. For every connected multigraph of the specified size, some listed design
has at least as large a Cj for every j simultaneously. Unless the graph is a listed
design, at least one inequality is strict.
By (1) and (2) this implies Theorem 1. We show that A dominates every unbalanced
design even in the tree count. Only balanced designs need comparison with both
contenders.
5


Lluis Eriksson

Network reliability in corank six

5 Reduction to fourteen polynomials
Here is a direct weighted version of the reduction in [7, Section 5]. For a connected
multigraph D with a weight xe on each edge put
Fj (D, x) =

X

Y

|S|=j
D\S connected

e∈S

xe .

(3)

At unit weights this is Cj . If the weights are chain lengths, a successful deletion can
hit each chain at most once. The product counts the choices. Contracting a forest
of zero edges does not affect the test on the other edges. Thus (3) gives exactly the
deletion counts of a weak subdivision.
Bridges and pairs. Contracting a bridge preserves the counts, since it must
survive. To see that a bridge precludes optimality, contract all bridges, then restore
the edge budget by subdividing any surviving edge. There is one since the corank
is six. Every remaining edge lies on a cycle, possibly a loop. The formula (3) shows
that the counts cannot drop and C1 increases strictly.
In a bridgeless graph suppose deletion of e, f disconnects. No term of (3) contains
both. The terms involving exactly one agree after interchanging them. Indeed the
two edges join the two sides of the cut, and after deleting one we need connectivity
inside each side. Add the weight of e to f and contract e. This preserves (3), total
weight and corank. It creates no bridge, as every cut after contraction was a cut
before.
First use this operation at all vertices of degree two, which suppresses paths and
retains an actual subdivision description. A lone loop component of degree two is
excluded by connectivity and corank. The remaining graph has minimum degree at
least three. If another pair must be combined, its contraction produces a vertex of
degree at least four. Further such contractions preserve the presence of a vertex of
degree at least four, since the merged degree is the sum less two.
Consequence for equality. At termination every nontrivial edge boundary has
size at least three. We next expand the graph to a cubic graph by inserting zero
edges. If any pair was combined after path suppression, at least one zero will then
be needed, and a length at least two will remain. This forces imbalance. Hence in
every balanced outcome the original graph really is the indicated weak subdivision,
up to isomorphism.

6 Splitting a vertex and enumerating the cores
At a vertex v of degree at least four we can find two edge disjoint trails from v to
itself with no internal visit to v. Each loop at v is such a trail and uses two of the
ends at v. The edges from v into a component K of D − v form the edge boundary
of K, so there are kK ≥ 3 of them. Within K we can join all but at most one of
these ends in pairs by edge disjoint paths. For a proof, attach a leaf to represent
6


Lluis Eriksson

Network reliability in corank six

each end and take a spanning tree of K with these leaves. Work from the leaves
towards a root, joining pending paths in pairs and passing at most one up each
edge. This gives ⌊kK /2⌋ ≥ 1 trails inside K, and trails in different components or
loops are edge disjoint. Let ℓ be the number of loops at v and c the number of
components.
(a) ℓ ≥ 2. Two loops are two trails.
(b) ℓ = 1. The degree leaves at least two further ends, so c ≥ 1. The loop and
one trail in any component give two trails.
(c) ℓ = 0 and c = 1. All ends lie in one component, so kK ≥ 4 and ⌊kK /2⌋ ≥ 2.
(d) ℓ = 0 and c ≥ 2. One trail in each of two components.
The case ℓ = c = 0 is excluded by the degree, so these cases are exhaustive.
Detach one incidence from each of the two trails to a new vertex w, and join
w to v by a zero edge. Now v, w are linked by three edge disjoint paths. Cuts
separating them have size at least three, and other cuts are inherited. All degrees
remain at least three and the sum of the excesses over three drops by one. This
proves termination. The new edges contract back to the original vertices and form
a forest. Contraction of these edges preserves (3).
A cubic graph of corank six has ten vertices and fifteen edges. A loop would
leave a cut of size one. A parallel pair would give a cut of size at most two around
its endpoints. Thus we need only simple cubic graphs.
A reproducible census. Start with vertex zero discovered. Process discovered
vertices in order, introducing all new neighbors with consecutive labels. If vertex
i already has b neighbors, choose k new ones and 3 − b − k previously discovered
but unprocessed vertices other than i with free capacity. Try every feasible choice.
Reject an empty queue before all ten vertices have been found. Every connected
simple cubic graph can be labelled this way. Conversely, each completed list is
connected by discovery, and the degree of every vertex is final as soon as it has
been processed.
The search gives 639 edge lists. Repeating the discovery order from each root with
all orders of new neighbors gives the isomorphism classes and vertex automorphisms.
There are 19 classes. Testing all 511 nonempty subsets avoiding a fixed vertex for a
boundary of size below three leaves 14. Landgren and Steif already record this count
of fourteen in [7, Section 5.2, before Theorem 5.2], citing the census of Bussemaker
and colleagues. Section 10 gives our deletion counts. The first graph is P . We use
one representative of each orbit of edge subsets under these vertex permutations.
Indeed the images of one discovery order under an isomorphism are discovery orders.
Thus testing all such orders from a fixed list finds every isomorphic list in the search,
and the orders returning that list give every automorphism.

7


Lluis Eriksson

Network reliability in corank six

7 The first three deletion counts
On every core D, F1 = m and F2 = e2 (x), where ej denotes the elementary
symmetric polynomial of degree j. For integer lengths of fixed sum, F2 is maximized
precisely at balanced vectors. Moving one unit from a largest length a to a smallest
b gains a − b − 1 if a ≥ b + 2.
Lemma 3. At every size the design A maximizes F3 over nonnegative integer
lengths of that sum on all fourteen cores.
Proof. Every vertex star disconnects, so
F3 (D, x) ≤ LD (x) := e3 (x) −

XY

xe .

v e∋v

The ten
stars are distinct. They are the only cuts of size three on P , as is also seen
( )
15
from 3 − 445 = 10.
Make the same unit move with a ≥ b + 2, and write u = a − b − 1. The gain
in e3 is u times the sum of the other thirteen lengths. A shared endpoint of the
two edges, if any, uses exactly the contribution uz from its third edge of length z,
through the increase in that star product.
Pair the remaining endpoints of the short edge with those of the long edge. In
each pair let x, y denote the two other lengths at the short endpoint. The increase
of the two star products together is at most
xy − b2 ≤ 21 (a − b)(x + y + 2b) ≤ u(x + y + 2b).
Indeed xy −b2 = (x−b)y +b(y −b), and we average the bound with x, y interchanged.
The short endpoint edges so charged are distinct by simplicity, also distinct from
the shared third edge. For the 2b in each pair use two further lengths, each at least
b. At most eight of the thirteen lengths are needed in total. Hence LD does not
decrease. The sum of squares drops strictly.
At balance, a star meeting t long edges contributes q 3−t (q + 1)t with 00 = 1.
P
These four values have nondecreasing successive differences. Since v tv = 2r, their
sum is minimized by loads differing by at most one. The A masks of Section 2 have
these loads except at q = 0, 6 ≤ r ≤ 8. There only t = 3 costs anything, and each
of the three masks avoids it.

8 One tangent for many integer vectors
Fix j ∈ {4, 5, 6} and abbreviate Fj (D, x) to F (x). The sets in (3) are independent
sets of the cographic matroid. Indeed they are precisely the subsets of complements
of spanning trees. The size j ones are bases of its truncation to rank j. By the
basis polynomial theorem of Anari, Oveis Gharan and Vinzant [1, arXiv version,
Theorem 4.2], F is completely log concave, in particular log concave on the positive
orthant. Brändén and Huh [2, Theorems 3.10 and 2.30] also give this conclusion
8


Lluis Eriksson

Network reliability in corank six

via the Lorentzian property of matroid basis polynomials. Their Proposition 2.33
relates log concavity to concavity of F 1/j . We include the elementary implication
we need.
Lemma 4. Let x, y ≥ 0, f = F (y) > 0 and g = ∇F (y). If g · x ≤ U and
U j ≤ j j f j−1 T,

(4)

then F (x) ≤ T .
Proof. The homogeneous function F 1/j is concave. For positive vectors divide each
by its own value of F 1/j . A convex combination of the normalized vectors has
value at least one by log concavity. Choosing weights proportional to the original
values proves superadditivity, hence concavity by homogeneity. Continuity extends
this to the closed orthant. The supporting plane at y, using g · y = jf , gives
jf 1−1/j F (x)1/j ≤ g · x. One can also take limits from positive y in this inequality.
All entries of g are nonnegative, so raising to power j proves the lemma.
Where to place the tangent. Write H = {i : xi ≥ q+1}, h = |H|, L = E(D)\H,
and z = q1 + 1H . Every integer vector of sum 15q + r in this class is obtained by
adding units on H and taking units from L, starting at z. If v units are taken, v + d
are added, where d = r − h. For an unbalanced vector
max{−d, 1d=0 } ≤ v ≤ q|L|.

(5)

These quantities are local to the comparison. In particular v here counts units.
When H is empty there is no unbalanced vector, and h = 15 is impossible. The
usual tangent point will be z, even when it has the wrong sum. Changing just one
coordinate will handle all exceptions on P .

9 Bounding the linear form
Take y as in Lemma 4, keep the partition from z, and put G = maxi∈H gi . Sort the
partials on L in increasing order and make q copies of each. Denote the resulting
list by ℓ1 , . . . , ℓq|L| . For fixed v, put every added unit on a largest partial in H.
Removing units at the smallest partials then gives
g · x ≤ g · z + (v + d)G −

v
X

ℓk .

(6)

k=1

The successive increments of this bound are G − ℓk . Its maximum is therefore
obtained by taking
v = max{−d, 1d=0 , q |{i ∈ L : gi < G}|}.
If this exceeds capacity there is no such vector. Equations (4) and (6) require only
integer operations when y is integral.
9


Lluis Eriksson

Network reliability in corank six

A version for infinitely many sizes. Suppose G ≤ GH ≤ GL ≤ mini∈L gi . We
can then dispense with sorting and with the upper limit on removals. Use
condition U − g · z
d>0
d<0
d=0

dGH
dGL
GH − GL

(7)

Indeed every simultaneous addition and removal costs at least GL − GH , and when
d = 0 at least one such pair is required.
For polynomial partials in s = q − 1, take the maximum on H and minimum
on L separately for every coefficient to form GH , GL . Check that GL − GH has
nonnegative coefficients. This proves the ordering for every s ≥ 0 without locating
a change in the maximizing partial. Substitute (7) into (4) and test the coefficients
of the right side minus the left. The degree is at most j 2 , even though the number
of unbalanced vectors in a single class can grow without bound.

10 The finite computation
Index the cores by decreasing total number of successful deletion sets. The four
central columns are Fj (D, 1). The column N counts orbits of masks other than the
full mask. The last three columns are the largest starting values of q needed for a
single global tangent, across all residues, for the respective j. The first row uses (7)
instead.
D

N

3

4

5

6

Q4

Q5

Q6

P

395

445

1230

2172

2000

1

4511

445

1228

2148

1920

8

4

3

2

8575

445

1227

2136

1881

6

3

2

3

1883

445

1225

2113

1815

5

2

2

4

1883

445

1225

2112

1805

5

2

2

5

1071

444

1212

2052

1728

3

2

2

6

16639

444

1213

2061

1717

3

2

2

7

5727

444

1212

2049

1682

3

2

1

8

3099

443

1200

1998

1600

2

2

1

9

9599

443

1199

1990

1599

2

2

1

10

4807

443

1199

1988

1573

2

2

1

11

16511

442

1186

1929

1488

2

1

1

12

8639

442

1185

1919

1463

2

1

1

13

5727

442

1185

1917

1445

2

1

1

The data used in every comparison. For each D, j make one polynomial for
every mask H, including the full mask,
WH (t) = Fj (D, t1 + 1H ) =

X

tj−|S∩H| (t + 1)|S∩H| .

(8)

S

10


Lluis Eriksson

Network reliability in corank six

Reject deletion masks containing any edge boundary. For each remaining S of size
j, add tj−|I| to entry I for each I ⊆ S. Replace each entry by the sum of all entries
indexed by its subsets. This gives (8) by expansion. The subset sums are obtained
by processing each bit once, adding the entry without the bit to the one with it.
For speed
each polynomial is stored during this step in base 220 . No coefficient can
( )
exceed 15
2j < 220 .
j
The partial at z in coordinate i is exactly WH∪{i} (q) − WH\{i} (q) by multiaffinity.
Taking another such difference gives a mixed partial. Repeated partials in one index
vanish.

11 Balanced lengths and small orders
Here and below we report finite checks in the proof. The equations specify them
independently of the supplied implementation. Use all 89066 representatives counted
in Section 10. When needed as an integer, a mask is the sum of 2i over its members.
Choose the least mask in each orbit, using the edge order of Section 2 for P .
Balanced vectors with q ≥ 1. For each representative H put r = |H|. Set aside
the indicated A and B representatives on P for their stated ranges. For all others
subtract (8) from the corresponding A polynomial, for j = 3, 4, 5, 6. Translate
t = u + 1, except for masks 724, 1016 on P where the remaining range starts at
t = u + 2. Every resulting coefficient is nonnegative, with a strictly positive constant
term in at least one
of the four differences. Translation here and below means
P (b) i b−i
b
replacing t by i i u c for a shift of c. Equation (8) on the listed pairs gives
precisely the differences in Section 3. Distinct listed masks at the same size yield
distinct counts, so cannot represent isomorphic graphs.
Balanced vectors with q = 0. Here m = h. Keep a mask exactly if WH (0) > 0
at j = 6. This says some spanning tree contains the complement of H, which is
equivalent to that complement being a forest. There are 286822 such masks before
orbit reduction, over the fourteen cores, excluding the full mask. The comparison
rows in order 3, 4, 5, 6 are
m

3

4

5

6

m

3

4

5

6

6

20

15

6

1

11B

163

309

368

225

7

35

35

21

7

12

216

456

612

432

8

56

70

54

21

13

280

648

948

720

9

84

124

113

51

14

356

902

1448

1200

10

120

205

222

125

11A

163

310

370

224

Each retained vector at zero is weakly dominated by one row of the same size.
In case of equality, contract the zero forest and compare with the row graph by
trying vertex bijections preserving all edge multiplicities, loops included. All ties
are isomorphic to that row. The listed contractions are simple for m ≥ 10.
11


Lluis Eriksson

Network reliability in corank six

12 Unbalanced lengths
The target T in (4) is always the count for A at the same size and the same j. We
give the full set of tests for j = 4, 5, 6. All polynomial tests require every coefficient
of a specified difference to be nonnegative.
Less than fifteen edges. Take the retained supports of Section 11 with h <
r ≤ 14. All and only these classes need to be considered since every positive length
uses one unit. Test (4) with y = z = 1H , U = jf + (r − h)G. This succeeds 880717
times. For the remaining 6557 comparisons try y = z + ei in turn for i ∈ H, with ei
the coordinate vector. Recompute f, g, G at y. Now
U = jf − gi + (r − h)G.
This uses g · z = jf − gi , so it works even when xi = 1. At least one such test
succeeds in each remaining comparison.
Other cores for q ≥ 1. One positive tangent point w per core other than P and
per j suffices for the tail. To reproduce it start with all entries 105 . Repeat twelve
P
times, updating simultaneously with g = ∇F (w) and S = i gi ,
$

%

106 (15gi − S)
wi ← wi +
.
(j − 1)S
All entries stay positive. Only the final tangent needs to work. Recompute g and
set K = j j F (w)j−1 , M = (maxi gi )j . For each residue find the first Q ≥ 1 for which
KT (q) − M (15q + r)j

(9)

has nonnegative coefficients in q − Q. Section 10 gives the maxima of these cutoffs.
This verifies (4) since g · x is at most m maxi gi . For 1 ≤ q < Q, run through the
nonempty proper H up to automorphisms, with (5) feasible. Use y = z, maximize
(6) and test (4). All 2591223 tests pass.

13 The Petersen comparison for all positive quotients
For D = P the global tangent at 1 cannot distinguish integer rounding costs.
Instead run through the 394 nonempty proper representatives H, all fifteen residues
and the three values of j. Use s = q − 1, y = z and (7). The start of U is jf by
homogeneity. Check GL − GH and
j j f j−1 T − U j

(10)

coefficient by coefficient. Of 17730 comparisons, 17725 pass. The five others all
have j = 6. The pairs of mask and residue are
(30, 0),

(30, 1),

(30, 2),

(62, 2),

(3390, 7).

12


Lluis Eriksson

Network reliability in corank six

A half unit adjustment. All five masks omit edge zero. Take y = z − e0 /2, still
strictly positive. Put Di = ∂i F (z) and Di0 = ∂i ∂0 F (z). Work with doubled values
f ′ = 2F (z) − D0 ,

gi′ = 2Di − Di0 .

These equal 2F (y) and 2∂i F (y). In particular g ′ · z = jf ′ + D0 since D00 = 0. Form
GH , GL for g ′ as in Section 9. Use (7) with this new starting value to obtain U ′ .
The two tests now have the form
GL − GH ,

2j j (f ′ )j−1 T − (U ′ )j .

Both have nonnegative coefficients in s in all five cases. The leading factor
two accounts for the differing degrees in f and U . This completes the integer
comparisons.
For example, at q = 1, H encoded by 3390 and r = 7, we have T = 18095 and
d = −1. At z, f = 23805 and GL = 6348, giving U = 136482 with U 6 > 66 f 5 T .
At the adjusted point f ′ = 41262 and the doubled lower bound is 12305, so
U ′ = 6f ′ + 6348 − 12305 = 241615 and (U ′ )6 < 2 · 66 (f ′ )5 T .
Conclusion of the proofs. For an unbalanced vector the comparison with A is strict
at j = 2. We proved weak dominance by the same design for all other coordinates.
The reduction of Section 5 ensures that equality for a balanced outcome has the
stated graph interpretation. The balanced tests thus complete Theorem 2. Equation
(2) now proves Theorem 1. Since each winning design is simple when m ≥ 10,
restricting to simple graphs there changes nothing.

14 Sharp bounds independent of the residue
Theorem 5. For every connected multigraph of corank six and 2 ≤ j ≤ 6,
Cj (G) ≤ bj (m/15)j ,

(b2 , b3 , b4 , b5 , b6 ) = (105, 445, 1230, 2172, 2000).

(11)

All constants are sharp. Equality in any one of the last three bounds holds precisely
for equal subdivisions of P . The same bounds and the same rigidity in these three
degrees hold for (3) on the fourteen cores with real nonnegative weights of positive
sum m.
Proof. Normalize the sum to 15. In degrees two and three one can clear denominators
for rational weights, multiplying by a further factor of fifteen to make the new sum
divisible by fifteen. Section 7 then gives the assertion by homogeneity, since its
smoothing argument did not require a zero forest. Use continuity for real weights.
In degrees four to six, on cores other than P , the rational bounds 15j M/K from
(9) in Section 12 have respective upper bounds
122807/100,

215064/100,

193710/100.
13


Lluis Eriksson

Network reliability in corank six

These numbers come from rounding upwards to hundredths before taking the
maximum. All comparisons are strict against (11).
On P the partials at 1 are constant by symmetry, so the tangent there gives
the bound. Let Hj be the Hessian at this point, and J the matrix of ones. For
j = 4, 5, 6 respectively choose c = 73, 217, 300. The matrix cJ − Hj has diagonal c
and absolute row sums off the diagonal 42, 170, 280 respectively. Indeed a mixed
entry of Hj counts the successful deletions of size j containing both prescribed edges.
Thus Hj is negative definite on the subspace of sum zero. A second maximizer would
force the concave root to be constant along a segment starting at 1, contradicting
the second derivative there.
An original graph with bridges has reduced sum strictly less than m upon
contracting them. Without bridges the equality statement follows from the
reductions of Sections 5 and 6. Equal positive lengths attain all five bounds at
once.

15 How a loss of trees controls the lengths
There is an explicit stability estimate for the sixth count. For a Petersen core with
P
xi = 15 and xi ≥ 0, put z = x − 1. Then
(

∥z∥22
F6 (P, x)
≤ 1−
2000
300

)3

.

(12)

Thus every connected multigraph of corank six with more than (193710/100)(m/15)6
spanning trees must reduce to P , and (12) bounds the spread of its lengths after
scaling them to sum 15. Indeed, if there are b bridges, contracting them preserves
the tree count and leaves length sum m − b. On a core other than P the bound from
Section 14 would then be (193710/100)((m − b)/15)6 . This conclusion concerns the
reduced vector even when it contains zeros.
Proof. Take the reduced oriented incidence matrix of P and multiply on the left
by the inverse of its columns on a fixed spanning tree. With tree columns first the
result is [I B]. Its maximal minors are zero or of absolute value one, with the latter
exactly on trees, by cycle dependence and leaf expansion. For V = [−B T I] the
complementary maximal minors have the same absolute values, by expansion along
identity columns. Expanding the determinant by minors gives
F6 (P, x) = det(V diag(x)V T ).
Set W = (V V T )−1/2 V and Z = W diag(z)W T . The determinant ratio along 1 + tz
is det(I + tZ). Its linear term vanishes by stationarity, so tr Z = 0. Its second
derivative gives
tr Z 2 = −z T H6 z/2000.
For R = 300J − H6 − 200I, direct multiplication yields R2 = 240R + 1200J. Hence
240z T Rz = ∥Rz∥2 ≥ 0, giving tr Z 2 ≥ ∥z∥2 /10.
14


Lluis Eriksson

Network reliability in corank six

The six eigenvalues of I + Z are nonnegative and sum to six. The mean of their
fifteen pair products is 1 − tr Z 2 /30, since the sum of their squares is 6 + tr Z 2 . Their
pair products have geometric mean det(I + Z)1/3 . The arithmetic mean bound
proves (12).
□
Sharp local constant. As z → 0 in the subspace of sum zero the relative loss is
1 − F6 (P, 1 + z)/2000 = ∥z∥2 /20 + z T Rz/4000 + O(∥z∥3 ).
The lower coefficient 1/20 is sharp. The row sum of R is 300 and its trace is 1500.
On that subspace its eigenvalues are zero and 240, so only five are nonzero. Any
nonzero kernel direction attains the coefficient in the limit.

16 Checking the proof
The integer computation is part of the proof. The file exact.py builds the census and
(8). The file bounds.py checks the tangent inequalities, and verify.py assembles
the comparisons, including equality after contraction. The latter regenerates the
data before comparing with certificate.json. No graph catalogue, optimization
software, or numerical tolerance is required. The tests include an independent
connectivity traversal on every deletion mask of each core.
The accompanying Lean proofs use another representation for P . An integer
of 32768 bits records the truth values of a predicate on deletion sets. The union
over cuts that are entirely deleted gives the disconnected sets. Intersecting the
complement with cardinality conditions gives the histogram of |S ∩ H| in (8). The
kernel checks the switching data, the small design counts and the matrix identity for
R. The equivalence between disconnection and containing a full edge boundary of a
nonempty proper vertex set, used to build these truth tables, is a modelling fact at
the meta level. It is not a theorem proved in Lean, and neither is the identification
of the bit programs with (3) and (8). The general graph reductions, the concavity
reasoning, the exhaustive comparisons over all cores and the analytic conclusions
remain outside the formalization.
Table 1 distinguishes evaluations on fixed inputs, symbolic identities and signs
for the two families, and generic arithmetic implications. In particular, crossing
propagates a weak win to a strict win at larger rational odds. Existence and
uniqueness of the real root follow from Section 3.

15


Lluis Eriksson

Network reliability in corank six

Table 1. Scope of the 23 Lean theorems.
Lean theorem

Calculation or implication supported

Evaluations on fixed inputs
model_size

5968 accepted masks for (3) on P

baseline

row P in Section 10, b3 , . . . , b6 in (11)

six, nine

coefficients for (2) at residues 6, 9, respectively

one_time

both count vectors at m = 11, 20, 22 in Section 3

first_six, first_nine

both vectors at m = 21, 24, respectively

contractions

A rows at m = 6, . . . , 14 in Section 11

half_data

f, D0 , f ′ , g ′ for mask 3390 in Section 13

half_comparison

both sixth power tests for that example

hessian_square

225 entries of R2 = 240R + 1200J in Section 15

Symbolic family calculations for residues 6 and 9, respectively
tail_six, tail_nine

Horner evaluation giving (a, b, c, −d) in Section 3

six_signs, nine_signs

signs of these four entries for integers q ≥ 1

Generic arithmetic lemmas
crossing

strict comparison above a rational win in (2)

pair_gain

change a − b − 1 in the pair product, Section 7

star_loss

xy − b2 ≤ u(x + y + 2b), Section 7

two_square_gain

drop of at least two in a2 + b2 , Section 7

box_bound

three inequalities for ordered bounds in (7)

tangent_test

integer implication given the tangent and (4)

horner_compare

ordered coefficients give ordered values, Section 9

translated_bound

same at x − 1 ≥ 0 for translated lists, Section 11

The review archive includes the Python sources, Lean files, certificate, build
scripts and SHA256 checksums. The guide CERTIFICATE.md describes how to
reproduce the computations.

References
[1] N. Anari, S. Oveis Gharan and C. Vinzant. Log concave polynomials I. Entropy
and a deterministic approximation algorithm for counting bases of matroids. Duke
Mathematical Journal 170 (2021), 3459 to 3504. arXiv 1807.00929v2, Theorem 4.2.
[2] P. Brändén and J. Huh. Lorentzian polynomials. Annals of Mathematics 192 (2020),
821 to 891. arXiv 1902.03719v8.
[3] F. T. Boesch, X. Li and C. Suffel. On the existence of uniformly optimally reliable
networks. Networks 21 (1991), 181 to 194.
[4] R. Brand. Cubic graphs reliability database. github.com/RotemBrand/cubics_db,
commit b6143fb (2026).

16


Lluis Eriksson

Network reliability in corank six

[5] Y. Ath and M. Sobel. Some conjectured uniformly optimal reliable networks.
Probability in the Engineering and Informational Sciences 14 (2000), 375 to 383.
DOI 10.1017/S0269964800143074.
[6] R. Brand, R. Cohen, S. Haber and B. Barzel. On the most reliable graphs with fixed
redundancy. arXiv 2603.01256v1 (2026).
[7] L. F. Landgren and J. E. Steif. A new framework for identifying most reliable graphs
and a correction to the K3,3 theorem. arXiv 2407.20217v2 (2024).
[8] G. Wang. A proof of Boesch’s conjecture. Networks 24 (1994), 277 to 284.
[9] W. Myrvold, K. H. Cheung, L. B. Page and J. E. Perry. Uniformly most reliable
networks do not always exist. Networks 21 (1991), 417 to 419.
[10] G. Rela, F. Robledo and P. G. Romero. Petersen graph is uniformly most reliable.
Machine Learning, Optimization, and Big Data, Springer (2018), 426 to 435.
[11] P. Romero. Infinitely many counterexamples to conjectures by Boesch and Ath Sobel.
Networks 87 (2026), 247 to 256. DOI 10.1002/net.70022.
[12] P. Romero. There are finitely many uniformly most reliable graphs of corank 5. arXiv
2412.20684 (2024).
[13] P. Romero and M. D. Safe. Nonexistence of uniformly most reliable graphs
of least corank. Discrete Applied Mathematics 380 (2026), 407 to 419. DOI
10.1016/j.dam.2025.10.028.

17

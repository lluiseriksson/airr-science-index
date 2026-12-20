# The largest subset of a metric space that embeds into a tree

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-272DK29J2T8ZEVMP/](https://airr.science/papers/ARR-2026-272DK29J2T8ZEVMP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-272DK29J2T8ZEVMP/ARR-2026-272DK29J2T8ZEVMP-v1.pdf](https://airr.science/papers/ARR-2026-272DK29J2T8ZEVMP/ARR-2026-272DK29J2T8ZEVMP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-272DK29J2T8ZEVMP` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave103
- **AIRR-RATING-1.4 Screening:** 7.42/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026272dk29j2t8zevmp.v1](https://n2t.net/ark:/77985/a1arr2026272dk29j2t8zevmp.v1)

## How to Cite

> Lluis Eriksson (2026). The largest subset of a metric space that embeds into a tree. AIRR.SCIENCE, ARR-2026-272DK29J2T8ZEVMP (v1). https://airr.science/papers/ARR-2026-272DK29J2T8ZEVMP/

```bibtex
@article{arr_2026_272dk29j2t8zevmp,
  author  = {Lluis Eriksson},
  title   = {{The largest subset of a metric space that embeds into a tree}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-272DK29J2T8ZEVMP (v1)},
  url     = {https://airr.science/papers/ARR-2026-272DK29J2T8ZEVMP/},
}
```

## Abstract

Given a finite metric and a distortion budget, how many points can one retain in a single tree? For every fixed budget c 1 we prove a polynomial hardness gap for this maximization problem. For 1 c<2 every fixed approximation exponent below one is NP hard. For large c the optimal polynomial time approximation exponent has order 1/c unless P=NP. The hard instances have integer distances at most c +1. The proof intersects a graph product with a sparse graph that meets large rectangles but has small sets of bounded diameter. We construct the latter graph deterministically by counting short walks with one unexposed permutation entry. At distortion two we also give a randomized reduction with a matching square root exponent on metrics with distances in \1,2,3\.

## Full Text

AIRR.SCIENCE · ARR-2026-272DK29J2T8ZEVMP v1 [Mathematics] 19 Dec 2026

METRIC GEOMETRY

/

APPROXIMATION ALGORITHMS

The largest subset of a metric space
that embeds into a tree
Lluis Eriksson
Abstract. Given a finite metric and a distortion budget, how many points can one retain
in a single tree? For every fixed budget c ≥ 1 we prove a polynomial hardness gap for
this maximization problem. For 1 ≤ c < 2 every fixed approximation exponent below
one is NP hard. For large c the optimal polynomial time approximation exponent has
order 1/c unless P = NP. The hard instances have integer distances at most ⌊c⌋ + 1.
The proof intersects a graph product with a sparse graph that meets large rectangles
but has small sets of bounded diameter. We construct the latter graph deterministically
by counting short walks with one unexposed permutation entry. At distortion two we
also give a randomized reduction with a matching square root exponent on metrics
with distances in {1, 2, 3}.

1 The approximation question
Kristin Sheridan asks in AIM Problem 14.1 [1] how well one can approximate the
maximum cardinality of a subset admitting a tree embedding at prescribed distortion.
Write OPTc (X ) for this number on an N point metric space X = ( X, d). We allow
weighted trees, arbitrary extra vertices and a global rescaling. Thus the induced
distances on the selected set must satisfy d ≤ d T ≤ cd. An approximation of factor
F returns a feasible set of size at least OPTc /F. The same lower bounds hold for a
numerical lower estimate in [OPTc /F, OPTc ].
Theorem 1. Fix an integer k ≥ 1. Put b1 = 1, b2 = 1/3 and bk = 1/k for k ≥ 3. For every

fixed 0 < ε < bk /2, the following promise problem is NP hard under deterministic polynomial
time reductions on metrics with positive distances in {1, . . . , k + 1}.
• In the yes case at least N 1−ε points embed into an equilateral star at distortion (k + 1)/2.
• In the no case every subset embedding into a tree at any distortion strictly below k + 1
has size at most N 1−bk +ε .
Taking k = ⌊c⌋ proves NP hardness of factor N bk −δ for every fixed 0 < δ < bk , by
taking 2ε < δ. The theorem also permits extra distortion on the output up to the strict
endpoint. At k + 1 a single equilateral star works for the entire instance.

1


Lluis Eriksson

Tree embeddings and the size of the retained set

2 Context and quantitative consequences
All hardness statements here are reductions. Their implications for the nonexistence
of algorithms have the usual complexity qualifications. For example, a two sided
estimate within a factor F of the optimum could be divided by F to obtain a lower
estimate of factor F2 . Alternatively the promise in Theorem 1 directly excludes two
sided exponents below bk /2 unless P = NP.
Output distortion

Input distances

[1, 2)
[2, 3)
[3, 4)
[k, k + 1), k ≥ 4

1, 2
1, 2, 3
1, . . . , 4
1, . . . , k + 1

Hard exponent
1/3

1
(1/2)∗
1/3
1/k

Algorithm on this class
1
1/2
1/2
1/(⌊k/2⌋ + 1)

An exponent a means factor N a . Hardness applies below the stated exponent. The star marks a
randomized reduction with perfect completeness. The last column follows from Proposition 7.

Three different objectives. The metric Ramsey problem concerns guarantees uniform

over all metrics of a given size. Bartal, Linial, Mendel and Naor [2] established
the transition at two for Euclidean distortion. Their large subsets admit ultrametric
embeddings. Mendel and Naor [3] and Naor and Tao [4] obtained guarantees with
exponent 1 − O(1/c). Lower bounds against Hilbert targets do not by themselves
exclude embeddings into arbitrary weighted trees. More importantly, a single difficult
metric does not give a computational gap.
In outlier embeddings one often approximates the number of deleted points.
Chawla, Filtser, Sheridan and Trachtenberg [5], in their discussion of metric Ramsey
theory, explicitly distinguish the two objectives. A multiplicative estimate for
N − OPTc can be uninformative when OPTc = o ( N ). Here the target is one
deterministic tree on the retained set. We make no claim for distributions over trees
with distortion controlled in expectation.
For distortion below two one can encode a graph by
distances one and two. The admissible induced subgraphs then form a hereditary
class. Even the cycle of length four fails for c < 2, by the four point condition applied
to the sums across the two diagonals and across opposite sides. Thus the general
hardness theory of Feige and Kogan [6] is relevant already in the first row. We give one
direct deterministic argument, allowing different budgets on the two sides. Once c ≥ 2
every such two distance instance is feasible in its entirety. In the new construction
distances between retained vertices may use intermediate vertices that were discarded.
We control these shortcuts in the full ambient graph.
Where the difficulty starts.

2


Lluis Eriksson

Tree embeddings and the size of the retained set

3 From trees to independent sets
Let G be a simple graph on n letters, t a positive integer, X = [n]t and N = nt . Call
two words conflicting if some coordinate contains adjacent letters. This is the usual
OR power, as in the amplification arguments of [7]. Let F be any simple graph on X.
Keep an edge of F precisely when its ends conflict, obtaining a graph J. Define
d( x, y) = min{d J ( x, y), k + 1},
with infinite graph distance between components. This is a metric since truncation at a
common positive level preserves the triangle inequality.
We require two properties of F. It must have an edge between every two disjoint
sets of size at least R. Also every set of pairwise graph distances at most k in F must
have size at most W. Write wk ( F ) for the largest such size. These distances always
use the full graph. The first property survives in J between sets with every cross pair
conflicting. The second survives everywhere because deleting edges can only increase
distances.
Lemma 2. Suppose S admits d ≤ d T ≤ cd with c < k + 1. Let A, B ⊆ S be disjoint, with

| A|, | B| ≥ H = 4R + 2W. There are A′ ⊆ A and B′ ⊆ B of size at least R with no edge of J
between them.

Proof. Subdivide the finite spanning tree at marked points and choose a centroid z
for the unit masses on A. Each branch of T \ {z} contains at most | A|/2 points of A.
Indeed, walk toward any branch exceeding half the mass. The return branch has less
than half, so this process terminates in the finite tree.
Discard the closed tree ball of radius c/2 around z. Its points in S have mutual d
distances at most c, hence at most k by integrality. They have F distances at most k
and so number at most W. Any two remaining points in different branches have tree
distance strictly greater than c and cannot form an edge of J.
In any order, collect branches until at least R remaining points of A have been
collected. This takes at most R + | A|/2 points of A. The other branches still contain at
least | A|/2 − W − R ≥ R. At least one group contains R points of B since | B| − W ≥ 2R.
Take those points and the A points from the opposite group.
First group

A′

Second group

z
c/2

B′

The closed ball and the strict inequality on the budget are both important. At an
integral budget an edge may have tree length exactly c. Keeping the boundary of the
ball would allow such an edge to join two branches.

3


Lluis Eriksson

Tree embeddings and the size of the retained set

Proposition 3 (Projection bound). With the two properties of F above, an equilateral star at

distortion (k + 1)/2 retains at least α( G )t points. Every tree at distortion c < k + 1 retains
at most
α( G )t + tn(4R + 2W ).
(1)
Here α( G ) is the independence number.
Proof. Use all words in a largest independent alphabet. No two are adjacent in J, so
their distances are between 2 and k + 1. Give all arms length (k + 1)/2.
For the other direction, in coordinate i call letter a heavy if at least H retained words
have xi = a. If two adjacent letters were heavy, apply Lemma 2 to their disjoint classes.
All pairs across the two classes conflict, so the resulting empty rectangle contradicts the
property of F. Each heavy alphabet is therefore independent. At most α( G )t words use
only heavy letters. Charging all the rest to a light occurrence costs at most tn( H − 1),
even counting repetitions.
The reduction. We use the gap in the proof of Zuckerman’s Theorem 1.1 [7], just after

Lemma 6.4. With a fixed arbitrarily small ρ > 0, the clique thresholds there are 2u
and 2ρu on graphs of size at most 2(1+ρ)u . Complementing gives the NP hard promise
α( G ) ≥ n1−ρ versus α( G ) ≤ nρ . Rounding can be absorbed by first decreasing ρ.
The following construction suffices for Theorem 1. For any fixed small rational
η > 0 we will construct F in time polynomial in N with
R, W ≤ N 1−bk +η .

(2)

Choose ρ < ε/2 and fixed t, η with 1/t + η < ε/2. In the yes case Proposition 3 gives
N 1−ρ points. In the no case its upper bound is at most
N ρ + 6tN 1−bk +η +1/t ≤ N 1−bk +ε
for sufficiently large N. The entire distance matrix is computable in polynomial time
since k, t, η are fixed. Finitely many small sizes can be decided directly and mapped to
fixed instances of the appropriate type. Existence of large no instances follows also by
taking G complete in (1). This proves the claimed reduction given (2).
Allowing extra distortion. For any fixed rational input budget d0 ≥ 1, even allowing

the output tree any distortion strictly below 2d0 leaves a power gap. Use k = ⌈2d0 ⌉ − 1
and replace the cap k + 1 by 2d0 . All nonedges still have distance at least two, so the
star costs at most d0 . Distances below the new cap are integers at most k, which is all
Lemma 2 uses. The same exponent bk therefore applies on rational metrics.
Beyond the algorithmic question. Taking G complete leaves J = F. In that case the

separator alone applied to two arbitrary disjoint sets of size H gives |S| < 2H. Thus
the same construction supplies explicit metric Ramsey obstructions for arbitrary tree
targets, without any complexity assumption.

4


Lluis Eriksson

Tree embeddings and the size of the retained set

4 Constructing the auxiliary graph
4.1 The first two ranges
For k = 1 use the explicit bipartite Ramsey matrix of Barak, Rao, Shaltiel and Wigderson
o (1)
[8, Theorem 1.3]. On side length 2s it has no constant square of side 2s . Use
s = ⌈log2 N ⌉, restrict to N indices, and let h = N o(1) be a forbidden side length. For
i < j join i, j if entry (i, j) is one. Two disjoint sets of size 2h contain h points each with
one group entirely preceding the other. Indeed, compare their lower medians. Thus
the rectangle property holds with R = 2h. A clique of size 2h would give a constant
square by splitting in order, so W = 2h works as well.
For k ≥ 2 we first construct sets of labels on the vertices. Let 0 < a < 1 be fixed and
rational. Choose 0 < η < 1 − a, and use
R = ⌈ N a+3η/4 ⌉,

M = 2⌊(a+η/2)⌊log2 N ⌋⌋ .

The precise rounding of M only affects constants.
Lemma 4. In deterministic polynomial time one can assign to each vertex at most D =

(log N )O(1) distinct labels from [ M] so that every R vertices collect more than M/2 labels.
Each bucket Bi of vertices carrying label i has size at most L = ⌈8ND/M⌉.
Proof. Use the seeded extractor of Guruswami, Umans and Vadhan [9, Theorem 1.5]
with input length s = ⌈log2 N ⌉, entropy h = ⌊log2 R⌋ and error 1/8. For any fixed
λ > 0 its seed length is O(log s) and it outputs at least (1 − λ)h bits. Choose λ small
enough that (1 − λ)( a + 3η/4) > a + η/2. Truncate the output to log2 M bits. Give
each vertex, encoded by a distinct input, all its outputs under the D possible seeds.
The uniform source on any R vertices has min entropy at least h. Its output with
independent uniform seed is within total variation 1/8 of uniform, so its support
has size at least 7M/8. Delete labels with buckets larger than L. There are at most
ND/L ≤ M/8 such labels, leaving more than half.
All fixed rational powers used for integer thresholds can be rounded by integer
comparisons. The construction only requires large N. The deletion step needs no
information about the sets of R vertices. It is performed once on the entire table of
outputs. We allow empty buckets among the M labels, and any repeated outputs on a
single input count only once.

5


Lluis Eriksson

Tree embeddings and the size of the retained set

4.2 Pairing the buckets
For a permutation π of [ M], join distinct vertices whenever one is in Bi and the other in
Bπ (i) for some i. Denote the simple undirected graph by Fπ . Every permutation works
for the rectangle property since two label sets larger than half intersect after permuting
one of them. In particular this part never needs a random choice.
A step can be recorded by the left label i, the orientation and the next vertex. We
call i the index of the step, even in reverse. There are at most
∆ = 2DL = N 1−a−η/2+o(1)
recorded steps out of any vertex, counting all representations. At k = 2 take a = 2/3
and use the identity permutation. A ball of radius two has at most 1 + ∆ + ∆2 points.
This proves (2) for b2 = 1/3.
For k ≥ 3 put a = 1 − 1/k. The direct ball bound would cost nearly N. Instead we
control sets with all mutual distances at most k by counting configurations of walks. In
a recorded walk of length k mark the second step. It has at least one step on either side.

(i, π (i ))

1 step

x

u

k − 2 steps

v

y

Walk exposure. Expose the walk from x and from y before testing the marked step.
An unexposed match can close the gap in either orientation. The walks for different
terminal pairs may share exterior matches.

Lemma 5 (One marked step). Given s fixed entries of a permutation with uniform remaining

completion, fix two endpoints. The expected number of recorded walks of length k joining them
whose marked index is outside the fixed domain and occurs only once in the walk is at most
2D2 ∆k−1
M−s−k+1

(3)

whenever the denominator is positive.
Proof. For each of the k − 1 exterior steps choose an orientation, a slot among at most
D labels at the present vertex, and a slot among at most L vertices of the opposite
bucket. Order both lists in advance. Invalid slots or loops contribute zero. For each
such instruction sequence expose the needed images or inverse images, starting at the
two ends. After each history the remaining bijection is uniform. At most s + k − 1
entries are now known. At the two open ends there are at most 2D2 candidate oriented
pairs of labels. A previously exposed index is forbidden and a used image cannot
belong to a fresh index. Each remaining candidate has conditional probability at most
1/( M − s − k + 1). Sum over the instructions. Each recorded walk is counted with its
own choices, with orientations reversed on the suffix.

6


Lluis Eriksson

Tree embeddings and the size of the retained set

4.3 Excluding large sets of small diameter
Lemma 6. Fix k ≥ 3, a = 1 − 1/k and 0 < η < 1/k. For all sufficiently large N a

permutation with wk ( Fπ ) < R can be found deterministically in polynomial time.
Proof. Choose an integer r depending only on k, η and put p = (2r ). A configuration
consists of an ordered list of r distinct terminals and one recorded walk of length k for
every terminal pair, oriented from the earlier terminal to the later one. Process pairs
in lexicographic order. Require that the second index in each walk occurs only once
within that walk and does not occur anywhere in earlier walks. The rest of the indices
may repeat.
First moment.

satisfies

For a uniform permutation the number Z of these configurations
!p
2 ∆ k −1
2D
.
(4)
EZ ≤ N r
M − kp

Indeed, fix the terminals. A specified history of recorded walks with specified matches
imposes only equations π (i ) = j. Inconsistent histories contribute zero. For any
consistent history the remaining permutation is uniform and at most k ( p − 1) entries
have been fixed before the last walk. Apply Lemma 5 to bound the expected number
of next walks. Summing this bound times the probability of each history proves the
product bound by induction. This sum counts histories with multiplicity. It never
conditions on a search having failed to find other walks.
Since (k − 1)(1 − a) = a, the parenthesis in (4) is at most N −kη/3 for large N. Choose
r so that kη p/3 > r. Thus EZ < 1.
Finding a permutation. Assign images in order, at each step taking an unused value

minimizing the conditional expectation. Their average is the preceding expectation.
For clarity, enumerate the ordered terminals, all internal vertices, and an ordered
label pair plus an orientation for every step. Check bucket membership, distinct
consecutive vertices and the index conditions. If a record is compatible with the current
s assignments and specifies h additional distinct consistent entries, its conditional
probability is
( M − s − h)!
.
( M − s)!
Each concrete recorded configuration has a unique such specification once the
permutation is fixed. The enumeration has polynomial size for fixed k, r, since there
are only kp steps. The common denominator ( M − s)! has polynomial bit length. This
yields a permutation with the integer count Z = 0.

7


Lluis Eriksson

Tree embeddings and the size of the retained set

Why a large set forces a configuration. Suppose U is a set of R vertices with mutual

distances at most k in this graph. For every ordered pair of distinct vertices in U, fix a
shortest path with a recording, before choosing any terminals. We show that a uniform
ordered sample of r different terminals from U gives a configuration with positive
probability.
First, augment Fπ temporarily by making every bucket a clique. The resulting
degree is at most ∆ + DL. A recorded path using a match i twice can be shortened in
this augmented graph. The vertex just before the first use and the vertex just after the
second use are both in Bi ∪ Bπ (i) , a clique there. The intervening segment of length at
least two can therefore be replaced by at most one step. Consequently, from any first
endpoint, at most
k −1

∑ (∆ + DL) j = Ok (∆k−1 )

j =0

second endpoints have a chosen path shorter than k or with a repeated index. This
is o ( R) because ∆k−1 = N a−(k−1)η/2+o(1) . A union bound over the p pairs disposes of
both defects.
Next fix two different terminal pairs, with the first processed earlier. Condition only
on the two terminals in that earlier pair. Their chosen path is fixed, with at most k
indices. At least one position in the later pair is outside the earlier pair. Its terminal is
uniform on the other R − 2 vertices, even when the pairs share an endpoint. If the later
path has length k and uses an earlier index i at its second step, that terminal lies within
distance k − 2 in Fπ of Bi ∪ Bπ (i) . Indeed the two exterior lengths are 1 and k − 2, both
at most k − 2. For all earlier indices together the number of possibilities is at most
k −2

2kL ∑ ∆ j = Ok (∆k−1 ) = o ( R).
j =0

This estimate is unconditional on the success of the other tests. Sum the failure
probabilities over fewer than p2 choices of pairs. With probability tending to one none
of the defects occurs. This gives Z ≥ 1, a contradiction.
Lemma 6 gives (2) and completes Theorem 1. The interior position is essential to this
proof. For two steps a shared terminal can itself carry the matching label. The opposite
terminal can then range over a set as large as a union of L neighborhoods, costing
order L∆ in place of L.
A check on the repeated index issue. If Bi and Bπ (i) are disjoint, two different vertices

of Bi can be joined by a walk of length two through any point of Bπ (i) . Its second step is
the reverse use of the first match. Counting two independent permutation constraints
on this walk would underestimate its probability. The temporary clique in the proof
reduces this segment to one step regardless of the choice of intermediate vertex.

8


Lluis Eriksson

Tree embeddings and the size of the retained set

5 Distortion two and a sharp exponent on three distances
Proposition 7. For integer distances from 1 to k + 1, a deterministic polynomial time algorithm

retains at least N 1−1/m points in an ultrametric at distortion k, where m = ⌊k/2⌋ + 1.

Proof. In the remaining set choose any point x. Form closed balls Bj around x within
this set in the original metric. For some 0 ≤ j < m, | Bj+1 | ≤ N 1/m | Bj |, by multiplying
the successive ratios. Keep Bj as one cluster and remove Bj+1 from consideration.
Continue until exhaustion. The kept clusters have diameter at most 2(m − 1) ≤ k
and cross distances at least two, by the triangle inequality and integrality. Set distinct
distances to k within a cluster and k + 1 across clusters. This ultrametric has distortion
at most k, and summing the removal bounds proves the size claim. When k = 1 the
same comparison across clusters gives distortion one.
Theorem 8. For k = 2 the promise of Theorem 1 holds with b2 = 1/2 under a randomized

polynomial time reduction. Yes instances always succeed and no instances succeed with
probability tending to one.
Proof. It suffices by Proposition 3 to achieve R, W ≤ N 1/2+η with high probability,
for any fixed small rational η > 0. Use independent edges with dyadic probability
q between N −1/2−η/2 /2 and N −1/2−η/2 . For R = ⌊ N 1/2+η ⌋, the probability of any
empty rectangle between disjoint sets of size R is at most N 2R exp(−qR2 ) = o (1).
Write A for the adjacency matrix and C = A − EA. With probability tending to one,
∥C ∥ ≤ N 1/4 . Indeed for fixed positive integer l, expand E tr C2l over closed walks.
Only walks using each edge at least twice contribute. There are finitely many patterns
depending on l. A pattern using j ≤ l edges uses at most j + 1 vertices by connectivity.
Its contribution in absolute value is at most N j+1 q j , by independence, centering and the
bound q on every absolute moment of order at least two of a centered entry. Thus the
expected trace is Ol ( N ( Nq)l ). Markov’s inequality at N l/2 gives the claim for l > 2/η,
since C is symmetric and ∥C ∥2l ≤ tr C2l .
For a set of size s at mutual distances at most two with indicator v,
√
√
√
s(s − 1) ≤ v⊤ ( A + A2 )v ≤ s ∥ Av∥ + ∥ Av∥2 ,
∥ Av∥ ≤ N 1/4 s + q Ns.
The first inequality counts at least one walk of length one or two for each ordered pair
of distinct points. For the norm bound use EA = q(11⊤ − I ) and bound each entry of
(EA)v by qs. If s ≥ N 1/2+η then ∥ Av∥/s ≤ 2N −η/2 , a contradiction for large N. This
completes the proof, since yes instances use only the independent alphabet and hence
work for every graph drawn.

9


Lluis Eriksson

Tree embeddings and the size of the retained set

For 2 ≤ c < 3 and distances in {1, 2, 3} the infimum of achievable
approximation exponents is 1/2 unless NP ⊆ coRP. Indeed a deterministic
improvement would give an algorithm accepting every yes instance and rejecting
no instances with high probability by Theorem 8. For randomized approximation
with bounded error the corresponding exception is NP ⊆ BPP. There is also an
unconditional extremal conclusion. Among all these metrics the minimum of OPTc
is N 1/2+o(1) . For the upper bound use a successful random graph directly as J = F,
and apply Lemma 2 to any two disjoint groups of size H in a candidate set. The lower
bound is Proposition 7. We have not matched the exponent 1/2 by a deterministic
hardness reduction.

What is sharp.

6 Approximation on unrestricted metrics
For fixed c, let γ(c) be the infimum of a ≥ 0 for which a deterministic polynomial time
algorithm on rational metrics returns a feasible set of size at least OPTc /N a . One may
use rational budgets strictly below c to give upper bounds. We include the algorithmic
details of the fragmentation method of Naor and Tao [4, Theorems 1.4 and 1.5] to
specify the bit model.
Proposition 9. For fixed rationals C > 2 and 0 < u < 1, one can construct in deterministic

polynomial time an ultrametric subset of distortion C and size at least N 1−σ , where
σ=

log(1 + 2/(Cu))
.
log(1/u)

Proof. Assume N ≥ 2 and put r0 = diam( X )/2. For j ≥ 1 let r j = r0 u j−1+V with
a common V uniform on [0, 1), and R j = r j + 2r j−1 /C. At each level take a new
independent uniform permutation of X. For each x record the first point in its closed
R j ball. Keep x if at every level the recorded center lies in its r j ball. Stop once even the
largest possible next outer radius is below the minimum positive distance. All further
tests then succeed.
For two surviving distinct points assign distance 2r j−1 at the first level j with
different centers, including one extra singleton level if needed. This is an ultrametric
by nesting the equivalence classes of equal prefixes. Previous agreement gives d( x, y) ≤
2r j−1 , also true at level one. The earlier of the two differing centers lies outside the
other point’s outer ball, so d( x, y) > R j − r j = 2r j−1 /C.

10


Lluis Eriksson

Tree embeddings and the size of the retained set

Size. For fixed radii the survival probability of x equals

Px = ∏
j

| B( x, r j )|
.
| B( x, R j )|

Write log | B( x, s)| as a sum of jumps at the positive distances from x. These jumps
are nonnegative and total log N. Each jump at z enters − log Px once for each j with
r j < z ≤ R j . As R j ≤ (1 + 2/(Cu))r j , its expected multiplicity is at most σ. In fact
j − 1 + V places one uniform point in each successive unit interval on the positive half
line. The relevant interval in this variable has length at most σ. Jensen’s inequality
gives EPx ≥ N −σ . Summing proves the required expected size.
Exact choices. Use r1 as the parameter in (ur0 , r0 ]. Every inner and outer radius is

affine in r1 , with rational coefficients. The number of levels is bounded by a constant
times one plus the logarithm of the aspect ratio. List all breakpoints where a radius
meets a distance. Evaluate ∑ x Px at a rational midpoint in each open interval and
choose the largest value. The omitted finitely many parameter values have zero
probability. The maximum is therefore at least the expectation.
Now fix the permutations one entry at a time. For each point and level, a prefix
that has already hit the outer ball fixes success or failure. Otherwise the probability
remains the ratio of ball sizes. Independence between levels still gives the product. The
average conditional sum over all possible next entries equals the current sum. Choose
a maximizing entry and continue. All ball tests and all sums of products use rational
numbers of polynomial bit length, since there are polynomially many points and levels.
Finally, any finite ultrametric is a weighted tree metric by taking its nested clusters at
heights half their diameters and edge lengths equal to height differences.
Corollary 10. Unless P = NP, we have γ(c) = 1 for 1 ≤ c < 2 and

1 ≤ lim inf cγ(c) ≤ lim sup cγ(c) ≤ 2e.
c→∞

c→∞

Proof. A singleton always gives exponent one. The lower bounds are Theorem 1. For
c > 2, take the infimum in Proposition 9 over rationals C approaching c from below
and u approaching 1/e. The result is at most log(1 + 2e/c).
The leading constant for large budgets and the optimal exponent at two on unrestricted
metrics remain open in this analysis.

11


Lluis Eriksson

Tree embeddings and the size of the retained set

7 Verification and scope
The arguments above do not depend on finite experimentation. The accompanying
files test the two counting arguments and the deterministic choices of radii and
permutations. They also isolate the finite part of Proposition 3 in the Lean kernel.
Conditional walk counts. Number six vertices and six labels cyclically from zero. Give

vertex x labels x, x + 1 modulo six. Count length three walks from 0 to 3 recorded as
in Lemma 5, with a middle index outside the fixed domain and different from both
exterior indices. The two exterior indices may agree. For each partial permutation,
the program compares full enumeration with exposing just the two exterior steps and
summing the conditional contributions of the middle match.
Fixed entries

Histories

Minimum

Maximum

Mean

0
1
2

1
36
450

28
284/15
28/3

28
451/15
106/3

28
70/3
56/3

The mean in row s is 28(6 − s)/6 since the middle index must avoid a uniformly
chosen domain. With nine singleton buckets the program also checks ordered triples
at mutual distance three by cycle type. Only the 8! full cycles contribute, each with
18 ordered triples. These counts concern shortest paths in this example. Equation (4)
counts a larger class of walks.
Other exact checks. For each of the 1024 labelled graphs on five vertices the program

checks the capped distances and the construction of Proposition 7 at k = 1, 2, 3. For
the eight graphs on three letters it checks the projection count on all 512 subsets of the
square of the alphabet. For the cycle of length eleven at C = 5 and u = 1/3, the four
open intervals for the first radius give a maximum expected count of 33/5. The largest
deterministic choice among the trials retains eight points.
In TreeGap.lean, TreeGap.projection proves (1) given a
loopless letter relation, a bound on independent alphabets, the rectangle property Hit
and the branch data Branches. It proves the branch grouping and the entire word
count for variable parameters. The theorem TreeGap.completeness constructs the
power of an independent list and proves its size, absence of duplicates and absence of
retained edges. The metric interpretation, centroid data, extractors, walk estimates,
reductions and algorithms are paper proofs.
Formal statement.

12


Lluis Eriksson

Tree embeddings and the size of the retained set

From the root of the companion archive run bash check.sh.
The script checks the integer and rational computations in exact.py against
certificate.json, runs the tests and rebuilds the proof module in Lean 4.36.0
using only Init. It checks every theorem with Audit.lean and replays the proofs in a
fresh kernel. Join the two lines in each row below to recover the full SHA256 digest.
Reproduction.

File

SHA256

TreeGap.lean

7f11a85ddfe7d3f6543acb02204c6cce
6218197f01acde8a736893fe43aaa939
2403fbbe21ddfdbd96b13128e614764c
0342bd4adc7f3c9a77b9249510aea81c
e65138679bb4f3e080205a23221af170
9cfb6ae6ec33a040ff4d618789d4c393

exact.py
certificate.json

References
[1] K. Sheridan. Partial embeddings into trees, Problem 14.1, Metric embeddings, American
Institute of Mathematics, workshop of July 2025.
[2] Y. Bartal, N. Linial, M. Mendel and A. Naor. On metric Ramsey type phenomena. Annals
of Mathematics 162 (2005), 643 to 709.
[3] M. Mendel and A. Naor. Ramsey partitions and proximity data structures. FOCS (2006),
109 to 118.
[4] A. Naor and T. Tao. Scale oblivious metric fragmentation and the nonlinear Dvoretzky
theorem. Israel Journal of Mathematics 192 (2012), 489 to 504. Theorem numbers refer to
the preprint.
[5] S. Chawla, A. Filtser, K. Sheridan and Y. Trachtenberg. Bi Lipschitz extensions and outlier
embeddings into trees. APPROX/RANDOM (2026), article 17.
[6] U. Feige and S. Kogan. The hardness of approximating hereditary properties. Manuscript,
8 April 2005.
[7] D. Zuckerman. Linear degree extractors and the inapproximability of Max Clique and
Chromatic Number. Theory of Computing 3 (2007), 103 to 128.
[8] B. Barak, A. Rao, R. Shaltiel and A. Wigderson. Two source dispersers for no(1) entropy,
and Ramsey graphs beating the Frankl Wilson construction. Annals of Mathematics 176
(2012), 1483 to 1543.
[9] V. Guruswami, C. Umans and S. Vadhan. Unbalanced expanders and randomness
extractors from Parvaresh Vardy codes. Journal of the ACM 56 (2009), article 20.

13

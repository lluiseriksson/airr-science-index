# Sharp Simultaneous Locking of Three Cuts in Holographic Graph Models

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4DTDZHMZQ29BXTVP/](https://airr.science/papers/ARR-2026-4DTDZHMZQ29BXTVP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4DTDZHMZQ29BXTVP/ARR-2026-4DTDZHMZQ29BXTVP-v1.pdf](https://airr.science/papers/ARR-2026-4DTDZHMZQ29BXTVP/ARR-2026-4DTDZHMZQ29BXTVP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4DTDZHMZQ29BXTVP` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Formal verification
- **Keywords:** F1B, Mathematical Physics, Lean 4, exact arithmetic
- **AIRR-RATING-1.4 Screening:** 6.27/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264dtdzhmzq29bxtvp.v1](https://n2t.net/ark:/77985/a1arr20264dtdzhmzq29bxtvp.v1)

## How to Cite

> Lluis Eriksson (2026). Sharp Simultaneous Locking of Three Cuts in Holographic Graph Models. AIRR.SCIENCE, ARR-2026-4DTDZHMZQ29BXTVP (v1). https://airr.science/papers/ARR-2026-4DTDZHMZQ29BXTVP/

```bibtex
@article{arr_2026_4dtdzhmzq29bxtvp,
  author  = {Lluis Eriksson},
  title   = {{Sharp Simultaneous Locking of Three Cuts in Holographic Graph Models}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4DTDZHMZQ29BXTVP (v1)},
  url     = {https://airr.science/papers/ARR-2026-4DTDZHMZQ29BXTVP/},
}
```

## Abstract

A single packing of bit threads need not saturate three crossing Ryu--Takayanagi cuts. We determine the sharp fractions it can guarantee. When the six occupied boundary sectors form a cube with two antipodes deleted and at least two bulk vertices are allowed, the common fraction is 7/9. Requiring one prescribed cut to be exact leaves 2/3 on each of the others. Requiring two to be exact leaves precisely 1/(2 m/2 +1) in the worst case with at most m bulk vertices. The proof uses a piecewise linear extension for all nonnegative cut prices and a switching argument that counts odd crossings. Planar chains of perfect qutrit tensors attain the bounds. We determine their full flux tradeoff, prove uniqueness on its exposed face, and compute optimal erasure recovery for every output set. In particular, three regions can all reconstruct the logical algebra exactly while a multiflow locking two of their cuts captures a vanishing fraction of the third.

## Full Text

AIRR.SCIENCE · ARR-2026-4DTDZHMZQ29BXTVP v1 [Mathematics] 16 Dec 2026

Sharp simultaneous locking of three cuts
in holographic graph models
Lluis Eriksson
Abstract
A single packing of bit threads need not saturate three crossing Ryu–Takayanagi cuts.
We determine the sharp fractions it can guarantee. When the six occupied boundary sectors
form a cube with two antipodes deleted and at least two bulk vertices are allowed, the
common fraction is 7/9. Requiring one prescribed cut to be exact leaves 2/3 on each of the
others. Requiring two to be exact leaves precisely 1/(2⌊m/2⌋ + 1) in the worst case with
at most m bulk vertices. The proof uses a piecewise linear extension for all nonnegative
cut prices and a switching argument that counts odd crossings. Planar chains of perfect
qutrit tensors attain the bounds. We determine their full flux tradeoff, prove uniqueness on
its exposed face, and compute optimal erasure recovery for every output set. In particular,
three regions can all reconstruct the logical algebra exactly while a multiflow locking two
of their cuts captures a vanishing fraction of the third.

1

The three-cut problem

Let G be a finite undirected graph with edge capacities ce ≥ 0, terminal set T and at most m
other vertices. For A ⊂ T, write
S A = min

U ∩T = A

∑ ce ,

e∈δU

FA = ∑ f P 1{ P has exactly one end in A}.
P∈P

Here P consists of simple paths joining distinct terminals with no internal terminal. A multiflow
has f P ≥ 0 and ∑ P∋e f P ≤ ce for every edge. Thus FA ≤ S A . Equality is called locking. Splitting
at intermediate terminals cannot decrease any of the fluxes, by the triangle inequality for a cut.
Fix three terminal subsets X, Y, Z. A sector is a membership word t = (1 X , 1Y , 1 Z ) ∈ {0, 1}3 .
We fix the set of occupied sectors and allow arbitrary positive multiplicities there. Two subsets
cross if all four projected words occur. We distinguish two patterns.
• A parity pattern contains all four words of some one parity.
• A hexagon pattern has exactly six words, with two antipodes absent. Complementing cuts
gives the convention H = {0, 1}3 \ {000, 111}.
Neither complementation nor relabeling changes the question. For any prescribed k cuts, let rk
be the largest r ∈ [0, 1] for which every such graph admits one multiflow locking those cuts
and satisfying Fi ≥ rSi on each remaining cut. This formulation includes zero cuts.
Theorem 1 (Sharp locking profile). For every choice of the prescribed cuts, the following values hold.
Write Dm = 2⌊m/2⌋ + 1.
Pattern and budget

r0

r1

r2

Hexagon, m ≥ 2
Parity, m ≥ 1
All other cases

7/9
2/3
1

2/3
1/2
1

1/Dm
0
1

All values persist for trees drawn in a disk when terminals lie on its boundary and their cyclic order is
free. The graph obstructions can be realized by perfect qutrit tensors.
1


For unrestricted bulk size the last entry in the hexagon row has infimum zero. For this
pattern on each finite graph, a positive third cut retains positive flux. Already for m = 2,
insisting on a second exact cut halves the guarantee left by the first. Theorem 4 below identifies
the whole optimal face of the examples, and Theorem 5 gives their operational interpretation.
The regions may be disconnected.
Prior results and scope. The network locking theorem of Karzanov and Lomonosov [1]
characterizes universal exact locking by exclusion of a pairwise crossing triple. Headrick,
Held and Herman [2, Appendix A] give the two configurations and their star and double-star
obstructions. We use both. Our question asks how much flux survives, with a prescribed
number of exact cuts. The main new bounds concern the hexagon. The setting is fractional
path packing with shared edge capacities, the graph version of bit threads [3, 4]. The theorem
makes no assertion about continuum density constraints, geometrically ordered intervals
or hyperthreads [5]. The coding examples use the perfect tensor construction of [6, 7]. We
distinguish simultaneous flux from recovery of one logical algebra, with a full reference system
and no large bond dimension limit.
Reduction. If the triple is not pairwise crossing, the cited network theorem locks it. The
statement for real capacities follows also by approximation from rational capacities, using
compactness of the finite path polytope in a common bounding box and continuity of cut
minima. Otherwise no two missing words are adjacent in the cube. If both parities have a
missing word then these must be antipodes, and every other word is adjacent to one of them.
This proves the classification. With no bulk vertices one simply uses the terminal edges.
For the parity row, lock two cuts at a time and average the three choices, or the two choices
containing a prescribed cut. On a unit four-leaf star with equal-parity words, each cut has
value two. Each path contributes two in total and the total path weight is at most two. Hence
FX + FY + FZ ≤ 4, giving all three upper bounds. Extra words may be placed on zero-capacity
leaves. Equivalently, take a limit through positive capacities. We treat the hexagon henceforth.

2

A weighted extension for the first exact lock

For nonnegative prices w = ( a, b, c) let dw be the weighted Hamming distance on the terminal
words. A length assignment ℓ ≥ 0 is feasible if every terminal path has length at least dw of
its ends. In particular the shortest path distances between connected terminals satisfy this
condition even when there are internal terminals. Linear programming duality gives
max( aFX + bFY + cFZ ) = min

∑ ce ℓe .

ℓ feasible e

f

(1)

Indeed, the columns of the packing matrix are edge incidences of paths, each with objective
coefficient dw . The set of attainable fluxes minus the nonnegative orthant is closed and convex.
Every separating functional bounding it above has nonnegative coefficients. It therefore suffices
to prove, for all prices and feasible lengths,
3aSX + 2bSY + 2cSZ ≤ 3 ∑ ce ℓe .

(2)

e

This will give a single packing dominating (SX , 2SY /3, 2SZ /3). Averaging over the choice of
the first cut then gives the common fraction 7/9.
Define heights on the terminals by
hi (t) = ∑ w j t j − 2wi ti ,
j

2

i = 1, 2, 3.


Each height is 1-Lipschitz for dw , hence extends with |hi (u) − hi (v)| ≤ ℓuv . For example take the
minimum over terminals t in the component of hi (t) + dℓ (t, v) at v. Use zero on terminal-free
components. Heights need not satisfy any further inequalities.
Lemma 2 (Anisotropic extension). With C = (3, 2, 2) there is a continuous piecewise linear map Lw
of the heights (affine on each piece for fixed w) such that

( Lw (h(t)))i = 2Ci wi (2ti − 1)
∥ Lw (u) − Lw (v)∥1 ≤ 12∥u − v∥∞ .

(t ∈ H),

(3)
(4)

Proof. Use six affine forms p0 , . . . , p5 . In order, the first three are u2 + u3 , u1 + u3 , u1 + u2 . The
last three are 2wi − pi−1 for i = 1, 2, 3. Encode a subset of indices by the integer M with those
bits set, starting at bit zero. Write b j for bit j of M and M∗ for the result of interchanging the
two blocks of three bits. Begin with
B( M ) = (3(b0 − b3 ), 2(b1 − b4 ), 2(b2 − b5 )).
Use R = B except at the nine entries below and their partners R( M∗ ) = − R( M ).
M

R( M)

M

R( M)

M

R( M)

7
30
46

(1, 1, 1)
(−2, 0, 1)
(−2, 1, 0)

15
31
47

(−2, 1, 1)
(−1, −1, 0)
(−1, 0, −1)

23
39
55

(1, −1, 1)
(1, 1, −1)
(1, −1, −1)

Order the forms by pq1 ≥ · · · ≥ pq6 . Set M0 = 0 and M j = M j−1 + 2q j . Define
6

L w ( u ) = ∑ p q j R ( M j ) − R ( M j −1 ) .

(5)

j =1

Equal levels telescope, so this is continuous including at ties. Negative levels are allowed. At a
terminal, each pair of corresponding forms consists of 2wi and zero, in the order selected by
ti . Every strictly positive prefix selects at most one from each pair and cannot be 7 or 56 since
t ∈ H. Thus only B contributes, which proves (3) even when some prices vanish.
Here is the finite slope calculation in full reproducible form. For d ∈ {−1, 1}3 put v =
(d2 + d3 , d1 + d3 , d1 + d2 ) and D = (v, −v). On a fixed ordering, apply the linear part in (5) to
d. Its output norm has the following counts among all 720 orderings.
d up to overall sign

norm 4

norm 8

norm 12

0
24
24
0

80
472
472
0

640
224
224
720

(1, −1, −1)
(1, −1, 1)
(1, 1, −1)
(1, 1, 1)

For clarity, the following bounded loops verify every entry, with zero-based indexing for D.
They also give a short exhaustive proof of the only inequality in the calculation.
for each row d and each permutation q of (0,1,2,3,4,5)
M = 0, A = (0,0,0)
for i in q
N = M + 2**i
A = A + D[i] * (R(N) - R(M))
M = N
increment the entry (d, sum of absolute coordinates of A)

3


The input unit cube is the convex hull of these directions and their negatives. Thus the bound
holds on each chamber. Split a straight segment at changes of order and add the bounds. The
ℓ∞ lengths add exactly on a straight segment, proving (4).
For a scalar function with terminal levels l ≤ h on the two banks of a cut, ∑uv cuv | f (u) −
f (v)| ≥ (h − l )S by integrating over thresholds between l and h. Apply this to the three
components of Lw (h), whose spans are 12a, 8b, 8c. By (4),
12aSX + 8bSY + 8cSZ ≤ ∑ cuv ∥ Lw (h(u)) − Lw (h(v))∥1 ≤ 12 ∑ ce ℓe .
uv

e

This proves (2). In particular prices were free to break all permutation symmetry. A bound on
the unweighted sum of the three fluxes would not imply the simultaneous statement.

3

What remains after two exact locks

Fix X, Y as the exact cuts. Among the multiflows locking them, maximize FZ . Existence follows
from the two-cut locking theorem and compactness. We call a positive path flat if its ends have
equal Z bit. Include a point at every terminal as a formal flat path of its own color, available
without capacity cost. Let R be connectivity using only edges with positive unused capacity,
including the trivial connection at a vertex.
Lemma 3 (Switching). No R-component meets flat paths of opposite colors.
Proof. The XY words at color zero are 10, 01, 11 and those at color one are 10, 01, 00. In either
triple all words are totally ordered by increasing X and decreasing Y. Orient each flat path in
this order. Suppose one path of each color meets a common component. Join the two meeting
points by a slack path, possibly of length zero. Exchange the two final pieces, using the joining
path once in each direction. Both resulting walks cross Z. In each of X, Y the original two
signed increments have the same weak sign. Their sum is preserved, so the total absolute
increment cannot decrease. Point paths obey the same rule.
Choose a positive amount no larger than either genuine path weight and with twice that
amount no larger than the slack on any joining edge. Subtract that much of each genuine
path and add the two walks at that weight. This respects capacities even if the connector runs
along old paths. Erase cycles and split at intermediate terminals, which cannot decrease the
counted fluxes. The two exact cuts stay locked by the cut upper bounds, and FZ increases, a
contradiction.
Color each component by the color of any flat path it meets, using arbitrary colors where
there is none. The point paths ensure that this extends the terminal coloring. Every edge across
the resulting cut is saturated, and flat paths pay nothing there. A nonflat path pays an odd
number of times, at most m + 1 since all internal vertices are distinct and nonterminal. The
largest possible odd number is Dm . Consequently
SZ ≤

∑

f P #{changes of color along P} ≤ Dm FZ .

(6)

P nonflat

This proves the remaining lower bound and exact locking for m ≤ 1. The use of point paths
matters when the slack reaches a terminal that supports no flat path of positive weight.

4


4

Sharpness and rigidity on a planar chain

Let n ≥ 1 and N = 2n + 1. The unit-capacity tree Gn has a chain from the terminal P = 001
through 2n sites to Q = 110. Attach two terminal spokes Ai = 10zi and Bi = 01zi at site i, with
zi = 0 at odd sites and 1 at even sites. Repeated words denote distinct terminals. Call the N
edges from P to Q links.

P=001

A1 =100

A2 =101

A3 =100

A4 =101

1

2

3

4

B1 =010

B2 =011

B3 =010

B4 =011

Q=110

G2 with the Z bit indicated by color. Every link changes color when sites take their spoke color.

Theorem 4 (Flux region and uniqueness). All three cut values of Gn equal N. A triple of nonnegative
lower targets ( x, y, z) can be met by one multiflow exactly when
x, y, z ≤ N,

n( x + y) + z ≤ 2nN + 1.

(7)

On the sloping face there is a unique path packing for each triple, up to splitting weights on identical
paths. Its vertices have fluxes

( N, N, 1),

( N, N − 2, N ),

( N − 2, N, N ).

Proof. Use first the full path PQ and all Ai Bi paths. This matching M0 gives ( N, N, 1). Next
use PA1 , every Bi Ai+1 for 1 ≤ i < 2n, and B2n Q. This matching MX gives ( N, N − 2, N ).
Interchange A, B to get MY . Each matching uses each edge exactly once. Each coordinate has
N terminal ones, so isolating them proves the matching cut upper bound.
Give a link length one and a spoke length n. These lengths are feasible for prices (n, n, 1).
The end pair needs 2n + 1. An end and a spoke differ in one of X, Y and may differ in Z, paying
at least n + 1. Two spokes pay at least 2n and need a link if their colors differ. The total cost is
4n2 + N = 2nN + 1, proving necessity. For sufficiency let u = N − x, v = N − y. If u + v ≤ 2,
use shares u/2 of MY and v/2 of MX and fill with M0 . This gives FZ = 1 + n(u + v) ≥ z.
Otherwise reduce u, v nonnegatively to sum to two and use the same formula. This also gives
the three stated vertices.
At equality all edges are saturated because all lengths are positive. Only paths with length
equal to reward can occur. Besides PQ, these are the same-site pairs, opposite spoke types
at adjacent sites, and an end with either nearest spoke. Indeed the preceding length bounds
give these cases by equality. If the weight of PQ is t, each link has remaining load 1 − t. At
each site the two incident links thus take 2(1 − t) units of spoke capacity, leaving weight t
on its same-site pair. Write s for the weight of PA1 . The residual capacities of A1 , B1 towards
site two are 1 − t − s, s, respectively. Since types must alternate across a link, these same
residual capacities recur at each site. Thus the packing is tM0 + sMX + (1 − t − s) MY . Its fluxes
determine all three coefficients.
For n = 1, the double star gives FX + FY + FZ ≤ 7 with cut values three. This proves
sharpness of r0 and r1 . For general m ≥ 2, choose n = ⌊m/2⌋. The two exact locks force
FZ ≤ 1 on Gn , attained uniquely by M0 . Relabeling prices and sectors permits any prescribed
pair. Together with (6), this proves Theorem 1. On a fixed Gn , the best common fraction
is (2nN + 1)/N 2 . It tends to one while the fraction with X, Y locked tends to zero. Both
statements concern the very same three cuts on the same sequence of trees.

5


5

Exact erasure recovery at the extremum

Place a four-leg tensor at each site of Gn . Its normalized state is

|Ω⟩ =

1
|s, r, s + r, s + 2r ⟩.
3 s,r∑
∈F3

Every two of the four linear forms determine s, r. The same is true of the complementary two,
so all two-leg marginals are maximally mixed. This is the qutrit threshold tensor of [7]. With
the left leg as input the associated isometry is

|s⟩ 7−→ 3−1/2 ∑ |r, s + r, s + 2r ⟩.
r

Keep the first two outputs at the boundary, send the last into the next site and keep the final one
at Q. The logical input at site one is maximally entangled with the reference P. The resulting
pure Choi state is the normalized tensor contraction on Gn . It is a stabilizer state, being a
uniform superposition over an injectively parametrized linear subspace over F3 . Translations
by the subspace and phase characters from its orthogonal complement give a full stabilizer. The
parity star in Theorem 1 uses a single copy of |Ω⟩, with any zero-capacity leaves represented
by trivial factors.
For an output set U color its leaves one and all other outputs zero. Scan the pairs ( Ai , Bi )
from site one. Let b(U ) be the common color of the first unanimous pair, or the color of Q if
there is none. Write S in units of log 3. For the channel NU from the input to U, measure the
optimal recovery error by
e(U ) = 12 min ∥D ◦ NU − id3 ∥⋄ ,
D

where the minimum ranges over quantum channels to one qutrit.
Theorem 5 (Recovery at all cuts). Every Choi entropy equals the corresponding unit-edge min-cut of
Gn , and

8
S(U ) − S(UP) = 2b(U ) − 1,
e (U ) = 1 − b (U ) .
(8)
9
If b(U ) = 1 the full logical matrix algebra has representatives on U. If b(U ) = 0 the channel to U is
constant.
Proof. Work backwards from Q. At the last site the three outward legs have colors a, b, c. Set
d = maj( a, b, c) and j = 0 for unanimity, j = 1 otherwise. Replace the three by a single leaf of
color d, adding j to the cut. For a fixed color p on the other end of the incoming edge this is
exactly the identity

min | p − r | + | a − r | + |b − r | + |c − r | = j + | p − d|.
r ∈{0,1}

For the entropy, if all three colors agree the encoding is an isometry on that side. Otherwise
choose the two legs of the majority color. The tensor is maximally entangled across these two
versus the incoming leg and the minority leg. A unitary on the majority pair therefore decodes
the incoming state there and leaves a maximally entangled pair across the partition. This holds
with an arbitrary reference by the two-versus-two unitary identity. It adds precisely j = 1.
Iterate until only the original reference pair remains. The final leaf color is b(U ) since a split
pair passes on the next color. The last pair contributes | p − b(U )| with p the color of P. This
proves the entropy assertions and yields an exact decoder on the winning side. Pulling back
logical observables through the local decoding unitary gives their representatives, extending
them arbitrarily on unused orthogonal subspaces.

6


On the losing side the reduced Choi state factors from P, so the channel is constant. Any
decoded constant state has overlap 1/9 with the maximally entangled test projector when
paired with the reference in the maximally mixed state. This gives a trace distance lower
bound 8/9. Preparing the maximally mixed state achieves it, since the completely depolarizing
channel is the uniform mixture of the nine qutrit Weyl conjugations, one of which is the identity.
Convexity and the channel distance bound one in half diamond norm finish the proof.
Take the side excluding P in each of X, Y, Z, namely X, Y, Z c . In the first two, all spoke
pairs split and Q is present. In the third the first pair is present. Thus each region separately
decodes the whole input with zero error. Each entropy is N. Yet the unique packing locking
the first two sends exactly one thread across the third. This separates exact recovery from the
simultaneous certification of RT values in the same perfect tensor code. The three decoders act
on overlapping regions. No joint decoding of three copies is asserted.

Verification and scope
The verifier exact.py checks the slope counts and tests Choi entropies by ranks over F3 . For
a uniform linear subspace state of dimension k the entropy across a partition is the sum of
the two projection ranks minus k. Indeed, quotient by the subspaces supported separately on
the two sides. The remaining cosets give orthogonal uniform states on each side in a Schmidt
decomposition with equal coefficients.
The Init-only Lean development proves (2) for integer data given terminal distance labels.
These have zero diagonal, dominate dw on terminals, and change by at most the length of each
edge. Shortest path distances supply the labels, using a sufficiently large constant between
components. The proof constructs the heights, checks the signed dual rows, handles changes
of order and sums the discrete coarea inequalities. For the global bound, it doubles an integer
height displacement of sup norm at most r and takes 2r steps with all coordinates in {−1, 1}.
The doubled levels are even. A strict order reversal in one step can occur only through a tie at
its midpoint, so one further doubling suffices for that calculation. This avoids real arithmetic
in the kernel. Clearing denominators covers rational data, and the real proof is given above.
Lean also checks the local exchange inequalities, the residual coloring and odd count under
the no-switch and cut accounting hypotheses, the path prices and the majority recursion. Path
surgery, LP duality, uniqueness of the chain packing and the quantum channel arguments are
proved in the text.

References
[1] H. Hirai, A note on multiflow locking theorem, J. Oper. Res. Soc. Japan 53 (2010), 149–156,
doi:10.15807/jorsj.53.149.
[2] M. Headrick, J. Held and J. Herman, Crossing versus locking: Bit threads and continuum multiflows,
arXiv:2008.03197.
[3] M. Freedman and M. Headrick, Bit threads and holographic entanglement, arXiv:1604.00354.
[4] S. X. Cui, P. Hayden, T. He, M. Headrick, B. Stoica and M. Walter, Bit threads and holographic
monogamy, arXiv:1808.05234.
[5] J. Harper, Perfect tensor hyperthreads, arXiv:2205.01140.
[6] F. Pastawski, B. Yoshida, D. Harlow and J. Preskill, Holographic quantum error-correcting codes:
Toy models for the bulk/boundary correspondence, arXiv:1503.06237.
[7] R. Cleve, D. Gottesman and H.-K. Lo, How to share a quantum secret, arXiv:quant-ph/9901025.

7

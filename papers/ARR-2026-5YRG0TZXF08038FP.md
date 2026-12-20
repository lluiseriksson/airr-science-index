# Metric Embeddability and Discrete Ollivier-Ricci Curvature from Quantum Mutual Information

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5YRG0TZXF08038FP/](https://airr.science/papers/ARR-2026-5YRG0TZXF08038FP/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5YRG0TZXF08038FP/ARR-2026-5YRG0TZXF08038FP-v1.pdf](https://airr.science/papers/ARR-2026-5YRG0TZXF08038FP/ARR-2026-5YRG0TZXF08038FP-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5YRG0TZXF08038FP` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Formal verification
- **Keywords:** F2, Mathematical Physics, Lean 4, exact arithmetic
- **AIRR-RATING-1.4 Screening:** 6.94/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265yrg0tzxf08038fp.v1](https://n2t.net/ark:/77985/a1arr20265yrg0tzxf08038fp.v1)

## How to Cite

> Lluis Eriksson (2026). Metric Embeddability and Discrete Ollivier-Ricci Curvature from Quantum Mutual Information. AIRR.SCIENCE, ARR-2026-5YRG0TZXF08038FP (v1). https://airr.science/papers/ARR-2026-5YRG0TZXF08038FP/

```bibtex
@article{arr_2026_5yrg0tzxf08038fp,
  author  = {Lluis Eriksson},
  title   = {{Metric Embeddability and Discrete Ollivier-Ricci Curvature from Quantum Mutual Information}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5YRG0TZXF08038FP (v1)},
  url     = {https://airr.science/papers/ARR-2026-5YRG0TZXF08038FP/},
}
```

## Abstract

For every n 14 we construct a neighbourhood of independently prescribable pair mutual informations on a pure state of n qubits. Every one-qubit state is maximally mixed, every pair is separable, and the marginal on any triple depends only on its three internal parameters. Consequently every positive finite dissimilarity, up to scale, occurs as a raw logarithmic information distance. We characterize exact intrinsic Riemannian realizability by a local graph on the indecomposable distances. It must be a matching for complete targets and bipartite for unrestricted targets. Surfaces suffice in both cases. For the mutual-information walk we determine the entire possible interval of Ollivier curvature at fixed endpoint rows. Its sharp asymptotic width under logarithmic dilation is 2 over metrics and 3 over Euclidean metrics. A single unobserved pair can reverse the curvature while every triple containing the edge stays fixed. We give one-sided response formulas through second order and sharp Fisher bounds, including an attained quadratic law when all first entropy variations vanish.

## Full Text

AIRR.SCIENCE · ARR-2026-5YRG0TZXF08038FP v1 [Mathematics] 16 Dec 2026

Exact geometry and curvature ambiguity
of quantum mutual information
Lluis Eriksson
15 December 2026
Abstract
For every n ≥ 14 we construct a neighbourhood of independently prescribable pair
mutual informations on a pure state of n qubits. Every one-qubit state is maximally mixed,
every pair is separable, and the marginal on any triple depends only on its three internal
parameters. Consequently every positive finite dissimilarity, up to scale, occurs as a raw
logarithmic information distance. We characterize exact intrinsic Riemannian realizability
by a local graph on the indecomposable distances. It must be a matching for complete
targets and bipartite for unrestricted targets. Surfaces suffice in both cases. For the mutualinformation walk we determine the entire possible interval of Ollivier curvature at fixed
endpoint
rows. Its sharp asymptotic width under logarithmic dilation is 2 over metrics and
√
3 over Euclidean metrics. A single unobserved pair can reverse the curvature while every
triple containing the edge stays fixed. We give one-sided response formulas through second
order and sharp Fisher bounds, including an attained quadratic law when all first entropy
variations vanish.

1 The inverse problem
Let V index finitely many distinguishable factors. Write S(ρ) = − Tr ρ log ρ, Iij = Si + Sj − Sij
in nats. Choose a common calibration M > 0. We consider two off-diagonal arrays, with
diagonal set to zero,
(γ)
dij = log(M/Iij ),
dij = Iij−γ , γ > 0.
(1)
The first requires 0 < Iij < M for a finite separating distance, the second Iij > 0. Taking
M = 2 log q for equal local dimension q uses the quantum capacity bound. Taking the largest
observed entry instead forces a zero off the diagonal. No path closure is implicit.
Cao, Carroll and Michalakis use a shortest-path metric and examine Euclidean reconstruction
for redundancy-constrained states [1]. Singha Roy and collaborators study a link representation
of cuts [2]. The question here is which raw entries can already be distances and how much
curvature the measured entries determine. This is a finite inverse problem. Its hypotheses do
not include a field equation, a continuum limit or a choice of spacetime vacuum [3, 4, 5].
Three results address it. Theorem 2.1 realizes arbitrary shapes near one pure state. Theorem
3.1 gives a constructive answer to the finite connected version of Ren’s Question 2 [6], including
its dependence on completeness. Theorems 5.1 and 5.2 give sharp curvature intervals and
widths. The response coefficients in Theorem 7.2 distinguish changes visible to a local observer
from those requiring other pairs. Section 8 records the verification boundary.

2 Independent pair coordinates on pure qubits
Theorem 2.1. For each n ≥ 14 there is a fixed binary linear space C ⊂ Fn2 and a real analytic
P
family of pure n-qubit states indexed by i<j |cij | < 1. Every marginal on T , |T | ≤ 3, is
diagonal with probabilities


2−|T | 1 +

X

cij (−1)xi +xj  .

(2)

{i,j}⊆T

Here and
below sums over pairs in T require both indices in T . Any array Jij ≥ 0 satisfying
p
P
2J
ij < 1 occurs as Iij = Jij in this family. If the positive entries form a connected graph
i<j
the state is genuinely multipartite entangled.
1


Proof. We need minimum distance at least four and dual distance at least six. For length 14 or
15 use check columns (1, x) for any 14 or 15 distinct x ∈ F42 . For lengths 16 through 27 start
with the sixteen columns
(1, x1 x2 + x3 x4 , x), x ∈ F42 ,
then add distinct unused columns of the form (1, b, x). Take C to be the kernel. Distinctness
and the initial one preclude dependencies of sizes one, two and three. In the first construction
nonconstant affine words have weight at least 8 − 2. In the second, a quadratic word on
the first sixteen columns has weight six or ten. Indeed the sign sum factors into two sums
P
ab+ua+vb = 2(−1)uv . Nonzero affine words have weight eight or sixteen. Extra
a,b (−1)
coordinates cannot lower weight. Direct sums give all remaining lengths since n = 14k + r with
14 ≤ r ≤ 27.
P
Set χA (x) = (−1) i∈A xi . A nonempty character of weight at most five has zero mean on
C, by translation by a codeword changing its sign. Use the state
|ψ(c)⟩ = |C|−1/2

s

X

1+

X

ce χe (x) |x⟩.

(3)

e

x∈C

The budget ensures positivity and character cancellation gives normalization. No two support
words can agree off T while differing on T , so the partial trace has no off-diagonal terms. Against
the tilted probabilities, a character on T has mean one for the empty set, ce for a pair and zero
otherwise. This uses |A △ e| ≤ 5. Expanding the indicator of each assignment on T gives (2).
The pair information is
f ′′ (c) = (1 − c2 )−1 . (4)
√
On [0, 1), f increases from zero to log 2 and f (c) ≥ c2 /2. Thus ce = f −1 (Je ) ≤ 2Je works. A
product across any nontrivial cut has zero information on every crossing pair.
f (c) = 12 [(1 + c) log(1 + c) + (1 − c) log(1 − c)],

f ′ (c) = arctanh c,

Corollary 2.2. Let D be symmetric and hollow with positive off-diagonal entries. For every
sufficiently large λ, λD occurs in either convention of (1) at any fixed M or γ, with all single
sites fixed. Strict inequalities on these entries that hold at the realization persist on an open set
of positive Haar measure.
Proof. Use Je = M exp(−λDe ) or Je = (λDe )−1/γ . The budget holds uniformly if mine De is
bounded below by a positive constant. Use continuity and full support of Haar measure for
the last claim. This statement concerns open tests in the full pure-state sphere. The equalities
fixing the single sites need not persist there.
The reference state at c = 0 is a uniform code state. The varying amplitudes are essential.
Orthogonal arrays are an established method for constructing uniform states [7], and weighted
concurrence graphs were studied in [8]. The feature used here is the simultaneous control
of three-site marginals by independent pair parameters with a single qubit per vertex. Pair
information includes classical correlations. In particular the states in (2) have no distillable
pair entanglement.
2.1 State classes and monogamy
For any n and unrestricted local dimensions there is a simpler realization. Give each edge an
independent pure two-qubit pair of entropy Je /2 at each end, for 0 ≤ Je ≤ 2 log 2. Group the
P
n − 1 modes at a vertex. Additivity gives Ie = Je and SA = 12 e∈∂A Je for every cut. This
√
√
realizes the same dilation result even in the exact cut class. The vector p|10⟩ + 1 − p|01⟩ is
also one occupied delocalized orbital. Orthogonal edge orbitals give a pure Slater determinant
with these entropies for fermionic mode subsystems, since a restricted orbital contributes
2


h(p) = −p log p − (1 − p) log(1 − p) exactly when cut. For bosonic blocks a two-mode squeezed
pair has geometric Schmidt probabilities (1 − t)tj , j ≥ 0, with entropy ranging continuously
from zero to infinity. A finite external calibration is then required for logs.
Integer multiplicities ke of Bell pairs give grouped stabilizer states with Ie = 2ke log 2 and,
after local basis changes, grouped graph states. In contrast, for individual stabilizer qubits with
n ≥ 3 and all pairs positive, every single entropy is log 2 and every pair information is log 2.
Indeed tracing the stabilizer projector leaves a normalized projector of power-of-two rank. A
pure single or a pure pair would disconnect the remaining vertices. Hence these individual-qubit
arrays are equilateral.
Weak monotonicity gives Iij + Iik ≤ 2Si for distinct labels, with equality on pure triples.
Even simultaneous saturation on a triple does not ensure metricity. No positive upper budget
on the total pair information, or on every incident sum, enforces metricity by itself, by dilation.
The sharp ratio tests below give an alternative to such budgets.

3 Which metrics are intrinsic Riemannian distances?
Fix a finite metric d on V . Call uv an atom if u ̸= v and duv < duw + dwv for every other label
w. Write G for the graph of atoms. Splitting any nonatom at equality strictly decreases the
lengths of both pieces, so every distance is a sum along an atom path. For each v, form a graph
Tv on its neighbours in G by putting
uw ∈ Tv

⇐⇒

duw = duv + dvw .

(5)

Only this section allows incomplete target manifolds. Distances are always infima of intrinsic
lengths. Target topology and dimension are free.
Theorem 3.1. A nonempty finite metric embeds isometrically in some connected complete
Riemannian manifold if and only if every Tv is a matching, allowing isolated vertices. A smooth
closed orientable surface of genus |E(G)| − |V | + 1 suffices. If completeness is dropped, the
necessary and sufficient condition is that every Tv be bipartite. A smooth surface with finitely
many punctures suffices.
Proof. Necessity. For a complete target choose a minimizing geodesic for each atom. A tight
turn forces the two germs at v to be opposite since their concatenation minimizes. Two partners
for an incoming edge would follow the same outgoing geodesic by uniqueness of the geodesic
initial value problem. Equal lengths identify their endpoints. Unequal lengths put the nearer
label strictly inside the longer atom, also impossible.
In an arbitrary target take a small normal ball at v with compact closure and radius s smaller
than all incident distances. For each neighbour u choose a point pu of its boundary minimizing
distance to u. By taking first exits of paths approaching the infimum, dvu = s + d(pu , u).
Equation (5) forces d(pu , pw ) = 2s. The two radial segments must therefore join smoothly.
Opposite unit vectors alternate along every walk in Tv , excluding odd cycles.
A length estimate. We construct a room at each vertex with one circular opening per atom,
and a centre representing the vertex. For a common R > 0 the infimum from centre to each
circle will be R, approached at a specified point. Between circles of tight turns it will be at least
2R. Attach product cylinders of length duv − 2R to corresponding circles, aligning the specified
points. Choose 2R smaller than all atom lengths and 4R smaller than every positive slack
duv + dvw − duw of two consecutive atoms, including returns. Ignore empty sets of restrictions.
The resulting distances are at most d by atom paths. To prove the reverse inequality,
read a path between centres as a walk v0 , . . . , vm by recording full traversals of cylinders. A
finite length path makes finitely many such traversals. Partial excursions returning to one end
project without length increase to its boundary circle. Equivalently one can work with piecewise
smooth transverse paths, dense in length by local smooth approximation. Put pi = d(v0 , vi )
3


and ei = d(vi−1 , vi ) − (pi − pi−1 ) ≥ 0. At an internal visit let bi be the length spent in the room.
Then
2(2R − bi ) ≤ d(vi−1 , vi ) + d(vi , vi+1 ) − d(vi−1 , vi+1 )
≤ ei + ei+1 .
The first inequality uses the room condition at a tight turn and the positive slack otherwise.
The second uses the triangle inequality from v0 . The endpoint rooms cost at least R each. The
P
total possible saving is at most i ei , proving the lower bound for walks of arbitrary length.
Smooth rooms. Start with a smooth sphere containing a flat disk of radius 10R about the
marked centre. Such a metric is obtained by blending a flat coordinate metric with any smooth
metric outside the disk. For each direction u selected on the unit circle, remove a small open
disk of radius b with centre (R + b)u. Take b so small that doubled disks are disjoint and avoid
the other designated radial segments. In polar coordinates about each hole replace dr2 + r2 dθ2
on [b, 2b] by dr2 + F (r)2 dθ2 , where F equals 2b near b, equals r near 2b, and is at least r in
between. A smooth cutoff gives such F . This leaves the designated radial segment of length R
unchanged and makes a product collar. It cannot shorten any path in the flat chart. Leaving
the chart costs more than 2R from the openings. Opposite openings are at distance at least 2R
by the Euclidean chord bound.
For matchings, assign separate unoriented lines to matched pairs and to singletons, using
opposite rays for each pair. The preceding rooms work. Glue the collars with orientationreversing boundary identifications aligning the designated points. Joining spheres along a
spanning tree gives a sphere, and each remaining cylinder adds one handle.
Rooms for a two-colouring. Take R = 4s with s > 0 small. Make the central room just
described with radius parameter s and one opening per nonempty colour, in opposite directions
when there are two. For each colour attach a separate auxiliary room via a cylinder of length s.
In this auxiliary room use a punctured flat cone
0 < r < 10s,

dr2 + r2 dθ2 ,

θ ∈ R/(2πmZ)

with m the number of openings needed, including the inlet. Close the outer end smoothly
beyond the chart, for example by continuing the circumference function to that of a round cap.
Use directions spaced by 2π and cut holes at radius s + b with the same product collars as
before, using a common sufficiently small b.
The infimum between distinct openings is 2s at the designated inward points. Indeed any
connecting path inside the cone lifts to angles differing by at least π for sufficiently small b. Stop
at the first angular change of magnitude π. Developing this portion in the plane costs at least
the sum of its endpoint radii, and the rest costs at least the absolute radial difference. Thus the
original endpoint radii give a lower bound of 2s in sum. Paths going near the missing tip attain
the infimum in the limit. Collars preserve the designated radial paths, and the cap cannot
shorten the crossing. The centre-to-outlet infimum is consequently s + s + 2s = 4s. Different
colours require at least 2s + s + 2s + s + 2s = 8s between outlets. The internal cylinders are
bridges, and partial excursions again project to their ends. This proves the room conditions.
Removing the cone tips leaves smooth points everywhere in the manifold. A singleton metric is
immediate.
Corollary 3.2. For a finite connected simple graph with unit edge lengths, an arbitrary
Riemannian target exists exactly for quasi-line graphs, meaning that each open neighbourhood is
a union of two cliques. A complete target exists exactly for paths, cycles, and complete graphs
with a matching deleted (possibly empty).
Proof. The atoms are the edges and Tv is the complement of the induced neighbourhood. This
proves the first assertion. For the second, assume every such complement is a matching. If
4


a vertex v has at least three neighbours, they induce a connected graph. Any vertex w at
distance two from v shares some neighbour u with v. In N (u) the nonedge vw forces every
other member to be adjacent to both. Propagating along the connected neighbourhood shows
that w sees all of N (v). There is at most one such w, by the matching condition at u. A vertex
at distance three adjacent to w would miss all of N (v) inside N (w), impossible. The whole
graph is therefore complete except for disjoint missing edges. The degree at most two case and
the converses follow directly.

v

v

v

complete

incomplete only

neither

Figure 1: Unit edges. At the marked vertex the missing neighbour edges form respectively one
edge, a two-edge path, and a triangle. All three metrics are raw quantum information distances
up to scale.
Ren [6] classifies several restricted targets. Liu, Li and Li [9] construct almost-isometries
into closed surfaces embedded in three-space. Here the metric on the surface is intrinsic and
freely chosen. The proof handles zero triangle slack exactly. The strict-triangle case has a
related tubular construction in Petrunin’s discussion [10]. The four-vertex examples in Figure 1
are smallest possible for the two failures since every three-point metric is Euclidean.

4 Raw tests, thresholds and smallest obstructions
For clarity we give the classical distance tests and their quantum sharpness. Let n ≥ 3. The
logarithmic triangle through j is precisely Iij Ijk ≤ M Iik . Thus the least allowed threshold,
subject to the separate strict separation condition, is max Iij Ijk /Iik over ordered distinct triples.
For powers write the three informations a ≤ b ≤ c. If a = b there is no restriction. Otherwise
the unique root
(a/b)γ∗ + (a/c)γ∗ = 1
(6)
is sharp by strict decrease from two to zero. Take the minimum over triples, with empty
minimum infinity. This also decides intrinsic embedding below the endpoint, since all triangles
are strict there. At a finite endpoint use Theorem 3.1.
Proposition 4.1 (An exact incident budget). Suppose every two incident informations sum to
at most B, where 0 < B ≤ M , and all informations are at least m > 0. For a nonempty class
assume 2m ≤ B. The sharp universal floors guaranteeing every triangle are
m≥

B2
4M

for logs,

m≥

B
21+1/γ

for powers.

At the capacity calibration, weak monotonicity permits B = 2 maxi Si . Both thresholds are
necessary for a guarantee over all pure states even at fixed local dimension four with M = 4 log 2.
Proof. For legs of information x, y and opposite information z, use xy ≤ B 2 /4 and x−γ + y −γ ≥
2(B/2)−γ . For either failed floor take x = y = B/2, z = m on three labels. This violates
the corresponding triangle, respects every budget, and has largest single entropy B/2 in the
independent pair construction. All three informations fit into one pair of qubits per edge at the
stated calibration. If a smaller actual budget is available one should use it. Necessity here is for
a uniform guarantee over the class.
5


For any positive hollow distance array d and p > 0, set
Bp (i, j) = 12 (dpio + dpjo − dpij ),

i, j ̸= o.

Then ij zi zj dpij ≤ 0 for all zero-sum real z if and only if Bp ⪰ 0, by eliminating zo . Equivalently dp/2 entrywise has a Euclidean realization, of minimum dimension rank Bp , by a Gram
factorization [11]. In particular p = 2 tests d itself, and p = 1 tests negative type. The equivalent
Cayley–Menger test uses all principal minors. For k indices other than o, subtracting the
base row and column from the other point rows and columns in the bordered matrix of dp
gives determinant (−1)k+1 2k det Bp on that subset. For powers the exact Euclidean endpoint is
the first positive singularity of B2 as a function of γ, or infinity. Indeed at zero the limiting
unit simplex is positive definite. If a positive exponent works, every strictly
smaller one has
R
strict negative type for the squared distances. To see this use xs = cs 0∞ (1 − e−tx )t−1−s dt
for 0 < s < 1, cs > 0 by substitution. For distinct Euclidean points the Gaussian matrix
2
e−t∥xi −xj ∥ is strictly positive definite by its positive Fourier density and linear independence of
exponentials on a generic line. The same reasoning applies to B1 .
For a metric, sort the three opposite pair sums of each quadruple as A ≤ B ≤ C. The
least four-point hyperbolicity constant is δ = max(C − B)/2, with empty maximum zero. For
logs sort the three opposite information products P1 ≤ P2 ≤ P3 . The gap is log(P2 /P1 ). The
tree criterion is δ = 0, permitting Steiner points and internal labels. For a short proof, tree
cuts give the repeated maximum. Conversely add a new point x to an already realized tree.
Minimize h = (dxi + dxj − dij )/2 over old distinct pairs and attach a twig of length h at distance
dxi − h from i along the minimizing segment. For any third old point k, minimality makes
dxk + dij a maximum of the three sums. Equality with the larger of the other two implies
dxk = max(dxi + djk , dxj + dik ) − dij , exactly the constructed distance by projection to the
segment. Zero twigs mark the attachment point.
P

Proposition 4.2 (Sharp spread thresholds). Set a = ⌊n/2⌋, b = ⌈n/2⌉, Hn = (1 − 1/(2a) −
1/(2b))−1 and Rd = max dij / min dij off the diagonal. The best spread-only guarantees over
positive dissimilarities are
Rd ≤ 2

for metricity,

Rdp ≤ Hn

for conditional negativity of dp .

The second statement does not presuppose the first. For n ≥ 4 a spread strictly below two ensures
both Riemannian realizations, but equality need not. For powers with Q = Imax,obs /Imin,obs > 1,
the uniform metric and Euclidean exponents are log 2/ log Q and log Hn /(2 log Q) respectively.
All thresholds are sharp for pure states, including single qubits for every n ≥ 14.
Proof. Normalize the minimum to one. The metric bound follows from a single triangle and is
attained by placing the longest side opposite two unit sides. A star on four vertices attains the
Riemannian obstruction at two, and further leaves can be added. For the negative-type bound
we recall the simplex estimate of Weston [12]. Normalize the positive and negative parts of a
nonzero zero-sum vector separately to mass one. If the support sizes are k, l, the within-part
contribution is at most Rdp (2 − 1/k − 1/l) by Cauchy–Schwarz, while the cross term is at most
−2. Balancing gives 1/k + 1/l ≥ 1/a + 1/b. Equality in the estimate is obtained with uniform
masses on two balanced parts, distances Rd within and one across. Use Corollary 2.2 or the
cut construction to transfer every example. For n ≥ 4 the sharp bound δ ≤ max d − min d at
spreads up to two is attained by assigning both diagonals of a square the maximum and the
four sides the minimum. Extra labels can be put at the maximum distance.
Example 4.3 (Minimal logarithmic triangle failure). For a single excitation on three qubits
take probabilities (pA , pB , pC ) = (40, 59, 1)/100 and positive square-root amplitudes. This is also

6


a three-mode Slater example. Purity gives IAB = h(pA ) + h(pB ) − h(pC ) and its permutations.
Rational enclosures give
IAB > 1.29,

IBC > 0.059,

0 < IAC < 0.053,

2 log 2 < 1.39.

Thus IAB IBC > 2 log 2 IAC . To check the boxes reduce each logarithm of x ≥ 1 by powers of two
P
2j+1 /(2j + 1) with remainder between
to 1 ≤ y ≤ 2 and set u = (y − 1)/(y + 1). Sum 2 19
j=0 u
41
2
zero and 2u /(41(1 − u )). For powers, probabilities (p, 1 − 2p, p) give IAB = IBC = h(2p) and
IAC = 2h(p) − h(2p). Their ratio diverges as p ↓ 0 since IAC /p → 2 log 2. No fixed positive
exponent works even on pure triples of qubits. Three parties are necessary for a triangle
violation.
Example 4.4 (Integral witnesses). On a triple use Bell multiplicities 4, 4, 1. With eight qubits
per party after padding with pure factors, M = 16 log 2. The two normalized strong entries
are 1/2 and the weak one is 1/8, failing the log test. The power endpoint is exactly 1/2. On
four vertices use multiplicity four along a cycle and one on the diagonals. At γ = 1/2 the side
and diagonal lengths are proportional to 1, 2. This is a metric of negative type and positive
hyperbolicity with no Euclidean realization. For instance the alternating sign vector gives
positive squared-distance energy. The same shape for logs uses multiplicities 3, 1 on sides and
diagonals and nine local qubits after padding. Four vertices are minimal for a metric failing
Euclidean or tree embedding. With five labels, the 2 + 3 balanced example of spread two fails
even negative type.

5 Exact curvature intervals from two rows
For the rest of the paper fix the logarithmic convention and a genuine metric, except where
explicitly indicated. Use Ollivier’s curvature [13] for the non-lazy mutual-information walk
px (i) = P

Ixi
k̸=x Ixk

(i ̸= x),

px (x) = 0,

κxy = 1 −

Wd (px , py )
.
dxy

(7)

P

Here Wd minimizes ij πij dij over nonnegative couplings with the specified marginals. Both
rows of information at x, y determine the two measures and the denominator. The remaining
costs are unknown.
Write r = dxy , ai = dxi , bi = dyi , including the endpoints. Assume these two rows are
compatible, so |ai − bi | ≤ r ≤ ai + bi . Suppose the ordered pairs (ai , bi ) are distinct. This avoids
coincident points at the lower endpoint. Let si = px (i) − py (i) and let P transport si > 0 to
demands −sj > 0, using only these source-target pairs. Write W (C) = minπ∈P ⟨π, C⟩. For any
metric this equals the full transport minimum. Indeed remove cycles of positive flow, then send
each remaining path directly from its surplus to its deficit, using the triangle inequality. Each
step exhausts an edge or a terminal balance. Put the cancelled common mass on the diagonal
for the converse. This reduction matters for the Euclidean extremum.
Theorem 5.1. At fixed rows the exact interval of possible curvatures over all metric completions
is
[1 − W (U )/r, 1 − W (L)/r] ,

Lij = max(|ai −aj |, |bi −bj |),

Uij = min(ai +aj , bi +bj ) (8)

off the diagonal. Over Euclidean completions use the same interval formula with
a2 − b2i + r2
ui = i
,
2r

hi =

q

a2i − u2i ,

±
Cij
=

q

(ui − uj )2 + (hi ± hj )2

(9)

in place of U, L respectively, on the transport pairs. Dimensions two at the extrema and three
throughout the interval suffice.
7


For n ≥ 14 these are also the exact
√ quantum intervals, with all marked triples ρxyi fixed
P
to their chart values, whenever i<j 2M exp(−Lij /2) < 1. In particular this holds on every
sufficiently large common dilation of the two rows, recomputing the walk at each scale.
Proof. Triangle and reverse triangle bound every cost by L, U . The lower matrix is the sup-norm
metric on the signatures. The upper one, with zero diagonal, is shortest-path distance using only
edges touching x or y. Paths visiting both cannot improve the stated minimum by compatibility.
Both retain the prescribed rows. Interpolate linearly between them. The cone of metrics is
convex and W is continuous, since its change is bounded by the largest cost change times the
transported mass.
In Euclidean space project to the line from x to y. The axial coordinates and residual
norms are exactly ui , hi by subtraction of squared distances. The bounds in (9) follow by
Cauchy–Schwarz. Assign all residuals the same direction for the minimum. For the maximum
give every source one direction and every deficit its opposite. This simultaneously maximizes
every relevant cost. Rotate the deficit direction through angle π in a transverse plane to obtain
all intermediate curvatures. Zero-balance vertices can keep the first direction. No collision is
possible by the distinct signatures. Finally apply Theorem 2.1 to each completion. Formula (2)
fixes every indicated triple.
All interpolation statements concern attainable curvature values. The matrix C + on all
off-diagonal entries need not itself be a completion. The reduction to a bipartite flow is what
permits one common maximizing configuration. The geometric conclusions also hold for the
−1/γ
power convention using its own fixed walk and the budget with Jij = Lij .
5.1 Two sharp constants
Compare two completions at the same scale. In this subsection row lengths are initially in units
r = 1, and the physical log lengths are λd. The walk is proportional to exp(−λd) in each row.
Let B be the absolute difference of the two curvatures.
Theorem 5.2. For fixed n, even allowing the normalized signatures to vary with scale,
(

B≤

2 + 2(n − 2)/(eλ)
√
3 + 4(n − 2)/(eλ)

for metric completions,
for Euclidean completions.

√
The limiting suprema are exactly 2 and 3 respectively for n ≥ 4. For n ≥ 14 the same constants
are sharp within the pure qubit family, even when all pairs except a single pair disjoint from xy
are fixed. The two states may approach each other in Bures distance, with relative entropies of
all corresponding marginals of order at most three tending to zero.
Proof. Use full couplings, of mass one, in normalized units. For any two cost arrays the difference
of minima is bounded by the maximum over common couplings of the integrated absolute
difference. In general the pointwise difference is at most 2ai by the two triangle bounds via
x. For Euclidean completions, first take ai , bj ≤ 1. With u = ui , v = uj , h = hi , k = hj and
z = |u − v| the largest possible chord D satisfies
D2 ≤ z 2 + (h + k)2 ≤ z 2 + 4 − 2u2 − 2(1 − v)2 ≤ 3 + 2z.
The √
last step drops √(u + v − 1)2 and uses v − u ≤ z. The shorter chord is at least z,
and 3 + 2z − z ≤ 3. For general radii shrink i toward x and j toward y into the unit
balls, separately for this pair in both completions. Their new axial coordinates and heights
are still prescribed by the same data. The difference therefore costs at most an additional
2[(ai − 1)+ + (bj − 1)+ ]. Each expected excess is bounded by (n − 2)/(eλ) since the row
denominator includes e−λ and te−λt ≤ 1/(eλ) for t ≥ 0.
8


For sharpness take two further vertices A, B with signatures (1 − ϵ, 1 + ϵ) and (1 + ϵ, 1 − ϵ)
for 0 < ϵ < 1/4. The walks converge to point masses at A, B respectively as λ → ∞. The
metric interval for dAB is [2ϵ, 2].√ In Euclidean space the axial separation is 4ϵ and each squared
height is 3/4 − 3ϵ2 , giving [4ϵ, 3 + 4ϵ2 ]. Extra labels may be placed on mutually orthogonal
directions perpendicular to this construction from the midpoint, at distinct radii above four.
Their distances to A, B agree and stay unchanged, even if the metric chord is extended to either
non-Euclidean endpoint. Thus all other distances remain fixed. Taking ϵ ↓ 0 after dilation
proves sharpness. One may alternatively use ϵ = λ−1/2 at large scales, so that the minimum
physical distance also diverges. All chart coefficients then go to zero. Equation (3) gives
norm convergence to the same vector, and (2) gives convergence to strictly positive uniform
probabilities, hence the stated relative entropy conclusion. Global relative entropy of distinct
pure states would be infinite.

6 A finite sign reversal and a transport tie
The following example keeps all but one pair cost fixed. Set n = 14, M = 2 log 2 and take logs
in units 8 log 2, so an integer length d represents I = M 2−8d . In the order x, y, A, B use the
distances


0 8 7 9
8 0 9 7



.
7 9 0 z 
9 7 z 0
Each of ten additional vertices is at distance 16 from x, y, 17 from A, B and 20 from each other
additional vertex. The metric range is 2 ≤ z ≤ 16. All are in the chart since 2 · 91/28 < 1.
The Euclidean range
√ is precisely 4 ≤ z ≤ 14. Put x, y at −4, 4 on the axis, A, B at −2, 2 with
transverse norms 45. Their relative angle sweeps this range. Use spectator vectors in an
orthogonal space with Gram matrix 200 Id + 40 11t . These norms and inner products give
exactly the three stated distances.
Write w = px (y) = py (x) and m = px (A) − py (A) = py (B) − px (B). Dividing the row by its
largest entry gives
Z = 1 + 2−8 + 2−16 + 10 · 2−72 ,

w = 2−8 /Z,

m = (1 − 2−16 )/Z.

In particular m > w, m + w < 1 and 7m > 4. The reduced sources y, A have masses w, m, the
targets x, B demand w, m. Writing t for flow from y to B gives cost 8w + zm + (6 − z)t on
[0, w]. Therefore
8w + zm − (z − 6)+ w
κ(z) = 1 −
.
(10)
8
An independent dual certificate in the same units is the potential (−g, g, z, −z)/2, zero at
spectators, with g = min(8, 14 − z). It is 1-Lipschitz and its pairing with the row difference
equals the displayed optimal cost.
This example is the first of a sequence with integer extreme chords. Replace the central
length eight by k, the two adjacent lengths by k − 1, k + 1, and the unit by k log 2, using
√just the
four central labels for the geometric calculation. The extreme Euclidean chords are 4, 3k 2 + 4.
2
2
Starting from (k, u) = (8, 14)
√ the recurrence (k, u) 7→ (2k + u, 3k + 2u) preserves u = 3k + 4
and the ratio u/k tends to 3. This gives rational transport checks of the limiting construction
without evaluating an exponential numerically.
Returning to fourteen vertices, κ(4) > 0 > κ(14). Throughout, every marginal on at most
three vertices not containing both A and B is constant. In the interior the states depend
analytically on z, regardless of the transport tie. Away from the tie both slopes are nonzero.
Taking z = z0 + at + bt2 /2 there realizes arbitrary first and second derivatives of curvature
with identical observed triples. The flow change at six shows why an unrestricted two-sided
derivative cannot be asserted even for analytic pure states.
9


8(κ − 1) + 8w + zm in units of w

tie

z
2

4

6

Euclidean interval

14

16

Figure 2: The exact correction to the first affine branch of curvature. Subtracting the common
trend displays the change of slope at z = 6.

7 Entropy and curvature response
All expansions use t ↓ 0, with coefficients (g0 , g1 , g2 ) meaning g0 + tg1 + t2 g2 /2 + o(t2 ). In this
section edge lengths use natural logs without any change of units. Write Le = log Ie . With a
constant calibration,
de,k = −Le,k

(k = 1, 2),

Le,1 = Ie,1 /Ie ,

Le,2 = Ie,2 /Ie − (Ie,1 /Ie )2 ,

(11)

where Iij,k = Si,k + Sj,k − Sij,k and undifferentiated quantities refer to the base point.
7.1 Moving rows and transport ties
Proposition 7.1. Suppose all informations have second-order expansions and remain positive
with metric lengths. Put p = px , q = py , r = dxy and W = Wd (p, q). For fixed rows, let A be
the set of optimal extreme reduced plans at zero and let A1 maximize ⟨π, L1 ⟩ in A. Then
rκ1 = max⟨π, L1 ⟩,

rκ2 = max ⟨π, L2 ⟩.

π∈A

π∈A1

(12)

For varying rows take the full transportation constraints with one redundant equality deleted.
For each basis, solve with the three right-hand sides (pk , qk ) to obtain πk for k = 0, 1, 2, setting
nonbasic entries to zero. Keep a basis if every entry triple is lexicographically nonnegative. The
lexicographic minimum of
(⟨π0 , d⟩,

⟨π1 , d⟩ + ⟨π0 , d1 ⟩,

⟨π2 , d⟩ + 2⟨π1 , d1 ⟩ + ⟨π0 , d2 ⟩)

gives (W, W1 , W2 ). With Q = 1 − κ this yields
rκ1 = Qr1 − W1 ,

rκ2 = Qr2 − 2κ1 r1 − W2 .

Proof. For fixed rows minimize over the finite vertex set. Only tied zero-order values can
compete and then only tied linear values affect the second coefficient. The minus signs in (11)
give the maxima. For varying rows differentiate the normalization Zx px (i) = Ixi twice using
P
Zx = k̸=x Ixk and keeping the diagonal zero. Replace both laws and costs by their quadratic
polynomials. The laws still sum to one and are nonnegative for small positive t. Replacing costs
changes the objective uniformly by o(t2 ). Replacing laws has the same order of effect since for
a fixed metric a change of probability vector costs at most diameter times total variation. Use
this estimate before replacing costs. For the polynomial problem every basis is either feasible
throughout a small positive interval or infeasible there, exactly by the entry test. An optimum
exists at a basis because the polytope is compact. A finite lexicographic comparison of objective
coefficients gives the answer even if higher terms break a tie. Differentiate rQ = W to finish.

10


There is also a finite perturbation bound. For two inputs use primes for the second,
H = max d and ∆g = g ′ − g. The triangle inequality for transport and comparison on the same
coupling give

r′ |∆κ| ≤ Q|∆r| + ∥∆d∥∞ + H TV(p′ , p) + TV(q ′ , q) .
(13)
Indeed r′ ∆κ = Q∆r − ∆W . Normalization gives TV(p′ , p) ≤ i̸=x |∆Ixi |/ max(Zx , Zx′ ) by
inserting one intermediate row with the larger denominator. With fixed rows the sharper bound
is
X
|∆Ie |
r|∆κ| ≤ max
πe
.
(14)
π∈P
min(Ie′ , Ie )
e
P

Here a reduced pair is counted once in its unique transport direction. Use |∆ log Ie | ≤
|∆Ie |/ min(Ie′ , Ie ). For pair reference state σ of full rank and new state ρ write De =
Tr ρ(log ρ − log σ) and Te = ∥ρ − σ∥1 /2. Exact entropy subtraction gives
∆Ie = ∆Si + ∆Sj + De + Tr(ρ − σ) log σ,

(15)

q

| Tr(ρ − σ) log σ| ≤ (log λmax (σ) − log λmin (σ)) De /2.

(16)

Subtract the spectral midpoint and use trace duality and quantum Pinsker 2Te2 ≤ De in nats.
The latter follows by measuring the positive spectral subspace of ρ − σ, data processing for
relative entropy, and the binary divergence whose second derivative in the first probability is at
least four. These estimates require only local reference ranks. Uniform claims independent of
the information scale would conflict with Theorem 5.2.
7.2 Sharp local Fisher constants
Let E be the pairs disjoint from xy. In reduced plans extend πe by zero on unused edges. Use a
strictly metric base point of Theorem 2.1, with every ce > 0 and strict budget. Fix all single-site
states and both endpoint rows. Put
p

Be =

!1/2

1 − c2e arctanh ce
,
Ie

C1 = max
π∈A

X

πe2 Be2

,

C2 =

e∈E

max

πe

π∈A, e∈E Ie

.

(17)

Empty coefficients give zero. In the following result one may tensor a second, initially untilted,
copy of (3) at every site. This changes neither information nor the externally fixed M . A
capacity calibration for the larger system can instead be chosen at the outset. All constants are
evaluated at the chosen calibration.
Theorem 7.2. For twice differentiable paths through this base point, write Je = De′′ (0) and
let Fe be the symmetric logarithmic derivative quantum Fisher information on pair e, in the
convention of four times squared Bures speed. Then
r|κ1 | ≤ C1

sX

r|κ1 | ≤ C1

Fe ,

e∈E

sX

(18)

e∈E

These constants are sharp even on the single-copy family.
ρe (0)) log ρe (0) = o(t2 ) for every e ∈ E, then
κ1 = 0,

Je .

0 ≤ rκ2 = max
π∈A

X
e∈E

πe Je /Ie ≤ C2

If in addition Tr(ρe (t) −
X

Je .

(19)

e∈E

The second upper constant is attained using the extra copy. On these attaining paths Je = Fe ,
and their sum is the global pure-state Fisher information. All sharpness paths keep every marked
triple fixed.
11


Proof. At the base, log σe is scalar plus (arctanh ce )Zi Zj on the first copy,
p tensored with identity
where applicable, with Z = diag(1, −1). Write ve = (Tr ρ̇e Zi Zj )/ 1 − c2e . The divergence
has vanishing first derivative at equality, hence Le,1 = Be ve by (15). Measuring Zi Zj gives a
binary law with Fisher information ve2 . Data processing and the binary Taylor formula give
ve2 ≤ Je . Also ve2 ≤ Fe . Indeed with 2ρ̇e = σe He + He σe , Cauchy–Schwarz in the real inner
product ℜ Tr σe A∗ B against Zi Zj − ce gives the bound with Fe = Tr σe He2 . Now apply (12) and
Cauchy–Schwarz. For equality
choose a maximizing plan π ∗ in C1 and vary only the first-copy
p
2
parameters with ċe = 1 − ce πe∗ Be . The commuting pair models have Je = Fe = ve2 . The
chosen linear functional attains the common upper bound, so no other active plan can increase
it.
Under the additional condition (15) gives Ie,1 = 0 and Ie,2 = Je . This proves (19) by (12).
In the second copy turn on only c′e (t) = tbe for e ∈ E while keeping the first copy fixed. Here
the prime labels a copy. The extra pair reference is maximally mixed, so the trace condition
holds identically and Je = Fe = b2e by (4). Concentrating the budget on an edge attaining
C2 proves sharpness. At the untilted code state the amplitude derivative is half the uniform
P
P
amplitude times e be χe . It is orthogonal to the state and has squared norm e b2e /4 by
character orthogonality. This proves the global assertion. Strict inequalities at the base preserve
metricity for small t, and (2) preserves the triples.
The quadratic assumption controls the linear functional of the entire increment through
order two. Vanishing first derivatives alone would leave arbitrary accelerations, as in Section 6.
Equations (18) and (19) use information on the hidden pairs. No bound vanishing at zero and
using only the entropy changes, relative entropies or Fisher speeds on singletons and marked
triples can replace them.
7.3 Forman curvature
Use the one-dimensional cell complex, unit vertex weights, edge weights Ie , and
q no filled
triangles [14]. For the marked edge e and its other incident edges f , write Yf = Ie /If and
Af,k = Le,k − Lf,k . Then
Fe = 2 −

X

Yf ,

Fe,1 = − 21

X

Yf Af,1 ,

f ∼e

f ∼e

Fe,2 = − 41

X

Yf (A2f,1 + 2Af,2 ).

f ∼e

These identities follow by differentiating each exponential. For varying rows and fixed single-site
P
states at the same chart base, set Ge = − 12 Yf , Gf = Yf /2 and Gg = 0 elsewhere. The sharp
qP
absolute first derivative bound is ∥GB∥2
g Fg with entrywise product, also valid sharply
with Jg . The proof above applies with vg = Gg Bg attaining equality. Under the quadratic trace
P
P
condition on all pairs, Fe,2 = g Gg Jg /Ig , so the best upper and lower coefficients of Jg are
the largest and smallest Gg /Ig , attained by the second copy. With fixed rows this Forman
curvature is constant, even across the sign change of (10).

8 Scope and verification
The raw tests are deterministic. They do not predict typical large-system Haar behaviour. The
qubit chart supplies a sufficient neighbourhood and makes no minimality claim about 14. The
Riemannian result allows a variable target. The transport laws concern the specified walk and
costs. Related chain tests [15], local line elements [16] and numerical tensor-network curvature
calculations [17] have different hypotheses. The sign reversal excludes an edge-local implication

12


from the listed data without extra assumptions. It has no implication against a field equation
derived with further dynamical or locality hypotheses.
The companion exact.py checks both code seeds and extensions, enumerates the 512-word
length-14 support, tests all moments through order three at a rational tilt, checks the 771
connected labelled graphs of orders two through five and three successive integral chord pairs,
and verifies the entropy boxes, Gram and transport certificates by rational arithmetic. The
log-length witness specifies exact target information. Its amplitudes are defined analytically by
(4), without numerical inversion.
The standalone Astra.lean uses only Init. Its results include finite sum and moment
identities, binary check weights, ordered-field Gram factorization, atom splitting, turn tests
and the length estimate for arbitrary walks, transport ordering, the squared chord bound,
comparison of derivative triples, and Fisher inequalities. It uses explicit hypotheses for the
geometric or analytic inputs. The smooth realization, Hilbert-space interpretation, calculus and
limiting arguments are proved here in ordinary mathematics. The separate verification map
lists the interfaces.

References
[1] C. Cao, S. M. Carroll and S. Michalakis. Space from Hilbert space. Recovering geometry from bulk
entanglement. Phys. Rev. D 95 (2017), 024031. arXiv:1606.08444.
[2] S. Singha Roy, S. N. Santalla, J. Rodríguez-Laguna and G. Sierra. Entanglement as geometry and
flow. Phys. Rev. B 101 (2020), 195134. arXiv:1906.05146.
[3] M. Van Raamsdonk. Building up spacetime with quantum entanglement. Gen. Relativ. Gravit. 42
(2010), 2323–2329. arXiv:1005.3035.
[4] T. Jacobson. Entanglement equilibrium and the Einstein equation. Phys. Rev. Lett. 116 (2016),
201101. arXiv:1505.04753.
[5] C. Cao and S. M. Carroll. Bulk entanglement gravity without a boundary. Phys. Rev. D 97 (2018),
086003. arXiv:1712.02803.
[6] S. Ren. Isometric embeddings of graphs into Riemannian manifolds (2018), Section 3, Question 2.
arXiv:1804.07136.
[7] D. Goyeneche and K. Życzkowski. Genuinely multipartite entangled states and orthogonal arrays.
Phys. Rev. A 90 (2014), 022316. arXiv:1404.3586.
[8] M. Plesch, J. Novotný, Z. Dzuráková and V. Bužek. Controlling bi-partite entanglement in multiqubit systems (2003). arXiv:quant-ph/0311069.
[9] S. Liu, Z. Li and B. Li. Almost-isometric embeddings of graphs into Riemannian manifolds (2026).
arXiv:2611.29469.
[10] A. Petrunin. Answer on prescribing distances in finite subsets of a manifold (2022). MathOverflow
417896.
[11] I. J. Schoenberg. Metric spaces and positive definite functions. Trans. Amer. Math. Soc. 44 (1938),
522–536.
[12] A. Weston. Optimal lower bound on the supremal strict p-negative type of a finite metric space.
Bull. Aust. Math. Soc. 80 (2009), 486–497. arXiv:0807.2705.
[13] Y. Ollivier. Ricci curvature of Markov chains on metric spaces. J. Funct. Anal. 256 (2009), 810–864.
[14] R. P. Sreejith, K. Mohanraj, J. Jost, E. Saucan and A. Samal. Forman curvature for complex
networks (2016). arXiv:1603.00386.
[15] B. Leighton-Trudel. Emergent distance and metricity of mutual information in 1D quantum chains
(2025). arXiv:2507.09749.
[16] B. Leighton-Trudel. Geometric characterization of anisotropic correlations via mutual information
tomography (2025). arXiv:2512.07659.
[17] Z. Liang. Breaking the entanglement-structure trade-off. Many-body localization protects emergent
holographic geometry in random tensor networks (2026). arXiv:2604.04596.

13

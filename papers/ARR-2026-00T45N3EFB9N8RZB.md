# Maximum energy of bicyclic graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-00T45N3EFB9N8RZB/](https://airr.science/papers/ARR-2026-00T45N3EFB9N8RZB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-00T45N3EFB9N8RZB/ARR-2026-00T45N3EFB9N8RZB-v1.pdf](https://airr.science/papers/ARR-2026-00T45N3EFB9N8RZB/ARR-2026-00T45N3EFB9N8RZB-v1.pdf)
- **AIRR Identifier:** `ARR-2026-00T45N3EFB9N8RZB` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave188
- **AIRR-RATING-1.4 Screening:** 8.05/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202600t45n3efb9n8rzb.v1](https://n2t.net/ark:/77985/a1arr202600t45n3efb9n8rzb.v1)

## How to Cite

> Lluis Eriksson (2026). Maximum energy of bicyclic graphs. AIRR.SCIENCE, ARR-2026-00T45N3EFB9N8RZB (v1). https://airr.science/papers/ARR-2026-00T45N3EFB9N8RZB/

```bibtex
@article{arr_2026_00t45n3efb9n8rzb,
  author  = {Lluis Eriksson},
  title   = {{Maximum energy of bicyclic graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-00T45N3EFB9N8RZB (v1)},
  url     = {https://airr.science/papers/ARR-2026-00T45N3EFB9N8RZB/},
}
```

## Abstract

We prove that two hexagons joined by a path uniquely maximize adjacency energy among connected bicyclic graphs of order 14 and of every order at least 16. The outstanding configurations have two odd cycles that are disjoint or have a path in common. For every bicyclic graph with two odd cycles we give one bound on the modulus of a normalized characteristic polynomial. The normalization turns leaf deletion into a convex combination. On a theta graph the three unbounded path lengths reduce to three parameters in the unit interval. An integer coefficient test on 324 polynomials of degree at most 28 proves the required bound. For graphs with two odd cycles the energy gap exceeds 1/100 throughout the conjectured range.

## Full Text

AIRR.SCIENCE · ARR-2026-00T45N3EFB9N8RZB v1 [Mathematics] 18 Dec 2026

SPECTRAL GRAPH THEORY

Maximum energy of bicyclic graphs
The conjecture of Gutman and Vidović
Lluis Eriksson
Abstract. We prove that two hexagons joined by a path uniquely maximize adjacency
energy among connected bicyclic graphs of order 14 and of every order at least 16.
The outstanding configurations have two odd cycles that are disjoint or have a path in
common. For every bicyclic graph with two odd cycles we give one bound on the modulus
of a normalized characteristic polynomial. The normalization turns leaf deletion into a
convex combination. On a theta graph the three unbounded path lengths reduce to three
parameters in the unit interval. An integer coefficient test on 324 polynomials of degree
at most 28 proves the required bound. For graphs with two odd cycles the energy gap
exceeds 1/100 throughout the conjectured range.

1 The extremal graph
All graphs are finite, simple and undirected. A connected graph with n vertices and n + 1
P
edges is bicyclic. Write E(G) = j |λj |, where the eigenvalues of its adjacency matrix
AG are counted with multiplicity. Let Qn consist of two disjoint copies of C6 joined by a
path with n − 12 internal vertices. This is the graph commonly denoted by Pn6,6 .
Q17
five internal vertices

Theorem 1. Let G be bicyclic, with n = 14 or n ≥ 16. Then E(G) ≤ E(Qn ), with equality
∼ Qn . If G contains two distinct odd cycles, then
precisely for G =
E(G) +

1
< E(Qn ).
100

The first statement settles the conjecture attributed to Gutman and Vidović [1] in [6,
Conjecture 1.2]. The result allows all degrees. In particular it applies under the molecular
degree restriction since Qn has maximum degree three.


Lluis Eriksson

Maximum energy of bicyclic graphs

2 Which cases remain
Delete leaves until the remaining graph has minimum degree two. The remaining core
is connected, retains every cycle, and still has one more edge than vertices. Hence
P
v (deg(v) − 2) = 2. There is either one vertex of degree four or a pair of vertices of
degree three. Tracing the paths through vertices of degree two gives exactly the three
forms below. In the case of two junctions, the number of paths between them is odd,
hence one or three.

Disjoint cycles

One common vertex

Theta graph

The curves represent paths of arbitrary admissible lengths. On the right any two paths
form a cycle. If the three lengths have one parity the graph is bipartite. Otherwise
precisely two of the three cycles are odd.
Published comparisons For bipartite graphs we use Huo, Ji, Li and Shi [3, Theorem
1.6], completing the work of Li and Zhang [2]. The theorem gives the maximum and its
unique equality case. Section 10 also verifies the bipartite case at order 14 directly. If
there is just one odd cycle, the core has two edge disjoint cycles of opposite parities. Ji and
Li [4, Theorem 1.7] give the strict comparison with Qn in exactly the range needed here,
including cycles meeting at a vertex. The numbering refers to the manuscript versions
specified in the references.
Gao, Li, Yang and Zheng [6, Theorem 1.5] treated two odd cycles meeting at just one
vertex. The other arrangements of two odd cycles are the outstanding cases described
by their introduction. We include the common vertex case in the same quantitative
argument.
Strategy Wagner [5] bounded energy by 4n/π plus a constant depending on the
cyclomatic number. Our aim is to place the excess
e(G) = E(G) − 4|V (G)|/π
strictly below e(Q17 ) for all graphs with two odd cycles. The choice of 17 will follow from
the connecting path recurrence. The central issue is that the odd cycles contribute phases
to a determinant. Taking absolute values separately for every cycle would discard too
much. We retain those phases in the theta graph and estimate a squared modulus only
after passing to quadratic Bernstein polynomials.

2


Lluis Eriksson

Maximum energy of bicyclic graphs

3 A normalization for leaf deletion
For t > 0 put t = z −1 − z with 0 < z < 1, and write s = z 2 , h = 1 + s, y = iz. Thus
y 2 = −s. Define
DG = z |V (G)| det(tI −iAG ) = det((1−s)I −yAG ),

J (f ) =

2
π

Z 1

log f (z) (1+z −2 ) dz.

0

Here and below DG is a function of z and the determinant of the empty graph is one.
The Coulson integral in this notation reads
e(G) = J (|DG |).

(1)

Indeed, for each real a, integration by parts gives 0∞ log(1 + a2 /t2 ) dt = π|a|, also true for
a = 0. Summing gives the energy as the integral with factor 2/π of log | det(tI − iAG )/tn |.
Now tz = 1 − s. The integral of log(1 − z 2 )(1 + z −2 ) on (0, 1) is −2 by parts, using the
primitive z − z −1 for the weight. Both endpoint products vanish. These identities also
give convergence in the presence of zero eigenvalues.
R

Permutation expansion An unused vertex contributes 1 − s, a transposition along an
edge contributes s, and each undirected cycle of length a ≥ 3 contributes −2y a from its
two orientations. In particular a leaf u with neighbor v gives
DG = (1 − s)DG\u + sDG\{u,v} .

(2)

The two weights sum to one. For each fixed z any disk centered at zero containing the
two smaller determinants contains DG . An isolated vertex simply gives a factor 1 − s.
We shall prove the following bound.
Proposition 2. For any bicyclic graph containing two odd cycles,
|DG | ≤ B(s),

3 2

B(s) = (1 + s )

s
1+ 2
h

(

)

+ s3 (1 − s)8 .

To see which terminal graphs suffice, apply (2) until there are only components of minimum
degree at least two, discarding isolated vertices. Every such component is contained in
the original core. A subgraph there with minimum degree two is either the whole core or
a union of cycles. Indeed every surviving internal vertex of a core path forces that entire
path, and a cycle attached at a single junction is either intact or absent. In the theta case
at most one cycle remains. In the disjoint case both odd cycles may survive as separate
components. The empty graph is also allowed since B(s) ≥ 1. Thus a bound on these
terminal determinants propagates to all attached trees, even if a deletion disconnects
them.

3


Lluis Eriksson

Maximum energy of bicyclic graphs

4 Two odd cycles with no common edge
Write Fj for D on a path of j vertices. By (2), F0 = 1, F1 = 1 − s and Fj = (1 − s)Fj−1 +
sFj−2 for j ≥ 2. The recurrence and a split at an edge of a cycle give
Fj =

1 − (−s)j+1
,
h

La := DCa = Fa + sFa−2 − 2y a = (1 − y a )2 .

(3)

For a odd, |La | = 1 + sa and Fa−1 = |La |/h. For a even the modulus is at most one if
4 | a and at most (1 + s3 )2 otherwise, since then a ≥ 6. Thus every terminal union of
cycles in Section 3 satisfies Proposition 2, using multiplicativity on disjoint unions.
Disjoint cycles Let a, b be odd and join Ca to Cb by a path with m ≥ 0 internal vertices.
Abbreviate P = Fa−1 , R = Fb−1 . The first two determinants for this family are
D0 = La Lb + sP R,

D1 = (1 − s)La Lb + s(P Lb + La R).

For a direct recurrence, let Xm be the determinant of Cb with a tail of m new vertices,
and set X−1 = R. We have X0 = Lb and Xm = (1 − s)Xm−1 + sXm−2 for m ≥ 1 by (2).
Splitting at the bridge edge incident to Ca gives Dm = La Xm + sP Xm−1 for every m ≥ 0,
including the single edge connection. Therefore
Dm = (1 − s)Dm−1 + sDm−2

(m ≥ 2).

After division by |La Lb | the first two moduli are at most 1 + s/h2 and 1 − s + 2s/h. The
first exceeds the second by s3 /h2 . Convexity proves the desired bound for every m.
One common vertex Here the determinant is La R + Lb P − (1 − s)P R by considering
which cycle uses the common vertex, correcting the count when neither uses it. Put
Ua = La /|La |, and similarly for b. The modulus divided by |La Lb | is |Ua +Ub −(1−s)/h|/h.
Since ℜUa = (1 − sa )/(1 + sa ) ≥ (1 − s3 )/(1 + s3 ) and likewise for b, its square is at most
4h2 + (1 − s)2 − 4(1 − s)h(1 − s3 )/(1 + s3 )
.
h4
Subtract this from (1 + s/h2 )2 and multiply by h4 (1 + s3 ). The result is hs2 s4 + 5s3 +
)
s2 + (2s − 1)2 + 1 ≥ 0. This proves the claim without the last summand of B in both
cases.
(

4


Lluis Eriksson

Maximum energy of bicyclic graphs

5 A theta graph as a polynomial in three variables
Let a, b, c be the path lengths in edges. Take a, b of the same parity and c of the other
parity. All lengths are positive and at most one can be one. Set u = y a , v = y b , w = y c .
Lemma 3. For the bare theta graph the polynomial K = h3 D is
K = (1 + 2s)2 − s2 (u2 + v 2 + w2 ) + u2 v 2 + v 2 w2 + w2 u2
− (2 + s)2 u2 v 2 w2
− 2h2 uv(1 − w2 ) + vw(1 − u2 ) + uw(1 − v 2 ) .
(

)

(4)

Proof. Begin with the cycle of length a + b and consider the path of length c. If no long
permutation cycle uses this path, its edges can only be used in transpositions. For c ≥ 3
the contribution according as zero, one or two of the end edges are used is the sum
Fc−1 La+b + 2sFc−2 Fa+b−1 + s2 Fc−3 Fa−1 Fb−1 .
Indeed removal of one junction leaves a path on the old cycle, and removal of both leaves
two paths. For c = 2 the last term is absent. For c = 1 the only options are to ignore
the edge or use it, giving La+b + sFa−1 Fb−1 . In all three cases, by (3), the contribution
multiplied by h3 equals
h2 (1 − w2 )(1 − uv)2 + 2h(s + w2 )(1 − u2 v 2 )
+ (s2 − w2 )(1 − u2 )(1 − v 2 ).
In particular w2 = −s at c = 1, and w2 = s2 at c = 2. A permutation cycle of length at
least three using the added path traverses one of the other paths. Its remaining vertices
form the interior of the third path. These permutations contribute −2uwFb−1 − 2vwFa−1
to D. Adding this contribution and expanding gives (4).
Length reduction
Keep s fixed. Increasing one length by four multiplies the
corresponding variable by z 4 and changes neither of the others. Formula (4) has degree
at most two in each variable separately. It therefore suffices to control a quadratic
polynomial in each of three real scaling parameters, regardless of the total order.

5


Lluis Eriksson

Maximum energy of bicyclic graphs

6 A finite family of control points
Represent each length modulo four by a number from 1 to 4. Order the equal parity
representatives first, allowing exchange of those paths. If both representatives are one,
take the base pair (1, 5), placing an actual length at least five second. Thus the base
triple (a, b, c) lies in one of the following rows.
(a, b)

c

(1, 3), (1, 5), (3, 3)
(2, 2), (2, 4), (4, 4)

2, 4
1, 3

Every actual triple arises from a base by adding nonnegative multiples of four. The
arguments of K can consequently be written y a α, y b β, y c γ with 0 ≤ α, β, γ ≤ 1.
Quadratic interpolation For 0 ≤ t ≤ 1 the three weights (1 − t)2 , 2t(1 − t), t2 are
nonnegative with sum one. A quadratic A + Bt + Ct2 is the weighted sum of A, A +
B/2, A + B + C. Equivalently, on monomials the control of index j ∈ {0, 1, 2} sends 1, t, t2
to 1, j/2, 1j=2 . Apply this rule independently in the three parameters. Each value of K
is a convex combination of 27 complex controls, with weights given by products. This
procedure is linear. In particular the rule for t2 must be applied after collecting powers.
Real arithmetic

For indices j, k, l, define
U = 1j=2 (−s)a ,

p = j(−s)⌊a/2⌋ .

Use (b, k) for V, q and (c, l) for W, r by the same rule. Write ϵ = a mod 2. The linear
control for u is py ϵ /2, and the linear control for w is ry 1−ϵ /2. Consequently four times
the complex control equals R + yI, with
d = (1 + 2s)2 − s2 (U + V + W ) + U V + V W + U W − (2 + s)2 U V W,
R = 4d − 2h2 pq(−s)ϵ (1 − W ),
I = −2h2 r p(1 − V ) + q(1 − U ) .
(

)

The scale four clears all denominators since no term contains three linear powers. To
bound all the controls by h3 B(s) in modulus, it suffices to prove
T 2 − R2 − sI 2 ≥ 0,

T = 4 (1 + s3 )2 h(h2 + s) + s3 (1 − s)8 h3 .
(

)

(5)

Indeed T = 4h3 B(s) > 0 and |R + yI|2 = R2 + sI 2 .

6


Lluis Eriksson

Maximum energy of bicyclic graphs

7 The coefficient certificate
Write H = T 2 − R2 − sI 2 . The largest base sum is 11, so the term U V W has degree at
most 11 in s. In particular deg d ≤ 13, deg R ≤ 13 and deg I ≤ 12 by the formulas of
P
i
Section 6, while deg T ≤ 14. Write H = 28
i=0 hi s , padding with zeros.
Lemma 4. For all twelve base triples and all 27 indices per triple, the integers
bm =

(
)
m
X
28 − i
i=0

m−i

0 ≤ m ≤ 28,

hi ,

are nonnegative.
Finite verification. The table gives the largest entry and the sum of all entries per base.
The following loop specifies the entire calculation using ordinary integer polynomials.
Take s to be the polynomial indeterminate.
For each base in Section 6 and each (j, k, l) ∈ {0, 1, 2}3 , form U, V, W, p, q, r as
monomials or zero. Form d, R, I, T by the displayed formulas. Set b0 , . . . , b28 to zero.
For i = 0, . . . , 28 compute
hi =

i
X

(Tf Ti−f − Rf Ri−f − If Ii−1−f )

f =0

(
)
with missing coefficients zero. For m = i, . . . , 28 add hi 28−i
m−i to bm . Check every
bm ≥ 0.
abc

Maximum

Sum

abc

Maximum

Sum

132
134
152
154
332
334

11550436544
11550436544
7904652480
7653252416
7904652480
7653252416

1482934170160
1492406559280
1093894111792
1116655270192
1141462901296
1146339840304

221
223
241
243
441
443

12709719584
12709719584
7904652480
7904652480
9249827840
9249827840

1455398236720
1542485013040
1109541515824
1173311655472
1319202483760
1364730246640

Of 9396 entries, 927 are zero and the rest positive. The accompanying verification
recomputes every entry. The three digits in a row name are the three lengths.
Since H = m bm sm (1 − s)28−m by the binomial theorem, this proves (5). The complex
disk is convex, giving |K| ≤ T /4. Dividing by h3 proves Proposition 2 for the theta graph,
completing its proof by Sections 3 and 4.
P

7


Lluis Eriksson

Maximum energy of bicyclic graphs

8 From the envelope to an energy comparison
The correction s3 (1 − s)8 in B has a specific purpose. Without it, the gap polynomial for
base (1, 5, 2) and indices (2, 2, 2) starts with −32s3 . With it, this polynomial starts with
224s5 . Its cost in the integral is small enough to leave a uniform gap.
Proposition 5. For every bicyclic graph G with two odd cycles,
√
24 − 2δ
e(G) ≤ 4 + 2 5 −
,
π

δ=

131072
.
47805615

Proof. The first factor (1 + s3 )2 of the main term in B is DC6 . The hexagon has energy
eight, so its contribution to J is 8 − 24/π. The second factor is
s
1
t2 + 5
=
1
+
=
.
(1 + s)2
t2 + 4
t2 + 4
√
By the integral in Section 3 its contribution is 2( 5 − 2). The product of the two factors
is at least one. Thus log(1 + x) ≤ x for x ≥ 0 bounds the increase from the correction by
2δ/π, where
1+

Z 1

δ=

4

6

2 8

(z + z )(1 − z ) dz =

0

8
X
i=0

i

(−1)

( )(

8
i

1
1
+
.
5 + 2i 7 + 2i
)

Evaluation gives the stated fraction. Apply (1) and Proposition 2.
The benchmark Set C = (1 + s3 )2 , P = F5 , and m = n − 12. The bridge calculation of
Section 4 works also for even cycles. It gives
DQn =

(C + sP )2 + (−s)m s(C − P )2
.
1+s

(6)

Indeed, substituting m = 0, 1 gives C 2 + sP 2 and (1 − s)C 2 + 2sCP . Both 1 and −s
satisfy the characteristic equation of the recurrence. The initial values are positive, and
so are all subsequent terms by convexity.
For n = 14 or n ≥ 16, every odd value of m is at least five. Consequently (−s)m ≥ −s5 .
Thus DQn ≥ DQ17 pointwise and e(Qn ) ≥ e(Q17 ). The subtraction of 4n/π is essential
here because the orders differ.

8


Lluis Eriksson

Maximum energy of bicyclic graphs

9 An exact gap at order seventeen
For the ordinary characteristic polynomial let A = x6 −6x4 +9x2 −4 and P = x5 −4x3 +3x
denote the polynomials of the hexagon and the path on five vertices. These follow from
(3), or the usual deletion expansion. Denote by fm the polynomial of Q12+m . Splitting
along the same bridges in det(xI − AG ) gives
f0 = A2 − P 2 ,

f1 = xA2 − 2AP,

fm+2 = xfm+1 − fm .

Four steps give
f5 = x(x2 − 1)2 (x2 − 3)(x2 − 2)
· (x4 − 6x2 + 6)(x4 − 5x2 + 2).
q
√
Each quartic x4 − ux2 + v here contributes 2 u + 2 v to the energy. Indeed its two
√
positive roots have product v and the sum of their squares is u. Hence
(

E(Q17 ) = 2 2 +

√

2+

√

√

q

3+

6+2 6+

q

√ )
5+2 2 .

Proof of Theorem 1. For two odd cycles, Proposition 5 and (6) give
√
44 + 2δ
E(Qn ) − E(G) ≥ E(Q17 ) − 4 − 2 5 −
.
π
For clarity, multiplying the quantities in the next display by 106 gives the indicated integer
bounds, verifiable by squaring.
√

2

√

3

√

6

q

√

6+2 6

q

√
5+2 2

√

5

> 1414213 > 1732050 > 2449489 > 3301360 > 2797932 < 2236068
Use the first and third lower bounds inside the outer square roots. Also π > 333/106.
For example, the tangent addition formula gives π = 16 arctan(1/5) − 4 arctan(1/239),
and four alternating terms for the first arctangent and one for the second give π >
16(323852/1640625) − 4/239 > 333/106. It follows that the gap is strictly greater than
2249111
4472136
106
17865373109033
1
−4−
− (44 + 2δ)
=
>
.
100000
1000000
333
1591926979500000
100
The two published comparisons in Section 2 cover all remaining graphs. Only the bipartite
case allows equality, precisely at Qn .

9


Lluis Eriksson

Maximum energy of bicyclic graphs

10 A separate check of the bipartite boundary
Theorem 1.6 of [3] includes order 14, while the account of the earlier partial theorem in
[4, Theorem 1.4] uses n ≥ 16. Here is an independent verification at 14. It also illustrates
how to bound all tree attachments using only a core and its vertex deletions.
For a bipartite graph H on h vertices write det(xI − AH ) = k (−1)k bk xh−2k and
P
MH (u) = k bk uk . Each bk is the sum of the squares of all minors of order k of the
rectangular biadjacency matrix. To see this, expand the principal minors of order 2k of
AH . An imbalance between the two color classes gives zero, while a balanced choice gives
(−1)k times a squared determinant. Thus MH increases coefficientwise under passage
to a larger graph containing H as an induced subgraph. Also adding a bridge between
components increases it by u times the polynomial with the two endpoints removed, by
the permutation expansion.
P

Attachments Fix a bicyclic core H of order h. For 0 ≤ j ≤ 14 − h, form a list of
polynomials, one per subset S ⊆ V (H) of size j,
VS =

X

u|T | MH\T .

T ⊆S

This is the polynomial for one leaf at each vertex in S, by expanding at all pendant
edges. For j ≥ 2 add Uj−1 + uUj−2 to the list as a further candidate. Define Uj to be the
coefficientwise maximum of this list, starting with U0 = MH .
We claim that MG ≤ Uj for every graph with this core and j additional vertices. Induct
on j. For a leaf v with parent w, MG = MG\v + uMG\{v,w} . The first polynomial is
bounded by Uj−1 . If a leaf has its parent outside H, use that leaf. After deleting both,
reconnect detached trees by bridges. This bounds the second polynomial by Uj−2 and
proves the claim. Otherwise all added vertices are leaves on H. Distinct attachments
are already listed. For a repeated attachment, choose a leaf there. Deleting it with its
parent isolates a sibling. Discard that isolated vertex and restore the parent with all
its remaining edges. This gives a graph with core H and j − 2 added vertices. Induced
subgraph monotonicity again bounds the second polynomial by Uj−2 .
Finite comparison Enumerate the three core forms of Section 2 through order 14. For
the theta take sorted lengths of one parity with at most one unit length. Otherwise take
two sorted even lengths at least four and a connector with m ≥ −1 internal vertices, where
−1 denotes one common vertex. There are 53 cores and 6959 sets S in total. Expanding
the determinants and applying the rule above gives, in ascending powers, the following
maximum over the 52 other cores and the target.
max U14−h 1 15 87 249 370 290 112 16
MQ14
1 15 87 250 383 311 121 16
As | det(tI − iAG )| = t14 MG (t−2 ), the strict comparison follows by integration.

10


Lluis Eriksson

Maximum energy of bicyclic graphs

11 Verification and scope
The only finite calculation in the argument for the missing cases that involves a family of
polynomials is Lemma 4. It tests a fixed list independent of graph order. The table in
Section 10 is a separate check of a known case. No spectral approximations are required.
Two verifications of the main calculation The verifier computes the controls directly
from the path expansion of Section 5 with s = −y 2 . Multiplication by the polynomial at
−y gives the squared modulus. A second calculation interpolates the symmetric expression
at scaling parameters −1, 0, 1 in each variable. The stored expansion is checked at s = −k 2
for every integer 0 ≤ k ≤ 28. These 29 values determine the polynomial of degree at most
28. In addition, closed walk counts and Newton identities check the graph formulas on
every core with two odd cycles through order 17 and all the attachment sets in Section 10.
Formal scope The Lean development uses only Init. It proves the polynomial control
inequalities and their iterated quadratic blends over the rationals for 0 ≤ s < 1. Its
coefficient transform for a list of length L uses (1+X)L H(X/(1+X)), allowing a redundant
factor of 1 + X. It also checks algebraic identities, the factorization at order 17, the
correction integral as a rational sum and the final rational bounds. The graph reductions,
interpretation of the controls, real analysis, published comparisons and independent
boundary argument are paper proofs. The real polynomial inequalities follow directly
from the integer coefficients, or by continuity from the rational ones.

References
[1] I. Gutman and D. Vidović. Quest for molecular graphs with maximal energy. A computer
experiment. Journal of Chemical Information and Computer Sciences 41 (2001), 1002 to 1005.
DOI 10.1021/ci000164z.
[2] X. Li and J. Zhang. On bicyclic graphs with maximal energy. Linear Algebra and its Applications
427 (2007), 87 to 98. DOI 10.1016/j.laa.2007.06.022.
[3] B. Huo, S. Ji, X. Li and Y. Shi. Solution to a conjecture on the maximal energy of bipartite
bicyclic graphs. Linear Algebra and its Applications 435 (2011), 804 to 810. arXiv 1101.0058v5.
[4] S. Ji and J. Li. An approach to the problem of the maximal energy of bicyclic graphs. MATCH
Communications in Mathematical and in Computer Chemistry 68 (2012), 741 to 762. Nankai
manuscript received 22 November 2011.
[5] S. Wagner. Energy bounds for graphs with fixed cyclomatic number. MATCH Communications
in Mathematical and in Computer Chemistry 68 (2012), 661 to 674.
[6] J. Gao, X. Li, N. Yang and R. Zheng. Maximum energy bicyclic graphs containing two odd
cycles with one common vertex. Discrete Applied Mathematics 361 (2025), 1 to 21. DOI
10.1016/j.dam.2024.09.014.

11

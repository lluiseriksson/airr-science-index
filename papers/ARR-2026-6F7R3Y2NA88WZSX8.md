# Slow relaxation of polygon flips and branch rotations

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6F7R3Y2NA88WZSX8/](https://airr.science/papers/ARR-2026-6F7R3Y2NA88WZSX8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6F7R3Y2NA88WZSX8/ARR-2026-6F7R3Y2NA88WZSX8-v1.pdf](https://airr.science/papers/ARR-2026-6F7R3Y2NA88WZSX8/ARR-2026-6F7R3Y2NA88WZSX8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6F7R3Y2NA88WZSX8` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave172
- **AIRR-RATING-1.4 Screening:** 8.70/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266f7r3y2na88wzsx8.v1](https://n2t.net/ark:/77985/a1arr20266f7r3y2na88wzsx8.v1)

## How to Cite

> Lluis Eriksson (2026). Slow relaxation of polygon flips and branch rotations. AIRR.SCIENCE, ARR-2026-6F7R3Y2NA88WZSX8 (v1). https://airr.science/papers/ARR-2026-6F7R3Y2NA88WZSX8/

```bibtex
@article{arr_2026_6f7r3y2na88wzsx8,
  author  = {Lluis Eriksson},
  title   = {{Slow relaxation of polygon flips and branch rotations}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6F7R3Y2NA88WZSX8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6F7R3Y2NA88WZSX8/},
}
```

## Abstract

Aldous asked whether the relaxation time of the triangulation walk and of a local chain on cladograms is at most of order n^3/2. We give a negative answer for both chains. The ratio to n^3/2 grows faster than every power of n. The obstruction is visible in an ordinary observable, the depth of a leaf. We approximate depth by a sum over the branches beside its path to the root. Averaging over sizes already gives a logarithmic improvement. A recursive correction then reduces the average squared change while preserving the approximation. For scores depending only on branch size, we obtain the sharp cost constant 4(1 2).

## Full Text

AIRR.SCIENCE · ARR-2026-6F7R3Y2NA88WZSX8 v1 [Mathematics] 19 Dec 2026

PROBABILITY

/

RANDOM TREES

Slow relaxation of polygon flips
and branch rotations
Lluis Eriksson
Aldous asked whether the relaxation time of the triangulation walk and of a local
chain on cladograms is at most of order n3/2 . We give a negative answer for both
chains. The ratio to n3/2 grows faster than every power of log n. The obstruction is
visible in an ordinary observable, the depth of a leaf. We approximate depth by
a sum over the branches beside its path to the root. Averaging over sizes already
gives a logarithmic improvement. A recursive correction then reduces the average
squared change while preserving the approximation. For scores depending only on
branch size, we obtain the sharp cost constant 4(1 − log 2).

1 Main result
Write n for the number of leaves, so that the polygon has n + 1 sides. One unit of
time is one proposal as specified in Section 2. Let π denote the uniform stationary
law and 1 = λ1 ≥ λ2 ≥ · · · the eigenvalues of the transition matrix P . Write
trel = 1/(1 − λ2 ). All logarithms are natural.
Theorem 1. There is a sequence Bn with
q

log Bn ∼ 12 log n log log n
such that for both chains, with Tn = n3/2 Bn , we have
trel ≥ cTn ,
X

t

π(x) ∥P (x, ·) − π∥TV −→ 1

(1)
if t = o(Tn ).

(2)

x

For every fixed a > 0, for all sufficiently large n and 2 ≤ j ≤ Bna ,
1 − λj ≤ Cj 2 /Tn .

(3)

The constants c, C are absolute.
In particular the worst case mixing time at each fixed level in (0, 1) is Ω(Tn ).
Indeed a subsequence with a vanishing ratio would contradict (2). The coefficient
1/2 in the display for log Bn describes the lower bound. We leave the true order
open.

1


Lluis Eriksson

Polygon flips and branch rotations

The question and the proof
Aldous [1, p. 2] formulated the upper bound trel = O(n3/2 ) for each of the two
chains. His problem note is dated 2003 on his website. Cohen [2, Problem 2.3]
records the corresponding conjecture for the mixing time of polygon flips. Since
Bn /(log n)p → ∞ for every fixed p, even such a logarithmic allowance in either
bound is insufficient. Our lower bound is still n3/2+o(1) .
Molloy, Reed and Steiger [3] proved a lower bound of order n3/2 for triangulations.
On the upper side, Eppstein and Frishberg [4] obtained a bound of order n3 log3 n
for mixing. Alev, Frishberg, Sarantis and Tetali [5] used transport flows to bring
both relaxation and mixing down to n2 times powers of log n. Their introduction
states the relaxation conjecture in this normalization.
The second chain is local in the tree. Each effective move interchanges neighboring
branches, a type of move also studied in phylogenetics [6]. The chain analyzed by
Féray and Teyssier [7] instead relocates a single leaf to a uniformly chosen edge
anywhere in the tree. The distinction matters for the cost estimate below.
Why ordinary depth can be misleading. For an independently marked leaf a
rotation can change depth by one. Summing this squared change over the order of
√
n edges along a typical path and dividing by the order of n choices per step gives
√
√
energy of order 1/ n. The depth itself fluctuates on the scale n. This calculation
suggests the time scale n3/2 . But a function close to depth at that scale may have
much smaller energy.
At each fork on a path, record the tree growing off the path. Depth counts
one per tree. We replace this unit by a score on the recorded tree. Joining two
consecutive trees should preserve the sum as nearly as possible. Rotations inside
a recorded tree should also cost little. Section 3 converts both requirements into
expectations for independent random trees of unrestricted size. Sections 4 and 5
control the approximation and turn it into mixing and spectral bounds.
Two ways to read the argument. Section 6 concludes a disproof using only
the number of leaves in each tree. The essential estimate is the geometric decay of
interactions between different size scales. Sections 7 through 10 use shape as well
as size to get Theorem 1. The extra ingredient is a correction computed recursively
within each tree. Two functions in this recursion have disjoint support, so that one
can sum the squared changes over all internal edges without a growing loss.
Section 11 bounds the motion of the leaves and uses label symmetry to obtain
many more slow modes for cladograms. Section 12 shows why shape matters. At
a fixed second moment budget the best cost attainable using only size decays
logarithmically, and we compute its sharp leading constant.

2


Lluis Eriksson

Polygon flips and branch rotations

2 Two walks and one rotation
Triangulations. Fix a base edge of a convex polygon. The triangle on it gives
the first fork, and the two other sides lead to the two ordered children. Boundary
sides other than the base become leaves, in boundary order. Recursion gives a
bijection with full plane binary trees. Write AB for the tree with children A, B. A
uniform interior diagonal gives a uniform edge between forks, of which there are
n − 2. Flipping implements
(AB)C ←→ A(BC).
The walk has no extra holding step. Regard the leaf of rank i as marked, where
ranks start at zero.
Cladograms. Use rooted binary trees with distinct leaf labels, unordered children
and an extra stem above the first fork. Follow Aldous [1]. Choose uniformly one of
the 2n − 2 edges other than the stem. Detach the subtree below it and suppress
the old parent. Of the four slots adjacent to the resulting merged edge, two at each
end, choose one uniformly. Reattach by subdividing that edge, holding if the slot is
absent. The stem is eligible for subdivision. Mark a fixed label.
At a fork edge with local tree (AB)C, each alternative, (AC)B or (BC)A, has
three proposals. To get (AC)B, move A beside C, move C beside A, or move B
above the remaining pair. Conversely a present slot crosses exactly one fork edge,
above or below the old parent. These moves account for every change. Thus the
probability of a change is
6(n − 2)
.
(4)
αn =
8(n − 1)
Given a change the edge and the alternative are uniform. Both walks are reversible
by symmetry. Rotations connect all plane shapes by successive reductions to a
comb. In the labeled case they also allow any adjacent pair of labels to be made
siblings, reordered in a plane representation, and the rotations reversed. This gives
connectivity.
Comparison. Give a uniform cladogram independent fair child orders. Every
labeled plane tree is equally likely. The shape is uniform, and the marked rank is
uniform independently of it. At a fixed fork edge the two plane orders of the lower
fork select the two alternatives equally. For a statistic independent of child orders
and depending on labels only through the mark, its mean squared increment is
therefore αn times the plane mean averaged over ranks. This comparison concerns
one step in stationarity.

3


Lluis Eriksson

Polygon flips and branch rotations

3 The cost of a path statistic
Let ν be the law of a random tree that stops at a leaf with probability 1/2 and
otherwise joins two independent copies. The generating function of the number N
of leaves satisfies P0 = (z + P02 )/2. Hence
P0 (z) = 1 −

√

1 − z,

X
1
=
uk z k ,
U (z) =
1 − P0 (z) k≥0

(
−k

uk = 4

)

2k
.
k

In particular ν is a probability law. Each tree with n leaves has probability 21−2n .
Let A, B, C be independent with law ν. For a nonnegative real function g invariant
under child exchanges put
δg (A, B) = g(A) + g(B) − g(AB),
Jg (A) =

X(

)2

g(Ae ) − g(A) ,

D(g) = Eδg (A, B)2 ,
I(g) = EJg (A).

e

Here e runs over fork edges in A and Ae is the plane rotation. Set K(g) = D(g)+I(g).
Along the path from the marked leaf to the root, list the successive sibling subtrees
P
A1 , . . . , Ad . Define Fg = dj=1 g(Aj ), so F1 = d is depth.
Lemma 2. For a uniform plane tree with n leaves and independent uniform rank,
the expectation of the sum over fork edges of squared changes of Fg equals
E[Jg (A)1|A|≤n−1 ] + E[δg (A, B)2 1|A|+|B|≤n−1 ]
,
un−1

(5)

where |A| counts leaves.
Q

Proof. A sequence of sibling trees in the marked model has weight j ν(Aj ) subject
to total size n − 1, normalized by un−1 . Indeed each sequence has 2d orientations
of the path, and the product is 2d−2(n−1) . Orientations are independent fair bits.
Summing a cost at one entry leaves two free sequences, before and after it. Their
generating function U 2 = 1/(1 − z) has every coefficient one. This gives the first
term for rotations internal to a sibling subtree. The same factor applies to a cost
on an ordered consecutive pair.
A rotation between two successive path forks merges their sibling trees when
they are on the same side, with probability 1/2. Otherwise it swaps the two, at
cost zero. A rotation joining a path fork to a sibling fork is a split. Reversing the
rotation bijects marked splits with marked merges at the same squared cost. The
two halves therefore give exactly the second term. These three types exhaust all
edges between forks.

4


Lluis Eriksson

Polygon flips and branch rotations

merge

⇄

split
X

A

B

X

A

B

Figure 1. The mark lies in X. The contribution above X changes
from g(A) + g(B) to g(AB). The highlighted path loses one fork.

4 Approximating depth
√
√
Suppose µ = Eg ≥ 1 and Eg 2 ≤ r. Write Y = Fg /(µ n) and H = d/ n. The
marked plane expectation satisfies
√
E(Y − H)2 ≤ 2ρ + 16 2ρ,

√
ρ = r/ n.

(6)

To see this, write w = g/µ − 1 and W (z) = E[w(A)z |A| ]. Then Ew = 0, E|w| ≤ 2,
Ew2 ≤ r. In the square of the path sum of w, equal indices contribute at most
r/un−1 by the two free sequences argument. Distinct indices contribute
2
un−1

[z n−1 ]U 3 W 2 .

Write bk = [z k ]U 3 = ki=0 ui and put bk = 0 for negative k. The increments from
index zero onwards are decreasing. Hence
P

q

0 ≤ bj − bj−l ≤ 2 min(l, n) (j ≤ n − 1, l ≥ 0),
√
√
since ui ≤ 1/ i + 1 by induction. Also un−1 ≥ 1/(2 n), by the ratio ui /ui−1 =
(2i − 1)/(2i) starting at i = 1.
More explicitly the coefficient for distinct indices is
[

]

[z n−1 ]U 3 W 2 = E w(A)w(B)bn−1−|A|−|B| .
Inside this expectation subtract bn−1−|B| from bn−1−|A|−|B| using Ew(A) = 0 and
independence. Since E|w(B)| ≤ 2, the coefficient has absolute value at most
q √
q
[
]
4E |w(A)| min(|A|, n) ≤ 4 2r n.

Indeed P(N > i) = ui by (1 − P0 )/(1 − z) = U . Dividing the two contributions by
n proves (6).

5


Lluis Eriksson

Polygon flips and branch rotations

Spread at fixed rank. It is essential to retain fluctuations after fixing the mark.
For l, b ≥ 0, set pl,b = [z l ]P0b . For 1 ≤ b ≤ l, Lagrange inversion of P0 = z/(2 − P0 )
gives
(
)
2
b
b−2l 2l − b
2
≤ .
(7)
pl,b =
2l − b
l
l
To obtain the coefficient explicitly, take b/l times the coefficient of tl−b in (2 − t)−l .
The binomial probability in (7) is the chance a simple symmetric walk is at b after
2l − b steps. The sites b, b − 2, . . . down to zero or one each have at least this
probability by unimodality. There are at least b/2 such sites. The bound holds for
every b when l > 0.
For rank i, exactly i leaves lie to its left. With d0 a candidate depth, the
probability of this depth conditional on rank is
d0
d0
n X
pi,b pn−1−i,d0 −b .
2−d0
b
un−1 b=0

(

)

(8)

This splits the orientations according to the number of siblings on the left. When
√
i, n − 1 − i ≥ n/4, every depth has probability at most 128/ n. For a fixed
cladogram label the probability is pn−1,d0 /un−1 by random ordering, so the same
bound holds.
Fixing the mark. Write E(Y ) = 12 Eπ (Y (X1 ) − Y (X0 ))2 . By Lemma 2 its average
over plane ranks is at most 2K(g)n−3/2 for n ≥ 4. For sufficiently large n at least a
third of the ranks satisfy the two size restrictions above. By Markov’s inequality,
there is one such rank for which both the error in (6) and this energy are at most
eight times their respective bounds. When either average vanishes the corresponding
quantity vanishes at every rank. For cladograms the bounds already hold for any
fixed label by Section 2.
A direct test for the spectral gap. For the selected mark, any interval of
√
length 2η has H probability at most 128(2η + 1/ n). Centering the interval at Eπ H
√
and taking η = 1/1024 shows Varπ H ≥ η 2 /2 for all large n. Thus if r = o( n), the
triangle inequality for centered variables and (6) give Varπ Y ≥ η 2 /4 eventually. It
follows directly that
1 − λ2 ≤

E(Y )
≤ 64 η −2 K(g)n−3/2 .
Varπ Y

The function may depend on n. The variational principle only requires a single
test for each given state space. In particular any family with this second moment
condition and K(g) → 0 contradicts the relaxation conjecture.

6


Lluis Eriksson

Polygon flips and branch rotations

5 From approximation to slow mixing
We record the exact input needed for the spectral argument. Suppose that a
sequence of functions g as in Section 4 satisfies, for some B = Bn → ∞,
K(g) = O(1/B),

√
r/ n = o(B −a ) for every fixed a > 0.

(9)

Take the mark just selected and put T = n3/2 B. We have E(Y ) ≤ C/T and
Eπ (Y − H)2 = o(B −a ) for all such a. For each interval L of length η,
(
√ )
Pπ (Y ∈ L) ≤ 128 3η + 1/ n + η −2 Eπ (Y − H)2 .

(10)

This follows by enlarging the interval by η at each end and counting possible depths.
Total variation. In stationarity, the spectral theorem and 1 − xt ≤ t(1 − x) for
x ∈ [−1, 1] give
Eπ (Y (Xt ) − Y (X0 ))2 ≤ 2tE(Y ).
For t = o(T ) the two values are within fixed η > 0 with probability tending to one.
For independent stationary samples this event has probability at most 768η + o(1)
by (10). The total variation distance between these two joint laws is the left side
of (2). Let η decrease to zero. The same spectral estimate and the approximation
show that the normalized depth at the chosen mark changes by o(1) in mean square
at these times.
Many eigenvalues. Fix a > 0 and 2 ≤ j ≤ B a . Divide the line at the lower
quantiles qi of Y of orders i/(8j) for 1 ≤ i < 8j. By (10), any interval of length
ℓ = 1/(10000j) has mass strictly less than 1/(8j) for all sufficiently large n, uniformly
in j. Thus successive quantiles are separated by at least ℓ. Each of the 2j closed
intervals [q4k+1 , q4k+2 ], 0 ≤ k < 2j, has mass at least 1/(8j).
Take functions equal to one on these intervals, decreasing linearly to zero over
distance ℓ on either side and zero elsewhere. Their supports are disjoint. At any
pair of values the sum of squared differences is at most 2ℓ−2 times the squared
distance. Composing with Y gives total energy O(j 2 /T ).
At least j functions have individual energy O(j/T ). For any linear combination
of these, at most two differences are nonzero on each transition. Its energy is at
most twice the sum of the individual energies weighted by squared coefficients. Its
squared norm is at least the sum of those weights divided by 8j. The variational
principle for 1 − P gives (3), hence (1) at j = 2. This proves all conclusions with
the B of (9).

7


Lluis Eriksson

Polygon flips and branch rotations

6 A short disproof using sizes alone
For an integer R ≥ 1 put
hR (A) = min{|A|/R, R},

tR (A, B) = δhR (A, B).

Then 1 ≤ EhR ≤ 2. The upper bound follows from the tail sum in Section 4. For
the lower bound use
(
)
hR ≥ R 1 − (1 − R−2 )N
and evaluate P0 . Also Eh2R ≤ 2R. Conditioning on the first fork gives EtR = 1/R,
since 2EhR = hR (leaf) + EhR (AB). The cap satisfies
0 ≤ tR (A, B) ≤ hR (A)hR (B)/R.

(11)

Indeed, writing x = hR (A)/R and y = hR (B)/R, this is (x + y − 1)+ ≤ xy on the
unit square.
Average hR over R = L, 2L, . . . , 2m−1 L to obtain h, and write t = δh . For R ≤ S,
independence and (11) give
E[tR tS ] ≤ (EhR hS )2 /(RS) ≤ 4R/S.
Each row of this geometric bound sums to at most 12. With R∗ = 2m−1 L,
Et2 ≤ 12/m,

Et ≤ 1/L,

Eh2 ≤ 2R∗ ,

I(h) = 0.

(12)

Take L = 1 and m = ⌊(log n)/(4 log 2)⌋. These estimates give (9) for g = h,
B = log n. In particular the two conjectured bounds already fail by a logarithmic
2
factor.
For intuition, if 1 ≤ |A|
q
q ≤ R∗ , the unnormalized sum mh(A) is comparable to
|A|. Split the sum at R = |A|, so each side is a geometric progression dominated
by the term nearest that scale. Section 12 makes this square root heuristic precise.
The role of the two costs. The logarithm in this argument comes entirely from
spreading the merge cost over many scales. The score is constant on each rotation
graph of a given size. To improve the bound we will trade some internal variation
for a more accurate approximation to additivity. The issue is that a large sibling
tree can contain many edges, each contributing to I. One needs to bound their
total contribution even under a law with infinite expected tree size.

8


Lluis Eriksson

Polygon flips and branch rotations

7 Correcting the merge cost
The sum of the local discrepancies is unchanged when we regroup two successive
mergers of three trees. Indeed, cancellation gives
t(A, B) + t(AB, C) = t(B, C) + t(A, BC).

(13)

One could restore every discrepancy throughout a tree by adding them all to h.
The result would be proportional to the number of leaves and would have infinite
mean under ν. Instead we attenuate the contribution of a descendant by factors
computed on its siblings. The previous approximation to depth supplies the factors.
Proposition 3. Let m ≥ 16 be an integer and 0 < e ≤ 1/m, with 1/e and r positive
integers. Suppose a nonnegative function g invariant under child exchanges satisfies
1 ≤ Eg ≤ 3,

Eg 2 ≤ r,

K(g) ≤ e.

There is such a function G satisfying
1 ≤ EG ≤ 3,

EG2 ≤ 2m+2 r/e2 ,

K(G) ≤ 3488e/m.

Construction. Put s = r/e and L = s/e. Take h, t from (12) at this L, m. For
the factor u and the correction v set
q(A) = 1 − hL (A)/L,
v(leaf) = 0,

(

)

u(A) = q(A) 1 − g(A)/s

+

,

v(AB) = t(A, B) + u(B)v(A) + u(A)v(B).

(14)
(15)

Use G = h + v. All these functions are nonnegative and invariant under exchanges
of children. The function v vanishes for trees of size at most L2 , by induction since
every cap there is linear. The function q vanishes at and above that size. Therefore
u(A)v(A) = 0 for every A.

(16)

The correction cancels the leading merge discrepancy exactly,
δG (A, B) = (1 − u(B))v(A) + (1 − u(A))v(B).

(17)

Identity (16) will be needed to control the cost inside a tree. The use of a separate
factor q ensures it even for a very irregular input g.

9


Lluis Eriksson

Polygon flips and branch rotations

8 Estimates for the correction
The attenuation factor. Let γ = 1 − Eu2 . Since min(1, x) ≥ x − x2 /4 for x ≥ 0,
γ ≥ 1 − Eu ≥ 1/s − r/(4s2 ) ≥ 1/(2s).

(18)

Writing p = sE(1 − u)2 , we have
(

)

p ≤ 2s 2/L + r/s2 = 6e
by 1 − u ≤ hL /L + g/s. Rotations leave q fixed and the positive part is Lipschitz
with constant one, so s2 I(u) ≤ I(g) ≤ e.
We also need the error in using u multiplicatively. For f (x) = (1 − x)+ and
x, y ≥ 0 we have 0 ≤ f (x)f (y) − f (x + y) ≤ xy by (11) in normalized variables.
Thus
|u(AB) − u(A)u(B)| ≤

hL (A)hL (B) |δg (A, B)| g(A)g(B)
+
+
.
L2
s
s2

Indeed apply the product estimate to q using x = |A|/L2 , y = |B|/L2 and the
sharper upper bound min(1, x) min(1, y). For the other factor first replace g(AB)
by g(A) + g(B), then apply the same estimate. By independence,
)2

(

du := s2 E u(AB) − u(A)u(B)

(

)

≤ 3 4s2 /L2 + e + r2 /s2 ≤ 18e.

(19)

Moments. Let M = Ev and V = Ev 2 . Conditioning on the first fork in (15) gives
γV = 21 Et2 + 2E[t(A, B)u(B)v(A)].

(1 − Eu)M = 12 Et,

The cross product of the two inherited terms vanishes by (16). For the remaining
product use t(A, B) ≤ h(B), since h increases with size. Hence
M ≤ s/L = e,

V /s ≤ Et2 + 4M ≤ 16/m.

(20)

These bounds hold without any prior assumption of integrability. First restrict
v and its square in the expectations to trees of size at most N0 . On a fork the
restriction implies both children obey it. Dropping the joint restriction and keeping
it on each occurrence of v gives the same upper inequalities with truncated moments,
since all terms are nonnegative. Now pass to the limit. In particular
1 ≤ EG ≤ 2 + e,

EG2 ≤ 4R∗ + 2s ≤ 8R∗ = 2m+2 r/e2 .

Write w = V /s. By (17) and independence,
D(G) ≤ 4pw ≤ 24e w.

(21)

10


Lluis Eriksson

Polygon flips and branch rotations

9 Rotations inside a branch
Here the correction incurs a cost that is absent for a function of size alone. At a
rotation at the root, put ∆ = v((AB)C) − v(A(BC)). Expand (15) twice and use
(13). The two coefficients of v(B) agree. This gives
∆ = (u(C) − 1)t(A, B) + (1 − u(A))t(B, C)
(

)

(

)

+ u(C)u(B) − u(BC) v(A)

(22)

+ u(AB) − u(A)u(B) v(C).
Each product on the right involves disjoint independent subtrees. Using the square
of a sum bound with factor four and writing c0 = Et2 ,
sE∆2 ≤ 8(pc0 + du w) ≤ 8 · 24 · 16 e/m.

(23)

For an edge strictly within the left subtree, let ∇ denote the difference after
rotating that edge in A. The size terms in (15) do not change, whence
∇v(AB) = u(B)∇v(A) + v(B)∇u(A).
At most one term is nonzero. Thus
(∇v(AB))2 = u(B)2 (∇v(A))2 + v(B)2 (∇u(A))2 .

(24)

A constant greater than one on the first term could prevent absorption of the
inherited energy. This is the reason for requiring the exact support identity.
The expected sum of squared differences at the root is 12 E∆2 . Indeed the root
and its left child are both forks with probability 1/4 and the right child gives the
same contribution by symmetry. A tree with two fork children contributes once for
each edge. Summing (24) on the two sides, with root fork probability 1/2, gives
I(v) = 12 E∆2 + (Eu2 )I(v) + V I(u).
As before, first restrict the sum to trees of bounded size. Bound the root terms by
their full expectations, and on the right keep the restriction only on the subtree
being rotated. The resulting inequality gives a uniform bound, justifying passage
to the displayed identity. Since I(G) = I(v), we obtain
I(G) ≤ sE∆2 + 2w s2 I(u) ≤ 194 · 16 e/m,
K(G) ≤ (194 + 24) · 16 e/m = 3488 e/m.
This completes the proof of Proposition 3.

□

11


Lluis Eriksson

Polygon flips and branch rotations

10 Iteration
Start with the size average of Section 6 with L = 1 and m = 98304. For k ≥ 0 use
b∗k = 8192(k + 1)!,

mk = 4096(k + 2),

r0 = 298304 ,

rk+1 = 2mk +2 (b∗k )2 rk .

The initial g0 satisfies K(g0 ) ≤ 12/98304 = 1/b∗0 and Eg02 ≤ r0 . Since b∗k ≥ mk ,
Proposition 3 with e = 1/b∗k gives by induction a nonnegative symmetric function
gk at every stage with
Egk2 ≤ rk ,

1 ≤ Egk ≤ 3,

K(gk ) ≤ 1/b∗k .

Here the last step uses 3488/mk ≤ 1/(k + 2). These parameters are large. Their
purpose is to keep the estimates elementary and independent of the number of
steps.
For clarity, the first few stages are shown here. Take j maximal with 2j dividing
rk . Each step multiplies the permitted second moment by 2mk +2 (b∗k )2 . The factorial
improves the energy estimate while mk itself grows only linearly.
k

mk

b∗k

j

rk /2j

0
1
2
3

8192
12288
16384
20480

8192
16384
49152
196608

98304
106524
118842
135256

1
1
1
9

By summing logarithms or comparing sums with integrals,
log b∗k = k log k + O(k),
log rk = 2

X

log b∗i + O(k 2 ) = k 2 log k + O(k 2 ).

i<k

For sufficiently large n choose the largest k with
log rk ≤ 21 log n − (log n)3/4 .
Such k tends to infinity. Successive logarithms of rk have ratio tending to one.
Hence k 2 log k ∼ 21 log n and log k ∼ 12 log log n. Taking Bn = b∗k gives
log Bn ∼

q

( 12 log n)( 21 log log n).

The reserved term (log n)3/4 dominates every fixed multiple of log Bn . Thus (9)
holds, completing the proof of Theorem 1.
□

12


Lluis Eriksson

Polygon flips and branch rotations

11 What the leaf remembers
The arguments yield a statement about the original depth that does not require
selecting one distinguished rank. Let X0 have law π. For a leaf i let di (Xt ) count
the forks on the path from that leaf to the top at time t. Use boundary order in
the plane case and labels for cladograms. The stem itself does not contribute.
Proposition 4. For every fixed a > 0, uniformly in integers t ≥ 0,
)2
1 X (
E
d
(X
)
−
d
(X
)
≤ 12 t/Tn + o(Bn−a ).
π
i
t
i
0
n2 i

Proof. Use a uniform independent mark, retained during the evolution. Conditional
on it, the stationary spectral bound in Section 5 applies. Averaging over marks
gives E(Y (Xt ) − Y (X0 ))2 ≤ 4t/Tn by (5) and (4). The two errors in replacing Y
by H have the bound (6) by stationarity. Bound the square of the sum by three
times the sum of squares.
This conclusion also holds, with the same right side, for the squared displacement
of the mean depth divided by n, by convexity. In the polygon model one may
average further over choices of the base side. In particular the distance in the dual
√
tree between two uniformly chosen distinct boundary leaves, divided by n, has
vanishing mean square displacement on every time scale o(Tn ). Their distance in
edges is the depth relative to the first side plus one.
The scale of the effect. One can check that the displacement bound concerns a
genuinely fluctuating quantity without using a limit theorem for random trees. For
an independent uniform mark the first and second factorial moments of depth are
obtained by marking one and two entries in a sequence. With l = n − 1 they are
Ed =

[z l ]P0 U 2
1
=
− 1,
ul
ul

Ed(d − 1) =

2[z l ]P02 U 3
4
= 4(l + 1) − .
ul
ul

In particular Var(d)/n → 4 − π. For the same mark observed in two independent
states there is also a lower bound of order n on the mean squared difference. Indeed,
for central ranks the small interval bound of Section 4 holds uniformly, and those
ranks have positive density. It holds for every label on cladograms.

13


Lluis Eriksson

Polygon flips and branch rotations

Extra slow modes from labels. The symmetry of cladograms gives a stronger
spectral conclusion than the one common to both walks. Fix a > 0. For every
sufficiently large n and 1 ≤ k ≤ Bna ,
(

⌊n/2⌋
j =1+
k

)

=⇒

1 − λj ≤ Ck 3 /Tn .

(25)

For instance k = ⌊Bn1/4 ⌋ yields more than any fixed power of n eigenvalues within
o(n−3/2 ) of one.
To prove this, take two distinct marked labels and orient the tree uniformly.
Their paths have a common segment and two separate segments. Ignoring the
fork of separation, the three lists of siblings have joint generating function U 3 for
the remaining n − 2 leaves. Indeed each successive fork on a segment gives two
orientations and the separating fork gives one extra factor two, constant across lists.
The weights of the sibling trees therefore multiply as in Lemma 2. For signed depth
difference h the numerator series is
U

X

P0b+c .

b,c≥0
b−c=h

The exponents b + c are distinct for fixed h, so this is bounded coefficientwise by U 2 .
√
Thus each difference has probability at most 1/((2n − 3)un−2 ) ≤ 2/ n for n ≥ 3,
using [z j ]U 3 = (2j + 1)uj .
Pair up the labels disjointly and take any k of the pairs. For each, use the
difference zi of the two normalized scores Y from Section 5, in a fixed order. With
τ = 1/(100k), put
(
)
f=

Y
i

sgn zi min{1, min |zi |/τ }.
i

√
The event |zi | < τ has probability at most 12τ + 2/ n + o(1/k) by the difference
bound and (6), allowing error τ at either label. Hence Ef 2 ≥ 1/2 by a union bound.
The function is 1/τ Lipschitz in the maximum norm. If a sign changes, the two
magnitudes together are bounded by the change of that coordinate divided by τ .
P
Consequently E(f ) ≤ τ −2 i E(zi ) = O(k 3 /Tn ).
Transposing the two labels of a pair changes the sign exactly for functions using
it. This symmetry preserves both the inner product and the energy form. Functions
from distinct subsets are thus orthogonal for both forms, and each is orthogonal to
constants. Including the constant function and applying the variational principle
proves (25).

14


Lluis Eriksson

Polygon flips and branch rotations

12 The sharp cost for functions of size
We now explain why the estimate of Section 6 is sharp within a class of scores. This
section is independent of the proof of Theorem 1. For r ≥ 1 let d(r) be the infimum
of K(g) over nonnegative functions of the number of leaves alone with Eg = 1 and
Eg 2 ≤ r. Here I(g) = 0. This variational problem uses the unrestricted law ν in
Section 3.
Theorem 5. We have lim (log r)d(r) = 4(1 − log 2).
r→∞

√
Write pk = P(N = k) = uk−1 /(2k) ∼ ck −3/2 with c = 1/(2 π) by Stirling’s
formula. Set
q
q
√
X
a(i, j) = i + j − i + j,
SM =
pi pj a(i, j)2 .
i+j≤M

Then 0 ≤ a(i, j) ≤

q

min(i, j) and

SM ∼ c2 Q log M,

Q=

a(x, 1 − x)2
dx = 8(1 − log 2).
0 [x(1 − x)]3/2

Z 1

(26)

Indeed, k times the sum over i+j = k tends to c2 Q by a Riemann sum. The
√ part with
P
√
i ≤ ηk, 0 < η < 1/2, is bounded after multiplication by k by C i≤ηk 1/ ki ≤ C ′ η,
and similarly at the other end. To evaluate the integral, set x = sin2 θ, then
t = tan(θ/2). Rationalizing the numerator gives
Q=8

Z π/2
0

Z 1
dθ
1 + t2
=
4
dt.
(1 + sin θ + cos θ)2
0 (1 + t)2
q

Attainment to first order. Take fk = min(k, M ). Its mean is asymptotic
√
to c log M and its second moment is O( M ). On i + j > M , monotonicity and
subadditivity give
q
0 ≤ fi + fj − fi+j ≤ min(i, j, M ).
At least one index exceeds M/2. By independence the part of D(f ) outside the
triangle is bounded by
2P(N > M/2)E min(N, M ) = O(1).
Thus D(f ) = SM + O(1). For M = ⌊r2 ⌋, normalizing by the mean gives an
admissible score for large r and proves the upper bound Q/2.

15


Lluis Eriksson

Polygon flips and branch rotations

The dual coefficients. For each M define the finite pairing
X

LM (g) =

pi pj a(i, j)(gi + gj − gi+j ).

i+j≤M

For fixed k the coefficient of pk gk tends as M increases to
βk = 2

X

pi a(k, i) −

i≥1

k−1
X

pi pk−i
a(k − i, i).
pk
i=1

We claim that βk has a finite limit. In the second sum pair i with k − i, retaining
i < k/2 with factor two. A possible middle term is O(1/k). For 1 ≤ i < k/2 we
have
pk−i
= 1 + O(i/k),
|a(k, i) − a(k − i, i)| ≤ Ci2 k −3/2 .
pk
The first follows by multiplying pj−1 /pj = 2j/(2j − 3) and the second from the
second derivative of the square root. Thus after subtraction the part i ≤ ηk has
absolute value at most
C

X

(

)

pi i2 k −3/2 + i3/2 /k ≤ C ′ η.

i≤ηk

√
The part i > Ak for A > 1 is O(1/ A) by the tail bound. Between these cutoffs,
substituting i/k gives convergent Riemann sums by the uniform asymptotic for pj
at j ≥ ηk (splitting at 1/2). This proves the claim.
For k ≤ M the coefficient in LM is βk − RM,k where
X

RM,k = 2

pi a(k, i).

i>M −k

q

For k ≤ M/2 this is O( k/M ). For M/2 < k ≤ M it is
M
,
M −k+1
)

(

O 1 + log

√
√
√
P
using a(k, i) ≤ i up to M and M thereafter. Hence k≤M pk kRM,k = O(1)√by
summing the first bound against 1/k and the second against 2/M . Taking gk = k
in the finite pairing gives
√
X
SM =
pk k βk + O(1).
k≤M

Since

P

k≤M pk

√

k ∼ c log M , equation (26) identifies the limit of βk as cQ.

16


Lluis Eriksson

Polygon flips and branch rotations

Lower bound and rigidity. Let g vary with r. It suffices to consider admissible
families with D(g) → 0, by the upper bound. Each fixed gk tends to zero. Indeed
g1 = Eδg → 0, and each fixed discrepancy tends to zero because its pair has positive
mass. Induction using (1, k) proves the assertion. Consequently
X

pk gk βk −→ cQ

k≥1

since the nonnegative weights sum to one and escape every finite set. Put M =
⌈r2 (log r)8 ⌉. The discarded coefficients have small norm,
X

2
pk RM,k
+

k≤M

X

pk βk2 = O(M −1/2 ).

k>M

√
P
For the first half use k≤M kpk = O( M ). For the second half use pk = O(M −3/2 )
and the bounded integral of (1 + log(1/x))2 on (0, 1]. The last sum uses boundedness
√
of βk . By Cauchy and Schwarz, after weighting by g the error is O( rM −1/4 ) = o(1).
Hence
cQ + o(1) = LM (g) =

X

pi pj a(i, j)(gi + gj − gi+j ) ≤

q

SM D(g).

i+j≤M

As log M ∼ 2 log r, this proves the matching lower bound and Theorem 5.

□

There is also a necessary condition on all asymptotic optimizers. Let g attain
the limiting constant, and keep the last choice of M . Then
(
X
i,j≥1

pi pj

a(i, j)1i+j≤M
gi + gj − gi+j −
c log M

)2

= o(1/ log r).

Expanding the square proves the formula using the same three asymptotics. This
identifies the leading discrepancy in mean square, without claiming pointwise
uniqueness of the scores. By contrast, the corrected functions of Section 10, divided
by their means, have K(gk /Egk ) log rk → 0. Thus the gain from using shape can
be detected already in the auxiliary optimization, before conditioning on the size of
the full tree.
Numerical scale. The sharp coefficient lies strictly between
1.227411277760218762 and 1.227411277760218763.
For a rational check use log 2 = 2 j≥0 3−(2j+1) /(2j + 1), obtained by integrating
the geometric series for 2/(1 − x2 ) up to 1/3. After 24 terms the remainder is at
most 9/(4 · 49 · 349 ).
P

17


Lluis Eriksson

Polygon flips and branch rotations

Finite checks
As a check on the normalizations, Table 1 counts directed plane rotations and literal
branch proposals, including holds. For the last column take g = G from (15) using
(L, m, s) = (2, 2, 3), with input obtained from the constant one by (15) at (1, 2, 1).
These small scales exercise the identities and are outside the iteration in Section 10.
The column gives the numerator of (5), also computed by direct enumeration of
marked transitions.
n

Plane trees

Rotations

Branch slots

Numerator of (5)

5

14

42

3360

0

6

42

168

37800

0

7

132

660

498960

1127/2097152

8

429

2574

1035663/536870912

9

1430

10010

20355258653/4947802324992

10

4862

38896

4298632441699/633318697598976

Table 1. Branch enumeration ends at seven leaves.

The argument is independent of these checks. Accompanying Lean proofs verify
algebra over rational inputs, including (16) under its size hypotheses, (17), (22),
(24) and the combination of the scalar estimates. The probabilistic, asymptotic and
spectral arguments are proved in the text.

References
[1] D. J. Aldous. Mixing times for the branch rotation chain on cladograms (or the
triangulation walk). Berkeley open problem, 2003, pp. 1 to 3.
[2] E. Cohen. Edge flip on triangulations of a convex polygon. AIM Problem Lists,
Markov chain mixing times, Problem 2.3.
[3] M. Molloy, B. Reed and W. Steiger. On the mixing rate of the triangulation walk.
DIMACS Series in Discrete Mathematics and Theoretical Computer Science 43
(1999), 179 to 190.
[4] D. Eppstein and D. Frishberg. Improved mixing for the convex polygon
triangulation flip walk. arXiv 2207.09972, 2022.
[5] V. L. Alev, D. Frishberg, M. Sarantis and P. Tetali. Faster triangulation mixing via
transport flows. ICALP 2026, LIPIcs 374, article 12.
[6] D. A. Spade, R. Herbei and L. S. Kubatko. A note on the relaxation time of two
Markov chains on rooted phylogenetic tree spaces. Statistics and Probability Letters
84 (2014), 247 to 252.
[7] V. Féray and L. Teyssier. The Aldous chain on cladograms mixes in order n2 steps.
arXiv 2609.16955, version 2, 2026.

18

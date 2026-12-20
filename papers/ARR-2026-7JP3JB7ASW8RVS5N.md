# The sharp cost of extra updates in the Potts model

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7JP3JB7ASW8RVS5N/](https://airr.science/papers/ARR-2026-7JP3JB7ASW8RVS5N/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7JP3JB7ASW8RVS5N/ARR-2026-7JP3JB7ASW8RVS5N-v1.pdf](https://airr.science/papers/ARR-2026-7JP3JB7ASW8RVS5N/ARR-2026-7JP3JB7ASW8RVS5N-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7JP3JB7ASW8RVS5N` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave70
- **AIRR-RATING-1.4 Screening:** 7.93/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267jp3jb7asw8rvs5n.v1](https://n2t.net/ark:/77985/a1arr20267jp3jb7asw8rvs5n.v1)

## How to Cite

> Lluis Eriksson (2026). The sharp cost of extra updates in the Potts model. AIRR.SCIENCE, ARR-2026-7JP3JB7ASW8RVS5N (v1). https://airr.science/papers/ARR-2026-7JP3JB7ASW8RVS5N/

```bibtex
@article{arr_2026_7jp3jb7asw8rvs5n,
  author  = {Lluis Eriksson},
  title   = {{The sharp cost of extra updates in the Potts model}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7JP3JB7ASW8RVS5N (v1)},
  url     = {https://airr.science/papers/ARR-2026-7JP3JB7ASW8RVS5N/},
}
```

## Abstract

Start the ferromagnetic Potts model in one colour. How much further from equilibrium can a deterministic schedule leave it than a subsequence of the same schedule? For every fixed number of colours at least three and every fixed positive inverse temperature the supremum in total variation is one. On connected planar bipartite graphs of bounded degree we give two periodic schedules with different cutoff locations and compute both profiles. The deleted fraction tends to zero. The same separation holds for worst initial states. The proof uses a negative average conditional covariance of two spins given three others. We determine its sign transition in a family on six vertices and prove that this covariance cannot be negative on fewer vertices.

## Full Text

AIRR.SCIENCE · ARR-2026-7JP3JB7ASW8RVS5N v1 [Mathematics] 19 Dec 2026

The sharp cost of extra updates
in the Potts model
Lluis Eriksson

Abstract
Start the ferromagnetic Potts model in one colour. How much further from equilibrium
can a deterministic schedule leave it than a subsequence of the same schedule? For every
fixed number of colours at least three and every fixed positive inverse temperature the
supremum in total variation is one. On connected planar bipartite graphs of bounded degree
we give two periodic schedules with different cutoff locations and compute both profiles.
The deleted fraction tends to zero. The same separation holds for worst initial states. The
proof uses a negative average conditional covariance of two spins given three others. We
determine its sign transition in a family on six vertices and prove that this covariance cannot
be negative on fewer vertices.

1

Extra updates and distance to equilibrium

For a finite simple graph G, q colours and activity w ≥ 1, write
π(σ) = Z −1

Y

w1{σi =σj } .

ij∈E(G)

There is no external field. A letter v replaces the spin at v by a draw from its conditional
law given all other spins. A word W gives the transition KW by applying letters from left
to right. Write dx (W ) = ∥δx KW − π∥TV , where total variation is the supremum over events.
Write d∗ (W ) = maxx dx (W ) and let g denote the constant green state. For a subsequence V of
W , skipped letters are idle opportunities.
Peres and Winkler [6] proved dg (W ) ≤ dg (V ) for the Ising model. Holroyd [4] asked about
the ferromagnetic Potts case, also posed by Peres as AIM Problem 1.5 [5]. A public manuscript
[2] already reports a strict reversal for three colours at activity 30 on five vertices, of size about
10−8 . We reproduced its gap by exact enumeration. We study the sharp size of the effect, its
dependence on the parameters, and whether it can change the leading mixing time.
Theorem 1. For every q ≥ 3 and 1 < w < ∞,
sup

(

)

dg (W ) − dg (V ) = 1.

G, V ⊆W

This holds even on connected planar bipartite graphs with any prescribed lower bound on girth
and with degree bounded in terms of q, w and that bound. Both words can visit every vertex.
The supremum is zero for q = 2 or w = 1.

1


2

Two cutoff locations

Here is a more precise version. All limits below are for fixed q, w and girth requirement. The
size of one building block and the constants in the schedules can be large. The word in each
period is deterministic and may update a vertex more than once.
Theorem 2. Fix q ≥ 3 and w > 1. For even m tending to infinity there are graphs Gm
satisfying the restrictions of Theorem 1, of order Nm = Θ(m log m), with two periods W0 ⊂ W1 .
Each visits every vertex between one and a fixed number of times. Exactly m letters are deleted,
one per copy of a fixed graph. There are constants
Aj,g , Aj,∗ ∈ (0, ∞)

0 < λ0 < λ1 < 1,

such that for s ∈ {g, ∗} and j ∈ {0, 1}, along any integer times t = t(m) ≥ 0 with
[0, ∞],
ds (Wjt ) −→ 2Φ(Aj,s b/2) − 1.

√

m λtj → b ∈
(1)

Here Φ is the standard normal distribution function. In particular at any fixed distance in (0, 1)
the mixing time in periods is
cj log m + O(1),

cj =

1
.
2 log(1/λj )

(2)

Taking t = ⌊c log m⌋ with c0 < c < c1 gives dg (W1t ) → 1 and even d∗ (W0t ) → 0. This proves
the assertion for w > 1 of Theorem 1, since one is the trivial upper bound. At w = 1 only the
number of unvisited sites matters and for two colours we use [6]. As the period lengths have
ratio tending to one, the strict limiting ratio c1 /c0 holds also in actual updates. Monotonicity
within each word costs at most one period in passing to this clock.
Strategy. A block refresh can increase the correlation between the initial colour at one vertex
and the final colour at another. Holding first one of these vertices and then the other while
mixing the rest converts this increase into a slower decay rate. One extra letter per copy
suffices. The colour symmetry makes the slow part of the resulting operator scalar on a space
of dimension q − 1.
An independent product would already give two cutoffs by familiar product chain arguments,
compare [1]. The difficulty is to retain the effect under a fixed interaction joining the copies.
We connect them by paths of logarithmic length. Two staggered partitions of the paths give a
uniform contraction while one spin in each copy is held. This yields a uniform spectral estimate
in a Lipschitz norm for weighted Hamming distance. Finally we erase the initial data in the
middle of each path and run the dynamics backwards on densities. This step controls total
variation on the entire connected graph, including all the joining paths.

2


3

A sign change on six vertices

Use capitals for vertices and also for their random colours. For two distinct vertices Y, Z and a
disjoint set S, define
CS = P(Y = Z) − E

X

P(Y = i | S)P(Z = i | S).

i

Conditioning on S reveals the spins there. This is the expected trace of the conditional cross
covariance of the two colour indicator vectors. Refreshing everything outside S at equilibrium
changes the probability that the old Y equals the new Z by −CS .
X
A

B

activity s
activity r

Z

C

Y

S = {A, B, C}

Theorem 3. Fix q ≥ 3, r > 1. On the displayed graph there is a unique s∗ (q, r) > 1 where CS
vanishes for s ≥ 1. It is negative precisely for s > s∗ . Moreover
s∗ (3, 2) ∈ (101, 102),
s∗ (q, r) ∼ 61/4 q 3/4

(q → ∞, r fixed),

s∗ (q, r) ∼ γq r

(r → ∞, q fixed),

where γq is the positive root of (q − 2)γ 2 − (4q + 16)γ − 6(q + 1) = 0.
Why the sign reverses. Fix A = a, B = b, C = c. Given these and X, the two arms Y, Z
are independent. If the three colours differ, then as s → ∞, X is equally likely to be a or b up
to O(1/s) errors. On changing X from b to a the limiting probability vectors at Y, Z change by
r−1
(ec − eb ),
2(r + 1)

r−1
(ea − ec )
2(r + 1)

respectively. Their dot product is negative. The conditional covariance trace thus tends to
−(r − 1)2 /(16(r + 1)2 ).
The unnormalized mass of this boundary is 4(r + 1)s3 + O(s2 ). With two equal colours
it is O(s4 ) and one of X, Y, Z has equal boundary neighbours. That spin agrees with them
except with probability O(s−2 ). If it is X, use conditional independence, and otherwise use
concentration of the corresponding arm. Either way the trace is O(s−2 ). With all three equal
the mass is O(s6 ), but both arm means vary by O(s−2 ) and X disagrees with probability O(s−2 ),
giving trace O(s−6 ). This proves eventual negativity without any coefficient test.

3


3.1

An exact test for the transition

Proof of Theorem 3. Write x = s − 1, u = r − 1, h = q − 3. For fixed a, b, c let vi = s1i=a +1i=b
and form yi , zi in the same way using (b, c), (c, a). All sums here are over colours. Set
Mi =

X

yj + uyi ,

Ni =

j

X

zj + uzi .

j

Let W denote the mass of this boundary, D the mass with Y = Z, and Li , Ki the masses with
Y = i, Z = i respectively, each imposing only one constraint. Summing first over the arms gives
W =

X

vi Mi Ni ,

D=

(X

i

Li = yi

vi

i

(X

)X

yi zi + u(2 + u)

i

)

vj Nj + uvi Ni ,

Ki = zi

j

X

vi yi zi ,

i

(X

)

vj Mj + uvi Mi .

(3)

j

With a = 0 the types 000, 001, 011, 012 have multiplicities n = (1, q − 1, 2(q − 1), (q − 1)(q − 2))
P
after exchanging the two arms. Set Z0 = ni Wi over types. With subscripts now denoting
types,
Q
P
(h + 2)u2 P
i ni (Wi Di − Li · Ki ) j̸=i Wj
Q
P =
.
(4)
,
C
=
S
(h + 2)u2
Z0 j Wj
The following small integer calculation gives the sign pattern of P = i pi (h, u)xi . We specify
the loops so that the certificate can be reproduced without polynomial software. Store coefficients
by triples of exponents of (x, h, u) in that order. Add by keys and multiply by adding triples
and accumulating products. Use 1 + x for s. For every colour sum use entries 0, 1, 2 and h
times the entry at 3, including for the dot product. Start F = 0, G = 1. At each type replace
simultaneously
(
)
(F, G) ←− F W + Gn(W D − L · K)/u2 , GW .
P

Division lowers the last exponent by two with no negative exponents remaining. For descending
j = degh F, . . . , 1, add T = hj−1 [hj ]F to an initially zero P and subtract (h + 2)T from F . The
remainder is zero.
There are 1380 nonzero entries in P . The rows 0 through 15 have only positive entries and
positive constant terms. In rows 16 through 19 the constant terms are positive and the negative
terms all have h exponent 21 − i. Write pi = Bi − Di′ by separating the positive and negative
′
entries. The table gives the counts and the positive entries of Bi Di+1
− Bi+1 Di′ . No entry of
these three differences is negative.
i

#Bi

#Di′

difference count

minimum nonzero

sum

16
17
18
19

42
33
26
15

3
4
5
6

57
49
41

9
84
12

4109253168
2177704680
340492248

4


Finally p20 = −(h+1)(u+1)2 (u+2)4 and higher rows vanish. For h > 0 the three differences
imply that once a row is nonpositive the next is nonpositive. For h = 0 all rows before the last
are positive. Thus there is exactly one positive zero by the rule of signs and continuity. Direct
integer substitution in (3) gives P (100, 0, 1) > 0 > P (101, 0, 1).
For the first asymptotic, retain triples (i, j, k) of maximum 3i + 4j in P , and for the second
retain those of maximum i + k. The same map gives respectively
3i + 4j = 68
i + k = 26

(1 + u)2 (6x12 h8 − x16 h5 ),
x18 u6 (24 + 6h)u2 + (28 + 4h)xu − (1 + h)x2 .
(

)

Setting x = th3/4 or x = tu and dividing by h17 or u26 gives the corresponding limits. Bracket
the unique transition by any two positive t on either side of the positive root of the limiting
expression.

3.2

Why six vertices are needed

Proposition 4. On at most five vertices with arbitrary ferromagnetic edge activities and zero
field, CS ≥ 0. This minimum concerns the covariance mechanism only.
Proof. With no pin or one pin, expand the weight of an edge as 1 + (we − 1)1equal . Chosen
Q
edges have law proportional to q #components chosen (we − 1) and components receive independent
uniform colours. Thus with one pin A the trace is (1 − 1/q) times
P(Y ↔ Z) − P(Y ↔ A)P(Z ↔ A) ≥ 0
by positive association of the random cluster measure [3]. Indeed the conditional colour vector
at Y given the colour i at A equals uniform plus P(Y ↔ A) times the difference between ei and
uniform. Use the same expression at Z. The two connection events are increasing and their
intersection implies Y ↔ Z. Without pins simply omit the product.
Condition now on at least two pins. A direct edge Y Z of activity 1+t preserves nonnegativity.
Indeed let pi , li be the original marginal probabilities and di the diagonal masses with sum D.
After multiplication by (1 + tD)2 the trace is
D−p·l+t

X

di (1 + D − pi − li ) + t2 (D2 −

i

X

d2i ).

i

Use pi + li ≤ 1 + di . We may therefore omit this edge. With no third free spin the arms are
independent.
Otherwise there are exactly two pins and a third free spin X. Each arm has baseline weights
vk ≥ 1 equal to one outside the pinned colours. Given X = i they acquire a factor 1 + t at i,
with t ≥ 0 specific to that arm. For a change from j to i the change vector has nonnegative
entry at i, nonpositive at j, and elsewhere has entries proportional to vk (vj − vi ) with a common
nonnegative multiplier.

5


The trace is a sum over i < j of dot products of the two change vectors, weighted by
P(X = i)P(X = j) under the conditioning. Opposite strict signs off {i, j} require both i, j to
be pinned colours. Suppose the first arm favours i over j and the second favours j over i. In
P
the second vector each positive outside entry is at most the entry at i. Indeed with V = vk
the outside numerator after clearing the two denominators is t(vj − vi ) and the numerator at i
is tvi (V − vi + (1 + t)vj ). In the first vector the sum of magnitudes outside is at most the entry
at i by zero sum. Thus the product at i alone covers all losses. This proves nonnegativity for
each conditioning.

4

From the covariance to a schedule

Replace each edge of the six vertex graph by internally disjoint paths of a common even length
ℓ ≥ 2 of activity w. Put
θ=

w−1
,
w+q−1

Rℓ =

1 + (q − 1)θℓ
.
1 − θℓ

The edge transition after row normalization acts by θ on centred colours, so summing internal
spins gives ratio Rℓ between equal and distinct endpoints. Use one path for each edge of activity
r and p parallel paths for each edge of activity s. This realizes r = Rℓ and s = rp on the six
distinguished vertices. The resulting graph H is simple, planar and bipartite with girth at least
2ℓ. The vertex A may lie on the outer face.
For a word M on H write
b(M ) =

qPπ (Y0 = Zend ) − 1
,
q−1

a = b(∅).

The starting configuration here has the equilibrium law. By symmetry the channel from the old
Y to the new Z is b(M )I + (1 − b(M ))J/q with J all ones. Choose p large enough that CS < 0
and a > 0. In fact Y, Z both agree with C with probability tending to one as p grows. For
every M avoiding S,
Pπ (Y0 ̸= Zend ) ≤ π(Y ̸= C) + π(Z ̸= C).
Consequently we can and do take p such that all these b(M ) are positive. They are strictly
below one by full support and positive probability of retaining every spin.
Repeat a fixed sweep outside S, including all internal vertices. On each fibre this converges
to the conditional equilibrium since one sweep has strictly positive entries. Thus b(M ) along
complete sweeps tends to a − qCS /(q − 1) > a. Stop at the first letter that takes b above a, and
let M0 , M1 be the prefixes immediately before and after that letter. We have
0 < α0 = ab(M0 ) < α1 = ab(M1 ) < 1.

6

(5)


4.1

The ideal period and a finite example

For v = Y, Z let Qv average everything except the spin at v under equilibrium. This notation
also applies to the graph with two paths attached at A and free far ends. These paths integrate
to a constant and never enter Mj , which avoids A. Write Mj also for its operator on functions.
In chronological order the ideal period is
QY Mj QZ QY = αj QY

on centred functions.

(6)

Indeed, for any centred colour function f , QZ f (Y ) = af (Z) and QY Mj f (Z) = b(Mj )f (Y ). We
will approximate both sides of the comparison using the same single site words for the three
resets. This keeps just one extra letter per copy of H.
Proposition 5. For q = 3, w = 4 there is a graph on 50 vertices with a deterministic deletion
improving total variation by more than 3/109 from green. A single deletion on this graph can
improve it by more than 2−394 .
Proof. Take ℓ = 2, p = 7, so Rℓ = 2 and s = 128. There are 44 internal vertices and 88 edges.
Write B for exact resampling off S. Substitution in (3) gives
a=

17596447749403
,
17609486020150

b(B) =

101019888077859570402658279261940435122041336434963
.
101094739178882562876534565934044630248992457579500

In particular b(B) − a > 6/109 . Compare QY BQZ with QY QZ . Starting at green these laws
have equilibrium conditionals given Z. Their distances are exactly 2b(B)/3 and 2a/3 by the
colour channel.
Replace each displayed reset by 2360 sweeps of the free sites in any fixed order. Each sweep on
k sites puts mass at least 3−k 4−176 on every prescribed assignment, by multiplying the bounds
1/(3 · 4deg v ). The common uniform part has weight at least 2−352 . Hence each replacement
360
costs at most (1 − 2−352 )2 ≤ 2−256 in total variation, by grouping sweeps into 256 batches.
Adding the five errors gives a strict improvement above 3/109 .
Finally grow the middle word from empty one letter at a time with the outer words unchanged.
The sum of the distance increments exceeds 3/109 and there are 47 · 2360 of them. At least one
exceeds 2−394 . This is an existence bound and does not specify which step is best.
A direct proof of the sharp constant. There is a shortcut if only Theorem 1 is wanted.
Join m copies of H in a ring at their A vertices using paths of length 2m with activity w.
Use (6) simultaneously in all copies, interpreting each reset as resampling the entire graph
except the indicated m spins. After summing out the paths, the joint core weight differs from
the product by m factors 1 + O(θ2m ), uniformly. This gives total variation error O(mθ2m )
even conditional on any held colours. Middle words read only the cores. At period ends the
conditional distribution given the Y spins is exact, so only their marginal matters.
After t = O(log m) periods we may thus use m independent colour channels of contrast αjt
with error o(1), including for comparison to equilibrium. Take t so mα02t → 0 and mα12t → ∞,
possible by (5). For the first law the squared density has mean (1 + (q − 1)α02t )m → 1 under the
uniform product. For the second, the shift in the green count exceeds its standard deviation by
a diverging factor, since the shift is m(1 − 1/q)α1t and both variances are at most m. Finally
approximate each reset by the same sufficiently long sweeps in both words to error m−2 per
reset by positivity. This preserves the subsequence relation. The rest of the paper obtains
bounded visits and the profiles.

7


5

Uniform conditional mixing on a cell

A cell consists of H and two arms of length L from A. Later m such cells form a ring by adding
an edge between the right tip of each and the left tip of the next. The even number of cells
keeps the ring bipartite. All edges have activity w. The ring is planar with girth at least 2ℓ for
large L. Its maximum degree is independent of m, L.
We build a word holding v = Y or Z in each cell. Choose a large fixed integer d, and L a
positive multiple of 2d. On both arms mark two grids at distances from A given by
D0 = {d, 3d, . . . , L − d},

D1 = {2d, 4d, . . . , L}.

In phase i keep grid Di and v fixed. Group all other sites into intervals between marks and
one central block per cell containing the free core together with its adjacent arm segments.
Include end intervals in a free cell and join the two facing end intervals if connected by a free
edge. Empty intervals are omitted. Each block has at most Bd = |H| + 4d + 2 sites. Run a
fixed number J of sweeps in each block. Blocks in a phase do not interact, so their order is
immaterial. Choose identical orders on matching blocks, independent of L. Write Tv for phase
zero followed by phase one and Tv∗ for the reversed word, its equilibrium adjoint.
D0

D1

one edge

A
0

A
d

2d

3d

L

L

3d

2d

d

0

Marks on a connection when L = 4d. Labels give depth from the nearer core.

Lemma 6. We can fix d, J so that on every fibre with the held spins prescribed, either order
Tv , Tv∗ contracts expected Hamming distance under a coupling by a factor at most 1/2. This
holds on a free cell and on the ring.
Proof. It suffices by gluing couplings along a shortest Hamming path to treat one discrepancy.
The first phase has at most two affected blocks if a mark differs and at most one if a free site
differs. Consider exact conditional sampling in an affected block. Its marginal on the marks of
the next grid varies by at most Cθd in total variation as the old grid boundary changes. Here
C depends only on the fixed core and the activity.
To see this, integrate the paths between old and new marks. A segment of length k has
normalized kernel with entries
(
)
q −1 1 + θk (q1i=j − 1) .
Each boundary mark communicates with the nearest new mark through at least d edges. In the
central block with old marks at distance d and no new marks there is nothing to check. With
old marks at 2d, keep the two new marks at d and sum out the core. The two outside factors
have the displayed bound independently of the inner weight. The joining interval can contain
two adjacent new marks, still at least d from the old boundaries. Thus at most two factors
change by relative O(θd ) before normalization, proving the assertion.

8


Choose J so the conditional law in any block is approximated within η in total variation
for every initial state and boundary, in either sweep direction. There are finitely many block
types for fixed d and all their sweep matrices are positive. Couple the new marks maximally in
each affected block, then the remaining sites conditionally. The probability of any new mark
discrepancy is at most 2(Cθd + 2η). The expected number left after phase two is at most
4(1 + 2Bd ) 2(Cθd + 2η) + (2Bd + 1)2Bd η.

(7)

Indeed there are at most two new marks in each affected block, thus at most four in total.
Each discrepancy there can affect itself and two blocks. With matching boundaries on a second
phase block its two output laws are within 2η. Only blocks meeting old discrepancies need this
estimate, at most 2Bd + 1 such blocks. Choose d large and then η small so (7) is below 1/2.

5.1

Control of the reset as an operator

Work on one free cell with equilibrium πL . We shall use R repetitions of Tv for a large fixed R.
Give a site at depth k weight exp(−k/R2 ), where the depth on the core is zero. Let Lipf be
the maximum absolute difference over single spin changes divided by the weight of the changed
site. This is the Lipschitz norm for weighted Hamming distance on functions modulo constants,
which we identify with functions centred under πL . Its diameter bound gives
∥f ∥∞ ≤ DR Lipf,

DR = |H| + 2R2 ,

2

Lipf ≤ 2eL/R ∥f ∥∞ .

(8)

The first bound sums the geometric series and uses centring. Both bounds hold for complex
functions.
One application of Tv or its adjoint has a fixed propagation range D independent of R, L.
Each phase reads only a block and its boundary. In the coupling for one discrepancy there
are no output discrepancies beyond this range. Thus a change at depth k costs in expected
2
weighted distance at most exp(−k/R2 )eD/R /2 when the held spin agrees. Summing along a
shortest path on the fibre gives a contraction factor at most 2/3 for large R.
b v = T R . On a fibre, (Q
b v − Qv )f has Lipschitz constant at most (2/3)R Lipf and
Write Q
v
conditional mean zero, since each update preserves the conditional equilibrium. Its absolute
value is therefore at most DR (2/3)R Lipf on every fibre. A change at v has weight one, so twice
this bound controls that change as well. In operator norm this proves
b v − Qv
Q

Lip

b ∗ − Qv
+ Q
v

Lip

≤ 4DR (2/3)R .

(9)
2

The bounded weighted diameter is important for changes between fibres. The price eL/R in (8)
will be paid only on a fast decaying remainder.

9


6

The slow colour modes

On a free cell the two periods are
bY .
bZ Q
b Y Mj Q
Kj,L = Q

They have a common bound VR ≤ C1 R on propagation range in either time direction, with C1
fixed independently of L, R. The operators Qv have bounded Lipschitz norm independently of
R, L. Indeed couple two conditional cells arbitrarily on the core. On each arm use the same
uniform replacement with probability 1 − θ at every step and otherwise copy the parent colour.
The expected number of differences is at most |H| + 2θ/(1 − θ). The fixed words Mj and their
reversals also have uniformly bounded norm, since only core spins are read or changed. By (6)
and (9), on centred functions,
∗
∥Kj,L − αj QY ∥Lip + Kj,L
− αj QY

Lip

≤ C2 DR (2/3)R = δR .

(10)

Here the star refers to the equilibrium adjoint, a reversal since each heat bath is a conditional
expectation. The ideal adjoint has the same value.
Lemma 7. Choose a small τ > 0 with 4τ < α0 . For all sufficiently large R, uniformly in L,
each centred operator K = Kj,L has
K t = λtj,L Pj,L + Ej,L,t ,

∥Ej,L,t ∥Lip ≤ C3 τ t ,

∥Pj,L − QY ∥Lip ≤ C3 δR .

The real numbers λj,L lie in fixed disjoint closed intervals about αj inside (2τ, 1), ordered as in
(5). The adjoint satisfies the same bounds with the same eigenvalue and the adjoint projection.
Proof. On the centred space the unperturbed resolvent is (I − QY )/z + QY /(z − αj ). Use
disjoint circles about 0 and αj , of radii τ and a fixed sufficiently small radius, respectively. On
and outside both disks the norm is bounded independently of L, R. The geometric series for
the perturbed resolvent gives the same conclusion for K and an O(δR ) change on both circles.
The contour integral on the second circle gives a projection P within O(δR ) of QY , of the same
rank q − 1 since projections at distance less than one inject each range into the other.
Permuting all colours commutes with the dynamics. The restriction of P to centred functions
of Y thus identifies its range with the standard colour representation. Every commuting
endomorphism there is scalar, since extending by zero on constants gives a matrix constant on
and off the diagonal separately. Reality follows by conjugation. Integrating the resolvent times
z t on the first circle bounds the remainder. The identical argument for the reversal gives the
asserted adjoint bounds. All resolvent bounds are taken in the weighted Lipschitz norm. We
use the equilibrium inner product only to identify the adjoint, so no change of operator norm
with the cell size is involved.

10


6.1

Limits on long free arms

We give details to ensure that the constants in the profile have limits even though the state
space within each cell grows. Suppress j. For any centred colour function f put F = f (Y ).
Compare the two quantities
EπL F K n F,
K n F (σ)
for a fixed nonzero real f . As long as nVR + 2D < L, they are independent of L after identifying
the required prefixes of the arms. Indeed the free arm measures are consistent Markov extensions
and the words agree there. The first quantity is
λnL ⟨F, PL F ⟩πL + OR (τ n ),

⟨F, PL F ⟩πL = EπL F 2 + Of (DR δR ).

The leading coefficient is bounded away from zero for large fixed R. The ratio at n + 1 and n
therefore gives λL up to OR (2−n ). Taking n proportional to the shorter length shows that λL
tends exponentially to a limit λ in its interval.
Extend functions to the core with two infinite arms by ignoring later coordinates. Then
n
PL F and PL∗ F converge uniformly, with exponential error. In fact λ−n
L K F differs from PL F by
OR (2−n ) in supremum norm by (8). For two lengths use a common n proportional to the shorter
length with room for one more step. The two normalizing factors have ratio 1 + OR (n2−n )
by the preceding estimate, and the normalized functions are bounded. The reversal has the
same locality. More explicitly, adjacent lengths need no comparison of eigenvectors in different
spaces. For n such that (n + 1)VR + 2D fits inside both lengths, the common correlation ratio
approximates both eigenvalues. The mean value bound for log on their fixed interval controls
the ratio of their nth powers. This gives a uniform Cauchy estimate on the lifted functions,
with no factor depending on the larger length.
Let Fi , 1 ≤ i ≤ q − 1, be a real orthonormal basis of centred functions of Y under the
uniform colour law. Put Ui = PL Fi , Vi = PL∗ Fi , and Gij = ⟨Vi , Uj ⟩πL . Both bases are uniformly
close to (Fi ) in supremum norm, with error O(DR δR ), so G is invertible. Extend PL by zero on
constants. Its kernel relative to πL is
HL (x, y) =

X

Ui (x)(G−1 )ij Vj (y).

(11)

i,j

Indeed ⟨Vi , PL f ⟩ = ⟨Vi , f ⟩. These kernels are uniformly bounded, centred in the second variable
and converge uniformly by the preceding argument and consistency. Define
Ag = lim ∥HL (g, ·)∥2 ,
L

A∗ = lim max ∥HL (x, ·)∥2
L

x

(12)

using πL in each norm. Uniform convergence on the common extension implies both limits.
They are positive since (11) is uniformly close to q1{Y (x) = Y (y)} − 1, whose row norms are
√
q − 1. These formulas determine the constants in (1) for each choice of the fixed words.

11


7

Joining the cells without changing the profiles

In the ring use exactly the phases of Section 5 with v held simultaneously in every cell. Apply
the words Mj in all cores in a fixed order between the first and second resets. This defines
Wj . A complete period and its reversal have propagation range at most C1 R on either graph,
increasing C1 if necessary. Specifically, each phase can read one block and its boundary, while
the middle words act separately on fixed cores. The periods differ by one site per cell, and
every site is visited since the grids are disjoint and the held core vertices differ.
Choice of constants. Choose 0 < clo < chi so that all 1/(2 log(1/λ)) for λ in small fixed
closed intervals around α0 , α1 lie strictly between them. Choose τ as in Lemma 7 so small that
clo log(1/τ ) > 4. Fix K0 > 16C1 (chi + 1), increasing it so that K0 log(1/θ) > 8. Now choose R
large enough for all preceding bounds and
K0 /R < 1,

3Rclo log 2 > 4.

Use the next multiple of 2d at or above K0 R log m as L. In particular, throughout
clo log m ≤ t ≤ chi log m,

2

mDR eL/R τ t = o(1),

C1 Rt < L/8.

(13)

2

Indeed eL/R = OR (mK0 /R ) whereas τ t ≤ m−4 . The allowed length is large compared to the
distance read by time t and small enough for the spectral error. All constants are fixed before
m grows.
Lemma 8. Uniformly over initial states and times in (13), the distance to equilibrium on the
ring differs by o(1) from that for m independent free cells from the same state, each measured
against its own stationary law in the product.
Proof. Let I contain all cores and the first ⌊L/3⌋ sites of each arm. On either graph, replace
the initial point by equilibrium conditioned to agree with it on I. Indeed changing one spin
outside I cannot produce a discrepancy at a core in the given time. Apply Lemma 6 at each of
the 3Rt successive pairs of phases, using identical updates in the middle words. The coupling
can be chosen to keep all identical blocks with matching boundaries identical. For multiple
discrepancies the gluing path only changes differing sites, so the range bound still holds. The
resulting total variation error per changed spin is at most 2−3Rt , since any discrepancy costs at
least one in ordinary Hamming distance. Summing over the O(mL) sites and averaging proves
this replacement to o(1).
For I ′ containing the cores and the first ⌊L/2⌋ sites of each arm, the two equilibrium
marginals have density ratio 1 + o(1) uniformly, including on rare assignments. Integrating out
the rest of the ring gives, up to normalization, a product of m factors of the form 1+θk (q1i=j −1)
with k ≥ L between exposed tips. On the free graph these factors are one. Thus the ratio differs
from one by O(mθL ), also after further restriction to I.

12


Write E for the event fixing the assignment on I. From the new initial measure the density
after t periods is
(K ∗ )t 1E
π(E)
with the corresponding full transition and equilibrium. Both numerators are exactly the same
function of I ′ . Indeed the reversed update rules and their blocks agree throughout the region
read from I, which stays inside I ′ by (13). The denominators have ratio 1 + o(1) uniformly.
Integrating the smaller of one and the density gives the overlap with equilibrium. Both the
integrand and integrating measure are comparable within factors 1 + o(1) by the preceding
estimates. This proves the lemma, including for the spins far from the cores.

7.1

The profile

Proof of Theorem 2. Use Lemma 8. In a free cell started at xi , the law after t periods can be
replaced by the density
1 + λtL HL (xi , ·)
relative to πL at total cost o(1) over all cells. This follows by applying Lemma 7 to centred
indicators, then (8) and (13), and telescoping the products. The densities are positive for
large m by uniform boundedness. Also λtL /λt → 1 uniformly in the window by exponential
convergence.
P
Under product equilibrium put hi = HL (xi , σi ) and vm = m−1 i Eh2i . Along any
√
subsequence with vm → v and m λt → b < ∞ the log likelihood is
λtL

X
i

hi − 12 λ2t
L

X

2
2
h2i + O(mλ3t
L ) =⇒ N (−b v/2, b v).

i

Use independence, centring and uniform boundedness for the triangular array central limit
theorem and the variance bound for the squares. Zero variance gives the constant zero. Taking
√
the expectation of the bounded continuous function (1 − ex )+ gives 2Φ(b v/2) − 1 by integrating
the normal density. For green starts use v = A2g . For worst starts the largest possible vm is
the squared maximum in (12), attained by repeating one maximizing state. Subsequences and
√
monotonicity in v give A∗ . If m λt → ∞, the sum of the hi for green starts has mean shift
mλtL vm and variance O(m) under both laws, giving distance tending to one by Chebyshev.
Outside (13), comparison by contraction with the nearest times inside it proves the endpoint
limits. Fixed sufficiently large positive and negative integer offsets from ⌊cj log m⌋ bracket each
fixed distance in (0, 1) by (1), using subsequences for the rounding. This proves (2).

13


8

Scope and verification

The argument uses deterministic repeated words. It gives no censoring comparison for a
uniformly random choice of sites. The degree bound is allowed to depend on the activity. In
particular, taking w near one in the construction need not put the resulting family in a regime
where the sum of influences is small.
The sharp constant in Theorem 1 concerns arbitrary subsequences. Theorem 2 deletes a
vanishing fraction of letters and still uses a growing number of deletions. The single deletion
statement in Proposition 5 is a strict lower bound. The optimal cost of just one deletion remains
a separate question.
Finite checks. The accompanying program verify.py computes (4) in the integer polynomial
ring, checks every coefficient used in Theorem 3 and compares rational evaluations with direct
enumeration of the six spins. The table uses the normalization in (4). The eventual sign
argument, the schedule construction and the two cutoff proofs do not depend on the coefficient
table.
The Lean file Potts.lean checks the two signs at 101 and 102 and the rational comparisons
of Proposition 5 from sums over the three free spins for each of the four boundary types. It also
proves arithmetic lemmas for the row comparison, small graph estimates, channel products,
minorization and selecting a profitable step. A separate calculation retains green as the initial
colour at Y and sums all 36 configurations to compare the two marginal distances at Z. The
identification of the types, the polynomial calculation in three variables, the probabilistic
reductions and the limiting arguments are outside this formalization.

References
[1] G. Y. Chen and T. Kumagai. Cutoffs for product chains. Stochastic Processes and their
Applications 128 (2018), 3840 to 3879. arXiv 1701.06665.
[2] Anonymous. A five vertex counterexample to ferromagnetic Potts censoring. Evidence Press,
6 September 2026, candidate version 0.1.0. DOI 10.5281/zenodo.22546547.
[3] G. Grimmett. The Random Cluster Model. Grundlehren der mathematischen Wissenschaften
333, Springer, 2006.
[4] A. E. Holroyd. Some circumstances where extra updates can delay mixing. Journal of
Statistical Physics 145 (2011), 1649 to 1652. arXiv 1101.4690.
[5] Y. Peres. Censoring for the Potts model. Markov chain mixing times, American Institute of
Mathematics, 2016. Spin systems, Problem 1.5.
[6] Y. Peres and P. Winkler. Can extra updates delay mixing? Communications in Mathematical
Physics 323 (2013), 1007 to 1016. arXiv 1112.0603.

14

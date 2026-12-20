# The cutoff profile of Kac's walk on the sphere

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5Z9EVGHH3R98T9CN/](https://airr.science/papers/ARR-2026-5Z9EVGHH3R98T9CN/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5Z9EVGHH3R98T9CN/ARR-2026-5Z9EVGHH3R98T9CN-v1.pdf](https://airr.science/papers/ARR-2026-5Z9EVGHH3R98T9CN/ARR-2026-5Z9EVGHH3R98T9CN-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5Z9EVGHH3R98T9CN` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave73
- **AIRR-RATING-1.4 Screening:** 7.93/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265z9evghh3r98t9cn.v1](https://n2t.net/ark:/77985/a1arr20265z9evghh3r98t9cn.v1)

## How to Cite

> Lluis Eriksson (2026). The cutoff profile of Kac's walk on the sphere. AIRR.SCIENCE, ARR-2026-5Z9EVGHH3R98T9CN (v1). https://airr.science/papers/ARR-2026-5Z9EVGHH3R98T9CN/

```bibtex
@article{arr_2026_5z9evghh3r98t9cn,
  author  = {Lluis Eriksson},
  title   = {{The cutoff profile of Kac's walk on the sphere}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5Z9EVGHH3R98T9CN (v1)},
  url     = {https://airr.science/papers/ARR-2026-5Z9EVGHH3R98T9CN/},
}
```

## Abstract

A random plane rotation splits the energy of the selected pair. We show that at the mixing transition the total variation distance differs by o(1) from the probability that a single fragment of initial energy exceeds the equilibrium scale for the largest coordinate. This gives a profile for every convergent sequence of ranked initial energies, a variational profile for the worst start and a window of order n. The center has a negative correction of order n n to the leading time found by Jain and Mizgerd for a coordinate start. The proof couples all initial energies to one matrix of random averages and separates individual large paths from their accumulated remainder.

## Full Text

AIRR.SCIENCE · ARR-2026-5Z9EVGHH3R98T9CN v1 [Mathematics] 19 Dec 2026

The cutoff profile of Kac’s walk on the sphere
Lluis Eriksson
Abstract
A random plane rotation splits the energy of the selected pair. We show that at
the mixing transition the total variation distance differs by o(1) from the probability
that a single fragment of initial energy exceeds the equilibrium scale for the largest
coordinate. This gives a profile for every convergent sequence of ranked initial
energies, a variational profile for the worst start and a window of order n. The
center has a negative correction of order n log log n to the leading time found by
Jain and Mizgerd for a coordinate start. The proof couples all initial energies to
one matrix of random averages and separates individual large paths from their
accumulated remainder.

1

The transition

Choose a uniform unordered pair of distinct coordinates on S n−1 and rotate in its
plane through an independent uniform angle. Repeat independently. Write dn (x, t) for
the total variation distance from uniform surface measure at step t starting at x, and
dn (t) = supx dn (x, t). We use total variation in [0, 1].
Pillai asked about cutoff at the 2016 AIM workshop [1]. Pillai and Smith [2] established
the order n log n and proposed a leading constant of two. Jain and Mizgerd [3] disproved
that constant and proved cutoff from a coordinate vector. They conjectured the same
upper bound for arbitrary deterministic starts. We address the sphere question. The
walk on the rotation group is a separate problem.
For U ∼ Beta(1/2, 1/2) put
2Γ(z + 1/2)
,
m(z) = 2EU z = √
π Γ(z + 1)

λz = 2(1 − m(z)),

z
.
z>1 λz

C = min

Write p for the minimizer and set γ = 1/(2C), r = 3/(2p), L = log n. Thus C is exactly
the constant of [3]. Define
tn (s) = ⌊Cn{L − (1 + r) log L + s}⌋ .

(1)

Let W be the positive random variable defined from the minimum of a branching random
walk in Section 2. Take independent copies Wj and let B be the set of nonincreasing
sequences of nonnegative reals with sum at most one.
Theorem 1. Suppose the ranked squares of x(n) converge coordinatewise to a ∈ B. For
each real s,
(
)
lim
dn (x(n) , tn (s)) = Fa (s) := P sup aj Wj > 2(2C)r es .
n
j≥1

Moreover dn (tn (s)) → F (s) = maxa∈B Fa (s).

1


Mixing times. The maximum profile F is continuous, strictly decreasing and has
limits one and zero. Consequently, with sε the unique solution of F (sε ) = ε,
tmix (ε) = Cn{L − (1 + r) log L + sε } + o(n)

(0 < ε < 1).

(2)

Indeed, times at sε ±η bracket the mixing time by monotonicity for each fixed η > 0. Thus
the window has order exactly n between any two fixed distinct levels. The maximizing
partition need not be specified to use the formula. We do not assume that a single
coordinate is optimal.
What is detected. Write yi = x2i and rank by relabeling. At each step the two
new energies are U (yi + yk ) and (1 − U )(yi + yk ). Conditional on these energies the
two new signs can be chosen independently and uniformly. The equilibrium energies
P
have the distribution of G/ i Gi , with independent Gi ∼ χ21 . These facts follow from
polar coordinates for a Gaussian pair. Passing to energies changes the distance by at
most n(1 − 2/n)t = o(1) at (1), by refreshing all signs. In particular at equilibrium the
maximum energy is below (2 + η)L/n with probability tending to one for any η > 0, by a
union bound and the law of large numbers.
Follow one unit at a root. Each time its coordinate is selected, keep both descendants
with the specified fractions, even when two paths meet. The energy at a site is the sum
of all its path contributions, each multiplied by the initial energy at its root. Set
H = {j : yj ≥ n−1/8 },

M = max
j∈H

max

paths from j

yj (path weight)

at t = tn (s), taking zero for an empty maximum. The proof will give, for every 0 < η < 1,
P{nM > (2 + η)L} − o(1) ≤ dn (x, t) ≤ P{nM > (2 − η)L} + o(1).

(3)

The left side follows already from the maximum test. By Lemma 2 and continuity at
positive thresholds, this gives dn (x, t) = P{nM > 2L} + o(1) along any sequence with a
ranked limit, hence uniformly by subsequence extraction. One may include all roots in this
last formula. For a root outside H the expected sum of p powers of its unweighted paths
is (1 − λp /n)t by conditioning on each update. The chance of any omitted contribution
above 2L/n is therefore at most
(n/(2L))p e−λp t/n

X p

yj = O(L3/2 n−(p−1)/8 ) = o(1).

j ∈H
/

Proof of the upper comparison in outline. A second matrix evolves by replacing
two rows by a common random average. An exact identity relates individual paths in
the two matrices. After discarding small paths from the averaging matrix we prove that
their sum is nearly constant across sites. The remaining large paths occupy distinct sites.
A change of variables on the simplex then allows a comparison with independent gamma
variables having random scales. Once their largest exceptional observations are truncated,
a uniform permutation hides the changes of scale. This last assertion must allow scales
growing like log n, where the usual second moment of a gamma likelihood can be infinite.
Throughout the paper implicit bounds can depend on fixed s and on fixed exponents.
The symbols K and Kz denote finite positive constants that may change between uses.

2


2

The largest individual path

Run a binary fragmentation in continuous time. Each particle of mass w splits at rate
one into U w and (1 − U )w, independently across particles. Start with unit mass, write
X = − log w for position, and let BT be the minimum at time T . Then
E

X

e−zX = exp((m(z) − 1)T ),

T r eγT −BT =⇒ W.

(4)

The first identity follows from the generator. For the second, sample at integer times
with transformed position V = p(X − γT ). This gives the boundary case of Aïdékon
[4]. Indeed 1 − m(p) = pγ and m′ (p) = −γ, so that the mean sums of e−V and V e−V in
generation one are one and zero. The offspring count is geometric on positive integers
with parameter e−1 by the pure birth equations. The positions are bounded below over
this generation and the law is nonlattice by the event of a single split. Thus all three
integrability requirements in (1.3) and (1.4) of [4] follow from the second moment of the
count. There is no extinction.
By Theorem 1.1 there, the centered minimum min V − 32 log T converges in law to M
with
P(M ≥ x) = E exp(−c∗ D∞ ex ),
W = e−M/p ,
where c∗ > 0 and D∞ is the almost surely positive finite limit of the derivative martingale
for this skeleton. In particular W has continuous strictly increasing distribution on the
positive half line. The same proof on each mesh 1/k, with the centering expressed in T ,
gives the same limit by the integer subsequence. Monotonicity of BT between successive
mesh points and then k → ∞ give (4). Corollary 3.5 of [4], applied at ⌊T ⌋, gives
P{T r eγT −BT > v} ≤ K(1 + log v)v −p

(T ≥ 2, v ≥ 1).

(5)

Lemma 2. At time (1) and under the hypothesis of Theorem 1,
nM
=⇒ (2C)−r e−s sup aj Wj .
L
j
Proof. Give each pair a Poisson clock of rate 1/(n − 1). The ordered updates have the
required discrete law. First fix T = 2t/n + o(1). We compare the individual paths at
this time with independent trees from H. In either system discard a path and all its
descendants as soon as X > γu + L/10 at time u. This can first happen only at a split.

3


In each system the expected sum of e−p(X−γu) over all paths from one root is one and
this sum is a martingale. Dependence after paths meet does not affect the conditional
drift. Each retained path contributes at least n−p/10 . By the maximal inequality the
probability of ever retaining more than n0.43 paths up to T is at most
|H|np/10−0.43 = o(1)
using 2.41 < p < 2.42 as certified below. When k distinct sites are occupied, each splits
against empty sites at rate (n − k)/(n − 1). Choose the new site uniformly among these
empty sites. Supplement with independent clocks of rate (k − 1)/(n − 1) per site to realize
independent trees until a supplementary ring or an occupied pair ring. The total failure
rate is at most 2k 2 /(n − 1), so the probability of failure before T and the cap is o(1).
We justify the deletion for both systems. For one root, weighting every path at T by
−p(X−γT )
e
and taking expectation defines a probability on ancestral histories. Under this
probability X has independent increments with exponential moments
E∗ ehXu = exp{u(m(p − h) − m(p))}.
Indeed a single path is selected at rate one and gives two children with the same marginal
distribution of loss. Conditioning at each intermediate time gives the formula on successive
intervals by linearity, even when paths share their clocks. Equivalently the tilted jump
measure is 2E[U p 1{− log U ∈·} ]. Since −m′ (p) = γ, the exponential martingale with small
fixed h > 0 yields
P∗ {sup(Xu − γu) > L/10} ≤ exp{−hL/10 + O(h2 )T } ≤ n−c
u≤T

for some c > 0. On yj e−XT > vL/n, with fixed v > 0, the inverse weight is at most
Kv yjp L3/2 . Summing over j proves that the probability of deleting any such endpoint is
o(1).
For the independent trees ne−γT T −r /L → (2C)−r e−s . The first finitely many positive
limiting weights are eventually included. By (5) the chance of a contribution above any
P
fixed positive level from j > J is bounded by Kv j>J yj2 ≤ Kv /(J + 1) for large J. This
proves convergence at deterministic T . Finally take T = 2t/n ± n−1/4 . The two Poisson
counts bracket t with probability tending to one by Chebyshev’s inequality, and the
maximum individual weighted path is nonincreasing at every update. This proves the
assertion.
The same summable bound gives continuity of (a, s) 7→ Fa (s) in the product topology,
uniformly on compact s intervals. For a =
̸ 0 the product of the probabilities of staying
below threshold is strictly positive by the tail bound and strictly increasing in s by any
positive coordinate.

4


3

A simultaneous identity for all starts

Start independent auxiliary energies gi ∼ χ21 and run the energy updates, writing G
for their current values. Let D be the linear update product, so G = Dg and D is
independent of g. Begin A at the identity. When sites i, k are updated set
B=

Gi
,
Gi + Gk

A′i = A′k = BAi + (1 − B)Ak

using old values and row notation. Other rows stay fixed. The outgoing split uses a fresh
U . The gamma ratio B has the arcsine law and is independent of the sum. Inductively
the current Gi are independent χ21 variables, independent of the entire pair and averaging
history so far. Indeed replacing B by U restores the product law independently of the
old ratio. Thus A has the averaging dynamics of [3, Section 2.2] in every column with
the same pairs and the same ratios.
Lemma 3. For every path from j to i, denote its product of averaging factors by w and
its product of energy factors by v. Then
Gi w = gj v,
In particular, for Rj =

P

i Aij , a

j

Gi Aij = gj Dij .

(6)

= nA·j /Rj = 1 + uj , S = G/

(Dy)i = Si

X

yj aji /dj ,

j
i Gi and dj = ⟨S, a ⟩,

P

gj = Rj dj G.

(7)

j

Here and below a bar denotes the arithmetic mean.
Proof. For incoming site k and outgoing fraction f , the outgoing auxiliary mass is f
times the pair total. Multiplying by the averaging factor for k gives f Gk . This proves the
first identity by induction. Sum over paths, then over endpoints using the unit column
sums of D. All Rj are positive almost surely.
We will control the normalized columns without summing inverse moments of Rj .
P
Write P z = z − z̄1, X j = nP A·j , V (z) = ∥P z∥22 and Φb (z) = i |zi |b . For fixed δ > 0 we
use the following moment estimates of Jain and Mizgerd [3, Lemma 4.2, Proposition 4.3
and Lemma 4.5]. For a column z initialized at a unit vector,
n+2
,
2n(n − 1)
EV (zk )2 ≤ Kδ exp{−(29/32 − δ)k/n},
EV (zk ) = (1 − 1/n)ρk ,

′

ρ=1−

−b/2

E[Φb (P z ) | z] ≤ (1 − λb /n)Φb (P z) + Kb n

b/2

V (z)

(8)

.

The last estimate is for one update of any vector, 2 < b < 4 and sufficiently large n.
Appendix A gives the estimates directly.

5


4

Bounds after normalization

Interpolation in (8) gives EV (zk )b/2 ≤ Kδ e−(σb −δ)k/n with σb = (6 + 13b)/64. At t = tn (s),
uniformly in i, j,
E∥X j ∥22 = O(n0.07 ),

E∥X j ∥42 = O(n0.6 ),

EΦp (X j ) = O(L5 ),

E|Xij |2 = O(n−0.93 ).

(9)

For the third bound iterate (8) using 0.58 < min(σp , λp ). This gives
Knp e−λp t/n + Kn1+p/2 e−0.58t/n = O(Lp+3/2 ) + o(1)
since Cλp = p. For the last bound put x = P z. Before recentering a touched coordinate
has conditional mean square at most 3x2i /8 + 3V (z)/(8(n − 1)) after averaging over its
partner, since the cross term is nonpositive. Recentering subtracts (2B − 1)(xk − xl )/n
for selected sites k, l. The linear correction in the square has nonpositive expectation,
as is seen by averaging the product of this shift with Bxk + (1 − B)xl at touched
sites. Untouched sites have zero linear correction. The mean square shift is at most
2V (z)/(n2 (n − 1)). Hence
E[(P z ′ )2i | z] ≤ (1 − 5/(4n))x2i + KV (z)/n2 .
Iteration yields O(e−5t/(4n) + n−1 e−t/(2n) ) before multiplication by n2 .
Removing small column sums. Set si = j Dij , hij = Dij /si , vij = nhij − 1 and
P
Zi = Gi /si = j hij gj . Write T = ḡ = Ḡ locally. The following identity is useful precisely
because g is independent of D, whereas G is independent of A.
P

"

vij = E

)

(

Zi

1
T Xij −

X

n k

Gk Xkj

#

D .

(10)

Indeed the expression in parentheses is nT Aij − gj . Using (6), its product with Zi has
conditional mean nhij (1 + 2/n) − (1 + 2hij ) = vij .
For b = 2, p, 4, conditional Hölder in (10) costs only a constant since Zi is a convex
combination of independent gamma variables given D. In detail, for the factor Y in
parentheses, |vij |b ≤ Kb E[|Y |b | D]. Now integrate over D. Conditioning instead on A,
P
the b moment of Y is at most Kb (|Xij |b + n−1 Φb (X j )) by Jensen with weights Gk / Gl
and exchangeability. Consequently the second and p moment bounds of (9) hold for v j
too.

6


We record the fourth moment of the norm separately. Conditional Cauchy applied
coordinatewise in (10) yields
h

i

∥v j ∥22 ≤ 3E ∥T X j − 1⟨G, X j ⟩/n∥22 D .
√
Squaring and integrating gives O(n0.6 ) by (9), since E[(T + ∥G∥2 / n)4 | A] = O(1).
Moreover, conditioning on D gives
E∥Z − T 1∥22 =

2 X
E∥v j ∥22 = O(n−0.93 ).
n2 j

(11)

Lemma 4. For deterministic y at (1) we have, with probability tending to one,
max∥uj ∥22 ≤ n0.9 ,

X

j

yj ∥uj ∥22 ≤ n0.10 ,

X

j

X

yj uj ∥2 = oP (1),

(12)

j

Also
∥

yj Φp (uj ) ≤ L7 .

∥

(X
j∈H

j ∈H
/

yj uj

)
H

∥2 = oP (1).

The subscript H restricts the rows.
Proof. Put fi = T /Zi and wij = fi (1 + vij ) − 1. By (11) and T → 1 in probability,
∥f − 1∥2 = OP (n−0.465 ). Also P{maxj ∥v j ∥22 > n0.85 } = O(n−0.1 ) by the fourth moment
and a union bound. Hence maxj |w̄j | = oP (1) and
uj =

P wj
,
1 + w̄j

∥wj ∥b ≤ 2∥v j ∥b + ∥f − 1∥2

(b = 2, p)

with high probability by (6). This proves (12) by Markov’s inequality. For either subset
J of columns the cost in Euclidean norm of replacing the weighted sum of uj by that of
P
P wj is at most 2n−1/2 j∈J yj ∥wj ∥22 = oP (1) on the same event.
The columns v j sum to zero and their joint law is invariant under simultaneous
permutation of rows and columns. Thus their expected Gram matrix has constant
diagonal O(n0.07 ), and constant nonpositive off diagonal. The light sum of v j has
expected squared norm O(n0.07−1/8 ). Multiplication by f , addition of the weighted offset
f −1 and projection preserve convergence to zero. On rows H the heavy sum has expected
−0.93
squared norm
) before those operations, by Jensen. The projection correction
q O(|H|n
0.05
there is OP ( |H|/n n ). This gives the second assertion.

7


5

Separating the large paths

Set q = 5/2. In the averaging matrix follow paths from H only. At step k keep a child if
its parent was kept and its weight is at least
bk = n−1/10 exp(−2γk/n).
Since the threshold decreases, only newly split children can fail. Stop with failure on
selecting two occupied sites. Let Ek denote survival through step k. On survival write
A·j = lj + z j for j ∈ H, where lj is the sum of retained paths and z j the rest. All
retained paths are at distinct sites across all these columns. A retained parent of weight
w produces two paths of weight Bw with B arcsine, using the ratio for the occupied
parent.
Lemma 5. We have P(Et ) → 1. Uniformly for j ∈ H,
nq E[1Et Φq (P ztj )] = O(n−0.002 ).

(13)

Proof. For all paths, including those discarded, the sum of p powers divided by (1−λp /n)k
is a martingale, initially |H|. This follows by the chance 2/n of selecting a given path.
Since λp = 2pγ, each retained path contributes at least n−p/10 to the martingale. As in
Lemma 2, the cap n0.43 holds throughout with probability tending to one. The collision
probability up to the cap is O(tn0.86 /n2 ) = o(1).
Fix a column and suppress j. For expectations involving retained or discarded vectors
P
set the quantity to zero on failure. Write Jb = i lib . Then
EJb (k) ≤ e−λb k/n

(b = 2, p, 4),

EJ2 (k + 1)2 ≤ (1 − 1/n)EJ2 (k)2 +

19
EJ4 (k).
16n

For the second inequality a split before deletion adds (2B 2 − 1)w2 to J2 . The first two
moments of the coefficient are −1/4 and 19/32. For a pair causing failure the new square
is zero, bounded above by the old square plus the sum of the predicted individual changes.
Indeed the negative terms total at worst −J22 /2. This also explains why no conditioning
on future survival is involved.
Since λ4 = 29/32, iteration gives EJ2 (k)2 ≤ Ke−29k/(32n) . The bound for J2 itself has
rate 1/2. By interpolation and (8), using V (z) ≤ 2V (A·j ) + 2J2 on survival,
E[1Ek V (zk )q/2 ] ≤ Ke−0.59k/n .

8

(14)


For a surviving update of z, first apply ordinary averaging and then insert the two
discarded children, if any. Write x = P z, let x′ be the centered ordinary update, and
let d ≥ 0 be the common insertion at the selected sites i, h. The perturbation of x′ is
e = d(1i + 1h − 21/n) with 1i the coordinate vector. For any fixed δ > 0,
(

)

Φq (x′ + e) ≤ Φq (x′ ) + δ |xi |q + |xh |q + n−1 Φq (x) + Kδ dq .

(15)

In fact the increase is bounded by K k (|x′k |q−1 |ek | + |ek |q ). At the two sites |x′k | ≤
3(|xi | + |xh |). Elsewhere |x′k | ≤ |xk | + (|xi | + |xh |)/n. Young’s inequality at the two sites
and its average over all sites give (15).
On failure at the update the left side is taken as zero and the ordinary bound on
the right remains available. Given the past on survival, the expectation of dq with zero
assigned at a failed update is at most
P

(2/n)bq−p
k+1 Jp (k),
since d < bk+1 when positive and d is at most the parent weight. Put Dk = E[1Ek Φq (P zk )].
By (8), (14) and (15), taking 3δ < 0.0002 and using λq > 0.6418, we get
Dk+1 ≤ (1 − 0.6416/n)Dk + Kn−q/2 e−0.59k/n
+ Kn−1−(q−p)/10 e−2γqk/n ,

D0 = 0.

Here 2γq = q/C ≥ λq . Both geometric sums give
nq Dt ≤ Kn1+q/2 e−0.59t/n + Knq−(q−p)/10 e−0.6416t/n .
The exponents of n are at most −451/10000 and −239/62500 respectively before
logarithmic factors. This proves (13).
Why the power matters. At the critical exponent p, the unpruned estimate only
bounds a power sum by a power of log n. For q > p the insertion of a discarded child
gains n−(q−p)/10 . The loss q − Cλq is of second order at the minimizing exponent. The
explicit choice q = 5/2 makes the gain larger than this loss and still permits (14).

9


Define
b=1+

X

b∗ = 1 +

yj uj ,

j

X

y j uj ,

J = {j ∈ H : Rj ≥ L−40 }.

j∈H

The symbols b∗ and b now denote scale vectors, distinct from the scalar threshold bk in
Section 5.
Proposition 6. At step t we have, on events of probability tending to one,
b∗ = 1 +

X

yj nlj /Rj + e,

∥e∥∞ = oP (1).

(16)

j∈J

In particular mini bi , mini b∗i ≥ 1 − oP (1). For every fixed 0 < η < 1, with G as in
Lemma 3,
P{∃i : b∗i > 5/4, b∗i Gi > (2 − η/2)L} ≤ P{nM > (2 − η)L} + o(1).

(17)

Proof. Since gj = i Aij Gi , the event Rj < L−40 implies gj < L−38 or maxi Gi > L2 .
P
The marginal gamma laws give probability O(L−19 ). Thus j∈H\J yj ≤ L−12 with high
probability. By Hölder and (12) their contribution to b∗ − 1 has sup norm at most
L−12(1−1/p)+7/p = o(1).
For J the errors in (16) are the weighted centered remainders and the means of
retained paths. By (13) the expectation of the former in sup norm on survival is at most
KL40 n−0.002/q . On the cap event,
P

P j
i li

Rj

≤ n0.43−1 + L40 n0.43/2−1 ∥X j ∥2

(j ∈ J)

by summing A·j over occupied sites. The weighted sum vanishes in probability by (9).
This proves (16). Lemma 4 gives the assertion for b as well.
Conditional on the averaging history, G has its original product law. Uniformly in j,
P
gj /Rj = 1 + o(1) with high probability. Indeed this ratio is i aji Gi /n, and (12) implies
P j 2
j
0.45
. For nonnegative weights w the gamma moment
i (ai ) ≤ 2n, maxi ai ≤ 1 + n
generating function gives
(

)

P{|⟨w, G − 1⟩| > h} ≤ 2 exp −c min{h2 /∥w∥22 , h/∥w∥∞ } .

(18)

This follows by bounding the centered log moment generating function by Kz 2 ∥w∥22 for
|z|∥w∥∞ ≤ 1/4. Take h = n−1/8 and a union bound.

10


By Jensen, Φp (b∗ − 1) ≤√
L7 with high probability. There are only O(L7 ) sites with
∗
Those with bi ≤ L have negligible probability of the event in (17) by the
gamma tail. At every larger site a unique retained path in (16) gives
b∗i > 5/4.

b∗i Gi = (1 + o(1)) yj nwGi /Rj = (1 + o(1)) yj nv
uniformly with high probability by (6). This proves (17).

6

Changing the denominators

For positive scale vectors b, let νb denote the law of (bi Gi )i normalized by its sum, using
fresh independent χ21 variables. All conditional comparisons below are on averaging
histories of probability tending to one. On discarded histories we may use the equilibrium
law in place of any undefined comparator.
Lemma 7. Conditional on the averaging history, the distance in total variation between
(7) and νb tends to zero in probability.
Proof. Fix histories satisfying (12) with bi ≥ 1/2. We may also require some j with
yj > 0 to have aji > 0 at every site. In fact take the smallest index of positive weight. Its
support grows from size k to k + 1 with probability 2k(n − k)/(n(n − 1)) per step. The
P
waiting times are independent geometric variables with total expectation (n − 1) k<n 1/k
and variance O(n2 ) by splitting at n/2. Thus the column is positive with high probability.
Parametrize the interior simplex by θi = log(Si /Sn ), i < n, with θn = 0. Let
P
j
ri = Si aji /dj , Fi = j yj rij , ci = Fi /Si . To compare with νb we divide Fi by bi and
renormalize, obtaining Si′ . The map θ 7→ F is injective. Its first n − 1 components are
the gradient of
(
)
X

yj log

X j
θi

ai e

j

.

i

The Hessian quadratic form is the weighted sum of variances under rj on vectors with
last entry zero. The positive column makes it positive definite.
In log odds the map S 7→ S ′ has derivative induced modulo constants by I − Q where
j j
j yj ri rk

P

Qik =

Fi

.

Indeed log differentiation of the softmax probabilities gives this matrix before subtracting
the last output and restricting to θn = 0. The stochastic matrix Q is positive entrywise
and similar to a positive semidefinite matrix by diagonal conjugation. Thus one eigenvalue
is one and all others lie in [0, 1), with multiplicity included. Its quotient Jacobian satisfies
1 − (tr Q − 1) ≤ J =

n
Y

(1 − λk (Q)) ≤ 1.

k=2

11


We show that this Jacobian and the density ratio both converge to one under the
P
input law. By (18), maxj |dj − 1| = oP (1). Write M2 = j yj ∥uj ∥22 ≤ n0.10 . By the
Dirichlet second moment formula,
E

X

yj (dj − 1)2 =

j

2M2
,
n(n + 2)

E

X

Si yj (uji )2 = M2 /n.

ij

Since ci /bi = 1 + oP (1) uniformly, the trace is
j 2
j yj (ai )

P

tr Q = (1 + oP (1))

X

Si

bi

i

= (1 + oP (1))

(
X

Si bi +

i

P

)
j
2
j yj (ai − bi )

P
X

Si

i

bi

= 1 + oP (1).

P

Here Si bi = yj dj and variance is bounded by the squared deviation about one.
P
Put hj = 1/dj − 1, h̄y = yj hj . Subtracting a common factor leaves
ci
ei = − 1 − h̄y =
bi

j
j yj (ai − bi )hj

P

bi

,

q

∥e∥2 ≤ 2 M2

(X

yj h2j

)1/2

= OP (n−0.90 ).

j

Thus Si′ /Si = (1 + h̄y + ei )/(1 + h̄y + ⟨S, e⟩). Since ∥S∥2 = OP (n−1/2 ), with probability
tending to one
X
√
| log(Si′ /Si )| ≤ K( n + n∥S∥2 )∥e∥2 = oP (1).
i

Q

1/2

In log odds the input density is proportional to i Si , as the softmax minor has
Q
determinant i Si . For the injective map with positive Jacobian, the overlap of its image
law with the input law equals
(

E min 1, J

)

(Si′ /Si )1/2

Y

.

i

This follows by change of variables on the image and does not require surjectivity. The
expression tends to one by boundedness, proving the lemma.
We may replace b by√
b∗ by Lemma 4. Indeed for scales a, b ≥ 1/2 the affinity of two
scaled gamma laws is (2 ab/(a + b))1/2 , with deficit at most K(a − b)2 . Multiplication
of affinities and Cauchy give vanishing total variation when the Euclidean difference
vanishes. Normalization only decreases the distance. For the same reason we may set
b∗i = 1 on H. Off H its law is invariant under permutations, since each root in H stays
fixed under this relabeling.

12


7

A permutation bound with truncation

We now work with unnormalized observations. The following lemma separates the few
large scales from the many small changes. For bounded small changes the relevant
permutation estimate also follows from [3, Lemma 5.2].
Lemma 8. Let m = n − O(n1/8 ). On m sites let βi = 1 + ui ≥ 3/4, with
∥u∥22 ≤ n0.1 ,

Φp (u) ≤ L7 ,

X

ui ≤ n1/4 .

i

Apply a uniform permutation to independent βi Gi . The distance from the product law of
independent Gi is at most
P{∃i : βi > 5/4, βi Gi > (2 − η/2)L} + o(1)
uniformly for fixed 0 < η < 1.
Proof. Put I = {i : ui > 1/4} and h = (2 − η/2)L. Condition each observation in I to be
at most h. This costs at most the displayed probability. The resulting likelihood relative
to the unit scale has factors
−1/2
fi (x) = βi
exp

(

x
(1 − 1/βi )
2

)

off I. On I multiply by 1{x≤h} /P(Gi ≤ h/βi ). These factors integrate to one. For i ∈ I
√
their supremum is at most Kn1−η/4 , since P(Gi ≤ z) ≥ c min(1, z) by integration near
zero.
The second moment of the permuted likelihood is the permutation expectation of
the product of E[fi (G)fπ(i) (G)], using two independent permutations and their uniform
relative permutation. Put vi = ui off I and vi = 0 on I. For pairs off I the integral is
(1 − vi vπ(i) )−1/2 by the gamma integral. The product over those pairs is bounded above
by
)
X(
2 2
1
v
v
+
v
v
exp(Y ),
Y =
i
π(i)
i π(i) .
2
i
−12

Let J = {i : |ui | > L }. Both |J| and max |ui | are bounded by fixed powers of L,
and |I| ≤ KL7 . If an index in I meets one outside J, the latter likelihood is bounded
by exp(KL−11 ) on [0, h]. All such pairs cost 1 + o(1) together. Every remaining pair
touching I is bounded by Kn1−η/4 . It follows that the second moment is at most
h

i

(1 + o(1))Eπ eY (Kn1−η/4 )N ,

13

N = |{i ∈ J : π(i) ∈ J}|.

(19)


For z ≥ 1, the factorial moments of this intersection imply
Ez N =

|J|
X

(

(z − 1)k

k=0

) (|J|)

|J| k
( ) ≤ exp{(z − 1)|J|2 /m}.
m
k
k

Thus the second factor in (19) tends to one in Lb for some fixed b > 1 with b(1 − η/4) < 1.
We include the exponential estimate for the first factor. For bounded vectors a, d,
P
reveal π(i) in decreasing order of |ai |. For Z = i ai dπ(i) the increments of its conditional
expectation, with k > 1 sites still available just before a reveal, are
(ai − mean of later a) (dπ(i) − mean of available d).
This follows by subtracting the two expected remaining sums. The last increment is
zero. Each increment is bounded by 4∥a∥∞ ∥d∥∞ and has conditional variance at most
4a2i ∥d∥22 /k. Since a2i decreases and 1/k increases, the sum of these bounds is at most
4∥a∥22 ∥d∥22 (1 + log m)/m. For a fixed exponent z, Taylor’s bound ezx ≤ 1 + zx + Kz x2 on
the bounded interval, followed by iteration, gives
(

)

Eez(Z−EZ) ≤ exp Kz ∥a∥22 ∥d∥22 (1 + log m)/m .
Apply this with both vectors v and then both v 2 entrywise. Both squared norms are
P
at most n0.1 and both permutation means are o(1), since | vi | ≤ n1/4 + O(L11 ) and
P 2
vi ≤ n0.1 . Cauchy therefore gives EezY ≤ 1 + o(1) for each fixed z > 0. Hölder in (19)
yields a second moment at most 1 + o(1). The likelihood has mean one, so its distance
from one in L1 vanishes.
Applying the lemma. After setting the entries on H to one, the other entries of b∗
satisfy the three bounds of Lemma 8 with high probability. The norm bounds follow
from (12) and Jensen, and the sum bound follows from centering before restriction and
|H| ≤ n1/8 . The lower bound follows from (16). These conditions on the scale vector
are invariant under permutations off H. The unconditional mixture is unchanged if we
introduce an independent uniform permutation there. We may thus average the lemma
over the original scales, retaining independent unit observations on H, then normalize the
whole vector. The exceptional probability is bounded by (17) because G is independent
of the averaging history. Together with Lemma 7 and the affinity comparison this proves
(3).

14


8

The worst start and the constants

Completion of Theorem 1. Lemma 2 and (3) give the asserted limit by letting η ↓ 0, since
the limiting law has no positive atoms. Compactness of B follows by diagonal selection
and the finite partial sum constraints. Every member is attainable as a limit. Keep the
√
first ⌊ n⌋ entries, distribute the remaining mass uniformly over the remaining sites, and
rank. The added entries vanish uniformly. Taking square roots gives starting points on
the sphere.
For fixed s, use a subsequence realizing the limsup of the worst distances, choose
starts within 1/n of the supremum and extract convergent ranked squares. Their limit
gives the upper bound by the maximum over B. Attainability gives the reverse inequality.
Continuity and existence of a maximizer follow from compactness and the continuity
proved after Lemma 2. A maximizer at the larger of two times is nonzero and has strictly
greater distance at the smaller time. The unit mass partition gives the limit one at the
P
left endpoint, while (5) and j a2j ≤ 1 give zero uniformly at the right endpoint. This
proves (2).
Consequences for initial states. A start with maxi x2i → 0 already has vanishing
distance at each fixed offset s in (1). For k equal nonzero squared coordinates, with k
fixed, the limiting distance is 1 − P(W ≤ 2k(2C)r es )k . The worst profile can equivalently
be computed by maximizing the sum of − log P(W ≤ 2(2C)r es /aj ) over mass partitions
and applying z 7→ 1 − e−z . Retaining only the first J terms changes the profile by at
most Ks /(J + 1) by the tail estimate. These formulas concern the window in (1). They
do not locate the earlier transition for diffuse starts.
Exact bounds used in the proof. For clarity we give a short rational certificate
independent of the more precise numerical values in [3, Appendix C]. Write D(z) =
−m′ (z)/m(z). Logarithmic differentiation of the gamma product gives
D(z) =

1
.
i≥0 (2z + 2i + 1)(z + i + 1)

X

The sign of the objective derivative is the sign of 1 − m(z) − zm(z)D(z), which is strictly
increasing since its derivative is zm′′ (z) > 0. The following enclosures have denominator
107 for all entries except the argument.
z

m lower m upper

2.41 6903380
2.42 6890549

D lower

D upper

6903802 1863761
6890970 1856895

1863763
1856897

15


Q

To verify the table take N = 4096, w = z + N , R = i<N (z + i + 1)/(z + i + 1/2)
starting at zero. By log convexity of Γ applied at consecutive half steps,
4R2
4R2
≤ m(z)2 ≤
.
π(w + 1/2)
πw
Indeed Γ(w+1/2)2 ≤ Γ(w)Γ(w+1) and Γ(w+1)2 ≤ Γ(w+1/2)Γ(w+3/2). The tail of D lies
between 1/(2w + 2) and 1/(2w − 1) by comparison with the integrals of 1/(2(x + 1)2 ) from
w and 1/(2(x + 1/2)2 ) from w − 1. Machin’s identity π = 16 arctan(1/5) − 4 arctan(1/239)
with six and seven alternating terms suffices. The exact verifier takes integer square roots
and rounds the finite sum outwards.
The derivative signs are negative then positive, giving 2.41 < p < 2.42. The trial
value at a = 2.41 gives C < 3.90. Convexity yields
m(z) ≥ m(a) − (z − a)m(a)D(a)

(a ≤ z ≤ 2.42).

Using the lower bound on m(a) in the constant term and upper bounds in the slope,
one checks 2(3.89)(1 − m(z)) < z by the two endpoints. Hence C > 3.89. Finally
m(5/2) = 32/(15π) gives λq > 0.6418. In particular
3.89(0.6416) + (2.50 − 2.42)/10 − 2.50 = 239/62500.
These bounds justify the exponent comparisons above.
Verification scope. The accompanying exact programs check the enclosures, split
identities, finite moment recursions and Jacobians. The Lean file proves discrete algebraic
statements, including the correspondence of weighted paths. The distributional limits,
probability estimates and change of variables are proved in the text.

References
[1] N. Pillai. Kac’s random walk. Problem 6.1 in Markov chain mixing times, American
Institute of Mathematics, 2016.
[2] N. S. Pillai and A. Smith. Kac’s walk on the n sphere mixes in n log n steps. arXiv
1507.08554, version 4, 2016.
[3] V. Jain and C. Mizgerd. Total variation cutoff for Kac’s walk on the sphere. arXiv
2607.13401, version 1, 2026.
[4] E. Aïdékon. Convergence in law of the minimum of a branching random walk. Annals
of Probability 41 (2013), 1362 to 1426. arXiv 1101.1810, version 6.

16


A

Moment estimates for the averaging matrix

Here is a short derivation of the inputs (8) from [3], including the endpoint power four.
All expectations in this appendix are conditional on the old column. Write x = P z,
P
V = x2i , B for the averaging fraction, and a, d for the two selected entries of x. Replace
both by Ba + (1 − B)d to form y. Then P z ′ = y − h1 with h = (2B − 1)(a − d)/n.
For 2 < b ≤ 4 put ϕ(a) = a|a|b−2 and cb = bE[B b−1 (1 − B)] > 0. Taylor expansion
gives
EB |Ba + (1 − B)d|b = 21 m(b)(|a|b + |d|b )
+ cb (ϕ(a)d + ϕ(d)a) + Ob (|ad|b/2 ).
Indeed for |d| ≤ |a|, expand at Ba. The remainder is bounded by Kb |a|b−2 d2 . The added
pure and mixed terms |d|b , |a||d|b−1 are also Ob (|ad|b/2 ). The opposite order follows by
P
symmetry. Averaging over pairs and using i̸=j ϕ(xi )xj = −Φb (x) gives
)

(

4cb
λb
−
Φb (x) + Kb n−b/2 V b/2 ,
EΦb (y) ≤ 1 −
n
n(n − 1)
since ( |xi |b/2 )2 ≤ n2−b/2 V b/2 .
P
The linear term −bh i ϕ(yi ) from recentering has nonpositive expectation. Untouched
entries give zero. On the pair use symmetry under B 7→ 1 − B and monotonicity of ϕ as
the difference of the two arguments is nh. The remaining cost is bounded by
P

(

)
2

Kb E h

X

b−2

|yi |

b

+ n|h|

(

)

≤ Kb n−1−b/2 V b/2 + n−b Φb (x) .

i

Here yi2 ≤ 3V , Eh2 = V /(n2 (n − 1)) and E|a − d|b ≤ Kb Φb (x)/n. The negative term
with cb absorbs the final term for large n.
Finally ∆ = V (z ′ ) − V satisfies |∆| ≤ K(a2 + d2 ) and EB ∆ = −(1/4 + 1/(2n))(a − d)2
P
by expanding yi2 − nh2 . Hence EV (z ′ ) = ρV and
P

EV (z ′ )2 ≤ (1 − 1/n)V 2 + KΦ4 (x)/n.
Add a fixed multiple M of the power four bound with M δ > K. For all sufficiently large
n, V 2 + M Φ4 (x) then contracts in expectation by a factor at most 1 − (29/32 − δ)/n.
Iteration proves (8).

17

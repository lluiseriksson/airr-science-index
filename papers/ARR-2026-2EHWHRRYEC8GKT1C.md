# Mixing on increasing sets of the discrete cube

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2EHWHRRYEC8GKT1C/](https://airr.science/papers/ARR-2026-2EHWHRRYEC8GKT1C/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2EHWHRRYEC8GKT1C/ARR-2026-2EHWHRRYEC8GKT1C-v1.pdf](https://airr.science/papers/ARR-2026-2EHWHRRYEC8GKT1C/ARR-2026-2EHWHRRYEC8GKT1C-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2EHWHRRYEC8GKT1C` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability and Combinatorics, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave135v2
- **AIRR-RATING-1.4 Screening:** 8.35/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262ehwhrryec8gkt1c.v1](https://n2t.net/ark:/77985/a1arr20262ehwhrryec8gkt1c.v1)

## How to Cite

> Lluis Eriksson (2026). Mixing on increasing sets of the discrete cube. AIRR.SCIENCE, ARR-2026-2EHWHRRYEC8GKT1C (v1). https://airr.science/papers/ARR-2026-2EHWHRRYEC8GKT1C/

```bibtex
@article{arr_2026_2ehwhrryec8gkt1c,
  author  = {Lluis Eriksson},
  title   = {{Mixing on increasing sets of the discrete cube}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2EHWHRRYEC8GKT1C (v1)},
  url     = {https://airr.science/papers/ARR-2026-2EHWHRRYEC8GKT1C/},
}
```

## Abstract

Let A be a nonempty increasing set of density a in the Boolean cube of dimension n. Refresh one uniformly chosen bit per step and reject proposals leaving A. We prove Cohen's conjectured mixing bound O(n (en)/a) with an absolute constant. Chen settled the case of fixed positive density. Our bound removes the factor (e/a) from the estimate 13n (e/a) (en)/a proved by Peres in the appendix to Chen's paper. For |A| 2 the proof gives a spectral gap of at least a (e/a)/(10^6 n), strengthening the order a/n of Fei and Ferreira Pinto Jr.\ and of Chang, Sun and Yu as a tends to zero. A union of two subcubes shows that the logarithmic gain is sharp. We apply the gap inside nested random sections, stopping according to their densities. We then realize layers of the killed Green function as consecutive parts of one trajectory, so that different layers can use different weights.

## Full Text

AIRR.SCIENCE · ARR-2026-2EHWHRRYEC8GKT1C v1 [Mathematics] 18 Dec 2026

Mixing on increasing sets of the discrete cube
Lluis Eriksson
Abstract
Let A be a nonempty increasing set of density a in the Boolean cube of dimension n.
Refresh one uniformly chosen bit per step and reject proposals leaving A. We prove Cohen’s
conjectured mixing bound O(n log(en)/a) with an absolute constant. Chen settled the
case of fixed positive density. Our bound removes the factor log(e/a) from the estimate
13n log(e/a) log(en)/a proved by Peres in the appendix to Chen’s paper.
For |A| ≥ 2 the proof gives a spectral gap of at least a log(e/a)/(106 n), strengthening
the order a/n of Fei and Ferreira Pinto Jr. and of Chang, Sun and Yu as a tends to zero. A
union of two subcubes shows that the logarithmic gain is sharp. We apply the gap inside
nested random sections, stopping according to their densities. We then realize layers of the
killed Green function as consecutive parts of one trajectory, so that different layers can use
different weights.

1 The density dependence
Give Ω = {0, 1}n its coordinate order and uniform law µ, with n ≥ 1. Suppose ∅ ̸= A ⊆ Ω is
increasing, so x ∈ A and y ≥ x imply y ∈ A. Write
a = µ(A),

π = µ( · | A).

L = log(e/a),

Choose coordinate i with probability ri > 0, independently at every step. Propose a fresh fair
bit there. Keep the old state if the proposal falls outside A. Write P for this kernel, r = mini ri ,
and tmix for the first time at which the worst total variation distance to π is at most 1/4. Logs
are natural unless a base is indicated. The letter C denotes absolute constants that can change
between estimates.
Theorem 1. There is a universal constant C such that
tmix ≤

C
r

(

1
n
log 2 +
a
L
(

log(en) +

))

.

(1)

In particular the uniform coordinate walk satisfies tmix ≤ C ′ n log(en)/a for all dimensions and
densities.
The obstacle. At low density, a walk may remain in a small part of A for a long time. Even
at density above one half, a vertex of A can have just one neighbor. We will measure the time
spent where a small support inequality is effective. The useful regions depend on the size of the
support. A path estimate will let us change regions in a prescribed order without restarting the
walk.

1


Lluis Eriksson

Mixing on increasing sets

The conjecture. Cohen discusses the walk of Ding and Mossel on an increasing subset of the
cube. The following sentence spans printed pages 36 and 37 of the thesis [C, Section 4.1, after
Theorem 4.3].
“While we will also show that the result of [33] is asymptotically tight for the conductance
of monotone subsets of the cube, it does not seem to give the correct mixing time bound,
which we conjecture to be O(n log n/µ(A)) (along the lines of a similar conjecture by Ding
and Mossel for the case of constant µ(A)).”

Here [33] denotes Ding and Mossel [DM]. Identifying the signs −1, 1 with 0, 1 preserves the
order and gives µ(A) = a. Censoring means rejecting an exit proposal [C, Definition 4.1]. With
ri = 1/n one step of P is one fair refresh attempt, including any rejection. Each internal
neighbor has transition probability 1/(2n), and
P (x, x) = 1 −

1
degA (x)
≥ .
2n
2

This is the discrete time walk of [DM, p. 2] and [CP, (1.1) and (1.2)], with the same worst start
threshold 1/4. There is no further holding step.
Cohen’s Definition 2.1 requires distance strictly below ε at all subsequent times. To see the
conversion, let d(t) be the worst distance to stationarity. Any two rows of P t are within 2d(t)
of one another in total variation. Decomposing a signed difference of laws into its positive and
negative parts thus gives d(s + t) ≤ 2d(s)d(t). Hence d(jtmix ) ≤ 2−j−1 for j ≥ 1, and distance
cannot increase thereafter. Taking j fixed with 2−j−1 < ε recovers the conjectured order for
every fixed ε > 0, since log(en) = O(log n) for n ≥ 2.
The previous bound. Chen settled the question of Ding and Mossel [DM, Question 1.5]
for a ≥ c > 0. Specifically, [CP, Theorem 1.2, (1.3)] bounds the largest expected time to hit
a set of stationary mass at least 1/4 by 6148 a−3 n log(en). This gives mixing in Oc (n log n)
for n ≥ 2. The same theorem states tmix (P ) ≤ Ca n log(en) in (1.4), with Ca = 13L/a. Peres
proves this estimate in [CP, Appendix A, Theorem A.1, p. 17]. For every nonempty increasing
A the bound is
n
tmix (P ) ≤ 13 log(e/a) log(en).
a
Our uniform rate corollary removes the factor L = log(e/a) from this estimate. We do not
optimize the absolute constant. At fixed positive density the order is unchanged. For n a power
of two and a = 1/n, the two upper bounds have orders n2 (log n)2 and n2 log n, respectively.

2


Lluis Eriksson

Mixing on increasing sets

2 Why the section size matters
We build on the random coordinate sections, cube hypercontractivity and killed Green function
of [CP]. In the proof of [CP, Proposition A.5], Peres chooses a refresh probability L/(L + 2j)
for level j and sums these costs. The resulting term is L log(1 + n log 2/(2L)). Proposition 3
instead uses a nested sequence of sections for one support scale. Lemma 2 controls both the
energy and the mean on those sections. Lemma 4 and Section 5 then let us change weights
between groups of levels along one trajectory.
A direct argument by a logarithmic Sobolev inequality of order n would fail even for densities
bounded below. For fixed 0 < α ≤ 1/2 the worst such constant over a ≥ α has order n2 [OTS,
Proposition 5.1]. We use a variance estimate instead.
Energy normalization. For any nonempty increasing B of density b in a cube, write πB for
its conditional law. For f on B put
DB (f ) = 41

X

E̸=l 1{x0 ,x1 ∈B} (f (x1 ) − f (x0 ))2 ,

l

where x0 , x1 are the endpoints of the edge in direction l and the other bits are uniform. Empty
sections cost zero. For our chain,
E(f ) = ⟨f, (I − P )f ⟩π ≥ (r/a)DA (f ).

(2)

Each coordinate update is a conditional expectation on A, so P is positive semidefinite and
reversible. Paths through the top give irreducibility.
Lemma 2 (Section gap). For such B and every real f on B,
b2 log(e/b) VarπB f ≤ 106 DB (f ).
For increasing sets B ⊆ U , b = µ(B) > 0, and f ≥ 0 on U extended by zero,
bµ(f 2 ) ≤

]2
36 [
107
DU (f ) + 2 µ(1B f ) .
log(e/b)
b

(3)

Section 6 proves both assertions in full. We use the first on the whole set and the second on
random sections. In Section 3 we round 36 up to 4096 to simplify powers of two.

3


Lluis Eriksson

Mixing on increasing sets

A stronger spectral gap. For |A| ≥ 2 write γ(P ) = inf f nonconstant E(f )/ Varπ f . For
uniform rates the energy in [FP, Definition 1.5] and [CSY, (2)] is
EA (f ) = 41 Eπ

X

(f (x⊕i ) − f (x))2 = DA (f )/a = nE(f ),

i:x⊕i ∈A

where x⊕i flips bit i. Indeed the expectation counts each internal edge twice, and the walk gives
each orientation transition probability 1/(2n). Thus the following lower bounds use the same
time unit.
√
Fei and Ferreira Pinto Jr. [FP, Theorem 1.6] (1 − 1 − a)/n
√
Chang, Sun and Yu [CSY, Theorem 2]
(1 − 1 − a)/(2n)
a log(e/a)/(106 n)

Lemma 2 with B = A

Lemma 2 gives a new logarithmic strengthening as the density decreases. The ratio of the last
√
bound to the first is (1 + 1 − a)L/106 , which diverges as a → 0 but can be small at moderate
densities. For general rates (2) gives γ(P ) ≥ raL/106 .
Sharpness on two blocks. Use the two subcubes of [DM, Example 1.3]. A spectral test
for blocks of size n/4 ≤ d ≤ n/2 appears in [FP, Example 3]. Keeping the dependence on d
explicit allows any number of free coordinates. For n ≥ 2d and d ≥ 2, let A require all ones
on the first d bits or on the next d bits. Set p = 2−d , so a = p(2 − p). Take f to be the first
event’s indicator minus the second’s. Then
πf = 0,

Varπ f =

2p(1 − p)
6
≥ ,
a
7

DA (f ) = dp2 .

Indeed each of the 2n−2d vertices in the intersection has 2d edges to the exclusive parts. These
are all the edges where f changes, each contributing 1/2n+1 to DA . Since p ≤ 4a/7 and
d ≤ 1 + log2 (1/a) ≤ 2L, uniform rates give
γ(P ) ≤

dp
7dp2
16 aL
DA (f )
=
≤
≤
.
an Varπ f
2n(1 − p)
6an
21 n

Thus the logarithmic gain is sharp along this family, even when n grows much faster than d.
How the lemma is used. If a function lives on a set of mass 2−k , refreshing a fraction of
order L/k of the coordinates suffices to make the squared section means small compared with
a. The price in energy is of order L/k as well. Lemma 2 saves the factor L only if the section
itself has sufficiently small density.
Our remedy is to keep reducing the section when it is dense. At each stage we retain only
points that received enough weight at the preceding stage. This allows a weaker bound on the
squared means in smaller sections. Two facts will matter. The retained sets are increasing, and
an edge chosen for inspection has the same distribution of larger sections at every stage where
it is inspected.

4


Lluis Eriksson

Mixing on increasing sets

3 An increasing weight for small supports
Proposition 3. Set I = 1 + ⌈log2 (1/a)⌉. For every integer k ≥ 128I there is an increasing W
on Ω with 0 ≤ W ≤ 2 and µW ≥ 7a/8. For every f on A with µ(supp f ) ≤ 2−k ,
π(W f 2 ) ≤

C
a
E(f ) +
π(f 2 ).
rk
1024

(4)

The constant is absolute and W is independent of f .
Draw independent uniform marks on [0, 1] for the coordinates. Use indices i = I, I − 1, . . . , 1
in this order. The section through x frees the set Si of coordinates whose marks are at most
θi = 128i/k and fixes the rest at x. Denote its uniform average by Mi . Set
pi = 21−i ,

hi (b) = min(1, pi /b)

(b > 0),

hi (0) = 1.

Start with AI = A and survival probability sI = 1. At stage i form the following functions on
the whole cube, where the expectation defining wi averages over all marks.
bi = Mi 1Ai ,

Hi = hi (bi ),

wi = E[si min(bi , pi )],

si−1 = si (1 − Hi ).

For i > 1 set
Ai−1 = Ai ∩ {wi ≥ p2i /16}.
The sets Ai are deterministic. For fixed marks the functions si , bi , Hi are constant on the current
section. Both bi and 1 − Hi are nondecreasing in x. The same holds by induction for si , wi and
1Ai . Define di = 2−2i−5 and
vi = E[si (min(bi , pi ) − di )+ ],

W =

X
i

vi ≤

X

pi ≤ 2.

i

Mass retained. Averaging on the section gives µwi = Eµ(1Ai si Hi ). Thus the mass used at
each stage equals the mass entering it less the mass surviving the stop. On Ai \ Ai−1 we have
pi Esi−1 ≤ wi < p2i /16
since survival requires bi > pi . The total discarded mass is at most a i>1 pi /16 ≤ a/16, and
P
H1 = 1. Thus i µwi ≥ 15a/16. For i < I, pi+1 Esi ≤ wi+1 everywhere. The loss from the
cutoffs is at most
P

dI +

X

di µwi+1 /pi+1 ≤ a/32 + a

X
i≥1

i<I

using µwi ≤ a. This proves the lower bound.

5

2−i /32 ≤ a/16,


Lluis Eriksson

Mixing on increasing sets

The two costs of a section. Take f ≥ 0 by passing to absolute values, and extend by zero.
Write gi = f 1Ai and let Di be the section energy on the part in A, using all its internal edges.
On bi > di apply (3) with the parts of Ai ⊆ A in this section. Multiply by si Hi , bound the
multiplier by one in the mean term, and average. Since (min(bi , pi ) − di )+ ≤ bi Hi ,
si Hi
µ(vi f ) ≤ CEµ
Di + 222+4i Eµ((Mi gi )2 ).
log(e/bi )
[

2

]

(5)

At bi = 0 the quotient is zero. It is important that only the second term restricts the function
to Ai . A point removed from Ai can still receive weight.
To bound the second term, let Tt be independent bit noise retaining each input bit with
probability e−t and refreshing it otherwise. Self adjointness and idempotence of section averaging
yield
Eµ((Mi gi )2 ) = ⟨gi , T2t gi ⟩µ = ∥Tt gi ∥22 ≤ ∥gi ∥22−θi ≤ 2−kθi /(2−θi ) µ(gi2 ),
where e−2t = 1 − θi , allowing the limiting average. Indeed, the average of Mi over marks acts
exactly as T2t , since each bit is freed independently. The last steps are cube hypercontractivity,
recalled in Section 6, and Hölder on the support.
Charging a fixed edge. Expand Di in (5) one direction l at a time. Its term is absent
unless l ∈ Si . On this event the multiplier is constant across the edge. Write el for the squared
internal edge difference, zero off A, and Zi = si Hi / log(e/bi ). For fixed marks the l contribution
to µ(Zi Di ) is
1
4 1{l∈Si } µ(Zi el ).
Indeed the multiplier can be taken inside the average over the free bits. These and the frozen
bits together give the ordinary edge average. Conditional on l ∈ Si , all multipliers at indices
j ≥ i have exactly the values obtained by forcing the mark of l to zero and leaving the other
marks unchanged. This uses the deterministic definition of Aj . In symbols, for each fixed x, if
E(l) forces this mark to zero then
X

(l)

E[1{l∈Si } Zi (x)] = E

i

[
X

]

θi Zi (x) .

i

Thus the coefficient of each edge relative to DA , summed before taking expectation over the
other marks, is at most
I
isi Hi
128 X
.
(6)
k i=1 log(e/bi )
The factor 128i/k here is the probability of inclusion. No independence of successive sections
has been used.

6


Lluis Eriksson

Mixing on increasing sets

√
√
For bi ≤ pi we have i/ log(e/bi ) ≤ 4. Otherwise Hi ≤ pi . It follows that the sum in (6)
without the prefactor is at most
4

X

si Hi +

i

X

√
i 2(1−i)/2 ≤ 4 + (1 − 1/ 2)−2 < 16.

i≥1

In the first sum each term is si − si−1 along the same forced sequence of marks. Thus taking
the expectation last keeps the cost bounded even when the number of stages tends to infinity.
Closing the estimate. The last term in (5) is at most 222−60i µ(gi2 ). At the first stage
222−60I ≤ a/4096. At every later stage i < I, a point of Ai satisfies
vi+1 ≥ wi+1 − di+1 ≥ 2−2i−5 .
Hence 222−60i µ(gi2 ) ≤ 227−58i µ(vi+1 f 2 ). Adding (5) over the stages gives
µ(W f 2 ) ≤

2048C
1
a
DA (f ) + µ(W f 2 ) +
µ(f 2 ).
k
4
4096

Absorb, divide by a and use (2). This proves Proposition 3.

□

4 From weights to time
The weights provided by Proposition 3 need not agree for different values of k. We use only
their means, ranges and monotonicity. First we bound how much a single trajectory can avoid
a prescribed sequence of such weights.
Lemma 4. Let W1 , . . . , Wm be increasing functions on Ω with values in [0, 2] and means at
least 7a/8 under µ. Let X run according to P from any start. Split the times 0, . . . , T − 1 into
m ≥ 1 consecutive intervals Jj in order, allowing empty intervals. The finite integer T and the
splits can be random. Then
ET ≤

C
r

(

log(en) +

m
a

)

m X
4 X
+ E
Wj (Xt ).
a j=1 t∈J
j

Here the labels of the intervals are fixed in advance. The freedom to choose their lengths is
essential. For instance, cuts taken from a Green function will be implemented by randomized
stops. The comparison below holds even for cuts chosen after seeing the entire trajectory.

7


Lluis Eriksson

Mixing on increasing sets

Proof. Use the same proposals for a free walk Z started at µ. Once every coordinate has been
proposed, X ≥ Z forever. Indeed the only rejected proposals set a bit to zero. The cover time
τcov has mean at most C log(en)/r by summing min(1, ne−rt ).
We may continue both paths indefinitely. Given the joint law of X and the splits, first realize
X via independent proposals and then sample splits given the trajectory. The pathwise bound
below holds simultaneously for all the splits.
Divide time from zero into blocks of length q = ⌈272 /(ar)⌉. A block is bad for label j if its
average of Wj (Z) is below a/2. For the free kernel P0 , Walsh products are eigenvectors with
P
eigenvalues 1 − i∈S ri on products indexed by S. Thus on centered functions the norm is 1 − r.
If u = µWj , the variance of a block average is at most
4u
2 Varµ (Wj )
≤
.
qr
qr
Since u − a/2 ≥ 3u/7, each bad event has probability at most 32/(qar) ≤ 2−67 .
For ℓ prescribed bad events on blocks separated by at least one unused block, their joint
probability is at most 2−32(ℓ−1) . Indeed, let Ξ be the kernel taking g to Ez [1bad g(Zq )], testing
times zero through q − 1. It has norm at most one on L2 (µ) by Jensen and stationarity.
Writing Πg = µ(g)1, the operator ΠΞ has norm at most 2−67/2 by Cauchy Schwarz. Since
∥P0s − Π∥ ≤ e−rs , we have ∥P0s Ξ∥ ≤ 2−32 for s ≥ q. For example with gaps si the joint
probability is
D
E
s
1, Ξ1 (P0s1 Ξ2 ) · · · (P0 ℓ−1 Ξℓ )1 .
µ

This proves the claimed bound by the operator norm inequality.
For N ≥ m there are at most 2N +m weakly increasing labelings of the first N blocks. If any
has at least N/2 bad blocks, one parity contains at least N/4 of them. A union bound over
labelings and subsets bounds this probability by 23N 232−8N . The largest exceptional N ≥ m,
P
or zero if none, has expectation at most N ≥1 N 232−5N . Call it F .
Put N = ⌊T /q⌋. Label each complete block by the interval containing its first time. At least
N/2 − m − F blocks are good. Discard at most m crossing splits and at most τcov /q + 1 starting
before cover. Each remaining good block contributes at least qa/2 to the sum in the lemma.
Use T < (N + 1)q and take expectations.

8


Lluis Eriksson

Mixing on increasing sets

5 Realizing the layers of the Green function
Fix B ⊆ A with π(B) ≥ 1/4 and start at x ∈ A \ B. Let G(y) be the expected number of
visits to y before the first hit of B, divided by π(y). Visits include time zero. If P ′ is the
P
kernel restricted to A′ = A \ B, the occupation row on A′ is δx j≥0 P ′j . The sum converges
by irreducibility on a finite space. Multiplying on the right by I − P ′ gives δx . Thus G = 0 on
B, and by reversibility
E(G, f ) := ⟨(I − P )G, f ⟩π = f (x)

(f |B = 0).

(7)

Write τ̄ = πG = Ex τB for the expected hitting time, where τB is the first time in B. For f
vanishing on B, Cauchy Schwarz gives Varπ f ≥ π(f 2 )/4. Thus by Lemma 2 and (2),
π(f 2 ) ≤ σE(f ),

σ = 4 · 106 /(raL).

For nondecreasing contractions u on [0, ∞) with u(0) = 0, edgewise comparison gives E(u(G)) ≤
E(G, u(G)) = u(G(x)). Applying this to u(z) = min(z, t) gives t2 π{G > t} ≤ π(u(G)2 ) ≤ σt.
Thus for t > 0,
π{G > t} ≤ σ/t,
max G ≤ 2n σ,
(8)
since every point has mass at least 2−n .
Consecutive intervals.
ρt (y) = π(y)ψt (y). Define

For t ≥ 0 set ψt = (G − t)+ and let ρt be the row with entries
νt = δx − ρt (I − P ).

This is a probability measure. Indeed reversibility gives [ρt (I − P )](y) = π(y)[(I − P )ψt ](y). By
convexity, (I − P )ψt ≤ 1G>t (I − P )G, which by (7) is at most 1{x} /π(x), and the total mass is
one.
Consider a step from a larger level u to a smaller level t. For v = ρt − ρu we have
νu + vP = νt + v.

(9)

Starting at νu , stop at each arrival to y with probability νt (y)/(νt (y) + v(y)), taking probability
one for a zero denominator. Otherwise take a step of P . There is killing somewhere, so
irreducibility and finiteness give a geometric tail on a block of sufficiently many steps. In
particular if Q∗ denotes the kernel obtained by multiplying each row of P by the continuation
probability, the equation for expected arrivals z = νu + zQ∗ has a unique solution by summing
powers of Q∗ .

9


Lluis Eriksson

Mixing on increasing sets

By (9) those counts are νt + v, the stopping law is νt , and expected counts of departures are
v. Starting above the maximum of G and descending to zero, we can therefore realize all layers
as consecutive intervals of one P trajectory. A stop uses no step and the stopping state starts
the next interval. The identity νu = δx for u ≥ max G starts the construction. At the end ν0
is supported on B by (7). The expected length is τ̄ because the departure rows telescope to
(π(y)G(y))y∈A .
Grouping levels. Let k0 = 128I. Use a bottom interval between 2k0 +1 σ and zero, with
weight a. By (8) and integration its expected weighted cost is at most
aσ(1 + (k0 + 1) log 2) ≤ C/r.
Above it take k = k0 , 2k0 , 4k0 , . . . until the upper endpoint covers max G. The interval between
22k+1 σ and 2k+1 σ uses the weight from Proposition 3 at k. The intervals are traversed from
high to low. Too many separate intervals would be expensive in Lemma 4, which is why we
group together levels whose logarithms differ by a factor of at most two. The count m including
the bottom is at most C log(2 + n/L) by (8).
Consider a constituent layer t = 2j σ, k + 1 ≤ j ≤ 2k, and set ft = min((G − t/2)+ , t/2). We
have
ψt − ψ2t ≤ 4ft2 /t, E(ft ) ≤ t/2, µ(supp ft ) ≤ 2−k .
For the first inequality, the left side vanishes below t and is at most t above, where ft = t/2.
The middle bound follows from the contraction estimate above. For the last, π{G > t/2} ≤ 21−j
suffices. By (4) its expected weighted cost is therefore at most 2C/(rk) + (a/1024)π(4ft2 /t).
There are k layers in this interval. At each point the sum of 4ft2 /t over all the dyadic layers
used is at most 4G, by summing t < 2G. The total expected cost is at most Cm/r + aτ̄ /256.
Lemma 4 now gives
τ̄ ≤ (C/r)(log(en) + m/a) + τ̄ /64.
Mixing. If |A| = 1, the chain is constant and tmix = 0. Otherwise the estimate for τ̄ holds
for every target of mass at least 1/4 and every start, including x ∈ B where τB = 0. For an
irreducible reversible kernel K on a finite set with stationary law π, define
tK
H (α) =

max

x,B: π(B)≥α

EK
x τB ,

(

)

tL (K) = tmix (I + K)/2 .

Here hitting uses K itself and mixing uses threshold 1/4. For 0 < α < 1/2, Peres and Sousi
[PS, Theorem 1.1] give tL (K) ≤ cα tK
H (α).
Since P (x, x) ≥ 1/2, the kernel K = 2P − I is stochastic. It is reversible for π and has the
same off diagonal support as P , so it is irreducible. A step of P tosses a fair coin to decide
whether to take a K step. The waiting times, counting each successful toss, are independent of
the K path and have mean two. Conditioning on that path gives EPx τB = 2EK
x τB . Thus
P
1
tmix (P ) = tL (K) ≤ c1/4 tK
H (1/4) = 2 c1/4 tH (1/4).

Absorbing τ̄ /64 and inserting the bound on m proves Theorem 1.

10

□


Lluis Eriksson

Mixing on increasing sets

6 Two estimates on a section
We prove Lemma 2. Here µ denotes uniform measure on the cube under consideration, which
may have any dimension. We give one argument for both conclusions. In the first, the initial
matrix has rank at most one. For the second, a diagonal matrix lets the two entries start on
different sets.
z
Write the matrix at a vertex as M = ( m
z d ) ⪰ 0. On a directed edge from bit zero to bit one
let ∆M = M1 − M0 . Maintain a nonnegative edge weight e∗ and a common κ ≥ 1. At each
endpoint p require a linear form Jp on y = (u, v)T such that

Jp (y)2 ≤ e∗ y T Mp y,

y T ∆M y ≥ 2vJp (y) − κe∗ v 2 .

(10)

In particular ∆m ≥ 0. Use either initialization, with κ = 1.
1. On B of density b, let M = (1, f )T (1, f ), zero elsewhere. On internal edges set e∗ =
(f1 − f0 )2 and Jp (y) = (f1 − f0 )(u + vfp ).
2. Let B ⊆ U be increasing. Put M = diag(1B , 1U g 2 ). On internal edges of U set
e∗ = (g1 − g0 )2 and Jp (y) = (g1 − g0 )vgp .
Elsewhere take zero weights and forms. Expanding squares proves (10) in both cases. For
example, on an edge internal to U in the second case the change of quadratic form is
(∆1B )u2 + 2v 2 gp (g1 − g0 ) ± v 2 (g1 − g0 )2 ,
with the plus sign at zero. This also covers an edge entering B inside U . On entering the outer
set the difference is positive semidefinite. Denote by E the initial sum over directions of the
mean edge weights in those directions, so E = 4DB (f ) or 4DU (g).
Apply noise Tt entrywise. With ρ = e−t the new difference across direction l is ρ times the
average old difference under noise on the other bits. Use the same rule for e∗ and Jp . In detail,
if Tt̸=l acts on the other bits, the new form is ρTt̸=l Jp and the new weight is ρTt̸=l e∗ . The second
inequality follows by averaging. Cauchy Schwarz gives the first since the new endpoint matrix
dominates ρ times the corresponding old matrix average. Positivity is preserved and total mean
weight scales by ρ.

11


Lluis Eriksson

Mixing on increasing sets

Reducing the first entry. For c > 0, l = (1, 0)T apply pointwise
Rc (M ) = M −

M llT M
.
c+m

This replaces m, z by cm/(c + m), cz/(c + m) and multiplies the determinant by c/(c + m).
Equivalently
y T Rc (M )y = min{(y + ηl)T M (y + ηl) + cη 2 },
η

ηM =

−lT M y
.
c+m

Thus positivity persists. Use the new form Jp (y + ηp l) with ηp = ηMp . It satisfies the first
requirement of (10). The new quadratic difference is
(y + η1 l)T ∆M (y + η1 l) + (c + m0 )(η1 − η0 )2 .
This gives the second requirement at endpoint one immediately. At zero use the old inequality at
y + η1 l and replace η1 by η0 in the form. Completing a square costs at most v 2 J0 (l)2 /(c + m0 ) ≤
e∗ v 2 . The weights stay fixed and κ increases by one.
Growth under noise. Put Λ = µ(det M ). Suppose m ≤ c at the start of an interval of noise.
At elapsed time t > 0 we claim
√
Λ′ ≤ 2Γ(t) cEΛ + 12 κce−t E,

p

Γ(t) = 2/ e2t − 1.

(11)

The generator acts in each direction by half the difference to the opposite endpoint.
P
Differentiating md − z 2 and averaging the endpoints gives Λ′ = − 21 i E̸=i det(∆i M ).
At the current vertex take q = z/m, w = d − z 2 /m. For such B and every real f on B,
positive noise time gives m > 0. In the basis l, (−q, 1)T the endpoint matrix is diag(m, w).
Write the difference in direction i in this basis with entries m̂i , ẑi , dˆi in place of m, z, d, and
denote the coefficients of the endpoint form by λi , ωi and the weight by ei . The determinant
condition in (10) yields
(ẑi − λi )2 ≤ m̂i (dˆi − 2ωi + κei ).

12


Lluis Eriksson

Mixing on increasing sets

As m̂i ≥ 0, expansion and the first bound of (10) now give
√
√
− det(∆i M ) ≤ 2|ẑi | mei + 2m̂i wei + κm̂i ei .
For any scalar u on the cube,
X

(∆i Tt u)2 ≤ Γ(t)2 Tt (u2 ).

i

Indeed, under noise from the vertex the standardized output bits are orthonormal. Their inner
products with u are ∆i Tt u/Γ(t) by conditioning on each bit. Apply Bessel’s inequality. At the
start of the interval the entries satisfy m2 ≤ cm and (z − qm)2 ≤ c(d − 2qz + q 2 m) for every
fixed q. Using the output choice of q as a constant in the scalar estimate gives at the output
X

X

m̂2i ≤ Γ(t)2 cm,

i

ẑi2 ≤ Γ(t)2 cw.

i

Apply Cauchy Schwarz over directions and then vertices. Since mw = det M , m̂i ≤ c and
P
−t
i µei ≤ e E, this proves (11).
The schedule. Put Lb = log(e/b), δ = 32/Lb , N = ⌊1/δ⌋, ci = 2−i . Apply N intervals of
length δ, reducing by Rci after interval i for 1 ≤ i ≤ N . Finally run noise forever. After i
reductions use c = ci , κ = i + 1. The supremum Λ∗ of the mean determinant is finite since
√
the trace is bounded. The integrals of Γ(t) up to δ and infinity are at most 2 2δ and 22/7
respectively (the latter integral equals the circle constant), by e2t ≥ 1 + 2t and substitution.
We have
X
X√
(i + 1)ci = 4, cN ≤ δ, (N + 1)cN ≤ 4δ,
ci < 4,
i≥0

i≥0

using (N + 1)2 ≤ 4 · 2N by induction and (N + 1)δ > 1. Reductions decrease Λ. Integrating
(11), with initial mean determinant Λ0 , gives
p

Λ∗ ≤ Λ0 + 32 δEΛ∗ + 4δE

=⇒

Λ∗ ≤ 2Λ0 + 1032δE.

√
Indeed 16 2 + 44/7 < 32 and we use 32xy ≤ x2 /2 + 512y 2 .

13


Lluis Eriksson

Mixing on increasing sets

What the reductions retain. In the first initialization normalize πB f = 0, πB (f 2 ) = 1,
omitting constant functions. The initial mean matrix is b times the identity. Just before reduction
i, we have m ≤ Tiδ 1B and |z| ≤ Tiδ (1B |f |). For either input u, cube hypercontractivity and
Hölder give
∥Tt u∥22 ≤ ∥u∥21+e−2t ≤ btanh t ∥u∥22 .
(12)
The first inequality is cube hypercontractivity [Bo, Gr]. In the (p, 2) theorem of [OD, Chapter
√
9, proof in Section 9.4], the correlation parameter is p − 1. Here it equals e−t , so p = 1 + e−2t .
The theorem applies to all real functions, including those with zeros. For the second inequality,
Hölder on the support gives ∥u∥2p ≤ b2/p−1 ∥u∥22 , and 2/p − 1 = tanh t. In Section 3 use p = 2 − θi
and support mass at most 2−k . At θi = 1 the noise operator is the full average and the first
bound follows from the triangle inequality.
When N ≥ 1, Lb ≥ 32 and (Lb − 1) tanh(iδ) ≥ 15i for i ≤ N , since tanh t ≥ t/2 on [0, 1].
Thus the total mean trace removed in the first initialization is bounded by
N
X

2
2
c−1
i µ(m + z )before i ≤ 2b

i=1

X

2i e−15i < b/4.

i≥1

Every removal is positive semidefinite. Noise preserves means and converges to the mean in
the last interval. Hence both final eigenvalues are at least 3b/4, so Λ∗ ≥ 9b2 /16 ≥ b2 /2. As
Λ0 = 0 and 2 · 1032 · 32 · 4 < 106 , this proves the first assertion of Lemma 2 after undoing the
normalization.

14


Lluis Eriksson

Mixing on increasing sets

A smaller set measures the mean. In the diagonal initialization z = 0 throughout. The
same trace estimate applies using just 1B . No reduction changes d. In particular the initial
mean determinant is the second moment on the smaller set, whereas the limiting second entry
sees the whole of U . We get
1032 · 32 · 4
2
2
3
DU (g).
4 bµ(1U g ) ≤ Λ∗ ≤ 2µ(1B g ) +
Lb
√
Put u = µ(U ), f¯ = πU f , V = VarπU f , g = min(f, f¯) for f ≥ 0. Then πU g ≥ f¯ − V and
f¯2 ≤ 2πU (g 2 ) + 2V . Since bLb ≤ u log(e/u), the first assertion on U gives buV ≤ 106 DU (f )/Lb .
Combining with the diagonal estimate and DU (g) ≤ DU (f ) gives, for Y = bµ(f 2 ) and J =
µ(1B f ),
3352256
Y ≤ 2buπU (g 2 ) + 3buV ≤
DU (f ) + 6f¯J.
Lb
In detail, 2buπU (g 2 ) = 2bµ(1U g 2 ) ≤ 83 2µ(1B g 2 ) + 132096DU (g)/Lb , while µ(1B g 2 ) ≤
f¯µ(1B g) ≤ f¯J because g ≤ f¯ and g ≤ f . Here 83 · 132096 + 3 · 106 = 3352256 and 16/3 < 6.
Now b2 f¯2 ≤ Y , so 6f¯J ≤ Y /2 + 18J 2 /b2 . Hence Y ≤ 6704512 DU (f )/Lb + 36J 2 /b2 , which is
(3) with the constants 107 and 36 stated in Lemma 2.
□
)

(

7 Range of the result
For uniform rates the logarithm in dimension is necessary at fixed density, already on the full
cube. For a stronger lower bound uniform over a ≥ c > 0, see [CP, Proposition 7.1]. On the full
cube, starting from all ones, the sum of the n signs has mean n(1 − 1/n)t and variance at most
n. Indeed the expected product for two different signs is (1 − 2/n)t . At t = ⌊n log n/4⌋ the
√
mean dominates the stationary standard deviation n, so Chebyshev separates the two laws.
The exponent of 1/a cannot be reduced with a fixed power of log(en) as the only other loss.
For instance let n = 2d, d ≥ 2, and require all ones on at least one of two disjoint blocks of d
bits. Then a = 21−d − 2−2d . A walk started uniformly on the first subcube can be run as the
free refresh on its remaining bits up to the common vertex. At any given step in this stationary
auxiliary walk the probability of entering that vertex from elsewhere is 2−d /4. By a union
bound the probability of visiting it by time t is at most 2−d (1 + t/4). Outside the common
vertex the first subcube has stationary mass less than one half. At t = 2d−1 the first exclusive
part has probability at least 7/8 − 2−d , so for d ≥ 4 the distance exceeds 1/4. Convexity gives
the same lower bound for some deterministic start. The example is classical [DM, C]. Our
upper bound in this example is of order d2d . Determining the worst time throughout the density
range is a separate question.

15


Lluis Eriksson

Mixing on increasing sets

8 Finite checks
The archive contains exact.py, verify.py, test_sections.py and the exact rational certificate
certificate.json. Running ./check.sh reconstructs the certificate, tests the finite examples
and audits all 52 theorems in Sections.lean using Audit.lean. Lean 4 checks finite algebra,
including the matrix reduction and conditional identities for the interface laws. The random
sections, heat flow, path estimates and Theorem 1 are paper proofs. The argument does not
depend on the computations.
Sections. For x fixed, assign each bit to its first stage of freedom in increasing order of the
index, or leave it frozen. For I stages and k = 128(I + 1) there are (I + 1)n equally likely
assignments. For each assignment compute the section counts and the products si from large to
small indices. Average before imposing the next membership test. The identity
(

)

µwi = µ 1Ai E(si Hi )

uses the original set of free bits at that stage. For checking (6) a different enumeration fixes one
mark to zero. As a test with actual loss take A = {11} and k = 385. Give each mark three bins
of 128 tickets and one bin of a single ticket. Stage two drops the remaining point. Its discarded
mass divided by a is 103/237160.
Green function. Given a target and a starting point, solve the killed linear system in (7)
over the rationals. A check using all distinct values of G as cut points tests nonnegativity of
the interface laws, conservation at every state and recovery of the original occupation counts by
summing departures. For example take A = {01, 10, 11}, start at 01 and target 10 with uniform
rates. In this order G = (24, 0, 12), so the interface at 12 is a point mass at 11 and the mean
duration is 12. The two interval means are 4 and 8. The checks cover 4854 systems for all
nonempty proper targets and all starts outside them through dimension three, with uniform
rates and also rates proportional to the coordinate index when n > 1. Of the 4854 systems, 496
have π(B) < 1/4 and fall outside the application in Section 5. Another 456 have π(B) = 1/4.
The construction only requires a nonempty target. For a set A of size s and one rate law,
()
targets of size j account for sj (s − j) systems, giving a separate check on all three counts.
The sharpness example. For the two blocks after Lemma 2, the tests compare three
computations of energy. They check
Varπ f =

2(2−d − 2−2d )
,
a

EA (f ) = nE(f ) =

DA (f )
d 2−2d
=
.
a
a

They also check the Rayleigh quotient d/(2n(2d − 1)). The five pairs (d, n − 2d) are (2, 0), (2, 1),
(2, 2), (3, 0) and (3, 1).

16


Lluis Eriksson

Mixing on increasing sets

References
Citations to preprint theorems refer to the linked versions. We checked the arXiv records and
PDF version stamps on 18 December 2026. The archive includes the source digests and a script
to check the quotation, version stamps and page locations.
[Bo]

A. Bonami. Étude des coefficients de Fourier des fonctions de Lp (G). Annales de l’Institut Fourier
20 (1970), 335 to 402.

[C]

Emma Cohen. Problems in Catalan mixing and matchings in regular hypergraphs. Doctoral thesis,
Georgia Institute of Technology, December 2016. Definition 2.1, p. 5, and Section 4.1, pp. 35 to
37. The conjecture spans PDF pages 48 and 49.

[CP]

Yiming Chen, with an appendix by Yuval Peres. Mixing time under monotone censoring. arXiv
2609.16515v3, 26 October 2026. Theorem 1.2 on p. 2 and Theorem A.1 of Peres on p. 17.

[CSY] Fan Chang, Guowei Sun and Lei Yu. Functional inequalities and random walks on increasing
subsets of the hypercube. arXiv 2506.09852v4, 11 August 2026. Equation (2) and Theorem 2 on
p. 3.
[DM]

Jian Ding and Elchanan Mossel. Mixing under monotone censoring. Electronic Communications
in Probability 19 (2014), paper 46. Section 1.2 and Example 1.3 on p. 2, Question 1.5 on p. 4.

[FP]

Yumou Fei and Renato Ferreira Pinto Jr. On the spectral expansion of monotone subsets of the
hypercube. arXiv 2505.02685v2, 3 July 2026. Definition 1.5 and Theorem 1.6 on p. 2, Example 3
on p. 5.

[Gr]

L. Gross. Logarithmic Sobolev inequalities. American Journal of Mathematics 97 (1975), 1061 to
1083.

[OD]

R. O’Donnell. Analysis of Boolean Functions. Cambridge University Press, 2014. Chapter 9, (p, 2)
hypercontractivity and Section 9.4.

[OTS] Patrick Oliveira Santos, Raghavendra Tripathi and Pierre Youssef. Log Sobolev under random
monotone censoring. arXiv 2606.09221v1, 8 June 2026. Proposition 5.1 on p. 14.
[PS]

Yuval Peres and Perla Sousi. Mixing times are hitting times of large sets. Journal of Theoretical
Probability 28 (2015), 488 to 519. Theorem 1.1 on p. 2 of arXiv 1108.0133v3.

17

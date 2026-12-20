# Cover times for reinforced walks on regular trees

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-65M4GBB2DV8FH8GT/](https://airr.science/papers/ARR-2026-65M4GBB2DV8FH8GT/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-65M4GBB2DV8FH8GT/ARR-2026-65M4GBB2DV8FH8GT-v1.pdf](https://airr.science/papers/ARR-2026-65M4GBB2DV8FH8GT/ARR-2026-65M4GBB2DV8FH8GT-v1.pdf)
- **AIRR Identifier:** `ARR-2026-65M4GBB2DV8FH8GT` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave127v2
- **AIRR-RATING-1.4 Screening:** 7.30/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202665m4gbb2dv8fh8gt.v1](https://n2t.net/ark:/77985/a1arr202665m4gbb2dv8fh8gt.v1)

## How to Cite

> Lluis Eriksson (2026). Cover times for reinforced walks on regular trees. AIRR.SCIENCE, ARR-2026-65M4GBB2DV8FH8GT (v1). https://airr.science/papers/ARR-2026-65M4GBB2DV8FH8GT/

```bibtex
@article{arr_2026_65m4gbb2dv8fh8gt,
  author  = {Lluis Eriksson},
  title   = {{Cover times for reinforced walks on regular trees}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-65M4GBB2DV8FH8GT (v1)},
  url     = {https://airr.science/papers/ARR-2026-65M4GBB2DV8FH8GT/},
}
```

## Abstract

A walk chooses edges in proportion to their weights and adds one to the weight of each edge it crosses. On a regular tree of depth n we determine the limiting law of the time to visit every vertex, for every fixed positive initial weight. In the random environment representation, division by the total mass leaves a mixed Fréchet law with a power correction in n. We also obtain a deterministic normalization. In one regime it involves two different extremes of the same branching random walk. The conditional distribution of the cover time retains randomness even after conditioning the limit on the original environment. We identify the joint limit with the maximal mean hitting time and compute the almost sure exponential rate of relaxation. The proof replaces the last few levels by independent covering problems. We also obtain the exponential rates of every finite positive moment, including a range where the limiting law has infinite moments.

## Full Text

AIRR.SCIENCE · ARR-2026-65M4GBB2DV8FH8GT v1 [Mathematics] 18 Dec 2026

PROBABILITY

/

RANDOM ENVIRONMENTS

Cover times for reinforced walks
on regular trees
Lluis Eriksson
Abstract. A walk chooses edges in proportion to their weights and adds one to the weight
of each edge it crosses. On a regular tree of depth n we determine the limiting law of the
time to visit every vertex, for every fixed positive initial weight. In the random environment
representation, division by the total mass leaves a mixed Fréchet law with a power correction
in n. We also obtain a deterministic normalization. In one regime it involves two different
extremes of the same branching random walk. The conditional distribution of the cover time
retains randomness even after conditioning the limit on the original environment. We identify
the joint limit with the maximal mean hitting time and compute the almost sure exponential
rate of relaxation. The proof replaces the last few levels by independent covering problems. We
also obtain the exponential rates of every finite positive moment, including a range where the
limiting law has infinite moments.

1 An example at the transition
Start at the root of the binary tree with all edge weights one. Let Tn count steps until every
leaf at depth n has been reached. There is a positive, finite, nonconstant random variable Y
such that
6.50853151 < α < 6.50853152,
nβ
Tn =⇒ Y,
exp(αn)
7.99854844 < β < 7.99854845.
The mean of Tn is already infinite at depth one. For every order between 0.301 and 0.499, the
moment exists at every depth but diverges under this normalization. In the associated random
reversible network the relaxation time grows as 4n+o(n) . This particular initial weight is the
transition between two mechanisms for slow relaxation.
Problem 1.85 on the American Institute of Mathematics workshop list [1] reads “Cover,
relaxation, and hitting time for reinforced walks.” We address this question for linear edge
reinforcement on finite regular trees. The cover time is for the original walk. Hitting and
relaxation parameters refer to the Markov chain after sampling its environment. Averaging that
chain over environments gives a process with memory.
Two features of a tree slow the walk in different ways. A path of very small conductance
delays the first visit to its endpoint. A branch of large total conductance can keep the walk
away from the rest of the tree. In the example above both features matter, and each requires
its own logarithmic correction to the logarithm of the cover time. Theorem 1 gives their joint
limit, Theorem 2 describes relaxation, and Theorem 3 quantifies the effect of rare environments
on moments.

1


Lluis Eriksson

Cover times for reinforced walks on regular trees

2 Two speeds and a volume scale
The tree is truncated at generation n. Each nonleaf has b ≥ 2 children. Initially each undirected
edge weighs 2a, where a > 0. Every crossing adds one to the shared edge weight. On each
departure choose an incident edge proportionally to its current weight. Couple the environments
at all depths using an infinite tree with root o.
At each vertex take independent gamma variables H of shape a + 1/2 and G1 , . . . , Gb of
shape a, all with rate one. These vectors are independent across vertices. For a child ui define
S(o) = 0,

S(ui) = S(u) + log(Hu /Gu,i ),

c(ui) = e−S(ui) .

Use c(x) as the conductance from x to its parent. Write π(x) for the sum of incident conductances
P
in the tree of depth n, Mn = x π(x), and P for the walk choosing edges proportionally to
conductance. Let G be the sigma field of all the gamma variables. Write Pω , Eω for conditioning
on G.
This is Pemantle’s urn representation [2]. Indeed, before a first departure the parent edge
has one extra crossing. Between successive departures from a vertex the chosen edge is crossed
exactly twice there, once in each direction. Thus the outgoing choices have Pólya reinforcement
two. Integrating an independent Dirichlet row with parameters equal to the initial outgoing
weights divided by two gives exactly these successive conditional probabilities. At the root Ho
cancels. Its inclusion makes all displacement laws identical. At leaves there is only one possible
choice.
Put L = log b and define, for −a < t < a + 1/2,
λ(t) = log E

e−tS(x) = L + log

X
|x|=1

Γ(a + t)Γ(a + 1/2 − t)
.
Γ(a)Γ(a + 1/2)

(1)

The siblings share a denominator in the conductance ratios. The proof uses independence
between families. All logarithms are natural. Set
κ(t) = λ(−t),

θ = arg min
0<t<a

κ(t)
,
t

λ(t)
,
t
0<t<a+1/2

q = arg min

v = κ′ (θ),

f = λ′ (q).

Both minimizers are interior and unique. Each ratio tends to infinity at both ends, and for
either numerator g, tg ′ (t) − g(t) is strictly increasing on the positive interval. In particular
v = κ(θ)/θ > µ := κ′ (0) > 0 and f = λ(q)/q. Define
A0 = 1,

An = evn n−3/(2θ)

(n ≥ 1),

F = max{0, λ(q ∧ 1)/(q ∧ 1)}.

The sign of f is the sign of λ(1/4) by the symmetry about 1/4. If f ≤ 0, then q ≤ 1/4. In
particular F = 0 precisely for f ≤ 0.

2


Lluis Eriksson

Cover times for reinforced walks on regular trees

3 Limit laws
Let Hn = maxx,y Exω σy for the hitting time σy of y. Write Un = maxx Exω σo and tn =
1/(1 − λ2 (P )), with eigenvalues in decreasing order. Thus tn is also the relaxation time for the
chain with holding times of mean one and exponential law. The discrete chain has period two.
st

A stable limit Xn −
→ X here means E[Bg(Xn )] → E[Bg(X)] for every bounded continuous
g and every bounded G measurable B. In formulas involving this convergence, the right side
is defined on an extension of the original probability space. Let DR and DC be the positive
derivative martingale limits for the positions
VR (x) = θ(v|x| − S(x)),

VC (x) = q(f |x| + S(x)).

In either case the martingale at generation j is

|x|=j V (x)e

P

−V (x) .

Theorem 1. There are constants cT , cH ∈ (0, ∞) depending only on a, b.
Lω (Tn /(Mn An )), there is joint stable convergence
(

Eω Tn
Hn Mn
Qn ,
,
,
Mn A n M n A n m n

)

st

(

−
→ Q,

Z

(2)

For Qn =

)

x Q(dx), J, W .

The measure coordinate has the weak topology on probability measures on [0, ∞). The mean
R
x Q(dx) is finite and positive almost surely. For θ ≤ 1 its conditional expectation given G is
infinite, as explained in Section 12. For x > 0,
E[Q([0, x]) | G] = exp(−cT DR x−θ ),

P(J ≤ x | G) = exp(−cH DR x−θ ).

(3)

The pair (Q, J) is conditionally independent of W given G. The conditional law of Q given G is
nonconstant. The deterministic scales and limits for volume are as follows, with s ≥ 0.
Condition

mn

Description of W

f ≤0
f > 0, q < 1
q=1
q>1

1
ef n n−3/(2q)
eF n n−1/2
eF n

M∞ < ∞
E[e−sW | G] = exp(−cM DC sq )
2hDC /(1 − e−F )
2Z∞ /(1 − e−F )

Here cM > 0, h = (2/(πq 2 λ′′ (q)))1/2 with π the circle constant, and Z∞ in the last line is
P
the limit of e−F n |x|=n c(x). All four limits are positive and finite. In particular, with E an
independent exponential of mean one,
Tn
=⇒ W (cT DR /E)1/θ .
mn An

3


Lluis Eriksson

Cover times for reinforced walks on regular trees

Theorem 2. Almost surely in the environment,
log Mn
lim
= F,
n→∞
n

⎧

⎨2L
log Un
log tn
lim
= lim
= G :=
n→∞
n→∞
⎩F
n
n

µ > 2L,
µ ≤ 2L.

Moreover G < F + v. At each fixed depth n ≥ 1 and for p > 0 the original walk satisfies
ETnp < ∞ exactly when p < a.
The symmetry in (1) gives λ(1/2) = L and λ′ (1/2) = µ. Consequently µ > 2L is equivalent
to q < 1/2. Here F < 2L. In the other regime q ≥ 1/2, F > 0 and F ≤ 2L. At equality q = 1/2
and F = 2L. The strict gap follows from v > µ in the first case and v > 0 in the second.
Background. Andreoletti and Debs [3, Theorem 1.1] study the deepest generation entirely
visited by time n on a surviving Galton Watson tree. Their condition (1.1) bounds the ratios
Ai above and away from zero. They treat both positive and null recurrence. The coefficient of
log n is 1/γe in their cases (1.2) to (1.4) and 1/(γe min(κ, 2)) in case (1.5), in their notation. Our
finite trees reflect at the leaves, the ratios have unbounded support and the volume enters the
fluctuation law.
For comparison see the ordinary binary tree [4]. With bias measured by the ratio of the
parent probability to that of a particular child, Bai [5, Section 1.1] treats ratios above one
on truncated supercritical Galton Watson trees, and Croydon [6, equation (1)] treats ratios
below one on binary trees. Here even sibling discovery times can be strongly dependent. For
independent terminal shifts of a branching random walk see Ghosh and Mallein [7, Theorem
1.7].
Proof strategy. We first use the local time at the root as a clock. At a cut k levels above
the leaves, each subtree has a random amount of local time it needs for coverage. Replacing
the actual local times there by the common root time turns the problem into a maximum with
independent marks. The error becomes small as k grows because the sum of sufficiently high
powers of the path resistances is tight on its natural scale.
The other end of the branching random walk supplies the volume factor. We separate the
two ends by the signs of their early displacements. Finally a bound on the worst return time
converts local time into steps. The proof of this bound also identifies which subtrees determine
relaxation.

4


Lluis Eriksson

Cover times for reinforced walks on regular trees

4 Excursions and a cut across the tree
Give the chain independent exponential holding times of mean one. Normalize occupation time
at u by dividing by π(u). Let τ (t) be the right continuous inverse of normalized time at o and
let Lu (t) be normalized time at u up to τ (t). Thus Lo (t) = t. Let Cn be the root clock reading
on the excursion that completes coverage, and put
R(u) =

X

eS(x) ,

o̸=x⪯u

Rn = max R(u).
|u|=n

Here x ⪯ u includes u itself.
Lemma 1. For every u ̸= o and s ≥ 0,
−sLu (t)

Eω e

ts
,
= exp −
1 + sR(u)
(

)

Pω (u unvisited at τ (t)) = e−t/R(u) .

For 0 < η < 1, the probability that |Lu (t) − t| > ηt is at most 2 exp(−η 2 t/(8R(u))).
Proof. Run independent Poisson processes on normalized time at each vertex, one per directed
incident edge of rate its conductance. Their superposition gives the required holding times and
choices. For an edge of resistance r the downward departures before l units of parent time are
Poisson of mean l/r. Each earns an independent exponential amount of child time with mean r
before the return, since the upward clock runs only at that child. Thus the Laplace exponent
per unit of parent time is s/(1 + rs). The processes below that child use fresh clocks. The
transforms compose by adding resistances. This proves the formula and its atom at zero by
taking s to infinity. A visit gives positive time almost surely.
For either sign of z with |z|R(u) < 1 the centered log moment generating function is
tR(u)z 2 /(1 − zR(u)), by the same compound Poisson law. Taking z = ±η/(4R(u)) and applying
the exponential Markov bound proves the assertion.
A simultaneous comparison. Fix 1 ≤ k < n and put j = n − k. At every u of depth j,
(u)
the normalized time needed to cover its descendants is eS(u) Ck . Indeed local times for the
isolated subtree are divided by conductances in the tree relative to c(u), so returning to the
(u)
parent merely pauses its downward clocks. The marks Ck use the relative environment below
u and the downward and return processes there. The clocks determining Lu (t) at the cut use
only processes on the other side, including the process from u to its parent.

5


Lluis Eriksson

Cover times for reinforced walks on regular trees

Define the approximations
(u)

(u)

Cbn,k = max eS(u) Ck ,

b n,k = max eS(u) R .
R
k

|u|=j

|u|=j

The marks are independent and identically distributed across cut vertices, independently of the
environment through generation j. Within each mark, keep the same environment for resistance
and for all independent runs of the walk.
o
Root time t
Cut times Lu (t)

Ck

Ck

Ck

Independent subtrees
with relative clocks

Ck

Figure 1. Each point of the cut has its own time and its own requirement. The estimates control all
the times before comparing the requirements.

Except on an event of conditional probability at most
(

)

η2t
2
exp −
,
8R(u)
|u|=j

(4)

{Cbn,k ≤ (1 − η)t} ⊆ {Cn ≤ t} ⊆ {Cbn,k ≤ (1 + η)t}.

(5)

X

we have the inclusions

Indeed, by the Poisson construction coverage is equivalent to every local requirement being
met. Deterministic positive clock thresholds cause no ties, since the first arrival processes have
continuous waiting times. For resistance the corresponding estimate is deterministic,
b n,k ≤ Rj .
0 ≤ Rn − R

The error in (4) uses no independence among the cut times.
For fixed k, both marks have finite moments of every order 0 < p < a. For resistance this
follows by summing finitely many path products. For the clock use the union bound
Pω (Ck > t) ≤

X

exp(−t/R(u))

(6)

|u|=k

and integrate against ptp−1 dt. This also explains why the moment interval θ < p < a will be
useful.

6


Lluis Eriksson

Cover times for reinforced walks on regular trees

5 The branching estimates
We state two estimates from Madaule [8], arXiv 1107.2543v5 of 31 August 2015. The source
equation numbers and page links below refer to that version. Take either V in (2). The tree
starts with one particle at zero. Each particle independently produces a copy of the same point
P
process of relative displacements. In a single family write 1 for summation over the children
and put
X
X
e =
X=
e−V ,
X
V+ e−V ,
log+ x = log(1 ∨ x).
1

1

The hypotheses on p. 2 and p. 3 are
E

X

1 > 1,

EX = 1,

E

1

X

V e−V = 0,

(1.1)

1

the displacement point process is nonlattice,
E

X

V 2 e−V < ∞,

E[X(log+ X)2 ] < ∞,

e log X]
e < ∞.
E[X
+

(1.4)
(1.5)

1

Verification for both signs. Here 1 1 = b and the siblings can share H. For (g, r) = (κ, θ)
or (λ, q) respectively,
X
Φ(t) := log E
e−tV = g(rt) − rtg ′ (r).
P

1

Thus Φ(1) = Φ′ (1) = 0. Finiteness near one gives the tilted second moment by differentiation,
with variance Φ′′ (1) = r2 g ′′ (r) > 0. For small δ > 0, EX 1+δ ≤ bδ exp(Φ(1 + δ)) < ∞, and
e ≤ b/e. These imply both logarithmic conditions. The gamma ratios have densities, giving
X
(1.4). Survival is certain. The derivative martingale converges almost surely to D ∈ (0, ∞) by
Theorem B of Aïdékon and Shi [9], and the additive martingale tends to zero almost surely.
The extremal process. For |u| = j ≥ 1 put Xu = V (u) − (3/2) log j. Theorem 1.1 of [8] gives
joint convergence of the process at Xu + log D and the derivative martingale to independent
limits. The martingale can be replaced by D by almost sure convergence. Translating back by
− log D therefore gives, in the vague topology,
X
|u|=j

δXu =⇒

X X

δxi +d ,

center intensity given D = ρD ex dx.

(7)

i d∈Di

The centers are conditionally Poisson with ρ > 0. Decorations are independent copies of a point
process on [0, ∞) independent of the centers and D. Multiplicities are retained. The law and ρ
may differ for the two choices of V .

7


Lluis Eriksson

Cover times for reinforced walks on regular trees

A uniform bound for the whole generation. For fixed γ > 1 define
Pj,γ :=

X

e−γXu = j 3γ/2

|u|=j

X

fj,γ .
e−γV (u) = W

|u|=j

fn,β on p. 2 and p. 4 of [8], with (n, β) = (j, γ).
The last equality uses the definitions of Wn,β and W
This sum contains every particle, with no derivative martingale shift.

Madaule, Proposition 2.1, p. 5, equation (2.1). Under (1.1) and (1.5), for fixed β > 1
there exists c1 > 0 such that
fn,β ≥ eβx ≤ c1 (1 + x)e−x
P W
(

)

(n > 1, x ≥ 1).

(M1)

In particular the bound is uniform in n, x. We allow c1 to depend on the displacement law and
β. The proposition does not require the additional hypothesis (1.4) used for the point process.
For 0 < p < 1/γ integrate the tail, bounding the probability by one through eγ and setting
t = eγx above that threshold. For j > 1 this gives
p
EPj,γ
=

Z ∞

pt

p−1

0

P(Pj,γ > t) dt ≤ e

pγ

+ c1 pγ

Z ∞
1

p
For j = 1 use p < 1 and 0 < pγ < 1 to obtain EP1,γ
≤E
convexity on [0, 1]. Thus
p
sup EPj,γ
<∞
j≥1

(1 + x)e−(1−pγ)x dx.
−pγV
1e

P

(γ > 1, 0 < p < 1/γ).

= exp(Φ(pγ)) < ∞ by
(8)

This implies supj P(min|u|=j Xu < −A) ≤ Ce−pγA for A > 0. In the other direction a bound on
the minimum alone would leave the total contribution of large positive positions uncontrolled.
For example, for h > γ we will use
X

e−hXu ≤ e−(h−γ)A Pj,γ .

Xu >A

The minimum law of Aïdékon [10, Theorem 1.1] and the uniform left tail also show that (7) is
nontrivial. Indeed a fixed compact interval contains the minimum with probability bounded
away from zero for all large j.

8


Lluis Eriksson

Cover times for reinforced walks on regular trees

The centered walk at criticality. Let B start at x under Px and have independent
P
increments with common law ν(dy) = E 1 e−V δV (dy). By (1.1) and (1.5) this is a centered
probability law of finite variance, here strictly positive. This is the walk of [8, equation (4.1)]
on p. 10. We use B for the walk called S there to distinguish it from the tree potential.
Madaule, Lemma 4.3(i), p. 12, equation (4.6). For this centered walk of finite variance
there exists α1 > 0 such that
(

Px

)

min Bi ≥ 0 ≤ α1 (1 + x)n−1/2

0≤i≤n

(x ≥ 0, n ≥ 1).

(M2)

Take q = 1, V = VC and Nj = |u|=j e−VC (u) . A particle ever below −x forces supj Nj > ex , of
probability at most e−x by the maximal inequality for this nonnegative martingale starting at
(x)
one. Let Nj retain only particles whose entire ancestral line stays at or above −x. Successive
weighting of each generation by e−∆VC integrates one increment against ν, so
P

(x)

ENj

= Px

(

)

min Bi ≥ 0 .

0≤i≤j

(x)

Off the crossing event Nj = Nj . Markov’s inequality and (M2) give
P( j Nj > ex ) ≤ (1 + α1 (1 + x))e−x
p

(j ≥ 1, x ≥ 0).

(C)

√
Integration as for (8) yields supj≥1 E( j Nj )p < ∞ for 0 < p < 1. This treats the exponent one
separately from (M1).
Conditioning at a fixed generation. Let Fl be generated by the family vectors at parent
depths 0, . . . , l − 1, so Fl ↑ G. At fixed l the derivative limit for either sign satisfies
D=

X

e−V (u) D(u)

almost surely.

|u|=l

Indeed expansion at depth l gives this sum in the limit since each extra term involving V (u)
times a descendant additive martingale tends to zero. Given Fl , the relative limits D(u) are
independent copies of D. This identity allows us to condition the limiting processes using finite
generations.

9


Lluis Eriksson

Cover times for reinforced walks on regular trees

6 Independent marks and opposite displacements
The following consequence is useful for retaining several observations from the same environment.
Consider independent copies Yu of Y ≥ 0 at generation j, independent of Fj , formed from the
descendant families and auxiliary independent randomness. For r > 0 assume EY r+δ < ∞ for
some δ > 0.
Lemma 2. For t > 0, s ≥ 0 and weights wu = e−Xu /r ,
(

)

P max wu Yu ≤ t

−→ E exp(−DBr (Y )t

|u|=j

)r

(
−r

−d/r

),

Br (Y ) = ρ E sup e

Yd

.

d∈D

Here and below the decoration indices carry fresh independent marks. If r < 1, then also
(

E exp (−s

)r

(

)
X

wu Yu ) −→ E exp(−DKr (Y )sr ),

Kr (Y ) = ρΓ(1 − r) E (

|u|=j

X

e−d/r Yd ) .

d∈D

These are stable limits with the indicated conditional laws. The constants are finite and are
positive if P(Y > 0) > 0.
Proof. Write Ξj for either marked statistic and Ξj (A) for its restriction to [−A, A], with empty
value zero. First take j → ∞ at fixed A > 0. The limit process (7) almost surely has no
atom at either endpoint, by the diffuse center intensity and independence of the countable
decorations. On this interval vague convergence gives convergence of counts and ordered
locations at continuity configurations. Conditional on the locations, integration of a bounded
continuous test against the product mark law is continuous for each fixed count, by dominated
convergence. This includes coincident locations with separate marks. Thus Ξj (A) converges in
law to the same functional Ξ(A) on the independently marked limit.
Choose r < p < r + δ, with p ≤ 1 for sums. For all 0 < s < r, conditional Jensen and the
bound of the p power by the sum of p powers give
s/p

EΞsj ≤ (EY p )s/p EPj,p/r ≤ Cs ,

s/p < r/p.

(T)

Here (8) applies with γ = p/r. The same bound holds for Ξ(A) by truncating the s power and
passing to the limit. Use one marked process for all A. As A ↑ ∞, monotone convergence gives
Ξ(A) ↑ Ξ < ∞ almost surely.
For 1 < γ < p/r let Ξ+
j (A) use only Xu > A. By the same conditional estimate and the right
tail comparison following (8),
p
p −(p/r−γ)A
E[Ξ+
Pj,γ .
j (A) | Fj ] ≤ EY e
s
−(p/r−γ)As/p . Together
Raising to s/p < 1/γ after conditional Jensen bounds E[Ξ+
j (A) ] by Ce
with the left tail bound this proves

lim sup P |Ξj − Ξj (A)| > ε = 0
(

A→∞

j

)

(ε > 0).

Thus bounded Lipschitz tests give Ξj ⇒ Ξ by taking j first, then A.

10


Lluis Eriksson

Cover times for reinforced walks on regular trees

The cluster coefficients. Apply the Poisson formula conditional on D. For a cluster
maximum z, integrating 1{e−x/r z>t} ex over R gives (z/t)r . For a cluster sum z, integration by
parts gives, for s > 0 and 0 < r < 1,
Z
R

(

−x/r

1 − exp(−se

z) e dx = r(sz)
) x

r

Z ∞
0

(1 − e−y )y −r−1 dy = Γ(1 − r)(sz)r .

These identities extend by monotone approximation from finite clusters. Taking the mark and
decoration expectation gives the two coefficients in the lemma. If either relevant coefficient were
infinite, the maximum would exceed every finite threshold or the sum would have zero Laplace
transform for every s > 0, contradicting finiteness of Ξ. Nontriviality of (7) and independence
of the marks give strict positivity for a nonzero mark law.
Stability. For a bounded continuous test g denote the expectation under the limiting law
with D = d by Kg (d). We show for every fixed l that
E[g(Ξj ) | Fl ] −→ E[Kg (D) | Fl ]

almost surely as j → ∞.

(S)

Given Fl , for j > l combine bl independent copies of Ξj−l by the same maximum or sum, each
multiplied by
(
)3/(2r)
j
e−V (u)/r ,
|u| = l.
j−l
This is the exact conditional law of Ξj . Each subtree uses its own descendant marks. For
each fixed realization of these finitely many shifts, ordinary weak convergence just proved
gives the independent subtree limits, with the prefactor tending to one. In the product of
P
their distribution functions or Laplace transforms the new parameter is |u|=l e−V (u) D(u) . The
identity in Section 5 gives (S) after averaging the relative derivative limits. For the unmarked
process (7) the same argument translates each subtree by V (u) + (3/2) log((j − l)/j) and
superposes the independent Poisson centers.
For any bounded G measurable multiplier B, use Bl = E[B | Fl ] first in (S). The error on
either side is at most ∥g∥∞ E|B − Bl |, uniformly in j. Send j → ∞ first and then l → ∞,
using L1 martingale convergence. This proves stability even when the marks use the original
environment below level j.

11


Lluis Eriksson

Cover times for reinforced walks on regular trees

Separating two extremes. We will use the maximum in Lemma 2 for VR , r = θ and, when
f > 0 and q < 1, the sum for VC , r = q. For fixed cut height k use independent copies of a
pair of marks across vertices at generation j = n − k, formed from their respective descendant
families and independent auxiliary randomness. The two marks in a pair may be dependent.
We claim that the two limits are independent conditional on G.
Fix l < j. At depth l retain only families with S(u) > 0 for the resistance maximum and only
families with S(u) ≤ 0 for the conductance sum. For either statistic, by the subtree rescaling in
(S) and (T), the expected s power of the omitted contribution is at most
(

Cs

j
j−l

)3s/(2r)

E

X

e−sV (u)/r 1{wrong sign at u} ,

0 < s < r.

(9)

|u|=l

For the sum we use s < q < 1. For the maximum the bound holds also for s ≥ 1 in the stated
range.
On the omitted resistance families insert e−ξS(u) ≥ 1, and on the omitted conductance
families insert eξS(u) ≥ 1. Dropping the indicators bounds the expectations in (9) respectively
by
exp{l(κ(s − ξ) − sv)},
exp{l(λ(s − ξ) − sf )}.
At s = r the respective exponents per level vanish at ξ = 0 and have derivatives −v < 0 and
−f < 0. In each case fix a small ξ > 0, then take s < r close enough to r to make the exponent
strictly negative. Consequently each omission vanishes in probability as j → ∞ followed by
l → ∞. The constants may depend on k.
Joint tests. Let gj , hj be the values of fixed bounded Lipschitz functions g, h on the full
maximum and sum. Their retained versions are independent given Fl since they use disjoint
families. For bounded B measurable in G put Bl = E[B | Fl ]. Then
lim lim sup E[Bl gj hj ] − E Bl E(gj | Fl )E(hj | Fl ) = 0.
[

l→∞

]

j→∞

Indeed replacing full by retained tests in both terms costs at most a constant times the sum of
their L1 differences, which vanish in this order by boundedness and (9). At fixed l use (S) on
the second term for each sign. Then l → ∞ gives E[BKg (DR )Kh (DC )] by bounded martingale
convergence, with the respective kernels of Lemma 2. Replacing Bl by B in the first term costs
uniformly O(E|Bl − B|). Product tests determine the joint law by marginal tightness. This
proves conditional independence of the two limits without assuming independence of DR and
DC .

12


Lluis Eriksson

Cover times for reinforced walks on regular trees

7 Removing the cut
For p > θ there is a uniform moment bound
[(
)s/p ]
X
[
]
sup E [(
(R(u)/An )p ) ] < ∞
n≥1

(0 < s < θ).

(10)

|u|=n

Indeed κ(θ) = vθ > L since κ′ (0) > 0, so v > L/p. At a distance i above level n each edge
resistance repeats bi times. For j = n − i ≥ 1 the ℓp size of that level’s contribution, divided by
An , is exactly
)1/p

(

Aj ( X S(u)
bi/p
(e
/Aj )p )
An |u|=j

= bi/p

Aj 1/p
P
An j,p/θ

(V = VR ).

Here (8) applies with exponent s/p < θ/p. For s < 1 and p ≥ 1 take the ℓp triangle inequality
over levels, then use subadditivity at power s. For p < 1 apply subadditivity first at power p,
then at s/p. For s < 1 this bounds the expectation in (10) by
C

n−1
X(
i=0

i/p An−i

b

An

)s

≤C

X

e−s(v−L/p)i (1 + i)3s/(2θ) < ∞.

i≥0

For 1 ≤ s < θ, apply the triangle inequality in Ls after the ℓp triangle inequality. The bound
for the Ls norm is then the same last series with the two factors s in the exponents replaced
by one. Thus Rn /An is tight. By (6) so is Cn /An , because e−x ≤ Cp x−p for x > 0. Both are
bounded away from zero in probability. For Rn use the largest final edge and the minimum law
for VR . For Cn use the first visit to a leaf maximizing R(u), whose root clock is exponential
with mean Rn by Lemma 1.
Error at the cut. Take t = xAn , x > 0, in (4), and write j = n − k. Apply the same
exponential bound to all summands, cap the probability at one and use min(1, y) ≤ y s/p . The
unconditional error is at most
[(
)s/p ]
X
[
]
E [(Cp (η 2 xAn )−p
R(u)p ) ] ≤ Cp,s (η 2 x)−s (Aj /An )s .

(11)

|u|=j

Also P(Rj > ηxAn ) is bounded by the same expression with η in place of η 2 , by (10). For fixed
k the ratio Aj /An tends to e−vk . Taking n first avoids any moment assumption uniform in the
depth of a mark.

13


Lluis Eriksson

Cover times for reinforced walks on regular trees

Joint clock laws. Take d independent walks given the same environment, with clock
[i]
requirements Cn . Fix thresholds x1 , . . . , xd , y > 0 and let
{

}

Yn = max Rn /y, max Cn[i] /xi .
1≤i≤d

Either group of coordinates may be omitted. For the corresponding cut statistic Ybn,k , Lemma 2
gives the stable limit
P(Ybn,k /An ≤ t) −→ E exp(−DR bk t−θ ),

bk = e−θvk Bθ (Yk ).

Here Yk uses a fresh tree with all coordinates inside the same mark. It has a moment of
order strictly between θ and a by (6). The factors follow from eS(u) /An = (Aj /An )e−Xu /θ with
V = VR .
Existence of the constants. For t > 0, 0 < η < 1, compare {Yn ≤ tAn } with the cut events
at (1 ± η)tAn . The lower inclusion for resistance uses Rn−k ≤ ηytAn . Together with (5) and
(11), the error in probability has upper limit at most ∆k = C(η 2 t)−s e−svk , where C may depend
on the fixed thresholds. For a G measurable multiplier 0 ≤ B ≤ 1, write
an (t) = E[B1{Yn ≤tAn } ],

H(b, t) = E[B exp(−DR bt−θ )].

First take n → ∞ at fixed k, η. Stability for the cut and continuity at positive thresholds give
H(bk , (1 − η)t) − ∆k ≤ lim inf an (t) ≤ lim sup an (t) ≤ H(bk , (1 + η)t) + ∆k .
n

n

Next pass along any subsequence with bk → B in [0, ∞]. Finally send η to zero. This proves
an (t) → H(B, t) with the natural endpoint conventions. For B = 1, tightness and the lower
bounds above exclude B = ∞ and B = 0 respectively. Strict decrease in B gives uniqueness. In
particular
cT = lim e−θvk Bθ (Ck ),
cH = lim e−θvk Bθ (Rk ).
(12)
k→∞

k→∞

The same calculation identifies all joint laws. Indeed take t = 1 and vary the thresholds to
test rectangles. The coordinate laws are tight with continuous limits, so every subsequential
limit gives zero mass to the rectangle boundaries. The multiplier version then gives joint stable
convergence for every fixed number of runs. No limit in the number of runs is needed.

14


Lluis Eriksson

Cover times for reinforced walks on regular trees

The random conditional law. Put Q0n = Lω (Cn /An ) and let ω denote the countable
gamma array in its product topology. We prove that
(ω, Q0n , Rn /An ) =⇒ (ω, Q, J).
First the averaged measures EQ0n are tight by tightness of Cn /An . Given δ > 0 choose compact
intervals Ij with supn EQ0n (Ijc ) ≤ δ 2−2j . With probability at least 1 − δ all outside masses are
at most 2−j for j ≥ 1, by Markov’s inequality and a union bound. These constraints are closed
by lower semicontinuity of the masses of open sets. Together they give uniform tightness, hence
a compact family by Prokhorov’s theorem. The array has fixed law and the resistance is tight,
so joint subsequential limits exist.
For bounded continuous gi , h and bounded continuous B of the array, conditional independence
gives
[
]
[
]
E Bh(Rn /An )

d Z
Y

gi dQ0n = E Bh(Rn /An )

i=1

d
Y

gi (Cn[i] /An ) .

i=1

The right side converges by the fixed d result. The left side passes to any joint subsequential
limit. Choose the gi from a countable determining class with values in [0, 1] and allow repetitions.
We obtain all mixed moments of each finite list of integrals against tests of the other coordinates.
Polynomials are dense on the corresponding cubes. Hence these tests determine every finite list
jointly with the array and resistance, and thus determine the entire joint law. Approximation
in L1 of the fixed array law extends the result to bounded measurable multipliers. Taking d = 1
recovers (3).
The mean. At fixed K the map ν 7→ mK (ν) = (x ∧ K) ν(dx) is bounded and continuous.
For p > max(1, θ), (6) gives
R

m∞ (Q0n ) − mK (Q0n ) =

Z ∞
K

Q0n ((x, ∞)) dx ≤

Cp K 1−p X
(R(u)/An )p .
p − 1 |u|=n

By (10) the right side tends to zero in probability uniformly in n as K grows. Thus the full
means are tight. For every K and t > 0, P(mK (Q) > t) ≤ lim inf n P(m∞ (Q0n ) > t) by the open
set inequality. Letting K grow and then t grow proves m∞ (Q) < ∞ almost surely. Bounded
Lipschitz tests now give joint stable convergence with the mean by taking n → ∞ at fixed K,
then K → ∞.

15


Lluis Eriksson

Cover times for reinforced walks on regular trees

8 Adding the conductance volume
Put Zj = |u|=j e−S(u) , Z0 = 1, and Pn∗ = nj=0 Zj . Then Mn = 2(Pn∗ − 1). We give the
four volume limits from Theorem 1. In the only case where the volume does not converge in
probability on its stated scale, the independence argument of Section 6 is essential.
P

P

The range q < 1. Write dj = ef j j −3/(2q) for j ≥ 1, d0 = 1. For VC we have Zj /dj = Pj,1/q
for j ≥ 1. Thus (8) with γ = 1/q gives
sup E(Zj /dj )s < ∞
j

(0 < s < q).

(13)

For f ≤ 0 choose 2q/3 < s < q. The series of EZjs converges even at f = 0. Hence M∞ is finite
almost surely by subadditivity.
Suppose f > 0. For fixed k put j = n − k ≥ 1. The normalized contribution from levels j
through n and its limiting conditional Laplace transform are
∗
Vn,k
=

2 X −S(u) ∗ (u)
e
(Pk ) ,
dn |u|=j

exp(−DC χk sq ),

χk = e−qf k Kq (2Pk∗ ).

Indeed the marks have a moment of order p with q < p < min(1, a + 1/2) by (1), so Lemma 2
applies with dj /dn → e−f k . By (13) and n/(n − i) ≤ 1 + i for 0 ≤ i < n, for 0 < r < q,
∗ r
E|Mn /dn − Vn,k
| ≤ Cr

X

e−rf i (1 + i)3r/(2q) .

i>k

The same sum from i = 0 bounds the full moment. For x, y ≥ 0, |e−sx − e−sy | ≤ sr |x − y|r , so
the transform error is at most sr times this bound. Take n → ∞ first and then any subsequence
with χk → cM in [0, ∞]. Tightness excludes infinity and the positive final level limit from
Lemma 2 excludes zero. Strict decrease of E exp(−DC cM sq ) in cM for s > 0 proves uniqueness.
∗ ) with 0 ≤ B ≤ 1 measurable
Joint limit. Multiply the clock comparison by B exp(−sVn,k
in G. At fixed k, η take n → ∞, then remove the depth l restriction as in Section 6. The two
bounding kernels now contain the extra factor exp(−DC χk sq ). The preceding error estimate
permits Mn /dn in the middle term. Let k → ∞, then η ↓ 0, to obtain

lim E[B1{Yn ≤tAn } e−sMn /dn ] = E[B exp(−DR Bt−θ − DC cM sq )].
n

For each fixed number of runs the rectangle and Laplace tests determine the joint law. The
measure and mean arguments of Section 7 now apply with volume included, proving the
conditional independence in Theorem 1.

16


Lluis Eriksson

Cover times for reinforced walks on regular trees

The range q ≥ 1. Here F = λ(1) > 0 and Nj = e−F j Zj is a nonnegative martingale. If
q > 1, choose 1 < p ≤ 2 sufficiently near one that the moment is interior and λ(p) − pF < 0,
using λ′ (1) < F . Conditional on Fj , the increment Nj+1 − Nj is a sum of independent centered
variables with factors e−F j−S(u) and a common residual law N1 − 1. Its unconditional p moment
in absolute value is bounded by
2p E|N1 − 1|p exp j(λ(p) − pF ) .
(

)

Indeed subtract independent copies by Jensen, randomize signs by symmetry, and bound the
conditional p moment over signs by the second moment to power p/2, then by the sum of
absolute p powers. The increments are summable in Lp norm. The limit Z∞ has mean one, and
is positive since its probability of being zero equals its own bth power by the branching identity.
Summing with geometric weights now proves the last line of the volume table almost surely.
√
At q = 1, Aïdékon and Shi [9, Theorem 1.1] give j Nj → hDC in probability. For r = ⌊n/2⌋
√
the maximum of n Nj for r ≤ j ≤ n is tight by the martingale maximal inequality conditional
√
on Fr . Indeed the bound at level K is min(1, nNr /K) after conditioning. The contribution
√
from j < r to n e−F n Pn∗ vanishes almost surely because Nj converges almost surely to a finite
limit. The tight maximum times a geometric tail takes care of r ≤ j < n − k. The final fixed
number of levels converges jointly in probability, giving the factor 2/(1 − e−F ) after k → ∞.
Exponential growth almost surely. When F = 0 we already have the result. For F > 0
put p = q ∧ 1. Subadditivity gives EZjp ≤ epF j , so Markov’s inequality and summability yield
the upper rate F for Mn .
For the lower bound take l = ⌊εn⌋ with 0 < ε < 1. Almost surely, eventually all |u| = l have
S(u) ≤ Cl for a fixed sufficiently large C, by the first moment bound exp(l(κ(t) − tC)) with any
t ∈ (0, a). The bl independent relative volumes at depth n − l each exceed exp((F − ε)(n − l))
with probability tending to one by the volume limits. The chance none does is summable.
Multiplication by e−Cl and then taking ε down to zero through a sequence proves the lower
rate. The same proof holds in every fixed descendant tree simultaneously.

17


Lluis Eriksson

Cover times for reinforced walks on regular trees

9 Relaxation and hitting the root
For u ̸= o let m(u) be the sum of the vertex masses π in the subtree rooted at u. Put
B(u) =

X
m(u)
=1+2
eS(u)−S(z) ,
c(u)
u≺z, |z|≤n

Bn = max B(u).
u̸=o

The edge entering u contributes only once to m(u). The conditional expected time to hit the
parent from u equals B(u). Indeed sum the hitting equations multiplied by π over that subtree.
The internal currents cancel, leaving only c(u) times the value at u. The same argument on the
other side gives (Mn − m(u))/c(u) for the reverse direction. Thus
Bn ≤ Un ≤ nBn ,

|Hn − Mn Rn | ≤ Un .

(14)

For the second comparison, sum the two directional times along any root path to obtain Mn R(u).
The outward trip to a maximizing leaf costs at least Mn Rn − Un in expectation, and routing
any pair via the root costs at most Un + Mn Rn .
The variational characterization of the spectral gap gives
B(u)(1 − m(u)/Mn ) ≤ tn ≤ nBn .

(15)

For the lower bound test the indicator of the subtree. For the upper bound replace the mean
in the variance by the root value, then apply Cauchy Schwarz along each path. The squared
increment at u receives coefficient at most nm(u) in the resulting sum with unnormalized masses.
The Dirichlet form in the same normalization has coefficient c(u). In particular two disjoint
subtrees of large B(u) suffice for the lower bound, because one has at most half the mass.
Upper bound at every depth. For 0 < p ≤ 1 in the moment domain and |u| = l,
EB(u)p ≤ 1 + 2p

n−l
X

eiλ(p) .

i=1

If q ≥ 1/2, choose p = q ∧ 1 so λ(p) = pF ≥ L. Otherwise take p = 1/2 so λ(p) = L = pG. In
either case
EBnp ≤ Cn2 epGn .
It follows almost surely that lim sup n−1 log Bn ≤ G. When q ≥ 1/2 any two distinct children
of the root have B(u) of exponential rate F by the volume growth just proved. Equations (14)
and (15) then finish the relaxation and return assertions in that range.

18


Lluis Eriksson

Cover times for reinforced walks on regular trees

10 Large descendant masses below a small edge
Suppose now that µ > 2L. We give the deviation estimate that explains the rate 2L even when
F = 0. In a fresh tree put Y (u) = −S(u) and
Wj∗ =

X

exp(Y (u)/2 − jL).

|u|=j

This is a martingale of mean one by symmetry in (1). For every small δ > 0 and all sufficiently
large j,
(
)
P max Y (u) ≥ (µ − δ)j

≥ 12 exp − j(µ/2 − L + δ) .
(

|u|=j

)

(16)

Proof. Under a new law choose a distinguished line of descent. At each step sample its family
and a child i with joint density exp(Y (i)/2 − L) against the original family law times counting
measure on the children, using Y (i) for the displacement at this step. Leave all families off
the line unchanged. Multiplication and summation over lines shows that the marginal density
through level j is Wj∗ . On the line the increments are independent with mean λ′ (1/2) = µ.
Write Yi∗ for the partial sums on the line. At step i let A∗i be the sum over siblings of
exp(displacement/2 − L). Under the new law log+ A∗i is integrable. Indeed the family density is
W1∗ and this has a moment above one under the original law since 1/2 < a + 1/2. Consequently
max |Yi∗ − µi| = o(j),
i≤j

max log+ A∗i = o(j)
i≤j

almost surely by the strong law and tail summability. Conditional on the families and choices
along the line, the mean of Wj∗ under the new law equals
exp(Yj∗ /2 − jL) +

j
X

∗
exp(Yi−1
/2 − (i − 1)L) A∗i .

i=1

This uses independence of all further descendants of siblings, without separating the sibling
displacements. Since µ/2 > L, this expression is at most exp(j(µ/2 − L) + o(j)). Conditional
Markov bounds show that with probability tending to one, Wj∗ ≤ exp(j(µ/2 − L + δ)) and
Yj∗ ≥ (µ − δ)j. Changing the marginal law back on the event involving the maximum and Wj∗
proves (16).
Choose r < 2L/µ close to 2L/µ and put j = ⌊rn⌋. Apply (16) independently below all bn−j
cut vertices. The expected number of successes grows exponentially for δ small because its
lower exponential rate is L − r(µ/2 + δ) > 0. The binomial probability of fewer than two is
summable. Each success gives B(u) ≥ 2e(µ−δ)j . Let r increase to 2L/µ and δ decrease to zero
through countably many choices. Equations (14) and (15) give both lower rates.

19


Lluis Eriksson

Cover times for reinforced walks on regular trees

11 Returning to step counts
By the strict gap in Theorem 2 and the rates now proved,
Un /(Mn An ) → 0

almost surely.

(17)

Equation (14) already replaces Rn /An by Hn /(Mn An ) in all the joint limits. We make the
other replacements explicitly.
At root time t the elapsed continuous time τ (t) is π(o)t plus a sum of excursion lengths,
with independent Poisson arrivals at rate c(u) for each child u. Each length has the law of
the continuous hitting time of the root from u. Its mean is B(u), because the holding times
have mean one. Its second moment is at most 2Un B(u). Indeed for a hitting time T integrate
2(T − s) over 0 < s < T and bound the conditional mean of the remaining time by Un . Thus
Eω τ (t) = Mn t,

Varω τ (t) ≤ 2Un Mn t.

At each fixed x > 0, τ (xAn )/(Mn An ) − x tends to zero in probability by (17). Monotonicity
and a finite mesh give the same assertion uniformly on any compact interval of x ≥ 0. This also
controls the left limits.
The continuous time of coverage lies between the left and right readings at root time Cn .
Since Cn /An is tight, its difference from Mn Cn divided by Mn An tends to zero in probability.
For the discrete count, the sum of the first j holding times divided by j tends to one almost
surely, using a single independent sequence at all depths. The count is at least bn . This proves
that Tn /(Mn An ) − Cn /An tends to zero in probability. Apply the argument to any fixed number
of runs, or bound the distance of the conditional laws against bounded Lipschitz tests by the
conditional expected absolute difference capped at two.
Conditional means. At fixed n, the root reading Cn is a stopping time in the filtration
revealing complete excursions at their departure times on the root clock. The compensated
process τ (t) − Mn t is a martingale there by independence of subsequent marked arrivals. Stop
at Cn ∧ K and let K grow. Monotone convergence on both sides and (6) give Eω τ (Cn ) =
Mn Eω Cn . This includes the return from the last leaf. By the strong Markov property there
and independence of holding times from the jump chain,
0 ≤ Mn Eω Cn − Eω Tn ≤ Un .
This proves the mean assertion without passing an unbounded test through convergence in law.
The deterministic normalization follows by integrating the conditional law (3) jointly with W .

20


Lluis Eriksson

Cover times for reinforced walks on regular trees

12 What remains random
For every environment, take a leaf maximizing R(u). Its first arrival on the root clock is
exponential with mean Rn , so
Q0n ((x, ∞)) ≥ exp(−xAn /Rn ),

x > 0.

This stochastic domination passes to the joint limit since it can be tested using bounded
continuous increasing functions. Thus Q dominates the exponential law of mean J. In particular
its mean is at least J and it has no mass at zero. Since J has unbounded conditional support
given G, this finite mean cannot be fixed given G. In fact for each fixed x > 0, Q([0, x]) has
conditional essential infimum zero but strictly positive conditional expectation. This proves the
claimed randomness in Theorem 1. The random conditional laws cannot converge in probability
on the original environment space, as any such limit would give a point mass for their stable
kernel.
Two conditional means.
conditional Tonelli give

Although m∞ (Q) =

E[m∞ (Q) | G] =

Z ∞
0

(

R

x Q(dx) is finite almost surely, (3) and

1 − exp(−cT DR x−θ ) dx.
)

The integrand is asymptotic to cT DR x−θ at infinity. Thus the mean after averaging the residual
randomness given G is infinite for θ ≤ 1, including the binary example with initial weight one.
Moments before taking limits. At the root, the probability of choosing the first child on
departure has the beta law with parameters a, (b − 1)a over environments. Conditional on it,
the number of departures up to and including the first choice of this child is geometric. Its p
moment is bounded below by a constant times the inverse p power of this probability when the
latter probability is small. This follows by requiring the first ⌊1/(2x)⌋ trials to fail at success
parameter x. These departures give a lower bound for Tn , proving divergence for p ≥ a.
Conversely, Hn ≤ 2Mn Rn by routing via the root and the commute identity. At fixed depth,
a tour through a deterministic list of leaves thus has conditional expected duration at most
2bn Mn Rn from every start. Markov’s inequality and restarting in blocks of ⌈4bn Mn Rn ⌉ steps
give a geometric upper tail in the number of blocks. Every term in the product of the mass
sum and any path resistance is a constant times c(u)/c(z). Cancel the common prefix. At
a divergence the shared H cancels and the ratio of two independent G variables has finite p
moment for p < a. Remaining factors along disjoint paths have finite p moments by (1), also
when one path is a prefix of the other. The finite sum bound proves the other implication in
Theorem 2.
Consequence for the exponential scale. In probability n−1 log Tn → v + F . The same
convergence holds with Tn replaced by Hn or Eω Tn . These follow from positive finite limiting
variables on the deterministic scale mn An . The earlier exponential comparison with tn therefore
holds for the walk itself as well as for the conditional mean.

21


Lluis Eriksson

Cover times for reinforced walks on regular trees

13 Moment thresholds and exponential rates
The limiting law and the finite tree have different moment thresholds. Between them there can
be two distinct sources of exponential growth.
Theorem 3. Take Xn to be any of Tn , Eω Tn , Hn . For 0 < p < θ, the p moments of Xn /(mn An )
converge to the finite corresponding moments in Theorem 1. For p ≥ θ these normalized
moments tend to infinity. For all 0 < p < a,
⎧

⎨pv
1
lim log EXnp =
n→∞ n
⎩κ(p)

p ≤ θ,
p>θ

+

⎧
⎨pF

p ≤ q,

⎩max{pF, λ(p)}

p > q.

(18)

Write IR (p) and IC (p) for the resistance and conductance summands, respectively. We first
prove the upper estimates.
For example, at a = 1/2 and b = 2, q = a. The conductance contribution therefore stays
linear for every finite moment of Tn . The other term leaves its tangent line at p = θ and curves
upwards. Both terms can curve. For b = 2 and a = 1, λ(1) = log 4 and λ′ (1) = 1 + 2 log 2, so
q < 1 = a. As p approaches one from below both terms then use their curved branches.
The order of the two tangent parameters. We have θ < q. Indeed λ′′ (t) is strictly
increasing with |t − 1/4| on its domain. In the trigamma series each summand is of the form
(c + x)−2 + (c − x)−2 with c = a + 1/4 + i and x = t − 1/4, i ≥ 0. Thus κ′′ (t) > λ′′ (t) for
0 < t < a. Integrating with weight t shows that tκ′ (t) − κ(t) reaches zero first.
A bound without a factor for the number of leaves. Fix r > max(1, a) and put Kn =
P
( |u|=n R(u)r )1/r . Integrate the minimum of one and Cr (Kn /t)r in (6) to obtain Eω Cn ≤ Cr′ Kn .
The expected number of steps to cover from any start is at most Un + Eω Tn ≤ CMn Kn , since
Un ≤ Mn Rn by commute times. Restart in blocks twice this bound rounded up. As Mn Kn ≥ 1,
the geometric bound and (14) give
EXnp ≤ Cp,r E(Mnp Knp ) ≤ Cp,r EMnp EKnp .

(19)

The last step uses opposite monotonicity in every independent gamma coordinate. For a
single coordinate integrate the product of the two function differences at independent copies.
It is nonpositive. Iterating conditional expectations proves the inequality, first for bounded
truncations.

22


Lluis Eriksson

Cover times for reinforced walks on regular trees

By (10), E(Kn /An )p is bounded for p < θ. For θ ≤ p < a, Knp ≤
each path power by the sum of edge powers times nmax(p−1,0) gives
EKnp ≤ nmax(p−1,0)

n
X

p
|u|=n R(u) .

P

Bounding

bn−i eiκ(p) ≤ Cp nmax(p−1,0) enκ(p) .

i=1

Moment bounds for volume. We claim supn E(Mn /mn )p < ∞ for 0 < p < q and an
upper exponential rate IC (p) for all 0 < p < a. For q < 1 the first statement follows from (13),
summing from the last level if f > 0 and using a larger moment in (2q/3, q) if f ≤ 0. For q = 1
we have VC (u) = F j + S(u) at level j, so Nj = e−F j Zj is exactly the martingale in (C). For
√
0 < p < 1 put Cp = supj≥1 E( j Nj )p < ∞ as proved there. By subadditivity,
E(Mn /mn ) ≤ 2 Cp
p

p

n
X

e−pF (n−j) (n/j)p/2 ≤ 2p Cp

j=1

X

e−pF i (1 + i)p/2 < ∞.

i≥0

For p ≤ 1 with p ≥ q, subadditivity over edges gives the upper rate max(0, λ(p)) = IC (p).
For q > 1 and p ≤ 1 use the first moment directly. For p > 1 in the moment domain put
P
uj = EZjp . Decompose at the first generation, writing Zj = i zi for the child contributions.
For nonnegative terms,
X
X p
X p−1
( zi ) p ≤
zi + Cb,p
zi z l .
i

i

i̸=l

This follows by subtracting the largest term to power p and using the mean value theorem. The
mixed first generation moments are finite by Hölder. Independence below the children and
1−1/p
p−1
EZj−1
≤ uj−1 give
1−1/p

uj ≤ eλ(p) uj−1 + Cuj−1 e(j−1)λ(1) .
For any d ≥ λ(1) with pd > λ(p), dividing by epdj gives a bounded sequence by induction, since
the linear coefficient is less than one. Here λ(1) > 0. If 1 < p < q, take d = F . Otherwise let
d decrease to max(λ(1), λ(p)/p). Summing level norms gives the claims since λ(t)/t increases
past q.

23


Lluis Eriksson

Cover times for reinforced walks on regular trees

Convergence and divergence. For p < θ apply (19) at an order strictly between p and θ.
This gives uniform integrability on the stated scale. For p ≥ θ the limiting moments are infinite
R
by (3), positivity of W , conditional independence, and x Q(dx) ≥ J. Bounded truncations
prove divergence. This completes (18) through p = θ and gives the upper bound everywhere.
The cost of a rare path. We supply details for the matching lower bound when θ < p < a.
For a displacement field Y = S or Y = −S write g = κ or g = λ respectively. Suppose
d = g ′ (p) > 0 and h = pd − g(p) > 0. On a tree of depth m, tilt a distinguished line as in
Section 10, now by exp(p ∆Y − g(p)) per selected child. The density on the environment is
∗
Dm
=

X

exp(pY (u) − mg(p)).

|u|=m
∗ ≤ hm + o(m) in the sense that the probability of exceeding (h + ε)m
Under this new law, log Dm
tends to zero for every ε > 0. Indeed the conditional mean calculation of Section 10 has terms
∗ − (i − 1)g(p))A∗ with the new sibling weights. The same proof applies since p is
exp(pYi−1
i
interior. The endpoint satisfies Ym∗ /m → d in probability.

We also need bounds on ordinary volume and resistance in this tilted tree. With probability
tending to one,
m−1 log Mm
m−1 log Rm
Y =S
≤F +ε
≤ max(v, d) + ε
Y = −S ≤ max(F, d) + ε
≤v+ε

(20)

To verify this, along the line Yi∗ = di + o(m) uniformly. The maximum absolute sibling
displacement is o(m) in probability by integrability of the family maximum under the tilt, using
Hölder and the exponential tails of the original displacements. In each of the at most bm sibling
trees of remaining depth l, the relative total conductance including the incoming unit is at most
exp(F l + δm) with probability tending to one simultaneously. Use the (q ∧ 1) moment estimate
E(Pl∗ )q∧1 ≤ (l + 1)e(q∧1)F l and a union bound. Similarly the maximum relative resistance of a
single edge at any depth through l is at most exp(vl + δm) simultaneously, by summing the θ
moments at each level. Multiply by the conductance or resistance at the attachment, and sum
over at most bm + m + 1 groups for volume or m edges for a path. Taking δ small proves (20).

24


Lluis Eriksson

Cover times for reinforced walks on regular trees

Two different children. Work on the event that the conductances entering the first generation
all lie in [1, 2], of fixed positive probability. Apply the preceding construction in the first child
tree with m = n − 1, Y = S, dR = κ′ (p) > v, hR = pdR − κ(p) > 0. Require a leaf with relative
log resistance of its incoming edge at least (dR − ε)m, and the two upper bounds in (20). The
original probability is at least 12 exp(−(hR + ε)m) for large m, by intersecting the event under
∗ ≤ e(hR +ε)m } and changing measure.
the tilt with {Dm
If IC (p) > pF , use the second child tree with Y = −S, dC = λ′ (p) > F and hC = pdC −λ(p) >
0, since p > q and λ(p) > pF . Require a leaf with relative log conductance at least (dC − ε)m
and the upper bounds in (20). The cost is at most hC + ε in the same exponential units.
Otherwise set dC = F, hC = 0 and require the second child volume to have log within εm of
F m, with log path resistance at most (v + ε)m. This has probability tending to one by Theorem
2 and (10). Use the ordinary upper bounds also in every remaining child. All the child events
are independent given the first generation.
On the intersection the expected time from the root to the selected leaf in the first child is
at least
1
2 exp((dR + dC − 2ε)m).
Indeed the final crossing toward that leaf has mean equal to its resistance times the mass outside
the leaf, which includes the second child tree. Thus the same lower bound holds for Hn and
Eω Tn . Also Mn Rn ≤ Cb exp((dR + dC + 2ε)m) by construction.
To include actual cover times even for p < 1, use Eω Tn2 ≤ C(nMn Rn )2 . For this estimate
each vertex has chance at most 2−l of being missed in l blocks of length ⌈2Hn ⌉ from any start.
Sum over at most bn+1 vertices and integrate the resulting geometric tail beyond a constant
times n blocks. Cauchy Schwarz now gives
Pω (Tn ≥ 12 Eω Tn ) ≥

(Eω Tn )2
≥ cb n−2 e−8εm .
4Eω Tn2

Constants here may depend on the fixed b. Combining the probabilities and sending ε to zero
yields the lower rate p(dR + dC ) − hR − hC = IR (p) + IC (p) for all three quantities. This proves
Theorem 3.

25


Lluis Eriksson

Cover times for reinforced walks on regular trees

14 The initial weight one calculation
For b = 2 and a = 1/2, the duplication formula for Γ gives µ = 2 log 2. Thus q = 1/2,
f = F = 2 log 2 and mn = 4n n−3 . Both ends of the branching random walk contribute to the
power. The constants on the first page are
α = v + 2 log 2,

β =3+

3
.
2θ

In this case κ(t) = log 2 + log Γ(1 − 2t) + log Γ(1 + t) − log Γ(1 − t) + 2t log 2. For 0 < t < 1/2
the Taylor series is
κ(t) = (1 + 2t) log 2 +

X ζ(j) (
j≥2

j

2j + (−1)j − 1 tj .
)

For explicit reproducibility the table gives strict lower and upper numerators over the displayed
denominators.
Quantity
θ
v
log 2
α
β

Lower

Upper

Denominator

300087118798
5122237155
693147180
650853151
799854844

300087118799
5122237156
693147181
650853152
799854845

1012
109
109
108
108

Here are details of the rational bounds. Use the first 28 terms of 2 i≥0 3−(2i+1) /(2i + 1) for
log 2, bounding the tail by 9/8 times the first omitted term. For integer j ≥ 2 write
P

(1 − 2

1−j

)ζ(j) =

X
h≥0

−h−1

2

h
X

( )

(−1)

i=0

i

h
(i + 1)−j .
i

Indeed (i + 1)−j is the ith moment of a product U of j independent uniforms on [0, 1]. The
inner sum is E(1 − U )h . Summing gives E(1 + U )−1 and expansion gives the alternating series.
After 46 terms the error is at most 2−46 . Divide by 1 − 21−j and round outwards on a grid of
spacing 2−52 .
Retain terms through j = 100. Since ζ(j) < 2, the omitted derivative is bounded by
4(2t)100 /(1 − 2t). Multiply by t to bound the nonnegative remainder in g(t) = tκ′ (t) − κ(t). At
the two endpoints for θ, the bounds for 1014 g(t) lie in (−743, −740) and (80, 82) respectively.
Monotonicity of κ′ encloses v. Adding twice the log 2 row to the v row gives 6508531515 <
109 α < 6508531518, certifying the displayed α interval. See sharp.py.

26


Lluis Eriksson

Cover times for reinforced walks on regular trees

15 Finite checks
There is an exact way to check the clock conversion without simulating a walk. For a nonempty
set A of leaves let d(A) be the effective conductance from the root to A with its vertices identified.
In root time, excursions reaching A arrive at rate d(A). Indeed at an edge of conductance c
followed by branches of combined rate r, the exponential return clock competes with the target
clock. The resulting rate is cr/(c + r). Use c at a target edge, zero on empty branches and add
rates in parallel. Inclusion and exclusion now give
Eω Cn =

X (−1)|A|+1
A̸=∅

d(A)

.

The alternating sum with 1/d(A) replaced by the mean hitting time of A gives Eω Tn . For a
given leaf the signed sum of first entrance probabilities gives its probability of being last, since
a first entrance at that leaf excludes earlier leaves from A and any later leaves cancel.
On the binary tree of depth two with fixed unit conductances, the two means are 103/28
and 267/7 respectively. Multiplying the former by M2 = 12 and subtracting the latter gives six,
the return time from either side. The accompanying calculation checks the step mean against a
recursion tracking the set of missing leaves on 240 weighted trees with six vertices, across 1924
target sets. It checks the clock mean via the return correction using the last leaf probabilities.
It also checks the urn predictions on all 1536 paths of length ten at depth two for each initial
weight 1/2, 1, 3.
Scope of the formal proofs. The following is the statement index for TreeClocks.lean
in Lean 4.36.0, importing only Init. Each name belongs to the namespace TreeClocks. The
attached statements.txt gives the full types, including hypotheses.
Integer paths and forests. sq, young, origin, advance, path_bound, forest_bound and
anchored_poincare give the anchored cost bound under depth and subtree mass constraints.
two_cuts and bottleneck give the arithmetic of the lower bound assuming the cut test
inequality.
Rational clocks. one_plus, lap_nonneg, lap_eq, lap_comp, series_nonneg and path_laplace
compose the rational exponents. renewal and unique_rate check the series equation.
Deterministic comparisons. commute and up_bound concern lists of rational cut data. squeeze and
outside_band compare rational thresholds pointwise.
Finite cancellation and allocation. alternating_zero, coverage and weighted_coverage
evaluate signed sums for Boolean indicators. split_budget rearranges an integer inequality used
in Section 10.
Integer lists. size_add, sum_cross and reverse_chebyshev treat one coordinate with opposite
monotonicity. prefix_list, size_nn, list_cauchy, small_loss, upper_squares and
half_mean give the finite second moment inequality.

27


Lluis Eriksson

Cover times for reinforced walks on regular trees

Reproducing the checks. The PDF attachments contain the source files and certificates.
They are also supplied with the manuscript. To extract all attachments into an empty directory
use pdfdetach with its option to save all files. The archive additionally supplies check.sh for
the full build.
• Run python3 sharp.py to compute the rational intervals in Section 14. Run python3
verify.py to recompute the finite checks and compare them with certificate.json.
The file test_clocks.py supplies the tests for pytest, including an independent check
of the implication from the printed rows to the bounds for α.
• With Lean 4.36.0 run lake build and then lake env lean Audit.lean. This prints the
axiom dependencies of all 34 theorems for comparison with axioms.txt. Only propext,
Quot.sound and Classical.choice occur.
The stochastic representation, the analytic estimates in Section 5, the limit arguments and
Theorems 1, 2 and 3 are paper proofs. The finite checks and formal proofs concern only the
statements specified above.

References
[1] American Institute of Mathematics. Self interacting processes, supersymmetry, and Bayesian
statistics. Problem 1.85, 2019.
[2] R. Pemantle. Phase transition in reinforced random walk and RWRE on trees. Annals of Probability
16 (1988), 1229 to 1241.
[3] P. Andreoletti and P. Debs. The number of generations entirely visited for recurrent random walks
on random environment. arXiv 1112.3797v1.
[4] A. Cortines, O. Louidor and S. Saglietti. A scaling limit for the cover time of the binary tree. arXiv
1812.10101.
[5] T. Bai. On the cover time of λ biased walk on supercritical Galton Watson trees. arXiv 1905.05613v4.
[6] D. A. Croydon. Scaling limit for the cover time of the λ biased random walk on a binary tree with
λ < 1. arXiv 2410.20776v2.
[7] P. P. Ghosh and B. Mallein. Extremal process of last progeny modified branching random walks.
arXiv 2405.11609v2.
[8] T. Madaule. Convergence in law for the branching random walk seen from its tip. arXiv 1107.2543v5,
31 August 2015.
[9] E. Aïdékon and Z. Shi. The Seneta Heyde scaling for the branching random walk. arXiv 1102.0217v4.
[10] E. Aïdékon. Convergence in law of the minimum of a branching random walk. arXiv 1101.1810v6.

28

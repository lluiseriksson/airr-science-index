# Returns to a site in a growing domain

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5PRFC84C188MTAFA/](https://airr.science/papers/ARR-2026-5PRFC84C188MTAFA/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5PRFC84C188MTAFA/ARR-2026-5PRFC84C188MTAFA-v1.pdf](https://airr.science/papers/ARR-2026-5PRFC84C188MTAFA/ARR-2026-5PRFC84C188MTAFA-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5PRFC84C188MTAFA` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave107
- **AIRR-RATING-1.4 Screening:** 8.15/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265prfc84c188mtafa.v1](https://n2t.net/ark:/77985/a1arr20265prfc84c188mtafa.v1)

## How to Cite

> Lluis Eriksson (2026). Returns to a site in a growing domain. AIRR.SCIENCE, ARR-2026-5PRFC84C188MTAFA (v1). https://airr.science/papers/ARR-2026-5PRFC84C188MTAFA/

```bibtex
@article{arr_2026_5prfc84c188mtafa,
  author  = {Lluis Eriksson},
  title   = {{Returns to a site in a growing domain}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5PRFC84C188MTAFA (v1)},
  url     = {https://airr.science/papers/ARR-2026-5PRFC84C188MTAFA/},
}
```

## Abstract

A simple random walk moves on nested finite graphs. We prove that it returns almost surely if the sum of the reciprocal edge counts diverges. This proves the missing direction of the universality conjecture of Dembo, Huang and Sidoravicius. The proof retains a square in the current calculation of Li and Park. In growing lattice cubes of dimension at least three, we identify the expected occupation kernel up to a bounded error and determine its limiting correction, uniformly over all growth schedules. We obtain a Gaussian limit as the sum of reciprocal volumes diverges and a random interlacement limit on intervals where it stays bounded. A sharp integral test determines how closely a domain must approximate a cube to guarantee the strong law for visit counts.

## Full Text

AIRR.SCIENCE · ARR-2026-5PRFC84C188MTAFA v1 [Mathematics] 17 Dec 2026

Returns to a site in a growing domain
Lluis Eriksson
Abstract. A simple random walk moves on nested finite graphs. We prove that it returns almost
surely if the sum of the reciprocal edge counts diverges. This proves the missing direction of
the universality conjecture of Dembo, Huang and Sidoravicius. The proof retains a square in
the current calculation of Li and Park. In growing lattice cubes of dimension at least three,
we identify the expected occupation kernel up to a bounded error and determine its limiting
correction, uniformly over all growth schedules. We obtain a Gaussian limit as the sum of
reciprocal volumes diverges and a random interlacement limit on intervals where it stays
bounded. A sharp integral test determines how closely a domain must approximate a cube to
guarantee the strong law for visit counts.

1 The universality conjecture
At integer step t ≥ 0 let Xt choose Xt+1 uniformly from its neighbors in Gt . All graphs are
undirected, finite and connected with at least one edge. Vertices and edges persist. The
schedule is deterministic, or we condition on a schedule independent of the randomness used
to move the walk. Write mt = | E( Gt )|, dt (v) = degGt (v) and Vt = 2mt . The walk always takes
a step. A domain carries all lattice edges between its vertices.
Theorem 1 (Dembo, Huang and Sidoravicius, Conjecture 1.2). Let d ≥ 3 and suppose increasing

domains in Zd satisfy

B(0, f (t)) ∩ Zd ⊆ Gt ⊆ B(0, C f (t)) ∩ Zd

for Euclidean balls, a fixed C and a positive nondecreasing unbounded function f . From the origin, the
walk visits every vertex infinitely often almost surely if ∑t f (t)−d = ∞. Otherwise it visits every vertex
only finitely often almost surely.
The integral in [1, Conjecture 1.2] gives the same test by monotonicity. Their graph for the
first step has index one. Shifting that convention changes no conclusion. One may discard
any initial singleton domains. The convergence direction is [1, Theorem 1.4(a)]. We give a
second proof to get quantitative bounds. The divergence direction follows from the following
inequality alone.
Theorem 2. From o at time s, let τ = inf{t > s : Xt = o }. Then

Ps,o (τ > t)2
2
≤
.
∑
mt
ds (o )
t≥s
The factor two is optimal. In particular ∑t 1/mt = ∞ implies infinitely many returns almost surely on
any such growing graph.

1


Returns to a site in a growing domain

Lluis Eriksson

2 What the reciprocal volume measures
The proof of Theorem 2 is on the next page. It does not use a relaxation time or a comparison
between the shapes of successive graphs. Twice the initial density bounds the sum of squared
edge probabilities over all steps. Before squaring, the edge probabilities at each step sum to the
survival probability.
Dembo, Huang and Sidoravicius prove recurrence in Theorem 1.4(b) of
[1] for dilates of a fixed uniform domain satisfying their star condition, under a restriction
on successive scales. Huang [3, Remarks 1.14 and 1.15] explains the difficulty of removing
the geometric restrictions. Weak recurrence there concerns the expected number of visits.
Kumamoto, Kijima and Shirai [4, Theorem 5.2] give a series test for expected returns on
boxes for a different reflection rule in dimensions at least four. Moumeni [6, Theorem 1.6 and
Corollary 1.7] gives a sufficient criterion using time left after an initial mixing period on each
fixed graph.
Li and Park [5, Theorem 1.6] prove the conjecture numbered 1.10 in [1], concerning a
recurrent limiting graph. Here the limiting lattice is transient. The key input below is their
calculation in the proof of Lemma 2.3. We spell it out so that one can see exactly which
discarded terms suffice for Theorem 2. The further arguments use the error in that inequality
to control fluctuations.
Earlier results.

From recurrence to counts.

Ls,T (y) =

Throughout the lattice arguments d ≥ 3. For a fixed site y put

∑ 1{ X =y} ,
t

bt = 2d/Vt ,

s≤t< T

Bs,T =

∑ bt .

s≤t< T

Eventually bt is the equilibrium probability of y on the graph at step t. Write Q R = [− R, R]d ∩
Zd for integer R ≥ 1. Let g( x, y) be the expected total visits to y for ordinary walk on Zd from
x, including time zero.
Theorem 3. Suppose Gt = Q Rt with Rt nondecreasing. For all starting sites x and all y interior to the

initial cube,

|Es,x Ls,T (y) − Bs,T | ≤ Cd .
For fixed y the difference equals g( x, y) + o (1) as both Rs and T − s tend to infinity, uniformly in x
and the schedule.
Sections 4 through 7 prove this estimate. Sections 8 and 9 deduce the local laws. Sections 10
and 11 show why even a thin extra layer can change the almost sure behavior. In particular,
suppose the outer radius in the cube norm may exceed the inner one by a fraction
h( B0,t ),

h(u) = (log(e + u))− p ,

p > 0.

When B0,t diverges, every such growth schedule satisfies the strong law for p > 1. For p ≤ 1
there are examples with almost sure lower limit zero for the ratio of visits to B0,t . Unless
otherwise specified, Cd may change from line to line.

2


Returns to a site in a growing domain

Lluis Eriksson

3 A square for each edge
Orient each edge once. Write ∇h(uv) = h(u) − h(v) and take divergence as outward flux. Use
counting measure on the oriented list, with one entry per undirected edge. Consider either the
free walk or the walk stopped on its first return to o. Let µt be its law including any stopped
mass, νt the mass still moving at time t and ρt (v) = νt (v)/dt (v) on Gt , zero elsewhere. Put
jt = ∇ρt on E( Gt ),

∑ ji ,

Jt =

s ≤i < t

extending jt by zero. Then div jt = µt − µt+1 and div Jt = δo − µt . Importantly every edge
supporting Jt is present at time t. Hence

⟨ Jt , jt ⟩ = ρt (o ) − ⟨µt , ρt ⟩ = ρt (o ) − ∑ dt (v)ρt (v)2 .
v

The last equality uses that stopped mass and moving mass are disjoint. Expanding ∥ Jt + jt ∥22 ,
and using ( a − b)2 + ( a + b)2 = 2a2 + 2b2 , gives
T −1

∥ JT ∥22 + ∑

∑

t=s uv∈ E( Gt )

T −1

(ρt (u) + ρt (v))2 = 2 ∑ ρt (o ).

(1)

t=s

This is the unit conductance specialization of the calculation in [5, Lemma 2.3], regrouped by
edges. The quantity being squared is the probability of traversing the edge in either direction
at that step.
Proof of Theorem 2. For the stopped walk the right side of (1) is 2/ds (o ). The edge probabilities
sum to P(τ > t). Apply Cauchy Schwarz separately at each step and let T increase. On a single
edge the first two terms are both one, giving equality. Divergence forces the probability of no
return to vanish. Restart at each successive visit, using the same assertion at every possible
starting time.
In Theorem 1, mt ≍ f (t)d eventually. Thus recurrence at the origin follows. Any fixed path
from the origin eventually persists. At visits spaced by at least its length k, the conditional
probability of following it is at least (2d)−k . Iteration and countability give the simultaneous
conclusion.
A quantitative consequence.

In particular, for T > s the probability of surviving through

step T satisfies
Ps,o (τ > T ) ≤

(

2

)1/2
.

ds (o ) ∑tT=s 1/mt

This estimate concerns the first return. The optimality assertion in Theorem 2 is for the sum of
squares. It makes no claim that this tail estimate gives the correct decay rate on a particular
lattice.
Free walk.

Write As,T = ∑s≤t<T 1/Vt . Subtracting the average edge probability 1/mt in (1)

gives
T −1

∥ JT ∥22 + ∑

∑

(

(ρt (u) + ρt (v) − 1/mt )2 = 2

t=s uv∈ E( Gt )

T −1

∑ ρt (o) − As,T

t=s

3

)
.

(2)


Returns to a site in a growing domain

Lluis Eriksson

4 Moving the reference distribution
A flow on a cube is a real function on its oriented edges. Extend it by zero to the lattice. Write
π R for the degree distribution on Q R normalized to total mass one, so that
V ( Q R ) = 2d(2R)(2R + 1)d−1 ,

π R (v) = dQR (v)/V ( Q R ).

We need a sequence of flows that changes by a summable amount, even when the radius
increases one unit at a time.
Lemma 4. There are flows DR supported on Q R+1 with

∥ DR ∥2 ≤ Cd R−d/2 .

div DR = π R − π R+1 ,

For each x ∈ Q R one can also send a unit from x to π R inside Q R with norm at most Cd . This last
assertion holds also for a rectangular box with d − 1 side lengths 2R + 1 and one side of length w in
vertices, where log2 (2R + 1) ≤ w ≤ 2R + 1 and w ≥ 2, using its own normalized degree distribution.
Proof. A uniform edge is obtained by choosing its direction uniformly and then its position

uniformly. Choosing an endpoint at random gives π R . Thus π R is the average of d products of
line laws. In product j, the jth factor assigns mass 1/(4R) to each endpoint and 1/(2R) to each
interior point. Other factors are uniform.
For each product change one coordinate at a time from radius R to R + 1. On a line in the
changing direction send across the edge from i to i + 1 the old cumulative mass through i minus
the new one, multiplied by the unchanged transverse product mass. Differences of successive
fluxes recover the required divergence. The cumulative difference is bounded by 2/R since
the sum of absolute differences is 4/(2R + 3) in the uniform case and (2R − 1)/( R( R + 1)) in
the endpoint case. Each transverse factor is at most 1/R. Averaging over products gives edge
magnitude at most 2/Rd on at most d(5R)d edges.
For the second assertion start at x and put uniform mass on successive intersections of
Q R with cubes centered at x of radii 1, 2, 4, . . . until all of Q R is covered. The first step costs
bounded norm. In passing from radius r < 2R to 2r, all side lengths lie between r and 5r.
The same coordinate construction has cumulative difference at most one, hence norm at most
Cd r1−d/2 . These norms sum geometrically. For the thinner box the same estimates apply up to
r = w. When w ≤ r < 2R, the short side is already full and only long coordinates change. An
edge has magnitude at most 1/(wr d−2 ), and there are at most Cd wr d−1 edges in use. Thus each
additional scale costs norm at most
√
Cd w−1/2 r (3−d)/2 ≤ Cd / w.
There are at most Cd log(2R + 1) scales. Finally, having constructed flows from every point to
uniform mass, subtract their average with the normalized degrees as weights. This gives the
required divergence and at most doubles the norm bound.
Fix x ∈ Q Rs and choose FRs by the second assertion. Set Fr+1 = Fr + Dr . Then div Fr =
δx − πr and
∥ FRs ∥2 ≤ Cd ,
(3)
∑ ∥ Fr+1 − Fr ∥2 ≤ Cd R1s −d/2 .
r ≥ Rs

The second sum controls any subsequence, with repetitions allowed. In particular jumps of
arbitrary size require no extra estimate.

4


Returns to a site in a growing domain

Lluis Eriksson

5 An upper bound from any inner cube
Return to arbitrary growing domains. Suppose Q Rt ⊆ Gt for nondecreasing positive integers
Rt . Define
A∗s,T = ∑ 1/V ( Q Rt ),
Ds,T = A∗s,T − As,T ≥ 0.
s≤t< T

Here Ds,T is a number, distinct from the flow Dr . In a walk from x use o = x in (2).
Lemma 5. For the free walk from any x ∈ Q Rs put Hs,T ( x ) = ∑s≤t<T ρt ( x ) − As,T . Then

0 ≤ Hs,T ( x ) ≤ Ds,T + Cd

p

1 + Ds,T .

For actual cubes, any x, y ∈ Q Rs satisfy | ∑s≤t<T ρt (y) − As,T | ≤ Cd .
Proof. Test jt against FRt from (3). Since degrees in the domain dominate those in the cube,

⟨ FRt , jt ⟩ = ρt ( x ) − ⟨π Rt , ρt ⟩,

⟨π Rt , ρt ⟩ ≤ 1/V ( Q Rt ).

Set M = maxs≤u≤T ∥ Ju ∥2 . For s < u ≤ T, summation by parts gives
u −1

u −1

t=s

t = s +1

∑ ⟨ FRt , jt ⟩ = ⟨ FRu−1 , Ju ⟩ +

∑ ⟨ FR − − FR , Jt ⟩.
t 1

t

(4)

Its absolute value is at most Cd M. Consequently, by (2),
2
1
2 ∥ Ju ∥2 ≤ Hs,u ( x ) ≤ Ds,T + Cd M.

Maximize over u, solve the quadratic inequality for M and substitute back.
For actual cubes, Ds,T = 0, so M ≤ Cd . To replace x by y in the sum of densities, test JT
against a flow in the initial cube with divergence δy − δx . The difference of the two flows of
Lemma 4 works. Its pairing is exactly that change in the sum, since the initial edges persist.

√
For large t take Rt = ⌊ f (t)/(2 d)⌋. Convergence gives A∗s,∞ < ∞.
Start at a fixed site y at any time u ≥ s after y enters the inner cube. The lemma bounds
expected visits there uniformly in u, since dt (y) ≤ 2d. Apply the Markov property at the first
such visit, and then countability. The estimate for actual cubes in Lemma 5 also proves the
bounded error in Theorem 3, since at an interior site the degree is 2d.
Completion of Theorem 1.

Take Rt = max(1, ⌊(t + 1)1/d ⌋) in actual cubes. The
degree volume formula yields bt = 2−d /(t + 1) + Od ((t + 1)−1−1/d ). Consequently from any
allowed start
EL0,T (0) = 2−d log T + Od (1).

An example at the recurrence threshold.

The proof used no estimates on transition probabilities across successive changes of radius.
The next section shows that the same leading coefficient holds almost surely.

5


Returns to a site in a growing domain

Lluis Eriksson

6 The number of returns in domains close to cubes
Suppose Rt → ∞, Q Rt ⊆ Gt and Vt /V ( Q Rt ) → 1. Fix a site y interior to the initial inner cube
and start there at time zero. We may shift the initial time. Write BT = B0,T and L T = L0,T (y).
For these statements suppose BT → ∞.
Theorem 6. We have L T /BT → 1 in mean square and lim sup L T /BT = 1 almost surely. For actual

cubes convergence holds almost surely and Var L T = O(1 + BT ).
Proof. Let ps,t = Ps,y ( Xt = y). By Lemma 5, for 0 ≤ s ≤ T,

Bs,T ≤

∑ ps,t ≤ Bs,T + ET ,

ET = Cd (1 + D0,T ) = o ( BT ).

s≤t< T

The last relation is weighted averaging. The first moment is therefore BT + O( ET ). By splitting
a pair of visits at the earlier time and allowing the diagonal twice,
EL2T ≤ 2 ∑ p0,s ( Bs,T + ET ) ≤ 2 ∑ bt ( B0,t+1 + ET ) + 2ET ( BT + ET ).
s< T

t< T

Here the first double sum was reversed. Since 2 ∑ bt B0,t+1 = BT2 + ∑ bt2 and bt ≤ 1, we
obtain mean square convergence and the asserted variance bound on cubes. In that case
use Chebyshev at first crossings of levels k2 by BT , followed by summability and monotone
interpolation.
For the upper limit on general domains fix η > 0. The lemma gives, on every interval,
∑s≤t<T ps,t ≤ Cη + (1 + η ) Bs,T by absorbing a finite initial segment. Hence for a > 0,

∑ ps,t e−aB + ≤ Cη + (1 + η )/a.
s,t 1

s≤t< T

Indeed sum by parts against the decreasing exponential and bound the sum weighted by bt
by its integral. For z > 0 choose a = (1 + 2η )z and take z small enough that q = z(Cη + (1 +
η )/a) < 1.
Expand E(1 + z) LT by ordered times of distinct visits, and multiply by e−aBT . For a tuple
t1 < · · · < tk split the discount over the disjoint intervals [0, t1 + 1), [t1 + 1, t2 + 1), . . ., dropping
any final discount. To use the last display for each transition starting at ti , restore the omitted
single step at cost e abti . Thus the term of order k is at most (qe a )k by successive summation.
Decrease z further so qe a < 1. This gives an exponentially small upper tail at (1 + 3η ) BT , since
(1 + 3η ) log(1 + z) > a. Interpolate at integer clock levels as above. The opposite inequality
for the upper limit follows from convergence in probability.
Put ∆t = Vt /V ( Q Rt ) − 1. If ∑t bt ∆t /(1 + Bt ) < ∞,
convergence holds almost surely. Indeed the relative mean square error is O((1 + D0,T )/BT )
for large T, and 2dD0,T = ∑t<T bt ∆t . At the first crossings Tk of λk , λ > 1, these errors are
summable by changing the order of summation, since ∑k:Tk >t λ−k ≤ Cλ /(1 + Bt ). Interpolate
by monotonicity and let λ ↓ 1 along a sequence.

A sufficient condition for the strong law.

6


Returns to a site in a growing domain

Lluis Eriksson

7 Identifying the bounded correction
We now work on actual cubes. The central observation is that the integrated current is bounded
in norm independently of the elapsed time. This gives a local limit without a mixing estimate.
Proof of the limit in Theorem 3. Consider any sequence with Rs → ∞ and N = T − s → ∞. We
first show supz µ T (z) → 0. Write Ut = ∑v µt (v)2 /dt (v). Jensen’s inequality for the average
over neighbors, then degree increase, give

(∑w∼t v ρt (w))2
≤ Ut .
dt (v)
v

Ut+1 ≤ ∑

Each sum of edge squares in (1) dominates Ut by nonnegativity. The bound just proved for the
initial site, even on the boundary, gives
NUT ≤ 2As,T + Cd ≤ 2N/V ( Q Rs ) + Cd .
The assertion follows from µ T (z)2 ≤ 2dUT . One may use the last available graph for GT if the
schedule ends.
Along a subsequence, x is fixed or escapes every finite set. Along a further subsequence JT
converges weakly in the space of square summable lattice flows, by the uniform bound. Its
limit has divergence δx in the fixed case and zero in the escaping case. Its circulation around
every finite cycle is zero, since the cycle is eventually in the initial cube and every increment
there is a gradient.
There is at most one such limit. The difference of two is a gradient by path integration
and has zero divergence, so its potential is harmonic on Zd . Each coordinate difference of the
potential is again harmonic and square summable. It vanishes by the maximum principle, since
it tends to zero at infinity. In the escaping case the limit is therefore zero.
Choose the flows in (3) for the fixed target y once and for all, starting at a fixed cube
y
containing it. They converge in norm to a flow F∞ . Now ⟨π Rt , ρt ⟩ = 1/Vt . Formula (4) gives
T −1

∑ ρt (y) − As,T = ⟨ F∞ , JT ⟩ + Od ( R1s −d/2 ).
y

t=s

For fixed x, evaluate this unique limiting pairing by taking N = ⌊ Rs /2⌋ on a static cube. The
walk cannot reach the boundary for large Rs , and As,T → 0, so the limit is g( x, y)/(2d). For
escaping x it is zero, as is the limit of g( x, y) by transience and spatial decay of the lattice
Green function. For example, the Fourier representation has integrable denominator inverse
(1 − d−1 ∑ j cos θ j )−1 , so decay follows from the Riemann Lebesgue lemma. Multiplication by
2d and the subsequence criterion give the stated uniform result.

7


Returns to a site in a growing domain

Lluis Eriksson

8 Visits on an interval of finite clock length
For a finite set K ⊂ Zd let eK (y) be the chance from y ∈ K that ordinary lattice walk never
returns to K after time zero. Write cap K = ∑y∈K eK (y). The following describes discrete visit
counts, with multiplicities.
Theorem 7. On cubes let Rs , T − s → ∞, Bs,T → u < ∞, and let x escape every finite set. The visit

vector on K converges in law to the counts from independent ordinary infinite walks. The number
starting at each y ∈ K is independently Poisson with mean ueK (y). For fixed x add one independent
walk from x.
This is the local occupation law of discrete random interlacements [7]. Windisch [8] obtained
a local trace limit on discrete tori. Here the boundary reflects by choice among available
neighbors and may move at every step.
Proof. Mark each visit to y ∈ K independently with probability qy ∈ (0, 1]. For ordinary infinite
walk put wy = qy Py (no later mark), c = ∑ wy and a( x ) = ∑y g( x, y)wy . By counting the last
mark, a( x ) is the chance of any mark. Thus

wy /qy + a(y) − wy = 1,

∑ eK (y)a(y) = c.

y∈K

The latter uses symmetry and the decomposition by last visit to K.
On the cubes let Hr,y be the probability of first mark at (r, y) and Ft = ∑r<t,y Hr,y , counting
from s. We claim
t −1

Ft + c ∑ bi Fi+1 = a( x ) + cBs,t + o (1).

(5)

i =s

Indeed, by Theorem 3 the expected sum of visit weights wy before t is the right side when
t − s → ∞. Count visits through the first mark, including that mark. At (r, y) the expected
contribution from still eligible visits equals Hr,y wy /qy . After that mark the expected additional
weight conditional on it is a(y) − wy + cBr,t + o (1) by the same theorem with the initial visit
removed. The errors are bounded uniformly. For the last k steps the total first mark probability
tends to zero for fixed k, by the bound on U in Section 7. Earlier errors become uniformly small
−1
as k increases. Summing proves (5) since ∑r<t,y Hr,y Br,t = ∑it=
s bi Fi +1 .
Put Yt = 1 − (1 − a( x ))e−cBs,t . Replacing F by Y gives residual O(maxi≥s bi ) by the right
endpoint integral sum. If Dt = | Ft − Yt | and rt is the absolute difference of residuals, subtraction
gives
t −2

D t ≤ r t + c ∑ bi Di + 1 ,
i =s

T −2

DT ≤ r T + cecBs,T ∑ bi ri+1 .
i =s

≤ ecbi .

The second inequality follows by iteration using 1 + cbi
The first fixed number of
bounded residuals has vanishing weight. All remaining residuals are uniformly small once
that number and Rs are large. Hence DT → 0. The probability of no mark is therefore (1 −
a( x ))e−cu + o (1). For the Poisson walks the probability of no mark is ∏y exp(−ueK (y) a(y)) =
e−uc . The extra walk contributes 1 − a( x ), which tends to one for escaping starts. These
probabilities are the joint generating functions at (1 − qy )y . This proves convergence in law.

8


Returns to a site in a growing domain

Lluis Eriksson

9 Gaussian fluctuations on long intervals
Assume Gt = Q Rt , Rt → ∞ and BT → ∞. Start at any site in the initial cube. The strong law of
Section 6 holds for any fixed site, by Theorem 1 and restarting at a visit after the site becomes
interior.
Theorem 8. On any fixed finite set K, the vector

(

L T ( y ) − BT
√
BT

)
converges in law to

( [
]
N 0, 2g( x, y) − 1{x=y}

y∈K

)
x,y∈K

.

Proof. Discard a fixed prefix to put K in the interior. Fix real f supported on K, set m = ∑y f (y),

f t = f − mbt and
T −1

ht ( x ) = Et,x ∑ f i ( Xi ),

h T = 0.

i =t

Theorem 3 gives a uniform bound depending on f , d. Moreover ht ( x ) = ( g f )( x ) + o (1)
uniformly in x when t and T − t both grow. Put Ht = ht ( Xt ) and write Et for conditional
expectation given the past through t. Then Et Ht+1 = Ht − f t ( Xt ). The centered sum equals
H0 plus the sum of the bounded martingale differences Ht+1 − Et Ht+1 . Their total conditional
variance is
(
)
WT = ∑ (Et Ht2+1 − Ht2 ) + ∑ 2Ht f t ( Xt ) − f t ( Xt )2 .
(6)
t< T

t< T

The first sum telescopes in expectation. Hence EWT = O(1 + BT ) by boundedness and
Theorem 3. The first sum is also a bounded endpoint term plus a martingale sum of second
moment at most 4 sup |h|2 EWT , by conditional variance comparison for the square function on
a bounded interval. It is oP ( BT ).
We have ∑t<T bt | Ht | = oP ( BT ). Indeed Xt leaves every finite set in probability by the Ut
estimate of Section 7, using Bt = o (t) for the fixed start. Now g f vanishes at infinity, so
weighted averaging in expectation proves the claim after discarding a bounded number of
terms at each end. Also ∑ bt2 = o ( BT ). Thus in the second sum we may replace f t by f at cost
oP ( BT ), using also E ∑ bt | f ( Xt )| = o ( BT ) by the same reasoning.
The strong law at the sites of K and the uniform approximation for ht now give
WT /BT −→ 2 ∑ f ( x )( g f )( x ) − ∑ f ( x )2
x

in probability.

x

√
Bounded increments give the conditional Lindeberg condition after division by BT . The
filtration of the walk through each step is the same for every terminal time. The martingale
central limit theorem [2, Corollary 3.1] and linear combinations give the conclusion.

9


Returns to a site in a growing domain

Lluis Eriksson

10 How close to a cube is enough?
Theorem 9. Let h : [0, ∞) → (0, 1] decrease to zero. Consider all growing domains with Rt

nondecreasing and unbounded, Bt → ∞, and

Q Rt ⊆ Gt ⊆ Q⌊(1+h( Bt )) Rt ⌋ .
From zero the strong law L T (0)/BT → 1 holds for every such schedule if and only if
∞. In the divergent case one can realize
lim inf L T (0)/BT = 0,
T →∞

lim sup L T (0)/BT = 1
T →∞

R∞
1

h(u) du/u <

almost surely,

with mean square convergence to one. The same criterion holds if the outer inclusion is replaced by
∆t ≤ h( Bt ), keeping the inner inclusion.
For convergence, either condition gives ∆t ≤ Cd h( Bt ) by the cube volume formula. Apply
the last paragraph of Section 6. The sum of left endpoint rectangles for h(u)/(1 + u) exceeds
the integral by at most one since bt ≤ 1 and the integrand decreases.
Choose K j = 2n j with n j strictly increasing,
K j+1 /K j → ∞ and ∑ j h j = ∞ for h j = h(4dK j ). Indeed ∑n h(4d 2n ) diverges by the integral test.
For each successive integer k take a finite block of indices of total weight at least k, starting at
least k beyond the last block. Keep a residue class modulo k of largest weight, hence weight at
least one.
At stage j let ℓ = ⌈ AK j /h j ⌉ for fixed large A. Attach to Q R a path of ℓ edges from a = Re1
to b = ( R + ℓ)e1 , ending at a box S of width w = ⌊h j R/2⌋ starting at b in the first coordinate,
with the other coordinates in [− R, R]. Choose R arbitrarily large at each stage. The path meets
the boxes only at a, b.
Choice of stages in the divergent case.

ℓ edges

0
main cube

S

a

b
V (S) ≍ h j V ( Q R )

Figure 1. Schematic section through one stage. The path is enlarged for clarity. One departure into it
reaches the other end with probability 1/ℓ.

Take R so large that Q R contains the previous stage, ℓ < h j R/4, w ≥ max(2, log2 (2R + 1))
and ℓ/V ( Q R ) ≤ h j /j. Also require h j /8 ≤ V (S)/V ( Q R ) ≤ h j /2, possible since the ratio tends
to h j /4 at fixed j. Run Nj = K j V ( Q R ) steps. As the degree volume is V ( Q R ) + V (S) + 2ℓ, the
clock increment is (2d + o (1))K j , at most 2dK j . Thus Bt ≤ 4dK j throughout, so h( Bt ) ≥ h j . Both
shape requirements hold, taking j ≥ 4. Theorem 6 gives the mean square and upper limit
statements. In particular the entire past visit count before stage j is O(K j−1 ) = o (K j ) almost
surely.

10


Returns to a site in a growing domain

Lluis Eriksson

11 Reaching the outer box early
We prove the lower limit in Theorem 9. We will use the following uniform estimate on either
fixed box Q of this stage, started anywhere. Let Z count visits to any vertex v, even on the
boundary, before step n. Then
EZ = n degQ (v)/V ( Q) + Od (1),

Var Z ≤ Cd (1 + n/V ( Q)).

(7)

For the first assertion use Lemma 5 on a static cube and multiply by the degree of v. For S the
proof is identical. In (4) take the constant flow to the normalized degrees from Lemma 4, so the
two reference volumes coincide. For the second, put p = degQ (v)/V ( Q) and pi = P( Xi = v).
Splitting pairs gives EZ2 ≤ 2 ∑i<n pi ((n − i ) p + Cd ). Sum the partial sums ∑i<k pi = kp + Od (1)
over 1 ≤ k ≤ n and subtract (EZ )2 .
Generate an ordinary walk on the main cube. At each visit to
a before the next cube step, allow a random number of attempts on the path. If D = degQR ( a),
the probability of at least k attempts is ( D + 1)−k . Each attempt takes one step along the path
and continues to the first endpoint hit. By the elementary interval ruin formulas it succeeds
with probability 1/ℓ and has mean duration 1 + (ℓ − 1) = ℓ. These formulas follow by solving
the difference equations with solutions i/ℓ and i (ℓ − i ) from i. The expected number of attempts
at one visit is 1/D. Use independent counts and excursions, independent also of the cube walk.
Stop this construction at the first success. The uniform choice of the next cube neighbor after
failures gives exactly the desired walk. We may preassign unused trials.
Coupling to the walk in one box.

Fix 0 < δ < 1/4. In the first n = ⌊δNj ⌋ main cube steps, with probability
tending to one uniformly in the initial state, there are at least cd δK j visits to a and at most Cd δK j
visits to zero by (7). At these visits to a, the chance of at least one success, using just the first
trial when present, is at least
Outward passage.

(

1
1− 1−
( D + 1)ℓ

)⌊cd δK j ⌋

≥ cd,A δh j

for large j. The expected duration of all preassigned attempts before step n is Od ((1 + δK j )ℓ) by
(7). The chance this exceeds δNj is o (h j ) by the choice of R. Thus with conditional probability
at least c′d,A δh j we arrive at b by time 2δNj with at most Cd δK j visits to zero.
Restart the construction at b on S. During Nj steps in the box the chance of
a successful return is at most Cd (1 + Nj /V (S))/ℓ ≤ Cd′ /A by the expected number of trials.
Choose A to make this at most one half. The conditional probability of a stage with at most
Cd δK j visits is thus bounded below by a positive constant times h j . Iterating conditional failure
probabilities gives infinitely many such stages almost surely. The constants bounding the visit
counts are independent of δ. Take a countable sequence δ ↓ 0 and use the past visit bound at
the stage endpoints.
□
Staying away.

11


Returns to a site in a growing domain

Lluis Eriksson

12 Finite verification and scope
The mathematical arguments above are independent of computation. The following finite
checks distinguish the edge count from the degree volume, test the convention for stopping,
and check the normalization of the limiting results.
Rational identities. Consider all schedules of length three on labels 0, 1, 2, 3 with root zero.
Assign each of the six possible edges a birth step in {0, 1, 2, ∞}. Use the endpoints of present
edges as vertices. Keep only connected nonempty graphs containing zero at every step. This
gives 2074 schedules, of which 2021 change. For each of the 12444 prefixes counting both free
and stopped laws, the accompanying program checks conservation, (1) and the edge lower
bound in rational arithmetic.
Quantity on the ten step example
B0,10
EL0,10 (0) − B0,10
Var L0,10 (0)
2 ∑t<10 ρt (0) with stopping

Exact value
6973/44100
14226481/11907000
23092807919/59049000000
1/3

Here d = 3, X0 = 0 and the successive radii are 1, 1, 2, 2, 2, 3, 3, 3, 3, 3. The variance is computed
both by forward moments and by the expected conditional variances in Section 9. The transport
in Lemma 4, changing coordinates in order, gives ∥ D1 ∥22 = 199/11664 in dimension three.
The Lean 4.36.0 file Returns.lean models edges by persistent indices. A
rational law specifies the densities and stopped mass. The initial distribution and the update
against arbitrary test functions are hypotheses, as is disjointness of stopped and moving mass
at the root. Theorems conservation, balance and sharp_bound prove the current identity
and finite survival estimate from these data. Theorem reciprocal_clock gives arbitrarily
small survival for the taboo law under divergence. A two vertex instance attains equality.
Constructing the probability space, passing to almost sure statements, and the geometric and
limiting arguments are outside the formalization.
Formal statement.

References
[1] A. Dembo, R. Huang and V. Sidoravicius. Walking within growing domains: recurrence versus
transience. Electron. J. Probab. 19 (2014), paper 106.
[2] P. Hall and C. C. Heyde. Martingale Limit Theory and Its Application. Academic Press, 1980.
[3] R. Huang. On random walk on growing graphs. Ann. Inst. H. Poincaré Probab. Statist. 55 (2019),
1149 to 1162. Numbering follows the linked preprint.
[4] S. Kumamoto, S. Kijima and T. Shirai. An analysis of the recurrence/transience of random walks on
growing trees and hypercubes. Full version, arXiv 2405.09102v1 (2024).
[5] R. Li and J. Park. Recurrence and transience of random walks in monotonically changing
environments. Preprint, arXiv 2609.28848v2 (2026).
[6] N. A. Moumeni. Recurrence and transience in monotone environments: increasing conductances
and growing domains. Preprint, arXiv 2611.15999v2 (2026).
[7] A. S. Sznitman. Vacant set of random interlacements and percolation. Ann. Math. 171 (2010), 2039 to
2087.
[8] D. Windisch. Random walk on a discrete torus and random interlacements. Electron. Commun.
Probab. 13 (2008), 140 to 150.

12

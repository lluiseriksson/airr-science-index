# Adding edges can make a transient walk recurrent

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2NEKR7B6FQ8ZWS8K/](https://airr.science/papers/ARR-2026-2NEKR7B6FQ8ZWS8K/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2NEKR7B6FQ8ZWS8K/ARR-2026-2NEKR7B6FQ8ZWS8K-v1.pdf](https://airr.science/papers/ARR-2026-2NEKR7B6FQ8ZWS8K/ARR-2026-2NEKR7B6FQ8ZWS8K-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2NEKR7B6FQ8ZWS8K` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Probability and Random Walks, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave148v2
- **AIRR-RATING-1.4 Screening:** 8.10/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262nekr7b6fq8zws8k.v1](https://n2t.net/ark:/77985/a1arr20262nekr7b6fq8zws8k.v1)

## How to Cite

> Lluis Eriksson (2026). Adding edges can make a transient walk recurrent. AIRR.SCIENCE, ARR-2026-2NEKR7B6FQ8ZWS8K (v1). https://airr.science/papers/ARR-2026-2NEKR7B6FQ8ZWS8K/

```bibtex
@article{arr_2026_2nekr7b6fq8zws8k,
  author  = {Lluis Eriksson},
  title   = {{Adding edges can make a transient walk recurrent}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2NEKR7B6FQ8ZWS8K (v1)},
  url     = {https://airr.science/papers/ARR-2026-2NEKR7B6FQ8ZWS8K/},
}
```

## Abstract

We construct two deterministic sequences of growing connected graphs on the same vertex set. The smaller graph is a subgraph of the larger one at every time. Simple random walk is almost surely transient on the smaller sequence and almost surely recurrent on the larger one. Both have maximum degree three and the same limiting graph. Every extra edge closes a triangle. This disproves Conjecture 1.8 of Dembo, Huang and Sidoravicius in its general graph setting. The mechanism is finite. Increasing conductances can increase the expected time to visit an ordered list of sets and return home by an arbitrarily large factor, even with the speed measure held fixed. We amplify this effect by making progress through a long list depend weakly on a second walk with three states.

## Full Text

AIRR.SCIENCE · ARR-2026-2NEKR7B6FQ8ZWS8K v1 [Mathematics] 18 Dec 2026

Probability

/

Electrical networks

Adding edges can make a
transient walk recurrent
Lluis Eriksson
Abstract We construct two deterministic sequences of growing connected graphs on
the same vertex set. The smaller graph is a subgraph of the larger one at every time.
Simple random walk is almost surely transient on the smaller sequence and almost surely
recurrent on the larger one. Both have maximum degree three and the same limiting graph.
Every extra edge closes a triangle. This disproves Conjecture 1.8 of Dembo, Huang and
Sidoravicius in its general graph setting. The mechanism is finite. Increasing conductances
can increase the expected time to visit an ordered list of sets and return home by an
arbitrarily large factor, even with the speed measure held fixed. We amplify this effect by
making progress through a long list depend weakly on a second walk with three states.

1 The comparison problem
At integer time t ≥ 0 a walker chooses Xt+1 uniformly among the neighbors of Xt in the
graph for step t. All graphs and change times are specified before the first step. A visit
includes the initial time.
Theorem 1. There are two deterministic sequences of simple connected graphs on one
countably infinite vertex set with
Gt ⊆ Gt+1 ,

Ht ⊆ Ht+1 ,

Gt ⊆ Ht ,

[
t

Gt =

[
t

Ht ,

max degHt (v) ≤ 3
v

and a common starting point o such that
PG
o (Xt = o infinitely often) = 0,

PH
o (Xt = o infinitely often) = 1.

Each frozen graph is recurrent and the common union is transient. The discrepancy
E(Ht ) \ E(Gt ) is a finite matching joining vertices at distance two in Gt . In particular all
graph distances agree within a factor of two.
Theorem 1 also disproves Li and Park’s Conjectures 7.1 and 7.3 [2]. Section 1.1 checks the
hypotheses. Section 13 gives a separate variant with finite graphs growing by vertex and
edge additions.
The conclusions extend to all vertices simultaneously. From each visit to x there is
probability at least 3−d of following a fixed path of length d in the initial graph to y. Use
successive trials spaced at least d steps apart. Infinitely many visits to x with only finitely
many successes have probability zero. Apply this in both directions and take a countable
intersection.

1


Lluis Eriksson

Adding edges can make a transient walk recurrent

1.1 The two comparisons on growing graphs
Indented passages here and in Section 1.2 are verbatim. In Li and Park’s parenthetical
citations, [5] and [1] correspond to our [1] and [3], respectively.
[1], introduction, p. 1. Specifically, we consider the discrete-time simple random walk
(srw) {Yt } on non-decreasing connected graphs Gt of common vertex set. Namely,
having Yt = y, one chooses Yt+1 uniformly among all neighbors of y within Gt+1 .
[1], Conjecture 1.8, p. 3. Suppose non-decreasing in t graphs Gt , G′t of uniformly
bounded degrees are such that Gt ⊆ G′t for all t, and the srw {Yt } on {Gt } is transient,
i.e. its sample-path a.s. returns to Y0 = y0 finitely often. Then, the same holds for the
sample path of the srw {Yt′ } on {G′t }, starting at Y0′ = y0 .
The lattice and shape hypotheses of [1, Assumption 1.1] enter their Conjecture 1.2. Their
Conjecture 1.8 imposes neither. In [1, Remark 1.9, p. 4] they sketch failure without the
degree bound by joining the origin of Z3 to successive wide annuli. Its degree then grows
without bound.
[2], Conjecture 7.1 ([5, Conjecture 1.8]), p. 16. Let (Gt )t≥0 and (G′t )t≥0 be two
deterministic sequences of non-decreasing graphs of uniformly bounded degrees on the
same countable vertex set V , with Gt ⊆ G′t for all t. Let (Xt )t≥0 and (Yt )t≥0 be the
corresponding walks on (Gt )t≥0 and (G′t )t≥0 , respectively, both starting at v0 . Then if
(Xt )t≥0 is transient, in the sense that it almost surely returns to v0 finitely often, then
so is (Yt )t≥0 .
[2], Conjecture 7.3, p. 17. Let (Gt )t≥0 and (G′t )t≥0 be two deterministic sequences
of non-decreasing graphs of uniformly bounded degrees on the same countable vertex
set V , with Gt ⊆ G′t for all t. Let (Xt )t≥0 and (Yt )t≥0 be the corresponding walks on
(Gt )t≥0 and (G′t )t≥0 , respectively, both starting at v0 . Then if (Yt )t≥0 is recurrent, in
the sense that it almost surely visits v0 infinitely often, then so is (Xt )t≥0 .
Substitution. Use (Gt , Ht ) for (Gt , G′t ) in [2]. In [1] set (Gt+1 , G′t+1 ) = (Gt , Ht ) and
repeat the first pair at index zero. Take v0 = y0 = o. The common countable set,
connectivity, deterministic growth and inclusion follow from Section 11. The disjoint
triangles respect the degree bound by Sections 9 and 10. A triangle cannot occur in a
nearest neighbor lattice graph, which is bipartite.
Return events. Section 12 gives almost sure finite returns on G and almost sure infinite
returns on H. Thus [1, Conjecture 1.8] and [2, Conjecture 7.1] have true premise and false
conclusion. Reading the same two laws from H to G refutes [2, Conjecture 7.3]. We check
both directions because the negation of almost sure transience alone yields only positive
probability of infinite returns. For a changing environment with mixed behavior see [3,
Example 4.5].

2


Lluis Eriksson

Adding edges can make a transient walk recurrent

1.2 Comparison with a fixed network
Li and Park [2, pp. 1 and 2] take symmetric nonnegative conductances on a countable
∑
set with finite total conductance πt (y) = z ct (y, z) at every vertex, including in the
limit. A step uses probabilities ct (y, z)/πt (y), with holding at isolated vertices. Theorem 1
uses edge indicators and 1 ≤ πt (y) ≤ 3. We quote the three conjectures invoked by the
theorems first. Conjecture 1.2 spans pp. 1 and 2.
[2], Conjecture 1.1 (cf. [1, Conjecture 7.1]), p. 1. Suppose random walk (Xt )t≥0
in changing environment corresponding to deterministic conductances (ct )t≥0 , i.e., at
time t the walker traverses an edge according to edge conductances ct , has (ct )t≥0
non-decreasing with limit c∞ , i.e., ct ↑ c∞ . If random walk corresponding to c∞ is
irreducible and recurrent, then (Xt )t≥0 is recurrent, in the sense that almost surely the
walk visits every vertex infinitely often.
[2], Conjecture 1.2 (cf. [1, Conjecture 7.1]), p. 1. Suppose random walk (Xt )t≥0 in
changing environment corresponding to deterministic conductances (ct )t≥0 has (ct )t≥0
non-decreasing with limit c∞ , i.e., ct ↑ c∞ . If random walk corresponding to c0 is
irreducible and transient, then (Xt )t≥0 is transient, in the sense that almost surely the
walk visits every vertex finitely often.
[2], Conjecture 1.5 ([5, Conjecture 1.10]), p. 2. If simple random walk on a fixed
graph G∞ of uniformly bounded degrees is recurrent, then the same applies to simple
random walk on (Gt )t≥0 starting at the same point, for any choice of Gt ↑ G∞ , in the
sense that almost surely the walk returns to its starting point infinitely often.
[2], Theorem 1.6, p. 3. Conjecture 1.1 and thus Conjecture 1.5 are true.
[2], Theorem 1.8, p. 3. Conjecture 1.2 is true. The expected number of visits to any
point is also finite and bounded by
∞
∑

0
P(Xt = x) ≤ 2π∞ (x)RG
eff (x ↔ ∞).

t=0

Furthermore, the escape probability is strictly positive, i.e.,
P(Xt ̸= x for all t > 0|X0 = x) > 0.
0
Here RG
eff denotes resistance in the starting network. In Theorem 1 both starting graphs
are recurrent and the union is transient (Section 13). Thus neither fixed network test
decides the comparison.

Amir, Benjamini, Gurel-Gurevich and Kozma [3, Conjecture 7.1] proposed extending their
results on the half line to general graphs for nonadaptive conductances. The increasing
cases of [3, Theorems 4.1 and 4.2] use a recurrent upper bound or a transient start with a
transient upper bound. Their Theorem 5.1 covers the recurrent upper bound on trees. In
[2, Example 7.2] conductances on a plane in Z3 grow without bound. In Theorem 1 every
conductance stays in {0, 1}.

3


Lluis Eriksson

Adding edges can make a transient walk recurrent

2 Why ordered sets enter the problem
Our construction uses a branching tree with long detours. At each of a sequence of levels
we run a finite experiment. A walk must hit successive sets of vertices and return to the
point where it began the experiment. We count visits to a remote root during this task.
The electrical identities in Sections 3 and 8 reduce this count to an occupation time in the
finite experiment.
new trees
previous

o

ordered sets

bj−1

bj

future

bj+1

···

Figure 1. The graph after projection onto levels and labels. A large tree at each vertex of the
current target holds the walker until the next target is ready. The horizontal edges represent
many paths in parallel.

Other effects of adding edges. In Lovász [4, Monotonicity], closing a path of n vertices
into a cycle raises the mean time from an endpoint to its former unique neighbor from 1
to n − 1. Barlow, Ding, Nachmias and Peres [5, discussion before Proposition 1.4] give
an increase in cover time by adding edges to an expander with a pendant vertex. Their
proposition bounds the ratio by four for a single added edge. Ciardo [6, Theorem 2.2]
proves a Braess paradox for triangles. Attach two leaves at one vertex of a nontrivial
connected graph. Joining the leaves then increases Kemeny’s constant, an average hitting
time.
All three examples change the edge set. Theorem 2 keeps the support and vertex masses
fixed. It gives unbounded ratios for ordered sets with a final return, even under small
relative increases. For a closed list of single vertices the normalized cost is half the sum of
consecutive effective resistances, so it can only decrease. Sets allow the entrance law at
one step to affect the next.
Two steps of the proof. Sections 3 to 7 amplify this effect by coupling the task to a
second walk on three states. Sections 8 to 13 implement the task by opening trees at
deterministic times. The actual trees have finite depth. Once a stage ends they cause
delays but preserve hitting probabilities.
Sharp degree. A connected union of degree at most two is a path, a cycle, a ray or a
double ray. A finite union stabilizes. On a ray or line the distance from the start during an
excursion is a supermartingale until return, since the inward edge persists. Stopping also
at distance k gives probability at most 1/k of reaching k first. The stop is finite almost
surely by repeated trials of at most k inward steps. Let k tend to infinity and repeat at
every departure. This proves recurrence directly, so degree three is minimal.

4


Lluis Eriksson

Adding edges can make a transient walk recurrent

3 A finite inequality with no universal constant
On a finite connected set V take symmetric conductances cxy and positive masses πx .
∑
Write L for the positive Laplacian with (Lu)x = y cxy (ux −uy ). The continuous time walk
jumps from x to y at rate cxy /πx . This auxiliary choice will let us run two independent
walks on a product.
A word is a finite list of nonempty subsets of V . Read each letter by waiting for the first
visit to its set, including the present instant. Several letters may be read at once. A rooted
word starts the walk at r and ends with the singleton {r}. Let T be completion time and
put
Er T
C=∑
.
x πx
Theorem 2. For every B > 1 there is a rooted word with positive cost and a pair
cX ≤ cY ≤ (3/2)cX on the same connected support and with the same masses such that
CY > BCX . The data can all be rational.
Occupation identity. For one letter S, write p, q for the column laws before and after
the letter and ux for expected time at x during the wait divided by πx . Counting expected
transitions gives
Lu = p − q,
u|S = 0,
q|V \S = 0.
(1)
These equations determine u, q by positive definiteness on functions vanishing on S. Each
wait has finite mean since from every state a bounded number of jumps suffices with
probability bounded away from zero. For a rooted word the right sides telescope to zero.
Hence the sum of the u vectors is constant and equals C at every vertex. In particular C
is independent of the masses. A singleton leg from x to y gives a unit current with voltage
drop R(x, y). Summing the identity 2u(r) = R(x, y) + R(r, y) − R(r, x) over a closed tour
gives the singleton formula in Section 2. The identity follows by polarization of the inverse
Laplacian on vectors of sum zero.
An exact example. Take the path 0, 1, 2, 3, 4 with successive resistances 1, s, 1, 1. Use
root zero and read
{1},

{0, 4},

{0, 2},

{0, 4},

{1, 4},

{0}.

Only the first and fifth waits charge zero. The first costs one. The second reaches four
with probability 1/(3 + s). This mass then reaches two, and a fraction (1 + s)/(3 + s) of it
reaches four again. All other mass is at zero before the fifth wait and costs one per unit.
Thus
1+s
C(s) = 2 −
,
C(1) = 15/8, C(1/2) = 92/49.
(2)
(3 + s)2
Doubling one conductance increases the cost by 1/392. Even the factor 3/2 in Theorem 2
gives an increase here, since C(2/3) = 227/121. Repeating a closed word just multiplies
both costs by the same number. To change their ratio we must couple the repetitions.

5


Lluis Eriksson

Adding edges can make a transient walk recurrent

4 Making progress depend on another walk
Take any positive cost pair as in Section 3, with common masses. Multiply all conductances
on both sides by the same number so the two expected completion times become wX = 1
and wY = R = CY /CX . Let Z be an independent walk on a finite set I with masses
σ and conductances aX ≤ aY on a common connected support. Use the same side for
both walks. A continuous periodic function Di (s) of period one, the same for both sides,
satisfies 3/4 ≤ Di ≤ 5/4. We will use smooth functions.
Consider a real coordinate s starting at zero. While Z = i it advances at speed Di (s)/w.
Let F (w, a) be the limiting expected time per unit of progress. We claim that the ratio
F (R, aY )
F (1, aX )

(3)

is a limit of ratios for finite rooted words. This is the step that allows repeated amplification.
We give details of both limits.
Encoding the speed. Fix integers J ≥ 1 and M ≥ 2. Divide [0, J] into JM slots of
width 1/M . In state i mark slot l active if the integer part of
M

∫ s

dv
0 2Di (v)

increases between s = (l − 1)/M and s = l/M . The increase is at most one. On every
interval the active count differs from the corresponding integral times M by at most three,
allowing rounding at both ends.
In each slot write one copy of the old word. Replace each letter S in it by the subset of
V × I whose section at i is S if the slot is active there, and V otherwise. Start at (r, i0 )
and append the singleton {(r, i0 )}. Run the original walk and, independently, Z slowed
by the factor M/2. The product preserves the factor 3/2 bound if both pairs have it. Its
masses are πx σi , and its conductances in the two directions are
cxy σi ,

(2/M )πx aij .

Measure elapsed time in units of M/2, so that Z runs at its original speed. The first
coordinate keeps walking even if the second changes which letters it is required to read. A
switch may itself satisfy a pending letter. No reset of the first coordinate is permitted.
The two products have equal total mass, so ratios of expected times give ratios of costs.
What is carried across a switch. Record the number k of completed slots, the next
unread letter and the current first coordinate x. Progress is k/M . At a jump of Z keep
this record and immediately test the pending letter in the new section. Read all letters
already satisfied, including any inactive copies, before waiting for a jump. In particular a
partly read slot may end at a vertex other than r. A full active copy begun at an arbitrary
x still ends at r if the state stays fixed.
For comparison beyond the target, continue the slot rule to a fixed integer L > J, omitting
the appended singleton. Stopping this extended process on first reaching J gives exactly
the desired time before the singleton.

6


Lluis Eriksson

Adding edges can make a transient walk recurrent

5 Time per period
5.1 Uniform passage times and their inverses
Fix one side and J. Put α = 4w/5, β = 4w/3 and
Hi (s) = w

∫ s
0

Di (v)−1 dv,

α ≤ Hi′ (s) ≤ β.

Choose T > βJ and then an integer L > T /α + 2. Start at any record as in Section 4 with
k completed slots. Freeze the state at i. Let Pm be the additional scaled time to complete
m slots in total, k ≤ m ≤ LM , with Pk = 0. We claim that for every ρ > 0,
(

sup

i,k,x, pending letter

P

)

max |Pm − Hi (m/M ) + Hi (k/M )| > ρ −→ 0.

k≤m≤LM

Uniformity. The unfinished slot and the next full active copy together have original mean
duration at most a constant b, even if the horizon cuts this list short. Indeed each wait
is a hitting time in a fixed finite irreducible chain and there are at most two copies of
a fixed word to read. Inactive slots cost zero. After this initial part, the strong Markov
property at the last singleton gives independent active durations ξa with the old law from
r, of mean w.
∫ m/M

For every prefix the active count differs from M k/M (2Di (v))−1 dv by at most one by
subtraction of floors. Removing the exceptional copies changes it by at most two more.
Thus the maximum error above is bounded in distribution by
2
M

(

U + 3w + max

0≤n≤LM

n
∑

)

(ξa − w)

,

EU ≤ b,

a=1

where U is the exceptional duration and we extend the independent list if necessary.
Markov’s inequality controls U . For each γ > 0 the strong law eventually bounds the
centered sums by γn ≤ γLM almost surely. The finite initial maximum divided by M
vanishes. Letting γ tend to zero proves the claim. The list law and the bound on EU are
uniform. No simultaneous coupling over all starting slots is needed.
Inversion. For elapsed time u take the largest m with Pm ≤ u, so ties include all
instantaneous readings. Write
(

)

Φi (s, u) = Hi−1 min{Hi (L), Hi (s) + u} .
On the event of maximum error at most ρ, the inequalities Pm ≤ u < Pm+1 give |m/M −
Φi (k/M, u)| ≤ ρ/α + 1/M for every u ≥ 0. At m = LM only the lower passage time
bound is needed. Thus even whole runs of inactive slots are covered by the same estimate.

7


Lluis Eriksson

Adding edges can make a transient walk recurrent

5.2 Switches, mean convergence and the periodic law
Use the same path of Z in scaled time for all M and in the limit. Condition on the entire
path of Z up to T in scaled time. Almost surely it has only finitely many jumps. At each
switch use the first walk from its current vertex and the pending letter, testing it in the
new state. Conditional on Z the switch times are deterministic and the future first walk
has the ordinary Markov law. Extend it with the state frozen for the estimate, using the
result only up to the next switch. The conditional probability of any failed estimate is at
most the number of intervals times the uniform bound above.
The map Φi is β/α Lipschitz in s. Thus an incoming error e gives error at most (β/α)e +
ρ/α + 1/M throughout the next interval, including immediate readings at its start. The
incoming discrete coordinate is the left limit at a switch. Simultaneous jumps of the
independent walks have probability zero. On success over n intervals the error is at most
(ρ/α + 1/M )

n−1
∑

(β/α)j .

j=0

For each fixed path take ρ sufficiently small and then send M to infinity. Bounded
convergence of the conditional failure probabilities gives uniform convergence in probability
on [0, T ] to s(t), which stays below L.
The limiting speed is at least 1/β. Hence if the uniform error is at most d, the first time
τM of reaching J differs from its limit τ by at most βd for small d, by bracketing at τ ± βd
(αJ ≤ τ ≤ βJ < T ). This also works when a switch occurs at τ .
Mean convergence. From any unfinished record the frozen expected remaining scaled
duration is at most B = 2b + 2Jw for M ≥ 2. If Λ is the largest exit rate of Z, then in
the next 2B units the probability of no switch and completion is at least p∗ = e−2BΛ /2
by independence and Markov’s inequality. Iterating conditionally gives P(τM > 2Bn) ≤
(1−p∗ )n , so EτM → Eτ . The extra singleton takes mean at most a constant C∗ independent
of J, M . In two units require Z to be at i0 at time one and stay there for one unit, and the
first walk to visit r in that unit. The joint probability is uniformly positive by irreducibility,
finiteness, independence and the speed factor M/2 ≥ 1. Repeat from any state.
Periodic law. In the progress variable the jump rates are waij /(σi Di (s)). The period
transition matrix is strictly positive by following fixed paths. Its powers converge to
∑
stationarity. Propagate this law to get the periodic density p(s) relative to σi / j σj .
Write A = w diag(σ)−1 La and hi = pi /Di . The density equation uses symmetry of aij ,
while elapsed time per unit progress in state i is w/Di . Hence
p′ = −Ah,

F (w, a) = w ⟨1, h⟩ .

(4)

Here we average over the spatial weights and one period. Each period costs at most β, so
convergence of the entering laws and Cesàro averaging give Eτ /J → F from every start.
For the total scaled product time TJ,M , including the final singleton, we have
lim sup
M →∞

ETJ,M
C∗
Eτ
−F ≤
+
−F .
J
J
J

Choose J large on both sides, then M large. Since F ≥ α > 0, this proves (3).

8


Lluis Eriksson

Adding edges can make a transient walk recurrent

6 Amplifying the ratio
Set D = 1 + εg, with gi (s) = fi cos(ωs), ω = 2π and |fi | ≤ 1. For 0 < ε ≤ 1/4 we first
show
1 ∑ ω2
B(A) =
∥fλ ∥2σ .
(5)
F/w − 1 − ε2 B(A) ≤ 2ε3 ,
2 λ ω 2 + λ2
Here products of functions are pointwise. The subscript denotes orthogonal projection
onto the eigenspace of eigenvalue λ of A, self adjoint for the spatial probability weights.
If a periodic vector b has spatial mean zero at each phase and b′ = −Az, then ⟨b, z⟩ = 0.
Indeed on the orthogonal complement of constants this integrand is the derivative of
− ⟨b, A−1 b⟩σ /2. Apply this to p − 1, h − 1. Since p = h + εgh, Cauchy Schwarz gives
∥h − 1∥ ≤ ε/(1 − ε) in the joint norm.
Solve (k + g)′ = −Ak with k + g of spatial mean zero by taking
kλ = fλ

−ω 2 cos(ωs) + λω sin(ωs)
.
ω 2 + λ2

Use the same orthogonality with b = p−1−ε(k +g) and z = h−1−εk. As b = z +εg(h−1)
we get ∥z∥ ≤ ε2 /(1 − ε). Since ⟨1, g⟩ = 0 and ⟨1, p⟩ = 1, we obtain
⟨1, h⟩ = 1 − ε ⟨g, h⟩ = 1 − ε2 ⟨g, k⟩ − ε ⟨g, z⟩ .
Integration gives − ⟨g, k⟩ = B(A), proving (5).
Choice of network. Fix an integer K ≥ 1 and suppose 1 ≤ R ≤ K. Take three states
labelled a, b, c, and put
L∗ = 65536K,

m = 65536K 2 ,

P = m(1 + 2m).

Use masses (1, m, m) and f = (1, −3/(5m), −2/(5m)). Write
U=

3mL∗
,
5m + 3

V =

2mL∗
.
5m + 2

In particular V ≤ U ≤ 3V /2. Only the conductance on ac changes.
Walk

mean w

ab

ac

bc

X
Y

1
R

U
U

V
U

0
0

On X the vector f is a fast eigenvector of eigenvalue L∗ . In fact the two edge currents
from a are 3L∗ /5 and 2L∗ /5. On Y the equal conductances out of a make (0, 1, −1) a slow
eigenvector of eigenvalue RU/m ≤ 1. It has a nonzero component of f . Increasing the
conductance has changed the directions in the spectral decomposition.

9


Lluis Eriksson

Adding edges can make a transient walk recurrent

7 From a small gain to arbitrarily large costs
The squared norm of f is (1 + 13/(25m))/(1 + 2m). The squared norm of its projection
on the slow direction is 1/(50P ). Using 36 < ω 2 < 64 and L2∗ = 65536m in (5) gives
BX ≤

64
L2∗ (1 + 2m)

=

1
,
1024P

BY ≥

1 36
1
≥
.
100P 37
256P

Set ε = 1/(4096P ). The two error terms in (5) together consume at most half the
guaranteed gap. Hence
FY /R − FX ≥ ε2 /(512P ),

(

)

FY /FX ≥ R 1 + ε2 /(1024P ) ,

(6)

where FX ≤ 2 by the speed bound. By (3) we can retain half the relative improvement with
a finite word. The parameters depend only on K. Starting with identical walks of positive
cost, iterate while the ratio is at most K. Geometric growth forces exit after finitely many
iterations. The initial data may be rational. Formula (1) gives rational means, and the
choices of marked slots are finite binary data. Thus the product construction preserves
rationality. This proves Theorem 2.
□
Arbitrarily small increases. In fact any fixed factor greater than one can replace 3/2
in Theorem 2. Replace 3/5, 2/5 by rational p > q > 0 with p + q = 1 and p/q below the
desired factor. Use f = (1, −p/m, −q/m) and U = pL∗ m/(m + p), V = qL∗ m/(m + q).
With m = KL∗ the same eigenvectors work. The projection now has squared norm
(p − q)2 /(2P ). Thus P BY stays bounded below by a positive constant depending on p, q,
while P BX ≤ 64K/L∗ . Fix a sufficiently large integer L∗ and then a sufficiently small
positive ε in (5). This again gives a uniform strict gain for all R in the interval.
An effective alternative. The sizes required by (6) may be very large. For a strict
rational threshold one may instead enumerate all admissible finite positive rational pairs
on common connected supports with rooted words, testing (1) by elimination. Theorem
2 guarantees termination. This observation separates existence from any claim about
computational efficiency.
Preparing the blocks. For each j ≥ 1 choose such a pair with CY /CX > 2j . Rescale all
its conductances by CY . For each separate block we now have
CX < ηj = 2−j ,

CY = 1.

(7)

Prepend a singleton {r} to the word. This has zero cost from r and will remove dependence
on the position at the start of a block. All suffixes of the word, when started afresh at r,
have expected occupation per mass at r bounded by C. Indeed on a common trajectory
deleting an initial segment can only move each remaining reading time earlier. The
occupation up to the last reading is nondecreasing in that time. The suffix need not begin
with a singleton.
The rest of the proof converts (7) to statements about ordinary simple walks. The block
index, word length and number of vertices are held fixed in each approximation. We need
no uniformity over the finite networks in Theorem 2.

10


Lluis Eriksson

Adding edges can make a transient walk recurrent

8 An experiment with trees
We first describe an ideal calculation on levels of equal vertices. A level of width N consists
of N distinct vertices. Between equal levels a link is a perfect matching. A doubling link
joins every parent to two private children. Along any chain all conductances of individual
edges are one. Whenever each vertex of a level has the same number of neighbors in each
other level, projection of simple walk to the level labels is Markov. Its conductances are
the numbers of edges between levels. In particular a link of width N has resistance 1/N .
This projection requires no uniformity of the starting law inside a level.
One stage. Suppose the finite connected part has a number of designated levels called
ports, all of width N . At each vertex in the ports of one letter attach a new edge to a
vertex z, then one more edge to the root of a fresh infinite binary tree. Every attachment
is private. There may be recurrent rays hanging from single vertices, including one at z.
Excursions into them return almost surely. Starting in the finite part, the walk eventually
stays in one new tree almost surely. Indeed a trial from a port has a positive probability to
escape, and the walk stripped of returning excursions cannot avoid all these trials forever.
The resistance from a port vertex to infinity in its new branch is three, since the resistance
∑
from a binary root is l≥1 2−l = 1. Equivalently a step to z succeeds in escaping without
returning to the port with probability 1/3, by ruin on the branch or by voltage division.
From the finite graph this is a killing conductance N/3 at every selected port level. Old
finite trees attached at one point have no effect.
Let L0 be the Laplacian on projected finite labels, ignoring such decorations. Let B be
diagonal with entries N/3 at the selected ports and zero elsewhere. For input law p, the
vector of expected visits divided by the full finite step degrees in projection, and the law
of the port of final escape, satisfy
(L0 + B)u = p,

q = Bu.

(8)

Here a degree in projection counts all incident edges of the level, including edges to
excursions. This follows by counting departures along each link, canceling returning
excursions, and charging only successful departures for escape. One can first remove all
excursions and then restore their geometric numbers of trials. In particular at the root we
multiply u(o) by its actual degree. To check the accounting directly, let di be the degree
sum at level i and li its expected visits. If cij edges lead to j, the mean number of such
moves is li cij /di . Return moves from a fresh branch cancel two thirds of the moves into it.
Thus net outflow, including killing, is pi with ui = li /di . The trial argument gives finite
expected visits to each core level, regardless of the mean length of a returning excursion.
Iteration. Record root visits through the stage and start the next stage at the recorded
port of escape. Each letter has its own ports. This is a calculation with fresh walks at
stage boundaries. It does not assert that the time of final escape is a stopping time. We
justify the iteration for deterministic time intervals in Section 11.

11


Lluis Eriksson

Adding edges can make a transient walk recurrent

9 Implementing one word with degree three
Fix a block. For each vertex x of its weighted graph make a chain of levels of width N ,
one position for each incident path or port, plus an initial representative. Consecutive
positions use links of width N . The distance in resistance along any such chain tends to
zero as N tends to infinity. The representative of r will be linked by a single matching to
a junction bj outside the experiment.
Y
For x = cX
uv > 0, y = cuv use a path of n = ⌈N/x⌉ links between dedicated positions of u
and v. Number positions from zero. Add in H a matching across each pair of links from
3i + 1 to 3i + 3 for
j
k
0 ≤ i < k = 34 (n − N/y) .

Use the same pairing as along the two links. Since y ≤ 3x/2 we have k ≤ n/4 + 1/2, so
3k < n for large N . The triangles have disjoint vertices. Only their two endpoints gain a
neighbor, bringing their degrees to three. Each replaces resistance 2/N by 2/(3N ), giving
total (n − 4k/3)/N → 1/y. In G it is n/N → 1/x. Add the missing matchings in G after
this block. Each incidence of a vertex in a letter gets a separate leaf level linked to its
own chain position. This leaf is its port.
y
base

x

extra

detour

port

z

binary tree

Figure 2. Each dot stands for a level. The dotted matching opens first in the larger graph. The
port bypass and the long detour are common to both.

Limit of the ideal calculation. Cut the graph at the representative of r and work on
the module alone. Eliminate path interiors by series resistance. The remaining graph has
fixed size. Its interchain conductances converge to the prescribed weights. For unit input,
the absolute current on every link is at most one, by summing (8) on a voltage superlevel
set separating its endpoints. The same bound holds for every killing current. All voltages
are nonnegative by the minimum principle. At selected ports voltages are at most 3/N ,
and along the short chains and port links each difference is at most 1/N . Voltages are
bounded everywhere by paths to a selected port using the fixed connected support.
Thus every subsequential limit collapses each chain and its leaves. Summing (8) over
them gives exactly (1), with the absorbed law aggregated at the corresponding vertices.
Uniqueness gives convergence, including for varying input laws with convergent aggregates.
Induction applies to the whole finite word and to all its suffixes. The limit after each letter
is its entrance law, since the current killed at each port is the probability of escape there.
The next letter sees this law as its input, even if some of its target vertices were just read.

12


Lluis Eriksson

Adding edges can make a transient walk recurrent

10 Connecting the experiments
Set N0 = 1, and start with a single vertex o. Choose strictly increasing powers of two
Nj ≥ 2j . The horizontal part of Figure 1 has a junction bj of width Nj . From bj a
matching leads to an outgoing level oj of the same width. Put o0 = o. The next block
opens a matching from oj to a level zj , and then uses doubling links from zj until reaching
bj+1 . These links and the module of block j + 1 become accessible together. The outgoing
matching, incoming edge and matching to the module use at most three edges at each
junction vertex.
For each spine or port opening edge, and only for those, allow a long path in parallel,
with private interior vertices and common length per matching. At the instant of opening
we initially treat this path as two separate recurrent rays. For all later experiments we
use the completed finite detour. Section 11 explains the convention. The outgoing vertex
and zj require special care with the degree. Insert one matching after zj before beginning
the doublings, so that zj has just one forward neighbor. The root has degree two after
its first opening. Similarly the port and its z in Figure 2 have degree at most three. All
intermediate vertices satisfy this bound as well.
Resistance budget. The three matchings from bj through the inserted link cost at most
∑
3/Nj in resistance. The doublings to bj+1 add at most h≥1 1/(2h Nj ) = 1/Nj , giving 4/Nj
in all. The initial stretch costs at most four. The resistance from o to any representative
of r along its spine and entrance link is therefore at most nine. Completed modules are
attached at single projected points, so they cost nothing in this calculation.
Choose Nj so large that the distance along the links from either singleton port of r to bj
is at most ηj . By Section 9 also require, on both sides, the following properties for (8) on
the module, charging voltage at the representative of r.
• From the port of the prepended singleton, the remaining word costs within ηj of C.
Require error at most 1/4 as well.
• Starting at the representative, each suffix including the full word costs at most
C + min(ηj , 1/4).
All choices are possible since there are finitely many requirements. The first singleton
gives the same projected restart from every input. Each width can be found by testing
successively larger powers of two, since (8) uses rational data.
When input is in the module, the voltage at the root equals the voltage at the representative.
Indeed the rest is attached there and carries zero net current on every external branch.
For input on the old side all mass first enters through the representative. Its voltage
is computed with unit input there, and the extra root voltage is at most the length in
resistance from the source to the representative. These assertions also follow by adding
the voltage of a unit flow to the representative, grounded there. A source on the preceding
module side contributes this extra voltage only along the common part of the routes to
the root and to that source.

13


Lluis Eriksson

Adding edges can make a transient walk recurrent

11 A deterministic schedule on one vertex set
11.1 The inductive construction
Fix the words and widths first. Index their letters in order by l ≥ 1, including every
prepended singleton. With mj letters in block j, put δl = ηj /(4mj ) for its stages. Let
S0 = 0 and Sl = Sl−1 + tl . Stage l governs steps Sl−1 ≤ t < Sl . We construct the positive
integers tl and the remaining lengths on both sides together.
Invariant after stage l. A finite connected part contains the blocks reached so far, all
completed detours and all their truncated trees. A separate ray of degree two away from
its base represents each unopened detour at an unused port or at the last outgoing level.
Only the near end is present. The data include all possible histories through time Sl
with their probabilities on either side. Each history has used at most the first Sl edges of
any ray. Subsequent choices preserve every such history and probability, identifying ray
vertices by distance from their bases. Initially the part is just o with one ray and the only
history is (o).
Step l from stage l − 1. At a block start open the direct spine matching. At its far ends
install the inserted matching, the doublings, the junction, the module and its outgoing
level as in Section 10. Give the new outgoing level and the new ports their rays. Add the
triangle edges of this block in H and those of the preceding block, if any, in G. Within a
block retain these choices.
At every stage open the direct edges of its letter from the prescribed ports to new vertices
z, with fresh infinite binary trees one edge beyond z. For every direct edge opening now,
whether on the spine or at a port, keep the near ray and attach an independent copy of
a ray at the far end. This is the infinite experiment. Rays carry no escape current. All
previously opened detours and trees remain finite.
Choosing the duration. Use every possible endpoint at time Sl−1 , including those on
rays. There are finitely many by the step bound and degree bound. From each such point
the experiment eventually stays inside a single fresh binary tree almost surely by Section 8.
A walk on a ray first returns to its base almost surely. Even after the last departure from
the port, visits to z cannot persist forever since each gives a positive chance to return to
the port.
For a start x let Ax (t) be the event that from time t of this experiment onward the walk
stays in one fresh binary tree. These events increase to an event of probability one. Choose
the least positive tl for which P(Ax (tl )) ≥ 1 − δl for all starts on both sides. This choice
uses only the laws.

14


Lluis Eriksson

Adding edges can make a transient walk recurrent

11.2 Why finite paths preserve all previous steps
Computing the deadline. At depth h below the binary root the probability of never
hitting z is 1 − 2−(h+1) , by ruin for the radial walk with outward probability 2/3. Thus
P(Ax (t)) is the expectation at time t of this number in a fresh tree and zero elsewhere.
Every trial horizon involves a finite ball and rational probabilities. This gives a terminating
exact search even though the event refers to the infinite future.
Completing the step. Retain each new tree through depth tl + 1. For each spine or port
opening of width W at this stage use detours of common integer length
dl (W ) = 1 + max{2(1 + Sl ), W }.
Replace the two rays of each direct edge by that path, identifying their initial segments
with the corresponding ends. It is an additional route in parallel with the direct edge.
Keep all rays whose openings are still pending.
A history entering the stage a edges along a near ray has a ≤ Sl−1 . Even if it continues
outward for the entire stage it reaches at most a + tl ≤ Sl . From the far end it can
use at most tl edges of the other ray. The two segments through distance Sl + 1 are
disjoint. Thus all transition choices along every possible history agree up to the deadline,
including for histories which change ends via the direct edge. Fresh tree depths beyond
tl + 1 are unreachable. This proves the invariant by induction, with the same bound on
every remaining ray.
The actual graphs. Every ray is resolved at a finite stage. Take all finite pieces so
obtained, including all detours and all finite trees, on their countable union of vertices
from the outset. Omit only the direct opening edges and triangle edges until their specified
addition times. The detours connect both ends even before opening. Every vertex of a
module can reach its junction by lifting a path of labels to the representative of r and
then taking the entrance link. Such lifts exist since every link along these routes is a
matching covering both levels. Each junction vertex has a route to o through the spine.
This proves connectivity on the common set at every time. The step bound proves that
future pieces cannot change any earlier step law. Indeed each finite history is preserved at
every substitution, and all incident edges used to determine its probabilities are eventually
fixed.
The two schedules are deterministic and increasing. They differ only on the current block’s
triangle matchings, which are disjoint and finite by Section 9. At the next block G acquires
all of them. Thus the unions coincide. Replacing each extra edge by its two original links
proves the distance bound.
What parking preserves. Couple a stage to its infinite experiment by using the same
steps up to the deadline. On Ax (tl ) the actual walker then occupies the finite tree of the
recorded escape port, and all ideal root visits occurred before the deadline. Thus the ideal
count agrees with the actual count on [Sl−1 , Sl ). The event is used only in the coupling. It
never sets an opening time.

15


Lluis Eriksson

Adding edges can make a transient walk recurrent

12 Opposite return laws
At the start of a block condition on the past of the actual walk. Couple its stages to the
iteration of (8) using a fresh infinite continuation in each stage. Up to the first failed
parking, the output port is the correct projected input for the next experiment. From a
parked position the return to that port is certain, even by way of the now finite detour.
The subsequent projected law depends only on the port label. Use independent randomness
for the next stage, including when a previous experiment has failed and the ideal iteration
must be continued separately. A union bound shows that the conditional probabilities of a
root visit in the two experiments differ by at most ηj /4. The same error bounds failure to
end in the last tree. The bound compares events, so it requires no estimate for the number
of visits on a failed coupling. In particular we never condition the projected transition law
on parking by its deadline.
Smaller walk. Except for a summable probability, block j ≥ 2 starts parked at the last
port of the preceding block. From there the ideal experiment first hits that port. The
source to representative distance for the new block is at most
ηj−1 + 4/Nj−1 + 1/Nj .
It bounds the added root voltage in the first stage. For unit input at the new representative,
the entire word costs at most CX +ηj by the second requirement in Section 10. Consequently
the expected number of ideal visits is at most
(

)

2 ηj−1 + 4/Nj−1 + 1/Nj + 2ηj .
Here two is the degree of o. The unconditional probability of any actual visit in this block
is at most this expectation bound plus ηj−1 /4 for a failed start and ηj /4 for the current
coupling. These bounds are summable. The first Borel Cantelli lemma gives transience,
since every block has finite duration.
Larger walk. No parking assumption is needed on entry. The first singleton forces the
restart at its port in the ideal calculation. Write Vj for the ideal number of visits. By the
first requirement of Section 10, EVj ≥ 2(1 − 1/4) = 3/2. Conditional on the first hit of o,
the expected number including that hit is at most
2(9 + 1 + 1/4) < 21.
Indeed restart the current infinite experiment at the hit and use the suffix estimate with
unit input at the representative. Only this stage pays the spine resistance. This use of the
strong Markov property is at a first hit, before the final departure from the core. Condition
first on all preceding stages having missed o, then use the first hit in the present stage.
No bound depends on the stage index.
Thus the ideal probability of a visit is at least 1/14. For j ≥ 3 the actual conditional
probability is at least 1/14 − ηj /4 > 1/28. Iterating conditional expectations bounds the
chance of missing k consecutive such blocks by (27/28)k . This gives almost sure recurrence
and proves the return assertions of Theorem 1.
□

16


Lluis Eriksson

Adding edges can make a transient walk recurrent

13 Geometry and checks
13.1 Frozen graphs and a variant with finite graphs
Frozen recurrence. Freeze either graph at any finite time. Each module with its detours
and trees is finite and meets the projected spine at just one junction. Excursions into
it return there almost surely. The infinitely many unopened spine detours are in series
after projection. A matching of width W with its direct edges still absent contributes
dl (W )/W > 1 by Section 11. Thus the resistance along the spine diverges.
For example, take distant junctions as absorbing boundaries along with o. From a fixed
intermediate junction the probability of reaching the distant one first is its resistance
distance from o divided by that of the distant junction, by voltage division. This tends
to zero. A walk confined to the finite part before a given boundary cannot avoid both
boundaries forever. Applying this argument after departure from o gives almost sure
return. The root is a singleton level, so recurrence of the projection gives recurrence in
the original graph.
The union. Send a unit flow along the direct spine alone, splitting equally at every
doubling. At width W each link of a matching carries 1/W per edge. The energy of the
∑
flow is at most 4 j≥0 1/Nj ≤ 8 by Section 10, giving transience. This proves Theorem 1.
□
Variant. There are also sequences on common finite sets Vt ↑ V with the same nesting,
degree, discrepancy and return conclusions. This variant is separate from the fixed vertex
set comparison of Section 1.1.
Proof. Omit all detours and rays. At a block start add its direct spine connection, the
levels through its outgoing level and the entire module, keeping the triangle schedule. At
each letter add its direct port edges, the vertices z and the attached trees. Recompute
the deadlines inductively with these rules. With infinite fresh trees the finite core still
gives almost sure escape and the same radial formula. Truncation at depth tl + 1 preserves
every step through the deadline. Each stage adds only finitely many vertices and edges,
identically on both sides except for triangles.
The killing conductance is still N/3 and the module estimates are unchanged. The spine
bound counts direct edges even without parallel paths. Now deg(o) = 1 from the first step,
so the smaller walk has half the upper bound in Section 12. On the larger side EVj ≥ 3/4
and the mean conditional on a hit is at most 9 + 1 + 1/4 < 21/2. This gives the same
lower bound 1/14 before the same parking error. Summability and the conditional miss
bound therefore give the two return laws. The union still carries the displayed flow. □

17


Lluis Eriksson

Adding edges can make a transient walk recurrent

13.2 Reproducing the finite comparison
Use the six letters of (2) with the second conductance either one or 3/2. The limiting
∑
costs are 15/8 and 227/121. The entries are ⌊106 6a=1 ua (0)⌋ with no spine or prepended
singleton.
Width

Smaller

Larger

16 3737500 3723636
256 1996680 1996752
4096 1882634 1883608
65536 1875477 1876506
Exact algorithm. Start with five representatives numbered 0 to 4, each the tail of its own
chain. Extending a chain means adding a fresh tail joined to the old one with conductance
N . For i = 0, 1, 2, 3 in order, extend chains i and i + 1 once each and join their new tails by
conductance one, except that for i = 1 the larger side uses 3/2. This eliminates paths of
length N , with N/4 triangles on the changed path. Next, in reading order, for each vertex
in each letter extend its chain once and attach a fresh leaf to that tail by conductance N .
Let Sa consist of the leaves for letter a. There are 5 + 8 + 2 · 10 = 33 vertices.
Form the Laplacian L0 and put p0 = δ0 . With Ba = (N/3) diag(1Sa ), solve (L0 +
Ba )ua = pa−1 and set pa = Ba ua for each letter. Sum at the original representative
before rounding. The functions expanded and walk in exact.py perform this calculation.
Run python3 verify.py from the project directory to obtain all eight fractions and
compare the rows with this source. For example, at width 16 the fractions are 299/80 and
369187335/99146992. The script checks each fraction independently by voltage differences
on the reduced tree before taking the floor.
Even the direction changes at small width. The table illustrates the approximation.
Section 9 proves convergence. Passage.lean checks algebraic implications and finite
certificates. The probabilistic arguments, limits and infinite construction are proved here
on paper.

References
[1] A. Dembo, R. Huang and V. Sidoravicius. Walking within growing domains: recurrence versus
transience. Electronic Journal of Probability 19 (2014), paper 106. Quoted version 1312.4610v4.
[2] R. Li and J. Park. Recurrence and transience of random walks in monotonically changing
environments. Preprint 2609.28848v2, 26 September 2026.
[3] G. Amir, I. Benjamini, O. Gurel-Gurevich and G. Kozma. Random walk in changing
environment. Stochastic Processes and their Applications 130 (2020), 7463 to 7482.
[4] L. Lovász. Random walks on graphs: a survey. Yale report YALEU/DCS/TR-1029 (1994),
Monotonicity.
[5] M. T. Barlow, J. Ding, A. Nachmias and Y. Peres. The evolution of the cover time. arXiv
1001.0609v2, Proposition 1.4 and preceding example.
[6] L. Ciardo. The Braess’ paradox for pendant twins. arXiv 1909.12549v1, Theorem 2.2.

18

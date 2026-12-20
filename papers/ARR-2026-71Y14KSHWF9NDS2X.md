# Greedy recovery of planted cliques

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-71Y14KSHWF9NDS2X/](https://airr.science/papers/ARR-2026-71Y14KSHWF9NDS2X/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-71Y14KSHWF9NDS2X/ARR-2026-71Y14KSHWF9NDS2X-v1.pdf](https://airr.science/papers/ARR-2026-71Y14KSHWF9NDS2X/ARR-2026-71Y14KSHWF9NDS2X-v1.pdf)
- **AIRR Identifier:** `ARR-2026-71Y14KSHWF9NDS2X` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave150
- **AIRR-RATING-1.4 Screening:** 8.00/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202671y14kshwf9nds2x.v1](https://n2t.net/ark:/77985/a1arr202671y14kshwf9nds2x.v1)

## How to Cite

> Lluis Eriksson (2026). Greedy recovery of planted cliques. AIRR.SCIENCE, ARR-2026-71Y14KSHWF9NDS2X (v1). https://airr.science/papers/ARR-2026-71Y14KSHWF9NDS2X/

```bibtex
@article{arr_2026_71y14kshwf9nds2x,
  author  = {Lluis Eriksson},
  title   = {{Greedy recovery of planted cliques}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-71Y14KSHWF9NDS2X (v1)},
  url     = {https://airr.science/papers/ARR-2026-71Y14KSHWF9NDS2X/},
}
```

## Abstract

In a random graph of density one half with a planted clique of size k, repeatedly remove a vertex of minimum degree until a clique remains. We prove that for k 0.99, with probability tending to one the terminal clique lies in the planted set and contains at least a twentieth of it. Every outside vertex misses at least k/50 members of the terminal clique. This disproves the failure prediction in Problem 1.5 of the 2017 AIM list on phase transitions in randomized computational problems. It also gives exact recovery by the original inclusion pass of Feige and Ron. The proof exposes a row at a time subject to the degrees still prescribed. Switching along alternating circuits identifies a common drift. After subtracting it, we bound the smallest outside score by a solution of a heat inequality. A straight line for Brownian motion then protects enough planted vertices to sustain their degree advantage. An exact comparison between two rows handles the last stages. 4mm

## Full Text

AIRR.SCIENCE · ARR-2026-71Y14KSHWF9NDS2X v1 [Mathematics] 19 Dec 2026

RANDOM GRAPHS

PROBABILITY

Greedy recovery of planted cliques
Lluis Eriksson
Abstract. In a random graph of density one half with a planted clique of size k, repeatedly
√
remove a vertex of minimum degree until a clique remains. We prove that for k ≥ ⌊0.99 n⌋,
with probability tending to one the terminal clique lies in the planted set and contains at
least a twentieth of it. Every outside vertex misses at least k/50 members of the terminal
clique. This disproves the failure prediction in Problem 1.5 of the 2017 AIM list on phase
transitions in randomized computational problems. It also gives exact recovery by the
original inclusion pass of Feige and Ron.
The proof exposes a row at a time subject to the degrees still prescribed. Switching along
alternating circuits identifies a common drift. After subtracting it, we bound the smallest
outside score by a solution of a heat inequality. A straight line for Brownian motion then
protects enough planted vertices to sustain their degree advantage. An exact comparison
between two rows handles the last stages.

1 The deletion rule
On n labelled vertices fix a set K of size k. Join all pairs in K and toss independent fair
coins on every other pair. Call vertices of K planted and the others outsiders. A random
uniform plant follows by averaging. Take the following two steps from Feige and Ron [2,
section 3].
1. Until the remaining graph is complete, delete one vertex of minimum current degree.
Write C for the remaining set.
2. Visit the deleted vertices in reverse order, adding a vertex if it is adjacent to every
vertex in the growing set.
Ties can use the least label as in [2], fresh uniform choices, or any rule based on the degree
history, previously deleted rows and independent randomness. Our probability bound
applies to each such rule. It does not require a simultaneous event for every possible
ordering of ties.


Lluis Eriksson

Greedy recovery of planted cliques

2 Result and proof strategy
√
Theorem 1. Let ⌊99 n/100⌋ ≤ k ≤ n. With probability tending to one as n → ∞,
C ⊆ K,

|C| ≥ k/20,

|C \ N (w)| ≥ k/50 (w ∈
/ K).

(1)

Here N (w) denotes the neighbours of w in the input graph. Consequently the inclusion
pass returns exactly K, even in arbitrary order. Indeed every planted vertex can enter
and the fixed set C blocks every outsider. Both passes take O(n2 ) elementary operations
on labels and degrees with the least label rule. Neither needs k.
√
The question. Feige [1] asks for a proof that at k ≤ n the first step fails with high
√
probability, counting just one surviving planted vertex as success. Already k = ⌊ n⌋
reverses that conclusion. Feige and Ron [2, Theorem 1] proved recovery with probability
√
at least 2/3 for a sufficiently large constant times n. Their experiments suggested that
the constant one might work. They identified the obstacle to iterating a degree argument.
Surviving degrees are biased, and the two populations suffer different selection effects.
Other algorithms give different guarantees. Dekel, Gurel Gurevich and Peres [3, section
3.1] used randomqsubsets and filtering, with a reported constant 1.261. Message passing
[4] works above n/e by a fixed factor. For recent improvements in polynomial time see
[5]. Our result concerns single vertex deletion. It leaves the optimal constant for that rule
open.
√
Why the constant matters. At k = n the initial degree boost is just one standard
deviation. Sorting once by initial degrees leaves many outsiders above even typical planted
vertices. The issue is whether rescaling that boost as the graph shrinks can offset the loss
of planted neighbours along a trajectory chosen from the same graph.
√
Strategy. First take k/ n bounded. On every fixed interval 1 ≤ v = n/m ≤ T of
inverse remaining fraction, the random parts of the degrees have a common centering and
Brownian variance in v. We only need one sided estimates for smooth functions of these
scores. The outside population has mass at most 1/v when divided by n. An explicit
heat comparison with this cap gives an upper bound on the minimum outside score. A
separate estimate counts planted trajectories above a line, even among nonneighbours of
each deleted outsider. A strict gap closes the argument up to T . Finally we send T to
infinity using a different estimate that holds in residual graphs of every size. The same
√
estimate alone handles k/ n → ∞.

2


Lluis Eriksson

Greedy recovery of planted cliques

3 Conditioning on degrees
Write m for the remaining size, r for the remaining plant size and f = m − r. For
bookkeeping continue deleting minima past a complete graph if needed. Let H have entry
+1 for an edge and −1 for a nonedge on pairs outside the forced block. Put zero on the
diagonal and throughout the block. Restrict to the remaining vertices and set
Si =

∑

Hij ,

S̄ = m−1

j

∑

Si .

i

The signed degree, twice the current degree less m − 1, is Si + (r − 1)1i∈K .
Reveal K, the independent tie randomness and the initial degrees. At each deletion reveal
just the row of the departing vertex w on the remaining set. Write F for the information
before the row. The next vertex is known. Conditional on F, the remaining graph is
uniform subject to its prescribed degrees and forced edges. Indeed each completion with
those degrees gives the same earlier degrees upon replacing the exposed rows. All such
inputs have equal probability.
√
In sections 3 to 9 assume k ≤ M n and m ≥ n/T , for fixed M, T . Constants may depend
√
on them. We give details of the conditional estimate because an error of order 1/ n per
edge could change the result.
Lemma 2. With probability tending to one, simultaneously at these stages, maxi |Si | =
√
O( n log n). For all free pairs,
Si + Sj − S̄
log2 n
E(Hij | F) =
+O
.
m
n
(

)

(2)

√
For distinct free pairs e, e′ the conditional product mean is O(log n/ n). In addition, for
any prescribed polynomial number of tests at these stages, with weights 0 ≤ ai ≤ 1 known
at the stage and j any known outsider,
∑

ai Hij ≤ n1/3 .

(3)

i∈K remaining

The weights may be functions of all prior information.
Control of atypical completions. Let B be the event that the original sign matrix has
√
operator norm greater than L n. For a sufficiently large absolute L, P(B) ≤ e−n . For
a fixed unit vector u, its quadratic form has independent signs with squared coefficients
summing to at most two. Apply the exponential moment bound for signs on a 1/4 net of
size at most 9n . Approximation costs a factor two in norm.

3


Lluis Eriksson

Greedy recovery of planted cliques

4 Switching on six vertices
We do not condition the uniform law on the norm bound. Instead let p = P(B | F). We can
also work after revealing at most k+1 extra free entries, using the corresponding conditional
probability. At any polynomial number of these actual histories the probabilities are at
most n−10 with high probability by the tower property and Markov’s inequality. Auxiliary
reveals for different tests are made separately, without enlarging the main history.
Temporarily put zero at extra fixed entries of H, subtracting their contributions from the
row sums. Write B for the indicator matrix of all forbidden positions, including loops,
√
∑
and bi for its row sums. Thus bi = O( n) and bi = O(n). On B c both H and B have
√
√
norm O( n) by restriction and the row bound on the changes. Suppose max |Si | ≤ A n,
where 1 ≤ A ≤ O(log n), allowing a constant increase for extra entries.
Fix a free pair ij of sign s. Count simple paths from i to j of length five with successive
signs −s, s, −s, s, −s on free pairs. Flipping this path and ij preserves degrees and gives an
involution with opposite sign. Multiply the count by 25 /m4 to obtain N . With conditional
expectations throughout,
E[sN ] = 0,

N =m

[(

]

)2

(P + D−s )(P + Ds ) (P + D−s )

+ O(1/m),

(4)

ij

where P = 11T /m with 1 the vector of ones and Dt = (tH − B)/m. The ordered product
counts walks. A repeated vertex leaves at most three free choices of internal labels.
√
On B c each D has norm O(m−1/2 ) and ∥D1∥∞ = O(A/ m). The term with no D is one.
The five single terms together give
−s(Si + Sj − S̄) − bi − bj
+ O(1/m).
m

(5)

The three interior signs sum to s. In particular the forbidden block does affect the count
at first order.
u

v

z

u

v

z

←→
i

j

t

i

j

t

An alternating circuit with s = +1 on the left. Teal denotes edges and red nonedges.

4


Lluis Eriksson

Greedy recovery of planted cliques

5 From counts to conditional means
For clarity, group consecutive D factors into runs. When at least one P occurs, the leading
m in (4) leaves a product of endpoint factors (D(1) · · · D(j) 1)i or their reversed versions and
interior factors 1T D(1) · · · D(j) 1/m. Empty factors are one. Interior runs are O(m−j/2 ).
Endpoint runs of length j ≥ 2 are O(m(1−j)/2 ) by the norm bound. A run of all five
contributes O(m−3/2 ).
Thus among terms with at least two factors D, all are O(A2 /m) except a run of exactly
two at one end with no other D. At i this term is
(D−s Ds 1)i = −m−2

∑

Hiu Su + O(A/m).

u

Indeed bu = O(m) and bi max |Su | = O(Am). The expression at j is identical with the
√
labels exchanged. These exceptional terms are O(A/ m) at worst. All normalized counts
and individual terms are absolutely bounded even on B by entry sizes. We obtain the
preliminary estimate
∑

√
|Es| = |E[s(1 − N )]| = O(A/ m + p).

(6)

Now return to the main history. With one additional sign exposed, (6) and the tower
√
property give |E[sHiu ]| = O(A/ m + p) for a different free pair. Indeed reveal s first,
apply the preliminary bound to Hiu with ij fixed, then average the new error probability
back to p. The same reasoning applies to any two distinct pairs. Crucially, Su in the
exceptional term is already fixed before exposing s. After multiplying by s and taking
expectations that term costs only O(A2 /m + p), including u = j separately. Likewise the
terms bi , bj in (5) cost O(A/m + p) since they multiply Es. Substituting into (4) gives (2)
with error O(A2 /m + p).
√
Closing the degree bound. Stop at the first p > n−10 or Am = 1 + max |Si |/ n > log n.
The initial maximum and all partial martingale sums for the rows Hiw up to deletion of i
√
are O( n log n) with high probability by bounded differences and a union bound. Here
each sign in a martingale sum is centered given its history. Entries within the forced block
are zero. Equation (6) gives, up to and including the first exit,
q

Am ≤ O( log n) +

O(1) ∑
Al .
n l>m

Indeed each increment of Si before its deletion is −Hiw , whose predictable part is bounded
√
by O(Al / n + n−10 ) at size l. Iteration costs at most (1 + O(1)/n)n . Hence there is no
exit with high probability.

5


Lluis Eriksson

Greedy recovery of planted cliques

6 The common centering
To finish Lemma 2, for each test in (3) expose the entries of column j to remaining
planted vertices in order. Equation (6) bounds the sum of absolute conditional means by
√
O(k log n/ n) on the good histories. The centered sum has tail at n1/3 /2 bounded by
2 exp(−cn2/3 /k) by bounded differences. The estimates for actual auxiliary histories in
section 4 allow a union bound. This proves the lemma.
□
Use the time v = n/m. Initialize Z = 0 at v = 1. At each step set
√
√
n
n
S̄ − Sw
α=
,
∆Z = α
,
Xi =
Si − Z.
m−1
m
m
Here and below ∆ denotes the next value less the current value. For i surviving the step,
(

)

Si + Sw − S̄
∆Xi = α
− Hiw ,
m

∆v =

n
.
m(m − 1)

(7)

Thus changes in the conditional means caused by the deleted row shift both populations
by the same amount, apart from forced pairs. The actual order of signed degrees is the
√
order of Xi for outsiders and Xi + v(r − 1)/ n for planted vertices.
Lemma 3. For a smooth test g(v, x) with bounded derivatives through order three, the
predictable part of its increment for i ̸= w on a free pair is
E[∆gi | F] = (gv + 12 gxx )(v, Xi )∆v + O(n−3/2 log2 n).

(8)

For a forced pair it costs O(n−1 log n) instead. Average centered increments with predictable
weights of modulus at most one over outsiders with divisor n or over planted vertices with
√
divisor k. Omit w. For k ≍ n the cumulative centered averages are oP (1) uniformly over
all partial sums and polynomially many such tests with common derivative bounds.
Proof. Work until the stopping conditions in section 5. The free increment has conditional
mean O(n−3/2 log2 n), second moment ∆v + O(n−3/2 log n) and size O(n−1/2 ) by (2) and
(7). Taylor expansion gives (8). Forced increments are predictable. The conditional
covariance of two distinct free test increments is O(n−3/2 log n) by the pair bound applied
to the two first derivatives, with the remaining products O(n−3/2 ).

6


Lluis Eriksson

Greedy recovery of planted cliques

Concentration. The diagonal terms add O(1/(nk)) or O(1/n2 ) to the conditional variance
of the average. Total predictable variance is O(n−1/2 log n) and jumps are O(n−1/2 ). For a
centered jump J take λ = ±n1/4 . Since |λJ| ≤ 1, its conditional exponential moment is at
most exp(λ2 E[J 2 | F]). Dividing each exponential by its conditional mean gives factors
whose product is a martingale. At threshold n−1/10 the tail bound 2 exp(−n3/20 + O(log n))
permits any polynomial union bound. The stopping event has probability tending to zero.
The exceptional forced steps occur at most k times, so even their total predictable cost is
o(1).
□

7 A bound on the outside minimum
Write Φ, φ for the standard normal distribution function and density and Ph for convolution
with a normal of variance h. Use the constants
D = 7/4,

E = 9/100,

b(v) =

√

v − D + 3E log v.

(9)

Proposition 4. For every fixed T > 1, uniformly up to v = T ,
min

i outside remaining

Xi ≤ b(v) + oP (1).

There are outsiders at all these stages for large n.
A comparison function. The identity Q′′ + yQ′ + 2Q = 0 below suggests a heat solution
√
v −1 Q((x + D)/ v). The quadratic correction widens the right tail to cover the initial
normal law. The logarithmic term compensates for this change in the differential inequality.
For x ≤ b(v) put G(v, x) = 1/v. To the right use the parametrization
x = X (v, y) =
G(v, x) = Q(y)/v,

√

v y − D + 3E log v + E(y − 1)2 ,
2

Q(y) = ye(1−y )/2 ,

y > 1.

(10)

The initial comparison G(1, x) ≥ 1−Φ(x) is proved in section 11. On the right Gv ≥ Gxx /2.
√
√
To check this, put W = Xy / v = 1 + 2E(y − 1)/ v. Differentiation at fixed x and division
by −Q′ (y) > 0 give the equivalent inequality
2vXv ≥

vXyy
vQ′′
2Xy Q
−
.
−
Xy2
Q′ Xy
Q′

√
Use Q′′ /Q′ = 2y/(y 2 − 1) − y and Q/Q′ = −y/(y 2 − 1). Subtract v y and divide by 2E.
The result reads
2y
2y/(y + 1) − y(y − 1)
3 ≥ W −2 +
+
.
y+1
W
The slack times (y + 1)W 2 is (W − 1)((y + 3)W + y + 1) + (y − 1)2 (y + 2)W .

7


Lluis Eriksson

Greedy recovery of planted cliques

Transfer to the graph. The profile has matching first derivatives at b since Q′ (1) = 0. On
the left Gv − Gxx /2 = −1/v 2 . For 1 ≤ u < v and x ≥ b(v) + ρ with ρ > 0, differentiating
Pv−s G(s, ·) and integrating in s gives
√
Pv−u G(u, ·)(x) ≤ G(v, x) + (v − u)Φ(−ρ/ v − u).

(11)

Indeed b increases. Integration by parts on the two sides gives no interface term, and the
derivatives are bounded on compact time intervals.
Fix γ > 0 and smooth the empirical upper tail,
F (v, x) =

∑
1
Φ((Xi − x)/γ) ≤ 1/v.
n i outside remaining

For mesh times u ≤ v ≤ T , Lemma 3 implies uniformly in x and in both times that
F (v, x) ≤ Pv−u F (u, ·)(x) + oP (1).

(12)

√
Use g(s, z) = Φ((z − x)/ γ 2 + v − s), which solves the backward heat equation. Deleting
a term can only decrease the sum. A grid of spacing 1/n on [−n, n] suffices by Lipschitz
continuity. Outside this interval the two smoothed tails are within o(1) of zero or of their
respective masses since max |Xi | = OT (log n) by section 5 and the formula for Z. The
masses are nonincreasing. For a fixed γ, derivatives of all these tests through order three
are bounded independently of the mesh times.
Initially F (1, x) ≤ G(1, x) + O(γ) + oP (1) uniformly. The initial outsider signs satisfy the
ordinary central limit theorem. Any two rows share only one sign, so their normalized
sums converge jointly to independent normals. The second moment method at finitely
many points and monotonicity give uniform convergence to the smoothed normal tail. The
smoothing cost follows from the bounded density.
Take a partition by mesh times with step at most h and at most 2T /h + 2 intervals for
large n. Apply (12) from each left endpoint to every time through the next endpoint. For
x < b(v) + ρ the cap gives F − G ≤ CT ρ2 by tangency. Else use (11) and the previous
supremum error. Thus the uniform upper error is at most
√
O(γ) + CT ρ2 + T Φ(−ρ/ h) + oP (1).
For any fixed η > 0, G(v, b(v) + η/2) is strictly below 1/v by a uniform positive amount.
Choose ρ, then h, then γ small. If every outsider exceeded b(v) + η, the smoothed tail
there would be at least (1/v − k/n)Φ(η/(2γ)), a contradiction with high probability. □

8


Lluis Eriksson

Greedy recovery of planted cliques

8 Planted vertices above a line
Take a = 77/50 and d = 1/50. A planted vertex starts marked if Yi = Xi + a + dv > 0.
Keep its mark exactly while it survives and Yi stays positive at all successive mesh times.
Let J(v) be the marked set. We work up to and including the state just before the first
deletion of a marked vertex. If this never occurs we use the whole interval. Write
(

)

(

)

a + dt
dt − a
√
√
q(t) = Φ
− e−2da Φ
.
t
t

(13)

Lemma 5. Through this stopped interval, uniformly for 1 ≤ v ≤ T ,
|J(v)|/k ≥ q(v) − oP (1),

1 ∑
(1 − e−2dYi ) ≥ 1 − e−2da − oP (1).
k i∈J(v)

√
Here k ≍ n. In the second estimate, one may restrict the sum to any subcollection
chosen at a mesh time, using its value then as the lower bound at subsequent times, up to
oP (1). This holds jointly for polynomially many adapted choices.
Proof. For a future duration h > 0 the survival probability of Brownian motion started
at y > 0 with drift d and killed at zero is
√
√
U (h, y) = Φ((y + dh)/ h) − e−2dy Φ((dh − y)/ h).
Indeed reflection at zero subtracts the driftless heat kernel from −y from the kernel starting
at y. For an endpoint z > 0 multiply the difference by exp(d(z − y) − d2 h/2) and integrate.
This also gives U (∞, y) = 1 − e−2dy by taking the limit.
Use the displayed formulas as smooth extensions through y = 0. They vanish there and
are nonpositive just below zero. For finite h this follows also from the reflected density
difference. They satisfy Uh = Uyy /2 + dUy , with zero left side at infinity. Fix ϵ > 0. For
every mesh target t ≤ T use
g(v, x) = U (t + ϵ − v, x + a + dv),

1 ≤ v ≤ t,

or use U (∞, x + a + dv) throughout. Both solve the backward heat equation. On y ≥ −1
the required derivatives are uniformly bounded for fixed ϵ, T . A smooth cutoff below −1
suffices outside this region.

9


Lluis Eriksson

Greedy recovery of planted cliques

Apply Lemma 3 with indicators of the current marks. A vertex losing its mark by crossing
the line has updated test at most zero, since its jump is o(1). Replacing that test by
zero can only increase the sum. No marked vertex is deleted in the transitions under
consideration. Thus the normalized sums decrease by at most oP (1), also for subcollections
chosen from the past. This argument uses centered increments of the smooth extensions
before discarding nonpositive terms.
Initially the planted random scores are independent normalized sums of n − k signs,
with limiting law N (0, 1). The functions on y > 0, set to zero elsewhere, are bounded,
continuous and increasing. Uniform empirical convergence follows from the second moment
argument of section 7. The initial limits are the probabilities that a + Bs + ds stays
positive from time one through t + ϵ or forever, where B is standard Brownian motion.
Requiring positivity also up to time one gives the lower bounds q(t + ϵ) and 1 − e−2da . At
the target each mark contributes at most one. Uniform continuity of q and then ϵ ↓ 0
finish the proof.
□

9 Closing the comparison
Section 12 will prove the deterministic inequality
99
a + b(v)
1
q(v) ≥ d +
+
(v ≥ 1).
100
v
500
√
√
Assume ⌊99 n/100⌋ ≤ k ≤ M n. Through the stopped interval, r ≥ |J(v)| gives

(14)

√
v(r − 1)/ n ≥ a + dv + b(v) + v/500 − oP (1)
uniformly for fixed T . A marked vertex has Xi > −a − dv. Thus its score including the
plant exceeds the outside minimum by Proposition 4, with probability tending to one.
This excludes the first marked deletion, so the conclusions hold throughout the interval.
Keeping witnesses for every outsider. The sum of the infinite horizon weights in
Lemma 5 is at least 0.058k with high probability, since 1 − e−2da ≥ 2da − 2d2 a2 > 0.059.
Just before an outsider j leaves in a step ending by T , apply (3) with these weights, zero
off the marks. At least 0.029k − n1/3 /2 of the weight is on its nonneighbours. In this
√
transition their total falls by at most O(k/ n) by the Lipschitz bound and truncation at
zero. These labels now form an adapted subcollection. Lemma 5 keeps their weight above
0.028k through the last mesh time v ≤ T , simultaneously for all such j.

10


Lluis Eriksson

Greedy recovery of planted cliques

Apply (3) also at that last time to each remaining outsider, without using the auxiliary
observations to guide deletions. Since weights are at most one, the remaining plant has
size at least 0.058k, and every original outsider misses at least 0.028k of it. The process
has not stopped at a clique before this point. Indeed outsiders still remain and a complete
graph stays complete under further deletions.

10 The end of the process
The following argument does not need a dense residual graph.
Lemma 6. Fix i ∈ K and λ > 0. At stages with 1 ≤ f ≤ F , the probability that i is still
present and Si < −λ at some such stage is at most C0 F/λ2 , for an absolute constant C0 .
Proof. While i is present and f > 0, track Si /f . Freeze it upon deletion of i or on
reaching f = 1. This is a submartingale. Deleting another planted vertex has no effect. If
an outsider w is chosen, every other outsider u has at least its degree. Then
E[Hiw | F] ≤ E[Hiu | F].

(15)

Indeed in the uniform completion expose the pair wu, all edges among the other vertices,
and their counts of neighbours in {w, u}. Among vertices with one such neighbour, the
subset assigned to w is uniform with prescribed size at most half the total. All these pairs
are free. The earlier history adds no constraints. Averaging (15) gives E[Hiw | F] ≤ Si /f ,
proving the assertion since the new ratio is (Si − Hiw )/(f − 1) for f > 1.
For l ≤ f < 2l with l a power of two, stop also on reaching l. If initially f < l this range
is empty. The ratio has initial second moment at most 1/l. The martingale of its centered
∑
increments has terminal second moment at most j≥l 1/j 2 ≤ 2/l, because a transition
from f = j + 1 to j happens at most once. The predictable drift is nonnegative. By the
maximal inequality and the initial second moment bound, the probability of falling below
−λ/(2l) is O(l/λ2 ). Sum over l ≤ F .
□
Why this estimate is useful. The interval in Lemma 6 may start after a long, highly
selective history. The bound runs from the original graph and only charges a dyadic scale
in proportion to its size. No independence between that history and a remaining planted
row is needed. This also avoids a union bound over all possible sets of remaining vertices.

11


Lluis Eriksson

Greedy recovery of planted cliques

From witnesses to the terminal clique. With high probability every nonempty set of f
outsiders has average internal signed degree at most
q

4 f log(en/f ).

(16)

( )

For any one set this average is twice a sum of f2 independent signs divided by f . The
upper tail at t is at most exp(−t2 /4) for f > 1. The union bound costs at most (en/f )f
for each f , and the errors sum to o(1).
Start at the last mesh point m = ⌈n/T ⌉. Take F = ⌈n/T ⌉ and λ = k/100 in Lemma
6. Call a planted vertex exceptional if the event there occurs. With probability at least
1 − O(1/T ) − o(1) there are at most 0.005k exceptions by Markov’s inequality. For all
sufficiently large fixed T the bound (16) is at most k/100 for every f ≤ F , by monotonicity
of f log(en/f ).
As long as at most 0.005k planted vertices have been lost since the starting point, every
outsider still misses at least 0.023k remaining planted vertices. For f > 0 some outsider
then has signed degree at most
r − 2(0.023k) + k/100 < r − 1 − k/100.
Every remaining nonexceptional planted vertex has at least the score on the right.
Consequently only exceptions can be lost. Induction keeps the loss within budget until
no outsiders remain. The remaining plant is a clique and the missing neighbours prevent
earlier completion. This proves (1) with error of limit superior at most O(1/T ). Letting T
√
increase proves the result for bounded k/ n.
√
Large plants. If k/ n → ∞, start at the full graph. Each outsider misses at least
k/3 planted vertices with high probability simultaneously by the binomial tail bound.
√
Equation (16) is at most 4 n = o(k). With F = n the exceptional fraction is oP (1) by
Lemma 6, so the same induction applies. When k = n the conclusion is immediate. Every
sequence of ratios has a bounded subsequence or one tending to infinity. Applying this to
any proposed subsequence of failure probabilities bounded away from zero proves Theorem
1 once the two scalar comparisons below are established.

12


Lluis Eriksson

Greedy recovery of planted cliques

11 The initial normal comparison
We prove Q(y) ≥ Φ(x) for y ≥ 1, where x = y − D + E(y − 1)2 and Φ = 1 − Φ. Write
u = y − 1, m0 = 1 + 2Eu and c = φ(0). For y > 1 let
R0 (y) =

(y 2 − 1) exp((1 − y 2 + x2 )/2)
.
cm0
2

The derivative of the difference Q(y) − Φ(x) is cm0 e−x /2 (1 − R0 (y)). The ratio runs from
zero to infinity. Its logarithmic derivative multiplied by (y 2 − 1)m0 is the polynomial
3
247 2
207 3
3753 4
8829 5
729 6
2− u−
u +
u +
u +
u +
u.
2
100
5000
10000
125000
250000
Descartes’ rule gives at most two positive roots. Thus R0 = 1 has at most three solutions
by Rolle’s theorem.
Locating the only interior minimum. Set l = 2938/1000, h = 2942/1000. We have
R0 (l) > 1 > R0 (h). Thus all three crossings occur and the middle one lies between l and
h. On this bracket,
Φ(x(y)) ≤ Φ(x(l)) < 637/10000 < 639/10000 < Q(h) ≤ Q(y).
The difference is positive at y = 1 and tends to zero at infinity. This proves the comparison.
Rational details. The bounds 3141/1000 < π < 22/7 give L = 3988/10000 < c < U =
399/1000. Define
Tj (t) =

j
∑
(−t)i
i=0

i!

,

Ij (x) =

j
∑
(−1)i x2i+1
i
i=0 2 i!(2i + 1)

.

2

For positive arguments odd orders bound e−t and 0x e−z /2 dz from below, even orders
from above, by Taylor’s remainder. With t = (y 2 − 1 − x2 )/2 use
∫

(l2 − 1)T21 (t(l)) − U m0 (l) > 17/100000,
Lm0 (h) − (h2 − 1)T22 (t(h)) > 6/100000.
The other two checks are 1/2 − LI9 (x(l)) < 637/10000 and hT21 ((h2 − 1)/2) > 639/10000.

13


Lluis Eriksson

Greedy recovery of planted cliques

12 A uniform margin for survival
√
Put z = 1/ v, w = (1 − z)/(1 + z), R = 1 − 2ad + 2a2 d2 and c∗ = 99/100. We seek
positivity of
c∗ q(v) − d − z + (D − a)z 2 − 6Ez 2 log(1/z) − 1/500.
(17)
On 0 ≤ u ≤ d/z the derivative of Φ(az + u) − e−2da Φ(u − az) is nonnegative, since
φ(az + u)/φ(u − az) = e−2azu . Taking the value at zero and using e−2da ≤ R gives
q(v) ≥ (1 − R)/2 + (1 + R)LI5 (az) =: J(z).
Here I5 (az) ≥ 0 by pairing successive terms, as az ≤ 77/50. The series for the inverse
hyperbolic tangent gives
(

)

w3
.
log(1/z) ≤ 2 w +
3(1 − w2 )
Consequently (17) times 1 + z is bounded below by
[

]

P (z) = (1 + z) c∗ J(z) − d − z + (D − a)z 2 − 1/500
[

]

− E 12z 2 (1 − z) + z(1 − z)3 .
j
For
each half [s, s + 1/2] expand P
(s
+
t/2)
= 12
j=0 pj t . The coefficients in the basis
( )
(
)
(
)
∑
12 i
by the binomial theorem. Here are all the
t (1 − t)12−i are Bi = j≤i pj ji / 12
i
j
6
integers ⌊10 Bi ⌋.

∑

s\i

0

1

2

3

4

5

6

0
1/2

7552
4070

11605
3218

14067
2980

15250
3622

15424
5450

14813
8820

13613
14143

7

8

9

10

11

12

11997
21893

10135
32602

8199
46863

6386
65312

4921
88619

4070
117443

0
1/2

The basis elements are nonnegative and sum to one on the unit interval. Both rows of
coefficients are strictly positive. This proves (14) and completes the last numerical step of
the theorem.
□

14


Lluis Eriksson

Greedy recovery of planted cliques

13 Discussion
The argument uses only an upper bound on the outside minimum. To see what this saves,
consider the two distinct roles played by deletion. For the outsiders the exact location
of a removed particle can be discarded in (12). The mass cap still holds after every step.
For the plant, removal anywhere above the line would destroy the lower estimate. The
positive gap in (14) prevents the first such removal. This is why the estimate can survive
a bias in the distribution of low degrees.
√
Two further questions concern the same algorithm. How small can the constant k/ n be
while the deletion rule still retains a positive fraction of K? Does |C|/k have a deterministic
limit at the scale covered here? The comparison function and the line have deliberately
different shapes and no equality argument is available. The constant 99/100 is a sufficient
one.
Verification. All numerical inequalities used above reduce to the finite rational expressions
on pages 13 and 14. The accompanying code evaluates them with integers and fractions.
A Lean development checks the cleared heat inequality, the sign of the cleared polynomial
at every rational point of the interval and discrete parts of the final argument. The
probabilistic estimates, calculus and identification of the polynomial with the analytic
bound are proved in the text.

References
[1]

U. Feige. Greedy algorithms for Planted Clique. Problem 1.5, Algorithmic Challenges.
American Institute of Mathematics, Phase transitions in randomized computational problems,
June 2017.

[2]

U. Feige and D. Ron. Finding hidden cliques in linear time. Discrete Mathematics and
Theoretical Computer Science Proceedings AM, 189 to 204, 2010.

[3]

Y. Dekel, O. Gurel Gurevich and Y. Peres. Finding hidden cliques in linear time with high
probability. arXiv 1010.2997, 2010.

[4]

Y. Deshpande and A. Montanari. Finding hidden cliques of size
time. arXiv 1304.7047, 2013.

[5]

D. Kunisky and S. Mao. Improved polynomial time algorithms for detecting and recovering
√
planted Θ( n) cliques. arXiv 2609.24780, 2026, section 1.

p

N/e in nearly linear

15

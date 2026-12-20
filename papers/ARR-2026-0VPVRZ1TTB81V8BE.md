# Extremal signed interval scans and inference on treatment gains without block labels

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0VPVRZ1TTB81V8BE/](https://airr.science/papers/ARR-2026-0VPVRZ1TTB81V8BE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0VPVRZ1TTB81V8BE/ARR-2026-0VPVRZ1TTB81V8BE-v1.pdf](https://airr.science/papers/ARR-2026-0VPVRZ1TTB81V8BE/ARR-2026-0VPVRZ1TTB81V8BE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0VPVRZ1TTB81V8BE` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Marcos Asdrúbal Lema Detta
- **Subjects:** Statistics theory, Formalized mathematics
- **Keywords:** randomization inference, individual treatment effects, signed interval scans, blocked experiments, increasing convex order, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.72/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260vpvrz1ttb81v8be.v1](https://n2t.net/ark:/77985/a1arr20260vpvrz1ttb81v8be.v1)

## How to Cite

> Marcos Asdrúbal Lema Detta (2026). Extremal signed interval scans and inference on treatment gains without block labels. AIRR.SCIENCE, ARR-2026-0VPVRZ1TTB81V8BE (v1). https://airr.science/papers/ARR-2026-0VPVRZ1TTB81V8BE/

```bibtex
@article{arr_2026_0vpvrz1ttb81v8be,
  author  = {Marcos Asdrúbal Lema Detta},
  title   = {{Extremal signed interval scans and inference on treatment gains without block labels}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0VPVRZ1TTB81V8BE (v1)},
  url     = {https://airr.science/papers/ARR-2026-0VPVRZ1TTB81V8BE/},
}
```

## Abstract

A trial may report arm-level counts at several cutpoints while suppressing block membership and leaving some outcomes unresolved. We give a finite-sample lower confidence band for the number of units whose individual effect exceeds each threshold. The cohort and its potential outcomes are fixed. In independent uniformly balanced blocks, the proof reduces the maximum imbalance in a potential-outcome list to a scan of intervals carrying independent fair signs. Placing paired ranks at j, n+j maximizes the expected positive part of the scan maximum minus any threshold. We prove this comparison for every size. It also gives a sharp limiting mean of pi^2/(4 sqrt(2 pi)) for the normalized one-sided error of paired empirical distribution differences. For tail probabilities, the same rank order is extremal at high levels. A finite test proves extremality at the critical heights for errors 0.025 and 0.05, for each 1 <= n <= 200, by exact integer computation. For n=200 the worst single-list probability of reaching 34 is approximately 0.0214493. A Lean 4 formalization proves the integrated-tail comparison and, by a separate argument, the optimal one-list margin of 33 at error 0.025 and a simultaneous 95% guarantee for effect counts. We treat unequal allocations, restricted orientations and a small experiment in which ignoring the pairing inflates the error.

## Full Text

Extremal signed interval scans and inference
on treatment gains without block labels
Marcos Asdrúbal Lema Detta
15 December 2026

Abstract
A trial may report arm-level counts at several cutpoints while suppressing block
membership and leaving some outcomes unresolved. We give a finite-sample lower
confidence band for the number of units whose individual effect exceeds each threshold.
The cohort and its potential outcomes are fixed. In independent uniformly balanced blocks,
the proof reduces the maximum imbalance in a potential-outcome list to a scan of intervals
carrying independent fair signs. Placing paired ranks at j, n + j maximizes the expected
positive part of the scan maximum minus any threshold.
√ We prove this comparison for
every size. It also gives a sharp limiting mean of π 2 /(4 2π) for the normalized one-sided
error of paired empirical distribution differences. For tail probabilities, the same rank
order is extremal at high levels. A finite test proves extremality at the critical heights for
errors 0.025 and 0.05, for each 1 ≤ n ≤ 200, by exact integer computation. For n = 200
the worst single-list probability of reaching 34 is approximately 0.0214493. A Lean 4
formalization proves the integrated-tail comparison and, by a separate argument, the
optimal one-list margin of 33 at error 0.025 and a simultaneous 95% guarantee for effect
counts. We treat unequal allocations, restricted orientations and a small experiment in
which ignoring the pairing inflates the error.

Keywords. Randomization inference, matched pairs, stratified experiments, distributions of
individual effects, missing outcomes, random walks.

1

Introduction

How many members of a randomized cohort would gain more than three months of event-free
time under treatment? A positive mean effect gives little information about the answer. Even
exact knowledge of the two potential-outcome distributions usually leaves their association
undetermined. Published tables introduce a second difficulty. The protocol may identify a
balanced block randomization while the tables retain only pooled counts, sometimes with
incomplete follow-up.
This paper provides an analysis for that information set. A lower bound on a crossing
count follows from two cumulative count imbalances in the randomization. Each imbalance
depends on one fixed potential-outcome list. The main problem is to calibrate its maximum
when the assignment mechanism is known only to belong to the balanced block class. Even
the case of pairs requires care. In Section 5.4 we construct a sharp-null example in which a
pooled complete-randomization calibration exceeds the nominal error probability.
Relation to previous work. Marginal bounds for the distribution of treatment effects
are classical [9, 24]. Huang et al. [14] study confidence intervals for the fraction who benefit
with ordinal outcomes. Randomization inference for quantiles of individual effects has
1


been developed for complete and stratified experiments [4, 19, 6, 15]. The stratified rank
procedures in those works use the stratum structure to compute statistics. Li et al. [17] study
attrition under exchangeable assignment. Wilson [22] studies the average effect in paired
experiments with a binary response. Barker et al. [2] use a hierarchical Bayesian model to
recover paired tables from fixed margins. Loss of pairing information has also motivated
two-sample inference with unordered samples [21]. Paired distributional tests include a
weighted Kolmogorov–Smirnov approach [23] and an asymptotically calibrated bootstrap
under independent sampling of pairs [20]. Kloumann et al. [16] accumulate differences in the
order of a common covariate. Our order is induced by the potential outcomes themselves.
The closest point of departure is Du and Li [8]. They relate a Kolmogorov–Smirnov
randomization test under complete randomization to simultaneous inference on individual
effect quantiles and marginal bounds. Their discussion identifies extensions to stratification,
matching and attrition. We use the same underlying observation that differences of marginal
distribution functions bound an individual-effect tail. Our question is how to control randomization error uniformly over unreported block configurations. We use confirmed counts,
without reconstructing the unobserved pairing. The resulting guarantee can be conservative
when richer data are available.
Contributions. The interval representation separates the question about unreported blocks
from a combinatorial extremum. We order both endpoints by an exchange argument. We
then compare every possible sequence of openings and closings with the sequence in which
all intervals open first. One consequence is an increasing convex order at every sample
size. It gives an asymptotically sharp mean bound for arbitrary independent pairs, allowing
dependence within each pair. In the maximizing example a related two-sided walk statistic has
the distribution used in the classical Hodges–Ajne test [13, 1, 3], as detailed in Appendix E.
A further comparison proves sharp upper-tail results and gives a finite test at other levels.
We give exact one-list calibrations for two error levels through 200 pairs. Independently, a
bound obtained by counting incompatible subwords yields a short numerical certificate for
the 200-pair cutoff which is checked in Lean. We also consider unequal allocations, dependent
orientations and the information lost through incomplete observation. Optimality for a single
list and optimality of the simultaneous two-list procedure are distinct questions.

2

What can be inferred from aggregate counts?

Fix 2n labelled units and real potential outcomes Yi (0), Yi (1) on a common scale, with larger
values preferred. In each block of even size, a uniform half receives treatment. The block
draws are independent. Matched pairs and one completely randomized balanced block are
special cases. We require consistency and fixed potential outcomes for the exposure contrast
of interest. For a paired-site experiment the two exposures at a site may refer to both
allocations of its pair, allowing arbitrary within-pair interaction. Then the contrast concerns
swapping the allocations of the two sites. Outcomes must be invariant to assignments outside
that pair.
Write C, T for the control and treatment arms. For a = 0, 1, put
Ca (u) =

X

1{Yi (a) ≤ u},

Ta (u) =

i∈C

X

1{Yi (a) ≤ u},

Ga = Ca − Ta .

i∈T

The available tables give confirmed counts satisfying
L(x) ≤ C0 (x),

Q(y) ≤ n − T1 (y).

2

(1)


The second column uses a strict exceedance. The inequalities must hold for every possible
assignment and report. This allows partial follow-up, including observation patterns driven
by outcomes. A fitted survival probability times the arm size does not in general certify a
count. An endpoint such as event-free time must be well defined for every unit under either
exposure, including in the presence of competing events.
For a real gain threshold d, define


Hd = max {0} ∪ {L(x) + Q(y) − n : (x, y) available, y − x ≥ d} ,

(2)

Bd = #{i : Yi (1) − Yi (0) > d}.

(3)

Here Bd counts the entire cohort, including controls who would have benefited. A tied gain of
exactly d is excluded. On an ordinal scale, B0 is invariant under strictly increasing recodings.
A nonzero threshold requires a specified scale.
P
Let Sj = jℓ=1 εℓ for independent fair signs, S0 = 0, and define the maximum increase
Rn = max (Sj − Si ).
0≤i≤j≤n

Call an integer b ≥ 0 valid for one list at level γ if, for every fixed list of outcomes and
every permitted design with n units per arm, its control-minus-treatment cumulative count
G satisfies P{supu G(u) > b} ≤ γ. All probabilities in the paper refer to the specified
randomization, or to explicitly introduced auxiliary draws.
Theorem 1 (Simultaneous lower band). For 0 < α < 1, choose b valid for one list at level
α/2. With probability at least 1 − α, simultaneously for every available pair of cuts,
#{i : Yi (0) ≤ x, Yi (1) > y} ≥ 2[L(x) + Q(y) − n − b]+ .

(4)

In particular, with [z]+ = max(0, z),
P{Bd ≥ 2[Hd − b]+ for all real d} ≥ 1 − α.

(5)

One sufficient choice is the smallest nonnegative b for which P(Rn ≥ b + 1) ≤ α/2. For
n = 200 and α = 0.05, the smallest integer valid for one list at this level is 33.
Proof. Set D = C0 (x) − T1 (y). Let JT , JC count the crossings in (4) among treated and
control units, respectively. Then
D − G0 (x) = T0 (x) − T1 (y) ≤ JT ,

D − G1 (y) = C0 (x) − C1 (y) ≤ JC .

Each positive indicator difference is a crossing. With probability at least 1 − α, both Ga
are everywhere at most b, by a union bound. They use the same assignment. Adding the
two inequalities and using L(x) + Q(y) − n ≤ D yields (4). If y − x ≥ d, each crossing has
gain strictly greater than d. Maximization gives (5). The two calibration claims follow from
Theorems 3 and 16 below.
The same event protects all valid cutpoints reported at any time for the fixed outcome
and cohort. It allows reporting a promising threshold after seeing the tables. Changing the
endpoint, the cohort or the design calibration after seeing the results is a different selection
problem.

3


Different margins for the two lists. Choose nonnegative integer margins b0 , b1 in
advance, with respective one-list error bounds α0 , α1 satisfying α0 + α1 ≤ α. The same proof,
subtracting b0 in the treated arm and b1 in the control arm, gives
P{Bd ≥ [2Hd − b0 − b1 ]+ for all real d} ≥ 1 − α.

(6)

This elementary refinement matters when the error probabilities change discretely with the
margin.
Example 2 (Illustrative counts). Suppose 140 of 200 controls have a confirmed event by
month 12 and 130 of 200 treated units have confirmed event-free times beyond month 15.
Then H3 ≥ 70. With b = 33, the simultaneous lower bound is at least 74 of all 400 units
for a gain of more than three months. The basic walk margin 34 would give 72. Using
(b0 , b1 ) = (32, 33) in (6) gives 75 at the same nominal level, as justified in Section 5.3 and
Appendix B. These counts are synthetic. The calculation does not identify which units
benefit.

3

A comparison for intervals carrying random signs

For intervals Ij = [aj , bj ) in a linearly ordered set, let X(u) = nj=1 εj 1{u ∈ Ij }. Empty
intervals are permitted. Only the order and ties of finitely many endpoints matter.
P

Theorem 3 (One-sided interval comparison). For all choices of the intervals and all integers
h > 0,
P{sup X(u) ≥ h} ≤ P(Rn ≥ h).
(7)
u

The same bound holds for supu G(u) in any balanced block design.
Proof. Order the intervals by their left endpoints. Suppose two consecutive right endpoints
are inverted, so the two intervals are [a, d), [b, c) with a ≤ b ≤ c ≤ d. Replace them by
[a, c), [b, d), retaining their left endpoints. Fix every other sign. If the two signs agree the
sum is unchanged. For opposite signs, the pair’s contribution is
original, signs (s, −s)
exchanged, signs (s, −s)

[a, b) [b, c) [c, d)
s
0
s
s
0
−s

and is zero off these regions. If a hit occurs outside the two flanks, or on either flank even
with a negative sign, both choices hit before and after the exchange. Otherwise each flank
either cannot yield a hit or yields one exactly when its contribution is positive. With zero,
one, or two such flanks the number of successful orientations changes, respectively, from 0, 1, 1
to 0, 1, 2. Thus each exchange weakly increases the one-sided probability, including with ties.
Each adjacent exchange removes an inversion. When both endpoints are ordered, the
active signs at any cut form a contiguous subword in opening order. Its sum is at most Rn
on each realization. This proves (7).
For the design reduction, independently permute the units of each block uniformly, pair
successive units, then independently orient each pair by a fair coin. By permutation symmetry
every half of a block has the same chance to receive treatment. Conditional on the unordered
pairs, the cumulative imbalance in a fixed list has exactly the displayed interval form, one
interval from the smaller to the larger value in each pair. If the two outcomes tie, its
contribution is identically zero. Averaging finishes the proof.

4


Counting the walk. For a sign word s, use pre(s), suf(s), rise(s) for its largest prefix,
suffix and contiguous sum, respectively, allowing the empty word. Then rise(s) = Rn . Let
Lj (d) denote the number of length-j words with rise < h and suf = d, for 0 ≤ d < h. Here
and below the two-index notation Lj (d) is a walk count, distinct from the reported count
L(x). Start with L0 (0) = 1 and other entries zero. From state d, add the current count to
states max(0, d − 1) and d + 1, dropping the latter if it equals h. This follows by appending
one sign. The number of words with a hit is
Un (h) = 2n −

h−1
X

Ln (d).

(8)

d=0

The recursion uses O(nh) integer additions and O(h) live counts. Reflected random walks
have a substantial literature, including work on more general barriers [11].

4

A candidate for the worst assignment of ranks

Let An (h) be the largest possible number of sign words on which an n-interval scan hits the
positive integer h or higher. There are only finitely many endpoint orders including ties. By
conditioning on the random pairing in Theorem 3, An (h)/2n also bounds the single-list risk
in balanced blocks. Every strict endpoint order can be realized by a paired rank list, with
one pair per interval.

j
Write Pj (x) = (j+x)/2
for the number of unrestricted walks from 0 to x in j steps, using
zero for an inadmissible index. Let Wj (b; x, y) count such nearest-neighbor walks from x to
y in the closed strip [0, b]. Take it as zero for invalid lengths or endpoints. Propagate unit
mass at x by adding the two counts from neighboring sites and killing steps out of the strip.
Finally, let Ej (g) count walks from 0 to g > 0 whose interior vertices are strictly between the
endpoints. These are strict bidirectional ballot walks [10]. Here E0 (g) = 0, E1 (g) = 1{g = 1}
and
Ej (g) = Wj−2 (g − 2; 0, g − 2),
j ≥ 2.

4.1

Opening every interval before the first closing

Place pair j at ranks j, n + j for j = 1, . . . , n, using increasing opening and closing orders. We
call this the all-open order. Give both potential outcomes of each unit its own rank. The scan
sees every prefix followed by every suffix. Its maximum is M = max{maxj Sj , Sn − minj Sj }.
Figure 1 shows why this maximum can fall short of the largest sum over all contiguous
subwords. Given Sn = z, a miss at height h requires z − h < Sj < h for all j. Consequently
the hit count is
X

In (h) = 2n −

Wn (2h − 2 − z; h − 1 − z, h − 1).

(9)

−n≤z≤min(n,h−1)
z≡n mod 2

In general In (h) ≤ An (h) ≤ Un (h). The first inequality can be strict. For n = 3, h = 1,
disjoint intervals detect every positive sign. The all-open order misses the word (−1, +1, −1).
Theorem 4 (Extremal ranks at high levels). The equality An (h) = In (h) holds whenever
√
2h > n. It also holds if n ≥ 16, h ≥ 3 n and
(h − 2)2 ≥ (n − 1)(5 log n + 7),
where the logarithm is natural.
The first assertion has a short counting proof. We prove the second in Appendix C. A
separate criterion below covers much smaller heights relevant for inference.
5


A

Signed intervals
I1

−1

I2

+1

I3

+1

I4

+1

Filled left endpoint, open right endpoint

t

td
t

t
t

I5 −1
B Sum of active signs
3
2
1
0
−1

td

cs
s

s
sc

1

2

s
sc
3

td
td

t

s
sc

cs
s

s
sc

cs
s

4

5

6

7

td
R5 = 3

cs
s
8

M5 = 2

cs
s

s
sc

9

10

Rank cut u

Figure 1: An all-open scan of five intervals. At any cut u, the height in panel B is the sum of
the active signs in panel A. The three middle positive signs sum to 3, but no cut isolates
them from both negative signs. The scan peaks at 2 on [4, 5) and [6, 7).

4.2

Ordered routes and local changes

Use the endpoint exchanges of Theorem 3. Break ties by processing the tied openings in order
before the tied closings in order. This preserves all original positions and may add new ones.
Include the empty states before and after the scan. Use (i, k) for the active word obtained by
discarding i signs from the left and k from the right. Closing an interval increases i by one.
Opening an interval decreases k by one. The resulting route goes from (0, n) to (n, 0), with
i + k ≤ n.
Let ti be the smallest k visited in row i and set t−1 = n. The row visits every k from ti−1
down to ti , with 0 ≤ ti ≤ ti−1 and ti−1 ≤ n − i for 1 ≤ i ≤ n. Thus the route corresponds
bijectively to the coordinate down-set
D = {(i, k) : 0 ≤ k < ti } ⊆ {(i, k) : i, k ≥ 0, i + k ≤ n − 2}.
A down-set contains every nonnegative point coordinatewise below any of its points. In this
description D is empty for the all-open order. We can reach any desired route by adding the
cells of its down-set in any order respecting coordinatewise precedence. Adding (i, k) replaces
just one vertex in a two-step segment,
(i, k + 1) −→ (i, k) or (i + 1, k + 1) −→ (i + 1, k).
| {z }
old

|

{z

new

}

Indeed the row minimum ti = k increases to k + 1.
Write the sign word as U a V b W , with respective lengths i, 1, r, 1, k and r = n − i − k − 2.
The old vertex sees aV b, the new vertex sees V , and the neighbors see aV, V b. Let ∆ be the
change in the number of words with a hit anywhere on the route. Only words missing at every
common vertex contribute to ∆. In particular, the two neighbors must miss. Consequently
a newly successful word has a = b = −1 and sum(V ) = h. A word losing its only hit has
a = b = +1 and sum(V ) = h − 2. Call these a gain and a loss, respectively. If r < h or r − h
is odd, ∆ ≤ 0.
Proof of Theorem 4 when 2h > n. For a gain write r = h + 2s. There are h + s positive signs
and s negative signs in V . Change both flanking signs to +1 and the j-th positive sign in V
6


to −1, choosing
s + k + 2 ≤ j ≤ h − i − 1.
At common vertices before the change of order, the score can increase only while a is active
and the changed sign of V has yet to open. The new score there is at most i + 1 + (j − 1) < h.
At later vertices the score can increase only after that sign has closed while b remains active.
There it is at most h + s − j + 1 + k < h. This gives a loss. The number of choices is
2h + s − n ≥ s + 1. Each resulting loss has at most s + 1 preimages, according to which
negative sign in V is restored. Counting these choices proves ∆ ≤ 0. Iterating from the
empty down-set proves the claim.

4.3

An exact bound for integrated tails

Even when pointwise extremality fails, a closely related comparison holds at every level.
Write X ∗ = max(0, supu X(u)) and denote the all-open maximum by Mn .
Theorem 5 (Integrated tails). Let wh ≥ 0, h = 1, . . . , n, with wh ≤ wh+2 whenever h+2 ≤ n.
For any collection of n intervals,
n
X

wh P(X ∗ ≥ h) ≤ 2−n

h=1

n
X

wh In (h).

h=1

In particular, for every real z ≥ 0,
E[X ∗ − z]+ ≤ E[Mn − z]+ .

(10)

The same maximizer works simultaneously for every such set of weights. The assertions also
hold for the supremum of a single list in balanced blocks, with equality possible in the subclass
of paired designs.
Proof. Sort the endpoints and add the tied positions as before. Let gh , lh be the gain and loss
counts at height h in one local change. For each gain, leave U, V, W unchanged and change
both flanking signs from −1 to +1. The old vertex now has value h + 2. Every common
vertex contains at most one flank, so its value has increased by at most two and is strictly
below h + 2. The new vertex still has value h. This is an injection into the losses at h + 2.
Thus gh ≤ lh+2 , taking counts beyond n as zero. Consequently
n
X
h=1

wh (gh − lh ) ≤

n
X

wh−2 lh −

h=3

n
X

wh lh ≤ 0.

h=1

Sum over the local changes and take wh = [h − z]+ − [h − 1 − z]+ for (10). Conditioning on
the pairing gives the last assertion.
The choice of weights in (10) is the stop-loss comparison, equivalent here to increasing
convex order by linear interpolation on the integers. The theorem also controls sums over
just the odd or just the even tail levels above a cutoff. Such weights need not be increments
of a convex function.

5

A finite test for extremality

We next bound the change ∆ at each cell by a number depending only on the cell, n, h and a
prescribed order of adding cells. The bound may be positive at some cells. Their predecessors
can make the sum over every possible down-set nonpositive.
7


5.1

The cost of a local change

Assume h ≥ 3, r ≥ h and r ≡ h mod 2. Use the notation of Section 4.2. Fix the exterior
words U, W , and put p = pre(W ), q = suf(U ), d = p + q and H = h − d. Define
Ct (d) =

t
X

Pa (d)Pt−a (0),

Tt =

a=0

t
X

Wa (h − 3; 0, 0)Wt−a (h − 3; 0, 0).

a=0

For H ≥ 3, set
n

Πr (d) = min Pr (h), 2Pr (h + 2(H − 2))
+

r
X

o

Ct (d)[Er−t (H) − Er−t (H − 2)]+ .

(11)

t=0

For H < 3 set Πr (d) = Pr (h). Define a saving
Zr =

r
X

Tt [Er−t (h − 2) − Er−t (h)]+ .

(12)

t=0

Lemma 6 (Fixed exteriors). The contribution to ∆ at these exteriors is at most Πr (d). If
p = q = 0 and rise(U ), rise(W ) < h, it is at most Πr (0) − Zr .
Proof. A gain requires an endpoint h for the middle walk, giving the cap Pr (h). We need
only consider H ≥ 3. A common hit confined to U or W rules out both types of change.
Such a hit is impossible when the saving is claimed. Otherwise assume there is none.
Write g = sum(V ) and let sj be the partial sums of V . The relevant alternatives for (g, a, b)
are (h, −1, −1) and (h − 2, 1, 1). A common vertex containing the left flank has sum u + a + sj
for a suffix sum u of U . A common vertex containing the right flank has sum g − sj + b + w
for a prefix sum w of W . The two neighbors are included. Thus the remaining condition for
either type of change is exactly
Rj ≤ sj ≤ g − Dj

(0 ≤ j ≤ r),

(13)

where Rj is the largest such w seen with index j, and Dj is the largest such u. Use −∞ for
an absent constraint. Crucially Rj ≤ p and Dj ≤ q are the same in both alternatives.
For a walk satisfying (13), mark its last visit to p and its first visit to g − q. Both exist,
since g − q > p. Retain walks on which the marks are in that order, the initial segment
through the first mark stays strictly below h − 2 − q, and the terminal segment read in reverse
increments through the second mark stays strictly below h − 2 − p. Reverse increments here
mean the values g − sr−j , starting at zero. If the two outer lengths are a′ , b′ , the middle is
strictly inside (p, g − q) between its endpoints. The number of retained walks is exactly
X

Aa′ Bb′ Er−a′ −b′ (g − d).

(14)

a′ +b′ ≤r

Indeed, the initial piece goes from 0 to p and need only satisfy its stated strict upper restriction
and the lower constraints Rj . The reversed terminal piece goes from 0 to q and obeys the
analogous restriction and the lower constraints Dr−j . The other inequalities are automatic,
including in the middle. Concatenation recovers the marked times uniquely, since the initial
piece cannot reach g − q and the terminal piece cannot return to p. Thus the two counts
Aa′ , Bb′ in (14) are independent of g.
For g = h, an omitted walk visits h − 2 − q and later p, or in reversed increments visits
h − 2 − p and later q. Reversed order of the marks already implies the first event. For a walk
8


visiting a high level x and then a low level y, reflect the tail at its first hit of x, then at the
first subsequent hit of 2x − y in the reflected path. Both times can be recovered from the
image. Its endpoint has increased by 2(x − y). In both events x − y = H − 2. This proves
the first term after the cap in (11). We can ignore omitted losses in an upper bound.
In the difference of the retained counts, bound the coefficients of positive differences by
Pa′ (p)Pb′ (q). Their sum for a′ + b′ = t equals Ct (p + q). To see this, the generating function
P
Gp (z) = j≥0 Pj (p)z j satisfies Gp = F p G0 for p ≥ 0, where F counts first passages from 0
to 1. Decompose at successive first hits of 1, . . . , p. Thus Gp Gq = Gp+q G0 .
When p = q = 0 and both exterior rises are below h, any walks from 0 to 0 in [0, h − 3]
on the two outer pieces of (14) are admissible. Keeping these coefficients on the negative
differences saves at least (12). This saving is also bounded by the number of losses, so it can
be subtracted from the cap as well.

5.2

Summing the changes

Add the cells of the desired down-set in increasing lexicographic order of (min(i, k), i + k, i).
This respects coordinatewise precedence. For i ≤ k, just before adding (i, k), row i + 1 has
minimum at most i + 1. Indeed no added cell in that row has second coordinate greater than
i. From the common vertex (i + 1, k) the scan will therefore open at least ℓ = max(0, k − i − 1)
signs of W before the next closing. For a gain or a loss the value at that vertex is h − 1.
Every one of the first ℓ prefix sums of W must be nonpositive. For i > k, reverse the route
and sign word, interchanging the coordinates. The same argument applies since all cells
previously added still have minimum coordinate at most min(i, k).
Let Mi (q) = Pi (q) + Pi (q + 1), the number of length-i words with suffix maximum q ≥ 0,
by reversal and reflection. Let Fk,ℓ (p) count length-k words with prefix maximum p and the
stated nonpositive restriction. Conditioning on the endpoint −e after the first ℓ signs gives
Fk,ℓ (p) =

ℓ
X

X

{Pℓ (e) − Pℓ (e + 2)}

e=0

Mk−ℓ (u).

0≤u≤k−ℓ
max(0,u−e)=p

For i ≤ k assign cell (i, k) the signed weight
wik =

i X
k
X

Mi (q)Fk,ℓ (p)Πr (p + q) − Li (0)Lk (0)Zr .

(15)

q=0 p=0

Take wki = wik , and use zero instead whenever r < h or r − h is odd. The exterior words
allowing the saving satisfy the prefix restriction automatically. The number of qualifying
right words is Lk (0) by reversal.
Theorem 7 (Finite extremality test). For h ≥ 3, let D∗ range over down-sets in the triangle
i + k ≤ n − h − 2, including the empty set. Then
In (h) ≤ An (h) ≤ In (h) + max
D∗

X

wik .

(16)

(i,k)∈D∗

In particular the all-open order is extremal if the maximum is zero.
Proof. At each step Lemma 6 and the prefix restriction give ∆ ≤ wik . Sum along the
prescribed order. Intersecting the full down-set with the support triangle leaves a down-set
there.

9


For a nonempty triangle let m = n − h − 1, and let fi (v) be the best sum through row i
P
when precisely v cells of that row are included, 0 ≤ v ≤ m − i. Then f0 (v) = k<v w0k and
fi (v) =

X
k<v

wik +

max

v≤u≤m−i+1

fi−1 (u).

Take the maximum in the last row. Suffix maxima give O(m2 ) arithmetic operations once
the weights are known. A simpler sufficient test checks that each initial column sum in the
triangle i ≤ k is nonpositive, with diagonal terms weighted by one half. Transposing gives
the other half. Every down-set cuts a prefix in each such column.

5.3

Integer results at two error levels

For 0 < γ < 1, put
bn (γ) = min{b ∈ {0, . . . , n} : In (b + 1) ≤ γ2n }.
Theorem 8 (Finite calculation). For every 1 ≤ n ≤ 200 and each γ ∈ {1/40, 1/20}, the
all-open order is extremal at h = bn (γ) + 1. Thus the least integer margin valid for one
list at level γ equals bn (γ). For n = 200 the equality An (h) = In (h) holds at each integer
30 ≤ h ≤ 35.
Proof by integer computation. For each of the 400 cases, use (9) to locate the first integer
margin satisfying the indicated inequality. The lower example excludes all smaller margins.
For h > n the hit count is zero. In every remaining case compute Lj (0), W and E as
above, form (11), (12) and (15), and maximize by the row recursion. The maximum in (16)
is zero in every case, also at all six listed heights for n = 200. The simpler column test
suffices at all 200 critical heights for 1/40 and at 189 of the 200 for 1/20. The complete
integer inputs and outputs appear in sharp.csv and sharp05.csv. The files extremal.py
and crosscheck.py implement the calculation by different recursions. Both use integers
throughout the comparisons. This finite calculation is separate from the Lean verification in
Appendix B.
For instance, the exact worst counts for n = 200 include
A200 (33) = 41775748998829370396092012518392368056482206578028237239391,
A200 (34) = 34467620650043851928700011274365103721748487386505179550169.
The probabilities are approximately 0.02599711 and 0.02144925. The union bound at margin
33 therefore guarantees coverage at least 1 − 2I200 (34)/2200 > 0.95710 for the simultaneous
band. For (6) the pair (32, 33) has summed risk bound (I200 (33) + I200 (34))/2200 < 0.04745.
There is no contradiction with the one-list optimum, since the first list is allowed more than
0.025 error. The exact joint risk need not equal the sum of the two tail probabilities.
Among the first 200 sizes, bn (1/40) improves on the walk margin in 155 cases by one or
two integer units (Figure 2). Each unit saved raises the lower effect count by two whenever
the walk bound is already positive.

5.4

Why the design matters

Use the rank construction with n = 13, complete observations and zero individual effects.
At d = 0 the best contrast is the maximum of the prefix and suffix sums. If the experiment
instead drew a uniform 13 of 26 units, the cumulative count difference would be a uniform
10


Table 1: Exact single-list margins at two error levels. The walk margin uses (8) at 1/40.
The last three columns use h = bn (1/40) + 1, in percent. The two upper bounds come from
the route refinement in Appendix A.3 and from the walk. Only displayed percentages are
rounded.

A

Pairs

bn (1/20)

bn (1/40)

Walk b

Exact

Route

Walk

13
50
80
100
145
197
200

7
14
18
20
25
29
29

8
16
20
23
28
32
33

8
17
21
24
29
34
34

1.46484
2.09108
2.47428
2.15353
2.11436
2.47864
2.14493

1.46484
2.09715
2.49984
2.18589
2.16941
2.56315
2.21551

1.63574
2.63202
3.23156
2.85388
2.85558
3.39949
2.93940

Single-list tail, 200 pairs

t Exact worst case

B
Walk upper bound

2.94

t 2.60

1

124

2.41

t 2.14

2.0%

45

0

3.0%
2.5%

Walk margin minus exact margin at 2.5%

3.57

3.5%

Margin reduction, n = 1, . . . , 200

t 1.76

2

31

1.5%
32

33

34
Number of sample sizes

Integer margin b

Figure 2: Single-list calibration. In panel A, values are percentages. Circles give A200 (b +
1)/2200 and squares give U200 (b + 1)/2200 . The exact tail first falls below the dashed 2.5% line
at b = 33, one step before the walk bound. Panel B counts the sample sizes with reductions
of zero, one or two margin units.
26
simple walk bridge. Reflection at the first hit gives its probability of reaching 7 as 26
6 / 13 =
143/6460 < 1/40. The corresponding margin would be 6. Under the actual paired design,
the probability of a positive lower bound with this choice is I13 (7)/213 = 561/8192, about
6.85%, exceeding even the two-list error allowance of 5%. Using b = 8 gives 120/8192. This
counterexample concerns applying a valid design-specific calibration outside its scope.
For n = 200 the same zero-effect example gives I200 (29)/2200 ≃ 0.0536043. Thus a constant
integer margin for the common-margin rule (5) at 95% must be at least 29 and can be taken
to be 33. The methods here leave open where in that interval the smallest two-list margin
lies.


6


Accuracy relative to the information in two marginals

Suppose the full lists of both potential outcomes were known, but their unit-by-unit correspondence was lost. Write Na (x) = Ca (x) + Ta (x). The smallest possible Bd over all
correspondences between the lists is
K(d) = max{N0 (x) − N1 (x + d)}.
x

11

(17)


This finite version of a classical marginal bound [9, 8, 24] is recalled to specify the endpoint
convention. Any correspondence has at least that many crossings. Conversely, sort the two
lists as uj and vj , respectively. With k = K(d), for every j > k there are at least j − k values
in the second list at most uj + d. Pair uj with vj−k for j > k. Only the remaining k pairs
can have gain exceeding d. This argument is pointwise in d.
Proposition 9 (Uniform approximation). Suppose for all cuts there are reports satisfying
(1) with shortfalls at most e0 , e1 respectively, including the shifted cuts used in (17). If b is
valid for one list at α/2, and a valid at β/2, then with probability at least 1 − α − β, for all d,
0 ≤ K(d) − 2[Hd − b]+ ≤ 2(a + b + e0 + e1 ).
Proof. Swapping the arms preserves the design, hence the negative imbalances obey the
same bound. With the claimed probability, −a ≤ Gj ≤ b everywhere for both lists. Now
2D = N0 (x) − N1 (y) + G0 (x) + G1 (y). For y ≥ x + d the count difference is at most K(d).
At a maximizing cut with y = x + d it equals K(d), and a report can lose at most e0 + e1
there. These two inequalities give the result.
For complete tables and fixed error levels the normalized gap is OP (n−1/2 ) in absolute
value. Indeed Rn ≤ 2 maxj |Sj |. Reflection and the exponential moment bound (cosh λ)n ≤
exp(nλ2 /2) give P(Rn ≥ h) ≤ 4 exp(−h2 /(8n)). For a two-sided stochastic order statement
one can take both signs of each imbalance bounded by an arbitrary high-probability walk
√
cutoff, while the reported margin remains O( n). Positive fractions of unconfirmed outcomes
can leave a nonvanishing gap. The distance to the true Bd can be much larger, since K(d) is
a marginal identification bound.

7

Two extensions of the design

7.1

Blocks with unequal treatment fractions

Suppose block j assigns fixed counts cj , tj uniformly, independently across blocks. Denote
the arm totals by c, t > 0, let N = c + t, and set m = min(c, t). Either count in a particular
block may be zero. Suppose the design certifies
η = 12

X

|cj /c − tj /t| = 1 −

j

X

min(cj /c, tj /t) ≤ e.

j

This quantity is zero when every block has the same allocation ratio. If only the totals are
known, e = 1 may be necessary. Use L(x) ≤ C0 (x), Q(y) ≤ t − T1 (y), and let Ad be the
maximum of zero and L(x)/c + Q(y)/t − 1 over available y − x ≥ d. Define





m

1 X
r = min
z+
P(Mm ≥ h) .

α h=z+1
z∈{0,...,m} 

Theorem 10 (Unequal allocation). With probability at least 1 − α, simultaneously for all d,
Bd ≥ ⌈N [Ad − e − r/m]+ ⌉ .
Proof. Write Ga (u) = m(Ca (u)/c−Ta (u)/t), Va = supu Ga (u) and V = (tV0 +cV1 )/N . For any
eligible pair of cuts, D = C0 (x)/c − T1 (y)/t satisfies D ≤ V0 /m + JT /t and D ≤ V1 /m + JC /c,
with the crossing counts of Theorem 1. Multiplication by t and c, respectively, and addition
yield Bd ≥ N [Ad − V /m]+ .
12


Independently of the assignment Z, round mwj = m min(cj /c, tj /t) up or down at random
to an integer Kj with this mean, independently across blocks. It lies between zero and
min(cj , tj ). Retain a uniform Kj units in each arm of the block, independently given Z, (Kj )j .
e a , with supremum Vea . Conditional on
Denote the unnormalized retained count difference by G
Z, the mean contribution in block j is mwj times the difference of the two empirical fractions
P
there, taken as zero for wj = 0. The omitted control weights sum to m j (cj /c − wj ) = mη.
The omitted treatment contribution has nonpositive sign. Thus Va − mη ≤ E(Vea | Z).
Given the retained sets without their arm labels, symmetry gives a uniform half in each
retained block, independently across blocks. There are at most m retained pairs. Append
empty intervals if fewer than m pairs were retained. Theorem 5, conditional also on an
auxiliary pairing, bounds the expected excess of each Vea over z by that of Mm . Convexity,
first over the auxiliary sampling and then over the two margins, gives
E[V − mη − z]+ ≤

m
X
tE[Ve0 − z]+ + cE[Ve1 − z]+
≤ E[Mm − z]+ =
P(Mm ≥ h).
N
h=z+1

At a minimizing z, Markov’s inequality bounds P(V > mη + r) by α. If the final expectation
is zero, the positive part vanishes almost surely. The deterministic inequality, e ≥ η, and
integrality finish the proof.
For instance, take c = 100, t = 200, e = 0.05, L(12) = 70, Q(15) = 130, and α = 0.05.
The theorem certifies at least 19 of the 300 units for d = 3. The minimizing z is 20, with
r ≃ 23.87582. Using the walk Rm in place of Mm gives r ≃ 24.86641 and a lower count of 16.
These counts are illustrative. The design information used to choose a procedure must be
specified independently of the observed benefit.

7.2

Dependent pair orientations

In a paired experiment the randomization list might constrain the numbers assigned to a
particular side. A simple sensitivity analysis is available. Let Un∗ (h) be any uniform hit count
bound for a single list under independent fair orientations, such as Un (h) or Un (h) − Jn (h).
Corollary 11 (Restricted randomization). Suppose, conditionally on a design statistic D∗ ,
each of the 2n possible orientation vectors has probability at most 1/q for a positive q = q(D∗ ).
Choose b(q) in advance as a nonincreasing function of q satisfying 2Un∗ (b(q) + 1) ≤ αq. Then
(5) holds with b(q), and also with b(q) for any reported lower bound 0 < q ≤ q valid on each
realization.
Proof. For fixed D∗ , at most 2Un∗ (b(q) + 1) orientation vectors fail the two-list bound. Sum
their probabilities and then average over D∗ . A smaller reported q can only decrease the
reported lower band.
If all vectors with specified side totals in given strata are equally likely conditional on those
totals, q is the product of the corresponding binomial coefficients. This requires conditional
uniformity. The number of possible assignments on its own does not upper-bound the largest
assignment probability.

8

Illustrations and limitations

These retrospective illustrations examine the information content of published tables. They
were selected for their designs and available counts, with knowledge of the reported outcomes.
13


The calculations are conditional on the stated exposure definitions and randomization laws.
We have no independent verification of the allocation lists. The units in these examples are
anatomical sites. No clinical recommendation or claim about the number of people benefiting
follows.

8.1

Paired areas of skin and unknown side restrictions

Herst et al. [12] compared two skin areas within each participant receiving radiotherapy for
breast cancer. Figure 1 reports 80 randomized participants and 78 with complete data for
analysis. On ordering the reported skin reaction grades from least to most severe, the counts
in the Results section give
0

I IIA IIB III

Cream 0 22
Film
44 28

36
6

14
0

6
0

The abstract calls the second category grade I and the results text calls it IA for film.
Only its position below IIA is used in the maximizing contrast. Code lower severity as
better. The 56 cream areas of grade IIA or worse and 72 film areas better than IIA give
H0 = 56 + 72 − 80 = 48, the maximum over the ordered cuts. Both areas for each of the two
incomplete participants remain in the denominator without contributing to confirmed counts.
The contrast is between assigning film to a site and cream to its partner, and the reverse
assignment. The hypothetical response should include a fixed rule for incomplete courses
and assessment times. The article reports computer-generated randomization charts. This
description alone does not establish independent fair orientations. Table 2 shows what
three different assumptions would imply for the 160 sites. It uses the basic walk rule for a
transparent comparison under all three assumptions. All figures concern the ordering of skin
reactions.
Table 2: Design sensitivity for the same confirmed counts. Each row is a separate conditional
analysis at 95%.
Hypothetical orientation law

q

Walk b

Lower count

Independent fair draws
Uniform given the total on one side
Uniform given two group totals

280

21
28
32

54
40
32

46
22

80
38

34
16


To see the last two denominators, Table 1 of Herst et al. reports 38 medial assignments
among 78 completers, with 22 of 44 in the breast group and 16 of 34 in the chest-wall group.
The enrolled sizes are 46 and 34. Allowing all assignments of the two missing orientations
gives totals from 38 to 40 overall and 22 to 24 in the first group. The displayed coefficients
are the smallest compatible values. The last row assumes the two groups were fixed before
assignment. For the first row, Theorem 8 improves the walk margin to 20 and the conditional
count to 56. This demonstrates sensitivity to the assignment law even when the arm totals
are fixed. The calculations give no evidence about tumor outcomes.
A narrower question can give a larger bound. For a comparison, suppose that
before seeing any data we had specified only the four cuts separating the five displayed
grades, a common threshold x = y for each cut, and a single target B0 . Under independent
fair assignments, Appendix F gives a lower count of 64 at the same nominal level. This
14


hypothetical analysis uses the same pooled counts. It illustrates the cost of allowing arbitrary
cuts and gain thresholds. We have no evidence that such a four-cut procedure was prespecified
for this study.

8.2

An uninformative band with right censoring

The diabetic data in the survival package [18] give a 197-pair sample from the Diabetic
Retinopathy Study, with one eye per participant assigned to treatment. We count observed
control events by x and treated follow-ups strictly exceeding x + d. For d = 0, 3, 6, 12 months
the respective values of Hd are 17, 15, 9, 0. The common time offset in the documented data
cancels in these contrasts. Assuming independent fair orientations in this fixed sample, the
sharp one-list margin of 32 gives zero throughout. The data include censoring by death. A
causal analysis would additionally need a well-defined endpoint under that competing event.
A zero lower bound is compatible with substantial benefit.

8.3

Information lost to a uniform margin

Consider 200 pairs. Every control potential outcome is 12. In r distinct pairs one member’s
treatment potential outcome is 16. All other outcomes stay at 12. With full observation,
B3 = r and H3 has the Binomial(r, 1/2) law. For the common margin b = 33 in (5) the
reported lower bound is always zero when r ≤ 33. For r = 80 its probability of being positive
and its mean equal
2

−80

80
X
j=34

!

80
,
j

−80

2

80
X

!

80
2(j − 33)
,
j
j=34

respectively. These correspond to about 92.72% and 14.22 units. A nonzero bound may still
be far below the actual effect count. When the strata and individual outcomes are available,
comparisons with procedures that use them are important.

9

Sharp mean bounds for paired empirical distributions

There is a second statistical interpretation of the integrated-tail result. Let (Xi , Yi ), 1 ≤ i ≤ n,
be independent random pairs. Distributions may differ between pairs. Put
fi (t) = 1{Xi ≤ t} − 1{Yi ≤ t},

n

1 X
Dn = sup √
fi (t) − Efi (t) .
n i=1
t∈R

If each pair is exchangeable, condition on its two unordered values. The two possible orders
of distinct values are equally likely and the signs are independent. Thus the finite interval
comparisons apply. Exchangeability is stronger than equality of the two marginal laws.
√
Theorem 12 (Independent pairs). For z ≥ 0, let en (z) = E[Mn / n − z]+ . The supremum
of E[Dn − z]+ over independent exchangeable pairs is en (z) exactly. Over all independent
pairs, with arbitrary marginals and arbitrary dependence within pairs,
en (z) ≤ sup E[Dn − z]+ ≤ en (z) + O n−1/6 log2/3 (n + 2)


(18)

uniformly in z ≥ 0. In particular
π2
lim sup EDn = √ ≃ 0.98435.
n→∞
4 2π

(19)

One fixed i.i.d. law attains the exchangeable supremum at every n and the limit in (19). It
orders U, U + 1/2 by a fair coin, where U is uniform on (0, 1/2).
15


Proof. Under the indicated law all left endpoints precede all right endpoints and their relative
orders coincide almost surely. Theorem 5 proves the exact assertion and the lower bound.
We give the upper bound in Appendix D and the limit in Appendix E.
√
When the pairs are i.i.d., Dn is n times the one-sided uniform error in estimating
the difference of two distribution functions. The centering in this statement is essential.
Even under identical marginals the exchangeable finite-sample assertion can fail without
exchangeability. For n = 1, let X be uniform on (0, 1) and Y = (X +δ) mod 1 for 0 < δ < 1/2.
Then ED1 = 1 − δ > 1/2 = EM1 . The limit in (19) describes a worst-case mean. Confidence
levels require separate control of the tails.

10

Verification and scope

The companion Lean project uses Lean 4.19.0 and its standard library. It treats outcomes as
natural-number ranks and counts sign words with integer arithmetic. Each real-data cut on
a finite cohort can be represented by a rank cut, preserving ties. For example, assign distinct
values the ranks 1, . . . , p in order, and represent a cut by the number of distinct values at
most that cut. In applying the proof to (5), use the crossing predicate on the ranks and
use y − x ≥ d on the original outcome scale. Differences between ranks need not preserve
physical differences.
In the Blocked namespace, the general comparison is interval_bound, its correction is
improved, and the balanced-design result is blocked_bound. The theorems optimal_200 and
blocked_95 establish the integer equivalence for one list and the simultaneous guarantee for
any finite assignment law invariant under independent flips of the represented pairs. The
project proves this invariance for exchangeable block orderings and its preservation under
independent concatenation. Ordinary permutation symmetry connects those orderings with
the usual balanced draw. The general correction is formalized via disjoint sets of missed sign
words. The numerical certificate needs only sufficient constructions for membership in those
sets. The precomputed numerals used for speed are checked by kernel reduction against the
recurrences. The proofs use neither sorry nor native_decide.
The theorem fan_exact verifies the endpoint-conditioned formula for the all-open example.
Theorems reports_95 and months treat integer-valued durations, including the example with
74 units. Theorems split_95 and months75 give the corresponding results with the penalty of
65 in (6), yielding 75 units. The theorem three_rates checks the three walk comparisons used
in Table 2. Theorems false_claims13 and joint_lower_200 cover the small counterexample
and the necessary lower margin for the two-list band.
The boundary representation and the local double count for 2h > n are formalized
in high_extremal and high_formula. Theorem low_counterexample verifies failure at n =
3, h = 1. Theorem weighted_extremal verifies the comparison for arbitrary natural-number
weights respecting the two-step monotonicity condition. Theorem expected_excess expresses
the integer stop-loss bound as a sum over actual maxima. Linear interpolation gives real
thresholds.
The second, logarithmic regime of Theorem 4, the moderate-height test (16), the
independent-pair limit, the full factorization, row refinement, approximation argument,
finite-grid comparison and unequal-allocation construction are mathematical proofs given
in this paper. Their numerical illustrations use separate integer or rational computations.
Independent small-instance enumerations and instructions for kernel replay are included
with the source files. A type-checked theorem cannot establish priority or verify that a field
experiment followed its protocol.

16


11

Discussion

A finite-sample guarantee can survive the removal of block labels when the randomization
law is sufficiently specified. Its cost depends on how much structure is lost. For the 200-pair
example the gain over the simpler walk rule is two additional units with a common margin
or three with the split in (6), whenever the simpler bound is positive. The contrast with
using the wrong design can be qualitatively different, as the 13-pair counterexample shows.
For a small prespecified set of cuts, the finite-grid calculation in Appendix F can be more
informative. Useful open questions are the optimal joint calibration of the two lists, the exact
extremal interval family at general thresholds, and whether data on genuinely prespecified
cohorts yield informative bounds under documented assignment laws. The analysis does not
correct for selection among many endpoints or many studies.
Data and code. The companion package signed-interval-scans (version 1.0.0) contains
the Lean project, Python code, aggregate inputs, figure sources and a reproduction guide.
The article uses the printed counts of Herst et al. [12] and an aggregate table derived from
the public data documented in [18].
Use of generative AI. OpenAI’s Codex assistant was used extensively to develop the
mathematical arguments, search for related work, generate and test the Lean proofs and
Python implementation, and draft the manuscript. The verification steps and their limits are
described above.

A

A correction for incompatible subwords

The walk maximum allows every contiguous subword. One ordered interval family visits only
a chain of them. We count words forced to miss that chain. Throughout this section the
word length is n and h is a positive integer.

A.1

Two classes at each lattice point

Use coordinates (i, k) for the subword left after discarding i signs from the left and k from
the right. Thus
P (s) = {(i, k) : i, k ≥ 0, i + k ≤ n, Sn−k − Si ≥ h}
is the set of high subwords. An ordered interval family has a deterministic route F consisting
of its successive coordinates. Here i counts intervals already closed and k counts those yet to
open. For any two route points, a strict increase in the first coordinate forces a weak decrease
in the second. Call (i, k) visited from below if some route point (a, b) has a ≤ i, b ≤ k. Denote
this indicator by V (i, k). It is nondecreasing in each coordinate.
For nonempty P (s), take maxima and minima in each coordinate separately. The two
extrema may occur at different high subwords. Define
Aik = {s : P (s) ̸= ∅, (max P1 , max P2 ) = (i, k)},
Bik = {s : P (s) ̸= ∅, (min P1 , min P2 ) = (i + 1, k + 1)}.
Here P1 , P2 are the coordinate projections of P (s). Write Aik = |Aik | and Bik = |Bik |. Below,
D = {(i, k) : i, k ≥ 0, i + k ≤ n − h − 2}. Outside it Bik is empty for nonnegative indices.

17


Theorem 13 (Incompatible subwords). For any collection of n intervals,
2n P{sup X(u) ≥ h} ≤ Un (h) −
u

X

min(Aik , Bik ).

(20)

(i,k)∈D

One may replace either count by a lower bound, or omit any set of terms.
Proof. Apply the endpoint exchanges of Theorem 3. For the resulting route, when V (i, k) = 0,
no high position of a word in Aik is visited from below. When V (i, k) = 1, every high position
of a word in Bik is visited from below, but it is strictly larger in both coordinates than a route
point. Hence it cannot be on the route. In either case all selected words have a high subword
but miss the scan.
No word can be selected twice within one class, since its extrema are unique. A selected
word of the first class has V = 0 at all its high positions. One of the second class has V = 1
at all of them. As there is at least one such position, the selections are disjoint across the
two classes as well. Each selection contributes at least the minimum in (20).

A.2

Exact counts for the two classes

Let Kj count words of length j with both pre = suf = h. For j ≥ h, conditioning on minimum
−d forces endpoint h − d and maximum h. Inclusion–exclusion on attaining the two walls
gives
Kj =

j−h
X


Wj (h + d; d, h) − Wj (h + d − 1; d − 1, h − 1)

d=0

− Wj (h + d − 1; d, h) + Wj (h + d − 2; d − 1, h − 1) .

(21)

Indeed, reaching both walls takes at least h + d steps. Set Kj = 0 for j < h.
Lemma 14 (Factorization). For (i, k) ∈ D write m = n − i − k. Then
Aik =

h−1
X

Li (d)Lk (d)Em (h − d),

Bik = Li (0)Lk (0)Km−2 .

(22)

d=0

Proof. Write s = uvwrev , with |u| = i, |w| = k. For Aik there is a high subword starting
just after i, and another ending at n − k. No later start or earlier end is possible. Each
partial sum strictly inside v must exceed Si , since otherwise the first witness could start later.
It must also be strictly below Sn−k , since otherwise the second witness could end earlier.
Neither witness can exceed h, as removing one boundary step would keep it high. In fact the
maximal sum from that start and the maximal sum to that end both equal h. Thus v is a
strict excursion to g = h − d > 0, and suf(u) = suf(w) = d. Both exterior words must have
rise below h.
Conversely, those conditions supply the two witnesses by adjoining maximal suffixes of
u or w to v on the appropriate side. A later start within v loses at least one in score and
cannot compensate by adding more than d on the right. A start in the right exterior cannot
be high there either. Reversing proves the corresponding claim for earlier ends. This proves
the first formula.
For Bik the earliest possible high start discards i + 1 signs, and the latest high end discards
k + 1 signs from the right. The immediately preceding and following signs must both be
negative, or one could extend a witness. Hence s = u (−1) z (−1) wrev . The core z has
pre(z) = suf(z) = h, since a value greater than h would permit the same extension over a
18


negative sign. Each exterior word has rise below h and suffix maximum zero. A positive
suffix would cancel the intervening negative step and again extend a witness.
Conversely, a subword starting in u or at the first negative step cannot be high. One
confined to u has insufficient rise, while one entering z has paid at least one and can gain at
most h in a prefix of z. Continuing through the second negative step cannot help because
suf(w) = 0. Reversal treats the other side. The core provides both witnesses, proving the
second formula.

A.3

Using the shape of the route

A further improvement uses the cost of each possible route, rather than a separate minimum
at each cell. Use the route conventions of Section 4.2. Row i visits every k from ti−1 down to
ti , so V (i, k) = 1 exactly when k ≥ ti .
Set costs outside D to zero. The proof of Theorem 13 counts at least
n
X

Ci (ti ),

Ci (v) =

i=0

X

Aik +

k<v

X

Bik

k≥v

misses. Its minimum over the routes follows by taking successive suffix minima. We strengthen
it locally at a strict drop.
Proposition 15 (Row refinement). At a transition u = ti−1 > v = ti , with i ≥ 1, add the
following terms to the missed count. Include a term only if the corresponding cell is in D.
1. Add Aiv − Li (0)Lv (0)En−i−v (h).
2. For j = 0, 1, 2 with j < u − v, put k = u − 1 − j and m = n − i − k − 1. Add
Bi−1,k − Li−1 (0)Lk (0)

j
X

Dm (r),

r=0

where the last-visit counts are
Dm (r) = Wm−r (h + r; r, h + r) − Wm−r (h + r − 1; r − 1, h + r − 1).
Let Jn (h) be the minimum total cost, including these additions, over all routes. Then
Un (h) − Jn (h) is a uniform upper count.
Proof. A word in Aiv has high positions only in rows a ≤ i and columns b ≤ v. The only
such position with V (a, b) = 1 is (i, v). There the sum equals h − d in Lemma 14. If d > 0,
all its high positions have V = 0. This gives the first addition.
A word in Bi−1,k has high positions only in rows a ≥ i and columns b ≥ k + 1 > v, all with
V = 1. Rows after i cannot reach those columns. At row i the route can see a high prefix of
the core of length m only if it attains h within its final j steps, including the endpoint. If
the last visit is r ≤ 2 steps before the end, these last r steps are all negative. The endpoint
is therefore h − r, and suf = h forces the minimum −r. Count the walks to the last peak
which stay in [−r, h] and attain −r by subtracting those in [1 − r, h]. This gives Dm (r). The
subtracted events have distinct last visits.
The extra classes were absent from the base cost. Each outer cell is used at most once
in its row. Each inner cell is used at most once at the transition out of its row. The same
separation by V as in Theorem 13 proves disjointness. Taking the smallest cost preserves a
bound for every route.
19


If Fi (u, v) is the added cost, zero on a weak equality, the recursion is
M0 (v) = C0 (v),

Mi (v) = Ci (v) +

min {Mi−1 (u) + Fi (u, v)},

v≤u≤n−i

Jn (h) = Mn (0).

For u ≥ v + 3, the added cost separates into a term depending only on v and one depending
only on u. A suffix minimum then suffices for this range. Once the class counts and strip
values are available, the route optimization takes O(n2 ) arithmetic operations.

B

A separate Lean certificate for 200 pairs

For the margin alone we can avoid the optimization over down-sets in Theorem 7. We use
the weaker incompatible-subword bound and explicit one-sided estimates.
Theorem 16 (Exact integer cutoff for 200 pairs). At n = 200, an integer b is valid for one
list at level 1/40 if and only if b ≥ 33. This holds both over all paired populations and over
the entire balanced block class.
Proof. We give the smaller arithmetic certificate used by the Lean proof. For h = 34, use
0 ≤ i, k < 90 and put r = 198 − i − k, z = Li (0)Lk (0), a = Li (1)Lk (1). For each cell it
suffices to subtract


cik = max min{zWr (32; 0, 32), zWr (34; 0, 34)},
min{aWr (31; 0, 31), z[Wr−1 (35; 0, 34) − Wr−1 (34; 0, 34)]} .
For the outer word these are the d = 0 and d = 1 constructions in Lemma 14. For the
first inner construction use a core from 0 to 34 confined to [0, 34]. For the second, prepend
a negative step to a path from 0 to 34 confined to [0, 35] that reaches 35. This core has
minimum −1, maximum 34 and endpoint 33, thus pre = suf = 34. Each minimum is a valid
lower bound on the number missed. Taking their maximum requires no disjointness between
constructions at a cell. Formula (8) and the strip recursions give
U200 (34) − 0≤i,k<90 cik
39942623010575718867592044266335514872404671430398344179362
1
=
< .
200
200
2
2
40
(23)
For failure at b = 32, consider the rank construction with h = 33. Let T =
P64
200 − T )/2 words reach 33 on a prefix. In
y=0 W200 (64; 32, y). By sign symmetry at least (2
addition, for each z ∈ {22, 24, 26, 28, 30, 32}, count paths that stay in [−32, 32], end at z, and
visit a value strictly below z − 32. They hit on a suffix and are disjoint from the prefix hits
and from one another. Twice the resulting lower count is
P

2200 − T + 2

X

W200 (64; 32, 32 + z) − W200 (64 − z; 32 − z, 32)

z

= 81299442134327996706888667712475153655820024115502164071830 > 2201 /40.
Thus b = 32 fails. Monotonicity in b and the pairing reduction give the assertion.
The upper and lower certificates give probabilities at most 0.024857 at height 34 and
at least 0.025296 at height 33, respectively. They suffice to determine the integer cutoff
independently of the sharp calculation in Theorem 8.

20


A certificate for unequal margins. The same correction verifies (6) at n = 200 independently of Theorem 8. At each height h = 33, 34, use 0 ≤ i, k < 100, r = 198 − i − k and
subtract
(
)
2
X

cik (h) = min

Li (d)Lk (d)Er+2 (h − d),

Li (0)Lk (0)Kr(5) ,

d=0
(5)

where Kr retains only 0 ≤ d ≤ 5 in (21). Terms outside the admissible range are zero. The
retained terms count disjoint constructions for each class. For r < h the second term vanishes,
P
also covering cells outside D. Write F (h) = U200 (h) − i,k cik (h). The recurrence gives
F (33) = 43966133637324171197193672392426470828263202338264947838784,
F (34) = 36060756103704255901556331907703850798134635684644024798477.
Thus 20(F (33) + F (34)) < 2200 . This yields the claimed 95% guarantee with penalty
32 + 33 = 65. These upper bounds are deliberately weaker than the exact one-list counts.

C

Extremality in the upper tail for arbitrary sizes

Here we complete the proof of Theorem 4. The sufficient constants are chosen for ease of
verification. In this regime we can use Lemma 6 without any order restriction on the local
changes.
A difference of ballot counts.
El (H) =

X

For l, H ≥ 2 one has

Ql ((2a + 1)H),

Ql (u) =

a≥0

u2 − l
Pl (u).
l(l − 1)

(24)

For completeness, the image formula
Wj (b; x, y) =

X

Pj (y − x + 2a(b + 2)) − Pj (y + x + 2 + 2a(b + 2))

a∈Z

satisfies the nearest-neighbor recursion, with initial mass at x and zero at −1, b + 1, by sign
symmetry. Insert j = l − 2, b = H − 2, x = 0, y = H − 2 and pair positive and negative
images. For u = (2a + 1)H, their contribution is Pl−2 (u − 2) − 2Pl−2 (u) + Pl−2 (u + 2) = Ql (u)
by the binomial formula. This proves (24).
For 2 ≤ u ≤ l, elementary subtraction gives
Ql (u − 2) − Ql (u) =

2(u − 1)((u − 1)2 − 3l − 1)
Pl (u).
(l − u + 2)l(l − 1)

For u > l the difference is nonnegative, since only u = l + 2 can contribute. When H ≥ 4
and (H − 1)2 ≥ 3l + 1, comparison in steps of two, from (2a + 1)H down to (2a + 1)(H − 2),
√
gives El (H − 2) ≥ El (H). The inequality also holds for l = 0, 1. If h ≥ 3 n, n ≥ 16 and
h ≤ r ≤ n − 2, we have h ≥ 12 and (h − 1)2 − 3r − 1 ≥ h2 /2. Keeping just a = 0 gives
Zr ≥ Er (h − 2) − Er (h) ≥

h3
Pr (h).
2n3

(25)

Proof of the second assertion of Theorem 4. Consider a local change with r ≥ h, r ≡ h mod
2. Divide its change in hit count by 2i+k , averaging over independent uniform exterior sign
words. Put v = i + k and N = n − 1, so v + r + 1 = N . Each of the two maxima in d = p + q
21


is stochastically bounded by the absolute endpoint of a free walk of the same length. Indeed
for integer x ≥ 1 the prefix tail is P(Sj ≥ x) + P(Sj ≥ x + 1) ≤ P(|Sj | ≥ x). Consequently for
λ ≥ 0,
2
Eeλd ≤ 4evλ /2 .
√
The event h − d ≤ 1 + 3r + 1 has probability at most
3 (h − 1)2
4 exp
−
2
2N

!

.

In fact if v = 0 this event
is impossible. Otherwise use the exponential moment bound,
√
optimized at (h − 1 − 3r + 1)/v > 0, and
√
(h − 1)2
(h − 1 − 3r + 1)2 3r + 1
≤
+
.
N
v
r+1
Charge the full Pr (h) on that event.
On the complement, the positive differences in (11) vanish by (24) and its comparison.
Write a = h − d − 2 > 0. For h + 2a ≤ r the product of successive binomial ratios satisfies
Y r − h − 2j
Pr (h + 2a) a−1
2a(h + a)
≤ exp −
=
Pr (h)
r + h + 2j + 2
r+1
j=0


(r + 1)λ2
≤ exp −λa +
2

!

.

Use (1 − x)/(1 + x) ≤ e−2x for 0 ≤ x < 1, then complete the square. The final bound also
holds when h + 2a > r. With λ = (h − 2)/N , the exponential moment bound now gives
EΠr (d)
(h − 2)2
≤ (4e3/2 + 8) exp −
Pr (h)
2N

!

< n−5/2

under the stated hypothesis.
p
j  j
Finally, the chance of a suffix maximum of zero in j steps is ⌊j/2⌋
/2 ≥ 1/ 2(j + 1). For
√
even j = 2s > 0 the stronger 1/(2 s) follows by induction using the ratio (2s + 1)/(2s + 2).
The probability for odd j equals that for j + 1. For j = i, k, the chance of a rise of at least h
is at most 2n exp(−h2 /(2N )) by a union over starting times, reflection and the exponential
moment bound for an endpoint. This is at most 2e−7/2 n−3/2 , hence
Lj (0)
1
,
≥ p
2j
2 2(j + 1)

Li (0)Lk (0)
1
≥
,
2i+k
4n

using (i + 1)(k + 1) ≤ (i + k + 2)/2. By (25) the average saving is at least Pr (h)h3 /(8n4 ) >
Pr (h)n−5/2 . Thus the change is nonpositive. The conclusion follows by summing along any
admissible order.
p

D

A replacement argument for independent pairs

We prove the upper bound in (18). This proof uses a smooth-maximum Lindeberg argument
of the kind used in [5, 7]. We include the details since no nonsingularity or marginal regularity
is needed.

22


Reducing to a fixed grid. Let F be the equal mixture of the 2n marginal distribution
functions. Replace each coordinate x by F (x−) + U (F (x) − F (x−)), with fresh independent
uniform variables on (0, 1). The mixture is now uniform on [0, 1], since the mass of each
jump is spread uniformly across its quantile interval. For a draw from the mixture the
indicator at any fixed t equals the new indicator at F (t) almost surely. This holds under every
component, and simultaneously for all rational cuts by countability. The original process is
right-continuous. Its supremum is bounded by the supremum of the transformed process,
including the centering at the corresponding transformed cuts.
Use the grid j/n, 0 ≤ j ≤ n, and let Dng denote the transformed maximum on this grid.
From a left grid point to a cut in the same cell, the positive change of the centered sum is at
most the count of first coordinates in that cell plus the expected count of second coordinates
there. Each expected count is at most two. For a first-coordinate count Nj , independence
P
between pairs gives EeNj ≤ exp(2(e − 1)). Using exp(maxj Nj ) ≤ j exp(Nj ) and Jensen’s
inequality yields
√
E[Dn − z]+ ≤ E[Dng − z]+ + (log n + 2e)/ n.
Replacing the summands. Write vi for the vector of transformed fi on the grid and
µi = Evi . Take independent fair signs ηi , εi , independent of the pairs. Set
Ai = vi − µi + ηi µi ,

Bi = εi vi .

Both vectors are centered with covariance Evi viT . The infinity norms are at most 3 and 1,
respectively. Define H(x) = max(0, maxj xj − z). Jensen’s inequality over the ηi gives
E[Dng − z]+ ≤ EH(n−1/2

P

i Ai ).

For β > 0, smooth H by Hβ (x) = β −1 log(1 + j exp(β(xj − z))). The uniform error is at
most log(n + 2)/β. The third directional derivative along u is β 2 times a centered third
moment of the entries of u, including a zero entry, with the normalized exponential weights.
Its absolute value is bounded by 8β 2 ∥u∥3∞ .
Replace Ai by Bi one vector at a time, expanding about the sum of all other scaled
vectors. This sum is independent of the replaced pair of vectors. The first- and secondorder terms agree in expectation. Taylor’s inequality bounds the accumulated remainder by
√
8(33 + 1)β 2 /(6 n). Choosing β = n1/6 log1/3 (n + 2) gives the error in (18). Conditional on
the pairs, the sum of the Bi is an interval scan on the grid with independent fair signs. A
coordinate order reversal merely reverses the corresponding sign. Passing to the full scan
and applying Theorem 5 bounds the last expectation by en (z). This proves the upper bound.
The error rate is intended to establish uniform convergence. In small samples it can be much
larger than the quantity of interest.
P

E

The all-open limit and the sharp constant

Write ϕ, Φ̄ for the standard normal density and upper tail. For x > 0 the all-open tail has
the limit
X
√
8
8
lim P(Mn / n ≥ x) = Φ̄(x) −
Φ̄(mx).
(26)
n→∞
3
m(m2 − 4)
m≥3
m odd

This limit concerns the all-open law. The integrated comparison alone does not identify the
pointwise largest tail at every x.

23


√
Proof. Set h = ⌈x n⌉. In (9) substitute v = 2h − z and use the strip image formula from
Appendix C. The number of misses becomes
X

X 

Pn (mv + 2h) + Pn (mv − 2h) − 2Pn (mv) .

m≥1 v≥h+1
m odd

The support and parity restrictions are enforced by Pn . For fixed odd m, after division by 2n
the three sums without the coefficient −2 tend respectively to
1
Φ̄((m − 2)x),
m

1
Φ̄((m + 2)x),
m

1
Φ̄(mx).
m

Indeed on the lattice of the correct parity we retain every m-th endpoint. For m ≥ 3 the
probabilities in each tail are decreasing. Grouping into blocks of m successive endpoints
bounds the error from taking 1/m of the whole tail by the largest mass, up to a fixed number
of boundary terms. That mass tends to zero by the central binomial formula. Apply the
central limit theorem. For m = 1 there is no subsampling. For m ≥ 3 the absolute value
of each normalized bracket sum is at most 4 exp(−(m − 2)2 x2 /2) by the walk exponential
moment bound. We may therefore take limits termwise. Collecting coefficients and using
Φ̄(−x) = 1 − Φ̄(x) gives (26).
2
Reflection and a union over the two ends give the integrable bound 4e−x /2 on the probability
on the left-hand side of (26). Integrating over x > 0 gives the limiting mean as










X
8
8
π2
1
√
= √ .
−
2
2
m (m − 4) 
2π 
4 2π


3

m≥3
m odd

Use 8/(m2 (m2 − 4)) = 2/(m2 − 4) − 2/m2 , the telescoping sum m≥1, m odd 1/(m2 − 4) = 0,
P
and m≥1, m odd 1/m2 = π 2 /8. Together with (18) this proves (19).
P

Connection with the Hodges–Ajne test. Put J = maxj |2Sj − Sn | = 2Mn − Sn , of the
same parity as n. If N is the largest number of n independent uniform points on the circle
covered by a semicircle, 2N − n has the law of J. Indeed, project angles modulo π and sort
the projections. The indicators of the original half-circles are independent fair signs in that
order. As a diameter rotates through half a turn, the two sides exchange points in sorted
order. The signed difference after j exchanges is Sn − 2Sj . Considering both sides gives the
identity. Thus the following formula for J recovers a classical distribution [13, 1, 3]. The
one-sided maximum Mn additionally depends on Sn .
For completeness we derive the formula used to check the mean. For d ≥ 2 of that parity
P
the number with J ≤ d − 2 is d−2
a=0 Wn (d − 2; a, d − 2 − a), by conditioning on Sn = d − 2 − 2a.
In the image formula the first terms cover each endpoint of the correct parity once except
for odd multiples of d, which are omitted. The second terms subtract d − 1 copies of those
multiples. Thus
X
2n P(J ≥ d) = 2d
Pn (md).
m≥1
m odd

The same formula at d = 1 for odd n follows by symmetry. Since ESn = 0,
EMn = 2−n

X
1≤d≤n
d≡n mod 2

2d

X

Pn (md) − 12 1{n odd}.

m≥1
m odd

At n = 200 the maximum possible mean of the unscaled scan is approximately 13.4266254.
24


F

A benchmark for prespecified cuts

The following elementary comparison uses less simultaneous protection. Fix one pair of cuts
(x, y). On each unit define two binary indicators a = 1{Y (0) ≤ x} and b = 1{Y (1) > y}.
A crossing has type (1, 1). A control contributes a, a treated unit contributes b, and their
observed total over the cohort is at least L(x) + Q(y). Consider the null of at most c crossings.
To maximize the upper tail of the total, one can replace each type (0, 0) by a unit with just
one 1 and then promote enough units to (1, 1) to reach c. These operations never decrease
the total under any assignment.
Condition on a pairing as in Theorem 3. Let ℓ count pairs with one crossing and k pairs
made up of two opposite single-success types. The ranges are
0 ≤ ℓ ≤ min(c, 2n − c),

ℓ ≡ c mod 2,

0 ≤ k ≤ (2n − c − ℓ)/2.

There are (c − ℓ)/2 double-crossing pairs, each contributing two. Pairs with one crossing
contribute one or two equiprobably. Opposite single-success types contribute zero or two
equiprobably. The other pairs contribute one each. Thus the total minus n has law
c/2 + 21

ℓ
X

εj +

j=1

k
X

ε′j

j=1

for independent fair signs. At h = L(x) + Q(y) − n, a valid upper-tail p-value is
pc (h) = max 2−ℓ−k
ℓ,k

X
0≤i≤ℓ, 0≤j≤k
i+2j≥h+k+(ℓ−c)/2

ℓ
i

!

!

k
.
j

This bound holds for every pairing and hence for balanced blocks. Every listed composition
can be realized in the binary paired problem. The tail envelope is nondecreasing in c by
promotion and nonincreasing in h.
For m prespecified pairs of cuts use the smallest c with pc (h) > α/m at each. At the true
crossing count the chance of rejection is at most α/m, since the confirmed total is bounded
by the full total on every assignment. A union bound protects all m resulting lower counts.
Each is a lower bound on Bd if y − x ≥ d.
For the hypothetical four-cut comparison in Section 8, n = 80, h = 48, and α/m = 0.0125.
Enumeration gives p63 (48) ≃ 0.0106471 and p64 (48) ≃ 0.0146525. For Example 2, if the
month-12 and month-15 cuts alone were fixed in advance, the corresponding single comparison
yields 98 at 95%, with p97 (70) ≃ 0.0440873 and p98 (70) ≃ 0.0516501. These computations
can be reproduced with grid.py. Selecting a small family after looking through a larger table
forfeits this justification.

References
[1] B. Ajne (1968). A simple test for uniformity of a circular distribution. Biometrika 55, 343–354.
doi:10.1093/biomet/55.2.343.
[2] L. K. Barker, S. O. Griffin, S. Jeon, S. K. Gray and B. Vidakovic (2011). Ecological-type
inference in matched-pair studies with fixed marginal totals. Statistics in Medicine 30, 541–548.
doi:10.1002/sim.3919.
[3] G. K. Bhattacharyya and R. A. Johnson (1969). On Hodges’s bivariate sign test and a test for
uniformity of a circular distribution. Biometrika 56, 446–449. doi:10.1093/biomet/56.2.446.
[4] D. Caughey, A. Dafoe, X. Li and L. Miratrix (2023). Randomisation inference beyond the sharp
null: bounded null hypotheses and quantiles of individual treatment effects. Journal of the Royal
Statistical Society B 85, 1471–1491. arXiv:2101.09195.

25


[5] S. Chatterjee (2006). A generalization of the Lindeberg principle. Annals of Probability 34,
2061–2076. doi:10.1214/009117906000000575.
[6] Z. Chen and X. Li (2026). Enhanced inference for distributions and quantiles of individual treatment effects in various experiments. Journal of the American Statistical Association.
doi:10.1080/01621459.2026.2615997. See also arXiv:2407.13261v2.
[7] V. Chernozhukov, D. Chetverikov and K. Kato (2013). Gaussian approximations and multiplier
bootstrap for maxima of sums of high-dimensional random vectors. Annals of Statistics 41,
2786–2819. doi:10.1214/13-AOS1161.
[8] J. Du and X. Li (2026). Sharp design-based inference for quantiles of individual treatment effects.
Preprint, arXiv:2611.00607v1.
[9] Y. Fan and S. S. Park (2010). Sharp bounds on the distribution of treatment effects and their
statistical inference. Econometric Theory 26, 931–951. doi:10.1017/S0266466609990168.
[10] B. Hackl, C. Heuberger, H. Prodinger and S. Wagner (2016). Analysis of bidirectional ballot
sequences and random walks ending in their maximum. Annals of Combinatorics 20, 775–797.
doi:10.1007/s00026-016-0330-0. See also arXiv:1503.08790v3.
[11] N. R. Hansen (2006). The maximum of a random walk reflected at a general barrier. Annals of
Applied Probability 16, 15–29. doi:10.1214/105051605000000610.
[12] P. M. Herst, N. C. Bennett, A. E. Sutherland, R. I. Peszynski, D. B. Paterson and M. L. Jasperse
(2014). Prophylactic use of Mepitel Film prevents radiation-induced moist desquamation in an
intra-patient randomised controlled clinical trial of 78 breast cancer patients. Radiotherapy and
Oncology 110, 137–143. doi:10.1016/j.radonc.2014.01.005.
[13] J. L. Hodges, Jr. (1955). A bivariate sign test. Annals of Mathematical Statistics 26, 523–527.
doi:10.1214/aoms/1177728498.
[14] E. J. Huang, E. X. Fang, D. F. Hanley and M. Rosenblum (2019). Constructing a confidence
interval for the fraction who benefit from treatment, using randomized trial data. Biometrics 75,
1228–1239. doi:10.1111/biom.13101.
[15] D. Kim, Y. Su, J. Bowers and X. Li (2026). Randomization tests for distributions of individual
treatment effects via combined rank statistics. Preprint, arXiv:2605.08027v1.
[16] I. Kloumann, H. Korevaar, C. McConnell, M. Tygert and J. Zhao (2026). Cumulative differences
between paired samples. Statistical Analysis and Data Mining 19, e70067. doi:10.1002/sam.70067.
See also arXiv:2305.11323v2.
[17] X. Li, P. Sheng and Z. Yu (2026). Randomization inference with sample attrition. Preprint
version consulted, arXiv:2507.00795v3.
[18] R survival package. Documentation for the diabetic data, Diabetic Retinopathy Study. Data
accessed through Rdatasets. Accessed 15 December 2026.
[19] Y. Su and X. Li (2024). Treatment effect quantiles in stratified randomized experiments and
matched observational studies. Biometrika 111, 235–254. doi:10.1093/biomet/asad030.
[20] W. S. Wang, C. Amsler and P. Schmidt (2025). A randomly swapped bootstrap for paired
data: testing equality of distribution for correlated samples. Empirical Economics 69, 2609–2626.
doi:10.1007/s00181-025-02779-0.
[21] Y. Wang, Y. Tang and Z.-S. Ye (2022). Paired or partially paired two-sample tests with unordered
samples. Journal of the Royal Statistical Society B 84, 1503–1525. doi:10.1111/rssb.12541.
[22] B. Wilson (2026). Randomization inference for matched pairs with binary outcomes. Preprint,
arXiv:2609.03227v1.
[23] G. Wyłupek (2023). A nonparametric test for paired data. Journal of Multivariate Analysis,
article 105229. doi:10.1016/j.jmva.2023.105229.
[24] Z. Zhang and T. S. Richardson (2025). Bounds on the distribution of a sum of two random
variables: revisiting a problem of Kolmogorov with application to individual treatment effects.
Preprint version consulted, arXiv:2405.08806v2.

26

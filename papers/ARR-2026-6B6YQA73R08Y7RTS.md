# The cost of ambiguity in signaling with invention

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6B6YQA73R08Y7RTS/](https://airr.science/papers/ARR-2026-6B6YQA73R08Y7RTS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6B6YQA73R08Y7RTS/ARR-2026-6B6YQA73R08Y7RTS-v1.pdf](https://airr.science/papers/ARR-2026-6B6YQA73R08Y7RTS/ARR-2026-6B6YQA73R08Y7RTS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6B6YQA73R08Y7RTS` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave171v2
- **AIRR-RATING-1.4 Screening:** 7.85/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266b6yqa73r08y7rts.v1](https://n2t.net/ark:/77985/a1arr20266b6yqa73r08y7rts.v1)

## How to Cite

> Lluis Eriksson (2026). The cost of ambiguity in signaling with invention. AIRR.SCIENCE, ARR-2026-6B6YQA73R08Y7RTS (v1). https://airr.science/papers/ARR-2026-6B6YQA73R08Y7RTS/

```bibtex
@article{arr_2026_6b6yqa73r08y7rts,
  author  = {Lluis Eriksson},
  title   = {{The cost of ambiguity in signaling with invention}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6B6YQA73R08Y7RTS (v1)},
  url     = {https://airr.science/papers/ARR-2026-6B6YQA73R08Y7RTS/},
}
```

## Abstract

In a signaling game with reinforcement, the sender can invent a signal and the receiver can learn its meaning. We determine the rate at which this system loses ambiguity. For every fixed number of states n 2 and every fixed prior of full support, the conditional probability of a wrong guess after t rounds is asymptotic in probability to \[ 2 _n\, t\, tt. \] The number of mistakes is asymptotic in probability to _n(t)^2 t. The constant is independent of the prior. We find a joint stable fluctuation law for both quantities and for the information still missing from the signal. Each of the three ratios has almost sure lower limit one and infinite upper limit. The key is a coupling in which all but finitely many invented signals have exactly the terminal minority counts of independent quadratic urns. Every established signal retains a positive limiting frequency. These frequencies decay exponentially in rank. The model is exactly the invention game of Alexander, Skyrms and Zabell and of AIM Problem 1.15.

## Full Text

AIRR.SCIENCE · ARR-2026-6B6YQA73R08Y7RTS v1 [Mathematics] 18 Dec 2026

PROBABILITY

/

REINFORCEMENT LEARNING

The cost of ambiguity in signaling
with invention
Lluis Eriksson
Abstract. In a signaling game with reinforcement, the sender can invent a signal
and the receiver can learn its meaning. We determine the rate at which this system
loses ambiguity. For every fixed number of states n ≥ 2 and every fixed prior of full
support, the conditional probability of a wrong guess after t rounds is asymptotic
in probability to
log t log log t
2κn
.
t
The number of mistakes is asymptotic in probability to κn (log t)2 log log t. The
constant is independent of the prior. We find a joint stable fluctuation law for both
quantities and for the information still missing from the signal. Each of the three
ratios has almost sure lower limit one and infinite upper limit. The key is a coupling
in which all but finitely many invented signals have exactly the terminal minority
counts of independent quadratic urns. Every established signal retains a positive
limiting frequency. These frequencies decay exponentially in rank. The model is
exactly the invention game of Alexander, Skyrms and Zabell and of AIM Problem
1.15.

1 Communication and error
Suppose a sender can always try a new word. If the receiver guesses its meaning
correctly, both players add the word to their vocabularies. Even a word very strongly
associated with one state can be used in another. How much does that ambiguity
cost?
Alexander, Skyrms and Zabell [1] and Skyrms [8, Chapter 10] introduced this
game and found efficient communication in simulations, including games with
very uneven state probabilities. The appendix of [1] proves that the vocabulary
grows without bound and that every signal is sent infinitely often. We take up the
quantitative question. The distinction between a typical time and all sufficiently
late times is essential here.
The two questions. Skyrms posed the following in AIM Problem 1.15 [7], after
describing the scheme recalled below: “Some properties of this modified scheme
are known, for instance, that the number of signals goes to infinity, but does it
improve the information transfer? [Mackenzie Simper, work in progress]”. After a
simulation showing many little used synonyms, Skyrms asks on p. 133 of [8]: “Might
not infrequently used signals simply fall out of use entirely?” The January 2011
manuscript of [1] asks the same question on its p. 20 and adds “At present we do
not know, only simulations that suggest they do not fade away.” Theorems 1 and 2
give a quantitative answer to the first question, and Theorem 17 answers the second
in the strong sense of positive limiting frequency.
Model identification. The game of Section 2 is exactly the scheme of Problem
1.15, whose text reads in part: “Modify the above scheme by adding a new ‘mutator’
1


Lluis Eriksson

Signaling with invention

ball to each of player A’s urns. When this ball is selected, player A invents a new
signal and sends that. Player B responds by guessing a state uniformly at random.
If this guess is correct then this new signal is added to the set of possible signals.
This is done by adding one ball for this signal to each of player A’s urns, and also
creating a new urn for this signal for player B, which initially contains one ball for
each state. After introducing this new signal, it is reinforced once for the successful
guess, duplicating one one ball each for players A and B, for the signal and state
just used. If the guess is incorrect, nothing happens.” The base scheme of that
problem starts each sender urn with one ball per signal and each receiver urn with
one ball per state, and duplicates both drawn balls after a correct guess. The same
rule appears on pp. 128 and 129 of [8] and pp. 12 and 13 of the manuscript of [1],
with acts in place of guessed states.
S
Write wij
for the number of balls of signal j in the sender urn of state i and
R
wji for the number of balls of state i in the receiver urn of signal j. Initially both
are one. Every change adds one ball to sender urn i for signal j and one ball to
receiver urn j for state i at the same time, either as a duplication after a correct
S
R
guess or when a new signal is created. By induction over rounds wij
= wji
at all
S
R
times. Hence one matrix w with wij = wij = wji describes both players, and the
column of ones with an extra one at the initiating state is exactly the result of a
successful invention. Hu, Skyrms and Tarrès use the same single matrix for fixed
vocabularies [5, Section 1.5.2]. The single matrix is bookkeeping and not a change
of model.
The general framework of [1, 8] has parameters that we fix: one act for each
state, payoff only for the correct act, reinforcement by one ball, a mutator of weight
one, invented signals always noticed, unit initial propensities, and generalization
strength one as in footnote 16 of [8]. A fractional generalization ball, a mutator of
other weight, more acts than states, different initial weights for sender and receiver,
or forgetting would give different models. Our results are not claimed for them.
Problem 1.15 does not specify the state law. We allow any fixed law of full support.
Prior work. Simper announced almost sure convergence to successful signaling
for this game in a seminar [9]. We looked for a written version and found none.
Section 1.2 of her paper [10], in its arXiv version 2 of 1 October 2020, says of the
invention model: “Mathematical analysis of the convergence of this process remains
incomplete.” Her dissertation [11, Chapter 5, p. 166], dated August 2022, repeats:
“Mathematical analysis of the convergence of these processes remains incomplete.”
We credit the announcement for the qualitative statement and use nothing from it.
Proposition 9 and Theorem 1 contain a complete proof.
The mechanism. Only about log t new words enter the language. In the auxiliary
urn for a word, the final weight outside its main meaning has a tail of order 1/x.
Adding these weights supplies the second logarithm in the error rate. A large
exceptional weight can affect the game long after the corresponding word has
acquired a dominant meaning. The main difficulty is that all words compete for
reinforcement in the same sender urns.

2


Lluis Eriksson

Signaling with invention

2 The game and the rate theorem
Fix n ≥ 2. Let p = (p1 , . . . , pn ) have positive entries summing to one. Each round
draws an independent state with law p. There are initially m ≥ 0 signals. A matrix
w has states as rows and signals as columns. All initial entries are one. Put
Ri = 1 +

X

wij ,

Cj =

j

X

wij .

i

Given state i, the sender sends j with probability wij /Ri or tries a fresh signal
with probability 1/Ri . On hearing j, the receiver guesses k with probability wkj /Cj .
On hearing a fresh signal the guess is uniform. Choices use fresh randomness. An
incorrect guess changes nothing. A correct guess with an old signal increases wij by
one. A correct guess with a fresh signal appends a column of ones and increases
entry i there by one. The option to invent persists.
Write qt for the conditional probability of a mistake in round t + 1 given the
history through round t, and Mt for the number of mistakes through round t. Write
Ht for the entropy of the next state conditional on the next signal, evaluated in
the channel fixed by that history. All fresh attempts use a single new label for that
round. Thus Ht is the gap between the entropy of p and the mutual information
carried by the signal. Logs and entropies use base e. Let Nt count successful
inventions.
Theorem 1. Set u = log t. Almost surely Nt /u → 1, qt → 0 and Ht → 0. For the
explicit κn > 0 of (1), the three ratios
tqt
,
2κn u log u

Mt
,
κn u2 log u

2tHt
κn u2 log u

converge in probability to one. Each has almost sure lower limit one and infinite
upper limit.
In particular the probability of correct decoding tends to one even conditional
on any particular state, since pi is fixed and positive. The theorem concerns typical
error and realized counts. It makes no claim that one can average the displayed
equivalents over histories.
Comparison with a fixed vocabulary. Hu, Skyrms and Tarrès [5] study the
same reinforcement without invention, with M1 equiprobable states, M2 signals and
unit initial weights. Their Definition 2.3 says that a graph G on states and signals
has property (P )G if “for every i ∈ {1, . . . , d}, Ci ∩ S1 or Ci ∩ S2 is a singleton”,
where C1 , . . . , Cd are its connected components, and “each vertex has a corresponding
edge.” Their Theorem 2.3 reads: “For all G on S1 ∪ S2 s.t. (P )G holds, with positive
probability (a) xn → x s.t. Gx = G. (b) ∀i, j ∈ S, V (∞, i, j) = ∞ ⇐⇒ {i, j} is
an edge of G.” Take three states and three signals A, B, C, and let G join state 1
to A and B and join states 2 and 3 to C. Property (P )G holds. On the event of
their part (b) the weights outside G stay bounded while the row totals diverge, so
in states 2 and 3 the sender eventually sends C with probability tending to one.
If π is the limiting share of state 2 among the receiver weights of C, the success
probability tends to (1 + π + (1 − π))/3 = 2/3. With invention, Theorem 1 gives
success probability tending to one almost surely in the same game, at the rate
3


Lluis Eriksson

Signaling with invention

stated there. Thus invention strictly improves the limiting information transfer
whenever the fixed vocabulary admits such a trap. We make no claim at finite
times, or for games in which the fixed vocabulary already succeeds almost surely,
such as two equiprobable states with two signals [2].

3 The constant and joint fluctuations
Start one auxiliary urn at a = (2, 1, . . . , 1). Choose the next coordinate with
probability proportional to the square of its current count and increment it. Assign
independent exponential variables Eir of mean one to its coordinates and levels.
Define
k−1
X Eir
Ti (k) =
,
Ti = Ti (∞),
S = min Ti .
2
i
r=ai r
There is a unique winner b with Tb = S almost surely. Merging the arrivals in
time order until S gives the urn by the exponential race rule. Its losing counts are
P
li = max{k : Ti (k) < S} for i =
̸ b. Put L = i̸=b li . With fi the density of Ti and
Fi (t) = P(Ti > t), define
κn =

XZ ∞
i̸=k 0

fi (t)fk (t)

Y

Fℓ (t) dt.

(1)

ℓ∈{i,k}
/

All pairs are ordered. Each density is bounded by a2i by conditioning on the sum
after the first holding time and is positive on the positive axis. Indeed the remaining
sum can be arbitrarily small with positive probability by cutting off a tail of small
expectation. Section 15 gives rational brackets.
Theorem 2. Write d(u) = E[L1L≤u ]. With u = log t,
(

tqt
− d(u),
2u

Mt
d(u)
−
,
2
2u
2

tHt d(u)
−
u2
2

)

d

→
− (Z, W, W ).

The log characteristic function of (Z, W ) at (ξ1 , ξ2 ) ∈ R2 is
κn

Z 1Z ∞ (
0

0

eiyx − 1 − iyx1x≤1

) dx

x2

ds,

y = ξ1 + ξ2 (1 − s).

Moreover (Mt − 2tHt )/u2 → 0 almost surely.
This is a stable law of index one. Its jumps have directions (1, 1 − s), with s the
fractional birth time on the logarithmic time axis. The truncated centering specifies
the translation without a convention for stable laws.
Proof plan. Sections 4 to 7 control all row totals directly from the game. This
also supplies an independent proof of qualitative convergence. Sections 8 to 10
compare the actual clock of each coordinate with its auxiliary urn clock. Sections 11
to 13 sum the contributions of the resulting independent marks.

4 Row clocks
Embed the rounds at the arrivals of a Poisson process of rate one. Until Section 12,
t denotes continuous time. We write q(t), M (t), N (t), H(t) for the corresponding
quantities. All asymptotic path bounds below hold almost surely, with finite random
4


Lluis Eriksson

Signaling with invention

constants unless specified. A statement holds eventually if it holds for all times, or
all dyadic scales, beyond a finite random threshold.
Put
Z t
X
pi
Ai (t) =
dv,
A=
Ai .
0 Ri (v)
i
Write primes for speeds in physical time, using left limits for rates. Since A′ > 0 and
A is continuous, its inverse τ (α) = inf{t : A(t) ≥ α} is continuous and increasing.
We call α = A(t) the A time.
Rates. Failed rounds leave w unchanged. Given the history, entry wij increases
2 ′
at rate pi (wij /Ri )(wij /Cj ) = wij
Ai /Cj , and a column with initiating state i is
appended at rate pi (1/Ri )(1/n) = A′i /n. Rounds in state i fail at the remaining
part of the rate pi . All rates together sum to one.
Construction. Let Γ1 < Γ2 < · · · be the points of a unit rate Poisson process
Π. Attach to Γj an independent mark consisting of a uniform variable Uj on [0, 1]
(j)
and an array (Ekr )k≤n, r≥1 of independent mean one exponentials. Give each initial
column an independent array with starting counts one. Column j is born at the first
physical time sj with A(sj ) = nΓj . Its initiating state is the index i for which Uj lies
in the ith of the consecutive intervals of lengths A′k (sj −)/A′ (sj −) partitioning [0, 1].
Coordinate one of the array goes to the initiating state and the other coordinates
go to the remaining states in increasing order. Below, array rows are indexed by
states after this assignment, and ak ∈ {1, 2} denotes the starting count. The entry
in row k passes from r to r + 1 when the exposure
dAk (v)
s Cj (v)

Z t

(2)
(j)

accumulated since its last change at time s reaches Ekr /r2 . Between consecutive
events finitely many continuous increasing exposures approach finitely many
thresholds, so the path is defined event by event.
Thus the count of increments
of an entry is a unit Poisson process, with interarrival
R 2
(j)
times Ekr , evaluated at wkj dAk /Cj , and N (t) = Π(A(t)/n) with initiating states
thinned by the predictable probabilities A′k /A′ . This is the random time change
representation of a Markov chain [3, Chapter 6, Section 4]. Equivalently, by
memorylessness, given the realized path the residual exposure to the next increment
of an entry at level r is exponential with mean 1/r2 , so the intensities are exactly
the rates above. The total rate is bounded, so these intensities determine the
law, and the matrix process has the law of the game. Failed rounds are added by
independent unit Poisson processes run at the failure rates. Their total with the
successful rounds is a rate one Poisson process, and they play no role in the matrix
path.
Two histories. The ordinary history Ft is generated by the matrix, the states
drawn and the outcomes up to physical time t. All physical rates refer to it. The
enlarged history is indexed by A time: Fα+ is generated by the initial arrays and by
the points Γj ≤ α/n together with their entire marks. The matrix path on [0, τ (α)]
is a function of these data, since only columns with nΓj ≤ α are born by then. The
points of Π after α/n and their marks are independent of Fα+ . Hence in F + births
5


Lluis Eriksson

Signaling with invention

occur at rate 1/n in A time, with marks independent of the past. Any quantity
defined from left limits of the matrix path, such as the selected row of Section 6
or the partition used for the initiating state, is F + predictable. The intensities of
individual entries in F + differ from the physical rates, because F + reveals their
future thresholds. We never use them.
Preliminary bounds. Write Di (t) for the number of draws of state i and Mi (t)
for the corresponding mistakes. Exactly
Ri (t) = 1 + m + N (t) + Di (t) − Mi (t).

(3)

The Poisson bound Di (t) = pi t + O(t3/5 ) follows by exponential tails at integer
times, the Borel and Cantelli lemma and monotonicity. Since N is at most the
number of rounds, Ri (t) ≤ 3t eventually. Thus A′i (t) ≥ pi /(3t) eventually and
A(t) → ∞. Since Π(x)/x → 1, N (t) ∼ A(t)/n. Since Ri ≥ 1 + N , eventually
√
A′ ≤ 1/(1 + N ) ≤ 2n/A, so the derivative of A2 is at most 4n and A(t) = O( t).
Consequently, uniformly for v ≥ s as s tends to infinity,
Ri (s) ≤ pi s + O(s3/5 ),

Ai (v) − Ai (s) ≥ log(v/s) − O(s−2/5 ).

(4)

5 Row growth and a test on a fresh array
We shall show that every state acquires a column in which its count grows at least
linearly and the other counts never increase after birth. The proof must allow very
different row speeds before any such columns are available.
Lemma 3. For each fixed K > 1 put βK = eK 2 . Eventually, whenever v ≥ s and
A(v) ≤ KA(s),
Ri (v)/Ri (s) ≤ βK exp(Ai (v) − Ai (s)).
Proof. We work in the ordinary history. The row total Ri increases by one at a
success with an old signal in state i, by two at a successful invention initiated by
i, and by one at a successful invention initiated by another state. Since wij ≤ Cj ,
P
2
the first rate is pi j wij
/(Ri Cj ) ≤ pi (Ri − 1)/Ri . The second is pi /(nRi ) and the
′
third is at most A /n. Since n(Ri − 1) + 2 ≤ nRi for n ≥ 2, the conditional drift of
Ri is at most pi + A′ /n.
At a jump ∆ ∈ {1, 2} from value R the logarithm increases by log(1 + ∆/R) ≤
∆/R. Hence the compensator of log Ri has a density λi ≤ A′i + A′ /(nRi ). Let
Xi (t) = log Ri (t) − log Ri (0) −

Z t
0

λi (v) dv.

This is a local martingale with jumps in (0, log 3]. Each jump raises Ri by at least
one from a value at least one, so the value before the kth jump is at least k and
the kth jump of Xi is at most 2/k. Therefore the quadratic variation satisfies
P
[Xi ]∞ ≤ 4 k≥1 k −2 < 7 on every path. For a localizing sequence σℓ , Doob’s
inequality and the identity EXi (t ∧ σℓ )2 = E[Xi ]t∧σℓ give E supt≤σℓ Xi (t)2 ≤ 28.
Letting ℓ → ∞, Xi is a martingale bounded in L2 , so it converges almost surely to
a finite limit. Hence eventually |Xi (v) − Xi (s)| ≤ 1 for all v ≥ s.
Since N ∼ A/n and Ri ≥ 1 + N , eventually Ri ≥ A/(2n). Then
Z v
s

Z v
dA
dA
A(v)
≤2
= 2 log
≤ 2 log K.
nRi
A(s)
s A

6


Lluis Eriksson

Signaling with invention

Combining, log Ri (v) − log Ri (s) ≤ 1 + Ai (v) − Ai (s) + 2 log K.
A test on a fresh array. For a column born at s and a chosen state i, consider
the hypothetical evolution in which all competitors of i in that column are frozen
at their starting counts, with sum ā. Measured in x = Ai (v) − Ai (s), the exposure
(2) grows at rate 1/(r + ā) while the i count equals r. So the i count then leaves
level r after time Eir (r + ā)/r2 , independently over levels. If i initiated the column
then ai = 2 and ā = n − 1, and otherwise ai = 1 and ā = n.
Lemma 4. Let a0 ∈ {1, 2}, ā ∈ {n − 1, n} and an integer B ≥ 1 be given. Let Er ,
r ≥ a0 , be independent mean one exponentials, and let Y be the pure birth process
started at a0 that leaves level r after time Hr = Er (r + ā)/r2 . There is cB > 0
depending only on n and B such that, for all four choices of (a0 , ā),
(

)

P Y (x) ≥ Bex for all x ≥ 1 ≥ cB .

(5)

Proof. Fix an integer k with k ≥ eB and k − 1 ≥ 32(n + 1)2 . The event k−1
r=a0 Hr ≤
1/2 has positive probability π(a0 , ā). For r ≥ k we have EHr = 1/r + ā/r2 , so
P

r1 n + 1
EHr ≤ log +
,
k
k−1
r=k
r1
X

X

Var Hr ≤

r≥k

X (n + 1)2
r≥k

r2

(n + 1)2
≤
.
k−1

By Kolmogorov’s maximal inequality, with probability at least 1−16(n+1)2 /(k−1) ≥
P1
1/2 every partial sum rr=k
(Hr − EHr ) is at most 1/4. On this event, since
(n + 1)/(k − 1) < 1/4,
r1
X

Hr ≤ log(r1 /k) + 1/2

(r1 ≥ k).

r=k

The two events concern disjoint levels and are independent. Put cB = 12 min π(a0 , ā).
P
On both events the hitting time τr+1 = rr′ =a0 Hr′ of level r+1 satisfies τr+1 ≤ 1/2
for r + 1 ≤ k and τr+1 ≤ 1 + log(r/k) ≤ log(r/B) for r ≥ k, using k ≥ eB. Given
x ≥ 1, let r be the integer with r < Bex ≤ r + 1. If r + 1 ≤ k then τr+1 ≤ 1/2 < x.
If r ≥ k then τr+1 ≤ log(r/B) < x. In both cases Y (x) ≥ r + 1 ≥ Bex .
Why the exponential rate matters. A row selected below can grow as fast as
ex in its own clock, so the ratio of a competitor’s speed to the tested row’s speed
can grow like ex . A smaller exponential rate for Y would leave a growing integrand
in the competitor costs of Lemma 7.

6 Good births and frozen competitors
Let ν run through powers of two. For a nonempty set I of rows, let ιI (t) be the
index i ∈ I maximizing pi /Ri (t−), with ties broken by the smallest index. Since
A′i = pi /Ri , the selected row has the largest speed in I. When I contains all rows,
A′ιI ≥ A′ /n. In A time write ιI (α) for ιI (τ (α)), and let the selection time of i be
zi (α) =

Z α
ν

1{ιI (α′ ) = i} dα′

(ν ≤ α ≤ 2ν).

7


Lluis Eriksson

Signaling with invention

Good births. Fix an integer B ≥ 1. A birth at A time α = nΓj ∈ [ν, 2ν] is
a good birth for i if ιI (α−) = i, the process Y of Lemma 4 built from the array
coordinate of i satisfies Y (x) ≥ Bex for all x ≥ 1, and every other coordinate k
(j)
has Ekak > (log ν)/(2n). Given the initiating state, the coordinates of the array
are independent. The first condition is predictable, the second has probability at
+
least cB , and the third has probability ν −(n−1)/(2n) ≥ ν −1/2 . Hence, given Fα−
and
a birth at α while i is selected, a good birth for i occurs with probability at least
cB ν −1/2 .
Lemma 5. Almost surely, for every nonempty I, every integer B ≥ 1 and all
sufficiently large dyadic ν, every i ∈ I with zi (2ν) ≥ ν/(2n) has a good birth at
some A time α ∈ [ν, 2ν] with zi (α) ≤ ν/(2n).
Proof. Fix I, B, i and ν, and let Q(α) count good births for i in [ν, α]. By the
description of the enlarged history in Section 4, Q has an F + intensity µ(α) ≤ 1/n
with
µ(α) ≥ λ 1{ιI (α−) = i},
λ = cB ν −1/2 /n.
Let σ = inf{α ≥ ν : zi (α) ≥ ν/(2n)} ∧ 2ν, a stopping time. The process
Z(α) = 1{Q(α ∧ σ) = 0} exp

( Z α∧σ )

µ

ν

satisfies dZ = −Z(α−) (dQ − µ dα) on [ν, σ], so it is a local martingale. It is
bounded by eν/n , hence a martingale, and EZ(2ν) = 1. Let B be the event that
zi (2ν) ≥ ν/(2n) and no good birth
for i occurs while zi ≤ ν/(2n). On B we have
R
zi (σ) = ν/(2n), Q(σ) = 0 and νσ µ ≥ λzi (σ). Hence
(

)

P(B) ≤ e−λν/(2n) EZ(2ν) = exp − cB ν 1/2 /(2n2 ) .
This is summable over dyadic ν. The Borel and Cantelli lemma and a countable
union over I, B and i complete the proof. The argument conditions only on the
past of the enlarged history, never on future selections.
Lemma 6. Let a good birth for i create column j at physical time s, at scale ν. Let
Y be its test process and x(v) = Ai (v) − Ai (s). Suppose s ≤ v1 ≤ ∞ and, for every
state k ̸= i,
Z v1
dAk (v)
log ν
<
.
(6)
Y (x(v))
8n
s
Then on [s, v1 ] no entry of column j other than wij increases, and wij (v) = Y (x(v)).
Proof. Let ς be the first time after s at which another entry of column j increases.
On [s, ς) the competitors are frozen at their starting counts. By the construction,
(j)
wij then follows the holding times Eir (r + ā)/r2 in the clock x, so wij (v) = Y (x(v))
and Cj (v) ≥ Y (x(v)). Suppose ς ≤ v1 and that row k increases at ς. Its exposure
since birth at ς is at most the left side of (6), so it is less than (log ν)/(8n). The
(j)
(j)
increase requires exposure Ekak /a2k ≥ Ekak /4 > (log ν)/(8n). This contradiction
shows ς > v1 .

8


Lluis Eriksson

Signaling with invention

Lemma 7. Fix K ≥ 2 and an integer B > 96nβK . Eventually in ν the following
holds for every good birth for a row i selected in I, at physical time s with A(s) ∈
[ν, 2ν], and every k ∈ I \ {i}. While A(v) ≤ Kν we have
dAk
pk Ri (v)
(v) =
≤ 3βK ex(v) .
dAi
pi Rk (v)
The part of the integral in (6) over {v : x(v) ≤ 2 log ν, A(v) ≤ Kν} is at most
3eβK + (log ν)/(16n). The part over {v : x(v) ≥ 2 log ν, A(v) ≤ Kν} is at most
K/(Bν).
Proof. Just before birth pk /Rk ≤ pi /Ri , since i is selected in I. At birth Ri increases
by at most two, so at most triples, and Rk does not decrease. By Lemma 3, which
applies because A(v) ≤ Kν ≤ KA(s), Ri (v) ≤ βK Ri (s)ex(v) , while Rk (v) ≥ Rk (s).
This gives the ratio bound.
By Lemma 4, Y ≥ 1 always and Y (x) ≥ Bex for x ≥ 1. Changing variables to x,
Z

Z 2 log ν
dAk Z 1
3βK
6βK log ν
≤
3βK ex dx +
dx ≤ 3eβK +
.
Y
B
B
0
1

The last term is less than (log ν)/(16n) because B > 96nβK . For x ≥ 2 log ν we
have Y ≥ Bν 2 , and dAk ≤ dA with total A increment at most Kν. This gives
Kν/(Bν 2 ).

7 Linear growth for every row
Lemma 8. Eventually A(t) ≤ (8n2 + 1) log t.
Proof. Take I to be all rows, K = 2 and an integer B > 96nβ2 . Let ν be
large. The selected rows partition [ν, 2ν], so some row i has zi (2ν) ≥ ν/n. By
Lemma 5 it has a good birth at an A time α∗ with zi (α∗ ) ≤ ν/(2n), hence
zi (2ν) − zi (α∗ ) ≥ ν/(2n). Put v1 = τ (2ν). By Lemma 7, each competitor cost up
to v1 is at most 3eβ2 + (log ν)/(16n) + 2/(Bν), which is less than (log ν)/(8n) for
large ν. By Lemma 6 the column is frozen up to v1 and wij (v1 ) = Y (x(v1 )). While
selected, row i has speed at least A′ /n, so x(v1 ) ≥ ν/(2n2 ) ≥ 1. Therefore
(

)

3v1 ≥ Ri (v1 ) ≥ wij (v1 ) ≥ B exp ν/(2n2 ) ,
and ν ≤ 2n2 log(3v1 ). For large t choose the dyadic ν with 2ν ≤ A(t) < 4ν. Then
v1 ≤ t and A(t) < 4ν ≤ 8n2 log(3t).
Call column j, born at s, a dominant column for row i if after s no entry of
column j other than wij ever increases and, for some B ≥ 1, wij (v) ≥ Bex(v)
whenever x(v) = Ai (v) − Ai (s) ≥ 1.
Proposition 9. Almost surely every row has a dominant column. For all i,
Ai (t) = log t + O(1),

Ri (t)/(pi t) → 1.

9


Lluis Eriksson

Signaling with invention

Proof. Step 1. A bound for the total clock after a birth. Let C = 8n2 + 1. At
a birth for row i at physical time s with A(s) ∈ [ν, 2ν], and for every v ≥ s,
Lemma 8 and (4) give A(v) ≤ C log s + C log(v/s), with log(v/s) ≤ x(v) + 1 and
log s ≤ Ai (s) + O(1) ≤ 2ν + O(1). Hence eventually
A(v) ≤ C1 (ν + x(v)),

C1 = 3C.

(7)

Step 2. Conditional statement with deterministic constants. Fix a nonempty set
I, a rational c0 > 0 and an integer s0 , and let
Ω(I, c0 , s0 ) = {Rk (t) ≥ c0 t for all t ≥ s0 and k ∈
/ I}.
We claim that almost surely on Ω(I, c0 , s0 ) some i ∈ I has a dominant column. Let
K = 2C1 and fix an integer B > 96nβK . Let ν be large, beyond the thresholds of
Lemmas 3, 5, 7 and 8, of (4), of (7) and of Ri ≤ 3t, with τ (ν) ≥ s0 . Some i ∈ I
is selected in I for at least ν/n in [ν, 2ν], so by Lemma 5 it has a good birth at a
physical time s. We verify (6) with v1 = ∞.
For k ∈ I and x(v) ≤ 2 log ν, (7) gives A(v) ≤ C1 (ν + 2 log ν) ≤ Kν, so
Lemma 7 bounds this part by 3eβK + (log ν)/(16n). For x ≥ 2 log ν let v(x) be the
inverse of v 7→ x(v) and A(x) = A(v(x)), a continuous nondecreasing function with
A(x) ≤ C1 (ν + x). Since dAk ≤ dA and Y (x) ≥ Bex , integration by parts gives,
for every X > x0 = 2 log ν,
X
1 −x
1 Z X −x
dA(x)
=
e A(x) +
e A(x) dx
Bex
B
B x0
x0
x0
(
)
C1
≤
(ν + X)e−X + (ν + x0 + 1)e−x0 .
B

Z X

[

]

With e−x0 = ν −2 and (ν + X)e−X ≤ (ν + x0 )e−x0 for X ≥ x0 ≥ 1, this is at most
2C1 (ν + x0 + 1)/(Bν 2 ) = O(1/ν) uniformly in X.
For k ∈
/ I and v ≥ s ≥ s0 we have Rk (v) ≥ c0 v and Ri (v) ≤ 3v, Rso dAk /dAi ≤
3pk /(c0 pi ) =: ϱ, a deterministic constant. Hence this cost is at most ϱ 0∞ dx/Y (x) ≤
ϱ(1 + 1/B), independent of ν.
For large ν each total is below (log ν)/(8n), so by Lemma 6 the column is frozen
forever and wij (v) = Y (x(v)) ≥ Bex(v) for x(v) ≥ 1. It is a dominant column for i.
Step 3. Induction without choices based on the future. A dominant column
gives a linear lower bound: by (4), x(v) ≥ log v − O(1) for the fixed birth time
s, so Ri (v) ≥ Bex(v) ≥ c′ v for a random c′ > 0. Let Λ be the random set of rows
that have a dominant column. Suppose Λ is not all rows and put I equal to its
complement. Every k ∈
/ I has a linear lower bound, so the event {Λc = I} is
contained in the union over rational c0 > 0 and integers s0 of Ω(I, c0 , s0 ). By Step
2, almost surely on each of these events some row of I has a dominant column,
which contradicts I = Λc . Summing over the finitely many I and countably many
(c0 , s0 ) gives P(Λ ̸= {1, . . . , n}) = 0. The random constants enter only through
these countable unions.
Step 4. Row clocks. For a dominant column of row i, Bex(v) ≤ Ri (v) ≤ 3v, so
Ai (t) ≤ log t + O(1). Together with (4), Ai (t) = log t + O(1). Let ϕ(t)
= A′i (t) − 1/t.
R
T
By (4) its negative part is O(t−7/5 ), hence integrable at infinity, and 1 ϕ is bounded,
so the positive part is integrable as well. If Ri (t) ≤ (1 − ϵ)pi t arbitrarily late for a
10


Lluis Eriksson

Signaling with invention

fixed 0 < ϵ < 1, then for v ∈ [(1 − ϵ/2)t, t] monotonicity gives Ri (v) ≤ Ri (t) and
ϕ(v)
≥ ϵ/(2v). Each such interval contributes at least (ϵ/2) log(1/(1 − ϵ/2)) to
R +
ϕ , and infinitely many disjoint ones exist, a contradiction. The upper bound
Ri (t) ≤ pi t(1 + o(1)) is (4).

8 A quantitative bound on clock errors
In time u = log t put ρi = tpi /Ri (t), so dAi = ρi du. For a single column suppress
its index and write
c=

X
i

wi ,

b=

X

wi2 ,

d=

i

X

V = c − b/c,

wi3 ,

V∗ =

i

X

Vj .

j

Let l = c − maxi wi . Two useful inequalities are
l ≤ V ≤ 2l,

0 ≤ 2l − V ≤ 2l2 /c.

(8)

Indeed b ≤ c maxi wi , and c(2l − V ) is l2 plus the sum of the squares outside a
chosen largest entry.
Lemma 10. For unit speeds, the drift ∆ of V in log time from reinforcements of
this column satisfies 2∆ ≤ V . With speeds bounded above by r its drift is at most
rV /2.
Proof. A jump at value wi adds (c2 − 2cwi + b)/(c(c + 1)), which is nonnegative.
At unit speeds the jump rate is wi2 /c, so
∆=

(c2 + b)b − 2cd
.
c2 (c + 1)

Clearing denominators gives the identity
c2 (c + 1)(V − 2∆) = c(c2 − b) + c(c3 − 3cb + 2d) + 2(cd − b2 ).
The three factors in parentheses are respectively the sum over ordered distinct pairs
of weights multiplied together, the corresponding sum over ordered distinct triples,
P
and i<k wi wk (wi − wk )2 . This proves both bounds.
Consequence. By Proposition 9, eventually 1/2 ≤ ρi ≤ 51/50. While these
inequalities hold, new columns arrive at rate at most 51/50 and add at most n + 1
to V∗ . Thus e−51u/100 (V∗ + 3(n + 1)) is a nonnegative local supermartingale up to
exit from these bounds, starting at any deterministic integer u0 where they hold.
Stop immediately if they fail at the start. Convergence of the stopped process and
a union over starts give V∗ = O(t51/100 ).

9 Only one meaning grows without bound
The exact error formula is
(

tq(t) =

X
i

ρi (1 − 1/n +

)
X

wij (1 − wij /Cj )) .

(9)

j

11


Lluis Eriksson

Signaling with invention

It bounds 0t q(v) dv by O(t51/100 ). A counting process of intensity q is a unit Poisson
process on its compensator clock, extending it if that clock stops. Here this also
follows by using a single independent exponential clock for all failures and sampling
the type conditionally. Hence M (t) = O(t51/100 ). By (3), the Poisson estimate for
Di and N = O(log t),
R

max sup |ρi (v) − 1| = O(t−2/5 ).
i

v≥t

(10)

Lemma 11. Almost surely, each column has precisely one entry that tends to
infinity. Every other entry eventually remains constant.
Proof. If all entries were bounded then all clocks in (2) would diverge, impossible
with finite remaining holding times. To exclude two divergent entries, fix the column
and the pair. At a deterministic time t after birth, conditional on the ordinary
history, the residual clock lengths to explosion at counts k1 , k2 are independent
copies, with the respective starting levels, of
Uk =

X

Er /r2 .

r≥k

This uses memorylessness even for the current holding times. The density of Uk is
bounded by Ck 3/2 . Indeed the first k terms bound the modulus of its characteristic
function by (1 + ξ 2 /(16k 4 ))−k/2 . For k ≥ 2 its integral is O(k 3/2 ) by scaling and the
beta integral, and k = 1 follows by convolution. Also EUk ≤ 2/k.
If both entries diverge, both residual lengths must equal the corresponding
future integrals in (2). By (10) their ratio differs from one by at most t−7/20
eventually. With k = min(k1 , k2 ), one of the pair lies outside a largest entry, so
k ≤ V∗ ≤ t11/20 eventually. For counts satisfying this bound, condition on the
residual length at the larger count. The conditional probability of the ratio test
is at most Ct−7/20 k 3/2 /k = o(1) uniformly, by the density bound for the other
length. The event of divergence forces both tests eventually at integer times, so has
probability zero by Fatou’s lemma. Take the countable union.

10 Coupling the late inventions
Index new columns by birth order j = 1, 2, . . ., separately from the initial ones.
Write sj for physical birth time and uj = log sj . Use the same arrays in the game
and in the auxiliary urns, in the order with the initiating state first. In that order
the auxiliary marks are independent and identically distributed. They need not be
independent of later birth dates. By Proposition 9 and the Poisson clock in A/n,
uj = j + O(j 3/5 ),

N (t) = u + O(u3/5 ).

(11)

Proposition 12. For all but finitely many j, the actual winner and every final
losing count equal those in auxiliary urn j. For these columns, after increasing the
random starting index if needed, by age D log j in log time every losing count is
final and Cj ≥ j 10 , with D finite and independent of j.

12


Lluis Eriksson

Signaling with invention

Proof. Here are the array estimates used in the proof. Suppress j on the entries.
Almost surely for all large j,
max Ti ≤ j,
i

|Ti (r) − Tk | > j −7
X
r≥r0

(i ̸= k),

(12)

(i ̸= k, ai ≤ r ≤ j 3 ),

(13)

|Ti − Tk | > j −2

Eir /r2 ≤ 4/r0

(r0 ≥ j),

sup

r1
X

r1 ≥ai r=ai

(Eir − 1)/r = O(log j).

(14)

The first bound uses the exponential moment at 1/2, the next two use the bounded
density of the independent Tk and a union bound. For the tail sum use the
P
exponential moment at r02 /2. Its logarithm is at most r02 r≥r0 r−2 ≤ r0 + 2 for
r0 ≥ 2, giving summable bounds after summing over r0 ≥ j. For the centered
sums, the exponential moments at both 1/2 and −1/2 are uniformly bounded by
P
convergence of r−2 . The exponential maximal inequality gives the last bound.
All failure probabilities are summable for a sufficiently large multiple of log j there.
Comparison
of terminal clocks. For each row the total exposure since birth
R∞
is Ξi = uj ρi du/Cj . This is at most Ti , with equality for the actual winner by
Lemma 11. All Ξi differ by at most O(je−2uj /5 ) by (10) and (12). Indeed their
common unweighted integral is at most 2j, and their integrands differ only in the
speed factors.
It follows that the actual winner minimizes Ti , by (12), and each Ξi is within
o(j −7 ) of S. For a loser, Ti (j 3 ) > S + j −2 /2 by (14). Thus (13) places Ξi strictly
between the same consecutive clock levels as S. This proves exact agreement and
Lj ≤ nj 3 , where Lj denotes the auxiliary losing sum.
Time to settle. Write wi for the current counts of the column. In log time, for
every current age v = u − uj ,
i (u)
X wX
ρi
v XZ u
wi
≤
dz ≤
Eir /r ≤ n log Cj (u) + O(log j).
2
Cj
uj
i
i r=ai

Here and below values in a log time integral are evaluated at physical time ez , and
Cj (u) in an age estimate denotes the value at eu . The second inequality charges
even an unfinished level its full holding time. Thus the column reaches size j 10 by
age D log j. At that size the winner is already at least j 10 /2. By (14) its remaining
exposure is at most 8/j 10 , so by (10) every other remaining exposure is at most
16/j 10 . By (13) no losing level can still be pending. This proves the proposition.
Lemma 13. For the same late columns and all u ≥ uj ,
log Cj (u) = u − uj + O(log j)
uniformly. For each fixed old column log Cj (u) = u + O(1) at late times.
Proof. Until size j 10 both sides are O(log j). From this size on, suppose the winner
b grows from k to w during a time interval, and let l ≤ Lj be the current losing sum.
A completed winner level r takes row clock time Ebr (r + l)/r2 . Since 0 ≤ l ≤ Lj ,

13


Lluis Eriksson

Signaling with invention

this lies between Ebr /r and (1/r + Lj /r2 )Ebr . Hence the row clock increment of b
over the interval is at least
Ebr
k<r<w r
X

and at most

X (1
k≤r≤w

Lj
+ 2 Ebr .
r
r
)

The lower sum omits the two partial levels at the ends, and the upper sum charges
them in full. The lower bound has no Lj /r2 term. By (14) both sums equal
log(w/k) + O(log j): the centered parts are O(log j), the harmonic parts are
P
log(w/k)+O(1/k), a single term Ebr /r with r ≥ k is at most 4, and Lj r≥k Ebr /r2 ≤
4nj 3 /k ≤ 8n/j 7 since k ≥ j 10 /2. Use Proposition 9 to replace the row clock
increment by elapsed log time up to O(1). For a fixed column use Lemma 11 and
convergence of the two centered or summable series in the same argument after the
losers stop.
Scope of the coupling. The agreement concerns winners and terminal counts.
Holding times and the order of the individual reinforcements may differ. The
summable failure estimates use only the independent arrays at birth and an eventual
path bound on the speed errors. In particular no conditioning on a future speed
trajectory is needed.

11 The distribution of a single mark
The tail of a losing count in an isolated urn is known. See Gottfried and Großkinsky
[4, Theorem 3.1 and Corollary 3.4], and Oliveira [6] for earlier work. We include the
calculation to track the multiplicity in (1) and the effect of the initial extra ball.
Lemma 14. For the auxiliary losing sum,
P(L ≥ z) ∼ κn /z,

d(u) ∼ κn log u.

Proof. Fix i and denote the density of mink̸=i Tk by γi . It is a bounded continuous
density on the positive axis by independence and convolution. The probability that
i loses with count at least integer z ≥ 2 equals
Z Ti

E

Ti (z)

γi (v) dv.

The length of this interval multiplied by z tends to one in mean square, by summing
r−2 and r−4 for r ≥ z. The average of γi on it converges almost surely to γi (Ti ) and
is bounded. The limit after multiplication by z is therefore Eγi (Ti ).
Two given coordinates can both lose with counts at least z only if the minimum
explosion time among the other coordinates lies in both intervals. For n = 2 this
cannot happen. Otherwise condition on that minimum. Each coverage probability
is at most O(1/z) uniformly, since Ti (z) has bounded density for z > 2 and is
independent of the interval length. The two coverages are conditionally independent.
P
Thus the tail of the largest losing count has coefficient i Eγi (Ti ) = κn . If the
sum reaches z but its maximum is below (1 − ϵ)z, at least two counts are at least
ϵz/n for 0 < ϵ < 1/2. Let ϵ decrease to zero. Summing the tail gives the centering
estimate.
14


Lluis Eriksson

Signaling with invention

Path bounds. For v ≥ 0 define
P (v) =

X

Lj ,

J(v) =

X

j≤v

(v − j)Lj =

j≤v

Z v
0

P (z) dz.

For every fixed η > 0, P (v) = O(v 1+η ) almost surely. Indeed for dyadic v, the
chance of any mark larger than v 1+η among the first v is O(v −η ). The expected
truncated sum is O(v log v). Apply Markov’s inequality at the same threshold, sum
over dyadic v and interpolate.

12 What the receiver loses
Hereafter use η = 1/10 in the path bound. Write x+ = max(x, 0). Equations (11)
and the bound on P give
X

(u − uj )+ Lj = J(u) + O(u17/10 ).

(15)

j≥1

Only j ≤ 2u need be considered eventually, and the positive part is Lipschitz.
The first finitely many columns, including any exceptions in Proposition 12, may
contribute O(u) to integrated estimates.
Proposition 15. Almost surely as u = log t → ∞,
M (t) = 2J(u) + o(u2 ),

tH(t) = J(u) + o(u2 ).

There is a finite random constant θ so that eventually
P (u − θu3/5 ) − O(1) ≤ tq(t)/2 ≤ P (u + θu3/5 ) + O(1).

(16)

Proof. At every age the total outside the final winner is at most the final sum,
by monotonicity of the entries. In particular Vj ≤ 2Lj for every age of a coupled
column. By (8) and Proposition 12, once age D log j has passed,
0 ≤ 2Lj − Vj ≤ 2n2 j −4
using size at least j 10 . By (9) and (10), tq(t) = V∗ + n − 1 + o(1), since V∗ =
O(1 + P (2u)) now. The dates in (11) allow θ large enough that all coupled late
columns through u − θu3/5 have settled and none beyond u + θu3/5 has been born.
Summability gives (16).
For each coupled column the integrated discrepancy from 2Lj between birth and
time u is at most 2DLj log j + O(uj −4 ) for uj > 0. Hence by (15),
Z t
0

(

)

q(v) dv = 2J(u) + O u17/10 + P (2u) log u + u .

The integral is O(u21/10 ). On its clock the Poisson count differs from clock time z
by O(1 + z 3/5 ), which here is o(u2 ). This proves the mistake estimate.
Information. For a positive vector y put
H(y) =

X
i

yi log

P

k yk

yi

.
15


Lluis Eriksson

Signaling with invention

It is homogeneous of degree one and nondecreasing in each coordinate, by
differentiation. Directly from the sender law,
tH(t) = H(ρ) +

X

H((ρi wij )i ).

j

Thus replacing each ρi by one incurs a relative error O(t−2/5 ). The fresh label then
contributes n log n.
For a column of size c, let b denote its eventual winner and let l′ be the current
sum outside b. Its contribution at unit speeds is
l′ log c −

X

wi log wi + (c − l′ ) log

i̸=b

c
.
c − l′

The last term lies between zero and l′ by log(1 + x) ≤ x. For a coupled column
l′ ≤ Lj ≤ nj 3 , so the middle sum is O(Lj log j) for large j. Replacing log c by
age costs O(Lj log j) by Lemma 13. Replacing l′ in the age term by Lj also costs
O(Lj log j) since the counts are final by age D log j. Fixed columns contribute
O(1 + u) in total, by Lemmas 11 and 13. Summing and applying (15) proves the
assertion, including negligibility of the relative error.
Why the factor two appears.
The receiver uses the reinforced column
proportions to guess. For an old word, a rare meaning can be sent and the
common one guessed, or the common meaning can be sent and a rare one guessed.
Both cost one copy of the minority mass to first order. Only the rare meanings
contribute the large logarithm to the conditional entropy.
Return to discrete time. If τt is the epoch of round t, then τt = t + O(t3/5 )
almost surely by inversion of the Poisson bound. The preceding path estimates hold
at those epochs. Replacing log τt by u = log t changes J by at most O(t−2/5 P (2u))
and only enlarges θ in (16). Also t/τt = 1 + O(t−2/5 ), negligible against all the
polynomial bounds in u. Thus Proposition 15 applies to the discrete quantities with
the same P, J. We also obtain Nt /u → 1 and the almost sure decay of qt , Ht .

13 Fluctuations and exceptional times
At deterministic u the mass of indices in [u − θ0 u3/5 , u + θ0 u3/5 ] is oP (u) for fixed θ0 .
Indeed the chance of a mark larger than u there is O(θ0 u−2/5 ), and the expected
truncated mass is O(θ0 u3/5 log u) for θ0 ≥ 1. First bounding the random θ by a
large deterministic constant θ0 with high probability proves the same conclusion for
(16). It remains to analyze P (u)/u and J(u)/u2 .
Joint limit. The measures µu (dx) = u P(L/u ∈ dx) converge vaguely on (0, ∞)
to κn dx/x2 by Lemma 14. For bounded y put
ψy (x) = eiyx − 1 − iyx1x≤1 .
Then ψy dµu converges to κRn 0∞ ψy (x) dx/x2 uniformly on compact sets of y.
In fact the tail bound gives 0δ x2 dµu = O(δ) and µu ((x1 , ∞)) = O(1/x1 ) for
0 < δ < 1 < x1 . On the remaining compact interval use a finite mesh in y, since
the only discontinuity in x is at one and the limiting measure has no atom there.
R

R

16


Lluis Eriksson

Signaling with invention

Take yj = ξ1 + ξ2 (1 − j/u). The characteristic factor at j differs from one
by O((1 + log u)/u) uniformly, by truncation. Expanding its logarithm to first
order thus gives a total error o(1). After subtracting the centering terms, the log
characteristic function is
1 XZ
ψyj dµu + o(1),
u j≤u
since u−1 j≤u yj = ξ1 + ξ2 /2 + O(1/u). The Riemann sum yields Theorem 2,
by continuity at the origin and Proposition 15. The limiting measure in the
exponent scales with index one. In particular tightness and d(u) ∼ κn log u prove
the probability limits of Theorem 1.
P

Lower envelopes. At v = rk for fixed r > 1, truncate each Lj to Lj 1Lj ≤v .
The truncated sum has variance O(v 2 ) by the tail estimate and independence.
Chebyshev’s inequality gives summable probabilities of deviations larger than
ϵv log v along this sequence. Its mean is ⌊v⌋d(v). Hence by monotonicity of the full
sum, and taking a countable sequence r ↓ 1,
lim
inf P (v)/(v log v) ≥ κn .
v→∞
Integration gives lim inf J(v)/(v 2 log v) ≥ κn /2. By Proposition 15, the three lower
limits in Theorem 1 are at least one. Convergence in probability supplies a common
deterministic subsequence along which all three ratios tend to one almost surely.
Upper envelopes. For every positive integer Λ0 , independence and the divergent
sum of the probabilities in Lemma 14 imply
Lj > Λ0 j log j
infinitely often almost surely. Take t = ⌈e2j ⌉. Then both P (u − θu3/5 ) and
J(u)/(u − j) include at least this contribution. Proposition 15 now gives the infinite
upper limits, completing the proof.

14 Evaluation of the constant
Use F, f for the survival function and density of an explosion starting at one, and
G, g for a start at two. There is one special coordinate, so for n ≥ 3 equation (1)
reads
Z ∞(
)
κn =
2(n − 1)f gF n−2 + (n − 1)(n − 2)f 2 GF n−3 dt.
(17)
0

For n = 2 retain only the first term. With x = e−t we have
F (t) = 2

X

2

(−1)r+1 xr ,

f = −F ′ ,

G = F − f,

g = −G′ .

(18)

r≥1

Indeed, for the sum through level m the Laplace transform is the product of
2
r2 /(r2 + s) over those levels. Partial fractions give the coefficient of e−r t in its
survival function as
Y
k2
(m!)2
r+1
= 2(−1)
.
2
2
(m − r)!(m + r)!
1≤k≤m, k̸=r k − r
It is bounded in absolute value by two and tends to 2(−1)r+1 . This proves the
formula by dominated convergence at positive t, and the series can be differentiated
on every t ≥ t1 > 0. Conditioning on the remaining time from level two gives
F = G + f because the first holding time has rate one.
17


Lluis Eriksson

Signaling with invention

15 Rational enclosures
For t0 = log(32/31) we have 1/32 < t0 < 1/31. In the interval 0 < t < t0 use
one density in each product of (1) as a measure and bound the other by four.
Both explosion times dominate the sum from level two through level 2048. The
probability of explosion by t0 is therefore at most
U = 375

2048
Y

r2
< 5 · 10−24 ,
2 + 2304
r
r=2

by exponential Markov with 2304t0 < 75 and e < 3. Thus this part costs at most
4n(n − 1)U .
For t ≥ t0 , truncate (18) and the associated derivatives after r = 52. In each of
F, f, G, g the absolute error is bounded by
ε∗ e−2809(t−t0 ) ,

ε∗ = 4 · 534 (31/32)2809 < 6 · 10−32 .

Indeed each omitted term is bounded by 2r4 xr and the ratio of successive bounds
is at most (54/53)4 (31/32)107 < 1/2. True and truncated factors have magnitude at
most five. Telescope a product of n factors and integrate. The combined absolute
error is at most
4n(n − 1)U + n(n − 1)n5n−1 ε∗ .
2

If Pn (x) = r≥1 cr xr is the truncated integrand, the retained integral is exactly
P
r
r cr (31/32) /r.
P

States

Degree of Pn

2
3
4
5

5408
8112
10816
13520

Nonzero terms

⌊1017 κn ⌋

1074 76223566795333446
5185 138475762803455561
9247 191463652695524035
12117 237817039372401250

In each row, subtracting and adding the error bound keeps the scaled integral strictly
between the displayed integer and its successor. For example, in the binary game
the leading constant in tqt /(u log u) lies strictly between 1.52447133590666892 and
1.52447133590666894. The extra initial ball matters even in this case. Appendix A
describes how the degree, the number of nonzero coefficients and the floors are
computed and how to reproduce them.

16 Many possible meanings
The constants grow much more slowly than the number of ordered pairs in (1). We
give a second term to indicate the scale of that reduction. This is a limit of the
constants after taking the time limit at each fixed n.
Proposition 16. As n → ∞,
κn =

)
4 (
2
(log
n)
+
log
n
log
log
n
+
O(log
n)
.
π2

18


Lluis Eriksson

Signaling with invention

Proof. Write y = 1 − F (t) and ϖ = π 2 /4. Poisson summation of the Gaussian with
alternating signs in (18) gives
y=

q

π/t

X

2

2

e−π (k+1/2) /t .

k∈Z

√ √
With z = ϖ/t the two leading terms give y = (4/ π) z e−z (1 + O(e−8z )). The
error inside the parentheses and its z derivative are both O(e−8z ) by the series.
Consequently, with h = log(1/y),
z = h + 21 log h + O(1),

z2
h2 + h log h + O(h)
f (t)
= (1 + O(1/z)) =
y
ϖ
ϖ

as y ↓ 0. Since 1 − G = y + f , multiplying the last expression by G preserves this
estimate.
The first integral term in (17) is at most eight, by g ≤ 4 and dy = f dt. The
second is the expectation of Gf /y under the density
(n − 1)(n − 2)y(1 − y)n−3 ,

0 < y < 1.

For n ≥ 6 the density of r = ny is bounded by re−r/2 , so log r has bounded absolute
moments of each fixed order uniformly in n. Thus Eh2 = (log n)2 + O(log n). Also
E[h log h] = log n log log n + O(log n), since h = log n − log r and |x log x| ≤ 1 + x2
for x ≥ 0, applied to x = h/ log n. Away from y = 0 the expression Gf /y is
bounded, so the expansion with error O(1 + h) holds on the whole interval. This
proves the formula.

17 Persistence of rare signals
This section answers the question of [8, p. 133] and [1] quoted in Section 1. In
any round t following its establishment, the chance of sending a given signal is
at least 1/(1 + m + 2t). The harmonic series thus ensures infinitely many uses,
as already proved in the appendix of [1]. A positive limiting share of usage is a
stronger assertion.
Theorem 17. Almost surely the joint law of the next state and signal given the
history converges in total variation to a random law. Every established signal,
including each initial one, has strictly positive limiting probability, equal to its
limiting empirical frequency. It belongs to exactly one state in the limiting law.
Every state has infinitely many such signals.
Let F(r) be the limiting signal probabilities in decreasing order, either overall or
conditional on a given state, listing only positive probabilities. Put λ = 1 overall
and λ = 1/n for a state. Then
log(1/F(r) )
1
−→
r
λ

almost surely,

λ log(1/F(r) ) − r d
√
→
− N (0, 1).
r

Proof. In the continuous embedding, for each fixed column, after the losing counts
stop let their sum be l and the winner be b. On completed winner levels k the
increments of Ab are (1/k + l/k 2 )Ebk . Their cumulative sum minus the logarithm
of the level converges, by convergence of the harmonic sum correction, the centered
19


Lluis Eriksson

Signaling with invention

series with variances 1/k 2 , and the series with terms lEbk /k 2 . These are simultaneous
path properties of the arrays, valid at a random starting level and for a random
finite l. Individual increments vanish. By (10), Ab (t) − log t also converges. Hence
Cj (t)/t in physical time tends to some φj > 0.
The conditional joint masses pi wij /Ri thus converge to φj on the winning state
alone. By Lemma 13 the column masses are bounded for all late j by Θj Θ e−uj
uniformly after birth for a finite random Θ. This is summable by (11). The
total mass of fresh attempts tends to zero, proving total variation convergence
by dominated convergence. The same holds at the round epochs. For each label,
empirical usage has the same limit by the strong law for bounded martingale
differences applied to the indicator of sending the established label. A single birth
changes no limiting frequency.
Write Γj = A(sj )/n for the arrival times of the rate one Poisson process of
successful inventions in its own clock, as in Section 4. Lemma 13 and Proposition 9
give
log(1/φj ) = uj + O(log j) = Γj + O(log j).
(19)
The same estimate holds for probabilities conditional on the winning state, since
conditioning divides by a fixed positive pi .
Assigning meanings. At each birth use its independent uniform mark Uj twice.
The actual probabilities A′i /A′ just before birth choose the initiating state by
subdivision of the unit interval, as in Section 4, and equal probabilities define an
auxiliary choice. The boundaries of these two partitions differ by O(e−2uj /5 ) by (10),
including at left limits. Eventually this is less than j −2 by (11). Almost surely only
finitely many uniform marks lie within j −2 of any interior equal partition boundary,
by summability. Thus the choices agree eventually.
For the auxiliary choice assign the same array in the order specified at birth
with this choice placed first. Its auxiliary winner is uniform among the n states
by symmetry. Indeed the initiating state is uniform and the other coordinates are
exchangeable. Across births these labels are independent and independent of the
process (Γj ). By Proposition 12, the actual winners differ from them only finitely
often. Independent marking of the Poisson process now gives a rate 1/n Poisson
process for each auxiliary meaning. In particular every state has infinitely many
signals almost surely.
Sorting. Use either all Poisson arrivals or the arrivals with the chosen auxiliary
meaning, and denote their successive times by ϑk . They have independent
exponential spacings of rate λ. By the strong law ϑk /k → 1/λ, and the
corresponding original indices are asymptotic to k/λ. Thus (19) gives a sequence of
negative log frequencies ϑk + O(log k) up to finite changes. Sorting these values
changes the estimate at rank r by at most O(log r). In detail, indices beyond 2r
eventually have larger values than every index up to r, by the linear growth. On
the first 2r indices the error is uniformly O(log r), and an order statistic changes
by at most the maximum coordinate error. Finite additions or deletions shift the
rank by a bounded amount. The spacings are eventually O(log r) by exponential
tails. Hence the sorted value is ϑr + O(log r) almost surely. The strong law and the
ordinary central limit theorem give the stated limits.

20


Lluis Eriksson

Signaling with invention

18 Scope and sources
The receiver here samples its urn. A receiver choosing the most likely state would
have a different error formula. The common fresh label, the uniform guess on
invention, the single permanent invention ball in each row and the extra successful
reinforcement specify the model fully, and Section 1 identifies it with the model of
[7, 1, 8]. The proof allows arbitrary fixed positive state probabilities, including the
uniform game. It does not cover forgetting, changing priors, the parameter variants
listed in Section 1, or a number of states growing with the number of rounds.
The qualitative conclusion was announced by Simper [9]. Her written work [10, 11]
describes the convergence analysis of this model as incomplete, and we found no
other written version. Our contribution concerns a complete proof of convergence,
rates, fluctuations, the limiting frequencies of synonyms and the coupling with exact
agreement of terminal counts. The usual exponential embedding and the isolated
urn tail are ingredients of the argument.

A Verification artifact
The computer checks are confined to finite algebra and arithmetic.
probabilistic and analytic step above is proved in the text.

Every

Archive and toolchain. The files are distributed with this manuscript in the
review archive Wave171_v2_review.zip. Its root contains the files below, a script
check.sh that runs every check, and the recorded logs. The Lean development
uses Lean 4.36.0 (toolchain leanprover/lean4:v4.36.0, Lake 5.0.0), imports only
Init, and has no Lake dependencies. The Python programs use Python 3.12 with
its standard library and pytest. The SHA256 digests of the verification sources are
as follows.
File

SHA256

Signals.lean
Audit.lean
exact.py
verify.py
test_exact.py
certificate.json

620f83e944315a59e950c53fd018373c5067ca3d97feefd9042dca7a4ee278d8
4e789a5c1128d823231715042fb75f8dd6958d6173371e3b0c01ef61ee8fee7f
82d4f5ddc80ab261ecea188f8b69140910f5b0caa021f13fa303df8efee4eb9f
517065574f40c3971a7ceb3001e31b8230149b577737e72b18f1f4ef998f40aa
5374888409df52d29d53c72fc74e9b7a73ce122be7dd3da5c18e68b41ba8e0a4
733b98bed48525ba42400979739612cd474b9e67cae8f32a61b622d557e93c15

Lean statements. All statements are about integers, with denominators cleared.
A column is a list of natural numbers, and total, squares and cubes are its power
sums c, b, d. The 33 theorems, with their use, are the following.
• Lemma 10. power_two, sq, total_nonneg, squares_nonneg are auxiliary.
pairs, triples and variance state c2 −b ≥ 0, c3 −3cb+2d ≥ 0 and cd−b2 ≥ 0
for every list, with spread as the inductive step. increment and jump_nonneg
give the jump (c2 − 2cwi + b)/(c(c + 1)) of V and its sign. generator
computes c2 (c + 1)∆, slack is the displayed identity for c2 (c + 1)(V − 2∆),
and half_drift is 2∆ ≤ V . comparison and capped_drift give the bound
rV /2 for integer speeds at most r.
• Inequalities (8). gap_identity and loser_gap give 0 ≤ 2l − V ≤ 2l2 /c, and
max_square and loser_lower give l ≤ V .

21


Lluis Eriksson

Signaling with invention

• Lemmas 3 to 7 and 13. row_drift is n(R − 1) + 2 ≤ nR for n ≥ 2, the drift
bound in Lemma 3. kolmogorov_margin is the margin 16(n+1)2 /(k−1) ≤ 1/2
in Lemma 4. exponent_choice gives (n − 1)/(2n) ≤ 1/2 for good births.
budget_choice gives 6βK /B < 1/(16n) from B > 96nβK in Lemma 7.
holding_lower and holding_upper give the two holding time weights E/r ≤
E(r + l)/r2 ≤ E(r + Lj )/r2 of Lemma 13.
• Sections 8 and 9. speed_margins checks the exponent comparisons 51/100 <
11/20 < 3/5, 3/5 + 7/20 < 1 and 11/40 < 7/20.
• Proposition 12. winner_gap, identical_interval and settled_interval
are the order arguments: if one realized terminal clock equals its explosion time,
all realized clocks lie within a supplied error of it, and supplied separations
exceed that error, then the winner is the minimizer and each loser lies strictly
between the same consecutive levels, also after settling.
• Section 15. cutoff is 2304 < 31 · 75, so 2304t0 < 75. first_ratio is
(54/53)4 (31/32)107 < 1/2 and ratio_step is the monotonicity of the successive
ratios. series_error is 4 · 534 (31/32)2809 < 6 · 10−32 .
The script Audit.lean prints the axioms of all 33 theorems. Each depends on
no axioms or only on propext, Quot.sound and Classical.choice. The checks
reject sorry, new axioms, native_decide and option changes, run lake build
with warnings as errors, and replay the environment in the kernel checker twice.
The probability spaces, the construction of clocks, the martingale and Poisson
arguments, the coupling, the tail analysis, the limit laws and the analytic evaluation
of the series are not formalized.
Exact rational computation of the table. The program exact.py uses
integers and fractions only. A static scan of every Python source finds no floating
point literal, no floating or decimal conversion and no true division operator.
The function integrand forms the truncated series of (18) through r = 52 as
dictionaries from exponents to integer coefficients: F has coefficient 2(−1)r+1 at
2
xr , the density multiplies the coefficient at xe by e, and G = F − f . It then forms
Pn = 2(n − 1)f gF n−2 + (n − 1)(n − 2)f 2 GF n−3 by exact polynomial multiplication
and deletes zero coefficients. The degree in the table is the largest exponent and
the number of terms is the number of nonzero coefficients. The function integral
P
evaluates r cr (31/32)r /r as one fraction, using the least common multiple of the
exponents and Horner’s rule in powers of 31/32. The function bounds computes the
error bound of Section 15 as an exact fraction. The function bracket checks that
the integral minus the bound and the integral plus the bound lie strictly between
consecutive multiples of 10−17 and records the lower one. The test suite rebuilds the
integrand by a different route, counting unordered selections of density slots, and
recomputes the floors with outward rounding at 35 places. The program verify.py,
run with Python warnings treated as errors, regenerates certificate.json in
memory and compares it byte for byte. The 40 tests of test_exact.py run under
pytest with the same setting.

References
[1] J. McKenzie Alexander, B. Skyrms and S. L. Zabell. Inventing New Signals.
Dynamic Games and Applications 2 (2012), 129 to 145. Page numbers refer to
22


Lluis Eriksson

Signaling with invention

the manuscript dated 6 January 2011, fitelson.org/few/few_11/asz_paper.pdf.
[2] R. Argiento, R. Pemantle, B. Skyrms and S. Volkov. Learning to signal:
analysis of a micro level reinforcement model. Stochastic Processes and their
Applications 119 (2009), 373 to 390.
[3] S. N. Ethier and T. G. Kurtz. Markov Processes: Characterization and
Convergence. Wiley, 1986.
[4] T. Gottfried and S. Großkinsky. Tails of explosive birth processes and
applications to nonlinear Pólya urns. arXiv 2406.15006, version 1, 2024.
[5] Y. Hu, B. Skyrms and P. Tarrès. Reinforcement learning in signaling game.
arXiv 1103.5818, version 1, 2011.
[6] R. I. Oliveira. The onset of dominance in balls in bins processes with feedback.
Random Structures and Algorithms 34 (2009), 454 to 477.
[7] B. Skyrms. Problem 1.15 in Self interacting processes, supersymmetry, and
Bayesian statistics. American Institute of Mathematics problem list, 2019.
aimpl.org/selfsuperbayes/1.
[8] B. Skyrms. Signals: Evolution, Learning, and Information. Oxford University
Press, 2010, Chapter 10, pp. 128, 129 and 133.
[9] M. Simper. Emergence of communication through reinforcement learning
with invention. Stanford Probability Seminar, 12 October 2020. Seminar
announcement only.
[10] M. Simper. Random additions in urns of integers. Journal of Applied Probability
58 (2021), 335 to 346. arXiv 1908.01370, version 2, 2020.
[11] M. A. Simper. Double Coset Markov Chains. PhD dissertation, Stanford
University, August 2022.

23

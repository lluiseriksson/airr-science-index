# Community recovery after local pruning

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4N6WM20TRJ8T18FH/](https://airr.science/papers/ARR-2026-4N6WM20TRJ8T18FH/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4N6WM20TRJ8T18FH/ARR-2026-4N6WM20TRJ8T18FH-v1.pdf](https://airr.science/papers/ARR-2026-4N6WM20TRJ8T18FH/ARR-2026-4N6WM20TRJ8T18FH-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4N6WM20TRJ8T18FH` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave123v2
- **AIRR-RATING-1.4 Screening:** 7.35/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264n6wm20trj8t18fh.v1](https://n2t.net/ark:/77985/a1arr20264n6wm20trj8t18fh.v1)

## How to Cite

> Lluis Eriksson (2026). Community recovery after local pruning. AIRR.SCIENCE, ARR-2026-4N6WM20TRJ8T18FH (v1). https://airr.science/papers/ARR-2026-4N6WM20TRJ8T18FH/

```bibtex
@article{arr_2026_4n6wm20trj8t18fh,
  author  = {Lluis Eriksson},
  title   = {{Community recovery after local pruning}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4N6WM20TRJ8T18FH (v1)},
  url     = {https://airr.science/papers/ARR-2026-4N6WM20TRJ8T18FH/},
}
```

## Abstract

Each vertex of a sparse block model nominates a random subset of its incident edges. Only mutual nominations survive. Which rules preserve the ability to detect communities? For two symmetric groups we determine the optimal overlap from the surviving graph alone, after any fixed number of rounds. In one round with mean input degree c, signal and nomination count K, recovery is possible exactly when ^2 >c. We find both extremal rules at a fixed edge budget and the leading constant in the onset of optimal overlap. The proof uses permutations of hidden edge ends for the converse. For achievability we estimate how accurate a guessed labelling is on reserved edges and use the same edges to decode entire neighbourhoods.

## Full Text

AIRR.SCIENCE · ARR-2026-4N6WM20TRJ8T18FH v1 [Mathematics] 18 Dec 2026

Community recovery after local pruning
Lluis Eriksson
Abstract
Each vertex of a sparse block model nominates a random subset of its incident
edges. Only mutual nominations survive. Which rules preserve the ability to detect
communities? For two symmetric groups we determine the optimal overlap from
the surviving graph alone, after any fixed number of rounds. In one round with
mean input degree c, signal θ and nomination count K, recovery is possible exactly
when θ2 E[K(K − 1)] > c. We find both extremal rules at a fixed edge budget and
the leading constant in the onset of optimal overlap. The proof uses permutations
of hidden edge ends for the converse. For achievability we estimate how accurate
a guessed labelling is on reserved edges and use the same edges to decode entire
neighbourhoods.

1 Which deletions cost information?
In Problem 1.7 of the AIM workshop on block models, Nikhil Srivastava [1] asks which local
changes shift the detection threshold. Consider the binary model on n named vertices with
independent fair signs σi . Conditional on them, include each unordered pair independently
with probability
c
(1 + θσi σj ),
c > 0, |θ| ≤ 1.
n
Only the final graph H is observed, including its isolated vertices. The parameters and rules
P
are known and fixed as n grows. An estimate f ∈ {±1}n has overlap ov(f ) = |n−1 i fi σi |.
Weak recovery means achieving overlap bounded away from zero with probability tending
to one. The fraction correctly labelled after the better of the two global orientations is
(1 + ov(f ))/2.
One round. At degree d every vertex draws K ∈ {0, . . . , d} by the same prescribed law
for that degree and nominates a uniform subset of size K. Choices at distinct vertices are
independent given the input. Keep an edge exactly when both ends nominate it. Write
(k)2 = k(k − 1) and draw K by the rule at a Poisson input degree of mean c in the following
formula.
Theorem 1. Weak recovery after one round is possible exactly when
θ2 E(K)2 > c.

(1)

At and below equality every estimator has overlap tending to zero in probability, even given
every original degree and nomination count.

2 The complete accuracy curve
Use any fixed number J of rounds. All vertices use the same rule within a round. A
vertex may use its entire history of degrees and nomination counts when choosing its next
1


Lluis Eriksson

Community recovery after local pruning

count. Conditional on the past, all random choices are fresh and the subsets are uniform
among the current incident edges. There is no access to the signs. The following recursion
involves only one vertex. Start at D0 ∼ Poisson(c). At round j draw Kj by the rule from
that history and put
d = EDj−1 ,

m = EKj ,

Dj | (history, Kj ) ∼ Bin(Kj , m/d).

(2)

Once the mean vanishes, use zero thereafter. Set D = DJ , µ = ED, and, for µ > 0, define
N and b by
P(N = k − 1) = kP(D = k)/µ (k ≥ 1),

b = EN = E(D)2 /µ.

(3)

The root of T has D children. All other offspring counts have law N , independently. A
fair sign at the root broadcasts independently down edges, a child copying its parent
with probability (1 + θ)/2. Let Ar (a) be the optimal expected signed correlation for
estimating the root given the tree to depth r and the signs at depth r passed through
independent binary symmetric channels of correlation a. Equivalently it is the expected
absolute posterior mean. Put
A = lim Ar (1).
r→∞

The limit exists by degradation, since later data can be simulated from earlier data. For
µ = 0 set A = b = 0.
Theorem 2. For every such sequence of rules the optimal overlap is A. More precisely
every estimator satisfies P(ov(f ) > A + ε) → 0 for every ε > 0, even with the local histories
of all vertices. Some sequence of estimators using only H has ov(f ) → A in probability.
Moreover
A > 0 ⇐⇒ bθ2 > 1.
The existence proof enumerates assignments on a small set. It gives no polynomial time
guarantee. Sections 3 and 13 give sharp budget and onset results. The result concerns a
family of local deletions. Edge additions, arbitrary decisions using neighbouring degrees
and a growing number of rounds remain outside its scope.
Notation. Each letter has one meaning. The letters c, θ, J are the parameters and d, m
the means in (2), with a subscript for the round when needed. Signs are s, t. The matching
of ports is M. The bound L always truncates degrees or sizes, Λ is a degree law, and
ℓ(u, v) is the merging loss of Section 8. The letter a is a leaf correlation, p the colouring
probability, δ the marking probability, γ the list exponent and ν the number of splits.
Classes of vertices are Γ. The letter C is reserved for the onset constant of Section 13,
and c0 , c1 , c2 are auxiliary constants.

3 Thresholds at a fixed edge budget
From (2) the new mean degree is m2 /d. When m > 0 the new mean number of children
away from the root is
bnew =

(m/d)2 E(Kj )2
E(Kj )2
E(Dj−1 )2
=
≤
.
2
m /d
d
d

(4)
2


Lluis Eriksson

Community recovery after local pruning

The same formula for bnew gives zero for m = 0 and d > 0. This proves Theorem 1 from
Theorem 2. Equality of the branching means holds precisely when every vertex of current
degree at least two nominates all its edges, almost surely under the recursion. Thus any
fixed number of rounds deleting leaves preserves the branching mean. A strict drop from
an initial c > 1 changes the recovery region in |θ|, possibly making it empty.
Proposition 1. Fix the input degree law Λ of positive finite mean d and finite second
moment, and fix 0 < m < d. The smallest bnew is attained by capping the number of
nominations at one of two consecutive integers. The largest is attained by keeping all
nominations at high degrees and none at low degrees, randomizing at a single boundary
degree.
Proof. Let ∆ have law Λ. Choose an integer g with E min(∆, g) ≤ m ≤ E min(∆, g + 1)
and mix these caps to get mean m. For each value of ∆, both choices minimize (k)2 − 2gk
over integers k from zero to ∆, by taking differences. For the other extreme choose β so
that E[∆1{∆>β} ] ≤ m ≤ E[∆1{∆≥β} ]. Maximizers of k(k − β) may be taken to be zero
below β and ∆ above β, with either endpoint at equality. Add back the linear terms in
expectation and use (4). This proof allows any dependence of the counts on the permitted
history.
The same number of edges can give opposite answers. Take c = 4, m = 2, so
µ = 1. At |θ| = 3/4, nominating each edge end independently with probability 1/2 gives
b = 1 and failure. Nominating all or none by one fair coin per vertex gives b = 2 and
success. The two sharp limits for b are even farther apart. With ζ = exp(−4), the cap
boundaries are 2 and 3 and the degree boundary is 5. Directly,
bmin = 12 + 72 ζ,

bmax = 2 + 128
ζ.
3

4 Four designs with the same mean degree
16/9

Recovery

Caps
Independent ends
Vertex coin
High degrees

0

1

2

3 b

Figure 1. Four designs with limiting mean degree one. The line marks the strict
threshold for |θ| = 3/4. The extremal values multiplied by a million lie in (564104, 564105)
and (2781467, 2781468).

For example, the cap of two uses 2 − 6ζ nominations on average and contributes 2(1 − 5ζ)
ordered pairs. Each additional nomination up to the cap of three adds four pairs. At
3


Lluis Eriksson

Community recovery after local pruning

the upper extreme use E[∆1{∆>5} ] = 4P(∆ ≥ 5) and E[(∆)2 1{∆>5} ] = 16P(∆ ≥ 4) for
∆ ∼ Poisson(4). Each extra nomination in the mixture at degree five adds four pairs on
average. The enclosures in Figure 1 are recomputed in exact rational arithmetic by the
function poisson_bounds of Appendix A.
Context and sources. Every attribution below was checked against the cited document.
The retrieval record with document digests is in the accompanying file PRIORITY.md.
The problem is item 1.7 of the AIM problem list [1], in the section on new models and
algorithms. Its title is “Can local changes shift the threshold?”, it is attributed there to
Nikhil Srivastava, and its full text reads: “Let G ∼ SBM. Now let G be changed by local
rules. For what types of rules does this change the threshold?” The question is open
ended. We answer it for one family of rules and do not claim to settle it.
The binary threshold before deletion is classical. Impossibility at and below it is [2,
Theorem 2.1], and achievability is due to [3] and [4]. Janson [5, Theorem 3.5] treats site
percolation on a random multigraph with given degrees, a vertex of degree j being kept
with probability πj . With pj the limiting degree law, his criterion for a giant component
P
P
is j j(j − 1)πj pj > j jpj . Keeping a vertex means nominating all of its edges, so this
P
is (1) at θ = 1 for all or nothing rules, with E(K)2 = j j(j − 1)πj pj . We claim no
priority for this factor. Li, Levina and Zhu [6] study inference from edge nominations with
conditionally independent reporting. Our observation hides every unsuccessful nomination
and allows sampling without replacement.
Hopkins, Hua, Mohanty, Rajaraman and Steurer [7] posted the preprint arXiv 2611.25157
on 18 November 2026, one month before this manuscript. We retrieved it and confirmed
its title, authors and abstract. According to its abstract it gives, for all parameters above
the Kesten Stigum threshold, a nearly linear time algorithm whose accuracy is within
any ε of the information theoretic optimum while tolerating a small constant fraction
of adversarially corrupted edges, and it shows that belief propagation initialized at an
eigenvector of the nonbacktracking matrix is optimal without corruptions, which answers
Problem 4.2 of the same AIM list, due to Zdeborová. That work asks for accuracy close
to that of the original graph when the corruption budget is small. Our deletions are not
small, they are prescribed and random, and they change the information limit itself. We
make no use of [7] in any proof.
The tree theorem we rely on is that of Yu and Polyanskiy [8], restated with its hypotheses
in Section 8. They also derive the optimal accuracy of the original model [8, Theorem
38], following Mossel, Neeman and Sly [12]. Prior work near criticality is discussed after
Theorem 3.
The difficulty. The local tree suggests (1). Local convergence alone cannot bound
the information carried by the erased part of the graph or justify treating data withheld
from an estimator as fresh. We give two uses of exact symmetry. First we exchange
whole interiors of trees, so information about the erased part cannot improve the limiting
accuracy. Then we reserve a random matching. A single split lets us test every candidate
and use the same matching to reconstruct a small fraction of neighbourhoods. Repeating
the split covers the population.

4


Lluis Eriksson

Community recovery after local pruning

5 A pairing representation
Temporarily use independent Poisson multiplicities with means λij = c(1 + θσi σj )/n for
i < j, and independent loops of mean c(1 + θ)/(2n). A loop has two separate incident
ends, called ports. Number the ports uniformly at each vertex. Write M for the matching
of ports and Di0 for initial degrees.
Lemma 1. Given the signs, all local histories, the identities of ports nominated and
surviving in every round, and the final counts of edges of each unordered sign pair, the
final matching is uniform among the matchings of its surviving ports with these counts.
Proof. Given signs and initial degrees the relative mass of a matching is
Y

(1 + θsu sv ),

(5)

{u,v}∈M

where su is the sign at the vertex of port u. Indeed, multiplicities xij have i (Di0 )! divided
Q
Q
by i<j xij ! i 2xii xii ! distinct matchings in total. Dividing the Poisson probability by this
number gives (5) up to fixed factors.
Q

Keep all erased pairs fixed. Rewire the final ports among themselves. Throughout all
rounds these ports had positive nominations at both ends. Induction over the rounds
therefore gives the very same intermediate active sets, hence the same degree and count
histories at every vertex, and all nomination probabilities are unchanged. With all random
tapes fixed, this deterministic step is formalized in Lean for rules depending on the
entire record of earlier active sets, see hrewire_record in Appendix A. If the sign pair
counts agree, (5) is unchanged too. This bijection of completions proves the lemma,
including when some pair types have probability zero. The same argument applies at any
intermediate round by ignoring all subsequent decisions.
Transfer to the simple graph. All graph conclusions below hold with failure probability
tending to zero in the Poisson model. Conditional on any signs, simplicity has probability
P
bounded below uniformly, by the loop sum and i<j λ2ij = O(1). Given simplicity and
signs the edge probabilities are λij /(1 + λij ). On at most c0 n edges the likelihood ratio
of the target Bernoulli graph to this law is at most (1 + 2c/n)c0 n , since absent pairs
contribute at most one. Choose a fixed sufficiently large c0 by a binomial tail bound.
These comparisons are uniform in the signs, and subsequent rules agree on simple graphs.
They transfer even the converse for any sequence of estimators, extended arbitrarily to
other observations.

6 Local limits and surviving ports
Count each edge in both orientations, so that oriented edges correspond to ports. A
statement about empirical frequencies means convergence in probability, for every fixed
pattern. This section gives the complete proof of the local limit on which both directions
of Theorem 2 rest. The inductive hypothesis is parts (a), (b) and (c) of Lemma 2.
Records. After round j a vertex has a history
(D0 , K1 , D1 , . . . , Kj , Dj )
5


Lluis Eriksson

Community recovery after local pruning

of degrees and nomination counts. Its record is its sign together with its history. Let Hj
denote the history of the one vertex recursion (2), and put dj = EDj and mj = EKj , so
that dj = m2j /dj−1 and d0 = c. Let κj (k | h) be the probability that the rule of round j
gives count k after history h. Let Fj be the data of Lemma 1 after round j, namely all
signs, all records, the identities of the ports nominated and surviving in each round up to
j, and the numbers e++ , e+− , e−− of live edges of each unordered sign pair. Let Ls be the
set of live ports at vertices of sign s. Set
πst = (1 + θst)/4.

(6)

Sampling from a typed matching. By Lemma 1, given Fj the live matching is
uniform over the matchings of L+ ∪ L− with the prescribed three counts. We call such a
matching typed. The uniform law on typed matchings is invariant under every permutation
of L+ and every permutation of L− . Three exact consequences are used throughout.
(S1) A port u ∈ Ls has a partner of its own sign with probability 2ess /|Ls |, because
exactly 2ess of the exchangeable ports of Ls do.
(S2) Given that the partner of u has sign t, the partner is uniform on Lt \ {u}.
(S3) Given the pairs containing any specified ports, the remaining pairs form a uniform
typed matching of the remaining ports, with the correspondingly reduced counts.
For (S2) apply the permutations of Lt fixing u. For (S3) note that a uniform law restricted
to the matchings containing given pairs is uniform on the completions. An equivalent
description places independent uniform orderings of L+ and of L− into a fixed template of
slots. The first 2e++ slots of the first ordering are paired consecutively, as are the first 2e−−
slots of the second, and the remaining e+− slots of each are paired across in order. Each
typed matching has exactly e++ ! 2e++ e+− ! e−− ! 2e−− representations, by permuting edges
of each type and reversing equal sign pairs. The slot template is used for concentration in
Sections 9 and 10. Statements (S1) to (S3) and the representation count are confirmed by
exact enumeration in the accompanying tests, see Appendix A.
Lemma 2. Let j ≥ 0 and suppose dj > 0.
(a) For each sign s and each history pattern h, the fraction of vertices with record (s, h)
after round j tends in probability to 21 P(Hj = h).
(b) The number of live ports is (dj + oP (1))n. The fraction of live oriented edges leading
from sign s to sign t tends in probability to πst .
(c) For every k ≥ 1 and ε > 0 there is L such that n−1 i (Di0 )k 1{Di0 >L} ≤ ε with
probability tending to one. All later degrees and counts of a vertex are at most Di0 .
P

(d) At a uniform root the empirical law of the signed neighbourhoods of each fixed radius,
decorated by histories, in the graph after round j, converges in probability to that of
T with its broadcast, constructed from D = Dj . The root carries a fair sign and
an independent copy of Hj . Every further vertex receives, independently on arrival,
6


Lluis Eriksson

Community recovery after local pruning

a history h with probability Dj (h)P(Hj = h)/dj , that is the law biased by current
degree, and then has Dj (h) − 1 children. Neighbourhoods of two independent uniform
roots have independent limits. The same holds with independent marks on vertices
or edges, and when the root is the owner of a uniform live port, in which case the
root history also has the biased law and the designated port leads to no child.
If dj = 0, then (a) and (c) still hold and there are oP (n) live ports.
Proof. Typical data. A typical event for round j is an event determined by Fj on which
finitely many of the frequencies in (a) and (b) are within a given ε of their limits and
the truncated sum in (c), for a given k and L, is at most ε. The inductive hypothesis
says that each typical event has probability tending to one, when L is large enough for
(c). All estimates below are conditional on Fj and hold on a typical event with an error
ω(ε) + OL (1/n), where ω is a function tending to zero at zero which may change from line
to line. Letting n → ∞ and then ε → 0 gives the unconditional limits. We abbreviate
such errors as o(1).
Round zero. Given the signs, Di0 is a sum of independent Poisson variables, with the
loop counted twice, and its mean is at most 2c + 2c/n. Hence E[(Di0 )k 1{Di0 >L} ] tends to
zero as L → ∞ uniformly in n and in the signs, and Markov’s inequality gives (c). With
P
probability tending to one, | l̸=i σl | ≤ n2/3 for every i. On this event the mean of Di0
is c + O(n−1/3 ), so Di0 is within O(n−1/3 ) of Poisson(c) in total variation. For i ̸= i′ the
two degrees are functions of disjoint families of independent multiplicities, except for the
pair {i, i′ }, whose multiplicity is nonzero with probability at most 2c/n. Thus the joint
law of two degrees is within O(n−1/3 ) of the product law. Chebyshev’s inequality, applied
given the signs to the number of vertices of sign s and degree h, proves (a), as the sign
proportions tend to halves. Finally, with ns vertices of sign s, the three edge counts are
independent Poisson variables given the signs, with means
c(1 + θ)n2+
,
2n

c(1 + θ)n2−
,
2n

c(1 − θ)n+ n−
,
n

the loops being included in the outer two. Their variances equal their means, and the
oriented counts 2e++ , e+− , e+− , 2e−− are therefore (cπst + oP (1))n. This is (b) with d0 = c.
Induction, the nominations. Assume (a), (b), (c) after round j with dj > 0 and
condition on Fj . In round j + 1 each vertex draws its count from κj+1 at its own history
and nominates a uniform subset of its live ports. These choices are functions of Fj and of
fresh randomness, independent across vertices. They are therefore independent of the live
matching given Fj . Hence, after conditioning also on every nomination, the live matching
is still a uniform typed matching, and (S1) to (S3) remain available. By Chebyshev’s
inequality for independent indicators, the fraction of vertices with sign s, history h and
new count k is 12 P(Hj = h)κj+1 (k | h) + o(1) with conditional probability tending to one.
Let Ns ⊆ Ls be the set of nominated ports of sign s. Counts and current degrees are at
most Di0 , so (c) with k = 1 controls the patterns of original degree above L, and
mj+1
|Ns | =
+ oP (1) n,
2
(

)

dj
|Ls | =
+ oP (1) n.
2
(

)

(7)

7


Lluis Eriksson

Community recovery after local pruning

The right sides do not depend on s. This is the only place where the asymptotic
independence of histories and signs in (a) is used, and it is the reason why a partner
is nominated with the same limiting probability in either sign class. We add (7) to the
typical events.
Induction, one port. Fix u ∈ Ns . By (S1) and (S2) the conditional probability that the
partner of u has sign t and is nominated equals exactly
2ess |Ns | − 1
·
|Ls | |Ls | − 1

(

(t = s),

2ess |N−s |
1−
|Ls | |L−s |
)

(t = −s).

(8)

By (b) the first factors are 2πss + o(1) and 2πs,−s + o(1), since the ports of sign s are
half of all live ports up to oP (n). By (7) the second factors are mj+1 /dj + o(1). So the
partner has sign t with probability 2πst + o(1), and given either sign it is nominated with
probability mj+1 /dj + o(1). The partner’s sign, history and earlier counts influence this
only through the two ratios in (7).
Induction, several ports. Let u1 , . . . , uq be distinct live ports, chosen as a function of
Fj and the nominations. Reveal their pairs in this order. When the turn of ui comes,
either it has already appeared as the partner of an earlier port, or (S3) applies and (S1),
(S2) hold for the remaining typed matching, whose counts and class sizes differ from the
original ones by at most 2q. By (S2) the first alternative, and likewise the event that the
partner of ui is one of ui+1 , . . . , uq , has probability at most q/(mint |Lt | − 2q) at each step.
Consequently the joint law of the partner signs and of the indicators that the partners are
nominated is within o(1) + O(q 2 /n) in total variation of that of q independent draws from
the limit law of the previous paragraph.
Induction, the new histories. Take a vertex with history h and new count k, and let
u1 , . . . , uk be its nominated ports. Its new degree is the number of these ports whose
partner is nominated. By the previous paragraph its conditional law is within o(1) of
Bin(k, mj+1 /dj ), uniformly over the vertices of this pattern and whatever the sign. Hence
the conditional expectation of the fraction of vertices with sign s and history (h, k, l) after
round j + 1 is
1
P(Hj = h) κj+1 (k | h) P(Bin(k, mj+1 /dj ) = l) + o(1) = 12 P(Hj+1 = (h, k, l)) + o(1),
2

in agreement with (2). For two distinct vertices with given patterns, apply the previous
paragraph to the union of their nominated ports. Their new degrees are asymptotically
independent, so the conditional variance of the fraction is o(1), and Chebyshev’s inequality
proves (a) after round j + 1. Part (c) is unchanged.
Induction, the new pair counts. The number of oriented edges from sign s to sign t
surviving round j + 1 is the number of u ∈ Ns whose partner lies in Nt . By (8) and (7)
its conditional mean is
mj+1
mj+1
· 2πst ·
n + o(n) = πst dj+1 n + o(n).
2
dj
For two distinct ports of Ns the case q = 2 above shows that the covariance of the two
indicators is o(1) uniformly, so the conditional variance of the count is o(n2 ). Summing
over s, t, there are (dj+1 + oP (1))n live ports after round j + 1. If dj+1 > 0 we may divide,
8


Lluis Eriksson

Community recovery after local pruning

which gives (b). No degree truncation is needed here, since the statement concerns ports.
Lemma 1, applied to round j + 1, says that the new live matching is uniform typed given
Fj+1 , and the induction continues.
Vanishing mean. If mj+1 = 0 then (7) leaves oP (n) nominated ports and hence oP (n)
live ports, so all but oP (n) vertices have new degree zero. The argument for (a) applies
verbatim with the binomial replaced by zero. A vertex without live ports has all later
counts and degrees zero, which is the convention after (2). So (a) holds in every later
round, and (c) is unaffected.
Part (d). Fix the radius r and L ≥ 1 and condition on a typical Fj . Explore breadth
first from a uniform root vertex. Reveal the pairs of its live ports one at a time, then the
pairs of the other live ports of each vertex reached, down to depth r. Stop as soon as
a reached vertex has more than L live ports or more than L vertices have been reached.
By (a) the root has record (s, h) with probability 12 P(Hj = h) + o(1). Consider the
pair of a port at a reached vertex of sign s. At most L2 pairs have been revealed, so
by (S3), (S1) and (b), given everything revealed, the partner has sign t with probability
2πst + o(1) = (1 + θst)/2 + o(1). This is the broadcast transition, also when it equals zero.
By (S2) the partner is then uniform on the unrevealed ports of Lt . The vertices reached
before stopping own at most L2 live ports, so the partner belongs to one of them with
probability O(L2 /n). Otherwise its owner is a new vertex, with history h′ with probability
Dj (h′ )P(Hj = h′ )
Dj (h′ ) #{i : σi = t, history h′ }
+ O(L2 /n) =
+ o(1),
|Lt |
dj
by (a) and (7). Here Dj (h′ ) is the last degree in h′ . The limits sum to one over h′ , so this
convergence holds in total variation by finite truncation. The new vertex has Dj (h′ ) − 1
further live ports. By (3) this number has law N . Hence the stopped exploration converges
in total variation to the correspondingly stopped exploration of T with its broadcast and
decorations. In particular loops, multiple edges and cycles within the explored ball have
vanishing probability. The tree T is locally finite, so the probability that it is stopped
before depth r tends to zero as L → ∞. This gives convergence of the probability that
the decorated ball of a uniform root equals any fixed pattern.
For two independent uniform roots, run the second exploration after the first. The
second root avoids the at most L + 1 vertices already reached with probability 1 − O(L/n),
and the same estimates hold given the first exploration, because at most 2L2 pairs are
revealed in all. So the joint probabilities of two patterns converge to the products, the
variance of each empirical frequency is o(1), and Chebyshev’s inequality gives convergence
in probability of the empirical law. Marks that are independent of the graph and of
each other multiply all these probabilities by fixed factors. If the root is the owner of a
uniform live port, then by (a), (b) and (c) it has sign s and history h with probability
1
D (h)P(Hj = h)/dj + o(1). Reveal the pair of the designated port last, or not at all. The
2 j
exploration of the other Dj (h) − 1 ports is as before.

7 An upper bound by exchanging interiors
Give the estimator the local records, even the numbered port data of Lemma 1, and the
final matching and its sign counts. No erased partner identities are given. We show for
9


Lluis Eriksson

Community recovery after local pruning

fixed r ≥ 1 that
ov(f ) ≤ Ar (1) + oP (1).

(9)

The case µ = 0 is treated first.
Vanishing mean. Suppose µ = 0. Since dj = m2j /dj−1 , this happens exactly when
mj = 0 in some round, whether the last or an intermediate one, and the argument is the
same in both cases. Then A = 0, and we must show that ov(f ) = oP (1) for every estimator
that sees H and all records, and even the numbered port data. By the last statement of
Lemma 2, all but oP (n) vertices are isolated in H, and part (a) holds after the final round.
Fix L. For each of the finitely many histories h of original degree at most L, let Γh be
the set of vertices of history h which are isolated in H. Reveal all signs outside Γh and the
number of positive signs inside. We claim that, given these data, H, all records and the
estimator’s coins, every arrangement of the signs inside Γh is equally likely. Let i, i′ ∈ Γh .
In each round a vertex with d live ports and count k, of which e survive, has d − k ports
which it declines and k − e nominated ports which are rejected by the partner. So equal
histories give the same number of ports with each possible port record, and neither vertex
has a live port at the end. Choose a bijection between the ports of i and of i′ which
preserves port records. Now exchange the names i and i′ in the entire configuration of
signs, port matching and nominations, ports being renamed by the bijection. The model is
invariant under renaming vertices, since the signs are independent and fair, the multiplicity
law depends only on the signs, the port numbering is uniform and all vertices use the
same rules. So the renamed configuration has the same probability. It has the same graph
H, because both vertices are isolated in H. It has the same vertex records and the same
numbered port records, because the histories agree and the bijection preserves port records.
It differs from the original exactly by the exchange of the signs of i and i′ . Transpositions
generate all arrangements, which proves the claim. It holds at |θ| = 1 as well, since no
weight was divided.
P

Let s̄h be the average sign in Γh . By the claim, given the data above the sum i∈Γh fi σi
P
has conditional mean s̄h i∈Γh fi and conditional variance at most 2|Γh |, by sampling
without replacement. Therefore
X
1X
|Γh | 1
S
fi σi ≤
|s̄h |
+ #{i : i ∈
/ h Γh } + oP (1).
n i
n
n
h

By Lemma 2(a) each Γh of positive limiting frequency contains asymptotically equal
numbers of both signs, so s̄h → 0 in probability, and a class of vanishing frequency
contributes at most its frequency. The middle term counts vertices which are not isolated,
a fraction oP (1), or of original degree above L, a fraction which is small for large L by
Lemma 2(c). Let n → ∞ and then L → ∞. This proves the upper bound of Theorem 2
when µ = 0. We assume µ > 0 in the rest of the section, so that every dj is positive and
Lemma 2 applies in full after each round.
Choosing separate interiors. Attach independent continuous uniform priorities to
vertices. Consider roots whose radius 2r ball is a tree of size at most L and whose original
degrees throughout that ball are at most L. Select such a root if its priority is least in
its ball. Write wi for the ball size. The selection probability for an eligible root is 1/wi .
10


Lluis Eriksson

Community recovery after local pruning

Two selected roots are at distance greater than 2r, so even their closed radius r balls are
disjoint.
Conditioning. Group selected roots by the rooted shape out to 2r, the degree and count
histories there, and the signs at distance r. Each group is a class Γ. Order the children by
auxiliary independent random orderings and record the ordered shape. This specifies how
to match interiors. These are finitely many classes. The interior means distances strictly
less than r.
Reveal all signs off the selected interiors and the multiset of interior sign words in each
class. Given these data, graph, records, priorities, orderings and independent estimator
coins, every assignment of the words within classes is equiprobable. To see this, permute
the words. Counts of each sign among vertices of each original degree and history are
preserved. The initial sign prior and all Poisson normalization factors are unchanged,
as are all nomination factors. The product of visible edge factors is unchanged because
every edge touching an interior lies in its radius r tree and boundary signs agree under
the identification.
For erased edges, match the ports of each moved vertex to the corresponding ports at
its destination by their local records of nomination and survival. These multiplicities agree.
Indeed an erased port was nominated and survived until its last round, when it was either
declined by its owner or nominated and rejected by its partner. With d live ports, count k
and e survivors in that round there are d − k ports of the first kind and k − e of the second,
so the history specifies both numbers. Transport the hidden pairs along this bijection while
keeping visible pairs in place. Every erased pair still disappears in exactly its prescribed
round, and its two signs travel with it. This invertible map preserves (5) even at |θ| = 1.
Fixing the numbered records thus causes no obstruction. The conditioning on the class
partition is respected because no boundary sign moves and class data elsewhere use no
interior signs.
Averaging. In a class Γ with root sign average s̄, the sum of the fi σi over its roots
P
has conditional mean s̄ fi and variance at most 2|Γ| by sampling without replacement.
This also covers arbitrary bounded real predictions in [−1, 1]. Consequently the absolute
selected sum, weighted by wi and divided by n, is at most
X
1 X
wΓ
σi + oP (1).
n classes Γ
i∈Γ

By Lemma 2(d), in the limit each positive frequency class has root mean equal to the
broadcast posterior mean given the depth r signs and shape. All further geometry and
marks are independent of the broadcast given the tree. The factor wΓ cancels the selection
probability. Thus the limit on the right is at most Ar (1).
The selected signed sum differs from the eligible signed sum by oP (n) before division by
n, since conditional on graph, estimator and signs the weighted indicators are unbiased
and independent beyond distance 4r. The proportion of pairs within 4r tends to zero by
tightness of a uniform root ball. Here the estimator does not see the auxiliary priorities.
Finally the fraction ineligible becomes negligible as L → ∞ by Lemma 2(c) and (d). This
proves (9) and then the upper bound in Theorem 2.
11


Lluis Eriksson

Community recovery after local pruning

8 Binary experiments on the tree
We give details both for the threshold case and for later use near it. In what follows
accuracy denotes signed correlation with the true sign, with the orientation fixed by the
observed leaves. For a fair sign with a symmetric observation let X denote its posterior
mean, with symmetric unconditional law. Its law given sign s is tilted by 1 + sX. Two
observations independent given the sign, with posterior means X, Y , therefore have joint
density 1 + XY relative to their product law. Their combined posterior mean is
X +Y
.
1 + XY
Null outcomes are omitted. Passing through one edge multiplies the child message by θ.
Under the product law, fix u = X 2 , v = Y 2 and average over the two independent signs of
the messages with the joint tilt. The combined second moment is u + v − ℓ(u, v) where
ℓ(u, v) = uv

2−u−v
,
1 − uv

uv ≤ ℓ(u, v) ≤ 2uv.

(10)

Use ℓ(1, 1) = 1. Subtraction gives the bounds from (1−u)(1−v) ≥ 0 and u(1−v)+v(1−u) ≥
0.
Let qj be the unconditional second moment of the posterior at height j on the ordinary
tree with offspring N also at its root, using exact leaves. Set F = E(N )2 and ρ = bθ2 .
Sequential merging at a vertex gives
ρqj − F θ4 qj2 ≤ qj+1 ≤ ρqj − P(N ≥ 2)θ4 qj2 .

(11)

Indeed, after i children the moment is at most iθ2 qj . The upper bound on loss in (10)
sums to the first correction, and just the first pair gives the second.
By degradation qj decreases. Below ρ = 1 it tends to zero, and at equality the upper
bound forces the same conclusion unless N = 1 almost surely. That exception would
require the positive degrees to be exactly two. It is excluded in the proof of Lemma 3
below. Above one, the moments stay positive by looking at just one surviving path of
length j when one exists. If they tended to zero the lower bound in (11) would eventually
make them increase. The root with law D gives the same positivity criterion, by using
one child for a lower bound and summing the child moments for an upper bound. For
|X| ≤ 1 the first absolute and second moments vanish together.
Robust reconstruction. We use one external theorem, due to Yu and Polyanskiy [8].
We first restate it with its hypotheses, in the numbering of the second arXiv version, and
then verify each hypothesis for the trees and leaf observations to which we apply it.
Their setting is as follows [8, Section I]. A tree is generated recursively, every vertex, the
root included, having an independent number of children with a fixed degree distribution
Pd on the nonnegative integers. No moment or regularity condition is placed on Pd . A
fair bit at the root is broadcast along edges which flip it independently with crossover
probability δYP ∈ [0, 1]. In our notation θ = 1 − 2δYP , so both signs of θ and both
endpoints are included. The observer sees the tree to depth r and, for each vertex at depth
r, the output of an identical binary input memoryless symmetric channel applied to its
12


Lluis Eriksson

Community recovery after local pruning

bit, independently. The channel is represented by the law µ0 of its log likelihood ratio
given input zero, a probability measure on (−∞, +∞] which is symmetric in their sense
[8, Equation (1)]. It is called trivial when it is the point mass at zero, that is when the
channel has zero capacity. Write Q for the belief propagation operator of [8, Equation (2)]
without survey. Then Qr µ0 is the law of the root log likelihood ratio given root bit zero.
Theorem ([8, Theorem 4 and Theorem 34]). Fix any Pd and δYP ∈ [0, 1] such that either
P(d = 1) < 1 or δYP ∈ (0, 1). Then for every nontrivial symmetric µ0 the laws Qr µ0
converge weakly on (−∞, +∞], as r → ∞, to one and the same limit µ∗ . This limit is the
largest fixed point of Q in the degradation order, and it is also the limit for exact leaves,
for which µ0 is the point mass at +∞.
Thus there are exactly three hypotheses. The offspring law is arbitrary but common
to all vertices. The leaf channel is binary input, memoryless, symmetric, identical at all
leaves and of positive capacity. The pair of offspring law and signal avoids the exceptional
line where every vertex has one child and |θ| = 1.
Lemma 3. Let P be either the law of N in (3) with µ > 0, or the law of N ′ given by
N ′ | N ∼ Bin(N, 1 − p) with 0 < p < 1. Let the leaves be observed through a binary
symmetric channel of correlation a ∈ (0, 1], or through an erasure channel revealing
each leaf sign independently with probability δ ∈ (0, 1]. Let the root have an arbitrary
offspring law R on the nonnegative integers, all other vertices having law P . Then for
every θ ∈ [−1, 1] the optimal expected signed correlation at the root from depth r converges,
as r → ∞, to a limit which does not depend on the leaf channel. In particular
lim Ar (a) = A

r→∞

(0 < a ≤ 1).

(12)

Proof. Offspring law. Both N and N ′ are laws on the nonnegative integers, used at every
vertex of the ordinary tree. Although the cited theorem needs no moments, we record that
EN k ≤ ED0k+1 /µ < ∞ for every k, because D ≤ D0 in the recursion, and that N ′ ≤ N .
Exceptional line. We show P(N = 1) < 1 and P(N ′ = 1) < 1, for every θ. By (3), N = 1
almost surely would mean that D takes only the values zero and two. But P(D = 1) > 0.
Indeed this holds for the Poisson input. A round with mj = dj−1 nominates every port
almost surely and changes nothing. A round with 0 < mj < dj−1 has P(Kj = k) > 0 for
some k ≥ 1, and then P(Dj = 1) ≥ P(Kj = k) k (mj /dj−1 )(1 − mj /dj−1 )k−1 > 0 by (2).
For N ′ , note P(N ′ = 0) = EpN > 0.
Leaf channels. A binary symmetric channel of correlation a flips its input with probability
(1 − a)/2. Its log likelihood ratio law has atoms at ± log((1 + a)/(1 − a)) with masses
(1 ± a)/2, and is the point mass at +∞ when a = 1. The erasure channel has mass δ
at +∞ and mass 1 − δ at zero. Both are binary input, memoryless and symmetric, and
are nontrivial exactly when a > 0, respectively δ > 0. The same representation of the
erasure channel is used in [8, Theorem 38]. In both of our uses the same channel acts
independently at every leaf.
A different root law. The cited theorem takes the root law equal to P . Apply it to the
subtrees of the children of the root. Given the root bit, these are independent ordinary
trees of depth r − 1, so their log likelihood ratios have law µ(r−1) = Qr−1 µ0 after the
13


Lluis Eriksson

Community recovery after local pruning

symmetrization of [8, Section I A], and µ(r−1) → µ∗ weakly. Given that the root has k
children and bit zero, its log likelihood ratio is, as in [8, Equation (2)],
Φk (R1 , . . . , Rk ; Z1 , . . . , Zk ) =

k
X

Zu F (Ru ),

(

)

F (x) = 2 tanh−1 θ tanh(x/2) ,

u=1

with independent Ru ∼ µ(r−1) and independent signs Zu of mean θ. For |θ| < 1 the
function F is bounded and continuous on (−∞, +∞]. For θ = 1 it is the identity and
Zu = 1. For θ = −1 we have Zu F (Ru ) = Ru . In every case the summands take values
in (−∞, +∞] and depend continuously on Ru for each fixed value of Zu , and addition is
continuous on (−∞, +∞]k . Product measures of weakly convergent laws converge weakly,
so by the continuous mapping theorem the law of the root log likelihood ratio given k
children converges weakly to the image of (µ∗ )⊗k , whatever the nontrivial µ0 .
Accuracy. The posterior mean of the root sign is tanh of half the log likelihood ratio.
By symmetry of the experiment the law of its absolute value is the same given either root
bit. So the optimal correlation given k children is the integral of the bounded continuous
function x 7→ | tanh(x/2)| on (−∞, +∞], with value one at +∞, against the law above. It
converges for each k. Averaging over k with weights R(k) and using bounded convergence,
the correlation converges to a limit determined by µ∗ , R and θ alone. Taking R equal to
the law of D, P the law of N and the two leaf channels a and 1 gives (12).
We use Lemma 3 twice. The first use is (12), with root law D, offspring N and binary
symmetric leaves. The second, in Section 9, has root and offspring law N ′ and compares
erased leaves with exact leaves. Negative θ needs no separate treatment. For |θ| = 1
there is also an elementary argument. On survival of a supercritical tree the generation
sizes tend to infinity, and the majority of the corrected noisy signs succeeds. Indeed the
branching process has the usual extinction or escape alternative, by repeated visits to a
bounded positive size giving a fixed chance of extinction if P(N = 0) > 0, and otherwise
by monotone growth. On extinction both experiments lose all information.
Next step. Assume henceforth ρ > 1. We first produce a list with a good prediction
at a random edge end, then identify such a prediction from the data. A second use of
Lemma 3 turns it into the optimal accuracy at a random vertex. The distinction between
these two sampling laws matters, for example when many vertices are isolated.

9 Testing a list on reserved edges
Independently colour each final edge blue with probability p ∈ (0, 1) small enough that
(1 − p)ρ > 1. Call all other edges training edges. A blue port is one incident to a blue
edge. For a labelling f in [−1, 1]n , let f¯ and Rf be the averages over blue ports of f and
f σ, respectively, evaluated at their owner vertices. Only f¯ is observable. For ordered blue
edges write
Q(f, g) = average fi gj ,
V (f, g) = (Q(f, g) − f¯ḡ)/θ.
(i,j) blue

An empty average is zero. There are (pµ + oP (1))n blue ports.

14


Lluis Eriksson

Community recovery after local pruning

Lemma 4. Fix η > 0. For any list of at most exp(γn) predictions based on the training
graph, blue degrees and independent randomness, with γ > 0 sufficiently small, with
probability tending to one
|V (f, g) − Rf Rg | ≤ η
simultaneously for all pairs on the list.
Proof. Condition on all variables of Lemma 1, except for any matching information beyond
the sign counts, then on training pairs, blue port sets, blue sign pair counts and list
randomness. Blue matching remains uniform with those counts, by (S3) of Section 6, and
we represent it by the slot template described there. The empirical oriented proportions
of blue pairs tend to (6) by random colouring. On these typical data, for any fixed f, g let
fs , gs be their blue port averages within sign s. Conditional expectation of Q is
X

πst fs gt + o(1) = f¯ḡ + θRf Rg + o(1)

s,t

uniformly over bounded labels. Equal sign sampling without replacement costs O(1/n),
and each sign has limiting share one half.
A transposition in either slot permutation changes at most two pairs. Thus it changes
Q by O(1/n). Revealing permutations entry by entry gives a martingale with increments
bounded by this same bound, by transposing the two possible choices in all completions.
Azuma’s inequality gives failure probability at most 2 exp(−cη n) for one comparison on
typical data. Take 2γ < cη and use a union bound. The typical data event is taken once,
outside that bound.
Making the list. Mark vertices independently with probability δ > 0. Enumerate all
assignments of signs on marked vertices, aborting with a default output above 2δn marks.
Each assignment gives one prediction f . At each vertex use the sign of the tree posterior
mean based only on the training tree to depth l and assigned marks at exactly depth l.
Use zero for ties, impossible assignments or a failed tree exploration. Tree exploration
throughout exposes all incident edges of vertices at depths strictly below the requested
depth, ignoring any remaining connections between boundary vertices. The formula given
the tree uses only θ. Marking and a guess of every mark in the graph are all that the
construction needs.
For the assignment of the actual signs, the limiting blue port correlation is the expected
absolute posterior mean on an ordinary tree with offspring
N ′ | N ∼ Bin(N, 1 − p)
and leaf signs erased independently with probability 1 − δ. Indeed a uniform blue port
uses a vertex with degree biased by D, and removes its designated edge from training.
Every remaining edge independently enters training with probability 1 − p. Arrivals on
training edges see the same law. This follows from the last statement of Lemma 2(d),
with a uniform live port distinguished, by degree truncation and independent colouring.
The empirical convergence also holds with the independent marks. The event of abort has
probability tending to zero.
15


Lluis Eriksson

Community recovery after local pruning

Write B for the ordinary infinite depth accuracy with law N ′ and exact leaves. It is
positive by (11), applied to N ′ , whose mean is (1 − p)b and for which (1 − p)ρ > 1. Fix
once and for all a = B/16. For arbitrarily small fixed δ, Lemma 3 for the law N ′ at every
vertex and the erasure channel with parameter δ permits taking l large enough to give true
assignment correlation exceeding 3B/4 in the limit. In particular with high probability
some f has Rf > B/2, while the list size is at most exp(2δn log 2). One can choose δ last
among the parameters controlling the required concentration rates, since those bounds
hold for arbitrary fixed lists conditional on the training data.
Selection q
and calibration. Take a maximizer of V (f, f ), breaking ties in a fixed order.
b
With R = max(0, V (f, f )), for sufficiently small η Lemma 4 gives
|Rf | ≥ B/3,

b ≥ B/3,
R

b − |R || ≤ 3η/B.
|R
f

b setting all scores to zero on R
b < B/3. Thus
For each vertex define zi = a(fi − f¯)/R,
b by |R |. The
|zi | ≤ 1. In the proof multiply by the unknown sign of Rf and replace R
f
resulting ideal scores are
zi∗ = a(fi − f¯)/Rf .
(13)

10 Decoding on the same edges
A uniform blue port of sign s has average ideal score sa + o(1), uniformly for |Rf | ≥ B/3.
Indeed fs − f¯ = sRf + o(1) since the sign proportions tend to halves. We now use the blue
matching again. The estimate must remain valid after selecting f with this very matching.
Interior degrees 2, 3, 3
Six reserved edges
Four boundary scores
Figure 2. The displayed tree contributes with weight 1/p6 . A child reached on a blue
edge needs only its two further edges to be blue. Edges beyond the boundary may enter
training.

Fix a depth r ≥ 1 and a bound L ≥ 1 on the number of exposed edges. Call a root
eligible if exploration in H to depth r gives a tree T with e(T ) ≤ L. Test it in this split
only if all exposed edges are blue. For such a tree let ΨT (z) be the following bounded
real output. Give each boundary vertex an independent random sign of mean zi , use the
optimal tree decision for leaf observations of correlation a, and average that decision over
these auxiliary signs. Use zero at ties. This is a fixed odd function, with
|ΨT (z) − ΨT (z ′ )| ≤ L max |zi − zi′ |
i

by coupling the sign draws. For a fixed T , let A(T, a) be the true accuracy of that decision
in the broadcast experiment. Define
Ar,L = E[1{e(Tr )≤L} A(Tr , a)],

Ui (z) = 1{i tested} p−e(Ti ) ΨTi (z).
16


Lluis Eriksson

Community recovery after local pruning

Here Tr is the truncated random tree. Untested roots always contribute zero. A tested
root with no boundary signs also contributes zero.
Lemma 5. For fixed r, L and tolerance ξ > 0, if the list exponent γ is sufficiently small,
then with probability tending to one, simultaneously for list members with |Rf | ≥ B/3,
n−1

X

σi Ui (z ∗ ) − Ar,L ≤ ξ.

(14)

i

Proof. Use exactly the conditioning of Lemma 4. In particular Rf and all zi∗ are now fixed
for each list member. We compute the conditional expectation before using concentration.
Write ϱk = P(D = k). Empirically, the fraction of vertices of sign s, degree k, and all
incident edges blue tends to ϱk pk /2. This follows by Lemma 2 and independent colouring.
In the blue port pool of sign s, the share at such vertices tends to
kϱk pk−1 /µ,

k ≥ 1.

(15)

These frequencies, for k ≤ L + 1, are included in the typical data event. We can also
require the sum of squared degrees to be O(n).
Start at a uniform root and explore a tested tree by exposing the blue template. For
an interior root of degree k use the vertex frequencies above. Each new arrival has the
limiting sign transition 2πst and a uniform blue port within that sign. At interior arrivals
use (15), since no training edge may touch the interior. At the boundary make no degree
restriction. Drawing an auxiliary sign from the ideal score there gives conditional mean
sa + o(1) in sign class s. This is precisely where a vertex average in place of a port average
would give an incorrect channel.
For clarity, these draws can be replaced by independent draws conditional on the parent
signs with error o(1) for the bounded exploration. At any step only O(L) slots have been
exposed. Transition probabilities differ from their limiting ones by o(1) in total variation,
including at a zero transition. Uniform sampling from a sign pool loses O(L/n) in omitting
P
used ports. The probability of repeated owners in bounded samples is OL ( i Di2 /n2 ),
with Di now denoting final degrees. For the root and previous interior vertices the degree
bound also suffices. One may order children by fresh uniform permutations. The decision
is invariant under their order. All errors are uniform in the bounded score arrays, since
sampling without replacement controls the whole port identity.
Thus each tree shape and its broadcast law receive the additional factor
pkroot

Y

pkv −1 = pe(T ) .

v interior, v̸=root

Boundary signs after the auxiliary draws have the prescribed noise. Summing the finitely
many shapes cancels the extra factor against the weight in Ui and gives conditional mean
Ar,L + o(1).
For concentration, transposing two slots changes two pairs at most. A test or its output
can change only if the exploration in the old or the new matching is a tested tree touching
a changed pair as an exposed edge. In that tree some changed endpoint is interior, and
the path back to the root uses only interior vertices, of degree at most L. Thus at most
17


Lluis Eriksson

Community recovery after local pruning

8 rj=0 Lj roots can be affected, even when a boundary degree is large. Each term is
bounded by p−L . The permutation martingale argument now gives an exponential tail
with rate depending on the fixed parameters and ξ, independently of training depth. A
union bound over the list proves (14).
P

11 Putting the splits in a common orientation
Use ν independent colourings of the same H, where ν is fixed for now. Denote the selected
predictions by f j , their blue port correlations by Rj , and their observable calibrated scores
by z j . By (14), oddness and calibration, simultaneously for these splits,
(sgn Rj ) n−1

X

σi Uij (z j ) ≥ Ar,L − ξ − c1 η

(16)

i

with probability tending to one, where c1 depends only on B, L and p. Superscripts on U
specify the split. Crucially, (14) was applied to the entire training list before selection.
An observable relative sign. Use edges blue in both split 1 and split j to compute
V (f 1 , f j ), centring both averages on that intersection. Use its sign sj and put s1 = 1.
Take positive sign at any zero. With probability tending to one,
sj = (sgn R1 )(sgn Rj ) for all j.

(17)

Indeed condition as in Lemma 4, now revealing all pairs outside the intersection with
both colours, the remaining ports and the sign counts in the intersection. Both training
lists are fixed given the auxiliary coins. Every remaining matching with those counts
is equally likely, with asymptotic proportions (6) and p2 µn + oP (n) ports. The proof of
Lemma 4 applies to all cross comparisons. Also, for each selected prediction separately, its
correlation on the intersection differs from its own blue correlation by oP (1). Conditional
on the full graph, signs and its own split and coins, the other colouring independently
subsamples its blue edges. Bounded sums over the two ends per edge concentrate. Selection
in each split uses only that split, before alignment. Taking η < B 2 /20 proves (17).
Restoring the vertex measure. Form
Ūi = ν −1

ν
X

sj Uij (z j ).

j=1

Clip to [−1, 1] and output independent signs with the clipped means. Conditional on
H, for any eligible vertex the magnitude of Ūi is bounded by p−e times the fraction
of its tests passed, with e = e(Ti ). This bound has mean one andqvariance at most
p−L /ν. Consequently the expected average clipping cost is at most p−L /ν. For fixed
ν the average of these upper excesses concentrates about its conditional expectation.
Conditional covariances vanish for disjoint explored edge sets, and a vanishing fraction
of pairs are within 2r by Lemma 2(d). Ineligible vertices have zero cost. Rounding adds
oP (1) to signed average error by conditional variance.
Given any target error choose p and a as above, then r by (12), then L by tightness and
ν for the clipping cost. Choose ξ, η sufficiently small and the list exponent small enough
18


Lluis Eriksson

Community recovery after local pruning

for all three uses of concentration. Finally take δ and then l as in Section 9. All are fixed
as n tends to infinity. Equations (16) and (17) give the required lower bound on absolute
overlap. A diagonal sequence as target error tends to zero finishes Theorem 2. Random
coins can be fixed separately for each n by averaging failure probabilities.
Repeated splitting lets the decoder decline every test with a training edge incident to
its intended interior. This avoids any assumption that the boundary labels produced by a
graph algorithm are conditionally independent given their true signs.

12 The cost of pruning leaves
A rule can preserve the entire threshold while changing the accuracy at every signal above
it. For one round, the rules with the original branching mean have just one relevant
parameter, the probability α that a vertex of degree one declines its edge. Let A0 denote
the overlap before pruning.
Proposition 2. If every vertex of degree at least two nominates every edge, then
A = (1 − αce−c |θ|)A0 .
Proof. Couple the limiting rooted tree to the original Poisson tree by carrying out the
rule there and keeping the root component. This gives the correct law by the finite radius
limit applied before and after the operation, since the decision at an edge uses only the
degrees and independent coins. Alternatively a child nominates its parent with probability
1 − αe−c and the conditional child degree law is the original arrival law tilted by that
nomination probability given its degree. The broadcast is unaffected on the remaining
tree.
For a fixed realized tree, optimal accuracy from exact generation r decreases in r and
has a limit. Suppose the root does not decline an incident edge. Every original path
of length r + 1 from the root retains its first r edges. Thus on the full fixed geometry
with fixed coins, generation r in the pruned tree can simulate the original generation
r + 1 by extending the broadcast, and is itself available from the original generation
r. Knowledge of the full geometry does not change the posterior calculation on any of
these truncated trees, since the erased branches have unobserved signs. The two limiting
accuracies therefore agree on this event.
If the root declines its sole edge, its new accuracy is zero. Its old limiting accuracy
averaged over the child subtree is |θ|A0 , by the single edge update and the original Poisson
offspring law. The event has probability αce−c and is independent of that subtree. Bounded
convergence and Theorem 2 finish the proof.
Consequently, when c > 1 and the rule is independent of the signal, preserving the
original recovery region and preserving the full accuracy curve are different requirements.
For a single round the latter forces the original graph to be left intact almost surely. This
follows from (4), the strict threshold, and Proposition 2.

19


Lluis Eriksson

Community recovery after local pruning

13 The sharp onset of recovery
Fix the rules independently of the signal, and fix c with b > 1. Let Zj be generation size
on the ordinary tree with offspring N . Put
D
1X
W0 =
Wi ,
b i=1

j

W = lim Zj /b ,
j

s

C=

q
2 b
√ E W0 ,
π F

where the Wi are independent copies of W , independent of D. The ordinary normalized
sizes are a martingale bounded in second moment, since the expected squared increments
are Var(N )b−j−2 from generation j. Thus the limit exists almost surely and in mean
square, with expectation one. In particular 0 < C < ∞.
Theorem 3. As ρ = bθ2 decreases to one from above, the limiting optimal overlap satisfies
√
A ∼ C ρ − 1.
(18)
For exact leaves at depth h, if h → ∞ and h(ρ − 1) → t ∈ R, then
√

s

h Ah (1) −→ C

t
1 − e−t

(19)

with the quotient interpreted as one at zero.
Equation (19) describes a tree experiment. In (18) the graph limit is taken before the
signal approaches criticality.
Relation to known results near criticality. We state precisely what is and is not new
in Theorem 3. For the regular tree in which every vertex has d children, the behaviour near
the threshold is known. Gu, Roozbehani and Polyanskiy [10] studied the error probability
and the mutual information near criticality on that tree and stated conjectures for their
decay. Yu and Polyanskiy [9, Theorem 1] proved that for any nonzero symmetric fixed
√
point the log likelihood ratio divided by τ , where τ is the distance of the crossover
probability below its critical value, is asymptotically centred Gaussian with variance
√
16 d d
2
σ =
,
d−1
with convergence of all moments. Their abstract describes this as a strengthening of a
result of Jain, Koehler, Liu and Mossel [11]. The authors and title of [9] were confirmed
from the publisher’s record of the digital object identifier, and its content from the text.
Theorem 3 agrees with this. On the regular tree N = D = d, so b = d, F = d(d − 1)
and W = W0 √
= 1. Then q∞ ∼ b2 (ρ − 1)/F = d(ρ − 1)/(d − 1). With θ = d−1/2 + 2τ one
has ρ − 1 = 4 d τ + 4dτ 2 , and a log likelihood ratio
twice the posterior
√ is asymptotically
2
mean, so its variance is asymptotically 4q∞ ∼ 16d d τ /(d − 1) = σ τ . Hence for regular
trees (18) and the Gaussian limit (21) are contained in [9], and we claim nothing new
there. The identity of the two constants is also checked exactly, see Appendix A.
What we have not found in the literature is the Galton Watson case. The differences
are as follows.
20


Lluis Eriksson

Community recovery after local pruning

√
(i) The limit law is not Gaussian. By (21) it is the scale mixture G W0 , where W0 is
built from the martingale limit of the branching process. The constant C carries the
√
√
factor E W0 , which is strictly less than EW0 unless W0 is constant.
(ii) The root law√
D differs from the offspring law N and enters through W0 and through
the factor b/ F .
(iii) Formula (19) gives the finite depth window, which is not addressed in [9].
2
For the unpruned block model D and N are
q both√Poisson
√ of mean c, so b = c, F = c ,
W0 has the law of W , and (18) reads A ∼ 2/π E W cθ2 − 1. The works [12] and [8,
Theorem 38] identify the optimal accuracy of that model with a functional of the dominant
fixed point, but give no expansion of it at the threshold. We searched for near critical
expansions of broadcasting on random trees and of the optimal overlap in the block model,
and found none. Since this special case could well be known to specialists, we state the
novelty claim for Theorem 3 only as follows: an expansion valid for arbitrary offspring
and root laws arising from pruning, with the mixing variable identified, together with its
finite depth window. The theorem is not needed for Theorems 1 and 2.

Uniform moment estimates. Use the ordinary tree of Section 8. Write Xj for the
posterior mean, vj = EXj4 and qj = EXj2 . Include j = ∞ for supercritical signals, using
the limiting posterior law. Indeed the conditional expectation of the root given the full
tree and all signs from level j onward equals the depth j posterior, so bounded reverse
martingale convergence applies. The recursion extends by continuity for |θ| < 1 and
truncation in the offspring count.
Work near |θ| = b−1/2 with θ2 ≤ u∗ < 1. Uniformly as j → ∞ and ρ → 1, qj → 0, by
monotonicity in depth and continuity at every fixed depth, followed by (11) at criticality.
The ratio qj+1 /qj tends to one by (11). We claim
vj = O(qj2 ),

qj+1 = ρqj − F θ4 qj2 + O(qj3 ).

(20)

For squared reliabilities u, v as in (10), the conditional fourth moment after merging, less
u2 + v 2 , is
[

6 − 12(u + v) + 6(u2 + v 2 ) + 18uv

]

uv
[
].
(1 − uv)3 − 4uv(u + v) − 3uv(u2 + v 2 ) + (uv)2 (u2 + v 2 )
√
√
√
This follows by averaging ( u ± v)4 /(1 ± uv)3 . Its absolute value is at most a constant
times uv when the new child has v ≤ u∗ . For i children of a vertex, denote the intermediate
second and fourth moments by Qi , Vi , and set s = θ2 qj . The same product measure as in
(10) gives
0 ≤ is − Qi ≤ i(i − 1)s2 ,
Vi ≤ iθ4 vj + O(i2 s2 ).
2
Average the latter at i = N . In the recurrence for vj+1 /qj+1
the multiplier of vj /qj2 tends
to 1/b < 1 and the additive term is bounded. This proves the first assertion by geometric
summation starting at a sufficiently large fixed depth, where qj is bounded below locally.
At infinity take limits.

21


Lluis Eriksson

Community recovery after local pruning

Finally 0 ≤ 2uv − ℓ(u, v) ≤ uv(u + v)/(1 − u∗ ). The expected loss on adding child i + 1
differs from 2sQi by O(sVi + Qi θ4 vj ). Replacing Qi by is makes the total error in that
step O((i + i2 )qj3 ). Sum and average using EN 3 < ∞ to obtain (20). All required degree
moments follow from D ≤ D0 .
Solving for the scale. At infinity the positive fixed point gives q∞ ∼ b2 (ρ − 1)/F . At
finite depth invert (20) to get
−1
qj+1
= ρ−1 qj−1 + F/b2 + O(qj ).

When h(ρ − 1) → t, all geometric weights ρ−j for j ≤ h are bounded. The sum of the
errors is o(h) by uniform smallness beyond a large fixed depth. The initial fixed segment
R
costs O(1). The geometric sum divided by h tends to 01 e−tx dx, giving the claimed scale
for qh .
The law at the root. Let Yh be the posterior mean with root degree D. In either limit,
with h = ∞ for (18), we show
q
√
Yh / qh =⇒ G W0

(21)

for an independent standard normal G. Fix k ≥ 1 and condition on the top k levels of
tree geometry. If Ξk vertices occur at depth k, their descendant messages given their signs
are independent with the respective tilted ordinary laws at height h − k. Replacing them
√
by independent unconditional copies costs at most Ξk qh−k /2 in total variation, by the
density 1 + sX. At infinite height use h − k = ∞.
For this fixed finite shape, the composition of posterior updates is smooth near zero,
√
with linear part θk times the sum of those messages. The remainder divided by qh tends
to zero in probability by tightness of each standardized input and qh−k /qh → 1. Hence for
each fixed Fourier argument u, the characteristic function differs by o(1) from
[

(

)
−k/2 Ξk

E φh−k ub

]

,

√
where φj is the characteristic function of Xj / qj . Symmetry removes the sign of θ.
Bounded convergence removes the shape conditioning, using the unit second moment for
continuity in the argument.
By (20), |φj (v) − exp(−v 2 /2)| ≤ c2 v 4 for the depths in question. Replacing the power
by exp(−u2 Ξk /(2bk )) costs at most c2 u4 b−2k EΞk = Ou (b−k ). Now Ξk /bk → W0 almost
surely. Taking k large after the first limit proves (21).
Finally EYh2 ≤ µθ2 qh−1 by (10). Thus the firstqabsolute moments in (21) converge by
uniform integrability. The expectation of |G| is 2/π, so substitution of the two scales
proves Theorem 3.
□

14 Finite checks and limits of the method
The decisive probabilistic step is the passage from blue port accuracy to vertex accuracy.
The following finite checks separate three of its ingredients. All arithmetic here is rational,
and every number in this section is reproduced by the code listed in Appendix A.
22


Lluis Eriksson

Community recovery after local pruning

Uniformity. Take ten labelled ports at vertices of degrees (3, 2, 2, 3), in that order,
numbered from zero. Give the vertices signs (+, −, +, −) and the same sign pairs weight
seven and opposite pairs weight one. Withhold ports 2 and 9 in round one, then drop
every residual leaf. Among all 945 matchings, 720 lose edges in both rounds and retain an
edge. Group by both surviving port sets and the final unordered sign pair counts. There
are 195 groups, 35 allowing several final matchings, with a largest support of 72. Within
each group the total weights of completions agree for every compatible final matching.
The calculation also runs with zero weights, checking equality of unnormalized masses. It
is the function pairing_audit.
Tree decisions. On a complete binary tree with θ = 3/4 and leaf channel a = 1/2, the
expected absolute posterior means at depths zero through three are
1
,
2

3
,
8

1647
,
4096

223704801
.
536870912

Computing both likelihoods of each leaf word gives the same values as merging distributions.
Noisy leaf accuracy need not be monotone in depth. The monotonicity used for (11)
concerns exact leaves.
Moments. The cleared second and fourth moment identities in Section 8 and Section 13
were checked on an eleven by eleven rational grid in the two unsigned messages. Each
polynomial has degree at most ten in each variable after cancellation of the elementary
denominators. The identities follow also by interpolation. The grid check is part of the
function certificate, using merge and fourth.
The accompanying Lean file proves 31 deterministic and algebraic statements about
rewiring, weight permutations, the finite budget inequalities and cleared identities.
Appendix A lists every statement, the toolchain, the file digests and the replay procedure,
and the files are attached to this PDF. The probabilistic proof and its limiting arguments
are on paper and are not formalized. An efficient method attaining the full curve for
arbitrary nomination laws remains an interesting question.

Notes on the literature
Mossel, Neeman and Sly [12, Section 5] use an initial partition outside a neighbourhood,
an alignment step and robust tree reconstruction to obtain optimal recovery in the original
model at large signal. Yu and Polyanskiy [8, Section IV] supply the general binary tree
theorem, restated in Section 8, and its application to optimal accuracy. Kanade, Mossel
and Schramm [13] study sparse revealed labels. We use guessed labels only to form a list.
The argument here replaces independence of edge observations by the uniformity of a
conditional matching. This permits testing the list and decoding a neighbourhood using
the same reserved pairs, including for rules that erase a positive fraction of the available
information.

A Formal and computational artifacts
This appendix makes the machine checked part of the paper auditable. It lists the
files, the toolchain, every Lean statement and the scope of each check. The archive
23


Lluis Eriksson

Community recovery after local pruning

Wave123Checks.zip is embedded in this PDF as a file attachment and is also distributed
next to it. Its SHA256 digest is
05e688604f234b53f87675848632185a46475d1cb6d1412e5734c947c2462765

The archive contains the following files, with their SHA256 digests.
File

SHA256

Pruning.lean
Audit.lean
verify.py
test_pruning.py
certificate.json
axioms.txt

11187f640d7f4dd36a96c5af9b4bc7a10da8d6864d61ab1ba5ea656fe011f21d
8b29fbced473045e6462c82888e881a9e0887d6a2a8d4205c6b81d08634e30e7
2393922fdbfd0d1c4f10b1f6637ea93f2192b2e2efa5ffe32d2c95d18f17ad12
92287b3f5acccf38365635aac44885e1663909cc1145f88931fcd4725a006575
88fcc913a23e3d98885c33fc48b352c84643ec4de152f4d90f55562eb1bf1448
138bc659decf7b358e8cb623adfa5359d9ca45d398e333adde5dec1d3a5ed81d

It also contains the Lake project file, the Lake manifest with an empty package list, the
toolchain file and a replay script replay.sh.
Toolchain. The Lean files are checked by Lean 4.36.0, commit 611c117bfaf7, with
Lake 5.0.0, as pinned by the toolchain file leanprover/lean4:v4.36.0. The only import
is the core library Init. There is no dependency on Mathlib or on any other package.
The Python files need Python 3.12 with pytest and use only integers and the standard
fractions module.
How to replay. Extract the archive and run replay.sh. It runs the exact verifier,
the tests with warnings as errors, a clean Lake build with warnings as errors, and then
compiles Audit.lean, which prints the axioms used by each of the 31 theorems. The
output must equal axioms.txt. No theorem uses sorryAx. The only axioms reported are
propext and Quot.sound, both standard, and five theorems use none.
Lean statements. All statements are in the namespace Pruning. Ports form an
arbitrary type P , the matching is a function f : P → P , an active set is a predicate A on
P , and a rule decides from the current active set, or from the entire list of earlier active sets,
whether a port is nominated. One round is step f r A (i) ⇐⇒ A(i) ∧ r(A, i) ∧ r(A, f (i)),
and run iterates rounds over a list of rules. The relation Rewire f g S says that for every
port i either g(i) = f (i) or both i and g(i) lie in S. We write pairs(k) = k 2 − k. The
statements, in mathematical notation, are these.
survives_before If i is active after the rounds rs started from A, then A(i).
partner_survives If f (f (i)) = i for all i and A is closed under f , then so is the active set after
any list of rounds.
step_invariance If Rewire f g S where S is the final active set of the rounds r, rs under f ,
then the first round gives the same active set under f and under g.
rewire_history Under the same hypothesis the lists of all intermediate active sets under f and
under g are equal.
rewire_survivors Under the same hypothesis the final active sets are equal.

24


Lluis Eriksson

Community recovery after local pruning

hsurvives_before and likewise hstep_invariance, hrewire_record and hrewire_survivors.
These are the first, third, fourth and fifth statements above for rules which may depend on
the entire list of earlier active sets. With the random tapes fixed, the degree and count
history of every vertex is a function of that list. This is the deterministic content of the
rewiring step in Lemma 1 for history dependent counts.
port_classes If k + x = d and e + y = k then x + y + e = d. This is the bookkeeping of declined
and rejected ports used in Section 7.
regular_constant For every natural r, 4(r2 )2 · 4r · (r2 − 1) = 16r2 · r · r2 (r2 − 1). This is the
comparison with [9] after Theorem 3, with d = r2 , cleared of denominators.
weight_perm, common_completion The product of a list of naturals is invariant under
permutation, also after appending a common list. This is the invariance of (5).
pair_diff pairs(d) − pairs(k) = (d − k)(d + k − 1) for integers.
loss, no_loss If 0 ≤ k ≤ d then pairs(k) ≤ pairs(d), with equality exactly when k = d or
d ≤ 1. This is (4) and its equality case.
low_line, high_line The two pointwise inequalities in the proof of Proposition 1: a cap at g or
g + 1 minimizes pairs(k) − 2gk over k ≤ d, and all or nothing at boundary β maximizes
pairs(k) − (β − 1)k over 0 ≤ k ≤ d.
sum_line, budget_extrema Summation of these inequalities over a finite list of rows, and the
resulting two extremal properties at equal total budget. This is Proposition 1 for finitely
supported empirical laws.
thin_ratio, thin_test, no_threshold_gain Cancellation of the common factor m2 in (4), in
cleared form: for m > 0, t m2 d < s F m2 if and only if td < sF , and monotonicity in F .
score, align, calibrate The identity behind V (f, g) in Section 9, cleared of denominators,
the sign consequence used for (17), and the centring identity for (13).
exposure_count A product of powers pk over a list of counts equals p to their sum. This is the
factor pe(T ) in Lemma 5.
merge_split, merge_defect, merge_bounds The two bounds uv ≤ ℓ(u, v) ≤ 2uv of (10) for
u = x/d, v = y/d with integers 0 ≤ x, y ≤ d, cleared of denominators.
equal_mean_opposite 9 · 1 < 16 < 9 · 2, the example of Section 3.

Scope of the formal part. The Lean development proves deterministic and algebraic
statements only. It contains no probability theory. Lemma 1 as a statement about laws,
Lemma 2, the exchange of interiors, Lemma 3, the concentration arguments and all limits
are proved on paper in this manuscript and are not formalized. The finite list and integer
statements above do not by themselves imply any of the theorems.
Exact computations. The file verify.py recomputes certificate.json in rational
arithmetic and refuses to run if its own syntax tree contains a floating literal, a true
division or a forbidden name. Its functions correspond to the text as follows.
poisson_bounds The enclosures of exp(−4) and of the two extremal values in Figure 1.
budget Proposition 1 by enumeration of all 5400 allocations for the degrees (2, 2, 3, 4, 4, 5).
25


Lluis Eriksson

Community recovery after local pruning

pairing_audit The uniformity check of Section 14, returning the numbers 945, 720, 195,
35 and 72.
slot_audit Statements (S1) and (S2) and the exact form of (8), on all 540 typed
matchings of four and six ports with counts (1, 2, 2).
binary_branch The four exact tree values of Section 14.
merge, fourth The identities (10) and the fourth moment polynomial on the grid of 121
rational points.
thin The recursion (2) and formula (4) on a three round example.
regular_audit The comparison with [9] for d = 4, 9, 16, 25.
The file test_pruning.py contains 115 test cases which recompute these quantities by
independent enumeration. Among them are the slot template count of Section 6, statement
(S3), the port record count of Section 7, and two round rewiring with adaptive rules.

References
[1] N. Srivastava. Can local changes shift the threshold? Connecting communities via the block
model, AIM, San Jose, May 2017. Problem 1.7 of the AIM problem list, section 1, retrieved
18 December 2026.
[2] E. Mossel, J. Neeman and A. Sly. Reconstruction and estimation in the planted partition
model. Probab. Theory Related Fields 162 (2015). arXiv 1202.1499.
[3] E. Mossel, J. Neeman and A. Sly. A proof of the block model threshold conjecture.
Combinatorica 38 (2018). arXiv 1311.4115.
[4] L. Massoulié. Community detection thresholds and the weak Ramanujan property. arXiv
1311.3085.
[5] S. Janson. On percolation in random graphs with given vertex degrees. Electron. J. Probab.
14 (2009). arXiv 0804.1656.
[6] T. Li, E. Levina and J. Zhu. Community models for networks observed through edge
nominations. arXiv 2008.03652.
[7] S. B. Hopkins, Y. Hua, S. Mohanty, A. Rajaraman and D. Steurer. Optimal robust community
detection. Preprint, 18 November 2026. arXiv 2611.25157, version 1.
[8] Q. Yu and Y. Polyanskiy. Ising model on locally tree like graphs. Uniqueness of solutions to
cavity equations. IEEE Trans. Inform. Theory 70 (2024), no. 3, pages 1913 to 1938. Theorem
numbers refer to arXiv 2211.15242v2.
[9] Q. Yu and Y. Polyanskiy. Broadcasting on trees near criticality. Perturbation theory.
2021 IEEE International Symposium on Information Theory, pages 2101 to 2106. doi
10.1109/ISIT45174.2021.9517800.
[10] Y. Gu, H. Roozbehani and Y. Polyanskiy. Broadcasting on trees near criticality. 2020 IEEE
International Symposium on Information Theory. arXiv 2005.07801.

26


Lluis Eriksson

Community recovery after local pruning

[11] V. Jain, F. Koehler, J. Liu and E. Mossel. Accuracy memory tradeoffs and phase transitions
in belief propagation. Conference on Learning Theory, 2019. arXiv 1905.10031.
[12] E. Mossel, J. Neeman and A. Sly. Belief propagation, robust reconstruction and optimal
recovery of block models. Ann. Appl. Probab. 26 (2016). arXiv 1309.1380.
[13] V. Kanade, E. Mossel and T. Schramm. Global and local information in clustering labeled
block models. arXiv 1404.6325.

27

# How long must an optimal sequence be? Periods and complexity for forbidden differences

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7XV8HP5ZJA9J3AP8/](https://airr.science/papers/ARR-2026-7XV8HP5ZJA9J3AP8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7XV8HP5ZJA9J3AP8/ARR-2026-7XV8HP5ZJA9J3AP8-v1.pdf](https://airr.science/papers/ARR-2026-7XV8HP5ZJA9J3AP8/ARR-2026-7XV8HP5ZJA9J3AP8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7XV8HP5ZJA9J3AP8` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave122v2
- **AIRR-RATING-1.4 Screening:** 7.55/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267xv8hp5zja9j3ap8.v1](https://n2t.net/ark:/77985/a1arr20267xv8hp5zja9j3ap8.v1)

## How to Cite

> Lluis Eriksson (2026). How long must an optimal sequence be? Periods and complexity for forbidden differences. AIRR.SCIENCE, ARR-2026-7XV8HP5ZJA9J3AP8 (v1). https://airr.science/papers/ARR-2026-7XV8HP5ZJA9J3AP8/

```bibtex
@article{arr_2026_7xv8hp5zja9j3ap8,
  author  = {Lluis Eriksson},
  title   = {{How long must an optimal sequence be? Periods and complexity for forbidden differences}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7XV8HP5ZJA9J3AP8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7XV8HP5ZJA9J3AP8/},
}
```

## Abstract

9pt For a finite set S of forbidden differences, a densest sequence of integers avoiding S can be chosen periodic, with period at most exponential in S. We show that this is sharp in the exponent: there are sets with a fixed number of elements for which both the least optimal period and the reduced denominator of the optimal density are exponential in S. We prove that deciding whether the optimal density reaches a fixed threshold is complete for polynomial space when distances are written in unary and for exponential space when they are written in binary, and we derive the same classification for the fractional chromatic number of integer distance graphs. For decidable infinite S we characterize the possible optimal densities and classify the existence of an infinite avoiding sequence. All proofs are given in full; the accompanying exact computations and the small Lean file are described in Section~ repro together with their precise and limited scope.

## Full Text

AIRR.SCIENCE · ARR-2026-7XV8HP5ZJA9J3AP8 v1 [Mathematics] 19 Dec 2026

ADDITIVE COMBINATORICS

/

COMPUTATIONAL COMPLEXITY

How long must an optimal sequence be?
Periods and complexity for forbidden differences
Lluis Eriksson
For a finite set S of forbidden differences, a densest sequence of integers avoiding S can be
chosen periodic, with period at most exponential in max S. We show that this is sharp
in the exponent: there are sets with a fixed number of elements for which both the least
optimal period and the reduced denominator of the optimal density are exponential in
max S. We prove that deciding whether the optimal density reaches a fixed threshold is
complete for polynomial space when distances are written in unary and for exponential
space when they are written in binary, and we derive the same classification for the
fractional chromatic number of integer distance graphs. For decidable infinite S we
characterize the possible optimal densities and classify the existence of an infinite avoiding
sequence. All proofs are given in full; the accompanying exact computations and the small
Lean file are described in Section 11 together with their precise and limited scope.

1 Problem, definitions and results
Daphne Liu’s problem Forbidden separation [10] reads: given a forbidden set S of
nonnegative integers, find an infinite sequence such that the difference of any two of
its numbers is not in S, and determine the density of the sequence. We take the terms
distinct and increasing, so that 0 ∈ S is irrelevant, and we ask for the greatest possible
density. For S ⊆ Z>0 put
|A ∩ [0, n)|
µ(S) = sup lim sup
,
n
n→∞
A
the supremum over all A ⊆ N (with 0 ∈ N) such that a − b ∈
/ S for all a, b ∈ A. Such A
are called avoiding. This is the classical Motzkin density [3].
Definition 1. Let P ≥ 1. A set B ⊆ Z is P periodic if B + P = B. It is avoiding if no
difference of two of its elements lies in S, and its density is |B ∩ [0, P )|/P . It is an optimal
periodic set for S if it is avoiding and its density equals µ(S). The least optimal period of
S is
π(S) = min{P ≥ 1 : some P periodic set B ⊆ Z is optimal for S}.
If B is avoiding and P periodic, then B ∩ N is avoiding with natural density |B ∩ [0, P )|/P ,
so the density of B is at most µ(S). For finite S optimal periodic sets exist (Section 2), so
π(S) is defined. If B is P periodic and optimal then µ(S) = |B ∩ [0, P )|/P , so the reduced
denominator of µ(S) divides P ; in particular it is at most π(S).
Section 3 attaches to every number q ≥ 2 of states two constants Dq and Lq = 8Dq .
Theorem 1 uses q = 18.
Theorem 1. Let W ≥ 4 be a power of two and put D = D18 = 286436, L = L18 = 2291488
and T = W 2W . There is an explicit set SW of exactly 6870659 positive integers with
max SW = W L + D such that
T
(in lowest terms),
π(SW ) = 3(LT + 1).
µ(SW ) =
LT + 1
1


Lluis Eriksson

Forbidden differences

For W = 4 this gives π(SW ) = 439965699 and for W = 8 it gives 14078902275. Since
gcd(T, LT + 1) = 1, the reduced denominator is LT + 1 and the extra factor three in
π(SW ) is forced.
Theorem 2. Consider inputs consisting of a finite list S of positive integers and a rational
u in binary. Deciding µ(S) ≥ u is PSPACE complete when the elements of S are written
in unary and EXPSPACE complete when they are written in binary, under polynomial
time many to one reductions. Both hardness assertions hold with one fixed u > 0 and on
instances satisfying µ(S) ≤ u. In the binary case they hold on instances with a bounded
number of elements.
Further results: Corollary 3 (exponential least period at the fixed density 1/L36 with a
bounded number of distances), Corollary 2 (fractional chromatic number), Theorem 3
(possible values of µ for decidable S) and Theorem 4 (existence of an infinite avoiding
sequence). Corollary 1 below states the consequence of Theorem 1 for all s.

Relation to earlier work and what is new
Periodic attainment and upper bounds. For finite S the density µ(S) is attained by a
periodic set whose period is bounded in terms of S. This is due to Cantor and Gordon [3,
Theorem 5], as recalled by Candela, Chamizo and Córdoba [2, Section 5], who extend it to
G × Z for finite abelian G. Carraher, Galvin, Hartke, Radcliffe and Stolee [4, Theorem 2]
prove the explicit bound s2s for the period, where s = max S. The argument of Section 2,
which is a version of theirs with a window advancing one position at a time, gives 2s . These
results give π(S) ≤ 2s and the same bound for the reduced denominator. We include the
proof, so nothing below depends on the cited statements.
Exact values and lower bounds. Exact values of µ(S) are known for |S| ≤ 2 and for
many structured families. The survey in [4, Section 3] collects them, stated there as
Theorems 8 to 13 in terms of the independence ratio, which equals µ(S). In every exactly
solved family listed there the density is given by a closed formula whose denominator is
at most linear in s. We found no earlier lower bound on π(S) or on the denominator of
µ(S) that is superpolynomial in s. Theorem 1 shows that the upper bound 2s is sharp in
the exponent, up to a constant factor, even for a fixed number of forbidden differences.
Abrams, Landau, Landau, Pommersheim, Propp and Russell [1] study a finer order on
periodic packings than density. Our lower bound concerns every optimal periodic set,
whatever tie breaking is used.
Complexity. Carraher et al. [4] give a finite state method that computes µ(S) for finite
S in time exponential in s; Section 2 turns this into the upper bounds of Theorem 2. We
found no earlier hardness result for µ(S), for the independence ratio of integer distance
graphs, or for their fractional chromatic number. Our reduction is related in spirit to the
completeness of corridor tiling for polynomial and exponential space [15]. The difference
is that we must realize a two dimensional computation inside a single sequence of integers
in which only pairwise distances are constrained. Sections 3 to 7 build that encoding, and
Section 8 gives the full simulation.
Infinite sets. For arbitrary S, the formula µ(S) = lim f (n)/n in terms of finite intervals
is due to Ruzsa [13]; see also Pandey [11] and Dean, Havard, Hawkins, Heard, Lott and
Rice [6, Theorem 2.1]. Theorem 3 has the same form as the characterization of entropies
of multidimensional shifts of finite type by Hochman and Meyerovitch [8], namely the
2


Lluis Eriksson

Forbidden differences

nonnegative reals approximable from above. The setting and the proof here are different
and elementary. Theorem 4 is an analogue of the Σ11 completeness of the recurring domino
problem [7] and rests on the classical normal form for Σ11 sets [12, 5].
New in this paper. To the best of our search, the following are new: Theorem 1 and
Corollaries 1 and 3, the completeness results in Theorem 2 and Corollary 2, Theorem 3 and
Theorem 4. The problem appears in an AIM problem list [10]. The list does not record a
solution status, and none of the open questions here are attributed to the proposer.

2 What the finite graph gives
Let S be finite and s = max(S ∪ {0}). Use the binary words of length s in which no two
ones are at a distance in S as vertices. From a vertex v, appending a bit β gives an edge
to the vertex obtained by deleting the first bit of vβ, provided vβ has no two ones at
a forbidden distance; the edge has weight β. For s = 0 there is one vertex, the empty
word, with loops of weight 0 and 1. Every closed walk of length ℓ and weight N gives an ℓ
periodic avoiding set B ⊆ Z with |B ∩ [0, ℓ)| = N , because each difference in S is at most
s and is therefore seen inside one window of length s + 1, even across the join. Conversely,
an avoiding A ⊆ N read from position −s with zeros in front is a walk. A walk of length
n splits into simple cycles and a path of length less than 2s , so
|A ∩ [0, n)| ≤ λn + 2s ,

(1)

where λ is the largest mean weight of a simple cycle. A simple cycle has length at most 2s .
Hence µ(S) = λ, attained by a periodic set with period at most 2s .
Corollary 1. Let Π(s) and ∆(s) be the largest values of π(S) and of the reduced
denominator of µ(S) over all S ⊆ [1, s]. Then ∆(s) ≤ Π(s) ≤ 2s for all s, and
log2 ∆(s) > (s − D)/(2L) for all s ≥ 4L + D, already for sets with 6870659 elements. So
both log2 Π(s) and log2 ∆(s) are of exact order s.
Proof. The upper bound is the preceding paragraph together with the remark after
Definition 1. For the lower bound take the largest power of two W ≥ 4 with W L + D ≤ s,
which exists for s ≥ 4L + D. Maximality gives 2W L + D > s, so W > (s − D)/(2L), and
Theorem 1 gives a set SW ⊆ [1, s] with reduced denominator LW 2W + 1 > 2W .
Upper bounds in Theorem 2. Given S and u = a/b, a nondeterministic machine
guesses a start vertex, a length ℓ ≤ 2s and a closed walk of that length step by step,
keeping the current window, a step counter and the weight N , and accepts if bN ≥ aℓ. By
the previous paragraph this happens exactly when µ(S) ≥ u. The space is O(s) plus the
size of the input. For unary input s is at most the input length, and for binary input s
is at most exponential in it. Savitch’s theorem [14] gives deterministic polynomial and
exponential space respectively.
Fractional chromatic number. The integer distance graph G(Z, S) has vertex set
Z and an edge between x and y when |x − y| ∈ S. For a finite graph H, the fractional
chromatic number χf (H) is the least total weight of a nonnegative weighting of the
independent sets of H under which every vertex is covered with weight at least one. For
an infinite graph we use the usual extension χf (G) = supF χf (G[F ]) over finite vertex sets
F . For finite S the identity χf (G(Z, S)) = 1/µ(S) is known; it is stated as [4, Theorem 1],
where it is attributed to Lih, Liu and Zhu [9]. Since the proof is short we include it.
3


Lluis Eriksson

Forbidden differences

Corollary 2. For finite S ⊆ Z>0 we have χf (G(Z, S)) = 1/µ(S). Consequently, for
rationals t > 0 the problem of deciding χf (G(Z, S)) ≤ t is PSPACE complete for unary
and EXPSPACE complete for binary distances, with hardness for one fixed t on instances
satisfying χf (G(Z, S)) ≥ t.
Proof. Let f (n) be the largest size of an avoiding subset of [0, n). Avoiding subsets of
[0, n) are exactly the independent sets of G(Z, S) inside [0, n). Note µ(S) ≥ 1/(s + 1) > 0,
by the multiples of s + 1.
Upper bound. Let B be an optimal P periodic set and N = |B ∩ [0, P )|, so N/P =
µ(S) > 0. The translates B + i for 0 ≤ i < P are independent sets, and an integer z lies
in B + i exactly when z − i ∈ B; as i runs over a complete residue system modulo P this
happens for exactly N values of i. For any finite F , weight 1/N on each set (B + i) ∩ F
covers every vertex of F with weight exactly one, so χf (G[F ]) ≤ P/N = 1/µ(S).
Lower bound. For any finite graph H with m vertices, summing the covering inequalities
P
over the vertices gives m ≤ α(H) I wI , so χf (H) ≥ m/α(H). For F = [0, n) this gives
χf ≥ n/f (n). By (1), f (n) ≤ µ(S)n + 2s , hence χf (G(Z, S)) ≥ n/(µ(S)n + 2s ) for every
n, and letting n → ∞ gives χf (G(Z, S)) ≥ 1/µ(S).
Since t > 0, χf (G(Z, S)) ≤ t holds exactly when µ(S) ≥ 1/t, and the reduction is the
identity on S with t = 1/u computed in polynomial time. Theorem 2 transfers, with
t = Lq for the fixed q of Section 8 and the promise µ(S) ≤ 1/Lq becoming χf ≥ Lq .
Plan. Sections 3 and 4 encode words by gaps. Sections 5 and 6 prove Theorem 1.
Section 7 forces exactly one marker per row and proves Corollary 3. Section 8 proves the
hardness in Theorem 2. Sections 9 and 10 treat infinite S, and Section 11 describes the
accompanying computations.

3 Writing a word into gaps
Fix q ≥ 2, the number of states, numbered 0, . . . , q − 1. A letter x = (i, a) consists of a
phase i ∈ Z/3Z, represented by 0, 1, 2, and a state a. Define
(t0 , t1 , t2 ) = (0, 1, 4),

Pq (i, a) = 4(ti + 13aq i ),

Dq = Pq (2, q − 1) + 4,

Lq = 8Dq .

In Sections 3 to 4 we fix q and write P, D, L. Then 0 ≤ P (x) ≤ D − 4 and P (x) ≡ 0
(mod 4) for every letter. For q = 18 one gets D18 = 286436 and L18 = 2291488, and for
q = 36 one gets D36 = 2358740 and L36 = 18869920.
A gap code is given by a relation H on states, a charge b(a) ∈ {0, 1} for each state, a
finite set H of long offsets h ≥ 4 with 3 ∤ h, and for each h ∈ H a relation Rh on states.
A legal word is a finite or infinite sequence of letters (ik , ak ) with ik+1 = ik + 1, with
(ak , ak+1 ) ∈ H, and with (ak , ak+h ) ∈ Rh whenever both positions exist and h ∈ H. A cell
condition on letters is imposed by deleting from H every pair whose first or second state
violates it. The gap of the step from x = (i, a) to y = (i + 1, a′ ) is
g = L + P (y) − P (x) + b(a).

(2)

Over h consecutive steps the differences telescope, so the sum of the gaps is hL + P (last) −
P (first) + e, where e is the total charge of the first h letters.

4


Lluis Eriksson

Forbidden differences

The forbidden set. The set S consists of the integers in the following pairwise disjoint
closed intervals, except the listed exceptions. In the row for h the exceptions are the
numbers
hL + P (i + h, a′ ) − P (i, a) + e
(3)
for all phases i, all pairs (a, a′ ) as indicated and all e as indicated. Integers outside the
intervals are not forbidden.
h
1
2
3
h∈H

interval

pairs (a, a′ )

charges e

[1, L + 4D]
(a, a′ ) ∈ H
[2L − 2D, 2L + 2D] all
[3L − 3D, 3L + 3D] all
[hL − D, hL + D]
(a, a′ ) ∈ Rh

b(a)
0, 1, 2
0, 1, 2, 3
0, 1

Since L = 8D the intervals are disjoint: L + 4D < 2L − 2D, 2L + 2D < 3L − 3D,
3L + 3D < 4L − D and hL + D < (h + 1)L − D. Every exception in a row lies strictly
inside its interval, because |P (y) − P (x)| ≤ D − 4. Call a gap of an avoiding set short if it
is at most L + 4D and long otherwise. Every short gap is an exception of the first row, so
it has the form (2) for some letters with (a, a′ ) ∈ H, and it differs from L by less than D.

4 Why the gaps have a consistent reading
Lemma 1. Let g1 , . . . , gn be consecutive short gaps of an avoiding set.
(a) Each gk determines a unique step (i, a) → (i + 1, a′ ) with gk given by (2).
(b) If n ≥ 2, either the steps of g1 , . . . , gn form a path, that is, each step ends at the
letter where the next one starts, or the steps of gn , . . . , g1 in this order form a path.
Exactly one of these holds. The same holds for a doubly infinite sequence of short
gaps.
(c) Read the gaps in the direction given by (b), and let x0 , x1 , . . . be the letters of the
path. If h ∈ H and the letters x0 , . . . , xh−1 have total charge at most one, then the
states of x0 and xh satisfy Rh .
Proof. Write δi = ti+1 − ti , so (δ0 , δ1 , δ2 ) = (1, 3, −4), and note δ0 + δ1 + δ2 = 0.
(a) Since L and all values of P are divisible by four, g ≡ b(a) (mod 4) gives the charge.
Then (g − L − b(a))/4 = δi + 13(a′ q i+1 − aq i ), where exponents are read modulo three.
Modulo 13 this is δi , and 1, 3, −4 are distinct modulo 13, so i is determined. The remaining
number a′ q i+1 − aq i determines a and a′ : if c0 + c1 q + c2 q 2 = 0 with all |cj | < q, then q | c0
forces c0 = 0, and then c1 = c2 = 0 in the same way. We call this the radix argument.
(b) First take two consecutive gaps with steps from phases i and j. Their sum is the
difference of two members of the set and lies in (2L − 2D, 2L + 2D), so it is an exception of
the row h = 2, say with phase k and charge e. Reducing modulo four gives e = b + b′ ≤ 2
for the two charges, so e is the true total charge. Removing 2L + e, dividing by four and
reducing modulo 13 gives
δi + δj ≡ tk+2 − tk = −δk+2

(mod 13).
5


Lluis Eriksson

Forbidden differences

Case check. The residues of δ0 , δ1 , δ2 modulo 13 are 1, 3, 9. The ten multisets of three
of them have sums 3, 5, 11, 7, 13, 19, 9, 15, 21, 27, for {1, 1, 1}, {1, 1, 3}, {1, 1, 9}, {1, 3, 3},
{1, 3, 9}, {1, 9, 9}, {3, 3, 3}, {3, 3, 9}, {3, 9, 9}, {9, 9, 9}, and only 13 is divisible by 13. Hence
δi + δj + δk+2 ≡ 0 forces i, j, k + 2 to be pairwise distinct. So i =
̸ j, and either j = i + 1 or
′
i = j + 1. Suppose j = i + 1, with steps (i, a1 ) → (i + 1, a1 ) and (i + 1, a2 ) → (i + 2, a′2 ).
Then k + 2 ̸= i, i + 1 gives k = i, the integer parts t telescope exactly, and comparing the
remaining parts gives
a′1 q i+1 − a1 q i + a′2 q i+2 − a2 q i+1 = a′′ q i+2 − aq i
for the states a, a′′ of the exception. The exponents i, i + 1, i + 2 are 0, 1, 2 in some order,
and all coefficients of the difference have absolute value less than q, so the radix argument
gives a′1 = a2 . Thus the two steps form a path. If i = j + 1 the same argument shows that
the second step followed by the first forms a path.
Now take three consecutive gaps with phases i, j, l. Their sum lies in (3L − 3D, 3L + 3D)
and is an exception of the row h = 3, whose phase part is tk+3 − tk = 0. The same
reduction gives δi + δj + δl ≡ 0, so i, j, l are pairwise distinct by the case check. By the pair
argument j = i ± 1 and l = j ± 1; since l ̸= i the two signs agree. Hence along any run of
at least two gaps the phases either increase by one at every step, and then all consecutive
steps join forwards, or decrease by one at every step, and then they join backwards. The
two cases exclude each other, and a doubly infinite run is handled the same way.
(c) The sum of g1 , . . . , gh telescopes along the path to hL + P (xh ) − P (x0 ) + e with
e ≤ 1, which lies in [hL − D + 4, hL + D − 3] and so in the row of h. Hence it equals
an exception hL + P (i′ + h, c′ ) − P (i′ , c) + e′ with e′ ∈ {0, 1} and (c, c′ ) ∈ Rh . Reduction
modulo four gives e′ = e. The phase part is ti′ +h − ti′ modulo 13. For h ̸≡ 0 (mod 3) the
six values ti′ +h − ti′ with i′ ∈ {0, 1, 2} and h ≡ 1, 2 are 1, 3, −4, 4, −1, −3, distinct modulo
13, so the phase of x0 is i′ . The radix argument, applied to the two distinct exponents i′
and i′ + h, gives that the states of x0 , xh are c, c′ . So they satisfy Rh . If the run was read
backwards, the same computation applies to the reversed list, whose sum is the same.
Lemma 2.

(a) A run of r short gaps with total charge p has sum at least rL + p − D + 4.

(b) In a periodic avoiding set without long gaps, the decoded letters form a periodic
doubly infinite path satisfying H, possibly after reversal. Every period of the set,
counted in gaps, is divisible by three, and a period of N gaps has length N L plus its
total charge. The relation Rh holds wherever Lemma 1(c) applies; in particular, if
all charges are zero the path is a periodic legal word.
(c) If a legal word has total charge at most one in every block of max(H∪{3}) consecutive
letters, then its gaps define an avoiding set. In particular every legal word with all
charges zero does.
Proof. (a) By Lemma 1(b) the run telescopes along a path, and |P (y) − P (x)| ≤ D − 4.
(b) By Lemma 1(a) each gap determines its own step, so the steps repeat with the
period of the gap sequence. By (b) of that lemma they form a doubly infinite path, read
forwards or backwards. The phases advance by one per gap, so a period in gaps preserves
phases and is divisible by three. Over a period the terms P (y) − P (x) telescope to zero,
which gives the length. Each step satisfies H because its gap is an exception of the first
row, and Rh holds where Lemma 1(c) applies, which with zero charges is everywhere.
6


Lluis Eriksson

Forbidden differences

(c) A difference of two members is the sum of h ≥ 1 consecutive gaps, equal to
hL + P (xh ) − P (x0 ) + e with e the charge of the first h letters. For h = 1 it is an exception
of the first row since (a, a′ ) ∈ H. For h = 2, 3 it is an exception since e ≤ h and all pairs
are allowed. For h ∈ H it is an exception since the pair satisfies Rh and e ≤ 1. For other
h ≥ 4 with e ≤ 1 it lies in [hL − D + 4, hL + D − 3], which meets no interval. For h larger
than every offset the sum exceeds max S, using (a) for long blocks.

5 Charging for a return to zero
We now fix the gap code for Theorem 1. Let W ≥ 4 be a power of two and H = {W }. A
state is a binary tuple (M, F, X, C, Z) with M ≤ C and X + Z ≤ 1; there are 18 of them,
numbered in lexicographic order. The bit M is the marker. Primes denote the next state
and stars the state W positions later. Here ⊕ is addition modulo two. The relations are
H : F ′ = F ⊕ M,
C ′ = M ′ ∨ (X ∧ C),
Z = (¬X) ∧ (M ′ ∨ Z ′ ),
RW : M ∗ = M,
F ∗ = 1 − F,
X ∗ = X ⊕ C,

(4)
(5)

and the charge is b = M Z. Section 3 now defines SW .
Where the relations hold, the following facts are immediate. Between positions n
and n + W the bit F flips once at each marker among positions n, . . . , n + W − 1, and
F ∗ = 1 − F , so every W consecutive positions contain an odd number of markers. Markers
repeat with period W . A block is a marker together with the positions up to the next
marker; let its length be m. Its bits X form an integer, least significant bit first. The
carry C is one at the marker and propagates through initial ones. With Cout = X ∧ C the
identity
X + C = (X ⊕ C) + 2Cout
summed with weights 2j shows that the block W positions later has value increased by
one modulo 2m . Backward induction in (4) from the end of the block shows that Z at a
position is one exactly when all bits from there to the end of the block are zero. So the
charge is one exactly at the marker of a block of value zero.
value

1

2

4

8

0

0

0

0

0

1

1

0

0

0

2

0

1

0

0

3

1

1

0

0

two carries

4

0

0

1

0

next value

charge one

The diagram shows the first five blocks for W = 4 with one marker per block, in the
shaded column. Read each row from left to right and concatenate the rows; a comparison
at offset W is then vertical.
A periodic example. Put markers exactly at the multiples of W , let the successive
blocks have values 0, 1, . . . , 2W − 1 repeated, start F at zero, propagate it by (4), and
advance the phases. This word is legal. There is one charge every T = W 2W letters, so
any W consecutive letters carry at most one charge, and Lemma 2(c) shows that its gaps
give an avoiding set. The states repeat after T letters, since 2W is even, and the phases
after three, so the gaps repeat after 3T steps with total length 3(LT + 1).
7


Lluis Eriksson

Forbidden differences

6 The lower bound on the mean gap
A cluster of charges may push a span out of the interval testing W , so the next lemma is
formulated to survive the loss of such tests.
Lemma 3. Read a run of short gaps in its legal direction. At each position with at least
T + W further gaps, either the next T letters contain a charge or the next T + W letters
contain at least two.
Proof. Suppose both alternatives fail, and number the next T + W + 1 letters from zero.
Every window of W steps inside this segment has charge at most one, so every comparison
at offset W inside the segment is valid by Lemma 1(c). The parity comparison at position
zero forces a marker at some r < W . Let m be the distance to the next marker; since
r + W is a marker, 1 ≤ m ≤ W . Copying the marker bits shows that a block of length
m begins at r + kW for 0 ≤ k < 2W . Even the marker following the last such block is
present, since r + (2W − 1)W + m < T + W , so every Z bit used has its right end inside
the segment. The blocks increase by one modulo 2m and 2m ≤ 2W , so one of them has
value zero. Its marker lies strictly below T and carries a charge, a contradiction.
Proof of Theorem 1. For n short gaps with p charges, consume T letters in the first case
of Lemma 3 and T + W in the second, until fewer than T + W remain. Each step uses at
most T letters per charge, so n ≤ T (p + 2), including the empty run.
Let B be a periodic avoiding set. If B has a long gap, cut each period at the long
gaps. A run of n short gaps with p charges followed by a long gap has length at least
(n + 1)L + p + 3D + 1 by Lemma 2(a), which is strictly more than (n + 1)(L + 1/T ) since
(n + 1)/T ≤ p + 2 + 1/T < p + 3D + 1. So the density of B is less than T /(LT + 1). If B
has no long gaps, let a period P0 contain N points and p charges. Lemma 2(b) gives a
periodic path satisfying H (the relation RW may fail where charges cluster, and is not used
here), the endpoint terms telescope to zero over a period, and P0 = N L + p. Applying the
run bound to k consecutive periods gives kN ≤ T (kp + 2) for all k, so N ≤ T p and
N
Tp
T
N
=
≤
=
.
P0
NL + p
LT p + p
LT + 1
By Section 2 the value µ(SW ) is the density of some periodic set, and the example attains
T /(LT + 1), which proves the density formula. For an optimal B equality forces N = T p.
By Lemma 2(b) we have 3 | N , and 3 ∤ T , so 3 | p and P0 = p(LT + 1) ≥ 3(LT + 1). The
example attains this, so π(SW ) = 3(LT + 1).
Finally we count SW . The four intervals contain 12D + (4D + 1) + (6D + 1) + (2D + 1) =
24D + 3 integers. The numbers of distinct exceptions are 216, 2916, 412 and 264. For
the first row, the marker pairs (M, M ′ ) = 00, 01, 10, 11 admit 24, 24, 12, 12 pairs of
states in (4), giving 72, times three phases. The second row has all q 2 pairs at three
phases and three charges, 9q 2 = 2916. The third row has 4(1 + 6(q − 1)) = 412 values,
since the phase part vanishes and the difference a′ − a multiplies a common power of
q. The last row has 36 + 8 = 44 pairs from (5), three phases and two charges. Hence
|SW | = 24D + 3 − 3808 = 6870659, and max SW = W L + D because the right endpoint is
not an exception.

8


Lluis Eriksson

Forbidden differences

7 Forcing exactly one marker per row
From now on every charge is zero. The table of Section 3 still allows the charges e ̸= 0 in
the rows h ≥ 2. These exceptions are harmless: by Lemma 1 every sum of consecutive
short gaps in a run equals an exception whose charge part e is the true total charge, which
is now zero. So exceptions with e ̸= 0 are never used by a run of short gaps. They only
enlarge the set of permitted integers, and the construction direction of Lemma 2(c) does
not use them either.
Lemma 4. For any gap code with all charges zero we have µ(S) ≤ 1/L, with equality
exactly when a periodic doubly infinite legal word exists.
Proof. By Section 2, µ(S) is the density of some periodic avoiding set B. If B has a long
gap, each run of n short gaps followed by a long gap has length greater than (n + 1)L + 3D
by Lemma 2(a), so the density of B is below 1/L. If B has no long gaps, Lemma 2(b)
gives a periodic legal word, and the length of a period of N gaps is exactly N L, so the
density is 1/L. Conversely, the gaps of a periodic legal word with period divisible by three
give a periodic avoiding set of density 1/L by Lemma 2(c); a periodic legal word of period
p is also periodic with period 3p.
The clock alphabet. Let W ≥ 4 be a power of two. The alphabet Σclk consists of the
binary tuples (M, F, X, C, Z, Zr , V ) with
M ≤ C,

X + Z ≤ 1,

M = 1 ⇒ Zr = Z,

V ≤ M.

It has 36 letters. The relations are (4) and (5) together with
M ′ = 0 ⇒ Zr′ = Zr ,

M = 1 ⇒ V = M ′ ∨ Z ′,

(M ′ = 1 ∧ Zr = 1) ⇒ V ′ = 1. (6)

The flag Zr is constant on each block and equals Z at its marker, so it records whether
the block has value zero. At a marker, V records whether the block has value at most one:
this holds when the next position is a marker or has Z = 1. The last relation says that a
block of value zero is followed, in the linear order, by a block of value at most one.
Lemma 5. Let w be a doubly infinite word over Σclk satisfying (4), (5) and (6). Then
there is ρ such that the markers are exactly the positions congruent to ρ modulo W . Calling
P
row t the positions ρ + tW + j with 0 ≤ j < W , the values vt = j X(ρ + tW + j)2j satisfy
vt+1 ≡ vt + 1 (mod 2W ), the flag Zr on row t equals one exactly when vt = 0, and V at its
marker equals one exactly when vt ≤ 1. Conversely, the word with markers at the multiples
of W , vt = t mod 2W , F as in Section 5 and V = 0 off markers satisfies all relations.
Proof. By Section 5, markers repeat with period W and there is an odd number ν ≥ 1
of them in every W consecutive positions. Let the blocks starting in [0, W ) have lengths
P
m1 , . . . , mν in order, so mk = W , and the pattern repeats with period W . Consider two
adjacent blocks with lengths m and k starting at c and c + m. Their copies at c + tW and
c+m+tW are again adjacent blocks of lengths m and k, with values At ≡ A0 +t (mod 2m )
and Bt ≡ B0 + t (mod 2k ). Choose t with At = 0. Then (6) gives Bt ≤ 1. Also At+2m = 0,
so Bt+2m ≤ 1. If k > m, then Bt+2m = Bt +2m because Bt +2m ≤ 1+2m < 2m+1 ≤ 2k , and
Bt + 2m ≥ 2, a contradiction. So k ≤ m for every pair of adjacent blocks, and going once
around the cyclic list gives m1 ≥ m2 ≥ · · · ≥ mν ≥ m1 . All lengths are equal, W = νm1 ,
9


Lluis Eriksson

Forbidden differences

and the odd divisor ν of the power of two W is one. The statements about vt , Zr and V
then follow from Section 5. The converse is a direct check, using that the row after a zero
row has value one.
Corollary 3. Let W ≥ 4 be a power of two. The gap code over Σclk with H = {W },
′
′
relations (4), (5), (6) and zero charges gives a set SW
with |SW
| = 56595749 independent
′
′
′
of W , max SW = W L36 + D36 , µ(SW ) = 1/L36 and π(SW ) = 3L36 W 2W .
Proof. The word of Lemma 5 is legal and periodic, so µ = 1/L36 by Lemma 4, and its
gaps repeat after 3W 2W steps, giving a period 3L36 W 2W . Let B be optimal and P0
periodic. By the proof of Lemma 4 it has no long gaps, so Lemma 2(b) gives a legal
word w whose letters repeat with the period N of the gaps, and P0 = N L36 . A shift by
N preserves the markers, so W | N by Lemma 5; it maps row t to row t + N/W and
preserves values, so 2W | N/W ; and 3 | N . Since 3 ∤ W 2W we get 3W 2W | N . As in
Theorem 1, by the uniqueness in Lemma 1 each row has one exception for each phase,
allowed pair and charge. Here H has 150 pairs and RW has 176, independently of W , so
the four rows have 450, 9 · 362 = 11664, 4(1 + 6 · 35) = 844 and 6 · 176 = 1056 exceptions,
′
and |SW
| = 24D36 + 3 − 14014 = 56595749. The exact computation for W = 4 and W = 8
confirms this (Section 11).
So at the fixed unit fraction 1/L36 and with a fixed number of forbidden distances the
′
least optimal period is exponential in max SW
. Here the denominator of µ stays fixed;
Theorem 1 makes the denominator large as well.

8 Hardness: simulating a machine in the rows
Machines. A machine is M = (Q, Γ, ⊔, q0 , qacc , qrej , δ), deterministic with one tape of
cells 0, 1, 2, . . . , blank ⊔ ∈ Γ, {0, 1} ⊆ Γ and δ : (Q \ {qacc , qrej }) × Γ → Q × Γ × {−1, 0, 1}.
As usual a move to the left at cell 0 leaves the head at cell 0. Configurations (p, h, w)
consist of a state, a head position and the tape. We let Next be one step, and the identity
on halting configurations. For W ≥ 2, the width W machine uses cells 0, . . . , W − 1 only,
and a move to the right at cell W − 1 also leaves the head in place. If the run of M on an
input never visits cell W − 1, the two runs coincide.
Let Λ = Γ∪(Q×Γ), where (p, γ) marks the head in state p on symbol γ. A configuration
of the width W machine is encoded by the row enc(p, h, w) ∈ ΛW with entry (p, wh ) at
h and wj elsewhere. Let # be a new boundary symbol. Define Φ(ℓ, σ, r) for σ ∈ Λ and
ℓ, r ∈ Λ ∪ {#} as follows.
• If σ = (p, γ) with p halting, then Φ = σ.
• If σ = (p, γ) with δ(p, γ) = (p′ , γ ′ , d), then Φ = (p′ , γ ′ ) if d = 0, or d = −1 and ℓ = #,
or d = 1 and r = #; otherwise Φ = γ ′ .
• If σ = γ ∈ Γ, and ℓ = (p, γℓ ) with p not halting and δ(p, γℓ ) = (p′ , ·, 1), then
Φ = (p′ , γ). Otherwise, if r = (p, γr ) with p not halting and δ(p, γr ) = (p′ , ·, −1),
then Φ = (p′ , γ). Otherwise Φ = γ.
Lemma 6. Let c be a configuration of the width W machine, σ = enc(c) and σ−1 = σW =
#. Then enc(Next(c))j = Φ(σj−1 , σj , σj+1 ) for every 0 ≤ j < W .

10


Lluis Eriksson

Forbidden differences

Proof. Let c = (p, h, w). If p is halting, no cell has a moving head next to it, so every
entry is unchanged, as is Next(c) = c. Otherwise let δ(p, wh ) = (p′ , γ ′ , d). The new head
position is h + d, except that it is h when h + d ∈
/ [0, W ), which happens exactly when
d = −1, h = 0 or d = 1, h = W − 1, that is when the corresponding neighbour is #. At
j = h the first two rules give (p′ , γ ′ ) if the head stays and γ ′ otherwise. At j = h + 1 < W
the left neighbour is the head; since there is only one head the right neighbour is not, so
the third rule gives (p′ , wj ) if d = 1 and wj otherwise. The case j = h − 1 ≥ 0 is symmetric.
Every other cell has no head among its neighbours and is unchanged.
The alphabet ΣM . Fix M and a power of two W ≥ 4. A letter of ΣM is a tuple
(κ, N, U, σ, ℓ, r, G, E),

κ ∈ Σclk , N, U, G, E ∈ {0, 1}, σ ∈ Λ, ℓ, r ∈ Λ ∪ {#}.

Here N says that the rest of the block consists of ones, U is the full row flag, σ is the
cell of the machine, ℓ, r are copies of its neighbours, and G, E are used only in the binary
reduction. The tracks G, E are kept, set to zero, in the unary reduction so that both
alphabets have the same size. The number of letters depends on M only. The conditions
are listed below; primes refer to the next position and stars to the position W later.
Conditions on one letter are imposed through H as in Section 3.
name

type

condition

(K)
(N)
(U)
(B)
(S)
(A)

H, RW
H
letter, H
H
RW
letter

(4), (5) and (6) on κ
N = X ∧ (M ′ ∨ N ′ )
M = 1 ⇒ U = N; M′ = 0 ⇒ U′ = U
M ′ = 0 ⇒ (r = σ ′ and ℓ′ = σ); M ′ = 1 ⇒ (r = # and ℓ′ = #)
U = 0 ⇒ σ ∗ = Φ(ℓ, σ, r)
U = 1 and σ = (p, γ) ⇒ p = qacc

The initialization conditions are added in the two reductions below.
Lemma 7. Let w be a doubly infinite word over ΣM satisfying (K), (N), (U), (B), (S)
and (A), and let c0 be a configuration of the width W machine. Suppose that every row
W
with Zr = 1 is enc(c0 ) in the track σ. Then Next2 −1 (c0 ) has state qacc . Conversely, if
W
Next2 −1 (c0 ) has state qacc , then there is a periodic word with these properties, with period
W 2W and all rows with Zr = 1 equal to enc(c0 ) in σ.
Proof. By Lemma 5 the word has rows of width W with markers in a fixed column and
values increasing by one modulo 2W ; let t0 be a row of value 0. By (N) and backward
induction, N at a marker is one exactly when the row has value 2W − 1, so by (U) the
flag U is constant on each row and equals one exactly on the rows of value 2W − 1. Let
σ0 , . . . , σW −1 be the machine entries of one row. Applying (B) to the pair of columns
j, j + 1 for j < W − 1, and to the last column of the previous row followed by the marker,
gives at column j the copies ℓ = σj−1 for j > 0, ℓ = # for j = 0, r = σj+1 for j < W − 1
and r = # for j = W − 1. This is the margin convention of Lemma 6; no condition relates
two different rows horizontally. The row t0 is enc(c0 ) by hypothesis. For 0 ≤ k < 2W − 1
the row t0 + k has value k, so U = 0 on it, and (S) with Lemma 6 shows by induction
11


Lluis Eriksson

Forbidden differences

that row t0 + k + 1 is enc(Nextk+1 (c0 )). The row t0 + 2W − 1 has U = 1 and encodes a
configuration, so exactly one cell carries a state, and (A) says it is qacc .
W

Conversely, let row t have value t mod 2W and machine track enc(Nextt mod 2 (c0 )),
with the clock of Lemma 5, the copies ℓ, r as in (B), N and U by their definitions and
G = E = 0. Conditions (K), (N), (U) and (B) hold by construction. Condition (S) holds
by Lemma 6 on every row of value below 2W − 1, and does not apply to the remaining
rows. Condition (A) holds by assumption. All tracks depend on t only through t mod 2W ,
since 2 | 2W for the parity, so the period is W 2W .
There are no further hidden conditions: the transition from a full row to the following row
of value zero is not constrained by (S), which is the reset, and a halted configuration is
copied by Φ, which is the idling.
Choosing the width. Suppose that on an input the run of M halts and visits
only cells 0, . . . , s − 1. The configurations it passes through are pairwise distinct before
halting, since a repetition would make the run periodic and never halting, and they differ
from the initial configuration only inside cells 0, . . . , s − 1. Hence the halting time τ
satisfies τ + 1 ≤ |Q| s |Γ|s ≤ 2βs with β = ⌈log2 |Q|⌉ + ⌈log2 |Γ|⌉ + 1, a constant of M. If
W
W ≥ max(βs, s + 1), then τ ≤ 2W − 1, the run never visits cell W − 1, and so Next2 −1 (c0 )
is the halting configuration of M on that input.
Unary distances. Fix a language A1 that is PSPACE complete under polynomial time
reductions, and a machine M1 as above deciding A1 that on inputs of length n visits only
cells below s1 (n) = nk + k for a constant k. For an input x = x1 · · · xn let c0 be the initial
configuration: head at 0 in state q0 , x in cells 0, . . . , n − 1 and blanks elsewhere. Let W
be the least power of two with W ≥ max(4, βs1 (n), s1 (n) + 1); it is polynomial in n. For
a column 0 ≤ j < W let hj be the least of j, W + j, 2W + j that is at least 4 and not
divisible by three. Such a value exists because 3 ∤ W , so the three numbers are distinct
modulo three. Then h0 = W , the hj are distinct, hj ≡ j (mod W ), and hj < 3W . Put
H = {hj : 0 ≤ j < W } and require, for every j,
(Ij )

M = 1 and Zr∗j = 1 ⇒ σ ∗j = enc(c0 )j ,

where ∗j refers to the position hj later; for j = 0 this is added to RW . From the marker of
row t the position hj later is column j of row t + ⌊hj /W ⌋. Every row has a marker, so in
a legal word the conditions (Ij ) force every row of value zero to be enc(c0 ), and the word
of Lemma 7 satisfies them. By Lemmas 4 and 7 and the choice of W ,
µ(S(x)) = 1/Lq if x ∈ A1 ,

µ(S(x)) < 1/Lq otherwise.

The list S(x) consists of at most (3W + 3)(6Dq + 1) integers below 3W Lq + Dq , each
exception being computed from a fixed finite table and enc(c0 )j , so it can be written in
unary in polynomial time.
Binary distances. Fix a language A2 that is EXPSPACE complete and a machine M2
k
deciding it that visits only cells below 2n on inputs of length n. For x of length n let
K = 3 val2 (1x) + 1,
where 1x is read as a binary numeral, so x with its leading zeros is recovered from K and
4 ≤ K < 2n+3 , 3 ∤ K. We use a fixed machine M∗ whose tape alphabet contains a symbol
12


Lluis Eriksson

Forbidden differences

⋆, and whose initial configuration cK
0 has the head at 0 in state q0 , the symbol ⋆ in cell
K and blanks elsewhere. On this input M∗ works in three phases on a tape with three
tracks.
1. It marks cell 0 as home. Then it repeats: if the home cell holds ⋆, finish the phase;
otherwise walk right to ⋆, move ⋆ one cell to the left, walk back to the home cell and
add one to a binary counter written least significant bit first on the second track
from the home cell. After K rounds ⋆ is at home and the counter holds K. This
phase visits only cells 0, . . . , K, since the counter has at most log2 K + 1 ≤ K bits.
2. It computes (K − 1)/3 in binary on the counter track, deletes the leading one and
writes the remaining n bits, which are x, on the first track in cells 0, . . . , n − 1, erases
everything else and returns to cell 0. This uses O(n) cells.
3. It runs M2 on x, using only the first track, and accepts exactly when M2 accepts.
Each phase is a fixed finite control, so M∗ is one fixed machine, and on cK
0 it halts and visits
n+3
nk
only cells below s∗ (n) = 2
+ 2 + c∗ n + c∗ for a constant c∗ . Phase 1 is implemented
exactly as stated and run in the accompanying computations (Section 11). Let W = 2p(n)
with a polynomial p chosen so that W ≥ max(βs∗ (n), s∗ (n) + 1); in particular W > K.
Use H = {K, W } with the following additions, where the star with index K refers to the
position K later.
(G) RK
(E) letter
H
(I) letter

M = 1 ⇒ G∗K = 1
M =1⇒E=G
M ′ = 0 ⇒ (E ′ = E ∨ G′ and ¬(E ∧ G′ )); M ′ = 1 ⇒ E = 1
Zr = 1 ⇒ σ = (q0 , ⊔) if M = 1; σ = ⋆ if M = 0, G = 1;
Zr = 1 ⇒ σ = ⊔ if M = 0, G = 0

The track E records whether a distinguished cell (G = 1) has been seen in the current row,
so (E) says that each row has exactly one distinguished cell. Since K < W , (G) says that
column K of every row is distinguished. Together they place the unique distinguished
cell of every row in column K; a wrong position or a second distinguished cell violates
(E). Since K ≥ 4, column 0 is not distinguished, and (I) says that every row of value zero
is exactly enc(cK
0 ). The word of Lemma 7 with G = 1 exactly in column K and E = 1
exactly in columns j ≥ K satisfies (G), (E) and (I). By Lemmas 4 and 7, µ(S(x)) = 1/Lq
if x ∈ A2 and µ(S(x)) < 1/Lq otherwise.
The relations H, RW , RK do not depend on x; only the numbers K and W do. So
S(x) is the union of a fixed finite set with KLq + FK and W Lq + FW for finite sets
FK , FW ⊆ [−Dq , Dq ] that depend only on the residues of K and W modulo three; since
K ≡ 1 and W ≡ 1 or 2, there are only three possible sets. Its number of elements is a
constant, and in binary it is computed in time polynomial in n, since K and W have
O(p(n)) bits.
Proof of Theorem 2. Membership was shown in Section 2. Let q1 and q2 be the sizes of the
alphabets used for M1 and M∗ , and q = max(q1 , q2 ). Pad the smaller alphabet by states
that occur in no pair of H; they cannot occur in a legal word, so Lemmas 4 and 7 are
unaffected. With this common q both reductions map yes instances to µ = 1/Lq and no
13


Lluis Eriksson

Forbidden differences

instances to µ < 1/Lq , so u = 1/Lq is fixed and the promise µ ≤ u holds. Every language in
PSPACE, respectively EXPSPACE, reduces to A1 , respectively A2 , in polynomial time, and
composing gives hardness. The number of distances in the binary reduction is constant.
The constants are very large and no attempt is made to reduce the size of M1 or M∗ .

9 Which densities can a membership test specify?
For arbitrary S let f (n) be the largest size of an avoiding subset of [0, n). The classical
interval formula [13, 11], [6, Theorem 2.1] is
µ(S) = inf f (n)/n = lim f (n)/n.
n≥1

n→∞

(7)

For completeness we give a prefix version. The function f is subadditive, which gives
the limit d and the upper bound µ(S) ≤ d. There are arbitrarily long avoiding words
all of whose prefixes have at least d times their length in ones. Otherwise for some
k every avoiding word of length k has a prefix of positive deficit, and these deficits
are bounded below by some η > 0 by finiteness. Repeatedly removing such a prefix
from a longest maximizing word of length n until fewer than k symbols remain gives
f (n) ≤ dn − η(n − k)/k + k, which contradicts f (n) ≥ dn. An infinite branch of the binary
tree of such prefixes, which exists by Kőnig’s lemma, has density exactly d, since every
prefix also has at most f (n) ones at length n.
Theorem 3. For decidable S, the possible values of µ(S) are 1 and the limits in [0, 1/2]
of computable nonincreasing sequences of rationals. The same set of values arises from
membership tests running in polynomial time on binary inputs.
Proof. Running minima of f (n)/n, which is computable for decidable S, give a computable
nonincreasing approximation by (7). A forbidden h > 0 forces A ∩ (A + h) = ∅, which
gives density at most one half. The empty set gives one and S = {1} gives one half.
Let 0 ≤ r < 1/2 be the limit of a computable nonincreasing sequence of rationals
rj . Replacing rj by min(rj , 1/2) we may assume r ≤ rj ≤ 1/2. At distance n run the
approximating program for as many steps as the bit length of n, and let an be the smallest
output completed so far, with default 1/2. Forbid n exactly when
√
∥n 2∥R/Z > an .
Completed outputs have at most the allotted number of bits, and the comparison is exact
in integer arithmetic using integer squares
√ and integer square roots, so the test runs in
polynomial time. The integers
j with j 2 modulo one in [0, r) form an avoiding set, since
√
their differences have ∥n 2∥ < r ≤ an , and it has density r by equidistribution.
√For any infinite avoiding set take the compact set E of accumulation points of its values
j 2 modulo one. Choose indices approaching each of two points of E, taking the second
index arbitrarily far beyond the first at every stage. Since an → r as n → ∞, the set
E − E lies in the closed arc of radius r about zero. All but finitely many values lie in
any open neighbourhood of E, so by finite interval covers and equidistribution the upper
density is at most the normalized length of E. To bound that length, divide the circle
into p equal half open cells for a prime p, and let B ⊆ Z/pZ index those meeting E. The
grid points indexed by B − B lie in the arc of radius r + 1/p. By the Cauchy Davenport
theorem,
min(p, 2|B| − 1) ≤ |B − B| ≤ 2rp + 3.
14


Lluis Eriksson

Forbidden differences

For large primes the right side is below p, so |B| ≤ rp + 2. Since the cells cover E, its
length is at most |B|/p ≤ r + 2/p. Let p tend to infinity.

10 Infinite existence at density zero
If µ(S) = 0 a separate question remains: does an infinite avoiding sequence exist? Form
the tree of finite strictly increasing lists beginning at zero whose positive differences are
allowed, with the empty root included. By translation, an infinite avoiding sequence exists
exactly when this tree has an infinite branch.
Theorem 4. For programs with explicit polynomial clocks deciding membership of positive
binary integers in S, existence of an infinite avoiding sequence is Σ11 complete under
computable reductions. Hardness holds on instances of density zero.
Proof. We use the normal form: a set is Σ11 exactly when it reduces to the set of indices
of computable trees of finite sequences of natural numbers that have an infinite branch
[12, Chapter 16]. See also the displayed equivalence and the reduction in the proof of [5,
Theorem 5.2.6]. The preceding tree proves membership. For hardness start with such a
tree, given uniformly by its index. Index nodes by positive integers i, allowing multiple
names, so that validity of a name and proper prefix comparison cost polynomial time in i.
For example encode a self delimiting node description followed by padding in the binary
expansion of i, and require the membership test of the tree to accept within i steps. Every
genuine node has a valid name.
Allow only distances 5j − 5i , j > i, where both names are valid and their nodes are
strictly comparable by prefix in either direction. Given a distance, strip the factors of five
to recover i, then test whether the quotient plus one is a power of five to recover j. Both
exponents are bounded by the input bit length, which gives a polynomial clock. A branch
supplies an infinite set of powers 5i0 < 5i1 < · · · with pairwise comparable nodes, and its
differences are allowed. Conversely translate an infinite avoiding set to contain zero and
write each positive member as 5j − 5i , an arrow i → j. If two members 5j − 5i > 5l − 5k
′
′
′
′
have allowed difference 5j − 5i , then 5j + 5k + 5i = 5l + 5i + 5j . Sums of three powers
of five have no carries in base five, so the two multisets of exponents agree. Since j ̸= i
and l ̸= k, this forces j = l or k = i: the two arrows share their end or their start. If
two arrows had distinct starts, they would share their end j, and any third arrow, which
cannot share its start with both, would also end at j. Then all arrows end at j, and
distinct members have distinct starts below j, so there are only finitely many members, a
contradiction. Hence all arrows have a common start, and differences of members show
that their end nodes are pairwise strictly comparable. They form an infinite chain, giving
a branch. Finally only O((log n)2 ) allowed distances lie below n, and all members other
than the least give distinct distances from it, which proves the density zero promise.

11 Accompanying computations and formal scope
The proofs above are complete without any computation. The following files accompany
the paper in the review bundle and make every numerical value in it reproducible. They
use only exact integer and rational arithmetic; an abstract syntax tree audit in verify.py
confirms that both Python files contain no floating point or complex literals, no true
division and no dynamic evaluation.
15


Lluis Eriksson

Forbidden differences

• verify.py recomputes all values and compares them with certificate.json.
Run python3 verify.py. For Theorem 1 it builds the four intervals with their
exceptions for W = 4 and W = 8, confirms D = 286436, L = 2291488, the counts
216, 2916, 412, 264 and |SW | = 6870659, and scans every distance up to max SW of
one full period of the witness, including those crossing the period boundary: 768
distances at W = 4 and 49152 at W = 8. It confirms the periods 439965699 and
14078902275. For Corollary 3 it does the same over Σclk , confirming 36 letters,
′
D36 = 2358740, L36 = 18869920 and |SW
| = 56595749. For Lemma 5 it takes every
odd marker pattern at W = 4 and W = 8 and every initial register, forces the
remaining tracks and checks that the relations survive 2W + 2 rows exactly for the
single marker pattern. For Lemma 6 it compares Φ with direct simulation on all
configurations of width four or five of three machines. For Lemma 7 it builds the
words of the unary and binary reductions for a small parity machine and for Phase 1
of M∗ , and checks every condition of Section 8 over a full period.
• test_spacing.py contains 78 tests, run by pytest with warnings treated as errors.
Among them are the comparison of all 944784 ordered pairs of the 972 possible
arrows for q = 18, the case check of Lemma 1, mutations of charges and machine
cells that must be rejected, a wrongly placed distinguished cell, and an exhaustive
finite oracle for µ(S) on small sets.
• Spacing.lean and Audit.lean are a Lean 4 file (version 4.36.0, importing only
Init) with 40 theorems and the report of their axioms; the only axioms reported
are propext and Quot.sound, and there is no sorry. The file checks auxiliary
arithmetic facts only: the carry free base five identity of Section 10, the case check
and tag distinctness of Lemma 1, the radix argument, the ripple carry identity, the
odd divisor step of Lemma 5, the size 36 of Σclk , the configuration bound used to
choose W , and the counting inequality behind Lemma 3 and the period bound of
Theorem 1 under explicitly stated hypotheses. None of the theorems or corollaries of
this paper is formalized; in particular the decoding of gaps, the machine simulation
and Theorems 2, 3 and 4 are proved only on paper.
• check.sh runs all of the above, rebuilds this document and checks it.

References
[1] A. Abrams, H. Landau, Z. Landau, J. Pommersheim, J. Propp and A. Russell. Germ order
for one dimensional packings. Preprint, arXiv 1807.06495.
[2] P. Candela, F. Chamizo and A. Córdoba. On sets with missing differences in compact
abelian groups. Preprint, arXiv 2408.09301. Section 5 recalls [3, Theorem 5].
[3] D. G. Cantor and B. Gordon. Sequences of integers with missing differences. J. Combin.
Theory Ser. A 14 (1973), 281 to 287.
[4] J. M. Carraher, D. Galvin, S. G. Hartke, A. J. Radcliffe and D. Stolee. On the independence
ratio of distance graphs. Discrete Math. 339 (2016), 3058 to 3072. Theorem 1 is χf = 1/µ,
Theorem 2 is the period bound s2s .
[5] D. Cenzer and J. B. Remmel. Effectively Closed Sets. Book draft, May 2017, Section 5.2.
[6] C. Dean, H. Havard, E. Hawkins, P. Heard, A. Lott and A. Rice. Notes and computations
on forbidden differences. Preprint, arXiv 2508.03650.

16


Lluis Eriksson

Forbidden differences

[7] D. Harel. Effective transformations on infinite trees, with applications to high undecidability,
dominoes, and fairness. J. ACM 33 (1986), 224 to 248.
[8] M. Hochman and T. Meyerovitch. A characterization of the entropies of multidimensional
shifts of finite type. Ann. of Math. 171 (2010), 2011 to 2038.
[9] K. W. Lih, D. D. F. Liu and X. Zhu. Star extremal circulant graphs. SIAM J. Discrete
Math. 12 (1999), 491 to 499.
[10] D. Liu. Forbidden separation. AIM problem list Graph theory: structural properties, labelings,
and connections to applications, Problem 3.3.
[11] R. K. Pandey. A note on the equivalence of Motzkin’s maximal density and Ruzsa’s measures
of intersectivity. Acta Math. Univ. Comenianae 83 (2014), 157 to 163.
[12] H. Rogers. Theory of Recursive Functions and Effective Computability. McGraw Hill, 1967,
Chapter 16.
[13] I. Z. Ruzsa. On measures of intersectivity. Acta Math. Hungar. 43 (1984), 335 to 340.
[14] W. J. Savitch. Relationships between nondeterministic and deterministic tape complexities.
J. Comput. System Sci. 4 (1970), 177 to 192.
[15] P. van Emde Boas. The convenience of tilings. In Complexity, Logic, and Recursion Theory,
A. Sorbi, ed., Lecture Notes in Pure and Appl. Math. 187, Dekker, 1997, 331 to 363.

17

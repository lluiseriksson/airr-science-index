# The cost of keeping the labels

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7SXDFHEB419HVVV5/](https://airr.science/papers/ARR-2026-7SXDFHEB419HVVV5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7SXDFHEB419HVVV5/ARR-2026-7SXDFHEB419HVVV5-v1.pdf](https://airr.science/papers/ARR-2026-7SXDFHEB419HVVV5/ARR-2026-7SXDFHEB419HVVV5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7SXDFHEB419HVVV5` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave154v2
- **AIRR-RATING-1.4 Screening:** 8.45/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267sxdfheb419hvvv5.v1](https://n2t.net/ark:/77985/a1arr20267sxdfheb419hvvv5.v1)

## How to Cite

> Lluis Eriksson (2026). The cost of keeping the labels. AIRR.SCIENCE, ARR-2026-7SXDFHEB419HVVV5 (v1). https://airr.science/papers/ARR-2026-7SXDFHEB419HVVV5/

```bibtex
@article{arr_2026_7sxdfheb419hvvv5,
  author  = {Lluis Eriksson},
  title   = {{The cost of keeping the labels}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7SXDFHEB419HVVV5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-7SXDFHEB419HVVV5/},
}
```

## Abstract

18 December 2026 (revised version 2) sea 1pt AbstractShuffle a deck by exchanging cards along edges of a connected weighted graph. How much sooner can one stop if the observer sees only the colours of the cards? We prove that, with two equally frequent colours and worst initial order, the saving in total variation mixing time is bounded by an absolute factor. This answers the third comparison in Problem 4.1 of the 2016 AIM problem list on Markov chain mixing times, posed by Roberto Oliveira. Both times admit a characterization by the heat kernel of a single card. The main step is to modify the shuffle on a rare event. This removes the effect of a few slow sites on the Fourier estimates for labelled particles. The combinatorial core is an exact expansion of random name exchanges, stated and proved as Lemma expansion.

## Full Text

AIRR.SCIENCE · ARR-2026-7SXDFHEB419HVVV5 v1 [Mathematics] 18 Dec 2026

PROBABILITY

/

MARKOV CHAINS

The cost of keeping the labels
Mixing of interchange and exclusion on weighted graphs
Lluis Eriksson

18 December 2026

(revised version 2)

Abstract. Shuffle a deck by exchanging cards along edges of a connected weighted graph. How
much sooner can one stop if the observer sees only the colours of the cards? We prove that,
with two equally frequent colours and worst initial order, the saving in total variation mixing
time is bounded by an absolute factor. This answers the third comparison in Problem 4.1 of
the 2016 AIM problem list on Markov chain mixing times, posed by Roberto Oliveira. Both
times admit a characterization by the heat kernel of a single card. The main step is to modify
the shuffle on a rare event. This removes the effect of a few slow sites on the Fourier estimates
for labelled particles. The combinatorial core is an exact expansion of random name exchanges,
stated and proved as Lemma 5.

1 One walk, two colours and a full deck
Take n ≥ 2 vertices and symmetric rates wxy ≥ 0 with connected support. Each unordered pair
has an independent Poisson clock of rate wxy which exchanges the cards at its endpoints. Write
tIP for the mixing time on permutations and tEX (m) for the mixing time of the set occupied by
m red cards. We use worst initial state, total variation distance 1/4 and the uniform equilibrium
in each case.
Let L be the positive graph Laplacian, Pt = exp(−tL) and Π the averaging matrix. Write
γ for the smallest positive eigenvalue of L. For real functions use counting measure in both
norms and set
τ = inf{t : ∥Pt − Π∥∞→2 ≤ 1/2}.
(1)
Theorem 1. There are absolute constants c, C > 0 such that for every n ≥ 2 and all connected
symmetric rates,
cτ ≤ tEX (⌊n/2⌋) ≤ tIP ≤ Cτ.
For δn ≤ m ≤ (1 − δ)n the same conclusion holds with c depending only on δ > 0. The constant
c is explicit (one may take c = 1/7 for m = ⌊n/2⌋; see Section 3). The constant C is absolute
but not effective in any practical sense: the proof fixes β = 1/20000, θ = e−2048 and further
parameters, and then requires n ≥ n0 for an unspecified, astronomically large absolute n0 . The
finitely many sizes n < n0 are absorbed into C (Section 10).
The question answered by Theorem 1 is quoted in Section 2, where we also state precisely
which parts of it were already known. We make no claim about the best universal factor or
about cutoff.
Computing the scale. The criterion in (1) measures the largest Euclidean deviation of the
expected profile of colours coded by signs. Section 13 gives a semidefinite relaxation whose
crossing time lies between τ and 4τ . With rational edge rates each test at a rational time needs
only a rational matrix on the vertex set, even when the shuffle has n! states.


Lluis Eriksson

The cost of keeping the labels

Notation. [n] = {1, . . . , n}. The letter m always denotes a number of red cards, d a
number of tuple slots, k or q a degree, and D a set of starting sites. Dimensions of irreducible
representations are written dim λ. Section numbers are given by reference throughout.

2 The question, prior work and what is new
The problem. The AIM problem list Markov chain mixing times (workshop in San Jose,
June 2016) contains in its section Exclusion and Interchange processes the following problem
[1], reproduced verbatim up to typography.
Problem 4.1. [Roberto Oliveira] Consider the interchange process with n particles
on n vertices. Can you say the following?
SRW
tIP
mix ≲ tmix log n,

SRW,n
tIP
,
mix ≲ tmix

SSEP,n/2

tIP
mix ≍ tmix

.

The first is known for trel [Caputo et. al]
SSEP,n/2

SRW,n
Here tSRW
that of n independent walks, and tmix
=
mix is the mixing time of one walk, tmix
tEX (n/2). We call the three displays the first, second and third comparison. Theorem 1 is the
third comparison, for every finite connected graph with symmetric rates (for odd n with ⌊n/2⌋
red cards). The direction tEX (m) ≤ tIP is trivial by projection.

Spectral and form comparisons. Caputo, Liggett and Richthammer [4] proved Aldous’
conjecture that interchange and one walk have the same spectral gap γ, which is the remark in
the problem. Their octopus inequality [4, Theorem 2.3] is used in Sections 5 and 11. Hermon
and Salez [5] define the comparison constant χG as the smallest number with EK ≤ χG EG for
the interchange Dirichlet forms of the complete graph K and of G, and state the following two
conjectures for finite connected graphs: [5, Conjecture 1, attributed to Oliveira], tip
mix (G) ≲
rw
rw
trel (G) log|VG |; and [5, Conjecture 2], χG ≲ |VG | trel (G), noting that the second would imply
the first. Zhu [14, Theorem 1.1] states: let G be a connected weighted graph on N ≥ 2 vertices
γ
LJ (ρ), and
with spectral gap γ; then every unitary representation ρ of SN satisfies L(ρ) ⪰ 89N
consequently N/γ ≤ χG ≤ 89N/γ. Zhu writes that this settles [5, Conjecture 2]. Zhu [14,
2 −γt ) − 1, hence t
−1 log n), and
Corollary 1.4] gives the L∞ bound dIP
IP = O(γ
∞ (89t) ≤ exp(N e
attributes an earlier proof of Oliveira’s conjecture to his preprint cited there as [19, Theorem
1.1]. Alon [2] proved the Specht module comparison up to a factor of order log N , and Alon
and Kozma [3] the bound χG ≤ CN t1 (1/4) on regular graphs (as summarized in [14, Section
1]). We use only the form comparison, and Section 11 proves it, with 300 in place of 89, so that
Theorem 1 does not depend on an unrefereed preprint.
Exclusion and interchange mixing. Oliveira [12, Theorem 1.1] proved: there is a universal
C > 0 such that for all ϵ ∈ (0, 1/2), all connected weighted graphs G with |V | ≥ 2 and all
1 ≤ k ≤ |V | − 1, TEX(k,G) (ϵ) ≤ C ln(|V |/ϵ) TRW (G) (1/4). Hermon and Pymar [6] proved,
up to constant factors and in several regimes for regular graphs, Oliveira’s conjecture that
exclusion mixes at least as fast as independent particles, together with a general bound of
order γ −1 log n log log n. Lacoin [7] identified the mixing time and proved cutoff for the adjacent
transposition shuffle and for exclusion on the segment, Lacoin [8] treated exclusion on the circle,
and Lacoin and Leblond [9] exclusion on the complete graph. In those geometries both sides of
the third comparison are computed explicitly.
2


Lluis Eriksson

The cost of keeping the labels

Why these tools do not give the third comparison. All general upper bounds above
2
∞ distances of the
are of order γ −1 log n or tSRW
mix log n, and they are obtained through L or L
whole permutation. In the slow site example of Section 3, γ = 1 and one walk mixes in bounded
time, so these bounds are of order log n. But τ is bounded there, so tEX (⌊n/2⌋) is bounded
and, by Theorem 1, so is tIP . The obstruction is a single card: started at the slow site it is still
there with probability 1/n + (1 − 1/n)e−t , so its own χ2 or relative error distance needs time of
order log n to become small, although its total variation distance is small after bounded time.
Any argument passing through the L2 or L∞ distance of the full deck loses this factor, and a
bound on exclusion alone says nothing about the full deck. Our method keeps L2 (Plancherel)
estimates but applies them to a modified shuffle which differs from the true one only on an
event of small probability, on which a few cards that spent much time near slow sites have their
names randomized (Sections 6, 9).
What is new. To our knowledge the comparison tIP ≍ tEX (⌊n/2⌋), and its identification with
τ , were not known for general graphs, and Problem 4.1 records them as open. New are the
localization after network reduction (Section 5), the Poisson marking of paths (Section 6), the
degree dependent conjugation (Section 8) and the swap expansion (Lemma 5). Not new: the
first two comparisons, which follow from [14] as explained in Section 12; the form comparison
[14]; the octopus inequality [4]; Gaussian rounding [11]. Our literature search covered arXiv
and the web through 18 December 2026; priority remains subject to the reader’s assessment.

3 The lower bound and the role of localization
Let ηt be the red indicator. From a deterministic set D, its mean at time t is u = Pt 1D . For
any distinct sites x1 , . . . , xj ,
Y
Y
E
ηt (xi ) ≤
u(xi ).
(2)
i

i

Indeed, by reversal of the clock sequence the left side solves the j particle exclusion heat equation
Q
on subsets with initial data i 1D (xi ). Applying the time derivative minus the exclusion
generator to the right side leaves a sum over pairs inside the subset of wxy (u(x) − u(y))2 times
the other factors. Positivity of the semigroup gives the comparison. The same proof applies to
holes.
For real v the variance of ⟨v, ηt ⟩ is at most 2∥v∥22 , by separating the two signs and applying
(2) to each. This also holds at equilibrium by passage to the limit. At t = tEX (m) take
v = (Pt − Π)1D , |D| = m. The means at time t and equilibrium differ by ∥v∥22 . Testing at their
midpoint and using Chebyshev gives 1/4 ≥ 1 − 16/∥v∥22 if v ̸= 0. Thus ∥v∥2 ≤ 5.
For ∥f ∥∞ ≤ 1, the vector (m/n)1 + (δ/2)(f − Πf ) belongs to the convex hull of these
indicators. Indeed it lies in the unit cube with sum m, and two fractional coordinates would
preclude being an extreme point. Hence ∥Pt − Π∥∞→2 ≤ 10/δ. A gap eigenfunction of L
summed on the red set gives a nonconstant exclusion eigenfunction with the same eigenvalue
γ. Testing from its absolute maximum gives exp(−γt) ≤ 1/2. Each further interval of length t
therefore halves the norm, so τ ≤ (1 + ⌈log2 (20/δ)⌉)t. For m = ⌊n/2⌋ one may take δ = 1/3,
since then 1/3 ≤ m/n ≤ 1/2, which gives τ ≤ 7tEX (m) and hence the explicit constant c = 1/7
stated in Theorem 1. This proves the lower bound. The middle inequality is projection.
Why the relaxation time alone loses information. Give each edge among n − 1 sites
rate one and each edge from the last site rate 1/n. The two distinct positive eigenvalues for
3


Lluis Eriksson

The cost of keeping the labels

n ≥ 3 are 1 and n − 1 + 1/n. The projection onto the first mode has norm at most 2 from ℓ∞
√
to ℓ2 , by normalizing the vector (1, . . . , 1, 1 − n). The second projection has norm at most n.
Thus τ is bounded. Yet the return probability of the last card is 1/n + (1 − 1/n) exp(−t), so
even one card needs order log n for bounded relative error. A uniform relative error estimate on
the deck could lose this entire factor. We call this graph the slow site example.

4 Proof strategy and representation facts
We use the form comparison of Zhu [14, Theorem 1.1], in the relaxed version (16) proved in
Section 11, on a network obtained by eliminating a small exceptional set B. By Section 2 the
time γ −1 log n obtained from this comparison alone cannot replace τ in Theorem 1.
Rescale time so τ = 1 throughout the upper bound. Then γ ≥ log 2 by (1). We will show
that most of the network has gap of order at least log n after elimination. This suffices for large
degrees as defined below. For the others we monitor visits to B by Poisson marks on individual
cards. A card with many marks will have its name exchanged with a uniform name. Three
features of the argument are important.
1. Very few cards acquire many marks, even though the number of visits to B can be
arbitrarily large.
2. On ordered tuples, a generating function for the marks damps modes of high degree.
Multiplication by the indicator of B changes degree only weakly.
3. Averaging over a uniform swap cancels the leading contribution of a marked card. We
expand the swaps before taking expectations, so the estimates need no independence
between the permutation and the set of marked cards.
Degrees. For any unitary representation ρ of Sn , put
H=

X

wxy (I − ρ((xy))),

X

KA =

x<y

(I − ρ((xy))),

K = K[n] .

x<y, x,y∈A

Write P [q] for the orthogonal projection onto all irreducibles of degree q = n − λ1 , with λ the
P
Young diagram. Set Q = q qP [q] . By the content formula [13, 10] the scalar of K is
( )

κλ =

X
n
−
(j − i),
2
(i,j)∈λ

nq/2 ≤ κλ ≤ nq.

(3)

Indeed the content sum is at most n(λ1 − 1)/2. Removing the first row gives κλ = nq − 2q − c(ν)
( )
where c(ν) is the content sum of the remaining diagram in its own coordinates and |c(ν)| ≤ 2q .
Thus K/n differs from Q by at most d2 /n on degrees through d.
( )

5 Removing the exceptional sites
Use the fixed exponents
a = 1/1000,

β = 1/20000,

b = |B| ≤ na/2 .

All estimates for large n are uniform in the rates. We first construct B. By duality ∥P1 −Π∥2→1 ≤
1/2, and the sum of the squared nonconstant eigenvalues of P1 is at most 1/4, by applying
4


Lluis Eriksson

The cost of keeping the labels

(1) to independent random signs and averaging. Consequently the space V of modes with
0 < λ(L) ≤ β log n has dimension at most n2β , and every unit vector in it has ℓ1 norm at most
nβ , by inverting P1 on V .
For each member of an orthonormal basis of V take the ⌊n6β ⌋ largest coordinates in absolute
value and let B be the union. Then b ≤ n8β ≤ na/2 . The squared mass omitted from each basis
vector is at most 2n−4β , by bounding the largest omitted entry by the ℓ1 norm divided by the
number retained. For any unit vector g of sum zero supported on A = [n] \ B, the squared
projection on V is thus at most 2n−2β . In particular
⟨g, L+ g⟩ ≤ 2n−2β /γ + 1/(β log n) ≤ 2/(β log n)
for the inverse on constants’ orthogonal complement. Solving Lf = g by eliminating B shows
the same quadratic form is the inverse form of the Schur complement on A. In detail, if B
−1
is nonempty then fB = −L−1
BB LBA fA and (LAA − LAB LBB LBA )fA = gA . The block LBB is
invertible by connectivity. The arbitrary additive constant in the solution drops out against gA .
For B empty nothing is eliminated. The reduced gap is at least (β/2) log n.
P

Eliminating a vertex z adds wxz wzy / i wzi to each remaining rate wxy . The octopus
inequality [4, Theorem 2.3] says that each such elimination can only decrease H in form order,
with the remaining transpositions acting on the original space. By the form estimate (16) below
on A, for any fixed T ≥ 600/β,
T H ⪰ (log n)KA /n.
(4)
By branching, restriction of degree k to SA gives degrees at least k − b. Thus for k > na , (3)
and (4) give T H ⪰ (k log n)I/8 for large n. One ordinary interval of length T damps these
degrees. For small k this argument could leave even a trivial summand on A.

6 A rare change to an interval
Run the interchange process from the identity for time T , writing σs (x) for the position of card
x. Independently given the paths, assign each card a Poisson count of mean
(log n)ux ,

1
ux =
T

Z T

1B (σs (x)) ds.
0

Flag the card if the count exceeds J = ⌊(log n)/256⌋. Let F be the set of flagged names and
R = |F |.
Lemma 1. For any fixed ϵ > 0 we can fix T ≥ 600/β, independent of the graph, so that for all
large n, ER ≤ ϵ and E exp(R) = O(1).
Proof. Put θ = exp(−2048). For ux < θ, the probability of a flag is at most (256eθ)(log n)/256 ≤
n−6 by the Poisson exponential bound. Let Nθ count the other cards. Take two independent
uniform times s, t in the interval. Each card counted by Nθ is in B at both times with conditional
probability at least θ2 . The probability of |t − s| < h is at most 2h/T . Choosing h ≥ 2 and
T ≥ 4h/θ2 gives the pathwise inequality
[

]

Nθ ≤ 2θ−2 Es,t 1{|t−s|≥h} Zst ,

Zst = #{x : σs (x), σt (x) ∈ B}.

At fixed times with this separation, Zst counts particles in B for exclusion started from B and
run for |t − s|. Its mean is at most
ζh = b2 /n + 2−(h−2) /4,
5


Lluis Eriksson

The cost of keeping the labels

by applying P1 − Π at both ends to 1B and using the gap. For v ≥ 0, expansion of x∈B (1 +
(ev − 1)η(x)) and (2) bound its exponential moment by exp((ev − 1)ζh ). Jensen’s inequality now
bounds E exp(Nθ ) uniformly and ENθ ≤ 2θ−2 ζh . Take h large enough and then n large enough.
The remaining flags add at most n−5 in mean and a conditional exponential moment factor at
most exp((e − 1)n−5 ) by conditional independence. This proves both assertions with T fixed
before sending n to infinity.
Q

Fix these choices with ϵ = 1/4096 for the rest of the proof. All implicit constants may depend
on them.

7 Degree changes on ordered tuples
Write Ωd for injections of d ordered slots into [n]. All tuple norms use counting measure. The
action ρ(g)f (X) = f (g −1 X) on ℓ2 (Ωd ) contains exactly the irreducible types of degrees at most
d. Indeed it is induced from the trivial representation of Sn−d , so this follows by reciprocity and
the branching rule [13]. A function on Ωk is said to have degree k if it lies in the range of P [k] .
A degree k function on Ωk sums to zero over each slot with all others fixed, since averaging out
a slot intertwines with a space of degree at most k − 1. We call this the slot sum rule. Lifting
to more slots by ignoring the extra entries preserves degree.
Let Mi denote multiplication by 1B (Xi ), and NS =
two operator estimates when d ≤ 2na . First,

P

i∈S Mi for a set of slots S. We need

KA /n ⪰ Q/2 − 2N[d] − (2db/n)I.

(5)

Indeed, K − KA is the Laplacian for the omitted pairs. At X at most nN[d] (X) + db such pairs
change X, counting first the occupied sites of B and then the occupied sites of A. The form is
at most twice the diagonal of outgoing rates by |s − t|2 ≤ 2|s|2 + 2|t|2 . Apply (3).
Second, for all large n,
P [p] Mi P [q] = 0

(|p − q| > 1),

q

∥P [p] Mi P [q] ∥ ≤ 4 b/n

(|p − q| = 1).

(6)

For the vanishing, the map (v, f ) 7→ v(Xi )f (X) intertwines the tensor product with the natural
permutation representation into tuple functions. Tensoring by this representation is restriction
to a point stabilizer followed by induction, by the tensor identity. Hence one box is removed
and one added.
For the norm, the commutator [K/n, Mi ] has only the two opposite blocks crossing between
Xi ∈ B and Xi ∈
/ B. From outside, the absolute row sum is at most b/n and from inside
p
at most one. The blocks are negative adjoints, giving norm at most b/n by the row and
column bound. In the (p, q) block the commutator differs from (p − q)P [p] Mi P [q] by at most
(2d2 /n)∥P [p] Mi P [q] ∥ by (3). This proves (6).

8 The cost of requiring few marks
Fix 1 ≤ k ≤ na and k ≤ d ≤ 2k. For G ⊆ [d] let UG f (X) be the expectation of f (σT X) times
the indicator that none of the cards starting at Xi , i ∈ G, is flagged. This is a linear operator
on tuple functions. We only constrain the degree of its input.
Lemma 2. If d − |G| ≤ 3k/32, then for all large n, ∥UG P [k] ∥ ≤ n−k/24 .
6


Lluis Eriksson

The cost of keeping the labels

Proof. Write Λ = log n. The generating operator with variables zi for the counts in G is
exp(−T H − V ),

V =Λ

X

(1 − zi )Mi .

i∈G

Indeed, write Ci for the count on the card starting at Xi . Conditionally on the paths, Ci is
Poisson with mean ΛuXi , so EziCi = exp(−Λ(1 − zi )uXi ), and conditional independence gives
[

]
[
( Z 1
)]
Y C
i
EX f (σT X)
zi = EX f (σT X) exp −
V (σsT X) ds .
i∈G

0

Here V (Y ) denotes the diagonal entry at Y . The tuple process s 7→ σsT X is a Markov chain
on the finite set Ωd with generator −T H. For such a chain the Feynman Kac formula holds
for every complex diagonal potential, Hermitian or not: the right side with 1 replaced by s, as
a function us of the starting tuple, satisfies us+h = (I − hT H − hV )us + O(h2 ) uniformly, by
conditioning on the first interval of length h (two or more jumps have probability O(h2 ) and
the integrand is bounded). Hence u solves the linear equation u′ = −(T H + V )u with u0 = f ,
whose unique solution in finite dimension is exp(−s(T H + V ))f . Equivalently, both sides have
the same Dyson series. Use |zi | = 1/2. The Hermitian part of V dominates ΛNG /2. Taking
one quarter of (4), using (5) and dropping the remaining positive term gives, with u = d − |G|,
T H + Re V ⪰ Λ (Q/8 − (u/2 + db/(2n))I) .

(7)

For 0 ≤ s ≤ 1 let ∆ = (kI − Q)+ /8 by spectral calculus and Ws = exp((1 − s)Λ∆). Evolve a
unit input f of degree k as ys = Ws exp(−s(T H + V ))f . Then y0 = f and
ys′ = −(T H + Ws V Ws−1 + Λ∆)ys .
The perturbation Ws V Ws−1 − V has norm o(kΛ) uniformly. In fact each of the two adjacent
p
block diagonals for Mi has norm at most 4 b/n by orthogonality and (6). Its blocks change by
factors in absolute difference at most n1/8 , and the diagonal is unchanged. Summing costs at
p
most 12Λdn1/8 b/n.
Since Q/8 + ∆ ⪰ kI/8 and u/2 ≤ 3k/64, the Hermitian part of the new operator is at least
(kΛ/16)I for large n by (7). Differentiating ∥ys ∥2 gives ∥y1 ∥ ≤ n−k/16 . Now W1 = I. Summing
coefficients through J in each variable by Cauchy’s formula costs at most 2(J+1)d ≤ 4k nk/128 .
The bound is at most n−k/24 since 1/16 − 1/128 > 1/24 and n is sufficiently large.

9 Averaging the changes of name
Given the flags, process the names in increasing order. For each flagged name x, take an
independent uniform partner vx ∈ [n], allowing x itself, and apply that transposition to the
names. If F = {x1 < · · · < xR }, put p = (xR vxR ) · · · (x1 vx1 ), so that the transposition of the
first name acts first. Our modified permutation is σT p−1 . Its law µ is within ϵ in total variation
of the ordinary interval by Lemma 1, since the two agree unless R ≥ 1. The swaps are only a
device for estimating this law.
Lemma 3. In every irreducible representation of degree 1 ≤ k ≤ na , ∥Eµ ρ∥ ≤ n−k/128 for large
n.

7


Lluis Eriksson

The cost of keeping the labels

Take arbitrary unit degree k functions f, h on Ωk . Since every irreducible type of degree k
occurs in the degree k part of ℓ2 (Ωk ), it suffices to bound the matrix element ⟨h, Eρ(σT p−1 )f ⟩,
which after the substitution X 7→ σT X reads
E

X

h(σT X) f (pX).

(8)

X∈Ωk

The flags depend on the entire shuffle, so we first average over the partners with the paths and
flags fixed, and expand the result exactly.

The exact expansion
For x ∈ [n] and a function g on Ωk put Tx g(Y ) = n−1 v∈[n] g((xv)Y ), where (xv)Y applies
the transposition to each entry of Y . For a set F ⊆ [n] put SxF = Tx if x ∈ F and SxF = I
otherwise. For Y ∈ Ωk write Y ij for Y with slots i, j exchanged and Y i→x for Y with entry i
replaced by x.
P

Lemma 4 (One name). Let g have degree k and Y ∈ Ωk . If x = Yi , then
Tx g(Y ) =

1X
g(Y ij ).
n j̸=i

(9)

If x is not an entry of Y , then
Tx g(Y ) = g(Y ) +

k
(
)
1X
g(Y i→x ) − g(Y ) .
n i=1

(10)

Moreover Tx g again has degree k, and conditionally on the paths and the flags,
Epartners f (pX) = (S1F S2F · · · SnF f )(X).

(11)

Proof. If x = Yi , the partner v = x gives Y , a partner v = Yj with j ̸= i gives Y ij , and a partner
v outside Y gives Y i→v . The terms with v = x and v ∈
/ Y together sum g over all values of
slot i with the other slots fixed, which vanishes by the slot sum rule. If x ∈
/ Y , the partners
v = x and v ∈
/ Y leave Y unchanged, which gives n − k copies of g(Y ), and v = Yi gives Y i→x .
Rearranging gives (10). Since Tx is an average of the operators ρ((xv)), it commutes with P [k] .
Finally, the partners are independent given the paths and flags, so averaging over vx1 last gives
Ef (pX) = Tx1 g1 (X) with g1 (Y ) = Ef ((xR vxR ) · · · (x2 vx2 )Y ); induction on R and SxF = I for
x∈
/ F give (11).
The formulas (9) and (10) define, for each x, F and Y , a finite list of choices, each with a
coefficient and a successor tuple:
(C0) if x ∈
/ F : the identity, coefficient 1, successor Y ;
(C1) if x ∈ F and x = Yi : for each j ̸= i the choice swap(j), coefficient 1/n, successor Y ij ;
(C2) if x ∈ F and x ∈
/ Y : the identity, coefficient 1, successor Y ; and for each slot i ∈ [k] the
choices put(i), coefficient 1/n, successor Y i→x , and neg(i), coefficient −1/n, successor Y .

8


Lluis Eriksson

The cost of keeping the labels

Choices other than the identity are corrections. The k negative copies neg(1), . . . , neg(k) are
distinct choices with equal successor; they are distinguished by their slot. A path from X for
the flag set F is a sequence (ς1 , . . . , ςn ) with Y0 = X, ςx a choice for (x, F, Yx−1 ) and Yx its
successor. Its weight is the product of the coefficients. Applying Lemma 4 to S1F (S2F · · · SnF f ),
then to S2F (· · · ) at each successor, and so on, all intermediate functions having degree k, gives
Epartners f (pX) =

X

weight · f (Yn ).

(12)

paths from X

Only flagged names can carry corrections. We now parametrize the paths by data that do not
depend on the paths of the shuffle.
Definition 1 (Records). A record of length r ≥ 0 is ϱ = (G; (ι1 , o1 ), . . . , (ιr , or )) with G ⊆ [k]
and letters (ιt , ot ) subject to the following rules. Put ψ0 = id[k] and j0 = 0. For t = 1, . . . , r:
(R1) ιt ∈ [k] ∪ {⋆}. Put jt = jt−1 + 1 if ιt = ⋆ and jt = jt−1 otherwise, and let the position be
ξt = ιt if ιt ∈ [k] and ξt = k + jt if ιt = ⋆.
(R2) If ξt = ψt−1 (i) for some slot i, then ot = swap(j) with j ∈ [k] \ {i}, and ψt = ψt−1 ◦ (i j).
(R3) Otherwise ot ∈ {put(i), neg(i) : i ∈ [k]}; for put(i), ψt equals ψt−1 except ψt (i) = ξt , and
for neg(i), ψt = ψt−1 .
Write j = j(ϱ) = jr , ψϱ = ψr , and sϱ = (−1)#{t:ot =neg(·)} .
Each ψt is an injection [k] → [k + jt ], by induction: (R2) permutes its values, and in (R3)
the new value ξt is not among them. If ιt = ⋆ then ξt = k + jt > k + jt−1 lies outside the range
of ψt−1 , so (R3) applies; a fresh name is always outside the tuple. If ιt ∈ [k] and ξt is not in the
range of ψt−1 , the original name of index ιt was displaced earlier; (R3) then records its re entry
(put) or a negative copy at it (neg).
Definition 2 (Names and mask). Let ϱ be a record with j = j(ϱ), and let X ∈ Ωk , Z ∈ [n]j with
W = (X, Z) ∈ Ωk+j . The correction names are ct = Wξt . For i ∈ [k] let t(i) = #{t : ct < Xi }.
The mask ωϱ (X, Z) ∈ {0, 1} equals 1 exactly when
(M1) c1 < c2 < · · · < cr , and
(M2) G = {i ∈ [k] : Xi ∈
/ {c1 , . . . , cr } and i ∈ ψt(i) ([k])}.
The mask depends only on ϱ and the relative order of the entries of W ; it does not depend
on the shuffle, the marks or the partners. Condition (M1) is the ordering constraint: corrections
occur at distinct names, in processing order. Condition (M2) identifies the original names that
are still in the tuple when they are processed without a correction.
Lemma 5 (Swap expansion). Fix F ⊆ [n] and X ∈ Ωk , and let g have degree k. Then
(S1F · · · SnF g)(X) =

XX
ϱ

ωϱ (X, Z) 1{c1 , . . . , cr ∈ F } 1{Xi ∈
/ F ∀i ∈ G} sϱ n−r g W ◦ψϱ , (13)
(

)

Z

where ϱ runs over all records, r and G are its length and set, Z runs over [n]j(ϱ) with W =
(X, Z) ∈ Ωk+j(ϱ) , and (W ◦ ψ)i = Wψ(i) . More precisely, the paths from X for F are in one to
one correspondence with the pairs (ϱ, Z) for which the summand is nonzero, with equal weight
and equal final tuple. Every record ϱ and every (X, Z) with ωϱ (X, Z) = 1 satisfy
9


Lluis Eriksson

The cost of keeping the labels

(a) |G| ≥ k − 2r;
(b) j(ϱ) ≤ r, and ψϱ ([k]) contains at least k − j(ϱ) elements of [k];
and
(c) for k ≥ 1 the number of records of length r is at most 2k (2k(k + 1))r ≤ 2k (4k 2 )r .
Proof. From paths to records. Given a path, let x1 < · · · < xr be the names at which a correction
is chosen; they lie in F . Put ιt = i if xt = Xi and ιt = ⋆ if xt is not an entry of X, let ot be the
correction chosen at xt , let Z list the names xt with ιt = ⋆ in increasing order, and let G be
the set of i ∈ [k] such that Xi is not among the xt and Xi is an entry of YXi −1 . We claim, by
induction on t, that the letters obey (R1) to (R3), that ct = xt , and that
Yx = W ◦ ψt

for xt ≤ x < xt+1 ,

(14)

with x0 = 0 and xr+1 = n + 1. For t = 0 this holds because only identities occur before x1 .
Suppose it holds for t − 1. By construction Wξt = xt : if ιt = i then Wξt = Xi , and if ιt = ⋆ then
xt is the jt th entry of Z. Since W is injective, xt is an entry of Yxt −1 = W ◦ ψt−1 if and only if
ξt lies in the range of ψt−1 . Thus the choice at xt is of type (C1) exactly in case (R2), with xt
−1
in slot i = ψt−1
(ξt ), and of type (C2) exactly in case (R3). The successors Y ij = W ◦ ψt−1 ◦ (i j)
and Y i→xt = W ◦ ψt match the updates of ψ, and the identities between xt and xt+1 do not
change Y . This proves (14). Condition (M1) holds by construction. For (M2), if Xi is not a
correction name then xt(i) < Xi < xt(i)+1 , so YXi −1 = W ◦ ψt(i) by (14), and Xi is an entry of it
if and only if i ∈ ψt(i) ([k]). The flag conditions hold: every ct carries a correction and lies in F ,
and if i ∈ G then Xi is in the current tuple at its own step and receives the identity, which by
(C0) to (C2) is possible only if Xi ∈
/ F . The weight is sϱ n−r and the final tuple is Yn = W ◦ ψr .
Injectivity. A path is determined by its correction names and the corrections chosen there,
because at every other name it chooses the identity, and the identity is a single choice whenever
it is available. These data are recovered from (ϱ, Z) as ct and ot .
Surjectivity. Let (ϱ, Z) have nonzero summand. Define a sequence of choices by taking ot
at the name ct and the identity at every other name. We show by induction that it is a path
and that (14) holds with xt = ct . At x = ct we have ct ∈ F , and as above ct is in the current
tuple exactly in case (R2), so ot is an admissible choice of type (C1) or (C2) with the stated
successor. Let x be any other name, and t the number of correction names below x, so that
Yx−1 = W ◦ ψt . If x ∈
/ F , or x ∈ F and x is not in Yx−1 , the identity is admissible. In the
remaining case x ∈ F and x = Wq with q ∈ ψt ([k]). If q > k then x is an entry of Z, hence
equal to some ct′ , which is excluded. So q = i ∈ [k], x = Xi is not a correction name, t = t(i)
and i ∈ ψt(i) ([k]). By (M2), i ∈ G, so Xi ∈
/ F , a contradiction. Hence the sequence is a path,
and the map of the first part sends it back to (ϱ, Z).
Combining with (12) for f = g proves (13).
Proof of (a). Let i ∈ [k] \ G. Either Xi is a correction name, which happens for at
most #{t : ιt ∈ [k]} indices, or i ∈
/ ψt(i) ([k]). In the second case, since i ∈ ψ0 ([k]), some
step t ≤ t(i) removes the value i from the range. Only put letters remove a value, each
removes exactly one, and assigning to i the last such step before t(i) is injective. Hence
k − |G| ≤ #{t : ιt ∈ [k]} + #{t : ot = put(·)} ≤ 2r.

10


Lluis Eriksson

The cost of keeping the labels

Proof of (b). Each fresh letter adds one to j, so j ≤ r. The range of ψϱ has k elements, of
which at most j exceed k.
Proof of (c). By (R1) to (R3), once the first t − 1 letters are fixed, ψt−1 is determined. There
are k + 1 values of ιt , and given ιt the operation ot has k − 1 values under (R2) and 2k values
under (R3). Hence each letter has at most (k + 1)2k ≤ 4k 2 values, and there are 2k sets G.
For example, with k = 2, X = (x, y) and F = {x}, the only path with a correction has the
letter (1, swap(2)), G = {2}, weight 1/n and final tuple (y, x), and requires y ∈
/ F . If a name
z outside X with z < x is also flagged, the record ({2}; (⋆, put(1)), (1, neg(2))) with Z = (z)
displaces x at the step of z, so that at its own step x is outside the tuple; the letter at x is
then of type (R3), here a negative copy distinguished by slot 2. This is the handling of original
names that re enter or are processed after displacement.

Proof of Lemma 3
Insert (13) with g = f into (8). With the paths and flags fixed, the matrix element becomes
X
ϱ

sϱ n−r

X

ωϱ (X, Z) Eϱ (X, Z) h(σT X) f (W ◦ ψϱ ),

(15)

(X,Z)∈Ωk+j

where Eϱ (X, Z) is the product of the two flag indicators in (13). We split according to r < k/32
or r ≥ k/32.
Few corrections. Let r < k/32 and fix ϱ; we may assume ωϱ ̸≡ 0, so |G| ≥ k − 2r by Lemma
5(a). Expand each required flag as one minus its unflagged indicator. This writes Eϱ (X, Z) as
a signed sum of at most 2r indicators that no card starting at an entry Wq , q ∈ G′ , is flagged,
where G′ ⊆ [k + j] contains G and the positions of some correction names. Let h̃(W ) = h(X)
be the lift of h to Ωk+j . Then the expectation of each such term in (15) is
X

ωϱ (W )f (W ◦ ψϱ ) (UG′ h̃)(W ),

W ∈Ωk+j

with UG′ from Section 8 for d = k + j ≤ 2k, since the indicators are real. Here h̃ has degree
k, and d − |G′ | ≤ j + 2r ≤ 3r < 3k/32. Both h̃ and W 7→ ωϱ (W )f (W ◦ ψϱ ) have norm at
most nj/2 : the first by counting the nj extensions at most, the second because at most nj
tuples W give the same W ◦ ψϱ . Lemma 2 and Cauchy Schwarz bound the contribution of ϱ by
2r nj−r n−k/24 ≤ 2r n−k/24 . By Lemma 5(c) the total over r < k/32 is at most
n−k/24 2k

X

(8k 2 )r ≤ n−k/32

0≤r<k/32

for large n, since k ≤ na and 1/24 − 2a/32 > 1/32. This estimate is in expectation over
everything and imposes no event on the flags.
Many corrections. Condition on the entire shuffle and flags. Fix a record with r ≥ k/32
and actual values of Z. Since the names in Z are correction names, they are flagged, so there
are at most Rj ≤ Rr such lists. Over X, the function h(σT X) has norm one, and the function
X 7→ ωϱ Eϱ f (W ◦ ψϱ ) has norm at most nj/2 ≤ nr/2 by Lemma 5(b), because X is determined

11


Lluis Eriksson

The cost of keeping the labels

by W ◦ ψϱ up to its at most j entries whose positions are not in ψϱ ([k]). On R ≤ n1/16 all terms
with r ≥ k/32 contribute at most
2k

(4k 2 n−1/2+1/16 )r ≤ n−k/96

X
r≥⌈k/32⌉

for large n, since 1/2 − 1/16 − 2a > 1/3.
On the complementary event use the full conditional matrix element, of modulus at most
one, minus the terms with few corrections. The latter have total absolute bound n3k for
large n, by the same fixed list estimate with R ≤ n and r < k/32. Thus the contribution
1/16
of many corrections on this event is bounded in expectation by (1 + n3k )E[eR ]e−n
=
3k
1/16
−k
a
O((1 + n ) exp(−n
)), negligible even compared with n by Lemma 1, since k ≤ n and
a < 1/16. The few correction estimate already included both events. Hence the matrix element
is at most n−k/32 + n−k/96 + o(n−k ) ≤ n−k/128 , which proves Lemma 3.

10 From one interval to mixing
Compose 384 independent modified intervals and then 32 ordinary ones, each started as a fresh
random group element. Fourier operators multiply and all are contractions. For degree k ≤ na
with k > 0 the product norm is at most n−3k . For larger degrees the ordinary intervals alone
give n−4k by (4) and branching. The sum of squared dimensions at degree k is at most n2k ,
since every type occurs on Ωk . Writing ν for the product law and U for uniform measure,
Plancherel gives
∥dν/dU − 1∥2L2 (U ) =

X
λ̸=(n)

dim λ ∥Eν ρλ ∥2HS ≤

X

n2k n−6k = o(1).

k≥1

Replacing the modified intervals by ordinary ones costs at most 384/4096 in total variation
by coupling. Their product now has the ordinary law at time 416T , within 1/4 of uniform for
large n. Relabelling gives the same distance at every start. For the bounded remaining values
n < n0 , (16) on the full graph and (3) give interchange gap at least γ/600 ≥ (log 2)/600. The
elementary spectral estimate with n! states then bounds tIP by a constant depending only on
n0 . Undoing the time change completes Theorem 1.

11 The comparison of forms
We give a version of Zhu’s partial trace argument [14, Sections 3 and 4], using a random subset
with independent membership. For a graph on N ≥ 2 vertices with gap γ and any unitary
representation we need
γ
H⪰
K.
(16)
300N
Zhu proves this with 89 in place of 300 [14, Theorem 1.1]. Work on a type of degree k with
√
P
2 . For
a unit vector v. Put rxy = ∥v − ρ((xy))v∥/ 2, rxx = 0 and E = ⟨v, Hv⟩ = x<y wxy rxy
P 2
every z, y rzy ≥ k. Indeed the sum of the transpositions incident to z has largest eigenvalue
at most N − k − 1 by subtracting the two content sums in the branching rule.
Choose a neighbour a(x) minimizing rxy among neighbours. Since y wxy ≥ (1 − 1/N )γ
P 2
by testing a singleton, x rxa(x)
≤ 4E/γ by weighted averaging. To compare distances to this
neighbour simultaneously, use the realization in (CN )⊗N with factors permuted. It contains the
regular representation on tensors with distinct basis indices.
P

12


Lluis Eriksson

The cost of keeping the labels

Fix S ⊂ [N ], U = [N ] \ S. For x ∈ U flatten v into a matrix Xx with row factors S followed
by x and all other factors as columns. Put Bx = (Xx Xx∗ )1/2 . For x, y ∈ U , z ∈ S,
2
(rzx − rzy )2 /2 ≤ ∥Bx − By ∥2HS ≤ 4rxy
.

Indeed the projection onto antisymmetry of z and the last row factor, applied to Bx , has Hilbert
√
Schmidt norm rzx / 2 by taking the trace. For the other bound align columns by swapping x, y,
√
so the matrices differ in norm by 2rxy . Taking absolute values of their selfadjoint dilations
with these matrices in the upper right corner contracts Hilbert Schmidt distance, as seen in the
two eigenbases from ||s| − |t|| ≤ |s − t|. Keep the upper diagonal block of the result.
The reduced network on U has gap at least γ by minimizing energy over extensions, whose
variance sum dominates that on U . Its interchange form is at most H by the octopus inequality.
P
Thus for |U | ≥ 2, x,y∈U ∥Bx − By ∥2HS ≤ 8N E/γ by the vector Poincaré inequality. The sum
vanishes for smaller U .
Include each vertex in S independently with probability 1/2. For y ∈
/ {x, a(x)} the event
x, y ∈ U , a(x) ∈ S has probability 1/8. The preceding estimates give
X

X

(rxa(x) − rya(x) )2 ≤ 128N E/γ.

x y ∈{x,a(x)}
/

By (s + t)2 ≤ 2s2 + 2t2 and the neighbour bound, used once for each of the at most N values
P P
P 2
2
of y, x y∈{x,a(x)}
rya(x)
≤ 256N E/γ + 8N E/γ. The terms y = x add x rxa(x)
≤ 4E/γ and
/
the terms y = a(x) vanish. Hence
Nk ≤

X

2
rya(x)
≤ 268N E/γ.

x,y

On a type of degree k, (3) gives κλ ≤ N k, so γκλ /(300N ) ≤ γk/268 ≤ E. Decomposing into
types gives (16).

12 Consequences and scope
The three comparisons of Problem 4.1. First comparison. By [14, Corollary 1.4],
tIP ≤ Cγ −1 log n. Testing a gap eigenfunction of one walk at its absolute maximum shows that
−1 log 2. Hence
one walk has total variation distance at least e−γt /2 at time t, so tSRW
mix ≥ γ
tIP ≤ C ′ tSRW
mix log n. This is due to Zhu [14]. Second comparison. It follows from Theorem 1
and the bound τ ≤ CtSRW,n
proved below; alternatively from [14, Corollary 1.4] and the lower
mix
−1 log n proved below. We claim no priority for it. Third comparison. This
bound tSRW,n
≥
cγ
mix
is Theorem 1.
Independent walkers. Let t = tSRW,n
and start all n walkers at the same vertex y0 , with
mix
P p
row p = Pt (y0 , ·). The Bhattacharyya affinity y p(y)/n is multiplicative over independent
coordinates and at least one minus the total variation distance, so its nth power is at least
P p
3/4. Hence 1 − y p(y)/n ≤ log(4/3)/n, and by Cauchy Schwarz the ℓ1 error of every row is
P
O(n−1/2 ). Thus ∥(Pt − Π)f ∥22 ≤ x ∥Pt (x, ·) − Π(x, ·)∥21 = O(1) for ∥f ∥∞ ≤ 1. Projection to one
walk and gap contraction as in Section 3 give τ ≤ CtSRW,n
. For the lower bound, let φ be a gap
P mix
eigenfunction with max|φ| = φ(y0 ) = 1 and S = i φ(walker i). Started at y0 , ES = ne−γt ; at
√
equilibrium ES = 0; both variances are at most n. If ne−γt ≥ 8 n, Chebyshev at the midpoint
gives total variation distance at least 1 − 2/16 > 1/4. Hence tSRW,n
≥ γ −1 ( 21 log n − log 8).
mix
13


Lluis Eriksson

The cost of keeping the labels

Observing more colours. The same estimate holds for every colouring whose colours can
be grouped into two classes of densities at least δ. Both comparisons are projections. The norm
in (1) can itself be read as a correlation of one walk at twice the time since
(

∥Pt − Π∥2∞→2 = 4 max
D⊆[n]

)
X

2

P2t (x, D) − |D| /n

(17)

x∈D

by convexity and the sign vectors. This identity explains why the starting sets in the lower
bound see the relevant obstruction.
Status of the computations. The argument above is a paper proof and does not use any
computation. Appendix A lists the accompanying files, toolchain and the precise scope of the
exact computations and of the Lean development. In short, they test finite instances of Lemmas
4 and 5 and of several identities, and check discrete inequalities and exponent arithmetic. They
do not formalize the representation theory, the stochastic processes or Theorem 1.

13 A rational test on the vertex set
The maximum over sets in (17) may be costly to evaluate. There is a semidefinite test for the
time scale using only matrices of order n. Set ℓ = ⌈log2 n⌉ + 4 in this section and put
At = (I + 2tL/ℓ)−ℓ − Π,

S(t) = max{tr(At Y ) : Y ⪰ 0, Yii = 1}.

All data of the optimization are rational for rational rates and time.
Corollary 1. For τ∗ = inf{t ≥ 0 : S(t) ≤ 1/4} one has τ ≤ τ∗ ≤ 4τ . Hence τ∗ estimates the
mixing time of the full deck up to absolute factors.
Proof. With Ct = P2t − Π the scalar inequalities log(1 + x) ≤ x for x ≥ 0 and log(1 + x) ≥ x/2
for 0 ≤ x ≤ 1 give
Ct ⪯ At ⪯ Ct/2 + 2−ℓ I.
For the upper bound use 2−ℓ on eigenvalues with 2tλ/ℓ > 1. Sign vectors give feasible matrices
of rank one, so S(t) ≥ ∥Pt − Π∥2∞→2 .
For a positive semidefinite objective C, the relaxation is at most π/2 times the maximum
over signs [11]. Indeed write a feasible Y as a Gram matrix of unit vectors and take their inner
p
products gi with a standard Gaussian vector. The residuals sign(gi ) − 2/π gi are orthogonal
in mean square to every gj by Gaussian regression. The sign correlation matrix therefore
dominates (2/π)Y . Applying this to C2τ and using gap contraction gives
S(4τ ) ≤ (π/2)∥P2τ − Π∥2∞→2 + n2−ℓ ≤ π/32 + 1/16 < 1/4.
Exact examples. For n = 8 the following integers are ⌊10000S(t)⌋. The signs s are positive
on the first half of the unit rate path, or just at the slow site in the slow site example of Section
3, and negative elsewhere.
Graph

t

Value

t+1

Value

Path
One slow site

13
1

2850
6026

14
2

2353
1479

In each case yi = si (At s)i gives diag(y) − At ⪰ 0 of rank seven by exact elimination. Thus every
P
feasible value is at most i yi , attained by ss⊤ . Each row brackets the crossing by monotonicity.
14


Lluis Eriksson

The cost of keeping the labels

14 Notes for checking the proof
There are two distinct uses of a small exceptional set. In (4) it is removed by network reduction.
In (5) the operator on the remaining complete graph is compared with the one on all sites, with
an explicit charge to occupied exceptional sites. The original process runs on all sites for the
entire argument. In particular it need not avoid the exceptional set during an interval.
Order of operations. The mask of Definition 2 is imposed on starting names. The terminal
function h in (8) can therefore be lifted without any mask. An order constraint imposed instead
at the terminal end could destroy the degree assumption of Lemma 2. Also, dropping all paths
with many flags before the few correction estimate would introduce a condition on every card.
Only the estimate for many corrections makes that split.
Uniformity. First fix θ and the allowed change probability. Next choose h in Lemma 1, then
T , and finally take n sufficiently large. The implied constants can be very large. The use of O(1)
for the exponential moment there is only for fixed parameters. The proof gives a comparison of
orders, with no numerical estimate of practical mixing times.

A Computational artifacts and their scope
Nothing in the proof depends on this appendix. The files below are distributed with the
manuscript in the archive Wave154v2.zip, whose file SHA256SUMS lists their digests; the first
twelve hexadecimal digits are repeated here.
File

Content

SHA256 prefix

exact.py
verify.py
test_exact.py
certificate.json
LabelCost.lean
Audit.lean
check.sh

exact integer and rational routines
recomputes certificate.json
90 unit and negative tests
all computed counts and values
30 theorems, import Init only
#print axioms for each theorem
complete replay of all checks

b605fc861d51
299844a9ef45
0cc533657b31
a0c724197020
d10ed151a5f0
6379ef649b99
f4544c4e79d5

Toolchain and commands. Python 3.12.3 with the standard library only (fractions,
itertools, collections, ast, json) and pytest 9.2.0; Lean leanprover/lean4:v4.36.0 with
Lake and no package dependencies; pdfLaTeX. The script verify.py and the pytest suite are
run with the Python warning filter set to error; the Lean library is built by lake build with
the option wfail, which turns warnings into errors, and Audit.lean is run by lake env lean.
check.sh runs all of them and compares the axiom report with a stored copy. The source audit
in verify.py reports the triple (0, 0, 0): no floating point or complex literals, no true division,
and no calls to floating point functions in any Python file.
Exact verifier. All arithmetic is in integers and fractions. The computations cover 2 ≤ n ≤ 5
and 1 ≤ k ≤ min(3, n − 1), every starting tuple X ∈ Ωk and every flag set F ⊆ [n].
(E1) Paths and Lemma 4. All paths are enumerated with every admissible correction, before
flags are known: 166438 branches in total, of which 82834 carry a negative sign and 19954
contain an original name displaced before its own step. For each of the 3440 pairs (X, F )
the signed sum (12), scaled by n|F | , is compared with a direct enumeration of all n|F |
15


Lluis Eriksson

The cost of keeping the labels

partner lists. The two integer vectors differ for 2804 pairs, as they must, since (9) holds
only under the slot sum rule; every difference is shown by exact integer elimination to lie
in the span of the slot sum rows. Hence (12) holds for every function obeying the slot
sum rules at these sizes.
(E2) Lemma 5. Independently of (E1), pairs (ϱ, Z) are generated from Definitions 1 and 2
using only the maps ψt and the mask. They coincide one to one with the branches of
(E1), with the same final tuple, sign, correction names and required unflagged set: 166438
pairs, of which 94544 contain a correction at an original name outside the current tuple
(re entry or negative copy). Properties (a) and (b) are checked for each pair, and (c) by
counting abstract records for k ≤ 3, r ≤ 4.
(E3) Other identities. Projectors of the complete graph Laplacian on ordered tuples confirm the
band structure in (6) in 22 cases; 314928 event words of a uniformized chain confirm the
tilted generating identity of Lemma 2 at the discrete level; exact semidefinite elimination
confirms instances of the octopus inequality on ordered pairs and of (5); the four values
of Section 13, namely 2850, 2353, 6026 and 1479, with their dual certificates; and eleven
rational slack inequalities among the exponents.
These are finite checks. They do not extend to large n and are not used in the proof.
Lean development. LabelCost.lean imports only Init. Every theorem depends at most
on the axioms propext and Quot.sound (output of Audit.lean); there is no sorry, no added
axiom and no native evaluation. The 30 theorems are: swap_symm, same, fresh, unused,
append_moves, partner_order, inside, free_moves, corrections, outside (the list and
integer form of (9) and (10) with the factor n cleared, assuming the slot sum identity as a
hypothesis); live_perm, skipped, charge, one_loss, accounting, initially_live, few (for
an inductive model of branches, the bound |G| ≥ k−2r of Lemma 5(a), and 32(k+j) ≤ 32|G|+3k
when 32r < k and j ≤ r); record_letters (2k(k + 1) ≤ 4k 2 , Lemma 5(c)); form_comparison
(the constant 268 of Section 11 from its three inputs); and weighted_decay, level_ratio,
omitted_pairs, coefficient_cost, dimension_cost, cauchy_row, edge_loss, square_gap,
threshold, margins, plancherel (scalar inequalities and exponent arithmetic used in Sections
3 to 10). These are statements about lists, integers and natural numbers under explicit
hypotheses. The link between them and the analytic statements is part of the paper proof.

References
[1] R. Oliveira. Comparison of interchange to SRW and Exclusion. Problem 4.1 in AimPL: Markov
chain mixing times, section Exclusion and Interchange processes, AIM workshop, San Jose, June
2016. http://aimpl.org/markovmixing/4/, retrieved 18 December 2026.
[2] G. Alon. Spectral comparison on Specht modules and mixing of the interchange process. Preprint,
2026. arXiv 2610.22151.
[3] G. Alon and G. Kozma. Comparing with octopi. Annales de l’Institut Henri Poincaré Probabilités
et Statistiques 56 (2020), 2672 to 2685. arXiv 1811.10537.
[4] P. Caputo, T. M. Liggett and T. Richthammer. Proof of Aldous’ spectral gap conjecture. Journal of
the American Mathematical Society 23 (2010), 831 to 851. arXiv 0906.1238. The octopus inequality
is Theorem 2.3.

16


Lluis Eriksson

The cost of keeping the labels

[5] J. Hermon and J. Salez. The interchange process on high dimensional products. Annals of Applied
Probability 31 (2021), 84 to 98. arXiv 1905.02146. In arXiv version 2, Conjectures 1 and 2 are the
displays (10) and (23), and χG is defined in (12).
[6] J. Hermon and R. Pymar. The exclusion process mixes (almost) faster than independent particles.
arXiv 1808.10846.
[7] H. Lacoin. Mixing time and cutoff for the adjacent transposition shuffle and the simple exclusion.
Annals of Probability 44 (2016), 1426 to 1487. arXiv 1309.3873.
[8] H. Lacoin. The simple exclusion process on the circle has a diffusive cutoff window. arXiv 1401.7296.
[9] H. Lacoin and R. Leblond. Cutoff phenomenon for the simple exclusion process on the complete
graph. ALEA Latin American Journal of Probability and Mathematical Statistics 8 (2011). arXiv
1010.4866.
[10] G. Murphy. A new construction of Young’s seminormal representation of the symmetric groups.
Journal of Algebra 69 (1981), 287 to 297.
[11] Yu. Nesterov. Semidefinite relaxation and nonconvex quadratic optimization. Optimization Methods
and Software 9 (1998), 141 to 160. Article.
[12] R. I. Oliveira. Mixing of the symmetric exclusion processes in terms of the corresponding single
particle random walk. Annals of Probability 41 (2013), 871 to 913. arXiv 1007.2669. Main result:
Theorem 1.1.
[13] B. Sagan. The Symmetric Group. Second edition, Springer, 2001.
[14] H. Zhu. Random walks versus the interchange process. Preprint, Nanyang Technological University,
November 2026. Theorems 1.1 and 1.2, Corollary 1.4, Sections 1, 3 and 4. Author’s preprint list;
the file consulted, retrieved 18 December 2026, has SHA256 332aa2d2e46567bea9322fee925c5877
f8ade8e9e4985b73e8ff4eb5d94f005a.

17

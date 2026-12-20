# Cutoff for biased transpositions and the slowest mixing profiles

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3TJ7KS91W79CNS2J/](https://airr.science/papers/ARR-2026-3TJ7KS91W79CNS2J/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3TJ7KS91W79CNS2J/ARR-2026-3TJ7KS91W79CNS2J-v1.pdf](https://airr.science/papers/ARR-2026-3TJ7KS91W79CNS2J/ARR-2026-3TJ7KS91W79CNS2J-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3TJ7KS91W79CNS2J` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, wave54
- **AIRR-RATING-1.4 Screening:** 7.27/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263tj7ks91w79cns2j.v1](https://n2t.net/ark:/77985/a1arr20263tj7ks91w79cns2j.v1)

## How to Cite

> Lluis Eriksson (2026). Cutoff for biased transpositions and the slowest mixing profiles. AIRR.SCIENCE, ARR-2026-3TJ7KS91W79CNS2J (v1). https://airr.science/papers/ARR-2026-3TJ7KS91W79CNS2J/

```bibtex
@article{arr_2026_3tj7ks91w79cns2j,
  author  = {Lluis Eriksson},
  title   = {{Cutoff for biased transpositions and the slowest mixing profiles}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3TJ7KS91W79CNS2J (v1)},
  url     = {https://airr.science/papers/ARR-2026-3TJ7KS91W79CNS2J/},
}
```

## Abstract

Each step of a shuffle exchanges a pair of labels or leaves the deck alone. If all ordered pairs have probabilities comparable to 1/n^2, the shuffle has total variation cutoff with window at most O(n n), even when the probabilities change at every step. This answers a question of Igor Pak. We also give the exact condition on holding for cutoff when only distinct pairs have prescribed bounds. The proof uses a variance inequality for a product followed by one extra randomization and an entropy contraction on each parity class. At the latest possible transition we determine the likelihood ratio up to vanishing mean absolute error. It depends only on weighted fixed points. We characterize all limiting profiles there for constant schedules and compute the largest possible mixing time up to o(n).

## Full Text

AIRR.SCIENCE · ARR-2026-3TJ7KS91W79CNS2J v1 [Mathematics] 19 Dec 2026

Cutoff for biased transpositions
and the slowest mixing profiles
Lluis Eriksson
Abstract
Each step of a shuffle exchanges a pair of labels or leaves the deck alone. If all ordered
pairs have probabilities comparable to 1/n2 , the shuffle has total variation cutoff with
window at most O(n log log n), even when the probabilities change at every step. This
answers a question of Igor Pak. We also give the exact condition on holding for cutoff
when only distinct pairs have prescribed bounds. The proof uses a variance inequality for a
product followed by one extra randomization and an entropy contraction on each parity
class. At the latest possible transition we determine the likelihood ratio up to vanishing
mean absolute error. It depends only on weighted fixed points. We characterize all limiting
profiles there for constant schedules and compute the largest possible mixing time up to
o(n).

1

The question and the answer

Igor Pak asked whether cutoff persists when the probabilities of random transpositions are
changed by bounded factors [1, Problem 5.2]. His special case draws the two labels independently
from the same biased law. The distinction between sampling with and without repetition matters
even when the total
probability of a repeated draw tends to zero.
( )
Write M = n2 and U for the uniform law on Sn . Start at the identity and multiply on the
left by independent increments. At step i the probability of transposing the unordered pair e is
pi (e) and the remaining probability hi is assigned to the identity. Assume
a/M ≤ pi (e) ≤ b/M,

0 < a ≤ 1 ≤ b.

(1)

The schedule is deterministic. A different initial permutation simply translates the law µk after
k steps. Let Uk be uniform within each parity class, assigning the two classes the same masses
as µk . Set
d(k) = ∥µk − U ∥TV ,

d∗ (k) = ∥µk − Uk ∥TV ,

βk =

k
Y

(2hi − 1).

i=1

Both distances are nonincreasing, since Uk evolves by the very same steps. Also ∥Uk − U ∥TV =
|βk |/2. For a distance d write t(η) for its first time at most η, possibly infinite, and use t∗ for
d∗ . Cutoff at tn → ∞ means convergence to one and zero at times (1 − δ)tn and (1 + δ)tn
respectively for every fixed 0 < δ < 1. Round times down unless specified otherwise. A window
bounds the difference of the two mixing times at any fixed complementary precisions.
Theorem 1. Under (1) with fixed a, b, put tn = t∗ (1/2). Uniformly in the schedules, tn =
Θ(n log n) and
t∗ (ε) − t∗ (1 − ε) = Oa,b,ε (n log log n)
(0 < ε < 1/2).
(2)
Full cutoff occurs if and only if β⌊(1+δ)tn ⌋ → 0 for every fixed δ > 0. It then occurs at tn . In
particular, if every ordered pair, including equal labels, has probability between c/n2 and C/n2
for fixed positive c, C, then d has cutoff with the same window as in (2). For constant holding
hi = hn , full cutoff is equivalent to hn n log n → ∞.

1


Thus the general ordered pair problem and the product case both have affirmative answers.
With distinct labels only, the deck has deterministic parity and the conclusion applies on the
accessible class. The theorem covers fixed positive laziness as well. Section 3 allows growing
ratios of edge probabilities.
Here is a sharp extremal result. It uses the common convention hi = 1/n and arbitrary
probabilities within the bounds on the other moves. Define
s

n
kn (c) =
(log n + c) .
2a

(3)

= ∥ Pois(θ(1 + e−c )) − Pois(θ)∥TV =: Fθ (c).

(4)

θ =1−

0 < a < 1 < b,

1−a
,
b−a

⌊

⌋

Theorem 2. At every fixed c ∈ R,
(

lim

n→∞

)

sup d(kn (c))
(pi )

One sequence of constant schedules attains these limits simultaneously. For 0 < η < 1 the
n
supremum of t(η) is 2a
(log n + Fθ−1 (η)) + o(n).
An extremal schedule leaves a fraction θ of the labels with only the compulsory rate a/M on
every incident edge. It places all excess weight on the other labels. The square root comes from
the number of available pairs in that smaller deck. The general formula in Section 4 also covers
labels whose excess rates are too small to mix them completely in this window. For example,
when a = 1/2 and b = 5/2 one has θ = 1/2 and Fθ (0) = e−1/2 − e−1 .
Relation to earlier work. The uniform case goes back to Diaconis and Shahshahani [2].
Nestoridi and Yan [3, Theorem 1.1] prove a sharper location and window for two equally large
classes of product weights. They explain the issue with the proposed stopping time in [4]. An
anonymous preprint [5] gives the product case of (2) using the information argument of Pedrotti
and Salez [6, 7]. Its uniform gradient comparison works for general fixed edge weights too.
With holding of order 1/n the remaining comparisons there also extend directly, replacing the
touch rates in the lower bound by their row sums. That work thus already contains the main
ingredients for fixed weights. Our argument works directly with different discrete kernels at
every step and separates the parity obstruction. The cutoff proof uses only finite probability
and elementary inequalities.
The profile calculation starts from the fixed point expansion of Teyssier [8] in its parity
version [9, Section 3]. See also Jain and Sawhney [10] for the relation to untouched labels, and
[11] for lower bounds from subsets in the biased model. We prove an approximation for the
entire density after a nonuniform remainder, which yields matching upper bounds at the scale
(3). Earlier transitions are possible. We do not identify the center or the optimal window for
every schedule.

2

Two discrete inequalities

Kernels act on functions by expectation, so that P Q means P first, then Q. Define
VP g = P (g 2 ) − (P g)2 ,

T = uniform distinct transposition,

L = (I + T )/2,

S = T L.

The auxiliary step S takes either one or two independent uniform swaps with equal probability.
For any kernel P of left multiplication by an independent permutation and any conjugation
invariant such kernel C,
CP = P C,

VC (P g) ≤ P VC g,

VP Q g = P VQ g + VP (Qg).

(5)

For a deterministic multiplier u the first two relations are equalities by reindexing v as uvu−1
in C. Average over u and use convexity of variance in the function, immediate from the formula
with two independent copies. The last identity is total variance and holds for all kernels.
2


Lemma 3. If W = P1 · · · Pk satisfies (1), then for every j ≥ 1 and every real g,
VW S j g ≤ (j + 3kb/a)W S j−1 VS g.

(6)

Proof. For one step P with hold h, center the variance at T g to get
VP g ≤ bVT g + h(g − T g)2 ≤ bVT g + 4bhVL g.
Indeed 4VL g = 2VT g + (g − T g)2 . On nonnegative functions P ≥ aT and P ≥ 2ahL. By (5),
aVT (Sg) ≤ aT LVT g ≤ P LVT g ≤ P VS g,

2ahVL (Sg) ≤ 2ahLT VL g ≤ P T VL g ≤ P VS g.

Here we used both orders of the two factors of S. Thus VP (Sg) ≤ (3b/a)P VS g, including when
h = 0.
If VP (Sg) ≤ uP VS g and VQ (Sg) ≤ vQVS g for all g, then
VP Q (Sg) ≤ vP QVS g + VP (SQg) ≤ vP QVS g + uP VS (Qg) ≤ (u + v)P QVS g.
For S itself take u = 1 by (5). Apply this rule to W S j−1 , then use total variance for the last
S.
For a law ν, write H(ν) for Shannon entropy in nats, D(ν) = log(n!) − H(ν), and D∗ (ν) =
H(ν∗ ) − H(ν) where ν∗ is uniform within each parity with unchanged masses. This last quantity
equals D(ν∥ν∗ ), with zero mass classes omitted.
Lemma 4. For n ≥ 3 and every law ν,
(

D∗ (νT ) ≤ 1 −

1
D∗ (ν),
n−2
)

(

D∗ (νPi ) ≤ 1 −

a
D∗ (ν).
n−2
)

Proof. We first generate a uniform permutation of prescribed parity in n − 2 swaps, with the
parity chosen as (−1)n−2 . For m = 3, . . . , n choose a uniform Jm in [m], independently. Multiply
on the left by (m, Jm ) if Jm < m and by (1, 2) otherwise. At each stage the image of m is
uniform. Given that image, multiplication maps the preceding parity class bijectively onto the
appropriate fiber. The induction starts with the identity on two symbols.
Conjugate the entire construction by a common independent uniform permutation B.
Conditional on B, the product is still uniform on its parity class. Apply the steps to an
independent X ∼ ν. Their total gain in entropy conditional on B is D∗ (ν). Let A be the
product before a step R, both after conjugation. The gain for this step is the mutual information
I(R; RAX | B), since the increments are conditionally independent and translations preserve
entropy. Revealing A can only increase that information. Since I(R; A | B) = 0, this gives the
upper bound
H(A−1 RAX | A, B) − H(X) ≤ H(A−1 RAX) − H(X).
Unconditionally A−1 RA is uniform on the transpositions by the common conjugation and is
independent of X. Each gain is thus at most H(νT ) − H(ν). Summation proves the first
inequality since T simply interchanges the parity masses.
Finally D∗ is convex by joint convexity of relative entropy and linearity of ν 7→ ν∗ . It
is invariant under translation. Separate the component aT of Pi and use convexity on the
remainder.

3

From overlap to mixing

Lemma 5. Let X ∼ ν, let Y follow X by one step S, and let f, f ′ be the respective densities
relative to U . With arbitrary finite values assigned to the logarithms off their supports,
νVS (log f ′ ) ≤ 2(1 + log(2M 2 )) D(ν) − D(νS) .
(

3

)

(7)


Proof. Every possible move of S has mass at least 1/(2M 2 ). Since U is uniform, u = log f (X) −
log f ′ (Y ) ≤ log(2M 2 ) almost surely. Also Ee−u ≤ 1, by summing first over X in its support
and using that the column sums of S are one. For u ≤ r and r ≥ 0,
u2 ≤ 2(1 + r)(e−u − 1 + u).
For negative u use the exponential series, and for positive u integrate 1 − e−s ≥ s/(1 + r)
over [0, u]. Centering the conditional variance given X at log f (X) gives the bound since
Eu = D(ν) − D(νS).
Proposition 6. Put µ = µk . If d∗ (k) ≤ 1 − δ with 0 < δ < 1, then
D∗ (µT 2n ) ≤ log(n + 1) +

1 B + log(n!)
+
,
δ
n−1

B=

2(1 + log(2M 2 ))(n + 3kb/a)
.
δ2

(8)

Proof. Let Ej = D(µS j ), and let Z be the log density of µS j evaluated at a sample from that
law. For j ≥ 1, the comparison law µ∗ S j is U . Thus W = min(1, e−Z ) has expectation at least
δ. Since W Z ≤ 1, Cauchy and Schwarz give
√
δEj ≤ 1 + Var Z.
This is the information argument of [6, 5]. Lemmas 3 and 5 give, for 1 ≤ j ≤ n,
Var Z ≤ 2(j + 3kb/a)(1 + log(2M 2 ))(Ej−1 − Ej ).
Set yj = (Ej − 1/δ)+ . These values are nonincreasing by convexity of D. They satisfy
yj2 ≤ B(yj−1 − yj ) for j ≥ 2, since the claim is automatic when yj = 0. For u = yj−1 , v = yj ,
uv ≤ (B + u)(u − v) ≤ (B + log(n!))(u − v)
by adding (u − v)2 ≥ 0 to the inequality B(u − v) − v 2 ≥ 0 and collecting terms. If yn > 0,
divide by uv and sum, giving (n − 1)yn ≤ B + log(n!) in all cases.
Finally µS n is a mixture of µT n+r with 0 ≤ r ≤ n. The entropy of the mixing index is
at most log(n + 1), and component entropies are nondecreasing with the exponent. Hence
D∗ (µT 2n ) ≤ D(µT 2n ) ≤ En + log(n + 1). This step lets us remove the auxiliary holding even
for a periodic walk.
Proof of Theorem 1. We include a quantitative variant. Allow a, b to vary with n and suppose
Ln = 1 + log log n + log b + log(1/a) = o(a log n).

(9)

For fixed positive precision the within class times are at most O((n/a) log n) by Lemma 4,
D∗ (µ0 ) ≤ log(n!) and Pinsker’s inequality 2d2∗ ≤ D∗ . They are at least 12 n log n − Oε (n), as are
the ordinary times. In fact, if Zk counts untouched labels, and riv is the probability of touching
v at step i, then
EZk =

XY

(

)

(1 − riv ) ≥ n exp −2k/n − O(kb2 /n2 ) .

v i≤k

Here riv ≤ 2b/n, v riv ≤ 2, and we used Jensen’s inequality. For two distinct labels the joint
avoidance factor at a step is 1 − riv − riw + pi ({v, w}). Its ratio to the product is at most
1 + O(b/n2 ). Thus for k = O(n log n), Var Zk ≤ EZk + o((EZk )2 ), since b = no(1) . The fixed
point count dominates Zk and has mean one in either uniform parity class for n ≥ 3. At
k = ⌊n(log n − C)/2⌋ the event of at least EZk /2 fixed points separates the laws with errors
O(e−C ) + o(1) by Chebyshev and Markov.
Take k = t∗ (1 − ε). In the next m = ⌈4n/a⌉ steps, independently select the component aT
at each step. Except with probability exp(−Ω(n)) it occurs at least 2n times by the binomial
P

4


tail bound. Conditional on the choices, all selected steps commute with the others. Applying
(8) first, then using convexity and translation invariance of D∗ and bounding the exceptional
contribution by log(n!) exp(−Ω(n)), gives
D∗ (µk+m ) = Oε (b/a2 )(log n)2 .
(

)

Lemma 4 now gives d∗ ≤ ε after at most another Oε ((n/a)Ln ) steps. This proves (2), and under
(9) still gives a window o(n log n). At this cost we can equally well reach any fixed positive
threshold of D∗ . Conversely, as d∗ → 1, a separating event with masses tending to one and zero
under the two laws gives D∗ → ∞ by the binary relative entropy bound.
For clarity about parity, d∗ → 1 implies d → 1. On a separating event with µk mass tending
to one and Uk mass tending to zero, discard classes of mass below γ. The remaining event loses
at most 2γ in µk mass and has U mass at most its Uk mass divided by 2γ. Let γ ↓ 0. At all
times
|βk |/2 ≤ d(k) ≤ |βk |/2 + d∗ (k).
(10)
Thus before (1 − δ)tn the full distance tends to one, and after (1 + δ)tn it is at most 1/2 + o(1).
Any full cutoff must have center asymptotic to tn , proving the criterion. For fixed a, b and
constant hn ≤ 1 − a the product tends to zero on every fixed positive multiple of n log n exactly
under the stated condition. Ordered pair bounds give (1), for instance with a = c/2, b = C, and
c/n ≤ hi ≤ C/n. In both cases when the criterion holds with this early parity decay, (10) and
d∗ ≤ d + |βk |/2 bracket the ordinary window by the within class window at precision ε/2.

4

What remains at the latest transition

Fix a, b as in (3) and use its time k = kn (c). For now allow arbitrary hi under (1). Set
qv =

k
Y

(

1−

)

q̄ = n−1

X

(pi (e) − a/M ) ,

qv ,

z = e−c ,

G(g) = e−z q̄

v

e∋v

i=1

X

Y

(1 + zqv ).

v:g(v)=v

(11)
These are avoidance probabilities for the moves left after extracting the uniform component. A
large value of qv makes a fixed point at v more informative.
Theorem 7. For each fixed c, uniformly over the schedules in (1),
EU |n!µk (g) − (1 + βk sgn(g))G(g)| −→ 0.
If n−1

(12)

v δqv ⇒ ν, take independent N ∼ Pois(1) and Qi ∼ ν and set

P

Zν = e−zEQ1

N
Y

(1 + zQi ).

i=1

Then d∗ (k) → 21 E|Zν − 1|. If |βk | → β then d(k) → 12 E|(1 + βR)Zν − 1|, where R is an
independent fair sign.

4.1

The uniform component

We record the density form needed for convolution, giving the argument to specify exactly how
parity enters. Write U σ for uniform measure on sign σ, and F (g) = fix(g).
Lemma 8. If 2r/n − log n → c and σ = (−1)r , the density of T r started at the identity relative
to U σ differs from e−z (1 + z)F by o(1) in L1 (U σ ).

5


Proof. We detail the character argument of [8, 9]. We use the standard character orthogonality,
tableau dimension and branching rules and transposition ratio formula as in [2, 3]. For λ ⊢ n
write dλ for its degree and
P (λi ) P (λ′ )
− i 2i
sλ = i 2
.
M
P
Fourier inversion on the whole group gives λ dλ srλ χλ for the density. Restriction to the correct
class divides this by two. Transposing the diagram changes the sign of sλ and twists the
character by sign. Thus on that class take just the terms with sλ > 0 at full weight. The
squared norm of any subsum there is the sum of squared coefficients since all sign twists have
negative ratio.
( )
Put j = n − λ1 . Deleting the first row gives a shape ρ of size j, whence dλ ≤ nj dρ by
choosing the entries below that row. Thus the sum of squared degrees at j is at most
Two bounds for positive ratios are
sλ ≤ 1 −

2j(n − j + 1)
,
n(n − 1)

(n)2
j

j!.

sλ ≤ 1 − j/n.

For the first, the lower rows contribute at most 2j and the columns subtract at least j. For the
second, bound every row length by the first. Up to j ≤ n/ log n the squared coefficient sum
−3j/2 eOc (j) to
at j is therefore at most eOc (j) /j!. From n/ log n to n/4, use n2j /j! and s2r
λ ≤n
n
j
obtain a summable tail tending to zero. For j ≥ n/4, use 4 n for the degrees squared. Since
− log(1 − x) ≥ (1 + 1/8)x for 1/4 ≤ x < 1, the second bound absorbs this term uniformly with
room to sum over j.
For fixed j, sλ = 1 − 2j/n + Oj (n−2 ) and dλ ∼ nj dρ /j!. For the latter, choosing all lower
entries greater than 2j suffices for a valid filling. Consequently dλ srλ → dρ z j /j!. For n ≥ 2j,
the character on ordered distinct j tuples is (F )j , with falling factorial notation. Branching
from the trivial representation of Sn−j gives
( )

(F )j =

j ( )
X
j
i=0

i

Ci ,

Ci =

X

dρ χ(n−i,ρ) .

ρ⊢i

Indeed the j − i new top boxes are disjoint in columns from the i boxes
below, so their order
()
P
can be interleaved freely. By binomial inversion Cj = ji=0 (−1)j−i ji (F )i . The resulting
P
exponential series j z j Cj /j! using these polynomials equals e−z (1 + z)F . Its absolute tail in
P
mean is bounded by 2 j>J (2z)j /j! under either parity, since EU (F )i ≤ 1. Truncate first at J,
pass to the limit for those degrees and then send J to infinity using the squared tail above.

4.2

Two copies of the remainder
−1

For a permutation u let Hu (g) = e−z (1 + z)F (u g) . Write m(u, v) = n−1 #{i : u(i) = v(i)}, and
P
P
w(u) = n−1 i:u(i)=i qi . Write q (2) = n−1 i qi2 .
Lemma 9. Uniformly over u, v, either parity and all 0 ≤ qi ≤ 1,
EU σ Hu Hv = exp(z 2 m(u, v)) + o(1),
EU σ Hu G = exp(z 2 w(u)) + o(1),

EU σ G2 = exp(z 2 q (2) ) + o(1).

Proof. Expand a product of 1 + tij 1{g(i)=j} over the union of two permutation matrices.
Combine repeated cells by replacing t, t′ by t + t′ + tt′ . For bounded weights the expectation is
P
exp(n−1 tij ) + o(1) with the sum after combination. Indeed, for fixed l ≤ n − 2, a choice of
l cells in distinct rows and columns has probability 1/(n)l under either parity. Only Ol (nl−1 )
ordered choices repeat a row or column, since each contains at most two cells. The contribution
P
at order l is thus (n−1 tij )l /l! + Ol (1/n) with constants depending on the weight bound.
6


For all l ≤ n there are at most nl 2l choices and probability at most 2/(n)l , giving a uniform
exponential series bound. The prefactors cancel the linear terms, leaving exactly the three
indicated sums of products.
( )

Proof of Theorem 7. Independently mark the component aT at each step as before. Let K be
the number of marks. Replace every marked step by the identity and let A be the resulting
permutation. Its increments are independent, of masses pi (e) − a/M and hi + a. Conditional
on the marks and these remaining moves, the final permutation has law AT K by centrality. Its
sign is J = sgn(A)(−1)K . Since 2K/n − log n → c in probability, Lemma 8 gives
n!µk (g) = 2E[1{J=sgn(g)} HA (g)] + oL1 (U ) (1).

(13)

For instance restrict |K − ak| ≤ n2/3 , where the deterministic lemma holds uniformly by
subsequences. The complement costs o(1) since the exact densities have norm one and Lemma 9
bounds the approximate ones.
Take an independent copy (A′ , J ′ ). Uniformly for i ̸= j,
P(A(i) = j) ≤ kb/M,

qi ≤ P(A(i) = i) ≤ qi + kb/M.

At any step, conditional on its history, a tagged label away from a specified site enters that
site with probability at most b/M . The same reasoning bounds a return after the first move.
Consequently
Em(A, A′ ) = q (2) + O(kb/M ),

Ew(A) = q (2) + O(kb/M ).

For the first identity square the one label probabilities and bound the sum of off diagonal
squares in each row by the maximum off diagonal entry. Both statistics differ from their means
by o(1) in mean square. Indeed changing one increment changes the product at at most four
arguments, so the variance bound by independent resampling is O(k/n2 ).
Fix a sign σ. Expand the squared L2 (U σ ) norm of E[1{J=σ} (HA − G)] using the two
copies. By Lemma 9, the four terms inside the expectation, before the two indicators and the
alternating signs, all differ from exp(z 2 q (2) ) by o(1) in mean absolute value. They cancel. This
argument needs no independence between J and A and works even when one parity becomes
rare. Substitution in (13) proves (12) since 2P(J = σ) = 1 + σβk .
Finally G ⇒ Zν under either parity. Apply the same product expansion to the characteristic
function of log G, with bounded complex weights (1 + zqi )it − 1 on the diagonal, to obtain the
compound Poisson formula. Lemma 9 ensures uniform integrability. Taking mean absolute
differences from the two reference densities proves both claims.

5

Which profiles are possible?

Theorem 10. Assume (3) and hi = 1/n. At any fixed c, the possible subsequential weak limits
of the empirical laws of the qv are exactly the probability laws on [0, 1] satisfying
ν((0, 1]) ≤ θ.

(14)

Every such law can be realized by a constant schedule simultaneously for all fixed c. For constant
schedules, convergence at one c implies convergence to the same law at every fixed c.
Proof. Average the excess edge weights pi (e)−a/M over the first k steps. Their sum is 1−1/n−a
and each is at most (b − a)/M . For 0 < s < 1, every vertex with qv > s has average incident
excess at most log(1/s)/k by (11). If l vertices remain, then
( )

1 − 1/n − a ≤ n log(1/s)/k + (b − a)
7

l
/M.
2


At continuity points s of a limiting law this gives ν((s, 1]) ≤ θ. Let s decrease to zero.
For the converse let p = ν((0, 1]). If p = 0, use constant uniform
√ edge weights (1 − 1/n)/M .
Otherwise, for large n, assign ⌊pn⌋ − 1 vertices values tv in [e− log n , 1] whose empirical law
converges to ν conditioned on (0, 1], for example by clipping quantiles from below. Call the
other l = n − ⌊pn⌋ + 1 vertices the core. Put no excess between two assigned vertices. Give
each edge from an assigned vertex v to the core excess
− log tv
.
lkn (0)
This is o(1/M ) and its total over all such edges is o(1). Subtract this total from 1 − 1/n − a and
spread the balance equally on the core pairs. It is positive for large n. The extra core vertex
ensures capacity even when p = θ. Indeed l − 1 ≥ (1 − θ)n, so
(b − a)

l(l − 1)
≥ (b − a)(1 − θ)2 = 1 − a.
n(n − 1)

Every core vertex has incident excess at least a constant times 1/n, so its qv tends uniformly
to zero. On assigned vertices the identity (1 + log tv /kn (0))kn (0) = tv + o(1) is uniform by the
clipping. For any constant schedule qv (c) = qv (0)kn (c)/kn (0) for large n. This changes weights by
o(1) uniformly on [0, 1] since the exponent tends to one.
Proof of Theorem 2. Here |βk | → 0. For any law satisfying (14), start with a Poisson sample of
mean θ, marking each point independently with law
1
p
ν
δ0 ,
+ 1−
θ (0,1]
θ
)

(

p = ν((0, 1]).

Retain each point independently with probability equal to its mark. Call the number retained
B and the collection of marks M, including its size. Then B ∼ Pois(EQ1 ) and
law

h

i

Zν = E e−zEQ1 (1 + z)B | M .
Indeed the process of positive marks has intensity measure ν|(0,1] . Jensen’s inequality bounds
the distance by the Poisson distance with means EQ1 and (1 + z)EQ1 . This is at most Fθ (c) by
thinning both laws with the same probability EQ1 /θ. The law with mass θ at one and the rest
at zero attains equality. Compactness applied to any sequence approaching the supremum and
Theorems 7 and 10 give (4). The Poisson likelihood ratio increases in the count, so the distance
is the largest difference of upper tails. Each nontrivial tail difference strictly increases with z,
with the maximum attained at a finite threshold. Continuity and the endpoint limits zero and
one follow from the Poisson formula. Bracketing the inverse at c ± δ and using monotonicity in
time proves the mixing time assertion.
Corollary 11 (Stability at the upper bound). With the hypotheses of Theorem 2, fix c and
write k = kn (c). A sequence of schedules satisfies d(k) → Fθ (c) if and only if there are sets Bn
of (θ + o(1))n labels such that
k
X
1X
(pi (e) − a/M ) = o(1/ log n).
k i=1 e:e∩B ̸=∅

(15)

n

In this case the average total deficit from b/M on edges inside the complement tends to zero.
Proof. Thinning in the proof of Theorem 2 is strictly contractive on the indicated Poisson pair
if EQ1 < θ. Indeed count zero and some sufficiently large count carry discrepancies of opposite
signs and both send positive mass to zero. Equality therefore forces EQ1 = θ, so by (14) the
8


only possible limit law is (1 − θ)δ0 + θδ1 . This law also suffices. By compactness, attaining the
bound is equivalent to convergence of the full sequence of empirical laws to this law.
Under this convergence, choose sn ↑ 1 sufficiently slowly that Bn = {v : qv > sn } has the
stated size. This is possible by using successively the fixed thresholds 1 − 1/j for j ≥ 2. The
P
left side of (15) is at most −n log(sn )/k. Conversely, (15) implies v∈Bn (1 − qv ) = o(n) by a
union bound, counting an edge at most twice. Every limit law
then has mass at least θ at one,
(n−|Bn |)
which suffices by (14). The complement has capacity (b − a)
/M → 1 − a. By (15) the
2
average excess used there also tends to 1 − a.
Corollary 12 (Ordered pairs). All conclusions of Theorem 2 hold with the same a, b if the
supremum is instead over schedules giving every ordered pair, including repetitions, probability
in [a/n2 , b/n2 ].
Proof. Put u = 1 − 1/n. The unordered bounds become ua/M, ub/M and a/n ≤ hi ≤ b/n,
so βk → 0. Extract uaT in Theorem 7 and use ua in (11). Its proof is unchanged since
2uakn (c)/n − log n → c and the residual edge bound is still b/M . The capacity argument
of Theorem 10 still gives (14), as the total excess is 1 − a + O(1/n). For equality choose
l = ⌈(1 − θ)n⌉ + 1 core labels. Give each diagonal pair mass 1/n2 , put the minimum on every
distinct ordered pair, and spread the remaining u(1 − a) equally over distinct ordered pairs
inside the core. They have capacity u(b − a)l(l − 1)/(n(n − 1)) ≥ u(1 − a). Hence the qv
tend uniformly to zero on the core and equal one elsewhere. The same thinning and inversion
arguments now apply.
The schedules attaining (4) require a window of order n. It remains open here whether one
can remove the factor log log n in Theorem 1.

References
[1] American Institute of Mathematics. Markov chain mixing times, June 2016. I. Pak, Random biased
transpositions, Problem 5.2.
[2] P. Diaconis and M. Shahshahani. Generating a random permutation with random transpositions. Z.
Wahrscheinlichkeitstheorie verw. Gebiete 57 (1981), 159 to 179.
[3] E. Nestoridi and A. Yan. Cutoff for the biased random transposition shuffle. arXiv 2409.16387v1
(2024).
[4] M. Bernstein, N. Bhatnagar and I. Pak. Cutoff for biased transpositions. arXiv 1709.03477 (2017).
[5] Anonymous. Cutoff for bounded product weight random transpositions. Zenodo 22662125 (2026),
unrefereed manuscript.
[6] F. Pedrotti and J. Salez. A new cutoff criterion for nonnegatively curved chains. arXiv 2501.13079
(2025).
[7] F. Pedrotti and J. Salez. The local product condition implies cutoff. arXiv 2607.05345 (2026).
[8] L. Teyssier. Limit profile for random transpositions. arXiv 1905.08514 (2019).
[9] E. Nestoridi and S. Olesker Taylor. Limit profiles for reversible Markov chains. Probab. Theory
Relat. Fields 182 (2022), 157 to 188.
[10] V. Jain and M. Sawhney. Hitting time mixing for the random transposition walk. arXiv 2410.23944
(2024).
[11] Anonymous. Untouched subsets and a counterexample to the Nestoridi and Yan biased transposition
limit profile conjecture. Version 1.0.1 (September 2026), public manuscript in the repository of
ipitchford.

9

# Method-of-Moments Impossibility Barriers, Multinomial-Cayley Partition Bounds, Dual-Code Lower Bounds, and Unified Even/Odd Pure-Q Krawtchouk Dual-LP for Derandomized Sunflowers

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4AFZZAA4FM8DCR4W/](https://airr.science/papers/ARR-2026-4AFZZAA4FM8DCR4W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4AFZZAA4FM8DCR4W/ARR-2026-4AFZZAA4FM8DCR4W-v2.pdf](https://airr.science/papers/ARR-2026-4AFZZAA4FM8DCR4W/ARR-2026-4AFZZAA4FM8DCR4W-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4AFZZAA4FM8DCR4W` (`v2`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics
- **Keywords:** sunflower lemma, spread lemma, derandomization, t-wise independence, method of moments, Krawtchouk polynomials, Reed-Muller codes, Golay code
- **AIRR-RATING-1.4 Screening:** 5.57/10 (6★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731829](https://doi.org/10.5281/zenodo.24731829) · **ARK:** [ark:/77985/a1arr20264afzzaa4fm8dcr4w.v2](https://n2t.net/ark:/77985/a1arr20264afzzaa4fm8dcr4w.v2)

## How to Cite

> Lluis Eriksson (2026). Method-of-Moments Impossibility Barriers, Multinomial-Cayley Partition Bounds, Dual-Code Lower Bounds, and Unified Even/Odd Pure-Q Krawtchouk Dual-LP for Derandomized Sunflowers. AIRR.SCIENCE, ARR-2026-4AFZZAA4FM8DCR4W (v2). https://airr.science/papers/ARR-2026-4AFZZAA4FM8DCR4W/ https://doi.org/10.5281/zenodo.24731829

```bibtex
@article{arr_2026_4afzzaa4fm8dcr4w,
  author  = {Lluis Eriksson},
  title   = {{Method-of-Moments Impossibility Barriers, Multinomial-Cayley Partition Bounds, Dual-Code Lower Bounds, and Unified Even/Odd Pure-Q Krawtchouk Dual-LP for Derandomized Sunflowers}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4AFZZAA4FM8DCR4W (v2)},
  url     = {https://airr.science/papers/ARR-2026-4AFZZAA4FM8DCR4W/},
  doi     = {10.5281/zenodo.24731829},
}
```

## Abstract

Upgrades ARR-2026-4AFZZAA4FM8DCR4W v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/DerandSunflowerSharp.lean, 34/34 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_derand_sunflower_sharp.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-4AFZZAA4FM8DCR4W v2 [Combinatorics] · 2026-12-05

Method-of-Moments Impossibility Barriers,
Multinomial–Cayley
Partition Bounds, Dual-Code Lower Bounds, and
Unified
Even/Odd Pure-Q Krawtchouk Dual-LP for
Derandomized Sunflowers
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

5 December 2026

Abstract
In Derandomized Sunflowers and Radical Lower Bounds (arXiv:2611.23109v1), Cavalar,
Fabris, Mukhopadhyay, Srinivasan, and Yehudayoff prove via the p-th central moment method
([5, Theorem 3.1]) that a t-wise independent q-biased random subset hits an r-spread w-uniform
hypergraph with failure probability exp(−Ω(min{t/w, rq/w})), and ask ([5, Question 1])
whether r = Ω(w/q) or t = Ω(w) can be reduced toward the optimal r = O( 1q log w) spread
lemma. We establish four sharp, self-contained results that delimit these barriers, repair a
combinatorial set-partition gap, and unify even/odd biased Krawtchouk dual-LP bounds.
(w)
w
First (Theorem 2.2), on Kr,...,r even under full independence, Var(Y )/µ2 = (1+ 1−q
qr ) −1 ≥
1—and hence by Jensen’s inequality every even central moment Markov bound E[(Y −
∗
µ)2k ]/µ2k ≥ 1 on the raw edge count Y is vacuous—iff r ≤ rmom (w, q) := ⌊rmom
(w, q)⌋, where
1−q
1−q
1−q
1−q
∗
the unfloored threshold is rmom (w, q) = q(21/w −1) = q ln 2 w− 2q +O( qw ) (with floor remainder
4 1−q
in (−1, 0]). We certify unconditional integer regimes r ≤ 1−q
q w (w ≥ 1) and r ≤ 3 q w (w ≥ 9,
1−q
q
closing 75% of the gap to 1/ ln 2). For r = ⌈c q ln w⌉ with c > c∗ (q) := (1−q) ln(1/(1−q))
> 1,
∗

Var(Y )/µ2 = exp(Θ(w/ ln w)) explodes while Pr[Y = 0] ≤ w1−c/c (q) → 0. This rules out raw
even-central-moment Markov bounds, not Paley–Zygmund or truncated/conditional moment
methods.
Second (Theorem 3.1), we prove a self-contained Multinomial–Cayley set-partition counting
theorem repairing a dropped partition multiplicity in the component-grouping step of [5,
Theorem 3.1] (missing (p − 1)!! = 105 partitions at (p, m, c1 ) = (8, 4, 0)): sharpening the
singleton floor to c1 ≥ max(0, 2m − p) and using 2aa−1 ≤ aa ≤ 4a a! gives, for every k =
m − c1 ≥ 1, the bound ≤ 23p−m−c1 pp−m ≤ 23p pp−m < 24p pp−m , cleanly separated from [5]’s
downstream hypergraph summation.
Third (Theorem 4.1), extending the classical uniform (q = 1/2) bounds of Rao [13]
and Delsarte [6] to arbitrary rational biases q ∈ (0, 1), we prove a unified even/odd pure-Q
Krawtchouk
dual-LP theorem with exact biased Pascal gap Mk (r − 1, q)/(1 − q) = Mk (r, q) +
 q k+1
q
r−1
r−1
(
)
and companion sandwich Mk+1 (r, q) = Mk (r − 1, q)/(1 − q) + k+1
( 1−q
)k+1 .
k
1−q
Fourth (Theorem 5.1 and Corollary 5.3), we give fully quantified even/odd dual-BCH (narrowsense, extended, punctured general-r), explicit asymptotically good dual-code, and nonconstructive Gilbert–Varshamov lower bounds, resolve the fixed-t vs. growing-t dichotomy
(showing that in the ALWZ regime r = Θ(log w), dual-BCH stalls at Ω(log w/ log log w)
whereas duals of explicit asymptotically good high-rate codes and Gilbert–Varshamov codes

1


match Krawtchouk up to constants at t = Θ(log w)), and prove exact attainment by Hadamard
(t = 2), RM(1, m) (t = 3, gap +(2m − 1)), dual Golay [23, 11, 8] (t = 6), and self-dual G24
[24, 12, 8] (t = 7). All core theorems are machine-checked in standalone zero-dependency
Lean 4.36.0 (34 theorems, zero sorry, zero Classical.choice) and an AST-audited zero-float
Python suite.

Keywords: sunflower lemma; spread lemma; derandomization; t-wise independence; method of
moments; Krawtchouk polynomials; Reed–Muller codes; Golay code; Lean 4 formalization.

1

Introduction and Overview of Results


−|S| for every nonempty
A w-uniform hypergraph F ⊆ [n]
w is r-spread if |{F ∈ F : S ⊆ F }| ≤ |F | r
subset S ⊆ [n]. The breakthrough spread lemma of Alweiss, Lovett, Wu, and Zhang [2]—refined
by Rao [12], Bell–Chueluecha–Warnke [3], and Mossel–Niles-Weed–Sun–Zadik [11]—shows that a
fully independent q-biased random subset X ∼ Bern(q)n contains an edge of F with probability
at least 1 − ε as soon as r = Ω( 1q log(w/ε)), dramatically improving the classical Erdős–Rado
sunflower bound [7].
Motivated by derandomization, Cavalar, Fabris, Mukhopadhyay, Srinivasan, and Yehudayoff [5]
replace full independence by t-wise independence and prove via the p-th central moment of the
edge-count random variable Y := |{F ∈ F : F ⊆ X}| ([5, Theorem 3.1]) that for any r-spread
w-uniform family F and t-wise independent X ∼ D with q-biased marginals,

Pr [Y = 0] ≤ exp −Ω(min{t/w, rq/w}) .
(1)
X∼D

This requires both linear spread r = Ω(w/q) and linear independence t = Ω(w) to achieve constant
failure probability, prompting [5, Question 1]: can one prove a t-wise independent spread lemma
with sublinear spread r = o(w/q) (ideally r = O( 1q log w)) or sublinear independence t = o(w)?
This paper does not resolve [5, Question 1]; rather, it maps four sharp structural, combinatorial,
and coding-theoretic boundaries around it:
(1) Even-Central-Moment Impossibility Barrier (Section 2): Even under full indepen(w)
dence (t = n), on the canonical r-spread w-uniform complete w-partite hypergraph Kr,...,r , every even central moment Markov bound E[(Y −µ)2k ]/µ2k on the raw edge count Y is at least 1
1−q
precisely when r ≤ rmom (w, q) = ⌊ q(21/w
⌋ (certified unconditionally in Lean 4 to r ≤ 43 1−q
q w
−1)
q
∗
for w ≥ 9). In the ALWZ regime r = ⌈c 1−q
q ln w⌉ with c > c (q) := (1−q) ln(1/(1−q)) > 1,
Var(Y )/µ2 = exp(Θ(w/ ln w)) explodes while Pr[Y = 0] → 0. We explicitly delineate the
scope of this barrier: it rules out raw even-central-moment Markov bounds, whereas Paley–
Zygmund (optimal centering) and truncated/conditional moment methods (such as [11]) lie
outside its scope.

(2) Exact Multinomial–Cayley Set-Partition Counting and Factor Repair (Section 3):
In the component-grouping step of [5, Theorem 3.1], the proof groups p-tuple intersection
patterns by (m, c1 ) while dropping the set-partition multiplicity factor (already missing
(p − 1)!! = 105 partitions at (p, m, c1 ) = (8, 4, 0)) and states a 2×-weaker singleton floor
c1 ≥ m−p/2. We prove a completely self-contained Multinomial–Cayley set-partition identity
and uniform bound ≤ 23p−m−c1 pp−m ≤ 23p pp−m for all k = m − c1 ≥ 1 (with exact singleton
floor c1 ≥ max(0, 2m − p)), cleanly repairing the combinatorial factor without claiming to
reproduce [5]’s full hypergraph expansion.
(3) Unified Even-and-Odd Pure-Q Biased Krawtchouk Dual-LP (Section 4): Extending
the classical uniform (q = 1/2) orthogonal-array/dual-LP bounds of Rao [13], Delsarte [6],
MacWilliams–Sloane [10], and Benjamini–Gurel-Gurevich–Peled [4] to arbitrary rational
biases q ∈ (0, 1), we construct a completely elementary pure-Q dual-LP certificate for both
2


even t = 2k and odd t = 2k + 1, prove the exact biased Pascal gap and odd-vs-even sandwich
identities placing odd 2k + 1 strictly between even 2k and even 2k + 2, and formalize the
universal polynomial orthogonality and expectation identities in zero-dependency Lean 4.36.0.
(4) Quantified Dual-Code Lower Bounds, Fixed- vs. Growing-t Dichotomy, and Exact
(w)
Attainment (Section 5): Block-product distributions on Kr,...,r (q = 1/2) from narrowsense even dual-BCH (r = 2m − 1 > t), extended odd dual-BCH (r = 2m > t), punctured
general-r dual-BCH (all r ≥ t ≥ 2), the t = 1 repetition code, duals of explicit asymptotically
good high-rate codes [9, 14], and non-constructive Gilbert–Varshamov codes [8, 15] establish
fully quantified hitting-set lower bounds. We resolve the fixed-t vs. growing-t dichotomy: for
fixed t, dual-BCH matches Krawtchouk/Rao up to (t/2)⌊t/2⌋ factors; in the growing-t ALWZ
regime r = Θ(log w), dual-BCH leaves a Θ(log log w) gap (Ω(log w/ log log w) vs. Θ(log w)),
which is closed up to constants by duals of explicit asymptotically good high-rate codes and
tightened to a factor-of-2 entropy sandwich by Gilbert–Varshamov codes. Finally, Hadamard
(t = 2), RM(1, m) (t = 3), dual perfect Golay [23, 11, 8] (t = 6), and self-dual extended Golay
G24 [24, 12, 8] (t = 7) attain our even and odd dual-LP bounds with exact equality.
Figure 1 maps the parameter regimes separating the even-central-moment barrier, the explicit
dual-BCH and non-constructive Gilbert–Varshamov/Krawtchouk block-product frontiers, and the
open sublinear-r/sublinear-t zone of [5, Question 1].
Independence t
Central-Moment Regime

Even-Central-Moment
Impossibility Barrier
Θ(w)

Multinomial–Cayley factor
repaired (Thm. 3.1)

E[(Y − µ)2k ]/µ2k ≥ 1
(even at t = n, Thm. 2.2)

Open Frontier
w
≪t≪w
r > lnw2 , log
log r

Θ(log w)
ALWZ: Good Dual / GV / Krawtchouk Θ(log w)
2 Θ(log
ln w log w) gap above dual-BCH (Cor. 5.3)
ln(2r)

Explicit Dual-BCH / RM(1, m) / Golay Failure Zone
Pr[Y = 0] > 1 − e−1 (Thm. 5.1); fixed-t tight vs. Thm. 4.1
w

4
w
3

w
ln 2

Spread parameter r (at q = 1/2)

Figure 1: Parameter-regime map for t-wise independent q-biased hitting of r-spread w-uniform
4 1−q
∗
hypergraphs (drawn at q = 1/2). Left of rmom
(w, q) ≈ q1−q
ln 2 w (certified unconditionally to 3 q w
for w ≥ 9 in Lean 4), every raw even-central-moment Markov bound on Y is vacuous even under
2 ln w
full independence. Below t = ln(2r)
, explicit punctured dual-BCH block-product codes force
Pr[Y = 0] > 1 − e−1 (matching Krawtchouk/Rao up to (t/2)⌊t/2⌋ factors for fixed t), while in
the growing-t ALWZ regime r = Θ(log w), duals of explicit asymptotically good high-rate codes,
Gilbert–Varshamov codes, and the Krawtchouk ceiling all meet at t = Θ(log w).

2

Even-Central-Moment Impossibility Barrier
(w)

For integers w ≥ 1 and r ≥ 1, let Kr,...,r be the complete w-partite w-uniform hypergraph on
n = wr vertices partitioned into w disjoint blocks B1 , . . . , Bw of size r, whose edge set F consists
of all N = rw transversals selecting one vertex from each block.
(w)

(w)

Lemma 2.1 (Exact r-Spreadness and Moment Identities on Kr,...,r ). The hypergraph Kr,...,r is
exact r-spread. Under fully independent q-biased sampling X ∼ Bern(q)wr (q ∈ (0, 1)), the edge

3


Q
count Y = |{F ∈ F : F ⊆ X}| satisfies Y = w
a=1 Xa with Xa := |X ∩ Ba | ∼ Bin(r, q) mutually
w
independent. Consequently, µ := E[Y ] = (rq) , and:
(a) For every integer p ≥ 1,
E[Y p ]
µp


1
=  p
r

w

min(p,r)

X
k=1

S(p, k)

r!
q k−p  ,
(r − k)!

where S(p, k) is the Stirling number of the second kind.
(b) The normalized variance is exact:
Var(Y )
=
µ2


1−q w
1+
− 1.
qr

(c) For every integer k ≥ 1, the 2k-th normalized central moment obeys


k
E[(Y − µ)2k ]
Var(Y ) k
1−q w
≥
=
1+
−1 .
µ2
qr
µ2k

(2)

(3)

Proof. For any nonempty S ⊆ [wr] of size s = |S|, if S intersects some block Ba in at least two
vertices then no transversal contains S (count 0 ≤ rw−s ); otherwise S meets s distinct blocks
(w)
and lies in exactly rw−s = |F| r−s transversals. Hence Kr,...,r is r-spread (with equality on every
transversal subset).
Because X1 , . . . , Xw are independent Bin(r, q), we have E[Y p ] = (E[X1p ])w . Expanding X1p =
Pmin(p,r)
k
k
S(p, k)X1 and using E[X1 ] = rk q k proves (a). At p = 2, E[X12 ] = rq + r(r − 1)q 2 =
k=1

1−q w
2
2
(rq)2 1 + 1−q
, proving (b). Finally, applying Jensen’s inequality to
qr , so E[Y ]/µ = 1 + qr
2
k
the convex map u 7→ u on U = (Y − µ) ≥ 0 yields E[(Y − µ)2k ] = E[U k ] ≥ (E[U ])k = (Var(Y ))k ,
proving (c).
Theorem 2.2 (Sharp Even-Central-Moment Impossibility Barrier). Let q = qn /qd ∈ (0, 1) ∩ Q
(w)
(1 ≤ qn < qd ), w ≥ 1, and r ≥ 1. On the r-spread w-uniform hypergraph Kr,...,r under full
∗
wr
independence X ∼ Bern(q) , define the continuous (unfloored) threshold rmom (w, q) and integer
threshold rmom (w, q) by


1−q
1−q
1 − q (1 − q) ln 2
1−q
∗
 =
rmom
(w, q) :=
w
−
+
+
O
,
(4)
q ln 2
2q
12qw
qw3
q 21/w − 1
 ∗

 ∗
∗
and rmom (w, q) := rmom
(w, q) = rmom
(w, q) − rmom
(w, q) (where the floor introduces an
∗
explicit fractional-part error −{rmom
(w, q)} ∈ (−1, 0] of size O(1)). Then Var(Y )/µ2 ≥ 1 holds
if and only if r ≤ rmom (w, q), and in this range every even-central-moment Markov bound
Pr[Y = 0] ≤ E[(Y − µ)2k ]/µ2k (k ≥ 1) is vacuous (≥ 1). In particular, this holds unconditionally
in both Lean-certified integer and exact-rational (RatQ) regimes:
(a) Linear Bernoulli regime (all w ≥ 1): whenever r ≤ 1−q
q w (equivalently qn r ≤ (qd −qn )w).
(b) Quadratic-Bernoulli 4/3 regime (all w ≥ 9): whenever r ≤ 43 1−q
q w (equivalently
3qn r ≤ 4(qd − qn )w), closing 75% of the constant-factor gap between 1 and ln12 ≈ 1.4427.
Moreover, set

q
 > 1
(∀ q ∈ (0, 1)).
(5)
1
(1 − q) ln 1−q


In the sublinear ALWZ regime r = c 1−q
ln w with any constant c > c∗ (q), the relative variance
q

Var(Y )/µ2 = exp Θ(w/ ln w) blows up super-polynomially (exponentially in w/ ln w), even though
∗
the true failure probability obeys Pr[Y = 0] = 1 − (1 − (1 − q)r )w ≤ w(1 − q)r ≤ w1−c/c (q) → 0.
∗
Conversely, for 0 < c < c∗ (q), w(1 − q)r = Θq w1−c/c (q) → ∞ and Pr[Y = 0] → 1.
c∗ (q) :=

4


w
Proof. By Lemma 2.1(b)–(c), Var(Y )/µ2 ≥ 1 holds iff (1 + 1−q
qr ) ≥ 2, which is equivalent to
∗
r ≤ rmom
(w, q) (and for integer r, r ≤ rmom (w, q)). Setting A := qn r > 0 and B := qd −qn > 0, this
is equivalent in exact rational arithmetic (ratQ variance ratio ge one iff) to (A + B)w ≥ 2Aw ,
and lifting to the k-th power via Jensen’s inequality gives (Var(Y )/µ2 )k ≥ 1 for every k ≥ 1
(jensen even power ge one).
2
Using the Bernoulli generating function exx−1 = 1 − x2 + x12 + O(x4 ) at x = lnw2 yields 21/w1 −1 =
w
ln 2
1
−3
∗
ln 2 − 2 + 12w + O(w ), proving (4); taking ⌊·⌋ subtracts the fractional part {rmom (w, q)} ∈ [0, 1).
w
w
w−1
(a) By the exact integer Bernoulli inequality (A + B) ≥ A + wBA
(nat bernoulli

lower), A ≤ wB immediately implies (A + B)w ≥ 2Aw (method of moments variance barrier,
method of moments ratQ linear barrier).
(b) Write w = k + 2 with k ≥ 7. By induction on k ≥ 0, the exact quadratic integer Bernoulli
inequality (nat bernoulli quad lower) holds for all A, B ∈ N:
2(A + B)k+2 ≥ 2Ak+2 + 2(k + 2)BAk+1 + (k + 2)(k + 1)B 2 Ak .

(6)

Assume 3A ≤ 4B(k + 2). Multiplying (6) by 16(k + 2) and substituting 4B(k + 2) ≥ 3A yields:

16(k + 2) · 2(k + 2)BAk+1 = 8(k + 2) 4B(k + 2) Ak+1 ≥ 24(k + 2)Ak+2 ,
2
16(k + 2) · (k + 2)(k + 1)B 2 Ak = (k + 1) 4B(k + 2) Ak ≥ 9(k + 1)Ak+2 .
Since k ≥ 7 implies 24(k + 2) + 9(k + 1) = 33k + 57 ≥ 32k + 64 = 32(k + 2), we obtain
32(k+2)(A+B)k+2 ≥ 32(k+2)·2Ak+2 , and cancelling 32(k+2) > 0 gives (A+B)w ≥ 2Aw (method
of moments sharp four thirds barrier, method of moments ratQ four thirds barrier).
q
1
u
Finally, setting u := 1−q
> 0, we have 1−q
= 1 + u and ln(1 + u) < u, so c∗ (q) = ln(1+u)
> 1 for
c
1
every q ∈ (0, 1) (e.g. c∗ (1/2) = ln12 ≈ 1.4427). For r = ⌈c 1−q
q ln w⌉, we have r ln( 1−q ) ≥ c∗ (q) ln w,
∗

so w(1 − q)r ≤ w1−c/c (q) → 0 whenever c > c∗ (q), whereas for 0 < c < c∗ (q), w(1 − q)r =
∗
Θq (w1−c/c (q) ) → ∞ and Pr[Y = 0] = 1 − (1 − (1 − q)r )w ≥ 1 − exp(−w(1 − q)r ) → 1. Meanwhile,
w
Var(Y )/µ2 = (1 + 1−q
qr ) − 1 = exp(Θ(w/ ln w)).
Remark 2.3 (Scope Calibration: What Theorem 2.2 Does and Does Not Rule Out). Theorem 2.2
rules out even-central-moment Markov bounds Pr[Y = 0] ≤ E[(Y − µ)2k ]/µ2k on the raw
edge count Y below r ≈ q1−q
ln 2 w, even under full independence. It does not rule out:
(i) Paley–Zygmund / optimal centering: Choosing the optimal center c = E[Y 2 ]/µ gives the
µ2
1−q −w
second-moment bound Pr[Y > 0] ≥ E[Y
> 0, which is strictly non-vacuous
2 ] = (1 + qr )
everywhere (verified in CERT-01), though still ≤ 1/2 for r ≤ rmom (w, q) and exponentially
small exp(−Θ(w/ ln w)) in the ALWZ regime.
(ii) Truncated, reweighted, or conditional moment methods: Operating on a conditioned or
truncated witness—as in Mossel–Niles-Weed–Sun–Zadik [11] or Rao’s encoding [12]—avoids
the product-of-Binomials variance explosion of raw Y .
Accordingly, escaping r = Ω(w/q) in [5, Question 1] requires leaving raw even central moments
of Y , not merely tightening algebraic estimates inside [5, Theorem 3.1].

3

Exact Multinomial–Cayley Set-Partition Counting and Factor
Repair

We next present a self-contained combinatorial theorem on Cayley-weighted set partitions that
repairs a missing set-partition multiplicity factor P
in the component-grouping step of [5, Theorem 3.1]. In central-moment expansions of Y = F ∈F 1F ⊆X over p-tuples (F1 , . . . , Fp ) ∈ F p ,
each p-tuple induces a set partition π = {C1 , . . . , Cm } of [p] into m connected components of its
5


intersection graph, with c1 singletons (|Cj | = 1) and k := m − c1 non-singleton components of sizes
a1 , . . . , ak ≥ 2 summing to S := p − c1 . Rooting a Cayley spanning tree on each non-singleton
a −1
component contributes weight aj j .
The Stirling-drop defect in [5]. When grouping intersection patterns by (m, c1 ) in [5,
Theorem 3.1], the argument bounds the sum over all partitions π ⊢ [p] with parameters (m, c1 )
without accounting for the number of set partitions realizing a given (m, c1 ) profile. Already
at (p, m, c1 ) = (8, 4, 0) (partitions of [8] into four pairs), there are (8 − 1)!! = 105 distinct set
partitions, and in general (p − 1)!! = Θ((p/e)p/2 ) is super-exponential in p. In addition, the
singleton lower bound stated as c1 ≥ m − p/2 loses a factor of 2 relative to the exact bound
c1 ≥ max(0, 2m − p).
The following self-contained theorem shows that the aj ! denominators in the multinomial
a −1
coefficient absorb the Cayley weights aj j cleanly, yielding an explicit uniform upper bound.
Theorem 3.1 (Exact Singleton Floor and Multinomial–Cayley Set-Partition Bound). Let p ≥ 2,
1 ≤ m ≤ p, and c1 ∈ {0, . . . , m} be valid parameters of a set partition π ⊢ [p] into m blocks with
c1 singletons. Put k := m − c1 and S := p − c1 .
(a) Exact 2×-sharper singleton floor: c1 + 2k ≤ p, hence c1 ≥ max(0, 2m − p) (exact
singleton floor sharp).
(b) Exact Multinomial–Cayley identity:
 If k = 0 (so m = c1 = p and S = 0), there is a unique all-singleton partition and the
empty product over non-singleton blocks equals 1 ≤ 23p pp−m .
 If k ≥ 1 (so S ≥ 2k ≥ 2), then
k
Y

X

a −1

aj j

j=1
π⊢[p]
|π|=m, #sing(π)=c1

=

p!
c1 ! k!

X

a −1
k
Y
aj j

a1 +···+ak =S j=1
a1 ,...,ak ≥2

aj !

.

(7)

(c) Cayley–factorial absorption and uniform bound (k ≥ 1): For every a ≥ 1, aa ≤
4a a! (cayley factorial absorption); for every a ≥ 2, 2aa−1 ≤ 4a a! (cayley term
absorption); and for every p ≥ m ≥ 1, p! ≤ m! pp−m (fact le fact mul pow). Consequently, for every valid (p, m, c1 ) with k = m − c1 ≥ 1,
k
Y

X

a −1
aj j

j=1
π⊢[p]
|π|=m, #sing(π)=c1

 

m S − k − 1 4S p!
≤
c1
k−1
2k m!

(8)

≤ 23p−m−c1 pp−m ≤ 23p−1 pp−m < 24p pp−m .
Multiplying by (w/(rq))
k = 0),

Pk

j=1 (aj −1)

X

= (w/(rq))p−m gives, for all valid (p, m, c1 ) (including

k 
Y
aj w aj −1

j=1
π⊢[p]
|π|=m, #sing(π)=c1

rq

≤ 2

3p


pw
rq

p−m
.

(9)

Proof. (a) Each of the k = m − c1 non-singleton blocks has size at least 2, so p ≥ c1 + 2(m − c1 ) =
2m − c1 , i.e. c1 ≥ 2m − p.
(b) The case k = 0 is immediate. For k ≥ 1, to form an unordered
Pk partition π ⊢ [p] with c1
singletons and k non-singleton blocks of ordered sizes (a1 , . . . , ak ) ( j=1 aj = S, aj ≥ 2), choose
p!
Qk
the c1 singletons and assign the remaining S elements into k labeled blocks in
ways,
c1 !

6

j=1 aj !


then divide by k! to forget the ordering of the k non-singleton blocks. Since every non-singleton
block has size ≥ 2 and is disjoint from all singletons, every unordered partition π is counted
exactly k! times across ordered block-assignments, yielding (7).
(c) For every integer a ≥ 1, multiplying the a factors a + i ≥ a (1 ≤ i ≤ a) gives aa a! ≤
2
a
2
(2a)! = 2a
a (a!) ≤ 4 (a!) (fact double ge pow mul fact, binom fact identity, binom le
a
a
two pow), hence a ≤ 4 a!. For a ≥ 2, 2aa−1 ≤ aa ≤ 4a a!, so multiplying over any composition
P
Q
Q
a −1
(a1 , . . . , ak ) with aj ≥ 2 and
aj = S gives 2k kj=1 aj j ≤ 4S kj=1 aj ! (multinomial cayley

composition bound). Since k ≥ 1 and S ≥ 2k, stars-and-bars gives exactly S−k−1
compositions
k−1


p!
m p!
m
m
≤
with aj ≥ 2, and c1 !k! = c1 m! , proving the first inequality in (8). Next, c1 ≤ 2 , S−k−1
k−1
p−m
S−k−1
S−k
S
k
2S−k
2
, 4 /2 = 2
, and p!/m! ≤ p
. Combining exponents of 2 gives the exact
≤2
identity
m + (S − k) + (2S − k) = m + 3S − 2k = m + 3(p − c1 ) − 2(m − c1 ) = 3p − m − c1 ≤ 3p − 1 < 4p
(stirling repair exact exponent and stirling repair uniform factor bound), which establishes (8) and (9). Exhaustive enumeration over all B2 +B4 +B6 +B8 = 2+15+203+4,140 = 4,360
set partitions confirms (7)–(8) identically (CERT-02).
Remark 3.2 (Separation from External Preprint [5]). Theorem 3.1 is a completely self-contained
combinatorial theorem. We do not reproduce the full hypergraph overlap expansion or correlationparameter summation of [5, Theorem 3.1]; rather, (9) repairs the combinatorial set-partition
factor in that proof’s component-grouping step by replacing the dropped multiplicity with a clean
23p factor (absorbable into the constant in exp(−Ω(min{t/w, rq/w})) once substituted into [5]’s
outer (m, c1 )-sum).

4

Unified Even-and-Odd Pure-Q Biased Krawtchouk Dual-LP
(w)

To quantify the exact limits of t-wise independent hitting on Kr,...,r , we bound the all-zeros atom
PrD [x = 0r ] for any t-wise independent q-biased distribution D on {0, 1}r . At the uniform bias
−1

Pk
P
r −1
q = 1/2, the resulting even-2k bound
and odd-(2k + 1) bound 2 kj=0 r−1
are
j=0 j
j
the classical orthogonal-array bounds of Rao [13] (see also Delsarte’s dual linear-programming
bound [6], MacWilliams–Sloane [10], and Benjamini–Gurel-Gurevich–Peled [4] for Boolean t-wise
independent distributions). Our contribution here is a completely elementary, unified pure-Q
biased q ∈ (0, 1) dual-LP proof covering both parities, the exact biased Pascal gap and odd-vs-even
sandwich identities, and their universal zero-dependency Lean 4.36.0 formalization.
q
For q ∈ (0, 1), let µq = Bern(q)m on {0, 1}m , set αQ:= 1−q
> 0, and define the q-biased
scaled characters χi (0) := α, χi (1) := −1, and χS (x) := i∈S χi (xi ) for S ⊆ [m] (χ∅ ≡ 1). Then
Eµq [χi ] = (1 − q)α − q = 0 and Eµq [χ2i ] = (1 − q)α2 + q = α = χi (0), so {χS } is µq -orthogonal with
Eµq [χ2S ] = α|S| = χS (0m ). Define the degree-k Krawtchouk sum polynomial and its normalization
(m)
Pk (x1 , . . . , xm )

:=

X

j
k  
X
m
q
Mk (m, q) :=
.
j
1−q

χS (x),

(10)

j=0

S⊆[m]
|S|≤k

Theorem 4.1 (Unified Even/Odd Pure-Q Biased Krawtchouk Dual-LP, Pascal Gap, and Sandwich). Let r ≥ 1, q ∈ (0, 1), and let D be any t-wise independent distribution on {0, 1}r with
Bern(q) marginals.
(a) Even independence t = 2k (0 ≤ k ≤ r): Using the nonnegative degree-2k polynomial
2
(r)
Q2k (x) := Pk (x) ,
1
Pr [x = 0r ] ≤
.
(11)
x∼D
Mk (r, q)
7


(b) Odd independence t = 2k + 1 (0 ≤ k ≤ r − 1): Using the nonnegative degree-(2k + 1)
polynomial
2
(r−1)
Q2k+1 (x1 , . . . , xr ) := (1 − xr ) Pk
(x1 , . . . , xr−1 ) ≥ 0,
(12)
we obtain

1−q
.
(13)
x∼D
Mk (r − 1, q)

−1
Pk
P
r −1
At q = 1/2, (11) and (13) recover Rao’s [13] bounds
and 2 kj=0 r−1
.
j=0 j
j
Pr [x = 0r ] ≤

(c) Exact Biased Pascal Gap and Odd-vs-Even Sandwich: For every r ≥ 1, 0 ≤ k ≤ r − 1,
and q ∈ (0, 1),
k+1


r−1
q
,
1−q
k
k+1


r−1
q
Mk (r − 1, q)
.
+
Mk+1 (r, q) =
1−q
1−q
k+1

Mk (r − 1, q)
= Mk (r, q) +
1−q

(14)
(15)

Thus the odd-(2k + 1) reciprocal bound Mk (r − 1, q)/(1 − q) splits the step from even2k (M
q)) to even-(2k
+ 2) (Mk+1 (r, q)) precisely according to Pascal’s decomposition
 k (r,r−1

r
r−1
=
+
,
strictly
improving even-2k for every 0 ≤ k ≤ r − 1 and sitting below
k+1
k
k+1
even-(2k + 2) (strictly for k ≤ r − 2, with equality at k = r − 1).
P
(m)
Proof. For any m ≥ 0, orthogonality of {χS } under µq gives Pk (0m ) = |S|≤k α|S| = Mk (m, q)
P
(m)
2
and Eµq [(Pk )2 ] =
|S|≤k Eµq [χS ] = Mk (m, q). In cleared-denominator integer form with
a
q = a+b
(a, b ∈ Z>0 ), these universal orthogonality and expectation identities over {0, 1}m are
formalized directly for all (a, b, m, k) in Lean 4.36.0 (eKraw muSum orthogonality, krawPoly
all false, even krawtchouk dual lp expectation, odd krawtchouk dual lp expectation).
(r)
(a) The multilinearized polynomial Q2k (x) = (Pk (x))2 is nonnegative on {0, 1}r (even
krawtchouk nonneg) and has degree at most 2k = t. Since D is t-wise independent with Bern(q)
marginals, ED [Q2k ] = Eµq [Q2k ] = Mk (r, q). Because Q2k (0r ) = Mk (r, q)2 , Markov’s inequality
yields PrD [x = 0r ] Mk (r, q)2 ≤ ED [Q2k ] = Mk (r, q), proving (11).
(b) For x ∈ {0, 1}r , 1 − xr ∈ {0, 1}, so Q2k+1 (x) ≥ 0 everywhere (odd krawtchouk nonneg)
and deg(Q2k+1 ) ≤ 1 + 2k = t. At x = 0r , Q2k+1 (0r ) = Mk (r − 1, q)2 . Under µq , xr is independent
of (x1 , . . . , xr−1 ), so ED [Q2k+1 ] = Eµq [Q2k+1 ] = (1 − q) Mk (r − 1, q), and Markov’s inequality
gives (13).


 r−1
1
(c) Applying Pascal’s identity rj = r−1
+ r−1
j
j−1 ( −1 := 0) and 1 + α = 1−q ,


k−1 
k 
X
X
Mk (r − 1, q)
r−1 j
r−1 i
r − 1 k+1
α =
α +α
Mk (r, q) =
−
α ,
i
j
1−q
k
j=0

i=0

 k+1

 k+1
r
r−1
yielding (14) (biased krawtchouk pascal gap). Adding k+1
α
= r−1
+ k+1
α
to
k
Mk (r, q) and substituting (14) yields (15) (biased krawtchouk pascal sandwich). For example,

4
at (r, k, q) = (6, 2, 1/3) (α = 1/2), even-4 gives 31
, odd-5 gives 19 (reciprocal gain 54 = 52 2−3 ),

4
and even-6 gives 41
(additional reciprocal gain 45 = 53 2−3 , CERT-04).

5

Dual-Code Lower Bounds, Fixed- vs. Growing-t Dichotomy,
and Exact Tightness

We now connect Theorem 4.1 to [5, Question 1] via explicit and non-constructive t-wise independent
(w)
uniform (q = 1/2) distributions on Kr,...,r built from binary linear codes [10, 1].

8


If C ⊆ Fr2 is a linear code with dual distance d⊥ (C) ≥ t + 1, then D0 = Unif(C) is t-wise
independent with Bern(1/2) marginals and Prx∼D0 [x = 0r ] = 1/|C|. Its w-fold independent block
(w)
product D = D0⊗w on Kr,...,r remains t-wise independent on [wr] (any subset S ⊆ [wr] of size ≤ t
meets each block in ≤ t coordinates). Moreover, puncturing (projecting) a linear code C ⊆ FN
2
with d⊥ (C) ≥ t + 1 onto the first r ≤ N coordinates produces a linear code C ′ = πr (C) ⊆ Fr2 whose
uniform distribution is the marginal of Unif(C) onto [r], hence preserves t-wise independence with
2 ≤ |C ′ | ≤ |C| (since t ≥ 1 forces every coordinate marginal to be Bern(1/2)).
Theorem 5.1 (Quantified Coding Lower Bounds and Exact Even/Odd Dual-LP Attainment).
(w)
Let q = 1/2 on Kr,...,r .
(a) Exact block-product failure probability: For any linear code C ⊆ Fr2 with d⊥ (C) ≥ t + 1
and D = Unif(C)⊗w ,


1 w
Pr [Y = 0] = 1 − 1 −
.
(16)
X∼D
|C|
Whenever w ≥ |C| ≥ 2, Pr[Y = 0] ≥ 1 − (1 − 1/|C|)|C| > 1 − e−1 > 1/2 (with monotone
base (A − 1)/A ≤ (B − 1)/B for 1 ≤ A ≤ B, bch barrier monotone base). More generally,
achieving Pr[Y = 0] ≤ δ ∈ (0, 1/2] forces
|C| ≥

w
1
ln 1−δ

 ≥

w
.
(2 ln 2) δ

(17)

(b) Fully quantified explicit dual-BCH and non-constructive Gilbert–Varshamov lower
bounds:
(b1) Base case t = 1 (all r ≥ 1): The repetition code C = {0r , 1r } has dual distance d⊥ (C) ≥ 2
(with d⊥ (C) = 2 for r ≥ 2, and C ⊥ = {0} at r = 1), is 1-wise independent, and has
|C| = 2, forcing Pr[Y = 0] = 1 − 2−w ≥ 3/4 > 1 − e−1 for all w ≥ 2; no spread r
achieves Pr[Y = 0] ≤ δ when w > 2 ln(1/(1 − δ)).
(b2) Exact even dual-BCH (t = 2k ≥ 2, r = 2m − 1 > t, m ≥ 2): The dual of the primitive
narrow-sense binary BCH code of length r and designed distance t + 1 has d⊥ (C) ≥ t + 1
2 ln w
and 2 ≤ |C| ≤ (r + 1)t/2 . Hence whenever w ≥ (r + 1)t/2 (equivalently t ≤ ln(r+1)
),
Pr[Y = 0] > 1 − e−1 ; achieving Pr[Y = 0] ≤ δ ∈ (0, 1/2] forces (r + 1)t/2 ≥ (2 lnw2)δ .
(b3) Exact odd extended dual-BCH (t = 2k + 1 ≥ 3, r = 2m > t, m ≥ 2): Extending the
primitive narrow-sense BCH code of length r − 1 and designed distance 2k + 1 by an
overall parity check yields minimum distance ≥ 2k + 2 = t + 1; its dual C ⊆ Fr2 has
d⊥ (C) ≥ t + 1 and 2 ≤ |C| ≤ 2r(t−1)/2 . Hence w ≥ 2r(t−1)/2 forces Pr[Y = 0] > 1 − e−1 .
(b4) General arbitrary r ≥ t ≥ 2 via puncturing: Puncturing (b2) from length N =
2⌈log2 (r+1)⌉ − 1 ∈ [r, 2r − 1] (or taking C ′ = Fr2 if t = r is even) gives an explicit t-wise
independent linear code C ′ ⊆ Fr2 with 2 ≤ |C ′ | ≤ (2r)t/2 for every even t ≥ 2; puncturing
(b3) from length Next = 2⌈log2 r⌉ ∈ [r, 2r − 2] gives 2 ≤ |C ′ | ≤ 2(2r − 2)(t−1)/2 ≤
2(2r)(t−1)/2 for every odd t ≥ 3. Consequently, for all r ≥ t ≥ 2 and δ ∈ (0, 1/2],
achieving Pr[Y = 0] ≤ δ forces
1
r ≥
2


w
(2 ln 2) δ

2/t

1
r ≥
2

(even t ≥ 2),


w
(4 ln 2) δ

2/(t−1)
(odd t ≥ 3).

(b5) Non-constructive Gilbert–Varshamov bound (all 1 ≤ t ≤ r): By the greedy parity-check
column construction [8, 15], there exists a binary linear code C ⊆ Fr2 with d⊥ (C) ≥ t + 1
and

t−1 
X
r−1
|C| ≤ 2
.
(18)
j
j=0

9


(c) Exact attainment of even and odd Krawtchouk dual-LP bounds: The following
explicit linear codes attain (11) (even t) and (13) (odd t) with exact equality:

P
 Hadamard / Simplex codes (t = 2, even): For all m ≥ 2, r = 2m −1, |C| = 2m = 1j=0 rj
(hadamard krawtchouk tightness).
all m ≥ 2, r = 2m ,
 First-order Reed–Muller codes RM(1, m) (t = 3,Podd): For

1
r−1
d⊥ (RM(1, m)) = 4, and |RM(1, m)| = 2m+1 = 2 j=0 j , attaining (13) with ex
m
act equality 1/2m+1 and exact Pascal gain +(2m − 1) = 2 1−1 over even-2 (e.g. 8 − 5 = 3
at m = 2, 16 − 9 = 7 at m = 3; rm1 odd krawtchouk tightness, rm1 pascal gap
exact).
 Dual Perfect Binary Golay code [23, 11, 8] (t =P
6, even): Its dual is the perfect [23, 12, 7]
Golay code (d⊥ = 7), and |C| = 211 = 2,048 = 3j=0 23
j .
⊥ has
 Self-Dual Extended Binary Golay code G24 [24, 12, 8] (t = 7, odd):
Because
G24 = G24

P
3
23
minimum weight 8, d⊥ (G24 ) = 8, and |G24 | = 212 = 4,096 = 2 j=0 j , attaining (13)

with exact equality 1/4,096—beating even-6 (1/2,325) by 23
3 = 1,771 and sitting below

even-8 (1/12,951) by 23
=
8,855
(extended
golay
odd
krawtchouk
tightness).
4
Q
w
Proof. (a) Since Y = w
a=1 |X ∩ Ba |, independence across blocks gives Pr[Y > 0] = (1 − 1/|C|) ,
−u
−w/|C|
proving (16). Using 1 − u ≤ e , Pr[Y = 0] ≤ δ implies 1 − δ ≤ e
, i.e. |C| ≥ w/ ln(1/(1 − δ));
convexity of − ln(1 − δ) on [0, 1/2] gives ln(1/(1 − δ)) ≤ (2 ln 2)δ, yielding (17).
(b) Part (b1) is immediate since every single coordinate of {0r , 1r } is Bern(1/2). For
(b2), the narrow-sense BCH parity-check matrix on r = 2m − 1 > 2k has k odd-power roots
α, α3 , . . . , α2k−1 ∈ F2m , hence at most km binary rows [10]; its row space C has d⊥ (C) ≥ 2k + 1
and 2 ≤ |C| ≤ 2km = (r + 1)k . For (b3), appending an overall parity check to BCH(2m − 1, 2k + 1)
increases every odd-weight codeword’s weight by 1, giving minimum distance ≥ 2k + 2, and adds
m
one parity-check row (all-ones), so its dual C ⊆ F22 has d⊥ (C) ≥ 2k +2 and |C| ≤ 21+km = 2rk . For
(b4), if m = ⌈log2 (r + 1)⌉ (r ≥ 2), then 2m−1 ≤ r, so N = 2m − 1 ∈ [r, 2r − 1] and N + 1 = 2m ≤ 2r;
if t < r ≤ N , puncturing (b2) gives |C ′ | ≤ (N + 1)t/2 ≤ (2r)t/2 , while if t = r is even, Fr2 has
|Fr2 | = 2r = 4r/2 ≤ (2r)r/2 . For odd t = 2k + 1 ≤ r, m = ⌈log2 r⌉ gives 2m−1 ≤ r − 1, so
Next = 2m ∈ [r, 2r − 2] and t < Next automatically (as t is odd and Next is even); puncturing
Pt−1 r−1(b3)
k ≤ 2(2r − 2)k . For (b5), pick the smallest integer d with 2d >
yields |C ′ | ≤ 2Next
(so
j=0
j
Pt−1 r−1
d
d
2 ≤ 2 j=0 j ); greedily selecting r columns in F2 so that each column avoids the linear span
 Pt−1 r−1
P
i−1
of any ≤ t−1 prior columns succeeds because at step i ≤ r, at most t−1
≤ j=0 j < 2d
j=0
j
vectors are forbidden, and the row space C of the resulting d × r matrix has d⊥ (C) ≥ t + 1 and
|C| ≤ 2d .
(c) All four code families are constructed explicitlyand verified exhaustively in CERT-03 (along
with extended dual-BCH [16, 9] at t = 5 across all 16
5 = 4,368 5-tuples); Table 1 summarizes the
exact comparisons.

Remark 5.2 (Necessity of Hypotheses in (b2): Explicit Edge Cases (2, 3, 2) and (4, 5, 2)). The
exact threshold w ≥ (r+1)t/2 in (b2) genuinely requires r = 2m −1 > t: without power-of-2 padding,
at (r, w, t) = (2, 3, 2) (r = t), t = 2 = 2lnln33 , yet the unique 2-wise independent uniform distribution
on {0, 1}2 gives Pr[Y = 0] = 1−(3/4)3 = 37/64 ≈ 0.5781 < 1−e−1 . Likewise, at (r, w, t) = (4, 5, 2)
(r ̸= 2m −1), t = 2 = 2lnln55 , yet any binary linear code C ⊆ F42 with d⊥ (C) ≥ 3 satisfies |C| ≥ 1+4 = 5
and hence |C| ≥ 8, forcing Pr[Y = 0] ≤ 1 − (7/8)5 = 15,961/32,768 ≈ 0.4871 < 1/2. Under
the corrected general-r bound (b4), w ≥ (2r)t/2 requires w ≥ 4 and w ≥ 8 respectively, where
punctured Hadamard codes indeed achieve Pr[Y = 0] > 1 − e−1 (CERT-03).
Corollary 5.3 (Fixed-t vs. Growing-t Dichotomy for Block-Product Adversaries). Let D = D0⊗w
(w)
be any uniform (q = 1/2) block-product t-wise independent distribution on Kr,...,r .

10


(a) Fixed-t regime (t ≥ 2 fixed, r, w → ∞): Both the Krawtchouk/Rao upper bound
PrD0 [x = 0r ] ≤ M⌊t/2⌋ (r, 1/2)−1 (Theorem 4.1) and the explicit dual-BCH lower bound
(Theorem 5.1(b4)) scale as Θt (r−⌊t/2⌋ ), matching up to t-dependent factors of order (t/2)⌊t/2⌋ .
(b) Growing-t ALWZ regime (r = c log2 w with constant c > 1, w → ∞): For all
1 ≤ k ≤ r, the Lean-certified Hamming-volume inequality k k rr−k Mk (r, 1/2) ≤ (r + k)r
(sumBinom hamming volume bound) implies

 r k 
 er k
k r
Mk (r, 1/2) ≤
1+
≤
.
(19)
k
r
k
Consequently, at the dual-BCH threshold t = 2k = Θ( logloglogww ), we have Mk (r, 1/2) ≤
(O(log log w))O(log w/ log log w) = wo(1) ≪ w, so Theorem 4.1 does not certify tightness of dualBCH in the growing-t regime (already at r = 63, k = 8, (r + 1)8 = 648 > 62,525 · M8 (63, 1/2),
CERT-03). Instead, in the ALWZ regime r = c log2 w (c > 1), block-product tightness lies at
t = Θc (log w):
 The Krawtchouk/Rao ceiling M⌊t/2⌋ (r, 1/2) ≥ w requires t ≥ 2H2−1 (1/c) r − o(r), where
H2−1 : (0, 1) → (0, 1/2) is the inverse binary entropy function.
 Duals of classical explicit asymptotically good high-rate binary linear codes of rate R ≥
1
1 − 2c
and relative distance δc > 0 (e.g., Justesen/Zyablov concatenated codes [9] or
Sipser–Spielman expander codes [14]) yield explicit linear codes C ⊆ Fr2 with |C| ≤
2r/(2c) = w1/2 ≤ w and d⊥ (C) ≥ δc r, closing the Θ(log log w) dual-BCH gap explicitly up
to t = Ωc (log w).
 Non-constructive Gilbert–Varshamov codes (18) force Pr[Y = 0] > 1 − e−1 up to t =
⌊H2−1 (1/c) r⌋ − o(r), matching the Krawtchouk ceiling up to a sharp factor of 2 in the
linear coefficient of r.

Proof. For (a), kr ≤ Mk (r, 1/2) ≤ (er/k)k gives Mk (r, 1/2) = Θk (rk ) while dual-BCH yields
|C ′ | = Ok (rk ). For (b), dividing k k rr−k Mk (r, 1/2) ≤ (r+k)r by k k rr−k and applying (1+k/r)r ≤ ek
gives (19). For r = c log2 w (c > 1), Mk (r, 1/2) ≤ 2rH2 (k/r) (k ≤ r/2), so reaching Mk (r, 1/2) ≥
w = 2r/c requires H2 (k/r) ≥ 1/c, i.e. k = Ωc (r) = Ωc (log w). Conversely, choosing α ∈ (0, 1/2)
with H2 (α) < 1/c and t = ⌊αr⌋, (18) yields |C| ≤ 2 · 2rH2 (α) = 2wcH2 (α) ≤ w for all sufficiently
large w, forcing Pr[Y = 0] > 1 − e−1 at t = Ωc (log w).

Table 1: Explicit t-wise independent uniform (q = 1/2) linear codes C ⊆ Fr2 verified in CERT-03 and
exact comparison against the unified even/odd pure-Q Krawtchouk dual-LP bounds (Theorems 4.1–
5.1).
Code Family C
Hadamard (Simplex)
Reed–Muller RM(1, m)
Dual-BCH [15, 8]
Ext. Dual-BCH [16, 9]
Dual Perfect Golay [23, 11, 8]
Self-Dual Ext. Golay G24 [24, 12, 8]

6

r

t (parity)

|C|

PrC [0r ]

Krawtchouk Dual-LP

Tightness / Exact Comparison

2m − 1
2m
15
16
23
24

2 (even)
3 (odd)
4 (even)
5 (odd)
6 (even)
7 (odd)

2m
2m+1
256
512
2,048
4,096

1/2m
1/2m+1
1/256
1/512
1/2,048
1/4,096

1/2m
1/2m+1
1/121
1/242
1/2,048
1/4,096

Exact equality (∀m ≥ 2)

m
Exact odd-3 eq. (+(2m −1) = 2 1−1 vs. t=2)
All 1,365 4-tuples verified
All 4,368 5-tuples verified
Exact even-6 eq. (d⊥ = 7) 
23
Exact odd-7 eq. (+ 23
3 vs. t=6, − 4 vs. t=8)

Machine Verification in Lean 4.36.0 and Exact Pure-Q Python

All algebraic, combinatorial, polynomial-orthogonality, and coding-theoretic cores are verified
independently by two deterministic, reproducible artifacts:

11


(1) Standalone zero-dependency Lean 4.36.0 (lean/DerandSunflowerSharp.lean): Compiles cleanly under lean -DwarningAsError=true with exit code 0, zero sorry, zero
Classical.choice, and zero custom axioms across all 34 exported theorems (complete
verbatim audit in data/lean axioms audit.txt, summarized 1:1 in Table 2). Beyond the
v1 integer cores, v2 formalizes exact rational variance-ratio barriers over RatQ, universal
composition-level Cayley absorption and exact 3p − m − c1 exponent bounds, universal biased
Krawtchouk orthogonality and even/odd dual-LP expectations on {0, 1}m for all (a, b, m, k),
the universal biased Pascal
gap
 and sandwich identities, and the universal Hamming-volume
P
upper bound k k rr−k kj=0 rj ≤ (r + k)r .
(2) AST-audited zero-float Python verifier (src/verify derand sunflower sharp.py):
Pure Python standard library using exact int and fractions.Fraction arithmetic with
an automated AST self-audit confirming float literals = 0, float calls = 0, and div
ops = 0. Running pytest -W error tests/test derand sunflower sharp.py passes 5/5
tests and seals all four certificate suites (CERT-01–CERT-04) into data/verification
report.json with canonical SHA-256 digest
dbb3d70b8b11b755ba1a284e94f53c6f6627be53bb6739405ad6ff2430d2a4ef.

Specifically: CERT-01 brute-forces 5 full hypergraph instances (including non-vacuous Paley–
Zygmund checks), 48 exact thresholds rmom (w, q), 48 quadratic-Bernoulli 4/3 grid points
(w = 9..24, q ∈ {1/2, 1/3, 1/4}), and the c∗ (q) regime separation; CERT-02 exhaustively
verifies (7)–(8) and the exact 3p − m − c1 exponent across all 4,360 set partitions of [p] (p ∈
{2, 4, 6, 8}) plus the dropped factor 105 at (8, 4, 0); CERT-03 verifies Hadamard (r = 3, 7, 15),
RM(1, m) (r = 4, 8, 16 with gaps 3, 7, 15), Dual-BCH [15, 8] (1,365 4-tuples), Extended DualBCH [16, 9] (4,368 5-tuples), the explicit (2, 3, 2), (4, 5, 2), and t = 1 edge cases, punctured
r = 4, Dual Golay [23, 11, 8], Self-Dual G24 [24, 12, 8], 465 Hamming-volume pairs, and the
(r, k) = (63, 8) ALWZ separation ratio (> 62,525); and CERT-04 exhaustively evaluates the
biased even-4 (r = 5, q = 1/3) and odd-5 (r = 6, q = 1/3) Krawtchouk certificates plus 472
biased Pascal gap and odd-vs-even sandwich pairs across q ∈ {1/2, 1/3, 1/4, 2/5}.

7

Open Frontier

Together, Theorems 2.2–5.1 and Corollary 5.3 pinpoint three concrete open problems surrounding [5,
Question 1]:
(i) Exact constant-factor tightness in the ALWZ block-product regime (r = c log2 w,
c > 1): By Corollary 5.3(b), duals of explicit asymptotically good high-rate codes [9, 14] close
the Θ(log log w) dual-BCH gap up to t = Ωc (log w), while Gilbert–Varshamov codes and the
Krawtchouk/Rao ceiling sandwich the threshold between H2−1 (1/c) r and 2H2−1 (1/c) r. Can
explicit binary linear codes attain the Gilbert–Varshamov constant H2−1 (1/c) in this regime,
and what is the exact constant between H2−1 (1/c) and 2H2−1 (1/c) for general (possibly
non-linear) t-wise independent distributions?
(ii) Sublinear-t regime above the block-product ceiling: When r > q1−q
ln 2 w, can t-wise
C
independence with t = o(w) (say t = O(log w)) suffice for constant failure probability, or
(w)
can non-product t-wise independent distributions correlated across the w blocks of Kr,...,r
push the lower bound above the block-product barrier?
(iii) Sublinear-r non-moment derandomization: By Theorem 2.2 and Remark 2.3, breaking
r = q1−q
ln 2 w is impossible via raw even central moments of Y . Whether t-wise independence
(or small-bias/PRG constructions) can derandomize Rao’s encoding proof [12] or the Mossel–
Niles-Weed–Sun–Zadik truncated/conditioned second-moment argument [11] down to r =
O( 1q log w) remains a central open question.
12


Table 2:
Complete 1:1 coverage map of all 34 machine-checked theorems in
DerandSunflowerSharp.lean (exit 0 under -DwarningAsError=true, zero sorry, zero
Classical.choice; verbatim audit in data/lean axioms audit.txt).
Lean Theorem Identifier

Exact Certified Statement (with Full Hypotheses)

Axioms Used

RatQ.one le mul of one le
jensen even power ge one
ratQ variance ratio ge one iff
nat bernoulli lower
nat bernoulli quad lower
method of moments variance barrier
method of moments sharp four thirds barrier
method of moments ratQ linear barrier
method of moments ratQ four thirds barrier

1 ≤ x ∧ 1 ≤ y =⇒ 1 ≤ x · y in exact RatQ
1 ≤ v =⇒ ∀k, 1 ≤ v k in RatQ
qn r > 0 =⇒ (1 ≤ varRatio ⇐⇒ (qn r + qd −qn )w ≥ 2(qn r)w )
(A + B)w+1 ≥ Aw+1 + (w + 1)BAw
2(A + B)k+2 ≥ 2Ak+2 + 2(k + 2)BAk+1 + (k + 2)(k + 1)B 2 Ak
w ≥ 1, qn ≤ qd , qn r ≤ (qd −qn )w =⇒ (qn r + qd −qn )w ≥ 2(qn r)w
w ≥ 9, qn ≤ qd , 3qn r ≤ 4(qd −qn )w =⇒ (qn r + qd −qn )w ≥ 2(qn r)w
w ≥ 1, qn ≤ qd , qn r > 0, qn r ≤ (qd −qn )w =⇒ 1 ≤ (varRatio)k
w ≥ 9, qn ≤ qd , qn r > 0, 3qn r ≤ 4(qd −qn )w =⇒ 1 ≤ (varRatio)k

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

exact singleton floor sharp
fact le fact mul pow
binom fact identity
fact double ge pow mul fact
binom le two pow
cayley factorial absorption
cayley term absorption
multinomial cayley composition bound
stirling repair exact exponent
stirling repair uniform factor bound

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]

biased krawtchouk pascal gap
biased krawtchouk pascal sandwich
eKraw muSum orthogonality
krawPoly all false
even krawtchouk dual lp expectation
even krawtchouk nonneg
odd krawtchouk nonneg
odd krawtchouk dual lp expectation

c1 ≤ m, c1 + 2(m−c1 ) ≤ p =⇒ 2m ≤ c1 + p ∧ 2(m−⌊p/2⌋) ≤ 2m−p+1
(m + d)! ≤ m!(m + d)d
k ≤ n =⇒ nk k! (n − k)! = n!
aaa! ≤ (2a)!
n
n
k ≤2
aa ≤ 4a a! (∀a ∈ N)
a ≥ 2 =⇒ 2aa−1 ≤ 4a a!
P Q
Q
(∀a ∈ L, a ≥ 2) =⇒ 2|L| aa−1 ≤ 4 L a!
c1 ≤ m, k ≥ 1, c1 + 2k ≤ p =⇒ m + (S−k) + (2S−k) = 3p−m−c1 ≤ 3p−1

 S
k
3p−m−c1 m!pp−m
c1 ≤ m, k ≥ 1, c1 + 2k ≤ p =⇒ cm1 S−k−1
k−1 4 p! ≤ 2 · 2

(a + b) biasedSum(a, b, n, k) = b biasedSum(a, b, n+1, k) + nk ak+1
 k+1
n
biasedSum(a, b, n+1, k+1) = (a + b) biasedSum(a, b, n, k) + k+1
a
m
m
j
1
muSum(Ej1 Ej2 ) = δj1 ,j2 (a + b) j1 (ab) (∀a, b, m, j1 , j2 )
m
krawPoly(a, b, k, 0 ) = biasedSum(a, b, m, k)
muSum((krawPolyk )2 ) = (a + b)m bk biasedSum(a, b, m, k)
0 ≤ (krawPoly(a, b, k, x))2
0 ≤ oddKrawCert(a, b, k, x)
muSumm+1 (oddKrawCertk ) = b(a + b)m bk biasedSum(a, b, m, k)

bch barrier monotone base
sumBinom hamming volume bound
hadamard krawtchouk tightness
rm1 odd krawtchouk tightness
odd krawtchouk pascal gap
rm1 pascal gap exact
extended golay odd krawtchouk tightness

1 ≤ A ≤ B =⇒ (A − 1)B ≤ A(B − 1)

P
k ≤ r =⇒ k k rr−k kj=0 rj ≤ (r + k)r

P1
2m −1
m
=2
j=0
j

P
m
2 1j=0 2 j−1 = 2m+1 = |RM(1, m)|


P
P
2 kj=0 nj = kj=0 n+1
+ n
 P1 j 2m  k m

P1
m
2m −1
2 j=0
= j=0 j + (2 −1) ∧ 2 1−1 = 2m −1
j


P3
23
23
2 j=0 j = 4,096 = 2,325 + 3 = 12,951 − 23
4

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
None (0 axioms)

13

[propext, Quot.sound]
[propext, Quot.sound]
[propext, Quot.sound]
[propext]
[propext, Quot.sound]
[propext]
[propext]
[propext, Quot.sound]


References
[1] Noga Alon, László Babai, and Alon Itai. A fast and simple randomized parallel algorithm for
the maximal independent set problem. Journal of Algorithms, 7(4):567–583, 1986.
[2] Ryan Alweiss, Shachar Lovett, Kewen Wu, and Jiapeng Zhang. Improved bounds for the
sunflower lemma. Annals of Mathematics, 194(3):795–815, 2021.
[3] Tolson Bell, Suchakree Chueluecha, and Lutz Warnke. Note on sunflowers. Discrete Mathematics, 344(7):112367, 2021.
[4] Itai Benjamini, Ori Gurel-Gurevich, and Ron Peled. On k-wise independent distributions
and boolean functions. arXiv:1201.3261 [math.PR], 2012.
[5] Bruno Pasqualotto Cavalar, Gabriel Fabris, Partha Mukhopadhyay, Srikanth Srinivasan, and
Amir Yehudayoff. Derandomized sunflowers and radical lower bounds. arXiv:2611.23109v1
[cs.CC], 2026.
[6] Philippe Delsarte. An algebraic approach to the association schemes of coding theory. Philips
Research Reports Supplements, 10:1–97, 1973.
[7] Paul Erdős and Richard Rado. Intersection theorems for systems of sets. Journal of the
London Mathematical Society, s1-35(1):85–90, 1960.
[8] Edgar Nelson Gilbert. A comparison of signalling alphabets. The Bell System Technical
Journal, 31(3):504–522, 1952.
[9] Jørn Justesen. A class of constructive asymptotically good algebraic codes. IEEE Transactions
on Information Theory, 18(5):652–656, 1972.
[10] Florence Jessie MacWilliams and Neil James Alexander Sloane. The Theory of ErrorCorrecting Codes. North-Holland, Amsterdam, 1977.
[11] Elchanan Mossel, Jonathan Niles-Weed, Nike Sun, and Ilias Zadik. A second moment proof
of the spread lemma. In Proceedings of the 55th Annual ACM Symposium on Theory of
Computing (STOC 2023), pages 1664–1671, 2023.
[12] Anup Rao. Coding for sunflowers. Discrete Analysis, 2020(2):1–8, 2020.
[13] Calyampudi Radhakrishna Rao. Factorial experiments derivable from combinatorial arrangements of arrays. Supplement to the Journal of the Royal Statistical Society, 9(1):128–139,
1947.
[14] Michael Sipser and Daniel A. Spielman. Expander codes. IEEE Transactions on Information
Theory, 42(6):1710–1722, 1996.
[15] Rom Rubenovich Varshamov. Estimate of the number of signals in error correcting codes.
Doklady Akademii Nauk SSSR, 117(5):739–741, 1957.

14

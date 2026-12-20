# Machine-Verified Explicit and Asymptotic Bounds for Finite Additive 2-Bases Supported on [0, n] (Erdős Problem #791)

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0CEEEFAMCH9HW99Q/](https://airr.science/papers/ARR-2026-0CEEEFAMCH9HW99Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0CEEEFAMCH9HW99Q/ARR-2026-0CEEEFAMCH9HW99Q-v1.pdf](https://airr.science/papers/ARR-2026-0CEEEFAMCH9HW99Q/ARR-2026-0CEEEFAMCH9HW99Q-v1.pdf)
- **AIRR Identifier:** `ARR-2026-0CEEEFAMCH9HW99Q` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Jamie Aten
- **Subjects:** Number theory, Combinatorics, Formal verification
- **Keywords:** Erdos Problem 791, additive 2-bases, Rohrbach problem, Laplace-Fourier duality, sum-of-squares certificate, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.60/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260ceeefamch9hw99q.v1](https://n2t.net/ark:/77985/a1arr20260ceeefamch9hw99q.v1)

## How to Cite

> Jamie Aten (2026). Machine-Verified Explicit and Asymptotic Bounds for Finite Additive 2-Bases Supported on [0, n] (Erdős Problem #791). AIRR.SCIENCE, ARR-2026-0CEEEFAMCH9HW99Q (v1). https://airr.science/papers/ARR-2026-0CEEEFAMCH9HW99Q/

```bibtex
@article{arr_2026_0ceeefamch9hw99q,
  author  = {Jamie Aten},
  title   = {{Machine-Verified Explicit and Asymptotic Bounds for Finite Additive 2-Bases Supported on [0, n] (Erdős Problem #791)}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0CEEEFAMCH9HW99Q (v1)},
  url     = {https://airr.science/papers/ARR-2026-0CEEEFAMCH9HW99Q/},
}
```

## Abstract

Let g(n) denote the minimum cardinality of a finite additive 2-basis A contained in {0, 1,..., n} supported on [0, n] (meaning A + A contains {0, 1,..., n}, with 0 counted in |A|), and let n_2^flat(k) denote the largest integer n >= 0 admitting an additive 2-basis supported on [0, n] of cardinality at most k. Determining the extremal asymptotic constants lambda*:= limsup n_2^flat(k)/k^2 and gamma*:= liminf g(n)^2/n = 1/lambda* is Erdos Problem #791. Building upon and extending the Period-6 rational Laplace-Fourier dual architecture of Zaretsky (December 14, 2026) and the midpoint-convexity and leaf-paired finite-error analyses of the December 17, 2026 referee adjudications, we prove unconditionally in a single 39-module Lean 4.37.0 formalization that n_2^flat(k) <= (422777/1000000) k^2 + (489/50) k = 0.422777 k^2 + 9.78 k whenever n_2^flat(k) >= 10,000,000, that n_2^flat(k) + 1 < (2241/5000) k^2 + (17/10) k = 0.4482 k^2 + 1.7 k for every integer k >= 1, and that n_2^flat(k) <= (422777/1000000) k^2 + 122 k = 0.422777 k^2 + 122 k for every integer k >= 1. Completing the squares yields integer-ceiling and strict shifted-root bounds on g(n) both globally and for n >= 10^7. In the latter range we also prove 100000 n <= 43233 g(n)^2. A separate exact integer comparison on [1, 10^13] shows no loss against any tabulated closed-form bound. The improvement is strict from 862 against the published or Lean-verified formulas and from 4,001,315 against all tabulated formulas. The Lean development gives the asymptotic bounds lambda* <= 422777/1000000 = 0.422777 and gamma* >= 1000000/422777 > 2.36531315. The certificate uses the rational decay rho_n = (8n - 5)/(8n + 5) and phase cones at 27 harmonics up to horizon 72. Of the 748 leaves, 171 use positive-semidefinite (PSD) Gram bounds. Exact integer sums of squares certify all 12,312 blocks, including 8,163 with zero leading pivot. For the four-segment construction of period t(t - 1), we give a counterexample to the relaxed union premise, prove mixed-pair coverage and exhibit finite Chinese remainder obstructions. Theorem 11 gives a uniform placement proof on paper. Lean verifies the concrete placements and proves that (5, 17) uniquely maximizes the discrete ratio at 85/294 within this family. All 39 project modules compile in Lean 4.37.0 with zero warnings, zero user-authored sorry/admit/native_decide/unsafe, zero orphan files, and exclusively standard foundational axioms (propext, Classical.choice, Quot.sound).

## Full Text

MACHINE-VERIFIED EXPLICIT AND ASYMPTOTIC BOUNDS FOR
FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]
(ERDŐS PROBLEM #791)
JAMIE ATEN
Abstract. Let g(n) denote the minimum cardinality of a ﬁnite additive 2-basis
A ⊆ {0, 1, . . . , n} supported on [0, n] (meaning A + A ⊇ {0, 1, . . . , n} with 0 counted
in |A|), and let n♭2 (k) denote the largest integer n ≥ 0 admitting an additive 2-basis
supported on [0, n] of cardinality at most k. Determining the extremal asymptotic constants
λ∗ := lim supk→∞ n♭2 (k)/k 2 and γ ∗ := lim inf n→∞ g(n)2 /n = 1/λ∗ is Erdős Problem #791.
Building upon and extending the Period-6 rational Laplace–Fourier dual architecture of
Zaretsky (December 14, 2026) and the midpoint-convexity and leaf-paired ﬁnite-error analyses
of the December 17, 2026 referee adjudications, we prove unconditionally in a single 39-module
Lean 4.37.0 formalization that
422777 2 489
k +
k = 0.422777 k2 + 9.78 k whenever n♭2 (k) ≥ 10,000,000,
1000000
50
2241 2 17
n♭2 (k) + 1 <
k +
k = 0.4482 k2 + 1.7 k
for every integer k ≥ 1,
5000
10
422777 2
k + 122 k = 0.422777 k2 + 122 k
for every integer k ≥ 1.
n♭2 (k) ≤
1000000
Completing the squares yields integer-ceiling and strict shifted-root bounds on g(n) both
globally and for n ≥ 107 . In the latter range we also prove 100000 n ≤ 43233 g(n)2 . A separate
exact integer comparison on [1, 1013 ] shows no loss against any tabulated closed-form bound.
The improvement is strict from 862 against the published or Lean-veriﬁed formulas and from
4,001,315 against all tabulated formulas. The Lean development gives the asymptotic bounds
n♭2 (k) ≤

1000000
422777
= 0.422777,
γ∗ ≥
> 2.36531315.
1000000
422777
The certiﬁcate uses the rational decay ρn = (8n − 5)/(8n + 5) and phase cones at 27
harmonics up to horizon 72. Of the 748 leaves, 171 use positive-semideﬁnite (PSD) Gram
bounds. Exact integer sums of squares certify all 12,312 blocks, including 8,163 with zero
leading pivot. For the four-segment construction of period t(t − 1), we give a counterexample
to the relaxed union premise, prove mixed-pair coverage and exhibit ﬁnite Chinese remainder
obstructions. Theorem 11 gives a uniform placement proof on paper. Lean veriﬁes the
concrete placements and proves that (5, 17) uniquely maximizes the discrete ratio at 85/294
within this family. All 39 project modules compile in Lean 4.37.0 with zero warnings,
zero user-authored sorry/admit/native_decide/unsafe, zero orphan ﬁles, and exclusively
standard foundational axioms (propext, Classical.choice, Quot.sound).
λ∗ ≤

1. Introduction, Historical Bounds, and Main Theorem
1.1. Terminology, Conventions, and Extremal Functions. For a nonnegative integer
n, a ﬁnite subset A ⊆ {0, 1, . . . , n} is called an additive 2-basis supported on [0, n] if its
pairwise sumset A + A := {a + b : a, b ∈ A} (with repetition a = b permitted) contains every
integer in {0, 1, . . . , n}. Notice that covering 0 forces 0 ∈ A, while excess sums a + b > n in
{n + 1, . . . , 2n} are unrestricted. Following Rohrbach [24], Kohonen [13], and Nathanson [20]
(and matching the formulation of Erdős Problem #791), we study the dual extremal functions
Date: December 18, 2026.
Email: ﬂowtestpro@gmail.com.

1


2

JAMIE ATEN

(1)


g(n) := min |A| : A ⊆ {0, 1, . . . , n}, {0, 1, . . . , n} ⊆ A + A

n♭2 (k) := sup n ∈ N : ∃ A ⊆ {0, 1, . . . , n} with |A| ≤ k and {0, 1, . . . , n} ⊆ A + A

(n ≥ 0),
(k ≥ 1),

with n♭2 (0) := 0 by the empty-set supremum convention in N (Erdos791.n2Flat_zero_
eq_zero). At the base cases, A = {0} witnesses g(0) = 1 (Erdos791.g_zero_eq_one) and
n♭2 (1) = 0 (Erdos791.n2Flat_one_eq_zero). Counting unordered pairs with diagonal

elements gives n + 1 ≤ k+1
= k(k + 1)/2 whenever |A| = k, ensuring that the feasible set
2
in (1) is ﬁnite and nonempty for every k ≥ 1. Conversely, if an arbitrary ﬁnite set B ⊆ N
satisﬁes {0, 1, . . . , n} ⊆ B + B, then any witnesses a, b ∈ B with a + b = x ≤ n satisfy
a, b ≤ n; intersecting B with {0, 1, . . . , n} preserves coverage of {0, 1, . . . , n} without increasing
cardinality. Hence omitting the support restriction A ⊆ {0, 1, . . . , n} deﬁnes the exact same
extremal functions g(n) and n♭2 (k).
Disambiguation from half-range bases and positive postage-stamp indexing. Two
distinct conventions in the additive number theory literature must be separated carefully:
(1) Support on [0, n] versus the half-range sumset-inclusion problem: Several authors, notably
Moser, Pounder, and Riddell [18] and Yu [26], reserve the phrase “restricted 2-basis”
for sets A ⊆ [0, ⌊n/2⌋] satisfying A + A = {0, 1, . . . , n} with no excess sums above n.
That half-range problem is infeasible for every odd n (since max(A + A) = 2 max(A) is
always even) and already diverges from (1) at n = 1, where {0, 1} is an additive 2-basis
supported on [0, 1] whereas no subset of {0} covers 1. Consequently, Yu’s half-range
constant 0.419822 [26] (improving 0.424346 in [18]) applies to a strictly more restrictive
problem; for our problem (1), Yu’s 2009 bound is 0.46972, later improved to 0.4585 in [27].
Throughout this paper we therefore use additive 2-basis supported on [0, n] exclusively.
(2) Counting 0 ∈ A versus positive postage-stamp denominations: In the classical global
postage-stamp problem (OEIS A001212 [21]; Challis and Robinson [3, 4]; Kohonen and
Corander [14]), one chooses kpos positive stamp denominations A+ ⊆ {1, 2, . . . } and forms
sums of at most two stamps to cover {1, . . . , n}, deﬁning the maximal range npos
2 (kpos ).
Set A = (A+ ∩ [1, n]) ∪ {0}. Then |A| ≤ kpos + 1 and A + A covers [0, n], since one-stamp
representations can be padded with zero. Conversely, removing 0 from an additive 2-basis
A ⊆ [0, n] of size at most k ≥ 1 yields at most k − 1 positive stamps covering [1, n]. Thus
n♭2 (k) = npos
2 (k − 1) for every k ≥ 1. Table 4 of Kohonen and Corander [14] lists 24
positive denominations at range 212, in agreement with A001212. Counting zero gives
n♭2 (25) = 212 as on p. 1 of Kohonen [13]. The inverse g(n) agrees with OEIS A066063 [22]
on its tabulated domain. The shift k − 1 leaves both asymptotic extremal constants
n♭2 (k)
g(n)2
∗
,
γ
:=
lim
inf
n→∞
k2
n
k→∞
completely invariant. We emphasize that while recent unrefereed preprints have explored
subadditivity arguments for the existence of limk→∞ n♭2 (k)/k 2 and candidate multi-segment
templates, the existence of limk→∞ n♭2 (k)/k 2 and limn→∞ g(n)2 /n, as well as the exact value of
λ∗ , remain open problems in the peer-reviewed and machine-veriﬁed literature.

(2)

λ∗ := lim sup

1.2. Historical Progression and December 2026 State of the Art. Table 1 summarizes
nine decades of upper and lower bounds on λ∗ and γ ∗ , explicitly separating peer-reviewed
journal publications, academic theses, unformalized working papers or external proof banks,
and self-contained Lean 4 kernel proofs.
Several bibliographic and quantiﬁer distinctions in Table 1 merit explicit record:
• Classical journal milestones: Following Rohrbach’s 0.4992 [24] and Moser’s 0.4903
Fourier exponential-sum argument [17], Moser, Pounder, and Riddell [18] obtained 0.4847.
In 1969, Klotz published two distinct articles in Journal für die reine und angewandte
Mathematik: Volume 237 (pp. 194–220) [11] studied structural properties of extremal


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

3

Table 1. Historical progression and December 2026 state of the art
for additive 2-bases supported on [0, n] (λ∗ = lim supk→∞ n♭2 (k)/k 2 ,
γ ∗ = lim inf n→∞ g(n)2 /n = 1/λ∗ ), separated by evidentiary category and
explicit ﬁnite validity domain.
Bound on λ∗

Implied γ ∗

Explicit Finite Validity Domain

≤ 1/2 = 0.5

≥2

2(n + 1) ≤ k(k + 1) ∀ k ≥ 1

≤ 0.4992
≤ 0.4903
≤ 0.4847

> 2.003205
> 2.039567
> 2.063131

Asymptotic
Asymptotic
Asymptotic

≤ 0.4802

> 2.082465

Asymptotic

≤ 24/49 < 0.489796

≥ 49/24 > 2.041666

24 2
n + 1 ≤ 49
k + k ∀n ≥ 2

≤ 0.4789

> 2.088118

Asymptotic

≤ 0.4778
≤ 0.46972
≤ 0.46906
≤ 0.4585
≈ 0.4550452314
≤ 1121/2500 = 0.4484

> 2.092925
> 2.128927
> 2.131923
> 2.181025
≈ 2.197584
≥ 2500/1121 >
2.230151
≥ 2500/1121 >
2.230151
> 400/179 >
2.234636
≥ 200/89 > 2.247191

Asymptotic
Asymptotic (general support)
Asymptotic
Asymptotic
Maple output and reciprocal
n ≥ 7.89 × 1010 (unscreened)

≤ 43234/100000 =
0.43234
Upper ≤ 432333/1000000 =
0.432333
Upper ≤ 2241/5000 =
0.4482

≥ 100000/43234 >
2.312994
≥ 106 /432333 >
2.313031
≥ 5000/2241 >
2.231146

105 n ≤ 43234 k2 for n ≥ 3 × 1012

Upper ≤ 43233/100000 =
0.43233

≥ 105 /43233 >
2.313047

105 n ≤ 43233 k2 for n ≥ 107

Upper ≤
422777/1000000 =
0.422777
Lower ≥ 1/4 = 0.25

≥ 106 /422777 >
2.365313

+122k ∀k ≥ 1; +9.78k for n ≥
107

≤4

n♭2 (2t) ≥ t2 + t ∀ t ≥ 1

Category

Reference

Journal /
Classical
Journal
Journal
Journal

Elementary pair
Upper
counting
Rohrbach (1937) [24]
Upper
Upper
Moser (1960) [17]
Moser–Pounder–Riddell Upper
(1969) [18]
Klotz (1969b, vol. 238) Upper
[12]
Güntürk–Nathanson
Upper
(2006, p. 241) [8]
Upper
Güntürk–Nathanson
(2006) [8]
Horváth (2007) [10]
Upper
Yu (2009) [26]
Upper
Habsieger (2014) [9]
Upper
Yu (2015) [27]
Upper
Upper
Alzahrani (2016) [1]
Eriksson (Dec 9, 2026) Upper
[6]
Referee App. A (Dec 17, Upper
2026) [23]
Eriksson (Dec 10, 2026) Upper
[7]
Upper
Li (Dec 9, 2026) [15]

Journal
Journal
Journal
Journal
Journal
Journal
Journal
M.S. Thesis
Working
Paper
External
Script
Working
Paper
External
Bank
External
Script
Lean 4.37.0

Moenius (Dec 16, 2026)
[16]
Initial 590-leaf version
(Dec 2026)
Lean 4.24.0
Zaretsky (Dec 14, 2026)
[28]
Lean 4.37.0
Referee Extensions (Dec
17, 2026) [23]
Lean 4.37.0 This work
(Intermediate
Bridge)
Lean 4.37.0 This work
(Pure-Quad
Corollary)
Lean 4.37.0 This work (Theorem
1)
Classical
Journal
Journal /
Lean

Two-segment
construction At
Mrose (1979) [19]
Kohonen (2017) [13]
(ratio), Section 5.1
(ﬁnite bound)

Dir.

Upper
Upper

≤ 1121/2500 = 0.4484
< 179/400 = 0.4475
≤ 89/200 = 0.4450
< 8299/20000 =
0.41495
≤ 56/125 = 0.448

Upper

Lower
Lower

≥ 2/7 > 0.285714
≥ 85/294 > 0.289115

n + 1 < 0.4484 k2 + 2k ∀ k ≥ 1
Continuous measure only

0.445 + 1/e for k ≥
W N0 + 1 (19.4 GB)
> 20000/8299 >
Continuous measure only
2.409928
(unscreened)
≥ 125/56 > 2.232142 n♭2 (k) ≤ 0.448 k2 + 2520k ∀ k ≥ 1

+958k ∀k ≥ 1; +6.2k for n ≥ 108
n + 1 < 0.4482 k2 + 1.7k ∀ k ≥ 1

≤ 7/2 = 3.5
Parametric multi-segment family
≤ 294/85 < 3.458824 n♭2 (42t+8) ≥ 510t(t−1)−1 even t ≥ 4

bases with ﬁxed element count, whereas Volume 238 (pp. 161–168) [12] proved the 0.4802
upper bound on second-order extremal range. Subsequent harmonic-analytic reﬁnements
by Güntürk and Nathanson [8] (0.4789, together with an eﬀective Moser-type inequality
24 2
n + 1 ≤ 49
k + k on p. 241), Horváth [10] (0.4778), Yu [26] (0.46972), Habsieger [9]
(0.46906), and Yu [27] (0.4585) established the peer-reviewed journal benchmark prior
to 2026. Recent preprints by Nathanson [20] and Weltge and Zyhalko [25] investigate
structural inverse problems and the enumeration of ﬁnite additive 2-bases, respectively.
• Alzahrani’s 2016 M.S. thesis: Theorem 1.1 of Alzahrani [1] prints 0.45504. The Maple
computation on printed p. 21 (PDF p. 24) returns 0.4550452314. Table 1 reports this
numerical output and its approximate reciprocal. Neither decimal is used here as a directed
bound.


4

JAMIE ATEN

• December 2026 external certiﬁcates and proof banks: On December 9,
2026, Chengxi Li [15] released a 10-part, 19,438,796,800-byte (579-shard, M = 48)
archive claiming λ∗ ≤ 89/200 = 0.4450. In Li’s accompanying Lean reduction
(UpperBoundV2.lean), conditional on external acceptance of the 579-shard bank, the
ﬁnite theorem proves n ≤ (0.445 + 1/e)k 2 for each positive integer e ≥ 1 only above the
tower threshold W = 399600e, N0 = 96W max(96000, (48e)2 ), and k ≥ K = W N0 + 1
(so even at e = 1, 0.445 + 1 = 1.445 exceeds 1/2, and reaching 0.446 requires
e = 1000, W = 399,600,000, and k > 96399600000 ). Independently on December 9
and 10, 2026, Lluis Eriksson posted two unscreened working papers: [6] claiming
10
k 2 > 2500
1121 (n + 1) (0.4484) for n ≥ 7.89 × 10 , and [7] certifying infeasibility of the
∗
continuous probability-measure equation µ ∗ µ = 179
200 U + ν (λ < 179/400 = 0.4475) via a
209-leaf external Python integer checker. On December 16, 2026, M. Moenius [16] released
an external Python/C++ continuous autoconvolution certiﬁcate repository claiming
β < 0.8299 (λ∗ < 8299/20000 = 0.41495, γ ∗ > 20000/8299 > 2.409928) via an external
numerical/rational checker, without an explicit ﬁnite-n bound or a theorem-prover kernel
proof.
• Zaretsky’s December 14, 2026 Lean 4 proof and December 17 referee
extensions: On December 14, 2026, Micael Zaretsky [28] published a self-contained Lean
4.24.0 Core proof (MIT License) introducing a 64-leaf Period-6, Horizon-36, rational
Padé Laplace-tilted (ρn = (4n − 1)/(4n + 1), λ = 1/2) dual-cone certiﬁcate proving
∃ N0 , ∀ n ≥ N0 , 100000 n ≤ 43234 k 2 with internal witness N0 = 3 × 1012 . On December 17,
2026, an independent referee adjudication [23] ported Zaretsky’s proof to Lean 4.37.0 and
observed that retaining the unabsorbed linear error term in Zaretsky’s 64 leaves already
yields 106 n ≤ 432333 k 2 + 6200000 k for n ≥ 108 (ZExtended.lean), 100000 n ≤ 43234 k 2
for n ≥ 339,166,099,553 (ZThreshold.lean), and n♭2 (k) ≤ 0.432333 k 2 + 958 k for all
k ≥ 1 (RefereeBridge.lean), together with an external Python midpoint-convexity check
(verify_eriksson.py, Appendix A of [23]) yielding n + 1 < 0.4484 k 2 + 2 k and suggesting
+242 k as a candidate for formalization.
The Lean-certiﬁed asymptotic upper bound decreases from 0.432333 to 0.422777, a
certiﬁed-to-certiﬁed change of −0.009556. Relative to the unrounded predecessor estimate
0.432332159219, the change is approximately −0.009555159. Section 4 compares the resulting
ﬁnite bounds with the tabulated closed-form formulas. We lower the large-n analytic cutoﬀ
tenfold from 108 to N0 = 107 with leaf-paired linear term dlarge = 489/50 = 9.78 < 10,
formalize a sharpened 20-frequency midpoint-convexity bridge n + 1 < 0.4482 k 2 + 1.7 k directly
in the Lean kernel to cut the unconditional all-k linear coeﬃcient to dunif = 122 ≤ 242 < 958,
and prove pure-quadratic dominance 100000 n ≤ 43233 k 2 already for all n ≥ 107 .
1.3. Statement of Main Theorems.
Theorem 1 (Unconditional Explicit, Eﬀective-Threshold, and Asymptotic Bounds).
422777
Set cnew := 1000000
= 0.422777, dlarge := 489
50 = 9.78, dunif := 122, N0 := 10,000,000,
dlarge
dunif
61000000
bunif := 2cnew = 422777 , and blarge := 2cnew = 4890000
422777 . Every statement below is
machine-veriﬁed in Erdos791/MainTheorem.lean over standard Lean 4.37.0 axioms
[propext, Classical.choice, Quot.sound]:
(1) Large-n quadratic upper bound ( Erdos791.basis_upper_large_n,
Erdos791.basis_upper_large_n_real, Erdos791.n2Flat_upper_large_n,
Erdos791.n2Flat_upper_large_n_real): For every integer n ≥ 10,000,000 and
every additive 2-basis A ⊆ {0, . . . , n} supported on [0, n] of cardinality k = |A|,
1000000 n ≤ 422777 k 2 + 9780000 k (equivalently n ≤ 0.422777 k 2 + 9.78 k); and whenever
n♭2 (k) ≥ 10,000,000, 1000000 n♭2 (k) ≤ 422777 k 2 + 9780000 k.
(2) Intermediate all-k Fourier bridge ( Erdos791.basis_upper_intermediate,
Erdos791.basis_upper_intermediate_real, Erdos791.n2Flat_upper_intermediate,
Erdos791.n2Flat_upper_intermediate_real): For every n ≥ 0, every additive 2-basis


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

5

A supported on [0, n], and every integer k ≥ 1, 5000 (n + 1) < 2241 |A|2 + 8500 |A| and
5000 (n♭2 (k) + 1) < 2241 k 2 + 8500 k (equivalently n♭2 (k) + 1 < 0.4482 k 2 + 1.7 k).
(3) Unconditional uniform all-k bound ( Erdos791.basis_upper_uniform,
Erdos791.basis_card_upper_all_k, Erdos791.n2Flat_upper_all_k,
Erdos791.n2Flat_upper_real): For every n ≥ 0 and every additive 2-basis A supported
on [0, n], 1000000 n ≤ 422777 |A|2 + 122000000 |A|; hence for every integer k ≥ 1,
1000000 n♭2 (k) ≤ 422777 k 2 + 122000000 k (equivalently n♭2 (k) ≤ 0.422777 k 2 + 122 k).
(4) Exact completed-square integer quadratic inverses and strict shifted-root
lower bounds on g(n) ( Erdos791.g_lower_quadratic_all_n, Erdos791.g_lower_
completed_square_all_n, Erdos791.g_lower_ceil_exact_all_n, Erdos791.g_
lower_strict_root_all_n, Erdos791.g_lower_decimal_all_n, Erdos791.g_
lower_quadratic_large_n, Erdos791.g_lower_completed_square_large_n,
Erdos791.g_lower_ceil_exact_large_n, Erdos791.g_lower_strict_root_large_n,
Erdos791.g_lower_decimal_large_n): For every integer n ≥ 0,

s


2
r
61000000
n
1000000
61000000
,
+ b2unif − bunif = 
g(n) ≥
−
(3)

 422777 n +
cnew
422777
422777


r

r

√
1000000
61000000
n−
> 1.53795746 n − 144.284103;
cnew
422777
422777
and for every integer n ≥ 10,000,000,
s

r


2
n
1000000
4890000
4890000 
g(n) ≥
+ b2large − blarge = 
n+
−
,
(5)

cnew
422777
422777 
 422777


(4)

g(n) >

r
(6)

g(n) >

n

n
cnew

− bunif =

r
− blarge =

√
1000000
4890000
n−
> 1.53795746 n − 11.566382.
422777
422777

(5) Pure-quadratic 0.43233 dominance above 10,000,000 ( Erdos791.basis_pure_
043233_above_threshold, Erdos791.n2Flat_pure_043233_above_threshold,
Erdos791.g_pure_043233_above_threshold): For every integer n ≥ 10,000,000
and every additive 2-basis A supported on [0, n], 100000 n ≤ 43233 |A|2 and
100000 n ≤ 43233 g(n)2 (with zero linear error term, strictly sharpening 0.43234 and
0.432333 while reducing the pure-quadratic threshold from 3 × 1012 to 107 ).
(6) Eﬀective (ε, K0 (ε), N0 (ε)) thresholds ( Erdos791.n2Flat_explicit_threshold,
Erdos791.n2Flat_div_explicit_threshold, Erdos791.g_sq_div_explicit_
threshold, Erdos791.g_explicit_threshold): Deﬁne K0 (ε) := ⌈122/ε⌉ for ε > 0 and

2 
N0 (ε) := K0 (c2new ε) + 1 /2 for 0 < ε < 1/cnew . Then n♭2 (k)/k 2 ≤ cnew + ε for all
p
k ≥ K0 (ε), and g(n) ≥ (1/cnew − ε) n for all n ≥ N0 (ε).
(7) Asymptotic extremal bounds ( Erdos791.limsup_n2Flat_div_k_sq_le,
Erdos791.lambdaStar_le, Erdos791.liminf_g_sq_div_n_ge, Erdos791.gammaStar_
ge, Erdos791.gammaStar_gt_decimal):
(7)
422777
g(n)2
1000000
n♭ (k)
λ∗ = lim sup 2 2 ≤
= 0.422777,
γ ∗ = lim inf
≥
> 2.36531315.
n→∞
k
1000000
n
422777
k→∞
Note carefully the relationship between the exact completed-square integer inverse (3), (5)
and the strict shifted-root corollary (4), (6): completing the square in n ≤ cnew g(n)2 + dg(n)
gives n/cnew + b2 ≤ (g(n) + b)2 where bp
= d/(2cnew ) > 0. Retaining +b2 under the radical
yields the exact integer ceiling g(n) ≥ ⌈ n/cnew + b2 − b⌉, which should always be used for
2
ﬁnite-size numerical evaluations,
p whereas dropping the strictly positive term b > 0 yields the
strict root inequality g(n) > n/cnew − b even if the quadratic inequality were tight.


6

JAMIE ATEN

2. Specification, Extremal Duality, and Repaired Continuous Autoconvolution
Dictionary
2.1. Formal Speciﬁcation, Truncation Monotonicity, and Extremal Duality. In
Erdos791/Basic.lean (SHA-256 digest b0f0bdc2...39be589, Table 7), the core predicate
and extremal quantities are deﬁned directly over Mathlib types without auxiliary wrappers:
• isAdd2Basis (A : Finset Nat) (n : Nat) : Prop requires A ⊆ Finset. range(n + 1)
and ∀x ≤ n, ∃a ∈ A, ∃b ∈ A, a + b = x. Because Finset Nat stores duplicate-free
nonnegative integers and range (n + 1) is {0, 1, . . . , n}, both endpoints 0 and n are
covered and 0 is counted in A.card.
• g (n : Nat) : Nat selects the minimum witness cardinality via Nat.find applied
to the non-emptiness certiﬁcate A = {0, 1, . . . , n} (0 + x = x), yielding g_spec and
g_le_of_isAdd2Basis.
• n2Flat (k : Nat) : Nat is sSup{n ∈ N : ∃A, isAdd2Basis A n ∧ |A| ≤ k}. Elementary
pair counting 2(n + 1) ≤ |A|(|A| + 1) (two_mul_succ_le_card_mul_succ) proves
BddAbove, while {0} proves non-emptiness for k ≥ 1, so Nat.sSup_mem yields attainment
(n2Flat_spec).
• lambdaStar : Real and gammaStar : Real are deﬁned as limsup (fun k : Nat =>
(n2Flat k : Real) / (k : Real) ^ 2) atTop and liminf (fun n : Nat => (g n
: Real) ^ 2 / (n : Real)) atTop, casting to R prior to division so that the single
k = 0 or n = 0 term has zero eﬀect on the atTop ﬁlter.
Lemma 2 (Extremal Galois Equivalence and Reciprocal Duality). For every k ≥ 1 and
n ≥ 0, g(n) ≤ k ⇐⇒ n ≤ n♭2 (k) ( Erdos791.g_le_iff_le_n2Flat). Moreover, in Lean’s
conditionally complete real lattice R, the sequences n♭2 (k)/k 2 and g(n)2 /n are bounded and
opposite-side cobounded along Filter.atTop, satisfying 1/4 ≤ λ∗ ≤ 1/2, 2 ≤ γ ∗ ≤ 4, and
1
(8)
γ ∗ · λ∗ = 1,
γ∗ = ∗ ,
λ
veriﬁed in Erdos791/Basic.lean as Erdos791.gammaStar_mul_lambdaStar_eq_one and
Erdos791.gammaStar_eq_inv_lambdaStar without assuming existence of limk→∞ n♭2 (k)/k 2 or
limn→∞ g(n)2 /n.
Proof sketch of Lemma 2. If g(n) ≤ k, a minimal basis A for n satisﬁes |A| = g(n) ≤ k,
so n ≤ n♭2 (k). Conversely, if k ≥ 1 and n ≤ n♭2 (k), let B attain n♭2 (k) with |B| ≤ k; then
B ∩ {0, . . . , n} is an additive 2-basis supported on [0, n] of cardinality at most |B| ≤ k, giving
g(n) ≤ k without requiring n♭2 (g(n)) = n on ﬂat stretches of g. The classical two-segment basis
At = {0, . . . , t} ∪ {2t, 3t, . . . , t2 } of size 2t covering [0, t2 + t] (twoSegBasis) together with pair
counting restricts n♭2 (k)/k 2 eventually to [0, 1] and g(n)2 /n eventually to [1, 5], discharging all
conditional-completeness boundedness and coboundedness side conditions in Mathlib. Along
any subsequence kj → ∞ approaching λ∗ , nj := n♭2 (kj ) → ∞ satisﬁes g(nj ) ≤ kj , whence
γ ∗ ≤ lim inf(kj2 /nj ) = 1/λ∗ ; along any subsequence mj → ∞ approaching γ ∗ , pair counting
forces g(mj ) → ∞ and n♭2 (g(mj )) ≥ mj , whence λ∗ ≥ lim sup(mj /g(mj )2 ) = 1/γ ∗ .
2.2. Repaired Continuous Autoconvolution Dictionary and Endpoint Patch.
Although our formal Lean proof operates directly on ﬁnite sets A ⊆ {0, . . . , n} without
invoking weak-∗ compactness, placing Erdős Problem #791 accurately within continuous
harmonic analysis requires a rigorous dictionary between discrete additive 2-bases and
continuous nonnegative autoconvolutions, incorporating the endpoint molliﬁcation repair
noted in Section 4.1 of [23].
Proposition 3 (Unit-Interval Continuous Autoconvolution Dictionary with Endpoint Arcsine
Patch). Let U denote Lebesgue measure on [0, 1], and deﬁne the unit-interval nonnegative
autoconvolution constant
n
o
C := inf ∥f ∥2L1 ([0,1]) : f ∈ L1 ([0, 1]), f ≥ 0, (f ∗ f )(t) ≥ 1 for a.e. t ∈ [0, 1] .
(9)


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

Then every weak-∗ limit µ of normalized empirical basis measures µkj = k1j

7

P

a∈Akj δa/n♭2 (kj )

along a subsequence kj → ∞ of exact-cardinality padded extremizers |Akj | = kj achieving
n♭2 (kj )/kj2 → λ∗ satisﬁes µ ∗ µ ≥ 2λ∗ U on [0, 1], and consequently
C≤

(10)

1
,
2λ∗

λ∗ ≤

1
,
2C

γ ∗ ≥ 2C.

Proof of Proposition 3. For k ≥ 4, n♭2 (k) ≥ ⌊k/2⌋2 + ⌊k/2⌋ ≥ k, so any maximizing basis of
size ≤ k can be padded within {0, . . . , n♭2 (k)} to exact cardinality k. Choose kj → ∞ with
nj /kj2 → λ∗ (nj = n♭2 (kj )). For every nonnegative continuous test function φ ∈ C([0, 2]), each
integer s ∈ {0, . . . , nj } has at least two ordered representations (a, b) ∈ A2kj except possibly
when s = 2a is a singleton diagonal representation, of which there are at most kj . Hence
Pnj
∞
φ(s/nj ) − ∥φ∥
(µkj ∗ µkj )(φ) ≥ k22 s=0
kj . By weak-∗ compactness of probability measures on
j

[0, 1], passing to a convergent subsequence µkj ⇀ µ yields µ ∗ µ ≥ 2λ∗ U on [0, 1].
√
√
To pass from the possibly singular measure ν := µ/ 2λ∗ (of total mass 1/ 2λ∗ and
ν ∗ ν ≥ U on [0, 1]) to an L1 ([0, 1]) density without losing coverage near t = 0, let ηε ≥ 0 be a
smooth probability density supported on [0, ε] (0 < ε < 1/2) and deﬁne hε := (ν ∗ ηε )1[0,1] .
Because both ν and ηε are supported in [0, ∞), truncating ν ∗ ηε above 1 does not alter its
self-convolution at any t ≤ 1; therefore (hε ∗ hε )(t)
√ = (ν ∗ ν ∗ ηε ∗ ηε )(t) ≥ (U ∗ ηε ∗ ηε )(t) = 1
for all t ∈ [2ε, 1], while ∥hε ∥L1 ([0,1]) ≤ ∥ν∥ = 1/ 2λ∗ . Ordinary smoothing alone can fail on
(0, 2ε); to repair the left endpoint, add the arcsine kernel patch
(11)

bε (x) :=

1(0,2ε] (x)
√
.
πx

Rt
For every t ∈ (0, 2ε], Euler’s beta integral 0 x−1/2 (t − x)−1/2 dx = B(1/2, 1/2) = π gives
p
(bε ∗ bε )(t) = 1 identically, while ∥bε ∥L1 ([0,1]) = 2 2ε/π → 0 as ε ↓ 0. Since hε , bε ≥ 0,
the cross term 2(hε ∗ bε ) is nonnegative everywhere, so fε := hε + bε ∈ L1 ([0, 1]) satisﬁes
p
√
2
(fε ∗ fε )(t) ≥ 1 for all t ∈ (0, 1] and ∥fε ∥21 ≤ 1/ 2λ∗ + 2 2ε/π → 1/(2λ∗ ). Taking ε ↓ 0
proves C ≤ 1/(2λ∗ ), and Lemma 2 gives γ ∗ = 1/λ∗ ≥ 2C.
Observe√that Proposition 3 is strictly one-directional: the feasible continuous example
f (x) = 1/ πx on (0, 1] achieves (f ∗ f )(t) = 1 on (0, 1] with ∥f ∥21 = 4/π ≈ 1.2732395, showing
C ≤ 4/π (so no pure positive-deﬁnite
continuous autoconvolution argument can push 1/(2C)
√
below π/8 ≈ 0.3926991), yet 1/ πx does not by itself discretize into a ﬁnite additive 2-basis
achieving λ∗ ≥ π/8.
2.3. Aﬃne Support Scaling, Diﬀerence-Sum Non-Transfer, and Continuous
Certiﬁcates. We record four structural clariﬁcations connecting Proposition 3 to the
continuous convolution literature:
(1) Exact aﬃne support-and-target transformation on [a, a + L]: Suppose g ∈ L1 (R)
is nonnegative
and satisﬁes (g ∗ g)(u) ≥ 1 for a.e. u ∈ [a, a + L] (L > 0). The rescaling
√
f (x) := L g(Lx
R + a/2) gives f ∗ f dominating 1 almost everywhere on [0, 1]. Indeed,
(f ∗ f )(t) = L R g(Lx + a/2) g(L(t − x) + a/2) dx = (g ∗ g)(Lt + a) ≥ 1 for almost
every t ∈ [0, 1] and ∥f ∥21 = ∥g∥21 /L. Crucially, supp(f ) ⊆ [0, 1] holds if and only if
supp(g) ⊆ [a/2, a/2 + L]: for
√ the symmetric target [−1, 1] (a = −1, L = 2), the shift is
a/2 = −1/2, giving f (x) = 2 g(2x − 1/2) and requiring supp(g) ⊆ [−1/2, 3/2] (whereas
a symmetric support constraint supp(g) ⊆ [−1/2, 1/2] restricts g ∗ g to [−1, 1] without
excess tail). In the unit-interval normalization (9), proving C ≥ 125/112 ≈ 1.116071
(or C ≥ 500000/422777 ≈ 1.182657) is suﬃcient via (10) to imply λ∗ ≤ 0.448 (or
λ∗ ≤ 0.422777, i.e., 2λ∗ ≤ 0.845554), without asserting converse equivalence between (9)
and λ∗ .
(2) Full-line signed vs. nonnegative inﬁma and Barnard–Steinerberger (2020): For
real-valued g ∈ L1 (R) without support restriction, (|g| ∗ |g|)(u) ≥ |(g ∗ g)(u)| pointwise a.e.,


8

JAMIE ATEN

so the signed and nonnegative full-line L1 inﬁma for (g ∗ g)(u) ≥ 1 on [a, a + L] coincide;
moreover,
Young’s inequality ∥g∥21 ≥ ∥g ∗ g∥1 ≥ L rules out any L1 norm strictly below
√
2 on [−1, 1]. Theorems 1 and 2 of Barnard andRSteinerberger [2] treat integrated and
minimum autocorrelation (diﬀerence convolution R f (x)f (x + t) dx), and de Dios Pont
and Madrid [5] analyze existence of weighted autocorrelation extremizers (Theorem 1)
together with autoconvolution constants (Theorem 5.1); diﬀerence-basis autocorrelation
constants do not transfer to the one-sided sumset problem (9).
(3) Fourier transform asymmetry and Sidon peak bounds: Diﬀerence sets govern
|b
µ(ξ)|2 ≥ 0, whereas sumsets govern the complex square µ
b(ξ)2 ∈ C; asymmetry of µ on
2
[0, 1] does not by itself force Re(b
µ(ξ) ) < 0 at a chosen frequency. Similarly, Sidon-type
L∞ autoconvolution inequalities control upper peaks supt (f ∗ f )(t) rather than uniform
lower coverage (f ∗ f )(t) ≥ 1 on [0, 1].
(4) December 2026 continuous measure certiﬁcates: Unlike diﬀerence-basis inequalities,
Eriksson’s December 10, 2026 working paper [7] directly tests infeasibility of the
179
U + ν (ν ≥ 0) on [0, 1]
continuous probability-measure decomposition µ ∗ µ = 200
∗
(Corollary 5.4, λ < 179/400 = 0.4475, backed by an external Python integer checker
across 208 splits and 209 leaves with minimum reported margin 5.662378621292 × 10−6 ),
and Moenius’s December 16, 2026 external Python/C++ repository [16] tests continuous
autoconvolution infeasibility at β = 0.8299 (λ∗ < 0.41495). Neither continuous
computation supplies an eﬀective ﬁnite-n bound or a theorem-prover kernel proof; our
discrete Lean 4.37.0 theorem λ∗ ≤ 0.422777 improves upon 0.4475 by −0.024723 while
certifying explicit ﬁnite-n and all-k bounds inside the Lean kernel.
3. Next-Generation Laplace-Fourier-SDP Certificate and Zero-Pivot-Safe
Integer Congruence SOS
3.1. Rational Padé Laplace Tilt, Stereographic Rotation, and Sum-Diﬀerence
Separation. Let A ⊆ {0, 1, . . . , n} be an additive 2-basis supported on [0, n] of
cardinality k = |A| with n ≥ N0 = 10,000,000. For each m ∈ {0, 1, . . . , 2n}, let
rm := #{(a, b) ∈ A2 : a + b = m} be the ordered representation count,Pand let
dm := #{a ∈ A : 2a = m} ∈ {0, 1} be the diagonal indicator (satisfying nm=0 dm ≤ k).
Because A is duplicate-free and covers {0, . . . , n}, every m ≤ n admits either an oﬀ-diagonal
pair a ̸= b (contributing rm ≥ 2) or a diagonal witness 2a = m (contributing rm ≥ 1 and
dm = 1). Consequently, the diagonal-corrected representation surplus
νm := rm + dm 1m≤n − 21m≤n ≥ 0

(12)

(0 ≤ m ≤ 2n)

is nonnegative at every integer m (count_flatMap_add_ge_two in
Erdos791/LaplaceSdpCore.lean) and is shared identically across all frequencies
and decay weights.
To work entirely over exact rationals Q and Gaussian rationals Q(i) (Qi) without irrational
square roots or transcendental axioms in the large-n veriﬁer, we pair a period-P = 6
rational stereographic unit rotation ζn ∈ S 1 (Q(i)) with a rational Padé (1, 1) Laplace decay
ρn ∈ (0, 1) ∩ Q corresponding to tilt λ = 5/4 = 1.25 (Mtilt = 8, ptilt = 5):
(13)
ρn :=

8n − 5
,
8n + 5

ζn :=

1 − τn2 + 2iτn
∈ S 1 (Q(i)),
1 + τn2

τn :=

αrat
,
2n

αrat :=

10471974
π
< .
10000000
3

By construction, |ζn |2 = Re(ζn )2 + Im(ζn )2 = 1 holds as an exact algebraic identity
over Q, while ζnn is not an exact sixth root of unity. Instead, we anchor ζnn and ρn+1
to
n
1 (Q(i))
the rational unit approximation to the sixth turn w6 := 236052993+408855776i
∈
S
472105985
(2360529932 + 4088557762 = 4721059852 and 2 Re(w6 ) − 1 = 1/472105985) and the rational
≈ e−5/4 via exact truncated factorial Taylor polynomials
exponential anchor ebase := 286504797
109
(polyC_int of degree 12 and polyS_int of degree 13 scaled by Dtay = 13!; polyE_int of
degree 14 scaled by Detay = 14!). The bivariate Padé one-step remainder polynomials vanish


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

9

identically at h = 0 and certify step errors εtay_step = 2 × 10−9 and εexp_step = 10−9 across
R1
all n ≥ N0 = 107 . Combined with the R = 72 Laplace integral table Ir ≈ 0 e(−λ+irαrat )x dx
quantized at scale DI = 108 (I0,ub /DI = 57079617/108 ≥ (1 − ebase )/λ), this yields certiﬁed
P
ﬁnite-N0 normalized geometric-sum approximations for n1 nm=0 (ρn ζnr )m with exact error
allowances εS0 = 2 × 10−7 at r = 0 and εSn = 10−6 for 1 ≤ r ≤ 72 (hence nεS0 and nεSn on
the unnormalized sums).
For P
each harmonic r ∈ {0, 1, . . . , R}P(R = 72), deﬁne the Laplace-tilted exponential sum
Lr := a∈A (ρn ζnr )a ∈ Q(i) (so L0 = a∈A ρan ∈ Q>0 ). A central algebraic discipline of the
proof is maintaining a strict separation between the Hermitian modulus square |Lr |2 = Lr Lr
and the complex convolution square L2r :
(14)

|Lr |2 =

X
a,b∈A

r(a−b)
ρa+b
,
n ζn

L2r = 2

n
X
m=0

(ρn ζnr )m +

2n
X

νm (ρn ζnr )m −

m=0

n
X

dm (ρn ζnr )m .

m=0
|a−b|

Because ρa+b
> 0 for every pair (a, b) ∈ A2 and |a − b| ≤ n places ζn
inside the rational
n
diﬀerence-arc chord 2 Re(z) − 1 ≥ 0 (with certiﬁed endpoint margin +2.577349 × 10−7 > 0
P
+
−
at αrat ), any real cosine polynomial K(θ) = w0 + 2 R
r=1 (wr − wr ) cos(rθ) ≥ 0 on
[0, αrat ] certiﬁed via Fejér–Riesz–Lukács arc sum-of-squares (checkTrigArcReal) yields
P
PR
2
2
2
2
−
+
0 ≤ a,b∈A ρa+b
n K(θ|a−b| ) = w0 L0 + 2
r=1 (wr − wr )|Lr | . Crucially, |Lr | = |Lr | connects
the diﬀerence-arc modulus |Lr |2 to the sumset vector L2r ∈ Q(i) only through phase-cone
linearizations (for +2wr+ |Lr |2 ) and 2 × 2 disk or 3 × 3 PSD Gram inequalities (for −2wr− |Lr |2 ).
3.2. Sideband Phase-Cone Unlocking and Degree-12 Discrete-Derivative SOS
Envelope. The 64-leaf baseline and unconstrained frequencies. Diagnosing the 64-leaf
baseline certiﬁcate (P = 6, R = 36, λ = 1/2, cones restricted exclusively to r ∈ {6, 12, 18, 24})
reveals that the unrounded estimate of 0.432332159219 came from leaving 32 of 36 harmonics
unconstrained in the Laplace–Fourier method. Whenever an active positive kernel weight
/ C, bounding 2wr+|L2r | by the triangle inequality incurs
wr+ > 0 sits on an unconed harmonic r ∈
P
m
a phase-destroying penalty 2wr+ 2|Ir (λ)|n + 2n
m=0 νm ρn . On Zaretsky’s bottleneck leaf 57,
unconed positive weights inﬂated the sum-arc baseline by +22.68%. Worse yet, increasing λ
above 1/2 without sideband cones degraded the 1-leaf bound (from 0.450195 at λ = 0.70 to
0.462689 at λ = 1.25) because strong exponential damping ampliﬁes |I5 (λ)| and shifts optimal
dual weight onto non-multiple sidebands r ≡ ±1 (mod 6).
The production tree allows phase-cone splits at any harmonic 1 ≤ r ≤ 72. At the root, an
axis-aligned split4 on harmonic 5 gives four subtrees with 702, 44, 1, 1 leaves, respectively.
The ﬁrst two begin with bisections and the other two quadrants are immediate leaves. A
rotated split split4Rot uses the four ray numerators (21, 20), (−20, 21), (−21, −20) and
(20, −21), each over 29. The identity 212 + 202 = 292 gives unit length, and successive rays
diﬀer by a quarter turn. Harmonic 5 is coned on every leaf. Some higher sidebands r ≡ ±1
(mod 6) retain unconed positive weights, charged through sw,i . The 27 harmonics with active
cones across the 748 leaves are
(15)

Hconed = {5, 12, 17, 18, 19, 20, 22, 23, 24, 25, 26, 28, 29,
30, 31, 32, 33, 34, 35, 36, 37, 40, 42, 43, 46, 47, 53}.

The production certiﬁcate uses the rational Laplace tilt λ = 5/4 = 1.25
(ρn = (8n − 5)/(8n + 5)), where e−5t/4 strongly suppresses excess sumset mass on
t = m/n ∈ (1, 2]. In our tested multi-tilt ablation experiments at 600–748 leaves, single-tilt
λ = 5/4 with selective 3 × 3 PSD Gram blocks outperformed our tested two-tilt (λ1 , λ2 )
conﬁgurations by more than 0.0031. Distinct decay rates can produce non-collinear phases
arg Lr (ρn,1 )2 ̸= arg Lr (ρn,2 )2 that dilute the phase-cone branching budget across twice as many
complex coordinates while introducing an ℓ1 -ampliﬁed polynomial product error.


10

JAMIE ATEN

P
r m
To dominate the sumset surplus 2n
m=0 νm (ρn ζn ) cleanly up to λ = 5/4 (where a degree-4
trigonometric approximation to e5t/4 on t ∈ [0, 2] would lose more than 4 × 10−3 ), we replace
low-degree L∞ polynomial ﬁtting by a degree-12 discrete-derivative Fejér–Riesz–Lukács
envelope:
Lemma 4 (Degree-12 Discrete-Derivative SOS Trigonometric Lower Envelope). Let
P
aE,j Re(z j )+bE,j Im(z j )
funcE(z) := De0E + 12
(DE = 105 ) be the degree-12 trigonometric
j=1
DE
polynomial stored in Erdos791/LaplaceSdpCore.lean. Combining its complex
Fejér–Riesz–Lukács discrete-derivative arc SOS certiﬁcate (Bup /Dwm = 295/106 on rational
chord 8 Re(z) + 14 Im(z) − 8 ≥ 0) with Kgrid = 32 outward-rounded integer interval-box anchors
at scale Dbox = 108 ( env_grid_thresh = 99,995,489 ≤ 108 − 4500) proves that for every
n ≥ 10,000,000 and every integer 0 ≤ m ≤ 2n,
(16)

m
ρm
n funcE(ζn ) ≤ 1

( Erdos791.LaplaceSdp.rho_mul_funcE_le_one, with Lean threshold slack 5 × 10−6 and exact
discrete-to-anchor slack > +6.700195 × 10−6 below 1).
On each leaf, with Mbase = Mbase,num /105 and δM = δM,num /106 (so Mﬁn := Mbase + δM =
(10Mbase,num + δM,num )/106 ), the sum-arc inequality (checkTrigArcGLaplace, veriﬁed on
rational chord 8 Re(z) + 14 Im(z) − 8 ≥ 0 covering θ ∈ [0, 2αrat ] with certiﬁed endpoint margin
P
r
r
> +0.12435436 > 0) certiﬁes w0,eﬀ +2sw − 72
r=1 (ueﬀ,r Re z +veﬀ,r Im z ) ≤ Mbase funcE(z)+δM
m
m
for z = ζn (0 ≤ m ≤ 2n). Multiplying by νm ρn ≥ 0 and applying Lemma 4 bounds
P
2
the weighted surplus by (Mbase + δM ) 2n
m=0 νm ≤ Mﬁn (k + k − 2n) (since
P2n
P
n
2
2
2
m=0 νm = k +
m=0 dm − 2(n + 1) ≤ k + k − 2n − 2 < k + k − 2n) without ever needing
P
2n
an upper bound on m=0 νm ρm
n separately.
3.3. Universal Zero-Pivot-Safe Exact Integer Congruence PSD Certiﬁcation. In
the unlifted second-order cone relaxation (plain leaves), negative diﬀerence-kernel terms
−2wr− |Lr |2 are bounded via u2r + vr2 ≤ (2wr− )2 , discarding positive-deﬁnite slack whenever
(ur , vr ) lies strictly inside the disk of radius 2wr− . Lifting to the 3 × 3 outer-moment
matrix on [L0 , Re Lr , Im Lr ]T couples Re Lr and Im Lr linearly against L0 . Because
θa = 2a arctan(αrat /(2n)) ≤ αrat a/n ∈ [0, αrat ] spans less than one-sixth of the unit circle, the
P
P
ra
ra
bound a∈A ρan 72
r=1 (pr Re ζn + qr Im ζn ) ≤ Wmax L0 follows from checkTrigArcGen on the
rational chord 24 Re(z) + 14 Im(z) − 24 ≥ 0 with endpoint margin > +0.12435765. Of the 171
PSD leaves, 168 have Wmax < 0. The positive values on leaves 63, 311 and 609 are 62, 64,681
and 75 millionths, respectively. Thus the observed maximum
is Wmax = 0.064681 on leaf 311.
P
Including the diagonal terms, w0,eﬀ = w0 + Wmax + 72
s
exceeds
w0 on 6 leaves and falls
r
r=1
below it on the other 165. In single-leaf continuous tests, 4 × 4 blocks on [k, L0 , Re Lr , Im Lr ]T
yielded the same asymptotic value as 3 × 3 blocks to solver precision.
A critical pitfall in formalizing 3 × 3 PSD dual certiﬁcates is relying on leading Sylvester
minor determinants (∆1 ≥ 0, ∆2 ≥ 0, ∆3 ≥ 0). As noted in Section 5.2 of [23], leading
minors fail to characterize positive semideﬁniteness whenever a leading pivot vanishes (for
instance, diag(0, −1, −1) has all three leading minors equal to 0 yet is negative semideﬁnite).
In our 748-leaf production certiﬁcate, 171 bottleneck leaves activate 3 × 3 PSD lifting
across all 72 harmonics (171 × 72 = 12,312 harmonic 3 × 3 blocks), and 8,163 of those
12,312 blocks have zero leading entry 2sr = 0 (7,378 identically zero 3 × 3 blocks with
sr = pr = qr = wr− = ur = vr = 0, plus 785 nonzero blocks with sr = pr = qr = 0 whose active
constraint sits entirely in the trailing 2 × 2 submatrix; overall 7,378 rank-0, 109 rank-1, 676
rank-2, and 4,149 rank-3 blocks). Rather than branching over all 23 − 1 = 7 principal minors,
we certify every PSD block via full-diagonal-pivoted exact rational LDLT factorization cleared
to an exact integer sum-of-squares congruence identity:
Theorem 5 (Universal Zero-Pivot-Safe Exact Integer SOS Congruence and 3 × 3 Harmonic
Gram Bound). Let Q ∈ Zd×d be a symmetric integer matrix, DQ ∈ Z>0 a positive integer scale,
d
and {(dj , vj )}m
j=1 a ﬁnite list of integer weights dj ∈ Z≥0 and integer vectors vj ∈ Z . If the


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

11

exact integer matrix identity
(17)

DQ Q =

m
X

dj vj vjT

j=1

holds ( checkPsdCongruence D_Q Q factors = true), then xT Qx = D1Q

Pm

T 2
j=1 dj (vj x) ≥ 0

for every rational vector x ∈ Qd ( Erdos791.LaplaceSdp.psd_congruence_quadForm_nonneg).
Specializing d = 3 to the harmonic block


2sr
pr
qr
−2vr 
(18)
Qr =  pr 4wr− − 2ur
qr
−2vr
4wr− + 2ur
evaluated at x = [L0 , Re Lr , Im Lr ]T ∈ Q3 (Dcoeﬀ = 106 ) yields ( Erdos791.LaplaceSdp.psd3_
wm_bound_congruence):
 


2wr−
ur
sr
qr
vr
pr
2
2
2
(19) −
|Lr | ≤
L + L0
Re Lr +
Im Lr −
,
, Lr .
Dcoeﬀ
Dcoeﬀ 0
Dcoeﬀ
Dcoeﬀ
Dcoeﬀ Dcoeﬀ
Notice that (19) evaluates w · w = L2r = (Re Lr )2 − (Im Lr )2 + 2i(Re Lr )(Im Lr ) against
(ur , vr ) while charging w.normSq = |Lr |2 = (Re Lr )2 + (Im Lr )2 against −2wr− , preserving the
exact algebraic distinction between L2r and |Lr |2 and verifying all 12,312 blocks (including all
8,163 zero-leading-pivot blocks) by pure integer arithmetic without division.
3.4. Adaptive 748-Leaf Pythagorean Phase-Cone Tree and Numerical vs. Formal
Margins. At each harmonic r ∈ {1, . . . , 72}, a phase cone Cr = [(x1 , y1 , d1 ), (x2 , y2 , d2 )] on
L2r ∈ Q(i) is speciﬁed solely by integer Pythagorean triples x21 + y12 = d21 , x22 + y22 = d22
with d1 , d2 > 0 and strict convexity x1 y2 − y1 x2 > 0. Whenever L2r lies in Cr
(x1 Im(L2r ) − y1 Re(L2r ) ≥ 0 and y2 Re(L2r ) − x2 Im(L2r ) ≥ 0), any dual vector (ar , br ) ∈ Z2
satisfying the two linear integer inequalities 2wr+ d1 ≤ ar x1 + br y1 and 2wr+ d2 ≤ ar x2 + br y2
certiﬁes 2wr+ |Lr |2 = 2wr+ |L2r | ≤ ar Re(L2r ) + br Im(L2r ) without square roots. Starting
from the unconstrained root, our adaptive closed-cone cover tree (adjacent closed
cones share boundary rays) applies 81 axis-aligned four-quadrant splits (split4), 78
arctan(20/21) ≈ 43.60◦ -rotated four-quadrant splits (split4Rot), and 270 binary Pythagorean
ray bisections (bisect, drawn from a low-height primitive Pythagorean dictionary with
dmax = 733), yielding 1 + 3(81 + 78) + 270 = 748 leaves partitioned across 30 Lean modules
Erdos791/CertLeaves/Chunk00.lean through Chunk29.lean.
Theorem 6 (Period-6, Horizon-72 Laplace–Fourier–SDP Large-n Bound). The inductive
Pythagorean phase-cone cover tree Erdos791.LaplaceSdp.masterTree (748 leaves, 81 split4
nodes, 78 split4Rot nodes, 270 bisect nodes, maximum depth 20, maximum Pythagorean
hypotenuse dmax = 733) covers (Q(i))72 completely from the unconstrained root List.replicate
72 none ( Erdos791.LaplaceSdp.coneTree_covers, Erdos791.LaplaceSdp.masterTree_
shape) and satisﬁes every leaf certiﬁcate check ( Erdos791.LaplaceSdp.masterTree_
valid). Consequently ( Erdos791.LaplaceSdp.erdos791_laplace_sdp_list,
Erdos791.LaplaceSdp.basis_laplace_sdp_large_n, re-exported as Erdos791.basis_
laplace_sdp_large_n), for every integer n ≥ 10,000,000 and every A : Finset N satisfying
isAdd2Basis A n,
(20)

1000000 n ≤ 422777 |A|2 + 9780000 |A|.

Following Section 2.4 of [23], Table 2 separates numerical diagnostics from exact rational
margins. The K, Glap and W grid values, including the top-25 ﬁgures, are approximate minima
computed in binary64 arithmetic at 16,385 nodes per arc. The exact SOS slacks in the formal
column certify the inequalities throughout the arcs. In the n → ∞ continuous comparison
model with exact α6 = π/3 Laplace integrals, leaf 296 evaluates to 0.4227690345666491 (and
at the rational angle αrat = 10471974/107 to 0.4227690425910673), whereas after charging
all ﬁnite-N0 (N0 = 107 ) geometric-sum allowances (εS0 = 2 × 10−7 , εSn = 10−6 ), DI = 108
table rounding, and ℓ1 SOS remainders in checkRatioPairedInt, the exact formal rational


12

JAMIE ATEN

upper bound on leaf 296 is 43040550000000/101804618904827 ≈ 0.4227760043013064,
still strictly below cnew = 422777/1000000 = 0.422777 by the exact positive rational
margin 101366726044579/101804618904827000000. Similarly, 50-digit numerical eigenvalue
decomposition of boundary-rank 3 × 3 PSD blocks shows numerical rounding noise down
to −4.0784 × 10−56 at zero eigenvalues, whereas the exact integer congruence (17) certiﬁes
nonnegativity over Q with zero rounding error.
Table 2. Production certiﬁcate diagnostics (certificate_lab/production_
cert/nextgen_certificate.json, 748 leaves, 171 PSD leaves,
P = 6, R = 72, λ = 5/4, N0 = 107 ), separating 50-digit numerical checks and
approximate binary64 grid minima (verify_nextgen_cert_mpmath50.py)
from exact formal Lean rational margins (verify_nextgen_cert_exact.py
and Erdos791/LaplaceSdpTree.lean).
Diagnostic Quantity

Numerical Audit

Exact Formal Lean Rational Value /
Margin

Notes / Bottleneck Witness

Certiﬁed constant cnew

0.4227770000000000

422777/1000000

Worst leaf quadratic
ratio
Quadratic slack
cnew − Ai /Bi

0.4227690345666491 (π/3
cont. n → ∞)
7.9654333509 × 10−6 (vs.
π/3 cont.)

43040550000000
≈ 0.4227760043013064
101804618904827

Target asymptotic upper
bound
Leaf 296 (αrat cont.:
0.4227690426)
+0.9957 ppm formal slack at
N0 = 107

101366726044579
≈
101804618904827000000
−7

9.9569869359
( × 10
)
922378571156811
489
= 9.78 slack 1819227445922125000
9.779492983368725 (max
50
req.)
sup[0,2] e−λt funcE ≤
1 − UBanchor > +6.700195 × 10−6
0.9999834458
max D ≤ 1.865421 × 10−4 < 6236974219
= 6.236974219 × 10−7
1016
2.95 × 10−4
93277091
= 9.3277091 × 10−9
≈ 1.413013 × 10−5
1016
(binary64, 748 leaves)
3912231
= 1.5648924 × 10−9
≈ 1.438453 × 10−5
2.5×1015
(binary64, 748 leaves)
38427943
= 3.8427943 × 10−9
PSD linear W ≤ Wmax ≈ 2.790641 × 10−5
1016
(binary64, 171 leaves)
min slack
Harmonic 3 × 3 PSD
λmin ≥ −4.0784 × 10−56
DQ Q =
∑
T
(50d eig.)
blocks
j dj vj vj (exact Z equality, 0 slack loss)
Rational chord endpoint Strict interior arc inclusion K :> +2.5773 × 10−7 ; W :>
margins
+0.12435765; G :> +0.12435436
Large-n linear bound
dlarge
Envelope
m
ρm
n funcE(ζn ) ≤ 1
Envelope derivative
SOS slack
Diﬀerence-arc K ≥ 0
min slack
Sum-arc Glap min slack

Formal slack +5.070166 × 10−4
at Kmin = 4472
Lean threshold slack 5 × 10−6 ;
32 anchors
Certiﬁed Bup /Dwm = 295/106
Top-25 grid:
≈ 2.392601 × 10−5
Uses Mbase E + δM ; top-25:
≈ 4.277243 × 10−5
Top-25 PSD grid:
≈ 6.725795 × 10−5
12,312 blocks (8,163
zero-pivot, 7,378 zero)
Outward-rounded lower
margins for n ≥ 107

4. Finite Bounds and Comparisons with Tabulated Closed-Form Bounds
4.1. Leaf-Paired Finite-Error Retention and Pure-Quadratic 0.43233 Dominance
from 10,000,000. On each leaf i ∈ {0, . . . , 747}, assembling the diﬀerence-arc inequality,
the 2 × 2 SOCP or 3 × 3 congruence Gram bounds, the Pythagorean dual-cone
inequalities, the sum-arc envelope inequality, and the ﬁnite-N0 geometric-sum bounds at
common integer scale 1014 (assemble_laplace_ineq and scale_1e14_laplace_alg in
Erdos791/LaplaceSdpCore.lean) produces explicit integers A14,i , B14,i , C14,i ∈ Z such that
B14,i > 0 and
(21)

B14,i n ≤ A14,i k 2 + C14,i k

(n ≥ N0 = 10,000,000).

In the numerator notation of Section 3.2, mFin,i = 10Mbase,num,i + δM,num,i = 106 Mﬁn,i .
P
P
P72
+
+
Writing sw,i = r∈C
/ i wr,i , swI,i =
r∈C
/ i wr,i Iabs,r , su,i =
r=1 (|ueﬀ,r,i | + |veﬀ,r,i |), and
P72
bii = r=1 (ueﬀ,r,i Ire,r + veﬀ,r,i Iim,r ), the exact scaled coeﬃcients are A14,i = 108 mFin,i ,
C14,i = 108 (mFin,i + 2sw,i + su,i ), and B14,i = 2(108 mFin,i − w0,eﬀ,i I0,ub − 2swI,i + bii ) −
40w0,eﬀ,i − 400sw,i − 200su,i .
As highlighted in both Round 1 referee adjudications ([23], Section 5.2), bounding
maxi (A14,i /B14,i ) and maxi (C14,i /B14,i ) independently can artiﬁcially inﬂate the
linear coeﬃcient when a deep non-bottleneck leaf with very small quadratic ratio


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

13

A14,i /B14,i ≪ cnew carries larger dual weights. Instead, we keep each leaf’s linear
error paired with its own quadratic slack: for n ≥ N0 = 10,000,000, elementary
pair counting k(k + 1) ≥ 2(n + 1) ≥ 20,000,002 forces k ≥ Kmin := 4472 (since
4471 × 4472 = 19,994,312 < 20,000,002 ≤ 20,003,256 = 4472 × 4473). On every leaf i,
checkRatioPairedInt veriﬁes the three exact integer inequalities
(22)

B14,i > 0,

106 A14,i ≤ 422777 B14,i ,

(106 A14,i − 422777 B14,i ) · 4472 + 106 C14,i ≤ 9780000 B14,i .

Because 106 A14,i − 422777B14,i ≤ 0 and k ≥ 4472, monotonicity (paired_finite_int_
close) gives (106 A14,i − 422777B14,i )k + 106 C14,i ≤ 9780000B14,i , and multiplying (21)
by 106 and canceling B14,i > 0 yields 106 n ≤ 422777k 2 + 9780000k (dlarge = 9.78 < 10).
Furthermore, because k ≥ 4472 > 1024 and 9553 × 1024 = 9,782,272 ≥ 9,780,000, we have
9780000k ≤ 9553k 2 , whence 106 n ≤ (422777 + 9553)k 2 = 432330k 2 , i.e., 100000 n ≤ 43233 k 2
for every n ≥ 10,000,000 (Erdos791.basis_pure_043233_above_threshold).
4.2. Lean-Veriﬁed 20-Frequency Midpoint-Convexity Intermediate Fourier
Bridge. If one bridges the ﬁnite regime n√< N0 = 107 solely by elementary pair counting
n < 0.5k 2 + 0.5k, the gap (0.5 − 0.422777) 2N0 ≈ 345.4 requires a uniform linear penalty of
nearly 346k (speciﬁcally 1545909991543/4471000000 ≈ 345.764k at k = 4471). Following the
midpoint-convexity method introduced in Appendix A of [23] (which checked 17 frequencies
from Table 3 of [6] in an external Python script to obtain n + 1 < 0.4484k 2 + 2k), we
solved a column-generation second-order cone program over 728 rational-π frequencies
{πp/q : q ∈ {1, 2, 4, 6, 8, 10, 12, 20, 24, 40}, 0 < p/q ≤ 13} (identifying the 1-leaf unconed SOCP
feasibility boundary at cmid ≈ 0.44810), pruned the optimum to 20 frequencies quantized
in millionths (8 in P : p/q ∈ {17/10, 39/10, 71/12, 95/12, 10/1, 9/4, 487/40, 91/40}; 12 in D:
p/q ∈ {29/20, 61/20, 49/10, 167/24, 11/20, 9/1, 123/40, 83/12, 133/12, 361/40, 59/12, 517/40}),
and formalized the entire analytic and interval proof in Erdos791/IntermediateBridge.lean:
Theorem 7 (20-Frequency Midpoint-Convexity Intermediate Fourier Bridge and
Uniform Stitching). In Erdos791/IntermediateBridge.lean, let a0 = 100925/106 ,
num /q den , 8 positive
t = 2241/2500, αslope = 7396/10000, and let {(θj , aj , pj )}20
j=1 (θj = πpj
j
frequencies j ∈ P and 12 phase-directed negative frequencies j ∈ D with ∥pj ∥2 ≤ aj ,
P
P20
6
2
W1 = 20
j=1 aj = 1899075/10 , and W2 =
j=1 aj θj < 229) be the 20-frequency rational-π
dual certiﬁcate bridgeFreqs. Then:
(1) Self-contained π and chord bounds ( Erdos791.pi_S15_bounds, Erdos791.exp_
chord_vecNorm_le): Cauchy Mean-Value Theorem Taylor enclosures prove
3141592653589793 < 1015 π < 3141592653589794 and bound the unit-circle chord
interpolation error over mesh Dmesh = 2048 without external axioms.
(2) Kernel-veriﬁed functional inequalities ( Erdos791.F0_pos_on_Icc, Erdos791.Gt_
neg_and_G1_bound, Erdos791.Gs_lt_slope): Adaptive dyadic chord-pruned
interval evaluation at P
scale S = 1015 via P
norm-contracting 2D disk rotations
proves F0 (u) := a0 + j∈P aj cos(θj u) − j∈D aj cos(θj u) > 0 on [−1, 1] and

7396
(s − t) for all y ∈ [0, 2] and s ∈ [t, 1],
Gs (y) := a0 + Φ (sUj + (1 − s)eiθj y )j < − 10000
R 1 iθ x
P
P
j
where Uj = 0 e
dx and Φ(z) = j∈P aj |zj | − j∈D pj · (Re zj , Im zj ).
(3) Telescoping midpoint discrepancy ( Erdos791.midpoint_uniform_vecNorm_le):
P −1 iθj (r+1/2)/N
For every N ≥ 1, the discrete midpoint average Mj := N1 N
satisﬁes
r=0 e
θ2

∥Mj − Uj ∥2 ≤ 24Nj 2 .
(4) Unconditional intermediate bound and stitching combinators ( Erdos791.basis_
intermediate_bound, Erdos791.basis_intermediate_bound_lt, Erdos791.basis_
intermediate_bound_real, Erdos791.basis_intermediate_bound_eriksson,
Erdos791.n2Flat_intermediate_bound, Erdos791.n2Flat_intermediate_bound_lt,
Erdos791.n2Flat_intermediate_bound_real, Erdos791.basis_uniform_bridge_
of_large_n, Erdos791.n2Flat_uniform_bridge_of_large_n): Every additive


14

JAMIE ATEN

2-basis A supported on [0, n] satisﬁes 5000(n + 1) < 2241|A|2 + 8500|A| (hence also
10000(n + 1) < 4484|A|2 + 20000|A|); moreover, for any parameters 0 ≤ c ≤ 0.4482,
d ≥ dlarge ≥ 0, and Kjoin ∈ N satisfying (0.4482 − c)Kjoin + 1.7 ≤ d and
N0 ≤ c(Kjoin + 1)2 + d(Kjoin + 1), combining this intermediate bound below N0 with
n ≤ c|A|2 + dlarge |A| for n ≥ N0 yields the unconditional uniform bound n ≤ c|A|2 + d|A|
for all k ≥ 1.
Proof mechanism of Theorem 7. Set N = n + 1 and let X, X ′ be independent
uniform random variables on the quarter-shifted points {(a + 1/4)/N : a ∈ A}, with
empirical Fourier momentsPmj = E[eiθj X ].PStrict positivity F0 > 0 on [−1, 1] gives
0 < E[F0 (X − X ′ )] = a0 + j∈P aj |mj |2 − j∈D aj |mj |2 ≤ a0 + Φ((m2j )j ) because |mj |2 = |m2j |
and pj · (Re m2j , Im m2j ) ≤ aj |m2j |. The shifted sum (a + b + 1/2)/N is the midpoint of cell a + b
in [0, 1] precisely when a + b < N . For N ≤ a + b ≤ 2n = 2N − 2 it lies in (1, 2], with strict
upper bound 2 − 1/N .
Adjoining one extra copy of each diagonal pair to A × A gives at least two copies of every
target midpoint. Let Zj be the mean of the phases eiθj (a+b+1/2)/N over this augmented multiset
1
and Dj the mean over the added copies. Then m2j = k+1
k Zj − k Dj with |Dj | ≤ 1. Reserving
two copies per target gives the vector M weight s = 2N/(k(k + 1)) in Z. The remaining weight
1 − s comes from excess sums in [0, 2], which may include further copies of target midpoints.
For u = θj /(2N ) > 0, integrating the phase on each cell about its midpoint and
summing gives Uj = (sin u/u)Mj . Since |Mj | ≤ 1 and |u − sin u| ≤ u3 /6, we obtain
∥Mj − Uj ∥2 ≤ u2 /6 = θj2 /(24N 2 ) for every N ≥ 1, without dividing by sin u. If
5000N ≥ 2241k 2 + 8500k, elementary pair counting 2N ≤ k(k + 1) already gives a contradiction
for 1 ≤ k ≤ 23. For k ≥ 24, we have N ≥ 298 and (k + 1)(s − t) ≥ 17
5 − t; subadditivity and
Lipschitz convexity of Φ (which avoids diﬀerentiating |zj | at 0) yield


1899075 − 100925
7396 17 2241
−
+
0 < k E[F0 (X − X )] ≤ −
10000 5
2500
106
229
+
12 · 298 · 24
< −0.050844 < 0,
′

(23)

a contradiction.
4.3. Uniform Assembly for All Cardinalities and Classical Moser-Type Baseline.
Instantiating Erdos791.basis_uniform_bridge_of_large_n in Erdos791/MainTheorem.lean
at N0 = 10,000,000, Kjoin = 4722, cnew = 422777/1000000, and dunif = 122 closes all sizes
k ≥ 1 in three exhaustive cases:
(1) n ≥ 10,000,000: Theorem 6 gives n ≤ 0.422777k 2 + 9.78k ≤ 0.422777k 2 + 122k.
(2) n < 10,000,000 and k ≤ 4722: Theorem 7 gives n < 0.4482k 2 + 1.7k, and
(0.4482 − 0.422777)k + 1.7 ≤ 0.025423 × 4722 + 1.7 = 121.747406 ≤ 122, whence
n ≤ 0.422777k 2 + 122k.
(3) n < 10,000,000 and k ≥ 4723: monotonicity gives 0.422777k 2 + 122k ≥
0.422777 × 47232 + 122 × 4723 = 10,006,977.966433 > 10,000,000 > n.
Classical Moser-type ﬁnite comparator. Before comparing ﬁnite-regime bounds across
n ∈ [1, 1013 ], we record the classical published Moser-type ﬁnite inequality of Güntürk and
Nathanson ([8], p. 241; see Section 4.3 of [23]). For N = n + 1 ≥ 3, let H = #{a ∈ A : 2a ≥ N }
P
and Sj = a∈A e2πija/N (j ∈ {1, 2}). The total surplus R = k 2 + k − 2N satisﬁes R ≥ H 2 ,
√
|Sj2 + S2j | ≤ R, and |Sj | ≤ R + k; testing against sin θ + 21 cos(2θ) (which is ≥ 1/2 on [0, π)
√
√
2
and ≥ −3/2 on [π, 2π)) yields k ≤ 4H + 3 R + k ≤ 7 R + k, i.e., n + 1 ≤ 24
49 k + k. In our
2
earlier 590-leaf version (0.448k + 2520k), the un-paired +2520k linear term caused that earlier
bound to fall below ⌈inv((24/49)k 2 + k)⌉ at n = 1.5 × 109 (55,120 vs. 55,339). By contrast,
24 2
our uniﬁed Lean 4.37.0 bounds surpass 49
k + k permanently for all n ≥ 785 and require
9
59,554 elements at n = 1.5 × 10 .


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

15

4.4. Finite Comparisons from 1 to 10 Trillion and Permanent Integer Crossovers.
Table 3 reports exact integer lower bounds on g(n) across 21 representative milestones
spanning n ∈ [1, 1013 ] for the tabulated closed-form analytical and machine-veriﬁed formula
bounds (in the Gain column, parenthesized starred ﬁgures (+m*) for 103 ≤ n < 108 denote
the gain over the strongest prior published or Lean-veriﬁed closed-form bound—including
2
Güntürk–Nathanson’s published 24
49 k + k—while the unstarred ﬁgure denotes the gain over
all tabulated closed-form comparators including the unformalized December 17 Referee
Appendix A inequalities 0.4484k 2 + 2k and 0.432333k 2 + 242k). At small n, dedicated counting
arguments and exhaustive searches can give larger values. Kohonen and Corander ([14],
Table 4) report range 212 for 24 positive denominations. Including 0 gives n♭2 (25) = 212, so
g(298) ≥ 26 > 25. Their ranges 92 and 104 for 15 and 16 positive denominations, respectively,
give g(100) = 17 > 14. Elementary parity also gives g(5) = 4 > 3. For another ﬁnite
comparison, see the discrete excess-counting optimization in [8], pp. 238–240. Note also that NG
Lean takes the maximum of the four theorems proved inside our single Lean 4.37.0 repository:
Erdos791.g_sq_add_g_ge (elementary pair counting), Erdos791.g_lower_quadratic_
intermediate_all_n (intermediate bridge), Erdos791.g_lower_ceil_exact_all_n (uniform
+122k), and Erdos791.g_lower_ceil_exact_large_n (large-n n ≥ 107 ).
Table 3. Exact integer lower bounds on g(n) across n ∈ [1, 1013 ]
(finite_bridge/finite_dominance_table.json), comparing Elementary
Counting, Güntürk–Nathanson (24/49)k 2 + k, Earlier v1 Full Quadratic,
Eriksson Dec 9 (≥ 7.89 × 1010 ) / Referee App. A (0.4484k 2 + 2k), Zaretsky
Dec 14 (≥ 3 × 1012 ), Referee Dec 17 Best (+958k / App. A +242k / +6.2k
for n ≥ 108 ), and our Lean-veriﬁed Next-Gen bounds (Intermediate Bridge,
Uniform +122k, Large-n ≥ 107 +9.78k, and Best Next-Gen Lean).
n

Count.

G-N v1 Quad Erik./App.A Zaretsky Ref. Best

1
2
2
1
100
14
14
1
300
25
24
1
1,000
45
45
1
10,000
141
142
4
100,000
447
451
40
1,000,000
1,414
1,428
373
9,999,999
4,472
4,518
2,686
10,000,000
4,472
4,518
2,686
99,999,999
14,142
14,288
12,391
100,000,000
14,142
14,288
12,391
1,241,000,000
49,820
50,335
49,895
1,500,000,000
54,772
55,339
55,120
10,000,000,000 141,421 142,886 146,618
78,900,000,000 397,240 401,357 416,859
100,000,000,000 447,214 451,848 469,652
339,166,099,553 823,609 832,144 867,289
1,000,000,000,000 1,414,214 1,428,868 1,491,226
2,999,999,999,999 2,449,490 2,474,873 2,584,935
3,000,000,000,000 2,449,490 2,474,873 2,584,935
10,000,000,000,000 4,472,136 4,518,480 4,721,745

NG Mid NG Unif NG Lean

Gain

1
—
1
1
1
2
+0
13
—
1
14
1
14
+0
24
—
2
25
3
25
+0
46
—
5
46
8
46
+0 (+1*)
148
—
39
148
67
148
+0 (+6*)
471
—
277
471
364
471
+0 (+20*)
1,492
—
1,267
1,492
1,401
1,492
+0 (+64*)
4,721
—
4,538
4,722
4,722
4,722
+1 (+204*)
4,721
—
4,538
4,722
4,722
4,852 +131 (+334*)
14,932
—
14,932
14,936
15,236
15,369 +437 (+1,081*)
14,932
—
15,202
14,936
15,236
15,369
+167
52,606
—
53,570
52,618
54,035
54,168
+598
57,836
—
58,896
57,849
59,421
59,554
+658
149,335
— 152,080 149,369 153,652 153,785
+1,705
419,475
— 427,191 419,567 431,855 431,988
+4,797
472,245
— 480,933 472,349 486,201 486,334
+5,401
869,708
— 885,715 869,901 895,531 895,664
+9,949
1,493,370
— 1,520,859 1,493,701 1,537,814 1,537,946
+17,087
2,586,592
— 2,634,210 2,587,167 2,663,677 2,663,809
+29,599
2,586,592 2,634,195 2,634,210 2,587,167 2,663,677 2,663,809
+29,599
4,722,449 4,809,361 4,809,392 4,723,500 4,863,305 4,863,437
+54,045

Because integer rounding creates alternating ties and strict improvements near a real
crossover curve (as analyzed in Section 4.3 of [23], where v1’s shifted-root bound ﬁrst
exceeded pair counting at n = 1,241,040,666 and permanently from n = 1,241,889,668, while
v1’s full completed-square quadratic crossed at n = 1,173,822,185 and permanently from
n = 1,174,695,073), finite_bridge/verify_finite_dominance.py checks every k-block
boundary below 107 . For 107 ≤ n ≤ 1013 , put S(k) = (422777k 2 + 9780000k)/106 and let k be
the largest integer lower bound given by the active prior formulas. At n = 107 the prior value
is 4721 and the new bound is 4852. As n increases, the active prior bounds are nondecreasing
and additional formulas may become available. Thus k ≥ 4721.


16

JAMIE ATEN

For each prior rational cap B before ﬂooring, with strict inequalities already converted
to integer form, set DB (k) = B(k − 1) − S(k). At k = 4721 the minima of DB , ∆DB and
∆2 DB over the ten caps are 162885.521543, 79.658729 and 0.019112, respectively, where
∆f (k) = f (k + 1) − f (k). Each second diﬀerence is constant, so B(k − 1) − S(k) > 0 for
every k ≥ 4721. Choose an active B whose inverse attains k. By minimality of that inverse,
S(k) < B(k − 1) < n, forcing the new integer lower bound to be at least k + 1.
Table 4 restricts each comparison to its valid domain. In the last row the unrestricted
ﬁrst and permanent crossover values 63,571,845 and 64,498,058 both precede the n ≥ 108
hypothesis of the +6.2k bound. At 108 the uniform bound gives 15,236 against 15,202. The
same shifted comparison for these two caps, starting at k = 15,202, proves strict dominance
throughout that domain.
Table 4. Exact integer crossover milestones across n ∈ [1, 1013 ]
(finite_bridge/verify_finite_dominance.py), distinguishing ﬁrst strict
integer win from last tie/loss and permanent strict integer dominance.
Pairwise Integer Lower-Bound Comparison
Next-Gen Intermediate Bridge vs. Güntürk–Nathanson
(24/49)k2 + k
Next-Gen Intermediate Bridge vs. Elementary Pair
Counting
Next-Gen Lean Suite vs. All prior tabulated
closed-form bounds (published or Lean-veriﬁed)
Next-Gen Intermediate Bridge vs. Unformalized Referee
App. A (0.4484k2 + 2k)
Next-Gen Lean Suite vs. All prior tabulated
closed-form bounds (including unformalized App.
A)
Next-Gen Uniform (+122k) vs. Unformalized Referee App.
A (+242k)
Next-Gen Uniform (+122k) vs. Next-Gen Intermediate
Bridge
Next-Gen Uniform (+122k) vs. Referee Large-n
(n ≥ 108 , +6.2k) on n ≥ 108

First Strict Win n Last Tie or Loss n Permanent Strict Win
n≥
175

784

785

298

861

862

298

861

862

9

4,001,314

4,001,315

298

4,001,314

4,001,315

123

245

246

10,044,053

10,188,880

10,188,881

100,000,000

—

100,000,000

Across the entire domain n ∈ [1, 1013 ], our uniﬁed Lean 4.37.0 repository suﬀers zero
losses at any integer n against any tabulated closed-form comparator, achieves its ﬁrst
strict closed-form integer win at n = 298 (raising the closed-form lower bound on g(298)
from 24 to 25, whereas exhaustive small-k postage-stamp tables [14] give g(298) ≥ 26),
achieves permanent strict integer dominance over all tabulated prior published and
Lean-veriﬁed closed-form bounds for every n ≥ 862, and achieves permanent strict
integer dominance over all tabulated closed-form bounds (including unformalized
Referee Appendix A) for every n ≥ 4,001,315, reaching +131 stamps at n = 107 , +167 at
108 , +658 at 1.5 × 109 , +4,797 at 7.89 × 1010 , +9,949 at 339,166,099,553, +29,599 at 3 × 1012 ,
and +54,045 at 1013 .
5. Four-Segment Constructions, Optimality, and Finite CRT Analysis
5.1. Exact Same-Pair Four-Segment Covering, Concrete Placements, and
Small-Size Reproductions. Mrose’s construction [19] attains the asymptotic ratio 2/7.
Kohonen [13] attains 85/294 using three segment types with period t2 . For every integer t ≥ 2,
his basis has 42t + 7 elements and covers [0, 510t2 ]. Our four-segment construction has period
U = t(t − 1). For even t ≥ 4, it gives the same limiting ratio with at most 42t + 8 elements and
coverage through 510t(t − 1) − 1. We formalize the truncation argument and both placements
below in Erdos791/StructuralTiling.lean.
Theorem 8 (Exact Same-Pair Four-Segment Basis Truncation and Concrete Placements
(26, 195) and (42, 510)). For even t ≥ 4, set U := t(t − 1), V := {0, 1, . . . , t},


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

17

H0 := {it : 0 ≤ i < t}, S1 := {i(t + 1) : 0 ≤ i < t}, S−1 := {i(t − 1) : 0 ≤ i < t},
and for ﬁnite block-index sets I, J, K, L ⊆ N, deﬁne fourSegBasis t I J K L
:= (V + U · I) ∪ (H0 + U · J) ∪ (S1 + U · K) ∪ (S−1 + U · L). Suppose m ≥ 1 and (I, J, K, L)
satisﬁes the exact same-pair covering predicate SamePairTileCover m I J K L: for every
integer 0 ≤ x < m,


x ≥ 1 ∧ ∃ P ∈ {J +K, J +L, K +L}, {x−1, x} ⊆ P .
(24) x ∈ (I +J)∪(I +K)∪(I +L) or
Then ( Erdos791.fourSegBasis_covers in Erdos791/Basic.lean and
Erdos791.fourSegBasis_isAdd2Basis_trunc in Erdos791/StructuralTiling.lean)
fourSegBasis t I J K L covers [0, mU − 1], and truncating it to [0, mU − 1] produces an
additive 2-basis supported on [0, mU − 1] of cardinality at most (|I| + |J| + |K| + |L|)t + |I|. In
particular, pure kernel decide veriﬁcation certiﬁes two explicit placements for all even t ≥ 4:
(1) Four-active-segment placement (ℓ = 26, m = 195) achieving ratio
195/262 = 15/52 ≈ 0.288462: I = {0, 4, 58, 59, 60, 61, 62}, J = {0, 1, 2, 3},
K = {116, 120, 124, 128, 132}, L = {8, 13, 18, 23, 28, 33, 38, 43, 48, 53} (7 + 4 + 5 + 10 = 26),
yielding 195 t(t − 1) − 1 ≤ n♭2 (26t + 7) ( Erdos791.placement26_195_params,
Erdos791.placement26_195_samePairCover, Erdos791.placement26_195_
isAdd2Basis_trunc, Erdos791.placement26_195_le_n2Flat).
(2) Four-segment placement (ℓ = 42, m = 510) achieving ratio 510/422 = 85/294 ≈
0.289116: I = {0, 5, 112, 117, 122, 127, 132, 137}, J = {0, . . . , 4} ∪ {367, . . . , 372},
K = {10 + 6j : 0 ≤ j < 17}, L = {224, . . . , 229} (8 + 11 + 17 + 6 = 42),
yielding 510 t(t − 1) − 1 ≤ n♭2 (42t + 8) ( Erdos791.placement42_510_params,
Erdos791.placement42_510_samePairCover, Erdos791.placement42_510_
isAdd2Basis_trunc, Erdos791.placement42_510_le_n2Flat).
Two remarks clarify the scope of ﬁnite search and near-miss experiments:
• Block-index test failures versus actual missing target sums: In constraintprogramming searches above 85/294, candidate near-placements such as (ℓ = 24, m = 169)
and (ℓ = 42, m = 511) (archived verbatim in structural_lab/structural_specs.json
and veriﬁed by structural_lab/verify_structural_specs.py) fail the suﬃcient
block-index predicate (24) at a single block index (x = 96 and x = 458, respectively). As
rightly emphasized in Section 4.5 of [23], failing a suﬃcient block condition at one block
index x does not mean only one integer in [0, mU − 1] is missed: at t = 4, 6, 8, 10, the actual
counts of uncovered integers in [0, mU − 1] are (3, 17, 39, 69) for (24, 169) and (10, 28, 54, 88)
for (42, 511) (and for odd t ∈ {3, 5, 7, 9, 11}, even the valid (26, 195) placement misses
(108, 365, 770, 1323, 2024) integers because gcd(t + 1, t − 1) = 2 collapses parity in S1 + S−1 ).
These ﬁnite examples illustrate why naive relaxation fails, without claiming a universal
impossibility theorem beyond the four-segment parametric family of Section 5.4.
• Small-k values. For 1 ≤ k ≤ 19, the values of n♭2 (k) are
0, 2, 4, 8, 12, 16, 20, 26, 32, 40, 46, 54, 64, 72, 80, 92, 104, 116, 128. These ranges
agree with the postage-stamp tables [3, 4] and OEIS A001212 [21] at index k − 1. Table 4 of
Kohonen and Corander [14] gives range 212 for 24 positive denominations. Counting zero
gives 25 elements, so n♭2 (25) = 212. Inverting the listed ranges determines g(n) through
n = 128. The data ﬁle for OEIS A066063 [22] gives inverse values through n = 65. Witness
sumsets certify lower bounds for n♭2 (k). The small-k optimality searches and CP-SAT
experiments are external computations.
5.2. Formal Counterexample to the Relaxed Cross-Pair Union Quantiﬁer. In prose
descriptions of four-segment tiling (including Section 6.2 of our initial draft), it is tempting to
misstate the second clause of (24) by replacing ∃P ∈ {J + K, J + L, K + L}, {x − 1, x} ⊆ P
with the weaker union inclusion {x − 1, x} ⊆ (J + K) ∪ (J + L) ∪ (K + L). Proposition 9
establishes formally in Lean that this quantiﬁer swap makes the theorem false, because local
covering of xU + r splits oﬀsets 0 ≤ r < U into two complementary subsets r ∈ Aseg + Bseg
(shifted by block x) and U + r ∈ Aseg + Bseg (shifted by block x − 1) that match up only when
both x − 1 and x come from compatible segment pairs:


18

JAMIE ATEN

Proposition 9 (Formal Counterexample to the Relaxed Cross-Pair Union Quantiﬁer
at t = 4, m = 4). Adapted with attribution from the December 17, 2026 referee formal
veriﬁcation ( TileCheck.lean in [23]) and proved in Erdos791/StructuralTiling.lean
( Erdos791.mem_sumset, Erdos791.union_premise_holds_t4_m4, Erdos791.same_
pair_premise_fails_t4_m4, Erdos791.union_conclusion_fails_misses_40_43,
Erdos791.union_counterexample_misses_40_and_43): set t = 4, m = 4 (U = 12, mU = 48),
and I = J = {0}, K = {1}, L = {2}. Then:
(1) Every 0 ≤ x < 4 satisﬁes the relaxed cross-pair union condition x ∈ (I +J)∪(I +K)∪(I +L)
or {x − 1, x} ⊆ (J + K) ∪ (J + L) ∪ (K + L) (at x = 3, 2 ∈ J + L = {2} and
3 ∈ K + L = {3}), while violating SamePairTileCover 4 I J K L.
(2) The resulting set fourSegBasis 4 {0} {0} {1} {2}
= {0, 1, 2, 3, 4, 8, 12, 17, 22, 24, 27, 30, 33} fails to cover [0, 47]: its self-sumset
misses precisely {40, 43} in {0, 1, . . . , 47}.
5.3. Formal Mixed-Pair Covering Theorem and Strict Separation Witness. While
arbitrary two-way cross-pair unions fail by Proposition 9, a genuine three-way cross-pair
conjunction does guarantee complete local block coverage for every even t ≥ 4:
Theorem 10 (Mixed-Pair Four-Segment Covering Theorem and Strict Separation
Witness). Following and attributing the local parity-division proof of the December
17, 2026 referee formalization ( MixedTile.lean in [23]), proved and lifted globally in
Erdos791/StructuralTiling.lean:
(1) Local three-way mixed covering ( Erdos791.mixed_tile_local): For every even
t ≥ 4 and every oﬀset 0 ≤ r < U = t(t − 1), either r ∈ H0 + S1 , or r ∈ H0 + S−1 , or
U + r ∈ S1 + S−1 .
(2) Global extended four-segment covering ( Erdos791.fourSegBasis_covers_
extended, Erdos791.fourSegBasis_extended_isAdd2Basis_trunc): If m ≥ 1
and every block 0 ≤ x < m satisﬁes (24) or the three-way mixed conjunction
x ≥ 1 ∧ x − 1 ∈ K + L ∧ x ∈ J + K ∧ x ∈ J + L ( ExtendedTileCover m I J K L),
then fourSegBasis t I J K L covers [0, mU − 1] for every even t ≥ 4, and its truncation
to [0, mU − 1] is an additive 2-basis supported on [0, mU − 1] of cardinality at most
(|I| + |J| + |K| + |L|)t + |I|.
(3) Strict separation witness ( Erdos791.mixed_tile_strict_separation_witness): At
m = 4, I = {0}, J = {0, 2}, K = {1}, L = {1} violates SamePairTileCover 4 I J K L
(at x = 3, J + K = J + L = {1, 3} and K + L = {2}) yet satisﬁes ExtendedTileCover 4
I J K L, hence covers [0, 4t(t − 1) − 1] for all even t ≥ 4.
Proof of Erdos791.mixed_tile_local. Write r = ut + v with 0 ≤ u ≤ t − 2 and 0 ≤ v < t.
If v ≤ u, then (u − v)t + v(t + 1) = r ∈ H0 + S1 . If v > u and u + v + 1 ≥ t, then
i = u + v + 1 − t ∈ [0, t − 1] and j = t − v ∈ [1, t − 1] give it + j(t − 1) = r ∈ H0 + S−1 . In the
remaining triangle u < v and u + v ≤ t − 2, choose a = (u + v)/2, b = t + a − v when u + v is
even, and a = (t − 1 + u + v)/2, b = a − v when u + v is odd (using evenness of t so t − 1 + u + v is
even); in both parities 0 ≤ a, b < t and a(t + 1) + b(t − 1) = t(t − 1) + ut + v = U + r ∈ S1 + S−1 .
5.4. Optimality Within the Four-Segment Family. Kohonen’s three-segment
construction [13] has period t2 , size 42t + 7 and range at least 510t2 . The family below uses
four segment types with period t(t − 1). Its member (s, v) = (5, 17) gives the second placement
of Theorem 8, with at most 42t + 8 elements and range at least 510t(t − 1) − 1 for even t ≥ 4.
Theorem 11 (Continuous optimum (5, 33/2) at 24/83 and discrete optimum (5, 17) at 85/294
with gap 1/24402). Deﬁne ℓ(s, v) := 4s + v + 5 and m(s, v) := 4v(s + 1) + 2s2 + 10s + 2. For
positive integers s, v ≥ 1, set a = 2s + (s + 1)v, b = a + s(s + 1) and d = 2a + b + 1, so
m(s, v) = d + b + 1. With inclusive integer intervals, take
• I(s, v) = {0, s} ∪ {a + sj : 0 ≤ j ≤ s},
• J(s, v) = [0, s − 1] ∪ [d, d + s],
• K(s, v) = {2s + (s + 1)i : 0 ≤ i < v},
• L(s, v) = [2a, 2a + s].


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

19

These sets satisfy the same-pair condition (24) for m(s, v) blocks and have total cardinality
ℓ(s, v). The ratio m(s, v)/ℓ(s, v)2 has a unique maximum of 24/83 at (5, 33/2) over
nonnegative reals and a unique maximum of 85/294 at (5, 17) over nonnegative integers. The
gap is 24/83 − 85/294 = 1/24402.
The uniform covering argument and the real optimization are given below. For natural
parameters, Erdos791/StructuralTiling.lean proves positivity of ℓ ( Erdos791.kohonenL_
pos) and the following bounds.
(1) Envelope bound ( Erdos791.kohonen_envelope_bound, Erdos791.kohonen_envelope_
m(s,v)
2(s+1)2
bound_rat): For all s, v ∈ N, ℓ(s,v)
2 ≤ E(s) := 7s2 +13s+9 , witnessed by the exact
2
polynomial identity 2(s+1)2 ℓ(s, v)2 −(7s2 +13s+9)m(s, v) = 2 (s+1)v−(3s2 +4s+4) ≥ 0.
(2) Unique continuous envelope maximum at s = 5 ( Erdos791.kohonen_envelope_
max_s5, Erdos791.kohonen_envelope_eq_iff_s5, Erdos791.kohonen_envelope_max_
s5_rat): For all s ∈ N, E(s) ≤ 24
83 with equality if and only if s = 5, witnessed by
2
2
24(7s + 13s + 9) − 83 · 2(s + 1) = 2(s − 5)2 ≥ 0.
(3) Unique discrete global maximum at (s, v) = (5, 17) ( Erdos791.kohonen_discrete_
global_max, Erdos791.kohonen_discrete_eq_iff_s5_v17, Erdos791.kohonen_s5_
v17_values, Erdos791.kohonen_discrete_global_max_rat, Erdos791.kohonen_
discrete_global_max_real): Across all (s, v) ∈ N2 ,
(25)

m(s, v)
85
,
≤
2
ℓ(s, v)
294

with equality if and only if (s, v) = (5, 17) (ℓ = 42, m = 510).

Proof of coverage. Write I = I0 ∪ H and J = J0 ∪ G, where I0 = {0, s}, H = a + s[0, s],
J0 = [0, s − 1] and G = [d, d + s]. The four cardinalities are s + 3, 2s + 1, v and s + 1, with
sum ℓ(s, v). We verify (24) in three steps.
(1) First, I0 + J0 = [0, 2s − 1]. For each q ∈ K, the endpoints of [q, q + s] lie in I0 + K. Each
interior integer and its predecessor both lie in J0 + K. The intervals start at 2s, advance
by s + 1 and cover through a − 1.
(2) Next, H + J0 = [a, b − 1]. For b ≤ x < 2a, let y = x − a − 2s. Since s and s + 1 are
coprime, choose j ∈ [0, s] with sj ≡ y (mod s + 1). Then s(s − 1) ≤ y < (s + 1)v, so
sj − y ≤ s. This multiple of s + 1 is therefore nonpositive. Thus i = (y − sj)/(s + 1) lies in
[0, v − 1] and x = (a + sj) + (2s + (s + 1)i) ∈ H + K. If b ≥ 2a, the ﬁrst interval already
reaches 2a − 1.
(3) Finally take B = [r, r + s] ﬁrst for r = 2a and then for r = d, giving L and G respectively.
We have I0 + B = [r, r + 2s]. The interval K + B = [r + 2s, r + a − 1] supplies both x − 1
and x for r + 2s < x < r + a in the same pair sumset. Then H + B = [r + a, r + b]. The
two applications reach d − 1 and m(s, v) − 1, respectively.
Proof of continuous optimality. Both polynomial identities in parts 1 and 2 hold over the
reals, with positive denominators for s, v ≥ 0. Equality in the second bound requires s = 5. At
that value the square in the ﬁrst bound vanishes exactly when 6v = 99, so v = 33/2. This
proves uniqueness and gives 24/83.
Proof of discrete uniqueness. For s ≤ 4, 85(7s2 +13s+9)−294·2(s+1)2 = (4−s)(43−7s)+5 ≥
5 > 0. For s ≥ 6, it equals (s − 6)(7s − 29) + 3 ≥ 3 > 0, so E(s) < 85/294 strictly whenever
s ̸= 5. At s = 5, the continuous optimizer v∗ = (3s2 + 4s + 4)/(s + 1) = 99/6 = 16.5 is
half-integral, and 85(v + 25)2 − 294(24v + 102) = (v − 17)(85v − 1361), which is strictly positive
for v ≤ 16 (where 85v − 1361 ≤ −1, giving 486/1681 < 85/294 at v = 16) and nonnegative for
v ≥ 17, vanishing uniquely at v = 17. This discrete optimality statement concerns only the
four-segment family deﬁned in Theorem 11.
5.5. Finite Multi-Segment CRT Suﬃciency and Frobenius Overﬂow
Counterexamples. In multi-segment Chinese Remainder Theorem (CRT) constructions with
r ≥ 6 stride classes, choosing residue classes for t modulo 30 (for r ∈ {6, 7}), 43,890 (for r = 8),
or 30,030 (for r = 9) ensures pairwise coprimality gcd(p, q) = 1 of all cross-pair strides. Over
full integer lattices, pZ + qZ = Z has no gaps, and over inﬁnite nonnegative cones pZ≥0 + qZ≥0 ,
Sylvester’s theorem places the largest omitted integer at the Frobenius number y = pq − p − q.


20

JAMIE ATEN

However, as discovered in Section 4.5 of [23], verifying coverage at two small representatives of
t does not extrapolate to all larger t in the CRT congruence class when segment lengths are
capped at Ld = max(d, ⌊U/d⌋ + 102) ≈ t: when t grows suﬃciently large inside the congruence
class (whereas smaller representatives such as t = 128 for r = 8 and t = 314 for r = 9 still ﬁt
within Lp , Lq ), y < U is omitted from pZ≥0 + qZ≥0 and every nonnegative representation of
y + U can overﬂow either i < Lp or j < Lq , as proved for the shifted representatives in Table 5!
Table 5. Finite-segment Frobenius overﬂow counterexamples for r = 8 and
r = 9 (Erdos791.frobenius_overflow_r8, Erdos791.frobenius_overflow_
r9 in Erdos791/StructuralTiling.lean), refuting inﬁnite CRT extrapolation
under naive segment lengths Ld = max(d, ⌊U/d⌋ + 102).
Family r, t

Strides p, q Lengths Lp , Lq

U = t(t − 1) y = pq − p − q All (i, j) ∈ N2 with
ip + jq = y + U

r = 8, t = 44,018 43,961; 43,963 44,176; 44,174 1,937,540,306
r = 9, t = 30,344 30,279; 30,289 30,510; 30,500

920,727,992

1,932,569,519 (42477, 45556) [j ≥
Lq ], (86440, 1595) [i ≥ Lp ]
917,060,063 (29991, 30694) [j ≥
Lq ], (60280, 415) [i ≥ Lp ]

Theorem 12 (Finite-Segment Frobenius Overﬂow Counterexamples (r = 8, 9) and
Positive Bézout CRT Coverage). For length-L stride-d segments strideSeg(L, d) := {id :
0 ≤ i < L}, the following complementary negative and positive results are proved in
Erdos791/StructuralTiling.lean:
(1) Frobenius overﬂow at naive lengths Ld ≈ t ( Erdos791.frobenius_overflow_r8,
Erdos791.frobenius_overflow_r9): For both parameter sets in Table 5
(t = 128 + 43890 = 44018 for r = 8 and t = 314 + 30030 = 30344 for r = 9), gcd(p, q) = 1
and y = pq − p − q < U = t(t − 1), yet neither y nor y + U admits a representation ip + jq
with 0 ≤ i < Lp and 0 ≤ j < Lq .
(2) Positive ﬁnite-segment Bézout block coverage ( Erdos791.coprime_segments_
cover_block, Erdos791.coprime_segments_cover_block_sumset): Conversely, for
arbitrary coprime integers p, q ≥ 1 and any block period U ≥ (p − 1)(q − 1), if the segment
lengths satisfy
(26)

Lp ≥ q

and

Lq ≥ p + ⌊U/q⌋ + 1,

then every oﬀset 0 ≤ r < U admits 0 ≤ i < Lp and 0 ≤ j < Lq such that ip + jq ∈ {r, U + r},
i.e., U + r ∈ {0, U } + strideSeg(Lp , p) + strideSeg(Lq , q) .
Proof of Table 5 and Theorem 12. The Bézout identities 43961 · 21981 − 43963 · 21980 = 1
and 30279 · 27260 − 30289 · 27251 = 1 let bezout_param_sol parameterize all integer solutions
of ip + jq = z as (i0 + qk, j0 − pk) for k ∈ Z. For z = y, the least nonnegative residue of i is
q − 1, for which ip > y. For z = y + U , imposing i, j ≥ 0 gives exactly the solutions in Table 5,
each exceeding an index bound.
For the positive result, assume (26) and U ≥ (p − 1)(q − 1). Choose 0 ≤ i < q with
ip ≡ r (mod q). If ip ≤ r, then j = (r − ip)/q satisﬁes 0 ≤ j ≤ ⌊U/q⌋ < Lq . Otherwise
r < ip ≤ p(q − 1). Choose 0 ≤ i′ < q with i′ p ≡ U + r (mod q). The numerator U + r − i′ p is a
multiple of q and is at least (p − 1)(q − 1) − p(q − 1) = 1 − q > −q. It is therefore nonnegative.
Its quotient j ′ satisﬁes j ′ ≤ (U + r)/q < U/q + p, so j ′ ≤ p + ⌊U/q⌋ < Lq . In both cases the
ﬁrst index is less than q ≤ Lp . For p, q ≈ t and U = t(t − 1), the suﬃcient condition (26) calls
for a second segment of length about 2t.
6. Single-Pipeline Lean 4.37.0 Architecture, Kernel Trust Boundary, and
Reproducibility
6.1. Uniﬁed 39-Module Import Graph and Elimination of Multi-Pipeline
Collisions. In our initial submission (Section 3.2 of [23]), shipping two separate evaluator


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

21

closures alongside shared modules caused a top-level declaration collision on piIV when
both closures were imported simultaneously, together with 33 nonfatal linter/deprecation
warnings. In the present repository, that dual-target packaging is retired completely in favor
of a single 39-module transitive import graph rooted at lean/Erdos791/Erdos791.lean
(45,947 lines total, Table 6). Every .lean ﬁle in lean/Erdos791 is transitively imported
by Erdos791.lean (0 orphan .lean ﬁles; note that IntermediateBridge.lean imports 4
foundational integer-interval helpers from IntervalMath.lean, while PrimalBounds.lean is
retained in the root library target Erdos791.lean as a standalone formalization of the ﬁnite-k
discrete convolution discrepancy abs_deltaSum_le independent of the MainTheorem.lean
proof chain), all internal certiﬁcate helpers of the Period-6 Laplace–Fourier–SDP engine are
encapsulated inside namespace Erdos791.LaplaceSdp, and the entire 39-ﬁle library compiles
cleanly under leanprover/lean4:v4.37.0 with zero compiler or linter warnings.
Table 6. Complete single-pipeline Lean 4.37.0 module inventory
(lean/Erdos791, 39 reachable .lean ﬁles, 0 orphan ﬁles, 45,947 lines, 0
warnings).
Relative Module Path

Namespace

Lines Primary Role in Single-Pipeline Proof DAG

8 Single root module importing all 8 top-level pillars
1,077 Canonical isAdd2Basis, g, n2Flat, γ ∗ = 1/λ∗ ,
fourSegBasis_covers
lean/Erdos791/Erdos791/IntervalMath.lean
Erdos791
2,491 Outward-rounded integer interval primitives (4 used
by IntermediateBridge) + 1D library
lean/Erdos791/Erdos791/PrimalBounds.lean
Erdos791
1,329 Standalone discrete sumset–convolution discrepancy
abs_deltaSum_le (root library module)
lean/Erdos791/Erdos791/StructuralTiling.lean
Erdos791
1,186 Placements, (4, 4) union counterexample,
mixed_tile_local, Discrete optimum s = 5,
CRT/Frobenius
lean/Erdos791/Erdos791/IntermediateBridge.lean
Erdos791
3,866 20-frequency S = 1015 rational-π bridge
n + 1 < 0.4482k2 + 1.7k and stitchers
lean/Erdos791/Erdos791/LaplaceSdpCore.lean
Erdos791.LaplaceSdp
6,511 Zero-pivot SOS congruence, ζn , ρn Taylor/Padé,
R = 72 table, funcE, leaf soundness
lean/Erdos791/Erdos791/CertLeaves/Chunk00..29.lean Erdos791.LaplaceSdp 23,773 30 shard modules verifying all 748 leaves (171 PSD
leaves, 12,312 blocks) via decide
lean/Erdos791/Erdos791/LaplaceSdpTree.lean
Erdos791.LaplaceSdp
5,148 748-leaf masterTree coverage and
basis_laplace_sdp_large_n (n ≥ 107 )
lean/Erdos791/Erdos791/MainTheorem.lean
Erdos791
558 Synthesis of all 46 headline explicit, quadratic-inverse,
decimal, threshold, and asymptotic theorems
Total (39 Modules)
—
45,947 0 orphan .lean ﬁles, 0 compiler/linter
warnings, standard axioms only

lean/Erdos791/Erdos791.lean
lean/Erdos791/Erdos791/Basic.lean

Erdos791
Erdos791

6.2. Kernel Trust Boundary, Axiom Veriﬁcation, and Resource Parameters. We
delineate the formal trust boundary of our results transparently:
• Inside the Trusted Computing Base (TCB): (i) the Lean 4.37.0 kernel
(leanprover/lean4:v4.37.0) and its three standard foundational axioms propext,
Classical.choice, and Quot.sound; (ii) the pinned Mathlib dependency
graph recorded in lean/Erdos791/lake-manifest.json (mathlib commit
b19a33db3379b26e9dd8e640ee93c4f0548fca0a and its eight transitive packages
plausible, LeanSearchClient, importGraph, proofwidgets, aesop, Qq, batteries,
Cli); and (iii) the human-auditable speciﬁcation deﬁnitions isAdd2Basis, g, n2Flat,
lambdaStar, and gammaStar in lines 25–305 of lean/Erdos791/Erdos791/Basic.lean.
• Outside the TCB (Zero Logical Trust): All oﬄine certiﬁcate-discovery software
(cvxpy, CLARABEL interior-point conic SDP solver, HiGHS linear programming solver,
131,072-point Kolmogorov–Szegő cepstral minimum-phase factorization, pivoted
LDLT congruence factorizer, and Lean code generator certificate_lab/lean_
codegen/generate_lean_cert.py), the external JSON certiﬁcate certificate_
lab/production_cert/nextgen_certificate.json, and the standalone Python veriﬁers
play zero logical role in the Lean deduction: all certiﬁcate integers are embedded directly
as literal Lean data and checked inside the Lean kernel via decide.
• Automated forbidden-token and #print axioms audit: The audit script
finite_bridge/lean_integration/verify_axioms.py strips nested block comments,


22

JAMIE ATEN

line comments, and string literals across all 39 .lean ﬁles, conﬁrming 0 user-authored
occurrences of sorry, admit, custom axiom, sorryAx, native_decide, ofReduceBool,
ofReduceNat, unsafe, implemented_by, extern, or csimp (in the compiled
Lean.Environment, the sole unsafe and implemented_by entries are Lean 4.37.0’s 3
compiler-synthesized .ctorIdx / .ctorIdx._impl constructor-tag helpers on the inductive
types TrigTree, Tree1D, and ConeTree, none of which enter kernel proof terms). It then
runs lake env lean with #print axioms across 182 exported theorems and lemmas (46 in
MainTheorem, 33 in StructuralTiling, 89 in IntermediateBridge, 3 in LaplaceSdpTree,
and 11 foundational theorems across Basic, IntervalMath, PrimalBounds, and
LaplaceSdpCore), recording in finite_bridge/lean_integration/axiom_audit_
report.json that every single declaration depends exclusively on a subset of {propext,
Classical.choice, Quot.sound}.
• Default kernel resource limits (zero set_option overrides): Evaluating degree-72
trigonometric Fejér–Riesz–Lukács polynomial squares performs 72 × 73/2 = 2,628
tail-recursive integer convolution steps per leaf. Because by decide +kernel delegates
Boolean reduction directly to the compiled Lean 4.37.0 kernel rather than elaborator
whnf unfolding, all 39 modules compile under Lean 4.37.0’s stock default maxRecDepth
and maxHeartbeats limits, with 0 set_option overrides anywhere in lean/Erdos791 (or
lean/Erdos791/lakefile.toml).
6.3. Reproducibility Commands, Build Timings, and Artifact Manifest. The
reference run used an Apple M4 Pro with 14 CPU cores and 48 GB of uniﬁed memory on
macOS arm64. Commands use paths relative to the package root except where a diﬀerent
directory is speciﬁed.
(1) Fresh project build. From lean/Erdos791, obtain the pinned dependencies with
lake exe cache get. From the package root, run python3 finite_bridge/lean_
integration/run_fresh_lake_build.py. The runner removes project artifacts,
including the root module, and retains the dependency cache. The reference build
compiled all 39 project modules in 259.274 s with zero errors and warnings. This
measurement excludes compiler bootstrap and cold dependency compilation.
(2) Replay records. Live logs and measurements go to
lean/Erdos791/.lake/verification. Only an explicit –update-reference
refreshes the archived build log and finite_bridge/lean_integration/fresh_lake_
build_report.json. The reference time describes one run and may vary on replay.
(3) Modules and jobs. In lean/Erdos791, run lake env lean ../../internal_
audit/ModuleCensus.lean. Importing the project loads 3,609 external modules,
comprising 3,312 Mathlib modules and 297 modules from other packages. This excludes
the project, Init, Lean, Std and Lake. The scheduler separately reports 7,321 Lake
build-graph jobs.
(4) Trust checks. Run python3 finite_bridge/lean_integration/verify_axioms.py
for the 182-declaration audit. From lean/Erdos791, run lake env lean
../../internal_audit/EnvironmentAudit.lean. Its 207 axiom queries resolve to 206
distinct declarations because one theorem is also queried through an export. The Lean
sources use the stated basis convention. The Python synchronizer intentionally retains
the older terminology in a guard and its explanatory comment.
(5) Standalone checks. From the package root run python3 certificate_
lab/production_cert/verify_nextgen_cert_exact.py and python3 certificate_
lab/production_cert/verify_nextgen_cert_mpmath50.py. The second uses mpmath
at 50 decimal digits and NumPy binary64 for the sampled grids. Run python3
finite_bridge/exp1_bridge_and_tiling/verify_intermediate_bridge.py, python3
finite_bridge/verify_finite_dominance.py and python3 structural_lab/verify_
structural_specs.py. The dominance grid has 680 × 21 = 14,280 output slots, with
11,205 numeric entries and 3,075 inapplicable ﬁelds.
(6) Manuscript and archive. Run python3 paper/check_paper_sync.py for ten checks of
the LaTeX and Markdown sources. We compiled paper/erdos791_nextgen_paper.tex


BOUNDS FOR FINITE ADDITIVE 2-BASES SUPPORTED ON [0, n]

23

with Tectonic 0.17.0. After building Lean, run python3 internal_audit/cleanroom_
audit.py for the full audit. Use shasum -a 256 -c SHA256SUMS before and after replay
to check every listed ﬁle.
Table 7. Source-to-certiﬁcate reproducibility manifest with relative repository
paths and SHA-256 digests.
Relative Repository Path

SHA-256 Digest

certificate_lab/production_cert/nextgen_certificate.json
1e0a5a7be1558cc315789158cddbc364feb19a8c7c9fadb7eef720b8e79da1f0
certificate_lab/production_cert/verify_nextgen_cert_exact.py
5869b04c08f30234310ca3e1e8c0a075de2b70616735e3e78e3a07b8712eb5c3
certificate_lab/production_cert/verify_nextgen_cert_mpmath50.py 4f3e385870d80f59d85404d89dbaa3620fe6d9e06fc5f704b4369a398b97ac78
finite_bridge/finite_dominance_table.json
99ff2ab4b26f095ff294ee0ddef2a487cd932d9610052a1100e30a47a94171fc
finite_bridge/verify_finite_dominance.py
d7f91916744656169398c64a40a1c57ebb9490885ca2457a5d5a561c830d411f
lean/Erdos791/Erdos791.lean
e1004568721c20d70645f3a695f8d92d6f75b247ad57f39aed2f00091fa950b2
lean/Erdos791/Erdos791/Basic.lean
b0f0bdc2bee1a8351dd1c64bb7ec5e3cea8676769bd9c890866093add39be589
lean/Erdos791/Erdos791/IntermediateBridge.lean
de01042bff75b69ed3c17bd793179ecc3e5a1880423193ef6ffb5a26b1b213ce
lean/Erdos791/Erdos791/LaplaceSdpCore.lean
b543e4e5706c0ebf87c6eac97eed4f6691037d7eee854ee7d6abba2bebbcebb7
lean/Erdos791/Erdos791/LaplaceSdpTree.lean
f71957f0a96cddb1e0efc0368e4b52eeb684fca4d147852e6beefb006d01ba39
lean/Erdos791/Erdos791/MainTheorem.lean
9150a6a13a4a183f670df5db35ee63edfcde35cc0258d6b5d71d007dfa9076d0
lean/Erdos791/Erdos791/StructuralTiling.lean
0d910396afd2360557584ca59a40d6a874385105bc668aa88001da0650a6b106

6.4. Acknowledgments and Licensing. We gratefully acknowledge Micael Zaretsky
[28], whose open-source December 14, 2026 Lean 4 development (Zenodo concept
DOI 10.5281/zenodo.25183645, version DOI 10.5281/zenodo.25183646, released
under the MIT License) pioneered the exact Gaussian-rational stereographic Period-6
Laplace–Fourier dual-cone architecture for Erdős Problem #791; portions of the Qi
algebra, polynomial interval-box evaluators, and 1D Fejér–Riesz–Lukács arc sumof-squares certiﬁcate schemas in lean/Erdos791/Erdos791/LaplaceSdpCore.lean,
lean/Erdos791/Erdos791/LaplaceSdpTree.lean, and
lean/Erdos791/Erdos791/CertLeaves/Chunk00..29.lean are adapted and generalized from Zaretsky’s repository in full compliance with its MIT License notice reproduced
verbatim in Zaretsky-LICENSE (and lean/Erdos791/Zaretsky-LICENSE) as well as in all 32
adapted module headers.
We also express deep appreciation to the authors of the December 17, 2026 independent
referee adjudication reports [23]. Their constructive technical critiques and formal replay
kit identiﬁed the relaxed-union quantiﬁer error in our earlier four-segment prose and supplied
the (t = 4, m = 4) counterexample (TileCheck.lean) as well as the local mixed-pair parity
proof (MixedTile.lean), demonstrated ﬁnite-error retention on Zaretsky’s 64-leaf certiﬁcate
(ZExtended.lean, ZThreshold.lean, RefereeBridge.lean) and leaf-paired linear error
analysis, formulated the midpoint-convexity proof scheme in Appendix A from Lluis Eriksson’s
December 9 frequency table [6], pinpointed the r ∈ {8, 9} ﬁnite-segment Frobenius overﬂow
counterexamples, and repaired the arcsine endpoint patch in Proposition 3.
AI disclosure. The Lean 4.37.0 formalization, the certiﬁcates, and this manuscript were
developed and cross-audited through an AI-assisted multi-model workﬂow (Gemini Carbon,
GPT Astra, Claude). The formal results are veriﬁed inside the Lean 4.37.0 kernel, using only
the standard axioms propext, Classical.choice, and Quot.sound, with zero sorry, zero
native_decide, and zero custom axioms. The author, Jamie Aten, takes full responsibility for
the contents.
References
[1] S. M. Alzahrani. The Upper Bound of Finite Additive 2-Bases. M.S. thesis, Kent State University,
OhioLINK Electronic Theses and Dissertations Center (http://rave.ohiolink.edu/etdc/view?ac
c_num=kent1479595346428957), 2016 (Theorem 1.1 prints 0.45504. Maple gives the numerical output
0.4550452314 on printed p. 21, PDF p. 24).
[2] R. C. Barnard and S. Steinerberger. Three convolution inequalities on the real line with
connections to additive combinatorics. J. Number Theory, 207:42–55, 2020. arXiv:1903.08731,
doi:10.1016/j.jnt.2019.07.001.
[3] M. F. Challis and J. P. Robinson. Some extremal postage stamp bases. J. Integer Seq., 13:Article 10.2.3,
2010 (https://cs.uwaterloo.ca/journals/JIS/VOL13/Challis/challis6.html).


24

JAMIE ATEN

[4] M. F. Challis and J. P. Robinson. Addendum to “Some extremal postage stamp bases”. J. Integer Seq.,
13:Article 10.2.3 (Addendum dated July 30, 2013), 2013.
[5] J. de Dios Pont and José Madrid. On classical inequalities for autocorrelations and autoconvolutions.
Preprint, arXiv:2106.13873, 2021 (Theorem 1 weighted autocorrelation existence; Theorem 5.1
autoconvolution constants).
[6] L. Eriksson. Breaking the 0.45 Barrier on Erdos Problem #791 via Joint-Jensen FourierBochner Duality for Finite Additive h-Bases. Working paper ARR-2026-57FV6BN1VB9PG8Q2
(https://airr.science/papers/ARR-2026-57FV6BN1VB9PG8Q2/versions/v1/), December 9, 2026 (0.4484
for n ≥ 7.89 × 1010 ).
[7] L. Eriksson. Coupled Complex Laplace-Fourier Taylor Duality for Finite Additive h-Bases:
Improving the Yu-Alzahrani Bound on Erdos Problem #791, Exact Continuum Certiﬁcation,
and the Beta(1/h,1) Volterra Ceiling. Working paper ARR-2026-3NG9R1R2B79Y7BN2 (https:
//airr.science/papers/ARR-2026-3NG9R1R2B79Y7BN2/versions/v1/) and repository commit
b614fc2b08c6dc0e7e8cabb653e9b91c6f87dd9c, December 10, 2026 (Corollary 5.4 continuous measure
bound < 179/400 = 0.4475, 208 splits, 209 leaves).
[8] C. S. Güntürk and M. B. Nathanson. A new upper bound for ﬁnite additive bases. Acta Arith.,
124(3):235–255, 2006. doi:10.4064/aa124-3-3.
[9] L. Habsieger. On ﬁnite additive 2-bases. Trans. Amer. Math. Soc., 366(12):6629–6646, 2014.
doi:10.1090/S0002-9947-2014-06357-5.
[10] G. Horváth. An improvement of an estimate for ﬁnite additive bases. Acta Arith., 130(4):369–380, 2007.
doi:10.4064/aa130-4-6.
[11] W. Klotz. Extremalbasen mit fester Elementeanzahl. J. Reine Angew. Math., 237:194–220, 1969.
[12] W. Klotz. Eine obere Schranke für die Reichweite einer Extremalbasis zweiter Ordnung. J. Reine Angew.
Math., 238:161–168, 1969.
[13] J. Kohonen. An improved lower bound for ﬁnite additive 2-bases. J. Number Theory, 174:518–524, 2017.
arXiv:1606.04770, doi:10.1016/j.jnt.2016.11.011 (85/294; cites n(25) = 212 from Table 4 of [14]).
[14] J. Kohonen and J. Corander. Addition chains meet postage stamps: Reducing the number of multiplications.
J. Integer Seq., 17:Article 14.3.4, 2014. arXiv:1310.7090 (Table 4 gives range 212 with 24 positive
denominations).
[15] C. Li. Certiﬁed Finite-Bin Upper Bounds via Preﬁx Descent and Integer-Square Cuts
for Unrestricted Additive Two-Bases (Erdős Problem #791). GitHub release v2.0-0.4450
(https://github.com/Baigker/erdos-791-additive-2-bases/releases/tag/v2.0-0.4450), December 9,
2026 (UpperBoundV2.lean: 0.445 + 1/e for W = 399600e, N0 = 96W max(96000, (48e)2 ), K = W N0 + 1).
[16] M. Moenius. Bounds for Erdős Problem #791 via a convolution-square constant. GitHub repository
commit f7804398dc6cea3d546606fc0556192863b0ccbf (https://github.com/doubleMcyber/erdos-791/t
ree/f7804398dc6cea3d546606fc0556192863b0ccbf), December 16, 2026.
[17] L. Moser. On the representation of 1, 2, . . . , n by sums. Acta Arith., 6:11–13, 1960.
[18] L. Moser, J. R. Pounder, and J. Riddell. On the cardinality of h-bases for n. J. London Math. Soc.,
44:397–407, 1969. doi:10.1112/jlms/s1-44.1.397.
[19] A. Mrose. Untere Schranken für die Reichweiten von Extremalbasen fester Ordnung. Abh. Math. Semin.
Univ. Hambg., 48:118–124, 1979.
[20] M. B. Nathanson. Problems in additive number theory, VII: The structure of additive h-bases for n.
Preprint, arXiv:2605.26425, 2026.
[21] OEIS Foundation Inc. Sequence A001212: Solution to the postage stamp problem with n denominations
and 2 stamps. The On-Line Encyclopedia of Integer Sequences, https://oeis.org/A001212.
[22] OEIS Foundation Inc. Sequence A066063: Minimal size of a subset S ⊆ {0, 1, . . . , n} with
{0, 1, . . . , n} ⊆ S + S. The On-Line Encyclopedia of Integer Sequences, https://oeis.org/A066063.
[23] Independent Third-Party Referee Adjudication Reports. Formal adjudication, Lean 4.37.0 replay
kit, and leaf-pairing diagnostics for Erdős Problem 791. The Markdown report is included here as
audit_history/Round1_Referee_Adjudication_2026_12_17.md. The six replay kit ﬁles reside in the
separate Round-1 archive (ZExtended.lean, ZThreshold.lean, RefereeBridge.lean, TileCheck.lean,
MixedTile.lean, verify_eriksson.py). The report gives 0.432333k2 + 958k for k ≥ 1, +6.2k for n ≥ 108 ,
Appendix A n + 1 < 0.4484k2 + 2k and +242k, December 17, 2026.
[24] H. Rohrbach. Ein Beitrag zur additiven Zahlentheorie. Math. Z., 42:1–30, 1937.
[25] S. Weltge and K. Zyhalko. On the number of ﬁnite additive 2-bases. Preprint, arXiv:2605.19449, 2026.
doi:10.48550/arXiv.2605.19449.
[26] G. Yu. Upper bounds for ﬁnite additive 2-bases. Proc. Amer. Math. Soc., 137(1):11–18, 2009 (published
online 2008). doi:10.1090/S0002-9939-08-09430-6.
[27] G. Yu. A new upper bound for ﬁnite additive h-bases. J. Number Theory, 156:95–104, 2015.
doi:10.1016/j.jnt.2015.04.007.
[28] M. Zaretsky. A machine-checked lower bound g(n)2 /n ≥ 50000/21617 > 2.31299 for ﬁnite
additive 2-bases (Erdős Problem #791). Zenodo concept doi:10.5281/zenodo.25183645, version
doi:10.5281/zenodo.25183646, and GitHub tag v1.0.0 (https://github.com/MicaelZaretsky/erdos791
-lean4-2313/tree/v1.0.0, MIT License), December 14, 2026.

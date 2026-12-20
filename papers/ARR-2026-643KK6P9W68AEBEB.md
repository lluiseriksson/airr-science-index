# Infinitely Divisible Subordinator Limits, Continuum Barriers, and Universal Monotone Farkas Bounds for Finite Additive h-Bases

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-643KK6P9W68AEBEB/](https://airr.science/papers/ARR-2026-643KK6P9W68AEBEB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-643KK6P9W68AEBEB/ARR-2026-643KK6P9W68AEBEB-v2.pdf](https://airr.science/papers/ARR-2026-643KK6P9W68AEBEB/ARR-2026-643KK6P9W68AEBEB-v2.pdf)
- **AIRR Identifier:** `ARR-2026-643KK6P9W68AEBEB` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Number Theory, Combinatorics, Probability, Optimization
- **Keywords:** Finite additive h-bases, Postage stamp problem, Infinitely divisible subordinators, Dickman distribution, Berry-Esseen obstruction, Volterra-Ein equation, Laplace-Fourier duality, Farkas duality, Zero-float exact verification, Lean 4
- **AIRR-RATING-1.4 Screening:** Open Access
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr2026643kk6p9w68aebeb.v2](https://n2t.net/ark:/77985/a1arr2026643kk6p9w68aebeb.v2)

## How to Cite

> Lluis Eriksson (2026). Infinitely Divisible Subordinator Limits, Continuum Barriers, and Universal Monotone Farkas Bounds for Finite Additive h-Bases. AIRR.SCIENCE, ARR-2026-643KK6P9W68AEBEB (v2). https://airr.science/papers/ARR-2026-643KK6P9W68AEBEB/

```bibtex
@article{arr_2026_643kk6p9w68aebeb,
  author  = {Lluis Eriksson},
  title   = {{Infinitely Divisible Subordinator Limits, Continuum Barriers, and Universal Monotone Farkas Bounds for Finite Additive h-Bases}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-643KK6P9W68AEBEB (v2)},
  url     = {https://airr.science/papers/ARR-2026-643KK6P9W68AEBEB/},
}
```

## Abstract

Let n_h(k) denote the largest integer N for which there exists a k-element subset A of Z_{>=0} whose h-fold sumset hA contains {0,1,...,N} (the classical postage stamp / finite additive h-basis problem), and let c_h = liminf_{k->inf} k^h / n_h(k). For over a decade, the standing published lower bound for every h >= 3 and for the large-h regime has been Gang Yu (2015, J. Number Theory 156), c_h/h! >= 1/(1 - eps_h) in [1.07805, 1.09051], while a preprint of Faust and Tait (arXiv:2507.23627, July 2025) targeting (1/2 - eps)*sqrt(2*pi*e) approx 2.06637 via Berry-Esseen normal approximation was withdrawn due to a gap in the lower-bound argument. We establish a unified structural and dual-certificate theory covering all orders h >= 2 and the h -> inf limit: (1) Monotone All-h Record Ladder and Universal 10/9 Law (Theorem 1.1): working purely within this paper via zero-branch exact-Z continuum Farkas witnesses, we prove c_h/h! > 10/9 approx 1.11111 for h in {5,7,11,13} and all h >= 15, together with c_h/h! > 9/8 (h >= 25), 25/22 (h >= 50), 8/7 (h >= 60), 100/87 (h >= 100), 50/43 (h >= 250), and liminf_{h->inf} c_h/h! > 20/17 approx 1.17647 (nearly doubling Yu's nontrivial excess over 1 from +9.05% to +17.65%); moreover, Appendix A prints in full verbatim two zero-OBBT, zero-branch rational certificates (13 and 15 active duals, checkable directly from the PDF) proving c_h/h! > 11/10 = 1.10000 for all h >= 20 and liminf_{h->inf} c_h/h! > 10/9. Combining these standalone bounds with multiplicative monotonicity and our bundled exact-Z base certificates for h=2,3 yields c_h/h! > 10/9 for every integer h >= 2 and c_{2m}/(2m)! > 200/179 approx 1.11732 for every even h >= 2 (while Kohonen's refereed h=2 bound alone already gives >= 1.1011 for all even h >= 2); (2) Multiplicative Monotonicity: lambda*_{ab,cont} <= lambda*_{b,cont} for all a,b >= 1; (3) Infinitely Divisible Subordinator Limit and Exact Zero-Drift: under d eta_h(x) = h*x*d mu_h(x), continuum extremizers converge along subsequences to a zero-drift subordinator with lim_{h->inf} lambda*_{h,cont} = lambda*_{inf,cont}; (4) Continuum Ceiling at e^gamma and Non-Vanishing Berry-Esseen Ratio: Beta(1/h,1) achieves flat continuum density Gamma(1+1/h)^h > e^(-gamma) on [0,1], proving an unconditional upper ceiling Gamma(1+1/h)^(-h) < e^gamma approx 1.78107 < 2.06637 for any method factoring solely through the continuum relaxation mu^{*h} >= lambda*m_{[0,1]}, with exact squared Lyapunov ratio 4(h-1)^2(2h+1)/(h(3h+1)^2) -> 8/9 = (2*sqrt(2)/3)^2 != 0 (Dickman subordinator limit); and (5) Exact Volterra-Ein(alpha) Classification: every flat compound-Poisson subordinator with atom p_0 > 0 has jump density (1 - exp(-alpha*x))/x, total jump rate Ein(alpha), and exact covering density exp(-gamma - E_1(alpha)) < e^(-gamma). All 13 new zero-branch continuum certificates and 3 bundled base h in {2,3} certificates (16 total) pass standalone AST-audited zero-float exact-Z verification (AST_AUDIT: 0/0/0, scale 10^18), paired with 39 Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice) and 16 adversarial pytest tests.

## Full Text

AIRR.SCIENCE · ARR-2026-643KK6P9W68AEBEB v2 [Mathematics] 10 Dec 2026

Infinitely Divisible Subordinator Limits, Continuum
Barriers,
and Universal Monotone Farkas Bounds for Finite
Additive h-Bases
Lluı́s Eriksson
Independent Researcher | Sovereign Research Archive (https://airr.science)
Artifact repository: https://github.com/lluiseriksson/all-h-additive-bases-subordinator

December 2026 (v2)
Abstract
Let nh (k) denote the largest integer N for which there exists a k-element subset A ⊂ Z≥0 whose h-fold
sumset hA contains {0, 1, . . . , N } (the classical postage stamp / finite additive h-basis problem), and let
ch := lim inf k→∞ kh /nh (k) be its asymptotic efficiency constant. For over a decade, the standing published
lower bound for every h ≥ 3 and for the large-h regime has been Gang Yu’s Fourier-analytic bound (2015),
ch /h! ≥ (1 − ϵh )−1 ∈ [1.07805, 1.09051], while a preprint of Faust and Tait (arXiv:2507.23627, July 2025)
√
targeting ch /h! ≥ ( 12 − ϵ) 2πe ≈ 2.06637 via a Berry–Esseen normal approximation was withdrawn due
to a gap in the lower-bound argument.
We establish a unified structural and dual-certificate theory governing all orders h ≥ 2 and the h → ∞
limit:
1. Monotone All-h Record Ladder and Universal 10
Law (Theorem 1.1). Working purely within
9
this paper via zero-branch exact-Z continuum Farkas witnesses, we prove ch /h! > 10
≈ 1.11111 for
9
h ∈ {5, 7, 11, 13} and all h ≥ 15, together with the monotone escalation ladder ch /h! > 98 = 1.12500
(h ≥ 25), 25
≈ 1.13636 (h ≥ 50), 87 ≈ 1.14286 (h ≥ 60), 100
≈ 1.14943 (h ≥ 100), 50
≈ 1.16279
22
87
43
(h ≥ 250), and in the limit
ch
20
>
≈ 1.17647,
lim inf
h→∞ h!
17
nearly doubling the nontrivial excess over 1 from Yu’s +9.05% to +17.65%. Furthermore, Appendix A prints in full verbatim two zero-OBBT, zero-branch rational certificates (13 and 15 active
11
duals, checkable directly from the manuscript) proving ch /h! > 10
= 1.10000 for all h ≥ 20 and
lim inf h→∞ ch /h! > 10
≈
1.11111.
Combining
these
standalone
bounds
with multiplicative monotonic9
ity and our bundled exact-Z base certificates for h = 2, 3 yields ch /h! > 10
for every integer h ≥ 2 and
9
200
c2m /(2m)! > 179
≈ 1.11732 for every even h ≥ 2 (while Kohonen’s refereed h = 2 bound alone already
yields > 1.1011 for every even h ≥ 2).
2. Multiplicative Monotonicity (Theorem 2.2). In the continuum relaxation, the maximal uniform
covering density λ∗h,cont on [0, 1] satisfies λ∗ab,cont ≤ λ∗b,cont for all integers a, b ≥ 1, propagating h = 2
and h = 3 bounds to all multiples of 2 and 3 and reducing the universal 10
law to h ∈ {2, 3, 5, 7, 11, 13}
9
plus a single uniform tail certificate for all h ≥ 15.
3. Infinitely Divisible Subordinator Limit and Exact Zero-Drift (Theorem 3.1). Under the
Lévy renormalization dηh (x) = hx dµh (x) on [0, 1], continuum extremizers converge along subsequences
to an infinitely divisible subordinator Y with Lévy measure x−1 dη(x) on (0, 1], exact zero drift
a = η({0}) = 0, and limh→∞ λ∗h,cont = λ∗∞,cont .
4. Continuum Ceiling at eγ and Non-Vanishing Berry–Esseen Ratio (Theorem 4.1). The
family Xh ∼ Beta(1/h, 1) achieves flat continuum density Γ(1√+ 1/h)h > e−γ on [0, 1], proving an
unconditional upper ceiling Γ(1 + 1/h)−h < eγ ≈ 1.78107 < 12 2πe ≈ 2.06637 for any lower-bound
method factoring solely through the continuum relaxation µ∗h ≥ λ m[0,1] . Its exact third central
√
moment yields squared Lyapunov ratio 4(h−1)2 (2h+1)/(h(3h+1)2 ) → 89 = ( 2 3 2 )2 ̸= 0, demonstrating
that Berry–Esseen normal approximation cannot hold uniformly across admissible continuum measures
because extremizer-like laws converge to the jump-dominated Dickman subordinator rather than a
Gaussian.
5. Exact Volterra–Ein(α) Classification (Theorem 5.1). Among all compound-Poisson subordinators
on (0, 1] with nonzero atom p0 = P(Y = 0) > 0, the unique family achieving flat covering density c

1


on (0, 1] has jump density fJ (x) = (1 − e−αx )/x (α = c/p0 > 0), total jump rate L(α) = Ein(α) =
γ + ln α + E1 (α), and exact covering density c(α) = exp(−γ − E1 (α)), strictly ascending to the Dickman
barrier e−γ ≈ 0.56146 as α → ∞.
All 13 new zero-branch continuum certificates (4 smooth-µ, 7 monotone Lévy-η, and 2 zero-OBBT
Appendix A certificates), together with 3 bundled base h ∈ {2, 3} certificates (16 certificates in total),
are independently verified over the uncountable continuum [0, 1] × [0, ∞) by standalone pure-integer
verifiers using zero floating-point operations (AST AUDIT: 0/0/0), accompanied by 39 choice-free, Initonly Lean 4.36.0 theorems formalizing the algebraic, monotonicity, moment, and abstract duality-soundness
pillars (-DwarningAsError=true, 0 sorry, 0 Classical.choice) and 16 adversarial tests.

1

Introduction

Given integers h ≥ 2 and k ≥ 1, a finite set A ⊂ Z≥0 of cardinality |A| = k is called a finite additive h-basis
for [0, N ] ∩ Z if its h-fold sumset
hA := {a1 + · · · + ah : a1 , . . . , ah ∈ A}
contains {0, 1, . . . , N }. Determining the extremal range nh (k) := max{N : ∃ A ⊂ Z≥0 , |A| = k, [0, N ] ∩
for h = 2, Erdős Problem #791
Z ⊆ hA} is the classical postage stamp problem (or Rohrbach problem

h
[13, 5, 2]). Since the number of unordered h-tuples from A is k+h−1
=
k
/h! + Oh (k h−1 ), one always has
h
h
h−1
nh (k) ≤ k /h! + Oh (k
), motivating the asymptotic efficiency constants
kh
,
k→∞ nh (k)

ch := lim inf

ch := lim sup
k→∞

kh
,
nh (k)

which satisfy ch /h! ≥ 1 for every h ≥ 2.
Historically, for h = 2, Rohrbach [13] proved c2 /2! ≥ 1.0008, followed by Moser [9], Klotz [7], Yu [14]
(1.09051), Kohonen [8] (1.1011), and our companion Laplace–Fourier duality paper [3] (c2 /2! > 200/179 ≈
1.11732, σ2 < 179/400 = 0.4475). For general h ≥ 3 and for h → ∞, however, progress has been far sparser:
 Standing published lower bounds (Yu 2015). Gang Yu [15] established the strongest published lower
bounds for every h ≥ 3 and for h → ∞, proving ch ≥ h!/(1 − ϵh ) with ϵ2m = 0.0830 (c2m /(2m)! ≥ 1.09051),
ϵ3 = 0.0724 (1.07805), ϵ5 = 0.0789 (1.08566), ϵ7 = 0.0806 (1.08767), ϵ9 = 0.0813 (1.08849), and
limh→∞ (1 − ϵh )−1 = (1 − 0.0830)−1 ≈ 1.09051.
 Constructive upper bounds and the continuum barrier. On the discrete constructive side, Mrose
[11] proved n2 (k) ≥ 27 k 2 + O(k) (c2 /2! ≤ 7/4), while Mossige [10] and Jia–Shen [6] constructed explicit
h-bases for h ≥ 3 (and cyclic groups Zn ) giving nh (k) ≥ ch (k/h)h with ch growing only algebraically in
h, leaving an exponential gap ch /h! ≫ 1 in the discrete problem. Crucially, in the continuum relaxation
(Section 2), the upper barrier is dramatically tighter and uniform in h: the Beta(1/h, 1) law achieves
1/λ∗h,cont ≤ Γ(1 + 1/h)−h < eγ ≈ 1.78107 for every h ≥ 2.
 The withdrawn Faust–Tait (2025) Berry–Esseen preprint. In July 2025, Faust and Tait√posted
arXiv:2507.23627v1 [4], proposing a Berry–Esseen central limit approach toward ch /h! ≥ ( 12 − ϵ) 2πe ≈
2.06637 for sufficiently large h, before withdrawing the preprint due to a gap in the lower-bound proof.

A central structural insight of this paper is that optimal continuum measures for large-h additive bases
do not converge under h-fold convolution to a Gaussian law, but instead to a jump-dominated infinitely
divisible subordinator (prototypically the Dickman subordinator, whose density on [0, 1] is identically e−γ ≈
0.56146). Reformulating the continuum relaxation directly in the Lévy–Khintchine measure coordinates
dηh (x) = hx dµh (x) simultaneously:
√
1. establishes the sharp continuum ceiling Γ(1 + 1/h)−h < eγ ≈ 1.78107 < 12 2πe ≈ 2.06637 and demonstrates via Beta(1/h, 1) why Berry–Esseen normal approximation cannot hold uniformly across admissible
continuum laws;
2. yields a closed-form Volterra–Ein(α) classification of all flat compound-Poisson subordinators; and
3. produces a monotone all-(h ≥ H) Laplace–Fourier relaxation in which a single zero-branch Farkas dual
certificate simultaneously proves a world-record lower bound for infinitely many h ≥ H (and for h = ∞)
without any case-splitting or branch-and-bound tree.

2


Normalized constant ch/h!

(a) Finite-h world-record ladder (2 ≤ h ≤ 1000)

(b) Subordinator limit
FT: 2.066

2.0
1.8
1.6
1.4

Dickman eγ ≈ 1.781

Gang Yu (2015) standing lower bound
This paper (exact-ℤ all-h ladder)
Universal 109 law (∀ h ≥ 2)
Continuum Beta(1/h, 1) upper barrier Γ(1 + 1/h)−h
Withdrawn Faust–Tait (2025) claim 12 √ 2πe ≈ 2.066

Ours: 20
17

1.2

≈ 1.1765

Yu: 1.0905

101

102

103

Order h (log scale)

h→∞

Figure 1: All-h World-Record Escalation Ladder. (a) Comparison of our exact-Z certified lower bounds
for ch /h! across 2 ≤ h ≤ 1000 against Gang Yu’s (2015) standing lower bound (1.07805–1.09051), the
−h
γ
continuum
√ Beta(1/h, 1) upper barrier Γ(1 + 1/h) < e ≈ 1.78107, and the withdrawn Faust–Tait (2025)
1
claim 2 2πe ≈ 2.06637. (b) Asymptotic subordinator limit h → ∞: our certified lower bound 20/17 ≈ 1.17647
nearly doubles Yu’s nontrivial excess over 1, while the Dickman barrier eγ lies strictly below the withdrawn
Berry–Esseen target.

1.1

Main Theorems

Theorem 1.1 (Monotone All-h World-Record Ladder and Universal 10
9 Law).
(a) Standalone zero-branch bounds of this paper. Certified with zero branch-and-bound splits via
exact-Z continuum Farkas witnesses over [0, 1] × [0, ∞), the finite additive h-basis constant satisfies
ch
10
>
≈ 1.11111
h!
9
ch
11
>
= 1.10000
h!
10
ch
9
> = 1.12500
h!
8
ch
25
>
≈ 1.13636
h!
22
ch
8
> ≈ 1.14286
h!
7
ch
100
>
≈ 1.14943
h!
87
ch
50
>
≈ 1.16279
h!
43
ch
20
lim inf
>
≈ 1.17647
h→∞ h!
17

for h ∈ {5, 7, 11, 13} and every h ≥ 15,

(1)

for every h ≥ 20

(2)

(zero-OBBT, verbatim in Appendix A),

for every h ≥ 25,

(3)

for every h ≥ 50,

(4)

for every h ≥ 60,

(5)

for every h ≥ 100,

(6)

for every h ≥ 250,

(7)

(with zero-OBBT lim inf ch /h! >
h→∞

10
verbatim in Appendix A).
9

(8)

In addition, combining Theorem 2.2 with Kohonen’s refereed h = 2 bound [8] (c2 /2! ≥ 1.1011) immediately
gives c2m /(2m)! ≥ 1.1011 > 1.09051 for every even h = 2m ≥ 2.
200
(b) Universal 10
9 law for every h ≥ 2 and all-even 179 dominance. Combining Part (a) and Theorem 2.2
179
9
∗
with the exact-Z base certificates λ2,cont < 200 and λ∗3,cont < 10
(originating in [3] and bundled and
independently verified in this paper’s artifact repository via scripts/verify h2 h3 base.py), we obtain

ch
10
>
= 1.11111 . . .
h!
9
ch
200
>
≈ 1.11732
h!
179

for every integer h ≥ 2,

(9)

for every even integer h ≥ 2,

(10)

strictly improving Gang Yu [15] across every single order h ≥ 2.
Remark 1.2 (Independence and self-contained verification). Part (a) of Theorem 1.1 is 100% standalone:
every bound (1)–(8) is proved purely from the zero-branch certificates constructed in this paper, and the
3


two zero-OBBT world-record certificates (2) and lim inf h→∞ ch /h! > 10/9 are printed completely verbatim in
Appendix A so they can be checked directly from the manuscript without running any software. For Part (b),
the base h = 2 and h = 3 exact-Z certificates from [3] are included directly in this repository’s certificates/
directory and verified from scratch by scripts/verify h2 h3 base.py in the same CI pipeline, ensuring full
self-contained auditability; by Theorem 2.2, h = 2 covers all even h ≥ 2 and h = 3 covers all multiples of 3
(notably h = 9), leaving only the four primes h ∈ {5, 7, 11, 13} below 15.

2

Discrete-to-Continuum Bridge and Multiplicative Monotonicity

For each integer h ≥ 2, let P([0, 1]) denote the space of Borel probability measures on [0, 1], and let m[0,1]
denote Lebesgue measure restricted to [0, 1]. Define the continuum maximal covering density
n
o
λ∗h,cont := sup λ ∈ (0, 1] : ∃ µ ∈ P([0, 1]) such that µ∗h ≥ λ m[0,1] ,
(11)
where µ∗h ≥ λ m[0,1] means µ∗h (B) ≥ λ m[0,1] (B) for every Borel set B ⊆ [0, 1], equivalently µ∗h = λ m[0,1] + ν
for a nonnegative Borel excess measure ν on [0, h] of total mass ν([0, h]) = 1 − λ.
Proposition 2.1 (Discrete-to-Continuum Bridge). For every integer h ≥ 2,
ch
1
.
≥ ∗
h!
λh,cont
Proof. Let Aj ⊂ Z≥0 be a sequence of finite h-bases of cardinalities kj = |Aj | → ∞ covering {0, 1, . . . , Nj }
with kjh /Nj → ch . Without loss of generality, truncate Aj to A′j := Aj ∩ [0, Nj ] (elements exceeding Nj cannot
contribute to sums in [0, Nj ] since Aj ⊂ Z≥0 ); thus |A′j | ≤ kj and hA′j ⊇ {0, . . . , Nj }. Define the discrete
P
probability measure µj := |A′j |−1 a∈A′ δa/Nj ∈ P([0, 1]).
j

For every integer m ∈ {0, 1, . . . , Nj }, the representation count rh (m) := |{(a1 , . . . , ah ) ∈ (A′j )h : a1 +
· · · + ah = m}| satisfies rh (m) ≥ 1, and more sharply, every m ∈ {0, . . . , Nj } has at least one unordered
representation {a1 , . . . , ah }. Let Dj ⊂ {0, . . . , Nj } be the set of integers whose only representations in hA′j
have a repeated summand. Any
with at least two equal entries is determined by at most h − 1
 ordered h-tuple

elements of A′j , so |Dj | ≤ h2 |A′j |h−1 ≤ h2 kjh−1 = oh (Nj ) (since Nj ≍h kjh ). For every m ∈ {0, . . . , Nj } \ Dj ,
all h summands in its representation are distinct, so its h! permutations yield rh (m) ≥ h!.
Hence for every open interval (u, v) ⊆ [0, 1],

X

1
h! 
µ∗h
(u, v) = ′ h
rh (m) ≥ h (v − u)Nj − |Dj | − 2 .
j
|Aj |
kj
uN <m<vN
j

j

By Prokhorov’s theorem on the compact metric space [0, 1], pass to a subsequence along which µj ⇒ µ ∈
∗h
P([0, 1]) weakly; then µ∗h
weakly on [0, h]. For every closed interval [u, v] ⊆ [0, 1], the Portmanteau
j ⇒µ
theorem yields
h!Nj
h!
µ∗h ([u, v]) ≥ lim sup µ∗h
(v − u) = (v − u).
j ([u, v]) ≥ lim
h
j→∞ k
ch
j→∞
j
By outer regularity of Borel measures, µ∗h ≥ (h!/ch ) m[0,1] , whence h!/ch ≤ λ∗h,cont .
Theorem 2.2 (Multiplicative Monotonicity). For all integers a, b ≥ 1,
λ∗ab,cont ≤ λ∗b,cont .
Consequently, if d | h with d ≥ 2, then ch /h! ≥ 1/λ∗d,cont .
Proof. Let µ ∈ P([0, 1]) satisfy µ∗(ab) ≥ λ m[0,1] for some λ > 0. Consider the nonnegative measure σ := µ∗a ,
supported on [0, a], and let σ1 := σ|[0,1] be its restriction to [0, 1], with total mass p := σ([0, 1]) ∈ [0, 1].
Because σ is supported on [0, ∞), any b-tuple (x1 , . . . , xb ) ∈ [0, ∞)b whose sum lies in [0, 1] must satisfy
xi ∈ [0, 1] for every i = 1, . . . , b. Therefore, on [0, 1],
σ1∗b [0,1] = σ ∗b [0,1] = µ∗(ab) [0,1] ≥ λ m[0,1] .
In particular, pb = σ1∗b ([0, b]) ≥ σ1∗b ([0, 1]) ≥ λ > 0, so p ∈ (0, 1]. Define the renormalized probability measure
µ̃ := p−1 σ1 ∈ P([0, 1]). Then
µ̃∗b [0,1] = p−b σ1∗b [0,1] ≥

λ
m[0,1] ≥ λ m[0,1] ,
pb

since 0 < p ≤ 1 implies pb ≤ 1. Thus λ ≤ λ∗b,cont . Taking the supremum over all feasible λ gives
λ∗ab,cont ≤ λ∗b,cont .
4


3

Infinitely Divisible Subordinator Limit and Exact Zero-Drift

To study the large-h regime h → ∞ cleanly, we pass from the probability measure µh ∈ P([0, 1]) to its
Lévy-renormalized finite measure
dηh (x) := hx dµh (x)
on [0, 1].
(12)
Every finite Borel measure η on [0, 1] Rdefines a nonnegative drift a := η({0}) ≥ 0 and a Lévy measure
dνL (x) := x−1 dη(x) on (0, 1] satisfying (0,1] x dνL (x) = η((0, 1]) < ∞, hence uniquely generates an infinitely
divisible subordinator Y on [0, ∞) with Laplace exponent
Z
Z
1 − ewx
dη(x)
Φη (w) :=
dη(x) = −aw +
,
w ∈ C,
(13)
(1 − ewx )
x
x
[0,1]
(0,1]
and Laplace–Fourier transform E[ewY ] = exp(−Φη (w)) (with the continuous extension (1 − ewx )/x|x=0 = −w).
Define the subordinator maximal covering density
n
o
λ∗∞,cont := sup λ ∈ (0, 1] : ∃ finite Borel measure η ≥ 0 on [0, 1] with Law(Yη ) ≥ λ m[0,1] .
Theorem 3.1 (Subordinator Limit and Exact Zero-Drift).
(a) Exact zero drift. Every subordinator Yη with Law(Yη ) ≥ λ m[0,1] for some λ > 0 has drift a = η({0}) = 0.
(b) Compactness and exact limit. The limit limh→∞ λ∗h,cont exists and equals λ∗∞,cont . Moreover, for any
R1
sequence µh ∈ P([0, 1]) with µ∗h
h ≥ λh m[0,1] and λh → λ > 0, the total mass ηh ([0, 1]) = h 0 x dµh (x)
is uniformly bounded, and every weak subsequential limit η of {ηh } on [0, 1] satisfies η({0}) = 0 and
Law(Yη ) ≥ λ m[0,1] .
Proof. Part (a). Suppose Law(Yη ) = λ m[0,1] + ν with λ > 0 and ν ≥ 0 supported on [0, ∞). For every real
s > 0, evaluating Laplace transforms at w = −s gives
Z


1 − e−sx
1 − e−s
1 − e−s
e−as ≥ exp − as −
dη(x) = E[e−sYη ] = λ
+ Lν(−s) ≥ λ
.
x
s
s
(0,1]

s
Taking logarithms and dividing by s yields a ≤ 1s ln λ(1−e
→ 0 as s → ∞, hence a = 0. (Probabilistically,
−s )
drift a > 0 implies P(Yη < a) = 0, contradicting λ m[0,1] ([0, a)) = λa > 0.)
Part (b). First we prove λ∗h,cont ≥ λ∗∞,cont for every integer h ≥ 1 (and hence lim inf h→∞ λ∗h,cont ≥ λ∗∞,cont ).
Let Yη be any subordinator with Law(Yη ) ≥ λ m[0,1] and a = 0. By infinite divisibility, for every integer h ≥ 1
there exists a probability distribution µ̃h on [0, ∞) such that µ̃∗h
h = Law(Yη ). Restricting µ̃h to [0, 1] with
total mass ph := µ̃h ([0, 1]) ∈ (0, 1] and setting µh := p−1
µ̃
|
∈
P([0, 1]), the exact restriction argument of
h
[0,1]
h
−h
∗
Theorem 2.2 yields µ∗h
|
=
p
Law(Y
)|
≥
λ
m
.
Thus
λ
η [0,1]
[0,1]
h [0,1]
h,cont ≥ λ, and taking the supremum over λ
h
gives λ∗h,cont ≥ λ∗∞,cont for every h ≥ 1.
Conversely, we prove lim suph→∞ λ∗h,cont ≤ λ∗∞,cont and subsequential convergence. Let µh ∈ P([0, 1])
satisfy µ∗h
h = λh m[0,1] + νh with λh → λ > 0. Evaluating at w = −1 gives
Z
h

h
1 1 1 − e−x
ch (−1) = λh (1 − e−1 ) + Lνh (−1) ≥ λh (1 − e−1 ).
1−
dηh (x) = µ
h 0
x
Since (1 − u/h)h ≤ e−u for u ∈ [0, h] and (1 − e−x )/x ≥ 1 − e−1 for all x ∈ [0, 1], we obtain the uniform
total-mass bound
Z 1
1
1 − e−x
− ln(λh (1 − e−1 ))
ηh ([0, 1]) ≤
dηh (x) ≤
= Oλ (1).
(14)
−1
1−e
x
1 − e−1
0
By Prokhorov’s theorem on the compact interval [0, 1], every subsequence of {ηh } has a further subsequence
converging weakly to a finite nonnegative Borel measure η on [0, 1]. For every fixed s > 0, the function
R1
R1
gs (x) := (1 − e−sx )/x is continuous on [0, 1] (with gs (0) = s), so Φηh (−s) = 0 gs dηh → 0 gs dη = Φη (−s).
Since Φηh (−s) is bounded for fixed s,
h 
Φη (−s) h h→∞
µ
ch (−s) = 1 − h
−−−−→ exp(−Φη (−s)) = E[e−sYη ].
h
By Lévy’s continuity theorem for Laplace transforms on [0, ∞), µ∗h
h ⇒ Law(Yη ) weakly. For every closed
interval [u, v] ⊆ [0, 1], the Portmanteau theorem gives Law(Yη )([u, v]) ≥ lim sup µ∗h
h ([u, v]) ≥ λ(v − u), so
Law(Yη ) ≥ λ m[0,1] and η({0}) = 0 by Part (a). Thus λ ≤ λ∗∞,cont , completing the proof that limh→∞ λ∗h,cont =
λ∗∞,cont .
5


Remark 3.2 (Universal Subordinator Monotonicity). The proof of Part (b) actually establishes the remarkably
clean global inequality λ∗h,cont ≥ λ∗∞,cont for every integer h ≥ 1 (since the h-th convolution root of an infinitely
divisible subordinator, restricted to [0, 1] and renormalized, gives an admissible h-basis measure with at least
the same covering density!).

4

Continuum Ceiling at eγ , Non-Vanishing Berry–Esseen Ratio,
and the Dickman Limit

In [4], Faust and Tait proposed a Berry–Esseen normal approximation to√the h-fold sum Sh = X1 + · · · + Xh
of i.i.d. draws Xi ∼ µh , targeting a large-h lower bound ch /h! ≥ ( 12 − ϵ) 2πe ≈ 2.06637 before withdrawing
the preprint. Without making any claim about the internal technical gap in that withdrawn draft, we prove
an unconditional structural barrier for all methods factoring through the continuum relaxation µ∗h ≥ λ m[0,1] :
√
the target 12 2πe exceeds the exact continuum upper ceiling Γ(1 + 1/h)−h < eγ ≈ 1.78107 for every h ≥ 2,
and the explicit family
√ Beta(1/h, 1) achieving this ceiling exhibits a non-vanishing Berry–Esseen Lyapunov
ratio converging to 2 2/3.
Theorem 4.1 (Beta(1/h, 1) Upper Barrier and Non-Vanishing Berry–Esseen Ratio). For every integer
h ≥ 2, let X1 , . . . , Xh be i.i.d. random variables on [0, 1] with law µh = Beta(1/h, 1), i.e. probability density
ph (x) = h1 x1/h−1 on (0, 1], and let Sh = X1 + · · · + Xh . Then:
(a) Exact flat density on [0, 1]. The h-fold convolution Sh has constant probability density on (0, 1] equal
to

1 h
pSh (y) = Γ 1 +
for all y ∈ (0, 1].
h
Consequently, for every integer h ≥ 2,

1 h
> e−γ ≈ 0.56145948,
λ∗h,cont ≥ Γ 1 +
h
(15)

1
1 −h
1√
2πe ≈ 2.0663657.
≤Γ 1+
< eγ ≈ 1.7810724 <
∗
λh,cont
h
2
1
(b) Exact Berry–Esseen obstruction. Writing µ1 = E[Xh ] = h+1
, the exact variance and third central
moment are

Var(Xh ) =

h2
,
(h + 1)2 (2h + 1)


E (Xh − µ1 )3 =

2h3 (h − 1)
.
(h + 1)3 (2h + 1)(3h + 1)

Hence the Berry–Esseen Lyapunov ratio satisfies the exact lower bound


E|Xh − µ1 |3
√
Var(Xh )3/2 h

2
≥

E[(Xh − µ1 )3 ]
h Var(Xh )3

2

4(h − 1)2 (2h + 1)
8
=
−→
=
2
h(3h + 1)
9

√ !2
2 2
3

(h → ∞),

(16)
with exact deficit 8h(3h + 1)2 − 36(h − 1)2 (2h + 1) = 156h2 + 8h − 36 > 0 and uniform lower bounds
10
≥ 49
for all h ≥ 2 and ≥ 23 for all h ≥ 10. In particular, the Berry–Esseen error term never vanishes
√
(ρ3 (h) → 2 3 2 ≈ 0.94281 = Θ(1)).
(c) Non-Gaussian Dickman subordinator limit. Under the Lévy renormalization (12), dηh (x) =
hx · h1 x1/h−1 dx = x1/h dx ⇒ dx on [0, 1], so Sh converges in distribution to the Dickman subordinator
YDickman with Lévy measure x−1 dx on (0, 1], Laplace transform E[e−sYDickman ] = exp(− Ein(s)), and
constant density e−γ on (0, 1].
Proof. Part (a). For any y ∈ (0, 1], the simplex {x ∈ (0, 1]h : x1 +· · ·+xh = y} is identical to the unconstrained
h
simplex
P {x ∈ R>0 : x1 + · · · + xh = y}. By the Dirichlet integral formula with parameters α1 = · · · = αh = 1/h
(so
αi = 1),
Z
pSh (y) =

h
1/h−1
Y
x

x1 +···+xh =y
i=1
xi >0

i

h

dσ(x) =


1 h
1 Γ(1/h)h 1−1
y
=
Γ
1
+
,
hh Γ(1)
h

using h1 Γ(1/h) = Γ(1 + 1/h). Moreover, by Gauss’s product / strict convexity of ln Γ(1 + t) on [0, 1] (whose
derivative at t = 0 is ψ(1) = −γ and ψ ′ (t) > 0), ln Γ(1 + 1/h) > −γ/h for every h ≥ 1, so Γ(1 + 1/h)h > e−γ
and Γ(1 + 1/h)h → e−γ as h → ∞.
6


(b) Convergence to non-Gaussian Dickman law

h

0.8
0.6
|X − μ |
Exact Lyapunov ratio Var(X
) √h

0.4

h

h

h

3

3/2

1)√ 2h + 1
Signed lower bound 2(h√−h (3h
+ 1)

0.2
0.0

Dickman subordinator (h = ∞, flat e−γ on [0, 1])
Beta(1/2, 1)*2 (h = 2)
Beta(1/5, 1)*5 (h = 5)
Beta(1/20, 1)*20 (h = 20)

0.8

1.0

Probability density pS (y)

Berry–Esseen Lyapunov ratio

(a) Non-vanishing Berry–Esseen obstruction

Exact limit 2√32 ≈ 0.94281 ≠ 0
Gaussian O(h −1/2) decay (fails!)

25

50

75

100

Order h

125

150

175

0.7
0.6
0.5
0.4
0.3
0.2
0.1
0.0

200

0.0

0.5

1.0

1.5

Sum y ∈ [0, 3]

2.0

2.5

3.0

Figure 2: Continuum Ceiling and Non-Vanishing Berry–Esseen Ratio. (a) Exact Berry–Esseen Lyapunov
ratio ρ3 (h) and its algebraically certified signed lower bound for Beta(1/h, 1), ascending monotonically
√
2 2
to 3 ≈ 0.94281 = Θ(1) instead of decaying as O(h−1/2 ). (b) Convolution densities pSh (y) for h = 2, 5, 20
converging to the flat-topped, asymmetric Dickman subordinator density e−γ ρDickman (y).
Part (b). For Xh ∼ Beta(1/h, 1), the raw moments are E[Xhm ] = h1
Var(Xh ) =

R1
0

1
. Therefore:
xm+1/h−1 dx = mh+1

1
(h + 1)2 − (2h + 1)
h2
1
−
=
=
,
2
2
2h + 1 (h + 1)
(h + 1) (2h + 1)
(h + 1)2 (2h + 1)

and
1
3
2
−
+
3h + 1 (h + 1)(2h + 1) (h + 1)3
2h3 (h − 1)
(h + 1)3 (2h + 1) − 3(h + 1)2 (3h + 1) + 2(2h + 1)(3h + 1)
=
.
=
3
(h + 1) (2h + 1)(3h + 1)
(h + 1)3 (2h + 1)(3h + 1)


E (Xh − µ1 )3 =

Since E|Xh − µ1 |3 ≥ |E[(Xh − µ1 )3 ]|, squaring and dividing by h Var(Xh )3 = h7 /((h + 1)6 (2h + 1)3 ) cancels
h6 (h + 1)6 (2h + 1)2 identically and yields (16). Both exact identities and the uniform lower bounds ≥
10/49 (h ≥ 2) and ≥ 2/3 (h ≥ 10) are formally verified in Lean 4 (beta third central moment identity,
beta lyapunov sq ge 10 49, beta lyapunov sq ge 2 3).
Part (c). Immediately dηh (x) = x1/h dx ⇒ dx weakly on [0, 1], so by Theorem 3.1(b) the limit YDickman
R1
−sx
has Laplace exponent Φ(s) = 0 1−ex dx = Ein(s), whose law is the Dickman distribution with constant
density e−γ on (0, 1] [1].
Remark 4.2 (Consequence for Future Lower-Bound Methods). Theorem 4.1 shows that any lower-bound proof
that relies solely on the continuum relaxation µ∗h ≥ λ m[0,1] cannot exceed eγ ≈ 1.78107 for large h (and
indeed cannot exceed Γ(1 + 1/h)−h for any finite h). Surpassing eγ for discrete finite h-bases would require
genuinely arithmetic obstructions (such as modular or Freiman-type structure) that distinguish discrete
sumsets from continuous convolutions.

5

Exact Volterra–Ein(α) Classification of Compound-Poisson Subordinators

Since Theorem 4.1 achieves λ∗∞,cont ≥ e−γ ≈ 0.56146 via the infinite-activity Dickman subordinator
R1
( 0 x−1 dx = ∞), it is natural to ask whether
a finite-activity (compound-Poisson) subordinator—whose Lévy
R
measure has finite total jump rate L = (0,1] dνL < ∞ and nonzero atom p0 = P(Y = 0) = e−L > 0—can
surpass e−γ . We prove a complete, closed-form negative answer via Volterra renewal duality.
Theorem 5.1 (Volterra–Ein(α) Classification). Let Y be a compound-Poisson subordinator with zero drift
and Lévy measure dνL (x) = fJ (x) dx on (0, 1] having continuous jump density fJ and finite total jump rate

7


R1
L = 0 fJ (x) dx < ∞, so that p0 := P(Y = 0) = e−L > 0. Then Law(Y ) has constant density c > 0 on (0, 1]
if and only if, setting α := c/p0 > 0:
Z α
1 − e−t
1 − e−αx
fJ (x) =
(x ∈ (0, 1]),
L(α) = Ein(α) :=
dt = γ + ln α + E1 (α),
(17)
x
t
0
and the resulting covering density is given in closed form by

c(α) = α e− Ein(α) = exp − γ − E1 (α) < e−γ ,

(18)
R ∞ −1 −t
where E1 (α) = α t e dt > 0 is the exponential integral. Moreover, c(α) is strictly increasing on (0, ∞)
with derivative
dc
e−α
=
c(α) > 0,
lim c(α) = e−γ .
α→∞
dα
α
Proof. Write the law of Y on [0, 1] as p0 δ0 + p(x) dx. Differentiating the Laplace identity E[e−sY ] =
R1
exp(− 0 (1 − e−sx )fJ (x) dx) with respect to s gives
Z 1

d
−sY
−sY
− E[e
] = E[Y e
]=
xfJ (x)e−sx dx E[e−sY ].
ds
0
Inverting the Laplace transform on (0, 1] yields the exact Volterra renewal identity (Steutel–van Harn equation)
Z x
x p(x) = p0 xfJ (x) +
tfJ (t) p(x − t) dt
for all x ∈ (0, 1].
(19)
0

Substituting p(x) ≡ c on (0, 1] and setting g(x) := xfJ (x) gives the linear Volterra integral equation of the
second kind
Z x
Z x
cx = p0 g(x) + c
g(t) dt
⇐⇒
g(x) + α
g(t) dt = αx
(α = c/p0 ).
0

0

Differentiating with respect to x yields the first-order ODE g ′ (x) + αg(x) = α with initial value g(0) = 0,
whose unique solution is g(x) = 1 − e−αx . Hence fJ (x) = (1 − e−αx )/x is uniquely determined! Integrating
over [0, 1] gives the total jump rate
Z 1
Z α
1 − e−αx
1 − e−t
L(α) =
dx =
dt = Ein(α) = γ + ln α + E1 (α),
x
t
0
0
using the classical identity Ein(α) = γ + ln α + E1 (α) [12]. Since p0 = e−L(α) and c = αp0 , we obtain
c(α) = α exp(−γ − ln α − E1 (α)) = exp(−γ − E1 (α)) < e−γ .
Finally, E1′ (α) = −e−α /α yields dc/dα = (e−α /α)c(α) > 0, and E1 (α) → 0 as α → ∞ yields limα→∞ c(α) =
e−γ .

6

Monotone All-(h ≥ H) Envelope and Zero-Branch Duality

We now construct the exact dual certification machinery behind Theorem 1.1. We employ two complementary
coordinate systems:
R1
1. Smooth µ-coordinates for the four small primes h ∈ {5, 7, 11, 13} ( 0 dµ = 1, zero 1/x singularity, exact
rotated 3-frequency Taylor–binomial linearization of z 7→ z h ).
2. Lévy-renormalized ηh -coordinates dηh (x) = hx dµh (x) for the monotone all-(h ≥ H) tail family
(H ∈ {15, 25, 50, 60, 100, 250}) and the subordinator limit H = ∞.

6.1

The Five Exact All-(h ≥ H) Envelope Inequalities

For H ∈ N≥2 ∪ {∞} and r ∈ (0, 1], define the strictly decreasing convex function
(
(
H(1 − r1/H ) if H < ∞,
−r1/H−1 if H < ∞,
′
fH (r) :=
fH
(r) =
− ln r
if H = ∞,
−1/r
if H = ∞.

(20)

R1
For any w = −s + iθ ∈ C, write D(w) := 0 ewy dy = (ew − 1)/w, and let Kη (w, x) := (1 − ewx )/x (with
Kη (w, 0) = −w) and Kη,pos (s, x) := (esx − 1)/x (with Kη,pos (s, 0) = s).
8


Lévy jump density fJ(x) = (1 − e−αx)/x

Uniform covering density c(α)

(a) Exact Volterra–Ein(α) covering curve
0.6
0.5
0.4
0.3
0.2
Exact c(α) = exp(−γ − E1(α))
Numerical Volterra check (N = 400)
Dickman asymptote e−γ ≈ 0.56146

0.1
0.0

0

2

4

6

8

10

12

14

Ratio parameter α = c/p0

16

(b) Compound-Poisson jump densities

16

α=1
α=3
α = 10
α = 40

14
12

Dickman limit 1/x (α → ∞)

10
8
6
4
2
0

0.0

0.2

0.4

0.6

Jump size x ∈ (0, 1]

0.8

1.0

Figure 3: Exact Volterra–Ein(α) Compound-Poisson Classification. (a) Closed-form flat covering
density c(α) = exp(−γ − E1 (α)) ascending strictly to the Dickman asymptote e−γ ≈ 0.56146, overlaid with
direct N = 400 numerical Volterra checks (matching to 10−6 ). (b) Jump densities fJ (x) = (1 − e−αx )/x
approaching the infinite-activity Dickman Lévy density 1/x as α → ∞.
Theorem 6.1 (Monotone All-(h ≥ H) Envelope). Fix H ∈ N≥2 ∪ {∞}, λ ∈ (0, 1), and truncation height
Ycap > 0. Suppose either h ∈ N satisfies h ≥ H and µh ∈ P([0, 1]) satisfies µ∗h
h = λ m[0,1] +Rν (setting η := ηh ),
or h = H = ∞ and Yη is a zero-drift subordinator with Law(Yη ) = λ m[0,1] +ν. Let Φ(w) := [0,1] Kη (w, x) dη(x)
R
and Φpos (s) := [0,1] Kη,pos (s, x) dη(x). Then the pair (η, ν) satisfies ALL five of the following h-independent
inequalities simultaneously:
(i) Mean inequality:
Z
−

Z
dη(x) +

[0,1]

λ
min(y, Ycap ) dν(y) ≤ − .
2
[0,∞)

(ii) Negative-s secant upper bound (s > 0): For any certified interval [ℓ, u] containing Φ(−s), with secant
slope m− = (e−ℓ − e−u )/(u − ℓ) (or e−ℓ if u = ℓ),
Z
m− Φ(−s) +
e−sy dν(y) ≤ e−ℓ + m− ℓ − λD(−s).
[0,∞)

(iii) Negative-s and complex modulus tangent lower bounds (s ≥ 0, θ ∈ R): For s = 0 and θ =
̸ 0 with
r0 := λ|D(iθ)| + 1 − λ < 1,
− Re Φ(iθ) ≤ −fH (r0 ).
For s > 0, any θ ∈ R, and any rational anchor r0 ∈ (0, 1),
Z

′
′
− Re Φ(−s + iθ) + fH
(r0 )
e−sy dν(y) ≤ − fH (r0 ) + fH
(r0 )(λ|D(−s + iθ)| − r0 ) .
[0,∞)

(iv) Positive-s tail-crusher secant bound (s > 0): For any certified interval [ℓ, u] containing Φpos (s),
with secant slope m+ = (eu − eℓ )/(u − ℓ),
Z
−m+ Φpos (s) +
es min(y,Ycap ) dν(y) ≤ eℓ − m+ ℓ − λD(+s).
[0,∞)

(v) Reverse-aligned complex upper bound (s > 0, θ ∈ R, α ∈ R): Suppose Re Φ(w) ∈ [ℓ, u] (with
w = −s+iθ) and, when H < ∞, | Im Φ(w)| ≤ V . Set MH := 1 if H = ∞ and MH := exp (u2 +V 2 )/(2H)
if H < ∞, and m− := (e−ℓ − e−u )/(u − ℓ). Then
Z

MH m− Re Φ(w) +
e−sy cos(θy − α) dν(y) ≤ MH (e−ℓ + m− ℓ) − λ Re e−iα D(w) .
[0,∞)

9


R1
R∞
R∞
Proof. (i) Taking first moments gives 0 dη = E[Sh ] = λ2 + 0 y dν(y) ≥ λ2 + 0 min(y, Ycap ) dν(y).
(ii) For finite h, µ
ch (−s) = 1 − Φ(−s)/h ≥ 0, so by 1 − t ≤ e−t we have
h
λD(−s) + Lν(−s) = 1 − Φ(−s)/h ≤ e−Φ(−s) ,
which holds with equality at h = ∞! By convexity of t 7→ e−t on [ℓ, u], e−Φ(−s) ≤ e−ℓ − m− (Φ(−s) − ℓ),
yielding (ii) with zero 1/h loss.
(iii) For finite h and w = −s + iθ, writing Z(w) := µ
ch (w)h = λD(w) + Lν(w), the triangle inequality gives
1−

1/h
Re Φ(w)
= Re µ
ch (w) ≤ |c
µh (w)| = |Z(w)|1/h ≤ λ|D(w)| + Lν(−s)
.
h

Rearranging gives Re Φ(w) ≥ fh (λ|D(w)| + Lν(−s)). Crucially, fh (r) = h(1 − r1/h ) is monotonically increasing
in h for every r ∈ (0, 1] (formally verified in Lean 4 as f h monotone all h: setting u = r1/(Hh) ∈ (0, 1],
H(1 − uh ) ≤ h(1 − uH ) follows by induction from weighted AM–GM), with limh→∞ fh (r) = − ln r = f∞ (r)
(where Re Φ(w) = − ln |Z(w)| ≥ − ln(λ|D(w)| + Lν(−s)) holds directly). Thus Re Φ(w) ≥ fH (λ|D(w)| +
Lν(−s)) for all h ≥ H. For s = 0, Lν(0) = 1 − λ gives the constant bound; for s > 0, convexity of fH on
′
(0, 1] implies fH (r) ≥ fH (r0 ) + fH
(r0 )(r − r0 ) for every r0 ∈ (0, 1).
(iv) For finite h, µ
ch (+s) = 1 + Φpos (s)/h, and by (1 + t/h)h ≤ et (termwise falling-factorial dominance
fallingPow le pow in Lean 4),
Z ∞
h
λD(+s) +
es min(y,Ycap ) dν(y) ≤ λD(+s) + Lν(+s) = 1 + Φpos (s)/h ≤ eΦpos (s) ,
0

holding with equality for h = ∞ (since ν is supported on [0, ∞) and es min(y,Ycap ) ≤ esy ). Convexity of t 7→ et
on [ℓ, u] gives the secant upper bound eΦpos (s) ≤ eℓ + m+ (Φpos (s) − ℓ) with zero 1/h loss.
(v) Let u0 := Re Φ(w) ∈ [ℓ, u] and v0 := Im Φ(w) (|v0 | ≤ V ). For finite h, µ
ch (w) = 1 − (u0 + iv0 )/h, so by
complex modulus sq identity and 1 + ξ ≤ eξ ,

 2u
2u0
u0 2  v0 2
u2 + v 2
u2 + v 2 
0
+
=1−
|c
µh (w)|2 = 1 −
+ 0 2 0 ≤ exp −
+ 0 2 0 .
h
h
h
h
h
h
Raising to the power h/2 gives
Z ∞

u2 + v02 
λ Re(e−iα D(w)) +
e−sy cos(θy − α) dν(y) = Re(e−iα Z(w)) ≤ |Z(w)| = |c
µh (w)|h ≤ exp − u0 + 0
.
2h
0
Since h ≥ H implies (u20 + v02 )/(2h) ≤ (u2 + V 2 )/(2H) (reverse aligned error monotone in Lean 4), we
obtain Re(e−iα Z(w)) ≤ MH e−u0 , which holds with M∞ = 1 at h = ∞. Applying the secant upper bound on
e−u0 over [ℓ, u] yields (v).

6.2

Exact Unbounded Tail Floor on [Ycap , ∞) and Local Peano–Hermite M2
Bounds

R
R
Every inequality row i in Theorem 6.1 has the linear form [0,1] Aη,i (x) dη(x) + [0,∞) Aν,i (y) dν(y) ≤ bi .
Crucially, for every row type i, the ν-kernel Aν,i (y) admits an exact, closed-form universal lower bound τitail
valid over the entire unbounded half-line y ∈ [Ycap , ∞):
Row type
inf y≥Ycap Aν,i (y) ≥ τitail

Mean (i)
Ycap

Neg-sec (ii)

Neg-tan / Mod (iii)

Pos-sec (iv)

Rev-sec (v)

Box rows

0

′ (r ) e−sYcap
fH
0

esYcap

−e−sYcap

0

Consequently, for any nonnegative dual vector u ≥ 0 and equality multiplier γν ∈ R (on
single exact integer inequality
X
γν +
ui τitail ≥ 0

R

dν = 1 − λ), the
(21)

i

P
rigorously certifies Ψν (y)P:= γν + i ui Aν,i (y) ≥ 0 over the entire uncountable half-line [Ycap , ∞)!
To certify Ψη (x) := i ui Aη,i (x) ≥ 0 over the uncountable continuum [0, 1] (including x = 0, with zero
discontinuous Dirac multiplier at x = 0) and Ψν (y) ≥ 0 over [0, Ycap ], we use the Peano–Hermite secant
remainder bound: on any subinterval [a, b] with supt∈[a,b] |Ψ′′ (t)| ≤ M2 ([a, b]),
 (b − a)2
min Ψ(t) ≥ min Ψ(a), Ψ(b) −
M2 ([a, b]).
8
t∈[a,b]

(22)

Even for large Laplace parameters s ∈ [60, 120], the η-kernels admit a sharp local second-derivative bound:
10


Lemma
√ 6.2 (Exact Local Curvature Bound for Lévy Kernels). For every s ≥ 0, θ ∈ R, and x > 0, let
R := s2 + θ2 and gs,θ (x) := (1 − e(−s+iθ)x )/x. Then
 3

R
|θ|3
2R3
′′
′′
|gs,θ (x)| ≤ min
(s
>
0),
|g
(x)|
≤
,
,
0,θ
3 (sx)3
3
3

and for ps (x) := (esx − 1)/x (s > 0), 0 ≤ p′′s (x) ≤ s3 esx .
R1
Proof. Write gs,θ (x) = (s − iθ) 0 e(−s+iθ)tx dt. Differentiating twice under the integral sign yields
′′
gs,θ
(x) = −(s − iθ)3

Z 1

t2 e(−s+iθ)tx dt,

0

R1
R1
′′
whence |gs,θ
(x)| ≤ R3 0 t2 e−sxt dt. Bounding e−sxt ≤ 1 gives 0 t2 dt = 13 , while extending the integral to
R∞
R1
[0, ∞) for sx > 0 gives 0 t2 e−sxt dt = Γ(3)/(sx)3 = 2/(sx)3 . The bound for ps (x) = s 0 esxt dt follows
identically from esxt ≤ esx .
′′
In particular, when θ = 0, |gs,0
(x)| ≤ min(s3 /3, 2/x3 ) decays independently of s away from x = 0, allowing
adaptive pure-integer bisection on [0, 1] to certify s = 120 in seconds!

6.3

Smooth µ-Coordinate Formulation for Small Primes h ∈ {5, 7, 11, 13}

For the four small primes h ∈ {5, 7, 11, 13}, working directly in probability-measure coordinates (µ, ν) on
[0, 1] × [0, h] eliminates the 1/x kernel altogether and exploits exact h-th power convexity plus rotated
3-frequency Taylor–binomial linearization at w ∈ {−1 + iπ, −1 + 2iπ, −2 + 2iπ}: rotating µ̂(w) by e−iα/h
(where α ≈ arg D(w) is quantized to Z/106 ), inside an OBBT-certified complex box z ∈ [u− , u+ ] × [v− , v+ ]
centered at z0 of radius ρ, the binomial theorem yields the exact complex linearization error
z h − z0h − hz0h−1 (z − z0 ) ≤

h  
X
h
j=2

j

|z0 |h−j ρj = (|z0 | + ρ)h − |z0 |h − h|z0 |h−1 ρ.

(23)

Combining this with exact tangents/secants of z 7→ z h at s ∈ {0.5, 1.5, 3, 6, 12}, positive-s secants at
s ∈ {0.3, 0.7}, and s = 0 Fourier modulus cuts yields zero-branch refutations of λ = 9/10 in just 1–3 OBBT
rounds for all four primes h ∈ {5, 7, 11, 13}.

7

Exact-Z Verification, Lean 4 Formalization, and Adversarial
Audit

Following a strict Certificate-First methodology, all certificates are generated in floating point via HiGHS (with
semi-infinite cutting-plane Farkas extraction and pointwise Peano–Hermite lifting) and then independently
verified from scratch without trusting any floating-point value from the certificate JSON.

7.1

Standalone Zero-Float Pure-Integer Verifier (AST AUDIT: 0/0/0)

Our standalone verifier scripts/verify all h exact.py executes an AST self-audit at startup confirming
0 float literals, 0 true-division operators /, and 0 imports of math, numpy, scipy, decimal, or fractions.
Every transcendental evaluation (exp, ln, cos, sin), integer h-th root, interval product, row right-hand side,
initial analytical box bound, OBBT dual step, tail floor (21), and final Farkas refutation is computed in
arbitrary-precision Python int interval arithmetic at scale S = 1018 (with S2 = 1024 internal guard precision
and cancellation-free Taylor series for Kη near x = 0). Crucially, for tail certificates, all reverse-aligned
upper/imaginary bounds urev,hi , vrev,lo , vrev,hi are excluded on round 0 until explicitly certified by a verified
OBBT dual proof—zero ad-hoc initial boxes ever enter any dual.

7.2

Standalone Init-Only Lean 4.36.0 Formalization and Adversarial Suite

The standalone Lean 4.36.0 module lean/AllHAdditiveBasesSubordinator.lean (zero Mathlib imports,
compiled under -DwarningAsError=true) formally proves 39 theorems covering:
 Choice-free exact rational arithmetic (Q) and multiplicative monotonicity (multiplicative density
boost);

11


Table 1: Complete Exact-Z Certificate Audit (Scale S = 1018 , AST AUDIT: 0/0/0). All 13 new
zero-branch certificates (4 smooth-µ, 7 monotone Lévy-η, and 2 zero-OBBT certificates printed verbatim in
Appendix A) plus the 3 bundled base h ∈ {2, 3} certificates (16 total) pass exact pure-integer verification over
[0, 1] × [0, ∞) with strict continuum positivity and negative Farkas objective (< 0).
Certificate file

Regime

cert zero obbt h20 10 11.json All h ≥ 20
cert zero obbt hinf 9 10.json h → ∞

Bound ch /h! >

Yu (2015) Rds OBBT Br. Farkas obj (S = 1018 )

Size

11/10 = 1.10000
10/9 ≈ 1.11111

1.09051
1.09051

0
0

0
0

0
0

−4.15 × 1016
−6.62 × 1017

3.5 KB
3.5 KB
19 KB
13 KB
7 KB
7 KB

cert h5 9 10.json
cert h7 9 10.json
cert h11 9 10.json
cert h13 9 10.json

h=5
h=7
h = 11
h = 13

10/9 ≈ 1.11111
10/9 ≈ 1.11111
10/9 ≈ 1.11111
10/9 ≈ 1.11111

1.08566
1.08767
1.0888
1.0892

3
2
1
1

57
37
21
21

0
0
0
0

−2.67 × 1016
−2.02 × 1016
−7.79 × 1015
−1.89 × 1016

cert tail h15 9 10.json
cert tail h25 8 9.json
cert tail h50 22 25.json
cert tail h60 7 8.json
cert tail h100 87 100.json
cert tail h250 43 50.json
cert h inf 17 20.json

All h ≥ 15
All h ≥ 25
All h ≥ 50
All h ≥ 60
All h ≥ 100
All h ≥ 250
h→∞

10/9 ≈ 1.11111
9/8 = 1.12500
25/22 ≈ 1.13636
8/7 ≈ 1.14286
100/87 ≈ 1.14943
50/43 ≈ 1.16279
20/17 ≈ 1.17647

1.09051
1.09051
1.09051
1.09051
1.09051
1.09051
1.09051

5
3
2
3
3
4
4

335
197
131
200
197
265
169

0
0
0
0
0
0
0

−7.24 × 1015 112 KB
−1.49 × 1017 64 KB
−1.68 × 1017 42 KB
−5.45 × 1014 63 KB
−3.76 × 1015 62 KB
−5.93 × 1015 83 KB
−2.34 × 1015 55 KB

cert h2 exact 179 200.json†
cert h3 exact 9 10.json†

h = 2 (even) 200/179 ≈ 1.11732
h = 3 (3 | h) 10/9 ≈ 1.11111

1.09051 BnB (209 leaves)
1.07805 BnB (119 leaves)

< 0 541 KB
< 0 180 KB

†

Bundled base certs from [3] verified in-repo via verify h2 h3 base.py (plus cert h2 compact 229 250.json).

(a) Certified Lévy-measure dual Ψη(x) > 0 on [0, 1]
All h ≥ 15 (
)
Subordinator h = ∞ (λ < 17
20 )

25
20
15
10
5
0

0.0

0.2

0.4

0.6

Jump coordinate x ∈ [0, 1]

0.8

All h ≥ 15 (λ < 109 ) (tail ≥ 15.3)
Subordinator h = ∞ (λ < 17
20 ) (tail ≥ 44363.8)

40000

Dual witness Ψν(y)

Dual witness Ψη(x)

(b) Certified excess dual Ψν(y) > 0 on [0, ∞)

9
λ < 10

30000
20000
10000
0

1.0

0

2

4

6

Excess coordinate y ∈ [0, 10]

8

10

Figure 4: Certified Continuum Farkas Dual Witnesses. Final zero-branch dual functions Ψη (x) on [0, 1]
and Ψν (y) on [0, 10] reconstructed directly from the exact-Z verified certificates cert tail h15 9 10.json
(all h ≥ 15, λ < 9/10) and cert h inf 17 20.json (h = ∞, λ < 17/20). Both witnesses stay strictly positive
on the entire uncountable domain [0, 1] × [0, ∞) with certified analytical tail floors on [10, ∞).
 Exact all-(h ≥ 2) prime-and-tail coverage (all h ge 2 coverage, smallest uncovered is 17,
universal ten ninths closure);
 Exact monotonicity of the all-(h ≥ H) envelope (amgm power step, f h monotone all h, fallingPow
le pow, complex modulus sq identity, reverse aligned error monotone);
 Exact rational moment and Berry–Esseen obstruction theorems for Beta(1/h, 1) (beta variance
identity, beta third central moment identity, beta lyapunov sq exact deficit, beta lyapunov
sq ge 10 49, beta lyapunov sq ge 2 3, beta lyapunov sq lt 8 9);
 Abstract OBBT induction, Farkas refutation, Peano–Hermite secant, and unbounded tail-floor soundness (farkas refutation sound, obbt step sound, obbt chain sound, peano hermite secant nonneg,
tail floor transfer);
 Exact world-record dominance over Gang Yu (2015) across the entire ladder (record ladder strict
chain, record h inf excess ratio gt 194 pct).

Axiom inspection via lean/AuditAxioms.lean confirms that all 39/39 theorems depend solely on [propext,
Quot.sound] (with 3 pure kernel theorems depending on zero axioms), and exhibit 0 occurrences of sorryAx,
Classical.choice, Lean.ofReduceBool, or Lean.trustCompiler. We state the division of verification labor
12


explicitly: the Lean 4 module formally proves the algebraic, monotonicity, Beta(1/h, 1) moment/Lyapunov,
and abstract OBBT/Farkas/Peano–Hermite soundness theorems, while the standalone pure-integer Python
verifiers (scripts/verify all h exact.py and scripts/verify h2 h3 base.py, AST AUDIT: 0/0/0) execute the transcendental interval arithmetic and continuum positivity checks for all 16 certificates (with the
two zero-OBBT certificates additionally printed in full in Appendix A).
In addition, our 16-test adversarial suite (tests/test adversarial.py) passes 16/16 in 34.8 s, verifying:
AST zero-float compliance, 50-digit exact transcendental enclosures, 8 certificate-tampering attacks (negative
multipliers, shifted γµ /γν , illegal OBBT tightening, corrupted initial boxes, dropped active duals, and
negative controls at λ = 1/2 < e−γ below the Dickman subordinator), plus independent numerical checks of
Theorems 4.1, 5.1, 6.1, and Lemma 6.2.

8

Open Problems

Our subordinator framework isolates three sharp frontiers for future work:
1. Exact value of the subordinator constant λ∗∞,cont . We currently know e−γ ≈ 0.56146 ≤ λ∗∞,cont <
17
20
∗
γ
20 = 0.85 (so 17 < 1/λ∞,cont ≤ e ≈ 1.78107). Does the Dickman subordinator uniquely attain
∗
−γ
λ∞,cont = e ? (Theorem 5.1 proves that no flat compound-Poisson subordinator can exceed e−γ .)
2. Breaking 6/5 = 1.20 for h → ∞ via hybrid subordinator BnB. Our bound λ∗∞,cont < 17/20 uses
zero branch-and-bound splits; introducing a small complex-plane branch-and-bound tree on Φη (−s + iθ)
should push lim inf h→∞ ch /h! past 6/5 = 1.20 and toward 4/3.
3. Breaking the continuum Dickman barrier eγ for discrete h-bases. Theorem 4.1 proves that
purely continuous convolution arguments are capped at eγ ≈ 1.78107. Can discrete additive-combinatorial
structure (e.g. modular distribution or small-doubling obstructions) prove lim inf h→∞ ch /h! > eγ ?

References
[1] R. Arratia, A. D. Barbour, and S. Tavaré, Logarithmic Combinatorial Structures: A Probabilistic Approach,
EMS Monographs in Mathematics, European Mathematical Society, Zürich, 2003.
[2] T. Bloom (ed.), Erdős Problem #791 (Finite additive 2-bases), https://www.erdosproblems.com/791,
accessed December 2026.
[3] L. Eriksson, Sharp Laplace–Fourier Duality and Exact Zero-Float Bounds for Finite Additive 2-Bases
(Erdős Problem #791), Sovereign Research Archive ARR-2026-3NG9R1R2B79Y7BN2, December 2026,
https://airr.science/papers/ARR-2026-3NG9R1R2B79Y7BN2/.
[4] M. Faust and M. Tait, Asymptotic bounds for the postage stamp problem, arXiv:2507.23627v1 (July
2025; withdrawn by the authors due to a gap in the lower-bound proof).
[5] R. K. Guy, Unsolved Problems in Number Theory, 3rd ed., Problem C12 (Postage Stamp Problem),
Springer, New York, 2004.
[6] X.-D. Jia and J. Shen, Extremal bases for finite cyclic groups, SIAM J. Discrete Math. 1 (1988), 342–347.
[7] W. Klotz, Extremalbasen mit fester Elementeanzahl, J. Reine Angew. Math. 237 (1969), 194–220.
[8] J. Kohonen, An improved lower bound for finite additive 2-bases, J. Number Theory 174 (2017), 518–524.
[9] L. Moser, On the representation of 1, 2, . . . , n by sums, Acta Arith. 6 (1960), 11–13.
[10] S. Mossige, Algorithms for computing the h-range of the postage stamp problem, Math. Comp. 36 (1981),
575–582.
[11] A. Mrose, Untere Schranken für die Reichweiten von Extremalbasen fester Ordnung, Abh. Math. Sem.
Univ. Hamburg 48 (1979), 118–124.
[12] F. W. J. Olver et al. (eds.), NIST Digital Library of Mathematical Functions, Chapter 6 (Exponential,
Logarithmic, Sine, and Cosine Integrals), https://dlmf.nist.gov/6.
[13] H. Rohrbach, Ein Beitrag zur additiven Zahlentheorie, Math. Z. 42 (1937), 1–30.
[14] G. Yu, Upper bounds for finite additive 2-bases, Proc. Amer. Math. Soc. 137 (2009), 11–18.
[15] G. Yu, A new upper bound for finite additive h-bases, J. Number Theory 156 (2015), 95–104.

13


A

Complete Verbatim Zero-OBBT Continuum Certificates

To make our beating of Gang Yu’s standing bound [15] (1.09051) completely self-contained and verifiable
directly from the manuscript without executing any external software or consulting any external JSON file,
we print in full two zero-OBBT, zero-branch rational Farkas dual certificates:
11
1. Table 2 (cert zero obbt h20 10 11.json, 13 rows): proves λ∗h,cont < 10
11 and hence ch /h! > 10 =
1.10000 > 1.09051 for every h ≥ 20 (and h → ∞).
9
2. Table 3 (cert zero obbt hinf 9 10.json, 15 rows): proves λ∗∞,cont < 10
and hence lim inf h→∞ ch /h! >
10
9 ≈ 1.11111 > 1.09051.

Self-contained verification
recipe. Each table specifies H, λ, Ycap = 10, an exact equality multiplier
R
γν = γν,q9 · 10−9 on [0,∞) dν = 1 − λ, and exact nonnegative rational multipliers ui = ui,q9 · 10−9 on rows
of Theorem 6.1. Zero OBBT rounds are used: the single secant interval [ℓ, u] in row 2 (Table 2) and row 1
(Table 3) follows immediately from the one-line analytical enclosure


fH λD(−s) + 1 − λ ≤ Φ(−s) ≤ − ln λD(−s)
(since λD(−s) ≤ (1 − Φ(−s)/h)h ≤ λD(−s) + 1 − λ and (1 − t/h)h ≤ e−t ). A reader verifies refutation by
checking three conditions:
P
(1) Negative Farkas objective: γν (1 − λ) + i ui bi < 0;
P
(2) Unbounded tail floor on [10, ∞): γν + i ui τitail ≥ 0 (Table in Section 6);
P
P
(3) Continuum nonnegativity: Ψη (x) = i ui Aη,i (x) ≥ 0 for all x ∈ [0, 1] and Ψν (y) = γν + i ui Aν,i (y) ≥
0 for all y ∈ [0, 10] (certified with wide positive margins via Lemma 6.2 and (22), and checked at S = 1018
in < 0.3 s by scripts/verify all h exact.py).

Table 2:
Complete
Verbatim
Zero-OBBT
Certificate
for
ALL
h
≥
20
(cert zero obbt h20 10 11.json): ch /h! > 11/10 = 1.10000. Parameters: H = 20, λ = 10/11,
Ycap = 10, γν = −13685667157 · 10−9 , exact secant box [ℓ, u] = [402904561, 554085326] · 10−9 at s = 1.
Exact-S = 1018 certified margins: minx∈[0,1] Ψη (x) ≥ 9.88 × 10−4 , miny∈[0,10] Ψν (y) ≥ 1.44 × 10−2 , tail floor
≥ +63.164440, Farkas objective ≤ −0.041537 < 0.
#

Row type (Thm. 6.1)

Exact parameters (r0 = r0,q9 · 10−9 )

Multiplier ui,q9

Row RHS bi

ui bi

1
2
3
4
5
6
7
8
9
10
11
12
13

Mean (i)
Neg-sec (ii)
Neg-tan (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s > 0 (iii)
Mod s > 0 (iii)
Mod s > 0 (iii)

−η + min(y, 10)ν ≤ −λ/2
s = 1, [ℓ, u] = [402904561, 554085326] · 10−9
s = 25, r0,q9 = 50,000,000
θ = 2π
θ = 10π
θ = 14π
θ = 16π
θ = 20π
θ = 24π
θ = 30π
s = 0.4, θ = 2π, r0,q9 = 97,603,809
s = 0.8, θ = 4π, r0,q9 = 53,393,162
s = 1.8, θ = 6π, r0,q9 = 53,710,670

7,733,095,441
83,052,347,240
1,644,939,808
3,629,935,122
85,067,086
18,463,861
32,930,484
1,411,338
9,162,585
769,450
2,872,600,743
184,019,226
735,257,615

−0.454545
+0.343645
−3.016955
−2.259724
−2.259724
−2.259724
−2.259724
−2.259724
−2.259724
−2.259724
−2.652597
−2.946139
−2.939778

−3.515043
+28.540511
−4.962710
−8.202653
−0.192228
−0.041723
−0.074414
−0.003189
−0.020705
−0.001739
−7.619851
−0.542146
−2.161494

Equality term γν (1 − λ) = (−13.685667157)(1/11)
P
Total Farkas objective γν (1 − λ) + 13
i=1 ui bi

−1.244152
−0.041537 < 0

14


Table 3: Complete Verbatim Zero-OBBT Certificate for h → ∞ (cert zero obbt hinf 9 10.json):
lim inf h→∞ ch /h! > 10/9 ≈ 1.11111. Parameters: H = ∞, λ = 9/10, Ycap = 10, γν = +6076884082 ·
10−9 , exact secant box [ℓ, u] = [715090105, 944021155] · 10−9 at s = 2. Exact-S = 1018 certified margins:
minx∈[0,1] Ψη (x) ≥ 0.311, miny∈[0,10] Ψν (y) ≥ 0.309, tail floor ≥ +5.875217, Farkas objective ≤ −0.661577 < 0.
#

Row type (Thm. 6.1)

Exact parameters (r0 = r0,q9 · 10−9 )

Multiplier ui,q9

Row RHS bi

ui bi

1
2
3
4
5
6
7
8
9
10
11
12
13
14
15

Neg-sec (ii)
Neg-tan (iii)
Neg-tan (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s = 0 (iii)
Mod s > 0 (iii)
Mod s > 0 (iii)
Mod s > 0 (iii)
Mod s > 0 (iii)

s = 2, [ℓ, u] = [715090105, 944021155] · 10−9
s = 15, r0,q9 = 74,999,982
s = 25, r0,q9 = 51,000,000
θ = 2π
θ = 10π
θ = 12π
θ = 14π
θ = 16π
θ = 20π
θ = 24π
θ = 30π
s = 0.4, θ = 2π, r0,q9 = 102,127,771
s = 0.8, θ = 4π, r0,q9 = 94,359,230
s = 0.8, θ = 6π, r0,q9 = 81,268,957
s = 1.8, θ = 6π, r0,q9 = 54,673,563

85,796,747,650
4,110,344,384
433,144,800
7,156,130,997
89,721,182
2,501,739
17,314,844
25,836,273
2,784,272
7,448,533
1,084,431
1,107,338,892
521,714,511
295,817,015
432,070,477

+0.412684
−2.790267
−3.270047
−2.302585
−2.302585
−2.302585
−2.302585
−2.302585
−2.302585
−2.302585
−2.302585
−2.820072
−2.943525
−3.186756
−3.180731

+35.406919
−11.468960
−1.416404
−16.477601
−0.206591
−0.005760
−0.039869
−0.059490
−0.006411
−0.017151
−0.002497
−3.122775
−1.535680
−0.942697
−1.374300

Equality term γν (1 − λ) = (+6.076884082)(1/10)
P
Total Farkas objective γν (1 − λ) + 15
i=1 ui bi

+0.607688
−0.661577 < 0

15

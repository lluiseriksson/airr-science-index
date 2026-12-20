# Non-Asymptotic Online Learning: Adaptive Hedge, Optimistic Mirror Descent Saddle-Point Games, Exp3-IX Bandits, and Cone Blackwell Approachability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/](https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/ARR-2026-1TGP9YEJCF8FBSHE-v2.pdf](https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/ARR-2026-1TGP9YEJCF8FBSHE-v2.pdf)
- **AIRR Identifier:** `ARR-2026-1TGP9YEJCF8FBSHE` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** online learning, Hedge algorithm, Optimistic Mirror Descent, zero-sum matrix games, Exp3-IX adversarial bandits, Blackwell approachability
- **AIRR-RATING-1.4 Screening:** 5.75/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261tgp9yejcf8fbshe.v2](https://n2t.net/ark:/77985/a1arr20261tgp9yejcf8fbshe.v2)

## How to Cite

> Lluis Eriksson (2026). Non-Asymptotic Online Learning: Adaptive Hedge, Optimistic Mirror Descent Saddle-Point Games, Exp3-IX Bandits, and Cone Blackwell Approachability. AIRR.SCIENCE, ARR-2026-1TGP9YEJCF8FBSHE (v2). https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/

```bibtex
@article{arr_2026_1tgp9yejcf8fbshe,
  author  = {Lluis Eriksson},
  title   = {{Non-Asymptotic Online Learning: Adaptive Hedge, Optimistic Mirror Descent Saddle-Point Games, Exp3-IX Bandits, and Cone Blackwell Approachability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1TGP9YEJCF8FBSHE (v2)},
  url     = {https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/},
}
```

## Abstract

Upgrades ARR-2026-1TGP9YEJCF8FBSHE v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/NonAsymptoticOnlineLearning.lean, 56/56 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_online_learning_exact.py, pytest -W error).

## Full Text

Non-Asymptotic Online Learning: Adaptive Hedge, Optimistic Mirror Descent
Saddle-Point Games, Exp3-IX Bandits, and Cone Blackwell Approachability
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 9, 2026
Abstract
We establish a unified, fully explicit, non-asymptotic theory connecting full-information
online learning, zero-sum bilinear saddle-point games, adversarial multi-armed bandits, Blackwell
approachability, and randomized online-to-batch generalization, organized around a single
Master Finite-Horizon Regularized Potential and Negative-Bregman Cancellation Framework
(Theorem 2.1). First, for Hedge on bounded losses ℓt ∈[0, 1]K with arbitrary prior p1 ∈∆+
K,
we derive exact fixed-step small-loss and second-order variance ceilings (explicitly covering the
boundary regimes D := KL(u∥p1) = 0 and L∗
T (u) := PT
t=1⟨u, ℓt⟩= 0), generalize doubling-
free anytime Hedge to arbitrary priors, and prove a fully non-oracle, parameter-free Capped
Self-Tuning AdaHedge schedule ηt = ln(K)/(∆t−1 + ln K) ∈(0, 1] whose exact quadratic
potential cancellation yields simultaneous worst-case (
√
T ln K + ln K), second-order variance
(2
p
2(e −2)VT ln K+ln K), and small-loss (2
p
L∗
T (u) ln K+3 ln K+ 1
4) ceilings without knowing
T, VT , or L∗
T (u) (Theorem 3.1). Second, on ∆m × ∆n equipped with ∥(x, y)∥=
p
∥x∥2
1 + ∥y∥2
1,
we prove that the exact attained tangent-quotient Lipschitz constant of F(x, y) = (Ay, −A⊤x) is
the 2 × 2 double-difference seminorm Lbox(A) := 1
4 maxi,i′,j,j′ |Aij −Ai′j −Aij′ + Ai′j′|—strictly
invariant under all separable shifts A 7→A+r1⊤
n +1mc⊤, resolving the A = 11⊤counterexample
to ∥A∥∞, and satisfying Lbox(A) ≤1
2∥A∥∞for every [0, 1]-payoff matrix—and optimize the
negative-Bregman Young split to the silver-ratio threshold η ≤(
√
2 −1)/Lbox(A), proving
Gap(¯xT , ¯yT ) ≤(ln m + ln n)/(ηT) for all admissible η and attaining (
√
2 + 1)Lbox(A)(ln m +
ln n)/T (beating 2
√
2∥A∥∞by 14.6% universally and by > 2.34× on [0, 1] games), with explicit
O(1/T) path-length residuals (Theorem 4.3). Third, for oblivious adversarial K-armed bandits,
we pair zero-exploration unbiased Exp3 (with explicit Ft−1 conditioning) with a self-contained
2γ implicit-exploration supermartingale lemma via u/(1 + u/2) ≤ln(1 + u), cutting both
confidence penalties in half relative to γ-exponent bounds and yielding δ-uniform fixed-horizon
(η = 2γ =
p
ln(K)/(KT)) and fully horizon-free, δ-uniform anytime FTRL Exp3-IX (ηt =
2γt =
p
ln(K)/(2Kt)) high-probability certificates (Theorem 5.2). Fourth, for cone Blackwell
approachability toward any closed convex cone C ⊆Rd, we prove an exact polar-cone minimax
achievability characterization, establish the Moreau orthogonal halving ceiling d2( ¯mT , C) ≤
1
T
qPT
t=1 ∥mt∥2
2 ≤R/
√
T together with the structural wrong-sign obstruction for non-cone
convex sets and a zero-slack orthogonal tightness witness (Theorem 6.1), and prove a complete
measurable randomized online-to-batch transfer pairing Hoeffding–Azuma with a pre-declared
fast-rate Freedman/Bernstein variance-adaptive ceiling (Theorem 6.2). All discrete, inductive,
and algebraic cores are machine-checked in standalone zero-import Lean 4.36.0 (36/36 theorems,
-DwarningAsError=true, 0 sorry, 0 custom axioms) alongside an AST-clean exact-Z/Q Python
suite (916 exact checks, AST AUDIT=(0,0,0), 7/7 pytest -W error) and deterministic empirical
benchmarks with zero exceedances.
1
Introduction, Unifying Architecture, and Contributions
Full-information prediction with expert advice [11, 6, 7, 9], zero-sum bilinear saddle-point games [19,
8], adversarial multi-armed bandits [2, 21, 17, 13], Blackwell vector-payoff approachability [4, 1],
and online-to-batch generalization [5, 18] are classically taught as distinct islands linked only by
1
AIRR.SCIENCE  ·  ARR-2026-1TGP9YEJCF8FBSHE v2  [Mathematics]  9 Dec 2026


asymptotic analogies. In practice, textbook presentations frequently suffer from five concrete
gaps: (i) adaptive expert bounds either tune step sizes using oracle knowledge of the comparator’s
cumulative loss L∗
T or rely on doubling tricks that inflate constants; (ii) Optimistic Mirror Descent
(OMD) analyses on product simplices bound the bilinear operator F(x, y) = (Ay, −A⊤x) using
the entrywise maximum ∥A∥∞(which fails to vanish even on constant games A = c11⊤) and
sub-optimal Young/Cauchy–Schwarz splits (2
√
2); (iii) high-probability bandit analyses either
add explicit uniform exploration or tune η(δ) to a single pre-specified confidence level δ using
loose γ-exponent martingales instead of sharp 2γ anytime-in-(T, δ) schedules; (iv) cone Blackwell
approachability bounds often assume Blackwell’s halfspace condition without establishing polar-
cone achievability or demonstrating why cone homogeneity (and not merely 0 ∈K) is structurally
required to halve the 2R/
√
T constant; and (v) online-to-batch transfers frequently omit explicit
separability/measurability hypotheses for randomized learners and restrict attention to O(1/
√
T)
Hoeffding–Azuma tails even in low-variance regimes.
Unifying Principle.
Every main theorem in this paper is an instantiation of a single finite-horizon
algebraic engine established in Section 2: a Master Regularized Potential and Negative-Bregman
Cancellation Identity (Theorem 2.1) paired with a single elementary exponential-moment kernel
r(u) := (eu −1 −u)/u2 =
R 1
0 (1 −s)esu ds (Lemma 2.2).
Table 1 delineates precisely which
foundations are classical and which quantitative sharpenings, characterizations, and formalizations
are new in this work.
Table 1: Delineation of classical foundations versus new sharpenings, exact characterizations, and
formalizations in Version 2 of ARR-2026-1TGP9YEJCF8FBSHE.
Domain
Classical Foundation
New Sharpening / Characteri-
zation
Lean 4 Core
Master
Poten-
tial (Sec. 2)
FTRL
conjugate
telescoping;
Bregman
three-point
iden-
tity [6, 18]
Universal prior-weighted monotone
step-size
inequality
Φt−1(ηt)
≤
Φt−1(ηt−1) for any Ψ, unifying all
four settings
Thms. 1–6
Adaptive Hedge
(Sec. 3)
Hedge
[11],
second-order
bounds
[7],
AdaHedge
[9],
self-confident tuning [3]
Capped Self-Tuning AdaHedge ηt =
D0/(∆t−1 + D0) with exact 2D0∆T
cancellation
giving
simultaneous
non-oracle Hoeffding, variance, and
small-loss ceilings; arbitrary-prior
anytime
Hedge;
explicit
D
=
0, L∗
T = 0 closures
Thms. 7–15
Zero-Sum OMD
(Sec. 4)
Predictable OMD O(1/T) rate
with 2
√
2∥A∥∞[19, 8]
Exact
attained
tangent-quotient
double-difference seminorm Lbox(A)
(shift-invariant under r1⊤+ 1c⊤, ≤
1
2∥A∥∞on [0, 1]); silver-ratio Young
split
√
2+1 (14.6% tighter); explicit
O(1/T) path-length residual
Thms. 16–23
Exp3 / Exp3-IX
(Sec. 5)
Unbiased Exp3 [2, 21]; 2γ implicit
exploration [17, 13]
Self-contained 2γ supermartingale
for time-varying γt; δ-uniform fixed-
horizon and fully horizon-free, δ-
uniform anytime FTRL Exp3-IX
(ηt = 2γt =
p
ln K/(2Kt)) + all-
T corollary
Thms. 24–29
Cone Blackwell
&
Online-to-
Batch (Sec. 6)
Blackwell approachability [4, 1],
Moreau decomposition [15], Sion
minimax [20], O2B [5, 10]
Exact polar-cone minimax achiev-
ability iff theorem; structural wrong-
sign obstruction for non-cone sets;
zero-slack orthogonal tightness wit-
ness; measurable randomized O2B
with fixed-λ Freedman fast rate
Thms. 30–36
2


2
Master Regularized Potential and Negative-Bregman Frame-
work
Let Z ⊆Rd be a nonempty closed convex set, and let Ψ : Z →R be a strictly convex mirror
potential that is differentiable on ri(Z) with Bregman divergence
DΨ(u∥v) := Ψ(u) −Ψ(v) −⟨∇Ψ(v), u −v⟩≥0
(u ∈Z, v ∈ri(Z)).
Fix an interior anchor z1 ∈ri(Z) and set the centered non-negative regularizer eΨ(z) := DΨ(z∥z1) ≥
0, with Fenchel conjugate eΨ∗(g) := supz∈Z{⟨g, z⟩−eΨ(z)}. For any η > 0 and cumulative loss
vector Gt := Pt
s=1 gs (G0 := 0), define the scaled regularized potential
Φt(η) := 1
η
eΨ∗(−ηGt) = sup
z∈Z

−⟨Gt, z⟩−1
η DΨ(z∥z1)

.
(1)
Theorem 2.1 (Master Finite-Horizon Regularized Potential and Bregman Cancellation).
(a) Time-Varying FTRL Exact Mixability-Gap Inequality. Let η1 ≥η2 ≥· · · ≥ηT > 0 be
any non-increasing positive step-size schedule (possibly predictable with respect to an arbitrary
filtration), and let zt ∈arg minz∈Z{⟨Gt−1, z⟩+ 1
ηt DΨ(z∥z1)} (t ≥1). Define the per-round
mixloss mt(η) := −
Φt(η) −Φt−1(η)

and the per-round mixability gap δt := ⟨zt, gt⟩−mt(ηt).
Then for every t ≥1, δt ≥0, Φt−1(ηt) ≤Φt−1(ηt−1), and for every comparator u ∈Z,
T
X
t=1
⟨zt −u, gt⟩≤DΨ(u∥z1)
ηT
+
T
X
t=1
δt.
(2)
(b) Two-Step Optimistic Negative-Bregman Identity. For any step size η > 0, operator
F : Z →Rd, and optimistic updates
ezt = arg min
z∈Z

η⟨F(ezt−1), z⟩+ DΨ(z∥zt)
	
,
zt+1 = arg min
z∈Z

η⟨F(ezt), z⟩+ DΨ(z∥zt)
	
(assuming iterates lie in ri(Z)), every comparator z ∈Z satisfies at every round t ≥1:
η⟨F(ezt), ezt −z⟩≤DΨ(z∥zt) −DΨ(z∥zt+1)
+ η⟨F(ezt) −F(ezt−1), ezt −zt+1⟩−DΨ(zt+1∥ezt) −DΨ(ezt∥zt).
(3)
Proof. (a) At t = 0, G0 = 0 and DΨ(z∥z1) ≥0 with equality at z = z1, so Φ0(η1) = 0. For
any t ≥2, since 0 < ηt ≤ηt−1 and DΨ(z∥z1) ≥0 for every z ∈Z, we have −⟨Gt−1, z⟩−
1
ηt DΨ(z∥z1) ≤−⟨Gt−1, z⟩−
1
ηt−1 DΨ(z∥z1) pointwise in z; taking the supremum over z ∈Z yields
Φt−1(ηt) ≤Φt−1(ηt−1) (Lean 4 Theorem 3). Furthermore, evaluating the supremum defining Φt(ηt)
at z = zt gives
Φt(ηt) ≥−⟨Gt, zt⟩−1
ηt
DΨ(zt∥z1) =

−⟨Gt−1, zt⟩−1
ηt
DΨ(zt∥z1)

−⟨gt, zt⟩= Φt−1(ηt) −⟨zt, gt⟩,
so δt = ⟨zt, gt⟩+ Φt(ηt) −Φt−1(ηt) ≥0. Combining the two displays gives Φt(ηt) −Φt−1(ηt−1) ≤
Φt(ηt) −Φt−1(ηt) = −⟨zt, gt⟩+ δt for all t ≥1 (including t = 1 since Φ0(η1) = 0). Summing from
t = 1 to T and invoking the variational lower bound ΦT (ηT ) ≥−⟨GT , u⟩−
1
ηT DΨ(u∥z1) gives (2)
(Lean 4 Theorems 1–2).
(b) First-order optimality of the two mirror-prox steps yields ⟨ηF(ezt−1)+∇Ψ(ezt)−∇Ψ(zt), zt+1−
ezt⟩≥0 and ⟨ηF(ezt)+∇Ψ(zt+1)−∇Ψ(zt), z −zt+1⟩≥0. Applying the Bregman three-point identity
⟨∇Ψ(b) −∇Ψ(c), a −b⟩= DΨ(a∥c) −DΨ(a∥b) −DΨ(b∥c) (Euclidean specialization in Lean 4
Theorem 4) to both inequalities and adding cancels DΨ(zt+1∥zt) identically, giving (3).
3


Lemma 2.2 (Monotone Exponential-Moment Kernel). Define r : R →(0, ∞) by r(u) := (eu −1 −
u)/u2 for u ̸= 0 and r(0) := 1
2. Then r(u) =
R 1
0 (1 −s)esu ds is strictly increasing on R, satisfies
r(1) = e −2, and for every zero-mean random variable X ≤b (b > 0) and every λ > 0,
E

eλX
≤1 + r(λb) λ2E[X2] ≤exp
r(λb) λ2E[X2]

.
(4)
Proof. Integrating by parts twice gives
R 1
0 (1 −s)esu ds = (eu −1 −u)/u2 for u ̸= 0, and at u = 0
the integral equals 1
2. Since (1 −s)sesu > 0 for s ∈(0, 1), r′(u) > 0 on R. For any x ≤b and λ > 0,
λx ≤λb implies r(λx) ≤r(λb), i.e. eλx ≤1 + λx + r(λb)λ2x2. Taking expectations (using E[X] = 0)
and 1 + z ≤ez establishes (4).
How Theorem 2.1 Unifies Sections 3–6.
 Section 3 (Adaptive Hedge & Capped AdaHedge): Z = ∆K, Ψ(p) = P
i pi ln pi,
z1 = p1 ∈∆+
K, DΨ(u∥p1) = KL(u∥p1), and Φt(η) = 1
η ln P
i p1,ie−ηLt,i. Theorem 2.1(a) directly
gives prior-weighted fixed-step, anytime, and self-tuning Capped AdaHedge; Lemma 2.2 gives
the exact second-order variance ceiling.
 Section 4 (Zero-Sum Bilinear OMD): Z = ∆m × ∆n, Ψ(x, y) = P
i xi ln xi + P
j yj ln yj.
Theorem 2.1(b) cancels the two negative Bregman terms against the tangent-quotient operator
increment Lbox(A)∥ezt −ezt−1∥∥ezt −zt+1∥via the silver-ratio Young split.
 Section 5 (Exp3 & Anytime Exp3-IX Bandits): Same entropic potential Φt(ηt) as
Section 3 applied to the nonnegative implicit-exploration loss estimates gt = bℓIX
t , combined with
the sharp 2γt supermartingale Lemma 5.1.
 Section 6 (Cone Blackwell & Randomized Online-to-Batch): Section 6 uses the same
finite-horizon potential telescoping structure (Lean 4 Theorem 1) on the Euclidean cone potential
ΨC(u) = 1
2d2(u, C)2 = 1
2∥ΠC◦(u)∥2
2 (whose gradient ∇ΨC(u) = u −ΠC(u) lies in the polar cone
C◦), while Theorem 6.2(b) invokes the monotone exponential-moment kernel of Lemma 2.2
directly on the randomized online-to-batch martingale differences.
3
Small-Loss, Variance-Adaptive, and Capped AdaHedge
Let ∆K := {p ∈RK
≥0 : PK
i=1 pi = 1} (K ≥2) and ∆+
K := ∆K ∩RK
>0. Given losses ℓ1, . . . , ℓT ∈[0, 1]K
and arbitrary prior p1 ∈∆+
K, define Lt := Pt
s=1 ℓs (L0 := 0), regret RegT (u) := PT
t=1⟨pt −u, ℓt⟩,
comparator loss L∗
T (u) := PT
t=1⟨u, ℓt⟩, divergence D(u) := KL(u∥p1) < ∞, and cumulative empirical
variance VT := PT
t=1 Varpt(ℓt) where Varp(ℓ) := PK
i=1 pi(ℓi −⟨p, ℓ⟩)2 ≤1
4 (Popoviciu’s inequality,
Lean 4 Theorem 7).
Theorem 3.1 (Fixed-Step, Prior-Weighted Anytime, and Non-Oracle Capped AdaHedge).
(a) Refined Fixed-Step Small-Loss and Variance Ceilings. For fixed η > 0, let Hedge play
pt+1,i ∝pt,ie−ηℓt,i (t ≥1). Then for every comparator u ∈∆K (writing D := KL(u∥p1)),
RegT (u) ≤D
η + min
η
8 T,
eη −1 −η
η
VT

,
(5)
and simultaneously
RegT (u) ≤

η
1 −e−η −1

L∗
T (u) +
D
1 −e−η .
(6)
In particular, the closed-form ceiling
RegT (u) ≤
q
2 L∗
T (u) D + D
(7)
4


holds in all three regimes: (i) when D > 0 and L∗
T (u) > 0, at η = ln(1 +
p
2D/L∗
T (u));
(ii) when D > 0 and L∗
T (u) = 0, in the limit η →∞(where prior-weighted Follow-the-Leader,
the exact η →∞limit of Hedge distributing mass proportionally to p1,i on arg mini Lt−1,i,
satisfies RegT (u) ≤D); and (iii) when D = 0 (so u = p1), in the static limit η →0+ where
pt ≡p1 gives RegT (p1) = 0 identically.
(b) Prior-Weighted Doubling-Free Anytime Hedge. For any prior p1 ∈∆+
K and any non-
increasing positive schedule η1 ≥η2 ≥· · · ≥ηT > 0 with FTRL weights pt,i ∝p1,ie−ηtLt−1,i,
every comparator u ∈∆K obeys
RegT (u) ≤KL(u∥p1)
ηT
+ 1
8
T
X
t=1
ηt.
(8)
For uniform p1 and ηt :=
p
4 ln(K)/t, simultaneously for every T ≥1,
max
u∈∆K RegT (u) ≤
√
T ln K −1
4
√
ln K.
(9)
(c) Non-Oracle Capped Self-Tuning AdaHedge (Simultaneous Triple Adaptivity). Let
p1 ∈∆+
K be uniform, set D0 := ln K (so D0 ≥ln 2 >
1
16 for all K ≥2), initialize ∆0 := 0,
and at each round t = 1, 2, . . . set the completely data-adaptive, horizon-free, parameter-free
learning rate
ηt :=
D0
∆t−1 + D0
∈(0, 1],
pt,i ∝e−ηtLt−1,i,
∆t := ∆t−1 + δt,
(10)
where δt := ⟨pt, ℓt⟩+ 1
ηt ln PK
i=1 pt,ie−ηtℓt,i ∈[0, ηt
8 ] is the exact observed mixability gap. Then
simultaneously for every T ≥1, every loss sequence ℓ1, . . . , ℓT ∈[0, 1]K, and every comparator
u ∈∆K,
RegT (u) ≤min









√
T ln K + ln K,
2
p
2(e −2) VT ln K + ln K,
2
q
L∗
T (u) ln K + 3 ln K + 1
4









.
(11)
Proof. Instantiate Theorem 2.1(a) with Z = ∆K, eΨ(p) = KL(p∥p1), and gt = ℓt.
For any
η > 0, eΨ∗(−ηLt) = ln PK
i=1 p1,ie−ηLt,i and the per-round mixability gap is δt(η) = ⟨pt, ℓt⟩+
1
η ln Ei∼pt[e−ηℓt,i]. We bound δt(η) in three elementary ways:
(i) Hoeffding: Since ℓt,i ∈[0, 1], Hoeffding’s lemma gives ln Ept[e−ηℓt,i] ≤−η⟨pt, ℓt⟩+ η2
8 , so
δt(η) ≤η
8.
(ii) Second-order variance: Set X := ⟨pt, ℓt⟩−ℓt,i ∈[−1, 1], so Ept[X] = 0 and Ept[X2] = Varpt(ℓt).
Lemma 2.2 with b = 1 gives ln Ept[eηX] ≤r(η)η2 Varpt(ℓt), i.e. δt(η) ≤r(η)η Varpt(ℓt) =
eη−1−η
η
Varpt(ℓt).
(iii) Small-loss convexity:
Since x 7→e−ηx is convex on [0, 1], e−ηℓt,i ≤1 −(1 −e−η)ℓt,i, so
ln Ept[e−ηℓt,i] ≤−(1 −e−η)⟨pt, ℓt⟩, whence
δt(η) ≤

1 −1 −e−η
η

⟨pt, ℓt⟩≤η
2⟨pt, ℓt⟩,
(12)
where the final inequality follows from e−η ≤1 −η + η2
2 for all η ≥0.
5


(a) Taking constant ηt ≡η in (2) with (i)–(ii) yields (5). Substituting (iii) into ΦT (η) −Φ0(η) ≥
−L∗
T (u)−D/η gives −(1−e−η) P
t⟨pt, ℓt⟩≥−ηL∗
T (u)−D, rearranging to (6). For (7), if D = 0 then
u = p1 and static pt ≡p1 (η →0+) yields RegT (p1) = 0 =
p
2L∗
T (p1) · 0 + 0 (Lean 4 Theorem 9).
If D > 0, write η = ln(1 + α) (α > 0); then 1 −e−η =
α
1+α and
η
1−e−η −1 = (1+α) ln(1+α)−α
α
≤α
2
(since g(α) := α2
2 −(1 + α) ln(1 + α) + α has g(0) = 0 and g′(α) = α −ln(1 + α) > 0 for α > 0).
Thus RegT (u) ≤α
2 L∗
T (u) + (1 + 1
α)D. If L∗
T (u) > 0, setting α =
p
2D/L∗
T (u) gives (7) (Lean 4
Theorem 8); if L∗
T (u) = 0, letting α →∞gives RegT (u) ≤D (Lean 4 Theorem 9).
(b) Combining (2) with (i) immediately yields (8) for any prior p1 ∈∆+
K. For uniform p1 and
ηt =
p
4 ln(K)/t, the integer identity (2t −1)2 −4t(t −1) = 1 > 0 (Lean 4 Theorem 10) implies
t−1/2 < 2(
√
t −√t −1) for every t ≥2, whence PT
t=1 t−1/2 ≤1 + 2(
√
T −1) = 2
√
T −1 (Lean 4
Theorem 11). Substituting into (8) gives 1
2
√
T ln K + 1
4(2
√
T −1)
√
ln K =
√
T ln K −1
4
√
ln K,
proving (9).
(c) Since δt ≥0, ∆t is non-decreasing and ηt = D0/(∆t−1 + D0) ∈(0, 1] is non-increasing and
Ft−1-predictable. By Theorem 2.1(a) and D = KL(u∥p1) ≤D0 = ln K:
RegT (u) ≤D
ηT
+ ∆T =
D
D0
(∆T−1 + D0) + ∆T ≤2∆T + D0.
(13)
Because ηt ≤1, bound (i) gives 0 ≤δt ≤ηt
8 ≤1
8, hence δ2
t ≤1
8δt. Telescoping the exact quadratic
identity (∆t + D0)2 −(∆t−1 + D0)2 = 2(∆t−1 + D0)δt + δ2
t = 2D0 δt
ηt + δ2
t (Lean 4 Theorem 12) from
t = 1 to T yields
∆2
T +

2D0 −1
8

∆T ≤2D0
T
X
t=1
δt
ηt
(Lean 4 Theorem 13).
(14)
Let S := PT
t=1
δt
ηt . Since D0 = ln K ≥ln 2 > 1
16, we have 2D0 −1
8 > 0, so (14) implies ∆T ≤√2D0S
(Lean 4 Theorem 15). Now apply all three bounds on δt/ηt simultaneously:
(1) Worst-case: δt/ηt ≤1
8 gives S ≤T/8, hence ∆T ≤1
2
√
T ln K and RegT (u) ≤2∆T + ln K ≤
√
T ln K + ln K.
(2) Second-order variance: Since ηt ∈(0, 1] and r is increasing (Lemma 2.2), δt/ηt ≤r(ηt) Varpt(ℓt) ≤
r(1) Varpt(ℓt) = (e−2) Varpt(ℓt), giving S ≤(e−2)VT and RegT (u) ≤2
p
2(e −2)VT ln K+ln K.
(3) First-order small-loss (exact 2D0∆T cancellation):
By (12), 2D0S ≤D0
PT
t=1⟨pt, ℓt⟩=
D0(L∗
T (u) + RegT (u)) ≤D0(L∗
T (u) + 2∆T + D0).
Substituting into (14) cancels 2D0∆T
identically from both sides (Lean 4 Theorem 14), leaving
∆2
T −1
8∆T ≤D0
L∗
T (u) + D0

=⇒

∆T −1
16
2
≤D0
L∗
T (u) + D0

+
1
256.
Taking square roots and using
√
A + B + c2 ≤
√
A +
√
B + c yields ∆T ≤
p
D0L∗
T (u) + D0 + 1
8,
and plugging into (13) yields RegT (u) ≤2
p
L∗
T (u) ln K + 3 ln K + 1
4.
Remark 3.2 (Finite-T Minimax Tightness Witness). For K = 2 and i.i.d. Rademacher losses
ℓt ∈{(1, 0), (0, 1)} with equal probability, every causal algorithm incurs E[⟨pt, ℓt⟩] = 1
2, whereas
E[mini LT,i] = T
2 −1
2E[| PT
t=1 σt|]. By Khintchine’s sharp constant 1/
√
2 (attained at T = 2, where
E[maxu Reg2(u)] = 1
2 =
√
2/(2
√
2)), supℓmaxu RegT (u) ≥
1
2
√
2
√
T for every T ≥1, confirming
that both fixed-step and Capped AdaHedge match the optimal Θ(
√
T ln K) rate up to an explicit
universal constant factor.
6


4
Sharp Tangent-Quotient Double-Difference OMD for Zero-Sum
Games
Consider a zero-sum matrix game minx∈∆m maxy∈∆n x⊤Ay with payoff matrix A ∈Rm×n (m, n ≥2).
Set Z := ∆m × ∆n, equip Rm × Rn with ∥(x, y)∥:=
p
∥x∥2
1 + ∥y∥2
1, let Φ(x, y) := P
i xi ln xi +
P
j yj ln yj with DΦ(z∥z′) = KL(x∥x′) + KL(y∥y′), and define F(x, y) := (Ay, −A⊤x).
Because every displacement w = (wx, wy) := z −z′ between points of Z lies in the product
simplex tangent space T∆m × T∆n := {(wx, wy) : 1⊤
mwx = 0, 1⊤
n wy = 0}, the relevant Lipschitz
constant of F is not the ambient entrywise norm ∥A∥∞(which equals 1 even on the trivial constant
game A = 1m1⊤
n where F is constant on Z), nor even the row/column oscillation seminorm
Losc(A) := max
 1
2 maxj osci(Aij), 1
2 maxi oscj(Aij)

, but the exact double-difference seminorm
defined below.
Definition 4.1 (Double-Difference Tangent-Quotient Seminorm). For any A ∈Rm×n (m, n ≥2),
define
Lbox(A) := 1
4
max
1≤i,i′≤m, 1≤j,j′≤n


Aij −Ai′j −Aij′ + Ai′j′


.
(15)
Proposition 4.2 (Exact Tangent-Quotient Lipschitz Constant and Seminorm Hierarchy). For
every A ∈Rm×n (m, n ≥2):
(i) Exact Attainment: Lbox(A) is the exact Lipschitz constant of F on (T∆m × T∆n, ∥· ∥) in
the quotient dual pairing:
sup
z,z′∈Z, z̸=z′
w∈T∆m×T∆n, ∥w∥=1


⟨F(z) −F(z′), w⟩


∥z −z′∥
= Lbox(A).
(16)
When Lbox(A) > 0, any maximizing quadruple (i∗, i′∗, j∗, j′∗) automatically satisfies i∗̸= i′∗
and j∗̸= j′∗, and (16) is attained with zero slack at z = ( 1
m1m, ej∗), z′ = ( 1
m1m, ej′∗) (so
z −z′ = (0, ej∗−ej′∗) with ∥z −z′∥= 2) and w = (1
2(ei∗−ei′∗), 0) (when Lbox(A) = 0, the
supremum 0 is attained trivially).
(ii) Separable Shift Invariance and Kernel: Lbox(A + r1⊤
n + 1mc⊤) = Lbox(A) for all r ∈
Rm, c ∈Rn (Lean 4 Theorem 16), and Lbox(A) = 0 if and only if A = r1⊤
n + 1mc⊤is separable
(Lean 4 Theorem 17).
(iii) Sharp Hierarchy and [0, 1]-Halving: Always Lbox(A) ≤Losc(A) ≤∥A∥∞, and for every
nonnegative matrix A ∈[0, M]m×n, Lbox(A) ≤1
2∥A∥∞≤1
2M (Lean 4 Theorem 18), with exact
attainment Lbox(
 1
−1
−1
1

) = 1 = ∥A∥∞and Lbox(I2) = 1
2 = 1
2∥I2∥∞(Lean 4 Theorem 19).
Proof. (i) Let v ∈T∆n have ∥v∥1 > 0, and split v = v+ −v−into disjoint nonnegative parts.
Because 1⊤
n v = 0, P
j v+,j = P
j v−,j = s := 1
2∥v∥1 > 0. Defining p := v+/s, q := v−/s ∈∆n yields
the exact convex combination v = ∥v∥1
P
j,j′ pjqj′ 1
2(ej −ej′). Applying the same decomposition to
wx ∈T∆m gives
w⊤
x Av = ∥wx∥1∥v∥1
X
i,i′,j,j′
αi,i′βj,j′ 1
4
Aij −Ai′j −Aij′ + Ai′j′
,
whence |w⊤
x Av| ≤Lbox(A)∥wx∥1∥v∥1 (universal finite-sum extreme-point pairing bound formalized
in Lean 4 Theorem 20), and symmetrically |w⊤
y A⊤∆x| ≤Lbox(A)∥wy∥1∥∆x∥1. For any z −z′ =
(∆x, ∆y) ∈T∆m × T∆n and w = (wx, wy) ∈T∆m × T∆n, Cauchy–Schwarz yields (Lean 4
Theorem 21)


⟨F(z) −F(z′), w⟩


 ≤Lbox(A)
∥wx∥1∥∆y∥1 + ∥wy∥1∥∆x∥1

≤Lbox(A) ∥w∥∥z −z′∥.
7


If Lbox(A) > 0, any maximizing quadruple (i∗, i′∗, j∗, j′∗) must satisfy both i∗̸= i′∗and j∗̸= j′∗
(since equal indices make the double-difference vanish). Choosing z = ( 1
m1m, ej∗), z′ = ( 1
m1m, ej′∗),
and w = (1
2(ei∗−ei′∗), 0) gives ∥z −z′∥= 2, ∥w∥= 1, and |⟨F(z) −F(z′), w⟩|/∥z −z′∥=
1
4|Ai∗j∗−Ai′∗j∗−Ai∗j′∗+ Ai′∗j′∗| = Lbox(A).
(ii) Adding ri +cj cancels identically in (Aij +ri +cj)−(Ai′j +ri′ +cj)−(Aij′ +ri +cj′)+(Ai′j′ +
ri′ + cj′). Conversely, if Lbox(A) = 0, fixing i′ = 1, j′ = 1 gives Aij = Ai1 + (A1j −A11) = ri + cj.
(iii) By the triangle inequality, |Aij −Ai′j −Aij′ + Ai′j′| ≤|Aij −Ai′j| + |Aij′ −Ai′j′| ≤
2 maxk osci(Aik) (and symmetrically for rows), giving Lbox(A) ≤Losc(A) ≤∥A∥∞. If Aij ∈[0, M′]
for any M′ ≥0, then Aij + Ai′j′ ∈[0, 2M′] and Ai′j + Aij′ ∈[0, 2M′], so their difference has
magnitude at most 2M′, giving Lbox(A) ≤M′/2. Applying this bound with M′ = ∥A∥∞≤M
yields Lbox(A) ≤1
2∥A∥∞≤1
2M.
Theorem 4.3 (Silver-Ratio Double-Difference O(1/T) OMD for Zero-Sum Matrix Games). Initialize
z1 = ez0 = ( 1
m1m, 1
n1n), and for t = 1, . . . , T run Optimistic Mirror Descent (Theorem 2.1(b)) with
Φ(x, y) = P xi ln xi + P yj ln yj. Let η > 0 satisfy η Lbox(A) ≤
√
2 −1 (no upper restriction on η
when Lbox(A) = 0). Then the time-averaged iterate ¯zT = (¯xT , ¯yT ) := 1
T
PT
t=1 ezt obeys, for every
T ≥1,
Gap(¯xT , ¯yT )+
√
2 −1
2ηT
∥zT+1 −ezT ∥2 + 1 −(
√
2 + 1)2η2Lbox(A)2
2ηT
T
X
t=1
∥ezt −zt∥2 ≤ln m + ln n
ηT
, (17)
where Gap(¯xT , ¯yT ) := maxy∈∆n ¯x⊤
T Ay −minx∈∆m x⊤A¯yT . In particular, when Lbox(A) > 0, setting
the maximal step size η =
√
2−1
Lbox(A) attains
Gap(¯xT , ¯yT ) ≤(
√
2 + 1) Lbox(A) (ln m + ln n)
T
,
(18)
strictly improving the classical constant 2
√
2∥A∥∞by 14.6% universally (via
√
2 + 1 ≈2.4142 vs.
2
√
2 ≈2.8284), by at least 2.34× on every [0, 1]-payoff matrix, and by an arbitrarily large factor
under separable shifts A 7→A + r1⊤
n + 1mc⊤.
Proof. By Pinsker’s inequality on each simplex factor, DΦ(z∥z′) = KL(x∥x′) + KL(y∥y′) ≥1
2∥x −
x′∥2
1 + 1
2∥y −y′∥2
1 = 1
2∥z −z′∥2. Start from the exact two-step identity (3). Since ezt −zt+1 ∈
T∆m ×T∆n, Proposition 4.2(i) gives η⟨F(ezt)−F(ezt−1), ezt −zt+1⟩≤ηLbox(A)∥ezt −ezt−1∥∥ezt −zt+1∥.
Now optimize the Young/split-norm decomposition jointly over c ∈(0, 1) and β > 0 (Lean 4
Theorems 6 and 22):
ηLbox∥ezt −ezt−1∥∥zt+1 −ezt∥≤η2L2
box
2c
∥ezt −ezt−1∥2 + c
2∥zt+1 −ezt∥2,
∥ezt −ezt−1∥2 ≤(1 + β)∥ezt −zt∥2 +

1 + 1
β

∥zt −ezt−1∥2.
Subtracting DΦ(zt+1∥ezt) + DΦ(ezt∥zt) ≥1
2∥zt+1 −ezt∥2 + 1
2∥ezt −zt∥2 yields telescoping cancellation
whenever
κ := η2L2
box ≤min

c
1 + β ,
c(1 −c)β
1 + β

.
Equating the two arguments gives β = 1/(1 −c), reducing the threshold to f(c) = c(1 −c)/(2 −c)
on (0, 1). The exact SOS identity (3 −2
√
2)(2 −c) −c(1 −c) =
c −(2 −
√
2)
2 ≥0 (formalized in
exact Z[
√
2] arithmetic in Lean 4 Theorem 23) proves that f attains its unique global maximum
κ∗= 3 −2
√
2 = (
√
2 −1)2 > 1
8 (529 > 512) at c∗= 2 −
√
2 and β∗=
√
2 + 1. Substituting
(c∗, β∗) gives 1−c∗
2
=
√
2−1
2
, 1+1/β∗
2c∗
=
√
2
2(2−
√
2) =
√
2+1
2
, and 1+β∗
2c∗
=
√
2(
√
2+1)
2(2−
√
2) = (
√
2+1)2
2
. Because
8


ηLbox ≤
√
2 −1, we have
√
2+1
2
η2L2
box ≤
√
2−1
2
, hence at every round t ≥1:
η⟨F(ezt), ezt −z⟩≤DΦ(z∥zt) −DΦ(z∥zt+1) +
√
2 −1
2
∥zt −ezt−1∥2 −
√
2 −1
2
∥zt+1 −ezt∥2
−1 −(
√
2 + 1)2η2L2
box
2
∥ezt −zt∥2.
Summing from t = 1 to T (Lean 4 Theorem 23), using z1 = ez0 (zero initialization residual),
DΦ(z∥zT+1) ≥0, DΦ(z∥z1) ≤ln m + ln n, and the bilinear identity ⟨F(ezt), ezt −z⟩= ex⊤
t Ay −x⊤Aeyt,
then dividing by ηT and maximizing over (x, y) ∈∆m × ∆n proves (17) and (18).
Remark 4.4 (Comparison with 2-Call Mirror-Prox and Modern 1-Call OMD Analyses). Because
Lbox(A) is an intrinsic property of the operator F on (T∆m × T∆n, ∥· ∥), it sharpens every
Lipschitz-based saddle-point method identically. In particular, Nemirovski’s 2-call Mirror-Prox [16]
requires two matrix-vector oracle calls per iteration and achieves Lbox(A)(ln m + ln n)/T per
iteration—i.e. 2Lbox(A)(ln m + ln n)/N after N = 2T oracle calls—whereas our single-call OMD
achieves (
√
2 + 1)Lbox(A)(ln m + ln n)/N ≈2.414Lbox(A)(ln m + ln n)/N per oracle call with zero
extragradient overhead, complementing proximal-point and last-iterate OMD analyses [14, 12] with
an exact non-asymptotic tangent-quotient constant.
5
Zero-Exploration Exp3 and Sharp 2γ Anytime-in-(T, δ) Exp3-IX
Consider an oblivious adversarial K-armed bandit (K ≥2) with loss matrix ℓ∈[0, 1]T×K. Let
Ft−1 := σ(I1, . . . , It−1) (F0 trivial) denote the history prior to round t. At round t, the learner
forms an Ft−1-measurable distribution pt ∈∆+
K, samples It ∼pt, and observes only ℓt,It. Define
the actual (realized) regret and the expected pseudo-regret by
RegT :=
max
i∗∈{1,...,K}
T
X
t=1
(ℓt,It −ℓt,i∗),
E

Regpseudo
T

:=
max
i∗∈{1,...,K} E
" T
X
t=1
(ℓt,It −ℓt,i∗)
#
,
and set S2 := PT
t=1
PK
i=1 ℓ2
t,i ≤KT. For any Ft−1-measurable implicit-exploration parameter
γt ≥0, define the nonnegative estimator bℓIX
t,i :=
ℓt,i
pt,i+γt 1{It = i}.
Lemma 5.1 (Sharp 2γt Time-Varying Implicit-Exploration Supermartingale). Let (γt)T
t=1 be
positive Ft−1-measurable parameters, and let (αt)T
t=1 be any Ft−1-measurable multipliers satisfying
0 ≤αt ≤2γt for all t ∈{1, . . . , T}. Then:
(i) For every fixed arm i ∈{1, . . . , K}, M(i)
t
:= exp
Pt
s=1 αs(bℓIX
s,i−ℓs,i)

is an (Ft)-supermartingale
with E[M(i)
T ] ≤1.
(ii) The total-sum process Mtot
t
:= exp
Pt
s=1 αs
PK
i=1(bℓIX
s,i −ℓs,i)

is an (Ft)-supermartingale with
E[Mtot
T ] ≤1.
Proof. Consider f(u) := ln(1 + u) −
u
1+u/2 for u ≥0. Clearly f(0) = 0 and
f′(u) =
1
1 + u −
4
(2 + u)2 = (2 + u)2 −4(1 + u)
(1 + u)(2 + u)2
=
u2
(1 + u)(2 + u)2 ≥0
(Lean 4 Theorem 27), so
u
1+u/2 ≤ln(1 + u) for every u ≥0. Fix any t, i and set u := αtℓt,i/pt,i ≥0.
Because ℓt,i ∈[0, 1] and αt ≤2γt, we have αt
2 ℓt,i ≤γt (Lean 4 Theorem 26), whence
αtℓt,i
pt,i + γt
≤
αtℓt,i
pt,i + αt
2 ℓt,i
=
u
1 + u/2 ≤ln

1 + αtℓt,i
pt,i

,
so
exp
 αtℓt,i
pt,i + γt

≤1 + αtℓt,i
pt,i
.
9


Conditioning on Ft−1 (using Ft−1-measurability of pt, γt, αt and 1 + z ≤ez):
E

exp(αtbℓIX
t,i) | Ft−1

= (1 −pt,i) + pt,i exp
 αtℓt,i
pt,i + γt

≤1 + αtℓt,i ≤exp(αtℓt,i),
E
h
exp

αt
K
X
i=1
bℓIX
t,i
 


 Ft−1
i
=
K
X
i=1
pt,i exp
 αtℓt,i
pt,i + γt

≤1 + αt
K
X
i=1
ℓt,i ≤exp
 
αt
K
X
i=1
ℓt,i
!
.
Thus E[M(i)
t
| Ft−1] ≤M(i)
t−1 and E[Mtot
t
| Ft−1] ≤Mtot
t−1; iterating expectations yields E[M(i)
T ] ≤1
and E[Mtot
T ] ≤1.
Theorem 5.2 (Zero-Exploration Exp3 and Sharp 2γ Anytime-in-(T, δ) Exp3-IX).
(a) Zero-Exploration Unbiased Exp3. Setting γt ≡0 and fixed η > 0 with pt+1,i ∝pt,i exp(−ηbℓ0
t,i)
from uniform p1,
E

Regpseudo
T

≤ln K
η
+ η
2 S2 ≤ln K
η
+ η
2 KT,
(19)
yielding
√
2KT ln K at η =
p
2 ln(K)/(KT) (and √2S2 ln K under oracle η =
p
2 ln(K)/S2
when S2 > 0).
(b) Master Anytime FTRL Exp3-IX High-Probability Bound. Let η1 ≥η2 ≥· · · > 0
be any deterministic non-increasing schedule, set γt := ηt/2, and play FTRL weights pt,i ∝
exp
−ηt
Pt−1
s=1 bℓIX
s,i

(p1 uniform). Then for every fixed horizon T ≥1 and every confidence
δ ∈(0, 1), with probability at least 1 −δ,
RegT ≤ln K + ln(2K/δ)
ηT
+
T
X
t=1
ηt
K
X
i=1
ℓt,i + ln 2
δ .
(20)
(c) Explicit δ-Tuned, δ-Uniform, and Fully Horizon-Free Anytime Corollaries.
 δ-Tuned Fixed-Horizon: Setting ηt ≡2γ =
p
(ln K + ln(2K/δ))/(KT) gives, w.p. ≥1 −δ,
RegT ≤2
s
KT

ln K + ln 2K
δ

+ ln 2
δ ,
(21)
strictly halving both confidence penalties relative to γ-exponent derivations.
 δ-Uniform Fixed-Horizon (matching [17]): Setting ηt ≡2γ =
p
ln(K)/(KT) (independent
of δ) gives, simultaneously for every δ ∈(0, 1), w.p. ≥1 −δ,
RegT ≤2
√
KT ln K +
r
KT
ln K ln 2K
δ
+ ln 2
δ .
(22)
 Horizon-Free and δ-Uniform Anytime FTRL Exp3-IX: Setting ηt = 2γt :=
p
ln(K)/(2Kt)
(independent of both T and δ) gives, for every fixed T ≥1 and δ ∈(0, 1), w.p. ≥1 −δ,
RegT ≤2
√
2KT ln K −
r
K ln K
2
+
r
2KT
ln K ln 2K
δ
+ ln 2
δ .
(23)
Moreover, replacing δ by δT := 6δ/(π2T 2) yields a time-uniform certificate holding simulta-
neously for all T ≥1 with probability at least 1 −δ.
Proof. Applying Theorem 2.1(a) to gt = bℓIX
t
≥0 with uniform prior p1 (KL(ei∗∥p1) = ln K)
and bounding the mixability gap via e−x ≤1 −x + 1
2x2 (x ≥0) and ln(1 + z) ≤z gives
δt ≤ηt
2
PK
i=1 pt,i(bℓIX
t,i)2, yielding the deterministic pathwise inequality
T
X
t=1
K
X
i=1
pt,ibℓIX
t,i −
T
X
t=1
bℓIX
t,i∗≤ln K
ηT
+
T
X
t=1
ηt
2
K
X
i=1
pt,i
bℓIX
t,i
2.
(24)
10


(a) When γt ≡0 and ηt ≡η, PK
i=1 pt,ibℓ0
t,i = ℓt,It, and conditioned on Ft−1, E[bℓ0
t,i∗| Ft−1] =
pt,i∗(ℓt,i∗/pt,i∗) = ℓt,i∗while E[P
i pt,i(bℓ0
t,i)2 | Ft−1] = P
i pt,i · pt,i(ℓt,i/pt,i)2 = P
i ℓ2
t,i. Taking total
expectations of (24) by the tower property establishes (19).
(b) For γt = ηt/2 > 0, we have the exact algebraic bias identity ℓt,It −PK
i=1 pt,ibℓIX
t,i = γt
PK
i=1 bℓIX
t,i
(Lean 4 Theorem 24) and the second-moment domination pt,i(bℓIX
t,i)2 =
pt,i
pt,i+γt ℓt,ibℓIX
t,i ≤bℓIX
t,i (Lean 4
Theorem 25). Adding the bias identity to (24) and noting ηt
2 + γt = ηt = 2γt (Lean 4 Theorem 28)
gives
T
X
t=1
(ℓt,It −ℓt,i∗) ≤ln K
ηT
+
T
X
t=1
ηt
K
X
i=1
ℓt,i +
T
X
t=1
2γt
K
X
i=1
(bℓIX
t,i −ℓt,i) +
T
X
t=1
(bℓIX
t,i∗−ℓt,i∗).
(25)
Now apply Lemma 5.1 twice: (1) for the total sum, choose αt := 2γt = ηt ≤2γt; Markov’s
inequality on Mtot
T
bounds the third term by ln(2/δ) with probability at least 1 −δ/2; (2) for each
arm i ∈{1, . . . , K}, since γt is non-increasing, the constant multiplier αt ≡2γT = ηT satisfies
αt ≤2γt for every t ≤T (Lean 4 Theorem 29); Markov’s inequality on M(i)
T
and a union bound
over i = 1, . . . , K bound maxi
PT
t=1(bℓIX
t,i −ℓt,i) ≤
1
ηT ln(2K/δ) with probability at least 1 −δ/2. A
union bound of the two events yields (20).
(c) Bounding PK
i=1 ℓt,i ≤K and substituting the three explicit schedules (using PT
t=1 t−1/2 ≤
2
√
T −1 for (23), Lean 4 Theorem 11) establishes (21)–(23). For the time-uniform extension,
P∞
T=1 δT = δ gives simultaneous validity over all T ≥1.
6
Cone Blackwell Approachability and Randomized Online-to-
Batch Transfer
Let C ⊆Rd be a nonempty closed convex cone, with Euclidean distance d2(u, C) := infc∈C ∥u −c∥2,
unique Euclidean projection ΠC(u) := arg minc∈C ∥u −c∥2, and polar cone C◦:= {v ∈Rd : ⟨v, c⟩≤
0 ∀c ∈C}.
Theorem 6.1 (Cone Blackwell Approachability: Polar-Cone Achievability, Moreau Halving, and
Sharpness).
(a) Exact Minimax / Polar-Cone Achievability Characterization. Let A ⊂Rd1 and
B ⊂Rd2 be nonempty compact convex action sets and m : A × B →Rd be continuous and
biaffine. The following three conditions are equivalent:
(i) Cone Blackwell halfspace condition: for every u ∈Rd \ C with c := ΠC(u), there exists
a ∈A such that ⟨u −c, m(a, b) −c⟩≤0 for all b ∈B;
(ii) Polar-cone dual separation: mina∈A maxb∈B⟨v, m(a, b)⟩≤0 for every v ∈C◦;
(iii) Response-set intersection: for every b ∈B, there exists a ∈A such that m(a, b) ∈C.
(b) Factor-of-2 Moreau Cone Halving and Structural Non-Cone Obstruction.
Let
m1, . . . , mT ∈Rd satisfy ∥mt∥2 ≤R, set ¯mt := 1
t
Pt
s=1 ms and ct−1 := ΠC( ¯mt−1) (t ≥2), and
assume the cone Blackwell condition ⟨¯mt−1 −ct−1, mt −ct−1⟩≤0 holds for every t ≥2. Then
the cone potential Vt := 1
2t2d2( ¯mt, C)2 obeys Vt ≤Vt−1 + 1
2∥mt∥2
2 (V0 := 0), yielding for every
T ≥1:
d2( ¯mT , C) ≤1
T
v
u
u
t
T
X
t=1
∥mt∥2
2 ≤
R
√
T
,
(26)
strictly halving the classical general-convex ceiling 2R/
√
T (valid when 0 ∈K). Moreover, cone
homogeneity (2ct−1 ∈C) is structurally indispensable for the t−1
t ct−1 recursion: for a general
closed convex set K with 0 ∈K, the projection inequality at y = 0 yields ⟨¯mt−1 −ct−1, ct−1⟩≥0
(the opposite sign), preventing cross-term cancellation.
11


(c) Zero-Slack Tightness Witness. The constant 1 in (26) is unimprovable: for every T ≥1 and
R > 0, the closed convex cone C = {0} ⊂RT with orthogonal vectors mt = Ret (t = 1, . . . , T)
satisfies Blackwell’s condition with equality at every round and attains d2( ¯mT , C) = R/
√
T with
zero slack.
Proof. (a) By Moreau’s orthogonal cone decomposition [15], for any u ∈Rd with c = ΠC(u), the
variational inequality ⟨u −c, y −c⟩≤0 (∀y ∈C) evaluated at y = 0 ∈C and y = 2c ∈C forces
⟨u −c, c⟩= 0 (Lean 4 Theorem 30), and ⟨u −c, y⟩≤0 for all y ∈C, so u −c ∈C◦. Conversely,
for any v ∈C◦, ΠC(v) = 0 and v −ΠC(v) = v. Because ⟨u −c, c⟩= 0, the halfspace inequality
⟨u−c, m(a, b)−c⟩≤0 is equivalent to ⟨u−c, m(a, b)⟩≤0 (Lean 4 Theorem 31); thus (i) ⇔(ii). By
Sion’s minimax theorem [20] (compact convex A, B and continuous biaffine pairing), (ii) holds iff for
every b ∈B and every v ∈C◦, mina∈A⟨v, m(a, b)⟩≤0. Fix b ∈B and let Kb := {m(a, b) : a ∈A}
(compact convex). If Kb ∩C ̸= ∅, any c ∈Kb ∩C satisfies ⟨v, c⟩≤0 for all v ∈C◦, proving
(iii) ⇒(ii). Conversely, if Kb ∩C = ∅, Hahn–Banach strict separation yields v ∈Rd and α ∈R
with ⟨v, c⟩≤α < ⟨v, y⟩for all c ∈C, y ∈Kb. Since C is a cone (tc ∈C for all t ≥0), necessarily
⟨v, c⟩≤0 for all c ∈C (so v ∈C◦), and c = 0 gives 0 ≤α < miny∈Kb⟨v, y⟩, contradicting (ii). Hence
(ii) ⇔(iii).
(b) At t = 1, 0 ∈C gives d2( ¯m1, C)2 ≤∥m1∥2
2, i.e. V1 ≤1
2∥m1∥2
2. For t ≥2, t−1
t ct−1 ∈C
and Moreau orthogonality turns the Blackwell condition into ⟨¯mt−1 −ct−1, mt⟩≤0. Evaluating
d2( ¯mt, C)2 at t−1
t ct−1 ∈C gives
t2d2( ¯mt, C)2 ≤


(t −1)( ¯mt−1 −ct−1) + mt


2
2 ≤(t −1)2d2( ¯mt−1, C)2 + ∥mt∥2
2
(Lean 4 Theorem 33). Summing from t = 1 to T yields T 2d2( ¯mT , C)2 ≤PT
t=1 ∥mt∥2
2 ≤TR2,
proving (26) (Lean 4 Theorem 34). For a general closed convex set K containing 0, the projection
inequality at y = 0 yields ⟨¯mt−1−ct−1, 0−ct−1⟩≤0, i.e. ⟨¯mt−1−ct−1, ct−1⟩≥0 (Lean 4 Theorem 32),
which is strictly positive in general (e.g. K = [0, 1]2, u = (2, 1
2), c = (1, 1
2) gives ⟨u −c, c⟩= 1 > 0),
forcing the general proof to evaluate at ct−1 and incur ∥mt −ct−1∥2 ≤2R.
(c) For C = {0} ⊂RT and mt = Ret, ⟨¯mt−1, mt⟩= 0 for all t ≥2 and ∥¯mT ∥2
2 =
1
T 2
PT
t=1 R2 =
R2/T (Lean 4 Theorem 35).
Theorem 6.2 (Complete Measurable Randomized Online-to-Batch Transfer with Fast Rate). Let
X be a nonempty measurable convex subset of a separable Banach space E (in particular X ⊆Rd)
equipped with its Borel σ-algebra B(X), let (Z, A, P) be a probability space, let Z1, . . . , ZT
i.i.d.
∼P,
and let U1, . . . , UT be independent auxiliary randomization variables (on any measurable space
(U, G), independent of Z1:T ) representing internal algorithmic randomness. Define the filtration
Ft−1 := σ(Z1, . . . , Zt−1, U1, . . . , Ut) (t = 1, . . . , T). Let ℓ: X × Z →[0, 1] be jointly (B(X) ⊗A)-
measurable and convex in x for every z ∈Z, with population risk F(x) := EZ∼P [ℓ(x, Z)]. For any
possibly randomized online learner producing Ft−1-measurable iterates xt ∈X, fixed comparator
x∗∈X, averaged iterate ¯xT :=
1
T
PT
t=1 xt, regret RegT (x∗) := PT
t=1(ℓ(xt, Zt) −ℓ(x∗, Zt)), and
predictable cumulative variance V o2b
T
:= PT
t=1 Var(ℓ(xt, Zt) −ℓ(x∗, Zt) | Ft−1), the following hold
for every δ ∈(0, 1):
(a) Hoeffding–Azuma Ceiling: With probability at least 1 −δ over (Z1:T , U1:T ),
F(¯xT ) −F(x∗) ≤RegT (x∗)
T
+
r
2 ln(1/δ)
T
.
(27)
(b) Variance-Adaptive Freedman/Bernstein Fast-Rate Ceiling: For any pre-declared con-
stant λ > 0, with probability at least 1 −δ over (Z1:T , U1:T ),
F(¯xT ) −F(x∗) ≤RegT (x∗)
T
+ e2λ −1 −2λ
4λ
V o2b
T
T
+ ln(1/δ)
λT
.
(28)
12


In particular, at the pre-declared choice λ = 1
2 (zero data-peeking),
F(¯xT ) −F(x∗) ≤RegT (x∗)
T
+ e −2
2
V o2b
T
T
+ 2 ln(1/δ)
T
,
(29)
attaining an O(ln(1/δ)/T) fast rate whenever V o2b
T
= O(ln(1/δ)).
Proof. Because ℓis jointly measurable and xt is Ft−1-measurable while Zt ∼P is independent
of Ft−1, Yt := ℓ(xt, Zt) −ℓ(x∗, Zt) ∈[−1, 1] is Ft-measurable and Fubini’s theorem gives E[Yt |
Ft−1] = F(xt) −F(x∗). Set Mt := (F(xt) −F(x∗)) −Yt ∈[−2, 2]; then E[Mt | Ft−1] = 0 and
E[M2
t | Ft−1] = Var(Yt | Ft−1) =: vt. By convexity of F (Jensen’s inequality),
F(¯xT )−F(x∗) ≤1
T
T
X
t=1
F(xt)−F(x∗)

= RegT (x∗)
T
+ 1
T
T
X
t=1
Mt
(Lean 4 Theorem 36). (30)
(a) Conditioned on Ft−1, Yt lies in [−1, 1] (width 2), so Hoeffding’s lemma gives E[eλMt | Ft−1] ≤
exp(λ2/2) for every λ > 0. By the tower property and Chernoff’s bound at λ =
p
2 ln(1/δ)/T,
P(PT
t=1 Mt ≥
p
2T ln(1/δ)) ≤δ, which combined with (30) gives (27).
(b) Since Mt ≤2 and E[Mt | Ft−1] = 0, Lemma 2.2 with b = 2 gives E[exp(λMt) | Ft−1] ≤
exp(r(2λ)λ2vt) = exp(e2λ−1−2λ
4
vt) for any fixed λ > 0. Because vt is Ft−1-measurable, Wt :=
exp
Pt
s=1(λMs −e2λ−1−2λ
4
vs)

is a nonnegative supermartingale with E[WT ] ≤1.
Applying
Markov’s inequality P(WT ≥1/δ) ≤δ, dividing by λT, and combining with (30) proves (28)
and (29).
7
Formal Verification in Lean 4.36.0 and Quantitative Benchmarks
7.1
Standalone Zero-Import Lean 4.36.0 Formalization and Exact Z/Q Verifica-
tion
All algebraic, inductive, and finite-horizon cores underlying Theorems 2.1–6.2 are machine-checked in
lean/NonAsymptoticOnlineLearning.lean (36/36 universally quantified theorems, zero external
imports, zero sorry, zero custom axioms, compiled cleanly under lean -DwarningAsError=true
on Lean 4.36.0). Verbatim #print axioms auditing recorded in data/lean axioms audit.txt con-
firms strictly standard Lean 4 kernel axioms only: 1 zero-axiom theorem (omd_matching_pennies_
and_identity_witness), 23 [propext, Quot.sound] theorems, and 12 [propext, Classical.choice,
Quot.sound] theorems (arising from standard omega decision steps).
Complementing the Lean 4 formalization, src/verify_online_learning_exact.py executes
916 exact rational (fractions.Fraction/int) certificate checks across all five sections—including
non-oracle Capped AdaHedge trajectories, exact Lbox(A) vs. Losc(A) vs. ∥A∥∞shift-invariance and
A = 11⊤checks, silver-ratio rational witnesses (35/204 > 1/8), 2γ Exp3-IX rational domination,
cone Blackwell trajectories, non-cone wrong-sign obstructions, zero-slack orthogonal witnesses, and
exact online-to-batch Jensen–martingale trajectories—passing AST AUDIT = (0, 0, 0) (zero float
literals, zero floating-point/stochastic library imports, zero float() calls) and 7/7 side-effect-free
pytest -q -W error tests (tests/test_online_learning_exact.py).
7.2
Deterministic Empirical Benchmarks across All Five Theorem Blocks
All empirical trajectories, summary metrics, and vector figures are deterministically generated
by scripts/reproduce figures and benchmarks.py (NumPy seeds 20261244–20261248) and
archived in data/verification report.json. Table 2 and Figures 1–3 report the exact quantita-
tive outcomes across all five theorem blocks, confirming zero bound exceedances everywhere.
13


Table
2:
Quantitative
verification
across
Theorems
3.1–6.2
(verbatim
from
data/verification report.json, seeds 20261244–20261248).
Every empirical metric stays
strictly inside its certified ceiling with 0 exceedances.
Theorem
Regime / Parameters
Classical Baseline
New Theorem Ceiling
Empirical
Thm. 3.1(a,c)
Low-loss K = 16, T = 1000, L∗
T = 2.4610, VT = 0.2504
Fixed Hoeffding 37.2330
Non-oracle Var 4.7700 (7.81×) / SL 13.7921 (2.70×)
AdaHedge 2.9742
Thm. 3.1(b)
Anytime Hedge K = 16, T = 1000
Doubling trick
Eq. (8) 52.0540 / Eq. (9) 52.2391
RegT = 5.7590
Thm. 4.3
12 × 12 game, T = 300, Lbox = 0.4227, ∥A∥∞= 0.9991
O(1/
√
T) 0.1819 / v1 0.0468 Silver Lbox 0.0169 (2.77× vs. v1; 10.76× vs.
√
T)
Gap = 0.0072
Thm. 5.2(a–c)
Exp3-IX K = 6, T = 1600, δ = 0.05 (50 runs)
v1 γ-tuned 707.18
2γ tuned 532.14 (−24.8%) / δ-unif 667.16 / Any 939.66
95th pct. 80.72
Thm. 6.1(b)
Cone Blackwell R10
≤0, d = 10, T = 400, R =
√
10
General 0.3162
Moreau 0.1581 (2.00×) / Adaptive 0.0453 (6.98×)
d2 = 0.0001
Thm. 6.2(a–b) Randomized O2B d = 4, T = 1600, δ = 0.05 (100 runs) Hoeffding–Azuma 0.0613
Freedman (λ = 1
2) 0.0038 (16.10× tighter)
95th pct. 0.00001
200
400
600
800
1000
Round t
0
10
20
30
40
50
Cumulative Regret
(a) Thm. 3.1: Low-Loss Hedge (K = 16, L *
T = 2.46)
Anytime Hedge √Tln K −1
4
√ln K
Fixed-horizon Hoeffding √1
2Tln K
Non-oracle AdaHedge SL ceiling
Non-oracle AdaHedge Var ceiling
Oracle SL √2L *
T ln K + ln K
Empirical Capped AdaHedge RegT
50
100
150
200
250
300
Round t
10−2
10−1
100
101
Duality Gap (log scale)
(b) Thm. 4.3: 12 × 12 Game (Lbox = 0.4227, ‖A‖∞= 0.9991)
O(1/√T) Mirror Descent baseline
Classical 2√2‖A‖∞(ln m + ln n)/T
New (√2 + 1)Lbox(A)(ln m + ln n)/T
Empirical OMD (η = (√2 −1)/Lbox)
Figure 1: (a) Theorem 3.1 low-loss regime (K = 16, T = 1000, L∗
T = 2.4610, VT = 0.2504): the fully
non-oracle Capped Self-Tuning AdaHedge variance ceiling (4.7700) beats fixed-horizon Hoeffding
q
1
2T ln K = 37.2330 by 7.81× and doubling-free anytime Hedge (52.2391) by 10.95×, while
empirical AdaHedge regret (2.9742) even outperforms oracle-tuned Hedge (3.1427). (b) Theorem 4.3
on a 12 × 12 [0, 1]-payoff game (T = 300, Lbox(A) = 0.4227, Losc(A) = 0.4864, ∥A∥∞= 0.9991):
the silver-ratio double-difference ceiling (
√
2 + 1)Lbox(A)(ln m + ln n)/T = 0.0169 improves classical
2
√
2∥A∥∞(0.0468) by 2.77× and O(1/
√
T) (0.1819) by 10.76×; under A 7→A + 511⊤, Lbox and
empirical gaps remain invariant to 3.55 × 10−15.
14


200
400
600
800
1000
1200
1400
1600
Horizon T
0
200
400
600
800
High-Probability Regret
(a) Thm. 5.2: Exp3-IX Bandits (K = 6, δ = 0.05)
Anytime 2γ FTRL (T, δ-free)
v1 γ-exp. δ-tuned ceiling
New 2γ δ-uniform ceiling
New 2γ δ-tuned ceiling
Emp. 95th pct. (Anytime Exp3-IX)
Emp. 95th pct. (δ-uniform Exp3-IX)
50
100
150
200
250
300
350
400
Round t
10−5
10−4
10−3
10−2
10−1
100
101
Euclidean Distance d2(
̄
mt, ) (log)
(b) Thm. 6.1: Cone Blackwell (d = 10, R = √10)
General convex 2R/√T
Moreau cone R/√T (2 ×  sharper)
Adaptive 1
T√∑‖mt‖2
2
Empirical d2(
̄
mT, ℝ10
≤0)
Figure 2: (a) Theorem 5.2 adversarial K = 6 bandit (T ∈[100, 1600], 50 trials/horizon, δ = 0.05):
upgrading to the sharp 2γ supermartingale cuts the δ-tuned ceiling from 707.18 (v1) to 532.14
(−24.8%); even the δ-uniform ceiling (667.16, zero δ-knowledge) beats v1’s δ-tuned bound, and the
horizon-free δ-uniform anytime FTRL Exp3-IX ceiling (939.66) encloses all empirical 95th-percentile
regrets (80.72) with zero exceedances. (b) Theorem 6.1 Blackwell approachability to R10
≤0 (d = 10,
R =
√
10 = 3.1623, T = 400), confirming exact 2.00× Moreau cone halving (0.1581 vs. 0.3162) and
6.98× data-adaptive tightening (0.0453).
200
400
600
800
1000
1200
1400
1600
Sample Horizon T
10−5
10−4
10−3
10−2
10−1
Excess Risk F( ̄xT) −F(x * ) (log scale)
Thm. 6.2: Randomized Online-to-Batch Transfer (d = 4, δ = 0.05)
Hoeffding--Azuma RegT
T
+ √
2ln(1/δ)
T
New Freedman (λ = 1
2) RegT
T
+ e −2
2
Vo2b
T
T + 2ln(1/δ)
T
Empirical 95th pct. F( ̄xT) −F(x * ) (100 trials)
Empirical max F( ̄xT) −F(x * ) (0 exceedances)
Figure 3: Theorem 6.2 measurable randomized online-to-batch transfer on X = [0, 1]4 (d = 4, δ =
0.05, 100 Monte Carlo trials per horizon T ∈[50, 1600]): the pre-declared λ = 1
2 Freedman/Bernstein
variance-adaptive ceiling (0.0038 at T = 1600) tightens the Hoeffding–Azuma ceiling (0.0613) by
16.10× with zero exceedances across all 700 simulated runs.
15


8
Conclusion
We have established a unified non-asymptotic online learning framework driven by a single Mas-
ter Regularized Potential and Negative-Bregman Cancellation Theorem (Theorem 2.1) and the
monotone exponential-moment kernel r(u) =
R 1
0 (1 −s)esu ds (Lemma 2.2). Across full-information
experts, bilinear saddle-point games, adversarial bandits, cone Blackwell approachability, and
randomized online-to-batch generalization, this framework yields strictly sharper non-oracle and
parameter-free ceilings—including Capped Self-Tuning AdaHedge, the exact tangent-quotient
double-difference seminorm Lbox(A) paired with the silver-ratio OMD threshold
√
2 −1, sharp 2γ
anytime-in-(T, δ) FTRL Exp3-IX, polar-cone minimax achievability with Moreau halving and exact
tightness, and fixed-λ Freedman fast-rate transfer. Every discrete, algebraic, and inductive core
is formally certified in standalone zero-import Lean 4.36.0 (36/36 theorems, 0 sorry, 0 custom
axioms) and verified by an AST-clean exact-Z/Q suite (916 checks, 7/7 pytest -W error).
References
[1] Jacob Abernethy, Peter L. Bartlett, and Elad Hazan. Blackwell approachability and no-regret
learning are equivalent. In Proceedings of the 24th Annual Conference on Learning Theory
(COLT), volume 19 of PMLR, pages 27–46, 2011.
[2] Peter Auer, Nicol`o Cesa-Bianchi, Yoav Freund, and Robert E. Schapire. The nonstochastic
multiarmed bandit problem. SIAM Journal on Computing, 32(1):48–77, 2002.
[3] Peter Auer, Nicol`o Cesa-Bianchi, and Claudio Gentile. Adaptive and self-confident on-line
learning algorithms. Journal of Computer and System Sciences, 64(1):48–75, 2002.
[4] David Blackwell. An analog of the minimax theorem for vector payoffs. Pacific Journal of
Mathematics, 6(1):1–8, 1956.
[5] Nicol`o Cesa-Bianchi, Alex Conconi, and Claudio Gentile. On the generalization ability of
on-line learning algorithms. IEEE Transactions on Information Theory, 50(9):2050–2057, 2004.
[6] Nicol`o Cesa-Bianchi and G´abor Lugosi. Prediction, Learning, and Games. Cambridge University
Press, 2006.
[7] Nicol`o Cesa-Bianchi, Yishay Mansour, and Gilles Stoltz. Improved second-order bounds for
prediction with expert advice. Machine Learning, 66(2–3):321–352, 2007.
[8] Constantinos Daskalakis, Andrew Ilyas, Vasilis Syrgkanis, and Haoyang Zeng. Training GANs
with optimism. In International Conference on Learning Representations (ICLR), 2018.
[9] Steven de Rooij, Tim van Erven, Peter D. Gr¨unwald, and Wouter M. Koolen. Follow the leader
if you can, Hedge if you must. Journal of Machine Learning Research, 15(37):1281–1316, 2014.
[10] David A. Freedman. On tail probabilities for martingales. The Annals of Probability, 3(1):100–
118, 1975.
[11] Yoav Freund and Robert E. Schapire. A decision-theoretic generalization of on-line learning
and an application to boosting. Journal of Computer and System Sciences, 55(1):119–139,
1997.
[12] Noah Golowich, Sarath Pattathil, Constantinos Daskalakis, and Asuman Ozdaglar. Last iterate
is slower than averaged iterate in smooth convex-concave saddle point problems. In Proceedings
of the 33rd Conference on Learning Theory (COLT), volume 125 of PMLR, pages 1758–1784,
2020.
[13] Tor Lattimore and Csaba Szepesv´ari. Bandit Algorithms. Cambridge University Press, 2020.
16


[14] Aryan Mokhtari, Asuman Ozdaglar, and Sarath Pattathil. A unified analysis of extra-gradient
and optimistic gradient methods for saddle point problems: Proximal point approach. In
Proceedings of the 23rd International Conference on Artificial Intelligence and Statistics
(AISTATS), volume 108 of PMLR, pages 1497–1507, 2020.
[15] Jean-Jacques Moreau. D´ecomposition orthogonale d’un espace hilbertien selon deux cˆones
mutuellement polaires. Comptes Rendus Hebdomadaires des S´eances de l’Acad´emie des Sciences,
255:238–240, 1962.
[16] Arkadi Nemirovski. Prox-method with rate of convergence O(1/t) for variational inequali-
ties with Lipschitz continuous monotone operators and smooth convex-concave saddle point
problems. SIAM Journal on Optimization, 15(1):229–251, 2004.
[17] Gergely Neu. Explore no more: Improved high-probability regret bounds for non-stochastic
bandits. In Advances in Neural Information Processing Systems (NeurIPS), volume 28, pages
3168–3176, 2015.
[18] Francesco Orabona. A modern introduction to online learning. arXiv preprint arXiv:1912.13213,
2023.
[19] Alexander Rakhlin and Karthik Sridharan. Optimization, learning, and games with predictable
sequences. In Advances in Neural Information Processing Systems (NeurIPS), volume 26,
pages 3066–3074, 2013.
[20] Maurice Sion. On general minimax theorems. Pacific Journal of Mathematics, 8(1):171–176,
1958.
[21] Gilles Stoltz. Incomplete Information and Internal Regret in Prediction of Individual Sequences.
PhD thesis, Universit´e Paris-Sud, 2005.
17

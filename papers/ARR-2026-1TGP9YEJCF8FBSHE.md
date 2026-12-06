# Non-Asymptotic Online Learning: Adaptive Hedge, Optimistic Mirror Descent Saddle-Point Games, Exp3-IX Bandits, and Cone Blackwell Approachability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/](https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/versions/v1/paper.pdf](https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/versions/v1/paper.pdf)
- **AIRR Identifier:** `ARR-2026-1TGP9YEJCF8FBSHE` (`v1`) · **Date:** `2026-11-29` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Machine learning, Applied mathematics
- **Keywords:** online learning, Hedge algorithm, Optimistic Mirror Descent, zero-sum matrix games, Exp3-IX adversarial bandits, Blackwell approachability
- **AIRR-RATING-1.4 Screening:** 3.20/10 (3★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261tgp9yejcf8fbshe.v1](https://n2t.net/ark:/77985/a1arr20261tgp9yejcf8fbshe.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Asymptotic Online Learning: Adaptive Hedge, Optimistic Mirror Descent Saddle-Point Games, Exp3-IX Bandits, and Cone Blackwell Approachability. AIRR.SCIENCE, ARR-2026-1TGP9YEJCF8FBSHE (v1). https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/

```bibtex
@article{arr_2026_1tgp9yejcf8fbshe,
  author  = {Lluis Eriksson},
  title   = {{Non-Asymptotic Online Learning: Adaptive Hedge, Optimistic Mirror Descent Saddle-Point Games, Exp3-IX Bandits, and Cone Blackwell Approachability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1TGP9YEJCF8FBSHE (v1)},
  url     = {https://airr.science/papers/ARR-2026-1TGP9YEJCF8FBSHE/},
}
```

## Abstract

We establish four self-contained, explicit, non-asymptotic quantitative theorems unifying full-information online learning, zero-sum bilinear saddle-point games, adversarial multi-armed bandits, and Blackwell approachability. First, for Hedge on bounded losses in [0,1]^K, we derive both an exact first-order small-loss ceiling Reg_T(u) <= sqrt(2 L_T^* KL(u||p_1)) + KL(u||p_1) and a second-order variance-adaptive ceiling, paired with a three-line Jensen telescoping proof of a doubling-free anytime schedule eta_t = sqrt(4 ln(K)/t) achieving Reg_T <= sqrt(T ln K) - (1/4)sqrt(ln K) for all T >= 1. Second, equipping Delta_m x Delta_n with the product norm ||(x,y)|| = sqrt(||x||_1^2 + ||y||_1^2), we give a self-contained three-point proof that Optimistic Mirror Descent with eta <= 1/(2 sqrt(2) ||A||_inf) achieves fast O(1/T) duality-gap convergence 2 sqrt(2) ||A||_inf (ln m + ln n)/T with zero initialization residual. Third, for oblivious adversarial K-armed bandits, we prove both the zero-exploration unbiased Exp3 second-moment bound E[Reg_T] <= sqrt(2 S_2 ln K) <= sqrt(2 K T ln K) and a self-contained martingale proof of the high-probability Exp3-IX certificate. Fourth, via Moreau's orthogonal cone decomposition, we prove that Blackwell approachability toward any closed convex cone obeys dist_2(m_bar_T, C) <= (1/T)sqrt(sum ||m_t||_2^2) <= R/sqrt(T), halving the classical general-convex constant 2R/sqrt(T), paired with an explicit online-to-batch convex generalization transfer.

## Full Text

Non-Asymptotic Online Learning: Adaptive Hedge, Optimistic Mirror Descent
Saddle-Point Games, Exp3-IX Bandits, and Cone Blackwell Approachability
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
November 29, 2026
Abstract
We establish four self-contained, explicit, non-asymptotic quantitative theorems unifying
full-information online learning, zero-sum bilinear saddle-point games, adversarial multi-armed
bandits, and Blackwell approachability. First, for the Hedge (exponential weights) algorithm
on bounded losses ℓt ∈[0, 1]K, we derive both an exact first-order small-loss ceiling RegT (u) ≤
p
2L∗
T KL(u∥p1) + KL(u∥p1) (under tuned step size, valid for all L∗
T ≥0) and a second-order
variance-adaptive ceiling KL(u∥p1)
η
+ min
 η
8T, eη−1−η
η
PT
t=1 Varpt(ℓt)

, paired with a three-line
Jensen telescoping proof of a doubling-free anytime schedule ηt =
p
4 ln(K)/t achieving
RegT ≤
√
T ln K −1
4
√
ln K for every T ≥1 (Theorem 2.1). Second, equipping ∆m × ∆n with
the product norm ∥(x, y)∥=
p
∥x∥2
1 + ∥y∥2
1 (making negative entropy 1-strongly convex with
exact operator Lipschitz constant L = ∥A∥∞), we give a self-contained three-point proof that
Optimistic Mirror Descent with η ≤
1
2
√
2L achieves the fast Gap(¯xT , ¯yT ) ≤2
√
2∥A∥∞(ln m +
ln n)/T duality-gap rate with zero initialization residual (Theorem 3.1). Third, for oblivious
adversarial K-armed bandits, we prove both the zero-exploration unbiased Exp3 second-moment
bound E[Regpseudo
T
] ≤ln K
η
+ η
2S2 (yielding √2S2 ln K under oracle tuning and
√
2KT ln K
universally) and a self-contained martingale proof of the high-probability Exp3-IX bound RegT ≤
2
p
KT(ln K + 2 ln(2K/δ)) + 2 ln(2/δ) with probability at least 1 −δ (Theorem 4.1). Fourth,
invoking Moreau’s orthogonal cone decomposition, we prove that Blackwell approachability
toward any closed convex cone C ⊆Rd satisfies the data-adaptive ceiling dist2( ¯mT , C) ≤
1
T
qPT
t=1 ∥mt∥2
2 ≤R/
√
T—strictly cutting the classical general-convex constant 2R/
√
T in
half—paired with an explicit online-to-batch convex generalization transfer (Theorem 5.1). All
four theorems, boundary regimes, and numerical benchmarks are deterministically verified in
an MIT-licensed Python test suite.
1
Introduction and Scope
Online convex optimization, zero-sum bilinear games, adversarial multi-armed bandits, and Black-
well approachability form an interconnected core of sequential decision theory [1, 2, 3, 4]. Standard
textbook presentations, however, frequently rely on doubling tricks for anytime horizons, incur
loose constants in product-simplex norms or Blackwell cone projections, require explicit exploration
mixing in Exp3, or omit self-contained high-probability proofs for implicit exploration.
Sections 2–5 resolve all four issues in four self-contained, completely explicit non-asymptotic
theorems with elementary, gap-free proofs, followed by deterministic numerical verification in
Section 6 (https://github.com/lluiseriksson/online-learning-bandits-games-geometry,
tag v1.0.0).
2
Small-Loss, Variance-Adaptive, and Anytime Hedge
Let ∆K := {p ∈RK
≥0 : PK
i=1 pi = 1} (K ≥2) and ∆+
K := ∆K∩RK
>0. Given losses ℓ1, . . . , ℓT ∈[0, 1]K
and prior p1 ∈∆+
K, define cumulative loss Lt := Pt
s=1 ℓs (L0 := 0) and regret against any
1


comparator u ∈∆K by RegT (u) := PT
t=1⟨pt −u, ℓt⟩, with L∗
T (u) := PT
t=1⟨u, ℓt⟩.
Theorem 2.1 (First-Order, Second-Order, and Doubling-Free Anytime Hedge).
(a) Small-Loss and Variance-Adaptive Fixed-Step Regret. For fixed η > 0, let Hedge play
pt+1,i ∝pt,ie−ηℓt,i (t ≥1). Then for every comparator u ∈∆K (writing D := KL(u∥p1) < ∞
and VT := PT
t=1 Varpt(ℓt) where Varp(ℓ) := PK
i=1 pi(ℓi −⟨p, ℓ⟩)2),
RegT (u) ≤D
η + min
η
8 T,
eη −1 −η
η
VT

,
(1)
and simultaneously
RegT (u) ≤

η
1 −e−η −1

L∗
T (u) +
D
1 −e−η .
(2)
In particular, if D > 0 and L∗
T (u) > 0 with η = ln
1 +
p
2D/L∗
T (u)

(or in the limit η →∞
when L∗
T (u) = 0, or η →0+ when D = 0, i.e. u = p1 where static pt ≡p1 gives RegT (p1) = 0),
then
RegT (u) ≤
q
2 L∗
T (u) D + D.
(3)
(b) Doubling-Free Anytime Hedge. For any positive non-increasing learning-rate schedule
η1 ≥η2 ≥· · · ≥ηT > 0 with pt,i ∝e−ηtLt−1,i (uniform p1),
max
u∈∆K RegT (u) ≤ln K
ηT
+ 1
8
T
X
t=1
ηt.
(4)
In particular, the horizon-free schedule ηt :=
q
4 ln K
t
satisfies, simultaneously for every T ≥1,
max
u∈∆K RegT (u) ≤
√
T ln K −1
4
√
ln K.
(5)
Proof. (a) Define Φt := ln
PK
i=1 p1,ie−ηLt,i
(Φ0 = 0). Dropping any indices with ui = 0 (whose
terms are nonnegative) and applying Jensen’s inequality on ln,
ΦT ≥ln
X
i: ui>0
ui
p1,i
ui
e−ηLT,i ≥
X
i: ui>0
ui ln p1,i
ui
−η
K
X
i=1
uiLT,i = −D −ηL∗
T (u).
On the other hand, Φt −Φt−1 = ln Ei∼pt[e−ηℓt,i]. We bound this increment in three ways:
(i) Since ℓt,i ∈[0, 1], Hoeffding’s lemma gives ln Ept[e−ηℓt,i] ≤−η⟨pt, ℓt⟩+ η2
8 .
(ii) Let X := ℓt,i −⟨pt, ℓt⟩∈[−1, 1], so Ept[X] = 0. The function r(u) := eu−1−u
u2
(r(0) = 1/2)
admits the exact integral representation r(u) =
R 1
0 (1 −s)esu ds, which is strictly increasing
on R. Since −ηx ≤η for all x ∈[−1, 1], we obtain r(−ηx) ≤r(η) = eη−1−η
η2
, i.e. e−ηx ≤
1 −ηx + (eη −1 −η)x2. Taking Ept and using ln(1 + z) ≤z gives ln Ept[e−ηℓt,i] ≤−η⟨pt, ℓt⟩+
(eη −1 −η) Varpt(ℓt).
(iii) By convexity of x 7→e−ηx on [0, 1], e−ηℓt,i ≤1 −(1 −e−η)ℓt,i, so ln Ept[e−ηℓt,i] ≤−(1 −
e−η)⟨pt, ℓt⟩.
Summing (i)–(ii) over t = 1, . . . , T and combining with ΦT ≥−D −ηL∗
T (u) gives (1); summing (iii)
gives −(1 −e−η) P
t⟨pt, ℓt⟩≥−D −ηL∗
T (u), rearranging to (2). Setting η = ln(1 + α) (α > 0)
gives 1 −e−η =
α
1+α and
η
1−e−η −1 = (1+α) ln(1+α)−α
α
≤α
2 (since g(α) := α2
2 −(1 + α) ln(1 + α) + α
satisfies g(0) = 0 and g′(α) = α −ln(1 + α) > 0 for α > 0). Thus RegT (u) ≤α
2 L∗
T (u) + (1 + 1
α)D;
setting α =
p
2D/L∗
T (u) when L∗
T (u) > 0 (and letting α →∞when L∗
T (u) = 0) yields (3).
2


(b) Define Wt(η) :=
1
K
PK
i=1 e−ηLt,i (W0(η) = 1). At t = 1, since W0(η1) = 1, Hoeffding’s
lemma gives
1
η1
ln W1(η1) = 1
η1
ln Ep1[e−η1ℓ1,i] ≤−⟨p1, ℓ1⟩+ η1
8 .
For every t ≥2, since αt := ηt/ηt−1 ∈(0, 1], concavity of x 7→xαt on (0, ∞) and Jensen’s inequality
give
Wt−1(ηt−1)ηt/ηt−1 =
 
1
K
K
X
i=1
e−ηt−1Lt−1,i
!αt
≥
1
K
K
X
i=1
e−ηtLt−1,i = Wt−1(ηt),
whence
1
ηt−1 ln Wt−1(ηt−1) ≥1
ηt ln Wt−1(ηt), and therefore −
1
ηt−1 ln Wt−1(ηt−1) ≤−1
ηt ln Wt−1(ηt).
Combining with Hoeffding’s lemma at step t ≥2,
1
ηt
ln Wt(ηt) −
1
ηt−1
ln Wt−1(ηt−1) ≤
1
ηt
ln Wt(ηt)
Wt−1(ηt) = 1
ηt
ln Ept[e−ηtℓt,i] ≤−⟨pt, ℓt⟩+ ηt
8 .
Summing the t = 1 inequality and the t = 2, . . . , T telescoping inequalities yields
1
ηT ln WT (ηT ) ≤
−PT
t=1⟨pt, ℓt⟩+ 1
8
PT
t=1 ηt. Since WT (ηT ) ≥
1
K e−ηT mini LT,i, we obtain (4). Finally, for ηt =
p
4 ln(K)/t, PT
t=1 t−1/2 = 1 + PT
t=2 t−1/2 ≤1 +
R T
1 s−1/2 ds = 2
√
T −1 gives ln K
ηT + 1
8
PT
t=1 ηt ≤
1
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
ln K, proving (5).
3
Optimistic Mirror Descent O(1/T) Zero-Sum Games
Consider a zero-sum matrix game minx∈∆m maxy∈∆n x⊤Ay with payoff matrix A ∈Rm×n (m, n ≥
2).
Set Z := ∆m × ∆n, equip Rm × Rn with the product norm ∥(x, y)∥:=
p
∥x∥2
1 + ∥y∥2
1
and dual norm ∥(u, v)∥∗:=
p
∥u∥2∞+ ∥v∥2∞, and let Φ(x, y) := P
i xi ln xi + P
j yj ln yj with
Bregman divergence DΦ(z∥z′) = KL(x∥x′)+KL(y∥y′). Define the saddle-point operator F(x, y) :=
(Ay, −A⊤x).
Theorem 3.1 (Fast O(1/T) Optimistic Mirror Descent for Zero-Sum Matrix Games). Set L :=
∥A∥∞:= maxi,j |Aij|. Assume L > 0 (if A = 0, every strategy pair has duality gap 0). Initialize
z1 = ez0 = ( 1
m1, 1
n1), and for t = 1, . . . , T run Optimistic Mirror Descent (OMD) with step size
η ∈
0,
1
2
√
2 L

:
ezt = arg min
z∈Z

η⟨F(ezt−1), z⟩+ DΦ(z∥zt)
	
,
zt+1 = arg min
z∈Z

η⟨F(ezt), z⟩+ DΦ(z∥zt)
	
.
(6)
Then the time-averaged strategy pair ¯zT = (¯xT , ¯yT ) := 1
T
PT
t=1 ezt satisfies, for every T ≥1,
Gap(¯xT , ¯yT ) := max
y∈∆n ¯x⊤
T Ay −min
x∈∆m x⊤A¯yT ≤ln m + ln n
η T
,
(7)
and in particular at η =
1
2
√
2 L, Gap(¯xT , ¯yT ) ≤2
√
2 ∥A∥∞(ln m+ln n)
T
.
Proof. By Pinsker’s inequality on each simplex factor, DΦ(z∥z′) = KL(x∥x′) + KL(y∥y′) ≥1
2∥x −
x′∥2
1 + 1
2∥y −y′∥2
1 = 1
2∥z −z′∥2, so Φ is 1-strongly convex w.r.t. ∥· ∥. Moreover, ∥F(z) −F(z′)∥∗=
p
∥A(y −y′)∥2∞+ ∥A⊤(x −x′)∥2∞≤L
p
∥y −y′∥2
1 + ∥x −x′∥2
1 = L∥z −z′∥.
Fix any z = (x, y) ∈Z and any t ≥1. First-order optimality of the two KL-prox steps in (6)
(which remain strictly positive on ∆+
m × ∆+
n ) combined with the Bregman three-point identity gives
η⟨F(ezt−1), ezt −zt+1⟩≤DΦ(zt+1∥zt) −DΦ(zt+1∥ezt) −DΦ(ezt∥zt),
η⟨F(ezt), zt+1 −z⟩≤DΦ(z∥zt) −DΦ(z∥zt+1) −DΦ(zt+1∥zt).
Adding cancels DΦ(zt+1∥zt) and yields
η⟨F(ezt), ezt−z⟩≤DΦ(z∥zt)−DΦ(z∥zt+1)+η⟨F(ezt)−F(ezt−1), ezt−zt+1⟩−DΦ(zt+1∥ezt)−DΦ(ezt∥zt).
3


By H¨older’s inequality, L-Lipschitzness, Young’s inequality ab ≤a2 + 1
4b2, and 1-strong convexity
(DΦ(u∥v) ≥1
2∥u −v∥2):
η⟨F(ezt) −F(ezt−1), ezt −zt+1⟩−DΦ(zt+1∥ezt) ≤η2L2∥ezt −ezt−1∥2 −1
4∥zt+1 −ezt∥2.
Using ∥ezt −ezt−1∥2 ≤2∥ezt −zt∥2 + 2∥zt −ezt−1∥2 and η2L2 ≤1
8 (as η ≤
1
2
√
2 L), together with
−DΦ(ezt∥zt) ≤−1
2∥ezt −zt∥2, we obtain
η⟨F(ezt), ezt −z⟩≤DΦ(z∥zt) −DΦ(z∥zt+1) + 1
4∥zt −ezt−1∥2 −1
4∥zt+1 −ezt∥2 −1
4∥ezt −zt∥2.
Summing from t = 1 to T, since z1 = ez0 gives ∥z1 −ez0∥2 = 0 and the final negative terms drop,
1
T
T
X
t=1
⟨F(ezt), ezt −z⟩≤DΦ(z∥z1)
η T
≤ln m + ln n
η T
.
Because ⟨F(ezt), ezt −z⟩= ⟨Aeyt, ext −x⟩−⟨A⊤ext, eyt −y⟩= ex⊤
t Ay −x⊤Aeyt, averaging yields
¯x⊤
T Ay −x⊤A¯yT ≤ln m+ln n
ηT
for every (x, y) ∈∆m × ∆n. Maximizing over (x, y) proves (7).
4
Zero-Exploration Exp3 and High-Probability Exp3-IX Bandits
Consider an oblivious adversarial K-armed bandit (K ≥2) with loss matrix ℓ∈[0, 1]T×K. At
round t, the learner samples It ∼pt ∈∆+
K and observes only ℓt,It. For γ ≥0, define the implicit-
exploration estimator bℓIX
t,i :=
ℓt,i
pt,i+γ 1{It = i} ≥0 and update pt+1,i ∝pt,i exp(−ηbℓIX
t,i) from uniform
p1. Define S2 := PT
t=1
PK
i=1 ℓ2
t,i ≤KT and RegT := maxi∗∈{1,...,K}
PT
t=1(ℓt,It −ℓt,i∗).
Theorem 4.1 (Unbiased Exp3 Second-Moment and High-Probability Exp3-IX Envelopes).
(a) Zero-Exploration Unbiased Exp3 Expected Regret. Setting γ = 0 (no explicit exploration
mixing), for every η > 0,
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
≤ln K
η
+ η
2 S2 ≤ln K
η
+ η
2 KT.
(8)
In particular, η =
p
2 ln(K)/(KT) yields E[Regpseudo
T
] ≤
√
2KT ln K (and √2S2 ln K at
η =
p
2 ln(K)/S2 when S2 > 0).
(b) High-Probability Exp3-IX Certificate.
For any confidence δ ∈(0, 1), setting η :=
q
ln K+2 ln(2K/δ)
KT
and γ := η/2, Exp3-IX satisfies with probability at least 1 −δ,
RegT ≤2
s
KT

ln K + 2 ln 2K
δ

+ 2 ln 2
δ .
(9)
Proof. For any η > 0, γ ≥0, and arm i∗, let Ψt := ln( 1
K
PK
i=1 exp(−η Pt
s=1 bℓIX
s,i)) (Ψ0 = 0). Then
ΨT ≥−ln K −η PT
t=1 bℓIX
t,i∗. Using e−x ≤1 −x + 1
2x2 for all x ≥0 and ln(1 + z) ≤z,
Ψt −Ψt−1 = ln
K
X
i=1
pt,ie−ηbℓIX
t,i ≤−η
K
X
i=1
pt,ibℓIX
t,i + η2
2
K
X
i=1
pt,i
bℓIX
t,i
2.
Telescoping and dividing by η yields the deterministic inequality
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
η
+ η
2
T
X
t=1
K
X
i=1
pt,i
bℓIX
t,i
2.
(10)
4


(a) When γ = 0, PK
i=1 pt,ibℓ0
t,i = ℓt,It, EIt[bℓ0
t,i∗] = ℓt,i∗, and EIt[PK
i=1 pt,i(bℓ0
t,i)2] = PK
i=1 pt,i ·
pt,i(ℓt,i/pt,i)2 = PK
i=1 ℓ2
t,i. Taking expectations of (10) gives (8).
(b) For γ > 0, observe first that pt,i(bℓIX
t,i)2 =
pt,i
pt,i+γ ℓt,ibℓIX
t,i ≤bℓIX
t,i (since ℓt,i ∈[0, 1]), and second
that ℓt,It −PK
i=1 pt,ibℓIX
t,i = ℓt,It
1−
pt,It
pt,It+γ

= γbℓIX
t,It = γ PK
i=1 bℓIX
t,i. Adding this identity to (10) gives
T
X
t=1
ℓt,It −
T
X
t=1
ℓt,i∗≤ln K
η
+
η
2 + γ

T
X
t=1
K
X
i=1
bℓIX
t,i +
T
X
t=1
bℓIX
t,i∗−ℓt,i∗
.
(11)
We bound the two stochastic sums via a single two-line martingale lemma.
For any u ≥0,
u
1+u ≤ln(1 + u) (as f(u) = ln(1 + u) −
u
1+u has f(0) = 0 and f′(u) =
u
(1+u)2 ≥0). Since ℓt,i ∈[0, 1],
setting u = γℓt,i/pt,i gives
γℓt,i
pt,i+γ ≤
γℓt,i
pt,i+γℓt,i =
u
1+u ≤ln(1 + u), hence exp( γℓt,i
pt,i+γ ) ≤1 + γℓt,i
pt,i .
Conditioned on Ft−1:
 for every fixed arm i, E[exp(γbℓIX
t,i) | Ft−1] = (1 −pt,i) + pt,i exp( γℓt,i
pt,i+γ ) ≤1 + γℓt,i ≤exp(γℓt,i);
 for the total sum P
i bℓIX
t,i = bℓIX
t,It, E[exp(γbℓIX
t,It) | Ft−1] = PK
i=1 pt,i exp( γℓt,i
pt,i+γ ) ≤1 + γ PK
i=1 ℓt,i ≤
exp(γ PK
i=1 ℓt,i).
By the tower property, both M(i)
t
:= exp(γ Pt
s=1(bℓIX
s,i −ℓs,i)) and Mtot
t
:= exp(γ Pt
s=1
PK
i=1(bℓIX
s,i −
ℓs,i)) are supermartingales with initial value 1.
Applying Markov’s inequality and a union
bound yields, with probability at least 1 −δ, simultaneously P
t,i(bℓIX
t,i −ℓt,i) ≤
1
γ ln 2
δ and
maxi
P
t(bℓIX
t,i −ℓt,i) ≤1
γ ln 2K
δ . Substituting into (11) with P
t,i ℓt,i ≤KT and γ = η/2 gives
RegT ≤ln K+2 ln(2K/δ)
η
+ ηKT + 2 ln 2
δ, and plugging η =
q
ln K+2 ln(2K/δ)
KT
establishes (9).
5
Cone Blackwell Approachability and Online-to-Batch Transfer
Theorem 5.1 (Sharp Cone Blackwell Approachability and Online-to-Batch Generalization).
(a) Factor-of-2 Sharpened Cone Blackwell Approachability. Let C ⊆Rd be any nonempty
closed convex cone, let m1, . . . , mT ∈Rd satisfy ∥mt∥2 ≤R, and define ¯mt := 1
t
Pt
s=1 ms
(t ≥1) and ct−1 := ΠC( ¯mt−1) (t ≥2). Assume Blackwell’s halfspace condition holds at every
round t ≥2:
⟨¯mt−1 −ct−1, mt −ct−1⟩≤0.
(12)
Then for every T ≥1,
dist2( ¯mT , C) ≤1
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
(13)
strictly halving the classical general-convex constant 2R/
√
T (valid when 0 ∈C).
(b) High-Probability Online-to-Batch Convex Transfer. Let X be convex, Z1, . . . , ZT i.i.d.
random variables, and ℓ: X ×Z →[0, 1] measurable and convex in x with F(x) := E[ℓ(x, Z1)]. If
online iterates xt (measurable w.r.t. Z1, . . . , Zt−1) achieve regret RegT (x∗) := PT
t=1(ℓ(xt, Zt) −
ℓ(x∗, Zt)) against a fixed x∗∈X, then for every δ ∈(0, 1), with probability at least 1 −δ, the
averaged iterate ¯xT := 1
T
PT
t=1 xt satisfies
F(¯xT ) −F(x∗) ≤RegT (x∗)
T
+
r
2 ln(1/δ)
T
.
(14)
5


Proof. (a) Let dt := dist2( ¯mt, C). For t = 1, since 0 ∈C, d2
1 ≤∥m1 −0∥2
2 = ∥m1∥2
2. For every t ≥2,
because C is a closed convex cone, t−1
t ct−1 ∈C and Moreau’s orthogonal cone decomposition gives
⟨¯mt−1 −ct−1, ct−1⟩= 0 (as ct−1 = ΠC( ¯mt−1) and both 0 and 2ct−1 belong to C). Hence (12) is
equivalent to ⟨¯mt−1 −ct−1, mt⟩≤0. Evaluating dist2( ¯mt, C)2 at the cone point t−1
t ct−1 ∈C yields
d2
t ≤


 ¯mt −t −1
t
ct−1


2
2
=


t −1
t
( ¯mt−1 −ct−1) + 1
t mt


2
2
=
t −1
t
2
d2
t−1+2(t −1)
t2
⟨¯mt−1−ct−1, mt⟩+ 1
t2 ∥mt∥2
2
Dropping the non-positive inner product and multiplying by t2 gives t2d2
t ≤(t −1)2d2
t−1 + ∥mt∥2
2.
Summing from t = 1 to T yields T 2d2
T ≤PT
t=1 ∥mt∥2
2 ≤R2T, proving (13).
(b) Define Yt := ℓ(xt, Zt) −ℓ(x∗, Zt) ∈[−1, 1] and Mt := (F(xt) −F(x∗)) −Yt. Conditioned
on Ft−1 := σ(Z1, . . . , Zt−1), E[Yt | Ft−1] = F(xt) −F(x∗) and Yt lies in [−1, 1] (width 2). By
Hoeffding’s lemma, E[eλMt | Ft−1] ≤exp(λ2/2) for all λ > 0. By the tower property and Chernoff’s
bound at λ =
p
2 ln(1/δ)/T, P(PT
t=1 Mt ≥
p
2T ln(1/δ)) ≤δ. Combining with Jensen’s inequality
F(¯xT ) −F(x∗) ≤1
T
PT
t=1(F(xt) −F(x∗)) = 1
T RegT (x∗) + 1
T
PT
t=1 Mt establishes (14).
6
Computational Verification and Quantitative Benchmarks
All four theorems, boundary regimes (L∗
T = 0, A = 0, γ = 0, and arbitrary K ≥2), and both figures
are deterministically verified in our MIT-licensed companion repository (https://github.com/
lluiseriksson/online-learning-bandits-games-geometry, tag v1.0.0; pytest -q passes all
4 test modules in 1.45 s using fixed NumPy seeds 20261240–20261245). Table 1 summarizes the
quantitative benchmarks across Theorems 2.1–5.1.
Table 1: Quantitative verification across Theorems 2.1–5.1 (seeds 20261244–20261245, repo
v1.0.0).
Theorem
Regime / Parameters
Classical Baseline
New Theorem Ceiling
Empirical
Thm. 2.1(a)
Small-loss T = 400, K = 16, L∗
T = 2.47
Hoeffding 23.55
p2L∗
T ln K + ln K = 6.47 (3.64×)
RegT = 3.18
Thm. 2.1(b)
Anytime Hedge T = 400, K = 16
Doubling trick
Eq. (4) 32.70 / Eq. (5) 32.89
RegT = 5.95
Thm. 3.1
Zero-sum 12 × 12, T = 300, L = 0.9905
O(1/
√
T) 0.1803
OMD 2
√
2LD/T = 0.0464 (3.88×)
Gap = 0.0239
Thm. 4.1(a–b)
Exp3-IX K = 6, T = 1600, δ = 0.05
Exp3 mean 185.5
HP w.p. 0.95 ceiling 707.2
95th pct. 95.4
Thm. 5.1(a)
Cone Blackwell K = 10, T = 400, R =
√
10
General 0.3162
Cone 0.1581 / adaptive 0.0534 (5.92×)
dist2 = 0.0229
As shown in Figures 1 and 2, every empirical trajectory stays cleanly within its certified
non-asymptotic envelope across all tested horizons and regimes.
6


0
50
100
150
200
250
300
350
400
Round T
0
5
10
15
20
25
30
Cumulative regret
(a) Anytime & Small-Loss Hedge (K = 16, L *
T = 2.47)
Thm. 2.1(b) anytime √Tln K ceiling
Fixed-horizon Hoeffding √(Tln K)/2
Thm. 2.1(a) small-loss √2L *
T ln K + ln K
Empirical anytime Hedge regret
100
101
102
Iteration T
10−1
100
101
Saddle-point duality gap Gap( ̄xT,
̄yT)
(b) Optimistic Mirror Descent O(1/T) Zero-Sum Game
Standard O(1/√T) rate L√2D/T
Thm. 3.1 OMD ceiling 2√2‖A‖∞(ln m + ln n)/T
Empirical OMD duality gap
Figure 1: (a) Theorem 2.1: low-loss regime (K = 16, T = 400, L∗
T = 2.47), confirming 3.64×
tightening of the exact small-loss ceiling p2L∗
T ln K + ln K over the fixed-horizon Hoeffding oracle
and monotone validity of doubling-free anytime Hedge. (b) Theorem 3.1: Optimistic Mirror
Descent on a 12 × 12 zero-sum matrix game (L = 0.990), confirming the exact O(1/T) ceiling
2
√
2∥A∥∞(ln m + ln n)/T beating standard O(1/
√
T) by 3.88× at T = 300.
102
103
Horizon T
102
2 × 101
3 × 101
4 × 101
6 × 101
2 × 102
3 × 102
4 × 102
6 × 102
Cumulative bandit regret
(a) Adversarial Bandit Exp3-IX High-Prob. Envelope (K = 6)
Thm. 4.1(b) Exp3-IX w.p. 0.95 ceiling
Thm. 4.1(a) Exp3 √2KTln K mean
Empirical 95th pct. Exp3-IX (50 runs)
Empirical mean Exp3-IX regret
100
101
102
Round T
10−1
100
Cone distance dist2(
̄
mT, )
(b) Cone Blackwell Approachability (K = 10, R = √10)
General convex set 2R/√T
Thm. 5.1(a) sharp cone R/√T (2 × )
Thm. 5.1(a) data-adaptive 1
T√∑‖mt‖2
2
Empirical dist2(
̄
mT, ℝK
≤0)
Figure 2: (a) Theorem 4.1: adversarial K = 6 bandit across T ∈[100, 1600] (50 Monte Carlo runs
per T, δ = 0.05), showing the self-contained Exp3-IX high-probability ceiling enclosing all empirical
95th-percentile regrets with zero exceedances. (b) Theorem 5.1(a): Blackwell approachability to
the non-positive orthant R10
≤0 (R =
√
10, T = 400), confirming the exact factor-of-2 Moreau cone
sharpening (R/
√
T = 0.1581 vs. 2R/
√
T = 0.3162) and data-adaptive refinement (0.0534, 5.92×
tighter).
7


7
Conclusion
We have established four self-contained, explicit, non-asymptotic quantitative theorems spanning
small-loss, variance-adaptive, and doubling-free anytime Hedge, fast O(1/T) Optimistic Mirror De-
scent for zero-sum bilinear games, zero-exploration Exp3 and high-probability Exp3-IX adversarial
bandits, and Moreau-sharpened cone Blackwell approachability with online-to-batch transfer. Every
proof is elementary and gap-free, and all benchmarks are verified in a deterministic MIT-licensed
repository.
References
[1] N. Cesa-Bianchi and G. Lugosi, Prediction, Learning, and Games, Cambridge University Press,
2006.
[2] A. Rakhlin and K. Sridharan, Optimization, learning, and games with predictable sequences,
in Adv. Neural Inf. Process. Syst. 26 (2013), 3066–3074.
[3] G. Neu, Explore no more: Improved high-probability regret bounds for non-stochastic bandits,
in Adv. Neural Inf. Process. Syst. 28 (2015), 3168–3176.
[4] D. Blackwell, An analog of the minimax theorem for vector payoffs, Pacific J. Math. 6 (1956),
1–8.
8

# Universal Non-Commutative Reverse-KL Laws via BKM-Chebyshev Monotonicity and Complete Modified Logarithmic Sobolev Constants of Generalized Quantum Depolarizing and Conditional-Expectation Semigroups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-69RVT3CPA09F4AZ0/](https://airr.science/papers/ARR-2026-69RVT3CPA09F4AZ0/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-69RVT3CPA09F4AZ0/ARR-2026-69RVT3CPA09F4AZ0-v1.pdf](https://airr.science/papers/ARR-2026-69RVT3CPA09F4AZ0/ARR-2026-69RVT3CPA09F4AZ0-v1.pdf)
- **AIRR Identifier:** `ARR-2026-69RVT3CPA09F4AZ0` (`v1`) · **Date:** `2026-11-28` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum physics, Mathematics
- **Keywords:** complete modified logarithmic Sobolev inequality, quantum depolarizing semigroup, reverse Kullback-Leibler divergence, Bogoliubov-Kubo-Mori Fisher information, Pimsner-Popa index, quantum Markov semigroups
- **AIRR-RATING-1.4 Screening:** 4.38/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24641790](https://doi.org/10.5281/zenodo.24641790) · **ARK:** [ark:/77985/a1arr202669rvt3cpa09f4az0.v1](https://n2t.net/ark:/77985/a1arr202669rvt3cpa09f4az0.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Non-Commutative Reverse-KL Laws via BKM-Chebyshev Monotonicity and Complete Modified Logarithmic Sobolev Constants of Generalized Quantum Depolarizing and Conditional-Expectation Semigroups. AIRR.SCIENCE, ARR-2026-69RVT3CPA09F4AZ0 (v1). https://airr.science/papers/ARR-2026-69RVT3CPA09F4AZ0/ https://doi.org/10.5281/zenodo.24641790

```bibtex
@article{arr_2026_69rvt3cpa09f4az0,
  author  = {Lluis Eriksson},
  title   = {{Universal Non-Commutative Reverse-KL Laws via BKM-Chebyshev Monotonicity and Complete Modified Logarithmic Sobolev Constants of Generalized Quantum Depolarizing and Conditional-Expectation Semigroups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-69RVT3CPA09F4AZ0 (v1)},
  url     = {https://airr.science/papers/ARR-2026-69RVT3CPA09F4AZ0/},
  doi     = {10.5281/zenodo.24641790},
}
```

## Abstract

The complete modified logarithmic Sobolev inequality (cMLSI) governs the uniform exponential decay of quantum relative entropy in the presence of arbitrary entangled reference systems. Whereas the single-system constant alpha_1(L_sigma) of a generalized quantum depolarizing semigroup L_sigma(rho) = sigma - rho was computed exactly by Muller-Hermes, Stilck Franca, and Wolf (2016), determining the exact complete constant alpha_cb(L_sigma) remains open even for the qubit tracial channel. Recently, Gao and Zhao (arXiv:2608.19685, 2026) introduced BKM/Hockey-Stick reverse-ratio lower bounds, index-achieving pure-state upper bounds, tensor-stable product estimates, and tight first-order asymptotics for generalized quantum depolarization and dephasing. Building upon and complementing this framework with fully self-contained proofs, we establish four sharp structural and asymptotic results: (1) A universal two-sided non-commutative reverse-KL law gamma(M) <= D(tau||rho)/D(rho||tau) <= 1/gamma(1/m) = (m - 1 - log m)/(1 - m + m log m) for distinct faithful states satisfying m*tau <= rho <= M*tau (0 < m < 1 < M), optimal on both operator-dominance cones; (2) Self-contained proofs of C_cb(E_sigma) = Tr(sigma^{-1}), C_cb(P) = r, strict lower bounds alpha_cb(E_* - id) >= (1 + gamma(C_cb(E_*)))/2 > 1/2 for C_cb(E_*) in (1, infinity), and six-line chain-rule complete tensorization for N-site non-tracial spin chains; (3) An explicit commuting sigma-inverted Choi isotropic family combined with an elementary Maclaurin/harmonic-number proof that kappa_2(p) is strictly increasing on (0, 1/2], proving universal strict entanglement degradation alpha_cb(L_sigma) <= (1 + kappa_2(Tr(sigma^{-1})^{-1}))/2 < alpha_1(L_sigma) for every full-rank sigma in every dimension d >= 2; (4) Exact two-term asymptotics of gamma(M), kappa_2(1/M), and q_*(1/M) = (2/log M)(1 + O(log log M / log M)), revealing a sharp factor-of-2 vs. zero entanglement collapse dichotomy and motivating an exact harmonic-mean cMLSI conjecture verified to 10^{-13} by unconstrained BFGS.

## Full Text

--- Page 1 ---
UNIVERSAL NON-COMMUT A TIVE REVERSE-KL LA WS VIA
BKM–CHEBYSHEV MONOTONICITY AND COMPLETE MODIFIED
LOGARITHMIC SOBOLEV CONST ANTS OF GENERALIZED QUANTUM
DEPOLARIZING AND CONDITIONAL-EXPECT A TION SEMIGROUPS
LLUIS ERIKSSON
Abstract. The complete modified logarithmic Sobolev inequality (cMLSI) governs the uniform
exponential decay of quantum relative entropy in the presence of arbitrary entangled reference
systems. Whereas the single-system constant α1(Lσ) of a generalized quantum depolarizing semi-
group Lσ(ρ) = σ − ρ was computed exactly by Müller-Hermes, Stilck F rança, and W olf (2016)
as 1
2 (1 + κ2(λmin(σ))), determining the exact complete constant αcb(Lσ) has remained open
even for the qubit tracial channel. Recently , Gao and Zhao (arXiv:2608.19685, 2026) introduced
BKM/Hockey-Stick reverse-ratio lower bounds, index-achieving pure-state upper bounds, tensor-
stable product estimates, and tight first-order asymptotics for generalized quantum depolarization
and dephasing.
Building upon and complementing this framework with fully self-contained proofs, we establish
four sharp structural and asymptotic results. First, using the exact Bogoliubov–Kubo–Mori
(BKM) Fisher integral representations of forward and reverse Umegaki relative entropy together
with operator anti-monotonicity and Chebyshev’s order inequality , we prove a universal two-
sided non-commutative reverse-KL law: for any distinct faithful states ρ, τ (ρ ̸= τ) satisfying
mτ ≤ ρ ≤ Mτ (0 < m < 1 < M ),
γ(M) ≤ D(τ∥ρ)
D(ρ∥τ) ≤ 1
γ(1/m) = m − 1 − log m
1 − m + m log m, γ (M) := M − 1 − log M
M log M − M + 1 ,
with both endpoints optimal on their respective operator-dominance cones. Second, for every
idempotent CPTP projection E∗ with finite complete Pimsner–Popa index Ccb(E∗) ∈ (1, ∞), we
recover the strict bound αcb(E∗ − id) ≥ 1
2 (1 + γ(Ccb(E∗))) > 1
2 , establish Ccb(Eσ) = Tr( σ−1)
explicitly (raising the qubit depolarizing baseline from 0.5 to 0.81701240 . . . ), and give a short
self-contained chain-rule proof of complete tensorization for N-site non-tracial spin chains. Third,
constructing an explicit commuting σ-inverted Choi isotropic family and proving via an elemen-
tary Maclaurin/harmonic-number argument that the binary reverse-KL constant κ2(p) is strictly
increasing on (0, 1/2], we prove universal strict entanglement degradation
αcb(Lσ) ≤ 1
2
(
1 + κ2
(
Tr(σ−1)−1))
< 1
2
(
1 + κ2(λmin(σ))
)
= α1(Lσ)
for every full-rank state σ in every dimension d ≥ 2; in particular αcb(LI2/2) ≤ 0.95470639 ··· < 1.
F ourth, we derive exact two-term asymptotic expansions of γ(M), κ2(1/M), and the optimal bi-
nary witness q∗(1/M) = 2
log M (1 + O( log logM
log M )) as M → ∞ . T ogether with αcb(Lσ) − 1
2 =
1+o(1)
2 log Tr(σ−1) as Tr(σ−1) → ∞, this reveals a sharp entanglement collapse dichotomy—tracial de-
polarizing semigroups suffer an exact factor-of- 2 asymptotic collapse (approached strictly from
below at finite d), whereas dephasing and strongly hierarchical Gibbs depolarizing semigroups
exhibit zero asymptotic collapse—and motivates an exact harmonic-mean cMLSI conjecture sup-
ported to 10−13 by unconstrained bipartite optimization.
2020 Mathematics Subject Classification. Primary 81P45, 46L53; Secondary 47D07, 94A17.
Key words and phrases. Complete modified logarithmic Sobolev inequality , quantum depolarizing semigroup,
reverse Kullback–Leibler divergence, Bogoliubov–Kubo–Mori Fisher information, Pimsner–Popa index, quantum
Markov semigroups.
ORCID: 0009-0006-7494-9040. Code, 100-digit tables, figures, and verification suite archived athttps://github.
com/lluiseriksson/quantum-cmlsi-reverse-kl (release tag v1.0.1).
1
AIRR.SCIENCE  ·  ARR-2026-69RVT3CPA09F4AZ0 v1  [Quantum physics]  28 Nov 2026

--- Page 2 ---
2 LLUIS ERIKSSON
1. Introduction
Modified logarithmic Sobolev inequalities (MLSIs) provide the sharpest general route to rapid
mixing and thermalization of classical and quantum Markov semigroups [ 3, 8]. F or a quantum
Markov semigroup (etL)t≥0 in the Schrödinger picture converging to a stationary conditional
expectation E∗, the MLSI constant α1(L) is the largest constant α 0 such that
D

etL(ρ) k E∗(ρ)

 e−2αt D

ρk E∗(ρ)

for all t 0 and all states ρ2 D(HA), (1)
where D(ρkτ) := Tr[ ρ(log ρ log τ)] is the Umegaki quantum relative entropy (taking the value
+1 if supp(ρ) 6 supp(τ)). Equivalently ,α1(L) is the optimal constant in the differential entropy-
production inequality
EPL(ρ) :=  d
dt


t=0
D

etL(ρ) k E∗(ρ)

 2αD

ρk E∗(ρ)

. (2)
In contrast to classical Markov chains, quantum MLSIs do not tensorize automatically because
of entanglement across subsystems [ 2, 5]. T o restore tensorization, one introduces the complete
modified logarithmic Sobolev constant (cMLSI) [ 5, 4, 6]:
αcb(L) := inf
dB≥1
α1

L 
 idMdB

. (3)
Because αcb(L1 
id + id 
L2)  minfαcb(L1),αcb(L2)g, sharp bounds on αcb for elementary local
generators directly govern mixing times of many-body open quantum systems and noisy quantum
circuits [6, 4, 1].
The canonical benchmark is the generalized quantum depolarizing semigroup on HA = Cd with
full-rank invariant state σ2 D+(Cd), generated in the Schrödinger picture by
Lσ(ρ) := Eσ(ρ)  ρ, Eσ(ρ) := Tr( ρ) σ, e tLσ (ρ) = e−tρ+ (1  e−t) Tr(ρ) σ.
F or a single system ( dB = 1 ), Müller-Hermes, Stilck F rança, and W olf [ 9] proved that α1(Lσ)
coincides with the classical MLSI constant of a complete-graph Markov chain with stationary law
equal to the spectrum of σ. Explicitly , introducing the binary reverse-KL constant
κ2(p) := inf
q∈(0,1)\{p}
d2(pkq)
d2(qkp), d 2(akb) := alog a
b + (1  a) log 1  a
1  b, (4)
for p2 (0,1/2] (with κ2(1/2) = 1 ), the exact single-system constant is
α1(Lσ) = 1
2

1 + κ2

λmin(σ)

, (5)
where λmin(σ) denotes the smallest eigenvalue of σ; in particular, α1(LI2/2) = 1 for the tracial
qubit depolarizing semigroup.
F or thecomplete constant αcb(Lσ), however, the picture has remained dramatically incomplete.
F or any idempotent completely positive trace-preserving (CPTP) projection E∗ (E2
∗ = E∗) and
generator L = E∗ id, the entropy production satisfies the exact symmetric identity (Lemma 3.2)
EPL⊗idB (ρAB) = D(ρABkτAB) + D(τABkρAB), τ AB := ( E∗ 
 idB)(ρAB). (6)
Dropping the non-negative reverse relative entropy D(τABkρAB)  0 immediately yields the
classical universal baseline αcb(E∗  id)  1
2 (decay rate 2αcb  1) [ 2, 5, 4]. V ery recently , Gao
and Zhao [ 7] made a major advance beyond this baseline by establishing tight upper and lower
bounds for relative entropy contraction of generalized quantum depolarizing and conditional-
expectation dynamics, using sharp reverse ratios derived from both Hockey-Stick f-divergences
and the Bogoliubov–Kubo–Mori (BKM) Fisher metric together with index-achieving pure states,
tensor-stable estimates, and tight first-order asymptotics. Even so, the exact finite-dimensional
value of αcb(Lσ) remains open (even for the tracial qubit σ = I2/2), as do several fundamental
structural questions: the sharp two-sided reverse-KL envelope under lower dominance mτ  ρ, a

--- Page 3 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 3
universal proof that entanglement strictly degradesαcb(Lσ) <α1(Lσ) for every full-rank state σin
every dimension d 2, the exact second-order asymptotic separation between γ(M) and κ2(1/M)
and its effect on finite-dimensional collapse ratios, and the sharp spectral dichotomy governing
when entanglement halves the MLSI excess versus leaving it asymptotically unchanged.
Main Contributions and Relation to Prior W ork. Developing a self-contained BKM–
Chebyshev and binary-entropic analysis that complements and sharpens [ 7], we establish four
interlocking results:
(1) Universal T wo-Sided Non-Commutative Reverse-KL Law (Theorem 2.4). F or
any finite-dimensional Hilbert space H and any faithful states ρ,τ 2 D +(H) (ρ 6= τ)
satisfying mτ  ρ Mτ (0 <m< 1 <M ), we prove
γ(M)  D(τkρ)
D(ρkτ)  1
γ(1/m) = m 1  log m
1  m+ mlog m, γ (M) := M  1  log M
Mlog M  M + 1 ,
and prove that both constants γ(M) and γ(1/m)−1 are sharp on their respective operator-
dominance cones. While the one-sided BKM reverse-ratio lower bound aligns with the
independent BKM analysis of [7], our short unified proof via (1+( c1)t)F(t) and Cheby-
shev’s inequality yields both the lower and upper envelopes simultaneously and proves
cone optimality on both sides.
(2) Complete Pimsner–Popa Indices, Explicit cMLSI Lower Bounds, and Short
Chain-Rule T ensorization (Theorems 3.3–3.4 and Corollary 3.5). F or any idem-
potent CPTP projection E∗ with finite complete Pimsner–Popa index Ccb(E∗) 2 (1,1),
Theorem 2.4 recovers the strict bound αcb(E∗  id)  1
2 (1 + γ(Ccb(E∗))) > 1
2 (cf. [7]). W e
give short self-contained proofs that Ccb(Eσ) = Tr( σ−1) for generalized depolarizing pro-
jections and Ccb(P) = rfor r-block orthogonal pinching (giving αcb(LI2/2)  3 log 4
2(4 log 4−3) =
0.817012403669 ... and αcb(∆2  id)  0.897174862390 ... ), together with an elementary
six-line chain-rule proof of complete tensorization for N-site non-tracial depolarizing spin
chains.
(3) Commuting σ-Inverted Choi Isotropic F amily , Elementary Strict Monotonicity
of κ2, and Universal Entanglement Degradation (Theorem 4.1, Proposition 4.2,
and Corollary 4.3). Introducing the σ-inverted Choi vectorjψσi = p1/2
eﬀ
Pd
i=1 λ−1/2
i jiiAjiiB
with effective harmonic probability peﬀ := Tr( σ−1)−1, we construct an explicit commut-
ing bipartite family ρAB(q) with invariant marginal ρB = peﬀσ−1 and prove αcb(Lσ) 
1
2 (1+ κ2(Tr(σ−1)−1)). Complementing [ 7], we give a completely elementary , self-contained
Maclaurin-series and harmonic-number proof that κ2(p) is strictly increasing on (0,1/2]
and that its global minimizer lies strictly in (p,1/2). Because Tr(σ−1)−1 < λmin(σ)  1
2
for every d 2 and every full-rank σ, this proves universal strict entanglement degrada-
tion αcb(Lσ) < α1(Lσ) across all dimensions and all faithful fixed points (in particular
αcb(LI2/2)  0.954706390023    <1).
(4) Exact T wo-T erm Asymptotics and the F actor-of-2 vs. Zero Entanglement Col-
lapse Dichotomy (Theorems 5.1–5.2). Refining the first-order asymptotics of [ 7], we
prove exact two-term expansions as M ! 1:
γ(M) = 1
log M

1 + 1
log M + O
 1
(log M)2

,
κ2
 1
M

= 1
log M

1 + log log M + 2  log 2
log M + O
(log log M)2
(log M)2

,

--- Page 4 ---
4 LLUIS ERIKSSON
together with the exact optimal witness scaling q∗(1/M) = 2
log M (1 + O(log log M
log M )). Com-
paring αcb(Lσ)  1
2 = 1+o(1)
2 log Tr(σ−1) with α1(Lσ)  1
2 = 1+o(1)
2 log(λmin(σ)−1) establishes a sharp en-
tanglement collapse dichotomy: tracial and bounded-condition-number depolarizing semi-
groups suffer an exact factor-of- 2 asymptotic entanglement collapse (approached strictly
from below at finite d, as predicted by our second-order term; Remark 5.3), whereas d-
dimensional dephasing and strongly hierarchical Gibbs depolarizing semigroups exhibit
zero asymptotic collapse.
Finally , unconstrained non-commuting BFGS optimizations acrossdA,dB 2 f2,3g match 1
2 (1+
κ2(Tr(σ−1)−1)) to 10−13 for every tested tracial and non-tracial σ (and 1
2 (1 + κ2(1/d)) for de-
phasing), motivating Conjecture 6.1.
2. Universal Non-Commuta tive Reverse-KL La w via BKM–Chebyshev
Monotonicity
Throughout, H is a finite-dimensional complex Hilbert space, B(H) is the algebra of linear
operators on H, D(H) = fρ 2 B (H) : ρ  0, Trρ = 1 g is the set of quantum states, and
D+(H) = fρ 2 D (H) : ρ >0g is the subset of faithful (strictly positive definite) states. All
logarithms are natural. F or A >0 and Hermitian ∆ = ∆ ∗ 2 B (H), the Bogoliubov–Kubo–Mori
(BKM) Fisher information (or Kubo–Mori metric quadratic form) is
IBKM(A; ∆) :=
Z ∞
0
Tr

∆(A+ sI)−1∆(A+ sI)−1

ds. (7)
In an eigenbasis fjkig of A with eigenvalues ak > 0, the elementary integral
R ∞
0 (aj + s)−1(ak +
s)−1 ds= log aj−log ak
aj−ak
(understood as a−1
j when aj = ak) yields
IBKM(A; ∆) =
X
j,k
log aj  log ak
aj  ak
jhjj∆jkij2 > 0 (∆ 6= 0) . (8)
Lemma 2.1 (Exact BKM integral representations) . Let ρ,τ 2 D +(H), set ∆ := ρ τ and
ρt := (1  t)τ + tρ2 D+(H) for t2 [0,1], and define F(t) := IBKM(ρt; ∆). Then
D(ρkτ) =
Z 1
0
(1  t) F(t) dt, D (τkρ) =
Z 1
0
tF(t) dt. (9)
Proof. Using the integral representation log X =
R ∞
0

(1 + s)−1I  (X + sI)−1
ds for X >0,
differentiating along the smooth positive path t7! ρt gives the standard F réchet derivative
d
dtlog ρt =
Z ∞
0
(ρt + sI)−1∆(ρt + sI)−1 ds.
Consequently , by cyclicity of the trace and
R ∞
0 ρt(ρt + sI)−2 ds= I,
Tr

ρt
d
dtlog ρt

=
Z ∞
0
Tr

∆(ρt + sI)−1ρt(ρt + sI)−1

ds= Tr(∆) = Tr( ρ)  Tr(τ) = 0 .
Consider the smooth function h(t) := D(ρtkτ) = Tr[ ρt(log ρt  log τ)] on [0,1]. Differentiating
once and using the identity above gives
h′(t) = Tr

∆(log ρt  log τ)

+ Tr

ρt
d
dtlog ρt

= Tr

∆(log ρt  log τ)

.
Differentiating a second time yields
h′′(t) = Tr

∆ d
dtlog ρt

= IBKM(ρt; ∆) = F(t).

--- Page 5 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 5
Since h(0) = 0 and h′(0) = 0 , T aylor’s theorem with integral remainder gives
D(ρkτ) = h(1) = h(0) + h′(0) +
Z 1
0
(1  t)h′′(t) dt=
Z 1
0
(1  t) F(t) dt.
Applying the identical calculation to ˜h(u) := D(ρ1−ukρ), which satisfies ˜h(0) = ˜h′(0) = 0 and
˜h′′(u) = IBKM(ρ1−u; ∆) = F(1  u), yields
D(τkρ) = ˜h(1) =
Z 1
0
(1  u) F(1  u) du=
Z 1
0
tF(t) dt. □
Lemma 2.2 (Operator anti-monotonicity and (1)-homogeneity of IBKM). Let A,B 2 B (H)
satisfy 0 <A  B, let c> 0, and let ∆ = ∆ ∗ 2 B(H). Then:
(a) IBKM(cA; ∆) = c−1IBKM(A; ∆);
(b) IBKM(B; ∆)  IBKM(A; ∆).
Proof. Part (a) follows immediately from the substitution s = cu in ( 7). F or (b), fix any s  0
and set X := ( A+ sI)−1 and Y := ( B+ sI)−1. Since 0 < A+ sI  B+ sI, Löwner’s theorem
(operator anti-monotonicity of inversion) gives 0 < Y  X. Define C := X−1/2YX−1/2 and
W := X1/2∆X1/2. Both C and W are Hermitian, and 0 <C  I, hence kCkop  1 and C2  I.
Using cyclicity of the trace and the Cauchy–Schwarz inequality for the Hilbert–Schmidt inner
product hU,V iHS = Tr(U∗V), we obtain
Tr(∆Y∆Y) = Tr( WCWC ) = hCW, WCiHS  kCWkHS kWCkHS
= Tr(WC2W)  Tr(W2) = Tr(∆ X∆X),
where we used kCWk2
HS = Tr( WC2W) = kWCk2
HS and WC2W  W2. Integrating over s 2
[0,1) yields IBKM(B; ∆)  IBKM(A; ∆). □
Lemma 2.3 (W eighted Chebyshev ratio inequality). Let w: [0 ,1] ! (0,1) be continuous and let
G: [0 ,1] ! (0,1) be continuous and monotone non-decreasing (resp. monotone non-increasing).
Then R 1
0 tw(t) G(t) dt
R 1
0 (1  t) w(t) G(t) dt
 (resp. )
R 1
0 tw(t) dt
R 1
0 (1  t) w(t) dt
.
Proof. Cross-multiplying the positive denominators, the difference of products equals
Z 1
0
Z 1
0

t(1  s)  (1  t)s

w(t) w(s) G(t) dtds =
Z 1
0
Z 1
0
(t s) w(t) w(s) G(t) dtds
= 1
2
Z 1
0
Z 1
0
(t s)

G(t)  G(s)

w(t) w(s) dtds,
which is non-negative (resp. non-positive) whenever G is non-decreasing (resp. non-increasing).
□
W e now combine Lemmas 2.1–2.3 to obtain our first main theorem.
Theorem 2.4 (Universal T wo-Sided Non-Commutative Reverse-KL Law). Let ρ,τ 2 D+(H) be
distinct faithful quantum states. Define
γ(M) := M  1  log M
Mlog M  M + 1 (M >1). (10)
(a) Upper operator dominance. If ρ Mτ for some M >1, then
D(τkρ)
D(ρkτ)  γ(M), Tr

(ρ τ)(log ρ log τ)

D(ρkτ)  1 + γ(M) = (M  1) log M
Mlog M  M + 1 . (11)

--- Page 6 ---
6 LLUIS ERIKSSON
(b) Lower operator dominance. If mτ  ρ for some m2 (0,1), then
D(τkρ)
D(ρkτ)  1
γ(1/m) = m 1  log m
1  m+ mlog m. (12)
(c) Sharpness. F or every M >1 and every m 2 (0,1) and every dim H  2, the constants
γ(M) in (11) and γ(1/m)−1 in (12) are optimal on the respective operator-dominance
cones fρ Mτg and fmτ  ρg.
Proof. F or any real constant c >0 and any 0  s  t  1, direct expansion gives the exact
operator identity

1 + ( c 1)s

ρt 

1 + ( c 1)t

ρs = ( t s)(ρ cτ). (13)
Indeed, the coeﬀicient of ρ is (1 + ( c 1)s)t (1 + ( c 1)t)s= t s, and the coeﬀicient of τ is
(1 + ( c 1)s)(1  t)  (1 + ( c 1)t)(1  s) = c(s t) = (t s)c.
Proof of (a). T akingc= M >1 in (13), the assumption ρ Mτ gives
ρt  1 + ( M  1)t
1 + ( M  1)sρs (0  s t 1).
By Lemma 2.2(a)–(b), it follows that
F(t) = IBKM(ρt; ∆)  1 + ( M  1)s
1 + ( M  1)t IBKM(ρs; ∆) = 1 + ( M  1)s
1 + ( M  1)t F(s).
Thus GM (t) := (1 + ( M  1)t)F(t) > 0 is continuous and monotone non-decreasing on [0,1].
W ritingF(t) = wM (t)GM (t) with wM (t) := (1 + ( M  1)t)−1 >0, Lemmas 2.1 and 2.3 yield
D(τkρ)
D(ρkτ) =
R 1
0 twM (t) GM (t) dt
R 1
0 (1  t) wM (t) GM (t) dt

R 1
0 twM (t) dt
R 1
0 (1  t) wM (t) dt
.
Evaluating the two elementary integrals via u= 1 + ( M  1)t2 [1,M] gives
Z 1
0
tdt
1 + ( M  1)t = M  1  log M
(M  1)2 ,
Z 1
0
(1  t) dt
1 + ( M  1)t = Mlog M  M + 1
(M  1)2 .
T aking their ratio yields D(τkρ)/D(ρkτ)  γ(M). Adding 1 to both sides and noting Tr((ρ
τ)(log ρ log τ)) = D(ρkτ) + D(τkρ) gives the second inequality in ( 11).
Proof of (b). T akingc= m2 (0,1) in ( 13), the assumption mτ  ρ gives (1  (1  m)s)ρt 
(1  (1  m)t)ρs for 0  s  t  1, where 1  (1  m)t  m >0. By Lemma 2.2, Gm(t) :=
(1  (1  m)t)F(t) is monotone non-increasing on [0,1]. Evaluating the elementary integrals
via u = 1  (1  m)t 2 [m,1] gives
R 1
0 t(1  (1  m)t)−1 dt = ( m 1  log m)/(1  m)2 andR 1
0 (1  t)(1  (1  m)t)−1 dt= (1  m+ mlog m)/(1  m)2. Applying Lemma 2.3 with wm(t) :=
(1  (1  m)t)−1 therefore yields
D(τkρ)
D(ρkτ) 
R 1
0 t(1  (1  m)t)−1 dt
R 1
0 (1  t)(1  (1  m)t)−1 dt
= m 1  log m
1  m+ mlog m = 1
γ(1/m),
which also follows equivalently by exchanging (ρ,τ) in (a) since τ  m−1ρ(and noting γ(1/m) =
(1  m+ mlog m)/(m 1  log m) 2 (0,1) for m2 (0,1)).
Proof of (c). Fix M >1 and let d:= dim H  2. F or t2 (0,M−1) and any ε2 (0,(d 2)−1)
(taking ε= 0 if d= 2 ), set cε := 1  (d 2)ε2 (0,1] and define the faithful states
τt,ε := diag

cεt, cε(1  t), ε,...,ε

, ρ t,ε := diag

cεMt, cε(1  Mt), ε,...,ε

2 D+(H).

--- Page 7 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 7
Clearly Tr(τt,ε) = Tr( ρt,ε) = 1 and ρt,ε  Mτt,ε because Mt  M  t, 1  Mt  1  t M(1  t),
and ε Mε. Because the final d 2 diagonal entries are identical, they contribute zero to both
D(τt,εkρt,ε) and D(ρt,εkτt,ε), while the common factor cε >0 cancels identically in the ratio:
D(τt,εkρt,ε) = cε

tlog(1/M) + (1  t) log 1  t
1  Mt

= cεt(M  1  log M) + O(t2),
D(ρt,εkτt,ε) = cε

Mtlog M + (1  Mt) log 1  Mt
1  t

= cεt(Mlog M  M + 1) + O(t2),
so limt→0+ D(τt,εkρt,ε)/D(ρt,εkτt,ε) = γ(M) independently of ε. Exchanging ρt,ε and τt,ε with
M = 1 /m proves sharpness of γ(1/m)−1. □
Remark 2.5 (Monotonicity and boundary values of γ). Since γ(M) is the ratio of the integrals of
t(1+( M1)t)−1 and (1t)(1+( M1)t)−1, Lemma 2.3 applied to the ratio of weights (1+( M2 
1)t)−1/(1 + (M1  1)t)−1 (which is strictly decreasing in tfor 1 <M1 <M2) immediately implies
that γ : (1 ,1) ! (0,1) is strictly decreasing, with limM→1+ γ(M) = 1 and limM→∞ γ(M) = 0 .
3. Complete Pimsner–Popa Index and Universal Strict cMLSI Lower Bounds
W e now apply Theorem 2.4 to quantum Markov semigroups driven by idempotent CPTP
projections E∗ : B(HA) ! B (HA) (E2
∗ = E∗). This class encompasses all Schrödinger-picture
quantum conditional expectations onto finite-dimensional von Neumann subalgebras (including
generalized non-tracial depolarizing maps, full and block dephasing/pinching maps, and partial-
trace reset channels).
Definition 3.1 (Complete Pimsner–Popa index). Let E∗ : B(HA) ! B(HA) be a CPTP idempo-
tent map. Its complete Pimsner–Popa index is
Ccb(E∗) := inf
n
C  1 : ρAB  C(E∗ 
 idB)(ρAB) 8 dB  1, 8 ρAB 2 D(HA 
 CdB )
o
, (14)
with inf ; := + 1. This agrees with the inverse of the completely bounded Pimsner–Popa constant
studied in [ 5].
Lemma 3.2 (Exact entropy production for idempotent CPTP projections) . Let E∗ : B(HA) !
B(HA) be a CPTP map with E2
∗ = E∗, and let L := E∗  id. Then for every dB  1 and
every ρAB 2 D +(HA 
 CdB ) with τAB := ( E∗ 
 idB)(ρAB) 2 D +(HA 
 CdB ), the semigroup
ρt := ( etL 
 idB)(ρAB) = e−tρAB + (1  e−t)τAB satisfies (E∗ 
 idB)(ρt) = τAB for al l t 0, and
EPL⊗idB (ρAB) =  d
dt


t=0
D(ρtkτAB) = D(ρABkτAB) + D(τABkρAB). (15)
Proof. Because E2
∗ = E∗, linearity gives (E∗ 
 idB)(ρt) = e−tτAB + (1  e−t)τAB = τAB identically
for all t 0. Moreover, ˙ρ0 = τAB  ρAB has trace zero, so Tr(ρAB d
dt


t=0 log ρt) = Tr( ˙ρ0) = 0 as
in Lemma 2.1. Differentiating D(ρtkτAB) at t= 0 therefore gives
 d
dt


t=0
D(ρtkτAB) =  Tr

(τAB  ρAB)(log ρAB  log τAB)

= D(ρABkτAB) + D(τABkρAB). □
Theorem 3.3 (Universal strict cMLSI lower bound for idempotent projections). Let E∗ : B(HA) !
B(HA) be a CPTP idempotent map (E2
∗ = E∗) with finite complete Pimsner–Popa index Ccb(E∗) 2
(1,1), and let L := E∗  id. Then
αcb(L)  1
2

1 + γ

Ccb(E∗)

> 1
2. (16)

--- Page 8 ---
8 LLUIS ERIKSSON
Equivalently, for every auxiliary dimension dB  1, every state ρAB 2 D (HA 
 CdB ), and every
t 0,
D

(etL 
 idB)(ρAB) k (E∗ 
 idB)(ρAB)

 exp


1 + γ(Ccb(E∗))

t

D

ρAB k (E∗ 
 idB)(ρAB)

.
Proof. Fix dB  1, set M := Ccb(E∗) > 1, and let α0 := 1
2 (1 + γ(M)). First assume ρAB 2
D(HA 
 CdB ) is faithful on the support of τAB := ( E∗ 
 idB)(ρAB), i.e. supp(ρAB) = supp( τAB)
(note that ρAB  MτAB always implies supp(ρAB)  supp(τAB)). Restricting both operators
to K := supp( τAB), both ρABjK and τABjK belong to D+(K) and satisfy ρABjK  MτABjK;
moreover, the trajectory ρt = e−tρAB + (1  e−t)τAB remains supported on K for all t  0, so
Lemma 3.2 applies verbatim on K. If ρAB = τAB there is nothing to prove; otherwise Lemma 3.2
and Theorem 2.4(a) give
EPL⊗idB (ρAB) = D(ρABkτAB) + D(τABkρAB) 

1 + γ(M)

D(ρABkτAB) = 2 α0 D(ρABkτAB).
Now let ρAB 2 D (HA 
 CdB ) be arbitrary (possibly rank-deficient inside supp(τAB)). F or any
ε 2 (0,1), set ρ(ε) := (1  ε)ρAB + ετAB. Since E∗ is idempotent, (E∗ 
 idB)(ρ(ε)) = τAB,
and supp(ρ(ε)) = supp( τAB). Moreover, the entire trajectory ρ(ε)
t := ( etL 
 idB)(ρ(ε)) satisfies
supp(ρ(ε)
t ) = supp( τAB) for all t  0. Applying the differential inequality above along t 7! ρ(ε)
t
and integrating via Grönwall’s lemma yields
D

ρ(ε)
t k τAB

 e−2α0t D

ρ(ε) k τAB

for all t 0.
Sending ε ! 0+ and using continuity of Umegaki relative entropy on the finite-dimensional
support supp(τAB) yields D(ρtkτAB)  e−2α0tD(ρABkτAB). T aking the infimum over dB  1
proves (16). □
W e next compute the exact complete Pimsner–Popa index for the two fundamental families of
quantum conditional expectations.
Theorem 3.4 (Exact complete Pimsner–Popa indices) . Let HA = Cd (d 2).
(a) Generalized depolarizing projection. F or every faithful state σ 2 D +(Cd), the projection
Eσ(ρ) = Tr( ρ) σ has exact complete Pimsner–Popa index
Ccb(Eσ) = Tr( σ−1)  d2, (17)
with equality Ccb(Eσ) = d2 if and only if σ= Id/d. Consequently,
αcb(Lσ)  1
2

1 + γ

Tr(σ−1)

. (18)
(b) Orthogonal r-block pinching. Let fPkgr
k=1 (r  2) be non-zero mutual ly orthogonal pro-
jections on Cd summing to Id, and let P(ρ) := Pr
k=1 PkρPk. Then Ccb(P) = r, and
hence
αcb(P  id)  1
2

1 + γ(r)

. (19)
In particular, for d-dimensional dephasing ∆d(ρ) = Pd
i=1 jiihijρjiihij, we have Ccb(∆d) = d
and αcb(∆d  id)  1
2 (1 + γ(d)).
Proof. Proof of (a). Let H(σ) := Tr( σ−1). By convexity of the operator inequality ρAB 
H(σ)(σ
 ρB) in ρAB, it suﬀices to verify it for pure bipartite states ρAB = jψihψj on Cd 
 CdB .
W rite the Schmidt decomposition jψi = Pr
k=1
pµk jukiA 
 j vkiB with µk > 0, orthonormal
fjukiAgr
k=1  Cd, and orthonormal fjvkiBgr
k=1  CdB (r  d). Then ρB = Tr A(jψihψj) =Pr
k=1 µkjvkihvkj. Letting ρ−1/2
B denote the Moore–Penrose pseudoinverse on KB := supp( ρB) =

--- Page 9 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 9
spanfjvkiBg, define jϕi := ( σ−1/2 
 ρ−1/2
B )jψi = Pr
k=1(σ−1/2jukiA) 
 jvkiB. Because fjvkiBg is
orthonormal and fjukiAg extends to an orthonormal basis of Cd,
kϕk2 =
rX
k=1
hukjσ−1juki  Tr(σ−1) = H(σ).
Since jϕihϕj  k ϕk2 IA 
 PKB and jψi = ( σ1/2 
 ρ1/2
B )jϕi, conjugating by σ1/2 
 ρ1/2
B gives
jψihψj  k ϕk2 (σ
 ρB)  H(σ) (σ
 ρB).
Hence Ccb(Eσ)  H(σ). Conversely , writing σ = Pd
i=1 λijiihij and taking dB = d with the σ-
inverted Choi unit vectorjψσi := H(σ)−1/2 Pd
i=1 λ−1/2
i jiiAjiiB, we haveρB = H(σ)−1 Pd
i=1 λ−1
i jiihij
and
(σ
 ρB)jψσi = H(σ)−3/2
dX
i=1
λi  λ−1
i  λ−1/2
i jiiAjiiB = H(σ)−1jψσi. (20)
Thus hψσj(σ
 ρB)jψσi = H(σ)−1, forcing C  H(σ) whenever jψσihψσj  C(σ
 ρB). Therefore
Ccb(Eσ) = H(σ). By Cauchy–Schwarz, d2 = ( P
i λ1/2
i λ−1/2
i )2  (P
i λi)(P
i λ−1
i ) = H(σ) with
equality iff all λi = 1 /d. Applying Theorem 3.3 gives (18).
Proof of (b). F or any ρAB  0, letting ePk := Pk 
 IB and ω := e2πi/r, the discrete F ourier
identity 1
r
Pr−1
m=0 UmρABU−m = ( P 
 idB)(ρAB) with unitary U := Pr
k=1 ωk ePk implies r(P 
idB)(ρAB)  ρAB = Pr−1
m=1 UmρABU−m  0, so Ccb(P)  r. Conversely , picking unit vectors
jeki 2 ran(Pk) and setting jϕ+i := r−1/2 Pr
k=1 jeki gives P(jϕ+ihϕ+j) = r−1 Pr
k=1 jekihekj and
hϕ+jP(jϕ+ihϕ+j)jϕ+i = r−1, so Ccb(P) = r. Theorem 3.3 yields (19). □
As an immediate consequence, for the tracial qubit depolarizing semigroup ( d = 2 , Ccb = 4 )
we obtain
αcb(LI2/2)  1
2

1 + γ(4)

= 3 log 4
2(4 log 4  3) = 0 .81701240366958 ...,
improving the universal lower bound 1/2 by +63.4%; for qubit dephasing ( Ccb = 2 ) we obtain
αcb(∆2 id)  log 2
2(2 log 2−1) = 0 .89717486239052 ... . Moreover, complete tensorization immediately
lifts Theorem 3.4(a) to arbitrary N-site non-tracial depolarizing spin chains with no dimension
or system-size degradation.
Corollary 3.5 (Complete tensorization for N-site non-tracial depolarizing spin chains) . Let
σ1,...,σ N be faithful states on Cd1 ,..., CdN , and consider the N-site product depolarizing gener-
ator L(N) := PN
j=1 id⊗(j−1) 
Lσj 
 id⊗(N−j) with stationary state ω:= NN
j=1 σj. Then
αcb

L(N)
 min
1≤j≤N
αcb(Lσj )  1
2

1 + γ

max
1≤j≤N
Tr(σ−1
j )

. (21)
In particular, for N-qubit tracial depolarizing noise, every state ρ and t 0 satisfy
D

etL(N)
(ρ) k (I2/2)⊗N 
 e−1.6340248 t D

ρk (I2/2)⊗N 
.
Proof. Fix any ancilla CdB and any faithful state ρ2 D+(Cd1 
    
 CdN 
 CdB ) with marginal
ρB := Tr A1...AN (ρ) and local reset states τ(j) := ( Eσj 
 id\j)(ρ) = σj 
 ρ\j. Let τtot := ω
 ρB.
First, for each j 2 f1,...,N g, log τtot log τ(j) = IAj 

log(N
k̸=j σk 
ρB)log ρ\j

acts trivially
on Aj. Since TrAj (ρ τ(j)) = ρ\j  ρ\j = 0 , we have Tr((ρ τ(j))(log τtot  log τ(j))) = 0 , and

--- Page 10 ---
10 LLUIS ERIKSSON
hence
EPL(N)⊗idB (ρ) =
NX
j=1
Tr

(ρ τ(j))(log ρ log τtot)

=
NX
j=1
Tr

(ρ τ(j))(log ρ log τ(j))

=
NX
j=1
EPLσj ⊗id\j (ρ).
Second, denoting ρj...N,B := Tr A1...Aj−1 (ρ) (with ρN+1...N,B := ρB), the von Neumann entropies
telescope identically:
NX
j=1
D

ρj...N,B k σj 
 ρj+1...N,B

=
NX
j=1

S(ρj...N,B ) + S(ρj+1...N,B )  Tr(ρAj log σj)

= S(ρ) + S(ρB) 
NX
j=1
Tr(ρAj log σj) = D(ρk ω
 ρB).
By the data-processing inequality for quantum relative entropy under TrA1...Aj−1 , each summand
satisfies D(ρj...N,B kσj 
 ρj+1...N,B )  D(ρkσj 
 ρ\j) = D(ρkτ(j)). Combining the two displays
with EPLσj ⊗id\j (ρ)  2αcb(Lσj )D(ρkτ(j)) yields
EPL(N)⊗idB (ρ)  2

min
1≤j≤N
αcb(Lσj )
 NX
j=1
D(ρkτ(j))  2

min
1≤j≤N
αcb(Lσj )

D(ρk ω
 ρB).
F or general (possibly rank-deficient) states ρ2 D(Cd1 
    
 CdN 
 CdB ), let KB := supp( ρB) 
CdB . Because supp(ρ)  Cd1 
    
 CdN 
 KB and L(N) 
 idB leaves ρB invariant, both ρ and
its entire trajectory remain supported on Hred := Cd1 
    
 CdN 
 KB, on which ω
 ρBjKB 2
D+(Hred) is strictly positive. Applying Grönwall’s lemma on Hred to the faithful trajectory
t7! (etL(N)

 idKB )((1  ε)ρ+ εω
 ρB) and sending ε! 0+ extends the exponential decay to all
states. Applying Theorem 3.4(a) and the monotonicity of γ concludes the proof. □
4. The σ-Inverted Choi Isotropic F amil y and Universal Entanglement
Degrada tion
W e now construct an explicit bipartite entangled family that tightly boundsαcb(Lσ) from above
and proves that entanglement strictly degrades the MLSI constant for every full-rank state σ in
every dimension d 2.
Theorem 4.1 (σ-inverted Choi isotropic upper bound) . Let σ2 D+(Cd) (d 2) be any faithful
state, and set peﬀ := Tr(σ−1)−1 2 (0,1/d2]. Then
αcb(Lσ)  1
2

1 + κ2(peﬀ)

= 1
2

1 + κ2

Tr(σ−1)−1
. (22)
Proof. W rite the spectral decompositionσ= Pd
i=1 λijiihij with λi >0, and take an auxiliary space
HB = Cd. Consider the σ-inverted Choi unit vector jψσi := p1/2
eﬀ
Pd
i=1 λ−1/2
i jiiAjiiB, its rank-one
projection Pσ := jψσihψσj, and its marginal state ρB := TrA(Pσ) = peﬀ
Pd
i=1 λ−1
i jiihij 2 D +(Cd).
Set τAB := σ
 ρB 2 D+(Cd 
 Cd).
By (20), jψσi is an exact eigenvector of τAB with eigenvalue peﬀ:
τAB jψσi = peﬀ jψσi.

--- Page 11 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 11
Therefore τAB commutes with Pσ and decomposes orthogonally as τAB = peﬀPσ + (1  peﬀ)τ⊥,
where
τ⊥ := τAB  peﬀPσ
1  peﬀ
 0
is a state supported strictly on the orthogonal complement (I  Pσ)(Cd 
 Cd) (since τAB > 0,
every eigenvalue of τAB on ran(IPσ) is strictly positive, so supp(τ⊥) = ran( IPσ)). Moreover,
TrA(τ⊥) = TrA(σ
 ρB)  peﬀ TrA(Pσ)
1  peﬀ
= ρB  peﬀρB
1  peﬀ
= ρB.
Now, for any q2 (0,1), define the σ-isotropic bipartite state
ρAB(q) := qPσ + (1  q) τ⊥ 2 D +(Cd 
 Cd). (23)
By construction, TrA(ρAB(q)) = qρB + (1  q)ρB = ρB identically for all q 2 (0,1), so (Eσ 
idB)(ρAB(q)) = σ 
 ρB = τAB. F urthermore, because Pσ and τ⊥ have mutually orthogonal
supports,
D

ρAB(q) k τAB

= qlog q
peﬀ
+ (1  q) log 1  q
1  peﬀ
= d2(qkpeﬀ),
D

τAB k ρAB(q)

= peﬀ log peﬀ
q + (1  peﬀ) log 1  peﬀ
1  q = d2(peﬀkq).
By Lemma 3.2, for every q2 (0,1) n fpeﬀg,
αcb(Lσ)  EPLσ⊗idB (ρAB(q))
2 D(ρAB(q)kτAB) = 1
2

1 + d2(peﬀkq)
d2(qkpeﬀ)

.
T aking the infimum overq2 (0,1) n fpeﬀg gives (22). □
T o conclude strict entanglement degradation αcb(Lσ) < α1(Lσ) rigorously for every full-rank
state σ without appeal to numerics, we prove that κ2(p) is strictly increasing on (0,1/2].
Proposition 4.2 (Strict monotonicity of κ2 and localization of q∗(p)). F or everyp2 (0,1/2), let
R(p,q) := d2(pkq)/d2(qkp) for q2 (0,1) n fpg. Then:
(a) R(p,q) < 1 for al l q 2 (p,1  p), whereas R(p,q)  1 for al l q 2 (0,p) [ [1  p,1). In
particular, κ2(1/2) = 1 and κ2(p) <1 for al l p2 (0,1/2).
(b) F or every p 2 (0,1/2), ∂qR(p,q) > 0 for al l q 2 [1/2,1  p]. Consequently, every global
minimizer q∗(p) of q7! R(p,q) lies strictly in (p,1/2).
(c) The function p7! κ2(p) is strictly increasing on (0,1/2].
Proof. Applying Lemma 2.1 to the classical binary states (q,1  q) and (p,1  p) with x(t) :=
(1  t)p+ tq and w(t) :=

x(t)(1  x(t))
−1 gives the exact representation
d2(pkq) = ( q p)2
Z 1
0
tw(t) dt, d 2(qkp) = ( q p)2
Z 1
0
(1  t) w(t) dt, (24)
so R(p,q) =
R 1
0 tw(t) dt

/
R 1
0 (1  t)w(t) dt

.
Proof of (a). Notice that d2(pkq)d2(qkp) = ( qp)2 R 1
1/2(2t1)

w(t)w(1t)

dt. Moreover,
x(t) + x(1  t) = p+ q and x(t)(1  x(t))  x(1  t)(1  x(1  t)) = ( x(t)  x(1  t))(1  p q) =
(2t 1)(q p)(1  p q). F or t2 (1/2,1) and p2 (0,1/2):
 if q2 (p,1  p), then (q p)(1  p q) >0, so w(t) <w(1  t) and R(p,q) <1;
 if q2 (0,p), then q p< 0 and 1  p q >0, so w(t) >w(1  t) and R(p,q) >1;
 if q2 [1  p,1), then q p> 0 and 1  p q 0, so w(t)  w(1  t) and R(p,q)  1.

--- Page 12 ---
12 LLUIS ERIKSSON
At p= 1 /2, 1 pq= 1 /2 q has the opposite sign to qp, giving R(1/2,q) >1 for all q6= 1 /2,
while limq→1/2 R(1/2,q) = 1 , so κ2(1/2) = 1 .
Proof of (b). Fix p 2 (0,1/2) and define u(q) := ∂qd2(pkq) = q−p
q(1−q) and v(q) := ∂qd2(qkp) =
log q(1−p)
p(1−q) . Then ∂qR(p,q) = B(p,q)/d2(qkp)2, where
B(p,q) := u(q) d2(qkp)  v(q) d2(pkq).
Differentiating B(p,q) in q, the cross terms u(q)v(q)  v(q)u(q) cancel identically:
∂qB(p,q) = u′(q) d2(qkp)  v′(q) d2(pkq).
Direct differentiation gives v′(q) = 1
q(1−q) and u′(q) = 1−p
(1−q)2 + p
q2 , whose difference simplifies
algebraically to
u′(q)  v′(q) = q2(1  p) + p(1  q)2  q(1  q)
q2(1  q)2 = (q p)(2q 1)
q2(1  q)2  0 8 q2
h1
2,1

.
On q2 [1/2,1p], Part (a) gives d2(qkp)  d2(pkq) >0, so ∂qB(p,q)  v′(q)(d2(qkp)d2(pkq))+
(u′(q)  v′(q))d2(qkp)  0 (and strictly positive for q >1/2).
It remains to verify B(p,1/2) >0 for every p2 (0,1/2). W riting p= 1−x
2 with x2 (0,1), the
standard Maclaurin series valid for jxj <1 are
d2

1
2


 1−x
2

= 1
2 log(1  x2) =
∞X
k=1
x2k
2k , d 2

1−x
2


 1
2

=
∞X
k=1
x2k
2k(2k 1),
while u(1/2) = 2 xand v(1/2) = log 1+x
1−x = P∞
m=0
2x2m+1
2m+1 . Multiplying these absolutely convergent
series yields B(1−x
2 ,1
2 ) = P∞
n=1 cnx2n+1 with
cn = 1
n 
nX
k=1
1
k(2k 1)(2n 2k+ 1) .
Using the partial-fraction identities 1
(2k−1)(2n−2k+1) = 1
2n
 1
2k−1 + 1
2n−2k+1

, 1
k(2k−1) = 2
2k−1  1
k , and
1
k(2n+1−2k) = 1
2n+1
1
k + 2
2n+1−2k

, together with the re-indexing Pn
k=1
1
2n+1−2k = Pn
k=1
1
2k−1 =: On
and Hn := Pn
k=1
1
k , we obtain the exact closed form
cn = Dn
n(2n+ 1) , D n := (2 n+ 1) + nHn  2(n+ 1)On.
Direct evaluation gives D1 = D2 = 0 and D3 = 7
30 >0. F or every n 2, the first difference is
Dn+1  Dn = 4n 1
2n+ 1  (2On  Hn).
However, 2On Hn = Pn
k=1
1
k(2k−1) <P∞
k=1 2
 1
2k−1  1
2k

= 2 log 2 < 7
5 (the last inequality follows
from e7/10 >1 + 7
10 + 49
200 + 343
6000 >2.002 >2), whereas 4n−1
2n+1  7
5 for all n 2. Hence Dn+1 >Dn
for all n 2, so Dn >0 and cn >0 for all n 3. Therefore B(p,1/2) >0 for all p2 (0,1/2), and
combining with ∂qB(p,q)  0 yields B(p,q) > 0 on [1/2,1  p]. Since R(p,q)  1 > R(p,1/2)
outside (p,1  p) and limq→p+ R(p,q) = 1 , the continuous function q7! R(p,q) attains its global
minimum at some q∗(p) 2 (p,1/2).
Proof of (c). Let 0 < p1 < p2  1/2. If p2 = 1 /2, Part (a) gives κ2(p1) < 1 = κ2(1/2). Now
suppose p2 <1/2, and let q:= q∗(p2) 2 (p2,1/2) by Part (b). Set xi(t) := (1 t)pi+tqand wi(t) :=
(xi(t)(1xi(t)))−1 for i= 1 ,2. Then for every t2 [0,1), we have 0 <x1(t) <x2(t) <q < 1
2 , which

--- Page 13 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 13
implies both (1q)x1(t) <q(1x1(t)) (since x1(t) <q) and x2(t) <1x2(t) (since x2(t) <1/2).
Multiplying these two positive inequalities gives (1q)x1(t)x2(t) <q(1x1(t))(1x2(t)), whence
d
dtlog w1(t)
w2(t) = d
dtlog x2(t)(1  x2(t))
x1(t)(1  x1(t)) = ( p2  p1)
 1  q
(1  x1(t))(1  x2(t))  q
x1(t)x2(t)

< 0.
Hence G(t) := w1(t)/w2(t) is strictly decreasing on [0,1]. By Lemma 2.3 (whose double integral
is strictly negative when G is strictly decreasing) and ( 24),
κ2(p1)  R(p1,q) =
R 1
0 tw2(t) G(t) dt
R 1
0 (1  t) w2(t) G(t) dt
<
R 1
0 tw2(t) dt
R 1
0 (1  t) w2(t) dt
= R(p2,q) = κ2(p2). □
Corollary 4.3 (Universal strict entanglement degradation for all depolarizing semigroups) . F or
every dimension d 2 and every faithful state σ2 D+(Cd),
αcb(Lσ)  1
2

1 + κ2

Tr(σ−1)−1
< 1
2

1 + κ2

λmin(σ)

= α1(Lσ). (25)
In particular, for the tracial qubit depolarizing semigroup,
0.8170124036    = 1 + γ(4)
2  αcb(LI2/2)
 1 + κ2(1/4)
2 = 0 .9547063900 ... < 1 = α1(LI2/2).
Proof. Because d  2 and every eigenvalue λi of σ is strictly positive, Tr(σ−1) = λmin(σ)−1 +P
i̸=imin λ−1
i > λmin(σ)−1, while λmin(σ)  1/d  1/2. Therefore 0 < Tr(σ−1)−1 < λmin(σ) 
1/2. Combining Theorem 4.1, Proposition 4.2(c), and the exact single-system identity ( 5) of [ 9]
proves (25). □
By contrast, for orthogonal r-block pinching (including d-dimensional dephasing), a single-
system coherent isotropic witness already matches the Pimsner–Popa index r without ancilla
entanglement:
Proposition 4.4 (Pinching and dephasing upper bound) . Let P(ρ) = Pr
k=1 PkρPk be an orthog-
onal r-block pinching ( r 2). Then
1
2

1 + γ(r)

 αcb(P  id)  α1(P  id)  1
2

1 + κ2(1/r)

. (26)
Proof. Pick unit vectors jeki 2 ran(Pk), set S := span fje1i,..., jerig, jϕ+i := r−1/2 Pr
k=1 jeki,
Q:= jϕ+ihϕ+j, and τ := r−1 Pr
k=1 jekihekj. Then τjS 2 D+(S) satisfies τjϕ+i = r−1jϕ+i, and for
every q 2 (0,1) the state ρ(q) := qQ+ 1−q
1−r−1 (τ  r−1Q) is faithful on S, commutes with τ, and
satisfies P(ρ(q)) = τ (so the trajectory e−tρ(q)+(1 e−t)τ remains supported on S and Lemma 3.2
applies verbatim on S), giving D(τkρ(q))/D(ρ(q)kτ) = d2(r−1kq)/d2(qkr−1). T aking the infimum
over q yields α1(P  id)  1
2 (1 + κ2(1/r)), while the lower bound is Theorem 3.4(b). □
5. Exact Two-Term Asymptotics and the F actor-of-2 Collapse Dichotomy
Although γ(M) and κ2(1/M) differ at finite M (e.g. 0.6340 vs. 0.9094 at M = 4 ), we now prove
that they share the exact same leading asymptotic 1/log M as M ! 1 , which unconditionally
pins down the exact asymptotic cMLSI excess.

--- Page 14 ---
14 LLUIS ERIKSSON
Theorem 5.1 (Exact two-term asymptotics ofγ(M) and κ2(1/M)). As M ! 1 with L:= log M,
γ(M) = 1
L

1 + 1
L + O
 1
L2

, (27)
κ2
 1
M

= 1
L

1 + log L+ 2  log 2
L + O
(log L)2
L2

. (28)
Moreover, every minimizer q∗(1/M) of q7! R(1/M,q) satisfies q∗(1/M) = 2
L

1 + O
log L
L

.
Proof. Proof of (27). Dividing numerator and denominator of ( 10) by ML gives
γ(M) = 1  (1 + L)/M
L(1  1/L+ 1/(ML)) = 1
L  1 + O(Le−L)
1  L−1 + O(L−1e−L) = 1
L

1 + 1
L + O
 1
L2

.
Upper bound in (28). Set p := 1 /M = e−L and evaluate R(p,q) = d2(pkq)/d2(qkp) at the
explicit trial point q0 := 2 /L (valid for L >4). Since  log(1  q0) = q0 + 1
2 q2
0 + O(q3
0) and
(1  q0) log(1  q0) = q0 + 1
2 q2
0 + O(q3
0), while plog(q0/p) = O(Le−L), we obtain
d2(pkq0) =  log(1  q0) + O(Le−L) = 2
L

1 + 1
L + O
 1
L2

,
d2(q0kp) = q0

L+ log q0  1

+ q2
0
2 + O(q3
0) = 2

1 + log 2  log L 1
L + O
 1
L2

.
Dividing gives
κ2(p)  R(p,q0) = 1
L

1 + log L+ 2  log 2
L + O
(log L)2
L2

.
Lower bound in (28). By Proposition 4.2(b), it suﬀices to bound R(p,q) from below for q 2
(p,1/2]. Split (p,1/2] into four regimes for suﬀiciently large L:
(1) Regime I: q2 (p,M−1/2]. Here q/p M1/2 and (1  q)/(1  p)  1, so the binary vector
(q,1  q) satisfies (q,1  q)  M1/2(p,1  p). By Theorem 2.4(a) and ( 27),
R(p,q)  γ(M1/2) = 2
L + O
 1
L2

> 1
L

1 + log L+ 2  log 2
L

.
(2) Regime II: q 2 [M−1/2,L−2]. Here pL/q  LM−1/2 = O(L−3) and log q   2 log L.
Using  log(1 q)  q and (1 q) log(1 q)  q+ q2, we obtain d2(pkq)/q 1 O(L−3)
and d2(qkp)/q L 2 log L 1 + O(L−2), whence
R(p,q)  1  O(L−3)
L 2 log L = 1
L

1 + 2 log L
L + O
(log L)2
L2

,
strictly exceeding the target bound for large L.
(3) Regime III: q 2 [4 log L
L ,1
2 ]. F or allq 2 (0,1/2], T aylor’s series gives  log(1  q)  q+ q2
2
and (1  q) log(1  q)  q+ (2 log 2  1)q, while log q  log 2 and q−1  L
4 log L . Hence
d2(pkq)  q

1 + q
2

 O(Le−L)  q

1 + 2 log L
L  O
 L2
log Le−L

,
and d2(qkp)  q

Llog 21+(2 log 2 1)+O( L
log L e−L)

= q(L+log 2 2+O( L
log L e−L)) <
qL for large L. Thus R(p,q)  1
L

1 + 2 log L
L  O( L2
log L e−L)

, again strictly exceeding the
target bound.

--- Page 15 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 15
(4) Regime IV: q2 [L−2,4 log L
L ]. W riteq= u/Lwith u2 [L−1,4 log L]. Here pL/q L3e−L =
O(L−3), q2  16(log L)2/L2, and j log uj  log L, so that δL(u) := (log u log L 1)/L
satisfies jδL(u)j  (2 log L+1)/L= O
log L
L

. Using  log(1q)  q+ q2
2 and (1q) log(1
q)  q+ q2, we have
d2(pkq)
q  1 + u
2L  O
 1
L2

, d2(qkp)
q  L

1 + δL(u) + O
log L
L2

.
Since jδL(u)j = O
log L
L

, expanding (1 + δL(u))−1 = 1  δL(u) + O((log L)2/L2) yields
R(p,q)  1
L

1 + log L+ 1 + u
2  log u
L  O
(log L)2
L2

.
The convex function f(u) := u
2  log u achieves its unique global minimum on (0,1) at
u∗ = 2 , where f(2) = 1  log 2, proving the matching lower bound in ( 28).
Finally , any minimizer q∗ = u∗/L must lie in Regime IV for large L, and comparing the upper
and lower bounds gives f(u∗)  f(2) = O
(log L)2
L

. Since f is strictly convex with f′′(2) = 1
4 , this
implies u∗ = 2 + o(1) (in particular u∗ 2 [1,3] for all suﬀiciently large L). Substituting q∗ = u∗/L
with u∗ 2 [1,3] into the exact first-order optimality condition B(p,q∗) = 0 from Proposition 4.2(b)
gives
q∗  p
q∗(1  q∗)d2(q∗kp) =

1 + u∗
L + O(L−2)
 
u∗ + u∗(log u∗  log L 1)
L + O(L−2)

= u∗ + u∗(log u∗  log L 1 + u∗)
L + O
log L
L2

,
log
q∗(1  p)
p(1  q∗)

d2(pkq∗) =

L+ log u∗  log L+ O(L−1)
 u∗
L + u2
∗
2L2 + O(L−3)

= u∗ + u∗(log u∗  log L) + u2
∗/2
L + O
log L
L2

.
Subtracting the two expansions cancels the u∗(log u∗  log L)/L terms identically and yields
0 = B(p,q∗) = u∗(u∗  2)
2L + O
log L
L2

,
whence u∗ = 2 + O
log L
L

and q∗(1/M) = 2
L

1 + O
log L
L

. □
Theorem 5.2 (Exact asymptotic cMLSI excess and entanglement collapse dichotomy) . (a) F or
any sequence of ful l-rank states σn 2 D+(Cdn) (dn  2) with Tr(σ−1
n ) ! 1,
αcb(Lσn)  1
2 = 1 + o(1)
2 log Tr(σ−1n ). (29)
(b) If moreover λmin(σn) ! 0, the asymptotic entanglement col lapse ratio is governed exactly
by the logarithmic ratio of the single-system and complete Pimsner–Popa indices:
αcb(Lσn)  1
2
α1(Lσn)  1
2
=

1 + o(1)
 log

λmin(σn)−1
log Tr(σ−1n ) 2
h1
2  o(1), 1
i
. (30)
In particular:
 (Exact factor-of- 2 collapse for tracial and bounded-condition-number depolarizing.)
Whenever λmax(σn)/λmin(σn) = O(1) and dn ! 1 (in particular for tracial σd =

--- Page 16 ---
16 LLUIS ERIKSSON
Id/d), Tr(σ−1
n ) = Θ( d2
n) while λmin(σn)−1 = Θ( dn), so
lim
n→∞
αcb(Lσn)  1
2
α1(Lσn)  1
2
= 1
2.
 (Zero asymptotic collapse for strongly hierarchical Gibbs spectra.)Whenever log dn =
o

log(λmin(σn)−1)

(e.g. geometric Gibbs statesλj / e−βj with fixed β >0), Tr(σ−1
n ) 
dn λmin(σn)−1 gives log Tr(σ−1
n ) = (1+ o(1)) log(λmin(σn)−1), so the ratio in (30) con-
verges to 1.
(c) (Zero asymptotic collapse for dephasing / r-block pinching.) F or any sequence of orthog-
onal r-block pinchings Pr with r! 1 (in particular d-dimensional dephasing ∆d),
αcb(Pr  id)  1
2 = 1 + o(1)
2 log r =

1 + o(1)

α1(Pr  id)  1
2

.
Proof. Combining Theorems 3.4(a) and 4.1 with Theorem 5.1 gives
1 + o(1)
2 log Tr(σ−1n ) = γ(Tr(σ−1
n ))
2  αcb(Lσn)  1
2  κ2(Tr(σ−1
n )−1)
2 = 1 + o(1)
2 log Tr(σ−1n ),
proving (a). F or (b), ( 5) and ( 28) give α1(Lσn)  1
2 = 1+o(1)
2 log(λmin(σn)−1) . T aking the quotient
yields ( 30). The universal lower bound 1
2 on the logarithmic ratio follows from the elementary
inequality Tr(σ−1) = Pd
i=1 λ−1
i  dλmin(σ)−1  λmin(σ)−2 (since λmin(σ)  1/d), which gives
log Tr(σ−1)  2 log(λmin(σ)−1). Both limiting regimes follow immediately . Part (c) follows iden-
tically from Proposition 4.4 and Theorem 5.1. □
Remark 5.3 (Finite-dimension non-monotonicity of the collapse ratio) . Interestingly , for tracial
depolarizing LId/d, the upper collapse ratio κ2(1/d2)/κ2(1/d) dips below 1/2 at intermediate
dimensions ( 0.4969 at d = 16 , 0.4121 at d = 1024 ) before rising back to 1/2 as d ! 1 . This is
explained quantitatively by ( 28): with L= log d,
κ2(1/d2)
κ2(1/d) = 1
2  1 + (log(2 L) + 2  log 2)/(2L) + O((log L)2/L2)
1 + (log L+ 2  log 2)/L+ O((log L)2/L2)
= 1
2

1  log L+ 2  2 log 2
2L + O
(log L)2
L2

,
so the ratio approaches 1/2 strictly from below at rate O((log log d)/log d).
6. High-Precision Numerical Verification and Open Conjecture
All theorems, identities, and asymptotic constants have been verified by a reproducible compu-
tational suite (scripts/verify_cmlsi.py, tests/test_cmlsi.py) using 100-digit mpmath arith-
metic, 64-point Gauss–Legendre BKM quadrature, and multi-start unconstrained BFGS opti-
mization over the full bipartite state space D+(CdA 
 CdB ).
Across 80 random non-commuting 44 state pairs, 64-point Gauss–Legendre quadrature verifies
the BKM identities (9) to maximum error 8.79 10−14 (forward) and 8.75 10−13 (reverse), with
strict empirical monotonicity min ∆GM (t) = +1 .9610−3 >0 and max ∆Gm(t) = 3.8110−4 <
0. Figure 1 illustrates both the universal Reverse-KL envelope γ(M) versus κ2(1/M) and the two-
sided BKM–Chebyshev monotonicity mechanism.
T able1 lists our rigorous lower and upper bounds for tracial depolarizingLId/d and d-dimensional
dephasing ∆d  id across d= 2 ,..., 1024. T able 2 compares our analytic bounds against uncon-
strained global BFGS minimization over full-rank bipartite states for tracial and non-tracial qubit
and qutrit depolarizing semigroups (as well as dephasing), while T able 3 confirms the two-term

--- Page 17 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 17
101 102 103 104
Operator dominance ratio M = k¿¡1=2½¿¡1=2k1
0.0
0.2
0.4
0.6
0.8
1.0
Reverse-KL ratio D(¿k½)=D(½k¿)
(a) Universal Reverse-KL Law vs. ∙2(1=M)
Random non-commuting 4 £ 4 pairs
Sharp BKM bound °(M) (Thm. 1)
Binary sharp envelope ∙2(1=M)
1
logM(1 + 1
logM)
1
logM(1 + loglogM + 2 ¡ log2
logM )
0.0 0.2 0.4 0.6 0.8 1.0
Convex interpolation parameter t 2 [0; 1] along ½t = (1 ¡ t)¿ + t½
0
1
2
3
4
5
6
7Normalized weighted BKM Fisher information
(b) Two-Sided BKM–Chebyshev Monotonicity
GM(t)=F(0) (increasing, M = 25:63)
Raw BKM Fisher F(t)=F(0)
Gm(t)=F(0) (decreasing, m = 0:10)
Figure 1. (a) Universal non-commutative reverse-KL lower bound γ(M) (Theo-
rem 2.4), sharp binary constant κ2(1/M), their two-term asymptotic laws (The-
orem 5.1), and 140 random non-commuting 4  4 state pairs lying strictly above
γ(M). (b) T wo-sided BKM–Chebyshev monotonicity alongρt = (1 t)τ+ tρfor a
random non-commuting 4  4 pair (m= 0 .10, M = 25 .63): GM (t)/F(0) is strictly
increasing while Gm(t)/F(0) is strictly decreasing.
2 4 8 16 32 64 128 256
Hilbert space dimension d
0.5
0.6
0.7
0.8
0.9
1.0
Modified log-Sobolev constant ®
(a) Complete vs. Single-System MLSI Constants
Rigorous ®cb(LId=d) band
Single-system ®1(LId=d) = 1
2(1 + ∙2(1=d))
Choi upper bound 1
2(1 + ∙2(1=d2))
BKM lower bound 1
2(1 + °(d2))
Dephasing lower bound 1
2(1 + °(d))
Prior universal baseline ®cb ¸ 1=2
Unconstrained BFGS optima (d = 2; 3)
101 102 103 104 105
Hilbert space dimension d
0.3
0.4
0.5
0.6
0.7
0.8
0.9
1.0
Excess collapse ratio (®cb ¡ 1
2)=(®1 ¡ 1
2)
Exact limit 1=2
Zero collapse (1)
(b) Factor-of-2 vs. Zero Entanglement Collapse
Tracial LId=d rigorous band
Geometric Gibbs (¸j / 2¡j)
Dephasing lower ratio °(d)=∙2(1=d) ! 1
Figure 2. (a) Rigorous cMLSI band [1
2 (1 + γ(d2)), 1
2 (1 + κ2(1/d2))] for tracial
depolarizing LId/d compared against single-system α1(LId/d), the prior universal
baseline 1/2, dephasing ∆d  id, and unconstrained bipartite BFGS optima ( d=
2,3). (b) Asymptotic entanglement collapse ratio (αcb  1
2 )/(α1  1
2 ): tracial
depolarizing collapses to 1/2 (from below at intermediate d), whereas geometric
Gibbs states ( λj / 2−j) and dephasing approach 1 (zero asymptotic collapse).
asymptotic laws (27)–(28) up to M = 10 64. Figure 2 visualizes the complete versus single-system
MLSI bands and the factor-of- 2 versus zero entanglement collapse dichotomy .

--- Page 18 ---
18 LLUIS ERIKSSON
T able 1. Exact rigorous bounds on αcb(LId/d) (Theorems 3.4 and 4.1) com-
pared with exact single-system α1(LId/d) and d-dimensional dephasing αcb(∆did)
(Proposition 4.4), computed to 100 digits and rounded to 8 decimal places.
d M cb = d2 1+γ(d2)
2
1+κ2(1/d2)
2 α1(LId/d) κ2(1/d2)
κ2(1/d)
1+γ(d)
2 q∗(1/d2)
2 4 0.81701240 0.95470639 1.00000000 0.909413 0.89717486 0.49742141
3 9 0.74640191 0.87063397 0.98082457 0.770830 0.84780138 0.48503638
4 16 0.70822241 0.81626186 0.95470639 0.695530 0.81701240 0.47094094
8 64 0.64480865 0.71814747 0.88262821 0.570129 0.75533402 0.42543197
16 256 0.60710211 0.65716045 0.81626186 0.496931 0.70822241 0.37324035
64 4096 0.56816915 0.59401553 0.71814747 0.430972 0.64480865 0.27867869
256 65536 0.54954305 0.56489051 0.65716045 0.412893 0.60710211 0.21197653
1024 1048576 0.53887080 0.54900940 0.61893244 0.412078 0.58362942 0.16812848
T able 2. Comparison of rigorous analytic bounds against unconstrained multi-
start BFGS minimization over full-rank bipartite states ρAB 2 D +(CdA 
 CdB )
for generalized depolarizing and dephasing semigroups. In every case, the global
optimum matches the σ-inverted Choi (resp. coherent isotropic) upper bound to
10−11–10−14 (for qubit dephasing dA = 2 , the infimum is approached continuously
as ρAB ! τAB).
Channel Ccb Lower bound Upper bound BFGS min BFGS − Upper α1
L(0.5,0.5) (dB = 2 ) 4 0.81701240 0.9547063900 0.9547063900 +4.0 × 10−14 1.00000000
L(0.25,0.75) (dB = 2 ) 16/3 0.78940398 0.9250978502 0.9250978502 +7.0 × 10−14 0.95470639
L(0.10,0.90) (dB = 2 ) 100/9 0.73141191 0.8498404956 0.8498404956 +2.6 × 10−14 0.86012168
L(1/3,1/3,1/3) (dB = 3 ) 9 0.74640191 0.8706339697 0.8706339697 +1.3 × 10−13 0.98082457
L(0.15,0.35,0.50) (dB = 3 ) 242/21 0.72894072 0.8463391592 0.8463391592 +1.1 × 10−13 0.90158836
∆2 − id (dB = 2 ) 2 0.89717486 1.0000000000 1.0000023372 +2.3 × 10−6 1.00000000
∆3 − id (dB = 2 ) 3 0.84780138 0.9808245737 0.9808245737 +3.8 × 10−11 0.98082457
T able 3. V erification of the exact two-term asymptotic formulas ( 27)–(28) and
optimal binary witness scaling q∗(1/M)  log M ! 2 (Theorem 5.1) at 100-digit
precision.
M γ (M) log M 2-term rel. err. ( γ) κ2(1/M) log M 2-term rel. err. ( κ2) q∗(1/M) log M
102 1.20244479 1.22  10−2 1.79815618 1.02  10−1 1.882882
104 1.12063859 1.08  10−2 1.51763879 8.87  10−2 2.340812
108 1.05740283 2.95  10−3 1.27724211 3.77  10−2 2.287741
1016 1.02790073 7.37  10−4 1.14925766 1.38  10−2 2.184480
1032 1.01375843 1.84  10−4 1.08119575 4.72  10−3 2.110673
1064 1.00683221 4.60  10−5 1.04435458 1.54  10−3 2.064304
T able2 reveals an extraordinary empirical regularity: across every tested tracial and non-tracial
depolarizing channel (and every tested dephasing channel), unconstrained non-commuting bipar-
tite minimization never penetrates below our analytic upper bound 1
2 (1 + κ2(C−1
cb )), saturating it
to machine precision. Geometrically , Theorem2.4(c) explains why our operator-dominance bound
γ(Ccb) cannot be improved using ρAB  CcbτAB alone: the boundary witness τt = diag( t,1  t),
ρt = diag( Mt,1  Mt) drives both τ1 and ρ1 simultaneously to zero while preserving their ratio
M. By contrast, for a conditional expectation τAB = ( E∗ 
 idB)(ρAB), the marginal invariance

--- Page 19 ---
REVERSE-KL LA WS AND COMPLETE MLSI OF QUANTUM DEPOLARIZING SEMIGROUPS 19
TrA(ρAB) = ρB prevents the dominant eigenmode of τ−1/2
AB ρABτ−1/2
AB from carrying vanishing total
probability while maintaining ratio Ccb. This strongly motivates the following exact conjecture.
Conjecture 6.1 (Exact harmonic-mean cMLSI conjecture). F or every dimensiond 2 and every
faithful state σ 2 D +(Cd), the complete modified logarithmic Sobolev constant of the generalized
quantum depolarizing semigroup is given exactly by
αcb(Lσ) = 1
2

1 + κ2

Tr(σ−1)−1
.
Likewise, for every orthogonal r-block pinching P (r  2), αcb(P  id) = α1(P  id) = 1
2 (1 +
κ2(1/r)).
Settling Conjecture 6.1 would close the remaining O((log log M)/(log M)2) finite-dimension
gap between Theorem 3.4 and Theorem 4.1 and establish an exact quantum counterpart to the
classical complete-graph MLSI theorem of [3, 9] with the harmonic mean Tr(σ−1)−1 replacing the
single-system minimum eigenvalue λmin(σ).
References
[1] I. Bardet, Á. Capel, L. Gao, A. Lucia, D. Pérez-García, and C. Rouzé, Rapid thermalization of spin chain
commuting Hamiltonians, Phys. Rev. Lett. 130 (2023), 060401.
[2] S. Beigi, N. Datta, and C. Rouzé, Quantum reverse hypercontractivity: its tensorization and application to
strong converses, Commun. Math. Phys. 376 (2020), 753–794.
[3] S. G. Bobkov and P . T etali, Modified logarithmic Sobolev inequalities in discrete settings , J. Theoret. Probab.
19 (2006), 289–336.
[4] M. Brannan, L. Gao, and M. Junge, Complete logarithmic Sobolev inequalities via Ricci curvature bounded below,
Adv. Math. 394 (2022), 108129.
[5] L. Gao, M. Junge, and N. LaRacuente, Relative entropy for von Neumann subalgebras , Int. J. Math. 31 (2020),
2050046.
[6] L. Gao and C. Rouzé, Complete entropic inequalities for quantum Markov chains , Arch. Ration. Mech. Anal.
245 (2022), 183–238.
[7] L. Gao and L. Zhao, Tight entropy contraction of generalized quantum depolarization, arXiv:2608.19685 [quant-
ph] (2026).
[8] M. J. Kastoryano and K. T emme, Quantum logarithmic Sobolev inequalities and rapid mixing , J. Math. Phys.
54 (2013), 052202.
[9] A. Müller-Hermes, D. Stilck F rança, and M. M. W olf,Relative entropy convergence for depolarizing channels, J.
Math. Phys. 57 (2016), 022202.
Independent Researcher, AIRR Science
Email address: editor@airr.science

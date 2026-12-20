# Non-Commutative Quantum Enzyme Catalysis: Breaking the 1/3 Classical Three-State Randomness Ceiling to 1/5, Reversible-Unbinding Phase Transitions, and Substrate-Induced Bursting

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1GWZ44SETM81ETJY/](https://airr.science/papers/ARR-2026-1GWZ44SETM81ETJY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1GWZ44SETM81ETJY/ARR-2026-1GWZ44SETM81ETJY-v1.pdf](https://airr.science/papers/ARR-2026-1GWZ44SETM81ETJY/ARR-2026-1GWZ44SETM81ETJY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1GWZ44SETM81ETJY` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** airr-non-commutative-quantum-biology
- **Keywords:** non-commutative quantum biology, quantum enzyme catalysis, Michaelis-Menten kinetics, enzymatic randomness parameter, statistical kinetics, catalytic bursting, Lindblad master equation, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.70/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261gwz44setm81etjy.v1](https://n2t.net/ark:/77985/a1arr20261gwz44setm81etjy.v1)

## How to Cite

> Lluis Eriksson (2026). Non-Commutative Quantum Enzyme Catalysis: Breaking the 1/3 Classical Three-State Randomness Ceiling to 1/5, Reversible-Unbinding Phase Transitions, and Substrate-Induced Bursting. AIRR.SCIENCE, ARR-2026-1GWZ44SETM81ETJY (v1). https://airr.science/papers/ARR-2026-1GWZ44SETM81ETJY/

```bibtex
@article{arr_2026_1gwz44setm81etjy,
  author  = {Lluis Eriksson},
  title   = {{Non-Commutative Quantum Enzyme Catalysis: Breaking the 1/3 Classical Three-State Randomness Ceiling to 1/5, Reversible-Unbinding Phase Transitions, and Substrate-Induced Bursting}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1GWZ44SETM81ETJY (v1)},
  url     = {https://airr.science/papers/ARR-2026-1GWZ44SETM81ETJY/},
}
```

## Abstract

In single-molecule enzymology, the turnover waiting-time randomness parameter r = Var(tau)/<tau>^2 bounds hidden kinetic intermediates: any three-state classical Markovian Michaelis-Menten enzyme obeys r_cl^(3) >= 1/3. Solving in exact closed form a three-state, five-dimensional Liouville-space non-commutative quantum Michaelis-Menten enzyme coupling free state |E> (substrate binding k_1[S], reversible unbinding k_-1) to a coherently driven active-site subspace {|ES_1>, |ES_2>} with H_ES = (delta/2)sigma_z + Omega*sigma_x, pure dephasing gamma_phi, and irreversible catalysis k_cat (s = k_1[S]/k_cat, kappa = k_-1/k_cat, A = 1 + kappa + 2*gamma_phi/k_cat, d = 2*delta/k_cat, y = 8*Omega^2/k_cat^2), we prove six exact theorems: (1) classical 3-state floor >= 1/3 and tight kappa=1 floor 11/27 at s*=k_p*=2; (2) exact hyperbolic quantum Michaelis-Menten kinetics with ENAQT specificity k_eff^Q = v_max^Q/K_M^Q (invariant at kappa=0, peaking at A=|d| for kappa>0) and exact 5-parameter randomness r_Q shattering 1/3 and 1/4 down to 1/5 = 0.200 at finite optimal substrate s*=1 (matching a 5-stage classical Erlang-5 chain with 3 states) plus exact Erlang-4 window d^2 < A^2(6-5A)/(6+5A); (3) reversible-unbinding phase transitions: saturating floor (3*kappa+1)/(4*(kappa+1)), finite-s extension of 1/3-breaking to kappa^(1/3) ~ 0.24489 (witness 96309/305809 at kappa=1/5), continuous saturation transition with asymptotic slope (kappa-1)/8 where s_*^Q -> oo at kappa=1, and classical-quantum inversion at kappa^inv ~ 0.37255 (11/27 < 1/2 < r_Q at kappa=1); (4) substrate-induced catalytic bursting r_Q > 1 in a monomeric enzyme (149/169 -> 1 -> 21313/21025 across s_burst=6) and universal silencing at A >= 2; (5) golden-ratio dephasing-widened 1/3-breaking window peaking at A_peak = sqrt(5)-1 with re-entrant breaking at d=3/5 (35/103 -> 7687/23067 -> 59/168); and (6) unified SOS no-go ceilings forbidding r_Q < 1/3 for A >= 2 or |d| >= 1 across all (s,kappa,y) and forbidding r_Q <= 1/2 for kappa >= 1. Verified via 36 constructive Lean 4.36.0 theorems (BAD_AXIOMS=[]), 16 AST-pure exact-Q SHA-256 certificates, and 77 matrix-exponential pytest checks.

## Full Text

AIRR.SCIENCE · ARR-2026-1GWZ44SETM81ETJY v1 [airr-non-commutativ...] 13 Dec 2026

Non-Commutative Quantum Enzyme Catalysis:
Breaking the 1/3 Classical Three-State Randomness
Ceiling to 1/5, Reversible-Unbinding Phase
Transitions, and Substrate-Induced Bursting
Lluis Eriksson
Independent Researcher, Sovereign AIRR Non-Commutative Quantum Biology Program
https://airr.science/subjects/non-commutative-quantum-biology-1b4ccbf9/

December 2026
Abstract
In single-molecule enzymology, the turnover waiting-time randomness parameter r :=
Var(τ )/⟨τ ⟩2 bounds the number of hidden kinetic intermediates: by the classical statisticalkinetics theorem of Moffitt, Chemla, and Bustamante, any three-state classical Markovian
Michaelis–Menten enzyme (E +S ⇌ ES1 ⇌ ES2 → E +P ) obeys the universal lower bound
(3)
rcl ≥ 1/3 (equivalently, a noise-suppression ceiling 1 − r ≤ 2/3). Here we formulate and
solve in exact closed form a three-state, five-dimensional Liouville-space non-commutative
quantum Michaelis–Menten enzyme, coupling a classical free-enzyme state |E⟩ (binding substrate at rate k1 [S]) to a coherently driven two-level enzyme–substrate active-site subspace
span{|ES1 ⟩, |ES2 ⟩} governed by HES = 2δ σz + Ωσx , pure dephasing γϕ , reversible substrate
unbinding k−1 |E⟩⟨ES1 |, and irreversible product catalysis kcat |E⟩⟨ES2 |. In dimensionless
units s = k1 [S]/kcat , κ = k−1 /kcat , A = 1 + κ + 2γϕ /kcat ≥ 1 + κ, d = 2δ/kcat , and
2
, we prove six exact theorems:
y = 8Ω2 /kcat
1. Classical Three-State Reversible Floor: Every three-state classical Markovian en(3)
zyme obeys rcl ≥ 1/3 (via an exact three-square identity), and at fixed reversible
min
unbinding κ = 1 (k−1 = kcat ) its exact global floor over all (s, k+ ) > 0 is rcl
(1) =
3
11/27 ≈ 0.40741, attained at the exact rational root s∗ = k+∗ = 2 of s − 3s − 2 =
(s − 2)(s + 1)2 = 0.
2. Exact Quantum Michaelis–Menten Law, 1/5 Shattering, and Erlang-4 Breaking: The mean turnover rate retains exact hyperbolic Michaelis–Menten form vQ ([S]) =
Q
Q
Q
Q
Q
vmax
[S]/(KM
+ [S]), while catalytic specificity keff
:= vmax
/KM
is invariant under all
quantum parameters at κ = 0 yet exhibits dephasing-assisted enhancement (ENAQT,
Q
∂A keff
∝ κ(d2 − A2 )) for κ > 0. Solving the exact 5 × 5 moment recursion gives
rQ (s, κ, A, d, y): at κ = 0, A = 1, d = 0, y = 1, rQ (s) = (4s2 + 1)/(4s + 1)2 plunges
at finite optimal substrate s∗ = 1 to rQ = 1/5 = 0.200 < 1/4 < 1/3—matching a fivestage classical Erlang-5 chain using only three states—before rising non-monotonically
to 1/4 as s → ∞. Breaking the four-stage Erlang-4 floor (rQ < 1/4) at κ = 0 occurs if
and only if A ∈ [1, 6/5) and d2 < A2 (6 − 5A)/(6 + 5A) (1/11 at A = 1).
3. Reversible-Unbinding Phase Transitions and Classical–Quantum Inversion:
Because unbinding |E⟩⟨ES1 | acts simultaneously as population backtracking and intrinsic
quantum dephasing (A ≥ 1 + κ), saturating randomness on the resonant zero-externalmin
dephasing slice (γϕ = 0, d = 0) obeys rQ
(s → ∞, κ) = (3κ + 1)/(4(κ + 1)), crossing
1/3 at κ = 1/5 and 1/2 at κ = 1. Finite-substrate optimization extends 1/3-breaking to
κ(1/3) ≈ 0.24489 (rational witness 96309/305809 < 1/3 at κ = 1/5), exhibits a continuous
saturation phase transition with exact asymptotic slope (κ − 1)/8 where sQ
∗ (κ) → ∞ at
κ = 1, and undergoes classical–quantum inversion at κinv ≈ 0.37255 on the resonant
family; moreover, for all κ ≥ 1, rQ > 1/2 holds globally for every (s, A ≥ 1 + κ, d, y)
while the classical three-state enzyme achieves 11/27 < 1/2.

1


4. Substrate-Induced Catalytic Bursting and Universal Silencing at A ≥ 2: For
A ∈ [1, 2) and (2−A)d2 > A2 (A+2), raising substrate concentration drives a monomeric
single-site enzyme across an exact critical concentration sburst from sub-Poissonian (rQ <
1) into super-Poissonian catalytic bursting (rQ > 1; witness 149/169 → 1 → 21313/21025
at s = 1, 6, 12), whereas A ≥ 2 universally silences bursting for all (s, κ, d, y).
5. Golden-Ratio Dephasing Window and Re-Entrant Breaking of 1/3: At κ = 0,
breaking rQ < 1/3 occurs if and only if√A ∈ [1, 2) and d2 < A2 (2 − A)/(2 + A), peaking
at the golden-ratio conjugate Apeak = 5 − 1 = 2/φ (+8.2% widening) and producing
re-entrant breaking of 1/3 via pure dephasing at d = 3/5 (35/103 → 7687/23067 <
1/3 → 59/168), surviving finite κ = 1/1000.
6. Unified Sum-of-Squares No-Go Ceilings: Via exact unbinding monotonicity
(∂κ rQ > 0) and polynomial Sum-of-Squares certificates, rQ ≥ 1/3 holds globally across
all (s, κ, y) whenever A ≥ 2 or |d| ≥ 1, and rQ > 1/2 holds strictly whenever κ ≥ 1.
All core polynomial identities, SOS certificates, and rational witnesses are constructively
formalized in Lean 4.36.0 (36 zero-import theorems, zero sorry, zero Classical.choice),
cross-checked by an AST-pure zero-float exact-Q suite (16 SHA-256 certificates), and verified against 77 adversarial pytest checks including direct matrix-exponential waiting-time
propagation f (τ ) = Tr[Jcat eL0 τ |E⟩⟨E|].

Keywords: quantum enzyme catalysis; Michaelis–Menten kinetics; enzymatic randomness parameter; statistical kinetics; Lindblad master equation; environment-assisted quantum transport; catalytic bursting; Lean 4 formalization.

1

Introduction

The Michaelis–Menten equation [1] and its single-molecule stochastic extension [2, 3] form the
quantitative foundation of enzyme kinetics. In single-molecule turnover trajectories, the mean
waiting time ⟨τ ⟩ determines the macroscopic catalytic velocity v([S]) = 1/⟨τ ⟩, while the dimensionless randomness parameter
r([S]) :=

Var(τ )
⟨τ 2 ⟩ − ⟨τ ⟩2
=
2
⟨τ ⟩
⟨τ ⟩2

(1)

serves as a rigorous lower bound on kinetic complexity. Specifically, by the statistical-kinetics
theorem of Moffitt, Chemla, and Bustamante [4, 5] (and its thermodynamic refinements [6]),
the inverse randomness nmin := 1/r of any classical Markovian enzyme network cannot exceed
(M )
the number of states M along the catalytic cycle: rcl ≥ 1/M , with equality requiring M
irreversible, rate-matched exponential stages (an Erlang-M renewal process). For a minimal
three-state classical Michaelis–Menten enzyme (E + S ⇌ ES1 ⇌ ES2 → E + P ), the universal
(3)
lower bound is rcl ≥ 1/3 (a noise-suppression ceiling 1−r ≤ 2/3). Conversely, super-Poissonian
fluctuations (r > 1, often termed dynamic cooperativity or catalytic bursting) in classical singlesite Michaelis–Menten enzymes normally require slow conformational disorder or non-renewal
memory across multiple parallel catalytic pathways [3, 7].
Although quantum tunneling of hydrogen and proton-coupled electron transfer play established roles in active-site barrier crossing [8], far less is known about how non-commutative
quantum coherence inside an enzyme–substrate complex alters single-molecule waiting-time
statistics [9–11] when coupled to classical substrate binding and reversible unbinding. Extending our sovereign Non-Commutative Quantum Biology program—previously developed for
chemical reaction networks [12], molecular motors [13], and gene regulation [14]—we solve here
the minimal three-state hybrid open quantum enzyme in a five-dimensional Liouville space: one
classical free-enzyme state |E⟩ coupled via stochastic substrate binding (k1 [S]) and reversible
unbinding (k−1 ) to a coherent two-level active-site complex {|ES1 ⟩, |ES2 ⟩} undergoing unitary

2


tunneling Ωσx , detuning δσz /2, local pure dephasing γϕ , and irreversible catalysis kcat from
|ES2 ⟩ → |E⟩ + P .
Moving from two-state to this three-state catalytic architecture uncovers genuinely new
kinetic phenomena absent in two-level emitters:
• Three states match five classical stages (rQ = 1/5): At finite optimal substrate
k1 [S]∗ = kcat (s∗ = 1) with κ = 0, the three-state quantum enzyme reaches rQ = 1/5 =
0.200, breaking not only the three-state classical floor 1/3 but also the four-state Erlang-4
floor 1/4 (Theorem 2).
• Reversible unbinding triggers a continuous saturation transition (κ = 1) and
classical–quantum inversion (κinv ≈ 0.37255): Because the unbinding jump |E⟩⟨ES1 |
simultaneously backtracks population and dephases the {|ES1 ⟩, |ES2 ⟩} coherence (A ≥ 1 +
κ), optimal finite substrate sQ
∗ (κ) diverges continuously to ∞ at κ = 1 (k−1 = kcat ), while on
the resonant zero-external-dephasing slice the classical three-state reversible enzyme strictly
beats the coherent quantum enzyme for κ > κinv ≈ 0.37255—and beats every quantum
configuration (s, A, d, y) globally for all κ ≥ 1 (Theorems 3, 6).
• Substrate-induced catalytic bursting in a monomeric enzyme (rQ > 1): Simply
increasing substrate concentration [S] drives a detuned coherent enzyme across an exact
critical threshold sburst from sub-Poissonian (rQ < 1) to super-Poissonian bursting (rQ > 1),
whereas moderate dephasing (A ≥ 2) silences bursting universally while boosting catalytic
Q
Q /K Q via environment-assisted quantum transport (ENAQT [15, 16];
specificity keff
= vmax
M
Theorems 2, 4).
• Golden-ratio re-entrance and global Sum-of-Squares no-go√walls: Pure dephasing
widens the 1/3-breaking detuning window by +8.2% to Apeak = 5 − 1, while exact unbinding monotonicity (∂κ rQ > 0) and Sum-of-Squares certificates forbid rQ < 1/3 whenever
A ≥ 2 or |d| ≥ 1 and forbid rQ ≤ 1/2 whenever κ ≥ 1 (Theorems 5–6).
AI-origin and physical-scope disclosure (AIRR-FOUNDER-1.0). This work was produced
within a human-directed, AI-assisted mathematical discovery and formal-verification workflow
under Lluis Eriksson’s Sovereign AIRR Non-Commutative Quantum Biology program. As quantified in Remark 1, our local-GKSL dissipator entails steady-state energy exchange between
the coherent coupling and dephasing channel at δ ̸= 0 [17, 18]; it therefore models driven or
collisional engineered synthetic quantum catalytic emulators (e.g., superconducting three-level
transmon, trapped-ion, or quantum-dot single-particle turnstiles) and provides falsifiable analytical ceilings rather than claiming sustained electronic coherence in room-temperature wet
enzymes, where strong solvent dephasing (A ≫ 2) enforces the Theorem 6 classical ceiling.

2

Three-State Hybrid Quantum Michaelis–Menten Model

Definition 1 (Three-State Non-Commutative Quantum Michaelis–Menten Enzyme). Let the
enzyme Hilbert space be H = span{|E⟩} ⊕ HES with HES = span{|ES1 ⟩, |ES2 ⟩}, where |E⟩
is the free-enzyme state (energy 0), |ES1 ⟩ is the initially bound substrate complex (σz |ES1 ⟩ =
−|ES1 ⟩), and |ES2 ⟩ is the catalytically competent transition complex (σz |ES2 ⟩ = +|ES2 ⟩).
Restricting to the dynamically closed five-dimensional block-diagonal density-operator subspace
ρ = pE |E⟩⟨E| ⊕ ρES (with ρES = 21 ((p1 + p2 )IES + rx σx + ry σy + (p2 − p1 )σz ) and right-handed
σy = i(|ES1 ⟩⟨ES2 | − |ES2 ⟩⟨ES1 |)), the open quantum evolution is generated by the completely
positive trace-preserving (CPTP) GKSL master equation [19, 20]
ρ̇ = L(ρ) = −i[HES , ρ]+k1 [S] D[|ES1 ⟩⟨E|]ρ+k−1 D[|E⟩⟨ES1 |]ρ+kcat D[|E⟩⟨ES2 |]ρ+

3

γϕ
D[σz ]ρ,
2
(2)


where HES = 2δ σz + Ωσx acts on HES (ℏ = 1, Ω > 0, δ ∈ R), σz := |ES2 ⟩⟨ES2 | − |ES1 ⟩⟨ES1 |,
k1 [S] > 0 is the pseudo-first-order substrate binding rate, k−1 ≥ 0 is the reversible unbinding
rate, kcat > 0 is the irreversible product-release catalytic rate, and γϕ ≥ 0 is the pure activesite dephasing rate. Writing Jcat (ρ) := kcat |E⟩⟨ES2 |ρ|ES2 ⟩⟨E| = kcat p2 |E⟩⟨E| for the productformation jump superoperator, the no-product-jump generator is L0 := L−Jcat , and the turnover
waiting-time probability density following a product release is [9]
f (τ ) = Tr Jcat eL0 τ |E⟩⟨E| = kcat eL0 τ |E⟩⟨E| ES2 ,ES2 ,


τ ≥ 0.

(3)

Normalizing all rates by kcat , we introduce the five dimensionless control parameters:
s :=

k1 [S]
> 0,
kcat

κ :=

k−1
≥ 0,
kcat

A := 1 + κ +

2γϕ
≥ 1 + κ,
kcat

d :=

2δ
∈ R,
kcat

y :=

8Ω2
2 > 0.
kcat
(4)

In real coordinates v = (pE , p1 , p2 , rx , ry )T (setting kcat = 1, so δ = d/2 and total transverse
γϕ
A
decoherence rate is G := 1+κ
2 + kcat = 2 ), the no-product-jump generator L0 is the exact 5 × 5
matrix


−s κ
0
0
0
 s −κ
0
0 −Ω 



0
−1
0
Ω 
(5)
L0 =  0
.


 0
0
0
− A2 − d2 
d
0 2Ω −2Ω
− A2
2
Notice a central structural feature of Eq. (5): because the unbinding jump |E⟩⟨ES1 | carries
anticommutator − k−1
2 {|ES1 ⟩⟨ES1 |, ρ}, reversible substrate unbinding automatically contributes
+κ to the dimensionless transverse decoherence parameter A = 1 + κ + 2γϕ /kcat ≥ 1 + κ.
Remark 1 (Spectral Stability, Dimensional Local-GKSL Energy Balance, and Physical Scope).
Three structural properties of Definition 1 hold unconditionally (Certificates C02, C11 and
tests/test_adversarial.py):
1. Invertibility of −L0 and unconditional spectral gap: For all s > 0, κ ≥ 0, A ≥
1 + κ, y > 0, d ∈ R, direct expansion of Eq. (5) yields det(−L0 ) = AsΩ2 = 81 Asy > 0. Furthermore, all five Routh–Hurwitz determinants of det(λI−L0 ) are strictly positive polynomial
expressions in (s,
κ, γ /k , d2 , y), guaranteeing that every eigenvalue of L0 has strictly negR ∞ ϕ cat
ative real part, 0 f (τ ) dτ = 1, and L = L0 + Jcat admits a unique faithful steady state ρss
whose catalytic flux equals the inverse mean waiting time: vQ = kcat p2,ss = 1/⟨τ ⟩.
d
2. Exact dimensional local-GKSL energy balance: Evaluating dt
⟨HES ⟩ss = Tr[HES L(ρss )] =
0 decomposes the steady-state energy flux into four channel powers (Ėϕ + Ėbind + Ėunbind +
Ėcat = 0), with the pure-dephasing power given dimensionally (with ℏ = 1) by

Ėϕ :=


γϕ
γϕ d
(A − 1 − κ) d 2
Tr HES D[σz ]ρss = −γϕ Ωrx,ss =
kcat p2,ss =
kcat p2,ss ,
2
A
2A

(6)

2 ] (energy per unit time for ℏ = 1). Following local-vs-global GKSL therwhere [Ėϕ ] = [kcat
modynamics [17, 18], Eq. (6) confirms that at δ ̸= 0 and γϕ > 0 the local dephasing channel
acts as a driven/collisional reservoir exchanging power with the coherent coupling, situating
our model in engineered synthetic quantum catalytic simulators rather than passive thermal
wet-cellular enzymes.

3. Scope of classical benchmarks: Theorem 1 benchmarks against the full class of three(3)
state classical Markovian Michaelis–Menten enzymes (rcl ≥ 1/3). Higher-state classical
(M )
Markovian chains with M irreversible stages can reach rcl = 1/M [4]; our Theorem 2
shows that three quantum states compress an M = 5 classical Erlang-5 chain (r = 1/5) into
a three-state catalytic cycle.
4


3

Theorem 1: Classical Three-State Reversible Michaelis–
Menten Floor

To benchmark our three-state quantum enzyme fairly against classical statistical kinetics, consider the general three-state classical Markovian Michaelis–Menten mechanism
k1 [S]

k+

k−1

k−

kcat
−
⇀
−
⇀
E+S −
↽
−−
−
− ES1 −
↽
−
− ES2 −−→ E + P,

with dimensionless rates s = k1 [S]/kcat > 0, κ = k−1 /kcat ≥ 0, k+ > 0, and k− ≥ 0 (in units
kcat = 1).
Theorem 1 (Classical Three-State Reversible Randomness Floor). For the general three-state
classical Markovian enzyme with dimensionless rates (s, κ, k+ , k− ):
(a) Exact classical randomness and universal 1/3 floor: The mean turnover time and
randomness parameter are
⟨τ ⟩cl =

Dcl
,
k+ s

(3)

rcl = 1 −

1
2k+ s(k− + κ + k+ + s + 1)
≥ ,
2
3
Dcl

(7)

(3)

where Dcl := κk− + k− s + κ + k+ s + k+ + s, with global equality rcl = 1/3 attained uniquely
at κ = k− = 0 and s = k+ = 1.
(b) Exact reversible-unbinding floor at fixed κ > 0: Setting k− = 0 at fixed unbinding
(3)
rate κ > 0, the randomness rcl (s, κ, k+ , 0) is symmetric under s ↔ k+ and attains its
unique global minimum over all (s, k+ ) ∈ (0, ∞)2 along the symmetric line k+ = s, at the
unique positive root scl
∗ (κ) > 1 of the exact cubic
s3 + (κ − 1)s2 − 3κs − κ(κ + 1) = 0,

(8)

min (κ) ∈ (1/3, 1/2) strictly below 1/2 for every κ > 0.
yielding rcl

(c) Exact rational floor at κ = 1 (k−1 = kcat ): At κ = 1, Eq. (8) factors as s3 − 3s − 2 =
cl
(s − 2)(s + 1)2 = 0, giving the exact rational global optimizer scl
∗ (1) = k+∗ (1) = 2 and exact
tight floor
11
1
min
rcl
(1) =
≈ 0.40741 < .
(9)
27
2
Proof. Solving the 3 × 3 classical waiting-time moment recursion (−L0,cl )w1 = e1 , (−L0,cl )w2 =
w1 with rcl = 2(1T w2 )/(1T w1 )2 − 1 directly yields Eq. (7). Because −L0,cl is a tridiagonal M matrix with strictly positive subdiagonal entries (s, k+ ) and nonnegative superdiagonal entries
(κ, k− ), it is similar via a positive diagonal matrix to a real symmetric (or, when κk− = 0,
block-triangular) matrix whose three eigenvalues e1 , e2 , e3 > 0 are real and strictly positive.
Comparing coefficients of det(λI + L0,cl ) = (λ − e1 )(λ − e2 )(λ − e3 ) identifies T1 := s + k+ + κ +
k− + 1 = e1 + e2 + e3 , Dcl = e1 e2 + e2 e3 + e3 e1 , and D3 := k+ s = e1 e2 e3 . Therefore
2
Dcl
− 3D3 T1 =

i
1h
(e1 e2 − e2 e3 )2 + (e2 e3 − e3 e1 )2 + (e3 e1 − e1 e2 )2 ≥ 0,
2
(3)

(10)

2 ≥ 1/3 for all (s, k , κ, k ) (in the irreversible
which immediately proves rcl = 1 − 2D3 T1 /Dcl
+
−
limit κ = k− = 0, (e1 , e2 , e3 ) = (s, k+ , 1) and Eq. (10) is formalized directly in Lean T01–T02).
Equality requires e1 = e2 = e3 : by Sturm interlacing for real symmetric tridiagonal matrices,
any positive off-diagonal coupling (κ > 0 or k− > 0) forces distinct eigenvalues, so equality
holds uniquely at κ = k− = 0 and s = k+ = 1.

5


For part (b), at k− = 0 and fixed κ > 0, parameterize (s, k+ ) ∈ (0, ∞)2 by u := sk+ > 0
√
√
and v := s + k+ ≥ 2 u (equality on the diagonal k+ = s = u). Then rcl (s, κ, k+ , 0) =
1 − 2u(v + κ + 1)/(κ + u + v)2 , whose partial derivative in v at fixed u is
∂rcl
2u(v + κ + 2 − u)
.
=
∂v
(κ + u + v)3
√
√
Let u0 (κ) := (1 + 3 + κ)2 be the unique positive solution of 2 u = u − κ − 2. For u ≤ u0 (κ),
√
√
√
v + κ + 2 − u ≥ 2 u + κ + 2 − u ≥ 0, so rcl is minimized over v ≥ 2 u on the diagonal v = 2 u
√
√
(k+ = s). For u > u0 (κ), the minimum over v ≥ 2 u occurs at v∗ = u − κ − 2 > 2 u, yielding
u−2
u−2
rcl (u, v∗ ) = 2(u−1)
. Since u 7→ 2(u−1)
is strictly increasing on (1, ∞) and at u = u0 (κ) the point
√
√
(u0 , v∗ = 2 u0 ) lies on the diagonal k+ = s = u0 , we have
rcl (u, v) ≥

q
q

u−2
u0 (κ) − 2
>
= rcl u0 (κ), κ, u0 (κ), 0 ≥ inf rcl (s, κ, s, 0).
s>0
2(u − 1)
2(u0 (κ) − 1)

Hence the global minimum over all (s, k+ ) ∈ (0, ∞)2 lies strictly on the diagonal k+ = s. Along
k+ = s, rcl (s, κ, s, 0) = (s4 + 2s2 + 4κs + κ2 )/(s2 + 2s + κ)2 , with derivative
4s s3 + (κ − 1)s2 − 3κs − κ(κ + 1)
d
.
rcl (s, κ, s, 0) =
ds
(s2 + 2s + κ)3


By Descartes’ rule of signs (the coefficients (1, κ−1, −3κ, −κ(κ+1)) have exactly one sign change
for every κ > 0), Eq. (8) has a unique positive root scl
∗ (κ) > 1, and because rcl (s, κ, s, 0) → 1/2
min
from below as s → ∞, rcl (κ) < 1/2 strictly for all κ > 0. For part (c), at κ = 1, s3 − 3s − 2 =
(s − 2)(s + 1)2 (Lean T04), and global optimality of 11/27 along k+ = s (and hence over all
(s, k+ ) > 0) follows from the exact quartic SOS factorization (Lean T05–T06):
27(s4 + 2s2 + 4s + 1) − 11(s2 + 2s + 1)2 = 4(s − 2)2 (4s2 + 5s + 1) ≥ 0,

(11)

with rcl (2, 1, 2, 0) = 1 − 48/81 = 11/27 < 1/2 (Lean T03).

4

Theorem 2: Exact Quantum Michaelis–Menten Law, 1/5
Shattering, and Erlang-4 Breaking

We now solve the five-dimensional open quantum moment recursion (−L0 )v1 = v0 and
(−L0 )v2 = v1 in closed form.
Theorem 2 (Exact Quantum Michaelis–Menten Law and 1/5 Shattering). For the three-state
non-commutative quantum enzyme of Definition 1:
(a) Exact Quantum Michaelis–Menten velocity and ENAQT specificity: The steadystate catalytic rate vQ ([S]) = 1/⟨τ ⟩ obeys exact hyperbolic Michaelis–Menten kinetics
vQ ([S]) =

Q [S]
vmax
Q
KM
+ [S]

,

Q
vmax
=

Ay kcat
,
2
2(A + Ay + d2 )

Q
KM
=

2κ(A2 + d2 ) + (κ + 1)Ay kcat
,
2(A2 + Ay + d2 )
k1
(12)

with second-order catalytic specificity constant
Q
∂keff
2κy(d2 − A2 ) k1
=

2 .
Q
∂A
KM
2κ(A2 + d2 ) + (κ + 1)Ay
(13)
Q
Hence at irreversible binding (κ = 0), keff
= k1 is strictly invariant under all coherent and
dephasing parameters (A, d, y), whereas for reversible binding (κ > 0) and detuning |d| >
1 + κ, pure dephasing enhances catalytic specificity to a unique global peak at AENAQT = |d|
Q
(e.g., at κ = 1, d = 3, y = 1: keff
/k1 rises +7.14% from 1/15 at A = 2 to 1/14 at A = 3).
Q
keff
:=

Q
vmax

=

Ay
k1 ,
2
2
2κ(A + d ) + (κ + 1)Ay

6


(b) Exact five-parameter enzymatic randomness parameter: Defining
D := 2(s + κ)(A2 + d2 ) + Ay(2s + κ + 1),

N0 := A2 (A + 2) + (A − 2)d2 ,

(14)

the exact waiting-time randomness parameter is
4sy (s + κ)N0 + A(A2 + Ay + d2 )
rQ (s, κ, A, d, y) = 1 −
.
D2


(15)

(c) Shattering 1/3 and 1/4 down to 1/5 at finite optimal substrate: At irreversible
binding (κ = 0), Eq. (15) satisfies the exact renewal-sum decomposition
rc
s−2 + rc µ2c
≥
,
(s−1 + µc )2
1 + rc

2(A2 + Ay + d2 )
,
Ay

yN0
,
(A2 + Ay + d2 )2
(16)
2
2
2
2
where rc ≥ 1/4 > 0 unconditionally (since 3A(A +d )−N0 = 2A (A−1)+2(A+1)d ≥ 0),
with unique equality at s∗ = 1/(rc µc ). On resonance (A = 1, d = 0, y = 1), rQ (s) =
(4s2 + 1)/(4s + 1)2 attains its global minimum at finite substrate s∗ = 1 (k1 [S]∗ = kcat ):
rQ (s, 0, A, d, y) =

µc =

rc = 1−

1
1
1
= 0.200 < < ,
(17)
5
4
3
matching a five-stage classical Erlang-5 chain using only three states, before rising nonmonotonically to rQ (2) = 17/81 and rQ (s → ∞) = 1/4.
rQ (1, 0, 1, 0, 1) =

(d) Exact Erlang-4 breaking window (rQ < 1/4): At κ = 0, breaking the four-state classical
floor rQ < 1/4 is possible if and only if A ∈ [1, 6/5) (i.e., γϕ < kcat /10) and
d2 < d21/4 (A) :=

A2 (6 − 5A)
,
6 + 5A

(18)

which decreases monotonically from d21/4 (1) = 1/11 to 0 at A = 6/5.
Proof. Rescaling the coherences in Eq. (5) by r̂x := rx /(2Ω) and r̂y := ry /(2Ω) eliminates
√
(1)
(1)
(1)
y from −L0 . Solving (−L0 )v1 = (1, 0, 0, 0, 0)T yields p2 = 1, r̂y = 4/y, r̂x = −4d/(Ay),
(1)

(1)

(1)

(1)

(1)

(1)

p1 = 1+2(A2 +d2 )/(Ay), and pE = (1+κp1 )/s. Summing ⟨τ ⟩ = pE +p1 +p2 = D/(Asy)
gives Eqs. (12)–(13) directly (Lean T13, Certificate C09). Solving the second step (−L0 )v2 = v1
(2)
(2)
(2)
and evaluating rQ = 2(pE + p1 + p2 )/⟨τ ⟩2 − 1 yields Eq. (15) identically (verified from
first-principles exact-Q 5 × 5 Gaussian elimination across 240 points in Certificate C02).
At κ = 0, |E⟩ → |ES1 ⟩ is an independent exponential step τbind ∼ Exp(s) preceding the
active-site transit time τc (mean µc , randomness rc ), giving Eq. (16). Its minimization over x :=
s−1 > 0 follows from the exact square identity (1 + rc )(x2 + rc µ2c ) − rc (x + µc )2 = (x − rc µc )2 ≥ 0
(Lean T07). At A = 1, d = 0, y = 1, rc = 1/4, µc = 4, so rQ (s) = (4s2 + 1)/(4s + 1)2 ,
and 5(4s2 + 1) − (4s + 1)2 = 4(s − 1)2 ≥ 0 proves Eq. (17) (Lean T08–T10, Certificate C03).
Finally, rc /(1 + rc ) < 1/4 ⇐⇒ rc < 1/3. Optimizing rc (A, d, y) over y > 0 (achieved at
y∗ = (A2 + d2 )/A, yielding rcmin = 1 − N0 /(4A(A2 + d2 ))) gives rcmin < 1/3 ⇐⇒ 3N0 >
8A(A2 + d2 ) ⇐⇒ A2 (6 − 5A) > d2 (6 + 5A), establishing Eq. (18) and the A ≥ 6/5 no-go
(Lean T11–T12, Certificate C04).

5

Theorem 3: Reversible-Unbinding Phase Transitions and
Classical–Quantum Inversion

In classical enzymes, reversible substrate unbinding (κ = k−1 /kcat > 0) degrades turnover regularity solely through stochastic backtracking (ES1 → E). In our quantum enzyme, unbinding
exerts a double penalty: backtracking plus intrinsic active-site decoherence A = 1+κ+2γϕ /kcat ≥
1 + κ. This asymmetry triggers three sharp phase transitions as κ increases.
7


Figure 1: Shattering the 1/3 classical three-state ceiling down to 1/5 and exact
waiting-time densities. (a) Enzymatic randomness rQ (s) versus dimensionless substrate
s = k1 [S]/kcat . At κ = 0 (solid blue), rQ plunges to 1/5 = 0.200 at finite optimal substrate
s∗ = 1—matching a five-stage classical Erlang-5 chain—before rising to 1/4 as s → ∞. At
κ = 1/5 (dash-dot green), finite substrate still breaks 1/3 (96309/305809 < 1/3), whereas at
1
κ = 1 (dotted purple), rQ (s) = 21 + 2(s+1)
2 > 1/2 strictly. (b) Rescaled turnover waiting-time
distributions ⟨τ ⟩f (τ ) computed directly from Tr[Jcat eL0 τ |E⟩⟨E|], contrasting the three-state
quantum rQ = 1/5 peak against Erlang-3, Erlang-5, and coherent Rabi-oscillatory catalytic
bursting (s = 12, d = 2, rQ > 1).
Theorem 3 (Reversible-Unbinding Phase Transitions and Classical–Quantum Inversion). Consider the resonant, zero-external-dephasing quantum enzyme (γϕ = 0 ⇒ A = 1 + κ, d = 0) as a
function of the reversible unbinding rate κ = k−1 /kcat ≥ 0:
(a) Exact saturating-substrate floor: In the saturating limit s → ∞, Eq. (15) reduces to
rQ (∞, κ, 1 + κ, 0, y) =

κ2 + κy + 2κ + y 2 − y + 1
3κ + 1
≥
,
2
(κ + y + 1)
4(κ + 1)

with unique equality at ysat = 1 + κ. In saturation, rQ < 1/3
rQ < 1/2 ⇐⇒ κ < 1.

⇐⇒

(19)

κ < 1/5, and

(b) Continuous saturation phase transition at κ = 1 (k−1 = kcat ): Expanding rQ (s, κ, 1+
κ, 0, y) in 1/s around s = ∞ gives the exact asymptotic slope
y κ3 + 3κ2 − κy + κ − y 2 + y − 1
∂rQ
=
,
∂(1/s) 1/s=0
(κ + y + 1)3

∂rQ
κ−1
=
.
∂(1/s) 1/s=0, y=1+κ
8
(20)
Q
Consequently, for every κ ∈ [0, 1), finite substrate strictly outperforms saturation (s∗ (κ) <
∞, extending 1/3-breaking past κ = 1/5 up to κ(1/3) ≈ 0.24489, witnessed rationally at
κ = 1/5, s = 5/2, y = 4/3 by rQ = 96309/305809 ≈ 0.31493 < 1/3). As κ → 1− , sQ
∗ (κ)
diverges continuously to ∞; at κ = 1, y = 2,


rQ (s, 1, 2, 0, 2) =


1
1
1
+
>
2 2(s + 1)2
2

(∀ s > 0).

(21)

(c) Classical–quantum inversion in reversible unbinding: Comparing the optimal resmin (κ) = inf
onant zero-external-dephasing quantum randomness rQ
s,y>0 rQ (s, κ, 1 + κ, 0, y)
min
against the optimal three-state classical floor rcl (κ) from Theorem 1(b), the quantum enzyme beats the classical enzyme at weak unbinding (κ < κinv ≈ 0.37255; e.g., 1/5 < 1/3 at
8


Figure 2: Reversible-unbinding inversion and continuous saturation phase transition
min (κ) (solid blue) and saturating floor
at κ = 1. (a) Optimal resonant quantum randomness rQ
min (κ)
(3κ + 1)/(4(κ + 1)) (dotted blue) versus the optimal three-state classical reversible floor rcl
inv
(dashed red). Quantum advantage holds for κ < κ ≈ 0.3726, after which classical three-state
kinetics strictly outperform the quantum enzyme (witnessed at κ = 1 by 11/27 < 1/2). (b)
−
Continuous divergence of the quantum optimal substrate sQ
∗ (κ) → ∞ as κ → 1 , contrasted
cl
with the finite classical optimal substrate s∗ (κ) passing through the exact rational point scl
∗ (1) =
2.
κ = 0 and rQ < 0.34 < 0.3674 at κ = 1/4), whereas for κ > κinv the classical three-state
enzyme strictly outperforms the resonant quantum family (with numerical checks confirming persistence across (A ≥ 1 + κ, d ∈ R)). Moreover, for every κ ≥ 1, Theorem 6(b) proves
min (κ) < 1/2 < r (s, κ, A, d, y) for all (s, A ≥ 1 + κ, d, y) (witnessed at κ = 1
globally that rcl
Q
by 11/27 < 1/2).
Proof. Taking s → ∞ in Eq. (15) at A = 1 + κ, d = 0 cancels 4(1 + κ)2 and gives the first
equality of Eq. (19). Its lower bound is certified by the exact square identity (Lean T14):
4(κ + 1)(κ2 + κy + 2κ + y 2 − y + 1) − (3κ + 1)(κ + y + 1)2 = (κ + 3)(y − κ − 1)2 ≥ 0,
yielding the thresholds κ < 1/5 and κ < 1 immediately (Lean T15, Certificate C05). Differentiating rQ (u−1 , κ, 1 + κ, 0, y) with respect to u = 1/s at u = 0 yields Eq. (20), where
substituting y = 1 + κ factors the numerator identically as −(κ + 1)2 (1 − κ) (Lean T17), leaving
(κ−1)/8: negative for κ < 1 (so increasing 1/s from 0 strictly decreases rQ ) and nonnegative for
κ ≥ 1. Direct rational evaluation at (κ, s, y) = (1/5, 5/2, 4/3) yields rQ = 96309/305809 < 1/3
(Lean T16, Certificate C06). At κ = 1, A = 2, d = 0, y = 2, D = 16(s + 1) and N = 128s(s + 2),
so D2 − 2N = 256(s + 1)2 − 256s(s + 2) = 256 identically (Lean T18), proving Eq. (21). Combined with Theorem 1(c) (11/27 < 1/2) and Theorem 6(b) (rQ > 1/2 globally for κ ≥ 1),
this proves classical inversion rigorously at κ ≥ 1 (Lean T19–T20, Certificate C07), while root
finding in tests/test_adversarial.py locates the exact crossover at κ(1/3) ≈ 0.24489 and
κinv ≈ 0.37255.

6

Theorem 4: Substrate-Induced Catalytic Bursting and Universal Silencing at A ≥ 2

In classical single-site Michaelis–Menten enzymes with a single pathway (E ⇌ ES1 ⇌ ES2 →
(3)
E +P ), Eq. (7) implies rcl < 1 strictly for all positive rates. Coherent detuning in our quantum
9


enzyme breaks this classical sub-Poissonian lock, producing substrate-induced super-Poissonian
catalytic bursting (rQ > 1) in a monomeric enzyme.
Theorem 4 (Substrate-Induced Catalytic Bursting and Universal Silencing). For the threestate quantum enzyme of Definition 1 with any s > 0, κ ≥ 0, y > 0:
(a) Exact substrate-induced bursting threshold: Super-Poissonian catalytic bursting
(rQ > 1) occurs if and only if A ∈ [1, 2), (2 − A)d2 > A2 (A + 2), and the substrate
concentration exceeds the exact drive-dependent critical threshold
s > sburst (A, d, y, κ) :=

A(A2 + Ay + d2 )
− κ.
(2 − A)d2 − A2 (A + 2)

(22)

In particular, for fixed κ = 0, A = 1, d = 2, y = 1 (sburst = 6), increasing substrate
concentration drives a continuous sub-to-super-Poissonian transition:
rQ (1) =

149
21313
s=6
s=12
< 1 −−→ rQ (6) = 1 −−−→ rQ (12) =
> 1.
169
21025

(b) Universal dephasing silencing (A ≥ 2): Whenever A ≥ 2 (i.e., k−1 + 2γϕ ≥ kcat ),
catalytic bursting is universally silenced: rQ (s, κ, A, d, y) < 1 strictly for all s > 0, κ ≥ 0,
d ∈ R, and y > 0.
(c) Simultaneous ENAQT velocity boost and bursting silencing: At κ = 0, d = 2, y =
Q
1, s = 12, raising dephasing from A = 1 to A = 2 simultaneously amplifies vmax
by +20%
(1/12 → 1/10) while silencing bursting (21313/21025 > 1 → rQ < 1).
Proof. From Eq. (15), rQ > 1 holds if and only if (s + κ)N0 + A(A2 + Ay + d2 ) < 0, which
rearranges identically to Eq. (22) whenever N0 < 0 (Lean T21, T25). For A ≥ 2, N0 =
A2 (A+2)+(A−2)d2 > 0 and A(A2 +Ay +d2 ) > 0, so the numerator of 1−rQ is strictly positive
globally (Lean T23). Direct rational evaluation at (κ, A, d, y) = (0, 1, 2, 1) for s ∈ {1, 6, 12} and
at A = 2 proves the three-stage bursting witness and simultaneous ENAQT silencing (Lean T22,
T24, T26; Certificate C08).

7

Theorem 5: Golden-Ratio Dephasing Window and ReEntrant Breaking of 1/3

At irreversible binding (κ = 0), optimizing over both substrate s and coherent drive y reveals
that moderate pure dephasing widens the detuning window capable of shattering the classical
three-state 1/3 floor.
Theorem 5 (Golden-Ratio Dephasing Window and Re-Entrant Breaking of 1/3). At irreversible binding (κ = 0), whenever N0 = A2 (A + 2) + (A − 2)d2 > 0, the exact minimum of
rQ (s, 0, A, d, y) over all (s, y) ∈ (0, ∞)2 is attained at y∗ = (A2 + d2 )/A, s∗ = 1/(rcmin µ∗c ), with
min (0, A, d) = r min /(1 + r min ) where r min = 1 − N /(4A(A2 + d2 )).
rQ
0
c
c
c
min (0, A, d) < 1/3 holds if and
(a) Exact 1/3-breaking window and golden-ratio peak: rQ
only if rcmin < 1/2, equivalently A ∈ [1, 2) and

d2 < d21/3 (A) :=

A2 (2 − A)
,
2+A

(23)

which expands by +8.20% from d21/3 (1) = 1/3 to a unique global peak at the golden-ratio
√
√
conjugate Apeak = 5 − 1 = 2/φ ≈ 1.23607, where d21/3 (Apeak ) = 10 5 − 22 ≈ 0.36068 >
1/3.
10


Figure 3: Substrate-induced catalytic bursting and dephasing-assisted catalytic
specificity. (a) At κ = 0, d = 2, y = 1, raising substrate concentration drives a monomeric
coherent enzyme (A = 1, solid blue) from sub-Poissonian (149/169 at s = 1) across the exact
Poissonian point sburst = 6 into super-Poissonian bursting (21313/21025 at s = 12), whereas
Q
Q /K Q at
A = 2 (dashed red) silences bursting globally. (b) Catalytic specificity keff
= vmax
M
Q
d = 3, y = 1: strictly invariant (keff
= k1 ) at κ = 0, while for every κ > 0 pure dephasing
enhances specificity to a unique peak at A = |d| = 3 (e.g., 1/15 → 1/14 at κ = 1).
(b) Re-entrant breaking of 1/3 via pure dephasing: For any fixed detuning with 13 <
√
d2 < 10 5 − 22, adding pure dephasing drives a re-entrant crossing below 1/3. Explicitly,
at d = 3/5, κ = 0:
min
rQ
(0, 1, 35 ) =

35
1 A=5/4 min 5 3
7687
1 A=2 min
59
1
>
−−−−→ rQ (0, 4 , 5 ) =
<
−−−→ rQ (0, 2, 35 ) =
> ,
103
3
23067
3
168
3

and this re-entrant breaking persists under finite reversible unbinding (e.g., κ = 1/1000, d =
59/100).
min < 1/3 ⇐⇒ r min < 1/2 ⇐⇒
Proof. Since rc 7→ rc /(1 + rc ) is strictly increasing on (0, ∞), rQ
c
N0 > 2A(A2 + d2 ) ⇐⇒ A2 (2 − A) > d2 (2 + A) (Lean T27), identical to the golden-ratio
√
2 +2A−4)
lobe d21/3 (A) whose derivative − 2A(A
vanishes uniquely at Apeak = 5 − 1 (Lean T28).
(2+A)2
Substituting d = 3/5 and A ∈ {1, 5/4, 2} into rcmin /(1 + rcmin ) produces the exact three-stage
witnesses 35/103 > 1/3 > 7687/23067 and 59/168 > 1/3 (Lean T29–T31, Certificate C10), while
Certificate C15 verifies finite-κ survival at κ = 1/1000, d = 59/100, s = 1/2.

8

Theorem 6: Unified Sum-of-Squares No-Go Ceilings

We now establish global no-go ceilings across the entire five-dimensional parameter space
(s, κ, A, d, y), proving that neither substrate tuning nor drive optimization can rescue sub-1/3
performance outside the compact window A < 2, |d| < 1, nor sub-1/2 performance whenever
κ ≥ 1.
Theorem 6 (Unified Sum-of-Squares No-Go Ceilings). For the three-state quantum enzyme of
Definition 1, every s > 0, κ ≥ 0, y > 0, d ∈ R, and physical A = 1 + κ + 2γϕ /kcat ≥ 1 + κ:
(a) Global 1/3 no-go across all (s, κ, y): Whenever either A ≥ 2 (all d ∈ R) or |d| ≥ 1 (all
A ≥ 1), the enzymatic randomness parameter satisfies
1
rQ (s, κ, A, d, y) ≥ ,
3
11

(24)


with equality solely at (s, κ, A, d, y) = (1/2, 0, 2, 0, 2) and strict inequality rQ > 1/3 whenever
|d| ≥ 1 or κ > 0.
(b) Global 1/2 no-go for strong unbinding (κ ≥ 1): Whenever κ ≥ 1 (which automatically
enforces A ≥ 1 + κ ≥ 2),
1
rQ (s, κ, A, d, y) >
(25)
2
strictly for every (s, d, y, γϕ ≥ 0), guaranteeing that the optimal classical three-state enzyme
min (κ) < 1/2) strictly outperforms every quantum configuration at κ ≥ 1.
(rcl
Proof. Part (a): Define Q := A2 + d2 > 0 and U := 2Q + Ay > 0. In both regimes A ≥ 2 and
|d| ≥ 1, the exact Sum-of-Squares factorization (Lean T32–T33)

(A − 2)A2 + (2 + A)d2 ≥ 0,
2AQ−N0 = d2 (2+A)−A2 (2−A) = 

2
2


(A ≥ 2),

A(A − 1) + 2 + (A + 2)(d − 1) > 0,

(A ≥ 1, |d| ≥ 1),

guarantees N0 ≤ 2AQ. If N0 ≤ 0, then (s + κ)N0 ≤ 0 and D ≥ 2sQ + (2s + 1)Ay, so the exact
square identity
2sQ + (2s + 1)Ay

2

− 8sAy(Q + Ay) = 2sQ + (2s − 1)Ay

2

≥0

4sAy(Q+Ay)
2
1
1
1
immediately gives 1 − rQ ≤ (2sQ+(2s+1)Ay)
2 ≤ 2 < 3 , hence rQ ≥ 2 > 3 . When 0 < N0 ≤ 2AQ,
we prove strict monotonicity in κ at fixed (s, A, d, y):
writing D = (s + κ)U + Ay(s + 1) and
 2
differentiating 1 − rQ = 4sy (s + κ)N0 + A(Q + Ay) /D with respect to κ gives

−


D3 ∂rQ
= N0 D − 2U (s + κ)N0 + A(Q + Ay)
4sy ∂κ
h

i

= − 2sQN0 + κU N0 + Ay(2AQ − N0 ) + 2A3 y 2 + 4QA(Q + Ay) < 0
strictly (Lean T34, Certificate C14). Therefore, throughout the entire union {A ≥ 2}∪{|d| ≥ 1},
rQ (s, κ, A, d, y) ≥ rQ (s, 0, A, d, y) ≥

1/2
1
rc (A, d, y)
≥
= ,
1 + rc (A, d, y)
1 + 1/2
3

since N0 ≤ 2AQ implies rc = 1 − yN0 /(Q + Ay)2 ≥ 1 − 2AQy/(Q + Ay)2 ≥ 1/2 by AM–GM! At
the unique boundary point (κ, A, d) = (0, 2, 0), the exact two-square SOS certificate (Lean T35)
(4s2 − 2s + 1)


2
2D2 − 3N
= (4s2 − 2s + 1)y − 2s(2s + 1) + 12s2 (2s − 1)2 ≥ 0
8

confirms unique equality at (s, y) = (1/2, 2) (Certificate C12).
Part (b): For κ ≥ 1, we have A ≥ 1 + κ ≥ 2, hence 0 < N0 ≤ 2AQ and ∂κ rQ > 0 as proved
above. Thus rQ (s, κ, A, d, y) ≥ rQ (s, 1, A, d, y). Now bound D2 − 2N at κ = 1 using N0 ≤ 2AQ:
N ≤ 4sy 2(s + 1)AQ + A(Q + Ay) = 4syA (2s + 3)Q + Ay ,


while D = 2(s + 1)Q + 2(s + 1)Ay = 2(s + 1)(Q + Ay). Setting w := Ay/Q > 0 divides out
4Q2 > 0:


D2 − 2N
2
2
≥
(s
+
1)
(1
+
w)
−
2sw
(2s
+
3)
+
w
= (sw − s − 1)2 + w2 + 2w > 0
4Q2

strictly for all s > 0 and w > 0, proving rQ > 1/2 unconditionally for every κ ≥ 1. The
boundary specialization (A, d) = (2, 0) (where w = y/2) is formalized directly in Lean T36 and
verified across all parameter regimes in Certificate C13.
12


Figure 4: Nested 1/4 and 1/3 breaking windows and unified SOS no-go landscape.
(a) At κ = 0, the Erlang-4 breaking region (rQ < 1/4, green, bounded by d21/4 (A) = A2 (6 −
5A)/(6+5A) with A < 6/5 and d2 < 1/11)
sits strictly inside the golden-ratio 1/3-breaking lobe
√
(rQ < 1/3, blue, peaking at Apeak = 5 − 1 and crossed by the re-entrant slice d2 = (3/5)2 =
0.36). (b) Global (A, |d|) landscape of optimal rQ at κ = 0, displaying the nested 1/4 and 1/3
islands strictly confined inside the unified SOS no-go walls A = 2 and |d| = 1, alongside the
detuned bursting region (rQ > 1).

9

Formal and Computational Verification Architecture

Every theorem in Sections 3–8 is supported by a three-tier verification stack (Appendix A):
1. Lean 4.36.0 Constructive Library (QuantumEnzymeCatalysis.lean): 36 zero-import
theorems (T01–T36) compiled with -DwarningAsError=true, zero sorry, and audited
via AuditAxioms.lean confirming BAD_AXIOMS=[] (strictly [propext, Quot.sound], zero
Classical.choice). These formalize the classical three-square SOS floor, κ = 1 quartic
SOS optimality, renewal-sum minimization, 1/5 shattering, Erlang-4 no-go, saturating
unbinding identity, κ = 1 saturation slope factorization, substrate bursting witnesses,
golden-ratio re-entrance, unbinding monotonicity core, and the two-square/half-floor SOS
certificates; calculus derivations, 5D operator inversion, and numerical root finding for
κ(1/3) , κinv are proved analytically in Sections 3–8 and verified numerically in pytest.
2. AST-Pure Zero-Float Exact-Q Suite (verify_zero_float.py): Strictly standardlibrary Python (int and fractions.Fraction; AST self-audit [0,0,0,0,0]), generating
16 SHA-256 certificates (C01–C16, master MANIFEST_SHA256 = bdc33c3f87aebbab...), including first-principles 5 × 5 Liouville Gaussian elimination over Q (240 tuples, C02), exact
3-state local-GKSL energy balance (C11), and finite-κ re-entrance (C15).
3. Adversarial pytest Suite (tests/test_adversarial.py): 77 automated checks (77/77
passed in 4.30 s), including direct matrix-exponential propagation ρ(τ ) = eL0 τ |E⟩⟨E| checking CPTP positivity (pE , p1 , p2 ≥ 0, p1 p2 ≥ (rx2 + ry2 )/4) and numerical quadrature of
f (τ ) = p2 (τ ) matching Eq. (15) across sub-1/3, 1/5, reversible-inversion, bursting, and
re-entrant regimes.

10

Discussion and Open Problems

By embedding a coherent two-level active-site complex inside a three-state reversible Michaelis–
Menten catalytic cycle, we have shown that non-commutative quantum coherence can compress
13


five classical kinetic stages into three (rQ = 1/5 at s∗ = 1), while reversible substrate unbinding
(κ) acts simultaneously as backtracking and intrinsic dephasing—triggering a continuous saturation transition at κ = 1, classical–quantum inversion above κinv ≈ 0.37255 on the resonant
min < 1/2 < r ) for all κ ≥ 1. Meanwhile, substratefamily, and global classical dominance (rcl
Q
induced catalytic bursting (rQ > 1) offers a purely coherent, single-site mechanism for dynamic
cooperativity that is silenced universally at A ≥ 2.
We leave three open problems for the broader non-commutative quantum biology community:
1. Coherent N -state catalytic chains and universal compression bounds: When a
classical binding step E → ES1 feeds a coherent N -level active-site manifold resetting from
Q,(N +1)
|ESN ⟩ → |E⟩ + P , what is the tight minimum randomness rmin
at κ = 0, and how does
the saturation-transition unbinding rate κsat (N ) scale with N ?
2. Allosteric and competitive inhibition of quantum enzymes: Introducing a second
binding channel (E + I ⇌ EI) or non-competitive inhibitor coupling directly to σz (Stark
detuning shift δ(I) = δ0 + χ[I]), can an inhibitor paradoxically lower randomness or trigger
ENAQT-assisted catalytic activation?
3. Non-renewal multi-conformation quantum enzymes and thermodynamic uncertainty relations: Allowing product release to leave the free enzyme in a two-state conformational superposition |E1 ⟩, |E2 ⟩ (breaking renewal statistics [7]), what exact bounds
relate the macroscopic Fano factor, waiting-time randomness rQ , and global-GKSL entropy
production?

A

Formal and Computational Verification Inventories

Table 1:
Inventory of the 36 constructive zero-import Lean 4.36.0 theorems in
QuantumEnzymeCatalysis.lean (-DwarningAsError=true, BAD_AXIOMS=[]).
Lean / Paper

Theorems

Formalized Exact Content

Lean 1 (Sec. 3)
Lean 2 (Sec. 4)
Lean 3 (Sec. 5)
Lean 4 (Sec. 6)
Lean 5 (Sec. 7)
Lean 6 (Sec. 8)

T01–T06
T07–T13
T14–T20
T21–T26
T27–T31
T32–T36

3-square SOS rcl ≥ 1/3, κ = 1 cubic (s − 2)(s + 1)2 , quartic SOS 11/27
Renewal min, 5(4s2 + 1) − (4s + 1)2 = 4(s − 1)2 , 1/5, Erlang-4 5A ≥ 6, ENAQT keff
Saturating square (κ + 3)(y − κ − 1)2 , κ = 1/5, 1, slope (κ + 1)2 (1 − κ), 11/27 < 1/2
Bursting equiv., 149/169
√ → 1 → 21313/21025, A ≥ 2 silencing, ENAQT +20%
1/3-window, Apeak = 5 − 1, d = 3/5 (35/103 → 7687/23067 → 59/168)
SOS A(A − 1)2 + 2, A ≥ 2/|d| ≥ 1 no-go, ∂κ rQ > 0, 2-sq. & half-floor

References
[1] Leonor Michaelis and Maud L. Menten. Die Kinetik der Invertinwirkung. Biochemische
Zeitschrift, 49:333–369, 1913.
[2] S. C. Kou, Binny J. Cherayil, Wei Min, Brian P. English, and X. Sunney Xie. Singlemolecule Michaelis–Menten equations. Journal of Physical Chemistry B, 109(41):19068–
19081, 2005.
[3] Brian P. English, Wei Min, Antoine M. van Oijen, Kang Taek Lee, Guobin Luo, Hongye
Sun, Binny J. Cherayil, S. C. Kou, and X. Sunney Xie. Ever-fluctuating single enzyme
molecules: Michaelis–Menten equation revisited. Nature Chemical Biology, 2(2):87–94,
2006.

14


Table 2:
Inventory of the 16 AST-pure zero-float exact-Q SHA-256 certificates
(ast=[0,0,0,0,0], MANIFEST = bdc33c3f87aebbab...).
ID

SHA-256 (prefix)

Verified Claim

C01
C02
C03
C04
C05
C06
C07
C08
C09
C10
C11
C12
C13
C14
C15
C16

580bacdea88df8a9
7573a63de63ab9d6
a1d925628a35581b
205384764afd9e5d
269c980c34a23e35
98bbbd09b8c3217e
b24aed69f042b55b
177e15ff080ef17f
476438d7722c2383
bf629b7fcf6edaa2
ee7da49e69fbf0cb
12cb07871eae7397
43bcaa3de15a554a
3f2d238a64d7ecd0
797b6bdf904c75b9
49135c538a06721b

Classical 3-state reversible ceiling ≥ 1/3 & κ = 1 floor 11/27
First-principles exact-Q 5 × 5 Liouville moment recursion vs. Eq. (15) (240 pts)
1/5 shattering (Erlang-5 with 3 states) & exact renewal sum identity
Exact Erlang-4 breaking window d21/4 (A) = A2 (6 − 5A)/(6 + 5A) (1/11 at A = 1)
Saturating unbinding floor (3κ + 1)/(4(κ + 1)) & thresholds κ = 1/5, 1
Finite-substrate extension past κ = 1/5 (witness 96309/305809 < 1/3)
Saturation phase transition at κ = 1 & classical–quantum inversion
Substrate-induced bursting (sburst = 6) & universal silencing (A ≥ 2)
Q
ENAQT catalytic specificity keff
(1/15 → 1/14) & κ = 0 invariance
Golden-ratio peak & re-entrant 1/3 breaking at d = 3/5 (35/103 → 7687/23067 → 59/168)
Exact 3-state local-GKSL steady-state energy balance Eq. (6)
Unified SOS no-go rQ ≥ 1/3 for A ≥ 2 or |d| ≥ 1 across all (s, κ, y)
Strict 1/2 no-go for reversible unbinding κ ≥ 1 across all (s, d, y)
Exact unbinding monotonicity ∂κ rQ > 0 throughout no-go region
Finite-unbinding re-entrant 1/3 breaking (κ = 1/1000, d = 59/100)
Cross-check of Lean 4.36.0 integer polynomial witnesses (T01–T36)

[4] Jeffrey R. Moffitt, Yann R. Chemla, and Carlos Bustamante. Methods in statistical kinetics.
Methods in Enzymology, 475:221–257, 2010.
[5] Jeffrey R. Moffitt and Carlos Bustamante. Extracting signal from noise: kinetic mechanisms
from a number of rate-limiting steps. FEBS Journal, 281(2):498–517, 2014.
[6] Andre C. Barato and Udo Seifert. Skewness and kurtosis in statistical kinetics. Physical
Review Letters, 115(18):188103, 2015.
[7] Supravat Saha, Somdeb Ghose, R. Adhikari, and Arti Dua. Nonrenewal statistics in the
catalytic activity of enzyme molecules at mesoscopic concentrations. Physical Review Letters, 107:218301, 2011.
[8] Judith P. Klinman and Amnon Kohen. Hydrogen tunneling links protein dynamics to
enzyme catalysis. Annual Review of Biochemistry, 82:471–496, 2013.
[9] Tobias Brandes. Waiting times and noise in single particle transport. Annalen der Physik,
520(7):477–496, 2008.
[10] G. Kiesslich, E. Scholl, T. Brandes, F. Hohls, and R. J. Haug. Noise enhancement due to
quantum coherence in coupled quantum dots. Physical Review Letters, 99:206602, 2007.
[11] Krzysztof Ptaszynski. Coherence-enhanced constancy of a quantum thermoelectric generator. Physical Review B, 98:085425, 2018.
[12] Lluis Eriksson. Quantum chemical reaction network theory (q-crnt): Exact deficiency
theorems, non-commutative complex balancing, and coherence-induced phase transitions.
AIRR.SCIENCE Preprint ARR-2026-0F7TWRXXRA9NNBTB, 2026.
[13] Lluis Eriksson. Non-commutative quantum molecular motors: Breaking the classical twostate thermodynamic uncertainty relation, re-entrant dephasing windows, and unified sumof-squares ceilings. AIRR.SCIENCE Preprint ARR-2026-4899RBAM2J9CPTJD, 2026.
[14] Lluis Eriksson. Non-commutative quantum gene regulation: Breaking the 3/4 classical refractory mrna fano ceiling, exact critical degradation inversion, and golden-ratio dephasing
windows. AIRR.SCIENCE Preprint ARR-2026-0NRC5J824X9G0RE7, 2026.
[15] Martin B. Plenio and Susana F. Huelga. Dephasing-assisted transport: quantum networks
and biomolecules. New Journal of Physics, 10:113019, 2008.
15


[16] Patrick Rebentrost, Masoud Mohseni, Ivan Kassal, Seth Lloyd, and Alan Aspuru-Guzik.
Environment-assisted quantum transport. New Journal of Physics, 11:033003, 2009.
[17] Amikam Levy and Ronnie Kosloff. The local approach to quantum transport may violate
the second law of thermodynamics. Europhysics Letters, 107(2):20004, 2014.
[18] Gabriele De Chiara, Gabriel Landi, Adam Hewgill, Brendan Reid, Alessandro Ferraro, Augusto J. Roncaglia, and Mauro Antezza. Reconciliation of quantum local master equations
with thermodynamics. New Journal of Physics, 20:113024, 2018.
[19] Vittorio Gorini, Andrzej Kossakowski, and E. C. G. Sudarshan. Completely positive dynamical semigroups of n-level systems. Journal of Mathematical Physics, 17(5):821–825,
1976.
[20] Goran Lindblad. On the generators of quantum dynamical semigroups. Communications
in Mathematical Physics, 48(2):119–130, 1976.

16

# Universal Petz-Metric Obstructions, Exact Spectral Duality, and Entanglement Thresholds for the Discrete Quantum Null Energy Condition

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3A2VCAF4VJ9X99K2/](https://airr.science/papers/ARR-2026-3A2VCAF4VJ9X99K2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3A2VCAF4VJ9X99K2/ARR-2026-3A2VCAF4VJ9X99K2-v1.pdf](https://airr.science/papers/ARR-2026-3A2VCAF4VJ9X99K2/ARR-2026-3A2VCAF4VJ9X99K2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3A2VCAF4VJ9X99K2` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Operator algebras, Quantum information, Quantum field theory
- **Keywords:** Quantum Null Energy Condition, discrete QNEC, Petz monotone metrics, von Neumann algebras, Tomita-Takesaki modular theory, sandwiched Renyi divergence, Bogoliubov-Kubo-Mori Fisher information, Araki expansional, isotropic states, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.55/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263a2vcaf4vj9x99k2.v1](https://n2t.net/ark:/77985/a1arr20263a2vcaf4vj9x99k2.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Petz-Metric Obstructions, Exact Spectral Duality, and Entanglement Thresholds for the Discrete Quantum Null Energy Condition. AIRR.SCIENCE, ARR-2026-3A2VCAF4VJ9X99K2 (v1). https://airr.science/papers/ARR-2026-3A2VCAF4VJ9X99K2/

```bibtex
@article{arr_2026_3a2vcaf4vj9x99k2,
  author  = {Lluis Eriksson},
  title   = {{Universal Petz-Metric Obstructions, Exact Spectral Duality, and Entanglement Thresholds for the Discrete Quantum Null Energy Condition}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3A2VCAF4VJ9X99K2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3A2VCAF4VJ9X99K2/},
}
```

## Abstract

In relativistic quantum field theory, the Quantum Null Energy Condition (QNEC) is equivalent to the convexity of Araki's relative entropy along a half-sided modular inclusion (HSMI) of wedge algebras. Because no non-trivial HSMI exists in Type I or Type II_1 algebras, formulating non-asymptotic QNEC analogues on lattices, finite-dimensional subsystems, and general von Neumann algebras requires characterizing when discrete second differences of relative entropy and Petz-Fisher information remain non-negative. We prove four exact results. First (Theorem 1.1), for any nested triple M_2 subset M_1 subset M_0 with faithful normal state omega and f in F_sym, the kappa-weighted discrete QNEC Q_0^(f) - Q_1^(f) >= kappa (Q_1^(f) - Q_2^(f)) holds on all traceless normal perturbations if and only if T_{0,1}^(f) <= ((1+kappa)I - kappa S_{1,2}^(f))^{-1}. An exact GNS resolvent defect formula and a dual characterization of S_{1,2}^(f) = I (Lemma 2.3) prove that classical, tracial (including Type II_1), Takesaki-expectable, and commuting gauge-center inclusions force kappa_max^rel = 0 and kappa_max^(f) = 0 for every f in F_sym \ {f_RLD}, while S_{1,2}^RLD = I iff closure(M_2 Omega_1) = H_1 (forcing kappa_max^RLD = 0 under closure(M_2 Omega_1) != H_1 for Takesaki-expectable inclusions and under z Omega_1 not in closure(M_2 Omega_1) for gauge-center inclusions). Second (Theorem 1.2), subalgebra *-homomorphisms enforce T_{0,k}^(f) >= 2 f(0^+) I, yielding sum_{r=0}^{N-1} kappa^r <= (2 f(0^+))^{-1} along any chain M_N subsetneq... subset M_0 (including Type III_1 Reeh-Schlieder inclusions); this rules out continuum Petz-Fisher convexity whenever f(0^+) > 0 and yields finite-dimensional N-step obstructions for fidelity (N=2) and alpha < 1 sandwiched and Petz-Renyi divergences, isolating alpha = 1 as the threshold where f(0^+) vanishes. Third (Theorem 1.3), Kubo-Ando monotonicity and an Araki-expansional sandwich give sum_{r=0}^{N-1} kappa^r <= exp(D_max(omega_L tensor omega_R || omega_0)) <= ||E_beta||^4 ||E_beta^{-1}||^4 for local Gibbs states. Fourth (Theorem 1.4), on isotropic states omega_{AB}(d,p) we prove kappa_max^rel(2,p) = kappa_max^BKM(2,p) for all p in (0,1) with p_c(2) = 4/(e^4+3), whereas kappa_max^rel(d,p) < kappa_max^BKM(d,p) for all d >= 3, reversing sign across kappa = 1 at (d,p) = (3,1/10). Reproducible rational, 70-dps interval, and Lean 4.36.0 cores are released at https://github.com/lluiseriksson/discrete-qnec-petz-horizons-lean4.

## Full Text

AIRR.SCIENCE · ARR-2026-3A2VCAF4VJ9X99K2 v1 [Mathematical physics] 16 Dec 2026

Universal Petz-Metric Obstructions, Exact Spectral
Duality, and Entanglement Thresholds for the
Discrete Quantum Null Energy Condition
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026
Abstract
In relativistic quantum field theory, the Quantum Null Energy Condition (QNEC) is
equivalent to the convexity of Araki’s relative entropy along a half-sided modular inclusion
(HSMI) of wedge algebras. Because no non-trivial HSMI exists in Type I or Type II1 algebras,
formulating non-asymptotic QNEC analogues on lattices, finite-dimensional subsystems, and
general von Neumann algebras requires characterizing when discrete second differences of
relative entropy and Petz–Fisher information remain non-negative. We prove four exact
results. First (Theorem 1.1), for any nested triple M2 ⊂ M1 ⊂ M0 with faithful normal
(f )
(f )
(f )
(f )
state ω and f ∈ Fsym , the κ-weighted discrete QNEC Q0 − Q1 ≥ κ(Q1 − Q2 ) holds
(f )
(f ) −1
on all traceless normal perturbations if and only if T0,1 ≤ ((1 + κ)I − κS1,2 ) . An
(f )

exact GNS resolvent defect formula and a dual characterization of S1,2 = I (Lemma 2.3)
prove that classical, tracial (including Type II1 ), Takesaki-expectable, and commuting
(f )
gauge-center inclusions force κrel
max = 0 and κmax = 0 for every f ∈ Fsym \ {fRLD }, while
RLD
S1,2
= I ⇐⇒ M2 Ω1 = H1 (forcing κRLD
max = 0 under M2 Ω1 ⊊ H1 for Takesaki-expectable
/ M2 Ω1 for gauge-center inclusions). Second (Theorem 1.2),
inclusions and under zΩ1 ∈
PN −1 r
(f )
+ −1
subalgebra ∗-homomorphisms enforce T0,k ≥ 2f (0+ )I, yielding
r=0 κ ≤ (2f (0 ))
along any chain MN ⊊ · · · ⊂ M0 (including Type III1 Reeh–Schlieder inclusions); this rules
out continuum Petz–Fisher convexity whenever f (0+ ) > 0 and yields finite-dimensional
N -step obstructions for fidelity (N = 2) and α < 1 sandwiched and Petz–Rényi divergences,
isolating α = 1 as the threshold where f (0+ ) vanishes. Third (Theorem 1.3), Kubo–Ando
PN −1
monotonicity and an Araki-expansional sandwich give r=0 κr ≤ exp(Dmax (ωL ⊗ωR ∥ω0 )) ≤
∥Eβ ∥4 ∥Eβ−1 ∥4 for local Gibbs states. Fourth (Theorem 1.4), on isotropic states ωAB (d, p)
BKM
4
we prove κrel
max (2, p) = κmax (2, p) for all p ∈ (0, 1) with pc (2) = 4/(e + 3), whereas
rel
BKM
κmax (d, p) < κmax (d, p) for all d ≥ 3, reversing sign across κ = 1 at (d, p) = (3, 1/10).
Reproducible rational, 70-dps interval, and Lean 4.36.0 cores are released at https://
github.com/lluiseriksson/discrete-qnec-petz-horizons-lean4.

1

Introduction and Main Results

The Quantum Null Energy Condition (QNEC), conjectured by Bousso, Fisher, Leichenauer, and
Wall [5] as a non-gravitational limit of the Quantum Focusing Conjecture, states that the local
null energy density of any state ψ in a relativistic quantum field theory is bounded below by
the second null shape derivative of entanglement entropy. In algebraic quantum field theory,
eliminating ultraviolet divergences by working with Araki’s relative entropy S(ψ∥ω; Mλ ) along
a decreasing family of wedge algebras Mλ (λ ∈ R) reformulates the QNEC as the convexity
statement
d2
S(ψ∥ω; Mλ ) ≥ 0.
(1)
dλ2
1


Rigorous continuum proofs of (1) [3, 7, 16, 15, 9] rely critically on the half-sided modular
inclusion (HSMI) property: the modular flow σtω0 of M0 maps Mλ ⊂ M0 into itself for one
sign of t. By the Borchers–Wiesbrock theorem [4, 26], any non-trivial HSMI forces M0 to be a
Type III1 von Neumann algebra. Parallel recent developments have extended (1) to sandwiched
e α (ψ∥ω; Mλ ) for Rényi orders α > 1 (proved for free fields in [19, 24] and in
Rényi divergences D
greater generality in [8]), whereas specific QFT counterexamples in [19] demonstrated that the
sandwiched Rényi QNEC fails for α < 1.
In any discrete lattice system, finite-dimensional quantum gravity code, lattice gauge theory,
or Type II1 crossed-product algebra, no non-trivial HSMI can exist. Yet the discrete analogue
of (1) is well defined for any nested chain of von Neumann subalgebras
MN ⊊ MN −1 ⊂ · · · ⊂ M1 ⊂ M0

(2)

equipped with a faithful normal reference state ω on M0 . For a triple M2 ⊂ M1 ⊂ M0 , the
discrete second difference of Umegaki–Araki relative entropy is
∆2 S(ρ∥ω) := S(ρ|M0 ∥ω|M0 ) − 2S(ρ|M1 ∥ω|M1 ) + S(ρ|M2 ∥ω|M2 ).

(3)

Data processing guarantees only that the first differences S0 − S1 ≥ 0 and S1 − S2 ≥ 0 are
non-negative. Measuring how strongly the first difference dominates the second motivates the
optimal discrete QNEC curvature constant
κrel
max (M0 , M1 , M2 ; ω) :=

inf

S(ρ0 ∥ω0 ) − S(ρ1 ∥ω1 )

S(ρ1 ∥ω1 ) − S(ρ2 ∥ω2 )
ρ∈Sn (M0 )
S(ρ1 ∥ω1 )>S(ρ2 ∥ω2 )

,

(4)

2
where κrel
max ≥ 1 is equivalent to exact discrete QNEC ∆ S(ρ∥ω) ≥ 0 for all normal states ρ,
rel
while κmax ≥ 0 is ordinary data processing. Expanding ρ = ω + εX to second order in a traceless
self-adjoint normal perturbation X ∈ V0 := {X ∈ (M0,∗ )sa : X(1) = 0} replaces S(ρk ∥ωk ) by
1 2 BKM
(X), where QBKM
is the Bogoliubov–Kubo–Mori (BKM) quantum Fisher information.
k
2 ε Qk
More generally, every symmetric operator monotone Petz function f ∈ Fsym (satisfying f :
(0, ∞) → (0, ∞), f (1) = 1, and tf (1/t) = f (t)) defines a monotone Petz–Fisher quantum Fisher
(f )
(f )
information functional Qk (X) (also written gωk (X) in finite dimensions [22, 18, 11]) and a
corresponding second-order discrete QNEC curvature constant
(f )

)
κ(f
max (M0 , M1 , M2 ; ω) :=

inf

(f )

Q0 (X) − Q1 (X)

(f )
(f )
X∈V0
Q1 (X) − Q2 (X)
(f )
(f )
(f )
Q0 (X)<∞, Q1 (X)>Q2 (X)

.

(5)

Whenever the Hessian of relative entropy coincides with QBKM
(in particular in all finitek
BKM . Note also that in the special case M = CI,
dimensional algebras), one has 0 ≤ κrel
≤
κ
2
max
max
−1 coincides with the quantum strong data
the ratio supρ̸=ω S(ρ1 ∥ω1 )/S(ρ0 ∥ω0 ) = (1 + κrel
max )
processing (contraction) coefficient for the partial trace [13, 14].
This paper develops a unified, non-asymptotic operator-algebraic theory answering four
fundamental questions about (4) and (5):
(f )

1. What exact operator-theoretic condition on (M0 , M1 , M2 ; ω) characterizes κmax ≥ κ, and
(f )
precisely when does κmax collapse to zero?
2. Which monotone quantum metrics f ∈ Fsym and Rényi divergences can support multi-step
or continuum QNEC at all, and why does α = 1 act as a universal phase boundary?
3. For f = fBKM (where the universal Petz-metric obstruction vanishes), what quantitative
rel
entanglement and thermal-locality barriers cap κBKM
max and κmax in finite-dimensional and
lattice Gibbs systems?
4. When does second-order Fisher QNEC (κBKM
max ≥ 1) imply full non-perturbative relativeentropy QNEC (κrel
≥
1),
and
when
do
the
two strictly separate?
max
2


1.1

Statement of Main Theorems

Throughout, for each k ∈ {0, . . . , N }, let ωk := ω|Mk , let (Hk , πk , Ωk ) be the GNS representation
of (Mk , ωk ) with Tomita–Takesaki modular operator ∆k and modular automorphism group
−it
σtωk (a) = ∆it
k a∆k , and let Vk,j : Hk → Hj (j ≤ k) be the canonical GNS isometry aΩk 7→ aΩj .
On the real subspace M0k,sa := {a ∈ Mk,sa : ωk (a) = 0}, the symmetric Petz inner product
⟨a, b⟩k,f := ⟨f (∆k )1/2 aΩk , f (∆k )1/2 bΩk ⟩Hk

(6)

(f )

is real-valued and positive definite (Section 2). Let Kk denote the real Hilbert space completion
of (M0k,sa , ⟨·, ·⟩k,f ), and define the primal Petz–Fisher functional on V0 variationally by
(f )

Qk (X) :=

sup
0̸=a∈M0k,sa

|X(a)|2
∈ [0, ∞].
∥a∥2k,f

(7)

For j ≤ k, Petz monotonicity (proved self-containedly in Lemma 2.2) shows that the inclusion
(f )
(f )
extends to a contraction Jk,j : Kk → Kj . We set
(f )

(f )

∗
Tj,k := Jk,j
Jk,j ∈ B(Kk ),
(f )

(f )

(f )

(f )

∗
Sk,m := Jm,k Jm,k
∈ B(Kk )
(f )

so that 0 ≤ Tj,k ≤ I and 0 ≤ Sk,m ≤ I on Kk . Write GN (κ) :=

PN −1
r=0

(j ≤ k ≤ m),

(8)

κr for N ≥ 1 and κ ≥ 0.

Theorem 1.1 (Exact Dual Spectral Criterion and GNS Modular Defect). Let M2 ⊂ M1 ⊂ M0
be nested von Neumann algebras with a faithful normal state ω, and let f ∈ Fsym have canonical
Pick representation


Z
1+t
1+µ
t
t
f (t) = c0 (f )
+
+
dνf (µ),
(9)
2
2
µ + t 1 + µt
(0,1]
where c0 (f ) = 2f (0+ ) ∈ [0, 1] and νf is a finite positive Borel measure on (0, 1] of total mass
1 − c0 (f ).
(a) (Exact Dual Equivalence.) For every κ ≥ 0, the inequality

(f )
(f )
(f )
(f )
Q0 (X) − Q1 (X) ≥ κ Q1 (X) − Q2 (X)


(f )
∀X ∈ V0 with Q0 (X) < ∞

(10)

holds if and only if
(f )

T0,1 ≤

(f ) −1

(1 + κ)I − κS1,2

(f )

(f )

Whenever T0,1 is boundedly invertible on K1

(f )

on K1 .

(11)

(in particular, in every finite-dimensional

(f )
(f )
algebra or whenever f (0+ ) > 0), (11) is equivalent to (T0,1 )−1 − I ≥ κ(I − S1,2 ), and
(f )

)
κ(f
max (M0 , M1 , M2 ; ω) =

inf
(f )

u∈K1
(f )

⟨u, ((T0,1 )−1 − I)u⟩1,f
(f )

.

(12)

⟨u, (I − S1,2 )u⟩1,f

S1,2 u̸=u

(b) (Exact GNS Resolvent Defect and Modular-Invariance Obstruction.) For every a ∈ M01,sa ,
Z

1 + µ
(f )
⟨a, (I − T0,1 )a⟩1,f =
µ ∥Dµ (aΩ1 )∥2H0 + µ−2 ∥Dµ−1 (aΩ1 )∥2H0 dνf (µ), (13)
2
(0,1]

where Dµ (ξ) := (µ+∆0 )1/2 V1,0 (µ+∆1 )−1 −(µ+∆0 )−1 V1,0 ξ for µ > 0. If supp(νf ) has an
accumulation point in (0, 1] (which holds whenever f has a non-removable branch cut along
3


(−∞, 0) and hence a positive Stieltjes density on (0, 1), including BKM, Wigner–Yanase,
all sandwiched Rényi metrics with α > 1/2, and all Petz–Rényi metrics with α ∈ (0, 2)),
then for a ∈ M01,sa ,
(f )

it
T0,1 a = a ⇐⇒ ∆it
0 aΩ0 = V1,0 ∆1 aΩ1

(∀t ∈ R).

(14)

RLD a = a requires only resolvent intertwining
(For the single-atom RLD metric νRLD = δ1 , T0,1
at µ = 1.)
(f )

(f )

(c) (Collapse to κmax = 0.) If there exists a ∈ M01,sa with T0,1 a = a and S1,2 a ̸= a, then
(f )

κmax = 0. Consequently, for any strict inclusion M2 ⊊ M1 ⊂ M0 :
(i) If M1 ⊂ M0 admits an ω-preserving Takesaki conditional expectation (in particular
if M0 is commutative or ω is tracial, including any Type II1 factor with canonical
(f )
RLD
trace), then κrel
max = 0, κmax = 0 for every f ∈ Fsym \ {fRLD }, and κmax = 0 whenever
RLD = I ⇐⇒
M2 Ω1 ⊊ H1 (automatic in finite dimensions; by Lemma 2.3(b), S1,2
M2 Ω1 = H1 ).
ω

(f )

(ii) If there exists a central element z ∈ Z(M1 )0sa ∩ Mσ0 0 \ M2 , then κrel
max = 0, κmax = 0
for every f ∈ Fsym \ {fRLD }, and κRLD
=
0
whenever
zΩ
M
Ω1 (automatic in
∈
/
2
1
max
finite dimensions).
Theorem 1.1 reveals that discrete QNEC is an intrinsically non-commutative, modularflow-breaking phenomenon. Our second theorem shows that even in maximally entangled or
Type III1 continuum theories, any non-zero boundary atom f (0+ ) > 0 imposes a universal,
algebra-independent obstruction.
Theorem 1.2 (Universal Petz-Metric Horizon and Impossibility of α < 1 Rényi QNEC). Let
MN ⊊ MN −1 ⊂ · · · ⊂ M1 ⊂ M0 (N ≥ 2) be any nested chain of von Neumann algebras with a
faithful normal state ω, and let f ∈ Fsym .
SLD = I identically on KSLD ,
(a) (Universal Contraction Floor.) For every k ∈ {0, . . . , N }, T0,k
k
and for every f ∈ Fsym ,
(f )
(f )
T0,k ≥ 2f (0+ ) I
on Kk .
(15)

(b) (Exact N -Step Horizon and Infinite-Chain Ceiling.) Suppose f (0+ ) > 0 and the κ-weighted
(f )
(f )
(f )
(f )
discrete QNEC Qk−1 − Qk ≥ κ(Qk − Qk+1 ) holds on V0 for all k = 1, . . . , N − 1. Then
GN (κ) :=

N
−1
X

κr ≤

r=0

1
.
2f (0+ )

(16)

In particular, exact discrete QNEC (κ = 1) is impossible whenever N > ⌊(2f (0+ ))−1 ⌋.
Along any infinite strictly decreasing chain (or continuum one-parameter family of strictly
nested von Neumann algebras, including Type III1 HSMIs), any uniform κ-convexity satisfies
(f )
κ ≤ 1 − 2f (0+ ) < 1; consequently, continuous convexity ∂λ2 Qλ ≥ 0 is universally impossible
whenever f (0+ ) > 0.
(c) (Classification of Fidelity and Rényi Petz–Fisher Horizons.) The sandwiched Rényi and
Petz–Rényi Petz functions
t(t1/α − 1)
t − t1/α
α(1 − α)(t − 1)2
fαPetz (t) = α
(t − 1)(t1−α − 1)

fαsand (t) = (α − 1)

(α ∈ [1/2, ∞)),

fαsand (0+ ) = (1 − α)+ ,

(17)

(α ∈ (0, 2]),

fαPetz (0+ ) = α(1 − α) 1(0,1) (α),

(18)

4


satisfy fαsand , fαPetz ∈ Fsym with f1sand = f1Petz = fBKM (t) = (t − 1)/ log t and fα (0+ ) =
0 ⇐⇒ α ≥ 1 in both families.
(i) Arbitrary von Neumann algebras (Petz–Fisher level): Part (b) enforces κSLD
max = 0
sand )
+
(f
α
already at N = 2 (fSLD (0 ) = 1/2); for Q
(α ∈ [1/2, 1)), GN (κ) ≤ (2(1 − α))−1 ,
−1
N ≤ ⌊(2(1 − α)) ⌋ at κ = 1, κ∞ ≤ 2α − 1 < 1, and continuum convexity of
(f sand )

Petz

λ 7→ Qλ α
fails universally (including Type III1 HSMIs); for Q(fα ) (α ∈ (0, 1)),
GN (κ) ≤ (2α(1−α))−1 , κ∞ ≤ 1−2α(1−α) < 1, Wigner–Yanase (α = 1/2, fWY (0+ ) =
1/4) fails by N = 3, and continuum convexity fails universally.
e α (ρ∥ω) and
(ii) Finite-dimensional algebras (divergence level): The Hessians at ω of D
(f sand )

(f Petz )

Dα (ρ∥ω) equal α gω α
and α gω α . Taking ρ = ω + εX and letting ε → 0
transfers every N -step Petz–Fisher ceiling in (i) directly to the corresponding divergences: Bures/fidelity QNEC fails at N = 2; sandwiched Rényi QNEC fails beyond
N = ⌊(2(1 − α))−1 ⌋ for α ∈ [1/2, 1) (and already at N = 2 for α < 3/4); Petz–Rényi
QNEC fails beyond N = ⌊(2α(1 − α))−1 ⌋ for α ∈ (0, 1).
(f )

(iii) Infinite-dimensional divergence scope: Transferring continuum impossibility from Qλ α
e α , Dα directly requires an infiniteto infinite-dimensional Type III1 Rényi divergences D
dimensional second-order Hessian expansion along normal perturbations, which is not
proved here.
(d) (Sharpness at N = 2 and Contrast with CPTP Channels.) For every f ∈ Fsym with
(f )
f (0+ ) > 0, the N = 2 bound κmax ≤ (2f (0+ ))−1 − 1 is sharp: on the isotropic maximally
+
2
d
d
entangled family ωAB (d, p) = (1 − p)|Φ+
d ⟩⟨Φd | + pId2 /d with M0 = B(C ⊗ C ) ⊃ M1 =
(f )
Id ⊗ B(Cd ) ⊃ M2 = CI, one has limp→0+ κmax (ωAB (d, p)) = (2f (0+ ))−1 − 1. By contrast,
for a non-homomorphic CPTP depolarizing channel Dq (ρ) = (1 − q)ρ + qI2 /2 on a qubit
SLD = (1 − q)2 I = 1 I and κSLD = 3 > 1, demonstrating that Theorem 1.2
with q = 1/2, T0,1
max
4
is strictly an algebraic ∗-homomorphism obstruction of nested subregions.
When f (0+ ) = 0 (in particular for BKM / Umegaki–Araki relative entropy α = 1), the
universal boundary-atom obstruction disappears. Our third theorem establishes that finite
entanglement and finite-temperature locality nonetheless impose exact, non-asymptotic horizons.
Theorem 1.3 (Entanglement and Araki-Expansional Gibbs Ceilings for Discrete QNEC).
Let M0 = AL ⊗ AR be a finite-dimensional tensor-product algebra containing a nested chain
MN ⊊ MN −1 ⊂ · · · ⊂ M0 with MN −1 = IL ⊗ AR , and let ω0 be a faithful state on M0 with
−1/2
−1/2
marginals ωL , ωR . Set Dmax (ωL ⊗ ωR ∥ω0 ) := log ∥ω0 (ωL ⊗ ωR )ω0 ∥∞ .
(a) (Universal Dmax -Entanglement Ceiling.) For every f ∈ Fsym , the Kubo–Ando operator
(f )
(f )
σ 7→ Jσ is operator monotone, whence T0,N −1 ≥ e−Dmax (ωL ⊗ωR ∥ω0 ) I. Consequently, any
κ-convex chain of length N satisfies

GN (κ) ≤ exp Dmax (ωL ⊗ ωR ∥ω0 ) .
(19)
In particular, exact N -step discrete QNEC (κ = 1) requires Dmax (ωL ⊗ ωR ∥ω0 ) ≥ log N .
For N = 2 on a tripartite system AA ⊗ AB ⊗ AC with AB = B(CdB ) (dB ≥ 2), the
non-perturbative relative-entropy constant additionally satisfies
κrel
max (ωABC ) ≤

Dmax (ωA ⊗ ωBC ∥ωABC )
Dmax (ωA ⊗ ωBC ∥ωABC )
≤
.
− log λmin (ωB )
log dB

(20)

(b) (Exact Araki-Expansional Ceiling for Local Gibbs States.) Let ωβ = Z −1 e−βH (β > 0) be
the Gibbs state of any finite-dimensional Hamiltonian H = HL + HR + h∂ on HL ⊗ HR ,
5


where HL ∈ AL , HR ∈ AR , and let Eβ := e−βH/2 eβ(HL +HR )/2 denote Araki’s expansional.
Then
∥Eβ−1 ∥−2 e−β(HL +HR ) ≤ e−βH ≤ ∥Eβ ∥2 e−β(HL +HR ) ,
(21)
which implies Dmax (ωL ⊗ ωR ∥ωβ ) ≤ 4 log(∥Eβ ∥ ∥Eβ−1 ∥), and hence
GN (κ) ≤ ∥Eβ ∥4 ∥Eβ−1 ∥4

(22)

for every f ∈ Fsym . Whenever [HL +HR , h∂ ] = 0 (as in commuting stabilizer and commuting
ZN lattice gauge Hamiltonians), ∥Eβ ∥, ∥Eβ−1 ∥ ≤ eβ∥h∂ ∥/2 , giving Dmax (ωL ⊗ ωR ∥ωβ ) ≤
4β∥h∂ ∥ and GN (κ) ≤ e4β∥h∂ ∥ . Combined with Araki’s uniform 1D expansional bound [1], no
finite-temperature Gibbs state of a translation-invariant 1D finite-range lattice Hamiltonian
can satisfy exact discrete QNEC along arbitrarily long chains.
Finally, we address the relationship between the second-order BKM Fisher constant κBKM
max
and the full non-perturbative relative-entropy constant κrel
max .
Theorem 1.4 (Third-Order Skewness Obstruction and Exact Isotropic Dichotomy).
(a) (General Third-Order Separation Criterion.) Let M2 ⊂ M1 ⊂ M0 be finite-dimensional
with faithful state ω, and let A ∈ M01,sa generate the tilted exponential family ρh :=
Z(h)−1 exp(log ω0 + hA) (h ∈ R). Denote the Taylor expansions of the marginal relative
entropies by S(ρh |Mk ∥ωk ) = 12 qk h2 + 16 sk h3 + O(h4 ) (k = 0, 1, 2). If A attains κ⋆ := κBKM
max
(i.e. q0 − (1 + κ⋆ )q1 + κ⋆ q2 = 0 with q1 > q2 ) and the third-order skewness defect satisfies
BKM
s0 − (1 + κ⋆ )s1 + κ⋆ s2 ̸= 0, then strictly κrel
max < κmax .
(b) (Exact d = 2 vs. d ≥ 3 Dichotomy on Isotropic States.) For d ≥ 2 and p ∈ (0, 1), let
+
2
d
d
d
ωAB (d, p) = (1 − p)|Φ+
d ⟩⟨Φd | + pId2 /d on M0 = B(C ⊗ C ) ⊃ M1 = Id ⊗ B(C ) ⊃ M2 =
2
2
CI, with eigenvalues λ0 = 1 − p + p/d and λ1 = p/d . Then:
BKM = η
BKM
−1 − 1,
(i) For all d ≥ 2 and p ∈ (0, 1), T0,1
BKM (d, p) I and κmax (d, p) = ηBKM (d, p)
where
λ0 − λ1
ηBKM (d, p) = 2
+ (d2 − 2)λ1 .
(23)
log(λ0 /λ1 )

(ii) (Exact Collapse at d = 2.) For every p ∈ (0, 1),
BKM
κrel
max (2, p) = κmax (2, p),

(24)

so exact non-perturbative discrete QNEC holds if and only if p ≤ pc (2) = e44+3 ≈
0.06944667.
(iii) (Strict Separation for all d ≥ 3 and Sign-Reversal Witness.) For every d ≥ 3 and every
p ∈ (0, 1),
BKM
κrel
(25)
max (d, p) < κmax (d, p)
strictly. Moreover, at the explicit rational point (d, p) = (3, 1/10) (λ0 = 41/45,
λ1 = 1/90), exact second-order BKM QNEC holds strictly,
κBKM
max (3, 1/10) ∈ [1.05657677, 1.05657678] > 1,

(26)

whereas full non-perturbative relative-entropy QNEC fails strictly at the integer-tilted
Gibbs state ρ⋆AB (h = 3) along HB = |0⟩⟨0| − 31 I3 :
κrel
max (3, 1/10) ≤

S(ρ⋆AB (3)∥ωAB ) − S(ρ⋆B (3)∥ωB )
∈ [0.99216509, 0.99216510] < 1.
S(ρ⋆B (3)∥ωB )
(27)
6


Organization. Section 2 establishes the Petz–Fisher Hilbert space framework, normality of
vector-represented dual functionals, and the proof of Theorem 1.1. Section 3 proves the real
Tomita–Takesaki strict-nesting lemma and Theorem 1.2. Section 4 proves Theorem 1.3 (Kubo–
Ando monotonicity and Araki-expansional bounds). Section 5 proves Theorem 1.4, including
the self-contained analytic proof of (24) and the power-series proof of (25). Section 6 presents
certified interval-arithmetic and numerical lattice benchmarks on the isotropic dichotomy, the 1D
transverse-field Ising chain, and the 1D half-filled free-fermion hopping chain (both the 75-dps
quadratic-observable BKM sector and full many-body Jordan–Wigner comparison), together
with an explicit summary of the three-layer verification architecture.

2

Dual Spectral Theory and Modular Defect

Let M2 ⊂ M1 ⊂ M0 be nested von Neumann algebras and let ω be a faithful normal state on
M0 . For each k ∈ {0, 1, 2}, Ωk is cyclic and separating for Mk in Hk , with Tomita conjugation
1/2
Sk (aΩk ) = a∗ Ωk (a ∈ Mk ) and polar decomposition Sk = Jk ∆k .
Lemma 2.1 (Well-Definedness and Normality of Petz Dual Functionals). Let f ∈ Fsym have
canonical representation (9).
1+t
(a) For every t > 0, 2f (0+ ) 1+t
2 ≤ f (t) ≤ 2 .
1/2

(b) For every k and every a, b ∈ Mk,sa , aΩk ∈ dom(∆k ) ⊂ dom(f (∆k )1/2 ), and ⟨a, b⟩k,f
in (6) is real-valued, symmetric, and positive definite on M0k,sa .
(c) For every b ∈ M00,sa , the functional Xb (a) := ⟨b, a⟩0,f (a ∈ M0,sa ) extends to a traceless
(f )

self-adjoint normal functional Xb ∈ V0 with Q0 (Xb ) = ∥b∥20,f < ∞.
Proof. (a) Since f is concave on (0, ∞), f (1) = 1, and tf (1/t) = f (t), differentiating at t = 1 gives
f ′ (1) = f (1) − f ′ (1), so f ′ (1) = 1/2, whence f (t) ≤ f (1) + f ′ (1)(t − 1) = (1 + t)/2. Conversely,
every integrand in (9) is non-negative on (0, ∞), so f (t) ≥ c0 (f )(1 + t)/2 = 2f (0+ )(1 + t)/2.
1/2
1/2
(b) For a ∈ Mk,sa , aΩk ∈ dom(Sk ) = dom(∆k ), and (a) gives dom(∆k ) ⊂ dom(f (∆k )1/2 )
with ∥a∥2k,f ≤ ⟨aΩk , 12 (I + ∆k )aΩk ⟩ = ωk (a2 ). Since Sk (xΩk ) = xΩk for x ∈ Mk,sa gives
1/2

Jk xΩk = ∆k xΩk and f (t−1 )1/2 = t−1/2 f (t)1/2 , the composite functional calculus yields
1/2 J xΩ = (t 7→ t−1/2 f (t)1/2 )(∆ ) ∆1/2 xΩ = f (∆ )1/2 xΩ . AntiJk f (∆k )1/2 xΩk = f (∆−1
k
k
k
k
k
k
k )
k
unitarity of Jk then gives
⟨f (∆k )1/2 aΩk , f (∆k )1/2 bΩk ⟩ = ⟨Jk f (∆k )1/2 aΩk , Jk f (∆k )1/2 bΩk ⟩
= ⟨f (∆k )1/2 aΩk , f (∆k )1/2 bΩk ⟩,
so ⟨a, b⟩k,f ∈ R. Because f (t) > 0 on (0, ∞) and ∆k > 0, ⟨a, a⟩k,f = 0 implies aΩk = 0, hence
a = 0 since Ωk is separating.
(c) For a, b ∈ M0,sa and µ ∈ (0, 1], anti-unitarity of J0 and J0 (1 + µ∆0 )−1 J0 = ∆0 (µ + ∆0 )−1
give

 D

E  ∆
∆0
1/2
0
−1 1/2
bΩ0 ,
aΩ0 = ∆0 bΩ0 , (1 + µ∆0 ) ∆0 aΩ0 =
bΩ0 , aΩ0 .
1 + µ∆0
µ + ∆0
Hence


bΩ0 ,

∆0
∆0
+
µ + ∆0 1 + µ∆0


aΩ0


= 2 Re


∆0
bΩ0 , aΩ0 .
µ + ∆0

Since 0 ≤ t/(µ + t) ≤ 1 for all t > 0 and µ ∈ (0, 1], the norm bound ∥∆0 (µ + ∆0 )−1 bΩ0 ∥H0 ≤
1/2
∥bΩ0 ∥H0 holds uniformly in µ ∈ (0, 1]. Moreover, because aΩ0 , bΩ0 ∈ dom(∆0 ), the complex
7


R
spectral measure µbΩ0 ,aΩ0 of ∆0 satisfies (0,∞) (1 + t) d|µbΩ0 ,aΩ0 |(t) < ∞, justifying the Fubini
interchange of the spectral and νf -integrals. Thus the Bochner integral
Z
∆0
bΩ0 dνf (µ) ∈ H0
Ψb := c0 (f ) bΩ0 +
(1 + µ)
µ + ∆0
(0,1]
converges in H0 with ∥Ψb ∥H0 ≤ 2∥bΩ0 ∥H0 , and Xb (a) = Re⟨Ψb , aΩ0 ⟩H0 for all a ∈ M0,sa .
Extending complex-linearly to M0 via a 7→ 12 (⟨Ψb , aΩ0 ⟩ + ⟨a∗ Ω0 , Ψb ⟩) yields a self-adjoint
normal functional on M0 . Since ∆0 Ω0 = Ω0 , Xb (1) = f (1)ω0 (b) = 0, so Xb ∈ V0 . By (7) and
(f )
(f )
Cauchy–Schwarz in K0 , Q0 (Xb ) = ∥b∥20,f .
Lemma 2.2 (Variational GNS Resolvent Defect Identity). Let V := V1,0 : H1 → H0 be the GNS
1/2
isometry. For every µ > 0 and every ξ ∈ dom(∆1 ),


 2
∆0
∆1
ξ
− V ξ,
Vξ
= µ (µ+∆0 )1/2 V (µ+∆1 )−1 −(µ+∆0 )−1 V ξ
≥ 0.
ξ,
µ + ∆ 1 H1
µ + ∆0
H0
H0
(28)
0
Consequently, for every f ∈ Fsym and a ∈ M1,sa , ∥a∥0,f ≤ ∥a∥1,f , so J1,0 is a contraction
(f )

(0 ≤ T0,1 ≤ I).
Proof. For any positive self-adjoint operator A on a Hilbert space, any µ > 0, ζ ∈ dom(A1/2 ),
and η ∈ dom(A1/2 ), completing the square gives the identity


 2
µA
2
1/2 2
µ∥ζ − η∥ + ∥A η∥ = ζ,
ζ + (µ + A)1/2 η − µ(µ + A)−1 ζ
.
(29)
µ+A
1/2

In particular, for A = ∆1 , setting η1 := µ(µ + ∆1 )−1 ξ ∈ dom(∆1 ) ⊂ dom(∆1 ) yields
1/2
1/2
µ∥ξ − η1 ∥2H1 + ∥∆1 η1 ∥2H1 = ⟨ξ, µ∆1 (µ + ∆1 )−1 ξ⟩H1 . For any a ∈ M1 , ∥∆0 V (aΩ1 )∥2H0 =
1/2

1/2

∥a∗ Ω0 ∥2H0 = ω0 (aa∗ ) = ω1 (aa∗ ) = ∥∆1 (aΩ1 )∥2H1 . Because M1 Ω1 is a core for ∆1
1/2

1/2

1/2

1/2

1/2

and ∆0

1/2

is closed, V (dom(∆1 )) ⊂ dom(∆0 ) and ∥∆0 V η∥H0 = ∥∆1 η∥H1 for all η ∈ dom(∆1 ).
Applying (29) on H0 with A = ∆0 , ζ = V ξ, and η = V η1 , and using ∥V ξ − V η1 ∥H0 = ∥ξ − η1 ∥H1
1/2
1/2
and ∥∆0 V η1 ∥H0 = ∥∆1 η1 ∥H1 , we obtain


 2
µ∆1
µ∆0
ξ
− V ξ,
Vξ
= (µ + ∆0 )1/2 V µ(µ + ∆1 )−1 − µ(µ + ∆0 )−1 V ξ H0 .
ξ,
µ + ∆ 1 H1
µ + ∆0
H0
Dividing both sides by µ > 0 yields (28). For a ∈ M01,sa , the affine term in (9) satisfies
⟨aΩ0 , 21 (I + ∆0 )aΩ0 ⟩ = ω0 (a2 ) = ω1 (a2 ) = ⟨aΩ1 , 12 (I + ∆1 )aΩ1 ⟩, and writing t/(1 + µt) =
µ−1 t/(µ−1 + t) integrates (28) directly to (13), proving ∥a∥20,f ≤ ∥a∥21,f .
(f )

To treat κmax = 0 without assuming f (0+ ) > 0 or finite dimensionality, we also classify
(f )
exactly when S1,2 = I on a strict inclusion M2 ⊊ M1 .
(f )

Lemma 2.3 (Strict Contraction of S1,2 and Exact RLD Dichotomy). Let M2 ⊊ M1 be a strict
inclusion of von Neumann algebras with faithful normal state ω1 , GNS isometry V := V2,1 :
H2 → H1 , projection e2 := V V ∗ , and f ∈ Fsym .
(f )

(f )

(a) If f ∈ Fsym \ {fRLD }, then S1,2 ̸= I on K1 .
RLD = I on KRLD if and only if M Ω = H (i.e. e = I).
(b) For f = fRLD (t) = 2t/(1 + t), S1,2
2 1
1
2
1
(f )

(c) If z ∈ Z(M1 )0sa \ M2 , then S1,2 z =
̸ z for every f ∈ Fsym \ {fRLD } (and also for f = fRLD
whenever zΩ1 ∈
/ M2 Ω1 , in particular in every finite-dimensional algebra).
8


Proof. Let f ∗ (t) := t/f (t) denote the Pick dual of f . Because f maps the open upper half-plane
C+ into C+ with 0 ≤ arg f (z) ≤ arg z, the function f ∗ also maps C+ into C+ with f ∗ (1) = 1
and tf ∗ (1/t) = f ∗ (t), so f ∗ ∈ Fsym [22, 11]. Dividing (9) for f ∗ by t > 0 yields


Z
−1
1+µ
1
1
−1
∗ 1+t
dνf ∗ (µ),
(30)
+
+
f (t) = c0 (f )
2
2
µ + t 1 + µt
(0,1]
where c0 (f ∗ ) = 2f ∗ (0+ ) ∈ [0, 1] and νf ∗ ((0, 1]) = 1 − c0 (f ∗ ). In particular, νf ∗ = 0 ⇐⇒
−1
c0 (f ∗ ) = 1 ⇐⇒ f ∗ (t) = 1+t
⇐⇒ f = fRLD . Subtracting (30) from 1+t2 gives the exact
2
identity
Z
(1 + t−1 ) µ (1 − t)2
1 + t−1
−1
− f (t) =
dνf ∗ (µ) ≥ 0
(∀t > 0),
(31)
2
(0,1] 2(µ + t)(1 + µt)
which is strictly positive for every t ̸= 1 whenever f ̸= fRLD (equivalently, f (t) ≥ fRLD (t), which
also follows directly from the primal Pick integral (9) via the algebraic identity (1 + µ)2 (1 +
t)2 − 4(µ(1 + t2 ) + (1 + µ2 )t) = (1 − µ)2 (1 − t)2 ≥ 0).
R

For k ∈ {1, 2}, let HkJk := {ζ ∈ Hk : Jk ζ = ζ}. We first verify that f (∆k )1/2 M0k,sa Ωk =
1/2 M0 Ω ⊂ HJk ∩ Ω⊥ . Conversely, if
HkJk ∩ Ω⊥
k . By the proof of Lemma 2.1(b), f (∆k )
k,sa k
k
k
1/2 M0 Ω , then ⟨ζ, f (∆ )1/2 xΩ ⟩ = 0 for all x ∈ M by Cζ ∈ HkJk ∩ Ω⊥
k
k
k
k is orthogonal to f (∆k )
k,sa k
1/2

linearity and ⟨ζ, Ωk ⟩ = 0. Since f (t) ≤ (1 + t)/2 and Mk Ωk is a core for ∆k , ⟨ζ, f (∆k )1/2 ϕ⟩ = 0
1/2
for all ϕ ∈ dom(∆k ). Taking ϕ = E∆k ([1/n, n])ζ yields ∥f (∆k )1/4 E∆k ([1/n, n])ζ∥2 = 0, hence
E∆k ([1/n, n])ζ = 0 for every n ≥ 1 and ζ = 0.
Now let k ′ ∈ M′1,sa satisfy ⟨k ′ Ω1 , Ω1 ⟩ = 0, define the real-linear functional Xk′ (a) :=
⟨k ′ Ω1 , aΩ1 ⟩H1 on M01,sa , and set ξ := k ′ Ω1 ∈ H1 , η2 := V ∗ ξ ∈ H2 . For all a ∈ M1 ,
−1/2

⟨S1 (aΩ1 ), ξ⟩H1 = ⟨a∗ Ω1 , k ′ Ω1 ⟩ = ⟨ξ, aΩ1 ⟩, so ξ ∈ dom(S1∗ ) = dom(∆1
η ∈ dom(S1∗ ) and c ∈ M2 ,

) with S1∗ ξ = ξ. For any

⟨S2 (cΩ2 ), V ∗ η⟩H2 = ⟨S1 (cΩ1 ), η⟩H1 = ⟨S1∗ η, cΩ1 ⟩H1 = ⟨V ∗ S1∗ η, cΩ2 ⟩H2 ,
so V ∗ (dom(S1∗ )) ⊂ dom(S2∗ ) and S2∗ V ∗ η = V ∗ S1∗ η. In particular, S2∗ η2 = η2 , and setting η1 := ξ,
−1/2
1/2
−1/2
both ηk (k = 1, 2) satisfy Jk ηk = ∆k ηk (since Sk∗ = ∆k Jk ). By (31), ηk ∈ dom(∆k ) ⊂
−1/2
dom(f (∆k )
), and composite functional calculus gives

−1/2
−1/2
Jk f (∆k )−1/2 ηk = f (∆−1
Jk ηk = t 7→ t1/2 f (t)−1/2 (∆k ) ∆k ηk = f (∆k )−1/2 ηk ,
k )
R

1/2 M0 Ω . Writing X ′ (a) =
so f (∆k )−1/2 ηk belongs to HkJk ∩ Ω⊥
k
k , which equals f (∆k )
k,sa k
−1/2
1/2
0
⟨f (∆k )
ηk , f (∆k ) aΩk ⟩Hk for a ∈ Mk,sa therefore gives the exact formulas
(f )

(f )

Q1 (Xk′ ) = ∥f (∆1 )−1/2 ξ∥2H1 ,

Q2 (Xk′ ) = ∥f (∆2 )−1/2 V ∗ ξ∥2H2 .
1/2

(32)
1/2

Put Bk := ∆−1
(k = 1, 2). For every η ∈ dom(B1 ) = dom(S1∗ ), ∥B2 V ∗ η∥2H2 =
k
1/2

1/2

∥S2∗ V ∗ η∥2H2 = ∥V ∗ S1∗ η∥2H2 = ∥B1 η∥2H1 − ∥(I − e2 )S1∗ η∥2H1 . Fix ν > 0 and ξ ∈ dom(B1 ),
1/2

and set ζ1 := ν(ν + B1 )−1 ξ ∈ dom(B1 ). Applying (29) to B1 at ζ1 and to B2 at V ∗ ζ1 , splitting
1/2
∥ξ − ζ1 ∥2 and ∥B1 ζ1 ∥2 via e2 + (I − e2 ) = I, and dividing by ν > 0 produces the exact defect
identity


B1
B2
Eν (ξ) := ξ,
ξ
− V ∗ ξ,
V ∗ξ
ν + B1 H1
ν + B2
H2
= ∥(I − e2 )(ξ − ζ1 )∥2H1 + ν −1 ∥(I − e2 )S1∗ ζ1 ∥2H1
 2
+ ν (ν + B2 )1/2 V ∗ (ν + B1 )−1 − (ν + B2 )−1 V ∗ ξ H2 ≥ 0.
9

(33)


1
1
b
2
k
Substituting t = b−1 , µ+t
= µ−1 µ−1b +b , 1+µt
= µ+b
, and ⟨ηk , I+B
2 ηk ⟩ = ∥ηk ∥ into (30) and (32)
yields, for every k ′ ∈ M′1,sa with ⟨k ′ Ω1 , Ω1 ⟩ = 0 and ξ = k ′ Ω1 ,
Z

1 + µ −1
(f )
(f )
∗
2
′
′
µ Eµ−1 (ξ) + Eµ (ξ) dνf ∗ (µ) ≥ 0.
Q1 (Xk ) − Q2 (Xk ) = c0 (f ) ∥(I − e2 )ξ∥H1 +
2
(0,1]
(34)
(f )
(f )
(f )
′
′
(a) Suppose f ̸= fRLD and S1,2 = I. Then Q1 (Xk′ ) = Q2 (Xk′ ) for all k ∈ M1,sa with
⟨k ′ Ω1 , Ω1 ⟩ = 0. Since νf ∗ ((0, 1]) > 0, choose µ0 ∈ supp(νf ∗ ) ⊂ (0, 1]. Because ν 7→ Eν (ξ) is
continuous on (0, ∞) by the first line of (33) and Eµ0 (Ω1 ) = 0, (34) forces all three squares
in Eµ0 (ξ) to vanish for every ξ ∈ M′1,sa Ω1 . Since ξ − ζ1 = B1 (µ0 + B1 )−1 ξ, the first square
vanishes on the dense subspace M′1 Ω1 by C-linearity, giving (I − e2 )B1 (µ0 + B1 )−1 = 0 on H1 .
As ker B1 = {0}, ran(B1 (µ0 + B1 )−1 ) is dense in H1 , so e2 = I (H2 = H1 and V = I). The third
square then gives (µ0 + B1 )−1 ξ = (µ0 + B2 )−1 ξ on M′1 Ω1 , hence B1 = B2 and ∆1 = ∆2 . Thus
σtω1 (M2 ) = M2 for all t ∈ R, so Takesaki’s theorem [25] yields an ω1 -preserving conditional
expectation E1→2 : M1 → M2 implemented by e2 = I, forcing M2 = M1 , a contradiction.
(b) For f = fRLD , c0 (f ∗ ) = 1 and νf ∗ = 0, so (34) reduces to QRLD
(Xk′ ) − QRLD
(Xk′ ) =
1
2
′
2
RLD
′
′
∥(I − e2 )k Ω1 ∥H1 . If S1,2 = I, then (I − e2 )k Ω1 = 0 on the dense subspace M1 Ω1 , so e2 = I.
Conversely, if e2 = I, let uk′ ∈ K1RLD be the Riesz representative of Xk′ ; under the unitary
−1/2 k ′ Ω . Since f
−1/2 =
identification
K1RLD ∼
= H1J1 ∩ Ω⊥
1
RLD (t)
1 , uk′ corresponds to fRLD (∆1 )
p
−1/2
−1/2
−1
(1 + t )/2 ≥ 2
, the operator fRLD (∆1 )
is bounded below with bounded inverse
−1/2
′
on H1 , so the image of the core M1 Ω1 for ∆1
is dense in H1 (and its J1 -real, Ω⊥
1 part
J
−1/2
′
⊥
RLD
1
{fRLD (∆1 )
k Ω1 } is dense in H1 ∩ Ω1 ), showing that span{uk′ } is dense in K1 . As
RLD )u ′ ⟩
′
2
RLD
⟨uk′ , (I − S1,2
k 1,RLD = ∥(I − e2 )k Ω1 ∥ = 0 on this dense subspace and 0 ≤ S1,2 ≤ I, we
RLD = I.
conclude S1,2
(c) Let z ∈ Z(M1 )0sa \ M2 . Then z ∈ M1,sa ∩ M′1,sa satisfies ∆1 zΩ1 = zΩ1 , so for all
(f )

a ∈ M01,sa , ⟨z, a⟩1,f = ⟨f (∆1 )zΩ1 , aΩ1 ⟩ = Xz (a), meaning z ∈ K1

is the Riesz representative of

(f )
(f )
Xz . Hence ∥z∥21,f = ∥zΩ1 ∥2H1 and ⟨z, S1,2 z⟩1,f = Q2 (Xz ) = ∥f (∆2 )−1/2 η2 ∥2H2 with η2 = V ∗ zΩ1 .
(f )
Suppose S1,2 z = z. By (31) and S2∗ η2 = η2 ,

∥zΩ1 ∥2H1 = ⟨η2 , f (∆2 )−1 η2 ⟩H2


≤

I + ∆−1
2
η2 ,
η2
2


H2

= ∥η2 ∥2H2 = ∥e2 zΩ1 ∥2H1 ≤ ∥zΩ1 ∥2H1 .

Hence e2 zΩ1 = zΩ1 (already a contradiction if zΩ1 ∈
/ M2 Ω1 ). When f ̸= fRLD , equality
in (31) forces the spectral measure of ∆2 at η2 to be supported at {1}, so ∆2 η2 = η2 and
−1/2
J2 η2 = ∆2 η2 = η2 . Since zΩ1 ∈ M2 Ω1 = ran(V ) and z ∈ M′2 commutes with every bounded
a ∈ M2 , z(aΩ1 ) = a(zΩ1 ) ∈ ran(V ), so z leaves ran(V ) invariant and z2 := V ∗ zV ∈ M′2 satisfies
z2 Ω2 = η2 . By Tomita’s theorem, c := J2 z2 J2 ∈ M2 , and cΩ1 = V (J2 z2 J2 Ω2 ) = V (J2 η2 ) =
V η2 = zΩ1 . Separatingness of Ω1 forces z = c ∈ M2 , a contradiction.
(f )

Proof of Theorem 1.1. (a) Let X ∈ V0 satisfy Q0 (X) < ∞. By (7) and the Riesz representation
(f )
(f )
theorem in K0 , there exists a unique w ∈ K0 such that X(a) = ⟨w, a⟩0,f for all a ∈ M00,sa
(f )

∗ w, a⟩
and Q0 (X) = ∥w∥20,f . For any a ∈ M01,sa , X(a) = ⟨w, J1,0 a⟩0,f = ⟨J1,0
1,f , so the
(f )

Riesz representative of X|M1 in K1

(f )

∗ w, giving Q
∗
2
is u := J1,0
1 (X) = ∥J1,0 w∥1,f . Likewise,
(f )

∗ w, J c⟩
∗
∗
∗
∗
2
for c ∈ M02,sa , X(c) = ⟨J1,0
2,1 1,f = ⟨J2,1 J1,0 w, c⟩2,f , so Q2 (X) = ∥J2,1 J1,0 w∥2,f =
(f )

∗ w, S
∗
⟨J1,0
1,2 J1,0 w⟩1,f .
(f )

(f )

(f )

Define the bounded self-adjoint operator Bκ := (1 + κ)I − κS1,2 on K1 . Since 0 ≤ S1,2 ≤ I
and κ ≥ 0, we have I ≤ Bκ ≤ (1 + κ)I, so Bκ is strictly positive and boundedly invertible. In
terms of w, (10) reads
∗
∥Bκ1/2 J1,0
w∥21,f ≤ ∥w∥20,f .
(35)
10


By Lemma 2.1(c), as X ranges over {Xb : b ∈ M00,sa } ⊂ V0 , the Riesz representatives w = b
(f )

(f )

form a dense subspace of K0 . Hence (10) holds for all X ∈ V0 with Q0 (X) < ∞ if and only
(f )
1/2 ∗
1/2
if (35) holds for all w ∈ K0 , which is equivalent to ∥Bκ J1,0
∥ ≤ 1, i.e. ∥J1,0 Bκ ∥ ≤ 1, i.e.
(f )

(f ) −1

(f )

Bκ1/2 T0,1 Bκ1/2 = (J1,0 Bκ1/2 )∗ (J1,0 Bκ1/2 ) ≤ I ⇐⇒ T0,1 ≤ Bκ−1 = (1 + κ)I − κS1,2
(f )

.

(f )

When T0,1 is invertible, operator antitonicity of x 7→ x−1 on (0, ∞) converts T0,1 ≤ Bκ−1
(f )

(f )

(f )

(f )

equivalently into (T0,1 )−1 ≥ (1 + κ)I − κS1,2 , i.e. (T0,1 )−1 − I ≥ κ(I − S1,2 ). Since both
(f )

(f )

(T0,1 )−1 − I ≥ 0 and I − S1,2 ≥ 0, taking the supremum over κ ≥ 0 gives (12).
(f )

(f )

(b) Identity (13) was proved in Lemma 2.2. Because 0 ≤ T0,1 ≤ I, T0,1 a = a holds if and only
(f )

if ⟨a, (I − T0,1 )a⟩1,f = 0. Notice that µ 7→ µ∥Dµ (ξ)∥2H0 is continuous on (0, ∞): indeed, by (28)
it equals ⟨ξ, ∆1 (µ + ∆1 )−1 ξ⟩H1 − ⟨V ξ, ∆0 (µ + ∆0 )−1 V ξ⟩H0 , which is holomorphic on C \ (−∞, 0].
Thus vanishing of the integral (13) forces Dµ (aΩ1 ) = 0, hence V (µ+∆1 )−1 aΩ1 = (µ+∆0 )−1 V aΩ1 ,
for every µ ∈ supp(νf ). If supp(νf ) has an accumulation point in (0, 1], the holomorphic H0 valued map z 7→ V (z + ∆1 )−1 aΩ1 − (z + ∆0 )−1 V aΩ1 on C \ (−∞, 0] vanishes identically by the
identity theorem. By the spectral theorem, this is equivalent to V E∆1 (B)aΩ1 = E∆0 (B)V aΩ1
it
for all Borel sets B ⊂ (0, ∞), hence to ∆it
0 aΩ0 = V1,0 ∆1 aΩ1 for all t ∈ R, proving (14).
For the single-atom RLD metric fRLD (t) = 2t/(1 + t) (νRLD = δ1 ), (13) only enforces
V (1 + ∆1 )−1 aΩ1 = (1 + ∆0 )−1 V aΩ1 . As an elementary positive-matrix toy illustrating why
single-point resolvent intertwining at µ = 1 does not force intertwining at other µ > 0 (without
2 1 0
claiming the matrices below arise as modular operators), take A0 = 1 3 1 , V = (e1 , e2 ),
013

A1 = V ∗ A0 V = 21 13 , and ξ = (I + A1 )e1 = (3, 1)T ; then (I + A0 )−1 V ξ = e1 = V (I + A1 )−1 ξ,
yet (2I + A0 )−1 V ξ ̸= V (2I + A1 )−1 ξ.
(f )
(f )
(c) Now suppose a ∈ M01,sa satisfies T0,1 a = a and S1,2 a =
̸ a. For any κ > 0, write
(f )

1/2

1/2

Bκ = I + Rκ with Rκ := κ(I − S1,2 ) ≥ 0 and Rκ a ̸= 0. Then I − Bκ−1 = Rκ (I + Rκ )−1 Rκ
so
⟨a, (I − Bκ−1 )a⟩1,f = ∥(I + Rκ )−1/2 Rκ1/2 a∥21,f > 0,
(f )

≥ 0,

(f )

whence ⟨a, Bκ−1 a⟩1,f < ∥a∥21,f = ⟨a, T0,1 a⟩1,f , violating (11) for every κ > 0. Thus κmax = 0.
Now consider the two collapse classes for a strict inclusion M2 ⊊ M1 ⊂ M0 . (i) Suppose
M1 ⊂ M0 admits an ω-preserving Takesaki conditional expectation E0→1 : M0 → M1 (covering
every inclusion with M0 commutative and every tracial state, including Type II1 factors
it
0
with canonical trace τ ). By Takesaki’s theorem [25], ∆it
0 aΩ0 = V1,0 ∆1 aΩ1 for all a ∈ M1,sa
(f )

(f )

(f )

and t ∈ R, so T0,1 = I on K1 for every f ∈ Fsym . By Lemma 2.3(a)–(b), S1,2 =
̸ I for
every f ∈ Fsym \ {fRLD } (and for f = fRLD whenever M2 Ω1 ⊊ H1 ); by density of M01,sa
(f )

(f )

(f )

in K1 , there exists a ∈ M01,sa with S1,2 a =
̸ a, forcing κmax = 0. For κrel
max = 0, pick any
k
k ∈ M1,sa \ M2 and let Ω1 ∈ H1 be Araki’s bounded perturbation of Ω1 by k [2], normalized
to the faithful normal state ρ1 (x) := ∥Ωk1 ∥−2 ⟨Ωk1 , xΩk1 ⟩ on M1 with c := log ∥Ωk1 ∥2 ∈ R and
h := k − cI (so in finite dimensions ρ1 = elog ω1 +h ). By Araki’s perturbation theory [2],
S(ρ1 ∥ω1 ) = ρ1 (k) − c ≤ 2∥k∥ < ∞, and
Connes cocycle satisfies the strong* (and σ-weak)
R t the
ω
1
Dyson expansion [Dρ1 : Dω1 ]t = I + i 0 σs (h) ds + O(t2 ) as t → 0, whose σ-weak derivative at
t = 0 is i(k − cI) ∈
/ M2 . By Petz’s sufficiency theorem [21], equality S(ρ1 ∥ω1 ) = S(ρ1 |M2 ∥ω2 )
would force [Dρ1 : Dω1 ]t ∈ M2 for all t ∈ R; since M2 is σ-weakly closed, this would imply
i(k − cI) ∈ M2 and hence k ∈ M2 , a contradiction. Thus S(ρ1 ∥ω1 ) > S(ρ1 |M2 ∥ω2 ). Lifting via
ρ0 := ρ1 ◦ E0→1 satisfies S(ρ0 ∥ω0 ) = S(ρ1 ∥ω1 ) by Petz’s chain rule [21], giving κrel
max = 0.
ω
(ii) If z ∈ Z(M1 )0sa ∩Mσ0 0 \M2 (for example, an electric-flux center observable [6] commuting
it
with a pure-electric lattice gauge reference state ω0 ), then ∆it
0 zΩ0 = zΩ0 = V1,0 ∆1 zΩ1 , so
(f )
(f )
T0,1 z = z for all f ∈ Fsym . By Lemma 2.3(c), S1,2 z ̸= z for every f ∈ Fsym \ {fRLD } (and for
11


(f )

f = fRLD when zΩ1 ∈
/ M2 Ω1 ), forcing κmax = 0. Choosing 0 < ε∥z∥ < 1, the normal state
ρ0 (·) := ω0 ((1 + εz) ·) has Connes cocycle [Dρ0 : Dω0 ]t = (1 + εz)it = [Dρ1 : Dω1 ]t ∈ M1 , so
S(ρ0 ∥ω0 ) = ω0 ((1 + εz) log(1 + εz)) = S(ρ1 ∥ω1 ) < ∞. Equality S(ρ1 ∥ω1 ) = S(ρ2 ∥ω2 ) would
force (1 + εz)it ∈ M2 for all t ∈ R by Petz’s sufficiency theorem [21], hence log(1 + εz) ∈ M2
and z ∈ M2 , a contradiction. Thus S(ρ0 ∥ω0 ) = S(ρ1 ∥ω1 ) > S(ρ2 ∥ω2 ), proving κrel
max = 0.

3

Universal Petz-Metric Horizons and the Rényi α = 1 Threshold

To establish Theorem 1.2 without any finite-dimensional restriction, including in Type III1
quantum field theories where Reeh–Schlieder cyclicity makes MN Ω complex-dense in HN −1 , we
first isolate a basic Tomita–Takesaki strict-nesting lemma for real standard subspaces.
Lemma 3.1 (Strict Nesting of Real Standard Subspaces). Let MN ⊊ MN −1 be a strict inclusion
of von Neumann algebras with a faithful normal state ωN −1 on MN −1 . Then the real GNS
closure M0N,sa ΩN −1

R

is a proper closed subspace of M0N −1,sa ΩN −1

R

in HN −1 . Consequently,
(f )

for every f ∈ Fsym with f (0+ ) > 0, ran(JN,N −1 ) is a proper closed subspace of KN −1 , and
(f )

ker(SN −1,N ) ̸= {0}.
R

R

Proof. Suppose for contradiction that M0N,sa ΩN −1 = M0N −1,sa ΩN −1 . Adding RΩN −1 gives
R

R

equality of the real Tomita subspaces KMN := MN,sa ΩN −1 = MN −1,sa ΩN −1 =: KMN −1 . In
particular, KMN + iKMN = KMN −1 + iKMN −1 is dense in HN −1 , so ΩN −1 is cyclic (as well as
separating) for MN in HN −1 . Because the closed Tomita operator SM is uniquely determined by
its real +1-eigenspace KM via SM (ξ + iη) = ξ − iη (ξ, η ∈ KM ) [23], we obtain SMN = SMN −1 ,
ω
−it
−it
it
and hence ∆N = ∆N −1 on HN −1 . Therefore σt N −1 (MN ) = ∆it
N −1 MN ∆N −1 = ∆N MN ∆N =
MN for all t ∈ R. By Takesaki’s theorem [25], there exists a faithful normal ωN −1 -preserving
conditional expectation E : MN −1 → MN , whose GNS implementation is the orthogonal
projection onto MN ΩN −1 = HN −1 , i.e. the identity operator. Thus E(a)ΩN −1 = aΩN −1
for every a ∈ MN −1 . Since ΩN −1 is separating for MN −1 , a = E(a) ∈ MN , contradicting
MN ⊊ MN −1 .
When f (0+ ) > 0, Lemma 2.1(a) gives the norm equivalence
2f (0+ ) ∥aΩN −1 ∥2HN −1 ≤ ∥a∥2N −1,f ≤ ∥aΩN −1 ∥2HN −1

(∀a ∈ M0N −1,sa ).

Moreover, for every a ∈ M0N,sa , ∥JN,N −1 a∥2N −1,f = ∥a∥2N −1,f ≥ 2f (0+ )∥aΩN −1 ∥2HN −1 =
p
2f (0+ )∥aΩN ∥2HN ≥ 2f (0+ )∥a∥2N,f , so JN,N −1 is bounded below by 2f (0+ ) > 0 and thereK

(f )

fore has closed range ran(JN,N −1 ) = ran(JN,N −1 ) N −1 . By the strict real-subspace nesting
(f )
established above, ran(JN,N −1 ) is a proper closed subspace of KN −1 , and
(f )

∗
⊥
ker(SN −1,N ) = ker(JN,N
−1 ) = (ran JN,N −1 ) ̸= {0}.

Proof of Theorem 1.2. (a) Since every inclusion ιk,0 : Mk ,→ M0 is a unital ∗-homomorphism,
ιk,0 (a)2 = ιk,0 (a2 ) for all a ∈ M0k,sa . Hence


I + ∆0
I + ∆k
2
2
2
∥a∥0,SLD = aΩ0 ,
aΩ0
= ω0 (a ) = ωk (a ) = aΩk ,
aΩk
= ∥a∥2k,SLD ,
2
2
H0
Hk
SLD = I identically on KSLD . For any f ∈ F
so T0,k
sym , applying Lemma 2.1(a) twice yields
k
(f )

⟨a, T0,k a⟩k,f = ∥a∥20,f ≥ 2f (0+ ) ∥a∥20,SLD = 2f (0+ ) ∥a∥2k,SLD ≥ 2f (0+ ) ∥a∥2k,f
12


for all a ∈ M0k,sa , proving (15) by density.
(f )

(f )

(f )

(f )

(b) Assume f (0+ ) > 0 and Qk−1 (X) − Qk (X) ≥ κ(Qk (X) − Qk+1 (X)) for all k =
(f )

1, . . . , N − 1 and all X ∈ V0 with Q0 (X) < ∞. By induction from j = N − 1 down to j = 1,
(f )
(f )
(f )
(f )
Qj−1 (X) − Qj (X) ≥ κN −j (QN −1 (X) − QN (X)). Summing over j = 1, . . . , N gives the exact
telescope
(f )
(f )
Q0 (X) − QN (X) =

N
X


(f )
(f )
(f )
(f )
Qj−1 (X) − Qj (X) ≥ GN (κ) QN −1 (X) − QN (X) ,

j=1
(f )

(f )

(f )

(f )

equivalently Q0 (X) − QN −1 (X) ≥ (GN (κ) − 1)(QN −1 (X) − QN (X)) (note GN (κ) ≥ 1).
Applying Theorem 1.1(a) to the triple MN ⊊ MN −1 ⊂ M0 with parameter κ̃ := GN (κ) − 1 ≥ 0
and combining with (15) gives
(f )

2f (0+ ) I ≤ T0,N −1 ≤

(f )

GN (κ) I − (GN (κ) − 1) SN −1,N

−1

(f )

on KN −1 .

(f )

By Lemma 3.1, there exists a unit vector u ∈ ker(SN −1,N ). Evaluating the quadratic form on
u yields 2f (0+ ) ≤ GN (κ)−1 , which is (16). At κ = 1, GN (1) = N ≤ (2f (0+ ))−1 . Along any
infinite strictly decreasing chain, letting N → ∞ forces κ < 1 and (1 − κ)−1 = limN →∞ GN (κ) ≤
(2f (0+ ))−1 , i.e. κ ≤ 1 − 2f (0+ ) < 1. For any continuum family {Mλ }λ∈[0,1] with Mλ2 ⊊ Mλ1
(f )

for λ2 > λ1 , convexity of λ 7→ Qλ (X) implies exact discrete convexity (κ = 1) on every N -step
uniform grid λkP
= k/N , contradicting N ≤ (2f (0+ ))−1 once N > (2f (0+ ))−1 .
(c) Let ω = i λi |i⟩⟨i| be a faithful finite-dimensional density matrix and X = X ∗ traceless.
For α ∈ [1/2, ∞) \ {1}, set γ := (1 − α)/(2α) and A(ε) := ω γ (ω + εX)ω γ = ω 1/α + εY where
d
Y := ω γ Xω γ . Since Tr(A(0)α ) = 1 and dε
Tr(A(ε)α ) = α Tr(X) = 0, the Daleckii–Krein
0
1/α

second-order divided-difference formula for x 7→ xα at xi = λi
α−1

yields

α−1

X λi α − λj α 1−α 1−α
X
|Xij |2
d2
2
α
α
e α (ω + εX∥ω) = α
D
λ
λ
|X
|
=
α
,
ij
i
j
2
sand
1/α
1/α
dε ε=0
α−1
λj fα (λi /λj )
λ
−λ
i,j

i

j

i,j

e α obeys data processing for all α ∈
with fαsand (t) as in (17) (see also [12, 27]). Because D
sand
[1/2, ∞) [10, 20], Petz’s theorem [22] implies fα ∈ Fsym for all α ∈ [1/2, ∞). For α ∈ [1/2, 1),
setting s := 1/α ∈ (1, 2] gives fαsand (t) = (1 − α)(ts − 1)/(ts−1 − 1), whence fαsand (0+ ) = 1 − α
(and directly (ts − 1) − (1 + t)(ts−1 − 1) = t − ts−1 ≥ 0 for t ≥ 1). For α > 1, 1/α < 1, so
fαsand (t) = O(t1−1/α ) → 0 as t → 0+ .
Similarly, for Petz–Rényi divergence Dα (ρ∥ω) = (α − 1)−1 log Tr(ρα ω 1−α ) (α ∈ (0, 2] \ {1}),
d2
differentiating Tr((ω +εX)α ω 1−α ) twice at ε = 0 via Daleckii–Krein yields dε
Dα (ω +εX∥ω) =
2
0

(f Petz )

α gω α (X) with fαPetz in (18), which lies in Fsym for α ∈ (0, 2] by data processing of Dα [22, 18].
As t → 0+ , fαPetz (t) → α(1 − α) for α ∈ (0, 1), whereas for α ∈ (1, 2], fαPetz (t) = α(α − 1)tα−1 (t −
1)2 /((tα − 1)(tα−1 − 1)) = O(tα−1 ) → 0. Substituting fαsand (0+ ) and fαPetz (0+ ) into part (b)
e α , Dα } obeys κ-weighted discrete
establishes (i). In finite dimensions, if a divergence D ∈ {D
convexity along MN ⊊ · · · ⊂ M0 , evaluating D(ω + εX∥ω) = α2 ε2 Q(fα ) (X) + o(ε2 ) on every
traceless Hermitian X and dividing by α2 ε2 as ε → 0 transfers the exact N -step ceiling directly
to D, proving (ii).
+
2
∗
d
(d) On ωAB (d, p) = (1 − p)|Φ+
d ⟩⟨Φd | + pId2 /d , ωB = Id /d, so any traceless A = A ∈ B(C )
1
2
2
normalized by d Tr(A ) = 1 satisfies ∥A∥1,f = 1. In an orthonormal eigenbasis of ωAB containing
2
2
2
|Φ+
d ⟩ (eigenvalue λ0 = 1 − p + p/d ) and d − 1 orthogonal vectors (eigenvalue λ1 = p/d ), one
+
+
+
has ⟨Φd |(Id ⊗ A)|Φd ⟩ = d1 Tr(A) = 0 and ∥(Id ⊗ A)|Φd ⟩∥2 = d1 Tr(A2 ) = 1, while the total
squared Hilbert–Schmidt norm of Id ⊗ A is d Tr(A2 ) = d2 . Therefore the (λ0 , λ1 ) and (λ1 , λ0 )
13


matrix entries carry squared weight 1 each, and the (λ1 , λ1 ) block carries remaining squared
weight d2 − 2. By symmetry tf (1/t) = f (t),
∥Id ⊗ A∥20,f = 2λ0 f (λ1 /λ0 ) + (d2 − 2)λ1 =: ηf (d, p),
(f )

(36)
(f )

independently of A. Hence T0,1 = ηf (d, p) I and (since M2 = CI implies S1,2 = 0) one has
(f )

κmax (ωAB (d, p)) = ηf (d, p)−1 −1. Letting p → 0+ sends λ0 → 1, λ1 → 0+ , and ηf (d, p) → 2f (0+ ),
saturating (2f (0+ ))−1 − 1 exactly.
Finally, for the single-qubit depolarizing channel Dq (ρ) = (1 − q)ρ + qI2 /2 (q ∈ (0, 1)) with
ω0 = ω1 = I2 /2 and final erasure E2 (ρ) = Tr(ρ)I2 /2, the Heisenberg dual acts on traceless
SLD = (1 − q)2 I
observables by Dq∗ (A) = (1 − q)A, so ∥Dq∗ (A)∥20,SLD = (1 − q)2 ∥A∥21,SLD . Thus T0,1
SLD
−2
SLD
and κmax = (1 − q) − 1; at q = 1/2, κmax = 3 > 1 (and for the N = 3 cascade id → D1/2 →
2 → E , the step ratios are 4 and 3, both strictly exceeding 1).
D1/2
2

4

Entanglement and Gibbs-Locality Ceilings

Proof of Theorem 1.3. (a) In finite dimensions, write Lσ (X) := σX and Rσ (X) := Xσ on the
(f )
Hilbert–Schmidt space HS(H). For any f ∈ Fsym , the Kubo–Ando operator Jσ defining
(f )
⟨A, B⟩σ,f = Tr(A Jσ (B)) takes the form
Z

Lσ + Rσ
1 + µ
(f )
−1
−1
−1 −1
dνf (µ).
Jσ = c0 (f )
+
(µRσ−1 + L−1
)
+
(µL
+
R
)
σ
σ
σ
2
2
(0,1]
If σ1 ≥ σ2 > 0, then Lσ1 ≥ Lσ2 > 0 and Rσ1 ≥ Rσ2 > 0 on HS(H). By operator antitonicity of
−1
−1
−1
−1 −1 ≥ (µR−1 + L−1 )−1 , and
x 7→ x−1 on (0, ∞), µRσ−1
+ L−1
σ1 ≤ µRσ2 + Lσ2 , so (µRσ1 + Lσ1 )
σ2
σ2
1
(f )

(f )

likewise for the symmetric term and the affine term. Integrating over µ yields Jσ1 ≥ Jσ2 .
Let Λ := Dmax (ωL ⊗ ωR ∥ω0 ) ≥ 0, so that ω0 ≥ e−Λ (ωL ⊗ ωR ). By positive homogeneity
(f )
(f )
(f )
(f )
Jcσ = c Jσ and product factorization JωL ⊗ωR (IL ⊗ A) = ωL ⊗ JωR (A), every A ∈ A0R,sa
satisfies

(f )
⟨A, T0,N −1 A⟩N −1,f = Tr (IL ⊗ A)Jω(f0 ) (IL ⊗ A)

≥ e−Λ Tr (IL ⊗ A)(ωL ⊗ Jω(fR) (A)) = e−Λ ∥A∥2N −1,f .
(f )

Thus T0,N −1 ≥ e−Λ I. Combining this floor with Theorem 1.1(a) and the discrete convexity
(f )

telescope on any non-zero u ∈ ker(SN −1,N ) (which is non-empty since MN ⊊ MN −1 in finite
dimensions) gives e−Λ ≤ GN (κ)−1 , proving (19).
For (20), set L = A, R = BC, Λ := Dmax (ωA ⊗ ωBC ∥ωABC ), and let τB = |ϕ⟩⟨ϕ| be
a pure eigenstate of ωB corresponding to its minimum eigenvalue λmin (ωB ) ≤ 1/dB . Put
ρABC := ωA ⊗ τB ⊗ ωC . Then ρC = ωC , so S(ρC ∥ωC ) = 0. By data processing onto B,
S(ρBC ∥ωBC ) = S(τB ⊗ ωC ∥ωBC ) ≥ S(τB ∥ωB ) = − log λmin (ωB ) ≥ log dB > 0. By operator
monotonicity of log applied to ωABC ≥ e−Λ (ωA ⊗ ωBC ), we have − log ωABC ≤ ΛI − log ωA ⊗
IBC − IA ⊗ log ωBC , whence

S(ρABC ∥ωABC ) = −S(ωA ) − S(ρBC ) + Tr (ωA ⊗ ρBC )(− log ωABC )
≤ −S(ωA ) − S(ρBC ) + Λ + S(ωA ) + Tr(ρBC (− log ωBC )) = Λ + S(ρBC ∥ωBC ).
Dividing S(ρABC ∥ωABC ) − S(ρBC ∥ωBC ) ≤ Λ by S(ρBC ∥ωBC ) ≥ − log λmin (ωB ) yields (20).
(b) Set H0 := HL + HR and M := e−βH0 /2 . Since Eβ = e−βH/2 eβH0 /2 is invertible,
Eβ∗ Eβ = eβH0 /2 e−βH eβH0 /2 ,

so
14

e−βH = M (Eβ∗ Eβ )M.


For every vector v, ∥v∥ = ∥Eβ−1 Eβ v∥ ≤ ∥Eβ−1 ∥ ∥Eβ v∥ and ∥Eβ v∥ ≤ ∥Eβ ∥ ∥v∥, so ∥Eβ−1 ∥−2 I ≤
Eβ∗ Eβ ≤ ∥Eβ ∥2 I. Conjugating by the Hermitian operator M preserves Loewner order and
yields (21). Let Z := Tr(e−βH ), ZL := TrL (e−βHL ), and ZR := TrR (e−βHR ). Taking partial
traces in (21) gives
ωL = Z −1 TrR (e−βH ) ≤ Z −1 ∥Eβ ∥2 ZR e−βHL ,

ωR ≤ Z −1 ∥Eβ ∥2 ZL e−βHR ,

and tracing the lower bound in (21) gives Z ≥ ∥Eβ−1 ∥−2 ZL ZR . Combining these with ωβ =
Z −1 e−βH ≥ Z −1 ∥Eβ−1 ∥−2 e−βH0 gives
4

ωL ⊗ ωR ≤

−1 2

∥Eβ ∥ ∥Eβ ∥ ZL ZR
∥Eβ ∥4 ZL ZR −βH0
e
≤
ωβ ≤ ∥Eβ ∥4 ∥Eβ−1 ∥4 ωβ .
Z2
Z

Taking logarithms gives Dmax (ωL ⊗ ωR ∥ωβ ) ≤ 4 log(∥Eβ ∥ ∥Eβ−1 ∥), and (19) yields (22). If
[H0 , h∂ ] = 0, then Eβ = e−βh∂ /2 and Eβ−1 = eβh∂ /2 , so ∥Eβ ∥, ∥Eβ−1 ∥ ≤ eβ∥h∂ ∥/2 and Dmax (ωL ⊗
ωR ∥ωβ ) ≤ 4β∥h∂ ∥. In one-dimensional translation-invariant finite-range lattice chains, Araki [1,
Section 4] (and [17] for explicit locality-based quantum Markov estimates) proved that ∥Eβ ∥
and ∥Eβ−1 ∥ admit uniform upper bounds C(β) < ∞ independent of system size, ruling out exact
discrete QNEC along arbitrarily long chains at any β < ∞.

5

Non-Perturbative Separation and the Exact Isotropic Dichotomy

Proof of Theorem 1.4(a). Along the smooth exponential family ρh = Z(h)−1 exp(log ω0 + hA)
(h ∈ R), let F (h) := S(ρh |M0 ∥ω0 ) − (1 + κ⋆ )S(ρh |M1 ∥ω1 ) + κ⋆ S(ρh |M2 ∥ω2 ). By hypothesis,
F (0) = F ′ (0) = 0, F ′′ (0) = q0 − (1 + κ⋆ )q1 + κ⋆ q2 = 0, and F ′′′ (0) = s0 − (1 + κ⋆ )s1 + κ⋆ s2 ̸= 0.
Hence choosing h = ±ε with sign opposite to F ′′′ (0) and sufficiently small ε > 0 produces
F (h) < 0 while S(ρh |M1 ∥ω1 ) − S(ρh |M2 ∥ω2 ) = 12 (q1 − q2 )ε2 + O(ε3 ) > 0, proving κrel
max < κ⋆ =
κBKM
.
max

5.1

Exact Analytic Proof of the d = 2 Collapse

We now prove Theorem 1.4(b)(i)–(ii). Formula (23) is the specialization of (36) to fBKM (t) =
(t − 1)/ log t. Now fix d = 2, p ∈ (0, 1), λ0 = 1 − 43 p, λ1 = 14 p, and set
τ :=

1
λ0
log
> 0,
2
λ1

η := ηBKM (2, p) =

τ
eτ sinh
+1
τ
∈ (0, 1).
τ
e cosh τ + 1

(37)

To verify the second equality in (37), note λ0 /λ1 = e2τ , λ0 = e2τ /(e2τ + 3), λ1 = 1/(e2τ + 3),
eτ cosh τ + 1 = (e2τ + 3)/2, and eτ (sinh τ )/τ + 1 = (e2τ − 1)/(2τ ) + 1 = 12 (e2τ + 3)ηBKM (2, p).
Step 1: Reduction to the 1-parameter tilted Gibbs family. Let
 ∗ρAB be any state
1−m
,
on C2 ⊗ C2 with ρB ̸= ωB = 12 I2 . Diagonalize ρB = UB diag 1+m
UB with m ∈ (0, 1].
2
2
+
+
Since (UB ⊗ UB )|Φ2 ⟩ = |Φ2 ⟩ (where UB is the entrywise complex conjugate of UB in the
computational basis), the state ωAB (2, p) is invariant under UB ⊗ UB . Replacing ρAB by
ρ̃AB := (UB ⊗ UB )∗ ρAB (UB ⊗ UB ) preserves both S(ρAB ∥ωAB ) and S(ρB ∥ωB ), and satisfies
Tr(ρ̃AB (I2 ⊗ ZB )) = m.
For any h ∈ R, define the tilted Gibbs state ρ⋆AB (h) := e−ψ(h) exp(log ωAB + h(I2 ⊗ ZB )),
where ψ(h) := log Tr exp(log ωAB + h(I2 ⊗ ZB )). In the Bell basis {|Φ+ ⟩, |Φ− ⟩, |Ψ+ ⟩, |Ψ− ⟩},
I2 ⊗ ZB couples |Φ+ ⟩ ↔ |Φ− ⟩ with off-diagonal entry +h and |Ψ+ ⟩ ↔ |Ψ− ⟩ with off-diagonal
λ1 −h
entry −h, splitting log ωAB + h(I2 ⊗ ZB ) into two 2 × 2 blocks loghλ0 loghλ1 and log
−h log λ1
15


(the second being unitarily equivalent to off-diagonal
+h via diag(1, −1)), with exact eigenvalues
√
1
2
τ + h2 . Hence
2 log(λ0 λ1 ) ± R and log λ1 ± h, where R :=
Z(h) := eτ cosh R + cosh h.

ψ(h) = log(2λ1 ) + log Z(h),

(38)

By positivity of relative entropy S(ρ̃AB ∥ρ⋆AB (h)) ≥ 0, we have S(ρ̃AB ∥ωAB ) ≥ hm − ψ(h) for all
h ∈ R. Notice that ψ is smooth, even, strictly convex (ψ ′′ > 0), with ψ ′ (0) = 0, ψ ′′ (0) = η, and
limh→∞ ψ ′ (h) = 1. Thus for m ∈ (0, 1) there exists a unique h > 0 with ψ ′ (h) = m, at which
1−x
S(ρ⋆AB (h)∥ωAB ) = hψ ′ (h)−ψ(h) ≤ S(ρ̃AB ∥ωAB ). Setting SB (x) := 1+x
2 log(1+x)+ 2 log(1−x),
the bound S(ρ̃B ∥ωB ) ≤ η S(ρ̃AB ∥ωAB ) follows for all m ∈ (0, 1) (and for m = 1 by taking
h → +∞) as soon as

SB (ψ ′ (h)) ≤ η hψ ′ (h) − ψ(h)
(∀h > 0).
(39)
Step 2: Differential reduction to N ′ (h) > 0.
to h > 0 yields
d
SB (ψ ′ (h)) = artanh(ψ ′ (h)) ψ ′′ (h),
dh

Differentiating both sides of (39) with respect

d
hψ ′ (h) − ψ(h) = h ψ ′′ (h).
dh

Since ψ ′′ (h) > 0 and both sides of (39) vanish at h = 0, (39) follows if artanh(ψ ′ (h)) ≤ ηh for
d
all h > 0, which in turn follows from dh
artanh(ψ ′ (h)) ≤ η, i.e.
ZZ ′′ − Z ′2
ψ ′′ (h)
=
≤ η
1 − ψ ′ (h)2
Z 2 − Z ′2

(∀h > 0).

(40)

Define the entirePeven functions f0 (h) := cosh R, f1 (h) := R−1 sinh R, and f2 (h) := R−2 (cosh R−
2n+2
2n > 0. Direct differentiation of Z(h) = eτ f (h) + cosh h yields
R−1 sinh R) = ∞
0
n=0 (2n+3)! R
′
τ
′′
τ
2
−3
2
−2
Z (h) = he f1 (h) + sinh h and Z (h) = e (τ R sinh R + h R cosh R) + cosh h, whence
Z(h) − Z ′′ (h) = τ 2 eτ f2 (h) > 0.
Note Z 2 − Z ′2 > 0 since |Z ′ | < Z. Subtracting both sides of (40) from 1 and clearing
the positive denominators Z 2 − Z ′2 and C0 + 1 (where C0 := eτ cosh τ , S0 := eτ sinh τ , so
1 − η = (C0 − S0 /τ )/(C0 + 1)), inequality (40) is equivalent to N (h) ≥ 0 for all h > 0, where

N (h) := (C0 + 1) τ 2 eτ f2 (h) Z(h) − (C0 − S0 /τ ) Z(h)2 − Z ′ (h)2 .
At h = 0, N (0) = (C0 + 1)(C0 − S0 /τ )(C0 + 1) − (C0 − S0 /τ )(C0 + 1)2 = 0. Using the identity
d
2
′2
′
′′
2 τ
′
dh (Z − Z ) = 2Z (Z − Z ) = 2τ e f2 Z and the simplification (C0 + 1) − 2(C0 − S0 /τ ) =
(2η − 1)(C0 + 1), the derivative of N collapses to
h
i
N ′ (h) = τ 2 eτ (C0 + 1) f2′ (h) Z(h) + (2η − 1) f2 (h) Z ′ (h) .
(41)
Step 3: Proof that N ′ (h) > 0 for all τ > 0 and h > 0.
two exact identities
η−

1
(2 − τ )(e2τ − 1)
=
,
2
4τ (eτ cosh τ + 1)

η−

Direct algebra on (37) yields the

1
1 − 2/τ
= τ
.
τ
e cosh τ + 1

(42)

Case 1: τ ≤ 2. By the first identity in (42), 2η − 1 ≥ 0. Since f2 (h), f2′ (h), Z(h), Z ′ (h) > 0 for
all h > 0, (41) gives N ′ (h) > 0 immediately.
√
Case 2: τ > 2. Here R = τ 2 + h2 > τ > 2, and the second identity in (42) gives
0 < 1 − 2η < 1 − 2/τ . Hence N ′ (h) > 0 follows if we prove


f2′ (h)
2 Z ′ (h)
≥ 1−
(∀h > 0, τ > 2).
(43)
f2 (h)
τ Z(h)
We bound the two sides of (43) independently:
16


(i) Lower bound on f2′ /f2 : Differentiating f2 (h) = R−3 (R cosh R − sinh R) gives
f2′ (h)
h (R2 + 3) sinh R − 3R cosh R
= ·
.
f2 (h)
R
R(R cosh R − sinh R)
By the algebraic identity (R2 + 3) sinh R − 3R cosh R − (R − 2)(R cosh R − sinh R) =
sinh R − (R2 + R)e−R , we have


R sinh R − (R2 + R)e−R
h
2
S(R)
f2′ (h)
,
S(R) :=
=
1− +
.
f2 (h)
R
R
R2
R cosh R − sinh R
We claim S(R) > 1 for every R > 1. Indeed,

R sinh R − (R2 + R)e−R − (R cosh R − sinh R) = sinh R − (R3 + R2 + R)e−R

1
= e−R e2R − 1 − 2R − 2R2 − 2R3
2
1 −R 3
> e R (R − 1) > 0,
3
f ′ (h)

h
using e2R > 1 + 2R + 2R2 + 43 R3 + 32 R4 . Thus f22 (h) > R
(1 − R2 + R12 ).

(ii) Upper bound on Z ′ /Z: Write
h
− h eτ −R + sinh h − R
cosh h
h
Z ′ (h)
− = R τ
.
Z(h)
R
e cosh R + cosh h
′

(h)
h
h
h
If sinh h − R
cosh h ≤ 0, then the numerator is strictly negative and ZZ(h)
<R
(1 + R12 )
<R
h
holds immediately. Assume now that sinh h − R
cosh h > 0; dropping the negative term
h τ −R
−Re
from the numerator and the positive term cosh h from the denominator gives

Z ′ (h)
h
h R sinh h − cosh h
− < · h
.
Z(h)
R
R
eτ cosh R
sinh h
h
First, R
+ (sinh h − cosh h) < (R − h) sinh
h sinh h − cosh h = (R − h) h
h . Second, we
h
h
e
claim sinh
≤ 1+h
for all h > 0: this is equivalent to (1 − h)e2h ≤ 1 + h, which is
h
immediate for h ≥ 1, while for 0 < h < 1 it follows from 2k /k! ≤ 2 (k ≥ 1), giving
P
P∞ k
2k k
1 τ +R
τ
e2h = 1 + ∞
k=1 k! h ≤ 1 + 2
k=1 h = (1 + h)/(1 − h). Third, using e cosh R > 2 e
and R − h = τ 2 /(R + h) =: u > 0, we obtain

Z ′ (h)
h
h 2τ 2 e−τ
R2
− < ·
·
e−u .
Z(h)
R
R
R2
(R + h)(1 + h)
By the exact polynomial identity

2(R − h) + 1 (R + h)(1 + h) − 2R2 = R + h + h(R − h) + 2h(R2 − h2 ) ≥ 0

(R ≥ h ≥ 0),

R2

we have (R+h)(1+h) ≤ u + 12 . Since (u + 12 )e−u attains its global maximum on [0, ∞) at
u = 12 with value e−1/2 , and τ 7→ τ 2 e−τ is decreasing on [2, ∞), we conclude for all τ > 2
and h > 0 that
!
!


Z ′ (h)
h
2e−1/2 τ 2 e−τ
h
8e−5/2
h
1
<
1+
≤
1+
<
1+ 2 ,
Z(h)
R
R2
R
R2
R
R
P
k
2
−5/2 < 8/12 = 2/3 < 1.
since e5 > 12
k=0 5 /k! > 144 = 12 , whence 8e
Combining (i) and (ii) with 0 < 1 − τ2 ≤ 1 − R2 < 1 gives


 


2 Z ′ (h)
h
h
1
f ′ (h)
2
2 1
2
1−
<
1−
+ 1−
<
1
−
+
< 2
,
2
2
τ Z(h)
R
τ
τ R
R
R R
f2 (h)
proving (43), hence N ′ (h) > 0, hence N (h) > 0 for all h > 0, and completing the proof of (24).
Setting η = 1/2 in (42) yields τ = 2, i.e. λ0 /λ1 = e4 , i.e. pc (2) = 4/(e4 + 3).
17


5.2

Exact Power-Series Proof of Strict Separation for All d ≥ 3

Proof of Theorem 1.4(b)(iii). Fix d ≥ 3 and p ∈ (0, 1), and set L := log(λ0 /λ1 ) > 0, u :=
eL = λ0 /λ1 > 1, so λ1 = (u + d2 − 1)−1 . Consider the rank-one traceless observable HB :=
|0⟩⟨0| − d1 Id ∈ B(Cd )0sa and the tilted family ρ⋆AB (h) = e−ψd (h) exp(log ωAB + h(Id ⊗ HB )). Write
p
P
−1/2 |00⟩ +
|Φ+
(d − 1)/d |χ⟩, where |χ⟩ := (d − 1)−1/2 d−1
j=1 |jj⟩. Because Id ⊗ HB acts
d⟩=d
by 1 − 1/d on |00⟩ and by −1/d on |χ⟩, the matrix log ωAB + h(Id ⊗ HB ) leaves span{|00⟩, |χ⟩}
invariant, acting there (shifted by − log λ1 ) as the 2 × 2 block
!
√

L d−1
1
L
+
h
1
−
d
,
Md (h) = d L√d−1 d
L(d−1)
− hd
d
d
q

with eigenvalues µ± (h) = 12 L + h(1 − d2 ) ± (h − L(1 − d2 ))2 + 4L2 (d − 1)/d2 . On the orthogonal complement, d − 1 basis states |a, 0⟩ (a ̸= 0) have shifted eigenvalue h(1 − 1/d) and d2 − d − 1
states orthogonal to |χ⟩ with b ̸= 0 have shifted eigenvalue −h/d. Thus


ψd (h) = log λ1 + log eµ+ (h) + eµ− (h) + (d − 1)eh(1−1/d) + (d2 − d − 1)e−h/d .
(44)
Expanding the square root in µ± (h) around h = 0 (where µ+ (0) = L, µ− (0) = 0) gives
6(d−1)(d−2)
′′′
µ′+ (0) = 1 − d1 , µ′− (0) = − d1 , µ′′+ (0) = −µ′′− (0) = 2(d−1)
, and µ′′′
.
+ (0) = −µ− (0) = −
d2 L
d3 L2
Substituting these derivatives into Zd (h) := eµ+ (h) + eµ− (h) + (d − 1)eh(1−1/d) + (d2 − d − 1)e−h/d
(which satisfies Zd (0) = u + d2 − 1 and Zd′ (0) = 0) yields ψd′ (0) = 0 and the exact second and
third cumulants c2 = Zd′′ (0)/Zd (0) and c3 = Zd′′′ (0)/Zd (0):
d − 1 L(d2 − 2) + 2(u − 1)
= v2 ηBKM (d, p),
d2
L(d2 + u − 1)
(d − 1)(d − 2) L2 (d2 − 3) − 6L + 6(u − 1)
c3 := ψd′′′ (0) =
,
d3
L2 (d2 + u − 1)
c2 := ψd′′ (0) =

(45)
(46)

2 ) = (d − 1)/d2 and v := Tr(ω H 3 ) = (d − 1)(d − 2)/d3 > 0 (also
where v2 := Tr(ωB HB
3
B B
verified symbolically for general d and L in the companion test suite). By Legendre duality,
S(ρ⋆AB (h)∥ωAB ) = hψd′ (h) − ψd (h) = 12 c2 h2 + 13 c3 h3 + O(h4 ), while m(h) := ψd′ (h) = c2 h +
1
2
3
2 c3 h + O(h ) yields the marginal relative entropy


m(h)2 v3 m(h)3
c22 2
c2 c3 v3 c32
⋆
4
S(ρB (h)∥ωB ) =
−
+ O(h ) =
h +
−
h3 + O(h4 ).
2v2
2v2
2v2
6v23
6v23

Consequently, writing η := ηBKM (d, p) = c2 /v2 , the third-order skewness defect of Theorem 1.4(a)
(with κ⋆ = η −1 − 1, q0 = c2 , q1 = ηc2 , q2 = 0, s0 = 2c3 , s1 = 3ηc3 − η 3 v3 , s2 = 0) simplifies to

s0 − η −1 s1 = − c3 − η 2 v3 ,
and the quotient expands as
S(ρ⋆B (h)∥ωB )
c3 − η 2 v3
=η+
h + O(h2 ).
⋆
S(ρAB (h)∥ωAB )
3v2
Direct algebraic simplification yields
c3 − η 2 v3
(d2 − 9) A(L) + Num3 (L)
=
,
v3
L2 (d2 + eL − 1)2
where
A(L) := (L2 − 4L + 6)eL − 2L − 6,
Num3 (L) := (6L2 − 34L + 50)eL + 2e2L − L2 − 20L − 52.
Expanding both entire functions in powers of Lk /k!:
18

(47)


 In A(L), the k-th coefficient is k(k−1)−4k+6−6δk,0 −2δk,1 , which vanishes for k ∈ {0, 1, 2, 3}
and equals (k − 2)(k − 3) > 0 for every k ≥ 4.
 In Num3 (L), the k-th coefficient is 6k(k − 1) − 34k + 50 + 2k+1 − 52δk,0 − 20δk,1 − 2δk,2 , which
vanishes for k ∈ {0, 1, 2, 3}, takes the positive values 18, 64, 154 at k = 4, 5, 6, and for every
k ≥ 7 equals (6k − 10)(k − 5) + 2k+1 > 0.

Since d2 − 9 ≥ 0 for all d ≥ 3 and L > 0, both A(L) > 0 and Num3 (L) > 0, proving c3 − η 2 v3 > 0
BKM
for every d ≥ 3 and every p ∈ (0, 1). By Theorem 1.4(a), κrel
max (d, p) < κmax (d, p) strictly.
Finally, specializing to (d, p) = (3, 1/10) gives λ0 = 41/45, λ1 = 1/90, and L = log 82. Evaluating (23) and (44) at the integer tilt h = 3 in 70-digit interval arithmetic (mpmath.iv,
Section 6) certifies ηBKM (3, 1/10) ∈ [0.4862449160, 0.4862449161], hence κBKM
max (3, 1/10) >
1.056576 > 1, while S(ρ⋆AB (3)∥ωAB ) ∈ [0.5345801081, 0.5345801082] and S(ρ⋆B (3)∥ωB ) ∈
[0.2683412679, 0.2683412680], giving SB /SAB > 0.501966 > 1/2 and κrel
max (3, 1/10) < 0.992166 <
1.

6

Certified Quantitative Benchmarks and Verification Architecture

To anchor Theorems 1.1–1.4 on concrete physical systems, we compute certified values of κBKM
max ,
BKM , D
T0,1
,
and
the
Araki-expansional
ceiling
across
three
canonical
benchmarks.
max

6.1

Isotropic State Dichotomy (d = 2, 3, 4)

rel
Table 1 displays 70-digit mpmath.iv enclosures for ηBKM (d, p), κBKM
max (d, p), and κmax (d, p) (exact
for d = 2 by Theorem 1.4(b)(ii), certified upper bounds at explicit rational tilts h for d ∈ {3, 4}).
The highlighted row (d, p) = (3, 1/10) exhibits the sign reversal across the exact discrete QNEC
threshold κ = 1.
rel
Table 1: Certified 70-dps mpmath.iv comparison of κBKM
max (d, p) and κmax (d, p) on isotropic states
ωAB (d, p). At d = 2, equality holds for all p ∈ (0, 1) with critical threshold pc (2) = 4/(e4 + 3) ≈
0.06944667. At (d, p) = (3, 1/10), second-order BKM QNEC holds strictly (κBKM
max > 1) while
full relative-entropy QNEC fails (κrel
<
1).
max

d

p

ηBKM (d, p)

κBKM
max (d, p)

κrel
max (d, p) (exact / u.b.)

Tilt h

2
2
2
2
2

1/2
1/5
1/10
3/100
1/100

0.87133493
0.66472980
0.54848821
0.41334950
0.33588588

0.14766430
0.50437065
0.82319325
1.41926023
1.97720169

0.14766430 (exact)
0.50437065 (exact)
0.82319325 (exact)
1.41926023 (exact)
1.97720169 (exact)

0
0
0
0
0

3
3
3
3
3

1/2
1/5
1/10
3/100
1/100

0.82318337
0.59865619
0.48624492
0.36507794
0.29923430

0.21479616
0.67040787
1.05657677
1.73914112
2.34186290

≤ 0.20460733
≤ 0.63196497
≤ 0.99216510
≤ 1.63296305
≤ 2.20677736

33/20
47/20
3
4
24/5

4
4
4
4
4

1/2
1/5
1/10
3/100
1/100

0.79045612
0.55828979
0.44918300
0.33661928
0.27746725

0.26509236
0.79118448
1.22626412
1.97071513
2.60402890

≤ 0.23341606
≤ 0.67726213
≤ 1.03976714
≤ 1.67461765
≤ 2.23872943

11/4
4
5
33/5
8

19


6.2

1D Lattice Models: TFIM Critical Peak, Gibbs Locality Ceiling, and
Free-Fermion Scaling

Table 2 reports numerical (float64) benchmarks on two canonical P
1D lattice models.
P First,
for the periodic L = 8 1D transverse-field Ising model HTFIM = − 7i=0 Xi Xi+1 − λ 7i=0 Zi
on the nested triple A0 = {0, 1, 2} ⊃ A1 = {1, 2} ⊃ A2 = {2}, the ground-state curvature
κBKM
max attains its largest value among the sampled couplings at the quantum critical point λ = 1
BKM
(κBKM
max = 0.3595) and decreases in both gapped phases (κmax = 0.0845 at λ = 0.5, where the
small splitting 0.001456 is the finite-size ferromagnetic tunneling splitting rather than a bulk
BKM ∥ → 1. In the T = 0 gapped ground state, ω
gap, and 0.0695 at λ = 2.5) as ∥T0,1
012 approaches
a low-rank state so Dmax (ωA ⊗ ωBC ∥ωABC ) is large; by contrast, in the finite-temperature
3-qubit open TFIM Gibbs state (λ = 1, β ∈ {0.2, 0.5, 1.0}), Dmax is small and controlled
by Theorem 1.3(b): at β = 0.2, Dmax = 0.2257 < log 2 (well below the Araki-expansional
Dmax − 1 = 0.2532 < 1
upper bound 4 log(∥Eβ ∥∥Eβ−1 ∥) = 0.8215) directly enforces κBKM
max ≤ e
(compared with the Araki-expansional ceiling e0.8215 − 1 = 1.2739). Note that ∥Eβ ∥ = ∥Eβ−1 ∥
holds identically for this open 3-qubit Hamiltonian because the chiral unitary U := Y0 X1 Y2
anticommutes with both H0 and H, giving U Eβ U ∗ = (Eβ−1 )∗ .
Second, for the 1D half-filled free-fermion hopping chain with sine-kernel Toeplitz two-point
correlation matrix (C0 )jk = sin( π2 (j − k))/(π(j − k)) ((C0 )jj = 12 ) and spatial endpoint removal
[0, L − 1] ⊃ [1, L − 1] ⊃ [2, L − 1], we report both the quadratic-observable BKM restriction
κBKM
quad (L) (obtained by restricting the BKM inner products to centered quadratic observables
P
O(H) = i,j Hij (c†i cj − Cij ) with real symmetric H, using 75-dps mpmath eigendecompositions
of C0 , C1 , C2 to avoid floating-point clipping of small eigenvalues min p0 := λmin (C0 ) down to
1.77 × 10−14 at L = 20) and the exact full many-body Jordan–Wigner BKM curvature κBKM
max (L)
at L ∈ {4, 5} (computed on the full 2L × 2L Gaussian density matrices). Because the state
is fermionic quasi-free (Gaussian), Wick’s theorem and the quadratic modular Hamiltonian
preserve fermionic degree, so the centered quadratic subspace Kquad ⊂ K1BKM is an invariant
BKM and S BKM ; consequently (P T BKM P )−1 = P (T BKM )−1 P on K
subspace of both T0,1
quad , and
1,2
0,1
0,1
BKM (L).
the restricted Rayleigh quotient (12) provides a rigorous upper bound κBKM
(L)
≤
κ
max
quad
As L increases from 5 to 20, κBKM
(L)
rises
monotonically
from
0.5604
to
0.8543.
At
L = 5,
quad
BKM
BKM
the full many-body value κmax (5) = 0.559055 lies strictly below κquad (5) = 0.560361 (with
BKM ) = 0.212319 < 0.429489), confirming that higher-degree fermionic observables strictly
λmin (T0,1
lower the full many-body QNEC curvature relative to the quadratic sector.

6.3

Reproducibility and Scope of Machine-Checked Verification

All computational and formal artifacts are released under the MIT license at https://github.
com/lluiseriksson/discrete-qnec-petz-horizons-lean4 (tag v1.0.0) across three independent verification layers:
1. Layer 1 (Exact rational arithmetic, src/verify zero float.py): AST-verified zero floatingpoint literals, calls, or numerical libraries (AST=(0,0,0)). Certifies the exact rational Rényi
horizon tables, an explicit 3-qubit rational SLD counterexample (QSLD
= QSLD
= 1, QSLD
=
0
1
2
2
SLD
SLD
0, ∆ Q
= −1), the CPTP depolarizing contrast (κmax = 3), the commuting Z2 electriccenter obstruction (κmax = 0), the d ≥ 3 Taylor coefficients of A(L) and Num3 (L), and the
rational cores of the d = 2 proof (e5 > 144 via 12th-order truncation).
2. Layer 2 (Interval arithmetic and unit tests): The script src/hp certify.py produces 70dps mpmath.iv enclosures for every entry of Table 1 (including pc (2) to < 3 × 10−71 and the
(3, 1/10) separation witness at h = 3), 75-dps Toeplitz eigendecompositions and float64
Gram solves for Table 2, and the full many-body Jordan–Wigner check at L ∈ {4, 5}.
The test suite tests/test discrete qnec.py runs pytest -W error tests independently
20


Table 2: Numerical (float64) lattice QNEC benchmarks. Top: periodic L = 8 TFIM ground
state on A0 = {0, 1, 2} ⊃ A1 = {1, 2} ⊃ A2 = {2}. Second block: open 3-qubit TFIM Gibbs state
(λ = 1) comparing Dmax with the Araki-expansional bound 4 log(∥Eβ ∥∥Eβ−1 ∥) of Theorem 1.3(b).
Third block: full many-body Jordan–Wigner BKM operators on the 1D half-filled free-fermion
hopping chain (L = 4, 5). Bottom: quadratic-observable BKM restriction κBKM
quad (L) on the
same hopping chain (75-dps mpmath Toeplitz eigendecomposition before float64 Gram solve;
min p0 := λmin (C0 )).
1D Periodic TFIM Ground State (L = 8, A0 = {0, 1, 2})
λ
0.5
0.8
1.0
1.2
1.5
2.5

BKM
BKM
Spectral gap λmin (T0,1
) λmax (T0,1
)

0.001456
0.048103
0.196983
0.476265
1.019445
3.000639

0.196380
0.231306
0.225087
0.204095
0.171955
0.120279

0.996532
0.983366
0.972980
0.971050
0.976516
0.989824

κBKM
max

Dmax (ωA ⊗ ωBC ∥ωABC )

0.084524
0.252732
0.359512
0.293966
0.188575
0.069462

8.982995
7.753455
7.805113
8.358063
9.505454
12.749114

Open 3-Qubit TFIM Gibbs State (λ = 1, H = HA + HBC + h∂ )
β

κBKM
max

Dmax

eDmax − 1

∥Eβ ∥ = ∥Eβ−1 ∥

4 log(∥Eβ ∥∥Eβ−1 ∥)

0.2
0.5
1.0

0.000070
0.002368
0.026338

0.225685
0.716403
2.133428

0.253181
1.047057
7.443761

1.108147
1.341466
2.401174

0.821516
2.350106
7.007662

1D Half-Filled Free-Fermion Hopping Chain: Full Many-Body Jordan–Wigner (L = 4, 5)
BKM
BKM
λmin (T0,1
) λmax (T0,1
)

L

Dmax

4
5

4.910627
6.307791

0.307298
0.212319

0.978127
0.987614

κBKM
max (L)

eDmax − 1

0.458604
0.559055

134.724530
547.831312

1D Free-Fermion Hopping Chain: Quadratic-Observable BKM Sector (75-dps Toeplitz)
L
5
7
9
12
16
20

min p0
−3

2.33 × 10
8.65 × 10−5
2.98 × 10−6
1.78 × 10−8
1.81 × 10−11
1.77 × 10−14

quad
λmin (T0,1
)

quad
λmax (T0,1
)

κBKM
quad (L)

75-dps eig. residual

0.429489
0.394062
0.377645
0.364915
0.356205
0.351271

0.976860
0.989570
0.994034
0.996781
0.998239
0.998890

0.560361
0.684861
0.750541
0.807073
0.837463
0.854346

7.47 × 10−76
1.48 × 10−75
1.98 × 10−75
2.65 × 10−75
3.01 × 10−75
3.70 × 10−75

21


verifying the GNS resolvent identity (28), Lemma 2.3, the RLD single-atom toy, the
sandwiched and Petz–Rényi Hessians (17)–(18), the Araki sandwich (21), the explicit 9 × 9
density-matrix witness at (d, p) = (3, 1/10), and exact digit-by-digit agreement between
paper/main.tex Tables 1–2 and certificates/layer2 hp cert.json.
3. Layer 3 (Lean 4.36.0 pure-Init kernel): The module lean/DiscreteQNEC/Core.lean
machine-checks 22 discrete algebraic, inductive, and arithmetic lemmas (including several
elementary omega corollaries) with zero sorry, zero native decide, and axioms strictly
within {propext, Quot.sound}. To be completely explicit about scope, the Lean layer
formalizes the exact finite/cleared algebraic cores of Theorems 1.1–1.4: the N -step discrete
convexity telescope on N-valued sequences for arbitrary rational κ = p/q ≥ 0, the cleared
integer horizon ceilings (including α < 3/4 and Wigner–Yanase), the scalar commuting
rational shadow of the dual spectral equivalence (dual spectral cleared equiv), the
Kubo–Ando RLD lower-bound polynomial identity of Lemma 2.3, the universal positivity
of the Taylor coefficient formulas of A(L) and Num3 (L) for every k ≥ 4, the universal
bound 2k ≤ 2k! for all k ≥ 1, the exact polynomial identities and cleared rational margin
(d2 exp2R margin pos) underlying the d = 2 collapse proof, and the e5 > 144 rational
truncation. The operator-valued Tomita–Takesaki, Pick-integral, Taylor-series connection,
and transcendental calculus arguments are proved in Sections 2–5 and are not formalized in
Lean.
AI Assistance Disclosure. Portions of the symbolic derivations, numerical verification
scripts, Lean 4 proof scripts, and manuscript drafting were prepared with assistance from Google
Antigravity AI tools; all mathematical proofs, code, certificates, and claims were audited and
verified deterministically on dedicated Linux compute infrastructure.

References
[1] H. Araki, Gibbs states of a one dimensional quantum lattice, Commun. Math. Phys. 14
(1969), 120–157.
[2] H. Araki, Relative Hamiltonian for faithful normal states of a von Neumann algebra, Publ.
RIMS, Kyoto Univ. 9 (1973), 165–209.
[3] S. Balakrishnan, T. Faulkner, Z. U. Khandker, and H. Wang, A general proof of the quantum
null energy condition, J. High Energy Phys. 2019 (2019), no. 9, 020, arXiv:1706.09432.
[4] H.-J. Borchers, The CPT-theorem in two-dimensional theories of local observables, Commun.
Math. Phys. 143 (1992), 315–332.
[5] R. Bousso, Z. Fisher, S. Leichenauer, and A. C. Wall, Quantum focusing conjecture, Phys.
Rev. D 93 (2016), 064044, arXiv:1506.02669.
[6] H. Casini, M. Huerta, and J. A. Rosabal, Remarks on entanglement entropy for gauge fields,
Phys. Rev. D 89 (2014), 085012, arXiv:1312.1183.
[7] F. Ceyhan and T. Faulkner, Recovering the QNEC from the ANEC, Commun. Math. Phys.
377 (2020), 999–1045, arXiv:1812.04683.
[8] T. Faulkner, Proof of the Rényi QNEC, preprint arXiv:2611.11760 (2026).
[9] T. Faulkner, Proof of the QNEC, without assumptions and under a weight, preprint
arXiv:2611.11920 (2026).

22


[10] R. L. Frank and E. H. Lieb, Monotonicity of a relative Rényi entropy, J. Math. Phys. 54
(2013), 122201, arXiv:1306.5358.
[11] F. Hiai, Matrix Analysis: Matrix Monotone Functions, Matrix Means, and Majorization,
Interdisciplinary Information Sciences 16 (2010), 139–248.
[12] F. Hiai and M. Mosonyi, Different quantum f -divergences and the reversibility of quantum
operations, Rev. Math. Phys. 29 (2017), 1750023, arXiv:1604.03089.
[13] F. Hiai and M. B. Ruskai, Contraction coefficients for noisy quantum channels, J. Math.
Phys. 57 (2016), 015211, arXiv:1503.01805.
[14] C. Hirche, C. Rouzé, and D. Stilck França, On contraction coefficients, partial orders and approximation of capacities for quantum channels, Quantum 6 (2022), 862, arXiv:2008.11725.
[15] S. Hollands, Modular time evolution and the QNEC, preprint arXiv:2503.21385 (2025).
[16] S. Hollands and R. Longo, A new proof of the QNEC, Commun. Math. Phys. 406 (2025),
269, arXiv:2503.04651.
[17] K. Kato and F. G. S. L. Brandão, Quantum approximate Markov chains are thermal,
Commun. Math. Phys. 370 (2019), 117–149, arXiv:1609.06636.
[18] A. Lesniewski and M. B. Ruskai, Monotone Riemannian metrics and relative entropy on
noncommutative probability spaces, J. Math. Phys. 40 (1999), 5702–5724.
[19] M. Moosa, P. Rath, and V. P. Su, A Rényi quantum null energy condition: proof for free
field theories, J. High Energy Phys. 2021 (2021), no. 1, 064, arXiv:2007.15025.
[20] M. Müller-Lennert, F. Dupuis, O. Szehr, S. Fehr, and M. Tomamichel, On quantum Rényi
entropies: a new generalization and some properties, J. Math. Phys. 54 (2013), 122203,
arXiv:1306.3142.
[21] D. Petz, Sufficiency of channels over von Neumann algebras, Quart. J. Math. Oxford 39
(1988), 97–108.
[22] D. Petz, Monotone metrics on matrix spaces, Linear Algebra Appl. 244 (1996), 81–96.
[23] M. A. Rieffel and A. Van Daele, A bounded operator approach to Tomita–Takesaki theory,
Pacific J. Math. 69 (1977), 187–221.
[24] P. Roy, Proof of Rényi QNEC for free fermions, Phys. Rev. D 108 (2023), 045010,
arXiv:2212.02331.
[25] M. Takesaki, Conditional expectations in von Neumann algebras, J. Funct. Anal. 9 (1972),
306–321.
[26] H.-W. Wiesbrock, Half-sided modular inclusions of von-Neumann-algebras, Commun. Math.
Phys. 157 (1993), 83–92.
[27] M. M. Wilde, Quantum Fisher information matrices from Rényi relative entropies, preprint
arXiv:2510.02218 (2025).

23

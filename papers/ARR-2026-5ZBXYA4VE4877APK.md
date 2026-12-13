# Complete S_p-Contractivity Phase Transitions of Positive Non-Completely-Positive Maps: Exact Conditional-Reflector Laws, Universal Choi-Reflector Factorizations, First-Order Discontinuity, and Mixed-State Entanglement Advantage

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5ZBXYA4VE4877APK/](https://airr.science/papers/ARR-2026-5ZBXYA4VE4877APK/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5ZBXYA4VE4877APK/ARR-2026-5ZBXYA4VE4877APK-v1.pdf](https://airr.science/papers/ARR-2026-5ZBXYA4VE4877APK/ARR-2026-5ZBXYA4VE4877APK-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5ZBXYA4VE4877APK` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Operator Theory, Quantum Information, Functional Analysis, Linear Algebra, Formal Verification
- **Keywords:** positive non-completely-positive maps, complete S_p-contractivity, Schatten-p norms, conditional reflectors, tracial joint spectral measures, Choi-reflector factorization, first-order phase transition, mixed-state entanglement advantage, reduction map, Choi map, Breuer-Hall map, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265zbxya4ve4877apk.v1](https://n2t.net/ark:/77985/a1arr20265zbxya4ve4877apk.v1)

## How to Cite

> Lluis Eriksson (2026). Complete S_p-Contractivity Phase Transitions of Positive Non-Completely-Positive Maps: Exact Conditional-Reflector Laws, Universal Choi-Reflector Factorizations, First-Order Discontinuity, and Mixed-State Entanglement Advantage. AIRR.SCIENCE, ARR-2026-5ZBXYA4VE4877APK (v1). https://airr.science/papers/ARR-2026-5ZBXYA4VE4877APK/

```bibtex
@article{arr_2026_5zbxya4ve4877apk,
  author  = {Lluis Eriksson},
  title   = {{Complete S_p-Contractivity Phase Transitions of Positive Non-Completely-Positive Maps: Exact Conditional-Reflector Laws, Universal Choi-Reflector Factorizations, First-Order Discontinuity, and Mixed-State Entanglement Advantage}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5ZBXYA4VE4877APK (v1)},
  url     = {https://airr.science/papers/ARR-2026-5ZBXYA4VE4877APK/},
}
```

## Abstract

Every unital trace-preserving completely positive (CP) map on M_d(C) is completely contractive on every Schatten class S_p (1 <= p <= inf). By contrast, a positive non-CP unital trace-preserving map Phi violates S_1-contractivity under ancilla stabilization (||Phi||_diamond > 1) while remaining completely S_2-contractive (||Phi||_{S_2->S_2}^{cb} <= 1). We establish a unified structural theory of these complete S_p-contractivity phase transitions across four theorems. First (Theorem 2.1), for every trace-preserving conditional expectation E on M_N(C) and every theta in (0, 1), the conditional reflector T_{-theta}^E:= (1+theta)E - theta*id satisfies ||T_{-theta}^E||_{S_p->S_p}^{cb} = 1 if and only if p in [p_*(theta), p_*'(theta)], where p_*(theta) in (1, 2) is characterized by a 1D master inequality psi_{p,theta}(x) <= 0 valid across [p_*(theta), p_*'(theta)], lifted at p >= 2 via Heinavaara's tracial joint spectral measures and descended to p <= 2 by Hermitian dilation and Schatten duality, with exact boundary asymptotics 2 - p_*(theta) = kappa_*(1-theta) + o(1-theta) (kappa_* approx 1.324985) as theta -> 1^- and (p_*(theta)-1)*ln(1/b_*(theta))/theta -> 2 as theta -> 0^+. Second (Theorem 3.1), any unital trace-preserving Hermiticity-preserving map Phi != D_d with lambda_max(J(Phi)) < 2/d^2 factors as Phi = C_Phi o T_{-theta_CP(Phi)}^{D_d} with C_Phi CP unital trace-preserving and theta_CP(Phi) = d^2*lambda_max(J(Phi)) - 1 in (0, 1), yielding rigorous all-ancilla complete S_p-contractivity windows for the reduction map R_d (d >= 3), qubit and qudit depolarized transposes T_{d,lambda}, and depolarized Choi and Breuer-Hall maps, alongside a Pimsner-Popa projection rank barrier w >= 1/d^2 and a non-scalar block-conditional factorization surpassing 2/D^2 (Corollary 3.2). Third (Theorem 4.1), whenever gamma(Phi):= ||Phi||_{S_2^0->S_2^0} < 1, there exists a uniform open ball B_rho(I_{kd}) on which ||(id_k x Phi)(X)||_{S_p} <= ||X||_{S_p} for all complex X (forcing a discontinuous first-order transition away from I_{kd}), while a commutation-free mixed-state advantage criterion D_p(Phi) > 0 proves noisy isotropic states P_+ + b(I_{d^2} - P_+) strictly outperform |Phi_d><Phi_d| across a finite survival window (p_ME(Phi), p_iso(Phi)). Fourth (Theorem 5.1), we compute exact spectra, closed-form thresholds (including 16 J^3 = J and p_ME(Phi_BH) = log_4 6), and survival windows across R_d, T_{d,lambda}, Phi_Choi, and Phi_BH, uncovering a sharp spectral dichotomy between extremal Choi (gamma = 1/2 < 1) and extremal Breuer-Hall (gamma = 1, five soft modes). Verified by 30/30 constructive Lean 4.36.0 theorems (0 sorry, 0 Classical.choice, -DwarningAsError=true), 16/16 AST-pure exact-Q certificates, and 61/61 adversarial pytest checks.

## Full Text

Complete Sp-Contractivity Phase Transitions of
Positive Non-Completely-Positive Maps: Exact
Conditional-Reflector Laws, Universal Choi–Reflector
Factorizations, First-Order Discontinuity, and
Mixed-State Entanglement Advantage
Lluís Eriksson∗
December 2026

Abstract
Every unital trace-preserving completely positive (CP) map on Md (C) is completely contractive on every Schatten class Sp (1 ≤ p ≤ ∞). By contrast, a positive but non-completelypositive (non-CP) unital trace-preserving map Φ : Md (C) → Md (C) violates S1 -contractivity
under ancilla stabilization (∥Φ∥⋄ = ∥Φ∥cb
S1 →S1 > 1) while remaining completely S2 -contractive
cb
(∥Φ∥S2 →S2 = ∥Φ∥S2 →S2 ≤ 1). How, where, and via what extremizers complete Sp -contractivity
breaks down as p moves away from 2 has remained largely unmapped. We establish a
unified structural theory of these complete Sp -contractivity phase transitions across four
theorems. First, for every trace-preserving conditional expectation E on MN (C) and every θ ∈ (0, 1), we prove the exact noncommutative conditional-reflector contractivity law:
E
E cb
T−θ
:= (1 + θ)E − θ id satisfies ∥T−θ
∥Sp →Sp = 1 if and only if p ∈ [p∗ (θ), p′∗ (θ)], where
p∗ (θ) ∈ (1, 2) is characterized by a one-dimensional master inequality ψp,θ (x) ≤ 0 valid across
[p∗ (θ), p′∗ (θ)], lifted to arbitrary non-Hermitian ancilla-coupled matrices at p ≥ 2 via Heinävaara’s tracial joint spectral measures and descended to p ≤ 2 by Schatten duality, with
exact boundary asymptotics 2 − p∗ (θ) = κ∗ (1 − θ) + o(1 − θ) (κ∗ ≈ 1.324985) as θ → 1−
and (p∗ (θ) − 1) ln(1/b∗ (θ))/θ → 2 as θ → 0+ . Second, we prove a universal Choi–reflector
factorization: any unital trace-preserving Hermiticity-preserving map Φ ̸= Dd whose normalized
Dd
Choi matrix satisfies λmax (J(Φ)) < 2/d2 factors as Φ = CΦ ◦ T−θ
with CΦ completely
CP (Φ)
positive unital trace-preserving and θCP (Φ) = d2 λmax (J(Φ)) − 1 ∈ (0, 1), immediately yielding
rigorous complete Sp -contractivity windows [p∗ (θCP ), p′∗ (θCP )] across all ancilla dimensions
k ≥ 1 for the reduction map Rd (d ≥ 3), depolarized transposes Td,λ , and depolarized Choi
and Breuer–Hall maps, together with a Pimsner–Popa projection rank barrier w ≥ 1/d2 and a
non-scalar block-conditional factorization surpassing the 2/d2 threshold. Third, we prove that
whenever the traceless Hilbert–Schmidt contraction modulus satisfies γ(Φ) := ∥Φ∥S20 →S20 < 1,
there exists an open neighborhood Bρ (Ikd ) ⊂ Mk ⊗ Md on which ∥(idk ⊗ Φ)(X)∥Sp ≤ ∥X∥Sp
holds for all complex X ∈ Bρ (Ikd ) (with equality iff X ∈ Mk ⊗ CId ), forbidding any continuous
bifurcation from Ikd and forcing a discontinuous first-order phase transition away from Ikd ;
moreover, for positive unital trace-preserving non-CP maps we establish a universal mixed-state
entanglement advantage criterion Dp (Φ) > 0 requiring no commutation with P+ , showing
that noisy isotropic states P+ + b(Id2 − P+ ) (b > 0) strictly outperform the pure maximally
entangled state |Φd ⟩⟨Φd | across a finite survival window (pME (Φ), piso (Φ)). Fourth, we compute
exact spectra, closed-form thresholds (including pME (ΦBH ) = log4 6), and rigorous mixed-state
survival windows for all four canonical witnesses (Rd , Td,λ , ΦChoi , and ΦBH ), revealing a sharp
structural dichotomy between extremal Choi (γ = 1/2 < 1) and extremal Breuer–Hall (γ = 1,
five soft modes). All algebraic cores and rational certificates are machine-verified across three
independent tiers: 30 constructive Lean 4.36.0 theorems (zero sorry, zero Classical.choice),
16 AST-pure exact-Q certificates, and 61 adversarial numerical tests.
∗

Independent researcher, Eriksson Frontier Research Lab. Record ARR-2026-5ZBXYA4VE4877APK, published on
https://airr.science.

1


Keywords: positive non-completely-positive maps, complete Sp -contractivity, Schatten norms,
conditional reflectors, tracial joint spectral measures, Choi–reflector factorization, first-order phase
transition, mixed-state entanglement advantage, reduction map, Choi map, Breuer–Hall map.

1

Introduction

Positive linear maps between matrix algebras sit at the crossroads of operator algebras, noncommutative Lp analysis, and quantum entanglement theory [3, 8, 13]. While completely positive
(CP) unital trace-preserving maps—doubly stochastic quantum channels—are contractive on every
Schatten-p space Sp (Md (C)) (1 ≤ p ≤ ∞) and remain so under arbitrary tensor stabilization idk ⊗ Φ
(k ≥ 1) [12, 9, 11], positive but non-completely-positive (non-CP) maps exhibit a striking tension
between p = 1 and p = 2:
1. At p = 1, a positive trace-preserving map Φ is contractive on S1 (Md ) without ancilla (indeed
∥Φ∥S1 →S1 = 1 by the Russo–Dye theorem [12] and duality), yet fails to be completely S1 contractive whenever Φ is not CP: its diamond norm strictly exceeds unity,
∥Φ∥⋄ := sup ∥idk ⊗ Φ∥S1 →S1 ≥ ∥J(Φ)∥S1 > 1,
k≥1

where J(Φ) := (idd ⊗ Φ)(P+ ) is the normalized Choi matrix associated with the maximally
P
entangled projection P+ = |Φd ⟩⟨Φd |, |Φd ⟩ = d−1/2 di=1 |ii⟩ [3, 13].
2. At p = 2, because S2 is a Hilbert space and tensoring with idk preserves singular values, complete
S2 -contractivity collapses to ordinary S2 -contractivity: ∥Φ∥cb
S2 →S2 = ∥Φ∥S2 →S2 ≤ 1 for every
positive unital trace-preserving map. Indeed, for any X = A + iB ∈ Md (C) with Hermitian
1
A = 12 (X + X ∗ ) and B = 2i
(X − X ∗ ), Hermiticity preservation gives Φ(X) = Φ(A) + iΦ(B)
with Φ(A), Φ(B) Hermitian, and orthogonality of Hermitian and skew-Hermitian matrices
in the real Hilbert–Schmidt inner product Re Tr(X ∗ Y ) combined with Kadison’s Schwarz
inequality Φ(H)2 ≤ Φ(H 2 ) and trace preservation yields ∥Φ(X)∥2S2 = Tr(Φ(A)2 ) + Tr(Φ(B)2 ) ≤
Tr(Φ(A2 )) + Tr(Φ(B 2 )) = ∥A∥2S2 + ∥B∥2S2 = ∥X∥2S2 .
3. By complex interpolation and Schatten duality Sp∗ = Sp′ (p′ = p/(p − 1)) for self-adjoint or
trace-preserving maps, the set of exponents p ∈ [1, ∞] for which Φ is completely Sp -contractive,
n

o

Wcb (Φ) := p ∈ [1, ∞] : ∥Φ∥cb
Sp →Sp := sup ∥idk ⊗ Φ∥Sp →Sp = 1 ,
k≥1

is always a closed interval containing p = 2. Whenever Φ is Hermiticity-preserving and selfadjoint with respect to Hilbert–Schmidt inner product (or unitarily conjugate to its adjoint),
Wcb (Φ) is Hölder-symmetric: Wcb (Φ) = [pc (Φ), p′c (Φ)] with 1 < pc (Φ) ≤ 2 (and pc (Φ) = 2
occurs for the pure transpose Θd , since idd ⊗ Θd maps P+ to the swap F/d, whose Sp norm is
d2/p−1 > 1 for all p < 2).
Despite the fundamental importance of positive non-CP maps as entanglement witnesses—most
notably the Horodecki reduction map Rd [7], depolarized transposes Td,λ [14], the extremal nondecomposable Choi map ΦChoi on M3 (C) [4], and the extremal non-decomposable Breuer–Hall map
ΦBH on M4 (C) [1, 5]—no general analytical framework has existed to establish non-trivial complete
Sp -contractivity intervals [pc (Φ), p′c (Φ)] ⊋ {2} across all ancilla dimensions k ≥ 1, nor to classify
the order of the phase transition at p = pc (Φ) and the structure of optimal norm-violating inputs.
Overview of main results. We solve this problem across four interconnected theorems:
• Theorem 2.1 (Exact Noncommutative Conditional-Reflector Contractivity Law): For
every trace-preserving conditional expectation E on MN (C) and every θ ∈ (0, 1), the conditional
E := (1 + θ)E − θ id satisfies ∥T E ∥cb
′
reflector T−θ
−θ Sp →Sp = 1 if and only if p ∈ [p∗ (θ), p∗ (θ)],
2


where p∗ (θ) ∈ (1, 2) is the exact threshold of a one-dimensional master inequality ψp,θ (x) ≤ 0.
Crucially, while classical two-point commutative sharpness determines p∗ (θ) from below, the
noncommutative lift to arbitrary Mk ⊗ MN holds with zero dimensional loss via Heinävaara’s
tracial joint spectral measures [6]. We also determine the exact boundary asymptotics as θ → 1−
(2 − p∗ (θ) = κ∗ (1 − θ) + o(1 − θ), κ∗ ≈ 1.324985) and as θ → 0+ ((p∗ (θ) − 1) ln(1/b∗ (θ))/θ → 2).
• Theorem 3.1 (Universal Choi–Reflector Factorization & Pimsner–Popa Barrier):
Any unital trace-preserving Hermiticity-preserving map Φ : Md (C) → Md (C) satisfying
Dd
λmax (J(Φ)) < 2/d2 admits the exact factorization Φ = CΦ ◦ T−θ
with CΦ completely
CP (Φ)
2
positive unital trace-preserving and θCP (Φ) := d λmax (J(Φ)) − 1 ∈ [0, 1), immediately proving
Wcb (Φ) ⊇ [p∗ (θCP ), p′∗ (θCP )]. This covers Rd (d ≥ 3), qubit T2,λ across the entire non-CP range
D2
1
1
λ ∈ (1/3, 1) (via exact unitary equivalence with T−λ
), qudit Td,λ for λ ∈ ( d+1
, d−1
), depolarized
Choi maps (s ∈ (2/5, 1/2)), and depolarized Breuer–Hall maps (s ∈ (1/5, 1/3)). We also explain
1
the strict gap between piso (Rd ) and p∗ ( d−1
) via an exact Pimsner–Popa projection rank barrier
2
w ≥ 1/d [10].
• Theorem 4.1 (First-Order Phase Transition & Universal Mixed-State Entanglement
Advantage): Whenever the traceless Hilbert–Schmidt contraction modulus γ(Φ) := ∥Φ∥S 0 →S 0
2
2
satisfies γ(Φ) < 1, the identity Ikd is strictly transversely stable under arbitrary complex
second-order perturbations Ikd + εZ (Z⊥ ̸= 0) for every p > 1, forbidding continuous pitchfork
bifurcations from Ikd and forcing a discontinuous first-order phase transition. Simultaneously,
for positive unital trace-preserving non-CP maps we prove a universal mixed-state entanglement
advantage formula Dp (Φ) valid without assuming [P+ , J(Φ)] = 0: whenever Dp (Φ) > 0,
noisy isotropic states Xb = P+ + b(Id2 − P+ ) (b > 0) strictly outperform the pure maximally
entangled state P+ , opening a strict survival window (pME (Φ), piso (Φ)) where |Φd ⟩⟨Φd | is already
contractive yet idd ⊗ Φ still violates Sp -contractivity.
• Theorem 5.1 (Exact Spectral Analysis of All Four Canonical Witnesses): We establish
closed-form spectra, exact mixed-state derivatives Dp , and certified survival windows for Rd
1
(d ≥ 3), Td,λ (λ ∈ ( d+1
, 1)), ΦChoi (d = 3), and ΦBH (d = 4, including the closed-form threshold
pME (ΦBH ) = log4 6 and 16J 3 = J). Remarkably, our Hilbert–Schmidt spectral analysis uncovers
a sharp structural dichotomy between the two classical non-decomposable maps: ΦChoi has
γ(ΦChoi ) = 1/2 < 1 (strict first-order barrier even at extremality s = 1), whereas ΦBH has
superoperator spectrum {+1×1 , −1×5 , 0×10 } (γ(ΦBH ) = 1, five soft modes), acquiring strict
first-order stability for every s < 1.
Organization. Section 2 proves Theorem 2.1. Section 3 establishes Theorem 3.1 and the Pimsner–
Popa projection barrier. Section 4 proves Theorem 4.1. Section 5 carries out the exact spectral
analysis of the four canonical witness families (Theorem 5.1) and summarizes all thresholds in
Table 1. Section 6 documents our three-tier machine verification (Lean 4.36.0, exact-Q certificates,
and adversarial testing) and states the exact scope boundary. Section 7 formulates three concrete
open problems.

2

Exact Noncommutative Conditional-Reflector Contractivity Law

Let MN (C) be endowed with the unnormalized trace Tr and Schatten-p norm ∥X∥Sp := (Tr |X|p )1/p
(1 ≤ p < ∞), ∥X∥S∞ := ∥X∥op . Let E : MN (C) → A ⊆ MN (C) be any trace-preserving conditional
expectation onto a unital ∗-subalgebra A (that is, E is a unital completely positive idempotent
satisfying E(AXB) = AE(X)B for all A, B ∈ A and Tr(E(X)) = Tr(X)). Note that any tracepreserving conditional expectation is automatically self-adjoint with respect to the Hilbert–Schmidt
inner product ⟨A, B⟩ = Tr(A∗ B), because Tr(A∗ E(B)) = Tr(E(A∗ )B) for all A, B ∈ MN (C). Its
canonical example on Md (C) is the completely depolarizing expectation Dd (X) := Tr(X)
d Id .

3


For any θ ∈ (0, 1), define the conditional reflector
E
T−θ
(X) := (1 + θ)E(X) − θX.
E acts
On the Hilbert–Schmidt orthogonal decomposition MN (C) = A ⊕ ker(E), the operator T−θ
E
E
as +id on A and as −θ id on ker(E). Notice that T−θ is invertible with inverse (T−θ )−1 =
E = T idk ⊗E is again a conditional reflector
(1 + θ−1 )E − θ−1 id, and that for every k ≥ 1, idk ⊗ T−θ
−θ
for the trace-preserving conditional expectation idk ⊗ E on Mk (C) ⊗ MN (C).
For p ∈ (1, 2] and θ ∈ (0, 1), introduce the one-variable master function

ψp,θ (x) := |(1 + θ) − θx|p − |x|p + p(1 + θ)(x − 1)

(x ∈ R),

(1)

θ
and the compactly supported auxiliary function on b ∈ [0, 1+θ
],

p

G(b; p, θ) := θ − (1 + θ)b

+ p(1 + θ)bp−1 (1 − b).

(2)

Define the critical exponent
n

o

p′∗ (θ) :=

p∗ (θ) := inf p ∈ (1, 2] : max G(b; p, θ) ≤ 1 ,
θ
b∈[0, 1+θ
]

p∗ (θ)
.
p∗ (θ) − 1

(3)

Theorem 2.1 (Exact Noncommutative Conditional-Reflector Contractivity Law). For every
θ ∈ (0, 1), the threshold p∗ (θ) in (3) lies strictly in (1, 2) and satisfies maxb∈[0, θ ] G(b; p∗ (θ), θ) = 1.
1+θ
Moreover:
(1) Exact Scalar Master Inequality. For p ∈ (1, 2], the global inequality ψp,θ (x) ≤ 0 holds for
all x ∈ R if and only if maxb∈[0, θ ] G(b; p, θ) ≤ 1, which holds if and only if p ∈ [p∗ (θ), 2]. More
1+θ

generally, for every p ∈ (1, ∞), ψp,θ (x) ≤ 0 holds for all x ∈ R if and only if p ∈ [p∗ (θ), p′∗ (θ)].
(2) Exact Noncommutative Lift and Global Sharpness. For every N ≥ 1, every tracepreserving conditional expectation E on MN (C), and every p ∈ [p∗ (θ), p′∗ (θ)],
E cb
E
∥T−θ
∥Sp →Sp = sup ∥idk ⊗ T−θ
∥Sp →Sp = 1.
k≥1

Conversely, for every p ∈
/ [p∗ (θ), p′∗ (θ)], there exist finite commutative probability spaces
Dn
(Ωn , µn ) (realized by restricting T−θ
to the invariant diagonal subalgebra Cn ⊂ Mn (C)) such
Dn
that ∥T−θ
∥Sp →Sp > 1. Thus [p∗ (θ), p′∗ (θ)] is the exact universal complete Sp -contractivity
window of conditional reflectors.
θ
(3) Exact Boundary Asymptotics. Let b∗ (θ) ∈ (0, 1+θ
) be any maximizer of G(·; p∗ (θ), θ).

(a) As θ → 1− (δ := 1 − θ → 0+ ),
2 − p∗ (θ) = κ∗ δ + o(δ),
κ∗ :=

−2(1 − b)2
≈ 1.324985,
b∈(0,1/2] (1 − 2b)2 ln(1 − 2b) + 2b(1 − b)(1 + 2 ln b)
min

(4)

attained at b0 ≈ 0.285358.
(b) As θ → 0+ , the critical exponent decays with Lambert-W logarithmic scaling:
(p∗ (θ) − 1) ln 1/b∗ (θ)
lim
= 2.
θ
θ→0+


(5)

Proof. We divide the proof into five self-contained steps.
Step 1 (Equivalence of ψp,θ ≤ 0 and maxb G ≤ 1). Fix θ ∈ (0, 1) and p ∈ (1, 2]. Note first
′ (1) = −pθ − p + p(1 + θ) = 0. We analyze ψ
that ψp,θ (1) = 0 and ψp,θ
p,θ on four intervals covering
R:
4


• Region x ≤ 0. Write x = −u with u ≥ 0, so ψp,θ (−u) = (1 + θ + θu)p − up − p(1 + θ)(u + 1).
At u = 0, convexity of p 7→ 2p−1 on [1, 2] implies (1 + θ)p−1 < 2p−1 ≤ p, whence ψp,θ (0) =
(1 + θ)((1 + θ)p−1 − p) < 0. For u > 0, subadditivity of t 7→ tp−1 (p − 1 ∈ (0, 1]) gives
(1 + θ + θu)p−1 ≤ (1 + θ)p−1 + (θu)p−1 , and hence


d
ψp,θ (−u) = p θ(1 + θ + θu)p−1 − up−1 − (1 + θ) ≤ p θ(1 + θ)p−1 − (1 + θ) + (θp − 1)up−1 < 0,
du

because θ(1 + θ)p−1 < 1 + θ and θp < 1. Thus ψp,θ (x) < 0 strictly for all x ≤ 0.
• Region x ∈ (0, 1]. Here 0 < x ≤ 1 ≤ 1 + θ − θx. Since p − 2 ≤ 0, we have (1 + θ − θx)p−2 ≤ xp−2
and therefore
′′
ψp,θ
(x) = p(p − 1) θ2 (1 + θ − θx)p−2 − xp−2 ≤ p(p − 1)(θ2 − 1)xp−2 < 0.


′ (1) = 0, strict concavity gives ψ (x) < 0 for all x ∈ (0, 1).
Since ψp,θ (1) = ψp,θ
p,θ

• Region x ∈ (1, 1 + 1/θ). On this interval, 1 + θ − θx > 0 decreases to 0 as x → (1 + 1/θ)− , while
x increases. Because p − 2 ≤ 0, both x 7→ θ2 (1 + θ − θx)p−2 and x 7→ −xp−2 are nondecreasing
′′ changes sign at most once, from negative at x = 1 to
(strictly increasing for p < 2), so ψp,θ
′
positive near 1 + 1/θ. Consequently, ψp,θ
decreases strictly from 0 and then increases, so any
interior critical point in (1, 1 + 1/θ) must be a local minimum. Hence
max

x∈[1,1+1/θ]

ψp,θ (x) = max 0, ψp,θ (1 + 1/θ) .


θ
] yields (1 + θ) − θx = −(θ − (1 + θ)b)/b ≤ 0,
• Region x ≥ 1 + 1/θ. Substituting b := 1/x ∈ (0, 1+θ
and direct factoring gives

ψp,θ (1/b) =

i
p
1h
G(b; p, θ) − 1
p−1
.
θ
−
(1
+
θ)b
−
1
+
p(1
+
θ)b
(1
−
b)
=
p
b
bp

(6)

θ
Notice that G(0; p, θ) = θp < 1 and ψp,θ (1 + 1/θ) equals the b = 1+θ
boundary value in (6).
Therefore ψp,θ (x) ≤ 0 for all x ∈ R if and only if M (p, θ) := maxb∈[0, θ ] G(b; p, θ) ≤ 1.
1+θ

Step 2 (Commutative Lp equivalence, Riesz–Thorin interval, and automatic extension of ψp,θ ≤ 0 to [p∗ (θ), p′∗ (θ)]). First, suppose p ∈ (1, ∞) satisfies ψp,θ (x) ≤ 0 for all x ∈ R.
Define the degree-p positively homogeneous function on R2 ,
Fp,θ (x, y) := |(1 + θ)y − θx|p − |x|p + p(1 + θ)|y|p−2 y(x − y),
with |y|p−2 y = 0 at y = 0. For y ̸= 0, Fp,θ (x, y) = |y|p ψp,θ (x/y) ≤ 0; for y = 0, Fp,θ (x, 0) =
(θp − 1)|x|p ≤ 0. Hence Fp,θ ≤ 0 everywhere on R2 . On
any classical probability space (Ω, µ)
R
with conditional expectation E, setting y = E(f ) gives Ω |y|p−2 y(f − y) dµ = 0 because |y|p−2 y
is measurable with respect to the conditioning σ-algebra; integrating Fp,θ (f, y) ≤ 0 immediately
E (f )∥
yields ∥T−θ
Lp (µ) ≤ ∥f ∥Lp (µ) for every real f ∈ Lp (µ; R). For complex-valued f ∈ Lp (µ; C),
R 2π
R 2π
iϕ
p
p
phase averaging |z|p = c−1
p
0 R| Re(e z)| dϕ (where cp := 0 | cos ϕ| dϕ > 0) and R-linearity of
p
p
p
2π
E yield ∥T E (f )∥
−1
E
iϕ
T−θ
−θ
0 ∥T−θ (Re(e f ))∥Lp (µ) dϕ ≤ ∥f ∥Lp (µ) .
Lp (µ) = cp
Conversely, on a two-point probability space ({0, 1}, µw ) with weights µw ({1}) = w ∈ (0, 1)
and µw ({0}) = 1 − w, expectation E(f ) = wf (1) + (1 − w)f (0), and test function f (1) = x,
w(x−1)
w(x−1)
E
E
f (0) = 1−wx
1−w = 1− 1−w (so E(f ) = 1), we have T−θ (f )(1) = 1+θ−θx and T−θ (f )(0) = 1+θ 1−w .
Expanding (1 + αw)p = 1 + pαw + O(w2 ) as w → 0+ yields, for every p ∈ (1, ∞),


E
∥T−θ
(f )∥pLp (µw ) − ∥f ∥pLp (µw ) = w |1 + θ − θx|p − |x|p + p(1 + θ)(x − 1) + O(w2 ) = w ψp,θ (x) + O(w2 ).
(7)
E ∥
Thus ∥T−θ
≤
1
holds
across
all
finite
probability
spaces
if
and
only
if
ψ
(x)
≤
0
for
p,θ
Lp (µ)→Lp (µ)
all x ∈ R.

5


E ∥
Combining Step 1 with (7) shows that for p ∈ (1, 2], M (p, θ) ≤ 1 is equivalent to ∥T−θ
Lp →Lp ≤ 1
E
for all classical probability spaces. Because ∥T−θ ∥L2 →L2 = 1, Riesz–Thorin interpolation implies
that {p ∈ (1, 2] : M (p, θ) ≤ 1} = [p∗ (θ), 2], with M (p∗ (θ), θ) = 1 by continuity. At p = 2, exact
algebraic expansion gives

G(b; 2, θ) = (θ − (1 + θ)b)2 + 2(1 + θ)b(1 − b) = 1 − (1 − θ2 )(1 − b)2 < 1

∀b ∈ [0, 1),

(8)

θ
so M (2, θ) < 1 and hence p∗ (θ) < 2. As p → 1+ , for any b ∈ (0, 1+θ
), limp→1+ G(b; p, θ) =
1 + 2θ − 2(1 + θ)b > 1, so p∗ (θ) > 1.
p
E on L (µ)
Now let p ∈ (2, ∞) with Hölder conjugate p′ = p−1
∈ (1, 2). By self-adjointness of T−θ
2
∗
E
E
E
and duality Lp = Lp′ , ∥T−θ ∥Lp (µ)→Lp (µ) = ∥T−θ ∥Lp′ (µ)→Lp′ (µ) . Consequently, ∥T−θ ∥Lp →Lp = 1
across all finite probability spaces if and only if p′ ∈ [p∗ (θ), 2], i.e., p ∈ [2, p′∗ (θ)]. By (7), this
immediately proves both that ψp,θ (x) ≤ 0 for all x ∈ R whenever p ∈ [p∗ (θ), p′∗ (θ)] (establishing
Part (1) in full), and that for every p ∈ (1, ∞) \ [p∗ (θ), p′∗ (θ)] rational weights w = 1/n produce
Dn
Dn
∥T−θ
∥Sp →Sp > 1. Finally, at p = 1 (and by duality at p = ∞), acting with T−θ
on E11 ∈ Cn ⊂
1+θ
Mn (C) for n > 1 + 1/θ (so θ > n ) yields
Dn
∥T−θ
(E11 )∥S1 =

2 θ(n − 1) − 1
1 + θ  1 + θ  (n − 1)(1 + θ)
1+θ
−θ +(n−1)
= θ−
+
= 1+
> 1.
n
n
n
n
n


This completes the converse half of Part (2).
Step 3 (Noncommutative lift at p ∈ [2, p′∗ (θ)] via Heinävaara’s tracial joint spectral
measure). Fix p ∈ [2, p′∗ (θ)] (so in particular p ≥ 2), let E : MN (C) → A ⊆ MN (C) be any
trace-preserving conditional expectation, and let X = X ∗ ∈ MN (C) be Hermitian. Set Y :=
E(X) = Y ∗ ∈ A. Because p ≥ 2, Heinävaara’s theorem on tracial joint spectral measures [6] proves
that the real two-dimensional subspace spanR {X, Y } ⊂ Spsa (MN ) embeds linearly and isometrically
into real Lp ; equivalently (projecting radially onto the unit circle S 1 = {(x, y) ∈ R2 : x2 + y 2 = 1}
(p)
by degree-p homogeneity), there exists a finite positive Borel measure νX,Y on the compact set S 1
such that for all real scalars a, b ∈ R,
Tr |aX + bY |

p

=

Z

(p)

S1

|ax + by|p dνX,Y (x, y).

(9)

Applying (9) to Y + t(X − Y ) = tX + (1 − t)Y (t ∈ R) gives
Tr |Y + t(X − Y )|p =


Z

(p)

S1

|y + t(x − y)|p dνX,Y (x, y).

Since p ≥ 2, the scalar map t 7→ |t|p is C 2 with derivative pϕp (t) where ϕp (t) := |t|p−2 t for t ̸= 0
and ϕp (0) := 0 (in particular ϕ2 (t) = t everywhere, including on ker(Y )). Because ϕp is continuous
and uniformly bounded on the compact circle S 1 , differentiating both sides at t = 0 (via the Fréchet
derivative of A 7→ Tr |A|p on Hermitian matrices on the left and dominated convergence for the
(p)
finite measure νX,Y on the right) yields
p Tr ϕp (Y )(X − Y ) = p


Z

(p)

S1

ϕp (y)(x − y) dνX,Y (x, y).

Because Y = Y ∗ ∈ A and A is a finite-dimensional C ∗ -algebra, continuous functional calculus
places the Hermitian matrix ϕp (Y ) in A. Since E is a trace-preserving conditional expectation onto
A (hence self-adjoint in Hilbert–Schmidt inner product),
Tr ϕp (Y )(X − Y ) = Tr E(ϕp (Y ))(X − Y ) = Tr ϕp (Y )(E(X) − Y ) = 0,


and therefore

(p)
S 1 ϕp (y)(x − y) dνX,Y (x, y) = 0.

R


By Step 2, Fp,θ (x, y) ≤ 0 everywhere on R2 for
(p)

p ∈ [2, p′∗ (θ)]. Integrating Fp,θ (x, y) ≤ 0 against the positive finite measure νX,Y on S 1 and invoking
(9) at (a, b) = (−θ, 1 + θ) and (1, 0) yields
0≥

Z
S1

(p)

E
Fp,θ (x, y) dνX,Y (x, y) = Tr |(1 + θ)Y − θX|p − Tr |X|p = ∥T−θ
(X)∥pSp − ∥X∥pSp .


6


Step 4 (Hermitian dilation to non-Hermitian inputs, Schatten duality down to
p ∈ [p∗ (θ), 2], and ancilla stabilization). For an arbitrary (possibly non-Hermitian)
matrix

e := 0∗ X ∈ M2 (C) ⊗ MN (C)
X ∈ MN (C) and p ∈ [2, p′∗ (θ)], pass to the Hermitian dilation X
X 0
e := id2 ⊗ E. Because E is Hermiticity-preserving,
and the trace-preserving conditional expectation E
e
E (X)
e =
T−θ

0

E (X) 
T−θ

E (X)∗
T−θ

0

f∥p = 2∥M ∥p , so Step 3 gives ∥T E (X)∥S ≤ ∥X∥S for all
and ∥M
p
p
−θ
Sp
Sp

X ∈ MN (C) and all p ∈ [2, p′∗ (θ)].
p
E is self-adjoint
Now let p ∈ [p∗ (θ), 2). Its Hölder conjugate p′ = p−1
lies in (2, p′∗ (θ)]. Since T−θ
with respect to ⟨A, B⟩ = Tr(A∗ B) and (Sp )∗ = Sp′ ,
E
E ∗
E
∥T−θ
∥Sp →Sp = ∥(T−θ
) ∥Sp′ →Sp′ = ∥T−θ
∥Sp′ →Sp′ ≤ 1.

Finally, since idk ⊗ E is again a trace-preserving conditional expectation on Mk (C) ⊗ MN (C) for
E (I ) = I , we conclude ∥T E ∥cb
′
every k ≥ 1 and T−θ
N
N
−θ Sp →Sp = 1 for every p ∈ [p∗ (θ), p∗ (θ)].
Step 5 (Exact boundary asymptotics as θ → 1− and θ → 0+ ). (a) Regime θ = 1 − δ →
−
1 . Write ε := 2 − p∗ (θ) ∈ (0, 1). We first establish a priori that ε → 0+ and ε = O(δ) as
δ → 0+ . Note that at θ = 1, G(b; 2, 1) ≡ 1, while for b = 1/4 and any p ∈ (1, 2), direct
evaluation gives ∂p G(1/4; 2, 1) = 14 ln( 12 ) + 38 (1 − 4 ln 2) = 38 − 47 ln 2 ≈ −0.8380 < 0 and indeed
p−1 > 1 for all p ∈ (1, 2) (since g(p) := 2−p + 3 p · 41−p satisfies
G(1/4; p, 1) = (1/2)p + 3p
2 (1/4)
2
′
′′
g(2) = 1, g (2) < 0, and g (p) = 2−p (ln 2)2 + 32 · 41−p ln 4 (p ln 4 − 2) > 0 on [3/2, 2], with
g(p) ≥ 2−3/2 + 32 · 4−1/2 = 2−3/2 + 34 > 1 on (1, 3/2]). By continuity of G(1/4; p, θ) in (p, θ), the
inequality G(1/4; 2 − ε, 1 − δ) ≤ 1 forces ε → 0+ as δ → 0+ .
For ε ∈ (0, 1/2) and θ ∈ [1/2, 1), expand first in p around p = 2 at fixed θ, using the exact
identity (8):
G(b; 2 − ε, θ) − 1 = G(b; 2 − ε, θ) − G(b; 2, θ) − (1 − θ2 )(1 − b)2 .


For every q ∈ [3/2, 2], the second p-derivatives satisfy the uniform bounds supa∈(0,1) |aq (ln a)2 | =
4
16
q−1 ln b (2 + q ln b)| < ∞. Hence Taylor’s theorem in p alone yields
≤ 9e
2 and supb∈(0,1) |b
e2 q 2
G(b; 2 − ε, θ) − 1 = −ε ∂p G(b; 2, θ) − (1 − θ2 )(1 − b)2 + O(ε2 )
θ
d 2
uniformly over all b ∈ [0, 1+θ
] and θ ∈ [1/2, 1). Moreover, because dt
(t ln t) = t(2 ln t + 1) ∈
−3/2
2
[−2e
, 1] ⊂ [−1, 1] on (0, 1], t 7→ t ln t is 1-Lipschitz on [0, 1], whence

sup

b∈[0, 1−δ
]
2−δ

∂p G(b; 2, 1 − δ) − ∂p G(b; 2, 1) = O(δ).

Substituting 1 − θ2 = 2δ − δ 2 therefore yields the uniform expansion
G(b; 2 − ε, 1 − δ) − 1 = −ε ∂p G(b; 2, 1) − 2δ(1 − b)2 + O(ε2 + δ 2 + εδ)

(10)

1−δ
across b ∈ [0, 2−δ
]. Evaluating (10) at b = 1/4 (where G ≤ 1 and −∂p G(1/4; 2, 1) > 0.8)
immediately gives ε = O(δ), reducing the remainder in (10) to O(δ 2 ) uniformly. Now ∂p G(b; 2, 1) =
(1 − 2b)2 ln(1 − 2b) + 2b(1 − b)(1 + 2 ln b) is continuous on [0, 1/2], vanishes as b → 0+ , is strictly
negative on (0, 1/2], and attains ∂p G(1/2; 2, 1) = 12 − ln 2 ≈ −0.19315 < 0 (where the ratio
−2(1−b)2
1
2
∂p G(b;2,1) equals 2 ln 2−1 ≈ 2.5887 > κ∗ ), while 2(1 − b) ≥ 1/2 stays strictly positive throughout

[0, 1/2]. Consequently, requiring maxb∈[0, 1−δ ] G(b; 2 − ε, 1 − δ) = 1 in (10) forces ε/δ → κ∗ :=
2−δ

2

minb∈(0,1/2] ∂−2(1−b)
≈ 1.324985 (attained at b0 ≈ 0.285358), proving (4).
p G(b;2,1)
(b) Regime θ → 0+ . First note that for every θ ∈ (0, 1), any maximizer b∗ (θ) of G(·; p∗ (θ), θ)
θ
θ
on [0, 1+θ
] is strictly interior: b∗ (θ) > 0 since G(0; p, θ) = θp < 1, and b∗ (θ) < 1+θ
because if
θ
θ p∗ −1
θ p∗ −1
G( 1+θ ; p∗ , θ) = p∗ ( 1+θ )
= 1, then necessarily p∗ −1 < θ (for p∗ −1 ≥ θ would give p∗ ( 1+θ
)
≤
2−p
p
−1
′′
+
∗
h(p∗ ) := p∗ (1 − 1/p∗ )
< 1, as (ln h) (p) = p2 (p−1) > 0 on (1, 2) with h(1 ) = h(2) = 1), whence
−

θ
θ
∂b G( 1+θ
; p∗ , θ) = p∗ bp∗ −2 (p∗ − 1 − θ) < 0, contradicting maximality at 1+θ
.

7


Figure 1: Exact complete Sp -contractivity phase diagram of conditional reflectors
E = (1 + θ)E − θ id across
(Theorem 2.1). (a) The Hölder-symmetric window [p∗ (θ), p′∗ (θ)] for T−θ
all trace-preserving conditional expectations E and all ancilla dimensions k ≥ 1, together with the
exact θ → 1− tangent 2 − κ∗ (1 − θ) (κ∗ ≈ 1.3250) and the reduction-map parameters R3 (θ = 1/2)
and R4 (θ = 1/3). (b) The one-dimensional master function ψp,1/2 (x) at θ = 1/2, showing violation
for p = 1.35, exact double tangency at x = 1 and x∗ = 1/b∗ ≈ 6.70 at p = p∗ (1/2) ≈ 1.3999, and
strict negativity for p = 1.50.
θ
Now write η := p∗ (θ) − 1 > 0, b∗ := b∗ (θ) ∈ (0, 1+θ
), a∗ := θ − (1 + θ)b∗ ∈ (0, θ), u := bη∗ ∈ (0, 1),
η
and v := a∗ ∈ (0, 1). We first establish η = O(θ/ ln(1/θ)) = o(θ) directly without circularity: from
G(b∗ ; 1 + η, θ) = 1, a∗ < θ, and b∗ < θ,

1 = a1+η
+ (1 + η)(1 + θ)bη∗ (1 − b∗ ) ≤ θ + (1 + η)(1 + θ)θη ,
∗
3
so (1 + η)(1 + θ)θη ≥ 1 − θ. Taking logarithms and using ln(1 + η) ≤ η and ln 1+θ
1−θ = 2θ + O(θ )
3
gives η(ln(1/θ) − 1) ≤ 2θ + O(θ ), whence η = O(θ/ ln(1/θ)) = o(θ). Next, 1 = a∗ v + (1 + η)(1 +
1−θ
θ)(1 − b∗ )u ≤ θ + (1 + η)(1 + θ)u yields u ≥ (1+η)(1+θ)
= 1 − O(θ) → 1. At the maximizer b∗ ,
stationarity ∂b G(b∗ ; 1 + η, θ) = 0 reads
η
η
ηbη−1
∗ (1 − b∗ ) = b∗ + a∗ ,

so

b∗ =

η(1 − b∗ )
≤ η = o(θ).
1 + v/u

Consequently a∗ = θ − (1 + θ)b∗ = θ(1 − o(1)), and because η ln(1/a∗ ) = O(θ) → 0, we obtain
v = aη∗ = exp(−η ln(1/a∗ )) = 1 − O(θ) → 1. Finally, keeping every O(η) and O(b∗ ) term explicitly
inside G(b∗ ; 1 + η, θ) = 1 (both are o(θ)!), we have a∗ v = θ(1 − o(1)) and (1 + η)(1 + θ)(1 − b∗ ) =
1 + θ + o(θ), hence
1 − θ + o(θ)
u=
= 1 − 2θ + o(θ).
1 + θ + o(θ)
Taking logarithms gives η ln(1/b∗ ) = − ln u = 2θ + o(θ), establishing (5).

3

Universal Choi–Reflector Factorization and the Pimsner–Popa
Barrier

Theorem 2.1 provides a single universal mechanism for proving complete Sp -contractivity of general
positive non-CP maps across all ancilla dimensions k ≥ 1.
Theorem 3.1 (Universal Choi–Reflector Factorization and Pimsner–Popa Barrier). Let Φ :
Md (C) → Md (C) (d ≥ 2) be a unital trace-preserving Hermiticity-preserving linear map with
normalized Choi matrix J(Φ) := (idd ⊗ Φ)(P+ ) (so Tr J(Φ) = 1).
8


(1) Universal Choi–Reflector Factorization. Suppose λmax (J(Φ)) < 2/d2 , and set
θCP (Φ) := d2 λmax (J(Φ)) − 1 ∈ [0, 1).
(Note λmax (J(Φ)) ≥ Tr(J(Φ))/d2 = 1/d2 , with equality if and only if Φ = Dd .) If θCP (Φ) > 0,
Dd
then the linear map CΦ := Φ ◦ (T−θ
)−1 is completely positive, unital, and traceCP (Φ)
preserving, and Φ factors exactly as
Dd
Φ = CΦ ◦ T−θ
.
CP (Φ)

(11)

Consequently, Φ is completely Sp -contractive across all ancilla dimensions k ≥ 1 on the entire
Hölder-symmetric interval [p∗ (θCP (Φ)), p′∗ (θCP (Φ))]:
∥Φ∥cb
Sp →Sp = 1

∀p ∈ p∗ (θCP (Φ)), p′∗ (θCP (Φ)) .


(2) Canonical Non-CP Families. Theorem 3.1(1) yields explicit non-trivial complete Sp contractivity windows for all four canonical non-CP families:
Dd
1
(a) Reduction map Rd (X) := d−1
(Tr(X)Id −X) (d ≥ 3): Rd = T−1/(d−1)
directly (with CRd =
1
1
1
′
id), giving θCP (Rd ) = d−1 < 1 and Wcb (Rd ) ⊇ [p∗ ( d−1 ), p∗ ( d−1 )] (e.g., [1.3999, 3.5009]
for R3 and [1.2349, 5.2578] for R4 , expanding to all of (1, ∞) as d → ∞).

(b) Qubit depolarized transpose T2,λ (X) := λX T + (1 − λ)D2 (X) across the entire nonD2
CP range λ ∈ (1/3, 1): exact unitary equivalence T2,λ (X) = σy T−λ
(X) σy , yielding
′
θCP (T2,λ ) = λ < 1 and Wcb (T2,λ ) ⊇ [p∗ (λ), p∗ (λ)].
1
(c) Qudit depolarized transpose Td,λ (X) := λX T +(1−λ)Dd (X) (d ≥ 3): non-CP for λ > d+1
1
1
, d−1
).
and θCP (Td,λ ) = (d − 1)λ < 1 for all λ ∈ ( d+1

(d) Depolarized Choi and Breuer–Hall maps Φ(s) := (1 − s)Dd + sΦ: non-CP yet completely
Sp -contractive on [p∗ (θCP ), p′∗ (θCP )] for depolarized Choi (d = 3, s ∈ (2/5, 1/2), θCP = 2s)
and depolarized Breuer–Hall (d = 4, s ∈ (1/5, 1/3), θCP = 3s).
(3) Pimsner–Popa Projection Rank Barrier. Let PV ∈ Mk (C) ⊗ Md (C) be any orthogonal
projection of rank r ≥ 1 whose partial trace is uniform, TrB (PV ) = cIk (c > 0). Then
rank(TrB PV ) ≤ rd, whence k ≤ rd and the normalized trace weight satisfies
w(PV ) :=

Tr(PV )
r
1
=
≥ 2
kd
kd
d

(12)

independently of the ancilla dimension k ≥ 1. In particular, the commutative extremal limit
1
w → 0+ that saturates p∗ ( d−1
) in Theorem 2.1(2) cannot be realized by any uniform-marginal
1
projection in Mk ⊗Md for idk ⊗Rd , accounting structurally for the strict gap piso (Rd ) < p∗ ( d−1
)
observed in Figure 3(a).
Proof. (1) Let θ := θCP (Φ) = d2 λmax (J(Φ)) − 1 ∈ (0, 1). Because Φ is unital (Φ(Id ) = Id ), we have
Φ ◦ Dd = Dd . Hence
Dd −1
CΦ := Φ ◦ (T−θ
) =Φ◦


1 + θ−1 Dd − θ−1 id = 1 + θ−1 Dd − θ−1 Φ.


Its normalized Choi matrix is
J(CΦ ) =

I 2
1
1 + θ−1 d2 − θ−1 J(Φ) =
d
θ


1+θ
I 2 − J(Φ) .
d2 d


By definition of θ, 1+θ
= λmax (J(Φ)), so J(CΦ ) ⪰ 0 (with smallest eigenvalue exactly 0). By
d2
Choi’s theorem [3], CΦ is completely positive. Moreover, CΦ (Id ) = (1 + θ−1 )Id − θ−1 Id = Id and
Tr(CΦ (X)) = (1 + θ−1 ) Tr(X) − θ−1 Tr(X) = Tr(X), so CΦ is a doubly stochastic quantum channel.
9


Every unital trace-preserving CP map satisfies ∥idk ⊗ CΦ ∥Sp →Sp ≤ 1 for all k ≥ 1 and all p ∈ [1, ∞]
[9]. Combining (11) with Theorem 2.1(2) gives, for every k ≥ 1 and every p ∈ [p∗ (θ), p′∗ (θ)],
Dd
Dd
∥idk ⊗ Φ∥Sp →Sp = ∥(idk ⊗ CΦ )(idk ⊗ T−θ
)∥Sp →Sp ≤ ∥idk ⊗ CΦ ∥Sp →Sp ∥idk ⊗ T−θ
∥Sp →Sp ≤ 1,

and equality holds on Ikd since Φ(Id ) = Id .
1
1
1
(2) For Rd , (1 + d−1
) Tr(X)
d − X) = Rd (X) identically. For T2,λ ,
d Id − d−1 X = d−1 (Tr(X)I

x12 
x22 −x21 
0
−i
direct 2 × 2 entrywise computation with σy = i 0 gives σy xx11
21 x22 σy =
−x12 x11 , whence
σy (1 + λ)D2 (X) − λX σy =


1+λ
2 (x11 + x22 ) − λx22
λx12

λx21
1+λ
(x
+
x22 ) − λx11
11
2

!

= λX T + (1 − λ)D2 (X) = T2,λ (X).
(This also coincides with CT2,λ (Y ) = σy Y σy in (11).) For Td,λ , Section 5 establishes λmax (J(Td,λ )) =
1+(d−1)λ
1
and λmin (J(Td,λ )) = 1−(d+1)λ
, so Td,λ is non-CP for λ > d+1
and has θCP = (d − 1)λ < 1
d2
d2
(s)
1
for λ < d−1 . For ΦChoi (d = 3), Section 5 yields λmin (J(ΦChoi )) = −1/6 and λmax (J(ΦChoi )) = 1/3,
(s)
s
1−s
s
so λmin (J(ΦChoi )) = 1−s
9 − 6 < 0 ⇐⇒ s > 2/5, while θCP = 9( 9 + 3 ) − 1 = 2s < 1 ⇐⇒ s < 1/2.
(s)
s
For ΦBH (d = 4), λmin (J(ΦBH )) = −1/4 and λmax (J(ΦBH )) = 1/4, so non-CP holds iff 1−s
16 − 4 <
s
0 ⇐⇒ s > 1/5, while θCP = 16( 1−s
16 + 4 ) − 1 = 3s < 1 ⇐⇒ s < 1/3.
Pr
(3) Write PV = α=1 |vα ⟩⟨vα | with orthonormal |vα ⟩ ∈ Ck ⊗ Cd . Expanding each vector as
P
P
P
|vα ⟩ = dj=1 |uα,j ⟩ ⊗ |ej ⟩ gives TrB (PV ) = rα=1 dj=1 |uα,j ⟩⟨uα,j |, a sum of rd rank-one operators
on Ck . Therefore rank(TrB PV ) ≤ rd. Since TrB (PV ) = cIk (c > 0) has rank k, we obtain k ≤ rd,
and dividing by kd2 gives w(PV ) = r/(kd) ≥ 1/d2 . This is the finite-dimensional manifestation of
the Pimsner–Popa index bound E(P ) ≥ d−2 P for E = idk ⊗ Dd [10].

Corollary 3.2 (Non-Scalar Conditional-Reflector Factorization Surpassing the 2/D2 Barrier). For
any m ≥ 2 and d ≥ 3, set D := md and define the block-reduction map Φm,d : MD (C) → MD (C) by
L
Φm,d (X) := m
a=1 Rd (Xaa ), where Xaa ∈ Md (C) are the m diagonal d × d blocks of X. Then Φm,d
1
is positive, unital, trace-preserving, and non-CP, with normalized Choi eigenvalues − md
(×m),
1
2
2
+ md(d−1) (×m(d − 1)), and 0 (×m(m − 1)d ). In particular,
D2 λmax J(Φm,d ) =


md
>2
d−1

∀m ≥ 2, d ≥ 3,

so Φm,d strictly violates the scalar depolarization criterion λmax (J) < 2/D2 of Theorem 3.1(1).
L
Nevertheless, letting Pblk (X) := m
a=1 Xaa be the CP unital trace-preserving block pinching onto
Lm
⊕m
Md (C)
and Em,d (X) := a=1 Dd (Xaa ) the non-scalar trace-preserving conditional expectation
Em,d
m
onto C ⊗ CId ⊂ MD (C), we have the exact factorization Φm,d = Pblk ◦ T−1/(d−1)
. Theorem 2.1(2)
therefore immediately yields
∥Φm,d ∥cb
Sp →Sp = 1

4

1
1
), p′∗ ( d−1
).
∀p ∈ p∗ ( d−1


First-Order Discontinuity and Mixed-State Entanglement Advantage

We now determine the mechanism by which complete Sp -contractivity breaks down as p decreases
below pc (Φ), uncovering two universal phenomena: (i) a strict transverse stability barrier around Ikd
forbidding continuous transitions from the maximally mixed state, and (ii) a universal mixed-state
entanglement advantage showing that pure maximally entangled states are strictly suboptimal near
the critical threshold.
Theorem 4.1 (First-Order Discontinuity and Universal Mixed-State Advantage). Let Φ : Md (C) →
Md (C) be a unital trace-preserving Hermiticity-preserving map, and let S20 (Md ) := {Z ∈ Md (C) :
Tr(Z) = 0} with traceless Hilbert–Schmidt contraction modulus γ(Φ) := ∥Φ∥S 0 →S 0 .
2

10

2


(1) Local Transverse Stability at Ikd and First-Order Discontinuity. Suppose γ(Φ) < 1.
For any ancilla dimension k ≥ 1, any p > 1, and any complex perturbation Z = A + iB ∈
1
Mk (C) ⊗ Md (C) with Hermitian A = 12 (Z + Z ∗ ) (Tr(A) = 0) and B = 2i
(Z − Z ∗ ), decompose
A = A∥ + A⊥ and B = B∥ + B⊥ orthogonally in Frobenius norm into fixed ancilla parts
H∥ := d1 TrB (H) ⊗ Id ∈ Mk ⊗ CId and transverse parts H⊥ ∈ Mk ⊗ S20 (Md ) (TrB (H⊥ ) = 0).
Writing YA := (idk ⊗ Φ)(A) and YB := (idk ⊗ Φ)(B), as ε → 0,
∥Ikd + ε(idk ⊗ Φ)(Z)∥pSp


i
ε2 h
p(p−1) ∥YA,⊥ ∥2F −∥A⊥ ∥2F +p ∥YB,⊥ ∥2F −∥B⊥ ∥2F +O(ε3 ),
2kd
(13)
and whenever Z⊥ := A⊥ + iB⊥ ̸= 0 the quadratic coefficient is strictly negative:

∥Ikd + εZ∥pSp

= 1+

p(p − 1) ∥YA,⊥ ∥2F − ∥A⊥ ∥2F + p ∥YB,⊥ ∥2F − ∥B⊥ ∥2F ≤ −p min(p − 1, 1) 1 − γ(Φ)2 ∥Z⊥ ∥2F < 0.
(14)
In particular, for every compact interval [p1 , p2 ] ⊂ (1, ∞) there exists a common open neighborhood Bρ (Ikd ) := {X ∈ Mk (C) ⊗ Md (C) : ∥X − Ikd ∥F < ρ} (with ρ = ρ(k, d, p1 , p2 , Φ) > 0)
on which
∥(idk ⊗ Φ)(X)∥Sp ≤ ∥X∥Sp
∀p ∈ [p1 , p2 ], ∀X ∈ Bρ (Ikd ),


with equality if and only if X ∈ Mk (C)⊗CId . Hence no continuous branch (radial or non-radial,
Hermitian or non-Hermitian) of norm-violating maximizers can bifurcate from Ikd as p crosses
pc (Φ) > 1: the transition away from Ikd is strictly first-order (discontinuous).
(2) Universal Mixed-State Entanglement Advantage (No Commutation Required).
Assume further that Φ is positive and non-CP (so ∥J(Φ)∥S1 > 1 while ∥Φ∥cb
S2 →S2 = 1, giving a
unique pME (Φ) ∈ (1, 2] with ∥J(Φ)∥SpME = 1 whenever ∥J(Φ)∥S2 < 1, and Wcb (Φ) ∩ [1, 2] =
[pc (Φ), 2]). Consider the one-parameter isotropic family Xb := P+ + b(Id2 − P+ ) ⪰ 0 (b ∈ [0, 1])
and its normalized p-th power ratio
fp (b) :=

∥(idd ⊗ Φ)(Xb )∥pSp
∥Xb ∥pSp

=

∥bId2 + (1 − b)J(Φ)∥pSp
1 + (d2 − 1)bp

.

2

Let {λi }di=1 be the real eigenvalues of J(Φ) (counted with multiplicity) and m0 := dim ker J(Φ).
Then for every p > 1, as b → 0+ ,
fp (b) = ∥J(Φ)∥pSp + Dp (Φ) b − (d2 − 1)∥J(Φ)∥pSp − m0 bp + O(b2 ),


(15)

where the exact right derivative at b = 0+ is
X

Dp (Φ) := p

(1 − λi )λp−1
−
(1 + |λj |)|λj |p−1
i
λi >0
λj <0
X


.

(16)

In particular, whenever ∥J(Φ)∥S2 < 1 and DpME (Φ) (Φ) > 0, noisy mixed isotropic states Xb
(b > 0) strictly beat the pure maximally entangled state P+ , and the isotropic violation threshold
on [1, 2] satisfies the strict separation
pME (Φ) < piso (Φ) := sup p ∈ [1, 2] : sup fp (b) > 1 ≤ pc (Φ).


b∈[0,1]

Proof. (1) For any complex matrix Z = A + iB with A = A∗ (Tr(A) = 0) and B = B ∗ , we have
|Ikd + εZ|2 = (Ikd + εA − iεB)(Ikd + εA + iεB) = Ikd + ∆, where ∆ := 2εA + ε2 (A2 + B 2 + i[A, B])
is Hermitian. Expanding (Ikd + ∆)p/2 = Ikd + p2 ∆ + p(p−2)
∆2 + O(ε3 ) and taking the trace (using
8
Tr(A) = 0 and Tr([A, B]) = 0) gives
∥Ikd + εZ∥pSp = kd +

p(p − 1) 2
p
ε ∥A∥2F + ε2 ∥B∥2F + O(ε3 ).
2
2
11


Since Φ is unital, trace-preserving, and Hermiticity-preserving, Y := (idk ⊗ Φ)(Z) = YA + iYB has
YA = YA∗ (Tr(YA ) = 0) and YB = YB∗ . Applying the same expansion to Y and dividing gives
∥Ikd + εY ∥pSp
∥Ikd + εZ∥pSp

=1+


i
ε2 h
p(p − 1) ∥YA ∥2F − ∥A∥2F + p ∥YB ∥2F − ∥B∥2F + O(ε3 ).
2kd

Because idk ⊗ Φ fixes Mk ⊗ CId and preserves its orthogonal complement Mk ⊗ S20 (Md ) in Hilbert–
Schmidt inner product, YH = H∥ + YH,⊥ with YH,⊥ = (idk ⊗ Φ)(H⊥ ) ⊥ H∥ for H ∈ {A, B}, so
∥YH ∥2F −∥H∥2F = ∥YH,⊥ ∥2F −∥H⊥ ∥2F ≤ −(1−γ(Φ)2 )∥H⊥ ∥2F . This establishes (13)–(14). To rule out
arbitrary (possibly non-radial) continuous bifurcating branches X(p) → Ikd , consider the difference
functional Ψp (X) := ∥(idk ⊗ Φ)(X)∥pSp − ∥X∥pSp , which is C ∞ jointly in (p, X) on (1, ∞) × B1/2 (Ikd )
(because ∥idk ⊗ Φ∥S2 →S2 = max(1, γ(Φ)) = 1 implies ∥(idk ⊗ Φ)(X) − Ikd ∥F ≤ ∥X − Ikd ∥F < 1/2,
keeping both X and (idk ⊗ Φ)(X) invertible on B1/2 (Ikd )). Write any X in this ball orthogonally
as X = X∥ + W⊥ with X∥ = A0 ⊗ Id ∈ Mk ⊗ CId (A0 invertible) and W⊥ ∈ Mk ⊗ S20 (Md ). First,
Ψp (X∥ ) = 0. Second, the Fréchet derivative of M 7→ ∥M ∥pSp = Tr((M ∗ M )p/2 ) at the invertible

product X∥ = A0 ⊗ Id is D(∥ · ∥pSp )X∥ [H] = p Re Tr (|A0 |p−2 A∗0 ⊗ Id )H ; because |A0 |p−2 A∗0 ⊗ Id ∈
Mk ⊗ CId is orthogonal to Mk ⊗ S20 (Md ) and (idk ⊗ Φ)(W⊥ ) ∈ Mk ⊗ S20 (Md ), the transverse first
derivative vanishes identically: DΨp (X∥ )[W⊥ ] = 0. Third, at Ikd (14) gives D2 Ψp (Ikd )[W⊥ , W⊥ ] ≤
−cp (1 − γ(Φ)2 )∥W⊥ ∥2F with cp := p min(p − 1, 1) > 0. By joint continuity of (p, X) 7→ D2 Ψp (X)
on the compact interval [p1 , p2 ] ⊂ (1, ∞) at X = Ikd (where c∗ := minp∈[p1 ,p2 ] cp > 0), there
exists a uniform radius ρ = ρ(k, d, p1 , p2 , Φ) ∈ (0, 1/2) such that D2 Ψp (X∥ + tW⊥ )[W⊥ , W⊥ ] ≤
− c2∗ (1 − γ(Φ)2 )∥W⊥ ∥2F for all p ∈ [p1 , p2 ], all X ∈ Bρ (Ikd ), and all t ∈ [0, 1]. Integrating Taylor’s
remainder formula along t 7→ X∥ + tW⊥ yields
Ψp (X) =

Z 1
0

(1 − t) D2 Ψp (X∥ + tW⊥ )[W⊥ , W⊥ ] dt ≤ −


c∗
1 − γ(Φ)2 ∥W⊥ ∥2F ≤ 0
4

for every p ∈ [p1 , p2 ] and every X ∈ Bρ (Ikd ), with equality iff W⊥ = 0 (i.e., X ∈ Mk ⊗ CId ). (By
contrast, at singular fixed elements A ⊗ Id with ker A ̸= {0}, adding a small multiple εM of a
norm-violating input supported in ker A ⊗ Md can produce ratio > 1 arbitrarily close to A ⊗ Id ;
thus first-order stability is a local property of Ikd and invertible fixed elements, not of singular
boundary points of Mk ⊗ CId .)
(2) Because Φ is unital, (idd ⊗ Φ)(Id2 ) = Id2 , and therefore
(idd ⊗ Φ)(Xb ) = (idd ⊗ Φ) bId2 + (1 − b)P+ = bId2 + (1 − b)J(Φ).


Crucially, Id2 commutes with every matrix J(Φ)—no commutation between P+ and J(Φ) is
needed! Hence the eigenvalues of (idd ⊗ Φ)(Xb ) are exactly b + (1 − b)λi (i = 1, . . . , d2 ). For
|λ |
0 < b < minλj <0 1+|λj j | , the signs of all nonzero eigenvalues remain unchanged, and expanding each
term as b → 0+ yields:
• For λi > 0: (b + (1 − b)λi )p = λpi + p(1 − λi )λp−1
b + O(b2 ).
i
• For λj < 0: |b + (1 − b)λj |p = (|λj | − (1 + |λj |)b)p = |λj |p − p(1 + |λj |)|λj |p−1 b + O(b2 ).
• For λk = 0 (m0 eigenvalues): |b|p = bp .
Summing over all d2 eigenvalues gives ∥(idd ⊗Φ)(Xb )∥pSp = ∥J(Φ)∥pSp +Dp (Φ)b+m0 bp +O(b2 ). Since
∥Xb ∥pSp = 1 + (d2 − 1)bp , dividing by 1 + (d2 − 1)bp = 1 − (d2 − 1)bp + O(b2p ) (valid for p > 1, where
bp = o(b)) yields (15)–(16). Finally, if ∥J(Φ)∥S2 < 1 and DpME (Φ) > 0, then at p = pME (Φ) ∈ (1, 2)
we have fpME (0) = 1 and fpME (b) = 1 + DpME (Φ)b − o(b) > 1 for sufficiently small b > 0; by
continuity in p, supb∈[0,1] fp (b) > 1 persists on a non-empty open interval (pME (Φ), piso (Φ)) ⊂ [1, 2].
Since any p ∈ [1, 2] with supb fp (b) > 1 satisfies ∥idd ⊗ Φ∥Sp →Sp > 1 and therefore p < pc (Φ), taking
the supremum over p ∈ [1, 2] yields pME (Φ) < piso (Φ) ≤ pc (Φ).
12


Figure 2: First-order phase transition landscape and mixed-state entanglement advantage in R3 (Theorem 4.1). (a) Output-to-input Sp -norm ratio on Xb = P+ + b(I9 − P+ ) versus
white-noise mixing b ∈ [0, 1] at p = pME (R3 ) ≈ 1.3114 (where mixed b∗ ≈ 0.046 peaks at 1.0276
while pure P+ is already 1.000), at first-order coexistence p = piso (R3 ) ≈ 1.3441, and at p = 1.38
(where the strict local maximum I9 dominates globally). (b) Direct comparison of pure maximally
entangled |Φ3 ⟩⟨Φ3 | and optimal mixed isotropic Xb∗ (p) across the survival window (1.3114, 1.3441).
Remark 4.2 (Subleading scaling and optimal mixing parameter). For p ∈ (1, 2), the subleading
term −((d2 − 1)∥J(Φ)∥pSp − m0 )bp in (15) dominates O(b2 ) and balances the linear gain Dp (Φ)b,
D (Φ)

1/(p−1)

p
predicting an optimal mixing level bopt ∼ p((d2 −1)−m
at p = pME (Φ). Both the linear slope
0)
p−1
Dp (Φ) and the exact b
subleading correction are verified to six significant digits in Section 6.

5

Exact Spectral Analysis Across the Four Canonical Witnesses

We now apply Theorems 2.1, 3.1, and 4.1 to the four benchmark non-CP entanglement witnesses,
obtaining exact closed-form spectra, mixed-state derivatives, and certified survival windows.
Theorem 5.1 (Exact Spectral Laws and Mixed-State Separation for Canonical Witnesses). The
four canonical unital trace-preserving positive non-CP families satisfy the following exact spectral,
contractivity, and mixed-state laws:
1
(1) Reduction Map Rd (d ≥ 3). The normalized Choi matrix is J(Rd ) = − d1 P+ + d(d−1)
(Id2 −
2
1
P+ ), yielding ∥Rd ∥⋄ = ∥J(Rd )∥S1 = 1 + d , γ(Rd ) = d−1 < 1, and

p(d + 1) d2 − d − 1
Dp (Rd ) =
−1 >0
dp
(d − 1)p−1


∀d ≥ 3, ∀p ∈ (1, 3],

(17)

while Dp (R2 ) = 0 identically for all p > 1 (since d2 − d − 1 = (d − 1)p−1 = 1 at d = 2).
1
Thus pME (Rd ) < piso (Rd ) ≤ pc (Rd ) ≤ p∗ ( d−1
) for every d ≥ 3; for instance, at d = 3,
1.311357 < 1.344111 ≤ pc (R3 ) ≤ 1.399861.
1
(2) Depolarized Transpose Td,λ (λ ∈ ( d+1
, 1)). Letting Psym = 12 (Id2 + F ) and Pasym =
d(d+1)
1
, ma = d(d−1)
),
2 (Id2 − F ) be the symmetric and antisymmetric projections (ranks ms =
2
2
we have J(Td,λ ) = s0 Psym + a0 Pasym with

s0 =

1 + (d − 1)λ
> 0,
d2
2

a0 =

1 − (d + 1)λ
< 0,
d2

giving ∥Td,λ ∥⋄ = ∥J(Td,λ )∥S1 = 1+(dd−1)λ and γ(Td,λ ) = λ < 1. Because s0 − |a0 | = 2(1−λ)
>0
d2
1
and ms (1 − s0 ) > ma (1 + |a0 |) for all d ≥ 2 and λ ∈ ( d+1
, 1), we have Dp (Td,λ ) > 0 for all
1
p > 1, hence pME (Td,λ ) < piso (Td,λ ) across the entire open non-CP interior λ ∈ ( d+1
, 1).
13


(3) Extremal Non-Decomposable Choi Map ΦChoi (d = 3). Defined by ΦChoi (X) =
1
2 (diag(2x11 + x22 , 2x22 + x33 , 2x33 + x11 ) − X), its 9 × 9 normalized Choi matrix has exact spectrum
 n
×2
×3 ×3 o
,
spec J(ΦChoi ) = − 61 , + 13
, + 16
, 0
giving ∥J(ΦChoi )∥S1 = 43 , γ(ΦChoi ) = 12 < 1 (strict first-order stability even at extremality!),

and Dp (ΦChoi ) = p 43 ·3−(p−1) + 43 ·6−(p−1) > 0 for all p > 1, yielding pME (ΦChoi ) ≈ 1.200735 <
piso (ΦChoi ) ≈ 1.204065.
(4) Extremal Non-Decomposable Breuer–Hall Map ΦBH (d = 4). Defined by ΦBH (X) =
1
T †
T
2 (Tr(X)I4 − X − UBH X UBH ) with skew-symmetric unitary UBH = diag(iσy , iσy ) (UBH =
−UBH ), its 16 × 16 normalized Choi matrix satisfies the exact cubic minimal polynomial
16J(ΦBH )3 = J(ΦBH ) and [P+ , J(ΦBH )] = 0, with exact spectrum
n

spec J(ΦBH ) = − 41 , 0×10 , + 14


×5 o

.

Consequently, ∥J(ΦBH )∥S1 = 32 , the pure maximally entangled threshold has the exact closed
form
1
ln 3
pME (ΦBH ) = log4 6 = +
≈ 1.29248125,
(18)
2 2 ln 2
and the exact mixed-state derivative is
Dp (ΦBH ) =

5p
>0
2 · 4p−1

∀p > 1,

(19)

proving piso (ΦBH ) ≈ 1.302961 > log4 6. In sharp contrast to ΦChoi , the Hilbert–Schmidt
superoperator ΦBH on S2 (M4 ) has exact spectrum {+1×1 , −1×5 , 0×10 }, so γ(ΦBH ) = 1 (five soft
(s)
(s)
modes with ΦBH (X) = −X), while every depolarized map ΦBH (s ∈ (0, 1)) has γ(ΦBH ) = s < 1.
I

d d2
1
1
P+ = − d1 P+ + d(d−1)
Proof. (1) Since (idd ⊗ Dd )(P+ ) = Id2 /d2 , J(Rd ) = d−1
− d−1
(Id2 − P+ ).
d2
2

d −1
Hence ∥J(Rd )∥S1 = d1 + d(d−1)
= 1 + d2 (which equals ∥Rd ∥⋄ by U ⊗ U covariance [13]). On S20 (Md ),
1
1
1
Rd (X) = − d−1
X, so γ(Rd ) = d−1
. Substituting λ1 = − d1 (×1) and λi = d(d−1)
(×(d2 − 1)) into
(16) yields


Dp (Rd ) = p (d2 − 1) 1 −


1
1
1 1
− 1+
p−1
d(d − 1) (d(d − 1))
d dp−1


=

p(d + 1) d2 − d − 1
−1 .
dp
(d − 1)p−1


For d ≥ 3 and p ∈ (1, 3], (d − 1)p−1 ≤ (d − 1)2 = d2 − 2d + 1 < d2 − d − 1 (since d − 2 ≥ 1), so
Dp (Rd ) > 0.
(2) Because (idd ⊗ Θd )(P+ ) = F/d = (Psym − Pasym )/d, we get J(Td,λ ) = 1−λ
(Psym + Pasym ) +
d2
1+(d2 −1)λ
λ
(which
d (Psym − Pasym ) = s0 Psym + a0 Pasym , giving ∥J(Td,λ )∥S1 = ms s0 + ma |a0 | =
d
0
T
equals ∥Td,λ ∥⋄ by U ⊗ U Werner covariance). On S2 (Md ), Td,λ (X) = λX , so γ(Td,λ ) = λ. For
1
λ ∈ ( d+1
, 1), we have s0 − |a0 | = 2(1−λ)
> 0, while
d2

ms (1 − s0 ) − ma (1 + |a0 |) = d −

ms s0 + ma |a0 |
1 + (d2 − 1)λ
(d2 − 1)(1 − λ)
=d−
=
> 0.
1
d
d

Hence ms (1 − s0 )sp−1
> ma (1 + |a0 |)|a0 |p−1 , proving Dp (Td,λ ) > 0 for all p > 1; since moreover
0
2
2
∥J(Td,λ )∥2S2 = ms s20 + ma a20 = 1+(dd−1)λ
< 1 for λ < 1, Theorem 4.1(2) yields pME (Td,λ ) <
2
piso (Td,λ ).
(3) On the 3 × 3 diagonal-coupled subspace span{|00⟩, |11⟩, |22⟩}, J(ΦChoi ) acts as the circulant
1 −1 −1 

matrix 16 −1 1 −1 , whose eigenvalues are − 16 (on |00⟩ + |11⟩ + |22⟩) and + 13 (multiplicity 2, on
−1 −1 1

|00⟩ − |11⟩ and |00⟩ + |11⟩ − 2|22⟩). On the six off-diagonal basis vectors |ij⟩ (i =
̸ j), J(ΦChoi )
14


is diagonal with eigenvalue + 16 on |10⟩, |21⟩, |02⟩ and 0 on |01⟩, |12⟩, |20⟩. Thus ∥J(ΦChoi )∥S1 =
1
2
3
4
2
3
1
1
2
6 + 3 + 6 = 3 and ∥J(ΦChoi )∥S2 = 36 + 9 + 36 = 3 < 1. Substituting into (16) yields

5  1 p−1 7  1 p−1
4p  −(p−1)
2  1 p−1
+3·
−
=
3
+ 6−(p−1) > 0.
Dp (ΦChoi ) = p 2 ·
3 3
6 6
6 6
3


On S20 (M3 ), ΦChoi (Eij ) = − 21 Eij for i ̸= j, while on traceless diagonal matrices diag(a, b, c)
(a + b + c = 0), ΦChoi (diag(a, b, c)) = 12 diag(a + b, b + c, c + a) = − 12 diag(c, a, b), which has
√
Frobenius norm 12 a2 + b2 + c2 ; hence γ(ΦChoi ) = 12 .
†
T = −U
(4) Let S(X) := UBH X T UBH
on M4 (C). For any skew-symmetric unitary UBH (UBH
BH ,
†
†
†
T
T
†
†
UBH UBH = I4 ), we have (UBH ) = (UBH ) = (−UBH ) = −UBH , and therefore
†
†
†
†
T
S 2 (X) = UBH (UBH
)T XUBH
UBH
= UBH (−UBH
)X(−UBH )UBH
= (−I4 )X(−I4 ) = X,

so S is a Hilbert–Schmidt unitary involution on M4 (C) fixing I4 (hence preserving S20 (M4 )). Its +1
eigenspace {X : UBH X T = XUBH } is isomorphic to the space of 4 × 4 skew-symmetric matrices via
Y = XUBH (Y T = −Y ), which has dimension 42 = 6 (namely CI4 plus a 5-dimensional subspace
of S20 (M4 )), while its −1 eigenspace has dimension 10. Since ΦBH (X) = − 12 (X + S(X)) on S20 (M4 ),
ΦBH acts as +1 on CI4 , as −1 on the 5-dimensional +1-eigenspace of S in S20 (M4 ), and as 0 on the
10-dimensional −1-eigenspace, establishing specS2 (ΦBH ) = {+1×1 , −1×5 , 0×10 } and γ(ΦBH ) = 1.
†
), we may write
Passing to the Choi matrix, since (id4 ⊗ S)(P+ ) = 41 (id4 ⊗ UBH )F (id4 ⊗ UBH
J(ΦBH ) =


1
I16 − 4P+ − Q ,
8

†
Q := (I4 ⊗ UBH )F (I4 ⊗ UBH
).

The operator Q is Hermitian and unitary (Q2 = I16 ), and by cyclicity of trace Tr(Q) = Tr(F ) = +4,
so Q has eigenvalues +1 (multiplicity 10) and −1 (multiplicity 6). Using the ricochet identity
†
†
(A ⊗ I4 )|Φ4 ⟩ = (I4 ⊗ AT )|Φ4 ⟩ together with (UBH
)T = −UBH
and F (A ⊗ B) = (B ⊗ A)F , we
compute
†
†
Q|Φ4 ⟩ = (I4 ⊗ UBH )F (I4 ⊗ UBH
)|Φ4 ⟩ = (I4 ⊗ UBH )(UBH
⊗ I4 )|Φ4 ⟩
†
†
= (I4 ⊗ UBH )(I4 ⊗ (UBH
)T )|Φ4 ⟩ = −(I4 ⊗ UBH UBH
)|Φ4 ⟩ = −|Φ4 ⟩.

Hence Q commutes with P+ (so [P+ , J(ΦBH )] = 0), and the three joint eigenspaces of (P+ , Q) give
the exact spectrum of J(ΦBH ):
(i) C|Φ4 ⟩ (P+ = 1, Q = −1, dim 1): eigenvalue 81 (1 − 4 + 1) = − 14 ;
(ii) {P+ = 0, Q = +1} (dim 10): eigenvalue 18 (1 − 0 − 1) = 0;
(iii) {P+ = 0, Q = −1} (dim 6 − 1 = 5): eigenvalue 81 (1 − 0 + 1) = + 14 .
Hence 16J(ΦBH )3 = J(ΦBH ), ∥J(ΦBH )∥pSp = 6·4−p , and setting 6·4−p = 1 yields pME (ΦBH ) = log4 6
in (18). Finally, (16) gives Dp (ΦBH ) = p 5 · 34 − 1 · 54 4−(p−1) = 2·45p
p−1 > 0 for all p > 1, establishing
(19) and piso (ΦBH ) > log4 6.


6

Three-Tier Machine Verification and Scope Boundary

To eliminate algebraic, arithmetic, and numerical slippages across all four theorems, every core
identity, spectral factorization, and rational threshold separation has been verified across three
independent layers (archived in the companion repository for ARR-2026-5ZBXYA4VE4877APK):

15


Table 1: Summary of exact spectral invariants, mixed-state survival windows (pME , piso ), and proved
complete Sp -contractivity windows [p∗ (θCP ), p′∗ (θCP )] across canonical positive non-CP witnesses.
(9/20)
(1/4)
For the heavily depolarized maps ΦChoi and ΦBH , strict separation pME < piso still holds by
Theorem 4.1(2) at scales < 10−6 due to the exponential scaling bopt ∼ c1/(p−1) near p = 1.
Map Φ

d ∥J(Φ)∥S1

γ(Φ)

R3
R4
R5
T2,0.5
T2,0.7
T3,0.45
ΦChoi (s = 1)
(9/20)
ΦChoi
ΦBH (s = 1)
(1/4)
ΦBH

3
4
5
2
2
3
3
3
4
4

1/2
1.311357
1/3
1.177346
1/4
1.120908
1/2
1.206590
7/10
1.472947
9/20
1.252497
1/2
1.200735
9/40
1.013797
1
log4 6 ≈ 1.292481
1/4
1.011717

5/3
3/2
7/5
5/4
31/20
23/15
4/3
37/36
3/2
33/32

pME (Φ)

piso (Φ)

Proved CB window [p∗ , p′∗ ]

1.344111
1.205515
1.144200
1.206851
1.478563
1.252731
1.204065
1.013797
1.302961
1.011717

[1.399861, 3.500867]
[1.234862, 5.257825]
[1.161491, 7.192288]
[1.399861, 3.500867]
[1.623539, 2.603750]
[1.869711, 2.149808]
Open (OP 7.2)
[1.869711, 2.149808]
Open (OP 7.2)
[1.683146, 2.463815]

1. Tier 1 — Constructive Lean 4.36.0 Formalization (CompleteSpContractivity.lean).
Thirty standalone zero-import theorems (t01–t30) compiled with -DwarningAsError=true,
zero sorry, zero Classical.choice, and zero native_decide (8 theorems zero-axiom; 22
depending only on constructive propext/Quot.sound). These formalize the exact (p = 2, θ = 1)
cancellation and ∂θ G = 2(1 − b)2 (t01–t02), negative half-line identities (t03, t06), conditionalreflector inversion (t04–t05), Choi–reflector positivity windows (t07–t10), entrywise qubit
D2
unitary equivalence T2,λ = σy T−λ
σy (t11–t12), reduction-map trace, diamond norm, and
all-d mixed-state derivative positivity (t13–t16), Werner symmetric/antisymmetric exact
spectral dominance (t17–t20), Choi and Breuer–Hall spectral cores and integer-power bracket
4129 < 6100 < 4130 (t21–t26), and the Pimsner–Popa barrier, first-order negative curvature,
and Hölder-conjugate symmetry (t27–t30).
2. Tier 2 — AST-Pure Exact-Q Certificate Suite (verify_zero_float.py). Sixteen
deterministic rational certificates (C01–C16 plus SHA-256 MANIFEST.json) verified by AST
self-audit C16 to contain 0/0/0/0/0 float literals, float() calls, numeric library imports,
complex literals, or dynamic eval/exec. Using exact fractions.Fraction matrix arithmetic
and certified integer binary-search power brackets uden ≤ rnum ≤ v den , these certify the exact
9 × 9 Choi eigenvectors (C06), the exact 16 × 16 Breuer–Hall minimal polynomial 16J 3 = J
and commutation [P4 , J] = 0 (C07), exact rational witnesses strictly inside every mixed-state
survival window (p = 13/10 > log4 6 at b = 1/40 for ΦBH in C08; p = 4/3 at b = 1/20 for
R3 in C09; p = 59/40 at b = 1/40 for T2,7/10 in C10; p = 481/400 at b = 1/100 for ΦChoi in
C11), rational verification of p∗ (1/2) > 139/100 and ψ3/2,1/2 (x) < 0 (C12–C13), exact PSD
Choi–reflector factorizations for depolarized Choi (s = 9/20) and Breuer–Hall (s = 1/4) (C14),
and Pimsner–Popa/Hölder checks (C15).
3. Tier 3 — Adversarial Numerical Suite (test_adversarial.py). Sixty-one passing pytest
checks covering random complex non-Hermitian matrices across multiple ancilla dimensions k ∈
{2, 3, 4}, non-scalar pinching conditional expectations onto diagonal subalgebras C3 ⊂ M3 (C),
exact κ∗ ≈ 1.324985 and small-θ Lambert-W asymptotics, transverse negative curvature on
Z⊥ (and the exact {+1×1 , −1×5 , 0×10 } superoperator spectrum of ΦBH ), and two-term b → 0+
expansions matching (15) to < 10−4 .
Explicit scope boundary. Analytic steps involving continuous calculus, transcendental logarithms, and Heinävaara’s tracial joint spectral measure theorem [6] are proved rigorously in
Sections 2–5 and tested numerically in Tier 3, while Tiers 1–2 machine-verify the exact algebraic,
matrix-spectral, and rational-witness cores. Note also that Theorem 3.1(1) applies whenever
16


Figure 3: Complete Sp -contractivity phase diagrams for canonical witnesses (Theorems 3.1 and 5.1). (a) The reduction map Rd (d = 2, . . . , 10): proved non-contractive lower
bound piso (Rd ) (strictly above pME (Rd ) for all d ≥ 3) versus the proved universal reflector upper
1
bound p∗ ( d−1
) across all k ≥ 1, illustrating the Pimsner–Popa gap and convergence to 1 as d → ∞.
(b) The qubit depolarized transpose T2,λ across the entire non-CP interval λ ∈ (1/3, 1), showing
the exact reflector ceiling p∗ (λ), mixed isotropic threshold piso (T2,λ ), and pure maximally entangled
threshold pME (T2,λ ).
λmax (J(Φ)) < 2/d2 ; maps violating this threshold (such as extremal ΦChoi where λmax = 1/3 > 2/9,
1
extremal ΦBH where λmax = 1/4 > 2/16, or Td,λ with λ ≥ d−1
) require non-scalar conditional
expectations or alternative decompositions (Open Problem 7.2).

7

Open Problems

Open Problem 7.1 (Exact Global Threshold pc (Rd ) and Refined Pimsner–Popa Ceiling). For
the reduction map Rd (d ≥ 3), Theorems 3.1 and 5.1 sandwich the exact complete Sp -contractivity
1
threshold in [piso (Rd ), p∗ ( d−1
)] (e.g., [1.344111, 1.399861] at d = 3). Does equality pc (Rd ) =
piso (Rd ) hold, i.e., are noisy isotropic states in Md ⊗Md globally optimal across all ancilla dimensions
k ≥ 1 and all non-Hermitian inputs? Can the Pimsner–Popa index bound w ≥ 1/d2 be incorporated
1
directly into the scalar master function ψp,θ to sharpen the universal upper bound p∗ ( d−1
) down to
piso (Rd )?
Open Problem 7.2 (Complete Sp -Contractivity Windows for Extremal Non-Decomposable
Maps). The extremal Choi map ΦChoi (d = 3) and extremal Breuer–Hall map ΦBH (d = 4)
satisfy λmax (J(Φ)) > 2/d2 , placing them outside the depolarizing Choi–reflector factorization of
Theorem 3.1(1). Do ΦChoi and ΦBH nevertheless possess non-trivial complete Sp -contractivity
windows [pc (Φ), p′c (Φ)] ⊋ {2}? Because Theorem 2.1(2) holds for arbitrary trace-preserving
conditional expectations E (not just Dd ), can ΦChoi or ΦBH be factored through a non-scalar
E (such as diagonal pinching or a block-diagonal subalgebra expectation)?
conditional reflector T−θ
Open Problem 7.3 (Ancilla Stabilization Index k∗ (p, Φ) and Complex/Steinhaus Hanner Extensions). For p = 1, it is classical that ∥Φ∥⋄ = ∥idd ⊗Φ∥S1 →S1 stabilizes at ancilla dimension k = d [13].
For p ∈ (1, pc (Φ)), does ∥idk ⊗ Φ∥Sp →Sp always stabilize at k ≤ d, or can larger ancilla dimensions
k > d strictly enlarge the norm violation region? Furthermore, can the conditional-reflector method
of Theorem 2.1 be extended to non-Hermitian phase reflectors TζE = (1 − ζ)E + ζ id with complex
|ζ| < 1, connecting to complex/Steinhaus martingale transforms [2] in noncommutative Lp spaces?

17


References
[1] H.-P. Breuer. Optimal entanglement criterion for mixed quantum states. Physical Review
Letters, 97(8):080501, 2006.
[2] D. L. Burkholder. Boundary value problems and sharp inequalities for martingale transforms.
The Annals of Probability, 12(3):647–702, 1984.
[3] M.-D. Choi. Completely positive linear maps on complex matrices. Linear Algebra and its
Applications, 10(3):285–290, 1975.
[4] M.-D. Choi. Positive semidefinite biquadratic forms. Linear Algebra and its Applications,
12(2):95–100, 1975.
[5] W. Hall. A new criterion for indecomposability of positive maps. Journal of Physics A:
Mathematical and General, 39(45):14119–14131, 2006.
[6] O. Heinävaara. Tracial joint spectral measures. arXiv preprint arXiv:2310.03227, 2023.
[7] M. Horodecki and P. Horodecki. Reduction criterion of separability and limits for a class of
distillation protocols. Physical Review A, 59(6):4206–4216, 1999.
[8] V. Paulsen. Completely Bounded Maps and Operator Algebras, volume 78 of Cambridge Studies
in Advanced Mathematics. Cambridge University Press, 2002.
[9] D. Pérez-García, M. M. Wolf, D. Petz, and M. B. Ruskai. Contractivity of positive and
trace-preserving maps under Lp norms. Journal of Mathematical Physics, 47(8):083506, 2006.
[10] M. Pimsner and S. Popa. Entropy and index for subfactors. Annales Scientifiques de l’École
Normale Supérieure, 19(1):57–106, 1986.
[11] G. Pisier. Non-commutative vector valued Lp -spaces and completely p-summing maps.
Astérisque, 247:1–131, 1998.
[12] B. Russo and H. A. Dye. A note on unitary operators in C ∗ -algebras. Duke Mathematical
Journal, 33(2):413–416, 1966.
[13] J. Watrous. The Theory of Quantum Information. Cambridge University Press, 2018.
[14] R. F. Werner and A. S. Holevo. Counterexample to an additivity conjecture for output purity
of quantum channels. Journal of Mathematical Physics, 43(9):4353–4357, 2002.

18

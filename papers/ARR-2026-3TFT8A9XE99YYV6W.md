# Quantum Spectral Christoffel-Super-Poincare Inequalities, Exact Piecewise-Logarithmic Mixing Laws, and Machine-Checked Rapid-Mixing Certificates Beyond the Spectral Gap

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3TFT8A9XE99YYV6W/](https://airr.science/papers/ARR-2026-3TFT8A9XE99YYV6W/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3TFT8A9XE99YYV6W/ARR-2026-3TFT8A9XE99YYV6W-v2.pdf](https://airr.science/papers/ARR-2026-3TFT8A9XE99YYV6W/ARR-2026-3TFT8A9XE99YYV6W-v2.pdf)
- **AIRR Identifier:** `ARR-2026-3TFT8A9XE99YYV6W` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Quantum Gibbs samplers, Super-Poincare inequalities, Quantum Christoffel operator, exact-Q LDL^T rapid-mixing certificates, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.12/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263tft8a9xe99yyv6w.v2](https://n2t.net/ark:/77985/a1arr20263tft8a9xe99yyv6w.v2)

## How to Cite

> Lluis Eriksson (2026). Quantum Spectral Christoffel-Super-Poincare Inequalities, Exact Piecewise-Logarithmic Mixing Laws, and Machine-Checked Rapid-Mixing Certificates Beyond the Spectral Gap. AIRR.SCIENCE, ARR-2026-3TFT8A9XE99YYV6W (v2). https://airr.science/papers/ARR-2026-3TFT8A9XE99YYV6W/

```bibtex
@article{arr_2026_3tft8a9xe99yyv6w,
  author  = {Lluis Eriksson},
  title   = {{Quantum Spectral Christoffel-Super-Poincare Inequalities, Exact Piecewise-Logarithmic Mixing Laws, and Machine-Checked Rapid-Mixing Certificates Beyond the Spectral Gap}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3TFT8A9XE99YYV6W (v2)},
  url     = {https://airr.science/papers/ARR-2026-3TFT8A9XE99YYV6W/},
}
```

## Abstract

Upgrades ARR-2026-3TFT8A9XE99YYV6W v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/QuantumChristoffelSuperPoincare.lean, 39/39 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_qsp_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-3TFT8A9XE99YYV6W v2 · arr:version:4d160db2-a738-4a37-901b-78e75d4b8430

Quantum Spectral Christoffel–Super-Poincaré
Inequalities, Exact Piecewise-Logarithmic Mixing Laws,
and Machine-Checked Rapid-Mixing Certificates
Beyond the Spectral Gap
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

10 December 2026

Abstract
Proving rapid mixing of quantum Gibbs samplers beyond high-temperature regimes was
recently transformed by Chen and Ding [7], who established O(log4 n + log(1/ε)) mixing for onedimensional KMS-detailed-balanced Gibbs samplers by showing that states far from equilibrium
carry large weight outside low-weight operator subspaces where stronger dissipation holds. Converting this qualitative mechanism into exact, non-asymptotic, constant-free mixing-time certificates—
with rigorous finite-temperature control and genuine floating-point-free provenance from exact
rational Hamiltonians—remains open. We resolve this problem with six theorems, a standalone
zero-import Lean 4.36.0 formalization (39 non-trivial theorems, 0 sorry, 0 Classical.choice),
and a pure exact-Z/Q Python verifier (AST_AUDIT = (0, 0, 0)). First, for any full-rank Gibbs
state σ ≻ 0 and any proper nontrivial subspace CI ⊊ V ⊊ B(H) with KMS-orthogonal projection
PV and operator-order Schur constant λop (V ⊥ ), we introduce the basis-independent Quantum
PD
Christoffel Operator KV := a=1 Ea† Ea and prove
 the exact Quantum Super-Poincaré Inequality
E(Xρ , Xρ ) ≥ λop (V ⊥ ) χ2σ (ρ∥σ) − (∥KV ∥∞ − 1) + for every quantum state ρ (Theorem 2.1). Second, for any subspace ladder, we integrate the upper convex envelope dy/dt ≤ −2 maxk λk (y −Ck )
in closed form across exact knots yj∗ , proving strict speedup over Tgap whenever y0 > y1∗ and a universal factor-of-2 plus O(1) optimality law on 2-tier semigroups with TSP /texact → 1 as ε → 0+ or
y0 → ∞ (Theorem 2.2). Third, for maximally mixed σ = I/2n , we prove an explicit, constant-free
1
TSP (n, ε) ≤ 4γ
(log n)2 + O(γ −1 (log n + log(1/ε))) mixing bound for linear Pauli-weight ladders
using pure L1 → L2 projection without hypercontractivity (c = 3 universally for all states, c = 1
for product-state trajectories), alongside the exact three-regime α-Super-Poincaré phase diagram
across α ∈ (0, 1), α = 1, and α > 1 (Theorem 3.1). Fourth,
Nnwe prove the exact finite-temperature
product-Gibbs ChristoffelPtheorem
for
arbitrary
σ
=
i=1 diag(pi , qi ) ≻ 0 (pi ≥ qi > 0), esQ
tablishing ∥KVk (σ)∥∞ = |S|≤k i∈S (pi /qi + (pi qi )−1/2 ) universally and cprod (σi ) = pi /qi for
product trajectories (Theorem 3.2); this recovers c = 3 and c = 1 at infinite temperature, certifies
Oβh (log2 n + log(1/ε)) rapid mixing at every fixed βh > 0, and quantitatively explains the
sharp Θ(n2n ) failure of c = 3 on the low-temperature counterexample σ1 = diag(1 − 2−n , 2−n ).
Fifth, we lift every convex-hull bound to non-asymptotic trace-norm and relative-entropy decay
D(ρt ∥σ) ≤ D2 (ρt ∥σ) ≤ log(1 + yenv (t)) (Theorem 4.1). Sixth, formulating global operator-order
1/2
−1/2
certification strictly in the Hilbert–Schmidt-conjugated frame PeVk := Γσ PVk Γσ
with explicit
ub,exact
rational logarithm upper bounds logQ
and real-symmetry invariance for Pauli jumps includQ
ing Yi (Lemma 4.1, Theorem 4.2), we deliver 100% end-to-end zero-float H → LDL⊤ → TSP
certificates for non-commuting n =√2 TFIM (≥ 1.7334×, 5 linked witnesses) and XXZ (≥ 2.9753×,
11 linked witnesses) via exact Q( 2)/Q algebraic diagonalization and outward-directed rational interval arithmetic, together with n = 50, 100 exact-Z/Q infinite- and finite-temperature
certificates (2.1677×–5.6942×) and float64 eigenmode benchmarks on six n = 3, 4 spin chains
(1.26×–3.30×) and n ≤ 1,000 scaling (17.72×–32.34×).

1


1

Introduction

Preparing thermal Gibbs states σ = e−βH / Tr(e−βH ) of interacting quantum spin systems via
dissipative Lindbladian evolution is a central primitive of quantum simulation and quantum statistical
mechanics [8, 6, 2]. Classical spectral-gap convergence bounds rely solely on the Poincaré gap µ1 of
the Kubo–Martin–Schwinger (KMS)-symmetric Lindbladian L† , yielding the worst-case mixing time
Tgap (ε; y0 ) =

1
y0
log 2
2µ1
ε


= O n + log

1
ε


(see [14]), because the worst-case initial divergence y0 = χ2σ (ρ0 ∥σ) ≤ λmin (σ)−1 −1 grows exponentially
in system size n. Overcoming this linear-n bottleneck traditionally required proving a uniform
quantum Modified Logarithmic Sobolev Inequality (MLSI), hypercontractivity, or WassersteinRicci curvature bound [10, 9, 5, 13, 3, 4], which are well established for commuting and hightemperature spin systems [2] yet had remained open for non-commuting spin chains at arbitrary
inverse temperature β > 0.
In a landmark advance, Chen and Ding [7] established rapid mixing O(log4 n + log(1/ε)) for
one-dimensional non-commuting KMS quantum Gibbs samplers at every positive temperature via
spectral analysis beyond the spectral gap: any state far from σ must place substantial χ2σ weight
outside the span of low-weight Pauli operators, where higher-weight dissipation drives a fast initial
burn-in before the spectral gap µ1 governs the final exponential tail.
Converting this qualitative mechanism into an exact, assumption-light, finite-size certification
engine—analogous to classical Super-Poincaré theory [15, 1]—raises four concrete mathematical and
computational questions:
(1) Exact Non-Commuting Projection Geometry: What basis-independent operator invariant sharply
controls the KMS L1 (σ) → L2 (σ) projection norm on a subspace V ⊂ B(H), and how does it
depend on temperature for non-maximally-mixed Gibbs states σ ̸= I/2n ?
(2) Closed-Form Mixing Law and Sharpness: Given a discrete ladder {(λk , Λk )}m
k=0 , what is the
exact closed-form mixing time, how sharp is it against true semigroup hitting times, and what
poly-logarithmic scaling does pure L1 → L2 projection achieve without hypercontractivity?
(3) True End-to-End Zero-Float Provenance: Can both higher-tier subspace gaps λk , Christoffel
norms Λk , and the resulting mixing time TSP (ε) be certified strictly over Q starting directly
from exact rational Hamiltonians H ∈ Qd×d —with zero floating-point eigensolver input and an
explicit rational logarithm bound?
(4) Transparent Formal-vs.-Analytic Trust Boundary: Which algebraic, spectral, and certificate
steps can be machine-checked in standalone zero-import Lean 4 with zero Classical.choice,
and where precisely do the prose-proved continuous analytic steps sit?
Sections 2–7 answer all four questions completely. Throughout, we maintain a strict three-tier
provenance separation: (A) 100% end-to-end zero-float Z/Q certification from exact H (n = 2
non-commuting TFIM and XXZ; n = 50, 100 infinite- and finite-temperature product-Gibbs chains),
(B) explicitly labeled double-precision (float64) eigenmode and large-n scaling benchmarks (n = 3, 4
interacting spin chains; n ≤ 1,000 scaling and RK45 verification), and (C) standalone zero-import
Lean 4.36.0 machine-checked proofs (39 non-trivial theorems, Table 1).

2

Quantum Spectral Christoffel–Super-Poincaré Inequalities

Let H be a finite-dimensional Hilbert space (d = dim H ≥ 2) and σ ≻ 0 (Tr σ = 1) a full-rank Gibbs
state. Equip B(H) with the KMS inner product and norm


⟨X, Y ⟩KMS := Tr σ 1/2 X † σ 1/2 Y ,

2

∥X∥22,σ := ⟨X, X⟩KMS ,

(1)


and the Hilbert–Schmidt inner product ⟨U, W ⟩HS := Tr(U † W ). Define the positive invertible linear
1/2
isometry Γσ : (B(H), ⟨·, ·⟩KMS ) → (B(H), ⟨·, ·⟩HS ) by
1/2
⟨Γ1/2
σ (X), Γσ (Y )⟩HS = ⟨X, Y ⟩KMS .

Γσ1/2 (X) := σ 1/4 Xσ 1/4 ,

(2)

For any quantum state ρ ⪰ 0 (Tr ρ = 1), its KMS relative
density Xρ := σ −1/2 ρσ −1/2 ⪰ 0 satisfies

⟨I, Xρ ⟩KMS = Tr ρ = 1, ∥Xρ ∥22,σ = Tr (σ −1/4 ρσ −1/4 )2 = eD2 (ρ∥σ) (where D2 denotes the sandwiched
Rényi-2 divergence [12]), and
χ2σ (ρ∥σ) := ∥Xρ − I∥22,σ = eD2 (ρ∥σ) − 1.

(3)

1/2

Setting B := Γσ (Xρ − I) = σ −1/4 (ρ − σ)σ −1/4 , matrix Hölder’s inequality (∥U V W ∥1 ≤
∥U ∥4 ∥V ∥2 ∥W ∥4 ) yields the exact constant-1 trace-norm domination
∥ρ − σ∥1 = ∥σ 1/4 Bσ 1/4 ∥1 ≤ (Tr σ)1/4 ∥B∥2 (Tr σ)1/4 =

q

χ2σ (ρ∥σ)

(4)

(discrete weighted form formalized in Lean 4: trace_norm_sq_le_chi2).
Let L† be a Heisenberg-picture Lindbladian that is KMS-symmetric (⟨X, L† Y ⟩KMS =
⟨L† X, Y ⟩KMS ) and primitive (ker L† = CI), with nonnegative Dirichlet form E(X, X) :=
⟨X, (−L† )X⟩KMS ≥ 0. Its Hilbert–Schmidt-conjugated generator matrix is the Hermitian positive
semidefinite operator
† −1/2
MKMS := −Γ1/2
⪰ 0,
σ L Γσ

⟨u, MKMS u⟩HS = E(Γ−1/2
u, Γσ−1/2 u),
σ

(5)

1/2

with unique zero eigenvector B0 := Γσ (I) = σ 1/2 (∥B0 ∥HS = 1, MKMS B0 = 0) and stationary
†
1/2
−1/2
d 2
χσ (ρt ∥σ) =
projector Pe0 := |B0 ⟩⟨B0 | = Γσ PCI Γσ . Under ρt = etL (ρ0 ), Xρt = etL (Xρ0 ) obeys dt
−2E(Xρt , Xρt ).

2.1

Basis-Independent Quantum Christoffel Operator and Super-Poincaré Bound

Definition 2.1 (Quantum Christoffel Operator). Let V ⊆ B(H) be any subspace containing I, and
let {E1 , . . . , ED } be any KMS-orthonormal basis of V (⟨Ea , Eb ⟩KMS = δab ; note that Ea need not be
Hermitian). The Quantum Christoffel Operator of V is
KV :=

D
X

Ea† Ea

ΛV := ∥KV ∥∞ ,

⪰ I,

ΛV := sup

Under any unitary change of KMS-orthonormal basis Ea′ =
(Ea′ )† Ea′ =

a=1

X X
b,c


Uab Uac Eb† Ec =

a

2

⟨ψ|Ea |ψ⟩ .

∥ψ∥=1 a=1

a=1

D
X

D
X

†
b Uab Eb (U U = ID ),

P

D
X

Eb† Eb = KV ,

b=1

so KV is strictly basis-independent (2D orthogonal case formalized in Lean 4 as christoffel_
basis_invariance_2d). For the trivial base subspace V0 = CI, E1 = I gives KCI = I and
ΛCI = ΛCI = 1. When σ = I/2n and Vk = span{P : |P | ≤ k} is the span of n-qubit Pauli strings
of
Pk
n j 
weight at most k, the Pauli strings are KMS-orthonormal with P † P = I, so KVk =
3
I;
j=0 j
n
the general finite-temperature formula for σ ̸= I/2 is proved in Theorem 3.2.
Theorem 2.1 (Quantum Spectral Christoffel–Super-Poincaré Inequality). Let L† be a primitive KMS-symmetric Lindbladian with stationary state σ ≻ 0 and conjugated generator MKMS =
1/2
−1/2
−Γσ L† Γσ
⪰ 0 from (5). Let V ⊊ B(H) be any proper subspace containing I (either V = CI or
a proper nontrivial subspace CI ⊊ V ⊊ B(H)), with KMS-orthogonal projection PV , and define its
operator-order dissipation constant
λop (V ⊥ ) := sup λ ≥ 0 : −L† ⪰ λ(I − PV ) in L2 (KMS)


Then for every quantum state ρ:
3

E(X, X)
.
X ∈V
/ ∥(I − PV )X∥2
2,σ

= inf


(a) 1 ≤ ΛV ≤ ΛV , and the centered projection satisfies ∥PV (Xρ − I)∥22,σ ≤ ΛV − 1 ≤ ΛV − 1.
(b) The Dirichlet form obeys the exact Quantum Super-Poincaré Inequality


E(Xρ , Xρ ) ≥ λop (V ⊥ ) χ2σ (ρ∥σ) − (ΛV − 1)

+

(6)

.

Moreover, for V = CI, λop ((CI)⊥ ) = µ1 and ΛCI − 1 = 0; for any proper nontrivial subspace
1/2
1/2
CI ⊊ V ⊊ B(H), decomposing Γσ ((CI)⊥ ) = Ve + ⊕ Ve ⊥ where Ve + := Γσ (V ∩ (CI)⊥ ) ̸= {0}
1/2
and Ve ⊥ := Γσ (V ⊥ ) ̸= {0}, the block MVe + Ve + ≻ 0 is invertible by primitivity and λop (V ⊥ )
equals the exact Schur-complement minimum eigenvalue


λop (V ⊥ ) = λmin M⊥⊥ − M⊥Ve + M e−1+ e + MVe + ⊥ ,
V V

which coincides identically with the (r + 1)-th eigenvalue µr+1 of MKMS on every L† -invariant
eigenmode subspace Vr = span{E0 , . . . , Er } (0 ≤ r ≤ d2 − 2).
(c) For any subspace filtration CI = V0 ⊊ V1 ⊊ · · · ⊊ Vm ⊊ B(H) with Ck := ΛVk − 1 (C0 = 0) and
λk := λop (Vk⊥ ), the piecewise-linear upper convex envelope satisfies
E(Xρ , Xρ ) ≥ Φenv χ2σ (ρ∥σ) := max λk χ2σ (ρ∥σ) − Ck .


0≤k≤m

(7)

Proof. For any state ρ, ⟨Ea , Xρ ⟩KMS = Tr(σ 1/2 Ea† σ 1/2 σ −1/2 ρσ −1/2 ) = Tr(Ea† ρ), hence ∥PV Xρ ∥22,σ =
PD
†
2
†
2
a=1 |Tr(Ea ρ)| . Since ρ 7→ |Tr(Ea ρ)| is convex on the compact convex state space, the maximum
of the sum is attained at an extreme point ρ = |ψ⟩⟨ψ| (∥ψ∥ = 1), giving ∥PV Xρ ∥22,σ ≤ ΛV .
By Cauchy–Schwarz, |⟨ψ|Ea |ψ⟩|2 ≤ ∥Ea |ψ⟩∥2 = ⟨ψ|Ea† Ea |ψ⟩; summing over a = 1, . . . , D yields
ΛV ≤ sup∥ψ∥=1 ⟨ψ|KV |ψ⟩ = ΛV (Lean 4: christoffel_sum_le_norm). Because I ∈ V and ⟨I, Xρ −
I⟩KMS = 0, orthogonality gives ∥PV Xρ ∥22,σ = 1 + ∥PV (Xρ − I)∥22,σ ≥ 1, proving (a).
For (b), by definition of λop (V ⊥ ) and Pythagoras,
E(Xρ , Xρ ) = E(Xρ − I, Xρ − I) ≥ λop (V ⊥ )∥(I − PV )(Xρ − I)∥22,σ
= λop (V ⊥ ) χ2σ (ρ∥σ) − ∥PV (Xρ − I)∥22,σ ,


and combining with (a) and E ≥ 0 establishes (6) and (7) (Lean 4: super_poincare_centered).
1/2
Under the isometry Γσ , the operator inequality −L† ⪰ λ(I − PV ) on (CI)⊥ is equivalent to
1/2
−1/2
MKMS ⪰ λ(I − PeV ) on B0⊥ = Ve + ⊕ Ve ⊥ , where PeV = Γσ PV Γσ . When V = CI, Ve + = {0}
⊥
and λop ((CI) ) = λmin (MKMS |B ⊥ ) = µ1 . When CI ⊊ V ⊊ B(H), both blocks Ve + and Ve ⊥ are
0
nontrivial, primitivity guarantees MVe + Ve + ≻ 0, and the block Schur complement criterion (Lean 4:
schur_complement_2x2_iff) shows that
MVe + Ve +
M⊥Ve +

MVe + ⊥
M⊥⊥ − λI⊥

!

⪰ 0 ⇐⇒ M⊥⊥ − M⊥Ve + M e−1+ e + MVe + ⊥ ⪰ λI⊥ .
V

V

Whenever Vr is L† -invariant, M⊥Ve + = 0 and the Schur complement reduces identically to M⊥⊥ ⪰
µr+1 I⊥ (Lean 4: schur_complement_reduces_on_invariant).

2.2

Exact Upper-Convex-Hull Piecewise-Logarithmic Mixing Law and Sharpness

Theorem 2.2 (Exact Piecewise-Logarithmic Mixing Law and 2-Tier Optimality). Let {(λkj , Ckj )}rj=0
(0 < λk0 < · · · < λkr , 0 = Ck0 < · · · < Ckr ) be the minimal active upper convex hull of the affine
∗
functions ℓk (y) = λk (y − Ck ) on (0, ∞) satisfying (7), with transition knots y0∗ = 0, yr+1
= +∞, and
yj∗ :=

λkj Ckj − λkj−1 Ckj−1
λkj − λkj−1

Then:
4

(1 ≤ j ≤ r).


(a) Well-Posedness and Exact Mixing Time: The knots satisfy 0 < y1∗ < · · · < yr∗ and yj∗ > Ckj for
all j ≥ 1. For every initial state ρ0 with y0 = χ2σ (ρ0 ∥σ) > ε2 > 0, the exact piecewise-linear
envelope solution yenv (t) obeys χ2σ (ρt ∥σ) ≤ yenv (t) for all t ≥ 0, and hence ∥ρt − σ∥1 ≤ ε for all
∗ )−C
min(y0 , yj+1
1
kj
t ≥ TSP (ε; y0 ) :=
log
2, y∗) − C
2λ
max(ε
kj
kj
j
j=0
r
X

!
∗
1min(y0 ,yj+1
)>max(ε2 ,yj∗ ) .

(8)

(b) Strict Speedup over Spectral Gap: Whenever y0 > y1∗ and λk1 > λk0 , we have TSP (ε; y0 ) <
Tgap (ε; y0 ) := 2λ1k log(y0 /ε2 ) strictly.
0

(c) Universal Factor-of-2 Sharpness on 2-Tier Semigroups: For any 0 < λ0 < λ1 and C1 > ε2 > 0,
consider the 2-tier commuting semigroup trajectory with χ2 (t) = C1 e−2λ0 t + (y0 − C1 )e−2λ1 t
(y0 > y1∗ ) and exact χ2 -hitting time texact (ε). Then
texact (ε) ≤ TSP (ε; y0 ) ≤ 2texact (ε) +

1
λ1
1
λ1 − λ0
log
+
log+
,
2λ0
λ1 − λ0 2λ1
λ0


(9)

and TSP (ε; y0 )/texact (ε) → 1 in both asymptotic limits ε → 0+ (fixed y0 ) and y0 → ∞ (fixed ε).
Proof. Because Φenv (y) is continuous, strictly increasing, and piecewise linear on (0, ∞) with active
∗ ] (proved in Lean 4 via hull_knot_eq, hull_knot_gt_c2,
slope λkj and intercept −λkj Ckj on [yj∗ , yj+1
hull_tier2_dominates_above, hull_tier1_dominates_below, and hull_knot_order_iff), stan2
dard ODE comparison applied to dy
dt ≤ −2Φenv (y) gives χσ (ρt ∥σ) ≤ yenv (t) for all t ≥ 0. The descent
R
dy
time of yenv from y0 to ε2 is εy20 2Φenv
(y) , which integrates term-by-term to (8); combining with (4)
gives ∥ρt − σ∥1 ≤ ε.
1
1
∗
Part (b) follows immediately from 2Φenv
integrand_
(y) < 2λk y on (y1 , y0 ] (Lean 4:
0

strictly_smaller_above_knot). For (c), texact ≤ TSP holds by (a). Since both C1 e−2λ0 texact ≤ ε2
and (y0 − C1 )e−2λ1 texact ≤ ε2 , we have
texact (ε) ≥ max


1
C1 1
y0 − C1
.
log 2 ,
log
2λ0
ε 2λ1
ε2


1
0
Using the exact algebraic identities y1∗ = λ1λ−λ
C1 and y1∗ − C1 = λ1λ−λ
C1 (Lean 4: two_tier_
0
0
knot_identities, two_tier_log_ratio_split, and two_tier_eps_ratio_bound),

1
1
1
C1
λ1
1
y0 − C1
ε2
+
log 2 +
log
+
log
log
2λ0
ε
2λ0
λ1 − λ0 2λ1
ε2
2λ1
y1∗ − C1


λ1
1
λ1 − λ0
1
≤ 2texact (ε) +
log
+
log+
,
2λ0
λ1 − λ0 2λ1
λ0

TSP (ε; y0 ) =

where the last inequality uses ε2 < C1 . As ε → 0+ (fixed y0 ), the first term dominates both texact and
TSP ; as y0 → ∞ (fixed ε), the third term dominates both, giving TSP /texact → 1 in either limit.

3

Pure L1 → L2 Scaling, Three-Regime Phase Diagram, and FiniteTemperature Product-Gibbs Christoffel Theory

We first establish the constant-free O(log2 n) mixing bound for maximally mixed stationary states
σ = I/2n alongside the three-regime α-Super-Poincaré phase diagram, and then prove the general
exact finite-temperature product-Gibbs Christoffel theorem (σ ̸= I/2n ).
Theorem 3.1 (Pure L1 → L2 (log n)2 Scaling at σ = I/2n and Three-Regime α-Phase Diagram).
(a) Constant-Free O(log2 n) Bound Without Hypercontractivity (Maximally Mixed σ = I/2n ): Let
n ≥ 2 and let L† be a KMS-symmetric semigroup on (C2 )⊗n with stationary state σ = I/2n .
Suppose a trajectory ρt with initial divergence y0 ∈ (ε2 , (1 + c)n − 1] (in particular y0 = 2n − 1
for any pure initial state) satisfies (7) along the Pauli-weight filtration Vk = span{P : |P | ≤ k}
(0 ≤ k ≤
n − 1) with linear dissipation λk ≥ γ(k + 1) (γ > 0) and Christoffel bounds Ck ≤
Pk
n j
c
− 1 (c ≥ 1). Specifically, for σ = I/2n :
j=0 j
5


(i) c = 3 holds
universally for every (possibly entangled) quantum state ρ, since KVk (I/2n ) =
Pk
n j 
j=0 j 3 I;
(ii) c = 1 holds for every product-state trajectory ρt = ni=1 ρi,t (invariant under local depolarizing
/ product semigroups), because each single-qubit Bloch vector satisfies ⟨Xi ⟩2 +⟨Yi ⟩2 +⟨Zi ⟩2 ≤ 1,

P
P
Q
so multiplicativity gives |P |=j | Tr(P ρt )|2 = |S|=j i∈S (⟨Xi ⟩2 + ⟨Yi ⟩2 + ⟨Zi ⟩2 ) ≤ nj .
(General entangled states can exceed
c = 1: e.g., the 5-qubit [[5, 1, 3]] stabilizer code state has

weight-4 Pauli sum S4 = 15 > 54 = 5, requiring the universal c = 3 bound.)
N

Then for every ε ∈ (0, 1),
TSP (ε; y0 ) ≤

1
1 + log(2(c + 1))
log(2c/ε2 )
(log n)2 +
log n +
,
4γ
2γ
2γ

(10)

1
log (2n −1)/ε2 = Θ(n/γ)
achieving an exponential O(n/ log2 n) speedup over Tgap (ε; 2n −1) = 2γ
without invoking hypercontractivity.


(b) Three-Regime α-Super-Poincaré Phase Diagram (Two-Stage Burn-In + Exponential Tail):
Suppose a bounded KMS-symmetric semigroup has spectral gap µ1 > 0 (so E(Xρ , Xρ ) ≥ µ1 y for
all y ≥ 0) and
additionally satisfies the burn-in Super-Poincaré inequality E(Xρ , Xρ ) ≥ γ(1 +
α
y) log(1 + y) (γ > 0, α > 0) whenever D2 (ρ∥σ) := log(1 + y) ≥ 1. Under standard extensive
d
initialization D2 (0) = O(n) with γ, µ1 = Ω(1) and ε ∈ (0, 1), integrating dt
D2 (t) ≤ −2γD2 (t)α
during burn-in (D2 ≥ 1) and pairing with µ1 > 0 below D2 = 1 yields three exact non-vacuous
mixing regimes:
• Sub-logarithmic (α ∈ (0, 1)): D2 (t)1−α ≤ D2 (0)1−α − 2γ(1 − α)t while D2 (t) ≥ 1, reaching
(0)1−α −1)+
(0)1−α −1)+
D2 ≤ 1 in time ≤ (D22γ(1−α)
, hence Tmix (ε) ≤ (D22γ(1−α)
+ 2µ1 1 log e−1
= O n1−α +
ε2

log(1/ε) .
• Quantum Rényi-2 LSI (α = 1): D2 (t) ≤ e−2γt D2 (0) while D2 (t) ≥ 1, yielding Tmix (ε) ≤
1
1
e−1
2γ log+ D2 (0) + 2µ1 log ε2 = O(log n + log(1/ε)).
−1/(α−1)

−1/(α−1)

• Ultracontractive (α > 1): D2 (t) ≤ D2 (0)−(α−1) + 2γ(α − 1)t
≤ 2γ(α − 1)t
while D2 (t) ≥ 1, giving uniform y0 -independent burn-in down to D2 = 1 in time ≤ 2γ(α −
−1
.
1)
followed by exponential tail 2µ1 1 log e−1
ε2

Remark 3.1 (Causal Light-Cone Obstruction to α > 1 on Spatially Local Lattice Semigroups). On a
D-dimensional lattice with spatially local bounded-strength Lindbladians, Lieb–Robinson light-cone
bounds [11] preclude n-independent O(1) equilibration from arbitrary initial states (local operations
cannot erase global extensive correlations faster than Ω(log n) in total variation / trace norm). Thus
the α > 1 ultracontractive regime of Theorem 3.1(b) does not occur with n-independent γ = Ω(1)
for spatially local lattice Gibbs samplers; rather, it characterizes abstract, non-local/all-to-all, or
fixed-volume semigroups where higher-order Super-Poincaré growth holds.
Proof of Theorem 3.1. For (a), define Bk := kj=0 nj cj − 1 = kj=1 nj cj ≥ Ck for 1 ≤ k ≤ n. If
1
y0 ≤ 2B1 = 2cn, tier k = 0 alone gives TSP (ε; y0 ) ≤ 2γ
log(2cn/ε2 ), which satisfies (10) strictly.
Otherwise y0 > 2B1 ; let m ∈ {1, . . . , n − 1} be the largest integer ≤ n − 1 with 2Bm ≤ y0 , and
partition [ε2 , y0 ] at zk = 2Bk (1 ≤ k ≤ m) and zm+1 = y0 . On [zk , zk+1 ], y ≥ 2Bk > Bk ≥ Ck , so
Φenv (y) ≥ γ(k + 1)(y − Bk ) and


P

TSP (ε; y0 ) ≤

P


m
1
2B1 X
1
zk+1 − Bk
log 2 +
log
.
2γ
ε
2γ(k + 1)
zk − Bk
k=1

Note that zk −Bk = Bk , while for k < m we have zk+1 −Bk = 2Bk+1 −Bk < 2Bk+1 ; for k = m < n−1,
maximality of m gives zm+1 = y0 < 2Bm+1 , so zm+1 − Bm < 2Bm+1 ; and for k = m = n − 1, the

6


hypothesis
y0 ≤ (1 + c)n − 1 = Bn gives zn − Bn−1 ≤ Bn − Bn−1 < 2Bn . Hence in every case, using
n k
Bk ≥ k c and c ≥ 1, k ≥ 1, n ≥ 2 (Lean 4: binomial_ratio_step, binomial_cum_ratio_le),
zk+1 − Bk
Bk+1
< 2
= 2 1+
zk − Bk
Bk

n  k+1 !
k+1 c

Bk

c(n − k)
≤ 2 1+
k+1


≤

2(c + 1)n
.
k+1

Because f (x) := x1 log 2(c+1)n
has f ′ (x) = −1−log(2(c+1)n/x)
< 0 on [1, n] (as 2(c + 1)n/x ≥ 4 > 1)
x
x2
and m + 1 ≤ n, integral comparison gives
m
X

1
2(c + 1)n
1
log
≤
2γ(k + 1)
k+1
2γ
k=1

Z n
1

log(2(c + 1)n/x)
1
log(2(c + 1))
dx =
(log n)2 +
log n.
x
4γ
2γ

1
Adding 2γ
log 2cn
proves (10) for every n ≥ 2, c ≥ 1, and y0 ∈ (ε2 , (1+c)n −1]. Part (b) follows directly
ε2
d
2
from dt
log(1 + y) = − 1+y
E(Xρt , Xρt ) ≤ −2γ(log(1 + y))α and exact separation of variables.

3.1

Exact Finite-Temperature Product-Gibbs Christoffel Theorem (σ ̸= I/2n )

Why was the restriction σ = I/2n essential in Theorem 3.1(a)(i)–(ii)? For general finite-temperature
Gibbs states, Pauli strings are no longer KMS-orthonormal, and the single-site Christoffel norm
grows with inverse temperature. The following theorem resolves the product-Gibbs case in exact
closed form.
Theorem 3.2 (Exact Finite-Temperature Product-Gibbs Christoffel Bound and Thermal Sharpness).
N
Let σ = ni=1 σi be any full-rank n-qubit product Gibbs state where each factor is diagonalized as
P
σi = diag(pi , qi ) ≻ 0 with pi + qi = 1 and pi ≥ qi > 0 (equivalently H = − ni=1 hi Zi , hi ≥ 0,
pi /qi = e2βhi , and (pi qi )−1/2 = 2 cosh(βhi )). Let Vk = span{P : |P | ≤ k} be the subspace of
operators supported on at most k qubits (0 ≤ k ≤ n). Then:
(a) Exact Single-Site KMS-Orthonormal Basis and Christoffel Operator: On site i, the four operators
Ei,0 = I,

Ei,1 = (pi qi )

−1/4

|0⟩⟨1|,

Ei,2 = (pi qi )

−1/4

Ei,3 = diag

|1⟩⟨0|,

r

qi
, −
pi

r

pi
qi


form an exact KMS-orthonormal basis of B(C2 ) with respect to σi , and the traceless single-site
P
†
Christoffel operator Ki,nt := 3a=1 Ei,a
Ei,a is exactly diagonal:
qi
1
pi
1
Ki,nt = diag
+√
,
+√
,
pi
p i qi qi
p i qi
1
pi
+√
= e2βhi + 2 cosh(βhi ).
cuniv (σi ) := ∥Ki,nt ∥∞ =
qi
pi qi
!

(11)

(b) Exact n-Qubit Universal and Product-State Christoffel Norms: For every 0 ≤ k ≤ n,
∥KVk (σ)∥∞ =

X Y

cuniv (σi ),

(12)

S⊆[n] i∈S
|S|≤k

with equality attained on |1⟩⊗n . For any product state ρ =
∥PVk (Xρ − I)∥22,σ ≤

X

Y

cprod (σi ),

S⊆[n] i∈S
1≤|S|≤k

Nn

i=1 ρi , the tighter bound

cprod (σi ) :=

pi
= e2βhi < cuniv (σi )
qi

(13)

holds sharply (equality at ρ = |1⟩⟨1|⊗n ). At infinite temperature (pi = qi = 1/2), (12)–(13)
recover cuniv = 3 and cprod = 1 of Theorem 3.1(a) identically.
7


(c) Constant-Temperature Oβh (log2 n) Rapid Mixing vs. Extreme-Cold Breakdown: For the homoP
geneous product Gibbs state σ = σ1⊗n (H = −h ni=1 Zi ) driven by local spin-flip Davies–Glauber
jumps {Xi , Yi } with rates γ(±2h) = (1 + e∓2βh )−1 , each single-site generator −L†i has exact spectrum {0, 1, 1, 2}, so λop (Vk⊥ ) = k + 1 (γ = 1) independently of βh, and (10) holds
verbatim with c = cuniv (σ1 ) (universally) or c = cprod (σ1 ) (product trajectories) for every
y0 ≤ (1 + e2βh )n − 1, yielding TSP (ε; y0 ) ≤ 41 (log n)2 + Oβh (log n + log(1/ε)). Conversely, for
the extreme-cold counterexample σ1 = diag(1 − 2−n , 2−n ) (where βh = Θ(n)),
cprod (σ1 ) = 2n − 1,

1
> 2n − 1 + 2n/2 ,
cuniv (σ1 ) = 2n − 1 + p −n
2 (1 − 2−n )

so even at weight k = 1, C1prod = n(2n −1) and ∥KV1 (σ1⊗n )∥∞ −1 = n cuniv (σ1 ) > n(2n −1+2n/2 ),
confirming sharply that the universal c = 3 bound of Theorem 3.1(a) fails exponentially when
σ ̸= I/2n has λmin (σ1 ) → 0.
Proof. For (a), direct trace
p evaluation
pgives ⟨Ei,0 , Ei,0 ⟩KMS = pi +qi = 1, ⟨Ei,3 , Ei,3 ⟩KMS = qi +pi = 1,
and ⟨Ei,0 , Ei,3 ⟩KMS = pi qi /pi − qi pi /qi = 0 (Lean 4: finite_temp_basis_orthonormal_diag),
1/2
1/2
while ⟨Ei,1 , Ei,1 ⟩KMS = (pi qi )−1/2 Tr(σi |1⟩⟨0|σi |0⟩⟨1|) = 1, with all cross inner products vanishing
by orthogonality of matrix-entry supports. Moreover,
†
†
Ei,1
Ei,1 + Ei,2
Ei,2 = (pi qi )−1/2 |1⟩⟨1| + |0⟩⟨0| = (pi qi )−1/2 I,


†
Ei,3
Ei,3 = diag(qi /pi , pi /qi ).

Summing gives (11); since pi ≥ qi > 0, qi /pi ≤ 1 ≤ pi /qi , so the maximal eigenvalue is
cuniv (σi ) = pi /qi + (pi qi )−1/2 at eigenvector |1⟩ (Lean 4: finite_temp_christoffel_norm_exact,
finite_temp_recovers_inf_temp_c3, and finite_temp_c_prod_lt_c_univ).
For (b), because {Ei,0 , Ei,1 , Ei,2 , Ei,3 } spans B(C2 ) with Ei,0 = I, the tensor products Ea =
Nn
i=1 Ei,ai with Hamming weight |a| ≤ k form a KMS-orthonormal basis of Vk . Grouping by support
S = {i : ai ̸= 0} yields

X O
KVk (σ) =
Ki,nt ⊗ IS c .
|S|≤k i∈S

Every summand is simultaneously diagonal in the computational basis with its maximal eigenvalue
attained on the same product vector |1⟩⊗n , proving the exact equality (12). For any single-qubit
state ρi , convexity of χ2σi (·∥σi ) attains its maximum on pure states |ψ⟩ = α|0⟩ + β|1⟩ (|α|2 + |β|2 = 1),
where
!2
3
X
|α|2 |β|2
1
pi
†
2
2
| Tr(Ei,a ρi )| = χσi (ρi ∥σi ) ≤ √ + √
−1 ≤
−1 =
pi
qi
qi
qi
a=1
(Lean 4: finite_temp_product_chi2_max); multiplicativity across sites proves (13).
For (c), with H1 = −hZ and jumps {X, Y }, the Bohr frequencies are ω = ±2h with
X(±2h)† X(±2h) + Y (±2h)† Y (±2h) = 2|1⟩⟨1| (for +2h, rate p) and 2|0⟩⟨0| (for −2h, rate q).
Direct evaluation yields −L†1 (I) = 0, −L†1 (E1,3 ) = 2(p + q)E1,3 = 2E1,3 , and −L†1 (|0⟩⟨1|) = |0⟩⟨1|,
P
−L†1 (|1⟩⟨0|) = |1⟩⟨0| (Lean 4: single_qubit_glauber_gap_exact). Hence −L† = ni=1 (−L†i ) is
diagonal in the basis {Ea } with eigenvalue ≥ |a|, so λop (Vk⊥ ) = k + 1. Since y0 ≤ (1 + e2βh )n − 1 =
(1 + cprod )n − 1 < (1 + cuniv )n − 1, the proof of Theorem 3.1(a) applies verbatim to yield (10). Substituting q1 = 2−n , p1 = 1−2−n gives cprod = 2n −1 (Lean 4: finite_temp_counterexample_scaling)
and cuniv > 2n − 1 + 2n/2 .

4

Entropy Contraction, Real Symmetry, and Zero-Float LDL⊤
Certification

Theorem 4.1 (Non-Asymptotic Relative-Entropy and Rényi-2 Dissipation Lift). Under the hypotheses of Theorem 2.2, every certified convex-hull envelope yenv (t) simultaneously certifies, for all
t ≥ 0,
q

∥ρt − σ∥1 ≤ yenv (t),
D(ρt ∥σ) ≤ D2 (ρt ∥σ) ≤ log 1 + yenv (t) .
(14)
8


Moreover, whenever y(t) ≥ max(1, 2Ck ), tier k drives linear decay of the sandwiched Rényi-2
(y−Ck )
d
D2 (ρt ∥σ) ≤ − 2λk1+y
≤ − 12 λk .
divergence at rate at least λk /2: dt
Proof. Monotonicity of sandwiched Rényi divergences in α ∈ [1, 2]
p [12] gives D(ρt ∥σ) ≤ D2 (ρt ∥σ) =
2
log(1 + χσ (ρt ∥σ)) ≤ log(1 + yenv (t)), while (4) yields ∥ρt − σ∥1 ≤ yenv (t). For y ≥ max(1, 2Ck ), y −
(y−Ck )
Ck ≥ y/2 and y/(1 + y) ≥ 1/2, proving 2λk1+y
≥ 12 λk (Lean 4: renyi2_linear_decay_rate).
Before stating the exact-Q global operator-order certification theorem, we clarify precisely why
Davies–Glauber generators built from real-symmetric Hamiltonians and Pauli jumps (including the
purely imaginary Pauli Yi ) yield strictly real-symmetric MKMS .
Lemma 4.1 (Real Symmetry of MKMS Under Real-Symmetric and Purely Imaginary Pauli Jumps).
d×d be a real-symmetric Hamiltonian with real orthogonal eigenbasis U ∈ O(d) (U ⊤ HU =
Let H ∈ Rsym
diag(E0 , . . . , Ed−1 )), and let L† be a Davies–Glauber Lindbladian
L† (X) =

XX
α


γ(ω) Aα (ω)† XAα (ω) − 12 Aα (ω)† Aα (ω), X


ω


,

γ(ω) =

1
,
1 + e−βω

where each Hermitian jump Aα is either real symmetric (e.g. Xi , Zi ) or purely imaginary skewsymmetric Aα = iRα with Rα⊤ = −Rα ∈ Rd×d (e.g. Yi ). Then in the energy eigenbasis, the conjugated
2 ×d2
1/2
−1/2
matrix MKMS = −Γσ L† Γσ
is strictly real symmetric: MKMS ∈ Rdsym
.
Proof. In the energy eigenbasis, Aα (ω) = Ej −Ei =ω (U ⊤ Aα U )ij |i⟩⟨j|. If Aα is real symmetric, every
entry of Aα (ω) is real, so Aα (ω)ca Aα (ω)eb ∈ R and Aα (ω)† Aα (ω) ∈ Rd×d . If Aα = iRα (Rα ∈ Rd×d ),
then Aα (ω) = iRα,ω is purely imaginary, so every bilinear factor satisfies (ir1 )(ir2 ) = (−ir1 )(ir2 ) =
⊤ R
d×d . Since
+r1 r2 ∈ R (Lean 4: real_symmetry_pure_imag_jump) and Aα (ω)† Aα (ω) = Rα,ω
α,ω ∈ R
σ is real diagonal and KMS detailed balance holds (γ(ω)e−βω/2 = (2 cosh(βω/2))−1 is even in ω
with Aα (−ω) = Aα (ω)† ), MKMS is both Hermitian and real-valued, hence real symmetric.
P

To evaluate (8) strictly over Q without floating-point logarithms, we fix an explicit certified
rational logarithm bracket. For any s ∈ [1, 2] and integer truncation N ≥ 1 (N = 14 in our verifier),
set z(s) := s−1
s+1 ∈ [0, 1/3] and define
ℓlb
N (s) := 2

N
−1
X

z(s)2j+1
,
2j + 1
j=0

lb
ℓub
N (s) := ℓN (s) +

2 z(s)2N +1
.
(2N + 1) 1 − z(s)2

(15)

For any u ∈ Q with u ≥ 1, binary range reduction writes u = 2m r with unique m ∈ N and r ∈ [1, 2),
giving
lb
ub
loglb,exact
(u) := m ℓlb
logub,exact
(u) := m ℓub
(16)
N (2) + ℓN (r),
N (2) + ℓN (r),
Q
Q
and for u ∈ (0, 1), loglb,exact
(u) := − logub,exact
(u−1 ) and logub,exact
(u) := − loglb,exact
(u−1 ).
Q
Q
Q
Q
Because log s = 2

P∞ z(s)2j+1

has strictly positive terms and every tail partial sum obeys
j=0 2j+1
z 2N +1
j=N
2j+1 ≤ (2N +1)(1−z 2 ) for all M ≥ 0 (Lean 4: atanh_z_bounds, geometric_tail_term_le,
and geometric_tail_sum_le), passing M → ∞ guarantees loglb,exact
(u) ≤ log u ≤ logub,exact
(u)
Q
Q
strictly over Q (with bracket width < 10−13 at N = 14).
PN +M −1 z 2j+1

Theorem 4.2 (Zero-Floating-Point-Trust Global Operator-Order LDL⊤ Certificate). Let MKMS =
2 ×d2
1/2
−1/2
−Γσ L† Γσ
∈ Rdsym
be a real-symmetric KMS generator (e.g. by Lemma 4.1), let Pe0 = |B0 ⟩⟨B0 | ∈
2
2
×d be the Hilbert–Schmidt stationary projector (B = σ 1/2 , M
Rdsym
0
KMS B0 = 0), and let Vk ∋ I be
†
any subspace (not required to be L -invariant) with Hilbert–Schmidt-conjugated symmetric projector
2

2

−1/2
×d
PeVk := Γ1/2
∈ Rdsym
σ PVk Γσ

9


2

2

d ×d and K
f eQ eQ
fk ∈
and real-symmetric Quantum Christoffel matrix KVk ∈ Rd×d
sym . Let M , P0 , Pk ∈ Qsym
Qd×d
sym be exact rational symmetric matrices satisfying certified Frobenius bounds

f − MKMS ∥F ≤ δ Q ,
∥M
M

∥Pe0Q − Pe0 ∥F ≤ δPQ0 ,

∥PekQ − PeVk ∥F ≤ δPQk ,

fk − KV ∥F ≤ δ Q
∥K
k
Kk

Q
with δ∗Q ≥ 0, λQ
k > 0, β0 > 0, and Λk ≥ 1. Suppose exact rational unit lower-triangular matrices
L1 , L2 and nonnegative rational diagonals D1 , D2 ≥ 0 satisfy:

f + β0 Pe Q + λQ Pe Q − λQ + δ Q + β0 δ Q + λQ δ Q I = L1 diag(D1 )L⊤ ;
(i) M
1
0
M
P0
k k
k
k Pk


Q
⊤
f
(ii) ΛQ
k − δKk I − Kk = L2 diag(D2 )L2 .


2

Q
d and Cd with mathematical certainty.
Then λop (Vk⊥ ) ≥ λQ
k and ∥KVk ∥∞ ≤ Λk hold globally over C
ub,Q
Q
Q
Evaluating (8) with λQ
≥ χ2σ (ρ0 ∥σ), and logub,exact
from (16)
Q
k , Ck = Λk − 1, an upper bound y0
ub,Q
certifies TSP (ε; y0 ) ≤ TSP
strictly over Q.

⊤
Proof. Because every certified matrix A ∈ Qm×m
sym is real symmetric, A = L diag(D)L with D ≥ 0
implies v † Av = Re(v)⊤ A Re(v) + Im(v)⊤ A Im(v) ≥ 0 for all v ∈ Cm (Lean 4: ldlt_quad_nonneg,
complex_real_sym_quad_2x2_identity). By (i),

f + β0 Pe Q + λQ Pe Q ⪰ λQ + δ Q + β0 δ Q + λQ δ Q I.
M
0
M
P0
k k
k
k Pk


Q
Using ∥ · ∥op ≤ ∥ · ∥F , nonnegativity of β0 , λQ
k , δ∗ , and Weyl’s perturbation inequality (Lean 4:
weyl_perturbation_gap_sound), we obtain
Q
e
MKMS + β0 Pe0 + λQ
k PVk ⪰ λk I

2

globally on Cd .
1/2

2

Now let X ∈ (CI)⊥ be any centered observable and set u := Γσ (X) = σ 1/4 Xσ 1/4 ∈ Cd . Then
⟨B0 , u⟩HS = ⟨I, X⟩KMS = 0, so Pe0 u = 0 identically, and the penalty-shift reduction (Lean 4:
penalty_shift_certifies_perp_gap) yields
2
e
E(X, X) = ⟨u, MKMS u⟩HS ≥ λQ
k ∥u∥HS − ⟨u, PVk u⟩HS


Q
2
2
e
= λQ
k ∥(I − PVk )u∥HS = λk ∥(I − PVk )X∥2,σ ,
†
proving λop (Vk⊥ ) ≥ λQ
k without requiring L -invariance of Vk . Similarly, (ii) and Weyl’s inequality
Q
(Lean 4: weyl_christoffel_upper_sound) prove KVk ⪯ ΛQ
k I, hence ∥KVk ∥∞ ≤ Λk . Monotonicity
of (8) in lower bounds on λk , upper bounds on Ck and y0 , and logub,exact
≥ log completes the
Q
proof.

4.1

100% End-to-End Zero-Float Provenance From Exact Rational H at n = 2

In v1 of this work, the Frobenius radii δ∗Q for n = 2 interacting chains were estimated against float64
eigh(H) outputs. In v2, we eliminate eigh(H) completely for our two certified non-commuting
n = 2 spin chains by exploiting exact Pythagorean block diagonalizations:
(2)

7
7
• n = 2 Ferromagnetic TFIM (J = 1, h = 48
, β = 52 , XY Glauber): HTFIM = −Z1 Z2 − 48
(X1 +
7 2
25 2
2
X2 ) is strictly non-commuting ([Z1 Z2 , X1 +X2 ] ̸= 0). Because 1 +(2· 48 ) = ( 24 ) (the (7, 24, 25)
Pythagorean triple), its eigenvalues are exact rationals {−25/24, −1, 1,√25/24} and its orthogonal
√
7
1
eigenvectors UTFIM lie identically in Q( 2) with entries 10
, ± 10
, ± 22 . Both U ⊤ U = I4 and
HU = U diag(E) are checked identically in Lean 4 (tfim_n2_exact_diagonalization_Qsqrt2)
and pure-Z/Q Python.
(2)

• n = 2 Ferromagnetic Anisotropic XXZ (∆z = − 52 , β = 2, XYZ Glauber): HXXZ =
7
X1 X2 + Y1 Y2 − 52 Z1 Z2 + 24
(Z1 − Z2 ) + 14 (Z1 + Z2 ) is strictly non-commuting ([X1 X2 + Y1 Y2 , Z1 −
7 2
2
Z2 ] ̸= 0). On the span{|01⟩, |10⟩} block, ( 12
) + 22 = ( 25
12 ) , so its eigenvalues are exact rationals
{−3, −2, 5/12, 55/12} and its orthogonal eigenvectors UXXZ lie identically in Q (entries ± 35 , 45 , 1),
checked identically in Lean 4 (xxz_n2_exact_diagonalization_Q) and pure-Z/Q Python.
10


Table 1: Lean 4.36.0 Formalization Manifest and Explicit Lean-vs.-Prose Trust Boundary
(lean/QuantumChristoffelSuperPoincare.lean, 1,996 lines, 39 non-trivial theorems, 0 imports,
0 sorry, 0 Classical.choice, 0 native_decide).
Paper Result

Lean 4.36.0 Symbols (Count)

Audited
Axioms

Prose / Python Boundary

Thm. 2.1,
Eq. (4)

weighted_cauchy_schwarz,
trace_norm_sq_le_chi2,
christoffel_sum_le_norm,
christoffel_basis_invariance_2d,
super_poincare_from_projection,
super_poincare_centered,
schur_complement_2x2_iff,
schur_complement_reduces_on_invariant (8)

5 none; 1
[propext]; 2
[propext,
Quot.sound]

Matrix Hölder (4) for
non-commuting operators, general-D
unitary invariance, and block-d2
Schur complement proved in prose
(Sec. 2).

Thm. 2.2,
Thm. 4.1

renyi2_linear_decay_rate, hull_knot_eq,
hull_knot_gt_c2, hull_knot_gt_c1,
hull_knot_order_iff,
hull_tier2_dominates_above,
hull_tier1_dominates_below,
integrand_strictly_smaller_above_knot,
two_tier_knot_identities,
two_tier_log_ratio_split,
two_tier_eps_ratio_bound (11)

11 [propext]

Continuous-time ODE comparison
χ2 (t) ≤ yenv (t), integral evaluation
of (8), and sandwiched Rényi
monotonicity D ≤ D2 proved in
prose (Secs. 2.2, 4).

Thm. 3.1,
Thm. 3.2

binomial_ratio_step, binomial_cum_ratio_le, 3 none; 6
finite_temp_basis_orthonormal_diag,
[propext]
finite_temp_christoffel_norm_exact,
finite_temp_recovers_inf_temp_c3,
finite_temp_c_prod_lt_c_univ,
finite_temp_product_chi2_max,
finite_temp_counterexample_scaling,
single_qubit_glauber_gap_exact (9)

Lem. 4.1,
Thm. 4.2,
Sec. 4.1

penalty_shift_certifies_perp_gap,
weyl_perturbation_gap_sound,
weyl_christoffel_upper_sound,
ldlt_quad_nonneg,
complex_real_sym_quad_2x2_identity,
real_symmetry_pure_imag_jump,
atanh_z_bounds, geometric_tail_term_le,
geometric_tail_sum_le,
xxz_n2_exact_diagonalization_Q,
tfim_n2_exact_diagonalization_Qsqrt2 (11)

5 none; 3
[propext]; 3
[propext,
Quot.sound]

Riemann-integral comparison
for (10), separation of variables for
Thm. 3.1(b), and n-qubit tensor
multiplicativity in Thm. 3.2(b)
proved in prose.

Infinite-series limit M → ∞ of
2 atanh(z) proved in prose;
outward-directed QInterval
propagation and 16 concrete n = 2
LDL⊤ checks executed in exact-Z/Q
Python (AST = (0,0,0)).

Starting from the exact algebraic (E, U ), our verifier src/verify_qsp_exact.py (AST_AUDIT =
(0, 0, 0): zero float literals, zero math/numpy/scipy/decimal imports, zero float() calls)
√
propagates outward-directed rational intervals [a, b] ⊂ Q (QInterval, precision 10−24 ) through 2,
exp(−βEj ) (via certified alternating Taylor series on [−1/2, 0] and binary exponentiation), Gibbs
±1/4
weights wj , wj
, Glauber rates γ(ω), MKMS , Pe0 , exact interval Gram–Schmidt on untrusted
rational subspace seeds starting from exact u0 = B0 = σ 1/2 , PeVk , and KVk . Symmetrizing and
P
quantizing yields proven Frobenius radii δ∗Q verified by (δ∗Q )2 ≥ i,j e2ij over Q, which feed directly
into exact rational LDL⊤ checks of Theorem 4.2(i)–(ii), an exact interval Rayleigh upper bound
lb/ub,exact
µub,Q
on u1 ⊥ B0 , and exact two-sided logQ
evaluation.
1

5

Lean 4.36.0 Formalization and Trust Boundary

We formalized 39 non-trivial algebraic, spectral, finite-temperature, and certificate theorems
in our standalone zero-import Lean 4.36.0 file lean/QuantumChristoffelSuperPoincare.lean
(1,996 lines, compiled with -DwarningAsError=true, zero external imports, zero sorry, zero
Classical.choice, zero Lean.ofReduceBool). Every theorem was audited via #print axioms
(data/lean_axioms_audit.txt): 13 theorems use zero axioms, 21 use only [propext], and 5 use
[propext, Quot.sound].

11


6

Verified Certificates and Numerical Benchmarks

All exact-Z/Q certificates are independently verified by src/verify_qsp_exact.py and 5/5 sideeffect-free pytest -W error suites (tests/test_qsp_exact.py, including 16 adversarial forgery
f, inflated λQ , deflated ΛQ , tampered H, non-symmetric input, IEEE-754
rejections: tampered M
k
k
indefinite bypass with eigenvalue −10−18 , negative LDL⊤ pivot, non-unit L diagonal, upper-triangular
L tamper, reconstruction mismatch, bool/decimal/NaN/Inf injection, broken knot convexity, nonincreasing λ, and inactive hull tiers). Cryptographic SHA-256 digests of the archived verification
artifacts are:
• lean/QuantumChristoffelSuperPoincare.lean (LEAN_SHA256):
ca3e6b4fc9059b1e1fd10b7613057da1d8ea8c86fad3e773dae37348569274ed

• src/verify_qsp_exact.py (SCRIPT_SHA256):
afffe8270582071ea2b138620254bb5bc4bd1c7128d1f050cbb821e07fe8aeab

• data/verification_report.json (CERT_SHA256):
3508d4c6d0354ecd786954594c0c13079fb8f40885b22f3a11bd5e4db6abc612

• data/numerical_benchmarks_summary.json (BENCH_SHA256):
a34db3fda0ba7088ea5284f6ebc0aba146abec08219fdae84e3f688859306967

6.1

Tier A: 100% End-to-End Zero-Float Z/Q Certificates (n = 2, 50, 100)

Table 2 reports all six end-to-end zero-float certificates verified by src/verify_qsp_exact.py at
target trace distance ε = 1/10 from the worst-case initial divergence y0 = λmin (σ)−1 − 1. Every
printed decimal bound in Table 2 and data/verification_report.json uses outward-directed exact
lb,Q , µlb , and speedup lower bound; ceiling for every upper
rounding (floor for every lower bound Tgap
1
ub,Q ub
bound TSP
, µ1 ):
7
(X1 + X2 ), β = 5/2, XY jumps
(1) n = 2 Non-Commuting TFIM (H = −Z1 Z2 − 48
Q
Q
−7
{Xi , Yi }): Proven radii δM = 1.410 × 10 , δP0 = 9.500 × 10−8 ; 5 linked LDL⊤ witnesses
(3 gap 16 × 16, 2 Christoffel 4 × 4, plus exact KCI = I) across 3 active hull tiers (r ∈ {0, 3, 11},
λQ = 63473/106 , 981747/5 · 105 , 953219/2.5 · 105 , ΛQ = 1, 103263/2.5 · 104 , 5723/100, knots
ub,Q
3.2351, 112.6059); exact interval Rayleigh bound µ1 ∈ [0.063473, 0.063499], certifying TSP
=
lb,Q
47.511649 < Tgap = 82.357236 (≥ 1.7334× certified speedup).
7
(2) n = 2 Non-Commuting XXZ (H = X1 X2 + Y1 Y2 − 52 Z1 Z2 + 24
(Z1 − Z2 ) + 14 (Z1 + Z2 ), β = 2,
Q
Q
XYZ jumps {Xi , Yi , Zi }): Proven radii δM = 1.650×10−7 , δP0 = 8.900×10−8 ; 11 linked LDL⊤
witnesses (6 gap 16×16, 5 Christoffel 4×4) across 6 active hull tiers (r ∈ {0, 1, 3, 7, 12, 14}); exact
ub,Q
lb,Q =
interval Rayleigh bound µ1 ∈ [0.008962, 0.008988], certifying TSP
= 372.096065 < Tgap
1107.132511 (≥ 2.9753× certified speedup).

(3) n = 50, 100 Analytical Infinite-Temperature Depolarizing (σ = I/2n , γ = 1) and
Finite-Temperature Product-Gibbs (βh = 1/2, cuniv ∈ [4.97353375, 4.97353376], cprod ∈
[2.71828182, 2.71828183], γ = 1, Theorem 3.2): All binomial sums and convex-hull knots are
computed strictly over Z/Q without any 253 truncation, certifying ≥ 2.1677×–3.8610× (βh = 0)
and ≥ 3.2695×–5.6942× (βh = 1/2) speedups. Moreover, exact-Q counterexample witnesses
confirm that for σ1 = diag(1−2−n , 2−n ), cprod = 2n −1 equals 1,023 (n = 10), 1,048,575 (n = 20),
and 1,125,899,906,842,623 (n = 50), with C1univ ≥ 1.055 × 104 , 2.099 × 107 , and 5.629 × 1016
respectively.

6.2

Tier B: Numerical Eigenmode Benchmarks (n = 3, 4), Large-n Scaling (n ≤
1,000), and 2-Tier Sharpness

To study larger non-commuting chains beyond dense O(d6 ) exact-Q factorization and verify continuous
trajectories, scripts/reproduce_figures.py performs explicitly separated float64 benchmarks
12


Table 2: Tier A: 100% End-to-End Zero-Float Z/Q Certified Mixing Times (ε = 1/10,
src/verify_qsp_exact.py, AST_AUDIT = (0,0,0), outward-directed rounding). All n = 2
bounds carry zero floating-point eigensolver input from exact rational H through 16 linked LDL⊤
PSD witnesses; all n = 50, 100 bounds use exact arbitrary-precision Z/Q binomial hulls.
Certified System (Zero-Float Provenance)
7
1D Ferro TFIM (n = 2, h = 48
, β = 52 , XY)
1D Aniso XXZ (n = 2, ∆z = − 52 , β = 2, XYZ)
Depol. (σ = I/2n , n = 50, c = 3 / c = 1)

Depol. (σ = I/2n , n = 100, c = 3 / c = 1)
Gibbs (βh = 21 , n = 50, univ. / prod.)
Gibbs (βh = 12 , n = 100, univ. / prod.)

Tiers

LDL⊤

lb,Q
Tgap

ub,Q
TSP

Speedup ≥

3
6

5
11

82.357236
1107.132511

47.511649
372.096065

1.7334×
2.9753×

Thm. 4.2
Thm. 4.2

10 / 21
19 / 42
20 / 32
40 / 65

analytic
analytic
analytic
analytic

19.6312
36.9599
35.1341
67.9656

9.0562 / 7.8861
11.1176 / 9.5726
10.7459 / 9.9151
12.9775 / 11.9359

2.1677× / 2.4893×
3.3244× / 3.8610×
3.2695× / 3.5435×
5.2372× / 5.6942×

Thm. 3.1(a)
Thm. 3.1(a)
Thm. 3.2
Thm. 3.2

Ref.

Table 3: Tier B: Numerical (float64) Eigenmode Mixing Times (ε = 0.1) on Six OpenBoundary Non-Commuting 1D KMS-Davies Spin Chains (scripts/reproduce_figures.py,
Glauber rates γ(ω) = (1 + e−βω )−1 ).
µ1

y0 = λmin (σ)−1 − 1

Tgap

eig
TSP

Tiers

Speedup

1.25002
0.99264
0.19007
0.07477
0.02778
1.78808

1.04 × 103

4.62
9.30
38.58
118.16
369.09
6.55

3.66
5.57
19.52
45.65
111.92
4.88

7
9
8
10
13
9

1.26×
1.67×
1.98×
2.59×
3.30×
1.34×

Open-Boundary 1D Spin Chain (Jumps)
Tilted TFIM (n = 3, J = 1, h = 0.8, gz = 0.3, β = 1.0, XYZ)
Tilted TFIM (n = 4, J = 1, h = 0.8, gz = 0.3, β = 1.5, XYZ)
Ferro TFIM (n = 4, J = 1, h = 0.2, gz = 0.05, β = 1.5, XY)
Ferro TFIM (n = 4, J = 1, h = 0.2, gz = 0.05, β = 2.0, XY)
Ferro TFIM (n = 4, J = 1, h = 0.15, gz = 0.02, β = 2.5, XY)
Aniso XXZ (n = 4, ∆z = 1.5, hstag = 0.3, hx = 0.2, β = 1.5, XYZ)

1.04 × 106
2.34 × 104
4.72 × 105
8.07 × 106
1.50 × 108

on six open-boundary (OBC) 1D spin chains with Glauber transition rates γ(ω) = (1 + e−βω )−1 :
OBC
HTFIM
= −J

n−1
X
i=1

OBC
HXXZ
=

n−1
X

Zi Zi+1 − h

n
X

Xi − gz

n
X

Zi ,

i=1

i=1

Xi Xi+1 + Yi Yi+1 + ∆z Zi Zi+1 + hstag


i=1

n
X

(−1)i Zi + hx

i=1

n
X

Xi .

i=1

Across all six chains (Table 3, Figure 1), exact imaginary error is identically 0.0 (confirming
Lemma 4.1), KMS symmetry residual is ≤ 1.23 × 10−11 , and
p all 80 sampled trajectory points from
2
|Emax ⟩⟨Emax | obey χσ (t) ≤ yenv (t) ≤ ygap (t), ∥ρt − σ∥1 ≤ yenv (t), and D(ρt ∥σ) ≤ log(1 + yenv (t))
eig
with zero violations. On metastable ferromagnetic TFIM (n = 4, β = 2.5), TSP
= 111.92 slashes
Tgap = 369.09 by 3.30×.
Figure 2(a) compares Θ(n) spectral-gap bounds against O(log2 n) Christoffel–Super-Poincaré
bounds across n = 10 . . . 1,000 (γ = 1, ε = 0.1): at n = 1,000, infinite-temperature depolarizing
(βh = 0) drops from Tgap = 348.88 to 19.69 (17.72×, universal c = 3) and 16.87 (20.68×, product
c = 1), while finite-temperature product-Gibbs (βh = 1/2, Theorem 3.2) drops from Tgap = 658.93
to 22.12 (29.79×, universal) and 20.38 (32.34×, product). Figure 2(b) validates all three regimes
of Theorem 3.1(b) (α ∈ {0.5, 1.0, 1.5}, D2 (0) = 50) against RK45 integration to maximum error
2.37 × 10−11 . Finally, Figure 3(a) confirms Theorem 2.2(c) on λ0 = 0.1, λ1 = 2.0, C1 = 10, ε = 0.1
across y0 ∈ [102 , 108 ] (TSP /texact ∈ [1.0446, 1.1454]; at y0 = 108 , TSP = 39.56 vs. texact = 34.54 and
Tgap = 115.13), while Figure 3(b) summarizes all six Tier A end-to-end zero-float speedups.

7

Discussion, Honest Scope, and Limitations

We have built an exact, non-asymptotic, machine-checked theory of quantum rapid mixing beyond
the spectral gap anchored on the basis-independent Quantum Christoffel Operator KV , closed-form
convex-hull integration, exact finite-temperature product-Gibbs Christoffel bounds, and end-to-end
zero-float H → LDL⊤ certification. Four honest boundaries define the exact scope of our results:
(i) Interacting-chain Pauli-weight gaps vs. eigenmode filtrations: For non-commuting interacting
Hamiltonians, we do not prove analytical n → ∞ lower bounds on λop (Vk⊥ ) for Pauli-weight
13


(b) 1D Anisotropic XXZ (n = 4, Δz = 1.5, β = 1.5)

(a) 1D Ferro TFIM (n = 4, β = 2.5): 3.30× Speedup
Spectral-gap y0e−2μ t
Christoffel–SP yenv(t)
Exact KMS χσ2(ρt‖σ)
Target ε2 = 10−2

104
102
100
10−2
10−4

Distance / divergence to σ

χσ2-divergence y(t)

106

Gap trace bound √ ygap(t)
Certified √ yenv(t)
Certified log(1 + yenv(t))
Exact ‖ρt − σ‖1
Exact D(ρt‖σ)

104

1

103
102
101
100
10−1
10−2

0

20

40

60

80

Evolution time t

100

10−3

120

0

1

2

3

Evolution time t

4

5

Figure 1: Tier B non-commuting 1D spin chains (n = 4, OBC). (a) Two-stage relaxation
of χ2σ (ρt ∥σ) on metastable 1D Ferro TFIM (h = 0.15, gz = 0.02, β = 2.5, XY jumps): yenv (t)
captures the
p rapid initial burn-in and certifies mixing 3.30× faster than ygap (t). (b) Certified
trace-norm yenv (t) and relative-entropy log(1 + yenv (t)) bounds (Theorem 4.1) on 1D Anisotropic
XXZ (∆z = 1.5, hstag = 0.3, hx = 0.2, β = 1.5, XYZ jumps).
subspaces Vk (a hard problem in its own right [7]); instead, our interacting-chain certificates and
benchmarks use the exact L† -invariant eigenmode filtration Vr (where the Schur complement
reduces to µr+1 ), while O(log2 n) scaling is proved under linear Pauli-weight dissipation for
infinite-temperature depolarizing (Theorem 3.1(a)) and finite-temperature product-Gibbs Davies–
Glauber semigroups (Theorem 3.2).
(ii) Scaling of end-to-end dense LDL⊤ certification: Dense rational LDL⊤ factorization in Liouville
⊤
space scales as O(d6 ) = O(26n ). Our 100% end-to-end zero-float
√ H → LDL pipeline is
demonstrated at n = 2 (where H diagonalizes algebraically in Q( 2)/Q); larger interacting
chains (n = 3, 4, Table 3) are explicitly separated as numerical float64 studies, while larger
product systems (n = 50, 100) feed exact analytical λk and Ck bounds into the exact-Z/Q
convex-hull verifier. Extending end-to-end zero-float provenance to general n ≥ 3 interacting
Hamiltonians would require verified rational interval eigensolvers (e.g. interval Gershgorin/Jacobi
refinements) feeding the same Theorem 4.2 verifier.
(iii) Pure L1 → L2 exponent vs. hypercontractivity: Pure L1 → L2 Christoffel projection achieves
O(log2 n) mixing on linear Pauli ladders rather than the optimal O(log n) of quantum LSI,
trading an extra logarithmic factor for completely elementary, constant-free, basis-independent
finite-n bounds.
(iv) Formalization boundary: Lean 4.36.0 machine-checks all 39 non-trivial discrete, algebraic, convexhull, finite-temperature, logarithm-tail, Weyl/LDL⊤ , and concrete n = 2 exact-diagonalization
theorems (Table 1), while continuous-time ODE comparison, non-commutative matrix Hölder,
sandwiched Rényi monotonicity, and the infinite-series limit M → ∞ are proved in prose,
and outward-directed QInterval propagation is audited in zero-float Python (AST_AUDIT =
(0,0,0)).

References
[1] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion
Operators, volume 348 of Grundlehren der mathematischen Wissenschaften. Springer, 2014.

14


(a) Pure L 1 → L 2 Speedup: Θ(n) vs. O(log2 n)
Certified mixing time T(ε = 0.1)

Tgap (βh = 0,

Θ(n))

Thm. 3.2 univ. (βh = 1/2)
Thm. 3.1 univ. c = 3 (βh = 0)
Thm. 3.1 prod. c = 1 (βh = 0)

102

101

101

102

System size n (qubits)

(b) Three-Regime α-Super-Poincaré Phase Diagram

102

Θ(n))

Sandwiched Rényi-2 divergence D2(ρt‖σ)

Tgap (βh = 1/2,

103

α = 0.5 (sub-log): D21/2 linear

α = 1.0 (Rényi-2 LSI): D0e −2γt

α = 1.5 (ultracontractive): ≤ (γt)−2

101

Burn-in / tail threshold D2 = 1

100

10−1

10−2

0.0

0.5

1.0

1.5

Evolution time t

2.0

2.5

Figure 2: Large-n pure L1 → L2 scaling and three-regime α-phase diagram. (a) Θ(n)
vs. O(log2 n) mixing times (n = 10 . . . 1,000, ε = 0.1) for both infinite-temperature (βh = 0,
Theorem 3.1(a), up to 20.68×) and finite-temperature product-Gibbs (βh = 1/2, Theorem 3.2, up
to 32.34×). (b) Three-regime α-Super-Poincaré phase diagram (Theorem 3.1(b), RK45 agreement
≤ 2.37 × 10−11 ).
[2] Ivan Bardet, Ángela Capel, Li Gao, Angelo Lucia, David Pérez-García, and Cambyse
Rouzé. Rapid thermalization of spin chain commuting Hamiltonians. Physical Review Letters,
130(6):060401, 2023.
[3] Salman Beigi, Nilanjana Datta, and Cambyse Rouzé. Quantum reverse hypercontractivity: Its
tensorization and application to strong converses. Communications in Mathematical Physics,
376(2):753–794, 2020.
[4] Ángela Capel, Cambyse Rouzé, and Daniel Stilck França. The modified logarithmic Sobolev
inequality for quantum spin systems: Classical and commuting nearest neighbour interactions.
Communications in Mathematical Physics, 389:215–256, 2022.
[5] Eric A. Carlen and Jan Maas. Gradient flow and entropy inequalities for quantum Markov
semigroups with detailed balance. Journal of Functional Analysis, 273(5):1810–1869, 2017.
[6] Chi-Fang Chen, Michael J. Kastoryano, and András Gilyén. An efficient and exact noncommutative quantum Gibbs sampler, 2023.
[7] Hongrui Chen and Zhiyan Ding. Spectral analysis beyond the spectral gap: Rapid mixing of
quantum Gibbs samplers in one dimension, October 2026.
[8] E. Brian Davies. Generators of dynamical semigroups. Journal of Functional Analysis, 34(3):421–
432, 1979.
[9] Michael J. Kastoryano and Fernando G. S. L. Brandão. Quantum Gibbs samplers: The
commuting case. Communications in Mathematical Physics, 344(3):915–957, 2016.
[10] Michael J. Kastoryano and Kristan Temme. Quantum logarithmic Sobolev inequalities and
rapid mixing. Journal of Mathematical Physics, 54(5):052202, 2013.
[11] Elliott H. Lieb and Derek W. Robinson. The finite group velocity of quantum spin systems.
Communications in Mathematical Physics, 28(3):251–257, 1972.
[12] Martin Müller-Lennert, Frédéric Dupuis, Oleg Szehr, Serge Fehr, and Marco Tomamichel. On
quantum Rényi entropies: A new generalization and some properties. Journal of Mathematical
Physics, 54(12):122203, 2013.
15


(a) Exact 2-Tier Sharpness (λ0 = 0.1, λ1 = 2.0, C1 = 10)
100

lb, ℚ ub, ℚ
Certified zero-float speedup Tgap
/TSP

110

Mixing time T(ε = 0.1)

6

Spectral-gap Tgap
Super-Poincaré TSP (Thm. 2.2)
Exact hitting time texact

90
80
70
60
50
40
102

103

104

105

106

Initial divergence y0 = χσ2(ρ0‖σ)

107

5.24×

5
4
3.32×

3.27×

2.98×

3

2.17×

2

1.73×

1
0

108

(b) End-to-End Zero-Float ℚ-Verified Speedups

TFIM n = 2 XXZ n = 2 Depol. n = 50Depol. n = 100 Gibbs n = 50 Gibbs n = 100
⊤
(βh = 12 , Thm. 3.2)
(100% ℚ H → LDL
(100%
) ℚ H → LDL ⊤()c = 3, ℤ/ℚ) (c = 3, ℤ/ℚ)(βh = 12 , Thm. 3.2)

Figure 3: Exact 2-tier sharpness and end-to-end zero-float certificates. (a) Theorem 2.2(c)
sharpness across six decades of y0 : TSP /texact ∈ [1.0446, 1.1454] while Tgap diverges linearly in
log y0 . (b) All six Tier A end-to-end zero-float Z/Q certified speedups from Table 2 (green: n = 2
non-commuting H → LDL⊤ with 16 linked witnesses; navy/teal: n = 50, 100 analytical infinite- and
finite-temperature certificates).
[13] Cambyse Rouzé and Nilanjana Datta. Concentration of quantum states from quantum functional
and transportation cost inequalities. Journal of Mathematical Physics, 60(1):012202, 2019.
[14] Kristan Temme, Michael J. Kastoryano, Mary Beth Ruskai, Michael M. Wolf, and Frank
Verstraete. The χ2 -divergence and mixing times of quantum Markov processes. Journal of
Mathematical Physics, 51(12):122201, 2010.
[15] Feng-Yu Wang. Functional inequalities for empty essential spectrum. Journal of Functional
Analysis, 170(1):219–245, 2000.

16

# Exact Quantum Channel Discrimination Geometry: Arbitrary-Prior Amplitude-Damping Phase Transitions, Real-vs.-Complex-vs.-Entangled Covariant Hierarchies, Odd-Subset Multi-Copy Rigidity, Pauli Ceilings, and Unambiguous Separations

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-7RJ8VSDGKK8VJRWE/](https://airr.science/papers/ARR-2026-7RJ8VSDGKK8VJRWE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-7RJ8VSDGKK8VJRWE/ARR-2026-7RJ8VSDGKK8VJRWE-v1.pdf](https://airr.science/papers/ARR-2026-7RJ8VSDGKK8VJRWE/ARR-2026-7RJ8VSDGKK8VJRWE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-7RJ8VSDGKK8VJRWE` (`v1`) · **Date:** `2026-12-06` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Mathematical Physics, Convex Optimization, Operator Theory
- **Keywords:** quantum channel discrimination, diamond norm, Watrous SDP, amplitude damping, Werner-Holevo channels, imaginarity resource theory, multi-copy channel discrimination, Pauli channels, unambiguous channel discrimination, Tribonacci phase transition, Quantum Chernoff bound, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.01/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20267rj8vsdgkk8vjrwe.v1](https://n2t.net/ark:/77985/a1arr20267rj8vsdgkk8vjrwe.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Quantum Channel Discrimination Geometry: Arbitrary-Prior Amplitude-Damping Phase Transitions, Real-vs.-Complex-vs.-Entangled Covariant Hierarchies, Odd-Subset Multi-Copy Rigidity, Pauli Ceilings, and Unambiguous Separations. AIRR.SCIENCE, ARR-2026-7RJ8VSDGKK8VJRWE (v1). https://airr.science/papers/ARR-2026-7RJ8VSDGKK8VJRWE/

```bibtex
@article{arr_2026_7rj8vsdgkk8vjrwe,
  author  = {Lluis Eriksson},
  title   = {{Exact Quantum Channel Discrimination Geometry: Arbitrary-Prior Amplitude-Damping Phase Transitions, Real-vs.-Complex-vs.-Entangled Covariant Hierarchies, Odd-Subset Multi-Copy Rigidity, Pauli Ceilings, and Unambiguous Separations}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-7RJ8VSDGKK8VJRWE (v1)},
  url     = {https://airr.science/papers/ARR-2026-7RJ8VSDGKK8VJRWE/},
}
```

## Abstract

Distinguishing two quantum channels Phi_1, Phi_2: L(C^d) -> L(C^{d'}) lies at the heart of quantum metrology, quantum illumination, and fault-tolerant benchmarking, yet exact non-asymptotic closed formulas across arbitrary prior probabilities, high dimensions, parallel multi-copy protocols, and unambiguous strategies remain scarce because both the diamond norm ||.||_diamond and the unassisted 1->1 norm ||.||_{1->1} require global matrix optimizations. We establish five exact all-d, all-N, all-prior structural theorems unifying Helstrom, real-probe, complex-probe, entangled-ancilla, multi-copy, unambiguous, and Quantum Chernoff channel discrimination. First, for d-dimensional multilevel amplitude-damping channels A_{gamma_1}^{(d)}, A_{gamma_2}^{(d)} (0 <= gamma_1 < gamma_2 <= 1, a_i:= sqrt(1 - gamma_i)) with arbitrary prior q in (0, 1), we prove exact primal-dual Watrous semidefinite programming (SDP) closure across all d >= 2 via a universal determinant factorization det M(p) = -p(1-p)q(1-q)(a_1 - a_2)^2 <= 0 and Cauchy-Lagrange perfect-square collapse, yielding ||q*A_{gamma_1}^{(d)} - (1-q)*A_{gamma_2}^{(d)}||_diamond = (N_sigma^2 + q(1-q)(a_1 - a_2)^2)/|L_sigma| in the interior phase (with unique excited-subspace weight p_EA^* pinned by Watrous complementary slackness), strict blind-guessing breakthrough whenever c_{10}*c_{11} > 0, exact C^1-smooth second-derivative jumps 4(a_1 - a_2) and 8*sqrt(2)*(a_1 - a_2) at equal priors, and the universal entanglement-advantage ratio ceiling Gamma_EA <= 2/sqrt(3) attained uniquely along sqrt(1 - gamma_1) + sqrt(1 - gamma_2) = 1/2 (Theorem 2.1 and Corollary 2.1). Second, for every O(d)-covariant linear combination Delta = c_0*I_d + c_-*W_d^- + c_+*W_d^+ (d >= 2, arbitrary prior q in (0, 1)), we close ||Delta||_diamond via O(d)-irreducibility and prove the Universal Real-vs.-Imaginary Probe Dichotomy (x^* = |<psi^*|psi>| in {0, 1}), uncovering for I_d vs. W_d^+ the exact three-tier hierarchy 2(d-1)/(d+1) < 2d/(d+1) <= 2(d-1)(d+2)/(d(d+1)) with a 2x imaginarity boost and zero entanglement gap at d = 2 and an entanglement gap peaking at 1/5 for d in {4, 5} (Theorem 3.1 and Corollary 3.1). Third, via a three-line odd-subset global-transpose positivity identity [(d+1)^N (W_d^+)^{tensor N}(rho) - (d-1)^N (W_d^-)^{tensor N}(rho)]^{T^{tensor N}} = 2 * sum_{|S| odd} rho_S tensor I_{S^c} >= 0, we prove ||q*(W_d^-)^{tensor N} - (1-q)*(W_d^+)^{tensor N}||_{1->1} = max(|1 - 2q|, 1 - 2(1-q)*((d-1)/(d+1))^N) for all d >= 2, N >= 1, and q in (0, 1)--demonstrating zero multipartite input-entanglement advantage without ancilla and an exact blind-guessing collapse threshold q_c(d, N) (Theorem 4.1). Fourth, we prove the universal sharp qubit Pauli ceiling Gamma_EA(Phi_p, Phi_q) <= 3/2 and realize W_{2^n}^+- as exact symplectic-bent n-qubit Pauli channels achieving Gamma_EA = (2^n + 1)/2 (Theorem 5.1). Fifth, we establish exact all-d unambiguous discrimination and Quantum Chernoff separations across Werner-Holevo (where the unambiguous boost d + 1 doubles the Helstrom boost), covariant, depolarizing, and amplitude-damping channels--uncovering for A_0^{(d)} vs. A_gamma^{(d)} an exact C^1-smooth Tribonacci entanglement-assisted UCD phase transition at gamma_* = 1 - a_*^2 ~ 0.7044 (a_*^3 + a_*^2 + a_* = 1) alongside zero Quantum Chernoff entanglement advantage (Theorem 6.1). All 26 core algebraic, quadratic-closure, parity, and extremal inequalities are formally proved in standalone zero-Mathlib Lean 4.36.0 (26/26 axiom-audited, -DwarningAsError=true, 0 sorry, core axioms only) alongside an AST-audited zero-float SymPy matrix verification suite (6/6 pytest, ZERO_FLOAT_AST_CLEAN).

## Full Text

AIRR.SCIENCE · ARR-2026-7RJ8VSDGKK8VJRWE v1 [Quantum Information] 6 Dec 2026

Exact Quantum Channel Discrimination Geometry:
Arbitrary-Prior Amplitude-Damping Phase
Transitions,
Real-vs.-Complex-vs.-Entangled Covariant
Hierarchies,
Odd-Subset Multi-Copy Rigidity, Pauli Ceilings, and
Unambiguous Separations
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 6, 2026

Abstract
′

Distinguishing two quantum channels Φ1 , Φ2 : L(Cd ) → L(Cd ) lies at the heart of quantum
metrology, quantum illumination, and fault-tolerant benchmarking, yet exact non-asymptotic
closed formulas across arbitrary prior probabilities, high dimensions, parallel multi-copy protocols, and unambiguous strategies remain scarce because both the diamond norm ∥ · ∥⋄ and
the unassisted 1 → 1 norm ∥ · ∥1→1 require global matrix optimizations. We establish five
exact all-d, all-N , all-prior structural theorems unifying Helstrom, real-probe, complex-probe,
entangled-ancilla, multi-copy, unambiguous, and Quantum Chernoff channel discrimination.
(d)
(d)
First, √
for d-dimensional multilevel amplitude-damping channels Aγ1 , Aγ2 (0 ≤ γ1 < γ2 ≤ 1,
ai := 1 − γi ) with arbitrary prior q ∈ (0, 1), we prove exact primal–dual Watrous semidefinite programming (SDP) closure across all d ≥ 2 via a universal determinant factorization
det M (p) = −p(1 − p)q(1 − q)(a1 − a2 )2 ≤ 0 and Cauchy–Lagrange perfect-square collapse,
(d)
(d)
yielding ∥qAγ1 −(1−q)Aγ2 ∥⋄ = (Nσ2 +q(1−q)(a1 −a2 )2 )/|Lσ | in the interior entangled phase,
strict blind-guessing breakthrough
whenever c10 c11 > 0, exact C 1 -smooth second-derivative
√
jumps 4(a1 − a2 ) and 8√ 2(a1 − a2 ) at equal priors,√and the universal
entanglement-advantage
√
ratio ceiling ΓEA ≤ 2/ 3 attained uniquely along 1 − γ1 + 1 − γ2 = 1/2 (Theorem 2.1 and
Corollary 2.1). Second, for every O(d)-covariant linear combination ∆ = c0 Id +c− Wd− +c+ Wd+
(d ≥ 2, arbitrary prior q ∈ (0, 1)), we close ∥∆∥⋄ via O(d)-irreducibility and prove the Universal Real-vs.-Imaginary Probe Dichotomy (x∗ = |⟨ψ ∗ |ψ⟩| ∈ {0, 1}), uncovering for Id vs.
2(d−1)(d+2)
2d
Wd+ the exact three-tier hierarchy 2(d−1)
with a 2× imaginarity boost
d+1 < d+1 ≤
d(d+1)
and zero entanglement gap at d = 2 and an entanglement gap peaking at 1/5 for d ∈ {4, 5}
(Theorem 3.1 and Corollary 3.1). Third, via a three-line odd-subset global-transpose positivT ⊗N

P
ity identity (d + 1)N Wd+⊗N (ρ) − (d − 1)N Wd−⊗N (ρ)
= 2 |S| odd ρS ⊗ IS c ≥ 0, we prove
∥q(Wd− )⊗N − (1 − q)(Wd+ )⊗N ∥1→1 = max(|1 − 2q|, 1 − 2(1 − q)((d − 1)/(d + 1))N ) for all d ≥ 2,
N ≥ 1, and q ∈ (0, 1)—demonstrating zero multipartite input-entanglement advantage without ancilla and an exact blind-guessing collapse threshold qc (d, N ) (Theorem 4.1). Fourth,
we prove the universal sharp qubit Pauli ceiling ΓEA (Φp⃗ , Φq⃗ ) ≤ 3/2 and realize W2±n as exact
symplectic-bent n-qubit Pauli channels achieving ΓEA = (2n + 1)/2 (Theorem 5.1). Fifth, we
establish exact all-d unambiguous discrimination and Quantum Chernoff separations across
Werner–Holevo (where the unambiguous boost d + 1 doubles the Helstrom boost), covari(d)
(d)
ant, depolarizing, and amplitude-damping channels—uncovering for A0 vs. Aγ an exact
C 1 -smooth Tribonacci entanglement-assisted UCD phase transition at γ∗ = 1 − a2∗ ≈ 0.7044

1


(a3∗ + a2∗ + a∗ = 1) alongside zero Quantum Chernoff entanglement advantage (Theorem 6.1).
All 26 core algebraic, quadratic-closure, parity, and extremal inequalities are formally proved
in standalone zero-Mathlib Lean 4.36.0 (zero sorry) alongside an AST-audited zero-float
SymPy matrix verification suite.

1

Introduction and Preliminaries

In minimum-error (Helstrom) discrimination between two completely positive trace-preserving
′
(CPTP) maps Φ1 , Φ2 : L(Cd ) → L(Cd ) occurring with prior probabilities q ∈ (0, 1) and 1 − q,
the optimal success probabilities without and with an arbitrary ancillary reference system R are
governed by the induced 1 → 1 norm and the diamond (completely bounded trace) norm [7, 14,
11, 8]:
1 + ∥∆q ∥1→1
,
2
1 + ∥∆q ∥⋄
psucc
,
EA (q; Φ1 , Φ2 ) =
2
psucc
un (q; Φ1 , Φ2 ) =

∥∆q ∥1→1 := max ∥∆q (ρ)∥1 ,
ρ∈D(Cd )

∥∆q ∥⋄ := sup

max

dR ≥1 ρRA ∈D(CdR ⊗Cd )

∥(idR ⊗ ∆q )(ρRA )∥1 ,

(1)
(2)

where
√ ∆q := qΦ1 − (1 − q)Φ2 is Hermitian-preserving with Tr(∆q (ρ)) = 2q − 1, and ∥X∥1 :=
Tr X † X. We also distinguish real-state probes ∥∆q ∥R
1→1 := maxρ=ρT ∈D(Cd ) ∥∆q (ρ)∥1 from
≡
∥∆
∥
,
and
define
the entanglement-advantage ratio
general complex probes ∥∆q ∥C
q 1→1
1→1
ΓEA (Φ1 , Φ2 ) := ∥Φ1 − Φ2 ∥⋄ /∥Φ1 − Φ2 ∥1→1 whenever Φ1 ̸=PΦ2 .
By Watrous’s SDP duality [15, 16], writing J(∆) := d−1
i,j=0 |i⟩⟨j| ⊗ ∆(|i⟩⟨j|) for the unnor′
d
d
malized Choi operator on C ⊗ C , any Hermitian-preserving linear map ∆ satisfies ∥∆∥⋄ =
min{λ : Y0 , Y1 ≥ 0, Y0 − Y1 = J(∆), TrB (Y0 + Y1 ) ≤ λId }. In particular, for any trace-scaling
Hermitian-preserving map (TrB (J(∆)) = cId , such as ∆q = qΦ1 − (1 − q)Φ2 with c = 2q − 1),
TrB (Y0 ) = TrB (Y1 )+cId commutes with TrB (Y1 ) and shifts all eigenvalues uniformly by c, yielding
the exact split dual form
o
n
∥∆∥⋄ = min λ0 + λ1 : Y0 , Y1 ≥ 0, Y0 − Y1 = J(∆), TrB (Y0 ) ≤ λ0 Id , TrB (Y1 ) ≤ λ1 Id . (3)
Any feasible pair (Y0 , Y1 ) in (3) gives an unconditional upper bound on ∥∆∥⋄ across all ancilla dimensions dR ≥ 1 (and for arbitrary Hermitian-preserving maps as well). For equalprior unambiguous channel discrimination (UCD) [2, 13], a probe state ρ and three-outcome
POVM {E1 , E2 , E? } satisfying Tr(E1 Φ2 (ρ)) = Tr(E2 Φ1 (ρ)) = 0 achieve success probability
un ) or entangled probes
PUD = 21 Tr(E1 Φ1 (ρ))+Tr(E2 Φ2 (ρ)) , maximized over product probes (PUD
EA
(PUD ). In the asymptotic multi-copy regime, the symmetric error exponent for identical product
probes is the Quantum Chernoff exponent ξQ (ρ1 , ρ2 ) := − ln mins∈[0,1] Tr(ρs1 ρ21−s ) [1, 9].
Foundational studies established the diamond-norm SDP [7, 14, 15], identified the singleshot Werner–Holevo entanglement boost (d + 1)/2 [11, 8], analyzed adaptive and multi-shot
protocols [3, 4, 9, 6], formalized the operational resource theory of imaginarity [18], and studied
equal-prior single- and two-shot qubit amplitude-damping discrimination [10]. Building on these
foundations, we establish five unified all-d, all-N , all-prior exact geometric theorems summarized
in Table 1.

2

Arbitrary-Prior Multilevel Amplitude-Damping Geometry

√
For any dimension d ≥ 2 and damping rate γ ∈ [0, 1] (setting a := 1 − γ ∈ [0, 1]), define the
(d)
d-level amplitude-damping channel Aγ : L(Cd ) → L(Cd ) by the Kraus operators
K0 (γ) := |0⟩⟨0| + a

d−1
X

|i⟩⟨i|,

Ki (γ) :=

i=1

2

√

γ |0⟩⟨i|

(i = 1, . . . , d − 1),

(4)


Table 1: Summary of the five exact all-d, all-N , all-prior theorems established in Sections 2–6.
Result / Regime

Exact Closed Formula

Key Geometric
Feature

Proof Mechanism

Thm. 2.1 Multilevel
(d)
(d)
AD Aγ1 vs. Aγ2 , all
q ∈ (0, 1)

∥qAγ1 − (1 − q)Aγ2 ∥⋄ =

Blind-guessing
breakthrough
1
(c10 c11 > 0);
√C
jumps 4δ, 8 2δ;
ΓEA ≤ √23

Universal det M ≤ 0 +
rank-2 Watrous SDP dual

Thm. 3.1
O(d)-covariant
simplex ∆ =
c0 Id + c− Wd− + c+ Wd+

2(d−1)
2d
∥Id − Wd+ ∥R,C
1→1 = d+1 , d+1 ;

Universal real/imag.
dichotomy; 2× imag.
boost at d = 2; gap
peaks at d ∈ {4, 5}

O(d)-irreducibility +
monotone 2D
discriminant

Thm. 4.1 All-N
parallel (Wd− )⊗N vs.
(Wd+ )⊗N , all q

∥q(Wd− )⊗N − (1 −
q)(Wd+ )⊗N ∥1→1 =

max |1 − 2q|, 1 − 2(1 − q)( d−1
)N
d+1

Zero multipartite
input-entanglement
gain; blind-guessing
collapse q ≤ qc (d, N )

Odd-subset
global-transpose positivity
T ⊗N

Thm. 5.1 Pauli &
Weyl–Heisenberg
channels (d = 2n )

Qubit ∥∆∥1→1 = ∥δ̂∥∞ , ΓEA ≤ 23 ;
n
n-qubit bent W2±n : ΓEA = 2 2+1

Exact 32 qubit ceiling;
symplectic-bent
realization beats
depolarizing (n ≥ 2)

Walsh–Hadamard vertex
extremality + Pauli count

Thm. 6.1 All-d UCD
& Quantum Chernoff
exponents

EA
un
/PUD
= d + 1 (Wd± ); 3-tier
PUD
UCD (Id , Wd+ ); d+1
(Id , Dp )
d

Unambiguous boost
doubles Helstrom
boost; Tribonacci C 1
UCD transition
(γ∗ ≈ 0.704) & zero
Chernoff gain for
A0 , Aγ

Kernel-support POVMs,
Jaeger–Shimony minor &
AM–GM

(d)

(d)

2
+q(1−q)(a1 −a2 )2
Nσ
|Lσ |

(Phase II)

∥ · ∥⋄ = 2(d−1)(d+2)
d(d+1)

which models uniform spontaneous decay of d − 1 excited levels into the ground state |0⟩ and
(d)
reduces to the standard qubit amplitude-damping channel at d = 2 [10]. Note that Aγ is
(d)
(d)
U (1) × U (d − 1)-covariant: for any U = 1 ⊕ V with V ∈ U (d − 1), Aγ (U ρU † ) = U Aγ (ρ)U † .
Given two decay rates 0 ≤ γ1 < γ2 ≤ 1 (so 0 ≤ a2 < a1 ≤ 1) and an arbitrary prior q ∈ (0, 1),
(d)
(d)
set ∆q := qAγ1 − (1 − q)Aγ2 and introduce the three fundamental parameters
c10 := qγ1 − (1 − q)γ2 ,

c11 := q(1 − γ1 ) − (1 − q)(1 − γ2 ),

µ := qa1 − (1 − q)a2 ,

(5)

noting the exact conservation law c10 + c11 = 2q − 1 and the Cauchy–Lagrange identity
µ2 − (2q − 1)c11 = q(1 − q)(a1 − a2 )2 > 0,

µ2 − c211 = q(1 − q)(a1 − a2 )2 + c10 c11 .

(6)

For σ ∈ {+1, −1}, define u1 := 1 + σa1 , u2 := 1 + σa2 , and the linear and quadratic moments
Lσ := qu21 − (1 − q)u22 .

Nσ := qu1 − (1 − q)u2 ,

(7)

Theorem 2.1 (All-d, Arbitrary-Prior Multilevel Amplitude-Damping Helstrom Geometry). For
every dimension d ≥ 2, every pair 0 ≤ γ1 < γ2 ≤ 1, and every prior q ∈ (0, 1), both ∥∆q ∥⋄ and
∥∆q ∥1→1 are independent of d and admit exact closed forms:
(a) Exact Entanglement-Assisted Diamond Norm (Watrous SDP Closure):
 Boundary Phase I (c10 c11 ≤ 0 and |µ| ≤ |c11 |): The classical excited probe |1⟩ is globally
optimal (p∗EA = 1, zero entanglement advantage), and

∥∆q ∥⋄ = ∥∆q ∥1→1 = |c10 | + |c11 |.

3

(8)


 Interior Phase II (otherwise: either c10 c11 > 0, or c11 = 0, or |µ| > |c11 |): Every
optimal entangled probe has unique excited-subspace weight p∗EA ∈ (0, 1). If c10 = 0,
then the jump block vanishes, p∗EA = p∗un = 21 , and ∥∆q ∥⋄ = ∥∆q ∥1→1 = |µ|; if c10 ̸= 0,
then µ ̸= 0, setting σ := sgn(c10 µ) ∈ {+1, −1} yields sgn(Lσ ) = sgn(c10 ) ̸= 0, p∗EA =
Nσ /Lσ ∈ (0, 1), and


Nσ2 + q(1 − q)(a1 − a2 )2
2Nσ2
− (2q − 1) .
(9)
∥∆q ∥⋄ =
= sgn(c10 )
|Lσ |
Lσ

(b) Exact Unassisted 1 → 1 Norm:
s
2
2
4


 (2q − 1)2 + q (1 − q) (a1 − a2 ) ,
2
µ2 − c11
∥∆q ∥1→1 =


|c | + |c |,
10

11

if 2(µ2 − c211 ) > q(1 − q)(a1 − a2 )2 ,
otherwise,

attained in the first branch by the coherent superposition
q(1−q)(a1 −a2 )2
∈ (0, 1), and in the second branch by |1⟩.
2(µ2 −c2 )

√

1 − p∗un |0⟩ +

(10)
√ ∗
pun |1⟩ with p∗un =

11

(c) Universal Blind-Guessing Breakthrough: Whenever c10 c11 > 0, both classical basis
probes |0⟩ and |1⟩ collapse to trivial blind guessing (∥∆q (|0⟩⟨0|)∥1 = ∥∆q (|1⟩⟨1|)∥1 = |2q −
1|), yet both coherent superpositions (p∗un < 12 ) and entangled probes strictly surpass |2q − 1|,
with strict entanglement advantage ∥∆q ∥⋄ > ∥∆q ∥1→1 > |2q − 1|.
√
√
Proof. Part (a) — Primal lower bound: On any bipartite pure probe |ψp ⟩ = 1 − p|00⟩ + p|11⟩
(p ∈ [0, 1]),
⟩⟨ψ |) splits into the 1 × 1 jump block c10 p|10⟩⟨10| and the 2 × 2 block
 (idd ⊗ ∆q )(|ψ
√ p p
(2q−1)(1−p) µ p(1−p)
√
M (p) =
on span{|00⟩, |11⟩}. By (6),
µ

p(1−p)

c11 p


det M (p) = p(1 − p) (2q − 1)c11 − µ2 = −p(1 − p) q(1 − q)(a1 − a2 )2 ≤ 0

(11)

identically for all p ∈ [0, 1], so the two eigenvalues of M (p) have opposite signs everywhere and
p
2
∥M (p)∥1 = D(p), where D(p) := (2q − 1)(1 − p) − c11 p + 4µ2 p(1 − p) = Ap2 + Bp + C with
C = (2q − 1)2 , A = L−1 L+1 = c210 − 4q(1 − q)(a1 − a2 )2 , and exact discriminant B 2 − 4AC =
16q(1 − q)(a1 − a2 )2 µ2 ≥ 0. Hence
p
fEA (p) := ∥(idd ⊗ ∆q )(|ψp ⟩⟨ψp |)∥1 = |c10 |p + D(p)
′′

′

2

2 2

′′ (p) = 2D (p)D(p)−(D (p)) = − 4q(1−q)(a1 −a2 ) µ ≤ 0 and is globally concave on [0, 1].
satisfies fEA
4D(p)3/2
D(p)3/2
Since fEA (1) = |c10 | + |c11 | ≥ |c10 + c11 | = |2q − 1| = fEA (0), the global maximum on [0, 1] is
′ (1− ) < 0.
never uniquely at p = 0 and lies strictly in (0, 1) iff µ ̸= 0 and fEA
2
2
Notice first that c11 ≤ 0 implies qa1 ≤ (1 − q)a2 < (1 − q)a21 =⇒ q < 1 − q, whence
c10 = qγ1 − (1 − q)γ2 < 0 strictly (so the sign combination c11 ≤ 0, c10 ≥ 0 cannot occur for
a1 > a2 ). Evaluating D′ (1) = 2c11 (2q − 1 + c11 ) − 4µ2 gives:

 If c11 = 0: D(1) = 0 and D′ (1) = −4µ2 < 0 (since µ2 = q(1 − q)(a1 − a2 )2 > 0 by (6)), so
′ (1− ) = −∞ < 0 (Phase II).
fEA

 If c10 c11 > 0: |c10 ||c11 |+c11 (2q−1+c11 )−2µ2 = 2 (2q−1)c11 −µ2 = −2q(1−q)(a1 −a2 )2 < 0
′ (1− ) < 0 strictly (Phase II).
and µ2 > 0 by (6), so fEA
′ (1− ) <
 If c10 c11 ≤ 0 with c11 > 0: |c10 ||c11 | + c11 (2q − 1 + c11 ) − 2µ2 = 2(c211 − µ2 ), so fEA
0 ⇐⇒ |µ| > |c11 |.

4


In Phase I (c10 c11 ≤ 0, |µ| ≤ |c11 |), concavity gives p∗EA = 1 and fEA (1) = |c10 |+|c11 |. In Phase II,
if c10 = 0, then c11 = 2q − 1 > 0, D(p) = (2q − 1)2 (1 − 2p)2 + 4µ2 p(1 − p) is symmetric around
p = 1/2, and fEA (1/2) = |µ|. If c10 ̸= 0, observe first that c11 ≤ 0 forces qa21 ≤ (1 − q)a22
and hence µa1 ≤ (1 − q)a2 (a2 − a1 ) < 0 (since a2 = 0 =⇒ c11 = qa21 > 0), so µ < 0 and
σ = +1; while c10 > 0 forces q > 1 − q, c11 > 0, µ > 0, and σ = +1. From the identities
2Nσ − Lσ = c10 and Nσ − Lσ = −σµ − c11 , it follows in every Phase II subcase with c10 < 0
that Nσ − Lσ = |µ| − c11 > 0, whence Lσ < Nσ < 0, and in every subcase with c10 > 0 that
L+1 > N+1 > 0; thus sgn(Lσ ) = sgn(c10 ) ̸= 0 and p∗EA := Nσ /Lσ ∈ (0, 1) unconditionally
(including on the degenerate locus A = L−1 L+1 = 0 where L−σ = 0). Direct substitution using
A = Lσ L−σ and B = −2(2q − 1)(2q − 1 + c11 ) + 4µ2 gives

2Ap∗EA + B = 2L−σ Nσ + B = 2σµ c11 − (2q − 1) = −2σµc10 = −2|c10 ||µ|
′ (p∗ ) =
and D(p∗EA ) = µ2 identically without dividing by A or L−σ , verifying stationarity fEA
EA
2Ap∗EA +B
|c10 | + √ ∗ = 0. Using c10 = 2Nσ − Lσ , σµ = Nσ − (2q − 1), and the exact Cauchy–Lagrange
2

D(pEA )
identity Nσ2 − (2q − 1)Lσ = q(1 − q)(u1 − u2 )2 = q(1 − q)(a1 − a2 )2 gives
P(9).
d−1
Part (a) — Matching all-d Watrous SDP dual: Define |u⟩ :=
i=1 |ii⟩
Pd−1
d
d
i=1 |i, 0⟩⟨i, 0| on C ⊗ C . The unnormalized Choi operator of ∆q is

and Pjump :=

J(∆q ) = q(|00⟩ + a1 |u⟩)(⟨00| + a1 ⟨u|) − (1 − q)(|00⟩ + a2 |u⟩)(⟨00| + a2 ⟨u|) + c10 Pjump .
For any |w⟩ = α|00⟩+β|u⟩, TrB (|w⟩⟨w|) = α2 |0⟩⟨0|+β 2
independent of d:

Pd−1

i=1 |i⟩⟨i| and TrB (Pjump ) =

Pd−1

i=1 |i⟩⟨i|,

√
√
 In Phase
p I (c11 > 0, c10 ≤ 0, |µ| ≤ c11 ): set β0 := c11 , α0 := µ/ c11 , β1 := 0, and
α1 := q(1 − q)(a1 − a2 )2 /c11 (real by (6)), with Y0 := |w0 ⟩⟨w0 | ≥ 0, Y1 := |w1 ⟩⟨w1 | +
(−c10 )Pjump ≥ 0. Then Y0 − Y1 = J(∆q ), TrB (Y0 ) = diag(µ2 /c11 , c11 , . . . , c11 ) ≤ c11 Id ,
and TrB (Y1 ) = diag(µ2 /c11 − (2q − 1), −c10 , . . . , −c10 ) ≤ (−c10 )Id (both inequalities reduce
identically to µ2 ≤ c211 since c11 + c10 = 2q − 1), certifying ∥∆q ∥⋄ ≤ c11 − c10 = |c10 | + |c11 |.
 In Phase II with c10 = 0: since 0 ≤ γ1 < γ2 ≤ 1, qγ1 = (1 − q)γ2 forces qq> 1 − q,

c11 = 2q−1 > 0, and µ = qa1 −(1−q)a2 > (1−q)(a1 −a2 ) > 0. Setting α0 = β0 = µ+(2q−1)
2
q
µ−(2q−1)
and α1 = −β1 =
(valid since µ > 2q − 1 = c11 ) gives α0 β0 − α1 β1 = µ,
2
TrB (Y0 ) = µ+(2q−1)
Id , TrB (Y1 ) = µ−(2q−1)
Id , and λ0 + λ1 = µ = |µ|.
2
2

√
2
Nσ2
1 −a2 )
 In Phase II with c10 < 0 (Lσ < 0): set λ0 := q(1−q)(a
> 0, λ1 := −L
> 0, α0 := λ0 ,
−Lσ
σ
σ
(noting α12 = λ1 = λ0 −(2q −1)), and β1 := α0 βα01−µ (which satisfies
β0 := −σα0 , α1 := √N
−L
σ

β12 = λ0 − c11 = λ1 + c10 identically by (6) and Nσ2 − (2q − 1)Lσ = q(1 − q)(a1 − a2 )2 ).
Setting Y0 := |w0 ⟩⟨w0 | ≥ 0 and Y1 := |w1 ⟩⟨w1 | + (−c10 )Pjump ≥ 0 yields Y0 − Y1 = J(∆q ),
2
2
1 −a2 )
.
TrB (Y0 ) = λ0 Id , TrB (Y1 ) = λ1 Id , and λ0 + λ1 = Nσ +q(1−q)(a
−Lσ
2

2

q(1−q)(a1 −a2 )
σ
 In Phase II with c10 > 0 (Lσ > 0): symmetrically set λ0 := N
,
Lσ , λ1 :=
Lσ
√
α
β
+µ
N
1
1
σ
α1 := λ1 , β1 := −σα1 , α0 := √L , β0 := α0 , Y0 := |w0 ⟩⟨w0 | + c10 Pjump ≥ 0, Y1 :=
σ

2

2

1 −a2 )
|w1 ⟩⟨w1 | ≥ 0, achieving TrB (Y0 ) = λ0 Id , TrB (Y1 ) = λ1 Id , and λ0 + λ1 = Nσ +q(1−q)(a
.
Lσ

This closes (8)–(9) across all d ≥ 2 and all ancilla dimensions dR ≥ 1. Moreover, for any optimal
pure bipartite probe |Ψ⟩RA with reduced state ρA and excited weight p := 1 − ⟨0|ρA |0⟩, writing
T /2
T /2
Ak := (ρA ⊗ Id )Yk (ρA ⊗ Id ) ≥ 0 (k = 0, 1) gives ∥(idR ⊗ ∆q )(|Ψ⟩⟨Ψ|)∥1 = ∥A0 − A1 ∥1 ≤
Tr(A0 ) + Tr(A1 ) = λ0 + λ1 , with equality iff A0 A1 = 0. In Phase II, Yk ≥ |wk ⟩⟨wk | forces
⟨w0 |(ρTA ⊗ Id )|w1 ⟩ = α0 α1 (1 − p) + β0 β1 p = 0, which simplifies identically to p = 1/2 when c10 = 0

5


and p = Nσ /Lσ = p∗EA when c10 ̸= 0; by convexity, every optimal mixed probe shares the same
unique excited weight p∗EA .
Parts (b)–(c). By U (1) × U (d − 1) covariance and convexity of ∥ · ∥1 , ∥∆q ∥1→1 is achieved on
√
√
a pure state |ψp ⟩ = 1 − p|0⟩ + p|1⟩, where ∆q (|ψp ⟩⟨ψp |) is a 2 × 2 Hermitian matrix of trace
p
2q − 1 with entries
p u11 = c11 p, u00 = (2q − 1) − c11 p, and u01 = µ p(1 − p). Its trace norm is
max |2q − 1|, Du (p) , where
Du (p) := (2q − 1) − 2c11 p

2

+ 4µ2 p(1 − p) = 4(c211 − µ2 )p2 + 4q(1 − q)(a1 − a2 )2 p + (2q − 1)2 ,

using (6) for the linear coefficient Bu = 4(µ2 − (2q − 1)c11 ) = 4q(1 − q)(a1 − a2 )2 > 0. If
c211 ≥ µ2 , Du (p) is strictly increasing on [0, 1] and peaks at p = 1 (value |c10 | + |c11 |). If
2
1 −a2 )
> 0; it lies in (0, 1) iff
c211 < µ2 , the unique unconstrained maximizer is p∗un = q(1−q)(a
2(µ2 −c2 )
11

2(µ2 − c211 ) > q(1 − q)(a1 − a2 )2 , yielding (10). Finally, when c10 c11 > 0, (6) gives µ2 − c211 =
q(1 − q)(a1 − a2 )2 + c10 c11 > q(1 − q)(a1 − a2 )2 , so p∗un < 21 < 1 and ∥∆q ∥1→1 > |2q − 1|. Moreover,
p
evaluating fEA at p = p∗un yields fEA (p∗un ) > Du (p∗un ) strictly because c10 p∗un ̸= 0 and the tracenorm triangle inequality on the block-decomposed |10⟩ sector is strict (as the 2 × 2 block M (p∗un )
has opposite-sign eigenvalues while the unassisted matrix shifts m00 by c10 p∗un of the same sign
as 2q − 1); hence ∥∆q ∥⋄ ≥ fEA (p∗un ) > ∥∆q ∥1→1 > |2q − 1|.
Specializing Theorem 2.1 to equal priors q = 1/2 generalizes the qubit results of [10] to all
dimensions d ≥ 2 and exposes exact second-order (C 1 -smooth) phase transitions and a sharp
universal entanglement-advantage ceiling:
Corollary
2.1 (Equal-Prior Three-Phase Diagram, Exact C 1 Jumps, and Universal Ratio Ceiling
√
2/ 3). For every d ≥ 2 and 0 ≤ γ1 < γ2 ≤ 1, set δ := a1 − a2 > 0 and s := a1 + a2 ∈ (0, 2).
Then:



s ≥ √12 ,
s ≥ 1,
2δs,
2δs,
(d)
(d)
(d)
(d)
(12)
∥Aγ1 − Aγ2 ∥⋄ =
∥Aγ1 − Aγ2 ∥1→1 =
δ

 2δ , s ≤ 1,
, s ≤ √12 .
√
2
2−s
1−s
Both norms undergo
exact second-order (C 1 -smooth) phase transitions as functions of s at s1 = 1
√
2
2
and s2 = 1/ 2 with
√ exact positive second-derivative jumps ∆(∂s ∥ · ∥⋄ )|s=1 = 4δ and ∆(∂s ∥ ·
∥1→1 )|s=1/√2 = 8 2 δ. Across all d ≥ 2 and all 0 ≤ γ1 < γ2 ≤ 1, the entanglement-advantage
ratio obeys the universal sharp ceiling


1,
s ≥ 1,



1
 
2
√1 ≤ s ≤ 1,
,
(d)
2
ΓEA A(d)
≤ √ ,
(13)
s(2
−
s)
γ1 , Aγ2 =
√

3

2

2
1
−
s


, 0 < s ≤ √12 ,
2−s
√
√
attained uniquely along the curve 1 − γ1 + 1 − γ2 = 12 (e.g. γ1 = 34 , γ2 = 1).
Proof. At q = 1/2, c10 = − 21 δs < 0, c11 = 12 δs > 0, µ = 21 δ > 0, so σ = −1, N−1 = − 12 δ,
L−1 = − 12 δ(2 − s), and multiplying Theorem 2.1 by 2 gives (12). Direct differentiation gives
√
√
4δ
1+2s2
√
C 1 -tangency and jumps (2−s)
2 δ. Finally, on [1/ 2, 1],
3 s=1 = 4δ and δ (1−s2 )5/2 s=1/ 2 = 8
√
√
1
2
2
2
2
√2
√2
s(2−s) ≤ 2 2−1 < 3 (since 3 · 4 < (4 2 − 2) ); on (0, 1/ 2], (2 − s) − 3(1 − s ) = (1 − 2s) ≥ 0
√

2

1−s
proves 2 2−s
≤ √23 with equality iff s = 21 .

6


3

All-d O(d)-Covariant Channel Simplex and Real-vs.-Complexvs.-Entangled Hierarchy

For any d ≥ 2, the identity channel Id (ρ) = ρ, the antisymmetric Werner–Holevo channel
T
T
d −ρ
d +ρ
Wd− (ρ) := Tr(ρ)I
, and the symmetric Werner–Holevo channel Wd+ (ρ) := Tr(ρ)I
[17] span
d−1
d+1
−
+
the two-dimensional O(d)-covariant channel simplex Sd := conv{Id , Wd , Wd } (which contains
−
+
d+1
all depolarizing channels Dp = (1 − p)Id + p d−1
2d Wd + p 2d Wd ). Every prior-weighted difference
∆q = qΦ1 − (1 − q)Φ2 (Φ1 , Φ2 ∈ Sd , q ∈ (0, 1)) takes the form
∆ = c0 Id + c− Wd− + c+ Wd+

(c0 , c− , c+ ∈ R).

(14)

Theorem 3.1 (All-d O(d)-Covariant Exact Norms and Universal Real-vs.-Imaginary Dichotomy).
For every dimension d ≥ 2 and every ∆ = c0 Id + c− Wd− + c+ Wd+ (c0 , c− , c+ ∈ R), set β :=
c+
c−
c+
c−
d+1 − d−1 and λ⊥ := d+1 + d−1 . Then:
(a) Exact Diamond P
Norm (O(d)-Irreducibility): Attained by the maximally entangled
d−1
+
−1/2
state |Φd ⟩ = d
i=0 |ii⟩,
∥∆∥⋄ = c0 +

(d − 1)(d + 2)
2c+
+
|c+ | + |c− |.
d(d + 1)
d(d + 1)

(15)

(b) Exact Real-Probe and Complex-Probe Unassisted Norms (Universal Real-vs.Imaginary Dichotomy): For any pure input |ψ⟩ ∈ Cd with imaginarity overlap x :=
|⟨ψ ∗ |ψ⟩| ∈ [0, 1],


p
(16)
∥∆(|ψ⟩⟨ψ|)∥1 = (d − 2)|λ⊥ | + max |2λ⊥ + c0 + β|, (c0 − β)2 + 4c0 βx2 ,
which is monotone in x2 ∈ [0, 1]. Consequently, the real-probe norm is
∥∆∥R
1→1 = (d − 1)|λ⊥ | + |λ⊥ + c0 + β|,

(17)

while the unconstrained complex-probe norm ∥∆∥C
1→1 is always achieved either by a pure
real state (x = 1, when c0 β ≥ 0) or by a maximally imaginary state (⟨ψ ∗ |ψ⟩ = 0, x = 0,
√
e.g. |0⟩+i|1⟩
, when c0 β < 0):
2
∥∆∥C
1→1 =

(
(d − 1)|λ⊥ | + |λ⊥ + c0 + β|,
(d − 2)|λ⊥ | + |λ⊥ + c0 | + |λ⊥ + β|,

c0 β ≥ 0,
c0 β < 0.

(18)

In particular, complex probes strictly beat real probes iff c0 β < 0 and |c0 −β| > |2λ⊥ +c0 +β|.
Proof. Part (a). Since O∗ = O for every real orthogonal matrix O ∈ O(d), all three generators
2c−
2c+
+
Id , Wd− , Wd+ satisfy Φ(OρOT ) = OΦ(ρ)OT , so J(∆) = c0 d|Φ+
d ⟩⟨Φd | + d−1 Πasym + d+1 Πsym is
O(d) ⊗ O(d)-invariant (where Πsym , Πasym are the symmetric and antisymmetric projectors on
Cd ⊗Cd and |Φ+
d ⟩ ∈ range(Πsym )). Hence both positive and negative parts J(∆)± are O(d)⊗O(d)invariant, so TrB (J(∆)± ) commute with all O ∈ O(d). Because the fundamental representation
of O(d) on Cd is irreducible for every d ≥ 2 (for d = 2, O(2) swaps the SO(2) eigenspaces
±)
C(|0⟩ ± i|1⟩)), TrB (J(∆)± ) = Tr(J(∆)
Id . Setting Y0 = J(∆)+ , Y1 = J(∆)− in (3) yields
d
+
1
∥∆∥⋄ = d ∥J(∆)∥1 , attained by |Φd ⟩. Summing the three orthogonal eigenspaces—|Φ+
d ⟩ (mult.
d(d+1)
d(d−1)
2c+
2c+
+
+
1, eig. c0 d + d+1 ), Πsym − |Φd ⟩⟨Φd | (mult.
− 1, eig. d+1 ), and Πasym (mult.
, eig.
2
2
2c−
d−1 )—and dividing by d yields (15).
Part (b). For any pure state |ψ⟩ ∈ Cd , ∆(|ψ⟩⟨ψ|) = c0 |ψ⟩⟨ψ| + β|ψ ∗ ⟩⟨ψ ∗ | + λ⊥ Id . On
span{|ψ⟩, |ψ ∗ ⟩}⊥ (dimension d − 2 when x < 1), the eigenvalue is λ⊥ . On the 2-dimensional span
of |ψ⟩ and |ψ ∗ ⟩, the operator c0 |ψ⟩⟨ψ| + β|ψ ∗ ⟩⟨ψ ∗ | has trace c0 + β and determinant c0 β(1 − x2 ),
7


p
p


hence eigenvalues 12 c0 + β ± (c0 + β)2 − 4c0 β(1 − x2 ) = 12 c0 + β ± (c0 − β)2 + 4c0 βx2 .
Adding λ⊥ and using |u + r| + |u − r| = 2 max(|u|, r) yields (16) (which also holds continuously
at x = 1, where the two eigenvalues collapse to λ⊥ and λ⊥ + c0 + β). Monotonicity in x2 ∈ [0, 1]
forces the global maximum to occur at x = 1 when c0 β ≥ 0 and at x = 0 when c0 β < 0,
yielding (17)–(18).
Corollary 3.1 (Exact Three-Tier Real < Complex ≤ Entangled Separation for Id vs. Wd+ ).
For every dimension d ≥ 2, the identity channel Id and symmetric Werner–Holevo channel Wd+
satisfy
∥Id − Wd+ ∥R
1→1 =

2(d − 1)
2d
2(d − 1)(d + 2)
< ∥Id − Wd+ ∥C
≤ ∥Id − Wd+ ∥⋄ =
. (19)
1→1 =
d+1
d+1
d(d + 1)

2
The imaginarity advantage (complex over real probes) equals d+1
> 0 for all d ≥ 2, reaching an
exact 2× multiplicative boost with zero entanglement gap at d = 2 ( 23 < 43 = 43 ). The entanglement
2(d−2)
gap equals d(d+1)
, which is strictly positive for all d ≥ 3 and attains its universal maximum 15
uniquely at the integer tie d ∈ {4, 5}.
1
1
Proof. Apply Theorem 3.1 to (c0 , c− , c+ ) = (1, 0, −1), where β = λ⊥ = − d+1
so c0 β = − d+1
< 0.
2
The gap inequalities follow from 2(d − 1)(d + 2) − 2d = 2(d − 2) and d(d + 1) − 10(d − 2) =
(d − 4)(d − 5) ≥ 0 for all integers d ∈ Z.

4

Odd-Subset Global-Transpose Multi-Copy Rigidity

While a single entangled ancilla discriminates Wd− from Wd+ with zero error in N = 1 use
4
[11, 8]), a natural question is whether sending an
(∥Wd− − Wd+ ∥⋄ = 2, vs. ∥Wd− − Wd+ ∥1→1 = d+1
N -qudit multipartite entangled probe (without an ancilla) into N parallel channel uses (Wd± )⊗N
outperforms unentangled product probes |0⟩⊗N . We prove that multipartite input entanglement
across all N uses provides identically zero advantage for every dimension d ≥ 2, every N ≥ 1,
and every prior q ∈ (0, 1).
Theorem 4.1 (All-d, All-N , Arbitrary-Prior Odd-Subset Global-Transpose Rigidity). For every
dimension d ≥ 2, every copy number N ≥ 1, and every N -qudit state ρ ∈ D((Cd )⊗N ) (with
arbitrary multipartite entanglement):
(a) Odd-Subset Global-Transpose Positivity Identity: Letting T ⊗N denote global transposition across all N subsystems and ρS := TrS c (ρ) denote the reduced marginal on subset
S ⊆ {1, . . . , N },
h
iT ⊗N
(d + 1)N (Wd+ )⊗N (ρ) − (d − 1)N (Wd− )⊗N (ρ)
=2

X

ρS ⊗ IS c ≥ 0,

(20)

S⊆{1,...,N }
|S| odd

and hence (Wd+ )⊗N (ρ) ≥


d−1
d+1

N

(Wd− )⊗N (ρ) for every ρ ∈ D((Cd )⊗N ).

(b) Exact All-N , Arbitrary-Prior 1 → 1 Norm & Zero Input-Entanglement Advantage: For every prior q ∈ (0, 1),

 !
d−1 N
− ⊗N
+ ⊗N
q (Wd )
− (1 − q) (Wd )
= max |1 − 2q|, 1 − 2(1 − q)
,
(21)
1→1
d+1
saturated identically by the unentangled product probe
|0⟩⊗N . In particular, at equal priors

d−1 N
q = 1/2, ∥(Wd− )⊗N − (Wd+ )⊗N ∥1→1 = 2 1 − ( d+1
) .
8


(c) Exact Blind-Guessing Collapse Threshold & Θ(d) Sample-Complexity SeparaN
tion: Defining qc (d, N ) := (d+1)(d−1)
N +(d−1)N , whenever q ≤ qc (d, N ) no N -copy parallel noancilla strategy (even with arbitrary multipartite input entanglement and joint output measurements) can beat trivial blind guessing (perr = q), whereas a single entangled ancilla
achieves perr = 0 at N = 1 for every q ∈ (0, 1). At q = 1/2, achieving error probability
 ln(1/(2ε)) 
≤ ε ∈ (0, 21 ) without ancilla requires Nun (ε) = ln((d+1)/(d−1))
= Θ(d ln(1/ε)) parallel uses
versus NEA = 1.
Proof. Part (a). Writing (d + 1)Wd+ = R′ + T and (d − 1)Wd− = R′ − T where R′ (X) := Tr(X)Id
and T (X) := X T , expanding the N -fold tensor products yields
X T
X
ρSS ⊗ IS c ,
(−1)|S| ρTSS ⊗ IS c .
(d + 1)N (Wd+ )⊗N (ρ) =
(d − 1)N (Wd− )⊗N (ρ) =
S⊆[N ]

S⊆[N ]

Applying the global transpose T ⊗N (which is positive, preserving all eigenvalues and mapping
⊗N
(ρTSS ⊗ IS c )T
= ρS ⊗ IS c ) cancels every even-|S| term (1 − (−1)|S| = 0) and doubles every
odd-|S| term (1 − (−1)|S| = 2), giving (20). Since every marginal ρS ≥ 0, the right-hand side is
N

.
PSD, and applying T ⊗N again yields (Wd+ )⊗N (ρ) ≥ λ(Wd− )⊗N (ρ) with λ := d−1
d+1
Part (b). For any Hermitian operator H = σ − τ with trace Tr(H) = t, writing H = H+ − H−
gives ∥H∥1 = Tr(H+ ) + Tr(H− ) = 2 Tr(H+ ) − t. Here H := q(Wd− )⊗N (ρ) − (1 − q)(Wd+ )⊗N (ρ)
has trace t = 2q − 1 and satisfies

H ≤ q − (1 − q)λ (Wd− )⊗N (ρ)
by Part (a). If q ≤ (1−q)λ (i.e. q ≤ qc (d, N )), then H ≤ 0 so H+ = 0 and ∥H∥1 = 1−2q = |1−2q|.
If q > (1−q)λ, then for any projection Π, Tr(ΠH) ≤ (q−(1−q)λ) Tr(Π(Wd− )⊗N (ρ)) ≤ q−(1−q)λ,
so Tr(H+ ) ≤ q − (1 − q)λ and hence ∥H∥1 = 2 Tr(H+ ) − (2q − 1) ≤ 1 − 2(1 − q)λ. Conversely, on
N
the product probe |0⟩⊗N , the commuting diagonal outputs ρ⊗N
− (uniform over the (d−1) strings
in {1, . . . , d − 1}N with weight (d − 1)−N ) and ρ⊗N
(weight (d + 1)−N on those same (d − 1)N
+
strings, total weight λ, and remaining weight 1 − λ on strings containing at least one 0) satisfy
Tr(H+ ) = (q − (1 − q)λ)+ , saturating (21) identically.
1
Part (c). Follows immediately from (21): perr = 1−∥H∥
= q for q ≤ qc (d, N ), while at q = 1/2,
2

ln(1/(2ε))
1 d−1 N
d+1
perr = 2 d+1
≤ ε ⇐⇒ N ≥ ln((d+1)/(d−1)) , and ln d−1 = d2 + O(d−3 ).

5

Pauli and Weyl–Heisenberg Ceilings and Symplectic-Bent Realization

P
Consider n-qubit Pauli channels Φp⃗ (ρ) = a∈F2n pa Pa ρPa on Cd (d = 2n , where {Pa } are the
2
d2 Hermitian n-qubit Pauli operators). For any pair (Φp⃗ , Φq⃗) with difference vector δa := pa −
P
qa ( a δa = 0), Weyl–Heisenberg covariance gives ∥Φp⃗ − Φq⃗∥⋄ = ∥⃗δ∥1 [16]. Determining the
unassisted norm ∥Φp⃗ − Φq⃗∥1→1 and the maximum entanglement-advantage ratio ΓEA connects
directly to Walsh–Hadamard analysis and symplectic bent functions.
Theorem 5.1 (Qubit Pauli Ceiling 3/2 and All-n Symplectic-Bent Realization). For n-qubit
Pauli channels on Cd (d = 2n , n ≥ 1):
(a) Qubit Pauli 1 → 1 Norm and Universal Ceiling 3/2: For every pair of single-qubit
Pauli channels (Φp⃗ , Φq⃗) with zero-sum difference vector ⃗δ = (δ0 , δx , δy , δz ) and Walsh–
Hadamard eigenvalues
λx = δ0 + δx − δy − δz ,

λy = δ0 − δx + δy − δz ,

9

λz = δ0 − δx − δy + δz ,


one has

∥Φp⃗ − Φq⃗∥1→1 = max |λx |, |λy |, |λz | = ∥δ̂∥∞ ,

ΓEA (Φp⃗ , Φq⃗) =

∥⃗δ∥1
∥δ̂∥∞

≤

3
,
2

(22)

with equality ΓEA = 3/2 if and only if |λx | = |λy | = |λz | > 0.
(b) Exact All-n Symplectic-Bent Realization of W2±n : For every n ≥ 1 (d = 2n ), partitioning the d2 Hermitian n-qubit Pauli operators into the d(d+1)
symmetric operators
2
d(d−1)
T
(Pa = +Pa , even number of Y factors) and the 2 antisymmetric operators (PaT = −Pa ,
odd number of Y factors) yields the exact Pauli-channel representations
W2+n (ρ) =

2
d(d + 1)

X

Pa ρPa ,

PaT =+Pa

W2−n (ρ) =

2
d(d − 1)

X

Pa ρPa ,

(23)

PaT =−Pa

n

achieving ΓEA (W2−n , W2+n ) = 2 2+1 , which strictly beats the depolarizing ratio ΓEA (Id , Dp ) =
1 + d1 by (d+1)(d−2)
> 0 for every n ≥ 2 (d ≥ 4), while lying within the universal Smith–
2d
Watrous ceiling ΓEA (Φ1 , Φ2 ) ≤ d [12, 16].
Proof. Part (a). On any pure qubit state ρ = 12 (I2 + ⃗r · ⃗σ ) (∥⃗r∥2 = 1), (Φp⃗ − Φq⃗)(ρ) = 12 (λx rx X +
q
λy ry Y + λz rz Z) has trace norm λ2x rx2 + λ2y ry2 + λ2z rz2 , whose maximum over the unit sphere is
max(|λx |, |λy |, |λz |) = ∥δ̂∥∞ =: M . Inverting the Walsh–Hadamard map with δ0 + δx + δy + δz = 0
gives
4δ0 = λx + λy + λz ,

4δx = λx − λy − λz ,

4δy = −λx + λy − λz ,

4δz = −λx − λy + λz .

Hence 4∥⃗δ∥1 = |λx + λy + λz | + |λx − λy − λz | + | − λx + λy − λz | + | − λx − λy + λz |, a convex
function on the cube [−M, M ]3 . Every vertex (λx , λy , λz ) ∈ {±M }3 attains the exact value
3M +M +M +M = 6M , proving ∥⃗δ∥1 ≤ 32 M . To see that equality holds iff |λx | = |λy | = |λz | = M ,
note that the four-term sum S(λx , λy , λz ) := 4∥⃗δ∥1 is invariant under all coordinate permutations
and all sign flips (negating a single coordinate swaps the four even-minus-sign patterns with the
four odd-minus-sign patterns, which are the exact overall negatives of the four even-minus-sign
patterns and therefore have identical absolute values, i.e. S(λx , λy , −λz ) = S(−λx , −λy , −λz ) =
S(λx , λy , λz )). Hence we may assume without loss of generality M ≥ λx ≥ λy ≥ λz ≥ 0. With
M ≥ λx ≥ λy ≥ λz ≥ 0, every term except λx − λy − λz has a fixed sign (λx + λy + λz ≥ 0,
λx − λy + λz ≥ 0, λx + λy − λz ≥ 0). If λx ≥ λy + λz , the sum evaluates to 4λx ≤ 4M < 6M ; if
λx < λy + λz , it evaluates to 2(λx + λy + λz ) ≤ 6M , with equality iff λx = λy = λz = M .
T and 1 (IρI + XρX + ZρZ +
Part (b). For a single qubit, 21 (IρI + XρX + ZρZ − Y ρY ) = ρN
2
P
n
Y ρY ) = Tr(ρ)I2 . Taking the n-fold tensor product over Pa =
σak gives d1 a Pa ρPa =
k=1
P
Tr(ρ)Id and d1 a (−1)#Y (a) Pa ρPa = ρT , where (−1)#Y (a) = +1 iff PaT = +Pa . Adding and
P
subtracting these two identities yields PaT =±Pa Pa ρPa = d2 (Tr(ρ)Id ± ρT ), while setting ρ = Id
and taking traces confirms the counts d(d±1)
(since Tr(IdT ) = d and Tr(Id ) Tr(Id ) = d2 ). Dividing
2
2
by d(d±1)
= d+1
proves (23), and ΓEA (Wd− , Wd+ ) = 4/(d+1)
2
2 follows from Theorem 3.1.

6

Unambiguous Channel Discrimination and Chernoff Separations

Finally, we compare minimum-error Helstrom discrimination against equal-prior unambiguous
channel discrimination (UCD) and asymptotic Quantum Chernoff exponents ξQ across all four
canonical channel families.

10


Theorem 6.1 (All-d Unambiguous Channel Discrimination and Quantum Chernoff Separations).
For every dimension d ≥ 2:
(a) Werner–Holevo Channels (Wd− vs. Wd+ ): Unambiguous discrimination achieves an
exact (d + 1)× entanglement boost—strictly double the Helstrom ratio d+1
2 —with unamd
biguous probability gain ∆PUD = d+1
strictly exceeding twice the Helstrom probability gain
1
2∆pH = d−1
d+1 by d+1 > 0:
un
PUD
(Wd− , Wd+ ) =

1
EA
< PUD
(Wd− , Wd+ ) = 1,
d+1

un
ξQ
= ln

d+1
EA
< ξQ
= +∞. (24)
d−1

(b) Identity vs. Symmetric Werner–Holevo (Id vs. Wd+ ): Unambiguous discrimination
exhibits the exact three-tier real < complex ≤ entangled hierarchy
d−1
d
(d − 1)(d + 2)
C
EA
< PUD
(Id , Wd+ ) =
≤ PUD
(Id , Wd+ ) =
,
2(d + 1)
2(d + 1)
2d(d + 1)
(25)
with exact 2× imaginarity boost and zero entanglement gap at d = 2, and strict entanglement
boost for every d ≥ 3.
R
PUD
(Id , Wd+ ) =

(c) Identity vs. Depolarizing (Id vs. Dp , p ∈ (0, 1]): Both UCD and the Quantum Chernoff
exponent exhibit strict entanglement advantage for every d ≥ 2 and p ∈ (0, 1]:
p(d2 − 1)
d + 1 un
p(d − 1)
EA
< PUD
=
=
PUD ,
2
2d
2d
d


un (I , D ) = − ln 1 − p + p < − ln 1 − p + p = ξ EA (I , D ).
and ξQ
p
p
d
d
Q
d
d2
un
PUD
=

(26)

√
(d)
(d)
(d) Identity vs. Multilevel Amplitude Damping (A0 vs. Aγ , γ ∈ (0, 1], a := 1 − γ):
The Quantum Chernoff exponent exhibits zero entanglement advantage for every γ ∈ (0, 1],


(d)
(d)
un
EA
ξQ
A0 , A(d)
= ξQ
A0 , A(d)
= − ln(1 − γ)
γ
γ

(γ < 1),

un
EA
ξQ
= ξQ
= +∞

(γ = 1).
(27)
γ
un
In contrast, unassisted UCD satisfies PUD = 2 for γ ∈ (0, 1) with a discontinuous jump to
1 at γ = 1, whereas entanglement-assisted UCD undergoes an exact C 1 -smooth Tribonacci
phase transition at γ∗ := 1 − a2∗ ≈ 0.704402, where a∗ ∈ (0, 1) is the unique real root of
a3∗ + a2∗ + a∗ = 1 (a∗ ≈ 0.543689):
γ

0 < γ ≤ γ∗ ,

2,

(d)
EA
√
PUD
A0 , A(d)
=
(28)
γ
1 + a + a2 − a a2 + 2a + 2


,
γ
≤
γ
≤
1.

∗
(1 + a)2
γ
Thus entanglement provides zero UCD advantage
for
p ∗
p γ ∈ ∗(0, γ∗ ], strictly beats 2 for every
γ ∈ (γ∗ , 1) (attained by a two-qubit probe p0 |00⟩+ 1 − p0 |11⟩), and connects continuously
√
EA = 1 at γ = 1 (smoothly in a =
to PUD
1 − γ).
P
Proof. By convexity of the zero-error UCD constraints (any POVM valid for k λk |Ψk ⟩⟨Ψk | is
valid for each pure component |Ψk ⟩) and by Lieb’s joint concavity of Tr(ρs1 ρ21−s ) on s ∈ [0, 1]
(which implies minρ,s Tr(Φ1 (ρ)s Φ2 (ρ)1−s ) is achieved on a pure probe), both UCD and Quantum Chernoff optima across Parts (a)–(d) are attained on pure states. Recall that whenever
supp(ρ1 ) ⊆ supp(ρ2 ), the no-error condition Tr(E1 ρ2 ) = 0 forces Tr(E1 ρ1 ) = 0, so setting E1 = 0
is optimal without loss of generality while E2 lies in ker(ρ1 ); hence E2 = Πker(ρ1 ) is optimal with
PUD (ρ1 , ρ2 ) = 12 Tr(Πker(ρ1 ) ρ2 ) [2]. Moreover, when ρ1 = |ψ⟩⟨ψ| is pure, mins∈[0,1] Tr(ρs1 ρ1−s
2 ) =
⟨ψ|ρ2 |ψ⟩, giving ξQ (|ψ⟩⟨ψ|, ρ2 ) = − ln⟨ψ|ρ2 |ψ⟩ [1].

11


Part (a). With ancilla, J(Wd− )/d and J(Wd+ )/d are orthogonal (Πasym ⊥ Πsym ), giving
Id −|ψ ∗ ⟩⟨ψ ∗ |
EA = 1 and ξ EA = +∞. Without ancilla, for any pure input |ψ⟩, ρ
PUD
has 1− =
Q
d−1
∗

∗

⟩⟨ψ |
dimensional kernel C|ψ ∗ ⟩ while ρ+ = Id +|ψ
has full rank; thus E− = 0, E+ = |ψ ∗ ⟩⟨ψ ∗ |, and
d+1
1
1
un
∗
∗
PUD = 2 ⟨ψ |ρ+ |ψ ⟩ = d+1 (any mixed input ρ has supp(Wd− (ρ)) = Cd when rank(ρ) ≥ 2, giving
1−s /(d + 1)1−s for s ∈ (0, 1], minimized
PUD = 0). Since ρ− , ρ+ commute, Tr(ρs− ρ1−s
+ ) = (d − 1)
d−1
d+1
+
un
as s → 0 at d+1 , giving ξQ = ln d−1 .
Part (b). For any pure input |ψ⟩ with |⟨ψ ∗ |ψ⟩| = x, Id (|ψ⟩⟨ψ|) = |ψ⟩⟨ψ| is rank-1 while
∗ ⟩⟨ψ ∗ |
∗ ⟩⟨ψ ∗ |
+
d−x2
Wd (|ψ⟩⟨ψ|) = Id +|ψ
has full rank, so PUD = 21 Tr((Id − |ψ⟩⟨ψ|) Id +|ψ
) = 2(d+1)
, yielding
d+1
d+1
d−1
d
and 2(d+1)
at x = 0 (complex). For any entangled pure probe |Ψ⟩RA =
2(d+1) at x = 1 (real)
√
P
P
√
+
d(X ⊗IA )|Φd ⟩ with reduced state ρA = i pi |ui ⟩⟨ui | = R +iA (R = RT real
i pi |i⟩R |ui ⟩A =
symmetric with Tr(R) = 1, A = −AT real skew-symmetric), we have (id ⊗ Id )(|Ψ⟩⟨Ψ|) = |Ψ⟩⟨Ψ|
2
1
and (id ⊗ Wd+ )(|Ψ⟩⟨Ψ|) = d+1
(X ⊗ IA )Πsym (X † ⊗ IA ) = d+1
(ρR ⊗ Id + |Ψ⟩⟨Ψ|TA ). Because |Φ+
d⟩∈
√

+
+
range(Πsym ), |Ψ⟩ = d(X ⊗ IA )|Φd ⟩ ∈ supp (id ⊗ Wd )(|Ψ⟩⟨Ψ|) unconditionally, so E1 = 0
and E2 = I − |Ψ⟩⟨Ψ| are optimal. Computing
the overlap yields ⟨Ψ|(ρR ⊗ Id )|Ψ⟩ = Tr(ρ2A ) =
P
Tr(R2 ) + Tr(AT A) and ⟨Ψ||Ψ⟩⟨Ψ|TA |Ψ⟩ = i,j pi pj |⟨ui |u∗j ⟩|2 = Tr(ρA ρ∗A ) = Tr(R2 ) − Tr(AT A).
The Tr(AT A) terms cancel identically:

Tr(ρ2A ) + Tr(ρA ρ∗A )
2 Tr(R2 )
2(Tr R)2
2
=
≥
=
,
d+1
d+1
d(d + 1)
d(d + 1)
 (d−1)(d+2)
+
1
2
EA
with equality at |Φ+
d ⟩ (R = Id /d). Thus PUD (Id , Wd ) = 2 1 − d(d+1) = 2d(d+1) .
Part (c). For any pure probe |Ψ⟩RA , ⟨Ψ|(id ⊗ Dp )(|Ψ⟩⟨Ψ|)|Ψ⟩ = (1 − p) + dp Tr(ρ2A ) (since
2
TrA (ρR ⊗ Idd · |Ψ⟩⟨Ψ|) = d1 Tr(ρ2R ) = d1 Tr(ρ2A )), minimized at Tr(ρ2A ) = d1 (|Φ+
d ⟩) vs. Tr(ρA ) = 1
(unassisted pure probe), giving both (26) and the exact Chernoff exponents.
P
√
√
Part (d). For any pure bipartite probe |Ψ⟩RA = p0 |ϕ0 ⟩R |0⟩A + 1 − p0 d−1
i=1 |ϕ̃i ⟩R |i⟩A
Pd−1
2
(arbitrary dR ≥ 1, p0 := ⟨0|ρA |0⟩ ∈ [0, 1], i=1 ∥|ϕ̃i ⟩∥2 = 1), the outputs are ρ1 = |Ψ⟩⟨Ψ| and
⟨Ψ|(id ⊗ Wd+ )(|Ψ⟩⟨Ψ|)|Ψ⟩ =

ρ2 = (idR ⊗ A(d)
γ )(|Ψ⟩⟨Ψ|) = |w0 ⟩⟨w0 | + γ(1 − p0 ) σR ⊗ |0⟩⟨0|,
where P
|w0 ⟩ := (IR ⊗ K0 )|Ψ⟩ has squared norm x := ∥w0 ∥22 = p0 + a2 (1 − p0 ) ∈ [a2 , 1] and
dR
σR := d−1
i=1 |ϕ̃i ⟩⟨ϕ̃i | ∈ D(C ).
First, ⟨Ψ|ρ2 |Ψ⟩ = |⟨Ψ|w0 ⟩|2 +γ(1−p0 )p0 ⟨ϕ0 |σR |ϕ0 ⟩ ≥ (p0 +a(1−p0 ))2 ≥ a2 = 1−γ, attained at
p0 = 0 (|1⟩), establishing (27). Second, without ancilla (dR = 1, σR = 1), whenever γ ∈ (0, 1) and
p0 ∈ [0, 1] we have supp(ρ1 ) ⊆ supp(ρ2 ) (for p0 = 0, ρ1 = |1⟩⟨1| lies in span{|0⟩, |1⟩} = supp(ρ2 );
√
√
for p0 ∈ (0, 1), both |0⟩ and |w0 ⟩ = p0 |0⟩ + a 1 − p0 |u⊥ ⟩ lie in supp(ρ2 ), so |Ψ⟩ ∈ supp(ρ2 )),
(d)

un = 1 (1 − ⟨Ψ|ρ |Ψ⟩) ≤ γ , attained at |1⟩; at γ = 1, A (|1⟩⟨1|) = |0⟩⟨0| ⊥ |1⟩⟨1| gives
forcing PUD
2
1
2
2
un = 1.
PUD
Third, for arbitrary dR ≥ 1 and γ ∈ (0, 1) (at p0 = 1, ρ1 = ρ2 gives PUD = 0, so assume
p0 < 1), let {E1 , E2 , E? } be any valid UCD POVM. Since E1 , E2 ≥ 0, E1 + E2 ≤ I, Tr(E1 ρ2 ) = 0
√
(hence E1 |w0 ⟩ = 0), and Tr(E2 ρ1 ) = 0 (hence E2 |Ψ⟩ = 0), write |ŵ0 ⟩ := |w0 ⟩/ x, s := |⟨Ψ|ŵ0 ⟩| =
p0 +a(1−p0 )
x+a√
√
= (1+a)
, p1 := ⟨Ψ|E1 |Ψ⟩, and p2 := ⟨ŵ0 |E2 |ŵ0 ⟩. Evaluating I − E1 − E2 ≥ 0
x
x

on span{|Ψ⟩, |ŵ0 ⟩} yields the Jaeger–Shimony minor (1 − p1 )(1 − p2 ) ≥ s2 [5]. Setting t :=
√
0)
√
1 − p2 ∈ [s2 , 1] gives p1 ≤ 1 − s2 /t. Because s − x = a(1−a)(1−p
≥ 0 identically, s2 ≥ x and
x

2
2
2
d
s
s −xt
≥ 0 on [s2 , 1], so 12 p1 + x2 p2 ≤ 21 (1 − s2 ) (attained at t = 1). Combining
dt − t − xt =
t2
this with Tr(E2 (σR ⊗ |0⟩⟨0|)) ≤ 1 and γ(1 − p0 ) = 1 − x gives


1−x
1 + a + a2 1
a2
a2 + 2a + 2
1
2
PUD (ρ1 , ρ2 ) ≤ (1 − s ) +
=
−
+
x =: Fa (x).
2
2
(1 + a)2
2 (1 + a)2 x
(1 + a)2
a
By strict concavity of Fa (x) (AM–GM), its unique unconstrained maximizer is x∗ := √a2 +2a+2
∈
2
2
2
3
(0, 1). Using the exact factorization 1 − a (a + 2a + 2) = (1 + a)(1 − a − a − a ), we have

12


x∗ > a2 ⇐⇒ a3 + a2 + a < 1 ⇐⇒ γ > γ∗ . When γ ≤ γ∗ , x∗ ≤ a2 , so Fa (x) decreases on [a2 , 1]
2
and peaks at x = a2 (p0 = 0) with value Fa (a2 ) = 1−a
= γ2 . When γ > γ∗ , x∗ ∈ (a2 , 1) gives
2
√
√
2
√
2
−a a +2a+2
. Conversely, the two-qubit probe |Ψ⟩RA = p0 |00⟩ + 1 − p0 |11⟩
Fa (x∗ ) = 1+a+a (1+a)
2
has σR = |1⟩⟨1| ⊥ |0⟩, so E1 := |ŵ0⊥ ⟩⟨ŵ0⊥ | (orthogonal to |w0 ⟩ inside span{|00⟩, |11⟩}) and
E2 := |10⟩⟨10| satisfy E1 E2 = 0, Tr(E1 ρ2 ) = Tr(E2 ρ1 ) = 0, and achieve Fa (x) identically—
closing (28) and showing C 1 -tangency at γ = γ∗ (since Fa′ ∗ (a2∗ ) = 0).
(b) Three-Tier Hierarchy (Id vs. Wd+ )

(a) Amplitude-Damping Ratio ΓEA (s)
√

1−s2
2−s
1
Phase II ( √1 ≤ s ≤ 1): s(2−s)
2

Phase III (s ≤ √1 ):

2

2

Norm ∥Id − Wd+ ∥

Phase I (s ≥ 1): ΓEA = 1

Ratio ΓEA (s)

2(d−1)(d+2)
d(d+1)
2d
C
Complex ∥ · ∥1→1 = d+1
2(d−1)
Real ∥ · ∥R
1→1 = d+1

Entangled ∥ · ∥⋄ =

Peak ΓEA ( 12 ) = √2 ≈ 1.155
3

1.15
1.10
1.05

2.0

1.5

1.0
1.00

0

1
2

√1
2

1

s

0.5
2

4

6

8

10

d

Figure 1: Exact channel-discrimination phase transitions and three-tier hierarchies. (a) Universal
entanglement-advantage ratio ΓEA (s) for equal-prior multilevel amplitude damping across all
1
dimensions d ≥ 2 (Corollary 2.1):
√ C -smooth transitions occur at s1 = 1 (entangled probe
detaches from √
|1⟩) and s2 = 1/ 2 (unassisted probe detaches from |1⟩), with universal peak
ΓEA (1/2) = 2/ 3. (b) Exact three-tier hierarchy Real < Complex ≤ Entangled for Id vs. Wd+
across d = 2, . . . , 10 (Corollary 3.1): at d = 2 complex probes double real probes and match
the diamond norm identically ( 32 < 43 = 43 ), while for d ≥ 3 a strict entanglement gap emerges
peaking at 51 for d ∈ {4, 5}.

7

Independent Verification Artifacts and Scope Boundary

All quantitative pillars of Theorems 2.1–6.1 are backed by two independent verification artifacts
in https://github.com/lluiseriksson/quantum-channel-discrimination-geometry:
1. Standalone Zero-Mathlib Lean 4.36.0 Formalization
(lean/QuantumChannelDiscrimination.lean, lean/AuditAxioms.lean): Contains 26 formally
proved non-vacuous integer and natural algebraic/combinatorial theorems compiled with
-DwarningAsError=true, zero sorry, zero external imports, and audited via #print axioms to
depend exclusively on Lean 4 core axioms:
 Theorem 2.1 & Corollary 2.1 (6 theorems): ad_det_factorization,
ad_discriminant_perfect_square, ad_watrous_dual_quadratic_closure,
ad_equal_prior_ea_c1_tangency, ad_equal_prior_un_c1_tangency, and
ad_universal_ratio_ceiling_two_over_sqrt3.
 Theorem 3.1 & Corollary 3.1 (5 theorems): covariant_2d_discriminant_identity,
covariant_id_wp_imaginarity_gap, covariant_id_wp_entanglement_gap,
covariant_id_wp_entanglement_gap_peak_d4_d5, and
covariant_wh_entanglement_ratio_identity.

13


 Theorem 4.1 (5 theorems): wh_multicopy_parity_cancellation, odd_subset_power_gap_pos,
wh_multicopy_strict_monotone_in_N, wh_multicopy_blind_guessing_threshold_identity, and
wh_multicopy_strict_ea_gap.
 Theorem 5.1 (5 theorems): pauli_qubit_walsh_inverse_identity,
pauli_qubit_universal_ceiling_three_halves, pauli_qubit_ceiling_tightness_isotropic,
symplectic_bent_pauli_counts, and depolarizing_vs_symplectic_bent_separation.
 Theorem 6.1 (5 theorems): ucd_wh_double_helstrom_boost, ucd_id_wp_three_tier_strict,
ucd_depolarizing_exact_ratio, chernoff_depolarizing_strict_separation, and
ucd_ad_tribonacci_factorization.

2. Zero-Float Symbolic and Matrix Suite
(scripts/verify_quantum_channel_discrimination.py,
tests/test_quantum_channel_discrimination.py): Six pytest modules using exact rational,
algebraic, and symbolic SymPy arithmetic exclusively, enforced by a static AST audit
(ZERO_FLOAT_AST_CLEAN):
 Explicit 4 × 4 (d = 2) and 9 × 9 (d = 3) primal–dual Watrous SDP matrix closures
and complementary-slackness√
uniqueness checks for Theorem 2.1 across Phase I,
Phase II equal-prior peak (2/ 3), c10 = 0, A = 0, both c10 c11 > 0 blind-guessing
regimes, general-q unassisted matrices, and exact symbolic C 1 jumps;
 Explicit d = 2, 3, 4, 5 real, maximally imaginary, and maximally entangled matrix
checks for Id vs. Wd± (verifying the 1/5 peak gap at both d = 4 and d = 5);
 Explicit odd-subset global-transpose matrix positivity and exact trace norms on 4 × 4
Bell states, 8 × 8 3-qubit GHZ/W states, and 9 × 9 2-qutrit maximally entangled
states plus the blind-guessing threshold qc (3, 2) = 1/5;
 Exact 1-qubit Pauli Walsh–Hadamard ceiling checks and explicit 16 × 16 Choi
operator identity verifying the 10-symmetric / 6-antisymmetric 2-qubit
symplectic-bent Pauli realization of W4± ;
 Exact d = 2, 3, 4 UCD POVMs and pure–mixed Quantum Chernoff exponents across
all four channel families, including explicit
4 × 4/9 × 9 Phase II Tribonacci UCD
√
POVMs at γ = 3/4 (achieving (7 − 13)/9 > 3/8) and symbolic C 1 -smoothness
modulo a3 + a2 + a − 1.

Scope Boundary and Open Problems
Our exact formulas cover uniform-rate multilevel amplitude-damping channels, the full O(d)covariant simplex, N -copy parallel Werner–Holevo discrimination, 1-qubit and symplectic-bent
n-qubit Pauli channels, and single-shot UCD/Chernoff comparisons. Four natural open directions
remain:
1. Generalized (finite-temperature) amplitude damping: Extending Theorem 2.1’s
rank-2 Watrous SDP closure to nonzero thermal population Nth ∈ (0, 1) (where K2 , K3
break the zero-temperature ground-state absorption structure) remains open.
2. Adaptive no-ancilla N -copy Werner–Holevo discrimination: Theorem 4.1 rules out
parallel multipartite input-entanglement advantage without ancilla; determining whether
d−1 N
adaptive intermediate operations without a persistent ancilla can beat 2(1−( d+1
) ) remains
open.
3. Sharp universal ΓEA ceiling over all n-qubit Pauli channels (n ≥ 2): While Theon
rem 5.1 proves ΓEA ≤ 3/2 for n = 1 and constructs symplectic-bent pairs achieving 2 2+1 ,
n
determining whether 2 2+1 is the exact global maximum over all n-qubit Pauli channel pairs
for n ≥ 2 remains open.
14


4. Nonuniform multilevel amplitude damping: Extending Theorem 2.1 to d-level channels with distinct decay rates γ1,i ̸= γ1,j across excited levels is an inviting open direction.

Acknowledgments and AI-Assistance Disclosure
The author thanks the open-source Lean 4 and SymPy communities for verification tooling. Computational exploration, Lean 4 formalization drafting, zero-float symbolic verification scripting,
and manuscript typesetting were assisted by Google Antigravity, with all mathematical statements, proofs, and verification artifacts audited and approved by the author.

References
[1] K. M. R. Audenaert, J. Calsamiglia, R. Muñoz-Tapia, E. Bagan, Ll. Masanes, A. Acı́n, and
F. Verstraete, Discriminating states: the quantum Chernoff bound, Phys. Rev. Lett. 98,
160501 (2007).
[2] A. Chefles, Unambiguous discrimination between linearly independent quantum states, Phys.
Lett. A 239, 339–347 (1998).
[3] R. Duan, Y. Feng, and M. Ying, Perfect distinguishability of quantum operations, Phys. Rev.
Lett. 103, 210501 (2009).
[4] A. W. Harrow, A. Hassidim, D. W. Leung, and J. Watrous, Adaptive versus nonadaptive
strategies for quantum channel discrimination, Phys. Rev. A 81, 032339 (2010).
[5] G. Jaeger and A. Shimony, Optimal distinction between two non-orthogonal quantum states,
Phys. Lett. A 197, 83–87 (1995).
[6] V. Katariya and M. M. Wilde, Evaluating the advantage of adaptive strategies for quantum
channel distinguishability, Phys. Rev. A 104, 052406 (2021).
[7] A. Yu. Kitaev, Quantum computations: algorithms and error correction, Russian Math.
Surveys 52, 1191–1249 (1997).
[8] M. Piani and J. Watrous, All entangled states are useful for channel discrimination, Phys.
Rev. Lett. 102, 250501 (2009).
[9] S. Pirandola, R. Laurenza, C. Lupo, and J. L. Pereira, Fundamental limits to quantum
channel discrimination, npj Quantum Inf. 5, 50 (2019).
[10] M. Rexiti and S. Mancini, Discriminating qubit amplitude damping channels, J. Phys. A:
Math. Theor. 54, 165303 (2021).
[11] M. F. Sacchi, Optimal discrimination of quantum operations, Phys. Rev. A 71, 062340 (2005).
[12] R. R. Smith, Completely bounded maps between C ∗ -algebras, J. London Math. Soc. s2-27,
157–166 (1983).
[13] G. Wang and M. Ying, Unambiguous discrimination among quantum operations, Phys. Rev.
A 73, 042301 (2006).
[14] J. Watrous, Notes on super-operator norms induced by Schatten norms, Quantum Inf. Comput. 5, 58–68 (2005).
[15] J. Watrous, Semidefinite programs for completely bounded norms, Theory Comput. 5, 217–
238 (2009).
15


[16] J. Watrous, The Theory of Quantum Information, Cambridge University Press (2018).
[17] R. F. Werner and A. S. Holevo, Counterexample to an additivity conjecture for output purity
of quantum channels, J. Math. Phys. 43, 4353–4357 (2002).
[18] K.-D. Wu, T. V. Kondra, S. Rana, C. M. Scandolo, G.-Y. Xiang, C.-F. Li, G.-C. Guo,
and A. Streltsov, Operational resource theory of imaginarity, Phys. Rev. Lett. 126, 090401
(2021).

16

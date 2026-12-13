# Exact Covariant Quantum Error-Correction and Approximate Knill-Laflamme Geometry

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-79JHQ5H88Q9BFTV5/](https://airr.science/papers/ARR-2026-79JHQ5H88Q9BFTV5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-79JHQ5H88Q9BFTV5/ARR-2026-79JHQ5H88Q9BFTV5-v1.pdf](https://airr.science/papers/ARR-2026-79JHQ5H88Q9BFTV5/ARR-2026-79JHQ5H88Q9BFTV5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-79JHQ5H88Q9BFTV5` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Mathematical Physics, Combinatorics
- **Keywords:** covariant quantum error correction, Eastin-Knill theorem, approximate quantum error correction, Knill-Laflamme conditions, Petz recovery map, Barnum-Knill bound, Catalan numbers, Dicke states, amplitude damping code, quantum reference frames, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.40/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202679jhq5h88q9bftv5.v1](https://n2t.net/ark:/77985/a1arr202679jhq5h88q9bftv5.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Covariant Quantum Error-Correction and Approximate Knill-Laflamme Geometry. AIRR.SCIENCE, ARR-2026-79JHQ5H88Q9BFTV5 (v1). https://airr.science/papers/ARR-2026-79JHQ5H88Q9BFTV5/

```bibtex
@article{arr_2026_79jhq5h88q9bftv5,
  author  = {Lluis Eriksson},
  title   = {{Exact Covariant Quantum Error-Correction and Approximate Knill-Laflamme Geometry}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-79JHQ5H88Q9BFTV5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-79JHQ5H88Q9BFTV5/},
}
```

## Abstract

We establish five exact, non-asymptotic theorems characterizing the sharp fidelity geometry of covariant and approximate quantum error-correcting codes. First, for any n-subsystem U(1)-covariant code with arbitrary code dimension K >= 2, arbitrary local dimensions d_i >= 2, and erasure weights p_i > 0, binary-POVM Uhlmann data processing, an exact binary Bhattacharyya inequality, unitary dilation on |+/-_L>, Cauchy-Schwarz, and Jensen's inequality yield the sharp universal non-asymptotic floors 1 - F_{e,ext}* >= (1 - sqrt(1 - eta^2))/2 and 1 - F_wc* >= (1 - sqrt(1 - eta^2))/2 (both strictly stronger than eps_EA* >= eta/2 for all eta in (0, 1]). For uniform single-qubit erasure we resolve the complete finite-n phase diagram: half-filled Dicke codes saturate both 1 - F_e* and 1 - F_wc* with exact finite-n equality for every charge gap m >= 2 (n == m mod 2), whereas for m = 1 untwisted adjacent Dicke codes suffer a non-vanishing infidelity plateau (5 - 2*sqrt(2))/8 ~= 0.2714. Partitioning weight-(k+1) bitstrings into Catalan-many (C_k = (1/(k+1))*C(2k, k)) free Z_n-orbits produces a purely real +/-1 Catalan-orbit code that saturates both 1 - F_e* and 1 - F_wc* with exact equality for every odd n = 2k + 1 >= 5 (C_k >= 2), while at n = 3 (C_1 = 1 < 2) a phase-obstruction and concavity proof establishes the exact balanced optimum F_e* = (2 + sqrt(3))/4, strictly below the universal floor. Second, using sandwiched Renyi-2 data processing on Bell-basis measurements, we prove the exact finite-dimensional refinement of the Barnum-Knill Petz near-optimality law, F_e(R_P o E) >= (F_e*)^2 + (1 - F_e*)^2/(K^2 - 1), valid for every unital or non-unital channel on C^K and saturated identically by K-dimensional depolarizing channels (and tightened to denominator K - 1 for dephasing channels). Third, on the 4-qubit Leung-Nielsen-Chuang-Yamamoto (LNCY) amplitude-damping code, we derive the exact block-diagonal all-gamma Petz fidelity with small-gamma expansion 1 - F_e^Petz(gamma) = (7/4)*gamma^2 + (1 - 1/sqrt(2))*gamma^3 + O(gamma^4), construct an explicit 11-Kraus CPTP syndrome decoder attaining (5/4)*gamma^2 - (1/16)*gamma^4 + O(gamma^5), and prove via a uniform non-asymptotic 15-block (spanning all 16 Kraus dimensions) Beny-Oreshkov AM-GM sum-of-squares dual bound that 1 - F_e*(LNCY_gamma) = (5/4)*gamma^2 + O(gamma^3), establishing the exact asymptotic Petz-to-optimal infidelity ratio 7/5. Fourth, Minkowski's L^2 inequality yields the sharp nonlinear worst-case-vs.-entanglement law (K*sqrt(F_e) - (K - 1))_+^2 <= F_wc <= (K*F_e + 1)/(K + 1), strictly tighter than eps_wc <= K*eps_e and saturated at both endpoints for every K >= 2. Fifth, for reference-frame-assisted U(1)-covariant codes, we prove an exact catalysis no-go (delta_ref = 0 gives zero improvement) and exact saturation of the disturbance threshold delta_ref = Delta T_L / Delta T_R = m/M at F_e* = 1 for every integer M >= 2 and every 1 <= m <= M. All 26 algebraic, combinatorial, list-inductive, finite-matrix, and uniform sum-of-squares certificates are formally verified in standalone zero-Mathlib Lean 4.36.0 (zero sorry, core axioms only) alongside an AST-audited zero-float SymPy suite.

## Full Text

AIRR.SCIENCE · ARR-2026-79JHQ5H88Q9BFTV5 v1 [Quantum Information] 7 Dec 2026

Exact Covariant Quantum Error-Correction and
Approximate Knill–Laflamme Geometry
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
We establish five exact, non-asymptotic theorems characterizing the sharp fidelity geometry
of covariant and approximate quantum error-correcting codes. First, for any n-subsystem U (1)covariant code with arbitrary code dimension K ≥ 2, arbitrary local dimensions di ≥ 2, and
erasure weights pi > 0, binary-POVM Uhlmann data processing, an exact binary Bhattacharyya
inequality, unitary dilation on |±L ⟩, Cauchy–Schwarz,
and Jensen’s inequality
yield the sharp
√
√
1−

1−η 2

1−

1−η 2

∗
∗
and 1 − Fwc
≥
(both strictly
universal non-asymptotic floors 1 − Fe,ext
≥
2
2
∗
stronger than εEA ≥ η/2 for all η ∈ (0, 1]). For uniform single-qubit erasure we resolve the
∗
complete finite-n phase diagram: half-filled Dicke codes saturate both 1 − Fe∗ and 1 − Fwc
with exact finite-n equality for every charge gap m ≥ 2 (n ≡ m (mod 2)), whereas
for m = 1
√
untwisted adjacent Dicke codes suffer a non-vanishing infidelity plateau
(5
−
2
2)/8
≈ 0.2714.

2k
1
Partitioning weight-(k + 1) bitstrings into Catalan-many (Ck = k+1
k ) free Zn -orbits produces
∗
a purely real ±1 Catalan-orbit code that saturates both 1 − Fe∗ and 1 − Fwc
with exact equality
for every odd n = 2k + 1 ≥ 5 (Ck ≥ 2), while at n = 3 (C1 = 1 < 2)
a
phase-obstruction
√
and concavity proof establishes the exact balanced optimum Fe∗ = 2+4 3 , strictly below the
universal floor. Second, using sandwiched Rényi-2 data processing on Bell-basis measurements,
we prove the exact finite-dimensional refinement of the Barnum–Knill Petz near-optimality law,
Fe (RP ◦ E) ≥ (Fe∗ )2 + (1 − Fe∗ )2 /(K 2 − 1), valid for every unital or non-unital channel on CK
and saturated identically by K-dimensional depolarizing channels (and tightened to denominator
K−1 for dephasing channels). Third, on the 4-qubit Leung–Nielsen–Chuang–Yamamoto (LNCY)
amplitude-damping code, we derive the exact block-diagonal all-γ Petz fidelity with small-γ
expansion 1 − FePetz (γ) = 74 γ 2 + (1 − √12 )γ 3 + O(γ 4 ), construct an explicit 11-Kraus CPTP
1 4
γ +O(γ 5 ), and prove via a uniform non-asymptotic 15-block
syndrome decoder attaining 54 γ 2 − 16
(spanning all 16 Kraus dimensions) Bény–Oreshkov AM–GM sum-of-squares dual bound that
1−Fe∗ (LNCYγ ) = 54 γ 2 +O(γ 3 ), establishing the exact asymptotic Petz-to-optimal infidelity ratio
7
Minkowski’s L2 inequality yields the sharp nonlinear worst-case-vs.-entanglement
5 . Fourth,
√
e +1
law (K Fe − (K − 1))2+ ≤ Fwc ≤ KF
K+1 , strictly tighter than εwc ≤ Kεe and saturated at
both endpoints for every K ≥ 2. Fifth, for reference-frame-assisted U (1)-covariant codes, we
prove an exact catalysis no-go (δref = 0 gives zero improvement) and exact saturation of the
disturbance threshold δref = ∆TL /∆TR = m/M at Fe∗ = 1 for every integer M ≥ 2 and every
1 ≤ m ≤ M . All 26 algebraic, combinatorial, list-inductive, finite-matrix, and uniform sumof-squares certificates are formally verified in standalone zero-Mathlib Lean 4.36.0 (zero sorry,
core axioms only) alongside an AST-audited zero-float SymPy suite.

1

Introduction

The tension between continuous symmetries and quantum error correction (QEC) is anchored by
the Eastin–Knill no-go theorem [1], which rules out exact finite-dimensional QEC codes supporting
a universal transversal gate set. Over the past decade, quantitative versions of this obstruction
have connected covariant QEC to quantum metrology, resource theories of asymmetry, and holographic bulk reconstruction [2, 3, 4, 5, 6]. In parallel, the general theory of approximate QEC
1


(AQEC)—initiated by the 4-qubit amplitude-damping code of Leung, Nielsen, Chuang, and Yamamoto (LNCY) [8], extended to channel-adapted semidefinite programming by Fletcher, Shor,
and Win [9, 10], and structured via the Petz transpose recovery [13, 15, 17] and complementarychannel duality [16]—governs how closely near-optimal decoders approach the fundamental fidelity
ceiling and how entanglement fidelity [11] relates to average and worst-case fidelity [14].
Despite this rich literature, five sharp finite-dimensional geometric questions remained unresolved at the level of exact non-asymptotic equalities:
1. Exact finite-n covariant erasure geometry and the m = 1 phase transition. Asymptotic covariant QEC bounds such as εEA ≳ ∆TL /(2n∆T ) [2, 5] drop higher-order curvature
p terms in
∗
η, do not establish the matching exact factor-1/2 worst-case floor 1 − Fwc ≥ (1 − 1 − η 2 )/2
for arbitrary local dimensions, and do not resolve the adjacent-weight regime m = 1, where
untwisted Dicke codes fail catastrophically while cyclic-orbit codes can cancel single-qubit
coherence leakage.
2. Exact finite-K Barnum–Knill Petz near-optimality. The classic Barnum–Knill bound Fe (RP ◦
E) ≥ (Fe∗ )2 [15] ignores the code dimension K; at the completely depolarizing limit Fe∗ =
1/K 2 , the Petz map still attains 1/K 2 rather than 1/K 4 , leaving an exact finite-K quadratic
correction uncharacterized for general (including non-unital) channels.
3. Exact Petz-vs.-optimal separation on the 4-qubit LNCY code. While Fletcher, Shor, and
Win [9, 10] identified channel-adapted SDP recoveries achieving leading infidelity 54 γ 2 on the
4-qubit LNCY code [8] and transpose recovery was analyzed in [17], neither the exact blockdiagonal all-γ Petz infidelity expansion nor an analytic uniform Bény–Oreshkov dual upper
bound establishing the exact asymptotic Petz-to-optimal ratio 57 was previously available.
4. Exact worst-case-vs.-entanglement fidelity envelope on CK . Linear comparisons εwc ≤ Kεe
are loose for all εe > 0 and fail to capture the exact lower boundary of the achievable (Fe , Fwc )
region over all CPTP channels on CK .
5. Exact catalysis no-go and all-(M, m) reference-frame saturation. Clock and reference-frame
schemes [3] circumvent Eastin–Knill by consuming asymmetry, yet the exact trade-off between
single-subsystem erasure infidelity and reference-register trace-distance disturbance δref , including whether coherent catalysis (δref = 0) can yield any gain and whether exact QEC
saturates δref = m/M for every integer pair (M, m), lacked an exact non-asymptotic characterization.
Table 1 summarizes the five master theorems proved in Sections 2–6 and cross-references each
theorem with its standalone Lean 4.36.0 and zero-float SymPy verification artifacts.
Notation and fidelity conventions. For a quantum code specified by an isometry V : CK → HS
(K P
≥ 2) and a noise channel E : L(HS ) → L(HB ), write EV (ρ) := E(V ρV † ) and let |ΦK ⟩ :=
K−1
K
K
√1
x=0 |x⟩R |x⟩L be the maximally entangled state on CR ⊗ CL . For any CPTP recovery R :
K
K ) and effective channel M := R ◦ E , we use the squared Uhlmann fidelity [12]
L(HB ) → L(Cp
V
√ √ 2
F (ρ, σ) := Tr
σ ρ σ , the entanglement fidelity [11]

Fe (M) := ⟨ΦK |(idR ⊗ M)(|ΦK ⟩⟨ΦK |)|ΦK ⟩ =

1 X
|Tr(Mj )|2
K2
j

†
j Mj ρMj , the worst-case pure-state fidelity Fwc (M) :=
e (M)+1
min|ψ⟩∈CK ,∥ψ∥=1 ⟨ψ|M(|ψ⟩⟨ψ|)|ψ⟩, the Haar-average fidelity Favg (M) = KFK+1
[14], and the op∗
∗
timal recovery fidelities FP
(E
)
:=
max
F
(R
◦
E
)
and
F
(E
)
:=
max
F
(R
◦ EV ). For an
V
R e
V
R wc
e
wc V
n
erasure
channel Eer (σ) = i=1 pi |i⟩⟨i|F ⊗ Tri (σ) with known
P
P erasure flag F and probabilities pi > 0
( ni=1 pi = 1), the entanglement fidelity is Fe∗ (Eer ◦ V) = ni=1 pi Fe∗ (Ei ) where Ei (ρ) := Tri (V ρV † ).

for any Kraus representation M(ρ) =

P

2


Table 1: Summary of the five exact theorems, saturating constructions, and machine-checked verification artifacts.
Result

Exact Law / Sharp Boundary

Exact Saturation /
Separation

Formal Audit (Lean /
SymPy)

Both saturated by Dicke
(m ≥ 2) & real ±1
Catalan-orbit (m = 1, odd
n ≥ 5, Ck ≥ 2); n√= 3
balanced opt. 2+4 3

Thms 1–8
(bhattacharyya_*,
catalan_*, n3_*);
verify_theorem_2_1

√

Thm 2.1

Thm 3.1

Thm 4.1

Thm 5.1

Thm 6.1

1−η 2
,
2
√ 2
1−
1−η
∗
1 − Fwc
≥
2
∗
1 − Fe,ext
≥

1−

(1−F ∗ )2

e
(all
Fe (RP ◦ E) ≥ (Fe∗ )2 + K 2 −1
CPTP, unital or non-unital);
denom. K − 1 for dephasing

Exact for all K ≥ 2 on
depolarizing & dephasing;
qubit ADγ strict all-γ &
ratio → 2
Explicit 11-Kraus RLNCY
LNCY 4-qubit:
1 4
γ ; uniform
1−FePetz = 74 γ 2 +(1− √12 )γ 3 +O(γ 4 ) gives 54 γ 2 − 16
5 2
∗
3
15-block
SOS
bound;
exact
vs. 1 − Fe = 4 γ + O(γ )
ratio 75
√
e +1
(K Fe − (K − 1))2+ ≤ Fwc ≤ KF
Lower: single-level ADp ;
K+1
(strictly tighter than εwc ≤ Kεe )
upper: K-dim depolarizing;
Weyl/Pauli channels reverse
to Fwc ≥ Fe
L −∆TR δref )+
√P
; exact
ηref = (∆T
2
i (∆Ti )

/pi

catalysis no-go at δref = 0

m
Exact Fe∗ = 1 at δref = M
for all M ≥ 2, 1 ≤ m ≤ M
(4M -orbit, 2M -Dicke,
4-qubit code)

Thms 9–13
(barnum_knill_*,
qubit_amplitude_*);
verify_theorem_3_1
Thms 14–18 (lncy_*);
verify_theorem_4_1

Thms 19–22
(minkowski_*,
single_level_*,
horodecki_*);
verify_theorem_5_1
Thms 23–26 (holder_*,
dicke_reference_*,
four_qubit_*);
verify_theorem_6_1

P
For a K-dimensional code with logical generator TL = a λa |a⟩⟨a| (eigenvalues λmin < λmax , spread
∗
∆TL := λmax − λmin > 0), we also consider the extremal-pair entanglement fidelity Fe,ext
, defined
as the optimal entanglement fidelity restricted to the two-dimensional extremal logical subspace
span{|λmin ⟩, |λmax ⟩} (which coincides identically with Fe∗ whenever K = 2). The Petz transpose
recovery map [13, 15] with respect to the maximally mixed code state πK := IK /K is defined on
supp(σB ), σB := EV (πK ), by
RP (Y ) :=

2


1 † −1/2 −1/2 
EV σB Y σB
+ Tr (I − ΠσB )Y πK .
K

Exact Non-Asymptotic Eastin–Knill Law and the Catalan-Orbit
Phase Diagram

N
Let HS = ni=1 Hi with arbitrary local dimensions di ≥ 2 and local Hermitian generators Ti ∈ L(Hi )
of spectral spread ∆Ti := λmax (Ti ) − λmin (Ti ) > 0. A code isometry VP: CK → HS (K ≥ 2) is U (1)n
covariant (as an encoding channel V (·)V † ) with respect to TS :=
i=1 Ti and logical generator
K
−iθT
S V = e−icθ V e−iθTL for all θ ∈ R,
TL ∈ L(C ) (∆TL > 0) if there exists c ∈ R such that e
equivalently TS V = V TL + cV .
Lemma 2.1 (Exact Binary Bhattacharyya Bound). For every u, v ∈ [0, 1],
p
p
√
(1 − u)(1 − v) + uv ≤
1 − (v − u)2 ,

(1)

with equality if and only if u = v or u + v = 1.
Proof. Both sides are nonnegative, and 1 − (v − u)2 − ((1 − u)(1 − v) + uv) = u(1 − u) + v(1 − v) ≥ 0,
while direct expansion yields
2
1 − (v − u)2 − (1 − u)(1 − v) − uv − 4(1 − u)(1 − v)uv = (u − v)2 (u + v − 1)2 ≥ 0.
3


Taking square roots yields (1), with equality if and only if (u − v)(u + v − 1) = 0, i.e., u = v or
u + v = 1. (Cleared-denominator integer versions are certified in Lean as bhattacharyya_binary_
exact_identity and bhattacharyya_binary_tight_iff.)
Theorem 2.1 (Exact Non-Asymptotic
Quantitative Eastin–Knill Law and Finite-n Phase DiaNn
K
gram). Let V : C →
i=1 Hi be any U (1)-covariant
P code with logical spread ∆TL > 0, local
spreads ∆Ti > 0, and erasure probabilities pi > 0 ( ni=1 pi = 1). Define the weighted covariance
parameter
∆TL
η := pPn
∈ (0, 1].
(2)
2
i=1 (∆Ti ) /pi
(a) Universal non-asymptotic entanglement and worst-case floors. Both the optimal
∗
extremal-pair entanglement fidelity Fe,ext
(equal to Fe∗ for K = 2) and the optimal worst-case
∗
pure-state fidelity Fwc obey the exact common floor
s
p
p
q
2

1
−
1
−
η
1
−
1 − η2
η
∗
∗
∗
min 1 − Fe,ext
, 1 − Fwc
≥
,
ε∗EA := 1 − Fe,ext
≥
> ,
2
2
2
(3)
√
1−

1−η 2

∗ = 2 (1 − F ∗ ) ≥
.
while on any K = 2 code the Haar-average infidelity satisfies 1 − Favg
e
3
3
∆TL
For uniform erasure (pi = 1/n, ∆Ti = ∆T ) one has η = n∆T ; for proportional erasure
P
L
(pi = ∆Ti / j ∆Tj ) one has η = P∆T∆T
.
j
j

(b) Complete single-qubit-erasure phase diagram (K = 2, Ti = |1⟩⟨1|, ∆Ti = 1, ∆TL =
m ∈ {1, . . . , n − 1}, pi = 1/n).
n
 Charge gap m ≥ 2 (n ≡ m (mod 2)): The half-filled Dicke code spanned by |D(n−m)/2
⟩
n
and |D(n+m)/2 ⟩ saturates (3) simultaneously for both entanglement and worst-case fidelity
with exact finite-n equality,
p
p
1 − 1 − m2 /n2
1 − 1 − m2 /n2
∗
∗
∗
1 − Fe = 1 − Fwc =
,
1 − Favg =
,
2
3

attained by the Petz transpose recovery RP , whose effective channel is pure Z-dephasing.
 Untwisted adjacent Dicke failure (m = 1, n = 2k + 1): The adjacent Dicke code
2k+1
span{|Dk2k+1 ⟩, |Dk+1
⟩} has exact optimal entanglement fidelity (attained by Petz recovery)
p
√
2
√
2 k + 2(k + 1)
3+2 2
Dicke
Fe
(2k + 1) =
<
(∀k ≥ 1),
8(2k + 1)
8
√
so its infidelity never vanishes as n → ∞, approaching the constant plateau (5−2 2)/8 ≈
0.271447.
 Catalan-orbit exact
 saturation (m = 1, odd n = 2k + 1 ≥ 5): Since gcd(k + 1, 2k +
1) = 1, the 2k+1
weight-(k + 1) bitstrings partition into exactly the Catalan number
 k+1
1 2k
Ck = k+1 k free Zn -orbits of size n (with Ck ≥ 2 for every k ≥ 2). Choosing any two
disjoint orbits O1 , O2 defines the purely real ±1 Catalan-orbit code
!
X
X
1
|0L ⟩ = |Dkn ⟩,
|1L ⟩ = √
|y⟩ −
|y⟩ ,
2n y∈O
y∈O
1

2

which annihilates every single-qubit off-diagonal coherence Trī (|0√
L ⟩⟨1L |) = 0 identically
∗ =
and saturates (3) with exact equality 1 − Fe∗ = 1 − Fwc

4

1−

1−1/n2
.
2


 Exact n = 3, m = 1 Catalan obstruction (C1 = 1 < 2): Among all balanced n = 3, m = 1
covariant codes (|⟨x|0L ⟩|2 = |⟨y|1L ⟩|2 = 1/3 on weight-1 and weight-2 supports), no code
can annihilate all three single-qubit coherences. The Z3 phase-twisted code


1
|0L ⟩ = √ |100⟩ + ω|010⟩ + ω 2 |001⟩ ,
3
√

|1L ⟩ = |D23 ⟩,

ω = e2πi/3 ,

√

achieves Fe∗ = 2+4 3 (1 − Fe∗ = 2−4 3 ≈ 0.066987, improving untwisted Dicke 31 by nearly
5×), and is globally optimal
over all balanced n = 3, m = 1 codes—strictly above
√
3−2 2
the universal floor 6 ≈ 0.028595.
Proof. Part (a). Restrict to the extremal logical pair {|0L ⟩, |1L ⟩} := {|λmin ⟩, |λmax ⟩} with TS |0L ⟩ =
(λmin + c)|0L ⟩ and TS |1L ⟩ = (λmax + c)|1L ⟩. For each site i ∈ {1, . . . , n}, shift and rescale Ti to the
positive operator Ai := (Ti − λmin (Ti )I)/∆Ti satisfying 0 ≤ Ai ≤ I (hence {I − Ai , Ai } is a valid
(i)
(i)
binary POVM on Hi ). Let ρx := Trī (|xL ⟩⟨xL |) for x ∈ {0, 1}, and define ui := Tr(Ai ρ0 ) ∈ [0, 1],
P
(i)
vi := Tr(Ai ρ1 ) ∈ [0, 1], and δi := ∆Ti (vi − ui ). Because TS = i Ti , taking expectations in |1L ⟩
and |0L ⟩ gives
n
X
δi = ⟨1L |TS |1L ⟩ − ⟨0L |TS |0L ⟩ = ∆TL .
(4)
i=1

Entanglement fidelity floor: Fix a site i. By Bény–Oreshkov duality [16], the entanglement fidelity
of the single-site erasure channel Ei (ρ) = Tri (V ρV † ) on the extremal qubit satisfies


X
1
I2
Fe∗ (Ei ) = max F 
⊗ τ .
|x⟩⟨y|R ⊗ Trī (|xL ⟩⟨yL |),
τ ≥0,Tr τ =1
2
2
x,y∈{0,1}

Applying the CPTP pinching channel PZ (·) = |0⟩⟨0|R (·)|0⟩⟨0|R + |1⟩⟨1|R (·)|1⟩⟨1|R (data processing
for F ) eliminates the off-diagonal blocks and yields
q
q
2
q
(i)
(i)
(i) (i)
F (ρ0 , τ ) + F (ρ1 , τ )
1 + F (ρ0 , ρ1 )
∗
 =
,
Fe (Ei ) ≤ max 
τ
2
2
where the last equality is the Bures midpoint identity (attained at the fidelity midpoint τ , and equal
(i) (i)
to Fe∗ (Ei ) whenever Trī (|0L ⟩⟨1L |) = 0). Applying the binary POVM {I − Ai , Ai } to (ρ0 , ρ1 ) and
invoking data processing of Uhlmann fidelity plus Lemma 2.1 yields
s
q
p
p
√
δi2
(i) (i)
F (ρ0 , ρ1 ) ≤
(1 − ui )(1 − vi ) + ui vi ≤
1 − (vi − ui )2 = 1 −
.
(∆Ti )2
Averaging over i with weights pi , applying Jensen’s inequality to the concave map x 7→
[0, 1], and applying Cauchy–Schwarz (cauchy_schwarz_list) with (4),
!2
! n
!
√
n
n
X
X
X
pi δ i
∆Ti
(∆Ti )2
δi2
2
(∆TL ) =
≤
pi
,
√ ·
pi ∆Ti
pi
(∆Ti )2
i=1

i=1

√

1 − x on

i=1

√
1− 1−η 2
2 /(∆T )2 ≥ η 2 (note |v − u | ≤ 1 guarantees η ≤ 1), whence 1 − F ∗
p
δ
≥
. The
i
i
e,ext
i i i
2
qi √
1− 1−η 2
strict inequality
> η2 follows from (1 − η 2 /2)2 − (1 − η 2 ) = η 4 /4 > 0 (eastin_knill_
2
strict_improvement_over_linear).
Sharp worst-case fidelity floor (valid directly for all K ≥ 2): Consider the orthogonal logical
superpositions |±L ⟩ := √12 (|0L ⟩ ± |1L ⟩) ∈ CK . For each site i, define the Hermitian contraction
q
Hi := Ii − 2Ai (−Ii ≤ Hi ≤ Ii ) and its unitary dilation Ui := Hi + i Ii − Hi2 ∈ U(Hi ), which
gives

P

5


satisfies Hi = 21 (Ui + Ui† ). By Uhlmann’s theorem applied to the purifications |±L ⟩ ∈ Hi ⊗ Hī of
Ei (|±L ⟩⟨±L |) and the triangle inequality,
q

F Ei (|+L ⟩⟨+L |), Ei (|−L ⟩⟨−L |) = max ⟨−L |(W ⊗ Iī )|+L ⟩ ≥ ⟨−L |(Hi ⊗ Iī )|+L ⟩
W ∈U(Hi )


1
⟨0L |Hi |0L ⟩ − ⟨1L |Hi |1L ⟩ + i Im⟨0L |Hi |1L ⟩
2
|δi |
1
≥ (1 − 2ui ) − (1 − 2vi ) = |vi − ui | =
.
2
∆Ti
=

(i)

Now let R = {Ri } be any CPTP recovery (Ri : L(Hī ) → L(CK )), set σ± := Ri (Ei (|±L ⟩⟨±L |)),
(i)
(i)
(i)
(i)
p± := ⟨±L |σ± |±L ⟩, and fi := 12 (p+ + p− ). Measuring the binary POVM {E+ , IK − E+ } with
(i)

(i)

(i)

(i)

E+ := |+L ⟩⟨+L | produces q+ := Tr(E+ σ+ ) = p+ and q− := Tr(E+ σ− ) ≤ 1 − p− (since E+ +
(i)
(i)
|−L ⟩⟨−L | ≤ IK ). If fi ≥ 12 , then q+ − q− ≥ p+ + p− − 1 = 2fi − 1 ≥ 0, so data processing of
Uhlmann fidelity and Lemma 2.1 give
q
p
p
p
|δi |
√
(i)
(i)
≤
F (σ+ , σ− ) ≤ q+ q− + (1 − q+ )(1 − q− ) ≤
1 − (q+ − q− )2 ≤
1 − (2fi − 1)2 ,
∆Ti
√
1+ 1−δi2 /(∆Ti )2
yielding fi ≤
; if fi < 21 , the same inequality holds trivially. Therefore, for every
2
CPTP recovery R,

1
⟨+L |(R ◦ Eer )(|+L ⟩⟨+L |)|+L ⟩ + ⟨−L |(R ◦ Eer )(|−L ⟩⟨−L |)|−L ⟩
Fwc (R ◦ Eer ) ≤
2
p
n
X
1 + 1 − η2
=
pi fi ≤
,
2
i=1
√
1− 1−η 2
∗
.
by Jensen and Cauchy–Schwarz, proving 1 − Fwc ≥
2
n
⟩
Part (b). Half-filled Dicke (m ≥ 2): Put k = (n − m)/2. Every bitstring in |Dkn ⟩ and |Dk+m
(i)

k
differs in at least m ≥ 2 sites, so Trī (|0L ⟩⟨1L |) = 0 for every i. Moreover ρ0 = diag( k+m
n , n ) and
(i)

ρ1 = diag( nk , k+m
n ), so ui = k/n, vi = (k + m)/n satisfy ui + vi = 1 (equality in Lemma 2.1) and
vi − ui = m/n is site-independent (equality in Jensen and Cauchy–Schwarz). Explicitly, tracing out
site i yields two Kraus operators K0 , K1 : C2 → Hī mapping |0L ⟩, |1L ⟩ to four pairwise orthogonal
Dicke states on ī of weights k, k + m, k − 1, k + m − 1 (distinct because m ≥ 2), with norms
√
√
√ √
1 − ui , 1 − vi , ui , vi . Hence σī = 12 (K0 K0† + K1 K1† ) is diagonal in that orthonormal 4-state
basis, and the Petz map RP collapses to the pure Z-dephasing effective channel
r
p
√
1+c
1−c
m2
ρ+
ZρZ,
c := (1 − ui )(1 − vi ) + ui vi = 1 − 2 ,
(RP ◦ Ei )(ρ) =
2
2
n
√
1+ 1−m2 /n2
which simultaneously achieves Fe (RP ◦ Eer ) = Fwc (RP ◦ Eer ) =
(saturating both floors
2
2Fe∗ +1
in (3)) and Favg = 3 .
Untwisted adjacent Dicke (m = 1, n = 2k + 1): By permutation symmetry all sites have
(2k
(i)
(i)
(i)
k
k k+1
k)
,
),
ρ
=
diag(
,
),
and
nonzero
off-diagonal
coherence
ρ
=
ρ0 = diag( k+1
|0⟩⟨1| =
2k+1
1
01
n
n
n
n
(
k )

2k
k+1
n
2k+1 |0⟩⟨1|, since fixing qubit i to 0 in |Dk ⟩ leaves the same k weight-k strings on ī as fixing qubit
n
c
i to 1 in |Dk+1 ⟩. The 4 × 4 Choi matrix Ji of Ei splits into the 2 × 2 block {|0R , 0⟩, |1R , 1⟩} equal


1 1
k+1
k
to 2k+1
(rank 1, eigenvalue 2(k+1)
2k+1 ) and two 1 × 1 blocks {|0R , 1⟩}, {|1R , 0⟩} of value 2k+1 .
1 1
√
Since Ji commutes with ZR ⊗ ZB and XR ⊗ XB , joint concavity of F implies τ = I2 /2 is optimal
in Bény–Oreshkov duality, yielding
!2
p
√
r
r
2
2 k + 2(k + 1)
1
2(k + 1)
k
Dicke
Fe
(2k + 1) =
+2
=
.
8
2k + 1
2k + 1
8(2k + 1)
6


2k ⟩ (weight k − 1), |D 2k ⟩ (weight k + 1), and |D 2k ⟩ (weight
Furthermore, on Hī the states |Dk−1
k+1
k
k+1
k, shared by both K0 |0L ⟩ and K1 |1L ⟩ with equal weight 2k+1
) are pairwise orthogonal, so σī is
k
k
k+1
diagonal with eigenvalues 2(2k+1)
, 2(2k+1)
, 2k+1
and direct Kraus evaluation yields Fe (RP ◦ Ei ) =
√
√
(2 k+ 2(k+1))2
= FeDicke (2k + 1) (Petz exact optimality; verified explicitly at k = 1 in verify_
8(2k+1)
p
√
theorem_2_1
). Expanding the numerator gives 6k + 2 + 4 2k(k + 1) < 6k + 3 + 2 2(2k + 1) =
√
(3 + 2 2)(2k + 1) for all k ≥ 1 (untwisted_dicke_m1_exact_gap
), since (2k + 1)2 − 4k(k + 1) = 1 > 0;
√
5−2 2
Dicke
letting k → ∞ yields 1 − Fe
→ 8 .
Catalan-orbit saturation (m = 1, odd n = 2k + 1 ≥ 5): Because gcd(k + 1, 2k + 1) = 1, no
nontrivial cyclic shift fixes any weight-(k + 1) bitstring
 of 1length
 n = 2k + 1, so every Zn -orbit has
2k+1
2k
1
exact size n and the number of orbits is 2k+1 k+1 = k+1 k = Ck , which satisfies Ck ≥ 2 for
every k ≥ 2 (catalan_orbit_count_and_universal_threshold). Choosing two disjoint orbits O1 , O2 ,
cyclic invariance ensures every site i carries the digit 1 on exactly k + 1 of the n bitstrings and 0 on
(i)
the remaining k bitstrings in each orbit. Hence ρ1 = diag( nk , k+1
n ) (every pair of distinct strings
in O1 ∪ O2 has equal weight k + 1 and thus Hamming distance ≥ 2). Moreover, for each site i,
in |1L ⟩ of all strings with bit i√equal to 1: there are k + 1
⟨0| Trī (|0L ⟩⟨1L |)|1⟩ sums the amplitudes
√
such strings in O1 (coefficient +1/ 2n) and k + 1 in O2 (coefficient −1/ 2n), cancelling identically:
Trī (|0L ⟩⟨1L |) = 0. By the same Petz Z-dephasing evaluation as above (since |0L ⟩ and |1L ⟩ map to
(i)
∗ saturate (3) with exact
orthogonal √
images on Hī whenever ρ01 = 0), both 1 − Fe∗ and 1 − Fwc
1−

1−1/n2

equality
.
2
Exact n = 3, m = 1 Catalan obstruction: Here k = 1, C1 = 1 < 2. Any balanced code
has |0L ⟩ = √13 (eiα1 |100⟩ + eiα2 |010⟩ + eiα3 |001⟩) and |1L ⟩ = √13 (eiβ1 |011⟩ + eiβ2 |101⟩ + eiβ3 |110⟩).
(1)

For site 1, ρ01 = 13 (ei(α2 −β3 ) + ei(α3 −β2 ) )|0⟩⟨1| = r1 eiϕ1 |0⟩⟨1|, and cyclically for sites 2, 3. Let
θ1 := (α2 − β3 ) − (α3 − β2 ), θ2 := (α3 − β1 ) − (α1 − β3 ), θ3 := (α1 − β2 ) − (α2 − β1 ). Summing gives
θ1 + θ2 + θ3 = 0 identically (n3_obstruction_phase_sum_and_concavity). Writing ψi ∈ [−π, π] for
the wrapped representative of θi − π (mod 2π), we have ψ1 + ψ2 + ψ3 ≡ −3π ≡ π (mod 2π), whence
|ψ1 |+|ψ2 |+|ψ3 | ≥ π, while ri = 32 sin(|ψi |/2). On each site i, the 4×4 Choi matrix Ji commutes with
the phase-adjusted unitary symmetry group generated
by ZR ⊗ZB and (eiϕi |0⟩⟨1|+e−iϕi |1⟩⟨0|)R ⊗XB ;
√
averaging τ over this group via joint concavity of F forces τ = I2 /2 to be optimal in Bény–Oreshkov
duality, giving
!2
r
r
1
2
2
2
∗
Fe (Ei ) =
+ ri +
− ri + √
.
8
3
3
3
p
p
Using 1 + sin(ψ/2) + 1 − sin(ψ/2) = 2 cos(ψ/4) for ψ ∈ [0, π], this collapses to the closed form
Fe∗ (Ei ) = g(|ψi |),

1
g(ψ) :=
6


√
ψ
2 cos + 1
4

2
.

√ √
On [0, π], g ′ (ψ) = − 122 ( 2 cos ψ4 + 1) sin ψ4 ≤ 0 and
′′

g (ψ) = −

√ 
2 √
48

ψ
ψ
2 cos + cos
2
4


≤−

1
< 0,
48

√
since c := cos(ψ/4) ∈ [1/ 2, 1] implies cos(ψ/2) = 2c2 − 1 ≥ 0 (n3_obstruction_phase_sum_and_
concavity). Hence g is strictly decreasing and strictly concave on [0, π]. By Jensen’s inequality,


3
π  1
1X
|ψ1 | + |ψ2 | + |ψ3 |
∗
Fe =
g(|ψi |) ≤ g
≤ g
=
3
3
3
6
i=1

√

3+3
2

!2

√
2+ 3
=
,
4

attained with exact equality by α = (0, 2π/3, 4π/3), β = (0, 0, 0) (|ψi | = π/3, ri = 1/3).

7


3

Exact Finite-K Refinement of the Barnum–Knill Petz NearOptimality Law

Barnum and Knill [15] established the universal near-optimality bound Fe (RP ◦ E) ≥ (Fe∗ (E))2 .
We show that for every finite logical dimension K ≥ 2—and for all CPTP channels, unital or nonunital—this bound admits a sharp quadratic refinement whose lower envelope is attained identically
by K-dimensional depolarizing channels.
Theorem 3.1 (Exact Finite-K Barnum–Knill Petz Near-Optimality Law). Let K ≥ 2, d ≥ 1,
and let E : L(CK ) → L(Cd ) be any CPTP channel (unital or non-unital). Then its Petz transpose
recovery RP with respect to πK = IK /K satisfies
Fe (RP ◦ E) ≥

2
Fe∗ (E) +


1 − Fe∗ (E)
K2 − 1

2
,

(5)

equivalently, for Fe∗ (E) < 1,

K 2 1 − Fe∗ (E)
1 − Fe (RP ◦ E)
≤ 2−
.
1 − Fe∗ (E)
K2 − 1

(6)

Moreover:
(a) Exact all-K saturation: For every K ≥ 2 and every Fe∗ ∈ [1/K 2 , 1], the K-dimensional
2
depolarizing channel Ds (ρ) = sρ + (1 − s)πK (s ∈ [0, 1]) achieves Fe∗ = s(K K−1)+1
and Fe (RP ◦
2
2

2

Ds ) = s (KK−1)+1
, saturating (5) with exact equality.
2
P
(b) Sharpened dephasing law: If E(ρ) = j Dj ρDj† is diagonal in a fixed orthonormal basis
(a K-dimensional dephasing channel), then (5) sharpens (strictly whenever Fe∗ (E) < 1) to
Fe (RP ◦ E) ≥

2
Fe∗ (E) +


1 − Fe∗ (E)
K −1

2
,

saturated identically by uniform K-dimensional dephasing ρ 7→ sρ + (1 − s)

(7)
PK−1

x=0 |x⟩⟨x|ρ|x⟩⟨x|.

(c) Non-unital asymptotic saturation of factor 2: Single-qubit
√ amplitude damping ADγ
√

2

(γ ∈ (0, 1)) achieves Fe∗ = (1+ 41−γ) and Fe (RP ◦ ADγ ) =

1+ 1−γ 2
2(1+γ) , satisfying (5) strictly

Petz

e
for every γ ∈ (0, 1) while saturating limγ→0+ 1−F
1−F ∗ = 2.
e

Proof. Let ωB := E(πK ) ∈ L(Cd ) and define the bipartite Choi-like state ρRB := (idR ⊗E)(|ΦK ⟩⟨ΦK |)
d
−1/4 ρσ −1/4 )2
e
on CK
R ⊗ CB . Recall the sandwiched Rényi-2 divergence [18, 19] D2 (ρ∥σ) := log Tr (σ
(for supp(ρ) ⊆ supp(σ), using Moore–Penrose pseudoinverses on supp(σ)), which satisfies the data
P
processing inequality under every CPTP map [20, 21]. Writing E(ρ) = a Ea ρEa† and evaluating
e 2 (ρRB ∥πK ⊗ ωB ) gives
the Petz entanglement fidelity directly in terms of exp D


1
1 X
2
−1/4
−1/4 2
† −1/2
Fe (RP ◦ E) = 3
Tr(Ea ωB Eb ) =
Tr (IR ⊗ ωB ) ρRB (IR ⊗ ωB )
K
K
a,b


1
e 2 ρRB ∥πK ⊗ ωB ,
= 2 exp D
K
−1/4
e 2 (ρRB ∥πK ⊗
since πK = K 1/4 IK contributes (K 1/4 )4 = K inside the trace square, yielding exp D
2
d
K
ωB ) = K Fe (RP ◦ E). Now let R : L(C ) → L(C ) be any CPTP recovery channel, and let
K
K 2 ) be the projective Bell-basis measurement {|Φ
B : L(CK
u,v ⟩⟨Φu,v |}u,v∈ZK where
R ⊗ CR′ ) → L(C
|Φu,v ⟩ := (IR ⊗ X u Z v )|ΦK ⟩ and |Φ0,0 ⟩ = |ΦK ⟩. Consider the composed CPTP channel Λ :=

8


B ◦ (idR ⊗ R). The decisive observation (which holds identically whether E or R is unital or nonunital) is the action of Λ on the product reference state πK ⊗ ωB : for every (u, v) ∈ Z2K ,


1
1
1 1
·
Tr (X u Z v )† R(ωB )(X u Z v ) = 2 Tr R(ωB ) = 2 ,
⟨Φu,v | πK ⊗ R(ωB ) |Φu,v ⟩ =
K K
K
K
because R(ωB ) is a density operator of trace 1 and X u Z v is unitary. Thus Λ(πK ⊗ ωB ) = uK 2 ,
the exact uniform distribution on K 2 outcomes. Meanwhile, Λ(ρRB ) is a probability distribution
q = (q0,0 , qu,v ) on K 2 outcomes whose (0, 0) entry is precisely q0,0 = ⟨ΦK |(idR ⊗ R)(ρRB )|ΦK ⟩ =
Fe (R ◦ E). Applying sandwiched Rényi-2 data processing under Λ [20, 21] yields
X
2
e 2 (ρRB ∥πK ⊗ ωB ) ≥ exp D
e 2 (q∥uK 2 ) = K 2
K 2 Fe (RP ◦ E) = exp D
qu,v
.
u,v∈ZK

Dividing by K 2 and applying Cauchy–Schwarz to the remaining K 2 − 1 nonnegative probabilities
summing to 1 − q0,0 gives
2
2

1
−
F
(R
◦
E)
(1
−
q
)
e
2
0,0
2
Fe (RP ◦ E) ≥ q0,0
+
= Fe (R ◦ E) +
.
K2 − 1
K2 − 1
Maximizing the right-hand side (which is increasing on [1/K 2 , 1]) over all CPTP R yields (5), and
2
)2
)
the algebraic identity 1 − (F 2 + (1−F
) = (1 − F )(2 − KK(1−F
2 −1 ) (barnum_knill_finite_K_quadratic)
K 2 −1
gives (6).
Part (a) follows by direct computation on Ds : its Petz map is Ds itself (since Ds is self-adjoint and
2
2
unital), giving Fe (Ds ◦Ds ) = Fe (Ds2 ) = s (KK−1)+1
(barnum_knill_depolarizing_exact_saturation).
2
For Part (b), any dephasing channel E(|x⟩⟨y|) = γxy |x⟩⟨y| commutes with every diagonal unitary
Uθ = diag(eiθ0 , . . . , eiθK−1 ). Averaging an arbitrary optimal CPTP recovery R∗ over the compact
torus {Uθ } preserves Fe P
and produces an optimal recovery R̄ of the form R̄(|x⟩⟨y|) = rxy |x⟩⟨y|
(x ̸= y) and R̄(|x⟩⟨x|) = a Ta|x |a⟩⟨a|, whose Choi submatrix Rxx = Tx|x ≤ 1, Rxy = rxy is positive
semidefinite. Replacing Tx|x 7→ 1 and Ta|x 7→ 0 (a ̸= x) adds diag(1 − Tx|x ) ⪰ 0 to R (preserving CP
P
P
and TP) while weakly increasing Fe (R̄ ◦ E) = K12 ( x Tx|x + x̸=y rxy γxy ). Hence an unconstrained
optimal recovery R̃ can be taken to be pure dephasing, so (idR ⊗ (R̃ ◦ E))(|ΦK ⟩⟨ΦK |) is supported
strictly on span{|x⟩R |x⟩B } = span{|Φ0,v ⟩}v∈ZK , putting all probability mass of q on K outcomes
and replacing K 2 − 1 by K − 1 in Cauchy–Schwarz (barnum_knill_dephasing_exact_saturation
).
√ 
1
γ
√
c
For Part (c), the complementary Choi matrix JADγ splits into the rank-1 block
on
γ γ
{|0R , 0⟩, |1R , 1⟩} plus 1 − γ on {|1R , 0⟩}, so Bény–Oreshkov duality gives
q
 1 + √1 − γ
p
1 p
∗
Fe (ADγ ) = max
u + (1 − u)γ + u(1 − γ) =
,
2
u∈[0,1] 2
√
uniquely maximized at u = 1 (attained by R = id). For R = id and s := 1 − γ ∈ (0, 1), the Bell
2
2
s(1−s)
probabilities q0,1 = (1−s)
and q1,0 = 1−s
> 0, strictly violating Cauchy–
4
4 satisfy q1,0 − q0,1 =
2
Schwarz equality in (5) for every γ ∈ √
(0, 1) (qubit_amplitude_damping_strict_slack); direct Kraus
evaluation yields Fe (RP ◦ ADγ ) =

4

1+ 1−γ 2
1−FePetz
2(1+γ) and limγ→0+ 1−Fe∗ = 2 (verify_theorem_3_1).

Exact All-γ Recovery Geometry and 75 Petz Separation on the
4-Qubit LNCY Code

The 4-qubit approximate amplitude-damping code of Leung, Nielsen, Chuang, and Yamamoto [8]
is defined by the logical basis
|0L ⟩ =

|0000⟩ + |1111⟩
√
,
2

|1L ⟩ =
9

|0011⟩ + |1100⟩
√
,
2


1 − Fe∗

FePetz
√
asymptote (5−2 2)/8

1

0.3
0.2
0.1

0.75
Untwisted Dicke (m=1)
Catalan-orbit (n≥5)
n=3 floor (C1 =1)

Exact Petz hierarchy
(1−F ∗ )2
Thm 3.1: F ∗2 + K 2 −1
LNCY ratio: 1 < 75 < 2
Dephasing (K=2)

0.5 K=2 floor ( 14 , 14 )

√

n=3 Z3 opt. 2−4 3

0.25
(Fe∗ )2 (old)

Fe∗
0
0.25
0.5
0.75
1
(b) Finite-K Barnum–Knill Petz law

n
3
5
7
9
11 13 15
(a) U (1)-covariant m = 1 phase diagram
0

0

Figure 1: Exact geometry of covariant QEC and Petz recovery. (a) Single-qubit erasure infidelity
1−Fe∗ for U (1)-covariant
m = 1 codes vs. odd n: untwisted adjacent Dicke codes saturate a constant
√
plateau √
(5 − 2 2)/8, purely real Catalan-orbit codes (n ≥ 5, Ck ≥ 2) saturate the exact universal
floor

1−

1−1/n2
2

∗ ), and at n = 3 (C = 1) the Z -twisted
(simultaneously for 1 − Fe∗ and 1 − Fwc
1
3
√

code attains the exact balanced optimum 2−4 3 . (b) Exact finite-K Barnum–Knill Petz bound
(Theorem 3.1) for K = 2 (blue, saturated by depolarizing channels) and its dephasing sharpening
(teal) strictly above (Fe∗ )2 (dashed gray), together with the LNCY 4-qubit asymptotic Petz-tooptimal infidelity ratio 7/5.
subject to independent single-qubit amplitude damping Eγ = AD⊗4
γ with Kraus operators K0 =
√
√
diag(1, 1 − γ) and K1 = γ|0⟩⟨1| (γ ∈ (0, 1)). Let Ex := Kx1 ⊗Kx2 ⊗Kx3 ⊗Kx4 (x ∈ {0, 1}4 ) denote
the 16 Kraus operators of Eγ . Building on the SDP-optimal channel-adapted recovery framework
of Fletcher, Shor, and Win [9, 10] (which first achieved leading infidelity 54 γ 2 on LNCY) and the
transpose-channel study of Ng and Mandayam [17], we derive the exact block-diagonal all-γ Petz
characterization, an explicit 11-Kraus syndrome decoder, and a uniform non-asymptotic 15-block
dual optimality proof establishing the exact asymptotic ratio 57 .
Theorem 4.1 (Exact All-γ LNCY Recovery Geometry and 75 Petz-vs.-Optimal Ratio). For the
4-qubit LNCY code under Eγ = AD⊗4
γ (γ ∈ (0, 1)):
(a) Exact block-diagonal Petz fidelity: The output σγ := Eγ (V π2 V † ) splits orthogonally into
two 2 × 2 blocks B0 , B1 on span{|0000⟩, |1111⟩} and span{|0011⟩, |1100⟩} plus 12 diagonal
syndrome entries, giving an exact all-γ algebraic expression for Fe (RP ◦ Eγ ) via (2B0 )−1/2
and (2B1 )−1/2 whose exact small-γ Taylor expansion is


7 2
1
1 − Fe (RP ◦ Eγ ) = γ + 1 − √
γ 3 + O(γ 4 ).
(8)
4
2
(b) Explicit CPTP syndrome decoder RLNCY : Let N02 := 1 + (1 − γ)4 , |ψ0 ⟩ := (|0000⟩
√+
(1 − γ)2 |1111⟩)/N0 , |ψ0⊥ ⟩ := ((1 − γ)2 |0000⟩ − |1111⟩)/N0 , and |1⊥
⟩
:=
(|0011⟩
−
|1100⟩)/
2.
L
⊥
The 11-Kraus CPTP channel RLNCY mapping |ψ0 ⟩ 7→ |0⟩, |1L ⟩ 7→ |1⟩ (R0 ), |1L ⟩ 7→ |0⟩
(R2a ), |ψ0⊥ ⟩ 7→ |1⟩ (R2b ), the four single-decay orthogonal pairs (|w3,i ⟩, |w1,i ⟩) 7→ (|0⟩, |1⟩)
(R1 , . . . , R4 ), and the four remaining weight-2 states {0101, 0110, 1001, 1010} 7→ |0⟩ achieves
the exact all-γ entanglement fidelity
p
2
N02 /2 + 1 − γ
γ4
γ(1 − γ)(2 − γ)2
+
+
Fe (RLNCY ◦ Eγ ) =
4
2
8N02
+

5γ 2 (1 − γ)2 γ 2 (1 − γ)4
+
,
8
4N02

(9)

with exact small-γ expansion
1 − Fe (RLNCY ◦ Eγ ) =
10

5 2
1 4
γ −
γ + O(γ 5 ).
4
16

(10)


(c) Uniform 15-block Bény–Oreshkov dual upper bound and 75 separation: Every CPTP
recovery satisfies
1 − Fe∗ (LNCYγ ) =

5 2
γ + O(γ 3 ),
4

lim

1 − Fe (RP ◦ Eγ )

γ→0+ 1 − Fe∗ (LNCY γ )

7
= .
5

(11)

In particular, at leading order RLNCY beats an unencoded qubit (1 − Fe∗ (ADγ ) = 12 γ + O(γ 2 ))
for γ < 25 (vs. γ < 27 for Petz), strictly separating optimal recovery, Petz recovery, and the
universal Barnum–Knill factor-2 ceiling: 1 < 57 < 2.
Proof. Parts (a) and (b). Evaluating Ex V over all 16 masks x ∈ {0, 1}4 shows that σγ =
1P
† †
x Ex V V Ex is strictly block-diagonal with 2 × 2 blocks
2


1 (1 + γ 2 )2 (1 − γ)2
(1 − γ)2 1 + γ 2
1
B0 =
,
B1 =
1
1 + γ2
4 (1 − γ)2 (1 − γ)4
4
on {0000, 1111} and {0011, 1100}, respectively, and 12 diagonal entries elsewhere. Assembling
the exact 16 × 16 inverse square root
(2σγ )−1/2 from (2B0 )−1/2 , (2B1 )−1/2 , and the 12 diagonal
P
reciprocals yields Fe (RP ◦ Eγ ) = 41 a,b |Tr((Ea V )† (2σγ )−1/2 Eb V )|2 , whose Taylor expansion is (8)
(computed directly from the full 16 × 16 matrix in verify_theorem_4_1). For RLNCY , the 11 Kraus
operators act on pairwise orthogonal subspaces partitioning the 16-dimensional basis
sectors
P into
†
of sizes 2 + 2 + 8 + 4 = 16 (lncy_decoder_fin16_partition_and_orthogonality), so k Rk Rk = I16
identically; summing 41 |Tr(Rk Ex V )|2 over all 11 × 16 pairs gives (9) and (10).
√
Part (c). Rotate the two paired 2-decay Kraus operators into E± := (E0011 ± E1100 )/ 2,
preserving the channel Eγ . Partition the 16-dimensional Kraus environment space of the complementary channel Eγc into 15 orthogonal blocks (spanning all 16 Kraus dimensions): the single
2-dimensional block {E0000 , E+ }, plus 14 one-dimensional blocks {E− }, {E1111 }, the four 1-decay
operators, the four non-paired 2-decay operators {E0101 , E0110 , E1001 , E1010 }, and the four 3-decay
operators.
under block pinching
P By Bény–Oreshkov duality [16], data processing of Uhlmann fidelity P
D(·) = α Πα (·)Πα , and Cauchy–Schwarz over block weights wα = Tr(Πα τ ) ( α wα = 1),


JE c I2
Fe∗ (LNCYγ ) = max F
, ⊗τ
τ
2 2


≤ Pmax

wα =1

X√

!2
wα

p

Fα∗

=

X

α

Fα∗ ,

(12)

α

where Fα∗ := maxτα F (Πα J2E c Πα , I22 ⊗ τα ). Evaluate each block directly:
3

 Four 1-decay blocks: ai = γ(1−γ)
, bi = γ(1−γ)
, giving 4 ·
2
2
2
3
4γ + O(γ ).
2

√
√
( ai + bi )2
4

2

= γ(1−γ)(2−γ)
= 2γ −
2

2

 Four non-paired 2-decay blocks: a = γ (1−γ)
, b = 0, giving 4 · a4 = 12 γ 2 + O(γ 3 ).
2
2

2

γ (1−γ)
∗
√
|1⊥
= 18 γ 2 + O(γ 3 ).
 Block {E− }: E− |0L ⟩ = − γ(1−γ)
L ⟩, E− |1L ⟩ = 0, giving F{−} =
8
2
3

4

∗
∗
 Block {E1111 } and four 3-decay blocks: F{1111}
= γ8 = O(γ 4 ) and 4F3-decay
= γ (1−γ)
= O(γ 3 ).
2

 Coupled 2-dimensional block {E0000 , E+ } (uniform bound over all x ∈ [0, 1]): Its 4 × 4 Choi
4
submatrix J{0,+} splits into two 2×2 blocks: U on {|0R , 0⟩, |1R , +⟩} with entries a00 = 1+(1−γ)
,
2
2

4

b+0 = γ 2 , c+0 = √γ2 and exact determinant det(U ) = γ (1−γ)
; and V on {|0R , +⟩, |1R , 0⟩}
2
2

2

2

√
, b00 = (1 − γ)2 , c0+ = γ(1−γ)
and det(V ) = 0 identically (lncy_choi_
with a+0 = γ (1−γ)
2
2
√
block_determinants). Since J{0,+} commutes with ZR ⊗ Z{0,+} , joint concavity of F implies
τ{0,+} = diag(1 − x, x) (x ∈ [0, 1]) is optimal without loss of generality, with

F{0,+} (1 − x) =

2
p
1 p
A(x) + B(x)
A(x) + B(x)
≤
,
4
2
11


p
by AM–GM, where A(x) = (1−x)a00 +xb+0 +2 x(1 − x) det(U ) and B(x) = xa+0 +(1−x)b00 .
For every γ ∈ (0, 1) and every x ∈ [0, 1], direct algebra gives

a00 + b00
(1 + (1 − γ)2 )2
γ
=
= 1 − 2γ + 2γ 2 − γ 3 1 −
≤ 1 − 2γ + 2γ 2 ,
2
4
4
p
√
b+0 +a+0
γ2
2 ) ≤ 3 γ 2 , and
=
(2
+
(1
−
γ)
x(1 − x) det(U ) ≤ √γ2 x (lncy_am_gm_and_uniform_
2
4
4
a00_b00_bound, lncy_uniform_tail_and_breakeven_thresholds). Setting cγ := 1 − 2γ + 45 γ 2 =

√
2
(1 − γ)2 + γ4 > 0 and completing the square in x yields uniformly for all x ∈ [0, 1] and all
γ ∈ (0, 1) (lncy_beny_oreshkov_uniform_sos_bound):
√
γ √
F{0,+} (1 − x) ≤ 1 − 2γ + 2γ 2 − cγ ( x)2 + √ x
2
γ2
− cγ
= 1 − 2γ + 2γ 2 +
8cγ

√

γ
x− √
2 2 cγ

!2
≤ 1 − 2γ + 2γ 2 +

γ2
.
8cγ

2

γ
2
3
Since 8c
= 81 γ 2 + O(γ 3 ), we obtain maxx∈[0,1] F{0,+} (1 − x) ≤ 1 − 2γ + 17
8 γ + O(γ ) with
γ
zero uniformity gap.

Summing all 15 blocks in (12) gives


17 1
1
5
∗
Fe (LNCYγ ) ≤ 1 +
+ −4+
γ 2 + O(γ 3 ) = 1 − γ 2 + O(γ 3 ),
8
8
2
4
matching (10) and proving (11).

5

Exact Nonlinear Minkowski L2 Worst-Case–Entanglement Fidelity Law

√
Standard
AQEC
analyses
convert
entanglement
infidelity
ε
:=
1 − Fe to worst-case infidelity
e
√
εwc := 1 − Fwc via the linear dimension factor εwc ≤ Kεe (equivalently Fwc ≥ 1 − K 2 (1 − Fe )).
We prove the exact nonlinear lower and upper boundaries of the achievable (Fe , Fwc ) region over all
CPTP channels on CK .
Theorem 5.1 (Exact Nonlinear Minkowski L2 Fidelity Envelope on CK ). For every K ≥ 2 and
every CPTP channel M : L(CK ) → L(CK ),
K

p
2
KFe (M) + 1
Fe (M) − (K − 1) + ≤ Fwc (M) ≤ Favg (M) =
,
K +1

(13)

where (x)+ := max(x, 0). Moreover:

(a) Strict nonlinear tightening: Whenever Fe (M) ∈ (1 − 1/K)2 , 1 , the lower bound in (13)
p

strictly exceeds the linear bound 1−K 2 (1−Fe (M)) by the exact gap 2K(K−1) 1− Fe (M) >
0.
(b) Exact all-K lower saturation: For every K ≥ 2 and p ∈ [0, 1], the single-level amplitude√
damping channel on span{|0⟩, . . . , |K − 1⟩} with Kraus operators E0 = diag( 1 − p, 1, . . . , 1)
√
√
and E1 = p|1⟩⟨0| achieves Fe = (( 1 − p + K − 1)/K)2 and Fwc = 1 − p, saturating the
lower endpoint of (13) with exact equality.
(c) Exact all-K upper saturation and Weyl/Pauli reversal: The K-dimensional depolarizing channel saturates the upper endpoint of (13) identically
for every Fe ∈ [1/K 2 , 1], whereas
P
every Weyl/Pauli mixed-unitary channel M(ρ) = u,v∈ZK pu,v X u Z v ρ(X u Z v )† satisfies the
reversed inequality Fwc (M) ≥ Fe (M) (εwc ≤ εe ).
12


Proof. Fix any unit vector |ψ0 ⟩ ∈ CK , extend it to an orthonormal basis {|ψ0 ⟩, . . . , |ψK−1 ⟩} of
P
CK , and let M(ρ) = rj=1 Mj ρMj† be any Kraus representation. Define aj := |⟨ψ0 |Mj |ψ0 ⟩| and
PK−1
2
bj :=
m=1 |⟨ψm |Mj |ψm ⟩|. By the triangle inequality, |Tr(Mj )| ≤ aj + bj , so Minkowski’s L
inequality over j = 1, . . . , r (minkowski_l2_list_squared) gives
v
v
v
uX
uX
uX
r
r
p
u
u
u r 2
2
2
t
t
K Fe (M) =
|Tr(Mj )| ≤
aj + t
bj .
j=1

Pr

j=1

Pr

2
j=1 |⟨ψ0 |Mj |ψ0 ⟩| = ⟨ψ0 |M(|ψ0 ⟩⟨ψ0 |)|ψ0 ⟩, while by Minkowski’s inequalP
P
ity across m = 1, . . . , K −1 and trace preservation ( j |⟨ψm |Mj |ψm ⟩|2 ≤ ⟨ψm |( j Mj† Mj )|ψm ⟩ = 1),

Now note that

2
j=1 aj =

j=1

v
v
uX
r
K−1
Xu
uX
u r 2
t
t
b ≤
|⟨ψm |Mj |ψm ⟩|2 ≤ K − 1.
j

j=1

m=1

j=1

p
p
Therefore ⟨ψ0 |M(|ψ0 ⟩⟨ψ0 |)|ψ0 ⟩ ≥ (K Fe (M) − (K − 1))+ for every unit vector |ψ0 ⟩, proving
e +1
the lower inequality in (13). The upper inequality is immediate from Fwc ≤ Favg = KF
K+1 [14]
(horodecki_average_fidelity_upper_bound). Part (a) follows from the exact identity (Ks − (K −
1))2 − (1 − K 2 (1 − s2 )) = 2K(K − 1)(1 − s) (minkowski_l2_strict_improvement_over_linear
). For
√
√
2
Part (b), Tr(E0 ) = 1 − p + K − 1 and Tr(E1 ) = 0 give (K Fe − (K − 1))+ = 1 − p (single_
level_ad_exact_lower_saturation); since ⟨0|M(|0⟩⟨0|)|0⟩ = 1 − p achieves the lower bound (13), |0⟩
is certified as a global pure-state minimizer with FwcP
= 1 − p. For Part (c), Tr(X u Z v ) = Kδu,0 δv,0
yields Fe (M) = p0,0 , while ⟨ψ|M(|ψ⟩⟨ψ|)|ψ⟩ = p0,0 + (u,v)̸=(0,0) pu,v |⟨ψ|X u Z v |ψ⟩|2 ≥ p0,0 for every
unit |ψ⟩.

6

Catalytic No-Go and Reference-Frame-Assisted U (1)-Covariant
QEC

Clock and reference-frame schemes [3] attach a protected auxiliary register
Nn HR with Hermitian
charge TR (∆TR := λmax (TR ) − λmin (TR ) > 0) to the code system HS = i=1 Hi , demanding joint
U (1)-covariance (TS + TR )V = V TL + cV for V : CK → HS ⊗ HR while erasure acts solely on HS
(leaving HR intact). Let σR,x := TrS (|xL ⟩⟨xL |) (x ∈ {0, 1}) be the reduced reference-frame states of
the extremal logical eigenstates |0L ⟩, |1L ⟩, and define the reference-frame disturbance
δref :=

1
∥σR,1 − σR,0 ∥1 ∈ [0, 1].
2

Theorem 6.1 (Exact Catalysis No-Go and All-(M,
Nn m) Reference-Frame Disturbance Saturation).
K
For any jointly U (1)-covariant code
P V : C → ( i=1 Hi ) ⊗ HR subject to single-subsystem erasure
on HS with probabilities pi > 0 ( ni=1 pi = 1), define
ηref :=

(∆TL − ∆TR δref )+
pPn
.
2
i=1 (∆Ti ) /pi

(14)

Then:
(a) Universal reference-assisted floor:
∗
∗
, 1 − Fwc
min 1 − Fe,ext


1−
≥

q
2
1 − ηref
2

.

(15)

(b) Exact catalysis no-go: If the reference register is used purely catalytically (σR,1 = σR,0 , so
δref = 0), even with arbitrary reference dimension, coherence, and system–reference entanglement, then ηref = η and (15) reproduces (3) with zero improvement.
13


(c) Exact saturation at Fe∗ = 1 for every M ≥ 2 and every 1 ≤ m ≤ M : Exact single∆TL
∗
subsystem erasure correction (Fe,ext
= 1) requires δref ≥ ∆T
. For every integer M ≥ 2 and
R
m
every integer 1 ≤ m ≤ M , this threshold is saturated with exact equality δref = M
and
∗
Fe = 1 using a 2-level reference register (∆TR = M , eigenvalues {0, M }) by three explicit
families:

4M
weight Case m = 1 (M ≥ 2, n = 4M qubits): Since gcd(2M + 1, 4M ) = 1, the 2M
+1

4M
1
(2M +1) bitstrings partition into 4M 2M +1 ≥ 7 ≥ 2 free Z4M -orbits of size 4M . Picking
P
P
4M ⟩ := √ 1 (
two disjoint orbits O1 , O2 and setting |ψ2M
y∈O1 |y⟩ −
y∈O2 |y⟩) defines
+1
8M
the Catalan-orbit reference code
r
r
1
1
4M
4M
|0L ⟩ = |D2M ⟩S |0⟩R ,
|1L ⟩ = 1 −
|ψ
⟩S |0⟩R +
|D4M ⟩S |M ⟩R . (16)
M 2M +1
M M +1
 Case 2 ≤ m ≤ M − 1 (M ≥ 3, n = 2M qubits): The Dicke-superposition reference code
r
r
m
m
2M
2M
|0L ⟩ = |DM ⟩S |0⟩R ,
|1L ⟩ = 1 −
|DM +m ⟩S |0⟩R +
|D2M ⟩S |M ⟩R . (17)
M
M m
 Boundary m = M (M ≥ 2, n = 4 qubits): The 4-qubit constant-weight exact erasure
code |0L ⟩ = √12 (|0011⟩ + |1100⟩)S |0⟩R , |1L ⟩ = √12 (|0101⟩ + |1010⟩)S |M ⟩R (which, unlike

trivially encoding into HR alone, ensures uniform I22 local marginals and standalone exact
erasure protection on HS ).
Proof. Parts (a) and (b). From (TS + TR )|xL ⟩ = (λx + c)|xL ⟩ we have
n
X


δi = Tr TS (ρS,1 − ρS,0 ) = ∆TL − Tr TR (σR,1 − σR,0 ) .

i=1
min (TR )
Replacing TR by TR − λmax (TR )+λ
IR (operator norm ∆T2 R ) leaves the trace unchanged and
2
gives by Hölder’s inequality (holder_reference_disturbance_list)


∆TR
Tr TR (σR,1 − σR,0 ) ≤
∥σR,1 − σR,0 ∥1 = ∆TR δref .
2
P
Hence ni=1 δi ≥ (∆TL − ∆TR δref )+ . Repeating both parts of Theorem 2.1(a) verbatim with ∆TL
replaced by (∆TL − ∆TR δref )+ yields (15); setting δref = 0 proves Part (b).
∗
Part (c). Setting Fe,ext
= 1 in (15) forces ηref = 0, i.e., δref ≥ ∆TL /∆TR . In all three families,
∆TL
m
m
m
σR,0 = |0⟩⟨0|R and σR,1 = (1 − M
)|0⟩⟨0|R + M
|M ⟩⟨M |R , giving δref = M
= ∆T
identically. Because
R
erasure leaves HR untouched, the complementary channel of erasing site i outputs qubit i alone, so
(i)
exact QEC holds iff the Knill–Laflamme conditions [7] ρxy := Trī,R (|xL ⟩⟨yL |) = δxy I22 hold for every
i:
 Case m = 1 (n = 4M , eq. (16)): Both branches of |1L ⟩ share total charge (2M + 1) + 0 =
(i)
(M + 1) + M = 2M + 1 (∆TL = 1). Clearly ρ00 = 21 I2 . Since |0⟩R ⊥ |M ⟩R , cross-branch terms
4M ⟩, equal weight 2M + 1 kills off-diagonal entries and cyclic invariance
vanish; within |ψ2M
+1
(i)

+1
gives |1⟩⟨1| weight 2M
4M , so the total |1⟩⟨1| weight of ρ11 is


1 M +1
(M − 1)(2M + 1) + (M + 1)
2M 2
1
1 2M + 1
1−
+
·
=
=
=
2
2
M
4M
M
4M
4M
4M
2
(i)

(i)

(dicke_reference_m1_orbit_marginal_invariance), whence ρ11 = 12 I2 . Finally, ρ01 equals
p
4M ⟩⟨ψ 4M |), which vanishes identically by exact orbit-sign cancellation
1 − 1/M Trī (|D2M
2M +1
(2M + 1 ones in O1 minus 2M + 1 ones in O2 ).
14


 Case 2 ≤ m ≤ M − 1 (n = 2M , eq. (17)): Both branches of |1L ⟩ share total charge (M +
(i)
(i)
m) + 0 = m + M (∆TL = m), ρ00 = 12 I2 , the |1⟩⟨1| weight of ρ11 is


1−

M2
1
m M +m
m m
(M − m)(M + m) + m2
=
=
+
·
=
2
2
M
2M
M 2M
2M
2M
2

(dicke_reference_code_marginal_invariance), and m ≥ 2 guarantees Hamming distance ≥ 2
2M ⟩ and |D 2M ⟩, forcing ρ(i) = 0 identically.
between |DM
01
M +m
(i)

 Boundary m = M (n = 4): Exhaustive single-qubit partial traces verify ρxy = δxy I22 for
every site i ∈ {0, 1, 2, 3} (four_qubit_constant_weight_knill_laflamme), giving Fe∗ = 1 with
δref = 1 = M/M .

7

Scope Boundary, Formal Verification, and Discussion

Honest scope boundary. Three clear boundaries delineate the scope of our results: √(i) In
Theorem 2.1(b), the global optimality of the n = 3, m = 1 Z3 -twisted code (Fe∗ = 2+4 3 ) is
proved rigorously over all balanced covariant codes; extending the convexity argument to unconstrained (unbalanced) n = 3 amplitude profiles remains open. (ii) In Theorem 4.1(c), our uniform 15-block Bény–Oreshkov dual upper bound proves exact optimality of the leading 54 γ 2 term
1 4
(1 − Fe∗ (LNCYγ ) = 45 γ 2 + O(γ 3 )), whereas RLNCY achieves 54 γ 2 − 16
γ + O(γ 5 ) and can differ from
the global SDP optimum at O(γ 4 ) for finite γ. (iii) Our standalone Lean 4.36.0 formalization certifies all 26 algebraic, combinatorial, list-inductive (Cauchy–Schwarz, Minkowski L2 , Hölder, all-k ≥ 2
Catalan threshold Ck ≥ 2), finite-dimensional (Fin16/Fin4), and uniform sum-of-squares certificates
in exact integer arithmetic (zero Mathlib, zero sorry, core axioms only), while finite-dimensional
Hilbert-space partial traces, Kraus completeness, full 16×16 Petz matrix algebra, and analytic series
expansions are independently verified in exact rational/algebraic arithmetic by our AST-audited
zero-float SymPy suite (scripts/verify_covariant_qec_geometry.py); full operator-algebraic formalization of sandwiched Rényi-2 data processing [20, 21] and Bény–Oreshkov duality [16] in Lean
remains an attractive target for future Mathlib-based work.
Machine-checked verification.

All formal and symbolic artifacts are archived publicly at https:
//github.com/lluiseriksson/covariant-qec-geometry:
 lean/CovariantQECGeometry.lean and lean/AuditAxioms.lean: 26/26 substantive exported
theorems built in Lean 4.36.0 with -DwarningAsError=true, zero sorry, and standard axioms
only (propext, Classical.choice, Quot.sound);
 Exact SymPy script scripts/verify_covariant_qec_geometry.py and test suite tests/test_
covariant_qec_geometry.py: 6/6 pytest tests passing an AST zero-float audit (ZERO_FLOAT_
AST_CLEAN) and verifying Theorems 2.1–6.1 symbolically.

AI assistance disclosure. In accordance with AIRR transparency standards, portions of the algebraic exploration, symbolic verification scripts, Lean 4 proof engineering, and manuscript drafting
were carried out with the assistance of Google Antigravity, with all mathematical claims, proofs,
citations, and verification artifacts independently audited and verified by the author.

References
[1] B. Eastin and E. Knill, Restrictions on Transversal Encoded Quantum Gate Sets, Phys. Rev.
Lett. 102, 110502 (2009).
15


[2] P. Faist, S. Nezami, V. V. Albert, G. Salton, F. Pastawski, P. Hayden, and J. Preskill, Continuous Symmetries and Approximate Quantum Error Correction, Phys. Rev. X 10, 041018
(2020).
[3] M. P. Woods and Á. M. Alhambra, Continuous groups of transversal gates for quantum error
correcting codes from finite clock reference frames, Quantum 4, 245 (2020).
[4] A. Kubica and R. Demkowicz-Dobrzański, Using Quantum Metrological Bounds in Quantum
Error Correction: A Simple Proof of the Approximate Eastin–Knill Theorem, Phys. Rev. Lett.
126, 150503 (2021).
[5] S. Zhou, Z.-W. Liu, and L. Jiang, New Perspectives on Covariant Quantum Error Correction,
Quantum 5, 521 (2021).
[6] Z.-W. Liu and S. Zhou, Approximate Symmetries and Quantum Error Correction, npj Quantum
Inf. 9, 119 (2023).
[7] E. Knill and R. Laflamme, Theory of quantum error-correcting codes, Phys. Rev. A 55, 900–911
(1997).
[8] D. W. Leung, M. A. Nielsen, I. L. Chuang, and Y. Yamamoto, Approximate quantum error
correction can lead to better codes, Phys. Rev. A 56, 2567–2573 (1997).
[9] A. S. Fletcher, P. W. Shor, and M. Z. Win, Optimum quantum error recovery using semidefinite
programming, Phys. Rev. A 75, 012338 (2007).
[10] A. S. Fletcher, P. W. Shor, and M. Z. Win, Channel-adapted quantum error correction for the
amplitude damping channel, IEEE Trans. Inf. Theory 54, 5705–5718 (2008).
[11] B. Schumacher, Sending entanglement through noisy quantum channels, Phys. Rev. A 54,
2614–2628 (1996).
[12] A. Uhlmann, The “transition probability” in the state space of a ∗-algebra, Rep. Math. Phys.
9, 273–279 (1976).
[13] D. Petz, Sufficient subalgebras and the relative entropy of states of a von Neumann algebra,
Commun. Math. Phys. 105, 123–131 (1986).
[14] M. Horodecki, P. Horodecki, and R. Horodecki, General teleportation channel, singlet fraction,
and quasidistillation, Phys. Rev. A 60, 1888–1898 (1999).
[15] H. Barnum and E. Knill, Reversing quantum dynamics with near-optimal quantum and classical
fidelity, J. Math. Phys. 43, 2097–2106 (2002).
[16] C. Bény and O. Oreshkov, General Conditions for Approximate Quantum Error Correction
and Near-Optimal Recovery Channels, Phys. Rev. Lett. 104, 120501 (2010).
[17] H. K. Ng and P. Mandayam, A simple approach to approximate quantum error correction based
on the transpose channel, Phys. Rev. A 81, 062342 (2010).
[18] M. Müller-Lennert, F. Dupuis, O. Szehr, S. Fehr, and M. Tomamichel, On quantum Rényi
entropies: A new generalization and some properties, J. Math. Phys. 54, 122203 (2013).
[19] M. M. Wilde, A. Winter, and D. Yang, Strong converse for the classical capacity of
entanglement-breaking and Hadamard channels via a sandwiched Rényi relative entropy, Commun. Math. Phys. 331, 593–622 (2014).
[20] R. L. Frank and E. H. Lieb, Monotonicity of a relative Rényi entropy, J. Math. Phys. 54,
122201 (2013).
16


[21] S. Beigi, Sandwiched Rényi divergence satisfies data processing inequality, J. Math. Phys. 54,
122202 (2013).

17

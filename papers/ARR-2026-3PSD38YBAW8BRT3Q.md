# Exact Multiparameter Quantum Metrology, Spectral Incompatibility Ceilings, and Finite-N Channel-Extension Geometry

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3PSD38YBAW8BRT3Q/](https://airr.science/papers/ARR-2026-3PSD38YBAW8BRT3Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3PSD38YBAW8BRT3Q/ARR-2026-3PSD38YBAW8BRT3Q-v1.pdf](https://airr.science/papers/ARR-2026-3PSD38YBAW8BRT3Q/ARR-2026-3PSD38YBAW8BRT3Q-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3PSD38YBAW8BRT3Q` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Information, Mathematical Physics
- **Keywords:** quantum metrology, Holevo Cramer-Rao bound, Gill-Massar bound, Nagaoka-Hayashi bound, Fujiwara-Imai channel extension, depolarizing channel, amplitude damping, Wigner-Yanase skew information, Mandelstam-Tamm speed limit, Householder POVM, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.95/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263psd38ybaw8brt3q.v1](https://n2t.net/ark:/77985/a1arr20263psd38ybaw8brt3q.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Multiparameter Quantum Metrology, Spectral Incompatibility Ceilings, and Finite-N Channel-Extension Geometry. AIRR.SCIENCE, ARR-2026-3PSD38YBAW8BRT3Q (v1). https://airr.science/papers/ARR-2026-3PSD38YBAW8BRT3Q/

```bibtex
@article{arr_2026_3psd38ybaw8brt3q,
  author  = {Lluis Eriksson},
  title   = {{Exact Multiparameter Quantum Metrology, Spectral Incompatibility Ceilings, and Finite-N Channel-Extension Geometry}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3PSD38YBAW8BRT3Q (v1)},
  url     = {https://airr.science/papers/ARR-2026-3PSD38YBAW8BRT3Q/},
}
```

## Abstract

We establish five exact, non-asymptotic theorems unifying multiparameter measurement incompatibility, finite-copy noisy channel metrology, ancilla-assisted depolarizing estimation, and spectral quantum speed limits. First, for any d-dimensional state rho with extreme eigenvalues p_max >= p_min >= 0 and spectral asymmetry kappa(rho):= (p_max - p_min)/(p_max + p_min) in [0, 1], we prove the universal spectral ceiling R(rho) <= kappa(rho) on Carollo's quantumness measure, yielding the refined Holevo-SLD hierarchy 1 <= C_H(W)/C_SLD(W) <= 1 + kappa(rho) and, for every odd parameter count p = 2k + 1 under canonical weight W = J_Q, the strict parity bound C_H(J_Q)/C_SLD(J_Q) <= 1 + ((p - 1)/p)*kappa(rho) <= 2 - 1/p < 2, saturated identically by D-invariant block-diagonal models of dimension d = 2k. Second, combining the Gill-Massar trade-off with the spectral incompatibility ceiling proves a universal lower bound on single-copy versus collective estimation separation and establishes an exact (d + 1)-versus-1 full-tomography dichotomy: maximally mixed full tomography (p = d^2 - 1) exhibits an exact (d + 1)-fold collective advantage attained by any complex projective 2-design POVM, whereas pure-state full tomography on CP^{d-1} (p = 2(d - 1)) exhibits strictly zero collective advantage (1x) for every d >= 2, explicitly saturated by a 2d-outcome 2-basis Householder projective POVM, with the exact d = 2 Bloch-ball interpolation 9/(3 + 2r). Third, covariance-twirling reduction and exact analytical optimization of the Fujiwara-Imai channel-extension functional yield four unified closed-form finite-N QFI upper bounds for erasure (N^2(1 - eps)/(1 + (N - 1)eps)), dephasing (N^2 r^2/(1 + (N - 1)(1 - r^2))), qubit depolarizing (2 N^2 s^2/((1 + s) + (N - 1)(1 - s)(1 + 2s)), unifying all three under N^2 F_Q^(1)/(1 + (N - 1)/N*) and matching the exact asymptotic SQL ceilings), and amplitude damping, proving via convex KKT duality an exact N = 1 versus N >= 2 phase transition (tau = (N - 2)/(2(N - 1)) in [0, 1/2)) with exact N = 4 denominator cancellation F_Q(AD_gamma^{otimes 4}) <= 16(1 - gamma). Fourth, for d-dimensional depolarizing metrology with any binary-spectrum generator H_{k,l} = (1/2)P_k - (1/2)P_l (k + l = d), we derive the exact all-s, all-(k, l) ancilla-assisted QFI law F_Q^{anc,*} = 4 d k l s^2 / (sqrt(l A) + sqrt(k B))^2 via a matching five-line minimal-d^2-Kraus Gram-matrix Fujiwara-Imai dual, and prove the closed-form deficit identity 4 d k l s^2 (F_Q(|Phi_d>)^{-1} - (F_Q^{anc,*})^{-1}) = (sqrt(k A) - sqrt(l B))^2 >= 0, proving strict suboptimality of the maximally entangled Bell state |Phi_d> whenever k != l. Fifth, we refine Luo's factor-two QFI-Wigner-Yanase sandwich to 4(1 + sqrt(1 - kappa(rho)^2)) I_{1/2}(rho, H) <= F_Q(rho, H) <= min(8 I_{1/2}(rho, H), 4 kappa(rho)^2 Var_rho(H)), collapsing Luo's gap quadratically to zero as kappa -> 0+ and yielding the strictly tightened unitary speed limit T >= arccos(sqrt(F(rho_0, rho_T)))/(kappa(rho_0) Delta H_std(rho_0)). All 26 core algebraic theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0 (0 sorry, core axioms only) alongside an AST-audited zero-float SymPy suite.

## Full Text

AIRR.SCIENCE · ARR-2026-3PSD38YBAW8BRT3Q v1 [Quantum Information] 7 Dec 2026

Exact Multiparameter Quantum Metrology, Spectral
Incompatibility Ceilings, and Finite-N
Channel-Extension Geometry
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
We establish five exact, non-asymptotic theorems unifying multiparameter measurement
incompatibility, finite-copy noisy channel metrology, ancilla-assisted depolarizing estimation,
and spectral quantum speed limits. First, for any d-dimensional state ρ with extreme eigenvalues
pmax ≥ pmin ≥ 0 and spectral asymmetry κ(ρ) := (pmax − pmin )/(pmax + pmin ) ∈ [0, 1], we
prove the universal spectral ceiling R(ρ) ≤ κ(ρ) on Carollo’s quantumness measure, yielding
the refined Holevo–SLD hierarchy 1 ≤ CH (W )/CSLD (W ) ≤ 1 + κ(ρ) and, for every odd
parameter count p = 2k + 1 under canonical weight W = JQ , the strict parity bound
1
CH (JQ )/CSLD (JQ ) ≤ 1 + p−1
p κ(ρ) ≤ 2 − p < 2, saturated identically by D-invariant models.
Second, combining the Gill–Massar trade-off with the spectral incompatibility ceiling proves a
universal lower bound on single-copy versus collective estimation separation and establishes
an exact (d + 1)-versus-1 full-tomography dichotomy: maximally mixed full tomography
(p = d2 − 1) exhibits an exact (d + 1)-fold collective advantage attained by any complex
projective 2-design POVM, whereas pure-state full tomography on CPd−1 (p = 2(d − 1))
exhibits strictly zero collective advantage (1×) for every d ≥ 2, explicitly saturated by a
2-basis Householder projective POVM. Third, exact analytical optimization of the Fujiwara–
Imai channel-extension functional yields four unified closed-form finite-N QFI upper bounds
for erasure, dephasing, qubit depolarizing, and amplitude damping channels, capturing the
exact Heisenberg-to-SQL transition and proving via convex KKT duality an exact N = 1
versus N ≥ 2 phase transition for amplitude damping with exact denominator cancellation
FQ (AD⊗4
γ ) ≤ 16(1 − γ) at N = 4. Fourth, for d-dimensional depolarizing metrology with any
binary-spectrum generator Hk,ℓ = 12 Pk − 21 Pℓ (k + ℓ = d), we derive the exact all-s, all-(k, ℓ)
√
√
ancilla-assisted QFI law FQanc,∗ = 4dkℓs2 /( ℓA + kB)2 via a matching five-line minimal-d2 Kraus Fujiwara–Imai dual, and prove the closed-form deficit identity 4dkℓs2 FQ (|Φd ⟩)−1 −
√
√

(FQanc,∗ )−1 = ( kA − ℓB)2 ≥ 0, proving strict suboptimality of the maximally entangled
Bell state |Φd ⟩ whenever
k ̸= ℓ. Fifth, we refine Luo’s factor-two QFI–Wigner–Yanase
p

sandwich to 4 1 + 1 − κ(ρ)2 I1/2 (ρ, H) ≤ FQ (ρ, H) ≤ min 8I1/2 (ρ, H), 4κ(ρ)2 Varρ (H) ,
+
collapsing Luo’s
p gap to zero as κ → 0 and yielding the strictly tightened unitary speed limit
T ≥ arccos F (ρ0 , ρT )/(κ(ρ0 )∆Hstd (ρ0 )). All 26 core algebraic theorems are machine-checked
in standalone zero-Mathlib Lean 4.36.0 (0 sorry, core axioms only) alongside a zero-float
SymPy verification suite.

1

Introduction and Summary of Results

Quantum estimation theory governs the ultimate precision achievable when inferring classical
parameters θ = (θ1 , . . . , θp ) ∈ Rp encoded into a quantum state family ρθ ∈ D(Cd ) or quantum
channel family Λθ [1, 2, 3, 17, 18]. Unlike single-parameter estimation, where the symmetric
logarithmic derivative (SLD) quantum Cramér–Rao bound is always locally attainable by projective
measurements, multiparameter estimation confronts a fundamental geometric obstacle: the SLD
1


Table 1: Summary of the five exact non-asymptotic theorems established in this work, their
governing invariants, exact saturation protocols, and machine-verification artifacts.
Result

Exact Formula / Inequality

Exact Saturation /
Regime

Theorem 2.1
(Sec. 2)

−pmin
; odd p:
R(ρ) ≤ κ(ρ) = ppmax
max +pmin

Extreme-level (σx , σy )
Lean Thms 1–6;
pair; D-invariant k-pair + SymPy thm_2_1
diagonal model

Theorem 3.1
(Sec. 3)

Mixed (p = d2 −1):

Theorem 4.1
(Sec. 4)

N (1−ϵ)
Erasure 1+(N
−1)ϵ ; Dephasing

Theorem 5.1
(Sec. 5)

4dkℓs
√
FQanc,∗ (Hk,ℓ ) = (√ℓA+
; Bell
kB)2

Theorem 6.1
(Sec. 6)

CH (JQ )
p−1
1
CSLD (JQ ) ≤ 1 + p κ(ρ) ≤ 2 − p
∗
Csep
(JQ )
CH (JQ ) = d + 1;
∗
C (JQ )
Pure (p = 2(d−1)): Csep
= 1;
H (JQ )
9
Bloch ball: 3+2r
2

N 2 r2
1+(N −1)(1−r 2 ) ; Depol.
2N 2 s2
(1+s)+(N −1)(1−s)(1+2s) ; AD (N ≥2)
4N 2 (1−γ)
4+(N −4)γ
2

Any complex projective
Lean Thms 7–10;
2-design (mixed); 2-basis
SymPy thm_3_1
Householder POVM (pure,
∀d ≥ 2)
Exact N =1, Heisenberg
Lean Thms
N 2 , SQL limits; AD KKT 11–17; SymPy
N −2
τ = 2(N
−1) ; N =4: 16(1−γ) thm_4_1

Non-maximally-entangled
√
√
p∗ = √ℓA+kB
; exact
kB
2
d -Kraus Gram dual

1
1
deficit 4dkℓs ( FQ (Φ
− F anc,∗
)=
d)
Q
2

√
√
( kA − ℓB)2
√
4(1 + 1 − κ2 )I1/2 ≤ FQ ≤
min(8I1/2 , 4κ2 Var);
√
arccos F (ρ0 ,ρT )
T ≥ κ(ρ0 )∆Hstd

Verification

Lean Thms
18–23; SymPy
thm_5_1

Lean Thms
Luo gap
√ collapses as
4(1 − 1 − κ2 ) → 0; exact 24–26; SymPy
thm_6_1
on every mixed qubit

operators {Lµ }pµ=1 generally fail to commute on the support of ρθ . The resulting incompatibility
splits quantum metrology into three distinct operational tiers: the SLD bound CSLD (W ), the
Holevo Cramér–Rao bound CH (W ) attainable asymptotically by collective measurements on
∗
ρ⊗n
θ [2, 10, 16], and the single-copy separable (Nagaoka–Hayashi / Gill–Massar) bound Csep (W )
restricted to individual measurements [6, 19].
Parallel to multiparameter incompatibility, noisy channel metrology seeks sharp non-asymptotic
precision limits for N parallel channel uses Λ⊗N
with arbitrary entangled probes and ancillas [9, 11,
φ
12, 13, 20]. While asymptotic Standard Quantum Limit (SQL) coefficients limN →∞ FQ (Λ⊗N
φ )/N
and semidefinite-programming (SDP) numerical bounds are widely known, exact closed-form nonasymptotic finite-N formulas across the four canonical noise channels, exact global ancilla-assisted
laws for unbalanced qudit generators, and spectral-asymmetry refinements of both incompatibility
bounds and Wigner–Yanase / Mandelstam–Tamm relations have remained fragmented.
The central unifying quantity running through Sections 2, 3, and 6 is the spectral asymmetry
κ(ρ) :=

pmax (ρ) − pmin (ρ)
∈ [0, 1],
pmax (ρ) + pmin (ρ)

(1)

where pmax (ρ) ≥ pmin (ρ) ≥ 0 denote the largest and smallest eigenvalues of ρ ∈ D(Cd ) (d ≥ 2).
The invariant κ(ρ) vanishes uniquely at the maximally mixed state Id /d and equals 1 whenever ρ
is rank-deficient (in particular, for every pure state). Table 1 summarizes all five master theorems
together with their saturation protocols and formal verification certificates.

2

Exact Spectral Incompatibility Ceiling and Odd-Parameter
Holevo–SLD Parity

Let {ρθ }θ∈Θ ⊂ D(Cd ) (d ≥ 2) be a smooth p-parameter quantum statistical model around a
P
reference state ρ = ρθ0 with spectral decomposition ρ = dj=1 pj |j⟩⟨j| (pmax = p1 ≥ · · · ≥ pd =
2


pmin ≥ 0). The SLD operators Lµ = L†µ solve ∂µ ρ = 12 (ρLµ + Lµ ρ), uniquely determining the SLD
quantum Fisher information matrix (QFIM) JQ,µν := 12 Tr(ρ{Lµ , Lν }) and the real skew-symmetric
1
Uhlmann curvature matrix Dµν := 2i
Tr(ρ[Lµ , Lν ]). Whenever JQ ≻ 0, Carollo, Spagnolo, Dubkov,
and Valenti [15] defined the quantumness measure
−1/2

R(ρ) := ∥iJQ

−1/2

DJQ

∥∞ ∈ [0, 1],

(2)

proving 1 ≤ CH (W )/CSLD (W ) ≤ 1 + R(ρ) ≤ 2 for every positive definite weight matrix W ≻ 0,
−1
where CSLD (W ) := Tr(W JQ
) and
n
o
√
√

CH (W ) := min Tr W Re Z(X) + ∥ W Im Z(X) W ∥1 ,

(3)

X∈Xu

with Z(X)µν := Tr(ρXµ Xν ) and Xu := {X = (X1 , . . . , Xp ) : Xµ = Xµ† , Tr((∂ν ρ)Xµ ) = δµν }.
Theorem 2.1 (Spectral Incompatibility Ceiling and Odd-Parameter Parity Bound). Let ρ ∈ D(Cd )
(d ≥ 2) have extreme eigenvalues pmax ≥ pmin ≥ 0 and spectral asymmetry κ(ρ) = (pmax −
pmin )/(pmax + pmin ). For every p-parameter model at ρ with nonsingular QFIM JQ ≻ 0:
(a) Exact Spectral Ceiling on Quantumness:
−1/2

R(ρ) = ∥iJQ

−1/2

DJQ

∥∞ ≤ κ(ρ) =

pmax − pmin
.
pmax + pmin

(4)

Equality holds identically for every ρ with pmax > pmin on the 2-parameter unitary model
(max,min) 1 (max,min) 
, 2 σy
generated by (H1 , H2 ) = 21 σx
acting on the extreme-eigenvalue
2-plane
√
2
span{|1⟩, |d⟩}. In particular, for any qubit of purity P = Tr(ρ ), R(ρ) ≤ 2P − 1; for any
dv
.
d-dimensional isotropic state ρv = v|ψ⟩⟨ψ| + (1 − v)Id /d (v ∈ [0, 1]), R(ρv ) ≤ (d−2)v+2
(b) Spectral-Coupled and Odd-Parameter Canonical Holevo Ceilings: For every weight
matrix W ≻ 0,
1 ≤

2pmax
CH (W )
≤ 1 + R(ρ) ≤ 1 + κ(ρ) =
.
CSLD (W )
pmax + pmin

(5)

Under the canonical weight W = JQ (where CSLD (JQ ) = p),
CH (JQ )
1
2⌊p/2⌋
−1/2
−1/2
≤ 1 + ∥iJQ DJQ ∥1 ≤ 1 +
κ(ρ).
CSLD (JQ )
p
p

(6)

Consequently, for every odd parameter count p = 2k + 1 (k ≥ 1), the Holevo–SLD ratio
obeys the strict parity ceiling
CH (JQ )
p−1
1
≤ 1+
κ(ρ) ≤ 2 −
< 2.
CSLD (JQ )
p
p

(7)

Moreover, for every k ≥ 1 and every κ ∈ [0, 1), the bound 1 + p−1
p κ is attained with exact
equality by a D-invariant block-diagonal model of dimension d = 2k, and approaches 2 − 1/p
as κ → 1− .
Proof. Part (a). For any j, k ∈ {1, . . . , d} with pj + pk > 0, the identity
(pmax − pmin )(pj + pk ) − (pj − pk )(pmax + pmin ) = 2 pmax (pk − pmin ) + pmin (pmax − pj ) ≥ 0 (8)


and its symmetric counterpart swapping j ↔ k yield |pj − pk | ≤ κ(ρ)(pj + pk ) entrywise (formally
verified in Lean Theorem spectral_asymmetry_monotone_bound). Let u, v ∈ Rp be arbitrary real
3


vectors and set the Hermitian combinations A :=
eigenbasis of ρ,
|uT Dv| =
≤

µ uµ Lµ and B :=

P

ν vν Lν . Expanding in the

P

1X
1 X
(pj − pk )Ajk Bkj ≤
|pj − pk | |Ajk | |Bkj |
2i j,k
2 j,k
κ(ρ) X
(pj + pk ) |Ajk | |Bkj |
2 j,k
1/2 



1X
≤ κ(ρ) 
(pj + pk )|Ajk |2 
2 j,k

1/2

1X

(pj + pk )|Bjk |2 
2 j,k

q

= κ(ρ) uT JQ u

q

v T JQ v,

where the last step applies Cauchy–Schwarz (note terms with pj = pk = 0 vanish identically).
1/2
1/2
Substituting ũ = JQ u and ṽ = JQ v yields |ũT Askew ṽ| ≤ κ(ρ)∥ũ∥2 ∥ṽ∥2 for the real skew−1/2

−1/2

symmetric matrix Askew := JQ DJQ . By the real Schur decomposition of a skew-symmetric
matrix, the operator norm ∥iAskew ∥∞ equals max∥ũ∥2 =∥ṽ∥2 =1, ũ,ṽ∈Rp |ũT Askew ṽ|, establishing (4).
(1,d)

For saturation, take H1 = 12 (|1⟩⟨d| + |d⟩⟨1|) = 12 σx

(1,d)

and H2 = 2i (|d⟩⟨1| − |1⟩⟨d|) = 12 σy

.

(1,d)
Direct computation gives ∂1 ρ = −i[H1 , ρ] = − 12 (pmax − pmin )σy
and ∂2 ρ = −i[H2 , ρ] =
(1,d)
(1,d)
(1,d)
−pmin )2
1
, so L1 = −κ(ρ) σy
and L2 = +κ(ρ) σx . Hence JQ = (ppmax
I2 and
2 (pmax − pmin )σx
max +pmin
−1/2
−1/2
(pmax −pmin )3 0 1 
D = (pmax +pmin )2 −1 0 , giving iJQ DJQ
= −κ(ρ)σy with eigenvalues ±κ(ρ), so R(ρ) = κ(ρ).
√
For a qubit with eigenvalues (1 ± r)/2, P = (1 + r2 )/2 gives κ = r = 2P − 1; for an isotropic

state, pmax = v + (1 − v)/d and pmin = (1 − v)/d give κ(ρv ) = dv/((d − 2)v + 2).
P
−1
Part (b). Evaluating (3) at the locally unbiased SLD choice XµSLD := ν (JQ
)µν Lν yields
−1
−1
−1
SLD
Z(X
) = JQ + iJQ DJQ , so
√
√
−1
−1
−1
DJQ
CH (W ) ≤ Tr(W JQ
) + ∥ W JQ
W ∥1 .
√
−1/2
−1/2
−1/2
Setting S := W JQ
and decomposing the Hermitian matrix K := iJQ DJQ
= K+ − K−
into positive and negative parts (K± ⪰ 0, K+ + K− = |K| ⪯ R(ρ)Ip ), triangle inequality
−1
gives ∥SKS † ∥1 ≤ Tr(SK+ S † ) + Tr(SK− S † ) = Tr(S|K|S † ) ≤ R(ρ) Tr(SS † ) = R(ρ) Tr(W JQ
).
Combined with part (a), this proves (5). For W = JQ , S = Ip and CH (JQ ) ≤ p + ∥K∥1 . Since
K = iAskew is purely imaginary Hermitian, its nonzero eigenvalues occur in opposite-sign pairs
P
±σ1 , . . . , ±σr with 2r ≤ 2⌊p/2⌋ and 0 ≤ σm ≤ R(ρ) ≤ κ(ρ). Summing gives ∥K∥1 = 2 rm=1 σm ≤
2⌊p/2⌋κ(ρ), establishing (6) and (7).
To verify exact saturation for every odd p = 2k + 1 (k ≥ 1) and κ = r ∈ [0, 1), let ρ =
I2 +rZ
1 Lk
1−r
∈ D(C2k ), with pmax = 1+r
m=1
k
2
2k , pmin = 2k , so κ(ρ) = r. Define the 2k + 1 tangent
1
1
1 (1)
derivatives ∂2m−1 ρ = 2k
X (m) , ∂2m ρ = 2k
Y (m) (m = 1, . . . , k), and ∂2k+1 ρ = 2k
Z on block 1.
(m)
(m)
(1)
(1)
The exact SLDs are L2m−1 = X , L2m = Y
, and L2k+1 = (Z − rP )/(1 − r2 ) (where
(1)
P projects onto block 1). The Holevo commutation superoperator Dρ defined by 12 {ρ, Dρ (A)} =
1
(m) ) = rY (m) , D (Y (m) ) = −rX (m) ,
ρ
2i [ρ, A] (equivalently {ρ, Dρ (A)} = −i[ρ, A]) satisfies Dρ (X
and Dρ (L2k+1 ) = 0, so span{Lµ } is Dρ -invariant. By Holevo’s D-invariance theorem [2, 17], X SLD
−1/2
−1/2
is the exact global minimizer of CH (W ) for every W ≻ 0; direct evaluation gives iJQ DJQ
=

Lk
p−1
2k
m=1 (−rσy ) ⊕ (0), hence CH (JQ )/CSLD (JQ ) = 1 + 2k+1 r = 1 + p κ(ρ).

3

Single-Copy Gill–Massar vs. Collective Holevo Separation and
Full-Tomography Dichotomy

Under separable (single-copy) measurements, any regular POVM M = {Eω } (satisfying pω (θ0 ) =
Tr(ρEω ) > 0 on all Fisher-contributing outcomes, with the standard null-outcome limit convention) yielding a nonsingular classical Fisher information matrix IM ≻ 0 obeys the Gill–Massar
4


inequality [6]:

−1
Tr JQ
IM


≤ d − 1,

(9)

which holds for arbitrary states ρ ∈ D(Cd ) (including full-rank, intermediate-rank, and pure states).
−1
∗ (W ) := inf
Defining the optimal single-copy separable Cramér–Rao cost Csep
M : IM ≻0 Tr(W IM )
and its semidefinite relaxation, the Nagaoka–Hayashi bound CNH (W ) [10, 19] (which satisfies
∗ (W ) in general and equals C ∗ (W ) for qubit models), we obtain
CH (W ) ≤ CNH (W ) ≤ Csep
sep
a sharp global separation between collective and single-copy precision. While Matsumoto [7]
∗ (W ) = C (W ) for all pure-state models and Gill–Massar [6] and Hayashi–
established that Csep
H
Matsumoto [10] analyzed mixed and qubit tomography, Theorem 3.1 unifies these regimes under a
single κ(ρ)-dependent floor and constructs an explicit 2d-outcome 2-basis Householder projective
POVM attaining IM = 21 JQ for pure-state tomography in every dimension d ≥ 2.
Theorem 3.1 (Collective Advantage Floor and (d + 1)-vs.-1 Full-Tomography Dichotomy). Let
d ≥ 2 and let ρ ∈ D(Cd ) be a p-parameter model with nonsingular JQ ≻ 0.
(a) Universal Canonical Collective-Advantage Floor:
∗
Csep
(JQ ) ≥

p2
,
d−1

and

∗ (J )
Csep
p
Q

.
≥
CH (JQ )
(d − 1) 1 + 2⌊p/2⌋ κ(ρ)

(10)

p

(b) Exact (d + 1)-vs.-1 Full-Tomography Dichotomy:
• Maximally mixed full tomography (ρ = Id /d, p = d2 − 1, κ(ρ) = 0):
CH (JQ ) = d2 − 1,

∗
Csep
(JQ ) = (d + 1)(d2 − 1),

∗ (J )
Csep
Q
= d + 1.
CH (JQ )

1
The upper bound IM = d+1
JQ is attained identically for every d ≥ 2 by any complex
projective 2-design POVM (e.g., d + 1 mutually unbiased bases whenever d is a prime
power).

• Pure-state full tomography (ρ = |ψ⟩⟨ψ| ∈ CPd−1 , p = 2(d − 1), κ(ρ) = 1):
CH (JQ ) = 4(d − 1),

∗
Csep
(JQ ) = 4(d − 1),

∗ (J )
Csep
Q
=1
CH (JQ )

(∀d ≥ 2).

Hence collective measurements provide strictly zero advantage for local full pure-state
tomography in every dimension d ≥ 2. Moreover, IM = 12 JQ is attained explicitly for
every d ≥ 2 by the 2-basis Householder projective POVM consisting of 12 |um ⟩⟨um | and
†
1
2 Ui |um ⟩⟨um |Ui (m = 0, . . . , d − 1).
• Exact d = 2 Bloch-ball interpolation (ρr = I+rZ
2 , p = 3, r ∈ (0, 1)):
CSLD (JQ ) = 3,

∗
Csep
(JQ ) = CNH (JQ ) = 9,

CH (JQ ) = 3 + 2r,

∗ (J )/C (J ) = 9 ∈
yielding the exact separation ratio Csep
Q
H Q
3+2r
−1/2

Proof. Part (a). For any POVM M with IM ≻ 0, let A := JQ
By Cauchy–Schwarz, p2 =

Pp

9
5, 3 .


−1/2

IM JQ

−1/2 2
≤
λµ · λµ

≻ 0 with eigen-

−1 =
values λ1 , . . . , λp > 0.
µ λµ
µ λµ
µ=1
−1
−1
−1
Tr(JQ
IM ) Tr(JQ IM
). Applying (9) gives Tr(JQ IM
) ≥ p2 /(d−1), and dividing by Theorem 2.1(b)
yields (10).
2 −1
Part (b). For ρ = Id /d and p = d2 − 1, pick an orthogonal traceless Hermitian basis {Ta }da=1
normalized to Tr(Ta Tb ) = dδab with ∂a ρ = Ta /d. Then La = Ta , JQ = Id2 −1 , and D = 0, so
∗ (J ) ≥ (d2 − 1)2 /(d − 1) = (d + 1)(d2 − 1).
CH (JQ ) = CSLD (JQ ) = d2 − 1, while part (a) gives Csep
Q

5

p

P

 P


Conversely, let {wα |ϕα ⟩⟨ϕα |} be any complex projective 2-design (so α wα = 1, α wα |ϕα ⟩⟨ϕα | =
P
I+F
Id /d, and α wα |ϕα ⟩⟨ϕα |⊗2 = d(d+1)
, where F is the swap operator). Setting Eα := dwα |ϕα ⟩⟨ϕα |
P
defines a valid POVM ( α Eα = Id ) with pα = Tr(ρEα ) = wα and ∂a pα = wα ⟨ϕα |Ta |ϕα ⟩. Hence
IM,ab =

X w2 ⟨ϕα |Ta |ϕα ⟩⟨ϕα |Tb |ϕα ⟩
α

wα

α


= Tr (Ta ⊗ Tb )

I +F
d(d + 1)


P

P

=

Tr(Ta Tb )
1
=
JQ,ab ,
d(d + 1)
d+1

−1
yielding Tr(JQ IM
) = (d + 1)(d2 − 1).
For pure-state full tomography at |ψ⟩ = |0⟩ ∈ Cd , parameterize the state with p = 2(d − 1)
real coordinates as

v
u
d−1
d−1
u
X
X
(x2a + ya2 ) |0⟩ +
(xa + iya )|a⟩.
|ψ(x, y)⟩ = t1 −
a=1

a=1

At x = y = 0, ∂xa ρ = |a⟩⟨0| + |0⟩⟨a| and ∂ya ρ = i(|a⟩⟨0| − |0⟩⟨a|), with SLDs Lxa = 2∂xa ρ
L
−1/2
−1/2
and Lya = 2∂ya ρ, yielding JQ = 4I2(d−1) and iJQ DJQ
= d−1
a=1 (−σy ), whose trace norm
is 2(d − 1). Local unbiasedness 2 Re⟨∂ν ψ|Xµ ψ⟩ = δµν uniquely fixes the orthogonal projection
Π⊥ Xµ |0⟩ because dimR |0⟩⊥ = 2(d − 1) = p; adding a parallel shift cµ |0⟩ adds ccT ⪰ 0 to Re Z(X)
without changing Im Z(X), while arbitrary orthogonal-block perturbations Π⊥ Yµ Π⊥ leave Z(X)
unchanged. Thus X SLD attains the minimum of (3) (uniquely up to Π⊥ Yµ Π⊥ , consistent with
Matsumoto [7]), proving the exact equality CH (JQ ) = 2(d − 1) + 2(d − 1) = 4(d − 1). By (9),
∗ (J ) ≥ (2(d − 1))2 /(d − 1) = 4(d − 1).
Csep
Q
To construct an explicit attaining POVM for every d ≥ 2, let O ∈ O(d) be the real Householder
P
d
√1
reflection mapping |0⟩ to √1d d−1
j=0 |j⟩, with columns |um ⟩ := O|m⟩ ∈ R satisfying ⟨0|um ⟩ = d for
all m = 0, . . . , d − 1, and define the diagonal phase unitary Ui := |0⟩⟨0| + i d−1
a=1 |a⟩⟨a| and rotated
(R)
basis |vm ⟩ := Ui |um ⟩. Consider the 50/50 randomized projective POVM Em := 12 |um ⟩⟨um |,
P

(I)

(R)

(I)

Em := 12 |vm ⟩⟨vm | (2d outcomes). At |0⟩, every outcome has probability pm = pm = 12 ⟨0|um ⟩2 =
(R)
(R)
1
2
2d > 0. For the real basis, ∂ya pm = 0 and ∂xa pm = ⟨0|um ⟩⟨a|um ⟩, so the denominator ⟨0|um ⟩

cancels identically:

(R) 

IM

=
xa ,x
b

d−1
X

d−1
X
⟨0|um ⟩2 ⟨a|um ⟩⟨b|um ⟩
⟨a|um ⟩⟨um |b⟩ = 2δab .
=
2
1
2
2 ⟨0|um ⟩
m=0
m=0
(I)

(I)

(I)

Similarly, for the phase-shifted basis, ∂xa pm = 0 and ∂ya pm = ⟨0|um ⟩⟨a|um ⟩, giving (IM )ya ,yb =
−1
2δab . Summing both halves yields IM = 2I2(d−1) = 12 JQ , hence Tr(JQ
IM ) = d − 1 and
−1
Tr(JQ IM ) = 4(d − 1) = CH (JQ ).
Finally, for the 3-parameter Bloch ball ρr = (I +rZ)/2, Lx = X, Ly = Y , Lz = (Z −rI)/(1−r2 )
span all traceless Hermitian operators, giving exact JQ = diag(1, 1, (1 − r2 )−1 ), CH (JQ ) = 3 + 2r
(by D-invariance), and uniform {X, Y, Z} projective measurements achieve IM = 13 JQ identically
∗ (J ) = C
for all r ∈ (0, 1), saturating Csep
Q
NH (JQ ) = 9.

4

Exact Finite-N Fujiwara–Imai Channel-Extension Laws

Consider N ≥ 1 parallel uses of a phase-encoding noisy qubit channel Λφ (ρ) = N (e−iφZ/2 ρeiφZ/2 )
with arbitrary entangled probes and noiseless ancillas. Let {Kj (φ)}m
j=1 be any Kraus representation
†
of Λφ . For any Hermitian m × m gauge matrix h = h , define the gauge-transformed derivatives
P ˜†
˜ := K̇ − i P h K (at φ = 0) and operators α := P K̇
˜ † K̇
˜
K̇
j
j
h
k jk k
j
j K̇j Kj . By the
j j and βh := i
Fujiwara–Imai channel-extension theorem [9, 12, 13],
FQ Λ⊗N
φ


≤ 4 min N ∥αh ∥∞ + N (N − 1)∥βh ∥2∞ .
h=h†

6

(11)


Building on the finite-N dephasing and asymptotic channel-extension bounds of [11, 12, 13] and
the asymptotic attainability theory of Zhou and Jiang [20], exact analytical optimization of (11)
yields unified closed-form non-asymptotic precision limits across all four canonical noise channels.
(1)
Define the Heisenberg-to-SQL crossover scale uniformly by N ∗ := CSQL /FQ (the intersection of
(1)

N 2 FQ with the asymptotic SQL line N CSQL ).
Theorem 4.1 (Exact Non-Asymptotic Finite-N Channel-Extension Laws). For every integer
N ≥ 1 and arbitrary ancilla-assisted entangled N -qubit probes, the parallel-channel QFI obeys the
following exact closed-form non-asymptotic bounds:
(a) Erasure channel Eϵ (ϵ ∈ (0, 1)):
FQ Eϵ⊗N


≤

N 2 (1 − ϵ)
,
1 + (N − 1)ϵ

(12)

exact at N = 1 (1 − ϵ, attained by |+⟩), ϵ → 0+ (N 2 ), and N → ∞ (N (1 − ϵ)/ϵ), with
∗ = ϵ−1 .
crossover Ner
(b) Dephasing channel Dephr (r = 1 − 2p ∈ (0, 1)):
FQ Deph⊗N
r


≤

N 2 r2
,
1 + (N − 1)(1 − r2 )

(13)

exact at N = 1 (r2 , attained by |+⟩), r → 1− (N 2 ), and N → ∞ (N r2 /(1 − r2 )), with
∗
crossover Ndeph
= (1 − r2 )−1 .
(c) Qubit depolarizing channel Ds (ρ) = sρ + (1 − s)I2 /2 (s ∈ (0, 1)):
FQ Ds⊗N


≤

2N 2 s2
,
(1 + s) + (N − 1)(1 − s)(1 + 2s)

(14)

exact at N = 1 (2s2 /(1 + s), attained by |Φ2 ⟩ via Theorem 5.1(b) at d = 2, k = ℓ = 1),
2N s2
s → 1− (N 2 ), and N → ∞ ( (1−s)(1+2s)
, matching the exact asymptotic channel-extension
1+s
∗
SQL ceiling [12]), with crossover Ndep = (1−s)(1+2s)
. Note that (12), (13), and (14) all
(1)

share the unified harmonic form N 2 FQ / 1 + (N − 1)/N ∗ .


(d) Amplitude damping channel ADγ (γ ∈ (0, 1)) — Exact N = 1 vs. N ≥ 2 Phase
Transition:

⊗N 

FQ ADγ

4(1 − γ)
2 ,
√
1+ 1−γ
≤
2


 4N (1 − γ) ,

4 + (N − 4)γ






N =1

(strictly attained),
(15)

∀N ≥ 2,

with exact N = 4 denominator cancellation FQ (AD⊗4
γ ) ≤ 16(1 − γ) and asymptotic SQL
ceiling 4N (1 − γ)/γ. Moreover, the diagonal two-parameter Fujiwara–Imai functional exhibits
an exact convex KKT phase transition between N = 1 (where a0 = a1 , b1 < |b0 |) and every
N −2
1
N ≥ 2 (where a1 > a0 , b1 = |b0 | with unique KKT multiplier τ = 2(N
−1) ∈ [0, 2 )).
Every bound (12)–(15) lies strictly below its asymptotic SQL line N · CSQL for all N ≥ 1.
Proof. We first note that for every channel below, any feasible Hermitian gauge h = h† yields
a valid upper bound via (11). Moreover, because h 7→ N ∥αh ∥∞ + N (N − 1)∥βh ∥2∞ is convex
in h and invariant under the channel’s covariance group—specifically Uout = diag(e−iθ , eiθ , eiχ )
paired with Uin = diag(e−iθ , eiθ ) and (X ⊕ 1, X) for the rectangular 3 × 2 erasure Kraus operators,
7


(N )

FQ /N 2
FQanc /FQno−anc,∗
(b) Ancilla gain & |Φ3 ⟩ suboptimality
(a) Finite-N Fujiwara–Imai bounds
Heisenberg limit (FQ = N 2 )

4×

1.0
AD (γ=0.5)
Erasure (ϵ=0.25)
Dephasing (r=0.8)
Depol. (s=0.6)

N =4: 16(1−γ)

0.75
0.50

d=4 balanced (k=ℓ=2, |Φ4 ⟩ opt.)
d=3 (k=1, ℓ=2) optimal p∗ (s)
d=3 (k=1, ℓ=2) Bell |Φ3 ⟩ (subopt.)

3×

2×
+10.1% at s=0.5

0.25
1×

N

0
1

2

4

6

8

10

s
0.0

0.2

0.4

0.6

0.8

1.0

(N )

Figure 1: (a) Normalized non-asymptotic Fujiwara–Imai bounds FQ /N 2 versus parallel uses N
from Theorem 4.1 across all four canonical noise channels (γ = 0.5, ϵ = 0.25, r = 0.8, s = 0.6),
showing smooth crossover from the Heisenberg scaling N 2 to the SQL O(N ) regime and the exact
amplitude-damping N = 1 vs. N ≥ 2 transition (dotted connector) with N = 4 cancellation
16(1 − γ). (b) Exact ancilla-assisted depolarizing gain FQanc /FQno−anc,∗ versus s ∈ (0, 1] from
Theorem 5.1, contrasting the balanced d = 4 optimal Bell curve (approaching 4× as s → 0+ )
against the unbalanced d = 3 (k = 1, ℓ = 2) strict separation between the optimal non-maximallyentangled probe p∗ (s) and the strictly suboptimal Bell state |Φ3 ⟩ (+10.1% at s = 0.5).
e−iθZ -conjugation for amplitude damping, and Z-phase rotation, X-flip, and complex conjugation
Kj 7→ Kj∗ for dephasing and depolarizing—averaging an arbitrary Hermitian h over this covariance
group reduces the unrestricted optimization (11) to the corresponding diagonal or block-structured
subspace without increasing the objective.
√
√
Part (a) (Erasure). Take Kraus operators K0 = 1 − ϵ e−iφZ/2 , K1 = ϵ e−iφ/2 |e⟩⟨0|, K2 =
√ iφ/2
ϵe
|e⟩⟨1|, and diagonal gauge h = diag(0, −x, x). Setting y := 2x − 1, direct evaluation gives
˜
˜ = − i y √ϵ|e⟩⟨1|, 4α = (1 − ϵ) + ϵy 2 I , and 2β = ϵy − (1 − ϵ)Z. Hence
i √
K̇1 = 2 y ϵ|e⟩⟨0|, K̇
2
2
h
h
2
the objective (11) becomes the exact quadratic
2

Ber (y) = N 1 − ϵ + ϵy 2 + N (N − 1) ϵy − (1 − ϵ) ,


satisfying the sum-of-squares identity (Lean Theorem fujiwara_imai_erasure_sos):


1 + (N − 1)ϵ Ber (y) − N 2 (1 − ϵ) = N ϵ 1 + (N − 1)ϵ y − (N − 1)(1 − ϵ)


2

≥ 0,

−1)(1−ϵ)
attained uniquely at y ∗ = (N
1+(N −1)ϵ and yielding (12).

q

q

1−r
−iφZ/2 , K =
−iφZ/2 , and off-diagonal gauge
Part (b) (Dephasing). Take K0 = 1+r
1
2 e
2 Ze
√
0 u/2 
h = u/2 0 . Setting q := 1 − r2 gives 4αh = (1 + u2 + 2qu)I2 and 2βh = −(1 + qu)Z. The
objective Bdeph (u) = N (1 + u2 + 2qu) + N (N − 1)(1 + qu)2 satisfies (Lean Theorem fujiwara_
imai_dephasing_sos)

1 + (N − 1)q 2 Bdeph (u) − N 2 (1 − q 2 ) = N


1 + (N − 1)q 2 u + N q


2

≥ 0,

attained at u∗ = −N q/(1 + (N − 1)q 2 ) and yielding (13).
Part (c) (Qubit Depolarizing). Write Ds in the canonical Pauli Krauspbasis K0 = c+ e−iφZ/2 ,
−iφZ/2 , K = c Xe−iφZ/2 , K = c Y e−iφZ/2 with c
K
(1 + 3s)/4 and c− =
x
−
y
−
+ =
pz = c− Ze
(1 − s)/4. By the covariance-twirling reduction above, the full invariant Hermitian gauge
8


subspace is two-dimensional:
h0z = hz0 =

u
,
2

hxy = −hyx = i


1
+δ
2


(u, δ ∈ R).

˜ = +δc Y and
Since K̇x = − 21 c− Y and K̇y = + 12 c− X, direct matrix evaluation yields K̇
x
−
p
˜
K̇ = −δc X. Setting p := 1 + s, w := 1 − s (so p + w = 2), q := (1 + 3s)(1 − s) (noting
y

−

p2 − q 2 = 4s2 ), and v := 2δ, we obtain
4αh =

i
1h
(1 + u2 )p + 2uq + wv 2 I2 ,
2

2βh =

i
1h
−(p + uq) + wv Z.
2

Hence 4Bdep (u, v) = 2N (1 + u2 )p + 2uq + wv 2 + N (N
− 1)(p + uq − wv)2 . Defining D
:=

 1
2
2 + (N − 1)w > 0 and D2 := D1 p + (N − 1)q = 2 (1 + s) + (N − 1)(1 − s)(1 + 2s) > 0,
this strictly convex two-variable quadratic satisfies the exact sum-of-squares identity (Lean
Theorem fujiwara_imai_depolarizing_sos):


2

D1 D2 · 4Bdep (u, v) − 4N 2 D1 (p2 − q 2 ) = N D2 w D1 v − (N − 1)(p + uq) + 2N D2 u + 2N q

2

≥ 0.

Setting both squares to zero (u∗ = −2N q/D2 , v ∗ = (N − 1)(p + u∗ q)/D1 ) yields the unique global
2 2
2
2 s2
minimum Bdep (u∗ , v ∗ ) = N (pD2−q ) = (1+s)+(N2N
−1)(1−s)(1+2s) , proving (14). (Note that freezing
δ = 0 is optimal only at N = 1 and strictly suboptimal for all N ≥ 2.)
√
√
Part (d) (Amplitude Damping). Take K0 = diag(1, 1 − γ)e−iφZ/2 and K1 = γ|0⟩⟨1|e−iφZ/2
with diagonal gauge h = diag(h0 , h1 ). Setting u := 12 +h0 and v := 12 −h1 , we have αh = diag(a0 , a1 )
and βh = diag(b0 , b1 ) with
a0 = u2 ,

a1 = (1 − γ)(1 − u)2 + γv 2 ,

b0 = −u,

b1 = (1 − γ)(1 − u) + γv.

For N = 1, the (N − √
1)∥βh ∥2∞ term vanishes; minimizing max(a0 , a1 ) sets v = 0 and equalizes
√
a0 = a1 , giving u1 = 1+√1−γ
and 4a0 = (1+4(1−γ)
2 , which is strictly attained by the ancilla-assisted
1−γ
√ 1−γ)
√
√ ∗
probe p |00⟩ + 1 − p∗ |11⟩ with p∗ = 1+√1−γ
.
1−γ
For every N ≥ 2, consider the globally convex two-variable objective f (u, v) := max(a0 , a1 ) +
(N − 1) max(|b0 |, |b1 |)2 on R2 at the explicit point
u∗ :=

2(1 − γ)
,
4 + (N − 4)γ

v ∗ := −

(N − 2)(1 − γ)
.
4 + (N − 4)γ

Direct algebra (verified symbolically and in Lean Theorem fujiwara_imai_ad_kkt_sos) estabN 2 γ(1−γ)
lishes: (i) b1 (u∗ , v ∗ ) = u∗ = −b0 (u∗ , v ∗ ) > 0; (ii) a1 (u∗ , v ∗ ) − a0 (u∗ , v ∗ ) = (4+(N
> 0, so
−4)γ)2
∗
∗
2
max(a0 , a1 ) = a1 strictly on an open neighborhood of (u , v ) where ∇ a1 = diag(2(1 − γ), 2γ) ≻ 0;

and (iii) the KKT stationarity condition 0 ∈ ∇a1 (u∗ , v ∗ ) + 2(N − 1)u∗ (1 − τ )∇(−b0 ) + τ ∇b1
holds identically with unique multiplier
τ = −

 1
v∗
N −2
=
∈
0, 2 ⊂ [0, 1]
(N − 1)u∗
2(N − 1)

(∀N ≥ 2).

By global convexity of f combined with local strict convexity on the neighborhood of (u∗ , v ∗ ),
(u∗ , v ∗ ) is the unique global minimizer over all (u, v) ∈ R2 for every N ≥ 2, evaluating to
4N 2 (1−γ)
4N f (u∗ , v ∗ ) = 4+(N
−4)γ . At N = 4, the (N − 4)γ term cancels identically, leaving 16(1 − γ).
(N )

Strict SQL dominance FQ < N · CSQL across all four channels for all N ≥ 1 follows by clearing
denominators (Lean Theorem fujiwara_imai_sql_dominance_all_channels).

9


5

Exact All-s, All-(k, ℓ) Ancilla-Assisted Depolarizing Law and
Bell-State Suboptimality

Consider a single use of the d-dimensional depolarizing channel Ds (ρ) = sρ + (1 − s) Idd (s ∈ (0, 1])
following unitary phase encoding Uφ = e−iφHk,ℓ generated by an arbitrary binary-spectrum
Hamiltonian Hk,ℓ = 12 Pk − 12 Pℓ , where Pk , Pℓ are complementary orthogonal projectors of ranks
k, ℓ ≥ 1 (k + ℓ = d). Define
A := 1 − s + dks,

B := 1 − s + dℓs.

(16)

Theorem 5.1 (Global Ancilla-Assisted Depolarizing QFI and Bell-State Deficit Identity). For
every d = k + ℓ ≥ 2 (k, ℓ ≥ 1) and every s ∈ (0, 1]:
(a) Exact Ancilla-Free Ceiling: Over all input states ρS ∈ D(Cd ),
ds2
,
(d − 2)s + 2

FQno−anc,∗ (Ds , Hk,ℓ ) =

(17)

independent of (k, ℓ) and attained by any equal superposition √12 (|e+ ⟩ + |e− ⟩) with Pk |e+ ⟩ =
|e+ ⟩, Pℓ |e− ⟩ = |e− ⟩.
(b) Exact Global Ancilla-Assisted Law: Over all finite ancilla dimensions dim HA ≥ 1 and
all input states ρSA ∈ D(Cd ⊗ HA ),
FQanc,∗ (Ds , Hk,ℓ ) = √
attained by the pure bipartite probe |ψ(p∗ )⟩ =
optimal spectral weight
∗

p (s, k, ℓ) = √

4dkℓs2
√ 2 ,
ℓA + kB

q ∗P
p
k

(18)

k
j=1 |j, j⟩ +

q

1−p∗ Pd
j=k+1 |j, j⟩ with
ℓ

√

kB
√ .
ℓA + kB

(19)

(c) Exact Bell-State Deficit Identity: For the Bell state |Φd ⟩ = √1d

Pd

j=1 |j, j⟩ (where

4kℓs2

p = k/d), one has FQ (|Φd ⟩) = A+B and the exact inverse-QFI deficit identity
4dkℓs

2

1
1
−
FQ (|Φd ⟩) FQanc,∗ (Ds , Hk,ℓ )

!

=

√

kA −

√
ℓB

2

≥ 0,

(20)

where kA − ℓB = (k − ℓ) 1 + (d2 − 1)s . Consequently, |Φd ⟩ is strictly suboptimal for every
unbalanced generator (k ̸= ℓ) and every s ∈ (0, 1], whereas for balanced generators (k = ℓ =
d/2, even d), |Φd ⟩ is globally optimal with exact gain FQanc,∗ /FQno−anc,∗ = d((d−2)s+2)
→ d as
2(1−s)+d2 s
+
s→0 .
√
Proof. Part (a). By convexity of QFI, the maximum is attained on a pure input |ψ⟩ = c+ |u+ ⟩ +
√
c− |u− ⟩ (c+ + c− = 1, Pk |u+ ⟩ = |u+ ⟩, Pℓ |u− ⟩ = |u− ⟩). The output Ds (|ψ⟩⟨ψ|) = s|ψ⟩⟨ψ| + 1−s
d Id
1−s
⊥ , where H |ψ⟩ projects with squared
has eigenvalue p+ = s + 1−s
on
|ψ⟩
and
p
=
on
|ψ⟩
⊥
k,ℓ
d
d


2

2

4ds c+ c−
ds
+ −p⊥ )
norm Varψ (Hk,ℓ ) = c+ c− . Thus FQ = 4(pp+
+p⊥ c+ c− = (d−2)s+2 ≤ (d−2)s+2 , saturated iff
c+ = c− = 1/2.
√
P
√
Part (b) — Primal Achievability. Set |ψ(p)⟩ = p|u1 ⟩ + 1 − p|u2 ⟩ with |u1 ⟩ := √1k kj=1 |j, j⟩

and |u2 ⟩ := √1ℓ

Pd

j=k+1 |j, j⟩,

2

whose reduced ancilla state is ρA = kp Pk + 1−p
ℓ Pℓ . Crucially,

1
(Id ⊗ ρA )|u1 ⟩ = kp |u1 ⟩ and (Id ⊗ ρA )|u2 ⟩ = 1−p
ℓ |u2 ⟩, while (Hk,ℓ ⊗ Id )|u1 ⟩ = 2 |u1 ⟩ and (Hk,ℓ ⊗

10


Id )|u2 ⟩ = − 21 |u2 ⟩. Therefore both the output state ρout (p) = s|ψ(p)⟩⟨ψ(p)| + 1−s
d (Id ⊗ ρA ) and its
derivative ∂φ ρout decouple identically onto span{|u1 ⟩, |u2 ⟩}, reducing to the 2 × 2 blocks
ρ2×2 (p) =

pA
dk

p

s p(1 − p)

!

∂φ ρ2×2 (p) =

,

(1−p)B
dℓ

p

s p(1 − p)

!

−is p(1 − p)
p 0
.
is p(1 − p)
0
p

Solving the 2 × 2 Lyapunov equation 12 {ρ2×2 , L} = ∂φ ρ2×2 : since ∂φ ρ2×2 = s p(1 − p) σy is
off-diagonal and Tr(ρ2×2 ) = pA
+ (1−p)B
dℓ , direct matrix multiplication verifies that the purely off√ dk
2s p(1−p)
diagonal operator L = pA (1−p)B σy satisfies 12 {ρ2×2 , L} = ∂φ ρ2×2 identically (because {σy , σx } =
p

{σy , σz } = 0). Hence

dk

+

dℓ

FQ |ψ(p)⟩ = Tr ρ2×2 L2


=

4s2 p(1 − p)
(1−p)B
pA
dk +
dℓ

=

4dkℓs2 p(1 − p)
.
ℓAp + kB(1 − p)

√
√
√
√
2
By the exact algebraic identity (ℓAp+kB(1−p))−( ℓA+ kB)2 p(1−p) =
ℓA p− kB(1−p) ≥
0 (Lean Theorem depolarizing_primal_cauchy_schwarz_opt), FQ (|ψ(p)⟩) is uniquely maximized
at p = p∗ (s, k, ℓ) in (19), achieving (18).
Part (b) — Exact Five-Line Global Fujiwara–Imai Dual. To prove (18) is globally optimal over
all ancilla dimensions and all probe states, decompose Ds in its minimal d2 -element orthogonal
Kraus representation {K1 , K2 , K3 , . . . , Kd2 } where:
• K1 := cp Id with cp :=

q

s + 1−s
,
d2
q

• K2 := cm (ℓPk − kPℓ ) with cm :=

1−s
(traceless, Tr(K22 ) = 1−s
d ),
d2 kℓ

• {K3 , . . . , Kd2 } is an orthogonal basis of the remaining (d2 −2)-dimensional traceless subspace,
split into block-diagonal operators inside Pk L(Cd )Pk and Pℓ L(Cd )Pℓ (which satisfy K̇r =
∓ 2i Kr ) and block-off-diagonal operators Pk XPℓ and Pℓ Y Pk (which satisfy K̇r = ± 2i Kr ).
Setting the diagonal gauge entries hrr = ± 12 (matching K̇r = +ihrr Kr ) for r = 3, . . . , d2 annihilates
˜ = 0 identically for all d2 − 2 operators. Only the 2 × 2 real symmetric traceless gauge block
K̇
r

˜ = K̇ + i P2 M K
h
= −M , with M = u v , acting on {K , K } remains, giving K̇
{1,2}

v −u

1

a

2

a

(a ∈ {1, 2}). Define the two R2 vectors

!

wk :=

b=1

ab

b

!

cp
,
cm ℓ

wℓ :=

cp
.
−cm k

Direct algebra (Lean Theorem depolarizing_dual_gram_and_norms) gives exact norms and inner
product:
n2k := ∥wk ∥2 = c2p + c2m ℓ2 =

A
,
dk

n2ℓ := ∥wℓ ∥2 = c2p + c2m k 2 =

B
,
dℓ

wk · wℓ = c2p − c2m kℓ = s.

On the eigenspaces Pk and Pℓ , the operator αh is diagonal, αh = ak Pk + aℓ Pℓ , with
ak = ∥( 12 I2 − M )wk ∥2 ,

aℓ = ∥( 21 I2 + M )wℓ ∥2 .

Since wk , wℓ are linearly independent for s ∈ (0, 1) (and M trivializes at s = 1), let W := [wk , wℓ ],
1/2 λ/n 
s
λ := nk +n
, and define M := W MW W −1 where MW := −λ/nℓ −1/2k . Then Tr(M ) = Tr(MW ) =
ℓ
0; symmetry M = M T is equivalent to symmetry of GMW for the Gram matrix G = W T W =
n2k s 
, whose off-diagonal difference is
s n2
ℓ

(GMW )12 − (GMW )21 = λnk − 12 s −


1
2 s − λnℓ

11


= λ(nk + nℓ ) − s = 0 identically!


Moreover, ( 12 I2 − M )wk = nλℓ wℓ and ( 12 I2 + M )wℓ = nλk wk , so ak = aℓ = λ2 . By (11) at N = 1,
4s2

FQanc,∗ (Ds , Hk,ℓ ) ≤ 4∥αh ∥∞ = 4λ2 =

p

A/(dk) +

p

B/(dℓ)

2 =

√

4dkℓs2
√ 2 ,
ℓA + kB

matching the primal bound identically.
2
Part (c). Evaluating FQ (|ψ(p)⟩) at p = k/d gives FQ (|Φd ⟩) = 4kℓs
, so 4dkℓs2 /FQ (|Φd ⟩) =
A+B
√
√
√
d(A
Subtracting ( ℓA + kB)2 = ℓA + kB + 2 kℓAB leaves kA + ℓB −
√ + B) = (k
√ + ℓ)(A
√+ B).
2 kℓAB = ( kA − ℓB)2 (Lean Theorem bell_state_strict_suboptimality_identity
). Finally,

kA − ℓB = (k − ℓ)(1 − s) + d(k 2 − ℓ2 )s = (k − ℓ) 1 + (d2 − 1)s , which vanishes iff k = ℓ.

6

Spectral-Asymmetry QFI–Wigner–Yanase–Variance Envelope
and Speed Limit

For any state ρ ∈ D(Cd ) and Hermitian generator H, the Wigner–Yanase skew information
P
√
√
√
is I1/2 (ρ, H) := − 12 Tr([ ρ, H]2 ) = 12 j,k ( pj − pk )2 |Hjk |2 . Luo [8] established the universal factor-two bracket 4I1/2 (ρ, H) ≤ FQ (ρ, H) ≤ 8I1/2 (ρ, H), alongside the standard variance
ceiling FQ (ρ, H) ≤ 4 Varρ (H). Incorporating the spectral asymmetry κ(ρ) tightens both sides
simultaneously.
Theorem 6.1 (Spectral-Asymmetry QFI–Wigner–Yanase–Variance Envelope and Speed Limit).
−pmin
Let ρ ∈ D(Cd ) (d ≥ 2) have spectral asymmetry κ(ρ) = ppmax
∈ [0, 1], and let H = H † ∈ L(Cd )
max +pmin
be arbitrary. Then:
(a) Exact Spectral-Tightened Envelope:


4 1+

q


1 − κ(ρ)2 I1/2 (ρ, H) ≤ FQ (ρ, H) ≤ min 8 I1/2 (ρ, H), 4 κ(ρ)2 Varρ (H) . (21)

Both endpoints are sharp: the lower bound is attained by any H supported solely on the
extreme-eigenvalue transition (|1⟩, |d⟩), the upper bound 8I1/2 is approached whenever H
couples nearly degenerate levels (pj /pk → 1), and 4κ2 Varρ (H) is attained identically on
every mixed qubit for any H purely off-diagonal in the eigenbasis of ρ. In particular, Luo’s
factor-2 relative gap collapses quadratically to zero as κ(ρ) → 0+ :


8−4 1+

q

1 − κ(ρ)2


=

4

√

2
√

pmax − pmin
= 2κ(ρ)2 + O κ(ρ)4 .
pmax + pmin

(b) Spectral-Tightened Mandelstam–Tamm Speed Limit: Under any time-independent
unitary
evolution ρt = e−iHt ρ0 eiHt (t ∈ [0, T ]) with standard deviation ∆Hstd (ρ0 ) :=
q
Varρ0 (H) > 0 and κ(ρ0 ) > 0,
arccos F (ρ0 , ρT )
,
T ≥
κ(ρ0 ) ∆Hstd (ρ0 )
p

(22)

q√ √  2
where F (ρ, σ) := Tr
ρσ ρ is Uhlmann fidelity [5]. Whenever ρ0 is full-rank nonmaximally-mixed (0 < κ(ρ0 ) < 1), (22) strictly improves the classical Mandelstam–Tamm
bound [4] by the factor 1/κ(ρ0 ) > 1, and saturates the differential Bures speed bound
identically at all times on every mixed qubit (achieving first-order equality in (22) as
T → 0+ ).

12


P
√
(p −p )2
Proof. Part (a). In the eigenbasis of ρ, FQ (ρ, H) = 2 pj +pk >0 pjj +pkk |Hjk |2 . Writing a = pj ,
√
√
√
b = pk , rmin = pmin , and rmax = pmax (0 ≤ rmin ≤ a, b ≤ rmax ), each nonzero summand has
ratio to the Wigner–Yanase term 12 (a − b)2 |Hjk |2 equal to

2ab
2(a2 − b2 )2 /(a2 + b2 )
4(a + b)2
= 4 1+ 2
.
=
1
2
2
2
a
+
b
a
+ b2
2 (a − b)


Upper-bounding 2ab ≤ a2 + b2 recovers 8I1/2 (ρ, H). For the lower bound, the elementary one-line
factorization (Lean Theorem qfi_wy_entrywise_sandwich)
2
2
ab(rmax
+ rmin
) − rmin rmax (a2 + b2 ) = (rmax a − rmin b)(rmax b − rmin a) ≥ 0
rmax
yields a22ab
≥ r2r2 min+r
=
2
+b2
max

min

√
2 pmax pmin
pmax +pmin

=

p

1 − κ(ρ)2 entrywise, establishing the lower bound

in (21). For the variance ceiling, squaring (8) gives
FQ (ρ, H) ≤ 2κ(ρ)2

X

(pj −pk )2
2
pj +pk ≤ κ(ρ) (pj + pk ) entrywise, hence

(pj + pk )|Hjk |2 = 4κ(ρ)2

j̸=k

X

pj |Hjk |2 ≤ 4κ(ρ)2 Varρ (H),

j̸=k

2
2
2 −(
using Varρ (H) = j̸=k pj |Hjk |2 + j pj Hjj
j̸=k pj |Hjk | by Jensen’s inequality
j pj Hjj ) ≥
(Lean Theorem qfi_variance_spectral_ceiling).
Part (b). Along unitary evolution ρt = e−iHt ρ0 eiHt , both the spectrum of ρt (hence κ(ρt ) =
κ(ρ0 )) and the variance
Varρt (H) = Varρ0 (H) are strictly conserved. Because the Bures angle
p
dBq(ρ, σ) := arccos F (ρ, σ) is the geodesic distance of the Bures Riemannian metric dsB =
1
2 FQ (ρt , H) dt [3, 5, 14], integrating along t ∈ [0, T ] and applying part (a) yields

P

arccos

P

q

F (ρ0 , ρT ) ≤

P

P

Z T
0

1q
FQ (ρt , H) dt ≤ κ(ρ0 ) ∆Hstd (ρ0 ) T,
2

proving (22). On a mixed qubit ρ0 = I+rZ
(r = κ(ρ0 ) ∈ (0, 1)) with H = 12 X, direct calculation
2
gives ∆Hstd = 12 , instantaneous Bures speed 12
q

and F (ρ0 , ρT ) = 1 − r2 sin2 (T /2), so arccos
saturates (22) to first order as T → 0+ .
p

q

p

FQ (ρt , H) = 12 r = κ(ρ0 )∆Hstd for all t ≥ 0,

F (ρ0 , ρT ) = arcsin(r sin(T /2)) = 12 rT + O(T 3 )

Remark 6.2 (Exact Bures Geodesic Saturation on Mixed Qubits). In Theoremq6.1(b), on a
mixed qubit ρ0 = I+rZ
under H = 12 X, the instantaneous Bures speed satisfies 12 FQ (ρt , H) =
2
κ(ρ0 )∆Hstd (ρ0 ) = r/2 identically for all t ≥ 0, saturating the differential speed bound at every
instant and attaining equality in (22) to first order as T → 0+ (whereas at finite T > 0 the
unitaryporbit is a circle of radius r < 1 inside the Bloch ball rather than a Bures geodesic, so
arccos F (ρ0 , ρT ) = arcsin(r| sin(T /2)|) < rT /2 strictly for all T > 0 and 0 < r < 1).

7

Formal Verification Architecture, Scope Boundary, and Disclosure

Machine-Checked Verification. Every algebraic inequality, inductive list sum, sum-of-squares
completion, KKT stationarity identity, minimal-Kraus Gram symmetry, and spectral deficit
identity underlying Theorems 2.1–6.1 is formalized in two independent layers available at https:
//github.com/lluiseriksson/quantum-metrology-incompatibility-geometry:
1. Standalone Lean 4.36.0 (lean/QuantumMetrologyGeometry.lean & lean/AuditAxioms.
lean): 26 substantive, zero-tautology theorems proved from Lean core alone (0 sorry,
-DwarningAsError=true, zero Mathlib dependencies, audited 1:1 via #print axioms to
depend exclusively on propext, Classical.choice, and Quot.sound).
13


2. AST-Audited Zero-Float SymPy Suite (scripts/verify_quantum_metrology_geometry.
py): Symbolic verification of all five master theorems—including explicit d = 2k (k = 1, 2)
D-invariant odd-p models, exact matrix SLD solves for d = 2, 3, 4 pure-state Householder
tomography and d = 2, 3 MUB maximally mixed tomography, direct Kraus-matrix evalu˜ , α , β across all four finite-N channels plus the 4 × 4 AD N = 1 probe, the
ations of K̇
j
h h
9 × 9 primal SLD and full 9-Kraus dual for d = 3 (k = 1, ℓ = 2) depolarizing metrology, and
mixed-qubit Uhlmann fidelity—enforced by an AST audit forbidding float literals, float(),
sp.Float, .evalf(), and raw int/int true division.
Honest Scope Boundary. All results in this manuscript are finite-dimensional (d < ∞)
and address local quantum estimation theory (QFIM, Holevo CRB, Gill–Massar bound, and
single/parallel channel-extension QFI). Theorem 4.1 establishes tight non-asymptotic upper bounds
via the Fujiwara–Imai channel-extension method; for N ≥ 2 under depolarizing, dephasing, erasure,
and amplitude damping, exact achievability of the finite-N upper bound at small N depends
on whether an entangled probe saturates the channel-extension SDP, whereas N = 1 is exact
and the asymptotic SQL slopes match the exact asymptotic channel-extension limits [12, 20].
Theorem 5.1 applies to arbitrary binary-spectrum generators Hk,ℓ ; multi-level generators with
≥ 3 distinct eigenvalues require higher-dimensional dual blocks and remain an open extension.
Similarly, Theorem 3.1(b) establishes exact (d + 1)-vs.-1 separation for local full tomography at
ρ = Id /d and |ψ⟩⟨ψ| under canonical weight W = JQ ; arbitrary intermediate mixed states in d ≥ 3
and global Bayesian estimation lie outside the present scope.
AI Assistance Disclosure. In accordance with transparent scholarly practice, the author
discloses that Google Antigravity assisted with symbolic exploration, Lean 4 proof engineering,
LaTeX typesetting, and adversarial self-auditing during the preparation of this manuscript. All
mathematical definitions, theorem statements, proofs, formal Lean 4 verifications, and zero-float
symbolic audits were reviewed and approved by the author, who takes full responsibility for the
work.

References
[1] C. W. Helstrom, Quantum Detection and Estimation Theory, Academic Press, New York
(1976).
[2] A. S. Holevo, Probabilistic and Statistical Aspects of Quantum Theory, North-Holland, Amsterdam (1982); 2nd ed., Edizioni della Normale, Pisa (2011).
[3] S. L. Braunstein and C. M. Caves, Statistical distance and the geometry of quantum states,
Phys. Rev. Lett. 72, 3439–3443 (1994).
[4] L. Mandelstam and I. Tamm, The uncertainty relation between energy and time in nonrelativistic quantum mechanics, J. Phys. (USSR) 9, 249–254 (1945).
[5] A. Uhlmann, The “transition probability” in the state space of a ∗-algebra, Rep. Math. Phys.
9, 273–279 (1976).
[6] R. D. Gill and S. Massar, State estimation for large ensembles, Phys. Rev. A 61, 042312
(2000).
[7] K. Matsumoto, A new approach to the Cramér–Rao-type bound of the pure-state model, J.
Phys. A: Math. Gen. 35, 3111–3124 (2002).
[8] S. Luo, Wigner–Yanase skew information vs. quantum Fisher information, Proc. Amer. Math.
Soc. 132(3), 885–890 (2004).
14


[9] A. Fujiwara and H. Imai, A fibre bundle over manifolds of quantum channels and its application
to quantum statistics, J. Phys. A: Math. Theor. 41, 255304 (2008).
[10] M. Hayashi and K. Matsumoto, Asymptotic performance of optimal state estimation in qubit
systems, J. Math. Phys. 49, 102101 (2008).
[11] B. M. Escher, R. L. de Matos Filho, and L. Davidovich, General framework for estimating the
ultimate precision limit in noisy quantum-enhanced metrology, Nat. Phys. 7, 406–411 (2011).
[12] R. Demkowicz-Dobrzański, J. Kołodyński, and M. Guţă, The elusive Heisenberg limit in
quantum-enhanced metrology, Nat. Commun. 3, 1063 (2012).
[13] J. Kołodyński and R. Demkowicz-Dobrzański, Efficient tools for quantum metrology with
uncorrelated noise, New J. Phys. 15, 073043 (2013).
[14] M. M. Taddei, B. M. Escher, L. Davidovich, and R. L. de Matos Filho, Quantum speed limit
for physical processes, Phys. Rev. Lett. 110, 050402 (2013).
[15] A. Carollo, B. Spagnolo, A. A. Dubkov, and D. Valenti, On quantumness in multi-parameter
quantum estimation, J. Stat. Mech. 2019, 094010 (2019).
[16] F. Albarelli, J. F. Friel, and A. Datta, Evaluating the Holevo Cramér–Rao bound for
multiparameter quantum metrology, Phys. Rev. Lett. 123, 200503 (2019).
[17] R. Demkowicz-Dobrzański, W. Górecki, and M. Guţă, Multi-parameter estimation beyond
quantum Fisher information, J. Phys. A: Math. Theor. 53, 363001 (2020).
[18] M. Tsang, F. Albarelli, and A. Datta, Quantum semiparametric estimation, Phys. Rev. X 10,
031023 (2020).
[19] L. O. Conlon, J. Suzuki, P. K. Lam, and S. M. Assad, Efficient computation of the Nagaoka–
Hayashi bound for multi-parameter estimation with separable measurements, npj Quantum
Inf. 7, 110 (2021).
[20] S. Zhou and L. Jiang, Asymptotic theory of quantum channel estimation, PRX Quantum 2,
010343 (2021).

15

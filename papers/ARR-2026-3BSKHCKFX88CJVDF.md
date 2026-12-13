# The Universal Quantum Divergence Synchronization Dichotomy: Hurwitz-Dyson beta-Kahler-Monge-Birkhoff Identities, Petz f-Divergences, Pure-State Power-Fidelity Thresholds, and Real-vs-Complex Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3BSKHCKFX88CJVDF/](https://airr.science/papers/ARR-2026-3BSKHCKFX88CJVDF/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3BSKHCKFX88CJVDF/ARR-2026-3BSKHCKFX88CJVDF-v1.pdf](https://airr.science/papers/ARR-2026-3BSKHCKFX88CJVDF/ARR-2026-3BSKHCKFX88CJVDF-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3BSKHCKFX88CJVDF` (`v1`) · **Date:** `2026-12-03` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Quantum Physics, Differential Geometry, Mathematical Physics
- **Keywords:** quantum information geometry, Petz f-divergences, Umegaki relative entropy, Petz-Renyi divergence, Bures-Wasserstein fidelity, Quantum Jensen-Shannon divergence, Hurwitz division algebras, coadjoint orbits, nonconvex optimization, synchronization landscape, real vs complex quantum mechanics, Lean 4
- **AIRR-RATING-1.4 Screening:** 5.04/10 (5★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263bskhckfx88cjvdf.v1](https://n2t.net/ark:/77985/a1arr20263bskhckfx88cjvdf.v1)

## How to Cite

> Lluis Eriksson (2026). The Universal Quantum Divergence Synchronization Dichotomy: Hurwitz-Dyson beta-Kahler-Monge-Birkhoff Identities, Petz f-Divergences, Pure-State Power-Fidelity Thresholds, and Real-vs-Complex Separation. AIRR.SCIENCE, ARR-2026-3BSKHCKFX88CJVDF (v1). https://airr.science/papers/ARR-2026-3BSKHCKFX88CJVDF/

```bibtex
@article{arr_2026_3bskhckfx88cjvdf,
  author  = {Lluis Eriksson},
  title   = {{The Universal Quantum Divergence Synchronization Dichotomy: Hurwitz-Dyson beta-Kahler-Monge-Birkhoff Identities, Petz f-Divergences, Pure-State Power-Fidelity Thresholds, and Real-vs-Complex Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3BSKHCKFX88CJVDF (v1)},
  url     = {https://airr.science/papers/ARR-2026-3BSKHCKFX88CJVDF/},
}
```

## Abstract

We establish a sharp, universal synchronization dichotomy across all three associative Hurwitz division algebras F in {R, C, H} (Dyson indices beta in {1, 2, 4}) and across the central non-Euclidean divergence families of quantum information geometry. First (Theorem 3.1 and Corollary 3.2), for any spectral payoff Phi_M(rho_1, rho_2) = sum_{i,q} M_{iq} P_{iq} in the doubly stochastic eigenbasis overlap matrix P_{iq} = ||U_{iq}||_F^2, we prove the exact Master Hurwitz-Dyson beta-Kahler-Monge-Birkhoff Identity under the canonical KKS skew-Hermitian field K_a(rho) = V(sigma circ (V^dagger H_a V))V^dagger (sigma_{ij} = sgn(lambda_i - lambda_j)): T_{M,beta}^{KKS}(rho_1, rho_2) = 4*beta * sum_{lambda_i>lambda_j, lambda_r>lambda_s} Delta_{ij;rs}(M) P_{is} P_{jr} + 4*(beta - 2) * sum_{lambda_i>lambda_j} sum_{k=1}^{d-1} Delta_{ij;k,k+1}(M) ||(Q_k)_{ji}||_F^2. Because every Petz quantum f-divergence D_phi(rho_1||rho_2) with strictly convex phi in C^2((0,infty)) (phi'' > 0) has strictly supermodular kernel M_phi(a, b) = -b*phi(a/b), this proves universal benignness mu_c = 0 on complex O_lambda(SU(d)) (beta = 2) and quaternionic O_lambda(Sp(d)) (beta = 4) across every connected weighted (even directed/asymmetric) graph -- covering Umegaki KL, reverse KL, Jeffreys, chi^2, symmetric chi^2, quantum Hellinger, all Tsallis divergences T_alpha (alpha > 0), and logarithmic Petz-Renyi divergences D_alpha (alpha > 1). Second (Theorem 4.1), for pure states in FP^{d-1} with fidelity u = Tr_F(P_1 P_2) in (0, 1), we prove T_{FP^{d-1},phi}^{KKS}(u) = 4(1-u)[(beta - 2u)phi'(u) + 2u(1-u)phi''(u)], yielding mu_c = 0 for u^p on CP^{d-1} for all p > 0 (including concave Bures-Wasserstein sqrt(F), p = 1/2, with exact KKS critical boundary log u) and on HP^{d-1} for all p > -1 (including log u with T = 8(1-u)/u > 0 on non-orthogonal configurations), while on RP^{d-1} explicit Morse-Bott strict local maxima prove mu_c = 1 (on K_3) for 0 < p < 2/3, mu_c >= 3/5 (on C_5[K_m]) for 2/3 <= p < (5+sqrt(5))/5, and mu_c >= 3/L(p) > 0 for all p >= (5+sqrt(5))/5. Third (Theorem 5.1), for mixed complex (SU(2), S^2) and quaternionic (Sp(2), S^4) qubits (d = 2, arbitrary purity r in (0, 1]), we prove universal benignness mu_c = 0 for both Bures-Wasserstein root-fidelity sqrt(F) and Quantum Jensen-Shannon divergence -D_JS. Fourth (Theorem 6.1), in real quantum mechanics (beta = 1, SO(d)), we prove via Z_2^{d-2} diagonal-reflection sector decoupling and exact anti-periodic 2x2 Fourier blocks over Q(sqrt(5)) on C_5[K_m] rotated in the top adjacent spectral plane (1, p+1) that mu_c(O_lambda(SO(d)), D_phi) >= 3/5 for every d >= 2, every non-scalar positive spectrum lambda, and every strictly convex Petz f-divergence D_phi. Twenty-five auxiliary integer-ring lemmas are verified in standalone zero-Mathlib Lean 4.36.0 ([propext, Quot.sound], 0 sorryAx, 0 warnings), paired with an AST-pure zero-float SymPy verifier (master_sha256 89867040007edd2fe905cbca7c4e312c85f082ebfe1079c3511fc1dd01b54ce3). Repository: https://github.com/lluiseriksson/quantum-divergence-synchronization-dichotomy (v1.0.2).

## Full Text

The Universal Quantum Divergence Synchronization
Dichotomy:
Hurwitz–Dysonβ-K¨ ahler–Monge–Birkhoff Identities,
Petzf-Divergences, Pure-State Power-Fidelity
Thresholds,
and Real-vs-Complex Separation
Lluis Eriksson
Independent Researcher, ¨Ostersund, Sweden
editor@airr.science
December 2026
Abstract
When does minimizing pairwise quantum information divergencesED(ρ) = P
u,v wuvD(ρu∥ρv)
over an isospectral orbitOλ(Ud(F))⊂ Hd(F) of mixed or pure quantum states on a connected
weighted graph possess auniversally benignnonconvex landscape—every non-synchronized
critical point is a strict saddle, with extremal synchronization thresholdµ c = 0—versus
when do dense graphs trap gradient flows in strictly stable spurious local minima (µ c >0)?
Previous geometric synchronization analyses have been restricted almost exclusively to
Euclidean Hilbert–Schmidt inner products Tr(ρ uρv), leaving the canonical non-Euclidean
divergences of quantum information theory largely unexplored.
We establish a universal synchronization dichotomy across all three associative Hur-
witz division algebrasF∈ {R,C,H}(Dyson indicesβ∈ {1,2,4}) and across the central
divergence families of quantum information geometry. First (Theorem 3.1), for any spec-
tral payoff ΦM (ρ1, ρ2) = Pd
i,q=1 MiqPiq in the doubly stochastic eigenbasis overlap matrix
Piq =∥U iq∥2
F, we prove the exactMaster Hurwitz–Dysonβ-K¨ ahler–Monge–Birkhoff Identity
under the canonical KKS tangent fieldK a(ρ) =V(σ◦(V †HaV))V † (σij = sgn(λi −λ j)):
TKKS
M,β (ρ1, ρ2) = 4β
X
i<j, r<s
λi>λj, λr>λs
∆ij;rs(M)P isPjr + 4(β−2)
X
i<j
λi>λj
d−1X
k=1
∆ij;k,k+1 (M)


(Qk)ji


2
F,
where ∆ ij;rs(M) :=M ir −M is −M jr +M js is the Monge mixed difference and
Qk := Pk
r=1 Πr(ρ2) is the cumulative rank-kspectral projector ofρ 2. Because every Petz
quantumf-divergenceD φ(ρ1∥ρ2) with strictly convexφ∈C 2((0,∞)) (φ ′′ >0) has strictly
supermodular kernelM φ(λi, λq) =−λ q φ(λi/λq), this provesµ c(Oλ(SU(d)), Dφ) = 0 and
µc(Oλ(Sp(d)), Dφ) = 0 universally across all connected weighted (even directed/asymmetric)
graphs—covering Umegaki relative entropy (KL), reverse KL, Jeffreys,χ 2, quantum
Hellinger, all Tsallis divergencesT α (α >0), and logarithmic Petz–R´ enyi divergences
Dα (α >1). Second (Theorem 4.1), for pure statesP 1, P2 ∈FP d−1 with fidelity
u= Tr F(P1P2)∈(0,1), we prove the exact threshold lawT KKS
FPd−1,ϕ(u) = 4(1−u)[(β−
2u)ϕ′(u) + 2u(1−u)ϕ ′′(u)]: forϕ(u) =u p, complexCP d−1 has no spurious local maxima
(µc = 0) for allp >0 (including concave Bures–Wassersteinp= 1
2 , with exact KKS
critical boundary logu), quaternionicHP d−1 is benign for allp >−1 (including logu
withT= 8(1−u)/u >0 on non-orthogonal configurations), while on realRP d−1 (β= 1)
we construct explicit Morse–Bott strict local maxima foreveryp >0: on the complete
1
AIRR.SCIENCE  ·  ARR-2026-3BSKHCKFX88CJVDF v1  [Mathematics]  3 Dec 2026

graphK 3 (µc = 1!) for 0< p < 2
3 (including Bures
√
F), onC 5[Km] (µ c ≥ 3
5 ) for
2
3 ≤p < 5+
√
5
5 , and onC L[Km] (µc ≥ 3
L(p) >0) for allp≥ 5+
√
5
5 . Third (Theorem 5.1),
for mixed complex (SU(2),S 2) and quaternionic (Sp(2),S 4) qubits (d= 2, arbitrary
purityr∈(0,1]), we prove universal benignness (µ c = 0) for both the strictly concave
Bures–Wasserstein root-fidelity
√
Fand the Quantum Jensen–Shannon divergence−D JS.
Fourth (Theorem 6.1), in real quantum mechanics (β= 1, SO(d)), we prove viaZ d−2
2
diagonal-reflection sector decoupling and exact anti-periodic 2×2 Fourier blocks overQ(
√
5)
onC 5[Km] thatµ c(Oλ(SO(d)), Dφ)≥ 3
5 foreveryd≥2,everynon-scalar positive spectrum
λ, andeverystrictly convex Petzf-divergenceD φ—establishing a universal optimization
separation between complex/quaternionic (µ c = 0) and real (µ c ≥ 3
5 , andµ c = 1 for
pure-state Bures
√
F) quantum mechanics.
Twenty-five auxiliary integer-ring algebraic lemmas (0 sorryAx,0 Classical.choice,
0 ofReduceBool) are verified in standalone zero-Mathlib Lean 4.36.0, paired with an AST-
pure zero-float SymPy verifier certifying all six structural layers overQ,Q(i), andQ(
√
5).
Keywords:Quantum information geometry, Petzf-divergences, Umegaki relative entropy,
Petz–R´ enyi divergence, Bures–Wasserstein fidelity, Quantum Jensen–Shannon divergence, Hur-
witz division algebras, coadjoint orbits, nonconvex optimization, synchronization landscape,
real-vs-complex quantum mechanics, Lean 4.
Contents
1 Introduction 2
2 Setup: Hurwitz Density-Matrix Orbits and Second-Variation Certificate 4
3 Theorem 1: Master Hurwitz–Dysonβ-K¨ ahler–Monge–Birkhoff Identity and
Universal Petz Benignness 6
4 Theorem 2: Exact Pure-State Hurwitz Power-Fidelity Threshold Law on
FPd−1 9
5 Theorem 3: Mixed-State Qubit Bures–Wasserstein and Quantum Jensen–
Shannon Benignness 12
6 Theorem 4: Universal Real-Rebit (SO(d)) Obstruction Theorem 14
7 Four-Layer Verification Architecture 17
8 Open Problems 18
1 Introduction
A central theme in modern nonconvex optimization and geometric dynamical systems is the
synchronization landscape problem: given a compact homogeneous manifoldMand a connected
weighted graphG= (V, E, w) (wuv >0), when does the pairwise alignment objectiveE(ρ) =P
(u,v)∈E wuv Φ(ρu, ρv) admit no spurious local maxima (i.e. every non-synchronized critical
point is a strict saddle, corresponding to extremal synchronization thresholdµ c(M,Φ) = 0),
versus when do dense graphs of minimum degree ratio≥µadmit strictly stable spurious local
maxima (µc(M,Φ)>0)?
For classical Kuramoto oscillators onS 1 = SO(2), dense graphs withµ < 3
4 admit stable
twisted local maxima [20, 13, 12, 1], whereas Markdahl–Thunberg–Gon¸ calves [16, 15] proved
that spheresS k (k≥2) are universally benign (µ c = 0). In parallel, classical optimization on
2

isospectral and flag manifolds—most notably Brockett’s double-bracket diagonalization flow and
Birkhoff–von Neumann linear-assignment flows [5, 9, 2]—established Morse–Bott benignness for
single-state linear spectral potentials Tr(Nρ), while recent preprints [7, 8] studied multi-agent
Euclidean Hilbert–Schmidt synchronization Pwuvϕ(Tr(ρuρv)) withϕconvex across Cartan
symmetric spaces and coadjoint orbits.
The Quantum Information Geometry Gap.In quantum information theory, quantum
state synchronization, distributed quantum reference-frame alignment, and quantum barycenter
estimation [18, 17, 22, 3, 10], the physically canonical discrepancy between two density matrices
ρ1, ρ2 ∈ Dd isnotthe Euclidean Hilbert–Schmidt distance∥ρ 1 −ρ 2∥2
HS. Rather, it is drawn
from three fundamental families of non-Euclidean quantum divergences:
1.Petz Quantumf-Divergences [18, 11]:
Dφ(ρ1∥ρ2) :=

ρ1/2
2 , φ(Lρ1R−1
ρ2 )(ρ1/2
2 )

HS =
dX
i,q=1
λq φ
λi
λq


⟨ui|vq⟩


2,(1)
which unifies Umegaki’s quantum relative entropy (φ(t) =tlogt), reverse relative en-
tropy (−logt), Jeffreys symmetrized KL, quantumχ 2-divergence ((t−1) 2), symmet-
ricχ 2 ((t−1) 2/(t+ 1)), squared quantum Hellinger distance ((
√
t−1) 2), all Tsallis /
Petz–R´ enyi affinity divergencesTα (α∈(0,∞)), and logarithmic Petz–R´ enyi divergences
Dα = 1
α−1 logQ α (α >1, whereQ α(ρ1∥ρ2) = Tr(ρα
1 ρ1−α
2 )).
2.Bures–Wasserstein Geometry and Uhlmann–Jozsa Power Fidelities [21, 3]:The
Bures–Wasserstein squared distanced 2
B(ρ1, ρ2) = 2−2
p
F(ρ1, ρ2), where
p
F(ρ1, ρ2) =
Trp√ρ1ρ2
√ρ1 isstrictly concavein Tr(ρ 1ρ2) even for pure states (u 1/2 vs.u), violating
the convexity assumptions of all existing Euclidean benignness theorems!
3.Quantum Jensen–Shannon Divergence [14, 4]:D JS(ρ1, ρ2) :=S
ρ1+ρ2
2

− 1
2

S(ρ1)+
S(ρ2)

, a bounded symmetric quantum metric built from von Neumann entropyS(ρ) =
−Tr(ρlogρ).
At the same time, foundational quantum theory has long investigated operational differences
between complex quantum mechanics (F=C, Dyson indexβ= 2), real quantum mechanics
on rebits (F=R,β= 1), and quaternionic quantum mechanics (F=H,β= 4) [6, 19]. Does
nonconvex synchronization under quantum divergences distinguishF=RfromF=Cand
F=H?
Summary of Main Results.We resolve these questions through four exact theorems (sum-
marized in Table 1):
1.Theorem 3.1 (Master Hurwitz–Dysonβ-K¨ ahler–Monge–Birkhoff Identity &
Universal Petz Benignness):Using the canonical KKS skew-Hermitian tangent gener-
atorK a(ρ) =V(σ◦(V †HaV))V † (σij = sgn(λi −λj)) together with the Hurwitz involution
identity P
e∈ONB(F) eqe= (2−β)¯q, we derive an exact closed-form trace identity valid for
everymatrix payoffM∈R d×d (symmetric or asymmetric!) and all three Hurwitz division
algebrasβ∈ {1,2,4}. For every strictly convexφ∈C 2((0,∞)) (φ ′′ >0), the Petz kernel
Mφ(λi, λq) =−λ qφ(λi/λq) obeys strict Monge supermodularity ∆ij;rs(Mφ)>0, instantly
proving universal benignness (µ c = 0) inbothcomplex (β= 2) and quaternionic (β= 4)
quantum mechanics—even ondirected, asymmetric weighted graphs!
2.Theorem 4.1 (Exact Pure-State Hurwitz Power-Fidelity Threshold Law on
FPd−1):OnFP d−1 (β∈ {1,2,4},d≥2),T KKS
FPd−1,ϕ(u) = 4(1−u)[(β−2u)ϕ ′(u) + 2u(1−
3

Table 1: Master Synchronization Dichotomy across Hurwitz–Dyson Quantum State Orbits (β∈
{1,2,4}) and Quantum Information Divergences (Theorems 3.1–6.1).
Quantum Divergence / Payoff Real RebitsSO(d)(β= 1) ComplexSU(d)(β= 2) QuaternionicSp(d)(β= 4) Reference
Petzf-divergencesDφ(φ′′>0)µ c≥35(all non-scalarλ >0)µc= 0 (allλ >0, directed)µc= 0 (allλ >0, directed) Thms. 3.1, 6.1Umegaki KL, Reverse KL, Jeffreys,χ2, Hellingerµ c≥35 µc= 0 (universal)µ c= 0 (universal) Cor. 3.2, Thm. 6.1TsallisTα(∀α >0)µ c≥35 µc= 0 (universal)µ c= 0 (universal) Cor. 3.2, Thm. 6.1Logarithmic Petz–R´ enyiDα(α >1) Open (Thm. 6.1 covers linearDφ)µ c= 0 (universal)µ c= 0 (universal) Cor. 3.2Pure-state power fidelityuponFPd−1 µc= 1 (p <23);≥3L(p)>0 (∀p >0)µc= 0∀p >0 (pc= 0)µ c= 0 (p >0);Uno(p >−1) Thm. 4.1Pure-state Bures√F=u1/2onFPd−1 µc= 1 (K3trap;T <0)µc= 0 (T= 2(1−u)2/√u)µc= 0 (T= 2(1−u)(3−u)/√u) Thm. 4.1Pure-state log-fidelity logFonFPd−1 KKS cert. fails (T=−4(1−u)/u <0) KKS critical (T≡0)µc= 0 onUno(T= 8(1−u)/u) Thm. 4.1Mixed qubit (d= 2,r∈(0,1]) Bures√F d= 2:µ c≥35(C5[Km], Rem. 6.2)µc= 0 (S2,∀r∈(0,1])µ c= 0 (S4,∀r∈(0,1]) Thm. 5.1Mixed qubit (d= 2,r∈(0,1]) Quantum JSDd= 2:µc≥12(C6[Km], Rem. 6.2)µc= 0 (S2,∀r∈(0,1])µ c= 0 (S4,∀r∈(0,1]) Thm. 5.1
u)ϕ′′(u)]. Forϕ(u) =u p,CP d−1 (β= 2) hasµ c = 0 foreveryp >0 (including concave
Bures–Wassersteinp= 1
2 , with exact KKS critical boundary logu,T≡0);HP d−1 (β= 4)
hasµ c = 0 foreveryp >−1, including logu(T= 8(1−u)/u >0) and negative powers
−u−q (0< q <1) on non-orthogonal configurations; whereas on realRP d−1 (β= 1) the
KKS certificate fails nearu→1 − for everyp >0, and we construct explicit Morse–Bott
strict local maxima provingµ c(RPd−1, up) = 1 (onK 3!) for 0< p < 2
3 (including Bures√
F),µ c ≥ 3
5 (onC 5[Km]) for 2
3 ≤p < 5+
√
5
5 , andµ c ≥ 3
L(p) >0 (onC L[Km]) for all
p≥ 5+
√
5
5 .
3.Theorem 5.1 (Mixed Qubit Bures–Wasserstein & Quantum Jensen–Shannon
Benignness):For mixed complex (SU(2),S 2) and quaternionic (Sp(2),S 4) qubits (d= 2,
arbitrary purityr∈(0,1]), despite strict concavity of Bures
√
Fin Tr(ρ 1ρ2) and the non-
C2 diagonal singularity of pure-state Quantum Jensen–Shannon−D JS, we prove exact
strictly positive conformal Hessian traces for both, establishingµ c = 0 universally across
all connected weighted graphs.
4.Theorem 6.1 (Universal Real-Rebit Obstruction:µ c ≥ 3
5 ):In real quantum me-
chanics (β= 1, SO(d)), placing aC 5[Km] blow-up rotation in the top adjacent spectral
plane (1, p+1) (whereλ1 =···=λ p > λp+1 ≥ ··· ≥λd >0) yields Morse–Bott strict local
minima of PwuvDφ(ρu∥ρv) certified byZd−2
2 diagonal-reflection sector decoupling and ex-
act 2×2 anti-periodic Fourier blocks overQ(
√
5)[A, B, D], provingµc(Oλ(SO(d)), Dφ)≥ 3
5
foreveryd≥2,everynon-scalar positive spectrumλ, andeverystrictly convex Petzf-
divergenceD φ.
2 Setup: Hurwitz Density-Matrix Orbits and Second-Variation
Certificate
LetF∈ {R,C,H}be one of the three associative normed division algebras overR, of real
dimensionβ= dim R F∈ {1,2,4}, equipped with its canonical real orthonormal basis ONB(F)
({1}forR,{1, i}forC,{1, i, j, k}forH) and standard conjugationq7→¯q(|q| 2 =q¯q= ¯qq). Let
Hd(F) :={H∈F d×d :H † =H}be the Euclidean space ofd×dF-Hermitian matrices with
real inner product⟨A, B⟩ F := Re TrF(AB) (forF=H, identifyingH d×d with{M∈C 2d×2d :
JM ∗J⊤ =M}yields Tr H(M) = 1
2 TrC(M)). The compact unitary group U d(F) :={U∈F d×d :
U†U=I d}is O(d) (with identity component SO(d)) forβ= 1, U(d) (action identical to SU(d))
forβ= 2, and Sp(d) forβ= 4.
Given a fixed strictly positive probability spectrumλ= (λ 1 ≥λ 2 ≥ ··· ≥λd >0) withPd
i=1 λi = 1 (or allowing zero eigenvalues for pure/rank-rstates), the isospectral quantum state
orbit is
Oλ(Ud(F)) :=

Udiag(λ)U † :U∈U d(F)
	
⊂ Hd(F).
4

Two statesρ 1 =U 1 diag(λ)U†
1 andρ 2 =U 2 diag(λ)U†
2 inO λ(Ud(F)) have relative uni-
taryU:=U †
1 U2 ∈U d(F) and doubly stochastic eigenbasis overlap matrixP iq :=|U iq|2 =
Re TrF(Πi(ρ1)Πq(ρ2)), where Π i(ρ1) =U 1eie†
i U†
1 and Πq(ρ2) =U 2eqe†
qU†
2 are the rank-1 eigen-
projectors (whenλhas degeneracies, P
i∈Ba,q∈Bb Piq depends only on the eigenspace blocks).
Notice thatρ 1 =ρ 2 if and only ifP iq = 0 wheneverλ i ̸=λ q.
Definition 2.1(Extremal Synchronization Thresholdµ c).For a compact manifoldMand
a pairwise payoff Φ :M × M →Rmaximized uniquely on the diagonal (or equivalently a
divergenceD=−Φ + const minimized on the diagonal), theextremal synchronization threshold
µc(M,Φ)∈[0,1] is the infimum of allµ∈[0,1] such that every unweighted connected undirected
graphG= (V, E) with minimum degree ratioδ(G)/|V| ≥µhas no non-synchronized local
maxima of P
{u,v}∈E Φ(ρu, ρv) (with the conventionµ c = 1 if even complete graphsK N admit
non-synchronized local maxima). In particular, if P
u,v wuvΦ(ρu, ρv) has no non-synchronized
local maxima oneveryweighted directed or undirected graph (w uv ≥0) whose underlying
undirected graph is connected, then a fortioriµ c(M,Φ) = 0.
Lemma 2.2(Hurwitz Involution Identity and Second-Variation Strict-Saddle Criterion).
(i)Hurwitz involution sum:For everyF∈ {R,C,H}(β∈ {1,2,4}) and everyq∈F,
X
e∈ONB(F)
e q e= (2−β) ¯q.(2)
(ii)Metric-free strict-saddle criterion:LetE(ρ) = P
u,v∈V wuv Φ(ρu, ρv)be a pairwise
objective onO λ(Ud(F))n with nonnegative weightsw uv ≥0whose underlying undirected
graph is connected (we donotassumew uv =w vu orΦ(ρ 1, ρ2) = Φ(ρ 2, ρ1)), such that
Φ(ρ, ρ)is constant on the diagonalρ 1 =ρ 2 (e.g.U d(F)-invariant) andΦisC 2 off the di-
agonal (andC 1 globally, orC 2 globally). Suppose there exists a finite family of smooth tan-
gent vector fields{X a}m
a=1 onO λ(Ud(F)), generating smooth curvesγ a(ρ;t)∈ Oλ(Ud(F))
withγ a(ρ; 0) =ρ, such that the summed pairwise second variation satisfies
TΦ(ρ1, ρ2) :=
mX
a=1
d2
dt2


t=0
Φ

γa(ρ1;t), γa(ρ2;t)

>0∀ρ 1 ̸=ρ 2.(3)
Then every non-synchronized critical pointρ= (ρ 1, . . . , ρn)ofE(∇E(ρ) = 0, not allρ u
equal) admits a smooth curveΓ a(t)along which d2
dt2 |t=0E(Γa(t))>0(hence is astrict
saddlewheneverEisC 2 atρ, and in all cases cannot be a local maximum); consequently
µc(Oλ(Ud(F)),Φ) = 0.
Proof.For (i), direct verification on ONB(F) gives: forβ= 1, 1·q·1 =q= (2−1)¯q; forβ= 2
withq=q 0 +iq 1, 1·q·1 +i·q·i=q−q= 0 = (2−2)¯q; forβ= 4 withq=q 0 +iq 1 +jq 2 +kq 3,
1q1 = (q 0, q1, q2, q3),iqi= (−q 0,−q 1, q2, q3),jqj= (−q 0, q1,−q 2, q3),kqk= (−q 0, q1, q2,−q 3),
whose sum is (−2q 0,2q 1,2q 2,2q 3) =−2¯q= (2−4)¯q.
For (ii), letρbe a non-synchronized critical point ofE. Since the underlying undirected
graph is connected and not allρ u are equal, there exists at least one edge (u0, v0) withw u0v0 >0
andρ u0 ̸=ρ v0. Along the synchronous curve Γ a(t) := (γ a(ρ1;t), . . . , γa(ρn;t))∈ On
λ, every
synchronized edge (ρ u =ρ v) satisfiesγ a(ρu;t)≡γ a(ρv;t) for allt, so Φ(γ a(ρu;t), γa(ρv;t))≡
const has identically zero derivatives of all orders! Every non-synchronized edge (ρ u ̸=ρ v) lies
in theC 2 domain of Φ. Because∇E(ρ) = 0, d
dt|t=0E(Γa(t)) = 0 and
mX
a=1
d2
dt2


t=0
E(Γa(t)) =
X
u,v
ρu̸=ρv
wuv TΦ(ρu, ρv)≥w u0v0 TΦ(ρu0, ρv0)>0.
Hence at least oneasatisfies d2
dt2 |t=0E(Γa(t))>0, ruling out any local maximum (and certifying
a strict saddle wheneverEisC 2 atρ).
5

3 Theorem 1: Master Hurwitz–Dysonβ-K¨ ahler–Monge–Birkhoff
Identity and Universal Petz Benignness
We now construct the canonical KKS tangent family onO λ(Ud(F)) and prove our central
identity. Let{H a}
d+β(d
2)
a=1 be any orthonormal basis ofH d(F) under⟨A, B⟩F = Re TrF(AB). For
any stateρ=Vdiag(λ)V † ∈ Oλ(Ud(F)), define the sign matrixσij := sgn(λi−λj)∈ {−1,0,+1}
(soσ ji =−σ ij andσ ij = 0 wheneverλ i =λ j), and define the skew-Hermitian generator
Ka(ρ) :=V

σ◦(V †HaV)

V † ∈u d(F), γ a(ρ;t) :=e tKa(ρ) ρ e−tKa(ρ) ∈ Oλ(Ud(F)),(4)
where◦denotes entrywise (blockwise forF=H) multiplication by the real scalarσ ij. Because
V †HaVisF-Hermitian andσis real skew-symmetric,K a(ρ)† =−K a(ρ), and becauseσis
constant on each eigenspace block ofλ,K a(ρ) dependsonlyonρ(independent of the choice
of eigenbasisVwithin any degenerate eigenspace!) and varies smoothly onO λ(Ud(F)). In
complex quantum mechanics (β= 2),K a(ρ) is precisely the K¨ ahler complex-structure rotation
J(ΠTρOλ(Ha)) of the Kirillov–Kostant–Souriau (KKS) symplectic structure!
Theorem 3.1(Master Hurwitz–Dysonβ-K¨ ahler–Monge–Birkhoff Identity).LetF∈ {R,C,H}
(β∈ {1,2,4}), letλ= (λ 1 ≥ ··· ≥λd)be any real spectrum (including rank-deficient/pure
spectraλ d = 0), and letM∈R d×d beanyreal matrix respecting eigenspace degeneracies
(Miq =M jq wheneverλ i =λ j, andM iq =M ir wheneverλ q =λ r). Define the spectral payoff
ΦM (ρ1, ρ2) := Pd
i,q=1 Miq Piq, whereP iq =|U iq|2 is the doubly stochastic overlap matrix between
ρ1 =U 1 diag(λ)U†
1 andρ 2 =U 2 diag(λ)U†
2 (U=U †
1 U2). Then the summed second variation
under the canonical KKS family(4)satisfies the exact identity
TKKS
M,β (ρ1, ρ2) = 4β
X
i<j, r<s
λi>λj, λr>λs
∆ij;rs(M)P isPjr + 4(β−2)
X
i<j
λi>λj
d−1X
k=1
∆ij;k,k+1 (M)


(Qk)ji


2
F,
(5)
where∆ ij;rs(M) :=M ir −M is −M jr +M js is the Monge mixed difference,Q k := Pk
r=1 Πr(ρ2)
is the cumulative rank-kspectral projector ofρ 2, and(Q k)ji =⟨u j, Qkui⟩F is its(j, i)entry in
theρ 1-eigenbasis (with∥(Q k)ji∥2
F = 1
2 ∥Qk[2j: 2j+ 2,2i: 2i+ 2]∥ 2
F forF=H).
Moreover, ifMis strictly supermodular (strict Monge) across distinct eigenspaces—i.e.
∆ij;rs(M)>0wheneverλ i > λj andλ r > λs—then for bothβ= 2(SU(d)) andβ= 4(Sp(d)),
TKKS
M,β (ρ1, ρ2)≥4β
X
λi>λj, λr>λs
∆ij;rs(M)P isPjr ≥0,
with equalityif and only ifρ 1 =ρ 2.
Proof.By linearity of both sides of (5) inM(every block-constant matrixMis a finite linear
combination of rank-1 block-constant matricesM iq =x iyq withx i =x j wheneverλ i =λ j
andy r =y s wheneverλ r =λ s), it suffices to prove (5) forM iq =x iyq, where Φ M (ρ1, ρ2) =
Re TrF(X1Y2) withX 1 =U 1 diag(x)U†
1 andY 2 =U 2 diag(y)U †
2 . By U d(F)-invariance, work in
theρ 1-eigenbasis soU 1 =I d,U 2 =U,X 1 = diag(x), andY 2 =Udiag(y)U †.
For each basis elementH a ∈ONB(H d(F)), writingK 1 =K a(ρ1) andK 2 =K a(ρ2), we have
˙X1 = [K1, X1], ¨X1 = [K1,[K 1, X1]], ˙Y2 = [K2, Y2], ¨Y2 = [K2,[K 2, Y2]], and
TKKS
xy⊤,β =
X
a
Re TrF( ¨X1Y2)
| {z }
t1
+ 2
X
a
Re TrF( ˙X1 ˙Y2)
| {z }
t2
+
X
a
Re TrF(X1 ¨Y2)
| {z }
t3
.
6

We evaluatet1, t3 andt 2 in closed form using the canonical basis ofH d(F) consisting of diagonal
unitsE ii (1≤i≤d) and off-diagonal pairsE (e)
ij := 1√
2 (e eie†
j + ¯e eje†
i ) (1≤i < j≤d,
e∈ONB(F)).
Step 1 (Evaluation oft 1 andt 3).In theρ 1-eigenbasis, (K 1)ij =σ ij(Ha)ij and ( ˙X1)ij =
−(xi −x j)σij(Ha)ij. Consequently,
( ¨X1)ik =
dX
j=1

σij(Ha)ij

−(xj −x k)σjk(Ha)jk

−

−(xi −x j)σij(Ha)ij

σjk(Ha)jk

.
Summing over the basis{E pp, E(e)
pq }: fori̸=k, no single basis element has both (H a)ij ̸= 0 and
(Ha)jk ̸= 0, so (P
a ¨X1)ik = 0 identically! Fori=k, each off-diagonalj̸=icontributesβbasis
elementsE (e)
ij with|(H a)ij|2 = 1
2 , yielding
X
a
¨X1

ii
=−β
dX
j=1
σ2
ij(xi −x j).
Hencet 1 =−β P
i,j,q σ2
ij(xi −x j)yqPiq. Since P
r Pjr = 1, multiplying by P
r Pjr and antisym-
metrizing under (i, q)↔(j, r) (renamingq→s) gives
t1 = β
2
X
i,j,r,s
σ2
ij(xi −x j)(yr −y s)PisPjr.
By identical symmetry in theρ 2-eigenbasis,
t3 = β
2
X
i,j,r,s
σ2
rs(xi −x j)(yr −y s)PisPjr.
Step 2 (Exact evaluation oft 2 via the Hurwitz involution identity).Define the self-adjoint
linear operatorsL 1(H) := [K H(ρ1), X1] andL 2(H) := [K H(ρ2), Y2] onH d(F). Explicitly,
L1(Epp) = 0,L 1(E(e)
ij ) =−(x i −x j)σij E(e)
ij (i < j), andL2(H) =− Pd
r,s=1(yr −y s)σrs ΠrHΠs
where Πr = Πr(ρ2). By Parseval’s identity inH d(F),
t2 = 2 TrHd(F)(L1 ◦ L2) = 2
X
i<j
(xi −x j)σij
dX
r,s=1
(yr −y s)σrs
X
e∈ONB(F)
Re TrF

ΠrE(e)
ij ΠsE(e)
ij

.
ExpandingE (e)
ij = 1√
2 (e eie†
j + ¯e eje†
i ) and writing (Π r)pq =U pr ¯Uqr (noting (Πr)ii =P ir ∈Ris
real scalar!), we obtain
X
e∈ONB(F)
Re TrF

ΠrE(e)
ij ΠsE(e)
ij

= 1
2
X
e
Re

(PjrPis +P irPjs)|e|2 + (Πr)ji e(Π s)ji e+ (Π r)ij ¯e(Πs)ij ¯e

= β
2 (PisPjr +P irPjs) + (2−β) Re TrF

(Πr)ji (Πs)ij

,
where the second equality applies Lemma 2.2(i): P
e e(Π s)ji e= (2−β) (Πs)ji = (2−β)(Π s)ij!
Step 3 (K¨ ahler cancellation and cumulative-projector sum-of-squares).Substituting the
β
2 (PisPjr +PirPjs) part intot 2 and noting that (yr −ys)σrs is symmetric in (r, s) (soPirPjs and
PisPjr give identical sums!) yields
tdirect
2 =β
X
i,j,r,s
(xi −x j)(yr −y s)σ ijσrs PisPjr.
7

Combiningt 1 +t 3 +t direct
2 gives the perfect-square K¨ ahler factorization
t1 +t 3 +t direct
2 = β
2
X
i,j,r,s
(xi −x j)(yr −y s)

σij +σ rs
2PisPjr.
Now inspect (σ ij +σ rs)2: wheneverσ ij andσ rs haveopposite signs(λ i > λj andλ r < λs,
or vice versa), (σ ij +σ rs)2 = (+1−1) 2 = 0 identically! Wheneverλ i =λ j orλ r =λ s,
(xi −x j)(yr −y s) = 0. Theonlysurviving terms are (λ i > λj, λr > λs) and its mirror
(λi < λj, λr < λs), both with (σ ij +σ rs)2 = 4, which combine (each pair counted twice) to give
t1 +t 3 +t direct
2 = 4β
X
λi>λj, λr>λs
(xi −x j)(yr −y s)P isPjr.
Finally, consider the (2−β) cross term int 2. Fixi < jwithλ i > λj (soσ ij = +1).
Because Pd
r=1 Πr =I d, we have Pd
r=1(Πr)ji = 0 fori̸=j. Write the symmetric kernel
(yr −ys)σrs = (yr −ys) sgn(s−r) as a telescopic sum of step functions across cutsk= 1, . . . , d−1:
(yr −y s) sgn(s−r) =
d−1X
k=1
(yk −y k+1)

1r≤k +1 s≤k −21 r≤k 1s≤k

(check: ifr≤s, the summand equals +1 forr≤k < sand 0 otherwise, telescoping toy r −y s;
ifr > s, it is symmetric!). Multiplying by (Πr)ji(Πs)ij and summing over allr, s: the1 r≤k and
1s≤k terms vanish identically because P
s(Πs)ij = 0 and P
r(Πr)ji = 0! Only the−21 r≤k 1s≤k
term survives, giving
dX
r,s=1
(yr −y s)σrs Re TrF

(Πr)ji(Πs)ij

=−2
d−1X
k=1
(yk −y k+1)


(Qk)ji


2
F,
since P
r≤k(Πr)ji = (Qk)ji and Re TrF((Qk)ji(Qk)ij) =∥(Q k)ji∥2
F! Multiplying by 2(xi−xj)(2−
β) yields +4(β−2)(x i −x j)(yk −y k+1)∥(Qk)ji∥2
F. Summing over the linear decomposition of
an arbitraryM∈R d×d replaces (xi −x j)(yr −y s) by ∆ ij;rs(M) and (x i −x j)(yk −y k+1) by
∆ij;k,k+1 (M), proving (5)!
Step 4 (Strict positivity characterization forβ∈ {2,4}).Suppose ∆ ij;rs(M)>0 whenever
λi > λj, λr > λs. Forβ∈ {2,4}, both terms in (5) are nonnegative (noting that ifλ k =λ k+1,
then ∆ij;k,k+1 (M) = 0). IfT KKS
M,β (ρ1, ρ2) = 0, thenP isPjr = 0 for allλ i > λj andλ r > λs. Let
B1 ={1, . . . , m1}be the top eigenspace block (λ i =λ 1). IfP is >0 for somei∈B 1 ands /∈B1
(soλ 1 > λs), then since P
r∈B1,j Pjr =m 1 and P
r∈B1,j∈B1 Pjr = P
j∈B1(1− P
s/∈B1 Pjs)< m1,
there must existj /∈B 1 andr∈B 1 withP jr >0—givingλ i > λj,λ r > λs, andP isPjr >0,
a contradiction! HenceP is = 0 for alli∈B 1, s /∈B1. Inducting down the distinct eigenspace
blocks showsP is = 0 wheneverλ i ̸=λ s, i.e.ρ 1 =ρ 2.
Corollary 3.2(Universal Petz Quantumf-Divergence Benignness in Complex and Quater-
nionic Quantum Mechanics).LetF∈ {C,H}(β∈ {2,4}), letλ= (λ 1 ≥ ··· ≥λd >0)be
any positive spectrum, and letφ∈C 2((0,∞))beanystrictly convex function (φ ′′(t)>0for
allt >0). LetG= (V, E, w)be any weighted directed or undirected graph (w uv ≥0) whose
underlying undirected graph is connected. Then every non-synchronized critical point of
EDφ(ρ) :=
X
u,v∈V
wuv Dφ(ρu∥ρv)
onO λ(Ud(F))n is a strict saddle; henceµ c(Oλ(SU(d)), Dφ) = 0andµ c(Oλ(Sp(d)), Dφ) = 0.
In particular, synchronization under Umegaki quantum relative entropy (φ(t) =tlogt), reverse
KL (−logt), Jeffreys KL, quantumχ 2 ((t−1) 2), symmetricχ 2 ((t−1) 2/(t+ 1)), quantum
8

Hellinger ((
√
t−1) 2), all Tsallis divergencesT α(ρu∥ρv) = Qα−1
α−1 forα∈(0,1)∪(1,∞)(with
continuous limitT 1 =D KL asα→1), and all logarithmic Petz–R´ enyi divergencesD α(ρu∥ρv) =
1
α−1 logQ α(ρu∥ρv)for everyα >1is universally benign.
Proof.MinimizingE Dφ is equivalent to maximizing P
u,v wuv ΦMφ(ρu, ρv) withM φ(a, b) :=
−b φ(a/b). Direct differentiation gives
∂2Mφ(a, b)
∂a ∂b =− ∂
∂b

φ′
a
b

= + a
b2 φ′′
a
b

>0 (∀a, b >0).
Integrating over the rectangle [λj, λi]×[λ s, λr] wheneverλ i > λj andλ r > λs yields
∆ij;rs(Mφ) =
Z λi
λj
Z λr
λs
a
b2 φ′′
a
b

da db >0.
Hence Theorem 3.1 and Lemma 2.2(ii) apply directly toE Dφ, including every Tsallis / Petz–
R´ enyi affinity divergenceTα (φ(t) = tα−1
α−1 hasφ ′′(t) =αt α−2 >0 for allα >0!). Finally, for the
logarithmic Petz–R´ enyi divergenceDα = 1
α−1 logQ α withα >1, minimizingD α is equivalent
to maximizingψ(y) :=− 1
α−1 log(−y) aty:=−Q α <0; sinceψ ′(y) = 1
(α−1)(−y) >0 and
ψ′′(y) = 1
(α−1)y2 >0, the chain rule givesT KKS
ψ(−Qα) =ψ ′(−Qα)T KKS
−Qα +ψ ′′(−Qα) P
a( ˙Qα,a)2 ≥
ψ′(−Qα)T KKS
−Qα >0 for allρ 1 ̸=ρ 2.
4 Theorem 2: Exact Pure-State Hurwitz Power-Fidelity Thresh-
old Law onFP d−1
We now move beyond linear-in-PPetz divergences tononlinearfunctionsϕ(u) of the Uhlmann–
Jozsa pure-state fidelityu=F(|ψ 1⟩,|ψ 2⟩) = TrF(P1P2) =|⟨ψ 1|ψ2⟩|2 ∈[0,1] on the projective
spacesFP d−1 =O (1,0,...,0)(Ud(F)) (β∈ {1,2,4},d≥2). Notably, the Bures–Wasserstein root-
fidelity
√
F=u 1/2 isstrictly concaveinu.
Theorem 4.1(Exact Pure-State Hurwitz Power-Fidelity Threshold Law).LetF∈ {R,C,H}
(β∈ {1,2,4}) andd≥2. For any two pure statesP 1, P2 ∈FP d−1 with fidelityu= Tr F(P1P2)∈
(0,1)and anyϕ∈C 2((0,1]), the second variation ofϕ(Tr F(P1P2))under the canonical KKS
tangent familyK a(P) = [P, Ha](H a ∈ONB(H d(F))) satisfies the exact identity
TKKS
FPd−1,ϕ(u) = 4(1−u)
h
(β−2u)ϕ ′(u) + 2u(1−u)ϕ ′′(u)
i
.(6)
Specializing to power fidelitiesϕ(u) =u p (p∈R\ {0}) and log-fidelityϕ(u) = loguyields
TKKS
FPd−1,up(u) = 4p up−1(1−u)
h
(β+ 2p−2)−2p u
i
,(7)
TKKS
FPd−1,logu (u) = 4(β−2)(1−u)
u .(8)
Consequently, the exact Hurwitz power-fidelity benignness dichotomy holds across alld≥2and
all connected weighted graphsG:
(i)Complex pure statesCP d−1 (β= 2):T KKS
CPd−1,up(u) = 8p 2up−1(1−u) 2 >0forevery
p >0(including concave Bures–Wassersteinp= 1
2 , whereT= 2(1−u) 2/√u >0). Con-
sequently, PwuvF(|ψu⟩,|ψ v⟩)p hasno non-synchronized local maximaon any connected
weighted graphG(µ c(CPd−1, up) = 0for everyp >0): specifically, forp= 1every non-
synchronized critical point is a strict saddle; forp∈(0,1)every non-synchronized critical
point withu uv >0on all edges is a strict saddle and no configuration with an orthogonal
9

edgeu uv = 0is a local maximum; forp >1every non-synchronized critical point with
at least one edgeu uv ∈(0,1)is a strict saddle, while any configuration withu uv ∈ {0,1}
on all edges (mutually orthogonal clusters, where the Hessian vanishes atu= 0) admits
a strictly increasing synchronized-cluster geodesic escape of orderε 2p. The exact KKS
critical threshold isp c(2) = 0(ϕ(u) = logu=⇒T≡0).
(ii)Quaternionic pure statesHP d−1 (β= 4):T KKS
HPd−1,up(u) = 8pup−1(1−u)(1+p(1−u))>
0foreveryp >0(yieldingµ c(HPd−1, up) = 0identically as in (i)), AND for log-fidelity
ϕ(u) = logu(T= 8(1−u)/u >0), AND for negative-power divergencesϕ(u) =−u −q for
every 0< q <1(T= 8qu −q−1(1−u)(1−q(1−u))>0)! Hence every non-synchronized
critical point on the open non-orthogonal domainU no :={ρ: Tr H(PuPv)>0∀(u, v)∈E}
(whose superlevel sets are compact inU no) is a strict saddle down to the exact KKS
thresholdp c(4) =−1.
(iii)Real pure statesRP d−1 (β= 1):Foreveryp >0,lim u→1−[(β+2p−2)−2pu] =−1<0
(so the KKS certificate fails nearu→1 −; for Buresp= 1
2 ,T KKS
RPd−1,√u(u) =−2 √u(1−u)<
0on all of(0,1)). Moreover,RP d−1 admits explicit Morse–Bott strict local maxima for
everyp >0andeveryd≥2:
For0< p < 2
3 (including Bures–Wasserstein
√
F,p= 1
2 ), the equilateral60 ◦ con-
figuration on thecomplete graphK 3 (and its blow-upK 3m) is a Morse–Bott strict
local maximum onRP d−1, provingµ c(RPd−1, up) = 1!
For 2
3 ≤p < 5+
√
5
5 ≈1.4472(including Hilbert–Schmidtp= 1), theC 5[Km]
twisted ring (θ k = kπ
5 ) is a Morse–Bott strict local maximum onRP d−1, proving
µc(RPd−1, up)≥ 3
5 .
For everyp≥ 5+
√
5
5 , lettingL(p) :=⌊π/arcsin(1/ √2p)⌋+1≥6(so2psin 2(π/L(p))<
1), theC L(p)[Km]twisted ring (θ k = kπ
L(p) ) is a Morse–Bott strict local maximum on
RPd−1, provingµ c(RPd−1, up)≥ 3
L(p) >0.
Proof.By the chain rule,T KKS
FPd−1,ϕ(u) =ϕ ′(u) P
a ¨ua +ϕ ′′(u) P
a( ˙ua)2. For theϕ ′(u) coefficient,
applying Theorem 3.1 to the rank-1 spectrumλ= (1,0, . . . ,0) andM11 = 1 (all otherM iq = 0,
so ∆1,j; 1,s(M) = 1 forj, s≥2): we have P
j≥2 Pj1 = 1−u, P
s≥2 P1s = 1−u, and forQ 1 =P 2,P
j≥2 ∥(P2)j1∥2
F = TrF((I−P 1)P2P1P2) =u(1−u). Thus
X
a
¨ua = 4β(1−u) 2 + 4(β−2)u(1−u) = 4(1−u)(β−2u).
For theϕ ′′(u) coefficient, for a rank-1 projectorP,K a(P) = [P, Ha] and ˙Pa = [[P, Ha], P] =
2P HaP−H aP−P Ha. Hence
˙ua = Re TrF( ˙P1P2 +P 1 ˙P2) = Re TrF

Ha W

,
W:= 2(P 1P2P1 +P 2P1P2 −P 1P2 −P 2P1)∈ Hd(F).
By Parseval’s identity inH d(F), P
a( ˙ua)2 = Re TrF(W2). Working in the 2-dimensionalF-
subspace spanned by|ψ 1⟩and|ψ 2⟩whereP 1 = ( 1 0
0 0 ) andP 2 =

u
√
u(1−u)√
u(1−u) 1−u

, direct 2×2
arithmetic gives
W= 2
 −u(1−u)−(1−u)
p
u(1−u)
−(1−u)
p
u(1−u)u(1−u)

,
X
a
( ˙ua)2 = Re TrF(W2) = 8u(1−u) 2
u+ (1−u)

= 8u(1−u) 2,
10

strictly independent ofβandd≥2! Combining both terms establishes (6), and direct differen-
tiation ofu p and logugives (7) and (8).
For the boundary/orthogonal-edge checks in (i) (and identically forp >0 in (ii)):
Casep∈(0,1)with an orthogonal edge(u 0, v0)(w u0v0 >0,u u0v0 = 0):Move only
vertexu 0 along the unit-speed geodesic|ψ u0(ε)⟩= cosε|ψ u0⟩+σsinε|ψ v0⟩with sign
σ∈ {+1,−1}. On (u 0, v0) (and every other edge (u 0, w) withu u0w = 0), the fidelity
grows asu u0w(ε)p = (|⟨ψ v0|ψw⟩|2)p sin2p ε≥0, independent ofσ, and strictly equals
ε2p +o(ε 2p) on (u 0, v0)! On every non-orthogonal edge (u 0, w) (uu0w >0),u u0w(ε)p =
up
u0w +σcwε+O(ε 2) isC ∞ inεwith linear coefficient reversing sign underσ7→ −σ. Hence:
(a) for 0< p < 1
2 ,ε 2p ≫εdominates all linear terms, giving +∞one-sided directional
derivative; (b) forp= 1
2 (
√
F), choosingσ∈ {+1,−1}so thatσ P
w:uu0w>0 wu0wcw ≥0
guarantees a strictly positive one-sided directional derivativeD +E(ρ;σ)≥w u0v0 >0; (c)
for 1
2 < p <1, the mapP7→Tr F(P Pw)p is globallyC 1 onFP d−1, so at any critical
point P
w:uu0w>0 wu0wcw = 0 andε 2p ≫ε 2 dominates allO(ε 2) quadratic terms! Thus no
configuration with an orthogonal edge can be a local maximum for anyp∈(0,1).
Casep >1with all edges in{0,1}:SinceGis connected andρis non-synchronized,
vertices partition into at least two synchronized clusters, with some clusterC 1 (all sharing
state|ψ 1⟩) adjacent to a clusterC 2 (sharing|ψ 2⟩ ⊥ |ψ1⟩). Rotatingeveryvertex inC 1
simultaneously along|ψ 1(ε)⟩= cosε|ψ 1⟩+sinε|ψ 2⟩leaves all intra-C 1 edges synchronized
(u≡1), leaves all edges outsideC 1 untouched, and maps every edge betweenC 1 and any
external clusterC j from 0 to (|⟨ψ2|ψj⟩|2 sin2 ε)p ≥0, with strict gain≥w(C 1, C2) sin2p ε >
0! Henceρis not a local maximum.
Finally, for (iii) onRP d−1 (d≥2,∀p >0): consider the blow-upC L[Km] (L≥3,m≥1;
noteC 3[Km] =K 3m is the complete graph!) with clustersV 0, . . . , VL−1 placed in the (e 1, e2)-
plane atv ⋆
k = cosθ k e1 + sinθ k e2,θ k = kπ
L . Becausev ⋆
k is invariant under every diagonal
reflectionS l = diag(1,1, . . . ,−1l, . . . ,1) (l≥3), the O(d)-invariance ofup forces the Hessian of
Eup(ρ) = P
{u,v}(⟨vu, vv⟩2)p to decouple identically into the in-plane (e 1, e2) sector andd−2
decoupled out-of-plane sectorse l (l= 3, . . . , d).
In-plane sector:On every inter-cluster edge (∆θ=± π
L), the second derivative
d2
dθ2

cos2p θ


θ=π/L
= 2pcos 2p−2
π
L

2psin 2
π
L

−1

is strictly negative iff 2psin 2(π
L)<1 (givingp < 2
3 forL= 3,p < 5+
√
5
5 forL= 5, and
holding forL=L(p) for allp≥ 5+
√
5
5 !). Since intra-cluster edges have d2
dθ2


0 =−2p <0,
the in-plane negative Hessian is a positively weighted graph Laplacian on the connected
graphC L[Km], hence strictly positive definite orthogonal to the 1-dimensional global in-
plane SO(2) rotation.
Out-of-plane sectors (l≥3):Parameterizingv u = (v ⋆
k +a uel)/
p
1 +a 2u, expanding
⟨vu, vv⟩2p to second order on an edge of angleθ∈(0, π/2) yields the exact negative
half-HessianQ out(θ) =pcos 2p−1 θ
cosθ−1
−1 cosθ

(and atθ= 0,p
 1−1
−1 1

). Intra-cluster zero-
sum fluctuations are strictly stabilized bymp+ 2mpcos 2p(π/L)>0. For cluster-constant
modes ¯ak, sincev ⋆
L =−v ⋆
0 reverses orientation after one full cycle, the anti-periodic con-
dition ¯ak+L =−¯ak diagonalizes theL×Lnegative half-Hessian into modesϕ q = π(2q+1)
L
(q= 0, . . . , L−1) with exact eigenvalues
λout
q = 2mpcos 2p−1
π
L
h
cos
π
L

−cosϕ q
i
,

forL= 3 :λ out
q =mp2 2−2p1
2 −cosϕ q

∈

0,0, 3
2 mp2 2−2p	
.
11

0 0.1 0.2 0.3 0.4 0.5 0.6 0.7 0.8 0.9 1
−1
0
1
2
Pure-state fidelityu=|⟨ψ 1|ψ2⟩|2 ∈(0,1)
Normalized traceuT KKS
FPd−1,ϕ/(4(1−u))
HPd−1 (β= 4): Bures
√
F(p= 1
2 ) HPd−1 (β= 4): Log-Fidelity logF(≡+2)
CPd−1 (β= 2): Bures
√
F(p= 1
2 ;>0) CPd−1 (β= 2): Log-Fidelity logF(critical≡0)
RPd−1 (β= 1): Bures
√
F(<0 on (0,1)) RPd−1 (β= 1): Log-Fidelity logF(≡ −1)
Figure 1: Exact Hurwitz pure-state normalized conformal Hessian trace u
4(1−u) TKKS
FPd−1,ϕ(u) across
β∈ {1,2,4}(Theorem 4.1). ComplexCP d−1 (β= 2) remains strictly positive for concave Bures
root-fidelity
√
Fand hits the exact critical boundary 0 at logF; quaternionicHP d−1 (β= 4)
remains strictly positive even for logF(+2) and negative powers down top c =−1; realRP d−1
(β= 1) is strictly negative throughout (0,1) for both.
The two zero modes (2q+1∈ {1,2L−1},ϕ q =± π
L) are precisely the 2-dimensional global
SO(d) rotations in span{e1, e2}×el, while every other mode satisfies cosϕq <cos( π
L), hence
λout
q >0 foreveryp >0 andeveryL≥3!
Thereforev ⋆ is a Morse–Bott strict local maximum onRP d−1 whenever 2psin 2(π/L)<1,
provingµ c = 1 for 0< p < 2
3 (onK 3m),µ c ≥ 3
5 for 2
3 ≤p < 5+
√
5
5 (onC 5[Km]), and
µc ≥ 3
L(p) >0 for allp≥ 5+
√
5
5 !
5 Theorem 3: Mixed-State Qubit Bures–Wasserstein and
Quantum Jensen–Shannon Benignness
For mixed states of arbitrary purity (0< r≤1), both the Bures–Wasserstein root-
fidelity
p
F(ρ1, ρ2) and the Quantum Jensen–Shannon divergence−D JS(ρ1, ρ2) are non-
Petz, nonlinear spectral functionals. We prove that for mixed qubits (d= 2, Bloch sphere
O(1+r)/2,(1−r)/2(SU(2)) ∼= S2),bothremain universally benign across every connected weighted
graph and every purityr∈(0,1].
Theorem 5.1(Universal Benignness of Mixed-Qubit Bures–Wasserstein and Quantum
Jensen–Shannon Synchronization).LetO r(SU(2)) ∼= S2 (complex qubits,k= 2) orO r(Sp(2)) ∼=
S4 (quaternionic qubits,k= 4, parameterized asρ(⃗ u) = 1
2 (I2 +r Pk+1
m=1 umΣm)with traceless
Hermitian Pauli/Dirac generatorsΣ mΣm′ + Σm′Σm = 2δmm′I2,⃗ u∈Sk) be the isospectral orbit
of mixed qubits of purityr∈(0,1], and lett:=⟨⃗ u 1, ⃗ u2⟩ ∈[−1,1]. Under the standard conformal
vector fieldv a(⃗ u) =ea − ⟨ea, ⃗ u⟩⃗ u(a= 1, . . . , k+ 1) onSk, any interactionϕ(t)satisfies
TSk,ϕ(t) = 2(1−t)(k−1−t)ϕ ′(t) + 2(1−t) 2(1 +t)ϕ ′′(t) =T S2,ϕ(t) + 2(k−2)(1−t)ϕ ′(t).
In particular, for bothk= 2(SU(2)) andk= 4(Sp(2)):
12

(i)Bures–Wasserstein root-fidelity
p
F(ρ1, ρ2) =
q
1− r2
2 (1−t):
TSk,
√
F (t)≥T S2,
√
F (t) = r2(1−t) 2
4−r 2(3−t)

8

1− r2
2 (1−t)
3/2 >0 (9)
for everyr∈(0,1)and everyt∈[−1,1)(and forr= 1,t∈(−1,1)). Consequently,
minimizing the Bures–Wasserstein energy Pwij d2
B(ρi, ρj)onO r(SU(2))n andO r(Sp(2))n
is universally benign (µ c = 0) for every purityr∈(0,1].
(ii)Quantum Jensen–Shannon divergence−D JS(ρ1, ρ2) =h(x(t))−h(r):Writing
x(t) :=r
q
1+t
2 ∈[0, r]andh(x) := 1+x
2 log 1+x
2 + 1−x
2 log 1−x
2 ,
TSk,−DJS(t)≥T S2,−DJS(t) = r2(1−t) 2
4x(t)
1
2 log 1 +x(t)
1−x(t) + x(t)
1−x(t) 2

>0 (10)
for everyr∈(0,1]and everyt∈[−1,1)(extending smoothly to r2(1−t)2
2 = 2r 2 >0
att=−1,x= 0). Consequently, minimizing Pwij DJS(ρi, ρj)onO r(SU(2))n and
Or(Sp(2))n is universally benign (µ c = 0) for every purityr∈(0,1].
Proof.OnS k ⊂R k+1, along geodesics⃗ uj(s) = exp ⃗ uj (sva(⃗ uj)), direct differentiation yieldsPk+1
a=1(˙ta)2 = (1−t)2∥⃗ u1+⃗ u2∥2 = 2(1−t)2(1+t) and Pk+1
a=1 ¨ta = 2(k+1−2+t2)−2kt= 2(1−t)(k−
1−t), givingT Sk,ϕ(t) =T S2,ϕ(t)+2(k−2)(1−t)ϕ ′(t) whereT S2,ϕ(t) = 2(1−t)2[ϕ′(t)+(1+t)ϕ′′(t)].
Sinceϕ ′(t)>0 on (−1,1) for both Bures root-fidelity and−D JS, thek= 4 excess 4(1−t)ϕ ′(t)
is nonnegative (strictly positive on (−1,1)), reducingk= 4 directly tok= 2!
For (i), both for SU(2) and for Sp(2) (whereρ 1, ρ2 generate a 2-dimensional subspace in
H2(H) isometric to a complex qubit!), the spectrum of √ρ1ρ2
√ρ1 depends only on (r, t) via
Jozsa’s formulaF(ρ 1, ρ2) = 1+r2t
2 + 1−r2
2 = 1− r2
2 (1−t) =:a+bt(a= 1− r2
2 ,b= r2
2 ).
Differentiatingϕ B(t) =
√
a+btgives
ϕ′
B(t) + (1 +t)ϕ′′
B(t) = b
4(a+bt) 3/2

2a−b+bt

= r2
4−r 2(3−t)

16

1− r2
2 (1−t)
3/2 .
Multiplying by 2(1−t) 2 proves (9). For 0< r <1 andt∈[−1,1), 4−r 2(3−t)≥4(1−r 2)>0;
forr= 1 andt∈(−1,1), 4−(3−t) = 1 +t >0 (and antipodal pure edgest=−1 are ruled
out identically as in Theorem 4.1(i)).
For (ii), the eigenvalues of ρ1+ρ2
2 = 1
2 (I2 +r P
m
u1,m+u2,m
2 Σm) are 1±x(t)
2 wherex(t) =
r∥⃗ u1+⃗ u2
2 ∥=r
q
1+t
2 , so−D JS(ρ1, ρ2) =h(x(t))−h(r). Applying the chain rule withx ′(t) = r2
4x
andx ′′(t) =− r2
8x(1+t) yields
ϕ′(t) + (1 +t)ϕ′′(t) = r2
8x
d
dx

x h′(x)

= r2
8x
1
2 log 1 +x
1−x + x
1−x 2

>0 (∀x∈(0,1)),
with smooth limit lim x→0+ 1
x(1
2 log 1+x
1−x + x
1−x2 ) = 2>0 att=−1. Multiplying by 2(1−t) 2
proves (10). Notice that at purityr= 1,D JS(ρ1, ρ2) is globallyC 1 (with a non-C 2 singularity
∼ −1
8 ε2 log|ε|only on the synchronized diagonalρ 1 =ρ 2) andC ∞ off the diagonal; because
every synchronous curve Γ a(s) leaves synchronized edges identically synchronized (D JS ≡0),
Lemma 2.2(ii) applies verbatim atr= 1 as well.
13

−1 −0.8 −0.6 −0.4 −0.2 0 0.2 0.4 0.6 0.8 1
0
1
2
Bloch overlapt=⟨⃗ u1, ⃗ u2⟩ ∈[−1,1]
Qubit Bures conformal traceT S2,
√
F (t)
Mixed qubitr= 0.50 (strictly>0 on [−1,1))
Mixed qubitr= 0.80 (strictly>0 on [−1,1))
Near-pure qubitr= 0.95 (strictly>0 on [−1,1))
Pure qubitr= 1.00 (→+∞ast→ −1 +)
Figure 2: Exact mixed-qubit Bures–Wasserstein conformal Hessian traceT S2,
√
F (t) across puri-
tiesr∈ {0.50,0.80,0.95,1.00}(Theorem 5.1(i)). Despite
√
Fbeing strictly concave in Tr(ρ 1ρ2),
the conformal trace remains strictly positive everywhere away from synchronization (t <1),
proving universal benignnessµ c = 0 for all puritiesr∈(0,1].
6 Theorem 4: Universal Real-Rebit (SO(d)) Obstruction Theo-
rem
We now complete the real-vs-complex quantum separation by proving that in real quantum
mechanics (β= 1, SO(d)), the negative (β−2) =−1 cross term in Theorem 3.1 is not a mere
proof artifact:everynon-scalar real density-matrix orbitO λ(SO(d)) (d≥2) andeverystrictly
convex Petzf-divergenceD φ (φ′′ >0) admits Morse–Bott strictly stable spurious local minima
on the dense blow-up graphsC 5[Km], forcingµ c(Oλ(SO(d)), Dφ)≥ 3
5 !
Theorem 6.1(Universal Real-Rebit Obstruction Theorem).Letd≥2, letλ= (λ 1 =···=
λp > λp+1 ≥ ··· ≥λd >0)(1≤p≤d−1) beanynon-scalar positive spectrum, and let
φ∈C 2((0,∞))beanystrictly convex function (φ ′′ >0). Consider the undirected blow-up graph
C5[Km](N= 5mvertices, uniform degree3m−1, unit weights) with five clustersV 0, . . . , V4 of
sizem≥1. Place theC 5 rotation in the top adjacent spectral plane(1, p+ 1):
ρ⋆
u :=R k diag(λ)R ⊤
k (u∈V k, k∈Z 5),(11)
whereR k ∈SO(d)rotates the(e 1, ep+1)-plane by angleθ k = kπ
5 and acts as the identity on
all other coordinates. Then for everym≥1,ρ ⋆ is a Morse–Bott strict local minimum of
EDφ(ρ) = P
{u,v}∈E(C5[Km])

Dφ(ρu∥ρv) +D φ(ρv∥ρu)

onO λ(SO(d))5m (its Hessian has strictly
positive eigenvalues on every tangent direction orthogonal to the globalSO(d)symmetry orbit!).
Consequently,
µc

Oλ(SO(d)), Dφ

≥lim
m→∞
3m−1
5m = 3
5.(12)
Proof.On any undirected graph, minimizingE Dφ is equivalent to maximizingF(ρ) :=P
{u,v}∈E ΦM (ρu, ρv) with thesymmetrizedstrict Monge kernelM:= 1
2 (Mφ +M ⊤
φ ) (Miq =M qi,
∆ij;rs(M)>0 wheneverλ i > λj andλ r > λs). Parameterize local perturbations aroundR k by
Uu =R k exp(Au) (Au ∈so(d), retaining only non-stabilizer pairs (a, b) withλ a ̸=λ b).
ExactZ d−2
2 diagonal-reflection decoupling of all tangent sectors:For every coordinatel /∈
{1, p+ 1}, the diagonal reflectionS l := diag(1, . . . ,1,−1l,1, . . . ,1)∈O(d) commutes with
everyR k and leaves everyρ ⋆
u strictly fixed (S lρ⋆
uSl =ρ ⋆
u). By O(d)-invariance of Φ M , the
Hessian HessF(ρ ⋆) commutes with the conjugation actionA u 7→S lAuSl for alll /∈ {1, p+ 1}
14

simultaneously! Under this abelian groupZ d−2
2 =⟨S l :l /∈ {1, p+ 1}⟩, the elementary skew-
symmetric basis generators carry pairwise distinct characters:
Sector 1 ({E 1,p+1}): eigenvalue +1 under everyS l.
Sector 2 l ({E1,l, Ep+1,l}for each fixedl > p+ 1): eigenvalue−1 underS l and +1 under
allS l′ (l′ ̸=l).
Sector 3 a ({Ea,p+1}for each fixed 2≤a≤p): eigenvalue−1 underS a and +1 under all
Sl′ (l′ ̸=a).
Sector 4 ab ({Ea,b}for each unordered pair{a, b} ⊂ {1, . . . , d} \ {1, p+ 1}withλa ̸=λ b):
eigenvalue−1 under bothS a andS b, and +1 under all otherS l′.
Because distinct eigenspaces of commuting self-adjoint involutions are mutually orthogonal and
invariant under any operator commuting with them, HessF(ρ ⋆) isidentically block-diagonal
across Sector 1, every Sector 2l, every Sector 3a, and every Sector 4ab for everyd≥2 and every
p∈ {1, . . . , d−1}!
First-order criticality:Every vertexu∈V k hasm−1 intra-cluster neighbors at relative
angle 0 (zero gradient),mneighbors inV k+1 at relative angle + π
5 , andmneighbors inV k−1 at
relative angle− π
5 . By oddness of sin(2θ) and sin(θ) (andZ d−2
2 -invariance forcing zero gradient
in Sectors 2–4),∇F(ρ ⋆) = 0.
Sector 1 — In-plane(1, p+ 1)rotations (A u =ψ uE1,p+1):For any two vertices with angles
θu, θv and perturbationsψ u, ψv,P 11 =P p+1,p+1 = cos 2(∆θ),P 1,p+1 =P p+1,1 = sin 2(∆θ)
(∆θ=θ v −θ u +ψ v −ψ u), giving
ΦM (ρu, ρv) = const + 1
2 ∆1,p+1; 1,p+1(M) cos(2∆θ).
Since ∆1,p+1; 1,p+1(M)>0, this isidenticallythe classical Kuramoto cosine objective onC 5[Km]
at winding angle 2θ k = 2πk
5 ! Because cos( 2π
5 ) =
√
5−1
4 >0 on inter-cluster edges and cos(0) =
1>0 on intra-cluster edges, the in-plane Hessian−HessF| Sec 1 is a weighted graph Laplacian
with strictly positive edge weights on the connected graphC 5[Km], hence strictly positive
definite on all directions orthogonal to the 1-dimensional global in-plane SO(2) rotation!
Sector 2l — Out-of-plane(1, l)and(p+ 1, l)rotations for fixedl > p+ 1(λ 1 > λp+1 ≥λ l):
WriteA u =a uE1,l +b uEp+1,l (ifλ l =λ p+1,b u lies in the stabilizer and is omitted; the block
reduces toa u alone). Set
A:= ∆ 1,l; 1,l(M)>0, B:= ∆ 1,l;p+1,l (M) = ∆p+1,l; 1,l(M)≥0, D:= ∆ p+1,l;p+1,l (M)≥0,
whereB= ∆ p+1,l; 1,l(M) by symmetry ofM, and crucially
A+D−2B= ∆ 1,p+1; 1,p+1(M)>0! (13)
On a single edge (u, v) with relative rotationRθ =
c−s0
s c0
0 0 1

(c= cosθ, s= sinθ) in coordinates
(e1, ep+1, el), expandingU=e −AuRθeAv =R θ +(RθAv −AuRθ)+( 1
2 A2
uRθ −AuRθAv + 1
2 RθA2
v)+
O(3) gives the second-order changes of the nine entriesP iq =U 2
iq:
δ(2)P1,l = (cav −sb v −a u)2, δ (2)Pp+1,l = (sav +cb v −b u)2,
δ(2)Pl,1 = (−cau −sb u +a v)2, δ (2)Pl,p+1 = (sau −cb u +b v)2,
withδ (2)P1,1 =−c 2(a2
u +a 2
v)−cs(a ubu −a vbv) + 2cauav,δ (2)P1,p+1 =−s 2(a2
u +b 2
v) +cs(aubu +
avbv)−2saubv,δ (2)Pp+1,1 =−s 2(b2
u+a2
v)−cs(aubu+avbv)+2sbuav,δ (2)Pp+1,p+1 =−c 2(b2
u+b2
v)+
cs(aubu −a vbv) + 2cbubv, andδ (2)Pl,l =−(a 2
u +b 2
u +a 2
v +b 2
v) + 2c(auav +b ubv) + 2s(buav −a ubv).
15

Collecting coefficients ofM iq intoA, B, Dyields the exact 4×4 negative half-HessianQ(θ) :=
−1
2 Hess ΦM in (au, bu, av, bv):
Q(θ) =


Ac2 +Bs 2 A−D
2 cs−Ac Bs
A−D
2 cs Bs 2 +Dc 2 −Bs−Dc
−Ac−Bs Ac 2 +Bs 2 −A−D
2 cs
Bs−Dc− A−D
2 cs Bs 2 +Dc 2

.
(Note that on intra-cluster edgesθ= 0,Q(0) =
 1−1
−1 1

⊗diag(A, D)⪰0!) Summing over
theC 5[Km] blow-up: on each clusterV k, decompose (au, bu)u∈Vk into the cluster-constant mean
(¯ak,¯bk) and zero-sum intra-cluster fluctuations. For intra-cluster fluctuations, the intra-cluster
Km block contributesmdiag(A, D) while inter-cluster diagonal terms contribute 2mdiag(Ac2
5 +
Bs2
5, Bs2
5 +Dc 2
5)≻0 (c 5 = cos π
5 , s5 = sin π
5 ), strictly positive definite!
For cluster-constant modes (¯ak,¯bk)k∈Z5, note thatR 5 = diag(−1,−1,1, . . . ,1) reverses the
(e1, ep+1) frame after one full trip aroundC 5, so the natural periodicity condition for local
coordinates (ak, bk) isanti-periodic(¯ak+5 =−¯ak,¯bk+5 =− ¯bk; equivalently, global displacements
wk =R k(¯ak,¯bk) are 5-periodic!). Diagonalizing in the five anti-periodic Fourier modesω q =
eiπ(2q+1)/5 (q= 0,1,2,3,4;u q = cos π(2q+1)
5 ,v q = sin π(2q+1)
5 ), the off-diagonal± A−D
2 c5s5 terms
cancel identically betweenθ= + π
5 andθ=− π
5 , leaving the exact 2×2 Hermitian blocks (scaled
bym):
Mq =
2Ac2
5 + 2Bs2
5 −2Ac 5uq 2iBs5vq
−2iBs5vq 2Bs2
5 + 2Dc2
5 −2Dc 5uq

.
Exact evaluation overQ(
√
5) yields:
Modes2q+ 1∈ {1,9}(ϕ q =± π
5 ):det(M q) = 0 identically (precisely the 2-dimensional
global SO(d) rotation zero modes in the span{e 1, ep+1} ×el subspace!), and Tr(M q) =
5−
√
5
2 B≥0 (strictly positive wheneverλ p+1 > λl; whenλ p+1 =λ l,B=D= 0 and the
b-coordinate is in the stabilizer, leavingM (1,1)
q = 0 as the sole global rotation mode).
Modes2q+ 1∈ {3,7}(ϕ q =± 3π
5 ):
M(1,1)
q = 5 +
√
5
4 A+ 5−
√
5
4 B >0, M (2,2)
q = 5−
√
5
4 B+ 5 +
√
5
4 D≥0,
det(Mq) = 5
8
h
2B(A+D) + (3 +
√
5)AD−(
√
5−1)B 2
i
.
UsingA+D >2Bfrom (13) and
√
5< 5
2 , we obtain
2B(A+D)−(
√
5−1)B 2 >(5−
√
5)B2 > 5
2B2 ≥0,
so det(Mq)>0 wheneverB+D >0 (and ifλ p+1 =λ l,bis omitted andM (1,1)
q = 5+
√
5
4 A >
0)!
Mode2q+ 1 = 5(ϕ q =π):
M(1,1)
2 = 5 + 3
√
5
4 A+ 5−
√
5
4 B >0,
det(M2) = 5
8
h
(1 +
√
5)B(A+D) + (7 + 3
√
5)AD+ (3−
√
5)B2
i
>0,
since 3−
√
5> 1
2 >0! ThusM q ≻0 on all non-gauge modes in Sector 2.
16

Sector 3 — Out-of-plane(p+ 1, l)rotations for2≤l≤p(degenerate top eigenspaceλ l =
λ1 > λp+1):Sinceλ l =λ 1, (1, l) lies in the stabilizer (omitted). The remaining coordinate
buEp+1,l is governed identically by the (1,1)-entry of Sector 2 with roles 1↔p+ 1 swapped
(A′ = ∆ 1,p+1;1,p+1(M)>0,B ′ =D ′ = 0), yieldingM q = 0 on the global rotation modes
2q+ 1∈ {1,9}andM q = 5+
√
5
4 A′ >0 (2q+ 1∈ {3,7}) and 5+3
√
5
4 A′ >0 (2q+ 1 = 5)!
Sector 4 — Fixed-frame(l, l′)rotations forl, l′ /∈ {1, p+1}withλl ̸=λ l′:BecauseR k acts as
the identity one l, el′, every edge{u, v}ofC 5[Km] has relative angle 0 in this plane, contributing
−∆l,l′;l,l ′(M)(γu −γ v)2 ≤0 with ∆ l,l′;l,l ′(M)>0, which is strictly negative on every vector
orthogonal to the 1-dimensional global constant SO(d) rotation!
Combining Sectors 1–4 proves that HessF(ρ ⋆)≺0 strictly on the entire normal space to
the global SO(d) symmetry orbit! SinceC 5[Km] has minimum degree ratio 3m−1
5m → 3
5 , this
establishes (12).
Remark6.2 (Real-Rebit Traps for Bures–Wasserstein and Quantum Jensen–Shannon (d= 2)).
For 2-dimensional real rebits (Or(SO(2)) ∼= S1,t= cosαwhereα= 2∆θ), any smooth strictly
increasing interactionϕ(t) satisfies d2
dα2 ϕ(cosα) =−cosα ϕ ′(cosα) + sin2 α ϕ′′(cosα).
Bures–Wasserstein root-fidelityϕ B(t) =
q
1− r2
2 (1−t):Becauseϕ B is strictly concave
int(ϕ ′′
B(t)<0), at theC 5[Km] inter-cluster angleα= 2π
5 (cosα=
√
5−1
4 >0) we have
d2
dα2 ϕB(cosα)<0 for everyr∈(0,1], provingµ c(Or(SO(2)),
√
F)≥ 3
5 for allr∈(0,1].
Quantum Jensen–Shannon−D JS =h(rcos α
2 )−h(r):By contrast,ϕ JS(t) =h(r
q
1+t
2 )−
h(r) is strictlyconvexint(ϕ ′′
JS(t)>0 on (−1,1)), soC 5[Km] loses stability near the pure
boundaryr→1 − (turning into a saddle abover ∗ ≈0.9616). However, on the 6-cycle
blow-upC 6[Km] (α= π
3 ,x:=
√
3
2 r∈(0,
√
3
2 ]), direct differentiation gives
4 d2
dα2 h

rcos α
2


α=π/3
=−x g(x), g(x) := 1
2 log 1 +x
1−x − x
3(1−x 2).
Sinceg(0) = 0 andg ′(x) = 2(1−2x2)
3(1−x2)2 is strictly positive on (0, 1√
2 ) and strictly negative on
( 1√
2 ,
√
3
2 ],gattains its infimum on (0,
√
3
2 ] at the endpoints; using the first three positive
Taylor terms of arctanh(
√
3
2 ) givesg(
√
3
2 )>
√
3
2 (1 + 1
4 + 9
80 − 4
3 ) = 7
√
3
480 >0, sog(x)>0
on all of (0,
√
3
2 ]! HenceC 6[Km] is a strict local minimum ofD JS onO r(SO(2)) for every
r∈(0,1], provingµ c(Or(SO(2)), DJS)≥lim m→∞ 3m−1
6m = 1
2 universally across all purities
r∈(0,1].
7 Four-Layer Verification Architecture
All verification artifacts are publicly archived athttps://github.com/lluiseriksson/qua
ntum-divergence-synchronization-dichotomy(in the AIRR archival deposit,scripts/is
mirrored underpython/):
1.Layer 1 — Standalone Zero-Mathlib Lean 4.36.0 Formalization(lean/Quant
umDivergenceSynchronization.lean,lean/AuditAxioms.lean): Twenty-five con-
structive integer-ring lemmas certifying the K¨ ahler sign-cancellation and bilinear factor-
ization identities, Monge supermodularity telescoping and positivity forχ 2, Hellinger, and
non-rank-1 symmetricχ 2 Petz kernels, the Hurwitz involution coefficients overC(Z) and
H(Z), the Hurwitz–Dysonβ∈ {1,2,4}dichotomy, the exactFP d−1 power-fidelity thresh-
old factor and loguseparation, strict positivity of the mixed-qubit Bures–Wasserstein
numerator 4q2b−p 2(3b−a)>0, and the radical-free rational certificates for theC 5[Km]
17

anti-periodic Fourier determinants overQ(
√
5) and density limit 3
5 . Compiled under
lean -DwarningAsError=truewith pure constructive axioms[propext, Quot.sound]
(0 sorryAx,0 Classical.choice,0 Lean.ofReduceBool,0 Lean.trustCompiler;da
ta/lean_axioms_audit.txt).
2.Layer 2 — AST-Pure Zero-Float Exact SymPy Verifier(verify_quantum_diver
gence_sync.py): Self-auditedZERO FLOAT AST CLEAN(zero float literals, zerofloat(),
zeronumpy/scipy/mpmath/math, zero.evalf()). Verifies symbolically with exact arith-
metic overQ,Q(i) (viaDomainMatrix(QQ I)), andQ(
√
5): (a) Hurwitz involution iden-
tity forβ= 1,2,4; (b) exact Masterβ-Hurwitz–Petz–Monge identity on rational Cayley-
transform matrices in SO(3),SU(3),Sp(3) for non-rank-1 symmetricχ 2, asymmetricχ 2,
and generic asymmetric payoffs (zero exact difference, zero finite differences); (c) exact
FP2 power-fidelity and loguidentities at Pythagorean overlapu= 9/25 and symbolic
p; (d) exact mixed-qubit Bures and Quantum Jensen–Shannon conformal traces; and (e)
exact 4×4 out-of-plane HessianH 4(θ) and all five anti-periodic 2×2 Fourier blocks on
C5. Digest:
master sha256: 89867040007edd2fe905cbca7c4e312c85f082ebfe1079c3511fc1dd01b54ce3
3.Layer 3 — Complete Analytic Proofs:Sections 2–6 of this manuscript.
4.Layer 4 — Segregated Exploratory Numerics(exploratory_mixed_bures_jsd.py,
seed20261203): Strictly separated from proved theorems; probes the KKS conformal trace
of Bures root-fidelity
√
F, UhlmannF, Quantum Jensen–Shannon−D JS, and Sandwiched
R´ enyi−eQ2 on mixed orbitsO λ(SU(d)) ford∈ {3,4}(all tested Haar-random and per-
mutation pairs returned strictly positive traces, informing Open Problems 8.1 and 8.2).
8 Open Problems
Open Problem8.1 (Universal Benignness of Mixed-State Bures–Wasserstein and Quantum
Jensen–Shannon Synchronization ford≥3).Theorem 5.1 provesµ c = 0 for mixed-state
Bures–Wasserstein (
√
F) and Quantum Jensen–Shannon (−D JS) synchronization ind= 2 (all
puritiesr∈(0,1]), and Theorem 4.1 provesµ c = 0 for pure-state Bures (CP d−1, alld≥2).
Our segregated numerical probes (exploratory_mixed_bures_jsd.py,d∈ {3,4}) show
strictly positive KKS conformal traces across all tested Haar-random and permutation pairs
(e.g. minT KKS√
F ≈+0.0412 and minT KKS
−DJS ≈+0.0750 ond= 3,λ= (0.80,0.15,0.05)). Prove
(or falsify!) thatT KKS√
F (ρ1, ρ2)>0 andT KKS
−DJS(ρ1, ρ2)>0 for allρ 1 ̸=ρ 2 ∈ Oλ(SU(d)) for every
d≥3.
Open Problem8.2 (Sandwiched R´ enyi DivergenceseDα Acrossα∈[ 1
2 ,∞)).Corollary 3.2 proves
µc = 0 for all Petz–R´ enyi divergences via exact Monge supermodularity inP iq. By con-
trast, the M¨ uller-Lennert–Dupuis–Szehr–Fehr–Tomamichel / Wilde–Winter–Yangsandwiched
R´ enyi divergences eQα(ρ1∥ρ2) = Tr

(ρ
1−α
2α
2 ρ1ρ
1−α
2α
2 )α
(α= 1
2 gives Bures
√
F;α= 2 gives
Tr(ρ1ρ−1/2
2 ρ1ρ−1/2
2 )) are genuinely non-commutative functions not determined byP iq alone.
Our exploratory probes forα= 2 give strictly positive KKS traces (min≈+0.3047 atd= 3,
+7.5965 atd= 4). Does universal benignness (µ c = 0) extend to all sandwiched R´ enyi diver-
gencesα∈[ 1
2 ,∞) onO λ(SU(d))?
Open Problem8.3 (Sharp Real-Rebit Thresholdµ c(Oλ(SO(d)), Dφ) and Non-Associative Oc-
tonionic States).Theorem 6.1 establishesµ c(Oλ(SO(d)), Dφ)≥ 3
5 universally for real rebits,
whileµ c = 0 forβ∈ {2,4}. Does the exact real-rebit threshold depend on the convexity profile
ofφor reach the classical Kuramoto threshold 3
4 ? And for the exceptional octonionic Jordan
algebraH 3(O) (β= 8, rank-1 states on the Cayley planeOP 2 =F 4/Spin(9)), does the Hurwitz
power-fidelity threshold extend top c(8) =−3?
18

AI Assistance and Verification Scope Disclosure.This manuscript, its Lean 4 formal-
ization, and its exact symbolic verification suite were developed by Lluis Eriksson using Google
Antigravity as an interactive mathematical discovery, proof-auditing, and formalization assis-
tant. As detailed in Section 7, Layer 1 (Lean 4.36.0) machine-checks 25 auxiliary integer-
ring algebraic and rational-bracket lemmas; Layer 2 (SymPy,ZERO FLOAT AST CLEAN) machine-
checks exact symbolic/rational instances of the Masterβ-Hurwitz–Petz–Monge identity (d= 3,
β∈ {1,2,4}), theFP 2 power-fidelity threshold law, mixed-qubit Bures/JSD identities, and
theC 5 anti-periodic Fourier blocks; and Layer 3 (Sections 2–6) provides the complete analytic
proofs.
References
[1] P. Abdalla, A. S. Bandeira, M. Kassabov, V. Souza, S. H. Strogatz, and A. Townsend,
Expander graphs are globally synchronising, Invent. Math.238(2024), 1–40.
[2] P.-A. Absil, R. Mahony, and R. Sepulchre,Optimization Algorithms on Matrix Manifolds,
Princeton Univ. Press (2008).
[3] R. Bhatia, T. Jain, and Y. Lim,On the Bures–Wasserstein distance between positive definite
matrices, Expo. Math.37(2019), no. 2, 165–191.
[4] J. Bri¨ et and P. Harremo¨ es,Properties of classical and quantum Jensen–Shannon divergence,
Phys. Rev. A79(2009), 052311.
[5] R. W. Brockett,Dynamical systems that sort lists, diagonalize matrices, and solve linear
programming problems, Linear Algebra Appl.146(1991), 79–91.
[6] F. J. Dyson,The threefold way: Algebraic structure of symmetry groups and ensembles in
quantum mechanics, J. Math. Phys.3(1962), 1199–1215.
[7] L. Eriksson,The Cartan symmetric space synchronization dichotomy: Universal Hermitian
benignness, masterβ-Grassmannian identities, and simply-connected central obstructions,
AIRR Preprint ARR-2026-3X1X7GYZDN96TTSF (2026).
[8] L. Eriksson,The universal coadjoint orbit, mixed quantum state, and flag-manifold syn-
chronization dichotomy, AIRR Preprint ARR-2026-1ZKFJKHDMN8A3965 (2026).
[9] U. Helmke and J. B. Moore,Optimization and Dynamical Systems, Springer-Verlag, Lon-
don (1994).
[10] F. Hiai and M. Mosonyi,Different quantumf-divergences and the reversibility of quantum
operations, Rev. Math. Phys.29(2017), 1750023.
[11] F. Hiai, M. Mosonyi, D. Petz, and C. B´ eny,Quantumf-divergences and error correction,
Rev. Math. Phys.23(2011), no. 7, 691–747.
[12] M. Kassabov, S. H. Strogatz, and A. Townsend,A global synchronization theorem for
oscillators on a random graph, Chaos32(2022), 093119.
[13] S. Ling, R. Xu, and A. S. Bandeira,On the landscape of synchronization networks: A
perspective from nonconvex optimization, SIAM J. Optim.29(2019), no. 3, 1879–1907.
[14] A. P. Majtey, P. W. Lamberti, and D. P. Prato,Jensen–Shannon divergence as a measure
of distinguishability between mixed quantum states, Phys. Rev. A72(2005), 052310.
19

[15] J. Markdahl,Synchronization on Riemannian manifolds: Multiply connected implies mul-
tistable, IEEE Trans. Automat. Control66(2021), no. 9, 4311–4318.
[16] J. Markdahl, J. Thunberg, and J. Gon¸ calves,Almost global consensus on then-sphere,
IEEE Trans. Automat. Control63(2018), no. 6, 1664–1675.
[17] M. A. Nielsen and I. L. Chuang,Quantum Computation and Quantum Information, 10th
Anniversary Ed., Cambridge Univ. Press (2010).
[18] D. Petz,Quasi-entropies for finite quantum systems, Rep. Math. Phys.23(1986), no. 1,
57–65.
[19] M.-O. Renou, D. Trillo, M. Weilenmann, T. P. Le, A. Tavakoli, N. Gisin, A. Ac´ ın, and
M. Navascu´ es,Quantum theory based on real numbers can be experimentally falsified, Na-
ture600(2021), 625–629.
[20] R. Taylor,There is no non-zero stable fixed point for dense networks in the homogeneous
Kuramoto model, J. Phys. A45(2012), 055102.
[21] A. Uhlmann,The “transition probability” in the state space of a∗-algebra, Rep. Math.
Phys.9(1976), no. 2, 273–279.
[22] M. M. Wilde,Quantum Information Theory, 2nd Ed., Cambridge Univ. Press (2017).
20

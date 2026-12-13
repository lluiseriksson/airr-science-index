# Measurement-Induced Resource Convertibility, Exact Measured-Entropy Superadditivity, BKM-Tightened Thermodynamic Sensitivity, and Spectral-Span Operational Quantum Speed Limits for Quantum-State Rugosity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4TMBJHBW8A9QH8S8/](https://airr.science/papers/ARR-2026-4TMBJHBW8A9QH8S8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4TMBJHBW8A9QH8S8/ARR-2026-4TMBJHBW8A9QH8S8-v1.pdf](https://airr.science/papers/ARR-2026-4TMBJHBW8A9QH8S8/ARR-2026-4TMBJHBW8A9QH8S8-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4TMBJHBW8A9QH8S8` (`v1`) · **Date:** `2026-11-28` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Formalized mathematics
- **Keywords:** quantum-state rugosity, measurement-induced relative entropy, Blackwell convertibility, measured relative entropy superadditivity, BKM Fisher information, quantum speed limits, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.12/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24643113](https://doi.org/10.5281/zenodo.24643113) · **ARK:** [ark:/77985/a1arr20264tmbjhbw8a9qh8s8.v1](https://n2t.net/ark:/77985/a1arr20264tmbjhbw8a9qh8s8.v1)

## How to Cite

> Lluis Eriksson (2026). Measurement-Induced Resource Convertibility, Exact Measured-Entropy Superadditivity, BKM-Tightened Thermodynamic Sensitivity, and Spectral-Span Operational Quantum Speed Limits for Quantum-State Rugosity. AIRR.SCIENCE, ARR-2026-4TMBJHBW8A9QH8S8 (v1). https://airr.science/papers/ARR-2026-4TMBJHBW8A9QH8S8/ https://doi.org/10.5281/zenodo.24643113

```bibtex
@article{arr_2026_4tmbjhbw8a9qh8s8,
  author  = {Lluis Eriksson},
  title   = {{Measurement-Induced Resource Convertibility, Exact Measured-Entropy Superadditivity, BKM-Tightened Thermodynamic Sensitivity, and Spectral-Span Operational Quantum Speed Limits for Quantum-State Rugosity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4TMBJHBW8A9QH8S8 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4TMBJHBW8A9QH8S8/},
  doi     = {10.5281/zenodo.24643113},
}
```

## Abstract

Celeri and Soares-Pinto (2026, arXiv:2611.34788v1) identified quantum-state rugosity R(rho) = -ln Tr(rho Pi_omega) with the binary flat-state measurement-induced relative entropy D_{M_omega}(Pi_omega||rho), situated it inside the hierarchy R(rho) <= D_mea(Pi_omega||rho) <= D(Pi_omega||rho), derived a thermal reset sensitivity bound in terms of the Bogoliubov-Kubo-Mori (BKM) susceptibility chi_Sigma, and obtained an operational quantum speed limit (QSL). Resolving all four structural, non-additive, thermodynamic, and mixed-state dynamical open problems left open by that work, we establish four exact theorems backed by 20 constructive Lean 4.36.0 theorems (zero external imports, zero sorry, zero Classical.choice, zero warnings), 16 AST-audited zero-float exact-Q/Q[i] SHA-256 certificates (manifest 55617d21f20f06e5d50052545f27d81945234d88c04ec26e2f0dd2b8a5802980), and 67 adversarial tests: (1) Measurement-Induced Resource Convertibility: defining rho ->_M sigma by Blackwell classical post-processing preserving P_omega^M, flat-resolving measurements (M_{x0} = Pi_omega) collapse conversion to R(rho) >= R(sigma) while rank >= 2 coarse-grainings invert the ordering, 2-outcome support gives the exact interval q_sigma in [min(q_rho, w(1-q_rho)/(1-w)), max(...)], m >= 3 is governed by P_omega^M-relative majorization, and explicit d=3 M_Z witnesses exhibit a strict (1/3)ln(27/25) > 0 KL gap without convertibility and bidirectional incomparability against R; (2) arXiv:2611.34788v1 Eq. (7) Collapse, 2-Copy Superadditivity of D_mea, and Bipartite Rugosity: on |omega> in supp(rho), R(rho) = D_mea(Pi_omega||rho) iff [rho, Pi_omega] = 0 iff D_mea(Pi_omega||rho) = D(Pi_omega||rho) (via rank-1 Petz recovery obstruction and exact linear coherence slope), D_mea reduces to d-outcome PVMs with logarithmic-mean optimality, O_{11} in SO(4) cap Q^{4x4} plus a 96-interval exact enclosure certify D_mea(Pi_omega^{otimes 2}||rho^{otimes 2}) > ln(6615/1000) > 2 ln(257/100) > 2 D_mea(Pi_omega||rho) on rho = diag(9/10, 1/10), and bipartite rugosity satisfies R(rho_{AB}) >= max(R(rho_A), R(rho_B)) with Bell-state subadditivity (ln 2 < 2 ln 2) and unbounded separable superadditivity ln(1/epsilon) -> +infinity; (3) BKM-Variance Tightened Sensitivity & Saturation Dichotomy: (dR/dphi)^2|_0 <= e^{2R_0} V_BKM(rho_0) chi_Sigma <= (e^{R_0}-1) chi_Sigma with arithmetic-vs-logarithmic mean gap 1 - kappa_BKM(rho_0) >= 0, arXiv:2611.34788v1 Eq. (14) saturates iff [H_0, Pi_omega]=0 and dot_rho_0 proportional to rho_0(Pi_omega - p_0 I), all unitary encodings strictly fail to saturate arXiv:2611.34788v1 Eq. (14) while d=2, H_0=(Delta/2)Z, G=(1/2)Y saturates the BKM-variance bound with kappa_BKM = tanh(beta*Delta/2)/(beta*Delta/2), and D(rho||rho_0) >= d_KL(e^{-R(rho)} || e^{-R(rho_0)}); and (4) Pure-State Necessity & Spectral-Span Mixed-State QSL: mixed states satisfy 4p(1-p) - F_SLD(rho, Pi_omega) > 0, two exact algebraic identities yield F_SLD(rho_t, Pi_omega) <= 4(p_t - lambda_min)(lambda_max - p_t)/(lambda_max + lambda_min) <= 4p_t(1-p_t), and the spectral-span QSL tau >= sqrt(lambda_max + lambda_min) L_omega^{(spec)}(p_0, p_tau)/Delta_bar H strictly sharpens arXiv:2611.34788v1 Eq. (21) and achieves exact equality for every mixed qubit.

## Full Text

--- Page 1 ---
Measurement-Induced Resource Convertibility ,
Exact Measured-Entropy Superadditivity ,
BKM-Tightened Thermodynamic Sensitivity , and
Spectral-Span Operational Quantum Speed Limits
for Quantum-State Rugosity
Lluis Eriksson
Independent Researcher  ORCID: 0009-0006-7494-9040
November 28, 2026
Abstract
Céleri and Soares-Pinto [1] (arXiv:2611.34788v1) established that quantum-state rugos-
ity R(ρ) = ln Tr(ρΠω) equals the binary flat-state measurement-induced relative entropy
DMω (Πωkρ), embeds into the hypothesis-testing hierarchy R(ρ)  Dmea(Πωkρ)  D(Πωkρ),
satisfies the thermal reset sensitivity bound (∂ϕR)2j0  (eR0  1)χΣ, and obeys the opera-
tional quantum speed limit (QSL) τ  Lω(p0,pτ )/∆H. Here we resolve the exact convertibil-
ity , hierarchy-collapse, non-additivity , thermodynamic saturation, and mixed-state dynam-
ical tightness questions left open by [ 1] through four exact theorems. (1) Measurement-
Induced Resource Convertibility: Defining ρ
M
  !σ by Blackwell post-processing pre-
serving PM
ω , we prove that flat-resolving measurements ( Mx0 = Π ω, handling pω(ρ) =
1 and pω(ρ) = 0 explicitly , while demonstrating separation when rank(Mx0 )  2 with
hωjMx0 jωi = 1 ) collapse
M
  !to R(ρ)  R(σ); non-aligned binary-supported POVMs (PM
ω =
(w,1  w), 0 <w  1/2) yield the exact convertibility interval qσ 2 [min(qρ, w
1−w (1  qρ)),
max(qρ, w
1−w (1  qρ))]; and m  3 outcomes are governed by PM
ω -relative majorization,
strictly stronger than DM(Πωkρ)  DM(Πωkσ). Explicit d = 3 MZ witnesses exhibit
both a strict KL gap 1
3 ln 27
25 >0 without convertibility and bidirectional quantum–classical
incomparability against R. (2) Collapse of Ref. [ 1] Eq. (7), 2-Copy Dmea Superad-
ditivity , & Bipartite Rugosity: W e prove the exact trichotomy for Eq. (7) of Ref. [ 1]:
when jωi 2 supp(ρ), R(ρ) = Dmea(Πωkρ) () [ρ,Πω] = 0 () Dmea(Πωkρ) = D(Πωkρ)
(via a rank-1 Petz recovery obstruction and explicit coherence slope 2k(IΠω)ρjωik2/pω(ρ)),
reduce Dmea to d-outcome PVMs with logarithmic-mean optimality
R 1
0 W1−sρWs ds= Π ω,
certify strict n= 2 superadditivity Dmea(Π⊗2
ω kρ⊗2) >2Dmea(Πωkρ) on ρ= diag(9 /10,1/10)
via an explicit matrix O11 2 SO(4) \ Q4×4 and a 96-interval exact rational enclosure,
and prove universal partial-trace monotonicity R(ρAB)  max(R(ρA),R(ρB)) alongside un-
bounded separable superadditivity ln(1/ϵ) ! +1. (3) BKM-V ariance Sensitivity &
Saturation Dichotomy: W e sharpen Ref. [1] Eq. (14) to (∂ϕR)2j0  e2R0 VBKM(ρ0)χΣ 
(eR0  1)χΣ with exact arithmetic-vs-logarithmic mean gap 1  κBKM(ρ0)  0, classify
saturation of Ref. [ 1] Eq. (14) ( χΣ > 0) as [H0,Πω] = 0 and ˙ρ0 / ρ0(Πω  p0I), prove
strict no-saturation F(ω)
0 := ( ∂ϕR)2j0/(eR0  1) < χΣ for all unitary encodings (while
d = 2 ,H0 = ∆
2 Z,G = 1
2 Y saturates the BKM bound with κBKM(β∆) = tanh(β∆/2)
β∆/2 ), and
establish the global reset bound Σ(ρ)  dKL(e−R(ρ)ke−R(ρ0)). (4) Pure-State Necessity
& Spectral-Span Mixed-State QSL: W e prove that pure states are strictly necessary
to saturate Eqs. (19) and (21) of Ref. [ 1] whenever ˙pt 6= 0 , derive the universal hierarchy
FSLD(ρt,Πω)  4(pt−λmin)(λmax−pt)
λmax+λmin
 4pt(1  pt) from two exact algebraic identities, and
establish the tightened spectral-span QSL τ 
√λmax+λmin L(spec)
ω (p0,pτ )
∆H  Lω(p0,pτ )
∆H , which
1
AIRR:ARR-2026-4TMBJHBW8A9QH8S8 v1  [Quantum information]  28 Nov 2026  ·  AIRR.SCIENCE

--- Page 2 ---
is exact for every mixed qubit. Scoping: all finite algebraic, rational-matrix, stochastic-
polytope, integer-power, and 96-interval enclosure cores are formally verified by 20 con-
structive Lean 4.36.0 theorems ( thm01–thm20, zero external imports, zero sorry, zero
Classical.choice) and 16 AST-audited zero-float SHA-256 certificates with 67 adversar-
ial tests, while operator-logarithm, F réchet-derivative, Petz-recovery , and integral QSL steps
are proved analytically in the text.
Keywords: quantum-state rugosity , measurement-induced relative entropy , Blackwell convert-
ibility , measured relative entropy superadditivity , Bogoliubov–Kubo–Mori information, quan-
tum speed limits, Lean 4 formal verification.
1 Introduction
Quantum-state texture quantifies structural complexity of a quantum state relative to a fixed
orthonormal reference basis fjϵmigd
m=1 on Hd = Cd (d  2) [ 2, 3, 4, 5, 6, 7]. W riting
jωi = d−1/2 Pd
m=1 jϵmi for the flat superposition state and Πω = jωihωj for its rank- 1 pro-
jector, the logarithmic rugosity is R(ρ) := ln pω(ρ) where pω(ρ) := Tr( ρΠω) 2 [0,1], with
R(ρ) = + 1 when pω(ρ) = 0 . In a foundational study , Céleri and Soares-Pinto [ 1] identified
rugosity with the classical Kullback–Leibler (KL) divergence induced by the binary flat-state
projective measurement Mω = fΠω,I  Πωg (Ref. [1], Eq. (7)):
R(ρ) = DMω (Πωkρ)  Dmea(Πωkρ)  D(Πωkρ) = hωjln ρjωi, (1)
where DM(σkρ) := K(PM
σ kPM
ρ ) with K(PkQ) := P
x P(x) ln[P(x)/Q(x)], PM
σ (x) = Tr( σMx),
and Dmea(σkρ) := sup M DM(σkρ) maximizes over all POVMs M = fMxg. Building on Eq. ( 1)
(Eq. (7) of Ref. [ 1]), Ref. [ 1] established: (i) an exact finite-copy zero-type-I-error hypothesis-
testing formula R(ρ) = 1
n ln βn; (ii) a local thermodynamic sensitivity bound around a finite-
temperature equilibrium ρ0 = e−βH0/Z0 (Ref. [1], Eq. (14)),
(∂ϕR)2


ϕ=0 

eR0  1

χΣ, χ Σ := ∂2
ϕD(ρϕkρ0)


ϕ=0 = FBKM, (2)
where R0 = R(ρ0) and FBKM is the Bogoliubov–Kubo–Mori (BKM) Fisher information [ 8, 9];
and (iii) an operational quantum speed limit (QSL) under unitary dynamics ˙ρt = i[Ht,ρt]
(Ref. [1], Eqs. (19) and (21)),
j ˙Rtjp
eRt  1
 2∆Ht, τ  Lω(p0,pτ )
∆H , (3)
where Lω(p0,pτ ) := arccos
pp0pτ +
p
(1  p0)(1  pτ )

and ∆H = 1
τ
R τ
0 ∆Ht dt.
F our fundamental mathematical questions were left open by [1]:
1. Measurement-induced convertibility: Under a fixed POVM M (beyond Mω), when can the
outcome statistics of ρ be classically post-processed into those of σ while preserving the
flat-state reference distribution PM
ω , and how does this preorder compare with DM(Πωk)
and R()?
2. Hierarchy col lapse, multi-copy superadditivity, and multipartite rugosity:Exactly when do
the inequalities in Eq. ( 1) (Ref. [1], Eq. (7)) collapse or separate strictly; can Dmea(Πωkρ)
be strictly superadditive on i.i.d. product states ρ⊗2; and how does R(ρAB) behave under
partial trace and separable correlations?
3. Thermodynamic tightness and saturation: When can Eq. ( 2) (Ref. [ 1], Eq. (14)) be satu-
rated, why can unitary encodings never saturate it, what sharper operator-variance bound
holds for general encodings, and what global non-perturbative bound underlies Eq. ( 2)?
2

--- Page 3 ---
4. Mixed-state QSL tightening: Are pure states strictly necessary to saturate Eq. (3) (Ref. [1],
Eqs. (19) and (21)), and what exact spectral-span operational speed limit captures mixed-
state evolution tightly across all dimensions d 2?
The present paper answers all four questions completely via Theorems 1–4, backed by 20
constructive Lean 4.36.0 theorems, 16 AST-audited zero-float exact-Q/Q[i] SHA-256 certificates,
and 67 adversarial tests.
2 Theorem 1: Measurement-Induced Resource Convertibility
Let M = fMxgm
x=1 be an m-outcome POVM ( Mx  0, Pm
x=1 Mx = Id), inducing the outcome
distributions PM
ω (x) := hωjMxjωi and PM
ρ (x) := Tr( ρMx). Viewing the flat state Πω as the
fixed free reference, the statistical experiment accessible throughM is the dichotomy (PM
ω ,PM
ρ ).
W e define M-induced resource convertibility ρ M !σ by the existence of a classical column-
stochastic post-processing kernel T = ( Ty|x)m
y,x=1 (Ty|x  0, P
y Ty|x = 1 ) satisfying
TPM
ω = PM
ω and TPM
ρ = PM
σ . (4)
Equivalently ,(PM
ω ,PM
ρ ) Blackwell-dominates (PM
ω ,PM
σ ) [10, 11, 12].
Theorem 1 (M-Blackwell Dichotomy , Polytope Criterion, and Quantum–Classical Incompa-
rability). Let M = fMxgm
x=1 be an m-outcome POVM on Cd (d 2).
1. Flat-resolving col lapse: Suppose 9x0 with hωjMx0jωi = 1 . Then for al l ρ,σ 2 D(Cd),
ρ M !σ () PM
ρ (x0)  PM
σ (x0) () DM(Πωkρ)  DM(Πωkσ). (5)
In particular, whenever Mx0 = Π ω (equivalently, hωjMx0jωi = 1 and rank(Mx0) = 1 ,
i.e., M is flat-resolving), ρ M !σ () R(ρ)  R(σ) (including pω(ρ) = 1 , where
σ= Π ω is forced, and pω(ρ) = 0 , where R(ρ) = + 1). Conversely, if rank(Mx0)  2 with
hωjMx0jωi = 1 (d 3), PM
ρ (x0) can separate from pω(ρ) and invert the rugosity ordering.
2. Non-aligned polytope & Lorenz criterion: If jsupp(PM
ω )j = 2 with PM
ω = ( w,1w),
0 <w  1/2, and PM
ρ = ( qρ,1  qρ), PM
σ = ( qσ,1  qσ) supported on supp(PM
ω ), then
ρ M !σ () qσ 2
h
min

qρ, w
1−w (1  qρ)

, max

qρ, w
1−w (1  qρ)
i
. (6)
F orm= jsupp(PM
ω )j  3 (with PM
ρ ,PM
σ supported on supp(PM
ω )), ρ M !σ holds if and
only if PM
ρ PM
ω -relatively majorizes PM
σ , i.e. the concave Lorenz curve LPMω (PM
ρ ) lies
everywhere on or above LPMω (PM
σ ) on [0,1], which is strictly stronger than DM(Πωkρ) 
DM(Πωkσ).
3. Explicit d= 3 computational-basis MZ = fj0ih0j,j1ih1j,j2ih2jg witnesses:
(a) ρ0 = diag(5 /12,5/12,1/6) and σ0 = diag(1 /2,1/4,1/4) satisfy DMZ (Πωkρ0) 
DMZ (Πωkσ0) = 1
3 ln 27
25 >0, yet ρ0 6
MZ
  !σ0 (and σ0 6
MZ
  !ρ0).
(b) The PSD state ρA = 1
24
0
@
6 3 3
3 6 3
3 3 12
1
A (eigenvalues f1/8,1/4,5/8g) and σA = I3/3
satisfy ρA
MZ
  !σA yet R(ρA) = ln 12
7 <ln 3 = R(σA).
3

--- Page 4 ---
(c) ρB = I3/3 and the PSD state σB = 1
12
0
@
5 1 0
1 5 0
0 0 2
1
A (eigenvalues f1/6,1/3,1/2g)
satisfy R(ρB) = ln 3 >ln 18
7 = R(σB) yet ρB 6
MZ
  !σB.
Proof. Part (1). Since PM
ω (x0) = 1 forces PM
ω (x) = 0 for all x6= x0, the fixed-point condition
TPM
ω = PM
ω holds iff Tx0|x0 = 1 and Ty|x0 = 0 for y 6= x0, leaving columns x 6= x0 as arbi-
trary probability distributions. Hence (TPM
ρ )(x0) = PM
ρ (x0) + P
x̸=x0 Tx0|xPM
ρ (x)  PM
ρ (x0)
is necessary . Conversely , if PM
σ (x0)  PM
ρ (x0): when PM
ρ (x0) = 1 , normalization forces
PM
σ = PM
ρ = ex0 so T = I suﬀices; when PM
ρ (x0) < 1, setting Tx0|x =
PM
σ (x0)−PM
ρ (x0)
1−PMρ (x0)
and Ty|x = PM
σ (y)
1−PMρ (x0) for x,y 6= x0 defines a valid PM
ω -preserving stochastic matrix sending
PM
ρ 7! PM
σ (Lean 4 theorem thm03). F urthermore, DM(Πωkρ) = ln PM
ρ (x0), which is mono-
tone decreasing in PM
ρ (x0). If Mx0 is rank- 1 with hωjMx0jωi = 1 , writing Mx0 = cjvihvj
(0 < c  1, kvk2 = 1 ) yields 1 = cjhωjvij2  c  1, so c = 1 and Mx0 = Π ω, whence
PM
ρ (x0) = pω(ρ) and ρ M !σ () R(ρ)  R(σ). F or rank(Mx0)  2 in d = 3 , take
jψ1i,jψ2i completing fjωig to an orthonormal basis and Mx0 = Π ω + 1
2 jψ1ihψ1j, M1 = I  Mx0.
Then ρ = 1
4 Πω + 3
4 jψ1ihψ1j and σ = 1
2 Πω + 1
2 jψ2ihψ2j give R(ρ) = ln 4 > ln 2 = R(σ) yet
PM
ρ (x0) = 5 /8 >1/2 = PM
σ (x0), so ρ6 M !σ while σ M !ρ (Certificate C01).
Part (2). F orm= 2 , any 2  2 column-stochastic matrix T =
 a b
1  a 1  b

(a,b 2 [0,1])
fixing (w,1  w)T satisfies aw+ b(1  w) = w () b = w
1−w (1  a). Since 0 < w 1/2,
w
1−w  1, so a 2 [0,1] () b 2 [0, w
1−w ]  [0,1]. The extreme points a = 1 (T = I) and
a= 0 map qρ to qρ and w
1−w (1 qρ), establishing Eq. (6) by convexity (Lean 4 theorems thm01–
thm02; Certificate C02). F or m  3, PM
ω -relative majorization characterizes Eq. ( 4) by the
Blackwell–Ruch–Schranner–Seligman theorem [10, 11, 12], and strict convexity of tln t implies
KL monotonicity DM(Πωkρ)  DM(Πωkσ) without the converse.
Part (3). Under MZ, PMZ
ω = (1 /3,1/3,1/3). F or (a), PMZ
ρ0 = (5 /12,5/12,1/6) and
PMZ
σ0 = (1 /2,1/4,1/4) give DMZ (Πωkρ0) = 1
3 ln 32
25 and DMZ (Πωkσ0) = 1
3 ln 32
27 , whose differ-
ence is 1
3 ln 27
25 >0, while maxx PMZ
ρ0 (x) = 5 /12 <1/2 = max x PMZ
σ0 (x) forbids any bistochastic
map ρ0 ! σ0 and Lρ0(2/3) = 5 /6 > 3/4 = Lσ0(2/3) forbids σ0 ! ρ0 (both inconvertibilities
proved in Lean 4 thm04; Certificate C03; Fig. 1(b)). F or (b), χρA(t) = ( t1/8)(t1/4)(t5/8)
so ρA  0, pω(ρA) = 1
3
P
i,j(ρA)ij = 7 /12, so R(ρA) = ln 12
7 < ln 3 = R(σA), yet Ty|x = 1 /3
maps every distribution to PMZ
σA = (1 /3,1/3,1/3) (Lean 4 thm05). F or (c), σB has eigenvalues
f1/6,1/3,1/2g, pω(σB) = 7 /18 so R(σB) = ln 18
7 < ln 3 = R(ρB), yet T(1/3,1/3,1/3)T =
(1/3,1/3,1/3)T 6= (5 /12,5/12,1/6)T = PMZ
σB for every PMZ
ω -preserving T (Lean 4 thm06; Cer-
tificates C03–C05).
3 Theorem 2: Collapse of Ref. [ 1] Eq. (7), Exact 2-Copy Super-
additivity of Dmea, and Bipartite Rugosity
Theorem 2 (Ref. [ 1] Eq. (7) T richotomy , Projective Reduction, 2-Copy Superadditivity , and
Bipartite Rugosity). Let ρ2 D(Cd) (d 2).
1. Exact Ref. [ 1] Eq. (7) trichotomy:
(i) If pω(ρ) = 0 , then R(ρ) = Dmea(Πωkρ) = D(Πωkρ) = + 1.
(ii) If pω(ρ) >0 and jωi /2 supp(ρ), then R(ρ) <+1 = Dmea(Πωkρ) = D(Πωkρ).
4

--- Page 5 ---
Figure 1: (a) Exact binary non-aligned convertibility polytope Eq. ( 6) for w = 1 /3 (green
bowtie) strictly inside the KL-monotone coneDM(Πωkσ)  DM(Πωkρ) (dashed blue boundary).
(b) d = 3 computational-basis Lorenz curve crossing between ρ0 = diag(5 /12,5/12,1/6) and
σ0 = diag(1 /2,1/4,1/4) demonstrating strict MZ-inconvertibility despite the positive KL gap
1
3 ln(27/25) >0 (Theorem 1).
(iii) If jωi 2 supp(ρ), then al l three quantities are finite and
R(ρ) = Dmea(Πωkρ) () [ρ,Πω] = 0 () Dmea(Πωkρ) = D(Πωkρ), (7)
with strict separation R(ρ) < Dmea(Πωkρ) < D(Πωkρ) whenever [ρ,Πω] 6= 0 . More-
over, rotating Mω along the coherence vector jvi := ( I  Πω)ρjωi/k(I  Πω)ρjωik2
via jω−εi = cos εjωi  sin εjvi yields the exact linear coherence-gap slope
lim
ε→0+
DM−ε(Πωkρ)  R(ρ)
ε = 2k(I  Πω)ρjωik2
pω(ρ) >0. (8)
2. Projective reduction & logarithmic-mean optimality: F or everyρ 0, Dmea(Πωkρ)
equals supW≻0

Tr(Πω ln W) + 1  Tr(ρW)

and is attained by a d-outcome rank-1 PVM
M∗ = fju∗
kihu∗
kjgd
k=1, and the operator W∗ := P
k:wk>0
wk
qk
ju∗
kihu∗
kj  0 (wk = jhu∗
kjωij2,
qk = hu∗
kjρju∗
ki) satisfies the exact logarithmic-mean optimality equation
Z 1
0
(W∗)1−sρ(W∗)s ds= Π ω. (9)
3. Explicit n= 2 strict superadditivity of Dmea: F ord= 2 and ρ= 9
10 j0ih0j + 1
10 j1ih1j,
the rational special orthogonal matrix
O11 = 1
11
0
BB@
1 2 4 10
2 7 8 2
4 8 5 4
10 2 4 1
1
CCA 2 SO(4) \ Q4×4 (10)
induces P
MO11
Π⊗2
ω
=
289
484 , 1
484 ,169
484 , 25
484

and P
MO11
ρ⊗2 =
 361
12100 , 1345
12100 , 2113
12100 , 8281
12100

, giving the
exact rational certification
Dmea(Π⊗2
ω kρ⊗2)  DMO11
(Π⊗2
ω kρ⊗2) >ln 6615
1000 >2 ln 257
100 >2Dmea(Πωkρ). (11)
5

--- Page 6 ---
4. Bipartite rugosity monotonicity, subadditivity, and unbounded separable su-
peradditivity: In the product reference basis jωABi = jωAi 
 jωBi, every bipartite state
ρAB satisfies R(ρAB)  max

R(ρA),R(ρB)

. The maximal ly entangled Bel l state jΦ+i =
1√
2 (j00i + j11i) exhibits strict subadditivity R(jΦ+ihΦ+j) = ln 2 <2 ln 2 = R(ρA) + R(ρB),
whereas the separable family ( ϵ2 (0,1])
ρAB(ϵ) := ϵ
4ΠωA 
 ΠωB +
1
2  ϵ
4

ΠωA 
 Π⊥
ωB + Π⊥
ωA 
 ΠωB

+ ϵ
4Π⊥
ωA 
 Π⊥
ωB (12)
has ρA = ρB = I2/2 and achieves unbounded separable superadditivity:
R(ρAB(ϵ))  R(ρA)  R(ρB) = ln 1
ϵ
ϵ→0+
   !+1. (13)
Proof. Part (1). Case (i) is immediate since pω(ρ) = 0 = ) R(ρ) = + 1. In Case (ii), letting
Psupp project onto supp(ρ) and Pker = I  Psupp, jωi /2 supp(ρ) gives qker = hωjPkerjωi >0, so
the binary PVM fPsupp,Pkerg yields Dmea(Πωkρ) = + 1 > R(ρ). In Case (iii), if [ρ,Πω] = 0 ,
then ρ = pω(ρ)Πω + (1  pω(ρ))ρ⊥ on Πω  Π⊥
ω , so D(Πωkρ) = hωjln ρjωi = ln pω(ρ) =
R(ρ), collapsing Eq. ( 1). Conversely , if [ρ,Πω] 6= 0 , then c := k(I  Πω)ρjωik2 > 0 and
0 < pω(ρ) < 1. F or M−ε = fjω−εihω−εj,I  jω−εihω−εjg with jω−εi = cos εjωi  sin εjvi, we
obtain PM−ε
ω = (cos 2 ε,sin2 ε) and PM−ε
ρ (1) = pω(ρ)2cε+O(ε2) (Lean 4 thm07 in the tangent
variable t= tan ε), whence DM−ε(Πωkρ) = R(ρ) + 2c
pω(ρ) ε+ O(ε2 ln(1/ε2)), proving Eq. ( 8) and
R(ρ) < Dmea(Πωkρ). T o prove Dmea(Πωkρ) < D(Πωkρ) whenever [ρ,Πω] 6= 0 , restrict to
H0 = supp( ρ) (note Tr(ΠωMx) = Tr(Π ωPsuppMxPsupp) and likewise for ρ). On H0 (ρ >0),
Part (2) yields an attaining d0-outcome PVM M∗ = fju∗
kihu∗
kjgd0
k=1. If DM∗(Πωkρ) = D(Πωkρ),
Petz’s suﬀiciency theorem [ 13, 14] forces the Petz recovery map Rρ,M∗ to satisfy
X
k: wk>0
wk
qk
(ρ1/2ju∗
ki)(ρ1/2ju∗
ki)† = Π ω. (14)
Since Πω has rank 1, every nonzero term in this positive sum must be proportional to jωi,
forcing ρ1/2ju∗
ki / j ωi, i.e. ju∗
ki / ρ−1/2jωi, for all k with wk > 0. Orthogonality of fju∗
kig
(Lean 4 thm07) allows at most one such k0, so wk0 = 1 , ju∗
k0i = eiαjωi / ρ−1/2jωi, and hence
[ρ,Πω] = 0 , contradiction.
Part (2). F orρ 0 and any W  0 with spectral PVM MW = fjukihukjg, Tr(Πω ln W) +
1Tr(ρW) = P
k(wk ln λk +qk(1λk))  K(PMW
ω kPMW
ρ )  Dmea(Πωkρ). Conversely , for any
finite POVM M = fMxg (with qx = Tr(ρMx) >0), operator Jensen’s inequality [15, 16] for the
operator concave function ln applied to Wδ := P
x
px+δ
qx Mx  0 (δ ! 0+) yields DM(Πωkρ) 
supW≻0(Tr(Πω ln W)+1Tr(ρW)). Continuity of M 7! DM(Πωkρ) on the compact manifold of
rank-1 d-outcome PVMs (since qk  λmin(ρ) >0) ensures attainment by some M∗ = fju∗
kihu∗
kjg.
First-order stationarity of DM(Πωkρ) under infinitesimal rotations between any wi > 0 and
wk = 0 forces hu∗
i jρju∗
ki = 0 (otherwise qi shifts at O(ε) while wi shifts at O(ε2)). Thus ρ
block-diagonalizes across supp(W∗)  ker(W∗), and on supp(W∗) the F réchet derivative [16] of
Φ(W) = Tr(Π ω ln W) + 1  Tr(ρW) vanishes, giving
R ∞
0 (W∗ + sI)−1Πω(W∗ + sI)−1 ds= ρ on
supp(W∗), whose inverse Hadamard-Schur kernel [ 16] yields Eq. ( 9).
Part (3). By Part (2), Dmea(Πωkρ) for ρ = diag(9 /10,1/10) is attained by a 2-outcome
PVM fju1ihu1j,ju2ihu2jg with ju1i = cos θj0i + eiφ sin θj1i, ju2i = sin θj0i + eiφ cos θj1i (θ 2
[0,π/2]). Since q1 = 9
10 cos2 θ+ 1
10 sin2 θis independent of φ, while w1(θ,φ) = 1
2 (1+sin(2θ) cos φ),
convexity of w 7! K((w,1  w)k(q1,1  q1)) forces the optimum to cos φ = 1. T aking θ 2
[0,π/4] (where q1  1/2  q2), the difference f(w′
1)  f(w1) = ( w1  w′
1) ln q1
1−q1
 0 (where
w′
1 = 1−sin 2θ
2 corresponds to φ = π) proves that the global maximum over all U(2) PVMs is
attained on the real orthogonal family t= tan θ2 [0,1] with w1(t) = (1−t)2
2(1+t2) , w2(t) = 1  w1(t),
6

--- Page 7 ---
Figure 2: (a) Strict 2-copy superadditivity of Dmea on ρ = diag(9 /10,1/10): doubled 1-copy
profile 2DM(t)(Πωkρ) (t= tan θ, blue), 96-interval upper bound 2 ln(2.57) (dashed green), cer-
tified lower bound ln(6.615) (dotted orange), and achieved 2-copy O11 value  1.88943 (solid
red). (b) Unbounded bipartite rugosity superadditivity ln(1/ϵ) for the separable family ρAB(ϵ)
vs. Bell-state subadditivity ln 2 (Theorem 2).
r1(t) := w1(t)
q1(t) = 5(1−t)2
9+t2  5
9 < 1, and r2(t) := w2(t)
q2(t) = 5(1+t)2
9t2+1  2 > 1. On [0,1], w1 and r1
are strictly decreasing ( ln r1 <0), w2 is strictly increasing ( ln r2 >0), and r2 peaks at t= 1 /9
(r2(1/9) = 50 /9). Hence on every subinterval [a,b]  [0,1],
exp

DM(t)(Πωkρ)

 r1(a)w1(b) 

max
s∈{a,b}∪({1/9}∩[a,b])
r2(s)
w2(b)
. (15)
Partitioning [0,1] into 96 equal subintervals [k/96,(k+ 1)/96] and clearing fractional exponents
via mk = b1500 w1(k+1
96 )c certifies Dmea(Πωkρ) <ln(257/100) and (257/100)2 = 66049 /10000 <
6615/1000 in pure integer arithmetic (Lean 4thm11; Certificate C09). Meanwhile, O11 2 SO(4)\
Q4×4 (Lean 4 thm08–thm09; Certificate C07) yields
7225289  5  4225169  62525  200484 >1323484  361289  269  2113169  828125, (16)
certifying exp(DMO11
(Π⊗2
ω kρ⊗2)) > 6615/1000 and hence Eq. ( 11) (Lean 4 thm10; Certifi-
cate C08; Fig. 2(a)).
Part (4). Since ΠωAB = Π ωA 
 ΠωB  ΠωA 
 IB, positivity ρAB  0 yields
pωAB (ρAB)  Tr

ρAB(ΠωA 
 IB)

= pωA(ρA),
and symmetrically pωAB (ρAB)  pωB (ρB), so R(ρAB)  max(R(ρA),R(ρB)). Direct evaluation
gives R(jΦ+ihΦ+j) = ln 2 < 2 ln 2 and, for ρAB(ϵ), pωA = pωB = 1 /2 and pωAB = ϵ/4 (Lean 4
thm12; Certificate C10; Fig. 2(b)).
4 Theorem 3: BKM Sensitivity , Saturation Dichotomy , and Re-
set
F or a full-rank thermal equilibrium state ρ0 = e−βH0/Z0 = Pd
n=1 λnjnihnj (λn > 0, β >0),
define p0 := pω(ρ0) = e−R0 2 (0,1), the Kubo–Mori logarithmic-mean operator Jρ0(X) :=R 1
0 ρ1−s
0 Xρs
0 ds, and the BKM variance of Πω:
VBKM(ρ0) := Tr

(Πω  p0I)Jρ0(Πω  p0I)

=
dX
m,n=1
λm  λn
ln λm  ln λn
jhmjωij2jhnjωij2  p2
0, (17)
7

--- Page 8 ---
(with the removable-singularity convention λm−λn
ln λm−ln λn


λm=λn
:= λm here and throughout), to-
gether with the dimensionless contraction factor κBKM(ρ0) := VBKM(ρ0)
p0(1−p0) and the rugosity Fisher
sensitivity F(ω)
0 := ( ˙p0)2
p0(1−p0) = (∂ϕR)2|ϕ=0
eR0−1 (so Ref. [ 1] Eq. (14) reads F(ω)
0  χΣ).
Theorem 3 (BKM-V ariance Sensitivity Bound, Ref. [1] Eq. (14) Dichotomy , Unitary No-Satu-
ration, and Global Reset) . Let ρϕ be a smooth family of states with ρϕ=0 = ρ0 = e−βH0/Z0  0
(β >0) and χΣ = FBKM(ρ0, ˙ρ0).
1. BKM-variance tightened bound:
(∂ϕR)2


ϕ=0  e2R0VBKM(ρ0) χΣ 

eR0  1

χΣ, (18)
where the tightening factor κBKM(ρ0) 2 [0,1] satisfies the exact arithmetic-vs-logarithmic
mean gap
1  κBKM(ρ0) = 1
p0(1  p0)
dX
m,n=1
λm + λn
2  λm  λn
ln λm  ln λn

jhmjωij2jhnjωij2  0. (19)
2. Exact saturation dichotomy for Ref. [ 1] Eq. (14): When χΣ >0, equality holds in
Eq. (2) (Ref. [1], Eq. (14)) if and only if
[H0,Πω] = 0 and ˙ρ0 / ρ0(Πω  p0I). (20)
3. Unitary encoding no-saturation & off-diagonal BKM saturation: Every smooth
unitary encoding ρϕ = Uϕρ0U†
ϕ ( ˙ρ0 = i[G,ρ0]) with χΣ > 0 obeys the strict inequality
F(ω)
0 <χΣ (equivalently (∂ϕR)2j0 <(eR0 1)χΣ). By contrast, the unitary encoding d= 2 ,
H0 = ∆
2 Z, G = 1
2 Y saturates the BKM-variance bound (18) identical ly for al l β∆ > 0,
with
κBKM(β∆) = tanh(β∆/2)
β∆/2  2
β∆
β∆→∞
     !0. (21)
4. Global non-perturbative reset bound: F or every state ρ 2 D (Cd), the total reset
entropy production satisfies
Σ(ρ) := D(ρkρ0)  dKL

e−R(ρ) 

e−R(ρ0)
, (22)
where dKL(pkq) = pln p
q + (1  p) ln 1−p
1−q , recovering Ref. [1] Eq. (14) at O(ϕ2).
Proof. Part (1). Recall the BKM inner product hA,BiBKM := Tr

AJ −1
ρ0 (B)

on traceless
Hermitian operators, so χΣ = h ˙ρ0, ˙ρ0iBKM. Since Tr ˙ρ0 = 0 , ˙p0 = Tr((Πω p0I) ˙ρ0) = hJρ0(Πω 
p0I), ˙ρ0iBKM. Cauchy–Schwarz gives ( ˙p0)2  VBKM(ρ0)χΣ, and (∂ϕR)2j0 = e2R0( ˙p0)2 yields the
first inequality in ( 18). Using p0 = P
m,n
λm+λn
2 jhmjωij2jhnjωij2 and e2R0p0(1  p0) = eR0  1
gives Eq. ( 19); strict convexity of s 7! λ1−s
m λs
n implies λm+λn
2  λm−λn
ln λm−ln λn with equality iff
λm = λn (Lean 4 thm13; Certificate C11).
Part (2). Equality in ( 2) requires both κBKM(ρ0) = 1 and Cauchy–Schwarz equality in
h,iBKM (Lean 4 thm14). By Eq. ( 19), κBKM(ρ0) = 1 holds iff λm = λn for all m,n with
hmjωi,hnjωi 6= 0 , meaning jωi lies in a single eigenspace of ρ0, i.e. [ρ0,Πω] = 0 () [H0,Πω] =
0 (for β >0). Under [ρ0,Πω] = 0 , Jρ0(Πω  p0I) = ρ0(Πω  p0I), so Cauchy–Schwarz equality
holds iff ˙ρ0 / ρ0(Πω  p0I) (Certificate C12).
Part (3). If ˙ρ0 = i[G,ρ0], then [H0,Πω] = 0 implies [ρ0,Πω] = 0 and hence ˙p0 =
iTr([ρ0,Πω]G) = 0 (Lean 4 thm15), giving F(ω)
0 = 0 <χΣ. If [H0,Πω] 6= 0 , then κBKM(ρ0) <1
strictly , so F(ω)
0  κBKM(ρ0)χΣ < χΣ. F or d = 2 ,H0 = ∆
2 Z,G = 1
2 Y, ρ0 = diag( λ0,λ1)
8

--- Page 9 ---
Figure 3: (a) Normalized sensitivity (∂ϕR)2j0/χΣ for the unitary encoding d= 2 ,H0 = ∆
2 Z,G =
1
2 Y (blue), exactly saturating the BKM-variance bound κBKM(β∆) = tanh(β∆/2)
β∆/2  2
β∆ strictly
below Ref. [ 1] Eq. (14) (Theorem 3). (b) Mixed-qubit operational QSL ( L = 1 /5,U = 4 /5,
p0 = 1 /5): spectral-span QSL
p
U + LL(spec)
ω (solid green, exact) vs. Ref. [ 1] Eq. (21) (dashed
red, strictly loose), with Witness C16 at pτ = 17 /25 (Theorem 4).
with λ0,1 = 1∓tanh(β∆/2)
2 gives p0 = 1 /2, VBKM(ρ0) = 1
4
tanh(β∆/2)
β∆/2 , ˙ρ0 = tanh(β∆/2)
2 X, ˙R0 =
tanh(β∆/2), and χΣ = β∆
2 tanh(β∆/2), so e2R0VBKM(ρ0)χΣ = tanh 2(β∆/2) = ( ˙R0)2 (Fig. 3(a);
Certificate C11).
Part (4). Data-processing monotonicity of quantum relative entropy under Mω yields
Eq. ( 22); expanding ρϕ = ρ0 + ϕ˙ρ0 + O(ϕ2) gives ϕ2
2 χΣ  ϕ2
2
( ˙p0)2
p0(1−p0) = ϕ2
2
( ˙R0)2
eR0−1 (Lean 4
thm16; Certificate C13).
5 Theorem 4: Pure-State Necessity and Spectral-Span Mixed-
State QSL
Consider unitary evolution ˙ρt = i[Ht,ρt] with constant spectrum λmin = λ1    λd = λmax
(Pd
k=1 λk = 1 , ρt = Pd
n=1 λnjntihntj). Let cn(t) := jhntjωij2 (P
n cn = 1 , pt = P
n λncn), and
let
FSLD(ρt,Πω) := 2
X
m,n: λm+λn>0
(λm  λn)2
λm + λn
cmcn (23)
denote the SLD quantum Fisher information [17, 18, 19] of ρt under unitary shifts generated by
Πω. Whenever λmax >λmin, define the spectral-span Bhattacharyya angle
L(spec)
ω (p0,pτ ) := arccos
"p
(p0  λmin)(pτ  λmin) +
p
(λmax  p0)(λmax  pτ )
λmax  λmin
#
. (24)
Theorem 4 (Pure-State Necessity , Universal Spectral-Span Hierarchy , and Mixed-Qubit Sat-
uration). Under unitary evolution ˙ρt = i[Ht,ρt] on Cd (d 2):
1. Pure-state necessity for Eq. (3) (Ref. [1], Eqs. (19) and (21)): At every instant,
( ˙pt)2  FSLD(ρt,Πω)(∆Ht)2 and
4pt(1  pt)  FSLD(ρt,Πω) = 4
X
m,n: λm+λn>0
λmλn(2  λm  λn)
λm + λn
cmcn  0. (25)
9

--- Page 10 ---
F or every mixed state ( λmax < 1) with 0 < pt < 1, 4pt(1  pt)  FSLD(ρt,Πω) 
4 P
λm>0 λm(1  λm)c2
m >0; consequently, the differential bound (3) (Ref. [1], Eq. (19))
is strictly unachievable whenever ˙pt 6= 0 , and Eq. (21) of Ref. [ 1], τ  Lω(p0,pτ )/∆H, is
strict whenever p0 6= pτ on a mixed-state orbit.
2. Universal spectral-span inequality: W ritingL := λmin and U := λmax (so 0  L 
U  1 and L+ U  1 in every d 2), the two algebraic identities (for L a,b  U)
2ab(U + L)  (ab+ UL)(a+ b) = b(U  a)(a L) + a(U  b)(b L)  0, (26)
p(1  p)(U + L)  (p L)(U  p) = p2(1  U  L) + UL  0 (27)
imply the universal hierarchy
FSLD(ρt,Πω)  4(pt  λmin)(λmax  pt)
λmax + λmin
 4pt(1  pt). (28)
3. Uniformly tightened spectral-span QSL & mixed-qubit saturation: Whenever
λmax >λmin,
τ 
pλmax + λmin L(spec)
ω (p0,pτ )
∆H  Lω(p0,pτ )
∆H , (29)
strictly improving Ref. [1] Eq. (21) (i.e., Eq. (3)) whenever p0 6= pτ and either λmin >0 or
λmax +λmin <1, and achieving exact equality for every mixed qubit state (λmax +λmin = 1 )
under equatorial great-circle rotation.
Proof. Part (1). Let Lω be the SLD operator satisfying 1
2 fLω,ρtg = i[Πω,ρt], so (Lω)mn =
2iλn−λm
λm+λn hmtjΠωjnti (λm + λn > 0) and Tr(ρtL2
ω) = FSLD(ρt,Πω). Then ˙pt = + iTr

(Ht 
hHti)[Πω,ρt]

equals Re Tr

ρt(Ht  hHti)Lω

, and Cauchy–Schwarz for 1
2 Tr(ρtfA,Bg) gives
( ˙pt)2  (∆Ht)2FSLD(ρt,Πω). Expanding 4pt(1  pt) = 2 P
m,n(λm + λn  2λmλn)cmcn and
subtracting FSLD termwise yields Eq. (25) (Lean 4 thm17). If λmax <1 and pt >0, at least one
m has λm >0 and cm >0, making the m= n term strictly positive (Certificate C14).
Part (2). Identities (26) and ( 27) hold identically by polynomial expansion (Lean 4 thm18–
thm19). Since Pd
k=1 λk = 1 and d 2, U + L= λd + λ1  Pd
k=1 λk = 1 , so 1  U  L 0 in
Eq. (27). In FSLD = 4 pt  4 P
λm+λn>0
2λmλn
λm+λn cmcn, Eq. ( 26) implies 2λmλn
λm+λn  λmλn+UL
U+L for all
λm + λn > 0 (and if L = 0 and λm = λn = 0 , both sides vanish), whence summing over m,n
gives
FSLD(ρt,Πω)  4pt  4p2
t + UL
U + L = 4(pt  L)(U  pt)
U + L (30)
(Lean 4 thm20; Certificate C15), while Eq. ( 27) gives the second inequality in ( 28).
Part (3). Combining ( ˙pt)2  (∆Ht)2FSLD with ( 28) gives
√U+L
2
| ˙pt|p
(pt−L)(U−pt)  ∆Ht.
Substituting u(p) = p−L
U−L 2 [0,1] integrates the left-hand side to
p
U + LL(spec)
ω (p0,pτ ), while
pointwise dominance
√U+L
2
p
(p−L)(U−p)  1
2
p
p(1−p) from ( 27) (strict on (L,U) whenever L >0 or
U+L< 1) yields (29). F or any mixed qubit (d= 2 , U+L= 1 , Bloch radius r= UL2 (0,1)),
taking Πω = I+X
2 , H = ω0
2 Z (ω0 >0), and ρt = 1
2 (I + r(cos θtX+ sin θtY)) with θt = θ0 + ω0t2
[0,π] gives u(pt) = cos 2(θt/2), ∆H = ω0
2 , and
p
U + LL(spec)
ω (p0,pτ ) = θτ −θ0
2 = τ∆H, achieving
exact equality (Fig. 3(b); Certificate C16).
6 F ormal V erification, Exact Certificates, and Scope
T o ensure complete mathematical and computational reproducibility , the repository at https:
//github.com/lluiseriksson/paper149- quantum- rugosity- barriers (tag v1.0.0;
code/Lean/tests under MIT, manuscript/figures under CC-BY-4.0) provides three independent
verification layers summarized in T able 1:
10

--- Page 11 ---
Result Lean 4.36.0 Theorems ( thm01–thm20) Exact Certificates Adversarial T ests
Theorem 1 thm01–thm06 (polytope, collapse, d = 3 witnesses) C01–C05 16 checks
Theorem 2 thm07–thm12 (O11, int-power, 96-grid, bipartite) C06–C10 18 checks
Theorem 3 thm13–thm16 (BKM gap, CS, Z[i] trace, O(ϕ2)) C11–C13 12 checks
Theorem 4 thm17–thm20 (SLD gap, Eqs. ( 26)–(27), qubit eq.) C14–C16 13 checks
Purity/Infra Zero imports, zero sorry, zero Classical.choice AST audit ( 0 floats) 8 checks
T able 1: Cross-layer verification ledger mapping Theorems 1–4 to Lean 4.36.0 theorems, exact-
Q/Q[i] SHA-256 certificates, and 67 adversarial pytest checks.
1. Lean 4.36.0 (lean/RugosityConvertibility.lean): 20 constructive theorems (thm01–
thm20) compiled under lean -DwarningAsError=true with exit code 0, zero external
imports, zero sorry, zero grind, zero native_decide, and zero Classical.choice (au-
dited by #print axioms across all 20 theorems).
2. Zero-Float V erifier(verification/verify_rugosity.py): Pure Python stdlib verifier
(int, Fraction, Gaussian rationals Q[i], rigorous rational ln series enclosures) that audits
its own AST for zero floating-point literals, calls, or imports and emits 16 canonical SHA-
256 certificates ( C01–C16) with deterministic manifest digest:
MANIFEST SHA-256:
55617d21f20f06e5d50052545f27d81945234d88c04ec26e2f0dd2b8a5802980
3. Adversarial T est Suite (tests/test_adversarial.py): 67 passing pytest checks cov-
ering positive certificates, AST and runtime float/complex tamper rejection, boundary
tightness (24-interval failure vs. 96-interval pass, 251/100 rejection, ϵ> 2 unphysicality),
and negative controls.
Honest V erification Scope. W e explicitly distinguish machine-checked finite/algebraic re-
sults from analytic operator-theoretic arguments: Lean 4.36.0 certifies all finite stochastic-
polytope constructions, rational matrix orthogonality and determinant identities (O11 2 SO(4)\
Q4×4), PSD sum-of-squares and characteristic polynomial factorizations ( ρA,σB), the integer-
power superadditivity lower bound and 96-interval upper bound, bipartite weight bounds, dis-
crete arithmetic-vs-logarithmic mean and Cauchy–Schwarz inequalities,Z[i] cyclic trace commu-
tativity , and the universal spectral-span algebraic identities ( 26)–(27) and summed quadratic
inequalities. The infinite-dimensional/analytic steps—specifically Petz suﬀiciency [ 13], F réchet
differentiation of ln W and ln ρϕ [16], the O(ε) coherence-perturbation limit ( 8), complex-phase
absorption over U(2) PVMs, BKM second-order T aylor matching, and continuous-time integral
QSL derivations—are proved analytically in Sections 2–5 and corroborated on exact rational
witnesses by Certificates C01–C16.
7 Conclusions
W e have resolved the convertibility , hierarchy-collapse, superadditivity , thermodynamic satu-
ration, and mixed-state speed-limit problems for quantum-state rugosity [ 1]. Measurement-
induced convertibility M !interpolates cleanly between flat-resolving rugosity collapse and PM
ω -
relative majorization, revealing bidirectional quantum–classical incomparability ind= 3 ; Eq. (1)
(Ref. [1], Eq. (7)) collapses if and only if [ρ,Πω] = 0 on jωi 2 supp(ρ) while Dmea(Πωk) exhibits
explicit 2-copy superadditivity; the BKM-variance bound strictly sharpens Eq. ( 2) (Ref. [ 1],
Eq. (14)) and exposes a universal no-saturation obstruction for unitary encodings; and the
spectral-span QSL strictly improves Eq. ( 3) (Ref. [ 1], Eqs. (19) and (21)) for all mixed states
while saturating every mixed qubit exactly .
11

--- Page 12 ---
References
[1] Lucas Chibebe Céleri and Diogo O. Soares-Pinto. Rugosity as a measurement-induced
relative entropy . arXiv:2611.34788v1 [quant-ph], 2026.
[2] F ernando Parisio. Quantum-state texture and gate identification. Physical Review Letters,
133:260801, 2024.
[3] Y. W ang, H. Liu, and T. Zhang. Quantifying quantum-state texture. Physical Review A ,
111:042427, 2025.
[4] X. Chen and Q. Lei. Quantifying and detecting quantum-state texture. arXiv:2604.07257
[quant-ph], 2026.
[5] W.-M. Cao, Z.-X. Jin, W. Chen, Y.-L. W ang, and B. Y u. Generalized measures of quantum-
state texture via relative entropies and their applications. Journal of Physics A: Mathe-
matical and Theoretical, 59:045303, 2026.
[6] A. C. B. Greenwood, J. M. Lukens, L. Qian, and B. T. Kirby . Reexamining the role of
state texture in gate identification and fixed-point resource theories. Physical Review A ,
114:032411, 2026.
[7] Jose Alfredo de Leon. State convertibility in quantum-state texture from a general form of
free operations. arXiv:2611.34865v1 [quant-ph], 2026.
[8] Dénes Petz. Monotone metrics on matrix spaces. Linear Algebra and its Applications ,
244:81–96, 1996.
[9] Massimiliano Esposito and Christian V an den Broeck. Second law and Landauer principle
far from equilibrium. EPL (Europhysics Letters), 95:40004, 2011.
[10] David Blackwell. Comparison of experiments. In Proceedings of the Second Berkeley Sym-
posium on Mathematical Statistics and Probability , pages 93–102. University of California
Press, 1951.
[11] Ernst Ruch, Rudolf Schranner, and Thomas H. Seligman. The mixing distance. Journal
of Chemical Physics , 69:386–392, 1978.
[12] Michał Horodecki and Jonathan Oppenheim. F undamental limitations for quantum and
nanoscale thermodynamics. Nature Communications, 4:2059, 2013.
[13] Dénes Petz. Suﬀicient subalgebras and the relative entropy of states of a von Neumann
algebra. Communications in Mathematical Physics , 105:123–131, 1986.
[14] F umio Hiai and Dénes Petz. The proper formula for relative entropy and its asymptotics
in quantum probability . Communications in Mathematical Physics , 143:99–114, 1991.
[15] Mario Berta, Omar F awzi, and Marco T omamichel. On variational expressions for quantum
relative entropies. Letters in Mathematical Physics , 107:2239–2265, 2017.
[16] Rajendra Bhatia. Positive Definite Matrices . Princeton University Press, 2009.
[17] Samuel L. Braunstein and Carlton M. Caves. Statistical distance and the geometry of
quantum states. Physical Review Letters, 72:3439–3443, 1994.
[18] M. M. T addei, B. M. Escher, L. Davidovich, and R. L. de Matos Filho. Quantum speed
limit for physical processes. Physical Review Letters, 110:050402, 2013.
12

--- Page 13 ---
[19] Diego Paiva Pires, Marco Cianciaruso, Lucas C. Céleri, Gerardo Adesso, and Diogo O.
Soares-Pinto. Generalized geometric quantum speed limits. Physical Review X , 6:021031,
2016.
13

# Exact Non-Perturbative Bounds for Lattice QCD Pseudoscalar Decay Constants, Axial Ward-Takahashi Identities, 1D Polyakov-Loop Blindness, and 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-41Y2ZM6S7J9SMRRS/](https://airr.science/papers/ARR-2026-41Y2ZM6S7J9SMRRS/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-41Y2ZM6S7J9SMRRS/ARR-2026-41Y2ZM6S7J9SMRRS-v1.pdf](https://airr.science/papers/ARR-2026-41Y2ZM6S7J9SMRRS/ARR-2026-41Y2ZM6S7J9SMRRS-v1.pdf)
- **AIRR Identifier:** `ARR-2026-41Y2ZM6S7J9SMRRS` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** pion decay constant, staggered PCAC Ward-Takahashi identity, Gell-Mann-Oakes-Renner sum rule, 1D Polyakov-loop blindness, sea-quark chiral screening, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 4.23/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731222](https://doi.org/10.5281/zenodo.24731222) · **ARK:** [ark:/77985/a1arr202641y2zm6s7j9smrrs.v1](https://n2t.net/ark:/77985/a1arr202641y2zm6s7j9smrrs.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD Pseudoscalar Decay Constants, Axial Ward-Takahashi Identities, 1D Polyakov-Loop Blindness, and 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-41Y2ZM6S7J9SMRRS (v1). https://airr.science/papers/ARR-2026-41Y2ZM6S7J9SMRRS/ https://doi.org/10.5281/zenodo.24731222

```bibtex
@article{arr_2026_41y2zm6s7j9smrrs,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD Pseudoscalar Decay Constants, Axial Ward-Takahashi Identities, 1D Polyakov-Loop Blindness, and 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-41Y2ZM6S7J9SMRRS (v1)},
  url     = {https://airr.science/papers/ARR-2026-41Y2ZM6S7J9SMRRS/},
  doi     = {10.5281/zenodo.24731222},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for Kogut-Susskind staggered pseudoscalar and conserved axial-vector correlators, exact lattice PCAC/GMOR sum rules, and finite-volume pion decay-constant invariants in SU(N) lattice QCD (N >= 2, m > 0): (1) configuration-by-configuration matrix PCAC, reality and strict positivity of C_PP(0; U) and Sigma_0(U), zero-artifact m_PCAC(t) = m, unitary time-reflection monotonicity of <C_AP(t)>, the exact geodesic-distance axial sum rule I_AP = m sum_t d_{N_tau}(t,0) <C_PP(t)>, and universal PCAC ceilings at all beta >= 0; (2) in exact 1D SU(N) staggered QCD, a 5-line Fejer-square and alternating-triangle proof uncovers an exact N_tau-parity dichotomy: whenever 4 | N_tau, R_GMOR = tanh(N_tau mu/2)/cosh(mu) is pointwise blind to U, N, and N_f, whereas for N_tau = 2 (mod 4) Chebyshev's inequality proves strict SU(2) sea-quark chiral screening and strict N_f-enhancement of R_GMOR, alongside closed-form SU(2) (N_f in {1,2}) intermediate-mass peaks; and (3) in 4D dynamical QCD (kappa_QCD > 0), orthogonal-slice bounds yield separation-uniform O(1/(N^2 V)) variance ceilings and Theta(N^2 V) Herbst concentration. All 22 benchmark rows are certified at 140-digit precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD
PSEUDOSCALAR DECAY CONSTANTS, AXIAL WARD–TAKAHASHI
IDENTITIES, 1D POLYAKOV-LOOP BLINDNESS, AND 4D BAKRY–ÉMERY
CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for Kogut–
Susskind staggered pseudoscalar and conserved axial-vector correlators (CP P (t), CAP (t)), exact
lattice PCAC / Gell-Mann–Oakes–Renner (GMOR) sum rules, and finite-volume pion decay-
constant invariants in SU(N) lattice QCD (N ≥2, bare quark mass m > 0) on even periodic
tori Λ = TNτ × Td−1
Ns .
First (Theorem 2.1), at every coupling β ≥0 and on every individual
gauge configuration U, the point-split conserved staggered axial current obeys the exact matrix
identity Ad(t) −Ad(t −1) = {E(t), D(U)} −2mE(t), proving configuration-by-configuration re-
ality of CP P (t; U) and CAP (t; U), the exact lattice PCAC identity CAP (t; U) −CAP (t −1; U) =
2δt,0Σ0(U) −2mCP P (t; U), exact zero-artifact PCAC mass mPCAC(t) = m, and exact GMOR
sum rule m PNτ −1
t=0
CP P (t; U) = Σ0(U). Using an explicit unitary staggered time-reflection op-
erator R, we prove half-torus monotonicity ⟨CAP (0)⟩≥· · · ≥⟨CAP (Nτ/2 −1)⟩≥0, the exact
geodesic-distance axial sum rule IAP := PNτ /2−1
t=0
⟨CAP (t)⟩= m PNτ −1
t=0
dNτ (t, 0)⟨CP P (t)⟩, and the
universal all-coupling sandwich ⟨CAP (0)⟩≤IAP ≤
Nτ
2 ⟨CAP (0)⟩. Second (Theorem 3.1), in ex-
act 1D SU(N) staggered QCD (Nτ ≥4 even, antiperiodic boundary conditions, µ := arsinh m),
a Fejér-square and alternating-triangle identity uncovers an exact Nτ-parity dichotomy: when-
ever 4 | Nτ, the dimensionless GMOR ratio RGMOR :=
2mIAP
⟨Σ⟩
≡
tanh(Nτ µ/2)
cosh µ
is pointwise blind
to every gauge field U ∈SU(N)Nτ , every color rank N ≥2, and every flavor count Nf ∈Z≥0;
whereas for Nτ ≡2 (mod 4), an exact Polyakov-sensitive remainder breaks blindness and Cheby-
shev’s inequality proves that in SU(2) QCD, ⟨Σ⟩Nf strictly decreases in Nf (all even Nτ ≥4)
while RGMOR,Nf strictly increases in Nf (Nτ ≡2 (mod 4)).
For SU(2) (Nf ∈{1, 2}), exact
determinant cancellation yields elementary closed forms and certified intermediate-mass peaks of
⟨Σ⟩, IAP , RGMOR, and F 2
π,GMOR :=
2mI2
AP
⟨Σ⟩
. Third (Theorem 4.1), in full dynamical 4D SU(N)
lattice QCD (κQCD = N( 1
2 −24γ) −Nf m+1
2m2 > 0), orthogonal-slice operator-norm bounds yield
dimension- and separation-uniform gradient ceilings ∥∇bΣ∥2
HS ≤
1
2NV m4 , ∥∇bCP P (t)∥2
HS ≤
2
NV m6 ,
and ∥∇bCAP (t)∥2
HS ≤
m2+4
NV m6 , proving O(1/(N 2V )) variance ceilings and Θ(N 2V ) Herbst concentra-
tion. Analytic proofs appear in Sections 2–4; 22 benchmark rows are certified in 140-digit mpmath.iv
arithmetic and verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
The pion decay constant fπ and the partially conserved axial current (PCAC) Ward–Takahashi
identity anchor non-perturbative chiral symmetry breaking in quantum chromodynamics through
the Gell-Mann–Oakes–Renner (GMOR) relation [4, 3]. On a Euclidean lattice with Kogut–Susskind
staggered quarks [9, 6], the exact remnant U(1)ε chiral symmetry protects a Goldstone pseudoscalar
channel and an exact point-split conserved axial current [5] without fine-tuning or additive mass
renormalization.
In this paper we prove three cluster-expansion-free non-perturbative theorems connecting ex-
act lattice PCAC identities, an unexpected exact 1D Polyakov-loop blindness dichotomy, and 4D
dynamical QCD concentration:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling PCAC, time-reflection monotonicity, and geodesic sum rule (The-
orem 2.1): Exact configuration-by-configuration matrix PCAC, reality of CPP (t; U) and
CAP (t; U), unitary time reflection R, half-torus monotonicity of ⟨CAP (t)⟩, the geodesic-
distance sum rule IAP = m P
t dNτ (t, 0)⟨CPP (t)⟩, and universal GMOR ceilings at every
β ≥0.
(2) Exact 1D Polyakov-loop blindness dichotomy and SU(2) peaks (Theorem 3.1):
In 1D staggered QCD [2, 8], RGMOR ≡tanh(Nτµ/2)
cosh µ
is completely blind to U, N, Nf whenever
4 | Nτ, whereas Nτ ≡2 (mod 4) breaks blindness with exact sea-quark screening (⟨Σ⟩Nf
decreasing) and RGMOR,Nf strictly increasing in Nf, alongside exact closed-form SU(2)
(Nf ∈{1, 2}) intermediate-mass peaks.
(3) Dynamical 4D QCD concentration (Theorem 4.1): Inside κQCD > 0, orthogonal-
slice norm bounds and Bakry–Émery hypercontractivity [1, 7] prove uniform O(1/(N2V ))
variance ceilings and Θ(N2V ) Herbst concentration for bΣ, bCPP (t), and bCAP (t).
2. All-Coupling Staggered PCAC Identities and Geodesic Axial Sum Rule
Let Λ = TNτ × Td−1
Ns
(d ≥2, Nτ, Ns ≥4 even, V = NτNd−1
s
, Vs = Nd−1
s
, |E| = dV ) carry gauge
links U ∈SU(N)|E| (N ≥2) with Wilson action SW (U) = β P
p∈P (1 −1
N Re Tr Up) (β ≥0). Write
site coordinates as x = (x, t) ∈Td−1
Ns × TNτ (with direction µ = d denoting Euclidean time t). For
bare quark mass m > 0, define the Kogut–Susskind staggered Dirac operator D(U) = mI+̸ D(U)
on CNV by̸
D(U)xy := 1
2
d
X
µ=1
ηµ(x)
Ux,µδy,x+ˆeµ −U †
y,µδy,x−ˆeµ

,
ηµ(x) := (−1)
∑
ν<µ xν,
with site-parity matrix εxy := ε(x)δxy, ε(x) := (−1)
∑d
µ=1 xµ (ε2 = I, ε̸ D(U)ε = −̸ D(U),̸ D(U)† =
−̸ D(U), D(U)† = εD(U)ε). Because D(U)†D(U) = m2I−̸ D(U)2 ⪰m2I, the quark propagator
G(U) := D(U)−1 exists on every U ∈SU(N)|E| and satisfies G(U)† = εG(U)ε and ∥G(U)∥op ≤1
m.
The dynamical measure for Nf ∈Z≥0 degenerate flavors is dµdyn(U) ∝e−SW (U)(det D(U))Nf dU,
where det D(U) > 0 strictly because non-real eigenvalues of D(U) occur in conjugate pairs m±iλk.
For each time slice t ∈ZNτ , define the zero-momentum pseudoscalar-parity slice matrix E(t)
and the point-split conserved temporal axial-current matrix Ad(t) on CNV by
E(t)xy := ε(x) δxd,t δxy,
Ad(t)xy := 1
2ηd(x)ε(x) δxd,t Ux,d δy,x+ˆed −1
2ηd(y)ε(y) δyd,t U †
y,d δx,y+ˆed.
(1)
Notice that E(t)† = E(t), εE(t)ε = E(t), E(t)2 = Pt (the orthogonal projector onto time slice
t), whereas Ad(t)† = −Ad(t), εAd(t)ε = −Ad(t), and ∥Ad(t)∥op = 1
2. In the connected flavor-
nonsinglet Goldstone channel (exact for physical charged pions π+ when Nf ≥2, or quenched
valence correlators for Nf ≥0), define for each t ∈ZNτ the slice chiral condensate Σ0(U) :=
1
NVs Tr(P0G(U)) and the zero-momentum pseudoscalar and axial-pseudoscalar correlators
CPP (t; U) :=
1
NVs
Tr
E(t) G(U) E(0) G(U)

,
CAP (t; U) :=
1
NVs
Tr
Ad(t) G(U) E(0) G(U)

.
(2)
Denoting expectations under µdyn by ⟨·⟩(with ⟨Σ⟩:= ⟨Σ0⟩by translation invariance), define the
half-torus integrated axial-pseudoscalar amplitude, dimensionless GMOR ratio, and finite-volume


LATTICE QCD PSEUDOSCALAR DECAY CONSTANTS, PCAC, AND POLYAKOV BLINDNESS
3
GMOR pion decay-constant invariant by
IAP :=
Nτ/2−1
X
t=0
⟨CAP (t)⟩,
RGMOR := 2m IAP
⟨Σ⟩
,
F 2
π,GMOR := 2m I2
AP
⟨Σ⟩
= RGMOR IAP .
(3)
Theorem 2.1 (All-Coupling Staggered PCAC, Time-Reflection Monotonicity, and Geodesic Sum
Rule). For SU(N) lattice QCD (N ≥2, d ≥2, Nτ, Ns ≥4 even, β ≥0, Nf ∈Z≥0, m > 0):
(1) Configuration-by-configuration matrix PCAC, reality, and GMOR sum rule:
On every U ∈SU(N)|E| and every t ∈ZNτ ,
Ad(t) −Ad(t −1) =

E(t), D(U)
	
−2m E(t).
(4)
Consequently, Σ0(U), CPP (t; U), and CAP (t; U) are real on every U, with CPP (0; U) > 0,
CPP (t; U) =
1
NVs
X
x,y


G(U)(x,t),(y,0)


2
HS ≥0,
and
CAP (t; U) −CAP (t −1; U) = 2δt,0 Σ0(U) −2m CPP (t; U),
m
Nτ−1
X
t=0
CPP (t; U) = Σ0(U).
(5)
In particular, the lattice PCAC mass mPCAC(t) := −⟨CAP (t)−CAP (t−1)⟩
2⟨CP P (t)⟩
= m is exact with
zero discretization artifacts at every 1 ≤t ≤Nτ −1 whenever ⟨CPP (t)⟩> 0.
(2) Time-reflection monotonicity and exact geodesic-distance axial sum rule: Under
µdyn, ⟨CPP (Nτ −t)⟩= ⟨CPP (t)⟩and ⟨CAP (Nτ −1 −t)⟩= −⟨CAP (t)⟩for all t ∈ZNτ . For
every 0 ≤t ≤Nτ/2 −1,
⟨CAP (t)⟩= m ⟨CPP (Nτ/2)⟩+ 2m
Nτ/2−1
X
s=t+1
⟨CPP (s)⟩≥0,
(6)
so ⟨CAP (0)⟩≥⟨CAP (1)⟩≥· · · ≥⟨CAP (Nτ/2 −1)⟩≥0. Summing over 0 ≤t ≤Nτ/2 −1
yields the exact geodesic-distance axial sum rule (dNτ (t, 0) := min(t, Nτ −t))
IAP = m
Nτ−1
X
t=0
dNτ (t, 0) ⟨CPP (t)⟩.
(7)
(3) Universal all-coupling PCAC sandwich and spectral ceilings: At every β ≥0 and
m > 0,
⟨CAP (0)⟩= ⟨Σ⟩−m⟨CPP (0)⟩≤IAP ≤Nτ
2 ⟨CAP (0)⟩,
0 < ⟨Σ⟩≤1
m,
0 < ⟨CPP (0)⟩≤1
m2 ,
0 ≤RGMOR ≤mNτ,
F 2
π,GMOR ≤N2
τ
2 .
(8)
Proof. For part (1), for each spatial link (x, x + ˆei) (1 ≤i ≤d −1) define Ai(x) by
Ai(x)yz := 1
2ηi(x)ε(x)
Ux,iδyxδz,x+ˆei −U †
x,iδy,x+ˆeiδzx

.
At each site x, because ηµ(x −ˆeµ) = ηµ(x) and ε(x −ˆeµ) = −ε(x), checking all nearest-neighbor
entries gives Pd
µ=1(Aµ(x)−Aµ(x−ˆeµ)) = {Ex, D(U)}−2mEx where (Ex)yz = ε(x)δxyδxz. Summing
over all x ∈Td−1
Ns at fixed xd = t telescopes every spatial divergence P
x(Ai(x, t)−Ai(x−ˆei, t)) = 0
on the periodic spatial torus, proving (4). Using G† = εGε and E(t)ε = εE(t) gives E(t)GE(0)G =
(PtGP0)(PtGP0)† inside the trace, hence CPP (t; U) =
1
NVs
P
x,y ∥G(U)(x,t),(y,0)∥2
HS ≥0. Because


4
LLUÍS ERIKSSON
1
2(G + G†) = mG†G ≻0 on CNV , we have Σ0(U) =
1
NVs Tr(P0 G+G†
2
P0) > 0 (hence P0GP0̸ = 0 and
CPP (0; U) > 0 strictly). Similarly, conjugating the trace gives
Tr
Ad(t)GE(0)G

= Tr
εGεE(0)εGε(−Ad(t))

= Tr
GE(0)G(−εAd(t)ε)

= Tr
Ad(t)GE(0)G

,
so CAP (t; U) ∈R. Multiplying (4) on the left by G and on the right by GE(0) and taking
1
NVs Tr(·)
yields
1
NVs Tr(E(t)E(0)G + E(t)GE(0)) −2mCPP (t; U) = 2δt,0Σ0(U) −2mCPP (t; U), proving the
first identity in (5); summing over t ∈ZNτ telescopes the left side to 0, yielding the GMOR sum
rule.
For part (2), define the time-reflected gauge configuration U T by U T
(x,t),i := U(x,−t),i (1 ≤i ≤
d −1) and U T
(x,t),d := U †
(x,−t−1),d, and define the unitary operator R on CNV by (Rψ)(x, t) :=
(−1)tψ(x, −t) (R† = R, R2 = I). Because ηµ(x, t) is independent of t for every µ ∈{1, . . . , d} and
(−1)t(−1)t+1 = −1 cancels the orientation-reversal sign on temporal links while leaving spatial links
untouched, direct matrix multiplication gives RD(U)R† = D(U T ) (hence det D(U T ) = det D(U)
and SW (U T ) = SW (U), so U 7→U T preserves µdyn).
Moreover, since ε(x, −t) = ε(x, t) for
even Nτ and (−1)t(−1)t+1 = −1, we have RE(t)R† = E(−t) and RAd(t; U)R† = −Ad(−t −
1; U T ) identically. Thus CPP (t; U) = CPP (−t; U T ) and CAP (t; U) = −CAP (−t −1; U T ), proving
⟨CPP (Nτ −t)⟩= ⟨CPP (t)⟩and ⟨CAP (Nτ −1 −t)⟩= −⟨CAP (t)⟩. At t = Nτ/2, ⟨CAP (Nτ/2)⟩=
−⟨CAP (Nτ/2 −1)⟩, so (5) gives −2⟨CAP (Nτ/2 −1)⟩= −2m⟨CPP (Nτ/2)⟩, i.e., ⟨CAP (Nτ/2 −1)⟩=
m⟨CPP (Nτ/2)⟩.
Back-substituting (5) for t = Nτ/2 −2, . . . , 0 proves (6).
Summing (6) over
0 ≤t ≤Nτ/2 −1, each s ∈{1, . . . , Nτ/2 −1} appears s times with coeﬀicient 2m (matching
m s (⟨CPP (s)⟩+⟨CPP (Nτ −s)⟩)) and s = Nτ/2 appears Nτ/2 times with coeﬀicient m, proving (7).
For part (3), evaluating (6) at t = 0 together with the GMOR sum rule yields ⟨CAP (0)⟩=
⟨Σ⟩−m⟨CPP (0)⟩= m PNτ−1
t=1
⟨CPP (t)⟩; bounding 1 ≤dNτ (t, 0) ≤Nτ/2 for all 1 ≤t ≤Nτ −1
in (7) proves the first line of (8). Since ∥G(U)∥op ≤1
m, Σ0(U) =
1
NVs Tr(P0G) ≤1
m and CPP (0; U) =
1
NVs Tr(P0GP0G†) ≤
1
m2 ; finally IAP ≤Nτ
2 ⟨Σ⟩implies RGMOR ≤mNτ and F 2
π,GMOR = 2mI2
AP
⟨Σ⟩
≤
mN2
τ
2 ⟨Σ⟩≤N2
τ
2 , proving (8).
□
3. Exact 1D Polyakov-Loop Blindness Dichotomy and SU(2) Decay-Constant Peaks
Consider now 1D SU(N) dynamical staggered QCD [2, 8] on an even temporal ring TNτ (Nτ ≥4
even, d = 1, Vs = 1) with antiperiodic fermion boundary conditions (inserting −1 on link t =
Nτ −1), bare quark mass m > 0, and Nf ∈Z≥0 degenerate flavors. Write µ := arsinh(m) > 0 (so
sinh µ = m, cosh µ =
√
1 + m2, e±µ =
√
1 + m2 ±m), c := cosh(Nτµ) > 1, and s := sinh(Nτµ) > 0.
By temporal gauge invariance, the entire gauge field U ∈SU(N)Nτ reduces to its Polyakov loop
P := QNτ−1
t=0
Ut ∈SU(N) with eigenangles eiθ1, . . . , eiθN (PN
a=1 θa ≡0 (mod 2π)). The single-color
1D Dirac operator D1D(m, θ) with U0 = · · · = UNτ−2 = 1 and UNτ−1 = −eiθ has exact determinant
det D1D(m, θ) = 21−Nτ (c+cos θ) > 0 and chiral condensate Σ1D(θ) =
s
cosh µ (c+cos θ), while the exact
PCAC identity (5) and geodesic sum rule (7) hold verbatim on the 1D ring (under R, U 7→U T
shifts the antiperiodic twisted link to t = 0 with phase −e−iθ, which is gauge-equivalent to −e−iθ
at t = Nτ −1; since class-function Polyakov measures and CPP , CAP are invariant under P 7→P †,
⟨CPP (Nτ −t)⟩= ⟨CPP (t)⟩and ⟨CAP (Nτ −1 −t)⟩= −⟨CAP (t)⟩hold identically).
Theorem 3.1 (Exact 1D Polyakov-Loop Blindness Dichotomy, Sea-Quark Screening, and SU(2)
Peaks). For 1D SU(N) staggered QCD (N ≥2, Nτ ≥4 even, antiperiodic boundary conditions,
m > 0, µ = arsinh m, c = cosh(Nτµ), s = sinh(Nτµ)):
(1) Exact pointwise propagator identity and Nτ-parity dichotomy: For every eigenangle
θ ∈[0, 2π) and every t ∈{0, . . . , Nτ −1}, the exact pseudoscalar correlator CPP (t; θ) =


LATTICE QCD PSEUDOSCALAR DECAY CONSTANTS, PCAC, AND POLYAKOV BLINDNESS
5
|G1D(t, 0; θ)|2 equals
CPP (t; θ) = (c + cos θ) cosh
µ(Nτ −2t)

−(−1)t(1 + c cos θ)
cosh2(µ) (c + cos θ)2
,
(9)
and the exact geodesic axial amplitude IAP (θ) := m PNτ−1
t=0
dNτ (t, 0) CPP (t; θ) obeys the
exact master identity
2m IAP (θ) = tanh(Nτµ/2)
cosh µ
Σ1D(θ) + 1Nτ≡2
(mod 4)
2m2(1 + c cos θ)
cosh2(µ) (c + cos θ)2 .
(10)
Consequently, whenever 4 | Nτ, the ratio RGMOR exhibits exact Polyakov-loop blindness:
for every gauge configuration U ∈SU(N)Nτ , every color rank N ≥2, every flavor count
Nf ∈Z≥0, and every class-function Polyakov action,
RGMOR(m; Nτ) ≡tanh(Nτµ/2)
cosh µ
= tanh
 Nτ
2 arsinh m

√
1 + m2
(4 | Nτ).
(11)
(2) Universal SU(2) sea-quark chiral screening and Nτ ≡2 (mod 4) enhancement:
For N = 2 (Haar-Weyl weight 2
π sin2 θ dθ on [0, π]) and every m > 0:
• For every even Nτ ≥4 and every Nf ∈Z≥0, ⟨Σ⟩Nf+1 < ⟨Σ⟩Nf strictly (sea-quark
chiral screening).
• For every Nτ ≡2 (mod 4) and every Nf ∈Z≥0, RGMOR,Nf+1 > RGMOR,Nf strictly
(while RGMOR,Nf is strictly invariant in Nf when 4 | Nτ).
(3) Exact determinant-cancelling SU(2) closed forms (Nf ∈{1, 2}) and intermediate-
mass peaks: For N = 2, Nf = 1 (Z1 = c2 + 1
4) and Nf = 2 (Z2 = c4 + 3
2c2 + 1
8), the factor
(c + cos θ)2 cancels identically in CPP and IAP , yielding
⟨Σ⟩Nf=1 =
sc
cosh(µ) Z1
,
RGMOR,Nf=1 = tanh(Nτµ/2)
cosh µ
+ 1Nτ≡2
(mod 4)
2m2
sc cosh µ,
⟨Σ⟩Nf=2 = sc(c2 + 3
4)
cosh(µ) Z2
,
RGMOR,Nf=2 = tanh(Nτµ/2)
cosh µ
+ 1Nτ≡2
(mod 4)
2m2(6c2 + 1)
sc(4c2 + 3) cosh µ,
(12)
with ⟨Σ⟩Nf=2/⟨Σ⟩Nf=1 =
c4+c2+3/16
c4+ 3
2 c2+1/8 ∈( 5
6, 1) monotonically approaching 1 as Nτ →∞.
At every fixed even Nτ ≥4, ⟨Σ⟩Nf , IAP,Nf , RGMOR,Nf , and F 2
π,GMOR,Nf all vanish as
m →0+ (as O(m) for the first three and O(m2) for F 2
π,GMOR) and as m →∞(as
O(m−1), O(m−3), O(m−1), and O(m−4)), attaining strictly positive intermediate-mass
peaks. As Nτ →∞at fixed m > 0, ⟨Σ⟩Nf →(1 + m2)−1/2, ⟨CPP (t)⟩Nf →e−2µt/(1 + m2),
RGMOR,Nf →(1 + m2)−1/2, and F 2
π,GMOR,Nf →[2m(1 + m2)3/2]−1.
Proof. For part (1), solving the 1D recurrence mG(t)+ 1
2(G(t+1)−G(t−1)) = δt,0 with antiperiodic
twisted boundary condition Gext(Nτ) = zG(0) (z := −eiθ, characteristic roots e−µ and −eµ) gives
the unique closed-form propagator
G1D(t, 0; θ) = (eµNτ −z)e−µt −(−1)t(e−µNτ −z)eµt
2 cosh(µ) (c + cos θ)
(0 ≤t ≤Nτ −1).
Taking the squared modulus gives the numerator
4

sinh2(µ(Nτ −t)) + sinh2(µt) −2 cos θ sinh(µ(Nτ −t)) sinh(µt)

for t even, and the corresponding expression with cosh and +2 cos θ for t odd. Applying 2 sinh2 x =
cosh(2x) −1, 2 cosh2 x = cosh(2x) + 1, and product-to-sum identities collapses both parities into
4[(c + cos θ) cosh(µ(Nτ −2t)) −(−1)t(1 + c cos θ)], proving (9).


6
LLUÍS ERIKSSON
To prove (10), set L := Nτ/2 ≥2 and sum 2m2d2L(t, 0) against the two terms in the numerator
of (9):
• First sum (Fejér square): rewriting t = L −k,
2L−1
X
t=0
d2L(t, 0) cosh
2µ(L −t)

= L + 2
L−1
X
k=1
(L −k) cosh(2kµ)
=


L−1
X
j=0
e(2j−L+1)µ


2
= sinh2(Lµ)
sinh2 µ
= sinh2(Nτµ/2)
m2
.
Multiplying by
2m2(c+cos θ)
cosh2(µ)(c+cos θ)2 cancels one factor of (c + cos θ) and uses 2 sinh2(Nτµ/2)
sinh(Nτµ)
=
tanh(Nτµ/2) to yield tanh(Nτµ/2)
cosh µ
Σ1D(θ) identically.
• Second sum (alternating triangle): pairing consecutive terms (1, 2), (3, 4), . . . in A(L) :=
−P2L−1
t=0 (−1)td2L(t, 0) = −(−1)LL −2 PL−1
t=1 (−1)tt gives A(L) = −L −(−L) = 0 when L
is even (4 | Nτ) and A(L) = L −(L −1) = 1 when L is odd (Nτ ≡2 (mod 4)).
Combining both sums proves (10). When 4 | Nτ, averaging (10) over the N eigenangles θ1, . . . , θN of
any U ∈SU(N)Nτ and any probability measure over U gives 2mIAP = tanh(Nτµ/2)
cosh µ
⟨Σ⟩, proving (11).
For part (2), in SU(2) (P ∼diag(eiθ, e−iθ)), the Nf-flavor measure has density ρNf (θ) ∝
sin2 θ (c + cos θ)2Nf on [0, π]. Advancing Nf 7→Nf + 1 multiplies ρNf by the strictly increasing
function h(x) := (c + x)2 of x = cos θ ∈[−1, 1]. Because Σ1D(x) =
s
cosh µ (c+x) is strictly decreas-
ing in x, Chebyshev’s association inequality gives CovρNf (Σ1D, h) < 0, proving ⟨Σ⟩Nf+1 < ⟨Σ⟩Nf .
For Nτ ≡2 (mod 4), dividing (10) by Σ1D shows RGMOR,Nf = tanh(Nτµ/2)
cosh µ
+
2m2
s cosh µE˜ρNf [g(cos θ)],
where d˜ρNf (θ) ∝Σ1D(θ)ρNf (θ) dθ ∝sin2 θ (c + cos θ)2Nf−1 dθ and g(x) := 1+cx
c+x satisfies g′(x) =
c2−1
(c+x)2 =
s2
(c+x)2 > 0 strictly on [−1, 1].
Since advancing Nf 7→Nf + 1 multiplies ˜ρNf by the
strictly increasing function h(x) = (c+x)2, Chebyshev’s inequality gives Cov˜ρNf (g, h) > 0, proving
RGMOR,Nf+1 > RGMOR,Nf .
For part (3), using 2
π
R π
0 (1, cos θ, cos2 θ, cos3 θ, cos4 θ) sin2 θ dθ = (1, 0, 1
4, 0, 1
8) evaluates Z1 = c2 +
1
4, Z2 = c4+ 3
2c2+ 1
8, ⟨Σ⟩Nf , and the Nτ ≡2 (mod 4) numerator integrals 2
π
R π
0 (1+c cos θ) sin2 θ dθ =
1 (Nf = 1) and
2
π
R π
0 (1 + c cos θ)(c + cos θ)2 sin2 θ dθ = c2 + 1+2c2
4
= 6c2+1
4
(Nf = 2), directly
giving (12) (and
⟨Σ⟩Nf =2
⟨Σ⟩Nf =1 = (c2+3/4)(c2+1/4)
c4+ 3
2 c2+1/8
= c4+c2+3/16
c4+ 3
2 c2+1/8 ∈( 5
6, 1) strictly increasing in c > 1). The
m →0+, m →∞, and Nτ →∞limits follow directly from (9) and (12) using s ∼Nτm, c →1 as
m →0+ and c, s ∼1
2(2m)Nτ as m →∞, guaranteeing continuous positive maxima on (0, ∞).
□
4. Dynamical 4D QCD Bakry–Émery Concentration
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ), equip
SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric = N
2 I). For Nf ∈Z≥0 degenerate Kogut–Susskind
staggered flavors of bare mass m > 0 and γ := β/N2 ≥0, recall κQCD := N( 1
2 −24γ) −Nf m+1
2m2 .


LATTICE QCD PSEUDOSCALAR DECAY CONSTANTS, PCAC, AND POLYAKOV BLINDNESS
7
Define the spacetime-averaged chiral condensate, pseudoscalar correlator, and conserved axial-
pseudoscalar correlator estimators (t ∈ZNτ )
bΣ(U) :=
1
NV Tr
G(U)

,
bCPP (t; U) :=
1
NV
Nτ−1
X
s=0
Tr
E(s + t) G(U) E(s) G(U)

,
bCAP (t; U) :=
1
NV
Nτ−1
X
s=0
Tr
A4(s + t) G(U) E(s) G(U)

.
(13)
Theorem 4.1 (Dynamical 4D QCD Concentration for bΣ, bCPP (t), and bCAP (t)). Let Λ = TNτ ×T3
Ns
(Nτ, Ns ≥4 even), N ≥2, Nf ∈Z≥0, m > 0, and γ = β/N2 ≥0 satisfy κQCD > 0. Then µdyn
satisfies LSI(κQCD), and for every separation t ∈ZNτ :
(1) Separation- and volume-uniform Riemannian gradient ceilings: For every U ∈
SU(N)|E|,


∇bΣ


2
HS ≤
1
2NV m4 ,


∇bCPP (t)


2
HS ≤
2
NV m6 ,


∇bCAP (t)


2
HS ≤m2 + 4
NV m6 .
(14)
(2) Volume-uniform O(1/(N2V )) variance ceilings and Θ(N2V ) Herbst concentra-
tion: For every u > 0, setting cΣ := Nm4κQCD, cPP := Nm6κQCD
4
, and cAP := Nm6κQCD
2(m2+4) ,
V Varµdyn(bΣ) ≤
1
2Nm4κQCD
,
µdyn
|bΣ −EbΣ| ≥u

≤2 exp(−cΣV u2),
V Varµdyn( bCPP (t)) ≤
2
Nm6κQCD
,
µdyn
| bCPP (t) −E bCPP (t)| ≥u

≤2 exp(−cPP V u2),
V Varµdyn( bCAP (t)) ≤
m2 + 4
Nm6κQCD
,
µdyn
| bCAP (t) −E bCAP (t)| ≥u

≤2 exp(−cAP V u2).
(15)
Proof. On the even 4D torus, Ric = N
2 I, | Hess SW [X, X]| ≤24γN∥X∥2
HS, and each staggered flavor
obeys | Hess(−ln det D)[X, X]| ≤m+1
2m2 ∥X∥2
HS (via disjoint 2|E| hopping blocks and ε-chiral trace
annihilation of the even part of D−1), so Bakry–Émery proves LSI(κQCD) [1].
For part (1), consider any real-valued functional F(U) whose directional derivative under δUx,µ =
Ux,µXx,µ (Xx,µ ∈su(N), X†
x,µ = −Xx,µ) has the resolvent form δF = −1
NV Tr(M δD) for a
matrix M on CNV . Because δDx,x+ˆeµ = 1
2ηµ(x)Ux,µXx,µ and δDx+ˆeµ,x = 1
2ηµ(x)Xx,µU †
x,µ, Cauchy–
Schwarz on su(N) yields
∥∇x,µF∥2
HS ≤
1
4N2V 2


Mx+ˆeµ,xUx,µ + U †
x,µMx,x+ˆeµ


2
HS ≤
1
2N2V 2

∥Mx+ˆeµ,x∥2
HS + ∥Mx,x+ˆeµ∥2
HS

.
Crucially, because Nτ, Ns ≥4 ensures x + ˆeµ̸ = x −ˆeµ on Λ, the 2|E| = 8V ordered nearest-
neighbor pairs (x, x ± ˆeµ) index pairwise disjoint N × N off-diagonal blocks of M. Summing over
all (x, µ) ∈E therefore yields the dimension-independent master bound
∥∇F∥2
HS ≤
1
2N2V 2 ∥M∥2
HS ≤
1
2NV ∥M∥2
op.
(16)
We now evaluate ∥M∥op for each observable using ∥G∥op ≤1
m:
• For bΣ, δG = −G(δD)G gives MΣ = G2, so ∥MΣ∥op ≤
1
m2 and (16) yields ∥∇bΣ∥2
HS ≤
1
2NV m4 .


8
LLUÍS ERIKSSON
• For bCPP (t), MPP = GTtG + GT−tG with Tt := PNτ−1
s=0
E(s + t)GE(s). Since the slice pro-
jectors Ps = E(s)2 are mutually orthogonal (P
s Ps = I), every vector v = P
s Psv satisfies
∥Ttv∥2
2 = P
s ∥E(s + t)GE(s)Psv∥2
2 ≤∥G∥2
op
P
s ∥Psv∥2
2 = ∥G∥2
op∥v∥2
2, giving ∥Tt∥op ≤
1
m
uniformly in Nτ and t (and identically ∥T−t∥op ≤
1
m). Hence ∥MPP ∥op ≤
2
m3 , and (16)
yields ∥∇bCPP (t)∥2
HS ≤
2
NV m6 .
• For bCAP (t), δ bCAP (t) splits into a resolvent term −1
NV Tr(M(1)
AP δD) plus an explicit temporal-
link term
1
NV
P
s Tr((δA4(s + t))GE(s)G) on µ = 4. Splitting A4(s + t) = A+
4 (s + t) +
A−
4 (s + t) into its forward (s + t →s + t + 1) and backward (s + t + 1 →s + t) pieces
(each of norm 1
2 between orthogonal slices) gives ∥P
s A4(s + t)GE(s)∥op ≤1
m and identi-
cally ∥P
s E(s)GA4(s + t)∥op ≤1
m, hence ∥M(1)
AP ∥op ≤
2
m3 and ∥∇(1)∥2
HS ≤
2
NV m6 . For the
temporal term, each link (x, 4) (x4 = s + t) couples solely to Ks := GE(s)G with squared
norm bounded by
1
2N2V 2 (∥Ks;x+ˆe4,x∥2
HS + ∥Ks;x,x+ˆe4∥2
HS); summing over x ∈Λ and using
Nτ−1
X
s=0
∥GE(s)G∥2
HS =
Nτ−1
X
s=0
Tr(G†E(s)G†GE(s)G) ≤1
m2 Tr

G†Nτ−1
X
s=0
Ps

G

≤NV
m4
yields ∥∇(2)∥2
HS ≤
1
2NV m4 .
Applying ∥∇(1) + ∇(2)∥2
HS ≤2∥∇(1)∥2
HS + 2∥∇(2)∥2
HS yields
∥∇bCAP (t)∥2
HS ≤
4
NV m6 +
1
NV m4 = m2+4
NV m6 , proving (14).
Finally, applying the Poincaré variance bound Var(f) ≤κ−1
QCDE[∥∇f∥2
HS] and Herbst’s sub-Gaussian
inequality µdyn(|f −Ef| ≥u) ≤2 exp(−κQCDu2/(2L2)) [7] proves (15).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_pion_decay_pcac.py
in true 140-digit interval arithmetic (mp.mp.dps = 140, mp.iv.dps = 140) with zero black-box
special functions and zero quadrature: e±µ =
√
1 + m2 ±m is enclosed via interval-verified Newton
square roots, so cosh(kµ) and sinh(kµ) are evaluated purely algebraically by repeated squaring,
while Table 3 is evaluated via exact rational arithmetic. Every bound is outward-rounded at scale
1012 (archived in certs_pion_decay_pcac.json) and outward to 6 decimals in Tables 1–3. The
standalone zero-import Lean 4.36.0 file PionDecayPcacCerts.lean checks all 22 scaled rows, the
universal PCAC sandwich (8), the four intermediate-mass grid peaks of Table 1, exact Polyakov-
blind rational values RGMOR =
4
9 (Nτ = 4) and
36
49 (Nτ = 8) vs. strict Nf = 2 > Nf = 1
enhancement at Nτ = 6, 10, monotone vanishing of sea-quark chiral screening ⟨Σ⟩Nf=2/⟨Σ⟩Nf=1 ↗
1, and 4D large-N concentration across 7 theorems under lean with -DwarningAsError=true, 0
sorry, and 0 axioms. Four independent pytest checks verify: (i) exact 4D SU(3) matrix PCAC,
correlator reality, GMOR sum rule, and unitary time reflection R; (ii) Table 1 via 2 × 105-sample
direct Haar Monte Carlo on SU(2) plus pointwise SU(3) verification of (10)–(11); (iii) all three 4D
gradient ceilings (14) on a full 44 even torus and by central finite differences on 4D SU(3); and (iv)
independent 100-digit recomputation of all 22 JSON rows.
6. Scope and Limitations
Our theorems are rigorously non-perturbative and cluster-expansion-free, with transparent phys-
ical scope boundaries: (i) Theorem 2.1 holds at every coupling β ≥0 and bare mass m > 0 on
finite even periodic lattices for the connected flavor-nonsinglet staggered Goldstone channel (exact
for physical π+ when Nf ≥2); it does not by itself prove spontaneous chiral symmetry breaking
(limm→0+ limV →∞⟨Σ⟩> 0) or the continuum limit of fπ. (ii) Theorem 3.1 is an exact 1D finite-
temperature staggered QCD result (no spatial plaquettes); because Mermin–Wagner precludes
spontaneous chiral symmetry breaking at finite Nτ, Mπ,eﬀ→2 arsinh(m) ∼2m rather than ∝√m
as in 4D chiral perturbation theory, and the Polyakov-blind identity (11) is specific to 1D staggered


LATTICE QCD PSEUDOSCALAR DECAY CONSTANTS, PCAC, AND POLYAKOV BLINDNESS
9
Table 1. Certified 140-digit exact 1D SU(2) dynamical staggered QCD (Nτ = 6,
physical Nf = 2 doublet, APBC) benchmarks exhibiting intermediate-mass grid
peaks of ⟨Σ⟩(near m = 2/5), IAP (near m = 1/4), RGMOR (near m = 1/2), and
F 2
π,GMOR (near m = 7/20) (Theorem 3.1, outward-rounded to 6 decimals).
m
⟨Σ⟩Nf =2
IAP,Nf =2
RGMOR,Nf =2
F 2
π,GMOR,Nf =2
1/20
[0.197967, 0.197968]
[0.326107, 0.326108]
[0.164727, 0.164728]
[0.053718, 0.053719]
1/10
[0.384063, 0.384064]
[0.611280, 0.611281]
[0.318322, 0.318323]
[0.194584, 0.194585]
3/20
[0.547737, 0.547738]
[0.825311, 0.825312]
[0.452029, 0.452030]
[0.373064, 0.373065]
1/4
[0.777421, 0.777422]
[1.003878, 1.003879]
[0.645646, 0.645647]
[0.648150, 0.648151]
7/20
[0.873805, 0.873806]
[0.938861, 0.938862]
[0.752115, 0.752116]
[0.706132, 0.706133]
2/5
[0.887665, 0.887666]
[0.867185, 0.867186]
[0.781542, 0.781543]
[0.677742, 0.677743]
1/2
[0.880791, 0.880792]
[0.711920, 0.711921]
[0.808273, 0.808274]
[0.575427, 0.575428]
7/10
[0.817610, 0.817611]
[0.460863, 0.460864]
[0.789139, 0.789140]
[0.363685, 0.363686]
1
[0.707016, 0.707017]
[0.247532, 0.247533]
[0.700216, 0.700217]
[0.173326, 0.173327]
3/2
[0.554698, 0.554699]
[0.102407, 0.102408]
[0.553855, 0.553856]
[0.056718, 0.056719]
Table 2. Certified 140-digit exact 1D SU(2) sea-quark chiral screening (⟨Σ⟩Nf=2 <
⟨Σ⟩Nf=1) and Nτ-parity Polyakov-blindness dichotomy at m = 1/4: exact Nf-
invariance at Nτ = 4 (RGMOR =
4
9) and Nτ = 8 (RGMOR =
36
49) versus strict
Nf = 2 > Nf = 1 enhancement at Nτ = 6, 10 (Theorem 3.1).
Nτ
⟨Σ⟩Nf =1
⟨Σ⟩Nf =2
⟨Σ⟩Nf =2/⟨Σ⟩Nf =1
RGMOR,Nf =1
RGMOR,Nf =2
4
[0.663906, 0.663907]
[0.583287, 0.583288]
[0.878568, 0.878569]
[0.444444, 0.444445]
[0.444444, 0.444445]
6
[0.836574, 0.836575]
[0.777421, 0.777422]
[0.929291, 0.929292]
[0.636726, 0.636727]
[0.645646, 0.645647]
8
[0.916986, 0.916987]
[0.886943, 0.886944]
[0.967237, 0.967238]
[0.734693, 0.734694]
[0.734693, 0.734694]
10
[0.949848, 0.949849]
[0.937151, 0.937152]
[0.986633, 0.986634]
[0.822911, 0.822912]
[0.824547, 0.824548]
Table 3. Certified exact-rational dynamical 4D SU(N) lattice QCD (Nf = 2,
κQCD = N( 1
2 −24γ) −m+1
m2 ) Bakry–Émery variance ceilings and axial-pseudoscalar
Herbst rate cAP = Nm6κQCD
2(m2+4) (Theorem 4.1, outward-rounded to 6 decimals).
N
γ
m
κQCD ≥
V Var(bΣ) ≤
V Var( bCP P ) ≤
V Var( bCAP ) ≤
cAP ≥
3
1/200
3
0.695555
0.002959
0.001315
0.008546
58.506923
3
1/100
3
0.335555
0.006132
0.002726
0.017715
28.225384
3
1/100
4
0.467500
0.001393
0.000349
0.003482
143.616000
3
1/80
4
0.287500
0.002265
0.000567
0.005662
88.320000
4
1/100
3
0.595555
0.002592
0.001152
0.007486
66.793846
4
1/100
4
0.727500
0.000672
0.000168
0.001678
297.984000
6
1/100
3
1.115555
0.000923
0.000410
0.002665
187.670769
8
1/100
3
1.635555
0.000472
0.000210
0.001363
366.867692
rings with 4 | Nτ. (iii) Theorem 4.1 holds inside the strong-coupling heavy-quark Bakry–Émery
regime κQCD > 0 (γ <
1
48, m suﬀiciently large that Nf m+1
2m2 < N( 1
2 −24γ)), well away from the
4D weak-coupling chiral scaling window. (iv) The standalone Lean 4.36.0 kernel certifies all 22
scaled benchmark intervals and structural inequalities, while the analytic operator, Fejér-square,
Chebyshev, and Bakry–Émery proofs are presented in Sections 2–4.


10
LLUÍS ERIKSSON
m
Amplitude
0
0.5
1.0
1.5
0
0.5
1.0
IAP (m≈0.25)
⟨Σ⟩(m≈0.40)
RGMOR (m≈0.50)
F 2
π,GMOR (m≈0.35)
(a) 1D SU(2) (Nτ = 6, Nf = 2) mass peaks
Nτ
Ratio
4
6
8
10
0.4
0.6
0.8
1.0
1/
√
1 + m2
4/9 (blind)
36/49 (blind)
Nf =2>1
⟨Σ⟩2/⟨Σ⟩1 ↗1
tanh( Nτ µ
2
)/ cosh µ
RGMOR,Nf =1
RGMOR,Nf =2
(b) Parity dichotomy & screening (m = 1
4)
Figure 1. Certified 1D SU(2) staggered QCD benchmarks (Tables 1–2). (a) Exact
intermediate-mass grid peaks of ⟨Σ⟩, IAP , RGMOR, and F 2
π,GMOR at Nτ = 6, Nf = 2.
(b) Exact Polyakov-loop blindness (RGMOR,1 = RGMOR,2 = tanh(Nτµ/2)/ cosh µ at
Nτ = 4, 8) versus strict Nτ ≡2 (mod 4) flavor splitting (Nτ = 6, 10) and monotone
vanishing of sea-quark chiral screening ⟨Σ⟩2/⟨Σ⟩1 ↗1.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Math. 1123 (1985), 177–206.
2. Neven Bilić and Krešimir Demeterfi, One-dimensional QCD with finite chemical potential, Phys. Lett. B 212
(1988), 83–87.
3. Thomas DeGrand and Carleton DeTar, Lattice methods for quantum chromodynamics, World Scientific, Singapore,
2006.
4. Murray Gell-Mann, R. J. Oakes, and B. Renner, Behavior of current divergences under SU3 × SU3, Phys. Rev.
175 (1968), 2195–2199.
5. Gregory W. Kilcup and Stephen R. Sharpe, A tool kit for staggered fermions, Nucl. Phys. B 283 (1987), 493–564.
6. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), 395–408.
7. Michel Ledoux, The concentration of measure phenomenon, Mathematical Surveys and Monographs, vol. 89,
American Mathematical Society, Providence, RI, 2001.
8. L. Ravagli and J. J. M. Verbaarschot, QCD in one dimension at nonzero chemical potential, Phys. Rev. D 76
(2007), 054506.
9. Kenneth G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science/papers/ARR-2026-41Y2ZM6S7J9SMRRS/

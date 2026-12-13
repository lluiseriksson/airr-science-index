# Exact Non-Perturbative Bounds for Lattice QCD Staggered Kinetic-Hopping Chiral-Difference Correlators, Integrated Spectral-Energy Sum Rules, Exact 1D SU(2) Flavor-Ordering Reversal, and 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-153QCQEGM68TZTH5/](https://airr.science/papers/ARR-2026-153QCQEGM68TZTH5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-153QCQEGM68TZTH5/ARR-2026-153QCQEGM68TZTH5-v1.pdf](https://airr.science/papers/ARR-2026-153QCQEGM68TZTH5/ARR-2026-153QCQEGM68TZTH5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-153QCQEGM68TZTH5` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** staggered kinetic-hopping correlator, chiral-difference sum rule, chiral symmetry breaking, 1D SU(2) flavor-ordering reversal, Kogut-Susskind staggered fermions, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.70/10 (4★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24731246](https://doi.org/10.5281/zenodo.24731246) · **ARK:** [ark:/77985/a1arr2026153qcqegm68tzth5.v1](https://n2t.net/ark:/77985/a1arr2026153qcqegm68tzth5.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD Staggered Kinetic-Hopping Chiral-Difference Correlators, Integrated Spectral-Energy Sum Rules, Exact 1D SU(2) Flavor-Ordering Reversal, and 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-153QCQEGM68TZTH5 (v1). https://airr.science/papers/ARR-2026-153QCQEGM68TZTH5/ https://doi.org/10.5281/zenodo.24731246

```bibtex
@article{arr_2026_153qcqegm68tzth5,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD Staggered Kinetic-Hopping Chiral-Difference Correlators, Integrated Spectral-Energy Sum Rules, Exact 1D SU(2) Flavor-Ordering Reversal, and 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-153QCQEGM68TZTH5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-153QCQEGM68TZTH5/},
  doi     = {10.5281/zenodo.24731246},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the staggered temporal kinetic-hopping chiral-difference correlator Delta_ch(t; U):= C_{KK}(t; U) - C_{K_5 K_5}(t; U) and its zero-momentum temporal sum W_ch(U):= sum_t Delta_ch(t; U) in SU(N) lattice QCD (N >= 2, m > 0), built from the temporal Kogut-Susskind hopping slice K_D(t) (sum_t K_D(t) = Dslash_D) and its epsilon-chiral partner K_D^{(5)}(t):= epsilon K_D(t). First, on any finite even D-dimensional torus (D >= 1) at arbitrary gauge coupling beta >= 0, splitting G(U) = m H^{-1} - Dslash H^{-1} cancels the entire chiral-invariant Dslash H^{-1} sector identically configuration by configuration, yielding strict contact positivity, universal ceiling |Delta_ch(t; U)| <= Delta_ch(0; U) <= 1/m^2, temporal reflection symmetry, and for every even N_tau >= 4 the integrated kinetic sum rule 0 < W_ch(U) = (2m^2/(NV))||H^{-1/2} Dslash_D H^{-1/2}||_HS^2 <= 1/m^2 (with W_ch^{1D} = 2m^2(zeta_1 - m^2 zeta_2) <= min(1/2, 1/m^2)). Second, in exact 1D SU(2) staggered QCD with N_f >= 0 flavors on any even antiperiodic ring of length N_tau >= 4, closed forms for N_f in {0, 1, 2} and all-N_f asymptotics prove complete chiral-to-heavy flavor-ordering reversal from decreasing chiral slope 4(N_f+1)/(4N_f+1) N_tau (with quenched 4 N_tau m^2 - 6 N_tau^2 m^3 + O(m^4)) to strictly increasing linear Polyakov splitting 2 N_tau N_f e^{-2 N_tau mu} as m -> infinity, enclosing an interior peak strictly below 1/2. Third, in 4D dynamical SU(N) lattice QCD (kappa_QCD > 0, even N_tau, N_s >= 4), bare-mass chiral annihilation yields O(1/(N^2 V)) variances and Theta(N^2 V) Herbst concentration. All 22 benchmark rows are certified at 140-digit precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD STAGGERED
KINETIC-HOPPING CHIRAL-DIFFERENCE CORRELATORS, INTEGRATED
SPECTRAL-ENERGY SUM RULES, EXACT 1D SU(2) FLAVOR-ORDERING
REVERSAL, AND 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the stag-
gered temporal kinetic-hopping chiral-difference correlator b∆ch(t; U) := bCKK(t; U) −bCK5K5(t; U)
and its zero-momentum temporal sum c
Wch(U) := PNτ −1
t=0
b∆ch(t; U) in SU(N) lattice QCD (N ≥2,
m > 0), built from the temporal Kogut–Susskind hopping slice KD(t) (P
t KD(t) ≠ DD) and
its ε-chiral partner K(5)
D (t) := εKD(t).
First, on any finite even D-dimensional torus (D ≥1)
at arbitrary gauge coupling β ≥0, splitting G(U) = mH(U)−1 −̸ D(U)H(U)−1 cancels the en-
tire chiral-invariant̸ DH−1 sector identically configuration by configuration, yielding b∆ch(t; U) =
−2m2
NV
P
s Tr(KD(s+t)H−1KD(s)H−1), strict contact positivity with universal ceiling |b∆ch(t; U)| ≤
b∆ch(0; U) ≤1/m2, and temporal reflection symmetry; for every even Nτ ≥4, the integrated
chiral-splitting sum rule obeys 0 < c
Wch(U) = 2m2
NV ∥H−1/2̸ DDH−1/2∥2
HS ≤1/m2 (and in D = 1,
c
W 1D
ch = 2m2(bζ1 −m2bζ2) ≤min( 1
2,
1
m2 )). Second, in exact 1D SU(2) staggered QCD with Nf ∈Z≥0
dynamical flavors on any even antiperiodic ring of length Nτ ≥4, we derive closed-form expres-
sions for Nf ∈{0, 1, 2} and prove a complete all-Nf chiral-to-heavy flavor-ordering reversal: as
m →0+, Wch(m; Nτ, Nf)/m2 →
4(Nf +1)
4Nf +1 Nτ is strictly decreasing in Nf (with quenched expansion
4Nτm2 −6N 2
τ m3 + O(m4) versus O(m4) corrections for Nf ≥1), whereas as m →∞all per-
turbative m−2k terms are Nf-independent and the leading non-perturbative Polyakov-loop split-
ting Wch(Nf) −Wch(0) ∼2NτNfe−2Nτ µ > 0 increases strictly and linearly in Nf, enclosing an
interior intermediate-mass peak strictly below
1
2.
Third, in 4D dynamical SU(N) lattice QCD
(κQCD > 0, Nτ, Ns ≥4 even), bare-mass chiral annihilation in δ(D†D) yields gradient ceilings
∥∇c
Wch∥2
HS ≤(8m2 + 16)/(NV m6) and ∥∇b∆ch(t)∥2
HS ≤(8m2 + 4)/(NV m6), proving O(1/(N 2V ))
variances and Θ(N 2V ) Herbst concentration. All 22 discrete benchmark rows are certified at true
140-digit interval precision and formally verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
Chiral-difference correlators comparing a bilinear operator against its chiral partner vanish
identically in any chirally invariant sector and therefore serve as direct algebraic diagnostics of
explicit and dynamical chiral symmetry breaking in lattice QCD [9, 5, 4, 8, 3].
For Kogut–
Susskind staggered fermions, the exact remnant U(1)ε symmetry generated by the site-parity
involution ε(x) = (−1)
∑D
µ=1 xµ pairs the temporal Dirac kinetic-hopping slice operator KD(t)
(PNτ−1
t=0
KD(t) ≠ DD, anti-Hermitian, C-even) with its ε-chiral partner K(5)
D (t) := εKD(t) (Her-
mitian, C-odd). Unlike the Hermitian C-odd conserved Noether vector current (which carries a
relative plus sign between forward and backward hops and enters the transverse spatial Weinberg
f2
π sum rule), the temporal hopping slice KD(t) sums directly to the temporal Dirac operator̸ DD,
enabling exact configuration-by-configuration cancellation of the ε-odd resolvent sector and an ex-
act spectral-energy sum rule c
Wch(U) = P
t b∆ch(t; U) without cluster expansions or perturbative
truncation.
In this paper we establish three rigorous, cluster-expansion-free non-perturbative theorems:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) All-coupling chiral-invariant cancellation and kinetic sum rule (Theorem 2.1):
At every coupling β ≥0, bare mass m > 0, and gauge configuration U ∈SU(N)|E| on any
finite even D-dimensional torus, b∆ch(t; U) cancels the entire̸ DH−1 sector identically, obeys
|b∆ch(t; U)| ≤b∆ch(0; U) ≤1/m2 and temporal reflection symmetry, and for every even Nτ ≥
4 yields a strictly positive integrated kinetic chiral-splitting sum rule 0 < c
Wch(U) ≤1/m2
(with c
W 1D
ch (U) = 2m2(bζ1 −m2bζ2) ≤min( 1
2,
1
m2 ) in 1D).
(2) Exact 1D SU(2) flavor-ordering reversal and interior peak (Theorem 3.1): On
any even antiperiodic 1D SU(2) staggered ring of length Nτ ≥4 [2, 7], closed forms for
Nf ∈{0, 1, 2} and all-Nf Euler Beta / heavy-quark asymptotics prove complete flavor-
hierarchy inversion from strictly decreasing chiral slope 4(Nf+1)
4Nf+1 Nτ (m →0+) to strictly
increasing linear Polyakov splitting 2NτNfe−2Nτµ (m →∞), passing through an interior
intermediate-mass peak strictly below 1
2.
(3) Dynamical 4D Bakry–Émery concentration (Theorem 4.1): Inside the 4D Bakry–
Émery logarithmic Sobolev window κQCD > 0 [1, 6] (Nτ, Ns ≥4 even), bare-mass chiral an-
nihilation in δ(D†D) yields O(1/(N2V )) variance ceilings and Θ(N2V ) Herbst sub-Gaussian
concentration for both c
Wch and every time slice b∆ch(t).
All 22 discrete benchmark rows (Tables 1–3) are certified at true 140-digit interval precision
(mp.mp.dps = mp.iv.dps = 140, zero black-box special functions, zero quadrature), cross-checked
by four independent pytest verifications, and formally verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling Staggered Kinetic Chiral Cancellation and Sum Rule
Let Λ = QD
µ=1 TNµ (D ≥1, all Nµ ≥2 even, Nτ := ND, V = |Λ|, |E| = DV ) with periodic
spatial boundary conditions (µ < D) and periodic or antiperiodic temporal boundary conditions
along xD ∈ZNτ (σx,D = −1 on xD = Nτ −1 for APBC, +1 otherwise). For U = {Ux,µ} ∈SU(N)|E|
(N ≥2) and m > 0, the staggered Dirac operator D(U) = mI +̸ D(U) acts on CNV by
(̸ D(U)ψ)x := 1
2
D
X
µ=1
ηµ(x)

σx,µUx,µψx+ˆeµ −σx−ˆeµ,µU †
x−ˆeµ,µψx−ˆeµ

,
(1)
where ηµ(x) := (−1)
∑
ν<µ xν and ε(x) := (−1)
∑D
µ=1 xµ satisfy̸ D† = −̸ D, ε̸ Dε = −̸ D, and H(U) :=
D(U)†D(U) = m2I −̸ D(U)2 ⪰m2I. Write G(U) := D(U)−1 = G+(U) + G−(U) with ε-even part
G+ := mH−1 (εG+ε = G+) and ε-odd part G−:= −̸ DH−1 (εG−ε = −G−). For each time slice
t ∈ZNτ , define the temporal Dirac kinetic-hopping slice operator KD(t) and its ε-chiral partner
K(5)
D (t) := εKD(t) by
KD(t)ψ

x := 1
2ηD(x)

δxD,tσx,DUx,Dψx+ˆeD −δxD,t+1σx−ˆeD,DU †
x−ˆeD,Dψx−ˆeD

.
(2)
Note that KD(t) is anti-Hermitian (KD(t)† = −KD(t), C-even) and sums to the temporal Dirac
operator PNτ−1
t=0
KD(t) ≠ DD, whereas K(5)
D (t) is Hermitian (K(5)
D (t)† = +K(5)
D (t), C-odd), and
both are ε-odd (εKD(t)ε = −KD(t), εK(5)
D (t)ε = −K(5)
D (t)). Moreover, KD(t)†KD(t) = 1
4(Pt +Pt+1)
(where Pt projects onto the time slice xD = t), so PNτ−1
t=0
KD(t)†KD(t) = 1
2I for every even Nτ ≥2.
When Nτ ≥4 is even, t+2̸ ≡t (mod Nτ) guarantees that all cross-terms KD(t)†KD(s) (t̸ = s) have
zero diagonal blocks, whence
1
NV Tr(̸ D†
D̸ DD) =
1
NV
P
t Tr(KD(t)†KD(t)) = 1
2 identically (whereas
at Nτ = 2, KD(0) and KD(1) couple the same pair of time slices and cross-traces do not vanish).
Define the spacetime-averaged connected kinetic-hopping correlators, their chiral difference, and


EXACT BOUNDS FOR STAGGERED KINETIC CHIRAL-DIFFERENCE CORRELATORS
3
the integrated chiral-splitting sum rule by
bCKK(t; U) := −1
NV
Nτ−1
X
s=0
Tr
KD(s + t)G(U)KD(s)G(U)

,
bCK5K5(t; U) := −1
NV
Nτ−1
X
s=0
Tr
K(5)
D (s + t)G(U)K(5)
D (s)G(U)

,
b∆ch(t; U) := bCKK(t; U) −bCK5K5(t; U),
c
Wch(U) :=
Nτ−1
X
t=0
b∆ch(t; U).
(3)
Theorem 2.1 (All-Coupling Staggered Kinetic Chiral Cancellation and Sum Rule). For every
finite even lattice Λ (D ≥1), N ≥2, bare mass m > 0, gauge configuration U ∈SU(N)|E|, and
t ∈ZNτ :
(1) Exact chiral-invariant cancellation, reality, reflection symmetry, and contact
ceiling (all even Nµ ≥2):
b∆ch(t; U) = −2m2
NV
Nτ−1
X
s=0
Tr
KD(s + t)H(U)−1KD(s)H(U)−1
∈R,
(4)
satisfies b∆ch(Nτ −t; U) = b∆ch(t; U) and the contact ceiling


b∆ch(t; U)


 ≤b∆ch(0; U) = 2m2
NV
Nτ−1
X
s=0


H(U)−1/2KD(s)H(U)−1/2

2
HS ≤1
m2 .
(5)
(2) Exact integrated kinetic chiral-splitting sum rule (all even Nτ ≥4): Whenever
Nτ ≥4 is even,
0 < c
Wch(U) = 2m2
NV


H(U)−1/2̸ DD(U)H(U)−1/2

2
HS ≤1
m2 .
(6)
Moreover, in D = 1 dimension (̸ D1 ≠ D commutes with H), letting bζp(U) :=
1
NV Tr(H(U)−p),
c
W 1D
ch (U) = 2m2bζ1(U) −m2bζ2(U)

= m ∂
∂m
m2bζ1(U)

≤min
1
2,
1
m2

.
(7)
Proof. For part (1), substitute G = G+ + G−into bCKK and bCK5K5. Because KD and K(5)
D
are
ε-odd, cross terms containing one G+ and one G−are ε-odd and have vanishing trace. For the
remaining terms in bCK5K5, using K(5)
D = εKD, εG± = ±G±ε, and εKDε = −KD yields
Tr
K(5)
D (s + t)G+K(5)
D (s)G+

= Tr
εKD(s + t)εG+KD(s)G+

= −Tr
KD(s + t)G+KD(s)G+

,
Tr
K(5)
D (s + t)G−K(5)
D (s)G−

= −Tr
εKD(s + t)εG−KD(s)G−

= + Tr
KD(s + t)G−KD(s)G−

.
Subtracting bCKK −bCK5K5 cancels the G−term identically and doubles the G+ = mH−1 term,
proving (4). Taking complex conjugates with KD(s)† = −KD(s) and H† = H confirms reality of
each term Tr(KD(s+t)H−1KD(s)H−1); shifting s 7→s−t gives b∆ch(Nτ −t; U) = b∆ch(t; U). Setting
Bs := H−1/2KD(s)H−1/2 (B†
s = −Bs), we have b∆ch(t; U) = 2m2
NV
P
s Tr(B†
s+tBs). Cauchy–Schwarz
yields |b∆ch(t; U)| ≤2m2
NV
P
s ∥Bs+t∥HS∥Bs∥HS ≤2m2
NV
P
s ∥Bs∥2
HS = b∆ch(0; U). Since H−1 ⪯m−2I
and P
s KD(s)†KD(s) = 1
2I,
b∆ch(0; U) = 2m2
NV
Nτ−1
X
s=0
Tr
KD(s)†H−1KD(s)H−1
≤
2m2
NV m4 Tr
 Nτ−1
X
s=0
KD(s)†KD(s)
!
= 1
m2 ,
proving (5).


4
LLUÍS ERIKSSON
For part (2), summing (4) over t ∈ZNτ with P
t KD(t) ≠ DD and̸ D†
D = −̸ DD gives c
Wch(U) =
2m2
NV Tr(̸ D†
DH−1̸ DDH−1) = 2m2
NV ∥H−1/2̸ DDH−1/2∥2
HS. Because Nτ ≥4 is even,
1
NV Tr(̸ D†
D̸ DD) =
1
2 > 0, ensuring both̸ DD̸ = 0 (hence c
Wch(U) > 0, since H−1/2 ≻0) and c
Wch(U) ≤2m2
m4 · 1
2 =
1
m2 ,
proving (6). When D = 1,̸ D1 ≠ D commutes with H = m2I −̸ D2, so −̸ D2 = H −m2I gives
c
W 1D
ch = 2m2
NV Tr((H −m2I)H−2) = 2m2(bζ1 −m2bζ2) = m∂m(m2bζ1) (using ∂mbζ1 = −2mbζ2). In the
eigenbasis {±iλk} of̸ D, AM–GM yields
2m2λ2
k
(m2+λ2
k)2 ≤1
2 for every mode, proving (7).
□
3. Exact 1D SU(2) Chiral-Splitting Sum Rule and All-Nf Reversal
Consider 1D SU(2) staggered lattice QCD [2, 7] on an even antiperiodic ring of length Nτ ≥4
(σNτ−1,1 = −1) with Nf ∈Z≥0 degenerate flavors of bare mass m > 0. Reducing to the Polyakov
loop W = QNτ−1
t=0
Ut ∈SU(2) with eigenvalues e±iθ (θ ∈[0, π]) and Weyl Haar density 2
π sin2 θ dθ,
set µ := arcsinh(m) > 0, cosh µ =
√
1 + m2, c := cosh(Nτµ) > 1, s := sinh(Nτµ) > 0, and
Wch(m; Nτ, Nf) := ENf [c
W 1D
ch (W)].
Theorem 3.1 (Exact 1D SU(2) Kinetic Chiral-Splitting Sum Rule and All-Nf Reversal). For every
even Nτ ≥4, Nf ∈Z≥0, and m > 0 on the antiperiodic 1D SU(2) staggered ring:
(1) Closed forms for Nf ∈{0, 1, 2}: With A := Nτs2, B := s(1+2m2)
m cosh µ −Nτc, and Ir,Nf :=
⟨(c + cos θ)−r⟩Nf given by
I1,0 = 2(c −s),
I1,1 =
c
c2 + 1
4
,
I1,2 =
c(c2 + 3
4)
c4 + 3
2c2 + 1
8
,
I2,0 = 2(c −s)
s
,
I2,1 =
1
c2 + 1
4
,
I2,2 =
c2 + 1
4
c4 + 3
2c2 + 1
8
,
(8)
the exact ensemble-averaged kinetic chiral-splitting sum rule is
Wch(m; Nτ, Nf) = 2ms
cosh µ I1,Nf −
m2
cosh2 µ
AI2,Nf + BI1,Nf

∈

0, min
1
2,
1
m2

.
(9)
(2) Complete all-Nf chiral-to-heavy flavor-ordering reversal: For every Nf ∈Z≥0,
lim
m→0+
Wch(m; Nτ, Nf)
m2
= 4(Nf + 1)
4Nf + 1 Nτ
(strictly decreasing in Nf),
Wch(m; Nτ, Nf) =
m
(1 + m2)3/2 + ONτ,Nf
e−2Nτµ
(m →∞),
(10)
with exact chiral suppression Wch(m; Nτ, Nf)/Wch(m; Nτ, 0) →
Nf+1
4Nf+1 as m →0+ (and
quenched expansion Wch(m; Nτ, 0) = 4Nτm2 −6N2
τ m3 + O(m4) versus O(m4) subleading
corrections for Nf ≥1), whereas in the heavy-quark limit all perturbative m−2k powers are
Nf-independent and the leading non-perturbative Polyakov-loop flavor splitting is strictly
positive and linear in Nf:
Wch(m; Nτ, Nf) −Wch(m; Nτ, 0) = 2NτNf e−2Nτµ1 + O(m−2)

> 0
(m →∞).
(11)
Consequently, for every Nf ≥1, Wch(m; Nτ, Nf) −Wch(m; Nτ, 0) changes sign at least
once on (0, ∞), and Wch(m; Nτ, Nf) attains a strictly positive interior maximum on (0, ∞)
strictly below 1
2.
Proof. For part (1), on the antiperiodic 1D SU(2) ring, det D(W) = 22−2Nτ (c + cos θ)2, giving
bζ1(θ) =
s
m cosh µ(c+cos θ)−1 and bζ2(θ) = −1
2m∂mbζ1(θ) =
1
2m2 cosh2 µ
A(c+cos θ)−2 +B(c+cos θ)−1
.
Substituting into (7) and evaluating the Poisson kernel (Nf = 0) and polynomial Haar moments


EXACT BOUNDS FOR STAGGERED KINETIC CHIRAL-DIFFERENCE CORRELATORS
5
⟨1⟩H = 1, ⟨cos2 θ⟩H = 1
4, ⟨cos4 θ⟩H = 1
8 (with vanishing odd moments, Nf ∈{1, 2}) proves (8)–(9);
strict inequality < 1
2 holds because λk(θ)2 = sin2 (2k+1)π±θ
Nτ
cannot equal m2 simultaneously for all
modes and a.e. θ ∈[0, π].
For part (2), as m →0+, ζ1(m; Nτ, Nf) →NτI1,Nf (1) where substituting θ = 2ϕ evaluates the
Euler Beta integral I1,Nf (1) =
B(2Nf+1/2,3/2)
2B(2Nf+3/2,3/2) = 2(Nf+1)
4Nf+1 for all Nf ≥0. For Nf = 0, I1,0 = 2(c −
s) = 2−2Nτm+O(m2) gives ζ1(m; Nτ, 0) = 2Nτ −2N2
τ m+O(m2) and I2,0 = 2(c−s)
s
=
2
Nτm +O(1)
gives ζ2(m; Nτ, 0) = N2
τ
m + O(1), so 2m2ζ1 −2m4ζ2 = (4Nτm2 −4N2
τ m3) −2N2
τ m3 + O(m4) =
4Nτm2 −6N2
τ m3 + O(m4). For every Nf ≥1, I2,Nf (1) = 2(Nf+1)(2Nf+1)
(4Nf+1)(4Nf−1) is finite, so m4ζ2 = O(m4)
and Wch/m2 = 2ζ1 −2m2ζ2 →4(Nf+1)
4Nf+1 Nτ, strictly decreasing in Nf.
For m →∞(c →∞, s = c(1 −
1
2c2 + O(c−4)), c−2 = 4e−2Nτµ(1 + O(e−2Nτµ))), expanding
(c + x)2Nf−r (x = cos θ, ⟨x2⟩H =
1
4, all odd moments ⟨x2k+1⟩H = 0) and dividing by ZNf =
c2Nf (1 + 2Nf(2Nf−1)
8c2
+ O(c−4)) yields for all Nf ∈Z≥0:
I1,Nf = 1
c

1 + 1 −2Nf
4c2
+ O(c−4)

,
I2,Nf = 1
c2

1 + 3 −4Nf
4c2
+ O(c−4)

.
Substituting into (9), the leading O(1) terms give
2ms
c cosh µ −
m2
cosh2 µ
Nτs2
c2
+ s(1 + 2m2)
mc cosh µ −Nτ

=
m
cosh3 µ + O(c−2) =
m
(1 + m2)3/2 + O(e−2Nτµ),
independent of Nf to all perturbative orders m−2k. For the Nf-dependent splitting ∆Ir := Ir,Nf −
Ir,0 (∆I1 = −Nf
2c3 + O(c−5), ∆I2 = −Nf
c4 + O(c−6)), combining the first term
2ms
cosh µ∆I1 with the
Nτ-independent part of −
m2
cosh2 µB∆I1 cancels the O(c−2) leading order identically:
 2ms
cosh µ −ms(1 + 2m2)
cosh3 µ

∆I1 =
ms
cosh3 µ ∆I1 = O
m−2c−2
,
leaving only the Nτ-proportional terms −
m2
cosh2 µ
Nτs2∆I2 −Nτc∆I1

:
Wch(m; Nτ, Nf)−Wch(m; Nτ, 0) = −
m2
cosh2 µ

−NτNf
2c2
1+O(m−2)

= 2NτNf e−2Nτµ1+O(m−2)

,
proving (11). Continuity on (0, ∞) together with Wch(m) →0 as m →0+ and m →∞guarantees
both a sign change of Wch(Nf) −Wch(0) and a strictly positive interior maximum in (0, 1
2).
□
4. Dynamical 4D QCD Chiral-Annihilation Bakry–Émery Concentration
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ),
equip SU(N)|E| with ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric =
N
2 I).
With Wilson plaquette action
SW (U) := β
N
P
□Re Tr(I −U□) (β ≥0, γ := β/N2) and Nf ∈Z≥0 degenerate flavors of bare mass
m > 0, define dµdyn(U) := Z−1e−SW (U)(det D(U))Nf dµH(U) and κQCD := N( 1
2 −24γ) −Nf m+1
2m2 ,
where LSI(κ) denotes Entµdyn(f2) ≤2
κEµdyn∥∇f∥2
HS.
Theorem 4.1 (Dynamical 4D QCD Concentration for c
Wch and b∆ch(t)). Let Λ = TNτ × T3
Ns
(Nτ, Ns ≥4 even), N ≥2, Nf ∈Z≥0, m > 0, and γ = β/N2 ≥0 satisfy κQCD > 0. Then µdyn
satisfies LSI(κQCD), and for every t ∈ZNτ :
(1) Chiral-annihilation Riemannian gradient ceilings: For every U ∈SU(N)|E|,


∇c
Wch(U)


2
HS ≤8m2 + 16
NV m6 ,


∇b∆ch(t; U)


2
HS ≤8m2 + 4
NV m6 .
(12)


6
LLUÍS ERIKSSON
(2) Volume-uniform O(1/(N2V )) variance ceilings and Θ(N2V ) Herbst concentra-
tion: For every u > 0, setting cW := Nm6κQCD
2(8m2+16) and c∆:= Nm6κQCD
2(8m2+4) ,
V Varµdyn(c
Wch) ≤8m2 + 16
Nm6κQCD
,
µdyn
|c
Wch −Ec
Wch| ≥u

≤2 e−cW V u2,
V Varµdyn(b∆ch(t)) ≤
8m2 + 4
Nm6κQCD
,
µdyn
|b∆ch(t) −Eb∆ch(t)| ≥u

≤2 e−c∆V u2.
(13)
Proof. On the even 4D torus with Nτ, Ns ≥4, Ric = N
2 I, | Hess SW [X, X]| ≤24γN∥X∥2
HS, and
splitting G = mH−1 −̸ DH−1 (Tr(mH−1D′′) = 0, ∦ DH−1∥op ≤
1
2m, ∥G∥op ≤1
m, ∥D′′∥1 ≤∥X∥2
HS,
∥D′∥2
HS = 1
2∥X∥2
HS by disjointness of the 2|E| = 8V hopping blocks) gives | Hess(−ln det D)[X, X]| =
| Tr(GD′′ −GD′GD′)| ≤m+1
2m2 ∥X∥2
HS, proving LSI(κQCD) via Bakry–Émery [1].
For part (1), under any tangent variation δU, bare-mass chiral annihilation gives δH = δ(D†D) =
−(δ̸ D)̸ D −̸ D(δ̸ D), hence for any matrix K, −Tr(K δH) = Tr((̸ DK + K̸ D) δ̸ D). Because all
2|E| = 8V nearest-neighbor hopping blocks are pairwise disjoint, a resolvent variation δF (1) =
1
NV Re Tr(M δ̸ D) obeys ∥∇(1)F∥2
HS ≤
1
2N2V 2 ∥M∥2
HS ≤
1
2NV ∥M∥2
op, while a temporal-link variation
δF (2) =
1
NV
PNτ−1
r=0
Re Tr(Lr δK4(r)) obeys ∥∇(2)F∥2
HS ≤
1
2N2V 2
PNτ−1
r=0
∥Lr∥2
HS.
• For c
Wch = −2m2
NV Tr(̸ D4H−1̸ D4H−1), differentiating gives δc
Wch =
1
NV Re Tr(Mres δ̸ D) +
1
NV Re Tr(Mexp δ̸ D4) with K := H−1̸ D4H−1̸ D4H−1, Mres := −4m2(̸ DK + K̸ D), and
Mexp := −4m2H−1̸ D4H−1. Using ∦ DH−1∥op ≤
1
2m, ∥H−1∥op ≤
1
m2 , and ∦ D4∥op ≤1, we
have ∦ DK∥op, ∥K̸ D∥op ≤
1
2m5 , so ∥Mres∥op ≤
4
m3 and ∥∇(1)c
Wch∥2
HS ≤
8
NV m6 . For the ex-
plicit temporal-link term, ∥Mexp∥2
HS ≤16m4 ·
1
m8 Tr(̸ D†
4̸ D4) = 8NV
m4 , giving ∥∇(2)c
Wch∥2
HS ≤
4
NV m4 . Combining via 2∥∇(1)∥2
HS + 2∥∇(2)∥2
HS yields ∥∇c
Wch∥2
HS ≤8m2+16
NV m6 .
• For b∆ch(t), let Tt := PNτ−1
s=0
K4(s+t)H−1K4(s) and Kt := H−1(Tt +T−t)H−1. By Cauchy–
Schwarz with P
s K4(s)†K4(s) =
1
2I, ∥Tt∥op ≤
1
2m2 , hence ∥Kt̸ D∥op, ∦ DKt∥op ≤
1
2m5 .
With Mres(t) := −2m2(̸ DKt + Kt̸ D), ∥Mres(t)∥op ≤
2
m3 gives ∥∇(1) b∆ch(t)∥2
HS ≤
2
NV m6 .
For the explicit term, Lr := −2m2H−1(K4(r −t) + K4(r + t))H−1 satisfies P
r ∥Lr∥2
HS ≤
16m4 P
r ∥H−1K4(r)H−1∥2
HS ≤
16
m4 Tr(P
r K4(r)†K4(r)) = 8NV
m4 , giving ∥∇(2) b∆ch(t)∥2
HS ≤
4
NV m4 . Combining via 2∥∇(1)∥2
HS + 2∥∇(2)∥2
HS yields ∥∇b∆ch(t)∥2
HS ≤8m2+4
NV m6 , proving (12).
Applying Poincaré’s variance inequality and Herbst’s sub-Gaussian bound [6] proves (13).
□
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_weinberg_va.py in true
140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box special functions
and zero quadrature: e±µ =
√
1 + m2 ± m is enclosed via interval-verified Newton square roots,
while Tables 2 and 3 are evaluated via exact rational arithmetic. Every bound is outward-rounded
at scale 1012 (archived in certs_weinberg_va.json) and outward to 6 decimals in Tables 1–
3.
The standalone zero-import Lean 4.36.0 file WeinbergVaCerts.lean formally checks all 22
scaled benchmark rows, the row-wise bounds Wch < 1
2 and Wch ≤
1
m2 plus flavor-ordering reversal
and interior peak in Table 1, the exact all-Nf rational slopes and heavy-splitting coeﬀicients in
Table 2, and exact rational Table 3 bounds and large-N scaling across 7 theorems under lean
with -DwarningAsError=true, 0 sorry, and 0 axioms. Four independent pytest checks verify: (i)
exact 4D SU(3) kinetic chiral cancellation, contact positivity, reflection symmetry, and integrated
sum-rule bounds; (ii) Table 1 via 2 × 105-sample direct Haar Monte Carlo on SU(2) across chiral,
reversed, and peak regimes; (iii) both 4D gradient ceilings (12) on a full 44 even torus and by central
finite differences on 4D SU(3); and (iv) independent 100-digit recomputation of all 22 JSON rows.


EXACT BOUNDS FOR STAGGERED KINETIC CHIRAL-DIFFERENCE CORRELATORS
7
Table 1. Certified 140-digit exact 1D SU(2) kinetic chiral-splitting sum rule
Wch(m; 6, Nf) (Nτ = 6, outward-rounded to 6 decimals, Theorem 3.1), showing
complete flavor-ordering reversal from W0 > W1 > W2 (m ≤1/5) to W0 < W1 < W2
(m ≥1/4) and an interior intermediate-mass peak near m = 7/10 strictly below 1
2.
m
Wch(Nf = 0)
Wch(Nf = 1)
Wch(Nf = 2)
1/50
[0.008038, 0.008039]
[0.003812, 0.003813]
[0.003185, 0.003186]
1/20
[0.038895, 0.038896]
[0.022948, 0.022949]
[0.019429, 0.019430]
1/10
[0.104642, 0.104643]
[0.080772, 0.080773]
[0.071334, 0.071335]
3/20
[0.164875, 0.164876]
[0.149937, 0.149938]
[0.139766, 0.139767]
1/5
[0.213728, 0.213729]
[0.211709, 0.211710]
[0.207093, 0.207094]
1/4
[0.252781, 0.252782]
[0.259487, 0.259488]
[0.261943, 0.261944]
2/5
[0.332546, 0.332547]
[0.341314, 0.341315]
[0.349215, 0.349216]
7/10
[0.386287, 0.386288]
[0.387544, 0.387545]
[0.388796, 0.388797]
1
[0.353697, 0.353698]
[0.353832, 0.353833]
[0.353967, 0.353968]
3/2
[0.256020, 0.256021]
[0.256024, 0.256025]
[0.256029, 0.256030]
Table 2. Certified exact rational all-Nf flavor-ordering reversal invariants on
the Nτ
= 6 1D SU(2) ring (Theorem 3.1):
strictly decreasing chiral slopes
limm→0+ Wch/m2 = 24(Nf+1)
4Nf+1
versus strictly increasing linear heavy-quark Polyakov
splitting coeﬀicients 2NτNf = 12Nf.
Nf
limm→0+ Wch/m2 (exact / 6 dec.)
Chiral ratio Wch(Nf)/Wch(0)
Heavy coeff. 2NτNf
0
24 = 24.000000
1 = 1.000000
0
1
48/5 = 9.600000
2/5 = 0.400000
12
2
8 = 8.000000
1/3 ∈[0.333333, 0.333334]
24
3
96/13 ∈[7.384615, 7.384616]
4/13 ∈[0.307692, 0.307693]
36
Table 3. Certified exact-rational dynamical 4D SU(N) lattice QCD (Nf = 2,
κQCD = N( 1
2 −24γ) −m+1
m2 ) chiral-annihilation Bakry–Émery variance ceilings and
Herbst rates for c
Wch and b∆ch(t) (Theorem 4.1, outward-rounded to 6 decimals).
N
γ
m
κQCD ≥
V Var(c
Wch) ≤
cW ≥
V Var(b∆ch) ≤
c∆≥
3
1/200
3
0.695555
0.057850
8.643068
0.049962
10.007763
3
1/100
3
0.335555
0.119914
4.169659
0.103562
4.828026
3
1/100
4
0.467500
0.025067
19.946666
0.022978
21.760000
3
1/80
4
0.287500
0.040761
12.266666
0.037365
13.381818
4
1/100
3
0.595555
0.050673
9.867272
0.043763
11.425263
4
1/100
4
0.727500
0.012082
41.386666
0.011075
45.149090
6
1/100
3
1.115555
0.018035
27.724090
0.015576
32.101578
8
1/100
3
1.635555
0.009226
54.196363
0.007968
62.753684
6. Scope and Limitations
All theorems are cluster-expansion-free and non-perturbative, with transparent physical scope
boundaries: (i) Theorem 2.1 holds at arbitrary gauge coupling β ≥0 and bare mass m > 0 on finite
even lattices (requiring Nτ ≥4 even for part (2)) for the temporal Dirac kinetic-hopping operator
KD(t) and its ε-chiral partner K(5)
D (t); as noted in Section 1, KD(t) is the C-even temporal kinetic
slice (P
t KD(t) ≠ DD) rather than the C-odd conserved Noether vector current, so Theorem 2.1


8
LLUÍS ERIKSSON
m
Wch(m; 6, Nf)
0
0.3
0.6
0.9
1.2
1.5
0
0.1
0.2
0.3
0.4
0.5
Ceiling 1/2
Nf = 0 (quenched)
Nf = 1
Nf = 2
(a) Kinetic sum rule and interior peak
m
100 [Wch(Nf) −Wch(0)]
0
0.15
0.30
0.45
0.60
-4
-2
0
+2
Nf = 1 vs. 0
Nf = 2 vs. 0
(b) Flavor-ordering sign reversal (Nτ = 6)
Figure 1. Certified 1D SU(2) staggered kinetic chiral-splitting sum rule (Tables 1–
2). (a) Exact curves Wch(m; 6, Nf) rising from 0 to an interior peak near m ≈0.70
strictly below the universal ceiling 1
2 before decaying as 1/m2. (b) Zoomed flavor
splitting 100 [Wch(Nf) −Wch(0)] crossing from chiral suppression (< 0) to heavy-
quark enhancement (> 0) near m ≈0.21.
does not evaluate the transverse continuum Weinberg f2
π sum rule. (ii) Theorem 3.1 is an exact
1D SU(2) staggered QCD result (Nτ ≥4 even) without spatial plaquettes or spontaneous chiral
symmetry breaking (Wch = O(m2) as m →0+). (iii) Theorem 4.1 holds inside the strong-coupling
heavy-quark Bakry–Émery window κQCD > 0 (γ <
1
48), well away from the 4D continuum limit.
(iv) The standalone Lean 4.36.0 file formally verifies all 22 scaled benchmark rows, row-wise bounds,
reversal inequalities, and rational identities, while the analytic operator, Beta-integral, and Bakry–
Émery proofs appear in Sections 2–4.
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Math. 1123 (1985), 177–206.
2. Neven Bilić and Krešimir Demeterfi, One-dimensional QCD with finite chemical potential, Phys. Lett. B 212
(1988), 83–87.
3. T. Das, G. S. Guralnik, V. S. Mathur, F. E. Low, and J. E. Young, Electromagnetic mass difference of pions,
Phys. Rev. Lett. 18 (1967), 759–761.
4. Gregory W. Kilcup and Stephen R. Sharpe, A tool kit for staggered fermions, Nucl. Phys. B 283 (1987), 493–564.
5. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), 395–408.
6. Michel Ledoux, The concentration of measure phenomenon, American Mathematical Society, Providence, RI, 2001.
7. Lorenzo Ravagli and Jacobus J. M. Verbaarschot, QCD in one dimension at nonzero chemical potential, Phys.
Rev. D 76 (2007), 054506.
8. Steven Weinberg, Precise relations between the spectra of vector and axial-vector mesons, Phys. Rev. Lett. 18
(1967), 507–509.
9. Kenneth G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science

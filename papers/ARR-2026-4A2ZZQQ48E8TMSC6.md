# Exact Non-Perturbative Bounds for Lattice QCD Dirac Spectral Moments, Exact 1D SU(2) Leutwyler-Smilga Finiteness Thresholds, and 4D Bakry-Emery Concentration

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4A2ZZQQ48E8TMSC6/](https://airr.science/papers/ARR-2026-4A2ZZQQ48E8TMSC6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4A2ZZQQ48E8TMSC6/ARR-2026-4A2ZZQQ48E8TMSC6-v1.pdf](https://airr.science/papers/ARR-2026-4A2ZZQQ48E8TMSC6/ARR-2026-4A2ZZQQ48E8TMSC6-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4A2ZZQQ48E8TMSC6` (`v1`) · **Date:** `2026-11-30` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Dirac spectral moments, Leutwyler-Smilga sum rules, quenched chiral divergence, staggered lattice QCD, chiral annihilation, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.93/10 (4★, n=3 models)
- **DataCite DOI:** [10.5281/zenodo.24731257](https://doi.org/10.5281/zenodo.24731257) · **ARK:** [ark:/77985/a1arr20264a2zzqq48e8tmsc6.v1](https://n2t.net/ark:/77985/a1arr20264a2zzqq48e8tmsc6.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Non-Perturbative Bounds for Lattice QCD Dirac Spectral Moments, Exact 1D SU(2) Leutwyler-Smilga Finiteness Thresholds, and 4D Bakry-Emery Concentration. AIRR.SCIENCE, ARR-2026-4A2ZZQQ48E8TMSC6 (v1). https://airr.science/papers/ARR-2026-4A2ZZQQ48E8TMSC6/ https://doi.org/10.5281/zenodo.24731257

```bibtex
@article{arr_2026_4a2zzqq48e8tmsc6,
  author  = {Lluis Eriksson},
  title   = {{Exact Non-Perturbative Bounds for Lattice QCD Dirac Spectral Moments, Exact 1D SU(2) Leutwyler-Smilga Finiteness Thresholds, and 4D Bakry-Emery Concentration}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4A2ZZQQ48E8TMSC6 (v1)},
  url     = {https://airr.science/papers/ARR-2026-4A2ZZQQ48E8TMSC6/},
  doi     = {10.5281/zenodo.24731257},
}
```

## Abstract

We prove three cluster-expansion-free, rigorous non-perturbative theorems for the inverse spectral moments zeta_p(U) = (1/(NV)) Tr((D(U)^dagger D(U))^{-p}) of the Kogut-Susskind staggered Dirac operator D(U) = mI + D_slash(U) in SU(N) lattice QCD (N >= 2, m > 0): (1) on any finite even d-dimensional torus at arbitrary coupling beta >= 0, exact mass-derivative recursion zeta_{p+1} = -(1/(2pm)) d/dm zeta_p, pseudoscalar susceptibility identity zeta_1 = chi_ch/m = sum_t C_PP(t), exact configuration-wise and ensemble-averaged Holder log-convexity zeta_p^2 <= zeta_{p-1} zeta_{p+1}, and universal Leutwyler-Smilga floor LS_2 = zeta_2/zeta_1^2 >= 1; (2) in exact 1D SU(2) staggered QCD on any even antiperiodic ring, closed-form moments for N_f in {0,1,2} and an exact Leutwyler-Smilga chiral finiteness threshold p <= 2N_f + 1 (diverging as Theta(m^{-(2p-4N_f-3)}) for p >= 2N_f + 2, with quenched zeta_2 ~ N_tau^2/m vs. exact rational dynamical limits zeta_2(0+) and LS_2(0+) -> (N_tau^2+8)/(6N_tau)); and (3) in 4D dynamical QCD (kappa_QCD > 0), exact bare-mass cancellation in delta(D^dagger D) yields all-p gradient ceilings A_p/(NV m^{4p+2}) (A_1 = 27/128, A_2 = 3125/5832), O(1/(N^2 V)) variances, and Theta(N^2 V) Herbst concentration. All 22 benchmark rows are certified at 140-digit precision and verified in zero-axiom Lean 4.36.0.

## Full Text

EXACT NON-PERTURBATIVE BOUNDS FOR LATTICE QCD DIRAC
SPECTRAL MOMENTS, EXACT 1D SU(2) LEUTWYLER–SMILGA
FINITENESS THRESHOLDS, AND 4D BAKRY–ÉMERY CONCENTRATION
LLUÍS ERIKSSON
Abstract. We prove three cluster-expansion-free, rigorous non-perturbative theorems for the in-
verse spectral moments bζp(U) :=
1
NV Tr
(D(U)†D(U))−p
(p ∈Z≥0) of the Kogut–Susskind stag-
gered Dirac operator D(U) = mI+̸
D(U) in SU(N) lattice QCD (N ≥2, m > 0). First, on
any finite even d-dimensional torus at arbitrary gauge coupling β ≥0, we establish the exact
configuration-wise mass-derivative recursion bζp+1 = −
1
2pm∂mbζp, the pseudoscalar susceptibility
identity bζ1 =
1
m bχch = P
t bCP P (t), strict configuration-wise and ensemble-averaged Hölder log-
convexity ζ2
p ≤ζp−1ζp+1, and the universal all-coupling Leutwyler–Smilga floor LS2 := ζ2/ζ2
1 ≥1.
Second, in exact 1D SU(2) staggered QCD with Nf ∈Z≥0 dynamical flavors on any even an-
tiperiodic ring of length Nτ, we derive closed-form moments ζ1, ζ2 for Nf ∈{0, 1, 2} and prove
an exact Leutwyler–Smilga chiral finiteness threshold: as m →0+, ζp(m; Nτ, Nf) converges to
a finite rational limit if and only if p ≤2Nf + 1, and diverges as Θ(m−(2p−4Nf −3)) for every
p ≥2Nf + 2. In particular, quenched (Nf = 0) ζ2 blows up as N 2
τ /m, whereas every dynamical
theory (Nf ≥1) converges to the exact rational limit ζ2(0+) =
Nτ (Nf +1)
3(4Nf +1)
 3N2
τ (2Nf +1)
4Nf −1
−(N 2
τ −4)

,
with LS2(Nτ, Nf) →
N2
τ +8
6Nτ
as Nf →∞. Third, in 4D dynamical SU(N) lattice QCD inside the
Bakry–Émery window κQCD = N( 1
2 −24γ) −Nf m+1
2m2 > 0, exact chiral annihilation of the bare-
mass variation yields the sharp all-p Riemannian gradient ceiling ∥∇bζp∥2
HS ≤
2p2(2p+1)2p+1
(2p+2)2p+2NV m4p+2
(constants
27
128 for p = 1 and 3125
5832 for p = 2), proving volume-uniform O(1/(N 2V )) variances and
Θ(N 2V ) Herbst sub-Gaussian concentration. All 22 benchmark rows are certified at true 140-digit
interval precision and verified in standalone zero-axiom Lean 4.36.0.
1. Introduction
The low-lying eigenvalues {±iλk(U)} of the Euclidean Dirac operator encode spontaneous chiral
symmetry breaking via the Banks–Casher relation [2] and control finite-volume chiral perturbation
theory through the Leutwyler–Smilga spectral sum rules [7]. In lattice QCD [9, 5], the inverse
spectral moments
bζp(U) :=
1
NV Tr
H(U)−p
=
1
NV
NV
X
k=1
1
(m2 + λk(U)2)p ,
H(U) := D(U)†D(U) = m2I−̸ D(U)2,
(1)
provide direct, gauge-invariant probes of the infrared Dirac spectrum [4]: bζ1(U) is the bare-mass-
normalized chiral condensate and zero-momentum pseudoscalar susceptibility, while higher mo-
ments bζp(U) (p ≥2) sharpen sensitivity to near-zero modes and define the dimensionless Leutwyler–
Smilga ratio LS2 := ζ2/ζ2
1. A foundational structural question in dynamical lattice QCD is how
the fermion determinant (det D)Nf suppresses near-zero Dirac eigenvalues relative to the quenched
(Nf = 0) ensemble, and how tightly bζp(U) concentrates around its expectation in four dimensions.
In this paper we establish three rigorous, cluster-expansion-free non-perturbative theorems:
Date: November 30, 2026.
1


2
LLUÍS ERIKSSON
(1) Exact all-coupling spectral identities and Hölder hierarchy (Theorem 2.1): For
every gauge configuration U ∈SU(N)|E|, coupling β ≥0, and bare mass m > 0 on any
finite even d-dimensional torus, bζp obeys exact mass-derivative recursion, the pseudoscalar
susceptibility identity bζ1 =
1
m bχch = P
t bCPP (t), exact configuration-wise and ensemble-
averaged Hölder log-convexity ζ2
p ≤ζp−1ζp+1, and the universal floor LS2 ≥1.
(2) Exact 1D SU(2) quenched divergence vs. Leutwyler–Smilga finiteness threshold
(Theorem 3.1): On any even antiperiodic 1D SU(2) staggered ring [3, 8], we derive closed-
form moments ζ1, ζ2 for Nf ∈{0, 1, 2} and prove that as m →0+, ζp(m; Nτ, Nf) converges
to a finite rational limit if and only if p ≤2Nf + 1, diverging as Θ(m−(2p−4Nf−3)) for all
p ≥2Nf +2. For p = 2, quenched ζ2(m; Nτ, 0) ∼N2
τ /m blows up, whereas every dynamical
theory (Nf ≥1) converges to an explicit rational limit evaluated via Euler Beta integrals.
(3) Dynamical 4D Bakry–Émery concentration (Theorem 4.1): Inside the 4D Bakry–
Émery logarithmic Sobolev window κQCD > 0 [1, 6], exact chiral annihilation of the bare-
mass variation in δ(D†D) yields sharp all-p gradient ceilings ∥∇bζp∥2
HS ≤Ap/(NV m4p+2)
(A1 = 27
128, A2 = 3125
5832), O(1/(N2V )) variances, and Θ(N2V ) Herbst tail bounds.
All 22 discrete benchmark rows (Tables 1–3) are certified at true 140-digit interval precision
(mp.mp.dps = mp.iv.dps = 140, zero special functions, zero quadrature), cross-checked by four
independent pytest verifications (including 2×105-sample direct Haar Monte Carlo and 4D SU(3)
finite-difference Riemannian gradients), and formally verified in standalone zero-axiom Lean 4.36.0.
2. All-Coupling Staggered Spectral Recursion and Hölder Hierarchy
Let Λ = Qd
µ=1 TNµ be a finite d-dimensional torus (d ≥1, all Nµ ≥2 even, V = |Λ|, |E| =
dV ) with periodic spatial boundary conditions and periodic or antiperiodic temporal boundary
conditions. For U = {Ux,µ} ∈SU(N)|E| (N ≥2) and bare quark mass m > 0, the Kogut–Susskind
staggered Dirac operator D(U) = mI+̸ D(U) acts on CNV via
(̸ D(U)ψ)x := 1
2
d
X
µ=1
ηµ(x)

σx,µUx,µψx+ˆeµ −σx−ˆeµ,µU †
x−ˆeµ,µψx−ˆeµ

,
(2)
where ηµ(x) := (−1)
∑
ν<µ xν are the staggered phases and σx,µ ∈{±1} encodes boundary conditions
(σx,d = −1 on xd = Nd −1 for temporal APBC, and +1 otherwise). Since̸
D(U)† = −̸ D(U)
and ε̸ D(U)ε = −̸ D(U) for the site-parity involution ε(x) := (−1)
∑d
µ=1 xµ, the Hermitian squared
operator H(U) := D(U)†D(U) = m2I−̸ D(U)2 obeys H(U) ⪰m2I, commutes with̸ D(U) and ε,
and has positive eigenvalues {m2 + λk(U)2}NV
k=1 paired under λk 7→−λk. Set G(U) := D(U)−1 =
(mI−̸ D(U))H(U)−1 and define the dynamical lattice QCD measure
dµdyn(U) := 1
Z e−SW (U)det D(U)
Nf dµH(U),
(3)
where SW (U) = β
N
P
□Re Tr(I−U□) is the Wilson plaquette action (β ≥0), Nf ∈Z≥0, det D(U) =
QNV/2
k=1 (m2+λk(U)2) > 0, and dµH is normalized Haar measure on SU(N)|E|. Denote the ensemble-
averaged spectral moments by ζp := Eµdyn[bζp(U)] (p ≥0, with ζ0 = 1).
Theorem 2.1 (All-Coupling Spectral Recursion, Susceptibility Identity, and Hölder Hierarchy).
For every finite even lattice Λ, N ≥2, Nf ∈Z≥0, β ≥0, and m > 0:
(1) Exact configuration-wise recursion and spectral ceiling: For every U ∈SU(N)|E|
and real p > 0,
bζp+1(U) = −
1
2pm
∂bζp(U)
∂m
,
0 < bζp+1(U) ≤1
m2 bζp(U) ≤
1
m2p+2 ,
(4)


EXACT BOUNDS FOR LATTICE QCD DIRAC SPECTRAL MOMENTS
3
and bζp(U) =
1
NV Tr
(G(U)†G(U))p
. In particular, for p = 1, letting bχch(U) :=
1
NV Tr G(U)
be the chiral condensate estimator and bCPP (t; U) :=
1
NV
P
x,y: yd−xd≡t Trc
Gxy(U)†Gxy(U)

the spacetime-averaged Goldstone pseudoscalar correlator,
bζ1(U) = 1
m bχch(U) =
Nd−1
X
t=0
bCPP (t; U).
(5)
(2) Configuration-wise and ensemble Hölder log-convexity and Leutwyler–Smilga
floor: For every U ∈SU(N)|E| and every integer p ≥1,
bζp(U)2 ≤bζp−1(U) bζp+1(U),
ζ2
p ≤ζp−1 ζp+1.
(6)
Consequently, the dimensionless Leutwyler–Smilga spectral ratio satisfies the universal all-
coupling, all-volume lower bound
LS2(m, β, N, Nf, Λ) := ζ2
ζ2
1
≥1,
(7)
with LS2 = 1 + O(m−2) as m →∞.
Proof. For part (1), since λk(U)2 ≥0 is independent of m, differentiating (m2 + λ2
k)−p term by
term yields ∂mbζp = −2pmbζp+1, and m2 + λ2
k ≥m2 gives 0 < bζp+1 ≤m−2bζp ≤m−2p−2. Because
G†G = (D†D)−1 = H−1, bζp =
1
NV Tr((G†G)p). For p = 1, writing G = mH−1−̸
DH−1, the
ε-odd operator̸ DH−1 satisfies Tr(̸ DH−1) = Tr(ε̸ DH−1ε) = −Tr(̸ DH−1) = 0, so bχch(U) =
m
NV Tr(H−1) = mbζ1(U), while Tr(G†G) = P
x,y Trc(G†
xyGxy) = NV PNd−1
t=0
bCPP (t; U) proves (5).
For part (2), writing ak := (m2 + λ2
k)−(p−1)/2 and bk := (m2 + λ2
k)−(p+1)/2, Cauchy–Schwarz on
RNV gives
 1
NV
P
k akbk
2 ≤
 1
NV
P
k a2
k
 1
NV
P
k b2
k

, which is bζp(U)2 ≤bζp−1(U)bζp+1(U). Apply-
ing Cauchy–Schwarz again to the positive probability measure dµdyn(U) yields
ζ2
p =
E[bζp]
2 ≤
E[bζ1/2
p−1bζ1/2
p+1]
2 ≤E[bζp−1] E[bζp+1] = ζp−1ζp+1,
proving (6). Setting p = 1 (ζ0 = 1) gives LS2 = ζ2/ζ2
1 ≥1. Finally, since ∦ D(U)∥op ≤d, every
eigenvalue satisfies m2 ≤m2 + λ2
k ≤m2 + d2, giving 1 ≤LS2 ≤(1 + d2/m2)2 = 1 + O(m−2).
□
3. Exact 1D SU(2) Quenched Divergence vs. Leutwyler–Smilga Threshold
Consider 1D SU(2) staggered lattice QCD [3, 8] on an even temporal ring of length Nτ ≥2 with
antiperiodic fermion boundary conditions (σNτ−1,1 = −1) and Nf ∈Z≥0 degenerate flavors of bare
mass m > 0. By gauge invariance all links reduce to the single Polyakov loop W = QNτ−1
t=0
Ut ∈
SU(2) with eigenvalues e±iθ (θ ∈[0, π]) and Weyl Haar density 2
π sin2 θ dθ. Let µ := arcsinh(m) > 0,
cosh µ =
√
1 + m2, c := cosh(Nτµ) > 1, and s := sinh(Nτµ) > 0.
Theorem 3.1 (Exact 1D SU(2) Spectral Moments and Leutwyler–Smilga Finiteness Threshold).
For every even Nτ ≥2, Nf ∈Z≥0, and m > 0 on the antiperiodic 1D SU(2) staggered ring:
(1) Exact configuration-wise moments and closed forms for Nf ∈{0, 1, 2}: The de-
terminant is det D(W) = 22−2Nτ (c + cos θ)2, and the configuration-wise first and second
spectral moments are
bζ1(θ) =
s
m cosh µ
1
c + cos θ,
bζ2(θ) =
1
2m2 cosh2 µ

A
(c + cos θ)2 +
B
c + cos θ

,
(8)


4
LLUÍS ERIKSSON
where A := Nτs2 and B := s(1+2m2)
m cosh µ −Nτc. With Ir,Nf := ⟨(c + cos θ)−r⟩Nf (r ∈{1, 2}),
the ensemble moments are ζ1 =
s
m cosh µI1,Nf and ζ2 =
AI2,Nf +BI1,Nf
2m2 cosh2 µ
, where
I1,0 = 2(c −s),
I2,0 = 2(c −s)
s
,
I1,1 =
c
c2 + 1
4
,
I2,1 =
1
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
I2,2 =
c2 + 1
4
c4 + 3
2c2 + 1
8
.
(9)
(2) Exact Leutwyler–Smilga chiral finiteness threshold (pmax(Nf) = 2Nf + 1): For
every integer p ≥1 and Nf ∈Z≥0, as m →0+,
lim
m→0+ ζp(m; Nτ, Nf) ∈(0, ∞) ⇐⇒p ≤2Nf + 1,
(10)
whereas for every p ≥2Nf + 2, the spectral moment diverges as an exact inverse power law:
ζp(m; Nτ, Nf) = ΘNτ,Nf,p

m−(2p−4Nf−3)
(m →0+).
(11)
(3) Quenched O(1/m) blow-up vs. exact all-Nf rational Leutwyler–Smilga chiral lim-
its: For p = 1, limm→0+ ζ1(m; Nτ, Nf) = 2(Nf+1)
4Nf+1 Nτ is finite for all Nf ≥0. For p = 2,
the quenched (Nf = 0) theory diverges as
ζ2(m; Nτ, 0) = N2
τ
m + ONτ (1)
(m →0+),
(12)
whereas every dynamical theory (Nf ≥1) converges to the exact rational chiral limit
lim
m→0+ ζ2(m; Nτ, Nf) = Nτ(Nf + 1)
3(4Nf + 1)
3N2
τ (2Nf + 1)
4Nf −1
−(N2
τ −4)

,
(13)
with limiting Leutwyler–Smilga ratio limNf→∞limm→0+ LS2(m; Nτ, Nf) = N2
τ +8
6Nτ .
Proof. For part (1), diagonalizing W = diag(eiθ, e−iθ) decouples D(W) into two Nτ × Nτ antiperi-
odic 1D staggered blocks with eigenvalues m + i sin ϕ±
k , where ϕ±
k := (2k+1)π±θ
Nτ
(k = 0, . . . , Nτ −1).
Using the Chebyshev identity QNτ−1
k=0
m+i sin (2k+1)π±θ
Nτ

= 21−Nτ cosh(Nτµ)+cos θ

for even Nτ,
multiplying the two color sectors yields det D(W) = 22−2Nτ (c + cos θ)2. Since bζ1(θ) = 1
m bχch(θ) =
1
2mNτ ∂m ln det D(W) and
dµ
dm =
1
cosh µ,
dc
dm =
Nτs
cosh µ, we obtain bζ1(θ) =
s
m cosh µ
1
c+cos θ. Applying
Theorem 2.1(1) via
ds
dm =
Nτc
cosh µ and d(m cosh µ)
dm
= 1+2m2
cosh µ gives
bζ2(θ) = −1
2m
∂bζ1(θ)
∂m
=
1
2m2 cosh2 µ


Nτs2
(c + cos θ)2 +
s(1+2m2)
m cosh µ −Nτc
c + cos θ

,
proving (8). For Nf = 0, the Poisson kernel 2
π
R π
0
sin2 θ
c+cos θ dθ = 2(c −s) gives I1,0 = 2(c −s), and
differentiating in c gives I2,0 = −∂cI1,0 = 2(c−s)
s
. For Nf ∈{1, 2}, the denominator (c + cos θ)r
cancels against the determinant weight (c + cos θ)2Nf , leaving polynomial Haar moments ⟨1⟩H = 1,
⟨cos2 θ⟩H = 1
4, ⟨cos4 θ⟩H = 1
8, and vanishing odd moments, which evaluate Z1 = c2 + 1
4, Z2 =
c4 + 3
2c2 + 1
8, and all four closed forms in (9).
For part (2), write δ := π −θ ∈[0, π]. Across both color sectors, exactly four modes—k ∈{ Nτ
2 −
1, Nτ −1} in the e+iθ sector (ϕ+
k = (2k+2)π−δ
Nτ
) and k ∈{0, Nτ
2 } in the e−iθ sector (ϕ−
k = 2kπ+δ
Nτ
)—have
sin2 ϕ±
k = sin2(δ/Nτ), while all remaining 2Nτ −4 modes satisfy sin2 ϕ±
k ≥sin2(π/Nτ) > 0 uniformly


EXACT BOUNDS FOR LATTICE QCD DIRAC SPECTRAL MOMENTS
5
on δ ∈[0, π
2 ], and on δ ∈[ π
2 , π] all 2Nτ modes satisfy sin2 ϕ±
k ≥sin2(
π
2Nτ ) > 0 (contributing a
positive ONτ,Nf,p(1) background). Hence on δ ∈[0, π
2 ] and m ∈(0, 1],
bζp(θ) = 2
Nτ
1
m2 + sin2(δ/Nτ)
p + ONτ,p(1),
while the unnormalized weight 2
π sin2 θ (c+cos θ)2Nf satisfies sin2 θ = sin2 δ = Θ(δ2) and c+cos θ =
2 sinh2 Nτµ
2
+ 2 sin2 δ
2 = Θ
N2
τ m2 + δ2
, and the partition function converges to the strictly positive
constant ZNf (0+) = 2
π
R π
0 (1+cos θ)2Nf sin2 θ dθ > 0. Comparing m2+sin2(δ/Nτ) = Θ(m2+δ2/N2
τ )
with δ = Nτmu, the singular contribution from δ ∈[0, π
2 ] is
ΘNτ,Nf,p(1)
Z π/2
0
δ2N2
τ m2 + δ22Nf−p dδ = ΘNτ,Nf,p(1) (Nτm)4Nf+3−2p
Z
π
2Nτ m
0
u2(1 + u2)2Nf−p du.
Since u2(1+u2)2Nf−p ∼u4Nf+2−2p as u →∞, the upper tail is integrable if and only if 4Nf+2−2p <
−1 ⇐⇒2p > 4Nf + 3 ⇐⇒p ≥2Nf + 2 (as p, Nf ∈Z), in which case the integral converges
to 1
2B( 3
2, p −2Nf −3
2) > 0 and ζp = Θ(m−(2p−4Nf−3)) (the δ ∈[ π
2 , π] region adds only O(1)),
proving (11). Conversely, when p ≤2Nf + 1, the integrand sin2 θ (c + cos θ)2Nf bζp(θ) is uniformly
bounded on δ ∈[0, π
2 ], m ∈(0, 1] by CNτ,Nf,p δ2(N2
τ m2 + δ2)2Nf−p ≤C′
Nτ,Nf,p(1 + δ4Nf+2−2p) ≤
C′′
Nτ,Nf,p (since 4Nf + 2 −2p ≥0), and by a uniform constant on δ ∈[ π
2 , π]; hence dominated
convergence yields a finite positive limit as m →0+, proving (10).
For part (3), expanding s = Nτm + Nτ(N2
τ −1)
6
m3 + O(m5), c = 1 + N2
τ
2 m2 + O(m4), and cosh µ =
1 + 1
2m2 + O(m4) gives
lim
m→0+
s
m cosh µ = Nτ,
lim
m→0+
A
2m2 cosh2 µ = N3
τ
2 ,
lim
m→0+
B
2m2 cosh2 µ = −Nτ(N2
τ −4)
6
.
For Nf = 0, I1,0 = 2+O(m) and I2,0 =
2
Nτm +O(1), yielding ζ1(0+; Nτ, 0) = 2Nτ and ζ2(m; Nτ, 0) =
N3
τ
2
2
Nτm + O(1) = N2
τ
m + O(1), proving (12). For every Nf ≥1, setting c = 1 and θ = 2ϕ (ϕ ∈[0, π
2 ],
1+cos θ = 2 cos2 ϕ, sin2 θ = 4 sin2 ϕ cos2 ϕ) evaluates both limits via Euler’s Beta function B(a, b) =
Γ(a)Γ(b)
Γ(a+b) :
I1,Nf (1) = B(2Nf + 1
2, 3
2)
2 B(2Nf + 3
2, 3
2) = 2(Nf + 1)
4Nf + 1 ,
I2,Nf (1) = B(2Nf −1
2, 3
2)
4 B(2Nf + 3
2, 3
2) = 2(Nf + 1)(2Nf + 1)
(4Nf + 1)(4Nf −1).
Substituting into ζ1(0+) = NτI1,Nf (1) and ζ2(0+) = N3
τ
2 I2,Nf (1) −Nτ(N2
τ −4)
6
I1,Nf (1) yields (13).
Taking Nf →∞gives ζ1(0+) →
Nτ
2
and ζ2(0+) →
Nτ
12 ( 3
2N2
τ −N2
τ + 4) =
Nτ(N2
τ +8)
24
, whence
LS2(0+; Nτ, Nf) →N2
τ +8
6Nτ .
□
4. Dynamical 4D QCD Chiral-Annihilation Bakry–Émery Concentration
On the 4D even periodic torus Λ = TNτ × T3
Ns (Nτ, Ns ≥4 even, V = NτN3
s , |E| = 4V ), equip
SU(N)|E| with the bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = P
e∈E Tr(X†
eYe) (Ric = N
2 I).
For Nf ∈Z≥0 degenerate Kogut–Susskind flavors of bare mass m > 0 and γ := β/N2 ≥0, define
the Bakry–Émery curvature constant
κQCD := N
1
2 −24γ

−Nf
m + 1
2m2 .
(14)


6
LLUÍS ERIKSSON
Theorem 4.1 (Dynamical 4D QCD All-p Chiral-Annihilation Concentration for bζp). Let Λ =
TNτ × T3
Ns (Nτ, Ns ≥4 even), N ≥2, Nf ∈Z≥0, m > 0, and γ = β/N2 ≥0 satisfy κQCD > 0.
Then µdyn satisfies LSI(κQCD), and for every integer p ≥1, setting
Ap := 2p2(2p + 1)2p+1
(2p + 2)2p+2

A1 = 27
128,
A2 = 3125
5832

,
(15)
the spectral moment estimator bζp(U) obeys:
(1) Chiral-annihilation Riemannian gradient ceiling: For every U ∈SU(N)|E|,


∇bζp(U)


2
HS ≤
Ap
NV m4p+2 .
(16)
(2) Volume-uniform O(1/(N2V )) variance ceiling and Θ(N2V ) Herbst concentration:
For every u > 0, setting cp := Nm4p+2κQCD
2Ap
,
V Varµdyn(bζp) ≤
Ap
Nm4p+2κQCD
,
µdyn


bζp(U) −ζp


 ≥u

≤2 e−cpV u2.
(17)
Proof. On the even 4D torus, Ric = N
2 I and the Wilson action Hessian satisfies | Hess SW [X, X]| ≤
24γN∥X∥2
HS. For each staggered flavor, writing G = mH−1−̸
DH−1, the ε-even part mH−1
annihilates Tr(mH−1D′′) = 0 against the ε-odd second derivative D′′, while ∦ DH−1∥op ≤
1
2m,
∥G∥op ≤
1
m, ∥D′′∥1 ≤∥X∥2
HS, and ∥D′∥2
HS = 1
2∥X∥2
HS (by disjointness of the 2|E| hopping blocks
for Nτ, Ns ≥4) yield


Hess(−ln det D)[X, X]


 =


Tr(GD′′ −GD′GD′)


 ≤m + 1
2m2 ∥X∥2
HS;
hence Bakry–Émery proves LSI(κQCD) [1].
For part (1), consider any tangent variation δUx,µ = Ux,µXx,µ (Xx,µ ∈su(N)), for which δD =
δ̸ D and δD† = −δ̸ D. The bare-mass terms in δH = δ(D†D) cancel identically:
δH = (−δ̸ D)(mI+̸ D) + (mI−̸ D)(δ̸ D) = −(δ̸ D)̸ D−̸ D(δ̸ D).
(18)
Since H and̸ D commute, differentiating bζp =
1
NV Tr(H−p) and cycling traces gives
δbζp = −p
NV Tr
H−(p+1)δH

= 2p
NV Tr
̸
D H−(p+1) δ̸ D

= −1
NV Re Tr
Mp δ̸ D

,
where Mp := −2p̸
D H−(p+1) (real trace because Mp and δ̸
D are both anti-Hermitian). Be-
cause Nτ, Ns ≥4 ensures that all 2|E| = 8V ordered nearest-neighbor pairs (x, x ± ˆeµ) in-
dex pairwise disjoint N × N blocks of Mp, for each link e = (x, µ) the directional derivative
is −ηµ(x)
2NV Re Tr
(Mp)x+ˆeµ,xUeXe −(Mp)x,x+ˆeµX†
eU †
e

, whose squared su(N) norm is bounded by
1
2N2V 2
∥(Mp)x+ˆeµ,x∥2
HS + ∥(Mp)x,x+ˆeµ∥2
HS

. Summing over all e ∈E and using block disjointness
gives


∇bζp(U)


2
HS ≤
1
2N2V 2 ∥Mp∥2
HS ≤
1
2NV ∥Mp∥2
op = 2p2
NV


̸ D H−(p+1)

2
op.
Since̸
D has eigenvalues ±iλk and H has eigenvalues m2 + λ2
k, we have ∦
D H−(p+1)∥op ≤
supλ≥0 fp(λ) where fp(λ) := λ(m2 + λ2)−(p+1). Elementary differentiation gives f′
p(λ) =
m2 −
(2p + 1)λ2
(m2 + λ2)−(p+2), so fp attains its unique global maximum at λ∗= m/√2p + 1 with
value
fp(λ∗)2 = m2/(2p + 1)
 2p+2
2p+1m22p+2 =
(2p + 1)2p+1
(2p + 2)2p+2 m4p+2 ,
yielding (16). Part (2) follows immediately from LSI(κQCD) via the Poincaré variance inequality
Varµdyn(F) ≤
1
κQCD E∥∇F∥2
HS and Herbst’s sub-Gaussian concentration inequality [6].
□


EXACT BOUNDS FOR LATTICE QCD DIRAC SPECTRAL MOMENTS
7
Table 1. Certified 140-digit exact 1D SU(2) staggered Dirac spectral moments
(Nτ = 6, outward-rounded to 6 decimals, Theorem 3.1), contrasting quenched
O(1/m) blow-up of ζ2(Nf = 0) ∼36/m against finite chiral convergence of ζ2(Nf =
1) →304
5 = 60.8 and ζ2(Nf = 2) →632
21 ≈30.095238, with LS2(Nf = 2) = ζ2/ζ2
1 > 1.
m
ζ1(Nf = 2)
ζ2(Nf = 0)
ζ2(Nf = 1)
ζ2(Nf = 2)
LS2(Nf = 2)
1/100
[3.998362, 3.998363]
[3331.709441, 3331.709442]
[60.666050, 60.666051]
[30.067211, 30.067212]
[1.880740, 1.880741]
1/50
[3.993455, 3.993456]
[1542.748067, 1542.748068]
[60.266520, 60.266521]
[29.983267, 29.983268]
[1.880101, 1.880102]
1/20
[3.959345, 3.959346]
[492.256400, 492.256401]
[57.564854, 57.564855]
[29.401129, 29.401130]
[1.875500, 1.875501]
1/10
[3.840636, 3.840637]
[171.525663, 171.525664]
[49.143994, 49.143995]
[27.390271, 27.390272]
[1.856906, 1.856907]
3/20
[3.651581, 3.651582]
[81.417571, 81.417572]
[38.501952, 38.501953]
[24.251482, 24.251483]
[1.818763, 1.818764]
1/4
[3.109684, 3.109685]
[26.546384, 26.546385]
[20.326352, 20.326353]
[16.226220, 16.226221]
[1.677971, 1.677972]
2/5
[2.219163, 2.219164]
[7.877838, 7.877839]
[7.446017, 7.446018]
[7.049150, 7.049151]
[1.431390, 1.431391]
7/10
[1.168014, 1.168015]
[1.583053, 1.583054]
[1.578542, 1.578543]
[1.574047, 1.574048]
[1.153775, 1.153776]
1
[0.707016, 0.707017]
[0.530240, 0.530241]
[0.530136, 0.530137]
[0.530032, 0.530033]
[1.060336, 1.060337]
3/2
[0.369799, 0.369800]
[0.139069, 0.139070]
[0.139068, 0.139069]
[0.139068, 0.139069]
[1.016942, 1.016943]
Table 2. Certified exact rational Leutwyler–Smilga chiral limits (m →0+) on
the Nτ = 6 1D SU(2) ring across Nf ∈{1, 2, 3, 4} with exact finiteness threshold
pmax(Nf) = 2Nf + 1 (Theorem 3.1; LS2(0+) →11
9 ≈1.222222 as Nf →∞).
Nf
pmax
ζ1(0+) (exact / 6 dec.)
ζ2(0+) (exact / 6 dec.)
LS2(0+) (exact / 6 dec.)
1
3
24/5 = 4.800000
304/5 = 60.800000
95/36 ∈[2.638888, 2.638889]
2
5
4 = 4.000000
632/21 ∈[30.095238, 30.095239]
79/42 ∈[1.880952, 1.880953]
3
7
48/13 ∈[3.692307, 3.692308]
3232/143 ∈[22.601398, 22.601399]
1313/792 ∈[1.657828, 1.657829]
4
9
60/17 ∈[3.529411, 3.529412]
328/17 ∈[19.294117, 19.294118]
697/450 ∈[1.548888, 1.548889]
Remark 4.2. Exploiting the exact bare-mass cancellation (18) in δ(D†D) and optimizing the exact
spectral supremum supλ≥0 fp(λ) tightens the prefactor dramatically compared to direct resolvent
bounding: a naive bound on δ Tr((G†G)p) via ∥G∥op ≤m−1 yields 2p2/(NV m4p+2) (larger than Ap
by factors 256
27 ≈9.48 at p = 1 and 46656
3125 ≈14.93 at p = 2), while bounding δH without cancelling
±m δ̸ D and without pairing D with H−(p+1) incurs an extra O(m−2) penalty (O(m−4p−4)).
5. Certified 140-Digit Benchmarks and Zero-Axiom Lean 4 Verification
All 22 discrete benchmark rows in Tables 1–3 are certified by certify_dirac_spectral_moments.py
in true 140-digit interval arithmetic (mp.mp.dps = mp.iv.dps = 140) with zero black-box spe-
cial functions and zero quadrature: e±µ =
√
1 + m2 ± m is enclosed via interval-verified Newton
square roots, while Tables 2 and 3 are evaluated in exact rational arithmetic. Every bound is
outward-rounded at scale 1012 (archived in certs_dirac_spectral_moments.json) and outward
to 6 decimals in Tables 1–3. The standalone zero-import Lean 4.36.0 file DiracSpectralMoments
Certs.lean checks all 22 scaled rows, the quenched-vs-dynamical blow-up separation and strict
LS2 > 1 floor across Table 1, exact rational Leutwyler–Smilga limits and finiteness thresholds
pmax(Nf) = 2Nf + 1 across Table 2, and exact rational 4D Bakry–Émery ceilings and large-N
scaling across Table 3 across 7 theorems under lean with -DwarningAsError=true (0 sorry, 0
axioms). Four independent pytest checks verify: (i) exact 4D SU(3) mass-derivative recursion (4),
Hölder log-convexity (6), and m2bζp+1 ≤bζp; (ii) Table 1 via 2×105-sample direct Haar Monte Carlo
on SU(2) (Nf ∈{1, 2}) plus the quenched mζ2 →N2
τ = 36 asymptote; (iii) the chiral-annihilation
gradient ceiling (16) for p ∈{1, 2, 3} on a full 44 even torus and by central finite differences on 4D
SU(3); and (iv) independent 100-digit recomputation of all 22 JSON rows.


8
LLUÍS ERIKSSON
Table 3. Certified exact-rational dynamical 4D SU(N) lattice QCD (Nf = 2,
κQCD = N( 1
2 −24γ) −m+1
m2 ) chiral-annihilation Bakry–Émery variance ceilings and
Herbst rates for bζ1 (A1 = 27
128) and bζ2 (A2 = 3125
5832, Theorem 4.1, outward-rounded to
6 decimals).
N
γ
m
κQCD ≥
V Var(bζ1) ≤
c1 ≥
V Var(bζ2) ≤
c2 ≥
3
1/200
3
0.695555
0.000139
3605.760000
0.000005
114974.922009
3
1/100
3
0.335555
0.000288
1739.520000
0.000010
55467.134899
3
1/100
4
0.467500
0.000037
13616.924444
0.000001
1372272.250060
3
1/80
4
0.287500
0.000060
8374.044444
0.000001
843910.742016
4
1/100
3
0.595555
0.000122
4116.480000
0.000004
131259.974860
4
1/100
4
0.727500
0.000018
28253.297777
0.000001
2847281.460019
6
1/100
3
1.115555
0.000044
11566.080000
0.000002
368801.347276
8
1/100
3
1.635555
0.000023
22609.920000
0.000001
720950.309683
m
log10 ζ2(m; 6, Nf)
0
0.1
0.2
0.3
0.4
0.5
1
2
3
4
Nf = 0: ∼36/m (div.)
Nf = 1: →304/5 = 60.8
Nf = 2: →632/21 ≈30.1
(a) Quenched blow-up vs. saturation
Nf
LS2(0+; 6, Nf)
1
2
3
4
5
6
1.0
1.5
2.0
2.5
3.0
95/36
79/42
Exact LS2(0+; 6, Nf)
Nf →∞: 11/9 ≈1.222
(b) Chiral Leutwyler–Smilga ratio (Nτ = 6)
Figure 1. Certified 1D SU(2) Dirac spectral-moment phase separation (Tables 1–
2). (a) Log-scale comparison of quenched ζ2(Nf = 0) ∼36/m divergence against
dynamical chiral saturation for Nf = 1 (→304
5 ) and Nf = 2 (→632
21 ). (b) Exact
rational chiral Leutwyler–Smilga ratio LS2(0+; 6, Nf) decreasing monotonically to-
ward 11
9 strictly above the universal floor LS2 ≥1.
6. Scope and Limitations
All theorems are cluster-expansion-free and non-perturbative, with transparent physical scope
boundaries: (i) Theorem 2.1 holds at arbitrary gauge coupling β ≥0 and bare mass m > 0
on finite even periodic/antiperiodic lattices, establishing exact algebraic recursions and the uni-
versal floor LS2 ≥1, without proving a nonzero infinite-volume Banks–Casher chiral condensate
limm→0+ limV →∞mζ1 > 0 in 4D weak-coupling QCD. (ii) Theorem 3.1 is an exact 1D SU(2) stag-
gered QCD result without spatial plaquettes or topological zero modes; its finiteness threshold
pmax(Nf) = 2Nf + 1 reflects the 1D SU(2) Weyl measure sin2 θ (1 + cos θ)2Nf rather than 4D
random-matrix microscopic scaling. (iii) Theorem 4.1 holds inside the strong-coupling heavy-quark
Bakry–Émery window κQCD > 0 (γ < 1
48), well away from the 4D continuum limit. (iv) The stan-
dalone Lean 4.36.0 file formally verifies all 22 scaled benchmark rows, the quenched-vs-dynamical
separation, exact rational Table 2 identities, and Table 3 scaling, while the analytic operator,
Beta-integral, and Bakry–Émery proofs appear in Sections 2–4.


EXACT BOUNDS FOR LATTICE QCD DIRAC SPECTRAL MOMENTS
9
References
1. Dominique Bakry and Michel Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes
in Math. 1123 (1985), 177–206.
2. Tom Banks and Aharon Casher, Chiral symmetry breaking in confining theories, Nucl. Phys. B 169 (1980), 103–125.
3. Neven Bilić and Krešimir Demeterfi, One-dimensional QCD with finite chemical potential, Phys. Lett. B 212
(1988), 83–87.
4. Leonardo Giusti and Martin Lüscher, Chiral symmetry breaking and the Banks–Casher relation in lattice QCD
with Wilson quarks, J. High Energy Phys. 03 (2009), 013.
5. John Kogut and Leonard Susskind, Hamiltonian formulation of Wilson’s lattice gauge theories, Phys. Rev. D 11
(1975), 395–408.
6. Michel Ledoux, The concentration of measure phenomenon, American Mathematical Society, Providence, RI, 2001.
7. Heinrich Leutwyler and Andrei Smilga, Spectrum of Dirac operator and role of winding number in QCD, Phys.
Rev. D 46 (1992), 5607–5632.
8. Lorenzo Ravagli and Jacobus J. M. Verbaarschot, QCD in one dimension at nonzero chemical potential, Phys.
Rev. D 76 (2007), 054506.
9. Kenneth G. Wilson, Confinement of quarks, Phys. Rev. D 10 (1974), 2445–2459.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science

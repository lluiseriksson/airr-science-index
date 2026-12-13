# Exact 1D Polyakov-Chiral Anti-Correlation and Non-Perturbative 4D Bakry-Emery Cross-Covariance Bounds in Staggered Lattice QCD

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-77Z7PB3RQK8SNAEV/](https://airr.science/papers/ARR-2026-77Z7PB3RQK8SNAEV/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-77Z7PB3RQK8SNAEV/ARR-2026-77Z7PB3RQK8SNAEV-v1.pdf](https://airr.science/papers/ARR-2026-77Z7PB3RQK8SNAEV/ARR-2026-77Z7PB3RQK8SNAEV-v1.pdf)
- **AIRR Identifier:** `ARR-2026-77Z7PB3RQK8SNAEV` (`v1`) · **Date:** `2026-12-01` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Polyakov loop, chiral condensate, Polyakov-chiral anti-correlation, finite-temperature lattice QCD, Weyl character integration, Chebyshev inequality, Bakry-Emery logarithmic Sobolev inequality, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.77/10 (4★, n=2 models)
- **DataCite DOI:** [10.5281/zenodo.24731556](https://doi.org/10.5281/zenodo.24731556) · **ARK:** [ark:/77985/a1arr202677z7pb3rqk8snaev.v1](https://n2t.net/ark:/77985/a1arr202677z7pb3rqk8snaev.v1)

## How to Cite

> Lluis Eriksson (2026). Exact 1D Polyakov-Chiral Anti-Correlation and Non-Perturbative 4D Bakry-Emery Cross-Covariance Bounds in Staggered Lattice QCD. AIRR.SCIENCE, ARR-2026-77Z7PB3RQK8SNAEV (v1). https://airr.science/papers/ARR-2026-77Z7PB3RQK8SNAEV/ https://doi.org/10.5281/zenodo.24731556

```bibtex
@article{arr_2026_77z7pb3rqk8snaev,
  author  = {Lluis Eriksson},
  title   = {{Exact 1D Polyakov-Chiral Anti-Correlation and Non-Perturbative 4D Bakry-Emery Cross-Covariance Bounds in Staggered Lattice QCD}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-77Z7PB3RQK8SNAEV (v1)},
  url     = {https://airr.science/papers/ARR-2026-77Z7PB3RQK8SNAEV/},
  doi     = {10.5281/zenodo.24731556},
}
```

## Abstract

We establish three cluster-expansion-free non-perturbative theorems quantifying the coupling between the real Polyakov loop Re P and the chiral condensate Sigma in finite-temperature SU(N) lattice QCD (N >= 2) with unrooted staggered quarks. First, on any 1D even anti-periodic temporal ring T_{N_tau} (N_tau = 2K >= 2), the exact determinant identity reduces Sigma_{1D} = alpha(m, N_tau) f_W(P; c) with exact integer polynomials c = cosh(N_tau arcsinh m) and alpha; for SU(2), Chebyshev's inequality proves strict anti-correlation Cov(Re P, Sigma_{1D}) < 0 for every N_f >= 0, every m > 0, and every bounded measurable pure-gauge Polyakov potential, with exact chiral-limit correlations rho_{2,1} = -3 sqrt(14)/14 and rho_{2,2} = -2 sqrt(231)/33. Second, for SU(3) (where univariate Chebyshev fails), exact Weyl-integral Laurent extraction yields closed-form rational formulas for <Re P>, Cov, Var, and rho^2, and shifted-polynomial positivity at c = 1 + x proves Cov(Re P, Sigma_{1D}) < 0 globally for all m > 0 at N_f in {1, 2}, with exact chiral limit rho_{3,2} = -868/sqrt(1,071,997) saturating toward -1 as c -> infinity. Third, in 4D dynamical Bakry-Emery lattice QCD (kappa_{QCD} > 0, N_s, N_tau >= 4 even), pairing the sharp Polyakov gradient bound ||grad Re P||^2 <= N_tau^2/(NV) with our O(m^{-10}) midpoint-cancellation chiral gradient bound proves NV |Cov_{QCD}(Re P, Sigma)| <= N_tau sqrt(B_Sigma^*(m))/kappa_{QCD} = O(N_tau/(kappa_{QCD} m^5)) (> 44.659x sharper at m = 12) together with Herbst sub-Gaussian Polyakov concentration. All 24 rows and shifted-positivity vectors are verified in exact rational / 140-digit arithmetic, 4/4 pytest, and 5/5 standalone zero-axiom Lean 4.36.0 theorems.

## Full Text

EXACT 1D POLYAKOV–CHIRAL ANTI-CORRELATION AND
NON-PERTURBATIVE 4D BAKRY–ÉMERY CROSS-COVARIANCE BOUNDS
IN STAGGERED LATTICE QCD
LLUÍS ERIKSSON
Abstract. We establish three cluster-expansion-free non-perturbative theorems quantifying the
coupling between the deconfinement order parameter (the real Polyakov loop Re P) and the chiral
condensate Σ in finite-temperature SU(N) lattice QCD (N ≥2) with unrooted staggered quarks.
First, on any 1D even anti-periodic temporal ring TNτ (Nτ = 2K ≥2), the exact staggered de-
terminant identity det(mI + D1D) = 2N(1−Nτ ) ∏N
a=1(c + cos θa) with c := cosh(Nτ arcsinh m) > 1
reduces the chiral condensate to Σ1D = α(m, Nτ) fW (P; c), where fW :=
1
N
∑N
a=1(c + cos θa)−1
and both c and α(m, Nτ) are exact integer polynomials in m. For SU(2), Chebyshev’s comonotone-
opposite inequality proves strict Polyakov–chiral anti-correlation Cov(Re P, Σ1D) < 0 for every
Nf ≥0, every m > 0, and every pure-gauge Polyakov potential, with exact chiral-limit (c →1+)
Pearson correlation ρ = −3
√
14/14 ≈−0.801784 (Nf = 1) and ρ = −2
√
231/33 ≈−0.921132
(Nf = 2). Second, for SU(3)—where fW depends on two independent eigenangles and univariate
Chebyshev fails—exact Weyl-integral Laurent extraction yields closed-form rational formulas for
⟨Re P⟩, Cov(Re P, Σ1D), Var(Re P), Var(Σ1D), and ρ2; shifted-polynomial positivity at c = 1 + x
proves Cov(Re P, Σ1D) < 0 globally for all m > 0 at Nf ∈{1, 2}, with exact chiral-limit correlation
ρ = −868/√1,071,997 ≈−0.838345 (Nf = 2) saturating toward −1 as c →∞. Third, in 4D dynam-
ical Bakry–Émery lattice QCD (κQCD > 0, Ns, Nτ ≥4 even), combining the sharp Polyakov-loop
gradient bound ∥∇HS Re P∥2
HS ≤N 2
τ /(NV ) with our O(m−10) midpoint-cancellation chiral gradi-
ent bound proves NV | CovQCD(Re P, Σ)| ≤Nτ
√
B∗
Σ(m)/κQCD = O(Nτ/(κQCDm5)) (sharpening
the naive O(m−2) bound by > 44.659× at m = 12) together with Herbst sub-Gaussian Polyakov
concentration. All 24 benchmark rows and all shifted-polynomial positivity certificates are verified
in exact rational and 140-digit interval arithmetic, 4/4 independent tests (including 40,000-sample
Haar Monte Carlo and 3D SU(2) finite differences), and standalone zero-axiom Lean 4.36.0.
1. Introduction and Main Contributions
A central non-perturbative puzzle of finite-temperature Quantum Chromodynamics is the lock-
ing between center-symmetry breaking (deconfinement, signaled by the Polyakov loop Re P) and
chiral-symmetry restoration (signaled by the drop of the chiral condensate Σ) across the thermal
crossover [5, 3]. In effective Polyakov–Nambu–Jona-Lasinio models [5] and lattice QCD ensem-
bles [3], configurations with larger Re P exhibit a suppressed chiral condensate Σ, producing a
negative Polyakov–chiral cross-covariance Cov(Re P, Σ) < 0. Yet rigorous, cluster-expansion-free
proofs of both the strict sign Cov(Re P, Σ) < 0 in exact reduced models and quantitative non-
perturbative cross-covariance ceilings in full 4D dynamical lattice QCD have remained sparse.
This paper establishes three non-perturbative theorems bridging exact 1D finite-temperature
staggered QCD [4] and full 4D dynamical Bakry–Émery lattice QCD [7, 6, 1, 2]:
• Theorem 2.1 (Exact 1D reduction and universal SU(2) anti-correlation): For
every even Nτ = 2K ≥2 and bare mass m > 0, Σ1D(U; m, Nτ) = α(m, Nτ) fW (P; c), where
c = cosh(Nτ arcsinh m) and α(m, Nτ) = sinh(Nτ arcsinh m)/
√
1 + m2 are exact integer
polynomials in m. For SU(2), Chebyshev’s inequality proves Cov(Re P, Σ1D) < 0 for every
Nf ≥0, every m > 0, and every pure-gauge Polyakov potential, with exact rational formulas
for Nf ∈{1, 2}.
Date: December 1, 2026.
1


2
LLUÍS ERIKSSON
• Theorem 3.1 (Exact multivariate SU(3) Weyl-integral anti-correlation for Nf =
1, 2):
For SU(3), fW depends on two independent eigenangles and univariate Cheby-
shev fails. Exact Weyl-integral Laurent extraction yields closed-form rational expressions
for ⟨Re P⟩, Cov(Re P, Σ1D), Var(Re P), Var(Σ1D), and ρ2. Shifting c = 1 + x produces
strictly positive integer coeﬀicient vectors of length 5 (Nf = 1) and 11 (Nf = 2), proving
Cov(Re P, Σ1D) < 0 globally for every c > 1, with ρ →−868/√1,071,997 ≈−0.838345 as
c →1+ (Nf = 2).
• Theorem 4.1 (4D dynamical Bakry–Émery cross-covariance and Polyakov con-
centration): On any 4D even torus (Ns, Nτ ≥4, κQCD > 0), the sharp Polyakov gradient
bound ∥∇HS Re P∥2
HS ≤N2
τ /(NV ) paired with our O(m−10) midpoint-cancellation chiral
gradient bound proves NV | CovQCD(Re P, Σ)| ≤Nτ
p
B∗
Σ(m)/κQCD = O(Nτ/(κQCDm5))
(up to > 44.659× sharper than the naive O(m−2) bound at m = 12) together with Herbst
sub-Gaussian Polyakov concentration.
2. Exact 1D Staggered Reduction and Universal SU(2) Anti-Correlation
Consider an even temporal ring TNτ (Nτ = 2K ≥2) carrying link variables U0, . . . , UNτ−1 ∈
SU(N) (N ≥2) and Polyakov loop P := U0U1 · · · UNτ−1 ∈SU(N) with eigenvalues {eiθa}N
a=1
(PN
a=1 θa ≡0 (mod 2π)). The 1D anti-periodic staggered Dirac operator acts on ψ : TNτ →CN
by
D1D(U)ψ

t := 1
2
σtUtψt+1 −σt−1U †
t−1ψt−1

,
σt := (−1)δt,Nτ −1.
For Nf ≥0 degenerate quark flavors of mass m > 0 and any bounded measurable class-function
pure-gauge potential Seﬀ(P) on SU(N), the 1D lattice QCD expectation is defined with respect
to the probability measure dµ1D(U) ∝e−Seﬀ(P) det(mI + D1D(U))Nf QNτ−1
t=0
dUt. Define the real
Polyakov loop and dimensionless chiral density:
Re P := 1
N Re Tr(P) = 1
N
N
X
a=1
cos θa,
fW (P; c) := 1
N
N
X
a=1
1
c + cos θa
,
(1)
and the 1D staggered chiral condensate Σ1D(U; m, Nτ) :=
1
NNτ ∂m ln det(mI + D1D(U)).
Theorem 2.1 (Exact 1D finite-temperature staggered reduction and SU(2) anti-correlation). Let
N ≥2, Nτ = 2K ≥2 even, and m > 0.
Set c := cosh(Nτ arcsinh m) > 1 and α(m, Nτ) :=
sinh(Nτ arcsinh m)
√
1+m2
> 0.
(1) (Exact determinant and polynomial rationality.) For every U ∈SU(N)Nτ ,
det
mI + D1D(U)

= 2N(1−Nτ)
N
Y
a=1
(c + cos θa) > 0,
Σ1D(U; m, Nτ) = α(m, Nτ) fW (P; c). (2)
Moreover, (c2, α2) = (1 + 2m2, 2m) and the exact recurrence c2(k+1) = (1 + 2m2)c2k +
2m(1 + m2)α2k, α2(k+1) = 2mc2k + (1 + 2m2)α2k shows that both c and α(m, 2K) are exact
polynomials in m with positive integer coeﬀicients (hence rational for every m ∈Q>0).
(2) (Universal SU(2) Polyakov–chiral anti-correlation.) For N = 2, every Nf ≥0, every m > 0,
and every bounded measurable pure-gauge potential Seﬀ(P) on SU(2),
Cov1D
Re P, Σ1D

< 0.
(3)


POLYAKOV–CHIRAL CROSS-CORRELATION BOUNDS IN LATTICE QCD
3
(3) (Exact rational SU(2) Weyl-integral formulas at Seﬀ≡0.) Setting Q2,1(c) := 4c2 + 1 and
Q2,2(c) := 8c4 + 12c2 + 1, for Nf = 1 and Nf = 2 respectively:
⟨Re P⟩2,1 =
2c
Q2,1
,
Cov2,1(Re P, fW ) = −4c2 −1
Q2
2,1
< 0,
ρ2
2,1 =
(4c2 −1)2
2(8c4 −2c2 + 1),
(4)
⟨Re P⟩2,2 = 4c(2c2 + 1)
Q2,2
,
Cov2,2(Re P, fW ) = −16c6 + 6c2 −1
Q2
2,2
< 0,
(5)
with Var2,2(Re P) = 128c8+64c6+120c4−20c2+5
8Q2
2,2
, Var2,2(fW ) = 2(8c4−2c2+1)
Q2
2,2
, and exact chiral
limits (c →1+) ρ2,1 →−3
√
14
14
and ρ2,2 →−2
√
231
33
, while ρ2,Nf →−1 as c →∞.
Proof. (1) Gauge invariance of det(mI + D1D(U)) allows diagonalizing P = diag(eiθ1, . . . , eiθN )
and distributing each phase uniformly along the ring as eiθa/Nτ . In temporal Fourier modes k =
0, . . . , Nτ −1, D1D on color a has eigenvalues i sin (2k+1)π+θa
Nτ
. Writing m = sinh η (η := arcsinh m >
0), the Chebyshev product identity on even Nτ = 2K gives Q2K−1
k=0
sinh η + i sin (2k+1)π+θ
2K

=
21−2K(cosh(2Kη) + cos θ) = 21−Nτ (c + cos θ) (matching the Nτ-th roots of −eiθ via z −z−1 =
2i sin ϕ).
Differentiating
1
NNτ ln det(mI + D1D) with respect to m using
dc
dm =
Nτ sinh(Nτη)
√
1+m2
=
Nτα(m, Nτ) yields (2).
The addition formulas for cosh(2(k + 1)η) and sinh(2(k + 1)η) with
cosh(2η) = 1 + 2m2 and sinh(2η) = 2m
√
1 + m2 yield the stated integer recurrence.
(2) On SU(2), θ2 = −θ1 implies Re P = cos θ and fW (P; c) = (c + cos θ)−1. Since g(u) := u
is strictly increasing and h(u) := (c + u)−1 is strictly decreasing on u = cos θ ∈[−1, 1], and the
Haar-weighted probability measure has full support on [−1, 1] for any bounded Seﬀ, Chebyshev’s
integral identity
Cov(Re P, fW ) = 1
2
ZZ
[−1,1]2(u −v)

1
c + u −
1
c + v

dν(u) dν(v) < 0
holds strictly; multiplying by α(m, Nτ) > 0 gives (3).
(3) On SU(2) with Seﬀ≡0, normalized Haar integration of a class function of cos θ = 1
2(z +z−1)
extracts the constant term [z0] of 1
2(2−z2−z−2) times the integrand, while det(cI2+ 1
2(P +P †))Nf =
(c+cos θ)2Nf . Because fp
W (c+cos θ)2Nf = (c+cos θ)2Nf−p is a Laurent polynomial for p ∈{0, 1, 2}
whenever Nf ≥1, direct constant-term extraction gives Z2,1 =
1
4Q2,1, Z2,2 =
1
8Q2,2, and all
moments in (4)–(5). For c > 1, 4c2 −1 > 3 > 0 and 16c6 + 6c2 −1 > 21 > 0; setting c = 1 gives
ρ2
2,1(1) =
9
14 and ρ2
2,2(1) = 4·212
7·297 = 28
33 = 4·231
332 , yielding ρ2,1(1) = −3
√
14
14
and ρ2,2(1) = −2
√
231
33
.
□
3. Exact Multivariate SU(3) Weyl-Integral Anti-Correlation
For SU(3), the eigenangles (θ1, θ2, θ3) with θ3 = −θ1 −θ2 have two independent degrees of
freedom, so fW (P; c) =
1
3
P3
a=1(c + cos θa)−1 is not a function of Re P =
1
3
P3
a=1 cos θa alone
(for example, P1 = diag(1, −1, −1) and P2 = diag(eiϕ, e−iϕ, 1) with cos ϕ = −2/3 have identical
Re P = −1/3 yet distinct fW ). Consequently, univariate Chebyshev anti-correlation fails in SU(3).
Nevertheless, for Seﬀ≡0 and Nf ∈{1, 2}, exact SU(3) Weyl integration yields closed-form rational
formulas and a global algebraic positivity proof valid for all c > 1.
Theorem 3.1 (Exact multivariate SU(3) Polyakov–chiral anti-correlation for Nf = 1, 2). Consider
1D SU(3) staggered lattice QCD (Seﬀ≡0) on any even temporal ring TNτ (Nτ ≥2) at bare mass
m > 0 (c = cosh(Nτ arcsinh m) > 1).


4
LLUÍS ERIKSSON
(1) (One flavor, Nf = 1.) Setting Q3,1(c) := 4c3 −2c + 1 > 0,
⟨Re P⟩3,1 = 4c2 + 2c −1
6Q3,1(c)
> 0,
Cov3,1(Re P, fW ) = −8c4 + 8c3 −2c2 −4c
9 Q3,1(c)2
< 0.
(6)
(2) (Two flavors, Nf = 2.) Setting Q3,2(c) := 16c6 −8c4 + 16c3 + 3c2 −6c + 2 > 0,
⟨Re P⟩3,2 = 64c5 + 48c4 −16c3 + 12c2 + 16c −5
12 Q3,2(c)
> 0,
Cov3,2(Re P, fW ) = −
P10(c)
36 Q3,2(c)2 < 0,
Var3,2(Re P) =
P12(c)
144 Q3,2(c)2 ,
Var3,2(fW ) =
P8(c)
9 Q3,2(c)2 ,
(7)
where
P10(c) := 512c10 + 768c9 −128c8 −640c7 + 32c6 + 288c5 + 40c4 + 48c3 −12c2 −39c −1,
P12(c) := 2048c12 + 2048c11 −2048c10 −1024c9 + 1536c8 + 256c7
+ 544c6 + 448c5 −664c4 −152c3 + 174c2 + 4c + 11,
P8(c) := 128c8 + 256c7 + 128c6 −192c5 −40c4 + 16c3 + 28c2 + 8c + 5.
In particular, Cov3,Nf (Re P, Σ1D) < 0 holds strictly for every m > 0 and Nf ∈{1, 2}, and
the Nf = 2 Pearson correlation ρ3,2(Re P, Σ1D) = −
P10(c)
√
P12(c) P8(c) ∈(−1, 0) obeys the exact
chiral limit limc→1+ ρ3,2 = −
868
√1,071,997 ≈−0.838345 and limc→∞ρ3,2 = −1.
Proof. By Weyl’s integration formula on SU(3), with za := eiθa (z3 = (z1z2)−1) and cos θa = 1
2(za +
z−1
a ), the normalized Haar integral of any class Laurent polynomial F(z1, z2) equals the constant
term [z0
1z0
2] of 1
6|∆(z1, z2, z3)|2F(z1, z2), where ∆(z1, z2, z3) = (z1−z2)(z2−z3)(z3−z1). For Nf = 1,
D1 := Q3
a=1(c + cos θa) and fW D1 = 1
3
P
a<b(c + cos θa)(c + cos θb) are exact symmetric Laurent
polynomials; extracting [z0
1z0
2] yields Z3,1 = 1
4Q3,1 and (6). For Nf = 2, D2
1, fW D2
1 = (fW D1)D1,
and f2
W D2
1 = (fW D1)2 are all exact Laurent polynomials, yielding Z3,2 = 1
16Q3,2 and (7).
To prove global strict negativity Cov3,Nf (Re P, fW ) < 0 for every c ≥1, substitute c = 1 + x
(x ≥0):
P4(1 + x) :=
8c4 + 8c3 −2c2 −4c


c=1+x = 8x4 + 40x3 + 70x2 + 48x + 10 > 0,
P10(1 + x) = 512x10 + 5888x9 + 29824x8 + 87424x7 + 164000x6 + 205664x5
+ 174888x4 + 100112x3 + 37396x2 + 8401x + 868 > 0,
P8(1 + x) = 128x8 + 1280x7 + 5504x6 + 13120x5 + 18840x4
+ 16624x3 + 8796x2 + 2576x + 337 > 0.
Since every coeﬀicient in each shifted polynomial is a strictly positive integer (and Q3,1(1 + x) =
4x3 +12x2 +10x+3 > 0, Q3,2(1+x) = 16x6 +96x5 +232x4 +304x3 +243x2 +112x+23 > 0), both
Cov3,1 and Cov3,2 are strictly negative for every c ≥1. Evaluating at c = 1 gives P10(1) = 868,
P12(1) = 3181, P8(1) = 337, and 3181 · 337 = 1,071,997, yielding ρ3,2(1) = −
868
√1,071,997; as c →∞,
P10(c)
√
P12(c)P8(c) =
512c10(1+O(c−1))
√
2048·128 c10(1+O(c−1)) →1.
□
4. Non-Perturbative 4D Bakry–Émery Cross-Covariance Bounds
Let Λ := T3
Ns × TNτ (Ns, Nτ ≥4 even, Vs := N3
s , V := NτVs, |E| = 4V ) carry SU(N) gauge
links equipped with the Hilbert–Schmidt metric ⟨X, Y ⟩HS := Tr(X†Y ) on su(N) (RicHS = N
2 I),
unoriented-plaquette Wilson action SW (U) := β
N
P
P Re Tr(I −UP ) (γ := β/N2 ≥0), and Nf ≥1


POLYAKOV–CHIRAL CROSS-CORRELATION BOUNDS IN LATTICE QCD
5
unrooted staggered flavors of mass m > 0 (SF := −Nf ln det(mI + Dhop(U))). Here the anti-
Hermitian 4D staggered hopping operator acts on ψ : Λ →CN by
Dhop(U)ψ

(x) := 1
2
4
X
µ=1
ηµ(x)

σµ(x) Uµ(x)ψ(x + ˆµ) −σµ(x −ˆµ) Uµ(x −ˆµ)†ψ(x −ˆµ)

,
with staggered signs ηµ(x) := (−1)
∑
ν<µ xν, periodic spatial BC (σ1 = σ2 = σ3 ≡1), and anti-
periodic temporal BC σ4(x) := (−1)δx4,Nτ −1. Define the spatially averaged real Polyakov loop and
4D staggered chiral condensate:
Re P(U) :=
1
NVs
X
x∈T3
Ns
Re Tr
 Nτ−1
Y
t=0
U4(x, t)
!
,
Σ(U; m) :=
m
NV Tr
(m2I −Dhop(U)2)−1
, (8)
together with the Bakry–Émery curvature floor and midpoint-cancellation chiral gradient ceiling:
κQCD(N, Nf, m, γ) := N
1
2 −24γ

−Nf
m + 1
2m2 ,
Bnaive
Σ
(m) :=
1
2m4 ,
Bmid
Σ
(m) := 1024(m2 + 8)2
m6(m2 + 16)4 ,
B∗
Σ(m) := min
Bnaive
Σ
(m), Bmid
Σ
(m)

.
(9)
Theorem 4.1 (4D dynamical Bakry–Émery Polyakov–chiral cross-covariance and concentration).
Let D = 4, N ≥2, Nf ≥1, Ns, Nτ ≥4 even, β ≥0, and m > 0.
(1) (Sharp Polyakov and O(m−10) midpoint-cancellation chiral gradient ceilings.) For every
U ∈SU(N)|E|,


∇HS Re P(U)


2
HS ≤N2
τ
NV ,


∇HSΣ(U; m)


2
HS ≤B∗
Σ(m)
NV
,
(10)
where the Polyakov gradient ceiling
N2
τ
NV is sharp for every even N ≥2.
(2) (Cross-covariance and Polyakov Herbst concentration.) Whenever κQCD(N, Nf, m, γ) > 0,
NV


CovQCD(Re P, Σ)


 ≤
Nτ
p
B∗
Σ(m)
κQCD(N, Nf, m, γ) = O

Nτ
κQCD m5

,
NV VarQCD(Re P) ≤
N2
τ
κQCD(N, Nf, m, γ),
µQCD


Re P(U) −⟨Re P⟩QCD


 ≥δ

≤2 exp

−κQCD
2N2τ
NV δ2

(∀δ > 0).
(11)
Proof. (1) Varying the temporal link U4(x, t) 7→esXU4(x, t) (X ∈su(N)) gives
d
ds


s=0 Re P(U) =
1
NVs
Re Tr
XP (t)
x

=

X, −
1
NVs
πsu(N)
P (t)
x

HS
,
where P (t)
x
:= U4(x, t) · · · U4(x, t −1) ∈SU(N) and πsu(N)(A) := 1
2(A −A†) −
1
2N Tr(A −A†)IN
is the orthogonal projection onto su(N).
Since πsu(N) is a contraction and ∥1
2(P −P †)∥2
HS =
PN
a=1 sin2 θa ≤N, summing over all V = NτVs temporal links yields


∇HS Re P(U)


2
HS =
1
N2V 2
s
X
x,t


πsu(N)(P (t)
x )


2
HS ≤V · N
N2V 2
s
= Nτ
NVs
= N2
τ
NV ,
which is saturated for every even N = 2r at Px = diag(i, −i, . . . , i, −i) ∈SU(2r).


6
LLUÍS ERIKSSON
For Σ(U; m), setting M := (m2I −D2
hop)−1, differentiating along η ∈su(N)|E| yields dΣ[η] =
2m
NV Re Tr(M2Dhop dDhop[η]). On any 4D even torus with Ns, Nτ ≥4, no 2-step closed loop has
nonzero trace except back-and-forth traversals along each link, giving the gauge-invariant trace
identity Tr(Dhop(U)2) ≡−2NV and hence Tr(Dhop dDhop[η]) ≡0. Subtracting the spectral mid-
point cmid := 1
2
 1
m4 +
1
(m2+16)2

of M2 (since ∥Dhop∥op ≤4 gives spec(M2) ⊆[(m2 + 16)−2, m−4])
leaves dΣ[η] unchanged:
dΣ[η] = 2m
NV Re Tr
(M2 −cmidI)Dhop dDhop[η]

.
Using ∥M2 −cmidI∥op ≤
16(m2+8)
m4(m2+16)2 , ∥Dhop∥2
HS = −Tr(D2
hop) = 2NV , and ∥dDhop[η]∥2
HS = 1
2∥η∥2
HS
(valid since Ns, Nτ ≥4) yields ∥∇HSΣ∥2
HS ≤
2m2
(NV )2 ·2NV · 256(m2+8)2
m8(m2+16)4 = Bmid
Σ
(m)
NV
. Without midpoint
subtraction, using ∥M∥op ≤m−2 and supλ∈R
|λ|
m2+λ2 =
1
2m gives ∥M2Dhop∥HS ≤
√
NV
2m3 and hence
Bnaive
Σ
(m) =
1
2m4 (note that pairing ∥M2∥op ≤m−4 directly with ∥Dhop∥2
HS = 2NV gives the
intermediate un-subtracted bound
4
m6 , against which Bmid
Σ
(m) = O(m−10) still improves the cross-
covariance exponent from O(m−3) to O(m−5) and sharpens the bound by > 10.5× at m = 12),
proving (10).
(2) In D = 4, each unoriented plaquette has 4-edge Hessian bound 4 β
N and each link lies in 6
plaquettes, giving | HessHS SW (η, η)| ≤24γN∥η∥2
HS. For S1
F = −ln det(mI + Dhop), differentiating
twice gives
HessHS S1
F (η, η) = Tr
G dDhop[η] G dDhop[η]

−Tr
G d2Dhop[η, η]

,
where G = (mI+Dhop)−1 = mM −MDhop. Because d2Dhop[η, η] is anti-Hermitian and off-diagonal
in bipartite site parity, Re Tr(mM d2Dhop[η, η]) = 0, leaving


Tr(MDhop d2Dhop[η, η])


 ≤∥MDhop∥op∥d2Dhop[η, η]∥1 ≤
1
2m∥η∥2
HS,


Tr(G dDhop[η] G dDhop[η])


 ≤∥G∥2
op∥dDhop[η]∥2
HS ≤
1
2m2 ∥η∥2
HS.
Summing over Nf flavors yields | HessHS SF (η, η)| ≤Nf m+1
2m2 ∥η∥2
HS and hence RicHS + HessHS(SW +
SF ) ⪰κQCDI. When κQCD > 0, the Bakry–Émery Poincaré inequality [1, 2] gives VarQCD(Re P) ≤
N2
τ
κQCDNV and VarQCD(Σ) ≤
B∗
Σ(m)
κQCDNV . Applying Cauchy–Schwarz,


CovQCD(Re P, Σ)


 ≤
q
VarQCD(Re P) VarQCD(Σ),
yields the first line of (11), while the Herbst log-Sobolev argument applied to (10) yields the sub-
Gaussian tail.
□
5. Certified 140-Digit Benchmarks and Diagnostics
All 24 benchmark rows across Tables 1–3 are certified in exact rational arithmetic (Python
Fraction) and true 140-digit algebraic interval arithmetic (mpmath.iv at 140 decimal digits, zero
black-box special functions, zero quadrature, exact integer outward rounding).
6. Reproducibility, Independent Verification, and Physical Scope
(1) Exact rational and 140-digit algebraic certification: All scripts, data, and Lean
certificates are archived at AIRR record ARR-2026-77Z7PB3RQK8SNAEV. Running the certi-
fication script certify_polyakov_chiral.py regenerates certs_polyakov_chiral.json
(all 24 rows of Tables 1–3) using exact rational arithmetic and 140-digit mpmath.iv square
roots (zero black-box special functions, zero quadrature, exact integer outward rounding).


POLYAKOV–CHIRAL CROSS-CORRELATION BOUNDS IN LATTICE QCD
7
Table 1. Certified exact rational 1D SU(3) Polyakov–chiral anti-correlation bench-
marks (Theorem 3.1). Row 1 reports the chiral limit c →1+ of the dimensionless ob-
servable fW ; Rows 2–10 report physical Cov(Re P, Σ1D) = α(m, Nτ) Cov(Re P, fW )
at exact rational (c, α).
Row
Nf
(Nτ, m)
c
⟨Re P⟩
Cov(Re P, Σ1D)
ρ(Re P, Σ1D)
1
2
chiral† (c →1+)
1
[0.431159, 0.431160]
[−0.045579, −0.045578]†
[−0.838346, −0.838345]
2
2
(2, 1/4)
9/8
[0.397309, 0.397310]
[−0.022212, −0.022211]
[−0.880254, −0.880253]
3
2
(2, 1/2)
3/2
[0.307331, 0.307332]
[−0.034641, −0.034640]
[−0.945092, −0.945091]
4
2
(2, 1)
3
[0.139330, 0.139331]
[−0.018281, −0.018280]
[−0.989293, −0.989292]
5
2
(4, 1/4)
49/32
[0.300925, 0.300926]
[−0.037902, −0.037901]
[−0.948041, −0.948040]
6
2
(4, 1/2)
7/2
[0.116226, 0.116227]
[−0.019434, −0.019433]
[−0.992174, −0.992173]
7
2
(2, 2)
9
[0.040212, 0.040213]
[−0.003219, −0.003218]
[−0.998702, −0.998701]
8
1
(2, 1/4)
9/8
[0.236672, 0.236673]
[−0.048283, −0.048282]
—
9
1
(2, 1/2)
3/2
[0.159420, 0.159421]
[−0.047890, −0.047889]
—
10
1
(2, 1)
3
[0.066343, 0.066344]
[−0.017470, −0.017469]
—
Table 2. Certified exact rational 1D SU(2) Polyakov–chiral anti-correlation bench-
marks (Theorem 2.1).
Rows 1 and 4 report exact chiral limits c →1+ of fW
(ρ2,1 = −3
√
14/14, ρ2,2 = −2
√
231/33).
Row
Nf
(Nτ, m)
c
⟨Re P⟩
Cov(Re P, Σ1D)
ρ(Re P, Σ1D)
1
1
chiral† (c →1+)
1
[0.400000, 0.400000]
[−0.120000, −0.120000]†
[−0.801784, −0.801783]
2
1
(2, 1/2)
3/2
[0.300000, 0.300000]
[−0.080000, −0.080000]
[−0.929982, −0.929981]
3
1
(2, 1)
3
[0.162162, 0.162163]
[−0.051133, −0.051132]
[−0.985232, −0.985231]
4
2
chiral† (c →1+)
1
[0.571428, 0.571429]
[−0.047620, −0.047619]†
[−0.921133, −0.921132]
5
2
(2, 1/2)
3/2
[0.481751, 0.481752]
[−0.041505, −0.041504]
[−0.946491, −0.946490]
6
2
(4, 1/2)
7/2
[0.264738, 0.264739]
[−0.048643, −0.048642]
[−0.989448, −0.989447]
Table
3. Certified
4D
dynamical
Bakry–Émery
cross-covariance
ceilings
NV | CovQCD(Re P, Σ)|
≤
Nτ
p
B∗
Σ(m)/κQCD,
Polyakov-variance
ceilings
NV VarQCD(Re P)
≤
N2
τ /κQCD,
and midpoint-cancellation sharpening gain
q
Bnaive
Σ
/B∗
Σ (Theorem 4.1).
Row
(N, Nf, Nτ, m, γ)
κQCD ≥
NV | CovQCD | ≤
NV VarQCD(Re P) ≤
Gain ≥
1
(3, 2, 4, 4, 1/200)
0.827500
5.665 × 10−2
19.335348
3.771×
2
(3, 2, 4, 6, 1/200)
0.945555
1.020 × 10−2
16.921270
8.147×
3
(3, 2, 4, 8, 1/200)
0.999375
2.815 × 10−3
16.010007
15.713×
4
(3, 2, 4, 12, 1/200) 1.049722
4.190 × 10−4
15.242128
44.659×
5
(3, 2, 6, 8, 1/100)
0.639375
6.599 × 10−3
56.304986
15.713×
6
(3, 2, 6, 12, 1/100) 0.689722
9.566 × 10−4
52.194926
44.659×
7
(3, 3, 4, 10, 1/100) 0.615000
1.671 × 10−3
26.016261
27.531×
8
(2, 2, 4, 10, 1/100) 0.410000
2.506 × 10−3
39.024391
27.531×
(2) Independent 4/4 numerical, Monte Carlo, and 3D gradient verification: Run-
ning pytest -q on test_polyakov_chiral.py passes all 4/4 tests: (i) direct 1D matrix
determinants and traces for N ∈{2, 3} and Nτ ∈{2, 4, 6} matching (2) to < 10−12; (ii)
40,000-sample Haar Monte Carlo on SU(2) and SU(3) matching (4)–(7); (iii) 3D 43 SU(2)


8
LLUÍS ERIKSSON
c
ρ(Re P, Σ1D)
1
2
3
4
5
6
-1.00
-0.95
-0.90
-0.85
-0.80
-0.75
SU(3), Nf = 2
SU(2), Nf = 2
SU(2), Nf = 1
(a) Exact 1D anti-correlation ρ(c)
c
−Cov(Re P, fW )
1
2
3
4
0.00
0.04
0.08
0.12
SU(3), Nf = 2
SU(3), Nf = 1
SU(2), Nf = 1
(b) Strict anti-correlation −Cov > 0
Figure 1. Exact 1D Polyakov–chiral anti-correlation diagnostics from Theo-
rems 2.1 and 3.1. (a) Pearson correlation ρ(Re P, Σ1D) vs. c = cosh(Nτ arcsinh m) ∈
[1, 6], remaining strictly negative in the chiral limit c →1+ (−0.838345 for
SU(3), Nf = 2) and approaching −1 as c →∞. (b) Magnitude −Cov(Re P, fW ) > 0
across c ∈[1, 4], certified strictly positive globally by shifted-polynomial positivity.
central finite-difference link gradients matching analytic gradients to < 10−9 and obeying
both (10) ceilings; and (iv) independent 100-digit recomputation of all 24 rows.
(3) Standalone zero-axiom Lean 4.36.0 checking: Running generate_lean.py and lean
-DwarningAsError=true on PolyakovChiralCerts.lean passes with 0 warnings, 0 sorry,
and 0 axioms across all 5 theorems (#print axioms reports does not depend on any
axioms for every theorem). Formalization boundary: Lean mechanically verifies all shifted-
polynomial positivity vectors, polynomial agreement at 11 interpolation nodes (uniquely
determining polynomials of degree ≤10), and all 24 exported discrete inequalities via
rfl, whereas the analytic Weyl-integral and 4D Bakry–Émery derivations are proved in
Sections 2–4.
(4) Physical scope boundaries: Theorems 2.1 and 3.1 establish exact strict anti-correlation
Cov(Re P, Σ1D) < 0 in the 1D temporal-ring reduction (zero spatial hopping) at every
quark mass m > 0.
Theorem 4.1(1) holds for arbitrary 4D gauge configurations at all
β ≥0 and m > 0, while Theorem 4.1(2) bounds | CovQCD(Re P, Σ)| in the strong-coupling
heavy-quark regime κQCD > 0; proving strict negativity CovQCD(Re P, Σ) < 0 in full 4D
dynamical lattice QCD across the weak-coupling continuum crossover [3] remains open.
References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de Probabilités XIX, 1123:177–206,
1985.
[2] Dominique Bakry, Ivan Gentil, and Michel Ledoux. Analysis and Geometry of Markov Diffusion Operators.
Springer, 2014.
[3] A. Bazavov et al. Chiral and deconfinement aspects of the QCD transition. Physical Review D, 85:054503, 2012.
[4] Neven Bilić and Krešimir Demeterfi. One-dimensional QCD with finite chemical potential. Physics Letters B,
212(1):83–87, 1988.
[5] Kenji Fukushima. Chiral effective model with the Polyakov loop. Physics Letters B, 591(3–4):277–284, 2004.
[6] John B. Kogut and Leonard Susskind. Hamiltonian formulation of Wilson’s lattice gauge theories. Physical Review
D, 11(2):395–408, 1975.
[7] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
Independent Researcher, Östersund, Sweden
Email address: editor@airr.science
URL: https://airr.science/papers/ARR-2026-77Z7PB3RQK8SNAEV/

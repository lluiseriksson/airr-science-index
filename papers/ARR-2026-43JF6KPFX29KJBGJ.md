# Complete Resolution of Popescu's Free Circular T(1/2), LSI(1/2), and HWI(1/2) Conjectures, Exact Determinant Disintegration for U(N), and Spectral-Gap Separation on Classical Compact Lie Groups

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-43JF6KPFX29KJBGJ/](https://airr.science/papers/ARR-2026-43JF6KPFX29KJBGJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-43JF6KPFX29KJBGJ/ARR-2026-43JF6KPFX29KJBGJ-v1.pdf](https://airr.science/papers/ARR-2026-43JF6KPFX29KJBGJ/ARR-2026-43JF6KPFX29KJBGJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-43JF6KPFX29KJBGJ` (`v1`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Mathematics
- **Keywords:** Popescu T(1/2) LSI(1/2) HWI(1/2) conjectures, exact Fourier Wasserstein-2 identity on the circle, free circular logarithmic Sobolev inequality, Voiculescu free Fisher information, periodic Hilbert-Burgers soliton, spectral-split Legendre duality, determinant disintegration on U(N), classical compact Lie groups, Schur-Weyl Rothaus classification, Lean 4.36.0 formalization
- **AIRR-RATING-1.4 Screening:** 6.40/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202643jf6kpfx29kjbgj.v1](https://n2t.net/ark:/77985/a1arr202643jf6kpfx29kjbgj.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Resolution of Popescu's Free Circular T(1/2), LSI(1/2), and HWI(1/2) Conjectures, Exact Determinant Disintegration for U(N), and Spectral-Gap Separation on Classical Compact Lie Groups. AIRR.SCIENCE, ARR-2026-43JF6KPFX29KJBGJ (v1). https://airr.science/papers/ARR-2026-43JF6KPFX29KJBGJ/

```bibtex
@article{arr_2026_43jf6kpfx29kjbgj,
  author  = {Lluis Eriksson},
  title   = {{Complete Resolution of Popescu's Free Circular T(1/2), LSI(1/2), and HWI(1/2) Conjectures, Exact Determinant Disintegration for U(N), and Spectral-Gap Separation on Classical Compact Lie Groups}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-43JF6KPFX29KJBGJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-43JF6KPFX29KJBGJ/},
}
```

## Abstract

We completely resolve all three standing conjectures of Ionel Popescu (Adv. Math. 330, 2018, Section 8) for free functional inequalities on the unit circle T at zero potential Q = 0 -- proving T(1/2) with exact stability deficit and equality classification, while refuting both LSI(1/2) and HWI(1/2) -- and establish sharp finite-N and large-N logarithmic Sobolev inequalities (LSIs) on all four classical compact matrix Lie group families G_N in {SU(N), U(N), SO(N), Sp(N)} with their canonical bi-invariant Hilbert-Schmidt metric <X,Y>_HS = Tr(X* Y). First, for Popescu's circular transportation conjecture T(1/2), we prove in five lines that for every probability measure mu in P(T) and every cut point u in R, the squared geodesic and Popescu Wasserstein-2 distances to Haar measure alpha satisfy the exact Fourier identity W_2^2(mu,alpha) = cal_W_2^2(mu,alpha) = 2 sum_{k>=1} |mu_hat(k)|^2/k^2 = ||mu - alpha||_{H^{-1}(T)}^2 (identifying W_2^2(mu,alpha) with (2 pi)^2 times Watson's circular U^2 statistic). Comparing termwise with the logarithmic energy E_0(mu) = sum_{k>=1} |mu_hat(k)|^2/k immediately proves T(1/2) with exact deficit E_0(mu) - (1/2) cal_W_2^2(mu,alpha) = sum_{k>=2} ((k-1)/k^2)|mu_hat(k)|^2 >= 0, with equality iff dmu = (1 + a cos(theta - theta_0)) dalpha (a in [-1,1], the Gross-Witten-Wadia family). Second, we refute both LSI(1/2) and HWI(1/2): the elementary two-mode density p(theta) = 1 + (2/3)cos(theta) - (1/3)cos(2 theta) >= 0 gives I_0/(4 E_0) = 13/27 < 1/2, and since HWI(rho) => LSI(rho), both fail strictly; moreover our exact W_2^2 identity combined with Cauchy-Schwarz and F(p) >= (2/3)||p-1||_2^2 improves Popescu's HWI(1/4) in three lines to rho_*^HWI >= (2 sqrt(6) - 3)/6 approx 0.31650 > 1/4. For the sharp free circular LSI constant c_*^free = 2 rho_*^LSI, we prove attainment by a non-constant minimizer p_* in C^{1/4}(T) cap C^infty({p_* > 0}) whose zero set must have strictly positive Haar measure alpha({p_* = 0}) > 0 (mandatory free boundary and proper compact support) solving the periodic Hilbert-Burgers soliton equation p_* p_*' = -c_*^free H p_* on {p_* > 0}, and establish the unconditional zero-float 50-digit interval-certified enclosure 91/100 = 0.9100 <= c_*^free <= 0.915565 < 71/76 < 26/27 < 1 (equivalently 0.4550 <= rho_*^LSI <= 0.457783 < 1/2), narrowing the two-decade gap [1/2, 1] by 98.89%. Third, via a five-line determinant disintegration conditioning entropy on det: U(N) -> S^1, we prove rho_LSI(U(N)) >= rho_LSI(SU(N)) >= ((N^2-1)/(N^2-2))(N/2) > N/2 for all N >= 2, improving Meckes's (2019, Theorem 5.16) C_{U(N)} <= 6/N by >3x for all N >= 2 (4.5x at N = 2). Fourth, we classify spectral-gap saturation across all classical compact matrix groups (rho_LSI = lambda_1 iff G_N in {U(1), SO(2), SU(2), Sp(1)}) via closed-form Schur-Weyl Rothaus excesses with orthogonal-symplectic duality Delta_4(SO(2k)) = Delta_4(Sp(k-1)), and prove the universal macroscopic gap 1/2 <= liminf rho_LSI/lambda_1 <= limsup rho_LSI/lambda_1 <= c_*^free <= 0.915565 < 1. All algebraic identities are machine-checked in 33 standalone zero-import Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice) paired with an AST-audited zero-float 50-digit certifier (PASS_ZERO_FLOAT, 6/6 pytest).

## Full Text

AIRR.SCIENCE · ARR-2026-43JF6KPFX29KJBGJ v1 [Mathematical physics] 13 Dec 2026

Complete Resolution of Popescu’s Free Circular T (1/2),
LSI(1/2), and HWI(1/2) Conjectures, Exact Determinant
Disintegration for U(N ), and Spectral-Gap Separation
on Classical Compact Lie Groups
Lluis Eriksson
Independent Researcher, Östersund, Sweden

December 9, 2026

Abstract
We completely resolve all three standing conjectures of Ionel Popescu (Adv. Math. 330, 2018,
Section 8) for free functional inequalities on the unit circle T at zero potential Q ≡ 0—proving
T (1/2) with exact stability deficit and equality classification, while refuting both LSI(1/2) and
HWI(1/2)—and establish sharp finite-N and large-N logarithmic Sobolev inequalities (LSIs)
on all four classical compact matrix Lie group families GN ∈ {SU(N ), U(N ), SO(N ), Sp(N )}
with their canonical bi-invariant Hilbert–Schmidt metric ⟨X, Y ⟩HS = Tr(X ∗ Y ).
First, for Popescu’s circular transportation conjecture T (1/2), we prove in five lines that
for every probability measure µ ∈ P(T) and every cut point u ∈ R, the squared geodesic and
Popescu Wasserstein-2 distances to Haar measure α satisfy the exact Fourier identity
W22 (µ, α) = W22 (µ, α) = 2

∞
X
|µ̂(k)|2
k=1

k2

= ∥µ − α∥2Ḣ −1 (T) ,

2
independent of the cut point (identifying W22 (µ, α) with (2π)2 times Watson’s
P∞circular 2U
statistic). Comparing termwise with the logarithmic energy E0 (µ) = E(µ) = k=1 |µ̂(k)| /k
immediately P
proves Popescu’s T (1/2) conjecture with the exact deficit identity E0 (µ) −
∞ k−1
1
2
2
k=2 k2 |µ̂(k)| ≥ 0, with equality if and only if dµ(θ) = (1+a cos(θ −θ0 )) dα(θ)
2 W2 (µ, α) =
(a ∈ [−1, 1], the Gross–Witten–Wadia family).
Second, in sharp contrast, we refute both Popescu’s LSI(1/2) and HWI(1/2)
R conjectures.
1
In Popescu’s normalization LSI(ρ) (E0 (µ) ≤ 4ρ
I0 (µ) with I0 = F (µ) = T (Hp)2 p dα =
R 3
1
LSI
free
= 12 cfree
:= inf µ̸=α F (µ)/(2E(µ)). The
∗ , where c∗
3 ( T p dα − 1)), the sharp constant is ρ∗
2
1
elementary two-mode density p(θ) = 1 + 3 cos θ − 3 cos(2θ) ≥ 0 already violates LSI(1/2)
I0
1
with 4E
= 13
27 < 2 , and since HWI(ρ) ⇒ LSI(ρ), both LSI(1/2) and HWI(1/2) fail strictly.
0
Combining our exact W22 identity with Cauchy–Schwarz and F (p) ≥ 23 ∥p − 1∥2L2 yields an
√
elementary three-line lower bound ρHWI
≥ 2 66−3 ≈ 0.31650 > 14 , strictly improving Popescu’s
∗
HWI(1/4). For cfree
∗ , we prove that the infimum is attained by a non-constant minimizer
p∗ ∈ C 1/4 (T) ∩ C ∞ ({p∗ > 0}) whose zero set must have strictly positive Haar measure
α({p∗ = 0}) > 0 (mandatory free boundary and proper compact support supp(p∗ ) ⊊ T) and
which solves the periodic Hilbert–Burgers soliton equation p∗ p′∗ = −cfree
∗ Hp∗ on {p∗ > 0}. We
narrow the two-decade gap [ 12 , 1] by 98.89% in width via an unconditional, zero-float 50-digit
interval-certified two-sided enclosure

91
71
26
= 0.9100 ≤ cfree
≤ 0.915565 <
<
< 1,
∗
100
76
27
13
1
equivalently
0.4550 ≤ ρLSI
≤ 0.457783 <
< ,
∗
27
2
improving the standing Hiai–Petz–Ueda / Popescu lower bound 12 by +82.0% via hierarchical
K-mode spectral-split Legendre duality (21 explicit 1D intervals tabulated in Appendix A

1


91
certifying 1809
2000 = 0.9045, plus 11 1D intervals and 207 3D boxes certifying 100 ) and an explicit
exact-Q strictly positive degree-24 trigonometric polynomial upper witness tabulated in full
(high-resolution extremizer cfree
≈ 0.91486259).
∗
Third, via a five-line exact determinant-disintegration argument conditioning entropy on
2
N
−1 N
det : U(N ) → S 1 , we prove ρLSI (U(N )) ≥ ρLSI (SU(N )) ≥ N
N 2 −2 2 > 2 for every N ≥ 2.
R
In Meckes’s normalization Ent(f 2 ) ≤ 2CG |∇HS f |2 (CG = 1/ρLSI (G)), this gives CU(N ) ≤
2(N 2 −2)
2
N (N 2 −1) < N , improving the Meckes–Meckes (2013) / Meckes (2019, Theorem 5.16) unitary
LSI constant CU(N ) ≤ N6 by a factor strictly exceeding 3 for all N ≥ 2 (and 4.5× at N = 2),

and extending verbatim to det-factored and adjoint-invariant U(N ) gauge measures.
Fourth, we classify spectral-gap saturation across all classical compact matrix groups:
ρLSI (GN ) = λ1 (GN ) holds if and only if GN ∈ {U(1), SO(2), SU(2), Sp(1)} (S 1 and S 3 ),
with explicit closed-form Schur–Weyl third- and fourth-order Rothaus excesses exhibiting the
orthogonal–symplectic duality ∆4 (SO(2k)) = ∆4 (Sp(k − 1)) = 4/((2k + 1)(2k − 3)). Across all
four families we further prove the universal macroscopic gap 12 ≤ lim inf N →∞ ρLSI (GN )/λ1 (GN )
and lim supN →∞ ρLSI (GN )/λ1 (GN ) ≤ cfree
≤ 0.915565 < 1. All algebraic identities are
∗
machine-checked in 33 standalone zero-import Lean 4.36.0 theorems (0 sorryAx, 0 Classical.
choice) paired with an AST-audited zero-float 50-digit certifier and test suite.

1

Introduction and Main Results

A compact Riemannian manifold (M, g) with normalized volume measure µ satisfies a logarithmic
Sobolev inequality (LSI) with constant ρ > 0 (equivalently inverse constant C = 1/ρ) if
Entµ (f ) :=
2

Z

f log f dµ −
2

M

2

Z
M


f dµ log
2

Z

2


f dµ
M

2
≤
ρ

Z

|∇f |2 dµ

M

(1)

for all smooth f : M → R. Writing h = f 2 / f 2 dµ for the density of a probability measure
ν = h µ, (1) takes the relative-entropy / Fisher-information form
R

H(ν ∥ µ) :=

Z
M

h log h dµ ≤

1
I(ν ∥ µ),
2ρ

I(ν ∥ µ) :=

|∇h|2
dµ.
h
M

Z

(2)

Let ρLSI (M ) denote the largest ρ for which (1) holds, and let λ1 (M ) denote the first nonzero
eigenvalue of −∆g . Linearizing (1) around f = 1 + εϕ1 always gives ρLSI (M ) ≤ λ1 (M ), while the
dimensional Bakry–Émery criterion [2, 3] implies that if Ricg ≥ κg (κ > 0) and dim M = d ≥ 2,
then
d
ρLSI (M ) ≥
κ.
(3)
d−1
On round spheres S d (R), Ric = d−1
g and λ1 = Rd2 , so (3) is exact: ρLSI (S d (R)) = λ1 (S d (R))
R2
[12, 18].
On the classical compact matrix Lie groups GN ∈ {SU(N ), U(N ), SO(N ), Sp(N )}—central to
random matrix theory [10] and lattice Yang–Mills theory [16, 13]—with the bi-invariant Hilbert–
Schmidt metric ⟨X, Y ⟩HS = Tr(X ∗ Y ), a persistent factor-of-two gap opens as soon as the rank
exceeds one. Specifically (see Section 2):
2

−1 N
• On SU(N ) (d = N 2 − 1), RicHS = N2 gHS gives ρLSI (SU(N )) ≥ N
∼ N2 , whereas
N 2 −2 2
2

λ1 (SU(N )) = N N−1 ∼ N .
d N −2
• On SO(N ) (d = N (N2−1) , N ≥ 3), RicHS = N 4−2 gHS gives ρLSI (SO(N )) ≥ d−1
∼ N4 ,
4
whereas λ1 (SO(N )) = N 2−1 ∼ N2 .
d N +1
N
• On Sp(N ) ⊂ U(2N ) (d = N (2N + 1)), RicHS = N 2+1 gHS gives ρLSI (Sp(N )) ≥ d−1
2 ∼ 2,
whereas λ1 (Sp(N )) = 2N2+1 ∼ N .

2


• On U(N ), the central U(1) direction has zero Ricci curvature, so Bakry–Émery fails directly;
the celebrated Meckes–Meckes construction [11, 10] yields CU(N ) ≤ N6 (ρLSI (U(N )) ≥ N6 ), a
factor of 6 below λ1 (U(N )) = N .
This same factor-of-two gap passes directly into free probability. Following Biane’s derivation
of the Euclidean free LSI from GUE [4], Hiai, Petz, and Ueda [7, 9] applied the Bakry–Émery LSI
on SU(N ) and large deviations for special unitary random matrices to establish the free circular
logarithmic Sobolev inequality on the unit circle T = {eiθ : θ ∈ [−π, π)} with normalized Haar
dθ
measure dα(θ) = 2π
: for every probability measure µ ∈ P(T) with density p = dµ/dα ∈ L3 (T),
E(µ) ≤

1
F (µ),
2c

(4)

where
E(µ) := −

ZZ
T2

log |eiθ − eiϕ | dµ(θ) dµ(ϕ) =

k=1

1
F (µ) := (Hp) p dα =
3
T
Z

∞
X
|p̂(k)|2

2

Z

k

,


(5)

p dα − 1 ,
3

T

withR Fourier coefficients p̂(k) = T p(θ)e−ikθ dα(θ) and periodic Hilbert transform (Hp)(θ) =
p.v. T cot((θ − ϕ)/2) p(ϕ) dα(ϕ) [17]. Both Hiai–Petz–Ueda [7, 9] (using Ric(SU(N )) = N2 gHS )
and Popescu [14] (via circular mass transport, Q′′ ≥ ρ − 12 at Q ≡ 0) proved (4) with c = 12 (i.e.
E(µ) ≤ F (µ)). Conversely, any Gross–Witten–Wadia one-harmonic density p(θ) = 1 + a cos θ
2
2
(0 < |a| ≤ 1) has E = a4 and F = a2 , giving F/(2E) = 1. Defining the sharp constant
R

cfree
:=
∗

F (µ)
,
µ∈P(T)\{α} 2 E(µ)
inf

(6)

let us record the exact normalization dictionary toRRPopescu [14]. In [14, Section 8] (at zero potential
Q
≡ 0, where µQ = α), Popescu sets E0 (µ) := − T2 log |eiθ −eiϕ | dµ(θ) dµ(ϕ) = E(µ) and I0 (µ) :=
R
2
2
T (Hµ) dµ = F (µ), defining the circular transportation inequality T (ρ) by ρ W2 (µ, α) ≤ E0 (µ),
1
the log-Sobolev inequality LSI(ρ) by E0 (µ) ≤ 4ρ I0 (µ), and the interpolation inequality HWI(ρ) by
p
R
R
E0 (µ) ≤ I0 (µ) W2 (µ, α) − ρ W2 (µ, α)2 , where W2 (µ, ν) := sup{W2 (µ̄u , ν̄v ) : x dµ̄u = x dν̄v }
over lifts to [u, u + 2π) and [v, v + 2π). Thus LSI(ρ) holds on T if and only if 2ρ ≤ cfree
∗ , i.e.
1 free
LSI
ρ∗ = 2 c∗ . Both Hiai–Petz–Ueda [8, 9] and Popescu [14, Section 8] proved T (1/4), LSI(1/4), and
HWI(1/4); Popescu further established non-explicit improvements T ((1 + ϵ)/4) and LSI((1 + δ)/4),
and explicitly conjectured all three sharp constants T (1/2), LSI(1/2), and HWI(1/2) for Q ≡ 0
[14, Section 8.1, Conjecture; Section 8.2, Conjecture; Section 8.3, Remark].
In this paper we completely resolve all three of Popescu’s conjectures—proving T (1/2) via
an exact Fourier identity for W22 (µ, α) while refuting both LSI(1/2) and HWI(1/2)—enclose
cfree
within 0.61% via zero-float duality, establish the free-boundary soliton structure of every
∗
extremizer, and connect these results to sharp finite-N and large-N LSIs on all four classical
compact Lie group families.
Theorem 1.1 (Sharp Free Circular Log-Sobolev Constant and Free-Boundary Soliton). Let cfree
∗
be the optimal constant (6) in the free circular logarithmic Sobolev inequality on T.
26
(a) Elementary analytic bounds: 23 ≤ cfree
≤ 71
∗
76 < 27 < 1. In particular, the Hiai–Petz–Ueda /
1
Popescu lower bound 2 is strictly suboptimal by at least + 16 (+33.3%), and the linearized /
Gross–Witten–Wadia constant 1 fails strictly.

(b) Existence, strict positive-measure gap, regularity, and periodic Hilbert–BurgersR soliton law:
The infimum cfree
is attained by a non-constant density p∗ ∈ L3 (T) with p∗ ≥ 0, T p∗ dα = 1,
∗
and E(p∗ ) > 0. Every minimizer p∗ satisfies the free-boundary variational equation


p∗ (θ)2 = 1 + F (p∗ ) + 2cfree (Kp∗ )(θ)
∗
 1 + F (p ) + 2cfree (Kp )(θ) ≤ 0
∗

∗

∗

3

on {p∗ > 0},
on {p∗ = 0},

(7)


1
ikθ ) = −2
iθ
iϕ
where (Kp)(θ) = 2 ∞
k=1 k Re(p̂(k)e
T log |e − e |p(ϕ) dα(ϕ). Consequently
p∗ ∈ C 1/4 (T) ∩ C ∞ ({p∗ > 0}), Rthe zero set {p∗ = 0} has strictly
positive
Haar measure

R
α({p∗ = 0}) > 0 (quantitatively, {p∗ =0} − (1 + F (p∗ ) + 2cfree
Kp
)
=
dα
∗
∗
{p∗ =0} |1 + F (p∗ ) +

R

P

free

1−c∗
1
3
2cfree
F (p∗ ) > 0, so every minimizer has strictly proper
∗ Kp∗ | dα = − 3 T (p∗ − 1) dα ≥ cfree
∗
compact support supp(p∗ ) ⊊ T and negative skewness), and on every open component of
{p∗ > 0} it solves the periodic Hilbert–Burgers equation

R

p∗ (θ) p′∗ (θ) = −cfree
∗ (Hp∗ )(θ).

(8)

(c) Zero-float certified sharp enclosure: Via hierarchical K-mode spectral-split Legendre duality
(K = 1 and K = 2) and an exact-Q strictly positive degree-24 trigonometric polynomial
witness p24 (minT p24 > 1.07 × 10−3 ), we have the unconditional enclosure
91
= 0.9100 ≤ cfree
≤ 0.915565,
∗
100

(9)

improving the standing bound 12 by +82.0% (with standalone K = 1 already certifying cfree
≥
∗
1809
free
≈ 0.91486259
2000 = 0.9045, and high-resolution numerical evaluation of (7) yielding c∗
with support [−θ∗ , θ∗ ], θ∗ ≈ 0.8097π, p∗ (0) ≈ 1.58645).
Theorem 1.2 (Complete Resolution of Popescu’s T (1/2), LSI(1/2), and HWI(1/2) Conjectures).
For zero external field Q ≡ 0 on T:
(a) Exact Fourier–Wasserstein identity and proof of T (1/2) [14, Section 8.1, Conjecture]: For
every probability measure µ ∈ P(T), the geodesic Wasserstein-2 distance W2 (µ, α) and
Popescu’s lifted distance W2 (µ, α) coincide and equal the exact Ḣ −1 (T) norm
W22 (µ, α) = W22 (µ, α) = 2

∞
X
|µ̂(k)|2
k=1

k2

,

(10)

independent of the cut point u ∈ R (where µ̂(k) = T e−ikθ dµ(θ)). Consequently, Popescu’s
transportation conjecture T (1/2) holds for all µ ∈ P(T) with the exact quantitative stability
identity
∞
X
1 2
k−1
E0 (µ) − W2 (µ, α) =
|µ̂(k)|2 ≥ 0,
(11)
2
2
k
k=2
R

with equality if and only if dµ(θ) = 1 + a cos(θ − θ0 ) dα(θ) for some a ∈ [−1, 1] and θ0 ∈ T.


(b) Refutation of LSI(1/2) and HWI(1/2) [14, Section 8.2–8.3] and sharpened HWI lower bound:
Both LSI(1/2) and HWI(1/2) are false, and the optimal constants satisfy
91
1
13
1
= 0.4550 ≤ ρLSI
= cfree
≤ 0.457783 <
< ,
∗
∗
200
2
27
2
√
2 6−3
13
1
≈ 0.316497 ≤ ρHWI
≤ ρLSI
≤ 0.457783 <
< ,
∗
∗
6
27
2

(12)

where LSI(1/2) and HWI(1/2) are already refuted elementarily by p(θ) = 1 + 23 cos θ −
√
2 6−3
1
13
1
> 14 improves Popescu’s
3 cos(2θ) ≥ 0 (I0 /(4E0 ) = 27 < 2 ), while the lower bound
6

HWI(1/4) by +26.6%.

Proof. (a) Suppose first that dµ = p dα with pR ∈ C ∞ (T) strictly positive. Fix any cut point
u ∈ R, lift µ to µ̄u on [u, u + 2π), and set v := uu+2π x dµ̄u (x) − πR so that the uniform measure
dt
ᾱv on [v, v + 2π) has the same mean as µ̄u . Writing Fu (x) := ux p(t) 2π
for the CDF of µ̄u ,
the unique non-decreasing
optimal transport map from µ̄u to ᾱv is T (x) := v + 2πFu (x), so
R
dx
W22 (µ̄u , ᾱv ) = uu+2π (T (x) − x)2 p(x) 2π
. Define the displacement ∆(x) := T (x) − x. Observe that:
4


(i) ∆ is 2π-periodic, because ∆(u + 2π) = v + 2π − (u + 2π) = v − u = ∆(u), and satisfies
∆′ (x) = p(x) − 1;
dx
= 12 [∆2 ]u+2π
= 0, hence the equal-mean condition
(ii) by 2π-periodicity, uu+2π ∆(x)∆′ (x) 2π
u
R u+2π
∆ dµ̄u = 0 forces
u

R

Z

∆ dα =

Z

T

(iii) by 2π-periodicity again,

∆ (1 + ∆′ ) dα =

Z u+2π
u

T

R u+2π
u

∆ dµ̄u = 0;

dx
∆(x)2 ∆′ (x) 2π
= 13 [∆3 ]u+2π
= 0, hence
u

W22 (µ̄u , ᾱv ) =

Z

∆2 (1 + ∆′ ) dα =

T

Z

∆2 dα.

T

R
ˆ
ˆ
Since ∆′ = p − 1 and ∆(0)
= T ∆ dα = 0, integrating by parts gives ∆(k)
= p̂(k)
ik for all k ̸= 0,
and Parseval’s identity yields

W22 (µ̄u , ᾱv ) =

X |p̂(k)|2
k̸=0

k2

=2

∞
X
|µ̂(k)|2
k=1

k2

,

independently of u ∈ R. (Equivalently, W22 (µ, α) = (2π)2 U 2 (µ), where U 2 is Watson’s circular
P
2
2
Cramér–von Mises statistic.) Taking the supremum over u gives W22 (µ, α) = 2 ∞
k=1 |µ̂(k)| /k ,
and by [14, Proposition 7.1(8)] the equal-mean transport map satisfies |T (x) − x| ≤ π, so
W2 (µ, α) = W2 (µ, α). For a general µ ∈ P(T), convolving µ with the Fejér kernel produces strictly
positive smooth measures µn ⇀ µ weakly; since W2 metrizes weak convergence on compact T
P
and |µ̂n (k)| ≤ 1 with k −2 < ∞, dominated convergence extends (10) to all µ ∈ P(T) (and to
W2 (µ, α) for all atomless µ by [14, Proposition 7.1(6),(8)], and in particular all µ with E0 (µ) < ∞).
P
2
Subtracting 12 W22 (µ, α) from E0 (µ) = ∞
k=1 |µ̂(k)| /k yields (11) (Lean Theorem 32), whose righthand side is ≥ 0 and vanishes iff µ̂(k) = 0 for every k ≥ 2, i.e. iff dµ(θ) = (1 + a cos(θ − θ0 )) dα(θ)
with a ∈ [−1, 1].
(b) By the normalization dictionary (E0 = E, I0 = F ), LSI(ρ) is equivalent to 2ρ ≤ cfree
∗ , so
13
1
1 free
91
Theorem 1.1 immediately yields ρLSI
=
c
∈
[
,
0.457783]
<
<
,
refuting
LSI(1/2).
If
∗
2 ∗
200
27
2
HWI(ρ) holds for some ρ > 0, then completing the square for every smooth µ ∈ P(T) gives (Lean
Theorem 33)
E0 (µ) ≤

q

1
I0 (µ) W2 (µ, α) − ρ W2 (µ, α) =
I0 (µ) − ρ W2 (µ, α) −
4ρ
2

p

I0 (µ)
2ρ

!2

≤

1
I0 (µ),
4ρ

so HWI(ρ) ⇒ LSI(ρ) and hence ρHWI
≤ ρLSI
< 12 , refuting HWI(1/2). Finally, for any smooth
∗
∗
µ = p dα, Cauchy–Schwarz together with (10) and Theorem 1.1(a) (I0 (µ) = F (p) ≥ 23 ∥p − 1∥2L2 =
4 P∞
2
k=1 |µ̂(k)| ) gives
3
E0 (µ) =

∞
X
|µ̂(k)|2
k=1

k

≤

∞
X

!1/2

|µ̂(k)|2

k=1

r

≤

3
I0 (µ) ·
4

!1/2
∞
X
|µ̂(k)|2
k=1

r

k2

1 2
W (µ, α) =
2 2

r q
3

8

I0 (µ) W2 (µ, α).

Rearranging and applying E0 (µ) ≥ 21 W22 (µ, α) from part (a) yields
q

I0 (µ) W2 (µ, α) − E0 (µ) ≥

r

8
− 1 E0 (µ) ≥
3
!

√

p

√
8/3 − 1 2
2 6−3 2
W2 (µ, α) =
W2 (µ, α),
2
6

proving ρHWI
≥ 2 66−3 ≈ 0.316497 > 41 (Lean Theorem 33).
∗
5


Theorem 1.3 (Exact Determinant Disintegration for U(N )). For every integer N ≥ 2, the unitary
group U(N ) with Hilbert–Schmidt metric ⟨X, Y ⟩HS = Tr(X ∗ Y ) satisfies
ρLSI (U(N )) ≥ min ρLSI (SU(N )), N


= ρLSI (SU(N )) ≥

N
N2 − 1 N
·
>
.
N2 − 2 2
2

(13)

Equivalently, the inverse LSI constant CU(N ) = 1/ρLSI (U(N )) satisfies
CU(N ) ≤

2(N 2 − 2)
2
<
,
2
N (N − 1)
N

(14)

strictly improving the Meckes–Meckes bound CU(N ) ≤ N6 [11, 10] by a factor strictly greater than 3
for every N ≥ 2 (and by 4.5× at N = 2: CU(2) ≤ 23 versus 3). More generally, for any probability
measure dµ(U ) = Z −1 exp(−Sdet (det U ) − Sadj (Ad U )) dU on U(N ) whose determinant marginal
νdet on S 1 satisfies ρLSI (S 1 , νdet ) ≥ ρ0 and whose adjoint-invariant SU(N ) fiber measure µSU
satisfies ρLSI (SU(N ), µSU ) ≥ ρ1 , we have ρLSI (U(N ), µ) ≥ min(ρ1 , N ρ0 ).
Theorem 1.4 (Complete All-N Rothaus Classification on Classical Compact Lie Groups). Let
GN ∈ {SU(N ), U(N ), SO(N ), Sp(N )} carry the bi-invariant Hilbert–Schmidt metric. Then
ρLSI (GN ) = λ1 (GN )

⇐⇒

GN ∈ {U(1), SO(2), SU(2), Sp(1)}.

(15)

For every other classical compact matrix group, ρLSI (GN ) < λ1 (GN ) strictly, witnessed explicitly
by third-order cubic obstructions in the first eigenspace (SU(3), U(2), SO(3)) or fourth-order
Schur–Weyl two-level Rothaus excesses ∆4 (GN ) > 0:
370
,
357
2
∆4 (U(N )) = 2
N −4
32
∆4 (SO(4)) = ,
15
∆4 (SU(4)) =

2(N 2 + 6)
(N ≥ 5),
(N 2 − 9)(N 2 + 1)
4
∆4 (Sp(N )) =
(N ≥ 2),
(2N + 3)(2N − 1)
4
∆4 (SO(N )) =
(N ≥ 5).
(N + 1)(N − 3)
∆4 (SU(N )) =

(N ≥ 3),

(16)
(17)
(18)

In particular, ∆4 (SO(2k)) = ∆4 (Sp(k −1)) holds identically for every k ≥ 3 (orthogonal–symplectic
duality).
Theorem 1.5 (Universal Macroscopic Asymptotic Spectral-Gap Separation). For every classical
compact Lie group family GN ∈ {SU(N ), U(N ), SO(N ), Sp(N )},
1
ρLSI (GN )
ρLSI (GN )
≤ lim inf
≤ lim sup
≤ cfree
≤ 0.915565 < 1.
∗
N →∞ λ1 (GN )
2
N →∞ λ1 (GN )

(19)

Moreover, at finite rank N , the elementary two-mode potential −Q(θ) = 23 cos θ − 16 cos(2θ) yields
non-perturbative Toeplitz and Andréief–Hankel witnesses giving ρLSI (GN )/λ1 (GN ) < 1 directly
(e.g. ≤ 0.99554 on U(3), ≤ 0.93518 on SO(4), ≤ 0.91967 on SO(6), and ≤ 0.99812 on Sp(6)).
Remark 1.6 (Relation to Yang–Mills and Free Probability). Theorem 1.3 immediately sharpens
every U(N ) concentration bound derived from Meckes’s LSI constant [10] by a factor of 3×,
and resolves the zero-Ricci obstruction along U(1) ⊂ U(N ) that enters U(N ) strong-coupling
lattice Yang–Mills dynamics [5, 13]. Simultaneously, Theorem 1.1 and Theorem 1.5 reveal that in
the large-N limit of classical matrix groups, the Gross–Witten–Wadia phase saturates only the
linearized spectral gap (ρ/λ1 = 1), whereas multi-trace potentials with negative second harmonic
(a2 < 0) push the relative-entropy-to-Fisher ratio strictly below 1 to cfree
≈ 0.91486.
∗

6


2

Preliminaries, Conventions, and Exact Identities

2.1

Logarithmic Energy and Voiculescu’s Circular Free Fisher Information

For µ ∈ P(T) with density p = dµ/dα ∈ L3 (T) (p ≥ 0,
for k ∈ Z, so p̂(0) = 1 and p̂(−k) = p̂(k).

R

Rπ
−ikθ dθ
T p dα = 1), write p̂(k) = −π p(θ)e
2π

Lemma 2.1 (Fourier Energy, Herglotz–Riesz Cubic Identity, and Hilbert–Potential Sign Law).
For every probability density p ∈ L3 (T):
(i) E(p) := −
(ii) F (p) :=

R

T2 log |e

RR

iθ − eiϕ |p(θ)p(ϕ) dα(θ) dα(ϕ) = P∞ |p̂(k)|
k=1
k

1
2
T (Hp) p dα = 3

R

3
T p dα − 1 =


2

≤ 12

R 

R

2
T (p − 1) dα.


1
2
3 dα.
T (p − 1) + 3 (p − 1)

iθ
iϕ
(iii) With (Hp)(θ) := p.v. T cot θ−ϕ
2 p(ϕ) dα(ϕ) and (Kp)(θ) := −2 T log |e − e |p(ϕ) dα(ϕ),
the Fourier actions on k ≥ 1Rare H(cos kθ) = sin kθ, H(sin kθ) = − cos kθ, and (Kp)(θ) =
P
1
ikθ ) (with
′
2 ∞
k=1 k Re(p̂(k)e
T Kp dα = 0), satisfying (Kp) = −Hp in the distributional
sense (and classically whenever p ∈ C 1 (T)).


R

R

k

r
Proof. (i) For 0 < r < 1, − log |1 − reiψ | = − Re log(1 − reiψ ) = ∞
k=1 k cos(kψ). Integrating
P∞ rk
against p(θ)p(ϕ) dα(θ) dα(ϕ) gives k=1 k |p̂(k)|2 ; letting r ↑ 1 by monotone convergence (and

P

2

∞ |p̂(k)|
noting
log |1 − reiψ | is bounded above while p ∈ L3 (T)) Ryields E(p) =
k=1
k . Since
R
P∞
1
2
2
2
(p
−
1)
dα
=
2
|p̂(k)|
,
dividing
by
2
gives
E(p)
≤
(p
−
1)
dα.
k=1
T
2 T
R
p(ζ)
(ii) Define the Herglotz transform W (z) := T ζ+z
dα(ζ)
for |z| < 1. Then W is holomorphic
ζ−z
3
on D with W (0) = 1, and by M. Riesz’s theorem p ∈ L (T) implies W ∈ H 3 (D) with non-tangential
boundary values W (eiθ ) = p(θ) + i(Hp)(θ) a.e. on T. By Cauchy’s integral formula applied to
W 3 ∈ H 1 (D),

P

1 = Re W (0)

3

=

Z

Re (p + iHp)

T

3

dα =

Z

p3 − 3p(Hp)2 dα,


T

Hence F (p) = T (Hp)2 p dα = 3 ( T p3 dα−1). Writing f = p−1, T f dα = 0 and (1+f )3 −1−3f =
3f 2 + f 3 yield the finalR expression.
P
π
dt
(iii) For k ≥ 1, p.v. −π
cot( 2t ) sin(kt) 2π
= 1 (since cot( 2t ) sin(kt) = 1+cos(kt)+2 k−1
cos(jt)),
P∞ j=1
1
iθ
iϕ
giving H(cos kθ) = sin kθ and H(sin kθ) = − cos kθ. Expanding − log |e −e | = k=1 k cos(k(θ−
P
1
ikθ ), whose termwise derivative is −2 P∞ Im(p̂(k)eikθ ) =
ϕ)) yields (Kp)(θ) = 2 ∞
k=1 k Re(p̂(k)e
k=1
−(Hp)(θ).
R

2.2

1 R

R

Bi-Invariant Hilbert–Schmidt Geometry of Classical Compact Lie Groups

For each classical compact matrix group GN ⊂ U(MG ) (MG = N for SU(N ), U(N ), SO(N ) and
MG = 2N for Sp(N )), endow the Lie algebra gN with the Ad-invariant inner product ⟨X, Y ⟩HS =
Tr(X ∗ Y ) = − Tr(XY ) and extend by left/right translation to a bi-invariant Riemannian metric
gHS . For any compact Lie group with bi-invariant metric, the Ricci curvature is Ric(X, Y ) =
− 14 Bg (X, Y ), where Bg (X, Y ) = Tr(adX adY ) is the Killing form. Using the standard Killing
forms Bsu(N ) (X, Y ) = 2N Tr(XY ), Bso(N ) (X, Y ) = (N − 2) Tr(XY ), and Bsp(N ) (X, Y ) = 2(N +
1) Tr(XY ), together with the quadratic Casimir eigenvalues C2 (λ) = ⟨λ, λ + 2ρ⟩ of the Laplace–
Beltrami operator −∆HS (where the root-space inner product is induced by gHS ), Table 1 collects
the exact geometric and spectral constants needed throughout.

7


Table 1: Exact bi-invariant Hilbert–Schmidt geometric and spectral data for the four classical
compact Lie group families.
Group GN

dim GN

RicHS /gHS

λ1 (GN )

d
ρBE (GN ) = d−1
RicHS

SU(N ) (N ≥ 2)
U(N ) (N ≥ 1)
SO(N ) (N ≥ 3)

N2 − 1
N2

N
2

N 2 −1
N

0 (center)

N 2 −1 N
·
N 2 −2 2

N

Sp(N ) (N ≥ 1)

N (2N + 1)

N −2
4
N +1
2

N −1
2
2N +1
2

N (N −1)
2

2

N −1 N
0 (Thm. 1.3: ≥ N
2 −2 2 )
N (N −1)
N −2
N (N −1)−2 · 4
N (2N +1)
N +1
N (2N +1)−1 · 2

3

Proof of Theorem 1.1: Sharp Free Circular Log-Sobolev Constant

3.1

Elementary Bounds: 23 ≤ cfree
≤ 71
< 26
<1
∗
76
27

≥ 23 . Write p = 1 + f with f ≥ −1 and
Proof of Theorem 1.1(a). Lower bound cfree
∗
1
2
Pointwise, f ≥ −1 implies 1 + 3 f ≥ 3 , hence
1
f
f + f3 = f2 1 +
3
3


2

≥

R

T f dα = 0.

2 2
f .
3

Integrating over T and applying Lemma 2.1(i)–(ii) yields
F (p) =

Z 
T

2
1
f + f 3 dα ≥
3
3
2


Z

f 2 dα ≥

T

2
· 2E(p),
3

so cfree
≥ 23 (formalized in YM252.fisher_two_thirds_pointwise).
∗
26
Upper bounds cfree
≤ 71
∗
76 < 27 < 1. Consider the one-parameter two-mode cosine family
pu (θ) := 1 + (1 − u) cos θ − u cos(2θ) for u ∈ (0, 1). Setting x = cos θ ∈ [−1, 1] and using
cos(2θ) = 2x2 − 1, we have the exact factorization

pu (θ) = (1 + u) + (1 − u)x − 2ux2 = (1 + x) 1 + u − 2ux ≥ 0


since
1 + x ≥ 0 and 1 + u − 2ux ≥ 1 − u > 0 on [−1, 1] (YM252.two_mode_nonneg). Clearly
R
1−u
u
T pu dα = 1, with p̂u (1) = 2 , p̂u (2) = − 2 , and p̂u (k) = 0 for k ≥ 3. Therefore
(1 − u)2 u2
2E(pu ) = 2
+
4
8
Using

=

2 − 4u + 3u2
.
4

R
R
1
1
2
2
2
T cos θ dα = T cos (2θ) dα = 2 and T cos θ cos(2θ) dα = 4 , Lemma 2.1(ii) gives

R

F (pu ) =
Hence

!

(1 − u)2 + u2 1
1
2 − 5u + 6u2 − u3
+ · 3(1 − u)2 (−u) · =
.
2
3
4
4
F (pu )
2 − 5u + 6u2 − u3
=
.
2E(pu )
2 − 4u + 3u2

(20)

1
71
26
Evaluating at u = 13 gives 26
27 ≈ 0.962963 < 1, and evaluating at u = 4 gives 76 ≈ 0.934211 < 27
(YM252.two_mode_rational_ceilings).

8


3.2

Spectral-Split Legendre Duality and Small-Ball Lemma

Fix an integer truncation level K ≥ R1 and a candidate constant c ∈ (0, 1). By Lemma 2.1(i),
P
1
2
since k1 ≤ K+1
for all k ≥ K + 1 and T (p − 1)2 dα = 2 ∞
k=1 |p̂(k)| , we have the exact K-mode
spectral split
2E(p) = 2

K 
X
1
k=1

k

∞
X
|p̂(k)|2
1
1
|p̂(k)|2 +2
≤
K +1
max(k,
K
+
1)
K
+1
k=1


−

Z

(p−1)2 dα+

T

K
X

wk |p̂(k)|2 ,

k=1

(21)

1
c
where wk := 2 k1 − K+1
> 0 for 1 ≤ k ≤ K. Setting α := K+1
∈ (0, 12 ) and defining


1
ϕ̃K,c (r) := (1−α)(r −1)2 + (r −1)3
3


(r ≥ 0),


ψK,c (L) := min ϕ̃K,c (r)−L(r −1)
r≥0

it follows immediately from Lemma 2.1(ii) and (21) that for every p ≥ 0 with
F (p) − 2c E(p) ≥

Z

ϕ̃K,c (p(θ)) dα(θ) − c

T

K
X

R

(L ∈ R),

T p dα = 1,

(22)

(23)

wk |p̂(k)|2 .

k=1

c
Lemma 3.1 (Exact Closed Form and Concavity of ψK,c ). Let α = K+1
∈ (0, 21 ). Define
Lcrit := −(1 − 32 α)(1 − 12 α) = −(1 − α)2 + 14 α2 . Then:

(i) For L ≤ Lcrit , the unique global minimizer of r 7→ ϕ̃K,c (r) − L(r − 1) on [0, ∞) is ropt (L) = 0,
giving ψK,c (L) = 23 − α + L.
(ii) For L > Lcrit , the unique global minimizer is ropt (L) = α +
ψK,c (L) = ϕ̃K,c (ropt (L)) − L(ropt (L) − 1).

p

(1 − α)2 + L > 32 α > 0, giving

(iii) The function ψK,c : R → R is concave and C 1 except for a single downward corner at Lcrit
′ (L) = 1 − r
(where left derivative is 1 and right derivative is 1 − 32 α > 0), with ψK,c
opt (L)
for all L ̸= Lcrit . In particular, on any interval [Lmin , Lmax ], ψK,c is Lipschitz with constant
Mψ := max 1, ropt (Lmax ) − 1 .
Proof. We have ϕ̃′K,c (r) = (r − 1)(r + 1 − 2α) = r2 − 2αr + 2α − 1 and ϕ̃′′K,c (r) = 2(r − α). Thus
ϕ̃K,c is strictly convex on [α, ∞) and concave on [0, α]. The chord from r = 0 tangent to ϕ̃K,c at
rtan = 32 α > α has slope Lcrit = ϕ̃′K,c ( 32 α) = −(1 − 23 α)(1 − 12 α), verified by the exact algebraic
identity (YM252.convex_envelope_tangent_identity)
ϕ̃K,c (r) − ϕ̃K,c (0) − Lcrit r =

1
3 2
r r− α
≥ 0
3
2


∀ r ≥ 0.

Hence the convex envelope of ϕ̃K,c on [0, ∞) is affine with slope Lcrit on [0, 32 α] and coincides
with ϕ̃K,c on [ 32 α, ∞). Parts (i)–(iii) follow immediately by Legendre–Fenchel duality, since ψK,c
′ (L) = −(r
is an infimum of affine functions of L and ψK,c
opt (L) − 1) wherever the minimizer is
unique.
Lemma 3.2 (Analytic Small-Ball Lemma). Let c ∈ (0, 1), α = 2c , and suppose β ∈ ( 2c , 1 − α) and
L0 > 0 satisfy
δ := 1 − α − β > 0,

1 − 3δ ≥ 0,

6βδ ≥ L0 ,

ψ1,c (−L0 ) +

L20
> 0.
4β

0
Then for every probability density p ∈ L3 (T) with |p̂(1)| ≤ amax := L
4β , we have

F (p) − 2c E(p) ≥ (2β − c) |p̂(1)|2 ≥ 0.
91
916
1
87
739
In particular, for c = 100
, β = 2000
= 229
500 , and L0 = 5 , all hypotheses hold (δ = 1000 , 1−3δ = 1000 ,
L2

1
−4 > 6.05 × 10−4 ), covering all |p̂(1)| ≤ 25 ≈
0
6βδ = 119538
500000 > 5 , ψ1,c (−L0 ) + 4β ≈ 6.0504 × 10
229
2
0.10917 > 25
= 0.08.

9


2

Proof. We first prove ϕ̃1,c (r) − L(r − 1) + L
4β ≥ 0 for all r ≥ 0 and all L ∈ [−L0 , L0 ]. Completing
the square in L gives
ϕ̃1,c (r) − L(r − 1) +

L2
=
4β


2
p
L
r−1
√ − β(r − 1) + (r − 1)2 δ +
.
3
2 β


If r ≥ rmin := 1−3δ, then δ + r−1
3 ≥ 0 and the expression is manifestly nonnegative for every L ∈ R.
2
If 0 ≤ r < rmin , then 1 − r > 3δ, so the derivative with respect to L of L 7→ L
4β − L(r − 1) satisfies
L0
L
2β + (1 − r) > − 2β + 3δ ≥ 0 on [−L0 , L0 ] by 6βδ ≥ L0 . Thus the minimum over L ∈ [−L0 , L0 ]
L2

L2

occurs at L = −L0 , where ϕ̃1,c (r) + L0 (r − 1) + 4β0 ≥ ψ1,c (−L0 ) + 4β0 > 0.
0
Now let p ∈ L3 (T) be any probability density with a := |p̂(1)| ≤ L
4β . By rotation invariance
assume p̂(1) = a ≥ 0, and set L(θ) := 4βa cos θ. Then |L(θ)| ≤ 4βa ≤ L0 everywhere on T, and
R
R L(θ)2
2
2
T L(θ)(p(θ) − 1) dα = 4βa , while T 4β dα = 2βa . Integrating ϕ̃1,c (p(θ)) ≥ L(θ)(p(θ) − 1) −
L(θ)2
4β over T and substituting into (23) (with K = 1, w1 = 1) yields

F (p) − 2c E(p) ≥ 4βa2 − 2βa2 − ca2 = (2β − c)a2 ≥ 0.

3.3

Existence, Regularity, and Free-Boundary Soliton Law

Proof of Theorem 1.1(b). Let {pn }n≥1 be a minimizing sequence in {p ∈ L3 (T) : p ≥ 0, T p dα =
free ≤ 71 < 19 , so for all sufficiently large
1, E(p) > 0} with F (pn )/(2E(pn )) → cfree
∗ . By part (a), c∗
76
20
19
n we have F (pn ) ≤ 2 · 20
E(pn ).
19
191
Step 1: Non-degeneracy. Applying Lemma 3.2 with c = 19
20 , α = 40 , and β = 400 (so
19
> 0 and 1 − 3δ = 343
δ = 1 − α − β = 400
400 > 0), note that as L → 0, Lemma 3.1(ii) gives
R

L2

2

L
δ
L20 + O(L30 ) > 0 for sufficiently small
ψ1,c (L) = − 4(1−α)
+ O(|L|3 ), so ψ1,c (−L0 ) + 4β0 = 4β(1−α)
L0 ∈ (0, 6βδ]. Hence there exists δ0 = L0 /(4β) > 0 such that |p̂n (1)| ≥ δ0 for
all large n.
R
Step 2: Uniform L3 bound and compactness. By Cauchy–Schwarz and T pn dα = 1, we have
R 2
R 1/2 3/2
R
R 3
1/2 (
1/2 = ∥p ∥3/2 . Setting X := ∥p ∥3/2 ≥ 1 and
n L3
n
n L3
T pn dα = T pn pn dα ≤ ( T pn dα)
T pn dα)
combining Lemma 2.1(i)–(ii) with F (pn ) ≤ 2E(pn ) gives

1 2
(X − 1) = F (pn ) ≤ 2E(pn ) ≤
3 n

Z

(pn − 1) dα =
2

Z

p2n dα − 1 ≤ Xn − 1.

T

T

Since Xn > 1 (as E(pn ) > 0), dividing by Xn − 1 > 0 yields Xn + 1 ≤ 3, so Xn ≤ 2 and
∥pn ∥L3 ≤ 22/3 < 2 uniformly in n (with ∥pn − 1∥2L2 ≤ 1). By
reflexivity of L3 (T), passing to a
R
subsequence we have pn ⇀ p∗ weakly in L3 (T), with p∗ ≥ 0, T p∗ dα = 1, and p̂n (k) → p̂∗ (k) for
every k ≥ 1. Moreover, for any M ≥ 1,
∞
X

|p̂n (k)|2
1
1
≤
∥pn − 1∥2L2 ≤
→0
k
2(M + 1)
2(M + 1)
k=M +1

uniformly in n.

Therefore E(pn ) → E(p∗ ), and E(p∗ ) ≥ |p̂∗ (1)|2 = limn→∞ |p̂n (1)|2 ≥ δ02 > 0. By weak lower
semicontinuity of the convex functional p 7→ ∥p∥3L3 , F (p∗ ) ≤ lim inf n→∞ F (pn ) = 2cfree
∗ E(p∗ ), so
free
p∗ attains c∗ .
Step 3: Free-boundary Euler–Lagrange equation and regularity. Let p∗ be any minimizer, so
J(p) := F (p) − 2cfree
≥ 0 = J(p∗ ) for all probability densities p ∈ L3 (T). For any bounded
∗ E(p) R
probability density q ≥ 0 ( T q dα = 1) and t ∈ (0, 1), setting pt = (1 − t)p∗ + tq and differentiating
J(pt ) ≥ 0 at t = 0+ yields
Z

p2∗ − 2cfree
∗ Kp∗ (q − p∗ ) dα ≥ 0,


T

10


where (Kp∗ )(θ) = 2

P∞

R
1
2
free
ikθ ). Setting C :=
∗
k=1 k Re(p̂∗ (k)e
T (p∗ − 2c∗ Kp∗ )p∗ dα, we compute

C∗ =

Z

p3∗ dα − 4cfree
∗ E(p∗ ) = 1 + 3F (p∗ ) − 2F (p∗ ) = 1 + F (p∗ )


T

(YM252.euler_lagrange_constant_law). Thus T (p2∗ −2cfree
∗ Kp∗ −C∗ )q dα ≥ 0 for every bounded
2
free
probability density
q, which forces p∗ − 2c∗ Kp∗ − C∗ ≥ 0 a.e. on T. Testing pt = p∗ + tη with
R
η ∈ L∞
(T),
η
dα
=
0, supported on {p∗ ≥ ε} shows p2∗ − 2cfree
∗ Kp∗ is constant a.e. on {p∗ > 0};
T
R
2
free
since T (p∗ − 2c∗ Kp∗ − C∗ )p∗ dα = 0 and the integrand is nonnegative a.e., we obtain (7),
equivalently
q

C∗ + 2cfree
p∗ (θ) =
∗ (Kp∗ )(θ) + a.e. on T.
R

∞
2 d
2
2
1
1/2 (T)
Finally, p∗ ∈ L2 (T) implies ∞
k=1 k |Kp∗ (k)| =
k=1 |p̂∗ (k)| < ∞, so Kp∗ ∈ H (T) ,→ C
1/4
by Morrey’s embedding. Taking the positive square root yields p∗ ∈ C (T) (so {p∗ > 0} is open
and {p∗ = 0} is closed).
Step 4: Proof that α({p∗ = 0}) > 0 (mandatory free boundary) and interior C ∞ bootstrap.
By (7), the
nonnegative quantity p2∗ − (C∗ + 2cfree
∗ Kp∗ ) vanishes on {p∗ > 0} andRequals − C∗ +

free
free
2c
Kp∗ = |C
+ 2c∗ Kp∗ | ≥ 0 on {p∗ = 0}. Integrating over T and using T Kp∗ dα = 0,
R ∗2
R∗
2
p
dα
=
1
+
(p
T ∗
T ∗ − 1) dα, and C∗ = 1 + F (p∗ ), we obtain the exact gap-deficit identity

P

Z
{p∗ =0}

P

− (C∗ + 2cfree
∗ Kp∗ ) dα =

Z

=

Z


{p∗ =0}

C∗ + 2cfree
∗ Kp∗ dα

(p∗ − 1)2 dα − F (p∗ ) = −

T

Since F (p∗ ) = 2cfree
∗ E(p∗ ) ≤ c∗
follows (Lean Theorem 31) that

R
free

Z
{p∗ =0}

1
3

Z

(24)
(p∗ − 1)3 dα.

T

2
free < 1 by part (a), it
T (p∗ − 1) dα by Lemma 2.1(i) and c∗

C∗ + 2cfree
∗ (Kp∗ )(θ) dα ≥

1 − cfree
∗
F (p∗ ) > 0.
cfree
∗

Hence
the closed zero set {p∗ = 0} has strictly positive Haar measure α({p∗ = 0}) > 0 (and
R
(p
−
1)3 dα < 0), proving that supp(p∗ ) ⊊ T is strictly proper. For interior C ∞ regularity,
T ∗
let I0 ⋐ {p∗ > 0} be any compactly contained open subinterval and choose concentric open
intervals I0 ⋐ I1 ⋐ · · · ⋐ {p∗ > 0} with smooth cutoffs χm ∈ Cc∞ (Im ) satisfying χm ≡ 1 on Im−1 .
Decompose Kp∗ = K(χm p∗ ) + K((1 − χm )p∗ ). Since the logarithmic kernel −2 log |eiθ − eiϕ | is
C ∞ off the diagonal θ = ϕ and dist(Im−1 , supp(1 − χm )) > 0, the far-field term K((1 − χm )p∗ )
belongs to C ∞ (Im−1 ) regardless of global regularity outside Im . Meanwhile, the Fourier multiplier
d (k) = |k|−1 fˆ(k) (k ̸= 0) maps H s (T) → H s+1 (T) boundedly for every s ≥ 0, and p∗ ≥ δm > 0
Kf
√
on Im makes u 7→ u smooth on the range of C∗ + 2cfree
∗ Kp∗ over Im . Starting from p∗ ∈
2
0
s
L (T) = H (T), induction in q
s gives p∗ ∈ H (Im ) ⇒ χm p∗ ∈ H s (T) ⇒ K(χm p∗ ) ∈ H s+1 (T) ⇒

s+1 (I
∞
Kp∗ ∈ H s+1 (Im−1 ) ⇒ p∗ = C∗ + 2cfree
m−1 ). Thus p∗ ∈ C ({p∗ > 0}), and
∗ Kp∗ ∈ H
′
′
free
differentiating p2∗ = C∗ +2cfree
∗ Kp∗ via Lemma 2.1(iii) ((Kp∗ ) = −Hp∗ ) yields 2p∗ p∗ = −2c∗ Hp∗ ,
proving (8).

3.4

91
Zero-Float Certified Enclosure 100
≤ cfree
≤ 0.915565
∗

91
Proof of Theorem 1.1(c). Lower bound cfree
≥ 100
(and standalone K = 1 bound cfree
≥
∗
∗
1809
).
By
rotation
invariance
(θ
→
7
θ
+
ϕ)
and
reflection
(θ
→
7
−θ),
any
probability
density
2000
p ∈ L3 (T) may be normalized so that

a1 := p̂(1) ∈ [0, 1],

p̂(2) = x2 + iy2 ∈ [−1, 1] × [0, 1].

11


For K ∈ {1, 2} and any dual multipliers Λ = (λ0 , λ1 , λ2 , µ2 ) ∈ R4 (with λ2 = µ2 = 0 when
K
= 1), define LΛ (θ) := λ0 + 2λ1 cos θ + 2λ2 cos(2θ) + 2µ2 sin(2θ). By definition (22) of ψK,c and
R
(p
− 1) dα = 0,
T
Z

ϕ̃K,c (p(θ)) dα ≥ 2λ1 a1 + 2λ2 x2 + 2µ2 y2 +

T

Z

ψK,c (LΛ (θ)) dα.

T

Combining with (23) gives F (p) − 2c E(p) ≥ QK,c,Λ (a1 , x2 , y2 ), where
QK,c,Λ (a1 , x2 , y2 ) := 2λ1 a1 + 2λ2 x2 + 2µ2 y2 +

Z

ψK,c (LΛ (θ)) dα

T

− cw1 a21 − cw2 (x22 + y22 ).

(25)

Since cw1 , cw2 ≥ 0, QK,c,Λ is a concave quadratic in (a1 , x2 , y2 ) (Lean theorem YM252.concave_
+
quadratic_vertex_excess). Hence its minimum over any axis-aligned box B = [a−
1 , a1 ] ×
− +
− +
[x2 , x2 ] × [y2 , y2 ] is attained at one of the vertices of B (two endpoints for K = 1, eight corners
for K = 2).
R
To lower-bound T ψK,c (LΛ (θ)) dα rigorously with O(M −2 ) accuracy and zero wrapping loss,
partition [0, 2π] into M equal arcs [θm , θm+1 ] of length h = 2π/M . On each arc, the linear chord
2
2
L̄Λ satisfies |LΛ (θ) − L̄Λ (θ)| ≤ h8 ∥L′′Λ ∥∞ ≤ h8 (2|λ1 | + 8(|λ2 | + |µ2 |)). By Lemma 3.1(iii) (concavity
and Lipschitz constant Mψ ),
Z
T

ψK,c (LΛ (θ)) dα ≥

−1


1 MX
(2π/M )2 
ψK,c LΛ (θm ) − Mψ ·
2|λ1 | + 8(|λ2 | + |µ2 |) .
M m=0
8

(26)

In our AST-audited zero-float 50-digit mpmath.iv certifier (src/certify_ym252.py):
2
1809
• Region a1 ∈ [0, 25
]: certified analytically by Lemma 3.2 (amax = 10
91 for c = 2000 and
25
91
2
amax = 229 for c = 100 , both strictly exceeding 25 ).
2
• Standalone K = 1 (c = 1809
2000 = 0.9045): 21 rational intervals cover [ 25 , 1] exactly, every
endpoint verified strictly positive via (26) with minimum outward-rounded margin ≥ 3.03 ×
10−5 .
91
2 3
• Hierarchical K = 1 → K = 2 (c = 100
= 0.9100): 5 rational K = 1 intervals cover [ 25
, 10 ]
11
−4
(margin ≥ 2.51 × 10 ), 6 rational K = 1 intervals cover [ 25 , 1] (margin ≥ 2.46 × 10−4 ),
3 11
and 207 pairwise interior-disjoint rational 3D boxes tile [ 10
, 25 ] × [−1, 1] × [0, 1] with exact
7
11
3
rational volume sum 25 = ( 25 − 10 ) · 2 · 1, every corner of every box verified strictly positive
in 50-digit mpmath.iv with minimum margin ≥ 6.47 × 10−7 .
91
91
Thus F (p) − 2 · 100
E(p) ≥ 0 for every p ∈ L3 (T), proving cfree
≥ 100
.
∗

Upper bound cfree
≤ 0.915565. Consider the explicit rational degree-24 even cosine polynomial
P ∗
p24 (θ) = 1+ 24
a
cos(kθ)
whose 24 rational coefficients ak ∈ 10−6 Z are given verbatim in Table 4
k
k=1
(Appendix A; leading modes a1 = 0.774110, a2 = −0.255954, a3 = 0.081087, a4 = 0.002911). On
4096 outward-rounded subintervals of [0, π], mpmath.iv certifies minθ∈[0,π] p24 (θ) ≥ 1.071 × 10−3 >
0, so p24 is a Rstrictly positive probability density on T. Using exact rational triple-cosine
orthogonality T cos(iθ) cos(jθ) cos(kθ) dα = 14 (δi+j,k + δi+k,j + δj+k,i ) in fractions.Fraction
(zero quadrature error), we compute exactly
E(p24 ) = 0.15881593255198 . . . ,
F (p24 ) = 0.29081231710464 . . . ,
F (p24 )
= 0.91556405088467 . . . < 0.915565.
2E(p24 )
This completes the proof of (9).
12


4

Proof of Theorem 1.3: Exact Determinant Disintegration for
U(N )

strictly positive (the general case
Proof of Theorem 1.3. Let f : U(N ) → (0, ∞) be smooth and p
f ∈ C ∞ (U(N )) follows by applying the inequality to fε = f 2 + ε2 > 0 and letting ε ↓ 0).
Consider the determinant homomorphism det : U(N ) → S 1 = {eiθ : θ ∈ R/2πZ}, under which
dθ
Haar measure dU on U(N ) disintegrates into the uniform base measure dα(θ) = 2π
on S 1 and
normalized Haar measure dµeiθ on each coset fiber det−1 (eiθ ) = eiθ/N SU(N ).
By the chain rule for entropy,
EntU(N ) (f 2 ) =

Z
S1

Entµeiθ (f 2 ) dα(θ) + EntS 1 (g 2 ),

g(eiθ ) :=

!1/2

Z
det−1 (eiθ )

f (U )2 dµeiθ (U )

.

(27)
Since f > 0 is smooth, g : S 1 → (0, ∞) is smooth, single-valued, and 2π-periodic.
Fiber term. For each fixed eiθ ∈ S 1 , left multiplication by eiθ/N IN is a Riemannian isometry
from SU(N ) onto the fiber det−1 (eiθ ). Applying the LSI on SU(N ) fiberwise and integrating over
S 1 yields
Z
Z
2
2
Entµeiθ (f ) dα(θ) ≤
|∇
f (U )|2 dU.
(28)
ρLSI (SU(N )) U(N ) su(N )
S1
Base term. Fix θ0 ∈ R. For any h ∈ R, the map U 7→ eih/N U sends det−1 (eiθ0 ) measurepreservingly onto det−1 (ei(θ0 +h) ) because det(eih/N U ) = eih det(U ). Hence
g(ei(θ0 +h) )2 =

Z
det

−1

(eiθ0 )

f (eih/N U )2 dµeiθ0 (U ).

Differentiating at h = 0, note that the tangent generator X = Ni IN ∈ u(N ) satisfies ∥X∥2HS =
Tr( N12 IN ) = N1 , so X = √1N e0 , where e0 := √iN IN is a unit vector in u(N ) orthogonal to su(N ).
d
Therefore dh

h=0

f (eih/N U ) = √1N (∇e0 f )(U ), and Cauchy–Schwarz on (det−1 (eiθ0 ), µeiθ0 ) yields
g(e

iθ0

) ∂θ g(e

iθ0

) =

Z
det

−1

(eiθ0 )

g(eiθ0 )
≤ √
N

1
f (U ) · √ (∇e0 f )(U ) dµeiθ0 (U )
N
!1/2

Z

2

det−1 (eiθ0 )

|∇e0 f | dµeiθ0

.

Dividing by g(eiθ0 ) > 0, squaring, and applying Weissler’s circle LSI EntS 1 (g 2 ) ≤ 2 S 1 |∂θ g|2 dα
[18] gives
Z
2
EntS 1 (g 2 ) ≤
|∇e0 f (U )|2 dU.
(29)
N U(N )
R

Orthogonal recombination. Since u(N ) = Re0 ⊕⊥ su(N ), we have |∇U(N ) f |2 = |∇e0 f |2 +
|∇su(N ) f |2 . Adding (28) and (29) yields
EntU(N ) (f 2 ) ≤

2
min(ρLSI (SU(N )), N )

Z
U(N )

|∇U(N ) f |2 dU.

2

Finally, ρLSI (SU(N )) ≤ λ1 (SU(N )) = N N−1 < N for all N ≥ 2 (Lean Theorem 16), so
2 −1 N
min(ρLSI (SU(N )), N ) = ρLSI (SU(N )) ≥ N
> N2 by (3) (Lean Theorem 14). To comN 2 −2 2
pare Rdirectly with Meckes [10, Theorem 5.16], note that [10] writes the LSI as Entµ (f 2 ) ≤
2CG G |∇HS f |2 dµ, so CG = 1/ρLSI (G) identically (matching CSU(N ) = 2/N = 1/ RicHS (SU(N ))
and CSO(N ) = 4/(N − 2) = 1/ RicHS (SO(N )) in Table 1 and [10, Theorem 5.16]). Under this exact
2

−2)
Meckes = 6 by a factor > 3 for
convention, (13) gives CU(N ) ≤ N2(N
< N2 , strictly improving CU(N
)
N
(N 2 −1)

13


Table 2: Exact comparison of Theorem 1.3 against the Meckes–Meckes (2013/2019) U(N ) LSI
Meckes = 6/N .
constant CU(N
)
N

ρLSI (U(N )) lower

CU(N ) upper

Meckes
CU(N
)

Improvement factor

λ1 (U(N ))

2
3
4
5
10
∞

3/2 = 1.5000
12/7 = 1.7143
15/7 = 2.1429
60/23 = 2.6087
495/98 = 5.0510
∼ N/2

2/3 = 0.6667
7/12 = 0.5833
7/15 = 0.4667
23/60 = 0.3833
98/495 = 0.1980
∼ 2/N

3.0000
2.0000
1.5000
1.2000
0.6000
6/N

9/2 = 4.500×
24/7 = 3.429×
45/14 = 3.214×
72/23 = 3.130×
297/98 = 3.031×
→ 3.000×

2
3
4
5
10
N

all N ≥ 2 (Table 2). For a det-factored adjoint-invariant measure dµ ∝ e−Sdet (det U )−Sadj (Ad U ) dU ,
the map U 7→ eih/N U preserves Ad(U ) identically and therefore maps each conditional fiber
measure µeiθ0 isometrically onto µei(θ0 +h) ; replacing Weissler’s constant 1 by ρ0 and ρLSI (SU(N ))
by ρ1 gives ρLSI (U(N ), µ) ≥ min(ρ1 , N ρ0 ).

5

Proof of Theorem 1.4: Universal All-N Rothaus Classification

We first record the general third- and fourth-order Rothaus perturbation criterion on any compact
Riemannian manifold (extending [15] to arbitrary multi-channel second-level couplings).
Lemma 5.1 (Multi-Channel Fourth-Order Rothaus Criterion). Let (M, g) be a compact connected
Riemannian manifold with normalized volumeR measure µ and
first nonzero eigenvalue λ1 . Let ϕ1
R 2
be a real first eigenfunction (−∆g ϕ1 = λ1 ϕ1 , ϕ1 dµ = 0, ϕ1 dµ = 1).
(i) If

3
M ϕ1 dµ ̸= 0, then ρLSI (M ) < λ1 .

R

(ii) If M ϕ31 dµ = 0, let {ψa }ra=1 be any finite orthonormal set of real eigenfunctions (−∆g ψa =
λa ψa with λa > λ1 ). Define
R

∆4 (ϕ1 ; {ψa }) :=

r
X

R

2
2
M ϕ1 ψa dµ


−

2 λa /λ1 − 1


a=1

1
6

 Z
M

ϕ41 dµ +

1
.
2


(30)

If ∆4 (ϕ1 ; {ψa }) > 0, then ρLSI (M ) < λ1 .
Proof. For realR parameters γ1 , . . . , γr and small ε ∈ R, set uε := εϕ1 + ε2 ra=1 γa ψa and fε :=
1 + uRε . Since uRε = 0, expanding
2(1 + u)2 log(1 + u) = 2u + 3u2 + 23 u3 − 16 u4 + O(u5 ) and
R 2
1 R 2 2
2
2
(1 + u ) log(1 + u ) = u + 2 ( u ) + O(u6 ) yields
P

Entµ (fε2 ) = 2

Z

u2ε +

2
3

Z

u3ε −

1
6

Z

u4ε −

1
2

Z

u2ε

2

+ O(ε5 ).

Meanwhile, by orthogonality of eigenfunctions,
2
λ1

Z
M

|∇fε |2 dµ = 2ε2 + 2ε4

r
X
λa

γa2 .
λ
1
a=1

Subtracting the two expansions gives
Entµ (fε2 ) −

2
λ1

2
|∇fε | dµ = ε3
3
M

Z

2

Z

ϕ31 + ε4

" r 
X

2γa

Z

ϕ21 ψa − 2

a=1

1
−
6
14

Z

1
ϕ41 −
2


λa
− 1 γa2
λ1

#

+ O(ε5 ).


If

R

ϕ31 =
̸ 0, choosing γa = 0 and ε small with the same sign as

R

ϕ31 makes the differenceRstrictly
ϕ2 ψa

positive, proving (i). If ϕ31 = 0, optimizing the concave quadratic in each γa via γa∗ = 2(λa /λ1 1 −1)
makes the ε4 coefficient equal to ∆4 (ϕ1 ; {ψa }) > 0, proving (ii).
√
Proof of Theorem 1.4. The round-sphere cases U(1) ∼
= SO(2) ∼
= S 1 and SU(2) = Sp(1) ∼
= S 3 ( 2)
satisfy ρLSI = λ1 [18, 12]. We now prove ρLSI (GN ) < λ1 (GN ) for every remaining group using
Lemma 5.1 and exact Schur–Weyl character decompositions.
√
2
1. SU(N ) (NR ≥ 3). Take ϕ1R(U ) := 2 Re Tr(UR ), which lies in the first eigenspace (λ1 = N N−1 )
and satisfies ϕ21 = 1 (since | Tr U |2 = 1 and (Tr U )2 = 0 for N ≥ 3).
R

• N = 3: SU(3) (Tr U )3 dU = 1 (from Λ3 (C3 ) ∼
= C), so
closing SU(3) by Lemma 5.1(i).
R

• N ≥ 4: We have

R

R

√
2 2
3
√1
SU(3) ϕ1 = 8 (1 + 1) =
2

> 0,

3
SU(N ) ϕ1 = 0, and the tensor-square decomposition reads

ϕ21 = | Tr U |2 + Re (Tr U )2 = 1 + χadj + Re χ(2) + Re χ(1,1) ,


with exact Casimir eigenvalues λadj = 2N , λ(2) = 2N + 2 − N4 , and λ(1,1) = 2N − 2 − N4 .
Thus
λ(2)
λ(1,1)
λadj
N2 + 1
N +3
N −3
,
,
.
−1= 2
−1=
−1=
λ1
N −1
λ1
N +1
λ1
N −1
√
√
For N ≥ 5, χadj , 2 Re χ(2) , and 2 Re χ(1,1) are orthonormal real eigenfunctions with inner
√
√
R
R
R
R
products ϕ21 χadj = 1 and ϕ21 ( 2 Re χ(2) ) = ϕ21 ( 2 Re χ(1,1) ) = √12 , while ϕ41 = 3 (since
R
R
(Tr U )4 = 0 and | Tr U |4 = 2). Hence
∆4 (SU(N )) =

N2 − 1
N +1
N −1
2(N 2 + 6)
+
+
−
1
=
>0
2(N 2 + 1) 4(N + 3) 4(N − 3)
(N 2 − 9)(N 2 + 1)

(YM252.rothaus_su_all_N, YM252.rothaus_su_pos).
For
N = 4, Λ2 (C4 ) is self-dual,
so
R 2
R
R
χ(1,1) is already real with norm 1 ( ϕ1 χ(1,1) = 1) and SU(4) (Tr U )4 = 1 gives ϕ41 = 72 ;
hence


15
5
3
7
1
370
∆4 (SU(4)) =
+
+ −
+
=
>0
34 28 2
12 2
357
(YM252.rothaus_su4_exact).
2. U(N ) (N ≥ 2). Here λ1 (U(N )) = N , attained by both Re Tr(U ) and Re det(U ) when N = 2.
• N = 2: Set ϕ1 (U ) := Re Tr(U ) + Re det(U ) ∈ Eλ1 (U(2)). Then ϕ21 = 12 R+ 12 = 1,
and by (Tr U )2 = χ(2) (U ) + det(U ) and center U(1)-invariance (U 7→ eiθ U ), U(2) ϕ31 =
R
3 U(2) (Re Tr U )2 Re det(U ) dU = 43 > 0, closing U(2) by Lemma 5.1(i).
√
R
R
• N ≥ 3: Take ϕ1 (U ) = 2 Re Tr(U ). Center U(1)-invariance gives ϕ31 = 0 and ϕ41 = 3
λ
for all N ≥ 3, while λadj = 2N , λ(2) = 2N + 2, and λ(1,1) = 2N − 2 give λadj
− 1 = 1,
1
R

λ(2)
N +2 λ(1,1)
N −2
λ1 − 1 = N , λ1 − 1 = N , hence

∆4 (U(N )) =

1
N
N
2
+
+
−1= 2
>0
2 4(N + 2) 4(N − 2)
N −4

(YM252.rothaus_u_all_N, YM252.rothaus_u_pos).
3. SO(N ) (N ≥ 3). Take ϕ1 (O) := Tr(O) (λ1 = N 2−1 ,
• N = 3:

SO(3) (Tr O)

R

R

ϕ21 = 1).

3 = 1 > 0 (recovering Rothaus’s RP3 separation [15]).

15


• N ≥ 4:

R

ϕ31 = 0, and RN ⊗ RN = R ⊕ S02 (RN ) ⊕ Λ2 (RN ) yields ϕ21 = 1 + χ(2) + χ(1,1) with
λ

λ

+1
N −3
Casimir eigenvalues λ(2) = N and λ(1,1) = N − 2, so λ(2)
and (1,1)
−1= N
N −1
λ1 − 1 = N −1 .
1
R 4
For N ≥ 5, both χ(2) and χ(1,1) are irreducible real characters and ϕ1 = 3, giving

∆4 (SO(N )) =

N −1
N −1
4
+
−1=
>0
2(N + 1) 2(N − 3)
(N + 1)(N − 3)

(YM252.rothaus_so_all_N, YM252.rothaus_so_pos). For RN = 4, Λ2 (R4 ) =R Λ2+ ⊕ Λ2− splits
into two irreducible real channels of eigenvalue 2 (each with ϕ21 χ± = 1) and SO(4) (Tr O)4 =
4, giving


3
32
3
4 1
∆4 (SO(4)) =
=
+2· −
+
>0
10
2
6 2
15
(YM252.rothaus_so4_exact).
4. Sp(N ) (N ≥ 2). Take ϕ1 (U ) := Tr(U ) (real-valued
since the fundamental representation
of
R 2
R 3
2N +1
Sp(N ) ⊂ U(2N ) is self-dual, with λ1 = 2 and ϕ1 = 1). Since −I2N ∈ Sp(N ), ϕ1 = 0.
For N ≥ 2, C2N ⊗ C2N = C ⊕ S 2 (C2N ) ⊕ RΛ20 (C2N ) decomposes ϕ21 = 1 + χ(2) + χ(1,1) into three
distinct irreducible real characters (hence ϕ41 = 3), with Casimir eigenvalues λ(2) = 2N + 2 and
λ(1,1) = 2N . Thus

λ(2)
λ(1,1)
2N +3
2N −1
λ1 − 1 = 2N +1 and λ1 − 1 = 2N +1 , giving

∆4 (Sp(N )) =

2N + 1
2N + 1
4
+
−1=
>0
2(2N + 3) 2(2N − 1)
(2N + 3)(2N − 1)

4
(Lean Theorems 26–27). Substituting N = 2k in (18) yields ∆4 (SO(2k)) = (2k+1)(2k−3)
=
∆4 (Sp(k − 1)) for all k ≥ 3 (Lean Theorem 28).

6

Proof of Theorem 1.5: Universal Macroscopic Asymptotic
Separation

Proof of Theorem 1.5. The lower bound lim inf N →∞ ρLSI (GN )/λ1 (GN ) ≥ 12 holds for SU(N ),
SO(N ), and Sp(N ) by Table 1 and Bakry–Émery (3), and for U(N ) by Theorem 1.3.
For the upper bound lim supN →∞ ρLSI (GN )/λ1 (GN ) ≤ cfree
∗ , we leverage the random-matrix
approximation mechanism of Hiai–Petz–Ueda [7, 9] (extended uniformly to SO(N ) and Sp(m)
via the symmetric-measure LDP of Hiai–Petz [6, Ch. 5]) combined with our proof that cfree
<
∗
free
1. We first show that c∗ can be approximated arbitrarily closely by strictly positive even
trigonometric polynomials. Let p∗ ∈ L3 (T) be a minimizer of (6) (Theorem 1.1(b)), and let
#
p
denote its Rsymmetric decreasing rearrangement on [−π, π) [1]. Equimeasurability preserves
R∗ # 3
#
3
T (p∗ ) dα = T p∗ dα (hence F (p∗ ) = F (p∗ )), while the Riesz–Sobolev rearrangement inequality
on S 1 [1] applied to the symmetric decreasing kernel − log |2 sin( ψ2 )| implies E(p#
∗ ) ≥ E(p∗ ). Thus
#
p#
is
an
even
minimizer
of
(6).
Convolving
p
with
the
even
nonnegative
Fejér kernel KM
∗
∗
#
#
3
yields nonnegative even trigonometric polynomials
pM := KM ∗ p∗ → p∗ in L (T), and setting
R
pM,η := (1 − η)pM + η ≥ η > 0 preserves T pM,η dα = 1 with F (pM,η )/(2E(pM,η )) → cfree
as
∗
M → ∞ and η ↓ 0.
P
Fix any such strictly positive even trigonometric polynomial p(θ) = 1+ M
k=1 ak cos(kθ) ≥ η > 0,
and define its conjugate potential
Q(θ) := −

M
X
ak
k=1

k

cos(kθ),

Q′ (θ) =

M
X

ak sin(kθ) = (Hp)(θ).

(31)

k=1

Then Q is smooth, even, and satisfies Q(θ) + (Kp)(θ) = 0 identically on T (since (Kp)(θ) =
PM ak
k=1 k cos(kθ)). Consequently, the weighted logarithmic energy functional
EQ (ν) := E(ν) +

Z

Q dν
T

16


has p dα as its unique global minimizer over P(T): indeed, for every ν ∈ P(T),
EQ (ν) − EQ (p dα) = E(ν − p dα) +

Z

Q + Kp d(ν − p dα) = E(ν − p dα) ≥ 0,


T

with equality iff ν = p dα, and EQ (p dα) = E(p) − 2E(p) = −E(p).
Case 1: U(N ) and SU(N ). Define the invariant Gibbs measure on GN ∈ {U(N ), SU(N )} by
N
M


X
X
1
1
ak
dµN (U ) :=
exp − N
Q(θj ) dU =
exp N
Re Tr(U k ) dU,
ZN
Z
k
N
j=1
k=1

!

where {eiθ1 , . . . , eiθN } are the eigenvalues of U . By the large deviation principle for empirical
eigenvalue measures on U(N ) and SU(N ) [6, 9] (Theorem 1.2 of [9] applies directly to SU(N )
with rate function EQ (ν) − inf EQ ), we have limN →∞ N12 log ZN = −EQ (p dα) = E(p), and the
P
empirical eigenvalue measure µ̂N = N1 N
j=1 δeiθj converges weakly in probability under µN to the
′
unique minimizer p dα. Since Q and (Q )2 are bounded continuous functions on T,
1
1
H(µN ∥ HaarGN ) = lim EµN − Q dµ̂N − 2 log ZN
N →∞
N →∞ N 2
N
T


lim

=−

Z


Z


Q p dα − E(p) = E(p).

T

For the Fisher information, let V (U ) := −N N
j=1 Q(θj ). For a class function on U(N ), the
Hilbert–Schmidt gradient in the eigenbasis is diagonal with entries −iN Q′ (θj ), so |∇U(N ) V (U )|2 =
P
′
2
N2 N
j=1 Q (θj ) . On SU(N ), projecting ∇U(N ) V orthogonally onto su(N ) can only decrease the
P

′
2
norm: |∇SU(N ) V (U )|2 = N 2 N
j=1 Q (θj ) − N
both GN = U(N ) and GN = SU(N ),

P

P
2
′
′
2
≤ N2 N
j=1 Q (θj )
j=1 Q (θj ) . Therefore, for

PN

1
lim sup 3 I(µN ∥ HaarGN ) ≤ lim EµN
N →∞
N →∞ N


Z
T

′ 2


(Q ) dµ̂N =

Z

(Hp)2 p dα = F (p).

T

By (2) and λ1 (GN )/N → 1,
ρLSI (GN )
I(µN ∥ HaarGN )
F (p)
≤
≤ lim sup
.
2E(p)
N →∞ λ1 (GN )
N →∞ 2N H(µN ∥ HaarGN )

lim sup

Case 2: SO(N ) and Sp(m). Write m = ⌊N/2⌋ for SO(N ) (N = 2m or 2m + 1), and let
G ∈ {SO(2m), SO(2m + 1), Sp(m)}. In all three cases the non-trivial eigenvalues occur in m
conjugate pairs {e±iθ1 , . . . , e±iθm } with θj ∈ [0, π] (plus one fixed eigenvalue +1 for SO(2m + 1)),
and λ1 (G)/m → 1 as m → ∞ (Table 1). By the Weyl integration formula, the Haar joint
Q
Q
2
density of (θ1 , . . . , θm ) ∈ [0, π]m is proportional to m
j=1 wG (θj ) 1≤j<k≤m (cos θj − cos θk ) , where
wSO(2m) ≡ 1, wSO(2m+1) (θ) = sin2 (θ/2), and wSp(m) (θ) = sin2 θ. Since 2| cos θj − cos θk | = |eiθj −
1 Pm
eiθk | · |eiθj − e−iθk |, the symmetrized empirical measure µ̂m := 2m
j=1 (δeiθj + δe−iθj ) ∈ Psym (T)
2
2
satisfies the large deviation principle at speed (2m) /2 = 2m with good rate function E(ν) on
symmetric probability measures Psym (T) [6, Theorem 5.5.1
and §5.5]: indeed, the logarithmic
RR
P
2
interaction 1≤j<k≤m 2 log(2| cos θj − cos θk |) equals 2m θ̸=ϕ log |eiθ − eiϕ | dµ̂m dµ̂m up to the
P
O(m) self-pair term m
j=1 log |2 sin θj |, and the bounded one-body weights wG (θ) contribute
O(m) = o(m2 ) to the exponential rate.
Accordingly, define the invariant Gibbs measure on G by
dµm (U ) :=

m


X
1
1
Q(θj ) dU =
exp − 2m
exp − 2m2
Zm
Zm
j=1

Z


Q dµ̂m dU
T

m
1
(noting that Q is even, so RT Q dµ̂m = m
j=1 Q(θj )). Since p dα ∈ Psym (T) is the unique
minimizer of EQ (ν) = E(ν) + T Q dν and Q is bounded continuous on T, Varadhan’s lemma yields

R

P

17


1
limm→∞ 2m
2 log Zm = −EQ (p dα) = E(p) and exponential concentration of µ̂m around p dα under
R
R
µm ; hence for every bounded continuous g ∈ C(T), limm→∞ Eµm [ T g dµ̂m ] = T g p dα. Taking
g = −Q gives
Z
1
lim
H(µ
∥
Haar
)
=
−
Q p dα − E(p) = E(p).
m
G
m→∞ 2m2
T
P
To compute the Hilbert–Schmidt gradient of Vm (U ) = −2m m
j=1 Q(θj ), observe that in the
maximal torus diag(R(θ1 ), . . . , R(θm )) ⊂ SO(2m) (and similarly diag(eiθ1 , e−iθ1 , . . . ) ⊂ Sp(m)),
each√coordinate generator Xj shifting θj satisfies ∥Xj ∥2HS = 2, so the unit-norm tangent vector is
P
2
Xj / 2 and |∇HS f |2 = 12 m
j=1 (∂θj f ) . Hence

|∇HS Vm (U )|2 =

m
m
X
2
1X
− 2mQ′ (θj ) = 2m2
Q′ (θj )2 = 2m3
2 j=1
j=1

Z

(Q′ )2 dµ̂m .

T

(For SO(2m + 1), the fixed eigenvalue
+1R contributes Q′ (0) = 0.) Taking g = (Q′ )2 ∈ C(T) in the
R
empirical convergence Eµm [ T g dµ̂m ] → T g p dα gives
1
lim
I(µm ∥ HaarG ) =
m→∞ 2m3

Z

(Q′ )2 p dα = F (p),

T

and dividing by 2λ1 (G)H(µm ∥ HaarG ) with λ1 (G)/m → 1 yields
2m3 F (p)
F (p)
ρLSI (G)
≤ lim
=
.
2
m→∞ 2m · 2m E(p)
2E(p)
m→∞ λ1 (G)

lim sup

Taking the infimum over strictly positive even trigonometric polynomials p approximating p#
∗
(and specializing to p24 ) proves (19).
Finally, for explicit finite-N witnesses under the two-mode potential −Q(θ) = 23 cos θ− 16 cos(2θ),
let wN (θ)R:= e−N Q(θ) . On U(N ), the Heine–Szegő Toeplitz identity gives ZN = det TN with
(TN )jk = T wN (θ)e−i(j−k)θ dα(θ) (0 ≤ j, k < N ), and differentiating log det TN with respect to
perturbations of wN yields the exact trace formula


EµN 

N
X



g(θj ) = Tr TN−1 TN,g ,


(TN,g )jk :=

Z

g(θ)wN (θ)e−i(j−k)θ dα(θ).

(32)

T

j=1

On SO(2m) and Sp(m) with weight w2m (θ) = e−2mQ(θ) on [0, π], the Andréief identity in the
Q
orthogonal bases bk (θ) = cos(kθ) (for SO(2m), where det(bk (θj )) ∝ j<k (cos θj − cos θk )) and
Q
Q
bk (θ) = sin((k + 1)θ) (for Sp(m), where det(bk (θj )) ∝ j sin θj j<k (cos θj − cos θk )) similarly
gives


Zm =

det GQ
,
det G0

Eµm 

m
X

g(θj ) = Tr G−1
Q GQ,g ,


(33)

j=1

where (GQ )ab = π1 0π ba bb w2m dθ and (GQ,g )ab = π1 0π ba bb gw2m dθ (0 ≤ a, b < m). Evaluating
(32)–(33) for g = −Q and g = (Q′ )2 in 50-digit mpmath arithmetic (src/certify_ym252.py, using
the Mq = 128-node periodic trapezoidal/midpoint rule—exponentially accurate to < 10−40 for
these entire periodic weights e−N Q(θ) with N ≤ 12; note that unlike the unconditional intervalcertified bounds of Theorem 1.1 and Theorem 1.2, Table 3 provides high-precision numerical
corroboration of the finite-N onset of macroscopic separation) produces Table 3.
R

7

R

Formal Verification, Zero-Float Certification, and Open Problems

All core algebraic, spectral, representation-theoretic, and convexity identities are independently
verified across three layers in the companion MIT repository:
18


Table 3: High-precision 50-digit finite-N log-Sobolev quotients I/(2λ1 H) < 1 under the two-mode
potential −Q(θ) = 32 cos θ − 16 cos(2θ) (asymptotic limit 26
27 ≈ 0.962963).
Group

λ1

I/(2λ1 H)

Gap below 1

Group

λ1

I/(2λ1 H)

Gap below 1

U(3)
U(4)
U(6)
U(8)
U(12)
U(∞)

3
4
6
8
12
∼N

0.99553703
0.98620507
0.97746639
0.97333546
0.96938646
26/27 ≈ 0.962963

−0.004463
−0.013795
−0.022534
−0.026665
−0.030614
−0.037037

SO(4)
SO(6)
SO(8)
SO(12)
Sp(6)
Sp(12)

3/2
5/2
7/2
11/2
13/2
25/2

0.93517927
0.91966598
0.92200680
0.93091354
0.99812229
0.98048496

−0.064821
−0.080334
−0.077993
−0.069086
−0.001878
−0.019515

1. Standalone Lean 4.36.0 (lean/Core.lean): 33 standalone Init-only theorems compiled under lean -DwarningAsError=true with zero Mathlib dependencies, 0 sorryAx, 0
Classical.choice, and 0 Lean.ofReduceBool (depending exclusively on [] or [propext,
Quot.sound]), covering the cubic Fisher expansion, the 23 pointwise bound, the positivemeasure free-boundary
gap excess, the exact mode-by-mode T (1/2) stability deficit and
√
HWI(ρ) ⇒ LSI(ρ) / 2 66−3 > 41 bounds, the exact two-mode factorization and ceilings 26
27
1
3
2 , the concave-quadratic vertex
and 71
,
the
convex-envelope
tangent
identity
r(r
−
α)
76
3
2
excess, the > 3× determinant-disintegration improvement over Meckes, and all closed-form
Schur–Weyl Rothaus excesses (16)–(18) plus orthogonal–symplectic duality.
2. AST-Audited Zero-Float 50-Digit Certifier (src/certify_ym252.py): Passes an
internal AST zero-float gate (PASS_ZERO_FLOAT, 0 float literals, 0 float() calls, zero
numpy/scipy/math imports) and certifies all five blocks in fractions.Fraction and 50-digit
mpmath.iv, producing artifacts/ym252_certified.json (SHA-256 21ab5c6a083cb9cc
79c4253291a4caaa799da48a6751fe415bbb3b6df31547eb).
3. Adversarial Test Suite (tests/test_ym252.py): 6/6 tests pass under pytest -W error.
Open Problems.

Four sharp questions remain open:

1. (OP1: Uniqueness and closed form of p∗ .) Is the compactly supported periodic
Hilbert–Burgers soliton p∗ of (7)–(8) unique up to rotation, does it admit a closed-form elliptic/hypergeometric expression, and can the K-mode dual enclosure cfree
∈ [0.9100, 0.915565]
∗
be tightened further?
2. (OP2: Sharp free circular HWI constant and nonzero external fields Q.) Theorem 1.2 settles Popescu’s
T (1/2) conjecture positively, refutes LSI(1/2) and HWI(1/2), and
 2√6−3

HWI
encloses ρ∗
∈
, 0.457783 . What is the exact sharp constant ρHWI
(in particular,
∗
6
HWI
LSI
HWI
LSI
does ρ∗
= ρ∗ or ρ∗
< ρ∗ ), and what are the sharp T (ρ) and LSI(ρ) constants for
the Gross–Witten–Wadia potential Q(θ) = −β cos θ (β > 0)?
3. (OP3: Closing [ 12 , cfree
∗ ] for classical groups.) Does limN →∞ ρLSI (SU(N ))/N equal
cfree
≈
0.91486,
or
can
non-class test functions on SU(N ) push the asymptotic ratio strictly
∗
below cfree
toward
the
Bakry–Émery floor 12 ?
∗
4. (OP4: Sharp β-dependence of 2D U(N ) and SU(N ) Yang–Mills LSI.) Can Theorem 1.3 be combined with Piazza–Shen’s two-scale disintegration [13] to determine the sharp
large-β scaling of the volume-uniform LSI constant on two-dimensional periodic tori?

19


A

Self-Contained Certificate Tables

To make the enclosure cfree
∈ [0.9045, 0.915565] independently verifiable directly from this
∗
manuscript without external files, Table 4 lists all 24 exact rational coefficients of the strictly posiP
tive upper witness p24 (θ) = 1 + 24
k=1 ak cos(kθ), and Table 5 lists all 21 rational intervals and dual
multipliers (λ0 , λ1 ) certifying the standalone K = 1 lower bound cfree
≥ 1809
∗
2000 = 0.9045 (combined
with Lemma 3.2 on [0, 0.08]). The 207-box three-dimensional K = 2 tiling pushing the certified
91
lower bound from 0.9045 to 100
= 0.9100 is archived in artifacts/ym252_dual_witnesses.json
in the companion MIT repository.
Table 4: All 24 exact rational coefficients (ak ∈ 10−6 Z) of the strictly positive trigonometric
P
−3
polynomial witness p24 (θ) = 1 + 24
k=1 ak cos(kθ) (minT p24 ≥ 1.071 × 10 , exact rational ratio
F (p24 )/(2E(p24 )) = 0.915564050885 . . . < 0.915565).
k

ak

k

ak

k

ak

k

ak

1
2
3
4
5
6

+0.774110
−0.255954
+0.081087
+0.002911
−0.040416
+0.048427

7
8
9
10
11
12

−0.038392
+0.020011
−0.001282
−0.012238
+0.017950
−0.016126

13
14
15
16
17
18

+0.009210
−0.000680
−0.006186
+0.009293
−0.008221
+0.004123

19
20
21
22
23
24

+0.000878
−0.004561
+0.005440
−0.003314
−0.000627
+0.004005

Table 5: Complete 21-interval K = 1 dual certificate for cfree
≥ 1809
∗
2000 = 0.9045 on [0.08, 1.00]
(combined with Lemma 3.2 on [0, 0.08]; every endpoint verified strictly positive in 50-digit
mpmath.iv, minimum margin ≥ 3.03 × 10−5 ).
#

+
[a−
1 , a1 ]

1
[0.080000, 0.137500]
2
[0.137500, 0.195000]
3
[0.195000, 0.252500]
4
[0.252500, 0.310000]
5
[0.310000, 0.338750]
6
[0.338750, 0.353125]
7
[0.353125, 0.3603125]
8 [0.3603125, 0.36390625]
9 [0.36390625, 0.367500]
10 [0.367500, 0.3746875]
11 [0.3746875, 0.381875]

λ0

λ1

+0.02392
+0.06750
+0.12303
+0.18140
+0.22770
+0.24902
+0.25914
+0.26735
+0.26790
+0.27220
+0.28118

0.11657
0.15880
0.19416
0.23782
0.27763
0.30241
0.31605
0.32116
0.32821
0.33684
0.34265

#

+
[a−
1 , a1 ]

λ0

λ1

12 [0.381875, 0.3890625] +0.28628 0.35667
13 [0.3890625, 0.396250] +0.29430 0.36633
14 [0.396250, 0.410625] +0.30434 0.38312
15 [0.410625, 0.425000] +0.32131 0.40296
16 [0.425000, 0.482500] +0.35097 0.47253
17 [0.482500, 0.540000] +0.38540 0.61658
18 [0.540000, 0.655000] +0.32638 0.99031
19 [0.655000, 0.770000] −0.31076 2.09535
20 [0.770000, 0.885000] −5.23740 6.51822
21 [0.885000, 1.000000] −15.00000 14.20093

References
[1] A. Baernstein II, Symmetrization in Analysis, New Mathematical Monographs, Vol. 36,
Cambridge University Press, 2019.
[2] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math., Vol. 1123, Springer, 1985, pp. 177–206.
[3] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
Grundlehren der mathematischen Wissenschaften, Vol. 348, Springer, 2014.
[4] P. Biane, Logarithmic Sobolev inequalities, matrix models and free entropy, Acta Math. Sin.
(Engl. Ser.) 19 (2003), no. 3, 497–506.

20


[5] S. Cao, R. Nissim, and S. Sheffield, Dynamical approach to area law for lattice Yang–Mills,
arXiv:2509.04688 (2025).
[6] F. Hiai and D. Petz, The Semicircle Law, Free Random Variables and Entropy, Mathematical
Surveys and Monographs, Vol. 77, AMS, 2000.
[7] F. Hiai, D. Petz, and Y. Ueda, Inequalities related to free entropy derived from random matrix
approximation, arXiv:math/0310453 (2003).
[8] F. Hiai, D. Petz, and Y. Ueda, Free transportation cost inequalities via random matrix
approximation, Probab. Theory Related Fields 130 (2004), 199–221.
[9] F. Hiai, D. Petz, and Y. Ueda, A free logarithmic Sobolev inequality on the circle, Canad.
Math. Bull. 49 (2006), no. 3, 389–406.
[10] E. S. Meckes, The Random Matrix Theory of the Classical Compact Groups, Cambridge
Tracts in Mathematics, Vol. 218, Cambridge University Press, 2019.
[11] E. S. Meckes and M. W. Meckes, Spectral measures of powers of random matrices, Electron.
Commun. Probab. 18 (2013), no. 78, 1–13.
[12] C. E. Mueller and F. B. Weissler, Hypercontractivity for the heat semigroup for ultraspherical
polynomials and on the n-sphere, J. Funct. Anal. 48 (1982), no. 2, 252–283.
[13] J. Piazza and H. Shen, Log-Sobolev inequality for 2D SU(N ) lattice gauge theory at all
couplings, arXiv:2610.35286 (2026).
[14] I. Popescu, Free functional inequalities on the circle, Adv. Math. 330 (2018), 1101–1159
(arXiv:1511.05274).
[15] O. S. Rothaus, Analytic inequalities, isoperimetric inequalities and logarithmic Sobolev
inequalities, J. Funct. Anal. 64 (1985), no. 2, 296–313.
[16] H. Shen, R. Zhu, and X. Zhu, A stochastic analysis approach to lattice Yang–Mills at strong
coupling, Commun. Math. Phys. 400 (2023), 805–851.
[17] D. Voiculescu, The analogues of entropy and of Fisher’s information measure in free probability
theory, V: Noncommutative Hilbert transforms, Invent. Math. 132 (1998), no. 1, 189–227.
[18] F. B. Weissler, Logarithmic Sobolev inequalities and hypercontractive estimates on the circle,
J. Funct. Anal. 37 (1980), no. 2, 218–234.

21

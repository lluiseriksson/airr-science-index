# All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang-Mills Theory: Zero-Ricci Extension, Single-Exponential Heat-Kernel Bounds, and Center-Vacuum Metastability

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/](https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/ARR-2026-4MJFWXS04X9WP8TJ-v1.pdf](https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/ARR-2026-4MJFWXS04X9WP8TJ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4MJFWXS04X9WP8TJ` (`v1`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Functional analysis, Differential geometry
- **Keywords:** Lattice Yang-Mills theory, Logarithmic Sobolev inequality, Poincare inequality, Heat-kernel minorization, Center-vacuum metastability, Compact Lie groups, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.30/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264mjfwxs04x9wp8tj.v1](https://n2t.net/ark:/77985/a1arr20264mjfwxs04x9wp8tj.v1)

## How to Cite

> Lluis Eriksson (2026). All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang-Mills Theory: Zero-Ricci Extension, Single-Exponential Heat-Kernel Bounds, and Center-Vacuum Metastability. AIRR.SCIENCE, ARR-2026-4MJFWXS04X9WP8TJ (v1). https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/

```bibtex
@article{arr_2026_4mjfwxs04x9wp8tj,
  author  = {Lluis Eriksson},
  title   = {{All-Coupling Log-Sobolev Inequalities for Two-Dimensional Lattice Yang-Mills Theory: Zero-Ricci Extension, Single-Exponential Heat-Kernel Bounds, and Center-Vacuum Metastability}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4MJFWXS04X9WP8TJ (v1)},
  url     = {https://airr.science/papers/ARR-2026-4MJFWXS04X9WP8TJ/},
}
```

## Abstract

Piazza and Shen (arXiv:2610.35286, October 2026) recently proved a volume-uniform log-Sobolev inequality (LSI) at all couplings beta in R for two-dimensional SU(N) lattice Yang-Mills theory on Lambda_L = (Z/LZ)^2. Three structural questions remained open: (i) whether the result extends to gauge groups with vanishing minimum Ricci curvature, notably U(1) = SO(2) and U(N) (Piazza-Shen, Remark 1.2); (ii) whether the double-exponential coupling dependence C_LS <= exp(c N^4 beta^2 exp(2 N^2 |beta|)) induced by Doeblin minorization can be improved; and (iii) whether the optimal volume-uniform LSI constant grows exponentially at weak coupling beta -> infinity, beyond the fixed-volume polynomial lower bound C_LS >= c beta^{1/3} for 4 | N. We resolve question (i) completely, improve question (ii) from double-exponential to single-exponential across the classical matrix groups, and establish volume-uniform exponential blow-up for question (iii) in all SU(N) (N >= 5) and antiferromagnetic SU(3): (1) Zero-Ricci Extension (Theorem 1.1): For every compact connected Lie group G equipped with a bi-invariant metric (including abelian U(1) = SO(2) and non-semisimple U(N)) and every smooth class potential Phi in C^inf(G), the 2D lattice Yang-Mills measure mu_{L,G,Phi} satisfies a volume-uniform LSI C_LS(mu_{L,G,Phi}) <= C(G,Phi) < inf for all L >= 1, via a Riemannian Glauber-sweep tensorization theorem requiring no positive Ricci curvature. (2) Double-to-Single Exponential Collapse (Theorem 1.2 & Corollary 1.3): Global heat-kernel minorization w_beta >= p_0(G) p_{t_0} at t_0 = (4 kappa beta)^{-1} (for beta >= 1, and two-step minorization of w_beta^{*2} for beta <= -1) reduces the sufficient block size to polynomial n = O_G(|beta| log(2 + |beta|)), yielding C_LS(mu_{L,G,beta}) <= exp(C_G(1 + |beta|^2 log(2 + |beta|))) uniformly in L >= 1 for all beta in R when G in {U(1), U(N), SU(N) (N >= 2), SO(2k), Sp(N)}, and for all beta >= 0 when G = SO(2k+1) (Theorem 1.1 covers beta < 0), plus fully explicit non-asymptotic bounds for U(1) and SU(2) via a Riccati-ODE proof of the Amos Bessel ratio bound. (3) Center-Vacuum Barrier & L-Uniform Exponential Blow-Up (Theorem 1.4 & Proposition 1.5): For every N >= 5, a supporting-tangent argument on a symmetric conjugation-invariant basin Omega_N around e^{2 pi i/N} I_N determines the exact boundary maximum (N-2) cos(pi/(N-2)) and positive barrier Delta_N^YM = N cos(2 pi/N) - (N-2) cos(pi/(N-2)) > 0, forcing L-uniform exponential blow-up of both C_P and C_LS >= c_N beta^{-(N^2+3)/2} exp(N beta Delta_N^YM) for all L >= L_0(N,beta) = O_N(sqrt(beta log(2+beta))) (and all L >= 1 on free-boundary boxes), alongside an antiferromagnetic double-well barrier Delta_3^{(-)} = 1/2 for SU(3) at beta < 0. (4) Classification of Single-Plaquette Local Maxima (Theorem 1.6): Among U(1), U(N), SU(N), SO(N), Sp(N), strict single-plaquette local maxima of Re Tr(U) other than I exist iff G = SU(N) with N >= 5, while SU(4) sits at the cubic-saddle threshold Delta_4^YM = 0. Discrete algebraic, combinatorial, and rational-surrogate certificates are machine-checked in pure-Init Lean 4.36.0 (52 theorems, 0 sorryAx, 0 Classical.choice, 0 ofReduceBool), and real transcendental inequalities are certified by an AST-audited 50-digit outward-rounded mpmath.iv Python verifier (723/723 checks).

## Full Text

AIRR.SCIENCE · ARR-2026-4MJFWXS04X9WP8TJ v1 [Mathematical physics] 11 Dec 2026

All-Coupling Log-Sobolev Inequalities for
Two-Dimensional Lattice Yang–Mills Theory:
Zero-Ricci Extension, Single-Exponential Heat-Kernel
Bounds, and Center-Vacuum Metastability
Lluis Eriksson∗
December 11, 2026

Abstract
Piazza and Shen (arXiv:2610.35286, October 2026) recently proved a volume-uniform logSobolev inequality (LSI) at all couplings β ∈ R for two-dimensional SU(N ) lattice Yang–Mills
theory on ΛL = (Z/LZ)2 . Three structural questions remained open: (i) whether the result
extends to gauge groups with vanishing minimum Ricci curvature, notably U(1) = SO(2) and
U(N ) (Piazza–Shen, Remark 1.2); (ii) whether the double-exponential coupling dependence
2
CLS ≤ exp(cN 4 β 2 e2N |β| ) induced by Doeblin minorization can be improved; and (iii) whether
the optimal volume-uniform LSI constant grows exponentially at weak coupling β → ∞,
beyond the fixed-volume polynomial lower bound CLS ≥ cβ 1/3 for 4 | N .
We resolve question (i) completely, improve question (ii) from double-exponential to singleexponential across the classical matrix groups, and establish volume-uniform exponential
blow-up for question (iii) in all SU(N ) (N ≥ 5) and antiferromagnetic SU(3):
(1) Zero-Ricci Extension (Theorem 1.1): For every compact connected Lie group G
equipped with a bi-invariant metric (including abelian U(1) = SO(2) and non-semisimple
U(N )) and every smooth class potential Φ ∈ C ∞ (G), the 2D lattice Yang–Mills measure
µL,G,Φ satisfies a volume-uniform LSI CLS (µL,G,Φ ) ≤ C(G, Φ) < ∞ for all L ≥ 1. The
proof replaces the Bakry–Émery step with a Riemannian Glauber-sweep tensorization
theorem requiring no positive Ricci curvature.
(2) Double-to-Single Exponential Collapse (Theorem 1.2 & Corollary 1.3): For
every classical compact matrix Lie group G ∈ {U(1), U(N ), SU(N ), SO(N ), Sp(N )} with
Wilson action, global heat-kernel minorization wβ ≥ p0 (G) pt0 at t0 = (4κβ)−1 (for
β ≥ 1, and two-step minorization of wβ∗2 for β ≤ −1) reduces the sufficient block size
from exponential to polynomial n = OG (|β| log(2 + |β|)), yielding the single-exponential
bound CLS (µL,G,β ) ≤ exp(CG (1 + |β|2 log(2 + |β|))) uniformly in L ≥ 1 for all β ∈ R when
G ∈ {U(1), U(N ), SU(N ) (N ≥ 2), SO(2k), Sp(N )}, and for all β ≥ 0 when G = SO(2k+1)
(while Theorem 1.1 covers β < 0). For U(1) and SU(2), a Riccati-ODE proof of the Amos
Bessel ratio bound yields explicit, non-asymptotic bounds valid for all β ∈ R and all
L ≥ 1.
(3) Center-Vacuum Barrier & L-Uniform Exponential Blow-Up (Theorem 1.4 &
Proposition 1.5): For every N ≥ 5, a supporting-tangent argument on a symmetric
conjugation-invariant basin ΩN ⊂ SU(N ) around e2πi/N IN determines the exact boundary
maximum max∂ΩN Re Tr(U ) = (N − 2) cos(π/(N − 2)) and positive barrier ∆YM
=
N
N cos(2π/N ) − (N − 2) cos(π/(N − 2)) > 0, forcing L-uniform exponential blow-up of
both the Poincaré and log-Sobolev constants,
CLS (µL,SU(N ),β ) ≥ CP (µL,SU(N ),β ) ≥ cN β −

N 2 +3
2


exp N β ∆YM
,
N

∗
Independent Researcher, Östersund, Sweden. Email: editor@airr.science. Companion Lean 4.36.0 formalization of discrete algebraic/rational certificates (52 theorems, zero sorryAx, zero Classical.choice) and zero-float
interval-arithmetic suite: https://github.com/lluiseriksson/ym2d-all-coupling-lsi (v1.0.0).

1


p
for all L ≥ L0 (N, β) = ON ( β log(2 + β)) (and all L ≥ 1 on free-boundary boxes),
(−)
alongside an antiferromagnetic double-well barrier ∆3 = 12 for SU(3) at β < 0.
(4) Classification of Single-Plaquette Local Maxima (Theorem 1.6): Among
U(1), U(N ), SU(N ), SO(N ), Sp(N ), strict single-plaquette local maxima of Re Tr(U ) other
than I exist if and only if G = SU(N ) with N ≥ 5, while SU(4) sits at the cubic-saddle
threshold ∆YM
= 0.
4
The discrete algebraic, combinatorial, and rational-surrogate certificates entering our proofs are
machine-checked in pure-Init Lean 4.36.0 (52 theorems), while all real-valued transcendental
inequalities are corroborated by an AST-audited 50-digit outward-rounded interval-arithmetic
Python verifier (723/723 checks).

1

Introduction and Main Results

Let G be a compact connected Lie group equipped with normalized Haar probability measure
dU and a bi-invariant Riemannian metric ⟨·, ·⟩ on its Lie algebra g. For an integer L ≥ 1, let
ΛL = (Z/LZ)2 be the two-dimensional discrete torus with positively oriented edge set EL+ and
plaquette set PL+ . Given a smooth class function Φ ∈ C ∞ (G) (satisfying Φ(gU g −1 ) = Φ(U ) for all
+
g, U ∈ G), the two-dimensional lattice Yang–Mills measure on GEL is
µL,G,Φ (dU ) =

1
ZL,G,Φ





exp

Φ(Up )

 X
p∈PL+

 Y

dUe ,

(1)

+
e∈EL

where Up = Ue1 Ue2 Ue−1
Ue−1
is the oriented plaquette holonomy around p. Analogously, on the
3
4
free
free-boundary box ΛL = {0, . . . , L}2 (with L2 plaquettes and 2L(L + 1) edges), we denote by
free
µfree
L,G,Φ the Wilson measure defined by the same formula (1) over the edges and plaquettes of ΛL .
For a classical compact matrix Lie group G ⊆ U(d) equipped with the Hilbert–Schmidt bi-invariant
inner product ⟨X, Y ⟩ = Tr(X † Y ) on g ⊆ u(d) and Wilson potential Φβ (U ) = κβ Re Tr(U ) with
κ := d (so κ = 1 for U(1), κ = N for U(N ), SU(N ), SO(N ) matching N β Re Tr(U ) in [10, 3, 13],
free
and κ = 2N for Sp(N ) ⊂ U(2N )), we write µL,G,β := µL,G,Φβ , µfree
L,G,β := µL,G,Φβ , and denote the
normalized single-plaquette density by
wβ (U ) =

eκβ Re Tr(U )
,
zG,β

zG,β =

Z

eκβ Re Tr(V ) dV.

G

(2)

Recall that a probability measure ν on a product manifold GE satisfies a log-Sobolev inequality
(LSI) with constant C > 0 (equivalently, LSI rate ρ = 1/C) if for every smooth F : GE → R,
Entν (F 2 ) ≤ 2C

X

ν(|∇e F |2 ),

Entν (F 2 ) := ν(F 2 log F 2 ) − ν(F 2 ) log ν(F 2 ),

(3)

e∈E

and a Poincaré inequality with constant C > 0 if Varν (F ) ≤ C e∈E ν(|∇e F |2 ). We denote the
optimal constants by CLS (ν) and CP (ν); by linearization F = 1+εg, one always has CP (ν) ≤ CLS (ν)
[4, 2, 6].
In arbitrary spatial dimension, Shen, Zhu, and Zhu [13] proved volume-uniform Poincaré and
log-Sobolev inequalities for lattice Yang–Mills theory in the strong-coupling regime |β| ≪ 1. In
two dimensions, Piazza and Shen [10] recently established via spatial block disintegration into
m × m blocks (n = m2 plaquettes) that supL≥1 CLS (µL,SU(N ),β ) < ∞ for every β ∈ R and N ≥ 2.
Three structural limitations remained in [10]:
P

(i) Positivity of Ricci curvature: To obtain a volume-uniform LSI for the coarse blockboundary marginal µ̄, [10, Section 4] invoked the Bakry–Émery criterion RicG − Hess H̄ ≥ 12 g,
which relies on RicSU(N ) = N2 g > 0. As noted in [10, Remark 1.2], this excludes abelian
U(1) = SO(2) (and likewise U(N ), whose U(1) center has vanishing Ricci curvature).
2


(ii) Double-exponential coupling dependence: The Doeblin minorization wβ = (1−rD )+rD v
2
2
in [10, Section 2] uses 1 − rD = 12 e−2N |β| , forcing block size n ≍ N 2 |β|e2N |β| and therefore
2
yielding a double-exponential upper bound CLS (µL,SU(N ),β ) ≤ exp(cN 4 β 2 e2N |β| ) from Holley–
Stroock perturbation on the conditional block measure νs .
(iii) Weak-coupling blow-up mechanism: Section 7 of [10] showed that for 4 | N and fixed
L, the degenerate critical point Up ≡ iIN produces a polynomial lower bound CLS ≥ cβ 1/3 ,
leaving open whether CLS (or even CP ) diverges exponentially in β uniformly in the volume
L, and for which gauge groups single-plaquette metastability arises.
The present paper addresses all three questions using classical inputs [1, 5, 7, 8, 11, 12, 14]
and explicit proofs of every lattice Yang–Mills step.

1.1

Statements of the Main Theorems

Theorem 1.1 (Zero-Ricci Extension for Arbitrary Compact Connected Lie Groups). Let G be any
compact connected Lie group equipped with a bi-invariant Riemannian metric, and let Φ ∈ C ∞ (G)
be any smooth class function. Then there exists a finite constant C(G, Φ) > 0, independent of L,
such that for every integer L ≥ 1,
CLS (µL,G,Φ ) ≤ C(G, Φ).
In particular, the all-coupling volume-uniform log-Sobolev inequality holds for G = U(1) = SO(2)
and G = U(N ) (N ≥ 1), resolving Remark 1.2 of Piazza–Shen [10] in full generality.
Theorem 1.1 relies on a Riemannian Glauber-sweep tensorization theorem (Theorem 2.2),
in the lineage of Zegarliński [15, 16] and Otto–Reznikoff [9], which requires no positive Ricci
curvature, no HWI inequality, and no optimal transport: it derives global LSI on any finite product
of compact connected Riemannian manifolds solely from one-site conditional LSI, the Herbst
covariance bound, and a cross-Hessian row-sum condition (strictly simpler than the Otto–Reznikoff
spectral matrix condition, and sufficient for the exponentially small cross-Hessians of convolved
weights), combined with a mixed-derivative cross-Hessian bound on group words (Lemma 2.3)
and an explicit proof of the block disintegration identity (Lemma 2.4).
Theorem 1.2 (Double-to-Single Exponential Collapse via Global Heat-Kernel Minorization). Let
G ∈ {U(1), U(N ), SU(N ), SO(N ), Sp(N )} (N ≥ 2 for SU(N ), SO(N ); N ≥ 1 for U(N ), Sp(N ))
with Hilbert–Schmidt metric ⟨X, Y ⟩ = Tr(X † Y ) and Wilson potential Φβ (U ) = κβ Re Tr(U )
(κ = d). Then there exists a constant CG > 0 depending only on G such that for every L ≥ 1,


CLS (µL,G,β ) ≤ exp CG 1 + |β|2 log(2 + |β|)

(4)

holds for all β ∈ R when G ∈ {U(1), U(N ), SU(N ) (all N ≥ 2), SO(2k), Sp(N )}, and for all β ≥ 0
when G = SO(2k + 1) (while Theorem 1.1 covers all β < 0).
For the two foundational groups U(1) and SU(2), exact Peter–Weyl expansions together with
a Riccati-ODE proof of the Amos modified-Bessel ratio bound [1, 12] eliminate all unspecified
constants:
Corollary 1.3 (Explicit Non-Asymptotic Bounds for U(1) and SU(2)). For every β ∈ R and
every integer L ≥ 1:
(a) For G = U(1) with action β cos θp and m1 (β) :=

(2|β| + 1)(12 + log(2 + |β|)) ,

p


CLS (µL,U(1),β ) ≤ 9 + 1152 β 2 m1 (β)2 exp 8|β| m1 (β)2 .


3


(b) For G = SU(2) with action 2β Re Tr(Up ) and m2 (β) :=

q 8|β|+3
3

(14 + log(2 + |β|)) ,


CLS (µL,SU(2),β ) ≤ 9 + 9216 β 2 m2 (β)2 exp 32|β| m2 (β)2 .


In the opposite direction, we establish a single-plaquette center-vacuum metastability mechanism for all N ≥ 5, upgrading the fixed-L polynomial β 1/3 lower bound of [10, Section 7] to an
L-uniform exponential blow-up of both CLS and the inverse spectral gap CP :
Theorem 1.4 (Center-Vacuum Basin Barrier and L-Uniform Exponential Blow-Up). For every
integer N ≥ 5, set α∗ := Nπ−2 ∈ (0, π3 ], ω := e2πi/N , and define the open conjugation-invariant
basin
ΩN :=




N
X



j=1

U ∈ SU(N ) : σ(U ) ∩ {eiθ : |θ − π| ≤ α∗ } = ∅ and

θj (U ) = 2π




(5)

,



where θj (U ) ∈ (−π + α∗ , π − α∗ ) are the unique lifted eigenangles of U . Then:
(a) Exact basin-boundary maximum and positive barrier: ωIN ∈ ΩN , and
π
max Re Tr(U ) = (N − 2) cos
,
U ∈∂ΩN
N −2


(6)

with strict positive barrier for the basin ΩN
2π
:= N cos
N

π
− (N − 2) cos
> 0
(∀N ≥ 5),
(7)
N −2
√
√
YM = 3 − 2 2 ≈ 0.171573, and ∆YM → 2 as N → ∞.
satisfying ∆YM
= 5 5−11
≈
0.045085,
∆
5
6
N
4
∆YM
N


(b) L-uniform exponential blow-up of CP and CLS : There exist constants β0 (N ) ≥ 1,
′
AN >
such that for all β ≥ β0 (N ) and all torus sizes
p0, and cN , cN > 0 depending only on N
L ≥ AN β log(2 + β) + 1 (as well as for µfree
L,SU(N ),β at all L ≥ 1),
CP (µL,SU(N ),β ) ≥ cN β −
CLS (µL,SU(N ),β ) ≥ c′N β −

N 2 +3
2
N 2 +1
2

exp N β ∆YM
,
N


(8)

exp N β ∆YM
.
N

(9)


YM
Note that ∆YM
N is the exact barrier for the basin ΩN , so N ∆N provides a rigorous exponential
lower rate (not claimed to be the optimal Eyring–Kramers exponent). Combining Theorems 1.2
and 1.4, for every N ≥ 5 and every β ≥ β0 (N ), the optimal large-volume LSI constant satisfies
both an exponential lower bound and a single-exponential upper bound:

c′N β −

N 2 +1
2

exp N β ∆YM
N


≤

sup

CLS (µL,SU(N ),β ) ≤ exp CN (1 + β 2 log(2 + β)) .


L≥L0 (N,β)

Furthermore, at negative (antiferromagnetic) coupling β < 0, single-plaquette Z2 double-well
metastability between the two global center minima e±2πi/3 I3 produces L-uniform exponential
blow-up already at N = 3:
Proposition 1.5 (Antiferromagnetic SU(3) Double-Well Blow-Up). For G = SU(3) and β < 0,
the exact energy barrier separating the two global minima e±2πi/3 I3 across the real-trace wall
(−)
{U ∈ SU(3) : Im Tr(U ) = 0} is ∆3 = 12 (attained along an explicit
continuous path through
p
diag(1, −1, −1)). Consequently, for all |β| ≥ β0 and all L ≥ A3 |β| log(2 + |β|) + 1 (and for
µfree
L,SU(3),β at all L ≥ 1),


CLS (µL,SU(3),β ) ≥ CP (µL,SU(3),β ) ≥ c |β|−6 exp 32 |β| .
4


Finally, we classify the single-plaquette local maxima of Re Tr(U ) across the classical compact
matrix Lie groups, identifying N = 4 → N = 5 as the exact threshold for strict single-plaquette
center false vacua:
Theorem 1.6 (Classification of Single-Plaquette Local Maxima). Let G be any of the groups
U(1), U(N ), SU(N ), SO(N ), or Sp(N ), and consider f (U ) := Re Tr(U ) on G.
(a) For G ∈ {U(1), U(N ), SO(N ), Sp(N ), SU(2), SU(3), SU(4)}, the identity I is the unique local
maximum of f on G. At G = SU(4), ∆YM
= 0 and the center elements ±iI4 are degenerate
4
cubic saddles: along U (t) = i diag(eit , eit , eit , e−3it ) ∈ SU(4), Re Tr(U (t)) = −4 sin3 t.
(b) For G = SU(N ) with N ≥ 5, the local maxima of f are precisely the center elements e2πim/N IN
with integer |m| < N/4, all of which are strict non-degenerate local maxima.
Remark 1.7 (Scope and Open Problems). Theorem 1.6 separates single-plaquette metastability into
YM
2
two distinct regimes: for SU(N ) (N ≥ 5), exponential blow-up CP (wβ ) ≥ cN β −(N +3)/2 eN β∆N
already occurs on a single plaquette (and hence in axial gauge on free-boundary boxes), whereas
for U(1), SU(2), SU(3), SU(4), U(N ), SO(N ), and Sp(N ) the single-plaquette potential Re Tr(U )
has a unique local maximum at I and no metastable center well (with SU(4) exhibiting degenerate
cubic saddles ±iI4 yielding fixed-L β 1/3 growth in [10]). Two principal open problems remain:
(1) closing the exponent gap between ON (β) (Theorem 1.4) and ON (β 2 log β) (Theorem 1.2) for
SU(N ), N ≥ 5; and (2) determining whether the optimal volume-uniform constant CLS (µL,G,β )
on the periodic torus ΛL grows polynomially or exponentially in β > 0 for the false-vacuum-free
groups U(1), SU(2), SU(3), SU(4), U(N ), SO(N ), and Sp(N ).

2

Zero-Ricci Extension: Proof of Theorem 1.1

2.1

Riemannian Glauber-Sweep Tensorization

We first record the standard entropy-duality covariance bound derived from LSI via Herbst’s
argument [6, 2], stated with no curvature hypotheses.
Lemma 2.1 (Covariance Inequality from LSI Alone). Let (M, g) be a compact connected Riemannian manifold and let ν be a probability measure on M satisfying Entν (h2 ) ≤ ρ2 ν(|∇h|2 ) for
some ρ > 0 and all smooth h : M → R. Then for every smooth f : M → (0, ∞) and every smooth
ϕ : M → R with ∥∇ϕ∥∞ ≤ LLip ,
q
2LLip q
2
Covν (f , ϕ) ≤
ν(f ) ν(|∇f |2 ).
ρ

(10)

2

Proof. By scaling f 7→ f / R ν(f 2 ) and shifting ϕ 7→ ϕ − ν(ϕ), assume ν(f 2 ) = 1 and ν(ϕ) = 0.
For λ > 0, set F (λ) := log eλϕ dν and hλ := eλϕ/2 . Then Entν (h2λ ) = eF (λ) (λF ′ (λ) − F (λ)) and
p

2

ν(|∇hλ |2 ) = λ4
d
dλ (F (λ)/λ) ≤

R

|∇ϕ|2 eλϕ dν ≤

L2Lip

λ2 L2Lip F (λ)
.
e
4

Applying LSI to hλ and dividing by λ2 eF (λ) gives

′
2ρ . Since limλ↓0 F (λ)/λ = F (0) = ν(ϕ) = 0, integrating yields F (λ) ≤
all λ > 0. By Young’s inequality ab ≤ a log a − a + eb with a = f 2 and b = λϕ − F (λ),

Z

λ

f 2 ϕ dν ≤ Entν (f 2 ) + F (λ) ≤ Entν (f 2 ) +

L2Lip λ2
.
2ρ

Optimizing over λ > 0 (and repeating with −ϕ) gives | f 2 ϕ dν| ≤ LLip
R

L2Lip λ2
for
2ρ

q

2
2
ρ Entν (f )

≤

2LLip p
ν(|∇f |2 ).
ρ

Theorem 2.2 (Riemannian Product Glauber-Sweep LSI Criterion). Let (M1 , g1 ), . . . , (Mk , gk )
be compact connected Riemannian manifolds with normalized Riemannian volume measures dsi ,
5


and let µ̄(ds) = Z −1 e−H̄(s) ki=1 dsi be a smooth probability measure on M = ki=1 Mi (constant
rescaling of dsi , such as normalized Haar measure on a Lie group, leaves µ̄ and all conditional
laws invariant). Suppose there exist ρ0 > 0 and symmetric constants cij = cji ≥ 0 (i ̸= j) such
that:
Q

Q

(i) For every i ∈ {1, . . . , k} and every s−i ∈
satisfies LSI with constant 1/ρ0 ;

j̸=i Mj , the one-site conditional measure µ̄i (· | s−i )

Q

(ii) For every i ̸= j and every s ∈ M , ∥∇i ∇j H̄(s)∥op := sup|ei |=|ej |=1 |ei (ej H̄)(s)| ≤ cij ;
(iii) η := max1≤i≤k

1
j̸=i cij < 2 ρ0 .

P

Then µ̄ satisfies a global log-Sobolev inequality with constant (ρ0 − 2η)−1 , i.e., for all smooth
f : M → R,
k
X
2
2
Entµ̄ (f ) ≤
µ̄(|∇i f |2 ).
(11)
ρ0 − 2η i=1
Proof. By replacing f with f 2 + ε2 (which satisfies |∇i f 2 + ε2 | ≤ |∇i f |) and letting ε ↓ 0 at
the end, we may assume f ∈ C ∞ (M
) satisfies f ≥ ε > 0. For each i ∈ {1,
p . . . , k}, define the
R
′
′
conditional expectation Ei (h)(s) := Mi h(si , s−i ) µ̄i (dsi | s−i ) and set gi := Ei (f 2 ) ≥ ε. Clearly
∇i gi = 0.
Fix j ̸= i and s ∈ M , and let e∗j ∈ Tsj Mj be a unit vector achieving |∇j gi (s)| = e∗j gi (s).
Differentiating under the integral sign gives
p

p

e∗j Ei (f 2 )(s) = Ei (2f e∗j f )(s) − Covµ̄i (·|s−i ) f 2 , e∗j H̄ .


As a function of s′i ∈ Mi , ϕ(s′i ) := (e∗j H̄)(s′i , s−i ) satisfies |∇i ϕ(s′i )| ≤ ∥∇i ∇j H̄∥op ≤ cij . Applying
Cauchy–Schwarz
p to the first term andpLemma 2.1 to the second (with ρ = ρ0 and LLip = cij ), and
dividing by 2 Ei (f 2 )(s), the factor Ei (f 2 )(s) cancels identically:
|∇j gi (s)| ≤

q

Ei (|∇j f |2 )(s) +

cij q
Ei (|∇i f |2 )(s)
ρ0

(∀j ̸= i).

Set vj (h) := (µ̄(|∇j h|2 ))1/2 . Taking the L2 (µ̄) norm via Minkowski’s inequality and µ̄-invariance
of Ei yields
cij
vi (gi ) = 0,
vj (gi ) ≤ vj (f ) +
vi (f ) (j ̸= i).
(12)
ρ0
q

Now perform one full sequential sweep f (0) := f , f (r) := Er ((f (r−1) )2 ) for r = 1, . . . , k, and
denote ui := vi (f (i−1) ) (1 ≤ i ≤ k). By the chain rule for entropy and one-site LSI(ρ0 ),
Entµ̄ (f 2 ) − Entµ̄ (f (k) )2


=

k

X

µ̄ Entµ̄i (·|s−i ) (f (i−1) )2


≤

i=1

2
∥u∥22 .
ρ0

(13)

Let K be the symmetric nonnegative k × k matrix with Kii = 0 and Kji = cij /ρ0 (j ̸= i), and
split K = AL + AU into its strictly lower- and strictly upper-triangular parts. By (12), before site
j is updated each i < j contributes at most Kji ui to coordinate j, whereas after site j is reset to
zero each i > j contributes at most Kji ui . Thus entrywise,
u ≤ v(f (0) ) + AL u,

v(f (k) ) ≤ AU u.

Set α := η/ρ0 < 12 . Since 0 ≤ AL , AU ≤ K entrywise and every row and column sum of K is at
most α, Schur’s test gives ∥AL ∥2→2 ≤ α and ∥AU ∥2→2 ≤ α. Taking Euclidean norms yields
∥u∥2 ≤

1
∥v(f (0) )∥2 ,
1−α

∥v(f (k) )∥2 ≤ γ ∥v(f (0) )∥2 ,
6

γ :=

α
∈ [0, 1).
1−α


Iterating the full sweep T times (h(0) = f , h(T +1) = (h(T ) )(k) ), we have ∥v(h(T ) )∥2 ≤ γ T ∥v(f )∥2 →
0. Since M is compact and connected and µ̄ has a smooth strictly positive density, µ̄ satisfies
a qualitative (possibly k-dependent) Poincaré inequality Varµ̄ (h) ≤ CP (µ̄)∥v(h)∥22 . Because
ε ≤ h(T ) ≤ ∥f ∥∞ , the elementary inequality Entµ̄ (h2 ) ≤ ε−2 Varµ̄ (h2 ) ≤ 4ε−2 ∥f ∥2∞ Varµ̄ (h) forces
Entµ̄ ((h(T ) )2 ) → 0 as T → ∞. Summing (13) over T ≥ 0 and using (1 − α)2 − α2 = 1 − 2α (Lean:
sweep_denom_identity) gives
Entµ̄ (f 2 ) ≤

2.2

∞
X
2
2
2
γ 2T ∥v(f )∥22 =
∥v(f )∥22 =
∥v(f )∥22 .
2
2
2
ρ0 (1 − α) T =0
ρ0 ((1 − α) − α )
ρ0 − 2η

Block Disintegration, Cross-Hessian Bound, and Proof of Theorem 1.1

Let cLie (G) := sup∥X∥=∥Y ∥=1 ∥[X, Y ]∥ be the Lie-bracket norm of (g, ⟨·, ·⟩). Note that cLie (U(1)) =
√
0, cLie (SU(2)) = 2, and for every closed subgroup G ⊆ U(d) with Hilbert–Schmidt metric,
cLie (G) ≤ 2 by submultiplicativity ∥[X, Y ]∥HS ≤ ∥XY ∥HS + ∥Y X∥HS ≤ 2∥X∥HS ∥Y ∥HS .
Lemma 2.3 (Cross-Hessian Bound on Group Words). Let ψ ∈ C ∞ (G) and W (U1 , . . . , UP ) =
U1ϵ1 · · · UPϵP with ϵl ∈ {+1, −1}. For every pair of distinct indices 1 ≤ a < b ≤ P ,
∥∇a ∇b (ψ ◦ W )∥op ≤ ∥ Hess ψ∥∞ +

1
cLie (G) ∥∇ψ∥∞ .
2

(14)

Proof. Since inversion U 7→ U −1 is an isometry of a bi-invariant metric, we may assume ϵl = +1
for all l. For unit Xa , Xb ∈ g, consider W (s, t) = U1 · · · (Ua esXa ) · · · (Ub etXb ) · · · UP = W0 esZa etZb ,
where Za = Ad(Ua+1 ···UP )−1 (Xa ) and Zb = Ad(Ub+1 ···UP )−1 (Xb ) are unit vectors in g by biinvariance. Differentiating first in t at t = 0 gives (∇Zb ψ)(W0 esZa ), and then in s at s = 0
gives (∇Za ∇Zb ψ)(W0 ). Since the Levi-Civita connection of a bi-invariant metric satisfies ∇LC
Za Zb =
1
1
2 [Za , Zb ] for left-invariant vector fields, we have ∇Za ∇Zb ψ = Hess ψ(Za , Zb ) + 2 ∇[Za ,Zb ] ψ, from
which (14) follows immediately.
Lemma 2.4 (Dual-Tree Block Disintegration and Spike Cancellation). Let B be any simply
connected planar union of nB ≥ 1 positively oriented plaquettes with simple boundary cycle ∂B, let
TB∗ be a spanning tree of the dual graph of plaquettes in B, let IB be the set of nB − 1 primal edges
crossing TB∗ , and let SB = EB \ IB be the remaining edges of B. For any smooth class density
w : G → (0, ∞),
Z
Y

GIB

w(Up )

p⊂B

Y

dUe = w∗nB W∂B (s) ,


(15)

e∈IB

where W∂B (s) is the positively oriented product of the boundary edges ∂B ⊂ SB (in particular,
every interior spike edge e ∈ SB \ ∂B cancels identically).
Proof. We induct on the number of faces k = |V (TB∗ )| of a dual tree T ∗ whose primal faces carry
class densities fv (v ∈ V (T ∗ )) with positively oriented boundary words Wv . For k = 1, IB = ∅
and the statement is immediate. For k ≥ 2, choose a leaf v1 of T ∗ connected to its unique
neighbor v2 across a primal edge u ∈ IB . Because both faces are positively oriented, u appears
once with exponent +1 in Wv1 and once with exponent −1 in Wv2 . By cyclic invariance of class
functions, write Wv1 = Au and Wv2 = u−1 B (where A, B do not contain u). Substituting v = Au
(left-invariance of Haar measure) gives
Z
G

−1

fv1 (Au) fv2 (u

B) du =

Z
G

fv1 (v) fv2 (v −1 AB) dv = (fv1 ∗ fv2 )(AB),

which is again a class density evaluated on the merged positively oriented boundary word AB of
the union of the two faces, with u eliminated and T ∗ \ {v1 } a tree on k − 1 vertices. Iterating
nB − 1 times merges all nB plaquettes of B into a single face bounded by ∂B together with the
7


interior edges SB \ ∂B. By planar duality, adjoining one dual edge from TB∗ to the outer face of B
produces a dual spanning tree of the planar graph of B, whose complement in EB is therefore a
primal spanning tree; since ∂B is a single cycle containing that outer-crossing edge, deleting ∂B
shows that SB \ ∂B is a forest attached to ∂B. Hence each spike edge e ∈ SB \ ∂B is traversed
once in each direction along the merged boundary word, canceling freely in G and reducing the
word to W∂B (s).
Proof of Theorem 1.1. By Rothaus [11], every compact connected Lie group G equipped with
a bi-invariant metric has a strictly positive Haar log-Sobolev constant ρLSI (G) > 0 (explicitly
ρLSI (U(1)) = 1 by Weissler [14] and ρLSI (SU(N )) ≥ N/2 by Bakry–Émery [2]). Set w(U ) :=
z −1 eΦ(U ) and OΦ := osc(Φ) = sup Φ − inf Φ.
Step 1 (General-(G, Φ) Doeblin C 2 decay): Because w(U ) ≥ e−OΦ on G, set rD := 1 − 12 e−OΦ ∈
(0, 1) and write w = (1 − rD ) + rD v, where v := (w − 12 e−OΦ )/rD > 0 is a smooth probability
density on G. Adopting the convention f ∗0 = δI , induction on k ≥ 1 using 1 ∗ f = f ∗ 1 = 1 yields
k−1 ∗(k−1)
w∗k − 1 = rD
v
∗ (w − 1). Since left-invariant derivatives satisfy ∇X (f ∗ g) = f ∗ (∇X g)
and convolution by the probability density v ∗(k−1) contracts L∞ , for all k ≥ 1,
max ∥w∗k − 1∥∞ , ∥∇w∗k ∥∞ , ∥ Hess w∗k ∥∞


(16)

k−1
≤ M rD
,

where M := max(∥w − 1∥∞ , ∥∇w∥∞ , ∥ Hess w∥∞ ) < ∞ depends only on (G, Φ) (and is uniformly
bounded whenever OΦ , ∥∇Φ∥∞ , ∥ Hess Φ∥∞ are uniformly bounded).
Choose an integer m ≥ 1 large enough that for n := m2 and every k ≥ n:
∥w

∗k

1
− 1∥∞ ≤ ,
7

1
16m ∥ Hess log w ∥∞ + cLie (G)∥∇ log w∗k ∥∞
2


∗k


≤

1
ρLSI (G).
8

(17)

2

m −1
This is achievable because mrD
→ 0 as m → ∞ and ∥w∗k − 1∥∞ ≤ 17 implies w∗k ∈ [ 67 , 87 ],
∗k 2
bounding ∥∇ log w∗k ∥∞ ≤ 67 ∥∇w∗k ∥∞ and ∥ Hess log w∗k ∥∞ ≤ 76 ∥ Hess w∗k ∥∞ + 49
36 ∥∇w ∥∞ .
2
Step 2 (Block decomposition and marginal LSI): If L < 2m, the torus ΛL has L < 4n plaquettes; Haar tensorization and Holley–Stroock perturbation [5] immediately yield CLS (µL,G,Φ ) ≤
2
ρLSI (G)−1 eOΦ L ≤ ρLSI (G)−1 e4OΦ n .
Assume now L ≥ 2m. Write L = qm + r0 with q = ⌊L/m⌋ ≥ 2 and 0 ≤ r0 < m, and
partition Z/LZ into q intervals of lengths in {m, . . . , 2m − 1}. This partitions ΛL into nonself-touching rectangular blocks B of side lengths m1 , m2 ∈ [m, 2m − 1], each having area
nB = m1 m2 ∈ [n, 4n), perimeter PB = 2(m1 + m2 ) ≤ 8m − 4, and |SB | = nB + m1 + m2 + 1 ≤ 9n
skeleton edges (Lean: rect_block_area_upper, rect_block_perimeter_bound, rect_block_
skeleton_edges_bound).
F
Applying Lemma 2.4 independently on each block B with I = B IB and S = EL+ \ I
N
disintegrates µL,G,Φ (ds dx) = µ̄(ds) νs (dx) with νs = B νB,s and


Y

µ̄(ds) ∝ exp −H̄(s)

dse ,

H̄(s) := −

e∈S

X

ψnB W∂B (s) ,


ψk := log w∗k .

B

Interior spike edges in S \ B ∂B cancel in every W∂B (s) and hence form an independent Haar
S
product factor in µ̄ with LSI rate ρLSI (G). Each boundary edge e ∈ B ∂B belongs to exactly
two distinct blocks B1 , B2 and appears once in each reduced word W∂Bi . Because w∗nB ∈ [ 67 , 87 ],
8/7
we have oscse H̄ ≤ 2 log 6/7
= 2 log 43 , so Holley–Stroock gives a uniform one-site conditional LSI
S

9
rate ρ0 ≥ e−2 log(4/3) ρLSI (G) = 16
ρLSI (G) (Lean: holley_stroock_one_seventh). Summing (14)
over the at most 2(Pmax − 1) ≤ 16m block-edge pairs (B, e′ ) (B ∋ e, e′ ∈ ∂B \ {e}, counted
with multiplicity across the two blocks sharing e; Lean: rect_block_neighbor_count_bound),
P
condition (17) yields η = maxe e′ ̸=e ce,e′ ≤ 81 ρLSI (G). By Theorem 2.2 (and Lean: sweep_lsi_
constant_le_four),

CLS (µ̄) ≤

1
16
≤
ρLSI (G)−1 < 4 ρLSI (G)−1 .
ρ0 − 2η
5
8

(18)


Step 3 (Master disintegration bound): On each block B, Haar tensorization and Holley–Stroock
N
give CLS (νB,s ) ≤ ρLSI (G)−1 K with K := e4OΦ n . By tensorization across blocks, νs = B νB,s
+
satisfies both LSI and p
Poincaré with constant ρLSI (G)−1 K. Let F : GEL → R be smooth, and
for ζ > 0 set Gζ (s) := νs (F 2 ) + ζ. Fix e ∈ S, let Re be the union of the (at most two) blocks
P
containing e (Rec its complement), and let HRe := − p⊂Re Φ(Up ), so ∥∇e HRe ∥∞ ≤ 2∥∇Φ∥∞ (as
e lies in two plaquettes). Since νs = νRec ,s ⊗ νRe ,s and ∇e HRe depends only on variables in Re ,
differentiating along a unit vector ve∗ ∈ g realizing |∇e Gζ (s)| gives


ve∗ νs (F 2 ) = νs (2F ve∗ F ) − νRec ,s CovνRe ,s F 2 , ϕe


ϕe := ve∗ HRe .

,

Writing F̄ := νRe ,s (F ) and noting |ϕe − νRe ,s (ϕe )| ≤ 2∥ϕe ∥∞ ≤ 4∥∇Φ∥∞ , Cauchy–Schwarz yields
CovνRe ,s (F 2 , ϕe ) = νRe ,s (F − F̄ )(F + F̄ )(ϕe − νRe ,s (ϕe ))


≤ 4∥∇Φ∥∞ VarνRe ,s (F )

1/2

νRe ,s ((F + F̄ )2 )

1/2

νRe ,s (|∇IRe F |2 )

≤ 8∥∇Φ∥∞ ρLSI (G)−1 K

1/2
1/2

νRe ,s (F 2 )

1/2

,

where we used νRe ,s ((F + F̄ )2 ) ≤ 4νRe ,sp
(F 2 ) and the Poincaré inequality for νRe ,s . Applying
Cauchy–Schwarz over νRec ,s , dividing by 2 νs (F 2 ) + ζ, and squaring via (a + b)2 ≤ 2a2 + 2b2 gives
|∇e Gζ (s)|2 ≤ 2 νs (|∇e F |2 ) + 32 ρLSI (G)−1 K ∥∇Φ∥2∞ νs (|∇IRe F |2 ).
Summing over e ∈ S, each internal edge i ∈ IB appears once for every e ∈ SB (at most
|SB | ≤ 9n times). Taking µ̄-expectations, letting ζ ↓ 0, and combining Entµ (F 2 ) = µ̄(Entνs (F 2 )) +
Entµ̄ (νs (F 2 )) with (18) (which contributes 2CLS (µ̄) ≤ 8ρLSI (G)−1 , hence 4 · 32 · 9 = 1152; Lean:
disintegration_explicit_coeffs) yields


CLS (µL,G,Φ ) ≤ ρLSI (G)−1 8 + 1 + 1152 ρLSI (G)−1 ∥∇Φ∥2∞ n K ,


(19)

2

uniformly for all L ≥ 1 (since L2 < 4n implies eOΦ L ≤ K when L < 2m).

3

Single-Exponential Bounds via Global Heat-Kernel Minorization

3.1

Universal Minorization and Proof of Theorem 1.2

Let G ⊆ U(d) be a closed connected matrix Lie group of dimension D = dim G equipped with
the Hilbert–Schmidt bi-invariant metric ⟨X, Y ⟩ = Tr(X † Y ) and geodesic distance dG . Let pt (U )
(t > 0) beR the heat kernel on G for ∂t pt = ∆G pt , normalized with respect to Haar probability
measure ( G pt (U ) dU = 1, with pt |t=0 = δI ), and let λ1 (G) > 0 be the first nonzero eigenvalue of
−∆G .
Lemma 3.1 (Global Quadratic Upper Bound on the Wilson Potential). For every closed connected
subgroup G ⊆ U(d) and every U ∈ G,
d − Re Tr(U ) ≤

1
dG (U, I)2 .
2

(20)

Moreover, if G = SU(N ) with N odd and ζ := eiπ(1−1/N ) ∈ Z(SU(N )), then for every V ∈ SU(N ),
Re Tr(ζV ) − Re Tr(ζIN ) ≤

9

1
d
(V, IN )2 .
2 SU(N )

(21)


Proof. Because G is compact, connected, and equipped with a bi-invariant metric, exp : g → G is
surjective and every minimizing geodesic from I to U has the form γ(t) = etX (t ∈ [0, 1]) with
X ∈ g and ∥X∥HS = dG (U, I). Let iθ1 , . . . , iθd (θj ∈ R) be the eigenvalues of the skew-Hermitian
P
matrix X. Then U = eX has eigenvalues eiθj and ∥X∥2HS = dj=1 θj2 . Since 1 − cos θ ≤ 21 θ2 for all
θ ∈ R,
d
d
X
1X
1
d − Re Tr(U ) =
(1 − cos θj ) ≤
θj2 = dG (U, I)2 .
2
2
j=1
j=1
For (21), write V = eX with X ∈ su(N ) and ∥X∥HS = dSU(N ) (V, IN ), so N
j=1 θj = 0. Setting
α := π/N , the function g(θ) := cos α − cos(α − θ) + θ sin α satisfies g(0) = g ′ (0) = 0 and
g ′′ (θ) = cos(α − θ) ≤ 1 on R, hence g(θ) ≤ 12 θ2 everywhere. Since cos(π − α + θj ) = − cos(α − θj )
P
and θj = 0,
P

Re Tr(ζV )−Re Tr(ζIN ) =

N
X

cos α−cos(α−θj ) =


j=1

N
X

g(θj ) ≤

j=1

N
1
1X
θj2 = dSU(N ) (V, IN )2 .
2 j=1
2

Lemma 3.2 (C 2 Heat-Kernel Bounds on Compact Lie Groups). There exist constants
C1 (G), C2 (G) > 0 depending only on G such that:
(a) For all t ∈ (0, 1], ∥pt ∥C 2 (G) := max(∥pt ∥∞ , ∥∇pt ∥∞ , ∥ Hess pt ∥∞ ) ≤ C1 (G) t−D/2−1 .
(b) For all t ≥ 2, ∥pt − 1∥C 2 (G) ≤ C2 (G) e−λ1 (G)(t−2) .
Proof. Every compact connected Lie group with a bi-invariant metric has RicG ≥ 0, so by Li–
Yau [8, Corollary 3.1] (rescaled by the constant factor VolRiem (G) to Haar probability measure,
with VolHaar (B√t (I)) ≍G tD/2 on (0, 1]), pt (I) ≤ C0 (G) t−D/2 for t ∈ (0, 1]. For (a), write
pt = pt/2 ∗ pt/2 . Then ∥pt ∥∞ ≤ ∥pt/2 ∥2L2 = pt (I) ≤ C0 t−D/2 . By spectral integration by parts
using xe−x ≤ e−1 (x = λt/2 ≥ 0),
∥∇pt/2 ∥2L2 (G) = ⟨pt/2 , (−∆G )pt/2 ⟩L2 =

X

λ e−λt dim Vλ ≤

λ>0

2 X −λt/2
2
e
dim Vλ ≤
p (I).
et λ>0
et t/2

For unit left-invariant X, Y ∈ g, ∇X pt = pt/2 ∗(∇X pt/2 ), giving ∥∇X pt ∥∞ ≤ ∥pt/2 ∥L2 ∥∇X pt/2 ∥L2 ≤
Ct−D/2−1/2 . Since pt/2 is central (pt/2 (xesX z −1 ) = pt/2 (z −1 xesX )), differentiating (pt/2 ∗∇Y pt/2 )(x)
along X yields
Z
(∇X ∇Y pt )(x) =

G

(∇X pt/2 )(z −1 x) (∇Y pt/2 )(z) dz,

2
whence |∇X ∇Y pt (x)| ≤ ∥∇pt/2 ∥2L2 ≤ et
pt/2 (I) ≤ Ct−D/2−1 . Using Hess pt (X, Y ) = ∇X ∇Y pt −
1
2 ∇[X,Y ] pt completes (a).
R
R
For (b), write pt −1 = (p1 −1)∗(pt−1 −1) for t ≥ 2. Since p1 is central, G ∇X p1 = G ∇X ∇Y p1 =
0, so (∇X p1 ) ∗ pt−1 = (∇X p1 ) ∗ (pt−1 − 1) and similarly for ∇X ∇Y p1 . Cauchy–Schwarz and the
spectral gap ∥pt−1 − 1∥L2 ≤ e−λ1 (G)(t−2) ∥p1 − 1∥L2 yield (b).

Proposition 3.3 (Global Heat-Kernel Minorization for β ≥ 1). Under the hypotheses of Theorem 1.2, there exists p0 = p0 (G) ∈ (0, 21 ] independent of β such that for all β ≥ 1 and t0 := (4κβ)−1 ,
wβ (U ) = p0 pt0 (U ) + (1 − p0 ) vβ (U )

(∀U ∈ G),

(22)

where vβ is a smooth central probability density on G with ∥vβ ∥C 2 (G) ≤ C3 (G) β D/2+2 .
−1 −κβ(d−Re Tr(U ))
Proof. Write wβ (U ) = z̃G,β
e
where z̃G,β = G e−κβ(d−Re Tr(V )) dV . Because d −
1
2
Re Tr(V ) = 2 ∥V −I∥HS vanishes solely at V = I with non-degenerate quadratic growth 12 dG (V, I)2 +

R

10


O(d4G ) near I and strictly positive minimum m0 (G) > 0 outside a small geodesic ball Br0 (I),
Gaussian integration on Br0 (I) together with (20) yields constants c1 (G), c2 (G) > 0 such that
c1 (G) (κβ)−D/2 ≤ z̃G,β ≤ c2 (G) (κβ)−D/2

(∀β ≥ 1).

(23)

Since RicG ≥ 0, the Li–Yau Gaussian upper bound [8, Theorem 3.2 & Corollary 3.1] for ∂t pt = ∆G pt
(with parameter ε = 1, giving denominator 4(1 + ε)t = 8t, and VolHaar (B√t (I)) ≍G tD/2 on (0, 1])
provides CLY (G) > 0 such that for all t ∈ (0, 1] and all U ∈ G,
−D/2

pt (U ) ≤ CLY (G) t

dG (U, I)2
exp −
8t

!

.
2

Choosing t0 = (4κβ)−1 ∈ (0, 41 ] matches the quadratic exponent via Lemma 3.1: dG (U,I)
=
8t0
κβ
2
2 dG (U, I) ≥ κβ(d − Re Tr(U )) (Lean: heat_kernel_timescale_match). Using (23),
pt0 (U ) ≤ CLY (G) 2D (κβ)D/2 e−κβ(d−Re Tr(U )) ≤ CLY (G) 2D c2 (G) wβ (U ).
Setting p0 (G) := min( 12 , (CLY (G)2D c2 (G))−1 ) ∈ (0, 12 ] makes vβ := (wβ − p0 pt0 )/(1 − p0 ) ≥ 0 a
′ β D/2+2 , while Lemma 3.2(a) gives
smooth central probability density. By (23), ∥wβ ∥C 2 (G) ≤ CG
∥pt0 ∥C 2 (G) ≤ C1 (G)(4κβ)D/2+1 ; hence ∥vβ ∥C 2 (G) ≤ C3 (G)β D/2+2 .
Proof of Theorem 1.2. On the compact interval |β| ≤ 1, the quantities OΦβ , ∥∇Φβ ∥∞ ,
∥ Hess Φβ ∥∞ , and hence M, rD , m in (16)–(17) are uniformly bounded, so Theorem 1.1 yields
sup|β|≤1, L≥1 CLS (µL,G,β ) ≤ C(G) < ∞.
Case 1 (β ≥ 1): Expanding (22) by the binomial theorem (with pt |t=0 = δI , vβ∗0 = δI ) gives
wβ∗k − 1

=

k
X
k
j=0

j

!

∗(k−j)

pj0 (1 − p0 )k−j pjt0 ∗ vβ

−1 .


p0 k
1
1
9
Set j∗ := ⌊ 12 p0 k⌋. Whenever k ≥ 18κβ
p0 , we have j∗ > 2 p0 k − 1, so j∗ t0 > 8κβ − 4κβ ≥ 4 −
1
4

∗(k−j)

= 2. For j ≥ j∗ , centrality of pjt0 and C 2 -contraction under convolution by vβ

give

p k

0 −2)
∗(k−j)
−λ (G)( 8κβ
∥pjt0 ∗ vβ
− 1∥C 2 (G) ≤ ∥pjt0 − 1∥C 2 (G) ≤ C2′ (G)e 1
(Lemma 3.2(b), with C2′ (G) :=
C2 (G)eλ1 (G)/4 ). For j < j∗ , k − j > 21 k ≥ 1 (since p0 ≤ 21 ), so derivatives fall on one factor
∗(k−j)
vβ and ∥pjt0 ∗ vβ
− 1∥C 2 (G) ≤ ∥vβ − 1∥C 2 (G) ≤ C3′ (G)β D/2+2 . By the Chernoff bound
1
P(Bin(k, p0 ) < 12 p0 k) ≤ e− 8 p0 k , every k ≥ 18κβ
p0 satisfies
1

∥wβ∗k − 1∥C 2 (G) ≤ C3′ (G) β D/2+2 e− 8 p0 k + C2′ (G) e

−λ1 (G)

p0 k
−2
8κβ


.

(24)

q

+
2
Choosing A+
G > 0 sufficiently large, m := ⌈ AG β log(2 + β)⌉ (n = m ) satisfies (17) for all k ≥ n.
√
Substituting n = OG (β log(2 + β)), OΦ = 2κdβ, and ∥∇Φ∥∞ ≤ κ dβ into (19) gives (4) uniformly
in L ≥ 1.
Case 2 (β ≤ −1 with −I ∈ G): For G ∈ {U(1), U(N ), SU(2k), SO(2k), Sp(N )}, wβ (U ) =
∗2 . For every k ≥ 2, setting r := ⌊k/2⌋ gives either w ∗k = w ∗2r (even
w|β| (−U ) implies wβ∗2 ≡ w|β|
β
|β|
∗2r (odd k), so by centrality of w and C 2 -contraction, ∥w ∗k − 1∥
k) or wβ∗k = wβ ∗ w|β|
β
C 2 (G) ≤
β
−
∗2r
∥w|β| − 1∥C 2 (G) . Thus (24) applies with k replaced by 2⌊k/2⌋ ≥ k − 1; choosing AG ≥ 2A+
G large

q

2
enough that m = ⌈ A−
G |β| log(2 + |β|)⌉ satisfies (17) (with factor 16m) for all k ≥ m yields (4).
Case 3 (β ≤ −1 for G = SU(N ), N ≥ 3 odd): Set b := |β| ≥ 1. We first classify the
global minima of Re Tr on SU(N ). Because Re Tr is conjugation-invariant and every U ∈ SU(N )
P
is conjugate to diag(eiθ1 , . . . , eiθN ) with N
j=1 θj ≡ 0 (mod 2π), any local minimum satisfies
sin θ1 = · · · = sin θN = λ, so θj ∈ {α, π − α} for some α ∈ [− π2 , π2 ]. Since N is odd, cos α = 0

11


is impossible (±iIN ∈
/ SU(N ) as iN = ±i ̸= 1). Thus cos α > 0. If r angles equal α (where
cos θj = + cos α > 0) and N − r equal π − α (where cos θj = − cos α < 0), then the second
P
P
δθj = 0 is − cos θj (δθj )2 : if r ≥ 2, δθ = (1, −1, 0, . . . , 0) on two αvariation of Re Tr on
angles gives −2 cos α < 0; if r = 1, δθ = (N − 1, −1, . . . , −1) gives −(N − 1)(N − 2) cos α < 0
(since N ≥ 3). Hence every local minimum has r = 0, i.e., all eigenangles equal θj ≡ 2πl
N
2πl
(U = e2πil/N IN ∈ Z(SU(N ))) with cos 2πl
N < 0. Among these, N cos N is uniquely minimized
at l = N 2±1 , giving the two isolated global minima ζIN and ζ −1 IN (ζ := eiπ(1−1/N ) ) with value
−N cos(π/N ) and strictly positive Hessian cos(π/N ) g > 0 on su(N ).
Consequently, Ψ(V ) := Re Tr(V ) + N cos(π/N ) ≥ 0 vanishes solely at {ζIN , ζ −1 IN } with
non-degenerate quadratic growth near each point and a strictly positiveR minimum outside
−1
Br0 (ζIN ) ∪ Br0 (ζ −1 IN ). Writing wβ (V ) = z̃N,−b
e−N bΨ(V ) with z̃N,−b = SU(N ) e−N bΨ(U ) dU ,
Gaussian integration on the two balls Br0 (ζ ±1 IN ) together with (21) yields
c′1 (N ) (N b)−D/2 ≤ z̃N,−b ≤ c′2 (N ) (N b)−D/2

(∀b ≥ 1).

By Lemma 3.1 (21) (and complex conjugation for ζ −1 ) combined with the Li–Yau bound at
t0 = (4N b)−1 , there exists p′0 (N ) ∈ (0, 21 ] independent of b ≥ 1 such that wβ (ζV ) ≥ p′0 (N )pt0 (V )
and wβ (ζ −1 V ) ≥ p′0 (N )pt0 (V ) for all V ∈ SU(N ). Pairing these in the convolution integral (where
ζ · ζ −1 = IN cancels) yields
wβ∗2 (U )

=

Z
SU(N )

wβ (ζV ) wβ (ζ −1 V −1 U ) dV ≥ p′0 (N )

2

(pt0 ∗ pt0 )(U ) = q0 p2t0 (U ),

where q0 := (p′0 (N ))2 ∈ (0, 41 ]. Defining ṽβ := (wβ∗2 − q0 p2t0 )/(1 − q0 ) ≥ 0 gives a smooth central
1
probability density with ∥ṽβ ∥C 2 ≤ 1−q
(∥wβ ∥C 2 + q0 ∥p2t0 ∥C 2 ) ≤ C̃3 (N ) bD/2+2 (using ∥wβ∗2 ∥C 2 ≤
0
∥wβ ∥C 2 ≤ CN bD/2+2 and Lemma 3.2(a) for 2t0 ≤ 12 ). Expanding wβ∗2r = (q0 p2t0 + (1 − q0 )ṽβ )∗r
b
1
9
1
9
1
exactly as in (24) (for r ≥ 9N
q0 and N ≥ 3, ⌊ 2 q0 r⌋ · 2t0 > 4 − 2N b ≥ 4 − 6 > 2), and bounding
∗(2r+1)

odd k = 2r + 1 via ∥wβ
b
k ≥ 18N
q0 + 1,

∥wβ∗k − 1∥C 2 (SU(N ))

≤

− 1∥C 2 = ∥wβ ∗ (wβ∗2r − 1)∥C 2 ≤ ∥wβ∗2r − 1∥C 2 , we obtain for all

1
C̃3′ (N ) bD/2+2 e− 8 q0 ⌊k/2⌋

−λ1 (SU(N ))
+ C2′ (N ) e


q0 ⌊k/2⌋
−2
4N b

.

(25)

q

−
Choosing A−
SU(N ) > 0 sufficiently large so that m = ⌈ ASU(N ) b log(2 + b)⌉ satisfies (17) for all

k ≥ m2 and substituting into (19) completes the proof of (4) for all β ∈ R.

3.2

Riccati Bessel Proof and Proof of Corollary 1.3

Lemma 3.4 (Riccati Proof of the Amos Bessel Ratio Bound [1, 12]). For every integer k ≥ 0
and every x > 0, the modified Bessel ratio rk (x) := Ik+1 (x)/Ik (x) satisfies
x

rk (x) < uk (x) :=
k + 21 +

r

k + 12

2

+ x2

k + 12
x
<
≤
exp
−
x + k + 12
x + k + 21

!

.

(26)

k
′
′
Proof. Using Ik+1
(x) = Ik (x) − k+1
x Ik+1 (x) and Ik (x) = Ik+1 (x) + x Ik (x), direct differentiation
2
yields the Riccati ODE rk′ (x) = 1 − 2k+1
k (x) . By direct algebra (Lean integer-cleared
x rk (x) − r√
(2k+1)2 +4x2 −(2k+1)
form: riccati_nullcline_identity), uk (x) =
is the exact positive root
2x
2k+1
x
2
′
of 1 − x u − u = 0, and uk (x) > 0 for all x > 0. As x ↓ 0, rk (x) = 2k+2
+ O(x3 ) <
x
3
2k+1 + O(x ) = uk (x). At any hypothetical first crossing x0 > 0 where rk (x0 ) = uk (x0 ), we would
have rk′ (x0 ) = 0 < u′k (x√
0 ), a contradiction. Hence rk (x) < uk (x) for all x > 0; the remaining
inequalities follow from a2 + x2 > x and 1 − y ≤ e−y .

12


Proof of Corollary 1.3. For β = 0, CLS (µL,G,0 ) ≤ 1 < 9. Fix β ̸= 0 and write b := |β| > 0.
(a) G = U(1): Here ρLSI (U(1)) = 1, cLie (U(1)) = 0, OΦ = 2b, and ∥∇Φ∥∞ = b. The Fourier

P
jk Ij (b) k cos(jθ). By Lemma 3.4 (with r (b) < u (b) <
expansion is wβ∗k (θ) = 1 + 2 ∞
0
l
j=1 (±1)
I0 (b)
2b
−1/(2b+1) ),
2b+1 ≤ e

Q
Ij (b) k
k
j
−k/(2b+1) . Whenever q ≤ 1 (Lean: u1_
= j−1
l=0 rl (b) < q with q := e
10
I0 (b)

genfn_S0, u1_genfn_S1, u1_genfn_S2),
∥wβ∗k − 1∥∞ ≤

2q
≤ 3q,
1−q

∥(wβ∗k )′ ∥∞ ≤

2q
≤ 3q,
(1 − q)2

∥(wβ∗k )′′ ∥∞ ≤

2q(1 + q)
≤ 4q.
(1 − q)3

1
3
2
When q ≤ 25
, ∥wβ∗k − 1∥∞ ≤ 25
< 17 and ∥ψk′′ ∥∞ ≤ 76 (4q) + 49
36 (3q) ≤ 6q (Lean: u1_psi_hess_
margin). Thus (17) holds as soon as 16m · 6q = 96mq ≤ 81 , i.e., q ≤ (768m)−1 (Lean: u1_row_
m2
sum_coeff), which for k ≥ m2 is guaranteed by 2b+1
≥ log(768m). Setting x := 2b + 1 ≥ 1,
√
√
L1 := 12 + log(2 + b) ≥ 12, and m = m1 (β) = ⌈ xL1 ⌉ ≤ 2 xL1 , using log(12 + u) ≤ log 12 + u/12
gives


1
log(768m) ≤ log(1536) + 21 log 2 + 12 log 12 + 12 + 24
log(2 + b)

< 8.94 + 13
24 log(2 + b) < L1 ≤

m2
2b + 1
2

(Lean rational sum: explicit_log_margins_u1_su2). Substituting n = m1 (β)2 , K = e8bm1 , and
1152b2 m21 into (19) yields (a).
√
(b) G = SU(2): Under ⟨X,√
Y ⟩ = Tr(X † Y ), SU(2) is isometric√to S 3 ( 2) with Ric = g,
ρLSI (SU(2)) ≥ 1, cLie (SU(2)) = 2 < 32 , OΦ = 8b, and ∥∇Φ∥∞ ≤ 2 2 b. Since 2β Re Tr(U ) =
4β cos θ, the Peter–Weyl expansion is
wβ∗k (U )

∞
X

Ij+1 (4b)
= 1+
(±1) (j + 1)
I1 (4b)
j=1


jk

k

χj/2 (U ).

For any unit X ∈ su(2), dπj (X) has eigenvalues √i2 (j, j − 2, . . . , −j), so the von Neumann trace
inequality yields ∥χj/2 ∥∞ = j + 1, ∥∇χj/2 ∥∞ ≤ √12

Pj

r=0 |j − 2r| ≤

2
(j+1)
√ , and the sharp Hessian
2 2

norm ∥ Hess χj/2 ∥∞ = 12 jr=0 (j − 2r)2 = j(j+1)(j+2)
(Lean: su2_character_hess_trace_norm).
6
8b
1
−3/(8b+3)
By Lemma 3.4, rl (4b) < u1 (4b) < 8b+3 ≤ e
for all l ≥ 1, so with q := e−3k/(8b+3) ≤ 10
(Lean: su2_genfn_T0, su2_genfn_T1_rationalized, su2_genfn_T2_rationalized),
P

q(4 − 3q + q 2 )
≤ 6q,
(1 − q)3
q(8 − 5q + 4q 2 − q 3 )
√
∥∇wβ∗k ∥∞ ≤
≤ 5q,
2 2(1 − q)4

∥wβ∗k − 1∥∞ ≤

∥ Hess wβ∗k ∥∞ ≤

2q(1 + q)
≤ 9q.
(1 − q)5

1
6
When q ≤ 50
, ∥wβ∗k − 1∥∞ ≤ 50
< 17 , ∥∇ψk ∥∞ ≤ 6q, ∥ Hess ψk ∥∞ ≤ 12q, and ∥ Hess ψk ∥∞ +
√

2
2 ∥∇ψk ∥∞ < 17q (Lean: su2_psi_hess_margin).q Thus (17) holds whenever 16m · 17q
272mq ≤ 18 , i.e., q ≤ (2176m)−1 . For m = m2 (β) = ⌈ 8b+3
3 (14 + log(2 + b))⌉,

log(2176m) ≤ log(4352) + 21 log(8/3) + 12 log 14 +


1
1
2 + 28

< 10.20 + 15
28 log(2 + b) < 14 + log(2 + b) ≤


=

log(2 + b)

3m2
8b + 3

(Lean rational sum: explicit_log_margins_u1_su2). Substituting into (19) with ∥∇Φ∥2∞ ≤ 8b2
(Lean: disintegration_explicit_coeffs) yields (b).

13


4

Center-Vacuum Metastability: Proofs of Theorem 1.4 and
Proposition 1.5

4.1

Supporting-Tangent Proof of the Basin-Boundary Maximum

Proof of Theorem 1.4(a). For N ≥ 5, α∗ = Nπ−2 ∈ (0, π3 ]. The center element ωIN has all
∗
∗
eigenangles equal to 2π
N , which lies strictly in (−π + α , π − α ) if and only if 2(N − 2) + N <
N (N − 2) ⇐⇒ (N − 1)(N − 4) > 0 ⇐⇒ N ≥ 5 (Lean: basin_inclusion_iff_ge_five).
P
Every U ∈ ∂ΩN has eigenangles θ1 ≤ · · · ≤ θN in [−π + α∗ , π − α∗ ] with N
j=1 θj = 2π and at
least one boundary angle: either θN = π − α∗ or θ1 = −π + α∗ . Consider the single supporting
tangent line to cos θ at θ = α∗ :
T (θ) := cos α∗ − (θ − α∗ ) sin α∗ ,

h(θ) := T (θ) − cos θ.

We claim h(θ) ≥ 0 on the entire interval [−π + α∗ , π − α∗ ]:
• On [− π2 , π2 ], h′′ (θ) = cos θ ≥ 0 is convex with h(α∗ ) = h′ (α∗ ) = 0 (as α∗ ∈ (0, π3 ]), hence
h(θ) ≥ 0.
• On [ π2 , π − α∗ ], h′′ (θ) = cos θ ≤ 0 is concave, so h attains its minimum at an endpoint. We
already have h( π2 ) ≥ 0, and at π − α∗ , ϕ(α) := 2 cos α − (π − 2α) sin α satisfies ϕ′ (α) =
−(π − 2α) cos α < 0 on (0, π3 ], whence
∗

∗

h(π − α ) = ϕ(α ) ≥ ϕ
(using π < 3.142 and
margin).

√

π
3

 

π
= 1 − √ > 0.09 > 0
2 3

3 > 1.732; Lean rational surrogate: supporting_tangent_endpoint_

• On [−π + α∗ , − π2 ], h′′ (θ) = cos θ ≤ 0 is concave, h(− π2 ) ≥ 0, and h(−π + α∗ ) = 2 cos α∗ +
π sin α∗ > 0.
Now evaluate Re Tr(U ) =

j=1 cos θj on both faces of ∂ΩN :

PN

• Face 1 (θN = π − α∗ ): Here
j = 1, . . . , N − 1 gives
N
X

PN −1
j=1

θj = π + α∗ = (N − 1)α∗ . Summing cos θj ≤ T (θj ) over

∗

∗

cos θj ≤ − cos α + (N − 1) cos α − sin α

j=1

∗

N
−1
X

(θj − α∗ ) = (N − 2) cos α∗ ,

j=1

with exact equality at the boundary maximizer θ1 = · · · = θN −1 = α∗ , θN = π − α∗ ∈ ∂ΩN .
2N −6
∗
∗
• Face 2 (θ1 = −π+α∗ ): Here N
j=2 (θj −α ) = 3π−N α = N −2 π > 0 (Lean: boundary_case2_
P
∗
excess_pos), so summing cos θj ≤ T (θj ) over j = 2, . . . , N yields N
j=1 cos θj < (N −2) cos α .

P

This proves (6). To verify ∆YM
N > 0 for all N ≥ 5:
√
√
√
5−1
5 5−11
3
9
9 2
• N = 5: ∆YM
=
5
·
−
=
> 200
> 0, because (5 5)2 = 125 > (11 + 50
) = 312481
5
4
2
4
2500
(Lean integer check: delta_five_exact_lower_bound).
√
17
17 2
• N = 6: ∆YM
= 3 − 2 2 > 100
> 0, because (3 − 100
) = 80089
6
10000 > 8 (Lean integer check:
delta_six_exact_lower_bound).
2

4

6

2

4

x
• N ∈ {7, 8, 9}: the alternating cosine Taylor bounds 1 − x2 + x24 − 720
≤ cos x ≤ 1 − x2 + x24
YM
YM
(x ∈ R) together with π ∈ [3.1415, 3.1416] yield ∆7 > 0.31, ∆8 > 0.46, ∆YM
> 0.58 (Lean
9
rational Taylor surrogates: delta_seven_taylor_lower–delta_nine_taylor_lower).
2

• N ≥ 10: using cos(2π/N ) ≥ 1 − 2π
, cos(π/(N − 2)) ≤ 1, and π < 3.15 (π 2 < 9.9225 < 10)
N2
2
2
2π
π
gives ∆YM
N ≥ 2 − N ≥ 2 − 5 > 0 for every N ≥ 10 (Lean integer check: delta_ge_ten_
YM
universal_pos), and ∆N = 2 + O(N −1 ) → 2 as N → ∞.
14


4.2

Explicit Torus Marginal, Central Mollifier, and L-Uniform Exponential
Blow-Up

Lemma 4.1 (Exact Single-Plaquette Marginal on the 2D Torus). Let G be a compact connected
Lie group, L ≥ 2, and w : G → (0, ∞) a symmetric class density (w(gU g −1 ) = w(U −1 ) = w(U )).
Q
Q
Under the 2D torus Yang–Mills measure µL (dU ) ∝ p∈P + w(Up ) e∈E + dUe , the marginal density
ρL of any single plaquette holonomy Up∗ (p∗ ∈ PL+ ) is
ρL (U ) =

L

L


1
2
w(U )
w∗(L −1) [A, B] U −1 dA dB,
Z̃L
G2
Z

[A, B] := ABA−1 B −1 .

(27)

Proof. By torus translation invariance we take p∗ = (0, 0). On ΛL = (Z/LZ)2 (L2 vertices, 2L2
edges, L2 plaquettes), fix the axial-comb spanning tree T consisting of all L(L − 1) horizontal
edges (x, y) → (x + 1, y) (0 ≤ x ≤ L − 2, 0 ≤ y ≤ L − 1) together with the L − 1 vertical edges
(0, y) → (0, y + 1) (0 ≤ y ≤ L − 2). Since |T | = L2 − 1 spans all L2 vertices, gauge invariance
(Haar invariance at the L2 − 1 non-root vertices) fixes Ue = I for all e ∈ T , integrating out those
L2 − 1 edges trivially.
The remaining 2L2 − (L2 − 1) = L2 + 1 edges carry independent Haar variables: the L(L − 1)
vertical edges Vx,y := U(x,y)→(x,y+1) (1 ≤ x ≤ L − 1, 0 ≤ y ≤ L − 1), the vertical wrap
B := U(0,L−1)→(0,0) (setting V0,y := I for y ≤ L − 2 and V0,L−1 := B), and the L horizontal wraps
Hy := U(L−1,y)→(0,y) (0 ≤ y ≤ L − 1), with A := H0 . Direct computation of the oriented plaquette
holonomies Ux,y gives:
−1
Ux,y = Vx+1,y Vx,y

(0 ≤ x ≤ L − 2, 0 ≤ y ≤ L − 1),

−1
−1
UL−1,y = Hy Hy+1
VL−1,y
−1
UL−1,L−1 = HL−1 B A−1 VL−1,L−1
.

(0 ≤ y ≤ L − 2),

Hold (A, B) fixed. First, for each 0 ≤ y ≤ L − 1, the triangular map (V1,y , . . . , VL−1,y ) 7→
(U0,y , . . . , UL−2,y ) (Vx+1,y = Ux,y Vx,y ) preserves Haar measure on GL−1 and yields
VL−1,y = UL−2,y · · · U0,y V0,y . Second, the triangular map (H1 , . . . , HL−1 ) 7→ (UL−1,0 , . . . , UL−1,L−2 )
−1
(Hy+1 = (UL−1,y VL−1,y )−1 Hy ) preserves Haar measure on GL−1 and yields HL−1 = Pfwd
A,
QL−2
where Pfwd :=
Setting
y=0 (UL−1,y UL−2,y · · · U0,y ) (ordered left-to-right in increasing y).
Qtop := UL−2,L−1 · · · U0,L−1 (so VL−1,L−1 = Qtop B), we obtain
−1
−1
−1
Pfwd UL−1,L−1 Pfwd
= ABA−1 B −1 Q−1
top Pfwd = [A, B] (Pfwd Qtop ) .

Notice that Pfwd Qtop is the ordered product of all L2 − 1 independent plaquette variables
(Ux,y )(x,y)̸=(L−1,L−1) , with U0,0 appearing once. By class invariance and inversion symmetry
w(V −1 ) = w(V ), holding U0,0 = U fixed and integrating out the other L2 − 2 plaquette variables in
2
2
GL −2 evaluates the (L2 − 1)-fold convolution to w∗(L −1) ([A, B]U −1 ), yielding (27) (cf. [7]).
Proof of Theorem 1.4(b). Fix N ≥ 5 and p∗ ∈ PL+ . By (24) in Theorem 1.2, there exists AN ≥ 4
such that for all β ≥ 1 and all L2 − 1 ≥ AN β log(2 + β) (automatically ensuring L ≥ 2), we have
∗(L2 −1)
∥wβ
− 1∥∞ ≤ 13 . By Lemma 4.1, the double integral in (27) lies in [ 23 , 43 ] uniformly in U ,
forcing Z̃L ∈ [ 23 , 34 ] and hence
1
wβ (U ) ≤ ρL (U ) ≤ 2 wβ (U )
2

(∀U ∈ SU(N ))

(28)

(Lean: marginal_density_comparison). On the free-boundary box Λfree
L , axial gauge on a
maximal spanning tree of the (L + 1)2 vertices maps the remaining L2 edges bijectively to the L2
plaquette holonomies with Haar Jacobian 1, so plaquette holonomies are i.i.d. with law wβ dU
and ρfree
L ≡ wβ satisfies (28) for every L ≥ 1.
15


Now construct a strictly C ∞ conjugation-invariant cutoff ϕδ : SU(N ) → [0, 1]
(smooth everywhere, including at Weyl-chamber walls with repeated eigenvalues). Let
rN := 14 min(dSU(N ) (ωIN , ∂ΩN ), inj(SU(N ))) > 0, set δ := N −3/2 β −1 , and require β ≥ β0 (N )
large enough that 3δ < rN . Choose a fixed smooth radial function η ∈ Cc∞ ([0, 12 )) with
η ≥ 0, η(0) > 0, and η constant on [0, 14 ], and defineRthe smooth nonnegative central bump
′ δ −1
χδ (eX ) := cδ η(∥X∥HS /δ) supported in Bδ/2 (IN ) with χδ = 1 and ∥∇χδ ∥L1 (SU(N )) ≤ CN
(smooth at IN since η is constant near 0 and δ/2 < inj(SU(N ))). Define
ϕδ (U ) := (1Ω−δ ∗ χδ )(U ),
N

Ω−δ
N := {U ∈ ΩN : dSU(N ) (U, ∂ΩN ) > δ}.
−δ/2

Then ϕδ ∈ C ∞ (SU(N )) is conjugation-invariant, satisfies 0 ≤ ϕδ ≤ 1, vanishes outside ΩN
′ δ −1 , and satisfies supp(∇ϕ ) ⊂ C , where
equals 1 on BrN (ωIN ), has |∇ϕδ | ≤ CN
δ
δ
Cδ :=

n

⊂ ΩN ,

o

U ∈ ΩN : 2δ ≤ dSU(N ) (U, ∂ΩN ) ≤ 3δ
2 .

√
√
Since |∇(Re Tr)| ≤ N on SU(N ), every U ∈ Cδ satisfies Re Tr(U ) ≤ max∂ΩN Re Tr + 32 N δ,
and hence


3
π
+
N β Re Tr(U ) ≤ N β(N − 2) cos
(∀U ∈ Cδ ).
N −2
2
Define the gauge-invariant single-plaquette test function F (U ) := ϕδ (Up∗ ). Because Up∗ depends
on exactly 4 distinct edges (both for L ≥ 2 on ΛL and for all L ≥ 1 on Λfree
L ) and bi-invariance
P
preserves gradient norms, e∈E + |∇e F (U )|2 = 4|∇ϕδ (Up∗ )|2 . Using (28) and VolHaar (Cδ ) ≤ 1,
the Dirichlet form satisfies
exp N β(N − 2) cos( Nπ−2 )
.
zN,β


EµL (F ) :=

X

µL (|∇e F | ) ≤
2

′ 2 3 2 3/2
8(CN
) N β e

e∈E +

(29)

For the variance and entropy lower bounds, note IN ∈
/ ΩN (since θj (IN ) = 0 ̸= 2π) and ΩN is
compact, so MN := maxΩN Re Tr < N ; using ρL ≤ 2wβ (on both torus and free-boundary boxes)
gives µL (ΩN ) ≤ 2e−N β(N −MN ) /z̃N,β ≤ e−c0 (N )β ≤ 12 for β ≥ β0 (N ). Hence VarµL (F ) ≥ 12 µL (F 2 ),
and by Jensen’s inequality (as in [10, Section 7]) EntµL (F 2 ) ≥ µL (F 2 ) log(1/µL (ΩN )) ≥
c0 (N )β µL (F 2 ). Finally, on Bβ −1/2 (ωIN ) ⊂ BrN (ωIN ) where ϕδ ≡ 1, ωIN is a critical point
′′ .
of Re Tr with bounded Hessian, so N β(Re Tr(ωIN ) − Re Tr(U )) ≤ CN
Using (28) and
2
′′
−(N
−1)/2
VolHaar (Bβ −1/2 (ωIN )) ≥ cN β
,
P

2π
N 2 −1 exp N β · N cos(
1
′′
N)
.
µL (F ) ≥ c′′N e−CN β − 2
2
zN,β


2

(30)

Dividing (30) by (29), the partition function zN,β cancels identically and (Lean: metastability_
beta_exponents) we obtain both (8) and (9).
Proof of Proposition 1.5. For U ∈ SU(3) with eigenangles θ1 , θ2 , θ3 ∈ [−π, π] summing to 0
2
(mod 2π), Im Tr(U ) = sin θ1 + sin θ2 − sin(θ1 + θ2 ) = 4 sin θ21 sin θ22 sin θ1 +θ
(Lean polynomial
2
form: su3_im_trace_trig_identity). Thus Im Tr(U ) = 0 if and only if at least one eigenvalue equals 1, so the eigenvalues are {1, eiϕ , e−iϕ } and minIm Tr(U )=0 Re Tr(U ) = minϕ (1 +
2 cos ϕ) = −1, attained at diag(1, −1, −1). Meanwhile, the two global minima ωI3 and ω 2 I3
(ω = e2πi/3 ) have Re Tr(ω ±1 I3 ) = − 32 and lie on opposite sides of the wall ∂Ω+ = {U ∈
(−)

SU(3) : Im Tr(U ) = 0} (where Ω+ := {U ∈ SU(3) : Im Tr(U ) > 0}), giving barrier ∆3 =
(−1) − (− 32 ) = 12 (Lean: su3_antiferro_barrier). Moreover, the explicit continuous path
2π
2π
π
2π
π
2π
U (t) = diag(ei( 3 − 3 t) , ei( 3 + 3 t) , ei( 3 + 3 t) ) ∈ SU(3) (t ∈ [0, 1]) connects ωI3 to diag(1, −1, −1)
(−)
(and symmetrically to ω 2 I3 ) with maxt∈[0,1] Re Tr(U (t)) = −1, proving ∆3 = 12 is exact.
16


For β ≤ −β0 (b := |β|), define the smooth central-mollifier cutoff ϕδ := 1Ω−δ ∗ χδ ∈ C ∞ (SU(3))
+

with collar width δ := 3−3/2 b−1 (note that convolution with χδ produces a C ∞ function on
SU(3) regardless of singularities of ∂Ω+ near I3 ). Every U ∈ supp(∇ϕδ ) ⊂ {U ∈ Ω+ : 2δ ≤
√
3δ
dSU(3) (U, ∂Ω+ ) ≤ 3δ
3 gives
2 } has a point U∗ ∈ ∂Ω+ within distance 2 , so |∇(Re Tr)| ≤
√

1
Re Tr(U ) ≥ −1 − 3 2 3 δ = −1 − 2b
and thus −3b Re Tr(U ) ≤ 3b + 32 on supp(∇ϕδ ). Using
Lemma 4.1 and (25) from Theorem 1.2 (giving 12 wβ ≤ ρL ≤ 2wβ for L2 − 1 ≥ A3 b log(2 + b), and
2 3b
ρfree
L ≡ wβ for all L ≥ 1), the Dirichlet form of F (U ) := ϕδ (Up∗ ) satisfies EµL (F ) ≤ C1 b e /z3,−b .
1
2
By complex-conjugation symmetry U 7→ Ū , µL (Ω+ ) = 2 , so VarµL (F ) = µL (F ) − µL (F )2 ≥
1
2
−4 92 b
2 µL (F ) ≥ c1 b e /z3,−b (from Bb−1/2 (ωI3 ), dim SU(3) = 8). Dividing yields


CLS (µL,SU(3),β ) ≥ CP (µL,SU(3),β ) ≥ c |β|−6 exp 23 |β| .

5

Classification of Single-Plaquette Local Maxima

Proof of Theorem 1.6. Because f (U ) = Re Tr(U ) is a conjugation-invariant class function and
every element of a compact connected Lie group G is conjugate to an element of a maximal
torus T ⊂ G, local maxima of f on G correspond via conjugation to local maxima of f |T on
T (with non-degeneracy checked on all of g). For G = U(1) and G = U(N ), the eigenangles
P
θ1 , . . . , θN ∈ [−π, π] on T are unconstrained, so Re Tr(U ) = N
j=1 cos θj has its unique local
maximum at θ = 0 (IN ). For G = SO(N ) (N = 2r or 2r + 1) and G = Sp(N ) ⊂ U(2N ),
eigenvalues on T occur in unconstrained conjugate pairs e±iϕk (ϕk ∈ [0, π], plus a fixed +1 for
P
SO(2r + 1)), so Re Tr(U ) = ε + 2 k cos ϕk again has its unique local maximum at ϕ = 0 (I).
For G = SU(N ) (N ≥ 2), pulling back Re Tr along the smooth map (θ1 , . . . , θN ) 7→
P
diag(eiθ1 , . . . , eiθN ) from the constraint hyperplane N
j=1 θj ≡ 0 (mod 2π) shows by Lagrange
multipliers that every critical point satisfies sin θ1 = · · · = sin θN = λ, so each θj ∈ {α, π − α} for
some α ∈ [− π2 , π2 ].
• Case cos α = 0 (α = ± π2 ): Since sin( π2 ) = 1 ̸= −1 = sin(− π2 ), all eigenangles must be equal
(θj ≡ π2 or θj ≡ − π2 ), forcing 4 | N and U = ±iIN . For U = +iIN (N = 4k), the smooth curve
U (t) = i diag(eit , eit , eit , e−3it , 1, . . . , 1) ∈ SU(N ) satisfies Re Tr(U (t)) = −3 sin t + sin(3t) =
−4 sin3 t (Lean polynomial identity: su4_cubic_saddle_identity), which is strictly positive
for t < 0 (and symmetrically for −iIN with t > 0), proving ±iIN is a cubic saddle, never a
local maximum.
• Case cos α > 0: Let k angles equal π − α (where cos θj = − cos α < 0) and N − k equal α
P
(where cos θj = + cos α > 0). On the constraint hyperplane δθj = 0, the second variation of
P
2
Re Tr is − N
j=1 cos θj (δθj ) .
– If k ≥ 2, taking δθ = (1, −1, 0, . . . , 0) on two (π − α)-angles gives second variation
+2 cos α > 0.
– If k = 1 and N ≥ 3, taking δθ = (N − 1, −1, . . . , −1) (traceless; Lean: local_max_
k1_traceless) gives second variation (N − 1)(N − 2) cos α > 0 (Lean: local_max_k1_
unstable). If k = 1 and N = 2, θ1 + θ2 = π ̸≡ 0 (mod 2π), impossible.
Hence every local maximum must have k = 0: all eigenangles equal to θ = 2πm
N (U =
2πm
2πim/N
e
IN ∈ Z(SU(N ))) with cos( N ) > 0, i.e., |m| < N/4. At any such point, the
Hessian on su(N ) is strictly negative definite (− cos( 2πm
N )g), so it is a strict local maximum.
Finally, 1 ≤ m < N/4 has a solution if and only if N ≥ 5 (Lean: center_false_vacuum_
threshold).

17


6

Machine-Checked Verification and Formal Audit

To independently verify the discrete algebraic, combinatorial, rational-surrogate, and intervalarithmetic calculations entering Sections 2–5, a companion artifact suite is provided at https://
github.com/lluiseriksson/ym2d-all-coupling-lsi (v1.0.0). Because pure-Init Lean 4.36.0
contains only constructive integer/natural-number arithmetic (and no real-number library), the
Lean module formalizes exact integer/rational polynomial identities, combinatorial block/tracenorm identities, and cleared-denominator rational/Taylor-polynomial surrogates, while the realanalytic bridging inequalities (alternating cosine Taylor remainders, π-brackets, and Bessel-function
intervals) are proved analytically in Sections 2–5 and independently certified in 50-digit outwardrounded interval arithmetic (mpmath.iv). Table 1 states this separation explicitly.
Artifact / Proof Layer

Exact Scope Verified

Audit Metric

Pure-Init Lean 4.36.0
(YM2DAllCouplingLSI
.lean,
AuditAxioms.lean)

Exact Int/Nat identities and rational surrogates: sweep identity (d − a)2 − a2 =
d(d − 2a), 17 Holley–Stroock ratio, rectangular block bounds, cleared Riccati
nullcline, U(1)/SU(2) rational generatingfunction & log-sum bounds, SU(2) tracenorm sum ∀k ∈ N, sharp N ≥ 5 basin iff,
cleared squared-radical/Taylor-polynomial
YM
surrogates for ∆YM
and N ≥ 10, poly5 –∆9
nomial SU(3) trig identity

52 / 52 public theorems;
0 sorryAx,
0
Classical.choice,
0
ofReduceBool

Zero-float
verifier
(scripts/verify_zero_
float.py)

C01 (354 exact Fraction checks), C02 (140
first-principles 50-digit mpmath.iv Bessel &
explicit m1 , m2 checks), C03 (101 interval
checks: 3 π-brackets, 1 tangent margin, 1
∆YM
check, and 96 positivity/monotonicity
4
checks for N = 5..100), C04 (80 tangentdominance checks), C05 (48 odd-N minima
checks)

723 / 723 PASS; AST_
AUDIT = (0,0,0)
(zero
floats, zero float calls, zero
float-lib imports)

Independent test suite
(tests/test_ym2d_
lsi.py)

AST audit, zero-float script execution, 6 / 6 PASS (pytest -v
1:1 Lean axiom coverage, numerical -W error) + GitHub AcU(1)/SU(2) Peter–Weyl sums, SLSQP check tions CI green
of max∂ΩN Re Tr (N = 5..10, < 10−10 ),
SU(3) wall check

Classical analysis (Sections 2–5)

Covariance lemma, Riemannian sweep con- Explicit proofs of all lattice
vergence (T → ∞), Doeblin, dual-tree disin- YM steps; standard cited
tegration, explicit axial-comb torus marginal inputs [1, 5, 7, 8, 11, 12, 14]
(Lemma 4.1), Li–Yau bound, spectral C 2
decay, central mollifier ϕδ , real-analytic
Taylor/π bridges

Table 1: Exact separation between discrete Lean 4.36.0 certificates, 50-digit interval checks, and
classical analysis.

References
[1] D. E. Amos, Computation of modified Bessel functions and their ratios, Math. Comp. 28
(1974), no. 125, 239–251.
[2] D. Bakry, I. Gentil, and M. Ledoux, Analysis and Geometry of Markov Diffusion Operators,
Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, Cham, 2014.
18


[3] S. Chatterjee, Yang–Mills for probabilists, in Probability and Analysis in Interacting Physical
Systems, Springer Proc. Math. Stat. 283 (2019), 1–16.
[4] L. Gross, Logarithmic Sobolev inequalities, Amer. J. Math. 97 (1975), no. 4, 1061–1083.
[5] R. Holley and D. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, J.
Statist. Phys. 46 (1987), no. 5–6, 1159–1194.
[6] M. Ledoux, The Concentration of Measure Phenomenon, Mathematical Surveys and Monographs, vol. 89, AMS, Providence, RI, 2001.
[7] T. Lévy, Yang–Mills measure on compact surfaces, Mem. Amer. Math. Soc. 166 (2003),
no. 790, xiv+122.
[8] P. Li and S.-T. Yau, On the parabolic kernel of the Schrödinger operator, Acta Math. 156
(1986), no. 3–4, 153–201.
[9] F. Otto and M. G. Reznikoff, A new criterion for the logarithmic Sobolev inequality and two
applications, J. Funct. Anal. 245 (2007), no. 2, 396–429.
[10] J. Piazza and H. Shen, Log-Sobolev inequality for 2D SU(N ) lattice gauge theory at all
couplings, arXiv:2610.35286 [math.PR], October 26, 2026.
[11] O. S. Rothaus, Diffusion on compact Riemannian manifolds and logarithmic Sobolev inequalities, J. Funct. Anal. 42 (1981), no. 1, 102–109; and Logarithmic Sobolev inequalities and
the spectrum of Schrödinger operators, J. Funct. Anal. 42 (1981), no. 1, 110–120.
[12] J. Segura, Bounds for ratios of modified Bessel functions and associated Turán-type inequalities, J. Math. Anal. Appl. 374 (2011), no. 2, 516–528.
[13] H. Shen, R. Zhu, and X. Zhu, Large N factorization and logarithmic Sobolev inequality for
lattice Yang–Mills, Comm. Math. Phys. 400 (2023), 805–851.
[14] F. B. Weissler, Logarithmic Sobolev inequalities and hypercontractive estimates on the circle,
J. Funct. Anal. 37 (1980), no. 2, 218–234.
[15] B. Zegarliński, On log-Sobolev inequalities for infinite lattice systems, Lett. Math. Phys. 20
(1990), 173–182.
[16] B. Zegarliński, The strong decay to equilibrium for the stochastic dynamics of unbounded
spin systems on a lattice, Comm. Math. Phys. 175 (1996), 401–432.

19

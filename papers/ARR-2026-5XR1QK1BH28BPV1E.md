# Bakry-Emery Curvature, CP-Breaking Dichotomy, and Spectral-Gap Phase Diagram of the Brezin-Gross-Witten Link Measure

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5XR1QK1BH28BPV1E/](https://airr.science/papers/ARR-2026-5XR1QK1BH28BPV1E/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5XR1QK1BH28BPV1E/ARR-2026-5XR1QK1BH28BPV1E-v1.pdf](https://airr.science/papers/ARR-2026-5XR1QK1BH28BPV1E/ARR-2026-5XR1QK1BH28BPV1E-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5XR1QK1BH28BPV1E` (`v1`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Probability theory, Differential geometry, Lattice gauge theory
- **Keywords:** Brezin-Gross-Witten link measure, Bakry-Emery Ricci curvature, log-Sobolev inequality, Horn-Dashen minimax duality, spontaneous CP violation, Dashen transition, Witten Laplacian, Goldstone spectral gap, Jack polynomials, Baik-Rains factorization, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.44/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265xr1qk1bh28bpv1e.v1](https://n2t.net/ark:/77985/a1arr20265xr1qk1bh28bpv1e.v1)

## How to Cite

> Lluis Eriksson (2026). Bakry-Emery Curvature, CP-Breaking Dichotomy, and Spectral-Gap Phase Diagram of the Brezin-Gross-Witten Link Measure. AIRR.SCIENCE, ARR-2026-5XR1QK1BH28BPV1E (v1). https://airr.science/papers/ARR-2026-5XR1QK1BH28BPV1E/

```bibtex
@article{arr_2026_5xr1qk1bh28bpv1e,
  author  = {Lluis Eriksson},
  title   = {{Bakry-Emery Curvature, CP-Breaking Dichotomy, and Spectral-Gap Phase Diagram of the Brezin-Gross-Witten Link Measure}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5XR1QK1BH28BPV1E (v1)},
  url     = {https://airr.science/papers/ARR-2026-5XR1QK1BH28BPV1E/},
}
```

## Abstract

We determine the Bakry-Emery Ricci curvature floor, non-Abelian critical-point landscape, four-regime Langevin spectral-gap structure, and anisotropic finite-N cumulant and topological-decay laws of the external-field Brezin-Gross-Witten (BGW) link measure d mu_{G,A}(U) proportional to exp(Re Tr(A^dagger U)) dU across the four classical compact Lie groups G in {U(N), SU(N), SO(N), Sp(n)} equipped with the canonical bi-invariant Frobenius metric. Our five main theorems establish: (1) Ricci Constants, Off-Diagonal Elimination, and Horn-Dashen Minimax Duality: computing the exact bi-invariant Ricci constants on the semisimple part (rho_{SU(N)} = N/2, rho_{SO(N)} = (N-2)/4, rho_{Sp(n)} = (n+1)/2), eliminating off-diagonal Lie-algebra perturbations pointwise via von Neumann's trace inequality, deriving exact global floors on U(N), Sp(n), and SO(N) (-1/2(a_1+a_2) for N >= 3 via Ky Fan's inequality), and proving an unconditional non-Abelian Horn-Dashen minimax duality on SU(N) via Horn weak majorization and the reverse minimum-singular-value inequality. (2) Universal N <= 3 vs. N >= 4 Curvature CP-Breaking Dichotomy: in the parity-frustrated sector N*pi - theta == pi (mod 2*pi), SU(2) (theta = pi) and SU(3) (theta = 0, 4D QCD) attain their global Hessian floor at a CP-invariant matrix for every singular spectrum a_1 >= a_2 >= a_3 >= 0, proved via a square-root-free rational parametrization and explicit Polya-Handelman integer sum-of-squares certificates (1 square + 22 monomials for trace; 6 squares + 70 monomials for secular). Conversely, for every N >= 4 on the single-spike family A_r = exp(i*theta_frust/N) diag(r, 1,..., 1), the exact global CP-invariant floor over all (including non-diagonal) O^-(N) matrices is -v_flip(r), while for every r > r_c^sym(N) = 1 + pi^2/(2(N-1)) + pi^4/(8(N-1)^2) + O(N^-3) every global curvature minimizer strictly breaks CP (r_c(N) <= r_c^sym(N)). (3) Non-Abelian Abelianization, Spectral-Winding Barrier, Universal phi^4 Dashen Transition, Exact Heron SU(3) Barrier, and SO(N) Minimal Manifold: complete critical-point Abelianization, all-N Dashen theta = pi classification via Delta_H(A) = sum_{j<N} a_j^{-1} - a_N^{-1}, topological separation of {V_A < E_inv} via the locally constant CP-odd principal spectral winding W(U) in 2Z+1, universal second-order phi^4 criticality for all N >= 3 via cubic superadditivity, the exact rational Heron barrier Delta E_CP(SU(3)) = (a_1 a_2 a_3 / 2) (a_1^{-1} + a_2^{-1} - a_3^{-1})^2, and the SO(N) minimal manifold RP^{m-1}. (4) Four-Regime Dynamical Spectral-Gap Structure: strong-coupling Bakry-Emery log-Sobolev bounds, subcritical Theta(beta) relaxation proved via a self-contained Witten-commutator and IMS localization argument valid even at degenerate saddles, one-sided critical Dashen O(beta^{1/2}) and supercritical zero-epsilon-loss beta^{2+d_G/2} exp(-beta Delta E_CP) upper bounds, and the exact two-sided SO(N) Goldstone spectral-gap limit lim_{beta->inf} lambda_1(SO(N), beta A) = m/4 for every lowest-singular-value multiplicity m >= 2 via SO(m)-equivariant tubular disintegration. (5) Anisotropic Negative-Dimension Jack Cumulants, Recalled Baik-Rains Factorizations, and Schur-Hook Topological Decay: specializing classical O(N) <-> Sp(-2n) Jack-polynomial duality with explicit Pochhammer pole sets to anisotropic central-moment variance (K_2^G <= 0) and skewness (K_3^G) laws, re-deriving Baik-Rains Toeplitz-Hankel factorizations, and proving an unconditional non-asymptotic Schur hook-length exponential decay bound on U(N) winding-sector variance chi_{top,N}(lambda) for 0 < lambda < 2/e. All polynomial/integer-SOS certificates, 30-digit-certified outward-rounded mpmath.iv enclosures (at 55-digit working precision) plus 60-digit checks, 9/9 pytest -W error tests, and 33 pure-Init Lean 4.36.0 audited items are archived under the MIT license.

## Full Text

AIRR.SCIENCE · ARR-2026-5XR1QK1BH28BPV1E v1 [Mathematical physics] 13 Dec 2026

Bakry–Émery Curvature, CP-Breaking Dichotomy,
and Spectral-Gap Phase Diagram of the
Brézin–Gross–Witten Link Measure
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 13, 2026

Abstract
We develop a self-contained geometric, variational, dynamical, and algebraic analysis
of the Brézin–Gross–Witten (BGW) external-field one-link Gibbs measure dµG,A (U ) =
ZG (A)−1 exp(Re Tr(A† U )) dU on the four classical compact Lie groups G ∈ {U(N ), SU(N ),
SO(N ), Sp(n)} with arbitrary external matrix A (singular values a1 ≥ · · · ≥ aN ≥ 0, chiral
angle θ = arg det A ∈ (−π, π] on SU(N ), and parity sign σ = sign det A ∈ {±1} on SO(N )).
This distribution is simultaneously the exact conditional link measure of D-dimensional
Wilson lattice Yang–Mills theory given a staple matrix A and (for G = SU(Nf )) the
Leutwyler–Smilga ε-regime chiral QCD partition function. We establish five main results.
First, under the bi-invariant Frobenius metric ⟨X, Y ⟩ = Tr(X † Y ) (with classical Ricci
constants ρSU(N ) = N/2, ρSO(N ) = (N − 2)/4, ρSp(n) = (n + 1)/2), we prove a pointwise
off-diagonal elimination lemma and a non-Abelian reduction via Horn weak majorization and
the reverse σmin inequality: while Λmin (G, A) = −a1 on U(N ) and Sp(n) and − 12 (a1 + a2 )
on SO(N ) (N ≥ 3), the global Hessian floor on SU(N ) reduces to the Dashen chiral minimax
dual problem Λmin (SU(N ), A; θ) = − maxP xk =0, ∥x∥=1 MN (a ⊙ x2 ; N π − θ). Second, in the
parity-frustrated sector N π − θ ≡ π (mod 2π) (including θ = 0 for odd N , such as SU(3),
and θ = π for even N ), we establish a sharp N ≤ 3 vs. N ≥ 4 curvature dichotomy: for
N ≤ 3, the global Hessian floor is attained at a CP-invariant matrix (Λmin = ΛCP
min ) for every
a1 ≥ a2 ≥ a3 ≥ 0, proved for SU(3) via an explicit Pólya–Handelman-type 1-term trace and
6-term secular polynomial certificate, whereas for every N ≥ 4 on the single-spike family
Ar = eiθfrust /N diag(r, 1, . . . , 1) the exact CP-invariant floor over all Ũ ∈ O− (N ) is −vflip (r)
2
4
and for every r > rcsym (N ) (where rcsym (N ) = 1 + 2(Nπ−1) + 8(Nπ−1)2 + O(N −3 )) one has
Λmin < ΛCP
min strictly. Third, we prove non-Abelian Abelianization of critical points, spectralwinding barrier separation (W (U ) ∈ 2Z + 1), all-N Morse indices and nullities, second-order
(ϕ4 ) criticality of the Dashen θ = π transition for every N ≥ 3 via strict cubic superadditivity
(noting that at N = 2, a1 = a2 the potential vanishes identically on all of SU(2) ∼
= S 3 ), the
−1
−1
−1 2
1
rational Heron barrier ∆ECP (SU(3); a) = 2 a1 a2 a3 (a1 + a2 − a3 ) , and the SO(N ) parityflip minimal manifold RPm−1 . Fourth, we establish a four-regime dynamical spectral-gap
structure for −LG,βA : strong-coupling Bakry–Émery LSI and spectral-gap lower bounds, twosided subcritical Θ(β) bounds (via a self-contained Witten-commutator and IMS localization
proof valid even at degenerate saddles), one-sided spectral-gap and LSI upper bounds in the
critical Dashen ϕ4 (O(β 1/2 )) and supercritical CP-freezing (β 2+dG /2 e−β∆ECP (A) ) regimes, and
the exact two-sided SO(N ) Goldstone limit limβ→∞ λ1 (SO(N ), βA) = m/4 for every lowestsingular-value multiplicity m ≥ 2. Fifth, specializing classical negative-dimension Jack duality
(O(N ) ↔ Sp(−2n)) and Baik–Rains Toeplitz–Hankel factorizations to anisotropic BGW
cumulants, we obtain explicit central-moment variance (K2G ≤ 0) and skewness (K3G ) laws and
a non-asymptotic Schur hook-length exponential decay bound on the U(N ) winding-sector
variance χtop,N (λ) for 0 < λ < 2/e. Finite-dimensional polynomial algebraic certificates (33
audited pure-Init Lean 4.36.0 items: 15 core proof certificates, 15 helper/polynomial checks,
and 3 arithmetic smoke tests, with zero sorry and zero Classical.choice), zero-float

1


certificates, 30-digit-certified interval enclosures (computed at 55-digit working precision),
and adversarial matrix tests are archived in a public MIT repository.

Keywords: Brézin–Gross–Witten model; lattice Yang–Mills theory; Bakry–Émery curvature;
Dashen θ = π transition; spectral gap; log-Sobolev inequality; Jack polynomials; negativedimension duality; Lean 4 formal verification.

1

Introduction and Main Results

The external-field one-link integral over a classical compact Lie group G ∈ {U(N ), SU(N ),
SO(N ), Sp(n)},
Z

ZG (A) :=
exp − VA (U ) dU,
VA (U ) := − Re Tr(A† U ),
(1)
G

and its associated Gibbs probability measure dµG,A (U ) := ZG (A)−1 e−VA (U ) dU (where dU is
normalized Haar measure), occupy a central crossroads in mathematical physics. Introduced by
Brézin and Gross [8] and Gross and Witten [20] in the large-N study of two-dimensional and
strong-coupling lattice quantum chromodynamics (see also [4, 9, 19, 34]), the measure dµG,A
plays two fundamental roles simultaneously:
1. Exact conditional link measure in D-dimensional lattice gauge theory:
In pure D-dimensional
P
Wilson lattice Yang–Mills theory with action SW (U ) = −βYM p Re Tr(Up ) on any lattice
(including Z4 ), conditioning on all link variables outside a single edge e yields precisely
P
†
dµG,Ae (Ue ), where Ae = βYM p∋e Ustaple(p)
(with the 1/N normalization absorbed into
βYM ) is the sum of the 2(D − 1) adjoint plaquette staples incident to e. Heat-bath
algorithms [12, 10] and single-link Langevin dynamics sample dµG,Ae directly, and in
four-dimensional SU(Nc ) gauge configurations the staple matrix Ae is generically strongly
anisotropic with arbitrary determinant phase θ = arg det Ae (reducing to θ = 0 on CPsymmetric staples).
2. Chiral QCD ε-regime and θ-vacuum partition function: For G = SU(Nf ) (where N = Nf is
the number of light quark flavors) with external mass matrix A = eiθ/N diag(a1 , . . . , aN ),
the integral (1) is the leading-order Leutwyler–Smilga [30] finite-volume QCD partition
function at vacuum angle θ, governing spontaneous CP violation at θ = π via the classical
Dashen–Witten–Creutz criterion [16, 42, 13, 39]. The SO(N ) and Sp(n) external-field
integrals provide the orthogonal and symplectic classical-group counterparts of this matrix
integral (while the Dyson βD = 1, 4 chiral QCD ensembles live on the symmetric cosets
U(2N )/Sp(2N ) and U(2N )/O(2N ) [40, 18]).
Despite four decades of study of the partition function ZG (A) as an integrable τ -function of
the Painlevé III’ and KdV hierarchies [34, 18, 1], probabilistic formulations of lattice Yang–Mills
theory [11], and recent applications of Bakry–Émery Ricci curvature to strong-coupling lattice
Yang–Mills dynamics [37], the anisotropic external-field Hessian floor across the four classical Lie
groups, its interaction with the topological determinant constraint on SU(N ), and the resulting
four-regime Langevin spectral-gap structure of dµG,A have not been systematically determined.
In particular, standard operator-norm bounds estimate the Hessian of VA (U ) = − Re Tr(A† U )
uniformly from below by −∥A∥op = −a1 , overlooking both the Lie-algebraic constraints (Tr X = 0
on su(N ), skew-symmetry on so(N )) and the topological parity obstruction −IN ∈
/ SU(N ) when
N is odd (notably for SU(3)).
In this paper we determine the Bakry–Émery curvature floor, the non-Abelian criticalpoint and θ-vacuum landscape, the four-regime dynamical spectral-gap structure (including the
exact SO(N ) Goldstone limit m/4), and the anisotropic finite-N cumulant and topological-decay
2


structure of dµG,A across U(N ), SU(N ), SO(N ), and Sp(n). Every new analytic theorem is proved
from first principles in Sections 2–7 (relying on classical Jack hypergeometric expansions [24,
27, 36, 31] in Section 7), while the finite-dimensional polynomial algebraic certificates, 30-digitcertified outward-rounded interval enclosures (computed at 55-digit precision), and adversarial
matrix tests are independently machine-verified.

1.1

Conventions and Canonical Normal Forms

We equip each compact Lie group G ⊂ U(M ) (M= N for U(N
 ), SU(N ), SO(N ) and M = 2n
0
In
for Sp(n) = {U ∈ U(2n) : U T JU = J} with J =
) with the canonical bi-invariant
−In 0
Frobenius (Hilbert–Schmidt) inner product on its Lie algebra g ⊂ u(M ):
⟨X, Y ⟩g := Tr(X † Y ) = − Tr(XY ),

X, Y ∈ g.

(2)

By left and right invariance of Haar measure and of the bi-invariant metric (2), replacing A
by LAR† with L, R ∈ G induces an isometry of (G, dµG,A ). Every external field A therefore
reduces to a canonical diagonal form:
 G = U(N ): A = diag(a1 , . . . , aN ) with singular values a1 ≥ a2 ≥ · · · ≥ aN ≥ 0.
 G = SU(N ) (N ≥ 2): A = eiθ/N diag(a1 , . . . , aN ) with a1 ≥ · · · ≥ aN ≥ 0 and chiral phase
θ = arg det A ∈ (−π, π] (when aN = 0, the phase θ is removable and may be set to 0).
 G = SO(N ) (N ≥ 2, real A ∈ MN (R)): A = diag(a1 , . . . , aN −1 , σaN ) with a1 ≥ · · · ≥ aN ≥
0 and parity sign σ = sign det A ∈ {+1, −1}.
 G = Sp(n) (n ≥ 1, quaternionic A ∈ M2n (C) with AJ = J Ā): A = diag(a1 , . . . , an ,
a1 , . . . , an ) with Kramers-doubled singular values a1 ≥ · · · ≥ an ≥ 0.

For any vector P
h = (h1 , . . . , hN ) ∈ RN (N ≥ 2), let Q⊥ ∈ RN ×(N −1) be an isometry onto
1⊥ = {x ∈ RN : N
k=1 xk = 0}, and define the traceless Rayleigh extrema
µmin (h) := Pmin

N
X

P xk2 =0 k=1
xk =1

hk x2k = λmin (QT⊥ diag(h)Q⊥ ),

µmax (h) := −µmin (−h).

(3)

When
PN h1 < · · ·−1< hN are distinct, µmin (h) is the unique smallest root of the secular equation
= 0, strictly interlacing h1 < µmin (h) < h2 . Finally, for any w ∈ RN
≥0 and
k=1 (hk − µ)
α ∈ R, define the 2π-periodic Dashen chiral variational functional
MN (w; α) :=

max

N
X

ψ∈RN
k=1
k=1 ψk ≡α (mod 2π)

wk cos ψk ,

(4)

PN

which depends only on α mod 2π and satisfies MN (w; −α) = MN (w; α) via ψ 7→ −ψ.

1.2

Summary of Main Theorems

Let −LG,βA := −∆G + β⟨∇VA , ∇·⟩ denote the reversible BGW Langevin
diffusion generator on
R
L2 (G, dµG,βA ) associated with the Dirichlet form EG,βA (f, f ) = G ∥∇f ∥2g dµG,βA , with spectral
gap λ1 (G, βA) and logarithmic Sobolev constant αLSI (G, βA). Set

Λmin (G, A) := inf λmin HessG VA (U ) ,
κBE (G, A) := ρG + Λmin (G, A),
U ∈G

where ρG is the bi-invariant Ricci curvature constant of (G, ⟨·, ·⟩g ).
3


Theorem 1.1 (Pointwise Hessian Floor, Bi-Invariant Ricci Constants, and Non-Abelian Horn—
Dashen Minimax Duality). Under the Frobenius metric (2), the bi-invariant Ricci curvature
satisfies RicG = ρG Ig on the semisimple part of g with constants
ρSU(N ) =

N
(N ≥ 2),
2

ρSO(N ) =

N −2
(N ≥ 3),
4

ρSp(n) =

n+1
(n ≥ 1),
2

(5)

while RicU(N ) = 0 on u(1) and N2 I on su(N ). For every U ∈ G, let H(U ) := 12 (A† U + U † A)
have sorted eigenvalues h1 ≤ h2 ≤ · · · ≤ hN (with Kramers-doubled eigenvalues h1 , h1 , . . . , hn , hn
on Sp(n)).
(a) (Pointwise off-diagonal elimination) At every U ∈ G,
λmin (HessU(N ) VA (U )) = h1 ,
h1 + h2
λmin (HessSO(N ) VA (U )) =
,
2

λmin (HessSp(n) VA (U )) = h1 ,
λmin (HessSU(N ) VA (U )) = µmin (h1 , . . . , hN ).

(b) (Global curvature floor across classical groups) Over all U ∈ G,
Λmin (U(N ), A) = −a1 ,
a1 + a2
(N ≥ 3, σ = ±1),
Λmin (SO(N ), A) = −
2

Λmin (Sp(n), A) = −a1 ,
|a1 + σa2 |
Λmin (SO(2), A) = −
.
2

(c) (Non-Abelian Horn–Dashen minimax duality on SU(N )) For every N ≥ 2, every a1 ≥ · · · ≥
aN ≥ 0, and every θ ∈ (−π, π], the global Hessian infimum over all (including non-diagonal)
U ∈ SU(N ) reduces exactly to the Abelian Dashen dual problem

Λmin (SU(N ), A; θ) = −
max
MN (a1 x21 , . . . , aN x2N ); N π − θ .
(6)
N

P

x∈RP
xk =0,
x2k =1

In particular, in the unfrustrated sector N π − θ ≡ 0 (mod 2π) (even N at θ = 0, or odd N
at θ = π),


N −1
Λmin (SU(N ), A; θ) = −µmax (a1 , . . . , aN ) ∈ −a1 , −
a1 ,
(7)
N
strictly improving the operator-norm bound −a1 whenever a1 > a2 .
The parity-frustrated sector N π − θ ≡ π (mod 2π) (odd N at θ = 0, including SU(3), and
even N at θ = π) is governed by a sharp rank dichotomy: denoting by ΛCP
min (SU(N ), A; θfrust ) the
CP
Hessian infimum restricted to CP-invariant matrices, one has Λmin = Λmin identically for N ≤ 3,
whereas for every N ≥ 4 sufficiently anisotropic external fields satisfy Λmin < ΛCP
min strictly.
Theorem 1.2 (The N ≤ 3 vs. N ≥ 4 Bakry–Émery Curvature CP-Breaking Dichotomy).
Consider SU(N ) in the parity-frustrated sector N π − θ ≡ π (mod 2π) with singular values
a1 ≥ · · · ≥ aN ≥ 0, where CP-invariance of U ∈ SU(N ) means Ũ := −e−iθ/N U ∈ O− (N ) (i.e.,
U ∈ SO(N ) when θ = 0 and N is odd, or U = e2πi/N U when θ = π and N is even), and set
ΛCP
min (SU(N ), A; θ) := inf Ũ ∈O− (N ) λmin (HessSU(N ) VA (U )).
(a) (CP-invariant attainment for N = 2 and N = 3) For N = 2 (θ = π), Λmin (SU(2), A; π) =
1
ΛCP
min (SU(2), A; π) = − 2 (a1 − a2 ). For N = 3 (θ = 0), for every a1 ≥ a2 ≥ a3 ≥ 0,
the global Hessian infimum on SU(3) is attained at the CP-invariant diagonal flip U =
diag(−1, −1, +1) ∈ SU(3), so Λmin (SU(3), A; 0) = ΛCP
min (SU(3), A; 0), with closed-form value
Λmin (SU(3), A; 0) = −µmax (a1 , a2 , −a3 )
p
a1 + a2 − a3 + a21 + a22 + a23 − a1 a2 + a1 a3 + a2 a3
=−
.
3
4

(8)


(When a1 = a2 = a3 > 0, unitary conjugates W diag(−1, −1, +1)W † achieve the same floor,
so the dichotomy concerns attainment Λmin = ΛCP
min rather than uniqueness.) Equivalently,
for a1 > 0 under the bijective rational parametrization a3 = z, a2 = z + y, µ = z + y + x,
and Da1 = Dµ + x(2z + y + x) (x, y, z ≥ 0, D := 2x + y + 2z > 0; the case a1 = a2 = a3 = 0
is trivial) and half-angle tangent
P substitution tj = tan(ψj /2) (reduced to polynomial form by
hand in Section 4), both 3µ ≥ ak cos ψk and P (µ; a1 cos ψ1 , a2 cos ψ2 , a3 cos ψ3 ) ≥ 0 admit
explicit Pólya–Handelman-type integer certificates (sums of squares plus positive even-degree
monomials in (x, y, z) ≥ 0: 1 square + 22 monomials for the trace condition, and 6 squares
+ 70 monomials for the secular condition) over Z[x, y, z, t1 , t2 ].
(b) (CP-breaking for every N ≥ 4 and exact CP-invariant floor) For every N ≥ 4 and the
single-spike family Ar = eiθfrust /N diag(r, 1, . . . , 1) (r ≥ 1) in the frustrated sector, let
vflip (r) := µmax (r, 1, . . . , 1, −1) and let


N −1
1
π−α
vsym (r) :=
max
(9)
r cos α +
cos
N
N
N −1
α∈[0,π/(N −1)]
be the symmetric CP-broken branch attained at
!
r
N −1
1
1
x=
, −p
, . . . , −p
∈ 1⊥ .
N
N (N − 1)
N (N − 1)
Then:
(i) Over all (including non-diagonal) CP-invariant matrices U ∈ SU(N ) (Ũ ∈ O− (N )),
the exact global CP-invariant curvature floor is identically ΛCP
min (SU(N ), Ar ; θfrust ) =
−vflip (r).
′
′ (r) for every r > 1 (and for the right-derivative v ′ (1+ ) = N −2
(ii) One has vsym
(r) > vflip
flip
N −1
at r = 1) and every
N
≥
4,
v
(1)
<
1
=
v
(1),
and
lim
(v
(r)
−
v
(r))
=
sym
r→∞
sym
flip
flip

sym
1
π
N −3
cos
−
>
0.
Consequently,
there
exists
a
unique
crossing
r
(N
)
>
1
of
c
N
N −1
N −1
vsym (r) = vflip (r) such that for every r > rcsym (N ),

Λmin (SU(N ), Ar ; θfrust ) ≤ −vsym (r) < −vflip (r) = ΛCP
min (SU(N ), Ar ; θfrust ),
so every global Bakry–Émery curvature minimizer is non-CP-invariant (forming Cconjugate non-CP-invariant minimizer sets in SU(N )), and the true CP-breaking threshold rc (N ) := inf{r ≥ 1 : Λmin (SU(N ), Ar ; θfrust ) < ΛCP
min (SU(N ), Ar ; θfrust )} satisfies
sym
sym
rc (N ) ≤ rc (N ). Moreover, rc (N ) obeys the certified upper bounds rcsym (4) < 7,
rcsym (5) < 4, rcsym (6) < 3, rcsym (7) < 3, and the large-N asymptotic expansion
rcsym (N ) = 1 +

π2
π4
+
+ O(N −3 )
2(N − 1) 8(N − 1)2

(N → ∞).

(10)

Next, we turn from the global curvature floor to the global critical-point landscape of VA (U )
itself, establishing complete non-Abelian Abelianization, exact Morse indices, the universal
second-order (ϕ4 ) character of the Dashen transition, and the exact rational CP barrier for
SU(3).
Theorem 1.3 (Non-Abelian Abelianization, Morse Theory, Universal ϕ4 Dashen Transition,
Exact Heron SU(3) Barrier, and SO(N ) Minimal Manifold). Let A have canonical singular
values a1 ≥ · · · ≥ aN > 0.
(a) (Non-Abelian Abelianization) Every critical point U ∈ G of VA (U ) = − Re Tr(A† U ) satisfies
A† U − U † A = 2iλIM , with λ = 0 on U(N ), SO(N ), Sp(n) and λ ∈ R on SU(N ). Consequently A† U is normal and commutes with A† A: every critical point block-diagonalizes into
5


the singular eigenspaces of A† A, and when a1 > · · · > aN > 0 are distinct, every critical point
on SU(N ) (with canonical A = eiθ/N diag(a)) is diagonal, U = eiθ/N diag(eiϕ̃1 , . . . , eiϕ̃N ) ∈
SU(N ) (equivalently Ũ := e−iθ/N U = diag(eiϕ̃1 , . . . , eiϕ̃N )), solving aj sin ϕ̃j = λ with
PN
j=1 ϕ̃j ≡ −θ (mod 2π).
(b) (All-N Dashen θ = π classification and second-order ϕ4 criticality)
SU(N ) at θ =
POn
N −1 −1
−1
iπ/N
π with canonical field A = e
diag(a1 , . . . , aN ), let ∆H (A) :=
j=1 aj − aN , let
C(U ) := e2πi/N U denote the exact CP involution on SU(N ) preserving VA , and let Uinv :=
Ũinv := e−iπ/N Uinv = diag(1, . . . , 1, −1) with
eiπ/N diag(1, . . . , 1, −1) ∈ SU(N ) (equivalently
PN −1
det Ũinv = −1 and energy Einv = −( j=1 aj − aN )).
 If ∆H (A) < 0 (subcritical), Uinv is the unique local (and global) minimum of VA on
SU(N ), with strictly positive Hessian floor λmin (Hess VA (Uinv )) = µmin (a1 , . . . , aN −1 ,
−aN ) > 0.
 If ∆H (A) = 0 (critical Dashen hypersurface), then for N = 2 (a1 = a2 ) one has A = ia1 I2
and VA (U ) = −a1 Im Tr(U ) ≡ 0 identically on all of SU(2) (because Tr(U ) ∈ R for every
U ∈ SU(2)), so the global minimum set is the entire group SU(2) ∼
= S 3 (whose intersection
1
with the Cartan torus is S ). By contrast, for every N ≥ 3, Uinv is the unique global
−1
minimum on SU(N ) with a one-dimensional zero mode v∗ = ∥vraw ∥−1
2 diag(ia1 , . . . ,
−1
−1
−1
−1
ia−1
N −1 , −iaN ) ∈ su(N ) (vraw = (a1 , . . . , aN −1 , −aN )), identically vanishing cubic
Taylor term on the entire Lie algebra su(N ), and strictly positive quartic coefficient


N
−1
X
1
1
 1 −
c4 (A) :=
> 0,
(11)
4
3
24∥vraw ∥2 aN
a3
j=1 j

proving that the Dashen transition is universally second-order (ϕ4 ) for every N ≥ 3.
 If ∆H (A) > 0 (supercritical, N ≥ 3), then VA has exactly two isolated CP-conjugate
∗
∗
global minima U± = eiπ/N diag(e±iϕ1 , . . . , e±iϕN ) ∈ SU(N ) (U− = C(U+ ), aj sin ϕ∗j =
PN
−iπ/N U has
∗
λ∗ > 0,
j=1 ϕj = π). Moreover, every U ∈ SU(N ) for which Ũ := e
−1 in its spectrum satisfies VA (U ) ≥ Einv ; hence the sublevel set Ω := {U ∈ SU(N ) :
VAP
(U ) < Einv } carries a locally constant, CP-odd principal spectral winding W (U ) =
N
1
j=1 Arg(λj (Ũ )) ∈ 2Z + 1 and splits into strictly disjoint CP-conjugate open sets
π
Ω+ = {U ∈ Ω : W (U ) ≥ +1} ∋ U+ and Ω− = C(Ω+ ) = {U ∈ Ω : W (U ) ≤ −1} ∋ U−
separated by the barrier ∆ECP (A) := Einv − VA (U+ ) > 0 (realized at the index-1 saddle
Uinv whose unstable direction joins Ω+ and Ω− , and for N ∈ {3, 4, 5}, U± are the sole
critical points in Ω). At Uinv , the Morse index is ind(Uinv ) = 1 with Hessian nullity
2(m − 1) where m = #{j : aj = aN } (so Uinv is a non-degenerate index-1 saddle
whenever aN −1 > aN ). For N = 3 (SU(3)), the CP barrier has the exact rational Heron
formula


a1 a2 a3 1
1
1 2
∆ECP (SU(3); a1 , a2 , a3 ) =
+
−
> 0,
(12)
2
a1 a2 a3
2

H (A)
P
and for all N ≥ 3 near ∆H (A) ↓ 0, ∆ECP (A) = 2(a−33∆
+ O(∆3H ).
−
a−3 )
N

j<N

j

(c) (SO(N ) parity-flip classification) On SO(N ) (N ≥ 2) with det A < 0, take canonical
form A = diag(a1 , . . . , aN −1 , −aN ) (a1 ≥ · · · ≥ aN > 0). If aN −1 > aN , then O = IN
is the unique global minimum with exact Hessian floor 12 (aN −1 − aN ) > 0. If instead
aN −m > aN −m+1 = · · · = aN with multiplicity m ≥ 2 (setting a0 := +∞), the global
minimum set of VA on SO(N ) is the smooth compact (m − 1)-dimensional submanifold


Mmin = diag IN −m , (Im − 2vv T ) diag(1, . . . , 1, −1) : v ∈ S m−1 ∼
(13)
= RPm−1 .
6


The curvature dichotomy (Theorems 1.1–1.2) and the Morse classification (Theorem 1.3)
directly determine the dynamical phase diagram of the reversible BGW Langevin diffusion across
all four regimes.
Theorem 1.4 (Four-Regime Dynamical Spectral-Gap Structure and Strong-Coupling Log–
Sobolev Bounds). Consider the reversible BGW Langevin diffusion −LG,βA = −∆G +β⟨∇VA , ∇·⟩
on (G, dµG,βA ) with a1 ≥ · · · ≥ aN > 0.
(a) (Strong-coupling Bakry–Émery LSI and spectral-gap lower bound) Whenever G ∈ {SU(N ),
SO(N ), Sp(n)} (with N ≥ 3 for SO(N )) and 0 ≤ β < ρG /|Λmin (G, A)|, the Bakry–Émery
criterion yields the non-asymptotic lower bound
λ1 (G, βA) ≥ αLSI (G, βA) ≥ ρG + βΛmin (G, A) > 0.

(14)

In particular, the certified fast-mixing threshold βBE (G, A) = ρG /|Λmin (G, A)| equals 2(aN1−2
+a2 )
N
3
on SO(N ) (N ≥ 3), n+1
2a1 on Sp(n), 2µmax (a) on unfrustrated SU(N ), and 2µmax (a1 ,a2 ,−a3 )
(with the explicit radical formula (8)) on SU(3) at θ = 0, strictly improving the operator-norm
threshold ρG /a1 on SO(N ) (N ≥ 3), unfrustrated SU(N ), and SU(3) at θ = 0 whenever
a1 > a2 (while matching ρSp(n) /a1 on Sp(n)).

(b) (Regime I: Two-sided subcritical Θ(β) spectral-gap bounds) Whenever VA has a unique
non-degenerate global minimum U0 ∈ G with κ0 := λmin (HessG VA (U0 )) > 0 and every
other critical point U∗ ∈ Crit(VA ) \ {U0 } satisfies λmin (HessG VA (U∗ )) < 0 (even if U∗ is
degenerate; this holds for arbitrary a1 ≥ · · · ≥ aN > 0 on U(N ), Sp(n), SO(N ) with σ = +1,
SO(N ) with σ = −1 and aN −1 > aN , SU(N ) at θ = π with ∆H (A) < 0 for all N ≥ 2, and
SU(N ) at θ = 0 for N ∈ {2, 3}), there exist constants 0 < c1 (A, G) ≤ κ0 and β0 (A, G) > 0
such that for all β ≥ β0 ,
c1 (A, G) β ≤ λ1 (G, βA) ≤ κ0 β + O(β 1/2 ).

(15)

(c) (Regime II: One-sided critical Dashen ϕ4 upper bound O(β 1/2 )) On SU(N ) (N ≥ 3) at
θ = π with ∆H (A) = 0, there exist constants Ccrit (A) > 0 and β0 (A) > 0 such that for all
β ≥ β0 (A),
αLSI (SU(N ), βA; π) ≤ λ1 (SU(N ), βA; π) ≤ Ccrit (A) β 1/2 .
(16)
(d) (Regime III: One-sided supercritical exponential CP-freezing upper bound) On SU(N )
(N ≥ 3) at θ = π with ∆H (A) > 0, letting dG = N 2 − 1, there exist constants CA,N > 0
and β0 (A) > 0 such that for all β ≥ β0 (A),
αLSI (SU(N ), βA; π) ≤ λ1 (SU(N ), βA; π) ≤ CA,N β 2+dG /2 e−β∆ECP (A) ,

(17)

with zero ε-loss in the exact exponent ∆ECP (A) > 0 (and explicit closed-form exponent (12)
for SU(3)).
(e) (Regime IV: Exact two-sided SO(N ) Goldstone spectral-gap limit) On SO(N ) (N ≥ 2) with
det A < 0 and lowest singular value multiplicity m ≥ 2 (aN −m > aN −m+1 = · · · = aN > 0),
the spectral gap converges to the exact intrinsic Laplace–Beltrami gap of (Mmin , gFrob ) ∼
=
m−1
(RP
, 8gS m−1 ):
m
lim λ1 (SO(N ), βA) = ,
(18)
β→∞
4
while for every finite β ≥ 0 the elementary matrix-entry test function f (O) = ON −1,N yields
1−Eµ [O2

]

the explicit non-asymptotic bound λ1 (SO(N ), βA) ≤ 2 E [O2N −1,N] (whose β → ∞ limit is
µ

m(m+2)−4
1
, coinciding with m
8
4 = 2 at m = 2).

7

N −1,N


Finally, we connect the finite-N algebraic structure of the BGW partition functions ZG (A)
across O(N ), U(N ), SU(N ), SO(N ), and Sp(n) by specializing classical negative-dimension
Jack-polynomial duality and Baik–Rains Toeplitz–Hankel factorizations to anisotropic BGW
cumulants and establishing an unconditional non-asymptotic Schur hook-length exponential
decay bound for the topological susceptibility in strong coupling.
Theorem 1.5 (Anisotropic Negative-Dimension Jack Cumulants, Recalled Baik–Rains Factorizations, and Unconditional Schur-Hook Topological Decay).
(a) (All-order negative-dimension Jack duality) For XO = ATO AO (N × N , power sums pk =
k )), X = A† A (N × N ), and quaternionic Y
2
2
Tr(XO
U
Sp = diag(a1 , . . . , an ) (n × n, power
U U
†
k ), so Tr(A A )k = 2q ), the anisotropic BGW partition functions are
sums qk = Tr(YSp
k
Sp Sp
the matrix-argument Jack hypergeometric functions


(2) N 1
(1)
ZO(N ) (AO ) = 0 F1
ZU(N ) (2AU ) = 0 F1 N ; XU ,
; XO ,
2 4

(1/2)
ZSp(n) (ASp ) = 0 F1
2n; YSp ,
R
†
where ZU(N ) (2AU ) = U(N ) e2 Re Tr(AU U ) dU . Implementing the classical O(N ) ↔ Sp(−2n)
negative-dimension principle [28, 35, 14, 17] via Macdonald’s Jack-polynomial duality, for
O(N )
every degree d ≥ 1 the homogeneous cumulant Kd
(p1 , . . . , pd ) is a rational function of
N whose Pochhammer denominators vanish only within {i − 2j + 1 : i, j ≥ 1, ij ≤ d} ⊂
O(N )
[−(2d − 2), d − 1] ∩ Z (in particular, Kd
is regular for all integers N ≥ d, and under
Sp(n)
N 7→ −2n the poles of Kd
lie in {(2j − i − 1)/2 : i, j ≥ 1, ij ≤ d} ⊂ [−(d − 1)/2, d − 1],
Sp(n)
so Kd
is regular for all integers n ≥ d), satisfying the rational-function identity


O(N )
Sp(n)
Kd
p1 , . . . , p d
= Kd
q1 , . . . , q d
(∀ d ≥ 1).
(19)
N 7→−2n, pk 7→−2qk

(b) (Anisotropic central-moment variance and skewness laws) Explicitly, for d =P
1, 2, 3 (valid
M
1
for N ≥ d on O(N ), U(N ) and n ≥ d on Sp(n)), writing xi = a2i and x̄ = M
i=1 xi ,
PN
PN
2
3
O(N )
O(N )
i=1 (xi − x̄)
i=1 (xi − x̄)
K2
=−
, K3
=
, (20)
4N (N − 1)(N + 2)
3N (N − 2)(N − 1)(N + 2)(N + 4)
PN
P
2
3
2 N
U(N )
U(N )
i=1 (xi − x̄)
i=1 (xi − x̄)
K2
=−
, K3
=
,
2N (N − 1)(N + 1)
3N (N − 2)(N − 1)(N + 1)(N + 2)
Pn
P
n
2
3
Sp(n)
Sp(n)
i=1 (xi − x̄)
i=1 (xi − x̄)
K2
=−
,
K3
=
.
(21)
8n(n − 1)(2n + 1)
24n(n − 2)(n − 1)(n + 1)(2n + 1)
In particular, K2G (A) ≤ 0 for every external field A, with K2G (A) = 0 if and only if A is
isotropic (a1 = · · · = aM ), while K3G (A) is proportional to the exact third central moment
(skewness) of {a2i }.
(c) (Recalled Baik–Rains Toeplitz–Hankel factorizations and non-asymptotic Schur-hook decay
of χtop ) For isotropic coupling (e2β Re Tr U on U(N ), i.e. A = 2βIN , and eβ Tr O on O± (M )
and Sp(n), i.e. A = βI), recalling the finite-N Baik–Rains Toeplitz–Hankel factorizations [2],
for every n ≥ 1 and every β ∈ C,
ZU(2n) (2βI) = ZSO(2n+1) (βI) ZO− (2n+1) (βI),
ZU(2n−1) (2βI) = ZO+ (2n) (βI) ZSp(n−1) (βI),
with ZSp(0) := 1. Moreover, for the fixed-winding integral
Z
(ν)
ZU(N ) (2βI) :=
(det U )−ν e2β Re Tr U dU
U(N )

8

(ν ∈ Z≥0 )

(22)


and every N ≥ 1, β > 0,
(ν)

0<

ZU(N ) (2βI)
(0)

ZU(N ) (2βI)

βN ν


≤ Qν−1 (N +c)! ≤
c=0

c!

βN
N!

ν
.

(23)

Consequently, in the Gross–Witten–Wadia scaling 2β = λN , for every 0 < λ < 2/e and
every N ≥ 1, the U(N ) winding-sector variance (entering the θ-curvature of log ZSU(N ) via
 P
P
(ν) 
2 (ν)
Fourier decomposition) χtop,N (λ) :=
ν∈Z ν ZU(N ) /
ν∈Z ZU(N ) decays exponentially
in N :
 N
2rN (1 + rN )
(λN/2)N
eλ
0 < χtop,N (λ) ≤
,
rN :=
≤
.
(24)
3
(1 − rN )
N!
2

1.3

Related Work and Attribution

To separate new contributions from classical foundations cleanly, the primary new results of this
paper are: (i) the non-Abelian Horn–Dashen minimax curvature floor on SU(N ) (Theorem 1.1(c)),
(ii) the N ≤ 3 vs. N ≥ 4 curvature CP-breaking dichotomy with its SU(3) Pólya–Handelman
certificate and global O− (N ) optimality Lemma 4.1 (Theorem 1.2), (iii) the self-contained
Witten-commutator and IMS proof of Regime I Θ(β) relaxation valid even at degenerate
saddles (Theorem 1.4(b)), and (iv) the exact two-sided SO(N ) Goldstone spectral-gap limit
limβ→∞ λ1 = m/4 (Theorem 1.4(e)). The remaining components build upon and specialize
established literature:
 Bakry–Émery curvature in lattice Yang–Mills theory: The bi-invariant Ricci constants (5)
follow classically from Milnor’s Killing-form formula [33, 23], and Bakry–Émery curvature
on compact gauge groups has been applied to strong-coupling lattice Yang–Mills Langevin
dynamics by Shen, Zhu, and Zhu [37] (see also [11]). What is new here is the exact anisotropic
external-field Hessian analysis: pointwise off-diagonal elimination across all four classical
groups (Theorem 1.1(a)–(b)), the unconditional non-Abelian Horn–Dashen minimax duality
on SU(N ) (Theorem 1.1(c)), and the universal N ≤ 3 vs. N ≥ 4 CP-breaking curvature
dichotomy (Theorem 1.2).
 Dashen θ = π transition in chiral QCD: The harmonic-sum criterion ∆H (A) = 0, the secondorder nature of the θ = π transition, and the SU(3) chiral-Lagrangian vacuum energy go
back to Dashen [16], Witten [42], Creutz [13], and Smilga [39] on the diagonal Cartan torus.
Theorem 1.3 elevates these results to a complete non-Abelian critical-point classification
on SU(N ) and SO(N ), establishing exact all-N Morse indices and nullities, mountain-pass
exclusion of critical points below Einv , the closed-form rational Heron barrier (12), and the
SO(N ) minimal manifold RPm−1 .
 Semiclassical spectral gaps and Morse–Bott asymptotics: Semiclassical spectral-gap and
Eyring–Kramers metastability estimates for reversible diffusions go back to Witten [43], Simon [38], Helffer–Sjöstrand [22], Cycon–Froese–Kirsch–Simon [15], Bovier–Eckhoff–Gayrard–
Klein [6], Helffer–Klein–Nier [21], and Menz–Schlichting [32]. Theorem 1.4 synthesizes
the four-regime BGW spectral-gap structure via self-contained proofs, including a Wittencommutator and IMS argument valid even at degenerate saddles (Regime I), one-sided
spectral-gap and LSI upper bounds in Regimes II–III (with a zero-ε-loss Lipschitz ramp in
Regime III), and the exact two-sided SO(N ) Goldstone limit limβ→∞ λ1 = m/4 (Regime IV).
 Integrable matrix factorizations and negative-dimension duality: The isotropic Toeplitz–
Hankel factorizations (22) are classical identities of Baik and Rains [2] (recalled and re-derived
in Section 7 for completeness), and the O(N ) ↔ Sp(−2n) negative-dimension correspondence
is a classical principle due to King [28], Mkrtchyan [35], Cvitanović–Kennedy [14], and

9


Forrester [17]. Theorem 1.5 applies this Jack-hypergeometric mechanism to extract the
explicit anisotropic central-moment variance and skewness laws (20)–(21) alongside the
elementary non-asymptotic Schur hook-length bound (23)–(24).

2

Preliminaries: Bi-Invariant Geometry and Ricci Curvature

Let G ⊂ U(M ) be a compact Lie group equipped with the bi-invariant Riemannian metric
induced by (2). Left-invariant geodesics through U ∈ G take the form γ(t) = U etX (X ∈ g). For
VA (U ) = − Re Tr(A† U ), differentiating twice along γ(t) yields
⟨∇VA (U ), X⟩g =
HessG VA (U )(X, X) =

d
VA (U etX ) = − Re Tr(A† U X),
dt t=0

(25)


d2
VA (U etX ) = − Re Tr(A† U X 2 ) = Tr H(U ) X † X ,
2
dt t=0

(26)

where H(U ) := 12 (A† U + U † A) is Hermitian (real symmetric for G = SO(N ) and quaternionicHermitian for G = Sp(n)), and in the last step we used X † = −X, so −X 2 = X † X ⪰ 0 is
Hermitian positive semidefinite.
Proof of the Ricci constants (5). For any compact Lie group with bi-invariant metric ⟨·, ·⟩g , the
PG
∥[X, ea ]∥2g = − 14 Bg (X, X), where {ea } is any
Milnor formula [33] gives RicG (X, X) = 14 da=1
orthonormal basis of g and Bg (X, Y ) = Tr(adX adY ) is the Killing form. Using the standard
Killing forms of the classical compact Lie algebras in their defining representations [23]:
N
 On su(N ) (N ≥ 2): Bsu(N ) (X, Y ) = 2N Tr(XY ) = −2N ⟨X, Y ⟩g , so RicSU(N ) = 2N
4 I = 2 I.

 On so(N ) (N ≥ 3): Bso(N ) (X, Y ) = (N − 2) Tr(XY ) = −(N − 2)⟨X, Y ⟩g , so RicSO(N ) =
N −2
4 I.
 On sp(n) ⊂ u(2n) (n ≥ 1): Bsp(n) (X, Y ) = 2(n + 1) Tr(XY ) = −2(n + 1)⟨X, Y ⟩g , so

RicSp(n) = 2(n+1)
I = n+1
4
2 I.
On u(N ) = u(1) ⊕ su(N ), the central direction iIN commutes with all of u(N ) and thus has
zero Ricci curvature, while su(N ) retains N2 I. Every rational value in (5) is independently
re-certified directly from explicit orthogonal matrix bases without square roots in Layer 1
(src/verify zero float.py). Note the exact low-rank consistency ρSU(2) = 1 = ρSp(1) under
SU(2) ∼
= Sp(1) and ρSU(4) = 2 = 2ρSO(6) under the double cover SU(4) → SO(Λ2 C4 ) ∼
= SO(6):
the induced representation maps X = √i2 diag(1, −1, 0, 0) ∈ su(4) (with ∥X∥2su(4) = 1) to
√
√
Y ∈ so(6) with eigenvalues (±i/ 2, ±i/ 2, 0, 0) on Λ2 C4 , so ∥Y ∥2so(6) = 2∥X∥2su(4) , scaling the
metric by 2 and halving Ricci curvature.

3

Proof of Theorem 1.1: Off-Diagonal Elimination and Horn–
Dashen Duality

Proof of Theorem 1.1(a). Fix U ∈ G and let H = H(U ) have sorted eigenvalues h1 ≤ · · · ≤ hM .
For any X ∈ g with ∥X∥2g = Tr(X † X) = 1, the matrix P := X † X is Hermitian positive
semidefinite with Tr(P ) = 1. Let p1 ≥ p2 ≥ · · · ≥ pM ≥ 0 be the eigenvalues of P in
non-increasing order. By von Neumann’s trace inequality [41] (see also [5]),
HessG VA (U )(X, X) = Tr(HP ) ≥

M
X

hk pk .

(27)

k=1

We now evaluate the minimum of the right-hand side over the spectral constraints imposed by
each Lie algebra g:
10


P
P
hk pk ≥ h1 . Equality is attained by
 G = U(N ): Here pk ≥ 0 with N
k=1 pk = 1, so
†
X = iv1 v1 ∈ u(N ) where Hv1 = h1 v1 .
 G = Sp(n): Both H and P = X † X are quaternionic-Hermitian (M = 2n), so their
Pn eigenvalues come in Kramers
pairs
(h
,
h
,
.
.
.
,
h
,
h
)
and
(p
,
p
,
.
.
.
,
p
,
p
)
with
2
1 1
n n
1 1
n n
k=1 pk = 1.
Pn
Thus Tr(HP ) ≥ 2 k=1 hk pk ≥ h1 . Equality is attained on the unit quaternionic Cartan
element X = √12 (iv1 v1† − i(J v̄1 )(J v̄1 )† ) ∈ sp(n) supported on the lowest Kramers eigenspace
of H.
 G = SO(N ): Every skew-symmetric real matrix X ∈ so(N ) has purely imaginary eigenvalues
2 = XT X
in conjugate pairs ±iσk (plus a single 0 if N is odd), so the eigenvalues of P = −XP
2
2
2
2
come in exact pairs (σ1 , σ1 , . . . , σ⌊N/2⌋ , σ⌊N/2⌋ ) (plus 0 if N is odd) satisfying 2 k σk2 = 1.
Inequality (27) therefore gives
⌊N/2⌋

Tr(HP ) ≥

X
k=1

h1 + h2
(h2k−1 + h2k )σk2 ≥
2

!
2

X
k

σk2

=

h1 + h2
.
2

Equality is attained by X = √12 (v1 v2T − v2 v1T ) ∈ so(N ), where v1 , v2 are orthonormal real
eigenvectors of H for h1 , h2 .
 G = SU(N ): Write X = iK with K ∈ isu(N ) Hermitian, Tr(K) = 0, and Tr(K 2 ) = 1. Let
κ1 , . . . , κN ∈ R be the eigenvalues of K ordered so that κ21 ≥ κ22 ≥ · · · ≥ κ2N . Then pk = κ2k ,
P
PN
2
2
while N
k=1 κk = Tr(K) = 0 and
k=1 κk = Tr(K ) = 1. Applying (27) gives

Tr(HK 2 ) ≥

N
X

hk κ2k ≥ Pmin

k=1

N
X

P xk2 =0 k=1
xk =1

hk x2k = µmin (h1 , . . . , hN ).

P
†
∗
Conversely, choosing K = N
k=1 xk vk vk ∈ isu(N ) diagonal in an eigenbasis {vk } of H,
where x∗ attains µmin (h), achieves equality.
This completes the proof of part (a).
Proof of Theorem 1.1(b). For U(N ) and Sp(n), since ∥H(U )∥op ≤ ∥A† U ∥op = a1 , we have
h1 ≥ −a1 , attained at U = −IM ∈ G. For SO(N ) with N ≥ 3 and A = diag(a1 , . . . , aN −1 , σaN ),
Ky Fan’s inequality [29, 5] applied to the real symmetric matrix H(O) = 12 (AT O + OT A) gives
−(h1 + h2 ) ≤ σ1 (H(O)) + σ2 (H(O)) ≤ σ1 (AT O) + σ2 (AT O) = a1 + a2 ,
so 12 (h1 + h2 ) ≥ − 12 (a1 + a2 ). Because N ≥ 3, the diagonal matrix O = diag(−1, −1, 1, . . . , 1) lies
in SO(N ) (det O = +1) and satisfies H(O) = diag(−a1 , −a2 , a3 , . . . , σaN ), whose two smallest
eigenvalues are −a1 , −a2 for both σ = +1 and σ = −1, attaining − 12 (a1 + a2 ). For N = 2,


cos ϕ − sin ϕ
O =
∈ SO(2) gives 12 (h1 + h2 ) = 12 Tr(AT O) = 12 (a1 + σa2 ) cos ϕ, whose
sin ϕ cos ϕ
minimum is − 12 |a1 + σa2 |.
To prove part (c), we first isolate two short structural lemmas on the Dashen functional
MN (w; α).
Lemma 3.1 (At-Most-One Negative Cosine Lemma). Let w1 ≥ w2 ≥ · · · ≥ wN ≥ 0 and
∗ ) of M (w; α) in (4) such that
α ∈ (−π, π]. There exists a maximizer ψ ∗ = (ψ1∗ , . . . , ψN
N
∗
∗
∗
∗
cos ψ1 ≥ cos ψ2 ≥ · · · ≥ cos ψN and cos ψk ≥ 0 for all k = 1, . . . , N − 1.

11


P
Proof. By compactness of the (N − 1)-torus { ψk ≡ α}, a maximizer ψ ∗ P
exists. By the
∗
∗
∗
rearrangement inequality,
ψ so that cos ψ1 ≥ · · · ≥ cos ψN preserves
ψk∗ (mod 2π)
P permuting
∗
and cannot decrease wk cos ψk . Suppose for contradiction that two distinct indices i < j satisfy
P
∗
cos ψi∗ < 0 and cos ψj∗ < 0. Shifting ψi∗ 7→ ψi∗ − π and ψj∗ 7→ ψj∗ + π preserves N
k=1 ψk (mod 2π)
∗
∗
∗
while flipping both cos ψi and cos ψj to strictly
positive values − cos ψi > 0 and − cos ψj∗ > 0.
P
If wi > 0 or wj > 0 this strictly increases
wk cos ψk∗ , a contradiction; if wi = wj = 0, the shift
yields an equally optimal maximizer with strictly fewer negative cosines. Repeating eliminates
∗ < 0.
all pairs of negative cosines, leaving at most cos ψN
Lemma 3.2 (Exact SU(N ) Trace-Maximum
Formula). For any B ∈ MN (C) with singular
Q
values s1 ≥ · · · ≥ sN ≥ 0 and det B = eiγ N
s
k=1 k (with γ ∈ (−π, π] when sN > 0, and arbitrary
γ when sN = 0),
max Re Tr(BU ) = MN (s1 , . . . , sN ; −γ mod 2π).
U ∈SU(N )

Proof. Write the singular value decomposition B = V1 ΣV2† with V1 , V2 ∈ U(N ), Σ = diag(s1 ,
. . . , sN ), and det(V1 V2† ) = eiγ . Setting Ũ := V2† U V1 ∈ U(N ), the condition U ∈ SU(N ) is
equivalent to det Ũ = det(V2† V1 ) = det(V1 V2† ) = eiγ . At any global maximizer Ũ∗ of Re Tr(ΣŨ )
on {det Ũ = eiγ }, first-order stationarity on su(N ) gives ΣŨ∗ − Ũ∗† Σ = 2iλIN (λ ∈ R), so
ΣŨ∗ is normal and commutes with Σ2 . When sN > 0 (Σ invertible), this implies that Ũ∗
preserves every eigenspace of Σ, where we may diagonalize each unitary block without altering
iψ1
iψN
det
P Ũ∗ or Tr(ΣŨ∗ ). Thus the maximum is attained on diagonal Ũ = diag(e , . . . , e ) with
ψk ≡ γ (mod 2π), yielding MN (s1 , . . . , sN ; γ mod 2π) = MN (s1 , . . . , sN ; −γ mod 2π) by
ψ 7→ −ψ. When sN = 0 (of any P
multiplicity), taking sk ↓ 0+ along strictly positive spectra
−1
yields maxU ∈SU(N ) Re Tr(BU ) = N
k=1 sk = MN (s; −γ) by continuity (equivalently, the free
phase ψN on ker Σ absorbs any γ).
Proof of Theorem 1.1(c). Write A = eiθ/N D with D = diag(a1 , . . . , aN ) ⪰ 0. By (26), swapping
the order of the two infima gives

−Λmin (SU(N ), A; θ) = sup
max Re Tr (−K 2 A† )U .
(28)
K∈isu(N ) U ∈SU(N )
Tr(K 2 )=1

For any fixed K ∈ isu(N ) with Tr(K 2 ) = 1, set P := K 2 ⪰ P
0, let x1 , . . . , xP
N ∈ R be the
eigenvalues of K ordered so that x21 ≥ x22 ≥ · · · ≥ x2N (note that
xk = 0 and
x2k = 1), and
set B := −P A† = −e−iθ/N P D. Let s1 ≥ · · · ≥ sN ≥ 0 be the singular values of B, which equal
those of P D.
Because P ⪰ 0 and D ⪰ 0, we have det(P D) = det(P ) det(D) ≥ 0, so when sN > 0, det B =
(−1)N e−iθ det(P D) has argument γ ≡ N π − θ (mod 2π). Notice that MN (s; −γ) = MN (s; γ)
by ψ 7→ −ψ. By Lemma 3.2,
max Re Tr(BU ) = MN (s1 , . . . , sN ; α),

U ∈SU(N )

α := (N π − θ) mod 2π.

Let ψ ∗ be a maximizer of MN (s; α) satisfying Lemma 3.1, and write ck := cos ψk∗ , so that
c1 ≥ c2 ≥ · · · ≥ cN −1 ≥ 0 and cN −1 ≥ cN . Set wk := ak x2k (note that sk (P ) = x2k and
sk (D) = ak are both sorted non-increasingly). By Horn’s weak multiplicative majorization
theorem [26, 5], for every m ∈ {1, . . . , N },
m
X
k=1

sk (P D) ≤

m
X

sk (P )sk (D) =

k=1

m
X
k=1

We split into two cases according to the sign of cN :
12

wk .

(29)


 Case 1: cN ≥ 0. Then c1 ≥ · · · ≥ cN ≥ 0, so Abel summation applied to (29) gives

MN (s; α) =

N
X

ck sk =

k=1

N
−1
X

(cm − cm+1 )

m=1

m
X
k=1

sk + cN

N
X

sk ≤

k=1

N
X

ck wk ≤ MN (w; α).

k=1

 Case 2: cN < 0. Then c1 ≥ · · · ≥ cN −1 ≥ 0 > cN . Applying Abel summation to (29) for
m = 1, . . . , N − 1 controls the N − 1 non-negative terms:
N
−1
X
k=1

ck sk =

N
−2
X

m
X

m=1

k=1

(cm − cm+1 )

sk + cN −1

N
−1
X
k=1

sk ≤

N
−1
X

ck wk .

k=1

For the single negative weight cN < 0, the elementary reverse minimum-singular-value
inequality sN (P D) = σmin (P D) ≥ σmin (P )σmin (D) = x2N aN = wN (which holds trivially
also when wN = 0) reverses direction upon multiplication by cN < 0:
cN sN (P D) ≤ cN wN .
P
Adding the two inequalities yields MN (s; α) ≤ N
k=1 ck wk ≤ MN (w; α).
Therefore −Λmin (SU(N ), A; θ) ≤ maxP xk =0, ∥x∥=1 MN (a ⊙ x2 ; α). Conversely, every diagonal
i(ψ1 +θ/N ) , . . . , ei(ψN +θ/N ) ) ∈ SU(N )
K = diag(x
1 , . . . , xN ) ∈ isu(N
P
PN ) and2 diagonal U = − diag(e
(with
ψk ≡ α) achieves k=1 ak xk cos ψk , proving exact equality in (6).
P
P
2
when α ≡ 0 (mod 2π), MN (a ⊙ x2 ; 0)
= N
xk =
k=1 ak xk , whose maximum over
p
PFinally,
0, x2k = 1 is µmax (a1 , . . . , aN ). Testing x = ( (N − 1)/N , − √ 1
, . . . ) gives µmax (a) ≥
N (N −1)
P
P
N −1
2 ≤ a with strict inequality whenever a > a (since
a
,
while
a
x
xk = 0 forbids
1
1
1
2
k k
N
x21 = 1).

4

Proof of Theorem 1.2: The N ≤ 3 vs. N ≥ 4 Curvature
Dichotomy

4.1

Part (a): Unconditional CP-Invariance for SU(2) and SU(3) via Exact
Integer SOS

P
P 2
For N = 2 (θ = π),
xk = 0 and
xk = 1 force x21 = x22 = 12 , so M2 ( a21 , a22 ; π) =
maxψ1 +ψ2 =π 21 (a1 cos ψ1 + a2 cos ψ2 ) = 12 (a1 − a2 ).
Now let N = 3 and θ = 0 (so α = π). By Theorem 1.1(c), exchanging the two maxima in (6)
gives
−Λmin (SU(3), A; 0) =
max
µmax (a1 cos ψ1 , a2 cos ψ2 , a3 cos ψ3 ).
ψ1 +ψ2 +ψ3 =π

Let µ∗ := µmax (a1 , a2 , −a3 ), which is the larger root of the quadratic secular polynomial
X
P (µ; d1 , d2 , d3 ) := 3µ2 − 2(d1 + d2 + d3 )µ + (d1 d2 + d2 d3 + d3 d1 ) =
(µ − di )(µ − dj )
1≤i<j≤3

evaluated at (d1 , d2 , d3 ) = (a1 , a2 , −a3 ), yielding (8) directly by the quadratic formula. Because
P (µ; d) is a convex parabola in µ with minimum at µ = 13 (d1 + d2 + d3 ), its larger root satisfies
µmax (d) ≤ µ∗ if and only if the two simultaneous inequalities
3µ∗ − (d1 + d2 + d3 ) ≥ 0

and

hold for all dk = ak cos ψk with ψ1 + ψ2 + ψ3 = π.

13

P (µ∗ ; d1 , d2 , d3 ) ≥ 0

(30)


Proof of (30). By continuity in a3 ≥ 0, it suffices to treat a1 ≥ a2 ≥ a3 > 0. Since
P (a2 ; a1 , a2 , −a3 ) = (a2 − a1 )(a2 + a3 ) ≤ 0 and P (a1 ; a1 , a2 , −a3 ) = (a1 − a2 )(a1 + a3 ) ≥ 0, we
have µ∗ ∈ [a2 , a1 ]. Introduce the non-negative coordinates
z := a3 > 0,

y := a2 − a3 ≥ 0,

x := µ∗ − a2 ≥ 0,

D := 2x + y + 2z > 0.

Solving the secular identity P (µ∗ ; a1 , a2 , −a3 ) = 0 linearly for a1 eliminates all square roots:
a 1 = µ∗ +

x(2z + y + x)
(µ∗ − a2 )(µ∗ + a3 )
= µ∗ +
,
2µ∗ − a2 + a3
D

(31)

which automatically satisfies a1 ≥ µ∗ ≥ a2 ≥ a3 > 0, as verified in Lean 4 by su3 secular
parametrization.
Now parameterize ψ1 , ψ2 ∈ (−π, π) by half-angle tangents t1 = tan(ψ1 /2), t2 = tan(ψ2 /2) ∈
R, with qj := 1 + t2j > 0, cos ψj = (1 − t2j )/qj , sin ψj = 2tj /qj , and cos ψ3 = − cos(ψ1 + ψ2 ) =
(4t1 t2 − (1 − t21 )(1 − t22 ))/(q1 q2 ). Clearing the strictly positive denominators Dq1 q2 and D(q1 q2 )2 ,
the two inequalities (30) become Snum (x, y, z, t1 , t2 ) ≥ 0 and Pnum (x, y, z, t1 , t2 ) ≥ 0. Direct
polynomial expansion establishes the exact integer sum-of-squares identities:
Snum = 2zD(t1 − t2 )2 + Srem (x, y, z, t1 , t2 ),

(32)

2

Pnum = 2x(xt1 − zt2 ) + 2zC31 (t1 − t21 t2 )2 + 2x(zt2 − xt1 t22 )2
+ 4xz 2 (t2 − 2t1 t22 )2 + 2zC13r (t2 − t1 t22 )2 + 2zC33 (t1 t2 − t21 t22 )2 + Prem (x, y, z, t1 , t2 ),
(33)
where
C31 = 7x2 + 8xy + 12xz + 2y 2 + 6yz + 4z 2 ≥ 0,
C13r = 4xy + 2y 2 + 6yz + 4z 2 ≥ 0,
C33 = 7x2 + 12xy + 16xz + 4y 2 + 12yz + 8z 2 ≥ 0,
and where Srem is a sum of 22 monomials with strictly positive integer coefficients (min = 1)
and even degrees in (t1 , t2 ), while Prem is a sum of 70 monomials with strictly positive integer
coefficients (min = 2) and even degrees in (t1 , t2 ). Since x, y, z ≥ 0, every term in (32)–(33)
is non-negative for all (t1 , t2 ) ∈ R2 . Finally, the boundary cases ψ1 = π (c1 = −1, c3 = c2 )
and ψ2 = π (c2 = −1, c3 = c1 ) follow both by continuity of P and directly from exact expanded positive-coefficient polynomials (certified in Lean 4 as su3 boundary psi1 pi nonneg and
su3 boundary psi2 pi nonneg). Both (32) and (33) are formally machine-checked as polynomial
identities over Z (extending automatically to R) in pure-Init Lean 4.36.0 (su3 trace nonneg,
su3 secular nonneg), while the half-angle trigonometric substitution and denominator-clearing
reduction above are proved by hand.

4.2

Part (b): CP-Breaking for Every N ≥ 4 and Exact CP-Invariant Floor

We first establish exact optimality of vflip (r) over all (including non-diagonal) CP-invariant
matrices.
Lemma 4.1 (Exact CP-Invariant Optimality over O− (N )). Let N ≥ 4 and Ar = eiθfrust /N Dr
with Dr = diag(r, 1, . . . , 1) (r ≥ 1) in the frustrated sector N π − θfrust ≡ π (mod 2π). Then for
every CP-invariant U ∈ SU(N ) (meaning Ũ := −e−iθfrust /N U ∈ O− (N )),

λmin HessSU(N ) VAr (U ) ≥ −vflip (r),
with equality attained at Ũ = diag(1, . . . , 1, −1) ∈ O− (N ).
14


Proof. For any Ũ ∈ O− (N ), set H̃ := −H(U ) = 12 (Dr Ũ + Ũ T Dr ), a real symmetric matrix
with sorted eigenvalues λ1 ≥ λ2 ≥ · · · ≥ λN . By Theorem 1.1(a), λmin (HessSU(N ) VAr (U )) =
−µmax (λ1 , . . . , λN ). We bound the eigenvalues of H̃ directly:
1. λ1 ≤ ∥Dr Ũ ∥op = r.
⊥
2. On the (N − 1)-dimensional subspace e⊥
1 , Dr |e⊥ = I, so every unit vector z ∈ e1
1

satisfies ⟨z, H̃z⟩ = ⟨z, Ũ z⟩ ≤ 1. By the Courant–Fischer min-max principle, λ2 ≤
maxz∈e⊥ ,∥z∥=1 ⟨z, H̃z⟩ ≤ 1, hence λk ≤ 1 for all k = 2, . . . , N − 1.
1

3. Since det Ũ = −1, Ũ admits a real unit (−1)-eigenvector v ∈ S N −1 (Ũ v = Ũ T v = −v), so
λN ≤ ⟨v, H̃v⟩ = −⟨v, Dr v⟩ = −(1 + (r − 1)v12 ) ≤ −1.
Because µmax (λ) is componentwise non-decreasing in (λ1 , . . . , λN ) by (3), we conclude
µmax (λ1 , . . . , λN ) ≤ µmax (r, 1, . . . , 1, −1) = vflip (r),
with equality at Ũ = diag(1, . . . , 1, −1).
Proof of Theorem 1.2(b). Part (i) is Lemma 4.1. For part (ii), fix N ≥ 4 and Ar = eiθfrust /N
diag(r, 1, . . . , 1) (r ≥ 1) in the frustrated sector α = π. By (3), the CP-invariant flip value
vflip (r) = µmax (r, 1, . . . , 1, −1) is the unique positive root of the quadratic secular equation


QN,r (µ) := N µ2 − (N − 1)r − (N − 3) µ − (N − 3)r + 1 = 0.
(34)
p
For the symmetric CP-broken branch (9), setting x = ( (N − 1)/N , − √ 1
, . . . ) and ψ =
N (N −1)

(α, γ, . . . , γ) with α+(N −1)γ = π gives a feasible trial pair in (6), so −Λmin (SU(N ), Ar ; θfrust ) ≥
d
π−α
vsym (r). The stationarity condition dα
g(α) = 0 for g(α) := NN−1 r cos α + N1 cos N
−1 is


π − α∗
r(N − 1)2 sin α∗ = sin
.
(35)
N −1
Since the left-hand side strictly increases from 0 to r(N − 1)2 sin Nπ−1 on [0, Nπ−1 ] while the
right-hand side strictly decreases from sin Nπ−1 to 0, (35) has a unique root α∗ (r) ∈ (0, Nπ−1 ),
satisfying sin α∗ (r) ≤ r(N 1−1)2 and hence cos α∗ (r) ≥ 1 − sin2 α∗ (r) ≥ 1 − r2 (N1−1)4 .
′
Strict monotonicity of vsym (r) − vflip (r). By the envelope theorem, vsym
(r) = NN−1 cos α∗ (r),
′
2
while vflip (r) = x1 (r) where x(r) = (x1 , x2 , . . . , x2 , xN ) is the unit eigenvector for vflip (r) in
1⊥ . Since x1 + (N − 2)x2 + xN = 0 and x21 + (N − 2)x22 + x2N = 1, direct algebraic expansion
(eigenvector excess identity in Lean 4) yields the exact identity

N −1
N −2
− x1 (r)2 =
(x2 − xN )2 .
(36)
N
N
From the eigenvector equations (vflip − 1)x2 = (vflip + 1)xN = c with vflip (r) > 1 for r > 1, the
entries x2 and xN share the same sign and satisfy 0 < |xN | < |x2 | and x2 − xN = vflip2+1 x2 . Hence
|x1 | = (N − 2)|x2 | + |xN | ∈ ((N − 2)|x2 |, (N − 1)|x2 |). Consequently 1 = x21 + (N − 2)x22 + x2N <

(N −2)2
−1
4
1
2
x21 + (N − 1)x22 < x21 1 + (NN−2)
2 , which for every N ≥ 4 yields x1 (r) > (N −2)2 +N −1 ≥ 7 > 2
1 √
1|
and therefore |x2 | > N|x−1
> (N −1)
. Combined with vflip (r) ≤ r, (36) gives
2

N −1
N −2
4
1
2(N − 2)
′
− vflip
(r) ≥
·
·
=
.
N
N
(r + 1)2 2(N − 1)2
N (N − 1)2 (r + 1)2
1
′
On the other hand, NN−1 −vsym
(r) = NN−1 (1−cos α∗ (r)) ≤ N (N −1)
3 r 2 . Because 2(N −2)(N −1) ≥
−1
2
12 > 4 ≥ (1 + r ) for every N ≥ 4 and every r ≥ 1 (monotonicity margin N ge 4 in Lean 4),
we conclude that
′
′
vsym
(r) − vflip
(r) ≥

2(N − 2)(N − 1)r2 − (r + 1)2
>0
N (N − 1)3 r2 (r + 1)2
15

(∀ r > 1, N ≥ 4).


At the endpoint r = 1 (where vflip (1) = 1 is degenerate), differentiating (34) directly at
′ (1+ ) = 2N − 4, so v ′ (1+ ) = N −2 and N −1 − v ′ (1+ ) =
(r, µ) = (1, 1) gives (2N − 2)vflip
flip
flip
N −1
N
1
N −1
1
′
′
′
+
N (N −1) > N (N −1)3 ≥ N − vsym (1), confirming vsym (1) > vflip (1 ) as well.
Existence, uniqueness, rational witnesses, and asymptotic law. At r = 1, vflip (1) = 1 while
−3
−1
vsym (1) < NN−1 + N1 = 1. As r → ∞, solving (34) gives vflip (r) = NN−1 r + N N
(N −1) + O(r ),
whereas (9) gives vsym (r) = NN−1 r + N1 cos Nπ−1 + O(r−1 ). For every N ≥ 4, since π 2 < 12 ≤
4(N − 1), we have directly


π
π2
2
N −3
cos
>1−
>1−
=
,
2
N −1
2(N − 1)
N −1
N −1
whereas N = 3 hits exact equality cos(π/2) = 0 = 3−3
3−1 . Thus vsym (r) − vflip (r) crosses zero at a
sym
unique rc (N ) > 1.
For explicit rational upper bounds, evaluating g(0) = NN−1 r + N1 cos Nπ−1 with rational cosine
707 809 866
, 1000 , 1000 for N = 4, 5, 6, 7) produces rational lower bounds vlb satisfying
lower bounds ( 12 , 1000
QN,r (vlb ) > 0 at (N, r) ∈ {(4, 7), (5, 4), (6, 3), (7, 3)}, verified in Lean 4 as cp breaking witness
N4 r7 through cp breaking witness N7 r3, proving rcsym (4) < 7, rcsym (5) < 4, rcsym (6) < 3, and
rcsym (7) < 3.
Finally, set ε := (N − 1)−1 and r = 1 + cε. Expanding (34) in ε gives
vflip (1 + cε) = 1 + cε − cε2 +

c2 4
ε + O(ε5 ),
2

while α∗ = O(ε3 ) implies cos α∗ = 1 − O(ε6 ) and


π2
π2
ε−1 (1 + cε) + cos(πε) + O(ε6 )
2
3
= 1+cε−cε + c −
ε − c−
ε4 +O(ε5 ).
vsym (1+cε) =
1 + ε−1
2
2
Equating vsym − vflip = 0 is equivalent to G(ε, c) := ε−3 (vsym (1 + cε) − vflip (1 + cε)) = (c −
π2
c2
π2
2
2 ) − ( 2 + c − 2 )ε + O(ε ) = 0. Since both vflip (1 + cε) (from the smooth quadratic (34) with
discriminant bounded away from 0) and vsym (1 + cε) (with α∗ (ε, c) = O(ε3 ) real-analytic in (ε, c)
2
2
2
2
near (0, π2 ) by (35)) are smooth in (ε, c) near (0, π2 ) with G(0, π2 ) = 0 and ∂c G(0, π2 ) = 1 ̸= 0,
2
4
the implicit function theorem yields a unique smooth branch c(ε) = π2 + π8 ε + O(ε2 ) uniformly
as ε → 0+ , proving (10). Table 1 displays 30-digit-certified outward-rounded mpmath.iv interval
enclosures (computed at 55-digit working precision) of rcsym (N ) alongside (10).
Remark 4.2 (Global optimality and structure of the CP-breaking transition). Lemma 4.1 and
Theorem 1.2(b) prove that (i) over all CP-invariant matrices (Ũ ∈ O− (N )) the exact curvature
floor is −vflip (r) and (ii) for every r > rcsym (N ) the global curvature minimizer breaks CP,
so the true CP-breaking threshold obeys rc (N ) ≤ rcsym (N ). Note that for r < rcsym (N ),
asymmetric nonnegative-cosine configurations can exceed vsym (r) while remaining strictly below
vflip (r) (for instance, at N = 4, r = 2 and ψ = (0, − π2 , − π2 , 0), µmax (2, 0, 0, 1) ≈ 1.64039 >
vsym (2) ≈ 1.62672, yet < vflip (2) ≈ 1.69300, verified in tests/test bgw adversarial.py).
Multi-start unconstrained optimization over x ∈ 1⊥ for N ∈ {4, 5, 6} (archived in tests/test
bgw adversarial.py) agrees with max(vflip (r), vsym (r)) to < 10−9 , motivating the conjectural
equality rc (N ) = rcsym (N ) and first-order jump (Open Problem 1).

5

Proof of Theorem 1.3: Abelianization, Morse Theory, and the
Dashen Transition

Proof of Theorem 1.3(a). By (25), U ∈ G is a critical point of VA iff Re Tr(A† U X) = 0 for all
X ∈ g, which is equivalent to the skew-Hermitian part 12 (A† U −U † A) being orthogonal to g under
16


Table 1: Outward-rounded interval enclosures (src/hp certify.py, 30-digit certified width
2 × 10−30 , computed at 55-digit working precision) for the symmetric CP-breaking curvature
threshold rcsym (N ) (N ≥ 4) in the frustrated sector N π − θ ≡ π (mod 2π), compared against
2
4
the two-term asymptotic law rasym (N ) = 1 + 2(Nπ−1) + 8(Nπ−1)2 (Theorem 1.2(b)).
N

Certified rcsym (N ) (12 digits)

(N − 1)(rcsym (N ) − 1)

rasym (N )

Relative error in rc − 1

4
5
6
7
8
9
10
11
21
51
101
∞

6.40825210332
3.70173119792
2.78375371104
2.32496102501
2.05128572246
1.87013589075
1.74165567118
1.64592377158
1.28068746399
1.10378056103
1.05059199840
1

16.22475631
10.80692479
8.91876856
7.94976615
7.35900006
6.96108713
6.67490104
6.45923772
5.61374928
5.18902805
5.05919984
π 2 /2 = 4.93480220

3.99783811
2.99470907
2.47400590
2.16069304
1.95346432
1.80710241
1.69863403
1.61524158
1.27718045
1.10356650
1.05056564
1

4.46 × 10−1
2.62 × 10−1
1.74 × 10−1
1.24 × 10−1
9.30 × 10−2
7.24 × 10−2
5.80 × 10−2
4.75 × 10−2
1.25 × 10−2
2.06 × 10−3
5.21 × 10−4
0

⟨·, ·⟩g . On U(N ), SO(N ) (for real A, O), and Sp(n) (for quaternionic A, U ), the skew-Hermitian
part already lies in g, forcing A† U − U † A = 0. On SU(N ), the orthogonal complement of su(N )
in u(N ) is R(iIN ), forcing A† U − U † A = 2iλIN for some λ ∈ R. In all cases U † A = A† U − 2iλIN
commutes with A† U , so A† U is normal and commutes with (A† U )(U † A) = A† A. Thus A† U
preserves every eigenspace of A† A. When a1 > · · · > aN > 0 are distinct, A† U and hence U
are diagonal, U = diag(eiϕ1 , . . . , eiϕN ) (in the canonical frame where A = eiθ/N diag(a)), and
the stationarity equation
A† U − U † A = 2iλIN reads aj sin(ϕj − θ/N ) = λ, or equivalently
P
aj sin ϕ̃j = λ with
ϕ̃j ≡ −θ (mod 2π) (sign-equivalent to θ under ϕ̃ 7→ −ϕ̃).
Proof of Theorem 1.3(b). At θ = π, write A = eiπ/N diag(a1 , . . . , aN ) and introduce the phaseshifted unitary Ũ := e−iπ/N U ∈ U(N ), which obeys det Ũ = −1 and VA (U ) = − Re Tr(diag(a) Ũ ).
Under the exact CP involution C(U ) := e2πi/N U on SU(N ), one has det C(U ) = e2πi det U =
]) = Ũ , and VA (C(U )) = VA (U ). On diagonal Ũ = diag(eiϕ1 , . . . , eiϕN ), so U =
1, C(U
P
P
iπ/N
e
diag(eiϕ1 , . . . , eiϕN ) ∈ SU(N ) with ϕj ≡ π (mod 2π), we have VA (U ) = − N
j=1 aj cos ϕj .
†
By part (a) (and block-diagonalization inside
q degenerate eigenspaces of A A), every critical
point satisfies aj sin ϕj = λ with cos ϕj = sj

1 − λ2 /a2j (sj ∈ {±1}).

Spectral-winding barrier separation. Suppose U ∈ SU(N ) is such that Ũ = e−iπ/N U has
−1 in its spectrum, with unit eigenvector v ∈ CN (Ũ v = −v, Ũ † v = −v). Using the standard
⊥
Hermitian inner product ⟨a, b⟩ = a† b and writing ej = v̄j v + e⊥
j and Ũ ej = −v̄j v + wj with
⊥
2
⊥
2
2
∥ej ∥ = ∥wj ∥ = 1 − |vj | , Cauchy–Schwarz gives
⊥
2
Re(Ũjj ) = Re⟨ej , Ũ ej ⟩ = −|vj |2 + Re⟨e⊥
j , wj ⟩ ≤ 1 − 2|vj | .
P
Multiplying by aj > 0 and summing (using
|vj |2 = 1 and aj ≥ aN ) yields


N
N
N
N
−1
X
X
X
X
−VA (U ) =
aj Re(Ũjj ) ≤
aj − 2
aj |vj |2 ≤ 
aj  − aN = −Einv ,
j=1

j=1

j=1

(37)

(38)

j=1

so VA (U ) ≥ Einv . Consequently, the open sublevel set Ω := {U ∈ SU(N ) : VA (U ) < Einv }
lies strictly inside U− := {U ∈ SU(N ) : −1 ∈
/ spec(Ũ )}. On U− , every eigenvalue of Ũ has a
unique continuous principal argument Arg(λj (Ũ )) ∈ (−π, π), so the principal spectral winding
P
W (U ) := π1 N
j=1 Arg(λj (Ũ )) is continuous and takes values in the odd integers 2Z + 1 (since
17


det Ũ = −1). Hence W is locally constant on Ω and obeys W (C(U )) = −W (U ), splitting Ω into
the strictly disjoint C-conjugate open sets Ω+ := {U ∈ Ω : W (U ) ≥ +1} and Ω− := {U ∈ Ω :
W (U ) ≤ −1} = C(Ω+ ).
Classification of global minima. At any global minimizer U of VA on SU(N ), Lemma 3.1 and
the rearrangement inequality ensure that (up to block-diagonalization in degenerate eigenspaces)
Ũ = diag(eiϕ1 , . . . , eiϕN ) has at most one negative cosine, which sits at index N (since aN is
smallest), with aj sin ϕj = λ. Moreover, any global minimizer with λ > 0 must have winding
W (U ) = +1:Pif all ϕj ∈ [0, π/2] summed to (2k
P+ 1)π with k ≥ 1, rescaling ϕj 7→ ϕj /(2k + 1)
ϕ
aj cos ϕj ; similarly, if ϕN = π − θN ∈ (π/2, π)
would
keep
=
π
while
strictly
increasing
j
P
and j<N θj = θN + 2πk (k ≥ 1), flipping ϕN to θN and scaling all N positive angles down
to sum to π strictly increases every cosine. By C-symmetry (λ 7→ −λ), it suffices to solve for
λ ∈ (0, aN ] with W (U ) = +1, letting θj (λ) := arcsin(λ/aj ) ∈ (0, π/2]:
P
 Branch 1 (all cosines ≥ 0): F1 (λ) := N
j=1 θj (λ) = π. Since F1 is strictly increasing and
P −1
convex on (0, aN ] with F1 (0) = 0 and F1 (aN ) = π2 + N
j=1 θj (aN ), a solution exists iff
PN −1
π
j=1 θj (aN ) ≥ 2 , in which case it is unique.
P −1
 Branch 2 (cos ϕN < 0, all others > 0): ϕN = π − θN (λ), so F2 (λ) := N
θj (λ) − θN (λ) =
PN −1 j=1
π
′
0. Note that F2 (0) = 0, F2 (0) = ∆H (A), and F2 (aN ) =
j=1 θj (aN ) − 2 . Dividing
P
−1 2
2 −1/2 − (a2 − λ2 )−1/2 by the positive factor (a2 − λ2 )−1/2 yields
F2′ (λ) = N
j=1 (aj − λ )
N
N
s
N
−1
X a2 − λ 2
F2′ (λ)
N
=
2 − λ2 − 1.
a
(a2N − λ2 )−1/2
j
j=1
a2 −λ2

For every j < N with aj > aN , the ratio aN2 −λ2 is strictly decreasing in λ ∈ (0, aN ) (while
j
P
if aN −1 = aN with N ≥ 3, then j<N θj (aN ) > π2 places the unique solution on Branch 1
and F2 (λ) > 0 on (0, aN )). Therefore, whenever aN −1 > aN , F2′ (λ)/(a2N − λ2 )−1/2 is strictly
decreasing from aN ∆H (A) to −1:
– If ∆H (A) ≤ 0, then F2′ (λ) < 0 on (0, aN ), so F2 (λ) < 0 on (0, aN ] and neither Branch 2
nor BranchP1 (since F1 (aN ) =
F2 (aN ) + π < π when N ≥ 3; indeed by convexity
aN
π P
π
π
of arcsin,
θ
(a
)
≤
j<N aj = 2 (1 + aN ∆H (A)) ≤ 2 , which also rules
j<N j N
2
out all higher-winding solutions |W | ≥ 3 and any single-negative-cosine solution at
p < N since θp ≤ θN ) has a solution. (In the degenerate case N = 2 with a1 = a2 ,
one has A = ia1 I2 and VA (U ) = −a1 Im Tr(U ) ≡ 0 identically on all of SU(2) ∼
= S3
because Tr(U ) ∈ R on SU(2).) Otherwise Uinv is the unique global minimum (and
when ∆H (A) < 0, Uinv is also the unique local minimum: every other λ = 0 single-flip
point Up = eiπ/N diag(1, . . . , −1p , . . . , 1) with p < N has strictly negative root Hessian
eigenvalue 12 (aN − ap ) < 0 because ∆H < 0 forces aN −1 > aN , while every critical
point with at least two non-positive cosines p < q has 12 (ap cos ϕp + aq cos ϕq ) < 0 since
|λ| ≤ aN < ap forces cos ϕp < 0).
– If ∆H (A) > 0 (N ≥ 3), then F2 rises from 0 to a unique maximum and then strictly
decreases to F2 (aN ): if F2 (aN ) < 0, Branch 2 has a unique root λ∗ ∈ (0, aN ) and
Branch 1 has none; if F2 (aN ) ≥ 0, Branch 2 has no root in (0, aN ) and Branch 1
has a unique root λ∗ ∈ (0, aN ]. Because the Hessian computation below shows
ind(Uinv ) = 1 (so minSU(N ) VA < Einv ), the unique global minima are precisely U± =
∗
∗
eiπ/N diag(e±iϕ1 , . . . , e±iϕN ) ∈ Ω± , with W (U± ) = ±1 and VA (U± ) < Einv . (When N ∈
{3, 4, 5}, any critical point U ∈ Ω has at most one index with cos ϕj ≤ 0: if two distinct
P
PN −2
indices p ̸= q had cos ϕp ≤ 0 and cos ϕq ≤ 0, then −VA (U ) ≤ j ∈{p,q}
aj ≤ j=1
aj ≤
/
PN −1
( j=1 aj )−aN = −Einv , contradicting U ∈ Ω. Hence at least N −1 principal phases satP
N −1
isfy |ϕj | < π2 and at most one lies in (−π, π), yielding |W (U )| = π1 | N
j=1 ϕj | < 2 +1 =
18


N +1
2 ≤ 3; since W (U ) ∈ 2Z + 1, this forces W (U
P ) ∈ {±1}, and no single-negative-cosine
solution can sit at p < N since θp ≤ θN gives j̸=p θj − θp ∈ (0, 2π), so U± are the sole
critical points in Ω. By contrast, for N = 22 and A = eiπ/22 I22 , −Einv = 20 whereas

the W = +3 critical point ϕj = 3π/22 satisfies −VA = 22 cos(3π/22) > 20.01 > −Einv ,
lying strictly inside Ω+ while remaining topologically separated from Ω− by W .)
Exact Hessian, Morse index, and universal ϕ4 criticality at Uinv . For Uinv = eiπ/N diag(1, . . . ,
1, −1) ∈ SU(N ), we have H(Uinv ) = diag(a1 , . . . , aN −1 , −aN ). By (26), Hess VA (Uinv ) is blockdiagonal between:
1. Root pairs Ejk (1 ≤ j < k ≤ N − 1): eigenvalue 12 (aj + ak ) > 0 (multiplicity 2 each).
2. Root pairs EjN (1 ≤ j ≤ N − 1): eigenvalue 12 (aj − aN ) ≥ 0 (multiplicity 2 each; strictly
positive if aj > aN and zero if aj = aN , contributing 0 negative eigenvalues and 2(m − 1)
zero modes where m = #{j : aj = aN }).
3. Cartan block tSU(N ) : QT⊥ diag(a1 , . . . , aN −1 , −aN )Q⊥ . By interlacing of the secular function
P −1
−1 + (−a − µ)−1 , the N − 1 Cartan eigenvalues satisfy −a < µ ≤
f (µ) = N
1
N
N
j=1 (aj − µ)
aN −1 ≤ · · · ≤ a1 . Thus µ2 , . . . , µN −1 > 0, while the sign of µ1 is opposite to f (0) = ∆H (A):
µ1 > 0 ⇐⇒ ∆H (A) < 0,

µ1 = 0 ⇐⇒ ∆H (A) = 0,

µ1 < 0 ⇐⇒ ∆H (A) > 0.

Hence whenever ∆H (A) > 0, the Morse index is always ind(Uinv ) = 1 with Hessian nullity
2(m − 1), so Uinv is a non-degenerate index-1 saddle whenever aN −1 > aN . P
N −1 −1
−1
Now suppose ∆H (A) = 0 and N ≥ 3. Note that ∆H (A) = 0 forces a−1
j=1 aj > aN −1 ,
N =
so automatically aN −1 > aN and all non-Cartan root eigenvalues 12 (aj − aN ) > 0 are strictly
positive. Thus Uinv has a unique 1D zero mode v∗ = ∥vraw ∥−1
2 diag(iu1 , . . . , iuN −1 , −iuN ) with
PN −1
−1
X
uj := aj > 0 and uN = j=1 uj . Expanding VA (Uinv e ) = − Re Tr(Hinv eX ) for arbitrary
X ∈ su(N ) (where Hinv = diag(a1 , . . . , aN −1 , −aN ) is real diagonal and X † = −X), every odd
power X 2k+1 is skew-Hermitian, so Re Tr(Hinv X 2k+1 ) = 0 identically. In particular, the entire
cubic Taylor tensor
P of VA2at Uinv 2vanishes
P identically on su(N ). Along X = tv∗ , the quadratic
term vanishes ( j<N aj uj − aN uN = j<N uj − uN = 0), and the fourth-order term is




N
−1
N
−1
4
4
X
X
t
t
−
u3N −
aj u4j + aN u4N  =
u3j  .
4
24∥vraw ∥42
24∥v
∥
raw 2
j=1
j=1
P −1
Since uN = N
j=1 uj with N − 1 ≥ 2 strictly positive terms, applying the binary identity
P −1
3
3
3
(u + v) − u − v 3 = 3uv(u + v) > 0 inductively proves strict cubic superadditivity ( N
j=1 uj ) −
PN −1 3
j=1 uj > 0 over R>0 (the binary identity and its integer-list induction are certified in Lean 4
as cubic superadditivity binary and all N cubic superadditivity), establishing (11).
−1
Exact Heron barrier for SU(3) and near-critical scaling. For N = 3 with ∆H = a−1
1 + a2 −
−1
a3 > 0, following the geometric triangle presentation of the SU(3) θ = π vacuum in Creutz [13]
−1 −1
and Smilga [39], the three inverse masses (L1 , L2 , L3 ) = (a−1
1 , a2 , a3 ) satisfy the strict triangle
∗
∗
∗
∗
∗
inequalities, so the angles ϕ1 , ϕ2 , ϕ3 solving sin ϕj /Lj = λ with ϕ∗1 +ϕ∗2 +ϕ∗3 = π are precisely the
interior angles of the Euclidean triangle with side lengths (L1 , L2 , L3 ). By the Law of Cosines,
L22 + L23 − L21
a2 a2 + a21 a23 − a22 a23
= 1 2
,
2L2 L3
2a21 a2 a3
P
a2 a2 +a2 a2 +a2 a2
and cyclically for cos ϕ∗2 , cos ϕ∗3 . Summing gives −VA (U+ ) = 3j=1 aj cos ϕ∗j = 1 2 2a12a23a3 3 1 ,
and subtracting −Einv = a1 + a2 − a3 yields the exact perfect square (Lean 4 theorem
dashen heron barrier identity)


(a1 a2 − a1 a3 − a2 a3 )2
a1 a2 a3 1
1
1 2
∆ECP (SU(3); a) =
=
+
−
.
2a1 a2 a3
2
a1 a2 a3
cos ϕ∗1 =

19


P −1 q 2
For general N ≥ 3 near ∆H ↓ 0 (on Branch 2), differentiating −VA (λ) = N
aj − λ2
j=1
q
d
(−VA (λ)) = −λF2′ (λ); integrating by parts from 0 to λ∗ using F2 (0) =
− a2N − λ2 gives dλ
R λ∗
R λ∗
F2 (λ∗ ) = 0 yields the exact identity ∆ECP = − 0 λF2′ (λ) dλ = 0 F2 (λ) dλ. Expanding
P
6∆H
−3 3
5
∗ 2
F2 (λ) = ∆H λ − 16 (a−3
+ O(∆2H ) and
j<N aj )λ + O(λ ) = 0 gives (λ ) = a−3 −P
N −
a−3
N

3∆2

∆ECP = 2(a−3 −P H
N

j<N

j<N

j

+ O(∆3H ).
a−3 )
j

Proof of Theorem 1.3(c). For G = SO(N ) and A = diag(a1 , . . . , aN −1 , −aN ) with a1 ≥ · · · ≥
aN > 0, write S := diag(1, . . . , 1, −1) ∈ O− (N ), so A = ÃS with Ã = diag(a1 , . . . , aN ) ≻ 0
and Õ := SO ∈ O− (N ) (detP
Õ = −1). Minimizing VA (O) = − Tr(ÃÕ) over Õ ∈ O− (N )
N
is equivalent to maximizing
j=1 aj Õjj . Since det Õ = −1, Õ has at least one real unit
N
−1
(−1)-eigenvector v ∈ S
satisfying Õv = ÕT v = −v. Let wj := Õej ; then ∥wj ∥ = 1
⊥
and ⟨wj , v⟩ = ⟨ej , ÕT v⟩ = −vj . Decomposing ej = vj v + e⊥
j and wj = −vj v + wj with
⊥
2
⊥
2
2
∥ej ∥ = ∥wj ∥ = 1 − vj , Cauchy–Schwarz gives
⊥
2
2
2
Õjj = ⟨ej , wj ⟩ = −vj2 + ⟨e⊥
j , wj ⟩ ≤ −vj + (1 − vj ) = 1 − 2vj .

Multiplying by aj > 0 and summing yields
Tr(ÃÕ) ≤

N
X
j=1

aj − 2

N
X
j=1

aj vj2 ≤

N
−1
X

aj − aN ,

(39)

j=1

P
PN 2
2
since N
j=1 aj vj ≥ aN
j=1 vj = aN . Equality holds in (39) if and only if v lies in the mT
dimensional aN -eigenspace span{eN −m+1 , . . . , eN } and wj⊥ = e⊥
j for all j, i.e., Õ = IN − 2vv
m−1
m
T
with v ∈ S
⊂ R . Multiplying on the left by S yields O = S(IN − 2vv ), or equivalently
T
O = (IN − 2vv T )S (identical set via v 7→ Sv). Identifying v ∼ −v gives Mmin ∼
= RPm−1 . When
m = 1 (aN −1 > aN ), v = ±eN forces O = IN uniquely, with Hessian eigenvalues 12 (ai + aj )
(i < j < N ) and 21 (ai − aN ) (i < N ), whose minimum is 12 (aN −1 − aN ) > 0.

6

Proof of Theorem 1.4: Four-Regime Dynamical Phase Diagram

Proof of Theorem 1.4. Recall the standard Rothaus–Bakry–Émery chain λ1 ≥ αLSI (with con2
E(f, f ) and Varµ (f ) ≤ λ11 E(f, f )) and the Bakry–Émery theorem [3]: if
vention Entµ (f 2 ) ≤ αLSI
RicG +β HessG VA ≥ κI globally on G with κ > 0, then λ1 ≥ αLSI ≥ κ.
Part (a) (Strong-coupling fast mixing). Immediate from Theorems 1.1 and 1.2(a) applied
to RicG +β HessG VA ≥ (ρG + βΛmin (G, A))I.
Part (b) (Regime I: Subcritical Θ(β) relaxation via Witten-commutator and IMS
localization). Let U0 ∈ G be the unique non-degenerate global minimum of VA , with κ0 =
λmin (HessG VA (U0 )) > 0 and unit eigenvector X0 ∈ g.
Upper bound: In exponential normal coordinates U = U0 eX on a small ball Bδ (U0 ) (∥X∥g < δ),
choose a smooth radial cutoff η ∈ Cc∞ ([0, δ)) with η ≡ 1 on [0, δ/2] and define f (U ) :=
⟨X, X0 ⟩g η(∥X∥g ). Expanding VA (U0 eX ) = E0 + Q(X) + C(X) + O(∥X∥4 ) (where Q(X) =
1
J(X) = 1 + O(∥X∥2 ) (even in X), rescaling X =
2 ⟨X, HessG VA (U0 )X⟩g ) and the Haar Jacobian
R
R
β −1/2 Y in the Gaussian integral gives Bδ f 2 e−β(VA −E0 ) dU/ Bδ e−β(VA −E0 ) dU = (βκ0 )−1 (1 +
O(β −1 )), while oddness of X 7→ ⟨X, X0 ⟩g against e−βQ(X) means the leading contribution to
Eµ [f ] comes from −βC(X)⟨X, X0 ⟩g (degree 4 in X), yielding Eµ [f ] = O(β · β −2 ) = O(β −1 )
and Eµ [f ]2 = O(β −2 ). Since U0 is the unique global minimum, contributions outside Bδ/2 (U0 )
20


(a) Universal N ≤ 3 vs. N ≥ 4 Curvature CP Dichotomy

6

Symmetric crossing rcsym(N)

(b) 1D Reduced-Slice Dynamical Scaling Illustration

Certified threshold rcsym(N) (N ≥ 4)
1 + 2(Nπ−2 1) + 8(Nπ−4 1)2
Certified CP-broken region (r > rcsym)
vflip(r) ≥ vsym(r) region

5
N≤3
(CP-inv.
4attained)

3
2
1

5

10

15

20

Rank parameter N in SU(N) (frustrated sector Nπ − θ ≡ π)

102

1D reduced-slice spectral gap λ1(β)

7

101
100
10−1
10−2

10−4

25

Regime I (1D slice): ΔH < 0 (Θ(β))
Regime II (1D slice): ΔH = 0 (Θ(β 1/2))
Regime IV (exact SO(2)): λ1 = 1/2
Regime III (1D slice): ΔH > 0 (e−β/8)

10−3

2 × 100 3 × 1040× 100 6 × 100

101

2 × 101 3 × 1041× 101 6 × 101

Inverse temperature / coupling scale β

Figure 1: (a) N ≤ 3 vs. N ≥ 4 Bakry–Émery curvature CP-breaking dichotomy in the frustrated
sector N π − θ ≡ π (mod 2π): for SU(2) and SU(3) the global Hessian floor is attained at a CPsym
invariant matrix (Λmin = ΛCP
(N )
min ) for all external fields, while for every N ≥ 4 every r > rc
sym
π2
π4
−3 ) (Theorem 1.2).
strictly breaks CP (Λmin < ΛCP
),
with
r
(N
)
=
1
+
+
+
O(N
c
min
2(N −1)
8(N −1)2
(b) One-dimensional reduced-slice Schrödinger-conjugate spectral-gap illustration along the
periodic CP-odd Cartan slice V (t) = −c cos t + cos 2t (without Haar Jacobian or transverse
directions), together with exact SO(2) (V ≡ 0, λ1 = 1/2), illustrating the four dynamical scaling
regimes proved for the full matrix-group diffusion in Theorem 1.4.
are O(e−βh0 ) (h0 > 0), while on Bδ/2 (U0 ) the bi-invariant metric satisfies ∥∇f (U0 eX )∥2g =
1 + O(∥X∥2 ), giving Varµ (f ) = (βκ0 )−1 (1 + O(β −1 )) and E(f, f ) = 1 + O(β −1 ). Hence
λ1 ≤ E(f, f )/ Varµ (f ) = κ0 β + O(1).
Self-contained lower bound (valid even at degenerate saddles): Conjugate −LG,βA unitarily
2
(0)
on L2 (G, dU ) to the Witten Laplacian Hβ := e−βVA /2 (−LG,βA )eβVA /2 = −∆G + β4 ∥∇VA ∥2g −
(0)
−1/2 −βVA /2
β
e
. For any orthonormal
2 ∆G VA , which satisfies E(g, g) = ⟨φ, Hβ φ⟩L2 (G) for φ := gZβ
basis {X1 , . . . , Xd } of g (viewed as left-invariant vector fields on G), right-invariance of Haar
measure dU implies Xj† = −Xj globally on L2 (G, dU ) with zero divergence. Defining aj :=
Xj + β2 (Xj VA ) and a†j = −Xj + β2 (Xj VA ), direct expansion gives the exact global identities
(0)

Hβ =

d
X
a†j aj ,

a†1 a1 = a1 a†1 − β(X12 VA ).

(40)

j=1

Now let U∗ ∈ Crit(VA )\{U0 } be any other critical point, where by hypothesis λmin (HessG VA (U∗ ))
= −γ∗ < 0. Choosing X1 ∈ g as a unit eigenvector for −γ∗ , we have X12 VA (U∗ ) = −γ∗ , so
by continuity there exists δ∗ > 0 such that X12 VA (U ) ≤ − γ2∗ on Bδ∗ (U∗ ). By (40), every
ψ ∈ Cc∞ (Bδ∗ (U∗ )) satisfies (regardless of whether HessG VA (U∗ ) has additional zero eigenvalues)
(0)
⟨ψ, Hβ ψ⟩L2 (G) =

d
X

2

∥aj ψ∥ ≥ ∥a1 ψ∥

2

= ∥a†1 ψ∥2 + β

j=1

Z
G

(−X12 VA )|ψ|2 dU ≥

γ∗
β∥ψ∥2 .
2

(41)

Choose a small ball Bδ0 (U0 ) in normal coordinates U = U0 eX on which HessX VA (U0 eX ) ≥ 12 κ0 I,
the Riemannian metric distortion lies in [1/2, 2], and the Haar Jacobian satisfies J(X) ∈
[1/2, 2]. ByPcompactness of Crit(VA ) \ {U0 }, cover G by a finite smooth IMS partition of
2
2
unity χ20 + M
k=1 χk + χout ≡ 1 such that χ0 ≡ 1 on Bδ0 /2 (U0 ), supp χ0 ⊂ Bδ0 (U0 ), each
supp χk ⊂ Bδk (Uk ) obeys (41) with constant γk /2 > 0, and on supp χout (bounded away from
Crit(VA )) we have ∥∇VA ∥2g ≥ ηout > 0. Set γmin := mink (γk /2) > 0. By the IMS localization
21


P
P
(0)
(0)
(0)
formula [15] Hβ = α χα Hβ χα − α ∥∇χα ∥2g and non-negativity ⟨χ0 φ, Hβ (χ0 φ)⟩ ≥ 0, for
R
R
every β ≥ β1 := 4(∥∆G VA ∥∞ +γmin )/ηout and every g ∈ C ∞ (G) with G g dµβ = 0, G g 2 dµβ = 1:
Z
X
E(g, g) ≥ γmin β
g 2 dµβ − CIMS ,
CIMS := sup
∥∇χα ∥2g .
(42)
G

G\Bδ0 (U0 )

α
X

Meanwhile, on the convex Euclidean ball Bδ0 (0) ⊂ g, the measure µ̃β ∝ e−βVA (U0 e ) J(X) dX is
a bounded perturbation (factor ≤ 4 from J ∈ [1/2, 2]) of a κ02β -strongly log-concave measure, so
the Brascamp–Lieb [7] (or Bakry–Émery) and Holley–Stroock [25] inequalities yield the local
Poincaré bound

R
2 
Z
Z
g
dµ
β
Bδ0 (U0 )
κ0 β 

g 2 dµβ −
E(g, g) ≥
∥∇g∥2g dµβ ≥

.
16
µβ (Bδ0 (U0 ))
Bδ (U0 )
Bδ (U0 )
0

0

Because

R

G g dµβ = 0, Cauchy–Schwarz gives

R

Bδ0 g dµβ

=

R

G\Bδ0 g dµβ

≤ µβ (G \ Bδ0 )1/2 ≤

C ′ e−βh0 /2 for some h0 > 0 (since U0 is the unique global minimum). Averaging the local Poincaré
bound with (42) (each weighted by 1/2) gives
!
Z
Z
κ

1
CIMS
0
E(g, g) ≥ min
, γmin β
g 2 dµβ +
g 2 dµβ −O(βe−βh0 ) −
,
2
16
2
Bδ0
G\Bδ0
|
{z
}
=1

which yields λ1 (G, βA) ≥ c1 (A, G)β for all β ≥ β0 (A, G) with explicit constant c1 (A, G) :=
1
[43, 38, 22,
4 min(κ0 /16, γmin ). (Note that when VA is Morse, classical harmonic approximation

P
15, 6, 21, 32] identifies the sharp leading coefficient as min κ0 , minU∗ ̸=U0 µj (U∗ )<0 |µj (U∗ )| ,
which can be strictly smaller than κ0 .)
Finally, we verify the hypothesis (λmin (HessG VA (U∗ )) < 0 for every U∗ ∈ Crit(VA ) \ {U0 })
unconditionally for every listed family with arbitrary a1 ≥ · · · ≥ aN > 0:
̸ I
 On U(N ) and Sp(n), block-diagonalization in eigenspaces of A† A reduces every U∗ =
to diagonal signs sj ∈ {±1} with at least one sp = −1, giving a strictly negative Cartan
eigenvalue −ap < 0.
 On SO(N ) (σ = +1), every O∗ =
̸ IN has at least two −1 eigenvalues sp = sq = −1, giving a
1
negative root eigenvalue − 2 (ap + aq ) < 0. On SO(N ) (σ = −1, aN −1 > aN ), every O∗ ̸= IN
has an odd number of (−1)’s in Õ∗ = SO∗ : either at least two (−1)’s (root eigenvalue
− 12 (ap + aq ) < 0) or a single (−1) at p < N (root eigenvalue 12 (aN − ap ) < 0).
 On SU(N ) at θ = π with ∆H (A) < 0 (all N ≥ 2), ∆H < 0 forces aN −1 > aN (for N ≥ 3,
−1
since aN −1 = aN gives ∆H > 0; for N = 2, ∆H = a−1
1 − a2 < 0 ⇐⇒ a1 > a2 ). In
the proof of Theorem 1.3(b), ∆H < 0 excluded all λ =
̸ 0 critical
P points with ≤ 1 nonpositive cosine (including all |W | ≥ 3 and p < N cases, since j<N θj (aN ) < π/2). For
λ = 0, every single-flip critical point Up = eiπ/N diag(1, . . . , −1p , . . . , 1) with p < N has
strictly negative root eigenvalue 12 (aN − ap ) < 0 (since ap ≥ aN −1 > aN ). Every remaining
critical point U∗ ̸= Uinv has at least two indices p < q with cos ϕp , cos ϕq ≤ 0; because
|λ| ≤ aN < aN −1 ≤ ap , we have cos ϕp < 0 strictly, giving a strictly negative root eigenvalue
1
2 (ap cos ϕp + aq cos ϕq ) < 0.
 On SU(2) and SU(3) at θ = 0, every
P critical point U∗ ̸= IN has diagonalized phases
ϕj ∈ (−π, π] with aj sin ϕj = λ and N
j=1 ϕj ≡ 0 (mod 2π). If λ = 0, an even positive
number of ϕj equal π, giving two strictly negative cosines and a negative root eigenvalue
− 12 (ap + aq ) < 0 (note that at a = (3, 2, 6/5) on SU(3), diag(−1, −1, 1) has a zero Cartan

22


−1
−1
eigenvalue because a−1
1 + a2 = a3 , yet still has the strictly negative root eigenvalue −5/2,
which our Witten-commutator proof handles unconditionally). If λ > 0, then ϕj ∈ (0, π)
P
P
for all j, so N
ϕj = 2π (only possible for N = 3); since each
j=1 ϕj ∈ (0, N π) forces
ϕj < π, at least two phases exceed π/2, giving two strictly negative cosines and a strictly
negative root eigenvalue 12 (ap cos ϕp + aq cos ϕq ) < 0 (and symmetrically for λ < 0). By
contrast, on SU(N ) at θ = 0 with N ≥ 5 and A = IN , the center elements e±2πi/N IN have
cos(2π/N ) > 0 and form metastable local minima, producing exponentially small tunneling
eigenvalues rather than Θ(β) relaxation.

Part (c) (Regime II: Critical Dashen ϕ4 anomalous slowing). Let G = SU(N ) (N ≥ 3),
θ = π, and ∆H (A) = 0. By Theorem 1.3(b), ∆H (A) = 0 automatically forces aN −1 > aN , Uinv =
eiπ/N diag(1, . . . , 1, −1) ∈ SU(N ) is the unique global minimum, the Hessian on v∗⊥ ⊂ su(N ) is
strictly positive with minimum eigenvalue κ⊥ > 0 and maximum eigenvalue L⊥ < ∞, the entire
cubic Taylor tensor of VA at Uinv vanishes identically on su(N ), and the quartic derivative along
v∗ is 24c4 (A) > 0.
In exponential coordinates U = Uinv exp(tv∗ + Y⊥ ) (t ∈ R, Y⊥ ∈ v∗⊥ ), Taylor’s theorem with
+
−
+
vanishing cubic term gives a radius δ > 0 and constants 0 < c−
4 ≤ c4 (A) ≤ c4 , 0 < κ⊥ ≤ κ⊥ ,
Cmix > 0 such that on the cylinder Qδ := {|t| ≤ δ, ∥Y⊥ ∥g ≤ δ},
4
c−
4t +

κ+
κ−
4
⊥
⊥
t
+
∥Y⊥ ∥2g ≤ VA (U ) − Einv ≤ c+
∥Y⊥ ∥2g + Cmix t2 ∥Y⊥ ∥2g .
4
2
2

(43)

(There is no t3 ∥Y⊥ ∥ term of lower order than t4 +t2 ∥Y⊥ ∥2 because by Cauchy–Schwarz |t3 |∥Y⊥ ∥ ≤
εt4 + Cε t2 ∥Y⊥ ∥2 , and the quadratic term in Y⊥ dominates t2 ∥Y⊥ ∥2 for small δ.) Shrinking δ
+ 4
+
2
so that Cmix δ 2 ≤ 12 κ+
⊥ , the upper bound simplifies to c4 t + κ⊥ ∥Y⊥ ∥g on Qδ , while outside Qδ ,
compactness and uniqueness of Uinv give VA (U ) − Einv ≥ hδ > 0.
Choose a smooth even cutoff η ∈ Cc∞ ((−δ, δ)) with η ≡ 1 on [−δ/2, δ/2] and define the test
function f (U ) := t η(t) η(∥Y⊥ ∥g ) on Qδ (and 0 outside Qδ ). Under the exact CP involution C(U ) =
e2πi/N U on SU(N ), we have C(Uinv eX ) = Uinv eX (since C(Uinv ) = Uinv ) and VA (C(U )) = VA (U ).
Because v∗ is purely imaginary diagonal, v∗ = −v∗ , while X 7→ X is an isometry preserving
v∗⊥ and ∥Y⊥ ∥g . Therefore C preserves Qδ and obeys t(C(U )) = −t(U ) and f (C(U )) = −f (U ),
whence Eµ [f ] = 0 identically.
Let d = dG = N 2 − 1. Using the Jacobian bounds 12 ≤ J(t, Y⊥ ) ≤ 2 on Qδ (for small δ), we
estimate the unnormalized numerator and denominator:
Z
Z
− 4 1 −
2
−β(VA (U )−Einv )
Znum :=
e
dU ≤ 2
e−β(c4 t + 2 κ⊥ ∥Y⊥ ∥ ) dt dY⊥ + e−βhδ
G

Qδ
− 14 − d−1
2

≤ K1 β
,
Z
+ 4
+
d−1
3
1
2
f 2 e−β(VA −Einv ) dU ≥
t2 e−β(c4 t +κ⊥ ∥Y⊥ ∥ ) dt dY⊥ ≥ K2 β − 4 − 2 ,
2 Qδ/2
G

Z

R
for all β ≥ β0 (A) (by the rescaling s = β 1/4 t, z = β 1/2 Y⊥ ). Hence Varµ (f ) = f 2 dµ ≥
(K2 /K1 )β −1/2 . Meanwhile, on Qδ we have ∥∇f ∥2g ≤ Mf < ∞ uniformly in β, so E(f, f ) ≤ Mf .
The Rayleigh quotient therefore yields
λ1 (SU(N ), βA; π) ≤

Mf K1 1/2
E(f, f )
≤
β ,
Varµ (f )
K2

proving (16).
Part (d) (Regime III: Supercritical exponential CP freezing with zero ε-loss). Let
G = SU(N ) (N ≥ 3), θ = π, and ∆H (A) > 0. By Theorem 1.3(b), the open sublevel set
Ω := {U ∈ SU(N ) : VA (U ) < Einv } splits via the locally constant principal spectral winding
23


W (U ) ∈ 2Z + 1 into strictly disjoint C-conjugate open sets Ω+ ∋ U+ and Ω− = C(Ω+ ) ∋ U− =
C(U+ ), with global minimum energy Emin = VA (U± ) = Einv − ∆ECP (A).
Choose r∗ > 0 small enough that the geodesic ball Br∗ (U+ ) ⊂ Ω+ , and fix β ≥ β0 (A) :=
max r∗−2 , (a1 /2 + 2)/∆ECP (A) . Set ε := β −1 ≤ 12 ∆ECP (A) and define the continuous,
piecewise-smooth, globally Lipschitz C-odd ramp function fβ : SU(N ) → [−1, 1] by


+1
U ∈ Ω+ , VA (U ) ≤ Einv − 2ε,




 Einv − ε − VA (U )
U ∈ Ω+ , Einv − 2ε < VA (U ) < Einv − ε,
fβ (U ) :=
ε


U ∈ Ω− ,

−fβ (C(U ))

0
otherwise.
Because fβ vanishes identically on a neighborhood of ∂Ω+ ∪ ∂Ω− ⊂ {VA = Einv }, it is globally
Lipschitz on SU(N ) with weak gradient supported on the two energy strips S± := {U ∈ Ω± :
Einv − 2ε < VA (U ) < Einv − ε}, where
∥∇fβ (U )∥g =

∥∇VA (U )∥g
≤ βLA ,
ε

LA :=

sup

∥∇VA (U )∥g ≤

√
N a1 .

U ∈SU(N )

By C-oddness and VA (C(U )) = VA (U ), Eµ [fβ ] = 0 identically. On S+ ∪ S− , VA (U ) ≥ Einv − 2β −1 ,
so
Z
∥∇fβ ∥2g e−βVA dU ≤ (βLA )2 e2 e−βEinv .
SU(N )

Meanwhile, since U+ is a critical point with HessG VA (U ) ≤ a1 I everywhere on SU(N ), integrating
twice along geodesics from U+ yields VA (U ) − Emin ≤ 21 a1 dist(U, U+ )2 . On the geodesic ball
a1
Br (U+ ) of radius r := β −1/2 ≤ r∗ , we have VA (U ) − Emin ≤ 2β
≤ ∆ECP (A) − β2 (precisely by
β ≥ (a1 /2 + 2)/∆ECP (A)), so VA (U ) ≤ Einv − 2ε and hence fβ ≡ 1 on all of Br (U+ ) (and
fβ ≡ −1 on Br (U− )). Therefore
Z
fβ2 e−βVA dU ≥ 2 Vol(Br (U+ ))e−a1 /2 e−βEmin ≥ c0 β −dG /2 e−βEmin
SU(N )

(where c0 > 0 absorbs the factor e−a1 /2 and the geodesic ball volume constant). Dividing
numerator by denominator (canceling ZSU(N ) (βA)) gives
αLSI ≤ λ1 ≤

E(fβ , fβ )
e2 L2A 2+dG /2 −β(Einv −Emin )
≤
β
e
,
Varµ (fβ )
c0

establishing (17) with zero ε-loss in the exact exponent ∆ECP (A) = Einv − Emin .
Part (e) (Regime IV: Exact SO(N ) Goldstone spectral-gap limit limβ→∞ λ1 = m/4). Let
G = SO(N ) (N ≥ 2) and A = diag(a1 , . . . , aN −m , aN , . . . , aN , −aN ) with a1 ≥ · · · ≥ aN −m >
aN > 0 and multiplicity m ≥ 2. Write S := diag(1, . . . , 1, −1) and Sm := diag(1, . . . , 1, −1) ∈
O− (m). By Theorem 1.3(c), the global minimal manifold is Mmin = {O(v) := S(IN − 2vv T ) :
v ∈ S m−1 ⊂ span{eN −m+1 , . . . , eN }} ∼
= RPm−1 .
Step 1 (Induced metric and SO(m)-equivariance). For any tangent vector v̇ ∈ Tv S m−1
(⟨v, v̇⟩ = 0), differentiating O(v) = S(IN − 2vv T ) gives Ȯ = −2S(v̇v T + v v̇ T ), whose squared
Frobenius norm is

∥Ȯ∥2so(N ) = Tr(ȮT Ȯ) = 4 Tr (v̇v T + v v̇ T )2 = 8∥v̇∥2 .
Hence (Mmin , gFrob ) is isometric to (RPm−1 , 8gS m−1 ). Because the lowest non-constant eigenfunctions of −∆RPm−1 are the degree-2 spherical harmonics (such as h(v) := 2vm−1 vm , with
24


eigenvalue 2(2 + m − 2) = 2m on the unit sphere S m−1 ), rescaling the metric by 8 yields the
exact intrinsic Laplace–Beltrami spectral gap
λ1 (Mmin , gFrob ) =

2m
m
= .
8
4

Furthermore, the connected group SO(m) acts on SO(N ) by Riemannian isometries
ΦW (O) := diag(IN −m , Sm W Sm ) O diag(IN −m , W T )

(W ∈ SO(m)).

Since SΦW (O) = diag(IN −m , W )(SO) diag(IN −m , W T ) and Ã = diag(a1 , . . . , aN −m , aN Im )
commutes with diag(IN −m , W ), we have VA (ΦW (O)) = VA (O) identically on SO(N ), while
ΦW (O(v)) = O(W v) acts transitively on Mmin ∼
= RPm−1 .
Step 2 (Sharp upper bound lim supβ→∞ λ1 ≤ m/4). Let Uδ := {O ∈ SO(N ) : dist(O, Mmin ) <
δ} be a smooth SO(m)-invariant tubular neighborhood on which the nearest-point Riemannian orthogonal projection π : Uδ → Mmin is smooth. Let η ∈ Cc∞ ([0, δ)) satisfy η ≡ 1 on
[0, δ/2], and define the normal-extension test function f (O) := h(π(O)) η(dist(O, Mmin )) on
Uδ (and 0 outside Uδ ), where h(O(v)) := 2vm−1 vm . Under the isometry O 7→ ROR with
R := diag(1, . . . , 1, −1, 1) (flipping coordinate N − 1), VA (ROR) = VA (O), Mmin is preserved,
and vm−1 7→ −vm−1 , so f (ROR) = −f (O) and Eµ [f ] = 0 identically for all β ≥ 0. At every O0 ∈ Mmin , dπO0 : TO0 SO(N ) → TO0 Mmin is the orthogonal projection, so the ambient
gradient ∇f (O0 ) has zero normal component and equals the intrinsic gradient ∇M h(O0 ). By
smoothness on Uδ/2 , ∥∇f (O)∥2g = ∥∇M h(π(O))∥2gM + O(dist(O, Mmin )). Because ΦW preserves both VA and the Frobenius metric and acts transitively on Mmin , the transverse Hessian
eigenvalues at O0 = IN ∈ Mmin (specifically 12 (ai + aj ) for i < j ≤ N − m, 12 (ai + aN ) for
i ≤ N − m < j < N , 12 (ai − aN ) > 0 for i ≤ N − m and j = N , and aN > 0 on the remaining
1
2 (m − 1)(m − 2) transverse directions of so(m)) are strictly positive and constant along Mmin .
Hence dµSO(N ),βA concentrates weakly onto the normalized intrinsic Riemannian volume measure
dνM := d volM / Vol(Mmin ) as β → ∞, giving
R
2
Eβ (f, f )
m
Mmin ∥∇M h∥gM dνM
R
= .
lim sup λ1 (SO(N ), βA) ≤ lim
=
2
β→∞ Varµ (f )
4
β→∞
Mmin h dνM
Step 3 (Matching lower bound lim inf β→∞ λ1 ≥ m/4). First, every critical point O∗ ∈
SO(N ) \ Mmin has a strictly negative Hessian eigenvalue: by Theorem 1.3(a), Õ∗ = SO∗ blockdiagonalizes into the singular eigenspaces of AT A with eigenvalues ±1 and an odd number of
(−1)’s; if there are at least two (−1)’s, they yield a root eigenvalue − 12 (ap + aq ) < 0, and if
there is a single (−1) outside the aN -eigenspace (since O∗ ∈
/ Mmin ), it yields a root eigenvalue
1
(a
−a
)
<
0.
By
the
exact
Witten-commutator
and
IMS
argument
of Part (b) (equations (40)–
p
2 N
(42)), for any fixed small δ > 0 there exist
R c∗ > 0 andRCIMS (δ) > 0 such that for all sufficiently
large β and every g ∈ C ∞ (SO(N )) with g dµβ = 0, g 2 dµβ = 1,
Z
E(g, g) ≥ c∗ β
g 2 dµβ − CIMS (δ).
(44)
SO(N )\Uδ

Inside Uδ , parametrize points via the SO(m)-equivariant normal exponential map (O0 , y) 7→
⊥
Exp⊥
O0 (y) (O0 ∈ Mmin , y ∈ Bδ (O0 )). By SO(m)-invariance of VA and gFrob , the marginal of
µβ |Uδ on Mmin is identically dνM , and the conditional fiber measure ρβ (O0 , y) dy on Bδ⊥ (O0 )
is carriedR isometrically along Mmin by ΦW . Define the fiberwise conditional expectation
ḡ(O0 ) := B ⊥ (O0 ) g(Exp⊥
O0 (y)) ρβ (O0 , y) dy. For any O0 = O(v) ∈ Mmin and orthonormal basis
δ

{e1 , . . . , em−1 } of v ⊥ ⊂ Rm , the generators ξa := √18 (ea v T − veTa ) ∈ so(m) produce Killing fields
d
ũa (O) := dt
Φ (O) that form an orthonormal basis of TO0 Mmin at O0 . Because Φetξa
t=0 etξa

25


preserves VA , gFrob , and Bδ⊥ , differentiating ḡ(Φetξa (O0 )) moves inside the fiber integral with
zero covariance term:
Z
ũa (ḡ)(O0 ) =
⟨∇g, ũa ⟩g ρβ (O0 , y) dy.
Bδ⊥ (O0 )

Since the Gram matrix Gab (y) = ⟨ũa , ũb ⟩g is smooth in y and equals Im−1 at y = 0, compactness
of Mmin ∼
= RPm−1 and SO(m)-invariance give a uniform Lipschitz bound G(y) ⪯ (1 + Cδ)Im−1
on Uδ (for C > 0 depending only on m and the ambient curvature). Applying Cauchy–Schwarz
and summing over a = 1, . . . , m − 1 yields
Z
2
2
∥∇M ḡ(O0 )∥gM ≤ (1 + Cδ)
∥∇g(Exp⊥
O0 (y))∥g ρβ (O0 , y) dy.
Bδ⊥ (O0 )

Meanwhile, on each convex Euclidean fiber Bδ⊥ (O0 ), VA is 12 κ⊥ -strongly convex, where κ⊥ :=
min( 12 (aN −m − aN ), aN ) > 0, and because D Exp⊥
(O0 ,0) = id on the compact manifold Mmin , the
smooth tubular volume Jacobian satisfies J⊥ (O0 , y) = 1 + O(∥y∥) ∈ [ 12 , 2] uniformly on Uδ for δ
sufficiently small, so Brascamp–Lieb
and Holley–Stroock yield the uniform fiberwise Poincaré
′ R
bound Varρβ (O0 ,·) (g) ≤ Cβ B ⊥ ∥∇g∥2g ρβ dy. By the conditional variance decomposition on Uδ
δ
together with λ1 (Mmin ) = m/4,


Z


C′
1
4
(1 + Cδ) +
∥∇g∥2g dµβ .
Varµβ |U (g) = VarνM (ḡ) + EO0 Varρβ (O0 ,·) (g) ≤
δ
m
β µβ (Uδ ) Uδ
R
R
R
1
Writing ḡδ := µβ (U
g dµβ , since SO(N ) g dµβ = 0 and SO(N ) g 2 dµβ = 1, Cauchy–Schwarz
δ ) Uδ
R
µ (SO(N )\U )1/2
1
yields |ḡδ | = µβ (U
= O(e−βcδ /2 ) (for cδ := inf SO(N )\Uδ (VA −
| SO(N )\Uδ g dµβ | ≤ β µβ (Uδ ) δ
δ)
Emin ) > 0). Decomposing the unit LR2 -norm and inserting the conditional-variance bound
together with the exterior IMS bound SO(N )\Uδ g 2 dµβ ≤ (c∗ β)−1 (E(g, g) + CIMS (δ)) from (44)
gives
Z
2
1 = µβ (Uδ ) Varµβ |U (g) + µβ (Uδ )ḡδ +
g 2 dµβ
δ
SO(N )\Uδ


C′
1
CIMS (δ)
4
(1 + Cδ) +
+
E(g, g) + O(e−βcδ ) +
.
≤
m
β
c∗ β
c∗ β
−1
Taking β → ∞ yields lim inf β→∞ λ1 (SO(N ), βA) ≥ m
4 (1 + Cδ) , and letting δ ↓ 0 yields
m
lim inf β→∞ λ1 (SO(N ), βA) ≥ 4 , completing the proof of (18).
Step 4 (Elementary finite-β matrix-entry bound). For the non-asymptotic bound at arbitrary
β ≥ 0, take f0 (O) := ON −1,N , which is odd under O 7→ ROR so Eµ [f0 ] = 0. In the orthonormal
basis Eab = √12 (eab − eba ) (1 ≤ a < b ≤ N ) of so(N ), (OEab )ij = √12 (Oia δbj − Oib δaj ), so
summing squares over a < b gives the exact pointwise identity

∥∇Oij ∥2so(N ) =


1X 2
1
2
Oik = 1 − Oij
.
2
2

(45)

k̸=j

2
1−Eµ [ON
−1,N ]
for every β ≥ 0. As β → ∞,
2
2 Eµ [ON −1,N ]
1
2
2
2
ON −1,N (v) = −2vm−1 vm (so ON −1,N (v) = 4vm−1 vm ) and Ev∈S m−1 [v12 v22 ] = m(m+2)
give
m(m+2)−4
4
1
2
limβ→∞ Eµ [ON
(which coincides with m
−1,N ] = m(m+2) and limit
8
4 = 2 at m = 2, exact
on SO(2) where VA ≡ 0, while strictly weaker than m
4 for m ≥ 3 due to non-vanishing transverse
gradient components of ON −1,N ).

Hence λ1 (SO(N ), βA) ≤ E(f0 , f0 )/ Varµ (f0 ) =

26


7

Proof of Theorem 1.5: Finite-N Integrability, Jack Duality,
and Topological Decay

Proof of Theorem 1.5(a)–(b). The zonal and Jack hypergeometric expansions of the one-link
integrals ZO(N ) (AO ), ZU(N ) (2AU ), and ZSp(n) (ASp ) stated in Theorem 1.5(a) are classical [24,
27, 36, 31]:
∞ d X (α)
X
Cλ (X)
c
(α)
F
(γ;
cX)
=
,
(46)
0 1
(α)
d!
(γ)
d=0

λ⊢d

λ

P
(α)
(α)
where Cλ are the Jack symmetric polynomials normalized by λ⊢d Cλ (X) = p1 (X)d and
Q
(α)
(γ)λ := (i,j)∈λ (γ − i−1
α + j − 1) is the generalized Pochhammer symbol. Recall Macdonald’s
duality involution ωα on symmetric functions [31, Ch. VI, Sec. 10], defined on power sums by
(α)
(1/α)
ωα (pk ) = (−1)k−1 αpk , which maps Cλ to Cλ′
via
(1/α)

C λ′

(α)

(1/α)

(Y ) p 7→(−1)k−1 α−1 p = α−|λ| Cλ (Y ) ⇐⇒ Cλ′
k

k

(α)

(pk 7→ −α−1 pk ) = (−1)|λ| α−|λ| Cλ (pk ),

while for the Pochhammer symbol, transposing (i, j) 7→ (j, i) gives the exact identity
Y

(1/α)
(−αγ)λ′
=
− αγ − α(j − 1) + (i − 1)
(j,i)∈λ′
|λ|

= (−α)

Y 
(i,j)∈λ


i−1
(α)
γ−
+ j − 1 = (−1)|λ| α|λ| (γ)λ .
α

Therefore, under the substitution α 7→ α−1 , γ 7→ −αγ, c 7→ α2 c, and pk 7→ −α−1 pk , every single
partition term in (46) transforms as
(1/α)

(α2 c)d Cλ′
d!

(pk 7→ −α−1 pk )
(1/α)

(−αγ)λ′

(α)

(α)

α2d cd (−1)d α−d Cλ (pk )
cd Cλ (pk )
=
=
.
(α)
d!
d! (γ)(α)
(−1)d αd (γ)
λ

λ

Setting α = 2, γ = N/2, c = 1/4 gives α−1 = 1/2, −αγ = −N (which equals 2n under
N 7→ −2n), α2 c = 1, and qk = −α−1 pk = − 12 pk , i.e., pk = −2qk . Moreover, for each partition
Q
O(N )
(2)
λ with |λ| ≤ d contributing to Kd
, (N/2)λ = 2−|λ| (i,j)∈λ (N − (i − 2j + 1)). A box (i, j)
lies in some partition of size ≤ d iff the minimal rectangle i × j has area ij ≤ d, so every
Pochhammer zero satisfies N = i − 2j + 1 ∈ [−(2d − 2), d − 1] ∩ Z (with negative odd poles such
as N = −1 from (2, 2) first appearing at d = 4), and under N = −2n every Sp(n) pole lies in
{(2j − i − 1)/2 : i, j ≥ 1, ij ≤ d} ⊂ [−(d − 1)/2, d − 1] (including half-integer poles such as
O(N )
Sp(n)
n = 1/2 for d ≥ 4); hence Kd
is regular for all integers N ≥ d and Kd
for all integers n ≥ d.
This establishes the exact all-order formal identity ZO(N ) (pk ) N 7→−2n, p 7→−2q = ZSp(n) (qk ), and
k
k
taking logarithms proves (19) to all orders d ≥ 1.
(α)
For part (b), expanding log 0 F1 (γ; cX) through d = 3 using the exact Jack polynomials
p2 +αp

α(p2 −p )

2
1
C(1) = p1 , C(2) = 11+α 2 , C(1,1) = 1+α
, and the degree-3 polynomials C(3) , C(2,1) , C(1,1,1)
(certified in Lean 4 as jack partition sum deg2 and jack partition sum deg3) yields the
universal closed forms

cp1
c2 (p2 − αγp2 )
(α)
,
K2 (γ, c) = 2 1
,
γ
2γ (γ + 1)(αγ − 1)
2c3 (α2 γ 2 p3 − 3αγp1 p2 + 2p31 )
(α)
K3 (γ, c) = 3
.
3γ (γ + 1)(γ + 2)(αγ − 2)(αγ − 1)
(α)

K1 (γ, c) =

Notice that in all three classical groups, αγ equals the number of independent singular values M
(M = N for O(N ) with α = 2, γ = N/2 and for U(N ) with α = 1, γ = N ; M = n for Sp(n) with
27


P
2
α = 1/2, γ = 2n). Using the exact central-moment identities p21 − M p2 = −M M
i=1 (xi − x̄) and
P
3
M 2 p3 − 3M p1 p2 + 2p31 = M 2 M
i=1 (xi − x̄) (certified in Layer 1 and Lean 4 as central var N2–
N4 and central skew N3) immediately gives (20)–(21) and the strict negativity of K2G for
every anisotropic A. The order-2, 4, 6 duality identities are independently checked in Lean 4 as
jack neg dim duality order2–order6.
Proof of Theorem 1.5(c). Recalled finite-N Baik–Rains Toeplitz–Hankel factorizations (22). For
completeness, we re-derive the classical Toeplitz–Hankel factorizations of Baik and Rains [2] (see
also [18]). By Weyl’s integration formula and the Andréief identity, ZU(N ) (2βI) = det TN where
−1
TN = [Ij−k (2β)]N
j,k=0 is a real symmetric centro-symmetric Toeplitz matrix (JN TN JN = TN with
reversal matrix (JN )jk = δj+k,N −1 ). Conjugating TN by the orthogonal matrix QN splitting RN
into the symmetric (+1) and antisymmetric (−1) eigenspaces of JN block-diagonalizes TN into
two Hankel+Toeplitz blocks:
−
±
 For N = 2n: QT2n T2n Q2n = diag(A+
n , An ) where (An )jk = Ij−k (2β) ± Ij+k+1 (2β) (0 ≤
j, k ≤ P
n − 1). Comparing with Weyl’s integration formulas on SO(2n + 1) (where Tr O =
−
1 + 2 ni=1 cos θi , yielding ZSO(2n+1) (βI) = eβ det A−
n ) and O (2n + 1) (where Tr O =
Pn
±β cancel identically,
−1 + 2 i=1 cos θi , yielding ZO− (2n+1) (βI) = e−β det A+
n ), the factors e
giving ZU(2n) (2βI) = ZSO(2n+1) (βI) ZO− (2n+1) (βI).
−
 For N = 2n − 1: QT2n−1 T2n−1 Q2n−1 = diag(Bn+ , Bn−1
), where (Bn+ )jk = cj ck (Ij−k (2β) +
−
Ij+k (2β)) (c0 = 2−1/2 , cj = 1 for j ≥ 1) satisfies det Bn+ = ZO+ (2n) (βI) and (Bn−1
)jk =
−
Ij−k (2β) − Ij+k+2 (2β) satisfies det Bn−1
= ZSp(n−1) (βI) by Weyl’s integration formulas on
O+ (2n) and Sp(n − 1) [2, 18], yielding ZU(2n−1) (2βI) = ZO+ (2n) (βI) ZSp(n−1) (βI).
−
The algebraic Toeplitz–Hankel block factorizations det T2n = det A+
n det An and det T2n−1 =
−
det Bn+ det Bn−1 are verified to relative error < 1.7 × 10−58 across N = 1, . . . , 8 in Layer 2
(src/hp certify.py), and direct Weyl-measure quadrature checks of ZU(2) = ZSO(3) ZO− (3) and
ZU(3) = ZO+ (4) ZSp(1) are archived in Layer 3 (tests/test bgw adversarial.py).
Unconditional Schur-hook bound (23)–(24). By Cauchy’s identity for Schur characters sλ (U )
P
Q
|λ|
on U(N ) and the hook-length formula, exp(β Tr U ) = ℓ(λ)≤N βHλ sλ (U ) where Hλ = b∈λ hλ (b)
is
of hook lengths of the Young diagram λ. Orthogonality of irreducible characters
R the product
−ν s (U )s (U ) dU = δ
(det
U
)
µ
λ
λ,µ+(ν N ) yields for every ν ∈ Z≥0 the exact positive series
U(N )
(ν)

X

ZU(N ) (2βI) =

ℓ(µ)≤N

β 2|µ|+N ν
.
Hµ Hµ+(ν N )

(47)

Every term is strictly positive, and µ + (ν N ) is obtained by prepending an N × ν rectangle to
the left of µ. The hook length of every box in the original diagram µ is unchanged, while each
new box (i, c) (1 ≤ i ≤ N , 1 ≤ c ≤ ν) in the prepended rectangle has hook length
hµ+(ν N ) (i, c) = (µi + ν − c) + (N − i) + 1 ≥ (ν − c) + (N − i) + 1.
Multiplying over 1 ≤ i ≤ N and 1 ≤ c ≤ ν gives the exact term-by-term inequality (certified
constructively for all N and all partitions µ in Lean 4 as hook length prod ge fact for ν = 1,
and via Barnes products for all ν ≥ 1 in Layer 1)
N Y
ν
ν−1
Y (N + c)!
Hµ+(ν N ) Y
=
hµ+(ν N ) (i, c) ≥
≥ (N !)ν .
Hµ
c!
i=1 c=1

c=0

Substituting this bound into every term of (47) immediately produces (23). Finally, since
P
(−ν)
(ν)
(ν)
(0)
ZU(N ) = ZU(N ) > 0, we have ν∈Z ZU(N ) ≥ ZU(N ) and hence
χtop,N (λ) ≤ 2

∞
X
ν=1

(ν)

ν

2

ZU(N )
(0)
ZU(N )

≤2

∞
X
ν=1

28

ν
ν 2 rN
=

2rN (1 + rN )
.
(1 − rN )3


Table 2: High-precision (60-digit) values of the U(N ) winding-sector variance χtop,N (λ) across
the Gross–Witten–Wadia transition λc = 1 (src/hp certify.py). For λ < 1, χtop,N (λ)
decays exponentially in N (proved for λ < 2/e in Theorem 1.5(c)). For λ > 1, the
last two columns
display for
comparison
p the discrete-winding Jacobi-theta limit
P
P numerical
2
2
2
ν
ν
∞
χtop (λ) = ( ν∈Z ν q )/( ν∈Z q ) with q =
(λ − 1)/λ (expected from weak-coupling
√
2
(ν)
(0)
ν
Toeplitz asymptotics ZU(N ) /ZU(N ) → q and behaving as 2 λ − 1 as λ ↓ 1+ , not re-proved
λ −1
here) alongside its continuum Gaussian Poisson approximation (ln λ−1
) .

λ = 2β/N

N =4

N =8

N = 12

Jacobi-theta ref. χref
top (λ)

λ −1
)
(ln λ−1

0.5
0.8
1.0
1.2
1.5
2.0
3.0

0.06550390
0.27916524
0.47496617
0.68136794
0.99152170
1.50236833
2.51272238

0.00800867
0.14613456
0.36431045
0.60120487
0.93410145
1.45885030
2.47832154

0.00108933
0.08658540
0.31761876
0.57833766
0.92123742
1.45000160
2.47168297

0
0
0
0.55770666
0.91023820
1.44269504
2.46630346

n/a
n/a
n/a
0.55811063
0.91023923
1.44269504
2.46630346

N

By Stirling’s lower bound N ! ≥ (N/e)N , rN = (λN/2)
N!
completing the proof.

8

N < 1 whenever 0 < λ < 2/e,
≤ ( eλ
2 )

Four-Layer Verification Scope, Limitations, and Open Problems

All algebraic certificates, high-precision interval enclosures, numerical matrix tests, and Lean 4
formalizations are archived under the MIT license in the repository bgw-bakry-emery-dashenrigidity and summarized in Table 3. To avoid any overstatement of formal coverage, we
emphasize that the analytic theorems (Horn–Dashen minimax reduction, non-Abelian Morse
theory, Witten-Laplacian and Morse–Bott spectral gaps, and analytic Jack/Toeplitz identities)
are proved by hand in Sections 2–7; Lean 4.36.0 formally certifies exclusively the finite-dimensional
polynomial, rational, and integer-SOS algebraic identities (quantified over Int; formal polynomial
identities transfer verbatim to R and Q, while real non-negativity of the SU(3) expressions and
cubic superadditivity follow immediately from the certified SOS and binary algebraic identities).
Table 4 maps all 33 audited Lean 4 theorems to their exact role and distinguishes core proof
certificates from structural checks and arithmetic sanity checks.
We highlight four concrete open problems naturally emerging from our results:
1. Global optimality of the symmetric branch and transition order for N ≥ 4: Prove (or refute)
that for the single-spike family Ar = eiθfrust /N diag(r, 1, . . . , 1) in the frustrated sector, the
global maximum in (6) equals max(vflip (r), vsym (r)) for every N ≥ 4 and every r ≥ 1, which
would upgrade rc (N ) ≤ rcsym (N ) to exact equality rc (N ) = rcsym (N ) and prove that the
CP-breaking curvature transition is first-order.
2. Matching lower bound at the critical Dashen point: Theorem 1.4(c) proves the anomalous
upper bound λ1 (SU(N ), βA; π) ≤ Ccrit (A)β 1/2 at ∆H (A) = 0. Establishing the matching
non-asymptotic lower bound λ1 ≥ ccrit (A)β 1/2 (and the exact asymptotic constant in terms
of the ground-state gap of the 1D quartic oscillator −d2 /ds2 + (c′4 s3 )2 − 3c′4 s2 ) remains
open.
3. Extending non-asymptotic χtop decay from 2/e to λc = 1: Our elementary Schur hook-length
bound (24) proves unconditional exponential decay for all λ ∈ (0, 2/e). Capturing the

29


Table 3: Summary of the four-layer machine-verification architecture. CI runs on pinned
Python 3.12 dependencies (pytest==8.3.4, mpmath==1.3.0, numpy==2.2.3, scipy==1.15.2,
sympy==1.14.0) and Lean 4.36.0.
Layer

Artifact / Command

Verified Scope and Outcome

1 (Exact Z/Q)

src/verify zero float.py

2 (High-prec. / IV)

src/hp certify.py

3 (Adversarial)

pytest -W error

4 (Lean 4.36.0)

lean/BgwRigidity.lean

Strict AST=(0,0,0) (0 floats, 0 /, 0 float());
certifies all 11 Ricci constants from explicit Lie
bases, SU(3) 1-term trace SOS (min = 1) and
6-term secular SOS (min = 2, 70 monomials),
N = 4..7 CP-breaking rational witnesses, Heron
barrier, cubic superadditivity, rational Goldstone
entry-bound formula, algebraic Jack cumulant
duality (d = 1, 2, 3), and 32 Barnes hook
identities. Payload SHA-256: 3f885575....
Outward-rounded 30-digit-certified mpmath.iv
enclosures (at 55-digit precision) of rcsym (N )
(N = 4..11, 21, 51, 101); non-interval 60-digit
mpmath.mp evaluations of 24 Toeplitz–Hankel
block checks (max rel. err. 1.68 × 10−58 ), 72
Schur-hook bound checks, and Table 2. Payload
SHA-256: 1ed9398d....
9/9 adversarial matrix, spectral, and
negative-control tests passing with zero
warnings, including 2,000 random SU(3) checks,
strict N = 4, 5, 6 CP-breaking, O− (N )
optimality, and unconstrained multi-start checks,
asymmetric nonnegative-cosine negative control,
twisted CP map and degenerate-saddle checks,
direct Weyl-quadrature Baik–Rains checks, and
a 1D reduced-slice dynamical scaling illustration
(plus exact SO(2)).
33/33 pure-Init audited items compiled with
-DwarningAsError=true, audited via
AuditAxioms.lean: 0 sorry, 0
Classical.choice, 0 native decide (axioms
strictly within {propext, Quot.sound}; 9
axiom-free), using constructive ring normalizer
ZRing (exact 1:1 list in Table 4).

√
sharp rate arccosh(1/λ) − 1 − λ2 up to λc = 1 without Riemann–Hilbert asymptotics, and
generalizing Table 2 to arbitrary anisotropic BGW spectral distributions µA , remain open.
4. Multi-link coupling in 4D lattice Yang–Mills: Incorporating the sharpened single-link
Bakry–Émery curvature floor of Theorems 1.1–1.2 (notably the exact SU(3) floor (8)) into
Dobrushin–Shlosman or conditional tensorization schemes for multi-link heat-bath and
Langevin dynamics on Z4 is a direct next step; we emphasize that the present single-link
theorems do not by themselves yield a continuum four-dimensional Yang–Mills mass gap.

Acknowledgments and AI-Assistance Disclosure
The author thanks the Lean 4 and Python scientific computing communities. Mathematical
exploration, symbolic computation, Lean 4 formalization, and manuscript preparation were
assisted by AI research tools; all proofs, zero-float algebraic certificates, 30-digit-certified interval
enclosures (computed at 55-digit working precision), adversarial tests, and Lean 4 kernel checks
have been independently machine-verified.

30


Table 4: Exact 1:1 classification of all 33 pure-Init Lean 4.36.0 items audited in lean/
AuditAxioms.lean (quantified over Int, extending to R as formal polynomial identities). Theorem 1.4(e) has no Lean formalization beyond the arithmetic smoke test goldstone rayleigh
identity.
Category

Count

Core algebraic
proof certificates

15

Helper lemmas &
polynomial checks

15

Arithmetic smoke
tests

3

Exact Audited Lean 4 Theorem Names and Certified Sub-Claims
su3 secular parametrization, su3 trace sos identity, su3
trace nonneg, su3 secular sos identity, su3 secular nonneg,
su3 boundary psi1 pi nonneg, su3 boundary psi2 pi nonneg
(Theorem 1.2(a), polynomial half-angle form); cp breaking witness
N4 r7, cp breaking witness N5 r4, cp breaking witness N6 r3,
cp breaking witness N7 r3, eigenvector excess identity
(Theorem 1.2(b)); dashen heron barrier identity, all N cubic
superadditivity (Theorem 1.3(b)); hook length prod ge fact
(Theorem 1.5(c), ν = 1).
cos pi 4 lb, cos pi 5 lb, cos pi 6 lb, monotonicity margin N
ge 4 (decidable arithmetic helpers for Theorem 1.2(b)); cubic
superadditivity binary, cubic superadditivity binary pos
(inductive helpers for all N cubic superadditivity); central var
N2, central var N3, central var N4, central skew N3, jack
partition sum deg2, jack partition sum deg3, jack neg dim
duality order2, jack neg dim duality order4, jack neg dim
duality order6 (Theorem 1.5(a)–(b)).
ricci su2 eq sp1, ricci su4 eq twice so6 (low-rank Ricci ratios);
goldstone rayleigh identity (algebraic identity for the elementary
finite-β matrix-entry bound limit).

References
[1] A. Alexandrov, Cut-and-join description of generalized Brézin–Gross–Witten model, Adv.
Theor. Math. Phys. 22 (2018), 1347–1399.
[2] J. Baik and E. M. Rains, Algebraic aspects of increasing subsequences, Duke Math. J. 109
(2001), 1–65.
[3] D. Bakry and M. Émery, Diffusions hypercontractives, in Séminaire de Probabilités XIX,
Lecture Notes in Math. 1123, Springer (1985), 177–206.
[4] I. Bars and F. Green, Complete integration of U(N ) lattice gauge theory in a large-N limit,
Phys. Rev. D 20 (1979), 3311–3330.
[5] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics 169, Springer, New York
(1997).
[6] A. Bovier, M. Eckhoff, V. Gayrard, and M. Klein, Metastability in reversible diffusion
processes I: Sharp asymptotics for capacities and exit times, J. Eur. Math. Soc. 6 (2004),
399–424.
[7] H. J. Brascamp and E. H. Lieb, On extensions of the Brunn–Minkowski and Prékopa–
Leindler theorems, including inequalities for log concave functions, and with an application
to the diffusion equation, J. Funct. Anal. 22 (1976), 366–389.
[8] É. Brézin and D. J. Gross, The external field problem in the large N limit of QCD, Phys.
Lett. B 97 (1980), 120–124.
[9] R. C. Brower, P. Rossi, and C.-I. Tan, The external field problem for QCD, Nucl. Phys. B
190 (1981), 699–718.
31


[10] N. Cabibbo and E. Marinari, A new method for updating SU(N ) matrices in computer
simulations of gauge theories, Phys. Lett. B 119 (1982), 387–390.
[11] S. Chatterjee, Yang–Mills for probabilists, in Probability and Analysis in Interacting Physical
Systems, Springer Proc. Math. Stat. 283, Springer (2019), 1–16.
[12] M. Creutz, Monte Carlo study of quantized SU(2) gauge theory, Phys. Rev. D 21 (1980),
2308–2315.
[13] M. Creutz, Quark masses and chiral symmetry, Phys. Rev. D 52 (1995), 2951–2959.
[14] P. Cvitanović and A. D. Kennedy, Spinors in negative dimensions, Phys. Scr. 26 (1982),
5–14.
[15] H. L. Cycon, R. G. Froese, W. Kirsch, and B. Simon, Schrödinger Operators with Application
to Quantum Mechanics and Global Geometry, Texts and Monographs in Physics, Springer,
Berlin (1987).
[16] R. Dashen, Some features of chiral symmetry breaking, Phys. Rev. D 3 (1971), 1879–1889.
[17] P. J. Forrester, Log-Gases and Random Matrices, London Mathematical Society Monographs
34, Princeton University Press, Princeton (2010).
[18] P. J. Forrester and N. S. Witte, Application of the τ -function theory of Painlevé equations
to random matrices: PV , PIII , the LUE, JUE, and CUE, Commun. Pure Appl. Math. 55
(2002), 679–727.
[19] D. J. Gross and M. J. Newman, Unitary and Hermitian matrices in an external field, Phys.
Lett. B 266 (1991), 291–297.
[20] D. J. Gross and E. Witten, Possible third-order phase transition in the large-N lattice gauge
theory, Phys. Rev. D 21 (1980), 446–453.
[21] B. Helffer, M. Klein, and F. Nier, Quantitative analysis of metastability in reversible diffusion
processes via a Witten complex approach, Mat. Contemp. 26 (2004), 41–85.
[22] B. Helffer and J. Sjöstrand, Multiple wells in the semi-classical limit I, Comm. Partial
Differential Equations 9 (1984), 337–408.
[23] S. Helgason, Differential Geometry, Lie Groups, and Symmetric Spaces, Academic Press,
New York (1978).
[24] C. S. Herz, Bessel functions of matrix argument, Ann. of Math. 61 (1955), 474–523.
[25] R. Holley and D. Stroock, Logarithmic Sobolev inequalities and stochastic Ising models, J.
Stat. Phys. 46 (1987), 1159–1194.
[26] A. Horn, On the singular values of a product of completely continuous operators, Proc. Natl.
Acad. Sci. USA 36 (1950), 374–375.
[27] A. T. James, Distributions of matrix variates and latent roots derived from normal samples,
Ann. Math. Statist. 35 (1964), 475–501.
[28] R. C. King, The dimensions of irreducible tensor representations of the orthogonal and
symplectic groups, Canad. J. Math. 23 (1971), 176–188.
[29] K. Fan, Maximum properties and inequalities for the eigenvalues of completely continuous
operators, Proc. Natl. Acad. Sci. USA 37 (1951), 760–766.
32


[30] H. Leutwyler and A. Smilga, Spectrum of Dirac operator and role of winding number in
QCD, Phys. Rev. D 46 (1992), 5607–5632.
[31] I. G. Macdonald, Symmetric Functions and Hall Polynomials, 2nd ed., Oxford University
Press, Oxford (1995).
[32] G. Menz and A. Schlichting, Poincaré and logarithmic Sobolev inequalities by decomposition
of the energy landscape, Ann. Probab. 42 (2014), 1809–1884.
[33] J. Milnor, Curvatures of left invariant metrics on Lie groups, Adv. Math. 21 (1976),
293–329.
[34] A. Mironov, A. Morozov, and G. W. Semenoff, Unitary matrix integrals in the framework
of generalized Kontsevich model. I. Brézin–Gross–Witten model, Int. J. Mod. Phys. A 11
(1996), 5031–5080.
[35] R. L. Mkrtchyan, The equivalence of Sp(2N ) and SO(−2N ) gauge theories, Phys. Lett. B
105 (1981), 174–176.
[36] R. J. Muirhead, Aspects of Multivariate Statistical Theory, John Wiley & Sons, New York
(1982).
[37] H. Shen, R. Zhu, and X. Zhu, A stochastic analysis approach to lattice Yang–Mills at strong
coupling, Commun. Math. Phys. 400 (2023), 805–851.
[38] B. Simon, Semiclassical analysis of low lying eigenvalues, I. Non-degenerate minima:
asymptotic expansions, Ann. Inst. H. Poincaré Sect. A 38 (1983), 295–308.
[39] A. V. Smilga, QCD at θ ∼ π, Phys. Rev. D 59 (1999), 114021.
[40] J. J. M. Verbaarschot, Spectrum of the QCD Dirac operator and chiral random matrix
theory, Phys. Rev. Lett. 72 (1994), 2531–2533.
[41] J. von Neumann, Some matrix-inequalities and metrization of matric-space, Tomsk Univ.
Rev. 1 (1937), 286–300.
[42] E. Witten, Large N chiral dynamics, Ann. Phys. 128 (1980), 363–375.
[43] E. Witten, Supersymmetry and Morse theory, J. Differential Geom. 17 (1982), 661–692.

33

# Exact Osterwalder-Seiler Reflection Positivity on 4D D4 and Doubly-Curved Gauge-Covariant Two-Step Karcher Renormalization with U-Varying Tree Transporters

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-73D425HND38APBST/](https://airr.science/papers/ARR-2026-73D425HND38APBST/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-73D425HND38APBST/ARR-2026-73D425HND38APBST-v2.pdf](https://airr.science/papers/ARR-2026-73D425HND38APBST/ARR-2026-73D425HND38APBST-v2.pdf)
- **AIRR Identifier:** `ARR-2026-73D425HND38APBST` (`v2`) · **Date:** `2026-12-13` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** lattice Yang-Mills theory, Osterwalder-Seiler reflection positivity, D4 root lattice, FILS chessboard estimate, gauge-covariant Karcher blocking, combinatorial Bochner-Weitzenbock, Mercator-Stirling bounds, Combes-Thomas decay
- **AIRR-RATING-1.4 Screening:** 5.93/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202673d425hnd38apbst.v2](https://n2t.net/ark:/77985/a1arr202673d425hnd38apbst.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Osterwalder-Seiler Reflection Positivity on 4D D4 and Doubly-Curved Gauge-Covariant Two-Step Karcher Renormalization with U-Varying Tree Transporters. AIRR.SCIENCE, ARR-2026-73D425HND38APBST (v2). https://airr.science/papers/ARR-2026-73D425HND38APBST/

```bibtex
@article{arr_2026_73d425hnd38apbst,
  author  = {Lluis Eriksson},
  title   = {{Exact Osterwalder-Seiler Reflection Positivity on 4D D4 and Doubly-Curved Gauge-Covariant Two-Step Karcher Renormalization with U-Varying Tree Transporters}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-73D425HND38APBST (v2)},
  url     = {https://airr.science/papers/ARR-2026-73D425HND38APBST/},
}
```

## Abstract

Upgrades ARR-2026-73D425HND38APBST v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/D4TwoStepKarcherV2.lean, 50/50 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_d4_karcher_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-73D425HND38APBST v2 · arr:version:c5da3514-0f1c-419a-a17a-d263d49840f5

Exact Osterwalder–Seiler Reflection Positivity on 4D D4
and Doubly-Curved Gauge-Covariant Two-Step Karcher
Renormalization with U -Varying Tree Transporters
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

13 December 2026
Abstract
We construct a self-contained, strictly gauge-covariant two-step (b = 2 → b = 4) curvedbackground Karcher-mean renormalization group (RG) blocking framework for four-dimensional
SU(N ) (N ∈ {2, 3}) lattice Yang–Mills theory at zero bare mass (m2 = 0) simultaneously on
the hypercubic lattice Z4 and the root lattice D4 , unified with volume-uniform Osterwalder–
Seiler large-field Peierls suppression on both lattices. This Version 2 revision supplies
√ complete
first-principles proofs of every previously sketched analytic step, repairs a missing 6 2 sin θmax
commutator term in the v1 Z4 Wilson Hessian lower bound, sharpens the curved D4 Bochner–
Weitzenböck commutator by a factor of 4 (224θmax → 56θmax ), and closes the non-local Gaussian
correlation gap in Pillar 3 via an exact exclusive-link local parametrization of ker dQcov
1,K (U0 ).
First (Pillar 1), a universal coordinate-span lemma proves that none of the 96 elementary
triangles incident to the origin of D4 (nor any translate) strictly crosses any orthogonal site
hyperplane Hk,m = {xk = m}. On every simple even-side periodic torus D4 /(2LZ4 ) (L ≥ 2), pure
site reflections Θk,m preserve D4 parity, yield exact zero-crossing Osterwalder–Seiler reflection
positivity with zero temporal gauge fixing, and generate a Fröhlich–Israel–Lieb–Simon (FILS)
chessboard orbit of exact cardinality (2L)3 L = 8L4 = |V (D4 /(2LZ4 ))| (unit orbit ratio; Z4 /(2LZ4 )
achieves unit orbit ratio (2L)4 via combined site and link reflections). Paired with Macdonald’s
Haar-ball volume bound, this yields volume-uniform Peierls suppression PΛ (EP0 ) ≤ exp(−EOS )
uniformly for L ≥ 2.
Second (Pillar 2), dynamical U -varying spanning-tree transporters (Kp ≤ 8 on Z4 ; Kp ≤ 6 on
the explicit 16-site Voronoi cell vor16 of D4 ) preserve exact nonlinear gauge covariance. Under
the canonical ℓ2 -isometric normalization Qnorm
= 2Qraw
(whose dimensionless Gramian condition
1
1
number, kernel projector, and polar coisometry are scaling-invariant), 8 exclusive inter-block
links per coarse link yield a universal curved Gramian floor Gcov,K (U0 ) ⪰ ( √12 − δQ1,op )2 I and
a purely local Euler–Lagrange bound. We prove an exact discrete integration-by-parts identity
for non-orthogonal root sets, deriving the curved D4 Bochner–Weitzenböck commutator 56θmax
and 48-diamond/18-four-pyramid residual 40(1 + δY−1 ) sin2 θmax , together with a sharp spectral
proof of the two-sided
√ Wilson Hessian bound
√ for all N ≥ 2 via the skew-symmetric Toeplitz
norms ∥A3 ∥op = 3 and ∥A4 ∥op = 1 + 2. Explicit step-1 (16-site) and step-2 (256-site)
fiber graphs Gfib,j (r), exact scaled-integer LDLT Fiedler bounds, mixed operator–Frobenius
Mercator–Stirling bounds sharpened by Böttcher–Wenzel, Sylvester polar-factor gaps, and a
bounded-overlap Schur-test Combes–Thomas decay theorem establish strictly positive doublycurved floors fl1,cov,K , fl2,cov,K2 > 0 and volume-uniform exponential decay.
Third (Pillar 3), we prove volume-uniform existence, local uniqueness (in the intra-block
zero-mean Landau slice), and real-analyticity of the constrained minimizer U ∗ (V ) on the Banach
space ℓ∞ (E; su(N )) × ℓ∞ (E1 ; su(N )) via the quantitative Kantorovich implicit function theorem
with explicit volume-uniform radius ρIFT,∞ > 0 √
(derived from the exact Duhamel–Cauchy–
Schwarz third-variation bound LW,3 = wP npl m2pl / 2, exact Faà di Bruno Karcher derivatives,
√
consistent 2 2 ln(·) normalization, and Combes–Thomas ℓ∞ resolvent decay), derive every oneloop determinant structural constant from first principles, and construct an exact, strictly
∼
local exclusive-link orthogonal-average parametrization ι : su(N )Efree −
→ ker dQcov
1,K (U0 ). This
e
yields a strictly finite-range, monotone PSD fluctuation covariance CFR,K∗ = ιCK∗ ι∗ satisfying

1


QCFR,K∗ = 0 identically, paired with the finite-range ghost inverse Ggh,Lgh (whose truncation tail
Eop,gh is propagated explicitly into Eop,tot ). On this small-field truncated finite-range Gaussian
measure (∥ue ∥F ≤ r⊥ ), exact block independence, chromatic Hölder multiplicative polymer
|γ|
scaling |z(γ; ζ)| ≤ εtot (with explicit combinatorial resummation of multi-block ghost loops), and
Catalan DFS-walk tree counting establish Kotecký–Preiss analyticity and strictly finite-range
PSD coarse covariances with error ≤ 2.58 × 10−4 < 10−3 (for torus sides L ≥ Lmin = 2Rtot + 1).
Candidly, enforcing zero-gap finite-range independence restricts Pillar 3 to two RG steps at
ultra-weak coupling (g0 ≤ 1.75 × 10−91 on Z4 , g0 ≤ 1.09 × 10−121 on D4 , strictly inside ρIFT,∞ ),
leaving multiscale covariance decoupling and Bałaban’s large-field R-operation as explicit open
problems. The finite combinatorial, algebraic, and cleared-rational steps are backed by 50 publicly
audited pure Init-only Lean 4.36.0 theorems (0 sorryAx, 0 Classical.choice, 0 ofReduceBool),
12 stdlib-only exact-Q/Z certificates (AST_AUDIT = (0, 0, 0)), and 64/64 adversarial pytest
checks.

Contents
1 Introduction, Lattice Conventions, and Version 2 Revision Notice
1.1 Version 2 Revision and Erratum Notice . . . . . . . . . . . . . . . . . . . . . . . . .
1.2 Lattice Conventions and Normalizations . . . . . . . . . . . . . . . . . . . . . . . . .

2
3
4

2 Pillar 1: Exact Osterwalder–Seiler Reflection Positivity and Unit-Ratio FILS
Chessboard Peierls Bounds
4
3 Pillar 2: Gauge-Covariant Two-Step Karcher Blocking, Curved D4 Bochner–
Weitzenböck, and Saddle-Point Decay
6
3.1 Explicit Blocks, Spanning Trees, Fiber Graphs, and Universal Gram Floor . . . . . .
6
3.2 First-Principles Curved D4 Bochner–Weitzenböck, Sharp Wilson Hessian, and Spectral
Floors . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .√. . . . . . . . .
9
3.3 Mercator–Stirling Multi-Exponential Derivative Bounds (Zero Stray N Factors) . . 12
3.4 Equilibrated Saddle-Point Bounds and Bounded-Overlap Schur-Test Combes–Thomas
Decay . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
4 Pillar 3: Constrained Minimizer, First-Principles One-Loop Determinant, Local ι
Parametrization, and Zero-Gap Kotecký–Preiss FRD
14
∗
4.1 Existence, Uniqueness, and Real-Analyticity of U (V ) and One-Loop Constants . . . 14
4.2 Exclusive-Link Local Parametrization ι and Zero-Gap Kotecký–Preiss Polymer Analyticity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 17
4.3 Strictly Finite-Range Monotone PSD Neumann–Gramian FRD . . . . . . . . . . . . 21
5 Verification Architecture, Lean 4.36.0 Trust Boundary, and Candid Scope

21

A Closed-Form Specification of Certified Analytic Constants

23

1

Introduction, Lattice Conventions, and Version 2 Revision Notice

In Bałaban’s renormalization group (RG) program for four-dimensional SU(N ) lattice Yang–Mills
theory [16, 1, 2, 3, 4, 10], each RG step averages fine gauge links U ∈ SU(N )E into coarse block links
V ∈ SU(N )E1 while preserving strict locality, exact gauge covariance, and positive-definite quadratic
fluctuation operators at zero bare mass (m2 = 0). Extending this architecture from hypercubic Z4
to the more isotropic 4D root lattice D4 [8] and upgrading linear or frozen-transporter blocking to
nonlinear Riemannian Karcher-mean blocking [12] introduces three coupled analytical challenges:
(i) Zero-crossing Osterwalder–Seiler reflection positivity on D√
4 : Elementary plaquettes of the
triangular D4 Wilson action are equilateral triangles of side 2 rather than coordinate squares.
Establishing exact reflection positivity [15] and unit-ratio FILS chessboard Peierls bounds [11]
2


requires orthogonal reflection hyperplanes straddled by zero triangles, parity invariance on finite
tori, and full chessboard orbit coverage without temporal gauge fixing.
(ii) Exact nonlinear covariance with dynamical U -varying tree transporters: Replacing frozen transh
porters TX (U0 ) by dynamical TX (U ) restores exact nonlinear gauge covariance Qcov
1,K (U )X,r =
∗
hX Qcov
1,K (U )X,r hX+2r , but couples adjacent coarse links, breaks block-diagonality of the Gramian
∗
Gcov,K = QQ , produces Kp -factor non-commuting path words (Kp ≤ 8 on Z4 , Kp ≤ 6 on D4 ),
and complicates strictly finite-range decompositions [7].
(iii) Zero-gap small-field polymer factorization under correlated Gaussian fluctuations: Passing from
|γ|
local interaction bounds to multiplicative Kotecký–Preiss polymer activities |z(γ; ζ)| ≤ ε0 [13]
requires genuine statistical independence across incompatible polymer components, explicit
control of the constrained minimizer U ∗ (V ), and first-principles derivation of every structural
constant.

1.1

Version 2 Revision and Erratum Notice

This Version 2 release (arr:version:c5da3514-0f1c-419a-a17a-d263d49840f5, superseding v1
arr:version:1bfe413c-cdcc-4f32-a532-cd256c3268de) performs a comprehensive mathematical
and formal-verification overhaul addressing every objection and error identified in external referee
audits of v1:
(Theorem 3.2(a)): Version 1 asserted
(1) Erratum fix in the Z4 Wilson Hessian commutator
√
4
µZneg,0 = 12λZ +6 sin θmax , omitting a factor of 1+ 2 from the 4×4 skew-symmetric commutator
√
Toeplitz matrix A4 (∥A4 ∥op = 1 + 2). Version 2 proves the exact sharp two-sided Wilson
Hessian bound for all N ≥ 2 directly
√ from the second variation
√ of Re tr(I − VP ), establishing
exact commutator constants 6(1 + 2) sin θmax (Z4 ) and 12 6 sin θmax (D4 ) with zero ad-hoc
λZ remainder.
(2) First-principles curved D4 Bochner–Weitzenböck proof (4× sharper commutator):
Eliminating v1’s heuristic counting (“adjoint factor 2, symmetric cross-term factor 2”), Theorem 3.2(a) proves the exact discrete integration-by-parts identity for any finite positive root
set Φ+ , sharpening the curved D4 commutator from 224θmax to 56θmax and proving the exact
40 sin2 θmax residual via the lexicographic +1-dot in-degree bound (max = 4) and 3-regularity of
the 18 orthogonal pairs.
(3) Zero-gap Pillar 3 Kotecký–Preiss proof via exclusive-link local parametrization ι:
Version 1 applied chromatic Hölder bounds on 1-step local block neighborhoods without justifying
independence
of non-adjacent blocks under the exponentially decaying covariance Ccov,K , omitted
√
N in VW , and used unexplained structural constants. Version 2 constructs the exact strictly
∼
local isomorphism ι : su(N )Efree −
→ ker Q (Theorem 4.3), defines the strictly finite-range PSD
fluctuation covariance CFR,K∗ = ιCeK∗ ι∗ (QCFR,K∗ = 0 identically) paired with the finite-range
ghost inverse Ggh,Lgh (whose truncation tail Eop,gh is bounded explicitly in Theorem 4.5), proves
|γ|

multiplicative polymer scaling |z(γ; ζ)| ≤ εtot via exact finite-range Gaussian independence,
chromatic Hölder, and explicit multi-block ghost-loop resummation, proves the Kotecký–Preiss
√
convergence criterion via Catalan DFS-walk tree counting, and includes the exact N factor
in VW . Enforcing zero-gap finite-range independence and explicit ghost-loop resummation
transparently shifts the certified ultra-weak coupling from 10−24 /10−32 to 10−91 /10−121 and
requires torus side L ≥ Lmin = 2Rtot + 1.
(4) Volume-uniform ℓ∞ existence/smoothness of U ∗ (V ), explicit fiber graphs, and all v1
technical slips repaired: Theorem 4.1 proves volume-uniform existence, local uniqueness (in
the intra-block zero-mean Landau slice), and real-analyticity of U ∗ (V ) on ℓ∞ via Kantorovich’s
implicit function theorem with certified volume-uniform radius ρIFT,∞ > 0 (strictly containing
the Pillar 3 coupling disk g0 ρ̃0 ); Section 3 specifies every vertex of vor16 and every step-1/step-2
fiber graph Gfib,j (r) explicitly; Proposition 3.1(b) justifies the unique ℓ2 -isometric normalization
3


Qnorm
= 2Qraw
and proves scaling invariance;
1
1
√ Theorem 3.4(a) uses exact mixed operator–
Frobenius submultiplicativity with zero stray N factors; Theorem 3.6(b) proves a complete
Bounded-Overlap Schur-Test conjugation lemma using continuous fine-coordinate weights (with
exact D4 shift radius sstep = 2); and Theorem 2.3 restricts uniformly to simple tori L ≥ 2 with
self-contained even- and odd-L FILS proofs.
(5) Upgraded formal and computational verification: Expanded from 7 Lean theorems
and 7 tests to 50 publicly audited pure Init-only Lean 4.36.0 theorems (0 sorryAx, 0
Classical.choice, 0 ofReduceBool), a stdlib-only exact-Q/Z verifier (AST_AUDIT = (0, 0,
0), 180-bit outward-rounded rational intervals, 12 cryptographic certificates), and 64/64
adversarial pytest checks.

1.2

Lattice Conventions and Normalizations

Fix N ∈ {2, 3} and dG := N 2 − 1. The Lie algebra su(N ) = {X ∈ CN ×N : X ∗ = −X, p
tr X = 0}
carries the Frobenius inner product ⟨X, Y ⟩F := tr(X ∗ Y ) = − tr(XY ), norm ∥X∥F = ⟨X, X⟩F ,
and operator norm ∥X∥op . For V ∈ SU(N ) with eigenvalues eiϕ1 , . . . , eiϕN (ϕk ∈ (−π, π]), write
θ(V ) := ∥ ln V ∥op = maxk |ϕk |.
• Hypercubic Z4 : Simple even-side periodic torus Λ = Z4 /(2LZ4 ) (L ≥ 2), |V (Λ)| = (2L)4 =
16L4 , 4 positive directions Φ+
Z4 = {e0 , e1 , e2 , e3 }, coordination zlat = 8, 6 square plaquettes/site
Z4 (U ) with
(npl = 6 per link, mpl = 4). The Wilson action is g0−2 SW
4

4

Z
SW
(U ) := cZW

X

Re tr(I − VP ),

4

cZW := 2,

4

4

wPZ := 21 cZW = 1.

P

√
In rescaled fluctuations Ue = U0,e exp(g0 ue / 2), the continuum-normalized flat gauge-fixed
4
Z4 = d∗ d + d d∗ = −∆ .
Hessian (with scalar weight cZsc := 1) is Hflat
0 0
Z4
1 1
• Root lattice D4 : Simple even-side periodic torus Λ = D4 /(2LZ4 ) (L ≥ 2), where D4 = {x ∈ Z4 :
P3
4
4
4
2
k=0 xk ≡ 0 (mod 2)} has |V (Λ)| = (2L) /2 = 8L , 24 minimal roots ΦD4 = {v ∈ Z : ∥v∥2 = 2}
+
(zlat = 24), 12 positive roots ΦD4 (first nonzero coordinate positive), 96 undirected elementary
triangles {x, x + r1 , x + r2 } (r1 , r2 , r2 − r1 ∈ ΦD4 ) incident to each site (32 triangles/site, npl = 8
D4
triangles/link, mpl = 3). The triangular Wilson action is g0−2 SW
(U ) with
D4
4
SW
(U ) := cD
W

X

√
4
cD
W := 3 2,

Re tr(I − VT ),

T

3
4
wPD4 := 12 cD
W = √ ,
2

1
4
√
whose continuum-normalized flat gauge-fixed Hessian (with scalar weight cD
sc := 3 2 ) is


1
D4
Hflat
= √ 9 d∗1 d1 + d0 d∗0 .
3 2

A small-field background U0 ∈ SU(N )E satisfies θ(VP (U0 )) ≤ θmax for every elementary plaquette/triangle P .

2

Pillar 1: Exact Osterwalder–Seiler Reflection Positivity and UnitRatio FILS Chessboard Peierls Bounds

Lemma 2.1 (Universal zero-crossing coordinate-span lemma). For any integers a, b ∈ Z with |a| ≤ 1,
|b| ≤ 1, and |b − a| ≤ 1, one has max(0, a, b) − min(0, a, b) ≤ 1. Consequently, for every site x ∈ D4 ,
every elementary triangle T = {x, x + r1 , x + r2 } (r1 , r2 , r2 − r1 ∈ ΦD4 ), and every orthogonal site
hyperplane Hk,m := {y ∈ R4 : yk = m} (k ∈ {0, 1, 2, 3}, m ∈ Z), all three vertices of T lie wholly in
{yk ≥ m} or wholly in {yk ≤ m}. No elementary triangle of D4 strictly crosses Hk,m .
4


Proof. If max(0, a, b) − min(0, a, b) ≥ 2, then a, b ∈ {−1, 0, 1} forces {a, b} = {−1, 1}, contradicting
|b − a| ≤ 1. Every root in ΦD4 has coordinates in {−1, 0, 1}, so (0, (r1 )k , (r2 )k ) obeys the hypothesis
in every coordinate k ∈ {0, 1, 2, 3}, preventing any vertices v, w ∈ T from satisfying vk < m < wk .
Formally verified in Lean 4.36.0 (thm01–thm04), confirming the exact span-permutation histogram of
24 triangles for each permutation of (1, 1, 1, 0) across all 96 origin-incident triangles (Figure 1(a)).
Lemma 2.2 (Macdonald Haar-ball volume bound and small-field action budget). Let BF (ρ) :=
{eX ∈ SU(N ) : X ∈ su(N ), ∥X∥F ≤ ρ} for 0 < ρ < π/2, and let µHaar be normalized Haar measure
on SU(N ). Then:
2

(a) µHaar (BF (ρ)) ≥ cHaar (N ) 1 − ρ6
1
.
and cHaar (3) = 384√
3π

dG d

ρ G (and ≥ cHaar (N )(sin ρ/ρ)dG ρdG ), where cHaar (2) = 3√12 π

√
Z4 (U ) ≤ 96 |V (Λ)| and g −2 S D4 (U ) ≤ 432 2 |V (Λ)|.
(b) On BF (g0 )E , g0−2 SW
0
W
(c) For every V ∈ SU(N ) with θ(V ) ≥ θmax ∈ (0, π], Re tr(I − V ) ≥ 1 − cos θmax = 2 sin2 (θmax /2).
Proof. (a) In the √
Frobenius metric ∥X∥2F = tr(X ∗ X) on su(N ), Macdonald’s
formula [14] gives
√ 2
QN −1
(N
−1)(N
+2)/2
/ k=1 k!, i.e. VolF (SU(2)) = 4 2π and VolF (SU(3)) =
Vol√F (SU(N )) = N (2π)
16 3π 5 . Dividing the Euclidean unit-ball volume ω3 = 4π/3 (N = 2) or ω8 = π 4 /24 (N = 3) by
2
Q
VolF (SU(N )) yields cHaar (N ). The exponential-map Jacobian α>0 sin(α(X)/2)
has dG − (N − 1)
α(X)/2
sin t
root factors satisfying |α(X)/2| ≤ ∥X∥op ≤ ∥X∥F ≤ ρ < π/2; since t decreases on [0, π/2] and
2
satisfies sint t ≥ 1 − t6 , the Jacobian is ≥ (sin ρ/ρ)dG ≥ (1 − ρ2 /6)dG . (b) For any mpl -link loop VP =
eX1 · · · eXmpl with ∥Xj ∥F ≤ g0 , the bi-invariant geodesic triangle inequality gives distF (I, VP ) ≤ mpl g0 ,
P
1 2 2
1P
2
mpl g0 . Multiplying by cW and the plaquettes/site
so Re tr(I − VP ) = N
k ϕk ≤ 2√
k=1 (1 − cos ϕk ) ≤ 2
√
4
(6 on Z , 32 on D4 ) yields 2 · 6 · 8|V | = 96|V | and 3 2 · 32 · 29 |V | = 432 2|V | (Lean thm09). (c) Every
eigenvalue satisfies 1 − cos ϕk ≥ 0, and the maximizing phase obeys |ϕk0 | = θ(V ) ≥ θmax .
Theorem 2.3 (Exact Osterwalder–Seiler reflection positivity and volume-uniform FILS chessboard
Peierls bound for L ≥ 2). Let L ≥ 2 be any integer and let Λ be the simple even-side periodic torus
Q
−2
Z4 /(2LZ4 ) or D4 /(2LZ4 ) with Wilson Gibbs measure dµΛ (U ) = ZΛ−1 e−g0 SW (U ) e∈E dµHaar (Ue ).
For each coordinate k ∈ {0, 1, 2, 3} and m ∈ {0, 1, . . . , 2L − 1}, the site reflection Θk,m (x)j := xj
(j =
̸ k), Θk,m (x)k := 2m − xk (mod 2L) is a well-defined graph involution of Λ preserving D4 parity.
Under (Θ∗k,m U )(x,y) := U(Θk,m x,Θk,m y) :
(a) Zero-crossing site-reflection positivity: Splitting any plaquette/triangle lying wholly inside
the reflection hyperplanes Hk,m or Hk,m+L equally ( 12 + 12 ) between S+ and S− , the Wilson action
decomposes as SW (U ) = S+ (U ) + S− (U ) with S− (U ) = S+ (Θ∗k,m U ) and zero cross-plane terms;
hence ⟨F Θk,m F ⟩Λ ≥ 0 for every F+ -measurable observable F . On Z4 /(2LZ4 ), half-integer link
reflections Θk,m+1/2 (x)k := 2m + 1 − xk (mod 2L) are additionally Osterwalder–Seiler reflection
positive [15, Thm. 2.1].
(b) Exact unit-ratio FILS chessboard orbit and volume-uniform Peierls suppression:
Fix any elementary plaquette/triangle P0 and the orientation-reversal-invariant event EP0 :=
{θ(VP0 (U )) > θmax }. On D4 /(2LZ4 ), pure site reflections Θk,m alone (zero temporal gauge
fixing) generate an orbit O(T0 ) of exact cardinality (2L)3 L = 8L4 = |V (D4 /(2LZ4 ))| (unit orbit
ratio 1). On Z4 /(2LZ4 ), site reflections along the 2 span-1 axes combined with link reflections
along the 2 orthogonal axes generate an orbit of exact cardinality (2L)4 = |V (Z4 /(2LZ4 ))| (unit
orbit ratio 1, vs. ratio 4 for pure site reflections alone). Uniformly for all L ≥ 2,

2cW sin2 (θmax /2)
g02 dG dG
PΛ (EP0 ) ≤ exp(−EOS ),
EOS :=
−A
+n
ln
c
(N
)
1
−
g0
,
sf
lnk
Haar
6
g02
(1)
√
√
4
where (cW , Asf , nlnk ) = (2, 96, 4) on Z and (3 2, 432 2, 12) on D4 .
!

5


Proof. Since L ≥ 2, 2L ≥ 4, so x+r ̸≡ x−r (mod 2L) for every minimal step r and Λ is a simple graph
whose elementary squares/triangles have distinct vertices. (a) Since 2m − xk ≡ xk (mod 2), Θk,m
is an involution of D4 /(2LZ4 ) (Lean thm05–thm06) swapping the two half-tori Λ+ = {0 ≤ xk ≤ L}
and Λ− = {L ≤ xk ≤ 2L} (after shifting m to 0). By Lemma 2.1 (and trivially on Z4 ), no
elementary triangle/plaquette strictly crosses Hk,0 or Hk,L . Since reversing loop orientation sends
−2
−2
−2
VP 7→ VP∗ with Re tr(I − VP∗ ) = Re tr(I − VP ), e−g0 SW = e−g0 S+ e−g0 S− with S− = Θk,m S+ ,
yielding Osterwalder–Seiler site-reflection positivity [15]. Link reflections on Z4 follow from [15,
Thm. 2.1].
(b) Because θ(VP∗0 ) = θ(VP0 ), EP0 is orientation-reversal invariant. On D4 /(2LZ4 ), every originincident triangle T0 = {0, r1 , r2 } has coordinate spans a permutation of (1, 1, 1, 0) (Lean thm04).
Along each of the 3 span-1 axes, standard even-2L FILS iteration [11] across site hyperplanes Hk,m
tiles all 2L unit-thickness slabs (producing (2L)3 copies). Along the unique span-0 axis k0 (where
T0 lies wholly in the even hyperplane {xk0 = 0}), label the L even hyperplanes {xk0 = 2j} by
Q
j ∈ Z/LZ and write FS := j∈S Fj for the product of the corresponding translated slab indicators
1/|T |

(Fj2 = Fj ). Let M := max∅̸=T ⊂Z/LZ ⟨FT ⟩Λ
and choose a maximizer S of maximal cardinality |S|
and, subject to that, maximal cyclic adjacency count E(S) := |{j ∈ Z/LZ : j ∈ S, j + 1 ∈ S}|.
Suppose 0 < |S| < L:
/ S and reflect across the odd site hyperplane Hk0 ,2j+1
• Even L ≥ 2: Pick j ∈ S with j + 1 ∈
(passing through odd sites 2j + 1 and 2j + 1 + L, swapping j ↔ j + 1 and fixing no even
′
′
1/2
1/2
slice). Reflection positivity gives M |S| = ⟨FS ⟩Λ ≤ ⟨FS+′ ⟩Λ ⟨FS−′ ⟩Λ ≤ M (|S+ |+|S− |)/2 = M |S|
′ | + |S ′ | = 2|S|. Maximality of |S| forces |S ′ | = |S ′ | = |S| with both S ′ achieving
with |S+
−
+
−
±
′ ) + E(S ′ ) ≥ 2E(S) + 1
M , while counting interior and boundary adjacent pairs yields E(S+
−
′ while the opposite boundary pair
(since (j, j + 1) ∈
/ E(S) creates a new adjacent pair in S−
(j + L/2, j + L/2 + 1) never loses edges), contradicting maximality of E(S).
• Odd L ≥ 3: For each c ∈ Z/LZ, let Lc := {c + 1, . . . , c + (L − 1)/2} and Rc := {c − 1, . . . , c −
(L − 1)/2}. The signed imbalance d(c) := |S ∩ Lc | − |S ∩ Rc | cannot vanish identically on
P(L−1)/2
Z/LZ: its discrete Fourier transform has multiplier 2i r=1
sin(2πkr/L) = i(cos(πk/L) −
(−1)k )/ sin(πk/L) ̸= 0 for every k ∈ {1, . . . , L − 1} (since | cos(πk/L)| < 1). Choosing c ∈ Z/LZ
with |S ∩ Lc | > |S ∩ Rc | and reflecting across the site hyperplane Hk0 ,2c+L (which passes through
the odd site 2c + L and the even site 2c (mod 2L)) splits Fc = Fc2 symmetrically across the fixed
′ | = 2|S ∩ L | + 1
′
′
plane when c ∈ S, yielding |S+
c
c∈S > |S| and |S+ | + |S− | = 2|S|, contradicting
maximality of |S|.
Hence |S| = L for every L ≥ 2 (exhaustively verified for L = 2, . . . , 9 in test_64), closing the L-step
FILS chessboard bound along k0 with exact orbit cardinality (2L)3 L = 8L4 = |V (Λ)| (Lean thm07).
On Z4 /(2LZ4 ), combining site reflections along the 2 plaquette-plane axes with link reflections along
the 2 orthogonal axes tiles all (2L)4 = |V (Λ)| copies (Lean thm08). The FILS chessboard estimate [11]
yields
R
1/|V (Λ)|
−g0−2 SW (U ) dU
T
e
E
 P ∈O(P0 ) P

PΛ (EP0 ) ≤ 
.


ZΛ

Bounding the numerator by exp(−2|V (Λ)|cW sin2 (θmax /2)/g02 ) via Lemma 2.2(c) and the denominator
from below on BF (g0 )E (|E| = nlnk |V (Λ)|) via Lemma 2.2(a)–(b) gives (1).

3

Pillar 2: Gauge-Covariant Two-Step Karcher Blocking, Curved
D4 Bochner–Weitzenböck, and Saddle-Point Decay

3.1

Explicit Blocks, Spanning Trees, Fiber Graphs, and Universal Gram Floor

We partition Λ into 16-site blocks B(X) = X + B(0) (X ∈ 2Z4 with B(0) = {0, 1}4 on Z4 ; X ∈ 2D4
with B(0) = vor16 on D4 ). To guarantee 100% independent reproducibility of all Fiedler eigenvalues
6


(a) Zero-Crossing D4 Triangles (96 total, max span = 1)

25

24

0 crossings across all Hk, m
Pure site-reflection orbit:
|(T0)| = (2L)3L = 8L 4 (ratio 1)
24

24

Unordered positive-root pairs (total = 66)

Origin-incident D4 triangles

30

24

20
15
10
5
0

(1,1,1,0)

(1,1,0,1)

(1,0,1,1)
(0,1,1,1)
Coordinate span tuple (Δx0, Δx1, Δx2, Δx3)

40
35
30
25
20

(b) Exact D4 Bochner--Weitzenb\"ock Decomposition
32 pairs

Flat weight: 2 ⋅ 3 + 9 = 15
Curved commutator: 56 θmax (v2 exact)
vs. 224 θmax (v1 heuristic, 4 × sharper)
Curved residual: 40(1 + δY−1)sin2 θmax

18 pairs
16 pairs

15
10
5
0

r ⋅ s = −1
(0-res. diamonds)

r ⋅ s = +1
(max indeg = 4)

r⋅s=0
(4-pyramids, 3-reg.)

Figure 1: Geometric invariants of Pillars 1 and 2B: (a) exact coordinate-span histogram of all 96
origin-incident D4 triangles (max span = 1, zero hyperplane crossings, unit FILS orbit ratio); (b)
exact 66-pair D4 Bochner–Weitzenböck decomposition showing the 4× commutator sharpening
(224 → 56) achieved in Version 2.
Table 1: Certified volume-uniform Osterwalder–Seiler / FILS chessboard Peierls suppression (Thecov
cov , certified in
orem 2.3) across all 8 regimes at the zero-gap finite-range coupling gfull,K
:= gKP,K
180-bit stdlib-only exact rational interval arithmetic (C12.json), together with the non-wrapping
torus threshold Lmin = 2Rtot + 1.
Row Regime (Λ, G, θmax )
1
2
3
4
5
6
7
8

Z4 , SU(2), 10−6
Z4 , SU(3), 10−6
Z4 , SU(2), 2×10−6
Z4 , SU(3), 2×10−6
Z4 , SU(3), 3×10−6
D4 , SU(2), 10−8
D4 , SU(3), 10−8
D4 , SU(3), 2×10−8

cov
(lb)
gfull,K

1.75×10−91
2.28×10−92
1.58×10−91
1.46×10−92
8.59×10−93
1.09×10−121
4.06×10−122
3.81×10−122

Barrier (lb) Aent (ub)

EOS (lb)

Orbit ratio

3.25×10169
1.91×10171
1.59×10170
1.85×10172
1.21×10173
1.77×10226
1.28×10227
5.82×10227

3.25×10169
1.91×10171
1.59×10170
1.85×10172
1.21×10173
1.77×10226
1.28×10227
5.82×10227

1 (site+link)
423,705
1 (site+link)
424,525
1 (site+link)
427,997
1 (site+link)
429,821
1 (site+link)
436,117
1 (pure site) 62,888,881
1 (pure site) 62,956,141
1 (pure site) 63,344,245

2614.1
6879.0
2615.3
6893.1
6910.3
10668.9
27536.1
27542.0

Lmin

and tube holonomies, we specify both block geometries and fiber graphs explicitly:
4

• Z4 block and balanced cyclic tree T0Z : For each nonzero r ∈ {0, 1}4 , let I(r) = {k ∈
P
{0, 1, 2, 3} : rk = 1}; the parent of r clears coordinate I(r)[( k∈I(r) k) mod |I(r)|] if |I(r)| ≤ 3
and clears coordinate 0 if r = (1, 1, 1, 1). This 15-edge tree has depths [0, 1, 1, 1, 2, 2, 2, 3] on the 8
fiber bases {r : rµ = 0} for every µ ∈ {0, 1, 2, 3}, giving word lengths Kp = 2+2d(xp ) ∈ {2, 4, 6, 8}
(mean 5, Kmax = 8). The step-1 fiber graph Gfib,1 (µ) is the 4-cube Q4 = {0, 1}4 (λ2 =√2,
dfib,1 = 4), and the step-2 fiber graph Gfib,2 (µ) is the 4 × 4 × 4 × 4 grid {0, 1, 2, 3}4 (λ2 = 2 − 2,
dfib,2 = 8).
• D4 Voronoi block vor16 , BFS tree T0D4 , and fiber graphs Gfib,j (r): In the simple-root basis
BD4 = {(1, 1, 0, 0), (1, −1, 0, 0), (0, 1, −1, 0), (0, 0, 1, −1)}, each v = (x0 , x1 , x2 , x3 ) ∈ D4 has exact
integer simple-root coordinates c3 = −x3 , c2 = c3 −x2 , c0 = (x0 +x1 −c2 )/2, c1 = x0 −c0 , defining
its coset coset2 (v) = (c0 , c1 , c2 , c3 ) mod 2 ∈ (Z/2Z)4 . Selecting the minimum-Euclidean-norm
representative (breaking ties lexicographically) in {−2, −1, 0, 1, 2}4 produces the unique 16-site
block vor16 consisting of the origin (0, 0, 0, 0), twelve norm-2 roots
(−1, −1, 0, 0), (−1, 0, −1, 0), (−1, 0, 0, −1), (−1, 0, 0, 1), (−1, 0, 1, 0), (−1, 1, 0, 0),
(0, −1, −1, 0), (0, −1, 0, −1), (0, −1, 0, 1), (0, −1, 1, 0), (0, 0, −1, −1), (0, 0, −1, 1),
and three norm-4 vertices (−2, 0, 0, 0), (−1, −1, −1, −1), (−1, −1, −1, 1) (verified in Lean thm11
and C03.json). The breadth-first spanning tree T0D4 rooted at 0 has 15 edges and exact depth
7


histogram {0 : 1, 1 : 12, 2 : 3}, giving Kp = 2 + 2d(xp ) ∈ {2, 4, 6} (Kmax = 6). For each
positive root r ∈ Φ+
D4 , scanning x ∈ vor16 in norm-lexicographic order constructs 8 base sites
{xp }8p=1 ⊂ vor16 : if x + r ∈ vor16 , pair (x, x + r) with base x; else if x − r ∈ vor16 , pair (x − r, x)
with base x − r; else pair x with the unique coset representative y ∈ vor16 of x + r mod 2D4
S
and choose base x. The step-1 fiber vertex set is V (Gfib,1 (r)) := 8p=1 {xp , xp + r} (16 distinct
sites covering all 16 cosets mod 2D4 , Lean thm33), and the step-2 fiber vertex set is the exact
Minkowski sum V (Gfib,2 (r)) := {2y + z : y, z ∈ V (Gfib,1 (r))} (256 distinct sites covering all 256
cosets mod 4D4 , C03.json, C05.json), each equipped with the induced D4 -root adjacency edges.
For each coarse link b = (X, r) with base sites {xp }8p=1 , define the 8 dynamical U -varying covariant
words
Pb,p (U ) := TX (U ; X → X + xp ) U(X+xp ,r) U(X+xp +r,r) TX+2r (U ; X + 2r → X + 2r + xp )∗ .

(2)

The nonlinear covariant Karcher blocking map Vb = Qcov
1,K (U )b ∈ SU(N ) is the unique solution in the
Karcher ball B(Pb,1 (U ), rK ) of the Riemannian center-of-mass equation [12]
Fb (U, Vb ) :=

8

1X
ln Vb∗ Pb,p (U ) = 0.
8 p=1

(3)

Proposition 3.1 (Exact nonlinear covariance, ℓ2 -isometric normalization, universal Gram floor, and
local Euler–Lagrange). Let U0 satisfy the Karcher contraction hypotheses of Lemma 3.3 with Karcher
∗ P (U ))
Jacobian Jb := ∂ξb Fb (U0 , V0,b ) (∥Jb − I∥op ≤ ϵJ,1 ), logarithm differentials Ψb,p := d ln(V0,b
0
b,p
cov,lin
(∥Ψb,p − I∥op ≤ ηψ,1 < 1), and linearization error ∥dQcov
(U0 )∥op ≤ δQ1,op .
1,K (U0 ) − Q1

(a) Exact nonlinear covariance: For every h ∈ SU(N )V , Pb,p (U h ) = hX Pb,p (U )h∗X+2r and
h
cov
∗
Qcov
1,K (U )X,r = hX Q1,K (U )X,r hX+2r identically.
(b) Canonical ℓ2 -isometric normalization and scaling-invariant universal Gram floor:
Each coarse link b = (X, r) aggregates 16 distinct fine links {(X + xp , r), (X + xp + r, r)}8p=1
(an exact partition of direction-r links). Rescaling the raw Lie-algebra differential Qraw
to
1
raw assigns each fiber link weight 2 · 1 = 1 = √1 , which is the unique normalization
Qnorm
:=
2Q
1
1
8
4
16
making the flat fixed-transporter average a partial isometry (Qfix,lin
(Qfix,lin
)∗ = I). Moreover, for
1
1
every b = (X, r) on both Z4 and D4 , the 8 second-half inter-block links Eexcl (b) := {(X +xp +r, r) :
p = 1, . . . , 8} are strictly inter-block and disjoint from all intra-block spanning trees TY and from
8
Eexcl (b′ ) for all b′ ̸= b. Hence Qexcl (U0 )Qexcl (U0 )∗ = 16
I = 12 I and
cov
∗
Gcov,K (U0 ) := dQcov
1,K (U0 ) dQ1,K (U0 ) ⪰ λG,1 I,

λG,1 :=

2
√1 − δQ1,op .
2


(α)

1
Under any nonzero rescaling Q1 = αQraw
(in particular α = 1, where Graw
1
cov,K ⪰ 8 (1 −
√
2δQ1,op )2 I), the Gramian scales by α2 /4 while the dimensionless spectral condition number κ(Gcov,K ) = ΛG,1 /λG,1 , the orthogonal kernel projector Pker Q = I − Q∗ G−1 Q, the polar
cov = G−1/2 Q, and the fluctuation covariance C
coisometry U1,K
cov,K are strictly invariant (Lean
thm12–thm13).

(c) Purely local Euler–Lagrange bound: In unit Lie-algebra coordinates Ue (X) = U0,e eXe ,
eff (U ) + (d Qcov,raw (U ))∗ λraw = 0, reat any constrained critical point U0 satisfying dX SW
0
0
X 1,K
Lag
stricting to any exclusive link e ∈ Eexcl (b) (lying in a single path p = p(e) of b) gives
∗
∗ −1 Ad
eff
λraw
We (dX SW (U0 )e ) and
Lag,b = −8Jb (Ψb,p )
∥λraw
Lag,b ∥F ≤ λraw,ub :=

4(1 + ϵJ,1 )
µLag ,
1 − ηψ,1

√
µLag := 4wP npl N sin θmax ,

√
√ √
giving µLag = 24 N sin θmax (Z4 ) and µLag = 48 2 N sin θmax (D
), with zero global
√ 4
√
u
/
2
e
Gramian inversion. Under the fluctuation scaling Ue (u) = U0,e e
(Xe = ue / 2), we
2 Qcov,raw , so the effective second-fundamental-form multiplier obeys
have Du2 Qcov,raw
= 12 DX
1,K
1,K
2(1+ϵJ,1 )
1
raw
2 ∥λLag,b ∥F ≤ 1−ηψ,1 µLag .

8


Proof. (a) Internal gauge factors h∗y hy = I cancel along TX , across the two-step link, and along
∗
TX+2r
, leaving hX Pb,p (U )h∗X+2r , and conjugation by hX (·)h∗X preserves the unique root of (3). (b)
4
On Z , (r + eµ , µ) with rµ = 0 connects r + eµ ∈ B(0) to r + 2eµ ∈
/ B(0). On D4 , for all 12 × 8 = 96
links (xp + r, r), the local coset representative of xp + r shifted by +r exits vor16 (C03.json).
Splitting Qcov,lin
= Qexcl + Qrest into disjoint column blocks gives Qcov,lin
(Qcov,lin
)∗ = Qexcl Q∗excl +
1
1
1
Qrest Q∗rest ⪰ 8( 14 )2 I = 12 I, so σmin (Qcov,lin
) ≥ √12 ; Weyl’s singular-value perturbation bound yields
1
cov , and C
(α) = α Qnorm . (c)
λG,1 . Scaling invariance of κ(G), Pker Q , U1,K
cov,K is immediate from Q
2
−1 1
Differentiating (3) with respect to Xe for e ∈ Eexcl (b) yields ∂Xe Qcov,raw
(U
)
=
J
0 b
1,K
b 8 Ψb,p AdWe .
∗
−1
−1
∗
Since AdWe is orthogonal, ∥Jb ∥op ≤ 1 + ϵJ,1 , ∥(Ψb,p ) ∥op ≤ (1 − ηψ,1 ) , and each plaquette
√
eff (U ) , we obtain ∥λraw ∥ ≤ 8 1+ϵJ,1 ·
contributes cW ∥(VP − VP∗ )/2∥F ≤ 2wP N sin θmax to dX SW
0 e
Lag,b F
1−ηψ,1
√
√
4(1+ϵJ,1 )
cov,raw
cov,raw
1 2
2
2wP npl N sin θmax = 1−ηψ,1 µLag . Under Xe = ue / 2, Du Q1,K [u, u] = 2 DX Q1,K [u, u],

yielding the factor 12 in 12 ∥λraw
Lag,b ∥F ≤

3.2

2(1+ϵJ,1 )
1−ηψ,1 µLag .

First-Principles Curved D4 Bochner–Weitzenböck, Sharp Wilson Hessian,
and Spectral Floors

+
For any finite positive root set Φ+ (Φ+
Z4 or ΦD4 ), define the forward covariant shift (Ts f )(x) :=
AdU(x,s) f (x + s), forward covariant difference ∇U0 ,s := Ts − I, its exact ℓ2 -adjoint (∇∗U0 ,s f )(x) =
P
∗
AdU(x−s,s)
f (x − s) − f (x), covariant Laplacian ⟨u, (−∆U0 )u⟩ := x,r,s ∥(∇U0 ,s u)(x, r)∥2F , covariant diP
vergence (d∗0,U0 u)(x) := − r∈Φ+ (∇∗U0 ,r u)(x, r), and square-curl (Dsq,U0 u)(x; r, s) := (∇U0 ,r u)(x, s) −
(∇U0 ,s u)(x, r) (r < s).

Theorem 3.2 (Exact curved D4 Bochner–Weitzenböck, sharp Wilson Hessian bound, and covariant
spectral floors). Let U0 be a small-field background on Z4 or D4 with θ(VP (U0 )) ≤ θmax < π/2.
(a) Exact discrete integration by parts and sharp Wilson Hessian bound: On any finite
torus Λ with arbitrary positive root set Φ+ ,
∥Dsq,U0 u∥22 + ∥d∗0,U0 u∥22 − ⟨u, (−∆U0 )u⟩ = 2

X

u(·, r), [∇U0 ,r , ∇∗U0 ,s ]u(·, s) .

(4)

r<s

Moreover, the Wilson Hessian HW,U0 obeys the sharp two-sided bound (for all N ≥ 2):
cos(θmax ) wP ∥d1,U0 u∥22 − µneg,0 ∥u∥22 ≤ ⟨u, HW,U0 u⟩ ≤ wP ∥d1,U0 u∥22 + µneg,0 ∥u∥22 ,

(5)

where µneg,0 := wP npl ∥Ampl ∥op sin θmax with Am the m × m skew-symmetric matrix (Am )ab =
√
√
√
4
4
sgn(b − a) (∥A4 ∥op = 1 + 2 =⇒ µZneg,0 = 6(1 + 2) sin θmax ; ∥A3 ∥op = 3 =⇒ µD
neg,0 =
√
12 6 sin θmax ). Consequently, for any Young parameter δY > 0 (we fix δY = 10−2 ),
⟨u, (−∆U0 )u⟩ ≤ cBW ⟨u, HU0 u⟩ + µBW ∥u∥22 ,
(6)
√
√

with (cBW , µBW ) = sec θmax , 6 sin θmax + 6(1 + 2) sec θmax sin θmax on Z4 and 5 2(1 +
√

δY ) sec θmax , 56θmax +40(1+δY−1 ) sin2 θmax +12 6 cBW sin θmax on D4 . Furthermore, HU0 ⪯ Λg I
√
√
√
4
4
with ΛZg = 16 + (12 + 6 2) sin θmax and ΛD
g = 44 2 + 12 6 sin θmax .
(b) Zero-cross-term Book Proof of covariant spectral floors:
The explicit fiber graphs
√
Gfib,1 (r) and Gfib,2 (r) obey λ2 (Gfib,1 ) = 2, λ2 (Gfib,2 ) = 2 − 2 on Z4 , and λ2 (Gfib,1 ) ≥ 217
100 ,
17
λ2 (Gfib,2 ) ≥ 25 uniformly over all 12 positive roots of D4 (certified via 24 exact scaled-integer
cov := ker dQcov · · · dQcov
LDLT factorizations at scale S = 296 , C05.json). For every u ∈ Vj,K
j,K
1,K
(j ∈ {1, 2}),
lap
lap
∥u∥22 ≤ Ctot,j
⟨u, (−∆U0 )u⟩ + εgeom,j ∥u∥22 =⇒ (1 − εtot,j )∥u∥22 ≤ Ctot,j
cBW ⟨u, HU0 u⟩,

(7)

lap
where εtot,j := εgeom,j + Ctot,j
µBW < 21 (explicit formulas in Appendix A), yielding bare floors
lap
bare
cov
flbare
j,cov := (1 − εtot,j )/(Ctot,j cBW ) > 0 and curved floors fl1,cov,K := fl1,cov − δkII,1 > 0, fl2,cov,K2 :=
cov
flbare
2,cov − δkII,1 > 0 (Table 2).

9


Proof. (a) Step 1 (Exact discrete integration by parts (4)): Expanding ∥Dsq,U0 u∥22 and ∥d∗0,U0 u∥22 gives
∥Dsq,U0 u∥22 =

XX

∥(∇s u)(x, r)∥2F − 2

x r̸=s

∥d∗0,U0 u∥22 =

X X

X

⟨∇r u(·, s), ∇s u(·, r)⟩,

r<s

∥(∇∗r u)(x, r)∥2F + 2

x r∈Φ+

X

⟨∇∗r u(·, r), ∇∗s u(·, s)⟩.

r<s

By orthogonality of AdU(x−r,r) and torus translation x 7→ x + r, the identity x ∥(∇∗r u)(x, r)∥2F =
P
P
2
2
x ∥(∇r u)(x, r)∥F holds identically, so the diagonal sums combine to
x,r,s ∥(∇s u)(x, r)∥F =
+
⟨u, (−∆U0 )u⟩ with zero orthogonality assumption on Φ . Passing adjoints in the cross terms,
P

⟨∇∗r u(·, r), ∇∗s u(·, s)⟩ = ⟨u(·, r), ∇r ∇∗s u(·, s)⟩,

⟨∇r u(·, s), ∇s u(·, r)⟩ = ⟨u(·, r), ∇∗s ∇r u(·, s)⟩,

yields (4) identically.
Step 2 (Exact commutator bound 56θmax on D4 , 6 sin θmax on Z4 ): Since ∇r = Tr − I and
∇∗s = Ts∗ − I, [∇r , ∇∗s ] = [Tr , Ts∗ ], and directly computing both compositions yields
∗
[∇r , ∇∗s ]f (x) = AdU(x−s,s)
U(x−s,r) AdWr,s (x) −I f (x + r − s),


∗
∗
where Wr,s (x) := U(x−s,r)
U(x−s,s) U(x,r) U(x+r−s,s)
is the closed parallelogram holonomy around (x−s →
x → x + r → x + r − s → x − s). If Wr,s (x) is tiled by kr,s elementary plaquettes/triangles, its
eigenphases obey |ϕa | ≤ kr,s θmax , so the eigenvalues ei(ϕa −ϕb ) of AdWr,s satisfy ∥ AdWr,s −I∥op =
2 sin(maxa,b |ϕa − ϕb |/2) ≤ min(2kr,s θmax , 2 sin(kr,s θmax )). By AM–GM,

2 ⟨u(x, r), [∇r , ∇∗s ]u(x, s)⟩ ≤ ∥ AdWr,s (x) −I∥op ∥u(x, r)∥2F + ∥u(x + r − s, s)∥2F .


Summing over x ∈ V and r < s: on Z4 , each direction belongs to 3 pairs with kr,s = 1 (2 sin θmax ),
giving 3 · 2 sin θmax = 6 sin θmax . On D4 , exhaustive verification (Lean thm18–thm22) shows that
+
every positive root r ∈ Φ+
D4 has exactly 8 neighbors s ∈ ΦD4 \ {r} with r · s = ±1 (a 2-triangle
diamond, kr,s = 2, bound 4θmax ) and exactly 3 orthogonal neighbors with r · s = 0 (a 4-triangle
pyramid, kr,s = 4, bound 8θmax ), giving (8 · 4 + 3 · 8)θmax ∥u∥22 = 56θmax ∥u∥22 —a 4× exact sharpening
over v1.
Step 3 (Exact 48-diamond and 18-four-pyramid curved
residual 40 sin2 θmax on D4 ): Extending

+
∗
u(x, −r) := − AdU(x−r,r)
u(x − r, r), partition the 12
2 = 66 pairs {r, s} ⊂ ΦD4 (r < s) into three
classes (Lean thm18–thm23):
• 16 pairs with r · s = −1 (d := r + s ∈ ΦD4 ): Setting F1 := u(x, r) + AdU(x,r) u(x + r, s) − u(x, d)
and F2 := u(x, s) + AdU(x,s) u(x + s, r) − u(x, d) gives Dsq,U0 u(x; r, s) = F1 − F2 identically with
zero residual.
• 32 pairs with r · s = +1 (d := r − s ∈ ΦD4 ): Setting F1 := u(x, s) + AdU(x,s) u(x + s, d) − u(x, r)
and F2 := u(x + s, d) + AdU(x+s,d) u(x + r, s) − u(x + s, r) cancels u(x + s, d) identically and yields
Dsq,U0 u(x; r, s) − (−F1 + AdU(x,s) F2 ) = AdU(x,r) (I − AdVT∗ )u(x + r, s),
1

∗
where VT1 = U(x,s) U(x+s,d) U(x,r)
is a single elementary triangle holonomy (∥I − AdVT∗ ∥2op ≤
1

4 sin2 θmax ). Exhaustive Lean verification (thm23) proves that in the lexicographic ordering
r < s, every positive root s ∈ Φ+
D4 has incoming +1-dot degree ≤ 4, contributing at most
4 · 4 sin2 θmax ∥u∥22 = 16 sin2 θmax ∥u∥22 .
• 18 orthogonal pairs with r · s = 0: Each has exactly 4 pyramid apexes a ∈ A(r, s) ⊂ ΦD4
(Lean thm19). For each apex a, combining the 4 triangular curls −T1 + T2 + AdU(x,a) (T3 − T4 )
cancels all apex links identically and leaves residual AdU(x,r) (I − AdVT∗ (a) )u(x + r, s) − AdU(x,s) (I −
1

AdVT∗ (a) )u(x + s, r), whose average over the 4 apexes has squared norm ≤ 2 · 4 sin2 θmax (∥u(x +
2

r, s)∥2F + ∥u(x + s, r)∥2F ). Since the orthogonal graph on Φ+
D4 is 3-regular (Lean thm21), summing
2
2
2
over all 18 pairs contributes ≤ 3 · 8 sin θmax ∥u∥2 = 24 sin θmax ∥u∥22 .
10


Total residual is (16 + 24) sin2 θmax ∥u∥22 = 40 sin2 θmax ∥u∥22 . Applying Young’s inequality (A + B)2 ≤
(1 + δY )A2 + (1 + δY−1 )B 2 together with the triangle-incidence weight 2 · 3 + 9 = 15 (Lean thm20)
yields ∥Dsq,U0 u∥22 ≤ 15(1 + δY )∥d1,U0 u∥22 + 40(1 + δY−1 ) sin2 θmax ∥u∥22 .
Step 4 (Exact sharp two-sided Wilson Hessian bound (5)): For an m-link plaquette/triangle
P = (e1 , . . . , em ) with background holonomy VP and parallel-transported
perturbations Xa ∈ su(N )
√
√
Pm
2
tX
/
2
tX
/
m
1
···e
VP twice at t = 0 yields
(X := a=1 Xa = (d1,U0 u)P ), differentiating VP (t) = e




1
d2
1 X
 X2 +
V
(t)
=
[Xa , Xb ] VP ,
P
dt2 t=0
2
2 1≤a<b≤m
so multiplying by 2wP and taking − Re tr(·) (using X 2 = −X ∗ X) gives
⟨u, HW,P u⟩ = wP Re tr(X ∗ X VP ) − wP

Re tr [Xa , Xb ]VP .

X


1≤a<b≤m

Since X ∗ X ⪰ 0 and cos θmax I ⪯ 12 (VP + VP∗ ) ⪯ I, the first term lies between wP cos θmax ∥X∥2F
and wP ∥X∥2F . For the commutator term, [Xa , Xb ] ∈ su(N ) is skew-Hermitian, so its trace against
1
1
∗
∗
2 (VP + VP ) vanishes identically, leaving S := 2 (VP − VP ) = iHS , where the Hermitian matrix HS
has eigenvalues sj = sin ϕj in [− sin θmax , sin θmax ]. Diagonalizing HS = diag(s1 , . . . , sN ) and setting
(Xa )jk = xa,jk (xa,kj = −xa,jk ) gives the exact identity
X

− Re tr


[Xa , Xb ] iHS =

a<b

N
m
X
1 X
(sj − sk )
(iAm )ab xa,jk xb,jk .
2 j,k=1
a,b=1

Because iAm is Hermitian with operator norm ∥Am ∥op and 12 |sj − sk | ≤ sin θmax , summing over
Pm
2 . Direct minimal-polynomial verification
(j, k) bounds the magnitude by ∥Am ∥√
op sin θmax
a=1 ∥Xa ∥√
F
(Lean thm24–thm25) gives ∥A3 ∥op = 3 and ∥A4 ∥op = 1 + 2. Summing over all plaquettes/triangles
(npl per link) proves (5). Combining Steps 1–4 yields (6), and bounding ∥d1,U0 u∥22 ≤ mpl npl ∥u∥22 ,
4
4
∥d∗0,U0 u∥22 ≤ 4|Φ+ |∥u∥22 (using (4) on Z4 ) proves ΛZg and ΛD
g (Lean thm26).
(b) For any step-j fiber EX,r and transported variables vℓ := AdP0 (X→ℓ) uℓ , graph Poincaré
P
gives ∥u∥2EX,r − ∥(Qfix,lin
u)X,r ∥2F ≤ λ2 (Gfib,j )−1 {ℓ,ℓ′ }∈E(Gfib,j ) ∥vℓ − vℓ′ ∥2F . Splitting each difference
j
into ∇U0 ,s u plus a closed-loop holonomy of area ≤ Afib,j and applying Young’s inequality (Lean
lap
fix,lin
thm32) gives ∥u∥22 − ∥Qfix,lin
u∥22 ≤ Cfib,j
⟨u, (−∆U0 )u⟩ + εfib,j ∥u∥22 . On ker dQcov
u =
1,K (U0 ), Q1
j
cov
2
−∆1,U0 u−δQ1,K u, where the tree-difference operator ∆1,U0 has exact tree matrix M (maxj ∥Mj ∥2 = 74
13
68
2
4 81
4
on Z4 , 23
16 on D4 ; ∥M ∥F = 2 on Z , 8 on D4 ; strip multiplicity 1; ∥M ∥op < 2 on Z and < 25
T
on D4 via exact LDL , Lean thm14–thm15, C02–C03). Factoring parallel transport along each
2-step line splits each tree difference into 2 covariant first differences plus a tube holonomy of
area ≤ Atube,1 (6 plaquettes on Z4 , 8 triangles on D4 ). At Step 2, the coarse plaquette angle
(1)
(1)
obeys θmax ≤ 4θmax + mpl R1 < 10−3 ≪ π (Lean thm34), enabling the composed step-2 bound in
Appendix A and substituting (6) into (7) yields flbare
j,cov > 0.
Lemma 3.3 (Two-step Banach Karcher contraction and Sylvester rectangular polar-factor gap).
(j)
(j−1)
Suppose at step j ∈ {1, 2} the 8 words Pb,p (U0 ) lie within geodesic radius R0 = r0,mult θmax of
(j)

Pb,1 (U0 ) with mean distance M0
(j)

(j)

(j)

(j)

(j−1)

(j)

(j)

= m0,mult θmax , and R1 > M0
(j)

(j)

(j)

(j)

(j)

(j)

satisfies eR0 +R1 < 2, rK :=

(j)

− ln(2−eR0 +R1 ), M0 +(rK −R0 −R1 ) ≤ R1 , 2rK < π, and ηLip,j := ηψ,j +(1+ηψ,j )ηϕ,j < 12
(j)

z2

(j)
1 −1
(j)
2R1

2R

(with zj = 2rK , ηJ,j = 12(1−(zjj /2π)2 ) , ηψ,j = 12 zj + ηJ,j , ηϕ,j = e

− 1). Then (3) has a unique

(j)

cov,lin
solution V0,b with dist(V0,b , Pb,1 ) ≤ R1 , ∥Jb − I∥op ≤ ηJ,j , ∥dQcov
∥op ≤ δQj,op := δQj Qub,j
j,K − Qj
−1/2

(j−1)

cov := G
(with Qub,j := 1 + 2∥M ∥op + 4∥M ∥F r0,mult θmax ), and the polar coisometries Uj,K
j
cov
cov
cov
cov
satisfy ∥U2,K U1,K − U2 U1 ∥op ≤ δU,12 := δU,1 + δU,2 , where

δU,j :=

Qub,j + (1 + δQj )Qub,j
+
2
σmin,j
2σmin,j
1

11

!

δQj,op .

dQcov
j,K


(a) Certified D4 Fiber-Graph Fiedler Gaps (All 12 Roots)

100

(b) Doubly-Curved Spectral Floors & Polar Perturbation
ℤ 4 (Rows 1--5)

Spectral bound (log scale)

Fiedler eigenvalue λ2

2.5
2.0
λ2(Gfib, 1(r)) (16 sites)

1.5

Exact LDL T floor 217/100
λ2(Gfib, 2(r)) (256 sites)
Exact LDL T floor 17/25

1.0
0.5
0.0

D4 (Rows 6--8)

10−1

10−2

10−3

fl1, cov, K (step 1 floor)

fl2, cov, K2 (step 2 floor)

1

2

3

4

5

6

7

8

9

Positive D4 root index j ∈ {1, … , 12}

10

11

10−4

12

δU, 12 (polar gap)

1

2

3

4

5

Certified regime row

6

7

8

Figure 2: Certified spectral invariants of Pillar 2: (a) Fiedler gaps λ2 (Gfib,1 (r)) > 2.17 (16-site) and
λ2 (Gfib,2 (r)) > 0.68 (256-site) across all 12 positive D4 roots (C05.json); (b) doubly-curved spectral
floors fl1,cov,K , fl2,cov,K2 , and two-step polar perturbation δU,12 across all 8 regimes (Table 2).
Proof. Existence, uniqueness, and the Jacobian/linearization bounds follow from the Banach con(j)
traction principle for Φ(ξ) = ξ − Fb (U0 , Pb,1 eξ ) on ∥ξ∥op ≤ R1 using ∥ ln(eA eB )∥op ≤ − ln(2 −
e∥A∥+∥B∥ ) and |z/(1 − e−z ) − 1| ≤ |z|/2 + |z|2 /(12(1 − |z|2 /4π 2 )). For A, B ∈ Cm×n (m ≤ n) with
−1/2
−1/2
σmin (A), σmin (B) ≥ σ > 0, GA := AA∗ , GB := BB ∗ , UA := GA A, UB := GB B, the Hermitian
1/2
1/2
1/2
1/2
difference X := GA − GB solves the Sylvester equation GA X + XGB = GA − GB = (A − B)A∗ +
B(A − B)∗ . Testing against a unit top eigenvector of X gives 2σ∥X∥op ≤ (∥A∥op + ∥B∥op )∥A − B∥op ,
−1/2
−1/2
and substituting into UA − UB = GA (A − B) − GA XUB (∥UB ∥op = 1) proves δU,j and δU,12 .

3.3

Mercator–Stirling Multi-Exponential Derivative Bounds (Zero Stray
Factors)

√
N

cov ). Let U = eX0 ∈ SU(N )
Theorem 3.4 (Mercator–Stirling multi-exponential bounds and exact δkII,1
0
satisfy ∥X0 ∥op ≤ r < 1 (so ∥A0 ∥op ≤ r for A0 := U0 − I), let A1 , . . . , AK , C ∈ su(N ), and set
P
tA1 · · · etAK U e−sC and f (t, s) := ln M (t, s).
SF := K
0
a=1 ∥Aa ∥F , WF := ∥C∥F . Define M (t, s) := e
Then:

(a) Multinomial product-derivative bound (mixed √
op–Frobenius): For all integers k, ℓ ≥ 0
with k + ℓ ≥ 1, ∥∂tk ∂sℓ M (0, 0)∥F ≤ SFk WFℓ (with zero N factors).
(b) Exact Mercator–Stirling bounds (n = 2, 3, 4) with Böttcher–Wenzel refinement: For
all n ≥ 1,


∂tn f (0, 0) F ≤ 

n
X
(j − 1)! S(n, j)

j=1

(1 − r)j

 Sn ,
F

(8)

where S(n, j) are the Stirling numbers of the second kind (Lean thm27), giving cexact
(r) =
3
−1 + 7(1 − r)−2 + 12(1 − r)−3 + 6(1 − r)−4 .
(1 − r)−1 + 3(1 − r)−2 + 2(1 − r)−3 and cexact
(r)
=
(1
−
r)
4
Moreover, separating the√k = 1, 2 Mercator terms around U0 = I + A0 and applying Böttcher–
Wenzel [5] (∥[A, B]∥F ≤ 2∥A∥F ∥B∥F ) yields
1 X
∥ftt (0, 0)∥F ≤ √
2∥Aa ∥F ∥Ab ∥F + c̃2 (r) r SF2 ≤ c2,eff (r)SF2 ,
2 a<b
2

∥fts (0, 0)∥F ≤ c2,eff (r)SF WF ,
(9)

where c̃2 (r) := 5−4r+r
and c2,eff (r) := √12 + c̃2 (r) r (Lean thm28–thm29).
(1−r)2
(c) Exact per-link word weights and second-fundamental-form shift: Defining Wmax :=
P
P
(−1)
maxe∈E 18 b,p:e∈word(b,p) Kb,p and Wmax := maxe∈E 18 b,p:e∈word(b,p) (Kb,p − 1), exact arithmetic
12


(−1)

73 237
87
4
gives (Wmax , Wmax ) = ( 53
4 , 8 ) on Z and ( 2 , 8 ) on D4 (Lean thm16, C02–C03). Hence for
cov
all u ∈ V1,K ,
cov,raw
cov
2
2 cov,raw
∥u∥22 ,
(U0 )[u, u]⟩ ≤ δkII,1
⟨λraw
(U0 )[u, u]⟩ = 12 ⟨λraw
Lag , DX Q1,K
Lag , Du Q1,K
cov
δkII,1
:=

2(1 + ϵJ,1 )
(1 − ϵJ,1 )(1 − ηψ,1 )

(−1)
Wmax

√

2

(10)
!

+ c̃2 (rK,1 )rK,1 Wmax µLag .

mK
ℓ
1
Proof. (a) In the multinomial expansion of ∂tk ∂sℓ M (0, 0), every term is a product Am
1 · · · AK U0 (−C)
with m1 + · · · + mK = k and k + ℓ ≥ 1. Every factor with exponent ma = 0 equals the identity
IN , which drops identically out of the matrix product rather than being bounded in Frobenius
norm. Because k + ℓ ≥ 1, at least one non-identity factor B1 , . . . , Bp ∈ {A1 , . . . , AK , −C} (p =
k + ℓ ≥ 1) remains. Applying unitary invariance ∥Y U0 ∥F = ∥U0 Y ∥F = ∥Y ∥F , mixed operator–
Frobenius submultiplicativity ∥XY ∥F ≤ ∥X∥op ∥Y ∥F , and ∥Bi ∥op ≤ ∥B
√i ∥F gives ∥B1 · · · Bp ∥F ≤
Q
∥B1 ∥op · · · ∥Bp−1 ∥op ∥Bp ∥F ≤ pi=1 ∥Bi ∥F , summing to SFk WFℓ with zero N factors.
k−1

∞ (−1)
(b) Expanding f (t, 0) =
(M (t, 0) − I)k and distributing n derivatives over
k=1
k
j ∈ {1, . . . , min(n, k)} distinct factors leaves k − j undifferentiated factors A0 = U0 − I (bounded
in operator norm ∥A0 ∥op ≤ r via ∥A0 Y ∥F ≤ ∥A0 ∥op ∥Y ∥F ), yielding j!k kj S(n, j)rk−j SFn =

P

k−j S n ; summing over k ≥ j proves (8). For n = 2, M ′′ (0) − M ′ (0)2 =
(j − 1)! k−1
F
j−1 S(n, j)r
P
( a<b [Aa , Ab ])U0 − W ′ (0)A0 W ′ (0)U0 and Mts − 12 (Mt Ms + Ms Mt ) = 12 [C, W ′ ] + 12 (W ′ A20 C +
A0 CW ′ + CW ′ A0 + A0 CW ′ A0 ); applying [5] to the commutator and summing the k ≥ 2, j = 1
and k ≥ 3, j = 2 remainders yields (4 − 4r + r2 )/(1 − r)2 ≤ (4 − 3r − r2 + r3 )/(1 − r)2 ≤ c̃2 (r) for
all r ∈ [0, 1) (Lean thm28–thm29). (c) Follows by AM–GM (Lean thm30), Cauchy–Schwarz (Lean
thm31), and Proposition 3.1(c).


3.4

Equilibrated Saddle-Point Bounds and Bounded-Overlap Schur-Test Combes–
Thomas Decay

Let H := HU0 ,II satisfy H|ker Q ⪰ fl1 I (fl1 := fl1,cov,K > 0), ∥H∥op ≤ ΛH , and H ⪰ −µneg I on ℓ2 (E).
For α > 0, define the equilibrated Kuhn–Tucker saddle-point operator [6]
!

MKT (α) :=

!

H αQ∗
,
αQ
0

−1

MKT (α)

=

Ccov,K α−1 Acov
.
α−1 A∗cov −α−2 S

(11)

Lemma 3.5 (Bounded-Overlap Schur-Test Conjugation Lemma). Let T = α∈A Tα be a finite sum
of bounded operators on ℓ2 (E; su(N )), where each Tα = PSα Tα PSα is supported on Sα ⊂ E. Let
ψ : E → R be any real weight function satisfying maxe,e′ ∈Sα |ψ(e) − ψ(e′ )| ≤ sα for every α ∈ A, and
let D := diag(eγψ(e) ) (γ > 0). Then
P

∥DT D−1 − T ∥op ≤ 2 max
e∈E

X

(esα γ − 1)∥Tα ∥op .

α:e∈Sα

Proof. For each α, set mα := mine∈Sα ψ(e) and Dα := e−γmα D|Sα . Since 0 ≤ ψ(e) − mα ≤ sα on Sα ,
∥Dα − I∥op ≤ esα γ − 1, ∥Dα−1 − I∥op ≤ 1 − e−sα γ ≤ esα γ − 1 (Lean thm40), and ∥Dα−1 ∥op ≤ 1. Writing
∆Tα := DTα D−1 − Tα = (Dα − I)Tα Dα−1 + Tα (Dα−1 − I) gives ∥∆Tα ∥op ≤ 2(esα γ − 1)∥Tα ∥op =: wα .
For arbitrary u, v ∈ ℓ2 (E; su(N )), weighted Cauchy–Schwarz (Lean thm39) yields
|⟨u, (DT D−1 − T )v⟩| ≤

X

wα ∥PSα u∥2 ∥PSα v∥2 ≤

X

α


≤ max
e∈E

α

X

wα ∥PSα u∥22

1/2 X

wα ∥PSα v∥22

1/2

α


wα ∥u∥2 ∥v∥2 .

α:e∈Sα

Theorem 3.6 (Energy-orthogonality saddle-point norm and continuous-weight Combes–Thomas
decay). Set λG := λG,1 > 0 and sf := 1 + µneg /fl1 .
13


2
2
(a) Variational energy-orthogonality block bounds: ∥Ccov,K ∥op ≤ fl−1
1 , ∥Acov ∥op ≤ LA :=
−1
2
λ−1
f /fl1 ), ∥S∥op ≤ BS := max(ΛH /λG , µneg LA ), and ∥MKT (α) ∥op ≤
G (1 + (ΛH + µneg )sq
22
BKT (α) := b11 +b
+
2
thm38).

2
22 2
( b11 −b
) + b212 (b11 = fl−1
1 , b12 = LA /α, b22 = BS /α ; Lean thm37–
2

(b) Continuous-coordinate axis-by-axis ℓ∞ Combes–Thomas decay: For each coordinate
axis k ∈ {0, 1, 2, 3} and reference block root Y , define the continuous half-block periodic weight
ψk,Y (x) := 12 min(|(x − Y )k mod 2L|, 2L − |(x − Y )k mod 2L|) on fine links e = (x, r) and
ψk,Y (X, r) := ψk,Y (X + r) on coarse links b = (X, r). Every plaquette/triangle has ψk,Y diameter ≤ 12 , every site star has diameter ≤ 1, and every coarse-link support supp(b) has
max diameter sstep = 1 on Z4 and sstep = 2 on D4 (verified exhaustively
in test_44). With
√
cov + 6(1 + 2) sin θ
4
local weight WKT (α) := 2WH + α∥Q∥op (WH = 40 + 2δkII,1
max on Z ; WH =
√
√
cov + 12 6 sin θ
44 2 + 2δkII,1
max on D4 ) and decay rate
1
ln 1 +
γKT :=
sstep
2BKT (α)WKT (α)
1


> 0,

the α-invariant fluctuation covariance obeys the off-diagonal decay estimate ∥(Ccov,K )X,Y ∥op ≤
2BKT (α)erblk γKT e−γKT ∥(X−Y )/2∥∞ (with rblk = 21 on Z4 and 32 on D4 ), and hence
∥Ccov,K ∥ℓ1 →ℓ∞ ≤ 2BKT (α)erblk γKT σ4,∞ (γKT ),
σ4,∞ (γ) := 1 +

64q(1 + 4q + q 2 )
(1 − q)4

+

(12)

16q
(1 − q)2

(q := e−γ ).

Proof. (a) Write u = Acov h = u0 +v with u0 := Q∗ G−1 h ∈ (ker Q)⊥ (∥u0 ∥22 ≤ λ−1
∥h∥22 ) and v ∈ ker Q
Gq

(v ⊥ u0 ). Setting H0 := H + µneg I ⪰ 0, ⟨v, Hv⟩ = −⟨v, H0 u0 ⟩ ≤

q

sf ⟨v, Hv⟩ (ΛH + µneg )∥u0 ∥22 ,

2
2
whence ∥v∥22 ≤ fl−1
1 (ΛH + µneg )sf ∥u0 ∥2 , giving LA . For S, ⟨h, Sh⟩ = ⟨u, Hu⟩ = ⟨u0 , Hu0 ⟩ − ⟨v, Hv⟩ ∈
P
P
H
[−µneg L2A ∥h∥22 , ΛλG
∥h∥22 ]. (b) Apply Lemma 3.5 to HW + Hgf = P HP + x Hx : each link
belongs to npl plaquettes/triangles (norm ≤ wP (mpl + ∥Ampl ∥op sin θmax )) and 2 site stars (norm
≤ csc zlat ), yielding ∥D(HW + Hgf )D−1 − (HW + Hgf )∥op ≤ 2(esstep γ − 1)WH,base . For the secondfundamental-form shift KII and the off-diagonal block αQ, exhaustive verification (test_44) shows
that |ψk,Y (e) − ψk,Y (e′ )| ≤ diamψ (supp(b)) = sstep for all e, e′ ∈ supp(b) and |ψk,Y (b) − ψk,Y (e)| ≤
sQ ≤ sstep (sQ = 12 ≤ 1 = sstep on Z4 ; sQ = 32 ≤ 2 = sstep on D4 ). For any bounded operator T
vanishing whenever |ψk,Y (i) − ψk,Y (j)| > sstep and any unit vectors u, v, g(z) := ⟨u, ezψk,Y T e−zψk,Y v⟩
is an entire function of exponential type ≤ sstep satisfying |g(it)| ≤ ∥T ∥op on iR (by unitarity of
eitψk,Y ); Bernstein’s inequality for exponential-type functions yields |g (n) (0)| ≤ snstep ∥T ∥op for all
n ≥ 1, so summing the Taylor series at z = γ > 0 gives ∥DT D−1 − T ∥op ≤ (esstep γ − 1)∥T ∥op .
cov ≤ 4δk cov ) and T = αQ yields ∥DM
−1 −
Applying this to T = KII (∥KII ∥op ≤ δkII,1
KT (α)D
II,1
MKT (α)∥op ≤ (esstep γ − 1)WKT (α) = (2BKT (α))−1 at γ = γKT . The Combes–Thomas Neumann
′
series [9] bounds ∥(Ccov,K )e,e′ ∥op ≤ 2BKT (α)e−γKT maxk |ψk,Y (e)−ψk,Y (e )| ; converting fine coordinates
x1 = X + v1 , x2 = Y + v2 (vi ∈ B(0)) to block distance ∥(X − Y )/2∥∞ introduces the exact prefactor
erblk γKT (max |v1 − v2 |/2 = 12 on Z4 , 32 on D4 ). Summing over Z4 using (2m + 1)4 − (2m − 1)4 =
64m3 + 16m (Lean thm35–thm36) yields (12).

4

Pillar 3: Constrained Minimizer, First-Principles One-Loop
Determinant, Local ι Parametrization, and Zero-Gap Kotecký–
Preiss FRD

4.1

Existence, Uniqueness, and Real-Analyticity of U ∗ (V ) and One-Loop Constants

Because SW (U ) is gauge-invariant while Qcov
1,K (U ) = V fixes coarse gauge transformations at block
cov
roots X, the fiber {U : Q1,K (U ) = V } retains the intra-block gauge symmetry Gint (15 non14


Table 2: Certified doubly-curved gauge-covariant Karcher blocking invariants (Propositions 3.1–3.6
and Theorem 4.1) across all 8 regimes (C07.json, C08.json; αKT = 5 on Z4 , αKT = 10 on D4 ).
cov
Row Regime (Λ, G, θmax ) λG,1 (lb) ΛG,1 (ub) δU,12 (ub) fl1,cov,K (lb) fl2,cov,K2 (lb) ρIFT,∞ (lb) Ccurv,ℓ
1 (ub)

1
2
3
4
5
6
7
8

Z4 , SU(2), 10−6
Z4 , SU(3), 10−6
Z4 , SU(2), 2×10−6
Z4 , SU(3), 2×10−6
Z4 , SU(3), 3×10−6
D4 , SU(2), 10−8
D4 , SU(3), 10−8
D4 , SU(3), 2×10−8

0.49993
0.49993
0.49986
0.49986
0.49979
0.49999
0.49999
0.49999

25.01
25.01
25.01
25.01
25.01
41.48
41.48
41.48

0.01048
0.01048
0.02102
0.02102
0.03161
0.00030
0.00030
0.00059

0.246982
0.246864
0.246438
0.246204
0.245543
0.041518
0.041509
0.041460

0.005155
0.005038
0.004563
0.004328
0.003586
0.000517
0.000508
0.000458

2.30×10−46
2.30×10−46
2.28×10−46
2.27×10−46
2.25×10−46
3.56×10−57
3.56×10−57
3.55×10−57

6.80×1026
6.81×1026
6.86×1026
6.88×1026
6.95×1026
3.40×1033
3.40×1033
3.42×1033

constant modes per block). Imposing the intra-block zero-mean Landau gauge Hgh := {ϕ :
P
x∈B(X) AdTX (U0 ;X→x) ϕ(x) = 0 ∀X} yields the strictly positive-definite gauge-fixed functional
gf
eff (U ) + 1 c ∥d∗
2
SW
(U ) := SW
2 sc 0,U0 u∥2 on ker Q.

Theorem 4.1 (Volume-uniform ℓ∞ existence, local uniqueness, and real-analyticity of U ∗ (V )). Let
gf
(U0 , λ0 ) be a small-field constrained critical point of SW
for V0 = Qcov
1,K (U0 ) (in particular, the trivial
flat gauge (I, 0) for V0 = I) satisfying Proposition 3.1 and Theorem 3.2. Equip X := ℓ∞ (E; su(N )) ×
ℓ∞ (E1 ; su(N ))√with the volume-uniform
product norm ∥(u, λ)∥∞ := max(∥u∥∞ , ∥λ∥∞ ), parameterize
√
√
u/
η/(2
norm (0) =
2
2)
U (u) = U0 e
and V (η) = V0 e
, set Qnorm (u) := 2 2 ln(V0∗ Qcov
1,K (U (u))) (so du Q
√
1
2 2 · √12 dX Qcov,raw
(U0 ) = 2dX Qcov,raw
(U0 ) = Q identically, and λ0 = 2√
λraw obeys ∥λ0 ∥∞ ≤
1,K
1,K
2 Lag
λ0,ub :=

λraw,ub
√ ), and define the consistently normalized real-analytic Kuhn–Tucker map
2 2

F(u, λ; η) :=

∗ !

gf
Qnorm (u) λ
du SW
√(U (u)) +∗ ducov

2 2 ln V (η) Q1,K (U (u))

= 0.

Then, uniformly in torus size L:
(a) Exact normalization and volume-uniform ℓ∞ resolvent: D(u,λ) F(0, λ0 ; 0) = MKT (1)
identically, F(0, λ0 ; η) = (0, −η) identically (so ∥F(0, λ0 ; η)∥∞ = ∥η∥∞ ), and Theorem 3.6(b) at
α = 1 gives the volume-uniform inverse norm bound
∥MKT (1)−1 ∥ℓ∞ →ℓ∞ ≤ BKT,∞ :=

nown + dblk 2BKT (1)erblk γKT (1) σ4,∞ (γKT (1)).

p

max := 10−5 :
(b) First-principles Lipschitz and η-shift bounds on ∥z − z0 ∥∞ , ∥η∥∞ ≤ rball
max
√
2Su rball
ball := r
max
With Su := Kmax / 2, expanded Karcher radius rK
K,1 + Su rball + ξball (ξball := 1−ηψ,1 ),
ball

ball ball at r ball := erK − 1, and ω ball := (1 − η ball )−1 , implicit
Mercator–Stirling constants cball
1 , c2 , c3
eff
ψ
ψ
differentiation of the Karcher equation yields Cv,1 := ωψball cball
, Suv := Su + Cv,1 , Cv,2 :=
1 Su√
2
ball ball 3
ball
∞
ωψball cball
2 Suv , Cv,3 := ωψ (c3 Suv + 3c2 Suv Cv,2 ), and LQ,m := 2 2Cv,m (m = 2, 3). Together
√
wP npl m2pl
√
with the exact Duhamel–Cauchy–Schwarz third-variation bound LW,3 :=
(48
2 ≈ 67.883
2
4
on Z ; 108
√ on D4 , independent of N and U ), we have ∥Dz F(z0 ; η)−MKT (1)∥ℓ∞ →ℓ∞ ≤ Cη,J ∥η∥∞
(Cη,J := 2Cv,1 ) and

∥Dz F(z1 ; η) − Dz F(z2 ; η)∥ℓ∞ →ℓ∞ ≤ LIFT,∞ ∥z1 − z2 ∥∞ ,
∞
LIFT,∞ := max L∞
F1 , L F2 ,


√ log
max
∞
∞
∞
where L∞
F1 := LW,3 + mrow,max (λ0,ub + rball )LQ,3 + 2mrow,max LQ,2 and LF2 := 2 2(c1 Cv,2 +
1
max
( √
+Cv,1 )rball

2
2 2
clog
2 Cv,1 ) (evaluated at rlog := − ln(2 − e

)).

(c) Volume-uniform contraction radius: For every coarse perturbation satisfying
max
1
rball
∥η∥∞ < ρIFT,∞ := min
,
, rmax ,
2BKT,∞ (Cη,J + 2BKT,∞ LIFT,∞ ) 2BKT,∞ ball

!

15


the modified Newton–Kantorovich map Nη (z) := z − MKT (1)−1 F(z; η) is a 12 -contraction on the
closed ball B ∞ (z0 , 2BKT,∞ ∥η∥∞ ), yielding a unique real-analytic constrained minimizer V 7→
(U ∗ (V ), λ∗ (V )) (a strict local minimum since HU0 ,II |ker Q ⪰ fl1,cov,K I > 0) with DV U ∗ (V0 ) = Acov
cov
2
and exact first-principles second-derivative curvature bound ∥DV2 U ∗ (V0 )[δη, δη]∥1 ≤ Ccurv,ℓ
1 ∥δη∥2 ,
where
h
i
√
cov
∞
∞  2
Ccurv,ℓ
LW,3 + mrow,max (λ0,ub L∞
+
L
)
L
+
2
m
L
B
L
1 := BKT,∞
row,max Q,2 S A .
Q,3
Q,2
A

Across all 8 regimes (Table 2, C08.json), ρIFT,∞ ≥ 2.25 × 10−46 (Z4 ) and ≥ 3.55 × 10−57 (D4 ),
cov ρ̃ by > 45 orders of magnitude (test_62).
strictly containing the Pillar 3 coupling disk gfull,K
0
√
Proof. (a) At (u, λ, η) = (0, λ0 , 0), V0∗ Qcov
(U (u)) = ev(u) with Qnorm (u) = 2 2 v(u), so ∂u F2 (0; 0) =
1,K
√
2 2 · √12 dX Qcov,raw
(U0 ) = 2dX Qcov,raw
(U0 ) = Q and Dz F(z0 ; 0) = MKT (1) identically; simi1,K
1,K
√
gf
gf
1
1
norm
∗
larly du SW + (du Q
) λ0 = √2 (dX SW + (dX Qcov,raw
)∗ (2 2λ0 )) = 0 gives λ0 = 2√
λraw
Lag , hence
1,K
2 √
√
√
−η/(2 2) , so F (0, λ ; η) = 2 2 ln(e−η/(2 2) ) = −η
∥λ0 ∥∞ ≤ λ0,ub . At u = 0, V (η)∗ Qcov
2
0
1,K (U0 ) = e
identically. Since both fine sites X + v (v ∈ B(0)) and coarse link anchors X + r (r ∈ Φ+ ) lie inside
the same coordinate box ([0, 1]4 on Z4 , [−1, 2]4 on D4 ), Theorem 3.6(b) at α = 1 bounds every
rblk γKT (1) e−γKT (1)∥(X−Y )/2∥∞ . Each block Y contains n
block (MKT (1)−1 )X,Y by
own + dblk
√ 2BKT (1)e
components (∥wY ∥2 ≤ nown + dblk ∥w∥∞ ), so summing over Y yields ∥MKT (1)−1 ∥ℓ∞ →ℓ∞ ≤ BKT,∞
uniformly in L.
(b) Exact Duhamel–Cauchy–Schwarz P
third variation LW,3 : For any A, B1 , . . . , Bk ∈ su(N ), the
R
P
A+ ti Bi
Duhamel simplex integral ∂t1 · · · ∂tk |0 e
= σ∈Sk ∆k es1 A Bσ(1) · · · Bσ(k) e(1−sk )A ds together
P

with ∥eτ A ∥op = 1 gives ∥∂t1 · · · ∂tk |0 eA+ ti Bi ∥F ≤ ki=1 ∥Bi ∥F uniformly in A. Differentiating
SW,P (U (u)) = 2wP Re tr(I − VP (u)) along w1 supported on a single link e (∥w1,e ∥F = 1) and
arbitrary ∥w2 ∥∞ , ∥w3 ∥∞ ≤ 1 hits the link-e factor once and the mpl factors in m2pl ways. In
every resulting trace Re tr(U1 B1 U2 B2 U3 B3 ) (Uj ∈ SU(N )), Hilbert–Schmidt
Cauchy–Schwarz gives
√
−3/2
| tr((U1 B1 U2 )(B2 U3 B3 ))| ≤ ∥B1 ∥F ∥B2 ∥F ∥B3 ∥F ≤ 2
with zero N factor; summing over npl
plaquettes/triangles containing e gives 2wP npl m2pl 2−3/2 = LW,3 (tested on SU(2)/SU(3) including
flat-background Pauli directions in test_61). Because 12 csc ∥d∗0,U0 u∥22 is purely quadratic in u, its
third variation vanishes identically.
max , each word shifts by ≤ S r max ,
Karcher implicit derivatives, (u, λ) blocks, and F2 : On ∥u∥∞ ≤ rball
u ball
1
ball
ball
max
ball
and exact verification confirms ηψ < 2 and c1 Su rball + ηψ ξball ≤ ξball , confining v(u) to ∥v∥op ≤
P
∗ P (U (u))) = 0
ξball . Applying Faà di Bruno and Theorem 3.4(b) to Fb (u, v(u)) = 18 8p=1 ln(e−v(u) V0,b
b,p
√
′
′′
′′′
m
norm
∞
yields ∥v ∥∞ ≤ Cv,1 , ∥v ∥∞ ≤ Cv,2 , and ∥v ∥∞ ≤ Cv,3 , hence ∥D Q
∥∞ ≤ LQ,m = 2 2Cv,m .
max , summing the
Since each link e enters at most mrow,max coarse links and ∥λ∥∞ ≤ λ0,ub + rball
(u, u), (u, λ), and (λ, u) variations of F1 proves ∥Dz F1 (z1 ) − Dz F1 (z2 )∥ℓ∞ →ℓ∞ ≤ L∞
∥z1 − z2 ∥∞ . For
√
√
√ logF1
−η/(2
2
2
2)
v(u)
F2 (u; η) = 2 2 ln(e
), Faà di Bruno at rlog yields ∥Du F2 ∥∞ ≤ 2 2(c1 Cv,2 + clog
e
2 Cv,1 ) =
Q

√

ad(−η/(2 2))
√
L∞
F2 , while at u = 0, Du F2 (0; η) − Q = ( 1−e− ad(−η/(2 2)) − I)Q obeys ∥Dz F(z0 ; η) − MKT (1)∥ℓ∞ →ℓ∞ ≤
√
√
√
1
2Cv,1 ∥η∥∞ via |z/(1−e−z )−1| ≤ |z| (|z| ≤ 1) and ∥ ad(−ηb /(2 2))∥op ≤ 12 ∥η∥∞
2 ∥η∥∞ ·2 2Cv,1 =
(Böttcher–Wenzel).
max . On B (z , r), ∥D N (z)∥ ∞
(c) For ∥η∥∞ < ρIFT,∞ , set r := 2BKT,∞ ∥η∥∞ ≤ rball
∞ 0
z η
ℓ →ℓ∞ ≤
1
1
BKT,∞ (Cη,J ∥η∥∞ + LIFT,∞ r) ≤ 2 , and ∥Nη (z0 ) − z0 ∥∞ ≤ BKT,∞ ∥η∥∞ = 2 r, so Nη maps
B ∞ (z0 , r) into itself with contraction factor ≤ 12 . Banach’s fixed-point theorem yields a unique
real-analytic branch z(η) = (u(η), λ(η)). Differentiating F(z(η); η) = 0 once at η = 0 gives
z ′ [δη] = (Acov δη, −Sδη) =: (u1 , λ1 ) (∥u1 ∥2 ≤ LA ∥δη∥2 , ∥λ1 ∥2 ≤ BS ∥δη∥2 ). Differentiating twice
at η = 0 yields MKT (1)z ′′ [δη, δη] = −Dz2 F(z0 ; 0)[z ′ [δη], z ′ [δη]] identically, because Dη2 F(z0 ; 0) ≡ 0
1
2 F (0; 0)[u , δη] = − √
(F2 (0; η) = −η is linear in η) and the symmetric cross-term 2Du,η
[δη, Qu1 ] =
2
1
2 2
1
− 2√
[δη, δη] ≡ 0 vanishes by Lie-bracket antisymmetry. Testing R := Dz2 F(z0 ; 0)[(u1 , λ1 ), (u1 , λ1 )]
2
P
against any ∥w∥∞ ≤ 1 using part (b) and b∈E1 ∥u1 ∥2ℓ2 (supp(b)) ≤ mrow,max ∥u1 ∥22 gives ∥R∥1 ≤


√
∞
2
∞
2
(LW,3 + mrow,max (λ0,ub L∞
Since MKT (1)−1 is
Q,3 + LQ,2 ))LA + 2 mrow,max LQ,2 BS LA ∥δη∥2 .

16


self-adjoint, ∥MKT (1)−1 ∥ℓ1 →ℓ1 = ∥MKT (1)−1 ∥ℓ∞ →ℓ∞ ≤ BKT,∞ , proving ∥DV2 U ∗ (V0 )[δη, δη]∥1 ≤
cov
2
Ccurv,ℓ
1 ∥δη∥2 .
Proposition 4.2 (First-principles covariant one-loop determinant Hessian and gradient bounds).
Consider the one-loop effective potential
W1−loop (U ) :=


1
1
gh
cov −ln det(−∆
ln det HU,II |V1,K
U )+ln | det JK (U )|+ ln det Gcov,K (U )+ln JHaar (U ),
2
2

where −∆gh
:= PHgh (−csc ∆sc
U )PHgh acts on the intra-block zero-mean ghost space Hgh (15
U
modes/block). Every structural constant follows directly from the lattice geometry (Appendix A,
C09.json):
(a) Ghost floor and norm: Dropping inter-block scalar edges leaves a block-diagonal sum of
T
16-site block Laplacians (λ2 (Q4 ) = 2 on Z4 ; λ2 (vor16 ) ≥ 37
10 via exact LDL on D4 , C05.json),
each with fundamental cycle area Ablk = 4 (C02–C03). Transporting along TX (U0 ) yields
√
csc λ2 (B(0))
(B(0))
λgh
− csc dmax
(2Ablk θmax )2 > 0 and Λgh = 2csc zlat (16 on Z4 , 8 2 on D4 ).
sc =
1+δY
δY
(b) First-principles derivative and support-rank constants: Each block owns dblk coarse links
(4 on Z4 , 12 on D4 ) and nown = 16dblk fine links (64 / 192). Perturbing a single fine link e affects
at most npl plaquettes/triangles, 2 site stars, and mrow,max coarse-link rows (7 on Z4 , 24 on D4 ,
C02–C03), giving exact link-space support ranks rsc = 16 and rg = npl mpl + 2zlat + 32mrow,max
together with first/second Hessian variation bounds α1 = (2wP npl mpl + 2csc zlat )2 and α2 =
4(wP npl m2pl + csc zlat ).
1
(c) Exact Haar Casimir contribution (+ 12
): For any X ∈ su(N ) with eigenphases iϕk
P
PN
P
2
( k ϕk = 0), tr(ad(X) ) = − j,k=1 (ϕj − ϕk )2 = −2N j ϕ2j = −2N ∥X∥2F (Lean thm42), so

√

N
d2
sinh(ad(tẊ/ 2)/2)
1
√
ln det
= + tr ad(Ẋ)2 = − ∥Ẋ∥2F .
2
dt t=0
24
12
ad(tẊ/ 2)/2
2

d
−1 M ′′ − (M −1 M ′ )2 ) (with zero heuristic
Inserting Theorem 3.4(b) directly into dt
2 ln det M (t) = tr(M
√
2
cov
cancellation) yields ∥DU W1−loop (U0 )∥op ≤ N C1−loop,K and ∥DU W1−loop (U0 )∥∞ ≤ N dG Gcov
1−loop,∞ ,
cov
hence the one-loop coupling threshold g1−loop,K
:=

q

cov
fl2,cov,K2 /(4N C1−loop,K
L2A ).

Proof. This
follows from the exact rank bounds rsc and rg via the trace inequality | tr(M −1 M ′ )| ≤
p
cov , M cov , κcov , and κcov , and
∥M −1 ∥op rank(M ′ )∥M ′ ∥HS , applying Theorem 3.4(b) to M2cov , K1,1
3
3
4
substituting into (16)–(17) in Appendix A.

4.2

Exclusive-Link Local Parametrization ι and Zero-Gap Kotecký–Preiss Polymer Analyticity

To eliminate the non-local projector Pker Q from the Gaussian fluctuation measure and achieve exact
statistical independence between distant polymers without any correlation leakage, we exploit the 8
exclusive inter-block links Eexcl (b) of Proposition 3.1(b).
Theorem 4.3 (Exclusive-link local parametrization ι and strictly finite-range PSD fluctuation
covariance). For each coarse link b ∈ E1 with Eexcl (b) = {e1 (b), . . . , e8 (b)}, define the orthonormal
P
exclusive-link average mode uavg (b) := √18 8p=1 AdWb,p uep (b) ∈ su(N ), and denote by Hfree :=
⊥

⊂ su(N )E its orthogonal complement (an exact local product
over b = 2 blocks). Then:
L

b∈E1 span{uavg (b)}

L

B∈B Hfree (B)

(a) Strictly local isomorphism onto ker Q: The restriction Qavg := Q|Havg is strictly blockdiagonal across coarse links b ∈ E1 (since Eexcl (b′ ) for b′ ̸= b is disjoint from all trees and fiber

17


paths of b) with σmin (Qavg ) ≥
linear isomorphism

p

λG,1 , so solving Q(ufree + uavg ) = 0 defines the strictly local

∼

ι(ufree ) := ufree − Q−1
avg Qufree ,

ι : Hfree −−→ ker dQcov
1,K (U0 ),
Λ

G,1
satisfying ∥ufree ∥22 ≤ ∥ιufree ∥22 ≤ 1 + λG,1
∥ufree ∥22 (Lean thm46).


(b) Strictly finite-range PSD fluctuation covariance inside ker Q: Assigning each fine link
e = (x, r) to the unique block B(X) ∋ x, exhaustive lattice verification (test_44) shows that ι
has exact block range rι = 1 on Z4 and rι = 2 on D4 , HU0 ,II has exact block range rH = 1 on Z4
e := ι∗ HU ,II ι has exact block range r = 2 on
and rH = 2 on D4 , and the pulled-back Hessian H
0
e
H
e I on all of H
e ⪯Λ
Z4 and rH
=
6
on
D
(bounded
by
2r
+
r
)
while
obeying
fl
I
⪯
H
4
ι
1
H
H
free with
e
Λ

e := (1 + G,1 )Λ . Setting qe := 1 − fl /Λ
e ∈ (0, 1) and
Λ
1
H
H
H
λG,1

CeK :=

X
1 K−1
e
Λ

H n=0

I−

e
H
e
Λ

!n

,

CFR,K := ι CeK ι∗ ,

H

we have Q CFR,K = 0 identically, 0 ⪯ CFR,K ⪯ Ccov,K ⪯ fl−1
1 I, exact monotone Loewner
convergence
!
qeK
ΛG,1
0 ⪯ Ccov,K − CFR,K ⪯
1+
I,
(13)
fl1
λG,1
∗
and exact finite block range RFR (K) := rH
e (K − 1) + 2rι (accounting for both outer ι, ι conjuga′
′
′
tions): any two links e ∈ B(X), e ∈ B(X ) with ∥(X − X )/2∥∞ > RFR (K) have identically
zero covariance under dµCFR,K , hence are strictly statistically independent.

Proof. (a) Since Eexcl (b) are pairwise disjoint across b ∈ E1 and disjoint from all intra-block trees,
the b-th row of Qcov,lin
acts on uavg (b) by √12 IdG and zero on uavg (b′ ) (b′ =
̸ b). Adding the Karcher
1

linearization error δQ1,op preserves σmin (Qavg ) ≥ √12 − δQ1,op = λG,1 . Orthogonality ufree ⊥ uavg
2
2
2
yields ∥ιufree ∥22 = ∥ufree ∥22 + ∥Q−1
avg Qufree ∥2 ∈ [∥ufree ∥2 , (1 + ΛG,1 /λG,1 )∥ufree ∥2 ] (verified live on
e free ⟩ =
a 44 Z4 torus in test_46). (b) Since ι maps Hfree isomorphically onto ker Q, ⟨ufree , Hu
2
2
−1
∗
e
e
⟨ιufree , Hιufree ⟩ ∈ [fl1 ∥ufree ∥2 , ΛH ∥ufree ∥2 ], and Ccov,K = ιH ι . The telescoping identity (Lean
qK
e )K H
e −1 − C
eK = (I − H/
e Λ
e −1 ⪯ e
thm47–thm48) gives 0 ⪯ H
H
fl1 I; conjugating by ι proves (13) and
∗
∗
e
e
e
QCFR,K = QιCK ι = 0. Because H has block range rH
e and ι, ι each have block range rι , CK has
e ∗
block range rH
e (K − 1) and CFR,K = ιCK ι has block range at most RFR (K) = rH
e (K − 1) + 2rι ;
Gaussian fields with zero covariance are independent.
p

Theorem 4.4 (Self-contained Kotecký–Preiss polymer analyticity on the finite-range small-field
measure). Let K∗ ≥ 1 be the fluctuation Neumann degree of Theorem 4.5 and let Lgh ≥ 1 be the
L
ghost Neumann degree (qghgh ≤ 10−6 , giving Lgh = 105 on Z4 and 175 on D4 ; neighborhood size
∆gh ≪ ∆FR ). Consider the centered finite-range Gaussian measure dµCFR,K∗ on ker Q (Theorem 4.3)
PL −1

gh
gh
n
paired with the finite-range ghost inverse Ggh,Lgh := Λ−1
n=0 (I − (−∆U0 )/Λgh ) (whose truncation
gh
tail Eop,gh is bounded explicitly in Theorem 4.5(b)) on any torus Λ with side L ≥ Lmin := 2Rtot + 1,
where Rtot := RFR (K∗ ) + 2rsup (rsup = 1 on both Z4 and D4 , exhaustively verified in test_44). For
each block B ∈ B, let Sup(B) ⊂ E be the union of links in its npl,b owned plaquettes/triangles (96 on
Z4 , 512 on D4 ), 16 site stars, and dblk coarse links (|Sup(B)| = nlnk,sup = 192 on Z4 , 675 on D4 ;
exact link-to-block support multiplicity nblk,max := maxe∈E |{B ∈ B : e ∈ Sup(B)}| = 5 on Z4 , 13 on
D4 ; exact 1-step overlap degree dloc = 33 on Z4 , 75 on D4 ; C06.json), and define the local small-field
e B := {u : ∥ue ∥F ≤ r ∀e ∈ Sup(B)} with Q 1
event Ω
⊥
B Ω
eB = 1Ωsf . Define the incompatibility graph
′
′
GFR on B by B ∼FR B ⇐⇒ ∥(X − X )/2∥∞ ≤ Rtot , whose closed-neighborhood cardinality is
bounded by ∆FR := (2Rtot + 1)4 on Z4 and ∆FR := 12 ((2Rtot + 1)4 + 1) on D4 (Lean thm50).

18


1
cov
For complex background shift |ζ| ≤ ρ̃0 = 20
and every 0 < g0 ≤ gKP,K
certified in Table 3, the finite-

range small-field partition function Zsf (ζ) := ECFR,K∗ 1Ωsf (u) exp(
admits an exact convergent Kotecký–Preiss polymer representation


Zsf (ζ) =

X

m
Y

|γ|

z(γi ; ζ),


loop
B∈B WB (u; ζ) + WFP,Lgh (u; ζ))

P

|z(γ; ζ)| ≤ εtot

for all connected γ ⊂ B,

{γ1 ,...,γm } compat. i=1

satisfying the Kotecký–Preiss convergence criterion (bC = 1)
X

′

|z(γ ′ ; ζ)| e(a∗ +1)|γ | ≤ |γ| ·

γ ′ ∼FR γ

∆FR ea∗ +1 εtot
≤ a∗ |γ|.
1 − 4(∆FR − 1) ea∗ +1 εtot

(14)

Consequently, ln Zsf (ζ) is analytic on |ζ| ≤ ρ̃0 with fine polymer gradient ∥∇u ln Zsf (0)∥∞ ≤
nblk,max a∗ /ρ̃0 , fine polymer Hessian norm ≤ Cpol,fine := 4dG nblk,max a∗ /ρ̃20 (via two-variable polydisk
Cauchy bounds on |ζ1 |, |ζ2 | ≤ ρ̃0 /2 summed over the ≤ nblk,max blocks containing e1 and dG basis
directions of su(N )), coarse polymer Hessian norm ≤ Cpol,coarse := Cpol,fine L2A ≤ 18 fl2,cov,K2 , and
exponential cluster-diameter truncation error ≤ e−(Rc,∗ +1) Cpol,coarse .
Proof. We give every step self-containedly: Step 1 (First-principles per-block local action bound wloc,B
e B ): On Ω
e B , every link e ∈ Sup(B) obeys ∥ue ∥F ≤ r . Under the complexified Mercator–Stirling
on Ω
⊥
√
continuity bootstrap on |ζ| ≤ ρ̃0 (Appendix A), the shifted field amplitude is r̂ := e2 2g0 ρ̃0 r⊥ . Each
of the seven local terms of WB (u; ζ) is bounded explicitly:
√
k
V
(with
exact
N trace factor):
(i) Wilson cubic+ remainder
W
√ By Theorem 3.4(a), ∥∂t VP (0)∥F ≤
√
k
ηP (ηP := mpl g0 r̂/ 2) for all k ≥ 3. Since | Re tr(A)| ≤ N ∥A∥F , summing over the npl,b owned
√
η 3 eηP
plaquettes/triangles yields VW = cW N npl,b P6g2 .
0
√
Pzlat √2
(ii) Nonlinear sinh-Landau self-link remainder Vsl : For Dxnl (u) =
a=1 ± g0 sinh(g0 ũa / 2) =
(1)

+ Rx (noting Vsl ≡ 0 in exact linear background Landau gauge), ∥ sinh(X) −
√
c z2
(1)
X∥F ≤ 16 ∥X∥3F cosh(∥X∥F ) gives 12 csc |∥Dxnl ∥2F − ∥Dx ∥2F | ≤ sc12lat g02 r̂4 cosh(g0 r̂/ 2)(1 +
√
1 2 2
Summing over 16 sites/block yields the derived self-link constant
24 g0 r̂ cosh(g0 r̂/ 2)).
√
4
256
2
4
csl := 3 csc zlat ( 3 on Z , 128 2 on D4 ; Lean thm41, test_49).
Dx

(iii) Karcher–Lagrange cubic+ remainder VLag : Follows directly from Theorem 3.4(b) with c3,sl and
µLag,c over nown owned links.
(iv) Complex-shift quadratic perturbations ∆Qtot : Sum of ∆QW + ∆Qgf + ∆QLag + ∆Qfib + ∆Qframe
(Appendix A).
z
1
2
(v) Local Haar Jacobian HHaar : Using | ln sinh
z | ≤ 5 |z| on |z| ≤ 1 and the exact Casimir identity
P
2
2
j,k (ϕj − ϕk ) = 2N ∥X∥F (Lean thm42), summing over nown owned links gives |HHaar,B | ≤
nown N
nown N
2
2
20 (g0 r̂) ≤
12 (g0 r̂) .

(vi) Karcher Jacobian ratio HQ : On dblk coarse links, |HQ,B | ≤ 2dblk dG (− ln(1 − εQ,sl )).
−1 at degree L
(vii) Finite-range Faddeev–Popov trace-log (Uself and ηFP ): Truncating (−∆gh
gh
U0 )
L

n−1

(−1)
(qghgh ≤ 10−6 , neighborhood size ∆gh ≪ ∆FR ) writes ln det(I + AFR ) = ∞
tr(AnFR ).
n=1
n
15dG ∆bself
The n = 1 and single-block terms are bounded by Uself = 1−∆
, while multi-block closed
gh ∆bself

P

walks spanning any connected γ (|γ| = m ≥ 2) satisfy |wFP (γ)| ≤ 15dG
with ηFP :=

P∞

n−1
n
m
n=m ∆gh ∆bself ≤ ηFP

15dG ∆gh ∆bself
1−∆gh ∆bself .

Step 2 (Exact Mayer identity and Gaussian polymer factorization): By the algebraic identity
(Lean thm43)
WB (u;ζ)
1Ω
= 1 + kB (u; ζ),
e (u) e
B

WB (u;ζ)
kB (u; ζ) := 1Ω
− 1 − 1Ω
e (u) e
ec (u),


B

19

B


expanding B∈B (1 + kB ) and decomposing each subset S ⊂ B into its GFR -connected components
γ1 ⊔ · · · ⊔ γm ensures that any two blocks B ∈ γi , B ′ ∈ γj (i ̸= j) satisfy ∥(X − X ′ )/2∥∞ > Rtot , so
Sup(γi ) and Sup(γj ) are separated by > RFR (K∗ ). By Theorem 4.3(b), the sub-fields {u|Sup(γi ) }m
i=1 are
Q
strictly mutually independent under dµCFR,K∗ , giving the exact polymer factorization E[ B∈S kB ] =
Qm
Q
i=1 z0 (γi ; ζ) with z0 (γ; ζ) := E[ B∈γ kB (u; ζ)].
Step 3 (Multiplicative polymer-size scaling via chromatic Hölder): Since GFR has max degree
F
∆FR − 1, greedy coloring partitions any polymer γ into χ ≤ ∆FR independent sets γ = χc=1 γc .
Within each color class γc , all blocks are pairwise separated by > Rtot and hence mutually independent
under dµCFR,K∗ . Generalized Hölder’s inequality yields
Q

|z0 (γ; ζ)| ≤

χ  h Y
Y

E

c=1

|kB |χ

i1/χ

=

χ Y
Y

1/χ

E[|kB |χ ]

c=1 B∈γc

B∈γc

=

Y

E[|kB |χ ]

1/χ

.

B∈γ

e B and Ω
e c are disjoint and |WB | ≤ wloc,B on Ω
e B , E[|kB |χ ] ≤ (ewloc,B − 1)χ + P(Ω
e c ),
Because Ω
B
B
|γ|
so taking the 1/χ-th root via (Aχ + B χ )1/χ ≤ A + B gives |z0 (γ; ζ)| ≤ εblock where εblock :=
e c )1/∆FR . Since (CFR,K )ee ⪯ fl−1 I , a union bound over nlnk,sup links and
(ewloc,B − 1) + P(Ω
∗
1 dG
B
e c ) ≤ nlnk,sup (ucert e1−ucert )dG /2 .
Chernoff’s bound on χ2dG give P(Ω
B
e σ := T
e
To absorb the multi-block ghost-loop factor
explicitly without approximation, set Ω
B∈σ ΩB

w
(σ;u,ζ)
FP
and define fσ (u; ζ) := 1Ω
− 1 for every Ggh -connected subset σ (|σ| ≥ 2). Because
eσ (u) e
Q
E
1Ωsf = 1Ωsf |σ|≥2 1Ω
e identically on su(N ) , inserting 1Ω
e leaves Zsf (ζ) unchanged while enforcing
σ

σ

|σ|

|σ|/2 

|σ|/2

the deterministic pointwise bound |fσ (u; ζ)| ≤ 2ηFP = 2ηFP · ηFP (ηFP < 14 ) everywhere on
Q
Q
su(N )E . Expanding B (1 + kB ) |σ|≥2 (1 + fσ ) into GFR -connected clusters γ (every Ggh -connected
Q
σ is GFR -connected since ∆gh ≤ ∆FR ) and pulling σ∈M |fσ | outside the Gaussian expectation
Q
P
S
√
|σ|/2
gives σ∈M ηFP ≤ ( ηFP )|γ\S| whenever S ∪ σ∈M σ = γ (so σ∈M |σ| ≥ |γ \ S|). Summing the
remaining factor over all sets M of Ggh -connected subsets σ ⊂ γ (|σ| ≥ 2) via Catalan DFS counting
(Lean thm44) yields
|σ|/2
2ηFP =

X Y

Y

|σ|/2 
1 + 2ηFP ≤ exp

|γ|

σ⊂γ
|σ|≥2

M σ∈M

∞
X

!

2·4

k−1

k/2
(∆gh − 1)k−1 ηFP

= ecFP |γ| ,

k=2

√
8(∆ −1)ηFP
√
where cFP := 1−4(∆gh
(certified 4(∆gh − 1) ηFP < 21 ). Summing over S ⊂ γ by the binomial
gh −1) ηFP
P
√
|S|
|γ|
theorem yields the exact multiplicative bound |z(γ; ζ)| ≤ S⊂γ ecFP |γ| εblock ( ηFP )|γ\S| = εtot with
√
εtot := ecFP (εblock + ηFP ).
Step 4 (Catalan DFS-walk tree counting and Kotecký–Preiss verification): Every connected
subgraph γ ′ ⊂ GFR of size n ≥ 1 containing a fixed vertex B0 has a spanning tree rooted at B0 . Its
depth-first traversal is a walk of 2(n − 1) steps with n − 1 forward moves (at most ∆FR − 1 neighbor
choices each) and n− 1 unique
backtrack moves, encoded by a Dyck word of length 2(n − 1). There
2n−2
≤
≤
are Cn−1 = n1 2n−2
4n−1 Dyck words (proved for all n ∈ N in Lean thm44). Because
n−1
n−1
each B ∈ γ has at most ∆FR incompatible neighbors B0 ,
X

′

|z(γ ′ ; ζ)| e(a∗ +1)|γ | ≤ |γ| ∆FR

γ ′ ∼FR γ

∞
X

4n−1 (∆FR − 1)n−1 εtot ea∗ +1

n

n=1

= |γ|

∆FR ea∗ +1 εtot
≤ a∗ |γ|
1 − 4(∆FR − 1)ea∗ +1 εtot

whenever 4(∆FR − 1)ea∗ +1 εtot < 1 and (14) holds (Lean thm45, verified across all 8 regimes in
P
C10.json). By the Kotecký–Preiss theorem [13], the cluster expansion ln Zsf (ζ) = Γ ΦT (Γ; ζ)
P
converges absolutely and uniformly on |ζ| ≤ ρ̃0 , with | Γ∋B ΦT (Γ; ζ)| ≤ a∗ . Each fine link e1 ∈ E
enters Sup(B) for at most nblk,max blocks B (5 on Z4 , 13 on D4 ; C06.json). A one-variable
Cauchy estimate on |ζ| ≤ ρ̃0 gives ∥∇u ln Zsf (0)∥∞ ≤ nblk,max a∗ /ρ̃0 . For the Hessian, applying
20


the two-variable polydisk Cauchy integral estimate on |ζ1 |, |ζ2 | ≤ ρ̃0 /2 (keeping |ζ1 | + |ζ2 | ≤ ρ̃0 )
P
P
to B∋e1 Γ∋B ΦT (Γ; ζ1 , ζ2 ) for each of the dG orthonormal basis directions τa ∈ su(N ) bounds
P
P G P
pol ∗
2
∥ ≤ da=1
the Schur-test block-matrix sum e2 ∥Hepol
e2 ∥(He1 ,e2 ) τa ∥F ≤ 4dG nblk,max a∗ /ρ̃0 =
1 ,e2 op
Cpol,fine without sign cancellation, and the extra bC = 1 weight factor gives exponential decay
e−(Rc,∗ +1) Cpol,coarse for clusters of diameter > Rc,∗ .

4.3

Strictly Finite-Range Monotone PSD Neumann–Gramian FRD

Theorem 4.5 (Monotone PSD Neumann–Gramian FRD and certified coarse covariance error < 10−3 ).
Let ΛG := ΛG,1 , qG := 1−λG,1 /ΛG,1 ∈ (0, 1), and for any integer M ≥ 1 define the strictly finite-range
polynomial

−1 
Gcov,K n
1 MX
.
(15)
I−
SM :=
ΛG n=0
ΛG
(a) Monotone Loewner PSD preservation: Because 0 ⪯ I − Gcov,K /ΛG ⪯ qG I,
0 ⪯ G−1
cov,K − SM ⪯

M
qG
I,
λG,1

Pker Q ⪯ PM := I − Q∗ SM Q ⪯ I.

(b) Strictly finite-range quantum PSD coarse covariance: Working in polar coisometry
cov u = G−1/2 v, combining the strictly finite-range local-ι fluctuation
coordinates w := U1,K
∗
cov,K
covariance CFR,K∗ (Theorem 4.3), the monotone PSD Gramian inverse SM∗ (part (a)), the
one-loop trace truncation L∗ , and the polymer cluster cutoff Rc,∗ produces a strictly finitetr ⪰ fl
cov
range, strictly positive-definite coarse effective Hessian Heff
Q,tr I > 0 on V2,K (for tori
L ≥ Lmin = 2Rtot + 1). Across all 8 regimes of Table 3, the small-field coupling hierarchy
cov
cov
cov
cov
gfull,K
:= gKP,K
< gchain,K
< g1−loop,K
holds strictly and, with flQ,K := 12 fl2,cov,K2 ,
−1
tr −1
(Heff
) − Heff
≤
op

Eop,tot
≤ 2.58 × 10−4 < 10−3 .
flQ,K flQ,tr

Proof. (a) With RG := I − Gcov,K /ΛG (0 ⪯ RG ⪯ qG I), the exact telescoping identity (Lean thm47–
M −1
M
thm48) yields G−1
cov,K − SM = RG Gcov,K , which is PSD and bounded by qG /λG,1 . Conjugating by
∗
e
Q∗ , Q gives 0 ⪯ PM − Pker Q = Q∗ (G−1
cov,K − SM )Q ⪯ I − Pker Q . (b) Because CFR,K∗ = ιCK∗ ι already
satisfies QCFR,K∗ = 0 identically without nested PM∗ powers, its classical Schur-complement error is
bounded directly by Eop,cl = Λ2H (1 + ΛG /λG )qeK∗ /fl1 via (13), while replacing G−1
cov,K by SM∗ in the
M∗
−1 by G
coarse projection contributes Eop,gram = ΛH (ΛG /λG )sSchur qG
, and replacing (−∆gh
gh,Lgh
U0 )
−75
4
in Theorem 4.4 contributes the ghost truncation tail Eop,gh ≤ 1.22 × 10
(Z ) / 8.37 × 10−99 (D4 ).
Summing all seven explicit error terms in Appendix A ((18)–(19)) gives flQ,tr > 0, and the resolvent
tr )−1 − H −1 = (H tr )−1 (H − H tr )H −1 (Lean thm49) yields ≤ 2.58 × 10−4 < 10−3 across
identity (Heff
eff
eff
eff
eff
eff
all 8 regimes (C11.json, test_63).

5

Verification Architecture, Lean 4.36.0 Trust Boundary, and Candid Scope

All computations and formal proofs were executed on OVH Limburgo (Lean 4.36.0, Python 3.12)
and are deposited in this self-contained v2 bundle:
(1) Pure Init-only Lean 4.36.0 (lean/D4TwoStepKarcherV2.lean): 50 publicly audited theorems (thm01–thm50), compiling under lean -DwarningAsError=true with exit 0 and 0 warnings. The machine-generated axiom audit (data/lean_axioms_audit.txt) certifies 0 sorryAx,
0 Classical.choice, and 0 Lean.ofReduceBool (0 native_decide).

21


(a) Coupling & Volume-Uniform ℓ ∞ IFT Hierarchy

0

(b) Strictly Finite-Range PSD Coarse Covariance Error
Certified covariance error (×10−4)

Target tolerance 10−3 (10 × 10−4)

−20

log10 scale

−40
−60
−80
log10 g1cov
− loop, K

−100

cov
log10 gchain,
K

log10 ρIFT, ∞ (ℓ ∞ IFT)

−120

cov
log10 gKP,
K (finite-range KP)

1

2

3

4

5

Certified regime row

6

7

10
8
6
4
2
0

8

2.09

1

2.58

2.28

2.00

2.09

2.29

2.32

2

3

4

5

6

7

Certified regime row (1--5: ℤ 4; 6--8: D4)

1.84

8

Figure 3: Pillar 3 certification across all 8 regimes (C08–C11): (a) small-field coupling and volumeuniform ℓ∞ IFT hierarchy log10 gKP ≪ log10 ρIFT,∞ ≪ log10 gchain ≪ log10 g1−loop ; (b) certified
strictly finite-range PSD coarse covariance error (≤ 2.58 × 10−4 , well below the 10−3 target).
Table 3: Certified multi-exponential Mercator–Stirling bounds, strictly finite-range Neumann–
Gramian FRD degrees (K∗ , M∗ , L∗ , Rc,∗ ), coarse covariance error (< 10−3 ), small-field coupling
hierarchy (gfull < gchain < g1−loop ), and OS–Peierls exponent EOS (C10–C12).
cov /M cov
Row Regime (Λ, G, θmax ) M2cov /K1,1
3

1
2
3
4
5
6
7
8

Z4 , SU(2), 10−6
Z4 , SU(3), 10−6
Z4 , SU(2), 2×10−6
Z4 , SU(3), 2×10−6
Z4 , SU(3), 3×10−6
D4 , SU(2), 10−8
D4 , SU(3), 10−8
D4 , SU(3), 2×10−8

2.829/1.415/67.89
2.829/1.415/67.89
2.829/1.415/67.89
2.829/1.415/67.89
2.829/1.415/67.89
2.122/1.225/44.10
2.122/1.225/44.10
2.122/1.225/44.10

K∗ /M∗ /L∗ /Rc,∗

Cov. err. (ub)

cov
gfull,K
(lb)

cov
gchain,K
(lb)

EOS (lb)

105925/1346/1/12
106130/1348/1/12
106998/1358/1/12
107454/1364/1/13
109028/1383/1/13
5240740/2774/1/11
5246345/2777/1/12
5278687/2794/1/13

2.09×10−4
2.58×10−4
2.28×10−4
2.00×10−4
2.09×10−4
2.29×10−4
2.32×10−4
1.84×10−4

1.75×10−91
2.28×10−92
1.58×10−91
1.46×10−92
8.59×10−93
1.09×10−121
4.06×10−122
3.81×10−122

1.75×10−28
2.81×10−28
1.36×10−28
2.40×10−28
1.98×10−28
1.36×10−33
1.31×10−33
1.06×10−33

3.25×10169
1.91×10171
1.59×10170
1.85×10172
1.21×10173
1.77×10226
1.28×10227
5.82×10227

(2) Stdlib-only exact-Q/Z verifier (src/verify_d4_karcher_v2.py): Machine-enforced selfAST audit AST_AUDIT = (0, 0, 0) (0 float literals, 0 ast.Div nodes, 0 float references;
zero third-party imports), 180-bit (≈ 54-decimal) outward-rounded rational intervals with
cancellation-free ri_expm1 and ri_neg_log1m, and S = 296 scaled-integer LDLT factorizations.
Generates 12 certificates with manifest data/certificates/MANIFEST.json (SHA-256 463
01ba7a231c0b051208e12c0190de61ecdc166919b797685b273dee38bf24e) and full summary
data/verification_report.json (SHA-256 238d7caf44cf5188974a049cd1ccd472ccbf5e91
c35a3747a0f30e57473ebc63).
(3) Adversarial pytest suite (tests/test_d4_karcher_v2.py): 64/64 passing checks under
pytest -W error, including live SU(2)/SU(3) probes of the sharp 56θmax curved D4 BW
bound, A3 /A4 Wilson commutator attainment, Duhamel third variation LW,3 , explicit ι kernel
parametrization on 44 Z4 , volume-uniform ℓ∞ IFT domination of gKP ρ̃0 , exhaustive L = 2, . . . , 9
FILS odd/even imbalance and edge-gain checks, and independent float64 cross-checks of all 24
table rows.
Candid scope boundaries and open problems. To prevent any overstatement of scope, we
record three explicit limitations:
(i) Two RG steps and ultra-weak coupling: Theorems 3.2–4.5 apply to two consecutive RG steps
(b = 2 → b = 4) at ultra-weak coupling (g0 ≤ 1.75 × 10−91 on Z4 with θmax ≤ 3 × 10−6 , and
g0 ≤ 1.09 × 10−121 on D4 with θmax ≤ 2 × 10−8 ). The large Neumann degrees (K∗ ≈ 1.06 × 105
cov
27
33
on Z4 , 5.24 × 106 on D4 ) and curvature constants (Ccurv,ℓ
1 ∼ 10 –10 ) preclude direct k-step
iteration, and genuine non-wrapping finite range requires torus side L ≥ Lmin = 2Rtot + 1
22


Table 4: Honest Lean 4.36.0, exact-Q Python, and analytic manuscript Trust Boundary (Version 2).
Layer / Result

Lean 4.36.0 (Init-only)

Exact-Q/Z Python
(AST=(0,0,0))

Analytic
Manuscript
Proof

Pillar 1 (RP, FILS, Haar)

thm01–thm09: span lemma,
96 triangles, parity, 8L4
orbit, action budgets

C01, C12: exact Peierls
exponents EOS , Macdonald
constants

Pillar 2A (Trees, Gram, EL)

thm10–thm17: depths,
vor16 cosets, scaling
invariance, M

C02, C03: exact M norms,
LDLT ∥M ∥op ,
(−1)
Wmax , Wmax

Pillar 2B (BW, Wilson, Fibers)

thm18–thm26, thm33: 66
pairs, 4-pyramids, 56, 40,
A3 , A4 min. poly

C04, C05: 24× LDLT
(162 , 2562 ) fiber gaps,
37
λ2 (vor16 ) ≥ 10

Pillar 2C–D (MS, KT, CT)

thm27–thm32, thm34–thm40:
Stirling, AM–GM, CS,
Young, shell

C07, C08: Karcher ball,
Sylvester δU,12 , BKT , γKT ,
ρIFT

Pillar 3 (IFT, 1-Loop, ι, KP, FRD)

thm41–thm50: Casimir,

Mayer, Catalan 2n
≤ 4n ,
n
KP, Neumann

C06, C09–C11: exact
|Sup(B)|, ∆FR , gKP ,
K∗ , M∗ , cov. err. < 10−3

Lemma 2.2
(Haar
Jacobian),
Theorem 2.3
(OS RP &
odd-L FILS)
Prop. 3.1
(nonlinear
covariance,
Weyl, local
Euler–
Lagrange)
Theorem 3.2
(exact discrete
IBP, sharp
SU(N ) Wilson
Hessian, Book
Proof)
Lemma 3.3,
Theorem 3.4
(mixed
op–Frob),
Lemma 3.5,
Theorem 3.6
Theorems 4.1,
4.3, 4.4, 4.5,
Prop. 4.2
(Kantorovich,
chromatic
Hölder, KP)

(≥ 4.24 × 105 on Z4 , ≥ 6.29 × 107 on D4 ). By contrast, Theorem 2.3, Proposition 3.1(a)–(b),
Theorem 3.2(a), Theorem 3.4(a)–(b), Theorem 3.6(a), Theorem 4.3(a), and Theorem 4.5(a) are
structural theorems holding unconditionally in their stated domains.
(ii) Finite-range truncated Gaussian measure in Pillar 3: Theorem 4.4 proves Kotecký–Preiss
analyticity rigorously for the small-field truncated finite-range Gaussian fluctuation measure
dµCFR,K∗ (∥ue ∥F ≤ r⊥ ) paired with the finite-range ghost inverse Ggh,Lgh (whose truncation
tail Eop,gh is bounded explicitly in Theorem 4.5). Removing the finite-range truncation from
the fluctuation measure inside the polymer integral (e.g. via multiscale BKAR covariance
decoupling) and integrating the complementary large-field region into the RG step via Bałaban’s
R-operation [4] remain open.
cov
cov
cov
(iii) No global bottleneck-elimination claim: The inequality gKP,K
< gchain,K
< g1−loop,K
certifies
hierarchy consistency strictly within this two-step small-field finite-range regime, not across
arbitrary RG scales or large fields.

A

Closed-Form Specification of Certified Analytic Constants

For complete checkability of Tables 1–3 from this manuscript alone, we record every assembled
constant implemented in src/verify_d4_karcher_v2.py.
1
A.1. Step-1 and Step-2 zero-cross-term spectral floor constants. With δY = 100
, set
4
4
Afib,1 = 6 (Z ) / 12 (D4 ), Afib,2 = 24 (Z ) / 48 (D4 ), dfib,1 = 4 / 12, dfib,2 = 8 / 24, Atube,1 = 6 / 8,

23


(b) Finite-Range Degrees (K * , M * ) & Torus Threshold Lmin

(a) Volume-Uniform OS / FILS Peierls Exponents (Unit Orbit Ratio)
175

log10 EOS (action barrier − entropy)
log10 Aent (Haar entropy penalty)

Integer degree / torus side (log scale)

Exponent magnitude (log10 )

200

150
125
100
75
50
25
0

1

2

3

4

5

6

7

Certified regime row (1--5: ℤ 4; 6--8: D4)

Lmin = 2Rtot + 1 (non-wrapping torus)
K * (local-ι fluctuation Neumann degree)
M * (monotone PSD Gramian degree)

108
107
106
105
104
103

8

1

2

3

4

5

6

Certified regime row (1--5: ℤ 4; 6--8: D4)

7

8

Figure 4: Unified Pillar 1 + Pillar 3 summary: (a) volume-uniform OS / FILS Peierls exponents
log10 EOS vs. entropy penalty log10 Aent ; (b) finite-range Neumann degrees (K∗ , M∗ ) and non-wrapping
torus thresholds Lmin = 2Rtot + 1.
7
23
2
∥M ∥F = 13/2 / 81/8, ∥M ∥op < 2 / 68
25 , maxj ∥Mj ∥2 = 4 / 16 , (r0,mult , m0,mult ) = (6, 3) / (8, 5),
and cT 2 = 8 / 16. Then for j ∈ {1, 2}:

p

lap
Cfib,j
:=

p

1 + δY
,
λ2 (Gfib,j )

εfib,j :=

1 + δY−1
dfib,j (2Afib,j θmax )2 ,
λ2 (Gfib,j )


lap
Ctree,1
:= 2 max ∥Mj ∥22 ,

q

lap
lap
+
Ctree,2
:= Qub,2 Ctree,1

j

r

cT 2 max ∥Mj ∥22
j

2

,

Rtube,1 := ∥M ∥F (2Atube,1 θmax ) + δQ1,op ,
(1)
Rtube,2 := Qub,2 ∥M ∥F (2Atube,1 θmax ) + ∥M ∥F (2Atube,1 θmax
) + δQ2,op (1 + δQ1 )Qub,1 + Qub,2 δQ1,op ,
lap
lap
lap
,
:= Cfib,j
+ (1 + δY )Ctree,j
Ctot,j

2
εgeom,j := εfib,j + (1 + δY−1 )Rtube,j
,

lap
µBW .
εtot,j := εgeom,j + Ctot,j
cov ,
A.2. One-loop determinant Hessian and chain-rule constants. With ΛH := Λg + δkII,1
cov , s
gh 2
gh
2
µneg := µneg,0 + δkII,1
t,sc := 4/(λsc ) , sk,sc := 4/λsc , st,g := LA , sk,g := ∥Ccov,K ∥ℓ1 →ℓ∞ , b1,gh,0 :=
2c2sc , b2,gh,0 := 2csc , and derived (rsc , rg , α1 , α2 ) from Proposition 4.2(b), define:

q
√
b1,gh := ( b1,gh,0 + 2Λgh st,sc )2 ,

Cgh :=

b2,gh
λgh
sc

+

b1,gh
2
(λgh
sc )

,

q

b2,gh := b2,gh,0 + 4 b1,gh,0 st,sc + 2Λgh (sk,sc + 2st,sc ),

√
√
b1,g := ( α1 + 2Λg st,g )2 ,

√
√
cov
b2,g := α2 + 4 α1 st,g + 2Λg (sk,g + 2st,g ),
L1,λ := Krat
Λg + 12 κcov
3 λraw,ub st,g ,
√
√
c m2 n
2 cov √
2 cov
cov W pl pl
√
L2,λ := Krat
+
κ3
st,g Λg +
κ λraw,ub (sk,g + 2st,g ),
2
16 4
8 2
√
p
with b1,g,II := ( b1,g + 12 L1,λ )2 , b2,g,II := b2,g + 2 N L2,λ , ωψ := (1 − ηψ,1 )−1 , ωJ := (1 − ϵJ,1 )−1 ,
Kmax mmax /8
cov , β
exact (r
βJ,1 := M2cov /σmin,1 , βJ,2 := M3cov /σmin,1 , βK,1 := K1,1
, γL,1 :=
K,2 := c3
K,1 )
1−ϵJ,1

24


cov /σ

2
min,1 +2γL,1
. Then
1−δQ1

M
M2cov /σmin,1
, and γL,2 := 3
1−δQ1

1
cov
C1−loop,K
:= Cgh +
2

b2,g,II b1,g,II
+
fl1
fl21

!

2
ΛH
1  ΛH
1
2
(γL,2 + γL,1
)+
γL,1
+
+ dblk
12
fl1
2 fl1


i

(16)

+ ωψ βJ,2 + (ωψ βJ,1 )2 + ωJ βK,2 + (ωJ βK,1 )2 ,
Gcov
1−loop,∞ :=

4rsc b1,gh

p

λgh
sc

+

4rg b1,g,II
+
2fl1

p

s

dblk dG
N


ΛH
γL,1 + ωψ βJ,1 + ωJ βK,1 .
fl1


(17)


√
cov
∞
∞
2
Setting Ccurv,ℓ
mrow,max L∞
1 := BKT,∞ (LW,3 + mrow,max (λ0,ub LQ,3 + LQ,2 ))LA + 2
Q,2 BS LA (The√
cov
cov
orem 4.1(c)), Cchain,1−loop := N dG Gcov
1−loop,∞ Ccurv,ℓ1 , Cchain,pol := (nblk,max a∗ /ρ̃0 )Ccurv,ℓ1 , and
9
cov
budch := min 50000
:= 2 budch /
fl2Q,K , 81 fl2,cov,K2 defines gchain,K


q

2
Cchain,pol
+ 4Cchain,1−loop budch +

Cchain,pol .


A.3. Complexified continuity√bootstrap√and FRD error budgets. For √trial g > 0 with
1
1
gr⊥ ≤ 50
, g ρ̃0 ≤ 100
, set tζ := g ρ̃0 / 2, dad := e 2gρ̃0 − 1, dpl := empl tζ − 1, dw1 := e2 2gρ̃0 − 1, etree :=
√
√
e 2ℓtree gρ̃0 (ℓtree = 3 on Z4 , 2 on D4 ), ∆µLag := (1 − δQ1 )−1 (2cW npl N etree dpl + λraw,ub (etree − 1)),
ξmax := (Kmax + 1)tζ , reff,ζ := erK,1 +Kmax tζ +ξmax − 1, qζ := (1 + reff,ζ )/(1 − reff,ζ ), δJζ := (qζ +
qζ2 )(Kmax tζ + ξmax ), and δL,ζ := δJζ /(1 − ηψ,1 − δJζ ). With r̂ = (1 + dw1 )r⊥ , d∗ := 2dad + d2ad ,
1
1 cov
2
2
2 , ∆Q
∆QW := 14 cW m2pl npl,b dpl r⊥
gf := 2 csc · 16zlat d∗ r⊥ , ∆QLag := 8 Krat ∆µLag nown r⊥ , ∆Qfib :=
1
1
2
2
2
2
2
2 Λζ (2δL,ζ + δL,ζ )nlnk,sup r⊥ , ∆Qframe := 2 ΛH (2dw1 + dw1 )nlnk,sup r⊥ , and ∆Qtot := (1 + dw1 ) (∆QW +
∆Qgf + ∆QLag + ∆Qfib ) + ∆Qframe , Theorem 4.4 certifies (14) across all 8 regimes.
cov
Finally, at gfull := gKP,K
with ιsq := 1 + ΛG,1 /λG,1 , qe := 1 − fl1 /(ιsq ΛH ), qgh := 1 − λgh
sc /Λgh ,
q1−loop := max(qgh , qe), and sSchur := (1 + µneg /fl1 )(1 + µneg /ΛH ), the seven FRD truncation budgets
in Theorem 4.5(b) (including the Lgh ghost truncation tail Eop,gh ) are:
√
Λ2H ιsq K∗
ΛH ιsq
Eop,lift := 2(Q1−loop,fine + Cpol,fine ) sSchur p
qe ,
(18)
qeK∗ ,
fl1
fl1 fl2,cov,K2
ΛG,1
M∗
L∗
Eop,gram := ΛH
sSchur qG
,
Eop,1l := 2 q1−loop
Q1−loop,norm ,
Eop,pol := e−(Rc,∗ +1) Cpol,coarse ,
λG,1
Eop,cl :=

L

gh
4dG nblk,max L2A 15dG qgh ∆bself
Eop,gh :=
,
1 − ∆bself
ρ̃20

Eop,tot := Eop,cl + Eop,lift + Eop,gram + Eop,1l + Eop,pol + Qch,norm + Eop,gh ,

(19)

yielding flQ,tr := fl2,cov,K2 − (Q1−loop,norm + Cpol,coarse + Eop,tot ) > 0 and Eop,tot /(flQ,K flQ,tr ) ≤ 2.58 ×
10−4 < 10−3 .

References
[1] Tadeusz Bałaban. Propagators and renormalization transformations for lattice gauge theories. I.
Communications in Mathematical Physics, 95(1):17–40, 1984.
[2] Tadeusz Bałaban. Averaging operations for lattice gauge theories. Communications in Mathematical Physics, 98(1):17–51, 1985.
[3] Tadeusz Bałaban. Renormalization group approach to lattice gauge field theories. I. Generation
of effective actions in a small field approximation and a coupling constant renormalization in
four dimensions. Communications in Mathematical Physics, 109(2):249–301, 1987.
[4] Tadeusz Bałaban. Large field renormalization. II. Localization, exponentiation, and bounds for
the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
25


[5] Albrecht Böttcher and David Wenzel. The Frobenius norm and the commutator. Linear Algebra
and its Applications, 429(8–9):1864–1885, 2008.
[6] Franco Brezzi. On the existence, uniqueness and approximation of saddle-point problems
arising from Lagrangian multipliers. Revue Française d’Automatique, Informatique, Recherche
Opérationnelle. Analyse Numérique, 8(R2):129–151, 1974.
[7] David C. Brydges, Giambattista Guadagni, and Pronob K. Mitter. Finite range decomposition
of Gaussian processes. Journal of Statistical Physics, 115(1–2):415–449, 2004.
[8] William Celmaster. Gauge theories on the body-centered hypercubic lattice. Physical Review D,
26(10):2955–2958, 1982.
[9] Jean-Michel Combes and Lawrence Thomas. Asymptotic behaviour of eigenfunctions for
multiparticle Schrödinger operators. Communications in Mathematical Physics, 34(4):251–270,
1973.
[10] Jonathan Dimock. The renormalization group according to Bałaban – I. Small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[11] Jürg Fröhlich, Robert Israel, Elliott H. Lieb, and Barry Simon. Phase transitions and reflection
positivity. I. General theory and long range lattice models. Communications in Mathematical
Physics, 62(1):1–34, 1978.
[12] Hermann Karcher. Riemannian center of mass and mollifier smoothing. Communications on
Pure and Applied Mathematics, 30(5):509–541, 1977.
[13] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
[14] Ian G. Macdonald. The volume of a compact Lie group. Inventiones Mathematicae, 56(2):93–95,
1980.
[15] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[16] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

26

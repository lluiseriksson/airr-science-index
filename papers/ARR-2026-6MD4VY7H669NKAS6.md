# Zero-Box Constructive Infinite-Volume Mass Gap and Gibbs Uniqueness Beyond the Douglas-Kazakov Coupling gamma_DK = 1/pi^2 Simultaneously for SU(2) through SU(10) on Four-Dimensional D4: Unified Witten-Laplacian Spectral Gap

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6MD4VY7H669NKAS6/](https://airr.science/papers/ARR-2026-6MD4VY7H669NKAS6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6MD4VY7H669NKAS6/ARR-2026-6MD4VY7H669NKAS6-v2.pdf](https://airr.science/papers/ARR-2026-6MD4VY7H669NKAS6/ARR-2026-6MD4VY7H669NKAS6-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6MD4VY7H669NKAS6` (`v2`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** lattice Yang-Mills theory, mass gap, Douglas-Kazakov phase transition, SU(N) gauge theory, D4 lattice, heat-kernel action, Weingarten calculus, Witten Laplacian
- **AIRR-RATING-1.4 Screening:** 6.05/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266md4vy7h669nkas6.v2](https://n2t.net/ark:/77985/a1arr20266md4vy7h669nkas6.v2)

## How to Cite

> Lluis Eriksson (2026). Zero-Box Constructive Infinite-Volume Mass Gap and Gibbs Uniqueness Beyond the Douglas-Kazakov Coupling gamma_DK = 1/pi^2 Simultaneously for SU(2) through SU(10) on Four-Dimensional D4: Unified Witten-Laplacian Spectral Gap. AIRR.SCIENCE, ARR-2026-6MD4VY7H669NKAS6 (v2). https://airr.science/papers/ARR-2026-6MD4VY7H669NKAS6/

```bibtex
@article{arr_2026_6md4vy7h669nkas6,
  author  = {Lluis Eriksson},
  title   = {{Zero-Box Constructive Infinite-Volume Mass Gap and Gibbs Uniqueness Beyond the Douglas-Kazakov Coupling gamma_DK = 1/pi^2 Simultaneously for SU(2) through SU(10) on Four-Dimensional D4: Unified Witten-Laplacian Spectral Gap}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6MD4VY7H669NKAS6 (v2)},
  url     = {https://airr.science/papers/ARR-2026-6MD4VY7H669NKAS6/},
}
```

## Abstract

Upgrades ARR-2026-6MD4VY7H669NKAS6 v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/D4ZeroBoxSU2to10V2.lean, 54/54 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_d4_zerobox_v2.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-6MD4VY7H669NKAS6 v2 · arr:version:1c2d784f-072a-41e4-b349-f93aad96b699

Zero-Box Constructive Infinite-Volume Mass Gap and
Gibbs Uniqueness Beyond the Douglas–Kazakov
Coupling γDK = 1/π 2 Simultaneously for SU(2) through
SU(10) on Four-Dimensional D4: Unified
Witten–Laplacian Spectral Gap
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

18 December 2026

Abstract
We establish a complete, self-contained, zero-box constructive proof of infinite-volume Gibbs
uniqueness, a volume-uniform Hilbert–Schmidt spectral gap, exponential decay of all connected
gauge-invariant correlations, and a strictly positive temporal mass gap for four-dimensional SU(N )
Menotti–Onofri heat-kernel lattice Yang–Mills theory on the body-centered hypercubic (D4 ) lattice
strictly beyond the two-dimensional large-N Douglas–Kazakov coupling γDK = 1/π 2 ≈ 0.101321
simultaneously for all nine consecutive non-Abelian gauge groups SU(2), SU(3), . . . , SU(10) (at
fixed unit lattice spacing a = 1, with zero character-expansion truncation, zero numerical seeds,
and zero multidimensional box subdivisions).
In this Version 2 scientific-integrity revision, we explicitly retract two defects of Version 1: (i) an
invalid Holley–Stroock single-link gap exponent H̄1,∞ + H̄rem,osc for N ∈ {2, 3} (which omitted
the sharp oscillation factor of 2 in osc(H1,i ) ≤ 2H̄1,∞ and broke αW1 < 1 under Holley–Stroock
3
23
at SU(2), γ = 25
and SU(3), γ = 200
), and (ii) an erroneous 6r3,dR,L2 substitution and omitted
closed-form channel definitions in the different-staple remainder bound Ȳ1,rem . We resolve both
defects unconditionally and strengthen the main results by extending the exact Courant–Fischer
2 × 2 block Witten–Laplacian spectral gap uniformly to all ranks N ≥ 2: for N = 2 via the
exact SU(2) ∼
= S 3 fourth-moment decomposition√(βoff (2) = 6x̄F,L2 ), for N = 3 via the exact
Levi-Civita adjugate diagonal
p shift δ1 (3) = CV / 3 paired with the exact second-Weingarten
off-diagonal norm βoff (3) = 19/12 CV and a sharpened Taylor–Bernstein
tilt, for N = 4 via
p
2 4
Λ C Hodge duality on the real subspace H1,R (βoff (4) = 27/20 CV ) plus a self-contained
Schur–Weyl proof of ∥XχF ∥6L6 ≤ 12 < 6, and for all N ≥ 3 (N ̸= 4) via a three-line proof of
exact optimality C4,4 (N ) = 3 (and C4,4 (4) = 72 , C4,4 (2) = 2). We further prove a dedicated
(rem, drem , F ) hypercontractive Hölder lemma, full coupling monotonicity across γ ∈ (0, γ0 ], the
exact D4 Color-0 star-hop temporal midpoint bound |m0 (e) − m0 (e′ )| ≤ 1, and self-contained
Glauber semigroup and surface-area-free boundary sensitivity proofs.
Using a pure Python standard-library 256-bit outward-rounded dyadic rational interval
certifier (AST_AUDIT = (0, 0, 0): zero float literals, zero ast.Div operators, zero float()
calls), we certify αW1 ≤ 0.3283921 < 1, mphys ≥ 1.1135469 > 0, and λ∞,min ≥ 1.2880995 > 0
simultaneously across SU(2), . . . , SU(10) for all γ ∈ (0, γ0 ] with γ0 = 10001
10000 γDK , extend the
31
59
14
certified super-DK frontier to 250
(1.2238γDK for SU(2)), 500
(1.1646γDK for SU(3)), 125
(SU(4)),
27
21
103
51
250 (SU(5), SU(6)), 200 (SU(7), SU(8)), 1000 (SU(9)), and 500 (1.0067γDK for SU(10)), and locate
199
the sub-DK boundary at SU(11) ( 2000
= 0.9820γDK , αW1 ≤ 0.4113277). All 30 benchmark
rows and 6 Witten-versus-Holley–Stroock comparisons are verified by 74 adversarial pytest -W
error checks and accompanied by 54 publicly audited pure Init-only Lean 4.36.0 theorems (zero
imports, zero sorryAx, zero Classical.choice, zero ofReduceBool; exact scope delineated in
Table 5).

1


Contents
1 Introduction, Main Results, and Version 2 Revision Notice

2

2 Hilbert–Schmidt Geometry and Mode-Split Pieri–Lichnerowicz Envelopes

3

3 Zero-Box Weingarten Contraction and Unified Witten–Laplacian Gap

6

4 Monotonicity, D4 Geometry, and Infinite-Volume Mass Gap Theorem

13

5 Pure-Stdlib 256-Bit Zero-Float Certification, Tables, Figures, and Lean 4.36.0
Trust Boundary
17

1

Introduction, Main Results, and Version 2 Revision Notice

In two-dimensional continuum and lattice heat-kernel SU(N ) Yang–Mills theory, Douglas and
Kazakov [7] identified the exact large-N third-order phase transition at the ’t Hooft coupling
2 −1
γDK = 1/π 2 ≈ 0.10132118, where the fundamental heat-kernel character weight cF = exp(− N
)
2N 2 γ
crosses the spectral boundary at which the holonomy eigenvalue density touches the antipodal cut
of S 1 . In four-dimensional lattice gauge theory [18, 15, 16] with the Menotti–Onofri heat-kernel
plaquette action [13] on the body-centered hypercubic (D4 ) lattice [3], the uniform all-rank theorem
of [8] established unconditional infinite-volume Gibbs uniqueness, an O(N ) spectral gap, and a
strictly positive temporal mass gap simultaneously for every N ≥ 2 on the logarithmic window
1
1
≈ 0.0927 < γDK , that uniform all-rank window lies strictly
γ ∈ (0, 2(ln N +47/10)
]. Because 2(ln 2+4.7)
below γDK for every rank N ≥ 2.
This motivates a sharp constructive problem in four-dimensional interacting lattice Yang–Mills
theory at fixed lattice spacing a = 1: For which finite ranks N ≥ 2 can one establish unconditional infinite-volume Gibbs uniqueness, a volume-uniform Hilbert–Schmidt spectral gap, exponential
correlation decay, and a strictly positive temporal mass gap strictly beyond γDK = 1/π 2 , with zero
character-expansion truncation, zero numerical seeds, and zero multidimensional box subdivisions?
We answer this constructively across all nine consecutive gauge groups SU(2), SU(3), . . . , SU(10)
through a unified, completely self-contained analytic framework combining five interlocking mechanisms:
1. Bakry–Émery–Lichnerowicz Mode-Split Pieri Hypercontractivity (Lemma 2.1 and TheN (N 2 −1)
orem 2.2): exact curvature-dimension log-Sobolev constant ρHS
LSI = 2(N 2 −2) [1], zero-subtraction
factorized infinite-irrep tails beyond Dynkin level Lcut , exact integer Pieri L2k moments [9, 5],
exact real-trace moments m4 , m6 , and a one-sided Z2 -parity Conditioned-Jensen background floor
Zbg,min ≥ 0.87237.
2. Universal Zero-Box 1-Triple Second Weingarten Bounds (Lemma 3.1): uniform-in-staples
L2 (g1 ) bounds f4,L2 (N ) and y4,L2 (N ) via the exact second Weingarten formula [17, 4] (with a
self-contained Schur–Weyl SU(4) determinant bound ∥XχF ∥6L6 ≤ 12 ).
3. Exact Irrep-Split Operator-Norm Duality, Partial-Trace Schur Bounds, and Dedicated
(rem, drem , F ) Lemma (Lemmas 3.2–3.3): extracting {adj, Sym2 , Λ2 } cleanly above the exact
third Casimir floor λfree
3 (N ) while bounding all higher-order channels explicitly in closed form via
two-exponent Hölder binomial–parity envelopes.
4. Unified Courant–Fischer 2 × 2 Block Witten–Laplacian Spectral Gap for All N ≥ 2
(Theorem 3.4(b)): replacing Holley–Stroock completely across every rank N ≥ 2, including
SU(2) (exact S 3 fourth-moment
off-diagonal norm) and SU(3)
√
p (exact Levi-Civita adjugate
diagonal shift δ1 (3) = CV / 3 and second-Weingarten βoff (3) = 19/12 CV ), paired with optimal
C4,4 (N ) ∈ {2, 3, 72 } Taylor–Bernstein and Bhatia–Davis Z2 tilt compression (Theorem 3.4(c)).
5. Self-Contained Glauber Semigroup Contraction, Coupling Monotonicity, and D4
Midpoint Geometry (Proposition 4.1, Lemma 4.2, Theorem 4.3): complete inline proofs
of global HS spectral gap, exponential covariance decay with explicit ℓ1 -Lipschitz seminorm,
2


surface-area-free geodesic boundary sensitivity, monotonicity across all γ ∈ (0, γ0 ], and exact D4
temporal midpoint step |m0 (e) − m0 (e′ )| ≤ 1.

Version 2 Scientific-Integrity Revision and Erratum Notice
This Version 2 supersedes Version 1 (arr:version:faf9b77a-1de6-4fbd-b4b6-1f1f5d26ecbf) and
transparently corrects every material defect and self-containedness gap identified during independent
audit:
1. Retraction of v1 Holley–Stroock gap for N ∈ {2, 3} (MO #1): Version 1 applied Holley–
Stroock [11] for N ∈ {2, 3} with exponent H̄1,∞ + H̄rem,osc instead of osc(H1,i ) + H̄rem,osc ≤
2H̄1,∞ + H̄rem,osc . Because H1,i (−U ) = −H1,i (U ) on SU(2) and A = diag(1, −1, 0) on SU(3)
attains osc(Re Tr(U A)) = 4 = 2∥ Re Tr(U A)∥L∞ (at U± = diag(±1, ∓1, −1) ∈ SU(3)), the factor
of 2 is sharp and unavoidable under Holley–Stroock (unlike T12 , the normalization Zi cancels
in the Rayleigh quotient). Restoring 2H̄1,∞ invalidates v1’s N ∈ {2, 3} gap bounds, breaks
HS,corr
3
23
αW1 < 1 under Holley–Stroock at SU(2), γ = 25
(αW
≈ 1.0719 > 1) and SU(3), γ = 200
1
HS,corr
(αW
≈ 1.0943 > 1), and invalidates v1’s global λ∞,min ≥ 1.10316. In Version 2, we extend
1
the exact Courant–Fischer 2 × 2 block Witten–Laplacian gap to N = 2 and N = 3, eliminating
Holley–Stroock across all ranks N ≥ 2: this recovers and strictly strengthens both benchmarks
3
23
(αW1 ≤ 0.65301 at SU(2), 25
and αW1 ≤ 0.50938 at SU(3), 200
), raises the global gap at γ0 to
31
λ∞,min ≥ 1.28810, and pushes the certified super-DK frontier to 250
= 1.2238γDK for SU(2) and
59
=
1.1646γ
for
SU(3)
(Table
4).
DK
500
2. Repair of Ȳ1,rem and complete closed-form Y -channel definitions (MO #2): Version 1
P P
(1)
erroneously printed +6r3,dR,L2 inside Ȳ1,rem and omitted closed-form definitions of ′ , ′′ , ΦF ,
(1)

Φrem , and Ȳbg . Version 2 removes the invalid 6r3,dR,L2 formula from Ȳ1,rem , proves Lemma 3.3
bounding the (ro6 = 1, s = 0) (rem, drem , F ) integral across all irreps in rem via hypercontractive
√
Parseval √
duality plus generalized Hölder, fixes the N = 2 leading constant ℓ′1 (2) = 2 c2F (v1
printed 2 2 c2F ), and states every single expansion symbol and omitted index pair in closed form
inside Theorem 3.4(a).
3. Additional proofs, monotonicity, D4 geometry, and standalone artifacts: Version 2 adds
the explicit +frtail (τ )z Lcut +1 term inside Theorem 2.2(a), proves ∥XχF ∥6L6 ≤ 12 < 6 for N = 4
in Lemma 3.1, restricts the Witten–Laplacian Rayleigh quotient explicitly to the real subspace
H1,R , proves exact optimality of C4,4 (N ) = 3 (N = 3 and N ≥ 5) and C4,4 (4) = 72 across all H1,R ,
proves coupling monotonicity across γ ∈ (0, γ0 ] (Proposition 4.1), proves the exact D4 midpoint
step |m0 (e) − m0 (e′ )| ≤ 1 distinguishing spatial-slice versus general local supports (Lemma 4.2),
inlines the full Glauber spectral-gap and surface-area-free boundary proofs (eliminating opaque
reliance on [8]), includes SU(2) and ∥∆∥L8 explicitly in Table 1, replaces mpmath.iv with a pure
Python standard-library 256-bit exact dyadic rational interval certifier (AST_AUDIT = (0, 0,
0)), expands the Lean 4.36.0 core from 5 to 54 audited zero-sorry/zero-choice theorems, and
adds a verbatim SHA-256 certificate manifest (Table 6).

2

Hilbert–Schmidt Geometry and Mode-Split Pieri–Lichnerowicz
Envelopes

Let G = SU(N ) (N ≥ 2) carry the bi-invariant Hilbert–Schmidt Riemannian metric ⟨X, Y ⟩HS =
2 −1
Tr(X ∗ Y ) = − Tr(XY ) on su(N ), with orthonormal basis {Ta }N
a=1 , normalized Haar measure dU ,
PN 2 −1 2
and Laplace–Beltrami operator ∆HS = a=1 Ta , which acts on each irreducible character χR via
−∆HS χR = C2HS (R)χR . For an irreducible representation R with Dynkin labels a = (a1 , . . . , aN −1 ) ∈
P −1
−1
ZN
and partition λr = N
j=r aj (λN = 0), its dimension, scaled Casimir, and single-generator
≥0
operator norm are given explicitly by
λi − λj + j − i
dR =
,
j−i
1≤i<j≤N
Y

N
X

S2
C2HS (R) =
λi (λi + N + 1 − 2i) − 1 ,
N
i=1
3

s

opR =

S2 −

S12
, (1)
N


N
2
where S1 = N
i=1 λi , S2 =
i=1 λi , and opR := sup∥X∥HS =1 ∥ρR (X)∥op . Indeed, any X ∈ su(N )
P
P
with ∥X∥HS = 1 is conjugate to i diag(h1 , . . . , hN ) with hj = 0 and h2j = 1; the eigenvalues of
−iρR (X) are ⟨µ, h⟩ over weights µ of R, whose maximum over theqconvex hull of the Weyl orbit

P

P

SN · λ is achieved at an extreme weight and equals ∥λ − SN1 1∥2 = S2 − S12 /N . For even N , the
central element −I ∈ SU(N ) acts on R by (−1)S1 , defining the Z2 -parity par(R) := S1 mod 2.
At ’t Hooft coupling γ > 0, set t := 2N1 γ and define the Menotti–Onofri heat-kernel plaquette
weight [13]
X
HS
Kt (U ) :=
dR e−t C2 (R) χR (U ) = 1 + ∆F (U ) + ∆rem (U ),
(2)
\)
R∈SU(N
HS
2
where cR := e−t C2 (R) , cF = e−t(N −1)/N , and ∆F (U ) = 2cF χF (U ) for N = 2 (since F ∼
= F̄ ) while
∆F (U ) = N cF (χF (U ) + χF (U )) = 2N cF Re Tr(U ) for N ≥ 3. Note that Kt (U ) > 0 everywhere on
SU(N ) as the transition density of Brownian motion on the compact Lie group SU(N ) at time t > 0.

Lemma 2.1 (Bakry–Émery–Lichnerowicz Hypercontractivity and Exact Moments). Let N ≥ 2 and
d = N 2 − 1 = dim SU(N ).
(a) Since RicHS = N2 gHS on SU(N ), the Bakry–Émery–Ledoux curvature-dimension CD( N2 , d)
log-Sobolev inequality [1, Thm. 5.7.4] holds with constant
ρHS
LSI (SU(N )) ≥

d
N
N (N 2 − 1)
N
·
=
> .
2
d−1 2
2(N − 2)
2

(3)
2

−2
By Gross’s hypercontractivity theorem [10], for every q ≥ 2 with sq := ln(q−1)
= NN
ln(q−1),
(N 2 −1)
2ρHS
LSI

one has ∥esq ∆HS f ∥Lq ≤ ∥f ∥L2 for all f ∈ L2 (SU(N )). In particular, for every irrep R and
q ≥ 2, ∥χR ∥Lq ≤ exp(sq C2HS (R)), and on the fundamental sector ∥χF ∥Lq ≤ (q − 1)θN with
2
θN := NN−2
2 .
R
(b) For N ≥ 3, the exact even real-trace moments m2k (N ) := SU(N ) (χF + χ̄F )2k dU satisfy

(

m4 (N ) =

14,
12,

N = 4,
N ̸= 4,

m6 (N ) =



130,




168,

122,






120,

N = 3,
N = 4,
N = 6,
N = 5 or N ≥ 7,

(4)

and for any X ∈ su(N ) with ∥X∥HS = 1, ∥X∆F ∥4L4 ≤ N 4 c4F w4 (N ) with w4 (4) = 37
40 and
1/(2k)

w4 (N ) = N12
̸ 4. For N = 2, ∥∆F ∥L2k = 2cF Ck
with Catalan number Ck =
2 −1 for N =

1 2k
k+1 k .
(c) For the adjoint character χadj = |χF |2 − 1: ∥χadj ∥4L4 = 9 (N ≥ 4), ∥χadj ∥6L6 = 265 (N ≥
6), and ∥χadj ∥Lm ≤ (m!)1/m + 1 for all N ≥ 3, m ≥ 2; for N = 2, the spin-1 character
χadj (θ) = sin(3θ)/ sin θ has exact SU(2) Haar moments ∥χadj ∥4L4 = 3 and
∥χadj ∥6L6 = 15.
R
r
For every fundamental exterior power Λ (2 ≤ r ≤ ⌊N/2⌋) and k ≥ 2, SU(N ) |χΛr |2k dU =
P
2
2
ℓ(λ)≤N mΛr ,k (λ) is exact by Pieri’s column-addition rule [9], and for Sym the U(∞) transpose
P
sum λ mΛ2 ,k (λ)2 is an exact upper bound.
Proof. Part (a) follows directly from RicHS = N2 gHS and [1, Thm. 5.7.4], since sq C2HS (F ) =
N 2 −2 N 2 −1
ln(q − 1) = θN ln(q − 1). For (b), expanding (χF + χ̄F )2k gives base U(N ) conN (N 2 −1) N
tributions 6 · 2 = 12 (2k = 4) and 20 · 6 = 120 (2k = 6). Extra det(U ) = 1 terms arise iff
N | (j − (2k − j)): at 2k = 4, χ4F + χ̄4F adds 2 · 1 = 2 iff N = 4; at 2k = 6, χ6F + χ̄6F adds
2 · 5 = 10 for N = 3 (the 5 standard Young tableaux of shape (2, 2, 2)) and 2 · 1 = 2 for N = 6, while
6(χ5F χ̄F + χF χ̄5F ) adds 2 · 6 · 4 = 48 for N = 4 (the 4 standard Young tableaux of shape (2, 1, 1, 1)),
giving
120 + 48 = 168. For X∆F = N cF (Tr(U X) − Tr(XU ∗ )), the (2, 2) second-Weingarten term [17]
R
4
∗ 4
is 6 | Tr(U X)|4 dU = N 26−1 (2∥X∥4HS − N2 Tr((X ∗ X)2 )) ≤ N12
2 −1 ; at N = 4, Tr(U X) + Tr(XU )
4


1
37
adds
2 Re det(X) ≤ 2(∥X∥2HS /4)2 = 18 , giving 12
15 + 8 = 40 . For (c), Diaconis–Shahshahani [5] gives
R
2j
|χF | = j! for j ≤ N (and ≤ j! for all j, N ), yielding the derangement numbers !4 = 9 (N ≥ 4),
!6 = 265 (N ≥ 6), and ∥χadj ∥Lm ≤ (m!)1/m + 1 by Minkowski. For N = 2, (sin 3θ/ sin θ)4 and
(sin 3θ/ sin θ)6 integrate against π2 sin2 θ dθ to 3 and 15 directly via Clebsch–Gordan multiplicities
12 + 12 + 12 = 3 (1 ⊗ 1 = 0 ⊕ 1 ⊕ 2) and 12 + 22 + 32 + 12 = 15 (1⊗3 = 0 ⊕ 1⊕3 ⊕ 2⊕2 ⊕ 3). For
(Λr )⊗k , every U(N ) summand has the same box count kr, so SU(N ) restriction is isometric; for
Sym2 , Young diagram transposition λ 7→ λ′ identifies U(∞) multiplicities of (Sym2 )⊗k with (Λ2 )⊗k ,
P
and keeping diagrams with > N rows only increases m(λ)2 .

Theorem 2.2 (Mode-Split Pieri–Lichnerowicz Envelopes and One-Sided Z2 Floor). Fix N ≥ 2,
t = 2N1 γ > 0, and Dynkin-level cutoff Lcut ≥ 4.
P −1
(a) Zero-subtraction factorized infinite-irrep tails. Write L(a) := N
r=1 ar , wr := r(N − r),
Kex := max(Lcut + 2, 7), k0 := Kex + 1, and
d(kωr ) =

r
Y
(N − r + j + k − 1)!(j − 1)!
j=1

(N − r + j − 1)!(j + k − 1)!

.

ar

−1
N −1 N
Since dR (a) ≤ N
and the inverse Cartan matrix Grs = min(r, s) −
r=1 d(ar ωr ) ≤
r=1
r
P
N −1
rs
HS
2
r=1 wr (ar + ar /N ), for any rate τ > 0 define the single-axis
N > 0 satisfies C2 (a) ≥
P
2 −τ wr (k+k2 /N ) z k , the single-axis tail
cut
truncated polynomial fr (z) := L
k=0 d(kωr ) e

Q

Q

K
ex
X

frtail (τ ) :=

2 −τ wr (k+k2 /N )

d(kωr ) e

N 2k0
exp(−τ wr (k0 + k02 /N ))
r

+

1 − qr (τ )

k=Lcut +1

whenever qr (τ ) := Nr

2

9
0 +1
exp − τ wr (1 + 2kN
) < 10
, and the augmented nonnegative polynomial


f˜r (z; τ ) := fr (z) + frtail (τ ) z Lcut +1 .

(5)

Q −1 ˜
Multiplying the N − 1 augmented polynomials N
r=1 fr (z; τ ) and summing all coefficients
of powers z m with m > Lcut without subtraction gives an explicit upper bound F(τ ) ≥
P
2 −τ C2HS (a) covering every multi-index a with L(a) > L
cut (whether or not
L(a)>Lcut dR (a) e
some single coordinate satisfies ar > Lcut ). Setting TA0 (t) := F(t), TB 2 (2t) := F(2t), and—
0
1 7
, 50 } with d = N 2 − 1—
using xp e−εx ≤ (p/(εe))p for x ≥ 0 over ε/τ ∈ { 20
 1 1/2
1
TA1 (t) := √ min
F(t − ε),
d ε/t 2εe
1
1
F(2t − ε),
TB 2 (2t) := min
1
d ε/(2t) εe

1
F(t − ε),
ε/t εe
 2 2
TB 2 (2t) := min
F(2t − ε),
lap
ε/(2t) εe
TAlap (t) := min

the six remainder norms of ∆rem satisfy
A0 := ∥∆rem ∥L∞ ≤ TA0 (t) +

X

d2R cR ,

rem, L≤Lcut

B02 := ∥∆rem ∥2L2 ≤ TB 2 (2t) +
0

X

d2R c2R ,

rem, L≤Lcut

A1 :=

sup

∥X∥HS =1

∥X∆rem ∥L∞ ≤ TA1 (t) +

X

d2R min opR ,

rem, L≤Lcut

B12 := ∥X∆rem ∥2L2 ≤ TB 2 (2t) +

X

d2R

1

rem, L≤Lcut

Alap := ∥∆HS ∆rem ∥L∞ ≤ TAlap (t) +

C2HS (R) 2
cR ,
d

X

d2R C2HS (R)cR ,

rem, L≤Lcut
2
Blap
:= ∥∆HS ∆rem ∥2L2 ≤ TB 2 (2t) +
lap

X
rem, L≤Lcut

5

d2R C2HS (R)2 c2R .

q

C2HS (R)/d cR ,


(b) Mode-split Lq envelopes. Let TN := {adj}∪({Sym2 } if N ≥ 3)∪{Λr : 2 ≤ r ≤ ⌊N/2⌋}, where
each representative R ∈ TN represents its conjugation orbit {R, R̄} of multiplicity mR ∈ {1, 2}
(mR = 1 iff R ∼
= R̄). For every q ∈ {3, 4, 5, 6, 7, 8, 10, 12, 14}, splitting ∆rem = ∆T + ∆rest yields
∥∆rem ∥Lq ≤ min

 X

2/q

1−2/q

αR,q dR cR + min ∥∆rest ∥L2 ∥∆rest ∥L∞ , ∥e−sq ∆HS ∆rest ∥L2 ,


R∈TN

∥e

−sq ∆HS

(6)


∆rem ∥L2 ,

where αR,q := mR χex
at q = 4 for non-self-conjugate R ∈ {Sym2 , Λ2 } (mR = 2)
R,q in general, and
R 4
R
whenever N ∤ 8 (so RN -ality forbids χR and χ3R χ̄R ), we use the exact conjugate-pair identity
ex
∥χR + χ̄R ∥L4 = (6 |χR |4 )1/4 , i.e., αR,4 := 61/4 χex
R,4 . Here χR,q is the minimum over Riesz–
Thorin log-convex interpolations of the exact Pieri and derangement moments in Lemma 2.1(c)
1
and exp(sq C2HS (R)), and the shifted norms ∥e−sq ∆HS ∆rest ∥L2 are active whenever t − sq > 25
with factorized tail F(2(t − sq )). Analogous bounds hold for ∆HS ∆rem , X∆rem , Kt , and (for
even N ) the Z2 -odd sub-sum ∆odd .
(c) One-sided Z2 Conditioned-Jensen
background floor. Set V2 := ∥∆F ∥2L2 + ∥∆rem ∥2L2
R
Q8
a
and Zbg (g2 , . . . , g8 ) := SU(N ) k=2 Kt (U0 gk ) dU0 . For a, θ ∈ (0, 1), define ca := a−1−ln
and
(1−a)2
zN := 12 for even N (zN := 1 for odd N ). Let
µ̄a := min


min

q∈{2,4,6,8,10,12}

 ∥∆∥ q q
L

1−a

,

inf

θ∈(0,1)

h

zN min
q1

 ∥∆ ∥ q1 q1
F L

θ(1 − a)

+ min
q2

 ∥∆ ∥ q2
rem L

(1 − θ)(1 − a)

q2 i

.

(7)
Whenever 7µ̄a < 1, set µG := 1 − 7µ̄a and Lpen := minp∈{2,4,6,8,10,12} (6µ̄a )(p−1)/p ∥∆∥Lp . Then
uniformly for all (g2 , . . . , g8 ) ∈ SU(N )7 ,
−ca V2 − Lpen
Zbg (g2 , . . . , g8 ) ≥ Zbg,min := µG exp 7
µG


> 0.

(8)

2

2 −τ wr (k+k /N ) z k evaluated at z = 1 is termwise
Proof. For (a), each single-axis series ∞
k=0 d(kωr ) e
k
dominated by f˜r (1; τ ), because for k ≥ k0 , d(kωr ) ≤ N and the exponent increment from

P

r

9
0 +1
k to k + 1 is at least τ wr (1 + 2kN
), giving geometric ratio ≤ qr (τ ) < 10
. Any multi-index
P
a = (a1 , . . . , aN −1 ) with L(a) > Lcut contributes to a term of degree r min(ar , Lcut + 1) > Lcut in
QN −1 ˜
r ≥ Lcut + 1 (so the
r=1 fr (z; τ ): either every ar ≤ Lcut (so the degree is L(a) > Lcut ) or some a
q

degree is ≥ Lcut + 1 > Lcut ). The gradient bound ∥XχR ∥L∞ ≤ dR min(opR , C2HS (R)/d) follows
from |XχR (U )| = | Tr(ρR (U )ρR (X))| ≤ dR ∥ρR (X)∥op and Cauchy–Schwarz against ∥ρR (X)∥2HS =

dR C2HS (R)
. Part (b) follows from Lemma 2.1(a),(c) and Riesz–Thorin interpolation. For (c), set Bk :=
d
T
{U0 : Kt (U0 gk ) < a} and Ggood := 8k=2 Bkc . On Bk , ∆k < −(1 − a), so either ∆F,k < −θ(1 − a) or

∆rem,k < −(1−θ)(1−a); for even N , ∆F (−U ) = −∆F (U ) is symmetric under Haar measure, yielding
the exact factor zN = 12 in (7). Hence P(Gcgood ) ≤ 7µ̄a and P(Ggood ) ≥ µG . Since Kt > 0 everywhere,
P8 R
restricting to Ggood and applying Jensen’s inequality gives Zbg ≥ µG exp(µ−1
k=2 Ggood ln(1 +
G
2
2
∆k ) dU0 ). On Ggood
, ln(1 + ∆k ) ≥ ∆k − ca ∆k (since u 7→
(ln(1 + u) −R u)/u isR increasing on
R
R
(−1, ∞)). Because ∆k = 0 and ∆k < 0 on Bk , we have Ggood ∆k = − Bk ∆k − Gc \Bk ∆k ≥
R

∆k ≥ −Lpen by Hölder (as P(Gcgood \ Bk ) ≤ 6µ̄a ), while
good \Bk

− Gc

good

R

2
Ggood ∆k ≤ V2 . Summing over

k = 2, . . . , 8 proves (8).

3

Zero-Box Weingarten Contraction and Unified Witten–Laplacian
Gap

On the four-dimensional D4 lattice D4 = {x ∈ Z4 : x0 + x1 + x2 + x3 ≡ 0 (mod 2)}, every vertex
has 24 nearest neighbors ±eµ ± eν (0 ≤ µ < ν ≤ 3). Partitioning E(D4 ) = E0 ⊔ E1 ⊔ E2 into
three equivalent 8-regular color classes—Color 0: ±e0 ± e1 , ±e2 ± e3 ; Color 1: ±e0 ± e2 , ±e1 ± e3 ;
6


Color 2: ±e0 ± e3 , ±e1 ± e2 —ensures that every triangular plaquette has exactly one edge of each
color and no two Color-0 edges share a plaquette [3]. On any Color-0 star-closed finite volume
dyn
Λ ⊂ D4 , let E12 (Λ) = E12
(Λ) ⊔ ∂Λ denote the dynamical and frozen boundary Color-1, 2 links.
Integrating out all independent Color-0 links e0 ∈ E0 (Λ) yields the exact decimated Gibbs measure
Q
dµξΛ ∝ exp(−Hdec (U12 )) i∈E dyn dUi with
12

Hdec (U12 ) = −

X

ln Ze0 (U12 ),

Ze0 (U12 ) =

e0 ∈E0 (Λ)

Z

8
Y

SU(N ) k=1

Kt (Ue0 ge0 ,k ) dUe0 ,

(9)

where each Color-0 link e0 belongs to 8 triangular plaquettes with opposite two-link staples
dyn
ge0 ,1 , . . . , ge0 ,8 , and each dynamical link i ∈ E12
(Λ) belongs to 8 Color-0 stars. Within each
star containing i in staple g1 = Ui s1 , link i shares its own staple with 1 other link (8 same-staple
ordered incidences) and interacts with the 14 links in the other 7 staples g2 , . . . , g8 (8 × 14 = 112
different-staple ordered incidences, totaling 120 = 8 + 112).
For a single starR e0 containing link i in staple g1 , decompose ZRe0 = Zbg + Z1,F (g1 ) + Z1,rem (g1 ),
Q
Q
where Z1,F (g1 ) := ∆F (U0 g1 ) 8k=2 Kt (U0 gk ) dU0 , Z1,rem (g1 ) := ∆rem (U0 g1 ) 8k=2 Kt (U0 gk ) dU0 ,
xF := Z1,F /Zbg , and xrem := Z1,rem /Zbg .
Lemma 3.1 (Universal Zero-Box 1-Triple Second Weingarten Bounds). Let N ≥ 2, let g2 , g3 , g4 ∈
SU(N ) be arbitrary, and let X ∈ su(N ) satisfy ∥X∥HS = 1.
(a) For N = 3 and all N ≥ 5, uniformly over (g2 , g3 , g4 ) ∈ SU(N )3 ,
Z
SU(N )

Z
SU(N )

∆F (U0 g1 )

4
Y

∆F (U0 ga ) dU0

a=2

∆F (U0 g1 ) (Xg2 ∆F (U0 g2 ))

4
Y

L2 (g1 )

(10)
≤ y4,L2 (N ) :=

∆F (U0 ga ) dU0

a=3

√
6 2 N 3 (N 2 + 1) 4
≤ f4,L2 (N ) :=
cF ,
N2 − 1

L2 (g1 )

f4,L2 (N )
√
.
N

(11)

√
(b) For N = 4, the det(U0 ) = 1 channel adds at most f4,det := 128 6 c4F to (10) and at most
y4,det := 128 · 181/6 c4F < f4,det to (11), using the exact Schur–Weyl derivative bound ∥XχF ∥6L6 ≤
1
6
2 < 6 = ∥χF ∥L6 .
√
√
(c) For N = 2, the corresponding uniform bounds are f4,L2 (2) := 8 5 c4F and y4,L2 (2) := 4 10 c4F .
Proof. For (a), write ∆F (U0 ga ) = N cF (Tr(U0 ga ) + Tr(ga∗ U0∗ )). For N ̸= 4 (N ≥ 3), only (2, 2)balanced terms survive Haar integration (since 4 < N for N ≥ 5, and 4 ̸≡ 0 (mod 3) for N = 3). PairP
ing Tr(U0 g1 ) with a ∈ {2, 3, 4} and conjugating {b, c} = {2, 3, 4} \ {a} gives 2 Re a I(g1 ; ga , gb , gc ),
where by the exact second Weingarten formula [17, 4]
I(g1 ; ga , gb , gc ) =

1
N2 − 1

h

Tr(g1 gb∗ ) Tr(ga gc∗ ) + Tr(g1 gc∗ ) Tr(ga gb∗ )
−

i
1
1
Tr(g1 gb∗ ga gc∗ ) −
Tr(g1 gc∗ ga gb∗ ) .
N
N

Since ∥ Tr(g1 W )∥L2 (g1 ) = √1N ∥W ∥HS = 1 for every unitary W and | Tr(ga gc∗ )| ≤ N , Minkowski gives
2

+1)
∥I∥L2 (g1 ) ≤ N2(N
. Since Tr(g1 M ) ⊥ Tr(g1 M ) in L2 (SU(N )) for N ≥ 3, ∥2 Re Tr(g1 M )∥L2 =
(N 2 −1)
√
4
2∥ Tr(g1 M )∥L2 ; summing over 3 choices of a and multiplying by (N c√
F ) proves (10). Differentiating
g2 7→ g2 esX at s = 0 replaces one factor of N by | Tr(g2 Xgc∗ )| ≤ N (when a = 2) or replaces
∥ Tr(g1 g2∗ )∥L2 = 1 by ∥ Tr(g1 Xg2∗ )∥L2 = N −1/2 (when b = 2 or c = 2), shrinking every term by N −1/2
and proving (11).
Q
For (b) (N = 4), the extra Tr(U0 g1 ) 4a=2√Tr(U0 ga ) plus conjugate adds at most 2(4cF )4 ·
Q
4
1
4
3
4
2
4 ∥ a=2 Tr(U0 gRa )∥L2 (U0 ) ≤ 128cF ∥χF ∥L6 = 128 6 cF , since convolution with χF has L -operator
norm 1/4 and |χF |6 = 6. For the differentiated channel, expand Tr(U X)3 via Schur–Weyl on

7


(C4 )⊗3 = λ⊢3 Vλ⊕mλ with (m(3) , m(2,1) , m(1,1,1) ) = (1, 2, 1) and (d(3) , d(2,1) , d(1,1,1) ) = (20, 20, 4).
Because 3 < 4, no two distinct U(4) irreps of box count 3 differ by a power of det(U ), so Peter–Weyl
orthogonality on SU(4) is identical to U(4) and yields
L

Z
SU(4)

| Tr(U X)|6 dU =

X m2

λ

d
λ⊢3 λ

∥ρλ (X ⊗3 )∥2HS ≤

X m2

λ

d
λ⊢3 λ

∥X∥6HS =

1
4
1
1
+
+ = < 6,
20 20 4
2

(12)

where we used ∥ρλ (X ⊗3 )∥HS ≤ ∥X ⊗3 ∥HS = ∥X∥3HS = 1. Hence ∥XχF ∥L6 ≤ (1/2)1/6 < 61/6 =
∥χF ∥L6 , and Hölder gives 128c4F ∥XχF ∥L6 ∥χF ∥2L6 ≤ 128 · (1/2 · 36)1/6 c4F = 128 · 181/6 c4F < f4,det .
√
√
√
For (c) (N = 2), ∥χF ∗ Ψ∥L2 ≤ 12 ∥Ψ∥L2 and ∥χF ∥3L6 = 5 give (2cF )4 25 = 8 5 c4F . For the
√
derivative, X ∈ su(2) with ∥X∥HS = 1 satisfies X̃ := 2 X ∈ SU(2) (up to the factor i, since X
1/6
is conjugate to √i2 σ3 ), so | Tr(U0 g2 X)| = √12 |χF (U0 g2 X̃)| in distribution, yielding ∥XχF ∥L6 = 5√2
√
1/6
and (2cF )4 · 21 · 5√2 · 52/6 = 4 10 c4F .
Lemma 3.2 (Exact Irrep-Split Operator-Norm Duality and Schur r = 3 Bounds). Let N ≥ 2,
p0 ≥ 2 with conjugate exponent p′0 = p0 /(p0 − 1), and tp0 := t − sp0 (t2 := t).
′
(a) Hypercontractive Parseval duality. For every Ψ ∈ Lp0 (SU(N )),
∥∆F ∗ Ψ∥L2 ≤ dF,dual (p0 )∥Ψ∥ p′0 ,

dF,dual (p0 ) := cF (p0 − 1)θN (cF if p0 = 2),

L

(13)

∥∆rem ∗ Ψ∥L2 ≤ drem,dual (p0 )∥Ψ∥ p′0 ,

drem,dual (p0 ) := min ∥∆rem ∥Lp0 , e

L

−tp0 λfree
2


, (14)

∥(X∆rem ) ∗ Ψ∥L2 ≤ dg,rem,dual (p0 )∥Ψ∥ p′0 , dg,rem,dual (p0 ) := min ∥X∆rem ∥Lp0 , M1 (tp0 ) ,
L
(15)


where the second branches of (14)–(15) are active whenever tp0 > 0, λfree
is the second smallest
2
2(N +1)(N −2)
free
nonzero Casimir (
for N ≥ 4, 6 for N = 3, 4 for N = 2), λ3 is the exact Casimir
N
−3)
2
floor outside {0, F, F̄ , adj, Sym , Sym2 , Λ2 , Λ2 } ( 3(N +1)(N
for N ≥ 6, 64
N
5 for N = 5 attained
20
15
at ω1 + ω3 of dim 45, 8 for N = 4, 3 for N = 3, 2 for N = 2), and
M1 (τ ) := max


max

R∈{adj,Sym2 ,Λ2 }∩rem

HS

opR e−τ C2 (R) ,

√


x∗ e−τ x∗ ,

1
x∗ := max λfree
3 , 2τ . (16)


(b) Exact r = 3 Schur-projector bounds. Let SN := {adj} (N = 2), {adj, Sym2 } (N = 3),
and {adj, Sym2 , Λ2 } (N ≥ 4), with multiplicity mR = 1 (N = 2) and mR = 2 (N ≥ 3). Set
wR := mR (N cF )2 dR cR . Then uniformly over g2 , g3 ∈ SU(N ) and ∥X∥HS = 1, the degree-3
cross-convolutions with two fundamental factors and one remainder factor satisfy
r3,∞ :=

X

r3,L2 :=

wR ,

R∈SN

r3,dF :=

X
R∈SN

r3,lap :=

X

X
R∈SN

w
√R
dR

s

N −1
,
N

wR C2HS (R),

r3,dR,∞ :=

X

w
√R ,
dR

(17)

wR min opR ,

q

C2HS (R) ,


R∈SN

r3,dR,L2 :=

R∈SN

X
R∈SN

 op

wR min √

R

dR

s

,

C2HS (R) 
,
dR (N 2 − 1)

bounding
respectively:
R
R
• ∥ R ∆rem,1 ∆F,2 ∆F,3 ∥L∞ ≤ r3,∞ and ∥ (X∆rem,1 )∆F,2 ∆F,3 ∥L∞ ≤ r3,dR,∞ ;
• ∥ (∆HS
∆
)∆ ∆ ∥ ∞ ≤ r3,lap ;R
R rem,1 F,2 F,3 L
• both ∥ R ∆F,1 ∆F,2 ∆rem,3 ∥L2 (g1 ) and ∥ ∆rem,1
∆F,2 ∆F,3 ∥L2 (g1 ) by r3,L2 ;
R
• both ∥ R ∆F,1 (X∆F,2 )∆rem,3 ∥L2 (g1 ) and ∥ R ∆rem,1 (X∆F,2 )∆F,3 ∥L2 (g1 ) by r3,dF ;
• both ∥ ∆F,1 (X∆rem,2 )∆F,3 ∥L2 (g1 ) and ∥ (X∆rem,1 )∆F,2 ∆F,3 ∥L2 (g1 ) by r3,dR,L2 .
8

(18)


Proof. Part (a) follows from Peter–Weyl diagonalization of convolution
q together with Lemma 2.1(a),
√ −τ x
1
since x 7→ xe
is decreasing on [ 2τ , ∞) and ∥ρR (X)∥op ≤ C2HS (R) (as ρR (X)∗ ρR (X) ≤
P
− a ρR (Ta )2 = C2HS (R)IR ). For (b), by Schur orthogonality of
F ⊗ F = Sym2 ⊕ Λ2 and F ⊗ F̄ =
R
∗
∗
1 ⊕ adj, setting h1 = g3 g1 and h2 = g3 g2 gives IR (g1 ) := χF (U0 g1 )χF (U0 g2 )χ̄R (U0 g3 ) dU0 =
1
dR Tr(PR (h1 ⊗ h2 )) (and analogously for adj on F ⊗ F̄ ). Immediately |IR | ≤ 1, proving r3,∞ , r3,dR,∞ ,
and r3,lap . For theR L2 (g1 ) norms:
• For JR (g1 ) := χR (U0 g1 )χ̄F (U0 g2 )χ̄F (U0 g3 ) dU0 = d1R TrR (ρR (g1 )PR (g2∗ ⊗ g3∗ )PR ), Peter–Weyl
gives ∥JR ∥2L2 (g1 ) = d13 ∥PR (g2∗ ⊗ g3∗ )PR ∥2HS ≤ d12 ≤ d1R ; replacing g2 by g2 X (which satisfies
R

∥X∥op ≤

p

R

(N − 1)/N by Cauchy–Schwarz
q on traceless eigenvalues) multiplies by

(N − 1)/N ;

p

differentiating g1 multiplies by min(opR , C2HS (R)/(N 2 − 1)).
• For IR (g1 ) = d1R Tr(h1 M ) with M = Tr2 (PR (I ⊗ h2 )), explicit trace expansion gives ∥IR ∥L2 (g1 ) ≤
q

1
1
N −1
√1
√
√1
N ≤ dR and ∥Xg2 IR ∥L2 (g1 ) ≤ N N ≤ dR
N for all R ∈ SN .
1
• For Xg3 IR (h1 ) = dR Tr(h1 Tr2 (W )) where W := (I ⊗ h2 )PR ρR (X)∗ PR ∈ End(CN ⊗ CN ), Cauchy–
Schwarz over the N indices of the partial trace yields ∥ Tr2 (W )∥2HS ≤ N ∥W ∥2HS , so

∥Xg3 IR ∥2L2 (g1 ) =

 op2
1
1
C2HS (R) 
2
∗ 2
R
∥
Tr
(W
)∥
≤
∥ρ
(X)
∥
≤
min
,
,
2
R
HS
HS
dR dR (N 2 − 1)
N d2R
d2R

proving r3,dR,L2 with full rigor.
Lemma 3.3 (Rigorous (rem, drem , F ) Channel Bound—Resolution of MO #2). For every N ≥ 2,
all g2 , gk ∈ SU(N ), every X ∈ su(N ) with ∥X∥HS = 1, and every admissible exponent triple
(p0 , pR , pF ) ∈ [2, ∞)3 satisfying p10 + p1R + p1F ≤ 1,
Z

∆rem (U0 g1 ) Xg2 ∆rem (U0 g2 ) ∆F (U0 gk ) dU0

≤ drem,dual (p0 ) ∥X∆rem ∥LpR ∥∆F ∥LpF ,


SU(N )

L2 (g1 )

(19)
where drem,dual (p0 ) is defined in (14). Minimizing (19) over the grid p0 , pR ∈ {2, 3, 4, 6, 8, 10, 12}
(1,dR)
with pF = max(2, ⌈(1 − p10 − p1R )−1 ⌉) ≤ 14 yields the explicit upper bound Φrem (1, 0) covering all
irreps in rem (including Λ2 ⊗ F → Λ3 for N ≥ 6).
Proof. Set Ψ(U0 ) := (Xg2 ∆rem (U0 g2 ))∆F (U0 gk ). Because Kt is real and central, ∆rem (U −1 ) =
∆rem (U ), so the integral equals (∆rem ∗ Ψ)(g1 ). By Lemma 3.2(a) eq. (14), ∥∆rem ∗ Ψ∥L2 (g1 ) ≤
drem,dual (p0 )∥Ψ∥ p′0
with p1′ = 1 − p10 . Since p1R + p1F ≤ p1′ , generalized Hölder’s inequality and
L

(U0 )

0

0

Haar translation invariance yield ∥Ψ∥ p′0 ≤ ∥X∆rem ∥LpR ∥∆F ∥LpF .
L

Theorem 3.4 (Complete Zero-Box Envelopes, Unified Witten–Laplacian Gap for All N ≥ 2, and
Optimal Tilt Compression). Fix N ≥ 2, t = 2N1 γ > 0, and a Color-0 star-closed volume Λ ⊂ D4 .
(a) Two-exponent Hölder binomial–parity envelopes. Let G := {2, 3, 4, 6, 8, 10, 12}. Given a
functional f0 : G → R>0 , integers fc , rc , so ≥ 0, and flags f1 , b1r , b1o ∈ {0, 1}, put nF := fc + f1
and nR := rc + so + b1r + b1o . Define
Π(f0 ; fc , rc , so , f1 , b1r , b1o )
:=

h

min

p0 ,pR ∈G, pF ∈[2,14]∩Z
n
n
1
+ p R + p F ≤1
p
0

R

f0 (p0 ) ∥∆F ∥fLcpF ∥X∆F ∥fL1pF

(20)

F

i

× ∥∆rem ∥rLcpR ∥∆odd ∥sLopR ∥X∆rem ∥bL1rpR ∥X∆odd ∥bL1opR ,
where pR is omitted if nR = 0 and pF is omitted if nF = 0. For even N and odd fc , define the

9


Z2 -parity-projected envelopes


Πpar (f0 , f0odd ; fc , s) := min Π(f0 ; fc , s, 0, 0, 0, 0),
!

Π(f0odd ; fc , s, 0, 0, 0, 0) +


s
Π(f0 ; fc , s − k, k, 0, 0, 0) ,
k

X

1≤k≤s
k odd

ΦF (fc , s) := Πpar
F (fc , s; 0, 0),
(1,dF )

ΦF

(1,dR)

(fc , s) := Πpar
F (fc , s; 1, 0),

ΦF

(fc , s) := Πpar
F (fc , s; 0, 1),

where Πpar
F (fc , s; f1 , b1r ) equals Π(dF,dual ; fc , s, 0, f1 , b1r , 0) for odd N or when (fc + f1 + 1)
is even, and takes the minimum with the odd-number-of-∆odd -factors binomial sum when N
is even and (fc + f1 + 1) is odd (with b1o = 1 as the k = 0 term when b1r = 1). Define
Φrem , Φg,rem , Φlap , Φrem,L2 , Φg,rem,L2 via Πpar using f0 = ∥∆rem ∥L· , ∥X∆rem ∥L· , ∥∆HS ∆rem ∥L· ,
drem,dual , and dg,rem,dual respectively, and define
)
Φ(1,dF
rem (fc , s) := Π(drem,dual ; fc , s, 0, 1, 0, 0),

Φ(1,dR)
rem (fc , s) := Π(drem,dual ; fc , s, 0, 0, 1, 0).

Then uniformly in the 7 exterior staples (g2 , . . . , g8 ):
∥Z1,F ∥L2 (g1 ) ≤ Z̄1,F := ℓ1 + 42r3,L2 + 35f4,L2 +

X
(ro ,s)∈IF

∥Z1,rem ∥L∞ ≤ Z̄1,rem,∞ := 7B02 + 21r3,∞ +

X
(ro ,s)∈Irem

7
ro

!

7
ro

!

!

ro
ΦF (ro − s, s),
s

(21)

!

ro
Φrem (ro − s, s),
s

(22)

√
with ℓ1 (2) = 14c2F , ℓ1 (N ) = 7 2 N c2F (N ≥ 3), Irem := {(ro , s) : 2 ≤ ro ≤ 7, 0 ≤ s ≤
ro } \ {(2, 0)}, and IF := {(ro , s) : 2 ≤ ro ≤ 7, 0 ≤ s ≤ ro } \ ({(2, 1), (3, 0)} ∪ {(2, 0) if N ̸=
3} ∪ {(ro , 0) : ro even, N even}); exact analogues give Z̄1,rem,L2 , Z̄1,rem,g,∞ (multiplied by
√
d for full su(N ) gradient), Z̄1,rem,g,L2 , and Z̄1,rem,lap . For the different-staple derivative
Xg2 Ze0 = Ybg + Y1,F + Y1,rem , setting J := {(ro6 , s) : 1 ≤ ro6 ≤ 6, 0 ≤ s ≤ ro6 }:
∥Y1,F ∥L2 (g1 ) ≤ Ȳ1,F := ℓ′1 + 6(r3,dF + r3,dR,L2 ) + 15y4,L2
+

6
ro6

X
(1)

(ro6 ,s)∈JF

+

!

!

ro6 (1,dF )
ΦF
(ro6 − s, s)
s

6
ro6

X

(ro6 ,s)∈J \{(1,0)}

!

!

ro6 (1,dR)
ΦF
(ro6 − s, s),
s

(23)

∥Y1,rem ∥L2 (g1 ) ≤ Ȳ1,rem := drem,dual (2)B1 + 6r3,dF
+

6
ro6

X

(ro6 ,s)∈J \{(1,0)}

+

6
ro6

X

(ro6 ,s)∈J

!

!

!

ro6 (1,dF )
Φrem (ro6 − s, s)
s

!

ro6 (1,dR)
Φrem (ro6 − s, s),
s

(24)

|Ybg | ≤ Ȳbg := 6(B1,F B0,F + B1 B0 )
+

X

(ro6 ,s)∈Jbg

+

X

2≤ro6 ≤6
0≤s≤ro6

6
ro6

6
ro6

!

10

!

!

ro6
Π(∥X∆F ∥L· ; ro6 − s, s, 0, 0, 0, 0)
s
!

ro6
Π(∥X∆rem ∥L· ; ro6 − s, s, 0, 0, 0, 0),
s

(25)


√
√
(1)
where ℓ′1 (2) = 2 c2F , ℓ′1 (N ) = 2N c2F (N ≥ 3), JF := J \({(1, 1), (2, 0)}∪{(1, 0) if N ̸= 3}∪
{(ro6 , 0) : ro6 odd, N even}), and Jbg := {(ro6 , s) : 2 ≤ ro6 ≤ 6, 0 ≤ s ≤ ro6 } \ ({(2, 0) if N ̸=
3} ∪ {(ro6 , 0) : ro6 even, N even}). Note that (24) explicitly retains (ro6 , s) = (1, 0) in the
(1,dR)
Φrem sum (backed by Lemma 3.3), with zero reliance on r3,dR,L2 . Set x̄F,L2 := Z̄1,F /Zbg,min ,
√
x̄F,∞ := κN x̄F,L2 (κ2 = 2, κN = N 2 for N ≥ 3), x̄rem,∞ := Z̄1,rem,∞ /Zbg,min , and dlo :=
1 − x̄F,∞ − x̄rem,∞ > 0.
(b) Unified Courant–Fischer Witten–Laplacian spectral gap for all N ≥ 2. For any
dyn
dynamical link i ∈ E12
(Λ) and frozen exterior U−i , decompose Hi = H1,i + Hrem,i with
P8
P
H1,i = − s=1 xF,s and Hrem,i = 8s=1 (xF,s − ln(1 + xF,s + xrem,s )). Set H̄1,∞ := 8x̄F,∞ and
H̄rem,osc := 8 −(x̄F,∞ + x̄rem,∞ ) − ln dlo + 2x̄rem,∞


≥ osc(Hrem,i ).

(26)

For every N ≥ 2, define the 2 × 2 block parameters (a1 , dm , βoff , ḡF ) by:
3
free
• N = 2: a1 := λfree
1 (2) = 2 (δ1 = 0), V1,∞ := 4λ1 x̄F,∞ = 6x̄F,∞ , βoff := 6x̄F,L2 , ḡF :=
√
2 x̄F,L2 ;
√
p
free N C , 4λfree x̄
• N ≥ 3:pCtot := 8 N/2 x̄F,L2 , CV := 12 λfree
tot
F,∞ ),
1
1 Ctot , V1,∞ := min(λ1
ḡF := 2 N/2 x̄F,L2 , with

 √1 C ,
3 V
δ1 (N ) :=
0,

N = 3,

a1 := λfree
− δ1 (N ),
1

N ≥ 4,

q
19


q 12 CV ,


27
βoff (N ) :=
20 CV ,

q


4N 2 +2

C ,
N (N 2 −1) V

N = 3,
N = 4,
N ≥ 5.

Whenever a1 > 0 and dm := λfree
− V1,∞ > 0, define
2
λpure
2blk :=
laphrem :=

a1 + dm −

q

2
(dm − a1 )2 + 4βoff

2

(27)

,

λfree
(ḡF + ḡrem )2
1 x̄F,∞ x̄rem,∞ + ℓ̄rem
+
,
dlo
d2lo

with ḡrem := Z̄1,rem,g,∞ /Zbg,min and ℓ̄rem := Z̄1,rem,lap /Zbg,min . Then uniformly in U−i and Λ,
for every N ≥ 2:


pure
HS
−H̄rem,osc pure
λHS
λ2blk , e−(2H̄1,∞ +H̄rem,osc ) λfree
.
1 (µi ) ≥ λ1,min := max λ2blk − 4 laphrem , e
1

(28)

(c) Optimal C4,4 (N ) Taylor–Bernstein and even-N Z2 tilt compression. On the real
fundamental subspace H1,R := H1 ∩ L2 (SU(N ), R), the sharp L4 /L2 constant C4,4 (N ) :=
supf ∈H1,R , ∥f ∥2 =1 ∥f ∥4L4 equals
C4,4 (2) = 2,

7
C4,4 (4) = ,
2

C4,4 (N ) = 3

(N = 3 and all N ≥ 5).

(29)

Set H̄1,L2 := 8x̄F,L2 and ψ2 (b) := (eb − 1 − b)/b2 . Then every f ∈ H1,R satisfies ∥f ∥L2 (µi ) ≤
T1 ∥f ∥L2 (dUi ) with
H̄


2
H̄1,∞ +H̄rem,osc
1,L
T12 := min eH̄rem,osc 1 + 1N =3 √
+ ψ2 (H̄1,∞ ) C4,4 (N ) H̄1,L
, TZ22 ,
2 , e
2
2


q

(30)

where for even N , TZ22 := min eMsym , 1 + sinh( 12 Msym ) C4,4 (N ) − 1 with Msym := heven +
ln cosh(hodd ),
hodd := 4 ln

1 + x̄F,∞ + x̄rem,∞
,
dlo

heven := 4 ln


1 + 2x̄rem,∞ + 2x̄2rem,∞
,
(1 − x̄rem,∞ )2 − x̄2F,∞

and TZ2 := +∞ for odd N . For arbitrary g ∈ L2 (dUi ), ∥g∥L2 (µi ) ≤ Trem ∥g∥L2 (dUi ) with
1

1

Trem := min(e 2 (H̄1,∞ +H̄rem,osc ) , e 2 (hodd +heven ) ) (second branch for even N ).
11


Proof. Part (a). Expanding 8k=2 (1 + ∆F,k + ∆rem,k ) (resp. (Xg2 ∆F,2 + Xg2 ∆rem,2 ) 8k=3 (1 + ∆F,k +
∆rem,k )) accounts for all 37 = 2187 (resp. 2 · 36 = 1458) terms with zero omissions. Applying
Lemmas 3.1–3.3 and generalized
Hölder yields (21)–(25). For N = 2, ℓ′1 (2) = ∥∆F ∗ (X∆F )∥L2 =
q
√
4c2F · 21 ∥XχF ∥L2 = 2c2F 3/2
2 c2F . For even N , since −I is central, every differential operator
3 =
D ∈ {I, X, ∆HS } commutes with U 7→ −U , so D∆even (U ) = 12 (D∆rem (U ) + D∆rem (−U )) satisfies
∥D∆even ∥Lp ≤ ∥D∆rem ∥Lp for all p ∈ [1, ∞] by Minkowski and Haar invariance, validating the
odd-parity binomial sums Πpar and Πpar
F .
Part (b). First verify (26): write hrem,s = ψ(xF,s +xrem,s )−xrem,s where ψ(u) := u−ln(1+u) ≥ 0
on (−1, ∞) attains its maximum on [−(F + R), F + R] at u = −(F + R) (as ψ(−t) − ψ(t) =
P
2k+1
2 k≥1 t2k+1 > 0). Thus sup hrem,s ≤ −(F + R) − ln dlo + R and inf hrem,s ≥ −R, giving osc(hrem,s ) ≤
−(F + R) − ln dlo + 2R and hence osc(Hrem,i ) ≤ H̄rem,osc . Also osc(H1,i ) ≤ 2∥H1,i ∥L∞ ≤ 2H̄1,∞ ,
proving the third branch of (28) by Holley–Stroock [11].
For the Witten–Laplacian branches, the ground-state map f 7→ e−Hi /2 f conjugates −Lµi on
2
L (µi ) unitarily to the real self-adjoint Schrödinger operator LHi = −∆HS + 14 |∇HS Hi |2 − 12 ∆HS Hi
on L2 (SU(N ), dUi ), with ground state e−Hi /2 (eigenvalue 0) and second eigenvalue λHS
1 (µi ). Because
LHi preserves real-valued functions, ⟨u + iv, LHi (u + iv)⟩ = ⟨u, LHi u⟩ + ⟨v, LHi v⟩, so Courant–Fischer
on {ψ ⊥ 1} restricts with exact equality to the real subspace L2 (SU(N ), R) ⊖ R1 = H1,R ⊕ H≥2,R :
Q

Q

λHS
1 (µi ) ≥

inf

⟨ψ, LHi ψ⟩.

ψ∈L2 (SU(N ),R), ψ⊥1, ∥ψ∥2 =1

Dropping 14 |∇HS Hi |2 ≥ 0 pointwise eliminates all cross-gradients. For each star s = 1, . . . , 8, using
−∆HS xF,s = λfree
1 xF,s gives
2
λfree
1
λfree xF,s xrem,s + ∆HS xrem,s
1 xF,s
− ∆HS hrem,s =
+ 1
2
2(1 + xF,s + xrem,s )
2(1 + xF,s + xrem,s )

|

−

{z

}

≥0

1
|∇HS xF,s + ∇HS xrem,s |2
≥ − laphrem ,
2
2(1 + xF,s + xrem,s )
2

where |∇HS xF,s | ≤ ḡF follows from |Psu(N ) (As U − U ∗ A∗s )|HS ≤ 2∥As ∥HS = 2 N/2 ∥xF,s ∥L2 (N ≥ 3)
√
and from |∇HS f |2 = 12 |∇S 3 f |2 ≤ 2∥f ∥2L2 on SU(2) ∼
= S 3 (radius 2 in HS metric). Summing over 8
stars yields − 12 ∆HS Hrem,i ≥ −4 laphrem .
It remains to lower-bound the pure fundamental operator −∆HS + V1 (V1 = 12 λfree
1 H1,i ∈ H1,R )
on H1,R ⊕ H≥2,R :
∼ S 3 ). Identifying U = x0 I + i P3 xk σk (x ∈ S 3 ), every real f ∈ H1,R is
• Case N = 2 (SU(2) =
k=1
f (x) = 2⟨u, x⟩ with ∥f ∥L2 = ∥u∥2 and ∥f ∥L∞ = 2∥u∥2 . Write V1 (x) = 2⟨v, x⟩ (∥v∥2 = ∥V1 ∥L2 ≤
6x̄F,L2 ) and ψ1 (x) = 2⟨u, x⟩ (∥u∥2 = 1). By odd parity x R7→ −x, ⟨ψ1 , V1 ψR1 ⟩ = 0, so a1 = 32 .
1
Rotating to v = ∥v∥2 e0 and u = (cos θ)e0 + (sin θ)e1 , using S 3 x40 = 18 and S 3 x20 x21 = 24
gives
2
2
2
2
2
2
2
2
∥V1 ψ1 ∥L2 = ∥v∥2 (2 cos θ + 3 sin θ), and subtracting |⟨1, V1 ψ1 ⟩| = ∥v∥2 cos θ yields the exact
2
2
identity ∥P≥2 (V1 ψ1 )∥2L2 = ∥v∥22 ( 23 + 13 cos2 θ) ≤ ∥v∥22 ≤ (6x̄p
F,L2 ) = βoff (2) .
• Cases N ≥ 3: Write V1 = 2 Re Tr(U B) (∥B∥HSR =
N/2 ∥V1 ∥L2 ≤ CV ) and real unit
ψ1 = 2 Re Tr(U A) (∥A∥2HS = N2 ). RFor N ≥ 4, ψ12 V1 = 0 (δ1 = 0). For N = 3, the
only surviving cubic terms are 2 Re SU(3) Tr(U A)2 Tr(U B) dU = 23 Re Tr(adj(A)B), because
R
1
SU(3) Ui1 j1 Ui2 j2 Ui3 j3 dU = 6 εi1 i2 i3 εj1 j2 j3 . If σ1 , σ2 , σ3 are the singular values of A, Maclaurin’s
p

inequality 3(σ12 σ22 + σ22 σ32 + σ32 σ12 ) ≤ (

√
P 2 2
σi ) gives ∥ adj(A)∥HS ≤ √1 ∥A∥2HS = 23 , hence

√
√3
3
2
1
√
|⟨ψ1 , V1 ψ1 ⟩| ≤ 3 · 2 ∥B∥HS = 3 ∥B∥HS ≤ δ1 (3) (sharp at A = B = I3 / 2).
• Off-diagonal norm for N ≥ 3: By Parseval, ∥P≥2 (V1 ψ1 )∥2L2 ≤ ∥V1 ψ1 ∥2L2 − |⟨1, V1 ψ1 ⟩|2 (strictly
valid for N = 3 by dropping −∥PH1 (V1 ψ1 )∥22 ≤ 0). For all N ≥ 3, the (2, 2) second-Weingarten

12


contribution to ∥V1 ψ1 ∥2L2 = I(2,2) + Idet is
I(2,2) =


4 
2
2
2
2
∥B∥
∥A∥
+
|⟨B,
A⟩|
+
Re(⟨B,
A⟩
)
HS
HS
N2 − 1


4
∗
2
∗ 2
∗ 2
−
∥B
A∥
+
∥BA
∥
+
Re
Tr((BA
)
)
.
HS
HS
N (N 2 − 1)

With M := BA∗ , ∥M ∥2HS + Re Tr(M 2 ) = 12 ∥M + M ∗ ∥2HS ≥ 0, so every − N1 term is nonpositive!
Using |⟨B, A⟩|2 + Re(⟨B, A⟩2 ) = 2(Re⟨B, A⟩)2 , subtracting |⟨1, V1 ψ1 ⟩|2 = N42 (Re⟨B, A⟩)2 , and
substituting (Re⟨B, A⟩)2 ≤ ∥B∥2HS ∥A∥2HS and ∥A∥2HS = N2 gives
I(2,2) − |⟨1, V1 ψ1 ⟩|2 ≤

N
2


12
4
4N 2 + 2
2
−
∥B∥
=
∥B∥2HS .
HS
N2 − 1 N2
N (N 2 − 1)


2
2
For N = 3 (4 ̸≡ 0 (mod 3)) and N ≥ 5, Idet = 0, yielding βoff (3)2 = 19
12 CV and βoff (N ) =
2
4N +2
C 2 . For N = 4, restricting to real ψ1 ∈ H1,R gives
N (N 2 −1) V

Idet = 2 Re

Z
SU(4)

Tr(U B)2 Tr(U A)2 dU =

X
1
sgn(I, I c )sgn(J, J c )(Λ2 B)J,I (Λ2 A)J c ,I c ,
Re
3
I,J

3
1
2 2
4
which by Cauchy–Schwarz and ∥Λ2 M ∥2HS =
i<j σi σj ≤ 8 ∥M ∥HS satisfies |Idet | ≤ 3 ·
3
66 2
11 2
27 2
1
1 2
2
2
2
2
2
8 ∥B∥HS ∥A∥HS = 4 ∥B∥HS (as ∥A∥HS = 2). Adding 4 CV to 60 CV = 10 CV gives βoff (4) = 20 CV .
a1 −βoff
Minimizing the 2 × 2 block matrix −β
gives λpure
2blk , proving the first branch of (28); applying
off dm
Holley–Stroock to Hrem,i over the pure-H1,i measure µ1,i (whose gap is ≥ λpure
2blk ) proves the second
branch.
R
Part (c). For N = 2, every unit f ∈ H1,R has ∥f ∥4L4 = 16 S 3 x40 = 2. For N ≥ 3 and
P
√
√
f = 2 Re Tr(U A) with ∥A∥2HS = N2 and singular values x1 , . . . , xN ( xi = N2 ), setting B = A in
the exact second-Weingarten formula gives

P

12
I(2,2) (A, A) = 2
N −1

N
1 X
N2
x2
−
4
N i=1 i

12
≤ 2
N −1

N2 1
−
=3
4
4
√
P
N
1 P
2
by Cauchy–Schwarz N
xi )2 = P
i=1 xi ≥ N (
4 , with equality at A = IN / 2! For N = 4, adding
√
x
Idet (A, A) = 2 Re det(A) ≤ 2 x1 x2 x3 x4 ≤ 2( 4 i )2 = 12 (AM–GM) gives ∥f ∥4L4 ≤ 3 + 12 = 72 , again
√
attained at
A = I4 / 2, proving
(29).
R
R
Now, e−H1,i dUi ≥ exp(− H1,i dUi ) = 1 by Jensen, so for any unit f ∈ H1,R , e−H1,i ≤ 1 − H1,i +
1
2 integrates against f 2 to ≤ 1 + 1
2
ψ2 (H̄1,∞ )H1,i
N =3 √2 H̄1,L2 + ψ2 (H̄1,∞ )C4,4 (N )H̄1,L2 (using our exact
!

!

SU(3) cubic bound | f 2 H1,i | ≤ √12 ∥H1,i ∥L2 when N = 3, and 0 otherwise), while the naive bound
R

1

gives eH̄1,∞ +H̄rem,osc (and Trem ≤ e 2 (H̄1,∞ +H̄rem,osc ) ). For even N , decompose Hi = Heven + Hodd under
Ui 7→ −Ui . For each star, Ps (U ) := (1+r+ +f )(1+r− −f ) (r± = xrem,s (±U ) ∈ [−R, R], f = xF,s (U ) ∈
∂Ps
[−F, F ]) satisfies ∂r
= 1 + r∓ ∓ f ≥ dlo > 0, so Ps attains its global minimum at r+ = r− = −R,
±

+ 2
giving Ps ≥ (1−R)2 −F 2 ; meanwhile f (r− −r+ )−f 2 = 14 (r− −r+ )2 −(f − r− −r
) ≤ R2 , giving Ps ≤
2
2
2
2
(1 + R) + R = 1 + 2R + 2R . Thus osc(Heven ) ≤ heven and ∥Hodd ∥L∞ ≤ hodd . Since cosh(Hodd ) ≥ 1,
R −H
R
1
the denominator
satisfies
e i = e−Heven cosh(Hodd ) ≥ e− sup Heven , giving Trem ≤ e 2 (heven +hodd ) .
R
R
For even f 2 , f 2 dµi = f 2 ρsym dU where ρsym ∝ e−Heven cosh(Hodd ) has log-oscillation ≤ Msym ; by
2
the Bhatia–Davis inequality [2], VardU (ρsym ) ≤ (M − 1)(1
q − m) ≤ sinh (Msym /2) for m ≤ 1 ≤ M ≤

meMsym , and Cauchy–Schwarz gives 1 + sinh(Msym /2) C4,4 (N ) − 1.

4

Monotonicity, D4 Geometry, and Infinite-Volume Mass Gap Theorem

Before stating the main infinite-volume theorem, we establish the two structural ingredients needed
to make every claim 100% self-contained: exact coupling monotonicity across (0, γ0 ] and exact D4
star-hop temporal geometry.
13


Proposition 4.1 (Monotonicity Across All Couplings γ ∈ (0, γ0 ]). Fix N ≥ 2 and Dynkin cutoff
9
Lcut ≥ 4. Suppose all positivity conditions (qr < 10
, 7µ̄a < 1, dlo > 0, a1 > 0, dm > 0, Plo > 0,
HS
λ1,min > 0) hold at γ0 > 0. Then for every γ ∈ (0, γ0 ] (equivalently t(γ) = 2N1 γ ≥ t(γ0 )):
(a) Every norm envelope in Theorem 2.2(a)–(b), every dual bound (13)–(15), every r = 3 and r = 4
bound, and every star ratio x̄F,L2 , x̄F,∞ , x̄rem,∞ , x̄rem,L2 , Ȳ1,F /Zbg,min , Ȳ1,rem /Zbg,min , Ȳbg /Zbg,min
is monotone non-increasing in t.
(b) The background floor Zbg,min (t), the denominator dlo (t), and the unified Witten–Laplacian
spectral gap λHS
1,min (t) are monotone non-decreasing in t, while T1 (t), Trem (t), sdsame (t), sddiff (t),
and αW1 (N, γ) are monotone non-increasing in t (monotone non-decreasing in γ).
Consequently, certifying αW1 (N, γ0 ) < 1 at γ0 automatically certifies αW1 (N, γ) ≤ αW1 (N, γ0 ) < 1,
HS
λHS
1,min (N, γ) ≥ λ1,min (N, γ0 ), and mphys (N, γ) ≥ mphys (N, γ0 ) for every γ ∈ (0, γ0 ].
HS

Proof. As t increases: (1) every weight cR (t) = e−tC2 (R) strictly decreases; (2) for fixed fraction
1 7
c ∈ { 20
, 50 } with ε = cτ , both (p/(εe))p and F((1 − c)τ ) strictly decrease in τ , so all six factorized
1
tails and all shifted L2 envelopes (with t − sq ≥ t0 − sq > 25
) are non-increasing in t; (3) in (16),
√ −τ x
supx≥λfree xe
is a supremum of decreasing functions of τ , hence non-increasing in t; (4) for each
3
grid point (a, θ), µ̄a (t), V2 (t), and Lpen (t) are positive and non-increasing in t, so µG (t) = 1 − 7µ̄a (t)
and µG (t) exp(7(−ca V2 (t)−Lpen (t))/µG (t)) are non-decreasing in t, and taking the maximum over the
finite (a, θ) grid preserves monotonicity of Zbg,min (t); (5) dividing non-increasing positive numerators
by non-decreasing Zbg,min (t) makes all star ratios non-increasing and dlo (t) non-decreasing; (6) since
u
ϕ(u) := −u−ln(1−u) satisfies ϕ′ (u) = 1−u
≥ 0 on [0, 1), H̄rem,osc (t) and laphrem (t) are non-increasing;
(7) because a1 (t) and dm (t) are non-decreasing while βoff (t) ≥ 0 is non-increasing, the quadratic
form a1 (t)u2 + dm (t)v 2 − 2βoff (t)|uv| is pointwise non-decreasing in t for every unit vector (u, v), so
P
bk−2
HS
its infimum λpure
k≥2 k! is increasing
2blk (t) and hence λ1,min (t) are non-decreasing in t; (8) ψ2 (b) =
on (0, ∞), Phi decreases, and Plo increases, so T1 (t), Trem (t), sdsame (t), sddiff (t) and αW1 (N, γ) are all
non-increasing in t.
Lemma 4.2 (Exact D4 Color-0 Star-Hop Temporal Midpoint Separation). For any link e = {u, w} ∈
E12 (D4 ), define its temporal midpoint m0 (e) := 12 (u0 + w0 ) ∈ 12 Z. Whenever two Color-1, 2 links
e, e′ ∈ E12 (D4 ) share a common Color-0 star e0 ∈ E0 (D4 ),
m0 (e) − m0 (e′ ) ≤ 1.

(31)

Specifically, on a timelike Color-0 star (∆x0 = ±1), all 8 triangular plaquettes lie inside a single slab
x0 ∈ {k, k + 1} (endpoint span ∆x0 = 1, midpoints in {k, k + 12 , k + 1}); on a spatial Color-0 star
(∆x0 = 0 at x0 = k), the 8 triangular plaquettes span endpoints x0 ∈ {k −1, k, k +1} (∆x0 = 2), while
all 16 incident Color-1, 2 links have midpoints in {k − 21 , k, k + 12 } (midpoint span 1). Consequently:
(a) For any two observables F, G with link supports A ⊂ {e ∈ E12 : m0 (e) ≤ tA } and B ⊂ {e ∈
E12 : m0 (e) ≥ tB } at temporal separation τ := tB − tA ≥ 1 (in particular, any spatial-slice
observables supported on {x0 = tA } and {x0 = tB }), the Color-0 star-graph distance satisfies
dstar (A, B) ≥ τ .
(b) For arbitrary local observables F, G of finite temporal midpoint diameter R0 , their temporal
translates Θτ G satisfy dstar (A, Θτ B) ≥ max(0, τ − R0 ), preserving the identical asymptotic
decay rate lim inf τ →∞ − τ1 ln | Cov(F, Θτ G)| ≥ ln(1/αW1 ).
Proof. By lattice translation and hyperoctahedral symmetry of Color 0, it suffices to check the two
representative Color-0 edges: (i) timelike e0 = (0, 0, 0, 0) → (1, 1, 0, 0), whose 8 triangle apices w
satisfy ∥w∥22 = ∥w − e0 ∥22 = 2, i.e., w0 + w1 = 1 with (w2 , w3 ) ∈ {(±1, 0), (0, ±1)}, so w0 ∈ {0, 1} and
all 16 incident Color-1, 2 edges have 2m0 (e) ∈ {0, 1, 2}; (ii) spatial e0 = (0, 0, 0, 0) → (0, 0, 1, 1), whose
8 triangle apices satisfy w2 + w3 = 1 with (w0 , w1 ) ∈ {(±1, 0), (0, ±1)}, so w0 ∈ {−1, 0, 1} and all 16
incident Color-1, 2 edges have 2m0 (e) ∈ {−1, 0, 1}. In both cases max 2m0 −min 2m0 ≤ 2, proving (31)
(also verified exhaustively in Lean 4, Theorems T32–T33). Parts (a)–(b) follow immediately by the
triangle inequality along any Color-0 star path from A to B.

14


Now define the single-link Dobrushin coefficients sdsame and sddiff and global contraction constant
αW1 :
p

sdsame := T1

x̄F,∞ x̄rem,L2
(N − 1)/N x̄F,L2
Z̄1,rem,g,L2
+ Trem
+
1 − x̄F,∞
(1 − x̄F,∞ )dlo
Zbg,min dlo

!

(32)

,

Ȳ1,rem /Zbg,min + (Ȳbg /Zbg,min )x̄rem,L2
gdiff,1
gdiff,1 x̄rem,∞
sddiff := T1
+ Trem
+
1 − x̄F,∞
(1 − x̄F,∞ )dlo
dlo
αW1 (N, γ) :=

8 sdsame + 112 sddiff
q

λHS
1,min

,

gdiff,1 :=

!

Ȳbg
Ȳ1,F
+
x̄ 2 .
Zbg,min Zbg,min F,L

, (33)
(34)

For any local Lipschitz observable F : SU(N )E12 (D4 ) → R supported on a finite link set A ⊂ E12 (D4 ),
define its coordinate HS Lipschitz seminorms and ℓ1 -Lipschitz seminorm explicitly by
|F (Ui , U−i ) − F (Vi , U−i )|
= ∥∇HS
i F ∥L∞ ,
d
(U
,
V
)
i i
HS
U−i Ui ̸=Vi

Li (F ) := sup sup

∥F ∥Lip :=

X

Li (F ).

(35)

i∈A

Theorem 4.3 (Infinite-Volume Mass Gap Beyond Douglas–Kazakov for SU(2) . . . SU(10)). For
four-dimensional D4 SU(N ) Menotti–Onofri heat-kernel lattice Yang–Mills theory at fixed unit lattice
spacing a = 1:
(a) All nine consecutive gauge groups SU(2), . . . , SU(10) strictly beyond γDK = 1/π 2 . At
γ0 := 10001
10000 γDK ≈ 0.10133132 > γDK , and hence for every γ ∈ (0, γ0 ] by Proposition 4.1,
every group N ∈ {2, 3, 4, 5, 6, 7, 8, 9, 10} satisfies αW1 (N, γ) ≤ αW1 (N, γ0 ) ≤ 0.3283921 < 1
(Tables 1–2). Consequently, for every N ∈ {2, . . . , 10} and every γ ∈ (0, γ0 ]:
ξ
• there exists a unique infinite-volume Gibbs measure µN,γ
∞ , obtained as the weak limit of µΛ
along any exhausting sequence of Color-0 star-closed volumes Λk ↑ D4 independently of
boundary conditions ξ;
• the finite-volume decimated measures satisfy the volume-uniform Hilbert–Schmidt spectral gap
ξ
HS
λHS
1 (µΛ ) ≥ λ∞,min (N, γ) := (1 − αW1 (N, γ))λ1,min (N, γ) ≥ 1.2880995 > 0 (and ≥ 4.4348070
for SU(10));
• for all local Lipschitz observables F, G with supports A, B ⊂ E12 (D4 ) at Color-0 star-graph
distance dstar (A, B),
CovµN,γ (F, G) ≤
∞

∥F ∥Lip ∥G∥Lip
αW1 (N, γ)dstar (A,B) ,
λ∞,min (N, γ)

(36)

yielding a strictly positive temporal mass gap (for half-space / spatial-slice observables at
separation τ ≥ 1, and asymptotically for arbitrary local observables by Lemma 4.2)
mphys (N, γ) ≥ mphys (N, γ0 ) ≥ ln 1/αW1 (N, γ0 ) ≥ 1.1135469 > 0


simultaneously for all nine gauge groups SU(2), . . . , SU(10).
(b) Extended super-DK frontier across SU(2) . . . SU(10) and sharp SU(11) boundary. The
same unified Witten–Laplacian zero-box theorem certifies strict contraction αW1 < 1, unique
Gibbs state, volume-uniform spectral gap, and mphys > 0 across all γ ∈ (0, γcert (N )] up to
31
59
the explicit rational couplings in Table 3, reaching 250
(1.2238γDK for SU(2)), 500
(1.1646γDK
14
27
21
for SU(3)), 125 (1.1054γDK for SU(4)), 250 (1.0659γDK for SU(5), SU(6)), 200 (1.0363γDK for
103
51
SU(7), SU(8)), 1000
(1.0166γDK for SU(9)), and 500
(1.0067γDK for SU(10), αW1 ≤ 0.6108478,
199
mphys ≥ 0.4929075), while locating the sub-DK crossing at SU(11) ( 2000
= 0.9820γDK , αW1 ≤
0.4113277, mphys ≥ 0.8883650).
dyn
Proof. Fix any Color-0 star-closed finite volume Λ ⊂ D4 with E := E12
(Λ) and any exterior
boundary configuration ξ on ∂Λ. We give the complete self-contained proof in four steps.

15


Step 1 (Single-link Dobrushin matrix Cij ). For any dynamical link i ∈ E, any neighbor j ̸= i (in
E ∪ ∂Λ), and any smooth f on SU(N )E , differentiating the conditional expectation µi (f ) along a
unit HS tangent Xj at link j yields the exact product rule
Xj µi (f ) = µi (Xj f ) − Covµi (f, Xj Hi ).

(37)

HS
For the covariance term, Cauchy–Schwarz and the single-link spectral gap λHS
1 (µi ) ≥ λ1,min (Theorem 3.4(b)) yield

sup

∥Xj ∥HS =1

sup∥Xj ∥HS =1 ∥Xj Hi ∥L2 (µi )

Covµi (f, Xj Hi ) ≤

(38)

HS
∥∇HS
i f ∥L2 (µi ) ≤ Cij ∥∇i f ∥L2 (µi ) ,

q

λHS
1,min

where we bound ∥Xj Hi ∥L2 (µi ) on each star e0 containing i and j:
XxF
Xxrem
F )xrem
Xj He0 = − 1+x
+ (1+xF(Xx
)(1+xF +xrem ) − 1+xF +xrem .
F

• Same staple (8 incidences):

Here

∥XxF ∥L2 (dUi ) ≤ (N − 1)/N x̄F,L2 and ∥XxF ∥L∞ ≤ √1N x̄F,∞ ≤ x̄F,∞ , so Theorem 3.4(c)
yields ∥Xj He0 ∥L2 (µi ) ≤ sdsame .
• Different staple (112 incidences): Subtracting the Ui -independent constant Ybg /Zbg (which does
g +Y
/Z −(Ybg /Zbg )xrem
not alter Covµi (f, Xj He0 )) gives −Xj He0 − Ybg /Zbg = 1 1,rem1+xbgF +xrem
with g1 :=
g1
g1 xrem
1
Y1,F /Zbg − (Ybg /Zbg )xF ∈ H1,R , ∥g1 ∥L2 ≤ gdiff,1 . Splitting 1+xFg+x
=
−
1+xF
(1+xF )(1+xF +xrem )
rem
yields ∥Xj He0 − const∥L2 (µi ) ≤ sddiff .
p

q

Setting Cij := (# same-staple stars · sdsame + # diff-staple stars · sddiff )/ λHS
1,min (Cii := 0), the
P
symmetric D4 star-incidence structure guarantees both row and column sums satisfy supi j̸=i Cij ≤
P
αW1 < 1 and supj i̸=j Cij ≤ αW1 < 1.
P
Step 2 (Global L2 (µξΛ ) spectral gap via Glauber semigroup). Let LΛ F := i∈E (µi (F ) − F )
be the reversible continuous-time Glauber generator on L2 (µξΛ ) with semigroup PsΛ = esLΛ . For
P
0 < h ≤ |E|−1 , the one-step operator Th := I + hLΛ = (1 − h|E|)I + h i∈E µi is a convex
2 ξ
combination of I and {µi }i∈E . Since ∇HS
j (µj f ) = 0, applying (37)–(38), taking the L (µΛ ) norm
2
HS
2
via Minkowski, and using the tower property Eµξ [∥∇HS
i f ∥L2 (µi ) ] = ∥∇i f ∥ 2 ξ and conditional
L (µΛ )

Λ

HS
expectation contraction ∥µi (∇HS
j f )∥L2 ≤ ∥∇j f ∥L2 yields
HS
∥∇HS
j (Th f )∥L2 (µξ ) ≤ (1 − h|E|)∥∇j f ∥2 + h
Λ

HS
∥∇HS
j f ∥2 + Cij ∥∇i f ∥2

X


i∈E\{j}

= (1 − h)∥∇HS
j f ∥2 + h

X

Cij ∥∇HS
i f ∥2 .

i∈E
n and letting n → ∞ yields the exact componentwise vector Grönwall inequality for
Iterating Ts/n
Λ
gj (s) := ∥∇HS
j Ps F ∥L2 (µξ ) :
Λ
s(C ⊤ −I)

g(s) ≤ e

q

By Schur’s test, ∥C ⊤ ∥2→2 ≤
e

−(1−αW1 )s

j Cij )(maxj
i Cij )
ξ
Λ
. Since LΛ is reversible and Ps F → µΛ (F ) in L2 ,

Varµξ (F ) = 2

Z ∞X

Λ

≤

(maxi

∀s ≥ 0.

g(0)

Eµξ

Λ

0

i∈E

2

Z ∞

λHS
1,min

0

e

P


Varµi (PsΛ F ) ds ≤


−2(1−αW1 )s

2

Z ∞

λHS
1,min

0

s(C ⊤ −I)

∥2→2 ≤

∥g(s)∥22 ds
1


ds ∥g(0)∥22 =

(39)

≤ αW1 < 1, so ∥e

P

X

(1 − αW1 )λHS
1,min i∈E

2
∥∇HS
i F ∥L2 (µξ ) ,
Λ

ξ
HS
proving the volume-uniform Hilbert–Schmidt spectral gap λHS
1 (µΛ ) ≥ (1 − αW1 )λ1,min = λ∞,min .
Step 3 (Exponential covariance decay (36)). For local Lipschitz F (supported on A) and G
d
(supported on B), Covµi (PsΛ F, G) = 0 for i ∈
/ B, so integrating − ds
Covµξ (PsΛ F, G) gives
Λ

Covµξ (F, G) ≤
Λ

X Li (G) Z ∞

λHS
i∈B 1,min

0

gi (s) ds ≤

1

X

λHS
1,min i∈B
16

Li (G)

X
j∈A

Lj (F )

∞
X
k=dstar (A,B)

(C ⊤ )k ij ,


⊤

using (39) and 0∞ es(C −I) ds = (I − C ⊤ )−1 = k≥0 (C ⊤ )k (entrywise nonnegative, vanishing for
P
k , so summing
k < dstar (i, j)). Because every column sum of C ⊤ is ≤ αW1 , i∈B ((C ⊤ )k )ij ≤ αW
1
over k ≥ dstar (A, B) gives (36) (even with maxi∈B Li (G) ≤ ∥G∥Lip ).
Step 4 (Surface-area-free boundary sensitivity and Gibbs uniqueness). Let ξ, ξ ′ be any two
boundary configurations on ∂Λ, connected
√ by a componentwise HS geodesic path ξ(r) (r ∈ [0, 1])
of speed |ξ˙b (r)|HS ≤ diamHS (SU(N )) ≤ π N . For any local Lipschitz F supported on A ⊂ E at
distance d := dstar (A, ∂Λ) and any boundary link b ∈ ∂Λ, differentiating µξΛ (F ) along unit Xb gives
R P
Xb µξΛ (F ) = − Covµξ (F, Xb HΛ ) = − 0∞ i∈E Eµξ [Covµi (PsΛ F, Xb Hi )] ds. Applying (38) and (39)
R

P

Λ

and noting Cib = 0 unless dstar (i, j) ≥ d − 1 (and
X

sup

b∈∂Λ ∥Xb ∥HS =1

Xb µξΛ (F ) ≤

X
j∈A

Lj (F )

Λ

b∈∂Λ Cib ≤ αW1 ), we obtain

P

X X
i∈E b∈∂Λ

Cib

∞
 X

((C ⊤ )k )ij ≤ ∥F ∥Lip

k=d−1

Integrating over r ∈ [0, 1] gives the completely surface-area-free estimate
√
π N ∥F ∥Lip dstar (A,∂Λ)
ξ
ξ′
µΛ (F ) − µΛ (F ) ≤
αW 1
−−−−−−−−−−→ 0,
1 − αW1
dstar (A,∂Λ)→∞

d
αW
1
.
1 − αW1

(40)

which yields weak convergence to a unique infinite-volume Gibbs measure µN,γ
∞ independent of ξ
(consistent with Dobrushin’s uniqueness theorem [6, 14]), passing (36) directly to the infinite-volume
limit.
Remark 4.4 (Fixed-Lattice Scope a = 1 and Continuum Limit). Theorem 4.3 operates strictly at
fixed unit lattice spacing a = 1 in the strong-to-intermediate coupling regime γ ∈ (0, γcert (N )] strictly
exceeding the 2D large-N Douglas–Kazakov coupling γDK = 1/π 2 simultaneously for 2 ≤ N ≤ 10.
Constructing the asymptotically free four-dimensional continuum scaling limit (γ → ∞ as a → 0) of
the Millennium Yang–Mills problem [12] lies outside the scope of single-link Color-0 decimation.

5

Pure-Stdlib 256-Bit Zero-Float Certification, Tables, Figures,
and Lean 4.36.0 Trust Boundary

All 30 benchmark rows across Tables 1–3 and all 6 Witten-versus-Holley–Stroock comparison rows in Table 4 are certified by the standalone pure Python standard-library verifier
src/verify_d4_zerobox_v2.py, which implements 256-bit (≈ 77 decimal digit) outward-rounded
dyadic rational interval arithmetic ([lo · 2−256 , hi · 2−256 ]) using only arbitrary-precision integers,
fractions.Fraction, and math.isqrt, with machine-enforced AST_AUDIT = (0, 0, 0) (zero
float literals, zero ast.Div operators, zero float() calls). The exact discrete optimization grids are:
10 15 20 25 30 40
60 70 75 80
1 7
a ∈ { 100
, 100 , 100 , 100 , 100 , 100 }, θ ∈ { 100
, 100 , 100 , 100 }, ε/τ ∈ { 20
, 50 }, q ∈ {3, 4, 5, 6, 7, 8, 10, 12, 14},
and p0 , pR ∈ {2, 3, 4, 6, 8, 10, 12} with pF ≤ 14.

References
[1] Dominique Bakry, Ivan Gentil, and Michel Ledoux, Analysis and geometry of Markov diffusion
operators, Grundlehren der mathematischen Wissenschaften, vol. 348, Springer, 2014.
[2] Rajendra Bhatia and Chandler Davis, A better bound on the variance, American Mathematical
Monthly 107 (2000), no. 4, 353–357.
[3] William Celmaster, Gauge theories on the body-centered hypercubic lattice, Physical Review D
26 (1982), no. 10, 2955–2958.
[4] Benoît Collins, Moments and cumulants of polynomial random variables on unitary groups, the
Itzykson–Zuber integral, and free probability, International Mathematics Research Notices 2003
(2003), no. 17, 953–982.
17


Zero-Box Super-Douglas--Kazakov Frontier Across SU(2) … SU(11) on 4D D4
SU(2): 31/250
(1.224 γDK)

't Hooft coupling γ

0.12

SU(3): 59/500
(1.165 γDK)
SU(10): 51/500
(1.0067 γDK)

0.11

0.10
SU(11): 199/2000
(0.982 γDK)

0.09
2D Douglas--Kazakov γDK = 1/π 2 ≈ 0.10132

0.08

Certified zero-box super-DK region (SU(2) … SU(10))
v2 unified Witten--Laplacian frontier γcert(N)
Uniform all-N law 2(ln N1+ 4.7)

0.07
2

3

4

5

6

7

8

9

10

11

Gauge group rank N of SU(N)

Figure 1: Certified v2 zero-box super-Douglas–Kazakov frontier γcert (N ) (navy curve and shaded
super-DK region, Theorem 4.3 and Table 3) compared against γDK = 1/π 2 (red dashed) and the
uniform all-N logarithmic law 2(ln N1+4.7) [8] (teal dotted). The unified Witten–Laplacian gap extends
31
59
SU(2) to 250
= 1.2238γDK and SU(3) to 500
= 1.1646γDK , while all nine consecutive gauge groups
SU(2), . . . , SU(10) remain strictly above γDK with the crossing occurring between SU(10) (1.0067γDK )
and SU(11) (0.9820γDK ).

(a) Single-Link Spectral Gap at γ0

(b) Frontier Contraction: Witten vs.\ Corrected HS
3.5

Free λ1free = N N− 1
2

Unified Witten--Laplacian

Dobrushin contraction αW1

HS
Single-link HS gap λ1,
min

10

Corrected Holley--Stroock (2H̄ 1, ∞)

8

6

4

2

0

3.0

Contraction threshold αW1 = 1
v2 Witten--Laplacian (αW1 < 1)
Corrected HS (αW1 > 1, fails)

2.5
2.0
1.5
1.0
0.5
0.0

2

3

4

5

6

7

8

9

10

SU(2) SU(2) SU(3) SU(3) SU(4) SU(6) SU(10)
3/25 31/250 23/200 59/500 14/125 27/250 51/500

Rank N at γ0 = 10001
γ
10000 DK

10001
Figure 2: (a) Single-link spectral gap λHS
1,min at γ0 = 10000 γDK across SU(2) . . . SU(10): unified
Witten–Laplacian (navy) versus corrected Holley–Stroock e−(2H̄1,∞ +H̄rem,osc ) λfree
(crimson dashed).
1
(b) Contraction constant αW1 at the extended super-DK frontier (Table 3–4): corrected Holley–
3
23
Stroock fails (αW1 > 1) at SU(2) 25
, SU(3) 200
, and every higher super-DK frontier except SU(5),
whereas the unified Witten–Laplacian gap stays strictly below 1 across every rank.

18


(a) Volume-Uniform Gap & Mass Gap at γ0

1.0

Global gap λ∞, min ≥ 1.2881

6

Mass gap mphys ≥ 1.1135

Certified envelope value

Certified lower bound

(b) Background Floor & Star Amplitudes at γ0

5
4
3
2
1

0.8

Zbg, min ≥ 0.8724

0.6

xF,
̄ ∞ (fundamental)
xrem,
̄
∞ (remainder)

0.4

0.2

0.0
2

3

4

5

6

7

8

9

10

2

3

Rank N at γ0 = 10001
γ
10000 DK

4

5

6

7

8

9

10

Rank N at γ0 = 10001
γ
10000 DK

Figure 3: Certified infinite-volume profile at γ0 = 10001
10000 γDK across all nine consecutive groups
SU(2) . . . SU(10): (a) volume-uniform global HS spectral gap λ∞,min ≥ 1.2881 and temporal mass
gap mphys ≥ 1.1135; (b) one-sided Z2 Conditioned-Jensen background floor Zbg,min ≥ 0.8724
alongside star amplitudes x̄F,∞ and x̄rem,∞ .

Table 1: Theorem 2.2 certified Mode-Split Pieri–Lichnerowicz norms (B0,F , B0,rem , TA0 , ∥∆∥L4 , ∥∆∥L8
upper bounds) and one-sided Z2 Conditioned-Jensen background floors (t, Zbg,min lower bounds)
across all nine consecutive groups SU(2) . . . SU(10) at γ0 = 10001
10000 γDK (256-bit outward-rounded
rational certification).
t≥

N Lcut #irreps
2
3
4
5
6
7
8
9
10

10
6
5
5
4
4
4
4
4

10
27
55
125
125
209
329
494
714

2.4671543
1.6447695
1.2335771
0.9868617
0.8223847
0.7049012
0.6167885
0.5482565
0.4934308

B0,F ≤

B0,rem ≤

TA0 ≤

∥∆∥L4 ≤

∥∆∥L8 ≤ Zbg,min ≥

−12

0.0589643
0.0709027
0.0950042
0.1081521
0.1199884
0.1403914
0.1574814
0.1750412
0.1901637

0.0690751
0.1098103
0.1459155
0.1766226
0.2099401
0.2531867
0.3139297
0.4065701
0.5001758

0.0001554 1.000 × 10
0.0004395 1.000 × 10−12
0.0126009 7.540 × 10−10
0.0116796 1.639 × 10−7
0.0106383 2.440 × 10−4
0.0102687 2.116 × 10−3
0.0105166 1.348 × 10−2
0.0112206 7.130 × 10−2
0.0122580 3.342 × 10−1

0.0494109
0.0528200
0.0554072
0.0619812
0.0700244
0.0787778
0.0879317
0.0973354
0.1069059

0.9850969
0.9829863
0.9803215
0.9755160
0.9670453
0.9502147
0.9262118
0.8970041
0.8723708

Table 2: Theorems 3.4 and 4.3(a) certified zero-box contraction across all nine consecutive groups
SU(2) . . . SU(10) at γ0 = 10001
10000 γDK using the unified Witten–Laplacian gap (active on every row)
(1,dR)

and repaired (rem, drem , F ) bound Φrem (1, 0).
N
2
3
4
5
6
7
8
9
10

x̄F,∞ ≤ x̄rem,∞ ≤ λHS
1,min ≥
0.0178435
0.0267168
0.0284362
0.0385991
0.0476280
0.0751744
0.0927344
0.1511126
0.1788365

0.0000084
0.0000463
0.0024546
0.0043342
0.0040872
0.0077278
0.0091792
0.0183138
0.0220745

1.498003
2.613509
3.676126
4.644567
5.631478
6.374554
7.135200
6.883649
6.603268

T1 ≤

sdsame ≤

sddiff ≤

1.002890
1.021531
1.023381
1.040869
1.040793
1.083117
1.105318
1.248692
1.327422

0.0064488
0.0054113
0.0054391
0.0058412
0.0061105
0.0088928
0.0102328
0.0182962
0.0223454

0.0010707
0.0008162
0.0008971
0.0010132
0.0009825
0.0016801
0.0019701
0.0044277
0.0059384

19

αW1 ≤ mphys ≥ λ∞,min ≥
0.1401224
0.0833206
0.0750958
0.0743364
0.0669679
0.1027029
0.1132497
0.2447951
0.3283921

1.965239
2.485060
2.588990
2.599155
2.703543
2.275915
2.178160
1.407333
1.113546

1.288099
2.395750
3.400064
4.299307
5.254350
5.719869
6.327141
5.198566
4.434807


Table 3: Theorem 4.3(b) extended rational super-DK frontier across every rank SU(2), . . . , SU(10)
3 23
31 59
(including both the repaired v1 benchmarks 25
, 200 and the new v2 frontiers 250
, 500 ) plus the sharp
sub-DK crossing at SU(11) (256-bit outward-rounded rational certification).
Gauge group & rational coupling γ

γ/γDK ≥ Zbg,min ≥ λHS
1,min ≥

3
SU(2), γ = 25
(L = 10, v1 bench)
31
SU(2), γ = 250
(L = 10, v2 frontier)
23
SU(3), γ = 200
(L = 6, v1 bench)
59
SU(3), γ = 500
(L = 6, v2 frontier)
14
(L = 5)
SU(4), γ = 125
27
SU(5), γ = 250
(L = 5)
27
SU(6), γ = 250
(L = 4)
21
SU(7), γ = 200
(L = 4)
21
SU(8), γ = 200
(L = 4)
103
SU(9), γ = 1000
(L = 4)
51
SU(10), γ = 500
(L = 4)
199
SU(11), γ = 2000
(L = 4, sub-DK)

1.184352
1.223830
1.135004
1.164613
1.105395
1.065917
1.065917
1.036308
1.036308
1.016569
1.006699
0.982025

0.9536166
0.9435509
0.9522198
0.9415489
0.9473055
0.9458049
0.9093910
0.9049976
0.8603275
0.8595687
0.8559617
0.8637696

1.472709
1.454755
2.398013
2.262725
2.910349
3.979631
4.351828
5.048692
3.909245
3.427034
4.565935
6.047101

αW1 ≤
0.6530118
0.9158074
0.5093784
0.8268536
0.5771803
0.3580716
0.4507433
0.3859552
0.7334387
0.8730191
0.6108478
0.4113277

mphys ≥ λ∞,min ≥
0.426160
0.087949
0.674564
0.190127
0.549600
1.027022
0.796857
0.952034
0.310011
0.135797
0.492907
0.888365

0.511012
0.122479
1.176517
0.391782
1.230553
2.554638
2.390271
3.100123
1.042053
0.435168
1.776844
3.559761

Table 4: Direct quantitative resolution of MO #1 for N ∈ {2, 3}: Corrected Holley–Stroock
(e−(2H̄1,∞ +H̄rem,osc ) λfree
1 ) versus the v2 Unified Courant–Fischer Witten–Laplacian 2 × 2 block gap.
Corrected Holley–Stroock fails (αW1 > 1) at all four super-DK frontier couplings, whereas the unified
Witten–Laplacian gap certifies strict contraction throughout.
Benchmark

γ/γDK λHS,corr
≥
1

10001
SU(2), γ0 = 10000
γDK
3
SU(2), γ = 25
31
SU(2), γ = 250
10001
γDK
SU(3), γ0 = 10000
23
SU(3), γ = 200
59
SU(3), γ = 500

1.0001
1.1844
1.2238
1.0001
1.1350
1.1646

1.125858
0.546607
0.417305
1.732741
0.519579
0.304186

HS,corr
αW
≤ λWitten
≥
1
1

0.161630 (pass)
1.071869 (FAIL)
1.709906 (FAIL)
0.102329 (pass)
1.094310 (FAIL)
2.255146 (FAIL)

1.498003
1.472709
1.454755
2.613509
2.398013
2.262725

Witten
≥
≤ mWitten
αW
phys
1

0.140122 (pass)
0.653012 (pass)
0.915807 (pass)
0.083321 (pass)
0.509378 (pass)
0.826854 (pass)

1.965239
0.426160
0.087949
2.485060
0.674564
0.190127

Table 5: Lean 4.36.0 Trust Boundary (lean/D4ZeroBoxSU2to10V2.lean, pure Init-only, zero
imports, -DwarningAsError=true exit 0, 54 audited theorems, 0 sorryAx, 0 Classical.choice, 0
ofReduceBool).
Layer

Verification Mechanism

Lean 4.36.0
(Init-only)

54 audited theorems (T1–T54)
in data/
lean_axioms_audit.txt

Exact Python
QIV

Adversarial
pytest

Paper Proofs

Exact Scope Verified vs. Analytic Proof Scope

Universal representation-theory, Casimir-hierarchy,
Pieri/derangement/real-trace moments, Schur–Weyl SU(4) L6
ceiling, 3-var Maclaurin (SU(3) adjugate), 4-var Cauchy–Schwarz
& exterior-square (SU(4) C4,4 = 72 , βoff ), universal 2 × 2
Courant–Fischer lower eigenvalue & monotonicity, Z2
symmetrized product identities, exhaustive D4 24-root partition
& midpoint step |m0 (e) − m0 (e′ )| ≤ 1, exact 37 /2 · 36 channel
conservation, and cleared-rational certificates for all 21 main
contraction rows plus MO #1 HS failure witnesses.
src/
Stdlib-only 256-bit outward-rounded dyadic rational
interval
√
verify_d4_zerobox_v2.py,
evaluation of transcendental functions (exp, ln, ·, π), Weyl
orbits, Pieri moments, factorized infinite-irrep tails, Zbg,min ,
AST_AUDIT = (0, 0, 0)
two-exponent Hölder grids, and unified Witten–Laplacian gaps
for all 30 + 6 rows.
tests/
Independent mpmath.iv 90-digit cross-checks of QIV, exhaustive
test_d4_zerobox_v2.py (74
λfree
scans, MO #1 counterexamples, random-matrix tests of
3
tests, -W error)
N = 2, 3, 4 bounds, Haar Monte Carlo (m6 , Weingarten,
(rem, drem , F )), monotonicity tests in γ, and bit-for-bit spot
recomputations.
Sections 2–4 (human-auditable) Infinite-dimensional Riemannian/measure-theoretic analysis:
Bakry–Émery–Ledoux LSI, Gross hypercontractivity,
Witten–Schrödinger conjugation, Courant–Fischer min-max on
L2 (SU(N )), Glauber semigroup Grönwall, and weak Gibbs limit.

20


Table 6: Verbatim SHA-256 cryptographic digest table for all primary v2 verification artifacts
bundled alongside this manuscript.
Bundle Path

Verbatim SHA-256 Digest

src/verify_d4_zerobox_v2.py
lean/D4ZeroBoxSU2to10V2.lean
data/lean_axioms_audit.txt
data/verification_report.json
data/certificates/MANIFEST.json
tests/test_d4_zerobox_v2.py

40d0e2a3c401dc237a3ceb507218b72710e56fc6104d6bb36aadddc424d6749c
8f7e25223480dfa120f9410e9fe7b41dc87c41ed606918a57b8d0cfd7e2e2639
e01c8a7d8ef9cc2f513cbd384a81282ac8772975ea12074ad30e9c008ab96744
c9b799c0a366b17f656ceacb7a7c89764d7a468bdbc48764dea937357e0f9b2c
a9276534a7d020aa44eef749baa784d41a6a864595bb6fc0f9c9e6757a067864
ef69006cfb76e43db1b837252a924e9f920bc054075de65afacfd9d3dc5f9d90

[5] Persi Diaconis and Mehrdad Shahshahani, On the eigenvalues of random matrices, Journal of
Applied Probability 31A (1994), 49–62.
[6] Roland L. Dobrushin, Prescribing a system of random variables by conditional distributions,
Theory of Probability and its Applications 15 (1970), no. 3, 458–486.
[7] Michael R. Douglas and Vladimir A. Kazakov, Large N phase transition in continuum QCD2 ,
Physics Letters B 319 (1993), no. 1–3, 219–230.
[8] Lluis Eriksson, Uniform all-rank (SU(n) for every n ≥ 2) infinite-volume mass gap and gibbs
uniqueness for four-dimensional d4 heat-kernel lattice Yang–Mills theory, AI Research Repository
(AIRR), ARR-2026-7345H2XSQT84YTFB v1, 2026.
[9] William Fulton, Young tableaux: With applications to representation theory and geometry,
London Mathematical Society Student Texts, vol. 35, Cambridge University Press, 1997.
[10] Leonard Gross, Logarithmic Sobolev inequalities, American Journal of Mathematics 97 (1975),
no. 4, 1061–1083.
[11] Richard Holley and Daniel W. Stroock, Logarithmic Sobolev inequalities and stochastic Ising
models, Journal of Statistical Physics 46 (1987), no. 5–6, 1159–1194.
[12] Arthur Jaffe and Edward Witten, Quantum Yang–Mills theory, The Millennium Prize Problems
(2006), 129–152.
[13] Pietro Menotti and Enrico Onofri, The action of SU(N ) lattice gauge theory in terms of the
heat kernel on the group manifold, Nuclear Physics B 190 (1981), no. 2, 288–300.
[14] Yann Ollivier, Ricci curvature of Markov chains on metric spaces, Journal of Functional Analysis
256 (2009), no. 3, 810–864.
[15] Konrad Osterwalder and Erhard Seiler, Gauge field theories on a lattice, Annals of Physics 110
(1978), no. 2, 440–471.
[16] Erhard Seiler, Gauge theories as a problem of constructive quantum field theory and statistical
mechanics, Lecture Notes in Physics, vol. 159, Springer, 1982.
[17] Don Weingarten, Asymptotic behavior of group integrals in the limit of infinite rank, Journal of
Mathematical Physics 19 (1978), no. 5, 999–1001.
[18] Kenneth G. Wilson, Confinement of quarks, Physical Review D 10 (1974), no. 8, 2445–2459.

21

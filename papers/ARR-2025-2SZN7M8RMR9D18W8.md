# Heat Kernel Methods and the Sign of Induced Gravity: Sign-Convention Covariance, R_xi-Gauge Artifact Isolation, Regulator Positivity, and Exact S^4 Spectral Proofs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2025-2SZN7M8RMR9D18W8/](https://airr.science/papers/ARR-2025-2SZN7M8RMR9D18W8/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2025-2SZN7M8RMR9D18W8/ARR-2025-2SZN7M8RMR9D18W8-v2.pdf](https://airr.science/papers/ARR-2025-2SZN7M8RMR9D18W8/ARR-2025-2SZN7M8RMR9D18W8-v2.pdf)
- **AIRR Identifier:** `ARR-2025-2SZN7M8RMR9D18W8` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, heat kernel, Seeley-DeWitt coefficients, induced gravity, Lichnerowicz identity, Hodge decomposition, R_xi gauge, Pauli-Villars regularization, Euler-Maclaurin, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.88/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20252szn7m8rmr9d18w8.v2](https://n2t.net/ark:/77985/a1arr20252szn7m8rmr9d18w8.v2)

## How to Cite

> Lluis Eriksson (2026). Heat Kernel Methods and the Sign of Induced Gravity: Sign-Convention Covariance, R_xi-Gauge Artifact Isolation, Regulator Positivity, and Exact S^4 Spectral Proofs. AIRR.SCIENCE, ARR-2025-2SZN7M8RMR9D18W8 (v2). https://airr.science/papers/ARR-2025-2SZN7M8RMR9D18W8/

```bibtex
@article{arr_2025_2szn7m8rmr9d18w8,
  author  = {Lluis Eriksson},
  title   = {{Heat Kernel Methods and the Sign of Induced Gravity: Sign-Convention Covariance, R_xi-Gauge Artifact Isolation, Regulator Positivity, and Exact S^4 Spectral Proofs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2025-2SZN7M8RMR9D18W8 (v2)},
  url     = {https://airr.science/papers/ARR-2025-2SZN7M8RMR9D18W8/},
}
```

## Abstract

We present a self-contained, formally verified mathematical-physics analysis of the local one-loop scalar-curvature coefficient governing Sakharov-style induced gravity in Euclidean quantum field theory on closed Riemannian spin manifolds (M^D, g) (D >= 3). Upgrading Version 1 of ARR-2025-2SZN7M8RMR9D18W8, we close every geometric, regularization, and reproducibility gap and establish five main results: (1) an explicit sign-convention covariance theorem across all 2^4 = 16 combinations of curvature, Laplacian, Clifford-algebra ({gamma^mu, gamma^nu} = 2 sigma_gamma g^{mu nu}), and Euclidean Einstein-Hilbert sign choices, together with a zero-mode decoupling lemma for IR-regularized proper-time functionals and a proof that background Yang-Mills field strength F_{mu nu} drops out of a_1 by antisymmetry; (2) a global, non-perturbative Hodge diagonalization of the covariant R_xi-gauge vector operator P_{1,alpha} = d*d + alpha^{-1} d d* on arbitrary closed Riemannian D-manifolds (without any Einstein restriction), yielding A_1^(eff)(D, alpha) = (D - 9 + alpha^{D/2 - 1})/6, isolating the exact physical critical dimension D = 8 where Hodge-projected gauge bosons reverse sign, proving that Feynman gauge alpha = 1 uniquely eliminates the longitudinal-ghost cutoff mismatch, identifying the D = 4 off-shell sign-flip threshold alpha_* = 5 (and naive Landau limit -5/6 vs. Hodge -2/3), and proving that a_{D/2} is the unique gauge-invariant Seeley-DeWitt coefficient in the entire infinite even-D tower; (3) an exact, zero-floating-point Euler-Maclaurin spectral proof on the unit round S^4 recovering a_0, a_1, a_2, a_3, a_4 for scalars, Dirac spinors, co-exact and Feynman 1-forms, and R_xi-gauge Maxwell+ghost fields as exact rationals matching Vassilevich invariants and the Christensen-Duff conformal anomaly -31/90 = -(31/180) chi(S^4) identically; (4) a proper-time regulator universality and Pauli-Villars dichotomy theorem proving strict positivity of every non-negative profile and every minimal Vandermonde order-K Pauli-Villars regulator (K >= 2, via the Hermite-Genocchi simplex representation), contrasted with explicit full-UV-convergent non-minimal K = 4 Pauli-Villars regulators (f(u) = O(u^3) -> 1) that invert the sign of G_ind (M_2 = -(4/3) ln 2 < 0); and (5) exact D = 4 Standard Model thresholds (xi_crit = 1/24 without nu_R, exact fermion-gauge cancellation xi_crit = 1/6 with 3 nu_R, and uniform-cutoff R_xi sign flip at alpha = 11/12) together with a complete Diophantine classification of simultaneous a_0 = a_1 = 0 cancellation (proving the strict no-go bound mean xi < 1/4, the minimal-scalar N = 2 vector ray (2, 2, 1), and the unique N = 4 SYM point xi = 1/6). All algebraic cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (43 audited theorems: 5 rational-core lemmas and 38 domain theorems; -DwarningAsError=true, 0 sorry, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]) and cross-checked by an AST-audited zero-float exact rational SymPy suite (5 suites, 7/7 pytest -W error), archived at https://github.com/lluiseriksson/heat-kernel-induced-gravity-v2 (release v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2025-2SZN7M8RMR9D18W8 v2 [Quantum Physics] 2026-12-08

Heat Kernel Methods and the Sign of Induced Gravity:
Sign-Convention Covariance, Rξ -Gauge Artifact
Isolation,
Regulator Positivity, and Exact S 4 Spectral Proofs
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 2026

(ARR-2025-2SZN7M8RMR9D18W8, Version 2)

Abstract
We present a self-contained, formally verified mathematical-physics analysis of the local oneloop scalar-curvature coefficient governing Sakharov-style induced gravity in Euclidean quantum field theory on closed Riemannian spin manifolds (M D , g) (D ≥ 3). Upgrading Version 1 of
ARR-2025-2SZN7M8RMR9D18W8 (https://airr.science/papers/ARR-2025-2SZN7M8RMR9D18W8/),
we close every geometric, regularization, and reproducibility gap of the earlier note and establish five sharp results: (1) an explicit sign-convention covariance theorem across all 24 = 16
combinations of curvature, Laplacian, Clifford-algebra ({γ µ , γ ν } = 2σγ g µν ), and Euclidean
Einstein–Hilbert sign choices, together with a zero-mode decoupling lemma for IR-regularized
proper-time functionals and a proof that background Yang–Mills field strength Fµν drops
out of a1 by antisymmetry; (2) a global, non-perturbative Hodge diagonalization of the covariant Rξ -gauge vector operator P1,α = d∗ d + α−1 dd∗ on arbitrary closed Riemannian
D-manifolds (without any Einstein restriction), yielding the exact arbitrary-dimension formula
(eff)
A1 (D, α) = 16 (D − 9 + αD/2−1 ), isolating the exact physical critical dimension D = 8 where
Hodge-projected gauge bosons reverse sign, proving that Feynman gauge α = 1 uniquely
eliminates the longitudinal–ghost cutoff mismatch, identifying the D = 4 off-shell sign-flip
threshold α∗ = 5 (and naive Landau limit −5/6 vs. Hodge −2/3), and proving that aD/2
is the unique gauge-invariant Seeley–DeWitt coefficient in the entire infinite even-D tower;
(3) an exact, zero-floating-point Euler–Maclaurin spectral proof on the unit round S 4 recovering a0 , a1 , a2 , a3 , a4 for scalars, Dirac spinors, co-exact and Feynman 1-forms, and Rξ -gauge
Maxwell+ghost fields as exact rationals matching Vassilevich invariants and the Christensen–
31
4
Duff conformal anomaly − 31
90 = − 180 χ(S ) identically; (4) a proper-time regulator universality
and Pauli–Villars dichotomy theorem: every non-negative profile f ≥ 0 and every minimal
Vandermonde order-K Pauli–Villars regulator (K ≥ 2) has strictly positive Mellin moment
M2 [f ] > 0 (proved via the Hermite–Genocchi simplex representation), whereas explicit fullUV-convergent non-minimal K = 4 Pauli–Villars regulators (f (u) = O(u3 ) → 1) invert the
sign of Gind (M2 = − 43 ln 2 < 0); and (5) exact D = 4 Standard Model thresholds (ξcrit = 1/24
without νR , exact fermion–gauge cancellation ξcrit = 1/6 with 3 νR , and uniform-cutoff Rξ
sign flip at α = 11/12) together with a complete Diophantine classification of simultaneous
a0 = a1 = 0 cancellation (proving the strict no-go bound ξ¯ < 1/4, the minimal-scalar N = 2
vector ray (2, 2, 1), and the unique N = 4 SYM point ξ = 1/6). All algebraic cores are
machine-checked in standalone zero-Mathlib Lean 4.36.0 (43 audited theorems: 5 rationalcore lemmas and 38 domain theorems; -DwarningAsError=true, 0 sorry, 0 native_decide,
axioms strictly within [propext, Classical.choice, Quot.sound]) and cross-checked by
an AST-audited zero-float exact rational SymPy suite (5 suites, 7/7 pytest -W error),
archived at https://github.com/lluiseriksson/heat-kernel-induced-gravity-v2 (release v1.0.0).

1


1

Introduction, Scope, and Summary of Version 2 Upgrades

In Sakharov’s induced-gravity proposal [1, 2, 3], integrating out quantum matter fields
on a curved
R
√
classical background metric gµν generates a local curvature term proportional to dD x g R in
the one-loop effective action. Whether a given field species induces an attractive (Gind > 0) or
repulsive (Gind < 0) effective Newton coupling is notoriously prone to sign errors in the literature
because four independent binary conventions interact simultaneously: the curvature tensor sign,
the Laplacian sign, the Euclidean Clifford algebra signature, and the Euclidean Einstein–Hilbert
sign. For spin-1 gauge fields, a fifth subtlety intervenes: off shell, the quadratically divergent
coefficient depends on the covariant gauge parameter α and on how longitudinal modes and
Faddeev–Popov ghosts are regulated [4, 5, 6].
The archived Version 1 of this record (ARR-2025-2SZN7M8RMR9D18W8 [7], companion to the
technical appendix ARR-2025-6D5NJKE4WT856RS8 [8]) fixed a single D = 4 Feynman-gauge
2
convention, re-derived the textbook species counting G−1
ind = (Λ /12π)(N0 + 2ND − 4N1 ), and
4
checked the three S Seeley–DeWitt coefficients a1 numerically by truncating spherical-harmonic
sums at l ≤ 4000 and applying floating-point Richardson extrapolation to 10−5 accuracy. Hostile
review of Version 1 identified six concrete mathematical and reproducibility weaknesses:
1. Omitted geometric and Clifford hypotheses: Version 1 omitted the Clifford normalization
{γ µ , γ ν } = 2g µν , torsion-free and metric-compatible Levi-Civita spin connection, and closed
†
(compact, boundaryless) manifold assumptions needed for DE
= −DE , the Lichnerowicz
identity, and the boundaryless heat-kernel expansion.
−sP omitted zero-mode
2. Unregulated IR/zero-mode divergence: Writing ln det P = − ε∞ ds
s Tr e
projection and IR damping, causing the s → ∞ integral to diverge for massless minimal
scalars and ghosts on compact manifolds such as S 4 .

R

3. Unstated vanishing background field strength: The Feynman-gauge 1-form operator (P1 )µ ν =
−δ µ ν ∇2 + Rµ ν implicitly set Fµν = 0 without stating the assumption or proving that an
arbitrary antisymmetric Fµν is traceless in a1 .
4. Dangling internal table reference and version inconsistency: Text referred to a separate ghost
row absent from the combined Table 1, and the PDF header mixed version labels.
5. Unreproducible local script and floating-point extrapolation: The cited script had no public
repository or exact algebraic verification.
6. Lack of new analytical theorems: Version 1 contained only textbook D = 4 Feynman-gauge
bookkeeping with qualitative remarks on gauge and regulator dependence.
The present Version 2 resolves all six issues completely and elevates the record into a selfcontained, formally verified mathematical-physics study with five primary contributions:
• Sign-convention covariance and geometric hygiene (Section 2): We state all manifold,
connection, Clifford, and IR-projection hypotheses explicitly, prove Zero-Mode Decoupling
(Lemma 2.1), prove exact convention invariance across all 23 = 8 physical sign tuples and
predictable sign inversion across all 8 unphysical Wick mismatches (Theorem 2.2), verify
†
PD = DE
DE = −∇2 + 14 R explicitly for both σγ = ±1, and prove that arbitrary background
Yang–Mills curvature Fµν drops out of a1 by antisymmetry (Proposition 2.3).
• Global Hodge diagonalization and exact (D, α) gauge-artifact theorem (Section 3):
Without assuming an Einstein metric, we prove that P1,α = d∗ d + α−1 dd∗ diagonalizes globally
on Ω1 (M ) = H1 (M ) ⊕ im(d∗ ) ⊕ im(d) on every closed Riemannian D-manifold (Theorem 3.1),
(eff)
yielding the exact formula A1 (D, α) = 16 (D − 9 + αD/2−1 ) (Corollary 3.2). This establishes
the critical dimension D = 8 for physical gauge bosons, the exact D = 4 off-shell sign-flip
threshold α∗ = 5, the resolution of the naive Landau (−5/6) vs. Hodge/Feynman (−2/3)
2


discrepancy, and the unique gauge-invariance of aD/2 across the entire infinite even-D Seeley–
DeWitt tower (Theorem 3.3).
• Exact zero-float Euler–Maclaurin spectral proof on S 4 (Section 4): Replacing
numerical truncation completely, we derive the exact rational Seeley–DeWitt coefficients
a0 , a1 , a2 , a3 , a4 on unit S 4 from centered spherical-harmonic sums and Hurwitz/Riemann zeta
values with rigorous Euler–Maclaurin remainder bounds (Theorem 4.2), matching Vassilevich
31
4
curvature formulas and the Christensen–Duff Maxwell trace anomaly − 31
90 = − 180 χ(S )
identically.
• Regulator universality vs. Pauli–Villars sign-inversion dichotomy (Section 5): We
prove that every non-negative proper-time profile f ≥ 0 preserves sgn(G−1
ind ) (Theorem 5.1) and
prove via the Hermite–Genocchi simplex formula that every minimal Vandermonde order-K
(K)
Pauli–Villars regulator (K ≥ 2) is strictly positive pointwise on (0, ∞) with M2 [fPV ] > 0
(Theorem 5.2). Conversely, we construct explicit non-minimal K = 3 and full-UV-convergent
K = 4 Pauli–Villars families (f (u) = O(u3 ) → 1) that vanish or invert the sign of M2
(M2 = − 43 ln 2 < 0, Theorem 5.3).
• Complete D = 4 species table, Standard Model thresholds, and a0 = a1 = 0
classification (Section 6): We repair the species table with explicit separate vector and
ghost rows, prove the exact Standard Model critical couplings (ξcrit = 1/24 without νR , exact
48 − 48 = 0 cancellation giving ξcrit = 1/6 with 3 νR , and Rξ -gauge sign flip at α = 11/12,
Theorem 6.1), and classify simultaneous a0 = a1 = 0 cancellation (Theorem 6.2), proving the
strict no-go bound ξ¯ < 1/4, the minimal-scalar N = 2 vector ray (2, 2, 1), and the unique
N = 4 SYM point ξ = 1/6.
R√
Epistemic scope. We make no claim that the power-law UV coefficient ΛD−2
g R fixes the
renormalized physical Newton constant Gphys independently of UV completion or renormalization
conditions. As emphasized by Adler [2] and Visser [3], power divergences vanish in dimensional
regularization without mass scales, and our own Theorem 5.3 and Corollary 3.2 quantify precisely
how non-positive regulators and uniform-cutoff off-shell gauge choices alter the sign. What is
mathematically sharp and unambiguous here are the exact local Seeley–DeWitt coefficients, their
convention-invariance and Hodge-spectral structure, their exact regulator moments, and the
formal verification boundary documented in Section 7.

2

Geometric Setup, IR Regularization, and Sign-Convention
Covariance

2.1

Manifold, Connection, and Clifford Conventions

Let (M D , g) be a closed (compact, boundaryless, oriented) D-dimensional smooth Riemannian
spin manifold (D ≥ 3) equipped with its unique torsion-free, metric-compatible Levi-Civita
connection ∇ (extended to the spinor bundle S(M ) via the standard spin connection). Because
∂M = ∅, all boundary Seeley–DeWitt coefficients (a1/2 , a3/2 , . . . ) vanish identically [9, 10], and
integration by parts produces no boundary terms.
To make sign-convention dependence completely explicit, we introduce four independent
binary parameters (σR , σ∆ , σγ , σE ) ∈ {+1, −1}4 :
1. Curvature sign σR : Let Rstd denote the standard scalar curvature convention in which the
unit round sphere S D has Rstd (S D ) = +D(D − 1) > 0, obtained from
Ra bcd = ∂c Γa bd − ∂d Γa bc + Γa ce Γe bd − Γa de Γe bc ,
An arbitrary convention defines Rconv := σR Rstd .
3

Rbd = Ra bad ,

Rstd = g bd Rbd .

(1)


2. Laplacian sign σ∆ : Let ∇2 := g µν ∇µ ∇ν denote the negative-semidefinite connection Laplacian
(∂ 2 eik·x = −k 2 eik·x in flat RD ), so −∇2 ≥ 0. An arbitrary convention defines ∆conv := σ∆ ∇2 ;
the positive Laplace-type operator is always P = −σ∆ ∆conv + X = −∇2 + X, where X is a
smooth local endomorphism of the field bundle V → M .
3. Euclidean Clifford signature σγ : The Clifford matrices satisfy
(γ µ )† = σγ γ µ ,

{γ µ , γ ν } = 2σγ g µν Ids ,

ds (D) = 2⌊D/2⌋ .

(2)

Thus σγ = +1 gives Hermitian γ µ with (γ µ )2 = +1 and anti-Hermitian Euclidean Dirac
†
operator DE = γ µ ∇µ (DE
= −DE on closed M ), whereas σγ = −1 gives anti-Hermitian γ µ
†
†
µ
2
with (γ ) = −1 and Hermitian DE
= +DE . In both cases DE
= −σγ DE .
4. Euclidean Einstein–Hilbert sign σE : Starting from Lorentzian signature (−, +, . . . , +) with
(L)
1 R D √
SEH = 16πG
d x −g Rstd , Wick rotation t = −iτ transforms the path-integral weight as
(L)
(E)
iS
−S
e
→e
(i.e. iS (L) → −S (E) ), yielding
(E)

SEH = −

σE
16πG

Z

√
dD x g Rconv .

(3)

M

Physical Wick matching requires σE Rconv = Rstd , i.e. σE = σR .

2.2

IR-Regularized Proper-Time Effective Action and Zero-Mode Decoupling

On a closed manifold, massless minimal scalars
(P = −∇2 ) and ghosts possess zero modes
R ∞ ds
(ker P ̸= {0}), so the unprojected integral ε s Tr e−sP diverges at s → ∞. To make the
functional mathematically well-defined, let Π⊥ denote the L2 -orthogonal projection onto (ker P )⊥ ,
set P⊥ := P |(ker P )⊥ , and introduce a proper-time UV regulator profile f : (0, ∞) → R together
with an IR damping mass µ > 0:
ln det ′f,Λ,µ (P ) := −

Z ∞
0


ds
2
f (Λ2 s) e−µ s Tr e−sP⊥ ,
s

(4)

where f is piecewise continuous, f (u) = O(up ) as u → 0+ with p > D/2 − 1 (so the a1 UV integral
converges; for the sharp Schwinger cutoff fsharp (u) = 1u≥1 , f vanishes identically on (0, 1)), and
f (u) → 1 as u → ∞. On a closed manifold (M D , g), any positive elliptic Laplace-type operator
P = −∇2 + X admits the standard small-s heat-kernel asymptotic expansion [9, 10]


−sP

Tr e


∞
X
1
∼
sk
(4πs)D/2 k=0

Z
M

√
dD x g tr ak (x; P )

(s → 0+ ),

(5)

with local Seeley–DeWitt coefficients
a0 (x; P ) = IV ,

1
a1 (x; P ) = Rstd IV − X(x).
6

(6)

Lemma 2.1 (Zero-Mode Decoupling in Power-Law UV Coefficients). Let P = −∇2 + X ≥ 0 be
a self-adjoint Laplace-type operator on a closed manifold (M D , g) (D ≥ 3) with finite-dimensional
kernel n0 := dim ker P < ∞, and let f satisfy f (u) = O(up ) (p > D/2 − 1) as u → 0+ and
f (u) = 1 + O(u−δ ) (δ > 0) as u → ∞. Then as Λ/µ → ∞:
(a) The kernel subtraction Tr(e−sP⊥ ) = Tr(e−sP ) − n0 modifies ln det ′f,Λ,µ (P ) by
∆zm = +n0

Z ∞
0

Λ2
ds
2
f (Λ2 s) e−µ s = n0 ln 2
s
µ

R
√
leaving the ΛD−2 M dD x g Rstd coefficient strictly invariant.

4

!

+ O(1),

(7)


(b) In the small-s trace expansion (4πs)D/2 Tr(e−sP⊥ ), the subtraction −n0 shifts only the scaleinvariant k = D/2 term (when D is even) by −(4π)D/2 n0 / Vol(M ) in the spatial average of
tr aD/2 , and does not alter a0 or a1 for any D ≥ 3.
Proof.
Splitting the integral for ∆zm at s = Λ−2 (i.e. u = 1 with u = Λ2 s), on (0, 1) we have
R 1 −1
−(µ/Λ)2 u du = O(1) since f (u) = O(up ) with p > 0. On [1, ∞), writing f (u) = 1 +
0 u f (u)e
R
R
2
[f (u) − 1] gives 1∞ u−1 e−(µ/Λ) u du = ln(Λ2 /µ2 ) − γE + O(µ2 /Λ2 ), while 1∞ u−1 |f (u) − 1| du < ∞
by f (u) − 1 = O(u−δ ). Since D ≥ 3, ΛD−2 dominates ln(Λ2 /µ2 ) strictly. Part (b) follows directly
from (4πs)D/2 (−n0 ) = −(4π)D/2 n0 sD/2 , which carries exponent k = D/2 > 1.
Define the dimensionless cutoff Mellin moment of order D − 2 by
MD−2 [f ] :=

Z ∞
0

u−D/2 f (u) du.

(8)

Inserting (5) into (4) and substituting u = Λ2 s (so 0∞ s−D/2 f (Λ2 s)e−µ s ds = ΛD−2 MD−2 [f ] +
O(µ2 ΛD−4 ) for D > 4 and +O(µ2 ln(Λ2 /µ2 )) for D = 4), a bosonic field with W (E) = 12 ln det′ (P )
and a Grassmann field with W (E) = − 12 ln det′ (P ) both yield a local scalar-curvature effective
action of the unified form
2

R

(eff)

(E)

WR,total = −

A1

MD−2 [f ] D−2
Λ
2(4π)D/2

Z

√
dD x g Rstd ,

(9)

M
(eff)

where for each bosonic Laplace-type operator Pb with factor + 12 ln det′ (Pb ), ∆A1

= + tr a1,R (Pb )/Rstd ,
(eff)
′
1
and for each Grassmann operator Pf with − 2 ln det (Pf ), ∆A1 = − tr a1,R (Pf )/Rstd . ComparR D √
(E)
1
ing (9) with SEH = − 16πG
d x g Rstd gives
ind
(eff)

1
8π
A
M2 [f ] 2
D=4
(eff)
=
Λ .
A1 MD−2 [f ] ΛD−2 −−−−→ 1
D/2
Gind
2π
(4π)

2.3

(10)

Clifford–Lichnerowicz Rigor and Sign-Convention Covariance

For a Euclidean Dirac spinor on (M D , g), the anti-Hermitian kinetic operator is Dkin := DE
†
†
when σγ = +1 (where DE
= −DE ) and Dkin := iDE when σγ = −1 (where DE
= +DE ),
†
†
2
so that Dkin = −Dkin and Dkin Dkin = −σγ DE in both Clifford conventions. With action
R
√
(E)
SF = dD x g ψ̄(Dkin + m)ψ, functional integration yields Wferm = − ln det′ (Dkin + m) =
†
2 and the determinant phase iΘ (eta
− 21 ln det′ (PD + m2 ) − iΘ, where PD := DE
DE = −σγ DE
R√
invariants and global anomalies) does not contribute to the local UV coefficient of ΛD−2
g R.
We now resolve the Clifford sign ambiguity completely.
Theorem 2.2 (Clifford-Signature and 8-Tuple Sign-Convention Covariance). Let (M D , g) (D ≥ 2)
be a closed Riemannian spin manifold with Levi-Civita spin connection and Clifford algebra (2)
of signature σγ ∈ {+1, −1}.
(a) The spin connection curvature is Ωµν = [∇µ , ∇ν ] = 12 Rρσµν M ρσ with spin generators M ab =
σγ a b
ab c
bc a
ac b
4 [γ , γ ] satisfying [M , γ ] = g γ − g γ . Consequently,
2
DE
= σγ ∇2 −

σγ
Rstd Ids ,
4

(11)

†
2 satisfies the Clifford-signature-invariant
and the positive operator PD := DE
DE = −σγ DE
Lichnerowicz identity [11]

1
PD = −∇2 + Rstd Ids
4
5

(∀ σγ ∈ {+1, −1}).

(12)


1
(b) Per Dirac spinor component, a1,R (PD ) = ( 16 − 41 )Rstd = − 12
Rstd , so after tracing over
⌊D/2⌋
ds (D) = 2
spin components and applying the Grassmann sign flip,
(eff)

A1
(eff)

yielding A1

(Dirac; D) = +

2⌊D/2⌋
>0
12

(∀ D ≥ 2),

(13)

(Dirac; 4) = + 13 .

(c) Across all 24 = 16 convention tuples (σR , σ∆ , σγ , σE ) ∈ {±1}4 , the extracted induced Newton
coupling acquires the multiplicative factor
2 2
C(σR , σ∆ , σγ , σE ) = σE σR σ∆
σγ = σE σR .

(14)

3
Hence G−1
ind is strictly invariant under all 2 = 8 Wick-matched conventions (σE = σR ), and
flips sign under all 8 unphysical mismatches (σE = −σR ).

Proof. Using {γ a , γ b } = 2σγ g ab , direct commutator algebra gives
h

σγ a b
c
4 [γ , γ ], γ

i

σ


= 2γ γ a {γ b , γ c } − {γ a , γ c }γ b = σγ2 (g bc γ a − g ac γ b ) = g bc γ a − g ac γ b .

Covariant constancy of γ c implies 0 = [∇µ , ∇ν ]γ c = [Ωµν , γ c ] + Rc dµν γ d , which is uniquely solved
2 =
by Ωµν = 12 Rcdµν M cd because [ 12 Rabµν M ab , γ c ] = Rabµν g bc γ a = −Rc aµν γ a . Expanding DE
σ
γ
1
1
γ µ γ ν ∇µ ∇ν = 2 {γ µ , γ ν }∇µ ∇ν + 2 γ µ γ ν [∇µ , ∇ν ] gives σγ ∇2 + 8 Rcdµν γ µ γ ν γ c γ d . Decomposing
γ ν γ c γ d = γ [ν γ c γ d] + σγ (g νc γ d − g νd γ c + g cd γ ν ), the totally antisymmetric term vanishes by the
first Bianchi identity Rc[dµν] = 0 and the g cd term vanishes by Rcdµν = −Rdcµν , leaving
Rcdµν γ µ γ ν γ c γ d = 2σγ Rcdµ c γ µ γ d = −2σγ Rµd 21 {γ µ , γ d } = −2σγ2 Rstd Ids = −2Rstd Ids ,
where Rcdµ c = −Rdµ in the curvature convention (1) (independently verified over Z[i] in 4D
σ
for both σγ = ±1 in Suite 1 of src/exact_verify.py). Multiplying by 8γ gives 12 γ µ γ ν Ωµν =
σ
†
2 uses (−σ )(−σ ) = +1, yielding (12)
− 4γ Rstd Ids , proving (11). Forming PD = DE
DE = −σγ DE
γ
γ
1
2
2
2
independently of σγ (and PD + m = −∇ + 4 Rstd + m for massive fermions in both conventions).
2 = σ 2 = 1 (machine-checked in Lean 4 Theorems
Parts (b) and (c) follow from (6), (3), and σ∆
γ
lichnerowicz_clifford_invariant through dirac_A1_eff_D4).
We also close the background gauge-curvature gap of Version 1.
Proposition 2.3 (Tracelessness of Background Gauge Field Strength in a1 ). For a Yang–Mills
field in background Feynman gauge on (M D , g) with arbitrary background field strength Fµν (in the
adjoint representation), the fluctuation operator is (P1 )µ ν = −δ µ ν ∇2 + Rµ ν − 2igYM F µ ν . Because
Fµν = −Fνµ is antisymmetric in its spacetime indices, trLor (F µ ν ) = g µν Fµν = 0 identically. Hence
setting Fµν = 0 is without loss of generality for a1 (though Fµν contributes via tr(E 2 ) ∝ Fµν F µν
to a2 ).
Proof. In an orthonormal frame at any point x ∈ M , Faa = −Faa =⇒ Faa = 0 for every
P
a = 1, . . . , D, so D
a=1 Faa = 0 (formalized in Lean 4 Theorem antisymmetric_trace_zero).

3

Global Hodge Diagonalization and Exact (D, α) Gauge-Artifact
Isolation

In Version 1, the vector sector was treated only in D = 4 Feynman gauge (α = 1), with a
qualitative caveat about off-shell gauge dependence. We now derive the exact closed-form (D, α)
result on every closed Riemannian manifold (M D , g) with Fµν = 0.
6


Consider an Abelian (or per-generator Yang–Mills with Fµν = 0) 1-form gauge field Aµ with
1
covariant Rξ -gauge fixing term 2α
(∇µRAµ )2 (α > 0). Integrating by parts on the closed manifold
√
D
M , the quadratic vector action is 12 M dD x g Aµ (P1,α )µ ν Aν with non-minimal operator
1
(P1,α ) ν = −δ ν ∇ + R ν + 1 −
∇µ ∇ν ,
α
µ

µ


µ

2


(15)

accompanied by the complex Grassmann Faddeev–Popov ghost operator Pgh = −∇2 = ∆0 on
scalar 0-forms.
Theorem 3.1 (Global Hodge Diagonalization of P1,α on Arbitrary Closed Manifolds). Let
(M D , g) (D ≥ 3) be any closed Riemannian manifold (not necessarily Einstein), and let ∆1 =
d∗ d + dd∗ = −∇2 + Ric be the Hodge–de Rham Laplacian on 1-forms and ∆0 = d∗ d = −∇2 on
0-forms. Then:
(a) P1,α = d∗ d + α−1 dd∗ , which preserves the L2 -orthogonal Hodge decomposition
Ω1 (M ) = H1 (M ) ⊕ im(d∗ ) ⊕ im(d),

(16)

acting as 0 on harmonic 1-forms H1 (M ) (dim = b1 (M )), as ∆1 |im(d∗ ) (independent of α) on
co-exact 1-forms im(d∗ ), and as α−1 d ◦ ∆0 ◦ d−1 on exact 1-forms im(d) ∼
= Ω0⊥ (M ).
(b) For every s > 0 and every α > 0, the heat traces satisfy the exact global identity


TrΩ1 e−sP1,α = TrΩ1 e−s∆1 + TrΩ0 e−(s/α)∆0 − TrΩ0 e−s∆0 ,

(17)

in which the b0 (M ) = dim ker ∆0 scalar zero modes cancel identically.
(c) Consequently, for every integer k ≥ 0, the integrated Seeley–DeWitt coefficients of P1,α obey
Z
M

tr ak (P1,α ) dVg =

Z
M


tr ak (∆1 ) dVg + αD/2−k − 1

Z
M

ak (∆0 ) dVg .

(18)

Proof. On 1-forms, the codifferential is d∗ A = −∇ν Aν , so (dd∗ A)µ = −∇µ (∇ν Aν ). By the
Weitzenböck–Bochner identity ∆1 = d∗ d + dd∗ = −∇2 + Ric, (15) becomes
1
1
P1,α = ∆1 − 1 −
dd∗ = d∗ d + dd∗ .
α
α


Since d2 = 0 and (d∗ )2 = 0, P1,α annihilates H1 = ker d ∩ ker d∗ , reduces to d∗ d = ∆1 on im(d∗ ) ⊂
ker d∗ , and satisfies P1,α (dϕ) = α−1 dd∗ (dϕ) = α−1 d(∆0 ϕ) on im(d). Because d : Ω0⊥ (M ) → im(d)
is a linear isomorphism intertwining α−1 ∆0 with P1,α |im(d) , the non-zero spectrum of P1,α |im(d)
equals α−1 Spec′ (∆0 ), while ∆1 |im(d) has spectrum Spec′ (∆0 ). Hence
TrΩ1 (e−sP1,α ) − TrΩ1 (e−s∆1 ) = TrΩ0 (e−(s/α)∆0 ) − TrΩ0 (e−s∆0 ) = TrΩ0 (e−(s/α)∆0 ) − TrΩ0 (e−s∆0 ),
⊥

⊥

since subtracting b0 (M ) from both terms cancels identically. Substituting the asymptotic expansion (5) into TrΩ0 (e−(s/α)∆0 ) sends sk−D/2 7→ (s/α)k−D/2 = αD/2−k sk−D/2 , proving (18).
Corollary 3.2 (Exact (D, α) Vector+Ghost Coefficient, Critical Dimension D = 8, and D = 4
Sign Flip). Under a uniform proper-time regulator f (Λ2 s) applied identically to P1,α and the
(E)
complex ghost Pgh = ∆0 in Wgauge = 12 ln det′ (P1,α ) − ln det′ (Pgh ):
(a) In arbitrary dimension D ≥ 3 and gauge α > 0, per gauge generator:
(eff)

A1

(vector + gh; D, α) =

D−8
αD/2−1 − 1
D − 9 + αD/2−1
+
=
.
6 }
6
6
| {z
|
{z
}
(phys)

A1

(D)

7

cutoff artifact

(19)


(eff)

Table 1: Exact arbitrary-dimension induced-gravity coefficients A1 (D) across D = 3, . . . , 10
(verified by src/exact_verify.py Suite 2 and Lean 4 Theorems 5, 9–12). Conformal scalars flip
sign across D = 4; Hodge/Feynman gauge bosons flip sign across the critical dimension D = 8;
Dirac fermions remain strictly positive in every dimension.
D

ξc (D)

Conformal scalar

Dirac fermion

Gauge+gh (α = 1)

Gauge+gh (naive α → 0+ )

3
4
5
6
7
8
9
10

1/8
1/6
3/16
1/5
5/24
3/14
7/32
2/9

+1/24
0
−1/48
−1/30
−1/24
−1/21
−5/96
−1/18

+1/6
+1/3
+1/3
+2/3
+2/3
+4/3
+4/3
+8/3

−5/6
−2/3
−1/2
−1/3
−1/6
0
+1/6
+1/3

−1
−5/6
−2/3
−1/2
−1/3
−1/6
0
+1/6

(b) Feynman–Hodge coincidence: At α = 1, the longitudinal mode and one real ghost share
identical eigenvalues and identical proper-time cutoffs, cancelling mode-by-mode so that
(eff)
(phys)
A1 (D, 1) = A1
(D) = D−8
6 matches the gauge-invariant Hodge-projected effective action
′
′
1
1
∗
ln
det
(∆
|
)
−
ln
det
(∆
1 im(d )
0 ).
2
2
(c) Physical critical dimension D = 8: For Hodge-projected (or Feynman-gauge) gauge bosons,
(phys)
A1
(D) < 0 for 3 ≤ D ≤ 7, vanishes identically at D = 8, and becomes strictly positive
(phys)
D−2
(A1
(D) > 0) for all D ≥ 9. By contrast, a conformally coupled scalar with ξc (D) = 4(D−1)
has
D−2
4−D
1
(eff)
=
,
(20)
A1 (conf. scalar; D) = −
6 4(D − 1)
12(D − 1)
1
> 0 at D = 3, 0 at D = 4, and strictly negative for all D ≥ 5.
which is + 24

(d) Resolution of the D = 4 Landau vs. Feynman discrepancy and sign-flip threshold α∗ = 5: In
(eff)
+
D = 4, A1 (4, α) = α−5
6 . In the naive uniform-cutoff Landau limit α → 0 , longitudinal
eigenvalues λl /α → ∞ decouple above Λ while both real ghosts remain below Λ, giving − 56
rather than the Hodge-projected value − 23 (which retains only the Jacobian-reduced factor
(eff)

− 12 ln det′ ∆0 ). Moreover, A1 (4, α) vanishes at α∗ = 5 (generally α∗ (D) = (9 − D)2/(D−2)
for 3 ≤ D ≤ 8) and turns positive for α > 5.
Proof. For ∆1 = −∇2 + Ric in D dimensions, tr I = D and tr Ric = Rstd , so tr a1,R (∆1 ) =
1
(D
6 − 1)Rstd . Subtracting the complex ghost (−2 · 6 Rstd ) and adding the k = 1 gauge shift
1
D/2−1 − 1)R
std from (18) gives (19). Parts (b)–(d) follow immediately (machine-checked in
6 (α
Lean 4 Theorems conformal_scalar_A1_formula through vector_Rxi_D4_sign_flip).
Theorem 3.3 (Unique Gauge-Independence of aD/2 in the Infinite Even-D Tower). In any
even dimension D = 2m (m ≥ 2), across the entire infinite Seeley–DeWitt
tower {ak (P1,α ) −
R
2m , g) with
a
2ak (∆0 )}∞
on
any
closed
Riemannian
manifold
(M
(∆
)
dV
̸
=
0, the coefficient
0
g
k
k=0
M
index k is independent of α > 0 if and only if k = m = D/2 (in D = 4, uniquely the logarithmic
conformal-anomaly coefficient a2 ).
Proof. By (18), the α-dependent shift in the k-th integrated coefficient is (αm−k −1) M ak (∆0 ) dVg ,
which vanishes identically for all α > 0 iff m − k = 0, i.e. k = m = D/2 (Lean 4 Theorem
unique_gauge_invariant_sdw_index).
R

8


(a) Unified A1(eff) Across Dimensions D ∈ [3, 11]

3.0
2.5
2.0

2.0
1.5

Critical D = 8 (A1 = 0)

1.0
0.5
0.0

0.5
0.0

−0.5

α * = 5 (sign flip)

−1.0

−0.5
−1.0

SM flip α = 11
12

1.0

1.5
A1(eff)(4, α)

Unified coefficient A1(eff)

(b) D = 4 Uniform-Cutoff Rξ-Gauge Artifact

Gauge vector + ghosts: (D − 8)/6
Conformal scalar: (4 − D)/[12(D − 1)]
Minimal real scalar: +1/6
Dirac fermion: 2⌊D/2⌋/12

3

4

Landau α → 0 + : −5/6

−1.5

D = 4: A1conf = 0

5

6

7

8

Spacetime dimension D

9

10

−2.0

11

0

1

2

3

Single gauge boson: (α − 5)/6
SM (no νR, ξ = 0): 2α − 11/6
Feynman / Hodge (α = 1)

4

Gauge-fixing parameter α

5

6

(eff)

Figure 1: (a) Dimension dependence of A1 (D) across D ∈ [3, 11], showing the conformal scalar
zero at D = 4, universal Dirac positivity, and the physical gauge-boson critical dimension D = 8.
(eff)
(b) D = 4 uniform-cutoff Rξ -gauge artifact A1 (4, α) = (α − 5)/6 (single generator, flipping
sign at α∗ = 5) and Standard Model (no νR , ξ = 0) curve ASM
1 (α) = 2α − 11/6 (flipping sign at
α = 11/12, just 8.3% below Feynman gauge α = 1).

4

Exact Zero-Float Euler–Maclaurin Spectral Proofs on Unit S 4

Version 1 verified the D = 4 a1 entries numerically on the unit round 4-sphere S 4 (radius r = 1,
2
volume V = Vol(S 4 ) = 8π3 , R = 12, Ric2 = 36, Riem2 = 24, Euler characteristic χ(S 4 ) = 2,
normalization V /(4π)2 = 16 ) by truncating eigenvalue sums at l ≤ 4000. We replace that floatingpoint procedure with an exact closed-form proof recovering a0 , a1 , a2 , a3 , a4 identically as rational
numbers.
Recall the exact closed-form spectra on unit S 4 [12, 13]:
(0)

∆0 : λl

(0)

= l(l + 3) = x2 − 49 ,

dl


= 16 (2l + 3)(l + 1)(l + 2) = 13 x3 − 41 x , x = l + 32 , l ≥ 0
(21)

2
PD = −DE
:

(D)
λl = (l + 2)2 = n2 ,
(1,⊥)

∆⊥
1 : λl

(D)
dl = 43 (l + 1)(l + 2)(l + 3) = 34 (n3 − n),
(1,⊥)

= (l + 1)(l + 2) = x2 − 41 , dl

= 12 l(l + 3)(2l + 3) = x3 − 49 x,
(1,⊥)

n = l + 2, l ≥ 0
(22)

x = l + 32 , l ≥ 1
(23)

(1,⊥)

where l = 1 in (23) gives the SO(5) Killing 1-form anchor λ1
= 6, d1
= 10 = dim SO(5) (all
three polynomial identities are machine-checked for all l ∈ N in Lean 4 Theorems s4_scalar_spectrum_identity–
s4_killing_1form_anchor_and_offset). Observe the exact missing-mode degeneracies when
extending the sums down to xk = k + 21 (k ≥ 0) or n ≥ 1:
• Scalar: at x = 12 (l = −1), 13 (x3 − 41 x) = 0 identically.
• Dirac: at n = 1 (l = −1), 43 (n3 − n) = 0 identically.
• Co-exact 1-forms: at x = 32 (l = 0), x3 − 94 x = 0, whereas at x = 12 (l = −1), x3 − 94 x = −1 with
2
⊥
e−s(x −1/4) |x=1/2 = e0 = 1. Subtracting that single term adds +1 identically to Tr(e−s∆1 ).
Because b1 (S 4 ) = 0 and b0 (S 4 ) = 1, the full Hodge–de Rham 1-form heat trace is Tr(e−s∆1 ) =
⊥
Tr(e−s∆1 ) + Tr(e−s∆0 ) − 1, in which the +1 offset from x = 12 and the −1 scalar zero-mode
subtraction cancel identically!

9


Lemma 4.1 (Euler–Maclaurin Asymptotics of Odd-Moment Gaussian Sums). For odd q ∈ {1, 3},
P
P
1 q −s(k+1/2)2
q −sn2 (s > 0). For every integer
define Sq (s) := ∞
and Iq (s) := ∞
k=0 (k + 2 ) e
n=1 n e
M ≥ (q + 1)/2, as s → 0+ :


Sq (s) =

Γ q+1
2


Iq (s) =

M −(q+1)/2

+
2 s(q+1)/2
Γ q+1
2

X
j=0
M −(q+1)/2

+
2 s(q+1)/2

X
j=0


(−s)j 
(S)
ζ −q − 2j, 21 + RM (s),
j!

(24)

(−s)j
(I)
ζ(−q − 2j) + RM (s),
j!

(25)

where ζ(−n, a) = −Bn+1 (a)/(n + 1), ζ(−n) = −Bn+1 /(n + 1), and the remainders satisfy
(S)
(I)
|RM (s)|, |RM (s)| ≤ Cq,M sM −(q+1)/2 .
(2m−1)

2

Proof. Let gq (t) = tq e−st ∈ S([0, ∞)). Since q is odd, gq (0) = 0 and gq
(0) is non-zero
(q+2j)
(q+2j)!
j
solely when 2m − 1 = q + 2j (j ≥ 0), where gq
(0) = j! (−s) . Applying the standard
Euler–Maclaurin summation formula on [0, ∞) gives
Iq (s) =

Z ∞
0

gq (t) dt −

M
X
B2m

(2m)!
m=1

gq(2m−1) (0) −

1
(2M )!

Z ∞
0

e2M (t) g (2M ) (t) dt,
B
q

e2M (t) = B2M (t−⌊t⌋) satisfies |B
e2M (t)| ≤ |B2M |. Substituting ∞ tq e−st dt = 1 Γ( q+1 )s−(q+1)/2
where B
0
2
2
j
Bq+2j+1 (q+2j)!
j = (−s) ζ(−q − 2j) produces (25). Rescaling u = √s t gives g (2M ) (t) =
and − (q+2j+1)!
(−s)
q
j!
j!
√
(I)
2M |
M −(q+1)/2 . The
M
−q/2
s
Hq,2M ( s t) with Hq,2M ∈ S([0, ∞)), hence |RM (s)| ≤ |B
(2M )! ∥Hq,2M ∥L1 s
2

R

e2M (t− 1 ) and boundary
midpoint Euler–Maclaurin formula with shifted periodic Bernoulli kernel B
2
1
1−2m
values B2m ( 2 ) = −(1 − 2
)B2m yields (24) identically.

Theorem 4.2 (Exact Rational Seeley–DeWitt Tower on Unit S 4 ). Expanding 6s2 Tr(e−sP ) =
P4
1
1
1
k
5
4
k=0 (tr ak ) s + O(s ) on unit S via (21)–(23) and Lemma 4.1 (using ζ(−1, 2 ) = 24 , ζ(−3, 2 ) =
7
1
1
− 960 , ζ(−1) = − 12 , ζ(−3) = 120 ) yields the exact rational coefficients listed in Table 2. In
particular:
(a) Every a0 , a1 , a2 entry matches the universal Vassilevich curvature formula [10]
tr a2 (P ) =


1
tr −60RX + 180X 2 + 30 Ωµν Ωµν + (5R2 − 2 Ric2 +2 Riem2 )I
360

(26)

on unit S 4 (5R2 − 2 Ric2 +2 Riem2 = 696, tr(Ω2 )Dirac = −12, tr(Ω2 )1−form = −24) identically:
4
29
a2 (∆0 ) = 15
, tr a2 (PD ) = 11
15 , and tr a2 (∆1 ) = − 15 .
(b) For Rξ -gauge Maxwell+ghosts on unit S 4 , the unprojected local trace 6s2 [Tr(e−sP1,α ) −
2 Tr(e−s∆0 )] equals
(1 + α2 ) + (2α − 10) s −

62 2
s +
15


74
178 3
−
s +
63α
63


149
331 4
−
s + O(s5 ),
315α2 315


(27)

(eff)

confirming A1 (4, α) = 2α−10
= α−5
12
6 , exact α-invariance uniquely at k = 2, and the
V
62
31
31
4
exact Christensen–Duff Maxwell conformal anomaly 12 · (4π)
2 · (− 15 ) = − 90 = − 180 χ(S ) [14].
Subtracting the two real ghost zero modes adds +12 to a2 , giving + 118
15 (likewise α-independent),
while leaving a0 and a1 unchanged.
Proof. Direct exact rational multiplication of the Taylor series of e9s/4 and es/4 with (24)–(25)
2
yields every entry in Table 2; for example, for ∆0 , 6s2 · e9s/4 · 31 (S3 − 14 S1 ) = 2(1 + 94 s + 81
32 s +
7
1
74 3
149 4
2
5
· · · )( 12 − 18 s + (− 960
− 96
)s2 + · · · ) = 1 + 2s + 29
15 s + 63 s + 315 s + O(s ). All identities through
a2 (and Vassilevich cross-checks) are formalized in Lean 4 Theorems s4_em_scalar_a0_a1_a2–
s4_vector_ghost_Rxi_exact, and all coefficients through a4 are verified with zero floating point
in Suite 3 of src/exact_verify.py.
10


Table 2: Exact analytical Seeley–DeWitt coefficients tr ak on unit S 4 (R = 12, V /(4π)2 = 1/6)
extracted by Euler–Maclaurin summation (Theorem 4.2), matching Vassilevich formulas for
a0 , a1 , a2 identically. For Rξ Maxwell+ghosts, a2 is the unique α-independent coefficient.

5

Operator on unit S 4

tr a0

tr a1

tr a2

tr a3

tr a4

Scalar ∆0
2
Dirac PD = −DE
Co-exact 1-form ∆⊥
1
Feynman 1-form ∆1
Vector+gh (α = 1, unproj.)
Vector+gh (Rξ , unproj.)
Vector+gh (Rξ , zm-proj.)

1
4
3
4
2
1 + α2
1 + α2

+2 (= +R/6)
−4 (= −R/3)
−6 (= −R/2)
−4 (= −R/3)
−8 (= − 32 R)
2α − 10
2α − 10

29/15
11/15
19/5
−4/15
−62/15
−62/15
+118/15

74/63
31/315
−10/21
44/63
−104/63
178
74
63α − 63
74
178
63α − 63

149/315
41/1260
−11/105
116/315
−26/45
149
331
315α2 − 315
331
149
315α2 − 315

Proper-Time Regulator Universality and Pauli–Villars Dichotomy

We now determine precisely which UV regulator profiles f (u) preserve the
sign of G−1
ind and which
R√
D−2
can invert it. By (10), the entire regulator dependence of the Λ
g R coefficient enters
R
through the single Mellin moment MD−2 [f ] = 0∞ u−D/2 f (u) du.
Theorem 5.1 (Positive-Profile Universality and Exact D = 4 Moments). Let f : (0, ∞) → [0, ∞)
be piecewise continuous, not identically zero, with MD−2 [f ] < ∞. Then MD−2 [f ] > 0 strictly;
(eff)
consequently, every non-negative proper-time regulator preserves sgn(G−1
) and
ind ) = sgn(A1
1
preserves all inter-species ratios identically. In D = 4, whenever f ∈ C ([0, ∞)) with
f (u) = o(u)
R
as u → 0+ and f (u) = O(1) as u → ∞, integration by parts yields M2 [f ] = 0∞ u−1 f ′ (u) du,
giving the exact benchmark moments:
M2 [1u≥1 ] = 1,

M2 [1−(1+u)e−u ] = 1,

M2 [(1−e−u )2 ] = 2 ln 2,

4
M2 [(1−e−u )3 ] = 3 ln .
3
(28)

Proof. Strict positivity of MD−2 [f ] follows immediately from u−D/2
f (u) ≥ 0 and non-triviality
of
R ∞ −1 ′
R ∞ −1 ′
−2
−1
∞
f . For D = 4, integrating u f (u) by parts gives [−uR f (u)]0 + 0 u f (u) du = 0 u f (u) du.
For f (u) = 1 − (1 +
u)e−u , f ′ (u) = ue−u , so M2 = 0∞ e−u du = 1. For (1 − e−u )2 and (1 − e−u )3 ,
R ∞ −1 −au
Frullani’s identity 0 u (e
− e−bu ) du = ln(b/a) yields 2 ln 2 and 3 ln(4/3) (verified in Suite 4
of src/exact_verify.py).
A subtler and physically crucial class is Pauli–Villars regularization,
fPV (u) =

K
X

cj e−rj u ,

c0 = 1,

r0 = 0 < r1 < · · · < rK ,

(29)

j=0

where cj ∈ R alternate in sign (bosonic and Grassmann regulator fields of mass squared rj Λ2 ).
Because the weights cj are signed, positivity of fPV (u) and M2 [fPV ] is non-obvious. When
PK
PK
j=0 cj = 0 and
j=1 cj rj = 0, Frullani’s identity yields the exact D = 4 Mellin moment
M2 [fPV ] =

Z ∞
0

K
′ (u)
X
fPV
du = −
cj rj
u
j=1

Z ∞ −rj u
e
− e−u
0

u

du =

K
X

cj rj ln rj .

(30)

j=1

Theorem 5.2 (Minimal Vandermonde Pauli–Villars Strict Positivity). For every order K ≥ 2
and every strictly increasing sequence of positive mass-squared ratios 0 = r0 < r1 < · · · < rK ,
let (c1 , . . . , cK ) be the unique solution of the minimal Vandermonde UV-cancellation system
PK
m
j=0 cj rj = 0 for m = 0, 1, . . . , K − 1 (c0 = 1). Then:
11


(a) cj = (−1)K

Q

K
i=1 ri

. Q

0≤i≤K (rj − ri ) for every 0 ≤ j ≤ K.
i̸=j

(b) The regulator profile admits the exact Hermite–Genocchi simplex representation
K
Y

(K)
fPV (u) =

!

ri uK

Z

i=1

∆K

where ∆K = {(t1 , . . . , tK ) ∈ [0, 1]K :

exp −u

K
X

!

ti ri dt1 · · · dtK > 0

(∀ u > 0),

(31)

i=1
i=1 ti ≤ 1}.

PK

(c) Consequently, for every K ≥ 2 and every dimension D with 2 < D < 2K + 2 (i.e. 3 ≤ D ≤
2K + 1 for integer D), the Mellin moment is strictly positive:
h

(K)
MD−2 fPV

i


=Γ

K +1− D
2


K
Y
i=1

K
X

!Z

ri
∆K

!−(K+1−D/2)

dt1 · · · dtK > 0.

ti ri

(32)

i=1

r2
ln(r2 /r1 ) > 0; K = 3 with (1, 2, 3) gives M2 =
In D = 4, e.g. K = 2 gives M2 = rr21−r
1
ln(64/27) > 0; and K = 3 with (1, 2, 4) gives M2 = 34 ln 2 > 0.

Proof. By Lagrange interpolation of the polynomial p(r) = K
i=1 (1−r/ri ) of degree K at the K +1
nodes r0 , . . . , rK (which satisfies p(0) = 1 and p(rj ) = 0 for j ≥ 1), the K-th divided difference of
any polynomial of degree < K vanishes while [r0 , . . . , rK ]rm = 0 for 0 ≤ m ≤ K − 1. Multiplying
Q
Q
the weights wj = i̸=j (rj − ri )−1 by (−1)K K
i=1 ri normalizes w0 to c0 = 1 and yields part (a)
(checked algebraically for K = 2, 3 in Lean 4 Theorems pv_K2_vandermonde_cancellation
Q
(K)
−ru ).
and pv_K3_vandermonde_cancellation). Thus fPV (u) = (−1)K ( K
i=1 ri )[r0 , . . . , rK ]r (e
Applying the Hermite–Genocchi integral formula for the K-th divided difference of g(r) = e−ru
(whose K-th derivative is (−u)K e−ru ) cancels (−1)K (−1)K = +1 and yields (31) directly. Because
(K)
the integrand in (31) is strictly positive on ∆K , fPV (u) > 0 for every u > 0, and Fubini–Tonelli
integration against u−D/2 du gives part (c) (convergent since K + 1 − D/2 > 0, with the simplex
P
PK
P
integral finite because K
ti ∈ (0, 1]
i=1 ti ri ≥ r1
i=1 ti and in radial simplex coordinates s =
K−1
K−1−(K+1−D/2)
D/2−2
the Jacobian is s
ds, giving s
=s
, which is integrable at s = 0 for all
D > 2).
Q

Remarkably, dropping minimality—adding just one extra Pauli–Villars field beyond the
Vandermonde count—completely breaks sign preservation, even when all D = 4 UV singularities
(a0 and a1 ) remain finite!
Theorem 5.3 (Non-Minimal Pauli–Villars Sign-Inversion Counterexamples). In D = 4, there
exist smooth, IR-normalized (f (u) → 1 as u → ∞) Pauli–Villars regulators whose Mellin moment
M2 [f ] vanishes or turns strictly negative:
(a) (K = 3, a1 -convergent family): For (r1 , r2 , r3 ) = (1, 2, 4) and (c0 , c1 , c2 , c3 ) = (1, 2c3 − 2, 1 −
3c3 , c3 ), we have f (u) = O(u2 ) as u → 0+ and M2 [f ] = 2(c3 + 1) ln 2, which vanishes at
c3 = −1 and equals −2 ln 2 < 0 at c3 = −2.
(b) (K = 4, full D = 4 UV-convergent family): For (r1 , r2 , r3 , r4 ) = (1, 2, 4, 8) and


(c0 , c1 , c2 , c3 , c4 ) = 1, −8c4 − 38 , 14c4 + 2, −7c4 − 31 , c4 ,

(33)

all three UV cancellation conditions 4j=0 cj = 4j=1 cj rj = 4j=1 cj rj2 = 0 hold identically (so
f (u) = O(u3 ) and both the Λ4 cosmological-constant and Λ2 R integrals are UV-convergent),
yet


M2 [f ] = 43 − 4c4 ln 2.
(34)
P

P

P

2
Hence M2 = 0 at c4 = 13 , and at c4 = 23 —giving (c0 , c1 , c2 , c3 , c4 ) = (1, −8, 34
3 , −5, 3 )—we
obtain M2 [f ] = − 43 ln 2 < 0, inverting the sign of Gind for every field species simultaneously.

12


Table 3: Complete D = 4 one-loop species ledger in the unified convention (9)–(10) (M2 [f ] > 0).
Separate rows are listed for the gauge 1-form and the Faddeev–Popov ghost, resolving Version 1’s
dangling ghost reference.
Field species (D = 4)

Statistics

Operator P

tr a1,R /R

Real scalar (coupling ξ)
Real scalar (minimal, ξ = 0)
Real scalar (conformal, ξ = 1/6)
Complex scalar (minimal, ξ = 0)
Dirac fermion (4-comp.)
Weyl / Majorana fermion (2-comp.)†
Gauge vector only (α = 1, per gen.)
Faddeev–Popov ghost (complex, per gen.)
Gauge vector + ghosts (α = 1/Hodge)
Gauge vector + ghosts (Rξ uniform)

Bosonic
Bosonic
Bosonic
Bosonic
Grassmann
Grassmann
Bosonic
Grassmann
Mixed
Mixed

−∇2 + m2 + ξR
−∇2 + m2
−∇2 + m2 + 16 R
(−∇2 + m2 )I2
−∇2 + m2 + 41 R
Doubled / Pfaffian
−δ µ ν ∇2 + Rµ ν
−∇2
⊥
∆1 ⊖ 21 ∆0
P1,α ⊖ 2∆0

1
6 −ξ

†

+1/6
0
+1/3
−1/3
−1/6
−1/3
+1/3 (raw)
—
—

Local a1 modulus only; determinant phases (eta invariants, global anomalies) do not enter Λ2

(eff)

Unified A1
1
6 −ξ

+1/6
0
+1/3
+1/3
+1/6
−1/3
−1/3 (eff.)
−2/3
(α − 5)/6
R√

g R.

cj rjm = 0 and evaluation of (30) using ln 4 = 2 ln 2
Proof. Direct linear verification of
and ln 8 = 3 ln 2 (machine-checked in Lean 4 Theorems pv_nonminimal_K3_sign_inversion
and pv_nonminimal_K4_full_uv_sign_inversion and Suite 4 of src/exact_verify.py). As
shown in Figure 2(a), the sign-inverting profile necessarily dips below zero at intermediate u,
confirming the sharpness of Theorem 5.1.
P

6

Unified D = 4 Species Table, Standard Model Thresholds, and
Simultaneous a0 = a1 = 0 Classification

Combining Sections 2–3, Table 3 provides the complete, repaired D = 4 species ledger (with explicit
separate rows for the gauge vector and the Faddeev–Popov ghost, closing the dangling internal
P 0
reference of Version 1). For N0 real scalars with mean curvature coupling ξ¯ = N10 N
i=1 ξi , NW =
2ND two-component Weyl (or Majorana) fermions, and N1 gauge generators in Feynman/Hodge
gauge (α = 1), the unified coefficient is
(eff)

A1

¯ + NW − 4N1 ,
¯ NW , N1 ) = 1 N0 (1 − 6ξ)
(N0 , ξ,
6


(35)

which for minimal scalars (ξ¯ = 0) and NW = 2ND reproduces the classic counting [2, 3, 6]
M2 [f ] Λ2
M2 [f ] Λ2
1
=
(N0 + 2ND − 4N1 ) =
(N0 + NW − 4N1 ) .
Gind
12π
12π

(36)

(eff)

As noted in [7], the halving of A1 for a Weyl or Majorana fermion (+1/6 vs. +1/3 for Dirac)
applies strictly to the local a1 UV coefficient; chiral determinant phases (eta invariants and global
anomalies) are not halved and must be tracked separately.
Applying (35) and Corollary 3.2 to realistic and supersymmetric matter spectra reveals
razor-thin sign boundaries:
Theorem 6.1 (Standard Model Critical Couplings and Rξ -Gauge Sensitivity). Consider the
Standard Model gauge and Higgs content (N0 = 4 real Higgs degrees of freedom with uniform
curvature coupling ξ, N1 = 8 + 3 + 1 = 12 gauge generators) in D = 4 with M2 [f ] > 0:
(a) Minimal SM without right-handed neutrinos (NW = 45): In Feynman/Hodge gauge (α = 1),
(SM)

A1

=

13

1 − 24ξ
,
6

(37)


1
so Gind > 0 ⇐⇒ ξ < 24
. In particular, minimal coupling (ξ = 0) gives A1 = + 16 (a margin
of just +1 scalar unit above zero), whereas conformal coupling (ξ = 61 ) gives A1 = − 12 < 0.

(b) SM plus three right-handed neutrinos (NW = 48): Because NW − 4N1 = 48 − 48 = 0
identically, fermions and gauge bosons cancel exactly in Feynman/Hodge gauge, leaving
(SM+3νR )

A1

2
= (1 − 6ξ),
3

(38)

whose critical coupling is the exact conformal value ξcrit = 61 (with A1 = + 23 at ξ = 0).
(c) Uniform-cutoff Rξ -gauge fragility: Because N1 = 12, varying α under a uniform proper(eff)
time cutoff adds 12 · α−1
. For the minimal SM without νR (ξ = 0),
6 = 2(α − 1) to A1
(SM)

11
A1 (α) = 2α − 11
6 , which flips sign from positive to negative at α = 12 ≈ 0.9167—just 8.3%
below Feynman gauge!

Proof. Direct substitution into (35) and (19) (machine-checked in Lean 4 Theorems sm_without_nuR_critical_x
sm_Rxi_gauge_sign_flip).
Theorem 6.2 (Simultaneous a0 = a1 = 0 Diophantine Classification and No-Go Bound). In
D = 4 Feynman/Hodge gauge (α = 1), the simultaneous vanishing of the leading cosmologicalconstant divergence (a0 = 0 ⇐⇒ N0 + 2N1 = 2NW , matching bosonic and fermionic physical
¯ + NW = 4N1 ) satisfies:
polarizations) and the induced Newton divergence (a1 = 0 ⇐⇒ N0 (1 − 6ξ)
(a) For minimal scalars (ξ¯ = 0), (a0 = 0 ∧ a1 = 0) ⇐⇒ N0 = 2N1 and NW = 2N1 , uniquely
selecting the ray (N0 , NW , N1 ) = k · (2, 2, 1) (whose generator is the N = 2 vector multiplet:
2 real scalars, 1 Dirac = 2 Weyl fermions, 1 gauge boson).
(b) For arbitrary mean scalar coupling ξ¯ ∈ Q, (a0 = 0 ∧ a1 = 0) implies
¯ = 2N1 ,
N0 (1 − 4ξ)

¯
NW = N0 (1 − 2ξ).

(39)

Consequently, whenever N0 > 0 and N1 > 0, simultaneous cancellation of both power
divergences obeys the strict no-go bound ξ¯ < 14 .
(c) For N = 4 super-Yang–Mills ((N0 , NW , N1 ) = (6, 4, 1) per generator), a0 = 0 holds identically
and a1 = 0 holds uniquely at the conformal point ξ¯ = 16 (cf. [15, 3]).
¯ + NW − 4N1 = 0 by 2 and substituting 2NW = N0 + 2N1
Proof. Multiplying N0 (1 − 6ξ)
¯
¯ = 2N1 . Substituting back into 2NW =
gives 3N0 − 12N0 ξ − 6N1 = 0, i.e. N0 (1 − 4ξ)
¯
N0 + 2N1 yields NW = N0 (1 − 2ξ). When N0 > 0 and N1 > 0, 1 − 4ξ¯ = 2N1 /N0 >
¯ =
0 ⇐⇒ ξ¯ < 14 . Setting ξ¯ = 0 gives N0 = 2N1 = NW , while (6, 4, 1) yields 6(1 − 4ξ)
1
¯
2 ⇐⇒ ξ = 6 (machine-checked in Lean 4 Theorems simultaneous_a0_a1_zero_minimal_ray
and simultaneous_a0_a1_zero_general_xi_and_n4_sym).

7

Formal Verification Boundary and Reproduction Protocol

To prevent any conflation between machine-checked algebraic theorems, continuum analytic
derivations, and imported background theorems, Table 4 specifies the exact verification boundary
of this paper.

14


(a) Proper-Time Regulators f(u): Positivity vs. Sign Inversion

(b) D = 4 Induced-Gravity Sign vs. Non-Minimal Coupling ξ
a0 = a1 = 0 no-go bound ξ̄ = 1/4

SM (no νR): (1 − 24ξ)/6
SM +3νR: 23 (1 − 6ξ)
 = 4 SYM: 1 − 6ξ

1.0

Unified coefficient A1(eff)(ξ)

Regulator profile f(u)

1.0

0.5

0.0

−0.5

Gamma 1 − (1 + u)e−u (M2 = 1)
Exp (1 − e−u)2 (M2 = 2ln 2)
Minimal K = 3 PV (M2 = 43 ln 2 > 0)
Non-min K = 4 PV (M2 = − 43 ln 2 < 0)

−1.0
0.0

0.5

1.0

1.5

2.0

2.5

3.0

3.5

Dimensionless proper time u = Λ2s

4.0

4.5

0.5

SM
1
ξcrit
= 24

0.0

−0.5
−1.0

Conformal ξ = 16
(SM+3νR &  = 4)

0.00

0.05

0.10

0.15

Scalar curvature coupling ξ

0.20

0.25

Figure 2: (a) Comparison of proper-time regulator profiles f (u): strictly positive profiles (gamma,
exponential, and minimal K = 3 Vandermonde Pauli–Villars) guarantee M2 > 0 (Theorems 5.1–
5.2), whereas the full-UV-convergent non-minimal K = 4 Pauli–Villars witness (c4 = 2/3) dips
negative (shaded) and inverts the sign (M2 = − 43 ln 2 < 0, Theorem 5.3). (b) D = 4 induced(eff)

gravity coefficient A1 (ξ) for the Standard Model (with and without 3 νR ) and N = 4 SYM,
SM = 1/24, conformal ξ = 1/6, and the simultaneous a = a = 0 no-go boundary
marking ξcrit
0
1
ξ¯ = 1/4.
Reproduction commands. The complete public MIT repository is archived at https:
//github.com/lluiseriksson/heat-kernel-induced-gravity-v2 (release tag v1.0.0, with
continuous integration verifying both Lean 4.36.0 and Python 3.12 on every commit and release
tag). Independent reproduction requires only Lean 4.36.0 (zero Mathlib) and Python 3.12 with
sympy and pytest:
cd lean
lean -DwarningAsError=true -o HeatKernelInducedGravity.olean HeatKernelInducedGravity.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean
cd ..
python src/ast_zero_float_audit.py
python src/exact_verify.py
pytest -W error -v

8

Regularization Caveats and Conclusion

Two physical caveats must remain front and center when applying one-loop induced-gravity
formulas to gravitational physics:
R√
1. Scheme dependence vs. universal ratios: The ΛD−2
g R divergence is an explicit UV-cutoff
quantity; in dimensional regularization without mass thresholds, pure power divergences
vanish, and induced gravity must instead be extracted from finite, calculable mass-dependent
terms as in Adler’s symmetry-breaking program [2, 3]. Within any fixed proper-time regulator
f with MD−2 [f ] ̸= 0, however, the inter-species ratios 1 : 2⌊D/2⌋−1 : (D − 8) (reducing to
1 : 2 : −4 in D = 4) are scheme-independent properties of the local Seeley–DeWitt coefficient
a1 , while Theorem 5.2 and Theorem 5.3 pin down precisely when the overall sign M2 [f ] is
protected (all non-negative profiles and all minimal Vandermonde Pauli–Villars regulators)
versus when it can be inverted (non-minimal signed Pauli–Villars profiles).
2. Off-shell gauge dependence and Kabat’s contact term: Theorem 3.1 and Corollary 3.2 prove
15


Table
4:
Exact
formalization
and
epistemic
provenance
boundary
for
ARR-2025-2SZN7M8RMR9D18W8 (Version 2). All 43 Lean 4.36.0 declarations compile with
-DwarningAsError=true, 0 sorry, 0 native_decide, and axioms strictly within [propext,
Classical.choice, Quot.sound]; all 5 Python/SymPy suites pass strict AST zero-float
auditing and 7/7 pytest -W error.
Result / Component

Provenance

Lean 4.36.0 Declarations

SymPy Zero-Float Suite

Heat-kernel
expansion,
a0 , a1 , a2 formulas,
S4
spectra
Exact rational field core Q

Imported [9, 10,
12, 13]

—

Cross-checked identically
on S 4 (Suite 3)

Machinechecked
Clifford–Lichnerowicz
& Machine16 sign tuples, Fµν trace checked
+
(Sec. 2)
explicit
4D
matrix check
Global Hodge diag. of P1,α Analytic PDE
& (D, α) laws (Sec. 3)
+
Machinechecked algebra
S 4 Euler–Maclaurin tower Analytic
EM
a0 ..a4
+
Machinechecked algebra
Regulator moments, Van- Analytic
HG
dermonde PV positivity, simplex
+
K = 3, 4 inversion (Sec. 5)
Machinechecked algebra
Species table, SM thresh- Machineolds, a0 = a1 = 0 no-go checked
(Sec. 6)

5
lemmas
(Q.eqQ_refl– fractions.Fraction /
Q.mul_comm)
sympy.Rational
8
thms Suite 1 (explicit Z[i] 4D
(lichnerowicz_clifford_invariant–
γ µ , σγ = ±1, 16 tuples)
antisymmetric_trace_zero)
11
thms Suite 2 (D = 3..11, α∗ =
(conformal_scalar_A1_formula–
5, unique aD/2 )
unique_gauge_invariant_sdw_index)
9
thms Suite 3 (a0 ..a4 , Vassile(s4_scalar_spectrum_identity– vich & − 31
anomaly)
90
s4_vector_ghost_Rxi_exact)
4
thms Suite 4 (Frullani, K =
(pv_K2_vandermonde_cancellation–2, 3 Vandermonde, K =
pv_nonminimal_K4_full_uv_sign_inversion)
3, 4 witnesses)
6
thms Suite 5 (all rows, SM
1 1 11
(classic_species_counting_D4–
, , , N = 2, 4)
24 6 12
simultaneous_a0_a1_zero_general_xi_and_n4_sym)

(eff)

rigorously that the off-shell α-dependence of A1 (D, α) = 16 (D − 9 + αD/2−1 ) originates
purely from a UV-cutoff mismatch between longitudinal 1-forms (regulated at αΛ2 ) and one
real Faddeev–Popov ghost (regulated at Λ2 ). A gauge-independent off-shell definition requires
either the Hodge-projected physical trace (α = 1 matching) or the Vilkovisky–DeWitt unique
(phys)
effective action [5, 4]; the negative Hodge/Feynman value A1
(4) = −2/3 matches the
negative gauge-field contact term in black-hole entanglement entropy identified by Kabat [6]
and later analyzed via electromagnetic edge modes [16].
In summary, Version 2 of ARR-2025-2SZN7M8RMR9D18W8 replaces a convention note and
truncated numerical check with a rigorous, self-contained, machine-verified treatment of signconvention covariance, global Hodge Rξ -gauge isolation across arbitrary dimension D ≥ 3,
exact Euler–Maclaurin spectral verification on S 4 through a4 , sharp Pauli–Villars positivity and
sign-inversion theorems, and exact Standard Model and supersymmetric cancellation thresholds.

References
[1] A. D. Sakharov. Vacuum quantum fluctuations in curved space and the theory of gravitation.
Dokl. Akad. Nauk SSSR, 177:70–71, 1967. English translation: Sov. Phys. Dokl. 12 (1968)
1040–1041; reprinted in Gen. Rel. Grav. 32 (2000) 365–367.
[2] Stephen L. Adler. Einstein gravity as a symmetry-breaking effect in quantum field theory.
Rev. Mod. Phys., 54:729–766, 1982.
[3] Matt Visser. Sakharov’s induced gravity: A modern perspective. Mod. Phys. Lett. A,
17:977–992, 2002.
16


[4] A. O. Barvinsky and G. A. Vilkovisky. The generalized Schwinger–DeWitt technique in
gauge theories and quantum gravity. Phys. Rept., 119:1–74, 1985.
[5] G. A. Vilkovisky. The unique effective action in quantum field theory. Nucl. Phys. B,
234:125–137, 1984.
[6] Daniel Kabat. Black hole entropy and entropy of entanglement. Nucl. Phys. B, 453:281–299,
1995.
[7] Lluis Eriksson. Heat kernel methods and the sign of induced gravity: Resolving conventions
via the Laplacian–Lichnerowicz identity (Version 1), 2025. AIRR.SCIENCE Record ARR2025-2SZN7M8RMR9D18W8.
[8] Lluis Eriksson. Technical appendix: Heat kernel, fermions, and the sign of induced gravity,
2025. AIRR.SCIENCE Record ARR-2025-6D5NJKE4WT856RS8.
[9] Peter B. Gilkey. Invariance Theory, the Heat Equation, and the Atiyah–Singer Index Theorem.
CRC Press, Boca Raton, FL, 2nd edition, 1995.
[10] D. V. Vassilevich. Heat kernel expansion: User’s manual. Phys. Rept., 388:279–360, 2003.
[11] André Lichnerowicz. Spineurs harmoniques. C. R. Acad. Sci. Paris, 257:7–9, 1963.
[12] Mark A. Rubin and Carlos R. Ordóñez. Eigenvalues and degeneracies for n-dimensional
tensor spherical harmonics. J. Math. Phys., 25:2888–2894, 1984.
[13] Roberto Camporesi and Atsushi Higuchi. On the eigenfunctions of the Dirac operator on
spheres and real hyperbolic spaces. J. Geom. Phys., 20:1–18, 1996.
[14] S. M. Christensen and M. J. Duff. New gravitational index theorems and supertheorems.
Nucl. Phys. B, 154:301–342, 1979.
[15] V. P. Frolov and D. V. Fursaev. Mechanism of generation of black hole entropy in Sakharov’s
induced gravity. Phys. Rev. D, 56:2212–2225, 1997.
[16] William Donnelly and Aron C. Wall. Entanglement entropy of electromagnetic edge modes.
Phys. Rev. Lett., 114:111603, 2015.

17

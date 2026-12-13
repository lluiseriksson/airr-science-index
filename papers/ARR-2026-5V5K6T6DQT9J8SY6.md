# Self-Contained Haar and Differential Descent at an SU(2) Crossing: Gauge-Compensated Flows, the Exact C_q-C_DHK Obstruction, and a Four-Edge Ward Identity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5V5K6T6DQT9J8SY6/](https://airr.science/papers/ARR-2026-5V5K6T6DQT9J8SY6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5V5K6T6DQT9J8SY6/ARR-2026-5V5K6T6DQT9J8SY6-v2.pdf](https://airr.science/papers/ARR-2026-5V5K6T6DQT9J8SY6/ARR-2026-5V5K6T6DQT9J8SY6-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5V5K6T6DQT9J8SY6` (`v2`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, SU(2) lattice gauge theory, Haar measure, Makeenko-Migdal equation, Ward identity, gauge-compensated flows, Pauli Fierz closure, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.17/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265v5k6t6dqt9j8sy6.v2](https://n2t.net/ark:/77985/a1arr20265v5k6t6dqt9j8sy6.v2)

## How to Cite

> Lluis Eriksson (2026). Self-Contained Haar and Differential Descent at an SU(2) Crossing: Gauge-Compensated Flows, the Exact C_q-C_DHK Obstruction, and a Four-Edge Ward Identity. AIRR.SCIENCE, ARR-2026-5V5K6T6DQT9J8SY6 (v2). https://airr.science/papers/ARR-2026-5V5K6T6DQT9J8SY6/

```bibtex
@article{arr_2026_5v5k6t6dqt9j8sy6,
  author  = {Lluis Eriksson},
  title   = {{Self-Contained Haar and Differential Descent at an SU(2) Crossing: Gauge-Compensated Flows, the Exact C_q-C_DHK Obstruction, and a Four-Edge Ward Identity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5V5K6T6DQT9J8SY6 (v2)},
  url     = {https://airr.science/papers/ARR-2026-5V5K6T6DQT9J8SY6/},
}
```

## Abstract

Version 1 of this record (ARR-2026-5V5K6T6DQT9J8SY6) examined measure and differential descent from a four-edge SU(2)^4 crossing chart to the two-coordinate quotient r(a) = (a_2 a_4^{-1}, a_1 a_3^{-1}), but relied on uncited external Lean imports, omitted the Pauli basis normalization and Ward-data definitions, mislabeled left-invariant generators as right-invariant, omitted gamma(0)=I and L^1 hypotheses, and left open whether the quotient-lifted compensated operator C_q bridges to the ordinary-edge Driver-Hall-Kemp (DHK) operator C_DHK on two-petal Yang-Mills measures. Version 2 replaces all external proof dependencies with a completely self-contained analytic and formally verified development and resolves the C_q-C_DHK comparison completely. Fixing the explicit anti-Hermitian basis X_k = (i/2) sigma_k (tr_2(X_j X_k) = -(1/4) delta_{jk}, [X_j, X_k] = -eps_{jkl} X_l) and normalized trace tr_2 = (1/2) Tr, we construct the bijective three-tier gauge chart Psi(a) = (v_0, v_1, h, a_3) = (a_2 a_4^{-1}, a_1 a_3^{-1}, a_4 a_3^{-1}, a_3) separating physical 1-vertex gauge symmetry G_phys = SU(2) (quotient SU(2)^3) from extended 2-parameter symmetry G_ext = SU(2)^2 (quotient SU(2)^2), with exact Haar pushforwards at every arrow and L^1 quotient integration. We prove that the gauge-compensated flows T_{0,t}^gamma, T_{1,s}^eta intertwine with right multiplication on SU(2)^2, commute on all of SU(2)^4, preserve mu_H^{\otimes 4} on all of SU(2)^4, and generate left-invariant descent for every C^1 observable when gamma(0)=I (with an explicit rational counterexample when gamma(0)!=I). From mu_H^{\otimes 4}-invariance alone, we prove an unrestricted four-edge compensated-flow Ward identity for every Phi in C^2(SU(2)^4) with exact Pauli closure constants (-lambda^2/4, -lambda^2/2) at scale X_k^{(lambda)} = lambda X_k (hence (-1/4, -1/2) at lambda = 1), descending directly to SU(2)^2 when Phi = rho o r. Finally, we prove the exact discrepancy law C_q - C_DHK = tr_2(beta v_0 h) tr_2(alpha v_1 h^{-1}) - tr_2(beta v_0) tr_2(alpha v_1) = -(1/2)(W_{q,rev} - W_{DHK,rev}), an outer-vertex gauge dichotomy showing W_{q,rev} breaks outer-vertex gauge invariance outside the center h_4^{-1} h_3 in {+-I}, and an Orthogonal Collapse Theorem driven by the symplectic Haar identity int_{SU(2)} g U g d mu_H(g) = -(1/2) U^*: C_DHK integrates to 0 against every quotient-factored density rho(r(a)), whereas C_q integrates to 0 against every single-product density f(beta v_0 alpha v_1) and against every two-petal class density rho_YM(a) = f_1(a_3^{-1} beta a_2) f_2(a_4^{-1} alpha a_1) (collapsing the quotient heat-kernel Ward identity to 0=0 while E_{rho_YM}[C_DHK] = -(3/4) E_{rho_YM}[W_4]). All 33 core algebraic, chart, flow, Fierz, discrepancy, outer-gauge, symplectic-Haar, collapse, and exact-witness theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, axioms strictly within [propext, Classical.choice, Quot.sound]), corroborated by an AST-audited zero-float Python/SymPy suite (6 suites, 8/8 pytest -W error). No four-face heat-kernel area derivative, arbitrary-cellulation loop equation, or continuum Makeenko-Migdal theorem is claimed.

## Full Text

--- Page 1 ---
AIRR.SCIENCE · ARR-2026-5V5K6T6DQT9J8SY6 v2 [Mathematical Physics] 2026-12-08
Self-Contained Haar and Differential Descent at an
SU(2) Crossing:
Gauge-Compensated Flows, the Exact Cq–CDHK
Obstruction,
and a Four-Edge Ward Identity
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
Version 2 — December 8, 2026
AIRR.SCIENCE Record ARR-2026-5V5K6T6DQT9J8SY6 (superseding Version 1)
Abstract
Version 1 of this record (ARR-2026-5V5K6T6DQT9J8SY6) examined measure and differen-
tial descent from a four-edge SU(2)4 crossing chart to the two-coordinate quotient r(a) =
(a2a−1 4 ,a1a−1 3 ), but relied on uncited external Lean imports, omitted the Pauli basis normaliza-
tion and Ward-data definitions, mislabeled left-invariant generators as right-invariant, omitted
γ(0) = I and L1 hypotheses, and left open whether the quotient-lifted compensated opera-
tor Cq bridges to the ordinary-edge Driver–Hall–Kemp (DHK) operator CDHK on two-petal
Yang–Mills measures. Version 2 replaces all external proof dependencies with a completely
self-contained analytic and formally verified development and resolves the Cq–CDHK compar-
ison completely. Fixing the explicit anti-Hermitian basis Xk = i 2 σk (tr2(XjXk) = − 1 4 δjk,
[Xj,Xk] = −εjklXl) and normalized trace tr2 = 1 2 Tr, we construct the bijective three-tier
gauge chart Ψ(a) = (v0,v1,h,a3) = (a2a−1 4 ,a1a−1 3 ,a4a−1 3 ,a3) separating physical 1-vertex
gauge symmetry Gphys = SU(2) (quotient SU(2)3) from extended 2-parameter symmetry
Gext = SU(2)2 (quotient SU(2)2), with exact Haar pushforwards at every arrow and L1
quotient integration. We prove that the gauge-compensated flows Tγ 0,t,Tη 1,s intertwine with
right multiplication on SU(2)2, commute on all of SU(2)4, preserve µ⊗4 H on all of SU(2)4,
and generate left-invariant descent for every C 1 observable when γ(0) = I (with an explicit
rational counterexample when γ(0) ̸= I). From µ⊗4 H -invariance alone, we prove an unre-
stricted four-edge compensated-flow Ward identity for every Φ ∈C 2(SU(2)4) with exact Pauli
closure constants (−λ2/4,−λ2/2) at scale X (λ) k = λXk (hence (−1/4,−1/2) at λ = 1), de-
scending directly to SU(2)2 when Φ = ρ◦r. Finally, we prove the exact discrepancy law
Cq −CDHK = tr2(βv0h)tr2(αv1h−1) − tr2(βv0)tr2(αv1) = − 1 2 (Wq,rev −WDHK,rev), an outer-
vertex gauge dichotomy showing Wq,rev breaks outer-vertex gauge invariance outside the center
h−1 4 h3 ∈{±I}, and an Orthogonal Collapse Theorem driven by the symplectic Haar identity∫
SU(2) gUgdµH(g) = − 1 2 U −1: CDHK integrates to 0 against every quotient-factored density
ρ(r(a)), whereas Cq integrates to 0 against every single-product density f(βv0αv1) and against
every two-petal class density ρYM(a) = f1(a−1 3 βa2)f2(a−1 4 αa1) (collapsing the quotient heat-
kernel Ward identity to 0 = 0 while EρYM [CDHK] = − 3 4 EρYM [W4]). All 33 core algebraic, chart,
flow, Fierz, discrepancy, outer-gauge, symplectic-Haar, collapse, and exact-witness theorems
are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry,
axioms strictly within [propext,Classical.choice,Quot.sound]), corroborated by an AST-
audited zero-float Python/SymPy suite (6 suites, 8/8 pytest-Werror). No four-face heat-kernel
area derivative, arbitrary-cellulation loop equation, or continuum Makeenko–Migdal theorem is
claimed.
Canonical Record: https://airr.science/papers/ARR-2026-5V5K6T6DQT9J8SY6/
1

--- Page 2 ---
Repository (MIT): https://github.com/lluiseriksson/su2-crossing-haar-descent-v2
(tag v1.0.1)
1 Introduction, Version 2 Upgrades, and Claim Boundary
1.1 Context and Resolution of Version 1 Shortcomings
In two-dimensional Yang–Mills theory on the plane and compact surfaces, the Makeenko–Migdal
loop equation relates an alternating variation of face areas around a transverse loop self-intersection
to a local second-order differential operator on edge holonomies [9, 2, 1, 8]. Companion records in
the SU(2) formalization sequence analyze finite-edge integration by parts and Casimir spectra [7],
two-coordinate crossing Ward hierarchies [5], extended-gauge crossing charts [4], trace–skein
algebra [6], and exact two-dimensional Weyl/Migdal area laws [3]. Version 1 of the present
record (ARR-2026-5V5K6T6DQT9J8SY6) focused on the bridge between four-edge holonomies a =
(a1,a2,a3,a4) ∈ SU(2)4 and the two-coordinate quotient r(a) = (a2a−1 4 ,a1a−1 3 ) ∈ SU(2)2.
Critical audit of Version 1 revealed seven substantive mathematical and archival defects that
Version 2 resolves completely:
1. Indeterminate Pauli normalization and missing definitions: Version 1 asserted exact closure
constants (−1/4,−1/2) without stating the normalization of {X,Y,Z} or defining W4,dir,
W4,rev, or the Ward-data structures. Version 2 fixes Xk = i 2 σk explicitly in Section 2, proves
the general λ-scaling law (−λ2/4,−λ2/2) (Theorem 4.2), and gives explicit closed formulas
for every resolution.
2. Uncited external proof imports and black-box Ward hypotheses: Version 1 imported the Haar
chart theorem, derivative descent, and two-coordinate Ward identity from uncited external
modules and quantified over an undefined structure SU2CrossingPauliWardData. Version 2 is
100% self-contained: we prove the bijective chart theorem, µ⊗4 H -invariance of the compensated
flows on all of SU(2)4, and an unrestricted four-edge Ward identity for all Φ ∈C2(SU(2)4)
directly from first principles (Theorem 4.3).
3. Mismatch between title and proved Ward theorem: Version 1 pulled back two-coordinate density
derivatives D1D2ρA(ra) without differentiating ρ◦r along the four-edge flows. Version 2
proves directly that DA 4,1DA 4,0(ρ◦r) = (XL 1,AXL 0,Aρ) ◦r via Theorem 3.2 and Theorem 3.3, and
proves the four-edge Ward identity directly on SU(2)4 for all Φ ∈C2(SU(2)4).
4. Mislabeled Lie-theoretic terminology: Version 1 called right-multiplication generators “right-
invariant”. Version 2 corrects this throughout: right multiplication v↦→v exp(tA) generates
left-invariant vector fields XL A obeying [XL Xj,XL Xk] = −εjklXL Xl, distinct from right-invariant
fields XR A.
5. Missing γ(0) = I and L1 hypotheses: Version 2 explicitly imposes γ(0) = I in general
C1 differential descent (Theorem 3.3) and exhibits an exact rational counterexample (Wit-
ness W4, defect −12/25) when γ(0) ̸= I; Corollary 2.6 explicitly imposes F ∈L1(SU(2)2,µ⊗2 H )
(separately stating the Tonelli form for F ≥ 0).
6. Conflation of physical 1-vertex gauge symmetry with extended 2-parameter symmetry: Version 2
constructs the three-tier factorization SU(2)4 πphys −−−→ SU(2)3 (v0,v1,h) pr1,2 −−−→ SU(2)2 (v0,v1) with
the missing third physical coordinate h = a4a−1 3 (Theorem 2.5), keeping 0-based indexing
consistent throughout.
7. Resolution of the Cq–CDHK comparison and two-petal Yang–Mills obstruction: Version 1 left
the comparison between Cq and CDHK open and suggested inserting quotient heat-kernel
densities into the compensated Ward identity. Section 5 closes this question sharply and nega-
tively: we prove the exact discrepancy formula in (v0,v1,h), an outer-vertex gauge dichotomy
(Theorem 5.1), the symplectic Haar lemma
∫
SU(2) gUgdµH(g) = − 1 2 U−1 (Lemma 5.2), and
2

--- Page 3 ---
the Orthogonal Collapse Theorem (Theorem 5.3), proving that Cq collapses identically to
0 = 0 on every single-product and two-petal Yang–Mills density while CDHK collapses to 0 on
every quotient-factored density. Concrete non-vacuous rational witnesses (W1–W4, Section 6)
demonstrate every mechanism explicitly.
1.2 Distinct Contribution and Explicit Claim Boundary
This manuscript stands on its own distinct theorem package relative to its sibling SU(2) records [7,
5, 4, 6, 3]: whereas [7] develops general polynomial Haar integration by parts and Casimir spectra
on SU(2)E and [5] studies two-coordinate singlet–triplet hierarchies, the present record treats the
four-edge to two-coordinate crossing bridge, constructs the exact three-tier gauge chart (v0,v1,h,a3),
proves the unrestricted four-edge compensated-flow Ward identity on SU(2)4, and proves the exact
Cq–CDHK outer-gauge dichotomy and orthogonal collapse obstruction.
Table 1: Claim ledger and formalization boundary for ARR-2026-5V5K6T6DQT9J8SY6 (v2).
Mathematical result Verification Scope / formalization boundary
SU(2) quaternion–matrix isomorphism,
Pauli basis Xk = i 2 σk, scaled Fierz law
(Thms. 2.2, 4.2)
Analytic +
Lean4(Thms.1–
8) + SymPy
Exact over any characteristic-0 field F; 2 × 2
complex matrix isomorphism proved in Lean.
Three-tier gauge chart Ψ(a) =
(v0,v1,h,a3), bijection, gauge hierarchy
(Thm. 2.5(a–b))
Analytic +
Lean4(Thms.9–
11) + SymPy
Bijection, Gphys vs. Gext invariance, and
W4 = W2 ◦r proved in Lean.
Pushforward Haar laws (πphys)∗µ⊗4 H =
µ⊗3 H , r∗µ⊗4 H = µ⊗2 H , L1 quotient integra-
tion (Thm. 2.5(c), Cor. 2.6)
Analytic (Fubini
+ Haar invari-
ance)
Continuous Borel/Haar measure theory is
proved analytically in the text; Lean checks
the algebraic chart bijection and exact poly-
nomial S3 Haar cubature.
Compensated flows Tγ 0,t,Tη 1,s: intertwin-
ing, commutation, group law, µ⊗4 H -
invariance (Thm. 3.2)
Analytic
+ Lean 4
(Thms. 12–14) +
SymPy
Algebraic intertwining, commutation, group
law, and SU(2)4 closure in Lean; Borel µ⊗4 H -
invariance via Fubini analytically.
Left-invariant C 1 descent (γ(0) =
I), jet descent, Counterexample W4
(Thm. 3.3)
Analytic
+ Lean 4
(Thms. 15–17) +
SymPy
Dual-number / jet descent of W4 and W4
counterexample (−12/25) in Lean; general
C 1 manifold chain rule analytically.
Unrestricted four-edge compensated &
DHK Ward identities on C 2(SU(2)4)
(Thm. 4.3)
Analytic
+ Lean 4
(Thms. 18–
19, 30–32) +
SymPy
General C 2(SU(2)4) dominated IBP proved
analytically; Pauli closures and polynomial
Ward witnesses W1, W2, single-product col-
lapse proved in Lean.
Exact Cq−CDHK formula, outer-vertex
gauge dichotomy, Witness W3, geodesic
law (Thm. 5.1)
Analytic
+ Lean 4
(Thms. 20–24,
33) + SymPy
Completely machine-checked in Lean over
arbitrary char-0 fields (including both di-
rections of the outer-gauge dichotomy) and
verified in SymPy.
Symplectic Haar lemma
∫
gUgdµH =
− 1 2 U∗ and Orthogonal Collapse / Two-
Petal Obstruction (Lem. 5.2, Thm. 5.3)
Analytic
+ Lean 4
(Thms. 25–32) +
SymPy
Exact S3 degree-3 cubature proof of symplec-
tic lemma and all three conditional collapses
in Lean; general L1 / heat-kernel convolution
proved analytically.
Four-face heat-kernel area deriva-
tive, arbitrary-cellulation or continuum
Makeenko–Migdal
Not claimed Explicitly outside scope; Theorem 5.3 proves
Cq cannot supply the two-petal Makeenko–
Migdal term.
3

--- Page 4 ---
2 Explicit SU(2) Model, Pauli Normalization, and Three-Tier
Gauge Quotient
2.1 Unit-Quaternion Matrix Model and Normalized Anti-Hermitian Pauli
Basis
Let S3 = {q = (q0,q1,q2,q3) ∈ R4 : ∥q∥2 = q2 0 + q2 1 + q2 2 + q2 3 = 1} carry its unique normalized
rotation-invariant surface measure µS3 . Denote the standard Hermitian Pauli matrices by
σ1 =
(
0 1
1 0
)
, σ2 =
(
0 −i
i 0
)
, σ3 =
(
1 0
0 −1
)
, I =
(
1 0
0 1
)
.
Definition 2.1 (Explicit SU(2) model, normalized trace, and Pauli basis). Define the map
g : R4 →M2(C) by
g(q0,q1,q2,q3) := q0I + i(q1σ1 + q2σ2 + q3σ3) =
(
q0 + iq3 q2 + iq1
−q2 + iq1 q0 −iq3
)
. (1)
The normalized fundamental trace is tr2(M) := 1 2 Tr(M) (so tr2(I) = 1 and tr2(g(q)) = q0). The
canonical anti-Hermitian su(2) basis is
Xk := i 2σk ∈ su(2) (k∈{1, 2, 3}), (2)
corresponding under (1) to X1 = g(0, 1 2 , 0, 0), X2 = g(0, 0, 1 2 , 0), and X3 = g(0, 0, 0, 1 2 ). For any
scalar λ∈ R, write X(λ) k := λXk.
Theorem 2.2 (Algebra isomorphism, Pauli normalization, and SU(2) Cayley–Hamilton). Equip
R4 with the associative bilinear product p⋆q defined by
(p⋆q)0 = p0q0 −p1q1 −p2q2 −p3q3, (p⋆q)1 = p0q1 + p1q0 −p2q3 + p3q2,
(p⋆q)2 = p0q2 + p2q0 −p3q1 + p1q3, (p⋆q)3 = p0q3 + p3q0 −p1q2 + p2q1,
and conjugation ¯q = (q0,−q1,−q2,−q3). Then for all p,q∈ R4:
1. g(p⋆q) = g(p)g(q), g(¯q) = g(q)∗, det g(q) = ∥q∥2, and tr2(g(q)) = q0; hence g|S3 : S3 → SU(2)
is a Lie group diffeomorphism pushing µS3 onto normalized bi-invariant Haar measure µH on
SU(2), with g(q)−1 = g(¯q) on S3.
2. Every U,V ∈ SU(2) satisfies U + U−1 = 2tr2(U)I, tr2(U−1) = tr2(U), and the trace–product
identity
tr2(UV ) + tr2(UV−1) = 2 tr2(U) tr2(V ). (3)
3. The basis (2) satisfies X∗ k = −Xk, X2 k = − 1 4 I, tr2(XjXk) = − 1 4 δjk, and the Lie brackets
[X1,X2] = −X3, [X2,X3] = −X1, [X3,X1] = −X2 (i.e., [Xj,Xk] = −εjklXl).
(4)
Proof. Direct 2 × 2 matrix expansion of (1) yields g(p)g(q) = g(p⋆q), g(q)∗ = g(¯q), det g(q) =
(q2 0 + q2 3) + (q2 2 + q2 1) = ∥q∥2, and tr2(g(q)) = q0. Because q↦→p⋆q and q↦→q⋆p are orthogonal
maps on R4 for ∥p∥ = 1, they preserve µS3 ; by uniqueness of normalized Haar measure on compact
SU(2), g∗µS3 = µH. Adding g(q) + g(¯q) = 2q0I gives U + U−1 = 2tr2(U)I; multiplying on the
left by U (or by another V) and applying tr2 yields (3). Finally, ( i 2 σk)2 = − 1 4 σ2 k = − 1 4 I and
[ i 2 σ1, i 2 σ2] = − 1 4 (2iσ3) = −i 2 σ3 = −X3, with cyclic permutations. (Machine-checked over any
characteristic-0 field in Lean Theorems 1–6.)
Remark 2.3 (Sign convention). Because (iσ1)(iσ2) = −iσ3, the product ⋆ in Theorem 2.2 is
opposite to the Hamilton quaternion basis (i, j, k) (equivalently i = −iσ1, j = −iσ2, k = −iσ3),
and consequently [Xj,Xk] = −εjklXl. Recording this sign explicitly removes all ambiguity when
comparing left- and right-invariant vector fields in Section 3.
4

--- Page 5 ---
2.2 Three-Tier Physical-to-Extended Gauge Factorization and Exact Haar
Pushforward
Let a = (a1,a2,a3,a4) ∈ SU(2)4 denote the four outgoing edge holonomies incident to a 4-valent
crossing vertex vc, ordered cyclically, and let α,β ∈ SU(2) denote the fixed exterior arc holonomies
connecting the outer endpoints of the two crossing petals.
Definition 2.4 (Crossing Wilson word, physical quotient, and extended quotient). For all
α,β ∈ SU(2) and a = (a1,a2,a3,a4) ∈ SU(2)4, define:
1. The four-edge crossing Wilson word and two-coordinate crossing word:
Wα,β 4 (a) := tr2 ( a−1 3 βa2a−1 4 αa1 ) , Wβ,α 2 (v0,v1) := tr2(βv0αv1). (5)
2. The full gauge-fixing chart Ψ : SU(2)4 → SU(2)4 and its inverse Ψ−1 : SU(2)4 → SU(2)4:
Ψ(a) :=
(
a2a−1 4 , a1a−1 3 , a4a−1 3 , a3 ) = (v0,v1,h,a3),
Ψ−1(v0,v1,h,a3) := ( v1a3, v0ha3, a3, ha3 ) . (6)
3. The physical 1-vertex gauge quotient πphys : SU(2)4 → SU(2)3 and the extended 2-parameter
quotient r : SU(2)4 → SU(2)2:
πphys(a) := (v0,v1,h) =
(
a2a−1 4 , a1a−1 3 , a4a−1 3 ) ,
r(a) := (v0,v1) =
(
a2a−1 4 , a1a−1 3 ) = pr1,2(πphys(a)). (7)
The physical 1-vertex gauge group Gphys = SU(2) acts on SU(2)4 by g ·phys a :=
(a1g,a2g,a3g,a4g), whereas the strictly larger extended 2-parameter group Gext = SU(2) × SU(2)
acts by (g0,g1) ·ext a := (a1g1,a2g0,a3g1,a4g0).
Theorem 2.5 (Three-tier gauge factorization and exact Haar pushforwards). Let µ⊗k H denote
normalized product Haar measure on SU(2)k.
(a) Bijection and Wilson descent: Ψ and Ψ−1 are mutually inverse smooth diffeomorphisms of
SU(2)4, and Wα,β 4 (a) = Wβ,α 2 (r(a)) for all α,β ∈ SU(2) and a∈ SU(2)4.
(b) Gauge-invariance hierarchy: πphys is invariant under Gphys (and identifies SU(2)4/Gphys ∼=
SU(2)3), whereas r = pr1,2 ◦πphys is invariant under the strictly larger group Gext (identifying
SU(2)4/Gext ∼= SU(2)2), while the third physical coordinate h = a4a−1 3 transforms nontrivially
under Gext via h↦→a4g0g−1 1 a−1 3 .
(c) Exact Haar pushforwards: Ψ∗µ⊗4 H = µ⊗4 H , (πphys)∗µ⊗4 H = µ⊗3 H , and r∗µ⊗4 H = µ⊗2 H .
Proof. (a) Direct cancellation gives Ψ−1(Ψ(a)) = (a1a−1 3 a3,a2a−1 4 a4a−1 3 a3,a3,a4a−1 3 a3) = a and
Ψ(Ψ−1(v0,v1,h,a3)) = (v0ha3a−1 3 h−1,v1a3a−1 3 ,ha3a−1 3 ,a3) = (v0,v1,h,a3). Moving a−1 3 to the
right by trace cyclicity gives Wα,β 4 (a) = tr2(βa2a−1 4 αa1a−1 3 ) = Wβ,α 2 (r(a)). (b) Cancellation of
gg−1 = I (resp. g0g−1 0 = I and g1g−1 1 = I) yields invariance of πphys under Gphys and of r under
Gext; setting a = (I,I,I,I) gives h↦→g0g−1 1 ̸= I whenever g0 ̸= g1. (c) Let F : SU(2)4 → [0,∞]
be Borel measurable. Factor Ψ as a sequence of triangular right-translations: fix a3, substitute
a4 = ha3 (preserving µH(da4) by right-invariance), then fix (a3,a4) and substitute a1 = v1a3 and
a2 = v0a4 (preserving µH(da1) and µH(da2) by right-invariance). By Tonelli’s theorem,
∫
SU(2)4
F (Ψ(a)) dµ⊗4 H (a)
=
∫
SU(2)2
(∫
SU(2)2
F (a2a−1 4 ,a1a−1 3 ,a4a−1 3 ,a3) dµH(a1) dµH(a2)
)
dµH(a4) dµH(a3)
=
∫
SU(2)2
(∫
SU(2)2
F (v0,v1,a4a−1 3 ,a3) dµH(v0) dµH(v1)
)
dµH(a4) dµH(a3)
=
∫
SU(2)4
F (v0,v1,h,a3) dµ⊗4 H (v0,v1,h,a3).
5

--- Page 6 ---
Hence Ψ∗µ⊗4 H = µ⊗4 H . Since projection onto coordinates of a normalized product probability space
preserves product measure, (πphys)∗µ⊗4 H = µ⊗3 H and r∗µ⊗4 H = µ⊗2 H .
Corollary 2.6 (L1 quotient integration and Tonelli transfer). (a) For every Borel measurable
F : SU(2)2 → [0,∞], ∫ SU(2)4 F (r(a)) dµ⊗4 H (a) = ∫ SU(2)2 F (v) dµ⊗2 H (v) in [0,∞].
(b) For every Borel measurable F : SU(2)2 → C, one has F ◦r∈L1(SU(2)4,µ⊗4 H ) if and only if
F ∈L1(SU(2)2,µ⊗2 H ), and in that case
∫
SU(2)4
F (r(a)) dµ⊗4 H (a) =
∫
SU(2)2
F (v0,v1) dµ⊗2 H (v0,v1). (8)
Analogous identities hold for G∈L1(SU(2)3,µ⊗3 H ) pulled back along πphys.
Proof. Part (a) is the standard change-of-variables identity for the pushforward measure r∗µ⊗4 H =
µ⊗2 H of Theorem 2.5(c). Applying (a) to |F| establishes equivalence of L1 membership, and splitting
F = (ℜF )+ − (ℜF )− + i(ℑF )+ −i(ℑF )− yields (8).
3 Gauge-Compensated Flows, Left-Invariant Generators, and
Differential Descent
3.1 Compensated Four-Edge Flows and Unrestricted µ⊗4 H -Invariance
To lift right multiplication Rγ 0,t(v0,v1) := (v0γ(t),v1) and Rη 1,s(v0,v1) := (v0,v1η(s)) on SU(2)2
back to SU(2)4, the factor γ(t) (resp. η(s)) must pass the return edge a−1 4 (resp. a−1 3 ).
Definition 3.1 (Gauge-compensated four-edge flows). For any g∈ SU(2) and a = (a1,a2,a3,a4) ∈
SU(2)4, define
Tg 0 (a) := ( a1, a2(a−1 4 ga4), a3, a4 ) , Tg 1 (a) := ( a1(a−1 3 ga3), a2, a3, a4 ) . (9)
For curves γ,η : R → SU(2), write Tγ 0,t := Tγ(t) 0 and Tη 1,s := Tη(s) 1 . For A ∈ su(2), denote the
one-parameter subgroup γA(t) := exp(tA) ∈ SU(2).
Theorem 3.2 (Intertwining, commutation, group law, and unrestricted four-edge Haar preserva-
tion). For all g,g′,h∈ SU(2) and all a∈ SU(2)4:
(a) Intertwining: r(Tg 0 (a)) = (v0g,v1) = Rg 0(r(a)) and r(Th 1 (a)) = (v0,v1h) = Rh 1 (r(a)), where
(v0,v1) = r(a).
(b) Exact commutation and action laws: Tg 0 ◦Th 1 = Th 1 ◦Tg 0 , Tg′ 0 ◦Tg 0 = Tgg′ 0 , Tg′ 1 ◦Tg 1 = Tgg′ 1 ,
and TI 0 = TI 1 = idSU(2)4 . In particular, t↦→TγA 0,t and s↦→TγB 1,s are commuting one-parameter
diffeomorphism groups of SU(2)4.
(c) Unrestricted four-edge Haar preservation: (Tg 0 )∗µ⊗4 H = µ⊗4 H and (Th 1 )∗µ⊗4 H = µ⊗4 H on all of
SU(2)4 (not merely on r-factored observables).
Proof. (a) In r(Tg 0 (a)), the first coordinate is a2(a−1 4 ga4)a−1 4 = (a2a−1 4 )g = v0g, while a1,a3 are
untouched; symmetrically for Th 1 . (b) Tg 0 modifies only a2 using a4, while Th 1 modifies only a1
using a3, so they commute identically; for composition, a2(a−1 4 ga4)(a−1 4 g′a4) = a2(a−1 4 gg′a4). (c)
Let F : SU(2)4 → [0,∞] be Borel measurable. For fixed (a1,a3,a4) ∈ SU(2)3, the group element
k := a−1 4 ga4 ∈ SU(2) is independent of a2. By right-invariance of µH on the a2 factor and Tonelli’s
theorem,
∫
SU(2)4
F (Tg 0 (a)) dµ⊗4 H (a) =
∫
SU(2)3
(∫
SU(2)
F (a1,a2k,a3,a4) dµH(a2)
)
dµ⊗3 H (a1,a3,a4)
=
∫
SU(2)4
F (a) dµ⊗4 H (a).
The same Fubini argument on the a1 factor proves (Th 1 )∗µ⊗4 H = µ⊗4 H .
6

--- Page 7 ---
3.2 Left-Invariant Generators, Differential Descent, and Necessity of γ(0) = I
On any Lie group G, right multiplication RγA t (v) = v exp(tA) commutes with left translations
Lu(v) = uv; its infinitesimal generator
(XL Af)(v) := d dt ⏐⏐⏐⏐ t=0 f ( v exp(tA) ) (A∈ g, f ∈C1(G))
is therefore a left-invariant vector field (satisfying [XL A,XL B] = XL [A,B], hence [XL Xj,XL Xk] =
−εjklXL Xl by (4)). By contrast, left multiplication v ↦→ exp(tA)v generates the right-invariant
vector field XR A, obeying [XR Xj,XR Xk] = +εjklXR Xl. (This corrects the terminology slip in Version 1.)
On SU(2)2 and SU(2)4, we maintain consistent 0-based coordinate indexing: write XL 0,A,XL 1,B
for the left-invariant derivatives acting on v0,v1 respectively, and define the literal four-edge
compensated derivatives on any Φ ∈C1(SU(2)4) by
(DA 4,0Φ)(a) := d dt ⏐⏐⏐⏐ t=0 Φ ( TγA 0,t (a) ) , (DB 4,1Φ)(a) := d ds ⏐⏐⏐⏐ s=0 Φ ( TγB 1,s (a) ) . (10)
For Φ ∈C2(SU(2)4), Theorem 3.2(b) yields [DA 4,0,DB 4,1]Φ = 0.
Theorem 3.3 (General C1/C2 differential descent and necessity of γ(0) = I). (a) General
smooth descent: Let γ,η : R → SU(2) be C1 curves with γ(0) = η(0) = I and γ′(0) = A,
η′(0) = B ∈ su(2). For every F ∈C1(SU(2)2) and every a∈ SU(2)4,
d
dt
⏐⏐⏐⏐
t=0
(F ◦r)
(
Tγ 0,t(a) ) = (DA 4,0(F ◦r))(a) = (XL 0,AF )(r(a)), (11)
and analogously for Tη 1,s. If F ∈C2(SU(2)2), then
d
ds
⏐⏐⏐⏐
s=0
(
DA 4,0(F ◦r) )( Tη 1,s(a) ) = ( DB 4,1DA 4,0(F ◦r) ) (a) = (XL 1,BXL 0,AF )(r(a)). (12)
(b) Explicit Pauli specialization on Wα,β 4 : For all α,β ∈ SU(2), a∈ SU(2)4 with (v0,v1) = r(a),
and all A,B ∈ su(2) (in particular A,B ∈{X1,X2,X3}),
(DA 4,0Wα,β 4 )(a) = tr2(βv0Aαv1), (DB 4,1DA 4,0Wα,β 4 )(a) = tr2(βv0Aαv1B). (13)
(c) Necessity of γ(0) = I (Witness W4): For the nonlinear observable F (v0,v1) := (tr2(v0))2 and
the shifted curve ˜γ(t) := gbase exp(tX1) with gbase = g( 3 5 , 4 5 , 0, 0) ∈ SU(2), at a = (I,I,I,I)
one has (XL 0,X1 F )(I,I) = 0, whereas d dt
⏐⏐⏐
t=0
(F ◦r)(T ˜γ 0,t(a)) = − 12 25 ̸= 0.
Proof. (a) By Theorem 3.2(a), (F ◦r)(Tγ 0,t(a)) = F (v0γ(t),v1). Since γ(0) = I and γ′(0) =
A, the curve t ↦→ v0γ(t) passes through v0 at t = 0 with the same tangent vector v0A ∈
Tv0 SU(2) as t ↦→ v0 exp(tA). By the chain rule on the manifold SU(2)2, its derivative at t = 0
equals (XL 0,AF )(v0,v1) = (XL 0,AF )(r(a)). For F ∈ C2(SU(2)2), applying the same step to G :=
XL 0,AF ∈ C1(SU(2)2) along Tη 1,s gives (12). (b) Since Wα,β 4 = Wβ,α 2 ◦r (Theorem 2.5(a)) and
Wβ,α 2 (v0,v1) = tr2(βv0αv1) is bilinear in the matrices (v0,v1), differentiating v0 ↦→ v0 exp(tA)
and v1 ↦→ v1 exp(sB) at t = s = 0 yields (13). (c) At v0 = I, tr2(exp(tX1)) = cos(t/2) =
1 + O(t2), so d dt
⏐⏐⏐
0
(tr2(exp(tX1)))2 = 0. For gbase = g( 3 5 , 4 5 , 0, 0), det gbase = 9+16 25 = 1, and
tr2(gbase(I + tX1 + O(t2))) = 3 5 − 2 5 t + O(t2); squaring gives 9 25 − 12 25 t + O(t2), whose derivative at
t = 0 is − 12 25 ̸= 0. (Dual-number jet descent of W4 and Witness W4 are machine-checked in Lean
Theorems 15–17.)
7

--- Page 8 ---
4 Pauli Trace–Skein Closure, Normalization Scaling, and Unre-
stricted Four-Edge Ward Identity
4.1 Explicit Resolutions, Scaled Fierz Closure, and Ordinary-Edge DHK Op-
erator
Definition 4.1 (Direct and reverse resolutions, compensated and DHK mixed operators). For
all α,β ∈ SU(2) and a = (a1,a2,a3,a4) ∈ SU(2)4 with (v0,v1) = r(a), define the direct resolution
and the two distinct reverse resolutions:
Wα,β 4,dir(a) := Wα,β 4 (a) = tr2(βv0αv1), (14)
Wα,β q,rev(a) := tr2(βv0v−1 1 α−1) = tr2 ( βa2a−1 4 a3a−1 1 α−1) , (15)
Wα,β DHK,rev(a) := tr2 ( (a−1 3 βa2)(a−1 4 αa1)−1) = tr2 ( a−1 3 βa2a−1 1 α−1a4 ) . (16)
Let XL a1,A,XL a2,A denote ordinary-edge left-invariant differentiation (a1 ↦→ a1 exp(sA), a2 ↦→
a2 exp(tA)). For any scale λ∈ R (X(λ) k = λXk), define the second-order differential operators on
C2(SU(2)4),
L(λ) 4,q :=
3∑
k=1
D
X (λ) k
4,1 D
X (λ) k
4,0 , L(λ) DHK :=
3∑
k=1
XL a1,X (λ) k XL a2,X (λ) k , (17)
and their pointwise actions on Wα,β 4 : C(λ) q (a) := (L(λ) 4,qWα,β 4 )(a) and C(λ) DHK(a) := (L(λ) DHKWα,β 4 )(a),
dropping the superscript when λ = 1 (Cq := C(1) q , CDHK := C(1) DHK).
Theorem 4.2 (Scaled Pauli trace–skein closure and factorized forms). For all U,V ∈ SU(2) and
every λ∈ R,
3∑
k=1
tr2
(
UX(λ) k VX(λ) k ) = λ2 ( − 1 4 tr2(UV ) − 1 2 tr2(UV−1) ) = λ2 ( 1 4 tr2(UV ) − tr2(U)tr2(V ) ) . (18)
Consequently, for all α,β ∈ SU(2), a∈ SU(2)4 with (v0,v1,h) = πphys(a), and every λ∈ R:
C(λ) q (a) = λ2
(
− 1 4 Wα,β 4,dir(a) − 1 2 Wα,β q,rev(a) ) = λ2 ( 1 4 Wα,β 4 (a) − tr2(βv0) tr2(αv1) ) , (19)
C(λ) DHK(a) = λ2 ( − 1 4 Wα,β 4,dir(a) − 1 2 Wα,β DHK,rev(a) ) = λ2 ( 1 4 Wα,β 4 (a) − tr2(a−1 3 βa2) tr2(a−1 4 αa1) ) . (20)
In particular, λ = 1 (Xk = i 2 σk, tr2(X2 k) = − 1 4 ) yields (−1/4,−1/2), whereas λ = √ 2 yields
(−1/2,−1) and λ = 2 (iσk) yields (−1,−2).
Proof. The standard 2 × 2 Pauli completeness relation ∑3 k=1(σk)ab(σk)cd = 2δadδbc −δabδcd multi-
plied by (iλ/2)2 = −λ2/4 gives ∑3 k=1 Tr(UX(λ) k VX(λ) k ) = λ2(− 1 2 Tr(U)Tr(V )+ 1 4 Tr(UV )). Dividing
by 2 yields ∑ k tr2(UX(λ) k VX(λ) k ) = λ2( 1 4 tr2(UV ) − tr2(U)tr2(V )). Substituting tr2(U)tr2(V ) = 1
2 tr2(UV ) + 1 2 tr2(UV−1) from (3) gives (18). Applying (18) to (U,V ) = (βv0,αv1) (using (13))
gives (19), and applying it to (U,V ) = (a−1 3 βa2,a−1 4 αa1) gives (20). (Machine-checked in Lean
Theorems 7–8 and 18–19.)
4.2 Self-Contained Unrestricted Four-Edge Ward Identity and Quotient De-
scent
Because TγA 0,t and TγA 1,s preserve µ⊗4 H on all of SU(2)4 (Theorem 3.2(c)) and SU(2)4 is compact,
every Φ ∈C2(SU(2)4) automatically supplies uniform bounded majorants for dominated differenti-
ation—eliminating all external black-box Ward-data structures from Version 1.
Theorem 4.3 (Self-contained unrestricted four-edge compensated-flow Ward identity and descent).
Let α,β ∈ SU(2) and Φ ∈C2(SU(2)4).
8

--- Page 9 ---
(a) Unrestricted four-edge compensated Ward identity:
∫
SU(2)4
(
L4,qΦ
)
(a) Wα,β 4 (a) dµ⊗4 H (a) =
∫
SU(2)4
Φ(a)
(
− 1 4 Wα,β 4,dir(a) − 1 2 Wα,β q,rev(a) ) dµ⊗4 H (a). (21)
(b) Quotient descent: If Φ = ρ ◦ r with ρ ∈ C2(SU(2)2), then (L4,q(ρ ◦ r))(a) =(∑3
k=1 XL 1,XkXL 0,Xkρ ) (r(a)) by Theorem 3.3(a), and Corollary 2.6 descends (21) iden-
tically to the two-coordinate Ward identity on SU(2)2:
∫
SU(2)2
( 3∑
k=1
XL 1,XkXL 0,Xkρ(v)
)
Wβ,α 2 (v) dµ⊗2 H (v)
=
∫
SU(2)2
ρ(v)
(
− 1 4 Wβ,α 2 (v) − 1 2 Wβ,α 2,rev(v) ) dµ⊗2 H (v), (22)
where Wβ,α 2,rev(v0,v1) := tr2(βv0v−1 1 α−1).
(c) Parallel ordinary-edge DHK Ward identity: By the same argument applied to a1 ↦→a1 exp(sXk)
and a2 ↦→a2 exp(tXk), every Φ ∈C2(SU(2)4) also satisfies
∫
SU(2)4
(
LDHKΦ
)
(a) Wα,β 4 (a) dµ⊗4 H (a) =
∫
SU(2)4
Φ(a)
(
− 1 4 Wα,β 4,dir(a) − 1 2 Wα,β DHK,rev(a) ) dµ⊗4 H (a).
(23)
Proof. First establish skew-symmetry of DA 4,0 and DA 4,1 on C1(SU(2)4): for any f,g∈C1(SU(2)4)
and A∈ su(2), Theorem 3.2(c) yields
∫
SU(2)4
f
(
TγA 0,t (a) ) g ( TγA 0,t (a) ) dµ⊗4 H (a) = ∫ SU(2)4 f(a) g(a) dµ⊗4 H (a) (∀t∈ R).
Because SU(2)4 is compact and f,g∈C1(SU(2)4), the map (t,a) ↦→ ∂ ∂t[(fg)(TγA 0,t (a))] is continuous
on [−1, 1]×SU(2)4 and hence uniformly bounded by a constant M <∞∈L1(µ⊗4 H ). Differentiating
under the integral sign at t = 0 by the dominated convergence theorem and applying the product
rule yields ∫
SU(2)4
(DA 4,0f)(a) g(a) dµ⊗4 H (a) = −
∫
SU(2)4
f(a) (DA 4,0g)(a) dµ⊗4 H (a),
and identically for DA 4,1. Now take Φ ∈C2(SU(2)4) and A = Xk: since DXk 4,0 Φ ∈C1(SU(2)4) and
Wα,β 4 ∈C∞(SU(2)4), two integrations by parts give
∫
SU(2)4
(DXk 4,1 DXk 4,0 Φ) Wα,β 4 dµ⊗4 H = −
∫
SU(2)4
(DXk 4,0 Φ) (DXk 4,1 Wα,β 4 ) dµ⊗4 H
= +
∫
SU(2)4
Φ (DXk 4,0 DXk 4,1 Wα,β 4 ) dµ⊗4 H
=
∫
SU(2)4
Φ (DXk 4,1 DXk 4,0 Wα,β 4 ) dµ⊗4 H ,
using [DXk 4,0 ,DXk 4,1 ] = 0 (Theorem 3.2(b)). Summing over k ∈{1, 2, 3} and substituting Theo-
rem 4.2 (19) at λ = 1 yields (21). Part (b) follows directly from Theorem 3.3(a) and Corol-
lary 2.6(b) (since all integrands are continuous on compact SU(2)2, hence in L1). Part (c) uses
right-invariance of µH on a1,a2 identically, substituting (20).
5 The Exact Cq–CDHK Discrepancy, Outer-Vertex Gauge Di-
chotomy, and Orthogonal Collapse Obstruction
We now completely resolve the open comparison problem from Version 1, showing that the third
physical coordinate h = a4a−1 3 governs an exact algebraic, gauge-theoretic, and probabilistic
obstruction between Cq and CDHK.
9

--- Page 10 ---
5.1 Exact Discrepancy Formula and Outer-Vertex Gauge Dichotomy
Under an outer-vertex gauge transformation (h1,h2,h3,h4) ∈ SU(2)4 acting at the four exterior
endpoints of the crossing edges, the variables transform as
ai ↦−→hiai (i = 1, 2, 3, 4), β ↦−→h3βh−1 2 , α↦−→h4αh−1 1 . (24)
Theorem 5.1 (Physical-coordinate discrepancy law and outer-vertex gauge dichotomy). Let
α,β ∈ SU(2) and a ∈ SU(2)4, with physical quotient coordinates (v0,v1,h) = πphys(a) =
(a2a−1 4 ,a1a−1 3 ,a4a−1 3 ).
(a) Physical-coordinate representations:
Wα,β DHK,rev(a) = tr2 ( hβv0hv−1 1 α−1) , (25)
Cq(a) −CDHK(a) = tr2(βv0h) tr2(αv1h−1) − tr2(βv0) tr2(αv1)
= − 1 2
(
Wα,β q,rev(a) −Wα,β DHK,rev(a) ) . (26)
(b) Center coincidence and geodesic law: Whenever h ∈ {±I} (i.e., a4 = ±a3), one has
Wα,β DHK,rev(a) = Wα,β q,rev(a) and Cq(a) = CDHK(a). Conversely, along the geodesic h(θ) =
exp(θX1) = g(cos θ 2 , sin θ 2 , 0, 0) at α = β = v0 = v1 = I (realized by a = (I,h(θ),I,h(θ))),
Cq(a) = − 3 4 , CDHK(a) = 1 4 − cos2(θ 2 ) , Cq(a) −CDHK(a) = − sin2(θ 2 ) , (27)
attaining its extremal discrepancy −1 at θ = π (h = iσ1, Witness W3).
(c) Outer-vertex gauge dichotomy: Under (24), Wα,β 4 , Wα,β DHK,rev, and CDHK are strictly invariant
for all (h1,h2,h3,h4) ∈ SU(2)4. By contrast, Wα,β q,rev transforms as
Wα,β q,rev ↦−→ tr2 ( h−1 4 h3 βa2a−1 4 (h−1 4 h3) a3a−1 1 α−1) ,
which leaves Wα,β q,rev and Cq invariant for all (α,β,a) if and only if h−1 4 h3 ∈{±I} (outer
endpoints 3 and 4 locked up to the center Z2).
Proof. (a) From (6), a2 = v0ha3, a1 = v1a3, and a4 = ha3. Hence a−1 3 βa2 = a−1 3 (βv0h)a3 and
a−1 4 αa1 = a−1 4 (αv1h−1)a4, so trace cyclicity yields tr2(a−1 3 βa2) = tr2(βv0h) and tr2(a−1 4 αa1) =
tr2(αv1h−1). Similarly, substituting a2 = v0ha3, a−1 1 = a−1 3 v−1 1 , and a4 = ha3 into (16) gives
Wα,β DHK,rev(a) = tr2(a−1 3 βv0ha3a−1 3 v−1 1 α−1ha3) = tr2(hβv0hv−1 1 α−1).
Subtracting (20) from (19) at λ = 1 yields (26). (b) If h = ±I, then hβv0h = (±I)2βv0 = βv0,
so (25) equals (15). At α = β = v0 = v1 = I and h = g(c,s, 0, 0) (c2 + s2 = 1), W4 =
Wq,rev = 1, WDHK,rev = tr2(h2) = c2 −s2 = 2c2 − 1, giving Cq = − 3 4 , CDHK = 1 4 −c2, and
Cq −CDHK = c2 − 1 = −s2. (c) Under (24), the petal holonomies u1 := a−1 3 βa2 and u2 :=
a−1 4 αa1 are strictly invariant, hence so are W4 = tr2(u1u2), WDHK,rev = tr2(u1u−1 2 ), and CDHK.
Meanwhile, β′a′ 2(a′ 4)−1a′ 3(a′ 1)−1(α′)−1 = h3βa2a−1 4 (h−1 4 h3)a3a−1 1 α−1h−1 4 , whose trace by cyclicity
is tr2((h−1 4 h3)βa2a−1 4 (h−1 4 h3)a3a−1 1 α−1). If k := h−1 4 h3 ∈{±I}, the two k factors cancel identically;
conversely, setting α = β = ai = I gives tr2(k2) = 2(tr2(k))2 − 1 = 1 ⇐⇒ tr2(k) = ±1 ⇐⇒ k =
±I. (Machine-checked in Lean Theorems 20–24 and 33.)
5.2 Symplectic SU(2) Quadratic Haar Lemma and Orthogonal Collapse Theo-
rem
The single algebraic engine governing all probabilistic comparisons between Cq and CDHK is the
quadratic Haar average of the pseudoreal (symplectic) fundamental representation of SU(2).
10

--- Page 11 ---
Lemma 5.2 (Symplectic SU(2) quadratic Haar lemma). For every U = g(u),V = g(v) with
u,v∈ R4 (writing U∗ = g(¯u), V∗ = g(¯v)),
∫
SU(2)
gUgdµH(g) = −1 2U∗, ∫ SU(2) tr2(gUgV ) dµH(g) = −1 2tr2(U∗V ) = −1 2tr2(UV∗). (28)
In particular, whenever U,V ∈ SU(2) (so U∗ = U−1 and V∗ = V−1), one has ∫ SU(2) gUgdµH(g) =
− 1 2 U−1 and ∫ SU(2) tr2(gUgV ) dµH(g) = − 1 2 tr2(U−1V ) = − 1 2 tr2(UV−1).
Proof. Write g = g(q) = q0I + i∑3 k=1 qkσk on S3. By O(4)-symmetry of µS3 , ∫ S3 qµqν dµS3 (q) = 1
4 δµν (since ∑3 µ=0 q2 µ = 1). Expanding gUg and integrating termwise yields
∫
SU(2)
gUgdµH(g) = 1 4
(
U −
3∑
k=1
σkUσk
)
.
By Pauli completeness, ∑3 k=1 σkUσk = 2Tr(U)I−U = 4tr2(U)I−U. Substituting and applying
the linear identity U + U∗ = 2tr2(U)I (which holds for all u∈ R4, since g(u) + g(¯u) = 2u0I) gives
∫
SU(2)
gUgdµH(g) = 1 4 ( 2U − 4tr2(U)I ) = 1 2U − tr2(U)I = −1 2U∗.
Multiplying on the right by V, taking tr2, and using tr2(U∗V ) = tr2((U∗V )∗) = tr2(V∗U) =
tr2(UV∗) establishes (28); on SU(2), U∗ = U−1 and V∗ = V−1. Because the integrand is degree 2
in q, the 8-vertex 16-cell spherical 3-design 1 8 ∑3 k=0(f(ek) + f(−ek)) evaluates (28) identically
(machine-checked in Lean Theorems 25–26).
Theorem 5.3 (Orthogonal Collapse and Two-Petal Yang–Mills Obstruction). Fix α,β ∈ SU(2).
(a) Quotient-density collapse of CDHK: For every ρ∈L1(SU(2)2,µ⊗2 H ), the conditional expectation
over the third physical coordinate h = a4a−1 3 satisfies
EµH(dh)
[
Wα,β DHK,rev | (v0,v1) ] = −1 2Wα,β 4 (v0,v1) =⇒ ∫ SU(2)4 ρ(r(a)) CDHK(a) dµ⊗4 H (a) = 0.
(29)
(b) Single-product collapse of Cq: For every f ∈L1(SU(2),µH), setting ρ(v0,v1) := f(βv0αv1)
yields
EµH
[
Wα,β q,rev |βv0αv1 = w ] = −1 2tr2(w) =⇒ ∫ SU(2)4 f(βv0αv1) Cq(a) dµ⊗4 H (a) = 0. (30)
In particular, if f ∈ C2(SU(2)), both sides of the quotient-lifted Ward identity (21)–(22)
collapse identically to 0 = 0.
(c) Two-petal Yang–Mills obstruction: Let ρYM(a) := f1(a−1 3 βa2) f2(a−1 4 αa1) be any normalized
two-petal class probability density with f1,f2 ∈L1(SU(2),µH) satisfying ∫ SU(2) fk(u) dµH(u) =
1 and conjugation-/inversion-invariance fk(gug−1) = fk(u) = fk(u−1), and let ck :=∫
SU(2) tr2(u)fk(u) dµH(u). Then:
(i) The pushforward density on SU(2)2 is the single-product convolution ¯ρYM(v0,v1) :=∫
SU(2) ρYM(Ψ−1(v0,v1,h,a3)) dµH(h) = (f1 ∗f2)(βv0αv1);
(ii) EρYM [Wα,β q,rev] = − 1 2 EρYM [Wα,β 4 ] = − 1 2 c1c2, forcing EρYM [Cq] = 0 (both the unrestricted
four-edge compensated Ward identity (21) on ρYM and the quotient Ward identity (22)
on ¯ρYM collapse to 0 = 0);
11

--- Page 12 ---
(iii) By contrast, EρYM [Wα,β DHK,rev] = +EρYM [Wα,β 4 ] = c1c2, yielding the nonzero Makeenko–
Migdal expectation
EρYM [CDHK] = −3 4 EρYM [Wα,β 4 ] = −3 4 c1c2. (31)
In particular, for the SU(2) heat kernel pt solving ∂tpt = ∆SU(2)pt with Casimir Laplacian
∆SU(2) := ∑3 k=1(XL Xk)2 (which satisfies ∆SU(2)tr2(u) = ∑3 k=1 tr2(uX2 k) = − 3 4 tr2(u) by
Theorem 2.2(3), hence
∫
pt(u)tr2(u) dµH(u) = e− 3 4 t and pt2 ∗pt4 = pt2+t4 for t2,t4 > 0),
taking f1 = pt2 , f2 = pt4 yields ¯ρYM(v0,v1) = pt2+t4 (βv0αv1), EρYM [Cq] = 0, and
EρYM [CDHK] = − 3 4 e− 3 4 (t2+t4) ̸= 0.
Proof. (a) Pull back along πphys via Theorem 2.5(c) and integrate first over h ∼ µH using (25)
and Lemma 5.2 with U = βv0, V = v−1 1 α−1:
∫
SU(2)
Wα,β DHK,rev(v0,v1,h) dµH(h) = −1 2tr2 ( (βv0)(v−1 1 α−1)−1)
= −1 2tr2(βv0αv1) = −1 2Wα,β 4 (v0,v1).
Hence
∫
SU(2) CDHK(v0,v1,h) dµH(h) = (− 1 4 − 1 2 (− 1 2 ))Wα,β 4 (v0,v1) = 0. Since |ρ(v0,v1)CDHK|≤
3
4 |ρ(v0,v1)|∈L1, Fubini gives (29).
(b) Change variables on SU(2)2 from (v0,v1) to (w,g) := (βv0αv1, (αv1)−1), which preserves
µ⊗2 H by bi-invariance and inversion invariance of µH. Then βv0 = wg, v−1 1 α−1 = g, so W4 = tr2(w)
and Wq,rev = tr2(wg2). Integrating over g ∼ µH by Lemma 5.2 (with U = I, V = w) gives∫
SU(2) tr2(wg2) dµH(g) = − 1 2 tr2(w), so ∫ SU(2) CqdµH(g) = 0; Fubini yields (30).
(c) For (i), recall from Theorem 5.1(a) that a−1 3 βa2 is conjugate to βv0h and a−1 4 αa1 is conjugate
to αv1h−1 ∼h−1αv1. By conjugation invariance of f1,f2,
¯ρYM(v0,v1) =
∫
SU(2)
f1(βv0h) f2(h−1αv1) dµH(h) = (f1 ∗f2)(βv0αv1),
using the substitution u = βv0h (h−1αv1 = u−1(βv0αv1)). For (ii)–(iii), change variables on
SU(2)4 from (a1,a2,a3,a4) to (u1,u2, ˜h,a3) := (a−1 3 βa2, a−1 4 αa1, a−1 4 a3, a3): fixing (a3,a4) and
left-translating (a1,a2) preserves µ⊗2 H (da1 da2), and then fixing a3 and applying a4 ↦→ ˜h = a−1 4 a3
preserves µH(da4) by inversion- and right-invariance, so (u1,u2, ˜h,a3) are i.i.d. µH. In these
coordinates, ρYM = f1(u1)f2(u2), W4 = tr2(u1u2), and WDHK,rev = tr2(u1u−1 2 ) are all independent
of (˜h,a3), whereas substituting a2 = β−1a3u1 and a1 = α−1a4u2 into (15) and applying trace
cyclicity to move a3 to the right gives
Wα,β q,rev = tr2(a3u1a−1 4 a3u−1 2 a−1 4 ) = tr2(u1(a−1 4 a3)u−1 2 (a−1 4 a3)) = tr2(˜hu1˜hu−1 2 ).
Integrating first over the independent Haar variable ˜h ∼ µH by Lemma 5.2 yields E[Wq,rev |
u1,u2] = − 1 2 tr2(u1u2) = − 1 2 W4, hence EρYM [Cq] = 0. Meanwhile, because fk is a class function on
SU(2), the matrix integral
∫
SU(2) ufk(u) dµH(u) commutes with all of SU(2) and therefore equals
ckI by Schur’s lemma (where ck =
∫
tr2(u)fk(u) dµH(u)). Independence of u1,u2 and inversion
invariance f2(u−1 2 ) = f2(u2) then give EρYM [W4] = tr2((c1I)(c2I)) = c1c2 = EρYM [WDHK,rev],
whence EρYM [CDHK] = (− 1 4 − 1 2 )c1c2 = − 3 4 c1c2. (All algebraic conditional-collapse identities are
machine-checked in Lean Theorems 27–29.)
6 Exact Non-Vacuous Rational Witnesses and Quantitative
Benchmarks
To demonstrate that Theorem 4.3 is strictly non-vacuous and to concretely verify every mechanism
in Sections 3–5, we exhibit four exact rational witnesses (Table 3), each independently certified in
both standalone Lean 4.36.0 and our zero-float Python/SymPy suite.
12

--- Page 13 ---
Table 2: Exact Orthogonal Collapse Matrix (Theorem 5.3): Cq and CDHK live on orthogonal
families of densities.
Density class on SU(2)4 E[Cq] (Compensated) E[CDHK] (Ordinary-Edge
DHK)
Quotient-factored ρ(v0,v1) (e.g. W1: 1 +
ε tr2(βv0)tr2(αv1))
Nonzero (− 3ε 64 on W1) ≡ 0 (collapsed by h-averaging)
Single-product f(βv0αv1) (incl. ¯ρYM =
pt2 +t4 (βv0αv1))
≡ 0 (Ward collapses to 0 = 0) ≡ 0 (collapsed by h-averaging)
Two-petal class ρYM = f1(u1)f2(u2) (e.g.
W2, pt2 ⊗pt4 )
≡ 0 (collapsed by h−1-
averaging)
Nonzero (− 3 4 c1c2 =
− 3 4 e− 3 4 (t2 +t4 ))
• Witness W1 (Non-vacuous compensated-flow Ward witness): Fix ε∈ (−1, 1) and
define the strictly positive smooth probability density on SU(2)2,
ρε(v0,v1) := 1 + ε tr2(βv0) tr2(αv1) > 0, ˜ρε := ρε ◦r∈C∞(SU(2)4).
Writing x = βv0 = g(q) and y = αv1 = g(p), one has E[˜ρε] = 1, Eρε[W4] = Eρε[Wq,rev] = ε 16 ,
and (L4,q ˜ρε)(a) = ε∑3 k=1 tr2(xXk)tr2(yXk) = ε 4 (q1p1 + q2p2 + q3p3). Integrating against
W4 = q0p0 −∑3 k=1 qkpk gives exact agreement of both sides of (21)–(22),
∫
SU(2)4
(L4,q ˜ρε) Wα,β 4 dµ⊗4 H = −3ε 64 = ∫ SU(2)4 ˜ρεCqdµ⊗4 H , ∫
SU(2)4
˜ρεCDHK dµ⊗4 H = 0.
At ε = 1 2 , both Ward sides equal − 3 128 ̸= 0 (Lean Theorem 30). By contrast, for the single-
product density ρsp(v0,v1) = 1 + εWβ,α 2 (v0,v1), both Ward sides equal 0 (Lean Theorem 32).
• Witness W2 (Two-petal polynomial contrast witness): Fix ε1,ε2 ∈ (−1, 1) and set
ρpetal(a) := (1 + ε1tr2(u1))(1 + ε2tr2(u2)) > 0 where u1 = a−1 3 βa2, u2 = a−1 4 αa1. Here ck = εk 4 ,
giving E[W4] = E[WDHK,rev] = ε1ε2 16 , E[Wq,rev] = −ε1ε2 32 , Eρpetal [Cq] = 0, and
∫
SU(2)4
(LDHKρpetal) Wα,β 4 dµ⊗4 H = −3ε1ε2 64 = ∫ SU(2)4 ρpetal CDHK dµ⊗4 H .
At ε1 = ε2 = 1 2 , E[CDHK] = − 3 256 ̸= 0 while E[Cq] = 0 (Lean Theorem 31).
• Witness W3 (Pointwise extremal discrepancy and outer-vertex gauge breaking): At
α = β = I and a = (I,h,I,h) with h = g(0, 1, 0, 0) = iσ1 ∈ SU(2), one has W4 = Wq,rev = 1,
WDHK,rev = −1, Cq = − 3 4 , CDHK = + 1 4 , and Cq −CDHK = −1. Under the outer-vertex gauge
shift h3 = g( 3 5 , 4 5 , 0, 0), h1 = h2 = h4 = I applied to α = β = ai = I, both W4 and WDHK,rev
stay identically 1, whereas Wq,rev jumps from 1 to − 7 25 (exact shift − 32 25 ; Lean Theorem 24).
• Witness W4 (γ(0) ̸= I nonlinear descent defect): As proved in Theorem 3.3(c),
F (v0,v1) = (tr2(v0))2 at v0 = I has left-invariant derivative 0 along X1, whereas the shifted
curve g( 3 5 , 4 5 , 0, 0) exp(tX1) produces derivative − 12 25 ̸= 0 (Lean Theorem 17).
7 Formal Verification Architecture and Reproducibility
7.1 Standalone Zero-Mathlib Lean 4.36.0 Development
All 33 algebraic, Lie-theoretic, chart, flow, jet-descent, Fierz, discrepancy, outer-gauge, symplectic-
Haar, conditional-collapse, and exact-witness theorems are formalized in a single standalone file
lean/Su2CrossingDescent.lean depending exclusively on Init.Grind.Ring (zero Mathlib, zero external
13

--- Page 14 ---
Table 3: Summary of exact rational witnesses certified in Lean 4.36.0 and zero-float SymPy.
Witness Configuration / density Primary quantity Value Contrast quantity Lean
W1 ρ1/2 = 1 + 1 2 tr2(βv0)tr2(αv1) Ward LHS = RHS −3/128 Eρ1/2 [CDHK] = 0 Thm. 30
W1-sp ρsp = 1 + ε tr2(βv0αv1) Ward LHS = RHS 0 Eρsp [CDHK] = 0 Thm. 32
W2 ρpetal (ε1 = ε2 = 1 2 ) DHK LHS = RHS −3/256 Eρpetal [Cq] = 0 Thm. 31
W3-disc α = β = I, h = g(0, 1, 0, 0) Cq −CDHK −1 Cq = − 3 4 , CDHK = 1 4 Thm. 24, 33
W3-og Outer gauge h3 = g( 3 5 , 4 5 , 0, 0) ∆Wq,rev −32/25 ∆W4 = ∆WDHK,rev = 0 Thm. 24
W4 F = (tr2v0)2, gbase =
g( 3 5 , 4 5 , 0, 0)
d
dt
⏐⏐
0 F (gbaseetX1 ) −12/25 (XL 0,X1 F )(I) = 0 Thm. 17
−1.00 −0.75 −0.50 −0.25 0.00 0.25 0.50 0.75 1.00
Coupling parameter ε ∈ (−1, 1)
−0.04
−0.02
0.00
0.02
0.04
Expectation value
W1 (ε = 1 2): − 3 128
(a) Quotient-Factored Family ρε(v0, v1)
ρε[Cq] = −3ε 64 (Ward LHS = RHS)
ρε[CDHK] ≡ 0 (h-collapse)
0 1 2 3 4 5
Total petal area t2 + t4 ≥ 0
−0.8
−0.6
−0.4
−0.2
0.0
Expectation value
t2 + t4 → 0 + : −3 4
(b) Two-Petal Heat-Kernel Measure ρYM = pt2 ⊗ pt4
ρYM[CDHK] = −3 4e−3 4(t2 + t4)
ρYM[Cq] ≡ 0 (Ward 0 = 0)
Figure 1: Orthogonal Collapse Theorem (Theorem 5.3): (a) on the quotient-factored family
ρε(v0,v1) = 1 + ε tr2(βv0)tr2(αv1), the compensated Ward identity is strictly nontrivial (− 3ε 64 ,
Witness W1 atε = 1 2 ), while E[CDHK] ≡ 0; (b) on the two-petal heat-kernel measure ρYM = pt2 ⊗pt4 ,
E[CDHK] = − 3 4 e− 3 4 (t2+t4) is strictly nonzero while E[Cq] ≡ 0.
0.00 0.25 0.50 0.75 1.00 1.25 1.50 1.75 2.00
Geodesic angle θ/π (θ = 0 : h = I, θ = 2π : h = −I)
−1.0
−0.8
−0.6
−0.4
−0.2
0.0
0.2
0.4
Operator value
W3 (h = iσ1): Δ = −1
(a) Pointwise Discrepancy along h(θ) = exp(θX1)
Cq(h) = −3 4
CDHK(h) = 1 4 − cos2 (θ/2)
Cq − CDHK = −sin2 (θ/2)
0.00 0.25 0.50 0.75 1.00 1.25 1.50 1.75 2.00
Outer gauge angle ϕ/π
−1.0
−0.5
0.0
0.5
1.0
Resolution value
W3: h3 = (3 5, 4 5, 0, 0)
Wq, rev = − 7 25 (Δ = −32 25)
(b) Outer-Vertex Gauge Dichotomy (h3 = exp(ϕX1), h4 = I)
Wα, β 4 , Wα, β DHK, rev ≡ 1 (invariant)
Wα, β q, rev(h3) = cos ϕ (gauge-broken)
Center ℤ2: h−1 4 h3 = ±I
Figure 2: Pointwise discrepancy and outer-vertex gauge dichotomy (Theorem 5.1): (a) along the
geodesic h(θ) = exp(θX1) at α = β = v0 = v1 = I, Cq −CDHK = − sin2(θ/2) vanishes precisely
at the center h∈{±I} (θ∈{0, 2π}) and attains −1 at W3 (θ = π), with Pythagorean rational
sample points marked; (b) under outer-vertex gauge rotation h3(ϕ) = exp(ϕX1), h4 = I, W4 and
WDHK,rev stay identically 1 while Wq,rev = cos ϕ breaks gauge invariance outside the center Z2.
14

--- Page 15 ---
repositories), compiled under Lean 4.36.0 (leanprover/lean4:v4.36.0) with -DwarningAsError=true,
zero sorry, zero warnings, and zero native_decide. The dedicated audit script lean/AuditAxioms.lean
runs #printaxioms on all 33 theorems and verifies that every declaration depends strictly on the
standard logical foundations [propext,Classical.choice,Quot.sound].
Representative unabbreviated Lean 4 signatures (matching lean/Su2CrossingDescent.lean
verbatim):
theorem su2_fierz_scaled [Field F] [IsCharP F 0] (lam : F) (U V : Quat F) :
pauliContractionScaled lam U V =
lam * lam * (-quarter * (Quat.mul U V).tr2 - half * (Quat.mul U V.conj).tr2) /\
pauliContractionScaled lam U V =
lam * lam * (quarter * (Quat.mul U V).tr2 - U.tr2 * V.tr2)
theorem discrepancy_in_physical_coords [Field F] [IsCharP F 0]
(alpha beta : Quat F) (a : FourEdge F) (ha : a.IsSU2) :
WdhkRev alpha beta a =
(Quat.mul (Quat.mul (Quat.mul (piPhys a).2.2 beta)
(Quat.mul (piPhys a).1 (piPhys a).2.2))
(Quat.mul (piPhys a).2.1.conj alpha.conj)).tr2 /\
opCq alpha beta a - opCdhk alpha beta a =
(Quat.mul (Quat.mul beta (piPhys a).1) (piPhys a).2.2).tr2 *
(Quat.mul (Quat.mul alpha (piPhys a).2.1) (piPhys a).2.2.conj).tr2 -
(Quat.mul beta (piPhys a).1).tr2 * (Quat.mul alpha (piPhys a).2.1).tr2 /\
opCq alpha beta a - opCdhk alpha beta a =
-half * (WqRev alpha beta a - WdhkRev alpha beta a)
theorem symplectic_haar_lemma [Field F] [IsCharP F 0] (U V : Quat F) :
haarQuadQuat (fun g => Quat.mul (Quat.mul g U) g) = Quat.smul (-half) U.conj /\
haarQuad (fun g => (Quat.mul (Quat.mul (Quat.mul g U) g) V).tr2) =
-half * (Quat.mul U.conj V).tr2 /\
haarQuad (fun g => (Quat.mul (Quat.mul (Quat.mul g U) g) V).tr2) =
-half * (Quat.mul U V.conj).tr2
Table 4: Complete 1-to-1 map of all 33 audited Lean 4.36.0 theorems in lean/Su2CrossingDescent.
lean.
Paper section / result Count Unabbreviated Lean 4 declaration names (Su2Crossin
gDescent.*)
Sec. 2: SU(2) matrix isomor-
phism, group laws, Cayley–
Hamilton
4 quat_toMat2_hom, quat_ring_laws, su2_group_laws, su2_tr
ace_and_cayley_hamilton
Sec. 2 & 4: Pauli basis, brack-
ets, scaled Fierz closure
4 pauli_normalization_and_orthogonality, pauli_lie_brac
kets, su2_fierz_scaled, su2_fierz_normalizations
Sec. 2 & 3: Three-tier chart
Ψ, gauge hierarchy, Wilson de-
scent, flows
6 psiChart_bijection, three_tier_gauge_hierarchy, wi
lson_word_descent, compensated_flow_intertwining,
compensated_flow_commutation_and_group_law, compensa
ted_flow_preserves_su2
Sec. 3: Jet differential descent
and γ(0) ̸= I Witness W4
3 first_derivative_descent, mixed_derivative_descent,
witness_W4_gamma0_necessity
Sec. 4 & 5: Cq/CDHK closure,
discrepancy, outer gauge iff,
Witness W3
7 opCq_pauli_closure, opCdhk_pauli_closure, discrepanc
y_in_physical_coords, discrepancy_vanishes_at_center,
dhk_outer_vertex_gauge_invariant, wqRev_outer_vertex
_gauge_iff, witness_W3_discrepancy_and_outer_gauge_b
reak
Sec. 5 & 6: S3 cubature, sym-
plectic Haar, collapse, W1–W2,
geodesic law
9 haarQuad_moment_axioms, symplectic_haar_lemma, orthog
onal_collapse_Cdhk_given_quotient, orthogonal_collaps
e_Cq_given_single_product, two_petal_obstruction_Cq_c
ollapse, witness_W1_compensated_ward, witness_W2_two_p
etal_contrast, witness_single_product_ward_collapse,
geodesic_discrepancy_law
Total audited theorems 33 All 33 verified in A u d i t A x i o m s . l e an with axioms ⊆
{propext,Classical.choice,Quot.sound}.
15

--- Page 16 ---
7.2 Zero-Float Exact Python/SymPy Verification and Reproduction Com-
mands
Independently of Lean 4, s r c / e x a c t _ v e r i f y . p y verifies all 6 suites (Pauli/Fierz scaling,
chart/intertwining/W4, discrepancy/outer-gauge/W3, symplectic Haar/collapse, W1/W2/single-
product Ward witnesses, and Pythagorean geodesic samples) using exact sympy.Rational
and fractions.Fraction arithmetic only, and writes data/exact_witnesses.json. The AST
auditor s r c / a s t _ z e r o _ f l o a t _ a u d i t . p y enforces zero floating-point literals, conversions, or
numerical libraries across src/exact_verify.py and tests/test_su2_crossing_descent.py (8/8
pytest- Werror tests pass). Complete reproduction from a fresh clone of the MIT repository
(https://github.com/lluiseriksson/su2-crossing-haar-descent-v2, tag v1.0.1) runs via:
cd lean
lean -DwarningAsError=true -o Su2CrossingDescent.olean Su2CrossingDescent.lean
LEAN_PATH=. lean -DwarningAsError=true AuditAxioms.lean > audit_axioms.log
cd ..
python src/ast_zero_float_audit.py && python src/exact_verify.py && pytest -W error -v
The same pipeline runs automatically in GitHub Actions CI (.github/workflows/ci.yml) on main
and release tags.
8 Conclusion
Version 2 establishes a completely self-contained measure-theoretic, Lie-differential, and formally
verified bridge between four-edge SU(2)4 crossing configurations and the two-coordinate quo-
tient r(a) = (a2a−1 4 ,a1a−1 3 ), while cleanly resolving the open operator-comparison question from
Version 1. Separating physical 1-vertex gauge symmetry (SU(2)4/Gphys ∼= SU(2)3 (v0,v1,h)) from
extended 2-parameter symmetry (SU(2)4/Gext ∼= SU(2)2 (v0,v1)) reveals that the compensated flows
Tγ 0,t,Tη 1,s preserve µ⊗4 H on all of SU(2)4 and yield an unrestricted four-edge Ward identity with
exact closure constants (−1/4,−1/2) at Xk = i 2 σk, yet the quotient reverse resolution Wq,rev
breaks outer-vertex gauge invariance outside h−1 4 h3 ∈{±I}. Via the symplectic quadratic Haar
identity
∫
SU(2) gUgdµH(g) = − 1 2 U−1, Cq and CDHK obey an exact Orthogonal Collapse Theorem:
CDHK vanishes on every quotient-factored density ρ(r(a)), whereas Cq collapses to 0 = 0 on every
single-product and two-petal Yang–Mills density (including pt2 ⊗pt4 ), proving that preserving the
third physical coordinate h = a4a−1 3 is structurally indispensable for any local Makeenko–Migdal
heat-kernel derivation.
References
[1] Bruce K. Driver, Franck Gabriel, Brian C. Hall, and Todd Kemp. The Makeenko–Migdal
equation for Yang–Mills theory on compact surfaces. Communications in Mathematical Physics,
352(3):967–978, 2017.
[2] Bruce K. Driver, Brian C. Hall, and Todd Kemp. Three proofs of the Makeenko–Migdal
equation for Yang–Mills theory on the plane. Communications in Mathematical Physics,
351(2):741–774, 2017.
[3] Lluis Eriksson. Exact two-dimensional SU(2) Yang–Mills in Lean: Weyl integration, heat-kernel
convolution, Migdal invariance, and the exact simple-loop area law. AIRR.SCIENCE Record
ARR-2026-1DNF7Z9F579X8SQA, https://airr.science/papers/ARR-2026-1DNF7Z9F579X8
SQA/, 2026.
[4] Lluis Eriksson. Machine-checked extended gauge invariance at an SU(2) crossing: Four-edge
Wilson holonomy, Haar-preserving quotient coordinates, and reduction to the Ward chart.
AIRR.SCIENCE Record ARR-2026-0JTZHGRV1C8G98TM, https://airr.science/papers/AR
R-2026-0JTZHGRV1C8G98TM/, 2026.
16

--- Page 17 ---
[5] Lluis Eriksson. Machine-checked finite-edge SU(2) crossing Ward identity: Pauli generator
transfer, singlet–triplet closure, iterated Ward hierarchy, and weak heat-kernel boundary.
AIRR.SCIENCE Record ARR-2026-3B7MWNSJS18TYAA4, https://airr.science/papers/AR
R-2026-3B7MWNSJS18TYAA4/, 2026.
[6] Lluis Eriksson. Machine-checked finite-SU(2) trace–skein closure for Makeenko–Migdal crossing
terms. AIRR.SCIENCE Record ARR-2026-7C7E7PRA1Y8MNAWK, https://airr.science/pap
ers/ARR-2026-7C7E7PRA1Y8MNAWK/, 2026.
[7] Lluis Eriksson. Machine-checked Haar integration by parts on finite SU(2) edge spaces:
One-parameter Pauli subgroups, exact polynomial Haar algebra, Casimir spectrum, and
ordered two-generator transfer. AIRR.SCIENCE Record ARR-2026-2FKPJ10YES8A0TWE, https:
//airr.science/papers/ARR-2026-2FKPJ10YES8A0TWE/, 2026.
[8] Thierry Lévy. The master field on the plane. Astérisque, 388:ix+201, 2017.
[9] Yu. M. Makeenko and A. A. Migdal. Exact equation for the loop average in multicolor QCD.
Physics Letters B, 88(1–2):135–137, 1979.
17

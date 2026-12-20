# Discrete Witten Laplacians, Helffer-Sjostrand Covariance Calculus, Brascamp-Lieb Hessian Coercivity, and Exact Obstructions to Lattice Gauge Spectral-Gap Reductions

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-46C3FRWKDN91YBNR/](https://airr.science/papers/ARR-2026-46C3FRWKDN91YBNR/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-46C3FRWKDN91YBNR/ARR-2026-46C3FRWKDN91YBNR-v2.pdf](https://airr.science/papers/ARR-2026-46C3FRWKDN91YBNR/ARR-2026-46C3FRWKDN91YBNR-v2.pdf)
- **AIRR Identifier:** `ARR-2026-46C3FRWKDN91YBNR` (`v2`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, Witten Laplacian, Helffer-Sjostrand covariance, Brascamp-Lieb inequality, discrete Hodge theory, Schur complement, Eyring-Kramers tunneling, lattice gauge theory, formal verification, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.10/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202646c3frwkdn91ybnr.v2](https://n2t.net/ark:/77985/a1arr202646c3frwkdn91ybnr.v2)

## How to Cite

> Lluis Eriksson (2026). Discrete Witten Laplacians, Helffer-Sjostrand Covariance Calculus, Brascamp-Lieb Hessian Coercivity, and Exact Obstructions to Lattice Gauge Spectral-Gap Reductions. AIRR.SCIENCE, ARR-2026-46C3FRWKDN91YBNR (v2). https://airr.science/papers/ARR-2026-46C3FRWKDN91YBNR/

```bibtex
@article{arr_2026_46c3frwkdn91ybnr,
  author  = {Lluis Eriksson},
  title   = {{Discrete Witten Laplacians, Helffer-Sjostrand Covariance Calculus, Brascamp-Lieb Hessian Coercivity, and Exact Obstructions to Lattice Gauge Spectral-Gap Reductions}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-46C3FRWKDN91YBNR (v2)},
  url     = {https://airr.science/papers/ARR-2026-46C3FRWKDN91YBNR/},
}
```

## Abstract

We present a complete, self-contained, formally verified Version 2 reconstruction of Record ARR-2026-46C3FRWKDN91YBNR. All unproved four-dimensional continuum Yang-Mills claims, unconditional weak-coupling lattice mass-gap assertions, unverified orbifold Morse-Bott non-degeneracy hypotheses, and unproved terminal-scale Witten-Laplacian-to-transfer-matrix equivalences from Version 1 are explicitly retracted and adjudicated in Section 1 and Table 1. In their place, we develop and machine-check from first principles an exact finite-dimensional theory of discrete Witten Laplacians, Helffer-Sjostrand covariance calculus, multi-dimensional Brascamp-Lieb Schur-complement coercivity, and three independent sharp obstruction mechanisms governing lattice gauge spectral-gap reductions. All 66 headline theorems are formally verified in standalone zero-Mathlib Lean 4.36.0 across five modular files (-DwarningAsError=true, 0 sorry, 0 admit, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]): 61 algebraic and ordered-field theorems are instantiated over Q (Lean core Rat) and hold over arbitrary ordered fields, while 5 exponential theorems are universally quantified over a zero-axiom ordered exponential field interface (canonically modeled by R). All five pillars are mirrored 1:1 by an AST-audited zero-float Python/SymPy suite (5/5 exact suites, 7/7 pytest -W error, 0 float literals or casts). Key contributions include: (1) finite-dimensional cochain-complex Witten Laplacians Delta_V^(0), Delta_V^(1), Delta_V^(2), exact intertwining identities, exact nonzero isospectrality, discrete Hodge orthogonality, exact Helffer-Sjostrand covariance representation, isotropic and anisotropic Brascamp-Lieb bounds, and sharpness witnesses on K_2 (45/4) and non-scalar 2x2 P_3 (1/100); (2) exact block-Hessian Schur congruence, 2x2 block-matrix inversion, multi-dimensional coercivity bound lambda_c - eta^2/lambda_f with sharp nullvector threshold, and K-step conditional block-renormalization propagation under geometric decay versus non-decaying collapse; (3) three obstruction mechanisms covering double-well collapse on P_3 and P_5, pure-gauge zero modes on K_square and b_1 = 2 harmonic flat modes on T^2_{2x2} plus su(2) quartic scaling, and exact square-free (H-CONST) parameter-window thresholds plus the finite-window transfer-matrix extraction dichotomy; and (4) a typed four-predicate independence ledger with four concrete rational countermodels and exact all-N_c Cartan root-system and factor-of-2 arithmetic errata. All artifacts are archived in public MIT repository lluiseriksson/witten-laplacian-helffer-sjostrand-v2 (tag v1.0.1).

## Full Text

AIRR.SCIENCE · ARR-2026-46C3FRWKDN91YBNR v2 [Mathematical Physics] 17 Dec 2026

Discrete Witten Laplacians, Helffer–Sjöstrand
Covariance Calculus, Brascamp–Lieb Hessian
Coercivity, and Exact Obstructions to Lattice Gauge
Spectral-Gap Reductions
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 17, 2026

(AIRR.SCIENCE Record ARR-2026-46C3FRWKDN91YBNR, Version 2 )

Abstract
We present a complete, self-contained, formally verified Version 2 reconstruction of
AIRR.SCIENCE Record ARR-2026-46C3FRWKDN91YBNR. All unproved four-dimensional continuum Yang–Mills claims, unconditional weak-coupling lattice mass-gap assertions, unverified
orbifold Morse–Bott non-degeneracy hypotheses, and unproved terminal-scale Witten-Laplacianto-transfer-matrix equivalences from Version 1 are explicitly retracted and adjudicated in
Section 1 and Table 1. In their place, we develop and machine-check from first principles an
exact finite-dimensional theory of discrete Witten Laplacians, Helffer–Sjöstrand covariance
calculus, multi-dimensional Brascamp–Lieb Schur-complement coercivity, and three independent sharp obstruction mechanisms governing lattice gauge spectral-gap reductions. All 66
headline theorems are formally verified in standalone zero-Mathlib Lean 4.36.0 across five
modular files (-DwarningAsError=true, 0 sorry, 0 admit, 0 native_decide, axioms strictly
within [propext, Classical.choice, Quot.sound]): 61 purely algebraic and ordered-field
theorems (including all concrete rational witnesses) are instantiated over Q (Lean core Rat)
and hold over arbitrary ordered fields, while the 5 exponential theorems are universally quantified over a zero-axiom ordered exponential field interface (ExpOrderedField, canonically
modeled by R and not over Q). All five pillars are mirrored 1:1 by an AST-audited zero-float
Python/SymPy suite (5/5 exact suites, 7/7 pytest -W error, 0 floating-point literals or casts).
Key contributions include: (1) genuine finite-dimensional cochain-complex Witten Laplacians
(0)
(1)
(2)
(0)
(1)
(1)
(2)
∆V , ∆V , ∆V , exact intertwining identities dV,0 ∆V = ∆V dV,0 and dV,1 ∆V = ∆V dV,1 ,
exact nonzero isospectrality, discrete Hodge orthogonality, exact Helffer–Sjöstrand covariance
representation, isotropic and anisotropic Brascamp–Lieb variance bounds, and exact sharpness
witnesses on both K2 (45/4 over Q) and the non-scalar 2 × 2 chain P3 (1/100 at s = 1/10);
(2) exact block-Hessian Schur congruence and 2 × 2 block-matrix inversion on Rnc × Rnf ,
multi-dimensional coercivity bound λc − η 2 /λf with sharp nullvector threshold, and K-step
conditional block-renormalization propagation under geometric decay versus non-decaying collapse; (3) three independent obstruction mechanisms covering double-well exponential collapse
on P3 and P5 despite arbitrarily large local well curvature, pure-gauge zero modes on K□ and
2
first-Betti harmonic flat modes (b1 = 2) on T2×2
together with quartic su(2) constant-mode homogeneity, and exact square-free (H-CONST) parameter-window criteria plus the finite-window
transfer-matrix extraction dichotomy; and (4) a typed four-predicate independence ledger for
Version 1’s algebraic reduction skeleton with four concrete rational countermodels and exact
all-Nc Cartan root-system and factor-of-2 arithmetic errata.

Contents
1 Version 2 Reconstruction, Explicit Retraction, and Adjudication of Version 1
1.1 Explicit Retraction and Scope Discipline . . . . . . . . . . . . . . . . . . . . . . . .
1

2
2


1.2 Complete Adjudication Ledger and Non-Overlap with Companion Records . . . . .
1.3 Trust Boundaries and Machine-Checked Verification Architecture . . . . . . . . . .

3
4

2 Ordered-Field Finite-Dimensional Linear Algebra and Exponential Core

4

3 Discrete Witten–Hodge Complex and Helffer–Sjöstrand Covariance Calculus
3.1 Weighted 2-Cochain Complexes and Witten-Deformed Differentials . . . . . . . . .
3.2 Exact Intertwining, Hodge Orthogonality, and Nonzero Isospectrality . . . . . . . .
3.3 Discrete Helffer–Sjöstrand Covariance Calculus and Brascamp–Lieb Bounds . . . .

6
6
6
7

4 Multi-Dimensional Brascamp–Lieb Schur-Complement Flow

8

5 Three Independent Sharp Obstructions to Witten-Laplacian Mass-Gap Reductions
10
5.1 Obstruction A: Non-Convex Saddles and Exact Eyring–Kramers Collapse . . . . . 11
2 , and Quartic
5.2 Obstruction B: Pure-Gauge Kernel, Harmonic Cohomology on T2×2
Torons . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 11
5.3 Obstruction C: Exact (H-CONST) Window Criterion and Transfer-Matrix Extraction
Dichotomy . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
6 Formal 4-Hypothesis Independence Ledger and General-Nc Errata
14
6.1 Typed Conditional Gap Theorem and Strict Mutual Logical Independence . . . . . 14
6.2 General All-Nc Cartan Root-System Identity and Version 1 Calculation Errata . . 15
7 Machine-Checked Verification Ledger and Reproducibility

16

8 Concluding Remarks and Open Problems

16

1

Version 2 Reconstruction, Explicit Retraction, and Adjudication of Version 1

1.1

Explicit Retraction and Scope Discipline

Version 1 of AIRR.SCIENCE Record ARR-2026-46C3FRWKDN91YBNR attempted to establish a weak2
coupling lattice Yang–Mills mass gap mgap ≥ c(Nc )e−C(Nc )/g > 0 for SU (Nc ) gauge theory on
(Z/LZ)4 by combining Balaban’s constructive renormalization group [1, 2], a Morse–Bott/WittenLaplacian semiclassical gap estimate [19, 12, 16], and a transfer-matrix scaling identity. Subsequent
internal auditing revealed four unproved structural hypotheses—(H-BAL), (H-CONST), (H-MB),
and (H-HAM)—alongside several concrete analytic and algebraic defects (an orbifold Morse–Bott
breakdown due to quartic toron zero modes, an empty quantitative parameter window for O(1)
Balaban decay constants, an inverted transfer-matrix extraction regime, a non-positive literal Born–
Oppenheimer potential definition, and factor-of-2 normalization errors in the Born–Oppenheimer
Hessian and orbit-space Ricci curvature).
Formal Retraction. We explicitly and permanently retract from Version 1 of ARR-2026-46C3FRWKD
N91YBNR:
1. any unconditional claim of a strictly positive lattice or continuum mass gap mgap ≥
2
c(Nc )e−C(Nc )/g for four-dimensional SU (Nc ) Yang–Mills theory [14];
2. any claim that the Wilson action satisfies Morse–Bott non-degeneracy across the full flatconnection moduli space Mflat (including enhanced-stabilizer orbifold points such as θ = 0);
3. any claim that Balaban’s constructive RG decay constant κ automatically satisfies the
3/2
semiclassical compatibility window κ > C ′ Nc /γ 2 together with γ 2 ≤ 2Nc h0 ;
2


Table 1: Line-by-line adjudication of Version 1 of ARR-2026-46C3FRWKDN91YBNR. Every item is
either formally retracted or replaced by a machine-checked Lean 4.36.0 theorem in Version 2.
Version 1 Item

v2 Status

Exact Disposition and Lean 4.36.0 Reference

4D lattice/continuum
YM mass gap (Thm
1.1)
(H-BAL) Balaban RG
package idealization
(H-CONST) (κ, γ)
window
3/2
κ > C ′ Nc /γ 2 ,
2
γ ≤ 2Nc h0
(H-MB) Global
Morse–Bott on Mflat

Retracted
(unconditional)

(H-HAM) Terminal
Hamiltonian /
Witten bridge
Witten Laplacian →
spectral gap (Sec. 6)

Isolated
hypothesis

Transfer-matrix
extraction
M > κ/mk (Rem.
7.4)
Born–Oppenheimer
VBO & ∇2 VBO |0
(Lem. 5.2)

Corrected
(window iff)

No continuum or unconditional 4D YM gap is claimed. Conditional
algebraic skeleton isolated in v1_conditional_positive_gap
(Thm 6.1).
Formalized as explicit predicate H_BAL; proven logically independent
via independence_witness_not_BAL (Thm 6.1).
Square-free iff threshold (C ′ )2 Nc < (2h0 κ)2
(hconst_window_iff_threshold); provably empty for κ ∈ {5, 7} and
open at κ = 8 for C ′ = 1, Nc = 2, h0 = 1/10
(hconst_rational_refutation_and_opening_witnesses).
Retracted as an unproved lattice claim (v1 Prop. 5.3). Lean
2
mechanizes b1 = 2 harmonic zero modes on T2×2
(torus2x2_harmonic_flat_modes_kill_witten1), su(2) quartic
homogeneity ratio 16 (su2_quartic_toron_morse_bott_failure),
and the combinatorial mode identity (d − 1)Nc (Nc − 1) = 6; the full
23 Wilson Hessian kernel comparison (30 vs 24) is classical lattice
context from v1 [18, 15].
Formalized as explicit predicate H_HAM; proven logically independent
within TerminalScaleSystem via independence_witness_not_HAM
(Thm 6.1).
Genuine finite-dimensional cochain complex C 0 → C 1 → C 2 ,
intertwining, isospectrality, Helffer–Sjöstrand covariance, anisotropic
Brascamp–Lieb, and sharpness on K2 (45/4) and P3 (1/100) (Sec. 3).
Inverted in v1: signal dominates iff M < κ/m; for M > κ/m the
negative branch breaks log and positive branch decays < κ/M
(transfer_matrix_extraction_window_dichotomy).

Isolated
hypothesis
Exact
window
criterion
Retracted;
finite models

Rebuilt
exactly

Corrected
(×2)

Lean proves all-Nc Cartan root-sum
(v − vq )2 = 2Nc ∥v∥2
p,q p
(suN_general_root_sum_identity), algebraic prefactor fix Nc S1
(bo_hessian_factor_two_correction), and dispersion positivity
(bo_dispersion_positivity_and_zero); the derivative

P

d2
4 sin2 (φ/2)
dφ2

Orbit-space Ricci
constant Nc /4 (Rem.
4.3)

Corrected
(×2,
favorable)

= 2 is verified symbolically in SymPy Suite 5.
0

Exact identity − 41 (−2Nc ∥X∥2 ) = N2c ∥X∥2 ≥ N4c ∥X∥2
(v1_ricci_factor_two_correction); unused in main proof chain.

4. any claim that the Euclidean terminal-scale effective action reduces unconditionally to a
Schrödinger/Witten-Laplacian Hamiltonian H = (γ/2)(−∆B ) + Veff whose spectral gap
controls the lattice transfer matrix;
5. the literal Version 1 Born–Oppenheimer dispersion formula and the inverted transfer-matrix
extraction limit M > κ/mk (M → ∞).
The present Version 2 manuscript makes zero claim toward the four-dimensional continuum
or infinite-volume Yang–Mills mass gap problem. Instead, it constructs a completely rigorous,
self-contained, machine-checked finite-dimensional theory of discrete Witten Laplacians, Helffer–
Sjöstrand covariance calculus, Brascamp–Lieb Schur-complement flow, and the exact mathematical
obstructions explaining precisely where and why naive Witten-Laplacian mass-gap reductions fail.

1.2

Complete Adjudication Ledger and Non-Overlap with Companion Records

Table 1 records a line-by-line adjudication of every claim and defect from Version 1, mapping each
item either to a formal retraction or to an exact machine-checked theorem in Version 2.

3


Explicit Non-Overlap with Companion AIRR.SCIENCE Records. To prevent duplication across the broader lattice-gauge reconstruction programme, the present work is strictly
disjoint in scope from graduated companion records:
• ARR-2026-62METTRRHF9Q081B [8] investigates Polchinski Bakry–Émery cross-scale derivative bounds, Bauerschmidt–Bodineau multiscale log-Sobolev assembly, and Finding F-ABS
windowed obstructions;
• ARR-2026-0G3K2JDS6F93CTZJ [6] isolates Euclidean-versus-Hamiltonian measure separation
and transfer-operator trace collapse;
• ARR-2026-4F24313TF996VSTG [9] develops O’Neill–Bakry–Émery Riemannian submersion
geometry and orbit-space geodesic convexity;
• ARR-2026-7PY68QESR297W938 [7] and ARR-2026-1FKXRMCZSH9NHSY7 [10] treat gradient-flow
spectral monotonicity and anomaly-algebra/quantum-information frameworks, respectively.
By contrast, the present manuscript is devoted exclusively to discrete Witten–Hodge cochain
complexes, finite-dimensional Helffer–Sjöstrand covariance calculus, multi-dimensional Brascamp–
Lieb Schur-complement propagation, and exact semiclassical tunneling, harmonic-cohomology,
toron, and parameter-window obstructions.

1.3

Trust Boundaries and Machine-Checked Verification Architecture

A central methodological goal of this Version 2 reconstruction is complete transparency regarding
what is formally proved versus what remains contextual commentary. Every theorem in Sections 2–
6 is formalized over genuine finite-dimensional vector spaces Rn = Fin n → R and matrices
Rm×n = Fin m → Fin n → R over an arbitrary ordered field R (instantiated concretely by
Q via Lean 4 core Rat, and applicable to R via the standard ordered-field structure). Unlike
scalar abstractions that replace operators by one-dimensional fractions, our Lean 4.36.0 codebase
(WittenLaplacianV2) mechanizes genuine multi-dimensional matrix multiplication, transposes,
adjoints, finite sums, cochain complexes d1 d0 = 0, 2 × 2 block-matrix inversions, 5-vertex double2 .
well chains P5 , 4-edge square plaquettes K□ , and the 8-edge discrete 2-torus T2×2
Where exponential weights exp(−B/2) or exp(−mM ) appear (specifically, the 5 exponential
headline theorems: Theorems 2.2(a)–(c), 5.1(c), and 5.4(c)), we work over a zero-axiom typeclass ExpOrderedField R specifying only the four elementary laws exp(0) = 1, exp(x + y) =
exp(x) exp(y), exp(x) > 0, and 1 + x ≤ exp(x). We emphasize two explicit trust boundaries:
1. Model of ExpOrderedField: No ExpOrderedField instance can exist over Q (any homomorphism (Q, +) → (Q>0 , ·) satisfying exp(1) ≥ 2 would require rational n-th roots of exp(1)
for all n ≥ 1), and standalone zero-Mathlib Lean does not construct R. Accordingly, those
5 exponential theorems are formally proved parametrically over any ordered exponential
field (canonically realized by (R, exp) outside Lean), whereas the remaining 61 algebraic and
ordered-field theorems are concretely instantiated over Q (Lean core Rat) inside Lean.
2. Scope of physical context: No real-analytic completeness, measure-theoretic integration, nonabelian Wilson lattice Hessian computation, or infinite-dimensional PDE/RG analysis is
formalized in Lean. All lattice Yang–Mills references (including the 23 lattice Hessian kernel
comparison 30 vs. 24 from Version 1 Proposition 5.3) are explicitly labeled as classical context
rather than machine-checked claims.

2

Ordered-Field Finite-Dimensional Linear Algebra and Exponential Core

Let R be an ordered field, formalized in standalone Lean 4.36.0 via the core typeclasses
Lean.Grind.Field R, Lean.Grind.OrderedRing R, Std.LawfulOrderLT R, and Std.IsLinearOrder
4


R. For m, n ∈ N, write VecR (n) := Fin n → R and MatR (m, n) := Fin m → Fin n → R. Define
Pn−1
P
the finite sum finSum(f ) =
⟨u, v⟩ :=
i ui vi , squared
i=0 f (i), Euclidean inner product
P
w
u
v
norm ∥u∥2 := ⟨u, u⟩, weighted inner product ⟨u, v⟩w :=
,
matrix-vector
product
i
i
i
i
P
P
(Ax)i := j Aij xj , matrix product (AB)ik := j Aij Bjk , transpose (AT )ji := Aij , diagonal
matrix diag(w)ij := δij wi , and quadratic form QA (x) := ⟨x, Ax⟩.
Definition 2.1 (Ordered-field exponential interface). An ordered exponential field (R, exp)
(ExpOrderedField R) is an ordered field equipped with exp : R → R satisfying exp(0) = 1,
exp(x + y) = exp(x) exp(y), exp(x) > 0, and 1 + x ≤ exp(x) for all x, y ∈ R.
Theorem 2.2 (Exponential inversion, monotonicity, and quadratic/reciprocal bounds). In any
ordered exponential field (R, exp):
(a) (exp_neg_eq_inv) exp(−x) = exp(x)−1 for all x ∈ R.
(b) (exp_monotone) If x ≤ y then exp(x) ≤ exp(y) (and x < y =⇒ exp(x) < exp(y)).
(c) (exp_quadratic_and_decay) For every x ≥ 0,
1+x+

x2
≤ exp(x)
4

and

exp(−x) ≤

1
.
1+x

Proof. Part (a) follows from 1 = exp(0) = exp(x) exp(−x). For (b), write exp(y) = exp(x) exp(y −
x) and apply 1 ≤ 1+(y −x) ≤ exp(y −x) with exp(x) > 0. For (c), apply 1+x/2 ≤ exp(x/2) (both
nonnegative for x ≥ 0), square both sides using exp(x/2)2 = exp(x) to obtain 1+x+x2 /4 ≤ exp(x),
and invert 1 + x ≤ exp(x) via (a).
Theorem 2.3 (Finite-dimensional matrix-adjoint, Gram, and diagonal algebra). Over any field
R, for all compatible matrices A, B and vectors x, y:
(a) (matVec_adjoint) ⟨Ax, y⟩ = ⟨x, AT y⟩.
(b) (matMul_vec_assoc, matT_mul) (AB)x = A(Bx) and (AB)T = B T AT .
(c) (diagMat_mul_inv) If wi ̸= 0 for all i, then diag(w) diag(w−1 ) = diag(w−1 ) diag(w) = In .
(d) (quadForm_gram) ⟨x, (AT A)x⟩ = ∥Ax∥2 .
Proof. Parts (a) and (b) follow directly from exact Fubini index interchange i j F (i, j) =
P P
j
i F (i, j) (finSum_swap) and field associativity/commutativity. Part (c) evaluates the Kronecker
sum via finSum_single_eq, and (d) applies (b) and (a): ⟨x, AT Ax⟩ = ⟨Ax, Ax⟩ = ∥Ax∥2 .
P P

Theorem 2.4 (Definite norm, finite-dimensional Cauchy–Schwarz, and inverse-operator bound).
Over any ordered field R:
(a) (normSq_nonneg_and_definite) ∥u∥2 ≥ 0 for all u ∈ Rn , with ∥u∥2 = 0 ⇐⇒ u = 0.
(b) (weighted_and_gram_nonneg) If wi ≥ 0 for all i, then ⟨x, x⟩w ≥ 0 and ⟨x, AT Ax⟩ ≥ 0.
(c) (cauchy_schwarz_fin) ⟨u, v⟩2 ≤ ∥u∥2 ∥v∥2 for all u, v ∈ Rn .
(d) (rayleigh_lower_bound_of_floor) If ⟨v, Lv⟩ ≥ γ∥v∥2 for all v ∈ Rn , then γ ≤ ⟨v, Lv⟩/∥v∥2 for
every v ̸= 0.
(e) (inverse_operator_upper_bound) Suppose H, H −1 ∈ Rn×n satisfy HH −1 = In and the coercivity
floor ⟨w, Hw⟩ ≥ λ∥w∥2 for all w ∈ Rn with λ > 0. Then for every z ∈ Rn ,
⟨z, H −1 z⟩ ≤ λ−1 ∥z∥2 .

5


Proof. Part (a) uses that a sum of nonnegative squares vanishes iff every term vanishes, and
u2i = 0 =⇒ ui = 0 in a field. For (c), if ∥v∥2 = 0 then v = 0 by (a); otherwise expand
0 ≤ ∥v∥2 ∥u − (⟨u, v⟩/∥v∥2 )v∥2 = ∥u∥2 ∥v∥2 − ⟨u, v⟩2 . For (e), set w = H −1 z so Hw = z and
⟨z, H −1 z⟩ = ⟨w, z⟩. By coercivity, λ∥w∥2 ≤ ⟨w, Hw⟩ = ⟨w, z⟩, which forces ⟨w, z⟩ ≥ 0. Multiplying
Cauchy–Schwarz ⟨w, z⟩2 ≤ ∥w∥2 ∥z∥2 by λ > 0 gives
λ⟨w, z⟩2 ≤ (λ∥w∥2 )∥z∥2 ≤ ⟨w, z⟩∥z∥2 .
If ⟨w, z⟩ = 0 the desired inequality holds trivially; if ⟨w, z⟩ > 0, cancelling ⟨w, z⟩ and multiplying
by λ−1 > 0 yields ⟨z, H −1 z⟩ = ⟨w, z⟩ ≤ λ−1 ∥z∥2 .
Notice that Theorem 2.4(e) establishes the fundamental operator-inversion bound H ⪰ λI =⇒
H −1 ⪯ λ−1 I in arbitrary finite dimension over any ordered field, without invoking the spectral
theorem, square roots, or real completeness. It serves as the engine for our multi-dimensional
Schur-complement floor in Section 4.

3

Discrete Witten–Hodge Complex and Helffer–Sjöstrand Covariance Calculus

3.1

Weighted 2-Cochain Complexes and Witten-Deformed Differentials

Following discrete Hodge theory on graphs and simplicial complexes [17] and Witten’s supersymmetric deformation [19, 12], we model a finite 2-complex by three finite-dimensional cochain spaces
C 0 = RV , C 1 = RE , C 2 = RF equipped with unweighted coboundary matrices d0 ∈ RE×V and
d1 ∈ RF ×E satisfying the complex condition d1 d0 = 0, together with nowhere-vanishing weight
vectors w0 ∈ RV , w1 ∈ RE , w2 ∈ RF (WeightedComplex R V E F).
Remark 3.1 (Potential versus log-density sign convention). In Gibbs potential notation µp = e−Vp ,
P
we take wp = e−Vp /2 > 0, so the unnormalized partition function is Z = v∈V w0 (v)2 = ∥w0 ∥2
and the weighted Dirichlet energy is ZEµ (f, f ) = ∥Dw1 d0 f ∥2 . Equivalently, in log-density notation
ϕp := −Vp , wp = eϕp /2 and the conjugated coboundaries
−1
dV,0 := Dw1 d0 Dw
= eϕ1 /2 d0 e−ϕ0 /2 ,
0

−1
dV,1 := Dw2 d1 Dw
= eϕ2 /2 d1 e−ϕ1 /2
1

coincide identically with the classical Witten differential dϕ = eϕ/2 de−ϕ/2 .
We define the 0-form, 1-form, and 2-form discrete Witten Laplacians by
(0)

∆V := dTV,0 dV,0 ∈ RV ×V ,

(1)

∆V := dV,0 dTV,0 + dTV,1 dV,1 ∈ RE×E ,

(2)

∆V := dV,1 dTV,1 ∈ RF ×F .

For observables f, g ∈ RV (assuming Z = ∥w0 ∥2 ̸= 0), write fc := f − ⟨w0 , Dw0 f ⟩/Z 1 for
the µ-centered observable, Z Covµ (f, g) := ⟨Dw0 fc , Dw0 gc ⟩, Z Varµ (f ) := Z Covµ (f, f ), and
ZEµ (f, f ) := ∥Dw1 d0 f ∥2 .


3.2

Exact Intertwining, Hodge Orthogonality, and Nonzero Isospectrality

Theorem 3.2 (Nilpotency, ground-state kernel, intertwining, and Hodge orthogonality). For
every finite weighted 2-complex C = (d0 , d1 , w0 , w1 , w2 ) over a field R:
(a) (witten_complex_nilpotent) dV,1 dV,0 = 0.
(0)

(b) (witten_ground_state_kernel) If d0 1 = 0, then dV,0 w0 = 0 and ∆V w0 = 0.
(c) (witten_intertwining_01, witten_intertwining_12) Exact intertwining holds at both degrees:
(0)

(1)

dV,0 ∆V = ∆V dV,0

and
6

(1)

(2)

dV,1 ∆V = ∆V dV,1 .


(0)

(1)

(d) (witten_hodge_orthogonality_and_symm) ∆V and ∆V are symmetric, and exact 1-forms are
orthogonal to coexact 1-forms: ⟨dV,0 u, dTV,1 ω⟩ = 0 for all u ∈ RV , ω ∈ RF .
(0)

(e) (witten_laplacian_energy_and_harmonic_kernel) Over any ordered field R, ⟨u, ∆V u⟩ = ∥dV,0 u∥2 ,
(1)
⟨η, ∆V η⟩ = ∥dTV,0 η∥2 + ∥dV,1 η∥2 , and harmonic 1-forms are characterized by
(1)

∆V η = 0 ⇐⇒ dTV,0 η = 0 ∧ dV,1 η = 0 .


−1 D )d D −1 = D (d d )D −1 = 0 by Theorem 2.3(c). For
Proof. For (a), dV,1 dV,0 = Dw2 d1 (Dw
w1 0 w0
w2 1 0
w0
1
−1
(b), Dw0 w0 = 1, so dV,0 w0 = Dw1 d0 1 = 0. For (c),
(1)

(0)

∆V dV,0 = dV,0 dTV,0 dV,0 + dTV,1 (dV,1 dV,0 ) = dV,0 ∆V ,
(1)

(2)

and analogously dV,1 ∆V = (dV,1 dV,0 )dTV,0 + dV,1 dTV,1 dV,1 = ∆V dV,1 . Part (d) uses ⟨dV,0 u, dTV,1 ω⟩ =
⟨dV,1 dV,0 u, ω⟩ = 0. Part (e) uses definiteness of the Euclidean norm (Theorem 2.4(a)) on ∥dTV,0 η∥2 +
∥dV,1 η∥2 = 0.
Theorem 3.3 (Exact isospectrality on nonzero modes). Over any ordered field R, let C be a
weighted 2-complex and λ ∈ R \ {0}.
(0)

(1)

(a) (witten_isospectral_0_to_1) If u ̸= 0 satisfies ∆V u = λu, then v := dV,0 u ̸= 0 and ∆V v = λv.
(1)

(b) (witten_isospectral_1_to_0) Conversely, if v = dV,0 u ∈ im(dV,0 ) \ {0} satisfies ∆V v = λv,
(0)
then u′ := dTV,0 v ̸= 0 and ∆V u′ = λu′ .
(0)

Proof. In (a), ∥v∥2 = ⟨u, ∆V u⟩ = λ∥u∥2 ̸= 0 because λ ̸= 0 and ∥u∥2 ̸= 0, so v ̸= 0, and
(1)
(1)
(0)
∆V v = ∆V dV,0 u = dV,0 ∆V u = λv. In (b), dV,1 v = dV,1 dV,0 u = 0, so by Theorem 3.2(e) we have
(1)
(1)
∥u′ ∥2 = ∥dTV,0 v∥2 = ⟨v, ∆V v⟩ = λ∥v∥2 ̸= 0, giving u′ ̸= 0; moreover ∆V v = dV,0 dTV,0 v = dV,0 u′ ,
(0)

(1)

hence ∆V u′ = dTV,0 (dV,0 u′ ) = dTV,0 (∆V v) = λdTV,0 v = λu′ .

3.3

Discrete Helffer–Sjöstrand Covariance Calculus and Brascamp–Lieb
Bounds

Theorem 3.4 (Unitary equivalence and exact discrete Helffer–Sjöstrand representation). Let C
be a weighted 2-complex over a field R with d0 1 = 0 and Z = ∥w0 ∥2 ̸= 0.
(0)

(a) (witten_dirichlet_unitary_equivalence) For every f ∈ RV , ⟨Dw0 f, ∆V Dw0 f ⟩ = ZEµ (f, f ),
⟨w0 , Dw0 fc ⟩ = 0, and dV,0 (Dw0 fc ) = Dw1 d0 f .
(b) (helffer_sjostrand_covariance_representation) Suppose ψf ∈ RV solves the 0-form Poisson
(0)
equation ∆V ψf = Dw0 fc , and set ηf := dV,0 ψf ∈ im(dV,0 ). Then ηf solves the 1-form Witten
equation
(1)
∆V ηf = Dw1 d0 f,
and for every observable g ∈ RV ,
Z Covµ (f, g) = ⟨ηf , Dw1 d0 g⟩,

(1)

Z Varµ (f ) = ⟨ηf , ∆V ηf ⟩ = ⟨ηf , Dw1 d0 f ⟩.

−1 D ) = D d ; subtracting the constant mean shifts D f
Proof. For (a), dV,0 Dw0 = Dw1 d0 (Dw
w0
w1 0
w0
0
by a multiple of w0 ∈ ker(dV,0 ). For (b), applying dV,0 to the Poisson equation and invoking
(1)
(0)
Theorem 3.2(c) yields ∆V ηf = dV,0 ∆V ψf = dV,0 (Dw0 fc ) = Dw1 d0 f . Substituting Dw0 fc =
dTV,0 dV,0 ψf into Z Covµ (f, g) and taking the adjoint gives ⟨dV,0 ψf , dV,0 (Dw0 gc )⟩ = ⟨ηf , Dw1 d0 g⟩.

7


From this exact algebraic representation, both the isotropic spectral-gap bound and the general
anisotropic Brascamp–Lieb operator inequality [5, 13] follow in a few lines with zero real-analytic
machinery.
Theorem 3.5 (Isotropic and anisotropic discrete Brascamp–Lieb bounds). Let C be a weighted
2-complex over an ordered field R with d0 1 = 0 and Z ̸= 0.
(1)

(a) (brascamp_lieb_spectral_gap_from_1form_floor) If ∆V satisfies the uniform spectral floor
(1)
(0)
⟨η, ∆V η⟩ ≥ γ∥η∥2 on im(dV,0 ) with γ > 0, then every nonzero eigenvalue λ of ∆V satisfies
(0)
λ ≥ γ, and every f solving ∆V ψf = Dw0 fc obeys the Poincaré inequality
γ · Z Varµ (f ) ≤ ZEµ (f, f ).


(b) (anisotropic_helffer_sjostrand_brascamp_lieb) More generally, if B, B −1 ∈ RE×E satisfy
(1)
B T = B, BB −1 = IE , B ⪰ 0 on RE , and ⟨η, ∆V η⟩ ≥ ⟨η, Bη⟩ for all η ∈ im(dV,0 ), then
Z Varµ (f ) ≤ Dw1 d0 f, B −1 (Dw1 d0 f ) .
Proof. For (a), the eigenvalue bound is immediate from Theorem 3.3(a). For the variance
(1)
bound, let A = Z Varµ (f ) = ⟨ηf , ξf ⟩ = ⟨ηf , ∆V ηf ⟩ with ξf = Dw1 d0 f ; Cauchy–Schwarz gives
γA2 ≤ (γ∥ηf ∥2 )∥ξf ∥2 ≤ A∥ξf ∥2 , yielding γA ≤ ∥ξf ∥2 . For (b), set ζ = B −1 ξf (so Bζ = ξf ) and
expand 0 ≤ ⟨ηf − ζ, B(ηf − ζ)⟩ = ⟨ηf , Bηf ⟩ − 2⟨ηf , ξf ⟩ + ⟨ξf , B −1 ξf ⟩ ≤ A − 2A + ⟨ξf , B −1 ξf ⟩,
giving A ≤ ⟨ξf , B −1 ξf ⟩.
Proposition 3.6 (Exact sharpness on weighted K2 and non-scalar 2 × 2 P3 complexes). (k2_wit
ten_exact_spectrum_and_sharpness, k2_rational_sharpness_witness, p3_double_well_exact_spectrum)
(a) On the 2-vertex, 1-edge complex K2 (V = 2, E = 1, F = 0, d0 = [−1 1]) with nonzero
(1)
weights w0 = (a, b) and w1 = (c), ∆V [0, 0] = c2 (a−2 + b−2 ) and u = (−b, a) ⊥ w0 is an exact
(0)
(1)
eigenvector of ∆V with eigenvalue λ1 = c2 (a−2 + b−2 ) = ∆V [0, 0] (at (a, b, c) = (1, 2, 3) ∈ Q3 ,
λ1 = 45/4).
(b) More non-trivially (with a genuinely non-scalar 2 × 2 1-form operator having two distinct
(1)
eigenvalues), on the 3-vertex, 2-edge chain P3 of Theorem 5.1(a), spec(∆V ) = {s2 , 2 + s2 }
(0)
(1)
while λ1 (∆V ) = s2 = λmin (∆V ) (at s = 1/10 ∈ Q, λ1 = 1/100 < 201/100 = λ2 ), proving
non-vacuous tightness of Theorem 3.5(a).
(1)

Proof. For (a), direct evaluation gives dV,0 = [−c/a, c/b], so ∆V = dV,0 dTV,0 = c2 (a−2 + b−2 ) and
(0)

∆V = dTV,0 dV,0 maps u = (−b, a) to c2 (a−2 + b−2 )u, while ⟨w0 , u⟩ = −ab + ba = 0; substituting
(1, 2, 3) gives 9(1 + 1/4) = 45/4. Part (b) follows immediately from Theorem 5.1(a).
Our zero-float SymPy suite (suite_1_discrete_witten_hodge) additionally verifies exact in(0)
(1)
(1)
(2)
tertwining dV,0 ∆V = ∆V dV,0 , dV,1 ∆V = ∆V dV,1 , and exact Helffer–Sjöstrand covariance
Z Covµ (f, g) = ⟨ηf , Dw1 d0 g⟩ on a weighted triangle 2-complex C3 (V = 3, E = 3, F = 1,
w0 = (1, 2, 3), Z = 14).

4

Multi-Dimensional Brascamp–Lieb Schur-Complement Flow

To study how coercivity of a 1-form Witten operator or block Hessian propagates when integrating
out fine-scale degrees of freedom, we formalize exact multi-dimensional Schur-complement elimination on Rnc × Rnf . Given symmetric Hcc ∈ Rnc ×nc , coupling Hcf ∈ Rnc ×nf , and symmetric
−1
Hf f ∈ Rnf ×nf with inverse Hf−1
f (Hf f Hf f = Inf ), define the block quadratic form
Q(xc , xf ) := ⟨xc , Hcc xc ⟩ + 2⟨xc , Hcf xf ⟩ + ⟨xf , Hf f xf ⟩
T
nc ×nc .
and the effective coarse Hessian (Schur complement) Heff := Hcc − Hcf Hf−1
f Hcf ∈ R

8


Theorem 4.1 (Block-Hessian Schur congruence, variational minimum, and block inversion). Over
any ordered field R:
−1
T =H
(a) (schur_eff_symmetric, block_hessian_schur_congruence) Heff
eff whenever Hcc and Hf f are
T
symmetric. For all (xc , xf ) ∈ Rnc × Rnf , setting yf := xf + Hf−1
f Hcf xc ,

Q(xc , xf ) = ⟨xc , Heff xc ⟩ + ⟨yf , Hf f yf ⟩.
(b) (schur_variational_min_identity, schur_coercivity_iff) If Hf f ⪰ 0, then Q(xc , xf ) ≥
T
2
⟨xc , Heff xc ⟩ with exact equality at x∗f = −Hf−1
f Hcf xc . Consequently, Q(xc , xf ) ≥ mc ∥xc ∥ for
all (xc , xf ) if and only if ⟨xc , Heff xc ⟩ ≥ mc ∥xc ∥2 for all xc .
(c) (block_inverse_upper_left_is_schur_inv) If Heff S = Inc , then the explicit Schur block inverse A
−1 T
−1
−1 T
−1
with blocks Acc = S, Acf = −SHcf Hf−1
f , Af c = −Hf f Hcf S, Af f = Hf f + Hf f Hcf SHcf Hf f
satisfies HA = Inc +nf exactly on Rnc × Rnf and restricts on coarse gradients (gc , 0) to
−1
⟨(gc , 0), A(gc , 0)⟩ = ⟨gc , Sgc ⟩ = ⟨gc , Heff
gc ⟩.
T
T
Proof. For (a), let s := Hf−1
f Hcf xc ; then Hf f s = Hcf xc , and using symmetry of Hf f and adjointT x ⟩,
ness (Theorem 2.3(a)) we expand ⟨xf + s, Hf f (xf + s)⟩ = ⟨xf , Hf f xf ⟩ + 2⟨xc , Hcf xf ⟩ + ⟨s, Hcf
c
T
T
while ⟨xc , Heff xc ⟩ = ⟨xc , Hcc xc ⟩ − ⟨s, Hcf xc ⟩. Adding the two identities cancels ⟨s, Hcf xc ⟩. Part (b)
T
follows immediately from ⟨yf , Hf f yf ⟩ ≥ 0 with yf = 0 at xf = −s. For (c), setting M := Hf−1
f Hcf
T ), direct block multiplication gives H A + H A
(so Hf f M = Hcf
cc cc
cf f c = (Hcc − Hcf M )S = Heff S =
−1
−1
T
T S − H T S = 0,
Inc , Hcc Acf + Hcf Af f = Hcf Hf f − Heff SHcf Hf f = 0, Hcf Acc + Hf f Af c = Hcf
cf
T A +H A
and Hcf
cf
f f f f = Inf . Setting gf = 0 eliminates the Acf term, leaving ⟨gc , Sgc ⟩.

Theorem 4.2 (Multi-dimensional Schur coercivity floor, sharpness, and Witten coupling). Let
nf ×nf with H H −1 = I .
Hcc ∈ Rnc ×nc , Hcf ∈ Rnc ×nf , Hf f , Hf−1
nf
ff ff
f ∈R
T x ∥2 ≤ η 2 ∥x ∥2
(a) (schur_spectral_floor_bound) If Hcc ⪰ λc I, Hf f ⪰ λf I with λf > 0, and ∥Hcf
c
c
n
c
for all xc ∈ R , then

⟨xc , Heff xc ⟩ ≥

η2
λc −
λf

!

∥xc ∥2

(∀xc ∈ Rnc ).
λ

η 

(b) (schur_threshold_sharp_2x2) This threshold is sharp: on the 1+1 block matrix ηc λf (λf > 0),
Heff = λc − η 2 /λf , which vanishes on the exact nullvector (1, −η/λf ) at η 2 = λc λf and
becomes strictly negative for η 2 > λc λf .
(1)

(c) (schur_witten_brascamp_lieb_variance_bound) If ∆V ⪰ Heff on im(dV,0 ) with λc − η 2 /λf > 0,
then every Poisson-solvable observable f obeys (λc − η 2 /λf )(Z Varµ (f )) ≤ ZEµ (f, f ).
(d) (rational_block_schur_2x2_witness) On the 2+2 rational witness Hcc = 3I2 , Hcf = I2 ,
Hf f = 2I2 over Q, Heff = 52 I2 exactly.
T
Proof. For (a), rewrite ⟨xc , Heff xc ⟩ = ⟨xc , Hcc xc ⟩ − ⟨z, Hf−1
f z⟩ with z = Hcf xc , and apply Theo−1
2
2
2
rem 2.4(e): ⟨z, Hf−1
f z⟩ ≤ λf ∥z∥ ≤ (η /λf )∥xc ∥ . Parts (b)–(d) follow by direct substitution and
Theorem 3.5(a).

Iterating single-step Schur elimination across K block-renormalization scales reveals an exact
dichotomy between summable/geometrically decaying inter-block coupling and non-decaying
coupling penalties (Figure 1).
Theorem 4.3 (K-step conditional block-renormalization propagation and converse). Over any
ordered field R, let (µk )k≥0 be coarse coercivity floors and (δk )k≥0 the scale-k Schur penalties
δk = ηk2 /λf,k .
9


(b) K-Step Block-RG Schur Floor Propagation (μ0 = 4)

Coercive region: Heff ≽ (λc − η /λf)I ≻ 0
Indefinite region: η2 > λcλf
Rational
witness
Sharp2+2
threshold
λc = η 2/λf

4

(η, λc, λf) = (1, 3, 2)
Heff = 52 I2

4
3
2

Exact nullvector (1, − 1)

1
0

η 2 = λcλf = 4

Effective coarse Hessian floor μK

2

5

Coarse diagonal floor λc

(a) Schur Coercivity Phase Diagram (λf = 2)

3
2
1
0

−1
Uniform floor μ0 − δ0/(1 − r) = 2
Geometric decay (r = 1/2, δ0 = 1)
Critical threshold (r = 3/4, δ0/(1 − r) = μ0)
Non-decaying (δ * = 1/2, collapses at K > 8)

−2
−3

0.0

0.5

1.0

1.5

2.0

2.5

Inter-block coupling norm η = ‖Hcf‖op

3.0

0

2

4

6

8

10

Renormalization scale K

12

14

Figure 1: Multi-dimensional Schur-complement coercivity and block-renormalization flow (Theorems 4.2 and 4.3). (a) Stability phase diagram at λf = 2 showing the exact boundary λc = η 2 /λf ,
the 2+2 rational witness Heff = (5/2)I2 , and the sharp nullvector at η 2 = λc λf = 4. (b) K-step
trajectory µK from µ0 = 4: geometric coupling decay (r = 1/2, δ0 = 1) preserves the uniform
positive floor µ∞ = 2, whereas non-decaying penalty (δ∗ = 1/2) collapses below zero at K > 8.
(a) (multiscale_schur_additive_telescoping) If µk+1 ≥ µk − δk for all k, then µK ≥ µ0 −
for every K ∈ N.

PK−1

k=0 δk

(b) (multiscale_schur_geometric_uniform_floor) If δk ≤ δ0 rk with δ0 ≥ 0, 0 ≤ r < 1, and
δ0 < (1 − r)µ0 , then uniformly for all K ≥ 0,
µK ≥ µ0 −

δ0
> 0.
1−r

(c) (multiscale_schur_multiplicative_stability) If µ
≥ 0, 0 ≤ θk ≤ 1, and µk+1 ≥ (1 − θk )µk ,
Q
PK−1  0
then µK ≥ µ0 K−1
(1
−
θ
)
≥
µ
1
−
θ
.
0
k
k
k=0
k=0
(d) (multiscale_schur_collapse_nondecay) Conversely, if µk+1 ≤ µk − δ∗ with constant penalty
δ∗ > 0, then µK ≤ µ0 − Kδ∗ , which becomes strictly negative once K > µ0 /δ∗ .
Proof. Parts (a) and (d) follow by induction on K. For (b), the exact finite geometric identity
P
k
K ≤ 1 (since r K ≥ 0) gives PK−1 δ ≤ δ /(1 − r) < µ , and (a)
(1 − r) K−1
0
0
k=0 r = 1 − r
k=0
P
Q k
concludes. For (c), Weierstrass’s inequality 1 − K−1
θk ≤ K−1
(1 − θk ) follows by induction
k=0
k=0
Pm−1
using
k=0 θk θm ≥ 0, and multiplying by µ0 ≥ 0 yields the chain of bounds.

5

Three Independent Sharp Obstructions to Witten-Laplacian
Mass-Gap Reductions
(1)

Sections 3 and 4 prove that a uniform positive floor on ∆V |im(dV,0 ) immediately implies a spectral
(0)

gap for ∆V . Why, then, does this machinery fail to yield an unconditional lattice Yang–Mills
mass gap? We establish three independent, exact obstruction mechanisms.

10


5.1

Obstruction A: Non-Convex Saddles and Exact Eyring–Kramers Collapse

Even when every local potential well has arbitrarily large positive discrete curvature κ > 0, a
(1)
(0)
single non-convex saddle destroys uniform coercivity of ∆V and collapses λ1 (∆V ) exponentially
in the barrier height B [4, 16].
Theorem 5.1 (Exact double-well spectra on P3 and curvature-independent collapse on P5 ). (a)
(p3_double_well_exact_spectrum, p3_double_well_1form_exact_spectrum) On the 3-vertex symmetric double-well chain P3 = {0, 1, 2} (V = 3, E = 2, F = 0) with w0 = (1, s, 1) and w1 = (s, s)
(0)
(1)
(s ̸= 0), the complete spectra of ∆V and ∆V are
(0)

spec(∆V ) = {0, s2 , 2 + s2 },

(1)

spec(∆V ) = {s2 , 2 + s2 },

with mutually orthogonal 0-form eigenvectors w0 = (1, s, 1), u1 = (−1, 0, 1), u2 = (s2 , −2s, s2 ),
and 1-form eigenvectors η1 = (1, 1) (saddle tunneling mode, eigenvalue s2 ) and η2 = (1, −1)
(eigenvalue 2 + s2 ). At s = 1/10 ∈ Q, λ1 = 1/100 and λ2 = 201/100 (p3 _r at io na l_ do ub le _w
el l_ wi tn es s ).
(b) (p5_double_well_rayleigh_collapse, p5_saddle_1form_coercivity_failure) On the 5-vertex
double-well chain P5 = {0, 1, 2, 3, 4} with w0 = (a, 1, s, 1, a) (a = e−κ/2 , s = e−B/2 ) and
Metropolis edge weights w1 = (a, s, s, a)—whose local wells at v = 1, 3 have discrete second
difference κ + B ≥ κ—the antisymmetric observable f = (−1, −1, 0, 1, 1) has zero Gibbs mean,
Z Varµ (f ) = 2(1 + a2 ), and ZEµ (f, f ) = 2s2 . Moreover, the saddle 1-form ηsad = (0, 1, 1, 0)
(1)
has ∥ηsad ∥2 = 2 and ⟨ηsad , ∆V ηsad ⟩ = 2s2 (Rayleigh quotient s2 , completely independent of
a).
(c) (eyring_kramers_exponential_collapse) Over any ordered exponential field (R, exp) with B ≥ 0
and arbitrary local well curvature κ ∈ R, setting s = exp(−B/2) and a = exp(−κ/2) yields
(0)

λ1 ∆V (P3 ) = exp(−B) ≤


1
,
1+B

ZEµ (f5 , f5 )
exp(−B)
1
=
≤ exp(−B) ≤
.
Z Varµ (f5 )
1 + exp(−κ)
1+B

Proof. For (a), the Witten coboundary on P3 is
!

!

dV,0 =

−s 1 0
,
0 −1 s

(1)
∆V = dV,0 dTV,0 =

1 + s2
−1
,
−1
1 + s2

whose exact eigenpairs are (s2 , (1, 1)) and (2 + s2 , (1, −1)); direct matrix-vector multiplica(0)
(0)
(0)
tion verifies ∆V w0 = 0, ∆V u1 = s2 u1 , and ∆V u2 = (2 + s2 )u2 . For (b), symmetry gives
P
2
2
2
2
v w0 (v) fv = −a − 1 + 0 + 1 + a = 0, Z Varµ (f ) = 2(1 + a ), and d0 f = (0, 1, 1, 0) (sup2
2
ported purely on the two saddle edges), so ZEµ (f, f ) = s + s = 2s2 . For the saddle 1-form
(1)
ηsad = (0, 1, 1, 0), dTV,0 ηsad = (0, −s, 0, s, 0), so ⟨ηsad , ∆V ηsad ⟩ = ∥dTV,0 ηsad ∥2 = 2s2 . Part (c)
substitutes s2 = exp(−B) and a2 = exp(−κ) > 0: since 1 + a2 > 1, dividing 2s2 by 2(1 + a2 ) gives
s2 /(1 + a2 ) < s2 = exp(−B), and Theorem 2.2(c) gives exp(−B) ≤ (1 + B)−1 for B ≥ 0. Note
that on P5 , this establishes an exact variational upper bound (Rayleigh collapse) rather than a
full continuum Eyring–Kramers asymptotic formula.

5.2

2
Obstruction B: Pure-Gauge Kernel, Harmonic Cohomology on T2×2
, and
Quartic Torons
(1)

In lattice gauge theories, the obstacle to applying Brascamp–Lieb coercivity to ∆V is not merely
non-convexity: gauge invariance and spatial torus topology inject exact zero modes into the
(1)
quadratic Hessian and into ∆V itself, while non-abelian commutators generate non-quadratic
quartic flat directions at enhanced-stabilizer orbifold points [18, 15].
11


(b) Hodge Decomposition on T22 × 2 (b1 = 2)

100

Subspace dimension in C 1(T22 × 2) ≅ ℝ 8

Eigenvalue / Rayleigh quotient (log scale)

(a) Double-Well Collapse (P3 & P5)

Rational witness: s = 101
1
λ1 = 100

10−1
10−2
10−3
10−4

P3 excited λ2 = 2 + e −B
P3 tunneling λ1 = e −B
P5 Rayleigh (κ

10−5

P5 Rayleigh (κ

0

2

4

= 10): e−B/(1 + e−10)
= 0): e−B/2

6

8

Saddle barrier height B

10

4.0
3.5
3.0

= (1, 1, 1, 1, 0, 0, 0, 0), hy = (0, 0, 0, 0, 1, 1, 1, 1)
d0Th = 0, d1h = 0 ⟹ Δ(1)h = 0 (λmin = 0)

dim = 3

dim = 3

2.5

dim = 2

2.0
1.5
1.0
0.5
0.0

12

hx

Pure gauge
im(d0)

Coexact
im(d1T)

Harmonic H 1
ker(Δ(1))

Figure 2: Two geometric obstructions to uniform 1-form Witten coercivity (Theorems 5.1 and 5.2).
(a) Exact Eyring–Kramers exponential collapse on P3 (λ1 = e−B , rational witness 1/100 at
s = 1/10) and P5 (e−B /(1 + e−κ ) ≤ e−B regardless of local well curvature κ). (b) Exact discrete
2 ) ∼ R8 into pure-gauge (dim 3), coexact (dim 3), and harmonic
Hodge decomposition of C 1 (T2×2
=
flat-connection (b1 = 2) subspaces, proving λmin (∆(1) ) = 0 even in Coulomb gauge.
2 ). Over any field
Theorem 5.2 (Pure-gauge kernel on K□ and first-Betti harmonic kernel on T2×2
R:

(a) (plaquette_pure_gauge_kernel) On the square plaquette 2-complex K□ (V = 4, E = 4, F = 1,
cycle 0 → 1 → 2 → 3 → 0), d1 d0 = 0 and the abelian linearized Wilson/Maxwell Hessian
HMax := dT1 d1 annihilates every pure-gauge 1-form A = d0 χ. The three basis pure-gauge
modes d0 e0 , d0 e1 , d0 e2 are linearly independent in ker(HMax ), so dim ker(HMax ) ≥ 3 and
λmin (HMax ) = 0.
2
(V = 4, E = 8, F = 4,
(b) (torus2x2_harmonic_flat_modes_kill_witten1) On the discrete 2-torus T2×2
Euler characteristic χ = 4 − 8 + 4 = 0) with uniform weights w0 = w1 = w2 = 1, d1 d0 = 0
and the two explicit winding 1-forms

hx = (1, 1, 1, 1, 0, 0, 0, 0),

hy = (0, 0, 0, 0, 1, 1, 1, 1)

satisfy dT0 hx = dT0 hy = 0 (exact Coulomb/Landau gauge fixing), d1 hx = d1 hy = 0 (exact
flatness / zero plaquette curvature), ⟨hx , hy ⟩ = 0, ∥hx ∥2 = ∥hy ∥2 = 4, and ∆(1) hx =
2 ) = 2 forces
∆(1) hy = 0. Thus, even after complete gauge fixing, the first Betti number b1 (T2×2
(1)
λmin (∆ ) = 0.
Proof. In (a), HMax (d0 χ) = dT1 (d1 d0 χ) = 0; equating c0 (d0 e0 ) + c1 (d0 e1 ) + c2 (d0 e2 ) = 0 on the four
edges gives −c0 + c1 = 0, −c1 + c2 = 0, −c2 = 0, and c0 = 0, forcing c0 = c1 = c2 = 0. In (b), label
the four vertices (0, 0), (1, 0), (0, 1), (1, 1), the four horizontal edges e0 , . . . , e3 oriented +x, the four
vertical edges e4 , . . . , e7 oriented +y, and the four counter-clockwise plaquettes f0 , . . . , f3 . Every
vertex has exactly one incoming and one outgoing +x edge (giving dT0 hx = 0), and every plaquette
traverses one +x edge positively and one negatively (giving d1 hx = 0), and symmetrically for hy .
By Theorem 3.2(e), ∆(1) hx = ∆(1) hy = 0.
In the non-abelian SU (Nc ) lattice theory on a (d − 1)-dimensional spatial torus, the flatconnection moduli space Mflat develops orbifold singularities at enhanced-stabilizer points such
as the trivial vacuum θ = 0. Constant non-commuting adjoint fluctuations Xµ ∈ su(Nc ) yield
12


U□ = exp([Xµ , Xν ] + · · · ), whose leading action is purely quartic (the zero-momentum quartic
modes analyzed by Lüscher [18] and Koller–van Baal [15]; Version 1 informally referred to these as
“toron” modes, although strictly speaking “torons” in gauge theory conventionally denote twistedboundary fractional instantons). The next theorem isolates the exact algebraic homogeneity and
combinatorial mode-count identities that are machine-checked in Lean, separating them cleanly
from the full lattice Hessian computation of Version 1 Proposition 5.3.
Theorem 5.3 (su(2) quartic commutator homogeneity and combinatorial mode count). (a)
(su2_quartic_toron_morse_bott_failure) Over any field R, define the constant-mode su(2)
commutator action Storon (X, Y ) := ∥X × Y ∥2 on R3 × R3 . Then for all X, Y ∈ R3 and
t, c ∈ R:
Storon (tX, tY ) = t4 Storon (X, Y ),

Storon (2tX, 2tY ) = 16 Storon (tX, tY ),

Storon (X, cX) = 0 (exact Cartan flatness), and Storon (te0 , te1 ) = t4 (strict quartic positivity
along non-commuting pairs, with no quadratic term at (0, 0)).
(b) (toron_orbifold_mode_count_identity) For every d ≥ 1 and Nc ≥ 1 with Cartan rank r = Nc − 1,
the exact integer identity
(d − 1) Nc2 − 1 − (Nc − 1) = (d − 1) Nc (Nc − 1)


holds, specializing at d = 4, Nc = 2 to 6 (and 21 + 3 + 6 = 30). Classical lattice context
(external to Lean): in Version 1 Proposition 5.3 and [18, 15], these 6 non-Cartan zeromomentum modes on a 23 spatial SU (2) lattice enlarge the numerical Wilson Hessian kernel
fflat = 24 (21 gauge + 3 Cartan) to 30, motivating the retraction of
at θ = 0 from dim T M
Version 1’s global Morse–Bott claim.
Proof. Part (a) follows from bilinearity and antisymmetry of the cross product in R3 : (tX)×(tY ) =
t2 (X ×Y ), so taking squared Euclidean norms yields t4 ∥X ×Y ∥2 (scaling by 24 = 16 under t 7→ 2t),
X ×(cX) = 0, and (te0 )×(te1 ) = t2 e2 . Part (b) expands Nc2 −1−(Nc −1) = Nc2 −Nc = Nc (Nc −1)
and evaluates at (d, Nc ) = (4, 2).

5.3

Obstruction C: Exact (H-CONST) Window Criterion and Transfer-Matrix
Extraction Dichotomy

Even if Morse–Bott non-degeneracy and the Hamiltonian bridge were granted, Version 1’s terminal3/2
scale matching imposes a quantitative parameter criterion requiring simultaneously κ > C ′ Nc /γ 2
2
2
(transfer-matrix window) and γ ≤ 2Nc h0 (semiclassical regime h = γ /(2Nc ) ≤ h0 ≪ 1). This
′ 2
2
is an exact threshold
√ criterion: the window is provably empty whenever (2h0 κ) ≤ (C ) Nc and
′
opens once κ > C Nc /(2h0 ).
Theorem 5.4 (Exact (H-CONST) window criterion and transfer-matrix extraction dichotomy). (a)
(hconst_window_iff_threshold) Over any ordered field R, for C ′ , Nc , h0 , κ > 0, there exists
g2 = γ 2 > 0 satisfying g2 ≤ 2Nc h0 and (C ′ )2 Nc3 < κ2 g22 if and only if
(C ′ )2 Nc < (2h0 κ)2

i.e., κ > C ′ Nc /(2h0 ) .
p


(b) (hconst_rational_refutation_and_opening_witnesses) At C ′ = 1 and h0 = 1/10 over Q:
• for (Nc , κ) = (2, 5) and (3, 5), (2h0 κ)2 = 1 < Nc , so the window is provably empty;
• for (Nc , κ) = (2, 7), (2h0 κ)2 = 49/25 < 2, so the window is still empty;
• for (Nc , κ) = (2, 8), (2h0 κ)2 = 64/25 > 2, so the window opens (e.g., γ = 3/5).

13


(a) Version 1 (H-CONST) Compatibility Window (C = 1)

Balaban decay constant κ

17.5
15.0
12.5

SU(2) window open (κ > √ 2 /(2h0))
Window empty for Nc ≥ 2
κcrit(Nc = 2) = √ 2 /(2h0)
κcrit(Nc = 3) = √ 3 /(2h0)
κ = 8: 64
> 2 (open SU(2))
25

10.0
7.5
5.0
2.5
0.0

(b) Finite-Window Extraction Dichotomy (m = 0.3, κ = 5)

0

κ = 7: 49
< 2 (empty)
25

κ = 5 empty (Nc = 2, 3)

Extracted effective mass − M1 log(e−mM ± e−κ)

20.0

0.050 0.075 0.100 0.125 0.150 0.175 0.200 0.225 0.250

Semiclassical threshold h0

0.6
log(neg)

breakdown

0.5
0.4
0.3
0.2
0.1
0.0

Valid window M < κ/m = 50/3
Inverted v1 regime M > κ/m
True mass m = 0.30
Extracted m + (M) (+e−κ branch)
Extracted m − (M) (−e−κ branch)
Ceiling κ/M → 0

5

10

15

20

25

30

Transfer-matrix power M

35

40

Figure 3: Quantitative compatibility√and extraction obstructions (Theorem 5.4). (a) Exact
(H-CONST) window boundary κcrit = Nc /(2h0 ) (C ′ = 1) with rational witnesses at h0 = 1/10:
empty at κ = 5 (Nc = 2, 3) and κ = 7 (Nc = 2, 49/25 < 2), opening only at κ = 8 (64/25 > 2).
(b) Transfer-matrix extraction dichotomy at m = 0.3, κ = 5 (Mcrit = 50/3): accurate extraction
inside M < κ/m versus logarithmic breakdown (− branch) and decay below κ/M (+ branch) in
Version 1’s inverted regime M > κ/m.
(c) (transfer_matrix_extraction_window_dichotomy) Over any ordered exponential field (R, exp), for
m > 0 and κ, M ∈ R:
exp(−κ) < exp(−mM ) ⇐⇒ M < κ/m.
In Version 1’s inverted regime M > κ/m, the negative-error branch satisfies exp(−mM ) −
exp(−κ) < 0 (breaking the logarithm), while the positive-error branch satisfies exp(−mM ) +
exp(−κ) > exp(−κ) (forcing any extracted effective mass strictly below κ/M → 0).
Proof. For (a), if 0 < g2 ≤ 2Nc h0 and (C ′ )2 Nc3 < κ2 g22 , then (C ′ )2 Nc3 < κ2 (2Nc h0 )2 = (2h0 κ)2 Nc2 ;
cancelling Nc2 > 0 gives (C ′ )2 Nc < (2h0 κ)2 . Conversely, setting g2 := 2Nc h0 > 0 satisfies
both inequalities. Part (b) substitutes exact rationals into (a). For (c), strict monotonicity of
exp (Theorem 2.2(b)) gives exp(−κ) < exp(−mM ) ⇐⇒ −κ < −mM ⇐⇒ M < κ/m; when
M > κ/m, exp(−mM ) < exp(−κ) while exp(−mM ) > 0, proving both branches immediately.
Figure 3 illustrates both the exact (H-CONST) phase boundary with its concrete rational
witnesses and the finite-window transfer-matrix breakdown at M > κ/m.

6

Formal 4-Hypothesis Independence Ledger and General-Nc
Errata

6.1

Typed Conditional Gap Theorem and Strict Mutual Logical Independence

To replace informal commentary about Version 1’s conditional reduction with a machine-checked
audit of its algebraic dependency skeleton, we define a typed structure TerminalScaleSystemR carrying
parameters (Nc , C ′ , h0 , κ, γ, 2nmax , m0 , mterm , mWitten , δBAL , ρHAM ) and four concrete summary
predicates representing the quantitative outputs of Version 1’s four hypotheses. We stress that
Theorem 6.1 establishes strict mutual logical independence of these four formalized summary
predicates within TerminalScaleSystem (showing that Version 1’s algebraic proof chain cannot omit
14


Table 2: Concrete rational countermodels in TerminalScaleSystem Rat proving strict mutual
logical independence of Version 1’s four standing hypotheses (Theorem 6.1). Common parameters:
Nc = 2, C ′ = 1, h0 = 1/10, γ = 3/5, 2nmax = 2.
Model

κ

mWitten

ρHAM

mterm

δBAL

m0

H_BAL

H_CONST

H_MB

H_HAM

modelNotBAL
modelNotCONST
modelNotMB
modelNotHAM

10
5
10
10

1
1
0
1

1
1
1
0

1
1
0
0

1
0
0
0

0
1/2
0
0

False
True
True
True

True
False
True
True

True
True
False
True

True
True
True
False

any of its four input slots), rather than logical independence of the underlying infinite-dimensional
constructive-RG or PDE hypotheses:
H_BAL(S) :⇐⇒ 2nmax > 0 ∧ 0 ≤ δBAL ∧ 2δBAL ≤ mterm
∧ mterm − δBAL ≤ 2nmax m0 ,
H_CONST(S) :⇐⇒ C ′ , Nc , h0 , κ, γ > 0 ∧ γ 2 ≤ 2Nc h0
∧ (C ′ )2 Nc3 < κ2 γ 4 ,
H_MB(S) :⇐⇒ mWitten > 0,
H_HAM(S) :⇐⇒ ρHAM > 0 ∧ ρHAM mWitten ≤ mterm .
Theorem 6.1 (Conditional positive gap and strict mutual independence). (a) (v1_conditional
_positive_gap) Over any ordered field R, if S satisfies H_BAL(S) ∧ H_CONST(S) ∧ H_MB(S) ∧
H_HAM(S), then m0 > 0 with explicit lower bound
ρHAM mWitten
> 0,
(C ′ )2 Nc < (2h0 κ)2 .
m0 ≥
2 · 2nmax
(b) (independence_witness_not_BAL, independence_witness_not_CONST, independence_witness
_not_MB, independence_witness_not_HAM, four_hypotheses_strictly_independent) Across
TerminalScaleSystem Rat, none of the four hypotheses is implied by the conjunction of the
remaining three: Table 2 exhibits four concrete rational countermodels, each satisfying exactly
three hypotheses while violating the fourth (and producing m0 = 0 whenever H_BAL, H_MB, or
H_HAM fails).
Proof. For (a), H_MB and H_HAM give mterm ≥ ρHAM mWitten > 0. Combining 2δBAL ≤ mterm with
mterm − δBAL ≤ 2nmax m0 yields ρHAM mWitten ≤ 2(mterm − δBAL ) ≤ (2 · 2nmax )m0 , so dividing by
2·2nmax > 0 gives the claimed positive lower bound; (C ′ )2 Nc < (2h0 κ)2 follows from Theorem 5.4(a)
applied to g2 = γ 2 . For (b), direct arithmetic on the four rational models in Table 2 verifies all
4 × 4 = 16 truth values (with γ = 3/5 giving γ 2 = 9/25 ≤ 2/5 = 2Nc h0 and κ2 γ 4 = 324/25 > 8 at
κ = 10, versus 81/25 < 8 at κ = 5).

6.2

General All-Nc Cartan Root-System Identity and Version 1 Calculation
Errata

Finally, we formally verify the surviving algebraic ingredients and quantitative factor-of-2 corrections documented in Version 1’s internal audit (Remarks 4.3 and 5.4, Lemma 5.2, and Section 8)
[11, 3].
Theorem 6.2 (All-Nc Cartan root-sum identity and Version 1 errata). (a) (suN_general_root_s
um_identity, su2_root_sum_identity, su3_root_sum_identity) Over any field R, for every
P
n ∈ N and every traceless vector v ∈ Rn ( n−1
i=0 vi = 0), the sum over all ordered root pairs
αpq = ep − eq satisfies
n−1
X n−1
X

(vp − vq )2 = 2n ∥v∥2 ,

p=0 q=0

15


specializing to 4∥v∥2 for SU (2) and 6∥v∥2 for SU (3) without square roots.
(b) (bo_hessian_factor_two_correction, bo_dispersion_positivity_and_zero) Taking as external
d2
2
calculus input dφ
= 2 (verified symbolically in our SymPy Suite 5, outside
2 4 sin (φ/2)
0

1
· (2 ·
calculus-free Lean), Lean formally verifies the exact algebraic prefactor cancellation 12 · 2k
1
2 ).
2Nc ) = Nc /k and Nc S1 = 2 · ( 2 Nc S1 ) (correcting Version 1’s factor-of-2 omission in ωmin
Moreover, for k, ω > 0, m2 ≥ 0 with ω 2 = k 2 + m2 , Lean proves ω − k = m2 /(ω + k) ≥ 0 with
equality iff m2 = 0.

(c) (v1_ricci_factor_two_correction) From Ric = − 14 B and Killing form B(X, X) = −2Nc ∥X∥2
[3], Ric(X, X) = N2c ∥X∥2 ≥ N4c ∥X∥2 for Nc , ∥X∥2 ≥ 0 (favorable factor of 2 over Version 1).
(d) (multiplicative_rg_error_accumulation) For 0 ≤ ε ≤ 1, mterm ≥ 0, and n ∈ N,
(1 − nε)

mterm
mterm
≤ (1 − ε)n
,
2n
2n

which stays strictly positive whenever mterm > 0 and nε < 1.
2

Proof. For (a), expand p,q (vp − vq )2 = n p vp2 − 2 p vp + n q vq2 = 2n∥v∥2 using p vp = 0.
Part (b) follows by rational cancellation and (ω − k)(ω + k) = m2 . Part (c) is direct field arithmetic.
Part (d) applies Bernoulli’s inequality 1 − nε ≤ (1 − ε)n proved by induction on n.
P

7

P

P

P

P

Machine-Checked Verification Ledger and Reproducibility

Every mathematical result in Sections 2–6 is doubly verified by:
1. a standalone zero-Mathlib Lean 4.36.0 project (leanprover/lean4:v4.36.0) compiled with
-DwarningAsError=true across six targets, auditing all 66 headline theorems in lean/AuditAxio
ms.lean with zero sorry, zero admit, zero native_decide, and axioms strictly contained in
[propext, Classical.choice, Quot.sound];
2. an AST-audited zero-float exact Python/SymPy verification script (src/verify_zero_float.py)
enforced by pytest-v-Werrortests/ (5/5 exact suites, 7/7 tests passing, 0 floating-point literals
or casts, exporting data/verification_summary.json).
Table 3 lists the concrete rational and integer certificates verified identically in both Lean 4.36.0
and SymPy/Fraction, and Table 4 summarizes the complete 66-theorem Lean 4.36.0 module
inventory. All artifacts are archived under MIT/CC-BY-4.0 licenses in public repository lluise
riksson/witten-laplacian-helffer-sjostrand-v2 (tag v1.0.1) with continuous integration running
Lean 4.36.0 and pytest -W error.

8

Concluding Remarks and Open Problems

This Version 2 reconstruction draws a sharp boundary between provable finite-dimensional spectral
calculus and the genuine analytic bottlenecks obstructing a Witten-Laplacian route to the lattice
Yang–Mills mass gap. On the positive side, the entire algebraic core of the discrete Witten–
Hodge complex, Helffer–Sjöstrand covariance representation, anisotropic Brascamp–Lieb variance
inequality, and multi-dimensional Schur-complement block propagation holds unconditionally in
arbitrary finite dimension over any ordered field, and admits clean, exact machine verification
without floating-point approximation.
On the negative side, our three obstruction mechanisms demonstrate that any future attempt
to deduce a volume-uniform lattice gauge mass gap from Witten-Laplacian methods must simultaneously resolve three independent challenges that cannot be bypassed by local curvature
estimates: (1) controlling non-convex saddle tunneling modes (Eyring–Kramers collapse on P3 /P5 ),
2 )),
(2) handling both pure-gauge zero modes (K□ ), harmonic flat-connection cohomology (H 1 (T2×2
16


Table 3: Concrete exact rational and integer certificates verified identically in Lean 4.36.0 (Rat/Nat)
and the AST-audited zero-float Python/SymPy suite.
Certificate

Exact Value

Lean 4.36.0 Theorem / SymPy Suite

Weighted K2 sharpness
(a, b, c) = (1, 2, 3)
Weighted C3
Helffer–Sjöstrand Z
2+2 block Schur complement
Geometric RG floor
(µ0 = 4, δ0 = 1, r = 1/2)
P3 non-scalar sharpness
(s = 1/10)
K□ pure-gauge kernel
2
T2×2
harmonic kernel

(1)
λ1 = ∆V [0, 0] =

k2_rational_sharpness_witness / Suite 1

45/4
Z = 14, exact Covµ

Suite 1 (SymPy exact rational solve)

su(2) quartic scaling & count
(H-CONST) at
h0 = 1/10, C ′ = 1
4-predicate independence

Heff = (5/2)I2
µ∞ = 2 > 0
λ1 = 1/100, λ2 =
201/100
dim ker(dT1 d1 ) = 3
b1 = dim ker(∆(1) ) =
2
S(2t)/S(t) = 16,
3·2·1=6
κ = 5, 7 empty
(49/25 < 2); κ = 8
open (64/25 > 2)
4/4 concrete Q
models

rational_block_schur_2x2_witness / Suite 2
multiscale_schur_geometric_uniform_floor / Suite
2
p3_rational_double_well_witness / Suite 3
plaquette_pure_gauge_kernel / Suite 4
torus2x2_harmonic_flat_modes_kill_witten1 /
Suite 4
su2_quartic_toron_morse_bott_failure / Suite 4
hconst_rational_refutation_and_opening_witness
es / Suite 5
four_hypotheses_strictly_independent / Suite 5

and non-quadratic quartic toron degeneracies at enhanced-stabilizer orbifold strata (θ = 0), and (3)
establishing a non-empty quantitative compatibility window (H-CONST) together with an honest
terminal-scale Hamiltonian bridge (H-HAM) operating strictly within the valid finite extraction
regime M < κ/mk .

References
[1] Tadeusz Balaban. Propagators and renormalization transformations for lattice gauge theories.
I. Communications in Mathematical Physics, 95(1):17–40, 1984.
[2] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[3] Arthur L. Besse. Einstein Manifolds. Springer-Verlag, Berlin, 1987.
[4] Anton Bovier, Michael Eckhoff, Véronique Gayrard, and Markus Klein. Metastability in
reversible diffusion processes I: Sharp asymptotics for capacities and exit times. Journal of
the European Mathematical Society, 6(4):399–424, 2004.
[5] Herm Jan Brascamp and Elliott H. Lieb. On extensions of the Brunn–Minkowski and
Prékopa–Leindler theorems, including inequalities for log concave functions, and with an
application to the diffusion equation. Journal of Functional Analysis, 22(4):366–389, 1976.
[6] Lluis Eriksson. Euclidean versus Hamiltonian measure separation and transfer-operator trace
collapse in lattice gauge models. AIRR.SCIENCE Record ARR-2026-0G3K2JDS6F93CTZJ
(v2), 2026.
[7] Lluis Eriksson. Gradient flow monotonicity and the Yang–Mills mass gap: A conditional
reduction via spectral methods. AIRR.SCIENCE Record ARR-2026-7PY68QESR297W938,
2026.

17


Table 4: Complete 66-theorem standalone zero-Mathlib Lean 4.36.0 formalization inventory
(-DwarningAsError=true, 0 sorry, 0 admit, 0 native_decide, axioms strictly within [propext,
Classical.choice, Quot.sound]).
Lean 4.36.0 Module

Thms

WittenFieldLinearAlgebra.l
ean

13

DiscreteWittenHodge.lean

14

BrascampLiebSchurFlow.lean

13

SemiclassicalGaugeObstruct
ions.lean

13

ConditionalIndependenceLed
ger.lean

13

Total (AuditAxioms.lean)

66

Audited Headline Results
ExpOrderedField laws (3), finite-dim adjoint, associativity,
transpose-product, diagonal inverse, Gram form, definite norm,
Cauchy–Schwarz, Rayleigh floor, inverse-operator bound
⟨z, H −1 z⟩ ≤ λ−1 ∥z∥2 .
Weighted 2-complex nilpotency, ground-state kernel, 0 → 1 and
1 → 2 intertwining, Hodge orthogonality, harmonic kernel, 0 ↔ 1
isospectrality, unitary Dirichlet equivalence, Helffer–Sjöstrand
covariance, isotropic & anisotropic Brascamp–Lieb, K2 sharpness
(45/4).
Schur symmetry, block-Hessian congruence, exact 2 × 2 block
inverse, variational minimum, coercivity iff, spectral floor
λc − η 2 /λf , 2 × 2 threshold sharpness, Schur–Witten variance
bound, K-step additive/geometric/multiplicative flow & collapse,
2+2 Q-witness (5/2).
P3 exact 0-/1-form spectra & Q-witness (1/100, 201/100), P5
curvature-independent Rayleigh collapse & saddle 1-form failure,
2
exponential bound, K□ pure-gauge kernel, T2×2
harmonic modes
(b1 = 2), su(2) quartic scaling (16) & combinatorial mode identity,
(H-CONST) iff & Q-witnesses, extraction window dichotomy.
Typed v1_conditional_positive_gap, 4 concrete Q
independence witnesses + master theorem, all-Nc SU (Nc ) Cartan
root-sum (+SU (2), SU (3)), Born–Oppenheimer & Ricci factor-of-2
fixes, dispersion positivity, multiplicative RG error bound.
66/66 core-axiom clean; 5/5 zero-float SymPy suites; 7/7
pytest -W error.

[8] Lluis Eriksson. Integrated cross-scale derivative bounds, Polchinski Bakry–Émery flow, and
sharp windowed obstructions to multiscale log-Sobolev assembly. AIRR.SCIENCE Record
ARR-2026-62METTRRHF9Q081B (v2), 2026.
[9] Lluis Eriksson. O’Neill–Bakry–Émery orbit-space geometry and geodesic convexity obstructions on finite gauge quotients. AIRR.SCIENCE Record ARR-2026-4F24313TF996VSTG
(v2), 2026.
[10] Lluis Eriksson. Yang–Mills existence and mass gap: A framework via anomaly algebra,
gradient-flow spectral methods, and quantum information. AIRR.SCIENCE Record ARR2026-1FKXRMCZSH9NHSY7, 2026.
[11] David J. Gross, Robert D. Pisarski, and Laurence G. Yaffe. QCD and instantons at finite
temperature. Reviews of Modern Physics, 53(1):43–80, 1981.
[12] Bernard Helffer and Johannes Sjöstrand. Puits multiples en mécanique semi-classique. IV.
Étude du complexe de Witten. Communications in Partial Differential Equations, 10(3):245–
340, 1985.
[13] Bernard Helffer and Johannes Sjöstrand. On the correlation for Kac-like models in the convex
case. Journal of Statistical Physics, 74(1–2):349–409, 1994.
[14] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. Clay Mathematics Institute
Millennium Prize Problem Description, 2000.
[15] Jeffrey Koller and Pierre van Baal. A non-perturbative analysis in finite volume gauge theory.
Nuclear Physics B, 302(1):1–64, 1988.
18


[16] Dorian Le Peutrec, Francis Nier, and Claude Viterbo. Precise Arrhenius law for p-forms: the
Witten Laplacian and Morse–Barannikov complex. Annales Henri Poincaré, 14(3):543–600,
2013.
[17] Lek-Heng Lim. Hodge Laplacians on Graphs, volume 62. SIAM, 2020.
[18] Martin Lüscher. Some analytic results concerning the mass spectrum of Yang–Mills gauge
theories on a torus. Nuclear Physics B, 219(1):233–261, 1983.
[19] Edward Witten. Supersymmetry and Morse theory. Journal of Differential Geometry,
17(4):661–692, 1982.

19

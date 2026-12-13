# Audited Conditional Proof-Ledger Architecture, Finite-Volume Lattice Yang-Mills Interface Theorems, and Exact Obstruction Boundaries

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6XR934XYNJ9V1B0P/](https://airr.science/papers/ARR-2026-6XR934XYNJ9V1B0P/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6XR934XYNJ9V1B0P/ARR-2026-6XR934XYNJ9V1B0P-v2.pdf](https://airr.science/papers/ARR-2026-6XR934XYNJ9V1B0P/ARR-2026-6XR934XYNJ9V1B0P-v2.pdf)
- **AIRR Identifier:** `ARR-2026-6XR934XYNJ9V1B0P` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, lattice Yang-Mills theory, conditional proof ledger, obligation DAG, reflection positivity, transfer matrix, Holley-Stroock inequality, hypercubic symmetry, Kotecky-Preiss cluster expansion, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 5.18/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266xr934xynj9v1b0p.v2](https://n2t.net/ark:/77985/a1arr20266xr934xynj9v1b0p.v2)

## How to Cite

> Lluis Eriksson (2026). Audited Conditional Proof-Ledger Architecture, Finite-Volume Lattice Yang-Mills Interface Theorems, and Exact Obstruction Boundaries. AIRR.SCIENCE, ARR-2026-6XR934XYNJ9V1B0P (v2). https://airr.science/papers/ARR-2026-6XR934XYNJ9V1B0P/

```bibtex
@article{arr_2026_6xr934xynj9v1b0p,
  author  = {Lluis Eriksson},
  title   = {{Audited Conditional Proof-Ledger Architecture, Finite-Volume Lattice Yang-Mills Interface Theorems, and Exact Obstruction Boundaries}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6XR934XYNJ9V1B0P (v2)},
  url     = {https://airr.science/papers/ARR-2026-6XR934XYNJ9V1B0P/},
}
```

## Abstract

Constructive quantum field theory programmes—most notably conditional lattice-to-continuum roadmaps for four-dimensional SU(N) Yang-Mills theory—are vulnerable to silent quantifier drift, conflated epistemic tiers, and unverified cross-paper interfaces. This paper upgrades ARR-2026-6XR934XYNJ9V1B0P from a brief navigation note into a self-contained mathematical study with three tightly coupled components. First, we formalize an audited conditional proof-ledger architecture as a rank-acyclic typed obligation directed acyclic graph (DAG) endowed with epistemic status labels and four-component quantifier-uniformity envelopes (volume, cutoff, scale, coupling), proving antisymmetry of dependency reachability, monotonicity and transitive absorption of open-load sets, inductive soundness of conditional proof assembly, exact discharge cut-set characterization, branch-disjunction closure, and quantifier window collapse under composition, instantiated on an explicit 14-node four-dimensional SU(N) Yang-Mills ledger whose continuum target carries nine unresolved obligations and a minimal two-node bottleneck cut {OBL-LOC, OBL-SCALE}. Second, we prove self-contained finite-dimensional and finite-volume mathematical physics theorems instantiating the ledger's core analytic interfaces alongside sharp counterexamples demonstrating why dropping any single interface destroys the continuum mass-gap conclusion: (i) two-sided finite-rank transfer-matrix spectral-gap <-> exponential-clustering equivalence, algebraic moment log-convexity M_{t+1}^2 <= M_t M_{t+2}, monotone effective-mass convergence, exact 2D Z_2 Wilson plaquette transfer spectra (both unprojected link space and Gauss-law-invariant closed spatial ring), a non-reflection-positive signed transfer-matrix counterexample, and a finite-volume spectral-collapse family; (ii) finite-state Holley-Stroock Poincare perturbation (contrasted with Metropolis double-well C_4 barrier sharpness), Dobrushin Neumann-series contraction, multiscale RG telescoping, harmonic RG-Cauchy divergence, an exact Holley-Stroock versus 4D SU(N) asymptotic-freedom scaling obstruction for C_HS > C_crit(N) = 24*pi^2/(11*N), and the dual geometric obstruction combining flat-Cartan sectional flatness [X,Y]=0 with Wilson antipodal Hessian negativity kappa_0 - beta < 0. Third, we resolve all algebraic defects and scope ambiguities from Version 1: we prove exact W_D-invariant uniqueness on Sym^2(Lambda^2 R^D) for every D >= 2 (including D=4 and D=6), contrast it with the non-empty Delta=6 anisotropic quotient in D=4, construct an exact rational Pythagorean SO(4,Q) witness proving that the gauge-variant Delta=4 operator sum_mu (d_mu A_mu)^2 is W_4-invariant yet breaks O(4) (retracting Version 1's 'load-free' mixing claim), derive the general-D hypercubic harmonic h_D(p) = sum p_mu^4 - (3/(D+2))(p^2)^2 with exact closed-form spherical norm ||h_D||_{L^2(S^{D-1})}^2 = 24(D-1)/((D+2)^2(D+4)(D+6)), establish the prefactor-coupled Kotecky-Preiss convergence threshold with exact D=4 rooted site-animal counts (1, 8, 84, 936) and a positive-entropy-margin counterexample, and prove the exact large-field log-power trichotomy refuting uniform super-polynomial suppression. Every core theorem and counterexample is machine-checked in standalone zero-Mathlib Lean 4.36.0 (64 audited declarations, -DwarningAsError=true, zero sorry, axioms strictly within [propext, Classical.choice, Quot.sound]) and paired with an AST-audited zero-float exact Python/SymPy suite (7 suites, 8/8 pytest -W error) in public MIT repository lluiseriksson/ym-audited-ledger-architecture-v2 (tag v1.0.1). The four-dimensional continuum SU(N) Yang-Mills existence and mass-gap problem remains strictly open.

## Full Text

AIRR.SCIENCE · ARR-2026-6XR934XYNJ9V1B0P v2 [Mathematical Physics] 9 Dec 2026

Audited Conditional Proof-Ledger Architecture,
Finite-Volume Lattice Yang–Mills Interface Theorems,
and Exact Obstruction Boundaries
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 9, 2026

(Version 2 of ARR-2026-6XR934XYNJ9V1B0P)

Abstract
Constructive quantum field theory programmes—most notably conditional lattice-tocontinuum roadmaps for four-dimensional SU (N ) Yang–Mills theory—are vulnerable to silent
quantifier drift, conflated epistemic tiers, and unverified cross-paper interfaces. This paper
upgrades ARR-2026-6XR934XYNJ9V1B0P from a brief navigation note into a self-contained
mathematical study with three tightly coupled components. First, we formalize an audited
conditional proof-ledger architecture as a rank-acyclic typed obligation directed acyclic graph
(DAG) endowed with epistemic status labels and four-component quantifier-uniformity envelopes (volume, cutoff, scale, coupling). We prove antisymmetry of dependency reachability,
monotonicity and transitive absorption of open-load sets, inductive soundness of conditional
proof assembly, exact discharge cut-set characterization, branch-disjunction closure, and quantifier window collapse under composition, instantiating the calculus on an explicit 14-node
four-dimensional SU (N ) Yang–Mills ledger whose continuum target carries nine unresolved
obligations and a minimal two-node bottleneck cut {OBL-LOC, OBL-SCALE}. Second, we prove
self-contained finite-dimensional and finite-volume mathematical physics theorems instantiating the ledger’s core analytic interfaces alongside sharp counterexamples demonstrating
why dropping any single interface destroys the continuum mass-gap conclusion: (i) two-sided
finite-rank transfer-matrix spectral-gap ↔ exponential-clustering equivalence, algebraic moment
2
log-convexity Mt+1
≤ Mt Mt+2 , monotone effective-mass convergence, exact 2D Z2 Wilson
plaquette transfer spectra (both unprojected link space and Gauss-law-invariant closed spatial
ring), a non-reflection-positive signed transfer-matrix counterexample, and a finite-volume
spectral-collapse family; (ii) finite-state Holley–Stroock Poincaré perturbation (contrasted
with Metropolis double-well C4 barrier sharpness), Dobrushin Neumann-series contraction,
multiscale renormalization-group (RG) telescoping, harmonic RG–Cauchy divergence, an exact
Holley–Stroock versus four-dimensional SU (N ) asymptotic-freedom scaling obstruction for
CHS > Ccrit (N ) = 24π 2 /(11N ), and the dual geometric obstruction combining flat-Cartan
sectional flatness [X, Y ] = 0 with Wilson antipodal Hessian negativity κ0 − β < 0. Third, we
resolve all algebraic defects and scope ambiguities from Version 1: we prove exact WD -invariant
uniqueness on Sym2 (Λ2 RD ) for every D ≥ 2 (including D = 4 and D = 6), contrast it with
the non-empty ∆ = 6 anisotropic quotient in D = 4, construct an
rational Pythagorean
Pexact
4
SO(4, Q) witness proving that the gauge-variant ∆ = 4 operator µ=1 (∂µ Aµ )2 is W4 -invariant
yet breaks O(4) (retracting Version 1’s “load-free” mixing claim), derive the general-D hyPD
3
4
2 2
percubic harmonic hD (p) =
µ=1 pµ − D+2 (p ) with exact closed-form spherical norm
∥hD ∥2L2 (S D−1 ) = (D+2)24(D−1)
2 (D+4)(D+6) , establish the prefactor-coupled Kotecký–Preiss convergence
threshold with exact D = 4 rooted site-animal counts (1, 8, 84, 936) and a positive-entropymargin counterexample, and prove the exact large-field log-power trichotomy refuting uniform
super-polynomial suppression. Every core theorem and counterexample is machine-checked in
standalone zero-Mathlib Lean 4.36.0 (64 audited declarations, -DwarningAsError=true, zero
sorry, axioms strictly within [propext, Classical.choice, Quot.sound]) and paired with
an AST-audited zero-float exact Python/SymPy suite (7 suites, 8/8 pytest -W error). Scope

1


boundary: the four-dimensional continuum SU (N ) Yang–Mills existence and mass-gap problem
remains strictly open; no unconditional Millennium claim is made.

Contents
1 Introduction, Epistemic Architecture, and Reconciliation with Version 1
1.1 Epistemic Tiering and Contributions of Version 2 . . . . . . . . . . . . . . . . . . .

2
3

2 Formal Typed Obligation-DAG and Interface-Contract Calculus
2.1 Epistemic Statuses, Quantifier Envelopes, and Typed Acyclic Ledgers . . . . . . .
2.2 Core Structural Theorems of the Ledger Calculus . . . . . . . . . . . . . . . . . . .
2.3 Explicit 14-Node Audited 4D SU (N ) Yang–Mills Programme DAG . . . . . . . . .

4
4
5
6

3 Finite-Rank Reflection-Positive Transfer Matrices, Spectral Gap, and Interface
Counterexamples
8
3.1 Spectral-Gap Equivalence and Monotone Effective Mass . . . . . . . . . . . . . . .
8
3.2 Interface-Failure Counterexamples: Dropping Reflection Positivity or Volume Uniformity . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 10
4 Contraction Composition Inequalities and Exact Scaling Obstructions
4.1 Finite-State Holley–Stroock Perturbation, Dobrushin Contraction, and Multiscale
RG Telescoping . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
4.2 Exact Holley–Stroock vs. 4D SU (N ) Asymptotic-Freedom Scaling Obstruction . .

10
10
12

5 Hypercubic Symmetry Selection Rules, Gauge-Variant Scope Boundary, and
General-D Harmonic Projections
13
2
2
D
5.1 Exact WD -Invariant Uniqueness on Sym (Λ R ) for All D ≥ 2 . . . . . . . . . . . 13
5.2 Non-Empty ∆ = 6 Quotient in D = 4 and Gauge-Variant ∆ = 4 Scope Boundary . 14
5.3 General-D Hypercubic Harmonic Projection and Closed-Form L2 (S D−1 ) Norm . . 15
6 Prefactor-Coupled Kotecký–Preiss Verification and Large-Field Log-Power Trichotomy
16
6.1 Complete Prefactor-Coupled Kotecký–Preiss Sufficiency and Positive-Margin Failure 16
6.2 Exact Large-Field Log-Power Trichotomy . . . . . . . . . . . . . . . . . . . . . . . 17
7 Machine Verification Architecture, Theorem-to-Lean Audit Map, and Reproducibility
17
8 Honest Scope, Limitations, and Open Continuum Obligations

1

18

Introduction, Epistemic Architecture, and Reconciliation with
Version 1

Establishing a four-dimensional continuum SU (N ) Yang–Mills quantum field theory satisfying
the Osterwalder–Schrader (OS) axioms [18] with a strictly positive physical mass gap ∆phys > 0
[13] requires coordinating multiple disparate mathematical layers: lattice reflection positivity [19],
renormalization-group (RG) block-spin expansions separating small- and large-field regions [2],
polymer cluster expansions [15], functional-inequality or Dobrushin contraction estimates [3, 1, 12],
and Symanzik–Ward control of hypercubic lattice artifacts [22, 21, 16]. When such a programme is
distributed across a multi-paper dependency network, formal and analytical errors frequently enter
at the interfaces between modules: an intermediate paper proves a bound only on a restricted
volume-coupling window, a downstream assembly invokes a stronger uniform quantifier than was

2


actually established, or a local representation-theoretic selection rule is applied without tracking
the locality and gauge-covariance hypotheses required to exclude gauge-variant counterterms.
Version 1 of ARR-2026-6XR934XYNJ9V1B0P (historically titled The Master Map) served as a
five-page audit manifesto and erratum for a multi-paper conditional lattice Yang–Mills series.
While Version 1 candidly retracted earlier unconditional claims and corrected two concrete algebraic defects, independent adversarial reviews identified five serious structural shortcomings that
prevented Version 1 from standing as a self-contained mathematical paper:
1. Non-self-contained symbolic tags: the conditional ledger L listed symbolic labels such as
(H1), (H2)+βLF , (H-LOC), L6.2-import, and (H-CA)win without mathematical definitions,
quantifiers, or an explicit implication map in the text.
2. Near-tautological conditional framing: placing every deep analytical difficulty of continuum
Yang–Mills into undefined hypotheses left no substantive self-contained theorems beyond
elementary checks.
3. Overclaimed scope of local symmetry selection: claiming that the absence of W4 -invariant,
O(4)-breaking quadratic forms in Fµν kills a2 × a−2 → O(1) mixing “load-free” overlooked
P
gauge-variant dimension-4 W4 -invariant operators (such as µ (∂µ Aµ )2 ) that break O(4) unless
excluded by locality and Ward/gauge-covariance hypotheses.
4. Overloaded dimension notation and random sampling: Version 1 overloaded the letter d for
both spacetime dimension (d = 4 vs. d = 3) and operator scaling dimension (d = 4 vs. d = 6),
leading to an ambiguous “d = 6: quotient = 1” contrast, and invoked finite random SO(4)
averaging rather than exact rational fixed-space projection.
5. Incomplete Kotecký–Preiss criterion and minor arithmetic defects: asserting that a positive
entropy margin κ > ln(2De) alone stabilizes Kotecký–Preiss convergence omitted the polymer
activity prefactor C0 and test-weight slope α, and rounded ln(8e) = 1 + ln 8 ≈ 3.079442
incorrectly to 3.078.

1.1

Epistemic Tiering and Contributions of Version 2

To address every objection cleanly and permanently,
Version 2 reconstructs
ARR-2026-6XR934XYNJ9V1B0P as a self-contained mathematical paper organized into three
strict epistemic tiers:
• Tier S1 (Discharged Theorems): Self-contained theorems proved in full in Sections 2–6
and mechanically verified in standalone zero-Mathlib Lean 4.36.0 (64 audited declarations)
and AST-audited zero-float Python/SymPy (7 suites). These cover the typed obligation-DAG
calculus, finite-rank reflection-positive transfer-matrix spectral equivalence and effectivemass monotonicity, exact 2D Z2 strip and Gauss-law-projected ring spectra, finite-state
Holley–Stroock perturbation, Dobrushin contraction and multiscale RG telescoping, exact
WD -invariant representation theory across all D ≥ 2 and ∆ ∈ {4, 6}, general-D hypercubic
harmonics with closed-form spherical L2 norms, prefactor-coupled Kotecký–Preiss convergence,
and the large-field log-power trichotomy.
• Tier S2 (Constructive Obstructions and Refutations): Explicit counterexamples and
quantitative obstruction theorems proving why dropping any core ledger interface destroys the
continuum mass-gap conclusion (non-RP signed transfer matrix, volume-collapsing spectral
family, harmonic RG–Cauchy divergence, Holley–Stroock versus 4D SU (N ) asymptoticfreedom scaling collapse, flat-Cartan sectional flatness and Wilson antipodal Hessian negativity,
gauge-variant ∆ = 4 Pythagorean SO(4, Q) breaking witness, positive-entropy-margin KP
failure witness, and non-uniformity of log-power suppression in exponent m).
• Tier S3 (Open Continuum Obligations): Precisely specified, quantifier-explicit analytical
hypotheses for 4D continuum SU (N ) Yang–Mills (Nodes 5–13 of the audited ledger) that
3


remain open. All historical sibling records are mapped solely via canonical AIRR.SCIENCE
URLs as programme context rather than proof dependencies of Tiers S1–S2.
Table 1 summarizes the exact resolution of every Version 1 defect and external audit finding.
Table 1: Point-by-point reconciliation of Version 1 defects and prior review findings in Version 2.
Finding / Catch

Version 1 / Prior Issue

Version 2 Resolution (Discharged / Scoped)

F-UNCOND

Manifesto framing; undefined
ledger tags in §1.3; omitted
graph/table.

Replaced by self-contained typed obligation-DAG
calculus (Theorems 2.5–2.7) with full 14-node
quantifier-explicit specification (Table 2) and
explicit open-problem boundary (§8).

Scope of Lemma 7.1
/ Thm 7.2

Claimed a2 × a−2 kill is
“load-free”; ignored gauge-variant
∆ = 4 operators.

Retracted “load-free” claim. Exhibited explicit
W
O(4)-breaking ∆ = 4 operator
P4 -invariant,
(∂ A )2 via exact Pythagorean R ∈ SO(4, Q)
µ µ µ
(Theorem 5.2). Scoped mixing strictly to (H-LOC) +
Ward/gauge covariance.

Overloaded d &
random SO(4)

Overloaded d for spacetime vs.
scaling dimension; used random
SO(4) averaging.

Strictly separated spacetime D ≥ 2 from scaling
dimension ∆ ∈ {4, 6}. Proved
dim(Sym2 (Λ2 RD ))WD = 1 for all D ≥ 2 (including
D = 6, dim 120) vs. ∆ = 6 quotient 1 on Sym4 (R4 )
(dim 35), all by exact rational linear algebra over Q
(Theorem 5.1).

F-HARM

Version 1 initial draft used
c = 3/5 in D = 4; lacked
general-D norm proof.

Proved general-D harmonic cD = 3/(D + 2)
(D = 4 ⇒ 1/2, D = 3 ⇒ 3/5), exact v1 defect
(−1/10 mean, −12/5 Laplacian), and closed-form
∥hD ∥2L2 (S D−1 ) = (D+2)24(D−1)
2 (D+4)(D+6) (Theorem 5.4).

F-CANIM & KP
criterion

Rounded ln(8e) to 3.078; omitted
activity prefactor C0 and test
slope α.

Certified exact bracket
ln(8e) ∈ ( 15397
, 6159 ) ⊂ (3.0794, 3.0795), exact BFS
5000 2000
counts a4 (1..4) = (1, 8, 84, 936), prefactor-coupled
threshold κ ≥ α + ln(8e) + ln(1 + C0 /α), and explicit
positive-margin KP counterexample (Theorem 6.1).

F-P0-INFLATION &
F-STALE-§7

Power-law p0 ≥ c/ḡ 2 error; vague
2
e−C/g Holley–Stroock remark.

Proved exact log-power trichotomy and
non-uniformity in m (Theorem 6.2), exact
Holley–Stroock vs. 4D SU (N ) asymptotic-freedom
scaling obstruction CHS > 24π 2 /(11N )
(Theorem 4.4), and Cartan sectional flatness +
Wilson antipodal Hessian negativity
(Proposition 4.5).

2

Formal Typed Obligation-DAG and Interface-Contract Calculus

We first formalize the dependency-ledger architecture so that conditional assembly claims, quantifieruniformity envelopes, and minimal unresolved obstruction sets become exact mathematical objects
rather than informal narrative lists.

2.1

Epistemic Statuses, Quantifier Envelopes, and Typed Acyclic Ledgers

Definition 2.1 (Epistemic Status and Unresolved Predicate). An epistemic status is an element
σ ∈ Σ := {discharged, external, windowed, openObl, refuted}. The unresolved predicate U : Σ →
{false, true} assigns
U (discharged) = U (external) = false,

U (windowed) = U (openObl) = U (refuted) = true.

Definition 2.2 (Quantifier-Uniformity Envelope Algebra). A quantifier-uniformity envelope is
a four-tuple q = (qV , qa , qk , qg ) ∈ {false, true}4 recording whether an analytical statement holds
uniformly in finite volume Λ (qV ), lattice spacing a → 0 (qa ), RG scale k (qk ), and bare coupling
g → 0 (qg ). We define:
4


(2)

1. Dominance order: q (1) ⪰ q (2) iff qj

(1)

= true ⇒ qj
(1)

= true for all j ∈ {V, a, k, g}.
(2)

(1)

(2)

(1)

(2)

(1)

(2)

2. Interface composition (meet): q (1) ∧ q (2) := (qV ∧ qV , qa ∧ qa , qk ∧ qk , qg ∧ qg ).
3. Distinguished envelopes: qcont := (true, true, true, true) (full continuum uniformity) and qwin :=
(false, true, true, false) (windowed finite-volume estimate).
Definition 2.3 (Typed Obligation DAG and Transitive Open-Load Set). A typed obligation DAG
of size n ∈ N is a tuple G = (σ, q, deps, r) consisting of:
• node epistemic statuses σ : {0, . . . , n − 1} → Σ and quantifier envelopes q : {0, . . . , n − 1} → Q,
• direct dependency lists deps(u) ⊆ {0, . . . , n − 1} for each node u, and
• a strict topological rank witness r : {0, . . . , n−1} → N satisfying v ∈ deps(u) =⇒ r(v) < r(u).
Dependency reachability ReachG (u, v) is the reflexive-transitive closure of v ∈ deps(u) (read “node
u depends directly or transitively on node v”). The transitive open-load set of node u is
LoadG (u) := w ∈ {0, . . . , n − 1}


ReachG (u, w) and U (σ(w)) = true .

Node u is unconditionally closed (relative to declared external theorems) iff LoadG (u) = ∅.

2.2

Core Structural Theorems of the Ledger Calculus

Theorem 2.4 (Acyclicity, Antisymmetry, and Closure Properties of LoadG ). For any typed
obligation DAG G = (σ, q, deps, r) of size n:
1. If ReachG (u, v) then r(v) ≤ r(u), with strict inequality r(v) < r(u) whenever u ̸= v. Consequently, ReachG is antisymmetric: ReachG (u, v) ∧ ReachG (v, u) =⇒ u = v (no nontrivial
dependency cycles).
2. LoadG is monotone and satisfies transitive absorption: ReachG (u, v) =⇒ LoadG (v) ⊆
LoadG (u), and v ∈ LoadG (u) =⇒ LoadG (v) ⊆ LoadG (u).
3. Node u is unconditionally closed iff every w with ReachG (u, w) satisfies σ(w)
{discharged, external}.

∈

Proof. Part (1) follows by structural induction on the reachability derivation: reflexivity gives
r(u) ≤ r(u), while a step v ∈ deps(u) gives r(v) < r(u), so any non-reflexive derivation strictly
lowers r. If ReachG (u, v) and ReachG (v, u) with u =
̸ v, then r(v) < r(u) ≤ r(v), a contradiction.
Part (2) is immediate from transitivity of ReachG . Part (3) follows directly by case analysis on
the five constructors of Σ and Definition 2.1.
Theorem 2.5 (Inductive Soundness of Conditional Proof Assembly). Let G be a typed obligation
DAG and let Val : {0, . . . , n − 1} → Prop be a semantic truth assignment satisfying the local
inference condition: for every resolved node v (U (σ(v)) = false), if Val(d) holds for all d ∈ deps(v),
then Val(v) holds. Then for every target node u,
∀w ∈ LoadG (u), Val(w) =⇒ Val(u).


Proof. We prove by strong induction on k ∈ N that for every node v with ReachG (u, v) and
r(v) ≤ k, Val(v) holds. If U (σ(v)) = true, then v ∈ LoadG (u) and Val(v) holds by hypothesis. If
U (σ(v)) = false, then for every d ∈ deps(v) we have r(d) < r(v) ≤ k (hence k ≥ 1 and r(d) ≤ k − 1)
and ReachG (u, d) by transitivity; thus Val(d) holds by the inductive hypothesis (vacuously when
k = 0, since r(d) < 0 is impossible). Applying the local inference condition at v yields Val(v).
Setting k = r(u) and v = u completes the proof.
Theorem 2.6 (Discharge Cut-Set Characterization and Branch-Disjunction Closure). For any
subset S ⊆ {0, . . . , n−1}, let G[S 7→ discharged] be the DAG obtained by updating σ(v) 7→ discharged
for v ∈ S while preserving deps and r. Then:
5


1. u is unconditionally closed in G[S 7→ discharged] if and only if LoadG (u) ⊆ S. In particular,
LoadG (u) is the unique minimum discharge set for u.
2. Given two alternative proof routes terminating at nodes b1 , b2 (e.g., a Balaban–KP branch and
a DLR–LSI branch), the disjunctive assembly closes iff at least one route has empty open-load
set:
(LoadG (b1 ) = ∅ ∨ LoadG (b2 ) = ∅) ⇐⇒ ¬ LoadG (b1 ) ̸= ∅ ∧ LoadG (b2 ) ̸= ∅ .


3. For quantifier envelopes, ∧ is commutative and associative, q (1) ⪰ q (1) ∧ q (2) , and composing
(2)
any envelope with a windowed node satisfying qV = false forces (q (1) ∧ q (2) )V = false, which is
strictly incompatible with qcont (¬(q ⪰ qcont )).
Proof. Since updating statuses does not alter deps, ReachG[S] (u, w) ⇐⇒ ReachG (u, w). A node w
reachable from u remains unresolved in G[S] iff w ∈ LoadG (u)\S, which is empty iff LoadG (u) ⊆ S,
proving (1). Part (2) follows by classical contraposition on the non-emptiness predicates. Part (3)
(1)
follows immediately from componentwise Boolean conjunction: qV ∧ false = false, contradicting
the dominance condition true ⇒ qV .

2.3

Explicit 14-Node Audited 4D SU (N ) Yang–Mills Programme DAG

To eliminate Version 1’s undefined symbolic ledger, Table 2 specifies every node, mathematical
statement, quantifier envelope, dependency list, and epistemic status of our 14-node audited 4D
SU (N ) Yang–Mills DAG GYM . Figure 1 renders the dependency flow and minimal bottleneck cut.

Typed 14-Node Audited Conditional 4D SU(N) Yang-Mills Obligation DAG
5: OBL-H1H2
(Balaban Polymers)
0: EXT-KP
(Kotecky-Preiss)

1: EXT-OS
(OS Reconstr.)

6: OBL-KP-P0
(KP & (H2')(m))
7: OBL-DEC
(L6.2 Decoupling)

2: EXT-RP
(Osterwalder-Seiler
OS0/2/3 & RP)

3: FV-GAP
(Finite-Rank RP
TM Gap & m_eff)

13: TARGET-YM
(4D SU(N) QFT
Delta_phys > 0)
11: OBL-SCALE*
(d_lat >= c_N a L_YM)

9: WIN-LSI
((H-CA)_win)

10: OBL-CAUCHY
((H-CAUCHY))

4: SYM-W4
(W4 Inv. & h_4)

12: OBL-OS4OS1
(OS4 + OS1)

8: OBL-LOC*
(H-LOC + Ward)
Minimal 2-node bottleneck cut
{8: OBL-LOC, 11: OBL-SCALE}

External classical theorem
Discharged in v2 (empty open-load set)

Windowed (lacks global volume uniformity)
Open analytic bridge obligation

Minimal 2-node bottleneck cut (* nodes 8, 11)
Continuum target (OPEN; 9 unresolved loads)

Figure 1: Typed 14-node audited conditional 4D SU (N ) Yang–Mills obligation DAG GYM . Nodes 3
(FV-GAP) and 4 (SYM-W4) are discharged with empty open-load sets; Target Node 13 (TARGETYM) carries nine unresolved loads and a minimal two-node bottleneck cut {8 : OBL-LOC, 11 :
OBL-SCALE} separating it from the three foundational unresolved roots {5, 8, 9}.
Theorem 2.7 (Audited Status and Minimal Bottleneck Cut of GYM ). In the 14-node DAG GYM
of Table 2:
6


Table 2: Complete specification of the 14-node audited 4D SU (N ) Yang–Mills obligation DAG GYM
(ymAuditedDAG in LedgerCalculus.lean). Every quantifier (Λ, a, k, g, N ) is stated explicitly.
Id

Code

Status

Q

Deps

Precise Mathematical Statement & Quantifiers

0

EXT-KP

external

qcont

∅

1

EXT-OS

external

qcont

∅

2

EXT-RP

external

qcont

∅

3

FV-GAP

discharged

qcont

{2}

4

SYM-W4

discharged

qcont

∅

5

OBL-H1H2

openObl

qcont

∅

6

OBL-KP-P0

openObl

qcont

{0, 5}

7

OBL-DEC

openObl

qcont

{6}

8

OBL-LOC

openObl

qcont

{4}

9

WIN-LSI

windowed

qwin

{3}

10

OBL-CAUCHY

openObl

qcont

{7, 9}

11

OBL-SCALE

openObl

qcont

{6, 7, 10}

12

OBL-OS4OS1

openObl

qcont

{3, 8, 11}

13

TARGET-YM

openObl

qcont

{1, 12}

Abstract Kotecký–Preiss polymer cluster convergence theorem
[15].
Osterwalder–Schrader Euclidean-to-Wightman reconstruction
[18].
Lattice Wilson-action reflection positivity, finite-volume
OS0/OS2/OS3, and compact positive transfer operator on
L2 (SU (N )|Es | /G) (Osterwalder–Seiler [19]).
Finite-rank / finite-dimensional reflection-positive
transfer-matrix gap ↔ exponential clustering and monotone
meff (t) (Theorems 3.1–3.2; continuous SU (N ) OS0/OS3 and
Hilbert–Schmidt Perron–Frobenius uniqueness reside in
EXT-RP).
Exact WD -invariant uniqueness on Sym2 (Λ2 RD ) (∀D ≥ 2) and
general-D hypercubic harmonic hD (Theorems 5.1, 5.4).
Uniform-in-Λ, k Balaban small/large-field polymer
decomposition with activity bound |z(γ)| ≤ C0 e−κ|γ| and
large-field profile p0 (ḡ) [2, 9].
Prefactor-coupled KP criterion κ ≥ α + ln(8e) + ln(1 + C0 /α)
(Theorem 6.1) + log-power suppression (H2’)(m) uniformly
down to physical scale.
Multiscale correlator decoupling (L6.2-import) bounding
inter-scale connected Schwinger remainders uniformly in Λ, a
[5].
Local counterterm expansion (H-LOC) + gauge-covariant /
Ward exclusion of gauge-variant ∆ = 4 W4 -invariants
(Theorem 5.2) [6, 8].
DLR log-Sobolev / complete analyticity estimate (H-CA)win
proved only on a coupling/volume window; fails global
Λ-uniformity [10].
P∞
Two-layer RG–Cauchy summability
ε < ∞ uniformly
k=0 k
across UV/IR blocking steps [7, 4].
Uniform lattice-gap physical scaling δlat (a, g(a)) ≥ cN aΛYM
along the 4D SU (N ) asymptotic-freedom trajectory a(g) → 0.
Continuum Schwinger limit satisfying OS4 exponential
clustering, OS1 full O(4) Euclidean invariance, and
non-triviality (λ ̸= 0).
4D continuum SU (N ) (N ≥ 2) Wightman QFT with unique
vacuum and physical mass gap ∆phys ≥ cN ΛYM > 0 [13].

7


1. GYM is strictly acyclic with rank r(v) = v.
2. Both FV-GAP (Node 3) and SYM-W4 (Node 4) are unconditionally closed relative to declared
external inputs: LoadGYM (3) = LoadGYM (4) = ∅.
3. The continuum target TARGET-YM (Node 13) is not unconditionally closed: its transitive openload set is LoadGYM (13) = {5, 6, 7, 8, 9, 10, 11, 12, 13}, and its composite quantifier envelope
collapses to (false, true, true, false) via Node 9 (WIN-LSI).
4. Every discharge set S closing Node 13 must satisfy {5, 6, 8, 9, 11} ⊆ S; in particular, Node 8
(OBL-LOC) lies strictly inside LoadGYM (13).
5. Among subsets of the seven analytic bridges {5, . . . , 11} blocking all dependency paths from
Node 13 to the three foundational unresolved roots {5, 8, 9}, the unique minimum-cardinality
cut has size 2 and equals {8, 11} = {OBL-LOC, OBL-SCALE}. The complete list of all five
inclusion-minimal blocking cuts is {8, 11}, {5, 8, 9}, {5, 8, 10}, {6, 8, 9}, and {6, 8, 10}.
Proof. Parts (1)–(4) are proved structurally by explicit case inspection of deps and verified
in LedgerCalculus.lean (ym_acyclic, ym_finite_volume_discharged, ym_local_symmetry_
discharged, ym_continuum_target_not_closed, ym_target_requires_locality_ward, ym_
target_discharge_requires_core_bridges). For Part (5), every path from Node 13 to root 8
passes through Node 8 itself (so 8 belongs to every blocking cut), while paths to roots 5 and 9
all pass through Node 11, giving the unique 2-node cut {8, 11}; exhaustive enumeration over all
27 − 1 = 127 nonempty subsets of {5, . . . , 11} in src/exact_verify.py (Suite 1) confirms the
exact list of five minimal cuts.

3

Finite-Rank Reflection-Positive Transfer Matrices, Spectral
Gap, and Interface Counterexamples

We now discharge Node 3 (FV-GAP) in its exact finite-dimensional / finite-rank scope: we prove
the two-sided spectral-gap ↔ exponential-clustering equivalence and monotone effective-mass
convergence for finite-dimensional positive self-adjoint transfer matrices, exhibit an exact 2D Z2
lattice-gauge model distinguishing the unprojected link space from the Gauss-law-invariant physical
subspace, and present two sharp counterexamples showing what fails when reflection positivity or
volume uniformity is dropped. For continuous compact-group SU (N ) lattice gauge theory on a
finite spatial lattice, the Hilbert space L2 (SU (N )|Es | /G) is infinite-dimensional; establishing finitevolume OS0/OS2/OS3 and compactness/Perron–Frobenius uniqueness of the transfer operator on
L2 (SU (N )|Es | /G) belongs explicitly to the declared classical external input EXT-RP [19], while
Theorems 3.1–3.2 directly govern finite-group gauge models and every finite-rank spectral truncation
of T .

3.1

Spectral-Gap Equivalence and Monotone Effective Mass

Consider a finite-dimensional physical Hilbert space Hphys with self-adjoint positive transfer matrix
T = T ∗ ≥ 0 normalized by its unique vacuum eigenvalue 1 with unit eigenvector Ω0 . In an
∼ n
orthonormal eigenbasis of T |Ω⊥ on the n-dimensional excited subspace Ω⊥
0 = R , the excited
0
spectrum consists of eigenvalues 0 ≤ λ0 , . . . , λn−1 ≤ λmax < 1, where λmax := max0≤i<n λi and the
lattice mass gap is mlat := − ln λmax > 0.
Theorem 3.1 (Exact Finite-Rank Transfer-Matrix Spectral-Gap ↔ Exponential-Clustering Equivalence). Let T |Ω⊥ = diag(λ0 , . . . , λn−1 ) with 0 ≤ λi ≤ λmax < 1 for all i ∈ {0, . . . , n − 1}.
0

1. (Forward bound) For all time-zero observables f, g ∈ Ω⊥
0 and all Euclidean separations t ∈ N,
2
2
⟨f, T t g⟩2 ≤ λ2t
max ∥f ∥ ∥g∥ ,

equivalently
8

|⟨f, T t g⟩| ≤ e−mlat t ∥f ∥∥g∥.


2. (Exact sharpness) If f is supported on an eigenspace with eigenvalue λi0 = λmax , then
⟨f, T t f ⟩ = λtmax ∥f ∥2 = e−mlat t ∥f ∥2 identically for all t ∈ N.
3. (Converse via Bernoulli growth) Conversely, if an eigenmode has positive weight w > 0,
eigenvalue λ > 0, and satisfies wλt ≤ Cµt for all t ∈ N with µ > 0 and C > 0, then necessarily
t
t
λ ≤ µ. Consequently, if every f ∈ Ω⊥
0 satisfies ⟨f, T f ⟩ ≤ Cf µ for all t ∈ N (for some
Cf > 0), applying this single-mode bound to every excited eigenvector gives λmax ≤ µ, i.e.,
mlat ≥ − ln µ.
Proof. For (1), Cauchy–Schwarz on
t

2

⟨f, T g⟩ ≤

t
i=0 (fi λi )gi gives

Pn−1
n−1
X

fi2 λ2t
i

n−1
X

i=0

gi2


2
2
≤ λ2t
max ∥f ∥ ∥g∥ ,

i=0

2t
since 0 ≤ λi ≤ λmax implies 0 ≤ λ2t
i ≤ λmax . Part (2) is immediate by substituting fi = 0 for
i ̸= i0 . For (3), suppose for contradiction that λ > µ, and set d := (λ − µ)/µ > 0. By Bernoulli’s
inequality (1 + d)t ≥ 1 + td for all t ∈ N. Choosing N ∈ N with N > (C/w)/d yields

 λ N
C
,
< N d < 1 + N d ≤ (1 + d)N =
w
µ

contradicting wλN ≤ CµN . Hence λ ≤ µ; evaluating the hypothesis on each excited unit eigenvector
(w = 1) bounds every λi ≤ µ, giving λmax ≤ µ and mlat = − ln λmax ≥ − ln µ.
Theorem 3.2 (Algebraic Moment Log-Convexity and Monotone Effective Mass). For any nonzero
f ∈ Ω⊥
wi = fi2 ≥ 0 and eigenvalues λi ≥ 0, define the Euclidean
0 with nonnegative spectral weights
P
t
two-point moments Mt := ⟨f, T t f ⟩ = n−1
i=0 wi λi . Then for every t ∈ N:
2
2(Mt Mt+2 − Mt+1
) =

n−1
X n−1
X

wi wj λti λtj (λi − λj )2 ≥ 0.

(1)

i=0 j=0

Consequently, whenever Mt > 0 and Mt+1 > 0, the ratio Mt+1 /Mt is monotonically non-decreasing
in t, and the effective mass meff (t; f ) := − ln(Mt+1 /Mt ) is monotonically non-increasing and
converges from above to the exact spectral gap − ln max{λi : wi > 0} of the sector generated by f .
Proof. Expanding (λi − λj )2 = λ2i − 2λi λj + λ2j inside the double sum in (1) yields Mt+2 Mt −
2 +M M
2
2
2Mt+1
t t+2 = 2(Mt Mt+2 − Mt+1 ) ≥ 0. Dividing Mt+1 ≤ Mt Mt+2 by Mt Mt+1 > 0 gives
Mt+1 /Mt ≤ Mt+2 /Mt+1 , and taking − ln reverses the inequality.
Proposition 3.3 (Exact 2D Z2 Lattice Gauge Transfer Matrix: Unprojected Link Space vs.
Gauss-Law-Invariant Physical Subspace). Consider 2D Z2 lattice gauge theory in temporal gauge
(U0 = 1) on a 1D spatial slice of Ls ≥ 1 spatial links with Wilson plaquette coupling β > 0 and
1−x
x := e−2β ∈ (0, 1), so λ := 1+x
= tanh β ∈ (0, 1).
1. (Unprojected temporal-gauge link space / static-charge sectors) On the full unprojected link
Hilbert space Hlink := (C2 )⊗Ls (equivalently, the direct sum of all static external Z2 charge /
Wilson-line sectors), the normalized transfer matrix
TLs (x) =


1
1 x
1+x x 1

!⊗L
s

is self-adjoint, strictly positive-definite
(reflection-positive), and has exact eigenvalues λk =
Ls 
k
(tanh β) with multiplicity k for k = 0, 1, . . . , Ls .

9


2. (Gauss-law projection: open strip vs. closed spatial ring S 1 ) Imposing spatial Gauss’s law at
every vertex eliminates all Ls spatial links on an open 1D strip, leaving a trivial 1-dimensional
inv ∼ C (eigenvalue 1). By contrast, on a closed spatial ring S 1
pure-gauge physical space Hphys
=
of Ls links, spatial gauge transformations flip adjacent link pairs and preserve the holonomy
Q s
inv
1
W = L
j=1 σj ∈ {+1, −1}; the Gauss-law-invariant physical Hilbert space Hphys (S ) =
P
span{|ψ+ ⟩, |ψ− ⟩} is 2-dimensional, where |ψ± ⟩ := 2−(Ls −1)/2 Q σj =±1 |σ⟩. Restricting TLs (x)
inv (S 1 ) yields the exact 2 × 2 physical transfer matrix
to Hphys
TLinv
(x)
s

1 1 + λLs
=
2 1 − λLs

!

1 − λLs
,
1 + λLs

whose exact eigenvalues are 1 (vacuum) and λLs = (tanh β)Ls (electric-flux sector, yielding
exact string tension σ(β) = − ln tanh β > 0).
1
Proof. Each single-link factor 1+x
(I + xσx ) has orthonormal eigenvectors √12 (1, ±1)T with eigenval-

ues 1 and λ = 1−x
= tanh β, establishing (1). For (2) on the closed ring S 1 , flipping an even number
1+x Q
of links preserves j σj whereas flipping an odd number reverses it; summing binomial weights of

even and odd parity gives ⟨ψ+ |TLs (x)|ψ+ ⟩ = 12 (1 + x)Ls + (1 − x)Ls /(1 + x)Ls = 12 (1 + λLs ) and
⟨ψ+ |TLs (x)|ψ− ⟩ = 12 (1 − λLs ). Exact SymPy verification at x = 1/2 (λ = 1/3, Suite 2) confirms
1
both the unprojected spectra {1 : 1, 13 : 2, 19 : 1} (Ls = 2) and {1 : 1, 13 : 3, 19 : 3, 27
: 1} (Ls = 3) and
1
1
the exact Gauss-law-invariant ring spectra {1 : 1, 9 : 1} (Ls = 2) and {1 : 1, 27 : 1} (Ls = 3).

3.2

Interface-Failure Counterexamples: Dropping Reflection Positivity or Volume Uniformity

Theorem 3.4 (Counterexample 1: Exponential Decay Without Reflection Positivity). Let Tsign =
T
∼ 2
diag(1/2, −1/3) on Ω⊥
0 = R (violating positivity T ≥ 0 of reflection positivity) and take f = (1, 2)
(w = (1, 4)). Then every individual mode decays exponentially (|λi | ≤ 1/2), yet
M0 = 5 > 0,

M1 = 1 ·

 1
1
5
+4· −
= − < 0,
2
3
6

M2 =

25
> 0.
36

Hence Euclidean OS positivity ⟨Θf, f ⟩ ≥ 0 fails at separation t = 1, and the real effective mass
meff (0) = − ln(M1 /M0 ) does not exist.
Theorem 3.5 (Counterexample 2: Positive Finite-Volume Gap Without Volume Uniformity).
1
Consider the family of reflection-positive transfer matrices TL = diag(1, 1 − L+2
) indexed by spatial
1
volume L ∈ N. For every finite volume L, the spectral gap 1 − λ1 (L) = L+2 > 0 is strictly positive
1
(giving mlat (L) = − ln(1 − L+2
) > 0). Yet for every uniform gap candidate ε > 0 (in Q or R),
−1
choosing L > ε yields 1 − λ1 (L) < ε, so the thermodynamic/continuum gap collapses to zero
(Figure 3a).

4

Contraction Composition Inequalities and Exact Scaling Obstructions

A central lesson of auditing the IR/LSI branch of the 4D Yang–Mills programme is separating
what functional-inequality perturbation and multiscale contraction do prove from where they hit
hard quantitative scaling walls.

4.1

Finite-State Holley–Stroock Perturbation, Dobrushin Contraction, and
Multiscale RG Telescoping

Theorem 4.1 (Exact Finite-State Holley–Stroock Poincaré Perturbation). Let µ = (µ0 , . . . , µn−1 )
be nonnegative weights on a finite state space {0, . . . , n − 1} with fixed symmetric nonnegative edge
10


conductances cij ≥ 0, satisfying the Poincaré inequality γ Varµ (f ) ≤ Eµ (f ) := i,j µi cij (fi − fj )2
with γ ≥ 0. Let wi ∈ [mmin , mmax ] (0 < mmin ≤ mmax ) be a strictly positive density tilt with
P
partition function Z := j wj µj > 0, and set νi := wi µi /Z. Then for every f : {0, . . . , n − 1} → R,
P

X
mmin
γ Varν (f ) ≤ Eν (f ) :=
νi cij (fi − fj )2 .
mmax
i,j

(2)

Proof. Let f¯µ := Eµ [f ], f¯ν := Eν [f ], and d := f¯ν − f¯µ . Expanding (fi − f¯µ )2 = (fi − f¯ν )2 + 2d(fi −
P
P
f¯ν ) + d2 and using i νi (fi − f¯ν ) = 0 gives the variational inequality Varν (f ) ≤ i νi (fi − f¯µ )2 .
Since νi = (wi /Z)µi ≤ (mmax /Z)µi and νi ≥ (mmin /Z)µi , we obtain
mmin
mmin
mmin
mmin mmax
γ Varν (f ) ≤
γ
Varµ (f ) =
γ Varµ (f ) ≤
Eµ (f ) ≤ Eν (f ).
mmax
mmax
Z
Z
Z
Remark 4.2 (Fixed-Conductance Dirichlet Form vs. Reversible Metropolis Double-Well Sharpness).
Note the distinction between fixed edge rates cij in (2) and reversible Metropolis rates aij (ν) :=
min(νi , νj ) ≤ νi cij . On the 4-cycle C4 with uniform base µi = 1/4 (γ(µ) = 4), double-well
barrier tilt w = (1, 1/M, 1, 1/M ) (M ≥ 1), and antisymmetric observable f = (1, 0, −1, 0), the
2
fixed-rate Dirichlet form (cij = 1 on edges) satisfies Eν (f )/ Varν (f ) = 2 + M
≥ 2 (strictly above
4
the lower bound M because outgoing jumps from the high-weight wells {0, 2} are not penalized
by the barrier). By contrast, for the ν-reversible Metropolis chain with edge conductances
aij (ν) = min(νi , νj ) = 2(M1+1) , we have Varν (f ) = MM+1 and EMetrop (f ) = M4+1 , attaining the exact
mmin
4
Holley–Stroock oscillation scaling EMetrop (f )/ Varν (f ) = M
=m
γ(µ) (SymPy Suite 3).
max
Theorem 4.3 (Dobrushin Neumann Contraction, Multiscale RG Telescoping, and Harmonic
Obstruction).
1. (Dobrushin Neumann-series bound) For any contraction rate α ∈ [0, 1) and any K ∈ N,
(1 − α)

K−1
X

αr = 1 − αK ,

r=0

K−1
X

αr ≤

r=0

1
.
1−α

2. (Multiscale RG telescoping) Let Ek , εk (k ∈ N) satisfy Ek+1 ≤ θEk + εk with θ ≥ 0. Then for
every K ∈ N,
EK ≤ θ E0 +
K

K−1
X

θK−1−k εk .

k=0

3. (Harmonic RG–Cauchy divergence obstruction) For every m ∈ N,
m −1
2X

1
m
≥ 1+ .
j
+
1
2
j=0

In particular, per-scale RG remainders decaying only as εk = O(1/k) cannot satisfy the
P
two-layer RG–Cauchy summability obligation OBL-CAUCHY ( k εk < ∞).
r
K
Proof. Part (1) telescopes (1 − α) K−1
r=0 α = 1 − α ≤ 1. Part (2) follows by induction on K:
multiplying the inductive hypothesis by θ ≥ 0 and adding εK shifts the exponent K − 1 − k to
K − k and appends θ0 εK . Part (3) follows by induction on m: splitting [0, 2m+1 − 1] into [0, 2m − 1]
1
1
and [2m , 2m+1 − 1], each of the 2m terms in the second block satisfies 2m +j+1
≥ 2m+1
, so the second
1
m
−(m+1)
block contributes at least 2 · 2
= 2.

P

11


4.2

Exact Holley–Stroock vs. 4D SU (N ) Asymptotic-Freedom Scaling Obstruction

Version 1 briefly noted that the geometric Ricci/LSI seed degrades to a Holley–Stroock bound
2
with exponential cost e−C/g , without quantifying why this breaks the continuum mass gap. We
now prove the exact quantitative obstruction theorem.
Theorem 4.4 (Holley–Stroock vs. 4D SU (N ) Asymptotic-Freedom Scaling Obstruction). Along
the four-dimensional SU (N ) (N ≥ 2) asymptotic-freedom trajectory [11, 20], the lattice spacing
scales at weak coupling g → 0+ as


2

2 −b1 /(2b0 )
a(g) ∼ Λ−1
exp −
YM (b0 g )

1 
,
2b0 g 2

b0 =

11N
.
48π 2

Define the critical barrier exponent
24π 2
1
=
.
2b0
11N

Ccrit (N ) :=

Suppose a lattice spectral-gap lower bound has Holley–Stroock form δHS (g) = c0 exp(−CHS /g 2 ) with
c0 > 0 and CHS > Ccrit (N ). Setting ∆C := CHS − Ccrit (N ) > 0 and x := 1/g 2 > 0, the exponential
ratio satisfies exp(−∆C x) ≤ (1 + ∆C x)−1 , and for every target physical gap floor η > 0 and every
x > c0 /(η∆C ),
c0
< η.
1 + ∆C x
Consequently, limg→0+ δHS (g)/(a(g)ΛYM ) = 0 exponentially in 1/g 2 (and super-polynomially in
2
2
g 2 : polynomial factors (b0 g 2 )b1 /(2b0 ) are overwhelmed by e−∆C /g ). Moreover, Ccrit (N ) is strictly
decreasing in N , with exact certified rational enclosures:
1076
26917
107669
1077
<
< Ccrit (2) <
<
,
100
2500
10000
100

717
35889
71779
718
<
< Ccrit (3) <
<
.
100
5000
10000
100

Proof. For x > c0 /(η∆C ), multiplying by ∆C > 0 yields c0 /η < ∆C x < 1 + ∆C x, whence
c0 /(1 + ∆C x) < η. Since ey ≥ 1 + y for all y ≥ 0, c0 e−∆C x ≤ c0 /(1 + ∆C x) < η. Strict monotonicity
Ccrit (N +1) < Ccrit (N ) follows immediately from 11(N +1) < 11(N +2) and 24π 2 > 0. The rational
enclosures follow directly from 31415/10000 < 314159265/108 < π < 314159266/108 < 31416/10000
(verified in both Lean 4 and SymPy; Figure 2a).
Proposition 4.5 (Flat-Cartan Sectional Flatness and Wilson Antipodal Hessian Negativity). Two
distinct geometric mechanisms clarify why global Bakry–Émery curvature bounds [1] on compact
lattice gauge spaces cannot bypass multiscale small-field/large-field localization at weak coupling:
1. (Cartan sectional flatness vs. positive Ricci) Let t ⊂ su(N ) be the Cartan subalgebra of traceless
diagonal matrices. For any X = diag(x1 , . . . , xN ) and Y = diag(y1 , . . . , yN ) in t, [X, Y ] =
XY − Y X = 0 entrywise, so the bi-invariant sectional curvature K(X, Y ) = 14 ∥[X, Y ]∥2
vanishes identically on every Cartan 2-plane. (Importantly, bi-invariant Ricci curvature on
SU (N ) remains strictly positive ∝ N along Cartan directions via non-commuting root vectors,
and O’Neill’s submersion formula [17] is non-decreasing on horizontal sectional curvatures, so
Cartan sectional flatness alone does not kill positive base Ricci curvature.)
2. (Wilson antipodal Hessian negativity) In the Bakry–Émery tensor RicM + Hess(SW ) for
the Wilson plaquette action, any fixed coupling-independent geometric Ricci lower bound
κ0 > 0 (such as the O(N ) bi-invariant Ricci bound on SU (N )) is overwhelmed at weak
coupling β ∼ 1/g 2 → ∞ by the non-convexity of the cosine potential Vβ (θ) = −β cos θ along a
Cartan/plaquette holonomy angle θ: at the antipodal configuration θ = π, Vβ′′ (π) = −β, giving
κ0 + Vβ′′ (π) = κ0 − β < 0
12

for every β > κ0


(e.g., κ0 = 3/4, β = 6 =⇒ κ0 − β = −21/4 < 0 for SU (3)). Thus fixed geometric Ricci
curvature cannot yield a globally positive Bakry–Émery bound uniformly at weak coupling;
reverting to a global Holley–Stroock oscillation bound immediately incurs the scaling obstruction
of Theorem 4.4.
(b) Prefactor-Coupled Koteck\'y--Preiss Region (D = 4)
8

Optimal KP threshold infα>0 [α + ln(8e) + ln(1 + C0/α)]
Fixed α = 1 threshold 1 + ln(8e) + ln(1 + C0)
Entropy-only bound ln(8e) ≈ 3.0794 (insufficient)
v1 crude ln(512) ≈ 6.2383 (wasted margin)
Certified KP convergence region
Positive entropy margin yet KP fails

0

Required exponential decay rate κ

Log physical-gap envelope ln(δHS(g)/(a(g)ΛYM))

(a) Holley-Stroock vs. Asymptotic-Freedom Obstruction

−20
−40
−60
−80
−100
−120
−140

Continuum survival threshold (0)
SU(2): CHS = 12 > Ccrit ≈ 10.77 (collapse)
SU(3): CHS = 10 > Ccrit ≈ 7.18 (collapse)
SU(3): CHS = 15 ≫ Ccrit (rapid collapse)

2.5

5.0

7.5

10.0

12.5

7
6
5

Counterexample
(C0 = 3, r = 1/2)

4
3

15.0

Inverse squared coupling x = 1/g2

17.5

20.0

0

1

2

3

4

5

Polymer activity prefactor C0

6

7

8

Figure 2: Quantitative obstruction boundaries. (a) Holley–Stroock vs. 4D SU (N ) asymptoticfreedom scaling collapse for CHS > Ccrit (N ) (Theorem 4.4). (b) Prefactor-coupled Kotecký–
Preiss feasibility boundary κKP (C0 ) = inf α>0 [α + ln(8e) + ln(1 + C0 /α)] in D = 4 versus the
insufficient entropy-only threshold ln(8e) ≈ 3.07944 and explicit counterexample (C0 = 3, r = 1/2)
(Theorem 6.1).

5

Hypercubic Symmetry Selection Rules, Gauge-Variant Scope
Boundary, and General-D Harmonic Projections

We resolve the notational overloading, random-sampling weakness, and scope overclaim of Version 1’s symmetry section. Throughout, D ≥ 2 denotes spacetime dimension and ∆ ∈ {4, 6} denotes
classical operator scaling dimension. The hypercubic symmetry group is the hyperoctahedral group
WD = {±1}D ⋊ SD of order 2D D!, with orientation-preserving subgroup WD+ := WD ∩ SO(D) of
order 2D−1 D!. We situate our results explicitly in the classical lattice-renormalization framework
of Wilson [22], Symanzik [21], and Lüscher–Weisz [16]: the absence of gauge-invariant marginal
O(4)-breaking counterterms is a foundational symmetry principle of hypercubic lattice gauge
theory; our contribution here is an exact, machine-verified algebraic proof across all D ≥ 2 paired
with an exact rational counterexample delineating the precise boundary where gauge-invariance
and locality become indispensable.

5.1

Exact WD -Invariant Uniqueness on Sym2 (Λ2 RD ) for All D ≥ 2

2 RD ) Across All D ≥ 2). Let D ≥ 2
Theorem 5.1 (Exact WD -Invariant Uniqueness on Sym2 (Λ
D
and let BD := {(µ, ν) : 0 ≤ µ < ν < D} index the 2 basis bivectors Fµν of Λ2 RD . Let
C : BD × BD → F be any symmetric bilinear coefficient array (in an ordered field F, e.g. Q or R)
invariant under WD :

1. (Sign-flip elimination) For every a =
̸ b ∈ BD , there exists a coordinate ρ ∈ {0, . . . , D − 1} in
the symmetric difference a△b; invariance under the single-axis reflection sρ forces C(a, b) =
−C(a, b), hence C(a, b) = 0.
2. (Permutation equalization) Transitivity of coordinate transpositions on BD forces C(a, a) = c0
for a single scalar c0 ∈ F independent of a ∈ BD .
13


3. (Empty O(D)-breaking quotient for every D ≥ 2) Consequently, for every spacetime dimension
D ≥ 2 (including both D = 4 and D = 6),
dim Sym2 (Λ2 RD )

W D

= dim Sym2 (Λ2 RD )

spanned by the O(D)-invariant Euclidean norm
dimension is 0.

O(D)

= 1,

2
µ<ν Fµν , so the O(D)-breaking quotient

P

4. (D = 4 orientation-preserving refinement) In D = 4, under W4+ (order 192) the invariant
P
2 and the topological ε-pseudoscalar E(F ) =
space has dimension 2, spanned by µ<ν Fµν
F01 F23 − F02 F13 + F03 F12 . Because E(F ) is already SO(4)-invariant (and changes sign under
any single-axis reflection s0 ∈ W4 \ W4+ ), the SO(4)-breaking quotient under W4+ is also
2 − 2 = 0.
Proof. For (1), if a = {µ, ν} and b = {α, β} are distinct two-element subsets, then a△b ̸= ∅.
Choosing ρ ∈ a△b, the reflection sρ flips the sign of exactly one of Fa , Fb , so sρ (Fa Fb ) = −Fa Fb ,
giving 2C(a, b) = 0 =⇒ C(a, b) = 0. For (2), if a and b share an index, a single coordinate
transposition swaps a to b; if a ∩ b = ∅, passing through the intermediate pair c = {a1 , b2 } requires
two transpositions. Thus C(a, b) = c0 δab , which is O(D)-invariant. For (4), s0 negates F01 , F02 , F03
while fixing F12 , F13 , F23 , giving E(s0 F ) = −E(F ), whereas every even sign flip (e.g. s0 s1 ) fixes E.
Independently, exact rational group-averaging projectors over Q in src/exact_verify.py (Suite 4)
confirm rank(PW4 ) = 1 and rank(PW + ) = 2 on dim 21 (D = 4), and exact generator-kernel nullity
4
1 on dim 120 (D = 6), with zero random sampling.

5.2

Non-Empty ∆ = 6 Quotient in D = 4 and Gauge-Variant ∆ = 4 Scope
Boundary

Why did Version 1 contrast “quotient = 0” with “quotient = 1”? The genuine contrast is
not spacetime dimension D = 4 versus D = 6 (Theorem 5.1 proves both have quotient 0 on
Sym2 (Λ2 RD )!), but operator scaling dimension ∆ = 4 versus ∆ = 6 within fixed spacetime
dimension D = 4. Furthermore, even at ∆ = 4 in D = 4, W4 -invariance alone does not eliminate
O(4)-breaking operators once gauge invariance is dropped. We prove both facts using a single
exact rational orthogonal rotation in SO(4, Q).
Theorem 5.2 (∆ = 6 Anisotropy and Gauge-Variant ∆ = 4 Scope-Boundary Counterexample).
Consider the exact rational Pythagorean matrix
3/5 −4/5 0 0
4/5 3/5 0 0


R := 
 ∈ SO(4, Q)
 0
0
1 0
0
0
0 1




(RT R = I4 , det R = 1).

1. (Non-empty ∆ = 6 anisotropic quotient in D = 4) On Sym4 (R4 ) (dim = 74 = 35, governing
∆ = 6 quartic derivative/momentum operators), the exact rational group-averaging projector
P
over all 384 elements of W4 has rank 2 (spanned by (p2 )2 and Q4 (p) = 3µ=0 p4µ ), whereas
dim(Sym4 (R4 ))O(4) = 1. Explicitly, for p = (1, 0, 0, 0)T , Q4 (p) = 1 while Q4 (Rp) = (3/5)4 +
337
(4/5)4 = 625
̸= 1, confirming an O(4)-breaking quotient of dimension 2 − 1 = 1.


2. (Gauge-variant ∆ = 4 counterexample) Let Mµν := ∂µ Aν and consider the classical dimension∆ = 4, gauge-variant quadratic operator
Ogv (M ) :=

3
X

2
Mµµ
=

µ=0

3
X

(∂µ Aµ )2 .

µ=0

Then Ogv is strictly W4 -invariant (every axis sign-flip acts as Mµµ 7→ ε2µ Mµµ = Mµµ , and every
coordinate permutation merely reindexes the sum), yet strictly breaks O(4): for M = e0 ⊗ e0 ,
14


′ = 9/25, M ′ = 16/25, M ′ = M ′ = 0,
Ogv (M ) = 1, whereas for M ′ = RM RT we have M00
11
22
33
giving
 9 2  16 2
337
Ogv (RM RT ) =
+
=
̸= 1 = Ogv (M ).
25
25
625

Corollary 5.3 (Scoped Local Algebraic Triangular Mixing). Let Z4←6 be a linear counterterm
map from ∆ = 6 operators to ∆ = 4 operators. The triangular mixing inclusion Z4←6 (O6W4 ,aniso ) ⊆
{O(4)-invariant ∆ = 4} holds conditionally on: (i) locality of the counterterm expansion (H-LOC),
and (ii) exact gauge invariance (or Slavnov–Taylor/Ward covariance excluding gauge-variant
operators such as Ogv ) together with W4 -covariance of the RG blocking map. Version 1’s description
of this inclusion as “load-free” is therefore formally retracted; Node 8 (OBL-LOC) is an irreducible
obligation in GYM .

5.3

General-D Hypercubic Harmonic Projection and Closed-Form L2 (S D−1 )
Norm

Theorem 5.4 (General-D Hypercubic Harmonic and Exact L2 (S D−1 ) Norm). For every spacetime
P
PD
4
4
2 2
D
2
2
dimension D ≥ 2, let hD,c (p) := D
µ=1 pµ − c(p ) ∈ Sym (R ) where p =
µ=1 pµ .
1. (Exact Laplacian and unique harmonic coefficient) The Euclidean Laplacian satisfies
∆hD,c (p) = 12 − 4(D + 2)c p2 .


Hence hD,c is harmonic (equivalently orthogonal to constants in L2 (S D−1 )) if and only if
c = cD :=

3
.
D+2

In particular, c4 = 12 (correcting Version 1’s initial D = 3 value c3 = 35 , which in D = 4
1
produces non-zero spherical mean ⟨h4,3/5 , 1⟩S 3 = 12 − 35 = − 10
and non-zero Laplacian
12 2
∆h4,3/5 = − 5 p ).
2. (Exact closed-form spherical norm) With respect to the normalized uniform probability measure
on the unit sphere S D−1 , the harmonic hD := hD,cD has exact squared norm
∥hD ∥2L2 (S D−1 ) =

24(D − 1)
.
(D + 2)2 (D + 4)(D + 6)

(3)

Proof. Differentiating termwise gives ∂µ2 (p4µ ) = 12p2µ and ∂µ2 ((p2 )2 ) = ∂µ (4pµ p2 ) = 4p2 + 8p2µ .
P
Summing over µ = 1, . . . , D yields ∆( µ p4µ ) = 12p2 and ∆((p2 )2 ) = (4D + 8)p2 = 4(D + 2)p2 ,
3
establishing (1). For (2), standard spherical moments on S D−1 give E[p4µ ] = D(D+2)
, E[p8µ ] =
P
105
9
3
4 4
4
D(D+2)(D+4)(D+6) , and E[pµ pν ] = D(D+2)(D+4)(D+6) (µ ̸= ν). Hence E[ µ pµ ] = D+2 = cD , and
 3 2
105D + 9D(D − 1)
−
D(D + 2)(D + 4)(D + 6)
D+2
(9D + 96)(D + 2) − 9(D + 4)(D + 6)
24(D − 1)
=
=
.
(D + 2)2 (D + 4)(D + 6)
(D + 2)2 (D + 4)(D + 6)

∥hD ∥2L2 (S D−1 ) =

1
16
1
32
1
Evaluating (3) gives 32
(D = 2), 525
(D = 3), 40
(D = 4), 1617
(D = 5), and 64
(D = 6), all
independently verified in Lean 4 and SymPy (Table 3).

15


Table 3: Exact rational invariants and hypercubic harmonic norms across dimensions (Lean 4 +
SymPy Suite 4–5).
Spacetime D

dim Sym2 (Λ2 RD )

dim(·)WD

O(D)-quotient (∆ = 4)

3
cD = D+2

∥hD ∥2L2 (S D−1 )

2
3
4
5
6

1
6
21
55
120

1
1
1 (2 under W4+ )
1
1

0
0
0 (1 at ∆ = 6)
0
0

3/4
3/5
1/2
3/7
3/8

1/32
16/525
1/40
32/1617
1/64

6

Prefactor-Coupled Kotecký–Preiss Verification and Large-Field
Log-Power Trichotomy

6.1

Complete Prefactor-Coupled Kotecký–Preiss Sufficiency and PositiveMargin Failure

Recall that Kotecký and Preiss [15] guarantee absolute convergence of a polymer cluster expansion
P
′
with test weight a(γ) = α|γ| (α > 0) whenever γ ′ ̸∼γ |z(γ ′ )|ea(γ ) ≤ a(γ) for every polymer γ. For
connected site polymers on ZD incompatible upon sharing a site, each site x ∈ γ belongs to at most
′
aD (n) connected clusters of size n. By Klarner’s bound [14], aD (n) ≤ (2De)n . If |z(γ ′ )| ≤ C0 e−κ|γ |
with prefactor C0 > 0, then summing over all x ∈ γ and all sizes n ≥ 1 reduces the KP condition
P
n
−(κ−α) .
to C0 ∞
n=1 r ≤ α where r := (2De)e
Theorem 6.1 (Prefactor-Coupled Kotecký–Preiss Criterion, Animal Certificates, and Counterexample). Let C0 > 0, α > 0, and r = (2De)e−(κ−α) ∈ [0, 1).
1. (Exact prefactor-coupled sufficiency) If
r ≤

α
α + C0

⇐⇒

then for every finite truncation N ≥ 1, C0


κ ≥ α + ln(2De) + ln 1 +
PN

n=1 r

n ≤ α, and hence C

0

C0 
,
α

P∞

(4)

n=1 r

n ≤ α.

2. (Positive entropy margin alone is insufficient) Setting r = 12 ∈ (0, 1) (strictly positive entropy
margin κ − α > ln(2De)), α = 1, and C0 = 3 yields C0 r = 32 > 1 = α, violating the KP
criterion already at polymer size n = 1 (Figure 2b).
3. (Exact D = 4 animal counts and corrected growth threshold) Exhaustive BFS enumeration in
Z4 gives exact rooted nearest-neighbor site-animal counts
a4 (1) = 1,

a4 (2) = 8,

a4 (3) = 84,

a4 (4) = 936,

all strictly below (217/10)n < (8e)n . Exact rational series enclosures certify
21747
10873
= 21.746 < 8e < 21.747 =
,
500
1000
15397
6159
= 3.0794 < ln(8e) = 1 + 3 ln 2 < 3.0795 =
,
5000
2000
correcting Version 1’s 3.078 rounding error and confirming that Version 1’s crude constant
Canim = 512 exceeds 8e by a factor > 23 (wasting > 3.158 in decay-rate margin).
N −1 k
C0 r
n
Proof. For (1), since α/(α + C0 ) < 1, Theorem 4.3(1) yields C0 N
n=1 r = C0 r
k=0 r ≤ 1−r .
C0 r
α
The condition r ≤ α+C
rearranges to r(α + C0 ) ≤ α ⇐⇒ C0 r ≤ α(1 − r) ⇐⇒ 1−r
≤ α. Part (2)
0
is immediate arithmetic. Part (3) is certified in src/exact_verify.py (Suite 6) via exact BFS
P
1
and positive-term rational Taylor bounds for e and ln 2 = 2 ∞
k=0 (2k+1)32k+1 .

P

16

P


6.2

Exact Large-Field Log-Power Trichotomy

In Balaban’s multiscale large-field suppression estimates [2], the large-field suppression exponent
takes the log-power form p0 (ḡ) = (A0 ln ḡ −2 )p∗ with A0 > 0, p∗ > 0, rather than the erroneous
inverse-power law c/ḡ 2 assumed in Version 1’s initial draft. Letting ℓ := ln(ḡ −2 ) > 0 (for ḡ ∈ (0, 1)),
the target polynomial suppression bound e−p0 (ḡ) ≤ ḡ m = e−(m/2)ℓ is equivalent to (A0 ℓ)p∗ ≥ (m/2)ℓ.
Theorem 6.2 (Exact Large-Field Log-Power Trichotomy and Non-Uniformity in m). Let A0 > 0,
m > 0, and ℓ = ln(ḡ −2 ) > 0.
1. (Critical case p∗ = 1) A0 ℓ ≥ (m/2)ℓ holds for all ℓ > 0 iff A0 ≥ m/2, and fails for all ℓ > 0
when A0 < m/2.
2. (Sublinear failure p∗ < 1, exhibited at p∗ = 1/2) The inequality (A0 ℓ)1/2 ≥ (m/2)ℓ (squared
form A0 ℓ ≥ (m/2)2 ℓ2 ) strictly fails for every ℓ > 4A0 /m2 (i.e., throughout the entire weakcoupling limit ḡ → 0+ ).
3. (Superlinear exponent-dependent onset p∗ > 1) For p∗ = 2, (A0 ℓ)2 ≥ (m/2)ℓ ⇐⇒ ℓ ≥
m
ℓ∗ (m) := 2A
2 . More generally, for any integer p∗ = k + 2 ≥ 2 and any fixed coupling
0

k+1
threshold ℓ0 > 0, choosing m = 2(Ak+2
+ 1) yields (A0 ℓ0 )k+2 < (m/2)ℓ0 . Thus no single
0 ℓ0
weak-coupling threshold provides uniform super-polynomial suppression across all m > 0
(Figure 3b).

Proof. Part (1) divides by ℓ > 0. For (2), multiplying ℓ > 4A0 /m2 by m2 ℓ/4 > 0 gives A0 ℓ <
(mℓ/2)2 . For (3), at p∗ = 2 dividing by A20 ℓ > 0 yields the exact equivalence; for general k ≥ 0,
k+1
k+2
substituting m = 2(Ak+2
+ 1) gives (m/2)ℓ0 = Ak+2
+ ℓ0 > (A0 ℓ0 )k+2 .
0 ℓ0
0 ℓ0
(b) Large-Field Log-Power Trichotomy (A0 = 2, m = 8)

(a) RP Monotone Effective Mass vs. Volume Collapse

Effective mass / lattice gap

1.0
0.8

Monotone decrease
(Cauchy-Schwarz
log-convexity)

0.6
0.4
0.2
0.0

0

2

4

6

8

Euclidean separation t (or volume index L)

Target (m/2) ℓ (m = 8)
p * = 1/2 < 1: fails for all ℓ > 4A0/m2 = 1/8
p * = 1: fails globally (A0 = 2 < m/2 = 4)
p * = 2 > 1: holds iff ℓ ≥ ℓ * = m/(2A02) = 1

30

Large-field suppression exponent p0(g)̄

RP transfer matrix meff(t) = −ln(Mt + 1/Mt)
Exact spectral gap mlat = −ln(3/4) ≈ 0.2877
Volume collapse mlat(L) = −ln(1 − L +1 2 ) → 0

25
20
15
10

0

10

Onset ℓ * = 1

5
0

1

2

3

4

Log inverse coupling ℓ = ln(g−̄ 2)

5

6

Figure 3: (a) Monotone effective mass meff (t) ↘ − ln(3/4) for a reflection-positive transfer matrix
1
(Theorem 3.2) contrasted with the finite-volume spectral collapse family mlat (L) = − ln(1− L+2
)→
p
0 (Theorem 3.5). (b) Large-field log-power trichotomy (A0 ℓ) ∗ vs. (m/2)ℓ at A0 = 2, m = 8 across
p∗ ∈ {1/2, 1, 2} showing the exact onset ℓ∗ = 1 (Theorem 6.2).

7

Machine Verification Architecture, Theorem-to-Lean Audit
Map, and Reproducibility

All Tier S1 and Tier S2 algebraic, combinatorial, spectral, and obstruction cores are independently
machine-verified in two complementary formal systems:

17


1. Standalone
zero-Mathlib
Lean
4.36.0:
Four modular library files
(LedgerCalculus.lean,
TransferMatrixAndGap.lean,
SymmetryAndHarmonic.lean,
KPLargeFieldObstructions.lean)
plus
AuditAxioms.lean,
compiled
with
-DwarningAsError=true, zero external packages, zero sorry, zero warnings, and zero
native_decide. All 64 audited headline declarations depend strictly on standard Lean 4
axioms within [propext, Classical.choice, Quot.sound].
2. AST-Audited Zero-Float Exact Python/SymPy: src/ast_zero_float_audit.py statically enforces zero floating-point/complex literals, zero float()/evalf() calls, and zero
floating-point module imports across src/ and tests/. All 7 exact verification suites in
src/exact_verify.py and all 8 tests in tests/test_exact_verify.py pass under pytest
-W error.
Table 4 provides the complete cross-reference between paper theorems, Lean 4 declarations,
and exact Python verification suites.
Reproducibility Commands. The complete code, Lean 4.36.0 proofs, exact Python verification
suite, figure generator, and CI workflow are archived under the MIT license at https://github.c
om/lluiseriksson/ym-audited-ledger-architecture-v2 (release tag v1.0.1):
lake build
lake env lean -DwarningAsError=true lean/AuditAxioms.lean
python3 src/ast_zero_float_audit.py
python3 src/exact_verify.py
pytest -W error -v
python3 scripts/generate_figures.py

8

Honest Scope, Limitations, and Open Continuum Obligations

We state the epistemic boundaries of this work without ambiguity:
1. 4D Continuum SU (N ) Yang–Mills Remains Open: Nothing in this manuscript proves
existence, non-triviality, or a positive mass gap ∆phys > 0 for four-dimensional continuum
SU (N ) Yang–Mills theory. All seven foundational analytical bridge obligations in Table 2
(Nodes 5–11) remain open analytical problems.
2. Lean vs. Analytic Scope: Our standalone zero-Mathlib Lean 4.36.0 formalization certifies the complete algebraic, combinatorial, DAG-theoretic, finite-dimensional ordered-field
spectral, Holley–Stroock, representation-theoretic, harmonic, Kotecký–Preiss geometric-series,
log-power, and rational scaling-bracket cores. Transcendental logarithms/exponentials appearing in asymptotic-freedom expressions (a(g), ln(8e), meff (t) = − ln(Mt+1 /Mt )) are proved
analytically in the text and enclosed by exact rational series bounds in Python/SymPy and
Lean 4.
3. Canonical Historical Sibling Index: For archival traceability of the broader conditional
programme referenced in Version 1, Table 5 maps the programme pillars exclusively to their
canonical AIRR.SCIENCE records. None of the Tier S1 or Tier S2 proofs in Sections 2–6 depend
on these external records.

References
[1] Dominique Bakry and Michel Émery. Diffusions hypercontractives. Séminaire de Probabilités
XIX, 1123:177–206, 1985.
18


Table 4: Complete theorem-to-Lean 4.36.0 (64 audited declarations) and zero-float Python verification map.
Paper Result

Lean Module

Audited Headline Lean Declarations

Python
Suite

Thm 2.4–2.6

LedgerCalculus

Suite 1

Thm 2.7

LedgerCalculus

Thm 3.1–3.2

TransferMatrixAndGap

Thm 3.4–3.5

TransferMatrixAndGap

Thm 4.1–4.3

TransferMatrixAndGap

Thm 4.4,
Prop 4.5

KPLargeFieldObstructions

Thm 5.1–5.2

SymmetryAndHarmonic

Thm 5.4

SymmetryAndHarmonic

Thm 6.1–6.2

KPLargeFieldObstructions

dag_antisymmetric, openLoad_monotone, openLoad_
idempotent, unconditional_iff_all_resolved,
soundness_conditional_assembly, discharge_
closes_iff_covers_loads, branch_disjunction_
closure, window_collapse_under_composition,
continuum_incompatible_with_window (+9 helpers)
ym_acyclic, ym_finite_volume_discharged, ym_
local_symmetry_discharged, ym_continuum_target_
not_closed, ym_target_requires_locality_ward, ym_
target_discharge_requires_core_bridges
QVal.instOrdFieldQVal, bernoulli_pow_ge, finSum_
cauchy_schwarz, transfer_matrix_exponential_
decay, transfer_matrix_gap_sharpness, transfer_
matrix_converse_eigenvalue_bound, effective_
mass_moment_log_convexity, effective_mass_
monotone_ratio
QVal.non_rp_signed_transfer_counterexample,
QVal.finite_volume_spectral_collapse_
counterexample
holley_stroock_finite_poincare_perturbation,
multiscale_rg_telescoping_bound, dobrushin_
neumann_geometric_contraction, rg_cauchy_
harmonic_divergence_obstruction
holley_stroock_vs_asymptotic_freedom_
obstruction, suN_asymptotic_freedom_threshold_
rational_bracket, suN_critical_threshold_
strictly_decreasing, flat_cartan_zero_curvature_
obstruction, wilson_hessian_bakry_emery_
negativity_obstruction
bivector_distinct_has_separating_coord, wD_sign_
flip_eliminates_cross_terms, wD_permutation_
equalizes_diagonals, wD_sym2_lambda2_unique_
invariant_line, w4_reflection_kills_epsilon_
pseudoscalar, pythR_is_orthogonal, w4_sym4_
anisotropic_quotient_nonempty, gauge_variant_
dim4_breaks_O4_counterexample, gauge_variant_
dim4_is_sign_flip_invariant
hypercubic_harmonic_laplacian_general_D,
hypercubic_harmonic_unique_coeff, hypercubic_
harmonic_d4_d3_and_v1_defect, hypercubic_
harmonic_sphere_L2_norm_exact, hypercubic_
harmonic_L2_norm_values
kp_prefactor_coupled_sufficiency, kp_positive_
entropy_margin_insufficient_counterexample, kp_
d4_site_animal_klarner_certificates, log_power_
trichotomy_p_eq_1, log_power_trichotomy_p_half_
fails_weak_coupling, log_power_trichotomy_p_two_
onset, log_power_no_uniform_superpolynomial_
threshold

19

Suite 1

Suite 2

Suite 2

Suite 3

Suite 3

Suite 4

Suite 5

Suites 6–7


Table 5: Canonical AIRR.SCIENCE index of historical sibling programme records mapped in Table 2.
Programme Role

Canonical ARR ID

Canonical URL

Pillar 1: Terminal KP block
(source-mapped)
Pillar 2: Clustering / mass gap +
OS0/2/3/4
Pillar 3: Symanzik / anisotropy /
insertions
Pillar 4: OS1 via Jacobian-free
Ward
IR/LSI consolidation ((H-CA)win )

ARR-2026-11MS45KY8Q8YTSN6

https://airr.science/papers/ARR-2026-11MS45K
Y8Q8YTSN6/
https://airr.science/papers/ARR-2026-4P13YY8
RKA84FRBQ/
https://airr.science/papers/ARR-2026-2BNVY39
1BQ9A5VM6/
https://airr.science/papers/ARR-2026-2A2CRNR
PDC9WCRDQ/
https://airr.science/papers/ARR-2026-7APPCT8
GM198ERNP/
https://airr.science/papers/ARR-2026-1P88SB3
4HC8V492J/
https://airr.science/papers/ARR-2026-70T922K
Q6294MT24/
https://airr.science/papers/ARR-2026-5FCQWZC
9RM9TF9DV/
https://airr.science/papers/ARR-2026-3TG8KQ8
WTF9M4SP7/
https://airr.science/papers/ARR-2026-0S1R9TE
N1580VT82/
https://airr.science/papers/ARR-2026-6XR934X
YNJ9V1B0P/

Continuum capstone (Two-layer
RG–Cauchy)
RG–Cauchy summability
((H-CAUCHY))
Balaban–Dimock structural
package
Uniform LSI conditional reduction
DLR-uniform LSI / gap
(windowed)
This paper (Audited Proof-Ledger
v2)

ARR-2026-4P13YY8RKA84FRBQ
ARR-2026-2BNVY391BQ9A5VM6
ARR-2026-2A2CRNRPDC9WCRDQ
ARR-2026-7APPCT8GM198ERNP
ARR-2026-1P88SB34HC8V492J
ARR-2026-70T922KQ6294MT24
ARR-2026-5FCQWZC9RM9TF9DV
ARR-2026-3TG8KQ8WTF9M4SP7
ARR-2026-0S1R9TEN1580VT82
ARR-2026-6XR934XYNJ9V1B0P

[2] Tadeusz Bałaban. Large field renormalization. II. localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122:355–392, 1989.
[3] Roland L. Dobrushin. The description of a random field by means of conditional probabilities
and conditions of its regularity. Theory of Probability and Its Applications, 13(2):197–224,
1968.
[4] Lluis Eriksson. Conditional continuum limit of 4d SU (Nc ) Yang–Mills theory via two-layer
architecture, RG-Cauchy uniqueness, and step-scaling confinement. AIRR.SCIENCE record
ARR-2026-1P88SB34HC8V492J, 2026.
[5] Lluis Eriksson. Exponential clustering and mass gap for four-dimensional SU (N ) lattice
Yang–Mills theory via Balaban’s renormalization group and multiscale correlator decoupling.
AIRR.SCIENCE record ARR-2026-4P13YY8RKA84FRBQ, 2026.
[6] Lluis Eriksson. Irrelevant operators, anisotropy bounds, and operator insertions in
Balaban’s RG for 4d SU (N ) lattice Yang–Mills. AIRR.SCIENCE record ARR-20262BNVY391BQ9A5VM6, 2026.
[7] Lluis Eriksson. RG-Cauchy summability for blocked observables in 4d lattice Yang–Mills theory
via Balaban’s renormalization group. AIRR.SCIENCE record ARR-2026-70T922KQ6294MT24,
2026.
[8] Lluis Eriksson.
Rotational symmetry restoration and the Wightman axioms for
four-dimensional SU (N ) Yang–Mills theory.
AIRR.SCIENCE record ARR-20262A2CRNRPDC9WCRDQ, 2026.
[9] Lluis Eriksson. A source-mapped terminal KP bound and a conditional Clay checklist for the 4D
SU (N ) Yang–Mills programme. AIRR.SCIENCE record ARR-2026-11MS45KY8Q8YTSN6,
2026.
[10] Lluis Eriksson. Spectral gap and thermodynamic limit for SU (N ) lattice Yang–Mills theory
via log-Sobolev inequalities and complete analyticity. AIRR.SCIENCE record ARR-20267APPCT8GM198ERNP, 2026.

20


[11] David J. Gross and Frank Wilczek. Ultraviolet behavior of non-Abelian gauge theories.
Physical Review Letters, 30(26):1343–1346, 1973.
[12] Richard Holley and Daniel Stroock. Logarithmic Sobolev inequalities and stochastic Ising
models. Journal of Statistical Physics, 46:1159–1194, 1987.
[13] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. In The Millennium Prize
Problems, pages 129–152. Clay Mathematics Institute and American Mathematical Society,
2006.
[14] David A. Klarner. Cell growth problems. Canadian Journal of Mathematics, 19:851–863,
1967.
[15] Roman Kotecký and David Preiss. Cluster expansion for abstract polymer models. Communications in Mathematical Physics, 103(3):491–498, 1986.
[16] Martin Lüscher and Peter Weisz. On-shell improved lattice gauge theories. Communications
in Mathematical Physics, 97:59–77, 1985.
[17] Barrett O’Neill. The fundamental equations of a submersion. Michigan Mathematical Journal,
13(4):459–469, 1966.
[18] Konrad Osterwalder and Robert Schrader. Axioms for Euclidean Green’s functions. II.
Communications in Mathematical Physics, 42(3):281–305, 1975.
[19] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[20] H. David Politzer. Reliable perturbative results for strong interactions? Physical Review
Letters, 30(26):1346–1349, 1973.
[21] Kurt Symanzik. Continuum limit and improved action in lattice theories. I. principles and ϕ4
theory. Nuclear Physics B, 226(1):187–204, 1983.
[22] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

21

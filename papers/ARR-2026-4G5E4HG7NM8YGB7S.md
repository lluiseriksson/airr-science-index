# Typed Contract Calculus for Recoverability-Rate-Power Pipelines: Soundness, Complete Failure-Mode Taxonomy, Convention-Drift Geometry, and Exact Finite-Dimensional Witnesses

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4G5E4HG7NM8YGB7S/](https://airr.science/papers/ARR-2026-4G5E4HG7NM8YGB7S/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4G5E4HG7NM8YGB7S/ARR-2026-4G5E4HG7NM8YGB7S-v2.pdf](https://airr.science/papers/ARR-2026-4G5E4HG7NM8YGB7S/ARR-2026-4G5E4HG7NM8YGB7S-v2.pdf)
- **AIRR Identifier:** `ARR-2026-4G5E4HG7NM8YGB7S` (`v2`) · **Date:** `2026-12-09` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, typed contract calculus, quantum conditional mutual information, Fawzi-Renner recoverability, Petz recovery map, coherence-loss envelopes, Lindblad semigroups, operator logarithm stability, thermodynamic maintenance power, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20264g5e4hg7nm8ygb7s.v2](https://n2t.net/ark:/77985/a1arr20264g5e4hg7nm8ygb7s.v2)

## How to Cite

> Lluis Eriksson (2026). Typed Contract Calculus for Recoverability-Rate-Power Pipelines: Soundness, Complete Failure-Mode Taxonomy, Convention-Drift Geometry, and Exact Finite-Dimensional Witnesses. AIRR.SCIENCE, ARR-2026-4G5E4HG7NM8YGB7S (v2). https://airr.science/papers/ARR-2026-4G5E4HG7NM8YGB7S/

```bibtex
@article{arr_2026_4g5e4hg7nm8ygb7s,
  author  = {Lluis Eriksson},
  title   = {{Typed Contract Calculus for Recoverability-Rate-Power Pipelines: Soundness, Complete Failure-Mode Taxonomy, Convention-Drift Geometry, and Exact Finite-Dimensional Witnesses}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4G5E4HG7NM8YGB7S (v2)},
  url     = {https://airr.science/papers/ARR-2026-4G5E4HG7NM8YGB7S/},
}
```

## Abstract

We construct a self-contained mathematical contract calculus for four-layer quantum-information pipelines linking (i) static conditional mutual information (CMI) decay across shielded tripartitions, (ii) approximate quantum Markov recoverability, (iii) coherence-loss rate envelopes under finite-dimensional Lindblad semigroups, and (iv) thermodynamic maintenance power bounds. Upgrading v1 of ARR-2026-4G5E4HG7NM8YGB7S, we audit and formally repair every structural defect in v1 and close the previously missing analytical bridge between static recoverability and dynamical rates: (1) Epistemic Contract Calculus & Guarded Semantics (Theorems 2.3-2.5): a four-level bounded distributive epistemic lattice with DAG composition soundness, monotone tag propagation, Contrapositive Unique-Failure Localization, guarded extended-real maintenance subtraction eliminating infinity-minus-infinity, and a formal Empty-Domain Contradiction Theorem retracting v1 Corollary 5.4; (2) Convention-Drift Group & Certified Static Lane (Theorems 3.2-3.7): exact scaling c_FR(b_E, b_I; p) = (p/2)(ln b_I / ln b_E) locked to nats (b = e) and squared fidelity (p = 2, c_FR = 1), correcting v1 Appendix A's root-fidelity constant from 2 to 1/2; sharp exponential-fidelity bounds; an exact 16-dimensional non-commuting HJPW witness (I = 0, Petz residual = 0); and analytically certified commuting (q = 1/5, w = 0..12) and non-commuting (f_0 = 4/5, w = 1..4) shielded collar families; (3) Six-Mode Failure Taxonomy (Theorems 4.2-4.7): explicit finite-dimensional witnesses proving logical independence of every clause (diagonal-floor divergence kappa^up = +infinity, non-covariant sign reversal, d = 4 DFS zero floor despite full rank and fixed-point separation, fixed-delta refutation of unqualified BATO-LAW, d = 3 directionality spread kappa^up / kappa^down > 115.3 > 100 at lambda_min = 1/10, and empty-domain/convention-drift contradictions); and (4) Closed Recoverability-Rate-Power Bridge (Theorems 4.8, 5.1-5.5): under full-rank regularity rho >= lambda_min I and Weyl-inherited proximity eta < lambda_min, we prove the dimension-free operator-logarithm modulus Delta_rate(L, lambda_min, eta) = 2 ||L||_{1->1} [eta ln(1/lambda_min) + ln(lambda_min/(lambda_min - eta))], yielding two-sided rate inheritance, envelope transfer kappa_trans^down(epsilon), zero- and fixed-tolerance power floors, and a half-retention threshold. No claim is made regarding the Clay Yang-Mills mass gap; the operational and closed-Hamiltonian tracks are formally disjoint. All 55 headline declarations are machine-checked in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, axioms strictly within [propext, Classical.choice, Quot.sound]), paired with an AST-audited zero-float exact rational/SymPy suite (6 suites, 7/7 pytest -W error) in public MIT repository lluiseriksson/typed-contract-recoverability-power-v2 (tag v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-4G5E4HG7NM8YGB7S v2 [Quantum Physics] 9 Dec 2026

Typed Contract Calculus for
Recoverability–Rate–Power Pipelines:
Soundness, Complete Failure-Mode Taxonomy,
Convention-Drift Geometry, and Exact
Finite-Dimensional Witnesses
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 9, 2026

(Version v2 of ARR-2026-4G5E4HG7NM8YGB7S)

Abstract
We construct a self-contained mathematical contract calculus for four-layer quantuminformation pipelines linking (i) static conditional mutual information (CMI) decay across
shielded tripartitions, (ii) approximate quantum Markov recoverability, (iii) coherence-loss rate
envelopes under finite-dimensional Lindblad semigroups, and (iv) thermodynamic maintenance
power bounds. Upgrading v1 of ARR-2026-4G5E4HG7NM8YGB7S, we audit and formally repair
every structural defect in v1 and close the previously missing analytical bridge between static
recoverability and dynamical rates:
(1) Epistemic Contract Calculus & Guarded Semantics (Theorems 2.3–2.5): A fourlevel bounded distributive epistemic lattice with DAG composition soundness, monotone tag
propagation, Contrapositive Unique-Failure Localization, guarded extended-real maintenance
subtraction eliminating ∞ − ∞, and a formal Empty-Domain Contradiction Theorem
retracting v1 Corollary 5.4.
(2) Convention-Drift Group & Certified Static Lane (Theorems 3.2–3.7): Exact scaling
ln bI
cFR (bE , bI ; p) = p2 ln
bE locked to nats (b = e) and squared fidelity (p = 2, cFR = 1), correcting
v1 Appendix A’s root-fidelity constant from 2 to 1/2; sharp exponential-fidelity bounds;
an exact 16-dimensional non-commuting HJPW witness (I = 0, Petz residual = 0); and
analytically certified commuting (q = 1/5, w = 0, . . . , 12) and non-commuting (f0 = 4/5,
w = 1, . . . , 4) shielded collar families.
(3) Six-Mode Failure Taxonomy (Theorems 4.2–4.7): Explicit finite-dimensional witnesses
proving logical independence of every clause: diagonal-floor divergence (κ↑ = +∞), non+
covariant sign reversal (Ċ∆,loss
< 0), d = 4 DFS zero floor despite full rank and fixedpoint separation, fixed-δ refutation of unqualified BATO-LAW, d = 3 directionality spread
κ↑ /κ↓ > 115.3 > 100 at λmin = 1/10, and empty-domain/convention-drift contradictions.
(4) Closed Recoverability–Rate–Power Bridge (Theorems 4.8, 5.1–5.5): Under full-rank
regularity ρ ⪰ λmin I and Weyl-inherited proximity η < λmin , we prove the dimension-free
operator-logarithm modulus ∆rate (L, λmin , η) = 2∥L∥1→1 [η ln(1/λmin ) + ln(λmin /(λmin − η))],
yielding two-sided rate inheritance, envelope transfer κ↓trans (ϵ), zero- and fixed-tolerance
power floors, and a half-retention threshold.
No claim is made regarding the Clay Yang–Mills mass gap; the operational and closed-Hamiltonian
tracks are formally disjoint. All 55 headline declarations are machine-checked in standalone
zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, 0 sorry, standard axioms only), paired with an

1


AST-audited zero-float exact rational/SymPy suite (6 suites, 7/7 pytest -W error) in public MIT
repo https://github.com/lluiseriksson/typed-contract-recoverability-power-v2
(tag v1.0.0).

1

Introduction, Positioning, and Audit of Version 1

Quantitative research programs in quantum many-body physics and open-system thermodynamics
routinely chain results across distinct mathematical layers: static correlation or conditional mutual
information (CMI) decay, approximate quantum Markov recoverability [11, 18, 16], dynamical
decoherence-rate envelopes under GKLS generators [17, 13], and operational battery-assisted
maintenance power bounds [3]. In practice, such pipelines frequently fail not because of a single
dramatic theorem error, but through subtle interface defects: mismatched logarithm bases or
fidelity conventions, unstated rank-regularity hypotheses that allow entropy derivatives to diverge,
directionality inversions that substitute an upper envelope κ↑ for a lower floor κ↓ , or fixed-tolerance
quantifiers that collapse a claimed power law to zero.
The purpose of ARR-2026-4G5E4HG7NM8YGB7S within the broader AIRR.SCIENCE recoverabilityand-maintenance series is distinct from companion papers that specialize in battery-assisted thermal
operations [3], Davies ω = 0 Dirichlet-form obstructions [8, 4], Gaussian split-inclusion pipelines [5],
Accardi–Cecchini duality [9], Type III AQFT split regularizations [10], or lattice gauge benchmarks [6,
7, 2]. Rather than duplicating any single physical model, this paper establishes the formal typed
contract calculus governing the entire four-layer pipeline: its algebraic soundness and provenance
semantics, its exact convention-drift group, its complete clause-independence failure taxonomy, and
a self-contained finite-dimensional Recoverability–Rate–Power Transfer Bridge showing precisely how
static CMI decay propagates into dynamical rate and power bounds—and exactly what dynamical
inputs remain irreducible.

1.1

Transparent Audit and Corrections from Version 1

Version 1 of ARR-2026-4G5E4HG7NM8YGB7S introduced the audit-contract framing and the directionality
observation between κ↑ and κ↓ , but suffered from ten substantive mathematical, logical, and
reproducibility defects identified in refereeing. Table 1 records every defect and its exact resolution
in this self-contained v2 reconstruction.

2

Typed Contract Calculus and Guarded Semantics

To turn epistemic tagging from informal prose into a checkable algebraic system, we formalize the
status lattice, typed quantitative contracts, DAG composition, contrapositive failure attribution,
and guarded extended-real power arithmetic.
Definition 2.1 (Epistemic Status Lattice). Let T := {Conjectured, Assumed, Imported,
Proved} with the rank map rk(Conjectured) = 0, rk(Assumed) = 1, rk(Imported) = 2, and
rk(Proved) = 3. Define a ⪯ b ⇐⇒ rk(a) ≤ rk(b), with meet a ∧ b := min⪯ (a, b) and join
a ∨ b := max⪯ (a, b). Then (T , ∧, ∨, ⊥, ⊤) is a finite bounded distributive lattice (hence a Heyting
algebra) with ⊤ = Proved and ⊥ = Conjectured. For a finite list L = [s1 , . . . , sm ], define
V
V
L := Proved if L = [] and s1 ∧ [s2 , . . . , sm ] otherwise.
Definition 2.2 (Typed Quantitative Contract). A typed quantitative contract over a parameter domain D is a triple C = (P, Q, Φ) consisting of: (i) a finite list of typed clauses P =
2


Table 1: Complete audit of v1 defects in ARR-2026-4G5E4HG7NM8YGB7S and their formal v2 resolutions.
v1 Item / Defect Exact Mathematical Failure in v1

Formal v2 Resolution

Quantified over Fϵ instead of Dϵ while setting Proved contradictory (Thm. 2.5(iv)); repaired
κ↓ (ϵ) = +∞ on Dϵ = ∅, forcing Pextra ≥ +∞. via strict Dϵreg quantification (Lean
ContractCalculus.lean).
Fixed tolerance δ > 0 allows zero-power
Explicitly refuted for all δ > 0 (Thm. 4.5);
δ
maintenance (Pextra
= 0) whenever
replaced by BATO-EXACT (δ → 0+ ) and
+
0 < ∥ρ − ∆[ρ]∥1 ≤ δ despite Ċ∆,loss
(ρ) > 0.
ball-infimum BATO-TOL (Cor. 5.4).
Fails to keep ρ full-rank; pure |+⟩⟨+| diverges Refuted (Thm. 4.2); replaced by full-rank
at t → 0+ and d = 3 family ρη forces
spectral floor REG-FR (ρ ⪰ λmin I) with proved
κ↑ = +∞.
finite bound (Thm. 4.8).
+
Called differentiability “sufficient (not
Defined right-hand derivative Ċ∆,loss
(ρ)
necessary)” despite defining Ċ as that
explicitly; proved Fréchet differentiability and
derivative; omitted right-hand t → 0+ limit.
closed trace formula on S≥λmin (Thm. 4.8).
+
Unconstrained Tt yields Ċ∆,loss
< 0; full-rank Proved via exact witnesses FM-2 (Thm. 4.3)
d = 4 DFS + decaying incoherent sector gives and FM-3 (Thm. 4.4); formalized clauses
+
Ċ∆,loss
= 0 despite dist(ρ, Fix(T )) ≥ δfix .
COV-MIO and NO-DFS.
Def. 5.2 (∞ − ∞)
Subtracted inf P (ρ; S) − inf P (∆[ρ]; S) in
Repaired via guarded subtraction on
[0, ∞], leaving ∞ − ∞ undefined.
baseline-maintainable set Mbase
(Thm. 2.5).
δ
App. A & Sec. 4
Omitted log base;√falsely stated cFR = 2 for
Locked base b = e (nats); proved
ln bI
(Log base &
root fidelity f = F ; misattributed rotated
cFR (bE , bI ; p) = p2 ln
, giving cFR = 1/2 ̸= 2
bE
root-fidelity cFR )
Petz maps to [11].
for p = 1 (Thm. 3.2); corrected attribution
to [18, 16].
Fixed a single A–B–C before varying
Re-indexed over explicit geometry families
Defs. 3.5–3.6
(Frozen tripartition) sep(A, C) ≥ ϵ, rendering Fϵ constant or empty. {(Aϵ , Bϵ , Cϵ , ρϵ )}ϵ∈E (Def. 3.4).
Missing Sec. 4 →
Title promised Recoverability–Rate–Power
Proved dimension-free operator-log stability
Sec. 5 bridge
links, but no theorem connected CMI/Erec to (Thm. 5.1), envelope transfer (Thm. 5.2), and
+
Ċ∆,loss
/Pextra .
power floors (Cor. 5.4).
Unreproducible
Cited inaccessible paths, omitted parameters, Replaced with public MIT repo, 55 Lean 4.36.0
numerical claims
and had floating-point roundoff 1 − F > I in
theorems, and 6 AST-audited zero-float exact
HJPW test.
rational/SymPy suites (Sec. 6).

Cor. 5.4 + Rem. 3.9
(Empty-domain
bug)
Assump. 5.3 +
Def. 5.1 (Fixed-δ
refutation)
Assump. 3.7
(Diagonal floor
∆[ρ] ⪰ pmin I)
Def. 3.3 + Rem. 3.4
(Derivative
semantics)
+
Sign of Ċ∆,loss
&
DFS obstruction

[(s1 , P1 ), . . . , (sm , Pm )] where si ∈ T and Pi : D → {True, False}; (ii) a postcondition Q : D →
Vm
{True, False}; and (iii) a soundness proof Φ certifying ∀x ∈ D,
i=1 Pi (x) =⇒ Q(x). Its derived
Vm
epistemic status is τ (C) := i=1 si ∈ T .
Theorem 2.3 (Contract Composition Soundness and Contrapositive Failure Localization [Proved]).
Let C1 = (P1 , Q1 , Φ1 ) be a typed contract on D, let P2 be a finite list of additional typed clauses on D,
and let Q2 : D → {True, False} satisfy the bridge soundness condition ∀x ∈ D, Q1 (x)∧All(P2 , x) =⇒
Q2 (x). Then:
(i) Composition soundness & exact tag propagation: The sequential composite C12 :=
(P1 ∥ P2 , Q2 ) is a sound typed contract on D with exact derived status
τ (C12 ) = τ (C1 ) ∧

^

s.

(1)

(s,P )∈P2

In particular, any active Assumed (resp. Conjectured) clause strictly caps τ (C12 ) ⪯
Assumed (resp. Conjectured), and composing solely Proved clauses preserves τ =
Proved.
(ii) Contrapositive unique-failure localization: Suppose a witness x ∈ D falsifies the postcondition (¬Q(x)) of a sound contract C = (P, Q, Φ), while every clause in P other than a
distinguished clause c0 = (s0 , P0 ) ∈ P holds at x. Then ¬P0 (x) holds necessarily. In particular,
if all clauses in P are universally valid on D, then Q admits no falsifying witness on D.
3


Proof. For (i), if x ∈ D satisfies all clauses in P1 ∥ P2 , then Φ1 yields Q1 (x), whence the bridge yields
V
V
V
Q2 (x). Associativity of ∧ with identity Proved gives (P1 ∥ P2 ) = ( P1 ) ∧ ( P2 ) by induction on
|P1 |. For (ii), if P0 (x) held, then every clause in P would hold at x, so Φ would entail Q(x), contradicting ¬Q(x). Both parts are machine-checked in ContractCalculus.lean (composeContracts_derivedTag
and contrapositive_unique_localization).
We next resolve v1’s two extended-real semantic failures (undefined ∞ − ∞ in Definition 5.2
and the empty-domain contradiction in Corollary 5.4 + Remark 3.9).
Definition 2.4 (Guarded Extended-Real Maintenance Power). Fix an operational control model
with admissible strategy class Strat, noise semigroup Tt = etL , pinching ∆, and tolerance δ ≥ 0. Let
δ (ρ) := inf
Pmin
S∈Stratδ (ρ) P (ρ; S) ∈ [0, +∞] denote the minimal average battery power to maintain ρ
within tolerance δ (with inf ∅ = +∞). Define the baseline-maintainable domain
δ
Mbase
:= ρ ∈ S(H) : Pmin
(∆[ρ]) < +∞ .
δ


(2)

δ
On S(H), define the guarded extra maintenance power Pextra
(ρ) ∈ [0, +∞] ∪ {⊥unmaint } by



δ (ρ) − P δ (∆[ρ]) ,

max
0, Pmin

min


δ
Pextra
(ρ) := +∞,



⊥

unmaint ,

δ (ρ) < +∞ and P δ (∆[ρ]) < +∞,
Pmin
min
δ
δ (∆[ρ]) < +∞,
Pmin (ρ) = +∞ and Pmin
δ (∆[ρ]) = +∞.
Pmin

(3)

Theorem 2.5 (Guarded Subtraction Soundness and Empty-Domain Contradiction [Proved]). Let
δ
Mbase
and Pextra
be as in Definition 2.4.
δ
δ
(i) Well-definedness & nonnegativity: For every ρ ∈ Mbase
, Pextra
(ρ) ∈ [0, +∞] is wellδ
defined (never ∞ − ∞ and never ⊥unmaint ) and nonnegative.
(ii) Free-baseline identity: Whenever ∆[ρ] is stationary under Tt and maintainable at zero
δ (∆[ρ]) = 0) with P δ (ρ) ∈ [0, +∞), one has P δ
δ
power (Pmin
extra (ρ) = Pmin (ρ) identically.
min
δ (∆[ρ]) = p < ∞, P δ
(iii) Monotonicity: For fixed finite baseline power Pmin
b
extra is monotone
δ
nondecreasing in Pmin (ρ).
(iv) Empty-Domain Contradiction of v1 Corollary 5.4: Let Fϵ be any nonempty state
family (∃ρ ∈ Fϵ ) whose differentiable ratio subdomain Dϵ ⊆ Fϵ is empty (Dϵ = ∅), and suppose
δ
Pextra
(ρ) < +∞ for ρ ∈ Fϵ . Adopting v1 Remark 3.9’s convention κ↓ (ϵ) := +∞ on Dϵ = ∅
δ
while quantifying v1 Corollary 5.4 over Fϵ yields the logical contradiction +∞ ≤ Pextra
(ρ) <
reg
+∞. Restricting the quantifier strictly to ρ ∈ Dϵ makes the contract vacuously sound when
Dϵreg = ∅.
Proof. Items (i)–(iii) follow immediately from the three cases of Definition 2.4. For (iv), pick ρ ∈ Fϵ
δ
with C∆ (ρ) > 0 and Pextra
(ρ) < ∞ (e.g., ρ = |+⟩⟨+| under depolarizing noise at fixed δ > 0, where
+
Ċ∆,loss (ρ) = +∞ so Dϵ = ∅, while a finite-power reset maintains ρ within δ). Then κ↓ (ϵ) = +∞
δ
yields kB T κ↓ (ϵ)C∆ (ρ) = +∞ ≤ Pextra
(ρ) < ∞, a contradiction. Restricting to ∀ρ ∈ Dϵreg renders
the universal implication vacuously true when Dϵreg = ∅. Formalized in ContractCalculus.lean
(guardedExtraPower_well_defined_fin through repaired_domain_restricted_vacuous).

3

Convention-Lock Geometry and the Closed Recoverability Lane

We now lock all information-theoretic conventions to natural logarithms (base b = e, nats) and
squared Uhlmann fidelity (p = 2), formalize the two-parameter convention-drift transformation
group, retract v1 Appendix A’s factor-2 root-fidelity error, and prove the closed static recoverability
lane alongside exact zero-float commuting and non-commuting witnesses.
4


3.1

Two-Parameter Convention-Drift Group

Definition 3.1 (Parameterized Entropy, Fidelity, and Recovery Error). For positive definite
(or support-compatible) density operators ρ, σ ∈ S(H) on a finite-dimensional Hilbert space H,
logarithm base b > 1, and fidelity exponent p ∈ {1, 2}, define:


1
Tr ρ(ln ρ − ln σ) ,
ln b
Ib (A : C|B)ρ := Sb (ρAB ) + Sb (ρBC ) − Sb (ρB ) − Sb (ρABC ),
p
√ √
Fp (ρ, σ) := ∥ ρ σ∥1 ∈ [0, 1],

Sb (ρ∥σ) :=

(b,p)
Erec
(ρABC ; R) := − logb Fp ρABC , (idA ⊗ R)(ρAB ) ,


(4)
(5)
(6)
(7)

where
p = 2 is the squared Uhlmann fidelity F := F2 and p = 1 is the root fidelity f := F1 =
√
F . Locked paper convention: throughout this manuscript, all entropies, CMI, coherence
(e,2)
C∆ (ρ) := Se (ρ∥∆[ρ]), and Erec := Erec = − ln F use natural logarithms (b = e, nats) and squared
d
Uhlmann fidelity (p = 2), matching both dF
(− ln F ) = −1/F and thermodynamic kB T without ln 2
conversion factors.
Theorem 3.2 (Convention-Drift Transformation Group and Exact cFR Table [Proved]). Let
ci = (bi , pi ) ∈ (1, ∞)×{1, 2} (i = 1, 2, 3) be convention vectors, and define the scaling homomorphism
b1
Λ(c1 → c2 ) := pp12 ln
ln b2 . Then:
(c )

(c )

(i) Group law: Erec2 = Λ(c1 → c2 ) Erec1 , with Λ(c → c) = 1 and Λ(c2 → c3 )Λ(c1 → c2 ) =
Λ(c1 → c3 ).
(ii) Exact Fawzi–Renner constant: Translating the finite-dimensional Fawzi–Renner inequality
(b ,p)
Ib (A : C|B)ρ ≥ − logb F2 (ρABC , (idA ⊗ R)(ρAB )) [11] to recovery error ErecE and CMI IbI
(b ,p)
gives ErecE ≤ cFR (bE , bI ; p) IbI (A : C|B)ρ with exact constant
cFR (bE , bI ; p) =

p ln bI
·
.
2 ln bE

(8)

(iii) Retraction of v1 Appendix A: For matched bases bE = bI = b, squared fidelity (p = 2)
gives cFR = 1, whereas root fidelity (p = 1) gives cFR = 1/2 ̸= 2. Mixing I in bits (bI = 2)
with Erec in nats (bE = e) yields cFR = ln 2 for p = 2 and 12 ln 2 for p = 1.
p /p

p2 ln b1
b1
Proof. Since Fp2 = Fp12 1 and logb2 x = ln
ln b2 logb1 x, we have − logb2 Fp2 = p1 ln b2 (− logb1 Fp1 ),
proving (i). For (ii), IbI = ln1bI Ie and the base-independent Fawzi–Renner bound − ln F2 ≤ Ie
(b ,p)

ln bI
becomes ErecE = 2 lnpbE (− ln F2 ) ≤ 2p ln
bE IbI . Setting bE = bI and p = 1 gives cFR = 1/2, directly
refuting v1 Appendix A’s claim of 2 (which inverted the factor 1/2: since I ≥ −2 log f , dividing
by 2 gives − log f ≤ 12 I). Machine-checked in ConventionAndRecovery.lean (convScale_refl through
cFR_squared_nats_from_bits).

Remark 3.3 (Literature Attribution Correction). Version 1 Remark 4.10 attributed the rotated
Petz recovery form directly to Fawzi and Renner [11]. Precisely, Fawzi and Renner [11] established
the existence of a CPTP recovery map satisfying I(A : C|B)ρ ≥ − log F (ρABC , (idA ⊗ R)(ρAB ))
via a randomized pinching/state-redistribution construction; explicit universal rotated/pinched
Petz recovery maps achieving this bound were subsequently proved by Sutter, Tomamichel, and
Harremoës [18] and Junge, Renner, Sutter, Wilde, and Winter [16].

5


3.2

Indexed Tripartition Families and the Closed Exponential Lane

Fixing v1 Definitions 3.5–3.6 (which froze a single tripartition A–B–C before varying ϵ), we index
geometries explicitly by ϵ.
Definition 3.4 (Indexed Shielded Geometry Family). Let E ⊆ (0, ∞) be a separation index set
(e.g., discrete collar widths w ∈ N or continuous separation scales ϵ > 0). An indexed shielded
geometry family is a collection G = {(HAϵ ⊗ HBϵ ⊗ HCϵ , ρϵ )}ϵ∈E of finite-dimensional tripartite
states equipped with a declared separation metric sep(Aϵ , Cϵ ) ≥ ϵ.
Assumption 3.5 (A-CMI: Exponential CMI Decay [Assumed]). There exist ϵ-independent constants
K > 0 and α > 0 such that for all ϵ ∈ E, Ie (Aϵ : Cϵ |Bϵ )ρϵ ≤ Ke−αϵ (in nats).
Theorem 3.6 (Sharp Closed Exponential Recoverability Lane [Proved] given [Imported] [11, 16]
and [Assumed]). Let G be an indexed geometry family satisfying Assumption 3.5 with constants
(K, α) in nats. Importing the finite-dimensional Fawzi–Renner inequality with locked constant
cFR = 1 (nats, squared fidelity F = F2 ), for every ϵ ∈ E there exists a CPTP recovery map
Rϵ : S(HBϵ ) → S(HBϵ Cϵ ) such that ρ̃ϵ := (idAϵ ⊗ Rϵ )(ρAϵ Bϵ ) satisfies:
(i) Sharp log-fidelity bracket: For every F ∈ (0, 1], 1 − F ≤ 1 − e−Erec ≤ Erec ≤ 1−F
F (where
−E
−B
rec
1−e
= 1 − F is exact and 1 − e
< B is strictly sharper than v1 Lemma 4.3 for all
B > 0).
(ii) Exponential
fidelity & trace-distance bounds: Setting B(ϵ) := Ke−αϵ and η(ϵ) :=
p
−B(ϵ)
1−e
,
√
α
−αϵ
1 − F (ρϵ , ρ̃ϵ ) ≤ 1 − e−Ke
≤ Ke−αϵ ,
Dtr (ρϵ , ρ̃ϵ ) ≤ η(ϵ) ≤ K e− 2 ϵ ,
(9)
where Dtr (ρ, σ) := 21 ∥ρ − σ∥1 is the trace distance.
(iii) Zero-black-box commuting sub-lane [Proved]: If ρϵ is diagonal in a product basis on
Aϵ Bϵ Cϵ with strictly positive Bϵ -marginal p(b) > 0, then the classical Petz recovery kernel
Rϵ (c|b) := p(c|b) satisfies Erec (ρϵ ; Rϵ ) ≤ Ie (Aϵ : Cϵ |Bϵ )ρϵ unconditionally by Jensen’s inequality
on ln, upgrading the entire commuting lane to derived tag Proved (zero external import).
Proof. For (i), 1 + x ≤ ex at x = −Erec yields 1 − e−Erec ≤ Erec ; at x = ln F it gives 1 − F ≤ − ln F ,
and at x = − ln F it gives − ln F ≤ F −1 − 1 = (1 − F )/F . For (ii), combining − ln F (ρϵ , ρ̃ϵ ) ≤ Ie (Aϵ :
Cϵ |Bϵ )ρϵ ≤ B(ϵ) gives F (ρϵ , ρ̃ϵ ) ≥p
e−B(ϵ) , hence 1 − F ≤ 1 − e−B(ϵ) ≤ B(ϵ). Applying
the Fuchs–van
p
de Graaf inequality Dtr (ρ, σ) ≤ 1 − F (ρ, σ) [12] gives Dtr (ρϵ , ρ̃ϵ ) ≤ η(ϵ) ≤ B(ϵ). For (iii), let
p(a, b, c) be the joint distribution and q(a, b, c) := p(a, b)p(c|b) the Petz-recovered distribution. By
concavity of ln (Jensen’s inequality),
s

− ln F (p, q) = −2 ln

X

p(a, b, c)

a,b,c

q(a, b, c)
p(a, b, c)

s

≤ −2

X
a,b,c

p(a, b, c) ln

X
q(a, b, c)
p(a, b, c)
=
p(a, b, c) ln
= Ie (A : C|B).
p(a, b, c) a,b,c
p(a, b)p(c|b)

Parts (i)–(ii) are machine-checked in ConventionAndRecovery.lean (one_sub_exp_neg_le through
closed_exponential_recoverability_lane).

3.3

Exact Zero-Float Static Benchmarks (Replacing v1’s Unverifiable Claims)

Theorem 3.7 (Exact Non-Commuting 16D HJPW Witness and Certified Exponential Collar Families [Proved]). The static recoverability lane is instantiated without floating-point approximation by
three exact families:
6


(i) Exact 16D non-commuting HJPW quantum Markov witness: On HA (C2 )⊗HB (C4 )⊗
HC (C2 ) with HB = HB0 ⊕ HB1 (dim = 2 + 2), define
ρHJPW
ABC :=
(0)

 2

3  (0)
(0)
(1)
(1)
ρAB0 ⊗ ρC ⊕ ρA ⊗ ρB1 C ,
5
5
(0)

(1)

(10)
(1)

1
where ρAB0 = 34 |Φ+ ⟩⟨Φ+ | + 16
I4 , ρC = 12 (I + 35 σx ), ρA = diag( 45 , 15 ), and ρB1 C = 12 |χ+ ⟩⟨χ+ | +
1
√1 (|00⟩ + |1⟩( 4 |0⟩ + 3 |1⟩)). Then [ρHJPW , ρHJPW ⊗ IC ] ̸= 0
ABC
AB
8 I4 with non-isotropic |χ+ ⟩ =
5
5
2
strictly, yet exact symbolic computation proves Ie (A : C|B) = 0 identically and (idA ⊗
HJPW ) = ρHJPW identically (1 − F = 0, eliminating v1 Remark 6.3’s roundoff
RPetz
B )(ρAB
ABC
violation 1 − F = 1.3 × 10−15 > I = 4 × 10−16 ).
(ii) Family A (Commuting latent-bit shielded collar, q = 1/5): Let Z ∼ Unif{0, 1}, and
conditional on Z let p
A, B1 , . . . , Bw , C be independent binary copies flipped with probability
q = 1/5. Then r := 2 q(1 − q) = 4/5 ∈ Q, and for every collar width w ∈ N,

0 < 1 − FPetz (w) ≤ Erec (w) ≤ Ie (A : C|B(w)) ≤ H(Z|B(w)) ≤ (ln 2)

 4 w

5

.

(11)

(iii) Family B (Non-commuting quantum shielded collar, f0 = 4/5): Let |ϕ0 ⟩ =
|0⟩ and |ϕ1 ⟩ = 45 |0⟩ + 35 |1⟩ (overlap f0 = |⟨ϕ0 |ϕ1 ⟩| = 4/5), and set ρqABC (w) :=
1
⊗(w+2) + 1 |ϕ ⟩⟨ϕ |⊗(w+2) across A (1 qubit), B(w) (w qubits), and C (1 qubit). Then
1
2 |ϕ0 ⟩⟨ϕ0 |
2 1
p
q
[ρABC (w), ρqAB (w) ⊗ IC ] ̸= 0, the Helstrom error satisfies pe (w) = 12 (1 − 1 − (4/5)2w ) ≤
1
w
2 (4/5) , and for all w ≥ 1,
 4 w/2
√
.
0 < Ie (A : C|B(w))ρq (w) ≤ ( 2 ln 2)
5

(12)

Proof. Item (i) follows from the HJPW block-factorization structure [14], verified symbolically in
16 × 16 exact rational arithmetic in Suite 3 of src/exact_verify.py (and classical 8-entry factorization
in Lean hjpw_exact_markov_factorization). For (ii), conditional on Z, A and C are independent, so
Ie (A : C|B(w))p≤ Ie (A : Z|B(w)) ≤ H(Z|B(w)). Using the elementary binary entropy bound
h2 (p) ≤ (2 ln 2) p(1 − p) on [0, 1] and summing over b ∈ {0, 1}w yields
H(Z|B(w)) =

X

P (b) h2 P (Z = 1|b)

b

≤ (2 ln 2)

X 1q
b

2


q

P (b|0)P (b|1) = (ln 2) 2 q(1 − q)

w

 4 w

= (ln 2)

5

.

For (iii), augment ρqABC (w) with the classical register Z via ρZABC = 12 1z=0 |z⟩⟨z|Z ⊗|ϕz ⟩⟨ϕz |⊗(w+2) .
Because Ie (A : C|B(w)Z) = 0, the CMI chain rule and strong subadditivity give Ie (A : C|B(w)) ≤
Ie (A : Z|B(w)) = S(Z|B(w)) − S(Z|AB(w)) ≤ S(Z|B(w)) (as Z is classical, S(Z|AB(w)) ≥ 0).
Applying the Helstrom projective measurement MB discriminating |ϕ0 ⟩⊗w from |ϕ1 ⟩⊗w [15], quantum
data processingq
and binary Fano’s inequality yield S(Z|B(w)) ≤ H(Z|MB (B(w))) ≤ h2 (pe (w)) with
√

√
1
pe (w) = 2 1 − 1 − f02w ≤ 21 f0w (since 1 − 1 − x2 ≤ x on [0, 1]). Finally, h2 (pe ) ≤ (2 ln 2) pe ≤
√
w/2
( 2 ln 2)f0 . Both families are verified in pure Fraction interval arithmetic in Suite 4 (Figure 1).
P

4

Complete Six-Mode Failure Taxonomy and Regularity Repair

Before closing the dynamical bridge, we establish the exact regularity semantics for coherence-loss
rates and prove six independent failure-mode theorems showing that dropping any single clause of
7


10−1

10−2
Certified (ln 2)(4/5)w
I(A : C|B(w)) (exact)
Erec =

10−3

1

0

−ln FPetz

− FPetz
2

4

100

Nats / Error probability (log scale)

Nats / Infidelity (log scale)

(a) Family A: Commuting Shielded Collar (q = 1/5)

6

Collar width w

8

10

12

(b) Family B: Non-Commuting Quantum Collar (f0 = 4/5)

10−1

10−2

Certified (√ 2 ln 2)(4/5)w/2
Helstrom error pe(w)
I(A : C|B(w)) (exact)

1

2

3

4

5

Collar width w

6

7

8

Figure 1: Exact zero-float verification of the closed exponential recoverability lane (Theorem 3.7).
(a) Family A commuting shielded collar (q = 1/5, r = 4/5, widths w = 0, . . . , 12): 0 < 1 − FPetz ≤
Erec ≤ I(A : C|B(w)) ≤ (ln 2)(4/5)w holds at every width. (b) Family B non-commuting quantum
collar (f0 = 4/5, w √
= 1, . . . , 8): exact CMI and Helstrom error decay strictly beneath the certified
analytic envelope ( 2 ln 2)(4/5)w/2 .
the repaired contract causes the pipeline to break down on an explicit finite-dimensional quantum
witness.
Definition 4.1 (Right-Hand Coherence-Loss Rate and Regularized Envelope Domain). Fix a
P
finite-dimensional orthogonal pinching (self-adjoint conditional expectation) ∆(X) = k Pk XPk
P
( k Pk = I, Pj Pk = δjk Pk ) and a finite-dimensional CPTP Markov semigroup Tt = etL (t ≥ 0). For
ρ ∈ S(H), define the right-hand instantaneous coherence-loss rate
+
Ċ∆,loss
(ρ) := − lim

t→0+

C∆ (Tt (ρ)) − C∆ (ρ)
t

(13)

whenever this finite right-hand limit exists. Given a state family Fϵ ⊆ S(H) and spectral floor
λmin > 0, define the full-rank regularized domain
Dϵreg (λmin ) := ρ ∈ Fϵ : ρ ⪰ λmin I, C∆ (ρ) > 0 .

(14)


Whenever Dϵreg (λmin ) ̸= ∅, define the exact lower and upper relative-rate envelopes
κ↓ (ϵ; λmin ) :=

inf
reg

ρ∈Dϵ (λmin )

+
Ċ∆,loss
(ρ)

C∆ (ρ)

κ↑ (ϵ; λmin ) :=

,

sup

ρ∈Dϵreg (λmin )

+
Ċ∆,loss
(ρ)

C∆ (ρ)

.

(15)

Theorem 4.2 (FM-1: Regularity Breakdown and κ↑ = +∞ under Diagonal Floor Only [Proved]).
The v1 regularity condition ∆[ρ] ⪰ pmin I (v1 Assumption 3.7) is strictly insufficient both for finite
+
existence of Ċ∆,loss
(ρ) and for finiteness of κ↑ (ϵ):
(i) Pure-state derivative divergence (d = 2): Under computational-basis pinching ∆ and
depolarizing semigroup Tt (ρ) = e−γt ρ+(1−e−γt )I/2 (γ > 0), ρ = |+⟩⟨+| satisfies ∆[ρ] = 12 I and
+
∆ (ρ)
dist1 (ρ, Fix(T )) = 12 , yet C∆ (Tt (ρ))−C
∼ γ2 ln(γt/2) → −∞ as t → 0+ , so Ċ∆,loss
(ρ) = +∞.
t

8


(ii) Interior full-rank
divergence of κ↑ (d
= 3): Under pure dephasing on C3 with rate γ01 > 0,


η
consider ρη := 23 (1 − η)|+⟩⟨+|01 + 2 I01 + 13 |2⟩⟨2| for η ∈ (0, 1/2]. Every ρη is full-rank with
constant diagonal ∆[ρη ] = 31 I and fixed-point separation ∥ρη − ∆[ρη ]∥1 = 23 (1 − η) ≥ 31 , yet
+
Ċ∆,loss
(ρη ) =

γ01
2 − η η→0+
−−−−→ +∞,
(1 − η) ln
3
η

(16)

+
while C∆ (ρη ) ≤ 23 ln 2. Hence for every M > 0 there exists η ∈ (0, 1/2] with Ċ∆,loss
(ρη ) ≥ M ,
↑
forcing κ = +∞.
−γt

−γt

2
Proof. For (i), the eigenvalues of Tt (|+⟩⟨+|) are 1− 1−e2 and 1−e2 = γt
2 +O(t ), while ∆[Tt (ρ)] =
γt
γt
I/2 is constant; thus C∆ (Tt (ρ)) − C∆ (ρ) = 2 ln 2 + O(t), whose difference quotient diverges to −∞.
η
1−η
1
For (ii), ρη has eigenvalues λ+ = 2−η
3 , λ− = 3 , and 3 , with L(ρη ) = −γ01 3 (|+⟩⟨+|01 − |−⟩⟨−|01 )
γ01
+
and ∆[L(ρη )] = 0. Therefore Ċ∆,loss (ρη ) = − Tr[L(ρη ) ln ρη ] = 3 (1 − η) ln(λ+ /λ− ) = γ301 (1 −
2−η
B
η) ln 2−η
= eB and
η . Choosing B = max(2, 6M/γ01 ) and η = 2/(1 + e ) ≤ 1/2 yields
η
+
Ċ∆,loss
(ρη ) ≥ γ601 B ≥ M . Machine-checked in FailureModeWitnesses.lean (fm1_trace_distance_floor
and fm1_unbounded_coherence_loss).

Theorem 4.3 (FM-2: Sign Reversal without Coherence-Nonincreasing Dynamics [Proved]). If
+
Tt = etL is not required to be ∆-coherence-nonincreasing (clause COV-MIO), then Ċ∆,loss
(ρ) and κ↓
can be strictly negative. Specifically, for d = 2 with computational-basis pinching ∆ and coherent
reset generator L(ρ) = γ(|+⟩⟨+| − ρ) (γ > 0), every full-rank state ρs = 12 (I + sσx ) (s ∈ (0, 1))
satisfies C∆ (ρs ) > 0 and
1−s 1+s
+
ln
< 0.
(17)
Ċ∆,loss
(ρs ) = −γ
2
1−s
Proof. Since ∆[ρs ] = I/2 = ∆[|+⟩⟨+|], ∆[L(ρs )] = 0, while L(ρs ) = γ 1−s
2 σx . Evaluating
1−s
1±s
1+s
− Tr[L(ρs ) ln ρs ] in the {|+⟩, |−⟩} eigenbasis (eigenvalues 2 ) gives −γ 2 ln 1−s < 0. Machinechecked in FailureModeWitnesses.lean (fm2_strict_sign_reversal). Conversely, if Tt is ∆-coherencenonincreasing (C∆ (Tt (ρ)) ≤ C∆ (ρ), e.g. whenever ∆ ◦ Tt = Tt ◦ ∆ by data processing), then
+
Ċ∆,loss
(ρ) ≥ 0 identically on Dϵreg .
Theorem 4.4 (FM-3: Decoherence-Free Subspace Zero Floor despite Full Rank and Fixed-Point
Separation [Proved]). Even under full-rank regularity ρ ⪰ λmin I, ∆-covariance ∆ ◦ Tt = Tt ◦ ∆, and
+
strict separation dist1 (ρ, Fix(T )) ≥ δfix , a decoherence-free subspace (DFS) can force Ċ∆,loss
(ρ) = 0
↓
4
∼
and hence κ = 0. Specifically, on H = H01 ⊕ H23 = C with computational-basis pinching ∆, let
L vanish on H01 and act as diagonal population relaxation L23 (X) = γpop ( Tr2X I23 − X) on H23
(γpop > 0). Then the state
ρDFS :=

 1
3 1
13
1
|+⟩⟨+|01 + |−⟩⟨−|01 ⊕ diag ,
2 4
4
2
4 4 23

(18)

1
satisfies ρDFS ⪰ 18 I, C∆ (ρDFS ) = 18 ln 27
16 ≈ 0.065406 > 0, dist1 (ρDFS , Fix(T )) = 4 > 0, and
+
Ċ∆,loss
(ρDFS ) = 0 identically.

Proof. The eigenvalues of ρDFS are ( 38 , 81 , 38 , 18 ), so λmin = 18 . Its diagonal is ∆[ρDFS ] = diag( 14 , 14 , 38 , 18 ),
γpop
γpop
so C∆ (ρDFS ) = 38 ln 32 + 18 ln 12 = 18 ln 27
16 > 0. Since L(ρDFS ) = diag(0, 0, − 8 , + 8 ) vanishes on H01 while ρDFS = ∆[ρDFS ] on H23 , we have ln ρDFS − ln ∆[ρDFS ] = 0 on H23 and
+
hence Ċ∆,loss
(ρDFS ) = 0. Formalized in FailureModeWitnesses.lean (fm3_dfs_exact_witness_arithmetic,
fm3_dfs_coherence_pos) and Suite 5.
9


Theorem 4.5 (FM-4: Fixed-δ Refutation of Unqualified BATO-LAW [Proved]). For every fixed
maintenance tolerance δ > 0 and every pure-dephasing rate γ > 0 on C2 , let r := min(δ/2, 1/2) ∈
(0, 1/2] and ρr := 12 (I + rσx ). Then ρr ⪰ 14 I is full-rank with strictly positive coherence-loss rate
+
1+r
Ċ∆,loss
(ρr ) = γr
2 ln 1−r > 0, yet under zero control (P = 0),
∥Tt (ρr ) − ρr ∥1 = (1 − e−γt ) r < r ≤

δ
<δ
2

∀t ≥ 0.

(19)

δ
Consequently, the zero-power strategy maintains ρr within tolerance δ for all time, forcing Pextra
(ρr ) =
+
0 < kB T Ċ∆,loss (ρr ) and refuting v1 Assumption 5.3 at every fixed δ > 0.

Proof. Under Tt (ρr ) = 12 (I + e−γt rσx ), Tt (ρr ) − ρr = − 12 (1 − e−γt )rσx , whose trace norm is
(1 − e−γt )r < r < δ for all t ≥ 0. Machine-checked in FailureModeWitnesses.lean (fm4_fixed_
delta_refutation).
Theorem 4.6 (FM-5: Exact d = 3 Directionality Separation κ↑ /κ↓ > 115.3 > 100 [Proved]).
Consider pure dephasing on C3 in the computational basis with exact integer pair rates (γ01 , γ02 , γ12 ) =
(1, 10, 100) on the full-rank spectral domain Dreg (λmin ) with λmin = 1/10. Consider the two explicit
full-rank witnesses
ρ(01) :=

2
1 (01)  1
I01 +
σ
⊕ |2⟩⟨2|,
5
100 x
5


1
2
3
ρ(12) := |0⟩⟨0| ⊕ I12 + σx(12) .
5
5
4

1
Both lie in Dreg (1/10) (minimum eigenvalues 198
500 and 10 , respectively), and their exact relative
coherence-loss rates satisfy

↓

κ (1/10) ≤
κ↑ (1/10) ≥

+
Ċ∆,loss
(ρ(01) )

C∆

(ρ(01) )

+
Ċ∆,loss
(ρ(12) )

C∆ (ρ(12) )

≤

200
≈ 2.0202
99

> 230.647,

(exact: 2.000033),

(20)
(21)

certifying κ↑ (1/10)/κ↓ (1/10) > 115.32 > 100. Thus no upper envelope κ↑ can certify a lower
maintenance power floor.
Proof. For any two-level pure-dephasing block with weight 4/5, Bloch coherence r ∈ (0, 1),
+
and dephasing rate γ, the weight 4/5 cancels identically in the ratio, leaving Ċ∆,loss
/C∆ =

1+r
2r
γr ln 1+r
[(1
+
r)
ln(1
+
r)
+
(1
−
r)
ln(1
−
r)].
Using
ln
≤
and
the
Pinsker
bound
1−r
1−r
1−r
+
1 2
(01)
(01)
C∆ ≥ 2 r gives Ċ∆,loss (ρ )/C∆ (ρ ) ≤ 2γ01 /(1 − r1 ) = 200/99 (machine-checked in
fm5_small_r_ratio_upper). At r2 = 3/4 and γ12 = 100, exact rational interval arithmetic (Suite 5) cer+
tifies Ċ∆,loss
(ρ(12) )/C∆ (ρ(12) ) ∈ (230.647, 230.648) > 230, and 230 × 99 = 22770 > 20000 = 100 × 200
(fm5_d3_spread_gt_100, fm5_parametric_separation). See Figure 2.
Theorem 4.7 (FM-6: Empty-Domain and Convention-Drift Failure Modes [Proved]). Dropping
either domain restriction (ρ ∈ Dϵreg ) or convention lock-in (bE = bI = e, p = 2) invalidates the
pipeline: (i) empty-domain quantification over Fϵ with κ↓ = +∞ yields a direct contradiction
(Theorem 2.5(iv)); and (ii) applying v1 Appendix A’s root-fidelity constant cFR = 2 instead of 1/2
inflates recovery error bounds by a factor of 4 (Theorem 3.2(iii)).

10


(b) FM-5 Directionality Spread (λmin = 1/10, d = 3)

(a) FM-1 Unbounded Divergence vs. FM-2 Sign Reversal
4

+
FM-1: CΔ̇ , loss(ρη)/γ01 (Δ[ρη] = /3)

Relative rate ĊΔ, loss/CΔ (log scale)

3

+

Normalized rate ĊΔ, loss/γ

FM-2: Reset-to-| + ⟩ at s = 1/2 (−0.275γ)

κ ↑ /κ ↓ ≥ 115.3 > 100

Sector (1, 2): γ12 = 100
Sector (0, 2): γ02 = 10
Sector (0, 1): γ01 = 1

+

2

102

1
0
10−1

10−2

10−3

10−4

Rank-regularization parameter η (log scale)

101

0.0

10−5

0.1

0.2

0.3

0.4

0.5

0.6

Two-level Bloch coherence r ∈ (0, 3/4]

0.7

Figure 2: Exact finite-dimensional failure-mode witnesses (Section 4). (a) FM-1 unbounded
+
divergence of Ċ∆,loss
(ρη )/γ01 as η → 0+ despite constant diagonal ∆[ρη ] = I/3, contrasted with
+
FM-2 strict sign reversal (Ċ∆,loss
< 0) under coherent reset-to-|+⟩. (b) FM-5 d = 3 pure-dephasing
relative rate across the three off-diagonal sectors (γ01 , γ02 , γ12 ) = (1, 10, 100) at spectral floor
λmin = 1/10, certifying κ↑ /κ↓ > 115.3 > 100.

4.1

Full-Rank Regularity Repair (REG-FR)

We now prove that upgrading v1 Assumption 3.7 from a diagonal floor to a full-rank spectral floor
ρ ⪰ λmin I (REG-FR) completely eliminates FM-1 and guarantees finite Fréchet differentiability with
an explicit uniform bound.
Theorem 4.8 (Regularity Sufficiency and Uniform Rate Bound under REG-FR [Proved]). Let
P
∆(X) = k Pk XPk be an orthogonal pinching and Tt = etL be a finite-dimensional CPTP Markov
semigroup with induced trace-norm bound ∥L∥1→1 := supX̸=0 ∥L(X)∥1 /∥X∥1 < ∞. If ρ ∈ S(H)
satisfies REG-FR: ρ ⪰ λmin I (λmin ∈ (0, 1]), then:
(i) ∆[ρ] ⪰ λmin I, and t 7→ C∆ (Tt (ρ)) is C ∞ on a neighborhood of t = 0;
(ii) The right-hand coherence-loss rate exists finitely and admits the exact trace identity
+
Ċ∆,loss
(ρ) = − Tr L(ρ) ln ρ − ln ∆[ρ] ;


(22)

(iii) It obeys the dimension-free uniform bound
+
Ċ∆,loss
(ρ) ≤ ∥L∥1→1 ln

1
λmin

.

(23)

In particular, if C∆ (ρ) ≥ cmin > 0 on Dϵreg (λmin ), then κ↑ (ϵ; λmin ) ≤ ∥L∥1→1 ln(1/λmin )/cmin <
∞.
Proof. Since Pk ρPk ⪰ λmin Pk , summing over k yields ∆[ρ] ⪰ λmin I. Continuity of t 7→ ρ(t) = etL (ρ)
guarantees ρ(t), ∆[ρ(t)] ≻ 0 on (−t0 , t0 ) for some t0 > 0. Because ∆ is self-adjoint and idempotent,
Tr[ρ(t) ln ∆[ρ(t)]] = Tr[∆[ρ(t)] ln ∆[ρ(t)]], so C∆ (ρ(t)) = Tr[ρ(t) ln ρ(t)] − Tr[∆[ρ(t)] ln ∆[ρ(t)]]. By
d
the Fréchet derivative dt
Tr[X(t) ln X(t)] = Tr[Ẋ(t)(ln X(t) + I)] on positive definite matrices [1],
and using Tr[L(ρ)] = Tr[∆[L(ρ)]] = 0 together with ∆(ln ∆[ρ]) = ln ∆[ρ], we obtain (ii). For
(iii), operator monotonicity of ln on [λmin , 1] gives (ln λmin )I ⪯ ln ρ ⪯ 0 and 0 ⪯ − ln ∆[ρ] ⪯
11


(− ln λmin )I, hence ∥ ln ρ − ln ∆[ρ]∥∞ ≤ ln(1/λmin ). Hölder’s inequality | Tr(AB)| ≤ ∥A∥1 ∥B∥∞
and ∥L(ρ)∥1 ≤ ∥L∥1→1 ∥ρ∥1 = ∥L∥1→1 yield (iii) (algebraic core checked in PipelineBridge.lean,
reg_fr_uniform_rate_bound).

5

The Closed End-to-End Recoverability–Rate–Power Bridge

We now close the central structural
gap of v1: proving rigorously how static approximate recoverp
ability (Dtr (ρϵ , ρ̃ϵ ) ≤ η(ϵ) = 1 − e−Ke−αϵ ) transfers coherence, instantaneous coherence-loss rates,
relative-rate envelopes, and maintenance power floors from the recovered Markov approximant ρ̃ϵ to
ρϵ .
Theorem 5.1 (Dimension-Free Recoverability-to-Coherence and Recoverability-to-Rate Stability
[Proved]). Let L be a finite-dimensional GKLS generator, ∆ an orthogonal pinching, and ρ, ρ̃ ∈
S(H) density matrices such that ρ ⪰ λmin I (λmin ∈ (0, 1]) and Dtr (ρ, ρ̃) ≤ η < λmin . Define the
Weyl-inherited spectral floor λ̃min := λmin − η > 0 and the exact rate-stability modulus
1

λmin
∆rate (L, λmin , η) := 2∥L∥1→1 η ln
+ ln
λmin
λmin − η


(24)

.

Then:
+
(i) Automatic Weyl floor inheritance: ρ̃ ⪰ λ̃min I and ∆[ρ̃] ⪰ λ̃min I, so Ċ∆,loss
(ρ̃) exists
finitely.
(ii) Coherence stability:


1
C∆ (ρ) − C∆ (ρ̃) ≤ 2 ln
η.
(25)
λ̃min
(iii) Coherence-loss rate stability:
+
+
Ċ∆,loss
(ρ) − Ċ∆,loss
(ρ̃)


≤ ∆rate (L, λmin , η) ≤ 2∥L∥1→1 ln

1
λmin

+

1
λmin − η


η.

(26)

Proof. Write the traceless Hermitian difference M := ρ − ρ̃ = M+ − M− with M± ⪰ 0, M+ M− = 0.
Since Tr(M+ ) = Tr(M− ) = 12 ∥M ∥1 = Dtr (ρ, ρ̃) ≤ η, we obtain the sharp operator-norm bound
∥ρ − ρ̃∥∞ = max(∥M+ ∥∞ , ∥M− ∥∞ ) ≤ Dtr (ρ, ρ̃) ≤ η.

(27)

By Weyl’s inequality, λmin (ρ̃) ≥ λmin (ρ) − ∥ρ − ρ̃∥∞ ≥ λmin − η = λ̃min > 0, proving (i) (and applying
Theorem 4.8 to ρ̃).
For (ii), set Xs := (1 − s)ρ̃ + sρ for s ∈ [0, 1]. By convexity, Xs ⪰ λ̃min I for all s, so
ln λ̃min I ⪯ ln Xs ⪯ 0. Shifting by the midpoint c := 12 ln λ̃min and using Tr(ρ − ρ̃) = 0,
|S(ρ̃) − S(ρ)| =

Z 1
0

Tr (ρ − ρ̃)(ln Xs − cI) ds ≤ ∥ρ − ρ̃∥1 ·


1
1
1
ln
= Dtr (ρ, ρ̃) ln
.
2 λ̃min
λ̃min

The identical bound holds for (∆[ρ], ∆[ρ̃]) since ∆ contracts Dtr and preserves ⪰ λ̃min I. Adding by
the triangle inequality gives (ii).
For (iii), Theorem 4.8(ii) yields the exact decomposition
+
+
Ċ∆,loss
(ρ) − Ċ∆,loss
(ρ̃) = − Tr L(ρ − ρ̃)(ln ρ − ln ∆[ρ])


− Tr L(ρ̃) (ln ρ − ln ρ̃) − (ln ∆[ρ] − ln ∆[ρ̃]) .


12


By Hölder’s inequality and ∥ ln ρ − ln ∆[ρ]∥∞ ≤ ln(1/λmin ), the first term has magnitude at most
∥L∥1→1 ∥ρ − ρ̃∥1 ln(1/λmin ) ≤ 2∥L∥1→1 η ln(1/λmin ). For the second term, use the operator-logarithm
Bochner integral representation [1] for A, B ≻ 0:
ln A − ln B =

Z ∞
0

(B + uI)−1 (A − B)(A + uI)−1 du.

With A = ρ ⪰ λmin I and B = ρ̃ ⪰ (λmin − η)I, submultiplicativity and the exact partial-fraction
1
identity (λmin +u)(λη min −η+u) = λmin −η+u
− λmin1 +u give
Z ∞

∥ρ − ρ̃∥∞
du
(λmin + u)(λmin − η + u)
0


Z ∞
η du
λmin
.
≤
= ln
(λmin + u)(λmin − η + u)
λmin − η
0

∥ ln ρ − ln ρ̃∥∞ ≤

(28)

The identical bound holds for ∥ ln ∆[ρ] − ln ∆[ρ̃]∥∞ because ∆[ρ] ⪰ λmin I, ∆[ρ̃] ⪰ (λmin − η)I, and
∥∆[ρ] − ∆[ρ̃]∥∞ ≤ Dtr (∆[ρ], ∆[ρ̃]) ≤ η. Multiplying the sum 2 ln(λmin /(λmin − η)) by ∥L(ρ̃)∥1 ≤
∥L∥1→1 and adding the first term yields ∆rate (L, λmin , η). Finally, ln(λmin /(λmin − η)) ≤ λminη −η
follows from ln x ≤ x − 1. All algebraic, partial-fraction, and combination steps are machine-checked
in PipelineBridge.lean (weyl_spectral_floor_inheritance through rate_stability_from_recovery).
Theorem 5.2 (Relative-Rate Envelope Transfer [Proved]). Under the hypotheses ofpTheorem 5.1
with ρϵ ∈ Dϵreg (λmin ), C∆ (ρϵ ) ≥ cmin > 0, and Dtr (ρϵ , ρ̃ϵ ) ≤ η(ϵ) < λmin (where η(ϵ) = 1 − e−Ke−αϵ
under Assumption 3.5 and Fawzi–Renner), suppose the recovered Markov approximant ρ̃ϵ obeys the
+
dynamical floor Ċ∆,loss
(ρ̃ϵ ) ≥ κ̃↓ (ϵ) C∆ (ρ̃ϵ ) with κ̃↓ (ϵ) ≥ 0. Then:
+
Ċ∆,loss
(ρϵ )

C∆ (ρϵ )

2κ̃↓ (ϵ) ln 1/λ̃min (ϵ) η(ϵ) + ∆rate (L, λmin , η(ϵ))
≥ κ̃ (ϵ) −
=: κ↓trans (ϵ),
cmin
↓


(29)

where λ̃min (ϵ) = λmin − η(ϵ).
+
+
Proof. By Theorem 5.1(ii)–(iii), C∆ (ρ̃ϵ ) ≥ C∆ (ρϵ ) − 2 ln(1/λ̃min )η(ϵ) and Ċ∆,loss
(ρϵ ) ≥ Ċ∆,loss
(ρ̃ϵ ) −
+
↓
↓
∆rate . Multiplying the first inequality by κ̃ (ϵ) ≥ 0, combining with Ċ∆,loss (ρ̃ϵ ) ≥ κ̃ (ϵ)C∆ (ρ̃ϵ ), and
dividing by C∆ (ρϵ ) ≥ cmin > 0 yields the stated bound. Machine-checked in PipelineBridge.lean
(envelope_transfer_lower_bound).

We now state the two repaired operational power postulates replacing v1 Assumption 5.3 (both
immune to the fixed-δ refutation of Theorem 4.5) and deduce the closed end-to-end power floors.
Assumption 5.3 (Repaired Operational Power Interfaces [Assumed] / [Imported] from [3]). On
the baseline-maintainable full-rank domain ρ ∈ Mbase
∩ Dϵreg (λmin ):
δ
+
+
0
δ
• BATO-EXACT (Zero-tolerance limit): Pextra
(ρ) := lim inf δ→0+ Pextra
(ρ) ≥ kB T Ċ∆,loss
(ρ).
• BATO-TOL (Fixed-tolerance ball-infimum law, δ > 0): Every δ-maintaining trajectory
δ
stays within the trace-distance ball Bδ (ρ) := {σ : Dtr (σ, ρ) ≤ δ}, satisfying Pextra
(ρ) ≥
+
kB T inf σ∈Bδ (ρ)∩Dϵreg Ċ∆,loss (σ) (which is nontrivial precisely when Bδ (ρ) ∩ ∆(S) = ∅).
Note: Under pure dephasing where ∆[ρ] is stationary (free baseline), BATO-EXACT holds by the
battery-assisted thermal-operations theorem of [3].
Corollary 5.4 (End-to-End Maintenance Power Floors [Proved] given [Imported]/[Assumed]).
Under Theorems 3.6, 5.1, and 5.2:
13


Table 2: Zero-float certified numerical instantiation of Theorems 5.1, 5.2, 5.5, and Corollary 5.4
(Suite 6, κ̃↓ = 2.157715, δ = 10−5 ).
η

λmin

+
|∆Ċ∆,loss
|

κ↓trans

∆rate

1/200
39/800
0.00024419 0.49327534 −0.750632
1/1000
199/4000
0.00000976 0.09322404 +1.606419
1/10000
1999/40000 0.00000009 0.00921051 +2.103216
1/100000 19999/400000
< 10−8
0.00091995 +2.152271

+
True Ċ∆,loss
/C∆ ≥ κ̃↓ /2? BATO-TOL

2.158107
2.157730
2.157715
2.157715

No
Yes
Yes
Yes

0
>0
>0
>0

reg
(i) Zero-tolerance floor ( BATO-EXACT): For every ρϵ ∈ Mbase
0+ ∩ Dϵ (λmin ) with η(ϵ) < λmin ,
+

0
Pextra
(ρϵ ) ≥ kB T max 0, κ↓trans (ϵ) C∆ (ρϵ ).

(30)


(ii) Fixed-tolerance floor ( BATO-TOL): For fixed δ > 0 satisfying δ + η(ϵ) < λmin and constant
Lsym := 2∥L∥1→1 ln(1/λmin ) + (λmin − δ − η(ϵ))−1 ,
n

+
δ
Pextra
(ρϵ ) ≥ kB T max 0, Ċ∆,loss
(ρ̃ϵ ) − Lsym δ + η(ϵ)

o

.

(31)

+

0
(Theorem 2.5(i)), and Theorem 5.2. For
Proof. Item (i) combines BATO-EXACT, nonnegativity of Pextra
(ii), every σ ∈ Bδ (ρϵ ) satisfies Dtr (σ, ρ̃ϵ ) ≤ Dtr (σ, ρϵ ) + Dtr (ρϵ , ρ̃ϵ ) ≤ δ + η(ϵ) < λmin by the triangle
+
+
inequality, so Theorem 5.1(iii) yields Ċ∆,loss
(σ) ≥ Ċ∆,loss
(ρ̃ϵ ) − Lsym (δ + η(ϵ)) uniformly on Bδ (ρϵ ).
Taking the infimum over σ and applying BATO-TOL yields (ii). Machine-checked in PipelineBridge.lean
(end_to_end_bato_exact_floor, end_to_end_bato_tol_floor).

Theorem 5.5 (Collar Half-Retention Threshold [Proved]). Whenever the Markov reference exhibits
a positive dynamical floor κ̃↓ (ϵ) > 0 (requiring NO-DFS, Theorem 4.4) and the collar width ϵ is large
enough that

1
2κ̃↓ (ϵ) ln 1/λ̃min (ϵ) η(ϵ) + ∆rate (L, λmin , η(ϵ)) < κ̃↓ (ϵ) cmin ,
(32)
2
the transferred floor is strictly positive and retains more than half of the Markov reference floor:
κ↓trans (ϵ) > 12 κ̃↓ (ϵ) > 0.
Proof. Immediate from dividing the hypothesis by cmin > 0 and substituting into Theorem 5.2;
machine-checked in PipelineBridge.lean (positive_floor_half_retention).
Example 5.6 (Exact Tripartite Bridge Instantiation, Suite 6). On HABC = C2 ⊗ C2 ⊗ C2 under
local pure dephasing LA (X) = ∆A (X) − X (∥LA ∥1→1 ≤ 2), take the Markov product reference
ρ̃ = 18 (I+ 35 σx )A ⊗IB ⊗IC (κ̃↓ ≈ 2.157715) and the AC-correlated perturbation ρη = ρ̃+ η4 σx ⊗IB ⊗σz
1
with exact trace distance Dtr (ρη , ρ̃) = η and λmin (ρη ) = 20
− η4 . Figure 3 and Table 2 report
exact zero-float certified interval evaluations across η ∈ {1/200, 1/1000, 1/10000, 1/100000}: for
η ≤ 1/1000, Theorem 5.5 triggers (κ↓trans = 1.6064 > 1.0789 = κ̃↓ /2), reaching 99.7% of the true
relative rate at η = 10−5 , and the fixed-tolerance floor BATO-TOL at δ = 10−5 is strictly positive.

6

Formal Verification, Reproducibility, and Scope Boundaries

6.1

Master Contract Status, Falsification Matrix, and Formalization Boundaries

Table 3 consolidates the complete repaired four-layer pipeline contract, showing exact epistemic
tags, dependencies, falsification routes, and the explicit boundary between Lean 4.36.0 machinechecked proofs, zero-float exact Python/SymPy certificates, prose functional-analytic proofs, and
external/assumed inputs.
14


(a) Theorem 5.1: Operator-Log Rate Stability

10−2
10−4
10−6
Thm. 5.1 modulus Δrate(, λmin , η)
̇ + (ρη) − Closs
̇ + (ρ)|̃
Exact |Closs

10−8
10−5

10−4

2.5

Relative-rate lower envelope κ ↓

Rate perturbation / Certified bound

100

2.0
1.5
1.0
0.5
0.0

−0.5
−1.0

10−3

(b) Theorems 5.2 & 5.4: Transferred Power Floor

↓ (η) (Thm. 5.2)
Transferred floor κtrans
Markov reference κ̃ ↓ = 2.1577
Half-retention κ̃ ↓ /2 (Thm. 5.4)

10−3

Recovery trace distance η = Dtr(ρη, ρ)̃

10−4

Recovery trace distance η = Dtr(ρη, ρ)̃

10−5

Figure 3: Exact zero-float instantiation of the end-to-end Recoverability–Rate–Power bridge (Ex+
+
ample 5.6, Suite 6). (a) Exact rate perturbation |Ċ∆,loss
(ρη ) − Ċ∆,loss
(ρ̃)| bounded strictly below
the Theorem 5.1 modulus ∆rate (L, λmin , η). (b) Transferred lower envelope κ↓trans (η) (Theorem 5.2)
crossing positivity and the half-retention threshold κ̃↓ /2 (Theorem 5.5) for η ≤ 10−3 and converging
to κ̃↓ = 2.1577.

6.2

Lean 4.36.0 Machine-Checked Core and Zero-Float Exact Python Suite

The complete verification artifacts are published under the MIT license at https://github.c
om/lluiseriksson/typed-contract-recoverability-power-v2 (release tag v1.0.0). Table 4
maps the manuscript theorems to the 55 audited Lean 4.36.0 declarations across five standalone
zero-Mathlib modules plus AuditAxioms.lean.
Reproducibility Commands. From the root of typed-contract-recoverability-power-v2 (tag

v1.0.0):

lake build
lake env lean -DwarningAsError=true lean/AuditAxioms.lean
python src/ast_zero_float_audit.py
python src/exact_verify.py
pytest -W error -v
The AST audit (src/ast_zero_float_audit.py) enforces zero floating-point literals, casts, or imports
(math, numpy, scipy, mpmath, decimal, .evalf()) across all files in src/ and tests/. All transcendental
evaluations in src/exact_verify.py use rigorously bracketed rational intervals in fractions.Fraction
(range-reduced artanh series for ln, halved alternating Maclaurin bounds for e−x , and exact integer
√
Newton brackets for ·) together with exact symbolic sympy.Matrix algebra.

6.3

Explicit Scope and Limitations

In keeping with the contract discipline of this paper, four honest limitations are stated explicitly:
(1) Finite-dimensional operator calculus: Theorems 4.8 and 5.1 hold for arbitrary finitedimensional Hilbert spaces with dimension-free constants depending only on ∥L∥1→1 and λmin ;
infinite-dimensional Type III extensions require modular split-inclusion regularizations treated
separately in [10, 9].
15


Table 3:

Master audit contract, falsification matrix, and formalization boundary for

ARR-2026-4G5E4HG7NM8YGB7S v2.
Pipeline Item
Tag

Epistemic lattice &
DAG soundness
(Thm. 2.3)
δ
Guarded Pextra
&
empty-domain fix
(Thm. 2.5)
Convention group
& cFR (Thm. 3.2)
Fawzi–Renner
bound T2
A-CMI (general
models)
Closed static lane
(Thm. 3.6)
Six failure modes
FM-1–FM-6
(Thms. 4.2–4.7)
REG-FR finite rate
bound (Thm. 4.8)
Rate stability &
transfer
(Thms. 5.1–5.5)
BATO-EXACT /
BATO-TOL
(Assump. 5.3)
Clay Yang–Mills
mass gap

Exact Dependencies

Concrete Falsification Verification Tier
Route

[Proved]

Finite order/lattice
axioms

N/A (proved)

Lean 4 + Suite 1

[Proved]

Ordered field, Mbase
δ

N/A (proved; refutes v1
Cor. 5.4)

Lean 4 + Suite 1

[Proved]

Base b = e, p ∈ {1, 2}

Detect base/exponent
mismatch
Finite-dim QIT [11, 16] Counterexample to
− ln F ≤ Ie
Indexed geometry G
Exhibit family violating
(Def. 3.4)
I ≤ Ke−αϵ
A-CMI + T2 + FvdG [12] Refute A-CMI or T2

Lean 4 + Suite 2

[Imported]
[Assumed]
[Proved]

External (commuting
case: [Proved])
Certified on Families A,
B (Suite 4)
Lean 4 + Suites 3–4

[Proved]

Exact d = 2, 3, 4
witnesses

Direct matrix evaluation Lean 4 + Suite 5

[Proved]

ρ ⪰ λmin I, pinching ∆

[Proved]

REG-FR, η < λmin ,
NO-DFS

Drop λmin > 0 (triggers
FM-1)
Drop NO-DFS (triggers
FM-3)

Prose Fréchet + Lean 4
core
Prose Bochner/Weyl +
Lean 4 + Suite 6

[Assumed]/
[Imported]

Operational battery
model [3]

Counter-protocol
(fixed-δ FM-4 blocked)

Imported (pure
dephasing) / Assumed

Strictly outside this
paper

Disclaimed (Sec. 7)

[Conjectured] Closed continuum QFT
(out of scope)

(2) Formalization boundary: Lean 4.36.0 machine-checks the algebraic, lattice, guarded-extendedreal, convention-group, partial-fraction, witness, and transfer cores over abstract ExpLogField
and exact Nat/Int types; finite-dimensional matrix spectral calculus (Weyl’s inequality, Daleckii–
Krein Fréchet differentiation, and the operator-logarithm Bochner integral) is proved in prose
in Sections 4–5 and cross-checked on concrete matrices in Suites 3–6.
(3) Dynamical floor irreducibility: Theorem 5.2 transfers an existing Markov-reference floor
κ̃↓ (ϵ) > 0 to ρϵ with error O(e−αϵ/2 ), but—as proved by the DFS witness FM-3 (Theorem 4.4)—
static CMI decay alone can never generate κ̃↓ > 0 without an explicit dynamical gap hypothesis
(NO-DFS) on coherent modes.
(4) Spectral-floor scaling in large systems: Because λmin (ρ) ≤ 1/ dim(H), applying Theorem 5.1 to global many-body states of N sites requires η(ϵ) ≪ λmin unless the generator L and
pinching ∆ are localized on bounded marginal blocks, in which case λmin is the local marginal
floor rather than the global 2−N floor.

7

Separation of Operational and Closed-Hamiltonian Tracks

We preserve and sharpen v1’s explicit scope boundary between two distinct mathematical programs:
• Clay Yang–Mills Mass-Gap Track (Closed Hamiltonian, [Conjectured]): Establishing
the existence of continuum four-dimensional Yang–Mills quantum field theory satisfying the
16


Table 4: Cross-reference of manuscript theorems to standalone zero-Mathlib Lean 4.36.0 modules (55
audited declarations, -DwarningAsError=true, 0 sorry, axioms strictly in [propext, Classical.choice,
Quot.sound]).
Lean 4.36.0 Module

Decls Audited Headline Declarations & Paper Mapping

OrderedFieldLog.lean

6

ContractCalculus.lean

16

ConventionAndRecovery.lean

13

FailureModeWitnesses.lean

9

PipelineBridge.lean

11

f_sq_nonneg, f_inv_pos, f_inv_le_inv, el_ln_mul, el_ln_le_sub_one,
el_one_sub_inv_le_ln (foundational ordered exp/log algebra).
status_meet_* (Def. 2.1), listMeet_*, composeContracts_derivedTag,
contrapositive_unique_localization, proved_contract_
unfalsifiable (Thm. 2.3), guardedExtraPower_*, empty_domain_v1_
corollary54_contradiction, repaired_domain_restricted_vacuous
(Thm. 2.5).
convScale_refl, convScale_comp, cFR_squared_same_base,
cFR_root_same_base, cFR_root_ne_two, cFR_squared_nats_from_bits
(Thm. 3.2), one_sub_exp_neg_le, neg_ln_fidelity_bracket,
closed_exponential_recoverability_lane (Thm. 3.6), latent_collar_
bhattacharyya_exact, collar_geometric_strict_decay,
hjpw_normalized, hjpw_exact_markov_factorization (Thm. 3.7).
fm1_trace_distance_floor, fm1_unbounded_coherence_loss (Thm. 4.2),
fm2_strict_sign_reversal (Thm. 4.3), fm3_dfs_exact_
witness_arithmetic, fm3_dfs_coherence_pos (Thm. 4.4),
fm4_fixed_delta_refutation (Thm. 4.5), fm5_small_r_ratio_upper,
fm5_d3_spread_gt_100, fm5_parametric_separation (Thm. 4.6).
reg_fr_uniform_rate_bound (Thm. 4.8), weyl_spectral_
floor_inheritance, partial_fraction_resolvent_identity,
operator_log_ratio_le_linear, deltaRateModulus_nonneg,
coherence_stability_from_recovery, rate_stability_from_recovery
(Thm. 5.1), envelope_transfer_lower_bound (Thm. 5.2),
end_to_end_bato_exact_floor, end_to_end_bato_tol_floor (Cor. 5.4),
positive_floor_half_retention (Thm. 5.5).

Wightman/Osterwalder–Schrader axioms with a strictly positive Hamiltonian spectral gap
∆YM > 0. This paper proves nothing on this track.
• Operational Maintenance Track (Open System, this paper): Proving sound typed contracts, failure-mode obstructions, and finite-dimensional recoverability-to-rate-to-power transfer
inequalities for open-system coherence maintenance under GKLS dynamics and operational battery models. Any inference from an operational maintenance power floor to a closed-Hamiltonian
spectral gap requires additional physical bridge hypotheses not asserted or proved here.

References
[1] Rajendra Bhatia. Matrix Analysis, volume 169 of Graduate Texts in Mathematics. Springer,
New York, 1997.
[2] Lluis Eriksson. Beyond gaussianity: Sharp obstructions, exact matrix-product and commutingGibbs bridges, and quantitative clustering-recovery theorems, 2026. AIRR.SCIENCE Record
ARR-2025-6NR077ZRZ19NJ8RG v2, https://airr.science/papers/ARR-2025-6NR077ZRZ
19NJ8RG/.
[3] Lluis Eriksson. The conditional maintenance work theorem: Multi-cycle battery-assisted
power lower bounds, exact pinching and non-tracial Petz–Takesaki decompositions, and type I

17


factorization obstructions, 2026. AIRR.SCIENCE Record ARR-2025-76C3S3SSMP8HJ8NF v2,
https://airr.science/papers/ARR-2025-76C3S3SSMP8HJ8NF/.
[4] Lluis Eriksson. Finite-dimensional Davies interface lemmas: Exact weighted commutator
Dirichlet forms, KMS–BKM coherence-rate bridge, and TFIM witness diagnostics, 2026.
AIRR.SCIENCE Record ARR-2026-79JR2RMHHP93RVAD v2, https://airr.science/pap
ers/ARR-2026-79JR2RMHHP93RVAD/.
[5] Lluis Eriksson. From static recoverability to maintenance power: A typed pipeline with
ω = 0 obstructions, 2026. AIRR.SCIENCE Record ARR-2026-34XCH3HCWK9ENB44, https:
//airr.science/papers/ARR-2026-34XCH3HCWK9ENB44/.
[6] Lluis Eriksson. Recoverability geometry: Exact CPTP Petz channels, quadratic tracking,
Markov collapse, and non-circular blind embeddings, 2026. AIRR.SCIENCE Record ARR2026-7B37HVCEAD9A1BWQ v2, https://airr.science/papers/ARR-2026-7B37HVCEAD9
A1BWQ/.
[7] Lluis Eriksson. Recoverability length scales, Kramers–Wannier center duality, and Wilson loops
in 2D Z2 lattice gauge theory, 2026. AIRR.SCIENCE Record ARR-2026-4P264G2DC08DTTKP
v2, https://airr.science/papers/ARR-2026-4P264G2DC08DTTKP/.
[8] Lluis Eriksson. RIP-U and the ω = 0 obstruction in Davies dynamics: Upper envelopes,
multi-channel Dirichlet floors, nonlinear two-level bounds, and falsification protocols, 2026.
AIRR.SCIENCE Record ARR-2026-53WA9C4RB39JRRXF v2, https://airr.science/pap
ers/ARR-2026-53WA9C4RB39JRRXF/.
[9] Lluis Eriksson. Self-contained Petz recoverability, Accardi–Cecchini trace-predual duality,
Takesaki obstructions, and split-factor CMI bounds, 2026. AIRR.SCIENCE Record ARR-20265HG8P9BAQ78C5AB2 v2, https://airr.science/papers/ARR-2026-5HG8P9BAQ78C5AB2/.
[10] Lluis Eriksson. Split-regularized recoverability in type III AQFT: Conditional expectations,
split-dependent CMI, and an audit-friendly recoverability contract, 2026. AIRR.SCIENCE
Record ARR-2026-3QBZE3EYPV8Y6RPX, https://airr.science/papers/ARR-2026-3QB
ZE3EYPV8Y6RPX/.
[11] Omar Fawzi and Renato Renner. Quantum conditional mutual information and approximate
Markov chains. Communications in Mathematical Physics, 340(2):575–611, 2015.
[12] Christopher A. Fuchs and Jeroen van de Graaf. Cryptographic distinguishability measures
for quantum-mechanical states. IEEE Transactions on Information Theory, 45(4):1216–1227,
1999.
[13] Vittorio Gorini, Andrzej Kossakowski, and E. C. G. Sudarshan. Completely positive dynamical
semigroups of N -level systems. Journal of Mathematical Physics, 17(5):821–825, 1976.
[14] Patrick Hayden, Richard Jozsa, Dénes Petz, and Andreas Winter. Structure of states which
satisfy strong subadditivity of quantum entropy with equality. Communications in Mathematical
Physics, 246(2):359–374, 2004.
[15] Carl W. Helstrom. Quantum Detection and Estimation Theory. Academic Press, New York,
1976.

18


[16] Marius Junge, Renato Renner, David Sutter, Mark M. Wilde, and Andreas Winter. Universal
recovery maps and approximate sufficiency of quantum relative entropy. Annales Henri Poincaré,
19(10):2955–2978, 2018.
[17] Göran Lindblad. On the generators of quantum dynamical semigroups. Communications in
Mathematical Physics, 48(2):119–130, 1976.
[18] David Sutter, Marco Tomamichel, and Peter Harremoës. Strengthened monotonicity of relative
entropy via pinched Petz recovery map. IEEE Transactions on Information Theory, 62(5):2907–
2913, 2016.

19

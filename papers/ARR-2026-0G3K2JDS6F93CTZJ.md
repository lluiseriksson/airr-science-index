# Euclidean-to-Hamiltonian Measure Separation, Transfer-Operator Spectral-Gap Extraction Obstructions, and Exact Finite-Lattice Kogut-Susskind vs. Wilson Transfer Synthesis

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-0G3K2JDS6F93CTZJ/](https://airr.science/papers/ARR-2026-0G3K2JDS6F93CTZJ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-0G3K2JDS6F93CTZJ/ARR-2026-0G3K2JDS6F93CTZJ-v2.pdf](https://airr.science/papers/ARR-2026-0G3K2JDS6F93CTZJ/ARR-2026-0G3K2JDS6F93CTZJ-v2.pdf)
- **AIRR Identifier:** `ARR-2026-0G3K2JDS6F93CTZJ` (`v2`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, lattice gauge theory, transfer matrix, Euclidean-to-Hamiltonian measure separation, Doob h-transform, Osterwalder-Schrader reflection positivity, Kogut-Susskind Hamiltonian, Wilson transfer matrix, Baker-Campbell-Hausdorff expansion, spectral gap, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 3.65/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20260g3k2jds6f93ctzj.v2](https://n2t.net/ark:/77985/a1arr20260g3k2jds6f93ctzj.v2)

## How to Cite

> Lluis Eriksson (2026). Euclidean-to-Hamiltonian Measure Separation, Transfer-Operator Spectral-Gap Extraction Obstructions, and Exact Finite-Lattice Kogut-Susskind vs. Wilson Transfer Synthesis. AIRR.SCIENCE, ARR-2026-0G3K2JDS6F93CTZJ (v2). https://airr.science/papers/ARR-2026-0G3K2JDS6F93CTZJ/

```bibtex
@article{arr_2026_0g3k2jds6f93ctzj,
  author  = {Lluis Eriksson},
  title   = {{Euclidean-to-Hamiltonian Measure Separation, Transfer-Operator Spectral-Gap Extraction Obstructions, and Exact Finite-Lattice Kogut-Susskind vs. Wilson Transfer Synthesis}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-0G3K2JDS6F93CTZJ (v2)},
  url     = {https://airr.science/papers/ARR-2026-0G3K2JDS6F93CTZJ/},
}
```

## Abstract

We present a complete, self-contained Version 2 reconstruction of ARR-2026-0G3K2JDS6F93CTZJ that formally retracts all unproved four-dimensional continuum Yang-Mills and unconditional lattice mass-gap derivations from Version 1 (Theorems 1.1, 3.1, 4.1, Proposition 4.4, and Lemma 4.3(b)) and replaces them with a machine-checked mathematical theory across four finite-lattice pillars. First, we prove an exact Euclidean-to-Hamiltonian measure separation theorem (mu_Eucl != |Psi_0|^2): for a reflection-positive transfer matrix T = D K D with D = diag(alpha, 1) and positive symmetric kernel K, the Euclidean potential Gibbs measure mu_pot coincides with the Hamiltonian ground-state measure mu_0 = |Psi_0|^2 if and only if alpha = 1. On an exact rational Pythagorean witness (alpha = 3, c = 45, s = 32; Lambda_0 = 429, Lambda_1 = 21), we establish mu_0(1) - mu_pot(1) = 7/170, Dirichlet variance-weight distortion 1600/2601 < 1, naive one-step Markov gap separation 6848/7849 < 136/143, an unbounded distortion family exceeding 9/(25 s^2) as s -> 0+, exponential periodic time-slice convergence |mu_slice^(M) - mu_0| <= (Lambda_1/Lambda_0)^M, and the orbit-volume Radon-Nikodym shift S_eff -> S_eff + log w. Second, we prove a volume-scaling trace-gap collapse theorem showing that N-site product transfer traces inflate as (1 + r^t)^N - 1 >= N r^t + (N(N-1)/2) r^(2t) and collapse naive fixed-t estimators whenever N r^t >= 1, formalize exact-trace (Q_4 = 23211/22192, beta/alpha^2 = 1/2) and finite-error (0 < delta_{n+1} <= delta_bar/4) counterexamples, establish the sufficient finite-M exact-trace repair, and prove the volume-free Osterwalder-Schrader connected-correlator extraction cure. Third, we prove an exact one-plaquette Kogut-Susskind vs. Wilson/Strang-Trotter transfer-matrix equivalence with closed-form O(a^3) Baker-Campbell-Hausdorff commutator defect and O(a^2) squared spectral-gap shift Delta_eff(a)^2 = Delta_KS^2 + (4/3) a^2 gamma^2 kappa^2 + O(a^4), alongside 4D-vs-3D plaquette (6 L^4 vs 3 L^3) and orbit-space (3 L^4 + 1 vs 2 L^3 + 1) dimensional mismatch theorems and a 3-state positive-definite cross-check. Fourth, we prove a conditional finite-lattice synthesis theorem uniting transfer gap, Doob Poincare inequality, connected-correlator decay, operator-conjugation doubling, exact Rayleigh contraction boundary eta < theta(1 - theta)/(1 + theta), and an explicit continuum-limit zero-claim firewall. All 65 headline theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0 and cross-checked by an AST-audited zero-float SymPy/pytest suite (6/6 suites, 8/8 tests) in public MIT repository lluiseriksson/euclidean-transfer-spectral-synthesis-v2 (tag v1.0.1).

## Full Text

AIRR.SCIENCE · ARR-2026-0G3K2JDS6F93CTZJ v2 [Mathematical Physics] 16 Dec 2026

Euclidean-to-Hamiltonian Measure Separation,
Transfer-Operator Spectral-Gap Extraction
Obstructions, and Exact Finite-Lattice
Kogut–Susskind vs. Wilson Transfer Synthesis
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026
Abstract
We present a complete, self-contained Version 2 reconstruction of ARR-2026-0G3K2JDS6F93CTZJ
that formally retracts all unproved four-dimensional continuum Yang–Mills and unconditional
lattice mass-gap derivations from Version 1 (Theorems 1.1, 3.1, 4.1, Proposition 4.4, and
Lemma 4.3(b)) and replaces them with a machine-checked mathematical theory of four interconnected finite-lattice structures. First, we prove an exact Euclidean-to-Hamiltonian measure
separation theorem (µEucl ̸= |Ψ0 |2 ): for a reflection-positive transfer matrix T = DKD with
D = diag(α, 1) and positive symmetric kernel K, the Euclidean potential Gibbs measure
µpot ∝ D2 coincides with the Hamiltonian ground-state measure µ0 = |Ψ0 |2 if and only if
α = 1. On an exact rational Pythagorean witness (α = 3, c = 45, s = 32; Λ0 = 429, Λ1 = 21),
we establish µ0 (1)−µpot (1) = 7/170, a Dirichlet-form Poincaré distortion factor 1600/2601 < 1,
a naive one-step Markov gap separation 6848/7849 < 136/143, and an unbounded distortion family exceeding 9/(25s2 ) as s → 0+ , together with exact exponential convergence
(M )
|µslice − µ0 | ≤ (Λ1 /Λ0 )M and the orbit-volume Radon–Nikodym shift Seff 7→ Seff + log w.
Second, we prove a volume-scaling trace-gap collapse
theorem showing that N -site product

transfer traces inflate as (1+rt )N −1 ≥ N rt + N2 r2t and collapse naive fixed-t estimators whenever N rt ≥ 1, formalize both exact-trace (Q4 = 23211/22192, β/α2 = 1/2) and finite-error
resolution-window (0 < δn+1 ≤ δ̄/4) counterexample families, establish the sufficient finite-M
exact-trace repair, and prove the volume-free Osterwalder–Schrader connected-correlator
extraction cure (Hankel log-convexity, monotone effective-mass ratio, and exact two-sided
sandwich). Third, we prove an exact Kogut–Susskind vs. Wilson transfer-matrix equivalence
with closed-form O(a3 ) Baker–Campbell–Hausdorff commutator defect and O(a2 ) squared
spectral-gap shift ∆eff (a)2 = ∆2KS + 43 a2 γ 2 κ2 + O(a4 ), alongside exact 4D-vs.-3D plaquette
(6L4 vs. 3L3 ) and orbit-space (3L4 + 1 vs. 2L3 + 1) dimensional mismatch theorems and a
3-state truncated SU(2) cross-check. Fourth, we prove a conditional finite-lattice synthesis
theorem uniting transfer gap, Doob Poincaré inequality, connected-correlator decay, operatorconjugation doubling (Tn+1 ∼ Tn2 ), sharp perturbative stability η < θ(1 − θ)/(1 + θ), and an
explicit continuum-limit zero-claim firewall. All 65 headline theorems are machine-checked in
standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry, axioms strictly
within [propext, Classical.choice, Quot.sound]) and cross-checked by an AST-audited
zero-float SymPy/pytest suite (6/6 suites, 8/8 tests).

Contents
1 Introduction, Scope Firewall, and Complete Adjudication of Version 1
1.1 Non-Overlap with Companion Version 2 Records . . . . . . . . . . . . . . . . . .
1.2 Complete Adjudication Table of Version 1 Claims . . . . . . . . . . . . . . . . . .

2
3
3

2 Ordered-Field Foundations and Exact Algebraic Machinery

3

1


3 Pillar 1: Euclidean Gibbs vs. Ground-State Measure Separation
3.1 The Exact Positive Bridge: Doob h-Transform and Time-Slice Convergence . . .
3.2 Strict Measure Separation and Unbounded Poincaré Distortion . . . . . . . . . .

5
5
6

4 Pillar 2: Transfer-Operator Trace-Extraction Obstructions and the ConnectedCorrelator Cure
4.1 Volume-Scaling Trace-Gap Collapse . . . . . . . . . . . . . . . . . . . . . . . . . .
4.2 Exact-Trace, Finite-Error, and Degenerate-Multiplicity Obstructions . . . . . . .
4.3 Sufficient Finite-M Trace Repair and the Volume-Free Correlator Cure . . . . . .

7
8
8
9

5 Pillar 3: Kogut–Susskind Hamiltonian vs. Wilson Transfer Matrix and 3D/4D
Dimensional Mismatch
10
5.1 Exact 1-Plaquette Kogut–Susskind Spectrum and BCH O(a3 ) Discretization Defect 10
5.2 Isotropic Wilson Distortion, 4D/3D Dimensional Mismatch, and Truncated SU(2)
Cross-Check . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
6 Pillar 4: Conditional Finite-Lattice Synthesis, Operator-Conjugation RG Stability, and Continuum Scope Firewall
13
6.1 Master Three-Way Finite-Lattice Equivalence . . . . . . . . . . . . . . . . . . . . 13
6.2 Exact Operator-Conjugation Doubling and Sharp Perturbative Stability . . . . . 14
6.3 Explicit Continuum and Clay Millennium Scope Firewall . . . . . . . . . . . . . . 14
7 Machine-Checked Verification Architecture and Reproducibility

15

8 Discussion, Limitations, and Open Structural Problems

15

A Exact Rational Witness Certificate Ledger

16

1

Introduction, Scope Firewall, and Complete Adjudication of
Version 1

In Euclidean lattice gauge theory [1, 2, 3], the passage between four-dimensional Euclidean path
integrals and three-dimensional Hamiltonian spectral theory [4, 5, 6] is governed by a strictly
positive, self-adjoint transfer matrix T = e−aH . Although the algebraic correspondence between
Euclidean reflection positivity and Hamiltonian spectral positivity is classical [7, 2], attempting
to combine Euclidean renormalization-group (RG) effective actions [8, 9] with Dirichlet-form
functional inequalities [10, 11] and trace-based spectral-gap cascades introduces subtle, loadbearing structural obstructions.
Version 1 of ARR-2026-0G3K2JDS6F93CTZJ attempted a conditional lattice Yang–Mills synthesis combining a terminal Holley–Stroock gap (Theorem 3.1) with a trace-based RG gap-doubling
cascade (Theorem 4.1 and Proposition 4.4) to infer a lattice mass-gap estimate (Theorem 1.1).
Subsequent internal auditing appended an erratum withdrawing the printed derivations of Theorems 1.1, 3.1, and 4.1 after identifying multiple independent structural defects: (i) conflating
the Euclidean effective-action Gibbs measure with the Hamiltonian ground-state probability
measure |Ψ0 |2 ; (ii) omitting the orbit-volume Radon–Nikodym density w relating d VolB to the
pushforward Haar measure dνpush ; (iii) applying a four-dimensional Euclidean action directly
on a three-dimensional spatial gauge orbit space; (iv) applying fixed-operator trace asymptotics
to volume-dependent transfer operators Tn,M on isotropic boxes; (v) overlooking degenerate
first-excited multiplicities d1 ≥ 2; and (vi) capping the resolution window mn M ≤ κ′ /2 from
above without controlling mn M from below relative to the admitted error floor δ̄emn M .
Rather than retaining defective derivations alongside an appended erratum, this Version 2
completely reconstructs the record as a self-contained, formally verified mathematical paper that:
1. Explicitly retracts and adjudicates every defective claim of Version 1 in Table 1;
2


2. Elevates each defect into an exact, machine-checked obstruction theorem valid over
arbitrary ordered fields (and exhibited on exact rational witnesses with zero floating-point
approximation);
3. Establishes the exact positive finite-lattice bridge theorems that survive rigorous
formal verification, including the Doob h-transform spectral-gap identity, periodic time-slice
marginal convergence, the volume-free Osterwalder–Schrader connected-correlator extraction
cure, the exact Strang–Trotter/Wilson vs. Kogut–Susskind O(a2 ) effective-Hamiltonian shift,
and exact operator-conjugation RG doubling with sharp perturbative stability bounds; and
4. Enforces an explicit continuum and Clay Millennium scope firewall: no unconditional
four-dimensional Yang–Mills mass gap, no infinite-volume lattice mass gap, and no continuum
a → 0 construction [12] is claimed anywhere in this work.

1.1

Non-Overlap with Companion Version 2 Records

Within the broader formally verified lattice-spectral series on AIRR.SCIENCE, this paper is
strictly disjoint from companion records: ARR-2026-3TG8KQ8WTF9M4SP7 [13] treats entropy tensorization, Herbst concentration, and rotor Holley–Stroock bounds; ARR-2026-4F24313TF996VSTG
[14] investigates O’Neill submersion curvature and geodesic convexity on gauge orbit spaces;
ARR-2026-62METTRRHF9Q081B [15] analyzes Polchinski Bakry–Émery cross-scale derivative bounds
and windowed log-Sobolev assembly; and ARR-2026-6GVNY9YDSY8V9B86 [16] studies reflection
positivity and gradient-flow monotonicity breakdown. By contrast, the present paper isolates
and resolves the Euclidean-to-Hamiltonian transfer interface: measure separation (µEucl ̸= |Ψ0 |2 ),
volume-dependent transfer-trace extraction obstructions vs. connected-correlator cures, and exact
finite-lattice Kogut–Susskind vs. Wilson transfer synthesis.

1.2

Complete Adjudication Table of Version 1 Claims

Table 1 records the exact status of every numbered result from Version 1 and maps each withdrawn
derivation to its formal obstruction and positive replacement in Version 2.

2

Ordered-Field Foundations and Exact Algebraic Machinery

To guarantee that every algebraic inequality and rational witness is completely free of floatingpoint rounding and independent of external analytic libraries, our formalization is built over
an arbitrary ordered field R (instantiated in Lean 4.36.0 via core classes Lean.Grind.Field,
Lean.Grind.OrderedRing, Std.LawfulOrderLT, and Std.IsLinearOrder, canonically satisfied
by both Q and R). Define the canonical natural-number embedding natR(n) ∈ R, integer powers
P
powR(x, n) = xn , and finite sums sumN(n, f ) = n−1
i=0 f (i).
Theorem 2.1 (Ordered-Field Algebraic Core; Lean OrderedFieldCore, Headlines 1–12). Let R
be any ordered field.
1. Positivity and Cauchy–Schwarz: For all a, b ∈ R, a2 ≥ 0 and 2ab ≤ a2 +b2 . For w1 , w2 ≥ 0,
(w1 a1 b1 + w2 a2 b2 )2 ≤ (w1 a21 + w2 a22 )(w1 b21 + w2 b22 ). For any n ∈ N and u, v : N → R,
n−1
X

!2

ui vi

n−1
X

≤

i=0

i=0

u2i

! n−1
X

!

vi2

.

i=0

2. Bernoulli and Quadratic Binomial Lower Bounds: For all x ≥ 0 and n ∈ N,
(1 + x)n ≥ 1 + nx +

3

n(n − 1) 2
x ≥ 1 + nx.
2


Table 1:
Formal retraction and adjudication ledger mapping Version 1 of
ARR-2026-0G3K2JDS6F93CTZJ to machine-checked Version 2 obstruction and positive replacement theorems.
Version
Item

1

Status

Identified Structural Defect

Version 2 Formal Replacement

Theorem
1.1
(Lattice
mass
gap synthesis)
Theorem
3.1
(Terminal gap
via
Holley–
Stroock)

Retracted

Inherits defects of Theorems 3.1
and 4.1; conflates finite-lattice gap
with continuum scaling.
Conflates Euclidean potential
Gibbs measure µpot with groundstate measure |Ψ0 |2 ;
omits
orbit-volume shift log w; uses 4D
action on 3D orbit space; cites
withdrawn pointwise Ricci bound.

Theorem
4.1
(Trace-based
RG doubling)

Retracted

Applies fixed-operator trace expansion to volume-dependent Tn,M ; ignores multiplicity remainder for
d1 ≥ 2; lacks leading-eigenvalue
normalization control.

Proposition 4.4(i) Retracted
(Relative
cascade)

Resolution window caps mn M ≤
κ′ /2 from above instead of bounding mn M below relative to δ̄emn M ;
normalizes Cfact = 1 without
renormalization.

Proposition 4.4(ii) Retracted
& Lemma 4.3(b)

Extensive regime inherits invalid
volume-dependent trace extraction; Lemma 4.3(b) uses a lower
bound as an upper bound.

Master 3-way finite-lattice equivalence (Thm. 6.1) + continuum scope
firewall (Thm. 6.4).
Measure separation iff α = 1
(Thm. 3.3), Pythagorean witness
(7/170, distortion 1600/2601), unbounded distortion > 9/(25s2 )
(Thm. 3.5), orbit-volume shift
(Thm. 3.6), 4D/3D mismatch
(Thm. 5.5).
Volume
trace-gap
collapse
(Thm. 4.1), exact-trace counterexample family (Thm. 4.2),
multiplicity obstruction (Thm. 4.4),
sufficient finite-M repair (Thm. 4.5),
OS correlator cure (Thms. 4.6–4.7).
Finite-error window counterexample
0 < δn+1 ≤ δ̄/4 with mn+1 = 4mn
(Thm. 4.3), prefactor correction
(Thm. 6.3(3)), operator-conjugation
doubling & Rayleigh threshold η <
θ(1 − θ)/(1 + θ) (Thms. 6.2–6.3).
Product-lattice correlator volume invariance (Thm. 4.8) and exact finitevolume conditional synthesis (Section 6).

Retracted

4


3. Power Monotonicity and Geometric Sum: If 0 ≤ a ≤ b, then an ≤ bn ; if 0 ≤ r ≤ 1, then
P
k
m
rn+1 ≤ rn . For any r ∈ R and m ∈ N, (1 − r) m−1
k=0 r = 1 − r .
n−1
4. Weighted Variance and Ratio Enclosure: If pi ≥ 0 with n−1
i=0 pi = 1 and µ =
i=0 pi fi ,
Pn−1
2
2
then Varp (f ) = i=0 pi fi − µ ≥ 0; for two states (p1 + p2 = 1), Varp (f ) = p1 p2 (f1 − f2 )2 .
If B > 0 and (1 − ε)B ≤ A ≤ (1 + ε)B, then 1 − ε ≤ A/B ≤ 1 + ε.

P

P

Proof. All twelve statements are proved purely algebraically by induction and quadratic-form nonP
negativity without square roots or analytic limits. For finite-sum Cauchy–Schwarz, set A = u2i ,
P
P 2
P
B = ui vi , and C = vi . For every t ∈ R, Q(t) := (tui − vi )2 = t2 A − 2tB + C ≥ 0. If A = 0
and B ̸= 0, evaluating Q((C + 1)/(2B)) = −1 < 0 yields a contradiction, so B = 0; if A > 0,
multiplying Q(B/A) ≥ 0 by A gives AC − B 2 ≥ 0. The quadratic binomial bound follows by
induction on n since multiplying (1 + kx + k(k−1)
x2 ) by (1 + x) adds the non-negative remainder
2
k(k−1) 3
x ≥ 0. All twelve statements are machine-checked in lean/OrderedFieldCore.lean.
2

3

Pillar 1: Euclidean Gibbs vs. Ground-State Measure Separation

A central defect in Version 1’s Theorem 3.1 was substituting the Euclidean effective-action Gibbs
measure dµprint = Z −1 e−Seff d VolB into the Hamiltonian ground-state Dirichlet-form gap identity,
which strictly requires the ground-state probability measure dµ0 = |Ψ0 |2 dνpush . We now prove
both the exact positive bridge (via the Doob h-transform and periodic time-slice convergence)
and the sharp obstruction showing why µpot ̸= |Ψ0 |2 yields unbounded spectral-gap distortion.

3.1

The Exact Positive Bridge: Doob h-Transform and Time-Slice Convergence
!

p r
Let T =
be a symmetric 2 × 2 transfer matrix over an ordered field R with strictly positive
r q
Perron–Frobenius eigenvector ψ = (ψ1 , ψ2 )⊤ (ψ1 , ψ2 > 0, eigenvalue Λ0 > 0) and orthogonal
excited eigenvector (ψ2 , −ψ1 )⊤ (eigenvalue Λ1 ≥ 0). Define the ground-state probability measure
µ0 (i) = ψi2 /Z (Z = ψ12 + ψ22 ) and the Doob h-transform Markov transition matrix
Pij :=

Tij ψj
.
Λ0 ψi

(1)

Theorem 3.1 (Doob h-Transform Exact Spectral-Gap Equivalence; Lean Headlines 13–16).
P
Under the hypotheses above, P is row-stochastic ( j Pij = 1), satisfies exact detailed balance
µ0 (1)P12 = µ0 (2)P21 , has Dirichlet form
Eµ0 (f ) := ⟨f, (I − P )f ⟩µ0 = µ0 (1)P12 (f1 − f2 )2 ,
and obeys the exact identity for every observable f = (f1 , f2 ) ∈ R2 :
Λ1
Eµ0 (f ) = 1 −
Varµ0 (f ).
Λ0


(2)

Proof. Row stochasticity follows directly from T ψ = Λ0 ψ. Detailed balance holds since µ0 (1)P12 =
rψ1 ψ2 /(Λ0 Z) = µ0 (2)P21 . Eliminating p between pψ1 + rψ2 = Λ0 ψ1 and pψ2 − rψ1 = Λ1 ψ2 yields
r(ψ12 + ψ22 ) = (Λ0 − Λ1 )ψ1 ψ2 , whence
rψ1 ψ2
(Λ0 − Λ1 )ψ12 ψ22
Λ1
µ0 (1)P12 =
=
= 1−
µ0 (1)µ0 (2).
2
Λ0 Z
Λ0 Z
Λ0


Multiplying both sides by (f1 − f2 )2 and applying Theorem 2.1(4) gives (2).

5


Why does the ground-state measure µ0 = |Ψ0 |2 appear in Euclidean path integrals? Not as
the one-slice Boltzmann weight of the spatial potential, but as the M → ∞ time-slice marginal
of the periodic temporal cylinder of length M .
Theorem 3.2 (Periodic Time-Slice Marginal Convergence; Lean Headlines 17–18). Let r :=
Λ1 /Λ0 ≥ 0 with Λ0 > 0, and let µ0 (1) + µ0 (2) = 1 with µ0 (i) ≥ 0. The Euclidean periodic
single-time-slice marginal
(M )

µslice (1) :=

M
(T M )11
µ0 (1)ΛM
µ0 (1) + µ0 (2)rM
0 + µ0 (2)Λ1
=
=
M
Tr(T M )
1 + rM
ΛM
0 + Λ1

satisfies the exact exponential error bound
(M )

µslice (1) − µ0 (1) =

|µ0 (2) − µ0 (1)|rM
≤ rM
1 + rM

∀M ∈ N.
(M )

M
Proof. Factoring ΛM
0 > 0 from numerator and denominator gives µslice (1) = (µ0 (1)+µ0 (2)r )/(1+
(M )
rM ), so µslice (1) − µ0 (1) = (µ0 (2) − µ0 (1))rM /(1 + rM ). Since µ0 (1), µ0 (2) ∈ [0, 1] and rM ≥ 0,
|µ0 (2) − µ0 (1)| ≤ 1 ≤ 1 + rM , yielding the claimed two-sided bound.

3.2

Strict Measure Separation and Unbounded Poincaré Distortion

Now consider a reflection-positive symmetric transfer matrix factored in Wilson form as
T = DKD,

D = diag(α, 1) (α > 0),

K=

c s
s c

!

(c > s > 0),

(3)

where D2 = diag(α2 , 1) represents the Euclidean spatial potential weight e−aV (x) (inducing the
2
Euclidean potential Gibbs measure µpot = ( αα2 +1 , α21+1 )) and K represents the strictly positive
temporal hopping kernel.
Theorem 3.3 (Exact Necessary and Sufficient Separation Criterion; Lean Headline 19). Let
T = DKD be given by (3) with α > 0 and c > s > 0, and let ψ = (ψ1 , ψ2 )⊤ (ψ1 , ψ2 > 0) be a
positive ground-state eigenvector of T . Then the Hamiltonian ground-state measure µ0 = |Ψ0 |2
coincides with the Euclidean potential measure µpot (equivalently ψ1 /ψ2 = α) if and only if
α = 1 (zero potential asymmetry).
Proof. If ψ1 /ψ2 = α, substituting ψ1 = αψ2 into the two rows of T ψ = Λ0 ψ gives Λ0 = cα2 + s
and Λ0 = sα2 + c. Subtracting yields (c − s)(α2 − 1) = 0. Since c > s and α > 0, we obtain α = 1.
Conversely, when α = 1, summing the two eigenvalue equations yields (c+s)(ψ1 +ψ2 ) = Λ0 (ψ1 +ψ2 ),
so Λ0 = c + s and s(ψ1 − ψ2 ) = 0, giving ψ1 /ψ2 = 1 = α.
Theorem 3.4 (Exact Rational Pythagorean Witness; Lean Headlines 20–22 and 25). Set α = 3,
c = 45, and s = 32 in (3). Because 3602 + 1922 = 242 (152 + 82 ) = 4082 is a Pythagorean triple,
the transfer matrix
!
405 96
T = DKD =
96 45
is strictly positive definite with exact rational eigenvalues Λ0 = 429 > Λ1 = 21 > 0 (spectral ratio
r = 7/143) and exact orthogonal eigenvectors v0 = (4, 1)⊤ and v1 = (1, −4)⊤ . Consequently:
(1)

1. Strict Measure Separation: µ0 = (16/17, 1/17) whereas µpot = µslice = (9/10, 1/10), giving
µ0 (1) − µpot (1) = 7/170 > 0.
2. Poincaré Distortion: Evaluating the ground-state Dirichlet conductance against µpot rather
than µ0 multiplies the Poincaré constant by
µ0 (1)µ0 (2)
16/289
1600
=
=
<1
µpot (1)µpot (2)
9/100
2601
6

(a 38.485% underestimate).


3. One-Step Markov vs. Doob Gap Separation: The naive row-normalized Euclidean Markov
P
chain Qij = Tij / k Tik has exact spectral gap γ(Q) = 96/501 + 96/141 = 6848/7849, strictly
smaller than the true Hamiltonian Doob gap γ(Pµ0 ) = 1 − 21/429 = 136/143, with exact
discrepancy
88200
γ(Pµ0 ) − γ(Q) =
> 0.
1122407
The discrepancy is not bounded by a universal constant: as the temporal hopping weakens
relative to the diagonal weight, the distortion diverges quadratically.
Theorem 3.5 (Unbounded Poincaré Distortion Family; Lean Headline 23). Fix α = 2 and
c = 1 in (3), so µpot = (4/5, 1/5) has fixed
! variance weight 4/25. For every s > 0, any positive
4 2s
eigenvector (ψ1 , ψ2 )⊤ of T (s) =
with eigenvalue Λ0 satisfies
2s 1
ψ1
3
>
ψ2
2s

and

µpot (1)µpot (2)
9
.
>
µ0 (1)µ0 (2)
25s2

In particular, as s → 0+ , the relative spectral-gap error produced by substituting µpot for µ0
diverges without bound.
Proof. From row 1, 4ψ1 + 2sψ2 = Λ0 ψ1 implies Λ0 > 4 since s, ψ2 > 0. Row 2 then gives
2sψ1 = (Λ0 − 1)ψ2 > 3ψ2 , hence ψ1 /ψ2 > 3/(2s). Using Z = ψ12 + ψ22 > ψ12 , we have
µpot (1)µpot (2)
4
4 Z2
=
>
2
2
µ0 (1)µ0 (2)
25 ψ1 ψ2
25


ψ1
ψ2

2

>

4
9
9
· 2 =
.
25 4s
25s2

Theorem 3.6 (Orbit-Volume Radon–Nikodym Shift; Lean Headline 24). On a two-state gauge
orbit space with unnormalized Boltzmann weights (e1 , e2 ) > 0 and orbit-volume densities (w1 , w2 ) >
0 relating the Riemannian orbit volume d VolB to the pushforward Haar measure dνpush =
w d VolB :
1. Rewriting µVol (i) = ei /(e1 + e2 ) relative to νpush requires shifting the density from ei to ei /wi
(i.e. Seff 7→ Seff + log w).
2. The unweighted pushforward candidate µpush (i) = wi ei /(w1 e1 + w2 e2 ) coincides with µVol if
and only if w1 = w2 .
Proof. The identity wi (ei /wi ) = ei proves (1) immediately. For (2), cross-multiplying w1 e1 /(w1 e1 +
w2 e2 ) = e1 /(e1 + e2 ) simplifies to e1 e2 (w1 − w2 ) = 0; since e1 , e2 > 0, equality holds if and only if
w1 = w2 .
Figure 1 illustrates both the unbounded quadratic growth of the Poincaré distortion (Theo(M )
rem 3.5) and the exponential convergence of the periodic time-slice marginal µslice → µ0 contrasted
with the persistent static separation |µpot (1) − µ0 (1)| = 7/170 (Theorems 3.2 and 3.4).

4

Pillar 2: Transfer-Operator Trace-Extraction Obstructions and
the Connected-Correlator Cure

Version 1’s Theorem 4.1 and Proposition 4.4 attempted to propagate a spectral gap across
M/2
M ) on isotropic fourRG scales by matching partition-function traces Tr(Tn+1,M/2 ) ≈ Tr(Tn,M
dimensional boxes of side M . We formalize four distinct obstructions showing why trace-based
extraction fails without strong normalization, multiplicity, and volume controls, prove the exact
finite-M sufficient repair, and establish the volume-free Osterwalder–Schrader connected-correlator
cure.

7


(a) Unbounded distortion (μEucl ≠ |Ψ0|2)
Exact distortion Varμ /Varμ
Lean lower bound 9/(25s2)

103

10−1

(b) Time-slice convergence vs. static potential defect

0

102
101
100

Probability separation from |Ψ0|2

Poincaré variance-weight distortion

pot

10−3
10−5
10−7
10−9
10−11

10−1

Temporal hopping ratio s/c (at α = 2)

− μ0(1)|

2

3

(M)

Theorem 3.2 bound (Λ1/Λ0)M
Static |μpot(1) − μ0(1)| = 7/170

10−13
10−2

|μslice(1)

1

100

4

5

6

7

Periodic temporal extent M

8

9

10

Figure 1: (a) Exact Euclidean-to-ground-state Poincaré variance-weight distortion vs. temporal
hopping ratio s/c at α = 2, compared with the machine-checked lower bound 9/(25s2 ) (Theorem 3.5). (b) Exponential convergence of the periodic M -step Euclidean time-slice marginal
(M )
µslice (1) toward µ0 (1) = 16/17 on the Pythagorean witness T = [[405, 96], [96, 45]], contrasted
against the non-vanishing static potential error |µpot (1) − µ0 (1)| = 7/170.

4.1

Volume-Scaling Trace-Gap Collapse

Consider an N -site spatial product transfer operator TN = T1⊗N where each local site has
normalized spectrum {1, r} with r = e−a∆ ∈ (0, 1). The true spectral gap of TN is ∆ > 0,
completely independent of spatial volume N . Yet the normalized partition-function trace excess
is
Tr(TNt )
− 1 = (1 + rt )N − 1.
Λ0 (TN )t
Theorem 4.1 (Volume-Scaling Trace-Gap Collapse; Lean Headlines 26–28). For any r ≥ 0 and
integers N, t ∈ N,
N (N − 1) 2t
(1 + rt )N − 1 ≥ N rt +
r ≥ N rt .
2
Consequently, whenever N rt ≥ 1 (equivalently t ≤ (ln N )/(a∆)), we have (1 + rt )N − 1 ≥ 1, so the
naive single-excited-state trace estimator − 1t ln(Tr(TNt )/Λ0 (TN )t − 1) becomes ≤ 0 and completely
collapses despite the N -independent spectral gap ∆ > 0.
On our exact rational benchmark r = 1/2, t = 4 (rt = 1/16), the normalized trace excess rises
from 1/16 at N = 1 to (17/16)16 − 1 ≈ 1.638 > 1 at N = 16, so the naive trace estimator turns
strictly negative already at N = 16 spatial sites, and exceeds 47 by N = 64.

4.2

Exact-Trace, Finite-Error, and Degenerate-Multiplicity Obstructions

Even on a fixed finite Hilbert-space dimension (d = 3 or d = 2), allowing the transfer operator to
depend on M (as happens on isotropic M 4 lattices where spatial volume scales with temporal
extent M ) refutes both abstract trace-extraction implications used in Version 1.
Theorem 4.2 (Exact-Trace Counterexample Family; Lean Headlines 29–31). Let 0 < ρ < α < 1
and 0 < σ < β < 1 be arbitrary ordered-field parameters with β ̸= α2 . For every even M = 2k,
define AM := 1 + α2k + ρ2k , BM := 1 + β k + σ k , and QM := AM /BM . Then:
1/k

1. Rescaling Tn+1,k := QM diag(1, β, σ) against Tn,2k := diag(1, α, ρ) enforces exact trace equality
QM BM = AM for every k ∈ N.
2. The rescaling deviation converges exponentially to zero:
|QM − 1| ≤ α2k + ρ2k + β k + σ k ,
8


so QM → 1 exponentially (hence Tn+1,k → diag(1, β, σ) in operator norm), yet spectral-ratio
doubling (β = α2 ) fails by a fixed constant factor.
3. Concrete Rational Witness: For α = 1/2, β = 1/8, ρ = 1/16, σ = 1/64 at M = 4 (k = 2),
exact trace equality holds with Q4 = 23211/22192, while β/α2 = 1/2 ̸= 1.
Proof. Because BM ≥ 1, |QM − 1| = |AM − BM |/BM ≤ |AM − BM | ≤ α2k + ρ2k + β k + σ k . At
M = 4, A4 = 69633/65536 and B4 = 4161/4096 = 66576/65536, giving Q4 = 69633/66576 =
23211/22192 with Q4 B4 = A4 identically.
Theorem 4.3 (Finite-Error Resolution-Window Counterexample; Lean Headline 32). For every
error floor δ̄ ∈ (0, 1), set q := 1− δ̄/2 (representing e−x with x ≈ δ̄/2, so TnM has excited ratio q and
M/2
Tn+1 has excited ratio q 2 , meaning mn+1 = 4mn and relative doubling error mn+1 /(2mn )−1 = 1).
Define δn+1 := (1 + q)/(1 + q 2 ) − 1. Then:
1. (1 + q 2 )(1 + δn+1 ) = 1 + q holds identically (exact approximate-trace identity with δn = 0);
2. q > δ̄/2 (resolution-window lower margin holds with growing ratio q/δ̄ → ∞ as δ̄ → 0+ ); and
δ̄
2
3. 0 < δn+1 = q(1−q)
≤ 1−q
2 = 4 < δ̄ (by AM–GM 2q ≤ 1 + q ).
1+q 2

Thus capping mn M from above without bounding mn M below relative to δ̄emn M permits a fixed
100% relative gap-doubling error inside the admitted error floor.
Theorem 4.4 (Degenerate First-Excited Multiplicity Obstruction; Lean Headline 33). If the
first excited eigenvalue ratio λ1 ≥ 0 has multiplicity d1 ≥ 2 and non-negative higher-excited tail
M
M
M
tail ≥ 0, then writing Tr(T M )/ΛM
0 − 1 = λ1 + RM leaves remainder RM ≥ (d1 − 1)λ1 ≥ λ1 ,
of the same exponential order as the leading excited term.

4.3

Sufficient Finite-M Trace Repair and the Volume-Free Correlator Cure

When does trace comparison actually force exponent matching? Precisely when the leadingeigenvalue normalization error |QM − 1| is controlled relative to the actual finite-M first-excited
terms XM + YM , together with multiplicative relative-tail control.
Theorem 4.5 (Sufficient Finite-M Exact-Trace Repair; Lean Headline 34). Let X, Y > 0,
η, τ ≥ 0 with ρ := 2η + τ < 1, and suppose


1 + X(1 + ε1 ) = Q 1 + Y (1 + ε2 ) ,
where |Q − 1| ≤ η(X + Y ), |ε1 |, |ε2 | ≤ τ , and 0 ≤ Y (1 + ε2 ) ≤ 1. Then
1−ρ
X
1+ρ
≤
≤
.
1+ρ
Y
1−ρ
In particular, as η, τ → 0, X/Y → 1, recovering finite-M exponent matching.
Proof. Rearranging the trace identity yields X − Y = (Q − 1)(1 + Y (1 + ε2 )) + Y ε2 − Xε1 . Since
0 ≤ 1 + Y (1 + ε2 ) ≤ 2, the triangle bounds give |X − Y | ≤ (2η + τ )(X + Y ) = ρ(X + Y ), whence
(1 − ρ)Y ≤ (1 + ρ)X and (1 − ρ)X ≤ (1 + ρ)Y . Dividing by (1 + ρ)Y > 0 and (1 − ρ)Y > 0 gives
the two-sided enclosure.
In practice, verifying |QM − 1| = o(XM + YM ) across growing spatial volumes is exponentially
delicate. The canonical Osterwalder–Schrader cure replaces global partition-function traces
with normalized connected 2-point correlation functions of local observables, which eliminate the
spatial-volume factor entirely.
Theorem 4.6 (Osterwalder–Schrader Hankel Log-Convexity and Monotone Effective Mass; Lean
P
t
Headlines 35–37). Let C(t) := K−1
j=0 wj λj be any finite-spectrum connected 2-point correlator
with wj ≥ 0 and λj ≥ 0 over an ordered field R. Then for all t ∈ N:
9


1. Exact Hankel Log-Convexity (Square-Root-Free):
2 C(t)C(t + 2) − C(t + 1)2 =


K−1
X K−1
X

wi wj λti λtj (λi − λj )2 ≥ 0,

i=0 j=0

hence C(t + 1)2 ≤ C(t)C(t + 2).
2. Monotone Effective-Mass Ratio: Whenever C(t), C(t + 1) > 0, the ratio R(t) := C(t +
1)/C(t) is monotonically non-decreasing: R(t) ≤ R(t + 1) (equivalently meff (t) := − ln R(t)
decreases monotonically).
3. Volume-Free Spectral Upper Bound: If λj ≤ λmax for all j < K and C(t) > 0, then
R(t) ≤ λmax for all t ∈ N.
Theorem 4.7 (Exact Volume-Free Two-Sided Spectral-Gap Sandwich; Lean Headline 38). Write
C(t) = w0 λt0 + tailt and C(t + 1) = w0 λt+1
+ tailt+1 with w0 > 0, λ0 > 0, 0 ≤ λ1 < λ0 , Wtail ≥ 0,
0
0 ≤ tailt ≤ Wtail λt1 , and 0 ≤ tailt+1 ≤ λ0 tailt . Then for every t ∈ N,
w0 λ 0
C(t + 1)
≤ λ0 .
≤
w0 + Wtail (λ1 /λ0 )t
C(t)

(4)

+ tailt+1 ≤ λ0 (w0 λt0 + tailt ) = λ0 C(t).
Proof. The upper bound follows from C(t + 1) = w0 λt+1
0
t
t
For the lower bound, C(t) ≤ w0 + Wtail (λ1 /λ0 ) λ0 while C(t + 1) ≥ w0 λ0 · λt0 ; dividing and
canceling λt0 > 0 produces (4).
Theorem 4.8 (Exact Product-Lattice Volume Invariance; Lean Headline 39). On an N -site
product lattice with local partition factor Z1 > 0 and single-site connected correlator C1 , the
normalized local correlator satisfies
Z1N C1
C1
=
N +1
Z1
Z1

∀N ∈ N,

canceling all N spectator sites identically and removing the ecN trace inflation.
Figure 2 contrasts the catastrophic volume-scaling collapse of naive trace estimators against the
exact monotone convergence and two-sided sandwich (4) of the volume-free connected-correlator
estimator.

5

Pillar 3: Kogut–Susskind Hamiltonian vs. Wilson Transfer
Matrix and 3D/4D Dimensional Mismatch

Version 1’s Theorem 3.1 also suffered from a dimensional mismatch: substituting a four-dimensional
isotropic Euclidean effective action directly onto a three-dimensional spatial gauge orbit space.
We formalize both the exact algebraic relation between the Kogut–Susskind Hamiltonian and
the Wilson/Strang–Trotter transfer matrix on minimal gauge clusters and the exact 4D-vs.-3D
plaquette and orbit-space dimension mismatches.

5.1

Exact 1-Plaquette Kogut–Susskind Spectrum and BCH O(a3 ) Discretization Defect

On a single Z2 spatial plaquette in temporal gauge, the gauge-invariant Hilbert space is twodimensional, spanned by plaquette eigenvalues σ = ±1. The Kogut–Susskind Hamiltonian [4]
decomposes into non-commuting magnetic potential A and electric kinetic operator B:
!

A := γ(I−σz ) =

0 0
,
0 2γ

!

B := κ(I−σx ) =

κ −κ
,
−κ κ

!

HKS (γ, κ) := A+B =

where γ > 0 is the magnetic coupling and κ > 0 is the electric coupling.
10

κ
−κ
,
−κ κ + 2γ
(5)


1.0

(a) Volume-scaling trace-gap collapse (r = 1/2)

Exact Theorem 4.7 sandwich
Effective mass meff(t) = −ln(C(t + 1)/C(t))
Upper envelope −ln Rlo(t)
Exact gap −ln(3/4) ≈ 0.2877

0.9

Effective mass meff(t)

0.5

Extracted gap estimate

(b) Volume-free OS connected-correlator extraction

1.0

0.0

−0.5
−1.0

Naive trace est., N = 1
Naive trace est., N = 8
Naive trace est., N = 32
Naive trace est., N = 256
True gap ΔH = ln 2 (and local CO)

−1.5
−2.0
2

4

6

8

10

Euclidean temporal separation t

12

0.8
0.7
0.6
0.5
0.4
0.3

14

0

1

2

3

4

5

6

7

Euclidean temporal separation t

8

9

10

Figure 2: (a) Volume-scaling collapse of the naive trace gap estimator − 1t ln((1 + rt )N − 1) at
r = 1/2 across spatial volumes N ∈ {1, 8, 32, 256} (Theorem 4.1), compared with the volumeindependent true gap ln 2. (b) Exact monotone convergence of the connected-correlator effective
mass meff (t) = − ln(C(t + 1)/C(t)) inside the volume-free two-sided Theorem 4.7 sandwich for
the 4-mode rational benchmark (w = (1/2, 1/4, 1/6, 1/12), λ = (3/4, 1/2, 1/4, 1/8)).
Theorem 5.1 (Exact Kogut–Susskind Spectrum and Pythagorean Witness; Lean Headlines 40–43).
For any γ, κ, ∆ > 0 in an ordered field R satisfying ∆2 = γ 2 + κ2 , the Hamiltonian HKS (γ, κ) has
exact eigenvalues E0 = κ + γ − ∆ > 0 and E1 = κ + γ + ∆ with orthogonal eigenvectors (κ, ∆ − γ)⊤
and (∆ − γ, −κ)⊤ , and exact spectral gap ∆KS = E1 − E0 = 2∆. On the rational Pythagorean
witness (γ, κ) = (3, 4) (∆ = 5), E0 = 2, E1 = 12, ∆KS = 10, and the exact ground-state probability
measure is µKS
0 = (4/5, 1/5), separated by 3/10 from the flat electric limit (1/2, 1/2) and by 1/5
from the pure magnetic classical ground state (1, 0).
The symmetric Wilson transfer matrix corresponds to a Strang–Trotter splitting [17] S(a) =
e−aA/2 e−aB e−aA/2 of e−aHKS = e−a(A+B) . We establish its exact algebraic truncation through
order a3 and the exact closed-form O(a2 ) effective-Hamiltonian shift.
Theorem 5.2 (Symmetric Strang–Trotter O(a2 ) Agreement and Exact O(a3 ) BCH Defect; Lean
Headlines 44–47). Let R be any ordered field and let A, B ∈ M2 (R) be arbitrary 2 × 2 matrices.
1. The cubic Taylor expansion S3 (a) = E3 (− a2 A)E3 (−aB)E3 (− a2 A) matches E3 (−a(A + B))
identically at orders a0 , a1 , and a2 .
2. The exact a3 matrix coefficient of S3 (a) − E3 (a) equals the nested commutator expression


coeff a3 S3 (a) − E3 (a) =

1
1
[A, [A, B]] − [B, [B, A]].
24
12

3. For the Kogut–Susskind operators (5), the nested commutators are explicitly non-vanishing:
!

[A, [A, B]] =

!

0
−4γ 2 κ
,
2
−4γ κ
0

[B, [B, A]] =

−4γκ2
0
.
0
4γκ2

(2)

1
1
4. Consequently, the O(a2 ) effective Hamiltonian Heff (a) := A+B+a2 12
[B, [B, A]]− 24
[A, [A, B]]


(2)

preserves the trace (Tr Heff = Tr HKS ) while shifting its traceless magnetic splitting and electric
off-diagonal entry to
a2 κ2
γeff (a) = γ 1 +
3

!

,

11

a2 γ 2
κeff (a) = κ 1 −
6

!

,


(2)

giving the exact squared spectral gap of the truncated operator Heff (a):

4
4 2 1 2
(2)
2
∆eff (a)2 = 4 γeff
+ κ2eff = ∆2KS + a2 γ 2 κ2 + a4 γ 2 κ2
κ + γ ,
3
9
9


(6)

and hence ∆Strang (a)2 = ∆2KS + 43 a2 γ 2 κ2 + O(a4 ) for the full Strang–Trotter matrix S(a) (which
(2)

carries additional O(a4 ) higher-order BCH terms beyond Heff ).
Remark 5.3 (Sign Verification Caught by Formalization). Note the crucial opposing signs of
the O(a2 ) coupling renormalizations in Theorem 5.2(4): [B, [B, A]] = −4γκ2 σz increases the
1
magnetic splitting by + 13 a2 γκ2 , while − 24
[A, [A, B]] decreases the electric hopping by − 16 a2 γ 2 κ.
2 + κ2 is strictly positive
Because 2 · (1/3) − 2 · (1/6) = +1/3, their net contribution to γeff
eff
1 2 2 2
4 2 2 2
2
(+ 3 a γ κ , yielding + 3 a γ κ in ∆eff ). This exact sign cancellation was machine-verified directly
by Lean 4.36.0 and independently confirmed by exact matrix exponentials in Figure 3(a).

5.2

Isotropic Wilson Distortion, 4D/3D Dimensional Mismatch, and Truncated SU(2) Cross-Check

Theorem 5.4 (Isotropic Wilson Positive Definiteness and Finite-Coupling Distortion; Lean
Headlines 48–49 and!52). For u = eβ > 1, the isotropic 1-plaquette Z2 Wilson transfer matrix
u2 u−1
Tiso (u) =
has Tr(Tiso ) = u2 + 1 > 0 and det(Tiso ) = u2 − u−2 > 0, hence is strictly
u−1
1
positive definite. At u = 2 (Tr = 5, det = 15/4), its eigenvalues satisfy the exact rational enclosure
1
Λ1
1
<
< ,
5
Λ0
4
√
strictly
separated from the naive kinetic-omitting diagonal ratio 1/4 (exact value (5 − 10)/(5 +
√
10)). Moreover, imposing isotropic coupling equality aγ = aκ at a > 0 forces γ = κ, making it
impossible to dial independent electric and magnetic couplings in the time-continuum limit without
anisotropic lattice couplings βs ̸= βt .
Proof. At u = 2, Λ0 satisfies (Λ0 − 4)(Λ0 − 1) = Λ20 − 5Λ0 + 4 = 4 − 15/4 = 1/4 > 0. Since
Λ0 > Λ1 and Λ0 + Λ1 = 5, we have Λ0 > 5/2 > 1, forcing Λ0 > 4 and Λ1 = 5 − Λ0 < 1, whence
Λ1 /Λ0 < 1/4. Similarly, Λ0 ≥ 25/6 would force (Λ0 − 4)(Λ0 − 1) ≥ (1/6)(19/6) = 19/36 > 1/4,
contradiction; hence Λ0 < 25/6, Λ1 > 5/6, and Λ1 /Λ0 > 1/5.
Theorem 5.5 (4D vs. 3D Plaquette and Gauge-Orbit Dimensional Mismatch; Lean Headlines 50–51). On a periodic hypercubic lattice of side L:
1. For every L ≥ 1, the 4D Euclidean action contains 6L4 plaquettes (3L4 spatial and 3L4
temporal), versus 3L3 spatial plaquettes on a 3D time slice—an exact ratio of 2L that diverges
linearly with L.
2. Per Lie-algebra generator in the regular/free-action sector (up to finite-center stabilizer adjustments), the gauge-orbit dimension of a periodic d-torus is (d−1)Ld +1, giving dim B4 = 3L4 +1
in 4D versus dim B3 = 2L3 + 1 in 3D. For every L ≥ 3, dim B4 > 3 dim B3 .
Example 5.6 (Explicit 3-State Positive-Definite Transfer Model Cross-Check). To confirm that
Euclidean-to-ground-state measure separation is not an artifact of two-state models, Suite 6 of
src/verify_zero_float.py verifies an explicit integer 3-state positive-definite toy transfer matrix
T = DKD (modeled on a three-level j ∈ {0, 1/2, 1} character truncation, with D = diag(3, 2, 1)
and positive-definite symmetric kernel K = [[10, 3, 1], [3, 10, 3], [1, 3, 10]]):




90 18 3


T = 18 40 6  ,
3 6 10

Tr(T ) = 140,

Tr(T 2 ) = 10538,

12

det(T ) = 29808 > 0.


Sylvester’s criterion proves strict positive definiteness (90 > 0, 3276 > 0, 29808 > 0). Testing the
Euclidean potential candidate d = (3, 2, 1)⊤ (whose normalized square is µpot = (9/14, 4/14, 1/14))
yields coordinatewise Rayleigh ratios (T d)i /di = (103, 70, 31), which are pairwise distinct—proving
algebraically without floating-point arithmetic that µpot =
̸ |Ψ0 |2 in the non-Abelian spin truncation
as well.

Exact Strang-Trotter Δeff(a)2 − Δ2KS
Leading BCH + 43 a2γ2κ2
(2)
Effective Heff
exact Δ2 shift

20
15
10
5
0
0.00

0.05

0.10

0.15

0.20

Temporal lattice spacing a (at γ = 3, κ = 4)

(b) Perturbative operator-conjugation RG stability

0.25

Normalized operator defect η = ε/Λ20

Squared spectral-gap shift Δ2eff − Δ2KS

(a) Kogut-Susskind vs. Wilson O(a2) discretization shift

0.20
0.15
0.10
0.05
0.00

0.25

Strict contraction: (θ 2 + η)/(1 − η) < θ
Cascade breakdown / non-contraction
(√ 2 −η1,
Sharp Peak
boundary
= 2θ√(12−) θ)/(1 + θ)
* (θ3) −

0.0

0.2

0.4

0.6

Current spectral ratio θ = Λ1/Λ0

0.8

1.0

Figure 3: (a) Exact squared spectral-gap shift ∆eff (a)2 − ∆2KS of the symmetric Wilson/Strang–
Trotter transfer matrix S(a) = e−aA/2 e−aB e−aA/2 at (γ, κ) = (3, 4), compared with the machine(2)
checked leading BCH term + 43 a2 γ 2 κ2 and exact Heff curve (6) (Theorem 5.2). (b) Sharp
perturbative operator-conjugation
RG contraction phase diagram η < θ(1 − θ)/(1 + θ) (Theo√
√
rem 6.3), peaking at ( 2 − 1, 3 − 2 2).

6

Pillar 4: Conditional Finite-Lattice Synthesis, Operator-Conjugation
RG Stability, and Continuum Scope Firewall

Having established the sharp obstructions of Pillars 1–3, we now assemble the legitimate, formally
verified conditional synthesis on finite lattices and state the exact algebraic conditions required
for genuine RG gap doubling.

6.1

Master Three-Way Finite-Lattice Equivalence

Theorem 6.1 (Conditional Finite-Lattice Synthesis; Lean Headlines 53–55, 61, 65). Let T be a
reflection-positive 2 × 2 transfer matrix with positive ground state ψ = (ψ1 , ψ2 )⊤ (Λ0 > 0), excited
eigenvalue 0 ≤ Λ1 < Λ0 , ground-state measure µ0 = |Ψ0 |2 , and Doob h-transform chain P from
(1). For any γ ∈ R:
1. Doob Poincaré ⇐⇒ Transfer Gap: The ground-state Dirichlet form satisfies Eµ0 (f ) ≥
γ Varµ0 (f ) for all f ∈ R2 if and only if Λ1 /Λ0 ≤ 1 − γ.
2. Transfer Gap =⇒ Connected-Correlator Decay: Whenever Λ1 /Λ0 ≤ 1 − γ, every
observable f ∈ R2 obeys Cf (t) = Varµ0 (f )(Λ1 /Λ0 )t ≤ Varµ0 (f )(1 − γ)t for all t ∈ N.
3. General Finite-Spectrum Equivalence and Spatial Clustering: For any K-mode
P
t
nonnegative spectral sum C(t) = K−1
j=0 wj λj , uniform spectral bound λj ≤ θ implies C(t) ≤
C(0)θt for all t; conversely, C(t) ≤ Aθt implies wk λtk ≤ Aθt for every active mode k < K; and
any covariance bounded by C0 θd (C0 > 0, 0 < θ < 1) strictly contracts at every unit separation
step d 7→ d + 1.

13


6.2

Exact Operator-Conjugation Doubling and Sharp Perturbative Stability

As noted in Version 1’s erratum, the cleanest legitimate mechanism for RG gap doubling replaces
global trace matching with an operator-level conjugation relation Tn+1 ∼ Tn2 (up to an explicitly
bounded operator-norm perturbation ε).
Theorem 6.2 (Operator-Conjugation Doubling and Telescoping Cascade; Lean Headlines 56–58).
If Λ0,n+1 = Λ20,n and Λ1,n+1 = Λ21,n (Λ0,n ̸= 0), then the spectral ratio squares identically:
K
θn+1 = θn2 . Iterating K exact conjugation steps gives θK = θ02 , strictly contracting at every step
for 0 < θ0 < 1 with zero volume-dependent trace error.

Theorem 6.3 (Rayleigh Stability, Contraction Boundary, and Prefactor Correction; Lean Headlines 59, 60, 6
Algebraic Rayleigh Bound: Suppose a perturbed coarse-grained transfer operator satisfies
Λ′0 ≥ Λ20 − ε and 0 ≤ Λ′1 ≤ Λ21 + ε with 0 ≤ ε < Λ20 . Setting θ := Λ1 /Λ0 and η := ε/Λ20 , the
perturbed spectral ratio obeys
Λ′1
θ2 + η
≤
,
Λ′0
1−η
with equality attained by the extremal Weyl perturbation Λ′0 = Λ20 − ε, Λ′1 = Λ21 + ε.
2. Exact Contraction Boundary of the Rayleigh Bound: For 0 < θ < 1 and η < 1, the
worst-case Rayleigh bound (θ2 + η)/(1 − η) strictly contracts below θ if and only if
η < η∗ (θ) :=

θ(1 − θ)
.
1+θ

(7)

In particular, at θ = 1/2, η∗ (1/2) = 1/6: the bound strictly contracts at η = 1/7 and strictly
exceeds θ (attained by the extremal perturbation) at η = 1/5.
3. Prefactor Renormalization Correction: Whenever a factorization error carries prefactor
Cfact > 1 against base floor δ > 0, setting Cfact = 1 without renormalizing κ̃ = κ′ − log Cfact
strictly understates the error floor by (Cfact − 1)δ > 0.
Proof. For (1), dividing Λ′1 ≤ Λ21 +ε by Λ′0 ≥ Λ20 −ε > 0 and canceling Λ20 yields (θ2 +η)/(1−η). For
(2), since 1−η > 0 and 1+θ > 0, (θ2 +η)/(1−η) < θ ⇐⇒ θ2 +η < θ−θη ⇐⇒ η(1+θ) < θ(1−θ).
Part (3) is immediate from Cfact δ − δ = (Cfact − 1)δ > 0.
Figure
occurs
√ 3(b) displays the sharp contraction phase boundary (7), whose global maximum
√
at θ = 2 − 1 ≈ 0.4142 with peak allowable normalized operator defect ηmax = 3 − 2 2 ≈ 0.1716.

6.3

Explicit Continuum and Clay Millennium Scope Firewall

Finally, we formalize the exact mathematical boundary separating finite-lattice spectral gaps
from continuum quantum field theory.
Theorem 6.4 (Continuum-Limit Scope Firewall; Lean Headlines 62–63). 1. Fixed Lattice-Unit
Gap Implies Infinite Physical Mass: If a lattice family maintains a fixed lattice-unit gap
∆lat (a) = c0 > 0 independent of lattice spacing a > 0, then for every target physical mass
M > 0, choosing 0 < a < c0 /M forces mphys (a) = c0 /a > M . Thus a fixed a-independent
lattice-unit gap produces a trivial infinitely massive continuum limit rather than a finite-mass
Yang–Mills theory.
2. Vanishing Lattice-Unit Gap Along Dyadic Scaling: Conversely, maintaining a finite
physical mass mphys = 1 along dyadic spacings ak = 2−k requires ∆lat (ak ) = 2−k , strictly
halving at every refinement step (∆lat (ak+1 ) = ∆lat (ak )/2 < ∆lat (ak )).

14


7

Machine-Checked Verification Architecture and Reproducibility

Every theorem and exact rational witness reported in Sections 2–6 is verified by two independent
computational layers archived in public MIT repository lluiseriksson/euclidean-transfer-spectral-synth
(tag v1.0.1):
1. Standalone Zero-Mathlib Lean 4.36.0 Formalization: Five modular theorem libraries
plus AuditAxioms.lean, compiled with -DwarningAsError=true. All 65 headline theorems
(Table 2) are checked by lake build and lake env lean lean/AuditAxioms.lean with zero
sorry, zero admit, zero native_decide, zero compiler warnings, and axioms strictly within
[propext, Classical.choice, Quot.sound].
2. AST-Audited Zero-Float Python/SymPy Suite: src/verify_zero_float.py and
tests/test_verification.py use strictly exact Python integers, fractions.Fraction, and
SymPy symbolic algebra. An automated AST check certifies 0 float literals, 0 float()
casts, and 0 .evalf()/.N() calls. All 6/6 exact suites and 8/8 pytest -v -W error
tests pass and export exact rational certificates to data/verification_summary.json.

Table 2: Module-by-module inventory of the 65 audited Lean 4.36.0 headline theorems (namespace
EuclideanTransferSynthesisV2) and matching exact SymPy/pytest verification suites.
Lean 4.36.0 Module

Mathematical Scope

Theorems

Exact Python/S

OrderedFieldCore.lean
MeasureSeparation.lean
TransferTraceObstructions.lean
KogutSusskindWilsonBridge.lean
ConditionalFiniteLatticeSynthesis.lean
AuditAxioms.lean

Ordered-field CS, Bernoulli/quad, Var, geom
Doob gap, time-slice, DKD witness, log w
Volume collapse, erratum CEs, OS correlator
KS spectrum, BCH O(a3 ), iso Wilson, 4D/3D
3-way equiv, conjugation, η∗ (θ), firewall
Exhaustive #print axioms gate

12
13
14
13
13
65 audited

AST zero-float aud
Suite 1 + Suite 6 (
Suite 2 + Suite 3
Suite 4
Suite 5
test_lean_source

8

Discussion, Limitations, and Open Structural Problems

This reconstruction turns an initially overreaching synthesis into a sharp, formally verified map of
what does and does not work at the Euclidean-to-Hamiltonian transfer interface on finite lattices.
Three limitations and open problems deserve explicit statement:
1. Finite-Dimensional Model Scope: Our explicit witnesses in Pillars 1 and 3 operate on
two-state Z2 and three-state truncated SU(2) single-plaquette systems, whereas Pillars 2 and 4
establish arbitrary finite-K spectral sums and arbitrary N -site tensor products. Extending the
closed-form BCH effective-Hamiltonian shift (6) to full continuous non-Abelian SU(Nc ) plaquette Hamiltonians on multi-plaquette 3D lattices requires non-Abelian Peter–Weyl character
expansions and remains open.
2. Operator-Norm Control for Non-Perturbative RG Blocking: Theorem 6.3 proves
that operator-level conjugation Tn+1 ≈ U Tn2 U −1 cleanly circumvents volume-dependent trace
collapse provided the normalized defect stays strictly below η∗ (θ) = θ(1−θ)/(1+θ). Establishing
such operator-norm closeness for Balaban’s four-dimensional block-spin renormalization maps
in the non-perturbative large-field regime remains an open constructive problem.
3. Continuum Reconstruction Boundary: As formalized in Theorem 6.4, passing from
finite-lattice spectral gaps to a finite physical mass mphys > 0 in the a → 0 continuum limit
requires asymptotically free coupling renormalization g02 (a) ∼ 1/ ln(1/(aΛ)) together with
uniform control of Osterwalder–Schrader axioms in infinite volume [12]. Nothing in the present
finite-lattice theory resolves that Millennium problem.
15


A

Exact Rational Witness Certificate Ledger

Table 3 collects the principal exact rational witnesses exported by src/verify_zero_float.py
into data/verification_summary.json and machine-checked in Lean 4.36.0. Every entry is
exact over Q without floating-point approximation.
Table 3: Summary of exact rational certificates verified simultaneously by Lean 4.36.0 and the
AST-audited zero-float SymPy suite.
Quantity / Witness

Exact Value

Lean Theorem / Suite Reference

Pythagorean T = DKD eigenvalues
Ground-state vs. Euclidean potential
Measure separation µ0 (1) −
µpot (1)
Poincaré
distortion
Varµ0 / Varµpot
Doob vs. 1-step Markov gap

Λ0 = 429, Λ1 = 21

pythagorean_dkd_spectrum
(Suite 1)
pythagorean_dkd_measure_separation

Unbounded distortion at s =
1/100
Exact-trace witness Q4 (M = 4)

µ0 (1) = 16/17, µpot (1) =
9/10
7/170 > 0
1600/2601 < 1

pythagorean_dkd_measure_separation
pythagorean_dkd_poincare_distortion

136/143 − 6848/7849
88200/1122407
> 9/(25s2 ) = 3600

=

euclidean_one_step_vs_doob_gap_separation

Finite-error δn+1 at δ̄ = 1/100

199/79601 ≤ 1/400

4-mode OS effective-mass ratio
R(0), R(7)
KS Pythagorean witness (γ, κ) =
(3, 4)
BCH O(a2 ) squared gap shift coeff.
Isotropic Wilson u = 2 spectral
ratio
Perturbative threshold η∗ (1/2)

53/96
→
10274817/13832200 ↑ 3/4
E0 = 2, E1 = 12, ∆KS = 10

poincare_distortion_unbounded
(Suite 1)
exact_trace_counterexample_witness
(Suite 2)
finite_error_window_counterexample
(Suite 2)
effective_mass_ratio_lower_sandwich
(Suite 3)
ks_pythagorean_witness (Suite 4)

+(4/3) γ 2 κ2

ks_wilson_effective_hamiltonian_shift

Truncated SU(2) 3-state witness

23211/22192 (β/α2 = 1/2)

√
√
1/5 < (5 − 10)/(5 + 10) <
1/4
1/6 (1/7 contracts, 1/5 expands)
Tr = 140, det = 29808,
T d/d = (103, 70, 31)

isotropic_wilson_vs_naive_action_mismatch
perturbative_cascade_threshold
(Suite 5)
Suite 6 (verify_zero_float.py)

Acknowledgments and Competing Interests
The author declares no competing financial interests. All Lean 4.36.0 proofs, zero-float SymPy
verification scripts, and figure generators were developed and verified independently and are
publicly archived under the MIT license.

References
[1] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.
[2] Konrad Osterwalder and Erhard Seiler. Gauge field theories on a lattice. Annals of Physics,
110(2):440–471, 1978.
[3] Erhard Seiler. Gauge Theories as a Problem of Constructive Quantum Field Theory and
Statistical Mechanics, volume 159 of Lecture Notes in Physics. Springer, Berlin, 1982.

16


[4] John Kogut and Leonard Susskind. Hamiltonian formulation of Wilson’s lattice gauge
theories. Physical Review D, 11(2):395–408, 1975.
[5] Michael Creutz. Gauge fixing, the transfer matrix, and confinement on a lattice. Physical
Review D, 15(4):1128–1136, 1977.
[6] Martin Lüscher. Construction of a selfadjoint, strictly positive transfer matrix for Euclidean
lattice gauge theories. Communications in Mathematical Physics, 54(3):283–292, 1977.
[7] James Glimm and Arthur Jaffe. Quantum Physics: A Functional Integral Point of View.
Springer, New York, 2nd edition, 1987.
[8] Tadeusz Balaban. Large field renormalization. II. Localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[9] Jonathan Dimock. The renormalization group according to Balaban. I. Small fields. Reviews
in Mathematical Physics, 25(7):1330010, 2013.
[10] Dominique Bakry and Michel Émery. Diffusions hypercontractives. In Séminaire de Probabilités XIX 1983/84, volume 1123 of Lecture Notes in Mathematics, pages 177–206. Springer,
1985.
[11] Richard Holley and Daniel Stroock. Logarithmic Sobolev inequalities and stochastic Ising
models. Journal of Statistical Physics, 46(5–6):1159–1194, 1987.
[12] Arthur Jaffe and Edward Witten. Quantum Yang–Mills theory. Clay Mathematics Institute
Millennium Prize Problem description, 2000.
[13] Lluis Eriksson. Entropy tensorization, Herbst concentration, and rotor Holley–Stroock
bounds for finite-volume lattice spin and gauge models. AIRR.SCIENCE Record ARR-20263TG8KQ8WTF9M4SP7 (v2), 2026.
[14] Lluis Eriksson. Geodesic convexity, O’Neill submersion curvature, and structural limits
of curvature methods on lattice gauge orbit spaces. AIRR.SCIENCE Record ARR-20264F24313TF996VSTG (v2), 2026.
[15] Lluis Eriksson. Integrated cross-scale derivative bounds, Polchinski Bakry–Émery flow, and
sharp windowed obstructions to multiscale log-Sobolev assembly. AIRR.SCIENCE Record
ARR-2026-62METTRRHF9Q081B (v2), 2026.
[16] Lluis Eriksson. Reflection positivity, gradient-flow monotonicity breakdown, and structural spectral obstructions on finite gauge lattices. AIRR.SCIENCE Record ARR-20266GVNY9YDSY8V9B86 (v2), 2026.
[17] Gilbert Strang. On the construction and comparison of difference schemes. SIAM Journal
on Numerical Analysis, 5(3):506–517, 1968.

17

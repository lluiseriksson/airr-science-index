# Self-Contained Petz Recoverability, Accardi-Cecchini Trace-Predual Duality, Takesaki Obstructions, and Split-Factor CMI Bounds

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5HG8P9BAQ78C5AB2/](https://airr.science/papers/ARR-2026-5HG8P9BAQ78C5AB2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5HG8P9BAQ78C5AB2/ARR-2026-5HG8P9BAQ78C5AB2-v2.pdf](https://airr.science/papers/ARR-2026-5HG8P9BAQ78C5AB2/ARR-2026-5HG8P9BAQ78C5AB2-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5HG8P9BAQ78C5AB2` (`v2`) · **Date:** `2026-12-05` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** AQFT, Petz recovery map, Accardi-Cecchini conditional expectation, Takesaki modular invariance, JRSWW twirled recovery, split property, Araki conditional mutual information, Lean 4 verification
- **AIRR-RATING-1.4 Screening:** 3.50/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265hg8p9baq78c5ab2.v2](https://n2t.net/ark:/77985/a1arr20265hg8p9baq78c5ab2.v2)

## How to Cite

> Lluis Eriksson (2026). Self-Contained Petz Recoverability, Accardi-Cecchini Trace-Predual Duality, Takesaki Obstructions, and Split-Factor CMI Bounds. AIRR.SCIENCE, ARR-2026-5HG8P9BAQ78C5AB2 (v2). https://airr.science/papers/ARR-2026-5HG8P9BAQ78C5AB2/

```bibtex
@article{arr_2026_5hg8p9baq78c5ab2,
  author  = {Lluis Eriksson},
  title   = {{Self-Contained Petz Recoverability, Accardi-Cecchini Trace-Predual Duality, Takesaki Obstructions, and Split-Factor CMI Bounds}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5HG8P9BAQ78C5AB2 (v2)},
  url     = {https://airr.science/papers/ARR-2026-5HG8P9BAQ78C5AB2/},
}
```

## Abstract

We resolve four structural defects in the Petz recovery and modular conditional expectation analysis of algebraic quantum field theory (AQFT) subsystems (substantially revising ARR-2026-5HG8P9BAQ78C5AB2 v1). First, in finite dimensions, we prove that Accardi-Cecchini trace-predual duality Tr(R_0^clear(X_B) Y) = Tr(X_B E_0^clear(Y)) and Schrodinger state preservation Tr(M_B E_0^clear(Y)) = c Tr(M_BC Y) hold universally across all dimensions (d_B, d_C), whereas omega-weighted pairings Tr(rho_BC Z R_0(X_B)) and Tr(rho_BC (E_0(Z) x I_C)(X_B x I_C)) generically disagree unless E_0(rho_BC Z) = rho_B E_0(Z). On full-rank SPD states with d_C >= 2, the latter condition never holds universally: on our 4x4 witness witSBC4, Takesaki unitality fails (4/5 != 1) with gap 9/520, while even Takesaki-invariant product states yield nonzero gaps (-576/8125 for diagonal S_B x diag(3,4) and -3/20 for maximally mixed S_B x I_4); exact zero discrepancy across all 64 basis pairs emerges on rank-1 C-supports rho_B x |0><0|_C. Second, on an 8x8 integer SPD tripartite state (witM8, Tr=159699), certified rational Cayley orthogonalization, Weyl eigenvalue bounds, and 4-point Gauss-Legendre Peano O(H^8) enclosures prove I(A:C|B) in [0.2989366386, 0.2989366387] nats while the unrotated (t=0) Petz defect reaches 0.3031171340 nats (Delta_0 >= +0.00418045 > 0), constructively refuting universal unrotated c_FR = 1. By contrast, the Junge-Renner-Sutter-Wilde-Winter (JRSWW) twirled map restores -ln F_sq(rho_ABC, (id_A x R_JRSWW)(rho_AB)) ~ 0.2825294384 nats (Delta_twirl <= -0.016105 < 0). Third, we give an elementary proof of -ln F_sq(rho, sigma) <= D(rho || sigma) (including equality characterization and asymptotic tightness of c = 1) via Caves's geometric-mean measurement, Petz-Uhlmann data processing, and Jensen's inequality, and eliminate Type III_1 infinity-minus-infinity subtraction using Araki's single-split and double-split CMI, obtaining I_omega^{double-split}(A:C|B) as the limit along genuine unital finite-dimensional matrix subalgebras in a Doplicher-Longo double split. Standalone Lean 4.36.0 proves 16 declarations (0 sorryAx) and an AST-audited zero-float Python suite (ZERO_FLOAT_AST_CLEAN, 24/24 mutations, pytest 4/4) confirms all bounds.

## Full Text

Self-Contained Petz Recoverability, Accardi–Cecchini
Trace–Predual Duality, Takesaki Obstructions, and
Split-Factor CMI Bounds
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 5, 2026
Abstract
We resolve four structural defects in the Petz recovery and modular conditional ex-
pectation analysis of algebraic quantum field theory (AQFT) subsystems (substantially
revising ARR-2026-5HG8P9BAQ78C5AB2 v1). First, in finite dimensions, we prove that Accardi–
Cecchini trace–predual duality Tr(Rclear
0
(XB) Y ) = Tr(XB Eclear
0
(Y )) and Schrödinger state
preservation Tr(MBEclear
0
(Y )) = c Tr(MBCY ) hold universally across all dimensions (dB, dC),
whereas ω-weighted pairings Tr(ρBCZR0(XB)) and Tr(ρBC(E0(Z) ⊗IC)(XB ⊗IC)) gener-
ically disagree unless E0(ρBCZ) = ρBE0(Z). On full-rank SPD states with dC ≥2, the
latter condition never holds universally: on our 4 × 4 witness witSBC4, Takesaki unitality
fails (4/5̸ = 1) with gap 9/520, while even Takesaki-invariant product states yield nonzero
gaps (−576/8125 for diagonal SB ⊗diag(3, 4) and −3/20 for maximally mixed SB ⊗I4);
exact zero discrepancy across all 64 basis pairs emerges on rank-1 C-supports ρB ⊗|0⟩⟨0|C.
Second, on an 8 × 8 integer SPD tripartite state (witM8, Tr = 159699), certified rational
Cayley orthogonalization, Weyl eigenvalue bounds, and 4-point Gauss–Legendre Peano
O(H8) enclosures prove I(A : C|B) ∈[0.2989366386, 0.2989366387] nats while the unrotated
(t = 0) Petz defect reaches 0.3031171340 nats (∆0 ≥+0.00418045 > 0), constructively
refuting universal unrotated cFR = 1. By contrast, the Junge–Renner–Sutter–Wilde–Winter
(JRSWW) twirled map restores −ln Fsq(ρABC, (idA ⊗RJRSWW)(ρAB)) ≈0.2825294384 nats
(∆twirl ≤−0.016105 < 0). Third, we give an elementary proof of −ln Fsq(ρ, σ) ≤D(ρ∥σ)
(including equality characterization and asymptotic tightness of c = 1) via Caves’s geometric-
mean measurement, Petz–Uhlmann data processing, and Jensen’s inequality, and eliminate
Type III1 ∞−∞subtraction using Araki’s single-split and double-split CMI, obtaining
Idouble-split
ω
(A : C|B) as the limit along genuine unital finite-dimensional matrix subalge-
bras in a Doplicher–Longo double split. Standalone Lean 4.36.0 proves 16 declarations
(0 sorryAx) and an AST-audited zero-float Python suite (ZERO_FLOAT_AST_CLEAN, 24/24
mutations, pytest 4/4) confirms all bounds.
Contents
1
Introduction and Summary of v1 →v2 Revisions
2
2
Self-Contained Recovery Bound and Split-Factor AQFT CMI
3
2.1
Split-Factor Regularization in Continuum AQFT . . . . . . . . . . . . . . . . . .
4
3
Accardi–Cecchini Predual Duality and Exact Takesaki Obstructions
5
4
Falsification of Unrotated (t = 0) Petz Recovery Bound vs. JRSWW
7
5
Positive Regimes: C–Q Markov and Commuting Decay Benchmark
8
1
AIRR.SCIENCE  ·  ARR-2026-5HG8P9BAQ78C5AB2 v2  [Quantum Physics]  5 Dec 2026


6
Formal Verification in Lean 4.36.0 and Zero-Float Interval Audit
9
7
Conclusion and Honest Scope
10
1
Introduction and Summary of v1 →v2 Revisions
Local von Neumann algebras M(O) associated with bounded spacetime regions O in relativistic
algebraic quantum field theory (AQFT) are generically of Type III1 [12]. Consequently, entropy
combinations written naively as finite-dimensional subtractions S(ρAB) + S(ρBC) −S(ρB) −
S(ρABC) are ill-defined (∞−∞), while the existence of a faithful ω-preserving normal conditional
expectation E : MBC →MB is tightly restricted by Takesaki’s modular invariance criterion [2, 1].
Quantitative recoverability across an intervening buffer B via Petz’s recovery map [3, 4] and its
rotated extensions [8, 9] therefore demands careful separation of algebraic predual identities,
modular invariance hypotheses, and continuum split-factor regularizations.
Version 1 of this record (ARR-2026-5HG8P9BAQ78C5AB2 v1) asserted a universal unrotated
(t = 0) Petz recovery inequality with cFR = 1 across 40/40 synthetic realizations (which persisted
in the mirrored ai.vixra v2 snapshot), conflated trace–predual duality with an ω-weighted
conditional expectation pairing in its original v1 formulation, and subtracted diverging local
Type III entropies. Table 1 summarizes the four structural faults resolved in the present v2
rescue.
Table 1: Diagnostic audit of ARR-2026-5HG8P9BAQ78C5AB2 v1 defects and certified v2 resolutions.
Structural Issue in v1
Verified Counterexample /
Cause
Rigorous Resolution in v2
Conflating predual
duality with ω-weighted
CE pairing
Gap persists on witSBC4 (9/520,
unitality E0(XB ⊗IC)01 = 4/5,
defect 1/5), product SB ⊗diag(3, 4)
(−576/8125), and even SB ⊗I4
(−3/20)
Proven exact
Tr(R0(X)Y ) = Tr(XE0(Y ))
universally, exact discrepancy
formula, and rank-1 C invariance
(Lean Thms. 7–10, 12, Cert. C1)
Claimed universal
unrotated (t = 0) Petz
inequality with cFR = 1
On SPD witness witM8
(Tr = 159699), Erec,0 −I(A :
C|B) ≥+0.00418045 > 0
Constructive refutation of unrotated
cFR = 1; Peano O(H8)-certified
JRSWW satisfaction
(∆twirl ≤−0.016105, Thm. 4.1)
External black-box
reliance on Fawzi–Renner
without complete proof
Invoked external recovery oracle for
cFR = 1 outside modular-decoupled
states
Elementary Caves–Jensen proof of
−ln Fsq(ρ, σ) ≤D(ρ∥σ) (via DPI
and Jensen) with equality iff and
c = 1 tightness (Thm. 2.1, Rem. 2.2)
Type III1 entropy
subtraction
SAB +SBC −SB −SABC
(∞−∞)
Divergent local entropies and
non-existence of finite projections
in Type III1 algebras
Split-factor Araki CMI without
∞−∞subtraction: single-split
Isplit
ω
(A : C|B) and double-split
Idouble-split
ω
(A : C|B) =
limn Iω|An(A : C|B) on unital
subalgebras (Def. 2.3, Prop. 2.4)
Conventions.
All entropies, relative entropies, and fidelity defects are evaluated in natural
logarithms (nats). For finite-dimensional positive definite density matrices ρ, σ, Uhlmann’s root
fidelity [6] is F(ρ, σ) := ∥√ρ√σ∥1 = Tr
q√ρ σ √ρ = ∥√σ√ρ∥1 = Tr
q√σ ρ √σ (symmetric
under ρ ↔σ since ∥A∥1 = ∥A†∥1), and squared fidelity is Fsq(ρ, σ) := F(ρ, σ)2.
2


2
Self-Contained Recovery Bound and Split-Factor AQFT CMI
We establish the complete finite-dimensional inequality −ln Fsq(ρ, σ) ≤D(ρ∥σ), including its
equality condition and sharp constant cFR = 1, using elementary projective measurements.
Theorem 2.1 (Self-Contained Caves–Jensen Recovery Bound). Let ρ, σ be strictly positive
definite density matrices on a finite-dimensional Hilbert space H. Then
−ln Fsq(ρ, σ) ≤D(ρ∥σ),
(1)
where D(ρ∥σ) := Tr
ρ(ln ρ −ln σ)
 is Umegaki’s relative entropy in nats. Moreover:
(a) Equality holds in (1) if and only if ρ = σ.
(b) The prefactor c = 1 in the general bipartite inequality −ln Fsq(ρ, σ) ≤c D(ρ∥σ) is tight.
Proof. Define X :=
q
σ1/2ρ σ1/2 > 0 (so X2 = σ1/2ρ σ1/2) and the invertible Hermitian positive
definite observable M := σ−1/2Xσ−1/2 > 0 (the Fuchs–Caves quantum geometric-mean opera-
tor [7]). Since M > 0, it admits a spectral resolution M = Pd
k=1 λkEk into orthogonal rank-one
projections {Ek}d
k=1 (Pd
k=1 Ek = I, EkM = MEk = λkEk, λk > 0). By direct cancellation,
MσM = σ−1/2Xσ−1/2σσ−1/2Xσ−1/2 = σ−1/2X2σ−1/2 = ρ.
(2)
Setting pk := Tr(Ekρ) > 0 and qk := Tr(Ekσ) > 0, cyclicity of the trace yields
pk = Tr(Ekρ) = Tr(EkMσM) = Tr(MEkMσ) = λ2
k Tr(Ekσ) = λ2
kqk,
(3)
so λk =
p
pk/qk for every k. Summing over k gives
d
X
k=1
√pkqk =
d
X
k=1
λk Tr(Ekσ) = Tr(Mσ) = Tr
σ1/2Mσ1/2 = Tr(X) = F(ρ, σ),
(4)
where the last step uses F(ρ, σ) = ∥√ρ√σ∥1 = ∥√σ√ρ∥1 = Tr
q
σ1/2ρσ1/2 = Tr(X).
Consider the quantum-to-classical measurement CPTP channel M(τ) := Pd
k=1 Tr(Ekτ) |k⟩⟨k|
(which maps matrices into diagonal commutative density operators rather than performing
block pinching). By Petz–Uhlmann monotonicity of quantum relative entropy under CPTP
maps [5, 3, 6],
DKL(p∥q) =
d
X
k=1
pk ln
pk
qk

= D
M(ρ)


 M(σ)
 ≤D(ρ∥σ).
(5)
On the other hand, because g(x) = −ln x is strictly convex on (0, ∞) and P
k pk = 1 with pk > 0,
Jensen’s inequality gives
1
2 DKL(p∥q) =
d
X
k=1
pk

−ln
rqk
pk

≥−ln
 d
X
k=1
pk
rqk
pk
!
= −ln
 d
X
k=1
√pkqk
!
= −ln F(ρ, σ). (6)
Multiplying both sides by 2 yields −ln Fsq(ρ, σ) ≤DKL(p∥q) ≤D(ρ∥σ).
For (a), if ρ = σ then Fsq(ρ, ρ) = 1 and D(ρ∥ρ) = 0. Conversely, equality in (1) forces
equality in the Jensen step above; by strict convexity of −ln x and positivity pk > 0, the ratios
p
qk/pk must equal a single constant c > 0 for all k. Normalization P
k pk = P
k qk = 1 forces
c = 1, hence λk =
p
pk/qk = 1 for all k, so M = Pd
k=1 Ek = I and ρ = MσM = σ.
3


For (b), consider the qubit family ρδ = (1−δ4)|0⟩⟨0|+δ4|1⟩⟨1| and σδ = δ|0⟩⟨0|+(1−δ)|1⟩⟨1|
for δ ∈(0, 1/2). Then
F(ρδ, σδ) =
q
(1 −δ4)δ +
q
δ4(1 −δ) =
√
δ
1 + O(δ3/2)
,
(7)
−ln Fsq(ρδ, σδ) = −ln δ + O(δ3/2),
(8)
D(ρδ∥σδ) = (1 −δ4) ln 1 −δ4
δ
+ δ4 ln
δ4
1 −δ = −ln δ + O(δ4| ln δ|),
(9)
so limδ→0+ −ln Fsq(ρδ,σδ)
D(ρδ∥σδ)
= 1, establishing asymptotic tightness of c = 1 over general bipartite
positive definite state pairs in (1). Even at moderate δ = 1/64, Suite C certifies a ratio exceeding
0.999069.
Remark 2.2 (Exact Decoupled Regimes Turning D(ρABC∥σ) into I(A : C|B)). Let σ :=
(idA ⊗R0)(ρAB) be the normalized density matrix produced by the unrotated Petz map. In either
of the following modular-decoupled finite-dimensional regimes, D(ρABC∥σ) = I(A : C|B) holds
identically, so Theorem 2.1 immediately yields −ln Fsq(ρABC, (idA ⊗R0)(ρAB)) ≤I(A : C|B)
with cFR = 1 and no external black-box oracle:
(i) Product BC marginal (ρBC = ρB ⊗ρC, Takesaki invariance of B(HB) inside
B(HB ⊗HC)): Here (idA ⊗R0)(ρAB) = ρAB ⊗ρC cleanly, giving D(ρABC ∥ρAB ⊗ρC) =
S(ρAB) + S(ρC) −S(ρABC) = I(A : C|B).
(ii) Classical-B block-diagonal states (ρABC = P
b pb|b⟩⟨b|B⊗ρAC|b): Here both [ρBC, ρB⊗
IC] = 0 and [ρAB, IA⊗ρB] = 0 hold blockwise, so (idA ⊗R0)(ρAB) = P
b pb|b⟩⟨b|B ⊗(ρA|b⊗
ρC|b) is a valid normalized density matrix with D(ρABC ∥(idA ⊗R0)(ρAB)) = P
b pbI(A :
C)ρAC|b = I(A : C|B).
Notice that [ρBC, ρB ⊗IC] = 0 alone does not imply D(ρABC∥σ) = I(A : C|B) in general
(outside decoupled regimes such as (i)–(ii), ρ−1/2
B
ρABρ−1/2
B
⊗IC need not commute with ρ1/2
BC
even when [ρBC, ρB ⊗IC] = 0, while Section 4 constructs an explicit non-decoupled SPD state
witM8 where the unrotated bound strictly fails).
2.1
Split-Factor Regularization in Continuum AQFT
To formulate conditional mutual information in Type III1 Haag–Kastler nets without ∞−∞
subtraction, consider first a single spacetime collar separating A from BC. By the Doplicher–
Longo and Buchholz–D’Antoni–Longo split property [10, 11], there exists a Type I intermediate
factor NA with MA ⊂NA ⊂M′
BC, inducing a unitary equivalence NA ∨MBC ∼= NA ¯⊗MBC.
Definition 2.3 (Single-Split and Double-Split Araki Conditional Mutual Information). Let
ω be a faithful normal state on the single-split representation NA ¯⊗MBC (depending on the
chosen Type I split factor NA) satisfying Isplit
ω
(A : BC) := DAraki(ωABC ∥ωA ⊗ωBC) < ∞[5].
By monotonicity of Araki relative entropy under inclusion NA ¯⊗MB ⊂NA ¯⊗MBC, one has
0 ≤Isplit
ω
(A : B) ≤Isplit
ω
(A : BC) < ∞, so the single-split conditional mutual information is
unambiguously defined on [0, ∞) without ∞−∞indeterminacy by
Isplit
ω
(A : C|B) := Isplit
ω
(A : BC) −Isplit
ω
(A : B).
(10)
Moreover, when a Doplicher–Longo double split [10] yields mutually commuting Type I inter-
mediate factors MA ⊂NA ⊂M′
BC, MB ⊂NB ⊂(NA ∨MC)′, and MC ⊂NC ⊂(NA ∨NB)′
(so NA ∨NB ∨NC ∼= NA ¯⊗NB ¯⊗NC) with Idouble-split
ω
(A : BC) := DAraki(ω|NA ¯⊗NB ¯⊗NC ∥ω|NA ⊗
ω|NB ¯⊗NC) < ∞, Araki monotonicity under NA ¯⊗NB ⊂NA ¯⊗NB ¯⊗NC gives 0 ≤Idouble-split
ω
(A :
B) := DAraki(ω|NA ¯⊗NB ∥ω|NA ⊗ω|NB) ≤Idouble-split
ω
(A : BC) < ∞, and we define
Idouble-split
ω
(A : C|B) := Idouble-split
ω
(A : BC) −Idouble-split
ω
(A : B) ≥0.
(11)
4


By DPI under NA ¯⊗MBC ⊂NA ¯⊗NB ¯⊗NC and NA ¯⊗MB ⊂NA ¯⊗NB, the two split regulariza-
tions satisfy Isplit
ω
(A : BC) ≤Idouble-split
ω
(A : BC) and Isplit
ω
(A : B) ≤Idouble-split
ω
(A : B) (and
need not be equal when collar degrees of freedom carry correlations).
Because Type III1 subfactors MB, MC ⊂MBC possess no non-zero finite-rank projections,
finite-dimensional matrix approximations operate natively inside the double-split Type I tensor
product NA ¯⊗NB ¯⊗NC. To apply Petz–Uhlmann monotonicity rigorously, one must restrict ω to
genuine unital subalgebras rather than post-selected corner compressions ω(P · P)/ω(P).
Proposition 2.4 (Monotone Unital Mutual Information Convergence Along Double Splits).
Let ω be a faithful normal state on a pairwise-commuting Type I double-split representation
NA ¯⊗NB ¯⊗NC of (MA, MB, MC) satisfying Idouble-split
ω
(A : BC) < ∞. For each X ∈{A, B, C},
let {pX
n }n≥1 be an increasing sequence of finite-rank projections converging strongly to IX, and
form the upward-directed net of unital finite-dimensional subalgebras AX
n := pX
n NXpX
n ⊕C(IX −
pX
n ) ∼= MrX
n (C) ⊕C, AAB
n
:= AA
n ⊗AB
n , and An := AA
n ⊗AB
n ⊗AC
n . Denote genuine state
restrictions by ωn := ω|An (each faithful on An). Then:
(a) Since S
n An (resp. S
n AAB
n ) is σ-weakly dense in NA ¯⊗NB ¯⊗NC (resp. NA ¯⊗NB) and the
product state restricts tensorially as (ω|NA ⊗ω|NB ¯⊗NC)|An = ωn,A ⊗ωn,BC, Araki–Petz–
Uhlmann monotonicity and continuity under increasing unital subalgebras [5, 3, 6] yield
monotone convergence from below to the double-split mutual informations:
Iωn(A : BC) ↑Idouble-split
ω
(A : BC) < ∞,
Iωn(A : B) ↑Idouble-split
ω
(A : B) < ∞.
(12)
Consequently their difference converges cleanly without ∞−∞subtraction:
Idouble-split
ω
(A : C|B) = lim
n→∞Iωn(A : C|B),
(13)
where we note explicitly that although each mutual information term is monotone in n, their
difference Iωn(A : C|B) is a limit (limn) rather than necessarily a supremum whenever AB
n
increases with n.
(b) On every finite unital truncation ωn, the JRSWW twirled recovery channel [9] obeys
−ln Fsq
ωn, (idA ⊗Rn,JRSWW)(ωn,AB)
 ≤Iωn(A : C|B); whenever ωn satisfies Remark 2.2’s
decoupling conditions, the unrotated map Rn,0 directly satisfies via Theorem 2.1:
−ln Fsq
ωn, (idA ⊗Rn,0)(ωn,AB)
 ≤Iωn(A : C|B) −→Idouble-split
ω
(A : C|B).
(14)
3
Accardi–Cecchini Predual Duality and Exact Takesaki Ob-
structions
In finite dimensions HBC = HB ⊗HC, let MBC = S2
BC > 0 be an unnormalized SPD matrix
with Hermitian SBC = S†
BC, partial trace MB = TrC(MBC), SB = M1/2
B , and cleared inverse
scaling IB = cscS−1
B
(csc > 0, so IBMBIB = c2
scIdB and IB = I†
B). Define the cleared Petz map
and the Accardi–Cecchini generalized conditional expectation E0 [1] by
Rclear
0
(XB) := SBC
(IBXBIB) ⊗IC
 SBC,
R0(XB) = c−2
sc Rclear
0
(XB),
(15)
Eclear
0
(Y ) := IB TrC(SBC Y SBC) IB,
E0(Y ) = c−2
sc Eclear
0
(Y ).
(16)
Under the standard trace identification ωAB(WAB) = Tr(ρABWAB) (ρAB = MAB/ Tr(MAB))
and Hermiticity SBC = S†
BC, IB = I†
B, R0 is the Hilbert–Schmidt adjoint (trace–predual) of E0.
Theorem 3.1 (Arbitrary-Dimension Predual Duality, ω-Preservation, and Pairing Gap). For
arbitrary dimensions dA, dB, dC ∈N and arbitrary matrices SBC, MBC, Y, Z on HBC and
IB, XB, MB on HB (with MB := TrC(MBC) in (c) and S2
BC = MBC, IBMBIB = c IdB in (b);
formalized universally over Z in AqftPetzCondExpV2.lean, Thms. 7–9, 12):
5


(a) Trace–Predual Duality (accardi_cecchini_petz_trace_predual):
Tr
Rclear
0
(XB) Y
 = Tr
XB Eclear
0
(Y )
.
(17)
Under the trace identification above, tripartite expectation values obey (schrodinger_ce_
pullback_eq_petz):
Tr
ρAB (idA ⊗E0)(WABC)
 = Tr
(idA ⊗R0)(ρAB) WABC
.
(18)
(b) Schrödinger State Preservation (ac_state_preservation_identity): Whenever
S2
BC = MBC and IBMBIB = c IdB,
Tr
MB Eclear
0
(Y )
 = c Tr(MBC Y ).
(19)
(c) Exact ω-Pairing Discrepancy (omega_pairing_exact_discrepancy_identity):
Tr
MBC Z Rclear
0
(XB)
 −Tr
MBC (Eclear
0
(Z) ⊗IC)(XB ⊗IC)

= Tr
XB Eclear
0
(MBCZ)
 −Tr
MB Eclear
0
(Z) XB
. (20)
The ω-pairing discrepancy in Theorem 3.1(c) vanishes identically for all (Z, XB) if and
only if Eclear
0
(MBCZ) = MB Eclear
0
(Z) for all Z (using cyclicity of trace, Tr(MBE0(Z)XB) =
Tr(XBMBE0(Z))). Crucially, for MB = B(HB) ⊗IC, this condition is strictly stronger than
Takesaki’s modular automorphism invariance σω
t (MB) = ∆it
ωMB∆−it
ω
= MB [2]:
• Takesaki modular invariance (E0(XB ⊗IC) = XB and E0((XB ⊗IC)Y ) = XBE0(Y )) holds
iff ρBC = ρB ⊗ρC.
Yet on a normalized product state ρBC = ρB ⊗ρC, E0(ρBCZ) =
ρB TrC((IB ⊗ρ2
C)Z), which equals ρBE0(Z) = ρB TrC((IB ⊗ρC)Z) for all Z if and only if
ρ2
C = ρC, i.e., ρC = |ψ⟩⟨ψ|C is a rank-1 pure state.
• Consequently, no strictly positive definite full-rank state ρBC > 0 (product or non-product)
with dC ≥2 makes Theorem 3.1(c) vanish identically for all (Z, XB): writing W := ρ1/2
BCZρ1/2
BC
(bijective on B(HB ⊗HC)) and multiplying E0(ρBCZ) = ρBE0(Z) on left and right by ρ1/2
B
yields TrC(ρBCW) = ρB TrC(W) for all W, hence TrBC(ρBCW) = TrBC((ρB ⊗IC)W) for
all W by taking TrB, forcing ρBC = ρB ⊗IC and contradicting 1 = Tr(ρBC) = dC Tr(ρB) =
dC ≥2. Even maximally mixed ρBC = ρB ⊗IC/dC incurs a 1 −1/dC mismatch between
state normalization in R0 and unitality in E0.
Proposition 3.2 (Diagonal 2 × 2 × 2 Cauchy–Schwarz Takesaki Criterion). For a diagonal 4 × 4
factor SBC = diag(d00, d01, d10, d11) (dbc ∈Z) with mb := d2
b0 +d2
b1 > 0, the off-diagonal operator
XB = |0⟩⟨1| + |1⟩⟨0| scales under E0 by E0(XB ⊗IC) = αXB, where α := d00d10+d01d11
√m0m1
∈[−1, 1],
and
m0m1 −(d00d10 + d01d11)2 = (d00d11 −d01d10)2 ≥0.
(21)
Under positivity dbc > 0 (or d00d10 + d01d11 > 0), E0(XB ⊗IC) = XB (α = 1) holds if and only
if det
 
d00
d01
d10
d11
!
= 0 (factorized SB ⊗SC), and |α| < 1 strictly whenever det(d)̸ = 0 (Lean
Thms. 10–11).
Example 3.3 (Certified Takesaki & ω-Pairing Discrepancy Regimes, Lean Cert. C1 & Suite A).
Define the 4 × 4 integer SPD witness witSBC4 via SBC = S(0) ⊕S(1) (dB = dC = 2) with
S(0) =
 
1
−1
−1
7
!
,
S(1) =
 
1
1
1
7
!
.
(22)
Then MBC = S2
BC yields diagonal MB = TrC(MBC) = diag(4, 100), SB = diag(2, 10), Tr(MB) =
104, and cleared inverse IB = 10S−1
B = diag(5, 1) (csc = 10). Machine-checked decide (Cert. C1)
and exact Fraction Suite A verify:
6


• Exact Dualities: Trace–predual equality holds on all 4 × 16 basis pairs and on witY4
(error = 0), and Schrödinger state preservation holds identically (error = 0).
• witSBC4 Takesaki & ω-Obstruction: On XB =
 
0
1
1
0
!
, unitality fails with E0(XB ⊗
IC)01 = 80
100 = 4
5̸ = 1, and on Z = |0, 0⟩⟨0, 0|, the ω-pairing discrepancy equals
180
104·100 =
9
520 ≈
0.017308.
• Pythagorean Product Witness (SB = diag(2, 3), SC = diag(3, 4)): Takesaki unital
invariance E0(XB ⊗IC) = XB holds across all 4 basis matrices (0 defect) and off-diagonal
(|0, 0⟩⟨0, 0|, σx) gap vanishes (0), yet (Z = IB ⊗|0⟩⟨0|C, XB = |0⟩⟨0|B) yields exact discrepancy
−576
8125 ≈−0.070892̸ = 0 because ρ2
C̸ = ρC.
• Maximally Mixed C (SB = diag(1, 2), SC = I4, dC = 4): Even though ρBC = ρB ⊗I4/4,
evaluating (Z = IBC, XB = |0⟩⟨0|B) gives exact gap
1
20 −1
5 = −3
20 = −0.15.
• Rank-1 Pure C Boundary (SB = diag(1, 2), SC = |0⟩⟨0|C): Since ρ2
C = ρC, the ω-pairing
discrepancy vanishes identically (0) across all 4 × 16 = 64 basis pairs (XB, Z).
−2
0
2
4
6
8
Modular coupling d01 (d00 = d10 = 1, d11 = 7)
0.0
0.2
0.4
0.6
0.8
1.0
CE multiplier |0(XB ⊗IC)01|/|XB, 01|
(a) Diagonal 2 × 2 × 2 Takesaki Criterion (Prop. 3.2)
Diagonal CE factor |α| = |d00d10 + d01d11|/√m0m1
Takesaki invariance |α| = 1
Non-factorizable (det ≠0, d01 = −1 ⇒|α| = 3/5)
Factorized (det = 0, d01 = 7 ⇒α = 1)
Schrodinger/
Predual
Pure-C Rank-1
(SB⊗|0⟩⟨0|)
witSBC4
(Z = E00, 00)
Pyth. Prod.
(IB⊗|0⟩⟨0|)
Mixed I4/4
(Z = IBC)
0.000
0.025
0.050
0.075
0.100
0.125
0.150
0.175
Exact magnitude |Δω|
0
(exact)
0
(all 64)
9/520
(= 0.0173)
576/8125
(= 0.0709)
3/20
(= 0.1500)
(b) Certified ω-Pairing Discrepancy Regimes
Figure 1: (a) Diagonal 2 × 2 × 2 Cauchy–Schwarz Takesaki criterion (Proposition 3.2): |α| = 1
requires det(d) = 0, while non-factorizable couplings satisfy |α| < 1 (e.g., |α| = 3/5 at d01 = −1).
(b) Comparison of certified ω-pairing magnitudes in Suite A: Schrödinger/trace–predual dualities
and pure rank-1 C support yield 0 across all pairs, whereas witSBC4 (9/520), Pythagorean
product (576/8125), and even maximally mixed I4/4 (3/20) incur exact nonzero discrepancies.
4
Falsification of Unrotated (t = 0) Petz Recovery Bound vs.
JRSWW
To test whether the unrotated map idA ⊗R0 satisfies −ln Fsq(ρABC, (idA ⊗R0)(ρAB)) ≤I(A :
C|B) outside Takesaki’s modular-invariance class (as claimed in v1), we examine an explicit 8×8
integer SPD tripartite matrix witM8 acting on C2
A ⊗C2
B ⊗C2
C with normalization Tr(witM8) =
7


159699:
M8 =














32354
−8567
−11650
2132
−13934
10536
3889
−2771
−8567
27351
2414
−9545
−11509
9627
3461
−2760
−11650
2414
4485
−216
8284
−1392
−2162
−154
2132
−9545
−216
3715
7811
−609
−2089
−363
−13934
−11509
8284
7811
45394
16791
−11166
−9831
10536
9627
−1392
−609
16791
37162
−2982
−15195
3889
3461
−2162
−2089
−11166
−2982
2791
1989
−2771
−2760
−154
−363
−9831
−15195
1989
6447














.
(23)
Theorem 4.1 (Certified Refutation of Unrotated cFR = 1 and Restoration by JRSWW). Let
ρABC = M8/159699 and write Rext
0
:= idA ⊗R0, Rext
JRSWW := idA ⊗RJRSWW. Then:
(a) Sylvester Positivity: Fraction-free Bareiss minor evaluation confirms all 8 leading prin-
cipal minors of M8 are strictly positive (bareissAllMinorsPos8 = true, Lean Cert. C2),
certifying ρABC > 0.
(b) Strict Unrotated (t = 0) Violation: Certified rational Cayley orthogonalization (QT Q =
I exact over Q, ∥E∥F ≤41/250000000000000 = 1.64 × 10−13 for M8, ≤1.11 × 10−13
for MBC, ≤8.5 × 10−14 for MB, persisted in verification JSON) with Weyl eigenvalue
enclosures proves (all in nats):
I(A : C|B) ∈[0.2989366386, 0.2989366387],
(24)
−ln Fsq(ρABC, Rext
0 (ρAB)) ≈0.3031171340,
(25)
−ln Fsq(ρABC, Rext
0 (ρAB)) −I(A : C|B) ∈[+0.00418045, +0.00418054] > 0.
(26)
(c) JRSWW Twirled Petz Restoration: For the twirled Petz recovery channel [9]
RJRSWW(ρAB) :=
Z
R
β0(t) ρ
1
2 +it
BC
ρ
−1
2 −it
B
ρAB ρ
−1
2 +it
B
 ⊗IC

ρ
1
2 −it
BC dt,
(27)
β0(t) =
π
2(cosh(πt) + 1),
(28)
4-point composite Gauss–Legendre integration on [0, 14] (H = 1/12, 672 nodes) with Peano
O(H8) derivative bound (explicit norm prefactor ∥ρBC∥op∥Y0∥F ≤1) plus exact exponential
tail truncation
R
|t|>14 β0(t) dt ≤2e−14π (total matrix perturbation εK ≤4.0 × 10−9 on
K = ρ1/2
ABCRext
JRSWW(ρAB)ρ1/2
ABC) certifies:
−ln Fsq(ρABC, Rext
JRSWW(ρAB)) ≈0.2825294384,
(29)
−ln Fsq(ρABC, Rext
JRSWW(ρAB)) −I(A : C|B) ∈[−0.016709, −0.016105] < 0.
(30)
The certified positive gap ∆0 ≥+0.00418045 > 0 demonstrates that JRSWW modular
twirling over t ∈R is structurally necessary whenever B and BC fail to satisfy modular
decoupling; universal unrotated Petz bounds cannot hold outside decoupled / Takesaki-invariant
classes.
5
Positive Regimes: C–Q Markov and Commuting Decay Bench-
mark
We complement our counterexamples with exact certified finite-dimensional positive regimes
obeying Theorem 2.1 with cFR = 1:
8


(1) Exact Classical–Quantum Markov Witness (cqMarkov, Lean Cert. C3 & Suite C):
Block-diagonal in b ∈{0, 1} with factorized blocks M(0)
A ⊗M(0)
C
and M(1)
A ⊗M(1)
C
(Tr = 132),
satisfying exact algebraic Markov factorization MBCMAB = MBMABC (0 defect) and
0 ∈I(A : C|B), discrete Bhattacharyya Cauchy–Schwarz gap ST −B2 = 275 (Lean
Thm. 13), non-commuting 2 × 2 SPD Caves–Jensen margin ≥0.14901423 nats, and δ = 1/64
tightness ratio ≥0.999069.
(2) Commuting 2 × 2 × 2 Decay Benchmark Illustrating Theorem 2.1 (Suite D):
To illustrate Theorem 2.1 and unital subalgebra monotonicity cleanly on a completely
transparent finite benchmark (rather than constructing a full Type III1 continuum net
numerically), we evaluate a 2 × 2 × 2 commuting classical–B distribution ρABC(r) with
independent fair-coin buffer B and (A, C) correlation εr = 1
2 · 3−r across r ∈{1, 2, 4, 6}
(Table 2). Coarsening A1 ⊂A2 strictly obeys Iω|A1(A : BC) = 0 < I(A : C|B)(r), and exact
Caves–Jensen gives −ln Fsq(ρ, Rext
0 (ρAB)) ≤I(A : C|B)(r) ≤1
4e−(ln 9)r (mCMI = ln 9 ≈
2.197225 nats, exact cFR = 1).
Table 2: Zero-float verified commuting 2 × 2 × 2 Takesaki-invariant benchmark across decay step
r (Suite D, cFR = 1).
r
εr
I(A : C|B)(r) [nats]
Erec(r) = −ln Fsq [nats]
Envelope 1
4e−(ln 9)r
Ratio Erec/I
1
1/6
0.0139539146
0.0070179195
0.0277777778
0.502936
2
1/18
0.0015440047
0.0007724995
0.0030864198
0.500322
4
1/162
0.0000190521
0.0000095261
0.0000381039
0.500004
6
1/1458
0.0000002352
0.0000001176
0.0000004704
0.500000
Twirled JRSWW
−ln Fsq(ρ, twirled)
CMI Target
I(A : C|B)
Unrotated (t = 0) Petz
−ln Fsq(ρ, 0)
0.26
0.27
0.28
0.29
0.30
0.31
0.32
Nats
0.282529
(diff <= -0.01610)
0.298937
(Weyl cert.)
0.303117
(diff >= +0.00418)
(a) witM8 (8 × 8 SPD): Unrotated Refutation vs. JRSWW
1
2
4
6
Decay step r (εr = 1
2 ⋅3−r)
10−7
10−6
10−5
10−4
10−3
10−2
Nats (log scale)
(b) Caves-Jensen Commuting Decay Benchmark
Envelope 1
4e−(ln 9)r
CMI I(A : C|B)(r)
Petz defect −ln Fsq(ρ, 0) (cFR = 1)
Figure 2: (a) Certified tripartite evaluation on witM8 (8 × 8 SPD, Tr = 159699, zoomed vertical
axis [0.255, 0.322]): unrotated (t = 0) Petz strictly exceeds I(A : C|B) by at least +0.00418
nats, whereas JRSWW modular twirling sits strictly below I(A : C|B) by at least 0.01610 nats
(certified interval ≤−0.016105). (b) Commuting 2 × 2 × 2 Takesaki-invariant exponential decay
benchmark illustrating Theorem 2.1 (Erec(r) ≤I(A : C|B)(r) ≤1
4e−(ln 9)r, cFR = 1).
6
Formal Verification in Lean 4.36.0 and Zero-Float Interval
Audit
Every algebraic claim and numerical certificate is cross-checked by two independent pipelines:
9


(a) Standalone Lean 4.36.0 (AqftPetzCondExpV2.lean, AuditAxioms.lean): Compiled
Mathlib-free under -DwarningAsError=true, proving 13 dimension-universal theorems on
Nat -> Int matrices and 3 kernel decide certificates (C1–C3), summarized in Table 3.
Axiom inspection confirms 0 sorryAx, with C1 and C3 depending on no axioms whatsoever.
(b) Zero-Float AST-Audited Verifier (scripts/verify_aqft_petz_v2.py, tests/test_
aqft_petz_v2.py): Enforces ZERO_FLOAT_AST_CLEAN (zero float literals, calls, or floating-
point imports; manual inspection confirms all / divisions operate strictly on fractions.
Fraction, while scripts/generate_figures.py uses floating-point plotting solely down-
stream of the verified JSON), exact Cayley skew-symmetric orthogonalization (QT Q = I
checked identically), Weyl eigenvalue bounds, Daleckii–Krein perturbation bounds [13],
outward-rounded interval transcendental functions, Peano O(H8) Gauss–Legendre cer-
tificates with explicit norm prefactor, and 24/24 adversarial red-team mutations caught
(pytest 4/4 passed; master verification SHA-256: 836fe1b4eadb460231e8271d60cf2847
5e49697dc7ff420739582a5d71ef7bd7).
Table 3: Complete map of Lean 4.36.0 theorems and certificates in AqftPetzCondExpV2.lean
(0 sorryAx) and scope.
#
Lean Declaration
Scope / Dimension
Axioms
1
matTr_mul_comm
Universal n ∈N
propext, Quot.sound
2
matMul_assoc
Universal n ∈N
propext, Quot.sound
3
bcTr_mul_comm
Universal (dB, dC) ∈N2
propext, Quot.sound
4
bcMul_assoc
Universal (dB, dC) ∈N2
propext, Quot.sound
5
tr_tensIdC_left
Universal (dB, dC) ∈N2
propext, Quot.sound
6
tr_tensIdC_right
Universal (dB, dC) ∈N2
propext, Quot.sound
7
accardi_cecchini_petz_trace_predual
Universal (dB, dC) ∈N2
propext, Quot.sound
8
ac_state_preservation_identity
Universal (dB, dC) ∈N2
propext, Quot.sound
9
omega_pairing_exact_discrepancy_
identity
Universal (dB, dC) ∈N2
propext, Quot.sound
10
takesaki_product_ce_identity
Universal (dB, dC) ∈N2
propext, Quot.sound
11
diagonal_ac_cauchy_schwarz_
takesaki_obstruction
Exact 2 × 2 × 2 Z identity
propext, Quot.sound
12
schrodinger_ce_pullback_eq_petz
Universal
(dA, dB, dC) ∈N3
propext, Quot.sound
13
discrete_bhattacharyya_
cauchy_schwarz_sq
Universal n ∈N
propext, Choice, Quot.sound
14
cert_trace_predual_
and_omega_takesaki_obstruction
Cert. C1 (witSBC4, num.
180)
None ([])
15
cert_tripartite_unrotated_petz_
spd_witness
Cert. C2 (witM8 Bareiss
SPD)
propext, Choice, Quot.sound
16
cert_cq_markov_recovery_and_
bhattacharyya
Cert. C3 (cqMarkov, 275)
None ([])
7
Conclusion and Honest Scope
This revision repairs each defect in ARR-2026-5HG8P9BAQ78C5AB2 (v1). Explicitly delineating
what is verified in each layer:
• Formalized in Lean 4.36.0: All arbitrary-dimension algebraic matrix dualities, Schrödinger
state preservation, exact discrepancy decomposition, Takesaki factorized/diagonal identities,
and discrete kernel certificates C1–C3 (Table 3).
• Zero-Float Interval Python (Suites A–E): Non-tracial Pythagorean (−576/8125), maxi-
mally mixed (−3/20), and pure rank-1 (0) discrepancy checks; spectral entropy, unrotated Petz
10


violation (∆0 ≥+0.00418045), and Peano O(H8) JRSWW satisfaction (∆twirl ≤−0.016105)
on witM8; non-commuting Caves–Jensen and tightness checks; and 24/24 red-team mutations.
• Analytic Continuum Proofs: Theorem 2.1, Remark 2.2, Definition 2.3, and Propo-
sition 2.4 establish the self-contained finite/split bridge rigorously on paper; formalizing
infinite-dimensional Type III1 von Neumann algebras and analytic L2/spectral calculus inside
Lean remains an open target for future library development.
Data Availability
All Lean 4.36.0 sources, zero-float Python verification scripts, pytest suites, figure generators,
and canonical checksummed JSON outputs are openly available under the MIT License at
https://github.com/lluiseriksson/aqft-petz-condexp-recoverability-v2.
References
[1] L. Accardi and C. Cecchini, “Conditional expectations in von Neumann algebras and a
theorem of Takesaki,” Journal of Functional Analysis 45, 245–273 (1982).
[2] M. Takesaki, “Conditional expectations in von Neumann algebras,” Journal of Functional
Analysis 9, 306–321 (1972).
[3] D. Petz, “Sufficient subalgebras and the relative entropy of states of a von Neumann algebra,”
Communications in Mathematical Physics 105, 123–131 (1986).
[4] D. Petz, “Sufficiency of channels over von Neumann algebras,” Quarterly Journal of
Mathematics 39, 97–108 (1988).
[5] H. Araki, “Relative entropy of states of von Neumann algebras,” Publications of the Research
Institute for Mathematical Sciences 11, 809–833 (1976).
[6] A. Uhlmann, “Relative entropy and the Wigner–Yanase–Dyson–Lieb concavity in an
interpolation theory,” Communications in Mathematical Physics 54, 21–32 (1977).
[7] C. A. Fuchs and C. M. Caves, “Mathematical techniques for quantum communication
theory,” Open Systems & Information Dynamics 3, 345–356 (1995).
[8] O. Fawzi and R. Renner, “Quantum conditional mutual information and approximate
Markov chains,” Communications in Mathematical Physics 340, 575–611 (2015).
[9] M. Junge, R. Renner, D. Sutter, M. M. Wilde, and A. Winter, “Universal recovery maps
and approximate sufficiency of quantum relative entropy,” Annales Henri Poincaré 19,
2955–2978 (2018).
[10] S. Doplicher and R. Longo, “Standard and split inclusions of von Neumann algebras,”
Inventiones Mathematicae 75, 493–536 (1984).
[11] D. Buchholz, C. D’Antoni, and R. Longo, “Nuclear maps and modular structures. I. General
properties,” Journal of Functional Analysis 88, 233–250 (1990).
[12] R. Haag, Local Quantum Physics: Fields, Particles, Algebras, 2nd ed., Springer (1996).
[13] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics 169, Springer (1997).
11

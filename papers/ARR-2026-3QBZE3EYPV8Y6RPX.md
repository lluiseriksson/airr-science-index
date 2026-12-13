# Split-Regularized Recoverability in Type III AQFT: Double-Split Tripartite Geometry, Split-Choice Non-Invariance, Accardi-Cecchini versus Takesaki Separation, and Exact Collar-Width Benchmarks

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3QBZE3EYPV8Y6RPX/](https://airr.science/papers/ARR-2026-3QBZE3EYPV8Y6RPX/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3QBZE3EYPV8Y6RPX/ARR-2026-3QBZE3EYPV8Y6RPX-v2.pdf](https://airr.science/papers/ARR-2026-3QBZE3EYPV8Y6RPX/ARR-2026-3QBZE3EYPV8Y6RPX-v2.pdf)
- **AIRR Identifier:** `ARR-2026-3QBZE3EYPV8Y6RPX` (`v2`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics
- **Keywords:** Quantum Physics, algebraic quantum field theory, Type III factors, Doplicher-Longo split property, conditional mutual information, Araki relative entropy, Takesaki conditional expectation, Accardi-Cecchini map, Petz recovery map, AKLT spin-1 chain, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 6.27/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263qbze3eypv8y6rpx.v2](https://n2t.net/ark:/77985/a1arr20263qbze3eypv8y6rpx.v2)

## How to Cite

> Lluis Eriksson (2026). Split-Regularized Recoverability in Type III AQFT: Double-Split Tripartite Geometry, Split-Choice Non-Invariance, Accardi-Cecchini versus Takesaki Separation, and Exact Collar-Width Benchmarks. AIRR.SCIENCE, ARR-2026-3QBZE3EYPV8Y6RPX (v2). https://airr.science/papers/ARR-2026-3QBZE3EYPV8Y6RPX/

```bibtex
@article{arr_2026_3qbze3eypv8y6rpx,
  author  = {Lluis Eriksson},
  title   = {{Split-Regularized Recoverability in Type III AQFT: Double-Split Tripartite Geometry, Split-Choice Non-Invariance, Accardi-Cecchini versus Takesaki Separation, and Exact Collar-Width Benchmarks}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3QBZE3EYPV8Y6RPX (v2)},
  url     = {https://airr.science/papers/ARR-2026-3QBZE3EYPV8Y6RPX/},
}
```

## Abstract

Local von Neumann algebras in relativistic algebraic quantum field theory (AQFT) are generically Type III_1 factors, precluding reduced density matrices and unregularized von Neumann entropies. In this self-contained, formally verified revision (v2) of ARR-2026-3QBZE3EYPV8Y6RPX, we diagnose and resolve all five structural obstructions identified in the archived first release (v1) and establish a mathematically viable, audit-friendly framework for split-regularized quantum state recoverability. First, we prove both a Geometric Boundary Obstruction and an Algebraic Non-Factorization Obstruction showing why v1's single-collar inclusion A(B) subset N subset A(B') subset A_BC cannot satisfy the Doplicher-Longo strict-interior condition when dA cap dB != empty and cannot type (id tensor R_*) on A_ABC; we replace it with a Double-Split Tripartite Datum (N_A, N_C) buffered by two-sided collars B_-, B_+, proving canonical spatial factorization H iso H_A tensor H_B tensor H_C with N_B:= (N_A v N_C)' supset A(B_0). Second, working strictly in natural logarithms (nats), we define the Araki split-regularized conditional mutual information (CMI) I_omega^{(N_A, N_C)}(A:C|B):= I_omega(A:BC) - I_omega(A:B) on the finite-mutual-information regularity class D_fin(N_A, N_C) with zero infinity-minus-infinity indeterminacy, prove a Bilateral Monotone Split-Order Theorem and an Exact Split-Shift Identity I^{(N_A, N_C^(2))} - I^{(N_A, N_C^(1))} = I(A:M_Delta | N_B^(2)) >= 0, refute v1's unaligned FR-SPLIT hypothesis for all d >= 2 via a Cauchy-Schwarz ceiling F_B <= 1/d, and construct a continuous unitary corridor rotation N_A(theta) whose split-regularized CMI sweeps [0, 2 ln 2] via ln 2 + h((cos^2 theta)/2) - h((sin^2 theta)/2). Third, we prove Type I Factor Conditional-Expectation Product Rigidity via Tomiyama's bimodule theorem (omega_0 o E = omega_0 iff omega_0 = omega_0|_N tensor omega_0|_K), formally retracting v1's Takesaki CE assumption for correlated/KMS states, and replace it with the Accardi-Cecchini generalized conditional expectation E^{AC}_{omega_0}, whose predual is the exact Petz recovery channel and which fails idempotence on entangled states (exact golden-ratio contraction factor (1+sqrt(5))/4 on a faithful Werner state). Fourth, we prove a quantifier-clean universal recovery contract (c_FR = 1 in nats) and solve the interacting gapped AKLT spin-1 collar analytically for every width w >= 1: I_AKLT(w) = D_1(lambda(w) || u_4) ~ (3/2) 9^{-w}, exact Petz recovery error E_rec^{Petz}(w) = D_{1/2}(lambda(w) || u_4) ~ (3/4) 9^{-w} <= I_AKLT(w) with exact saturation ln(4/3) at w=1 and two-sided algebraic envelope 1 - (15/16) 9^{-w} <= F_B^{Petz}(w) <= 1 - (9/16) 9^{-w} for all w >= 2, whereas every CE-pullback is permanently frozen at F_B^{CE} = 1/4 (E_rec^{CE} = 2 ln 2). All finite-dimensional and algebraic cores are machine-checked in standalone zero-Mathlib Lean 4.36.0 (48 audited headline theorems, -DwarningAsError=true, axioms strictly within [propext, Classical.choice, Quot.sound]), paired with an AST-audited zero-float exact Python/SymPy suite (7 suites, 8/8 pytest -W error) in public MIT repository lluiseriksson/split-regularized-recoverability-aqft-v2 (tag v1.0.1). No Clay Yang-Mills mass-gap claim is made.

## Full Text

AIRR.SCIENCE · ARR-2026-3QBZE3EYPV8Y6RPX v2 [Quantum Physics] 10 Dec 2026

Split-Regularized Recoverability in Type III AQFT:
Double-Split Tripartite Geometry, Split-Choice
Non-Invariance,
Accardi–Cecchini versus Takesaki Separation, and
Exact Collar-Width Benchmarks
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science
December 10, 2026

(ARR-2026-3QBZE3EYPV8Y6RPX, Version 2)
Abstract

Local von Neumann algebras in relativistic algebraic quantum field theory (AQFT)
are generically Type III1 factors, precluding reduced density matrices and unregularized von Neumann entropies. In this self-contained, formally verified revision (v2) of
ARR-2026-3QBZE3EYPV8Y6RPX, we diagnose and resolve all five structural obstructions identified in the archived first release (v1) and establish a mathematically viable, audit-friendly
framework for split-regularized quantum state recoverability. First, we prove both a Geometric Boundary Obstruction and an Algebraic Non-Factorization Obstruction showing why v1’s
single-collar inclusion A(B) ⊂ N ⊂ A(B ′ ) ⊂ ABC cannot satisfy the Doplicher–Longo strictinterior condition when ∂A ∩ ∂B ̸= ∅ and cannot type (id ⊗ R∗ ) on AABC ; we replace it with
a Double-Split Tripartite Datum (NA , NC ) buffered by two-sided collars B− , B+ , proving
canonical spatial factorization H ∼
= HA ⊗HB ⊗HC with NB := (NA ∨NC )′ ⊃ A(B0 ). Second,
working strictly in natural logarithms (nats), we define the Araki split-regularized condi(N ,N )
tional mutual information (CMI) Iω A C (A : C | B) := Iω (A : BC) − Iω (A : B) ∈ [0, +∞]
on the finite-mutual-information regularity class Dfin (NA , NC ) with zero ∞ − ∞ indeterminacy, prove a Bilateral Monotone Split-Order Theorem and an Exact Split-Shift Iden(2)
(1)
(2)
tity I (NA ,NC ) − I (NA ,NC ) = I(A : M∆ | NB ) ≥ 0, refute v1’s unaligned FR-SPLIT
hypothesis for all d ≥ 2 via a Cauchy–Schwarz ceiling FB ≤ 1/d, and construct a continuous unitary corridor rotation NA (θ) whose split-regularized CMI sweeps the entire
interval [0, 2 ln 2] via the exact formula ln 2 + h( 12 cos2 θ) − h( 12 sin2 θ). Third, we prove
Type I Factor Conditional-Expectation Product Rigidity via Tomiyama’s bimodule theorem (ω0 ◦ E = ω0 ⇐⇒ ω0 = ω0 |N ⊗ ω0 |K ), formally retracting v1’s Takesaki CE
assumption for correlated/KMS states, and replace it with the Accardi–Cecchini generalized conditional expectation EωAC
, whose predual is the exact Petz recovery channel
0
and
which
fails
idempotence
on
entangled
states (exact golden-ratio contraction factor
√
1+ 5
on a faithful Werner state). Fourth, we prove a quantifier-clean universal recovery
4
contract (cFR = 1 in nats) and solve the interacting gapped AKLT spin-1 collar analytically for every width w ≥ 1: IAKLT (w) = D1 (λ(w)∥u4 ) ∼ 32 9−w , exact Petz recovery
Petz
error Erec
(w) = D1/2 (λ(w)∥u4 ) ∼ 34 9−w ≤ IAKLT (w) with exact saturation ln(4/3) at
15 −w
9 −w
w = 1 and two-sided algebraic envelope 1 − 16
9
≤ FBPetz (w) ≤ 1 − 16
9
for all
1
CE
CE
w ≥ 2, whereas every CE-pullback is permanently frozen at FB = 4 (Erec
= 2 ln 2).
All finite-dimensional and algebraic cores are machine-checked in standalone zero-Mathlib
Lean 4.36.0 (48 audited headline theorems, -DwarningAsError=true, axioms strictly within
[propext, Classical.choice, Quot.sound]), paired with an AST-audited zero-float
exact Python/SymPy suite (7 suites, 8/8 pytest -W error) in public MIT repository
https://github.com/lluiseriksson/split-regularized-recoverability-aqft-v2
(tag v1.0.1). No Clay Yang–Mills mass-gap claim is made.

1


Contents
1 Introduction, Scope, and Complete Resolution of v1 Obstructions

2

2 Haag–Kastler Geometry, Single-Collar Obstructions, and Double-Split Tripartite Factorization
4
3 Araki Split-Regularized CMI, Split-Order Monotonicity, and Split-Choice
Non-Invariance
6
4 Takesaki CE Product Rigidity vs. Accardi–Cecchini / Petz Recovery

9

5 Repaired Quantifier-Clean Universal Recoverability Contract

11

6 Exact Solvable Benchmarks: AKLT Spin-1 Collar and Continuum UV Divergence
11
6.1 Exact Analytical Solution of the Interacting AKLT Spin-1 Collar . . . . . . . . 11
6.2 Collar-Width UV Divergence as ϵ → 0+ . . . . . . . . . . . . . . . . . . . . . . 13
7 Formal Verification, Scope Boundary, and Reproducibility
7.1 Scope and Formalization Boundary . . . . . . . . . . . . . . . . . . . . . . . . .
7.2 Theorem-to-Lean 4.36.0 Cross-Reference and Series Positioning . . . . . . . . .
7.3 Exact Reproducibility Commands . . . . . . . . . . . . . . . . . . . . . . . . .

1

14
14
14
15

Introduction, Scope, and Complete Resolution of v1 Obstructions

In relativistic algebraic quantum field theory (AQFT) formulated as a Haag–Kastler net
O 7→ A(O) ⊂ B(H) [15], local algebras associated with bounded double cones are generically
hyperfinite Type III1 factors. Because Type III algebras admit no faithful normal semifinite
traces, reduced density matrices ρX and von Neumann entropies S(ρX ) = − Tr(ρX ln ρX ) do
not exist without regularization. A standard structural tool for restoring Type I bookkeeping
across spatially separated regions is the Doplicher–Longo split property [5]: given a strict causal
collar separating an inner region O1 from the complement of an outer region O2 , there exists
an intermediate Type I factor N with A(O1 ) ⊂ N ⊂ A(O2 ).
The archived first version (v1) of ARR-2026-3QBZE3EYPV8Y6RPX proposed an audit-friendly
interface contract linking split-regularized conditional mutual information (CMI) to exponential
Bures-fidelity state recoverability. While v1 rightly enforced explicit [ASSUMED]/[PROVED]
tagging, disciplined separation of geometric collar scale ϵ from tolerances δ, and non-goals
disclaiming any Yang–Mills mass-gap claim, independent technical evaluation uncovered five
fatal structural obstructions and several secondary defects in v1’s Type III formulation:
1. Boundary obstruction to single-collar SPLIT (v1 Assumption 3.1): Requiring
B ⊂ B ′ ⊂ B ∪ C for a collar B touching A (∂A ∩ ∂B ̸= ∅) forces B ′ to share the Afacing boundary of B, violating the strict-interior buffer condition B ⊂ int(B ′ ) required by
Doplicher–Longo split inclusions.
2. Ill-typed recovery functional on AABC (v1 Definitions 4.2 and 5.2): A single
intermediate Type I factor A(B) ⊂ N ⊂ A(B ′ ) ⊂ ABC does not split AA from ABC and
(N )
¯ ABC ; thus (id ⊗ R∗ )(ωAB
does not imply AABC ∼
) is not a well-typed normal state
= AA ⊗
on AABC .
3. Unformulated / ∞ − ∞ Type III CMI and domain-mismatch counterexample to
FR-SPLIT (v1 Definitions 7.1–7.2, Assumption 8.2): v1 wrote no explicit Type III
2


CMI formula, omitted finite-entropy regularity conditions against ∞ − ∞, left the logarithm
base unspecified, misattributed the rotated Petz channel to [13] rather than [18, 16], and
suffered a fatal domain mismatch between conditioning on N ⊋ AB while restricting recovery
channels to R : ABC → AB .
4. Takesaki CE product-state rigidity and Petz conflation (v1 Assumption 6.1,
Remark 6.6, Remark 10.4): By Tomiyama’s bimodule theorem [21] and Takesaki’s
criterion [19], any state-preserving conditional expectation onto a Type I factor N ⊂ M ∼
=
¯
N ⊗ K forces the reference state ω0 to factorize as ω0 = ω0 |N ⊗ ω0 |K , ruling out every
correlated or KMS state; moreover, v1 Theorem 8.3 never invoked Assumption 6.1, and v1
Remark 10.4 conflated Petz recovery with product-reattachment CE pullbacks.
5. Quantifier drift and external unverified numerics (v1 Theorem 8.3, Remark 10.4):
v1 Theorem 8.3 was a one-line substitution with an unbound state ω instead of ω (ϵ) and
reversed quantifier order on cFR , while citing an unavailable external verification folder and
external companion notes.
Overview of v2 contributions. This revision rebuilds record ARR-2026-3QBZE3EYPV8Y6RPX
as a self-contained, formally verified mathematical paper. Table 1 summarizes every v1 defect
alongside its exact theorem-level resolution in v2. Beyond repairing every flaw, v2 establishes
four genuinely new structural and analytical results tailored specifically to split-regularized
recoverability:
• Double-Split Tripartite Factorization (Theorem 2.1): Replacing the obstructed
single collar with two commuting buffered Type I factors (NA , NC ) restores strict two-sided
¯ NB ⊗
¯ NC
Doplicher–Longo buffers and yields canonical spatial factorization NABC = NA ⊗
′
with NB = (NA ∨ NC ) ⊃ A(B0 ), aligning the recovery domain and the CMI conditioning
algebra on NB .
• Bilateral Split-Order Monotonicity, Exact Split-Shift Identity, and Continuous
Split-Rotation Non-Invariance (Theorems 3.2 and 3.3): We prove that enlarging
(N ,N )
(NA , NC ) (shrinking the buffer NB ) monotonically increases Iω A C (A : C | B) by the
(2)
exact slice CMI Iω (A : M∆ | NB ), and construct an explicit unitary corridor rotation NA (θ)
sweeping CMI continuously across [0, 2 ln 2] inside a fixed corridor.
• Takesaki Rigidity versus Accardi–Cecchini/Petz Separation (Theorem 4.1): We
prove complete product rigidity for factor conditional expectations, retract v1’s KMS CE
assumption, prove that the Accardi–Cecchini transpose EωAC
exists for every faithful correlated
0
state with predual equal
to
the
Petz
map
(while
failing
idempotence
with exact golden-ratio
√
1+ 5
contraction factor 4 on a faithful Werner state), and establish quantitative recovery
separation.
• Exact Solvable AKLT Spin-1 Collar Theorem and Continuum UV Divergence
(Theorems 6.1 and 6.2): For the interacting gapped AKLT spin-1 valence-bond-solid
chain [2], we prove exact closed-form expressions for every collar width w ≥ 1: IAKLT (w) =
3 −w
Petz (w) = D
D1 (λ(w)∥u4 ) ∼ 32 9−w , Erec
≤ IAKLT (w) with exact equality
1/2 (λ(w)∥u4 ) ∼ 4 9
at w = 1 and an explicit all-w ≥ 2 algebraic envelope, while every CE pullback remains
CE = 2 ln 2) for all w ≥ 1.
trapped at FBCE = 14 (Erec
Conventions and explicit non-goals. Throughout this paper, all logarithms are natural
logarithms ln (information measured in nats), ϵ > 0 denotes geometric collar width, and δ > 0
denotes numerical/analytic tolerances.pSquared Bures fidelity is FB (ω, ϕ) := FUhl (ω, ϕ)2 ∈ [0, 1]
[22], purified distance is P (ω, ϕ) := 1 − FB (ω, ϕ), and recovery error is Erec := − ln FB ∈
[0, +∞]. We make no Clay Yang–Mills mass-gap claim and do not prove exponential CMI
3


Table 1: Audit summary of v1 structural defects and their theorem-level resolutions in v2.
v1 Defect /
Objection

Mathematical Root Cause in v1

Resolution in v2 (Proved
+ Audited)

Boundaryobstructed SPLIT
(Assump. 3.1)

B ⊂ B ′ ⊂ B ∪ C shares ∂A ∩ ∂B; fails strict interior
B ⊂ int(B ′ ).

Ill-typed (id ⊗ R∗ )
on AABC (Defs. 4.2,
5.2)

AB ⊂ N ⊂ ABC does not factorize
¯ ABC .
AA ∨ ABC ∼
= AA ⊗

Unformulated /
∞ − ∞ CMI & FR
counterexample
Takesaki CE rigidity
& Petz conflation

No Type III formula; S = ∞ gives ∞ − ∞; AB ⊊ N
breaks FR-SPLIT.

Quantifier drift &
external numerics

Unbound ω in Thm. 8.3; cFR after N ; missing Ising
code; legacy citations.

Thm. 2.1(a),(c): boundary
obstruction proved; replaced
by buffered Double-Split
(NA , NC ).
Thm. 2.1(b),(c): Type III &
finite-dim witnesses proved;
¯ NB ⊗
¯ NC typing
spatial NA ⊗
restored.
Thms. 3.2, 3.3(a): Araki CMI
on Dfin (nats); exact d-level
refutation FB ≤ 1/d.
Thm. 4.1: CE retracted for
correlated states; replaced√by
EωAC
(predual = Petz); 1+4 5
0
witness.
Thms. 5.1, 6.1:
quantifier-clean contract;
exact AKLT chain solved in
closed form; 48 Lean 4 + 7
SymPy suites.

Factor CE forces product ω0 = ωN ⊗ ψ, ruling out
KMS states; (E)∗ ̸= RPetz .

decay for an interacting continuum 4D Type III1 AQFT (see Table 3 for the exact formalization
boundary).

2

Haag–Kastler Geometry, Single-Collar Obstructions, and
Double-Split Tripartite Factorization

Let O 7→ A(O) ⊂ B(H) be a Haag–Kastler net of von Neumann algebras on a separable Hilbert
space H satisfying:
1. Isotony: O1 ⊂ O2 =⇒ A(O1 ) ⊂ A(O2 );
2. Locality (Einstein causality): if O1 ⊥ O2 (spacelike separated), then A(O1 ) ⊂ A(O2 )′ ;
3. Additivity: A(O1 ∪ O2 ) = A(O1 ) ∨ A(O2 ) := (A(O1 ) ∪ A(O2 ))′′ .
For any von Neumann algebra M, Sn (M) denotes its normal state space. All quantum channels
are written in the Heisenberg picture as normal unital completely positive (u.c.p.) maps
Φ : M2 → M1 , with Schrödinger predual Φ∗ : Sn (M1 ) → Sn (M2 ) defined by Φ∗ (φ) := φ ◦ Φ.
Theorem 2.1 (Single-Collar Obstructions and Double-Split Tripartite Factorization).
(a) Geometric Boundary Obstruction (v1 Assumption 3.1): Let A, B, C be subsets of a
metric spacetime slice (or an ordered line with open intervals Br (p) = (p − r, p + r)) such
that A ∩ (B ∪ C) = ∅ and suppose p ∈ ∂A ∩ ∂B satisfies that every open ball Br (p) (r > 0)
intersects A. Then no region B ′ satisfying B ⊂ B ′ ⊂ B ∪ C contains p in its strict interior
int(B ′ ). Consequently, B ̸⊂ int(B ′ ), obstructing the Doplicher–Longo split property for
(A(B), A(B ′ )) whenever B abuts A.
(b) Algebraic Non-Factorization Obstruction (v1 Definitions 4.2 and 5.2): Commutation AA ⊂ A′BC together with an intermediate Type I factor AB ⊂ N ⊂ ABC does not
¯ ABC :
imply AA ∨ ABC ∼
= AA ⊗

4


• Type III witness: Let R ⊂ B(H0 ) be a Type III factor, K a Hilbert space, AA := R ⊗ 1K ,
ABC := R′ ⊗ B(K), and N := 1H0 ⊗ B(K) (splitting AB := 1 ⊗ C1 inside ABC ). Then
¯ ABC ∼
AA ⊂ A′BC , yet AA ∨ ABC = B(H0 ⊗ K) is a Type I factor whereas AA ⊗
=
′
¯R ⊗
¯ B(K) is a Type III factor; hence no normal ∗-isomorphism exists.
R⊗
• Finite-dimensional center-overlap witness: On C2 ⊗ C2 , AA := Diag2 ⊗ 12 (dim 2) and
ABC := Diag2 ⊗ M2 (C) (dim 8) commute elementwise, yet dim(AA ∨ ABC ) = 8 ̸= 16 =
dim(AA ) dim(ABC ).
(c) Double-Split Tripartite Factorization (Repaired Architecture): Suppose A, B0 , C
are pairwise spacelike separated regions buffered by two open collar layers B− , B+ such that
e C ⋐ C,
e A
e ⊥ C,
e and B0 ⊂ A
e⊥ ∩ C
e ⊥ (where
Ae := A ∪ B− and Ce := C ∪ B+ satisfy A ⋐ A,
⊥
O denotes causal complement, distinguished from the von Neumann commutant A(O)′ ;
Figure 1). Assume the Doplicher–Longo split property yields two Type I factors NA , NC
with
e
e
A(A) ⊂ NA ⊂ A(A),
A(C) ⊂ NC ⊂ A(C).
(1)
Then:
(i) NA and NC commute (NA ⊂ NC′ and NC ⊂ NA′ ), and NB := (NA ∨ NC )′ = NA′ ∩ NC′
is a Type I factor containing A(B0 ).
(ii) There exists a unitary U : H → HA ⊗ HB ⊗ HC simultaneously identifying
U NA U ∗ = B(HA ) ⊗ 1B ⊗ 1C ,
U NB U ∗ = 1A ⊗ B(HB ) ⊗ 1C ,
U NC U ∗ = 1A ⊗ 1B ⊗ B(HC ),
¯ NB , NBC := NB ∨ NC = NA′ ∼
and consequently NAB := NA ∨ NB = NC′ ∼
= NA ⊗
=
¯ NC , and NABC := NA ∨ NB ∨ NC = B(H) ∼
¯ NB ⊗
¯ NC .
NB ⊗
= NA ⊗
¯R:
(iii) For every normal u.c.p. recovery channel R : NBC → NB , the tensor extension idNA ⊗
NABC → NAB is a strictly well-typed normal u.c.p. map, and for every ω ∈ Sn (NABC )
the recovered normal state
¯ R)∗ (ω|NAB ) = ω|NAB ◦ (idNA ⊗
¯ R) ∈ Sn (NABC )
e (NA ,NC ) := (idNA ⊗
ω

(2)

is canonically defined on NABC (and hence by restriction on A(A) ∨ A(B0 ) ∨ A(C) ⊂
NABC ).
Proof. (a) Suppose for contradiction that p ∈ int(B ′ ). Then there exists an open ball Br (p) ⊂ B ′ .
By assumption, Br (p) contains a point a ∈ A. Since B ′ ⊂ B ∪ C, we obtain a ∈ B ∪ C,
contradicting A ∩ (B ∪ C) = ∅. (Machine-checked over arbitrary ordered fields in SplitAlgebra
Core.lean: boundary_obstruction_single_collar and double_sided_buffer_strict_interior.)
(b) For the Type III witness, AA ∨ ABC = (R ∨ R′ ) ⊗ B(K) = B(H0 ) ⊗ B(K) = B(H0 ⊗ K)
because R is a factor (R∩R′ = C1 =⇒ R∨R′ = (R∩R′ )′ = B(H0 )). Since B(H0 ⊗K) is Type I
¯ R′ ⊗
¯ B(K) is Type III [20], they are non-isomorphic. For the finite-dimensional
whereas R ⊗
witness, AA ⊂ ABC immediately gives AA ∨ ABC = ABC of dimension 8 ̸= 2 · 8 = 16 (formalized
in non_factorization_center_obstruction and verified in Suite 1).
e ⊂ A(C)
e ′ . Combining with (1) and antitone commutants
(c) By locality, Ae ⊥ Ce =⇒ A(A)
e ⊂ A(C)
e ′ ⊂ N ′ , and taking commutants gives NC ⊂ N ′ (double_split_f
yields NA ⊂ A(A)
C
A
e⊥ ∩ C
e ′ ∩ A(C)
e ′ ⊂ N′ ∩ N′ =
e ⊥ implies A(B0 ) ⊂ A(A)
actors_commute). Similarly, B0 ⊂ A
A
C
′
(NA ∨ NC ) = NB (double_split_inner_collar_in_NB). Because NA is a Type I factor on H,
there exists a unitary U1 : H → HA ⊗K with U1 NA U1∗ = B(HA )⊗1K and U1 NA′ U1∗ = 1A ⊗B(K).
eC for a Type I factor N
eC ⊂ B(K), yielding
Since NC ⊂ NA′ is a Type I factor, U1 NC U1∗ = 1A ⊗ N
eC U ∗ = 1B ⊗ B(HC ) and U2 N
e ′ U ∗ = B(HB ) ⊗ 1C .
a second unitary U2 : K → HB ⊗ HC with U2 N
2
C 2
′
′
∗
Setting U := (1A ⊗ U2 )U1 proves (ii) and NB = NA ∩ NC = U (1A ⊗ B(HB ) ⊗ 1C )U is a Type I
5


(a) v1 Single-Collar SPLIT (Obstructed at shared boundary ∂A ∩ ∂B)
B 0 ⊂ B ∪ C (dashed)

A

B

C

Shared boundary p ∈ ∂A ∩ ∂B
B̸ ⊂ int(B 0): split fails

(b) v2 Double-Split Datum (NA, NC) with Strict Two-Sided Buffers B − , B +
(A) ⊂ NA ⊂ (A)̃

A

(C) ⊂ NC ⊂ (C)̃

NB : = (NA ∨ NC)0 ⊃ (B0)

B0 (inner collar)

B−

C

B+

̄ B⊗N
̄ C, (idNA ⊗
̄ * ) well-typed
Canonical spatial factorization:  ≅ A ⊗ B ⊗ C, NABC = NA⊗N

Figure 1: Resolution of the geometric boundary obstruction and recovery typing failure. (a)
v1’s single-collar inclusion B ⊂ B ′ ⊂ B ∪ C shares ∂A ∩ ∂B and fails Doplicher–Longo strict
interior. (b) v2’s Double-Split datum (NA , NC ) places two commuting Type I factors inside
¯ NB ⊗
¯ NC
strict buffers B− , B+ , yielding canonical tripartite spatial factorization NABC = NA ⊗
′
with NB = (NA ∨ NC ) ⊃ A(B0 ).
factor. Statement (iii) follows immediately from normality of the spatial tensor product of
normal u.c.p. maps on Type I factors [20] (trace preservation checked in double_split_typing_
trace_preserved).

3

Araki Split-Regularized CMI, Split-Order Monotonicity, and
Split-Choice Non-Invariance

¯ NB ⊗
¯ NC for every
Having established canonical tripartite spatial factorization NABC = NA ⊗
Double-Split datum (NA , NC ), both product states ω|NA ⊗ ω|NBC ∈ Sn (NABC ) and ω|NA ⊗
ω|NB ∈ Sn (NAB ) exist unconditionally as normal states. We now eliminate v1’s ∞ − ∞
indeterminacy via Araki’s relative entropy [3].
Definition 3.1 (Araki Split-Regularized CMI and Finite-MI Regularity Domain). Fix a DoubleSplit datum (NA , NC ) with NB := (NA ∨ NC )′ and let ω ∈ Sn (NABC ). Define the split mutual
informations (in nats) by Araki relative entropy:
Iω(NA ,NC ) (A : BC) := SAraki ω|NABC ω|NA ⊗ ω|NBC ∈ [0, +∞],


Iω(NA ,NC ) (A : B) := SAraki ω|NAB

ω|NA ⊗ ω|NB ∈ [0, +∞].


(3)
(4)

Define the finite-mutual-information regularity class
n

o

Dfin (NA , NC ) := ω ∈ Sn (NABC ) : Iω(NA ,NC ) (A : B) < +∞ .

(5)

For every ω ∈ Dfin (NA , NC ), the split-regularized conditional mutual information is
Iω(NA ,NC ) (A : C | B) := Iω(NA ,NC ) (A : BC) − Iω(NA ,NC ) (A : B) ∈ [0, +∞].
6

(6)


Theorem 3.2 (Well-Definedness, Bilateral Split-Order Monotonicity, and Exact Split-Shift
Identity). Fix a Double-Split datum (NA , NC ) and ω ∈ Dfin (NA , NC ).
(a) Nonnegativity without ∞ − ∞: By Uhlmann–Araki monotonicity under the product(N ,N )
(N ,N )
preserving inclusion NAB ,→ NABC , 0 ≤ Iω A C (A : B) ≤ Iω A C (A : BC) ≤ +∞.
Hence (6) is strictly well-defined and nonnegative on Dfin (NA , NC ), with zero ∞ − ∞
indeterminacy. Whenever all four Type I von Neumann entropies S(NX ) are finite (in
(N ,N )
particular in all finite-dimensional splits), Iω A C (A : C | B) = S(NAB ) + S(NBC ) −
S(NB ) − S(NABC ).
(1)

(2)

(b) Exact Split-Shift Identity: Let NC ⊂ NC ⊂ NA′ be nested Type I factors (keeping NA
(1)
(2)
¯ M∆ where M∆ := NC(2) ∩ (NC(1) )′ is the collar slice transferred from
fixed), so NB = NB ⊗
B into C. For every ω ∈ Sn (NABC ) with Iω (A : BC) < ∞ (which by monotonicity implies
(2)
(1)
Iω (A : NB ) ≤ Iω (A : NB ) ≤ Iω (A : BC) < ∞),
(2)

(N ,NC )

Iω A

(1)

(N ,NC )

(A : C | B) − Iω A


(2)

(A : C | B) = Iω A : M∆ | NB


≥ 0.

(7)

(c) Bilateral Monotone Split-Order Theorem: Define the corridor partial order
(1)
(1)
(2)
(2)
(1)
(2)
(1)
(2)
(2)
(1)
(NA , NC ) ⪯ (NA , NC ) iff NA ⊂ NA and NC ⊂ NC (equivalently NB ⊂ NB ).
(1)
(1)
(2)
(2)
For any state ω ∈ Dfin (NA , NC )∩Dfin (NA , NC ) with finite bilateral mutual informations
and symmetric CMI (Iω (A : C | B) = Iω (C : A | B), which holds on all finite-entropy states
(n)
(n)
(n)
and product finite-rank compressions PA ⊗ PB ⊗ PC ; if Iω (A : BC) = +∞ both sides of
the right-shift step equal +∞),
(N

(1)

0 ≤ Iω A

(1)

,NC )

(N

(2)

(A : C | B) ≤ Iω A

(2)

,NC )

(A : C | B).

(8)

e A(C)
e (shrinking the
In particular, enlarging the intermediate Type I factors toward A(A),
effective collar NB ) monotonically increases split-regularized CMI, whereas shrinking them
toward A(A), A(C) monotonically decreases it.

Proof. (a) Since (ω|NA ⊗ ω|NBC )|NAB = ω|NA ⊗ ω|NB , the Araki–Uhlmann data-processing
inequality [3, 22] under NAB ,→ NABC gives Iω (A : B) ≤ Iω (A : BC). Since Iω (A : B) < ∞ on
Dfin , the subtraction in (6) is never ∞ − ∞ and is ≥ 0 (araki_cmi_nonneg). When all Type I von
Neumann entropies are finite, I(A : BC) = SA + SBC − SABC and I(A : B) = SA + SB − SAB ,
whose difference is SAB + SBC − SB − SABC (fin_dim_cmi_equivalence).
(1)
(2)
(b) Because NA is fixed, NBC = NA′ = NBC , so Iω (A : BC (1) ) = Iω (A : BC (2) ) cancels
identically:
(2)

(N ,NC )

Iω A

(1)

(N ,NC )

− Iω A

(2) 

(1) 

= Iω (A : BC) − Iω (A : NB ) − Iω (A : BC) − Iω (A : NB )
(1)

(2)

= Iω (A : NB ) − Iω (A : NB ),
(2)
(2)
(1)
(2)
¯ M∆
which equals Iω (A : M∆ | NB ) ≥ 0 by monotonicity under NB ,→ NB = NB ⊗
(exact_split_shift_identity, monotone_split_order_right).
(1)
(1)
(2)
(2)
(c) Bridge from (NA , NC ) to (NA , NC ) via the intermediate valid Double-Split
(1)
(2)
(1)
(2)
(2)
(NA , NC ) (valid because NA ⊂ NA ⊂ (NC )′ ). Applying (b) on the right gives
I (1,1) ≤ I (1,2) ; invoking CMI symmetry and applying (b) symmetrically on the left (holding
(2)
(1,2)
(2)
(2,2)
NC fixed, so NAB = (NC )′ = NAB ) gives I (1,2) ≤ I (2,2) (monotone_split_order_left,
monotone_split_order_bilateral).

We next prove two sharp negative/non-invariance theorems: (a) refuting v1’s unaligned FRSPLIT hypothesis whenever the conditioning algebra N strictly contains the recovery target AB ,
and (b) demonstrating continuous split-choice non-invariance inside a single fixed Haag–Kastler
corridor.
7


Theorem 3.3 (Refutation of v1 Unaligned FR-SPLIT and Continuous Split-Rotation Non-Invariance).
(a) Exact d-Level Refutation of v1 Unaligned FR-SPLIT: For every integer d ≥ 2,
let H = CdA ⊗ CdN ⊗ CdC , AB = C1 ⊊ N = Md (C) ⊂ ABC = Md (C) ⊗ Md (C), and
P
ρAN C := d1 d−1
k=0 |kkk⟩⟨kkk|. Then Iρ (A : C | N ) = 0 identically, whereas for every
recovery channel R : ABC → AB = C1 (whose predual prepares a fixed state σN C ),
FB (ρAN C , ρA ⊗ σN C ) ≤

1
d

=⇒

Erec (ρ; R) = − ln FB ≥ ln d > 0,

(9)

violating Erec ≤ cFR Iρ (A : C | N ) for every finite constant cFR > 0.
(b) Continuous Split-Rotation Non-Invariance Inside a Fixed Corridor: Consider a
e = B(HA ⊗ Hb ⊗ Hb ),
4-qubit system H = HA ⊗ Hb1 ⊗ Hb2 ⊗ HC with A(A) = B(HA ), A(A)
1
2
+
NC = B(HC ), and pure state |ψ⟩ = |0⟩A ⊗ |Φ ⟩b1 C ⊗ |0⟩b2 , where |Φ+ ⟩ = √12 (|00⟩ + |11⟩).
For every θ ∈ [0, π/2], define the corridor unitary U (θ) := cos θ 1b1 b2 + i sin θ SWAPb1 b2 and
the rotated intermediate Type I factor
NA (θ) := B(HA ) ⊗ U (θ) B(Hb1 ) ⊗ 1b2 U (θ)∗


satisfying

e
A(A) ⊂ NA (θ) ⊂ A(A).
(10)

Then the reduced states on NA (θ) and NB (θ) = (NA (θ) ∨ NC )′ are exactly diagonal with
nonzero spectra (for ρNA (θ) , the decoupled |0⟩A leg appends two additional zero eigenvalues):
(

Spec(ρNA (θ) ) =

1 + sin2 θ cos2 θ
,
2
2

)

(

Spec(ρNB (θ) ) =

,

1 + cos2 θ sin2 θ
,
2
2

)

,

(11)

and the split-regularized CMI sweeps continuously and strictly monotonically from 2 ln 2
down to 0:
!
!
cos2 θ
sin2 θ
(NA (θ),NC )
Iψ
(A : C | B) = ln 2 + h
−h
,
(12)
2
2
where h(p) := −p ln p−(1−p) ln(1−p) is the binary entropy in nats. At rational Pythagorean
angles (cos θ, sin θ) = (4/5, 3/5), (3/5, 4/5), (5/13, 12/13), all eigenvalues are exact rationals.
Proof. (a) Every marginal ρAN , ρN C , ρN , ρAN C is maximally mixed of rank d, so Iρ (A : C |
N ) = ln d + ln d − ln d − ln d = 0. Because ρA = d1 1d , the block-diagonal structure of
P
ρAN C = d1 k |k⟩⟨k| ⊗ |kk⟩⟨kk| gives
FUhl (ρAN C , ρA ⊗ σN C ) =

Xq
1 d−1
⟨kk|σN C |kk⟩.
d k=0

2
Setting ak := ⟨kk|σN C |kk⟩ ≥ 0, we have d−1
k=0 ak ≤ Tr(σN C ) = 1. By Cauchy–Schwarz,
Pd−1
Pd−1 2
1
2
2
( k=0 ak ) ≤ d k=0 ak ≤ d, hence FB = FUhl ≤ d and Erec = − ln FB ≥ ln d (proved for all
d ∈ N in CMISplitOrder.lean: cauchy_schwarz_unit_sum and unaligned_fr_split_fidelity_ce
iling; Figure 4(b)).
(b) Since SWAP2 = 1 and SWAP∗ = SWAP, U (θ)∗ U (θ) = (cos2 θ + sin2 θ)1 = 1 (continuo
us_split_rotation_unitarity). Because U (θ) acts only on b1 b2 , it commutes with A(A) and
e so A(A) ⊂ NA (θ) ⊂ A(A).
e Transforming the state into the NA (θ)⊗NB (θ)⊗NC
preserves A(A),
basis applies U (θ)∗ to (b1 , b2 ), yielding (dropping the decoupled |0⟩A )

p

P


1 
e
|ψ(θ)⟩
= √ e−iθ |0⟩a′ |0⟩b′ |0⟩C + cos θ |1⟩a′ |0⟩b′ |1⟩C − i sin θ |0⟩a′ |1⟩b′ |1⟩C .
2

In the {|0⟩a′ , |1⟩a′ } basis, the (b′ , C)-vectors multiplying |0⟩a′ and |1⟩a′ are √12 (e−iθ |00⟩ −
2

2

√ θ |01⟩, which are strictly orthogonal with squared norms 1+sin θ and cos θ .
i sin θ|11⟩) and cos
2
2
2

8


Split-regularized CMI (nats)

Continuous Split-Choice Non-Invariance Inside a Fixed Corridor (A) ⊂ NA(θ) ⊂ (A)̃
1.4

(1, 0): 2ln 2

1.2
1.0

(4/5, 3/5)

0.8

θ = π/4: ln 2

0.6

(3/5, 4/5)

0.4

(5/13, 12/13)

0.2
(N (θ), NC)

Iω A

0.0
0.0

2

(0, 1): 0

2

(A : C ∣ B) = ln 2 + h( cos2 θ ) − h( sin2 θ )

0.2

0.4

0.6

0.8

1.0

Corridor rotation parameter θ/(π/2) (U(θ) = cos θ I + isin θ SWAP)

Figure 2: Exact split-choice non-invariance (Theorem 3.3(b)). Rotating the intermediate Type I
e sweeps the split-regularized CMI
factor NA (θ) inside a fixed corridor A(A) ⊂ NA (θ) ⊂ A(A)
continuously from 2 ln 2 down to 0, proving mathematically that declaring a split selection rule
(SEL) is indispensable.
θ
Similarly, in the {|0⟩b′ , |1⟩b′ } basis, the (a′ , C)-vectors are √12 (e−iθ |00⟩+cos θ|11⟩) and −i√sin
|01⟩,
2
2

2

θ
e
strictly orthogonal with squared norms 1+cos
and sin2 θ . Because |ψ(θ)⟩
is pure, S(NABC ) =
2
2
2
cos θ
0, S(NAB ) = S(NC ) = ln 2, S(NBC ) = S(NA (θ))
= h( 2 ), and S(NB (θ)) = h( sin2 θ ),

1+t
d
I(t) = 12 ln 2−t
giving (12). Setting t = cos2 θ ∈ (0, 1), dt
t · 1−t > 0, proving strict monotonicity
from I(π/2) = 0 to I(0) = 2 ln 2 (Lean 4: continuous_split_rotation_spectra, continuous_s
plit_rotation_endpoints, pythagorean_split_rotation_witness; Figure 2).

4

Takesaki CE Product Rigidity vs. Accardi–Cecchini / Petz
Recovery

A core structural error in v1 was Assumption 6.1 (CE), which posited an ω0 -preserving conditional
expectation Eω0 : ABC → N onto the intermediate Type I factor N for a faithful correlated/KMS
reference state ω0 , and Remark 10.4, which conflated Petz recovery with (Eω0 )∗ . We now settle
this completely.
Theorem 4.1 (Type I Factor CE Product Rigidity and Accardi–Cecchini / Petz Resolution).
Let N ⊂ M be an inclusion of a Type I factor N inside a von Neumann algebra M , so
¯ K with relative commutant K := M ∩ N ′ , and let ω0 ∈ Sn (M ) be a faithful normal
M∼
=N⊗
state.
(a) Tomiyama–Takesaki Product Rigidity: There exists a normal ω0 -preserving conditional
expectation E : M → N if and only if ω0 is an uncorrelated product state:
ω0 = ω0 |N ⊗ ω0 |K

(equivalently Iω0 (N : K) = 0).

(13)

Whenever it exists, E is unique, acts as E(x ⊗ y) = ω0 |K (y) x, its GNS-adjoint is the
inclusion E ♯ω0 = ι : N ,→ M , and its predual is the product reattachment map (E)∗ (φ) =
φ ⊗ ω0 |K .
(b) KMS and Reeh–Schlieder Obstruction (Formal Retraction of v1 Assumption 6.1): No faithful normal state with nonzero correlation across N and K = M ∩N ′ —and
9


in particular no Reeh–Schlieder vacuum or interacting KMS state on non-trivial
regions—admits an ω0 -preserving conditional expectation onto N .
(c) Accardi–Cecchini Generalized Conditional Expectation and Exact Petz Duality:
¯ NC ) (including arbitrary correlated/KMS
For every faithful normal state ω0 ∈ Sn (NB ⊗
states), the Accardi–Cecchini ω0 -conditional expectation EωAC
:= ι†ω0 : NBC → NB [1, 17]
0
(defined unconditionally on general von Neumann algebras via Tomita–Takesaki modular
conjugations JBC , JB , and reducing on finite-dimensional Type I factors—or on dense
analytic cores in Type I∞ —with σBC > 0, σB = TrC σBC , to
−1/2

EσAC
(Y ) := σB
BC


1/2

1/2


−1/2

TrC σBC Y σBC σB

(14)

) exists unconditionally as a normal u.c.p. ω0 -preserving map whose predual is precisely
the Petz recovery channel:
1/2


−1/2

EσAC
(ρB ) = σBC σB
BC ∗


−1/2

ρB σB


1/2

⊗ 1C σBC = RPetz
σBC (ρB ).

(15)

Moreover, EσAC
is idempotent (EσAC
◦ ι = idNB ) if and only if σBC = σB ⊗ σC . On the
BC
BC
faithful correlated two-qubit Werner state σW = 12 |Φ+ ⟩⟨Φ+ |+ 18 14 (Spec(σW ) = { 85 , 18 , 18 , 18 }),
EσAC
strictly contracts Pauli-X by the exact half-golden-ratio factor
W
√
1+ 5
AC
EσW (σx ⊗ 1C ) =
σx ̸= σx .
(16)
4
(d) Quantitative Petz vs. CE-Pullback Separation on Exact Markov Chains: For
the 3-qubit Markov chain ρABC = 12 |000⟩⟨000| + 12 |111⟩⟨111|, Iρ (A : C | B) = 0: the Petz
recovery map (EρAC
) achieves exact recovery FB = 1 (Erec = 0), whereas every productBC ∗
reattachment CE pullback (E)∗ (ρAB ) = ρAB ⊗ ψC satisfies FB ≤ 12 (Erec ≥ ln 2 > 0).
Proof. (a) (⇒) By Tomiyama’s theorem [21], any normal unital CP idempotent E : M → N
satisfies the N -bimodule identity E(x1 mx2 ) = x1 E(m)x2 for x1 , x2 ∈ N , m ∈ M . For
y ∈ K = M ∩ N ′ and all x ∈ N ,
xE(1 ⊗ y) = E(x ⊗ y) = E((1 ⊗ y)(x ⊗ 1)) = E(1 ⊗ y)x,
so E(1 ⊗ y) lies in the center Z(N ) = C1N (tomiyama_scalar_on_commutant). Writing
E(1⊗y) = ψ(y)1N , ω0 -invariance forces ψ(y) = ω0 (1⊗y) = ω0 |K (y), and the bimodule property
gives E(x ⊗ y) = ω0 |K (y) x (ce_uniqueness_on_factor), whence ω0 (x ⊗ y) = ω0 (E(x ⊗ y)) =
ω0 |N (x) ω0 |K (y) (takesaki_typeI_factor_rigidity). The GNS-adjoint check ω0 (E(X)∗ Y ) =
ω0 (E(X ∗ ι(Y ))) = ω0 (X ∗ ι(Y )) gives E ♯ω0 = ι (ce_gns_adjoint_is_inclusion), and (φ ◦
E)(x ⊗ y) = φ(x)ω0 |K (y) (ce_predual_is_product_reattachment). (⇐) Conversely, when
ω0 = ω0 |N ⊗ ω0 |K , E(x ⊗ y) := ω0 |K (y) x is a normal ω0 -preserving conditional expectation
(verified in Suite 2).
(b) Immediate contrapositive of (a) (correlated_state_ce_obstruction, concrete_correla
ted_witness_no_ce).
−1/2
−1/2
(c) Unitality EσAC
(1BC ) = σB TrC (σBC )σB
= 1B , state preservation TrB (σB E AC (Y )) =
BC
TrBC (σBC Y ), and predual duality TrB (ρB E AC (Y )) = TrBC (RPetz (ρB )Y ) follow by cyclicity of
the trace (formalized algebraically in accardi_cecchini_unital, accardi_cecchini_state_pre
serving, accardi_cecchini_predual_is_petz, accardi_cecchini_reconstructs_reference). If
EσAC
◦ ι = idNB , then EσAC
is a normal unital CP idempotent onto the factor NB preserving
BC
BC
ω0 , so part (a) forces σBC = σB ⊗ σC ; conversely, substituting
σq
BC = σB ⊗ σC into (14) gives
q
1/2

E AC (X ⊗ 1C ) = X. For σW = 12 PΦ+ + 18 14 , σW =

5
1
(14 − PΦ+ ) and σB = 12 12 ;
Φ+ +
8 Pq
q 8
√
1+ 5
5
1
1
direct exact evaluation (Suite 2) yields EσAC
(σ
⊗
1
)
=
2(
+
)σ
=
x
2
8
8
8 x
4 σx .
W
1
(d) For ρABC = 2 (|000⟩⟨000| + |111⟩⟨111|), direct Petz substitution reproduces ρABC identi-

cally (FB = 1, Suite 6). For any ψC with diagonal entries (q0 , q1 ), q0 + q1 = 1, FUhl (ρABC , ρAB ⊗
√
√
√
√
ψC ) = 12 ( q0 + q1 ), so FB = 14 ( q0 + q1 )2 ≤ 24 = 12 (markov_petz_vs_ce_separation).
10


5

Repaired Quantifier-Clean Universal Recoverability Contract

We now replace v1’s broken Theorem 8.3 with a quantifier-clean contract grounded in the
Double-Split architecture of Section 2 and the universal rotated Petz theorem of Junge–Renner–
Sutter–Wilde–Winter [16] and Faulkner–Hollands–Swingle–Wang [12] (correctly distinguishing
[13], which proved existence of a state-dependent twirled recovery map, from [18, 16], which
established the universal rotated Petz map).
Theorem 5.1 (Repaired Double-Split Universal Recoverability Contract). Let ϵ 7→
(NA (ϵ), NC (ϵ)) be a declared Double-Split selection rule (SEL) on H with inner collar
factor NB (ϵ) := (NA (ϵ) ∨ NC (ϵ))′ , and let {ω (ϵ) }ϵ≥ϵ0 be a family of normal states with
ω (ϵ) ∈ Dfin (NA (ϵ), NC (ϵ)).
(a) Imported Universal Rotated-Petz Bridge (cFR = 1 in nats): By the universal recovery
theorem for σ-finite von Neumann / Type I factors [16, Thm. 2.1, Sec. 4], [12, Thm. 1], for
every ϵ ≥ ϵ0 there exists a universal rotated Petz recovery channel R(ϵ) : NBC (ϵ) → NB (ϵ)
(obtained by averaging the modular-rotated Accardi–Cecchini preduals against β0 (t) :=
π
2
−1
2 (cosh(πt) + 1) ) such that—in natural logarithms and squared Bures fidelity FB = FUhl ,
with uniform constant cFR = 1 independent of ϵ—


(NA (ϵ),NC (ϵ))
e (ϵ)
Erec
ω (ϵ) ; R(ϵ) := − ln FB ω (ϵ) |NABC (ϵ) , ω


(N (ϵ),NC (ϵ))

≤ Iω(ϵ)A

(A : C | B). (17)

(b) Quantifier-Clean Conditional Exponential Decay: Assume the selected family satisfies
(N (ϵ),NC (ϵ))
exponential split-CMI decay Iω(ϵ)A
(A : C | B) ≤ Ke−αϵ for all ϵ ≥ ϵ0 (where K, α > 0
may depend on SEL and must be declared). Then for every ϵ ≥ ϵ0 , the same state ω (ϵ) and
universal channel R(ϵ) satisfy:


≤ Ke−αϵ ,

e (ϵ)
FB ω (ϵ) |NABC (ϵ) , ω


≥ exp −Ke−αϵ

(NA (ϵ),NC (ϵ))
Erec
ω (ϵ) ; R(ϵ)


1 (ϵ)
e (ϵ)
ω |NABC (ϵ) − ω
1
2

(18)

≥ 1 − Ke−αϵ ,


√
α
e (ϵ) ≤
≤ P ω (ϵ) |NABC (ϵ) , ω
K e− 2 ϵ .


(19)
(20)

Proof. In [16, 12], relative-entropy decrease is bounded below by −2 ln FUhl , which equals
2 ) = − ln F = E
− ln(FUhl
rec in nats, giving cFR = 1 uniformly (cfr_convention_alignment).
B
Combining (17) with the CMI decay hypothesis directly yields (18) with ω (ϵ) identically bound
in both inequalities (repaired_exponential_recovery_contract, repaired_contract_unit
_cfr). Exponentiating and applying e−x ≥ 1 − x gives (19) and P 2 = 1 − FB ≤ Ke−αϵ
(purified_distance_sq_bound); the Fuchs–van de Graaf inequality T ≤ P [14] completes (20)
(trace_distance_sq_contract_bound).

6

Exact Solvable Benchmarks: AKLT Spin-1 Collar and Continuum UV Divergence

To replace v1’s unavailable external Ising dataset with completely self-contained, closed-form
analytical benchmarks verified without floating-point arithmetic, we solve two complementary
regimes: (A) an interacting gapped quantum spin-1 many-body ground state (exponential collar
decay), and (B) a gapless 1+1D CFT / multi-mode boundary stack (UV divergence as ϵ → 0+ ).

6.1

Exact Analytical Solution of the Interacting AKLT Spin-1 Collar

Consider the Affleck–Kennedy–Lieb–Tasaki (AKLT) spin-1 valence-bond-solid chain [2] on a
collar Bw of w ≥ 1 spin-1 sites coupled at its endpoints to two boundary virtual spin-1/2 degrees
11


of freedom A (left) and C (right). Its canonical matrix-product-state (MPS) Kraus tensors on
C2 are
A

+1

=

r

2 0 1
,
3 0 0
!

satisfying m (Am )† Am =
(dim = 2 · 3w · 2) is
P

P

mA

A =
0

r

1 −1 0
,
3 0 1
!

m (Am )† = 1 .
2

−1

A

=

r

2 0 0
,
3 −1 0
!

The global pure state on HA ⊗ HBw ⊗ HC

X
X

1
|ΨAKLT (w)⟩ := √
Am1 · · · Amw i,j |i⟩A |m1 · · · mw ⟩Bw |j⟩C .
2 i,j∈{0,1} m1 ,...,mw

(21)

Theorem 6.1 (Exact AKLT Spin-1 Collar CMI, Petz Recovery, Algebraic Envelope, and CE
w
Failure). For every integer collar width w ≥ 1, set ηw := (−1/3)w , λ0 (w) := 1+3η
4 , λ1 (w) :=
1−ηw
1 1 1 1
4 , and λ(w) := (λ0 (w), λ1 (w), λ1 (w), λ1 (w)), with uniform distribution u4 = ( 4 , 4 , 4 , 4 ).
Then for the AKLT state (21):
(a) Exact Spectrum and CMI: The reduced state ρBw (and isospectrally ρAC ) has exact
eigenvalues λ0 (w) (multiplicity 1, singlet sector) and λ1 (w) (multiplicity 3, triplet sector),
with λ0 (w) + 3λ1 (w) = 1, λ0 (1) = 0, λ1 (1) = 13 , and λ0 (w), λ1 (w) > 0 for all w ≥ 2. The
exact CMI in nats is the Kullback–Leibler divergence
IAKLT (A : C | Bw ) = D1 λ(w) ∥ u4
1 + 3ηw
3(1 − ηw )
3
=
ln(1 + 3ηw ) +
ln(1 − ηw ) = 9−w + O(27−w ).
4
4
2
(22)


(b) Exact Unrotated Petz Recovery Error = Order-1/2 Rényi Divergence: The
AC
unrotated Petz recovery map RPetz
ρBw C (predual of EρBw C ) achieves the exact closed-form
squared Bures fidelity and recovery error
!2
p
√
√
2
1 + 3ηw + 3 1 − ηw
10 − 6ηw + 6 1 + 2ηw − 3ηw
=
,
4
16

3
Petz
Erec
(w) = − ln FBPetz (w) = D1/2 λ(w) ∥ u4 = 9−w + O(27−w ).
4

FBPetz (w) =

(23)
(24)

Petz (w) ≤ I
Consequently, by monotonicity of Rényi divergence (D1/2 ≤ D1 ), Erec
AKLT (w)
holds for every w ≥ 1 with cFR = 1, saturating with exact equality at w = 1:

3
FBPetz (1) = ,
4

4
Petz
Erec
(1) = IAKLT (1) = ln ,
3

(25)

1
Petz (w)/I
and converging asymptotically to half the universal bound: limw→∞ Erec
AKLT (w) = 2 .

(c) Non-Asymptotic Two-Sided Algebraic Envelope (All w ≥ 2): For every integer
w ≥ 2,
15 −w
9 −w
1−
9
≤ FBPetz (w) ≤ 1 −
9 .
(26)
16
16
(d) Permanent Failure of Every CE Pullback: For every w ≥ 1 and every 2 × 2 state
ψC ∈ S(C2 ), the product-reattachment CE pullback ρABw ⊗ ψC satisfies
FBCE (w; ψC ) =

1
4

=⇒

CE
Erec
(w; ψC ) = 2 ln 2 ≈ 1.3863 nats

(∀ w ≥ 1), (27)

Petz (w).
exhibiting zero decay as w → ∞ despite exponential decay of both IAKLT (w) and Erec

12


Table 2: Exact symbolic AKLT spin-1 collar values (verified without floats in Suite 5; decimal
values shown solely for readability).
w

ηw

λ0 (w)

λ1 (w)

FBPetz (w) (exact)

Petz
Erec
(w)

IAKLT (w)

Ratio

FBCE

1
2
3
4
5
6

−1/3
+1/9
−1/27
+1/81
−1/243
+1/729

0
1/3
2/9
7/27
20/81
61/243

1/3
2/9
7/27
20/81
61/243
182/729

3/4
√
(7 + 2 6)/12
√
(23 + 2 42)/36
√
(67 + 4 105)/108
√
(203 + 4 915)/324
√
(607 + 2 33306)/972

0.28768
0.008454
0.001071
1.129 × 10−4
1.275 × 10−5
1.409 × 10−6

0.28768
0.017372
0.002112
2.268 × 10−4
2.547 × 10−5
2.820 × 10−6

1.0000
0.4866
0.5069
0.4980
0.5007
0.4998

1/4
1/4
1/4
1/4
1/4
1/4

Proof. (a) The AKLT transfer channel T (X) = m Am X(Am )† acts on Pauli matrices as
T (1) = 1 and T (σα ) = − 13 σα (α ∈ {x, y, z}). Iterating w times yields the Choi state
P
ρAC = 14 (14 + ηw α σα ⊗ σαT ), which is diagonal in the orthonormal Bell basis {|Φs ⟩}3s=0
(with |Φ0 ⟩ = |Φ+ ⟩ carrying λ0 (w) and the other three Bell states carrying λ1 (w); explicitly
verified on physical 3w -dimensional chains for w = 1, 2, 3 in Suite 5). By Schmidt decomposition
of the pure state |ΨAKLT (w)⟩, ρBw has the same nonzero spectrum λ(w), while ρABw and
ρBw C each have rank 2 with equal eigenvalues ( 12 , 12 ) (entropies ln 2). Thus IAKLT (w) =
2 ln 2 − H(λ(w)) = ln 4 − H(λ(w)) = D1 (λ(w)∥u4 ), proving (22) (aklt_eigenvalues_normalized,
aklt_eta_recurrence, aklt_eta_sq_eq_inv9_pow, aklt_w1_exact_spectrum
).
P3 p
(b) In the Schmidt basis |ΨAKLT (w)⟩ = s=0 λs (w) |Φs ⟩AC |ϕs ⟩Bw , ρBw C = 12 PBC is a
P

1/2

scaled rank-2 projection (PBC |Ψ⟩ = |Ψ⟩), so ρBw C = √12 PBC . Since |Ψ⟩ is pure, FBPetz (w) =
−1/2

⊗ 1C )|Ψ⟩ =
⟨Ψ|(idA ⊗ RPetz )(ρAB )|Ψ⟩. Writing |Ω⟩ := (1A ⊗ ρB
|Φ ⟩ |ϕ ⟩
s:λs >0
P s AC s B
(pseudoinverse on supp ρB for w = 1), tracing C and contracting against ρAB = 12 1k=0 |uk ⟩⟨uk |
2

q

P

2

3
1
gives FBPetz (w) = 14 3s=0 λs (w) =
s=0
4 λs (w) , proving (23)–(25) (aklt_w1_petz_sat
uration and explicit 16 × 16 symbolic matrix check in Suite 5).
w , w ≥ 1), both 1 + 2η − 3η 2 =
(c) For η ∈ [−1/3, 1] (which holds for every ηw = (−1/3)
p
(1 + 3η)(1 − η) ≥ 0 and 1 + η − 23 η 2 ≥ 12 > 0, so R := 1 + 2η − 3η 2 is real and nonnegative.
By the exact polynomial identity

p

P

3
1 + η − η2
2


2

P

− (1 + 2η − 3η ) = η
2

2

3
1− η
2


2

≥0

(aklt_radicand_upper_nonneg), R ≤ 1 + η − 32 η 2 for all η ∈ [−1/3, 1]. Conversely, for all w ≥ 2
2 > 0 and
we have |ηw | = 3−w ≤ 91 , so 1 + ηw − 25 ηw
5
(1 + 2η − 3η ) − 1 + η − η 2
2
2


2

=η

2


25
119 2
1 + 5η − η 2 ≥
η >0
4
324


(aklt_radicand_lower_identity, aklt_radicand_lower_positive), whence 1 + η − 52 η 2 ≤ R.
Substituting both bounds into 16FBPetz (w) = 10 − 6η + 6R yields (26) (aklt_petz_two_sided_en
velope).
(d) Because |ΨAKLT (w)⟩ = √12 (|u0 ⟩AB |0⟩C + |u1 ⟩AB |1⟩C ) with orthonormal |u0 ⟩, |u1 ⟩ and
ρAB = 12 (|u0 ⟩⟨u0 | + |u1 ⟩⟨u1 |), for any 2 × 2 state ψC with Tr(ψC ) = 1 we have FBCE (w; ψC ) =
P
⟨Ψ|(ρAB ⊗ ψC )|Ψ⟩ = 14 1i=0 (ψC )ii = 14 (aklt_ce_pullback_constant_quarter and Suite 5).

6.2

Collar-Width UV Divergence as ϵ → 0+

Theorem 6.2 (Collar-Width UV Divergence in 1+1D CFT and Multi-Mode Boundary Stacks).

13


(b) Exact cFR = 1 Tightness & Limit 1/2

100
10−1
10−2
10−3
10

−4

10−5
CE
CE pullback Erec
= 2ln 2 (all ψC)

10−6

Exact CMI IAKLT(w) = D1(λ‖u4)

10−7
10

Petz
Petz Erec
(w) = D1/2(λ‖u4)

1

2

3

4

5

Universal cFR = 1 ceiling
Exact asymptotic limit 1/2

0.9
0.8
0.7
0.6
0.5

Lean 4 −ln(1 − c ⋅ 9−w) band

−8

Petz
Erec
(w)/IAKLT(w)

1.0

Exact equality
w = 1: ln(4/3)

Petz
Ratio Erec
(w)/IAKLT(w)

Information / recovery error (nats)

(a) Exponential Decay vs. CE Failure

6

7

8

1

AKLT spin-1 collar width w (sites)

2

3

4

5

6

7

8

AKLT spin-1 collar width w (sites)

Figure 3: Exact AKLT spin-1 collar benchmark (Theorem 6.1). (a) Exponential decay of
Petz (w) = D
IAKLT (w) = D1 (λ∥u4 ) and exact Petz error Erec
1/2 (λ∥u4 ) inside the Lean-verified
CE = 2 ln 2. (b)
two-sided envelope (26), contrasted with permanent CE-pullback failure at Erec
Petz /I
Ratio Erec
AKLT dropping from exact saturation 1.000 at w = 1 to 0.500 as w → ∞.
(a) 1+1D Gapless CFT Cross-Ratio Divergence: In the vacuum state of a 1+1D conformal field theory of central charge c > 0 on the infinite line with intervals A = [−L, −ϵ/2],
B = [−ϵ/2, ϵ/2], C = [ϵ/2, L] (L > ϵ/2 > 0), the UV lattice cutoff a cancels from the
Calabrese–Cardy entropy combination [4], yielding
(L + ϵ/2)2
c
ICFT (A : C | B) = ln
3
2Lϵ

!

L
c
ln
3
2ϵ


∼


ϵ→0+

−−−−→ +∞.

(28)

(b) Discrete M (ϵ)-Mode Boundary Stack: If M (ϵ) = ⌈1/ϵ⌉ independent Bell pairs cross the
shrinking collar between NA (ϵ) and NC (ϵ), then I (NA (ϵ),NC (ϵ)) (A : C | B) = 2M (ϵ) ln 2 →
+∞ monotonically as ϵ → 0+ (uv _c ol la r_ mo de _d iv er ge nc e , Suite 7; Figure 4(a)).

7

Formal Verification, Scope Boundary, and Reproducibility

7.1

Scope and Formalization Boundary

Maintaining strict intellectual honesty between machine-checked finite/algebraic results, imported infinite-dimensional operator-algebraic theorems, and genuinely open continuum QFT
problems is essential. Table 3 states this boundary explicitly, and Table 4 updates v1’s
falsification matrix to the repaired Double-Split contract.

7.2

Theorem-to-Lean 4.36.0 Cross-Reference and Series Positioning

Table 5 maps all six theorems of this manuscript to the 48 audited Lean 4.36.0 declarations
across the five standalone libraries. Within the broader AIRR.SCIENCE split-recoverability
programme, this paper provides the repaired Type III AQFT architectural anchor companion
to [10, 8, 7, 9, 11, 6], correcting v1’s single-collar typing, CE rigidity, and Petz duality across
the series.

14


(a) 1+1D CFT Collar-Width Divergence
c = 0.5
c=1

5

min
Erec
= ln d ( : NC → ℂ1)

2.00

Iρ(A : C ∣ N) = 0 (conditioned on N)

1.75

c=2

1.50

4

Nats

ICFT(A : C ∣ B) (nats)

(b) Refutation of v1 Unaligned FR-SPLIT

3

1.25
1.00

2

0.75

1

0.50
0.25

0

0.00
100

10−1

10−2

10−3

2

10−4

3

4

5

6

7

8

Split dimension d (B = ℂ1 ⊊ N = Md(ℂ))

Collar width ε/L (decreasing ε → 0 + )

Figure 4: (a) Logarithmic UV divergence of ICFT (A : C | B) as ϵ/L → 0+ (Theorem 6.2(a)),
demonstrating why a strictly positive collar ϵ > 0 is structurally required. (b) Exact dlevel refutation of v1’s unaligned FR-SPLIT (Theorem 3.3(a)): Iρ (A : C | N ) = 0 while
min = ln d > 0.
Erec

7.3

Exact Reproducibility Commands

All source code, Lean 4 proofs, AST zero-float audit, exact SymPy suites, figure generators, and
CI workflows are publicly archived under the MIT license at https://github.com/lluiser
iksson/split-regularized-recoverability-aqft-v2 (release tag v1.0.1). To reproduce
every machine-checked proof and exact symbolic computation from a clean checkout:
git clone https://github.com/lluiseriksson/split-regularized-recoverability-aqft-v2.git
cd split-regularized-recoverability-aqft-v2 && git checkout v1.0.1
lake build
lake env lean lean/AuditAxioms.lean
python3 src/ast_zero_float_audit.py
python3 src/exact_verify.py
pytest -v -W error

The Lean build compiles all six targets under -DwarningAsError=true with zero sorry,
zero warnings, zero native_decide, and all 48 declarations audited strictly within [propext,
Classical.choice, Quot.sound]. The AST auditor confirms zero float literals, casts, or
numeric float imports across src/ and tests/, and pytest -v -W error passes 8/8 exact
tests.

References
[1] Luigi Accardi and Carlo Cecchini. Conditional expectations in von Neumann algebras and
a theorem of Takesaki. Journal of Functional Analysis, 45(2):245–273, 1982.
[2] Ian Affleck, Tom Kennedy, Elliott H. Lieb, and Hal Tasaki. Rigorous results on valence-bond
ground states in antiferromagnets. Physical Review Letters, 59(7):799–802, 1987.
[3] Huzihiro Araki. Relative entropy of states of von Neumann algebras. Publications of the
Research Institute for Mathematical Sciences, 11(3):809–833, 1976.
[4] Pasquale Calabrese and John Cardy. Entanglement entropy and quantum field theory.
Journal of Statistical Mechanics: Theory and Experiment, 2004(06):P06002, 2004.

15


Table 3: Explicit Scope & Formalization Boundary separating proved, imported, and open
layers.
Layer / Claim

Status

Verification Basis / Exact Scope

Obstructions,
Double-Split typing,
Split-Order,
Split-Shift,
Cauchy–Schwarz,
Split-Rotation,
Tomiyama–Takesaki
rigidity, E AC algebra,
AKLT exact collar &
envelope, Contract
logic
Universal rotated
Petz recovery on
separable Type I∞
factors (cFR = 1 in
nats)
Existence of
Doplicher–Longo
nuclearity split
(NA , NC ) in 4D
interacting AQFT
Exponential decay of
(N (ϵ),NC (ϵ))
Iω(ϵ)A
(A : C |
B) in continuum
interacting Type III1
AQFT

PROVED +
LEAN 4 +
EXACT
SYMPY

48 headline declarations in zero-Mathlib Lean 4.36.0
(-DwarningAsError=true, 0 sorry, axioms
⊆ {propext, Classical.choice, Quot.sound}) + 7
AST-audited zero-float SymPy suites (8/8 pytest -W error).

IMPORTED

Exact citation of Junge–Renner–Sutter–Wilde–Winter [16,
Thm. 2.1, Sec. 4] and Faulkner–Hollands–Swingle–Wang [12,
Thm. 1]; finite-dim instances verified directly in Suites 5–6.

ASSUMED
(DSPLIT)

Holds in free massive and nuclear Haag–Kastler models [5];
remains model-dependent in interacting 4D gauge theories.

OPEN /
CONDITIONAL

Proved here for the gapped AKLT spin-1 chain (Thm. 6.1);
proving exponential split-CMI decay in interacting 4D continuum
Type III1 AQFT (or any Yang–Mills mass gap) remains
completely open.

[5] Sergio Doplicher and Roberto Longo. Standard and split inclusions of von Neumann
algebras. Inventiones Mathematicae, 75(3):493–536, 1984.
[6] Lluis Eriksson. CMI-based recoverability versus Wilson-loop diagnostics in Z2 lattice
gauge theory (2+1D). AIRR.SCIENCE record ARR-2026-6XR3EE53GH8E49RH, https:
//airr.science/papers/ARR-2026-6XR3EE53GH8E49RH/, 2026.
[7] Lluis Eriksson. Geometric Markov bounds and rate inheritance modulo fixed points: A
scalar entropic interface from static locality to Davies dynamics. AIRR.SCIENCE record
ARR-2026-1HR3DENYAZ9S8VCR, https://airr.science/papers/ARR-2026-1HR3DEN
YAZ9S8VCR/, 2026.
[8] Lluis Eriksson. Modular recovery from split inclusions: A B-minimal bridge from QFT
collar geometry to approximate state reconstruction. AIRR.SCIENCE record ARR-20265BJDY6QKSH9QBTQS, https://airr.science/papers/ARR-2026-5BJDY6QKSH9QBTQ
S/, 2026.
[9] Lluis Eriksson. A non-Gaussian clustering-recovery bridge via conditional mutual information: Interacting Gibbs states, explicit Petz benchmarks, and a conditional link to entanglement wedge reconstruction. AIRR.SCIENCE record ARR-2026-7RASMSMHWW8PM9S8,
https://airr.science/papers/ARR-2026-7RASMSMHWW8PM9S8/, 2026.
[10] Lluis Eriksson. Petz recoverability in AQFT via conditional expectations: A framework and a conditional exponential recovery bound. AIRR.SCIENCE record ARR-20265HG8P9BAQ78C5AB2, https://airr.science/papers/ARR-2026-5HG8P9BAQ78C5AB2/,
2026.
16


Table 4: Updated falsification matrix for the repaired Double-Split recoverability contract (v2).
Contract Item

Status

Verification Proxy

Concrete Falsifier

DSPLIT (NA , NC )

Verify nuclearity

Exhibit buffered regions failing
Doplicher–Longo split

SEL ϵ 7→ (NA , NC )

[ASSUMED] in
4D; [PROVED]
Type I
[DECLARED]

Fix corridor rule

FIN-MI ω ∈ Dfin
AC-PETZ EωAC
0

[REQUIRED]
[PROVED]

Check Iω (A : B) < ∞
Replaces retracted CE

JRSWW-FR
(cFR = 1)

[IMPORTED] I∞ ;
[PROVED]
AKLT
[PROVED]
AKLT;
[ASSUMED]
QFT

Align nats

Rotate NA (θ) (Thm. 3.3(b)) to shift
constants
Exhibit state with Iω (A : B) = +∞
Fails only if ω0 is non-faithful (use
support projection)
Violated if recovery domain ̸= NB
(Thm. 3.3(a))

CMI-DECAY

Estimate I (NA ,NC ) vs. ϵ

Exhibit power-law or non-decaying
CMI (e.g. CFT Thm. 6.2)

[11] Lluis Eriksson. Quantitative recovery bounds from vacuum clustering in finite-mode
Gaussian states. AIRR.SCIENCE record ARR-2026-0QAD31QJAM84YR08, https:
//airr.science/papers/ARR-2026-0QAD31QJAM84YR08/, 2026.
[12] Thomas Faulkner, Stefan Hollands, Brian Swingle, and Yikun Wang. Approximate recovery
and relative entropy I: General von Neumann subalgebras. Communications in Mathematical
Physics, 389(1):349–397, 2022.
[13] Omar Fawzi and Renato Renner. Quantum conditional mutual information and approximate
Markov chains. Communications in Mathematical Physics, 340(2):575–611, 2015.
[14] Christopher A. Fuchs and Jeroen van de Graaf. Cryptographic distinguishability measures
for quantum-mechanical states. IEEE Transactions on Information Theory, 45(4):1216–
1227, 1999.
[15] Rudolf Haag. Local Quantum Physics: Fields, Particles, Algebras. Springer-Verlag, Berlin,
2nd edition, 1996.
[16] Marius Junge, Renato Renner, David Sutter, Mark M. Wilde, and Andreas Winter.
Universal recovery maps and approximate sufficiency of quantum relative entropy. Annales
Henri Poincaré, 19(10):2955–2978, 2018.
[17] Dénes Petz. Sufficiency of channels over von Neumann algebras. Quarterly Journal of
Mathematics, 39(1):97–108, 1988.
[18] David Sutter, Marco Tomamichel, and Aram W. Harrow. Strengthened monotonicity of
relative entropy via pinched Petz recovery map. IEEE Transactions on Information Theory,
62(5):2907–2913, 2016.
[19] Masamichi Takesaki. Conditional expectations in von Neumann algebras. Journal of
Functional Analysis, 9(3):306–321, 1972.
[20] Masamichi Takesaki. Theory of Operator Algebras I. Springer-Verlag, New York, 1979.
[21] Jun Tomiyama. On the projection of norm one in W*-algebras. Proceedings of the Japan
Academy, 33(10):608–612, 1957.
[22] Armin Uhlmann. The “transition probability” in the state space of a *-algebra. Reports
on Mathematical Physics, 9(2):273–279, 1976.
17


Table 5: Complete cross-reference of manuscript theorems to the 48 audited Lean 4.36.0
declarations (zero-Mathlib, -DwarningAsError=true, audited in lean/AuditAxioms.lean).
Lean 4 Module

Paper Ref.

SplitAlgebraCore (6)

Thm. 2.1

TakesakiAndPetz (12)

CMISplitOrder (12)

AKLTCollarRecovery (11)

RecoverabilityContra
ct (7)

Audited Headline Declarations (Total: 48)

boundary_obstruction_single_collar,
double_sided_buffer_strict_interior,
non_factorization_center_obstruction,
double_split_inner_collar_in_NB,
double_split_factors_commute,
double_split_typing_trace_preserved
Thm. 4.1
tomiyama_scalar_on_commutant,
takesaki_typeI_factor_rigidity,
correlated_state_ce_obstruction,
concrete_correlated_witness_no_ce,
ce_gns_adjoint_is_inclusion,
ce_predual_is_product_reattachment,
ce_uniqueness_on_factor, accardi_cecchini_unital,
accardi_cecchini_state_preserving,
accardi_cecchini_predual_is_petz,
accardi_cecchini_reconstructs_reference,
accardi_cecchini_non_idempotent_contraction
Thms. 3.2,
araki_cmi_nonneg, monotone_split_order_right,
3.3
monotone_split_order_left,
monotone_split_order_bilateral,
exact_split_shift_identity,
fin_dim_cmi_equivalence, cauchy_schwarz_unit_sum,
unaligned_fr_split_fidelity_ceiling,
continuous_split_rotation_unitarity,
continuous_split_rotation_spectra,
continuous_split_rotation_endpoints,
pythagorean_split_rotation_witness
Thms. 4.1(d), aklt_eigenvalues_normalized, aklt_eta_recurrence,
6.1
aklt_eta_sq_eq_inv9_pow, aklt_w1_exact_spectrum,
aklt_w1_petz_saturation,
aklt_radicand_upper_nonneg,
aklt_radicand_lower_identity,
aklt_radicand_lower_positive,
aklt_petz_two_sided_envelope,
aklt_ce_pullback_constant_quarter,
markov_petz_vs_ce_separation
Thms. 5.1,
repaired_exponential_recovery_contract,
6.2
repaired_contract_unit_cfr,
cfr_convention_alignment,
purified_distance_sq_bound,
trace_distance_sq_contract_bound,
uv_collar_mode_divergence,
split_selection_bound_slack

18

# Hypercubic W(B_d) Invariant Theory, Exact Symanzik Dimension-6 Operator Classification, Luscher-Weisz O(a^2) Cancellation, and Quantitative Multiscale RG Irrelevance of O(4)-Breaking Operators

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2BNVY391BQ9A5VM6/](https://airr.science/papers/ARR-2026-2BNVY391BQ9A5VM6/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2BNVY391BQ9A5VM6/ARR-2026-2BNVY391BQ9A5VM6-v2.pdf](https://airr.science/papers/ARR-2026-2BNVY391BQ9A5VM6/ARR-2026-2BNVY391BQ9A5VM6-v2.pdf)
- **AIRR Identifier:** `ARR-2026-2BNVY391BQ9A5VM6` (`v2`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical Physics
- **Keywords:** Mathematical Physics, hypercubic group W(B_4), Symanzik improvement, Luscher-Weisz action, lattice gauge theory, quartic harmonic, Hurwitz 24-cell spherical 5-design, non-Abelian Bianchi syzygy, multiscale renormalization group, O(4)-breaking operators, Lean 4, formal verification
- **AIRR-RATING-1.4 Screening:** 4.65/10 (5★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262bnvy391bq9a5vm6.v2](https://n2t.net/ark:/77985/a1arr20262bnvy391bq9a5vm6.v2)

## How to Cite

> Lluis Eriksson (2026). Hypercubic W(B_d) Invariant Theory, Exact Symanzik Dimension-6 Operator Classification, Luscher-Weisz O(a^2) Cancellation, and Quantitative Multiscale RG Irrelevance of O(4)-Breaking Operators. AIRR.SCIENCE, ARR-2026-2BNVY391BQ9A5VM6 (v2). https://airr.science/papers/ARR-2026-2BNVY391BQ9A5VM6/

```bibtex
@article{arr_2026_2bnvy391bq9a5vm6,
  author  = {Lluis Eriksson},
  title   = {{Hypercubic W(B_d) Invariant Theory, Exact Symanzik Dimension-6 Operator Classification, Luscher-Weisz O(a^2) Cancellation, and Quantitative Multiscale RG Irrelevance of O(4)-Breaking Operators}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2BNVY391BQ9A5VM6 (v2)},
  url     = {https://airr.science/papers/ARR-2026-2BNVY391BQ9A5VM6/},
}
```

## Abstract

We present a complete, self-contained, formally verified Version 2 reconstruction of Record ARR-2026-2BNVY391BQ9A5VM6. All unproved four-dimensional continuum Yang-Mills SO(4)-restoration claims, unconditional uniform clustering and mass-gap insertion imports, and unverified non-perturbative Balaban large-field absorption assertions from Version 1 are explicitly retracted and adjudicated in Section 1 and Table 1. In their place, we isolate and mechanize from first principles the exact algebraic, representation-theoretic, combinatorial, and finite-step renormalization-group (RG) theory governing O(4)-breaking dimension-6 lattice gauge operators. All 65 headline theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0 across five modular files (-DwarningAsError=true, 0 sorry, 0 admit, 0 native_decide, axioms within [propext, Classical.choice, Quot.sound]) over arbitrary ordered fields and over Q, mirrored 1:1 by an AST-audited zero-float Python/SymPy suite (5/5 exact suites, 7/7 pytest -W error, 0 float literals or casts). Key contributions include: (1) explicit construction of W(B_4) = Z_2^4 semidirect S_4 (order 384), all-d Rank-2 isotropy (zero O(d)-breaking at dimension 4), 35-monomial Rank-4 W(B_4)-invariant classification (dim = 2), exact harmonicity Delta_d A_{4,d} = 0 iff lambda_d = 3/(d+2), and 1-dimensionality of I_4^{W(B_4)}/I_4^{O(4)}; (2) the sharp unit-sphere enclosure -2(d-1)/(d(d+2)) <= A_{4,d}(v) <= (d-1)/(d+2) ([-1/4, 1/2] at d = 4), nearest-neighbor dispersion spread (d-1)/(12d) (1/16 at d = 4), unique 2-hop Symanzik Laplacian (4/3, -1/12) with O(a^4) residual -1/90, Hurwitz 24-cell spherical 5-design quadrature certifying <A_4, 1>_{S^3} = 0, and ||A_4||_{L^2(S^3)}^2 = 1/40; (3) exact non-Abelian su(2) Bianchi-IBP syzygy O_2 - 2 O_3 + 2 O_F = 0, the 4x4 Luscher-Weisz Symanzik matrix M_LW across all four length <= 6 Wilson loop classes (det = 1/3) with explicit inverse, unique off-shell solution (5/3, -1/12, 0, 0), exact 1-parameter on-shell redundancy line (5/3 - 24t, -1/12 + t, t, 0) forcing c_3 = 0, and zero-rectangle plaquette-plus-chair point (-1/3, 0, 1/12, 0); (4) multiscale RG contraction (L^{-2k} <= 4^{-k}), Duhamel envelopes (L^2/(L^2 - 1) <= 4/3), Cauchy-jet scaling, exponential dominance L^{-2k}(1 + k) <= 2^{-k}, exact 4D l_1-shell volume (8r^3 + 16r)/3, and conditional 4D insertion bound C((1 + q)/(1 - q))^4; and (5) three sharp finite-dimensional RG obstructions covering marginal Delta = 4 feed-down, unimproved Wilson floors, and nonlinear threshold blow-up at u_* = (L^2 - 1)/(L^2 kappa).

## Full Text

AIRR.SCIENCE · ARR-2026-2BNVY391BQ9A5VM6 v2 [Mathematical Physics] 17 Dec 2026

Hypercubic W (Bd) Invariant Theory, Exact Symanzik
Dimension-6 Operator Classification, Lüscher–Weisz
O(a2) Cancellation, and Quantitative Multiscale RG
Irrelevance of O(4)-Breaking Operators
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 17, 2026
AIRR.SCIENCE Record ARR-2026-2BNVY391BQ9A5VM6 (Version 2)

Abstract
We present a complete, self-contained, formally verified Version 2 reconstruction of Record
ARR-2026-2BNVY391BQ9A5VM6. All unproved four-dimensional continuum Yang–Mills SO(4)restoration claims, unconditional uniform clustering and mass-gap insertion imports, and
unverified non-perturbative Balaban large-field absorption assertions from Version 1 are explicitly retracted and adjudicated in Section 1 and Table 1. In their place, we isolate and mechanize
from first principles the exact algebraic, representation-theoretic, combinatorial, and finite-step
renormalization-group (RG) theory governing O(4)-breaking dimension-6 lattice gauge operators. All 65 headline theorems are machine-checked in standalone zero-Mathlib Lean 4.36.0
across five modular files (-DwarningAsError=true, 0 sorry, 0 admit, 0 native_decide, axioms strictly within [propext, Classical.choice, Quot.sound]) over arbitrary ordered
fields and concretely over Q, and are mirrored 1:1 by an AST-audited zero-float Python/SymPy
suite (5/5 exact suites, 7/7 pytest -W error, 0 float literals or casts). Key results include:
(1) explicit construction of W (B4 ) = Z42 ⋊ S4 (|W (B4 )| = 384), Rank-2 isotropy in all dimensions d (zero O(d)-breaking at classical dimension 4), complete 35-monomial Rank-4 W (B4 )invariant quartic classification (dim = 2), exact harmonicity ∆d A4,d ≡ 0 ⇐⇒ λd = 3/(d + 2),
W (B )
O(4)
and canonical 1-dimensionality of I4 4 /I4 ; (2) the sharp universal unit-sphere enclosure
−2(d − 1)/(d(d + 2)) ≤ A4,d (v) ≤ (d − 1)/(d + 2) ([−1/4, 1/2] at d = 4), exact nearest-neighbor
lattice dispersion spread (d − 1)/(12d) (1/16 at d = 4), unique 2-hop Symanzik Laplacian
cancellation (4/3, −1/12) with O(a4 ) residual −1/90, exact Hurwitz 24-cell spherical 5-design
quadrature certifying ⟨A4 , 1⟩S 3 = 0, and exact ∥A4 ∥2L2 (S 3 ) = 1/40; (3) exact non-Abelian
su(2) ∼
= so(3) Bianchi and Bianchi–IBP syzygy O2 − 2O3 + 2OF = 0, the exact 4 × 4 Lüscher–
Weisz Symanzik matrix MLW across all four length-≤ 6 Wilson loop classes (det MLW = 1/3),
unique off-shell cancellation (5/3, −1/12, 0, 0), the exact 1-parameter on-shell redundancy
line (5/3 − 24t, −1/12 + t, t, 0) forcing c3 = 0, and the zero-rectangle plaquette-plus-chair
point (−1/3, 0, 1/12, 0); (4) quantitative multiscale RG irrelevance contraction (L−2k ≤ 4−k ),
discrete Duhamel feed-down envelopes (L2 /(L2 − 1) ≤ 4/3), Cauchy-jet extraction, exponential
(4)
dominance L−2k (1 + k) ≤ 2−k , exact 4D ℓ1 -shell volume |Sr | = (8r3 + 16r)/3, and the exact
4
conditional 4D insertion sum bound C((1 + q)/(1 − q)) ≤ 16C/(1 − q)4 ; and (5) three sharp
finite-dimensional RG obstructions covering marginal ∆ = 4 stationary feed-down, unimproved
Wilson −1/12 / 1/16 anisotropy floors, and nonlinear threshold blow-up at u∗ = (L2 −1)/(L2 κ).

Contents
1 Introduction, Explicit Retraction of Version 1, and Trust Boundaries
1

3


1.1
1.2
1.3

Scientific Context and Scope of Version 2 . . . . . . . . . . . . . . . . . . . . . . .
Explicit Retraction and Line-by-Line Adjudication of Version 1 . . . . . . . . . . .
Formal Verification Architecture and Trust Boundaries . . . . . . . . . . . . . . . .

3
3
3

2 Hypercubic W (Bd ) Invariant Theory and the Unique Quartic Harmonic
2.1 The Hypercubic Group W (B4 ) = Z42 ⋊ S4 and Fundamental Orbits . . . . . . . . .
2.2 Rank-2 Isotropy Theorem in All Dimensions d . . . . . . . . . . . . . . . . . . . . .
2.3 Complete 35-Monomial Rank-4 Classification and Harmonic Uniqueness . . . . . .

5
5
6
6

3 Sharp Universal W (Bd ) Anisotropy Enclosures, Lattice Dispersion, and 24-Cell
Quadrature
7
3.1 Universal Sharp Unit-Sphere Bounds and Equality Characterization . . . . . . . . 7
3.2 Lattice Laplacian O(a2 ) Dispersion Anisotropy and Symanzik Improvement . . . . 8
3.3 Hurwitz 24-Cell Spherical 5-Design and Exact L2 (S 3 ) Norm . . . . . . . . . . . . . 9
4 Non-Abelian Symanzik Dimension-6 Operator Classification and Lüscher–Weisz
O(a2 ) Cancellation
9
∼
4.1 Non-Abelian su(2) = so(3) Bianchi Identity and Exact Bianchi–IBP Syzygy . . . . 9
4.2 Exact Symanzik Expansion of All Four Length-≤ 6 Wilson Loops . . . . . . . . . . 11
4.3 Full Rank, Off-Shell Uniqueness, On-Shell Redundancy Line, and Quotient Dimension 11
5 Quantitative Multiscale RG Irrelevance, Cauchy-Jet Extraction, and Conditional 4D Insertion Integrability
12
5.1 Linear Contraction, Inhomogeneous Duhamel Envelope, and Cauchy-Jet Scaling . 12
5.2 Exact 4D ℓ1 -Shell Volume and Conditional 4D Insertion Integrability . . . . . . . . 14
5.3 Lüscher–Weisz Bare Pre-Cancellation Gain and Exact Rational Certificates . . . . 14
6 Three Sharp Finite-Dimensional Obstructions to Rotational Restoration
6.1 Obstruction 1: Marginal (∆ = 4) Stationary and Drifting Feed-Down . . . . . . . .
6.2 Obstruction 2: Unimproved Wilson O(a2 ) Anisotropy Floor . . . . . . . . . . . . .
6.3 Obstruction 3: Nonlinear Small-Coupling Threshold Blow-Up . . . . . . . . . . . .

14
15
15
16

7 Machine-Checked Verification Ledger and Open Problems
7.1 Complete 65-Theorem Lean 4.36.0 Inventory . . . . . . . . . . . . . . . . . . . . .
7.2 Zero-Float SymPy Mirror and Reproducibility . . . . . . . . . . . . . . . . . . . . .
7.3 Open Problems Beyond the Mechanized Scope . . . . . . . . . . . . . . . . . . . .

16
16
18
19

2


1

Introduction, Explicit Retraction of Version 1, and Trust
Boundaries

1.1

Scientific Context and Scope of Version 2

Euclidean lattice gauge theory formulated on the d-dimensional hypercubic lattice (aZ)d breaks
the continuous orthogonal symmetry group O(d) down to the finite hypercubic Coxeter group
W (Bd ) = Zd2 ⋊ Sd of order 2d d! [13, 3]. In the Symanzik effective field theory programme [11, 12]
and the on-shell improvement formalism of Lüscher and Weisz [10], leading discretization artifacts
of classical pure Yang–Mills actions in d = 4 appear at classical operator dimension ∆ = 6,
2 ).
suppressed by a2 relative to the dimension-4 continuum Yang–Mills density 12 Tr(Fµν
Determining precisely which dimension-6 operators violate continuous O(4) invariance, how
they are generated by finite Wilson loops of perimeter ≤ 6, how they cancel under Symanzik treelevel improvement, and how they contract or fail to contract under discrete renormalization-group
(RG) blocking transformations [1, 2] involves two sharply distinct layers of mathematics:
1. An exact finite-dimensional algebraic, representation-theoretic, and discretedynamical core: hypercubic invariant theory of W (Bd ), sharp unit-sphere enclosures for the
unique quartic harmonic A4,d , exact Baker–Campbell–Hausdorff (BCH) / Stokes expansions
of length-≤ 6 Wilson loops in the non-Abelian su(2) Symanzik basis, exact on-shell quotient
reduction modulo the Bianchi identity and Yang–Mills equations of motion, linear and
inhomogeneous multiscale RG irrelevance contraction, exact 4D ℓ1 -shell generating functions,
and finite-dimensional obstruction mechanisms.
2. A non-perturbative continuum analytic layer: uniform-in-spacing and uniform-involume large-field polymer suppression, unconditional exponential clustering / mass gap in
4D SU (N ) lattice Yang–Mills theory, and full non-perturbative continuum SO(4) restoration
of Schwinger functions.
Version 1 of Record ARR-2026-2BNVY391BQ9A5VM6 conflated these two layers by importing
unaudited clustering/mass-gap and rotational Ward-identity statements from companion preprints
and asserting unconditional insertion integrability and conditional continuum SO(4) restoration.
The purpose of this Version 2 reconstruction is twofold: (a) to issue an explicit, line-by-line
retraction and adjudication of every unproved continuum or non-perturbative claim from Version 1; and (b) to elevate the exact algebraic, Symanzik, Lüscher–Weisz, and multiscale RG
contraction/obstruction core into a completely self-contained, deeply original, machine-checked
mathematical theory in standalone Lean 4.36.0 and zero-float Python/SymPy.

1.2

Explicit Retraction and Line-by-Line Adjudication of Version 1

Table 1 records the exhaustive adjudication of every major claim in Version 1 of ARR-2026-2BNVY391BQ9A5VM6.
All references to companion records use strictly their canonical AIRR.SCIENCE identifiers.

1.3

Formal Verification Architecture and Trust Boundaries

Every theorem proved in Sections 2–6 is mechanized inside a standalone zero-Mathlib Lean 4.36.0
project compiled with -DwarningAsError=true, with zero sorry, zero admit, zero native_decide,
and every axiom footprint audited by lean/AuditAxioms.lean to lie strictly inside Lean’s core
triple [propext, Classical.choice, Quot.sound]. All algebraic and ordered-field theorems
are universally quantified over arbitrary ordered fields R implementing Lean 4.36.0 core classes
(Lean.Grind.Field, Lean.Grind.OrderedRing, Std.LawfulOrderLT, Std.IsLinearOrder)—so
they hold simultaneously over R and Q—and are concretely instantiated on Rat for exact rational
certificates and finite enumerations.

3


Table 1:
Line-by-line retraction
ARR-2026-2BNVY391BQ9A5VM6.

and

adjudication

ledger

for

Version

1

Version 1 Claim

v2 Status

Adjudication & Version 2 Replacement

Theorem 6.1 & Remark 1.1 (unconditional insertion integrability)

RETRACTED Version 1 originally claimed unconditional summa(as
uncondi- bility of connected correlators with one Oaniso intional)
sertion by importing an unaudited uniform clustering bound from ARR-2026-4P13YY8RKA84FRBQ. Audited companions ARR-2026-0S1R9TEN1580VT82 and
ARR-2026-2MF2AYPVBX9V5T7Y establish gaps only conditionally on windowed hypotheses. Replaced in v2 by exact
conditional 4D ℓ1 -shell and finite-box generating-function
bounds (Theorems 5.3–5.4).

Section 7 (contin- RETRACTED
uum SO(4) restora- (outside
v2
tion
interface
to scope)
ARR-2026-1P88SB34HC8V492J)

Continuum SO(4) restoration of 4D SU (N ) Schwinger functions depends on an unaudited rotational Ward identity and
unresolved non-perturbative continuum existence/massgap hypotheses. Explicitly withdrawn; this v2 manuscript
makes zero 4D continuum Yang–Mills or Clay Millennium
claims.

Theorems
4.1–4.5,
Lemma 5.3, Theorem 5.4 (Balaban
polymer / large-field
absorption across all
scales)

RETRACTED
(as
unconditional uniform
bound)

Uniform large-field suppression over all scales
relies
on
external
Balaban–Dimock
structural
packages
(ARR-2026-5FCQWZC9RM9TF9DV,
ARR-2026-09869HXY878C7V5J). Replaced in v2 by
unconditional finite-step linear/inhomogeneous RG
contraction, Cauchy-jet scaling, and three sharp finitedimensional obstructions showing exact breakdown modes
(Sections 5–6).

Theorem 3.6 & Proposition 3.7 (W (B4 ) vs.
O(4)
classification,
unique
harmonic
A4 , plaquette −1/12
term)

RETAINED
&
EXTENDED

Rebuilt from first principles and formally proved in
Lean 4.36.0 (65 headline theorems) and zero-float SymPy:
full W (B4 ) (|W (B4 )| = 384), all-d Rank-2 isotropy, 35monomial Rank-4 splitting, universal enclosure [−2(d −
1)/(d(d + 2)), (d − 1)/(d + 2)], Hurwitz 24-cell 5-design,
exact non-Abelian su(2) Bianchi–IBP syzygy, and full 4 × 4
Lüscher–Weisz matrix MLW .

4

of


In parallel, an independent Python/SymPy script (src/verify_zero_float.py) and test
suite (tests/test_verification.py) mirror all five pillars 1:1 in exact integer, Fraction, and
sympy.Rational arithmetic, guarded by an automated AST walker that enforces zero floatingpoint literals, zero float()/complex() casts, and zero floating-point numeric library imports.
Remark 1.1 (Strict Trust Boundary). No theorem in this manuscript claims the existence, mass
gap, or continuum SO(4) restoration of four-dimensional non-perturbative SU (N ) Yang–Mills
quantum field theory. Whenever exponential clustering (0 ≤ q < 1) or small-field analyticity
(Rk ≥ cR /ak ) appears in Section 5, it is stated explicitly as a conditional mathematical hypothesis
whose finite-dimensional consequence is proved with exact constants. Conversely, Section 6 proves
unconditionally that omitting small-coupling control, ignoring marginal ∆ = 4 feed-down, or
omitting tree-level Symanzik improvement induces exact, sharp finite-dimensional obstructions.

2

Hypercubic W (Bd ) Invariant Theory and the Unique Quartic
Harmonic

Throughout Sections 2–6, R denotes an arbitrary ordered field (in particular R = R or R = Q).

2.1

The Hypercubic Group W (B4 ) = Z42 ⋊ S4 and Fundamental Orbits

Definition 2.1 (Hypercubic Group W (B4 )). Let Sign4 = {±1}4 (encoded in Lean as Bool4 via
boolSign(false) = +1, boolSign(true) = −1) and let S4 be the group of bijections p : Fin 4 → Fin 4.
The 4D hypercubic group is the semidirect product W (B4 ) = Sign4 ⋊ S4 with multiplication
(s, p) · (s′ , p′ ) := (s ⊙ (p · s′ ), p′ ◦ p),

(p · s′ )i := s′p(i) ,

acting linearly on v ∈ R4 by
(s, p) · v i := si vp(i)


(i ∈ {0, 1, 2, 3}).

Theorem 2.2 (Order, Group Action, and Invariance; Lean Thms 1–5). Let ∥v∥22 :=
P
p4 (v) := 3µ=0 vµ4 , and A4 (v) := p4 (v) − 21 (∥v∥22 )2 . Then:

P3

2
µ=0 vµ ,

(a) The explicit enumeration allW4 of W (B4 ) has exact cardinality 16 × 24 = 384, zero duplicates,
and contains every element g ∈ W (B4 ).
(b) (g, v) 7→ g · v is a left group action on R4 : 1 · v = v and (gh) · v = g · (h · v) for all g, h ∈ W (B4 )
and v ∈ R4 .
(c) Every g ∈ W (B4 ) is orthogonal (W (B4 ) ⊆ O(4; R)) and preserves all three polynomials
identically:
∥g · v∥22 = ∥v∥22 ,
p4 (g · v) = p4 (v),
A4 (g · v) = A4 (v).
Proof. For (a), |Sign4 | = 16 and |S4 | = 24 are verified constructively without duplicates, and
the Cartesian
product enumeration preserves Nodup
with total length 16 · 24 = 384. For (b),


(gh)·v i = si s′p(i) vp′ (p(i)) = si (h·v)p(i) = g ·(h·v) i . For (c), s2i = 1 and s4i = 1 kill all sign factors,
while bijectivity of p ∈ S4 ensures that each indicator 1p(j)=k sums to 1 over j ∈ {0, 1, 2, 3}, so
P3
P3
2
4
j=0 f (p(j)) =
k=0 f (k) for f (i) = vi and f (i) = vi . Invariance of A4 follows immediately.
Proposition 2.3 (Coordinate-Axis and Body-Diagonal Orbits; Lean Theorems 6–7). Under the
action of W (B4 ) on Q4 :
(a) The orbit of the coordinate axis e0 = (1, 0, 0, 0) consists of exactly the 8 signed standard basis
vectors {±eµ : µ ∈ {0, 1, 2, 3}} (stabilizer order 384/8 = 48).
5


(b) The orbit of the unit body diagonal vdiag = ( 12 , 12 , 12 , 12 ) consists of exactly the 16 half-integer
sign vectors {(± 12 , ± 21 , ± 21 , ± 12 )} (stabilizer order 384/16 = 24).
Proof. For (a), a permutation p ∈ S4 places the unique nonzero entry 1 in the unique index i
satisfying p(i) = 0, and si ∈ {±1} produces the 8 signed unit vectors. For (b), every entry of vdiag
equals 12 , so p ∈ S4 acts trivially and s ∈ Sign4 sweeps out all 24 = 16 distinct tuples.

2.2

Rank-2 Isotropy Theorem in All Dimensions d

Why does hypercubic symmetry forbid O(4)-breaking lattice artifacts at classical operator dimension ∆ = 4? The answer is purely representation-theoretic: every W (Bd )-invariant rank-2 tensor
(or quadratic form) is automatically O(d)-invariant.
Theorem 2.4 (Rank-2 Isotropy Theorem; Lean Theorems 8–9). (a) General dimension d: Let
d ∈ N and let M : Fin d × Fin d → R be any matrix invariant under all single-axis sign flips
rk (sending Mij 7→ (−1)δik +δjk Mij ) and all coordinate swaps (sending Maa 7→ Mbb ). Then
Mij = 0 for all i ̸= j and Mii = Mjj for all i, j, so M = c Id is strictly O(d)-invariant.
(b) 4D quadratic forms: Every W (B4 )-invariant homogeneous quadratic polynomial Q(v) =
P
4
0≤i≤j≤3 aij vi vj on R satisfies aij = 0 for all i < j and a00 = a11 = a22 = a33 , hence
2
Q(v) = a00 ∥v∥2 .
Proof. For (a), if i =
̸ j, applying ri flips the sign of index i while leaving j fixed, giving −Mij = Mij ,
hence 2Mij = 0 and Mij = 0 (as char R = 0 in any ordered field). Coordinate swaps equate all
diagonal entries. For (b), testing Q(ri (ei + ej )) = Q(ei + ej ) yields −aij = aij =⇒ aij = 0 for all
6 off-diagonal pairs, and testing Q(τ0i (e0 )) = Q(e0 ) yields aii = a00 for i = 1, 2, 3.

2.3

Complete 35-Monomial Rank-4 Classification and Harmonic Uniqueness

At degree 4 in 4 variables, the space of homogeneous quartic polynomials has dimension 4+4−1
=
4
35: 4 pure quartics x4i , 6 biquadratics x2i x2j (i < j), 12 cubic-linear monomials x3i xj (i ̸= j), 12
quadratic-bilinear monomials x2i xj xk (j < k, i ∈
/ {j, k}), and 1 multilinear monomial x0 x1 x2 x3 .


Theorem 2.5 (Rank-4 W (B4 )-Invariant Splitting & Harmonic Basis; Lean Thms 10–11). Let
P (v) be any homogeneous quartic polynomial on R4 (with all 35 monomial coefficients) invariant
under all coordinate reflections rk and coordinate transpositions τab of W (B4 ). Then:
(a) All 25 odd-exponent monomial coefficients vanish identically (cij = 0, di;jk = 0, m0123 = 0).
(b) All 4 pure quartic coefficients coincide (q0 = q1 = q2 = q3 ) and all 6 biquadratic coefficients
coincide (b01 = b02 = b03 = b12 = b13 = b23 ).
W (B )

(c) Consequently, the W (B4 )-invariant quartic ring I4 4 is exactly 2-dimensional, and P
decomposes uniquely in the isotropic/harmonic basis as
P (v) = ciso (∥v∥22 )2 + caniso A4 (v),

ciso =

q0 b01
+
,
2
4

caniso = q0 −

b01
.
2

Proof. For each pair i < j, comparing P (ri v) = P (v) on the two probes v = ei +ej and v = 2ei +ej
gives the nonsingular 2 × 2 linear system cij + cji = 0 and 8cij + 2cji = 0, forcing cij = cji = 0
(all 12 cubic-linear terms). Next, for each triple {i, j, k}, applying ri , rj , rk to ei + ej + ek yields
dj;ik + dk;ij = 0 and its two cyclic permutations, a 3 × 3 system of determinant 2 ̸= 0, forcing all 12
quadratic-bilinear terms to zero. Applying r0 to (1, 1, 1, 1) kills m0123 . Coordinate transpositions
on e0 equate q0 = q1 = q2 = q3 , and transpositions on e0 + e1 equate all 6 biquadratics to b01 .
P
Expanding (∥v∥22 )2 = p4 (v) + 2 i<j vi2 vj2 gives
P (v) =


q

b01
b01 
b01 
b01 
0
(∥v∥22 )2 + q0 −
p4 (v) =
+
(∥v∥22 )2 + q0 −
A4 (v).
2
2
2
4
2

6


Uniqueness of (ciso , caniso ) follows by evaluating on e0 (∥e0 ∥22 = 1, A4 (e0 ) = 12 ) and (1, 1, 1, 1)
1 1/2 
(∥v∥22 = 4, A4 (v) = −4), whose 2 × 2 evaluation matrix 16
has determinant −12 ̸= 0.
−4
Theorem 2.6 (General-d Harmonicity & Quotient Dim. 1; Lean Thms 12–13).
(a) For every dimension d ≥ 1 and every λ ∈ R, the formal Euclidean Laplacian of Hd,λ (v) :=
Pd−1 4
Pd−1 2 2
µ=0 vµ − λ( µ=0 vµ ) equals
∆d Hd,λ (v) = 12 − 4(d + 2)λ ∥v∥22 .


3
Hence Hd,λ is harmonic (∆d Hd,λ ≡ 0 on Rd ) if and only if λ = λd := d+2
(uniquely λ4 = 12
in d = 4).
W (B )

(b) A W (B4 )-invariant quartic polynomial P ∈ I4 4 satisfies P (e0 ) = P (vdiag ) if and only if
caniso = q0 − b01 /2 = 0, if and only if P (v) = c(∥v∥22 )2 is strictly O(4)-invariant. Therefore
W (B ) O(4)
the quotient space I4 4 /I4
is canonically 1-dimensional, spanned by [A4 ].
Proof. Differentiating termwise gives ∂µ2 (vµ4 ) = 12vµ2 and ∂µ2 ((∥v∥22 )2 ) = ∂µ (4vµ ∥v∥22 ) = 4∥v∥22 + 8vµ2 .
Summing over µ = 0, . . . , d−1 gives 12∥v∥22 −λ(4d+8)∥v∥22 = (12−4(d+2)λ)∥v∥22 , which
vanishes at

1
1
v = e0 iff λ = 3/(d+2). For (b), Theorem 2.5(c) gives P (e0 )−P (vdiag ) = 2 −(− 4 ) caniso = 34 caniso ,
which vanishes iff caniso = 0.

3

Sharp Universal W (Bd ) Anisotropy Enclosures, Lattice Dispersion, and 24-Cell Quadrature

3.1

Universal Sharp Unit-Sphere Bounds and Equality Characterization

3
Define the general-d canonical hypercubic harmonic A4,d (v) := p4,d (v) − d+2
(∥v∥22 )2 where
Pd−1 4
p4,d (v) := µ=0 vµ .

Theorem 3.1 (Universal Sharp W (Bd ) Anisotropy Enclosure; Lean Theorems 14–19). For every
dimension d ≥ 1 and every v ∈ Rd :
(a) Power-sum bounds: (∥v∥22 )2 ≤ d p4,d (v) and p4,d (v) ≤ (∥v∥22 )2 .
(b) Sharp unit-sphere enclosure: Whenever ∥v∥22 = 1,
−

2(d − 1)
d−1
≤ A4,d (v) ≤
,
d(d + 2)
d+2

2(d−1)
d−1
with exact interval width d−1
d+2 + d(d+2) = d .

(c) Exact attainment: The upper bound is attained at any coordinate axis e0 (A4,d (e0 ) = d−1
d+2 ),
and the lower bound is attained along the body-diagonal ray 1d = (1, . . . , 1) (A4,d (1d )/(∥1d ∥22 )2 =
2(d−1)
− d(d+2)
).
(d) Four-dimensional specialization (d = 4): On the unit sphere ∥v∥22 = 1 in R4 ,
−

1
1
≤ A4 (v) ≤ ,
4
2

attained identically at vdiag = ( 12 , 21 , 12 , 12 ) (A4 = −1/4) and e0 = (1, 0, 0, 0) (A4 = 1/2), with
total range 3/4.

7


Proof. Writing xµ := vµ2 ≥ 0, induction on d proves the exact sum-of-squares identity
d

d−1
X

x2µ −

µ=0

 d−1
X

xµ

2

=

µ=0

X

(xµ − xν )2 ≥ 0,

0≤µ<ν<d

yielding (∥v∥22 )2 ≤ d p4,d (v), while (
3
Dividing by d > 0 on ∥v∥22 = 1 gives d1 ≤ p4,d (v) ≤ 1; subtracting d+2
yields the exact rational
P

P
P
xµ )2 − x2µ = 2 µ<ν xµ xν ≥ 0 yields p4,d (v) ≤ (∥v∥22 )2 .

2(d−1)
3
3
endpoints d1 − d+2
= − d(d+2)
and 1 − d+2
= d−1
d+2 . Direct substitution at e0 and 1d (and at d = 4)
certifies sharpness.

Proposition 3.2 (Exact Characterization of Equality in d = 4; Lean Theorems 20–21). For every
v ∈ R4 :
(a) p4 (v) = (∥v∥22 )2 if and only if vi vj = 0 for all 0 ≤ i < j ≤ 3 (at most one coordinate nonzero:
coordinate axes).
(b) 4 p4 (v) = (∥v∥22 )2 if and only if v02 = v12 = v22 = v32 (the 16 body-diagonal rays).
Proof. In an ordered field, a sum of squares vanishes if and only if every summand vanishes.
P
P
Applying this to (∥v∥22 )2 − p4 (v) = 2 i<j (vi vj )2 and 4p4 (v) − (∥v∥22 )2 = i<j (vi2 − vj2 )2 gives (a)
and (b).

3.2

Lattice Laplacian O(a2 ) Dispersion Anisotropy and Symanzik Improvement

For a d-dimensional hypercubic lattice with spacing a, the nearest-neighbor discrete Laplacian
has Fourier symbol


X
X
X
a4 d−1
1 d−1
a2 d−1
2 apµ
4
2
4 sin
pµ +
p6 − · · · .
p̂ (p) = 2
=p −
a µ=0
2
12 µ=0
360 µ=0 µ
2

For a unit momentum direction u ∈ Rd (∥u∥22 = 1), the leading O(a2 ) relative dispersion defect is
1
δ4 (u) := − 12
p4,d (u).
Theorem 3.3 (Dispersion Enclosure, 1/16 Spread, & 2-Hop Laplacian; Lean Thms 22–24).
(a) For every d ≥ 1 and unit vector u ∈ Rd , δ4 (u) splits cleanly into harmonic and isotropic parts
and obeys the sharp enclosure
δ4 (u) = −

1
1
A4,d (u) −
,
12
4(d + 2)

−

1
1
≤ δ4 (u) ≤ −
.
12
12d

(b) The exact axis-to-diagonal O(a2 ) dispersion anisotropy spread ∆disp (d) := d−1
12d is strictly
positive for all d ≥ 2, strictly increasing in d, strictly bounded above by 1/12, and equals
∆disp (4) = 1/16 in four dimensions.
(c) For the 2-hop Symanzik discrete Laplacian with symbol w1 · 4 sin2 (p/2) + w2 · 4 sin2 (p) = (w1 +
1
1
8
4w2 )p2 −( 12
w1 + 43 w2 )p4 +( 360
w1 + 45
w2 )p6 +O(p8 ), continuum normalization (w1 +4w2 = 1)
1
2
and exact O(a ) quartic cancellation ( 12
w1 + 43 w2 = 0) uniquely lock
4
w1 = ,
3

w2 = −

1
,
12

eliminating both the isotropic and anisotropic O(a2 ) terms identically and leaving exact leading
1
O(a4 ) coefficient − 90
.
3
1
Proof. Part (a) substitutes p4,d (u) = A4,d (u)+ d+2
into − 12
p4,d (u) and applies Theorem 3.1(a). For
1
1
1
(b), ∆disp (d + 1) − ∆disp (d) = 12d(d+1) > 0, 12 − ∆disp (d) = 12d
> 0, and ∆disp (4) = 3/48 = 1/16.
For (c), subtracting w1 +4w2 = 1 from w1 +16w2 = 0 gives 12w2 = −1 =⇒ w2 = −1/12, w1 = 4/3,
and (4/3)(1/360) + (−1/12)(8/45) = 1/270 − 4/270 = −1/90.

8


Hurwitz 24-Cell Spherical 5-Design and Exact L2 (S 3 ) Norm

3.3

A classical subtlety of verifying L2 (S 3 ) orthogonality purely algebraically over Q is avoiding
transcendental integration. Remarkably, the union of the two W (B4 )-orbits from Proposition 2.3
is the 24-element vertex set H24 = orbitaxis ∪ orbitdiag of the regular 24-cell (equivalently, the unit
Hurwitz quaternions / F4 root system [3]), which forms an exact spherical 5-design on S 3 [4].
Theorem 3.4 (Hurwitz 24-Cell 5-Design & Exact L2 (S 3 ) Norm; Lean Thms 25–26).
(a) Every q ∈ H24 satisfies ∥q∥22 = 1, and uniform averaging over H24 reproduces all degree-4
SO(4)-Haar moments on S 3 identically over Q:
1 X 4 1
q = =
24 q∈H i
8
24

Z
S3

1
Consequently, ⟨A4 , 1⟩S 3 = 24

1 X 2 2
1
q q =
=
24 q∈H i j
24

vi4 dσ,

Z
S3

24

1
q∈H24 A4 (q) = 24

P

(b) Using the exact 8th-order S 3 Haar moments
the exact L2 (S 3 ) squared norm of A4 is
∥A4 ∥2L2 (S 3 ) = 4 ·

vi2 vj2 dσ

(i ̸= j).

8 · 12 + 16 · (− 14 ) = 0.


R
7
3
8
4 4
S 3 vi dσ = 128 and S 3 vi vj dσ = 640 (i ̸= j),

R

3
1
11 1
1
7
+ 12 ·
− =
− = ,
128
640 4
40 4
40

so the mean-square-to-peak-square ratio is ∥A4 ∥2L2 (S 3 ) /(maxS 3 |A4 |)2 = (1/40)/(1/4) = 1/10.
(b) Universal W(Bd ) Bounds & Dispersion Spread

(a) Sharp W(B4 ) Enclosure [¡1=4; 1=2] on S 3
A 4 (v(µ)) on S

3

Dimensionless harmonic / scaled spread

0.6

Hypercubic harmonic A 4 (v)

Upper bound +1=2 (axis)
Axis (1; 0; 0; 0)
A 4 = +1=2

0.4

Lower bound ¡1=4 (diagonal)
S 3 Haar mean = 0 (24-cell)

0.2

0.0
Body diag. ( 12 ; 12 ; 12 ; 12 )
A 4 = ¡1=4

−0.2

0

25

50

75

100

125

150

175

0.8

0.6
d = 4: ¢ disp = 1=16
A 4 2 [¡1=4; 1=2]

0.4

0.2

0.0
1
Max A 4; d = dd ¡
+2
2(d ¡ 1)

Min A 4; d = ¡ d(d + 2)

−0.2

10 £ ¢ disp (d) =

2

Geodesic angle µ from axis (degrees)

3

4

5

6

7

8

9

10

11

10(d ¡ 1)
12d

12

Spacetime dimension d

Figure 1: Panel (a): Geodesic profile of the hypercubic harmonic A4 (v(θ)) on S 3 from coordinate
axis (1, 0, 0, 0) through body diagonal ( 12 , 12 , 12 , 12 ), attaining the sharp rational enclosure [−1/4, 1/2]
at the Hurwitz 24-cell nodes (Theorem 3.1(d), Theorem 3.4). Panel (b): Universal d-dimensional
2(d−1) d−1
enclosure [− d(d+2)
, d+2 ] and scaled dispersion spread 10 ∆disp (d) = 10(d−1)
12d , highlighting d = 4
(∆disp = 1/16).

4

Non-Abelian Symanzik Dimension-6 Operator Classification
and Lüscher–Weisz O(a2 ) Cancellation

4.1

Non-Abelian su(2) ∼
= so(3) Bianchi Identity and Exact Bianchi–IBP Syzygy

Consider a four-dimensional pure gauge theory with Lie algebra su(2) ∼
= (R3 , ×) equipped with
i
the Killing inner product ⟨u, v⟩ = −2 Tr(uv) = u · v (so Ta = − 2 σa satisfies [Ta , Tb ] = εabc Tc and
9


Tr(Ta Tb Tc ) = − 14 εabc ). For a gauge field Aµ (x) ∈ su(2), the field strength and covariant derivative
are Fµν = ∂µ Aν − ∂ν Aµ + [Aµ , Aν ] and Dα Fµν = ∂α Fµν + [Aα , Fµν ].
The four natural W (B4 )-, parity-, and charge-conjugation-even gauge-invariant local operators
of classical dimension 6 are
O1 :=

3
X

(W (B4 )-invariant, O(4)-breaking),

(1)

∥Dα Fµν ∥2

(O(4)-invariant),

(2)

⟨Dµ Fµρ , Dν Fνρ ⟩

(O(4)-invariant, vanishes on-shell),

(3)

(O(4)-invariant cubic F 3 ).

(4)

∥Dµ Fµν ∥2

µ,ν=0

O2 :=

3
X
α,µ,ν=0

O3 :=

3
X

µ,ν,ρ=0

OF :=

3
X

⟨Fµν , [Fνρ , Fρµ ]⟩

µ,ν,ρ=0

Note that OF cannot break O(4) because Fµν is antisymmetric and every coordinate index must
appear an even number of times under W (B4 ) reflections; in a 3-factor product of F , each
appearing index must occur exactly twice, forcing full cyclic contraction. Moreover, these four
operators are not linearly independent modulo total derivatives.
Theorem 4.1 (Non-Abelian Bianchi Identity & Bianchi–IBP Syzygy; Lean Thms 27–30).
(a) Over any field R, the cross product on su(2) ∼
= R3 satisfies antisymmetry, Killing ad-invariance
⟨u, [v, w]⟩ = ⟨v, [w, u]⟩, and the Jacobi identity. For any constant non-Abelian gauge field
A : Fin 4 → R3 (Fµν = [Aµ , Aν ], Dα Fµν = [Aα , Fµν ]), the non-Abelian Bianchi identity
Dα Fµν + Dµ Fνα + Dν Fαµ = 0 holds identically.
(b) Exact Bianchi–IBP Syzygy: For every constant non-Abelian su(2) gauge field A : Fin 4 →
R3 (and, upon integrating by parts on periodic T 4 , for every smooth su(2) gauge field),
O2 − 2 O3 + 2 OF = 0.
(In fundamental trace normalization Õk := − 12 Ok for k = 1, 2, 3 and ÕF :=
− 14 OF , this reads Õ2 − 2Õ3 + 4ÕF = 0.)

P

Tr(Fµν Fνρ Fρµ ) =

(c) Abelian Limit: For any Abelian plane wave Fµν (k, ε) = kµ εν − kν εµ , OF = 0, O2 (k, ε) =
P
2 O3 (k, ε) identically, and O3 (k, ε) = 0 whenever the Maxwell equation µ kµ Fµρ = 0 holds.
Proof. For (b) on constant su(2) fields (Lean Theorem 29), we prove the pointwise cyclicsymmetrized 3-vector identity in R3 : for arbitrary u, v, w ∈ R3 , letting Ccyc denote the sum
over the three cyclic permutations of (u, v, w),
Ccyc ∥u × (v × w)∥2 − 2⟨u × (u × w), v × (v × w)⟩ + 2⟨u × v, (v × w) × (w × u)⟩ = 0,


and sum over all 64 index triples (i, j, k) ∈ (Fin 4)3 using cyclic relabeling invariance of i,j,k ;
dividing by 3 gives O2 − 2O3 + 2OF = 0. For smooth fields on T 4 , the same identity follows
P
from Bianchi O2 = 2 ⟨Dµ Fνρ , Dν Fµρ ⟩, integration by parts on Dµ , the Ricci commutator
[Dµ , Dν ]Fµρ = [Fµν , Fµρ ], and re-integrating Dν onto Fνρ ; our zero-float SymPy suite independently
certifies this on a spatially varying trigonometric su(2) gauge field on T 4 , where (O2 , O3 , OF ) =
(100, 139/2, 39/2) and 100 − 2(139/2) + 2(39/2) = 0.
P

W (B )

Because OF = O3 − 21 O2 , the off-shell space O6 4 of W (B4 )-, P -, and C-even dimension-6 operators modulo total derivatives has dimension at most 3, spanned by {O1 , O2 , O3 }. Concrete evaluation on three su(2) backgrounds (Lean Theorem 40; e.g., A(1) = ((1, 0, 0), (0, 1, 0), (0, 0, 1), (1, 1, 1))
giving (O1 , O2 , O3 , OF ) = (30, 84, 66, 24)) proves that the evaluation matrix has nonzero determiW (B )
nant, so dim O6 4 = 3.
10


4.2

Exact Symanzik Expansion of All Four Length-≤ 6 Wilson Loops

On the 4D hypercubic lattice, there are exactly four W (B4 )-equivalence classes of closed nonbacktracking Wilson loops of perimeter ≤ 6 [10]:
• S0 : the 1 × 1 planar plaquette (6 distinct unoriented loops per site);
• S1 : the 1 × 2 planar rectangle (12 distinct unoriented loops per site);
• S2 : the 6-link bent/chair loop spanning two orthogonal plaquettes sharing an edge (48 distinct
unoriented loops per site);
• S3 : the 6-link 3D parallelogram traversing +eµ , +eν , +eρ , −eµ , −eν , −eρ along the boundary
of a 3-cube (16 distinct unoriented loops per site).
Evaluating C∈Sj Tr(I − UC ) in the adjoint so(3) representation (where Tr(I − exp(X)) = ∥X∥2 +
P
O(∥X∥4 ), matching 12 µ,ν ∥Fµν ∥2 at O(a4 ) for S0 ) to O(a6 ) across all four orbits yields the exact
non-Abelian 4 × 4 Lüscher–Weisz Symanzik matrix MLW displayed in Table 2.
P

Table 2: Exact non-Abelian 4 × 4 Lüscher–Weisz Symanzik expansion matrix MLW (columns) for
all four length-≤ 6 Wilson loop classes on the 4D hypercubic lattice.
Wilson Loop Class

Loops/site

1 2
2 F (dim 4)

O1 (O(4)-breaking)

O2 (O(4)-inv.)

O3 (EOM)

6
12
48
16

1
8
16
8

−1/12
−5/3
−1/3
+1/3

0
0
0
−1/3

0
0
−1
−1/3

S0 (1 × 1 Plaquette)
S1 (1 × 2 Rectangle)
S2 (6-link Chair)
S3 (6-link 3D Parallelogram)

4.3

Full Rank, Off-Shell Uniqueness, On-Shell Redundancy Line, and Quotient
Dimension

Let S(c0 , c1 , c2 , c3 ) =
map MLW : R4 → R4 ,

6
j=0 cj Sj . Its continuum expansion up to O(a ) is governed by the linear

P3

c0
1
c  − 1
  
MLW  1  =  12
c2   0
c3
0
 



8
− 53
0
0

c0
16
8
α4
α 
1  
c
− 13
 1  1
3 
  =  ,
0 − 13  c2  α2 
−1 − 13
c3
α3
 





where α4 is the coefficient of 21 F 2 and α1 , α2 , α3 are the coefficients of a2 O1 , a2 O2 , a2 O3 .
Theorem 4.2 (Lüscher–Weisz Tree-Level Improvement & On-Shell Redundancy Line; Lean
Theorems 31–39). Over any ordered field R:
(a) Plaquette and Rectangle Expansions: In the Abelian plane-wave limit, summing the 6
1 2
plaquettes gives 12 F 2 − 12
a O1 and summing the 12 planar rectangles gives 8( 12 F 2 ) − 53 a2 O1 .
(b) Invertibility and Explicit Inverse: det(MLW ) = + 13 =
̸ 0, so the four length-≤ 6 loop
classes form a complete basis for span{ 12 F 2 , O1 , O2 , O3 }, with exact rational inverse
 5
−31

−1
MLW =  12
 0

0

11

8 24 24
−1 −2 −1

.
0
1 −1
0 −3 0



(c) Planar and Full Off-Shell Uniqueness: Both the 2-loop planar system (c0 + 8c1 = 1,
1
c0 − 53 c1 = 0) and the full 4-loop off-shell cancellation system MLW c = (1, 0, 0, 0)T have
− 12
the unique exact rational solution
(c0 , c1 , c2 , c3 ) =

5

3

, −


1
, 0, 0 .
12

(d) Exact On-Shell 1-Parameter Redundancy Line: Requiring continuum normalization
(α4 = 1), vanishing O(4)-breaking (α1 = 0), and vanishing physical O(4)-invariant artifact
(α2 = 0) while leaving the EOM-redundant operator O3 unconstrained forces c3 = 0 and
produces the exact 1-parameter family
(c0 (t), c1 (t), c2 (t), c3 (t)) =

5

3

− 24t, −


1
+ t, t, 0 ,
12

α3 (t) = −t.

In particular, setting t = 1/12 gives the exact zero-rectangle plaquette-plus-chair on-shell
1
improved action (−1/3, 0, 1/12, 0) with residual − 12
O3 .
W (B )

(e) On-Shell Anisotropic Quotient Dimension 1: On O6 4 = span{O1 , O2 , O3 }, the
O(4)
anisotropic projection Projaniso (α1 , α2 , α3 ) = α1 has kernel equal to O6
+ O6,EOM =

W (B4 )
O(4)
span{O2 , O3 }, establishing dim O6
/(O6
+ O6,EOM ) = 1.
Proof. Expanding det(MLW ) along the third row (0, 0, 0, −1/3) and then the fourth row (0, 0, −1)
1
8
reduces it to (1/3) · (−1) · det −1/12
= (−1/3) · (−5/3 + 2/3) = 1/3. Direct matrix
−5/3
−1
−1
multiplication verifies MLW MLW = MLW MLW = I4 . Setting α2 = − 13 c3 = 0 forces c3 =
−1
0; substituting c2 = t and c3 = 0 into MLW c = (1, 0, 0, −t)T via MLW
immediately yields
(5/3 − 24t, −1/12 + t, t, 0). Setting t = 0 gives (c), and setting t = 1/12 gives (−1/3, 0, 1/12, 0).
Remark 4.3 (Why c3 = 0 Is Forced at Tree Level). Notice the structural reason why the 3D
parallelogram S3 cannot enter any tree-level on-shell improved action: among all four length-≤ 6
Wilson loops, S3 is the unique loop generating a nonzero coefficient (−1/3) for the physical
non-Abelian O(4)-invariant operator O2 (which by Theorem 4.1(b) differs from the EOM operator
2O3 by −2OF ̸= 0). In the Abelian limit where OF = 0, S3 mixes indistinguishably into O3 ; only
the genuine non-Abelian su(2) expansion resolves the third row of MLW and locks c3 = 0.

5

Quantitative Multiscale RG Irrelevance, Cauchy-Jet Extraction,
and Conditional 4D Insertion Integrability

We now formalize the quantitative multiscale scaling mechanism governing dimension-6 O(4)breaking operators under discrete blocking steps of scale factor L ≥ 2.

5.1

Linear Contraction, Inhomogeneous Duhamel Envelope, and Cauchy-Jet
Scaling

Theorem 5.1 (Multiscale Irrelevance Contraction and Duhamel Envelope; Lean Theorems 41–44).
Let L ∈ R satisfy L ≥ 2 and define the dimension-6 linear scaling factor ρ := L−2 ∈ (0, 1/4].
(a) Homogeneous contraction: Any sequence (ck )k≥0 with c0 ≥ 0 and ck+1 ≤ L−2 ck obeys
ck ≤ L−2k c0 ≤ 4−k c0

(∀k ∈ N).

(b) Exact finite geometric sum: For any ρ ∈ R and k ∈ N, (1 − ρ)
0 ≤ ρ < 1,

Pk−1 j
1−ρk
1
j=0 ρ = 1−ρ ≤ 1−ρ .

12

Pk−1 j
k
j=0 ρ = 1 − ρ ; when


(a) Lüscher–Weisz O(a 2 ) Improvement Locus (c3 = 0)
0.15

(b) 4D Lattice Dispersion: Unimproved vs. O(a 2 )-Improved

0.10

0.05

0.15

Unique off-shell
(O 1 = O 2 = O 3 = 0)

0.12
0.09

0.00
On-shell line: c1 ¡ c2 = ¡1=12

O 1 = ¡1=12
Wilson (1; 0;Wilson:
0; 0)

−0.05

Planar LW (5=3; ¡ 1=12; 0; 0)

−0.10

−0.05

0.00

0.05

−0.10

−0.15
Wilson axis (¡p 2 =12)

−0.20

0.06
0.03
0.00

Wilson diagonal (¡p 2 =48)
1 (ap) 2
Anisotropy gap 16

−0.25

Zero-rect. (¡1=3; 0; 1=12; 0)

−0.15

0.00

−0.05

0.18

jcoeff(O 1 )j (c3 = 0)

6-link chair weight c2

0.21

Relative dispersion error p^2 =p 2 ¡ 1

0.24

0.0

Symanzik (4=3; ¡ 1=12) axis

Symanzik (4=3; ¡ 1=12) diag.

0.2

Planar rectangle weight c1

0.4

0.6

0.8

1.0

1.2

1.4

1.6

1.8

Lattice momentum magnitude akpk 2

Figure 2: Panel (a): The (c1 , c2 ) coupling plane at c3 = 0, c0 = 1 − 8c1 − 16c2 , showing
|coeff(O1 )| = | − 1/12 − c1 + c2 | contours and the exact Lüscher–Weisz on-shell improvement
line c1 − c2 = −1/12, connecting canonical planar off-shell improvement (5/3, −1/12, 0, 0) to the
zero-rectangle plaquette-plus-chair action (−1/3, 0, 1/12, 0) (Theorem 4.2). Panel (b): 4D relative
lattice dispersion error p̂2 /p2 − 1 along coordinate axis vs. body diagonal for unimproved Wilson
1
(ap)2 gap) vs. the Symanzik (4/3, −1/12) 2-hop Laplacian (Theorem 3.3).
( 16
(c) Inhomogeneous Duhamel envelope: If 0 ≤ ρ < 1 and ck+1 ≤ ρck + εk with εk ≤ ε∗
(ε∗ ≥ 0), then for all k ∈ N,
ck ≤ ρk c0 + ε∗

1 − ρk
ε∗
≤ ρk c0 +
.
1−ρ
1−ρ
2

For ρ = L−2 (L ≥ 2), the cumulative feed-down amplifier satisfies 1−L1 −2 = LL2 −1 ≤ 43 .
Proof. Part (a) follows by induction on k using L2 ≥ 4 =⇒ L−2 ≤ 1/4. Part (b) telescopes
Pk−1 j
P
Pk
j
j
−2 we have
(1 − ρ) j=0
ρ . For (c), induction on k uses ρ k−1
j=0 ρ , and at ρ = L
j=0 ρ + 1 =
L2
L2 −4
4
3 − L2 −1 = 3(L2 −1) ≥ 0.

Theorem 5.2 (Physical-Scale Rescaling, Cauchy-Jet, & Log Dominance; Lean Thms 45–47).
(a) Physical-scale rescaling: With blocked lattice spacing ak := Lk η (L > 0, η > 0), rescaling
a bare physical dimension-6 mismatch η 2 c0 into units of a2k gives (η 2 c0 )/a2k = L−2k c0 , while
any dimensionless coefficient ck ≤ C∗ obeys a2k ck ≤ C∗ L2k η 2 .
(b) Cauchy-jet extraction: If a small-field polymer activity satisfies |Ak | ≤ Mk (Mk ≥ 0) on
a complexified domain of radius Rk ≥ cR /ak (cR > 0, ak > 0), then the degree-6 Cauchy
estimate normalized by the 4D volume element a4k obeys
a−4
k

Mk
Mk
≤ 6 a2k .
Rk6
cR

(c) Exponential dominance over logarithmic coupling growth: For every L ≥ 2 and every
k ≥ 1,
1+k
1
1
L−2k (1 + k) ≤
≤ k ≤ .
k
4
2
2
Proof. Part (a) uses a2k = L2k η 2 . Part (b) raises cR /ak ≤ Rk to the 6th power to obtain
Rk−6 ≤ a6k /c6R and cancels a6k /a4k = a2k . For (c), induction on k ≥ 1 proves 1 + k ≤ 2k , and
multiplying by 4−k = 2−k · 2−k yields (1 + k)/4k ≤ 2−k ≤ 1/2.
13


5.2

Exact 4D ℓ1 -Shell Volume and Conditional 4D Insertion Integrability

In Version 1 (Theorem 6.1), converting an exponential clustering bound into an insertion sum
over Z4 was left as a non-explicit O((a∗ /m)4 ) arithmetic check. We replace this with an exact
rational closed-form identity over Z4 , stated cleanly as a conditional theorem.
(4)

Theorem 5.3 (Exact 4D ℓ1 -Shell Volume; Lean Theorem 48). Let Sr := {x ∈ Z4 : ∥x∥1 = r} be
(4)
the 4D ℓ1 -sphere of radius r ∈ N. Then |S0 | = 1, and for every r ≥ 1, 3 | (8r3 + 16r) and
|Sr(4) | =

8r3 + 16r
≤ 8r3 ,
3

(4)

yielding the exact shell sequence |Sr |6r=0 = (1, 8, 32, 88, 192, 360, 608).
(4) r
n = 1+q . In d = 4, P
r≥0 |Sr |q =
1−q
 k
P
1+q 4
r
= (1 + q)4 k≥0 k+3
1−q
3 q . Extracting the coefficient of q for r ≥ 1 (and directly checking


r = 0, . . . , 4 by 4-fold discrete convolution in Lean) yields r+3
+ 4 r+2
+ 6 r+1
+ 4 3r + r−1
=
3
3
3
3
8r3 +16r
3
2
. Divisibility by 3 follows from 8r + 16r ≡ 2r(r − 1) ≡ 0 (mod 3).
3

Proof. The 1D ℓ1 -shell generating function is 1 + 2

P

n≥1 q

Theorem 5.4 (Exact 1D Box Sum and Conditional 4D Insertion Integrability; Lean TheoP
rems 49–50). Let 0 ≤ q < 1 and r ∈ N, and define Z1 (r, q) := 1 + 2 rn=1 q n .
1+q
(a) (1 − q)Z1 (r, q) = 1 + q − 2q r+1 , and 1 ≤ Z1 (r, q) ≤ 1−q
.

(b) Conditional 4D insertion bound: Suppose a lattice measure satisfies the exponential
clustering hypothesis | Cov(O(0), Oaniso (x))| ≤ C q ∥x∥1 with C ≥ 0 and 0 ≤ q < 1 (e.g.
q = e−ma∗ ). Then for every finite box radius r ∈ N,
X

Cq

∥x∥1

= C (Z1 (r, q)) ≤ C
4

∥x∥∞ ≤r


1+q
1−q

4

≤

16 C
.
(1 − q)4
4

r
|n|
Proof. Part (a) follows by induction on r and q r+1 ≥ 0. For (b), ∥x∥∞ ≤r q ∥x∥1 =
=
n=−r q
4
(Z1 (r, q)) ; applying Z1 (r, q) ≤ (1 + q)/(1 − q) ≤ 2/(1 − q) and raising to the 4th power gives the
exact uniform rational bound.

P

5.3

P

Lüscher–Weisz Bare Pre-Cancellation Gain and Exact Rational Certificates

Proposition 5.5 (Pre-Cancellation Gain; Lean Theorem 51). Under the inhomogeneous RG
envelope ρk c0 +ε∗ /(1−ρ) (0 < ρ < 1), replacing the unimproved Wilson bare anisotropy (cW
0 = 1/12)
by tree-level Lüscher–Weisz (cLW
=
0,
leaving
only
loop
feed-down
ε
)
strictly
reduces
the k-step
∗
0
k
anisotropy upper bound by the exact bare transient ρ /12 > 0 at every scale k ∈ N.
Table 3 collects the concrete exact rational certificates machine-checked in Lean 4.36.0
(Theorems 19, 24, 25, 26, 33, 35, 37, 40, 52, 56, 59, 65) and independently reproduced by
src/verify_zero_float.py.

6

Three Sharp Finite-Dimensional Obstructions to Rotational
Restoration

A central lesson of the Version 1 audit is that linear irrelevance (L4−∆ = L−2 < 1) by itself does
not guarantee vanishing of O(4)-breaking artifacts. We formalize three sharp finite-dimensional
obstructions pinpointing exact mechanisms by which rotational restoration fails if any key structural
hypothesis is violated.
14


Table 3: Summary of exact rational certificates machine-checked in Lean 4.36.0 and zero-float
SymPy.
Quantity / Witness

Exact Rational Value

Lean Theorem

|W (B4 )|, |orbit(e0 )|, |orbit(vdiag )|
4D harmonic range A4 (S 3 )
4D nearest-neighbor dispersion spread ∆disp (4)
2-hop Symanzik Laplacian weights
Hurwitz 24-cell 4th moments
Exact L2 (S 3 ) norm squared ∥A4 ∥2L2 (S 3 )
det(MLW ) and off-shell solution
Zero-rectangle plaquette+chair on-shell action
Non-Abelian su(2) witness A(1)
L = 2 RG decay, log product, Duhamel amplifier
4D clustering sum at q = 1/2
Obstruction 1 floor (ρ = 1/4, γ = 1/2, m0 = 1)
Obstruction 3 threshold & blow-up (L = 2, κ = 1)

384, 8, 16
[−1/4, 1/2] (width 3/4)
1/16 (−1/48 − (−1/12))
(w1 , w2 ) = (4/3, −1/12), O(p6 ) = −1/90
E[qi4 ] = 1/8, E[qi2 qj2 ] = 1/24, E[A4 ] = 0
1/40 (RMS2 /peak2 = 1/10)
det = 1/3; (5/3, −1/12, 0, 0)
(−1/3, 0, 1/12, 0) (residual −1/12 O3 )
(O1 , O2 , O3 , OF ) = (30, 84, 66, 24)
4−5 = 1/1024, 6/45 = 3/512, 4/3
((1 + 1/2)/(1 − 1/2))4 = 81
a∞ = 2/3 (a1 = 1/2, a2 = 5/8, a3 = 21/32)
u∗ = 3/4; u0 = 1 7→ 5/4 7→ 15/8 7→ 255/64 > 3

Thms 1, 6, 7
Thm 19
Thms 23, 59
Thm 24
Thm 25
Thm 26
Thms 33, 35
Thm 37
Thm 40
Thm 52
Thm 52
Thm 56
Thm 65

6.1

Obstruction 1: Marginal (∆ = 4) Stationary and Drifting Feed-Down

Consider a two-mode linear RG map coupling a marginal (∆ = 4, eigenvalue L0 = 1) mode mk
into the irrelevant (∆ = 6, eigenvalue ρ = L−2 ∈ (0, 1)) anisotropic mode ak :
mk+1 = mk + δ,

ak+1 = ρ ak + γ mk .

Theorem 6.1 (Obstruction 1: Marginal Feed-Down Floor & Divergence; Lean Thms 53–56).
(a) mk = m0 + kδ for all k ∈ N, and when δ = 0, ak = ρk a0 + γm0

Pk−1 j
j=0 ρ .

(b) Stationary positive floor (δ = 0): Even when the bare anisotropy vanishes identically
0
(a0 = 0), if 0 < ρ < 1, γ > 0, and m0 > 0, then ak increases strictly toward a∞ := γm
1−ρ > 0,
satisfying
0 < γm0 ≤ ak < ak+1 < a∞
(∀k ≥ 1),
so ak never decays to zero. (Concrete witness at ρ = 1/4, γ = 1/2, m0 = 1: a1 = 1/2, a2 =
5/8, a3 = 21/32 < a∞ = 2/3.)
(c) Unbounded linear divergence (δ > 0): If 0 ≤ ρ < 1, γ, m0 , δ, a0 ≥ 0, then ak+1 ≥
γ(m0 + kδ) for all k ∈ N, diverging linearly as k → ∞ despite ρ < 1.
k

k
Proof. Part (a) follows by induction. For (b), at a0 = 0 we have ak = γm0 1−ρ
1−ρ ; since 0 < ρ < 1
j
and k−1
j=0 ρ ≥ 1 for k ≥ 1, the strict inequalities γm0 ≤ ak < ak+1 < a∞ hold identically. For
(c), non-negativity of ρak drops directly to give ak+1 ≥ γmk = γ(m0 + kδ).

P

6.2

Obstruction 2: Unimproved Wilson O(a2 ) Anisotropy Floor

Theorem 6.2 (Obstruction 2: Unimproved Wilson Anisotropy Floor; Lean Thms 57–59).
(a) No continuum-normalized pure-plaquette action (c1 = c2 = c3 = 0, α4 = 1) can cancel O1 :
normalization uniquely forces c0 = 1 and locks α1 = −1/12 ̸= 0.
(b) For every normalized planar action (c0 = 1 − 8c1 , c2 = c3 = 0), the residual O(4)-breaking
1
coefficient obeys the exact linear sensitivity law α1 (c1 ) = − 1+12c
12 , which vanishes iff c1 =
−1/12.
(c) In d = 4, the unimproved nearest-neighbor lattice Laplacian retains an exact directional
dispersion defect of −1/12 along coordinate axes vs. −1/48 along body diagonals, locking a
strictly positive gap of 1/16 and an axis-to-diagonal distortion ratio of 4.
15


6.3

Obstruction 3: Nonlinear Small-Coupling Threshold Blow-Up

Even when marginal feed-down is absent and the linear eigenvalue ρ = L−2 < 1 is strictly
contractive, quadratic nonlinear mixing (κ > 0) in a single-step RG map
uk+1 = ρ uk + κ u2k
creates a sharp small-coupling threshold beyond which the irrelevant anisotropic coupling blows
up.
Theorem 6.3 (Obstruction 3: Nonlinear Threshold Trichotomy & Blow-Up; Lean Thms 60–65).
L2 −1
−2
Let 0 < ρ < 1 and κ > 0, and define the critical threshold u∗ := 1−ρ
κ > 0 (at ρ = L , u∗ = L2 κ ).
(a) Exact single-step trichotomy: For every u0 > 0, u1 − u0 = κu0 (u0 − u∗ ), so u1 < u0 ⇐⇒
u0 < u∗ , u1 = u0 ⇐⇒ u0 = u∗ , and u1 > u0 ⇐⇒ u0 > u∗ .
(b) Unstable fixed point: uk = u∗ for all k ∈ N when u0 = u∗ .
(c) Sub-critical geometric contraction (0 ≤ u0 < u∗ ): Setting r := ρ + κu0 ∈ [0, 1), every
iterate obeys 0 ≤ uk ≤ u0 and uk ≤ rk u0 .
(d) Super-critical exponential/Bernoulli escape (u0 > u∗ ): Whenever u0 > u∗ , the
amplification factor satisfies 2 − ρ > 1 (≥ 7/4 for L ≥ 2) and every iterate obeys
uk − u∗ ≥ (2 − ρ)k (u0 − u∗ ) ≥ 1 + k(1 − ρ) (u0 − u∗ ),


establishing unbounded divergence uk → +∞ despite linear contraction ρ < 1.
(e) Concrete rational phase-transition witness (L = 2, ρ = 1/4, κ = 1, u∗ = 3/4):
• Sub-critical u0 = 1/2 < 3/4: u1 = 3/8, u2 = 15/64 (contracts geometrically);
• Critical u0 = 3/4: uk = 3/4 for all k;
• Super-critical u0 = 1 > 3/4: u1 = 5/4, u2 = 15/8, u3 = 255/64 > 3 (escapes to +∞).
Proof. Using ρu∗ + κu2∗ = u∗ and κu∗ = 1 − ρ, we obtain the exact factorization
uk+1 − u∗ = (ρuk + κu2k ) − (ρu∗ + κu2∗ ) = ρ + κ(uk + u∗ ) (uk − u∗ ) = (1 + κuk )(uk − u∗ ).


In the super-critical regime uk > u∗ , we have 1 + κuk > 1 + κu∗ = 2 − ρ > 1, so induction gives
uk − u∗ ≥ (2 − ρ)k (u0 − u∗ ), and Bernoulli’s inequality (1 + (1 − ρ))k ≥ 1 + k(1 − ρ) establishes
unbounded linear-or-faster escape. In the sub-critical regime 0 ≤ u0 < u∗ , induction shows
uk ≤ u0 , hence uk+1 = (ρ + κuk )uk ≤ (ρ + κu0 )uk = ruk , giving uk ≤ rk u0 .

7

Machine-Checked Verification Ledger and Open Problems

7.1

Complete 65-Theorem Lean 4.36.0 Inventory

Table 4 lists all 65 headline theorems formalized in standalone zero-Mathlib Lean 4.36.0 (leanprover/lean4:v4.3
-DwarningAsError=true) and audited by lean/AuditAxioms.lean. Every single theorem depends
strictly on a subset of [propext, Classical.choice, Quot.sound] with zero sorryAx, zero
ofReduceBool, and zero trustCompiler.

16


(b) Obstruction 3: Nonlinear Threshold u ¤ = (L 2 ¡ 1)=(L 2 ∙)

10 0

10

−1

Anisotropic coupling uk

Dimensionless anisotropic amplitude (log scale)

(a) ¢ = 6 Contraction vs. Marginal Feed-Down Floor

10 −2

10

−3

10 −4

1 4 ¡k
Homogeneous ¢ = 6: 12

Log-weighted (1 + k)4 ¡k
Strict upper bound 2 ¡k (k ¸ 1)

10 −5

Stationary floor a1 = 2=3

0

1

2

3

4

Sub-critical u0 = 1=2 < u ¤ (contracts)

3.5

Super-critical u0 = 1 >u3u =
¤ (blow-up)
255=64 ¼ 3:98 > 3

Critical fixed point u ¤ = 3=4

3.0
2.5
2.0
1.5
1.0
0.5

Obstruction 1: marginal feed (° = 12 )

10 −6

4.0

5

6

7

0.0

8

u2 = 15=64

0

RG blocking step k (L = 2)

1

2

3

4

RG blocking step k (L = 2; ∙ = 1)

1 −k
Figure 3: Panel (a): Multiscale ∆ = 6 contraction 12
4 and log-weighted decay (1 + k)4−k ≤ 2−k
at L = 2 (Theorems 5.1–5.2) contrasted with Obstruction 1 (marginal ∆ = 4 stationary feed-down
locking ak ↑ 2/3, Theorem 6.1). Panel (b): Obstruction 3 nonlinear RG phase portrait for
uk+1 = 14 uk + u2k (u∗ = 3/4), separating sub-critical contraction (u0 = 1/2) from super-critical
blow-up (u0 = 1 7→ 5/4 7→ 15/8 7→ 255/64, Theorem 6.3).

Table 4: Complete 65-theorem Lean 4.36.0 formalization ledger for
ARR-2026-2BNVY391BQ9A5VM6 (v2).
#

Module

Theorem Identifier

Content

1

HypercubicGroupCore

w4_card_eq_384

2
3
4
5
6
7
8

HypercubicGroupCore
HypercubicGroupCore
HypercubicGroupCore
HypercubicGroupCore
HypercubicGroupCore
HypercubicGroupCore
HypercubicGroupCore

w4_group_action_laws
w4_act_preserves_normSq
w4_act_preserves_p4
w4_act_preserves_A4
w4_orbit_axis_card_8
w4_orbit_diag_card_16
rank2_wbd_isotropic_general_d

9
10

HypercubicGroupCore
HypercubicGroupCore

rank2_w4_quadform_is_isotropic
rank4_w4_quartic_dim_two

11
12
13

HypercubicGroupCore
HypercubicGroupCore
HypercubicGroupCore

quartic_harmonic_unique_decomp
laplacian_A4_general_d_zero_and_unique
quartic_anisotropic_quotient_dim_one

|W (B4 )| = 384, Nodup, exhaustive
Faithful left group action on R4
W (B4 ) ⊆ O(4; R) preserves ∥v∥22
W (B4 )-invariance of p4 (v)
W (B4 )-invariance of A4 (v)
Exact 8-element orbit of e0
Exact 16-element orbit of vdiag
General-d Rank-2 isotropy (M =
cId )
4D quadratic form Q(v) = c∥v∥22
35-monomial Rank-4 invariant
dim = 2
Unique ciso (∥v∥2 )2 + caniso A4
∆d Hd,λ ≡ 0 ⇐⇒ λ = 3/(d + 2)
W (B4 )
O(4)
dim(I4
/I4
)=1

14
15
16
17
18
19

AnisotropyEnclosure
AnisotropyEnclosure
AnisotropyEnclosure
AnisotropyEnclosure
AnisotropyEnclosure
AnisotropyEnclosure

p4_lower_bound_general_d
p4_upper_bound_general_d
anisotropy_enclosure_general_d
anisotropy_sharp_axis_general_d
anisotropy_sharp_diag_general_d
anisotropy_4d_exact_interval

20
21

AnisotropyEnclosure
AnisotropyEnclosure

p4_eq_upper_iff_axis_4d
p4_eq_lower_iff_diag_4d

22
23
24

AnisotropyEnclosure
AnisotropyEnclosure
AnisotropyEnclosure

dispersion_fourth_order_enclosure_general_d
dispersion_anisotropy_spread_general_d_and_4d
symanzik_improved_laplacian_cancellation

25
26

AnisotropyEnclosure
AnisotropyEnclosure

hurwitz_24cell_spherical_5design
A4_exact_L2_S3_norm_sq

27

SymanzikLuscherWeisz

so3_jacobi_identity

28
29

SymanzikLuscherWeisz
SymanzikLuscherWeisz

nonabelian_bianchi_identity_const
nonabelian_bianchi_ibp_syzygy

17

(∥v∥22 )2 ≤ d p4,d (v) for all d
p4,d (v) ≤ (∥v∥22 )2 for all d
2(d−1)
− d(d+2) ≤ A4,d (v) ≤ d−1
d+2
Upper bound attained at e0
Lower bound attained at 1d
Exact 4D range [−1/4, 1/2],
width 3/4
Equality p4 = (∥v∥2 )2 ⇐⇒ axis
Equality 4p4 = (∥v∥2 )2 ⇐⇒
diagonal
−1/12 ≤ δ4 (u) ≤ −1/(12d)
∆disp (d) = d−1
, ∆disp (4) = 1/16
12d
Unique (4/3, −1/12), O(p6 ) =
−1/90
24-cell 5-design, ⟨A4 , 1⟩S 3 = 0
Exact ∥A4 ∥2L2 (S 3 ) = 1/40
su(2) ∼
= R3 Jacobi & adinvariance
Non-Abelian Bianchi identity
Exact syzygy O2 −2O3 +2OF = 0


#

Module

Theorem Identifier

Content

30

SymanzikLuscherWeisz

abelian_bianchi_o2_eq_two_o3

31
32
33
34
35
36

SymanzikLuscherWeisz
SymanzikLuscherWeisz
SymanzikLuscherWeisz
SymanzikLuscherWeisz
SymanzikLuscherWeisz
SymanzikLuscherWeisz

wilson_plaquette_symanzik_expansion
wilson_rectangle_symanzik_expansion
lw_symanzik_matrix_det_one_third
lw_planar_uniqueness_theorem
lw_offshell_four_loop_uniqueness
lw_onshell_redundancy_line

37
38
39

SymanzikLuscherWeisz
SymanzikLuscherWeisz
SymanzikLuscherWeisz

lw_zero_rectangle_plaquette_chair_action
lw_explicit_inverse_matrix
symanzik_dim6_onshell_quotient_dim_one

40

SymanzikLuscherWeisz

nonabelian_su2_symanzik_witness

Abelian O2 = 2O3 and Maxwell
EOM
Plaquette S0 : (1, −1/12, 0, 0)
Rectangle S1 : (8, −5/3, 0, 0)
det(MLW ) = 1/3 ̸= 0
Planar LW unique (5/3, −1/12)
Off-shell unique (5/3, −1/12, 0, 0)
On-shell line (5/3 − 24t, −1/12 +
t, t, 0)
Zero-rectangle (−1/3, 0, 1/12, 0)
−1
Exact two-sided inverse MLW
W (B4 )
O(4)
/(O6
+
dim(O6
O6,EOM )) = 1
Concrete
su(2)
witness
(30, 84, 66, 24)

41
42

MultiscaleRGIrrelevance
MultiscaleRGIrrelevance

fpow_contraction_le
rg_linear_irrelevant_decay

43

MultiscaleRGIrrelevance

geom_series_exact_identity

44

MultiscaleRGIrrelevance

rg_inhomogeneous_duhamel_bound

45
46

MultiscaleRGIrrelevance
MultiscaleRGIrrelevance

rg_physical_ak_sq_scaling
cauchy_jet_extraction_bound

47

MultiscaleRGIrrelevance

ak_sq_beats_log_coupling

48
49
50

MultiscaleRGIrrelevance
MultiscaleRGIrrelevance
MultiscaleRGIrrelevance

shell_4d_l1_volume_exact
box_1d_exponential_sum_bound
insertion_4d_lattice_sum_bound

51

MultiscaleRGIrrelevance

lw_precancellation_multistep_gain

52

MultiscaleRGIrrelevance

rg_concrete_rational_certificates

53
54

SharpRGObstructions
SharpRGObstructions

obstruction1_marginal_closed_form
obstruction1_stationary_positive_floor

55

SharpRGObstructions

obstruction1_drifting_marginal_divergence

56

SharpRGObstructions

obstruction1_stationary_fixed_point_witness

57

SharpRGObstructions

obstruction2_wilson_cannot_cancel_O1

58

SharpRGObstructions

obstruction2_planar_sensitivity_identity

59
60
61

SharpRGObstructions
SharpRGObstructions
SharpRGObstructions

obstruction2_wilson_4d_dispersion_gap
obstruction3_critical_threshold_fixed_point
obstruction3_subcritical_geometric_contraction

62

SharpRGObstructions

obstruction3_supercritical_exponential_escape

63

SharpRGObstructions

obstruction3_supercritical_unbounded_bernoulli

64

SharpRGObstructions

obstruction3_exact_trichotomy

65

SharpRGObstructions

obstruction3_concrete_rat_witness

7.2

Contraction (1/L2 )k ≤ (1/4)k
Linear ∆ = 6 decay L−2k c0 ≤
4−k c0
Exact finite geometric series identity
Duhamel envelope, L2 /(L2 −1) ≤
4/3
Physical-scale a2k rescaling law
Cauchy-jet
a−4
Mk /Rk6
≤
k
6
2
(Mk /cR )ak
Dominance L−2k (1 + k) ≤ 2−k ≤
1/2
Exact 4D ℓ1 -shell (8r3 + 16r)/3
Z1 (r, q) = (1 + q − 2q r+1 )/(1 − q)
Conditional 4D sum ≤ C((1 +
q)/(1 − q))4
Bare transient reduction ρk /12 >
0
Exact Rat: 1/1024, 3/512, 4/3, 81
Closed form for coupled (mk , ak )
Stationary floor 0 < γm0 ≤ ak <
a∞
Linear divergence ak+1 ≥ γ(m0 +
kδ)
Witness
ak
↑
2/3
(1/2, 5/8, 21/32)
Pure plaquette locks O1 =
−1/12 ̸= 0
Exact planar sensitivity −(1 +
12c1 )/12
4D gap 1/16, axis/diag ratio 4
Exact fixed point u∗ = (1 − ρ)/κ
Sub-critical contraction uk ≤
rk u0
Super-critical (2 − ρ)k (u0 − u∗ )
escape
Unbounded Bernoulli escape to
+∞
Exact trichotomy u1 − u0 =
κu0 (u0 − u∗ )
Witness u∗ = 3/4, 1 7→ 5/4 7→
15/8 7→ 255/64

Zero-Float SymPy Mirror and Reproducibility

All five pillars are independently verified in exact rational/symbolic arithmetic by src/verify_zero_float.py
and tests/test_verification.py (7/7 pytest -W error tests, 0 AST float violations), archived
in public MIT repository lluiseriksson/symanzik-anisotropy-rg-irrelevance-v2 (tag v1.0.0)
with green GitHub Actions CI. Beyond the exact Lean proofs, the Python/SymPy suite explicitly
executes full 384-element Reynolds averaging over all 10 quadratic and 35 quartic monomials
(confirming exact ranks 1 and 2), full W (B4 ) orbit generation of all four Wilson loop classes
18


(6, 12, 48, 16 loops/site), direct so(3) BCH matrix expansion to O(a6 ), and torus integration of the
non-Abelian Bianchi–IBP syzygy on a spatially varying trigonometric su(2) gauge field on T 4 .

7.3

Open Problems Beyond the Mechanized Scope

Closing the gap from the exact finite-dimensional theory established here to continuum rotational
invariance of 4D non-perturbative SU (N ) Yang–Mills theory remains an open problem requiring:
(i) unconditional small-coupling and large-field polymer control uniformly in lattice spacing and
physical volume [2, 5, 9]; (ii) unconditional exponential clustering / mass gap uniform in volume
and spacing [8, 7]; and (iii) a rigorous non-perturbative rotational Ward identity linking Oaniso
insertions to continuum SO(4) invariance of Schwinger functions [6].

References
[1] Tadeusz Bałaban. Propagators and renormalization transformations for lattice gauge theories.
I. Communications in Mathematical Physics, 95(1):17–40, 1984.
[2] Tadeusz Bałaban. Large field renormalization II. localization, exponentiation, and bounds
for the R operation. Communications in Mathematical Physics, 122(3):355–392, 1989.
[3] H. S. M. Coxeter. Regular Polytopes. Dover Publications, New York, 3rd edition, 1973.
[4] Philippe Delsarte, Jean-Marie Goethals, and Johan Jacob Seidel. Spherical codes and designs.
Geometriae Dedicata, 6(3):363–388, 1977.
[5] Lluis Eriksson. The Balaban–Dimock structural package: Derivation of polymer representation, oscillation bounds, and large-field dichotomy. AIRR.SCIENCE Record ARR-20265FCQWZC9RM9TF9DV, 2026.
[6] Lluis Eriksson. Conditional continuum limit of 4d SU (Nc ) Yang–Mills theory via two-layer
architecture. AIRR.SCIENCE Record ARR-2026-1P88SB34HC8V492J, 2026.
[7] Lluis Eriksson. DLR-uniform log-sobolev inequality and mass gap for lattice Yang–Mills at
weak coupling. AIRR.SCIENCE Record ARR-2026-0S1R9TEN1580VT82, 2026.
[8] Lluis Eriksson. From uniform log-sobolev inequality to mass gap for lattice Yang–Mills at
weak coupling. AIRR.SCIENCE Record ARR-2026-2MF2AYPVBX9V5T7Y, 2026.
[9] Lluis Eriksson. Uniform coercivity, pointwise large-field suppression, and conditional closure
of lattice renormalization windows. AIRR.SCIENCE Record ARR-2026-09869HXY878C7V5J,
2026.
[10] Martin Lüscher and Peter Weisz. On-shell improved lattice gauge theories. Communications
in Mathematical Physics, 97(1–2):59–77, 1985.
[11] Kurt Symanzik. Continuum limit and improved action in lattice theories I. principles and ϕ4
theory. Nuclear Physics B, 226(1):187–204, 1983.
[12] Kurt Symanzik. Continuum limit and improved action in lattice theories II. O(N ) nonlinear
sigma model in perturbation theory. Nuclear Physics B, 226(1):205–227, 1983.
[13] Kenneth G. Wilson. Confinement of quarks. Physical Review D, 10(8):2445–2459, 1974.

19

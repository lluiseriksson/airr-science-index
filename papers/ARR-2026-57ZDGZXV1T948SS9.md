# Exterior Syzygy Cohomology, Universal Vanishing, and the Klein-Quadric Threshold of the Third Level of the Clifford Hierarchy

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-57ZDGZXV1T948SS9/](https://airr.science/papers/ARR-2026-57ZDGZXV1T948SS9/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-57ZDGZXV1T948SS9/ARR-2026-57ZDGZXV1T948SS9-v1.pdf](https://airr.science/papers/ARR-2026-57ZDGZXV1T948SS9/ARR-2026-57ZDGZXV1T948SS9-v1.pdf)
- **AIRR Identifier:** `ARR-2026-57ZDGZXV1T948SS9` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Algebra, Projective geometry, Formalized mathematics
- **Keywords:** Clifford hierarchy, semi-Clifford gates, exterior syzygy cohomology, Klein quadric, Pfaffian symplectic form, Gottesman-Mochon unitary, quadratic shear, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.35/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202657zdgzxv1t948ss9.v1](https://n2t.net/ark:/77985/a1arr202657zdgzxv1t948ss9.v1)

## How to Cite

> Lluis Eriksson (2026). Exterior Syzygy Cohomology, Universal Vanishing, and the Klein-Quadric Threshold of the Third Level of the Clifford Hierarchy. AIRR.SCIENCE, ARR-2026-57ZDGZXV1T948SS9 (v1). https://airr.science/papers/ARR-2026-57ZDGZXV1T948SS9/

```bibtex
@article{arr_2026_57zdgzxv1t948ss9,
  author  = {Lluis Eriksson},
  title   = {{Exterior Syzygy Cohomology, Universal Vanishing, and the Klein-Quadric Threshold of the Third Level of the Clifford Hierarchy}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-57ZDGZXV1T948SS9 (v1)},
  url     = {https://airr.science/papers/ARR-2026-57ZDGZXV1T948SS9/},
}
```

## Abstract

We introduce a finite-field exterior-algebraic invariant, exterior syzygy cohomology H(W) = Z(W)/B(W), governing monomial third-level unitaries U = U_{mu_W} D in C_3(n) whose permutation part is a quadratic shear mu_W(u, v) = (u, v + q(u)) determined by an s-dimensional subspace W = span(Q_0,..., Q_{s-1}) subset Lambda^2(F_2^r) (r + s = n). This framework yields a uniform, coordinate-free structural theory explaining why the semi-Clifford threshold of the third level of the Clifford hierarchy sits at n_min(3) = min{n >= 1: C_3(n) \ SC(n) != empty} = 7, independently confirming the recent resolution of C_3(6) subset SC(6) by Wang and Zhang (arXiv:2610.06402, October 2026) and the n <= 5 classification of Anderson, Connelly, and Lovejoy-Johnson (arXiv:2507.14370), while establishing new all-r vanishing theorems and an exact geometric classification at n = 7. First, we prove a universal all-n Monomial Phase Quantization result: every diagonal factor D = diag(e^{i theta(x)}) with U_pi D in C_3(n) (pi(0) = 0, theta(0) = 0) is quantized to eighth roots of unity, theta(x) in (pi/4) Z (mod 2pi). Second, we give a self-contained CSS-Lagrangian factorization showing that any third-level permutation stabilized by a CSS Lagrangian subgroup factors as U_{phi_1} U_{mu_W} U_{phi_2} with Clifford permutations (zero Hadamards), preserving diagonality of D. Third, combining symplectic intertwining with exact Z/8Z finite-difference integration, we prove universal target-block vanishing (R_{vv} = 0 for all r, s) and uv-block rigidity (R_{uv} = 0 for all s <= 2 with arbitrary r >= 2, for (r, s) = (3, 3), and for all six GL(4,2) orbits at (r, s) = (4, 3)), reducing control-block phase data to an exterior syzygy cocycle whose symmetric coboundaries lift directly to n-dimensional Lagrangian Pauli subgroups L_M subset ker Phi_U. Fourth, we prove H(W) = 0 for all s = 1 (r >= 2), all s = 2 (r >= 2), and all r <= 3, yielding semi-Cliffordness for every shear-diagonal gate U_{mu_W} D in C_3(r+s) with r + s <= 6 as well as arbitrarily many qubits with s <= 2. At (r, s) = (4, 3), we prove a sharp Klein-quadric dichotomy across all 1,395 three-planes in Lambda^2(F_2^4): dim H(W) = 1 iff W is Lagrangian for the Pfaffian symplectic form (135 subspaces in three GL(4,2) orbits), and dim H(W) = 0 otherwise (1,260 subspaces in three orbits). All three Lagrangian orbits lift to explicit order-4 unitaries in C_3(7) \ SC(7) with dim ker Phi_U = 4 < 7 and U^dagger not in C_3(7), including a compact six-gate witness U_7^* explicitly CNOT-conjugate to the seven-gate Gottesman-Mochon unitary and a second CCCZ-free witness on the mixed orbit. All core exterior-algebraic theorems, abstract-group phase quantization, rank-6 isotropy of the five 6-qubit CSS subgroups, the full 1,395-subspace Klein-quadric dichotomy, and all four 128-state witness checks are machine-checked in a pure-Init Lean 4.36.0 library (97 public theorems, 40 audited headline theorems, 2,360 lines across five modules; zero Mathlib, zero sorry, zero Classical.choice, zero native_decide), paired with exact zero-float integer (AST=(0,0,0)) and 85-digit interval-arithmetic Python verifiers.

## Full Text

AIRR.SCIENCE · ARR-2026-57ZDGZXV1T948SS9 v1 [Quantum information] 16 Dec 2026

Exterior Syzygy Cohomology, Universal Vanishing,
and the Klein-Quadric Threshold of the Third Level of
the Clifford Hierarchy
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 2026

Abstract
We introduce a finite-field exterior-algebraic invariant, exterior syzygy cohomology H(W ) =
Z(W )/B(W ), governing monomial third-level unitaries U = UµW D ∈ C3 (n) whose permutation
part is a quadratic shear µW (u, v) = (u, v ⊕ q(u)) determined by an s-dimensional subspace
W = span(Q0 , . . . , Qs−1 ) ⊆ Λ2 (Fr2 ) (r + s = n). This framework yields a uniform, coordinatefree structural theory explaining why the semi-Clifford threshold of the third level of the
Clifford hierarchy sits at

nmin (3) := min n ≥ 1 : C3 (n) \ SC(n) ̸= ∅ = 7,
independently confirming the recent resolution of C3 (6) ⊆ SC(6) by Wang and Zhang
(arXiv:2610.06402, October 2026) and the n ≤ 5 classification of Anderson, Connelly, and
Lovejoy-Johnson (arXiv:2507.14370), while establishing new all-r vanishing theorems and an
exact geometric classification at n = 7.
First, we prove a universal all-n Monomial Phase Quantization result (Proposition 2.6):
every diagonal factor D = diag(eiθ(x) ) with Uπ D ∈ C3 (n) (π(0) = 0, θ(0) = 0) is quantized
to eighth roots of unity, θ(x) ∈ π4 Z (mod 2π), eliminating all continuous phase parameters.
Second, we give a self-contained CSS-Lagrangian factorization showing that any third-level
permutation stabilized by a CSS Lagrangian subgroup factors as Uϕ1 UµW Uϕ2 with Clifford
permutations Uϕ1 , Uϕ2 (zero Hadamards), preserving diagonality of D. Third, combining
symplectic intertwining with exact Z/8Z finite-difference integration, we prove universal target(v )
(v )
block vanishing (Rvvj = 0 for all r, s) and universal uv-block rigidity (Ruvj = 0 for all s ≤ 2
with arbitrary r ≥ 2, for (r, s) = (3, 3), and for all six GL(4, 2) orbits at (r, s) = (4, 3)),
reducing the control-block phase data (R0 , . . . , Rs−1 ) ∈ Λ2 (Fr2 )s to an exterior syzygy cocycle
Ps−1
r
j=0 (ιv Rj ) ∧ Qj = ιv F4 (∀v ∈ F2 ). Every symmetric coboundary (R0 , . . . , Rs−1 ) ∈ B(W ) lifts
directly to an n-dimensional Lagrangian Pauli subgroup LM ⊆ ker ΦU , certifying U ∈ SC(n)
whenever H(W ) = 0. Fourth, using a constructive weight-≤ 2 base-point lemma and Cartan’s
lemma over F2 , we prove that H(W ) = 0 for all s = 1 (r ≥ 2), all s = 2 (r ≥ 2), and all r ≤ 3,
which yields semi-Cliffordness for every shear-diagonal gate UµW D ∈ C3 (r + s) with r + s ≤ 6
as well as arbitrarily many qubits with s ≤ 2.
At the exact threshold (r, s) = (4, 3), we prove a sharp Klein-quadric dichotomy across
all 1,395 three-planes W ⊆ Λ2 (F42 ): dimF2 H(W ) = 1 if and only if W is Lagrangian for the
Pfaffian symplectic form ωPf (A, B) = A ∧ B (135 subspaces in three GL(4, 2) orbits), and
dimF2 H(W ) = 0 otherwise (1,260 subspaces in three orbits). All three Lagrangian orbits
lift to explicit order-4 unitaries in C3 (7) \ SC(7) with dim ker ΦU = 4 < 7 and U † ∈
/ C3 (7),
including a compact six-gate witness U7⋆ on the α-plane orbit explicitly CNOT-conjugate
to the seven-gate Gottesman-Mochon unitary, as well as a second CCCZ-free witness on
the mixed Lagrangian orbit. All core exterior-algebraic theorems, the abstract torsion core
of phase quantization, the linear-algebra steps of Rvv = 0 and coboundary-to-Lagrangian
isotropy, rank-6 pairwise isotropy of the five six-qubit CSS subgroups, the full 1,395-subspace
Klein-quadric dichotomy (isLag iff dim H = 1), and the 128-state signed-permutation witness

1


checks are machine-checked by a pure-Init Lean 4.36.0 library (97 public theorem declarations,
comprising 40 audited headline theorems and 57 helper lemmas, plus 2 private Boolean helpers;
zero Mathlib, zero sorry, zero Classical.choice, zero native decide), paired with exact
zero-float integer and 85-digit interval-arithmetic Python verifiers.

Contents
1 Introduction and Main Results

2

2 Preliminaries, CSS-Lagrangian Factorization, and Phase Quantization
2.1 Symplectic Representation and Semi-Clifford Characterization . . . . . . . . . . . .
2.2 Monomial Splitting and Self-Contained CSS-Lagrangian Shear Reduction . . . . .
2.3 Universal Phase Quantization (All n ≥ 1) . . . . . . . . . . . . . . . . . . . . . . .

5
5
5
8

3 Target-Block Rigidity and Exterior Syzygy Cohomology
9
3.1 Exterior Algebra and Divided-Power Identities over F2 . . . . . . . . . . . . . . . . 9
3.2 Symplectic Intertwining, Z/8Z Integration, and Cocycle Reduction . . . . . . . . . 10
4 Universal Vanishing of H(W ) and Proof of Theorem 1.1
4.1 Cartan’s Lemma, Rank-2 Forms, and Constructive Base-Point Lemma over F2 . .
4.2 Universal Vanishing of H(W ) . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .
4.3 Proof of Theorem 1.1 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . .

13
14
15
16

5 Sharpness at n = 7: Exact Klein-Quadric Dichotomy and Witnesses
17
5.1 Exact Klein-Quadric Dichotomy at (r, s) = (4, 3) . . . . . . . . . . . . . . . . . . . 17
5.2 Explicit Seven-Qubit Witnesses and Gottesman–Mochon Equivalence . . . . . . . . 19
6 Computational and Formal Verification Ledger

1

21

Introduction and Main Results

The Clifford hierarchy was introduced by Gottesman and Chuang [5] to classify unitary gates
amenable to fault-tolerant magic-state teleportation. For n ≥ 1 qubits, let Pn = {eiα P0 ⊗· · ·⊗Pn−1 :
α ∈ R, Pj ∈ {I, X, Y, Z}} be the n-qubit Pauli group with arbitrary global phases. The levels of
the Clifford hierarchy are defined recursively by

C1 (n) := Pn ,
Ck+1 (n) := U ∈ U(2n ) : U P U † ∈ Ck (n) for all P ∈ Pn
(k ≥ 1).
(1)
Thus C2 (n) is the n-qubit Clifford group, while C3 (n) contains canonical non-Clifford gates such as
T , CCZ, and the Toffoli gate (CCX). A unitary U ∈ U(2n ) is semi-Clifford, written U ∈ SC(n), if
U = CL DCR for CL , CR ∈ C2 (n) and a computational-basis diagonal unitary D; it is generalized
semi-Clifford, written U ∈ GSC(n), if U = CL Uπ DCR for a computational-basis permutation
Uπ ∈ Perm(2n ) and a diagonal unitary D.
Understanding which levels Ck (n) consist entirely of semi-Clifford (or generalized semi-Clifford)
gates has been a central structural problem since Zeng, Chen, and Chuang [9], who proved that
Ck (n) ⊆ SC(n) for all k ≥ 1 when n ∈ {1, 2}, that C3 (3) ⊆ SC(3), and that Ck (3) ̸⊆ SC(3) for all
k ≥ 4. Consequently, the minimum qubit threshold

nmin (k) := min n ≥ 1 : Ck (n) \ SC(n) ̸= ∅
equals 3 for every k ≥ 4, leaving k = 3 as the unique level of the hierarchy with a finite
threshold exceeding 3. Beigi and Shor [2] proved that every third-level unitary is generalized
semi-Clifford (C3 (n) ⊆ GSC(n) for all n ≥ 1) and reported a seven-qubit non-semi-Clifford thirdlevel gate constructed by Gottesman and Mochon, showing nmin (3) ≤ 7. Anderson, Connelly, and
2


Lovejoy-Johnson [1] subsequently proved that every four-qubit and every five-qubit gate in C3 is
semi-Clifford (C3 (4) ⊆ SC(4) and C3 (5) ⊆ SC(5), establishing nmin (3) ≥ 6). He, Robitaille, and
Tan [6] completely characterized permutation gates in C3 (n) via staircase Toffoli normal forms,
showing that all third-level permutations on n ≤ 6 qubits are semi-Clifford while constructing
an explicit seven-qubit non-semi-Clifford permutation gate R ∈ C3 (7) ∩ Perm(27 ) (obtained by
Hadamard-conjugating the Gottesman–Mochon gate into a pure computational-basis permutation;
see [6], arXiv:2410.11818, Lemma 5.2 and Theorem 5.4). Recently, de Silva and Lautsch [4]
refuted the generalized semi-Clifford conjecture by exhibiting a five-qubit gate V ∈ C5 (5) \ GSC(5)
(which does not affect C3 because C3 (n) ⊆ GSC(n) by [2]), and Wang and Zhang [8] (October 2026)
resolved the six-qubit semi-Clifford question, proving that Ck (n) ⊆ SC(n) if and only if k ≤ 2,
n ≤ 2, or (k = 3 and n ≤ 6).
The present work develops an independent, purely algebraic and exterior-cohomological theory
of monomial third-level gates U = UµW D ∈ C3 (n) that explains the exact mechanism behind the
nmin (3) = 7 threshold, extends within the shear-diagonal class UµW D to arbitrary qubit counts
with s ≤ 2 target qubits, and establishes an exact geometric classification at n = 7 on the Klein
quadric.
Theorem 1.1 (Structural Threshold and Independent Proof of nmin (3) = 7). Let n = r + s ≥ 1
and let W = span(Q0 , . . . , Qs−1 ) ⊆ Λ2 (Fr2 ) be an s-dimensional subspace of alternating binary
2-forms with associated quadratic shear µW (u, v) = (u, v ⊕ q(u)).
(a) (All-r semi-Cliffordness for s ≤ 2 and r ≤ 3.) For arbitrary r ≥ 0, if s ≤ 2 or r ≤ 3, then
every diagonal unitary D with UµW D ∈ C3 (r + s) satisfies UµW D ∈ SC(r + s).
(b) (Conditional derivation of nmin (3) = 7.) Combining the self-contained all-r theorem in
part (a) with Beigi–Shor Theorem 1.1 [2], the staircase normal form of He–Robitaille–
Tan [6] (arXiv:2410.11818, Theorem 4.2), our self-contained CSS-Lagrangian factorization
(Lemma 2.3), and the exhaustive 220 six-qubit staircase audit in Python yields C3 (n) ⊆ SC(n)
for all 1 ≤ n ≤ 6 (independently confirming [1, 8]), while C3 (7) \ SC(7) ̸= ∅ (originally
established by Gottesman–Mochon [2]) is classified geometrically across all three Lagrangian
orbits on the Klein quadric at (r, s) = (4, 3).
Our analysis rests on five structural results:
1. Monomial Phase Quantization (Proposition 2.6, all n ≥ 1). Extending diagonal-gate
phase quantization [3] to arbitrary monomials Uπ D ∈ C3 (n) (π(0) = 0, θ(0) = 0), every phase
θ(x) is quantized to eighth roots of unity, θ(x) ∈ π4 Z (mod 2π), eliminating all continuous
phase parameters.
2. Self-Contained CSS-Lagrangian Shear Factorization (Lemma 2.3 and Proposition 2.4). Any permutation Uπ ∈ C3 (n) ∩ Perm(2n ) stabilized by a CSS Lagrangian subgroup L = ⟨Z a : a ∈ V ⟩ ⊕ ⟨X b : b ∈ V ⊥ ⟩ factors as Uπ = Uϕ1 UµW Uϕ2 where Uϕ1 , Uϕ2 ∈
C2 (n) ∩ Perm(2n ) are Clifford permutations (pure CNOT+X circuits, zero Hadamards). Consequently, commuting Uϕ2 past D keeps D strictly diagonal. For n ≤ 6, combining He–Robitaille–
Tan’s staircase normal form with our Python audit of all 220 six-qubit staircases shows that all
614 mismatched staircases in C3 (6) are stabilized by five explicit CSS Lagrangians, supplying
the CSS hypothesis of Lemma 2.3 cleanly.
3. Target-Block Rigidity and Exterior Syzygy Cohomology H(W ) (Theorem 3.2). For

iπ
U = UµW D ∈ C3 (r +s) with D = diag(e 4 ϕ(x) ), the symplectic matrices S(U Xvj U † ) = R(vI j ) I0
(v )

(v )

(v )

(v )

satisfy Rvvj = 0 universally (all r, s) and (Ruuj )aa = (Ruvj )a,j universally. Moreover, Ruvj = 0
unconditionally for all s ≤ 2 (any r ≥ 2), for (r, s) = (3, 3), and for all six GL(4, 2) orbits at
(v )
(v )
(r, s) = (4, 3). Whenever Ruvj = 0, the control blocks Rj := Ruuj ∈ Λ2 (Fr2 ) form an exterior

3


syzygy cocycle
n
(R0 , . . . , Rs−1 ) ∈ Z(W ) := (R0 , . . . , Rs−1 ) ∈ Λ2 (Fr2 )s : ∃ F4 ∈ Λ4 (Fr2 ),
s−1
o
X
(ιv Rj ) ∧ Qj = ιv F4 ∀v ∈ Fr2 .

(2)

j=0

P
s−1
The symmetric coboundary subspace B(W ) := {( s−1
k=0 Mjk Qk )j=0 : M ∈ Syms (F2 )} has

[2]
dimension s+1
and lies inside Z(W ) via the divided-power and Leibniz identities ιv (Qj ) =
2
(ιv Qj ) ∧ Qj and ιv (Qj ∧ Qk ) = (ιv Qj ) ∧ Qk + (ιv Qk ) ∧ Qj . Every coboundary lifts directly
to an n-dimensional Lagrangian Pauli subgroup LM ⊆ ker ΦU , forcing U ∈ SC(n) whenever
H(W ) := Z(W )/B(W ) = 0.
4. Universal Cohomology Vanishing (Theorem 4.4). We prove by coordinate-free exterior
algebra over F2 that H(W ) = 0 in three universal regimes: (a) s = 1 for all r ≥ 2, (b) s = 2 for
all r ≥ 2 (via a constructive
weight-≤ 2 base-point lemma and Cartan’s lemma over F2 ), and

(c) r ≤ 3 for all s ≤ 2r . Every pair (r, s) with r + s ≤ 6 satisfies r ≤ 3 or s ≤ 2.
5. Sharp Klein-Quadric Dichotomy at (r, s) = (4, 3) and Explicit Seven-Qubit Witnesses
(Theorems 5.1 and 5.2). Across all 1,395 three-dimensional subspaces W ⊆ Λ2 (F42 ),
dimF2 H(W ) = 1 ⇐⇒ W is Lagrangian for ωPf (A, B) := A ∧ B
(135 Lagrangian, 1,260 non-Lagrangian),
and dimF2 H(W ) = 0 otherwise. The 135 Lagrangian three-planes split into three GL(4, 2) orbits
of sizes 15 (α-planes, F4 = 0 basis-independent), 15 (β-planes, F4 = vol4 basis-independent),
and 105 (mixed Lagrangians, where F4 ∈ {0, vol4 } depends on the choice of dual Lagrangian
[2]
basis because Q2 = vol4 ). All three Lagrangian orbits lift to explicit order-4 unitaries in
C3 (7) \ SC(7) with dim ker ΦU = 4 < 7 and U † ∈
/ C3 (7), including the compact six-gate witness
U7⋆ := TOF0,1→4 TOF0,2→5 TOF0,3→6 CCZ2,3,4 CCZ1,3,5 CCZ1,2,6
on the α-plane orbit, which is conjugated by C = CNOT4→1 CNOT5→2 CNOT6→3 identically
onto the seven-gate Gottesman–Mochon unitary GGM , as well as a second CCCZ-free witness
U7mixed,0 on the mixed Lagrangian orbit.
Verification Architecture and Scope Transparency. We draw a sharp distinction between
external inputs, analytic reductions proved in Sections 2–3, Python-certified finite enumerations,
and theorems machine-checked in Lean 4. The pure-Init Lean 4.36.0 library CliffordNMin7 (97
public theorem declarations, comprising 40 audited headline theorems and 57 helper lemmas, plus 2
private Boolean helpers; zero Mathlib, zero sorry, zero Classical.choice, zero native decide)
machine-checks: the abstract torsion-propagation core of Proposition 2.6 over an additive abelian
group (zero axioms), all universal all-r exterior algebra, divided-power/Leibniz identities, the
linear-algebra steps of Rvv = 0 and coboundary-to-Lagrangian isotropy, Cartan’s lemma (s = 1, 2),
rank-2 lemma, base-point lemma, universal uv-rigidity (s = 1, 2), universal cohomology vanishing
H(W ) = 0 (s = 1, s = 2, (3, 3)), full symmetric uv-rigidity at (3, 3) and on the six (4, 3)
orbit representatives, rank-6 pairwise isotropy of the five six-qubit CSS subgroups L0 , . . . , L4 ,
the complete 1,395 = 135 + 1,260 Klein-quadric dichotomy (verifying the exact equivalence
isLag == (dimH43 == 1) on every subspace), and direct 128-state signed-permutation witness
checks for U7⋆ , U7β , U7mixed , U7mixed,0 , and our bit-level encoding of GGM . Exhaustive staircase
membership/coverage (220 circuits, 6,640 in C3 (6), coverage [60, 392, 56, 56, 50]) and the GL(4, 2)
orbit-size decompositions (105 + 280 + 210 + 56 = 651 and 15 + 15 + 105 + 630 + 70 + 560 = 1,395)
are certified in our zero-float integer Python engine (AST = (0,0,0)), while the Hilbert-space
operator semantics, Beigi–Shor factorization, staircase reduction, and Z/8Z integration step of
Theorem 3.2(c) are established analytically on paper. Section 6 gives the complete audit ledger.
4


2

Preliminaries, CSS-Lagrangian Factorization, and Phase Quantization

2.1

Symplectic Representation and Semi-Clifford Characterization

Nn−1 ak
Nn−1 bk
b
For a, b ∈ Fn2 , write X a :=
k=0 Xk and Z :=
k=0 Zk . Every Pauli operator in Pn is
uniquely proportional to Pa,b := X a Z b with (a, b) ∈ F2n
2 , and two Paulis satisfy Pa,b Pa′ ,b′ =
′ ,b′ ))
ω((a,b),(a
(−1)
Pa′ ,b′ Pa,b where

ω (a, b), (a′ , b′ ) := a · b′ + b · a′ (mod 2)
2n
is the standard symplectic form on F2n
2 . A subspace L ⊆ F2 is isotropic if ω|L×L = 0, and
Lagrangian if it is isotropic of maximal dimension n. A Lagrangian subspace L ⊆ F2n
2 is CSS
⊥
n
if it splits as L = (V × {0}) ⊕ ({0} × V ) for some linear subspace V ⊆ F2 (equivalently, L is
generated by pure Z-strings Z a with a ∈ V and pure X-strings X b with b ∈ V ⊥ ).
Every Clifford gate C ∈ C2 (n) induces a unique symplectic matrix S(C) ∈ Sp(2n, F2 ) determined by CPw C † ∝ PS(C)w for all w ∈ F2n
2 , with ker S = Pn . For any third-level gate U ∈ C3 (n),
†
each conjugate U Pw U lies in C2 (n), yielding a well-defined map

ΦU (w) := S(U Pw U † ).

ΦU : F2n
2 −→ Sp(2n, F2 ),

Notice that ΦU (w) = I2n if and only if U Pw U † ∈ Pn . Because U Pw+w′ U † ∝ (U Pw U † )(U Pw′ U † )
and S is a group homomorphism, ΦU is a group homomorphism from the additive group (F2n
2 , +)
2n
into Sp(2n, F2 ); in particular, ker ΦU ⊆ F2 is an F2 -linear subspace.
Lemma 2.1 (Lagrangian Characterization of Semi-Clifford Unitaries). A unitary U ∈ C3 (n) is
semi-Clifford if and only if ker ΦU contains an n-dimensional Lagrangian subspace L ⊆ F2n
2 .
Proof. If U = CL DCR ∈ SC(n), let AZ := {0} × Fn2 be the n-dimensional Lagrangian subspace
corresponding to computational-basis Z-strings, and set L := S(CR )−1 AZ . For every w ∈ L,
†
CR P w CR
∝ Z b commutes with the diagonal unitary D, so U Pw U † ∝ CL Z b CL† ∈ Pn , giving
L ⊆ ker ΦU .
Conversely, suppose L ⊆ ker ΦU is Lagrangian. Since Sp(2n, F2 ) acts transitively on Lagrangian
subspaces (equivalently, C2 (n) acts transitively on maximal abelian subgroups of Pn /U(1)), there
exists CR ∈ C2 (n) with S(CR )L = AZ . Moreover, because U preserves commutation relations, the
†
image L′ := {w′ ∈ F2n
2 : U Pw U ∝ Pw′ , w ∈ L} is also Lagrangian, so there exists CL ∈ C2 (n)
†
with S(CL )−1 L′ = AZ . Setting V := CL† U CR
, we have V Zj V † = ±Z mj for j = 0, . . . , n − 1, where
n
the row vectors m0 , . . . , mn−1 ∈ F2 form an invertible matrix M ∈ GL(n, F2 ) (so mj = M T ej ).
−T
†
Letting UM |x⟩ = |M x⟩ (a CNOT Clifford permutation satisfying UM Z b UM
= Z M b , hence
−T
T
†
UM Z mj UM
= Z M M ej = Zj ) and replacing CL with CL UM −1 X s for an appropriate sign-flip
vector s ∈ Fn2 , the adjusted operator V ′ := X s UM V satisfies V ′ Zj (V ′ )† = Zj for all j, forcing V ′
to be diagonal in the computational basis. Hence U ∈ SC(n).

2.2

Monomial Splitting and Self-Contained CSS-Lagrangian Shear Reduction

By Theorem 1.1 of Beigi and Shor [2], every U ∈ C3 (n) lies in GSC(n), so U = CL Uπ DCR
for CL , CR ∈ C2 (n), a permutation matrix Uπ |x⟩ = |π(x)⟩ (π ∈ S2n ), and a diagonal unitary
D = diag(eiθ(x) ). Absorbing X π(0) and eiθ(0) into CL , we may normalize π(0) = 0 and θ(0) = 0.
Since both C3 (n) and SC(n) are invariant under left and right multiplication by C2 (n), U ∈ SC(n)
if and only if Uπ D ∈ SC(n).
Lemma 2.2 (Monomial Splitting in C2 (n) and C3 (n)). Let σ ∈ S2n and ∆ = diag(eiψ(y) ).
(a) If Uσ ∆ ∈ C2 (n), then Uσ ∈ C2 (n) (so σ is an invertible F2 -affine map on Fn2 ) and ∆ ∈ C2 (n).
5


(b) If Uπ D ∈ C3 (n), then Uπ ∈ C3 (n) ∩ Perm(2n ), and for every i ∈ {0, . . . , n − 1} the diagonal
e i := diag eifi (y) with fi (y) := θ(π −1 (y) ⊕ ei ) − θ(π −1 (y)) (mod 2π) belongs to C2 (n).
factor D
Proof. (a) Let C = Uσ ∆ ∈ C2 (n). For each j ∈ {0, . . . , n − 1}, since ∆ commutes with Zj , we have
CZj C † = Uσ Zj Uσ† ∈ Pn . Being diagonal with entries in {±1}, this Pauli must equal (−1)cj Z aj
for some cj ∈ F2 and aj ∈ Fn2 . Evaluating on |y⟩ gives (σ −1 (y))j = cj + aj · y (mod 2) for all
y ∈ Fn2 . Thus σ −1 (and hence σ) is an invertible F2 -affine transformation of Fn2 . Every invertible
F2 -affine permutation is a composition of CNOT and X gates, so Uσ ∈ C2 (n) and consequently
∆ = Uσ† C ∈ C2 (n).
(b) Let U = Uπ D ∈ C3 (n). For each i ∈ {0, . . . , n − 1}, U Zi U † = Uπ Zi Uπ† ∈ C2 (n) immediately.
For Xi , direct evaluation on |y⟩ gives
U Xi U † |y⟩ = Uπ DXi e−iθ(π

−1 (y))

|π −1 (y)⟩ = eifi (y) |σi (y)⟩,

where σi (y) := π(π −1 (y) ⊕ ei ) and fi (y) := θ(π −1 (y) ⊕ ei ) − θ(π −1 (y)) (mod 2π). Thus U Xi U † =
e i ∈ C2 (n). Since {Xi , Zi }n−1
e i ∈ C2 (n). Applying part (a) gives Uπ Xi Uπ† = Uσ ∈ C2 (n) and D
Uσi D
i
i=0
generate Pn up to phase, Uπ ∈ C3 (n).
Crucially, to reduce a product Uπ D ∈ C3 (n) to a shear-diagonal gate UµW D′ without destroying
diagonality of D, the right Clifford factor conjugating Uπ must be a Clifford permutation (no
Hadamards). The next self-contained lemma establishes that any third-level permutation stabilized
by a CSS Lagrangian subgroup automatically admits such a Clifford-permutation factorization.
Lemma 2.3 (Self-Contained CSS-Lagrangian Shear Factorization, All n ≥ 1). Let Uπ ∈ C3 (n) ∩
Perm(2n ) be a third-level permutation gate. If ker ΦUπ contains a CSS Lagrangian subspace
L = (V ⊥ × {0}) ⊕ ({0} × V ) with dim V = r0 and dim V ⊥ = s0 = n − r0 , then there exist Clifford
permutations Uϕ1 , Uϕ2 ∈ C2 (n) ∩ Perm(2n ) (invertible F2 -affine maps, requiring only CNOT and
X gates) and a pure quadratic shear µW (u, v) = (u, v ⊕ q(u)) determined by linearly independent
Q0 , . . . , Qs−1 ∈ Λ2 (Fr2 ) (r + s = n, s ≤ s0 ) such that
Uπ = Uϕ1 UµW Uϕ2 .
Proof. Choose M ∈ GL(n, F2 ) such that M −T V = span{e0 , . . . , er0 −1 }; then automatically
M V ⊥ = span{er0 , . . . , en−1 }. Let Uϕ2 be the CNOT Clifford permutation x 7→ M x. Because Uϕ2
−T
maps Z a 7→ Z M a and X b 7→ X M b , the adjusted permutation π ′ := π ◦ ϕ−1
2 satisfies Uπ ′ ∈ C3 (n)
and stabilizes the standard CSS Lagrangian L0 := span{Z0 , . . . , Zr0 −1 , Xr0 , . . . , Xn−1 }.
For each i ∈ {0, . . . , r0 − 1}, Uπ′ Zi Uπ†′ ∈ Pn is a diagonal {±1}-matrix, hence (−1)ci Z ai for
linearly independent a0 , . . . , ar0 −1 ∈ Fn2 and ci ∈ F2 . Evaluating on |y⟩ gives ((π ′ )−1 (y))i = ci +ai ·y
(mod 2). Completing {a0 , . . . , ar0 −1 } to a basis of Fn2 gives a left CNOT+X Clifford permutation
ψ1 such that π ′′ := ψ1 ◦ π ′ fixes the first r0 coordinates: writing x = (u, v) ∈ Fr20 × Fs20 , we have
π ′′ (u, v) = (u, g(u, v)).
Next, for each j ∈ {0, . . . , s0 − 1}, Uπ′′ Xr0 +j Uπ†′′ ∈ Pn is a permutation matrix with entries
in {0, 1}, so it cannot carry any Z-phase factors and must be a pure X-Pauli X (0,bj ) (its u-part
vanishes because π ′′ fixes u). Evaluating on |u, v⟩ yields g(u, v ⊕ ej ) = g(u, v) ⊕ bj for all (u, v),
where b0 , . . . , bs0 −1 ∈ Fs20 are linearly independent (by bijectivity of π ′′ ). Hence g(u, v) = Bv ⊕ f (u)
for B ∈ GL(s0 , F2 ) and f : Fr20 → Fs20 . Left-multiplying by the target-register CNOT permutation
B −1 yields π̃(u, v) = (u, v ⊕ f˜(u)) with Uπ̃ ∈ C3 (n).
For every control bit a ∈ {0, . . . , r0 − 1}, Uπ̃ Xa Uπ̃† ∈ C2 (n) ∩ Perm(2n ) maps |u, v⟩ 7→ |u ⊕
ea , v ⊕ f˜(u ⊕ ea ) ⊕ f˜(u)⟩. By Lemma 2.2(a), each finite difference f˜j (u ⊕ ea ) ⊕ f˜j (u) is affine
in u, forcing every component f˜j : Fr20 → F2 to be a Boolean polynomial of degree at most 2.
Absorbing its degree-≤ 1 terms into a left CNOT+X Clifford permutation leaves purely quadratic
forms q0 (u), . . . , qs0 −1 (u) corresponding to 2-forms in Λ2 (Fr20 ). Finally, if q0 , . . . , qs0 −1 are linearly
dependent over F2 , an invertible target-register CNOT permutation Ctgt eliminates redundant rows
6


into idle targets via UCtgt Uµ̃ UC−1
, which are relabeled as unused control coordinates (increasing
tgt
r0 to r and decreasing s0 to s = dim span(q0 , . . . , qs0 −1 ), with UC−1
absorbed into Uϕ1 and UCtgt
tgt
into Uϕ2 ).
We recall the staircase normal form of Q
He, Robitaille, and Tan [6]. A staircase Toffoli
permutation on n qubits is a product Uµ = n−1
k=2 Uk (ordered from k = n − 1 down to k = 2),
where each Uk is a product of Toffoli gates TOFa,b→k with target qubit k and control pairs
0 ≤ a < b <
 k. On
 n = 6 qubits, the number of possible control pairs across targets k = 2, 3, 4, 5
is 22 + 32 + 42 + 52 = 1 + 3 + 6 + 10 = 20, giving exactly 220 = 1,048,576 staircase circuits.
By Theorem 4.2 of [6] (numbering of arXiv:2410.11818; cf. the conference version TQC 2026 /
arXiv:2510.04993), every permutation gate Uπ ∈ C3 (n) ∩ Perm(2n ) factors as Uπ = Uψ1 Uµ Uψ2
with Clifford permutations Uψ1 , Uψ2 and a staircase Toffoli permutation Uµ ∈ C3 (n).
Proposition 2.4 (Shear-Diagonal Normal Form for n ≤ 6). For every n ≤ 6 and every U ∈
C3 (n), there exist Clifford gates CL , CR ∈ C2 (n), a partition n = r + s (r, s ≥ 0), a subspace
W = span(Q0 , . . . , Qs−1 ) ⊆ Λ2 (Fr2 ) of linearly independent alternating 2-forms with associated
′
quadratic shear µW (u, v) = (u, v ⊕ q(u)), and a diagonal unitary D′ = diag(eiθ (x) ) with θ′ (0) = 0,
such that
U = CL UµW D′ CR .
Proof. By Beigi and Shor [2] (Theorem 1.1) and Lemma 2.2(b), U = C1 Uπ DC2 with Uπ ∈
C3 (n) ∩ Perm(2n ). By Theorem 4.2 of [6] (arXiv:2410.11818), Uπ = Uψ1 Uµ Uψ2 for Clifford
permutations Uψ1 , Uψ2 and a staircase permutation Uµ ∈ C3 (n) (for n < 6, embed Uµ ⊗ I26−n into
6 qubits).
Exhaustive evaluation of all 220 = 1,048,576 six-qubit staircases in verify zero float.py
(confirming Lemma 5.3 of [6], arXiv:2410.11818) finds exactly 6,640 staircases in C3 (6): 6,026
are already mismatch-free (stabilized by a standard coordinate CSS Lagrangian) and all 614
remaining mismatched staircases are stabilized by one of five explicit CSS Lagrangian subgroups
L0 , . . . , L4 ⊆ F12
2 (each independently verified to have F2 -rank 6 and pairwise vanishing symplectic
inner product in Staircase6.lean as five 6qubit lagrangians verified):
L0 = ⟨Z0 , Z1 , Z2 Z3 , X2 X3 , X4 , X5 ⟩,

L1 = ⟨Z0 , Z1 , Z2 , Z3 Z4 , X3 X4 , X5 ⟩,

L2 = ⟨Z0 , Z1 , Z2 Z4 , Z3 , X2 X4 , X5 ⟩,

L3 = ⟨Z0 , Z1 , Z2 Z4 , Z3 Z4 , X2 X3 X4 , X5 ⟩,

L4 = ⟨Z0 , Z1 , Z2 Z3 , Z4 , X2 X3 , X5 ⟩.
We verify that this yields a CSS Lagrangian inside ker ΦUπ for every n ≤ 6:
(i) Restriction from 6 qubits to n ≤ 6 qubits: If Uµ ⊗ I26−n has a CSS Lagrangian L =
2(6−n)
(V ⊥ × {0}) ⊕ ({0} × V ) ⊆ ker ΦUµ ⊗I = ker ΦUµ × F2
, let A := L ∩ (F2n
2 × {0}). Because
L is CSS, A splits as (AX ×{0})⊕({0}×AZ ) with AX ⊥ AZ , and its symplectic complement
⊥
⊥
inside F2n
2 equals the first-factor projection p1 (L) = (AZ × {0}) ⊕ ({0} × AX ) ⊆ ker ΦUµ .
n
⊥
Choosing any subspace Vn ⊆ F2 with AZ ⊆ Vn ⊆ AX yields an n-qubit CSS Lagrangian
Ln := (Vn⊥ × {0}) ⊕ ({0} × Vn ) satisfying A ⊆ Ln ⊆ p1 (L) ⊆ ker ΦUµ . (Concretely, all 10
valid staircases on n ≤ 4 qubits are already mismatch-free, while for n = 5 every L0 , . . . , L4
isolates qubit 5 as the standalone generator X5 , so dropping X5 directly gives a 5-qubit
CSS Lagrangian.)
(ii) Transport across the right Clifford permutation Uψ2 : Since Uψ2 is an affine Clifford permutation |x⟩ 7→ |M x ⊕ c⟩, its symplectic matrix S(Uψ2 ) = diag(M, M −T ) maps pure X-strings
to pure X-strings and pure Z-strings to signed pure Z-strings. Hence Lπ := S(Uψ2 )−1 Ln ⊆
ker ΦUπ remains a CSS Lagrangian.
Applying Lemma 2.3 (cf. also Corollary 3.7 of [6], arXiv:2410.11818) to Uπ yields Uπ =
Uϕ1 UµW Uϕ2 with Clifford permutations Uϕ1 , Uϕ2 . Because Uϕ2 is a permutation, the conjugated
−1
unitary D′ := e−iθ(ϕ2 (0)) Uϕ2 DUϕ†2 remains diagonal with θ′ (0) = 0; absorbing Uϕ1 into C1 and
Uϕ2 into C2 gives U = CL UµW D′ CR .
7


2.3

Universal Phase Quantization (All n ≥ 1)

Diagonal gates in the Clifford hierarchy have been characterized systematically via phase polynomials and finite-difference degrees by Cui, Gottesman, and Krishna [3] and Hu, Liang, and
Calderbank [7]. We first record the exact normal form of diagonal Cliffords (k = 2) needed
for our Z/8Z integration, and then prove that every monomial third-level gate Uπ D ∈ C3 (n) is
automatically quantized to eighth roots of unity.
Lemma 2.5 (Diagonal Clifford Phase Structure). Let ∆ = diag(eif (y) ) (y ∈ Fn2 ) be a diagonal
unitary. Then ∆ ∈ C2 (n) if and only if h(y) := f (y) − f (0) (mod 2π) takes values in π2 Z (mod 2π)
and has the exact quadratic representation
n−1

πX
h(y) ≡
λa ya + π
2
a=0

X

Rab ya yb

(mod 2π),

(3)

0≤a<b<n

with λa ∈ Z/4Z and symmetric zero-diagonal Rab ∈ F2 (where ya ∈ {0, 1}). Its symplectic matrix
In 0
is S(∆) = R(∆)
In , where R(∆)aa = (λa mod 2) and R(∆)ab = Rab (a ̸= b).
Proof. Since ∆ commutes with all Za , ∆ ∈ C2 (n) iff ∆Xa ∆† ∈ Pn for every a ∈ {0, . . . , n − 1}.
(a)
Evaluating ∆Xa ∆† |y⟩ = ei(h(y⊕ea )−h(y)) |y ⊕ea ⟩, this operator is proportional to Xa Z r (r(a) ∈ Fn2 )
iff there exists a global phase γa ∈ R/2πZ such that
h(y ⊕ ea ) − h(y) ≡ γa + π

n−1
X

(a)

rb yb

(mod 2π)

(∀y ∈ Fn2 ).

(4)

b=0

Adding (4) evaluated at y = 0 and at y = ea gives


0 ≡ h(ea ) − h(0) + h(0) − h(ea ) ≡ 2γa + πra(a)

(mod 2π),
(a)

so 2γa ∈ πZ (mod 2π), hence γa = π2 λa for a unique λa ∈ Z/4Z with λa ≡ ra

(mod 2). Next, for
(a)

any distinct a, b, comparing h(ea ⊕eb )−h(0) = (h(ea ⊕eb )−h(eb ))+(h(eb )−h(0)) ≡ γa +πrb +γb
(b)
(a)
(b)
with (h(ea ⊕ eb ) − h(ea )) + (h(ea ) − h(0)) ≡ γb + πra + γa gives Rab := rb = ra ∈ F2 .
n
We now establish (3) by induction on the Hamming weight |y| of y ∈ F2 . For |y| = 0, h(0) = 0
trivially matches (3). For the inductive step, let y ∈ Fn2 have ya = 0 and suppose (3) holds at y.
Applying (4) gives
h(y ⊕ ea ) ≡ h(y) +

X
π
λa + π
Rab yb
2
b̸=a

≡

π
2

n−1
X

λc (y ⊕ ea )c + π

c=0

X

Rcd (y ⊕ ea )c (y ⊕ ea )d

(mod 2π),

0≤c<d<n

completing the induction. In particular, every value h(y) lies in π2 Z (mod 2π), and ∆Xa ∆† =
Q R(∆)ab
In 0 
iλa Xa b Zb
gives S(∆) = R(∆)
In . Conversely, any diagonal unitary
P∆ whose phase h(y)
π
has the form (3) satisfies h(y ⊕ ea ) − h(y) ≡ 2 λa + π(λa mod 2)ya + π b̸=a Rab yb (mod 2π)
Q R(∆)ab
(using 1 − 2ya ≡ 1 + 2ya (mod 4)), so ∆Xa ∆† = iλa Xa b Zb
∈ Pn for all a and hence
∆ ∈ C2 (n).
Proposition 2.6 (Monomial Phase Quantization, All n ≥ 1). Let π ∈ S2n be any bijection with
π(0) = 0, and let D = diag(eiθ(x) ) with θ(0) = 0. If Uπ D ∈ C3 (n), then
θ(x) ∈

π
Z (mod 2π)
4
8

for every x ∈ Fn2 .


e i = diag(eifi (y) ) lies
Proof. By Lemma 2.2(b), for every i ∈ {0, . . . , n − 1} the diagonal unitary D
in C2 (n), where fi (y) ≡ θ(π −1 (y) ⊕ ei ) − θ(π −1 (y)) (mod 2π). Let ci := fi (0) ≡ θ(ei ) − θ(0) = θ(ei )
(mod 2π) (using π(0) = 0 and θ(0) = 0), and set hi (y) := fi (y) − ci (mod 2π). By Lemma 2.5,
hi (y) ∈ π2 Z (mod 2π) for all y ∈ Fn2 .
Evaluating fi at yi := π(ei ) yields
fi (π(ei )) ≡ θ(ei ⊕ ei ) − θ(ei ) = −θ(ei ) = −ci

(mod 2π).

On the other hand, fi (π(ei )) ≡ ci + hi (π(ei )) (mod 2π). Equating the two expressions gives
2ci ≡ −hi (π(ei )) ∈

π
π
Z (mod 2π) =⇒ ci ∈ Z (mod 2π).
2
4

Hence every step difference θ(x ⊕ ei ) − θ(x) = fi (π(x)) = ci + hi (π(x)) lies in π4 Z (mod 2π) for
all x ∈ Fn2 and all i ∈ {0, . . . , n − 1}. Inducting on the Hamming weight |x| from θ(0) = 0 gives
θ(x) ∈ π4 Z (mod 2π) for all x ∈ Fn2 .
Remark 2.7. Proposition 2.6 extends the eighth-root quantization of diagonal C3 (n) gates [3] to
arbitrary monomials Uπ D ∈ C3 (n) for every bijection π (not only shears). Its abstract torsionpropagation core is formalized in PhaseQuantization.lean over an arbitrary additive abelian
group (G, +, 0) with zero axioms beyond Lean’s core logic.

3

Target-Block Rigidity and Exterior Syzygy Cohomology

Fix integers r, s ≥ 0 with n = r + s, and let Q0 , . . . , Qs−1 ∈ Λ2 (Fr2 ) be linearly independent
alternating bilinear 2-forms over F2 . We identify each Qj with
P both its symmetric zero-diagonal
matrix (Qj )ab ∈ F2 and its Boolean quadratic form qj (u) = 0≤a<b<r (Qj )ab ua ub ∈ F2 , satisfying
qj (u ⊕ w) ⊕ qj (u) ⊕ qj (w) = uT Qj w. We write µW (u, v) = (u, v ⊕ q(u)) for the associated involutive
shear on Fr2 × Fs2 , where W := span(Q0 , . . . , Qs−1 ) ⊆ Λ2 (Fr2 ).

3.1

Exterior Algebra and Divided-Power Identities over F2

Over F2 , an alternating k-form Ω ∈ Λk (Fr2 ) is a symmetric multilinear map (Fr2 )k → F2 vanishing
whenever any two arguments coincide. For v ∈ Fr2 , the interior contraction ιv : Λk (Fr2 ) → Λk−1 (Fr2 )
is (ιv Ω)(w1 , . . . , wk−1 ) := Ω(v, w1 , . . . , wk−1 ) and satisfies ιv ◦ ιv = 0 and ιu ◦ ιv = ιv ◦ ιu . For a
1-form α ∈ Λ1 (Fr2 ) and a 2-form Q ∈ Λ2 (Fr2 ), their wedge product (α ∧ Q) ∈ Λ3 (Fr2 ) is evaluated
on distinct basis vectors (a, b, c) by
(α ∧ Q)(a, b, c) = α(a)Qbc + α(b)Qac + α(c)Qab

(mod 2).

Crucially, in characteristic 2, the exterior square Q ∧ Q vanishes identically, whereas the divided
square Q[2] ∈ Λ4 (Fr2 ) (the Pfaffian on each 4-subset) is nonzero in general: on distinct basis indices
(a, b, c, d),
Q[2] (a, b, c, d) := Qab Qcd + Qac Qbd + Qad Qbc (mod 2).
(5)
Similarly, for P, Q ∈ Λ2 (Fr2 ), their exterior product P ∧ Q ∈ Λ4 (Fr2 ) is
(P ∧ Q)(a, b, c, d) = Pab Qcd + Pac Qbd + Pad Qbc + Pbc Qad + Pbd Qac + Pcd Qab

(mod 2).

Direct coordinate expansion (formalized for all r in ExteriorSyzygy.lean via the theorems
divPow2 iota eq wedge and wedge22 iota eq) yields two fundamental derivation identities for
every v ∈ Fr2 :

ιv Q[2] = (ιv Q) ∧ Q,
ιv (P ∧ Q) = (ιv P ) ∧ Q + (ιv Q) ∧ P.
(6)

9


Definition 3.1 (Exterior Syzygy Cohomology H(W )). Let W = span(Q0 , . . . , Qs−1 ) ⊆ Λ2 (Fr2 )
with basis Q0 , . . . , Qs−1 . Define the F2 -vector spaces of exterior syzygy cocycles Z(W ) and
symmetric coboundaries B(W ) inside Λ2 (Fr2 )s by
s−1
n
o
X
2 r s
4 r
Z(W ) := (R0 , . . . , Rs−1 ) ∈ Λ (F2 ) : ∃ F4 ∈ Λ (F2 ) s.t.
(ιv Rj ) ∧ Qj = ιv F4 ∀v ∈ Fr2 ,
j=0

B(W ) :=

s−1
nX

Mjk Qk

k=0

s−1
j=0

o
: M ∈ Syms (F2 ) .

Ps−1
[2]
By (6), every symmetric matrix M ∈ Syms (F2 ) gives a cocycle with F4 =
j=0 Mjj Qj +

P
s+1
(by linear independence of
0≤j<k<s Mjk (Qj ∧ Qk ), so B(W ) ⊆ Z(W ) and dimF2 B(W ) =
2
Q0 , . . . , Qs−1 ). The exterior syzygy cohomology of W is the quotient space
H(W ) := Z(W )/B(W ).
Note that H(W ) is an intrinsic GL(r, F2 )-invariant of the subspace W : changing the basis
of
W
by G ∈ GL(s, F2 ) transforms Q 7→ GQ and R 7→ G−T R, preserving both Z(W ) (since
P
−T M G−1 preserves symmetry).
j (ιv Rj ) ∧ Qj is invariant) and B(W ) (since M 7→ G

3.2

Symplectic Intertwining, Z/8Z Integration, and Cocycle Reduction
iπ

Let U = UµW D ∈ C3 (r + s) with D = diag(e 4 ϕ(u,v) ), where ϕ : Fr2 × Fs2 → Z/8Z (ϕ(0, 0) = 0)
exists by Proposition 2.6. Label the n = r + s qubits as control indices u0 , . . . , ur−1 and target
indices v0 , . . . , vs−1 . For each generator Xi , Lemma 2.2(b) gives U Xi U † = Uσi ∆i ∈ C2 (n) with
iπ
∆i = diag(e 4 fi (y) ) ∈ C2 (n), where
fi (y) ≡ ϕ(µW (y) ⊕ ei ) − ϕ(µW (y))

(mod 8).

(7)

Let R(i) := R(∆i ) ∈ Symn (F2 ) be the symmetric binary matrix from Lemma 2.5, partitioned into
(r, s) blocks as
!
(v )
(v )
Ruuj
Ruvj
(vj )
R
=
(0 ≤ j < s).
(v )
(v )
(Ruvj )T Rvvj
Theorem 3.2 (Target-Block Rigidity, Exterior Syzygy Cocycle, and Lagrangian Lifting). For
every U = UµW D ∈ C3 (r + s) as above:
(v )

(a) (Universal vv-block vanishing and uv-intertwining.) For every j ∈ {0, . . . , s − 1}, Rvvj = 0.
(v )
Moreover, defining linear 1-forms ℓj,k ∈ Λ1 (Fr2 ) by ℓj,k (eb ) := (Ruvj )b,k , we have the symmetry
(v )

ℓj,k = ℓk,j , the diagonal identity (Ruuj )aa = ℓj,j (ea ), and the exterior intertwining system
s−1
X

ℓj,k ∧ (ιv Qk ) = 0

(∀j ∈ {0, . . . , s − 1}, ∀v ∈ Fr2 ).

(8)

k=0

(b) (Universal uv-block rigidity for s ≤ 2, (3, 3), and (4, 3).) Equation (8) together with ℓj,k = ℓk,j
(v )

(v )

forces Ruvj = 0 (and hence (Ruuj )aa = 0) whenever s ≤ 2 (for any r ≥ 2), whenever
(r, s) = (3, 3), and for every three-plane at (r, s) = (4, 3).
(v )

(v )

(c) (Exterior syzygy cocycle.) Whenever Ruvj = 0 for all j, each control block Rj := Ruuj
belongs
to Λ2 (Fr2 ), and the tuple (R0 , . . . , Rs−1 ) lies in Z(W ): there exists F4 ∈ Λ4 (Fr2 ) such
Ps−1
that j=0 (ιv Rj ) ∧ Qj = ιv F4 for all v ∈ Fr2 .

10


(v )

(d) (Coboundary-to-Lagrangian
lifting.) If Ruvj = 0 for all j and (R0 , . . . , Rs−1 ) ∈ B(W ), i.e.
Ps−1
Rj = k=0 Mjk Qk for some M ∈ Syms (F2 ), then
n
LM := span Zua (0 ≤ a < r),

Xvj

s−1
Y

M

Zvk jk (0 ≤ j < s)

o

k=0

is an n-dimensional Lagrangian subspace contained in ker ΦU ; consequently U ∈ SC(r + s).
Proof. Part (a). For a target qubit vj , σvj (u, v) = µW (µW (u, v) ⊕ evj ) = (u, v) ⊕ evj , so
Uσvj = Xvj ∈ Pn has S(Uσvj ) = I2n and


In
0
†
S(U Xvj U ) = S(∆vj ) =
.
R(vj ) In
For a control qubit ua , writing w = v ⊕ q(u), we have


σua (u, v) = µW (u ⊕ ea , w) = u ⊕ ea , v ⊕ q(u) ⊕ q(u ⊕ ea ) = u ⊕ ea , v ⊕ La u ,

T 
where (La )k,b := (Qk )ab . Thus Uσua has linear part Aa = LIra I0s with A−T
= ATa = I0r LIa ,
a
s
giving


Aa
0
†
S(U Xua U ) = S(Uσua )S(∆ua ) =
.
ATa R(ua ) ATa
Since [Xua , Xvj ] = 0 and ΦU is a homomorphism, S(U Xua U † ) and S(U Xvj U † ) commute in
Sp(2n, F2 ). Equating their (2, 1)-blocks cancels ATa R(ua ) and yields ATa R(vj ) = R(vj ) Aa . Expanding
this in (r, s)-block form gives two equations for every a ∈ {0, . . . , r − 1}:
(v )

(v )

(v )

LTa Rvvj = 0,
Ruvj La = LTa (Ruvj )T .
(9)
Ps−1
P
(v )
(v )
Entry (b, l) of the first equation reads k=0 (Qk )ab (Rvvj )kl = 0 for all a, b, i.e. k (Rvvj )kl Qk = 0
(v )
in Λ2 (Fr2 ). Linear independence of Q0 , . . . , Qs−1 forces Rvvj = 0. The second equation states
P
P
(v )
that Ruvj La is symmetric, meaning k ℓj,k (eb )(Qk )ac + k ℓj,k (ec )(Qk )ab = 0 for all b, c, which
is precisely (8) for v = ea (and hence for all v ∈ Fr2 by linearity).
(v )
Next, expand fvj (u, v) (mod 8) via Lemma 2.5 using Rvvj = 0:
fvj (u, v) ≡ cj + 2

r−1
X

λ(j)
a ua + 4

a=0

s−1
X

γjk vk + 4

k=0

(j)

(j)

X (vj )
X
(Ruu )ab ua ub + 4
ℓj,k (ea )ua vk
a<b

(mod 8), (10)

a,k

(v )

where λa ∈ Z/4Z satisfies λa ≡ (Ruuj )aa (mod 2), and the linear vk -coefficients are even
(v )
multiples of 2 (hence 4γjk with γjk ∈ F2 ) because (Rvvj )kk = 0. Setting w = v ⊕ q(u) (so
vk = wk + qk (u) − 2wk qk (u) in Z/8Z, hence 4vk ≡ 4wk + 4qk (u) (mod 8)), equation (7) becomes
∆wj ϕ(u, w) := ϕ(u, w ⊕ ej ) − ϕ(u, w) ≡ gj (u) + 4

s−1
X

γjk wk + 4

k=0

X

ℓj,k (ea )ua wk

(mod 8), (11)

a,k

with
gj (u) := cj + 2

r−1
X

λ(j)
a ua + 4

a=0

s−1
X (vj )
X
X
(Ruu )ab ua ub + 4
γjk qk (u) + 4
ℓj,k (ea )ua qk (u)
a<b

k=0

(mod 8).

a,k

P
Comparing
P mixed differences ∆wk ∆wj ϕ = ∆wj ∆wk ϕ (mod 8) gives 4γjk + 4 a ℓj,k (ea )ua ≡
4γkj + 4 a ℓk,j (ea )ua (mod 8), whence γjk = γkj and ℓj,k = ℓk,j . Finally, since flipping wj twice
returns to w, we have ∆wj ϕ(u, w|wj =1 ) + ∆wj ϕ(u, w|wj =0 ) ≡ 0 (mod 8). Substituting (11) yields
2gj (u) + 4γjj + 4

r−1
X

ℓj,j (ea )ua ≡ 2cj + 4γjj + 4

a=0

r−1
X
a=0

11


λ(j)
a + ℓj,j (ea ) ua ≡ 0

(mod 8).


Reading off the constant and ua -coefficients gives the exact diagonal consistency relation
2cj + 4γjj ≡ 0

(hence cj ∈ 2Z/8Z)

(mod 8)

(v )

(Ruuj )aa ≡ λ(j)
a ≡ ℓj,j (ea )

and

(mod 2).
(12)

Part (b). We first prove uv-block rigidity universally for s = 1 and s = 2 (for every r ≥ 2,
without even invoking ℓj,k = ℓk,j ).
 Case s = 1: Let ℓ ∈ Λ1 (Fr2 ) satisfy ℓ ∧ (ιv Q0 ) = 0 for all v ∈ Fr2 , with Q0 ̸= 0. Choose a, b
such that (Q0 )ab = 1. Since (ιea Q0 )(b) = 1, Lemma 4.1(a) (Cartan’s lemma for s = 1) gives
ℓ(x) = ℓ(b)(Q0 )ax for all x; setting x = a gives ℓ(a) = ℓ(b)(Q0 )aa = 0. Applying Cartan’s lemma
again at v = eb (where (ιeb Q0 )(a) = 1) gives ℓ(x) = ℓ(a)(Q0 )bx = 0 for all x.
 Case s = 2: Fix j ∈ {0, 1} and write ℓ0 = ℓj,0 , ℓ1 = ℓj,1 , satisfying ℓ0 ∧ (ιv Q0 ) + ℓ1 ∧ (ιv Q1 ) = 0
for all v ∈ Fr2 . If ℓ0 , ℓ1 are linearly dependent, then either one vanishes (reducing to s = 1) or
ℓ0 = ℓ1 = ℓ, giving ℓ ∧ ιv (Q0 + Q1 ) = 0 for all v; since Q0 + Q1 ̸= 0, the s = 1 case forces
ℓ = 0. If instead ℓ0 , ℓ1 are linearly independent, then for every v ∈ Fr2 , Cartan’s lemma for s = 2
(Lemma 4.1(b)) applied with basis (ℓ0 , ℓ1 ) implies ιv Q0 , ιv Q1 ∈ span(ℓ0 , ℓ1 ). By Lemma 4.2
below, an alternating 2-form whose contractions all lie in span(ℓ0 , ℓ1 ) must be a scalar multiple
of ℓ0 ∧ ℓ1 . Thus Q0 , Q1 ∈ span(ℓ0 ∧ ℓ1 ), contradicting the linear independence of Q0 , Q1 .
 Case (r, s) = (3, 3): On the basis Q0 = e∗0 ∧ e∗1 , Q1 = e∗0 ∧ e∗2 , Q2 = e∗1 ∧ e∗2 of Λ2 (F32 ), for each
fixed j ∈ {0, 1, 2} direct evaluation of (8) at v = e0 , e1 , e2 forces (ℓj,0 , ℓj,1 , ℓj,2 ) = cj (e∗2 , e∗1 , e∗0 )
for some cj ∈ F2 . Imposing symmetry ℓj,k = ℓk,j yields c0 e∗1 = ℓ0,1 = ℓ1,0 = c1 e∗2 and
c0 e∗0 = ℓ0,2 = ℓ2,0 = c2 e∗2 ; since e∗0 , e∗1 , e∗2 are linearly independent, c0 = c1 = c2 = 0.
 Case (r, s) = (4, 3): System (8) together with symmetry ℓj,k = ℓk,j is equivariant under
T
GL(4, 2)
k G (G ∈ GL(4, 2)) and basis change
P × GL(3, 2): under a control change Qk 7→ G QP
Qk 7→ m Bkm Qm (B ∈ GL(3, 2)), transforming ℓj,k 7→ p,q (B −T )jp (B −T )kq GT ℓp,q preserves
both symmetry and (8). Hence it suffices to check the 24-variable linear system on one basis
per GL(4, 2) orbit representative of 3-planes in Λ2 (F42 ) (Table 2); all six have nullity 0, verified
in Staircase6.lean via uv block rigidity sym all 43 orbits.
(v )

(v )

(v )

Part (c). Assume Ruvj = 0 for all j. By (12), (Ruuj )aa = ℓj,j (ea ) = 0, so Rj := Ruuj ∈ Λ2 (Fr2 )
(j)
(j)
(j)
is alternating and 2λa ≡ 4βa (mod 8) for some βa ∈ F2 . Notice that in Z/8Z, the difference
∆wj (wj gj (u)) = (1 − 2wj )gj (u) ≡ gj (u) − 2cj wj ≡ gj (u) + 4γjj wj (mod 8) holds precisely because
2cj + 4γjj ≡ 0 (mod 8) from (12) and 2 · 4 ≡ 0 (mod 8). Hence integrating (11) over w ∈ Fs2
yields the exact global representation
ϕ(u, w) ≡ ϕ0 (u) +

s−1
X

r−1
s−1


X
X
X
wj cj + 4
βa(j) ua + 4
(Rj )ab ua ub + 4
γjk qk (u)
a=0

j=0

+4

X

γjk wj wk

a<b

k=0

(mod 8).

0≤j<k<s

For each control bit a ∈ {0, . . . , r − 1}, we compute fua (u, 0) = ϕ(u ⊕ ea , w) − ϕ(u, w) (mod 8)
with w = q(u) held fixed across the difference:
fua (u, 0) ≡ ∆ua ϕ0 (u) + 4
Write ϕ0 (u) ≡

P

S⊆[r] cS

s−1
X

s−1


X
qj (u) βa(j) + (ιea Rj )(u) +
γjk (ιea Qk )(u)
(mod 8).

j=0

k=0

Q

b∈S ub (mod 8) in the unique multilinear basis over Z/8Z. Then

∆ua ϕ0 (u) ≡

X

cS (1 − 2ua )

S∋a

Y
b∈S\{a}

12

ub

(mod 8).

(13)


Since the restriction u 7→ fua (u, 0) to the post-shear slice v = 0 (equivalently, w = q(u) in pre-shear
coordinates) is the restriction of a diagonal Clifford phase (Lemma 2.5), all its terms of degree ≥ 2
vanish modulo 4 and all its terms of degree ≥ 3 vanish modulo 8. Reducing (13) modulo 4 drops
the second sum completely, forcing cS ≡ 0 (mod 4) for every |S| ≥ 3. Consequently, for |S| = 3
we have −2cS ≡ 0 (mod 8), while for |S| = 4 writing cS = 4FeS (FeS ∈ F2 ) gives cS (1 − 2ua ) ≡ 4FeS
(mod 8). Hence the degree-3 part of ∆ua ϕ0 (u) modulo 8 is purely 4(ιea Fe4 )(u) for the alternating
4-form Fe4 ∈ Λ4 (Fr2 ) with entries Fe{a,b,c,d} , and every 4 · (Boolean polynomial) (mod 8) in (13)
depends solely on its F2 reduction.
Now extract the degree-3 multilinear part of (13) modulo 8 (equating coefficients of 4ub uc ud
for every triple b < c < d):
(ιea Fe4 )(b, c, d) +
+

s−1
X

s−1
X


(ιea Rj ) ∧ Qj (b, c, d) +
γjj (ιea Qj ) ∧ Qj (b, c, d)

j=0

j=0

X


γjk (ιea Qk ) ∧ Qj + (ιea Qj ) ∧ Qk (b, c, d) = 0.

0≤j<k<s

Using the derivation identities (6) and setting
F4 := Fe4 +

s−1
X
j=0

[2]

γjj Qj +

X

γjk (Qj ∧ Qk ) ∈ Λ4 (Fr2 ),

0≤j<k<s

P
r
we obtain s−1
j=0 (ιea Rj ) ∧ Qj = ιea F4 for all a ∈ {0, . . . , r − 1}, and hence for all v ∈ F2 by
F2 -linearity. Thus (R0 , . . . , Rs−1 ) ∈ Z(W ).
Part (d). For each control bit a, U Zua U † = Zua ∈ Pn , so Zua ∈ ker ΦU . For each target bit k,
U Zvk U † |u, v⟩ = UµW Zvk Uµ†W |u, v⟩ = (−1)vk ⊕qk (u) |u, v⟩,


I 0 
e k = Qk 0 .
so U Zvk U † = Zvk diag (−1)qk (u) has symplectic matrix S(U Zvk U † ) = Qen In with Q
0 0
k

I 0 
(v )
(v )
ej = Rj 0 . Since lowerMeanwhile, since Ruvj = 0 and Rvvj = 0, S(U Xvj U † ) = Renj In with R
0 0
P
triangular unipotent matrices multiply by adding their lower-left blocks, whenever Rj = k Mjk Qk
we obtain

s−1

Y Mjk  
In
0
P
ΦU Xvj
Zvk
= e
= I2n .
e
Rj + s−1
k=0 Mjk Qk In
k=0

Thus LM ⊆ ker ΦU . The r + s = n generators of LM are manifestly linearly independent over
F2 ; Zua commutes with all other generators because they act on disjoint registers; and for
any j, l ∈ {0, . . . , s − 1}, the symplectic inner product of the j-th and l-th target generators is
Mjl + Mlj = 0 (mod 2) precisely because M = M T . Hence LM is an n-dimensional Lagrangian
subspace in ker ΦU , so U ∈ SC(r + s) by Lemma 2.1.

4

Universal Vanishing of H(W ) and Proof of Theorem 1.1

We now prove that the exterior syzygy cohomology H(W ) vanishes identically in three universal
regimes covering every (r, s) with r + s ≤ 6 as well as arbitrary r ≥ 2 with s ≤ 2. Parts (a)
and (b) (and all supporting lemmas) are coordinate-free over F2 and formalized for arbitrary
r ∈ N in ExteriorSyzygy.lean, while the fixed-dimension case (r, s) = (3, 3) in Part (c) is a
direct 3-equation verification formalized as vanishing H r3 s3.

13


4.1

Cartan’s Lemma, Rank-2 Forms, and Constructive Base-Point Lemma over
F2

Lemma 4.1 (Cartan’s Lemma over F2 for s = 1, 2). Let r ≥ 1.
(a) If α, β ∈ Λ1 (Fr2 ) satisfy β ∧ α = 0 and α(p) = 1 for some p ∈ [r], then β = β(p) α.
(b) If α0 , α1 , β0 , β1 ∈ Λ1 (Fr2 ) satisfy β0 ∧α0 +β1 ∧α1 = 0 and (α0 ∧α1 )(p, q) = 1 for some p, q ∈ [r],
00 m01
then there exists a symmetric matrix m
m01 m11 ∈ Sym2 (F2 ) such that β0 = m00 α0 + m01 α1
and β1 = m01 α0 + m11 α1 .
Proof. (a) Evaluating 0 = (β ∧ α)(p, b) = β(p)α(b) + β(b)α(p) = β(p)α(b) + β(b) gives β(b) =
β(p)α(b).
α (p) α (q) 
(b) The 2 × 2 matrix A = α01 (p) α01 (q) has det A = (α0 ∧ α1 )(p, q) = 1 over F2 , so A−1 =
α1 (q) α0 (q) 
. For each b ∈ [r], evaluating the 2-form identity β0 ∧ α0 + β1 ∧ α1 = 0 on the three
α1 (p) α0 (p)
pairs (p, b), (q, b), and (p, q) gives:
α0 (p)β0 (b) + α1 (p)β1 (b) = β0 (p)α0 (b) + β1 (p)α1 (b),
α0 (q)β0 (b) + α1 (q)β1 (b) = β0 (q)α0 (b) + β1 (q)α1 (b),
β0 (p)α0 (q) + β0 (q)α0 (p) = β1 (p)α1 (q) + β1 (q)α1 (p).


β (p) β (p) 
The first two equations form the linear system AT ββ01 (b)
= β00 (q) β11 (q) αα01 (b)
. Multiplying on the
(b)
(b)

α (q) α (p)
left by (AT )−1 = α10 (q) α10 (p) yields β0 (b) = m00 α0 (b)+m01 α1 (b) and β1 (b) = m10 α0 (b)+m11 α1 (b),
where
m00 := β0 (p)α1 (q) + β0 (q)α1 (p),
m10 := β0 (p)α0 (q) + β0 (q)α0 (p),

m01 := β1 (p)α1 (q) + β1 (q)α1 (p),
m11 := β1 (p)α0 (q) + β1 (q)α0 (p).

The third equation states directly that m10 = m01 , proving M ∈ Sym2 (F2 ).
Lemma 4.2 (Rank-2 Alternating 2-Form Lemma). Let T ∈ Λ2 (Fr2 ) and let α0 , α1 ∈ Λ1 (Fr2 )
be linearly independent with (α0 ∧ α1 )(p, q) = 1. If ιea T ∈ span(α0 , α1 ) for every a ∈ [r], then
T = Tpq (α0 ∧ α1 ).
Proof. For each a ∈ [r], write ιea T = c0 (a)α0 + c1 (a)α1 , i.e. Tab = c0 (a)α0 (b) + c1 (a)α1 (b) for all
b ∈ [r]. Evaluating Tpp = 0, Tpq = Tqp , and Tqq = 0 gives the 2 × 2 systems
 


α0 (p) α1 (p)
c0 (p) c0 (q)
0 Tpq
=
.
α0 (q) α1 (q)
c1 (p) c1 (q)
Tpq 0
α (q) α (p) 
Multiplying on the left by (AT )−1 = α10 (q) α10 (p) yields (c0 (p), c1 (p)) = Tpq (α1 (p), α0 (p)) and
(c0 (q), c1 (q)) = Tpq (α1 (q), α0 (q)). Then for arbitrary a ∈ [r], symmetry Tap = Tpa and Taq = Tqa
gives


T c0 (a)
T α1 (a)
A
= Tpq A
.
c1 (a)
α0 (a)

Because AT is invertible, (c0 (a), c1 (a)) = Tpq (α1 (a), α0 (a)), and therefore Tab = Tpq (α0 (a)α1 (b) +
α0 (b)α1 (a)).
Lemma 4.3 (Constructive Weight-≤ 2 Base-Point Lemma for s = 2). Let Q0 , Q1 ∈ Λ2 (Fr2 ) be
linearly independent over F2 . Then there exists v0 ∈ Fr2 of Hamming weight 1 or 2 such that the
two 1-forms ιv0 Q0 and ιv0 Q1 are linearly independent.

14


Proof. Suppose for contradiction that (ιv Q0 ) ∧ (ιv Q1 ) = 0 for every v ∈ Fr2 of weight 1 or 2. Since
Q0 ̸= 0, pick a, b ∈ [r] with (Q0 )ab = 1. Let α := ιea Q0 and β := ιeb Q0 ; then α(a) = 0, α(b) = 1 and
β(a) = 1, β(b) = 0, so α, β are linearly independent. Applying the weight-1 hypothesis at v = ea
and v = eb gives ιea Q1 = ca α and ιeb Q1 = cb β for some ca , cb ∈ F2 . Symmetry (Q1 )ab = (Q1 )ba
gives ca = ca α(b) = (Q1 )ab = (Q1 )ba = cb β(a) = cb ; write c := ca = cb ∈ F2 , and replace Q1
e 1 := Q1 + cQ0 ̸= 0 (which preserves (ιv Q0 ) ∧ (ιv Q
e 1 ) = 0 for all v and satisfies ιea Q
e 1 = 0,
by Q
e 1 = 0).
ιe b Q
Now let x ∈ [r] be arbitrary and apply the weight-2 hypothesis at v = ea + ex and v = eb + ex .
e 1 = ιe Q
e 1 = 0, we get
Since ιea Q
b
e 1 ) = 0,
(α + ιex Q0 ) ∧ (ιex Q

e 1 ) = 0,
(β + ιex Q0 ) ∧ (ιex Q

e 1 ) = 0.
(ιex Q0 ) ∧ (ιex Q

e 1 ) = 0 and β ∧ (ιex Q
e 1 ) = 0. Since
Adding the third equation to the first two yields α ∧ (ιex Q
e
e
α and β are linearly independent, ιex Q1 = 0 for every x ∈ [r], so Q1 = 0, contradicting linear
independence of Q0 , Q1 .

4.2

Universal Vanishing of H(W )

Theorem 4.4 (Universal Cohomology Vanishing). Let W = span(Q0 , . . . , Qs−1 ) ⊆ Λ2 (Fr2 ) be an
s-dimensional subspace. Then H(W ) = 0 in each of the following three regimes:
(a) s = 1 and arbitrary r ≥ 2;
(b) s = 2 and arbitrary r ≥ 2;
(c) r ≤ 3 and arbitrary s ≤

r
2 .


Proof. We note the general contraction identity for any w ∈ Fr2 , α ∈ Λ1 (Fr2 ), and Q ∈ Λ2 (Fr2 ):
ιw (α ∧ Q) = α(w) Q + α ∧ (ιw Q).

(14)

In particular, sinceP(ιv R)(v) = R(v, v) = 0 for any alternating R ∈ Λ2 (Fr2 ) and ιv ◦ ιv = 0, applying
ιv to any cocycle s−1
j=0 (ιv Rj ) ∧ Qj = ιv F4 yields the Cartan shadow
s−1
X
(ιv Rj ) ∧ (ιv Qj ) = 0

(∀v ∈ Fr2 ).

(15)

j=0

(a) Case s = 1 (all r ≥ 2). Let Q0 ̸= 0 and (R0 ) ∈ Z(span(Q0 )). Pick a0 , b0 with (Q0 )a0 b0 = 1,
and set R′ := R0 + (R0 )a0 b0 Q0 , so Ra′ 0 b0 = 0 and (ιv R′ ) ∧ (ιv Q0 ) = 0 for all v ∈ Fr2 by (15). At
v = ea0 , Lemma 4.1(a) gives Ra′ 0 x = Ra′ 0 b0 (Q0 )a0 x = 0 for all x; similarly at v = eb0 , Rb′ 0 x = 0 for
all x. Now fix arbitrary x, y ∈ [r] and evaluate (ιv R′ ) ∧ (ιv Q0 ) = 0 at four vectors:
′
′
v = ex on (a0 , y) : Rxy
(Q0 )xa0 = 0,
v = ex on (b0 , y) : Rxy
(Q0 )xb0 = 0,


′
′
v = ea0 + ex on (b0 , y) : Rxy 1 + (Q0 )xb0 = 0, v = eb0 + ex on (a0 , y) : Rxy 1 + (Q0 )xa0 = 0.
′ = 0 for all x, y, so R = (R )
Adding the first and fourth equations yields Rxy
0
0 a0 b0 Q0 ∈ B(span(Q0 )).

(b) Case s = 2 (all r ≥ 2). Let (R0 , R1 ) ∈ Z(W ) with W = span(Q0 , Q1 ) and (ιv R0 ) ∧ Q0 +
(ιv R1 ) ∧ Q1 = ιv F4 (∀v). By Lemma 4.3, pick v0 ∈ Fr2 such that α0 := ιv0 Q0 and α1 := ιv0 Q1 are
linearly independent, with (α0 ∧ α1 )(p, q) = 1.
Step 1 (Subtract coboundary at v0 ). Applying
 Cartan’s lemma (Lemma 4.1(b)) to (15) at
00 m01
v = v0 gives a symmetric matrix M = m
m01 m11 ∈ Sym2 (F2 ) such that ιv0 R0 = m00 α0 + m01 α1
and ιv0 R1 = m01 α0 + m11 α1 . Define the adjusted cocycle
R0′ := R0 + m00 Q0 + m01 Q1 ,

R1′ := R1 + m01 Q0 + m11 Q1 ,

[2]

[2]

F4′ := F4 + m00 Q0 + m01 (Q0 ∧ Q1 ) + m11 Q1 .
15


By (6), (R0′ , R1′ ) satisfies (ιv R0′ ) ∧ Q0 + (ιv R1′ ) ∧ Q1 = ιv F4′ for all v ∈ Fr2 , and by construction
ιv0 R0′ = 0 and ιv0 R1′ = 0. Setting v = v0 therefore gives ιv0 F4′ = 0.
Step 2 (Cross-contraction with ιv0 ). Let w ∈ Fr2 be arbitrary and apply ιv0 to (ιw R0′ ) ∧ Q0 +
(ιw R1′ ) ∧ Q1 = ιw F4′ . On the right-hand side, ιv0 ιw F4′ = ιw ιv0 F4′ = 0. On the left-hand side,
(ιw Rj′ )(v0 ) = Rj′ (w, v0 ) = (ιv0 Rj′ )(w) = 0 for j = 0, 1, so (14) reduces the equation cleanly to
(ιw R0′ ) ∧ α0 + (ιw R1′ ) ∧ α1 = 0

(∀w ∈ Fr2 ).

Applying Cartan’s lemma (Lemma 4.1(b)) at w = ea shows ιea R0′ , ιea R1′ ∈ span(α0 , α1 ) for every
a ∈ [r]. By Lemma 4.2, there exist scalars c0 , c1 ∈ F2 such that
R0′ = c0 (α0 ∧ α1 ),

R1′ = c1 (α0 ∧ α1 ).

Step 3 (Elimination of (c0 , c1 ) via Part (a)). Observe that αj (v0 ) = Qj (v0 , v0 ) = 0 for
j = 0, 1, so ιv0 (α0 ∧ α1 ) = 0. Suppose (c0 , c1 ) ̸= (0, 0) and set Q⋆ := c0 Q0 + c1 Q1 ̸= 0 (by linear
independence of Q0 , Q1 ). Then the adjusted cocycle equation reads

ιv (α0 ∧ α1 ) ∧ Q⋆ = ιv F4′
(∀v ∈ Fr2 ).
By Part (a) (applied to Q⋆ ), we must have α0 ∧α1 = kQ⋆ for some k ∈ F2 . Since (α0 ∧α1 )(p, q) = 1,
k = 0 is impossible, so k = 1 and Q⋆ = α0 ∧ α1 . Applying ιv0 to both sides yields
c0 α0 + c1 α1 = ιv0 Q⋆ = ιv0 (α0 ∧ α1 ) = 0,
contradicting the linear independence of α0 , α1 . Hence c0 = c1 = 0, so R0′ = R1′ = 0 and
(R0 , R1 ) ∈ B(W ).

(c) Case r ≤ 3 (all s ≤ 2r ). When r ≤ 2, dim Λ2 (Fr2 ) ≤ 1, so s ≤ 1 (trivial for s = 0 and covered
by Part (a) for s = 1). When r = 3, dim Λ2 (F32 ) = 3, so s ≤ 2 is covered by Parts (a)–(b), leaving
only the unique maximal case (r, s) = (3, 3) with basis Q0 = e∗0 ∧ e∗1 , Q1 = e∗0 ∧ e∗2 , P
Q2 = e∗1 ∧ e∗2 .
4
3
2
3
Here Λ (F2 ) = 0 so F4 = 0, and every RjP∈ Λ (F2 ) expands uniquely as Rj = 2k=0 Mjk Qk .
Evaluating the single degree-3 coordinate 2j=0 ((ιea Rj ) ∧ Qj )(0, 1, 2) = 0 at a = 0, 1, 2 directly
gives the three equations
M01 + M10 = 0,

M02 + M20 = 0,

M12 + M21 = 0,

which hold if and only if M ∈ Sym3 (F2 ), i.e. (R0 , R1 , R2 ) ∈ B(W ).

4.3

Proof of Theorem 1.1

Proof of Theorem 1.1. (a) Suppose U = UµW D ∈ C3 (r + s) with s ≤ 2 or r ≤ 3. If s = 0, then
UµW = I and U = D ∈ SC(r) trivially. Otherwise s ≥ 1 and r ≥ 2 (since Λ2 (Fr2 ) = 0 for r ≤ 1).
Multiplying D by a global phase if necessary, we may assume θ(0) = 0 (and µW (0, 0) = (0, 0)
holds automatically), so Proposition 2.6 quantizes D to π4 Z (mod 2π). By Theorem 3.2(a)–(c),
(v )

(v )

every (r, s) with s ≤ 2 or r ≤ 3 satisfies Rvvj = 0 and Ruvj = 0, so (R0 , . . . , Rs−1 ) ∈ Z(W ). By
Theorem 4.4, H(W ) = 0, so (R0 , . . . , Rs−1 ) ∈ B(W ). By Theorem 3.2(d), UµW D ∈ SC(r + s).
(b) Let n ≤ 6 and U ∈ C3 (n). By Proposition 2.4, U = CL UµW D′ CR for some r, s ≥ 0 with
r +s = n ≤ 6. Because r +s ≤ 6 implies r ≤ 3 or s ≤ 2 (if r ≥ 4 and s ≥ 3, then r +s ≥ 7), part (a)
yields UµW D′ ∈ SC(n), hence U ∈ SC(n). Together with the explicit seven-qubit witnesses in
Theorem 5.2, this gives nmin (3) = 7.
As an independent computational cross-check of the n = 5 and n = 6 shear regimes, Table 1
summarizes the exact Z/8Z Smith-normal-form kernel audit over all ten non-trivial GL(r, 2)-orbits
of subspaces W ⊆ Λ2 (Fr2 ) for r + s ∈ {5, 6} (including all four GL(4, 2) orbits of 2-planes in Λ2 (F42 ),
with exact sizes 105 + 280 + 210 + 56 = 651). On every orbit, the exact Z/8Z solution space of
UµW D ∈ C3 (n) produces zero block
violations, zero forms outside W , zero nonsymmetric matrices

M , and dimF2 im(R(v) ) = s+1
=
dim
B(W ).
2
16


Table 1: Independent exact Z/8Z Smith-normal-form audit over all ten non-trivial shear orbits at
n = 5 and n = 6 (including all four GL(4, 2) orbits of 2-planes in Λ2 (F42 ), totaling 105 + 280 + 210 +
56 = 651 subspaces). In every case, block violations
= 0, outside-W forms = 0, nonsymmetric

M = 0, dim H(W ) = 0, and dim im(R(v) ) = s+1
.
2

5

Orbit representative W

n

(r, s)

Size

dim B

dim im(R(v) )

dim H

Viol.

[01] (idle control qubits 2, 3)
[01 + 23] (rank-4 single form)
[01, 02]

5
5
5

(4, 1)
(4, 1)
(3, 2)

35
28
7

1
1
3

1
1
3

0
0
0

0
0
0

[01] (r = 5 rank-2)
[01 + 23] (r = 5 rank-4)
[01, 02, 12]
[01, 02] (all rank-2 pencil)
[01, 23] (hyperbolic secant, ranks 2, 2, 4)
[01, 03 + 12] (tangent line, ranks 2, 4, 4)
[03 + 12, 02 + 03 + 13] (all rank-4)

6
6
6
6
6
6
6

(5, 1)
(5, 1)
(3, 3)
(4, 2)
(4, 2)
(4, 2)
(4, 2)

155
868
1
105
280
210
56

1
1
6
3
3
3
3

1
1
6
3
3
3
3

0
0
0
0
0
0
0

0
0
0
0
0
0
0

Sharpness at n = 7: Exact Klein-Quadric Dichotomy and Witnesses

The arithmetic boundary r + s ≤ 6 =⇒ r ≤ 3 or s ≤ 2 fails for the very first time at n = 7 with
(r, s) = (4, 3). At this exact threshold, the exterior syzygy cohomology H(W ) becomes nontrivial
and obeys a sharp geometric dichotomy on the Klein quadric in P(Λ2 (F42 )) ∼
= P5 (F2 ).

5.1

Exact Klein-Quadric Dichotomy at (r, s) = (4, 3)

Identify Λ4 (F42 ) ∼
= F2 via the unique volume form vol4 = e∗0 ∧ e∗1 ∧ e∗2 ∧ e∗3 . The exterior product
ωPf (A, B) := (A ∧ B)(0, 1, 2, 3) ∈ F2
is a nondegenerate alternating bilinear form on the six-dimensional space Λ2 (F42 ) (in the pair basis
(01, 02, 03, 12, 13, 23), it pairs 01 ↔ 23, 02 ↔ 13, and 03 ↔ 12). A three-dimensional subspace
W ⊆ Λ2 (F42 ) is Lagrangian for ωPf if A ∧ B = 0 for all A, B ∈ W .
Theorem
5.1 (Exact Klein-Quadric Dichotomy at (r, s) = (4, 3)). Let W ⊆ Λ2 (F42 ) be any of the
6
3 2 = 1,395 three-dimensional subspaces. Then
(
1
dimF2 H(W ) =
0

if W is Lagrangian for ωPf (135 subspaces in 3 orbits),
if W is not Lagrangian for ωPf (1,260 subspaces in 3 orbits).

Furthermore, for any Lagrangian three-plane W = span(Q0 , Q1 , Q2 ), let W ∨ = span(P0 , P1 , P2 ) ⊆
Λ2 (F42 ) be any complementary Lagrangian three-plane with dual basis Pi ∧ Qj = δij vol4 . Then
(P0 , P1 , P2 ) ∈ Z(W ) \ B(W ) represents the unique nontrivial cohomology class in H(W ), satisfying
2
X
(ιv Pj ) ∧ Qj = ιv F4

(∀v ∈ F42 ),

(16)

j=0

where F4 ∈ {0, vol4 } behaves across the three Lagrangian orbits as follows:
(i) On Orbit #0 (α-planes, all Qj of rank 2): F4 = 0 independently of the choice of dual
Lagrangian basis W ∨ .
(ii) On Orbit #1 (β-planes, all Qj of rank 2): F4 = vol4 independently of the choice of dual
Lagrangian basis W ∨ .
17


Table 2: Complete GL(4, 2) orbit classification of all 1,395 three-planes W ⊆ Λ2 (F42 ) at the sharp
threshold (r, s) = (4, 3). Every orbit has full symmetric uv-block nullity 0.
Orbit Representative W = span(Q0 , Q1 , Q2 ) Size Lag. dim H
#0
#1
#2

[01, 02, 03] (α-plane, rank 2)
[01, 02, 12] (β-plane, rank 2)
[01, 02, 03 + 12] (mixed Lag.)

15
15
105

Yes
Yes
Yes

1
1
1

#3
#4
#5

[01, 02, 13]
[01, 03 + 12, 02 + 03 + 13]
[01, 03 + 12, 23]

630
70
560

No
No
No

0
0
0

Dual P

F4

[23, 13, 12]
0 (inv.)
[23, 13, 03]
vol4 (inv.)
[23, 13, 03] / [23, 13, 12] vol4 / 0 (dep.)
none
none
none

n/a
n/a
n/a

[2]

(iii) On Orbit #2 (mixed Lagrangians, containing rank-4 forms with QP
j = vol4 ): F4 ∈ {0, vol4 }
∨
depends on the choice of dual Lagrangian W . Shifting Pj 7→ Pj + k Sjk Qk (S ∈ Sym3 (F2 ))
P
[2]
shifts F4 by j Sjj Qj ; for Q = (01, 02, 03 + 12), the dual basis P = (23, 13, 03) gives
F4 = vol4 whereas P ′ = (23, 13, 12) gives F4 = 0.
Proof. Under the natural action of GL(4, 2) ∼
= A8 on Λ2 (F42 ), the 1,395 three-planes partition
into exactly six orbits (Table 2), three Lagrangian (sizes 15, 15, 105, totaling 135) and three nonLagrangian (sizes 630, 70, 560, totaling 1,260). Because both ωPf -isotropy and dimF2 H(W ) are
GL(4, 2)-invariant, evaluating the 16 × 19 binary cocycle system (2) on the six orbit representatives
proves the dichotomy across all 1,395 subspaces. KleinQuadric7.lean directly verifies all 1,395
three-planes in RREF without appealing to orbit transitivity: on every subspace, auditR0Slice
tests the exact Boolean predicate if isLag then (dh == 1) else (dh == 0) (where isLag
tests ωPf (ri , rj ) = 0 and dh = dimH43 r0 r1 r2), and the theorems klein chunk A1 ok through
klein 1395 nonlagrangian count confirm that this predicate holds on all 1,395 subspaces
with exact counts 135 Lagrangian and 1,260 non-Lagrangian. (Note that the upper bounds
dimF2 H(W ) ≤ 1 on Lagrangian subspaces and dimF2 H(W ) = 0 on non-Lagrangian subspaces are
established by this exact F2 rank computation across all 1,395 subspaces, while the nontriviality
dimF2 H(W ) ≥ 1 and the F4 basis-shift law on Lagrangian subspaces are proved analytically
below.)
For any Lagrangian W = span(Q0 , Q1 , Q2 ) and any dual Lagrangian basis (P0 , P1 , P2 ) with
Pi ∧Qj = δij vol4 , the tuple (P0 , P1 , P2 ) cannot lie in B(W ) because P0 ∈
/ W (as P0 ∧Q0 = vol4 ̸= 0,
whereas W is isotropic). Two dual Lagrangian bases (Pj ) and (Pj′ ) for the same basis (Qj ) satisfy
P
Pj′ − Pj ∈ W ⊥ = W and Pi′ ∧ Pj′ = 0, which holds iff Pj′ = Pj + k Sjk Qk for a symmetric matrix
P
[2]
S ∈ Sym3 (F2 ). By (6) and Qj ∧ Qk = 0 (since W is Lagrangian), this shifts F4 by 2j=0 Sjj Qj .
[2]

On Orbits #0 and #1 every Qj has rank 2, so Qj = 0 and F4 is completely independent of W ∨ .
[2]

On Orbit #2, Q2 = 03 + 12 has rank 4, so Q2 = vol4 and toggling S22 ∈ F2 flips F4 between 0
and vol4 . Direct evaluation of (16) on v = e0 , e1 , e2 , e3 confirms:
P
 Orbit #0 (α-plane): Q = (01, 02, 03), P = (23, 13, 12) yields j (ιv Pj ) ∧ Qj = 0 for all v
(F4 = 0).
P
 Orbit #1 (β-plane): Q = (01, 02, 12), P = (23, 13, 03) yields j (ιv Pj ) ∧ Qj = ιv (vol4 ) for all v
(F4 = vol4 ).
 Orbit #2 (mixed Lagrangian): Q = (01, 02, 03 + 12) yields F4 = vol4 for P = (23, 13, 03) and
F4 = 0 for P ′ = (23, 13, 12) = P + (0, 0, Q2 ).

Since dimF2 H(W ) = 1, every dual Lagrangian basis (P0 , P1 , P2 ) generates H(W ).

18


5.2

Explicit Seven-Qubit Witnesses and Gottesman–Mochon Equivalence

Every nontrivial cohomology representative (P0 , P1 , P2 ) ∈ Z(W ) \ B(W ) with associated 4-form
F4 ∈ {0, vol4 } lifts directly to a real signed-permutation diagonal factor


P2
DP,F4 := diag (−1)F4 (u)+ j=0 vj pj (u) ,
where pj (u) is the quadratic form of Pj and F4 (u) = ϵ u0 u1 u2 u3 (ϵ ∈ {0, 1}). Notice that DP,F4 is
a product of CCZ gates (plus a single CCCZ0,1,2,3 gate when ϵ = 1). Both UµW and DP,F4 are
individually semi-Clifford, yet their product fails to be semi-Clifford.
Theorem 5.2 (Seven-Qubit Witnesses Across All Lagrangian Orbits and Gottesman–Mochon
Equivalence). For each of the three Lagrangian orbits in Table 2 and any dual Lagrangian representative (P0 , P1 , P2 ) with its associated F4 ∈ {0, vol4 } from Theorem 5.1, let U := UµW DP,F4 ∈ U(27 ).
Then:
(a) U is a real signed permutation of exact order 4 belonging to C3 (7), while U † ∈
/ C3 (7).
(b) Its symplectic kernel is exactly ker ΦU = span{Z0 , Z1 , Z2 , Z3 }, of dimension 4 < 7. By
Lemma 2.1, U ∈
/ SC(7).
(c) On the α-plane orbit (Orbit #0, F4 = 0), U7⋆ := U#0 is the compact six-gate circuit
U7⋆ = TOF0,1→4 TOF0,2→5 TOF0,3→6 CCZ2,3,4 CCZ1,3,5 CCZ1,2,6 .

(17)

Conjugating U7⋆ by the three-CNOT Clifford C := CNOT4→1 CNOT5→2 CNOT6→3 recovers
the seven-gate Gottesman–Mochon unitary (Beigi and Shor [2], Section 1.1, written as an
operator product with the four CCZ gates on triples {2, 3, 4}, {1, 3, 5}, {1, 2, 6}, {4, 5, 6} acting
first on |x⟩, followed on the left by three controlled-swap gates on control 0 exchanging pairs
(1, 4), (2, 5), (3, 6)) identically on all 128 basis states:
CU7⋆ C = CSWAP0; 1,4 CSWAP0; 2,5 CSWAP0; 3,6 CCZ2,3,4 CCZ1,3,5 CCZ1,2,6 CCZ4,5,6 = GGM .
(18)
Moreover, on Orbit #2 with P ′ = (23, 13, 12) (F4 = 0), U7mixed,0 provides a second CCCZ-free
witness in C3 (7) \ SC(7) with seven Toffoli/CCZ gates.
† = D
2
Proof. Part (a). Both UµW and DP,F4 are real involutions, so
P,F4 UµW , and U =
PU
2
UµW DP,F4 UµW DP,F4 is diagonal with Boolean phase ψ2 (u) =
j=0 qj (u)pj (u) (mod 2). For
any dual Lagrangian basis (P0 , P1 , P2 ) satisfying Pj ∧ Qj = vol4 , the coefficient of the quartic
monomial u0 u1 u2 u3 in the Boolean product qj (u)pj (u) is precisely the sum over complementary
pairs (Qj )ab (Pj )cd = (Qj ∧ Pj )(0, 1, 2, 3) = ωPf (Qj , Pj ) = 1 (mod 2). Summing over j = 0, 1, 2
therefore gives a universal quartic coefficient 3 ≡ 1 (mod 2) in ψ2 (u) across all 135 Lagrangian
three-planes and every choice of dual basis W ∨ . (Concretely, on the four representatives of Table 2:
U7⋆2 = CCCZ0,1,2,3 on Orbit #0; U7β2 = CCCZ0,1,2,3 on Orbit #1; U7mixed 2 = CZ0,3 CCCZ0,1,2,3
and (U7mixed,0 )2 = CZ1,2 CCCZ0,1,2,3 on Orbit #2.)
Consequently U 2 ̸= I while U 4 = (U 2 )2 = I (exact order 4). Moreover,
U† = U ·

∆
ψ
(u)
2
†
†
†
u
2
U , so conjugating X0 by U gives U X0 U = (U X0 U ) diag (−1) 0
. Because ψ2 (u)
has quartic term u0 u1 u2 u3 , its difference ∆u0 ψ2 (u) contains the cubic monomial u1 u2 u3 , so
∆ := diag((−1)∆u0 ψ2 (u) ) ∈
/ C2 (7) by Lemma 2.5. Since U X0 U † ∈ C2 (7) and C2 (7) is a group,
†
U X0 U ∈ C2 (7) would force ∆ = (U X0 U † )† (U † X0 U ) ∈ C2 (7), a contradiction; hence U † ∈
/
†
†
q
(u)
j
C3 (7). Membership U ∈ C3 (7) holds because U Zua U = Zua , U Zvj U = Zvj (−1)
∈ C2 (7),
U Xvj U † = Xvj (−1)pj (u) ∈ C2 (7), and for every control bit ua , the degree-3 part of fua (u, v) is
P
ιea F4 + 2j=0 (ιea Pj ) ∧ Qj = 0 by (16), leaving a purely quadratic phase and affine permutation
(hence in C2 (7)).

19


Part (b). First, U Za U † = Za ∈ Pn for a ∈ {0, 1, 2, 3}, so V0 := span{Z0 , Z1 , Z2 , Z3 } ⊆ ker ΦU .
To prove equality, let g = X x Xvy Zvz be any Pauli generator outside V0 with (x, y, z) ∈ F42 × F32 × F32
not all zero, and suppose ΦU (g) = I14 .
For the six target generators B = {X4 , X5 , X6 , Z4 , Z5 , Z6 }, we have


I7 0
I7 0
,
ΦU (X4+j ) = e
,
ΦU (Z4+j ) = e
Pj I7
Qj I 7
e j are supported solely in the 4 × 4 control block (hence ΦU (Xvy Zvz ) fixes every vector
where Pej , Q
in V1 = span{Z0 , . . . , Z3 , X4 , . . . , X6 , Z4 , . . . , Z6 } and acts as the identity modulo V0 ). Therefore
ΦU (g) = ΦU (X x ) ΦU (Xvy Zvz ) = I14 implies ΦU (X x ) ≡ I14 (mod V0 ).
We compute U X x U † directly on |u, v⟩ for arbitrary x ∈ F42 :
U X x U † |u, v⟩ = (−1)∆x F4 (u)+

P2

j=0 (vj ⊕qj (u)) ∆x pj (u)

u ⊕ x, v ⊕ ∆x q(u) ,

where ∆x qj (u) = (ιx Qj )(u) + qj (x) and ∆x pj (u) = (ιx Pj )(u) + pj (x). Its symplectic matrix is

A
0 
S(U X x U † ) = AT Rx(x) AT , where Ax = LI4x I03 has (Lx )j,b = (ιx Qj )(eb ), and the (u, v)-block
x
x
P2
of R(x) comes directly from the bilinear cross-term
j=0 vj (ιx Pj )(u) in the phase exponent:
(x)

(Ruv )b,j = (ιx Pj )(eb ). Now impose ΦU (X x ) ≡ I14 (mod V0 ):
(1) Looking at the X-coordinates modulo V0 forces Ax = I7 , hence Lx = 0, i.e. ιx Qj = 0 for all
j = 0, 1, 2.
(2) With Ax = I7 , the lower-left block of ΦU (X x ) is simply R(x) . Because V0 = span{Z0 , . . . , Z3 }
only quotients out the Zu rows while leaving the Zv rows untouched, the Xu → Zv subblock
(x)
(Ruv )T must vanish identically: (ιx Pj )(eb ) = 0 for all j = 0, 1, 2 and b = 0, . . . , 3, i.e. ιx Pj = 0.
(3) Because W ⊕ W ∨ = Λ2 (F42 ) is a direct sum of complementary Lagrangian subspaces,
{Q0 , Q1 , Q2 , P0 , P1 , P2 } is a basis of Λ2 (F42 ). Thus ιx Ω = 0 for every Ω ∈ Λ2 (F42 ), forcing
x = 0.
P
P
Finally, with x = 0, the condition ΦU (Xvy Zvz ) = I14 reduces to 2j=0 yj Pj + 2j=0 zj Qj = 0 in
Λ2 (F42 ). By linear independence of the basis {Q0 , Q1 , Q2 , P0 , P1 , P2 }, we obtain y = z = 0. Hence
ker ΦU = V0 has exact dimension 4 < 7, so U ∈
/ SC(7) by Lemma 2.1.
Part (c). Identity (18) follows directly on any computational basis state |u0 , u1 , u2 , u3 , v0 , v1 , v2 ⟩:
C maps (u1 , u2 , u3 ) 7→ (u1 ⊕ v0 , u2 ⊕ v1 , u3 ⊕ v2 ); applying TOF0,1→4 TOF0,2→5 TOF0,3→6 followed
by C again swaps (u1+j , vj ) precisely when u0 = 1 (giving the three CSWAP gates); and expanding
the three CCZ phases under u1+j 7→ u1+j ⊕ vj gives
(u2 ⊕ v1 )(u3 ⊕ v2 )v0 + (u1 ⊕ v0 )(u3 ⊕ v2 )v1 + (u1 ⊕ v0 )(u2 ⊕ v1 )v2
≡ u2 u3 v0 + u1 u3 v1 + u1 u2 v2 + 3v0 v1 v2
≡ u2 u3 v0 + u1 u3 v1 + u1 u2 v2 + v0 v1 v2

(mod 2),

producing all four CCZ gates of GGM (the cubic cross terms such as u1 v1 v2 cancel in pairs
modulo 2). All four witnesses U7⋆ , U7β , U7mixed , U7mixed,0 and identity (18) are also independently
kernel-verified on all 128 basis states in KleinQuadric7.lean.
(v )

Remark 5.3 (Structural Mechanism Behind nmin (3) = 7). In every regime where Ruvj = 0 holds
(including all n ≤ 6 and all (r, s) = (4, 3)), a nontrivial cohomology class in H(W ) is necessary for
UµW D ∈ C3 (r + s) to fail to be semi-Clifford (by the sufficiency of coboundaries in Theorem 3.2(d)).
Because H(W ) = 0 whenever r ≤ 3 or s ≤ 2 (Theorem 4.4), no non-semi-Clifford shear-diagonal
gate can arise for r + s ≤ 6. At (r, s) = (4, 3), dim Λ2 (F42 ) = 6 = 2s is the minimal dimension in
which a 3-dimensional isotropic subspace W admits a complementary 3-dimensional dual W ∨
20


spanning Λ2 (F42 ), and Theorem 5.2 shows that every such Lagrangian pair lifts to a concrete
non-semi-Clifford gate in C3 (7)\SC(7). (For larger parameters with r ≥ 5 and s ≥ 3, characterizing
(v )
when Ruvj can be nonzero, or whether every nontrivial class in H(W ) forces non-semi-Cliffordness,
remains an interesting open direction.)

6

Computational and Formal Verification Ledger

Every algebraic core theorem and finite enumeration in this paper is backed by three publicly
reproducible verification layers in the MIT-licensed repository
lluiseriksson/clifford-hierarchy-nmin7-syzygy (tag v1.0.0):
1. Layer 1: Pure-Init Lean 4.36.0 Formalization (97 public theorems, 2,360 lines
across five modules). Comprises 40 audited headline theorems and 57 public helper lemmas (plus 2 private Boolean helpers) across the five files in CliffordNMin7/ (plus the 4-line
root import CliffordNMin7.lean), built via lake build --wfail with zero Mathlib dependencies, zero sorry, zero native decide, and zero Classical.choice. Running lake
env lean on AuditAxioms.lean confirms that all 40 headline theorems depend strictly on
{propext, Quot.sound} (with the phase-quantization theorems and s = 1 Cartan lemma using
no axioms at all ):
 PhaseQuantization.lean (4 headline theorems, 22 group-algebra helper lemmas): abstract
additive abelian group torsion core of Proposition 2.6 (zero axioms).
 ExteriorSyzygy.lean (13 headline theorems, 27 public helper lemmas, 2 private Boolean
helpers): universal all-r, all-s exterior algebra over F2 , divided-power and Leibniz identities (6),
linear-algebra steps of Rvv = 0 and coboundary-to-Lagrangian isotropy, constructive Cartan’s
lemma (s = 1, 2), rank-2 alternating 2-form lemma, weight-≤ 2 base-point lemma, universal
uv-block rigidity for s = 1 and s = 2, and universal cohomology vanishing H(W ) = 0 for
s = 1, s = 2, and (r, s) = (3, 3).
 KleinQuadric7.lean (18 headline theorems, 2 partition lemmas): direct 128-state kernel
verification of U7⋆ , U7β , U7mixed , and U7mixed,0 (unitarity, exact order 4, U † ∈
/ C3 (7), all
14 Pauli conjugates affine-quadratic Cliffords, dim ker ΦU = 4 < 7), exact identity (18)
against our bit-level encoding gottesmanMochon7, all six GL(4, 2) orbit representatives, and
exhaustive kernel verification of the Klein-quadric dichotomy (isLag == (dimH43
== 1))

via a unique reduced-row-echelon (RREF) pivot-triple enumerator over all 63 = 20 pivot
triples partitioned into 9 chunks (summing to 1,395 distinct three-planes = 135 Lagrangian
+1,260 non-Lagrangian).
 Staircase6.lean (5 headline theorems, 6 per-orbit lemmas): rank-6 pairwise isotropy of
the five six-qubit CSS subgroups L0 , . . . , L4 , full symmetric uv-block rigidity (ℓj,k = ℓk,j
with zero extra assumptions) at (3, 3) and on the six GL(4, 2) orbit representatives at (4, 3),
the arithmetic covering r + s ≤ 6 =⇒ r ≤ 3 ∨ s ≤ 2, and the combined finite-certificate
conjunction n min eq seven certificate.

2. Layer 2: Zero-Float Exact Integer Python Verifier (scripts/verify zero float.py).
Audited by scripts/check ast zero float.py to have AST = (0, 0, 0) (zero float literals,
zero floating-point calls, zero numpy/scipy imports). Produces the deterministic certificate
certs/exact certificate.json with digests:
Payload SHA-256: 544b602e129f05f74221ac332ce462f9483f257e57b662ef320486764c84d14a
File SHA-256: 4cbecb1abb99f5b866e45cf2c3f31cacd796cd308468b0eaf937fd74936199d6

verifying:

21


 Exact Z/8Z Smith-normal-form kernels and full symmetric uv-rigidity on all ten shear orbits
at n = 5 and n = 6 (Table 1) and exact GL(4, 2) orbit decompositions (651 two-planes and
1,395 three-planes);
 Exhaustive verification of all 220 = 1,048,576 six-qubit staircase permutations (10 valid
prefix staircases on qubits 0..3, 136 on qubits 0..4, and 6,640 full six-qubit staircases in
C3 (6) = 6,026 mismatch-free +614 mismatched, with all 614/614 stabilized by the five explicit
CSS Lagrangians L0 , . . . , L4 with coverage counts [60, 392, 56, 56, 50]);
 Direct 128 × 128 signed-permutation checks of all four witnesses U7⋆ , U7β , U7mixed , U7mixed,0
(including symplectic image size |im ΦU | = 214−4 = 1,024) and CU7⋆ C = GGM ;
 Higher-r sanity checks confirming dim H(W ) = 0 on canonical Kronecker pencils for s = 1
(r = 4, . . . , 7) and s = 2 (r = 5, 6).

3. Layer 3: 85-Digit Complex Interval Arithmetic (scripts/verify mpmath iv.py). Independently constructs both the signed-permutation√witness U7⋆ and its non-rational π/4-phase
product U7⋆ T0 (whose entries involve eiπ/4 = (1 + i)/ 2) as 128 × 128 complex interval matrices
at 85 decimal digits (mpmath.iv), verifying unitarity and all 14 × 14 = 196 third-level Clifford
conjugations with rigorous interval enclosures. The full test suite passes cleanly under pytest
-W error.
Explicit Scope of Formalization and External Dependencies. To avoid any overstatement
of formal coverage, we summarize the exact boundary between external citations, paper proofs,
and Lean 4 machine checks:
 Published external inputs: Proposition 2.4 uses Beigi and Shor [2] (Theorem 1.1: C3 (n) ⊆
GSC(n)) and He, Robitaille, and Tan [6] (Theorem 4.2 of arXiv:2410.11818: reduction of any
third-level permutation to staircase form up to Clifford permutations).
 Paper-proved bridges (not formalized as Hilbert-space operator semantics in Lean 4): The Lean
library works directly with abstract abelian groups, F2 exterior forms, and 128-state signed
permutations rather than U(2n ) matrices. Accordingly, Lemma 2.1 (SC(n) iff Lagrangian in
ker ΦU ), Lemma 2.2, Lemma 2.3, Lemma 2.5, the block-intertwining derivation of Theorem 3.2(a),
the Z/8Z integration and degree-3 extraction of Theorem 3.2(c), the correspondence between
extractAffineQuad7/cliffordSympFast and C2 (7) symplectic matrices, the correspondence
between the bitmask function dimH43 and Definition 3.1, the GL(4, 2) × GL(3, 2)-equivariance
of the (4, 3) uv-rigidity system, and faithfulness of our bit-level encoding gottesmanMochon7 to
the gate of [2] are established analytically in the paper (and cross-checked on concrete matrices
in Python).
 Machine-checked in pure-Init Lean 4.36.0: All abstract phase-quantization torsion theorems,
all universal all-r exterior-algebraic identities and vanishing theorems (Theorems 4.4(a)–(c),
universal uv-rigidity for s = 1, 2, and coboundary-to-Lagrangian isotropy), the five CSS six-qubit
Lagrangians, symmetric uv-rigidity on (3, 3) and the six (4, 3) orbit representatives, the full
1,395-subspace Klein-quadric dichotomy (135 vs. 1,260), and the 128-state signed-permutation
witness checks for U7⋆ , U7β , U7mixed , U7mixed,0 and (18).

References
[1] J. T. Anderson, A. Connelly, and M. Lovejoy-Johnson, Affine equivalence in the Clifford
hierarchy, arXiv:2507.14370 (2025).
[2] S. Beigi and P. W. Shor, C3 , semi-Clifford and generalized semi-Clifford operations, Quantum
Information and Computation 10 (2010), 41–59, arXiv:0810.5108.

22


[3] S. X. Cui, D. Gottesman, and A. Krishna, Diagonal gates in the Clifford hierarchy, Physical
Review A 95 (2017), 012329.
[4] N. de Silva and O. Lautsch, The generalised semi-Clifford conjecture is false, arXiv:2609.11903
(2026).
[5] D. Gottesman and I. L. Chuang, Demonstrating the viability of universal quantum computation
using teleportation and single-qubit operations, Nature 402 (1999), 390–393.
[6] Z. He, L. Robitaille, and X. Tan, Permutation gates in the third level of the Clifford hierarchy,
preprint arXiv:2410.11818 (October 2024; theorem numbers Theorem 4.2, Corollary 3.7,
Lemma 5.2, Lemma 5.3, and Theorem 5.4 cited from this version); see also the follow-up
preprint Characterization of permutation gates in the third level of the Clifford hierarchy,
arXiv:2510.04993 (October 2025) and its conference version in 21st Conference on the Theory
of Quantum Computation, Communication and Cryptography (TQC 2026), LIPIcs 389 (2026),
2:1–2:17, doi:10.4230/LIPIcs.TQC.2026.2.
[7] J. Hu, Q. Liang, and R. Calderbank, Climbing the diagonal Clifford hierarchy, preprint
arXiv:2110.11923 (2021).
[8] R. T. Wang and B. Z. Zhang, When is the Clifford hierarchy generalized semi-Clifford?,
arXiv:2610.06402 (October 2026; establishes inter alia that Ck (n) ⊆ SC(n) if and only if
k ≤ 2, n ≤ 2, or k = 3 and n ≤ 6).
[9] B. Zeng, X. Chen, and I. L. Chuang, Semi-Clifford operations, structure of Ck hierarchy, and
gate complexity for fault-tolerant quantum computation, Physical Review A 77 (2008), 042313,
arXiv:0712.2084.

23

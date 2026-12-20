# Basic Semialgebraic Dichotomy for Bipartite Separability and Resolution of the Mallick and Ghosh Conjectures on Universal PPT Entanglement Witnesses

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-30ZBNX9DRY8YW9BY/](https://airr.science/papers/ARR-2026-30ZBNX9DRY8YW9BY/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-30ZBNX9DRY8YW9BY/ARR-2026-30ZBNX9DRY8YW9BY-v1.pdf](https://airr.science/papers/ARR-2026-30ZBNX9DRY8YW9BY/ARR-2026-30ZBNX9DRY8YW9BY-v1.pdf)
- **AIRR Identifier:** `ARR-2026-30ZBNX9DRY8YW9BY` (`v1`) · **Date:** `2026-12-18` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics, Mathematics
- **Keywords:** bipartite separability, basic closed semialgebraic sets, PPT entangled states, Mallick-Ghosh conjectures, Chen-Dokovic conjectures, universal entanglement witnesses, Hermitian sum of squares, real algebraic geometry, quantum information theory, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.18/10 (7★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202630zbnx9dry8yw9by.v1](https://n2t.net/ark:/77985/a1arr202630zbnx9dry8yw9by.v1)

## How to Cite

> Lluis Eriksson (2026). Basic Semialgebraic Dichotomy for Bipartite Separability and Resolution of the Mallick and Ghosh Conjectures on Universal PPT Entanglement Witnesses. AIRR.SCIENCE, ARR-2026-30ZBNX9DRY8YW9BY (v1). https://airr.science/papers/ARR-2026-30ZBNX9DRY8YW9BY/

```bibtex
@article{arr_2026_30zbnx9dry8yw9by,
  author  = {Lluis Eriksson},
  title   = {{Basic Semialgebraic Dichotomy for Bipartite Separability and Resolution of the Mallick and Ghosh Conjectures on Universal PPT Entanglement Witnesses}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-30ZBNX9DRY8YW9BY (v1)},
  url     = {https://airr.science/papers/ARR-2026-30ZBNX9DRY8YW9BY/},
}
```

## Abstract

We establish the exact basic-semialgebraic classification of bipartite separable quantum states and unconditionally resolve Conjectures I, II, and III of Mallick and Ghosh (Phys. Rev. A 96, 052323, 2017) as well as the bipartite instances of Conjectures 4 and 5 of Chen and Djokovic (J. Math. Phys. 54, 022201, 2013) in every finite bipartite dimension d_A x d_B with d_A, d_B >= 2. First (Theorem 1), we prove that for integers d_A, d_B >= 2, the set S_{d_A,d_B} of bipartite separable density matrices in Herm_1(C^{d_A} otimes C^{d_B}) is a basic closed semialgebraic set if and only if d_A d_B <= 6, thereby refuting Conjectures 4 and 5 of Chen and Djokovic in every bipartite dimension d_A d_B > 6. Whereas the Peres and Horodecki criterion provides a finite principal-minor description for d_A d_B <= 6, every dimension with d_A, d_B >= 2 and d_A d_B > 6 reduces via isometric embedding to the two minimal obstructions (2,4) and (3,3). In both minimal cases we construct an explicit two-dimensional symmetry-invariant affine slice whose separable boundary contains a smooth open arc of an irreducible plane conic g(x,y) = 0 lying strictly inside the interior of the positive partial transpose (PPT) region, while the same conic passes through a smooth point strictly inside the interior of the separable slice. For 2x4, an octahedral-invariant slice yields an exact rational ellipse g_{2x4}(x,y) = (3x-1)^2 - 4y(1-x-y) = 0 certified on t in [0, 1/3] by a one-parameter block-positive family W_{2x4}(t) whose 4x4 partial contraction has an explicit quartic characteristic polynomial strictly positive for all lambda < 0, crossing int(S cap Pi_{2O}) at (4/9, 1/2). For 3x3, an order-36 local-Clifford invariant Bell-diagonal slice yields an exact parabola g_{3x3}(x,y) = (5x+4y-3)^2 - 4x = 0 passing directly through the maximally mixed state I_9/9 = (1/9, 4/9), certified on s in [1/4, 27/100] by an exact five-seed rationally weighted Hermitian sum-of-squares identity over Q(s) for ||u||^2 det(B_{3x3}(u;s)) with strictly positive Bernstein coefficients. Combining these slices with an elementary resultant-based real-algebraic obstruction lemma (Lemma 1) resolves Conjectures I (for fixed finite families of multi-copy witness operators) and II unconditionally for all d_A, d_B >= 2 with d_A d_B > 6 and all finite copy tuples (n_1,...,n_K) (Theorem 2), and proves Conjecture III (S'^{(n)}_{AB} cap P_tilde'^{(n)}_{AB} != empty) for all n >= 1 and all d_A d_B > 6 (Theorem 3(a)), strengthening Mallick and Ghosh's d_A, d_B >= 3 hypothesis to include 2x4 and 4x2. Simultaneously, we disprove the two-state convex-combination equation stated immediately after Conjecture III (Eq. (21) of arXiv:1506.03985) for every n >= 2 and every dimension (Theorem 3(b)), proving k_min(n) >= 3, and establish exact sharpness k_min(2) = 3 for d_A >= 2, d_B >= 4 (and d_A >= 4, d_B >= 2) via an explicit rational-coordinate, rational-weight three-state certificate in 2x4 with computational-basis entries in Q(sqrt(3)) (Theorem 3(c)). Finally, we prove by Schur and Weyl duality that for n = 2 the local-unitary twirl Phi_2(rho) of any bipartite state belongs to the full two-copy separable set S_{A_2 B_2} (Theorem 4), explaining why Conjecture III depends for n >= 2 on restricting to the proper tensor-power hull S'^{(n)}_{AB} subsetneq S_{A_n B_n}. In the accompanying public MIT repository, exact zero-float symbolic Python scripts verify all finite-dimensional matrix, partial-transpose, kernel-vector, and five-seed SOS polynomial identities as well as all rational moment equalities; 50-digit mpmath scripts and adversarial pytest tests cross-check numerical evaluations and out-of-range controls; and a pure Init-only Lean 4.36.0 module formally verifies 15 subsidiary algebraic positivity, Bernstein, curve, interior-point, finite-list moment-gap, and rational-certificate theorems.

## Full Text

AIRR.SCIENCE · ARR-2026-30ZBNX9DRY8YW9BY v1 [Quantum Physics] 18 Dec 2026

Basic Semialgebraic Dichotomy for Bipartite
Separability
and Resolution of the Mallick and Ghosh Conjectures
on Universal PPT Entanglement Witnesses
Lluis Eriksson
December 2026

Abstract
We establish the exact basic-semialgebraic classification of bipartite separable quantum
states and unconditionally resolve Conjectures I, II, and III of Mallick and Ghosh [Phys. Rev. A
96, 052323 (2017)] as well as the bipartite instances of Conjectures 4 and 5 of Chen and Ðoković
[J. Math. Phys. 54, 022201 (2013)] in every finite bipartite dimension dA × dB with dA , dB ≥ 2.
First (Theorem 1), we prove that for integers dA , dB ≥ 2, the set SdA ,dB of bipartite separable
density matrices in Herm1 (CdA ⊗CdB ) is a basic closed semialgebraic set if and only if dA dB ≤ 6,
thereby refuting Conjectures 4 and 5 of Chen and Ðoković in every bipartite dimension dA dB > 6.
Whereas the Peres and Horodecki criterion provides a finite principal-minor description for
dA dB ≤ 6, every dimension with dA , dB ≥ 2 and dA dB > 6 reduces via isometric embedding to
the two minimal obstructions (2, 4) and (3, 3). In both minimal cases we construct an explicit
two-dimensional symmetry-invariant affine slice Π whose separable boundary contains a smooth
open arc of an irreducible plane conic g(x, y) = 0 lying strictly inside the interior of the positive
partial transpose (PPT) region P ∩ Π, while the same conic passes through a smooth point
strictly inside int(S ∩ Π). For 2 × 4, an octahedral-invariant slice yields an exact rational ellipse
g2×4 (x, y) = (3x − 1)2 − 4y(1 − x − y) = 0 certified on the closed interval t ∈ [0, 1/3] by a
one-parameter block-positive family W2×4 (t) whose 4 × 4 partial contraction has an explicit
quartic characteristic polynomial strictly positive for all λ < 0 (hence all real eigenvalues
non-negative), crossing int(S ∩ Π2O ) at (4/9, 1/2). For 3 × 3, an order-36 local-Clifford invariant
Bell-diagonal slice yields an exact parabola g3×3 (x, y) = (5x + 4y − 3)2 − 4x = 0 passing
directly through the maximally mixed state I9 /9 = (1/9, 4/9), certified on the closed interval
s ∈ [1/4, 27/100] by an exact five-seed rationally weighted Hermitian sum-of-squares identity
over Q(s) for ∥u∥2 det(B3×3 (u; s)) with strictly positive Bernstein coefficients. Combining these
slices with an elementary resultant-based real-algebraic obstruction lemma (Lemma 1) resolves
Conjectures I (for fixed finite families of multi-copy witness operators) and II unconditionally
for all dA , dB ≥ 2 with dA dB > 6 and all finite copy tuples (n1 , . . . , nK ) (Theorem 2), and
′(n)
′(n)
proves Conjecture III (SAB ∩ P̃AB ̸= ∅) for all n ∈ N := {1, 2, . . . } and all dA dB > 6
(Theorem 3(a)), strengthening Mallick and Ghosh’s dA , dB ≥ 3 hypothesis to include 2 × 4
and 4 × 2. Simultaneously, we disprove the two-state convex-combination equation stated
immediately after Conjecture III (Eq. (21) of arXiv:1506.03985) for every n ≥ 2 and every
dimension (Theorem 3(b)), proving that at least three PPT entangled states are always necessary,
and establish exact sharpness kmin (2) = 3 for dA ≥ 2, dB ≥ 4 (and dA ≥ 4, dB ≥ 2) via an
explicit
√ rational-coordinate, rational-weight three-state certificate in 2 × 4 with matrix entries
in Q( 3) (Theorem 3(c)). Finally, we prove by Schur and Weyl duality that for n = 2 the
local-unitary twirl Φ2 (ρ) of any bipartite state (including maximally entangled NPT states)
belongs to the full two-copy separable set SA2 B2 (Theorem 4), explaining why Conjecture III
′(n)
depends for n ≥ 2 on restricting to the strictly smaller tensor-power hull SAB ⊊ SAn Bn .
In the accompanying public MIT repository, exact zero-float symbolic Python scripts verify
all finite-dimensional matrix, partial-transpose, kernel-vector, and five-seed sum-of-squares
polynomial identities as well as all rational moment equalities; 50-digit mpmath scripts and
adversarial pytest tests cross-check numerical evaluations and out-of-range controls; and a pure

1


Init-only Lean 4.36.0 module formally verifies 15 subsidiary algebraic positivity, Bernstein,
curve, interior-point, finite-list moment-gap, and rational-certificate theorems.

1

Introduction

Deciding whether a bipartite quantum state ρ ∈ DAB := {ρ ∈ Herm(CdA ⊗CdB ) : ρ ⪰ 0, Tr(ρ) = 1}
belongs to the convex set SAB of separable states is a central problem in quantum information
theory [1, 8, 5]. For two-qubit and qubit-qutrit systems (dA dB ≤ 6), the Peres and Horodecki
positive partial transpose (PPT) criterion [2, 3] proves that SAB = PAB := {ρ ∈ DAB : ρTB ⪰ 0}.
Consequently, when dA dB ≤ 6, the separable set SAB is cut out inside the real affine hyperplane
Herm1 (CdA ⊗ CdB ) by finitely many polynomial inequalities, namely the non-negativity of all
principal minors of ρ and ρTB . Moreover, for 2×2 states, Augusiak, Demianowicz, and Horodecki [7]
showed that the single degree-4 polynomial det(ρTB ) furnishes a universal four-copy entanglement
witness. In stark contrast, whenever dA , dB ≥ 2 and dA dB > 6, the PPT criterion is no longer
sufficient [3] and Horodecki [4] constructed explicit PPT entangled states in 3 × 3 and 2 × 4 via
the range criterion, showing P̃AB := PAB \ SAB ̸= ∅.
Motivated by measurement-device-independent entanglement witnesses (MDI-EWs) [9, 10],
Mallick and Ghosh [12] constructed universal multi-copy MDI witnesses for negative partial
transpose (NPT) states using symmetric invariants of ρTB , and formulated three open conjectures
in the section “Witnessing an arbitrary PPT entangled state of a given bipartite system” (Section V
of arXiv:1506.03985), where N := {1, 2, . . . } denotes the positive integers:
• Conjecture I ([12]): If dA dB > 6 (dA , dB ≥ 2), there cannot exist one (or finitely many)
universal entanglement witness operator(s) detecting entanglement in an arbitrary PPT
entangled state ρAB that can be realized in an MDI way.
• Conjecture II ([12]): For any bipartite system with dA , dB ≥ 2, dA dB > 6, and any copy
number n ∈ N, there cannot exist one (or finitely many) universal entanglement witness
operator(s) on (HA ⊗ HB )⊗n detecting all PPT entangled states ρAB ∈ P̃AB .
• Conjecture III ([12]): Defining the n-copy convex hulls
′(n)

SAB := conv σ ⊗n : σ ∈ SAB ,
′(n)


′(n)

P̃AB := conv ρ⊗n : ρ ∈ P̃AB ,


(1)

′(n)

one has SAB ∩ P̃AB ̸= ∅ for all n ∈ N whenever dA , dB ≥ 3.
Immediately following Conjecture III, Mallick and Ghosh wrote their two-state convex-combination
equation (Eq. (21) on p. 7 of arXiv:1506.03985), interpreting Conjecture III as saying that there
(α)
(β)
always exist at least two states ρAB , ρAB ∈ P̃AB and p ∈ (0, 1) such that
(α) ⊗n

p ρAB

(β) ⊗n

+ (1 − p) ρAB

=

X

(r) ⊗n

pr σAB

(2)

r
(r)

with σAB ∈ SAB , pr ≥ 0, r pr = 1.
From the perspective of real algebraic geometry, Conjecture II is directly linked to a fundamental
structural question posed earlier by Chen and Ðoković [11]: in which dimensions (dA , dB ) is SdA ,dB
a basic closed semialgebraic set? Recall that a subset C ⊂ RN is basic closed semialgebraic if
there exist finitely many polynomials f1 , . . . , fK ∈ R[z1 , . . . , zN ] such that C = {z ∈ RN : f1 (z) ≥
0, . . . , fK (z) ≥ 0}. By the Tarski and Seidenberg theorem, SdA ,dB is always semialgebraic (as the
image of a compact algebraic set under a polynomial map). In [11, Conjectures 4 and 5, p. 3], Chen
and Ðoković conjectured that the normalized separable set S is always a basic closed semialgebraic
set (Conjecture 4), and more strongly that the separable cone KS := {tρ : t ≥ 0, ρ ∈ S} is cut
out by finitely many homogeneous local-unitary invariant polynomial inequalities (Conjecture 5).
Separately, Fawzi [13] proved that SdA ,dB is not semidefinite representable (not the linear projection
P

2


of a spectrahedron) for dA , dB ≥ 2 with dA dB > 6. Whereas Fawzi’s theorem rules out finite
semidefinite lifts, basic closedness asks for a direct finite polynomial inequality description without
auxiliary lifted variables; these are distinct representability questions. Disproving basic closedness
inside PdA ,dB simultaneously refutes Conjectures 4 and 5 of Chen and Ðoković [11] in every bipartite
dimension dA dB > 6, rules out every finite family of polynomial inequalities separating SdA ,dB from
P̃dA ,dB , and via finite-dimensional hyperplane separation on Veronese images resolves Conjectures I,
II, and III of Mallick and Ghosh [12].

1.1

Main results

Let Herm1 (CdA ⊗ CdB ) := {X ∈ Herm(CdA ⊗ CdB ) : Tr(X) = 1}, regarded as a real affine
hyperplane inside the real Euclidean space Herm(CdA ⊗ CdB ) equipped with the Hilbert and
Schmidt inner product. Our four main theorems deliver a complete, unconditional, all-dimension
resolution.
Theorem 1 (Exact Basic-Semialgebraic Dichotomy). Let dA , dB ≥ 2 be integers. The set SdA ,dB
of bipartite separable states is a basic closed semialgebraic set in Herm1 (CdA ⊗ CdB ) if and only
if dA dB ≤ 6. Equivalently (since PdA ,dB is itself basic closed semialgebraic), whenever dA dB > 6,
there does not exist any finite family of real polynomials f1 , . . . , fK on Herm1 (CdA ⊗ CdB ) such
that

SdA ,dB = ρ ∈ PdA ,dB : fj (ρ) ≥ 0 for all j = 1, . . . , K .
(3)
In particular, Conjectures 4 and 5 of Chen and Ðoković [11] are false in every bipartite dimension
with dA , dB ≥ 2 and dA dB > 6.
Theorem 2 (Resolution of Mallick and Ghosh Conjectures I and II). Let dA , dB ≥ 2 satisfy
dA dB > 6. For every integer K ≥ 1 and every finite tuple of copy numbers (n1 , . . . , nK ) ∈ NK ,
there do not exist Hermitian operators Wj ∈ Herm (CdA ⊗ CdB )⊗nj (j = 1, . . . , K) such that
Tr Wj σ ⊗nj ≥ 0


⊗n 

min Tr Wj ρ

j

1≤j≤K

<0

∀ σ ∈ SAB , ∀ j ∈ {1, . . . , K},

(4)

∀ ρ ∈ P̃AB .

(5)

In particular, Conjecture II of Mallick and Ghosh [12] holds unconditionally for all dA , dB ≥ 2
with dA dB > 6, and Conjecture I holds for every fixed finite family of multi-copy witness operators
realized via fixed MDI measurement protocols.
Theorem 3 (Resolution of Conjecture III, Disproof of the Two-State Formula (2), and Sharpness).
Let dA , dB ≥ 2 satisfy dA dB > 6.
(a) Unconditional validity of Conjecture III for all dA dB > 6: For every n ∈ N,
′(n)

′(n)

SAB ∩ P̃AB ̸= ∅.
′(n)

(6)

′(n)

In fact, an element of SAB ∩ P̃AB can be formed from finite convex combinations of n-fold
tensor powers whose single-copy support states all lie inside an explicit two-dimensional
symmetry-invariant affine slice Π ⊂ Herm1 (CdA ⊗ CdB ). This proves Conjecture III of [12]
and strengthens its hypothesis dA , dB ≥ 3 to all dA , dB ≥ 2 with dA dB > 6 (including 2 × 4
and 4 × 2).
(b) Disproof of the two-state support equation (2) for all n ≥ 2: For every n ≥ 2 and
every pair of integers dA , dB ≥ 2, there do not exist ρ1 , ρ2 ∈ P̃AB and p ∈ [0, 1] such that
′(n)
⊗n
pρ⊗n
1 + (1 − p)ρ2 ∈ SAB (vacuously when dA dB ≤ 6). Whenever dA dB > 6, the minimum
number kmin (n) of PPT entangled states in any finite convex representation of an element of
′(n)
′(n)
SAB ∩ P̃AB therefore satisfies kmin (n) ≥ 3 for all n ≥ 2.
3


(c) Exact sharpness kmin (2) = 3 for dA ≥ 2, dB ≥ 4 (or dA ≥ 4, dB ≥ 2): Inside the
octahedral-invariant slice Π2O ⊂ Herm1 (C2 ⊗ C4 ), there exist three strictly PPT entangled
2
states ρ1 , ρ2 , ρ3 ∈ P̃2×4 ∩ Π2O with explicit
√ rational slice coordinates (xα , yα ) ∈ Q (and
computational-basis matrix entries in Q( 3)), four separable states σ1 , . . . , σ4 ∈ S2×4 ∩ Π2O
with explicit rational slice coordinates (ur , wr ) ∈ Q2 , and strictly positive rational weights
P
P4
⊗2
p1 , p2 , p3 ∈ Q and q1 , q2 , q3 , q4 ∈ Q summing to 1 such that 3α=1 pα ρ⊗2
α =
r=1 qr σr
identically. Hence kmin (2) = 3 is exact.
Theorem 4 (Universal Two-Copy Local-Unitary Twirl Separability). Let dA , dB ≥ 2 be arbitrary
and let ρ ∈ DAB be any bipartite state (including any maximally entangled NPT state). Its two-copy
local-unitary twirl
Φ2 (ρ) :=

Z
U(dA )×U(dB )

(U ⊗ V )⊗2 ρ⊗2 (U † ⊗ V † )⊗2 dU dV

(7)

belongs to the full two-copy separable set SA2 B2 across the bipartition A1 A2 | B1 B2 , and admits
P
⊗2
a finite convex decomposition Φ2 (ρ) = m
with ρ̃j = (Uj ⊗ Vj )ρ(Uj† ⊗ Vj† ), µj > 0,
j=1 µj ρ̃j
j=1 µj = 1, and m ≤

Pm

(dA dB )2 +1
.
2

In particular, SA2 B2 intersects the two-copy convex hull of
every local-unitary orbit (including NPT orbits), demonstrating why Conjecture III depends for
′(n)
′(1)
n ≥ 2 on restricting to the proper subset SAB ⊊ SAn Bn (whereas SAB = SAB ).

1.2

Outline and verification architecture

Section 2 establishes the elementary Real-Algebraic Obstruction Lemma (Lemma 1) and the
dimension reduction lemma (Lemma 2). Section 3 presents the complete 2 × 4 binary octahedral
construction. Section 4 presents the complete 3 × 3 local-Clifford Bell-diagonal construction,
including the exact five-seed rationally weighted Hermitian sum-of-squares certificate over Q(s)
and its Bernstein positivity proof on [1/4, 27/100]. Section 5 combines these ingredients to prove
Theorems 1, 2, 3, and 4. Section 6 documents the independent multi-layer verification architecture
(Table 1 and Table 2). Appendix A records the explicit five-seed 3 × 3 SOS polynomial basis,
the exact Bernstein expansions, the full rational-coordinate n = 2 intersection certificate, and
reproduction instructions.

2

Real-Algebraic Obstruction and Dimension Reduction

The backbone of Theorems 1, 2, and 3(a) is a completely elementary plane real-algebraic obstruction
requiring neither Tarski and Seidenberg quantifier elimination nor the Positivstellensatz.
Lemma 1 (Real-Algebraic Obstruction Lemma). Let C ⊂ P ⊂ R2 be subsets with C closed, and
let g ∈ R[x, y] be an irreducible polynomial over R with regular real locus Zreg (g) := {p ∈ R2 :
g(p) = 0, ∇g(p) ̸= 0}. Suppose that:
(i) There is a nonempty smooth open arc U ⊂ Zreg (g) ∩ ∂C such that for every q ∈ U and every
ϵ > 0, the open ball Bϵ (q) intersects both C \ Z(g) and (P \ C) \ Z(g);
(ii) There is a smooth interior point pint ∈ Zreg (g) ∩ int(C).
Then:
(a) There does not exist any finite family f1 , . . . , fK ∈ R[x, y] such that fj (p) ≥ 0 for all p ∈ C
and all j ∈ {1, . . . , K}, while min1≤j≤K fj (p) < 0 for all p ∈ P \ C.
(b) There does not exist any nonzero polynomial f ∈ R[x, y] such that f (p) ≥ 0 for all p ∈ C and
f (p) ≤ 0 for all p ∈ P \ C.

4


Proof. We first establish a divisibility and parity claim for any nonzero polynomial f ∈ R[x, y]
satisfying f ≥ 0 on C whose real zero set ZR (f ) meets U in infinitely many points.
Claim: For any nonzero f ∈ R[x, y] with f ≥ 0 on C and |ZR (f ) ∩ U | = ∞, the polynomial g
divides f in R[x, y] with even multiplicity: f = g 2k h for some integer k ≥ 1 and h ∈ R[x, y] with
g ∤ h. Moreover, ZR (g) ∩ ZR (h) is finite, and for every q ∈ U \ ZR (h) one has h(q) > 0.
Proof of Claim. Since g ∈ R[x, y] is irreducible and nonconstant, after possibly interchanging
x and y we may assume degy (g) ≥ 1. Irreducibility then ensures that g has no vertical-line
factor x − x0 , so for every x0 ∈ R the univariate polynomial g(x0 , y) ∈ R[y] is nonzero and has
at most degy (g) real roots. Consequently, every vertical fiber of ZR (g) is finite, so the infinite
set ZR (f ) ∩ U ⊂ ZR (g) projects onto infinitely many distinct x-coordinates. If degy (f ) = 0,
then f ∈ R[x] \ {0} has infinitely many real roots, a contradiction; thus degy (f ) ≥ 1. View
f, g as polynomials in y over the unique factorization domain R[x], and form their y-resultant
R(x) := Resy (f, g) ∈ R[x]. At every point (x0 , y0 ) ∈ ZR (f ) ∩ U where the leading y-coefficients of
f and g do not both vanish (true for all but finitely many x0 ), f (x0 , y) and g(x0 , y) share the root
y0 , hence R(x0 ) = 0. Since R has infinitely many real roots, R ≡ 0 in R[x]. Because g is irreducible
of positive y-degree, it is primitive over R[x]; by Gauss’s lemma and the resultant theorem over
the UFD R[x], f and g share a nonconstant common factor in R[x, y] of positive y-degree, whence
g | f in R[x, y].
Write f = g m h with m ≥ 1 and g ∤ h in R[x, y]. We next show that ZR (g) ∩ ZR (h) is finite. If
degy (h) = 0, then h ∈ R[x] \ {0} has finitely many real roots x0 ; for each such x0 , g(x0 , y) is not
identically zero in y (otherwise x − x0 | g, contradicting irreducibility of g since degy (g) ≥ 1), so
ZR (g) ∩ ZR (h) is finite. If degy (h) ≥ 1, then Resy (g, h) ∈ R[x] is not identically zero (otherwise
g | h by the same resultant argument), so again ZR (g) ∩ ZR (h) has finitely many x-coordinates
and hence finitely many points.
Now suppose toward a contradiction that m is odd. By hypothesis (ii) and the implicit function
theorem, Zreg (g) ∩ int(C) contains a smooth open arc V through pint . Since ZR (g) ∩ ZR (h) is finite,
we may select q ∈ V \ ZR (h), so g(q) = 0, ∇g(q) ̸= 0, h(q) ̸= 0, and q ∈ int(C). Along the normal
line γ(τ ) := q + τ ∇g(q) we have γ(τ ) ∈ int(C) for all sufficiently small |τ |, h(γ(τ )) retains the
nonzero sign of h(q), and g(γ(τ )) = τ ∥∇g(q)∥2 + O(τ 2 ) changes sign across τ = 0. Because m is
odd, f (γ(τ )) = g(γ(τ ))m h(γ(τ )) takes strictly negative values for small τ of one sign, contradicting
f ≥ 0 on C. Thus m = 2k is even.
Finally, let q ∈ U \ ZR (h). By continuity, h has constant nonzero sign σ ∈ {+1, −1} on
some ball Bϵ (q). By hypothesis (i), there exists r ∈ Bϵ (q) ∩ (C \ Z(g)). Then g(r)2k > 0, so
0 ≤ f (r) = g(r)2k h(r) forces σ = +1, i.e., h(q) > 0. This proves the Claim.
Proof of (b). Suppose f ∈ R[x, y] \ {0} satisfies f ≥ 0 on C and f ≤ 0 on P \ C. For every
q ∈ U , hypothesis (i) gives sequences in C and P \ C converging to q; continuity yields 0 ≤ f (q) ≤ 0,
so U ⊂ ZR (f ). By the Claim, f = g 2k h with k ≥ 1, ZR (g) ∩ ZR (h) finite, and h(q) > 0 for any
q ∈ U \ ZR (h). Choosing ϵ > 0 so that h > 0 on Bϵ (q) and picking r ∈ Bϵ (q) ∩ ((P \ C) \ Z(g)) via
hypothesis (i), we obtain f (r) = g(r)2k h(r) > 0, contradicting f (r) ≤ 0.
Proof of (a). Suppose f1 , . . . , fK ∈ R[x, y] satisfy fj ≥ 0 on C for all j and minj fj < 0
on P \ C. We may discard any identically zero fj without affecting the conditions. Partition
{1, . . . , K} = Jfin ⊔ Jinf according to whether |ZR (fj ) ∩ U | is finite or infinite. For each j ∈ Jinf ,
the Claim gives fj = g 2kj hj with ZR (g) ∩ ZR (hj ) finite and hj > 0 on U \ ZR (hj ). Define the finite
exceptional subset
E :=

 [


(U ∩ ZR (fj ))

∪

j∈Jfin

 [


(U ∩ ZR (hj )) ⊂ U.

j∈Jinf

Since U is infinite, pick q ∈ U \E. For every j ∈ Jfin we have fj (q) > 0 (as q ∈ C and q ∈
/ ZR (fj )), so
fj > 0 on a ball Bϵj (q). For every j ∈ Jinf we have hj (q) > 0, so hj > 0 and hence fj = g 2kj hj ≥ 0
on a ball Bϵj (q). Setting ϵ := min1≤j≤K ϵj > 0, every fj is non-negative on all of Bϵ (q). By
hypothesis (i), Bϵ (q) contains a point r ∈ P \ C, for which min1≤j≤K fj (r) ≥ 0, a contradiction.
5


Lemma 2 (Isometric Dimension Reduction). Let 2 ≤ d0 ≤ dA and 2 ≤ d1 ≤ dB , and let VA :
Cd0 ,→ CdA and VB : Cd1 ,→ CdB be linear isometries (VA† VA = Id0 , VB† VB = Id1 ). Define the reallinear affine embedding ι : Herm1 (Cd0 ⊗ Cd1 ) → Herm1 (CdA ⊗ CdB ) by ι(ρ) := (VA ⊗ VB )ρ(VA† ⊗ VB† ).
Then for every ρ ∈ Dd0 ,d1 and every n ∈ N:
(a) ι(ρ) ∈ SdA ,dB ⇐⇒ ρ ∈ Sd0 ,d1 ;
(b) ι(ρ) ∈ PdA ,dB ⇐⇒ ρ ∈ Pd0 ,d1 , and hence ι(ρ) ∈ P̃dA ,dB ⇐⇒ ρ ∈ P̃d0 ,d1 ;
′(n)

′(n) 

′(n)

′(n)

(c) ι⊗n Sd0 ,d1 ∩ P̃d0 ,d1 ⊆ SdA ,dB ∩ P̃dA ,dB , where ι⊗n (X) := (VA⊗n ⊗ VB⊗n )X((VA† )⊗n ⊗ (VB† )⊗n ).
Moreover, every pair (dA , dB ) with dA , dB ≥ 2 and dA dB > 6 satisfies either (dA ≥ 3, dB ≥ 3),
(dA ≥ 2, dB ≥ 4), or (dA ≥ 4, dB ≥ 2).
Proof. For (a), if ρ = i pi |αi ⟩⟨αi |⊗|βi ⟩⟨βi | ∈ Sd0 ,d1 , then ι(ρ) = i pi |VA αi ⟩⟨VA αi |⊗|VB βi ⟩⟨VB βi |
P
belongs to SdA ,dB . Conversely, if ι(ρ) =
i pi |ai ⟩⟨ai | ⊗ |bi ⟩⟨bi | ∈ SdA ,dB with pi > 0, then
P
†
†
conjugating by VA ⊗ VB recovers ρ = i pi |VA† ai ⟩⟨VA† ai | ⊗ |VB† bi ⟩⟨VB† bi |. Since ι(ρ) is supported
on im(VA ) ⊗ im(VB ), each |ai ⟩ ⊗ |bi ⟩ ∈ im(VA ) ⊗ im(VB ), whence ∥VA† ai ∥ = ∥ai ∥ = 1 and
∥VB† bi ∥ = ∥bi ∥ = 1, showing ρ ∈ Sd0 ,d1 . For (b), partial transposition in any computational
basis extending the columns of VB yields ι(ρ)TB = (VA ⊗ VB∗ )ρTB (VA† ⊗ VBT ), which has the same
nonzero spectrum as ρTB . Part (c) follows from (a) and (b) since ι⊗n (τ ⊗n ) = ι(τ )⊗n for every
state τ . The final integer dichotomy is immediate: if min(dA , dB ) = 2 then dA dB > 6 gives
max(dA , dB ) ≥ 4, while otherwise min(dA , dB ) ≥ 3.
P

3

P

The Minimal 2 × 4 Construction: Binary Octahedral Slice Π2O

We construct an explicit two-dimensional affine slice Π2O ⊂ Herm1 (C2 ⊗ C4 ) invariant under the
spin- 21 ⊗ spin- 32 representation of the binary octahedral group 2O ⊂ SU(2) (which factors through
the octahedral group O ∼
= S4 of order 24 since −I ∈ 2O acts trivially on the tensor product), and
verify every hypothesis of Lemma 1 by exact polynomial identities.

3.1

Group decomposition and exact PPT hexagon

In the computational basis {|a, b⟩ : a ∈ {0, 1}, b ∈ {0, 1, 2, 3}} of C2 ⊗ C4 , consider the two local
unitary generators gz := diag(1, i) ⊗ diag(1, i, −1, −i) and gx := Rx,2 ⊗ Rx,4 (realizing the π/2
rotations about the z- and x-axes in spin- 12 ⊗ spin- 32 up to global phase), where
√
√

1√ −i 3 − 3
i
√
1 
−1
−i
− √3 

−i 3
Rx,4 := √  √
.

−i
−1
−i
3
2 2 − 3
√
√
i
− 3 −i 3
1


1
1 −i
Rx,2 := √
,
2 −i 1
!

(8)

Under G2O := ⟨gz , gx ⟩, the Hilbert space C2 ⊗ C4 decomposes into three mutually orthogonal
irreducible subspaces E ⊕ T2 ⊕ T1 of dimensions 2 + 3 + 3 = 8, spanned by the real orthonormal
bases
E:
T2 :
T1 :

|00⟩ + |13⟩
√
,
2
|00⟩ − |13⟩
√
,
2
|02⟩ − |11⟩
√
,
2

|02⟩ + |11⟩
√
,
2
√
3|01⟩ + |10⟩
,
2
√
|01⟩ − 3|10⟩
,
2

6

(9)
|03⟩ +

√

3|12⟩

,
2
√
3|03⟩ − |12⟩
.
2

(10)
(11)


Let PE , PT2 , PT1 be the corresponding orthogonal projectors (PE + PT2 + PT1 = I8 , Tr PE = 2,
Tr PT2 = Tr PT1 = 3). Direct matrix verification confirms gz Pα gz† = Pα and gx Pα gx† = Pα for
α ∈ {E, T2 , T1 }. The phase-adjusted generators gz , gx generate a 48-element local unitary matrix group G2O containing −I8 whose projective conjugation action on operators has order 24.
On the three invariant subspaces E, T2 , and T1 , the restricted eigenvalues of gz are {1, −1},
{1, i, −i}, and {−1, i, −i}, respectively: each spectrum is simple within its subspace, the restricted
gx matrices have nonzero off-diagonal entries connecting all gz -eigenvectors within each block
(ruling out proper nonzero invariant subspaces), and the distinct spectra distinguish T2 from
T1 . Hence E, T2 , and T1 are pairwise non-isomorphic irreducible representations of G2O (equivP
alently, |G12O | g∈G2O | Tr(g)|2 = 3), so by Schur’s lemma the commutant of G2O is precisely
span{PE , PT2 , PT1 }, and the G2O -twirl projects every state onto the slice Π2O defined below. Define the two-dimensional affine slice Π2O ⊂ Herm1 (C2 ⊗ C4 ) parametrized by (x, y) ∈ R2 (with
z := 1 − x − y):
x
y
1−x−y
ρ2×4 (x, y) := PE + PT2 +
PT1 .
(12)
2
3
3
Here ρ2×4 (x, y) ∈ D2×4 if and only if x ≥ 0, y ≥ 0, and x + y ≤ 1.
Proposition 1 (Exact PPT Hexagon in Π2O ). For every (x, y) ∈ R2 , the partial transpose
ρ2×4 (x, y)TB has exact characteristic polynomial
det λI8 − ρ2×4 (x, y)

TB 

1 − 2x
= λ−
4


2 

3 − 4y
λ−
12

3 

4x + 4y − 1
λ−
12

3

.

(13)

Hence the PPT region P2×4 ∩ Π2O is the closed rational hexagon
1
P2×4 ∩ Π2O = (x, y) ∈ R : 0 ≤ x ≤ ,
2


2

3
0≤y≤ ,
4

1
≤x+y ≤1 .
4


(14)

Proof. Direct symbolic expansion of the 8×8 matrix ρ2×4 (x, y)TB yields (13) identically in Q[x, y, λ]
(certified in verify_zero_float.py). Requiring ρ2×4 (x, y) ⪰ 0 and all three distinct roots of (13)
to be non-negative gives (14).

3.2

Exact one-parameter entanglement witness and irreducible ellipse

For every t ∈ R, define the G2O -invariant Hermitian operator
W2×4 (t) := 2t PE + t(t − 1) PT2 + (1 − t) PT1 .

(15)

We establish below that W2×4 (t) is block-positive throughout the closed interval t ∈ [0, 1/3] (at the
endpoint t = 0, W2×4 (0) = PT1 ⪰ 0) and acts as a genuine entanglement witness detecting PPT
entanglement along the open arc t ∈ (0, 1/3). For any unit vector |u⟩ ∈ C2 , let r = (rx , ry , rz ) ∈ S 2
be its Bloch vector (|u⟩⟨u| = 12 (I2 + rx σx + ry σy + rz σz ), rx2 + ry2 + rz2 = 1), let I4 (u) := rx4 + ry4 + rz4 ,
and define the 4 × 4 Hermitian partial contraction
B2×4 (u; t) := TrA (|u⟩⟨u| ⊗ I4 ) W2×4 (t) .

(16)


Proposition 2 (Block-Positivity of W2×4 (t) and Exact Boundary Ellipse).
(a) For every unit |u⟩ ∈ C2 with Bloch vector r = (rx , ry , rz ) ∈ S 2 and every t ∈ R,
det λI4 − 4B2×4 (u; t) = λ4 − e1 (t)λ3 + e2 (t)λ2 − e3 (t)λ + e4 (u; t),

(17)


where
e1 (t) = 2(3t2 − 2t + 3) = 6 t − 13

2

+ 16
3 ,

(18)

e2 (t) = 11t − 12t + 18t − 12t + 11 = 5(t − 1) + 6(t − 1) (t + 1) + 16t ,

(19)

e3 (t) = 2(t − 1)2 (t + 1)2 (3t2 − 2t + 3),

(20)

4

3

2

2

2

2

e4 (u; t) = 2t 3I4 (u) − 1 (3 − t)(1 − 3t)(t − 1) (t + 1) .
2


7

2

2

2

(21)


Consequently, W2×4 (t) is block-positive (B2×4 (u; t) ⪰ 0 for all u ∈ C2 ) for every t ∈ [0, 1/3],
so every separable state σ = ρ2×4 (x, y) ∈ S2×4 ∩ Π2O satisfies
Tr W2×4 (t) ρ2×4 (x, y) = 2tx + t(t − 1)y + (1 − t)(1 − x − y) ≥ 0


∀ t ∈ [0, 1/3].

(22)

√
(b) Let |u∗ ⟩ ∈ C2 be the unit vector with Bloch vector r∗ = (1, 1, 1)/ 3 (so I4 (u∗ ) = 1/3), and for
t ∈ [0, 1/3] define the nonzero vector |v(t)⟩ ∈ C4 by
√
√


3 t)
2(2 + √3 − √
(1 + i)(3 + 3) + ( 3 − 1)t


√ 
√
(23)
|v(t)⟩ := 
.


2i 3 −√(2 + 3)t √


(1 − i) (1 − 3) − (3 + 3)t
Then B2×4 (u∗ ; t)|v(t)⟩ = 0 identically, and the G2O -twirl of the pure product state |u∗ ⟩⟨u∗ | ⊗
|v(t)⟩⟨v(t)|/∥v(t)∥2 is the separable state ρ2×4 (x(t), y(t)) ∈ S2×4 ∩ Π2O with exact rational
coordinates
2t2
.
3t2 − 2t + 3

(24)

g2×4 (x, y) := 9x2 + 4xy + 4y 2 − 6x − 4y + 1 = (3x − 1)2 − 4y(1 − x − y)

(25)

x(t) =

(1 − t)2
,
3t2 − 2t + 3

y(t) =

2
,
2
3t − 2t + 3

z(t) =

(c) The irreducible real polynomial

defines a smooth ellipse (symmetric conic matrix determinant −16 ̸= 0, quadratic discriminant
−128 < 0). Its open arc U2×4 := {(x(t), y(t)) : t ∈ (0, 1/3)} lies strictly inside int(P2×4 ∩ Π2O )
and separates S2×4 ∩ Π2O from P̃2×4 ∩ Π2O : every point (x, y) near U2×4 with g2×4 (x, y) > 0
lies in P̃2×4 ∩ Π2O and is detected by W2×4 (t∗ ) at t∗ = (1 − 3x)/(2y) ∈ (0, 1/3).
(d) The rational point Pint := (4/9, 1/2) lies on Zreg (g2×4 ) with ∇g2×4 (4/9, 1/2) = (4, 16/9) ̸=
(0, 0), and belongs to int(S2×4 ∩ Π2O ).
Proof. For (a), direct polynomial expansion of det(λI4 − 4B2×4 (u; t)) modulo rx2 + ry2 + rz2 − 1
gives (17) with zero remainder (certified symbolically in verify_zero_float.py). By (18) to (20),
e1 (t) > 0, e2 (t) > 0, and e3 (t) ≥ 0 for all t ∈ R. Moreover, the algebraic identity
3(rx4 + ry4 + rz4 ) − (rx2 + ry2 + rz2 )2
= (rx2 − ry2 )2 + (ry2 − rz2 )2 + (rz2 − rx2 )2 ≥ 0
yields 3I4 (u) − 1 ≥ 0 on S 2 . Hence e4 (u; t) ≥ 0 for every t ∈ [0, 1/3] (formalized as Theorem e4_2x4_nonneg in SeparableDichotomy.lean). Because 4B2×4 (u; t) is Hermitian, all four
roots of (17) are real; evaluating (17) at any λ < 0 gives a strictly positive sum, so no negative
eigenvalue can exist. Thus W2×4 (t) is block-positive on [0, 1/3], proving (22).
For (b), direct symbolic substitution confirms B2×4 (u∗ ; t)|v(t)⟩ = 0 and shows that for σ(t) :=
|u∗ ⟩⟨u∗ | ⊗ |v(t)⟩⟨v(t)|/∥v(t)∥2 , the weights Tr(Pα σ(t)) (α ∈ {E, T2 , T1 }) equal (24). Because G2O
acts by local unitaries with commutant span{PE , PT2 , PT1 }, twirling σ(t) preserves separability
and produces ρ2×4 (x(t), y(t)) ∈ S2×4 ∩ Π2O .
For (c), the symmetric 3×3 conic matrix of g2×4 has determinant −16 ̸= 0, so g2×4 is irreducible
over C (and hence over R) and smooth everywhere on its real locus. Substituting (24) into (25)
gives g2×4 (x(t), y(t)) = 0 identically. Along t ∈ (0, 1/3), writing D(t) := 3t2 − 2t + 3 > 0, the exact
identities
1−2x(t) =

(1 + t)2
> 0,
D(t)

3−4y(t) =

(1 − 3t)2
> 0,
D(t)
8

4x(t)+4y(t)−1 =

(3 − t)2
> 0, (26)
D(t)


(a) Full 2O-invariant slice Π2O in ℂ 2 ⊗ ℂ 4

0.8
0.7

0.74

0.5
Pint = ( 49 , 12 )

0.4

y = Tr(PT2 ρ)

0.6
y = Tr(PT2 ρ)

(b) Zoom on ̃2 × 4 ∩ Π2O and n = 2 certificate

0.76

∈ int()

0.3
PPT hexagon 2 × 4 ∩ Π2O
Basis product hull ⊂ 2 × 4 ∩ Π2O
PPT entangled crescent 2̃ × 4 ∩ Π2O
Irreducible ellipse g2 × 4(x, y) = 0
Certified boundary arc t ∈ (0, 13 )

0.2
0.1
0.0
0.0

0.1

0.2

0.72
0.70
PPT entangled crescent
Separable boundary g2 × 4 = 0
PPT boundary ∂
n = 2 cert. PPT states (ρ1, ρ2, ρ3)
n = 2 cert. curve product states

0.68

0.3

0.4

x = Tr(PEρ)

0.66

0.5

0.175 0.200 0.225 0.250 0.275 0.300 0.325
x = Tr(PEρ)

Figure 1: The octahedral-invariant two-dimensional slice Π2O in C2 ⊗C4 . (a) The exact rational PPT
hexagon P2×4 ∩ Π2O , the separable parallelogram spanned by the four computational-basis product
states, the irreducible boundary ellipse g2×4 (x, y) = 0 separating the PPT entangled crescent along
t ∈ (0, 1/3), and the smooth interior crossing point Pint = (4/9, 1/2) ∈ int(S2×4 ∩ Π2O ). (b) Zoom
on P̃2×4 ∩ Π2O showing the three PPT entangled states and three boundary-curve separable states
(twirls of pure product states) of the exact rational-coordinate n = 2 intersection certificate of
Theorem 3(c).
together with x(t), y(t), z(t) > 0, confirm that U2×4 ⊂ int(P2×4 ∩ Π2O ) (joining the boundary
tangency points Q1 = (1/3, 2/3) at t = 0 and Q2 = (1/6, 3/4) at t = 1/3). Rearranging (22) as a
quadratic in t gives Tr(W2×4 (t)ρ2×4 (x, y)) = yt2 + (3x − 1)t + (1 − x − y), whose minimum over
t ∈ R is attained at t∗ = (1 − 3x)/(2y) with value
Tr W2×4 (t∗ ) ρ2×4 (x, y) = −


(3x − 1)2 − 4y(1 − x − y)
g2×4 (x, y)
=−
.
4y
4y

Near any point q = (x(t0 ), y(t0 )) ∈ U2×4 with t0 ∈ (0, 1/3), we have t∗ = (1 − 3x)/(2y) ∈ (0, 1/3)
by continuity (since (1 − 3x(t0 ))/(2y(t0 )) = t0 ). Along the outward normal qτ := q + τ ∇g2×4 (q),
every sufficiently small τ > 0 satisfies qτ ∈ int(P2×4 ∩ Π2O ), g2×4 (qτ ) > 0, and t∗ (qτ ) ∈ (0, 1/3),
hence Tr(W2×4 (t∗ (qτ ))ρ2×4 (qτ )) < 0 and qτ ∈ (P̃2×4 ∩ Π2O ) \ Z(g2×4 ). In particular, U2×4 ⊂
∂(S2×4 ∩ Π2O ). On the separable side, the quadratic part 9u2 + 4uv + 4v 2 of g2×4 is strictly positive
definite, so g2×4 is strictly convex on R2 . For any sufficiently small δ > 0, the chord midpoint
mδ := 12 (x(t0 − δ), y(t0 − δ)) + (x(t0 + δ), y(t0 + δ)) belongs to S2×4 ∩ Π2O by convexity, converges
to q as δ → 0+ , and satisfies g2×4 (mδ ) < 0, hence mδ ∈ (S2×4 ∩ Π2O ) \ Z(g2×4 ). Thus U2×4 satisfies
hypothesis (i) of Lemma 1.
For (d), direct evaluation gives g2×4 (4/9, 1/2) = 0 and ∇g2×4 (4/9, 1/2) = (4, 16/9) ̸= (0, 0).
Computing Tr(PE |a, b⟩⟨a, b|) and Tr(PT2 |a, b⟩⟨a, b|) on four computational-basis product states
gives the four separable points in Π2O :
|0, 0⟩ 7→

1 1

,

2 2

,

|0, 2⟩ 7→

1

2


,0 ,

|0, 1⟩ 7→ 0,

3
,
4


|0, 3⟩ 7→ 0,

1
.
4

(27)

These four vertices form a non-degenerate parallelogram in S2×4 ∩ Π2O , and
4 1

,

9 2

=

31  1 1 
1 1 
3  3
1  1
,
+
,0 +
0,
+
0,
36 2 2
36 2
36
4
36
4

is a strictly positive convex combination of all four vertices, hence Pint ∈ int(S2×4 ∩ Π2O ).

9

(28)


4

The Minimal 3 × 3 Construction: Local-Clifford Slice Π3×3

We now construct an explicit two-dimensional Bell-diagonal slice Π3×3 ⊂ Herm1 (C3 ⊗ C3 ) inside
the qutrit magic simplex [6] and certify its curved separable boundary with an exact five-seed
rationally weighted Hermitian sum-of-squares identity over Q(s).

4.1

Order-36 local-Clifford symmetry and exact PPT region

√
Let ω := (−1 + i 3)/2 = e2πi/3 and define the nine two-qutrit Bell states
2
1 X
|Ωk,l ⟩ := √
ω jk |j, j + l mod 3⟩
3 j=0

(k, l ∈ Z3 ),

(29)

with rank-1 projectors Pk,l := |Ωk,l ⟩⟨Ωk,l |. Let G3×3 := ⟨X ⊗ X ∗ , Z ⊗ Z ∗ , F ⊗ F ∗ ⟩ ⊂ U(9) be the
finite local-Clifford matrix group whose projective conjugation image in PU(9) has order 36, where
0 0 1


X := 1 0 0 ,
0 1 0




1 1
1
1 

F := √ 1 ω ω 2  .
3 1 ω2 ω


Z := diag(1, ω, ω 2 ),



(30)

Under conjugation by G3×3 , the nine Bell projectors partition into three orbits:
R0 := P0,0 ,

R1 := P1,0 + P0,1 + P2,0 + P0,2 ,

R2 := P1,1 + P2,1 + P2,2 + P1,2 .

(31)

All three matrices R0 , R1 , R2 have purely real rational entries, satisfy R0 + R1 + R2 = I9 with ranks
(1, 4, 4), and commute with X ⊗ X ∗ , Z ⊗ Z ∗ , and F ⊗ F ∗ . Moreover, X ⊗ X ∗ |Ωk,l ⟩ = ω −k |Ωk,l ⟩ and
Z⊗Z ∗ |Ωk,l ⟩ = ω −l |Ωk,l ⟩ have pairwise distinct characters on the nine Bell states, so ⟨X ⊗X ∗ , Z⊗Z ∗ ⟩
projects onto the Bell-diagonal algebra span{Pk,l }, and averaging over F ⊗ F ∗ projects onto
span{R0 , R1 , R2 }. Hence the G3×3 -twirl projects every state onto the two-dimensional affine slice
Π3×3 ⊂ Herm1 (C3 ⊗ C3 ) defined by
y
1−x−y
ρ3×3 (x, y) := xR0 + R1 +
R2 ,
4
4

(32)

which lies in D3×3 if and only if x ≥ 0, y ≥ 0, and x + y ≤ 1. Notice that the maximally mixed
state is µ := I9 /9 = ρ3×3 (1/9, 4/9).
Proposition 3 (Exact PPT Region in Π3×3 ). For every (x, y) ∈ R2 , the partial transpose
ρ3×3 (x, y)TB has exact characteristic polynomial
det λI9 − ρ3×3 (x, y)

TB 

1 − 3x
= λ−
6


Consequently, ρ3×3 (x, y) ∈ P3×3
6x − 6y 2 + 6y − 1 ≥ 0.

3

3x + 1
3x2 − 6xy + 6x − 6y 2 + 6y − 1
λ −
λ+
6
72
2

!3

.
(33)

if and only if x ≥ 0, y ≥ 0, x + y ≤ 1, x ≤ 1/3, and 3x2 − 6xy +

Proof. Direct symbolic expansion of the 9×9 matrix ρ3×3 (x, y)TB yields (33) identically in Q[x, y, λ]
(certified in verify_zero_float.py). Since 3x+1
> 0 for all x ≥ 0, both real roots of the quadratic
6
factor are non-negative if and only if its constant term is non-negative.

4.2

Exact five-seed rationally weighted Hermitian SOS witness and irreducible
parabola

For every s ∈ R, define the G3×3 -invariant Hermitian operator
W3×3 (s) := (1 − s)2 R0 − s(1 − s)R1 + s(s + 3)R2 ,
10

(34)


and for any vector u = (u0 , u1 , u2 )T ∈ C3 , define its 3 × 3 Hermitian partial contraction
B3×3 (u; s) := TrA (|u⟩⟨u| ⊗ I3 ) W3×3 (s) .

(35)


We prove below that W3×3 (s) is block-positive on the closed interval s ∈ [1/4, 27/100] and detects
PPT entanglement strictly along the open arc s ∈ (1/4, 27/100).
Proposition 4 (Exact Five-Seed Rationally Weighted SOS Block-Positivity of W3×3 (s) and
Boundary Parabola).
(a) For every u = (u0 , u1 , u2 )T ∈ C3 and every s ∈ R, the first two elementary symmetric
polynomials of the real eigenvalues of B3×3 (u; s) satisfy the exact identities
(3s + 1)2
∥u∥2 ,
3

s(27s3 + 36s2 + 27s − 2)
e2 B3×3 (u; s) =
∥u∥4
9
2
4s(1 − 3s) X
8s(1 − 3s)
2
+
⟨u|X|u⟩ .
|uj |4 +
3
9
j=0
e1 B3×3 (u; s) =

(36)


(37)

Moreover, writing u[0] := u and u[1] := ū (so the conjugation index ϵ ∈ {0, 1} always carries
multiplicity 2, including when u ∈ R3 ), there exist five explicit seed bidegree-(2, 2) polynomials
√
(1)
(0)
(1)
−
Q+
00 (u; s), Q00 (u), Q10 (u; s), Q11 (u; s), Q11 (u; s) in (u, ū) with coefficients in Q( 3, i)[s]
(listed verbatim in Appendix A) such that the exact 26-term orbit-averaged Hermitian sum-ofsquares identity
−
2
2
∥u∥2 det B3×3 (u; s) = c+ (s) |Q+
00 (u; s)| + c− (s) |Q00 (u)|


+

3
X 
1X
2
(1)
c10 (s) Q10 (F k u[ϵ] ; s)
2 k=0 ϵ∈{0,1}
(0)

2

(1)

+ c11,0 (s) Q11 (F k u[ϵ] ; s) + c11,1 (s) Q11 (F k u[ϵ] ; s)

2


(38)

holds identically in Q(s)[u0 , u1 , u2 , ū0 , ū1 , ū2 ], where the weights lie in Q(s) with D(s) :=
81s4 − 396s3 + 270s2 − 316s + 105 and
s(6s2 + 3s − 1)
4s(27s3 − 105s2 + 9s + 5)
,
c− (s) =
,
162(3s + 1)
81(3s + 1)
s(9s − 1)(3s2 + 6s − 1)
c10 (s) =
,
36(3s + 1)
s(1 − 3s)(103 − 57s + 45s2 − 27s3 )
c11,0 (s) =
,
432 D(s)
s(−81s4 − 540s3 − 54s2 + 516s − 97)
c11,1 (s) =
.
432 D(s)
c+ (s) =

(39)

Every numerator and denominator polynomial in (39), together with 27s3 + 36s2 + 27s − 2 in
(37), has strictly positive Bernstein coefficients on [1/4, 27/100]. Consequently, B3×3 (u; s) ⪰ 0
for all u ∈ C3 and all s ∈ [1/4, 27/100], so every separable state ρ3×3 (x, y) ∈ S3×3 ∩ Π3×3
satisfies
Tr W3×3 (s) ρ3×3 (x, y) = (1 − s)2 x − s(1 − s)y + s(s + 3)(1 − x − y) ≥ 0


for all s ∈ [1/4, 27/100].

11

(40)


(b) For every s ∈ [−1/2, 1/2] (where 1 − 3s2 > 0), define the unit vector |u(s)⟩ ∈ C3 by
|u(s)⟩ :=

r

1 + s s + i (1 − 3s2 )/2 s + i (1 − 3s2 )/2
p
p
,
,
2
2(1 + s)
2(1 + s)
p

p

!T

.

(41)

Then the G3×3 -twirl of the pure product state |u(s)⟩⟨u(s)| ⊗ |u(s)⟩⟨u(s)| is the separable state
ρ3×3 (x(s), y(s)) ∈ S3×3 ∩ Π3×3 with
x(s) = s2 ,

y(s) =

3 s 5 2
+ − s ,
4 2 4

z(s) =

1 s 1 2 (1 − s)2
− + s =
,
4 2 4
4

(42)

and satisfies Tr W3×3 (s) ρ3×3 (x(s), y(s)) = 0.


(c) The irreducible real parabola
g3×3 (x, y) := (5x + 4y − 3)2 − 4x

(43)

is smooth everywhere (symmetric conic matrix determinant −64 ̸= 0). Its open arc U3×3 :=
{(x(s), y(s)) : s ∈ (1/4, 27/100)} lies strictly inside int(P3×3 ∩Π3×3 ) and separates S3×3 ∩Π3×3
from P̃3×3 ∩ Π3×3 .
(d) The maximally mixed state µ = I9 /9 = (1/9, 4/9) lies on Zreg (g3×3 ) with ∇g3×3 (1/9, 4/9) =
(−32/3, −16/3) ̸= (0, 0), and belongs to int(S3×3 ∩ Π3×3 ).
Proof. For (a), identities (36), (37), and all 75 monomial coefficients of (38) in the Z3 -chargezero bidegree-(4, 4) space hold identically over Q(s) (certified with zero remainder in verify_
zero_float.py). Writing s = (25u + 27v)/(100(u + v)) with u, v ≥ 0 and u + v > 0, every
cleared-denominator homogeneous expansion of all nine polynomial factors in (37) and (39) has
strictly positive integer coefficients (listed in Appendix A and formally proved as bernstein_3x3_
all_nine_positive in SeparableDichotomy.lean). Hence on s ∈ [1/4, 27/100] all five weights
c+ (s), c− (s), c10 (s), c11,0 (s), and c11,1 (s) are strictly positive, so (38) implies det(B3×3 (u; s)) ≥ 0 for
every nonzero u ∈ C3 . Simultaneously, (36) and (37) give e1 (B3×3 (u; s)) > 0 and e2 (B3×3 (u; s)) > 0
for all u ̸= 0. Since B3×3 (u; s) is Hermitian, its three real eigenvalues satisfy λ3 −e1 λ2 +e2 λ−det B =
0; evaluating at any λ < 0 yields a strictly negative value, so no negative eigenvalue can exist.
Thus B3×3 (u; s) ⪰ 0 for all u ∈ C3 and all s ∈ [1/4, 27/100].
For (b), setting τ (s) := |u(s)⟩⟨u(s)|⊗2 , direct algebraic reduction modulo q 2 = (1 − 3s2 )/2
verifies ∥u(s)∥2 = 1, Tr(R0 τ (s)) = s2 , Tr(R1 τ (s)) = 34 + 2s − 54 s2 , and Tr(W3×3 (s)τ (s)) = 0.
Because G3×3 acts by local unitaries with commutant span{R0 , R1 , R2 }, twirling τ (s) yields
ρ3×3 (x(s), y(s)) ∈ S3×3 ∩ Π3×3 .
For (c), the symmetric conic matrix of g3×3 (x, y) = 25x2 + 40xy + 16y 2 − 34x − 24y + 9 has
determinant −64 ̸= 0, so g3×3 is irreducible over C (hence over R) and smooth everywhere. Direct
substitution confirms g3×3 (x(s), y(s)) = 0 identically. Along s ∈ [1/4, 27/100], Proposition 3 gives
the exact PPT margins
1 − 3x(s)
1 − 3s2
=
> 0,
6
6
3x(s)2 − 6x(s)y(s) + 6x(s) − 6y(s)2 + 6y(s) − 1
(3s2 + 6s − 1)2
=
> 0,
72
576

(44)

together with x(s), y(s), z(s) > 0, showing U3×3 ⊂ int(P3×3 ∩ Π3×3 ). Expanding (40) in powers of
s gives the exact monic quadratic
5x + 4y − 3
Tr W3×3 (s) ρ3×3 (x, y) = s + (3 − 5x − 4y)s + x = s −
2


2

2

−

g3×3 (x, y)
.
4

(45)

At any point q = (x(s0 ), y(s0 )) ∈ U3×3 with s0 ∈ (1/4, 27/100), the vertex s∗ := (5x + 4y − 3)/2
equals s0 ∈ (1/4, 27/100). Along the outward normal qτ := q + τ ∇g3×3 (q), every sufficiently
12


(a) Full G3 × 3-invariant slice Π3 × 3 in ℂ 3 ⊗ ℂ 3

27 ]
(b) Zoom on SOS-certified boundary arc s ∈ [ 14 , 100

0.8

0.815

0.7

0.810

= Tr(R1ρ)

0.6
0.5
0.4

μ = I9/9 = ( 19 , 49 ) ∈ int()

PPT region 3 × 3 ∩ Π3 × 3
Product hull conv(Q1, … , Q4) ⊂ 
SOS-certified PPT entangled region
Irreducible parabola g3 × 3(x, y) = 0
Parabola arc s ∈ (smin , 13 )
27 ]
Exact 5-term SOS arc s ∈ [ 14 , 100

0.3
0.2
0.1

y

y

= Tr(R1ρ)

0.9

0.00

0.05

0.10

0.15
x

0.20

0.25

= Tr(R0ρ)

0.30

0.805
0.800
0.795

s

= 14

Upper PPT boundary ∂3 × 3
27 strip
s = 100
Certified PPT entangled
27 ]
Exact 5-term SOS arc s ∈ [ 14 , 100

0.790

0.35

0.060

0.065
x

0.070

= Tr(R0ρ)

0.075

0.080

Figure 2: The G3×3 -invariant two-dimensional slice Π3×3 in C3 ⊗ C3 . (a) The exact PPT region
P3×3 ∩Π3×3 , the separable quadrilateral conv(Q1 , Q2 , Q3 , Q4 ), the irreducible parabola g3×3 (x, y) =
0 passing directly through the maximally mixed state µ = I9 /9 = (1/9, 4/9) ∈ int(S3×3 ∩ Π3×3 ),
and the exact five-seed SOS arc s ∈ [1/4, 27/100]. (b) Zoom on the certified arc s ∈ [1/4, 27/100]
showing the strict PPT entangled strip between g3×3 = 0 and ∂P3×3 .
small τ > 0 satisfies qτ ∈ int(P3×3 ∩ Π3×3 ), g3×3 (qτ ) > 0, and s∗ (qτ ) ∈ (1/4, 27/100), so
Tr(W3×3 (s∗ (qτ ))ρ3×3 (qτ )) = −g3×3 (qτ )/4 < 0 and qτ ∈ (P̃3×3 ∩ Π3×3 ) \ Z(g3×3 ). In particular, U3×3 ⊂ ∂(S3×3 ∩ Π3×3 ). On the separable side, since 5x(s) + 4y(s) − 3 = 2s and x(s) = s2 , for
any sufficiently small δ > 0 the chord midpoint mδ := 12 (x(s0 −δ), y(s0 −δ))+(x(s0 +δ), y(s0 +δ))
belongs to S3×3 ∩ Π3×3 by convexity, converges to q as δ → 0+ , and satisfies
g3×3 (mδ ) = (2s0 )2 − 2 (s0 − δ)2 + (s0 + δ)2 = −4δ 2 < 0,


so mδ ∈ (S3×3 ∩ Π3×3 ) \ Z(g3×3 ). Thus U3×3 satisfies hypothesis (i) of Lemma 1.
For (d), direct evaluation gives g3×3 (1/9, 4/9) = 0 and ∇g3×3 (1/9, 4/9) = (−32/3, −16/3) ̸=
(0, 0). Computing Tr(R0 σ) and Tr(R1 σ) on four explicit pure product states (namely |0, 0⟩, |0, 1⟩,
|u(0)⟩⊗2 , and |u(−1/2)⟩⊗2 ) gives four separable points in Π3×3 :
Q1 =

1 2

,

3 3


Q2 = 0,

,

1
,
3


Q3 = 0,

3
,
4

Q4 =

1

3
.
4 16
,

(46)

Here Q3 and Q4 lie strictly on opposite sides of the line through Q1 and Q2 , so conv(Q1 , Q2 , Q3 , Q4 )
is a non-degenerate convex quadrilateral in S3×3 ∩ Π3×3 , and
1 4

,

9 9

=

11
28
19
20
Q1 + Q2 + Q3 + Q4
78
78
78
78

(47)

is a strictly positive convex combination of all four vertices, proving µ ∈ int(S3×3 ∩ Π3×3 ).

5

Proofs of Theorems 1, 2, 3, and 4

Proof of Theorem 1. If dA dB ≤ 6 (so (dA , dB ) ∈ {(2, 2), (2, 3), (3, 2)}), the Peres and Horodecki
theorem [2, 3] gives SdA ,dB = PdA ,dB . By Sylvester’s criterion for positive semidefiniteness, a
Hermitian matrix M ∈ Herm(CD ) satisfies M ⪰ 0 if and only if all 2D − 1 principal minors of M
are non-negative. Applying this to ρ and ρTB yields a finite family of 2(2dA dB − 1) real polynomials
on Herm1 (CdA ⊗ CdB ) cutting out SdA ,dB . Thus SdA ,dB is basic closed semialgebraic.

13


Conversely, suppose dA dB > 6 and suppose toward a contradiction that there exist finitely many
real polynomials f1 , . . . , fK on Herm1 (CdA ⊗ CdB ) satisfying (3). By Lemma 2 (after swapping
parties A ↔ B if dA ≥ 4 and dB = 2), there is a real-linear affine embedding ι from either
Herm1 (C2 ⊗ C4 ) or Herm1 (C3 ⊗ C3 ) into Herm1 (CdA ⊗ CdB ) preserving both S and P. Composing
f1 , . . . , fK with ι and with the affine parametrization (x, y) 7→ ρ(x, y) of Π2O (in the (2, 4) case)
or Π3×3 (in the (3, 3) case) produces finitely many bivariate polynomials f˜1 , . . . , f˜K ∈ R[x, y]
such that f˜j ≥ 0 on C := S ∩ Π for all j and min1≤j≤K f˜j < 0 on P \ C = P̃ ∩ Π, where
P := P ∩ Π. By Proposition 2 (for 2 × 4) or Proposition 4 (for 3 × 3), the closed set C ⊂ P
and the irreducible conic g satisfy hypotheses (i) and (ii) of Lemma 1. Lemma 1(a) yields an
immediate contradiction. Since SdA ,dB ⊂ PdA ,dB , any basic closed semialgebraic representation
of SdA ,dB in Herm1 (CdA ⊗ CdB ) would in particular satisfy (3), so SdA ,dB is not basic closed
semialgebraic. This directly refutes Conjecture 4 of Chen and Ðoković [11]. Moreover, if the
separable cone KSdA ,dB = {tρ : t ≥ 0, ρ ∈ SdA ,dB } were cut out in Herm(CdA ⊗ CdB ) by finitely
many homogeneous (invariant) polynomial inequalities fj (X) ≥ 0, then restricting f1 , . . . , fK to
the trace-one hyperplane Herm1 (CdA ⊗ CdB ) would yield a basic closed semialgebraic description
of SdA ,dB , refuting Conjecture 5 of [11] as well.
Proof of Theorem 2. For each j ∈ {1, . . . , K} and each Hermitian operator Wj on (CdA ⊗ CdB )⊗nj ,
the map fj (ρ) := Tr(Wj ρ⊗nj ) is a real polynomial of degree at most nj on Herm1 (CdA ⊗ CdB ).
Conditions (4) and (5) assert precisely that fj ≥ 0 on SAB for all j while min1≤j≤K fj < 0 on
P̃AB = PAB \SAB , i.e., (3). This contradicts Theorem 1. Hence Conjecture II holds unconditionally
for all dA , dB ≥ 2 with dA dB > 6 and all finite copy tuples (n1 , . . . , nK ).
For Conjecture I, recall from [9, 10, 12] that a fixed n-copy MDI-EW protocol is specified by a
finite set of trusted input states {τs , ωt }, a fixed local measurement implementation, and real weights
P
βs,t , defining a linear payoff functional I(ρ⊗n ) = s,t βs,t P (b=1|τs , ωt ; ρ⊗n ) = Tr(WMDI ρ⊗n ) for a
fixed Hermitian operator WMDI on (HA ⊗ HB )⊗n satisfying I(σ ⊗n ) ≥ 0 for all σ ∈ SAB . Thus any
fixed finite family of MDI-EWs (∃W1 , . . . , WK ∀ρ ∈ P̃AB ∃j, even allowing arbitrary finite copy
counts n1 , . . . , nK ≥ 1) induces a finite family of Hermitian multi-copy witnesses satisfying (4)
and (5), which is impossible by the first part of the theorem. (We note that this fixed-operator
quantifier order is distinct from adaptive or state-dependent MDI protocols in which a different
measurement implementation, and hence a different effective witness operator, may be chosen for
each state ρ.)
Proof of Theorem 3. Part (a). By Lemma 2(c) (and party swap if dA ≥ 4, dB = 2), it suffices to
′(n)
′(n)
prove SAB ∩ P̃AB ̸= ∅ for the two minimal dimensions (2, 4) and (3, 3). Let Π be Π2O (for 2 × 4) or
Π3×3 (for 3×3), with coordinate map (x, y) 7→ ρ(x, y) = ρ0 +xA+yB, C := {(x, y) ∈ R2 : ρ(x, y) ∈
SAB }, and P \ C := {(x, y) ∈ R2 : ρ(x, y) ∈ P̃AB }. Fix n ∈ N, let Nn := n+2
− 1, and consider
2
the Veronese map vn : R2 → RNn listing all nonconstant monomials xi y j with 1 ≤ i + j ≤ n. Set
An := conv vn (C) ⊂ RNn ,


Bn := conv vn (P \ C) ⊂ RNn .


Both An and Bn are nonempty convex subsets of RNn . Suppose toward a contradiction that
An ∩Bn = ∅. By the finite-dimensional separating hyperplane theorem for disjoint nonempty convex
sets in RNn (which requires no closedness hypothesis), there exist a nonzero vector c ∈ RNn \ {0}
and a scalar c0 ∈ R such that c0 + c · w ≥ 0 for all w ∈ An and c0 + c · w ≤ 0 for all w ∈ Bn .
Then f (x, y) := c0 + c · vn (x, y) ∈ R[x, y] is a nonconstant (hence nonzero) polynomial of degree
at most n satisfying f (p) ≥ 0 for all p ∈ C and f (p) ≤ 0 for all p ∈ P \ C. By Proposition 2 or
Proposition 4, this contradicts Lemma 1(b). Therefore An ∩ Bn ̸= ∅: there exist finite convex
P
P
combinations kα=1 pα vn (xα , yα ) = ℓr=1 qr vn (ur , wr ) with (xα , yα ) ∈ P \ C and (ur , wr ) ∈ C.
Because ρ(x, y)⊗n = (ρ0 + xA + yB)⊗n expands as a fixed affine-linear combination of the
coordinates of vn (x, y) with matrix coefficients, matching all moments of degree at most n yields
k
X
α=1

pα ρ(xα , yα )⊗n =

ℓ
X

′(n)

′(n)

qr ρ(ur , wr )⊗n ∈ SAB ∩ P̃AB .

r=1

14


Part (b). Suppose toward a contradiction that n ≥ 2 and there exist ρ1 , ρ2 ∈ P̃AB , p ∈ [0, 1],
P
σ1 , . . . , σm ∈ SAB , and p1 , . . . , pm > 0 with m
r=1 pr = 1 such that
⊗n
p ρ⊗n
1 + (1 − p) ρ2 =

m
X

pr σr⊗n .

(48)

r=1

Taking the partial trace over the last n − 2 copies yields the n = 2 identity p ρ⊗2
− p) ρ⊗2
1 + (1
2 =
Pm
Pm
⊗2
.
Taking
a
further
partial
trace
over
the
second
copy
gives
pρ
+(1−p)ρ
=
p
σ
p
1
2
r=1 r r
r=1 r σr ∈
SAB by convexity of SAB . Since ρ1 , ρ2 ∈
/ SAB , we must have p ∈ (0, 1) and ρ1 ̸= ρ2 .
Consider the one-dimensional affine line ℓ := {(1 − t)ρ1 + tρ2 : t ∈ R} ⊂ Herm1 (CdA ⊗ CdB ).
For every Hermitian operator H ∈ Herm(CdA ⊗ CdB ) satisfying Tr(Hρ1 ) = Tr(Hρ2 ) = 0, applying
Tr((H ⊗ H) · ) to the n = 2 identity gives
0 = p Tr(Hρ1 )

2

2

+ (1 − p) Tr(Hρ2 )

=

m
X

2

pr Tr(Hσr ) .

r=1

Since every pr > 0, we deduce Tr(Hσr ) = 0 for every r ∈ {1, . . . , m} and every H orthogonal to
span{ρ1 , ρ2 }. Hence every σr lies in span{ρ1 , ρ2 } ∩ Herm1 = ℓ, so there exist t1 , . . . , tm ∈ R such
that σr = (1 − tr )ρ1 + tr ρ2 for each r. Define I := {t ∈ R : (1 − t)ρ1 + tρ2 ∈ SAB }. Because SAB
is convex and ρ1 , ρ2 ∈
/ SAB , the set I is a convex subset of R \ {0, 1}, so I is contained in one of
the three open intervals (−∞, 0), (0, 1), or (1, +∞).
Now choose a Hermitian operator L with Tr(Lρ1 ) = 0 and Tr(Lρ2 ) = 1 (which exists since
ρ1 ̸= ρ2 and Tr(ρ1 ) = Tr(ρ2 ) = 1). Then Tr(Lσr ) = tr . Applying Tr(L · ) to the one-copy identity
and Tr((L ⊗ L) · ) to the two-copy identity yields
m
X

pr tr = 1 − p ∈ (0, 1),

r=1

m
X

pr t2r = 1 − p.

(49)

r=1

Because the convex average m
r=1 pr tr lies in (0, 1), the convex set I ∋ t1 , . . . , tm cannot lie in
(−∞, 0) or (1, +∞); therefore I ⊆ (0, 1), so 0 < tr < 1 for every r ∈ {1, . . . , m}. Consequently
t2r < tr for every r, whence
P

1−p=

m
X

pr t2r <

r=1

m
X

pr tr = 1 − p,

r=1

a contradiction (formalized in two_state_impossibility_core of SeparableDichotomy.lean).
Part (c). In the 2 × 4 slice Π2O , the explicit exact rational-coordinate certificate listed in
Appendix A (Table 3) exhibits three points (xα , yα ) ∈ Q2 with ρα = ρ2×4 (xα , yα ) ∈ P̃
√2×4 ∩Π2O (each
strictly inside the PPT hexagon (14), with computational-basis matrix entries in Q( 3), and strictly
witnessed by Tr(W2×4 (tα )ρα ) < 0 for tα ∈ {1/30, 1/6, 3/10}), four separable points (ur , wr ) ∈ Q2
(twirls of explicit pure product states) in S2×4 ∩Π2O , and strictly positive rational weights p1 , p2 , p3 ∈
Q and q1 , q2 , q3 , q4 ∈ Q summing to 1 whose five nonconstant degree-≤ 2 moments (x, y, x2 , xy, y 2 )
match identically in Q (certified in verify_zero_float.py and SeparableDichotomy.lean).
Embedding into any (dA , dB ) with dA ≥ 2, dB ≥ 4 (or dA ≥ 4, dB ≥ 2 via party swap) via
Lemma 2(c) yields kmin (2) ≤ 3, which combined with part (b) gives kmin (2) = 3.
Proof of Theorem 4. Regard Φ2 (ρ) across the bipartition A1 A2 | B1 B2 , where HA1 A2 = CdA ⊗ CdA
and HB1 B2 = CdB ⊗CdB . By construction, Φ2 (ρ) commutes with U ⊗2 ⊗V ⊗2 for all (U, V ) ∈ U(dA )×
U(dB ). By Schur and Weyl duality on two tensor factors, the commutant of {U ⊗2 : U ∈ U(d)}
on Cd ⊗ Cd is the two-dimensional abelian algebra span{Π+ , Π− }, where Π± := 12 (I ± F) are the
orthogonal projectors onto the symmetric and antisymmetric subspaces (F denoting the swap
operator). Taking the tensor product across A1 A2 | B1 B2 , the commutant of {U ⊗2 ⊗ V ⊗2 } is
the four-dimensional abelian algebra span{ΠϵA ⊗ ΠηB : ϵ, η ∈ {+, −}}. Since the four projectors
15


ΠϵA ⊗ ΠηB are mutually orthogonal and sum to the identity, and since Φ2 is trace-preserving and
preserves the four invariant projections, we have
ΠηB
ΠϵA
⊗
Φ2 (ρ) =
λϵ,η (ρ)
,
Tr(ΠϵA ) Tr(ΠηB )
ϵ,η∈{+,−}
X

λϵ,η (ρ) := Tr (ΠϵA ⊗ ΠηB ) ρ⊗2 .


(50)

Because ρ⊗2 ⪰ 0 and ΠϵA ⊗ ΠηB ⪰ 0, every weight satisfies λϵ,η (ρ) ≥ 0, and ϵ,η λϵ,η (ρ) = Tr(ρ⊗2 ) =
1. Moreover, each normalized projector ΠϵA / Tr(ΠϵA ) is a valid density matrix on HA1 A2 and each
ΠηB / Tr(ΠηB ) is a valid density matrix on HB1 B2 . Therefore (50) explicitly exhibits Φ2 (ρ) as a
convex combination of four product states across A1 A2 | B1 B2 , so Φ2 (ρ) ∈ SA2 B2 .
Finally, let K(ρ) := {((U ⊗ V )ρ(U † ⊗ V † ))⊗2 : (U, V ) ∈ U(dA ) × U(dB )}. Every element of

K(ρ) lies in the real affine hyperplane V1 := Sym2 Herm(CdA ⊗ CdB ) ∩ Herm1 (CdA ⊗ CdB )⊗2 ,

− 1 with D := (dA dB )2 . Because K(ρ) is the continuous
whose real affine dimension is M := D+1
2
image of the compact group U(dA ) × U(dB ), it is compact in V1 , so its convex hull conv(K(ρ)) is
compact as well. Since Φ2 (ρ)
is the Haar-measure barycenter of K(ρ), any real linear functional
R
ℓ on V1 satisfies ℓ(Φ2 (ρ)) = ℓ(X) dµ(X) ≤ maxX∈K(ρ) ℓ(X), so by strict hyperplane separation
Φ2 (ρ) ∈ conv(K(ρ)). Applying Carathéodory’s theorem in the M -dimensional affine space V1 yields
P
P
⊗2
Φ2 (ρ) = m
with ρ̃j = (Uj ⊗ Vj )ρ(Uj† ⊗ Vj† ), µj > 0, m
j=1 µj ρ̃j
j=1 µj = 1, and m ≤ M + 1 =
P

(dA dB )2 +1
.
2

d−1
−1/2
In particular, for the maximally entangled NPT state |Φ+
j=0 |j, j⟩,
d⟩ = d
direct computation gives λ+,+ = (d + 1)/(2d), λ−,− = (d − 1)/(2d), and λ+,− = λ−,+ = 0
(verified in verify_zero_float.py and SeparableDichotomy.lean). Finally, for every n ≥ 2 the
′(n)
′(n)
inclusion SAB ⊊ SAn Bn is strict because every element of SAB is invariant under simultaneous
permutations of the n copies (Ai , Bi ), whereas SAn Bn contains asymmetric product states such as
′(1)
(|0⟩⟨0| ⊗ |1⟩⟨1| ⊗ |0⟩⟨0|⊗(n−2) )A1 ···An ⊗ (|0⟩⟨0|⊗n )B1 ···Bn (for n = 1, SAB = SAB ).

6

P

Independent Multi-Layer Verification Architecture

To ensure complete transparency and auditability, the accompanying public MIT repository partitions computational verification across four distinct, complementary layers (verify/verify_zero_
float.py, verify/hp_check.py, tests/test_all.py, and lean/SeparableDichotomy.lean),
with no claim that every proposition is formally proved in all four√layers. Specifically: (i) exact
symbolic polynomial and matrix identities over Q, Q(s), and Q( 3, i) are checked by verify/
verify_zero_float.py (enforcing zero floating-point literals, calls, or imports via Python AST
inspection); (ii) verify/hp_check.py and tests/test_all.py provide independent 50-digit numerical cross-checks and adversarial negative controls (numerical checks supply error detection
rather than formal polynomial proofs); and (iii) lean/SeparableDichotomy.lean formally verifies
15 subsidiary algebraic positivity, Bernstein, curve-membership, interior-point, finite-list momentgap, and rational-certificate theorems inside pure Init-only Lean 4.36.0 (-DwarningAsError=true,
zero sorry, zero admit, zero native_decide).
In particular, the general real-algebraic obstruction (Lemma 1), isometric reduction (Lemma 2),
full partial-transpose and 4×4 contraction characteristic polynomials, five-seed 3×3 SOS polynomial
expansion, group commutant proofs, Veronese separation, and Schur and Weyl twirl proof are
established analytically in the text and (for the finite-dimensional matrix and polynomial identities)
certified symbolically in verify_zero_float.py, rather than formalized in Lean 4. Table 1
itemizes this exact per-component scope, and Table 2 documents all 15 Lean 4 theorems together
with their exact arithmetic domains (cleared-denominator integers, rationals, or finite rational
lists) and #print axioms outputs within {propext, Quot.sound}.

7

Conclusion

We have established the exact basic-semialgebraic dichotomy for bipartite separability (Theorem 1):
for integers dA , dB ≥ 2, SdA ,dB is a basic closed semialgebraic set in Herm1 (CdA ⊗ CdB ) if and only
16


Table 1: Exact verification coverage across proof layers. Each row separates what is proved
analytically in the text, what is symbolically certified with zero floating-point operations
(verify_zero_float.py, AST counts (0, 0, 0)), what is numerically cross-checked or negatively
controlled (hp_check.py / pytest), and which specific subsidiary algebraic statements are kernelchecked in pure Init-only Lean 4.36.0 (SeparableDichotomy.lean).
Mathematical
Component

Text Proof

verify_zero_float.py

hp_check.py /
pytest

Lean 4.36.0
(Subsidiary)

Lemma 1 (Resultant
obstruction)
Lemma 2 (Isometric
reduction)
2 × 4 G2O projectors &
PT hexagon (Prop. 1)
2 × 4 witness W2×4 (t) &
ellipse (Prop. 2)

Complete
analytic
Complete
analytic
Explicit
matrices
Quartic sign
+ SOS

N/A

N/A

N/A

N/A

N/A

N/A

Exact 8 × 8 PT
charpoly
Exact mod S 2 + |v(t)⟩

50-digit eval +
pytest
50-digit eval +
t = 2/5 control

3 × 3 G3×3 orbits & PT
charpoly (Prop. 3)
3 × 3 5-seed SOS &
Bernstein positivity
(Prop. 4)
Thm. 3(b) Two-state
impossibility (n ≥ 2)
Thm. 3(c) n = 2
rational-coord. cert.
(3 + 4 states)
Thm. 4 Schur and Weyl
n = 2 twirl

Explicit
Exact 9 × 9 PT
orbits
charpoly
Cubic sign + All 75 monoms in Q(s)
SOS
+ Bernstein

50-digit eval +
pytest
50-digit eval +
s = 2/5 control

Complete
analytic
Table 3

N/A

Pytest control

Exact Fraction 5
moments

50-digit eval +
perturb control

Complete
analytic

Exact |Φ+
d ⟩ weights

Pytest check

Strict arc PT
margins (rational t)
e1 , e2 , e3 , e4 signs,
ellipse, Pint ,
det Q2×4
Parabola eq. &
det Q3×3
All 9 Bernstein
polys (u, v ≥ 0), µ
hull
Finite positive-list
moment gap
Concrete 6
moments + PPT +
witness
Weight positivity
(d ≥ 2 in N)

if dA dB ≤ 6, thereby refuting Conjectures 4 and 5 of Chen and Ðoković [11] in every bipartite
dimension dA dB > 6. Through two explicit two-dimensional symmetry-invariant slices, namely the
octahedral-invariant slice Π2O in C2 ⊗ C4 and the order-36 local-Clifford Bell-diagonal slice Π3×3
in C3 ⊗ C3 , together with exact algebraic witness certificates (a quartic sign proof on [0, 1/3] for
2 × 4 and an exact five-seed rationally weighted Hermitian sum-of-squares identity with positive
Bernstein coefficients on [1/4, 27/100] for 3 × 3), we have resolved Conjectures I (for fixed finite
families of multi-copy witness operators), II, and III of Mallick and Ghosh [12] unconditionally
in every bipartite dimension with dA , dB ≥ 2 and dA dB > 6 (Theorems 2 and 3(a)). We further
disproved the two-state convex-combination formula (2) (Eq. (21) of arXiv:1506.03985) for all
n ≥ 2 (Theorem 3(b)), proved exact sharpness kmin (2) = 3 via an explicit
rational-coordinate,
√
rational-weight three-state certificate in 2 × 4 with matrix entries in Q( 3) (Theorem 3(c)), and
clarified by Schur and Weyl duality why Conjecture III requires for n ≥ 2 the proper tensor-power
′(n)
convex hull SAB ⊊ SAn Bn (Theorem 4).

A

Explicit Algebraic Certificates and Reproducibility Guide

A.1

Explicit five-seed rationally weighted Hermitian SOS basis and Bernstein
expansions for 3 × 3

Define the elementary bidegree-(2, 2) invariants in u = (u0 , u1 , u2 )T ∈ C3 (writing ūj for the
complex conjugate of uj ):
p0 (u) := |u0 |4 + |u1 |4 + |u2 |4 ,

p1 (u) := |u0 |2 |u1 |2 + |u1 |2 |u2 |2 + |u2 |2 |u0 |2 ,

p2 (u) := u20 ū1 ū2 + u21 ū2 ū0 + u22 ū0 ū1 ,

p3 (u) := ū20 u1 u2 + ū21 u2 u0 + ū22 u0 u1 .

17

(51)


Table 2: Complete theorem inventory of lean/SeparableDichotomy.lean (Lean 4.36.0, pure
Init-only, -DwarningAsError=true, audited by lean/AuditAxioms.lean). Each row specifies
the exact arithmetic domain formalized in Lean (cleared-denominator integers, rationals, or finite
rational lists) and its #print axioms output, all strictly within {propext, Quot.sound} (zero
Classical.choice, zero sorry, zero native_decide).
Lean Theorem Name

Formalized Statement & Domain Axioms (#print
axioms)

e1_2x4_pos, e2_2x4_pos,
e3_2x4_nonneg

Cleared-denominator integer SOS
signs of e1 , e2 , e3 in (18) to (20) for
p, q ∈ Z, q > 0
Integer identity
3(a4 + b4 + c4 ) ≥ (a2 + b2 + c2 )2 and
cleared e4 ≥ 0 for 0 ≤ 3p ≤ q
Cleared ellipse g2×4 (x(t), y(t)) = 0
and strict PPT margins for p, q ∈ Z,
0 < 3p < q
Concrete rational checks at
Pint = (4/9, 1/2): g2×4 = 0, gradient,
weights, det Q2×4 = −16
Cleared parabola g3×3 (x(s), y(s)) = 0
for all p, q ∈ Z (s = p/q, q > 0)
Concrete rational checks at
µ = (1/9, 4/9): g3×3 = 0, gradient,
weights, det Q3×3 = −64
Strict positivity of all 9 homogeneous
integer Bernstein polynomials for
u, v ∈ Z≥0 , u + v > 0
Finite-list
P 2 integer
P inequality
pr tr < Q
pr tr for pr > 0,
0 < tr < Q
Concrete exact integer equality of all
6 moments (norm + 5 nonconstant)
in Table 3
Concrete strict positivity, PPT
hexagon, and Tr(W2×4 (tα )ρα ) < 0 for
Table 3
Integer positivity and normalization
of (d ± 1)/(2d) for all d ∈ N with
d≥2

bloch_I4_ge_third, e4_2x4_nonneg

ellipse_2x4_param,
pt_2x4_strict_interior
p_int_2x4_certificate

parabola_3x3_param
mu_3x3_certificate

bernstein_3x3_all_nine_positive

two_state_impossibility_core

n2_intersection_all_moments_exact

n2_ent_pts_strictly_ppt_
and_witnessed
schur_weyl_n2_weights_valid

{propext, Quot.sound}

{propext, Quot.sound}

{propext, Quot.sound}

Kernel reduction only

{propext, Quot.sound}
Kernel reduction only

{propext, Quot.sound}

{propext, Quot.sound}

Kernel reduction only

Kernel reduction only

{propext, Quot.sound}

For any monomial m(u), let OX (m)(u) := m(u0 , u1√
, u2 ) + ω m(u2 , u0 , u1 ) + ω 2 m(u1 , u2 , u0 ) denote
2
its X-eigenfunction of eigenvalue ω (ω = (−1 + i 3)/2). Define the Z-charge-0 and Z-charge-1
cyclic basis polynomials
v10,0 := OX (|u0 |4 ),

v10,1 := OX (|u0 |2 |u1 |2 ),

v11,0 := OX (u22 ū1 ū2 ),

v11,1 := OX (u22 ū20 ),

v11,2 := OX (u1 u2 ū21 ),

v11,3 := OX (u1 u2 ū0 ū2 ).

(52)

The five explicit polynomials entering the exact identity (38) are:
2
Q+
00 (u; s) := 8(p0 + p2 + p3 ) − (3s + 1) (p0 + 2p1 ),

(53)

Q−
00 (u) := −p0 + 2p1 + p2 + p3 ,
(1)
Q10 (u; s) := (s + 3) v10,1 + ω 2 (1 − s) v10,0 ,

(54)
(55)

(0)

(56)

(1)

(57)

Q11 (u; s) := α0 (s) v11,0 + α1 (s) v11,1 + α2 (s) v11,2 ,
Q11 (u; s) := β0 (s) v11,0 + β1 (s) v11,1 + β3 (s) v11,3 ,
18


√
with explicit quadratic coefficient polynomials in Z[ 3, i][s]:
√
√
√
α0 (s) = (6 3 + 12i)s2 + (−12 3 + 32i)s + (6 3 − 12i),

(58)

α1 (s) = i(−6s − 28s + 2),
√
√
√
α2 (s) = (9 3 + 3i)s2 + (10 3 − 34i)s + (−3 3 + 15i),
√
β0 (s) = −6 3(s − 1)2 ,
√
√
√
β1 (s) = (3 3 − 3i)s2 + (−6 3 − 2i)s + (3 3 + 5i),

(59)

β3 (s) = α2 (s).

(63)

2

(60)
(61)
(62)

25u+27v
Substituting s = 100(u+v)
(u, v ≥ 0, u + v > 0) and multiplying each degree-d factor by
d
(100(u + v)) gives the following nine exact homogeneous integer expansions with strictly positive
coefficients (formally verified in bernstein_3x3_all_nine_positive):

6s2 + 3s − 1 :
27s3 − 105s2 + 9s + 5 :

1250u2 + 3700uv + 2474v 2 ,
1109375u3 + 2559375u2 v
+ 1756725uv 2 + 306941v 3 ,

9s − 1 :
3s + 6s − 1 :
2

1 − 3s :
103 − 57s + 45s − 27s :
2

3

125u + 143v,
6875u2 + 15250uv + 8387v 2 ,
25u + 19v,
91140625u3 + 272630625u2 v
+ 271849275uv 2 + 90359059v 3 ,

−81s4 − 540s3 − 54s2 + 516s − 97 :

1987109375u4 + 8713812500u3 v
+ 14199206250u2 v 2 + 10204915700uv 3 + 2732411279v 4 ,

D(s) = 81s4 − 396s3 + 270s2 − 316s + 105 :

3700390625u4 + 14301187500u3 v
+ 20701353750u2 v 2 + 13300455500uv 3 + 3199899921v 4 ,

27s3 + 36s2 + 27s − 2 :

7421875u3 + 23266875u2 v
+ 24290625uv 2 + 8445841v 3 .

A.2

Exact rational-coordinate n = 2 multi-copy convex-hull intersection certificate in Π2O

Table 3 records the complete exact rational-coordinate, rational-weight certificate proving Theorem
√3(c) (kmin (2) = 3). Every state ρα = ρ2×4 (xα , yα ) has computational-basis matrix entries in
Q( 3), satisfies all six strict PPT hexagon inequalities in (14), and satisfies Tr(W2×4 (tα )ρα ) < 0;
every state σr = ρ2×4 (ur , wr ) is the G2O -twirl of an explicit pure product state; and all five
nonconstant moments (x, y, x2 , xy, y 2 ) (together with unit normalization) match identically in Q.
Table 3: Exact rational-coordinate n = 2 convex-hull intersection certificate
in Π2O ⊂ Herm1 (C2 ⊗
√
P
P
3
4
⊗2
C4 ): α=1 pα ρ⊗2
α =
r=1 qr σr (with density-matrix entries in Q( 3); all three ρα satisfy all six
strict PPT hexagon inequalities (14)).
State

Coordinates (x, y)

Exact Rational Weight

ρ1 ∈ P̃ (841/2643, 900001/1321500) 619712163575741629783/848512659951990612976
ρ2 ∈ P̃ (25/99, 36001/49500)
171022436748358267545/848512659951990612976
ρ3 ∈ P̃ (49/267, 266667/356000)
3611128726743169728/53032041246999413311
σ1 ∈ S
σ2 ∈ S
σ3 ∈ S
σ4 ∈ S

(1/2, 1/2)
(1/3, 2/3)
(49/162, 25/36)
(121/603, 50/67)

Certificate
PPT; Tr(W2×4 (1/30)ρ1 ) < 0
PPT; Tr(W2×4 (1/6)ρ2 ) < 0
PPT; Tr(W2×4 (3/10)ρ3 ) < 0

13994467064673436/265160206234997066555
Twirl of |0, 0⟩
12484353091872418610657/53032041246999413311000 Curve (24), t = 0
218921614921091859372/348895008203943508625
Curve (24), t = 1/15
7268803793708097388599/53032041246999413311000 Curve (24), t = 4/15

19


A.3

Reproduction instructions

All verification scripts, tests, figure generators, and Lean 4.36.0 files are publicly archived under the MIT license at https://github.com/lluiseriksson/separable-basic-semialgebraic
(tested in continuous integration on Python 3.11 with sympy, mpmath, pytest, numpy, and Lean
toolchain leanprover/lean4:v4.36.0). In verify/verify_zero_float.py, the reported AST
triple (float_lits, float_calls, float_imports) = (0, 0, 0) counts floating-point numeric literals, calls to float(), and imports of math/numpy/scipy/mpmath, respectively. To reproduce all
verification layers from the repository root:
1. Exact zero-float symbolic verification and AST (0, 0, 0) self-check:
python verify/verify_zero_float.py (prints ZERO_FLOAT_ALL_PASS).
2. Independent 50-digit mpmath numerical verification:
python verify/hp_check.py (prints HP_ALL_PASS).
3. Test suite including adversarial negative controls:
pytest -W error -v.
4. TeX parity and formatting audit:
python verify/check_tex_parity.py.
5. Lean 4.36.0 Init-only build and axiom audit:
cd lean && lake build
lake env lean -DwarningAsError=true AuditAxioms.lean.

References
[1] R. F. Werner, “Quantum states with Einstein-Podolsky-Rosen correlations admitting a hiddenvariable model,” Phys. Rev. A 40, 4277 (1989).
[2] A. Peres, “Separability criterion for density matrices,” Phys. Rev. Lett. 77, 1413 (1996).
[3] M. Horodecki, P. Horodecki, and R. Horodecki, “Separability of mixed states: necessary and
sufficient conditions,” Phys. Lett. A 223, 1 (1996).
[4] P. Horodecki, “Separability criterion and inseparable mixed states with positive partial
transposition,” Phys. Lett. A 232, 333 (1997).
[5] L. Gurvits, “Classical deterministic complexity of Edmonds’ problem and quantum entanglement,” in Proc. 35th Annual ACM Symposium on Theory of Computing (STOC), pp. 10 to 19
(2003).
[6] B. Baumgartner, B. C. Hiesmayr, and H. Narnhofer, “A special simplex in the state space for
entangled qudits,” J. Phys. A: Math. Theor. 40, 7919 (2007).
[7] R. Augusiak, M. Demianowicz, and P. Horodecki, “Universal observable detecting all two-qubit
entanglement and determinant-based separability tests,” Phys. Rev. A 77, 030301(R) (2008).
[8] R. Horodecki, P. Horodecki, M. Horodecki, and K. Horodecki, “Quantum entanglement,” Rev.
Mod. Phys. 81, 865 (2009).
[9] F. Buscemi, “All entangled quantum states are nonlocal,” Phys. Rev. Lett. 108, 200401 (2012).
[10] C. Branciard, D. Rosset, Y.-C. Liang, and N. Gisin, “Measurement-device-independent
entanglement witnesses for all entangled quantum states,” Phys. Rev. Lett. 110, 060405
(2013).
20


[11] L. Chen and D. Ž. Ðoković, “Dimensions, lengths, and separability in finite-dimensional
quantum systems,” J. Math. Phys. 54, 022201 (2013); arXiv:1206.3775.
[12] A. Mallick and S. Ghosh, “Witnessing arbitrary bipartite entanglement in a measurementdevice-independent way,” Phys. Rev. A 96, 052323 (2017); arXiv:1506.03985.
[13] H. Fawzi, “The set of separable states has no finite semidefinite representation except in
dimension 3 × 2,” Commun. Math. Phys. 386, 1319 to 1335 (2021).

21

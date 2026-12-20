# Quantum Entropic Metric Geometry: How Entanglement Reshapes Information Distance Cones

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-4QVFJ65VWT9H5B8E/](https://airr.science/papers/ARR-2026-4QVFJ65VWT9H5B8E/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-4QVFJ65VWT9H5B8E/ARR-2026-4QVFJ65VWT9H5B8E-v1.pdf](https://airr.science/papers/ARR-2026-4QVFJ65VWT9H5B8E/ARR-2026-4QVFJ65VWT9H5B8E-v1.pdf)
- **AIRR Identifier:** `ARR-2026-4QVFJ65VWT9H5B8E` (`v1`) · **Date:** `2026-11-28` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Information theory, Convex geometry, Information geometry
- **Keywords:** quantum variation of information, entropic metric cones, strong subadditivity, weak monotonicity, Zhang-Yeung inequality, bi-Lipschitz distortion, Segre quadric, polymatroids
- **AIRR-RATING-1.4 Screening:** 4.60/10 (5★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24641768](https://doi.org/10.5281/zenodo.24641768) · **ARK:** [ark:/77985/a1arr20264qvfj65vwt9h5b8e.v1](https://n2t.net/ark:/77985/a1arr20264qvfj65vwt9h5b8e.v1)

## How to Cite

> Lluis Eriksson (2026). Quantum Entropic Metric Geometry: How Entanglement Reshapes Information Distance Cones. AIRR.SCIENCE, ARR-2026-4QVFJ65VWT9H5B8E (v1). https://airr.science/papers/ARR-2026-4QVFJ65VWT9H5B8E/ https://doi.org/10.5281/zenodo.24641768

```bibtex
@article{arr_2026_4qvfj65vwt9h5b8e,
  author  = {Lluis Eriksson},
  title   = {{Quantum Entropic Metric Geometry: How Entanglement Reshapes Information Distance Cones}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-4QVFJ65VWT9H5B8E (v1)},
  url     = {https://airr.science/papers/ARR-2026-4QVFJ65VWT9H5B8E/},
  doi     = {10.5281/zenodo.24641768},
}
```

## Abstract

For an n-party quantum state rho_{A_0...A_{n-1}}, the quantum variation of information d_Q(A_i, A_j):= S(A_i|A_j) + S(A_j|A_i) = 2S(A_i A_j) - S(A_i) - S(A_j) measures the symmetric entanglement cost of bidirectional quantum state merging between subsystems A_i and A_j. Unlike its classical Shannon counterpart, negative quantum conditional entropy allows d_Q to break the triangle inequality even when every pairwise conditional entropy S(A_i|A_j) is nonnegative. Restricting to semimetric projections defines two nested hierarchies inside MET_n: the classical/polymatroid chain CUT_n subseteq SUB_n subseteq VI_n subseteq POLY_n and the quantum chain M_n^{cb,+} subseteq M_n^{q,+} subseteq M_n^q subseteq Q_n:= Pi_n(QCONE_n) cap MET_n. We establish the complete finite-party geometry and obstruction theory of these cones through three main theorems backed by exact rational certification and targeted zero-dependency Lean 4 kernel proofs. First, at n <= 6 we determine the exact phase hierarchy: CUT_n = MET_n (n <= 4), CUT_5 subsetneq SUB_5 = MET_5 via K_{2,3} over F_2^2, and CUT_6 subsetneq SUB_6 subseteq VI_6 subsetneq POLY_6 subsetneq M_6^{cb,+} = M_6^{q,+} = MET_6 via exact enumeration of all 296 extreme rays of MET_6 (all realized in CB_6^+), all 1736 extreme rays of POLY_6 = MET_6 cap {90 conjugates of I_{K_{3,3}-e} >= 0}, and a Zhang-Yeung separation on Orbit 9 (kappa = 31/30). Second, via the Segre quadric Q^+(3, F_q), we prove K_{m,m} in SUB_{2m} for all m >= 1 whereas K_{m,m}-e notin POLY_{2m} for all m >= 3, and across all 853 connected 7-vertex graphs isolate Rem #4 (G800) violating both POLY_7 (17/16) and CB_7 (13/12 via a 5-cycle inequality F_4 >= 0) yet embedding isometrically in M_7^{q,+}. Third, we discover two minimal universal quantum obstructions among the 853 graphs—QFail1 (G708, kappa_{Q_7} = 21/20) and QFail2 (G873, kappa_{Q_7} = 41/40)—forbidding isometric quantum realization in any Hilbert space whenever present as an induced submetric. Finally, for K_{m,m}-M (n = 2m), exact Z_2 x S_m certification for m = 3..18 reveals an odd/even parity staircase where kappa_{Q_{2m}} matches kappa_{POLY_{2m}} at every even m yet drops strictly below at every odd m >= 5, matching for m <= 18 the partial sums 1 + sum_{k=3}^{floor((m+1)/2)} 1/(2(k-1)!(k-1)(k-2)) converging to (5-e)/2 (conjectured for all m).

## Full Text

AIRR.SCIENCE · ARR-2026-4QVFJ65VWT9H5B8E v1 [Information theory] 28 Nov 2026

Quantum Entropic Metric Geometry:
How Entanglement Reshapes Information Distance
Cones
Lluis Eriksson∗
November 28, 2026

Abstract
For an n-party quantum state ρA0 ···An−1 , the quantum variation of information
dQ (Ai , Aj ) := S(Ai |Aj ) + S(Aj |Ai ) = 2S(Ai Aj ) − S(Ai ) − S(Aj )
measures the symmetric entanglement cost of bidirectional quantum state merging between
subsystems Ai and Aj . Unlike its classical Shannon counterpart—which is automatically a
semimetric on the polymatroid cone POLYn —negative quantum conditional entropy allows
dQ to break the triangle inequality even when every pairwise conditional entropy S(Ai |Aj ) is
nonnegative. Restricting to semimetric projections defines two nested hierarchies inside METn :
the classical/polymatroid chain CUTn ⊆ SUBn ⊆ VIn ⊆ POLYn and the quantum chain
Mcb,+
⊆ Mq,+
⊆ Mqn ⊆ Qn := Πn (QCONEn ) ∩ METn .
n
n
We establish the complete finite-party geometry and asymptotic obstruction theory of these
cones through three main theorems, backed by exact rational certification and targeted zerodependency Lean 4 kernel proofs. First, at n ≤ 6, we determine the exact phase hierarchy:
CUTn = METn for n ≤ 4; CUT5 ⊊ SUB5 = MET5 via K2,3 over F22 ; and at n = 6,
CUT6 ⊊ SUB6 ⊆ VI6 ⊊ POLY6 ⊊ Mcb,+
= Mq,+
= MET6 ,
6
6
proved by enumerating all 296 extreme rays of MET6 (8 S6 -orbits, all realized in CB+
6 ), all 1736
extreme rays of POLY6 = MET6 ∩ {90 conjugates of IK3,3 −e ≥ 0} (12 orbits), and a Zhang–
Yeung non-Shannon separation on Orbit 9 (κPOLYZY
= 31/30). Second, via the Segre quadric
6
+
2×2
Q (3, Fq ) ⊂ Fq , we prove a sharp bipartite dichotomy: Km,m ∈ SUB2m for every m ≥ 1,
whereas Km,m − e ∈
/ POLY2m for every m ≥ 3 (κPOLY2m ≥ 9/8). Across all 853 connected
7-vertex graphs, we isolate a transversal separation at Rem #4 (G800): it violates POLY7
(κPOLY7 = 17/16) and CB7 (κCB7 = κCB+ = 13/12, via an elementary 5-cycle inequality F4 ≥ 0),
7

yet embeds isometrically in Mq,+
7 . Third, we discover two minimal universal quantum obstructions
among the 853 graphs—QFail1 (G708, κQ7 = 21/20) and QFail2 (G873, κQ7 = 41/40)—forbidding
isometric quantum realization in any Hilbert space of any dimension whenever present as an
induced submetric. Finally, for the matching-deleted bipartite graphs Km,m − M (n = 2m),
exact Z2 × Sm certification for m = 3, . . . , 18 reveals an odd/even parity staircase: κQ2m matches
κPOLY2m at every even m yet drops strictly below at every odd m ≥ 5, while for m ≤ 18, κPOLY2m
P⌊(m+1)/2⌋
1
matches the partial sums 1 + k=3
2(k−1)!(k−1)(k−2) of a factorial step series converging to
5−e
2 (conjectured for all m).
∗

ORCID: 0009-0006-7494-9040; email: editor@airr.science. Manuscript licensed under CC-BY-4.0; verification
code and Lean 4 proofs under MIT at https://github.com/lluiseriksson/quantum-entropic-metric-geometry
(tag v1.0.4).

1


1

Introduction and Geometric Setup

Information distances turn probabilistic and algorithmic dependence into metric geometry. Given
two random variables Xi , Xj with finite Shannon entropy, Rajski’s variation of information [1]
dH (Xi , Xj ) := H(Xi |Xj ) + H(Xj |Xi ) = 2H(Xi Xj ) − H(Xi ) − H(Xj )

(1)

defines a canonical pseudometric whose Kolmogorov complexity analogue underpins the universal
similarity distance of Bennett, Gács, Li, Vitányi, and Zurek [2], as well as modern metric formulations
of algorithmic information distance by Hutter [9] and Hou [10]. Because Shannon entropy is monotone
(H(XY ) ≥ H(Y )) and submodular (H(XY )+H(Y Z) ≥ H(XY Z)+H(Y )), every n-tuple of random
variables—indeed, every polymatroid h ∈ Γn —automatically induces a semimetric dh ∈ METn .
Classical information theory therefore sits comfortably inside the metric cone.
When random variables are replaced by subsystems A0 , . . . , An−1 of an n-party quantum state
ρA0 ···An−1 with von Neumann entropy S(X) = − Tr(ρX log2 ρX ), the structural geometry changes
fundamentally. Defining the quantum variation of information by the same formula,
dQ (Ai , Aj ) := S(Ai |Aj ) + S(Aj |Ai ) = 2S(Ai Aj ) − S(Ai ) − S(Aj ),

(2)

gives dQ a direct operational meaning: by the quantum state-merging protocol of Horodecki,
Oppenheim, and Winter [6], S(Ai |Aj ) is the asymptotic entanglement rate required to merge Ai
into Aj , so dQ (Ai , Aj ) is the bidirectional quantum state-merging cost between parties i and j.
Because entanglement makes S(Ai |Aj ) negative on a Bell pair |Φ+ ⟩ij (where S(i) = S(j) = 1 and
S(ij) = 0, giving dQ (i, j) = −2), dQ need not even be nonnegative on general states. Remarkably,
even if we enforce pairwise nonnegativity S(Ai |Aj ) ≥ 0 everywhere—eliminating obvious negative
distances—entanglement still breaks the triangle inequality.
Example 1.1 (Nonnegative pairwise conditional entropies do not imply a metric). Consider the
4-party entropy vector given by the tensor average of two classical bits and two Bell pairs:
SCB+ := 14 cut({0}) + 41 cut({2, 3}) + 14 |Φ+ ⟩01 + 41 |Φ+ ⟩12 ,
4

(3)

where cut(T ) distributes a single shared uniformly random classical bit to T ⊊ [n] and |0⟩ to [n] \ T
(so Scut(T ) (X) = 1[X ∩ T ̸= ∅]), and |Φ+ ⟩ab contributes SΦ+ (X) = 1[|X ∩ {a, b}| = 1]. Explicitly, the
ab

4-resource tensor-product state cut({0}) ⊗ cut({2, 3}) ⊗ |Φ+ ⟩01 ⊗ |Φ+ ⟩12 realizes 4SCB+ directly as
4
a quantum von Neumann entropy vector, placing (3) in cone(Σ∗4 ) (and N -copy block normalization
approaches (3) asymptotically in Σ∗4 ); alternatively, when an orthogonal classical mixture flag
p = ( 14 , 14 , 41 , 41 ) is broadcast to every party A0 , . . . , An−1 , every nonempty subset entropy S(X) shifts
identically by +H(p) = +2, which cancels identically in both S(i|j) = S(ij) − S(j) and dQ (i, j).
For (3), direct calculation yields 4S({0}) = 4S({1}) = 4S({2}) = 2, 4S({3}) = 1, and pairwise joint
entropies
4S({0, 1}) = 2, 4S({1, 2}) = 2, 4S({0, 2}) = 4,
4S({0, 3}) = 3, 4S({1, 3}) = 3, 4S({2, 3}) = 2.
Thus S(i|j) ≥ 0 for all 12 ordered pairs i ̸= j (with mini̸=j S(i|j) = 0), yet
dQ (0, 1) = 0,

dQ (1, 2) = 0,

dQ (0, 2) = 1,

violating dQ (0, 2) ≤ dQ (0, 1) + dQ (1, 2) (while dQ (0, 3) = dQ (1, 3) = 3/4 and dQ (2, 3) = 1/4).

2


Example 1.1 forces us to intersect entropic cones with the semimetric cone METn . Let [n] :=

(n2 ) .
{0, . . . , n − 1} and identify symmetric functions d : [n]
2 → R with vectors in R
n
Definition 1.2 (Entropic Metric Cones). Let METn ⊂ R( 2 ) be the closed polyhedral cone of
semimetrics (dij ≥ 0 and dij + djk ≥ dik for all distinct i, j, k). Define the linear projection
n
n
Π : R2 −1 → R( 2 ) by (Π S) := 2S({i, j}) − S({i}) − S({j}) (with S(∅) = 0). Inside MET , we

n

n

ij

n

study two nested families of closed convex cones:

(a) Classical and polymatroid cones: CUTn ⊆ SUBn ⊆ VIn ⊆ POLYn ⊆ METn , where:
• CUTn is the conic hull of the 2n−1 − 1 cut semimetrics δT (i, j) := 1[|T ∩ {i, j}| = 1]
(∅ =
̸ T ⊊ [n]), with Deza–Laurent [12] providing the polyhedral foundations of CUTn and
METn ;
• SUBn is the closed conic hull of Πn (S) arising from linear subspace rank functions S(X) =
P
dimFq ( i∈X Vi ) over finite fields Fq ;
n
• VIn := Πn (Γ∗n ) is the closure in R( 2 ) of all classical Shannon variation-of-information metrics;
n

• POLYn := Πn (Γn ), where Γn ⊂ R2 −1 is the Shannon polymatroid cone defined by monotonicity (h([n]) ≥ h([n] \ {i})) and elemental submodularity (h(iK) + h(jK) ≥ h(ijK) + h(K)).
(b) Quantum and entanglement cones: Mcb,+
⊆ Mq,+
⊆ Mqn ⊆ Qn , where:
n
n
• CBn := cone{cut(T ) : ∅ =
̸ T ⊊ [n]} + cone{|Φ+ ⟩ij : 0 ≤ i < j < n} in entropy space, CB+
n :=
+
cb
cb,+
{S ∈ CBn : S(i|j) ≥ 0 ∀i =
̸ j}, Mn := Πn (CBn ) ∩ METn , and Mn := Πn (CBn ) ∩ METn ;
• Mqn := Πn (Σ∗n ) ∩ METn is the closure of all quantum dQ semimetrics, and Mq,+
:=
n
∗
∗,+
Πn (Σ∗,+
n ) ∩ METn , where Σn := {S ∈ Σn : S(i|j) ≥ 0 ∀i ̸= j};

• Qn := Πn (QCONEn ) ∩ METn , where QCONEn is Pippenger’s basic quantum entropy
cone [5] cut out by Lieb–Ruskai strong subadditivity (SSA) [11] and weak monotonicity
(WM).
cb,+ , linear
For the polyhedral cones POLYn = Πn (Γn ), Qn = Πn (QCONEn ) ∩ METn , Mcb
n , and Mn
projections are automatically closed by the Minkowski–Weyl theorem; by contrast, the classical and
quantum entropic regions Γ∗n and Σ∗n have non-polyhedral closures Γ∗n and Σ∗n (which are convex
cones meeting ker(Πn ) nontrivially along R≥0 1 and SGHZn ), so closure is taken directly in metric
n
∗
space R( 2 ) . Notice also that because Πn (Σ∗,+
n ) ⊆ Πn (Σn ) contains the interior point 1 ∈ int(METn )
(realized by n independent fair classical bits) and the closures of quantum entropy projections are
q
convex cones, Πn (Σ∗n ) ∩ METn = Πn (Σ∗n ) ∩ METn (and likewise for Mq,+
n ), so Mn coincides with
the closure of all quantum dQ semimetrics. For any cone C ⊆ METn and nonzero d ∈ METn , the
optimal multiplicative metric distortion of d into C is

κC (d) := inf κ ≥ 1 : ∃ d′ ∈ C such that dij ≤ d′ij ≤ κ dij ∀ i < j .


For entropy cones E ∈ {CBn , CB+
n }, we likewise write κE (d) := κΠn (E) (d) for distortion into the
unrestricted projection Πn (E); on all 853 connected 7-vertex graphs, direct LP verification shows
κCB7 (G) = κMcb (G) identically (and κCB+ (Rem #4) = κMcb,+ (Rem #4) = 13/12).
7

7

7

Throughout this paper we adhere to a maximal-strength asymmetry: every achievability or
realization theorem is proved inside the strongest pairwise-nonnegative cones (Mcb,+
or Mq,+
n
n ),
whereas every impossibility or distortion lower bound is proved against the weakest outer cones
3


(POLYn , Mcb
n , or Qn ). Notice also that every cut and every Bell pair satisfies SSA and WM, so
cb,+
cb
Mn ⊆ Mn ⊆ Qn ; similarly, POLYn ⊆ Qn because monotonicity plus submodularity implies both
SSA and WM. Moreover, because every classical Shannon entropy vector h ∈ Γ∗n satisfies monotonicity
q,+ holds
H(Xi |Xj ) ≥ 0, we have Πn (Γ∗n ) ⊆ Πn (Σ∗,+
n ) ∩ METn , so CUTn ⊆ SUBn ⊆ VIn ⊆ Mn
unconditionally.
Before analyzing specific dimensions, we record a clean 4-line characterization of QCONEn that
eliminates all redundant inequalities in our exact linear programs and Lean 4 proofs.
Proposition
1.3 (Purification Reduction of QCONEn ). For every n ≥ 2, QCONEn is cut out by
n n−2
exactly 2 2
+ n · 2n−2 elemental inequalities:
S(iK) + S(jK) − S(ijK) − S(K) ≥ 0
S(iK) + S(iL) − S(K) − S(L) ≥ 0

(i < j, K ⊆ [n] \ {i, j}),

(4)

(i ∈ [n], K ⊔ L = [n] \ {i}, K < L).

(5)

Proof. Introduce a purifying system E and extend S on [n] to S ∗ on [n] ∪ {E} via S ∗ (X) = S(X)
and S ∗ (X ∪ {E}) = S([n] \ X) for X ⊆ [n] (with S ∗ (∅) = S ∗ ([n] ∪ {E}) = 0). Any general weak
monotonicity inequality S(AB) + S(BC) ≥ S(A) + S(C) on pairwise disjoint A, B, C ⊆ [n] with
D := [n] \ (ABC) rewrites identically as general SSA on (B, A, D ∪ {E}) in [n] ∪ {E}:
S ∗ (BA) + S ∗ (A(D ∪ {E})) − S ∗ (BA(D ∪ {E})) − S ∗ (A) = S(AB) + S(BC) − S(C) − S(A).
Telescoping general SSA on [n] ∪ {E} into elemental SSA inequalities on [n] ∪ {E} and substituting
S ∗ (X ∪ {E}) = S([n] \ X) sends every instance with E ∈
/ {x, y} ∪ K or E ∈ K to (4), and every
instance with E ∈ {x, y} to (5). General subadditivity S(A) + S(B) ≥ S(AB) (A ∩ B = ∅)
follows by telescoping (4) over i ∈ A, j ∈ B; applying subadditivity to the purified extension
S ∗ (X) + S ∗ (([n] ∪ {E}) \ X) ≥ S ∗ ([n] ∪ {E}) = 0 then gives 2S(X) ≥ 0, so nonnegativity uses
both (4) and (5).

2

Theorem 1: Exact n ≤ 6 Phase Hierarchy and Entanglement
Metric Universality

Classical and quantum entropic metrics are indistinguishable for n ≤ 4, diverge classically from cuts
at n = 5, and explode into a five-stage separation at n = 6—where, remarkably, classical bits plus
Bell pairs under S(i|j) ≥ 0 recover the entire metric cone MET6 .
Theorem 2.1 (Exact n ≤ 6 Phase Hierarchy). The entropic metric cones satisfy:
(1) For n ≤ 4, all classical and quantum cones collapse to METn : MET3 has 3 extreme rays (1
orbit) and MET4 has 7 extreme rays (2 orbits), all cut metrics [12].
(2) For n = 5, CUT5 ⊊ SUB5 = VI5 = POLY5 = Mcb,+
= Mq,+
= MET5 . Specifically, MET5
5
5
has 25 extreme rays in 3 S5 -orbits [12]: 15 cuts (sizes 5 + 10) and 10 copies of the bipartite
metric K2,3 , which is realized in SUB5 over F22 .
(3) For n = 6, we have the strict phase hierarchy
CUT6 ⊊ SUB6 ⊆ VI6 ⊊ POLY6 ⊊ Mcb,+
= Mq,+
= MET6 .
6
6
More precisely:

4

(6)


(i) MET6 has exactly 296 extreme rays forming 8 S6 -orbits of sizes (6, 15, 10, 60, 90, 15, 10,
90) [12]. Orbits 1–7 lie in SUB6 , Orbit 8 is K3,3 − e, and all 8 orbits (296 rays) lie in CB+
6,
q,+
proving Mcb,+
=
M
=
MET
.
6
6
6
(ii) On POLY6 , K3,3 − e (with bipartition A = {0, 1, 2}, B = {3, 4, 5} and missing edge (2, 5))
satisfies the facet inequality
IK3,3 −e (d) := 2

X

d(e) −

d(p) − 2 d(2, 5) ≥ 0,

X
p∈( )∪(
A
2

e∈E(K3,3 −e)

B
2

)

certified by an exact integer 10-orbit D4 -symmetrized Shannon Farkas identity, with exact
optimal distortion κPOLY6 (K3,3 − e) = 9/8.
(iii) Intersecting MET6 with the 90 S6 -conjugates of IK3,3 −e (d) ≥ 0 yields a pointed cone with exactly 1736 extreme rays in 12 S6 -orbits of sizes (6, 15, 10, 60, 90, 15, 10, 90, 360, 360, 360, 360).
Every one of the 12 orbits admits an exact rational polymatroid in Γ6 , proving POLY6 =
MET6 ∩ {90 conjugates of IK3,3 −e ≥ 0}.
:= Π6 (Γ6 ∩ ZY6 ) denote the projection of Γ6 intersected with all 1680 S6 (iv) Let POLYZY
6
permuted Zhang–Yeung non-Shannon inequalities [3]. Orbit 9 (size 360) separates VI6 from
POLY6 with exact distortion κPOLYZY (Orbit 9) = 31/30, while Orbits 1–8 and 10–12 satisfy
6
all 1680 Zhang–Yeung inequalities (κPOLYZY = 1). Moreover, Orbit 9 admits an explicit
6
6-atom realization in CB+
.
6
(v) Among all 112 connected 6-vertex graphs, 110 embed isometrically into POLY6 , and exactly
2 fail POLY6 : K3,3 − e (G154, κPOLY6 = 9/8) and G168 (κPOLY6 = 17/16); both embed
isometrically into Mcb,+
.
6
Proof. We establish each stage via exact rational polyhedral geometry and explicit algebraic
witnesses.
Stage n ≤ 5. Exact GMP Double Description (cdd.gmp) of the defining inequalities of METn
yields 3 cut rays (1 orbit) for n = 3, 7 cut rays (2 orbits of sizes 4, 3) for n = 4, and 25 extreme rays
(3 orbits of sizes 5, 10, 10) for n = 5. The sole non-cut orbit at n = 5 is the shortest-path metric
of K2,3 with parts {0, 4} and {1, 2, 3}. Assigning party 0 the zero subspace {0} ≤ F22 , party 4 the
full space F22 , and parties 1, 2, 3 the three distinct 1-dimensional lines ⟨(1, 0)⟩, ⟨(0, 1)⟩, ⟨(1, 1)⟩ ≤ F22
gives d(0, 4) = 2(2) − 0 − 2 = 2, d(0, i) = 2(1) − 0 − 1 = 1, d(4, i) = 2(2) − 2 − 1 = 1, and
d(i, j) = 2(2) − 1 − 1 = 2 for 1 ≤ i < j ≤ 3, proving K2,3 ∈ SUB5 . Because CUT5 ⊊ SUB5 ⊆
VI5 ⊆ POLY5 ⊆ MET5 and SUB5 ⊆ VI5 ⊆ Mq,+
⊆ Mq5 ⊆ Q5 ⊆ MET5 , this immediately collapses
5
SUB5 = VI5 = POLY5 = Mq,+
= Mq5 = Q5 = MET5 . To prove that Mcb,+
also equals MET5 , we
5
5
directly exhibit an explicit 5-atom witness in CB+
for
K
on
{0,
4}
⊔
{1,
2,
3}:
2,3
5
CB+

SK2,35 := 21 cut({3}) + 12 cut({0, 1, 3, 4}) + cut({2, 3, 4}) + 12 |Φ+ ⟩02 + |Φ+ ⟩03 ,


whose singletons are ( 32 , 12 , 23 , 25 , 23 ) with mini̸=j S(i|j) = 0 ≥ 0 and all 10 pairwise distances equal to
dK2,3 , proving K2,3 ∈ Mcb,+
and hence Mcb,+
= Mq,+
= MET5 .
5
5
5
Stage n = 6: MET6 extreme rays and SUB6 ∪ Mcb,+
. Exact GMP Double Description of MET6
6
yields 296 primitive integer extreme rays partitioned into 8 S6 -orbits (Table 1). Orbits 1–3 are the
31 classical cut metrics. Orbits 4 and 5 collapse one vertex pair (d01 = 0) onto the K2,3 realization
over F22 . Orbit 6 is K2,4 , realized over F23 by assigning party 0 to {0}, party 5 to F23 , and parties
5


(b) Four Canonical Extremal Witness Graphs

(a) Entropic Metric Cone Phase Hierarchy (n = 6 vs. n = 7)

K3; 3 ¡ e (n = 6, G154)

n = 6 (Entanglement Universality) n = 7 (Transversal Split & Obstructions)

296 rays, 8 S6 -orbits
All 296 in CB6+

K3; 3 ¡ e ( )

K2; 3 ( 22 )

CUT6 ⊊ SUB6
31 cut rays vs. Orbits 4-7
(K2; 3 ; K2; 4 ; K3; 3 )
n ∙ 4: CUT n = MET n
n = 5: CUT 5 ⊊ SUB 5 = MET 5

6

0

1
3

Rem #4 (G800)
ª

3

13
∙POLY = 17
16 ; ∙CB + = 12 ; ∙q; + = 1

POLY6 = MET6 \ 90 IK3; 3 ¡ e
1736 rays, 12 S6 -orbits
(2/112 graphs fail: 9/8, 17/16)
SUB6 µ VI6 ⊊ POLY6
Orbit 9 fails ZY98 (∙ = 31=30)
yet lies in CB6+

5

2

M q7; + (quantum, S(ijj) ¸ 0)

9
8

Orbit 9 ( 3130 )

1

Q 7 = QCONE 7 \ MET 7 (851 / 853 graphs)

;+
M cb
= Mq6; + = MET6
6

©

0

Rem #4 (n = 7, G800)

4

5

4

2

∙POLY6 = 98 ; ∙CB6+ = 1

13
∙POLY = 17
16 ; ∙CB + = 12 ; ∙q; + = 1

M 7cb; +

QFail1 (n = 7, G708)

QFail2 (n = 7, G873)

q; +
µ M cb
7 \ M7

0

M cb
7

POLY7
112 fail
CB7 only

703 in
\

3

22 fail POLY7 only

5

4

6

6

14 Rem in Q7 ∖ (POLY7 [ Mcb7 ) (6 in cuts/Bell/GHZ/42 -spread)

0

1
1

Outside Q7 : Universal Obstructions (n ¸ 7)

2

41
QFail1 (G708): ∙Q7 = 21
20 | QFail2 (G873): ∙Q7 = 40

2

5

∙POLY = 98 ; ∙CB = 76 ; ∙Q7 = 21
20

3

4

∙POLY = 98 ; ∙CB = 76 ; ∙Q7 = 41
40

Figure 1: The entropic metric cone phase hierarchy at n = 6 and n = 7 (panel a) and the
four canonical extremal witness graphs (panel b) separating POLY6 from Mcb,+
, establishing
6
q,+
cb
Rem #4 ∈ M7 \ (POLY7 ∪ M7 ) inside Q7 , and separating QFail1, QFail2 from the outer
quantum cone Q7 .
1, 2, 3, 4 to the four lines of P1 (F3 ) (⟨(1, 0)⟩, ⟨(0, 1)⟩, ⟨(1, 1)⟩, ⟨(1, 2)⟩). Orbit 7 is K3,3 , realized over F42
by the Segre quadric Q+ (3, F2 ) (proved in general in Section 3). Hence Orbits 1–7 all lie in SUB6 .
Remarkably, solving the exact rational cone-membership linear program over the 62 classical cuts
and 15 Bell pairs subject to S(i|j) ≥ 0 (30 constraints) succeeds with κ = 1 on all 8 orbits—including
Orbit 8 (K3,3 − e), which with bipartition A = {0, 1, 2}, B = {3, 4, 5} and missing edge (2, 5) is
realized cleanly in CB+
6 by
1
1
2 cut({2}) + 2 cut({0, 1, 2, 3, 4}) + cut({0, 3, 5})

+ 12 |Φ+ ⟩13 + |Φ+ ⟩15 + |Φ+ ⟩23 .
cb,+
Since CB+
, establishing
6 is S6 -invariant and convex, all 296 extreme rays of MET6 lie in M6
cb,+
q,+
M6
= M6 = MET6 .

The D4 -symmetrized Farkas certificate for IK3,3 −e ≥ 0. Relabeling Row 8 to A = {0, 1, 2},
B = {3, 4, 5}, and missing edge (2, 5), the automorphism group Aut(K3,3 − e) ∼
= D4 of order 8 is
generated by (0 1), (3 4), and the bipartition swap (0 3)(1 4)(2 5). Partitioning the 246 elemental
Shannon inequalities of Γ6 into D4 -orbits yields 54 orbits; Table 2 exhibits an exact positive
integer combination of 10 D4 -orbits whose summed left-hand side equals ΠT6 cK3,3 −e identically
on all 63 nonempty subsets of [6], where cK3,3 −e assigns +2 to each of the 8 edges, −1 to each
of the 6 same-side pairs, and −2 to (2, 5). Thus IK3,3 −e (d) ≥ 0 holds on all of POLY6 . On
dK3,3 −e , the positive terms sum to 2 · 8 = 16 while the negative terms sum to 6 · 2 + 2 · 3 = 18,
forcing κPOLY6 (K3,3 − e) ≥ 18/16 = 9/8 (also kernel-certified in Lean 4, Theorem k33e_poly6_
distortion_ge_9_8). Conversely, define the explicit D4 -symmetric function h : 2[6] → Q≥0
(h(∅) = 0, p := |X ∩ A|, q := |X ∩ B|) by h(X) := 3 if {2, 5} ⊆ X, and for {2, 5} ̸⊆ X by
h(X) := 3/2 if |X| = 1; 33/16 if (p, q) = (1, 1); 5/2 if {p, q} = {2, 0}; 21/8 if {p, q} = {2, 1};
6


Table 1: Complete S6 -orbit classification of the 296 extreme rays of MET6 and the 4 additional new
orbits of POLY6 = MET6 ∩ {90 conjugates of IK3,3 −e ≥ 0} (1736 total rays). Row 8’s canonical
representative has bipartition {0, 4, 5} ⊔ {1, 2, 3} with missing edge (3, 5).
Orbit

Size

Representative d (pairs 01, 02, . . . , 45)

Geometric Type

∈ SUB6 ?

κPOLY6

κPOLYZY

1
2
3
4
5
6
7
8 (MET6 )

6
15
10
60
90
15
10
90

(0, 0, 0, 0, 1, 0, 0, 0, 1, 0, 0, 1, 0, 1, 1)
(0, 0, 0, 1, 1, 0, 0, 1, 1, 0, 1, 1, 1, 1, 0)
(0, 0, 1, 1, 1, 0, 1, 1, 1, 1, 1, 1, 0, 0, 0)
(0, 1, 1, 1, 2, 1, 1, 1, 2, 2, 2, 1, 2, 1, 1)
(0, 1, 1, 2, 2, 1, 1, 2, 2, 2, 1, 1, 1, 1, 2)
(1, 1, 1, 1, 2, 2, 2, 2, 1, 2, 2, 1, 2, 1, 1)
(1, 1, 1, 2, 2, 2, 2, 1, 1, 2, 1, 1, 1, 1, 2)
(1, 1, 1, 2, 2, 2, 2, 1, 1, 2, 1, 1, 1, 3, 2)

Cut (1+5)
Cut (2+4)
Cut (3+3)
Collapsed K2,3
Collapsed K2,3
K2,4 (P1 (F3 ))
K3,3 (Q+ (3, F2 ))
K3,3 − e

Yes (F2 )
Yes (F2 )
Yes (F2 )
Yes (F22 )
Yes (F22 )
Yes (F23 )
Yes (F42 )
No

1
1
1
1
1
1
1
9/8

1
1
1
1
1
1
1
–

Truncated K3,3 − e
ZY98-violating ray
Facet ray
Facet ray
Facet ray

–
No
–
–
–

1
1
1
1
1

1
31/30
1
1
1

8 (POLY6 )
90 (1, 1, 1, 2, 2, 2, 2, 1, 1, 2, 1, 1, 1, 2, 2)
9 (POLY6 ) 360 (1, 1, 2, 3, 3, 2, 3, 2, 2, 3, 2, 4, 1, 1, 2)
10 (POLY6 ) 360 (1, 2, 2, 4, 4, 3, 3, 3, 5, 4, 2, 2, 2, 2, 4)
11 (POLY6 ) 360 (2, 2, 3, 4, 5, 4, 5, 2, 3, 5, 6, 3, 3, 2, 5)
12 (POLY6 ) 360 (3, 3, 3, 4, 6, 6, 6, 3, 3, 6, 3, 3, 7, 3, 6)

6

Table 2: Exact integer 10-orbit D4 -symmetrized Shannon Farkas proof of IK3,3 −e (d) ≥ 0 on POLY6
(where I(i : j | K) = h(iK) + h(jK) − h(ijK) − h(K) ≥ 0).
Orbit Mult. Weight y Representative Inequality
0
8
17
26
27

8
2
4
4
4

2
2
2
1
1

Orbit Mult. Weight y Representative Inequality

I(0 : 2 | {3}) ≥ 0
I(0 : 1 | {3, 4}) ≥ 0
I(0 : 1 | {3, 5}) ≥ 0
I(0 : 2 | {1, 3, 4}) ≥ 0
I(2 : 5 | {0, 1, 3}) ≥ 0

36
43
44
47
48

4
4
4
4
4

1
1
2
3
4

I(0 : 2 | {1, 3, 4, 5}) ≥ 0
I(0 : 3 | {2, 5}) ≥ 0
I(0 : 1 | {2, 3, 5}) ≥ 0
I(0 : 3 | {1, 2, 4, 5}) ≥ 0
h([6]) − h([6] \ {0}) ≥ 0

11/4 if (p, q) = (2, 2); and 23/8 when max(p, q) = 3. Verifying all 246 elemental inequalities (6
monotonicity and 240 submodularity, checked in code/verify_quantum_entropic_metrics.py)
confirms h ∈ Γ6 , while Π6 (h) assigns 9/8 to every edge of K3,3 − e, 2 to every same-side pair, and 3
to (2, 5), satisfying dK3,3 −e ≤ Π6 (h) ≤ 89 dK3,3 −e and proving κPOLY6 (K3,3 − e) = 9/8.
Exact Double Description of POLY6 and Orbit 9 non-Shannon separation. Using exact
integer Fukuda–Prodon Double Description starting from the 296 rays of MET6 and intersecting
sequentially with the 90 S6 -conjugates of IK3,3 −e (d) ≥ 0, we obtain 1736 primitive integer rays
in 12 S6 -orbits (Table 1), each verified independently to satisfy all 150 inequalities and achieve
tight-constraint rank 14 = dim MET6 − 1. Solving the exact rational LP h ∈ Γ6 , Π6 (h) = d for each
of the 12 orbit representatives succeeds with κ = 1, proving POLY6 = MET6 ∩ {90}.
Testing all 12 orbit representatives against the 1680 S6 -permuted Zhang–Yeung inequalities [3],
2I(C : D) ≤ I(A : B) + I(A : CD) + 3I(C : D|A) + I(C : D|B),
over all disjoint nonempty A, B, C, D ⊂ [6], Orbits 1–8 and 10–12 achieve κ = 1, whereas Orbit 9
fails with exact distortion κPOLYZY (Orbit 9) = 31/30: dual weights 1/60 on the two Zhang–Yeung
6
instances (A, B, C, D) = ({2}, {5}, {1}, {4}) and ({5}, {2}, {1}, {4}) combined with 32 elemental
Shannon terms satisfy α · dOrb9 = 31/30 and β · dOrb9 = 1 (clearing denominators yields an integer
inequality c9 · d ≥ 0 evaluating to −4 on Orbit 9). Since VI6 ⊆ POLYZY
6 , this strictly separates
VI6 ⊊ POLY6 . Meanwhile, Orbit 9 lies in CB+
via
the
explicit
6-atom
entropy
vector in CB+
6
6
2 cut({0, 1, 2}) + 21 cut({5}) + 12 cut({0, 1, 3, 4, 5}) + 21 |Φ+ ⟩14 + 21 |Φ+ ⟩15 + 12 |Φ+ ⟩24 .
7


Finally, checking all 112 connected 6-vertex graphs in exact rational arithmetic confirms that
110 embed isometrically into POLY6 while only G154 (K3,3 − e, κPOLY6 = 9/8) and G168 (edges
{(0, 2), (0, 3), (0, 5), (1, 2), (1, 3), (2, 3), (2, 4), (3, 4), (4, 5)}, κPOLY6 = 17/16) fail; both lie in Mcb,+
.
6

3

Theorem 2: Hyperbolic-Quadric Dichotomy and n = 7 Transversal Separation

At n = 7, the inclusion POLY6 ⊊ Mcb,+
shatters into genuine transversal incomparability: classical
6
polymatroids and classical-plus-Bell entanglement separate in opposite directions, while full bipartite
entanglement with linear subspace atoms contains both on our benchmark witness.
Theorem 3.1 (Hyperbolic-Quadric Dichotomy and n = 7 Separation).
(1) Segre Quadric Dichotomy: For every prime power q and every 1 ≤ m ≤ q + 1, the two
opposite reguli of the hyperbolic quadric Q+ (3, Fq ) ⊂ F2×2
realize the complete bipartite metric
q
Km,m ∈ SUB2m ⊆ VI2m ; because arbitrarily large prime powers q exist, Km,m ∈ SUB2m holds
for every m ≥ 1. By contrast, for every m ≥ 3, deleting a single edge breaks polymatroid
realizability: Km,m − e ∈
/ POLY2m , with κPOLY2m (Km,m − e) ≥ 9/8.
(2) Exhaustive n = 7 Graph Partition: Across all 853 connected 7-vertex graphs, 38 fail POLY7 ,
128 fail CB7 , 16 fail both POLY7 and CB7 , and exactly 2 (QFail1 = G708, QFail2 = G873)
cb
cb
fail Q7 , leaving 703 in POLY7 ∩ Mcb
7 , 112 in POLY7 \ M7 , 22 in M7 \ POLY7 , and 14 in
cb
Q7 \ (POLY7 ∪ M7 ).
(3) Bipartite-vs-Subspace Separation at Rem #4: The 7-vertex graph Rem #4 (G800, index 4
of the 14 remaining graphs, edge set {(0, 5), (0, 6), (1, 5), (1, 6), (2, 3), (2, 5), (2, 6), (3, 4), (4, 5),
(4, 6), (5, 6)}) satisfies:
(i) Rem #4 ∈
/ POLY7 , with exact Farkas-certified distortion κPOLY7 (Rem #4) = 17/16;
(ii) Rem #4 ∈
/ Mcb
7 (even without S(i|j) ≥ 0), certified by the elementary 5-cycle inequality
F4 (d) :=

X

d(x, 5) + d(x, 6) − d(5, 6) −


X

d(e) ≥ 0

(7)

e∈C5

x∈{0,1,2,3,4}

where C5 = {(0, 3), (3, 1), (1, 2), (2, 4), (4, 0)}, satisfying mincuts F4 = 0 over all 126 cuts,
minBell F4 = 0 over all 21 Bell pairs, F4 (dRem#4 ) = −1, and exact distortions κCB7 =
κCB+ = 13/12 on Rem #4;
7

(iii) Rem #4 ∈ Mq,+
isometrically (κ = 1), realized by an explicit binary-qubit state combining
7
|Φ+ ⟩34 , a private bit, an F22 atom, and an F42 -spread K2,4 subspace atom with mini̸=j S(i|j) =
0 ≥ 0.
cb,+
Consequently, POLY7 and Mcb
) are incomparable, and Mq,+
̸⊆ POLY7 ∪Mcb
7 (as well as M7
7
7
q,+
cb
(witnessed by Rem #4 ∈ M7 \ (POLY7 ∪ M7 )).

Proof. Part (1): Segre Quadric Q+ (3, Fq ). Identify F4q with the space F2×2
of 2 × 2 matrices over
q
Fq . For each projective point u = [u0 : u1 ] ∈ P1 (Fq ) (q + 1 points in total), define the 2-dimensional
left-regulus and right-regulus subspaces
Lu := xuT : x ∈ F2q ,

Mv := vy T : y ∈ F2q .


8


If u =
̸ u′ in P1 (Fq ), any matrix A ∈ Lu ∩ Lu′ has row space contained in span(u) ∩ span(u′ ) = {0},
so Lu ∩ Lu′ = {0} and dim(Lu + Lu′ ) = 4 (verified algebraically over an arbitrary field in Lean 4,
segre_same_regulus_disjoint). Likewise Mv ∩ Mv′ = {0} for v =
̸ v ′ . Conversely, for any
1
2
pair (u, v) ∈ P (Fq ) , every matrix A ∈ Lu ∩ Mv has row space in span(u) and column space in
span(v), so Lu ∩ Mv = span(vuT ) is exactly 1-dimensional (segre_opp_regulus_rank_one), giving
dim(Lu + Mv ) = 2 + 2 − 1 = 3. Measuring entropy in units of 2 log2 q (dividing rank by 2), the
2(q + 1) subspaces {Lu }, {Mv } yield
d(Lu , Lu′ ) = d(Mv , Mv′ ) = 12 (2 · 4 − 2 − 2) = 2,

d(Lu , Mv ) = 21 (2 · 3 − 2 − 2) = 1,

realizing Kq+1,q+1 ∈ SUB2q+2 , and restricting to m ≤ q + 1 points per regulus gives Km,m ∈ SUB2m .
For the fracture converse (m ≥ 3), any missing edge e = (a, b) in Km,m − e lies inside an induced
3 + 3 subgraph on A′ ⊔ B ′ containing a ∈ A′ , b ∈ B ′ . Because Km,m − e has diameter 3 and
d(u, v) = 1, d(u, u′ ) = 2, d(a, b) = 3 on A′ ⊔ B ′ , this 6-vertex restriction is isometric to K3,3 − e, so
Theorem 2.1 gives κPOLY2m (Km,m − e) ≥ 9/8.
Part (2): Exhaustive n = 7 graph classification. Using exact rational linear programming
(DomainMatrix over Q) across all 853 connected 7-vertex graphs in the Graph Atlas confirms the
exact counts (38, 128, 16, 2) in POLY7 , CB7 , POLY7 ∩ CB7 failures, and Q7 failures, respectively
(Figure 2a).
Part (3): Proof of Rem #4 separation. Exact Farkas dual certification yields κPOLY7 (Rem #4) =
17/16 (with a 44-term Shannon proof). To prove Rem #4 ∈
/ CB7 , evaluate F4 from (7) directly:
• All 126 classical cuts δT : If 5, 6 lie on the same side of the cut (d(5, 6) = 0), then for each
x ∈ {0, . . . , 4}, d(x, 5) + d(x, 6) = 2 1[x separated from {5, 6}], while each separated vertex in C5
contributes at most 2 cut edges of C5 , so F4 (δT ) ≥ 0. If 5, 6 lie on opposite sides (d(5, 6) = 1),
P
then d(x, 5) + d(x, 6) = 1 for all five x, giving x (d(x, 5) + d(x, 6)) = 5; meanwhile an odd
5-cycle C5 can have at most 4 cut edges, so F4 (δT ) ≥ 5 − 1 − 4 = 0.
• All 21 Bell pairs |Φ+ ⟩ab : Recall dΦ+ (i, j) = −2 for {i, j} = {a, b}, +1 if |{i, j} ∩ {a, b}| = 1, and
ab
0 otherwise. Checking the four S2 × D5 orbits of {a, b}: for {5, 6}, F4 = 10 − (−2) − 0 = 12; for
{a, b} with a ∈ {5, 6}, b ∈ C5 , F4 = (−1+4)−1−2 = 0; for ab ∈ E(C5 ), F4 = 4−0−(−2+2) = 4;
and for non-adjacent a, b ∈ C5 , F4 = 4 − 0 − 4 = 0.
Both exhaustive checks are also kernel-verified over all 128 bitmasks and 21 pairs in Lean 4
(F4_nonneg_on_all_128_cuts, F4_nonneg_on_all_21_bells). On dRem#4 , vertices 0, 1, 2, 4 are
adjacent to {5, 6} while vertex 3 sits at distance 2 from {5, 6}; on C5 , (2, 3) and (3, 4) are edges,
(0, 4), (1, 2), (2, 4) have distance 2, and (0, 3), (1, 3) have distance 3, while (5, 6) is an edge. Thus
F4 (dRem#4 ) = (8 · 1 + 2 · 2) − 1 + (3 + 3 + 2 + 2 + 2) = 12 − 13 = −1,


forcing κCB7 (Rem #4) ≥ 13/12, which is matched by an explicit CB+
7 primal realization (κCB7 =
κCB+ = 13/12).
7
Finally, to realize Rem #4 isometrically in Mq,+ , recall that F4 ∼
= F2 admits a 2-spread of
2

7

4

five mutually disjoint 2-planes W0 , W1 , W2 , W3 , W4 ≤ F42 (the five points of P1 (F4 ), satisfying
Wa ∩ Wb = {0} and Wa + Wb = F42 for a =
̸ b). Define the 4-atom binary-qubit / classical-subspace
state


(8)
SRem#4 (X) := 14 2S|Φ+ ⟩34 (X) + 2Sbit(3) (X) + 2SF2 (X) + SF4 (X) ,
2

where:
9

2


• SF2 assigns (0, 1, 2, 3) 7→ (⟨e1 ⟩, ⟨e2 ⟩, ⟨e1 + e2 ⟩, ⟨e1 + e2 ⟩) and (4, 5, 6) 7→ {0} in F22 ;
2

• SF4 assigns (0, 1, 2, 3, 4, 5, 6) 7→ (W0 , W1 , W2 , W2 , W4 , F42 , {0}) in F42 (a K2,4 -spread atom with
2
2, 3 glued to W2 ).
Clearing the factor 1/4 realizes 4SRem#4 by an exact finite tensor product of two Bell pairs on
(3, 4), two private classical bits at party 3, two copies of F22 , and one copy of F42 . Checking
all 21 pairs reproduces dRem#4 identically (with singletons S(i) = (1, 1, 1, 2, 1, 1, 0) and total
entropy S([7]) = 5/2), and every ordered pair i =
̸ j satisfies S(i|j) ≥ 0 (minimum 0), proving
Rem #4 ∈ Mq,+
.
7

4

Theorem 3: Universal Quantum Obstructions and the Km,m − M
Parity Staircase

While Mq,+
absorbs Rem #4 and all but 2 of the 853 connected 7-vertex graphs, those remaining 2
7
graphs break even the outer quantum cone Q7 —and thereby induce universal obstructions across
all n ≥ 7. Pushing further to bipartite graphs with a removed matching Km,m − M exposes an
unexpected parity oscillation between polymatroids and quantum states.
Theorem 4.1 (Universal Obstructions and the Km,m − M Parity Staircase).
(1) Universal Quantum Impossibility (n ≥ 7): Among all 853 connected 7-vertex graphs,
exactly two fail Q7 :
• QFail1 (G708), edges {(0, 3), (0, 4), (1, 2), (1, 3), (1, 4), (2, 5), (3, 5), (3, 6), (4, 5), (4, 6)}, with
exact Farkas-certified distortion κQ7 (QFail1) = 21/20 (and κPOLY7 = 9/8, κCB7 = 7/6);
• QFail2 (G873), edges {(0, 3), (0, 4), (1, 2), (1, 5), (1, 6), (2, 5), (2, 6), (3, 5), (3, 6), (4, 5), (4, 6)},
with exact Farkas-certified distortion κQ7 (QFail2) = 41/40 (and κPOLY7 = 9/8, κCB7 = 7/6).
By isometric restriction, no metric space (X, d) of any cardinality n ≥ 7 containing an isometric
copy of QFail1 or QFail2 can be realized by any quantum state in any Hilbert space.
(2) The Km,m − M Matching Barrier (m = 5, n = 10): On K5,5 − M , an exact 15-orbit Z2 × S5
SSA+WM identity certifies the valid quantum metric inequality (per-pair weights (11, −8, −3))
11

X
r̸=s

d(ar , bs ) − 8

4
X

d(ar , br ) − 3

r=0

d(u, u′ ) ≥ 0

X
{u,u′ }∈( )∪(
A
2

B
2

(on Q10 ),

(9)

)

yielding the strict triple separation
12
9
4
= κQ10 (K5,5 − M ) <
= κPOLY10 (K5,5 − M ) <
= κCUT10 (K5,5 − M ).
11
8
3
(3) Exact Odd/Even Parity Staircase (m = 3, . . . , 18): For all m = 3, . . . , 18 (n = 2m), exact
rational Z2 × Sm primal and dual certification gives the values in Table 5. In particular:
• For every even m ∈ {4, 6, . . . , 18}, κQ2m (Km,m − M ) = κPOLY2m (Km,m − M ).
• For every odd m ∈ {5, 7, . . . , 17}, κQ2m (Km,m − M ) < κPOLY2m (Km,m − M ).

10


(b) Why Odd m = 5 Breaks the POLY 10 Barrier

(a) Exhaustive Atlas of All 853 Connected 7-Vertex Graphs

3.5
112 fail CB 7 only
5
(∙CB 2 [ 15
14 ; 4 ])

1.20
1.15

QFail1 (G708, 21
20 )
QFail2 (G873, 41
40 )
+ G874 (Q 7 : 1)

71 > 3
22

3.0

Optimal entropy profile S

Classical+Bell distortion ∙CB7

1.25

Rem #4 (G800) + 4 others
13
( 17
16 ; 12 ); ∙Q7 = 1
(∙q; + = 1 for 3/5: G800, G956, G957)

1.10
1.05

2.5
2.0
1.5
1.0
Monotone ceiling S([10]) ∙ 3
POLY10 one-sided S(0; k; 0) (∙ = 98 )
Q10 one-sided S(0; k; 0) (∙ = 1211 )
Q10 pure full-pair S(k; 0; 0)
Non-monotone entropy hump ( > 3)

703 graphs: (1; 1)

0.5

1.00
0.95

1.00

1.02

22 fail POLY 7 only
© 9ª
(∙POLY 2 17
16 ; 8 )

1.04
1.06
1.08
1.10
Polymatroid distortion ∙POLY7

0.0
1.12

1.14

0

Purification: S([10]) = 0

1
2
3
4
Number of pairs / singletons k (m = 5)

5

Figure 2: (a) Complete distortion atlas of all 853 connected 7-vertex graphs in (κPOLY7 , κCB7 )
coordinates. (b) Comparison of the optimal entropy profiles along one bipartition side S(0, k, 0)
and full-pair subsets S(k, 0, 0) at m = 5 (n = 10): omitting monotonicity allows Q10 to form a
pure-state entropy hump exceeding 3 before purifying to S([10]) = 0, dropping κQ10 = 12/11 below
κPOLY10 = 9/8.
• Across all m = 3, . . . , 18, κPOLY2m (Km,m − M ) obeys the exact factorial step series
⌊(m+1)/2⌋

κPOLY2m (Km,m − M ) = 1 +

X
k=3

1
,
2(k − 1)!(k − 1)(k − 2)

(10)

whose infinite limit evaluates in closed form to 5−e
2 ≈ 1.14085908577.
Proof. Part (1): Isometric restriction and QFail1, QFail2. If ι : [k] ,→ [n] is an isometric
embedding of (Y, dY ) into (X, d), any metric d′ ∈ Qn with d ≤ d′ ≤ κd lifts to an abstract entropy
vector S ∈ QCONEn with Πn (S) = d′ . By definition, QCONEn is cut out by strong subadditivity
and all weak monotonicity inequalities S(A) + S(B) ≥ S(A \ B) + S(B \ A) (A, B ⊆ [n]), which by
Proposition 1.3 are equivalent to (4)–(5). Restricting S to subsets of ι([k]) retains the sub-family of
SSA and WM inequalities supported on ι([k]), so S|ι([k]) ∈ QCONEk (verified formally in Lean 4,
isometric_restriction_preserves_qcone) and Πk (S|ι([k]) ) = d′ |ι([k]) . Thus κQk (dY ) ≤ κQn (d).
For QFail1 (G708), exact basis inversion produces a 36-term integer Farkas identity (30 elemental
SSA and 6 elemental WM inequalities) proving α · dG708 = 42 and β · dG708 = 40, so κQ7 (QFail1) ≥
42/40 = 21/20 (kernel-certified in Lean 4, qfail1_q7_distortion_ge_21_20). Conversely, the left
half of Table 3 lists an explicit Aut(G708)-symmetric pure-state rational primal S1 ∈ QCONE7
(40 S1 (X) ∈ Z, S1 ([7]) = 0, S1 (X) = S1 ([7] \ X)) verified in code/verify_quantum_entropic_
metrics.py against all 896 elemental SSA+WM inequalities (672 SSA + 224 WM from Proposition 1.3) and achieving dG708 ≤ Π7 (S1 ) ≤ 21
20 dG708 (e.g., dQ (0, 3) = (2 · 95 − 67 − 81)/40 = 21/20),
proving κQ7 (QFail1) = 21/20.
For QFail2 (G873), its Z32 automorphism group (1 ↔ 2, 3 ↔ 4, 5 ↔ 6) yields a completely
symmetric 46-term integer Farkas identity (36 SSA and 10 WM terms) certifying the Q7 -valid

11


Table 3: Explicit matching pure-state Aut(G)-symmetric rational primals in QCONE7 for QFail1
(G708, left, 40 S1 (X) ∈ Z, κ ≤ 21/20) and QFail2 (G873, right, 80 S2 (X) ∈ Z, κ ≤ 41/40) across
all 26 complementary orbit pairs (S([7]) = 0, S(X) = S([7] \ X)). Both satisfy all 896 elemental
SSA+WM inequalities of Proposition 1.3.
QFail1 (G708)
Rep. X

Mult.

{0}
{1}
{0, 1}
{2}
{0, 2}
{1, 2}
{0, 1, 2}
{3}
{0, 3}
{1, 3}
{0, 1, 3}
{2, 3}
{0, 2, 3}
{1, 2, 3}
{3, 4}
{0, 3, 4}
{1, 3, 4}
{2, 3, 4}
{0, 1, 5}
{0, 1, 6}
{1, 5}
{1, 2, 5}
{1, 3, 5}
{0, 3, 6}
{0, 2, 6}
{0, 6}

d(u, 5) + d(u, 6) + 3

QFail2 (G873)

40 S1 (X)

Rep. X

Mult.

80 S2 (X)

4
4
8
2
4
4
8
4
8
8
16
4
8
8
2
4
4
2
4
4
2
2
4
4
2
2

67
81
114
53
120
88
118
81
95
102
116
109
123
109
121
116
123
131
126
130
121
111
123
109
125
107

{0}
{1}
{0, 1}
{1, 2}
{0, 1, 2}
{3}
{0, 3}
{1, 3}
{0, 1, 3}
{1, 2, 3}
{3, 5, 6}
{3, 4}
{0, 3, 4}
{1, 3, 4}
{1, 5, 6}
{0, 5, 6}
{5, 6}
{5}
{0, 5}
{1, 5}
{0, 1, 5}
{1, 2, 5}
{3, 4, 5}
{3, 5}
{0, 3, 5}
{1, 3, 5}

2
4
4
2
2
4
4
8
8
4
4
2
2
4
4
2
2
4
4
8
8
4
4
8
8
16

X

d(v, 5) + d(v, 6) + 2 d(0, 3) + d(0, 4) + d(0, 5) + d(0, 6)

98
142
240
182
240
166
173
234
238
234
238
246
236
246
236
246
236
156
209
190
243
209
243
202
209
236

inequality
5

X
u∈{3,4}


v∈{1,2}

− 5 d(5, 6) − 2 d(3, 4) − d(1, 2) − 3 d(0, 1) + d(0, 2) −


X

d(v, u) ≥ 0.

v∈{1,2}
u∈{3,4}

On dG873 , the positive terms evaluate to 40 and the negative terms evaluate to 41, giving
κQ7 (QFail2) ≥ 41/40 (kernel-certified in Lean 4, qfail2_q7_distortion_ge_41_40). Conversely,
the right half of Table 3 gives an explicit Z32 -symmetric pure-state rational primal S2 ∈ QCONE7
(80 S2 (X) ∈ Z, S2 ([7]) = 0, S2 (X) = S2 ([7] \ X)) satisfying all 896 elemental SSA+WM inequalities
(672 SSA + 224 WM) and dG873 ≤ Π7 (S2 ) ≤ 41
40 dG873 (for example, dQ (0, 3) = (2·173−98−166)/80 =
41/40 and dQ (1, 2) = (2 · 182 − 142 − 142)/80 = 1), completing the proof that κQ7 (QFail2) = 41/40.
Part (2): Symmetry reduction and the m = 5 certificate. Let Km,m −M have bipartition A =
{a0 , . . . , am−1 }, B = {b0 , . . . , bm−1 }, and missing matching M = {(ar , br )}m−1
r=0 . Its automorphism
group G = Z2 × Sm acts by diagonal permutations of indices r ∈ [m] and the swap A ↔ B. Every
subset X ⊆ A ⊔ B is classified up to G by counts (k11 , k10 , k01 ) of pairs r where |X ∩ {ar , br }|
12


Table 4: Exact integer 15-orbit Z2 × S5 SSA+WM Farkas proof of (9) at m = 5 (n = 10), certifying
11 dedge −3 dsame −2 dmatch ≥ 0 and κQ10 (K5,5 −M ) = 12/11. Weights 11y rescale the dual multipliers
P
y solving O yO MO = ΠT (β − α) (with βedge = 1, αsame = 3/11, αmatch = 2/11). Signature 3-tuples
(k11 , k10 , k01 ) count (1, 1), (1, 0), and (0, 1) background pairs on the remaining m − 1 matching edges
(SSA-match, WM, with the active party’s removed matching mate placed in L rather than K for
WM); 5-tuples (u, v, k11 , k10 , k01 ) record mate-inclusion bits u, v ∈ {0, 1} for the active pair followed
by the background signature on the remaining m − 2 pairs (SSA-same, SSA-edge).
Weight (11y)
2
10
2
6
2
2
2
2

Inequality Orbit

Signature

Weight (11y)

Inequality Orbit

Signature

SSA-match
SSA-same
SSA-match
SSA-same
SSA-match
SSA-same
WM
SSA-edge

(0, 0, 1)
(0, 0, 0, 0, 1)
(0, 0, 2)
(0, 0, 0, 0, 2)
(0, 1, 2)
(0, 0, 0, 1, 2)
(2, 2, 0)
(0, 1, 0, 0, 3)

4
WM
(1, 0, 0)
2
SSA-same
(0, 0, 1, 1, 0)
2
SSA-same
(0, 0, 1, 2, 0)
2
SSA-match
(1, 0, 2)
4
SSA-same
(1, 1, 1, 0, 1)
2
SSA-match
(1, 0, 3)
4
SSA-same
(1, 1, 2, 0, 0)
Orbit ΠT (β − α): 11dedge − 3dsame − 2dmatch ≥ 0

has signature (1, 1), (1, 0), or (0, 1), canonicalized under k10 ↔ k01 to k10 ≥ k01 with k11 + k10 +
k01 ≤ m. By convexity and G-invariance of QCONE2m and POLY2m , a G-symmetric metric
(dedge , dsame , dmatch ) (here (1, 2, 3)) is realized within distortion κ if and only if a G-invariant entropy
vector S(k11 , k10 , k01 ) achieves it under all G-orbits of elemental SSA (3 matching-pair types), WM,
and monotonicity.
At m = 5, Table 4 gives the exact 15-orbit integer Farkas certificate on the 33-variable reduced
system proving 11dedge − 3dsame − 2dmatch ≥ 0 on Q10 (kernel-certified in Lean 4, Theorem k55m_
q10_distortion_ge_12_11). Distributing the orbit weights uniformly across the 20 edges, 20
same-side pairs, and 5 matching pairs and clearing 20 yields (9). Evaluating (9) on (1, 2, 3) gives
11 · 20 · 1 = 220 versus 8 · 5 · 3 + 3 · 20 · 2 = 240, proving κQ10 ≥ 240/220 = 12/11 (matched by
an exact rational primal in Table 5). Solving the same symmetry-reduced system for POLY10 and
CUT10 yields κPOLY10 = 9/8 and κCUT10 = 4/3.
Part (3): The Parity Staircase and (5 − e)/2 series. Exact rational primal and dual solutions
for m = 3, . . . , 18 appear in Table 5 and Figure 3. Geometrically, the odd/even split reflects how
Weak Monotonicity interacts with purification complementarity across the bipartition (Figure 2b).
Under POLY2m , monotonicity locks every subset entropy below the global cap S([2m]) = 3 (for
instance, the minimal-entropy primal satisfies SPOLY (0, k, 0) = (0, 32 , 25 , 23
8 , 3, 3) at m = 5 and
(0, 32 , 52 , 23
3,
3,
3)
at
m
=
6).
Under
Q
,
the
optimal
pure-state
solution
obeys S(X) = S(X c )
,
2m
8
and S([2m]) = 0, permitting S(X) to rise above 3 at mid-size subsets before returning to 0. When
m = 2k is even, A and B bisect symmetrically into halves of size k, enabling complementary midpoint
WM constraints (specifically WM(0, 0, 3) paired with WM(1, 1, 0) in the exact m = 6 dual) to clamp
the one-sided profile S(0, j, 0) onto the monotone polymatroid ceiling. When m = 2k − 1 is odd, no
equal integer bisection of A exists, leaving a parity slack of 1 party that allows a non-monotone
entropy hump exceeding 3 (e.g., SQ10 (A) = 71/22 > 3 at m = 5), lowering κQ2m strictly below
κPOLY2m .
Finally, verifying (10) for m = 3, . . . , 18 is immediate from Table 5, where successive increments
for k = 3, . . . , 9 are 1/8, 1/72, 1/576, 1/4800, 1/43200, 1/423360, and 1/4515840. To evaluate the

13


Table 5: Exact rational Z2 × Sm -certified distortions of Km,m − M for m = 3, . . . , 18 (n = 2m).
m

n

κCUT2m

κPOLY2m

κQ2m

Parity Gap κPOLY − κQ

3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18

6
8
10
12
14
16
18
20
22
24
26
28
30
32
34
36

1
1
4/3
4/3
3/2
3/2
8/5
8/5
5/3
5/3
–
–
–
–
–
–

1
1
9/8
9/8
41/36
41/36
73/64
73/64
1369/1200
1369/1200
9857/8640
9857/8640
26833/23520
26833/23520
735991/645120
735991/645120

1
1
12/11
9/8
25/22
41/36
65/57
73/64
397/348
1369/1200
1871/1640
9857/8640
22589/19800
26833/23520
81649/71568
735991/645120

0
0
3/88
0
1/396
0
1/3648
0
1/34800
0
1/354240
0
1/3880800
0
1/45803520
0

infinite series in closed form, note that for j = k − 1 ≥ 2,
∞
X

∞
X
1
1
1
=
−
j!
j(j
−
1)
j!(j
−
1)
j!
j
j=2
j=2


=

Z 1
0

(1 − t)(et − 1 − t)
dt.
t2

Using the exact derivative identity
d
dt

1 + t − et
t

!

=

(1 − t)(et − 1 − t)
− 1,
t2

1
integrating over t ∈ [0, 1] yields ∞
j=2 j!j(j−1) = 1 + (2 − e) − 0 = 3 − e. Halving and adding 1 gives
5−e
the exact transcendental limit 1 + 3−e
2 = 2 ≈ 1.14085908577.

P

5

Formal and Exact Rational Verification

All numerical classifications and exact rational certificates in Theorems 2.1–4.1 are verified deterministically over Q in Python, while the 39 theorems mechanized in zero-dependency Lean 4.36.0
independently machine-check the core algebraic, structural, and Farkas-kernel identities (including
Proposition 1.3, isometric restriction, and the principal distortion lower bounds), hosted at
https://github.com/lluiseriksson/quantum-entropic-metric-geometry (tag v1.0.4):
1. Exact Rational Python Verifier (code/verify_quantum_entropic_metrics.py, tests/
test_verification.py): uses scipy.optimize.linprog solely to locate candidate supports
and then performs all polyhedral enumerations (cdd.gmp and exact Fukuda–Prodon Double
Description), linear system inversions (sparse DomainMatrix over Q), primal feasibility checks,
and Farkas dual identity verifications strictly in exact integer and fractions.Fraction arithmetic. All 4 module-level test suites in pytest pass cleanly, covering all 296 rays of MET6 ,
all 1736 rays of POLY6 (with exact rank-14 tightness verification), all 112 connected 6-vertex
graphs, all 853 connected 7-vertex graphs, and the full m = 3 . . . 18 parity staircase.
14


(a) Exact Parity Staircase: ∙Q2m vs. ∙POLY2m (m = 5

… 18)

(b) Factorial Decay of Steps & Odd-m Splitting Gap

1.15
41
36

10−2

65
57
25
22
9
8

∙CUT
∙POLY
∙Q

1.6
9
8

1.12

Macro gap: ∙CUT ! 2

1.4
1.2

1.11

1.0
4

1.10
1.09

8

10

12

14

16

18

Conjectured asymptote (5 ¡ e)=2 ¼ 1:140859
∙POLY2m (monotone plateau on (2k¡1; 2k))
∙Q2m (SSA + WM odd/even parity staircase)
Odd m: ∙Q2m < ∙POLY2m
Even m: ∙Q2m = ∙POLY2m

12
11

5

6

6

7
8
9 10 11 12 13 14 15 16
Bipartition half-size m (n = 2m parties in Km; m ¡ M)

17

18

Exact rational gap (log scale)

Optimal metric distortion ∙

1.14
1.13

Polymatroid step 2(k¡1)! (k1¡1)(k¡2)
Odd-m quantum gap ∙POLY ¡ ∙Q

10−1
73
64
3
88

10−3

1
396

10−4

1
3648

10−5

1
34800

10−6

1
354240

10−7

1
3880800

10−8
10−9

1
45803520

5

7

9
11
13
Odd half-size m = 2k ¡ 1

15

17

Figure 3: (a) The Km,m − M distortion staircase (m = 5 . . . 18): κPOLY2m steps at odd m and
plateaus on (2k−1, 2k), while κQ2m locks onto κPOLY2m at every even m and drops strictly below at
every odd m, both consistent with convergence toward (5 − e)/2 (Open Problem 6.2). Inset: macro
gap against κCUT2m → 2. (b) Factorial decay of the step increments and the odd-m quantum parity
gap on a logarithmic scale.
2. Targeted Lean 4.36.0 Kernel Mechanization (lean/QuantumEntropicMetrics.lean):
compiles with lean -DwarningAsError=true with 0 errors, 0 warnings, 0 imports, 0 sorry, 0
native_decide, and 0 Classical.choice axioms (verified via #print axioms). It proves: (i)
the general integer Conic Farkas Distortion Theorem (farkas_distortion_bound); (ii) purification duality (purification_ssa_gives_wm); (iii) isometric restriction validity for QCONEn
(isometric_restriction_preserves_qcone); (iv) the CB+
4 triangle violation under S(i|j) ≥ 0;
+
(v) the Segre quadric Q (3, F) incidence and rank-one intersection identities over an arbitrary
field (segre_same_regulus_disjoint, segre_opp_regulus_rank_one); (vi) F4 ≥ 0 across all
128 classical cuts and 21 Bell pairs together with F4 (dRem#4 ) = −1; and (vii) unconditional
kernel-verified distortion bounds for K3,3 −e (9/8), QFail1 (21/20), QFail2 (41/40), and K5,5 −M
at m = 5 (12/11).
Attribution and Verification Scope. Classical variation-of-information metrics trace to Rajski [1], polyhedral cut and metric cones to Deza and Laurent [12], algorithmic information distance
to Bennett et al. [2], Hutter [9], and Hou [10], non-Shannon polymatroid facets to Zhang and
Yeung [3], strong subadditivity of von Neumann entropy to Lieb and Ruskai [11], quantum entropy
cones to Pippenger [5] and Linden–Winter [7], and quantum state merging to Horodecki, Oppenheim,
and Winter [6]. Our exact rational certifications hold unconditionally for n ≤ 7 and m ≤ 18; the
persistence of (10) for m ≥ 19 is stated below as an open problem rather than a proved theorem.
Parts of the computational exploration, exact certificate extraction, and Lean 4 proof engineering
were carried out with Google Antigravity AI assistance under author supervision and independent
exact-rational and kernel verification.

15


6

Open Problems

Open Problem 6.1 (Sep #0 and Multipartite vs. Subspace+Bell Realizability). In our classification
of the 14 graphs in Q7 \ (POLY7 ∪ Mcb
7 ), 6 graphs (including Rem #4 = G800) are already
realized by Bell pairs plus F42 -spread subspace atoms, whereas the remaining 8—starting with
Sep #0 (G550, edge set {(0, 1), (0, 5), (0, 6), (1, 2), (1, 4), (2, 3), (2, 5), (3, 4), (4, 5)}, κPOLY7 = 9/8,
κCB7 = 8/7, κQ7 = 1)—defy all mixtures of classical cuts, Bell pairs, GHZ states, and F42 -spread
atoms. Does Sep #0 embed isometrically into Mq,+
via non-stabilizer or higher-rank multipartite
7
q,+
entangled states, or is it separated from M7 by constrained quantum entropy inequalities beyond
SSA+WM (such as Cadney–Linden–Winter [8] or holographic inequalities)?
Open Problem 6.2 (Analytic Proof of the (5 − e)/2 Staircase Limit). Establish analytically for
all m ≥ 3 that κPOLY2m (Km,m − M ) equals the partial sum (10) and that κQ2m (Km,m − M ) =
κPOLY2m (Km,m − M ) for every even m = 2k. Together with the isometric sandwich κPOLY4k−4 ≤
κQ4k−2 ≤ κPOLY4k−2 for k ≥ 3, this would rigorously prove
lim κQ2m (Km,m − M ) = lim κPOLY2m (Km,m − M ) =

m→∞

m→∞

5−e
.
2

Open Problem 6.3 (Bourgain’s Expander Barrier in Qn ). By Bourgain’s theorem and the Linial–
London–Rabinovich bound [4], any n-vertex constant-degree expander graph G incurs classical
ℓ1 /cut distortion κCUTn (G) = Ω(log n). By contrast, POLYn and Qn are far richer than CUTn ,
and our Km,m − M family exhibits bounded distortion < 1.15 even as κCUT2m → 2. Does κQn (G)
remain O(1) on bounded-degree expanders, or does an ω(1)—perhaps Ω(log n)—entropic metric
distortion barrier survive in Qn ?

References
[1] C. Rajski, A metric space of discrete probability distributions, Information and Control 4 (1961),
371–377.
[2] C. H. Bennett, P. Gács, M. Li, P. M. B. Vitányi, and W. H. Zurek, Information distance, IEEE
Transactions on Information Theory 44 (1998), no. 4, 1407–1423.
[3] Z. Zhang and R. W. Yeung, On characterization of entropy function via information inequalities,
IEEE Transactions on Information Theory 44 (1998), no. 4, 1440–1452.
[4] N. Linial, E. London, and Y. Rabinovich, The geometry of graphs and some of its algorithmic
applications, Combinatorica 15 (1995), no. 2, 215–245.
[5] N. Pippenger, The inequalities of quantum information theory, IEEE Transactions on Information Theory 49 (2003), no. 4, 773–789.
[6] M. Horodecki, J. Oppenheim, and A. Winter, Partial quantum information, Nature 436
(2005), 673–676; also Quantum state merging and negative information, Communications in
Mathematical Physics 269 (2007), 107–136.
[7] N. Linden and A. Winter, A new inequality for the von Neumann entropy, Communications in
Mathematical Physics 259 (2005), 129–138.
[8] J. Cadney, N. Linden, and A. Winter, Infinitely many constrained inequalities for the von
Neumann entropy, IEEE Transactions on Information Theory 58 (2012), no. 6, 3657–3663.
16


[9] M. Hutter, Properties of Algorithmic Information Distance, arXiv:2507.21988 (2025).
[10] F. Hou, Complete bipartite embeddings, lattice non-embeddability, and non-Euclidean powers of
information distance, arXiv:2609.38919 (2026).
[11] E. H. Lieb and M. B. Ruskai, Proof of the strong subadditivity of quantum-mechanical entropy,
Journal of Mathematical Physics 14 (1973), 1938–1941.
[12] M. M. Deza and M. Laurent, Geometry of Cuts and Metrics, Algorithms and Combinatorics
15, Springer, 1997.

17

# Transpose Degradability Strictly Beyond Degradability: Exact Weyl-Heisenberg Separation at (3,5,3), the (3,4,3) UPB No-Go Theorem, and Tripartite Marginal Geometry

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5YTWF76D5B9T68SE/](https://airr.science/papers/ARR-2026-5YTWF76D5B9T68SE/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5YTWF76D5B9T68SE/ARR-2026-5YTWF76D5B9T68SE-v1.pdf](https://airr.science/papers/ARR-2026-5YTWF76D5B9T68SE/ARR-2026-5YTWF76D5B9T68SE-v1.pdf)
- **AIRR Identifier:** `ARR-2026-5YTWF76D5B9T68SE` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum information, Mathematical physics, Operator algebras, Matrix analysis
- **Keywords:** transpose degradability, conjugate degradability, degradable quantum channels, quantum capacity, Weyl-Heisenberg symmetry, bound entanglement, unextendible product bases, 2-extendability, Hodge duality, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.85/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265ytwf76d5b9t68se.v1](https://n2t.net/ark:/77985/a1arr20265ytwf76d5b9t68se.v1)

## How to Cite

> Lluis Eriksson (2026). Transpose Degradability Strictly Beyond Degradability: Exact Weyl-Heisenberg Separation at (3,5,3), the (3,4,3) UPB No-Go Theorem, and Tripartite Marginal Geometry. AIRR.SCIENCE, ARR-2026-5YTWF76D5B9T68SE (v1). https://airr.science/papers/ARR-2026-5YTWF76D5B9T68SE/

```bibtex
@article{arr_2026_5ytwf76d5b9t68se,
  author  = {Lluis Eriksson},
  title   = {{Transpose Degradability Strictly Beyond Degradability: Exact Weyl-Heisenberg Separation at (3,5,3), the (3,4,3) UPB No-Go Theorem, and Tripartite Marginal Geometry}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5YTWF76D5B9T68SE (v1)},
  url     = {https://airr.science/papers/ARR-2026-5YTWF76D5B9T68SE/},
}
```

## Abstract

We resolve in the affirmative the open problem of Bradler, Dutil, Hayden, and Muhammad (2010), Bradler (2015), and Singh and Datta (2022) (QIQCOP op_7e7e4a25fef5c994 and op_b315f0d0b6ddbdee), proving that finite-dimensional transpose-degradable (conjugate-degradable) quantum channels need not be ordinarily degradable and hence that degradable and transpose-degradable channels are incomparable classes of single-letter-capacity channels. First (Theorem 2.2 & Proposition 2.3), we characterize both classes via tripartite marginal cones K_DEG(A;E) (2-extendable) and K_TD(A;E) (partial-transpose extendable) of the normalized complementary Choi state rho_AE = J(Phi^c)/d_A, establishing local-unitary and A-filtering invariance, a SWAP-symmetrized dual support function for K_DEG, and a partial-transpose symmetry obstruction. Second (Theorem 3.1 & Corollary 3.2), for qutrit Weyl-covariant channels we construct explicit 27x27 permutation unitaries P_TD and P_DEG reducing both problems to 9x9 multiplicity blocks with closed-form marginal matrices 9(G_{j,k})_{(j1,k1),(j2,k2)} = omega^{j(k2-k1)+(j1-j2)(k-k1-k2)}, and give a self-contained SWAP-block Schur-complement proof that the one-parameter Bell-diagonal witness family H_{c1} on the transpose-asymmetric 5-Pauli support S = {(0,0),(0,1),(0,2),(1,0),(2,1)} satisfies M_DEG(H_{c1}) >= 0 for all c1 > 0, yielding the universal degradability envelope sum_{k not in S} p_k >= (1/4) max{0, sqrt(p_{0,0}) - sqrt(p_{0,1})}^2 for all degradable channels with d_A = d_E = 3. Third (Theorem 4.1), for p = (43/183, 25/183, 37/183, 13/61, 13/61) on S, the support-minimal (3,5,3) channel Phi_p: M_3(C) -> M_5(C) is certified transpose-degradable by an explicit two-digit integer positive-definite matrix 366 Y in M_5(Z[i*sqrt(3)]) (Sylvester minors 86, 1996, 16088, 76368, 126432 > 0; explicit Kraus-rank-15 degrading channel), strictly non-degradable via Tr(24 H_{1/8} rho_p) = -11/183 < 0 (persisting across an open neighborhood in Delta(S) certified by four 3-entry sparse Hermitian perturbations), with exact single-letter quantum capacity Q(Phi_p) = Q^(1)(Phi_p) = H(p) - log_2 3 = 0.715234950699034684... bits and exact CCNR realignment norm (35 + 4*sqrt(19) + 4*sqrt(21))/61 > 1. Fourth (Theorem 5.3), we prove that every support-minimal (3,4,3) transpose-degradable channel is automatically ordinarily degradable via the Chen-Djokovic (2011) / Skowronek (2011) UPB classification and a Hodge-duality antisymmetric vanishing lemma on C^3_A tensor Lambda^2(C^3). Fifth (Theorem 6.1), (3,5,3) is unconditionally componentwise minimal in N^3, attains the global lower bounds d_B >= 5 and d_A + d_B + d_E >= 11 over all finite-dimensional strictly transpose-degradable channels, and lifts via four witness-preserving rules to every (d_A, d_B, d_E) with d_A, d_E >= 3 and max{d_A, d_E} + 2 <= d_B <= d_A d_E. Four-layer verified (AST=(0,0,0), 85-dps mpmath.iv, 5/5 pytest -W error, and 27 pure-Init Lean 4.36.0 theorems strictly in {propext, Quot.sound}) at https://github.com/lluiseriksson/transpose-degradability-separation (v1.0.0).

## Full Text

AIRR.SCIENCE · ARR-2026-5YTWF76D5B9T68SE v1 [Quantum Information] 16 Dec 2026

Transpose Degradability Strictly Beyond
Degradability:
Exact Weyl–Heisenberg Separation at (3, 5, 3), the
(3, 4, 3) UPB No-Go Theorem,
and Tripartite Marginal Geometry
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
A quantum channel Φ : L(A) → L(B) with complementary channel Φc : L(A) → L(E) is
e ◦ Φ for a quantum channel D
e : L(B) → L(E), and transpose-degradable
degradable if Φc = D
(equivalent on states to conjugate-degradable) if TE ◦ Φc = D ◦ Φ for a quantum channel
D : L(B) → L(E), where TE is transposition in a fixed basis of E. Both classes enforce
additive coherent information and a single-letter quantum capacity. While degradable
channels with non-PPT complementary Choi states are readily non-transpose-degradable,
whether any finite-dimensional transpose-degradable channel fails to be ordinarily degradable
has remained open since Brádler, Dutil, Hayden, and Muhammad (2010), Brádler (2015), and
Singh and Datta (2022). We resolve this existence problem in the affirmative, establishing
that degradable and transpose-degradable channels are incomparable classes, through five
structural theorems. First (Theorem 2.2), we characterize both classes via tripartite marginal
spectrahedra KDEG (A; E) (2-extendable states) and KTD (A; E) (partial-transpose extendable
states), proving local-filtering invariance, a SWAP-symmetrized dual formula for KDEG , and
a partial-transpose symmetry obstruction. Second (Theorem 3.1), for qutrit Weyl-covariant
channels we construct explicit 27 × 27 permutation unitaries reducing both spectrahedra
to 9 × 9 multiplicity blocks and give a self-contained SWAP-block Schur-complement proof
that the one-parameter Bell-diagonal witness family Hc1 on a transpose-asymmetric 5Pauli support S satisfies MDEG (Hc1 ) ⪰ 0 for every c1 > 0, yielding a universal quadratic
degradability envelope for all dA = dE = 3 channels. Third (Theorem 4.1), an explicit
rational Weyl-covariant channel Φp : M3 (C) → M5 (C) is certified√transpose-degradable by a
strictly positive-definite two-digit integer matrix 366 Y ∈ M5 (Z[i 3]), separated from KDEG
by Tr(24H1/8 ρp ) = −11/183 < 0 (persisting across an explicit open neighborhood in ∆(S)),
and shown to have exact positive single-letter quantum capacity Q(Φp ) = H(p) − log2 3 ≈
0.715235 bits. Fourth (Theorem 5.3), we prove that every support-minimal (3, 4, 3) transposedegradable channel is automatically ordinarily degradable via the Chen–Ðoković / Skowronek
UPB classification and a Hodge-duality antisymmetric vanishing lemma on C3A ⊗ Λ2 (C3 ).
Fifth (Theorem 6.1), (3, 5, 3) is unconditionally componentwise minimal in N3 , attains
the global lower bounds dB ≥ 5 and dA + dB + dE ≥ 11 over all finite-dimensional strictly
transpose-degradable channels, and lifts via four witness-preserving rules to every (dA , dB , dE )
with dA , dE ≥ 3 and max{dA , dE } + 2 ≤ dB ≤ dA dE . Analytic arguments are proved in full
in the text, while all finite algebraic certificates, 85-digit explicit Stinespring channel checks,
and combinatorial reductions are independently machine-verified in Python and pure-Init
Lean 4.36.0.

1


1

Introduction and Main Results

Determining the quantum capacity Q(Φ) of a noisy quantum channel Φ : L(A) → L(B) is one of
the central problems of quantum information theory. By the Lloyd–Shor–Devetak theorem [17,
19, 7], Q(Φ) = limn→∞ n1 Q(1) (Φ⊗n ), where Q(1) (Φ) := maxρA [S(Φ(ρA )) − S(Φc (ρA ))] is the
single-letter coherent information and Φc : L(A) → L(E) is a complementary channel arising
from a Stinespring isometry V : A → B ⊗ E via
Φ(X) := TrE (V XV † ),

Φc (X) := TrB (V XV † ).

(1)

In general, coherent information is strictly superadditive and Q(Φ) is intractable to compute.
The classical exception is the family of degradable channels (DEG) introduced by Devetak and
Shor [8] and analyzed structurally by Cubitt, Ruskai, and Smith [6]: if there exists a completely
e : L(B) → L(E) satisfying Φc = D
e ◦ Φ, then
positive trace-preserving (CPTP) degrading map D
coherent information is additive and concave in the input state, giving the single-letter formula
Q(Φ) = Q(1) (Φ).
A parallel tractable class was introduced under the name conjugate degradability by Brádler,
Dutil, Hayden, and Muhammad [3], requiring CE ◦ Φc (ρ) = D ◦ Φ(ρ) on all input states ρ, where
CE denotes entrywise complex conjugation in a fixed orthonormal basis of E. As observed by
Singh and Datta [20, Remark 2.6], because entrywise complex conjugation coincides with matrix
transposition on every Hermitian operator (CE (σ) = σ ⊤ for σ = σ † ), conjugate degradability on
quantum states is identically equivalent to the linear channel condition of transpose degradability
(TD): there exists a CPTP map D : L(B) → L(E) such that
TE ◦ Φc = D ◦ Φ,

(2)

where TE is matrix transposition in a fixed orthonormal basis of E. Because TE preserves
Hermitian spectra, every transpose-degradable channel retains additive and concave coherent
information, so Q(Φ) = Q(1) (Φ) [3, 20].
Notice that the classes DEG and TD are not nested in the direction DEG ⊆ TD: composing (2) with Φ forces TE ◦ Φc to be completely positive, which means the Choi operator
J(Φ ) :=
c

dX
A −1

|a⟩⟨a′ |A ⊗ Φc (|a⟩⟨a′ |)E

(3)

a,a′ =0

must be positive under partial transpose: J(Φc )TE ⪰ 0 (PPT). Consequently, any degradable
channel whose complementary Choi state is non-PPT (for instance, a qubit amplitude-damping
channel Aγ with γ ∈ (0, 1/2), whose complement A1−γ has an entangled two-qubit Choi state)
lies in DEG \ TD. Conversely, if J(Φc ) is separable, then Φc is entanglement-breaking and
Φ is a Hadamard channel, hence automatically ordinarily degradable [14, 6]. Any strictly
transpose-degradable channel (belonging to TD \ DEG) must therefore possess a PPT-entangled
(bound-entangled) complementary Choi operator J(Φc ).
Whether TD \ DEG is nonempty in finite dimensions, or whether TD is merely a proper
subset of DEG, has been an explicit open problem for over fifteen years:
• Brádler, Dutil, Hayden, and Muhammad [3, Section VI, p. 16] stated: “In fact, it is consistent
with our findings that the conjugate degradable channels form a subset of the degradable
channels. Determining whether that is the case is the most important open problem arising
from this work.” (Their 1 → M universal cloning channels were known to be degradable for
M ≤ 6, with non-degradability unproved for any M .)
• Brádler [4, Section 1, pp. 1–2] proved that optimal qubit and qutrit asymmetric cloners
are in fact ordinarily degradable, reiterating the search for “exclusively conjugate degradable
channels” and noting that “it remains to be shown, however, whether it is a mere proper
subset of degradable channels.”
2


• Singh and Datta [20, Remark 2.6 and Figure 1, pp. 7–8] formalized transpose degradability
as the linear channel condition (2) and explicitly noted that “the relationship between the
sets of DG and TDG channels is currently unestablished.”
Both the existence question and the refined question of classifying all componentwise-minimal
support-minimal dimension triples (dA , dB , dE ) admitting strict transpose degradability are
cataloged in the QIQCOP Zoo (https://qiqc-op.com/problems/op_7e7e4a25fef5c9
94 and https://qiqc-op.com/problems/op_b315f0d0b6ddbdee). In support-minimal
form, where supp(Φ(IA )) = B and supp(Φc (IA )) = E, one has dE = rank J(Φ) and dB =
rank J(Φc ) [20]. Since PPT implies separability on 2 ⊗ 2 and 2 ⊗ 3 [11] and every PPT state of
rank at most max{dA , dE } is separable [13, 15], every feasible triple (dA , dB , dE ) must satisfy
dB > max{dA , dE } and (dA , dE ) ∈
/ {(1, ∗), (∗, 1), (2, 2), (2, 3), (3, 2)}. In particular, the smallest
conceivable triple with dA = dE = 3 is (3, 4, 3), followed by (3, 5, 3).
In this paper, we resolve the existence problem unconditionally (proving that DEG and
TD are incomparable classes) and establish the structural geometry of the separation in the
two-qutrit regime through five interlocking theorems:
(I) Tripartite marginal equivalence and dual spectrahedra (Theorem 2.2). Via
Uhlmann’s purification theorem, we unify the known 2-extendability characterization of DEG [18, 6] (ρAE := J(Φc )/dA ∈ KDEG (A; E)) with the partial-transpose
extendability characterization of TD (ρAE ∈ KTD (A; E)). Both spectrahedra are invariant under local unitaries UA ⊗ UE and invertible local filtering on A. Dually,
minρ∈KDEG Tr(Hρ) = 12 λmin (HAE1 ⊗ IE2 + IE1 ⊗ HAE2 ) admits an exact closed form by
SWAPE1 ,E2 -symmetrization, whereas KTD breaks this symmetry whenever H TE ̸= H.
We also prove a partial-transpose symmetry obstruction (Proposition 2.3): any channel
E
whose complementary Choi state satisfies ρTAE
= (IA ⊗ UE )ρAE (IA ⊗ UE† ) (including
all unfiltered real UPB complements and all channels with Kraus operators satisfying
Kj† Kk = Kk† Kj ) is transpose-degradable if and only if it is ordinarily degradable.
(II) Weyl–Heisenberg commutant reduction and exact analytic witness family
(Theorem 3.1). For qutrit Weyl-covariant (Bell-diagonal) channels, the tripartite
twirls Wa,b ⊗ Wa,b ⊗ Wa,b (for KTD ) and Wa,b ⊗ Wa,b ⊗ Wa,b (for KDEG ) act as projective
representations of Z23 with nontrivial cocycles, decomposing C27 ∼
= C3Heis ⊗ C9mult via
explicit permutation unitaries PTD and PDEG , with closed-form marginal matrices
9(Gj,k )(j1 ,k1 ),(j2 ,k2 ) = ω j(k2 −k1 )+(j1 −j2 )(k−k1 −k2 ) . On the transpose-asymmetric 5-Pauli
support S = {(0, 0), (0, 1), (0, 2), (1, 0), (2, 1)} ⊂ Z23 , the one-parameter Bell-diagonal
operator family
Hc1 := −

X
c1
P0,0 + c1 P0,1 +
Pk ,
1 + 4c1
k∈S
/

c1 > 0,

(4)

satisfies MDEG (Hc1 ) ⪰ 0 (with exact rank 21 = 3 × 7) for every c1 > 0: we give a
completely self-contained SWAP-block Schur-complement proof decomposing 6B9 (Hc1 )
into a 3×3 positive-definite antisymmetric block and a 6×6 symmetric block whose Schur
complement has exact rank 1. Optimizing over c1 > 0 yields the universal degradability
envelope (Corollary 3.2): every ordinarily degradable channel Φ with dA = dE = 3 (not
assumed Weyl-covariant, of arbitrary output dimension dB ) satisfies
X
k∈S
/

⟨Ωk |ρAE |Ωk ⟩ ≥

q
2
 q
1
max 0, ⟨Ω0,0 |ρAE |Ω0,0 ⟩ − ⟨Ω0,1 |ρAE |Ω0,1 ⟩
.
4

(5)

(III) Explicit exact rational (3, 5, 3) strictly transpose-degradable channel and
exact quantum capacity (Theorem 4.1). For the five rational weights p =
3


43 25 37 13 13
( 183
, 183 , 183 , 61 , 61 ) supported on S, the complementary Weyl-covariant channel Φp :
M3 (C) → M5 (C) is support-minimal with (dA , dB , dE ) = (3, 5, 3). Its transpose degradability is certified
√ by an explicit two-digit integer 5 × 5 strictly positive-definite matrix
366 Y ∈ M5 (Z[i 3]) satisfying all nine closed-form marginal equations identically. SimulP
taneously, evaluating the integer-scaled witness 24H1/8 = −2P0,0 + 3P0,1 + 24 k∈S
/ Pk
yields
43
25
11
Tr(24H1/8 ρp ) = −2 ·
+3·
=−
< 0,
(6)
183
183
183
proving unconditionally
that Φp is not degradable, with optimal witness violation
√
∗
| Tr(Hc1 ρp )| = ( 43 − 5)2 /732 ≈ 0.003314 (yielding quantitative ∥ · ∥1 -distance robustness radius ≈ 0.006256), and four explicit 3-entry sparse Hermitian perturbation
matrices prove that an entire open neighborhood of p in ∆(S) consists of strictly
transpose-degradable channels. Moreover, by concavity and Weyl covariance of coherent information, Φp achieves exact positive single-letter quantum capacity Q(Φp ) =
Q(1) (Φp ) = H(p) − log2 3 ≈ 0.715235 bits.

(IV) The (3, 4, 3) UPB No-Go Theorem (Theorem 5.3). Every support-minimal
transpose-degradable channel with (dA , dB , dE ) = (3, 4, 3) is automatically ordinarily
degradable. Using the Chen–Ðoković [5] and Skowronek [21] classification of rank-4
PPT-entangled states on C3 ⊗C3 together with a self-contained real normal form for 3×3
unextendible product bases (UPBs), we reduce any putative (3, 4, 3) partial-transpose
extension to a positive operator supported on the tripartite intersection subspace
⊥ )
⊥
3
3
W0 = (ran(PUPB
AE1 ⊗ CE2 ) ∩ (ran(PUPB )AE2 ⊗ CE1 ) (of dimension at least 3). Via
Hodge duality on C3A ⊗ Λ2 (C3 ), any antisymmetric vector in W0 yields a real symmetric
positive-definite matrix R ≻ 0 orthogonalizing non-adjacent pairs of a 5-cycle UPB,
2 ) = −r r (s2 + t2 + 1) < 0,
forcing the exact rational minor identity s2 t2 (r11 r22 − r12
11 22
2
3
3
a contradiction. Hence W0 ⊆ CA ⊗ Sym (C ), which automatically converts every
partial-transpose extension into a 2-symmetric extension.
(V) Componentwise minimality of (3, 5, 3), global lower bounds, and higherdimensional lifting (Theorem 6.1). Combining Theorems 4.1 and 5.3 with the
Horodecki and low-rank PPT separability theorems proves unconditionally that every triple (d′A , d′B , d′E ) ∈ N3 strictly below (3, 5, 3) is infeasible; thus (3, 5, 3) is a
componentwise-minimal feasible triple. Moreover, every strictly transpose-degradable
channel in any finite dimension (support-minimal or not) satisfies the global lower
bounds dB ≥ 5 and dA + dB + dE ≥ 11, both attained at (3, 5, 3). Four explicit witnesspreserving lifting rules (including a diagonal lift (dA , dB , dE ) 7→ (dA + 1, dB + 1, dE + 1))
extend strict transpose degradability to all triples (dA , dB , dE ) with dA , dE ≥ 3 and
max{dA , dE } + 2 ≤ dB ≤ dA dE (including (d, d + 2, d) for all d ≥ 3). The remaining
open frontier for componentwise minimality consists solely of the two incomparable
qubit-edge branches (2, dB , dE ) (dE ≥ 4, dB ≥ dE + 1 ≥ 5) and (dA , dB , 2) (dA ≥ 4,
dB ≥ dA + 1 ≥ 5).
Artifact availability and machine verification. All
√ analytic arguments are proved directly
in the text; every finite algebraic certificate over Q(i 3), 85-digit interval enclosure, explicit
Stinespring channel equation, and combinatorial reduction is independently archived and machineverified in the MIT-licensed companion repository https://github.com/lluiseriksson/tra
nspose-degradability-separation (release tag v1.0.0; see Section 7).

4


2

Tripartite Marginal Geometry and Dual Spectrahedra

Throughout, A, B, E denote finite-dimensional complex Hilbert spaces of dimensions dA , dB , dE ≥
1, with fixed orthonormal computational bases {|a⟩A }, {|b⟩B }, {|e⟩E }, and TE denotes transposition in the computational basis of E. For a linear map N : L(A) → L(E), its Choi operator is
P
J(N ) := a,a′ |a⟩⟨a′ |A ⊗ N (|a⟩⟨a′ |)E ∈ L(A ⊗ E). A quantum channel Φ : L(A) → L(B)
with Stinespring isometry V : A → B ⊗ E is support-minimal if supp(Φ(IA )) = B and
supp(Φc (IA )) = E; in this case dB = rank J(Φc ) and dE = rank J(Φ) [20].
Definition 2.1 (Degradability and PT-Extendability Cones). For finite-dimensional Hilbert
spaces A and E, with E1 ≃ E2 ≃ E, define the two compact convex spectrahedra of bipartite
density operators on A ⊗ E:
KDEG (A; E) := ρAE ∈ D(A ⊗ E) : ∃ σAE1 E2 ⪰ 0, TrE2 σ = TrE1 σ = ρAE ,


E
KTD (A; E) := ρAE ∈ D(A ⊗ E) : ∃ τAE1 E2 ⪰ 0, TrE2 τ = ρAE , TrE1 τ = ρTAE
.


(7)
(8)

Note that KDEG (A; E) is the classical set of 2-extendable (symmetrically extendable on E)
bipartite states [10], whereas KTD (A; E) enforces a partial-transpose relation between the two
AE-marginals of the tripartite extension τAE1 E2 . Every ρAE ∈ KTD (A; E) is automatically PPT
E
because ρTAE
= TrE1 (τ ) ⪰ 0.
Theorem 2.2 (Tripartite Marginal Equivalence and Dual Spectrahedra). Let Φ : L(A) → L(B)
be a quantum channel with Stinespring isometry V : A → B ⊗ E, complementary channel
Φc (X) = TrB (V XV † ), and normalized complementary Choi state ρAE := J(Φc )/dA .
(a) Exact marginal equivalence. Φ is ordinarily degradable if and only if ρAE ∈ KDEG (A; E)
(cf. [18, 6]), and Φ is transpose-degradable if and only if ρAE ∈ KTD (A; E).
(b) Local-unitary and A-filtering invariance. Both KDEG (A; E) and KTD (A; E) are
invariant under local unitaries ρ 7→ (UA ⊗ UE )ρ(UA† ⊗ UE† ) and under trace-renormalized
invertible local filtering on A,
ρ 7−→

(MA ⊗ IE ) ρ (MA† ⊗ IE )
Tr((MA† MA ⊗ IE )ρ)

,

MA ∈ GL(A).

In particular, any ρAE ∈ KTD (A; E)\KDEG (A; E) with full-rank marginal ρA = TrE (ρAE ) >
0 induces, via MA = (dA ρA )−1/2 and ρ̃AE := (MA ⊗ IE )ρAE (MA† ⊗ IE ), a support-minimal
strictly transpose-degradable channel Φ : L(A) → L(B) with dB = rank(ρAE ) and environment dimension d′E = rank(TrA (ρ̃AE )).
(c) Dual support functions. For every Hermitian H ∈ Herm(A ⊗ E),
µDEG (H) :=
µTD (H) :=

min

Tr(Hρ) =

min

Tr(Hρ) =

ρ∈KDEG (A;E)
ρ∈KTD (A;E)


1
λmin HAE1 ⊗ IE2 + IE1 ⊗ HAE2 ,
2

max

X∈Herm(A⊗E)

(9)

TE
.
λmin (H − X)AE1 ⊗ IE2 + IE1 ⊗ XAE
2


(10)
In particular, writing MDEG (H) := 12 (HAE1 ⊗ IE2 + IE1 ⊗ HAE2 ), by elementary weak duality
MDEG (H) ⪰ 0 implies Tr(Hρ) ≥ 0 for every ρ ∈ KDEG (A; E).
−1/2 P

dA −1
+
Proof. (a) Let |Φ+ ⟩AA′ := dA
a=0 |a⟩A |a⟩A′ and set |ΨV ⟩ABE1 := (IA ⊗ VA′ →BE1 )|Φ ⟩AA′ .
c
Then TrB (|ΨV ⟩⟨ΨV |) = J(Φ )/dA = ρAE1 and TrE1 (|ΨV ⟩⟨ΨV |) = J(Φ)/dA .
Suppose first that D : L(B) → L(E2 ) is a CPTP map with D ◦ Φ = TE ◦ Φc . Applying
idA ⊗DB→E2 ⊗ idE1 to |ΨV ⟩⟨ΨV | produces a tripartite density operator τAE1 E2 ⪰ 0 whose

5


marginals are TrE2 (τ ) = TrB (|ΨV ⟩⟨ΨV |) = ρAE (since D is trace-preserving) and TrE1 (τ ) =
E
(idA ⊗(D ◦ Φ))(|Φ+ ⟩⟨Φ+ |) = J(TE ◦ Φc )/dA = ρTAE
. Thus ρAE ∈ KTD (A; E).
E
Conversely, suppose τAE1 E2 ⪰ 0 satisfies TrE2 (τ ) = ρAE and TrE1 (τ ) = ρTAE
. Let |Ω⟩AE1 E2 F
purify τAE1 E2 on an ancilla F of dimension dF = rank(τ ) (enlarged if necessary so that dE2 dF ≥
dB ). Because TrE2 F (|Ω⟩⟨Ω|) = ρAE = TrB (|ΨV ⟩⟨ΨV |) and we may replace B by supp(Φ(IA ))
without loss of generality (extending any CPTP map on supp(Φ(IA )) to L(B) by projecting onto
supp(Φ(IA )) and mapping the orthogonal complement to a fixed state), Uhlmann’s purification
theorem provides an isometry KD : supp(Φ(IA )) → E2 ⊗ F such that (IAE1 ⊗ KD )|ΨV ⟩ = |Ω⟩.
†
Defining the CPTP map D(Y ) := TrF (KD Y KD
) on supp(Φ(IA )) (and extending to L(B)), we
obtain
†
E
J(D ◦ Φ)/dA = TrE1 F (IAE1 ⊗ KD )|ΨV ⟩⟨ΨV |(IAE1 ⊗ KD
) = TrE1 (τ ) = ρTAE
= J(TE ◦ Φc )/dA ,


E
whence D ◦ Φ = TE ◦ Φc . Replacing TE ◦ Φc and ρTAE
by Φc and ρAE gives the exact same
equivalence for KDEG (A; E).
(b) For any unitary UA ⊗UE , if τ witnesses ρ ∈ KTD (A; E), then τ ′ := (UA ⊗UE ⊗UE ) τ (UA† ⊗
UE† ⊗ UE⊤ ) ⪰ 0 satisfies TrE2 (τ ′ ) = (UA ⊗ UE )ρ(UA† ⊗ UE† ) =: ρ′ and

TrE1 (τ ′ ) = (UA ⊗ UE ) ρTE (UA† ⊗ UE⊤ ) = (UA ⊗ UE )ρ(UA† ⊗ UE† )

TE

= (ρ′ )TE ,

using ((I ⊗ UE )X(I ⊗ UE† ))TE = (I ⊗ UE )X TE (I ⊗ UE⊤ ). Similarly, for MA ∈ GL(A), conjugating
τ by MA ⊗ IE1 ⊗ IE2 commutes with both TrE1 , TrE2 and partial transposition TE , preserving
KTD and KDEG (and non-membership in KDEG , since MA is invertible). If ρA > 0, setting MA =
(dA ρA )−1/2 yields ρ̃AE = (MA ⊗ IE )ρAE (MA† ⊗ IE ) with TrE (ρ̃AE ) = IA /dA (and automatically
Tr(ρ̃AE ) = 1). Choosing a local unitary UE ∈ U (E) that aligns supp(TrA (ρ̃AE )) with the first
d′E := rank(TrA (ρ̃AE )) computational basis vectors of E (so that both (IA ⊗ UE )ρ̃AE (IA ⊗ UE† )
and its partial transpose live on the same d′E -dimensional subspace E ′ ⊆ E) and restricting E to
E ′ yields dA ρ̃AE ′ = J(Φc ) for a support-minimal channel Φ with dB = rank(ρ̃AE ′ ) = rank(ρAE )
and environment dimension d′E .
(c) For KDEG , strong SDP duality holds strictly because σ = IAE1 E2 /(dA d2E ) is a strictly
positive interior point of {σ ⪰ 0 : Tr(σ) = 1, TrE1 (σ) = TrE2 (σ)}. Introducing a Hermitian
Lagrange multiplier Z ∈ Herm(A⊗E) for TrE1 (σ) = TrE2 (σ), the dual of min{Tr((HAE1 ⊗IE2 )σ) :
σ ⪰ 0, Tr σ = 1, TrE1 σ = TrE2 σ} is
µDEG (H) =

max

Z∈Herm(A⊗E)

λmin (H − Z)AE1 ⊗ IE2 + IE1 ⊗ ZAE2 .


Conjugating by the unitary SWAPE1 ,E2 exchanges Z with H − Z while preserving λmin . Since
λmin is concave on Hermitian matrices, averaging Z with H −Z shows the maximum is attained at
Z = H/2, proving (9). The identical Slater interior point τ = IAE1 E2 /(dA d2E ) satisfies TrE1 (τ ) =
(TrE2 (τ ))TE ; introducing the multiplier W ∈ Herm(A ⊗ E) for TrE1 (τ ) − (TrE2 (τ ))TE = 0
and setting X := W TE ∈ Herm(A ⊗ E) yields (10). Finally, if MDEG (H) ⪰ 0, then for any
ρ ∈ KDEG (A; E) with 2-extension σ ⪰ 0, Tr(Hρ) = Tr(MDEG (H)σ) ≥ 0 directly by weak
duality.
Theorem 2.2 immediately explains why several natural families (including dephasing complementary channels, channels with Hermitian pairwise Kraus products, and unfiltered 3 × 3 UPB
complements) never produce a strict separation:
Proposition 2.3 (Partial-Transpose Symmetry Obstruction). Let Φ : L(A) → L(B) be a
quantum channel with complementary Choi state ρAE = J(Φc )/dA .
E
(a) If ρTAE
= (IA ⊗ UE ) ρAE (IA ⊗ UE† ) for some unitary UE ∈ U (E) (equivalently, TE ◦ Φc =
E
AdUE ◦Φc ; in particular, whenever ρTAE
= ρAE , as holds for every unfiltered real UPB

6


⊥
complement PUPB
and for any channel admitting a Kraus representation Φ(X) =

†
j Kj XKj

P

with Kj† Kk = Kk† Kj for all j, k in the chosen E-basis), then Φ is transpose-degradable if
and only if Φ is ordinarily degradable.
(b) More generally, if there exists a CPTP map Λ : L(E) → L(E) such that Φc = Λ ◦ TE ◦ Φc
E
(equivalently, ρAE = (idA ⊗Λ)(ρTAE
)), then transpose degradability of Φ implies ordinary
degradability.
E
Proof. (a) Suppose ρTAE
= (IA ⊗ UE )ρAE (IA ⊗ UE† ). If τ ⪰ 0 witnesses ρAE ∈ KTD (A; E),
then σ := (IA ⊗ IE1 ⊗ UE† ) τ (IA ⊗ IE1 ⊗ UE ) ⪰ 0 satisfies TrE2 (σ) = TrE2 (τ ) = ρAE and
E
TrE1 (σ) = (IA ⊗ UE† )ρTAE
(IA ⊗ UE ) = ρAE , so ρAE ∈ KDEG (A; E). Conversely, conjugating E2 by
UE maps any 2-extension σ of ρAE to a partial-transpose extension τ of ρAE . By Theorem 2.2(a),
Φ is transpose-degradable if and only if it is degradable. For the Kraus criterion in the fixed
E-basis, [J(Φc )](a,j),(a′ ,k) = Tr(Kk† Kj |a⟩⟨a′ |) = (Kk† Kj )a′ ,a , so J(Φc )TE = J(Φc ) if and only if
Kj† Kk = Kk† Kj for all j, k.
(b) If TE ◦ Φc = D ◦ Φ for a CPTP map D : L(B) → L(E) and Φc = Λ ◦ TE ◦ Φc for a CPTP
map Λ : L(E) → L(E), then Φc = (Λ ◦ D) ◦ Φ, where Λ ◦ D is CPTP.

3

Weyl–Heisenberg Commutant Reduction and Exact Analytic
Witnesses

√
√
We now specialize to two qutrits (dA = dE = 3). Let ω := e2πi/3 = − 12 + i 2 3 ∈ Q(i 3), and
define the standard qutrit Weyl–Heisenberg operators on C3 :

0 0 1


X := 1 0 0 ,
0 1 0




Z := diag(1, ω, ω 2 ),

Wj,k := X j Z k

(j, k ∈ Z3 ).

(11)

They satisfy XZ = ω 2 ZX and yield the nine orthonormal qutrit Bell states and projectors
2
1 X
ω kc |c + j mod 3⟩A ⊗ |c⟩E ,
|Ωj,k ⟩ := (Wj,k ⊗ I3 )|Φ+ ⟩ = √
3 c=0

Pj,k := |Ωj,k ⟩⟨Ωj,k |.

(12)

√
†
Under (Wa,b ⊗ Wa,b )|Ωj,k ⟩ = vec(Wa,b Wj,k Wa,b
)/ 3 = ω bj−ak |Ωj,k ⟩, every Bell-diagonal state
P
ρp = j,k∈Z3 pj,k Pj,k is invariant under the bipartite Weyl–Heisenberg group {Wa,b ⊗ Wa,b }.
To break phase-space symmetries between a Bell-diagonal state and its partial transpose,
we select a 5-element subset S ⊂ Z23 that breaks both the transpose involution (j, k) 7→ (−j, k)
⊤ = Z k (X j )⊤ = Z k X −j = ω −jk W
(since Wj,k
−j,k ) and the complex-conjugation involution
(j, k) 7→ (j, −k):

S := (0, 0), (0, 1), (0, 2), (1, 0), (2, 1) ⊂ Z23 .
(13)
Notice that (1, 0) ∈ S maps under transpose to (2, 0) ∈
/ S, while (2, 1) ∈ S maps to (1, 1) ∈
/ S;
thus S is a 5-element transpose-asymmetric subset of the qutrit magic simplex [1].
Theorem 3.1 (Weyl–Heisenberg Commutant Reduction and Exact Analytic Witness Family).
Let S ⊂ Z23 be the 5-element set (13).
(a) Tripartite KTD commutant reduction. The tripartite twirl
TTD (τ ) :=


†
1 X
Wa,b ⊗ Wa,b ⊗ Wa,b τ Wa,b ⊗ Wa,b ⊗ Wa,b
9 a,b∈Z
3

7


preserves positivity, trace, and the marginal relation TrE1 (τ ) = (TrE2 (τ ))TE , and projects
TrE2 (τ ) onto its Bell-diagonal part. Defining the 27 × 27 permutation unitary PTD by
PTD |a; u, v⟩ := |a + u − v, a + 2u − v, a + u⟩ (mod 3)

(a, u, v ∈ Z3 ),

(14)

†
a 27 × 27 operator τ is TTD -invariant if and only if PTD
τ PTD = 13 I3 ⊗ M9 for a unique 9 × 9
P
matrix M9 . In the orthonormal Bell-label basis |ej,k ⟩ := √13 v∈Z3 ω −kv |2j mod 3, v⟩ of C9

(setting F9 to be the 9 × 9 unitary with columns |ej,k ⟩ and Y9 := F9† M9 F9 ), a Bell-diagonal
P
state ρp = j,k pj,k Pj,k lies in KTD (C3 ; C3 ) if and only if there exists Y9 ⪰ 0 such that
(Y9 )(j,k),(j,k) = pj,k

and

Tr Gj,k Y9 = pj,k

∀ (j, k) ∈ Z23 ,


(15)

†
TE
(IE1 ⊗ Pj,k
)PTD F9 has the exact closed-form entries
where Gj,k := 31 F9† TrHeis PTD


9 Gj,k (j1 ,k1 ),(j2 ,k2 ) = ω j(k2 −k1 )+(j1 −j2 )(k−k1 −k2 ) ∈ {1, ω, ω 2 }

∀ (j1 , k1 ), (j2 , k2 ) ∈ Z23 .
(16)
Whenever supp(p) ⊆ S, Y9 restricts to a 5 × 5 matrix Y ⪰ 0 on S.


(b) Tripartite KDEG commutant reduction. Defining the 27 × 27 permutation unitary PDEG
by
PDEG |a; u, v⟩ := |a + 2u + 2v, a + 2v, a + 2u⟩ (mod 3)
(a, u, v ∈ Z3 ),
(17)
for any Bell-diagonal Hermitian operator H = j,k∈Z3 hj,k Pj,k , the 2-extendability operator
MDEG (H) = 12 (HAE1 ⊗ IE2 + IE1 ⊗ HAE2 ) commutes with Wa,b ⊗ Wa,b ⊗ Wa,b and block†
diagonalizes identically as PDEG
MDEG (H)PDEG = I3 ⊗ B9 (H), where the 9 × 9 Hermitian
matrix B9 (H) has entries
P

6B9 (H) (u,v),(u′ ,v′ ) = δ


u,u′

2
X

h2u mod 3, k ω

2k(v−v ′ )

+δ

v,v ′

k=0

2
X

′

h2v mod 3, k ω 2k(u−u ) .

(18)

k=0

(c) Exact analytic witness family. For every c1 > 0, define the Bell-diagonal operator
Hc1 := −

X
c1
P0,0 + c1 P0,1 +
Pk .
1 + 4c1
k∈S
/

(19)

Then B9 (Hc1 ) ⪰ 0 with exact rank 7 for every c1 > 0, and hence MDEG (Hc1 ) = PDEG (I3 ⊗
†
B9 (Hc1 ))PDEG
⪰ 0 (with exact rank 21 = 3 × 7) for every c1 > 0. Equivalently, in the
lexicographic basis of (u, v) ∈ Z23 , 6B9 (Hc1 ) admits a zero-pivot Hermitian factorization
6B9 (Hc1 ) = L(c1 ) diag(D0 (c1 ), . . . , D8 (c1 ))L(c1 )† with D7 = D8 = 0 and seven strictly
positive rational pivots:
8c21
,
4c1 + 1
4(13c21 + 20c1 + 5)
D2 (c1 ) =
,
16c21 + 52c1 + 13
60(c1 + 1)(3c1 + 1)
D4 (c1 ) =
,
81c21 + 112c1 + 28
8(2c1 + 1)2
D6 (c1 ) =
,
43c21 + 52c1 + 13

16c21 + 52c1 + 13
,
8(4c1 + 1)
81c21 + 112c1 + 28
D3 (c1 ) =
,
4(13c21 + 20c1 + 5)
3(43c21 + 52c1 + 13)
D5 (c1 ) =
,
20(c1 + 1)(3c1 + 1)

D0 (c1 ) =

whose telescoping 7-pivot product is

D1 (c1 ) =

2
2
2
m=0 Dm (c1 ) = 72c1 (2c1 + 1) /(4c1 + 1) > 0.

Q6

8

(20)


Proof. (a) Set Ua,b := Wa,b ⊗Wa,b ⊗Wa,b . By Theorem 2.2(b) (with UE = Wa,b ), each conjugation
†
τ 7→ Ua,b τ Ua,b
preserves KTD and maps TrE2 (τ ) to (Wa,b ⊗ Wa,b ) TrE2 (τ )(Wa,b ⊗ Wa,b )† , whose
average over (a, b) ∈ Z23 is the Bell-diagonal projection of TrE2 (τ ). The linear map (a, u, v) 7→ (a+
u−v, a+2u−v, a+u) (mod 3) has determinant 1 (mod 3), so PTD is a 27×27 permutation unitary.
On PTD |a; u, v⟩, U1,0 = X ⊗ X ⊗ X shifts a 7→ a + 1 while fixing (u, v), and U0,1 = Z ⊗ Z ⊗ Z
multiplies by ω (a+u−v)−(a+2u−v)+(a+u) = ω a , independent of (u, v). Since XZ = ω 2 ZX, the
operators Ua,b act as an irreducible 3-dimensional Weyl–Heisenberg representation on the a-factor
tensored with the identity on the 9-dimensional (u, v)-factor. By Schur’s lemma, the commutant
†
consists precisely of operators PTD ( 13 I3 ⊗ M9 )PTD
. Computing the (u, v)-matrix elements of
†
PTD (Pj,k ⊗ IE2 )PTD at fixed a uses iA − i1 ≡ −u ≡ 2u (mod 3), i2 ≡ a + u, and i1 ≡ a + 2u − v,
giving
1
′
†
⟨a; u, v|PTD
(Pj,k ⊗ IE2 )PTD |a; u′ , v ′ ⟩ = δu,u′ δ2u mod 3, j ω k(v −v) ,
3
which is the rank-1 projector |ej,k ⟩⟨ej,k | in the (u, v) space. Hence Tr(Pj,k TrE2 (τ )) equals
(F9† M9 F9 )(j,k),(j,k) = (Y9 )(j,k),(j,k) . For k ∈
/ S, (Y9 )k,k = 0 with Y9 ⪰ 0 forces the entire k-th
row and column of Y9 to vanish, restricting Y9 to S. Finally, computing Tr(Pj,k (TrE1 τ )TE ) =
TE
Tr((IE1 ⊗ Pj,k
)τ ) equals Tr(Gj,k Y9 ), yielding (15). To verify the closed form (16), note that
′

TE
(Pj,k
)(iA ,i2 ),(i′A ,i′2 ) = 13 ω k(iA −iA ) δiA −i′2 ,j δi′A −i2 ,j ; substituting (iA , i1 , i2 ) = (a + u1 − v1 , a + 2u1 −
v1 , a + u1 ) and (i′A , i′1 , i′2 ) = (a + u2 − v2 , a + 2u2 − v2 , a + u2 ) with i1 = i′1 , ur = 2jr (mod 3)
forces v1 − v2 ≡ 2(u1 − u2 ) ≡ j2 − j1 (mod 3), and summing over a ∈ Z3 and v1 , v2 ∈ Z3 against
1 k1 v1 −k2 v2
simplifies directly to (16) (also verified across all 93 = 729 entries in Layer 1).
3ω
(b) Set Va,b := Wa,b ⊗ Wa,b ⊗ Wa,b . The linear map (a, u, v) 7→ (a + 2u + 2v, a + 2v, a + 2u)
(mod 3) has determinant 1 (mod 3), so PDEG is a permutation unitary. On PDEG |a; u, v⟩,
V1,0 shifts a 7→ a + 1 and V0,1 acts with eigenvalue ω (a+2u+2v)−(a+2v)−(a+2u) = ω −a independent of (u, v), giving an irreducible Heisenberg representation on the a-factor. Thus
†
PDEG
MDEG (H)PDEG = I3 ⊗ B9 (H). At a = 0, we have iA − i1 ≡ 2u (mod 3), i1 = 2v, i2 = 2u;
P
′
hence HAE1 ⊗ IE2 preserves i2 = 2u (forcing u = u′ ) and contributes 13 2k=0 h2u mod 3,k ω 2k(v−v ) ,
while IE1 ⊗ HAE2 exchanges u and v. Averaging the two terms yields (18).
(c) We give a completely self-contained SWAP-block Schur-complement proof valid for every
4c21
c1
c1 > 0. Write c0 := − 1+4c
,
x
:=
c
+
c
=
0
1
4c1 +1 > 0, and z := c0 + c1 ω. Observe the single
1
defining identity −4c0 c1 = c0 + c1 = x, i.e., −3c0 c1 = 34 x, which immediately yields two exact
algebraic identities for all c1 > 0:

|z|2 − x2 = (c20 − c0 c1 + c21 ) − (c20 + 2c0 c1 + c21 ) = −3c0 c1 = 43 x,

(21)

xz − z̄ 2 = (c0 + c1 )(c0 + c1 ω) − (c0 + c1 ω 2 )2 = c0 c1 (1 + ω − 2ω 2 ) = −3c0 c1 ω 2 = 43 xω 2 . (22)
Because (18) is symmetric under swapping u ↔ v, 6B9 (Hc1 ) block-diagonalizes cleanly in the
orthonormal SWAP eigenbasis consisting of the 3-dimensional antisymmetric basis


|0,1⟩−|1,0⟩
√
√
√
, |0,2⟩−|2,0⟩
, |1,2⟩−|2,1⟩
2
2
2


and the 6-dimensional symmetric basis


√
√
√
|0, 0⟩, |0,1⟩+|1,0⟩
, |0,2⟩+|2,0⟩
|1, 1⟩, |2, 2⟩, |1,2⟩+|2,1⟩
.
2
2
2

Evaluating (18) with h0,0 = c0 , h0,1 = c1 , h0,2 = h1,0 = h2,1 = 0, and h1,1 = h1,2 = h2,0 = h2,2 = 1
gives 6B9 (Hc1 ) ≃ Aanti (c1 ) ⊕ Asym (c1 ), where:
Antisymmetric 3 × 3 block. Direct evaluation yields
x+2
z
ω2


x + 2 −1 .
Aanti (c1 ) =  z̄
ω
−1
4




9


4c21 +8c1 +2
> 0, ∆2 = (x + 2)2 − |z|2 = 13
4c1 +1
4 x+4=
2
13c1 +16c1 +4
> 0 (by (21)), and expanding along the third row using 2 Re(ωz) = 2 Re(c0 ω+c1 ω 2 ) =
4c1 +1

Its leading principal minors are ∆1 = x + 2 =
−(c0 + c1 ) = −x,

∆3 = det Aanti (c1 ) = 4∆2 − 2(x + 2) − 2 Re(ωz) = 12x + 12 =

12(2c1 + 1)2
> 0.
4c1 + 1

By Sylvester’s criterion, Aanti (c1 ) ≻ 0 (exact rank 3) for every c1 > 0.
Symmetric
! 6 × 6 block. Partitioning according to the vertical bar above gives Asym (c1 ) =
P (c1 ) Q
, where Q and R are constant matrices independent of c1 :
Q†
R
√
√ 
2x
2z
2 z̄
√


P (c1 ) = √2 z̄ x + 2
z ,
2z
z̄
x+2


√ 
4
0
− √2 ω


R =  √0
4
− 2 .
√
− 2 ω2 − 2
4

0
0
0
 √
2 ,
0
−ω
Q = − 2 ω

√
0
− 2 −1






The leading minors
of R
 0 (its eigenvalues are {2, 4, 6}), so R ≻ 0 with rank 3.

√48 >
√ are 4, 16,
2ω
0 −3√ 2 ω 2 − √


Setting X := 18 0 − 2 ω
−3 2 , direct multiplication verifies RX = Q† and hence
0
−4ω
−4
0

QR−1 Q† = QX = 0
0


0

5
4
3
4ω

0
3 2
4ω  .


5
4

Therefore the Schur complement Ssym (c1 ) := P (c1 ) − QR−1 Q† is




√
√
2x 
2z
2 z̄
2x
√
√
√ 
√
1 



Ssym (c1 ) = √2 z̄ x + 34 z − 34 ω 2  =
2z
2 z̄ ,
√2 z̄  2x
2x
2z
2 z z̄ − 34 ω x + 43
where the rank-1 equality holds entry-by-entry directly from (21) (|z|2 /x = x + 34 ) and (22)
(z̄ 2 /x = z − 34 ω 2 ). Since 2x > 0, Ssym (c1 ) ⪰ 0 has exact rank 1, so Asym (c1 ) ⪰ 0 has exact rank
3 + 1 = 4. Combining both blocks proves 6B9 (Hc1 ) ⪰ 0 with exact rank 3 + 4 = 7 for every c1 > 0.
Finally, Hermitian
√ Gaussian elimination without pivoting on 6B9 (Hc1 ) in the lexicographic (u, v)
basis over Q(i 3)(c1 ) yields the complementary closed-form pivots (20) (independently checked
in exact arithmetic at 12 rational points in Layer 1 and at c1 = 1/8, alongside the universal
SWAP-block identities (21)–(22) and RX = Q† , in pure-Init Lean 4.36.0).
Corollary 3.2 (Universal Degradability Envelope on M3 (C)). Let Φ : L(C3 ) → L(B) be any
ordinarily degradable quantum channel with dE = 3 (not assumed Weyl-covariant, of arbitrary
output dimension dB ), and let pk := ⟨Ωk |ρAE |Ωk ⟩ (k ∈ Z23 ) be the Bell fidelities of ρAE = J(Φc )/3.
Then
2
X
 √
1
√
pk ≥
max 0, p0,0 − p0,1
,
(23)
4
k∈S
/
and this bound is optimal within the witness family {Hc1 }c1 >0 . In particular, every ordinarily
degradable channel whose complementary Choi state is supported in span{|Ωk ⟩ : k ∈ S} must
satisfy p0,0 ≤ p0,1 .
10


Proof. By Theorems 2.2(c) and 3.1(c), Tr(Hc1 ρAE ) ≥ 0 for every c1 > 0, i.e.,
X

pk ≥

k∈S
/

c1
p0,0 − c1 p0,1
1 + 4c1

∀ c1 > 0.

(24)

P
√
If p0,0 ≤ p0,1 , the bound (23) is trivial ( k∈S
p0,0 ,
/ pk ≥ 0). If p0,0 > p0,1 > 0, setting u :=
√
∗ = u/v, so the right-hand side of (24) equals
v := p0,1 , and choosing c∗1 := u−v
0
makes
1+4c
>
1
4v
2

c1
1 v)
c∗1 (vu−v 2 ) = 14 (u−v)2 (and in fact for any c1 > 0, 14 (u−v)2 −( 1+4c
u2 −c1 v 2 ) = (u−v−4c
≥ 0,
4(1+4c1 )
1
∗
proving c1 attains the exact supremum over c1 > 0). If p0,0 > 0 and p0,1 = 0, letting c1 → +∞
P
1
1
2
in (24) gives k∈S
/ pk ≥ 4 p0,0 = 4 (u − 0) .

4

Exact Rational Separation at (3, 5, 3) and Exact Quantum
Capacity

We now present our explicit strictly
√ transpose-degradable channel at (dA , dB , dE ) = (3, 5, 3) and
prove its properties in exact Q(i 3) arithmetic. Ordering the 5-element support S of (13) as
(k0 , k1 , k2 , k3 , k4 ) = ((0, 0), (0, 1), (0, 2), (1, 0), (2, 1)), define the rational probability vector
p :=


43 25 37 13 13
,
,
,
,
,
183 183 183 61 61


(25)

whose entries sum to (43 + 25 + 37 + 39 + 39)/183 = 1. Define the Stinespring isometry
Vp : C3 → C5 ⊗ C3 by
4
X

√
Vp |a⟩A :=
pb |b⟩B ⊗ Wk⊤b |a⟩ E ,
(26)
b=0

so that the complementary channel is the rank-5 Weyl-covariant qutrit Pauli channel
Φcp (X) =

4
X

pb Wk⊤b X(Wk⊤b )† ,

(27)

b=0

and the primary channel Φp : M3 (C) → M5 (C) has matrix entries
Φp (X) b,b′ =


√

pb pb′ Tr (Wk⊤b′ )† Wk⊤b X


(0 ≤ b, b′ ≤ 4).

(28)

Checking the Choi state gives J(Φcp ) = 4b=0 pb |vb ⟩⟨vb | with (vb )a,e = (Wk⊤b )e,a = (Wkb )a,e , i.e.,
√
P
|vb ⟩ = 3 |Ωkb ⟩, so ρp := J(Φcp )/3 = 4b=0 pb Pkb matches Section 3 identically.
P

Theorem 4.1 (Unconditional Strict Transpose Degradability at (3, 5, 3) and Exact Capacity).
The Weyl-covariant channel Φp : M3 (C) → M5 (C) defined by (25)–(28) has the following
properties:
(a) Support minimality. We have Φp (I3 ) = 3 diag(p0 , . . . , p4 ) > 0 and Φcp (I3 ) = I3 > 0, so
(dA , dB , dE ) = (3, 5, 3) is support-minimal, with rank J(Φp ) = 3 and rank J(Φcp ) = 5.
√
1
(b) Exact transpose degradability. Let Y := 366
YZ ∈ M5 (Q(i 3)), where YZ is the explicit
√
two-digit integer Hermitian matrix (writing η := i 3):
86
48
66
72

48
50
18
45
+ 9η


66
18
74
54 − 6η
YZ := 


72
45 − 9η
54 + 6η
78
−36 + 36η −36 + 18η −18 + 30η −36 + 24η


11

−36 − 36η
−36 − 18η 


−18 − 30η  .

−36 − 24η 
78


(29)


Then YZ is strictly positive definite (its five leading principal minors are ∆1 = 86, ∆2 =
1996, ∆3 = 16088, ∆4 = 76368, ∆5 = 126432, all strictly positive; equivalently, its
4022 9546 2634
exact LDL† pivots are (86, 998
43 , 499 , 2011 , 1591 )), and Y satisfies all nine Weyl–Heisenberg
†
marginal equations (15)–(16) identically. Hence τp := PTD ( 13 I3 ⊗ F9 Y9 F9† )PTD
⪰ 0 satisfies
T
TrE2 (τp ) = ρp and TrE1 (τp ) = ρp E , proving Φp is transpose-degradable (with an explicit
CPTP degrading channel Dp : M5 (C) → M3 (C) of Kraus rank 15).
(c) Strict non-degradability and open-neighborhood stability. Evaluating the integerP
scaled witness 24H1/8 = −2P0,0 + 3P0,1 + 24 k∈S
/ Pk (which satisfies MDEG (24H1/8 ) ⪰ 0
by Theorem 3.1(c)) gives
Tr(24H1/8 ρp ) = −2 ·

25
11
43
+3·
=−
< 0.
183
183
183

(30)

Therefore ρp ∈
/ KDEG (C3 ; C3 ) and Φp is not ordinarily degradable. Moreover, every channel
Ψ : M3 (C) → L(B) with dE = 3 whose complementary Choi state satisfies the ∥ · ∥1 -distance
11
11
bound ∥ρΨc − ρp ∥1 < 2379
≈ 0.004624 (i.e., trace distance 12 ∥ρΨc − ρp ∥1 < 4758
, and indeed
√

√

2

43(√ 43−5)
within the sharper Hc∗1 bound ∥ρΨc − ρp ∥1 < 2 915(
≈ 0.006256) remains strictly
43−1)
non-degradable. Furthermore, an entire open neighborhood of p inside the 4-dimensional
simplex ∆(S) consists of strictly transpose-degradable channels.

(d) Exact single-letter quantum capacity. The quantum capacity of Φp is
Q(Φp ) = Q(1) (Φp ) = H(p) − log2 3 = 0.715234950699034684 . . . bits > 0.

(31)

Proof. (a) By orthogonality of the Weyl–Heisenberg operators, Tr((Wk⊤′ )† Wk⊤b ) = 3δb,b′ , so
b
P
Φp (I3 ) = 3 diag(p0 , . . . , p4 ) > 0. Similarly Φcp (I3 ) = 4b=0 pb I3 = I3 > 0. Since pb > 0 for all
b = 0, . . . , 4, rank J(Φcp ) = rank(3ρp ) = 5 and rank J(Φp ) = rank(Φcp (I3 )) = 3.
(b) Hermiticity of YZ is immediate by inspection (indeed YZ enjoys the exact conjugate2
ω symmetry (YZ )k,4√ = ω 2 (YZ )k,3 for k = 0, 1, 2 and (YZ )3,3 = (YZ )4,4 = 78). Direct exact
arithmetic over Q(i 3) (machine-checked in Layer 1 and formalized via an integer-cleared
rank-5 LDL† factorization in pure-Init Lean 4.36.0) yields the five leading principal minors
∆1 = 86, ∆2 = 1996, ∆3 = 16088, ∆4 = 76368, ∆5 = 126432 > 0. By Sylvester’s criterion,
1
Y = 366
YZ ≻ 0. Substituting YZ into the nine closed-form equations (15)–(16) verifies identically
that 9 Tr(Gkb YZ ) = (774, 450, 666, 702, 702) = 9 · 366 pb for 0 ≤ b ≤ 4 and 9 Tr(Gk YZ ) = 0
for all k ∈
/ S. By Theorem 3.1(a) and Theorem 2.2(a), Φp is transpose-degradable. Because
rank(τp ) = 3 rank(Y ) = 15, Uhlmann’s construction in Theorem 2.2(a) yields an explicit CPTP
transpose-degrading map Dp with Kraus rank 15 (independently verified at 85-digit precision in
Layer 2 with maxa,a′ ∥Dp (Φp (Ea,a′ )) − (TE ◦ Φcp )(Ea,a′ )∥F < 2.5 × 10−86 ).
P4
(c) Equation (30) follows directly from ρp =
b=0 pb Pkb and Pk Pk′ = δk,k′ Pk . Since
MDEG (24H1/8 ) ⪰ 0 by Theorem 3.1(c) (the 9 × 9 block 24B9 (H1/8 ) has exact rational piv493 2769 7920 1291 3200
ots 13 , 79
12 , 79 , 493 , 923 , 165 , 1291 , 0, 0), Theorem 2.2(c) implies Tr(24H1/8 ρ) ≥ 0 for all ρ ∈
KDEG (C3 ; C3 ), so ρp ∈
/ KDEG (C3 ; C3 ) and Φp is not degradable (in fact bounded away from
approximate degradability [22, 16]). For the quantitative stability bound, the eigenvalues of H1/8
lie in [−1/12, 1] with spectral span λmax − λmin = 13/12. Because Tr(ρΨc − ρp ) = 0, shifting H1/8
13
by 12 (λmax + λmin )I and applying Hölder’s inequality yields | Tr(H1/8 (ρΨc − ρp ))| ≤ 24
∥ρΨc − ρp ∥1 ;
11
11
since Tr(H1/8 ρp ) = − 4392
, we get Tr(H1/8 ρΨc ) < 0 whenever ∥ρΨc − ρp ∥1 < 11/4392
13/24 = 2379 .

Similarly, for the optimal parameter c∗1 =
√

c∗

√

√

43−5
20

2

> 0, we have Tr(Hc∗1 ρp ) = − ( 43−5)
and
732
√

√

2

43−1)
43(√ 43−5)
5( √
1
spectral span 1 + 1+4c
, giving the sharper ∥ · ∥1 -radius 2 915(
≈ 0.006256.
∗ =
4 43
43−1)
1

To prove that an entire open neighborhood of p inside the 4-dimensional simplex ∆(S)
√
remains transpose-degradable, it suffices to exhibit four Hermitian matrices ∆Y (m) ∈ M5 (Q(i 3))
12


(m = 0, 1, 2, 3) satisfying diag(∆Y (m) ) = em − e4 and Tr(Gj,k ∆Y (m) ) = δ(j,k),km − δ(j,k),k4 for all
(j, k) ∈ Z23 . Defining 2∆Y (m) by diagonal 2(em − e4 ) and only three nonzero upper-triangular
entries each (with lower-triangular entries fixed by Hermiticity):
2∆Y (0) : (0, 1) = 3 + η, (0, 3) = 3 + η, (2, 3) = −3 − η,
2∆Y (1) : (0, 1) = 3 + η, (0, 4) = 3 + η, (2, 3) = −3 + η,
2∆Y (2) : (0, 1) = 3 + η, (0, 3) = 2η, (0, 4) = 2η,
2∆Y (3) : (0, 1) = 2η, (0, 3) = 3 + η, (0, 4) = 3 + η,
direct evaluation against (16) (also verified in Layer 1 and pure-Init Lean 4.36.0) confirms
Tr(9Gj,k (2∆Y (m) )) = 18(δ(j,k),km − δ(j,k),k4 ) for all m ∈ {0, 1, 2, 3} and all nine (j, k) ∈ Z23 .
P
Hence, for every p′ = p + 3m=0 εm (em − e4 ) ∈ ∆(S) with ∥ε∥ sufficiently small, Y (p′ ) :=
P3
Y + m=0 εm ∆Y (m) remains strictly positive definite (since Y ≻ 0) and satisfies (15), while
11
∥ρp′ − ρp ∥1 = ∥p′ − p∥1 < 2379
keeps ρp′ ∈
/ KDEG .
(d) Because Φp is transpose-degradable, Q(Φp ) = Q(1) (Φp ) = maxσ∈D(C3 ) Ic (Φp , σ) [3, 20].
Moreover, Ic (Φp , σ) is concave in σ: letting UD : B → E ′ ⊗ F be a Stinespring isometry of Dp
and ωE ′ F (σ) := UD Φp (σ)UD† , the spectral invariance of TE gives
Ic (Φp , σ) = S(Φp (σ)) − S(Φcp (σ)) = S(ωE ′ F (σ)) − S(ωE ′ (σ)) = S(F |E ′ )ω(σ) ,
which is concave in σ by strong subadditivity of von Neumann entropy. For every Weyl
unitary W ∈ {Wa,b }a,b∈Z3 , the commutation relations Wk⊤b W = θb (W )W Wk⊤b (|θb (W )| =

†
1) give Φcp (W σW † ) = W Φcp (σ)W † and also Φp (W σW † ) = DW Φp (σ)DW
, where DW :=
†
diag(θ0 (W ), . . . , θ4 (W )) ∈ U (5), so Ic (Φp , W σW ) = Ic (Φp , σ). Averaging over the 9 Weyl
unitaries and applying concavity yields





1X
1X
†
† 
Ic (Φp , Wa,b σWa,b
) ≤ Ic Φp ,
Wa,b σWa,b
= Ic (Φp , I3 /3) = H(p) − log2 3,
Ic (Φp , σ) =
9 a,b
9 a,b
attained at σ = I3 /3. The 85-digit directed-rounding enclosure in Layer 2 certifies Q(Φp ) ∈
[0.71523495069903468434, 0.71523495069903468435] bits.
Remark 4.2 (Exact Realignment Entanglement and Interior Positivity). As an independent
entanglement check, the singular values of the realignment matrix R(ρp ) are 13 (multiplicity 1),
√
√
2 21
19
22
183 (multiplicity 2), 61 (multiplicity 2), and 61 (multiplicity 4), yielding the exact closed-form

CCNR realignment norm

√
√
35 + 4 19 + 4 21
∥R(ρp )∥1 =
= 1.1600966976 . . . > 1,
61
directly confirming that J(Φcp ) is PPT-entangled. Choosing a strictly interior matrix Y ≻ 0
with two-digit integer entries (rather than a rank-deficient boundary
√ point of KTD ∩ ∆(S))
simultaneously delivers elementary Sylvester certification over Z[i 3], zero-pivoting rational
LDL† verification, and full-dimensional open-neighborhood stability inside ∆(S).

5

The (3, 4, 3) UPB No-Go Theorem

Having established strict transpose degradability at (3, 5, 3), we now prove that the unique
strictly smaller two-qutrit candidate (3, 4, 3) is unconditionally impossible. The proof hinges on
two structural facts: every rank-4 PPT-entangled two-qutrit state is a locally filtered 3 × 3 UPB
state [5, 21], and for every 3 × 3 UPB the tripartite support intersection W0 lies entirely inside
the symmetric subspace C3A ⊗ Sym2 (C3 ).
13


Lemma 5.1 (Real Normal Form of 3 × 3 UPBs). Let {|ai ⟩ ⊗ |bi ⟩}4i=0 ⊂ C3 ⊗ C3 be any 3 × 3
unextendible product basis. After relabeling indices and applying a local unitary UA ⊗ UE , every
vector |ai ⟩, |bi ⟩ has real entries, the orthogonality graph of {|ai ⟩} is the 5-cycle ai ⊥ ai+1 mod 5 ,
the orthogonality graph of {|bi ⟩} is the complementary 5-cycle bi ⊥ bi+2 mod 5 , no three of {|ai ⟩}
(nor of {|bi ⟩}) are coplanar, and up to normalization
a0 = (1, 0, 0)⊤ ,

a1 = (0, 1, 0)⊤ ,

a2 = (1, 0, s)⊤ ,

a3 = (−s, −t, 1)⊤ ,

a4 = (0, 1, t)⊤

(32)

for nonzero real parameters s, t ∈ R \ {0}.
Proof. It is a classical result of Bennett et al. [2] and DiVincenzo et al. [9] that any 3 × 3 UPB
has cardinality 5, with no three of {|ai ⟩} (or of {|bi ⟩}) linearly dependent: indeed, if three |ai ⟩
lay in a 2-plane P ⊂ C3 , choosing nonzero x ⊥ P and nonzero y orthogonal to the remaining two
|bj ⟩ would produce a product vector |x⟩ ⊗ |y⟩ orthogonal to all five UPB states, contradicting
unextendability. Consequently, the orthogonality graphs GA of {|ai ⟩} and GB of {|bi ⟩} on 5
vertices each have maximum degree at most 2 (a vector orthogonal to three others would place
those three in a plane), so |E(GA )| ≤ 5 and |E(GB )| ≤ 5. Because mutual orthogonality of
all 10 unordered pairs requires GA ∪ GB = K5 , we must have |E(GA )| = |E(GB )| = 5 with
GA ∩ GB = ∅; hence both GA and GB are 2-regular graphs on 5 vertices, i.e., complementary
5-cycles C5 and C5 [9].
Relabeling so that ai ⊥ ai+1 mod 5 and bi ⊥ bi+2 mod 5 , choose an orthonormal basis (e1 , e2 , e3 )
of C3 with a0 = e1 and a1 = e2 . Since a2 ⊥ a1 , we have a2 = (α1 , 0, α3 )⊤ ; here α1 ̸= 0
(else a2 ∥ e3 , forcing a3 ∈ span(e1 , e2 ) and making {a0 , a1 , a3 } coplanar) and α3 ̸= 0 (else
a2 ∥ a0 ). Rescaling a2 and multiplying e3 by a unit phase makes a2 ∝ (1, 0, s)⊤ with s ∈ R \ {0}.
Similarly a4 ⊥ a0 gives a4 = (0, β2 , β3 )⊤ with β2 , β3 ̸= 0; absorbing the relative phase of
β2 /β3 into e2 (which preserves a1 ∝ e2 and leaves e1 , e3 unchanged) makes a4 ∝ (0, 1, t)⊤ with
t ∈ R \ {0}. Finally, a3 ⊥ a2 , a4 is uniquely determined up to scalar as the cross product
a2 × a4 = (−s, −t, 1)⊤ ∈ R3 . Applying the identical argument to {|bi ⟩} makes all |bi ⟩ real as
well.
Lemma 5.2 (Hodge-Duality Antisymmetric Vanishing Lemma). Let {|ai ⟩ ⊗ |bi ⟩}4i=0 ⊂ R3 ⊗ R3
P
⊥
be any real 3 × 3 UPB, let PUPB
:= I9 − 4i=0 |ai bi ⟩⟨ai bi |, and define the tripartite intersection
subspace
⊥
W0 := ran(PUPB
)AE1 ⊗ C3E2


⊥
∩ ran(PUPB
)AE2 ⊗ C3E1


⊂ C3A ⊗ C3E1 ⊗ C3E2 .

(33)

Then W0 ⊆ C3A ⊗ Sym2 (C3 ); equivalently, SWAPE1 ,E2 |ψ⟩ = |ψ⟩ for every |ψ⟩ ∈ W0 .
Proof. Because SWAPE1 ,E2 exchanges the two intersecting subspaces in (33), it leaves W0
invariant. Decomposing W0 into its +1 and −1 eigenspaces under the involution SWAPE1 ,E2
gives


W0 = W0 ∩ (C3A ⊗ Sym2 (C3 )) ⊕ W0 ∩ (C3A ⊗ Λ2 (C3 )) .
It therefore suffices to prove that W0 ∩ (C3A ⊗ Λ2 (C3 )) = {0}.
Let |ψ⟩ ∈ W0 ∩(C3A ⊗Λ2 (C3 )). Its coordinates ψp,q,r (p, q, r ∈ {1, 2, 3}) satisfy ψp,q,r = −ψp,r,q ,
so by three-dimensional Hodge duality there is a unique matrix M ∈ M3 (C) such that ψp,q,r =
P3
⊥
3
m=1 Mp,m εm,q,r , where εm,q,r is the Levi-Civita symbol. Since |ψ⟩ ∈ ran(PUPB )AE1 ⊗ CE2 and
3
3
ai , bi ∈ R , for every i ∈ {0, . . . , 4} and every z ∈ R we have
0 = (⟨ai | ⊗ ⟨bi | ⊗ ⟨z|)|ψ⟩ =

X

ai,p bi,q zr

p,q,r

3
X

Mp,m εm,q,r = (M ⊤ ai )⊤ (bi × z).

m=1

3
⊤
3
Since {bi × z : z ∈ R3 } = b⊥
i ⊂ R , the vector M ai ∈ C must be a complex scalar multiple of
bi :
M ⊤ ai = λi bi
for some λi ∈ C (i = 0, 1, 2, 3, 4).
(34)

We rule out every nonzero rank of L := M ⊤ :
14


• Case rank(L) = 1: ran(L) is a 1-dimensional line. Since no two bi are parallel, at most one
λi can be nonzero; hence at least four ai lie in the 2-dimensional plane ker(L), contradicting
that no three ai are coplanar.
• Case rank(L) = 2: ran(L) is a 2-dimensional plane. Since no three bi are coplanar, at most two
λi can be nonzero; hence at least three ai lie in the 1-dimensional line ker(L), contradicting
that no two ai are parallel.
• Case rank(L) = 3: Then L ∈ GL3 (C), so λi ̸= 0 for all i, and G := L† L ≻ 0 is Hermitian
positive definite. Its real part R := Re(G) = 12 (G + G) = (rjk )3j,k=1 is real symmetric positive
2 > 0. For every non-adjacent pair
definite (R ≻ 0), so r11 > 0, r22 > 0, and r11 r22 − r12
⊤
3
{i, i+2 mod 5}, bi ⊥ bi+2 implies a⊤
i Gai+2 = λi λi+2 bi bi+2 = 0, and since ai , ai+2 ∈ R , taking
⊤
real parts gives ai Rai+2 = 0. Applying a real orthogonal basis change on A (conjugating R
into an equivalent real symmetric positive-definite matrix) places {ai } into the normal form (32)
⊤
⊤
⊤
of Lemma 5.1 with s, t ∈ R \ {0}. The four equations a⊤
0 Ra2 = a1 Ra4 = a0 Ra3 = a1 Ra3 = 0
then read
r11 +sr13 = 0,

r22 +tr23 = 0,

−sr11 −tr12 +r13 = 0,

−sr12 −tr22 +r23 = 0. (35)

Multiplying the third equation by s and substituting sr13 = −r11 yields str12 = −(s2 + 1)r11 .
Multiplying the fourth equation by t and substituting tr23 = −r22 yields str12 = −(t2 + 1)r22 .
2 = (s2 + 1)(t2 + 1)r r , and
Multiplying these two expressions for str12 gives s2 t2 r12
11 22
2
2
subtracting from s t r11 r22 produces the exact polynomial identity
2
s2 t2 r11 r22 − r12
= −r11 r22 s2 + t2 + 1 .


(36)

Since r11 > 0, r22 > 0, and s2 + t2 + 1 > 0, the right-hand side of (36) is strictly negative,
2 ) > 0, a contradiction.
whereas s2 t2 (r11 r22 − r12
Therefore M = 0, hence |ψ⟩ = 0 and W0 ⊆ C3A ⊗ Sym2 (C3 ).
Theorem 5.3 (Exact (3, 4, 3) No-Go Theorem). Every support-minimal transpose-degradable
quantum channel Φ : L(C3 ) → L(C4 ) with environment dimension dE = 3 is automatically
ordinarily degradable.
Proof. Let ρAE := J(Φc )/3 on C3 ⊗ C3 . Support minimality gives rank(ρAE ) = dB = 4, and
transpose degradability gives ρAE ∈ KTD (C3 ; C3 ), so ρAE is PPT. If ρAE is separable, then Φc
is entanglement-breaking and Φ is a Hadamard channel, hence ordinarily degradable [6].
Assume therefore that ρAE is a rank-4 PPT-entangled state on C3 ⊗ C3 . By the classification
theorem of Chen and Ðoković [5, Theorem 1] (and independently Skowronek [21]), there exist a
3 × 3 UPB and invertible operators MA , ME ∈ GL3 (C) such that
⊥
ρAE = (MA ⊗ ME ) PUPB
(MA† ⊗ ME† ).

By Lemma 5.1, we may assume (absorbing local unitaries into MA , ME ) that the UPB is real, so
⊥ )TE = P ⊥ . By Theorem 2.2(b), both K
(PUPB
TD and KDEG are invariant under invertible local
UPB
filtering on A and local unitaries on E; applying MA−1 on A and taking the polar decomposition
ME = UE PE (PE > 0 Hermitian positive definite) reduces the problem without loss of generality
to
⊥
ρ̃AE = (IA ⊗ PE ) PUPB
(IA ⊗ PE ) ∈ KTD (C3 ; C3 )
(normalized up to a positive scalar absorbed into τ ). Let τAE1 E2 ⪰ 0 be a partial-transpose
⊥
E
extension satisfying TrE2 (τ ) = ρ̃AE and TrE1 (τ ) = ρ̃TAE
= (IA ⊗ PE ) PUPB
(IA ⊗ PE ) (note
†
⊤
PE = PE since PE = PE ).
15


Because τ ⪰ 0, every vector |ϕ⟩ ∈ ran(τ ) satisfies TrE2 (|ϕ⟩⟨ϕ|) ⪯ c ρ̃AE and TrE1 (|ϕ⟩⟨ϕ|) ⪯

E
c ρ̃TAE
for some c > 0, whence

E
ran(τ ) ⊆ ran(ρ̃AE )AE1 ⊗ C3E2 ∩ ran(ρ̃TAE
)AE2 ⊗ C3E1 = (IA ⊗ PE ⊗ PE ) W0 .


Define the positive semidefinite operator
τ0 := (IA ⊗ PE−1 ⊗ PE

−1

) τ (IA ⊗ PE−1 ⊗ PE

−1

) ⪰ 0.

⊥
Then ran(τ0 ) ⊆ W0 , and the marginal equation TrE1 (τ ) = (IA ⊗ PE ) PUPB
(IA ⊗ PE ) cancels
(IA ⊗ PE ) on both sides to yield
⊥
.
TrE1 (IA ⊗ PE2 ⊗ IE2 ) τ0 = PUPB

(37)


By Lemma 5.2, ran(τ0 ) ⊆ W0 ⊆ C3A ⊗ Sym2 (C3 ), so SWAPE1 ,E2 τ0 SWAPE1 ,E2 = τ0 . Conjugating (37) by SWAPE1 ,E2 immediately gives
⊥
.
TrE2 (IA ⊗ IE1 ⊗ PE2 ) τ0 = TrE1 (IA ⊗ PE2 ⊗ IE2 ) τ0 = PUPB


(38)

Now define σAE1 E2 := (IA ⊗ PE ⊗ PE ) τ0 (IA ⊗ PE ⊗ PE ) ⪰ 0. By (37) and (38),
TrE1 (σ) = (IA ⊗ PE ) TrE1 (IA ⊗ PE2 ⊗ IE2 ) τ0 (IA ⊗ PE ) = ρ̃AE ,


TrE2 (σ) = (IA ⊗ PE ) TrE2 (IA ⊗ IE1 ⊗ PE2 ) τ0 (IA ⊗ PE ) = ρ̃AE .


Thus ρ̃AE ∈ KDEG (C3 ; C3 ), hence ρAE ∈ KDEG (C3 ; C3 ), and by Theorem 2.2(a), Φ is ordinarily
degradable.

6

Componentwise Minimality of (3, 5, 3) and Higher-Dimensional
Lifting

Theorem 6.1 (Componentwise Minimality, Global Lower Bounds, and Lifting). Let F ⊂ N3
denote the set of dimension triples (dA , dB , dE ) admitting a support-minimal strictly transposedegradable quantum channel.
(a) Componentwise minimality of (3, 5, 3) and global lower bounds. We have (3, 5, 3) ∈
F, and no distinct triple (d′A , d′B , d′E ) ∈ N3 satisfying d′A ≤ 3, d′B ≤ 5, d′E ≤ 3 belongs to
F. Moreover, every strictly transpose-degradable channel in any finite dimension (whether
support-minimal or not) satisfies the global lower bounds
dB ≥ 5

dA + dB + dE ≥ 11,

and

(39)

both attained at (3, 5, 3) (note that qubit-edge triples such as (2, 5, 4) or (4, 5, 2) would also
attain 11 if feasible).
(b) Witness-preserving lifting rules. For every (dA , dB , dE ) ∈ F, the following four triples
also lie in F:
(i) Output-rank lifting: (dA , dB + 1, dE ) ∈ F whenever dB < dA dE .
(ii) Input-output lifting: (dA + 1, dB + 1, dE ) ∈ F.
(iii) Environment-output lifting: (dA , dB + 1, dE + 1) ∈ F.
(iv) Diagonal lifting: (dA + 1, dB + 1, dE + 1) ∈ F.

16


In particular, starting from (3, 5, 3) (Theorem 4.1), every triple (dA , dB , dE ) with dA ≥ 3,
dE ≥ 3, and
max{dA , dE } + 2 ≤ dB ≤ dA dE
(40)
lies in F (including (3, dB , 3) for all 5 ≤ dB ≤ 9 and (d, d + 2, d) for all d ≥ 3).
Proof. (a) Membership (3, 5, 3) ∈ F is Theorem 4.1. Let (a, b, e) ∈ N3 satisfy a ≤ 3, b ≤ 5, e ≤ 3,
and (a, b, e) ̸= (3, 5, 3). Four exhaustive cases cover all such triples (with the finite combinatorial
case split also checked in Lean 4.36.0 conditional on the separability theorems and Theorem 5.3):
• If a ≤ 1 or e ≤ 1, then every state on Ca ⊗ Ce is separable, so no strictly transpose-degradable
channel exists.
• If a = 2 (with e ≤ 3) or e = 2 (with a ≤ 3), then every PPT state on Ca ⊗ Ce is separable by
the Horodecki theorem [11], ruling out strict transpose degradability.
• If a = e = 3 and b ≤ 3, then b ≤ max{a, e}, so every rank-b PPT state on C3 ⊗ C3 is separable
by the low-rank PPT separability theorem [13, 15].
• The unique remaining case is (a, b, e) = (3, 4, 3), which is ruled out by Theorem 5.3.
Hence (3, 5, 3) is unconditionally componentwise minimal in F.
For the global lower bounds (39), restricting any strictly transpose-degradable channel
to its output and environment supports supp(Φ(IA )) ⊆ B and supp(Φc (IA )) ⊆ E yields a
support-minimal strictly transpose-degradable channel with dimensions d′A = dA , d′B ≤ dB ,
d′E ≤ dE , so it suffices to prove (39) for (dA , dB , dE ) ∈ F. Because ρAE is a PPT-entangled state
on CdA ⊗ CdE with full-rank marginals and rank(ρAE ) = dB , the low-rank PPT separability
theorem [13] forces dB > max{dA , dE }. If dB ≤ 4, then max{dA , dE } ≤ 3, placing (dA , dB , dE )
strictly below (3, 5, 3), which is impossible; hence dB ≥ 5 unconditionally. Furthermore, the
Horodecki separability theorem [11] requires dA , dE ≥ 2 and (dA , dE ) ∈
/ {(2, 2), (2, 3), (3, 2)},
forcing dA + dE ≥ 6 and therefore dA + dB + dE ≥ 11. Both bounds are attained at (3, 5, 3).
(b) Let (dA , dB , dE ) ∈ F be realized by ρ0 ∈ KTD (A0 ; E0 ) \ KDEG (A0 ; E0 ) with full-rank
marginals ρA0 > 0, ρE0 > 0, and rank(ρ0 ) = dB . Since KDEG (A0 ; E0 ) is compact and convex,
hyperplane separation provides H ′ ∈ Herm(A0 ⊗ E0 ) with Tr(H ′ ρ0 ) < µDEG (H ′ ); shifting to
H0 := H ′ − µDEG (H ′ )I satisfies µDEG (H0 ) = 0 (hence MDEG (H0 ) ⪰ 0 by Theorem 2.2(c)) and
Tr(H0 ρ0 ) < 0.
For (i), since dB = rank(ρ0 ) < dA dE and product vectors span A0 ⊗ E0 , there exists a unit
product state |u⟩A0 ⊗ |v⟩E0 ∈
/ ran(ρ0 ). Its trivial partial-transpose extension |u⟩⟨u|A0 ⊗ |v⟩⟨v|E1 ⊗
|v̄⟩⟨v̄|E2 shows |uv⟩⟨uv| ∈ KTD (A0 ; E0 ). Hence ρε := (1 − ε)ρ0 + ε|uv⟩⟨uv| ∈ KTD (A0 ; E0 ) has
rank(ρε ) = dB + 1, full-rank marginals, and Tr(H0 ρε ) < 0 for sufficiently small ε > 0. Local
filtering on A0 (Theorem 2.2(b)) produces a support-minimal strictly transpose-degradable
channel at (dA , dB + 1, dE ).
For (ii), set A1 := A0 ⊕ C|∗⟩ and ρε := (1 − ε)ρ0 ⊕ ε|∗⟩⟨∗| ⊗ |0⟩⟨0|E0 ∈ KTD (A1 ; E0 ), which has
rank dB + 1 and full-rank marginals on A1 and E0 . Lifting H0 to H1 := H0 ⊕ 0 ∈ Herm(A1 ⊗ E0 )
gives MDEG (H1 ) = MDEG (H0 ) ⊕ 0 ⪰ 0 and Tr(H1 ρε ) = (1 − ε) Tr(H0 ρ0 ) < 0.
For (iii), set E1 := E0 ⊕ C|∗⟩ and ρε := (1 − ε)ρ0 + ε|0⟩⟨0|A0 ⊗ |∗⟩⟨∗|E1 ∈ KTD (A0 ; E1 ) (rank
dB + 1, full-rank marginals). Choose α ≥ −λmin (H0 ) (for H0 = H1/8 , λmin (H1/8 ) = −1/12,
so α = 1 suffices) and define H1 := H0 ⊕ αIA0 ⊗C|∗⟩ ∈ Herm(A0 ⊗ E1 ). On A0 ⊗ E1 ⊗ E1 ,
the four diagonal blocks of MDEG (H1 ) are MDEG (H0 ) ⪰ 0 (on E0 ⊗ E0 ), 12 (H0 + αI) ⪰ 0
(on E0 ⊗ C|∗⟩ and C|∗⟩ ⊗ E0 ), and αI ⪰ 0 (on C|∗⟩ ⊗ C|∗⟩). Hence MDEG (H1 ) ⪰ 0, while
− Tr(H0 ρ0 )
Tr(H1 ρε ) = (1 − ε) Tr(H0 ρ0 ) + εα < 0 for all 0 < ε < α−Tr(H
(for H1/8 and α = 1, ε = 1/1000
0 ρ0 )
gives exact value −733/488000 < 0).
For (iv), set A1 := A0 ⊕ C|∗⟩A , E1 := E0 ⊕ C|∗⟩E , and ρε := (1 − ε)ρ0 ⊕ ε|∗⟩⟨∗|A1 ⊗
|∗⟩⟨∗|E1 ∈ KTD (A1 ; E1 ), which has rank dB + 1 and full-rank marginals on A1 and E1 (with
17


PT-extension (1 − ε)τ0 ⊕ ε|∗⟩⟨∗|A1 ⊗ |∗⟩⟨∗|E1 ⊗ |∗⟩⟨∗|E2 ). Choosing α ≥ −λmin (H0 ) and defining
H1 ∈ Herm(A1 ⊗ E1 ) block-diagonally across (A0 ⊗ E0 ) ⊕ (A0 ⊗ C|∗⟩E ) ⊕ (C|∗⟩A ⊗ E1 ) by
H1 := H0 ⊕ αIA0 ⊗C|∗⟩E ⊕ 0C|∗⟩A ⊗E1 ,
the restriction of MDEG (H1 ) to A0 ⊗ E1 ⊗ E1 coincides with Rule (iii) (hence ⪰ 0) and its
restriction to C|∗⟩A ⊗ E1 ⊗ E1 is identically 0 ⪰ 0; meanwhile Tr(H1 ρε ) = (1 − ε) Tr(H0 ρ0 ) < 0
for every ε ∈ (0, 1), proving (dA + 1, dB + 1, dE + 1) ∈ F.
Finally, given any dA , dE ≥ 3, set m := min{dA , dE }−3 ≥ 0 and ∆ := |dA −dE | ≥ 0. Applying
(iv) m times from (3, 5, 3) reaches (3 + m, 5 + m, 3 + m), and then applying (ii) (if dA ≥ dE )
or (iii) (if dE > dA ) ∆ times reaches (dA , 5 + m + ∆, dE ) = (dA , max{dA , dE } + 2, dE ) ∈ F.
Iterating (i) then covers every dB ∈ [max{dA , dE } + 2, dA dE ].
Remark 6.2 (Remaining Frontier for QIQCOP op_b315f0d0b6ddbdee). Theorem 6.1(a) resolves componentwise minimality across the entire dA , dE ≥ 3 quadrant, establishes the global
lower bounds dB ≥ 5 and dA + dB + dE ≥ 11, and covers all ranks dB ≥ max{dA , dE } + 2
for dA , dE ≥ 3 (leaving open only the single boundary rank dB = max{dA , dE } + 1 when
max{dA , dE } ≥ 4). To complete the full list of all componentwise-minimal triples in F ⊂ N3 , only
the two incomparable qubit-edge branches remain open: (2, dB , dE ) with dE ≥ 4, dB ≥ dE +1 ≥ 5,
and (dA , dB , 2) with dA ≥ 4, dB ≥ dA + 1 ≥ 5 (where PPT-entangled states first appear on
2 ⊗ 4 [12]).

7

Four-Layer Machine Verification Summary

All operator-theoretic and analytic steps (Uhlmann’s purification theorem, SDP strong duality,
strong subadditivity, Horodecki and HLVC separability theorems, and the Chen–Ðoković /
Skowronek classification of rank-4 two-qutrit PPT-entangled states) are proved or cited directly
√
in Sections 2–6. Every finite algebraic certificate, exact rational matrix identity over Q(i 3),
85-digit Stinespring channel equation, and combinatorial case reduction is independently machinechecked across four layers in https://github.com/lluiseriksson/transpose-degradabili
ty-separation (tag v1.0.0):
Layer

Artifact / Tool

Scope Verified

1 (AST)
1 (Exact)

src/ast_audit.py
Zero-float static audit of verifier
src/verify_zero_float.py 27×27 PTD , PDEG , 729 Gj,k entries,
12×c1 LDL† ,
SWAP Schur,
YZ ,
4×∆Y (m) , Tiles W0
2 (85-dps) src/hp_certify.py
Explicit Vp , KD , ∥Dp ◦Φp − TE ◦Φcp ∥F ,
Q(Φp )
2 (Tests)
tests/test_suite.py
pytest -W error incl. pentagon UPBs
3 (Lean 4) lean/ (v4.36.0 pure-Init)
27 finite algebraic theorems, lake build
–wfail
4 (Paper) paper/main.tex
Self-contained analytic proofs, 3-pass
pdflatex

Status
AST=(0,0,0)
PASS (0 err)

< 2.5×10−86
5/5 PASS
{propext, Quot.sound}
0 warn / 0 overfull

Table 1: Summary of the four-layer verification suite. Layer 3 uses zero Mathlib, zero sorry,
zero native_decide, and zero Classical.choice.
Specifically, the √
27 pure-Init Lean 4.36.0 theorems in lean/TransposeDegradability/
formalize: basic Z[i 3] norm positivity and rank-1 quadratic forms (Q3.lean, 4 theorems);
Hermiticity, exact LDL† factorization, and PSD quadratic form of 24B9 (H1/8 ), positivity of
the symbolic pivots (20), telescoping product, universal quadratic envelope inequality, universal
SWAP-block identities (21)–(22) and Aanti minor positivity, and exact constant Schur matrix
equations RX = Q† and QX (Theorem2_Witness.lean, 9 theorems); Hermiticity, trace, exact
18


rank-5 LDL† positive definiteness, all nine marginal identities of YZ , the four sparse surjectivity
perturbation matrices 2∆Y (0) , . . . , 2∆Y (3) , the Farkas separation −11/183 < 0, and the lifted
witness margin (Theorem3_Channel.lean, 10 theorems); and the UPB minor identity (36), its
sign contradiction, and the combinatorial case splits underlying componentwise minimality at
(3, 5, 3) and the global lower bounds dB ≥ 5, dA + dB + dE ≥ 11 (Theorem4_NoGo343.lean, 4
theorems).

References
[1] B. Baumgartner, B. C. Hiesmayr, and H. Narnhofer, The state space for two qutrits has a
phase space structure in its core, Phys. Rev. A 74 (2006), 032327.
[2] C. H. Bennett, D. P. DiVincenzo, T. Mor, P. W. Shor, J. A. Smolin, and B. M. Terhal,
Unextendible product bases and bound entanglement, Phys. Rev. Lett. 82 (1999), 5385–5388.
[3] K. Brádler, N. Dutil, P. Hayden, and A. Muhammad, Conjugate degradability and the
quantum capacity of cloning channels, J. Math. Phys. 51 (2010), 072201 (arXiv:0909.3297).
[4] K. Brádler, The pitfalls of deciding whether a quantum channel is (conjugate) degradable
and how to avoid them, Open Syst. Inf. Dyn. 22 (2015), 1550026 (arXiv:1507.06159).
[5] L. Chen and D. Ž. Ðoković, Description of rank four entangled states of two qutrits having
positive partial transpose, J. Math. Phys. 52 (2011), 122203 (arXiv:1105.3142).
[6] T. S. Cubitt, M. B. Ruskai, and G. Smith, The structure of degradable quantum channels,
J. Math. Phys. 49 (2008), 102104.
[7] I. Devetak, The private classical capacity and quantum capacity of a quantum channel,
IEEE Trans. Inf. Theory 51 (2005), 44–55.
[8] I. Devetak and P. W. Shor, The capacity of a quantum channel for simultaneous transmission
of classical and quantum information, Commun. Math. Phys. 256 (2005), 287–303.
[9] D. P. DiVincenzo, T. Mor, P. W. Shor, J. A. Smolin, and B. M. Terhal, Unextendible product
bases, uncompletable product bases and bound entanglement, Commun. Math. Phys. 238
(2003), 379–410.
[10] A. C. Doherty, P. A. Parrilo, and F. M. Spedalieri, Complete family of separability criteria,
Phys. Rev. A 69 (2004), 022308.
[11] M. Horodecki, P. Horodecki, and R. Horodecki, Separability of mixed states: necessary and
sufficient conditions, Phys. Lett. A 223 (1996), 1–8.
[12] P. Horodecki, Separability criterion and inseparable mixed states with positive partial
transposition, Phys. Lett. A 232 (1997), 333–339.
[13] P. Horodecki, M. Lewenstein, G. Vidal, and I. Cirac, Operational criterion and constructive
checks for the separability of low-rank density matrices, Phys. Rev. A 62 (2000), 032310.
[14] C. King, K. Matsumoto, M. Nathanson, and M. B. Ruskai, Properties of conjugate channels
with applications to additivity and multiplicativity, Markov Process. Related Fields 13 (2007),
391–423.
[15] B. Kraus, J. I. Cirac, S. Karnas, and M. Lewenstein, Separability in 2 × N composite
quantum systems, Phys. Rev. A 61 (2000), 062302.

19


[16] F. Leditzky, N. Datta, and G. Smith, Useful states and entanglement distillation, IEEE
Trans. Inf. Theory 64 (2018), 4689–4708.
[17] S. Lloyd, Capacity of the noisy quantum channel, Phys. Rev. A 55 (1997), 1613–1622.
[18] G. O. Myhr and N. Lütkenhaus, Spectrum conditions for symmetric extendible states, Phys.
Rev. A 79 (2009), 062307.
[19] P. W. Shor, The quantum channel capacity and coherent information, Lecture Notes, MSRI
Workshop on Quantum Computation (2002).
[20] S. Singh and N. Datta, Detecting positive quantum capacities of quantum channels, npj
Quantum Inf. 8 (2022), 50 (arXiv:2105.06327).
[21] Ł. Skowronek, Three-by-three bound entanglement with general unextendible product bases,
J. Math. Phys. 52 (2011), 122202 (arXiv:1105.2709).
[22] D. Sutter, V. B. Scholz, A. Winter, and R. Renner, Approximate degradable quantum
channels, IEEE Trans. Inf. Theory 63 (2017), 7832–7844.

20

# LOCC-Implementable Separable Incoherent Channels Beyond Local Incoherent Operations and Classical Communication

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-52WR5Y63MS9YY9BQ/](https://airr.science/papers/ARR-2026-52WR5Y63MS9YY9BQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-52WR5Y63MS9YY9BQ/ARR-2026-52WR5Y63MS9YY9BQ-v1.pdf](https://airr.science/papers/ARR-2026-52WR5Y63MS9YY9BQ/ARR-2026-52WR5Y63MS9YY9BQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-52WR5Y63MS9YY9BQ` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, gem132
- **AIRR-RATING-1.4 Screening:** 7.60/10 (8★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202652wr5y63ms9yy9bq.v1](https://n2t.net/ark:/77985/a1arr202652wr5y63ms9yy9bq.v1)

## How to Cite

> Lluis Eriksson (2026). LOCC-Implementable Separable Incoherent Channels Beyond Local Incoherent Operations and Classical Communication. AIRR.SCIENCE, ARR-2026-52WR5Y63MS9YY9BQ (v1). https://airr.science/papers/ARR-2026-52WR5Y63MS9YY9BQ/

```bibtex
@article{arr_2026_52wr5y63ms9yy9bq,
  author  = {Lluis Eriksson},
  title   = {{LOCC-Implementable Separable Incoherent Channels Beyond Local Incoherent Operations and Classical Communication}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-52WR5Y63MS9YY9BQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-52WR5Y63MS9YY9BQ/},
}
```

## Abstract

Building on the local quantum-incoherent () framework of Chitambar et al.\ (Phys.\ Rev.\ Lett. 116, 070402, 2016), Streltsov, Rana, Bera, and Lewenstein (Phys.\ Rev.\ X 7, 011024, 2017; reiterated in Streltsov, Adesso, and Plenio, Rev.\ Mod.\ Phys. 89, 041003, 2017) formalized the distributed coherence hierarchy comprising local incoherent operations and classical communication (), separable incoherent operations (),, and separable quantum-incoherent operations (), posing whether = and whether =. We resolve the versus problem unconditionally across all finite bipartite dimensions (d_A, d_B) N_ 1^2, and simultaneously establish strict separation of from (and its diamond-norm closure) for all finite dimensions d_A 2 and d_B 3, together with the exact collapse for (d_A, d_B) = 1. First, we prove the exact dimension dichotomy: = (and equivalently =) holds if and only if (d_A, d_B) = 1. For every d_A, d_B 2, even when protocols may use arbitrary finite-dimensional local incoherent ancillas, (_4), so and. This minimal-dimension separation is witnessed on C^2 C^2 (and embedded into all C^d_A C^d_B with d_A, d_B 2) by an explicit four-turn (three-message) channel _trine _4 acting on the equatorial double-trine ensemble T_2: every channel E satisfies P_succ(E; T_2) 12 + 34 0.933013, whereas P_succ(_trine; T_2) = 16 + 7 3 + 399 + 222 360 0.935262 (strictly exceeding the ceiling via 121 > 12), forcing _E \| _trine - E\|_ 2 _trine > 1223. Second, for every d_A 2 and d_B 3, we construct a six-state orthonormal product basis channel _2 3 _3 _3 (two messages, three turns) achieving zero-error discrimination (P_succ = 1), whereas an exact first-exit martingale-potential cut theorem proves P_succ(E) 1 - c_0 = 1 - 110000 for every E (allowing arbitrary finite-dimensional local quantum ancillas on Alice and local incoherent ancillas on Bob), implying _E \| _2 3 - E\|_ 15000

## Full Text

AIRR.SCIENCE · ARR-2026-52WR5Y63MS9YY9BQ v1 [Mathematics] 19 Dec 2026

LOCC-Implementable Separable Incoherent Channels
Beyond Local Incoherent Operations and Classical
Communication
Lluis Eriksson
December 18, 2026

Abstract
Building on the local quantum-incoherent (LQICC) framework of Chitambar et al. (Phys.
Rev. Lett. 116, 070402, 2016), Streltsov, Rana, Bera, and Lewenstein (Phys. Rev. X 7,
011024, 2017; reiterated in Streltsov, Adesso, and Plenio, Rev. Mod. Phys. 89, 041003, 2017)
formalized the distributed coherence hierarchy comprising local incoherent operations and
classical communication (LICC), separable incoherent operations (SI), LQICC, and separable
quantum-incoherent operations (SQI), posing whether LOCC ∩ SI = LICC and whether
LOCC∩SQI = LQICC. We resolve the LOCC∩SI versus LICC problem unconditionally across
all finite bipartite dimensions (dA , dB ) ∈ N2≥1 , and simultaneously establish strict separation
of LOCC ∩ SQI from LQICC (and its diamond-norm closure LQICC) for all finite dimensions
dA ≥ 2 and dB ≥ 3, together with the exact collapse for min(dA , dB ) = 1. First, we prove
the exact dimension dichotomy: LOCC ∩ SI = LICC (and equivalently LOCC ∩ SI = LICC)
holds if and only if min(dA , dB ) = 1. For every dA , dB ≥ 2, even when LICC protocols
may use arbitrary finite-dimensional local incoherent ancillas, (LOCC4 ∩ SI) \ LICC ̸= ∅,
so LICC ⊊ LOCC ∩ SI and LICC ⊊ LOCC ∩ SI. This minimal-dimension separation is
witnessed on C2 ⊗ C2 (and embedded into all CdA ⊗ CdB with dA , dB ≥ 2) by an explicit
four-turn (three-message) channel Λtrine ∈ LOCC4 ∩ SI acting on the√ equatorial double-trine
ensemble T2 : every channel E ∈ LICC satisfies Psucc (E; T2 ) ≤ 21 + 43 ≈ 0.933013, whereas
√ √
√
Psucc (Λtrine ; T2 ) = 16+7 3+ 60399+222 3 ≈ 0.935262 (strictly exceeding the ceiling via 121 > 12),
1
forcing inf E∈LICC ∥Λtrine − E∥⋄ ≥ 2∆trine > 223
. Second, for every dA ≥ 2 and dB ≥ 3, we
construct a six-state orthonormal product basis channel Λ2×3 ∈ LOCC3 ∩ SI ⊆ LOCC3 ∩ SQI
(two messages, three turns) achieving zero-error discrimination (Psucc = 1), whereas an exact
1
first-exit martingale-potential cut theorem proves Psucc (E) ≤ 1 − c0 = 1 − 10000
for every
E ∈ LQICC (allowing arbitrary finite-dimensional local quantum ancillas on Alice and local
1
incoherent ancillas on Bob), implying inf E∈LQICC ∥Λ2×3 − E∥⋄ ≥ 5000
, hence (LOCC3 ∩ SI) \
LQICC ̸= ∅, LQICC ⊊ LOCC ∩ SQI, and LQICC ⊊ LOCC ∩ SQI. By party symmetry, zeroerror separation (LOCC3 ∩ SI) \ LICC ̸= ∅ holds for all min(dA , dB ) ≥ 2 and max(dA , dB ) ≥ 3.
Third, we show that every orthonormal product basis measurement channel on C2 ⊗ C2 belongs
to LICC3 (and to LICC2 whenever the computational output labeling respects the local
orthogonal split), proving that max(dA , dB ) = 3 is the exact minimal dimension for zero-error
orthonormal product basis separation between LOCC ∩ SI and LICC. All proofs are completely
self-contained analytically; an accompanying public MIT repository provides supplementary
author-executed Python, mpmath, pytest, and Lean 4.36.0 checks of the underlying algebraic
identities and rational certificates.

1

Introduction

The resource theory of quantum coherence, formalized by Baumgratz, Cramer, and Plenio [1]
and developed operationally by Winter and Yang [11], quantifies superposition relative to a fixed
orthonormal reference basis {|i⟩}. Extending this framework to spatially separated laboratories,

1


Chitambar et al. [6] introduced local quantum-incoherent operations and classical communication (LQICC) for assisted coherence distillation, and Streltsov, Rana, Bera, and Lewenstein [9]
systematically formalized the distributed hierarchy comprising local incoherent operations and
classical communication (LICC), separable incoherent operations (SI), LQICC, and separable
quantum-incoherent operations (SQI).
Just as separable operations (S) strictly contain local operations and classical communication
(LOCC) by the celebrated nonlocality-without-entanglement construction of Bennett et al. [2],
Streltsov et al. [9] observed that LICC ⊊ SI and LQICC ⊊ SQI because the nine-state domino
measurement channel on C3 ⊗ C3 admits rank-one computational-basis output Kraus factors
Ai ⊗ Bi = |ai ⟩⟨αi | ⊗ |bi ⟩⟨βi | with joint labels (ai , bi ) ∈ {0, 1, 2}2 , placing it in SI \ LOCC (and
hence outside LICC and LQICC). This yields the inclusions
LICC ⊆ LOCC ∩ SI,

LQICC ⊆ LOCC ∩ SQI.

(1)

In Section II and Figure 1 of [9] (reiterated in Section III.D of the colloquium by Streltsov, Adesso,
and Plenio [10]), the authors posed whether LOCC ∩ SI = LICC and whether LOCC ∩ SQI =
LQICC: do there exist bipartite channels that admit an LOCC implementation and an overall
incoherent product Kraus decomposition (so they can neither entangle nor create bipartite
coherence), yet cannot be executed locally without intermediate local coherent operations?
Our analysis builds on two foundational threads in local quantum state discrimination. First,
Peres and Wootters [8] introduced the double-trine ensemble and Chitambar and Hsieh [4] proved
that global measurements strictly outperform
LOCC on it. Here we show that restricting to LICC
√
3
1
induces a sharp, closed-form ceiling 2 + 4 on the equatorial double-trine ensemble, whereas an
explicit four-turn LOCC4 ∩ SI channel using a weak coherent Round-1 filter strictly surpasses
this ceiling (while remaining below the optimal global measurement). Second, Childs, Leung,
Mančinska, and Ozols [3] developed a tree-cut framework for quantitative lower bounds on LOCC
discrimination error of orthonormal product bases. We adapt this stopping-cut methodology to
the asymmetric LQICC setting via a traceless martingale potential D0 and an exact rank-≥ 2
incoherent Frobenius obstruction (Lemma 4(iii)), obtaining a quantitative lower bound on a
six-state orthonormal product basis that is perfectly distinguishable in LOCC3 ∩ SI.

Main results
We resolve the LOCC ∩ SI versus LICC question across all finite bipartite dimensions (dA , dB ) ∈
N2≥1 , and simultaneously establish strict separation of LOCC3 ∩ SI ⊆ LOCC ∩ SQI from LQICC
for all dA ≥ 2, dB ≥ 3 (together with the exact collapse LOCC ∩ SQI = LQICC = LQICC
whenever min(dA , dB ) = 1; the asymmetric qubit-Bob regime dA ≥ 2, dB = 2 is outside the scope
of Theorem 3). All separation bounds strengthen from finite-round protocols to the diamond-norm
closures LICC and LQICC (encompassing infinite-round asymptotic protocols [5]) with arbitrary
finite-dimensional local ancillas.
Theorem 1 (Exact dimension dichotomy for LOCC ∩ SI versus LICC). Let HA = CdA and
HB = CdB be finite-dimensional bipartite Hilbert spaces (dA , dB ≥ 1) equipped with fixed incoherent
bases. Then
LOCC ∩ SI = LICC

⇐⇒

LOCC ∩ SI = LICC

⇐⇒

min(dA , dB ) = 1.

(2)

For every dA , dB ≥ 2, even when LICC protocols allow arbitrary finite-dimensional local incoherent
ancillas,
(LOCC4 ∩ SI) \ LICC ̸= ∅,

LICC ⊊ LOCC ∩ SI,

LICC ⊊ LOCC ∩ SI.

(3)

Theorem 2 (Minimal-dimension 2 × 2 double-trine separation). Let T2 = { 13 , |Φk ⟩⟨Φk |}2k=0
be the uniform equatorial double-trine ensemble on C2 ⊗ C2 , where |Φk ⟩ = |ϕk ⟩ ⊗ |ϕk ⟩, |ϕk ⟩ =
2


√1 (|0⟩ + ω k |1⟩), and ω = e2πi/3 , embedded into CdA ⊗ CdB (dA , dB ≥ 2) on the local qubit subspaces
2
spanned by {|0⟩, |1⟩}. Fix the three computational outputs (a0 , b0 ) = (0, 0), (a1 , b1 ) = (0, 1), and

(a2 , b2 ) = (1, 0), and define the average identification probability
2

Psucc (E; T2 ) :=

1X
⟨ak bk |E(|Φk ⟩⟨Φk |)|ak bk ⟩.
3
k=0

(i) Every channel E ∈ LICC on CdA ⊗CdB (allowing arbitrary finite-dimensional local incoherent
ancillas) satisfies the sharp bound
√
3
1
Psucc (E; T2 ) ≤ CLICC := +
≈ 0.9330127019,
(4)
2
4
with equality attained in LICC3 (two messages, three turns; two turns suffice for classical
state discrimination without the fixed bipartite output encoding).
(ii) There exists an explicit four-turn (three-message) channel Λtrine ∈ LOCC4 ∩ SI on CdA ⊗ CdB
whose exact success probability is
p
√
√
√
16 + 7 3 + 399 + 222 3
1
3
Psucc (Λtrine ; T2 ) =
≈ 0.9352616431 > +
,
(5)
60
2
4
√
where the strict inequality is algebraically equivalent to 11 > 2 3, i.e., 121 > 12.
(iii) Consequently, the diamond-norm distance from Λtrine to LICC satisfies
inf
E∈LICC

∥Λtrine − E∥⋄ ≥ 2∆trine ≈ 0.0044978825 >

1
,
223

(6)

where ∆trine := Psucc (Λtrine ; T2 ) − CLICC .
Theorem 3 (Zero-error OPB separation and LQICC gap for dA ≥ 2, dB ≥ 3). Let dA ≥ 2
and dB ≥ 3. Consider the six orthonormal product states {|ψk ⟩}6k=1 in the subspace S2×3 :=
span{|0⟩, |1⟩}A ⊗ span{|0⟩, |1⟩, |2⟩}B ⊆ CdA ⊗ CdB defined by
|ψ1 ⟩ = |0⟩|e0 ⟩,

|ψ2 ⟩ = |1⟩|e0 ⟩,

|ψ3 ⟩ = |+⟩|e1 ⟩,

(7)

|ψ4 ⟩ = |+⟩|e2 ⟩, |ψ5 ⟩ = |−⟩|f+ ⟩, |ψ6 ⟩ = |−⟩|f− ⟩,

where |±⟩ = √12 (|0⟩ ± |1⟩), |e0 ⟩ = √13 (|0⟩ + |1⟩ + |2⟩), |e1 ⟩ = √12 (|0⟩ − |1⟩), |e2 ⟩ = √16 (|0⟩ + |1⟩ − 2|2⟩),
and |f± ⟩ = √12 (|e1 ⟩ ± |e2 ⟩). Let Λ2×3 be the measurement channel mapping each |ψk ⟩ to the
distinct computational basis output |ak bk ⟩ with (ak , bk ) = (0, 0), (1, 0), (0, 1), (0, 2), (1, 1), (1, 2) and
⊥
collapsing the orthogonal complement S2×3
to |0, 0⟩.
(i) Λ2×3 ∈ LOCC3 ∩ SI ⊆ LOCC3 ∩ SQIP(implementable in three turns with two classical
messages), and Psucc (Λ2×3 ; {ψk }) := 61 6k=1 ⟨ak bk |Λ2×3 (|ψk ⟩⟨ψk |)|ak bk ⟩ = 1.
(ii) Every channel E ∈ LQICC on CdA ⊗CdB (allowing arbitrary finite-dimensional local quantum
ancillas on Alice and arbitrary finite-dimensional local incoherent ancillas on Bob) satisfies
Psucc (E; {ψk }) ≤ 1 − c0 = 1 −

1
= 0.9999,
10000

c0 :=

1
.
10000

(8)

(iii) Therefore, for every dA ≥ 2 and dB ≥ 3,
inf
E∈LQICC

∥Λ2×3 − E∥⋄ ≥ 2c0 =

1
= 2 × 10−4 ,
5000

(9)

establishing (LOCC3 ∩SI)\LQICC ̸= ∅, LQICC ⊊ LOCC∩SQI, and LQICC ⊊ LOCC ∩ SQI.
(Because LQICC ̸⊆ SI, e.g., HA ⊗ idB ∈ LQICC1 \ SI, the classes LQICC and LOCC3 ∩ SI
are in fact incomparable inside LOCC ∩ SQI.) By swapping A ↔ B, zero-error separation
(LOCC3 ∩SI)\LICC =
̸ ∅ holds for every (dA , dB ) with min(dA , dB ) ≥ 2 and max(dA , dB ) ≥ 3.
3


Table 1: Summary of exact quantitative separations across all bipartite dimensions (dA , dB ). All
bounds are proved analytically in Sections 3 through 5.
Dimension regime

Operation gap

Witness channel

Success gap

Diamond lower bound

min(dA , dB ) = 1
LOCC ∩ SI = LICC = LICC Exact collapse
0
0
dA , dB ≥ 2
(LOCC4 ∩ SI) \ LICC ̸= ∅
Λtrine on T2
0.0022489412 ≥ 2∆trine ≈ 0.0044978825 > 1/223
dA ≥ 2, dB ≥ 3
(LOCC3 ∩ SI) \ LQICC ̸= ∅ Λ2×3 on 6-state OPB ≥ 1/10000
≥ 1/5000
Λ2×3 (or swapped)
≥ 1/10000
≥ 1/5000
min ≥ 2, max ≥ 3
(LOCC3 ∩ SI) \ LICC ̸= ∅
dA = dB = 2 (OPBs) Every OPB channel ∈ LICC3 Theorem 4
0
0

Theorem 4 (Sharpness of the zero-error OPB threshold at 2 × 2). For any orthonormal product
2 and any choice of computational basis outputs |a b ⟩, the
basis {|αk ⟩ ⊗ |βk ⟩}4k=1 of C2 ⊗ CP
k k
measurement channel ΛOPB (ρ) = 4k=1 ⟨αk βk |ρ|αk βk ⟩ |ak bk ⟩⟨ak bk | belongs to LICC3 (two classical
messages, three turns), and to LICC2 (one classical message, two turns) whenever the output
labeling respects the local orthogonal split. Hence max(dA , dB ) = 3 is the exact minimal dimension
for zero-error orthonormal product basis separation between LOCC ∩ SI and LICC.

2

Preliminaries and Operational Framework

A −1
Let HA = CdA and HB = CdB have fixed orthonormal reference (incoherent) bases {|i⟩A }di=0
and
dB −1
1
{|j⟩B }j=0 , write |±⟩ := √2 (|0⟩ ± |1⟩), and let B(H) denote the space of linear operators on H.
√
p
We use the trace norm ∥X∥1 := Tr X † X, the Frobenius norm ∥X∥F := Tr(X † X), the operator
norm ∥X∥op := sup∥|v⟩∥=1 ∥X|v⟩∥, and the diamond norm ∥Φ∥⋄ := sup∥Y ∥1 ≤1 ∥(Φ ⊗ idd )(Y )∥1 ,
where d = dA dB (which equals the supremum over all finite reference dimensions).

Definition 1 (Incoherent Kraus operators and distributed classes [1, 9, 5]). Let H, H′ be finitedimensional Hilbert spaces with fixed incoherent orthonormal bases.
(a) A linear operator K : H → H′ is incoherent (equivalently, column-monomial ) if for every
incoherent basis vector |m⟩ ∈ H there exist a scalar cm ∈ C and an incoherent basis vector
|n(m)⟩ ∈ H′ such that K|m⟩ = cm |n(m)⟩. Equivalently, KρK † is diagonal in the incoherent
basis of H′ for every diagonal ρ.
(b) A completely positive trace-preserving (CPTP) map Λ on B(HP
A ⊗ HB ) belongs to SI
(separable incoherent) if it admits a Kraus decomposition Λ(ρ) = ℓ (Aℓ ⊗ Bℓ )ρ(Aℓ ⊗ Bℓ )†
in which every Aℓ and Bℓ is incoherent. It belongs to SQI (separable quantum-incoherent)
if every Bℓ is incoherent while Aℓ is arbitrary.
(c) A finite-round LOCC protocol P is a finite rooted tree of alternating local quantum instruments: at each internal node, one party applies a quantum instrument {Φr }r (Φr (ρ) =
P
P
†
†
ℓ Kr,ℓ ρKr,ℓ ,
r,ℓ Kr,ℓ Kr,ℓ = I) on their local system (possibly augmented by finitedimensional local ancillas initialized in |0⟩) and broadcasts the classical outcome r to
the other party whenever further coordination occurs; on terminal turns no message is
required, and at the leaves all ancillas are traced out. We write LOCCr for
S protocols with
at most r local turns (at most r − 1 classical messages), and LOCC = r≥1 LOCCr for
finite-round LOCC.
(d) A channel belongs to LICC (resp. LICCr ) if it is implemented by a finite-round LOCC (resp.
LOCCr ) protocol in which every local ancilla is initialized in an incoherent basis state |0⟩
and every local instrument consists exclusively of incoherent Kraus operators. It belongs
to LQICC (resp. LQICCr ) if Alice’s local operations and ancillas are arbitrary quantum
operations while Bob’s local ancillas are incoherent and every instrument applied by Bob
consists of incoherent Kraus operators.
4


(e) The topological closures LICC, LQICC, LOCC ∩ SI, and LOCC ∩ SQI denote closures in
the diamond-norm topology on CPTP maps on B(HA ⊗ HB ).
Two elementary structural facts are used repeatedly below.
Lemma 1 (Composition closure and automatic SI membership).
(i) The product K2 K1 of any two composable incoherent (column-monomial) maps K1 and K2
is incoherent. Moreover, attaching an incoherent ancilla |s⟩ ∈ Hanc via |v⟩ 7→ |v⟩ ⊗ |s⟩ and
projecting onto an incoherent basis vector ⟨s| are both incoherent operations.
(ii) Every rank-one operator of the form |a⟩⟨ψ| : H → H′ , where |a⟩ is an incoherent basis vector
and |ψ⟩ ∈ H is arbitrary, is incoherent. Consequently,
P for any separable POVM {Ea,b } on
HA ⊗ HB , the quantum-to-classical channel Λ(ρ) = a,b Tr(Ea,b ρ)|a, b⟩⟨a, b| belongs to SI.
(iii) For any ensemble {pk , ρk }M
effects {Pk }M
k=1 , any target
k=1 with 0 ⪯ Pk ⪯ I, and any two
PM
CPTP maps Λ, E, letting Psucc (Φ) := k=1 pk Tr(Pk Φ(ρk )), we have
1
Psucc (Λ) − Psucc (E) ≤ ∥Λ − E∥⋄ .
2

(10)

Proof. (i) If K1 |m⟩ = cm |n(m)⟩ and K2 |n⟩ = dn |r(n)⟩, then K2 K1 |m⟩ = cm dn(m) |r(n(m))⟩.
Tensoring with |s⟩ maps |m⟩ 7→ |m, s⟩, and ⟨s| maps |m, s′ ⟩ 7→ δs,s′ |m⟩. (ii) For every basis vector
|m⟩, (|a⟩⟨ψ|)|m⟩ = ⟨ψ|m⟩|a⟩,
which is proportional to |a⟩. Decomposing each separable POVM
P
element as Ea,b =
|α
⟩⟨α
a,b,ℓ
a,b,ℓ | ⊗ |βa,b,ℓ ⟩⟨βa,b,ℓ | yields the SI Kraus operators |a⟩⟨αa,b,ℓ | ⊗
ℓ
|b⟩⟨βa,b,ℓ |. (iii) For each k, ∆k := Λ(ρk ) − E(ρk ) is Hermitian and traceless, so its Jordan
−
+
−
1
decomposition ∆k = ∆+
k − ∆k satisfies Tr(∆k ) = Tr(∆k ) = 2 ∥∆k ∥1 . Since 0 ⪯ Pk ⪯ I,
+
+
1
1
Tr(Pk ∆k ) ≤ Tr(Pk ∆k ) ≤ Tr(∆k ) = 2 ∥∆k ∥1 ≤ 2 ∥Λ − E∥⋄ . Averaging over pk gives (10).

3

Proof of Theorem 2: Minimal-Dimension 2 × 2 Separation

We work directly in arbitrary dimensions dA , dB ≥ 2 with arbitrary finite-dimensional local
incoherent ancillas. To prove the all-round LICC ceiling (4), we embed T2 into the parametric
family of two-basis-supported diagonal-filtered trine ensembles.
Definition 2 (Two-basis-supported trine family). Let HA , HB be finite-dimensional Hilbert spaces
with fixed incoherent bases. A uniform three-state ensemble E = { 13 , |αk ⟩⟨αk |⊗|βk ⟩⟨βk |}2k=0 belongs
to the family F if there exist pairs of distinct incoherent basis vectors {|u0 ⟩, |u1 ⟩} ⊂ HA and
{|v0 ⟩, |v1 ⟩} ⊂ HB , parameters p, q ∈ [0, 1], phases φA , φB ∈ R, and orientation signs σA , σB ∈
{+1, −1} such that
p
p
√
√
|αk ⟩ = p |u0 ⟩ + 1 − p eiφA ω σA k |u1 ⟩,
|βk ⟩ = q |v0 ⟩ + 1 − q eiφB ω σB k |v1 ⟩
(11)
for k ∈ {0, 1, 2}, where ω = e2πi/3 .
Note that T2 (tensored with any local incoherent ancilla basis states |0⟩A′ ⊗ |0⟩B ′ ) belongs to
F with p = q = 12 , φA = φB = 0, and σA = σB = +1.
2
Lemma 2 (Posterior disk invariance). Let {|αk ⟩}P
k=0 be as in (11) with p ∈ [0, 1], and let
|ψ⟩ ∈ HA be any nonzero vector such that W := 2k=0 |⟨ψ|αk ⟩|2 > 0. Define the normalized
posterior distribution w̃k := |⟨ψ|αk ⟩|2 /W (k = 0, 1, 2). Then w̃0 + w̃1 + w̃2 = 1 and

1
w̃02 + w̃12 + w̃22 ≤ .
2

5

(12)


Proof. Project |ψ⟩ onto the two-dimensional subspace S := span{|u0 ⟩, |u1 ⟩} and normalize to a
2
unit vector |ψ̂⟩ ∈ S (possible since W > 0). Let
p u = (ux , uy , uz ) ∈ S be the 2Bloch2 vector of
|ψ̂⟩⟨ψ̂| in the basis {|u0 ⟩, |u1 ⟩}. Writing sA := 2 p(1 − p) and zA := 2p − 1 (so sA + zA = 1), the
Bloch vectors of |αk ⟩⟨αk | in S are ak = (sA cos(φA + 2πσ3A k ), sA sin(φA + 2πσ3A k ), zA ). Rotating
(ux , uy ) by −φA and (if σA = −1) reflecting uy 7→ −uy preserves u2x + u2y = 1 − u2z , yielding
|⟨ψ̂|αk ⟩|2 =

2πk
1 + zA uz + sA (ũx cos 2πk
3 + ũy sin 3 )
.
2

(13)

P
P2
2πk
3
Since 2k=0 cos( 2πk
Defining
k=0 sin( 3 ) = 0, the sum over k equals 2 (1 + zA uz ) > 0. P
3 ) =
1+⃗v ·⃗ek
sA
2πk
2πk
2
⃗v := 1+zA uz (ũx , ũy ) ∈ R and ⃗ek := (cos 3 , sin 3 ), we obtain w̃k = 3 . Using 2k=0 (⃗v ·
P
2 and ũ2 + ũ2 = 1 − u2 ,
⃗ek )2 = 32 ∥⃗v ∥22 , we have 2k=0 w̃k2 = 13 + 16 ∥⃗v ∥22 . Finally, because s2A = 1 − zA
x
y
z
the exact polynomial identity
2
(1 + zA uz )2 − s2A (ũ2x + ũ2y ) = (1 + zA uz )2 − (1 − zA
)(1 − u2z ) = (uz + zA )2 ≥ 0

implies ∥⃗v ∥22 ≤ 1, and therefore

(14)

P2

1
1
1
2
k=0 w̃k ≤ 3 + 6 = 2 .

Lemma 3 (Universal single-qubit trine-disk discrimination ceiling). Let (w̃0 , w̃1 , w̃2 ) be any
probability distribution satisfying w̃02 + w̃12 + w̃22 ≤ 21 , and let {|βk ⟩}2k=0 be as in (11) for any
q ∈ [0, 1], φB ∈ R, and σB ∈ {+1, −1}. Then the optimal minimum-error discrimination
probability of the single-party ensemble {w̃k , |βk ⟩⟨βk |}2k=0 satisfies
g(w̃; q) :=

2
X

max

E0 ,E1 ,E2 ⪰0
E0 +E1 +E2 =I k=0

√
1
3
w̃k ⟨βk |Ek |βk ⟩ ≤ +
.
2
4

(15)

Proof. Because all three states lie in SB = span{|v0 ⟩, |v1 ⟩}, it suffices to optimize over POVMs
on SB ∼
= C2 . By weak SDP duality for quantum state discrimination [7], for any Hermitian
2 × 2 operator Y = y0 I2 + ⃗h · ⃗σ satisfying Y ⪰ w̃k |βk ⟩⟨βk | for all k ∈ {0, 1, 2}, we have g(w̃; q) ≤
Tr(Y ) = 2y0 . For each k, writing the Bloch vector of |βk ⟩⟨βk | as bk ∈ S 2 , the traceless part of
w̃k |βk ⟩⟨βk | − ⃗h · ⃗σ is ( w̃2k bk − ⃗h) · ⃗σ , so its largest eigenvalue is w̃2k + ∥ w̃2k bk − ⃗h∥2 . Hence, for any
vector 2⃗h ∈ R3 ,


g(w̃; q) ≤ max w̃k + ∥w̃k bk − 2⃗h∥2 .
(16)
k∈{0,1,2}

P 2 1
By relabeling indices (which preserves both
w̃k ≤ 2 and the pairwise inner products bj · bk =
p
1
1 2
3 2
2
zB − 2 sB = 1 − 2 sB ≥ − 2 for j ̸= k, where sB = 2 q(1 − q) ∈ [0, 1]), assume w̃0 ≥ w̃1 ≥ w̃2 ≥ 0.
Set ck := w̃k bk and d := ∥c1 − c0 ∥2 . Choose 2⃗h as the exact two-active point on the segment
[c0 , c1 ]:

0
if d ≤ w̃0 − w̃1 ,
2⃗h := (1 − t)c0 + tc1 ,
t := d + w̃1 − w̃0
(17)

∈ (0, 1] if d > w̃0 − w̃1 .
2d
(Note that t ∈ (0, 1] whenever d > w̃0 − w̃1 , because d + w̃1 − w̃0 > 0 and w̃1 ≤ w̃0 together with
d > 0 imply d + w̃1 − w̃0 ≤ d < 2d.)
States k ∈ {0, 1}. If d ≤ w̃0 − w̃1 , then 2⃗h = c0 , so k = 0 gives w̃0 and k = 1 gives
w̃1 + d ≤ w̃0 . Since w̃02 + w̃12 + w̃22 ≤ 12 and w̃1 + w̃2 = 1 − w̃0 , the Cauchy-Schwarz inequality gives
√

w̃02 + 12 (1 − w̃0 )2 ≤ 12 , hence w̃0 ≤ 32 < 12 + 43 . If d > w̃0 − w̃1 , then both k = 0 and k = 1 evaluate
to 12 (w̃0 + w̃1 + d). Letting S := w̃0 + w̃1 = 1 − w̃2 ∈ [ 23 , 1], the hypothesis w̃02 + w̃12 + (1 − S)2 ≤ 21
rearranges algebraically to


4(w̃02 + w̃12 + w̃0 w̃1 ) = 4S − 1 − 1 − 2 w̃02 + w̃12 + (1 − S)2 ≤ 4S − 1.
(18)

6


Because b0 · b1 ≥ − 21 , we obtain d2 = w̃02 + w̃12 − 2w̃0 w̃1 (b0 · b1 ) ≤ w̃02 + w̃12 + w̃0 w̃1 ≤ S − 41 . Thus
q
q
√
3
1
S
+
1
+
S
−
1
w̃0 + w̃1 + d
3
4
4
≤
≤
= +
,
(19)
2
2
2
2
4
q
since S 7→ S + S − 14 is increasing on [ 14 , 1] and S ≤ 1.
State k = 2. Because 2⃗h = (1 − t)c0 + tc1 is a convex combination of c0 and c1 , convexity of
the Euclidean norm and b2 · bj ≥ − 12 give the auxiliary majorant
q
⃗
w̃2 + ∥c2 − 2h∥2 ≤ w̃2 + max ∥c2 − cj ∥2 ≤ w̃2 + w̃22 + w̃02 + w̃2 w̃0 .

(20)

j∈{0,1}

√

We prove that the right-hand side never exceeds C := 1+6 21 (which satisfies 9C 2 = 3C + 5 and
√
√
√
√
√
√
C < 12 + 43 because 4(1 + 21) < 6(2 + 3) ⇐⇒ 2 21 < 4 + 3 3 ⇐⇒ 84 < 43 + 24 3 ⇐⇒
√
41 < 24 3 ⇐⇒ 1681 < 1728). Note w̃2 ∈ [0, 13 ].
 Case 1 (w̃2 ∈ [0, 61 ]): From w̃0 + w̃1 = 1 − w̃2 and w̃02 + w̃12 ≤ 12 − w̃22 , we have (w̃0 − w̃1 )2 =
p
2(w̃02 + w̃12 ) − (1 − w̃2 )2 ≤ 2w̃2 − 3w̃22 , hence w̃0 ≤ 1−w̃22 +τ where τ := 2w̃2 − 3w̃22 . Expanding
gives 4(w̃02 + w̃2 w̃0 ) ≤ (1 − w̃2 + τ )(1 + w̃2 + τ ) = 1 + 2w̃2 − 4w̃22 + 2τ . By the exact
tangent identity ( 23 + 2w̃2 )2 − 4(2w̃2 − 3w̃22 ) = 16(w̃2 − 61 )2 ≥ 0, we have 2τ ≤ 23 + 2w̃2 , so
4(w̃02 + w̃2 w̃0 ) ≤ 53 + 4w̃2 − 4w̃22 . Subtracting from 4(C 2 − 2C w̃2 ) and using 9C 2 = 3C + 5
yields the exact factorization


5
1
2
2
w̃2 − 2C −
≥ 0,
(21)
4(C − 2C w̃2 ) − 4(w̃0 + w̃2 w̃0 ) ≥ 4 w̃2 −
6
6

since both factors are nonpositive on [0, 16 ]. Thus w̃22 + w̃02 + w̃2 w̃0 ≤ (C − w̃2 )2 .
 Case 2 (w̃2 ∈ [ 16 , 13 ]): Since w̃1 ≥ w̃2 , we have w̃0 = 1 − w̃1 − w̃2 ≤ 1 − 2w̃2 , so w̃22 + w̃02 + w̃2 w̃0 ≤
3w̃22 − 3w̃2 + 1. Using 9C 2 = 3C + 5 again yields


9 (C − w̃2 )2 − (3w̃22 − 3w̃2 + 1) = (6w̃2 − 1)(4 − 3C − 3w̃2 ) ≥ 0,
(22)

because 6w̃2 − 1 ≥ 0 and 4 − 3C − 3w̃2 ≥ 3 − 3C > 0 (since C < 1).
√

In both cases w̃2 + ∥c2 − 2⃗h∥2 ≤ C < 12 + 43 , completing the proof.
Proof of Theorem 2. Part (i): All-round LICC ceiling. Given any finite-round LICC channel
E, appending final local computational-basis measurements (which are incoherent), fine-graining
P
†
each local incoherent instrument Φr (·) = ℓ Kr,ℓ (·)Kr,ℓ
into individual single-Kraus branches
(r, ℓ), and replacing any partial trace over an incoherent ancilla by measuring that ancilla in its
incoherent basis can only increase the optimal discrimination probability. It therefore suffices
to prove by induction on the round depth R ≥ 0 that for every ensemble E ∈ F (on arbitrary
finite-dimensional HA ⊗ HB√
) and every single-Kraus R-round LICC discrimination protocol P,
1
Psucc (P; E) ≤ CLICC := 2 + 43 .
For R = 0 (no measurements), guessing a fixed label achieves 13 < CLICC . Assume the
bound holds for all (R − 1)-round LICC protocols on all ensembles in F, and consider a singleKraus R-round LICC protocol P on E ∈ F with states (11). By party symmetry, assume
Alice acts in Round 1, possibly attaching an incoherent ancilla |0⟩A′ (which replaces {|u0 ⟩, |u1 ⟩}
by {|u0 , 0⟩, |u1 , 0⟩}, preserving membership in F), applying an incoherent instrument {Kr }m
r=1
P
( r Kr† Kr = I), and broadcasting r to Bob. For each r, because Kr is column-monomial, there
exist scalars ar , br ∈ C and incoherent basis vectors |xr ⟩, |yr ⟩ such that Kr |u0 ⟩ = ar |xr ⟩ and
Kr |u1 ⟩ = br |yr ⟩. Let PSA denote the orthogonal projector onto SA := span{|u0 ⟩, |u1 ⟩}. Partition
the outcome indices {1, . . . , m} into two disjoint sets:
7


 Type I (xr ̸= yr , orthogonal outputs): Since ⟨xr |yr ⟩ = 0, the compression of Kr† Kr to SA
is diagonal: PSA Kr† Kr PSA = |ar |2 |u0 ⟩⟨u0 | + |br |2 |u1 ⟩⟨u1 |. Consequently, the probability of
outcome r given state k is wr := ∥Kr |αk ⟩∥2 = p|ar |2 + (1 − p)|br |2 , completely independent
of k. Whenever wr > 0, the posterior prior remains uniform ( 13 , 13 , 31 ), and the normalized
post-measurement states on Alice are

p
Kr |αk ⟩ √
= pr |xr ⟩ + 1 − pr eiφr ω σA k |yr ⟩
√
wr

(23)

(up to an irrelevant global phase on |xr ⟩), where pr := p|ar |2 /wr ∈ [0, 1] and eiφr absorbs the
phase of br /ar (if ar = 0, pr = 0 and the state is |yr ⟩ independent of k). Thus the conditional
ensemble after outcome r lies in F (note that if a basis swap relabels xr , yr , the sign σA may
flip to −σA , which still lies in F). By the induction hypothesis, the remaining (R − 1)-round
LICC protocol achieves at most CLICC , so Type I outcome r contributes at most wr CLICC .
 Type II (xr = yr , rank-at-most-one
P2restriction):2 Here Kr |SA = |xr ⟩⟨ψr | with |ψr ⟩ := ar |u0 ⟩ +
br |u1 ⟩ ∈ SA . Whenever Wr := k=0 |⟨ψr |αk ⟩| > 0, Alice holds the fixed basis state |xr ⟩
independent of k, so any subsequent adaptive protocol induces an ordinary single-party POVM
on Bob’s conditional ensemble {w̃k|r , |βk ⟩⟨βk |}2k=0 , where w̃k|r := |⟨ψr |αk ⟩|2 /Wr . By Lemma 2,
P 2
(w̃0|r , w̃1|r , w̃2|r ) satisfies k w̃k|r
≤ 21 , so Lemma 3 bounds the conditional success probability
on outcome r by g(w̃·|r ; q) ≤ CLICC . Therefore, Type II outcome r contributes at most
Wr
3 CLICC (trivially true when Wr = 0).

Summing the total probabilities of Type I and Type II outcomes yields
X
r∈I

wr +

2 m
2
m
X

1 XX
1X
2
=
∥Kr |αk ⟩∥ =
⟨αk |
Kr† Kr |αk ⟩ = 1,
3
3
3

X Wr
r∈II

k=0 r=1

k=0

(24)

r=1

P
P
and hence Psucc (P; E) ≤ ( r∈I wr + r∈II W3r )CLICC = CLICC . By (10), Psucc (·; T2 ) is diamondnorm continuous, so (4) extends to all E ∈ LICC.
Tightness is attained in LICC3 on any CdA ⊗ CdB (dA , dB ≥ 2). Let P2A := |0⟩⟨0|A + |1⟩⟨1|A
B
and
the CPTP rank-one incoherent instrument
q P2 := |0⟩⟨0|B + |1⟩⟨1|B . In Turn 1, Alice performs
P
d
−1
A 2
A
{ 23 |0⟩⟨ϕ⊥
K † K = P2A + (IdA − P2A ) = IdA ) and sends
j |P2 }j=0 ∪ {|0⟩⟨i|}i=2 (which satisfies
j ∈ {0, 1, 2, ⊥A } to Bob (assigning all i ≥ 2 outcomes to the abort label ⊥A ). In Turn 2,
B −1
if j =⊥A , Bob resets incoherently to |0⟩B via {|0⟩⟨r|}dr=0
and halts; if j ∈ {0, 1, 2}, state
k = j is eliminated, and Bob performs the optimal rank-one incoherent Helstrom measurement
B −1
{|bk1 ⟩⟨hj,1 |P2B , |bk2 ⟩⟨hj,2 |P2B } ∪ {|0⟩⟨r|}dr=2
(exact sum IdB ) between the two remaining states
{k1 , k2 } = {0, 1, 2} \ {j} (overlap |⟨ϕk1 |ϕk2 ⟩| = 12 ), sending k̂ ∈ {k1 , k2 , ⊥B } to Alice. In Turn 3,
Alice applies the incoherent basis permutation (I2 or X on
q span{|0⟩, |1⟩}A , identity on i ≥ 2)
√

mapping |0⟩A 7→ |ak̂ ⟩ (or identity on ⊥B ), achieving 12 (1 + 1 − 14 ) = 21 + 43 .
Part (ii): Explicit four-turn witness Λtrine ∈ LOCC4 ∩ SI. For any parameter c ∈ [0, 1],
define the one-parameter family of symmetric weak coherent trine Kraus operators on C2 by
r 

p
2
⊥
Mj (c) :=
c|ϕj ⟩⟨ϕj | + 1 − c2 |ϕ⊥
⟩⟨ϕ
|
,
j ∈ {0, 1, 2},
(25)
j
j
3
P
P
P
3
⊥
which satisfy 2j=0 Mj (c)† Mj (c) = I2 because 2j=0 |ϕj ⟩⟨ϕj | = 2j=0 |ϕ⊥
j ⟩⟨ϕj | = 2 I2 . Our rational√
coefficient witness sets c = √110 (so 1 − c2 = √310 ), giving


1
Mj := Mj √110 = √
3I2 − 2|ϕj ⟩⟨ϕj | .
15

(26)

For general dA , dB ≥ 2, define the four-turn (three-message) LOCC4 protocol Λtrine (c) (with
Λtrine := Λtrine ( √110 )) directly with CPTP complement completions requiring no extra turns:
8


1. Turn 1 (Alice): Alice performs the CPTP instrument {M0 (c)P2A , M1 (c)P2A , M2 (c)P2A } ∪
A −1
{|0⟩⟨i|}di=2
(exact sum P2A +(IdA −P2A ) = IdA ) and sends j ∈ {0, 1, 2, ⊥A } to Bob (assigning
all i ≥ 2 to the abort flag ⊥A ).
B −1
2. Turn 2 (Bob): If j =⊥A , Bob resets to |0⟩B via {|0⟩⟨r|}dr=0
and the protocol terminates in
|0, 0⟩ (2 turns). If j ∈ {0, 1, 2}, Bob applies the CPTP instrument {|0⟩⟨ψj+ |P2B , |0⟩⟨ψj− |P2B } ∪
B −1
{|0⟩⟨r|}dr=2
(exact sum IdB ), where |ψj± ⟩ := √12 (|0⟩ ± iω j |1⟩), and sends b ∈ {+, −, ⊥B } to
Alice.
A −1
3. Turn 3 (Alice): If b =⊥B , Alice resets via {|0⟩⟨i|}di=0
and terminates in |0, 0⟩ (3 turns).
If b ∈ {+, −}, let k1 (j, +) := j + 1 mod 3 and k1 (j, −) := j + 2 mod 3, and define the
unnormalized conditional states

(j,b)

r0

1
:= |⟨ψjb |ϕj ⟩|2 Mj (c)|ϕj ⟩⟨ϕj |Mj (c)† ,
3
(j,b)

together with D(j,b) := r0


(j,b)

− r1

(j,b)

r1

1
:= |⟨ψjb |ϕk1 ⟩|2 Mj (c)|ϕk1 ⟩⟨ϕk1 |Mj (c)† ,
3

. Alice performs the CPTP Helstrom instrument


dA −1
|aj ⟩⟨ηj,b,+ |P2A , |ak1 ⟩⟨ηj,b,− |P2A ∪ |0⟩⟨i| i=2

onto the positive and negative eigenvectors of D(j,b) (exact sum IdA ; the i ≥ 2 operators have
zero probability on the reachable support P2A ), obtaining guess k̂ = j on + and k̂ = k1 (j, b)
on −, and sends k̂ to Bob.
4. Turn 4 (Bob): Bob applies the incoherent basis permutation (I2 or X on span{|0⟩, |1⟩}B ,
identity on r ≥ 2) mapping |0⟩B to |bk̂ ⟩.
Every resulting non-zero Kraus operator of Λtrine (c) is a tensor product of two rank-one operators
mapping onto computational basis vectors (on the 2 × 2 subspace, the 12 active Kraus operators
are


Kj,b,± = |ak̂ ⟩⟨ηj,b,± |Mj (c) ⊗ |bk̂ ⟩⟨ψjb | ,
(27)
while the abort branches yield |0⟩⟨i|⊗|0⟩⟨r| and (|0⟩⟨i′ |Mj (c))⊗|0⟩⟨r|). By Lemma 1(ii), Λtrine (c) ∈
LOCC4 ∩ SI for every c ∈ [0, 1] and all dA , dB ≥ 2.
By Z3 covariance (Zω = diag(1, ω) permutes |ϕk ⟩ cyclically) and complex-conjugation symmetry
(b = + versus b = −), all six active branches
(j, b) contribute identically to Psucc (Λtrine (c); T2 ).
√
2
Writing x = c ∈ [0, 1] and R = 2 + 3, direct calculation on branch (j = 0, b = +) gives
|⟨ψ0+ |ϕ0 ⟩|2 = 12 , |⟨ψ0+ |ϕ1 ⟩|2 = R4 , Tr(M0 (c)|ϕ0 ⟩⟨ϕ0 |M0 (c)† ) = 23 x, and Tr(M0 (c)|ϕ1 ⟩⟨ϕ1 |M0 (c)† ) =
3−2x
6 , yielding the exact family curve
Psucc (Λtrine (c); T2 ) =

8x + R(3 − 2x) +

q

2
8x − R(3 − 2x) + 96Rx(1 − x)
24
q

,

(28)

√

which strictly exceeds CLICC on the open window 0 < c < 3(2−4 3) ≈ 0.448288, and drops at the
√ √
√
trivial weak measurement c = √12 (x = 12 ) to 4+ 3+ 1215+6 3 ≈ 0.897594 < CLICC .
√
(0,+) (0,+)
1
Specializing to c = √110 (x = 10
), all matrix entries of r0 , r1 , D(0,+) lie in Q( 3, i), with
1
7
Tr(M0 |ϕ0 ⟩⟨ϕ0 |M0† ) = 15
, Tr(M0 |ϕ1 ⟩⟨ϕ1 |M0† ) = 15
, and

√
√
3
2+ 3
(0,+)
,
det D
=−
< 0,
180 √
2400
399 + 222 3
(Tr D(0,+) )2 − 4 det D(0,+) =
.
32400
16 + 7
(0,+)
(0,+)
Tr(r0
+ r1 ) =

9

(29)
(30)


Figure 1: Minimal-dimension 2×2 separation on the equatorial double-trine ensemble T2 . (a) Exact
success probability (28) of the family
Λtrine (c) ∈ LOCC4 ∩ SI across c ∈ [0, 1], strictly exceeding
√
3
1
the all-round LICC ceiling 2 + 4 across 0 < c < 0.448288 and attaining gap ∆trine ≈ 0.002249
√
(121 > 12) at c = 1/ 10. (b) Auxiliary third-state
upper-bound
majorant (20) from Lemma 3
√
√
1+ 21
3
1
across w2 ∈ [0, 1/3], attaining its peak C = 6 < 2 + 4 (1681 < 1728) at w2 = 1/6.
Because det D(0,+) < 0, the two
eigenvalues of D(0,+) have opposite signs, so ∥D(0,+) ∥1 =
√
√
p
3
(Tr D(0,+) )2 − 4 det D(0,+) = 399+222
. Summing the six identical branches gives
180
p
√
√
(0,+)
(0,+)
16 + 7 3 + 399 + 222 3
Tr(r0
+ r1 ) + ∥D(0,+) ∥1
=
.
(31)
Psucc (Λtrine ; T2 ) = 6 ·
2
60
√
√
p
√
√
3
Comparing against 12 + 43 = 30+15
reduces
to
399 + 222 3 > 14 + 8 3. Squaring both
√ 60
√
√
positive sides gives 399 + 222 3 > 388 + 224 3 ⇐⇒ 11 > 2 3 ⇐⇒ 121 > 12.
Part (iii): Quantitative diamond-norm gap. By (10), for every E ∈ LICC,
p
√
√
399 + 222 3 − (14 + 8 3)
.
(32)
∥Λtrine − E∥⋄ ≥ 2∆trine =
30
√
Using the exact rational bracket 1.7320508 < 3 < 1.7320509 (since 173205082 < 3 · 1014 <
2
173205092 ), direct integer arithmetic verifies 399 + 222(1.7320508) > 3152
223 + 8(1.7320509) ,
1
certifying 2∆trine > 223
.

4

Proof of Theorem 3: Zero-Error OPB Separation and LQICC
Martingale-Potential Bound

We now turn to the six-state orthonormal product basis {|ψk ⟩}6k=1 of S2×3 ⊆ CdA ⊗ CdB (dA ≥
2, dB ≥ 3) defined in (7).

4.1

Explicit LOCC3 ∩ SI implementation (Part (i))

Direct computation verifies that {|ψk ⟩}6k=1 is an orthonormal basis of S2×3 = span{|0⟩, |1⟩}A ⊗
span{|0⟩, |1⟩, |2⟩}B : states {1, 2} are orthogonal to {3, 4, 5, 6} because |e0 ⟩ ⊥ V := span{|e1 ⟩, |e2 ⟩};
|ψ1 ⟩ ⊥ |ψ2 ⟩ because |0⟩ ⊥ |1⟩; {3, 4} ⊥ {5, 6} because |+⟩ ⊥ |−⟩; |ψ3 ⟩ ⊥ |ψ4 ⟩ because |e1 ⟩ ⊥ |e2 ⟩;
and |ψ5 ⟩ ⊥ |ψ6 ⟩ because |f+ ⟩ ⊥ |f− ⟩.
The channel Λ2×3 is implemented in three turns (two classical messages) with exact CPTP
instruments on CdA ⊗ CdB :
10


1. Turn 1 (Bob): Bob applies the CPTP instrument
{|0⟩⟨e0 |, ΠV := |e1 ⟩⟨e1 | + |e2 ⟩⟨e2 |} ∪
PdB −1
dB −1
{|0⟩⟨j|}j=3 (exact sum |e0 ⟩⟨e0 | + ΠV + j=3 |j⟩⟨j| = IdB ) and sends the branch label
A −1
r ∈ {0, V, ⊥} to Alice. (On r =⊥, Alice resets via {|0⟩⟨i|}di=0
in Turn 2 and halts in |0, 0⟩.)
A −1
2. Turn 2 (Alice): If r = 0, Alice performs {|0⟩⟨0|, |1⟩⟨1|} ∪ {|0⟩⟨i|}di=2
(exact sum IdA )
and halts, directly producing |0, 0⟩ on |ψ1 ⟩ and |1, 0⟩ on |ψ2 ⟩. If r = V , Alice performs
A −1
{|0⟩⟨+|, |1⟩⟨−|} ∪ {|0⟩⟨i|}di=2
(exact sum IdA ) and sends a ∈ {0, 1, ⊥} to Bob.

3. Turn 3 (Bob, only when r = V ): If a = 0, Bob measures the CPTP instrument


dB −1
|1⟩⟨e1 |, |2⟩⟨e2 |, |0⟩⟨e0 | ∪ |0⟩⟨j| j=3
(exact sum ΠV + (IdB − ΠV ) = IdB , producing |0, 1⟩ on |ψ3 ⟩ and |0, 2⟩ on |ψ4 ⟩, with zero
B −1
probability on V ⊥ ); if a = 1, Bob measures {|1⟩⟨f+ |, |2⟩⟨f− |, |0⟩⟨e0 |} ∪ {|0⟩⟨j|}dj=3
(exact
B −1
sum IdB , producing |1, 1⟩ on |ψ5 ⟩ and |1, 2⟩ on |ψ6 ⟩); if a =⊥, Bob resets via {|0⟩⟨j|}dj=0
.

Every non-zero cumulative product Kraus operator is rank-one onto a computational basis vector
on both Alice and Bob (hence incoherent on both sides by Lemma 1(ii)), so Λ2×3 ∈ LOCC3 ∩ SI ⊆
LOCC3 ∩ SQI and Psucc (Λ2×3 ; {ψk }) = 1.

4.2

Exact algebraic violation lemmas

For any density operator GA ∈ D(C2 ) and GB ∈ D(C3 ), define the quadratic orthogonality
violations
VA (GA ) := |⟨0|GA |1⟩|2 + |⟨+|GA |−⟩|2 ,
2

(33)
2

2

2

VB (GB ) := |⟨e0 |GB |e1 ⟩| + |⟨e0 |GB |e2 ⟩| + |⟨e1 |GB |e2 ⟩| + |⟨f+ |GB |f− ⟩| .

(34)

Define the traceless Hermitian potential matrix on C3 by


0

3
1
1
D0 := |e0 ⟩⟨e0 | − ΠV = |e0 ⟩⟨e0 | − I3 =  12
2
2
2
1
2

1
2

0
1
2

1
2
1
,
2



(35)

0

which satisfies Tr(D0 ) = 0, Tr(D02 ) = 32 , and Tr(GB D0 ) = 32 ⟨e0 |GB |e0 ⟩ − 12 ∈ [− 12 , 1] for all
GB ∈ D(C3 ).
Lemma 4 (Spectral and orthogonality-violation inequalities).
(i) For every density matrix GA ∈ D(C2 ) with XA := GA − 21 I2 , we have ∥XA ∥op = √12 ∥XA ∥F
and
1
(36)
VA (GA ) ≥ ∥XA ∥2F .
2
q
(ii) For every traceless Hermitian 3 × 3 matrix XB , we have ∥XB ∥op ≤ 23 ∥XB ∥F .
(iii) For every incoherent (column-monomial) operator B : C3 → H′ of rank at least 2, letting
GB := B † B/ Tr(B † B) and XB := GB − 13 I3 , we have
1
VB (GB ) ≥ ∥XB ∥2F .
5

(37)

(iv) For every rank-one density matrix GB = |ξ⟩⟨ξ| ∈ D(C3 ) with θ := |⟨e0 |ξ⟩|2 ∈ [0, 1],
1
VB (|ξ⟩⟨ξ|) ≥ (1 − θ)(1 + 3θ).
4
11

(38)


Proof. (i) Writing GA = 12 (I2 + xσX + yσY + zσZ ), we have ∥XA ∥2F = 12 (x2 + y 2 + z 2 ) and
p
∥XA ∥op = 12 x2 + y 2 + z 2 = √12 ∥XA ∥F . Direct evaluation yields |⟨0|GA |1⟩|2 = 14 (x2 + y 2 ) and
|⟨+|GA |−⟩|2 = 14 (z 2 + y 2 ), so VA (GA ) = 41 (x2 + 2y 2 + z 2 ) ≥ 41 (x2 + y 2 + z 2 ) = 12 ∥XA ∥2F .
(ii) If the eigenvalues of XB are λ1 , λ2 , −λ1 − λ2 with |λ1 | = ∥XB ∥op , then ∥XB ∥2F = λ21 + λ22 +
(λ1 + λ2 )2 = 32 λ21 + 2(λ2 + 21 λ1 )2 ≥ 32 ∥XB ∥2op .
(iii) Decompose XB = uD0 + Y orthogonally in the Hilbert-Schmidt inner product, where
u := 23 Tr(XB D0 ) ∈ R and Tr(Y D0 ) = 0, so ∥XB ∥2F = 32 u2 + ∥Y ∥2F . In the orthonormal basis
{|e0 ⟩, |e1 ⟩, |e2 ⟩}, the matrix of Y has ⟨e0 |Y |e0 ⟩ = 0 (since Tr(Y ) = Tr(Y D0 ) = 0), hence diagonal
entries (0, b, −b) and off-diagonal entries z1 = ⟨e0 |Y |e1 ⟩, z2 = ⟨e0 |Y |e2 ⟩, z3 = ⟨e1 |Y |e2 ⟩. Because
D0 is diagonal in {|e0 ⟩, |e1 ⟩, |e2 ⟩} with equal eigenvalues − 21 on |e1 ⟩, |e2 ⟩, we have ⟨ei |XB |ej ⟩ =
⟨ei |Y |ej ⟩ for i ̸= j and ⟨f+ |XB |f− ⟩ = ⟨f+ |Y |f− ⟩ = b − i Im(z3 ). Thus
VB (GB ) = |z1 |2 + |z2 |2 + |z3 |2 + b2 + (Im z3 )2 ≥

 1
1 2
2b + 2(|z1 |2 + |z2 |2 + |z3 |2 ) = ∥Y ∥2F . (39)
2
2

Because B : C3 → H′ is column-monomial of rank at least 2, at least one computational coordinate
m ∈ {0, 1, 2} either has zero column or maps to a different output basis vector than the other
two coordinates i, j; in either case (B † B)im = (B † B)jm = 0, hence (XB )im = (XB )jm = 0
(and by Hermiticity (XB )mi = (XB )mj = 0). From (35), every off-diagonal entry of D0 in the
computational basis is + 12 , so Yim = Ymi = Yjm = Ymj = − u2 . Therefore ∥Y ∥2F ≥ 4( u2 )2 = u2 ,
which gives ∥XB ∥2F = 32 u2 + ∥Y ∥2F ≤ 25 ∥Y ∥2F , and hence VB (GB ) ≥ 12 ∥Y ∥2F ≥ 51 ∥XB ∥2F .
(iv) Write a := ⟨e1 |ξ⟩ ∈ C, b := ⟨e2 |ξ⟩ ∈ C, x := |a|2 ≥ 0, and y := |b|2 ≥ 0, so x + y = 1 − θ.
Then |⟨e0 |GB |e1 ⟩|2 + |⟨e0 |GB |e2 ⟩|2 = θ(x + y) = θ(1 − θ). By the reverse triangle inequality,
|a2 − b2 | ≥ |a|2 − |b|2 = |x − y| (valid for all a, b ∈ C, including a = 0 or b = 0), and therefore
1
1
1
1
|⟨e1 |GB |e2 ⟩|2 + |⟨f+ |GB |f− ⟩|2 = xy + |a2 − b2 |2 ≥ xy + (x − y)2 = (x + y)2 = (1 − θ)2 . (40)
4
4
4
4
Adding the two pieces gives VB (|ξ⟩⟨ξ|) ≥ θ(1 − θ) + 14 (1 − θ)2 = 14 (1 − θ)(1 + 3θ).

4.3

First-exit martingale-potential cut proof of Parts (ii) and (iii)

Proof of Theorem 3 (Parts (ii) and (iii)). Let P be any finite-round LQICC protocol on CdA ⊗
CdB (with arbitrary finite-dimensional local quantum ancillas on Alice and local incoherent ancillas
on Bob) that outputs a guess k̂ ∈ {1, . . . , 6} at each leaf, and let ε := 1 − Psucc (P; {ψk }) be its
average error probability. As in Theorem 2, fine-graining each local instrument into individual
single-Kraus branches (r, ℓ) and replacing any partial trace over an ancilla by measuring that
ancilla in an orthonormal basis (the incoherent basis on Bob) yields a single-Kraus LQICC tree
whose average error probability is at most ε; we therefore assume without loss of generality that
every edge of the tree carries a single local Kraus operator. At every node v of the protocol tree,
(v)
(v)
let Av : C2 → HA and Bv : C3 → HB be the cumulative local operators from the root to node v
restricted to span{|0⟩, |1⟩}A and span{|0⟩, |1⟩, |2⟩}B . By Lemma 1(i), Bv is incoherent (columnmonomial) at every node v of the tree. Set HvA := A†v Av ∈ B(C2 )+ , HvB := Bv† Bv ∈ B(C3 )+ , and
define the trace weight, normalized operators (when w(v) > 0), subtree error, and martingale
potential:
1
HvA
Tr(HvA ) Tr(HvB ),
GA
:=
,
v
6
Tr(HvA )
6
1X
E(v) :=
Pr(reach v and guess k̂ ̸= k | ψk ),
6
w(v) :=

GB
v :=

HvB
,
Tr(HvB )

(41)
(42)

k=1

Ψ(v) :=

1
Tr(HvA ) Tr(HvB D0 ) = w(v) Tr(GB
v D0 ).
6

12

(43)


P6
Because
=
k=1 |ψk ⟩⟨ψk | = I6 on S2×3 , we have w(root) = 1, E(root) = ε, and
P Ψ(root)
1
A
Moreover, at every internal node u with children {vr }, either r Hvr = HuA
6 Tr(I2 ) Tr(D0 ) = 0. P
B
B
(with Hvr = Hu ) or r HvBr = HuB (with HvAr = HuA ),P
so w, E, and Ψ arePall exact additive tree
weights
(martingales
upon
dividing
by
w):
w(u)
=
r w(vr ), E(u) =
r E(vr ), and Ψ(u) =
P
r Ψ(vr ).
Pairwise Helstrom error bound. For any node v with w(v) > 0 and any distinct pair i =
̸ j, let
(v)
(v) 2
(v) 2
(v) (v)
|ψ̃k ⟩ := (Av ⊗ Bv )|ψk ⟩, a := ∥ψ̃i ∥ , b := ∥ψ̃j ∥ , and y := |⟨ψ̃i |ψ̃j ⟩|. We claim

1
2
B
2
Pr(v, k̂ ̸= i | ψi ) + Pr(v, k̂ ̸= j | ψj ) ≥ w(v) |⟨αi |GA
v |αj ⟩| |⟨βi |Gv |βj ⟩| .
6
(v)

(44)

(v)

If a + b = 0, then |ψ̃i ⟩ = |ψ̃j ⟩ = 0, so y = 0 and both sides of (44) vanish (0 ≥ 0). If a + b > 0,
then by Helstrom’s two-state bound [7] (applied to the binary discrimination procedure obtained by
restricting the protocol’s six-outcome decision rule on {i, j}), any subsequent global measurement
incurs combined error on states i, j at least
p
a + b − (a + b)2 − 4y 2
2y 2
y2
y2
p
=
≥
,
(45)
≥
2
a+b
6w(v)
a + b + (a + b)2 − 4y 2
P
(v)
B
using 0 < a + b ≤ 6k=1 ∥ψ̃k ∥2 = 6w(v). Since HvA ⊗ HvB = 6w(v)(GA
v ⊗ Gv ), dividing by 6
cancels the factor 36/36 = 1 and establishes (44).
3θ0 −1
First-exit stopping cut. Fix rational thresholds δA = δB = 16 , θ0 = 19
= 37
20 (so r0 :=
2
40 ),
1
B − 1I ∥ < δ .
and α = 9250. Call a node v active if w(v) > 0, ∥GA
−
I
∥
<
δ
,
and
∥G
2
3
F
A
F
B
v
v
2
3
Define the first-exit stopping cut

C∗ := v : w(v) > 0, every strict ancestor of v is active, and v is non-active or terminal . (46)
1
1
B
Since the root is active (GA
root = 2 I2 , Groot = 3 I3 , w(root) = 1), every positive-weight root-to-leaf
path contains either a unique first non-active node (and no strict descendant of it can enter C∗ , as
it possesses a non-active strict ancestor) or consists solely of active nodes ending at a terminal
active leaf in C∗ . Thus C∗ is a finite disjoint antichain meeting every positive-weight branch exactly
once. Partition C∗ = T∗ ∪ L∗act into its non-active nodes T∗ and its active terminal leaves L∗act . By
finite induction on the subtree above
P C∗ (discarding
Pzero-weight branches,
Pwhere w = E = Ψ = 0),
additivity of w, E, and Ψ gives v∈C∗ w(v) = 1, v∈C∗ E(v) = ε, and v∈C∗ Ψ(v) = 0.
We verify the uniform cut inequality

αE(v) + Ψ(v) ≥

37
w(v)
40

∀v ∈ C∗

(47)

across all four exhaustive cases. Because every node v ∈ T∗ has an active parent u and each
step of an LQICC protocol updates either Av or Bv (never both simultaneously), v √
inherits the
active inequality
on
the
non-acting
party.
Using
the
exact
rational
brackets
1.414
<
2 < 1.415,
p
p
1.224 < 3/2 < 1.225, and 0.816 < 2/3 < 0.817:
Case 1. Active leaf v ∈ L∗act . The leaf outputs one guess k̂, q
succeeding with conditional probability
δA
1
1
B
√
at most ⟨αk̂ |GA
v |αk̂ ⟩⟨βk̂ |Gv |βk̂ ⟩ ≤ ( 2 + 2 )( 3 +

2
3 δB ) by Lemma 4(i,ii). Meanwhile,

1
|Ψ(v)| = w(v)| Tr((GB
v − 3 I3 )D0 )| ≤ ∥D0 ∥F δB w(v) =

q

3
2 δB w(v). Rational arithmetic
gives E(v) ≥ 0.709 w(v) and αE(v) + Ψ(v) > 6550 w(v) > 37
40 w(v).
1
1
B
Case 2. Alice-stopped node v ∈ T∗ (∥GA
< δB ). Apply (44) to the
v − 2 I2 ∥F ≥ δA , ∥Gv − 3 I3 ∥F q
1
B
two disjoint pairs (1, 2) and (3, 5). Since |⟨e0 |Gv |e0 ⟩| ≥ 3 − 23 δB and |⟨e1 |GB
v |f+ ⟩| ≥
q
1
√
− 23 δB =: mB > 0 (using ⟨e1 |f+ ⟩ = √12 ), summing (44) over (1, 2) and (3, 5) and
3 2

13


1 2 2
applying Lemma 4(i) yields E(v) ≥ w(v)m2B VA (GA
v ) ≥ 2 mB δA w(v). Together with
q
Ψ(v) ≥ − 32 δB w(v), the stated rational brackets certify αE(v) + Ψ(v) > 37
40 w(v) with
wide margin (these brackets are satisfied for any α ≥ 8228, while exact real arithmetic
requires α ≥ 8192).
1
B 1
Case 3. Bob-stopped rank-≥ 2 node v ∈ T∗ (∥GA
v − 2 I2 ∥F < δA , ∥Gv − 3 I3 ∥F ≥ δB , rank(Bv ) ≥ 2).
Apply (44) to the four pairs (1, 3), (2, 4), (3, 4), (5, 6). Each state k ∈ {1, . . . , 6} appears
in at most two of these pairs, so summing (44) gives 2E(v) ≥ w(v)mA VB (GB
v ), where

δA 2
1
1 1
2 = 1 lower-bounds all four Alice factors |⟨0|GA |+⟩|2 ,
√
mA := 2√
=
(
−
δ
)
−
A
v
2 2
18
2
2
1
1 2
2
A
2
A
2
|⟨1|GA
v |+⟩| , |⟨+|Gv |+⟩| , and |⟨−|Gv |−⟩| . By Lemma 4(iii), E(v) ≥ 2 mA · 5 δB w(v) =
1
1
B
6480 w(v). Since Ψ(v) ≥ − 2 w(v) for every density operator Gv , we obtain αE(v)+Ψ(v) ≥
9250
1
601
37
( 6480 − 2 )w(v) = 648 w(v) > 40 w(v) (since 601 · 40 = 24040 > 23976 = 37 · 648).
1
B
2
Case 4. Bob-stopped rank-one node v ∈ T∗ (∥GA
v − 2 I2 ∥F < δA , Gv = |ξ⟩⟨ξ|). Let θ := |⟨e0 |ξ⟩| ∈
3θ−1
[0, 1], so Ψ(v) = 2 w(v).
19
 If θ ≥ θ0 = 20
, then Ψ(v) ≥ 37
40 w(v) and E(v) ≥ 0, so (47) holds immediately.
19
 If θ < 20
, then because θ 7→ (1−θ)(1+3θ) is concave on [0, θ0 ] and (1−θ0 )(1+3θ0 ) =
77
77
77
<
1,
Lemma 4(iv) gives VB (|ξ⟩⟨ξ|) ≥ 1600
, hence E(v) ≥ 12 mA · 1600
w(v) =
400
77
1
9250·77
1
w(v).
With
Ψ(v)
≥
−
w(v),
we
get
αE(v)
+
Ψ(v)
≥
(
−
)w(v)
=
57600
2
57600
2
37
13669
1152 w(v) > 11.8 w(v) > 40 w(v).

Summing (47) over the finite disjoint first-exit cut C∗ yields
9250 ε = α

X
v∈C∗

E(v) +

X

Ψ(v) ≥

v∈C∗

|

{z

=0

}

37 X
37
37
1
w(v) =
=⇒ ε ≥
=
= c0 .
40
40
40 · 9250
10000
v∈C∗
| {z }

(48)

=1

1
By (10), the ceiling Psucc (E; {ψk }) ≤ 1 − c0 = 1 − 10000
extends by continuity to every E ∈ LQICC,
yielding
1
.
inf ∥Λ2×3 − E∥⋄ ≥ 2c0 =
5000
E∈LQICC

Thus Λ2×3 ∈ (LOCC3 ∩ SI) \ LQICC. Since LQICC ⊆ LOCC ∩ SQI and Λ2×3 ∈ LOCC3 ∩ SI ⊆
LOCC ∩ SQI, it follows that LQICC ⊊ LOCC ∩ SQI and LQICC ⊊ LOCC ∩ SQI. Swapping
A ↔ B yields the same zero-error separation (LOCC3 ∩ SI) \ LICC =
̸ ∅ whenever min(dA , dB ) ≥ 2
and max(dA , dB ) ≥ 3.

5

Proof of Theorems 1 and 4

loss of generality
Proof of Theorem 1. Suppose first that min(dA , dB ) = 1, and assume without P
dA = 1. Every operator on C1 is a scalar, so any SI Kraus decomposition Λ(ρ)
=
ℓ (cℓ ⊗ Bℓ )ρ(cℓ ⊗
P
Bℓ )† simplifies to the single-party incoherent Kraus decomposition Λ(ρ) = ℓ (cℓ Bℓ )ρ(cℓ Bℓ )† on HB ,
which lies in IO(HB ) = LICC1 = LICC. Thus LOCC ∩ SI = LICC = IO(HB ). To see that IO(HB )
is closed in the diamond norm, observe that the Hilbert-Schmidt unit sphere of column-monomial
operators on HB is a finite union of closed linear subspaces intersected with the unit sphere (one per
column-support assignment m 7→ n(m)), hence compact. Its image under K 7→ |vec(K)⟩⟨vec(K)| is
a compact set of rank-one Choi matrices; by Carathéodory’s theorem in finite dimensions, its convex
hull is compact, and rescaling by trace dB and intersecting with the closed affine trace-preservation
constraint Trout (J) = IdB shows that the set of Choi matrices of IO(HB ) is compact, hence diamondnorm closed. Therefore LICC = IO(HB ) = IO(HB ) = LOCC∩SI. (By the identical scalar collapse

14


Figure 2: (a) Schematic diagram of the separated finite-round classes from Streltsov, Rana, Bera,
and Lewenstein [9], illustrating (LOCC ∩ SI) \ LICC =
̸ ∅ in every nontrivial bipartite dimension
dA , dB ≥ 2, witnessed by Λtrine on 2 × 2 and zero-error Λ2×3 on 2 × 3 (which also witnesses
(LOCC3 ∩ SI) \ LQICC ̸= ∅ for all dA ≥ 2, dB ≥ 3). (b) Martingale-potential trade-off for rank-one
Bob nodes in Theorem 3: every node either has positive potential Ψ(v)/w(v) ≥ 37/40 (green
region, θ ≥ 19/20) or incurs strict orthogonality violation VB ≥ 41 (1 − θ)(1 + 3θ) ≥ 77/1600 (red
region).
and compactness of IO and all CPTP maps, LOCC∩SQI = LQICC1 = LQICC = LQICC whenever
min(dA , dB ) = 1.)
Conversely, if dA , dB ≥ 2, Theorem 2 constructs Λtrine ∈ (LOCC4 ∩ SI) \ LICC. Since
LICC ⊆ LOCC ∩ SI, this immediately gives LICC ⊊ LOCC ∩ SI, LICC ⊊ LOCC ∩ SI, and both
LOCC ∩ SI ̸= LICC and LOCC ∩ SI ̸= LICC.
Proof of Theorem 4. Let {|αk ⟩ ⊗ |βk ⟩}4k=1 be any orthonormal product basis of C2 ⊗ C2 . Define
the (not necessarily disjoint) orthogonality edge sets on {1, 2, 3, 4} by EA := {{j, k} : ⟨αj |αk ⟩ = 0}
and EB := {{j, k} : ⟨βj |βk ⟩ = 0}. For every unordered pair {j, k}, orthogonality of |αj ⟩|βj ⟩ and
|αk ⟩|βk ⟩ forces {j, k} ∈ EA ∪ EB , so |EA | + |EB | ≥ |EA ∪ EB | = 6. Without loss of generality
(swapping A ↔ B if needed), assume |EA | ≥ 3. Then the sum of vertex degrees in the graph
GA = ({1, 2, 3, 4}, EA ) is 2|EA | ≥ 6 > 4, so some vertex (relabel as 1) has degree at least 2 in
GA , say {1, 3}, {1, 4} ∈ EA . Because dim C2 = 2, both |α3 ⟩ and |α4 ⟩ are orthogonal to |α1 ⟩, so
up to global phases |α3 ⟩ = |α4 ⟩ = |α1⊥ ⟩. Consequently ⟨α3 |α4 ⟩ = 1 ̸= 0, forcing ⟨β3 |β4 ⟩ = 0, so
{|β3 ⟩, |β4 ⟩} is an orthonormal basis of C2 . Now consider vertex 2: if ⟨α2 |α3 ⟩ =
̸ 0, then since
|α3 ⟩ = |α4 ⟩ we also have ⟨α2 |α4 ⟩ ̸= 0, forcing |β2 ⟩ to be orthogonal to both |β3 ⟩ and |β4 ⟩ in C2 ,
a contradiction. Therefore ⟨α2 |α3 ⟩ = 0, so |α2 ⟩ ⊥ |α1⊥ ⟩, which forces |α2 ⟩ = |α1 ⟩ (up to global
phase) and hence ⟨β1 |β2 ⟩ = 0. Thus up to relabeling and local phases, the basis has the exact local
orthogonal split {|u⟩|v0 ⟩, |u⟩|v1 ⟩, |u⊥ ⟩|w0 ⟩, |u⊥ ⟩|w1 ⟩} with ⟨v0 |v1 ⟩ = ⟨w0 |w1 ⟩ = 0 (or the symmetric
split with A ↔ B).
To implement ΛOPB in LICC3 : in Turn 1, Alice performs the rank-one incoherent measurement
{|0⟩⟨u|, |1⟩⟨u⊥ |} and sends her outcome m ∈ {0, 1} to Bob. In Turn 2, if m = 0 Bob performs
the rank-one incoherent measurement {|b1 ⟩⟨v0 |, |b2 ⟩⟨v1 |} (sending r ∈ {1, 2} to Alice), and if
m = 1 Bob performs {|b3 ⟩⟨w0 |, |b4 ⟩⟨w1 |} (sending r ∈ {3, 4} to Alice). In Turn 3, Alice applies
the incoherent basis permutation (either I2 or X) mapping her post-measurement basis state |m⟩
to |ar ⟩. Thus ΛOPB ∈ LICC3 , and when the output labeling respects the local split (a1 = a2 and
a3 = a4 ; or b1 = b2 and b3 = b4 in the party-swapped case), Turn 3 is unnecessary because the
first party prepares its target output directly in Turn 1, giving ΛOPB ∈ LICC2 .

15


6

Discussion and Supplementary Verification Summary

Our results resolve the structural hierarchy of distributed coherence operations posed by Streltsov,
Rana, Bera, and Lewenstein [9]. In particular, they isolate the exact mechanism behind the
strict non-containment (LOCC ∩ SI) \ LICC =
̸ ∅: although every quantum-to-classical channel
associated with a separable POVM automatically admits an SI Kraus decomposition via rank-one
computational-basis outputs, executing that channel locally without creating coherence forbids
state-preserving weak coherent measurements (for qubits, any rank-two incoherent Kraus operator
has diagonal K † K; for qutrits, any rank-≥ 2 incoherent Kraus operator forces at least two
off-diagonal zeros in K † K). Local coherent operations inside LOCC can exploit intermediate weak
coherent measurements while erasing all output coherence by the end of the protocol, placing the
resulting channel inside (LOCC ∩ SI) \ LICC.
While every theorem and proof in Sections 2 through 5 is completely self-contained analytically
and requires no computer assistance, we also provide an accompanying public MIT-licensed
verification repository (https://github.com/lluiseriksson/distributed-coherence-loc
c-si-separation) containing four supplementary author-executed verification layers (summarized
in Table 2 and detailed in Appendix A):
(a) Exact zero-float verifier (verify/verify zero float.py, pure Python standard library,
author-reported AST self-audit (0, 0, 0) counting float
calls, and forbidden
√ literals, float()
√ √
float-module imports): computes in exact Q, Q( 3, i), and Q( 2, 3) arithmetic the
posterior-disk identity, the Lemma 3 factorizations and integer certificate 1681 < 1728,
(0,+)
(0,+)
the exact 12-operator completeness of Λtrine together with Tr(r0 ), Tr(r1 √), Tr(D(0,+) ),
2
(0,+) = (399 + 222 3)/32400 in
det(D(0,+) ), and the discriminant (Tr D(0,+)
p ) − 4 det√D
√
√
Q( 3, i) (certifying the nested radical gap 399 + 222 3 > 14 + 8 3 and diamond
bound
√
2∆trine > 1/223 via equivalent squared integer inequalities 121 > 12 and rational 3 brackets
without ever forming a floating-point square root), the exact 6 × 6 Gram matrix and D0
properties of Λ2×3 , and all four rational martingale-cut inequalities certifying c0 = 1/10000.
(b) High-precision numerical verifier (verify/hp check.py, author-executed in mpmath at 60
digits of working precision, mp.dps = 60): constructs the 12 active Kraus matrices of Λtrine
(4 × 4, observed trace-preservation residual 4.7 × 10−61 ) and the 6 active Kraus matrices of
Λ2×3 (6 × 6, observed residual 3.1 × 10−61 ), evaluates all numerical constants in Table 1 to
50 digits, and cross-checks direct Kraus simulation against the closed-form radicals.
(c) Adversarial test suite (tests/test adversarial.py, author-executed via pytest -W error,
18 tests): includes negative controls confirming that diagonal Round-1 filters on T2 followed
by the Turns 2 through 4 continuation (or by any LICC
√ continuation, by Theorem 2(i))
never exceed CLICC , that trivializing Mj (c) at c = 1/ 2 yields Psucc ≈ 0.897594 < CLICC ,
that the coherent rank-two projector ΠV escapes the rank-≥ 2 incoherent obstruction
(VB (ΠV /2) = 0), and that introducing a zero entry in |e0 ⟩ breaks the obstruction.
(d) Lean 4.36.0 algebraic formalization (project DistributedCoherenceSep under lean/, pure
Init-only, author-compiled with -DwarningAsError=true): machine-checks 18 universal integer polynomial, quadratic, and generic finite-cut martingale theorems listed in Appendix A,
with author-reported AuditAxioms.lean dependencies lying in {propext, Quot.sound}
(zero sorry, zero admit, and zero native decide). We emphasize explicitly that this Lean
layer formalizes the underlying algebraic inequalities and abstract finite-cut summation
identities, while the operational channel definitions, fine-graining, ancilla reduction, and
first-exit stopping-cut construction are proved analytically in Sections 2 through 5.

16


Table 2: Scope and coverage of the four supplementary author-executed verification layers in the
public repository (outside the self-contained analytical proofs of Sections 2 through 5).
Supplementary layer

Scope covered
Author-reported outcome
√
√ √
verify/verify zero float.py Exact Q, Q( 3, i), Q( 2, 3) & Z certs AST AUDIT=(0,0,0), PASS
mpmath (dps=60) Kraus simulations
Residuals ≤ 4.7 × 10−61 , PASS
verify/hp check.py
18 unit & negative-control checks
18 passed (pytest -W error)
tests/test adversarial.py
lean/DistributedCoherenceSep 18 Int/generic-cut theorems (Init-only) Axioms ⊆ {propext, Quot.sound}

A

Self-Contained Witness Data and Supplementary Artifacts

A.1

Explicit Kraus data for Λtrine (Theorem 2)
√

On C2 ⊗ C2 , the three equatorial trine states are |ϕk ⟩ = √12 (|0⟩ + ω k |1⟩) (k = 0, 1, 2, ω = − 12 + i 23 ),
k
√1
√1
with orthogonal complements |ϕ⊥
k ⟩ = 2 (|0⟩ − ω |1⟩). Alice’s Round-1 Kraus operators at c = 10
P
are Mj = √115 (3I2 − 2|ϕj ⟩⟨ϕj |) (j = 0, 1, 2), satisfying 2j=0 Mj† Mj = I2 . For outcome j = 0,

Bob measures {|ψ0+ ⟩, |ψ0− ⟩} = { √12 (|0⟩ + i|1⟩), √12 (|0⟩ − i|1⟩)}. On branch (j = 0, b = +), the

(0,+)
(0,+)
(0,+)
(0,+)
1
and r1
have traces Tr(r0 ) = 90
and Tr(r1 ) =
√
√
7(2+ 3)
3
(0,+) = r (0,+) − r (0,+) satisfies
= 14+7
0
1
180
180 , so the exact Helstrom difference matrix D

unnormalized conditional states r0

16 + 7
(0,+)
(0,+)
Tr(r0
+ r1 ) =

√

3

,
180√
2+ 3
.
det D(0,+) = −
2400

Tr(D

(0,+)

√
12 + 7 3
)=−
,
180

(49)
(50)

√

2

√

√

+54(2+ 3)
3
Consequently, (Tr D(0,+) )2 − 4 det D(0,+) = (12+7 3)32400
= 399+222
, giving ∥D(0,+) ∥1 =
32400
√
√ √
√
√
16+7 3+ 399+222 3
399+222 3
and
exact
success
probability
P
(Λ
;
T
)
=
.
succ
trine 2
180
60

A.2

Explicit 6-state OPB and Kraus operators for Λ2×3 (Theorem 3)

The six mutually orthogonal product vectors in C2 ⊗ C3 are |ψ1 ⟩ = |0⟩|e0 ⟩, |ψ2 ⟩ = |1⟩|e0 ⟩,
|ψ3 ⟩ = |+⟩|e1 ⟩, |ψ4 ⟩ = |+⟩|e2 ⟩, |ψ5 ⟩ = |−⟩|f+ ⟩, |ψ6 ⟩ = |−⟩|f− ⟩ with |e0 ⟩ = √13 (1, 1, 1)T , |e1 ⟩ =
√1 (1, −1, 0)T , |e2 ⟩ = √1 (1, 1, −2)T , and |f± ⟩ = √1 (|e1 ⟩ ± |e2 ⟩). On S2×3 , the six active SI Kraus
2
6
2

operators are Kk = |ak ⟩⟨αk | ⊗ |bk ⟩⟨βk | with (ak , bk ) = (0, 0), (1, 0), (0, 1), (0, 2), (1, 1), (1, 2).

A.3

Accompanying repository and Lean theorem manifest

The supplementary verification scripts and Lean 4.36.0 source files are archived under the MIT
license at https://github.com/lluiseriksson/distributed-coherence-locc-si-separ
ation. The 18 algebraic and generic finite-cut theorems formalized in Main.lean (audited by
AuditAxioms.lean inside the lean/ project) are:
posterior_disk_identity
posterior_disk_nonneg
two_active_helstrom_bound
third_state_tangent_identity
third_state_lower_interval
third_state_upper_interval
lemma2_third_state_strict_gap
trine_witness_strict_gap
trine_diamond_bound_cert

pairwise_helstrom_quadratic_identity
alice_two_basis_frobenius_bound
rank2_incoherent_frobenius_bound
rank1_complex_violation_identity
rank1_theta_violation_identity
rank1_concavity_min_bound
martingale_cut_sum_bound
martingale_cut_zero_potential
martingale_four_case_rational_cert

From the repository root, all four supplementary layers run via:

17


python verify/verify_zero_float.py
python verify/hp_check.py
pytest -v -W error tests/test_adversarial.py
cd lean/DistributedCoherenceSep && lake build && lake env lean AuditAxioms.lean

References
[1] T. Baumgratz, M. Cramer, and M. B. Plenio, Quantifying Coherence, Phys. Rev. Lett. 113,
140401 (2014), arXiv:1311.0275.
[2] C. H. Bennett, D. P. DiVincenzo, C. A. Fuchs, T. Mor, E. Rains, P. W. Shor, J. A. Smolin,
and W. K. Wootters, Quantum nonlocality without entanglement, Phys. Rev. A 59, 1070
(1999), arXiv:quant-ph/9804053.
[3] A. M. Childs, D. Leung, L. Mančinska, and M. Ozols, A Framework for Bounding Nonlocality
of State Discrimination, Commun. Math. Phys. 323, 1121 (2013), arXiv:1206.5822.
[4] E. Chitambar and M.-H. Hsieh, Revisiting the optimal detection of quantum information,
Phys. Rev. A 88, 020302(R) (2013), arXiv:1304.1555.
[5] E. Chitambar, D. Leung, L. Mančinska, M. Ozols, and A. Winter, Everything You Always
Wanted to Know About LOCC (But Were Afraid to Ask), Commun. Math. Phys. 328, 303
(2014), arXiv:1210.4583.
[6] E. Chitambar, A. Streltsov, S. Rana, M. N. Bera, G. Adesso, and M. Lewenstein, Assisted
Distillation of Quantum Coherence, Phys. Rev. Lett. 116, 070402 (2016), arXiv:1507.08171.
[7] C. W. Helstrom, Quantum Detection and Estimation Theory, Academic Press, New York
(1976).
[8] A. Peres and W. K. Wootters, Optimal detection of quantum information, Phys. Rev. Lett.
66, 1119 (1991).
[9] A. Streltsov, S. Rana, M. N. Bera, and M. Lewenstein, Towards Resource Theory of Coherence
in Distributed Scenarios, Phys. Rev. X 7, 011024 (2017), arXiv:1509.07456.
[10] A. Streltsov, G. Adesso, and M. B. Plenio, Colloquium: Quantum coherence as a resource,
Rev. Mod. Phys. 89, 041003 (2017), arXiv:1609.02439.
[11] A. Winter and D. Yang, Operational Resource Theory of Coherence, Phys. Rev. Lett. 116,
120404 (2016), arXiv:1506.07975.

18

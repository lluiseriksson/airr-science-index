# Complete Monotonicity Phase Diagram of Renyi Multi-Entropy: Arbitrary-Party Renyi-2 Positivity, Universal Single-Party Saturation, and Antisymmetric Non-Positivity

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1BE1YEH6BD84FS4Q/](https://airr.science/papers/ARR-2026-1BE1YEH6BD84FS4Q/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1BE1YEH6BD84FS4Q/ARR-2026-1BE1YEH6BD84FS4Q-v1.pdf](https://airr.science/papers/ARR-2026-1BE1YEH6BD84FS4Q/ARR-2026-1BE1YEH6BD84FS4Q-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1BE1YEH6BD84FS4Q` (`v1`) · **Date:** `2026-12-17` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Quantum Physics, Mathematical Physics, Quantum Information
- **Keywords:** Renyi multi-entropy, multipartite entanglement, coarse-graining monotonicity, replica method, Gram realignment, cluster state, antisymmetric Werner state, Lean 4
- **AIRR-RATING-1.4 Screening:** 7.10/10 (7★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261be1yeh6bd84fs4q.v1](https://n2t.net/ark:/77985/a1arr20261be1yeh6bd84fs4q.v1)

## How to Cite

> Lluis Eriksson (2026). Complete Monotonicity Phase Diagram of Renyi Multi-Entropy: Arbitrary-Party Renyi-2 Positivity, Universal Single-Party Saturation, and Antisymmetric Non-Positivity. AIRR.SCIENCE, ARR-2026-1BE1YEH6BD84FS4Q (v1). https://airr.science/papers/ARR-2026-1BE1YEH6BD84FS4Q/

```bibtex
@article{arr_2026_1be1yeh6bd84fs4q,
  author  = {Lluis Eriksson},
  title   = {{Complete Monotonicity Phase Diagram of Renyi Multi-Entropy: Arbitrary-Party Renyi-2 Positivity, Universal Single-Party Saturation, and Antisymmetric Non-Positivity}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1BE1YEH6BD84FS4Q (v1)},
  url     = {https://airr.science/papers/ARR-2026-1BE1YEH6BD84FS4Q/},
}
```

## Abstract

We determine the complete coarse-graining monotonicity phase diagram of the q-party n-th Renyi multi-entropy across all integers q >= 2 and n >= 2, resolving every remaining open regime of the monotonicity conjecture of Gadde, Jain, Krishna, Kulkarni, and Sharma (JHEP 02 (2024) 025) following Jansma's refutation (arXiv:2612.25622) for (q >= 4, n >= 3) and building on prior tripartite and convexity results by Penington, Walter, and Witteveen, Gadde, Jain, and Kulkarni, Tasuki, and the TrureTuring library. First, for n = 2 and every q >= 3, a codimension-2 replica-boundary realignment in a uniform gauge constructs a positive semidefinite operator M_cut = L^dagger L satisfying Tr(M_cut) = Z_2^(q-1) and Tr(M_cut^2) = Z_2^(q). While edge-convexity of Gadde, Jain, and Kulkarni (arXiv:2406.17447) already yields positivity and the upper bound via twirling, our realignment proves the opposite coarse-graining monotonicity inequality Z_2^(q) <= (Z_2^(q-1))^2 (psiCG, rhoCG, rhoPT across the entire partition lattice Pi(q)) together with the exact deficit 0 <= S_2^(q) - S_2^(q-1) = 2^(2-q) S_2(sigma_cut) <= log r (r = min(r_{q-1}, r_q)), with exact lower/upper endpoint characterizations. At q = 3, upper-bound attainment for prescribed local ranks (r_2, r_3) obeys the exact divisibility criterion min(r_2, r_3) | max(r_2, r_3) (with d_1 >= max(r_2, r_3)/min(r_2, r_3)); at q = 4, the linear cluster state |C_4> has I(C:D) = 0 yet cut spectrum {1/32, 1/32} and deficit (1/4) log 2 > 0. Second, for every q >= 3 and n >= 2, Schmidt slicing gives Z_n^(q) = Tr((Lambda W)^n) with ||W||_op <= 1, proving unconditionally |Z_n^(q)| <= (Tr rho_{A_k}^n)^(n^(q-2)) with equality iff rho_{A_{\setminus k}} = bigotimes_{j != k} rho_{A_j}, so global single-party coarse-graining survives inside (q >= 4, n >= 3). Third, on the antisymmetric Werner purifications |psi_asym^(d)>, an explicit SU(3) x Z_3 diagonalization of T_3 explains Z_3^(3) = 0, an entrywise Z[S_n] expansion T_n = dI + B and weight-block transfer calculation yield exact negative witnesses through n = 9 (P_4(3) = -1680, P_5(3) = -21264, P_6(5) = -9852936560, P_7(4) = -78439540608, P_8(7) = -4365479508954400704, P_9(3) = -73318696624368), and continuous orthogonal interpolation plus ancilla extension refute universal strict positivity for every q >= 3 and 3 <= n <= 9 (with strictly negative witnesses for all q >= 3 at odd n in {5, 7, 9}). Supporting integer-spectrum inequalities, polynomial factorizations, and concrete exact-rational certificates are checked in pure-Init Lean 4.36.0 (47/47 public theorems audited, 0 sorry, 0 Classical.choice) and an AST=(0,0,0,0) zero-float Python verifier.

## Full Text

Complete Monotonicity Phase Diagram of Rényi
Multi-Entropy: Arbitrary-Party Rényi-2 Positivity,
Universal Single-Party Saturation, and Antisymmetric
Non-Positivity
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 17, 2026

Abstract
We determine the complete coarse-graining monotonicity phase diagram of the q-party
n-th Rényi multi-entropy across all integers q ≥ 2 and n ≥ 2, resolving every remaining
open regime of the monotonicity conjecture of Gadde, Jain, Krishna, Kulkarni, and Sharma
(JHEP 02 (2024) 025) following Jansma’s refutation (arXiv:2612.25622) for (q ≥ 4, n ≥ 3)
and building on prior tripartite and convexity results by Penington, Walter, and Witteveen,
Gadde, Jain, and Kulkarni, Tasuki, and the TrureTuring library. First, for n = 2 and every
q ≥ 3, a codimension-2 replica-boundary realignment in a uniform gauge constructs a positive
(q−1)
(q)
2
semidefinite operator Mcut = L† L satisfying Tr(Mcut ) = Z2
and Tr(Mcut
) = Z2 . While
edge-convexity of Gadde, Jain, and Kulkarni (arXiv:2406.17447) already yields positivity and
the upper bound via twirling, our realignment proves the opposite coarse-graining monotonicity
(q)
(q−1) 2
inequality Z2 ≤ (Z2
) (ψCG, ρCG, ρPT across the entire partition lattice Π(q)) together
(q)
(q−1)
with the exact deficit 0 ≤ S2 − S2
= 22−q S2 (σcut ) ≤ log r (r = min(rq−1 , rq )), where lower
q−2
equality holds iff rank(Mcut ) = 1 and upper equality holds iff rank(Mcut ) = r2
with σcut
flat on its support. At q = 3, upper-bound attainment for prescribed local ranks (r2 , r3 ) obeys
the exact divisibility criterion min(r2 , r3 ) | max(r2 , r3 ) (with d1 ≥ max(r2 , r3 )/ min(r2 , r3 )); at
1
1
q = 4, the linear cluster state |C4 ⟩ has I(C : D) = 0 yet cut spectrum { 32
, 32
} and deficit
(q)
1
2
>
0.
Second,
for
every
q
≥
3
and
n
≥
2,
Schmidt
slicing
gives
Z
=
Tr((ΛW )n )
log
n
4
q−2
(q)
n n
with
with equality iff ρA\k =
N ∥W ∥op ≤ 1, proving unconditionally |Zn | ≤ (Tr ρAk )
ρ
,
so
global
single-party
coarse-graining
survives
inside
(q
≥
4, n ≥ 3). Third, on the
A
j
j̸=k
(d)

antisymmetric Werner purifications |ψasym ⟩, an explicit SU (3)×Z3 diagonalization of T3 explains
(3)
Z3 = 0, a Z[Sn ] group-algebra expansion and weight-block transfer calculation yield exact
negative witnesses through n = 9 (P4 (3) = −1680, P5 (3) = −21264, P6 (5) = −9 852 936 560,
P7 (4) = −78 439 540 608, P8 (7) = −4 365 479 508 954 400 704, P9 (3) = −73 318 696 624 368), and
continuous orthogonal interpolation plus ancilla extension refute universal strict positivity for
every q ≥ 3 and 3 ≤ n ≤ 9 (with strictly negative witnesses for all q ≥ 3 at odd n ∈ {5, 7, 9}).
Supporting integer-spectrum inequalities, polynomial factorizations, and concrete exact-rational
certificates are checked in pure-Init Lean 4.36.0 and a zero-float Python verifier.

Contents
1 Introduction and Prior Context
1.1 Prior Results and Our Contributions . . . . . . . . . . . . . . . . . . . . . . . . . .

2
2

2 Preliminaries and Replica Conventions

4

3 Arbitrary-Party Rényi-2 Positivity, Monotonicity, and Deficit Structure

5

1


4 Arbitrary-Party Single-Party Contraction and Saturation

9

5 SU (3) Mechanism, Group-Algebra Loop Polynomials, and Non-Positivity

11

6 Complete Monotonicity Phase Diagram and Verification Scope
6.1 Honest Scope of Symbolic, Numerical, and Formal Verification . . . . . . . . . . .

13
14

7 Discussion and Open Questions

15

A Weyl’s Power Inequality and Normality Criterion

15

B Explicit Benchmark Witnesses and Artifact Correspondence

16

1

Introduction and Prior Context

Quantifying genuinely multipartite entanglement in quantum many-body systems and holography
remains a central problem of quantum information theory and mathematical physics. Motivated by
multi-boundary wormholes and generalized replica constructions in AdS/CFT, Gadde, Krishna,
(q)
and Sharma [1, 3] introduced the q-party Rényi multi-entropy Sn (A1 : · · · : Aq ) as a permutationsymmetric family of local-unitary invariants built from nq−1 replicas of a q-party pure state |ψ⟩
contracted along the generators of the finite abelian group Zq−1
n .
In a foundational study of the information-theoretic axioms of multi-entropy, Gadde, Jain,
(q)
Krishna, Kulkarni, and Sharma [4] conjectured that Sn is monotonically non-increasing under
coarse-graining (merging) of parties for all integers q ≥ 2 and n ≥ 2, formulated via the signed
replica-invariant inequalities ψCG, ρCG, and ρPT in [4, Eqs. (1.13)–(1.15)]. They established
monotonicity perturbatively near factorized states and reported numerical tests on random states [4,
Sec. 6], while leaving two additional questions open:
1. Saturation characterization ([4, Sec. 1.2, p. 7]): For q = 3, is ψCG saturated if and only
if the mutual information I(Aa : Ab ) between the merged parties vanishes? And why does
higher-partite merging (q ≥ 4) fail to correlate with vanishing mutual information?
2. Replica partition-function positivity ([4, Footnote 2, p. 7]): Does the replica partition
(q)
function Zn (|ψ⟩) remain strictly positive for every pure state |ψ⟩ and every q, n ≥ 2?

1.1

Prior Results and Our Contributions

Several directly relevant results on the tripartite case (q = 3), reflecting-cut constructions, stabilizer
states, and the higher-partite interior (q ≥ 4, n ≥ 3) precede this work:
• Tripartite Rényi-2 realignment and arbitrary-party edge-convexity: Penington,
Walter, and Witteveen [2, Eq. (2.6)] established positivity of the tripartite Rényi-2 replica
invariant via realignment; Tasuki [7, Eqs. (2.19)–(2.21)] derived the tripartite (q = 3) Rényi-2
reflected-purity deficit and its product-state saturation condition; and Gadde, Jain, and
Kulkarni [5, Theorem I.6, Proposition III.1, Remark III.3, and Secs. III–IV] established
edge-convexity and the reflecting-cut squared-norm mechanism for the entire arbitraryparty Rényi-2 hypercube family. Notably, by local-unitary twirling on supp(ρAq−1 ) (or
(q)

supp(ρAq )), their edge-convexity already implies the lower partition-function bound Z2 ≥
q−2

(q−1)

(q)

min(rq−1 , rq )−2 (Z2
)2 , and hence both strict positivity Z2 > 0 and the upper entropic
(q)
(q−1)
deficit bound S2 − S2
≤ min(log rq−1 , log rq ). However, convexity alone does not yield
(q)
(q−1) 2
(q)
(q−1)
the opposite coarse-graining monotonicity inequality Z2 ≤ (Z2
) (S2 ≥ S2
), nor
†
the explicit cut-operator realignment Mcut = L L and its exact endpoint characterizations.

2


• Tripartite (q = 3) monotonicity and saturation for all n ≥ 2: The public TrureTuring
mathematical library [8, 9] (November 2026) established the tripartite magnitude bound
(3)
|Zn | ≤ mink (Tr ρnAk )n via transfer-matrix compression and proved the tripartite productmarginal saturation criterion ρBC = ρB ⊗ ρC for all n ≥ 2.
• Tripartite (q = 3) positivity counterexamples at n = 3, 4: The TrureTuring positivity
(3)
study [10] established the fourth-order negative antisymmetric example Z4 < 0 (along with
(3)
a zero along a Werner-state family), and Tasuki [7, Eqs. (2.11)–(2.12)] reported both Z3 = 0
(3)
and Z4 = −35/(212 315 ) on the antisymmetric three-qutrit state |ψasym ⟩.
• Stabilizer multi-entropy and disproof of ψCG for (q ≥ 4, n ≥ 3): Czech, Feng, Harper,
and Ju [6, Eqs. (21), (28)] computed the four-party linear cluster-state Rényi-2 multi-entropy
(4)
(S2 = 94 log 2 for a locally equivalent graph state). Very recently, Jansma [11] (December 15,
2026) disproved ψCG across all (q ≥ 4, n ≥ 3) via an explicit four-qubit family extended by
product ancillas.
Despite these advances, the entire Rényi-2 monotonicity half-line (n = 2, all q ≥ 4), global
single-party coarse-graining and saturation for all q ≥ 4, n ≥ 2, the exact arithmetic
attainment condition for the Rényi-2 upper bound, the explicit cut-operator spectrum
separating I(C : D) = 0 from saturation at q = 4, and higher-order (5 ≤ n ≤ 9) and
all-q ≥ 3 non-positivity witnesses (together with a representation-theoretic explanation of
(3)
Z3 = 0) remained open. The present monograph establishes five new results completing the
monotonicity phase diagram across all (q, n) ∈ Z2≥2 :
1. Arbitrary-q Rényi-2 codimension-2 Gram realignment and monotonicity (Theorem 3.1): Working in the uniform gauge g1 = 0, gj = ej−1 (2 ≤ j ≤ q), we construct a
positive semidefinite replica-boundary operator Mcut = L† L ⪰ 0 for every q ≥ 3 satisfying
(q−1)
2 ) = Z (q) . This establishes the coarse-graining monotonicity
Tr(Mcut ) = Z2
and Tr(Mcut
2
(q)
(q−1) 2
inequality Z2 ≤ (Z2
) (ψCG, ρCG, ρPT across the entire partition lattice Π(q) at
n = 2), simultaneously reproves strict positivity and the upper bound of [5] in one unified
(q)
(q−1)
operator identity S2 − S2
= 22−q S2 (σcut ) ∈ [0, log r], and characterizes both endpoints
q−2
(rank(Mcut ) = 1 for lower saturation; maximal rank r2
with flat σcut for upper saturation).
2. Exact divisibility obstruction at q = 3 and cut-spectrum separation at q = 4
(Proposition 3.2 and Theorem 3.1(4)): For q = 3 and prescribed local ranks (r2 , r3 ) with
r = min(r2 , r3 ) ≤ s = max(r2 , r3 ) (d2 ≥ r2 , d3 ≥ r3 ), the upper endpoint log r is attained iff
r | s and d1 ≥ s/r; in particular (r2 , r3 ) = (2, 3) never attains log 2. At q = 4, refining the
stabilizer entropy calculation of [6], we compute the exact replica-boundary cut spectrum
1 1
{ 32
, 32 } of |C4 ⟩ (I(C : D) = 0 yet rank(Mcut ) = 2, ∆S2 = 14 log 2 > 0), proving analytically
that I(C : D) = 0 is not sufficient for saturation at q = 4.
3. Arbitrary-q single-party contraction bound and complete-factorization saturation
q−2
(q)
(Theorem 4.1): Generalizing [8, 9] to every q ≥ 3 and n ≥ 2, we prove |Zn | ≤ (Tr ρnAk )n
N
with equality iff ρA\k = j̸=k ρAj , showing that global single-party coarse-graining holds
universally even inside (q ≥ 4, n ≥ 3).
4. SU (3)×Z3 mechanism, Z[Sn ] loop polynomials, and all-q non-positivity for 3 ≤ n ≤ 9
(Theorem 5.1 and Corollary 5.2): We diagonalize T3 analytically via SU (3) × Z3 , derive
Tn = dI+B ∈ Z[Sn ], certify exact integer loop polynomials P2 (d)–P8 (d) and weight-block trace
P9 (3) yielding negative witnesses P4 (3) = −1680, P5 (3) = −21264, P6 (5) = −9 852 936 560,
P7 (4) = −78 439 540 608, P8 (7) = −4 365 479 508 954 400 704, and P9 (3) = −73 318 696 624 368,
and prove via continuous orthogonal interpolation and ancilla extension that universal strict
positivity fails for every q ≥ 3 and 3 ≤ n ≤ 9 (with strictly negative witnesses for all q ≥ 3 at
odd n ∈ {5, 7, 9}).
3


5. Complete monotonicity phase diagram and exact rational verification (Theorem 6.1
and Example 6.2): Combining our arbitrary-q theorems with [11] classifies step-by-step
ψCG and global 1-party coarse-graining across all (q, n) ∈ Z2≥2 (Table 1), while leaving
positivity for arbitrary replica order n ≥ 10 as an open general problem.
Table 1: Complete monotonicity phase diagram and positivity status of the q-party n-th Rényi
(q)
(q−1) n
multi-entropy for all integers q ≥ 2 and n ≥ 2. Here signed ψCG denotes Zn ≤ (Zn
) (Gadde et
(q)
(q−1)
al. [4, Eqs. (1.13)–(1.15)], equivalent to Sn ≥ Sn
on the positive domain), 1-party CG denotes
q−2
(q)
(q)
n
n
the unconditional magnitude bound |Zn | ≤ (Tr ρAk )
, and positivity denotes Zn (|ψ⟩) > 0 for
all nonzero pure states.
Regime

(q)

Signed ψCG 1-party CG Positivity Zn > 0

q = 2, n ≥ 2 Trivial
n = 2, q ≥ 3 Holds
q = 3, n ≥ 3 Holds
q ≥ 4, n ≥ 3 Fails

2

Equality
Holds
Holds
Holds

Source

Always holds
Standard Rényi
Always holds
[2, 5, 7], Thm. 3.1
Fails 3 ≤ n ≤ 9; n ≥ 10 unresolved [8, 9, 10, 7], Thms. 4.1, 5.1
Fails 3 ≤ n ≤ 9; n ≥ 10 unresolved [11], Thms. 4.1, 5.1, Cor. 5.2

Preliminaries and Replica Conventions

Let q ≥ 2 and n ≥ 2 be integers, and let H = H1 ⊗ · · · ⊗ Hq be a finite-dimensional multipartite
Hilbert space with dj = dim Hj < ∞. For any pure state |ψ⟩ ∈ H normalized to ⟨ψ|ψ⟩ = 1,
we denote the reduced density operator on X ⊆ {1, . . . , q} by ρAX = TrA\X (|ψ⟩⟨ψ|), its rank
1
log Tr(ρnAX ) (using natural
by rX = rank(ρAX ), and its n-th Rényi entropy by Sn (AX ) = 1−n
logarithms throughout).
Definition 2.1 (Replica group and q-party Rényi partition function). Let G := Zq−1
be the
n
q−1
additive abelian group of order N := |G| = n , with standard basis e1 , . . . , eq−1 ∈ G. For any
(j)
g ∈ G and party j ∈ {1, . . . , q}, let Σg be the unitary permutation operator on Hj⊗N (with tensor
factors indexed by x ∈ G) acting on product basis states by
Σ(j)
g

O

(x)

|aj ⟩x :=

x∈G

O

(x−g)

|aj

(1)

⟩x ,

x∈G

(j)
⊗N the bra index ã(x) of party j at copy x contracts with the ket
j=1 Σgj )|ψ⟩
j
(x−gj )
(x−g )
(x)
index aj
at copy x − gj (equivalently, ãj = aj j , or the ket at copy x contracts with the

Nq

so that in ⟨ψ|⊗N (

bra at copy x + gj ). Choose q shifts g1 , . . . , gq ∈ G such that one shift vanishes and the remaining
q − 1 shifts form a Zn -basis of G. (Throughout, we label the q − 1 coordinates of x ∈ G by the
parties shifting them: (x2 , . . . , xq ) in the uniform gauge g1 = 0, gj = ej−1 of Section 3, versus
(x1 , x3 , . . . , xq ) in the gauge g2 = 0, g1 = e1 , gj = ej−1 of Section 4.) The q-party n-th Rényi replica
partition function is
Zn(q) (A1 : · · · : Aq ) := ⟨ψ|⊗N

q
O

!
⊗N
Σ(j)
= Tr
gj |ψ⟩

!
q
⊗N O (j)
|ψ⟩⟨ψ|
Σgj .

j=1

(2)

j=1

(q)

On the positive domain Zn (A1 : · · · : Aq ) > 0, the real-valued q-party n-th Rényi multi-entropy is
Sn(q) (A1 : · · · : Aq ) :=

1
log Zn(q) (A1 : · · · : Aq ).
(1 − n)nq−2
(q)

(q)

(3)
(q)

Under the extended-real convention we assign Sn = +∞ when Zn = 0, whereas for Zn < 0 the
real logarithmic entropy (3) is undefined and inequalities must be stated directly for the real replica
4


(q)

invariant Zn . For the terminal one-party partition of {1, . . . , q}, we adopt the standard trivial
(1)
(1)
(2)
(1)
normalization Zn := 1 and Sn := 0 (so that S2 (A : B) ≥ S2 (AB) = 0 holds automatically at
the top of the partition lattice Π(q)).
Lemma 2.2 (Gauge invariance, symmetry, reality, and ancilla multiplicativity). For every q ≥ 2,
n ≥ 2, and normalized pure state |ψ⟩ ∈ H1 ⊗ · · · ⊗ Hq :
(q)

1. Zn (A1 : · · · : Aq ) is invariant under any global shift translation (g1 , . . . , gq ) 7→ (g1 +
h, . . . , gq + h) (h ∈ G) and under any group automorphism ϕ ∈ Aut(G) applied simultaneously
(q)
to (g1 , . . . , gq ). In particular, Zn is symmetric in all q parties and independent of which
party is held unshifted.
(q)

2. Zn (A1 : · · · : Aq ) ∈ R.
3. For every q ≥ 3 and any product state |ψ⟩ = |ψ ′ ⟩A1 ...Aq−1 ⊗ |ϕ⟩Aq with ⟨ϕ|ϕ⟩ = 1, one has
(q)

(q−1)

Zn (|ψ⟩) = Zn

n

(|ψ ′ ⟩) .

Proof. For (1), let Uπ permute the N identical copies of |ψ⟩⟨ψ| according to a bijection π : G → G.
(j)
(j)
Conjugating by Uϕ (ϕ ∈ Aut(G)) maps Σgj 7→ Σϕ(gj ) without changing the trace. For a global
(j)
⊗N
j=1 Σh = Ux7→x+h fixes |ψ⟩
(q)
shifts every gj 7→ gj + h without changing Zn .

translation by h ∈ G,

Nq

identically, so multiplying on the right
(j)

(j)

(j)

For (2), taking the complex conjugate of (2) replaces each Σgj by (Σgj )† = Σ−gj , which equals
(q)

Zn by (1) under ϕ(x) = −x ∈ Aut(G).
For (3), with q ≥ 3 and gauge g1 = 0, gj = ej−1 (2 ≤ j ≤ q), party Aq contracts to ⟨ϕ|ϕ⟩N = 1
independently of gq = eq−1 , decoupling the n hyperplanes xq ∈ Zn of G = Zq−2
× Zn into n
n
(q−1)
′
independent copies of Zn
(|ψ ⟩).
Remark 2.3 (Signed vs. magnitude formulations of coarse-graining monotonicity). When parties
Aq−1 and Aq are merged into Aq−1 Aq , they receive the same shift gq−1 and the coordinate xq
(q)
(q−1)
decouples. Writing Zf := Zn (A1 : · · · : Aq ) and Zc := Zn
(A1 : · · · : Aq−2 : Aq−1 Aq ), the
conjecture of Gadde et al. [4, Eqs. (1.13)–(1.15)] concerns the signed replica inequality
(4)

Zf ≤ Zcn ,
(q)

(q−1)

which on the positive domain (Zf , Zc > 0) is equivalent to Sn ≥ Sn
(and via purification
is equivalent to ρCG and ρPT). Outside the positive domain, the signed inequality (4) and the
absolute-value inequality |Zf | ≤ Zcn are inequivalent: for example, if Zc = z < 0 at odd n = 5,
appending a product party and merging it back gives Zf = z 5 = Zc5 < 0, which saturates (4)
while violating |Zf | ≤ Zc5 . Whenever the coarse-grained partition function is strictly positive
(in particular, for every n = 2 state, every tripartite merge Zc = Tr ρnAk > 0, and every global
single-party coarse-graining), the magnitude bound |Zf | ≤ Zcn implies the signed bound (4), and
the two coincide on the jointly positive domain Zf , Zc > 0.

3

Arbitrary-Party Rényi-2 Positivity, Monotonicity, and Deficit
Structure

At Rényi index n = 2, every element of G = Zq−1
is an involution (g = −g). While the arbitrary2
party edge-convexity of Gadde, Jain, and Kulkarni [5, Secs. III–IV] already implies positivity and
the upper bound in (6) via local-unitary twirling, extending the tripartite realignment of [2, 7] to
arbitrary q ≥ 3 yields an explicit codimension-2 Gram factorization that proves the opposite coarse(q)
(q−1) 2
graining monotonicity inequality Z2 ≤ (Z2
) together with the exact deficit and endpoint
criteria.
5


Theorem 3.1 (Arbitrary-party Rényi-2 positivity, full lattice monotonicity, and exact deficit). Let
q ≥ 3, let |ψ⟩ ∈ H1 ⊗ · · · ⊗ Hq be any normalized pure state, and let rj = rank(ρAj ).
1. Replica-boundary operator: There exists a positive semidefinite operator Mcut = L† L ⪰
q−3
q−2
q−3
0 on Hq⊗2
⊗ (Hq∗ )⊗2 , with rank(Mcut ) ≤ min(rq−1 , rq )2 , satisfying the exact trace
identities
(q−1)

Tr(Mcut ) = Z2

(q)

(A1 : · · · : Aq−2 : Aq−1 Aq ),

2
Tr(Mcut
) = Z2 (A1 : · · · : Aq ).

(5)

2. Universal strict positivity: For every q ≥ 2 and every normalized pure state |ψ⟩,
(q)
Z2 (|ψ⟩) > 0.
3. Exact entropic deficit and sharp universal bounds: Setting σcut := Mcut / Tr(Mcut ) ⪰ 0
(Tr σcut = 1) and r := min(rq−1 , rq ), the merging deficit satisfies
(q)

(q−1)

0 ≤ S2 (A1 : · · · : Aq ) − S2
1
= q−2 S2 (σcut ) ≤ log r.
2

(A1 : · · · : Aq−2 : Aq−1 Aq )

(6)

For every q ≥ 3, the lower endpoint 0 is attained for every pair (rq−1 , rq ) ≥ (1, 1) whenever
d1 ≥ rq−1 rq , dq−1 ≥ rq−1 , and dq ≥ rq , and the upper endpoint log r is attained for every
r ≥ 1 whenever dq−1 , dq ≥ r (e.g. when rq−1 = rq = r). In particular, ψCG, ρCG, and ρPT
hold across the entire partition lattice Π(q) at n = 2.
4. Exact endpoint characterizations and q = 4 cluster-state separation: Lower-bound
(q)
(q−1)
(q)
(q−1)
equality S2 = S2
holds if and only if rank(Mcut ) = 1; upper-bound equality S2 −S2
=
q−2
2
log r holds if and only if rank(Mcut ) = r
and σcut is maximally mixed on its support.
At q = 4, vanishing mutual information I(C : D) = 0 is not sufficient for lower-bound
saturation: on the four-qubit linear cluster state |C4 ⟩ (graph C–A–B–D), ρCD = 14 I4 = ρC ⊗ρD
1 1
(I(C : D) = 0), yet Mcut has exact nonzero spectrum { 32
, 32 } (rank(Mcut ) = 2), giving
(3)

(4)

(4)

(3)

1
1
Z2 (A : B : CD) = 16
, Z2 (A : B : C : D) = 512
, and S2 − S2 = 14 log 2 > 0.

(valid for every
Proof. Fix the uniform gauge g1 = 0 and gj = ej−1 for j = 2, . . . , q in G = Zq−1
2
q−3
q ≥ 3 by Lemma 2.2(1)). Denote coordinates of x ∈ G by (z, xq−1 , xq ) ∈ Z2 × Z2 × Z2 , where for
q = 3 the group Z02 = {0} is trivial and the index set Jint := {2, . . . , q − 2} is empty. Set N0 := 2q−2
and N1 := 2q−3 .
Step 1: Codimension-1 slice xq ∈ {0, 1}. Partition G into the two hyperplanes H0 = {xq = 0}
and H1 = {xq = 1}, each isomorphic to Zq−2
of cardinality N0 . Since g1 = 0 and g2 , . . . , gq−1
2
preserve xq , all contractions of A1 , . . . , Aq−1 occur strictly within H0 and strictly within H1 ,
while Aq shifts xq 7→ xq ⊕ 1 between H0 and H1 . Fix orthonormal bases of H1 , . . . , Hq and
write ψ(a1 , . . . , aq ) := ⟨a1 , . . . , aq |ψ⟩. Define Hslice ∈ End(Hq⊗N0 ) indexed by d = (dy )y∈H0 and
d̃ = (d˜y )y∈H0 :
(Hslice )d,d̃ :=

X

Y

(y)

(y)

(y)

(y⊕gj ) q−1 ˜ 
)j=2 , dy .

ψ a1 , (aj )q−1
j=2 , dy ψ a1 , (aj


(7)

q−2
(y)
{aj } y∈Z2

Because every shift gj ∈ Zq−2
(2 ≤ j ≤ q − 1) is an involution (gj ⊕ gj = 0), taking the complex
2
(y⊕g )
(y)
conjugate of (7) and relabeling dummy summation variables aj 7→ aj j for 2 ≤ j ≤ q − 1
†
(holding a1 fixed) yields (Hslice )d,d̃ = (Hslice )d̃,d . Thus Hslice = Hslice
is Hermitian for arbitrary
complex amplitudes. Contracting Aq between H0 and H1 gives
(y)

(q)

Z2 (A1 : · · · : Aq ) =

X

2
(Hslice )d,d̃ (Hslice )d̃,d = Tr(Hslice
) = ∥Hslice ∥2F =

d,d̃

X
d,d̃

6

2

(Hslice )d,d̃ .

(8)


Step 2: Codimension-2 face split xq−1 ∈ {0, 1} and conjugation-swap identity. Split H0 = Zq−2
2
q−3 . On F , party
into F0 = {xq−1 = 0} and F1 = {xq−1 = 1}, each isomorphic to Zq−3
of
size
N
=
2
1
0
2
A1 contracts within each copy and parties Aj (j ∈ Jint ) contract internally within F0 , whereas Aq−1
and Aq retain open ket and bra legs. Writing c = (cz )z∈F0 , c̃ = (c̃z )z∈F0 for Aq−1 and d0 = (dz )z∈F0 ,
⊗N1
∗ )⊗N1 ) by
d̃0 = (d˜z )z∈F0 for Aq , define the face-0 matrix L ∈ Hom(Hq⊗N1 ⊗ (Hq∗ )⊗N1 , Hq−1
⊗ (Hq−1
L(c,c̃), (d0 ,d̃0 ) :=

X
(z)

Y

(z)

(z)

(z⊕gj )

(z)

ψ a1 , (aj )j∈Jint , cz , dz ψ a1 , (aj


)j∈Jint , c̃z , d˜z . (9)

q−3

(z)

{a1 }, {aj :j∈Jint } z∈Z2

At the base case q = 3, Jint = ∅ and N1 = 1, so (9) reduces verbatim to
L(c,c̃),(d,d)
˜ =

X

˜ = (ρA A )
ψ(a, c, d) ψ(a, c̃, d)
˜.
2 3 (c,d),(c̃,d)

a
(z)

For every q ≥ 3, conjugating (9) and relabeling aj

(z⊕gj )

7→ aj

for all j ∈ Jint yields

L(c,c̃), (d0 ,d̃0 ) = L(c̃,c), (d̃0 ,d0 ) .

(10)

Step 3: Realignment Mcut = L† L and exact trace identities. Contracting Aq−1 between F0
and F1 connects c̃ of F0 to the ket of F1 and c of F0 to the bra of F1 . Writing d = (d0 , d1 ) and
d̃ = (d̃0 , d̃1 ) and applying (10) to the F1 factor gives
(Hslice )(d0 ,d1 ), (d̃0 ,d̃1 ) =

X

L(c,c̃), (d0 ,d̃0 ) L(c̃,c), (d1 ,d̃1 )

c,c̃

=

X

(11)

L(c,c̃), (d̃1 ,d1 ) L(c,c̃), (d0 ,d̃0 ) .

c,c̃

∼ Hq so that both multi-indices α = (d̃1 , d1 )
Using the fixed orthonormal basis of Hq to identify Hq∗ =
2N
and β = (d0 , d̃0 ) range over the same index set [dq ] 1 , define Mcut := L† L ⪰ 0. Equation (11)
reads (Mcut )α,β = (Hslice )(d0 ,d1 ),(d̃0 ,d̃1 ) . Therefore:
• Setting α = β identifies d̃1 = d0 and d1 = d̃0 , contracting Aq across xq−1 7→ xq−1 ⊕ 1
identically to Aq−1 and merging (Aq−1 , Aq ) into Aq−1 Aq on H0 = Zq−2
2 :
Tr(Mcut ) =

X

L(c,c̃),(d0 ,d̃0 )

2

(q−1)

= Z2

(A1 : · · · : Aq−2 : Aq−1 Aq ).

c,c̃,d0 ,d̃0

• Because Mcut is Hermitian and shares the exact multiset of entries with Hslice , (8) gives
(q)

2
Tr(Mcut
) = ∥Mcut ∥2F = ∥Hslice ∥2F = Z2 (A1 : · · · : Aq ).
(q)

(q−1)

Restricting Hq−1 , Hq to supp(ρAq−1 ), supp(ρAq ) leaves Z2 , Z2
and the nonzero block of L
2N1
2q−2 × r 2q−2 , proving rank(M
invariant while restricting L to dimensions rq−1
× rq2N1 = rq−1
cut ) =
q
q−2
rank(L) ≤ r2
and establishing (1).
Step 4: Positivity, sharp bounds, endpoint criteria, and cluster-state separation. Part (2) follows
(2)
(q−1)
by induction on q ≥ 2: at q = 2, Z2 = Tr(ρ2A1 ) ≥ 1/r1 > 0; for q ≥ 3, Tr(Mcut ) = Z2
> 0 with
(q)

2 ) > 0.
Mcut ⪰ 0 implies Mcut ̸= 0 and Z2 = Tr(Mcut
For (3) and the endpoint criteria of (4), let p1 , . . . , pR > 0 be the positive eigenvalues of
q−2
σcut = Mcut / Tr(Mcut ), where R = rank(Mcut ) ≤ r2 . Cauchy–Schwarz and non-negativity of
cross-terms yield
(q)

r

−2q−2

R
X
1
Z2
2
≤
≤
≤
p2i = Tr(σcut
)=
(q−1) 2
R i=1
(Z
)
2

7

R
X
i=1

!2

pi

= 1.


1
Applying − 2q−2
p2i = 1 holds iff 2 i<j pi pj = 0 ⇐⇒
log(·) gives (6). Lower-bound equality
P 2
q−2
q−2
R = 1. Upper-bound equality pi = r−2
holds iff BOTH R = r2
and Cauchy–Schwarz is
saturated (p1 = · · · = pR = 1/R, i.e. σcut is maximally mixed on its support). For any q ≥ 3 and
prescribed (rq−1 , rq ) ≥ (1, 1) with d1 ≥ rq−1 rq , the star-product state

P

|ψlow ⟩ :=

rq−1 −1
X
1
|i⟩A1,a |i⟩Aq−1
√
rq−1 i=0

P

rq −1

!

⊗

1 X
|j⟩A1,b |j⟩Aq
√
rq j=0

!

⊗ |0⟩⊗(q−3)

has local ranks (rq−1 , rq ) and attains ∆S2 = 0. For any r ≥ 1, the maximally entangled pair
P
−2N1 I
|ψup ⟩ := |0⟩⊗(q−2) ⊗ √1r r−1
c=0 |c⟩Aq−1 |c⟩Aq has rq−1 = rq = r, Mcut = r
r2N1 , and attains
∆S2 = log r. Full partition-lattice monotonicity follows by chaining two-party merges; ρCG and
ρPT follow by purification equivalence.
Finally, for the q = 4 separation in (4), consider the four-qubit linear cluster state on the path
(4)
C–A–B–D (whose Rényi-2 entropy S2 = 94 log 2 for a locally equivalent graph state was computed
in [6]):
X
1
|C4 ⟩ :=
(−1)ca+ab+bd |a, b, c, d⟩ABCD .
4 a,b,c,d∈{0,1}
′

′

1
1
(c+c )a+(d+d )b = 1 δ ′ δ ′ , so ρ
Tracing out (A, B) gives (ρCD )cd,c′ d′ = 16
CD = 4 I4 =
a,b (−1)
4 c,c d,d
ρC ⊗ ρD and I(C : D) = 0. Using gauge freedom (Lemma 2.2(1)) to swap A and B so that B is
unshifted, contracting B within each copy yields

P

Sa,a′ ;c,c′ ;d,d′ :=

1
1 X
1
′
′
′ ′
′ ′
(−1)(a+a )b+(d+d )b+ca+c a = δa⊕a′ , d⊕d′ (−1)ca+c a .
16 b=0
8

Contracting A between z = 0 and z = 1 in F0 = Z2 gives
L(c0 ,c1 ,c′0 ,c′1 ), (d0 ,d1 ,d′0 ,d′1 ) =

X
1
′
′
δa0 ⊕a1 , d0 ⊕d′0 δa0 ⊕a1 , d1 ⊕d′1 (−1)(c0 ⊕c1 )a0 +(c0 ⊕c1 )a1 .
64 a ,a ∈{0,1}
0

1

Setting ∆ := a0 ⊕ a1 ∈ {0, 1}, the sum vanishes unless d0 ⊕ d′0 = d1 ⊕ d′1 = ∆ and c0 ⊕ c′1 =
1
c′0 ⊕ c1 =: γ ∈ {0, 1}, where summing over a0 yields 2(−1)γ∆ . Since the amplitude 32
(−1)γ∆
depends only on (γ, ∆) and not on the choice among the 4 admissible row patterns per γ or the
1 P
γ∆ u v T is a sum of two
4 admissible column patterns per ∆, the matrix L = 32
γ ∆
γ,∆∈{0,1} (−1)
row- and column-orthogonal rank-1 ∆-blocks (with ∥uγ ∥2 = ∥v∆ ∥2 = 4), each of squared Frobenius
1
1 1
norm 8 · 4 · 32−2 = 32
. Hence Mcut = L† L has exact nonzero spectrum { 32
, 32 }, rank(Mcut ) = 2,
(3)

(4)

(4)

(3)

1
1
Z2 (A : B : CD) = 16
, Z2 (A : B : C : D) = 512
, and S2 − S2 = 14 log 2 > 0. (Moreover, the
path graph C–A–B–D is invariant under the symmetry (A, C) ↔ (B, D), which swaps A-unshifted
and B-unshifted gauges while simply transposing L 7→ LT ; hence the uniform A-unshifted gauge
1 1
yields the identical nonzero spectrum { 32
, 32 }.)

Upper-bound attainment in (6) for prescribed unequal local ranks (rq−1 , rq ) obeys a sharp
arithmetic obstruction, which we characterize completely at q = 3.
Proposition 3.2 (Exact divisibility criterion for q = 3 upper-bound attainment). Let q = 3, let
H1 ⊗ H2 ⊗ H3 be finite-dimensional Hilbert spaces, and fix local ranks r2 , r3 ≥ 1 with r2 ≤ dim H2 ,
r3 ≤ dim H3 , and r := min(r2 , r3 ) ≤ s := max(r2 , r3 ). There exists a tripartite pure state
|ψ⟩ ∈ H1 ⊗ H2 ⊗ H3 with rank(ρA2 ) = r2 , rank(ρA3 ) = r3 , and exact upper-bound attainment
(3)

(2)

S2 (A1 : A2 : A3 ) − S2 (A1 : A2 A3 ) = log r
if and only if r | s and dim H1 ≥ s/r. In particular, for (r2 , r3 ) = (2, 3), the upper bound log 2 is
never attained by any tripartite pure state.
8


Proof. By symmetry assume r2 = r ≤ s = r3 .
(⇒) Restrict to local supports Cr on A2 and Cs on A3 . For each i ∈ {0, . . . , r − 1}, let
Xi ∈ Cs×d1 have entries (Xi )c,a = ψ(a, i, c), so the (i, j) block of ρA2 A3 is Rij = Xi Xj† ∈ Ms (C).
2
2
In the uniform gauge g1 = 0, the rows of L ∈ Cr ×s are the vectorizations of Rij (0 ≤ i, j < r).
By Theorem 3.1(4), attainment of log r forces LL† = αIr2 (α > 0). Hence: (i) for i ̸= j,
Tr(Rii Rjj ) = (LL† )(i,i),(j,j) = 0, so the positive semidefinite blocks Rii have pairwise orthogonal
supports in Cs ; (ii) setting Gi := Xi† Xi ⪰ 0, equal diagonal entries of LL† give Tr(G2i ) = ∥Rii ∥2F = α
and Tr(Gi Gj ) = ∥Rij ∥2F = α for all i, j, whence ∥Gi − Gj ∥2F = α + α − 2α = 0. Thus all Gi coincide
P
with common rank t := rank(Gi ) = rank(Rii ) ≥ 1 satisfying t ≤ dim H1 . Since ρA3 = r−1
i=0 Rii
sums r positive semidefinite blocks with pairwise orthogonal supports of dimension t, we conclude
s = rank(ρA3 ) = rt, so r | s and dim H1 ≥ t = s/r.
(⇐) Conversely, if s = rt and dim H1 ≥ t, the normalized pure state
t−1
XX
1 r−1
|ψr,t ⟩ := √
|α⟩A1 ⊗ |i⟩A2 ⊗ |it + α⟩A3
rt i=0 α=0
(2)

(3)

(3)

(2)

satisfies rank(ρA2 ) = r, rank(ρA3 ) = rt = s, LL† = r12 t Ir2 , Z2 = 1t , Z2 = r21t2 , and S2 − S2 =
log r.

4

Arbitrary-Party Single-Party Contraction and Saturation

Generalizing the tripartite (q = 3) contraction and saturation theorems of [8, 9] to all q ≥ 3 and
n ≥ 2 shows that global single-party coarse-graining holds unconditionally even inside Jansma’s nonmonotone quadrant (q ≥ 4, n ≥ 3), with exact saturation characterized by complete factorization of
the complementary marginal.
Theorem 4.1 (Universal single-party contraction bound and exact saturation for all q ≥ 3, n ≥ 2).
Let q ≥ 3 and n ≥ 2 be integers, let |ψ⟩√∈ H1 ⊗ · · · ⊗ Hq be any normalized pure state, and fix any
Pk
party k ∈ {1, . . . , q}. Let |ψ⟩ = ra=1
λa |a⟩Ak ⊗ (V |a⟩)A\k be its Schmidt decomposition across
Ak | A\k , where λ1 , . . . , λrk > 0 are the positive eigenvalues of ρAk and V : Crk ,→ H\k is an
isometry (V † V = Irk ). Set M := nq−2 .
1. Exact contraction representation: Letting Λ := diag(λ1 , . . . , λrk )⊗M ≻ 0 and W :=
⊗M
(V † )⊗M T\k V ⊗M ∈ End((Crk )⊗M ), where T\k is the unitary replica shift on H\k
holding one
party in A\k unshifted and shifting the remaining q − 2 parties along the standard basis of
Znq−2 , one has

Zn(q) (A1 : · · · : Aq ) = Tr (ΛW )n ,
∥W ∥op ≤ 1.
(12)
(q)

2. Unconditional magnitude bound: Without assuming positivity of Zn ,
Zn(q) (A1 : · · · : Aq ) ≤ Tr(ρnAk )
(q)

In particular, the signed inequality Zn

q−2

≤ (Tr ρnAk )n

nq−2

.

(13)

holds unconditionally, and on the

(q)
(q)
positive domain Zn > 0 one has Sn (A1 : · · · : Aq ) ≥ max1≤k≤q Sn (Ak ). At q = 3, (13)
(3)
recovers the tripartite bound |Zn (A : B : C)| ≤ min{(Tr ρnA )n , (Tr ρnB )n , (Tr ρnC )n } of [8].

3. Exact complete-factorization saturation theorem: For any fixed party k ∈ {1, . . . , q},
q−2
(q)
equality holds in (13), i.e. |Zn (A1 : · · · : Aq )| = (Tr ρnAk )n , if and only if
ρA\k =

O

ρ Aj .

(14)

j̸=k
(q)

q−2

q−2

When (14) holds, Zn = +(Tr ρnAk )n
> 0 strictly, so the negative boundary −(Tr ρnAk )n
is never attained. At q = 3, merging a fixed pair (Aa , Ab ) saturates ψCG if and only if
I(Aa : Ab ) = 0 (recovering [9] and settling [4, Sec. 1.2] for all n ≥ 2).
9


Proof. By symmetry (Lemma 2.2(1)), set k = 1 and choose the gauge g2 = 0, g1 = e1 , and
q−2 with standard
gj = ej−1 (3 ≤ j ≤ q) in G = Zq−1
n , writing coordinates x = (x1 , y) ∈ Zn × Zn
q−2
basis e2 , . . . , eq−1 on the surviving hyperplane factor Zn .
Proof of (1). Slice G along x1 ∈ Zn into n hyperplanes Hx1 ∼
of cardinality M = nq−2 .
= Zq−2
n
Within each hyperplane Hx1 , party A2 is unshifted and parties A3 , . . . , Aq act via the unitary shift
N
(j)
⊗M
⊗M
T\1 := IA
⊗ qj=3 Σej−1 ∈ U(H\1
), while A1 shifts cyclically across hyperplanes (x1 7→ x1 + 1).
2
Pr1 √
Substituting |ψ⟩ = a=1 λa |a⟩A1 ⊗ (V |a⟩)A\1 into all nM copies and contracting internal A\1
legs inside a hyperplane yields the transfer operator Λ1/2 (V † )⊗M T\1 V ⊗M Λ1/2 = Λ1/2 W Λ1/2 .
(q)

Contracting A1 cyclically across x1 = 0, . . . , n − 1 gives Zn = Tr((Λ1/2 W Λ1/2 )n ) = Tr((ΛW )n )
(reversing orientation transposes ΛW and leaves the trace unchanged). Since V ⊗M is an isometry
and T\1 is unitary, ∥W ∥op ≤ 1.
Proof of (2). Let µ1 , . . . , µD and s1 ≥ · · · ≥ sD ≥ 0 (D = r1M ) be the eigenvalues and singular
values of ΛW , and let σ1 ≥ · · · ≥ σD > 0 be the eigenvalues of Λ ≻ 0. Since ΛW W † Λ ⪯ Λ2 ,
Courant–Fischer gives si (ΛW ) ≤ σi for every i. Combining this with Weyl’s power inequality
(Lemma A.1 in Appendix A) yields
Zn(q) =

D
X
i=1

µni ≤

D
X

|µi |n ≤

i=1

D
X

si (ΛW )n ≤

i=1

D
X

σin = Tr(Λn ) = Tr(ρnA1 )

M

.

(15)

i=1

Proof of (3). (⇒) Suppose equality holds throughout (15).
1. W is unitary. Since 0 ≤ si (ΛW ) ≤ σi and si (ΛW )n = σin (n ≥ 2), strict monotonicity
of t 7→ tn forces si (ΛW ) = σi for all i. Squaring and summing gives Tr(Λ2 (I − W W † )) = 0;
since Λ2 ≻ 0 and I − W W † ⪰ 0, we obtain W W † = I, so W is unitary.
P

P

2. ΛW is normal and [Λ, W ] = 0. Equality |µi |n = si (ΛW )n implies by Lemma A.1 that
ΛW is normal. Unitarity of W gives Λ2 = (ΛW )(ΛW )† = (ΛW )† (ΛW ) = W † Λ2 W , so
[W, Λ2 ] = 0 and hence [W, Λ] = 0 by uniqueness of the positive square root.
P

P

†
3. Shift invariance of ρ⊗M
A\1 . Let PS := V V project onto S := ran(V ) = supp(ρA\1 ). For

every u ∈ (Cr1 )⊗M , ∥PS⊗M T\1 V ⊗M u∥ = ∥W u∥ = ∥u∥ = ∥T\1 V ⊗M u∥, so T\1 PS⊗M = PS⊗M T\1 .
⊗M Λ(V † )⊗M and using W ΛW † = Λ, we obtain
Writing ρ⊗M
A\1 = V
†
†
⊗M
T\1 ρ⊗M
T\1 V ⊗M Λ(V † )⊗M T\1
PS⊗M = V ⊗M W ΛW † (V † )⊗M = ρ⊗M
A\1 T\1 = PS
A\1 .

(16)

4. Partial trace to the origin copy. Trace out all M − 1 copies in Zq−2
\ {0} from (16). On the
n
right-hand side we obtain ρA\1 . On the left-hand side, by (1), subsystem A2 at copy 0 comes
from copy 0, while each subsystem Aj (3 ≤ j ≤ q) at copy 0 comes from copy −ej−1 ∈ Zq−2
n .
Because n ≥ 2, the q − 1 elements 0, −e2 , . . . , −eq−1 ∈ Zq−2
are
pairwise
distinct,
so
the
n
⊗M
q − 1 subsystems residing at copy 0 originate from q − 1 independent tensor factors of ρA\1 .
Tracing out all other copies and subsystems yields ρA\1 = ρA2 ⊗ · · · ⊗ ρAq .
(⇐) Conversely, assume ρA\1 = qj=2 ρAj . Choosing minimal purifications |ϕj ⟩ ∈ Kj ⊗ Hj
N
of ρAj , uniqueness of purifications up to local isometry yields |ψ⟩ = (U1 ⊗ I\1 ) qj=2 |ϕj ⟩. By
local-isometry invariance and tensor-product multiplicativity across independent bipartite pairs,
N

Zn(q) (A1 : · · · : Aq ) =

q
Y

Zn(2) (Kj : Aj )

j=2

= Tr(ρnA\1 )

nq−2

=

q
Y

nq−2

Tr(ρnAj )

j=2

nq−2

nq−2

= Tr(ρnA1 )

At q = 3, ρBC = ρB ⊗ ρC ⇐⇒ I(B : C) = 0 by Klein’s inequality.
10

> 0.


Remark 4.2 (Universal GHZq strict deficit). For |GHZq ⟩ = √12 (|0⟩⊗q + |1⟩⊗q ), connectivity of Zq−1
n
(q)

forces Zn (|GHZq ⟩) = 21−n

q−1

q−2

, while (Tr ρnA1 )n

q−2

= 2(1−n)n

. Since (n − 1)nq−2 < nq−1 − 1 for
(q)

2−q

every q ≥ 3 and n ≥ 2, |GHZq ⟩ exhibits a universal strict deficit Sn − Sn (A1 ) = 1−n
n−1 log 2 > 0.

5

SU (3) Mechanism, Group-Algebra Loop Polynomials, and NonPositivity
(d)

For any integer d ≥ 2, let |ψasym ⟩ purify the antisymmetric Werner state on Cd ⊗ Cd :
X

1
(d)
|ψasym
⟩ := p
|i, j⟩ − |j, i⟩ AB ⊗ |{i, j}⟩C ,
d(d − 1) 1≤i<j≤d

(d)

ρAB =

1
(I 2 − SWAP). (17)
d(d − 1) d

(3)

At d = 3, |ψasym ⟩ is locally unitarily equivalent to the SU (3)-invariant three-qutrit state |ψasym ⟩ =
P3
(3)
(3)
√1
i,j,k=1 εijk |i, j, k⟩ABC , on which Z4 < 0 and Z3 = 0 were reported in [10, 7]. The following
6
(3)

theorem establishes the SU (3) × Z3 spectral mechanism behind Z3 = 0, derives the Z[Sn ] groupalgebra expansion for Pn (d), and exhibits computer-assisted exact integer negative witnesses through
n = 9.
Theorem 5.1 (SU (3) mechanism, Z[Sn ] loop polynomials, and negative witnesses for n ≤ 9). For
2
(3)
(d)
every integer n ≥ 2 and d ≥ 2, define Pn (d) := (d(d − 1))n Zn (|ψasym ⟩).
1. Loop polynomial, transfer matrix, and Z[Sn ] group-algebra expansion:
Pn (d) =

(−1)|S| dcyc(σS ) = Tr(Tnn ) =

X
S⊆Z2n

n
X
k=0

n
k

!
X

[π]B k d n−k+cyc(π) ∈ Z[d],


(18)

π∈Sn

where σS ∈ S2n2 is the permutation on the 2n2 directed (A, B)-ports {(t, x, y) : t ∈ {A, B},
(x, y) ∈ Z2n } obtained by applying the local species swap A ↔ B at each site (x, y) ∈ S followed
by the lattice step (A, x, y) 7→ (A, x + 1, y) and (B, x, y) 7→ (B, x, y + 1), and Tn = dI + B
P
acts on (Cd )⊗n via B := ∅̸=S⊆{0,...,n−1} (−1)|S| CS ∈ Z[Sn ], where for S = {y1 < · · · < yk }
the cycle operator CS sends |a0 , . . . , an−1 ⟩ to the product vector whose site-ym index receives
aym+1 (m ∈ Zk , leaving sites outside S fixed). Equivalently,
(Tn )a,a′ = Tr K(a0 , a′0 )K(a1 , a′1 ) · · · K(an−1 , a′n−1 ) ,

(19)


with K(a, a′ )b,b′ := δa,a′ δb,b′ − δa,b′ δb,a′ .
2. SU (3) × Z3 diagonalization of T3 : At d = 3, n = 3, T3 commutes with the diagonal SU (3)
action and the cyclic shift C|a0 a1 a2 ⟩ = |a1 a2 a0 ⟩. On (C3 )⊗3 ∼
= 10 ⊕ 8+ ⊕ 8− ⊕ 1 (with
±1
±2πi/3
C|8± = ω = e
),
λ10 = 2,

λ8+ = e−iπ/3 ,

λ1 = −4,

λ8− = e+iπ/3 ,

(20)

giving Tr(T3 ) = 24, Tr(T32 ) = 48, and P3 (3) = Tr(T33 ) = 80 − 64 − 16 = 0.
3. Exact loop polynomials and computer-assisted negative witnesses for n ∈ {4, . . . , 9}:
P2 (d) = d4 − 4d3 + 7d2 − 4d = d(d − 1)(d2 − 3d + 4),

(21)

P3 (d) = d − 9d + 45d − 139d + 210d − 108d = d(d − 1)(d − 3)(d − 5d + 22d − 36),
(22)
6

5

4

3

2

3

2

P4 (d) = d8 − 16d7 + 156d6 − 1152d5 + 6187d4 − 18800d3 + 26424d2 − 12800d.

11

(23)


In particular, P2 (d) > 0 for all d ≥ 2, and d = 3 is the unique root of P3 (d) in Z≥2 . Exact
computer-assisted integer evaluation of (18)–(19) yields:

P6 (3) = 2 533 680 > 0,

35
< 0,
58773123072
443
(3)
(3)
Z5 (|ψasym
⟩) = −
< 0,
592297667290202112
P6 (5) = −9 852 936 560 < 0,

P7 (3) = 373 932 096 > 0,

P7 (4) = −78 439 540 608 < 0,

(27)

P8 (3) = 5 175 875 808 > 0,

P8 (7) = −4 365 479 508 954 400 704 < 0,
73 318 696 624 368
(3)
(3)
Z9 (|ψasym
⟩) = −
< 0.
681

(28)

(3)

P4 (3) = −1680 < 0,

(3)
Z4 (|ψasym
⟩) = −

P5 (3) = −21264 < 0,

P9 (3) = −73 318 696 624 368 < 0,

(24)
(25)
(26)

(29)

Proof. Proof of (1). Holding party C unshifted traces out C within each of the n2 copies (x, y) ∈
2
(A)
(B)
Z2n , giving Pn (d) = Tr((I − SWAP)⊗n Σ(1,0) Σ(0,1) ). Expanding over S ⊆ Z2n yields the first
equality in (18). Writing ⟨a, b|I − SWAP|a′ , b′ ⟩ = K(a, a′ )b,b′ with K(a, a) = Id − |a⟩⟨a| and
K(a, a′ ) = −|a′ ⟩⟨a| (a ̸= a′ ), summing over B along row x with periodic shift along y yields the
row transfer matrix (Tn )a,a′ of (19) (up to y 7→ −y, which transposes Tn and preserves spec(Tn )
and Tr(Tnn )), so Pn (d) = Tr(Tnn ). Expanding the trace (19) over subsets S ⊆ {0, . . . , n − 1}
where the −|a′y ⟩⟨ay | term of K(ay , a′y ) = δay ,a′y Id − |a′y ⟩⟨ay | is selected: for S = ∅, the trace
Q
evaluates to Tr(Id ) y δay ,a′y = (dI)a,a′ ; for S = {y1 < · · · < yk } ̸= ∅, the ordered matrix product


 Qk
Q
Qk
′
|S| Q
contributes (−1)|S| y∈S
=
/ δay ,a′y Tr
m=1 |aym ⟩⟨aym | = (−1)
y ∈S
/ δay ,a′y
m=1 δaym ,a′y
m+1

(−1)|S| ⟨a|CS |a′ ⟩. Hence Tn = dI + B holds
entrywise in the permutation representation of Z[Sn ] on

P
(Cd )⊗n . Expanding (dI + B)n = nk=0 nk dn−k B k and using Tr(Cd )⊗n (π) = dcyc(π) yields the third
equality in (18).
Proof of (2). Set d = 3, n = 3. Since (U ⊗ U )(I − SWAP)(U † ⊗ U † ) = I − SWAP for
all U ∈ SU (3), T3 commutes with U ⊗3 and with C|a0 a1 a2 ⟩ = |a1 a2 a0 ⟩. Under SU (3) × Z3 ,
(C3 )⊗3 ∼
= 10 ⊕ 8+ ⊕ 8− ⊕ 1 into four pairwise non-isomorphic irreps; by Schur’s Lemma T3 acts as
a scalar on each:
• Sector 10 (|000⟩): If a′y =
̸ 0, then K(0, a′y ) = −|a′y ⟩⟨0| has bra factor ⟨0|, annihilated on
the right both by K(0, 0) = diag(0, 1, 1) and by every K(0, a′′ ) = −|a′′ ⟩⟨0| (a′′ ̸= 0). Thus
(T3 )(0,0,0),a′ = 0 unless a′ = (0, 0, 0), where Tr(K(0, 0)3 ) = 2, giving λ10 = 2.
• Sector 1 (|ε⟩ =

π∈S3 sgn(π)|π(0)π(1)π(2)⟩): Evaluating

P

⟨012|T3 |ε⟩ =

X

sgn(π) Tr K(0, π(0))K(1, π(1))K(2, π(2))


π∈S3

term by term: π = (0, 1, 2) gives 0; each of the three transpositions (sgn = −1) gives +1 inside
the trace (for instance, Tr(K(0, 1)K(1, 0)K(2, 2)) = 1), contributing −3 in total; π = (1, 2, 0)
vanishes because ⟨0|2⟩ = 0; and π = (2, 0, 1) gives (−1)3 ⟨0|0⟩⟨1|1⟩⟨2|2⟩ = −1. Summing gives
λ1 = −4.
• Sectors 8± (|v± ⟩ = |001⟩ + ω ∓1 |010⟩ + ω ∓2 |100⟩, with C|v± ⟩ = ω ±1 |v± ⟩): Computing
⟨001|T3 |v± ⟩:
(T3 )(0,0,1),(0,0,1) = Tr(K(0, 0)2 K(1, 1)) = 1, (T3 )(0,0,1),(0,1,0) = Tr(diag(0, 1, 1)|1⟩⟨1|) = 1,
and (T3 )(0,0,1),(1,0,0) = ⟨0| diag(0, 1, 1)|0⟩ = 0. Hence λ8+ = 1 + ω −1 = e−iπ/3 and λ8− =
1 + ω = e+iπ/3 .
Since (e±iπ/3 )3 = −1, Tr(T33 ) = 10 · 8 + 1 · (−64) + 16 · (−1) = 0 (and Tr(T3 ) = 24, Tr(T32 ) = 48,
with minimal polynomial (T3 − 2I)(T3 + 4I)(T32 − T3 + I) = 0).
12


Proof of (3). Exact computer-assisted subset enumeration (16, 512, 65536 subsets of Z2n ), exact
Z[Sn ] orbit-compressed evaluation of (18) through n = 8, and exact S3 -weight-block, Z9 -orbit
transfer-matrix evaluation of Tr(T99 ) (certified in scripts/verify_zero_float.py) yield (21)–
(29), with P2 (3)–P6 (3) additionally cross-checked by direct integer matrix powers Tr(Tnn ). Since
d2 − 3d + 4 = (d − 2)2 + d > 0 for d ≥ 2, P2 (d) > 0 for all d ≥ 2. In (22), d3 − 5d2 + 22d − 36 equals
−4 at d = 2 (giving P3 (2) = 8 > 0) and (d − 4)(d2 − d + 18) + 36 ≥ 36 > 0 for d ≥ 4, proving
analytically that d = 3 is the unique root of P3 (d) in Z≥2 .
Corollary 5.2 (All-q failure of universal strict positivity for 3 ≤ n ≤ 9). For every q ≥ 3:
1. Existence of strictly negative pure-state witnesses for all q ≥ 3 at odd n ∈ {5, 7, 9}:
Since 5q−3 , 7q−3 , and 9q−3 are odd, Lemma 2.2(3) preserves strict negativity of (25), (27),
and (29):
(dn )
Zn(q) |ψasym
⟩ ⊗ |0⟩⊗(q−3) < 0

for (n, dn ) ∈ {(5, 3), (7, 4), (9, 3)}.


2. Existence of exact zero witnesses for every q ≥ 3 and every n ∈ {3, . . . , 9}: For
(q)
(3)
n = 3, Z3 (|ψasym ⟩ ⊗ |0⟩⊗(q−3) ) = 0. For each n ∈ {4, 5, 6, 7, 8, 9}, choose d ∈ {3, 3, 5, 4, 7, 3}
(3)
(d)
respectively so that Zn (|ψasym ⟩) < 0. Choose the product vector |ϕ0 ⟩ := |1, 1⟩AB ⊗ |{1, 2}⟩C ,
(d)
(d)
which is orthogonal to |ψasym ⟩ (since |ψasym ⟩ has no i = j terms). The continuous normalized
(d)
(3)
(3)
family |ψ(t)⟩ := cos t |ϕ0 ⟩ + sin t |ψasym ⟩ satisfies Zn (|ψ(0)⟩) = 1 > 0 and Zn (|ψ(π/2)⟩) < 0.
By reality (Lemma 2.2(2)) and the Intermediate Value Theorem, there exists t∗ ∈ (0, π/2)
(3)
with Zn (|ψ(t∗ )⟩) = 0; appending q − 3 product ancillas via Lemma 2.2(3) yields
q−3

Zn(q) |ψ(t∗ )⟩ ⊗ |0⟩⊗(q−3) = 0n


= 0.

(q)

Thus universal strict positivity (Zn > 0 for all nonzero pure states) fails at every (q, n) with q ≥ 3
and 3 ≤ n ≤ 9.
Remark 5.3 (Spectral non-symmetry and sign changes). At n = 2, T2 is real symmetric
(T2 = T2T , with SU (3) decomposition 3 ⊗ 3 = 6 ⊕ 3 and spectrum {2[×6] , 0[×3] }, giving P2 (3) =
24 > 0). For n ≥ 3, the chiral cyclic shift breaks reflection symmetry (Tn ̸= TnT ), which
permits negative and complex eigenvalues whose powers cancel or turn negative at (d, n) =
(3, 3), (3, 4), (3, 5), (5, 6), (4, 7), (7, 8), (3, 9), while still allowing positive values such as P6 (3) =
2 533 680, P7 (3) = 373 932 096, and P8 (3) = 5 175 875 808. Corollary 5.2 establishes the existence of
non-positive pure-state witnesses, not negativity for generic states.

6

Complete Monotonicity Phase Diagram and Verification Scope

Assembling Theorems 3.1–5.1 and Corollary 5.2 with Jansma [11] completes the monotonicity
classification across all (q, n) ∈ Z2≥2 .
Theorem 6.1 (Complete monotonicity phase diagram and positivity boundary). Partition {(q, n) ∈
Z2 : q ≥ 2, n ≥ 2} into three mutually disjoint regimes:
(q)

1. Rényi-2 regime (n = 2, all q ≥ 2): Universal strict positivity Z2 > 0 and full partition(2)
lattice monotonicity (ψCG, ρCG, ρPT) hold. For q = 2, S2 is the bipartite Rényi-2 entropy;
for every q ≥ 3, the merging deficit equals 22−q S2 (σcut ) ≤ min(log rq−1 , log rq ) (Theorem 3.1).
2. Bipartite and tripartite regime (q ∈ {2, 3}, all n ≥ 3): Full coarse-graining monotonicity
holds unconditionally in both magnitude and signed form: for every q = 3 state and every fixed
(3)
(3)
merge (Aa , Ab ) with complementary party Ac , |Zn | ≤ (Tr ρnAc )n (implying Zn ≤ (Tr ρnAc )n ,
(3)

and Sn

(3)

≥ Sn (Ac ) on Zn

(3)

> 0), with equality |Zn | = (Tr ρnAc )n iff I(Aa : Ab ) = 0;
13


(3)

consequently |Zn | = mink (Tr ρnAk )n iff at least one pair of parties has vanishing mutual
information (Theorem 4.1; cf. [8, 9]). Within this regime, q = 2 satisfies strict positivity
universally, whereas at q = 3 universal strict positivity fails for 3 ≤ n ≤ 9 (Theorem 5.1,
Corollary 5.2), with the general all-n question for n ≥ 10 left unresolved.
3. Higher-partite, higher-Rényi regime (q ≥ 4, all n ≥ 3): Step-by-step merging monotonicity ψCG fails (even on the positive domain [11]), yet global single-party coarse-graining
q−2
(q)
|Zn | ≤ (Tr ρnAk )n
still holds universally with exact complete-factorization saturation
N
ρ
ρA\k =
(Theorem
4.1). Universal strict positivity fails for every q ≥ 4 and
A
j̸=k
j
3 ≤ n ≤ 9 (Corollary 5.2, with strictly negative witnesses at n ∈ {5, 7, 9}), with the general
all-n question for n ≥ 10 left unresolved.
Proof. Disjointness and exhaustiveness of {n = 2}, {n ≥ 3, q ∈ {2, 3}}, and {n ≥ 3, q ≥ 4} on
Z2≥2 are immediate. All monotonicity and saturation claims follow from Theorems 3.1 and 4.1
together with [11]; all positivity and non-positivity claims follow from Theorems 3.1, 5.1, and
Corollary 5.2.
Example 6.2 (Exact rational certification of Jansma’s (q = 4, n = 3) violation). For Jansma’s
explicit four-qubit pure state [11, Eq. (29)],

1
|ψJ ⟩ := √
4|0000⟩ + 2|1100⟩ + |0110⟩ − |1010⟩ + |0101⟩ + |1001⟩ ABCD ,
24
(3)

(4)

exact sparse integer slice transfer-matrix contraction of Z3 (A : B : CD) = M3 /249 and Z3 (A :
B : C : D) = F3 /2427 yields
(3)

M3 = 74 154 009 600,

Z3 (A : B : CD) =

F3 = 413 833 500 221 328 884 576 897 887 174 656,

894 025
,
31 850 496

F3 − M33 = 6 074 161 251 151 761 678 093 151 174 656 > 0,
giving

(4)

Z3 (A : B : C : D)
3
(3)
Z3 (A : B : CD)
(3)

=

2 104 866 028 957 768 171 065 764 807
> 1,
2 073 971 247 203 456 232 192 000 000

(4)

1
and hence S3 − S3 = 18
log(F3 /M33 ) ≈ 8.215 × 10−4 > 0, matching [11] to all reported digits.

6.1

Honest Scope of Symbolic, Numerical, and Formal Verification

The companion MIT-licensed repository (https://github.com/lluiseriksson/renyi-multien
tropy-phase-diagram-lean4, release tag v1.0.0) provides three verification layers, whose exact
scope and limitations are summarized in Table 3:
1. Analytical proofs (Sections 3–6 and Appendix A): Theorems 3.1, 4.1, 5.1(1)–(2), and
6.1, Proposition 3.2, and the reduction in Corollary 5.2 are proved analytically for arbitrary
finite-dimensional complex Hilbert spaces, using standard inputs (Schur triangularization,
exterior-power norm bounds, purification uniqueness, SU (3)×Z3 representation decomposition,
Klein’s inequality, and the Intermediate Value Theorem). The exact integer evaluations
P4 (3) through P9 (3) in Theorem 5.1(3) (used as inputs to Corollary 5.2) and the concrete
witness values in Example 6.2 are computer-assisted exact integer calculations certified in
scripts/verify_zero_float.py.
2. Zero-float exact integer/rational verifier (scripts/verify_zero_float.py): Audited
at AST=(0,0,0,0) (zero float literals, zero float() calls, zero floating-point library imports, and zero Python / division operators). It performs computer-assisted exact integer/rational checks on concrete finite-dimensional witnesses (not general operator theory or
14


(3)

(4)

Weyl normality), including independent direct contractions of both Z2 and Z2 against
2 ) on |C ⟩ and |ψ
T
Tr(Mcut ) and Tr(Mcut
4
gen ⟩, pivoted rational LDL verification of Mcut ⪰ 0
and I − W T W ⪰ 0, exact Z[Sn ] and transfer-matrix computations of P2 –P8 and P9 (3), and
Jansma’s Example 6.2. A companion pytest -W error suite (tests/test_adversarial.py,
12 collected tests across 8 test functions) combines certificate consistency checks with independent numerical tests on complex Haar-random states (q = 4, 5 at n = 2 and q = 3 at
n = 2, 3, 4, tolerances rtol=1e-11 to 1e-12 and atol=1e-10 to 1e-12) and 15 seeded local
complex perturbations around |ψasym ⟩.
3. Pure-Init Lean 4.36.0 library (lean/MultiEntropy/): Builds with lake build –wfail,
zero sorry, zero native_decide, and zero Classical.choice across all 47 public theorem
declarations in the five modules (100% audited in AuditAxioms.lean to depend only on
{propext, Quot.sound} or no axioms). Crucially, the Lean library formalizes finite integerlist algebraic inequalities, exact polynomial factorizations of P2 , P3 over Z, Eisenstein-ring
Z[ζ] trace cancellation, divisibility arithmetic, odd-power sign preservation applied to supplied
integer witnesses, the three-valued audit-range partition, and exact integer witness inequalities;
it does not formalize general complex Hilbert-space tensor networks, non-rational spectra, or
matrix-theoretic Weyl normality, all of which are proved analytically in the text.

7

Discussion and Open Questions

Our classification sharpens three concrete open problems:
1. Positivity at arbitrarily large replica order (n ≥ 10): Corollary 5.2 refutes universal
strict positivity for every q ≥ 3 and 3 ≤ n ≤ 9, while P6 (3), P7 (3), P8 (3) > 0 show that
(d)
varying local dimension d in |ψasym ⟩ is essential. Whether non-positive pure-state witnesses
exist for every integer n ≥ 10 (and whether strict negativity holds at (q ≥ 4, n = 4) and all
even n ≥ 6) remains an open general problem.
(3)

2. Global non-negativity of Z3 : Fifteen seeded local complex perturbations around |ψasym ⟩
(in tests/test_adversarial.py) remained non-negative at n = 3. Deciding whether
(3)
Z3 (|ψ⟩) ≥ 0 holds for all tripartite pure states or admits a strictly negative witness at larger
local dimension remains open.
3. Von Neumann limit n → 1 and higher-q divisibility: Integer replica samples alone do
not determine a unique analytic continuation n → 1, though zeros and negative values across
3 ≤ n ≤ 9 obstruct naive real-logarithmic interpolation on antisymmetric states. Whether a
(q)
well-posed von Neumann multi-entropy S1 satisfies ψCG for q ≥ 4 remains open, as does
characterizing upper-bound attainment for unequal local ranks (rq−1 , rq ) at q ≥ 4.

A

Weyl’s Power Inequality and Normality Criterion

Using standard Schur triangularization and exterior-power norm bounds, we record the exact
equality criterion needed in Theorem 4.1.
Lemma A.1 (Weyl’s power inequality and exact normality criterion). Let X ∈ MD (C) have
eigenvalues µ1 , . . . , µD ordered by |µ1 | ≥ · · · ≥ |µD | and singular values s1 ≥ · · · ≥ sD ≥ 0. For
every real exponent p ≥ 2 (in particular every integer n ≥ 2),
D
X

|µi |p ≤

i=1

D
X
p

si ,

i=1

with equality if and only if X is normal (X † X = XX † ).
15

(30)


Proof. If X is normal, then X is unitarily diagonalizable, so |µi | = si for all i and (30) is an
equality.
Conversely, apply Schur unitary triangularization to write X = U (D0 + N0 )U † , with diagonal
D0 = diag(µ1 , . . . , µD ) and strictly upper triangular N0 . Taking squared Frobenius norms yields
Schur’s identity
D
X

s2i = ∥X∥2F =

i=1

D
X

|µi |2 + ∥N0 ∥2F ,

(31)

i=1

|µi |2 = s2i ⇐⇒ ∥N0 ∥2F =
which immediately proves (30) and the equality criterion for p = 2:
0 ⇐⇒ N0 = 0 ⇐⇒ X is normal.
Now let p > 2. Let r ∈ {0, 1, . . . , D} be the number of nonzero eigenvalues of X. If r = 0 (X
P
P
nilpotent), then |µi |p = 0 ≤ spi trivially, with equality iff si = 0 for all i, i.e. X = 0, which
is normal. Assume therefore r ≥ 1. By Weyl’s multiplicative inequality (from spectral radius ≤
operator norm on Λk X),
P

k
Y

|µi | ≤

i=1

k
Y

P

(k = 1, . . . , D).

si

(32)

i=1

Evaluating (32) at k = r gives ri=1 si ≥ ri=1 |µi | > 0, so s1 ≥ · · · ≥ sr > 0. Setting ai :=
log(|µi |2 ) and bi := log(s2i ) for 1 ≤ i ≤ r, both sequences are non-increasing and (32) gives
P
Ak := ki=1 (bi − ai ) ≥ 0 for 1 ≤ k ≤ r (with A0 := 0). Let f (t) := eαt with α := p/2 > 1,
which is strictly convex with strictly increasing derivative f ′ (t) = αeαt > 0. By convexity,
f (bi ) − f (ai ) ≥ f ′ (ai )(bi − ai ) with strict inequality whenever ai ̸= bi . Summing by parts yields
Q

r
X
i=1

spi − |µi |p =


Q

r
X

f (bi ) − f (ai ) ≥


i=1

= f ′ (ar )Ar +

r
X

f ′ (ai )(bi − ai )

i=1
r−1
X

f ′ (ak ) − f ′ (ak+1 ) Ak ≥ 0.


(33)

k=1

Adding j=r+1 spj ≥ 0 establishes (30). If equality holds for p > 2, then sj = 0 for all j > r, and
the first inequality in (33) must be an equality for every 1 ≤ i ≤ r; strict convexity of f forces
ai = bi , i.e. |µi | = si for all 1 ≤ i ≤ D. Substituting into (31) yields ∥N0 ∥2F = 0, so X is normal.
PD

B

Explicit Benchmark Witnesses and Artifact Correspondence

To make all benchmark certificates self-contained, we record the explicit normalized state vectors
for the non-stabilizer and divisibility witnesses appearing in Table 2:

1
3|0000⟩ − 2|0101⟩ + |1010⟩ + 4|1111⟩ + |0011⟩ − |1001⟩ ABCD ,
|ψgen ⟩ = √
32

1
|ψstar ⟩ = √
2|000⟩ + 2|101⟩ + |210⟩ + |311⟩ ABC (C4 ⊗C2 ⊗C2 , I(B : C) = 0),
10
1 X
2
1 X
|ψ2,3 ⟩ = √
|α⟩A |i⟩B |3i + α⟩C
6 i=0 α=0

(C3 ⊗C2 ⊗C6 , rB = 2, rC = 6).

References
[1] A. Gadde, V. Krishna, and T. Sharma, New multipartite entanglement measure and its
holographic dual, Phys. Rev. D 106 (2022) 126001, arXiv:2206.09723.
[2] G. Penington, M. Walter, and F. Witteveen, Fun with replicas: tripartitions in tensor
networks and gravity, JHEP 05 (2023) 008, arXiv:2211.16045.
16


Table 2: Exact zero-float rational and integer certificates (scripts/verify_zero_float.py,
AST=(0,0,0,0)).
Witness

Params

Exact Value(s)

Certified Property

|0000⟩

q = 4, n = 2

Lower bound sharp (rank Mcut = 1)

|00⟩AB |Φ+ ⟩CD

q = 4, n = 2

|C4 ⟩ (C–A–B–D)

q = 4, n = 2

|ψgen ⟩

q = 4, n = 2

|ψ2,3 ⟩ (r = 2, s = 6)

q = 3, n = 2

(3)
(4)
Z2 = 1, Z2 = 1
(3)
(4)
Z2 = 1, Z2 = 1/16
(3)
(4)
Z2 = 1/16, Z2 = 1/512
(3)
(4)
3015
Z2 = 32768 , Z2 = 11601541
231
(2)
(3)
Z2 = 1/3, Z2 = 1/36
(3)
(3)
289
, Z3 = 2197
Z2 = 2500
106
(3)
(3)
1
1
Z2 = 8 , Z3 = 256

|ψstar ⟩ (I(B : C) = 0) q = 3, n = 2, 3
|GHZ3 ⟩

q = 3, n = 2, 3

Upper bound sharp (rank Mcut = 16)
I(C : D) = 0, rank Mcut = 2, direct check
Mcut ⪰ 0 (LDLT ), direct check
1
Exact LLT = 12
I4 , ∆S2 = log 2
(3)

n
Exact saturation Zn = (Tr ρn
A)

Strict deficit vs. ( 12 )2 , ( 14 )3

(3)

q = 3, n = 2, 3, 4 P2 = 24, P3 = 0, P4 = −1680

(3)

q ≥ 3, n = 5

(d)

P5 (3) = −21264, Z5 < 0

|ψasym ⟩

q = 3, n = 6

P6 (3) = 2533680, P6 (5) = −9852936560

(4)

q ≥ 3, n = 7

(7)

P7 (4) = −78439540608, Z7 < 0

|ψasym ⟩

q = 3, n = 8

P8 (3) > 0, P8 (7) = −4365479508954400704 Negative at d = 7; zero for all q ≥ 3

(3)

q ≥ 3, n = 9
q = 4, n = 3

P9 (3) = −73318696624368, Z9 < 0
M3 = 74154009600, F3 > M33

|ψasym ⟩
|ψasym ⟩|0⟩⊗(q−3)
|ψasym ⟩|0⟩⊗(q−3)
|ψasym ⟩|0⟩⊗(q−3)
|ψJ ⟩ [11]

Exact zero (n = 3), negative (n = 4)

(q)

Strictly negative for all q ≥ 3
(q)

(q)

Positive at d = 3, negative at d = 5
Strictly negative for all q ≥ 3
Strictly negative for all q ≥ 3
Exact rational ψCG violation

Table 3: Theorem-to-artifact correspondence separating analytical proofs, concrete exact-Q/Z
witness checks, and pure-Init Lean 4.36.0 integer-algebra declarations (47/47 public theorems
audited).
Result

Analytical Proof

Exact Python (AST=(0,0,0,0))

Lean 4.36.0 (MultiEntropy)

(4)

Thm. 3.1, Prop. 3.2 Sec. 3 (q ≥ 3)
verify_theorem1 (Z2 , LDLT ) Theorem1_Renyi2 (Z-spec, certs)
Thm. 4.1, Lem. A.1 Sec. 4, App. A
verify_theorem2 (I −W T W ⪰ 0) Theorem2_Contraction (Z-pow, GHZq )
Thm. 5.1, Cor. 5.2 Sec. 5 (SU (3), Z[Sn ]) verify_theorem3 (P2 –P8 , P9 (3)) Theorem3_NonPositivity (Z[ζ], 5k , 7k , 9k )
Thm. 6.1, Ex. 6.2
Sec. 6
verify_jansma_q4_n3 (F3 > M33 ) Theorem4_PhaseDiagram (3-way range)

[3] A. Gadde, V. Krishna, and T. Sharma, Towards classification of holographic multi-partite
entanglement measures, preprint arXiv:2304.06082 (2023).
[4] A. Gadde, S. Jain, V. Krishna, H. Kulkarni, and T. Sharma, Monotonicity conjecture for
multi-party entanglement. Part I, JHEP 02 (2024) 025, arXiv:2308.16247.
[5] A. Gadde, S. Jain, and H. Kulkarni, Multi-partite entanglement monotones, SciPost Phys. 20
(2026) 086, arXiv:2406.17447.
[6] B. Czech, Y. Feng, J. Harper, and X.-X. Ju, A group theoretic calculation of multi-invariants
of some stabilizer states, preprint arXiv:2610.27098 (October 2026).
[7] K. Tasuki, Rényi multi-entropy from Riemann surfaces, preprint arXiv:2611.34715v2
(November 2026).
[8] TrureTuring Library (The Omega Institute), Tripartite replica coarse graining,
https://the-omega-institute.github.io/trureturing-mdbook/Blueprint/D5/S3/Qu
antum/Information/MultiEntropy/TripartiteReplicaCoarseGraining.html (November
28, 2026).
[9] TrureTuring Library (The Omega Institute), Saturation of tripartite replica coarse graining,
https://the-omega-institute.github.io/trureturing-mdbook/Blueprint/D5/S3/Qu
antum/Information/MultiEntropy/TripartiteReplicaSaturation.html (November 29,
2026).
[10] TrureTuring Library (The Omega Institute), Exact positivity refutation for multi-entropy,
https://the-omega-institute.github.io/trureturing-mdbook/Problems/gadde-jai
n-krishna-kulkarni-sharma-2023-multi-entropy-positivity.html (2026).
17


[11] A. Jansma, The monotonicity conjecture for multi-party entanglement is false, preprint
arXiv:2612.25622 (December 15, 2026).

18

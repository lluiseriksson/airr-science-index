# Exact Rank-Width, Universal Lower Bounds, and Certified Preparation Circuits for the [[23, 1, 7]]_2 Quantum Golay State

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-08JXTCTVG899DR0P/](https://airr.science/papers/ARR-2026-08JXTCTVG899DR0P/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-08JXTCTVG899DR0P/ARR-2026-08JXTCTVG899DR0P-v1.pdf](https://airr.science/papers/ARR-2026-08JXTCTVG899DR0P/ARR-2026-08JXTCTVG899DR0P-v1.pdf)
- **AIRR Identifier:** `ARR-2026-08JXTCTVG899DR0P` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematics and Formal Verification, Formal verification
- **Keywords:** mathematics, exact rational verification, Lean 4, polymathc117
- **AIRR-RATING-1.4 Screening:** 5.20/10 (5★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202608jxtctvg899dr0p.v1](https://n2t.net/ark:/77985/a1arr202608jxtctvg899dr0p.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Rank-Width, Universal Lower Bounds, and Certified Preparation Circuits for the [[23, 1, 7]]_2 Quantum Golay State. AIRR.SCIENCE, ARR-2026-08JXTCTVG899DR0P (v1). https://airr.science/papers/ARR-2026-08JXTCTVG899DR0P/

```bibtex
@article{arr_2026_08jxtctvg899dr0p,
  author  = {Lluis Eriksson},
  title   = {{Exact Rank-Width, Universal Lower Bounds, and Certified Preparation Circuits for the [[23, 1, 7]]_2 Quantum Golay State}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-08JXTCTVG899DR0P (v1)},
  url     = {https://airr.science/papers/ARR-2026-08JXTCTVG899DR0P/},
}
```

## Abstract

Preparing the logical zero state 0_G = 2^-11/2 _c C_23^ c of the [[23, 1, 7]]_2 Steane--Golay quantum error-correcting code with minimal two-qubit gate count and depth is a canonical benchmark in Clifford circuit synthesis (QIQCOP Zoo op\_c847b635f53b0812; Open Quantum Problems A50). Following rapid 2025--2026 progress in upper bounds culminating in G\"ulebay's (43, 6) and (45, 5) pure-CNOT circuits (December~7, 2026) and Ye's Clifford depth-4 impossibility proof g_G(4) = (December~16, 2026), two fundamental lower-bound questions remained open: what unconditional two-qubit gate lower bound governs general Clifford circuits (not restricted to Hadamard-then-CNOT circuits, and even allowing ancillas and measurements), and what depth lower bound holds for arbitrary non-Clifford U(4) circuits? We establish three unconditional results. First, using Plotkin double-counting on shortened subcodes of C_23 and C_23^ together with explicit attaining subsets on the connected 77-edge local-Clifford-equivalent bipartite graph G_0, we determine the exact minimum cut-rank spectrum E_ (s) = (1, 2, 3, 4, 5, 6, 6, 6, 7, 8, 8) for s = 1,, 11. Pairing the balanced-edge lemma for subcubic trees with an explicit 43-edge Steiner-trio decomposition 23 = 8 + 8 + 7, we prove that the rank-width of 0_G is exactly r(0_G) = (G_0) = 6. By Theorem~7 of Kumabe, Mori, and Yoshimura (Quantum 10, 2165, 2026), every Clifford preparation of 0_G---allowing arbitrary intermediate single-qubit Cliffords, arbitrary ancillas, and adaptive measurements---requires at least 23 + 6 - 2 = 27 two-qubit gates. Second, by combining the parity of n = 23 with the 6-uniformity of 0_G, we prove that no depth-3 circuit of arbitrary U(4) two-qubit gates and U(2) single-qubit unitaries can prepare 0_G from any product state, establishing g_G^univ(3) = and D_ ^univ(0_G) \4, 5\. Third, we present and formally certify in pure

## Full Text

AIRR.SCIENCE · ARR-2026-08JXTCTVG899DR0P v1 [Mathematics] 19 Dec 2026

Exact Rank-Width, Universal Lower Bounds, and Certified
Preparation Circuits for the [[23, 1, 7]]2 Quantum Golay State
Lluis Eriksson
December 2026

Abstract
P
Preparing the logical zero state |0G ⟩ = 2−11/2 c∈C ⊥ |c⟩ of the [[23, 1, 7]]2 Steane–Golay
23
quantum error-correcting code with minimal two-qubit gate count and depth is a canonical
benchmark in Clifford circuit synthesis (QIQCOP Zoo op_c847b635f53b0812; Open Quantum
Problems A50). Following rapid 2025–2026 progress in upper bounds culminating in Gülebay’s
(43, 6) and (45, 5) pure-CNOT circuits (December 7, 2026) and Ye’s Clifford depth-4 impossibility proof gG (4) = ∞ (December 16, 2026), two fundamental lower-bound questions remained
open: what unconditional two-qubit gate lower bound governs general Clifford circuits (not
restricted to Hadamard-then-CNOT circuits, and even allowing ancillas and measurements),
and what depth lower bound holds for arbitrary non-Clifford U (4) circuits?
We establish three unconditional results. First, using Plotkin double-counting on shortened
⊥
subcodes of C23 and C23
together with explicit attaining subsets on the connected 77-edge localClifford-equivalent bipartite graph G0 , we determine the exact minimum cut-rank spectrum
Emin (s) = (1, 2, 3, 4, 5, 6, 6, 6, 7, 8, 8) for s = 1, . . . , 11. Pairing the balanced-edge lemma for
subcubic trees with an explicit 43-edge Steiner-trio decomposition 23 = 8 + 8 + 7, we prove that
the rank-width of |0G ⟩ is exactly r(|0G ⟩) = rw(G0 ) = 6. By Theorem 7 of Kumabe, Mori, and
Yoshimura (Quantum 10, 2165, 2026), every Clifford preparation of |0G ⟩—allowing arbitrary
intermediate single-qubit Cliffords, arbitrary ancillas, and adaptive measurements—requires
at least 23 + 6 − 2 = 27 two-qubit gates. Second, by combining the parity of n = 23 with
the 6-uniformity of |0G ⟩, we prove that no depth-3 circuit of arbitrary U (4) two-qubit
gates and U (2) single-qubit unitaries can prepare |0G ⟩ from any product state, establishing
univ
univ
(3) = ∞ and Dmin
(|0G ⟩) ∈ {4, 5}. Third, we present and formally certify in pure-Init
gG
Lean 4.36.0 (0 Classical.choice, leanchecker --fresh) an independent 43-CNOT depth-6
pure-CNOT CSS circuit (C43-D6-direct, layers (10, 9, 9, 9, 4, 2), sharing only 5 of 43 gates
with Gülebay’s circuit) tying the best known gate count gG (6) ≤ 43, together with two certified
direct and dual-code depth-5 witnesses (C47-D5-direct and C47-D5-dual).

1

Introduction and Summary of Results

⊥ of
The binary Golay code C23 of parameters [23, 12, 7]2 and its doubly-even Euclidean dual C23
parameters [23, 11, 8]2 define the [[23, 1, 7]]2 Steane–Golay CSS quantum error-correcting code [1, 2].
Its logical zero state
1 X
|c⟩
(1)
|0G ⟩ = 11/2
2
⊥
c∈C23

is a 23-qubit CSS stabilizer state whose fault-tolerant preparation is a central subroutine in Steanestyle error correction. Minimizing both the two-qubit gate count and two-qubit circuit depth of
ancilla-free circuits preparing |0G ⟩ from |0⟩⊗23 is tracked as op_c847b635f53b0812 in the QIQCOP
Zoo [13] and as A50 in Open Quantum Problems [14].
Definition 1.1 (Gate-count and depth frontiers). Let gG (D) denote the minimum number of
two-qubit Clifford gates in an ancilla-free Clifford circuit of two-qubit depth at most D (arbitrary
layers of single-qubit Clifford gates may be inserted before, between, or after two-qubit layers) that
1


prepares |0G ⟩ from |0⟩⊗23 up to global phase, with gG (D) = ∞ if no such circuit exists. Write
Clifford (|0 ⟩) := min{D ≥ 0 : g (D) < ∞}. Similarly, let g univ (D)
gG (∞) := minD≥0 gG (D) and Dmin
G
G
G
denote the corresponding minimum over ancilla-free circuits composed of arbitrary single-qubit
unitaries in U (2) and arbitrary two-qubit unitaries in U (4) starting from any product state, and
univ (|0 ⟩) := min{D ≥ 0 : g univ (D) < ∞}.
define Dmin
G
G
Following Paetznick and Reichardt’s hand-constructed 57-CNOT, depth-7 circuit [2], automated synthesis drove rapid progress during 2025–2026: Webster, Koutsioumpas, and Browne [6]
(preprint March 2025; published 2026) obtained a 56-gate preparation via heuristic Clifford synthesis (reported with two-qubit depth 17 in Table 1 of [7]); Doherty et al. [7] (March 2026) obtained
(45, 7) via beam search and model-free reinforcement learning and (44, 8) via QuSynth; Peham,
Steinberg, Wille, and Heußen [8] (May 2026) obtained a 45-CNOT preparation of circuit depth 10
via rollout search (Table II, p. 15 of [8], alongside a 49-CNOT general-state encoder); Santhanalakshmi Ganesan [10] (October 2026) obtained (44, 6) via local search in layers (9, 10, 7, 6, 7, 5); Gülebay [11] (December 7, 2026) obtained (43, 6) and (45, 5) pure-CNOT CSS circuits (together with a
32-CNOT lower bound restricted to Hadamard-then-CNOT circuits); and Ye [12] (December 16,
Clifford (|0 ⟩) = 5 in combi2026) proved Clifford depth-4 impossibility gG (4) = ∞, establishing Dmin
G
nation with Gülebay’s depth-5 circuit. Meanwhile, Kumabe, Mori, and Yoshimura [9] established
a general lower bound ΓCZ (|G⟩) ≥ n + rw(G) − 2 relating the two-qubit Clifford complexity of any
connected n-vertex graph state (allowing arbitrary intermediate single-qubit Cliffords, ancillas,
and adaptive measurements) to its rank-width rw(G).
Table 1: Landscape of preparation circuits and lower bounds for the [[23, 1, 7]]2 quantum Golay
state |0G ⟩ (2012–December 2026).
Reference

2q Depth Model / remarks

Paetznick & Reichardt (2012) [2]
Webster, Koutsioumpas & Browne (2025/26) [6]
Doherty et al. (Mar 2026) [7]
Doherty et al. (Mar 2026) [7]
Peham et al. (May 2026) [8]
Santhanalakshmi Ganesan (Oct 2026) [10]
Gülebay (Dec 7, 2026) [11]
Gülebay (Dec 7, 2026) [11]
Ye (Dec 16, 2026) [12]

57
56
45
44
45
44
43
45
—

This work (Thm. 1 + [9])
This work (Thm. 2)
This work (C43-D6-direct, Thm. 3)
This work (C47-D5-direct/dual, Thm. 3)

≥ 27
—
43
47

7 Pure-CNOT CSS, hand-designed
17* Heuristic synthesis (*depth in [7], Table 1)
7 Beam search / model-free RL
8 QuSynth
10† Rollout (Table II, p. 15; †circuit depth)
6 Local search, layers (9, 10, 7, 6, 7, 5)
6 Pure-CNOT CSS (≥ 32 for H-then-CNOT only)
5 Pure-CNOT CSS (best known depth-5 count)
≥ 5 Clifford depth-4 impossibility gG (4) = ∞
— Exact r(|0G ⟩) = 6; any Clifford + ancillas
≥ 4 Universal non-Clifford U (4) depth-3 bound
6 Indep. pure-CNOT CSS, (10, 9, 9, 9, 4, 2)
5 Certified direct & dual depth-5 witnesses

Table 1 summarizes the current landscape. Our three main theorems are:
Theorem 1 (Exact cut-rank spectrum, exact rank-width 6, and universal Clifford lower bound
27). Let E(A : Ā) = log2 rank(ρA ) denote the bipartite entanglement entropy (in ebits) of |0G ⟩
across a bipartition (A, Ā) of {0, . . . , 22}.
(a) For every subset size s ∈ {1, . . . , 11}, the exact minimum cut-rank over all
size s is
Emin (s) = min E(A : Ā) = (1, 2, 3, 4, 5, 6, 6, 6, 7, 8, 8).

23
s subsets A of

|A|=s

(b) The explicit 23-vertex, 77-edge connected bipartite graph G0 obtained from the systematic
⊥ satisfies |G ⟩ = (I ⊗11 ⊗ H ⊗12 )|0 ⟩, has cutrk (A) = E(A : Ā) for all
form [I11 | B] of C23
0
G
G0
A ⊆ {0, . . . , 22}, and has exact rank-width
r(|0G ⟩) = rw(G0 ) = 6.
2


(c) By Theorem 7 of Kumabe, Mori, and Yoshimura [9], every Clifford preparation of |0G ⟩—
allowing arbitrary intermediate single-qubit Cliffords, arbitrary ancillas, and adaptive singlequbit measurements—requires at least 23 + 6 − 2 = 27 two-qubit gates:
gG (∞) ≥ ΓCZ (|0G ⟩) ≥ 27.
Theorem 2 (Universal non-Clifford U (4) depth-3 impossibility). No ancilla-free circuit of twoqubit depth 3 composed of arbitrary two-qubit unitaries in U (4) and arbitrary single-qubit unitaries
in U (2) can prepare |0G ⟩ from any 23-qubit product state. Consequently,
univ
gG
(3) = ∞

univ
Dmin
(|0G ⟩) ∈ {4, 5}.

and

Theorem 3 (Independent Lean-4-certified (43, 6) circuit and depth-5 CSS witnesses). There exist
three explicit ancilla-free pure-CNOT CSS circuits preparing |0G ⟩ exactly (certified in pure-Init
Lean 4.36.0 with zero Classical.choice):
(a) C43-D6-direct (Table 3): 43 CNOT gates in 6 disjoint layers of sizes (10, 9, 9, 9, 4, 2), initialized by 11 Hadamards with zero mid-circuit or final single-qubit gates, independently matching
the best known gate count gG (∞) ≤ gG (6) ≤ 43 of Gülebay [11] (sharing only 5 of 43 gates).
(b) C47-D5-direct (Table 4, layers (11, 11, 8, 10, 7), 11 initial Hadamards, zero final single-qubit
gates) and C47-D5-dual (Table 5, layers (10, 10, 10, 9, 8), 12 initial Hadamards, final H ⊗23 ):
two structurally distinct depth-5 pure-CNOT CSS witnesses of 47 CNOTs demonstrating
⊥ ) and dual-code (C ) depth-5 preparation alongside Gülebay’s (45, 5) direct
both direct (C23
23
circuit [11].

2

Preliminaries: The Cyclic Golay Code and Graph G0

2.1

Exact code conventions and stabilizer group

Over F2 [x], the polynomial x23 + 1 factors into three irreducible polynomials as
x23 + 1 = (1 + x) g(x) g ∗ (x),
where

g(x) = 1 + x + x5 + x6 + x7 + x9 + x11

(2)

corresponds to the bitmask 0xAE3 = 2787, and g ∗ (x) = x11 g(x−1 ) = 1+x2 +x4 +x5 +x6 +x10 +x11
is its reciprocal polynomial. Identify F23
2 with polynomials of degree < 23 via (c0 , . . . , c22 ) ↔
P22
i.
c
x
i
i=0
⊥ ). The cyclic [23, 12, 7] binary Golay code C
23
Definition 2.1 (C23 and C23
2
23 ⊂ F2 is the 12dimensional F2 -subspace spanned by the shifts {xi g(x) : 0 ≤ i ≤ 11}. Its even-weight subcode
⊥ ⊂C
i ⊥
C23
23 is the 11-dimensional F2 -subspace spanned by {x g (x) : 0 ≤ i ≤ 10}, where

g ⊥ (x) = (1 + x)g(x) = 1 + x2 + x5 + x8 + x9 + x10 + x11 + x12
corresponds to the bitmask 0x1F25 = 7973.
Because g ∗ (x) = x11 g(x−1 ) is the complementary factor of (x23 + 1)/(1 + x), in the quotient
ring F2 [x]/(x23 + 1) (where x23 ≡ 1 and x is a unit) any a(x) = q1 (x)g(x) ∈ C23 and b(x) =
⊥ satisfy
q2 (x)(1 + x)g(x) ∈ C23
brev (x) := x23 b(x−1 ) ≡ q2 (x−1 )x11 (1 + x)g ∗ (x)

(mod x23 + 1),

so a(x) brev (x) is divisible by (1 + x)g(x)g ∗ (x) = x23 + 1 and hence vanishes in F2 [x]/(x23 + 1).
P
i+23−j mod (x23 + 1) is precisely the Euclidean
The constant term of a(x)brev (x) = 22
i,j=0 ai bj x
3


inner product 22
i=0 ai bi mod 2 (since i + 23 − j ≡ 0 (mod 23) holds if and only if i = j). Hence
⊥ . Since dim C + dim C ⊥ = 12 + 11 = 23, C ⊥ is the exact
a · b = 0 for all a ∈ C23 and b ∈ C23
23
23
23
Euclidean orthogonal complement of C23 . Exhaustive enumeration confirms the classical weight
distributions:
P

WC23 (y) = 1 + 253y 7 + 506y 8 + 1288y 11 + 1288y 12 + 506y 15 + 253y 16 + y 23 ,
WC ⊥ (y) = 1 + 506y 8 + 1288y 12 + 253y 16 ,
23

⊥ ⊂ C is doubly-even (every codeword weight is a multiple of 4), d(C ) = 7, and d(C ⊥ ) = 8.
so C23
23
23
23
N22
N22
ui
vi
For u, v ∈ F23
,
write
X(u)
:=
X
and
Z(v)
:=
Z
.
The
state |0G ⟩ in (1) is the
i=0 i
i=0 i
2
unique +1 eigenstate (up to global phase) of the 23-generator abelian stabilizer group

SG =


⊥
X(u)Z(v) : u ∈ C23
, v ∈ C23 ,

⊥ ) together with 12 independent Zgenerated by 11 independent X-stabilizers X(u) (u ∈ C23
⊥
⊥ plus the logical
stabilizers Z(v) (v ∈ C23 = C23 ⊕ ⟨1⟩, namely the 11 code Z-stabilizers from C23
operator Z̄ = Z(1) = Z ⊗23 ).

2.2

Pure-CNOT CSS circuit semantics

Let P ⊆ {0, . . . , 22} be a subset of size k = |P |, and initialize |ψ0 (P )⟩ := q∈P |+⟩ ⊗ q∈P
/ |0⟩ =
P
−k/2
23
2
x∈VP |x⟩, where VP := {x ∈ F2 : supp(x) ⊆ P }. A CNOT gate with control c and target
t (c ̸= t) acts on computational basis states by CNOT(c, t)|x⟩ = |x ⊕ xc et ⟩, which is an F2 -linear
involution Mc,t ∈ GL23 (F2 ). Hence any sequence of CNOT gates implements an invertible linear
map M ∈ GL23 (F2 ) on basis states:
N

U |ψ0 (P )⟩ = 2−k/2

X

N

|M x⟩.

x∈VP

Under conjugation Q 7→ U QU † , we have U X(u)U † = X(M u) and U Z(v)U † = Z((M −1 )T v) with
all +1 phase signs preserved identically.
Proposition 2.2 (Direct and dual pure-CNOT bijection criterion). Let U be a pure-CNOT circuit
implementing M ∈ GL23 (F2 ) with inverse M −1 implemented by the reversed gate sequence.
⊥ for all p ∈ P and M −1 g ⊥ ∈ V for all 11 basis
(a) (Direct mode, |P | = 11.) If M ep ∈ C23
P
j
∼
⊥
⊥
⊥ , and U |ψ (P )⟩ = |0 ⟩ with
vectors gj of C23 , then M restricts to a bijection VP −
→ C23
0
G
exact global phase +1.

(b) (Dual mode, |P | = 12.) If M ep ∈ C23 for all p ∈ P and M −1 gj ∈ VP for all 12 basis vectors
∼
gj of C23 , then M restricts to a bijection VP −
→ C23 , and H ⊗23 U |ψ0 (P )⟩ = |0G ⟩ with exact
global phase +1.
⊥ and M −1 (C ⊥ ) ⊆ V . Since
Proof. In (a), F2 -linearity of M and M −1 implies M (VP ) ⊆ C23
P
23 P
−1
−1
⊥
M ◦M = id and M ◦M = id, M : VP → C23 is a bijection, so U |ψ0 (P )⟩ = 2−11/2 x∈VP |M x⟩ =
P
P
2−11/2 c∈C ⊥ |c⟩ = |0G ⟩. In (b), the identical argument yields U |ψ0 (P )⟩ = 2−6 v∈C23 |v⟩; apply23
ing H ⊗23 gives



H



⊗23  −6

2

X
v∈C23

because


−6−23/2

|v⟩ = 2


X

X

x∈F23
2

(−1)

x·v 

|x⟩ = 2−11/2

v∈C23

x·v equals |C | = 212 if x ∈ C ⊥ and 0 otherwise.
23
v∈C23 (−1)
23

P

4

X
⊥
x∈C23

|x⟩ = |0G ⟩,


2.3

Explicit local-Clifford-equivalent bipartite graph G0

Because g ⊥ (x) has degree 12 and constant term 1, the first 11 coordinates {0, . . . , 10} form an
⊥ . Gaussian elimination over F on the 11 cyclic shifts of g ⊥ yields the
information set for C23
2
⊥ , where the 11 rows of B ∈ F11×12
unique systematic generator matrix GX = [I11 | B] of C23
2
(representing adjacency to qubits 11, . . . , 22, with bit j corresponding to qubit 11 + j) are:
u

0

1

2

3

4

5

6

7

8

9

10

Bu 0xF25 0x16F 0x2DE 0x5BC 0xB78 0x9D5 0xC8F 0x63B 0xC76 0x7C9 0xF92

The corresponding parity-check matrix GZ = [B T | I12 ] generates C23 . Define the bipartite graph
G0 = (U ⊔ V, E) on U = {0, . . . , 10} and V = {11, . . . , 22} with biadjacency matrix B. Each
vertex u ∈ U has degree 7, so |E(G0 )| = 77, and breadth-first search from vertex 0 reaches all 23
vertices within distance 3, so G0 is connected. Applying I ⊗11 ⊗ H ⊗12 to the 11 row stabilizers
Q
Q
Xu v∈NG (u) Xv (u ∈ U ) and 12 column stabilizers Zv u∈NG (v) Zu (v ∈ V ) transforms them
0
0
Q
directly into the 23 canonical graph-state stabilizers Kw = Xw z∈NG (w) Zz (w ∈ {0, . . . , 22}) of
0
|G0 ⟩. Therefore:

|G0 ⟩ = I ⊗11 ⊗ H ⊗12 |0G ⟩.
(3)

3

Exact Cut-Rank Spectrum, Rank-Width 6, and Lower Bound
27

3.1

Cut-rank identity and Plotkin spectrum (Theorem 1(a))

For a subset A ⊆ {0, . . . , 22} and a linear code C ⊆ F23
2 , denote the shortened subcode supported
inside A by C(A) := {c ∈ C : supp(c) ⊆ A}. For a stabilizer state with stabilizer group S,
the bipartite entanglement entropy across (A, Ā) is E(A : Ā) = |A| − log2 |SA |, where SA :=
{P ∈ S : supp(P ) ⊆ A} [3, 4]. For the CSS state |0G ⟩, an operator X(u)Z(v) ∈ SG satisfies
⊥ (A) and v ∈ C (A), whence
supp(X(u)Z(v)) ⊆ A if and only if u ∈ C23
23
⊥
E(A : Ā) = |A| − dimF2 C23
(A) − dimF2 C23 (A).

(4)

Because local Clifford unitaries preserve bipartite entanglement entropy and for any graph state
|G⟩ one has E(A : Ā) = cutrkG (A) := rankF2 (AG [A, Ā]) [4, 9], equation (3) implies cutrkG0 (A) =
E(A : Ā) for every subset A ⊆ {0, . . . , 22}, and in particular E(A : Ā) = E(Ā : A).
Lemma 3.1 (Plotkin double-counting bound on shortened subcodes). Let C ⊆ F23
2 be a binary
linear code of minimum nonzero weight at least d, and let A ⊆ {0, . . . , 22} have size s = |A|. If
dimF2 C(A) ≥ k ≥ 1, then
(2k − 1) d ≤ 2k−1 s.
(5)
Proof. Pick a k-dimensional subspace W ⊆ C(A). Every one of the 2k − 1 nonzero vectors w ∈
P
W \ {0} has Hamming weight |w| ≥ d, so w∈W \{0} |w| ≥ (2k − 1)d. On the other hand, for each
coordinate i ∈
/ A, wi = 0 for all w ∈ W ; for each coordinate i ∈ A, the linear functional w 7→ wi
on W is either identically zero or surjective onto F2 , so at most 2k−1 vectors in W have wi = 1.
P
Summing over i ∈ A gives w∈W \{0} |w| ≤ 2k−1 s, yielding (5).
⊥ (d = 8) and C
Proof of Theorem 1(a). Apply Lemma 3.1 separately to C23
23 (d = 7) for s ∈
{1, . . . , 11}:
⊥ (d = 8): k = 1 requires 8 ≤ s, so dim C ⊥ (A) = 0 for s ≤ 7; k = 2 requires
• For C23
23
⊥ (A) ≤ 1 for 8 ≤ s ≤ 11.
3 · 8 = 24 ≤ 2s, which fails for all s ≤ 11 (2s ≤ 22 < 24), so dim C23

5


Table 2: Exact minimum cut-rank spectrum Emin (s) for s = 1, . . . , 11, certified by Plotkin upper
⊥ (A) (d = 8) and dim C (A) (d = 7) together with explicit attaining subsets on
bounds on dim C23
23
G0 .
s

max dim CX (A)

max dim CZ (A)

Emin (s)

1
2
3
4
5
6
7
8
9
10
11

0
0
0
0
0
0
0
1
1
1
1

0
0
0
0
0
0
1
1
1
1
2

1
2
3
4
5
6
6
6
7
8
8

Attaining subset A (|A| = s, cutrkG0 (A) = Emin (s))
{0}
{0, 1}
{0, 1, 2}
{0, 1, 2, 3}
{0, 1, 2, 3, 4}
{0, 1, 2, 3, 4, 5}
(a)
W7 = {0, 1, 5, 6, 7, 9, 11} ∈ C23
⊥
O1 = {0, 2, 5, 8, 9, 10, 11, 12} ∈ C23
⊂ C23
O1 ∪ {1}
O1 ∪ {1, 3}
(a)
(b)
W7 ∪ W7 = {0, 1, 2, 5, 6, 7, 8, 9, 10, 11, 12}

• For C23 (d = 7): k = 1 requires 7 ≤ s, so dim C23 (A) = 0 for s ≤ 6; k = 2 requires
3 · 7 = 21 ≤ 2s, which fails for all s ≤ 10 (2s ≤ 20 < 21), so dim C23 (A) ≤ 1 for 7 ≤ s ≤ 10;
and at s = 11, k = 3 requires 7 · 7 = 49 ≤ 4 · 11 = 44, a contradiction, so dim C23 (A) ≤ 2 at
s = 11.
Substituting these bounds into (4) gives E(A : Ā) ≥ (1, 2, 3, 4, 5, 6, 6, 6, 7, 8, 8) for s = 1, . . . , 11.
In Lean 4, the shortened-subcode dimension caps for all A ⊆ {0, . . . , 22} with 1 ≤ |A| ≤ 11 are
formalized universally by plotkin_dim1, plotkin_dim2, plotkin_dim3, and golay_shortened_
subcode_caps.
For attainment, Table 2 lists an explicit subset A of size s achieving equality for every s ∈
{1, . . . , 11} (checked by cutRank_attained_all). Notably, at s = 11, the two weight-7 codewords
(a)
(b)
(a)
(b)
W7 = {0, 1, 5, 6, 7, 9, 11} ∈ C23 and W7 = {1, 2, 6, 7, 8, 10, 12} ∈ C23 satisfy W7 ⊕ W7 = O1 ∈
(a)
(b)
⊥ , so inside A
⊥ (A ) = 1 and dim C (A ) = 2,
C23
(|A11 | = 11) we have dim C23
11 = W7 ∪ W7
11
23
11
attaining E(A11 : Ā11 ) = 11 − 1 − 2 = 8.

3.2

Exact rank-width r(|0G ⟩) = 6 and KMY lower bound 27 (Theorem 1(b)–(c))

Recall that a rank-decomposition (T, L) of a graph G = (V, E) with |V | = n ≥ 2 consists of a
subcubic tree T (a tree of maximum vertex degree at most 3) together with a bijection L from V
to the leaves of T [5, 9]. Removing any edge e ∈ E(T ) splits the leaves into a bipartition (Ae , Āe ) of
V ; the width of (T, L) is maxe∈E(T ) cutrkG (Ae ), and the rank-width rw(G) is the minimum width
over all rank-decompositions of G. Since local complementations preserve cut-rank [5, 9], the rankwidth r(|ψ⟩) := rw(G) is an invariant of the local-Clifford equivalence class of any stabilizer state
|ψ⟩.
Lemma 3.2 (Balanced edge in every 23-leaf subcubic tree). Every subcubic tree T (maximum
degree at most 3) with 23 leaves contains an edge e ∈ E(T ) whose induced bipartition (Ae , Āe )
satisfies 8 ≤ |Ae | ≤ 15, i.e. min(|Ae |, |Āe |) ∈ {8, 9, 10, 11}.
Proof. Suppressing any internal vertex of degree 2 (replacing its two incident edges by a single
edge) does not change the set of induced leaf bipartitions, so we may assume every internal vertex
of T has degree 3. Root T at an arbitrary leaf v0 ; its unique neighbor is the root of a full binary
tree T0 with 22 ≥ 16 leaves. We claim that every full binary tree t with L(t) ≥ 16 leaves contains
a subtree s with 8 ≤ L(s) ≤ 15. Proceed by induction on t: if t is a node with children l, r,
then L(l) + L(r) = L(t) ≥ 16, so at least one child (say l) satisfies L(l) ≥ 8. If L(l) ≤ 15, take
s = l; otherwise L(l) ≥ 16 and the induction hypothesis on l supplies s (formalized in Lean 4
as balanced_subtree_exists). The edge entering s separates L(s) leaves from 23 − L(s) leaves,
with min(L(s), 23 − L(s)) ∈ {8, 9, 10, 11}.
6


Proof of Theorem 1(b)–(c). Lower bound rw(G0 ) ≥ 6. By Lemma 3.2, every rank-decomposition
(T, L) of G0 contains an edge e with min(|Ae |, |Āe |) ∈ {8, 9, 10, 11}. By symmetry cutrkG0 (Ae ) =
cutrkG0 (Āe ) and Theorem 1(a),
cutrkG0 (Ae ) ≥

min

s∈{8,9,10,11}

Emin (s) = min(6, 7, 8, 8) = 6.

Hence rw(G0 ) ≥ 6.
Upper bound rw(G0 ) ≤ 6 via a Steiner trio. Partition {0, . . . , 22} = O1 ⊔ O2 ⊔ H into two
⊥ and one heptad of C :
disjoint octads of C23
23
⊥
O1 = {0, 2, 5, 8, 9, 10, 11, 12} ∈ C23

(|O1 | = 8, cutrkG0 (O1 ) = 6),

⊥
O2 = {4, 6, 7, 13, 14, 17, 18, 19} ∈ C23

(|O2 | = 8, cutrkG0 (O2 ) = 6),

H = {1, 3, 15, 16, 20, 21, 22} ∈ C23

(|H| = 7, cutrkG0 (H) = 6).

Form a 23-leaf subcubic tree Ttrio by connecting a central degree-3 vertex to the roots of three
balanced full binary trees on the leaf sets O1 , O2 , and H:
TO1 = ((0, 2), (5, 8)), ((9, 10), (11, 12)) ,


TO2 = ((4, 6), (7, 13)), ((14, 17), (18, 19)) ,


TH = (1, (3, 15)), ((16, 20), (21, 22)) .


Every edge of Ttrio is either one of the three central edges inducing the cuts O1 , O2 , H—each
having exact cut-rank 6—or an internal/leaf edge inside TO1 , TO2 , or TH , whose subtree leaf set
A satisfies |A| ≤ 4 and therefore trivially satisfies cutrkG0 (A) ≤ |A| ≤ 4 ≤ 6. Direct verification of
all 2 · 23 − 3 = 43 edges of Ttrio (checked in Lean 4 by steiner_trio_rankwidth_6 and in Python
by C06) confirms maxe∈E(Ttrio ) cutrkG0 (Ae ) = 6. Thus r(|0G ⟩) = rw(G0 ) = 6.
Universal two-qubit Clifford lower bound. By Section 2.3, G0 is a connected graph on n = 23 ≥ 2
vertices with |G0 ⟩ = (I ⊗11 ⊗ H ⊗12 )|0G ⟩ and rw(G0 ) = 6. Applying Theorem 7 of Kumabe, Mori,
and Yoshimura [9] (which proves ΓCZ (|G⟩) ≥ n + rw(G) − 2 for every connected graph G on n ≥ 2
vertices, where ΓCZ minimizes two-qubit Clifford gates over all Clifford circuits including arbitrary
intermediate single-qubit Cliffords, ancillas, and adaptive measurements, and is invariant under
local Cliffords), we obtain
gG (∞) ≥ ΓCZ (|0G ⟩) = ΓCZ (|G0 ⟩) ≥ 23 + 6 − 2 = 27.
Remark 3.3 (Mechanism of the KMY lower bound). In Kumabe, Mori, and Yoshimura [9, Section 6,
Lemma 35 and Theorem 36], the bound ΓCZ (|G⟩) ≥ n+rw(G)−2 is obtained from the time-ordered
forest F of component-merging elementary edge-complementations along the preparation. Building
a rank-decomposition from the merge tree ensures that every edge cut is crossed by at most one
forest edge of F together with the non-forest operations, and by Lemma 35 every crossing operation
changes cut-rank by at most 1; hence rw(G) ≤ 1 + (k − |F |) ≤ k − (n − 1) + 1 = k − n + 2, even
in the presence of ancillas and adaptive single-qubit measurements.

4

Universal Non-Clifford U (4) Depth-3 Impossibility

Lemma 4.1 (6-uniformity of |0G ⟩). For every subset S ⊆ {0, . . . , 22} of cardinality |S| ≤ 6, the
reduced density matrix of |0G ⟩ on S is maximally mixed:
ρS = TrS̄ |0G ⟩⟨0G | =


I2|S|
.
2|S|

Consequently, ⟨0G |O|0G ⟩ = 0 for every traceless operator O supported on S.

7


⊥ , v ∈ C },
Proof. Because |0G ⟩ is a stabilizer state with stabilizer group SG = {X(u)Z(v) : u ∈ C23
23
P
−23
its density matrix is |0G ⟩⟨0G | = 2
P
.
Tracing
out
S̄
annihilates
every
Pauli
operator
P
P ∈SG
with supp(P ) ̸⊆ S, leaving
X
1
P |S .
ρS = |S|
2 P ∈S , supp(P )⊆S
G

⊥ ) = 8) or v ̸= 0
For any non-identity P = X(u)Z(v) ∈ SG , either u ̸= 0 (so | supp(P )| ≥ |u| ≥ d(C23
(so | supp(P )| ≥ |v| ≥ d(C23 ) = 7). Thus no non-identity element of SG is supported inside any
subset S of size |S| ≤ 6, giving ρS = I2|S| /2|S| . For any operator O = OS ⊗ IS̄ with Tr(OS ) = 0,
we obtain ⟨0G |O|0G ⟩ = Tr(ρS OS ) = 2−|S| Tr(OS ) = 0.

Proof of Theorem 2. Suppose for contradiction that |0G ⟩ = U (|ϕ0 ⟩ ⊗ · · · ⊗ |ϕ22 ⟩) for some 23-qubit
product state and some depth-3 circuit U = W3 L3 W2 L2 W1 L1 W0 , where each Wj is a tensor
product of arbitrary single-qubit unitaries in U (2) and each Lj (j ∈ {1, 2, 3}) is a layer of pairwise
disjoint two-qubit unitaries in U (4). Absorbing local rotations into W0 , we may assume without loss
of generality that the initial state is |0⟩⊗23 (for which Zq |0⟩⊗23 = |0⟩⊗23 for every q ∈ {0, . . . , 22}).
Since L1 consists of pairwise disjoint two-qubit gates on n = 23 qubits, L1 touches 2|L1 | ≤ 22
qubits. Because 23 is odd, there exists at least one qubit q0 ∈ {0, . . . , 22} that is idle in Layer 1
(formalized universally in Lean 4 as matching_has_idle_23). Let Zq′ 0 := W0 Zq0 W0† ; because
W0 is a tensor product of single-qubit unitaries, Zq′ 0 is supported strictly on {q0 } and therefore
commutes with L1 . Consequently, the Heisenberg-evolved operator
O := U Zq0 U † = (W3 L3 W2 L2 W1 ) Zq′ 0 (W3 L3 W2 L2 W1 )†
passes through only two entangling layers (L2 and L3 ). Single-qubit layers Wj do not enlarge
operator support, while each disjoint two-qubit layer at most doubles the support size of any
operator. Hence the forward lightcone S := supp(O) satisfies
|S| ≤ 2 · 2 · 1 = 4 < 7 = d(C23 )
(the combinatorial lightcone bound |S| ≤ 4 is formalized universally over all matchings in Lean 4
as depth3_lightcone_le_4). Because O is unitarily conjugate to Zq0 , it is traceless (Tr(O) =
Tr(Zq0 ) = 0) and satisfies ⟨0G |O|0G ⟩ = ⟨0|⊗23 Zq0 |0⟩⊗23 = 1. On the other hand, |S| ≤ 4 ≤ 6,
so Lemma 4.1 gives ⟨0G |O|0G ⟩ = 0, a contradiction. Combined with any depth-5 preparation
univ (|0 ⟩) ∈ {4, 5}.
(Theorem 3(b) or [11]), this proves Dmin
G
Remark 4.2 (Clifford versus non-Clifford depth 4). At depth 4, an idle Layer-1 qubit has a 3-layer
lightcone of size at most 24−1 = 8 > 7 = d(C23 ), so lightcone parity alone does not obstruct
depth 4. In the Clifford model, Ye [12] (December 16, 2026) proved gG (4) = ∞ using the joint
support and local-anticommutation invariants of a pair of Pauli stabilizers (P, Q) tracked through
Clifford (|0 ⟩) = 5. Because that proof relies crucially on Pauli
four Clifford layers, establishing Dmin
G
stabilizer structure, whether arbitrary non-Clifford U (4) two-qubit gates can achieve depth 4 (i.e.
univ (|0 ⟩) equals 4 or 5) remains open.
whether Dmin
G

5

Certified Preparation Circuits (Proof of Theorem 3)

Tables 3, 4, and 5 specify three explicit ancilla-free pure-CNOT CSS circuits preparing |0G ⟩. Each
pair (c, t) denotes CNOT(c, t) with control c and target t, applied in layer order.
Proof of Theorem 3. For C43-D6-direct, each of the 6 layers in Table 3 consists of pairwise disjoint
qubit pairs with sizes (10, 9, 9, 9, 4, 2) summing to 43. Let P = {0, 3, 7, 10, 12, 13, 17, 18, 19, 20, 21}
and let M ∈ GL23 (F2 ) be the induced linear map. Direct verification (certified in Lean 4 by
⊥ for all p ∈ P ,
circuit_C43_D6_direct_certified and in Python by C02) confirms M ep ∈ C23
−1
⊥
⊥
−1
T
M gj ∈ VP for all 11 generators gj , and (M ) eq ∈ C23 for all q ∈
/ P . By Proposition 2.2(a),
the circuit prepares |0G ⟩ exactly.
8


Table 3: Circuit C43-D6-direct: 43 CNOT gates in 6 disjoint layers preparing |0G ⟩ with zero
final single-qubit gates. Initial |+⟩ qubits: {0, 3, 7, 10, 12, 13, 17, 18, 19, 20, 21}; remaining 12 qubits
initialized in |0⟩.
Layer

Gates

L1
L2
L3
L4
L5
L6

10
9
9
9
4
2

Disjoint CNOT(control, target) pairs
(12, 9), (18, 2), (3, 8), (13, 5), (7, 15), (21, 16), (19, 6), (17, 1), (10, 4), (20, 14)
(0, 12), (2, 13), (8, 9), (6, 15), (1, 18), (5, 10), (17, 22), (7, 11), (21, 3)
(12, 6), (16, 2), (4, 1), (20, 21), (3, 19), (18, 7), (10, 14), (15, 22), (13, 11)
(1, 3), (19, 20), (21, 17), (9, 4), (0, 18), (12, 10), (7, 16), (14, 22), (6, 5)
(18, 21), (17, 12), (4, 7), (22, 0)
(7, 17), (0, 1)

Table 4: Circuit C47-D5-direct: 47 CNOT gates in 5 disjoint layers preparing |0G ⟩ directly with
zero final single-qubit gates. Initial |+⟩ qubits: {0, 1, 3, 4, 5, 8, 9, 10, 11, 17, 18}; remaining 12 qubits
initialized in |0⟩.
Layer

Gates

L1
L2
L3
L4
L5

11
11
8
10
7

Disjoint CNOT(control, target) pairs
(0, 7), (1, 2), (3, 6), (4, 16), (5, 21), (8, 13), (9, 15), (10, 20), (11, 12), (17, 19), (18, 22)
(18, 20), (1, 22), (5, 10), (11, 21), (12, 17), (19, 9), (3, 14), (7, 6), (13, 2), (15, 0), (16, 8)
(3, 4), (6, 15), (16, 9), (8, 11), (2, 14), (10, 19), (0, 1), (20, 12)
(14, 19), (4, 8), (0, 5), (18, 6), (7, 12), (22, 3), (1, 16), (9, 21), (10, 13), (20, 2)
(17, 3), (9, 22), (19, 0), (12, 1), (21, 15), (5, 8), (11, 18)

Similarly, C47-D5-direct (5 disjoint layers of sizes (11, 11, 8, 10, 7), total 47) satisfies Proposition 2.2(a) (certified by circuit_C47_D5_direct_certified and C03), and C47-D5-dual (5
disjoint layers of sizes (10, 10, 10, 9, 8), total 47, followed by H ⊗23 ) satisfies Proposition 2.2(b)
(certified by circuit_C47_D5_dual_certified and C04).
Remark 5.1 (Comparison with Gülebay’s circuits). Our C43-D6-direct circuit was discovered
independently by reversed-time CSS search and shares only 5 of its 43 directed CNOT gates with
Gülebay’s (43, 6) circuit [11] (after the wire reversal i 7→ 22 − i mapping g ∗ to g). While Gülebay’s
(45, 5) circuit uses two fewer CNOTs at depth 5 than C47-D5-direct, our two depth-5 circuits
⊥ ) and dual (C
⊗23 )
provide independent Lean-4-certified witnesses in both the direct (C23
23 + H
CSS encodings. Neither our pure-CNOT CSS search nor an exploratory general-Clifford (nonCSS) local search located a 42-gate preparation or a 44-gate depth-5 preparation; we record this
strictly as non-exhaustive search evidence.

6

Independent Verification and Formal Certification Scope

To guarantee full reproducibility and avoid ambiguity about what is machine-checked versus proved
analytically, we separate our verification artifacts cleanly into three layers and state the exact
boundary of each:
1. Exact zero-float integer verifier (scripts/verify_zero_float.py --check): checks
finite certificates C01–C06 using exclusively exact Python int arithmetic (Golay code weight
enumerators and G0 connectivity, full 2048-state and 4096-state basis bijections for all three
circuits, depth-3 lightcone arithmetic 4 < 7 in C05, Plotkin integer caps, and all 43 edge cuts
of Ttrio on G0 ) and self-audits its own AST to confirm zero floating-point literals, zero float()
calls, zero floating-point imports, and zero true divisions (AST=(0,0,0), true_divs=0).
2. Independent test suite (pytest -v -W error tests/test_suite.py): constructs C23
⊥ via exact F
independently from the quadratic residues {k 2 mod 23} and computes C23
2
nullspace reduction without importing the verifier’s generator polynomial; checks the factorization x23 + 1 = (1 + x)g(x)g ∗ (x) and irreducibility of g, g ∗ ; simulates all three circuits
9


Table 5: Circuit C47-D5-dual: 47 CNOT gates in 5 disjoint layers followed by H ⊗23 preparing
|0G ⟩. Initial |+⟩ qubits: {0, 1, 2, 5, 6, 7, 8, 10, 11, 12, 14, 17}; remaining 11 qubits initialized in |0⟩.
Layer

Gates

L1
L2
L3
L4
L5

10
10
10
9
8

Disjoint CNOT(control, target) pairs
(0, 22), (1, 3), (2, 4), (6, 20), (7, 13), (8, 9), (10, 15), (11, 21), (12, 18), (14, 16)
(20, 1), (11, 0), (9, 2), (15, 12), (5, 4), (22, 13), (14, 19), (18, 6), (7, 21), (17, 16)
(5, 15), (22, 8), (19, 18), (20, 2), (16, 1), (4, 7), (3, 14), (12, 13), (21, 10), (17, 9)
(16, 0), (3, 4), (13, 14), (11, 5), (2, 10), (1, 19), (21, 8), (6, 22), (9, 20)
(7, 19), (2, 16), (18, 11), (14, 21), (8, 3), (5, 0), (4, 17), (10, 1)

in a full signed Pauli stabilizer tableau starting from |0⟩⊗23 (verifying exact +1 signs for all
23 generators); verifies exact +1 signs for all 23 canonical graph-state generators Kv of G0
under (I ⊗11 ⊗ H ⊗12 )|0G ⟩; checks cutrkG0 (A) = E(A : Ā) = cutrkG0 (Ā) on all 43 Steiner-trio
tree cuts plus 128 deterministic cuts; and parses Tables 3–5 verbatim from paper/main.tex.
3. Pure-Init Lean 4.36.0 formalization (lean/): compiles with lake build --wfail, zero
external dependencies, zero sorry, zero Classical.choice, and zero Lean.ofReduceBool
(all 36 audited theorems in AuditAxioms.lean depend only on propext and Quot.sound,
checked by lake env leanchecker --fresh GolayFrontier):
⊥ orthogonality, minimum distances 7 and
• GolayFrontier/Code.lean: exact C23 and C23
8, recursive histSpan weight-count evaluation over the basis shifts, G0 connectivity (77
⊥ and C
edges), and direct membership of all 23 systematic G0 generators in C23
23 (g0_
rows_in_golayX, g0_cols_in_golayZ).

• GolayFrontier/Circuits.lean: algebraic F2 -linearity, involutivity, and bijection
soundness (cssDirect_bijection_sound and cssDual_bijection_sound), plus full
certification of C43-D6-direct, C47-D5-direct, and C47-D5-dual.
• GolayFrontier/LowerBounds.lean: universal depth-3 combinatorial lightcone bound
≤ 4 over all valid matchings (depth3_lightcone_le_4), universal Plotkin dimension
⊥ (plotkin_dim1–plotkin_dim3, golay_
caps on shortened subcodes of C23 and C23
shortened_subcode_caps), GF(2) echelon cut-rank computation (cutrkG0) on the 11
attaining subsets (cutRank_attained_all) and all 43 branch cuts of Ttrio (steiner_
trio_rankwidth_6), and the universal balanced-edge theorem for binary trees of ≥ 16
leaves (balanced_subtree_exists).
The remaining analytic bridges—the Heisenberg-picture quantum trace step in Theorem 2 linking
|S| ≤ 4 < 7 to 6-uniformity, the CSS entanglement-entropy and graph cut-rank identity (4),
correctness of the echelon rank routine gf2RankBits and the histSpan histogram correspondence,
degree-2 suppression and leaf-rooting from general subcubic trees to BinTree in Lemma 3.2, the
abstract definition of rank-width and the joined trio tree, and the invocation of Theorem 7 of
Kumabe, Mori, and Yoshimura [9] yielding 23 + 6 − 2 = 27—are proved analytically in Sections 2–
4 or cited directly from [9] rather than formalized in Lean 4.

7

Open Problems

Combining our Theorems 1–3 with Gülebay [11] and Ye [12], the ancilla-free Golay preparation
frontier currently stands at
27 ≤ gG (∞) ≤ gG (6) ≤ 43,
Clifford
Dmin
(|0G ⟩) = 5,

Four concrete questions remain open:
10

27 ≤ gG (5) ≤ 45,
univ
Dmin
(|0G ⟩) ∈ {4, 5}.


1. Below 43 two-qubit gates: Can gG (∞) be reduced to 42 or fewer two-qubit Clifford gates
at any depth, possibly via non-CSS Clifford circuits using intermediate single-qubit Cliffords?
2. Depth-5 gate count: Can gG (5) be reduced from Gülebay’s 45 to 44 or fewer two-qubit
Clifford gates?
3. Non-Clifford depth 4: Given Ye’s proof that gG (4) = ∞ for Clifford circuits [12] and our
univ (3) = ∞, does there exist a non-Clifford U (4) circuit of two-qubit
Theorem 2 proving gG
univ (|0 ⟩) = 5?
depth 4 preparing |0G ⟩, or is Dmin
G
4. Sharpening the general Clifford lower bound: Can rank-width be combined with
local-minimum-degree, stabilizer-weight, or non-CSS symplectic invariants to improve the
unconditional general-Clifford lower bound ΓCZ (|0G ⟩) ≥ 27 (and close the gap to Gülebay’s
32-CNOT bound for Hadamard-then-CNOT circuits and the upper bound 43)?

References
[1] A. M. Steane, Multiple-particle interference and quantum error correction, Proc. R. Soc. Lond.
A 452 (1996), 2551–2577.
[2] A. Paetznick and B. W. Reichardt, Fault-tolerant ancilla preparation and noise threshold
lower bounds for the 23-qubit Golay code, Quantum Inf. Comput. 12 (2012), 1034–1080,
arXiv:1106.2190.
[3] D. Fattal, T. S. Cubitt, Y. Yamamoto, S. Bravyi, and I. L. Chuang, Entanglement in the
stabilizer formalism, arXiv:quant-ph/0406168 (2004).
[4] M. Hein, W. Dür, J. Eisert, R. Raussendorf, M. Van den Nest, and H.-J. Briegel, Entanglement
in graph states and its applications, in Quantum Computers, Algorithms and Chaos, IOS Press
(2006), arXiv:quant-ph/0602096.
[5] S.-i. Oum and P. Seymour, Approximating clique-width and branch-width, J. Combin. Theory
Ser. B 96 (2006), 514–528.
[6] M. Webster, S. Koutsioumpas, and D. E. Browne, Heuristic and Optimal Synthesis of CNOT
and Clifford Circuits, Quantum 10 (2026), 2212, arXiv:2503.14660v3 (v1 March 2025; revised September 2026).
[7] M. Doherty, M. Puviani, J. Brewer, G. Matos, D. Amaro, B. Criger, and D. T. Stephen, Fast
stabilizer state preparation via AI-optimized graph decimation, arXiv:2603.17743 (March
2026).
[8] T. Peham, M. Steinberg, R. Wille, and S. Heußen, Synthesis and Optimization of Encoding
Circuits for Fault-Tolerant Quantum Computation, arXiv:2605.15266 (May 2026).
[9] S. Kumabe, R. Mori, and Y. Yoshimura, Complexity of graph-state preparation by Clifford
circuits, Quantum 10 (2026), 2165, arXiv:2402.05874v4.
[10] H. Santhanalakshmi Ganesan, A 44-gate, depth-6 Clifford circuit preparing the [[23, 1, 7]] Golay logical zero: a new point on the CNOT-count/depth frontier, Zenodo, DOI:10.5281/zeno
do.23509367 (October 2026); reported in QIQCOP Zoo Issue #141.
[11] T. M. Gülebay, State preparation and syndrome extraction for quantum error correction: exact
CNOT counts for CSS states, measurements on superconducting processors, and schedules for
bivariate bicycle codes, Zenodo, v1.0, DOI:10.5281/zenodo.24938991 (December 7, 2026),
Section 9.3, Tables 6 and 7; accepted in Open Quantum Problems Issue #100.
11


[12] A. Ye, Five CNOT layers are necessary and sufficient for the quantum Golay logical zero,
v1.0.0 (December 16, 2026), https://github.com/ansonye42/golay-depth-five/releas
es/tag/v1.0.0; accepted in Open Quantum Problems Issue #140.
[13] N. Guo et al., QIQCOP Zoo — Quantum Information and Quantum Computation Open
Problem Zoo, Problem op_c847b635f53b0812, https://github.com/Naixu-Guo/quantum
-open-problems.
[14] J.-P. Bruneton et al., Open Quantum Problems, Problem A50, https://github.com/jpbru
neton/open_quantum_problems.

12

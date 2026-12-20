# Exact Directed-Torus DAG Obstructions, Universal All-n Partial-Transpose Indecomposability, and Fourier Collapse Thresholds for Tensor Powers of Generalized Choi Maps

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-5ZHATXVQT883M8XB/](https://airr.science/papers/ARR-2026-5ZHATXVQT883M8XB/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-5ZHATXVQT883M8XB/ARR-2026-5ZHATXVQT883M8XB-v2.pdf](https://airr.science/papers/ARR-2026-5ZHATXVQT883M8XB/ARR-2026-5ZHATXVQT883M8XB-v2.pdf)
- **AIRR Identifier:** `ARR-2026-5ZHATXVQT883M8XB` (`v2`) · **Date:** `2026-12-11` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** tensor-stable positive maps, generalized Choi maps, partial-transpose indecomposability, directed torus DAG, Eisenstein Hermitian LDL*, NPT bound entanglement, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 6.18/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20265zhatxvqt883m8xb.v2](https://n2t.net/ark:/77985/a1arr20265zhatxvqt883m8xb.v2)

## How to Cite

> Lluis Eriksson (2026). Exact Directed-Torus DAG Obstructions, Universal All-n Partial-Transpose Indecomposability, and Fourier Collapse Thresholds for Tensor Powers of Generalized Choi Maps. AIRR.SCIENCE, ARR-2026-5ZHATXVQT883M8XB (v2). https://airr.science/papers/ARR-2026-5ZHATXVQT883M8XB/

```bibtex
@article{arr_2026_5zhatxvqt883m8xb,
  author  = {Lluis Eriksson},
  title   = {{Exact Directed-Torus DAG Obstructions, Universal All-n Partial-Transpose Indecomposability, and Fourier Collapse Thresholds for Tensor Powers of Generalized Choi Maps}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-5ZHATXVQT883M8XB (v2)},
  url     = {https://airr.science/papers/ARR-2026-5ZHATXVQT883M8XB/},
}
```

## Abstract

Upgrades ARR-2026-5ZHATXVQT883M8XB v1 to a standalone, zero-import, universally quantified Lean 4.36.0 mechanization (lean/ChoiTensorPowers.lean, 42/42 audited public theorems, 0 sorry, 0 warnings under -DwarningAsError=true, 0 custom axioms) paired with an exact-Z/Q stdlib-only Python verifier (src/verify_choi_exact.py, pytest -W error).

## Full Text

AIRR.SCIENCE · ARR-2026-5ZHATXVQT883M8XB v2 · arr:version:880d5746-67ef-4b00-8177-cdce98a7e64b

Exact Directed-Torus DAG Obstructions, Universal
All-n Partial-Transpose Indecomposability, and Fourier
Collapse Thresholds for Tensor Powers of Generalized
Choi Maps
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

11 December 2026

Abstract
Whether essential tensor-stable positive (TSP) maps—positive linear maps Φ : Md (C) →
Md (C) satisfying Φ⊗n ≥ 0 for all n ≥ 1 while neither Φ nor T ◦ Φ is 2-positive—exist is a central
open problem in quantum information theory introduced by Müller-Hermes, Reeb, and Wolf (2016)
and directly tied to the existence of non-positive-partial-transpose (NPT) bound entanglement.
We establish an exact algebraic, combinatorial, and spectral theory for arbitrary tensor powers
Φ[a, b, c]⊗n of the canonical three-parameter generalized Choi family on M3 (C) (Cho–Kye–Lee
1992), completely resolving tensor-stable positivity across the entire c = 0 indecomposable face
and establishing finite-copy obstructions into the strictly positive interior c > 0.
First (Theorem 2.1), we give a single b-independent rank-2 witness refining the classical
non-2-positivity of Φ[a, b, 0] for all a P
< 2, b > 0, and prove that for every n ≥ 1, Φ[a, b, 0]⊗n
admits no finite sum decomposition I⊆[n] CI ◦ TI with all CI completely positive (hence is
strictly partial-transpose indecomposable whenever positive). Second (Theorem 3.1), we introduce
⃗ 3,n = (Zn , {u → u + e : e ∈ {0, 1}n \ {0}}): topological
a directed-torus DAG limit law on G
3
⃗ 3,n suppresses all b-shifts as O(ε2 ) and isolates the
amplitude scaling on any acyclic support S ⊂ G
b-independent Hamming principal submatrix MS (a)uv = (−1)dH (u,v) an−dH (u,v) . Via an explicit
Binomial Loewner Monotonicity Lemma and a complete 12-orbit reduction of all 29 = 512 subsets
⃗ 3,2 , we determine the exact 2-copy threshold within the directed-torus DAG scaling ansatz
of G
at aDAG
(2) ≈ 1.71298487 (the unique positive root of Q4 (a) = a4 − 2a3 + 2a2 − 2a − 1 = 0),
∗
and exhibit self-contained 8- and 16-vertex DAGs S3 , S4 with explicit integer negative-Rayleigh
witnesses pushing aDAG
(3) > 1.950163 and aDAG
(4) > 1.997210 (99.8605% of the CP boundary
∗
∗
a = 2), contrasted with the Boolean subcube barrier a∗ (Qn ) = 1. Moreover, we completely
resolve both asymptotic problems of the DAG hierarchy: an exact shift-operator factorization
Dn∗ Dn = (3I3 − J3 )⊗n proves MS (2) ≻ 0, exact maximum acyclic cardinality maxS DAG |S| = 2n ,
and aDAG
(n) < 2 for every n ≥ 1; while an explicit 2n -vertex Markov twisted cube Tn ⊂
∗
⃗ 3,n with an exact 3 × 3 Eisenstein transfer matrix proves limn→∞ aDAG
G
(n) = 2 with rate
∗
1
3 ln 3
1−1/(n−1)
aDAG
(n)
≥
(1
+
3
)
>
2
−
and
b-uniform
collapse
of
Φ[a,
b,
0]⊗n for all b > 0
∗
2
2(n−1)
2
once n ≥ ⌊(2a − 1) /(3(2 − a))⌋ + 2. Third (Theorem 4.1), an explicit rank-2 Eisenstein Fourier
family yields a closed-form 3-parameter n-copy necessary condition proving total 2-copy collapse
for 0 ≤ a ≤ 1, b > 0, the exact 2-copy boundary bF (a) within the rank-2 Fourier ansatz,
unconditional non-existence of TSP maps across the c = 0 face (separating immediate 2-copy
(n)
2−a
−1
failure on a+b = 2 from a+b > 2 with linear asymptotics bF (a) = 3(2−a)
)),
2 ln a (n−1)+ 2 +O(n
and five exact 9 × 9 Eisenstein Q(ω) Hermitian LDL∗ refutations inside the strictly positive
indecomposable interior c > 0. All algebraic, combinatorial, and rational-matrix cores are machinechecked in standalone zero-import Lean 4.36.0 (42 theorems, 0 sorry, 0 Classical.choice,
0 native_decide) alongside 18 zero-float SHA-256 certificates (AST_AUDIT = (0, 0, 0)) and
75 adversarial pytest checks (https://airr.science/papers/ARR-2026-5ZHATXVQT883M8XB/).

1


1

Introduction

A linear map Φ : Md (C) → Md (C) is positive (Φ ≥ 0) if Φ(X) ≥ 0 for every positive semidefinite
matrix X ∈ Md (C)+ , k-positive if idk ⊗ Φ is positive, completely positive (CP) if it is k-positive for
all k ≥ 1, and completely copositive (coCP) if Φ ◦ T is CP, where T denotes matrix transposition.
A positive map is decomposable if Φ = C1 + C2 ◦ T with C1 , C2 ∈ CP, and indecomposable
otherwise. Classical theorems of Størmer [13] and Woronowicz [15] show that every positive map
on M2 (C) (or between M2 (C) and M3 (C)) is decomposable, whereas Choi [2] gave the first explicit
indecomposable positive map on M3 (C). Subsequent work by Osaka [10, 11], Cho, Kye, and Lee [1],
Ha and Kye [7], and Chruściński and Sarbicki [3] established the three-parameter generalized Choi
family Φ[a, b, c] : M3 (C) → M3 (C) as the canonical testbed for indecomposable positive maps and
entanglement witnesses:
Φ[a, b, c](X) ii = aXii + bXi+2,i+2 + cXi+1,i+1 ,


Φ[a, b, c](X) ij = −Xij


(i ̸= j),

(1)

with indices taken modulo 3. By Cho, Kye, and Lee [1], for a, b, c ≥ 0, Φ[a, b, c] is positive if and
only if

a+b+c ≥ 2
and
a ≤ 1 =⇒ bc ≥ (1 − a)2 ,
(2)
completely positive if and only if a ≥ 2, completely copositive if and only if bc ≥ 1, and decomposable
if and only if a ≥ 2 or 4bc ≥ (2 − a)2 . On the boundary face c = 0, Φ[a, b, 0] is positive if and only if
a ≥ 1 and a + b ≥ 2, and is strictly indecomposable throughout the half-strip 1 ≤ a < 2, b ≥ 2 − a
(while remaining non-CP and non-decomposable into CP/coCP sums for all 0 ≤ a < 2, b > 0).
In a foundational paper, Müller-Hermes, Reeb, and Wolf [9] introduced tensor-stable positive
(TSP) maps: linear maps Φ such that Φ⊗n ≥ 0 for every n ≥ 1. While every CP and every coCP
map is trivially TSP, Müller-Hermes, Reeb, and Wolf [9] already constructed non-trivial TSP maps
(neither CP nor coCP) that are 2-positive or 2-copositive. The central open problem tied to the
long-standing question of whether non-positive-partial-transpose (NPT) bound entangled states
exist [4, 5] is instead the existence of essential TSP maps—TSP maps for which neither Φ nor T ◦ Φ
is 2-positive (in particular, indecomposable TSP maps) [9, 14]. Subsequent studies by Filippov
and Magadov [6] (characterizing n-TSP qubit maps), Müller-Hermes [8] (decomposability of tensor
powers), van der Eyden, Netzer, and De las Cuevas [14] (halos and undecidability of TSP maps),
and Park and Youn [12] (k-positivity under orthogonal symmetries) revealed both the extreme
fragility of tensor-power positivity and the scarcity of explicit all-n characterizations for non-trivial
indecomposable families such as Φ[a, b, c].
Main Contributions. We present a self-contained algebraic, combinatorial, and spectral analysis
of Φ[a, b, c]⊗n combining three complementary mechanisms that unconditionally eliminate TSP maps
across the entire c = 0 indecomposable face, prove b-uniform finite-copy collapse for every a < 2,
and establish finite-copy refutations in the strictly positive interior c > 0:
1. Universal Non-2-Positivity and All-n Partial-Transpose Non-Decomposability (Theorem 2.1). We give an explicit single rank-2 witness A with zero b-sector weight yielding a
b-independent proof of the classical Cho–Kye–Lee non-2-positivity of Φ[a, b, 0] (a < 2, b > 0),
and prove via Z3 cyclic-swap parity that for every n ≥ 1, Φ[a, b, 0]⊗n admits no finite sum
P
decomposition I⊆[n] CI ◦ TI with all CI ∈ CP.
2. Directed-Torus DAG Limit Law, Exact Max Cardinality 2n , and All-n Convergence
⃗ 3,n
aDAG
(n) → 2 (Theorem 3.1). Topological amplitude scaling on any acyclic support S ⊂ G
∗
2
d
(u,v)
n−d
(u,v)
eliminates all b-shifts as O(ε ) and isolates MS (a)uv = (−1) H
a H
. Combining a
Binomial Loewner Monotonicity Lemma (Lemma 3.1) with a complete 12-orbit classification
⃗ 3,2 proves the sharp 2-copy DAG-ansatz threshold aDAG
of all 29 = 512 subsets of G
(2) ≈
∗
1.71298487 (Q4 (a) = 0). Explicit self-contained supports S3 (|S3 | = 8) and S4 (|S4 | = 16)
with verbatim integer negative-Rayleigh witnesses and exact Bareiss–Sylvester fiber positivedefiniteness push aDAG
(3) > 1.950163 and aDAG
(4) > 1.997210 (99.8605% of a = 2), contrasting
∗
∗
2


with a∗ (Qn ) = 1 on the Boolean subcube. Crucially, two new universal all-n theorems close
the asymptotic DAG theory completely: the shift factorization Dn∗ Dn = (3I3 − J3 )⊗n proves
MS (2) ≻ 0, maxS DAG |S| = 2n , and aDAG
(n) < 2 for every n ≥ 1 (Theorem 3.1(e)); and
∗
⃗ 3,n with exact 3 × 3 Eisenstein transfer
an explicit 2n -vertex Markov twisted cube Tn ⊂ G
DAG
matrix proves limn→∞ a∗ (n) = 2 and b-uniform collapse of Φ[a, b, 0]⊗n for all b > 0 at
n ≥ ⌊(2a − 1)2 /(3(2 − a))⌋ + 2 (Theorem 3.1(f)).
3. Exact n-Copy Eisenstein Fourier Collapse Law and Interior c > 0 Refutations
(Theorem 4.1). A rank-2 Eisenstein Fourier family yields a closed-form 3-parameter n-copy
necessary condition proving total 2-copy collapse for 0 ≤ a ≤ 1, b > 0, the exact 2-copy boundary
bF (a) within the rank-2 Fourier ansatz, unconditional non-existence of TSP maps on the c = 0
face (explicitly separating immediate 2-copy failure on a + b = 2 from a + b > 2 with linear
(n)
asymptotics bF (a)), and five exact 9 × 9 Eisenstein Q(ω) Hermitian LDL∗ refutations in
the strictly positive indecomposable interior c > 0 with explicit small integer test parameters
t ∈ {2, 3, 3, 4, 2}.
Scope and Ansatz Qualifiers. Throughout this manuscript we distinguish carefully between
unconditional statements and ansatz-sharp thresholds: aDAG
(n) is exact within the directed-torus
∗
(n)
DAG scaling ansatz, and bF (a) is exact within the rank-2 Eisenstein Fourier ansatz. At every fixed
finite n ≥ 2, a narrow wedge between the DAG and Fourier obstruction regions remains unrefuted by
these two ansätze (Figure 2); asymptotically, however, Theorems 3.1(f) and 4.1(c) unconditionally
eliminate TSP maps across the entire c = 0 indecomposable face (with Theorem 3.1(f) delivering
a strictly stronger b-uniform collapse copy number for every a < 2). Whether any strictly interior
indecomposable map (c > 0, 0 < 4bc < (2 − a)2 ) is TSP remains open (Section 6).

2

Universal Non-2-Positivity and All-n Partial-Transpose NonDecomposability

Let CΦ := 2p,q=0 |p⟩⟨q| ⊗ Φ(|p⟩⟨q|) ∈ M9 (C) denote the unnormalized Choi matrix of Φ = Φ[a, b, c].
From (1), CΦ[a,b,c] decomposes into a direct sum of one 3 × 3 block and six 1 × 1 blocks indexed by
three disjoint sectors of Z3 × Z3 :
P

• Diagonal sector D := {(0, 0), (1, 1), (2, 2)}: the 3 × 3 principal block is T (a) := (a + 1)I3 − J3 ,
with eigenvalues a − 2 (eigenvector (1, 1, 1)⊤ ) and a + 1 (multiplicity 2).
• Forward-shift sector B := {(0, 1), (1, 2), (2, 0)} (pairs (p, i) with i ≡ p + 1 (mod 3), i.e., i + 2 ≡ p
(mod 3)): CΦ is diagonal with entries (b, b, b).
• Reverse-shift sector C := {(0, 2), (1, 0), (2, 1)} (pairs (p, i) with i ≡ p+2 (mod 3)): CΦ is diagonal
with entries (c, c, c).
Let VD := span{e(p,p) : p ∈ Z3 } ⊂ C3 ⊗ C3 denote the 3-dimensional subspace supported on D. For
n ≥ 1, the Choi matrix of Φ⊗n is CΦ⊗n on (C3 ⊗ C3 )⊗n ; for I ⊆ [n] := {1, . . . , n}, let TI denote
partial transposition on the subsystems in I.
Theorem 2.1 (Universal Non-2-Positivity and All-n PT Non-Decomposability). Let 0 ≤ a < 2 and
b > 0, and consider Φ = Φ[a, b, 0] on M3 (C).
(a) Single-witness b-independent non-2-positivity: As established classically by Cho, Kye, and
Lee [1], Φ[a, b, 0] is not 2-positive for any b > 0. Explicitly, the single rank-2 matrix
1 0 −1


A = 1 1 0 
0 1 1


3



(3)


satisfies det A = 0, rank(A) = 2, zero weight on the forward-shift sector B, and
⟨vec(A)|CΦ[a,b,0] |vec(A)⟩ = 3(a − 2) < 0,

(4)

strictly independent of b.
(b) All-n partial-transpose non-decomposability: For every integer n ≥ 1, Φ[a, b, 0]⊗n :
M3n (C) → M3n (C) cannot be written as a finite sum
Φ[a, b, 0]⊗n =

X

CI ◦ TI

(5)

I⊆[n]

with every CI : M3n (C) → M3n (C) completely positive. In particular, whenever Φ[a, b, 0]⊗n is
positive, it is strictly partial-transpose indecomposable (and in particular indecomposable).
Proof. (a) Direct evaluation gives det A = 1(1 − 0) − 0 + (−1)(1 − 0) = 0 with leading 2 × 2 minor
1, so rank(A) = 2 (Lean thm01). Writing v = vec(A) with vp,i = Ap,i , the B-sector entries are
(A0,1 , A1,2 , A2,0 ) = (0, 0, 0), eliminating b identically. On C, c = 0; on D, (A0,0 , A1,1 , A2,2 ) = (1, 1, 1),
so ⟨v|CΦ[a,b,0] |v⟩ = (1, 1, 1)((a+1)I3 −J3 )(1, 1, 1)⊤ = 3(a−2) < 0 (Lean thm02). Because rank(A) = 2,
|v⟩ has Schmidt rank 2, certifying (id2 ⊗ Φ[a, b, 0]) ̸≥ 0.
(b) Suppose for contradiction that (5) holds with every CI ∈ CP. Passing to Choi matrices gives
CΦ⊗n =

X

DITI ,

DI := CCI ≥ 0.

(6)

I⊆[n]

Partial transposition TI preserves all diagonal entries: (DITI )α,α = (DI )α,α ≥ 0 for every basis
multi-index α = ((p1 , i1 ), . . . , (pn , in )) ∈ (Z23 )n . Because c = 0, every α containing at least one
coordinate (pr , ir ) ∈ C satisfies (CΦ⊗n )α,α = 0. Non-negativity of each summand therefore forces
(DI )α,α = 0

∀I ⊆ [n], ∀α with ∃r ∈ [n] : (pr , ir ) ∈ C.

(7)

Since DI ≥ 0, every row and column of DI indexed by such an α vanishes identically.
Under transposition on a single factor, the cyclic swap σ(p, i) = (i, p) satisfies (p, i) ∈ B ⇐⇒
(i, p) ∈ C for every p ̸= i ∈ Z3 , and exactly one of (p, i), (i, p) lies in C (Lean thm03–thm04). Fix any
coordinate k ∈ [n] and restrict (6) to the 3-dimensional subspace
(k)

Wk := VD ⊗

O

span{e(0,1) } ⊂ (C3 ⊗ C3 )⊗n ,

r̸=k

where βr = (0, 1) ∈ B on every factor r =
̸ k. Because ⟨pr , ir |DITr |qr , jr ⟩ = ⟨qr , ir |DI |pr , jr ⟩, every
factor r ̸= k has pr = qr = 0 and ir = jr = 1, which is fixed by Tr . On factor k, ik = p and jk = q,
so:
• If k ∈
/ I, then (DITI )|Wk = DI |Wk ≥ 0 directly.
• If k ∈ I, then for every p ̸= q in Z3 ,
⟨(p, p), β|DITI |(q, q), β⟩ = ⟨(q, p), β|DI |(p, q), β⟩ = 0,
because among {(q, p), (p, q)} exactly one lies in C, so by (7) and DI ≥ 0 that row or column
of DI vanishes. Thus (DITI )|Wk is diagonal with entries (DI )((p,p),β),((p,p),β) ≥ 0, hence positive
semidefinite.
Summing over all 2n subsets I ⊆ [n] yields (CΦ⊗n )|Wk ≥ 0. Yet direct Kronecker evaluation gives
(CΦ⊗n )|Wk = bn−1 ((a + 1)I3 − J3 ), whose eigenvalue on (1, 1, 1)⊤ is bn−1 (a − 2) < 0 (Lean thm05), a
contradiction.

4


Remark 2.1 (Relation to Decomposability and Prior Literature). Theorem 2.1(b) rules out every
P
finite sum I⊆[n] CI ◦ TI with all CI ∈ CP (not merely convex combinations or standard two-term
decomposability C∅ + C[n] ◦ T[n] ), for every n ≥ 1, b > 0, and 0 ≤ a < 2—regardless of whether
Φ[a, b, 0]⊗n is positive. In accordance with standard terminology, “indecomposability” applies
to positive maps; for non-positive parameters (such as a < 1 or large n where Φ[a, b, 0]⊗n ̸≥ 0
by Theorems 3.1(f) and 4.1(c)), (5) expresses strict non-decomposability into CP/coCP partialtranspose sums. We note that an alternative pullback argument using a single rank-1 product input
|0⟩⟨0|⊗(n−1) and projection onto |1⟩⊗(n−1) can also deduce non-decomposability of Φ⊗n from singlecopy indecomposability whenever Φ(|0⟩⟨0|)11 > 0 (compare Müller-Hermes [8]); the Wk -support
proof above directly exhibits the exact 3 × 3 obstruction block bn−1 ((a + 1)I3 − J3 ) simultaneously
across all 2n partial-transpose sectors.

3

The Directed-Torus DAG Limit Law, Exact Cardinality 2n , and
All-n Convergence aDAG
(n) → 2
∗

Increasing b adds positive diagonal shifts to Φ[a, b, 0]⊗n (ρ), which might suggest that sufficiently large
b stabilizes tensor-power positivity for fixed a ∈ (1, 2). We prove that this intuition fails completely:
even as b → +∞, topological scalings supported on acyclic subgraphs of a directed 3-torus eliminate
every b-shift and push the obstruction threshold all the way to the CP boundary a = 2.
⃗ 3,n and DAG Limit Matrix). Let G
⃗ 3,n be the directed graph on
Definition 3.1 (Directed 3-Torus G
n
vertex set Z3 with directed edges
u −→ v ⇐⇒ v − u ∈ {0, 1}n \ {0}

(mod 3).

⃗ 3,n [S] contains no directed cycle; equivalently,
A subset S ⊆ Zn3 is a directed acyclic support (DAG) if G
⃗ 3,n [S] implies
S admits a topological ordering top : S → {0, 1, . . . , |S| − 1} such that u → v in G
0
n
top(u) < top(v). For S ⊆ Z3 and a ∈ R (with convention 0 := 1 at a = 0), define the |S| × |S| real
symmetric matrix
MS (a) u,v := (−1)dH (u,v) an−dH (u,v) =


h

(a + 1)I3 − J3

⊗n i
u,v

,

(8)

where dH (u, v) := |{k ∈ [n] : uk ̸= vk }| is the Hamming distance on Zn3 . Define the n-copy
DAG-ansatz threshold
⃗ 3,n with λmin (MS (a)) < 0 ,
aDAG
(n) := sup a ≥ 0 : ∃ acyclic S ⊆ G
∗


(9)

and for a fixed acyclic support S, define a∗ (S) := sup{a ≥ 0 : λmin (MS (a)) < 0}.
Before stating Theorem 3.1, we establish the exact Loewner monotonicity mechanism needed to
convert single-point positive-definiteness certificates into rigorous upper bounds on a∗ (S) over the
entire interval [a0 , ∞).
Lemma 3.1 (Binomial Loewner Monotonicity of MS (a)). Let n ≥ 1, S ⊆ Zn3 , and a0 ≥ 0. For any
nonempty subset I ⊊ [n] and any assignment c ∈ ZI3 , define the (n − |I|)-dimensional coordinate fiber
SI,c :=

c

uI c ∈ ZI3 : u ∈ S, uI = c .


Suppose MS (a0 ) ≻ 0 and for every nonempty proper subset I ⊊ [n] and every c ∈ ZI3 with SI,c ̸= ∅,
the lower-dimensional fiber matrix satisfies MSI,c (a0 ) ≥ 0. Then MS (a) ≻ 0 for every a ≥ a0 (and
hence a∗ (S) < a0 ).
Proof. Write T (a) := (a + 1)I3 − J3 = T (a0 ) + (a − a0 )I3 . Expanding the n-fold Kronecker
product and noting that for each I ⊆ [n] there is a coordinate-permutation unitary UI conjugating
N
N
(r)
(r) to I ⊗|I| ⊗ T (a )⊗(n−|I|) , we obtain
0
r∈I I3 ⊗
r∈I
/ T (a0 )
3
MS (a) = MS (a0 ) +

X

(a − a0 )|I|

M
c∈ZI3 : SI,c ̸=∅

∅̸=I⊊[n]

5

MSI,c (a0 ) + (a − a0 )n I|S| ,

(10)


where each direct sum is understood after permuting rows and columns of S by the value of uI ∈ ZI3 .
For every a ≥ a0 , (a − a0 )|I| ≥ 0, every fiber block MSI,c (a0 ) ≥ 0 by hypothesis, and MS (a0 ) ≻ 0;
therefore MS (a) ≻ 0 for all a ≥ a0 .
Theorem 3.1 (Directed-Torus DAG Limit Law, Classification, Cardinality 2n , and Convergence to
2). Let n ≥ 1 and a ∈ R.
⃗ 3,n is acyclic and λmin (MS (a)) < 0, then for every b > 0,
(a) Universal DAG limit law: If S ⊆ G
⊗n
Φ[a, b, 0] is not positive. Consequently, Φ[a, b, 0]⊗n fails positivity for every a < aDAG
(n) and
∗
every b > 0.
⃗ 3,2 , exactly 184
(b) Exhaustive 2-copy DAG classification: Among all 29 = 512 subsets of G
are acyclic, with cardinalities (1, 9, 36, 75, 63, 0, 0, 0, 0, 0) for |S| = 0, 1, . . . , 9 (in particular, no
subset of size ≥ 5 is acyclic). Under the order-36 symmetry group Z23 ⋊ (S2 × Z2 ) (translations,
coordinate swap, and edge-reversing negation u 7→ −u), the 183 nonempty DAGs decompose into
exactly 12 orbits (Table 1). The sharp 2-copy threshold within the directed-torus DAG scaling
ansatz is
aDAG
(2) ≈ 1.7129848701,
(11)
∗
the unique positive root of Q4 (a) := a4 −2a3 +2a2 −2a−1 = 0, uniquely attained (up to symmetry)
by the 18-element orbit of S2 = {(0, 2), (2, 0), (0, 0), (1, 1)}, with det MS2 (a) = (a2 −1)(a+1)2 Q4 (a)
and certified bracket aDAG
(2) ∈ (1.71298487, 1.71298488).
∗
(c) Self-contained n = 3, 4 DAG obstructions: The explicit topologically ordered 8-vertex
⃗ 3,3 and 16-vertex DAG S4 ⊂ G
⃗ 3,4 listed verbatim in (20)–(21) satisfy a∗ (S3 ) ∈
DAG S3 ⊂ G
(1.950163, 1.950164) and a∗ (S4 ) ∈ (1.997210, 1.997211), proved via explicit integer negativeRayleigh witnesses x(3) ∈ Z8 , x(4) ∈ Z16 and exact upper-bracket fiber positive definiteness,
yielding
aDAG
(3) > 1.950163,
∗

aDAG
(4) > 1.997210
∗

(99.8605% of a = 2).

(12)

⃗ 3,n is acyclic
(d) Boolean subcube barrier: For every n ≥ 1, the Boolean subcube Qn = {0, 1}n ⊂ G
n
n
of size 2 with λmin (MQn (a)) = (a − 1) for a ≥ 1 and λmin (MQn (a)) = (a − 1)(a + 1)n−1 < 0
for a ∈ [0, 1) (with 2n−1 negative eigenvalues for a ∈ (−1, 1)), giving a∗ (Qn ) = 1.
(e) Universal shift factorization, exact maximum cardinality 2n , and strict finite-n
Q
n
separation: For every n ≥ 1, the difference operator Dn := nk=1 (I − Sk ) on CZ3 (where
⃗ 3,n , the
(Sk f )(u) = f (u + ek )) satisfies Dn∗ Dn = (3I3 − J3 )⊗n . For every acyclic support S ⊆ G
block (Dn )|S×S is unit upper triangular in topological order; hence MS (2) ≻ 0 strictly,
⃗ 3,n acyclic
max |S| : S ⊆ G


= 2n

∀n ≥ 1,

(13)

and aDAG
(n) < 2 strictly for every finite n ≥ 1.
∗
(f) All-n convergence aDAG
(n) → 2 and b-uniform finite-copy collapse: For every n ≥ 1,
∗
n
the explicit 2 -vertex Markov twisted cube
Tn :=

u(b) ∈ Zn3 : b ∈ {0, 1}n , uk (b) ≡


Pk

j=1 bj

(mod 3)

⃗ 3,n
⊂ G

(14)

is acyclic (in lexicographic
order on b ∈ {0, 1}n ). Letting z := eiπ/3 = −ω 2 ∈ Z[ω] and defining
Pn
(s)
b
b
vn (u(b)) := s 1 z k=2 k for s ∈ {+1, −1}, the exact quadratic form for every n ≥ 1 and a ∈ R
is
4a − s
3s
(vn(s) )∗ MTn (a) vn(s) =
(2a − 1)n−1 −
(−3)n−1 .
(15)
2
2
Choosing s = +1 for odd n and s = −1 for even n, every n ≥ 2 satisfies
1

aDAG
(n)
∗

1 + 31− n−1
3 ln 3
≥ a∗ (Tn ) ≥
> 2−
−−−→ 2.
2
2(n − 1) n→∞
6

(16)


In particular, for every a ∈ [1, 2) and every integer
$

n ≥

(2a − 1)2
+ 2,
3(2 − a)
%

(17)

Φ[a, b, 0]⊗n is not positive simultaneously for every b > 0 (a b-uniform finite-copy collapse).
⃗ 3,n with topological ordering top : S → {0, . . . , |S| − 1}, and
Proof. (a) Fix an acyclic support S ⊂ G
P
let b > 0. For ε ∈ (0, 1), define the unnormalized pure vector |x(ε)⟩ = u∈S xu (ε)|u⟩ ∈ (C3 )⊗n by
xu (ε) := ε|S|−1−top(u) (u ∈ S) and xu (ε) := 0 (u ∈
/ S), and set ρ(ε) := |x(ε)⟩⟨x(ε)| ≥ 0. For u, v ∈ S,
let E(u, v) := {k ∈ [n] : uk = vk }. Expanding (1) over all subsets F ⊆ E(u, v) taking the b-shift
(uk + 2 ≡ uk − 1 (mod 3)) gives
Φ[a, b, 0]⊗n (ρ(ε)) u,v =


X

(−1)dH (u,v) a|E(u,v)|−|F | b|F | xu−eF (ε) xv−eF (ε),

(18)

F ⊆E(u,v)

where eF ∈ {0, 1}n is the indicator of F . Conjugating the S × S principal submatrix by D(ε) :=
diag(xu (ε)−1 )u∈S yields
D(ε) Φ[a, b, 0]⊗n (ρ(ε))|S×S D(ε) u,v = MS (a) u,v


+

X

(−1)dH (u,v) a|E(u,v)|−|F | b|F |

∅̸=F ⊆E(u,v)

xu−eF (ε) xv−eF (ε)
.
xu (ε)
xv (ε)

(19)
For any nonempty F
:= u − eF
:= v − eF .
∈
/ S
∈
/ S, then
⃗ 3,n [S], so top(u′ ) ≤ top(u) − 1
xu′ (ε)xv′ (ε) = 0. Otherwise u′ → u and v ′ → v are directed edges in G
and top(v ′ ) ≤ top(v) − 1, giving xu′ (ε)/xu (ε) ≤ ε and xv′ (ε)/xv (ε) ≤ ε. Thus every b-dependent
term in (19) is O(ε2 ) uniformly for fixed b > 0, so
⊆ E(u, v), set u′

, v′

If u′

or v ′

lim D(ε) Φ[a, b, 0]⊗n (ρ(ε))|S×S D(ε) = MS (a).

ε→0+

If λmin (MS (a)) < 0, then by eigenvalue continuity Φ[a, b, 0]⊗n (ρ(ε))|S×S has a negative eigenvalue
for small ε > 0, proving Φ[a, b, 0]⊗n ̸≥ 0.
For monotonicity in a < aDAG
(n): if a < 0, Φ[a, b, 0]⊗n (|0⟩⟨0|⊗n ) has diagonal entry abn−1 < 0
∗
DAG
at (0, 1, . . . , 1). If 0 ≤ a < a∗ (n), pick a′ ∈ (a, aDAG
(n)) and acyclic S with λmin (MS (a′ )) < 0, so
∗
P
Φ[a′ , b, 0]⊗n ̸≥ 0. Let P(X) := 2i=0 Xii |i⟩⟨i| be the entanglement-breaking diagonal pinching, so
Φ[a′ , b, 0] = Φ[a, b, 0]+(a′ −a)P. If Φ[a, b, 0]⊗n ≥ 0, evaluating on product inputs gives Φ[a, b, 0]⊗k ≥ 0
for every 0 ≤ k ≤ n. Expanding (Φ[a, b, 0] + (a′ − a)P)⊗n , each of the 2n summands is unitarily
conjugate (via factor permutation) to (a′ − a)n−k Φ[a, b, 0]⊗k ⊗ P ⊗(n−k) , which is positive because P
is entanglement-breaking (its Kraus operators |i⟩⟨i| have rank 1). Summing yields Φ[a′ , b, 0]⊗n ≥ 0,
a contradiction.
⃗ 3,2 has size ≤ 22 = 4, accounting
(b) By part (e) proved independently below, every acyclic subset of G
immediately for all zero counts at sizes 5, . . . , 9. Let G := Z23 ⋊ (S2 × Z2 ) (order 36) act on Z23 by
translations (u1 , u2 ) 7→ (u1 + t1 , u2 + t2 ), coordinate swap (u1 , u2 ) 7→ (u2 , u1 ), and negation u 7→ −u
⃗ 3,2 , while negation reverses every
(mod 3). Translations and swap are digraph automorphisms of G
directed edge (u → v ⇐⇒ −v → −u), hence preserves acyclicity; every element of G preserves
Hamming distance dH , so Mg·S (a) is permutation-similar to MS (a). Enumerating all 29 = 512
⃗ 3,2 (machine-checked inside the Lean 4 kernel in thm06–thm07 and cert03) yields exact
subsets of G
DAG counts (1, 9, 36, 75, 63, 0, 0, 0, 0, 0) and partitions the 183 nonempty DAGs into exactly 12
G-orbits listed completely in Table 1.
For S2 = ((0, 2), (2, 0), (0, 0), (1, 1)) (in Orbit 4A; strict topological order certified in Lean thm08),
 2
a
1 −a
 1
a2 −a

MS2 (a) = 
−a −a a2

1

1

7

1

1
1

.
1
a2



⃗ 3,2 under the order-36
Table 1: Complete 12-orbit classification of all 183 nonempty DAGs in G
2
symmetry group Z3 ⋊ (S2 × Z2 ) (Theorem 3.1(b); Lean thm06–thm17, cert03–cert04).
|S|

Orbit

Size

Canonical Representative

Exact det MS (a)

1

1A

9

{(0, 0)}

a2

0

2

1
1
1

rmax

2
2
2

2A
2B
2C

18
9
9

{(0, 0), (0, 1)}
{(0, 0), (1, 2)}
{(0, 0), (1, 1)}

a (a − 1)(a + 1)
(a − 1)(a + 1)(a2 + 1)
(a − 1)(a + 1)(a2 + 1)

3
3
3
3

3A
3B
3C
3D

36
18
18
3

{(0, 0), (0, 1), (1, 2)}
{(0, 0), (0, 1), (1, 0)}
{(0, 0), (0, 1), (1, 1)}
{(0, 0), (1, 2), (2, 1)}

a(a + 1)2 (a3 − 2a2 + 2a − 2)
a2 (a − 1)2 (a + 1)2
a2 (a − 1)2 (a + 1)2
(a − 1)2 (a + 1)2 (a2 + 2)

1.543689
1
1
1

4
4
4
4

4A
4B
4C
4D

18
18
18
9

{(0, 0), (0, 1), (1, 0), (2, 2)} ∼ S2
{(0, 0), (0, 1), (1, 0), (1, 2)}
{(0, 0), (0, 1), (1, 1), (1, 2)}
{(0, 0), (0, 1), (1, 0), (1, 1)} = Q2

(a − 1)(a + 1)3 Q4 (a)
(a − 1)(a + 1)3 (a2 − a − 1)(a2 − a + 1)
(a − 1)(a + 1)3 (a2 − a − 1)(a2 − a + 1)
(a − 1)4 (a + 1)4

1.712985
1.618034
1.618034
1

The involution swapping (0, 2) ↔ (2, 0) splits MS2 (a) into the 1 × 1 antisymmetric block (a2 − 1)
and the 3 × 3 symmetric quotient

√
√ 
a2√+ 1 − 2 a
2


N3 (a) = −√ 2 a
a2
1  , det N3 (a) = (a2 + 1)(a4 − 1) − 2a4 − 2a2 − 4a = (a + 1)2 Q4 (a)
2
2
1
a
(Lean thm09–thm10). Moreover, Q4 (a) < 0 on [0, 1] (Lean thm11), Q′4 (a) = 2(a − 1)(2(a − 1)2 +
3(a − 1) + 2) > 0 on (1, ∞) (Lean thm12), and Q4 (171298487/108 ) < 0 < Q4 (171298488/108 ) (Lean
thm13), uniquely locating the positive root aDAG
(2) ∈ (1.71298487, 1.71298488). For every 1-, 2-, 3-,
∗
⃗ 3,2 , every 1-dimensional fiber has size ≤ 2 (Lean thm17), so its fiber matrix
and 4-vertex DAG
in
G


a −1
is either (a) or −1
≻ 0 for all a > 1. At a0 = 171298488/108 > 1, every one of the 12 orbit
a
representatives (and all 183 nonempty DAGs) is verified
strictly positive definite by exact rational
√
1+ 5
⊤
LDL (cert03, matching Table 1’s roots ≤ φ = 2 < aDAG
(2) < a0 ). By Lemma 3.1, MS (a) ≻ 0
∗
for all a ≥ a0 and all 184 DAGs, proving aDAG
(2)
∈
(1.71298487,
1.71298488) without gaps.
∗
⃗ 3,n (n = 3, 4), we run a multi(c) Discovery algorithm: To discover high-threshold 2n -vertex DAGs in G
start randomized-greedy + 1-out/1-in local search: each restart generates a random permutation
of Zn3 , greedily inserts vertices maintaining acyclicity (checked by sink-peeling) until reaching a
maximal DAG of size 2n , and then iteratively attempts single-vertex replacements (S \ {u}) ∪ {w}
(topping up if size < 2n ) whenever acyclicity is preserved and λmin (MS ′ (acur )) < 0, updating acur
by bisection. This algorithm yields the following explicit supports listed in strict topological order
(strictly improving the v1 supports 1.950079 and 1.997061):
S3 = (2, 0, 1), (0, 0, 0), (1, 1, 1), (0, 1, 2),
⃗ 3,3 ,
(1, 1, 2), (2, 1, 0), (0, 2, 1), (1, 2, 2) ⊂ G


(20)

S4 = (0, 2, 0, 0), (0, 1, 1, 0), (1, 2, 1, 1), (0, 2, 2, 1), (1, 2, 2, 2), (1, 0, 0, 0),
(2, 0, 1, 1), (0, 0, 2, 1), (0, 0, 0, 1), (1, 0, 1, 2), (1, 1, 2, 0), (1, 0, 2, 1),

⃗ 3,4 .
(2, 1, 0, 1), (1, 1, 0, 2), (2, 2, 1, 2), (2, 0, 2, 2) ⊂ G

(21)

Strict topological acyclicity of both S3 (|S3 | = 8) and S4 (|S4 | = 16) is verified directly in the Lean 4
kernel (thm18, thm21). For the lower endpoints, the explicit exact integer vectors
x(3) = (−1828, −1828, −2881, −2881, −5000, 3932, 2791, −1745)⊤ ∈ Z8 ,

(22)

x(4) = (−229, −236, −534, −346, 907, 1173, 1737, −2000,
− 1415, −857, −587, −1144, −472, −464, −339, 223)⊤ ∈ Z16
8

(23)


satisfy (x(3) )⊤ MS3 (1950163/106 ) x(3) < 0 and (x(4) )⊤ MS4 (1997210/106 ) x(4) < 0 (and a fortiori at
the v1 thresholds 1950079/106 and 1997061/106 ), certified directly in exact cleared-denominator
integer arithmetic inside the Lean 4 kernel (thm19–thm20, thm22–thm23) and in cert05–cert06.
(3)
(4)
For the upper endpoints a∗ (S3 ) < a0 := 1950164/106 and a∗ (S4 ) < a0 := 1997211/106 , we
apply Lemma 3.1:
• Every 1-dimensional fiber of S3 or S4 is acyclic of size ≤ 2, hence strictly PD for all a > 1.
⃗ 3,2 , hence strictly PD for all a > aDAG
• Every 2-dimensional fiber of S3 or S4 is a DAG in G
(2) ≈
∗
(3)
(4)
1.7130 by part (b), and in particular at both a0 and a0 .
• For S4 , all 4 × 3 = 12 three-dimensional fibers (S4 ){r},c (r ∈ {0, 1, 2, 3}, c ∈ Z3 ; cardinalities 4 to
(3)

(4)

7) together with MS3 (a0 ) and MS4 (a0 ) are certified strictly positive definite via exact fractionfree Bareiss–Sylvester leading principal minors directly inside the Lean 4 kernel (thm24) and
cross-checked by exact rational LDL⊤ (cert05–cert06; minimum 3D-fiber eigenvalue ≥ 0.4888).
By Lemma 3.1, MS3 (a) ≻ 0 for all a ≥ 1950164/106 and MS4 (a) ≻ 0 for all a ≥ 1997211/106 ,
completing the exact brackets a∗ (S3 ) ∈ (1.950163, 1.950164) and a∗ (S4 ) ∈ (1.997210, 1.997211).
Direct 27 × 27 exact rational LDL⊤ evaluation of Φ[195/100, 10, 0]⊗3 (ρ(10−4 )) confirms finite-b
negativity explicitly (cert05).
(d) On Qn = {0, 1}n , every edge u → u+e strictly increases

k uk , so Qn is acyclic. Since MQn (a) =

k
n−k
, its exact eigenvalues are (a−1) (a+1)
with multiplicity nk (0 ≤ k ≤ n; Lean thm25).
For a ≥ 1, 0 ≤ a − 1 < a + 1, so λmin = (a − 1)n ≥ 0; for a ∈ [0, 1), λmin = (a − 1)(a + 1)n−1 < 0,
P
with k odd nk = 2n−1 negative eigenvalues across a ∈ (−1, 1), giving a∗ (Qn ) = 1.
(e) On CZ3 , let (S1 f )(x) := f (x + 1 mod 3) be the forward cyclic shift and D1 := I3 − S1 . Because
S1 + S1∗ = J3 − I3 , we have


a −1
−1 a

P

⊗n

D1∗ D1 = (I3 − S1∗ )(I3 − S1 ) = 2I3 − (S1 + S1∗ ) = 3I3 − J3 = T (2)
(Lean thm26). Taking the n-fold Kronecker product gives Dn∗ Dn = (3I3 − J3 )⊗n , where Dn =
Qn
P
Zn
|F |
3 supported on an acyclic subset
k=1 (I − Sk ) =
F ⊆[n] (−1) SeF . Thus for any vector v ∈ C
⃗ 3,n ,
S⊆G
v ∗ MS (2) v = ∥Dn v∥22 ≥ 0.
⃗ 3,n ,
Suppose v ∗ MS (2)v = 0, so Dn v = 0. If v ̸= 0, then supp(v) ⊆ S is a nonempty finite DAG in G
∗
∗
∗
hence admits a sink u ∈ supp(v) (maximizing top). For every nonempty F ⊆ [n], u → u + eF is a
⃗ 3,n , so u∗ + eF ∈
directed edge in G
/ supp(v) and hence v(u∗ + eF ) = 0. Evaluating Dn v at u∗ gives
0 = (Dn v)(u∗ ) = v(u∗ ) +

(−1)|F | v(u∗ + eF ) = v(u∗ ) ̸= 0,

X
∅̸=F ⊆[n]

a contradiction (equivalently, (Dn )|S×S is unit upper triangular in topological order). Therefore
⃗ 3,n . Consequently,
MS (2) ≻ 0 strictly for every acyclic S ⊆ G
|S| = rank(MS (2)) ≤ rank (3I3 − J3 )⊗n


= 2n ,

⃗ 3,n has finitely many acyclic supports
with equality attained by Qn (and Tn ), proving (13). Since G
and every one satisfies MS (2) ≻ 0, continuity of eigenvalues yields aDAG
(n) < 2 strictly for every
∗
finite n ≥ 1.
⃗ 3,n [Tn ] and let k0 ∈ [n] be
(f) Acyclicity of Tn : Let u(b) → u(b′ ) be any directed edge in G
′
the first coordinate with uk0 (b ) ̸= uk0 (b). Setting u0 := 0, we have uk0 −1 (b′ ) = uk0 −1 (b) and
uk0 (b′ ) − uk0 (b) ≡ 1 (mod 3), whence b′k0 − bk0 ≡ 1 (mod 3). Since bk0 , b′k0 ∈ {0, 1}, this forces
bk0 = 0 and b′k0 = 1 (Lean thm27), while bj = b′j for j < k0 . Hence b <lex b′ strictly, proving that Tn
is acyclic of size 2n with lexicographic topological ordering.
9


√

Exact 3 × 3 Eisenstein transfer matrix: Let z := eiπ/3 = −ω 2 = 1+i2 3 , which satisfies z 2 = z − 1,
z̄ = 1 − z, z z̄ = 1, and z̄ 2 = −z (Lean thm28). For s ∈ {+1, −1}, n ≥ 1, and d ∈ Z3 , define the
partial quadratic sums
qn(s) (d) :=

b,b′ ∈{0,1}n
un (b′ )−un (b)≡d
(s)

(s)

(s)

n
Y

(s)

vn (u(b)) vn(s) (u(b′ ))

X

T (a)uk (b), uk (b′ ) ,

k=1

(mod 3)

(s)

(s)

so that (vn )∗ MTn (a)vn = qn (0) + qn (1) + qn (2). At n = 1, direct summation over b1 , b′1 ∈ {0, 1}
(s)
gives q1 = (2a, −s, −s)⊤ . Passing from n to n + 1, the residue updates as dn+1 ≡ dn + (b′n+1 − bn+1 )
(mod 3), where (b′n+1 , bn+1 ) contributes weight 1 + |z|2 = 2 for b′ = b (∆d = 0), weight z for (1, 0)
(∆d = +1), and weight z̄ for (0, 1) (∆d = −1), multiplied by a if dn+1 = 0 and by −1 if dn+1 ∈ {1, 2}.
(s)
(s)
Hence qn+1 = W (a) qn for all n ≥ 1, where
2a az̄ az


W (a) = −z −2 −z̄  .
−z̄ −z −2




Define the three explicit vectors e+ (a) := (2a, −z, −z̄)⊤ , e− := (0, 1 + z̄, 1 + z)⊤ , and e0 :=
(1, −z, −z̄)⊤ . Direct 3 × 3 multiplication over Z[a, z]/(z 2 − z + 1) gives the exact eigenrelations (Lean
thm29–thm31):
W (a) e+ (a) = (2a − 1) e+ (a),

W (a) e− = −3 e− ,

W (a) e0 = 0,

together with the exact denominator-free decomposition
(s)

2(2a − 1) q1

= (4a − s) e+ (a) − s(2a − 1) e− + 2a(s − 2) e0 .

Applying W (a)n−1 and taking the entry sum (1, 1, 1)·—using (1, 1, 1)e+ (a) = 2a − 1, (1, 1, 1)e− = 3,
and (1, 1, 1)e0 = 0—yields for every n ≥ 1 (Lean thm32 by induction on n − 1):


2(2a − 1) (vn(s) )∗ MTn (a) vn(s) = (2a − 1) (4a − s)(2a − 1)n−1 − 3s(−3)n−1 .
Dividing by 2(2a − 1) (and extending by polynomial continuity to a = 1/2) establishes (15).
(s)
(s)
Since MTn (a) is real symmetric, (vn )∗ MTn (a)vn < 0 implies λmin (MTn (a)) < 0 (indeed, at
(s)
(s)
least one of Re vn or Im vn has strictly negative Rayleigh quotient). Taking s = +1 for odd n and
(s)
(s)
s = −1 for even n makes −s(−3)n−1 = −3n−1 < 0, so (vn )∗ MTn (a)vn < 0 whenever


3
2a − 1

n−1

>

4a + 1
.
3

For every a ∈ [1, 2), (4a + 1)/3 < 3, so any a satisfying (3/(2a − 1))n−1 ≥ 3—i.e., a ≤ 12 (1 +
ln 3
31−1/(n−1) )—yields λmin (MTn (a)) < 0. Using 1 − e−x < x with x = n−1
gives (16). Finally,
3
n−1 ≥ 1 + (n − 1)x shows
writing 2a−1
= 1 + 2(2−a)
2a−1 and applying Bernoulli’s inequality (1 + x)
2(2a−1)
that (3/(2a − 1))n−1 > (4a + 1)/3 holds unconditionally whenever (n − 1) 2(2−a)
, i.e.,
2a−1 >
3
2

n > 1 + (2a−1)
3(2−a) (proved in cleared-denominator integer form in Lean thm33), yielding (17) and
b-uniform collapse via part (a).

4

Exact n-Copy Fourier Collapse Law and Interior c > 0 Refutations

While Theorem 3.1 eliminates the half-strip a < aDAG
(n) uniformly in b > 0 (and sweeps out every
∗
a < 2 at b-uniform finite n via Tn ), at any fixed small copy number n it leaves open the near-CP
10


(a) Optimal 4-vertex DAG S2 ⊂ G⃗3, 2

(b) Convergence of b → + ∞ DAG thresholds to a = 2
100

(0,2)

Second coordinate u2 ∈ ℤ3

CP-boundary gap 2 − a * (S)

0

2

(1,1)

3

1+(0, 1)

+(1, 1)
(2,0)

2

0

1

0.2870

10−1

0.04984

10−2

Boolean subcube Qn: 2 − a * (Qn) = 1
0.002790
Analytic Tn(99.86%
bound 32 (1
of−
2)3−1/(n − 1)) (Thm. 2(f))
Markov twisted cube Tn: 2 − a * (Tn)

(0,0)

Explicit DAGs S1, … , S4: 2 − a * (Sn)

+(1, 0)

0

1

2

1

2

First coordinate u1 ∈ ℤ3

3

4

5

6

7

8

Tensor-power copy number n

⃗ 3,2 with topologiFigure 1: (a) Optimal 4-vertex acyclic support S2 = {(0, 2), (2, 0), (0, 0), (1, 1)} ⊂ G
cal ranks r ∈ {0, 1, 2, 3}; every induced shift edge strictly increases r. (b) Convergence of the b → +∞
CP-boundary gap 2 − a∗ (S) across copy numbers n: explicit DAGs S1 , . . . , S4 (2 − a∗ (S4 ) < 0.00279,
99.8605% of a = 2), the Markov twisted cube Tn (n = 1, . . . , 8) with its proved analytic upper bound
3
−1/(n−1) ) → 0 (Theorem 3.1(f)), and the flat Boolean subcube barrier 2 − a (Q ) = 1.
∗
n
2 (1 − 3
sliver a ∈ [aDAG
(n), 2). We now analyze an explicit rank-2 Fourier test family over the Eisenstein
∗
integers Z[ω] (ω = e2πi/3 , ω 2 + ω + 1 = 0) that provides tight finite-n boundaries near a = 2, resolves
the entire c = 0 face independently, and certifies 2-copy non-positivity inside the strictly positive
indecomposable interior c > 0.
Define the orthogonal Fourier vectors |χ0 ⟩ := (1, 1, 1)⊤ and |χ1 ⟩ := (1, ω, ω 2 )⊤ in C3 , with
⟨χ0 |χ0 ⟩ = ⟨χ1 |χ1 ⟩ = 3 and ⟨χ0 |χ1 ⟩ = 0.
Lemma 4.1 (Exact Single-Copy Fourier Action of Φ[a, b, c]). For every a, b, c ∈ R, the map
Φ = Φ[a, b, c] satisfies:
⟨χ0 |Φ(|χ0 ⟩⟨χ0 |)|χ0 ⟩ = ⟨χ1 |Φ(|χ1 ⟩⟨χ1 |)|χ1 ⟩ = 3(a + b + c − 2),

(24)

⟨χ0 |Φ(|χ1 ⟩⟨χ1 |)|χ0 ⟩ = ⟨χ1 |Φ(|χ0 ⟩⟨χ0 |)|χ1 ⟩ = 3(a + b + c + 1),

(25)

⟨χ0 |Φ(|χ0 ⟩⟨χ1 |)|χ1 ⟩ = 3 (a − 2) + bω + cω̄ .

(26)


Moreover, letting u := a − 2, |u + bω + cω̄|2 = |u + bω̄ + cω|2 = u2 + b2 + c2 − ub − uc − bc.
Proof. Since |χ0 ⟩⟨χ0 | = J3 , (1) gives Φ(J3 ) = (a + b + c + 1)I3 − J3 , with eigenvalues a + b + c − 2
on |χ0 ⟩ and a + b + c + 1 on |χ1 ⟩. Similarly, (|χ1 ⟩⟨χ1 |)ij = ω i−j , so Φ(|χ1 ⟩⟨χ1 |) = (a + b +
c + 1)I3 − |χ1 ⟩⟨χ1 |, proving (24)–(25). For (26), (|χ0 ⟩⟨χ1 |)ij = ω̄ j ; on diagonal (i, i), (1) yields
aω̄ i + bω̄ i+2 + cω̄ i+1 = (a + bω + cω̄)ω̄ i (since ω̄ 2 = ω), and off-diagonal (i ̸= j) yields −ω̄ j .
P
P
Contracting with ⟨χ0 | and |χ1 ⟩ gives 2i=0 (a + bω + cω̄) − i̸=j 1 = 3((a − 2) + bω + cω̄). Finally,
4|u + bω + cω̄|2 = (2u − b − c)2 + 3(c − b)2 = 4(u2 + b2 + c2 − ub − uc − bc) (Lean thm34).
Theorem 4.1 (Exact n-Copy Fourier Collapse Law and Interior c > 0 Refutations). Let n ≥ 2 and
a, b, c ≥ 0 with a + b + c ≥ 2.
(a) Exact 3-parameter n-copy necessary condition: Testing Φ[a, b, c]⊗n on the unnormalized
rank-1 positive semidefinite test matrix |Ψn (t)⟩⟨Ψn (t)|, where
|Ψn (t)⟩ := |0⟩ ⊗ |χ0 ⟩⊗(n−1) + t |1⟩ ⊗ |χ1 ⟩⊗(n−1)

(t > 0),

and compressing to span{|0⟩ ⊗ |χ0 ⟩⊗(n−1) , |1⟩ ⊗ |χ1 ⟩⊗(n−1) } implies that Φ[a, b, c]⊗n ≥ 0 only if
h

a(a + b + c − 2)n−1 +

√

bc (a + b + c + 1)n−1
11

i2

≥ (a − 2) + bω + cω̄

2(n−1)

.

(27)


(b) Total 2-copy collapse for a ≤ 1 and exact 2-copy Fourier-ansatz boundary on c = 0:
Setting c = 0 and n = 2, (27) reduces to P2 (a, b) ≥ 0, where
P2 (a, b) := (a2 − 1)b2 + (2a2 + 1)(a − 2)b + (a2 − 1)(a − 2)2 .

(28)

Consequently:
• For every 0 ≤ a ≤ 1 and every b > 0, P2 (a, b) < 0, so Φ[a, b, 0]⊗2 is never positive (in
particular, Φ[1, 6, 0]⊗2 ̸≥ 0).
• For every a ∈ (1, 2), within the rank-2 Fourier ansatz Φ[a, b, 0]⊗2 fails positivity whenever
(2 − a) 2a2 + 1 + 3(4a2 − 1)
b < bF (a) :=
.
2(a2 − 1)
p


√

(29)

√

7
6
In particular, bF (5/4) = 11+4
≈ 5.39575, bF (3/2) = 11+4
≈ 2.07980, and bF (7/4) =
4
10
√
19+4 15
≈ 0.78391.
44

(c) Unconditional non-existence of TSP maps across the c = 0 indecomposable face: Let
a ∈ [1, 2) and b > 0 with a + b ≥ 2. Then Φ[a, b, 0] is never tensor-stable positive:
• Boundary line a + b = 2 (including Choi’s original map Φ[1, 1, 0]): (27) already fails at n = 2
for every a ∈ [1, 2), since 0 < 3(2 − a)2 .
• Strict interior a + b > 2: defining the strict excess ratio
b2 + (2 − a)b + (2 − a)2
3b(2 − a)
= 1+
> 1,
2
(a + b − 2)
(a + b − 2)2

R(a, b) :=

Φ[a, b, 0]⊗n fails positivity for every integer
2 ln a
n > 1+
,
ln R(a, b)

$

n ≥

and unconditionally for

(a2 − 1)(a + b − 2)2
+ 2. (30)
3b(2 − a)
%

(n)

Furthermore, for fixed a ∈ (1, 2) and n ≥ 2, let bF (a) denote the unique root b > 2 − a of
R(a, b)n−1 = a2 (the exact n-copy threshold within the rank-2 Fourier ansatz, so that (27)
(n)
fails on [2 − a, bF (a))). As n → ∞,
(n)

bF (a) =

3(2 − a)
2−a
(n − 1) +
+ O(n−1 ).
2 ln a
2

(31)

(d) Strictly interior (c > 0) indecomposable 2-copy refutations: Inequality (27) is violated at
n = 2 on an open neighborhood of the c = 0 face inside the strictly positive, strictly indecomposable
cone (a + b + c ≥ 2, 4bc < (2 − a)2 , c > 0). In particular, exact 9 × 9 Eisenstein Q(ω) Hermitian
LDL∗ certificates (and Lean 2×2 Gram proofs) verify strict 2-copy non-positivity at the following
five interior benchmark triples with explicit small integer test parameters t:


1
1, 1, 10


t=2

,


1
1, 2, 20


t=3

,


1
3
2 , 1, 50 t=3 ,


1
1, 3, 100


t=4


,


1
6
5 , 1, 25 t=2 .

Proof. (a) Write |v0 ⟩ := |0⟩ ⊗ |χ0 ⟩⊗(n−1) , |v1 ⟩ := |1⟩ ⊗ |χ1 ⟩⊗(n−1) , so |Ψn (t)⟩ = |v0 ⟩ + t|v1 ⟩, and set
M := Φ[a, b, c]⊗n (|Ψn (t)⟩⟨Ψn (t)|). On the first qutrit, Φ(|0⟩⟨0|)00 = a, Φ(|0⟩⟨0|)11 = b, Φ(|1⟩⟨1|)00 =
c, Φ(|1⟩⟨1|)11 = a, and Φ(|0⟩⟨1|)01 = −1. Applying Lemma 4.1 to the n − 1 Fourier registers yields
the exact 2 × 2 Gram compression Grs := ⟨vr |M |vs ⟩:
G00 = 3n−1 a(a + b + c − 2)n−1 + t2 c(a + b + c + 1)n−1 ,


G11 = 3n−1 b(a + b + c + 1)n−1 + t2 a(a + b + c − 2)n−1 ,


G01 = −t · 3n−1 (a − 2) + bω + cω̄
12

n−1

,

G10 = G01 .


If M ≥ 0, then G00 G11 ≥ |G01 |2 for every t > 0. Setting An := a(a + b + c − 2)n−1 ≥ 0 and
Bn := (a + b + c + 1)n−1 > 0,
b
G00 G11
= A2n + bcBn2 + An Bn 2 + ct2 .
9n−1 t2
t


For b, c√ > 0, minimizing over t > 0 at t2∗ = b/c (AM–GM) yields inf t>0 G00 G11 /(9n−1 t2 ) =
(An + bc Bn )2 . For c = 0 (letting t → +∞) or b = 0 (letting t → 0+ ), the infimum equals A2n .
Requiring this infimum to be at least |G01 |2 /(9n−1 t2 ) = |(a − 2) + bω + cω̄|2(n−1) yields (27).
(b) At c = 0, n = 2, (27) reads a2 (a + b − 2)2 ≥ (a − 2)2 − b(a − 2) + b2 , whose difference is P2 (a, b)
(Lean thm35). For 0 ≤ a ≤ 1 and b > 0, a2 − 1 ≤ 0 and (2a2 + 1)(a − 2)b < 0, so P2 (a, b) < 0 strictly
(Lean thm37; direct 9 × 9 refutation of Φ[1, 6, 0]⊗2 at t = 4 in cert10). For 1 < a < 2, P2 (a, b) is
convex in b with exact discriminant (2a2 + 1)2 (2 − a)2 − 4(a2 − 1)2 (2 − a)2 = 3(4a2 − 1)(2 − a)2 > 0
(Lean thm36), yielding the larger root bF (a) in (29). Since P2 (a, 2 − a) = −3(2 − a)2 < 0, we have
P2 (a, b) < 0 on [2 − a, bF (a)). Exact rational brackets for bF (5/4), bF (3/2), bF (7/4) are certified in
Lean thm41 and cert11.
(c) If a + b = 2 (a ∈ [1, 2)), then at n = 2 the left-hand side of (27) vanishes while the
right-hand side equals b2 + (2 − a)b + (2 − a)2 = 3(2 − a)2 > 0 (Lean thm38), proving immediate
2-copy failure. If a + b > 2, dividing (27) by (a + b − 2)2(n−1) gives a2 ≥ R(a, b)n−1 , where
(b2 + (2 − a)b + (2 − a)2 ) − (a + b − 2)2 = 3b(2 − a) > 0 (Lean thm39). Taking logarithms yields
n > 1 + 2 ln a/ ln R(a, b), and Bernoulli’s inequality (1 + q/p)n−1 ≥ 1 + (n − 1)q/p (Lean thm40)
yields the integer upper bound in (30). For fixed a ∈ (1, 2) and n ≥ 2, b 7→ R(a, b) decreases strictly
(n)
from +∞ (as b → (2 − a)+ ) to 1 (as b → +∞), so R(a, b)n−1 = a2 has a unique root bF (a) > 2 − a.
Expanding ln R(a, b) as b → ∞ gives
p

2 ln a
3(2 − a) 6(2 − a)2
= ln 1 +
+
+ O(b−3 )
n−1
b
b2

!

=

3(2 − a) 3(2 − a)2
+
+ O(b−3 ),
b
2b2

whose inversion gives (31) (verified at n = 101 in cert13).
(d) For any a ∈ [1, 2) and b < bF (a), both sides of (27) at n = 2 are continuous in c ≥ 0 with
strict failure at c = 0, so failure persists on an open interval c ∈ (0, cmax (a, b)) inside 4bc < (2 − a)2 .
For all five benchmark triples at t ∈ {2, 3, 3, 4, 2}, strict positivity, strict indecomposability, and
strict 2 × 2 Gram negativity are verified in Lean thm42, and full 9 × 9 Eisenstein Q(ω) Hermitian
LDL∗ negative pivots are certified in cert14.

5

Complementarity of DAG and Fourier Obstructions

Theorems 3.1 and 4.1 play genuinely complementary roles at every finite copy number n ≥ 2 (certified
in cert15 and illustrated in Figures 2–3):
• Large-b regime (DAG strictly dominates Fourier): At fixed a ∈ (1, 2), the Fourier collapse
2 ln a
copy number nF (a, b) ∼ 3(2−a)
b grows linearly without bound as b → +∞, so at any fixed n
(n)

the Fourier test (27) passes once b ≥ bF (a) (e.g., (a, b) = (3/2, 10) at n = 2; (19/10, 100) at
n = 3; (199/100, 1000) at n = 4). By contrast, Theorem 3.1(c) and Theorem 3.1(f) certify failure
uniformly for all b > 0, with a flat b-independent copy number n0 (a) (n0 (3/2) = 3, n0 (7/4) = 5,
n0 (19/10) = 13 on Tn ; Figure 3(a)).
• Near-CP small-b regime and c > 0 interior (Fourier dominates DAG): For a ∈
(n)
[aDAG
(n), 2) and moderate b < bF (a), every n-copy DAG matrix MS (a) is positive definite
∗
(e.g., (7/4, 1/2) at n = 2; (49/25, 1/10) at n = 3), yet Theorem 4.1 directly certifies failure and
further penetrates the strictly positive interior c > 0 (Figure 3(b)).

13


Exact n = 2 Obstruction Diagram on the c = 0 Indecomposable Face (1 ≤ a < 2, a + b ≥ 2)
8
n = 2 Fourier boundary bF(a) (Thm. 3(b))
(3)

Forward-shift parameter b

7

Refuted Φ[1, 6, 0]⊗2
(bF(1) = +∞)

6

n = 3 Fourier curve bF (a)
(4)

n = 4 Fourier curve bF (a)

DAG only
(Thm. 2)

n = 2 DAG threshold a DAG
(2) ≈ 1.7130
*
n = 3 DAG a * (SUnrefuted
3 ) ≈ 1.9502

at n = 2
(swept out
for n ≥ 3)

5
4
3

Both DAG
& Fourier

2
1

Fourier
only

Non-positive (a + b < 2)

0
1.0

1.2

1.4

1.6

1.8

2.0

Diagonal parameter a

Figure 2: Exact 2-copy obstruction phase diagram on the c = 0 indecomposable face (1 ≤ a < 2,
a + b ≥ 2). Within their respective ansätze, Theorem 3.1(b) (DAG scaling, red/purple) rules out
1 ≤ a < aDAG
(2) ≈ 1.7130 uniformly in b > 0, while Theorem 4.1(b) (rank-2 Fourier, blue/purple)
∗
rules out b < bF (a) (with bF (1) = +∞, refuting Φ[1, 6, 0]⊗2 ≥ 0). The narrow wedge unrefuted at
(n)
n = 2 (yellow) is swept out at higher n by both bF (a) and the DAG thresholds aDAG
(n) → 2.
∗

6

Formal Verification, Trust Boundary, Reproducibility, and Open
Problems

To provide full transparency between machine-checked formal proofs, exact rational computation, and
human-verified operator-algebraic analysis, our AIRR.SCIENCE archive (https://airr.science/
papers/ARR-2026-5ZHATXVQT883M8XB/) ships a two-layer zero-float verification bundle whose exact
trust boundary is summarized in Table 3.
1. Standalone Zero-Import Lean 4.36.0 Formalization (lean/ChoiTensorPowers.lean): 42
constructive theorems (thm01–thm42) compiled under lean -DwarningAsError=true with zero
external imports (Init-only), 0 sorry, 0 Classical.choice, 0 native_decide, and axioms restricted strictly to subsets of [propext, Quot.sound] (verified in data/lean_axioms_audit.txt).
2. AST-Audited Zero-Float Python Verifier (src/verify_choi_exact.py): Pure Python
standard library (int, Fraction, exact Q(ω)), passing AST_AUDIT = (0, 0, 0) (zero float literals, zero float/numeric-library references, zero true-division / operators). It generates 18 deterministic SHA-256 certificates (cert01–cert18, Table 4) in data/verification_report.json (SHA256
1893170d66a1af457011358a0e1df6f62553ed3ad1962da00eb72d72668655fa), independently crosschecked by 75 adversarial unit tests (tests/test_choi_exact.py).
Open Problems. With both the maximum acyclic cardinality (max |S| = 2n ) and the limit
limn→∞ aDAG
(n) = 2 now unconditionally resolved by Theorems 3.1(e)–(f), three concrete open
∗
problems remain:
(n): While the Markov twisted cube Tn proves 2 − aDAG
(n) =
1. Optimal decay rate of 2 − aDAG
∗
∗
−1
O(n ) (and exhibits 2 − a∗ (Tn ) ≈ O(n−2 ) numerically across n ≤ 8), the explicit supports
14


(b) Interior c > 0 failure band at a = 1 (ℚ(ω) LDL * )

10

2

Fourier $n_F( 3/2$, b)$
$b$-uniform $T_n$ ( 3/2$): $n_0=3$
Fourier $n_F( 7/4$, b)$

$b$-uniform $T_n$ ( 7/4$): $n_0=5$
Fourier $n_F( 19/10$, b)$
$b$-uniform $T_n$ ( 19/10$): $n_0=13$

Indecomposable (0 < bc < 14 )

101

Certified n = 2 Fourier failure (c > 0)

0.30

Reverse-shift parameter c

Certified collapse copy number n

(a) Fourier nF(a, b) vs.\ b-uniform Tn bound n0(a)

Decomposability boundary bc = 1/4

0.25

0.20

0.15

1 ), t = 2
(1, 1, 10

0.10

1 ), t = 3
(1, 2, 20
1 ), t = 4
(1, 3, 100

0.05

0.00
5

10

15

20

25

30

35

40

1.0

Forward-shift parameter b

1.5

2.0

2.5

3.0

Forward-shift parameter b

Figure 3: (a) Comparison of minimal Fourier collapse copy number nF (a, b) (growing linearly
in b) against the b-uniform Markov twisted-cube copy number n0 (a) (horizontal dashed lines,
Theorem 3.1(f)). (b) Cross-section a = 1 in the (b, c)-plane showing the strictly positive, strictly
indecomposable band 0 < bc < 1/4 (b + c ≥ 1) and the certified 2-copy Fourier failure region
extending strictly into c > 0, with three exact 9 × 9 Eisenstein LDL∗ benchmark points.
Table 2: Summary of certified thresholds, witnesses, and collapse bounds across Theorems 2.1–4.1.
Regime / Result

Exact Witness / Mechanism

Certified Value / Bracket

Provenance

Non-2-positivity (a < 2, ∀b > 0) Rank-2 A, det A = 0
⟨vec A|C|vec A⟩ = 3(a − 2) < 0
Thm. 2.1(a), thm01–02
(k)
⊗(n−1)
All-n PT non-decomp. (n ≥ 1) Wk = VD ⊗ e(0,1)
λmin = bn−1 (a − 2) < 0
Thm. 2.1(b), thm03–05
2-copy DAG max (|S| = 3)
a3 − 2a2 + 2a − 2 = 0
a∗ (2; 3) ∈ (1.543689, 1.543690)
Thm. 3.1(b), thm16
2-copy DAG global (|S| = 4)
Q4 (a) = a4 − 2a3 + 2a2 − 2a − 1 aDAG
(2) ∈ (1.71298487, 1.71298488) Thm. 3.1(b), thm06–17
∗
3-copy DAG (|S3 | = 8)
S3 , x(3) in (20), (22)
a∗ (S3 ) ∈ (1.950163, 1.950164)
Thm. 3.1(c), thm18–24
4-copy DAG (|S4 | = 16)
S4 , x(4) in (21), (23)
a∗ (S4 ) ∈ (1.997210, 1.997211)
Thm. 3.1(c), thm21–24
Boolean subcube Qn (∀n)
(a − 1)k (a + 1)n−k
a∗ (Qn ) = 1 (2n−1 neg. eigs)
Thm. 3.1(d), thm25
∗ D = (3I − J )⊗n
Max DAG size (∀n ≥ 1)
Dn
max |S| = 2n , aDAG
(n) < 2
Thm. 3.1(e), thm26
n
3
3
∗
Markov cube Tn (∀n ≥ 2)
W (a) over Z[z], s = ±1
aDAG
(n) → 2, b-uniform n0 (a)
Thm. 3.1(f), thm27–33
∗
2-copy Fourier (a ≤ 1, ∀b > 0)
P2 (a, b) < 0
Total collapse (Φ[1, 6, 0]⊗2 ̸≥ 0)
Thm. 4.1(b), thm35–37
2-copy Fourier (a = 54 , 32 , 74 )
bF (a) in (29)
5.39575, 2.07980, 0.78391
Thm. 4.1(b), thm41
n-copy Fourier (a + b ≥ 2, c = 0) R(a, b)n−1 > a2
nF ( 32 , 3) = 3, nF ( 32 , 10) = 7
Thm. 4.1(c), thm38–40
Interior c > 0 indecomp. (n = 2) 9 × 9 Q(ω) LDL∗ (t ∈ {2, 3, 4}) All 5 triples strictly fail
Thm. 4.1(d), thm42

S1 , . . . , S4 achieve gaps 1.000, 0.287, 0.0498, 0.00279. Does 2 − aDAG
(n) decay exponentially in
∗
n?
2. Exact finite-n threshold outside the DAG and rank-2 Fourier ansätze: For fixed n = 2,
does the true b → +∞ non-positivity threshold of Φ[a, b, 0]⊗2 coincide with aDAG
(2) ≈ 1.7130,
∗
or can higher-rank / non-DAG test states penetrate the yellow wedge of Figure 2?
closure: For fixed b, c > 0 and a ≥ 1, the dominant left-hand
3. Strictly interior
√ (c > 0) TSPn−1
term in (27) is bc(a + b + c + 1)
, whereas the right-hand side satisfies |(a − 2) + bω + cω̄|n−1 <
n−1
(a + b + c + 1)
. Thus the rank-2 Fourier family refutes Φ[a, b, c]⊗n only at finite n near c = 0,
and genuinely higher-rank or multipartite witnesses will be required to decide whether any
strictly interior indecomposable generalized Choi map (0 < 4bc < (2 − a)2 , c > 0) can be an
essential TSP map.
AI Assistance Disclosure. Manuscript drafting, symbolic exploration, Lean 4 formalization,
zero-float Python verification scripting, and adversarial test construction were carried out by the
author with assistance from Google Antigravity. As detailed in Table 3, all 42 finite algebraic,
combinatorial, root-bracketing, transfer-matrix, and Bareiss–Sylvester positive-definiteness cores are
independently machine-checked by the Lean 4.36.0 kernel (and cross-checked by the 18 zero-float
15


Table 3:
Transparent Lean-vs.-Python-vs.-Analytic
5ZHATXVQT883M8XB v2.
Claim / Component

Machine-Checked Layer

Thm. 2.1 (rank-2 witness A, Lean thm01–thm05; Python
cert01–cert02
Z3 swap bijection,
bn−1 (a − 2) < 0)
Thm. 3.1(a) & Lem. 3.1
(DAG scaling limit &
Binomial Monotonicity)

Python finite-b 9 × 9,
27 × 27 checks (cert05,
cert16–cert17)

Thm. 3.1(b)–(c) (512-subset Lean thm06–thm24; Python
counts, S2 quartic, S3 /S4
cert03–cert06
acyclicity, witnesses
x(3) , x(4) , Bareiss PD of
S3 , S4 and all 12 3D fibers)

Trust

Boundary

for

ARR-2026-

Analytic / Prose-Proved Bridge
Choi-matrix duality for 2-positivity and CP/PT
sum decomposition (6)–(7).
Exact ε → 0+ limit (19), eigenvalue continuity,
factor-permutation conjugation,
entanglement-breaking pinching.
12-orbit symmetry equivalence under
Z23 ⋊ (S2 × Z2 ) and invocation of Lemma 3.1 on
[a0 , ∞).

Thm. 3.1(d)–(f) (Qn ,
D1∗ D1 = 3I3 − J3 , Tn
acyclicity, W (a) eigenbasis,
all-n closed form (15),
Bernoulli collapse (17))

Lean thm25–thm33; Python
cert07–cert09 (n ≤ 5 full
2n × 2n matrix check)

Kronecker lift Dn∗ Dn = (3I3 − J3 )⊗n , sink
argument for MS (2) ≻ 0, transfer-matrix
(s)
(s)
identification qn+1 = W (a)qn , real-symmetry
extraction of λmin < 0.

Thm. 4.1 (Eisenstein
modulus, P2 , discriminant,
a ≤ 1, a + b = 2, ratio gap,
Bernoulli, bF brackets, 5
interior Gram refutations)

Lean thm34–thm42; Python
cert10–cert15 (incl. full
9 × 9 Q(ω) LDL∗ )

Lemma 4.1 matrix contractions, 2 × 2 Gram
compression, AM–GM infimum over t > 0, large-n
logarithmic expansion (31).

Python certificates), while the operator-algebraic and asymptotic limiting bridges are established
analytically in the text.

References
[1] Sung Je Cho, Seung-Hyeok Kye, and Sa Ge Lee. Generalized Choi maps in three-dimensional
matrix algebra. Linear Algebra and its Applications, 171:213–224, 1992.
[2] Man-Duen Choi. Positive semidefinite biquadratic forms. Linear Algebra and its Applications,
12(2):95–100, 1975.
[3] Dariusz Chruściński and Gniewomir Sarbicki. Entanglement witnesses: construction, analysis
and classification. Journal of Physics A: Mathematical and Theoretical, 47(48):483001, 2014.
[4] David P. DiVincenzo, Peter W. Shor, John A. Smolin, Barbara M. Terhal, and Ashish V.
Thapliyal. Evidence for bound entangled states with negative partial transpose. Physical Review
A, 61(6):062312, 2000.
[5] Wolfgang Dür, J. Ignacio Cirac, Maciej Lewenstein, and Dagmar Bruß. Distillability and partial
transposition in bipartite systems. Physical Review A, 61(6):062313, 2000.
[6] Sergey N. Filippov and Kamil Yu. Magadov. Positive tensor products of qubit maps and
n-tensor-stable positive qubit maps. Journal of Physics A: Mathematical and Theoretical,
50(5):055301, 2017.
[7] Kil-Chan Ha and Seung-Hyeok Kye. One-parameter family of indecomposable optimal entanglement witnesses arising from generalized Choi maps. Physical Review A, 84(2):024302,
2011.
[8] Alexander Müller-Hermes. Decomposability of linear maps under tensor powers. Journal of
Mathematical Physics, 59(10):102203, 2018.
16


Table 4:
Complete SHA-256 digests of all 18
data/verification_report.json (AST_AUDIT = (0, 0, 0)).
Cert

Verified Scope

zero-float

certificates

in

Canonical SHA-256 Digest

cert01 Thm. 2.1(a): rank-2 witness A, det A = 0,
b-independence
cert02 Thm. 2.1(b): Z3 swap bijection & Wk
negativity
⃗ 3,2 counts, 12 orbits,
cert03 Thm. 3.1(b): 512-subset G
all 183 LDL⊤
cert04 Thm. 3.1(b): S2 quartic Q4 & 3-vertex cubic
brackets
cert05 Thm. 3.1(c): S3 (8v) witness x(3) , 2D fibers,
27 × 27 finite-b
cert06 Thm. 3.1(c): S4 (16v) witness x(4) & all 12 3D
fibers PD
cert07 Thm. 3.1(d): Boolean subcube Qn barrier
(n = 1, . . . , 4)
cert08 Thm. 3.1(e): shift factorization D1∗ D1 &

c2ab3ff01249d0c1c21b32f948226658cd822154224bd4282e333311ae587275
5b22c0360cc05ffbf059ddc877f28def0a443a7481538d0b6c3d451f5bedd416
d428b323ff79f986f943e702c22d252f2bc5473e9c429f1745266a661d61d152
cb6504060133439853cdefa02c03e4e4dc2e22e98cf4e3168cb41756e35add1c
120fb741eea2ad435be79d83bf85fe670b2c8763a14901813968c7533a420881
f55c8c4e1e9ca387a36ff4d2579726a7191d9cd0f1dd7b282b991efd7ffa0531
1b120446363ac8a2d25d3dd89a7087014dfa56ab1aba6c9a282840d70b7be1ac
43fc7f0ad31d99ab1835be113a8afde50f43d888fe7d2d47f075e21e2e11b807

n−1

cert09
cert10
cert11
cert12
cert13
cert14
cert15
cert16
cert17
cert18

det MS (2) = 3n2
Thm. 3.1(f): Markov cube Tn closed form
(n ≤ 5) & b-uniform n0
Thm. 4.1(a)–(b): Lemma 4.1 & Φ[1, 6, 0]⊗2
9 × 9 refutation
Thm. 4.1(b): exact rational brackets for
bF (5/4), bF (3/2), bF (7/4)
Thm. 4.1(c): boundary a + b = 2 failure &
finite-n benchmarks
(101)
Thm. 4.1(c): linear asymptotic bF
(a)
verification
Thm. 4.1(d): five interior c > 0 9 × 9 Q(ω)
LDL∗ refutations
Sec. 5: finite-n DAG vs. Fourier
complementarity benchmarks
Thm. 3.1(a)–(b): direct 9 × 9 finite-b S2
refutation (b = 100)
Thm. 3.1(f): direct 27 × 27 finite-b T3 refutation
(b = 100)
Sec. 6: self-contained AST audit AST_AUDIT =
(0, 0, 0)

26ac7db0c3aad56401e757032845e862b039639279caf2ee6bd3f986aeacee6c
de78b241d48c8896d0dc97d5534898424b1321c57a6df09714c72de531f58fd8
bd73995b969194c032837d4e1bfac5cf48c58e8dd7027b4e9c8076493af9ec27
6c47bffceeacb36d028e131b5b38d0c8ae80d22c927c300bff4877c7e2501109
0fef96021ad679832ed86f589b7650eee87214ed143bc12c954545f72128dc35
7a4a13f4747e3724160efe7204748e5e0da688855e25f2967365a89661ef8c89
c12bbd3bee802a8ca8bd57b64849a81bc914ba25cd28a227cba2943e4efe0a4a
b2f5b9df3993a8dd4d8ede62e79aee02a560187acd43ef058ad5597b1020c35e
79bc32027a8054db8254c7021777d4729c038566b23bba4509d95df8b343b565
9a73445adf40743b8cbb7d8da516916b39e6abdcbf3a5b11fc008eb8f011ed27

[9] Alexander Müller-Hermes, David Reeb, and Michael M. Wolf. Positivity of linear maps under
tensor powers. Journal of Mathematical Physics, 57(1):015202, 2016.
[10] Hiroyuki Osaka. Indecomposable positive maps in low dimensional matrix algebras. Linear
Algebra and its Applications, 153:73–83, 1991.
[11] Hiroyuki Osaka. A class of extremal positive maps in 3 × 3 matrix algebras. Publications of the
Research Institute for Mathematical Sciences, 28(5):747–756, 1992.
[12] Sang-Jun Park and Sang-Gyun Youn. k-positivity and Schmidt number under orthogonal group
symmetries. Quantum Information Processing, 23:162, 2024.
[13] Erling Størmer. Positive linear maps of operator algebras. Acta Mathematica, 110:233–278,
1963.
[14] Mirte van der Eyden, Tim Netzer, and Gemma De las Cuevas. Halos and undecidability of
tensor stable positive maps. Journal of Physics A: Mathematical and Theoretical, 55(26):264006,
2022.
[15] Stanisław L. Woronowicz. Positive maps of low dimensional matrix algebras. Reports on
Mathematical Physics, 10(2):165–183, 1976.

17

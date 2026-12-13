# The Universal Strongly Regular Graph Quantum Ricci Master Equation: The mu = 2 Curvature Phase Transition, Exact Sporadic-Group Curvatures up to Fischer Fi_22, and Cospectral BSM Separation

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-2F5ZQCTWKZ803TTQ/](https://airr.science/papers/ARR-2026-2F5ZQCTWKZ803TTQ/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-2F5ZQCTWKZ803TTQ/ARR-2026-2F5ZQCTWKZ803TTQ-v1.pdf](https://airr.science/papers/ARR-2026-2F5ZQCTWKZ803TTQ/ARR-2026-2F5ZQCTWKZ803TTQ-v1.pdf)
- **AIRR Identifier:** `ARR-2026-2F5ZQCTWKZ803TTQ` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery curvature, strongly regular graphs, quantum Markov semigroups, Davies graphs, phase transition, Moore graphs, sporadic simple groups, Fischer Fi22, cospectral graphs, Chang graphs, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.62/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20262f5zqctwkz803ttq.v1](https://n2t.net/ark:/77985/a1arr20262f5zqctwkz803ttq.v1)

## How to Cite

> Lluis Eriksson (2026). The Universal Strongly Regular Graph Quantum Ricci Master Equation: The mu = 2 Curvature Phase Transition, Exact Sporadic-Group Curvatures up to Fischer Fi_22, and Cospectral BSM Separation. AIRR.SCIENCE, ARR-2026-2F5ZQCTWKZ803TTQ (v1). https://airr.science/papers/ARR-2026-2F5ZQCTWKZ803TTQ/

```bibtex
@article{arr_2026_2f5zqctwkz803ttq,
  author  = {Lluis Eriksson},
  title   = {{The Universal Strongly Regular Graph Quantum Ricci Master Equation: The mu = 2 Curvature Phase Transition, Exact Sporadic-Group Curvatures up to Fischer Fi_22, and Cospectral BSM Separation}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-2F5ZQCTWKZ803TTQ (v1)},
  url     = {https://airr.science/papers/ARR-2026-2F5ZQCTWKZ803TTQ/},
}
```

## Abstract

We prove that on every connected non-complete strongly regular graph G = srg(v, k, lambda, mu) (mu >= 1, v >= 5, 2 <= k < v - 1) and every vertex w in V, the k x k nonlocal Quantum Bochner-Sherman-Morrison (BSM) matrix M^(w)(G) of the canonical diagonal-basis Davies quantum Markov semigroup L_G collapses identically to an exact quadratic polynomial in the adjacency matrix A:= A_{N(w)} of the local neighborhood graph N(w): M^(w)(G) = (1/mu)(A^2 - lambda A) + ((2k + lambda)/4 - k/mu + 1) I_k - (1/2 - 1/mu + (v - 1)/(vk)) J_k. This single master identity collapses v^3-dimensional complete Bakry-Emery Ricci curvature problems to scalar parabola evaluations f(x) = x(x - lambda)/mu + (2k + lambda)/4 - k/mu + 1 over x in spec(A|_{1^perp}), yielding four exact classification theorems: (1) Exact mu = 1 Law and Sharp mu = 2 Curvature Phase Transition: Every mu = 1 SRG (including all Moore graphs) strictly breaks the universal nonlocal triangle ceiling lambda/4 + 1/v with exact global curvature kappa_BE^cb(L_G) = 1 - (2k - lambda)/4 (C_5: 0, Petersen: -1/2, Hoffman-Singleton: -5/2, hypothetical Moore-57: -55/2). Among all triangle-free SRGs (lambda = 0), mu = 2 is a sharp phase transition: kappa = 1 - k/2 <= 0 for mu = 1, whereas every mu >= 2 triangle-free SRG (Clebsch 1/16, Gewirtz 1/56, M_22 1/77, Higman-Sims 1/100, and any hypothetical mu >= 2 instance) unconditionally saturates the ceiling at kappa = 1/v > 0. (2) Unconditional Parabola Theorem and Sporadic Simple Group Tower: Completing the square proves the N(w)-independent lower bound lambda_min(M^(w)|_{1^perp}) >= lambda/4 + (k/2 - k/mu + 1 - lambda^2/(4mu)), establishing exact global ceiling saturation kappa = lambda/4 + 1/v in one line for all Conference graphs (t >= 2, hence all Paley graphs P(q) for q >= 9), all Kneser graphs KG(n, 2) (n >= 6), all Symplectic Polar Graphs Sp(2m, q) (m >= 2, prime power q >= 2), and the entire Sporadic Simple Group SRG tower: Schlafli (E_6, 137/54), GQ(2,4) (31/108), GQ(3,9) (57/112), McLaughlin (20.8M Choi, 4127/550), Suzuki (5.66B Choi, 44551/1782), Conway Co_2 (12.17B Choi, 217351/2300), and Fischer Fi_22 (43.24B Choi, 157951/3510). Conversely, any mu >= 2 SRG breaking the ceiling must satisfy lambda^2 > 2k(mu - 2). (3) Local-Spectrum Closure of Boundary Families: Using the exact spectrum of A_{N(w)}, we prove global ceiling saturation for all Generalized Quadrangles GQ(s, t) (s, t >= 1, including rook graphs K_m x K_m) and all Triangular Graphs T(n) = J(n, 2) (n >= 4). (4) Cospectral Quantum BSM Distinguishing Power: Although cospectral SRGs share identical global adjacency spectra and identical ground curvature kappa_BE^cb, their excited BSM spectra f(spec(A_{N(w)}|_{1^perp})) completely separate non-isomorphic cospectral families: Rook K_4 x K_4 vs. Shrikhande on srg(16, 6, 2, 2) (excited gaps 15/16 vs. 7/16), and a full 4-way separation of T(8) and all three Chang graphs on srg(28, 12, 6, 4) (13/4 < 11/2 - sqrt(5) < 5 - sqrt(3) < 7/2, with Chang_3 attaining the exact parabola vertex 13/4). All 20 all-parameter algebraic theorems are verified in standalone zero-Mathlib Lean 4.36.0 (-DwarningAsError=true, zero sorry) paired with an AST-audited zero-float Q suite (6 suites across 16 concrete SRGs up to 50-vertex Hoffman-Singleton, 8 direct operator-level Cartan Schur matches, and exact Faddeev-LeVerrier plus LDL^T cospectral separations).

## Full Text

AIRR.SCIENCE · ARR-2026-2F5ZQCTWKZ803TTQ v1 [Mathematics] 7 Dec 2026

The Universal Strongly Regular Graph Quantum Ricci
Master Equation: The µ = 2 Curvature Phase Transition,
Exact Sporadic-Group Curvatures up to Fischer F i22,
and Cospectral BSM Separation
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
We prove that for every strongly regular graph G = srg(v, k, λ, µ) (µ ≥ 1) equipped with its
symmetric diagonal-basis Davies quantum Markov semigroup LG (a = b = 12 ), the k × k nonlocal
Quantum Bochner–Sherman–Morrison (BSM) matrix M (w) (G) at any vertex w ∈ V reduces
identically to a universal quadratic polynomial in the adjacency matrix A := AN (w) of its first
subconstituent N (w):


1 2
2k + λ k
1
1
v−1
M (w) (G) =
A − λA +
− + 1 Ik −
− +
Jk .
µ
4
µ
2 µ
vk
This single master identity collapses v 3 -dimensional complete Bakry–Émery Ricci curvature
problems to scalar parabola evaluations f (x) = x(x−λ)
+ 2k+λ
− µk + 1 over x ∈ spec(A|1⊥ ),
µ
4
yielding four exact classification theorems:
1. Exact µ = 1 Law and Sharp µ = 2 Curvature Phase Transition: Every µ = 1 SRG (including
all Moore graphs) strictly breaks the universal nonlocal triangle ceiling λ4 + v1 with exact global
2k−λ
curvature κcb
(C5 : 0, Petersen: − 12 , Hoffman–Singleton: − 52 , hypothetical
BE (LG ) = 1 −
4
Moore-57: − 55
).
Among
all
triangle-free
SRGs (λ = 0), µ = 2 is a sharp phase transition:
2
k
1
1
cb
κBE = 1 − 2 ≤ 0 for µ = 1, whereas every µ ≥ 2 triangle-free SRG (Clebsch 16
, Gewirtz 56
,
1
1
M22 77 , Higman–Sims 100 , and any hypothetical µ ≥ 2 instance) unconditionally saturates
1
the ceiling at κcb
BE = v > 0.
2. Unconditional Parabola Theorem and Sporadic Simple Group Tower: Completing the square
λ2
proves the N (w)-independent lower bound λmin (M (w) |1⊥ ) ≥ λ4 + ( k2 − µk + 1 − 4µ
), establishing
λ
1
cb
exact global ceiling saturation κBE (LG ) = 4 + v in one line for all Conference graphs (t ≥ 2,
hence all Paley graphs P (q) for q ≥ 9), all Kneser graphs KG(n, 2) (n ≥ 6), all Symplectic
Polar Graphs Sp(2m, q) (m ≥ 2, q ≥ 2), and the entire Sporadic Simple Group SRG tower:
4127
44551
Schläfli (E6 , 137
54 ), McLaughlin (20.8M Choi, 550 ), Suzuki (5.66B Choi, 1782 ), Conway Co2
217351
157951
(12.17B Choi, 2300 ), and Fischer F i22 (43.24B Choi, 3510 ). Conversely, any µ ≥ 2 SRG
breaking the ceiling must satisfy λ2 > 2k(µ − 2).
3. Local-Spectrum Closure of Boundary Families: Using the exact spectrum of AN (w) , we prove
global ceiling saturation for all Generalized Quadrangles GQ(s, t) (s, t ≥ 1, including rook
graphs Km × Km ) and all Triangular Graphs T (n) = J(n, 2) (n ≥ 4).
4. Cospectral Quantum BSM Distinguishing Power: Although cospectral SRGs share identical
global adjacency spectra and identical ground curvature κcb
BE , their excited BSM spectra
f (spec(AN (w) |1⊥ )) completely separate non-isomorphic cospectral families: Rook K4 × K4
7
vs. Shrikhande on srg(16, 6, 2, 2) (excited gaps 15
a full 4-way separation of T (8)
16 vs. 16 ), and
√
√
13
and all three Chang graphs on srg(28, 12, 6, 4) ( 4 < 11
−
5
< 5 − 3 < 27 , with Chang3
2
attaining the exact parabola vertex 13
4 ).

1


All 20 all-parameter algebraic theorems are verified in standalone zero-Mathlib Lean 4.36.0
(-DwarningAsError=true, zero sorry) paired with an AST-audited zero-float Q suite (6 suites
across 16 concrete SRGs up to 50-vertex Hoffman–Singleton, 8 direct operator-level Cartan Schur
matches, and exact Faddeev–LeVerrier plus LDLT cospectral separations).

1

Introduction

Strongly regular graphs srg(v, k, λ, µ) form the central structural hub of algebraic graph theory, finite
geometry, and sporadic finite simple groups [2, 3]: every vertex has k neighbors, every adjacent pair
shares λ common neighbors, and every non-adjacent pair shares µ common neighbors. In quantum
information and noncommutative geometry, the complete Bakry–Émery Ricci curvature κcb
BE (LG )
[1, 4, 5] of the canonical diagonal-basis Davies generator LG on a v-vertex graph G is defined via a
v 3 × v 3 Hermitian Choi generalized eigenvalue problem—a scale reaching 4.32 × 1010 dimensions on
the 3510-vertex Fischer F i22 rank-3 graph.
In [6, 7], the Nonlocal Quantum Bochner–Sherman–Morrison (BSM) Formula collapsed each
Cartan weight-ew block from (2v −2)×(2v −2) to a dw ×dw matrix M (w) (G) on RN (w) , yielding exact
curvature laws for hypercubes, bipartites, rook graphs, and all nine Cartan–Killing Lie-algebraic root
(w)
systems. Yet for a general r-regular graph, computing the 2-hop Schur matrix Q2hop still requires
(w)

summing over all non-neighbors z ∈
/ {w} ∪ N (w) with varying denominators cz = |N (w) ∩ N (z)|.
The starting breakthrough of the present paper is the observation that on every strongly regular
(w)
graph srg(v, k, λ, µ) (µ ≥ 1), every non-neighbor z has the exact same 2-hop denominator cz ≡ µ.
Consequently, the sum over all v − k − 1 non-neighbors collapses algebraically into a quadratic
polynomial in the adjacency matrix A := AN (w) of the local neighborhood graph N (w) alone
(Theorem 2.1). This unlocks:
• an exact, N (w)-independent Parabola Ceiling-Saturation Criterion that resolves Paley/Conference
graphs, Kneser graphs KG(n, 2), Symplectic Polar Graphs Sp(2m, q), and the entire Sporadic
Simple Group SRG tower up to Fischer F i22 in one line of arithmetic (Figure 1 and Table 1);
• a sharp µ = 2 Curvature Phase Transition separating all µ = 1 Moore/no-C4 SRGs (κcb
BE ≤ 0,
1
ceiling-breaking) from all µ ≥ 2 triangle-free SRGs (κcb
=
>
0,
ceiling-saturating);
BE
v
• exact local-spectrum saturation for all Generalized Quadrangles GQ(s, t) and Triangular Graphs
T (n); and
• Cospectral Quantum BSM Distinguishing Power (Figure 2): whereas the global adjacency
spectrum of an SRG depends solely on (v, k, λ, µ) and cannot tell cospectral SRGs apart, the
excited spectrum of the quantum BSM operator M (w) (G) is an exact quadratic image of the
local subconstituent spectrum AN (w) , separating K4 × K4 from Shrikhande and separating T (8)
from all three Chang graphs!

2

The Universal Strongly Regular Graph Quantum Ricci Master
Equation

Recall from [6, Theorem 2.1] that for any connected k-regular simple graph G = (V, E) on v = |V | ≥ 3
vertices with symmetric uniform Davies rates rij = 12 1{i,j}∈E ,
n

o

(w)
κcb
(G) , κ1×1 (G) ,
BE (LG ) = min min λmin M


w∈V

2

(1)


(b) Exact SRG Curvatures Across 103 to 4.3 × 1010 Choi Dim

(a) Sharp μ = 2 Phase Transition (Triangle-Free SRGs)

Triangular T(n) (n ≥ 4): (n − 2)/4 + 1/v
Symplectic polar Sp(2m, 2)

Gewirtz
(1/56)

M22
(1/77)

C5 (0)

cb
Exact curvature κBE
(G) (log scale)

cb
Complete Bakry-Emery curvature κBE
(symlog)

Paley P(q) (q ≥ 9): (q − 5)/16 + 1/q

Clebsch
(1/16)

10−1

Higman-Sims
(1/100)

0

−10

−1

Petersen (−1/2)

−100

Hoffman-Singleton
(−5/2)

−101

102

Suzuki

McLaughlin
Schläfli (E6)

100
Sp(4, 3)

5

GQ(3, 9)

Moore-57
(−55/2)

μ ≥ 2 (triangle-free): κ = 1/v > 0

3

Fischer Fi22
(43.2B Choi)

101

μ = 1 (Moore): κ = 1 − k/2 ≤ 0

2

Conway Co2

Sporadic & geometric SRGs

10

20

60

104

103

Degree k (log scale)

105

106

107

108

109

1010

1011

Full quantum Choi dimension dChoi = v 3 (log scale)

Figure 1: (a) Sharp µ = 2 curvature phase transition for triangle-free SRGs (λ = 0, Theorem 3.1):
every µ = 1 Moore graph drops linearly to 1 − k2 ≤ 0, whereas every µ ≥ 2 triangle-free SRG
saturates the positive ceiling v1 > 0. (b) Exact complete Bakry–Émery curvatures across 103 to
4.32 × 1010 Choi dimensions (dChoi = v 3 ), unifying Paley P (q), Triangular T (n), Symplectic Polar
Sp(2m, 2), and the Sporadic Simple Group SRG tower through Fischer F i22 .
(w)

(w)

N (w) has entries
where M (w) (G) = Mbare − Q2hop − v−1
vk Jk on R

2 + 2k + Twu
(w) 
,
Mbare uu =

(
(w) 
Mbare uv =

4

(w) 

Q2hop uv =

X

1u∼z 1v∼z
(w)

z ∈{w}∪N
/
(w)
(w)
cz >0

− 12
+ 12

u ∼ v,
u ̸∼ v (u ̸= v),

c(w)
= |N (w) ∩ N (z)|,
z

,

cz

(2)
(3)

and κ1×1 (G) = min{b,c}∈E ( k2 + T4bc ), where Tuv := |N (u) ∩ N (v)| denotes the number of common
neighbors (triangles on edge {u, v}).
Theorem 2.1 (Universal SRG Quantum Ricci Master Equation & Parabola Bound). Let G =
srg(v, k, λ, µ) be any connected non-complete strongly regular graph (µ ≥ 1, v ≥ 5, 2 ≤ k < v − 1).
Fix any vertex w ∈ V and let A := AN (w) ∈ {0, 1}k×k be the adjacency matrix of the induced
λ-regular first subconstituent N (w).
1. Exact Master Identity: The k × k BSM matrix M (w) (G) equals
M (w) (G) =


1 2
A − λA +
µ


2k + λ k
− + 1 Ik −
4
µ


1 1 v−1
− +
Jk .
2 µ
vk


(4)

2. Exact Spectrum Reduction: Since A1k = λ1k and Jk 1k = k1k , 1k is an exact eigenvector of
M (w) (G) with eigenvalue λ0 = λ4 + v1 (the universal nonlocal triangle ceiling), while on 1⊥
k,
spec M (w) (G)|1⊥ = f (x) : x ∈ spec(A|1⊥ ) ,


k

k

f (x) :=

x(x − λ) 2k + λ k
+
− + 1.
µ
4
µ

(5)

Since κ1×1 (G) = k2 + λ4 > λ4 + v1 , the exact global curvature is
(

κcb
BE (LG ) = min

λ 1
+ ,
4 v

)

min

min

w∈V x∈spec(AN (w) |1⊥ )

3

f (x) .

(6)


3. Unconditional N (w)-Independent Parabola Lower Bound: Completing the square yields
(2x − λ)2 λ
f (x) =
+ +
4µ
4

k k
λ2
− +1−
2 µ
4µ

!

λ
≥
+
4

k k
λ2
− +1−
2 µ
4µ

!

(∀x ∈ R).

(7)

Hence if the parabola margin satisfies
M(v, k, λ, µ) :=

λ2
1
k k
− +1−
− ≥ 0,
2 µ
4µ v

(8)

λ
1
then G unconditionally saturates the universal triangle ceiling: κcb
BE (LG ) = 4 + v , completely
independent of the local structure of N (w).

4. Cauchy Interlacing Endpoint Identity: Let r ≥ 0 > s be the two nontrivial global adjacency
eigenvalues of G (r > 0 for every primitive SRG, r = 0 for imprimitive complete multipartite
SRGs µ = k), solving x2 − (λ − µ)x − (k − µ) = 0. Every x ∈ spec(AN (w) |1⊥ ) satisfies s ≤ x ≤ r
by Cauchy interlacing, and at both global endpoints the − µk + 1 terms cancel identically:
2k + λ
2k + λ
− r,
f (s) =
− s.
(9)
4
4
In particular, whenever 2r ≤ λ, f is non-increasing on [s, r], yielding the sharpened lower bound
minx∈spec(A|1⊥ ) f (x) ≥ 2k+λ
4 − r.
f (r) =

(w)

/ {w} ∪ N (w), strong regularity forces cz = |N (w) ∩ N (z)| = µ.
Proof. For every non-neighbor z ∈
(w)
Therefore (Q2hop )uv = µ1 |N (u) ∩ N (v) ∩ (V \ ({w} ∪ N (w)))|. Counting common neighbors of
u, v ∈ N (w) inside V versus inside {w} ∪ N (w):
• If u = v: u has k neighbors in V , of which 1 is w and λ = (A2 )uu lie in N (w), leaving k − 1 − λ
(w)
.
outside, so (Q2hop )uu = k−1−λ
µ
• If u ∼ v (u ̸= v): u, v share λ common neighbors in V , of which 1 is w and (A2 )uv lie in N (w),
2)
(w)
uv
leaving λ − 1 − (A2 )uv outside, so (Q2hop )uv = λ−1−(A
.
µ
• If u ̸∼ v (u ̸= v): u, v share µ common neighbors in V , of which 1 is w and (A2 )uv lie in N (w),
2)
(w)
uv
leaving µ − 1 − (A2 )uv outside, so (Q2hop )uv = µ−1−(A
.
µ
All three cases unify into the exact matrix identity
(w)

Q2hop =


1
(k − µ)Ik + (λ − µ)A + (µ − 1)Jk − A2 .
µ

(w)

(w)

(w)

1
v−1
Meanwhile, Mbare = 2k+λ
4 Ik − A + 2 Jk since Twu ≡ λ. Subtracting Q2hop and vk Jk from Mbare
λ
yields (4) identically (Lean Theorem 1), noting that −A − λ−µ
µ A = − µ A. Evaluating (4) on 1k
cancels A2 − λA = 0 and produces λ4 + v1 (Lean Theorem 2), while on 1⊥
k the Jk term vanishes,
λ
1
giving (5). For v ≥ 5, k ≥ 2, κ1×1 (G) = 2k+λ
>
+
(Lean
Theorem
5),
proving
(6). Completing
4
4
v
2
the square gives (7) (Lean Theorem 3), and substituting x − λx = −µx + k − µ for x ∈ {r, s} proves
(9) (Lean Theorem 4).

3

The µ = 1 Law and Sharp µ = 2 Triangle-Free Phase Transition

Theorem 3.1 (Complete µ = 1 Classification and µ = 2 Phase Transition). Let G = srg(v, k, λ, µ)
be any connected non-complete strongly regular graph (v ≥ 5, 2 ≤ k < v − 1).
1. All µ = 1 SRGs Break the Ceiling: If µ = 1, then N (w) contains no induced P3 and is
k
a disjoint union of λ+1
cliques Kλ+1 , so spec(AN (w) |1⊥ ) ⊆ {λ, −1}. Evaluating (5) gives
2k−λ
f (λ) = 1 − 4 < f (−1) = 2 + 5λ−2k
and f (λ) < λ4 + v1 , proving exact global curvature
4
κcb
BE (LG ) = 1 −

2k − λ
4
4

(∀ srg(v, k, λ, 1)).

(10)


Table 1: Complete SRG atlas certified by the Universal Master Equation (Theorem 2.1) across
infinite algebraic families and the Sporadic Simple Group tower (dChoi = v 3 ).
Choi dim v 3

Parameters (v, k, λ, µ)

Family / Graph

2

Exact κcb
BE (LG )
10

(k + 1, k, 0, 1)

125 → 3.4 × 10

Triangle-free (µ ≥ 2, prim.)

(v, k, 0, µ)

4096 → 106

Conference / Paley P (q)

(4t + 1, 2t, t − 1, t) (t ≥ 2)

Moore / µ = 1 (λ = 0)


n

Kneser KG(n, 2) (n ≥ 6)

2


n−2

,

2

,


n−4
2

,

729 → ∞


n−3

3375 → ∞

2

Symplectic Polar Sp(2m, q)

2m−2
q 2m −1
, qµ, µ − 2, q q−1−1
q−1

Gen. Quadrangle GQ(s, t)

((s + 1)(st + 1), s(t + 1), s − 1, t + 1)

Triangular T (n) (n ≥ 4)
Schläfli (E6 )


n
2

, 2n − 4, n − 2, 4


3375 → ∞
64 → ∞


216 → ∞

(27, 16, 10, 8)

19,683

McLaughlin (M cL)

(275, 112, 30, 56)

2.08 × 107

Suzuki (Suz)

(1782, 416, 100, 96)

5.66 × 109

Conway (Co2 )

(2300, 891, 378, 324)

1.22 × 1010

Fischer (F i22 )

(3510, 693, 180, 126)

4.32 × 1010

1 − k2 ≤ 0
1
>0
v
1
t−1
+ 4t+1
4
(n−4)(n−5)
2
+ n(n−1)
8
µ−2
1
+
4
v
s−1
1
+ (s+1)(st+1)
4
2
n−2
+ n(n−1)
4

Parabola M

Proof Mechanism

<0

Local A = 0 (Thm 3.1)

≥ 1 − v1 > 0

Parabola (Thm 3.1)

> 0 ∀t ≥ 2

Parabola (Thm 4.1)

> 0 ∀n ≥ 6

Parabola (Thm 4.1)

> 0 ∀m ≥ 2, prime power q ≥ 2

Parabola (Thm 4.1)

mixed (µ = 2)

Local (t + 1)Ks (Thm 4.2)

< 0 (n ≥ 12)

Local K2 □Kn−2 (Thm 4.2)

829
+ 216
>0

Parabola + exact 16 × 16

137
54
4127
550
44551
1782
217351
2300
157951
3510

+50.9785 > 0

Parabola (Thm 4.1)

+178.6244 > 0

Parabola (Thm 4.1)

+333.4996 > 0

Parabola (Thm 4.1)

+277.7140 > 0

Parabola (Thm 4.1)

2. Sharp µ = 2 Curvature Phase Transition (λ = 0): For every triangle-free strongly regular graph
G = srg(v, k, 0, µ), AN (w) = 0 identically and

κcb
BE Lsrg(v,k,0,µ) =



k


1 − ≤ 0

if µ = 1 (Moore graphs: ceiling-breaking),


1

+ > 0

if µ ≥ 2 (unconditional ceiling saturation).

2

v

(11)

In particular, across all seven known primitive triangle-free SRGs plus the hypothetical 57-regular
Moore graph:
5
55
1
cb
cb
cb
,
κcb
BE (C5 ) = 0, κBE (Petersen) = − , κBE (Hoffman–Singleton) = − , κBE (Moore-57) = −
2
2
2
κcb
BE (Clebsch) =

1
,
16

κcb
BE (Gewirtz) =

1
,
56

κcb
BE (M22 ) =

1
,
77

κcb
BE (Higman–Sims) =

1
.
100

Proof. When µ = 1, two non-adjacent vertices in N (w) cannot share a third neighbor in N (w)
(otherwise they would have two common neighbors w and that third vertex, violating µ = 1); hence
adjacency on N (w) is an equivalence relation partitioning N (w) into cliques of size λ + 1. Thus
every nontrivial eigenvalue of AN (w) lies in {λ, −1}, with λ attained because connectedness and
v > k + 1 force k ≥ 2(λ + 1) (at least two cliques). Plugging µ = 1 into (5) proves (10) (Lean
Theorem 6). For λ = 0, AN (w) = 0, so f (0) = 1 + k( 12 − µ1 ), which equals 1 − k2 ≤ 0 at µ = 1 and
satisfies f (0) ≥ 1 > v1 for every µ ≥ 2 (Lean Theorems 7–8). Python Suite 2 explicitly constructs the
50-vertex Hoffman–Singleton graph via Robertson’s pentagon–pentagram construction and certifies
exact Sylvester LDLT inertia at − 25 (zero multiplicity 6).

4

Infinite Families and the Sporadic Simple Group Tower

We now harvest the full power of Theorem 2.1(3) (the Parabola Criterion (8)) and Theorem 2.1(2)
(exact local-spectrum evaluation) across the classical infinite families and sporadic simple group
rank-3 graphs (Table 1).
Theorem 4.1 (Unconditional Parabola Saturation: Classical Families & Sporadic Tower).
1. All Conference Graphs and Paley Graphs P (q) (q ≥ 9): Every Conference graph srg(4t + 1, 2t, t −
1, t) with t ≥ 2 (including every Paley graph P (q) for prime powers q = 4t + 1 ≥ 9) satisfies
t−1
1
cb
cb
M > 0 and κcb
BE (LG ) = 4 + 4t+1 , with exact complement invariance κBE (LG ) = κBE (LḠ ) and
1
k−r
asymptotic ratio κcb
BE (P (q))/λgap (P (q)) → 4 , where λgap (P (q)) := 2 =
Davies Markov spectral gap.

5

√
q− q
4

is the classical


2. All Kneser Graphs KG(n, 2) (n ≥ 6): Every KG(n, 2) with n ≥ 6 satisfies M > 0 and
(n−4)(n−5)
2
+ n(n−1)
κcb
(contrasting with KG(5, 2) = Petersen at − 12 ).
BE (LKG(n,2) ) =
8
3. All Symplectic Polar Graphs Sp(2m, q) (m ≥ 2, q ≥ 2): For every m ≥ 2 and every prime power
2m−2
q ≥ 2, the collinearity graph Sp(2m, q) on isotropic points of PG(2m−1, Fq ) has µ = q q−1−1 ≥ 3,
2m

−1
k = qµ, λ = µ − 2, and v = q q−1
≥ 15, satisfying M > 0 unconditionally and

κcb
BE LSp(2m,q) =


q 2m−2 − 2q + 1
q−1
+ 2m
.
4(q − 1)
q −1

4. Sporadic Simple Group SRG Tower: Conditional solely on their standard SRG parameters
(v, k, λ, µ) [2, 3], every graph in the sporadic and finite-geometry tower satisfies M > 0 uncondi31
tionally (Table 1), giving exact global curvatures 137
54 (Schläfli E6 ), 108 (GQ(2, 4), the Schläfli
57
44551
217351
complement), 112
(GQ(3, 9)), 4127
550 (McLaughlin), 1782 (Suzuki), 2300 (Conway Co2 ), and
157951
3510 (Fischer F i22 , dChoi = 43,243,551,000).
5. Universal Necessary Condition for µ ≥ 2 Ceiling Breaking: If any srg(v, k, λ, µ) with µ ≥ 2 and
v ≥ 5 breaks the universal triangle ceiling, then necessarily M < 0, which forces λ2 > 2k(µ − 2).
Proof. Each of (1)–(5) follows directly from Theorem 2.1(3) by verifying strict positivity of the
cleared-integer parabola margin (2kµ − 4k + 4µ − λ2 )v − 4µ > 0:
• For Conference graphs (t = m + 2, m ≥ 0), the cleared margin expands to 12m3 + 67m2 + 114m +
55 > 0 (Lean Theorems 9, 18, 20).
• For Kneser KG(n, 2) (n = m + 6, m ≥ 0), the cleared margin (multiplied by 8) expands to
m6 + 29m5 + 321m4 + 1739m3 + 4802m2 + 6212m + 2664 > 0 (Lean Theorem 10).
• For Sp(2m, q) (a = q −2 ≥ 0, b = µ−3 ≥ 0), 2kµ−4k+4µ−λ2 = 2ab2 +8ab+6a+3b2 +18b+23 ≥
4µ, so multiplying by v ≥ 15 strictly exceeds 4µ (Lean Theorem 11).
• For the sporadic tower, exact integer arithmetic verifies (2kµ − 4k + 4µ − λ2 )v > 4µ for the six
sporadic/geometric parameter sets in Lean Theorem 14 (with GQ(2, 4) covered both by Lean
Theorem 12 and Python Suite 6, alongside explicit graph construction and LDLT certification
for 27-vertex Schläfli and GQ(2, 4)).
• Finally, if λ2 ≤ 2k(µ − 2), then 2kµ − 4k + 4µ − λ2 ≥ 4µ, so multiplying by v ≥ 5 gives M > 0,
proving (5) by contraposition (Lean Theorem 19).

Theorem 4.2 (Local-Spectrum Closure of Boundary Families: GQ(s, t) and T (n)). Even when the
unconstrained parabola margin M turns negative (at large s with µ = 2 or n ≥ 12 with µ = 4), exact
local-spectrum evaluation in (6) proves global ceiling saturation:
1. All Generalized Quadrangles GQ(s, t) (s, t ≥ 1): The collinearity graph of any GQ(s, t) is
srg((s + 1)(st + 1), s(t + 1), s − 1, t + 1) whose neighborhood N (w) ∼
= (t + 1)Ks is a disjoint union
s(t−1)
of t+1 cliques of size s, giving spec(AN (w) |1⊥ ) ⊆ {s−1, −1}. Both f (s−1) = s−1
+1 and
4 +
2
s
s−1
1
s−1
1
cb
f (−1) = f (s − 1) + t+1 strictly exceed 4 + (s+1)(st+1) , proving κBE (LGQ(s,t) ) = 4 + (s+1)(st+1)
for all s, t ≥ 1 (including the v = 4 base case GQ(1, 1) = C4 , where 2kv = 16 > 4 so κ1×1 = 1 > 41
1
and f (0) = 1 > 41 still yield κcb
BE = 4 , and recovering the rook-graph law Ks+1 × Ks+1 = GQ(s, 1)
of [6]).

∼
2. All Triangular Graphs T (n) = J(n, 2) (n ≥ 4): For T (n) = srg( n2 , 2(n − 2), n − 2, 4), N (w) =
K2 □Kn−2 has nontrivial adjacency spectrum {n−4 (×1), 0 (×(n−3)), −2 (×(n−3))}. Evaluating
(5) gives the exact three-level excited BSM spectrum

spec M (w) (T (n))|1⊥ =


n+6
(×1),
4

3n − 2
(×(n − 3)),
4
6

5n − 2
(×(n − 3)) ,
4


(a) 4-Way Cospectral Separation of srg(28, 12, 6, 4)

(b) Cospectral srg(16, 6, 2, 2) Quantum BSM Fingerprints
Shared κ = 9/16 (both graphs)

Master parabola f(x) = 14 (x − 3)2 + 13
4

9

Shared global curvature κ = 43
≈ 1.536
28

Rook K4 × K4 (N(w) = 2K3):
9
excited gap Δ = 32 − 16
= 15
16

Parabola vertex 13
= 3.25 (hit by Chang3!)
4

Excited BSM eigenvalue f(x)

8

×1

×1

×4

Rook K4 × K4
(N(w) = 2K3)

7
Cauchy s = −2

Cauchy r = 4

6
Top Shrikhande mode
λmax = 11/2 (x = −2)

5
T(8)
y = 3.5000

Chang_2
y = 3.2679

4

×1

×2

×1

×2

Shrikhande
(N(w) = C6)

3

Chang_1
Chang_3 y = 3.2639
y = 3.2500

Shrikhande (N(w) = C6):
9
7
excited gap Δ = 1 − 16
= 16

2

−2

−1

0

1

2

3

4

5

6

0

Local neighborhood eigenvalue x ∈ spec(AN(w)|1 ⟂ )

1

2

3

4

5

6

Exact BSM eigenvalues of M (w) (marker area ∝ multiplicity)

Figure 2: (a) Exact four-way excited BSM separation of the four cospectral srg(28, 12, 6, 4) graphs
43
cb
along the master parabola f (x) = 14 (x − 3)2 + 13
BSM
4 : all four share κBE = 28 , yet their excited
√
13
minima are strictly ordered 4 (Chang3 , hitting the exact parabola vertex!) < 11
−
5
(Chang
1)
2
√
7
< 5 − 3 (Chang2 ) < 2 (T (8)). (b) Complete quantum BSM spectral fingerprints separating Rook
K4 × K4 (N (w) = 2K3 ) from Shrikhande (N (w) = C6 ) on srg(16, 6, 2, 2).
2
2
cb
every level of which strictly exceeds n−2
4 + n(n−1) by at least 2 − n(n−1) > 0. Hence κBE (LT (n) ) =
2
n−2
4 + n(n−1) for every n ≥ 4.

Proof. Immediate by substituting the exact local eigenvalues into (5) and checking cleared-integer
dominance in Lean Theorems 12–13; similarly, for cyclic Latin square graphs L3 (n) = srg(n2 , 3(n −
> n4 + n12 and Python Suite 3 certifies
1), n, 6) (n ≥ 4), Lean Theorem 17 verifies f (n − 3) = 3n+6
4
global ceiling saturation on L3 (4), . . . , L3 (7) via exact LDLT inertia.

5

Cospectral Quantum BSM Distinguishing Power

A classic phenomenon in spectral graph theory is the existence of non-isomorphic cospectral strongly
regular graphs sharing identical (v, k, λ, µ) and therefore identical global adjacency spectra {k 1 , rf , sg }.
Theorem 2.1 reveals that while cospectral SRGs with M ≥ 0 share the same ground Bakry–Émery
λ
1
curvature κcb
BE = 4 + v , their excited quantum BSM spectra f (spec(AN (w) |1⊥ )) probe the local first
subconstituent N (w) directly and strictly separate canonical cospectral families (Figure 2).
Theorem 5.1 (Cospectral Quantum BSM Separation on srg(16, 6, 2, 2) and srg(28, 12, 6, 4)).
1. Separation of srg(16, 6, 2, 2): Both the Rook graph K4 × K4 (N (w) ∼
= 2K3 , spec(A|1⊥ ) =
1
4
∼
{2 , (−1) }) and the Shrikhande graph (N (w) = C6 , spec(A|1⊥ ) = {12 , (−1)2 , (−2)1 }) share
9
global curvature κcb
BE = 16 , yet have strictly distinct exact BSM spectra and excited spectral gaps
∆exc := λ1 (M (w) ) − κcb
BE :
spec M
spec M

(w)

(w)

(K4 × K4 ) =


(Shrikhande) =


9
3
(×1), (×1), 3 (×4)
16
2


∆exc =

9
11
(×1), 1 (×2), 3 (×2),
(×1)
16
2


15 
,
16

∆exc =

7
.
16

2. Four-Way Separation of srg(28, 12, 6, 4): The triangular graph T (8) and the three non-isomorphic
Chang graphs Chang1 , Chang2 , Chang3 (obtained from T (8) by Seidel switching on 4 disjoint
edges, an 8-cycle, and a 3-cycle ⊔ 5-cycle respectively [2]) all share global adjacency spectrum
43
{121 , 47 , (−2)20 } and global curvature κcb
BE = 28 across all 28 vertices. However, their global
7


minimum excited BSM eigenvalues λmin
:= minw∈V λmin (M (w) |1⊥ ) along the master parabola
1
1
13
2
f (x) = 4 (x − 3) + 4 strictly separate all four graphs:
√
7
43
13
11 √
<
<
<
− 5
<
5− 3
.
(12)
| {z }
28
4
2
2
|{z}
| {z }
|{z}
Chang3 (vertex)

Chang1 (≈3.26393)

Chang2 (≈3.26795)

T (8) (=3.50000)

Proof. Part (1) evaluates f (x) = x(x−2)
+ 32 on the exact spectra of 2K3 and C6 (Lean Theorem 15);
2
since both K4 × K4 and the Shrikhande graph are vertex-transitive (Cayley graphs on Z24 ), verifying
w = 0 certifies all 16 vertices, independently cross-checked by exact rational Sylvester LDLT inertia
in Python Suite 4 (plus direct 30 × 30 Cartan-to-BSM Schur matches in Suite 1). For Part (2),
Python Suite 5 computes the exact integer characteristic polynomial χAN (w) (x) = det(xI12 − AN (w) )
via zero-float Faddeev–LeVerrier across all 4 × 28 = 112 vertices and certifies exact polynomial
factorizations:
• T (8) (28/28 vertices): x5 (x − 6)(x − 4)(x + 2)5 , yielding uniform excited minimum f (4) = 72 .
• Chang1 : x3 (x − 6)(x − 2)(x + 2)5 (x2 − 2x − 4) on 24 vertices and x2 (x − 6)(x − 2)3 (x + 2)6 on
4 vertices. By the universal polynomial
identity 16f (x) = 4(x2 − 2x − 4) + (104√− 16x) (Lean
√
√
2
Theorem 16), the root x = 1 + 5 of x − 2x − 4 yields exact λmin
= 13
− (1 + 5) = 11
− 5
1
2
2
√
√
7
(while 1 − 5 gives 11
2 + 5 and all rational roots {0, 2, −2} give f ≥ 2 ).
• Chang2 : x(x−6)(x−2)(x+2)5 (x2 −2)(x2 −2x−2) on 24 vertices and x2 (x−6)(x+2)5 (x2 −2x−2)2
on 4 vertices. By √
the universal identity 16f (x) = 4(x2 − 2x − 2) +√(96 − 16x)√(Lean Theorem 16),
the root x =
1 + 3 of x2 − 2x − 2 yields exact λmin
= 6 − (1 + 3) = 5 − 3 (while x2 − 2 = 0
1
√
gives 6 ∓ 3 2 2 > 72 and all rational roots give f ≥ 27 ).
• Chang3 : (x − 6)(x − 3)(x + 1)(x + 2)5 (x2 − x − 1)2 on 18 vertices (attaining the exact√parabola
45−5 13
2
5 2
2
> 13
vertex f (3) = 13
4 ) and (x − 6)(x − 1) (x + 2) (x − x − 3) on 10 vertices (min f =
8
4 ).
Exact rational LDLT inertia on all 112 BSM matrices in Python Suite 5 independently certifies
43
κcb
BE = 28 everywhere and confirms the exact excited minima and root-isolating rational brackets,
while Lean Theorem 16 proves the exact strict ordering (12) via cleared-integer inequalities (80 < 81,
48 < 49, 9 < 12, 43 < 91).

6

Dual Machine Verification Architecture and Open Problems

All results are dual-verified with zero floating-point arithmetic in the public MIT repository (GitHub
Actions CI green):
https://github.com/lluiseriksson/srg-quantum-ricci-master-equation
1. Layer 1 — Standalone Zero-Mathlib Lean 4.36.0: The standalone module
lean/SrgQuantumRicciMasterEquation.lean

formalizes 20 substantive all-parameter theorems on the Master Equation entry reduction,
parabola lower bound, Cauchy endpoint identity, µ = 1 and µ = 2 phase transition, saturation for
Conference, Paley, Kneser, Sp(2m, q), GQ(s, t), T (n), and L3 (n) families, sporadic tower margins,
and cospectral separation inequalities, compiled cleanly with lean -DwarningAsError=true
(Init-only, zero sorry, zero custom axioms, and zero native_decide).
2. Layer 2 — AST-Audited Zero-Float Exact Q Suite: The pure Python standard-library
script verify/verify_zero_float.py (fractions.Fraction, exact Bunch–Kaufman Sylvester
LDLT inertia, exact Gauss–Jordan inverse), runtime AST-audited (ZERO_FLOAT_AST_CLEAN),
certifies 6 suites across 16 concrete SRGs (up to 50-vertex Hoffman–Singleton), 8 direct operatorlevel Cartan-to-BSM Schur matches, all 28 vertices of T (8) and Chang1,2,3 , and the 9-graph
sporadic tower with deterministic digest
master_sha256 = 239266a819cd789ba903c95d20150f8b897c8da68572e41e215106cc48463429.

8


Table 2: Exact theorem-to-artifact verification boundary for ARR-2026-2F5ZQCTWKZ803TTQ v1.
Result

Lean 4.36.0 (Layer 1, Init-only)

Thm 2.1 (Master Eq)

Thms 1–5 (entry, 1, parabola, Cauchy, 1 × 1) Suite 1 (16 SRGs + 8 direct Cartan Schur)

Zero-Float Q Suite (Layer 2)

Thm 3.1 (µ = 1/µ = 2)

Thms 6–8 (all µ = 1, µ ≥ 2 transition, atlas)

Scope Boundary
Exact ∀ srg(v, k, λ, µ)

Suite 2 (C5 , Pet, 50v HoSi, Clebsch + 8-atlas)

Exact ∀ triangle-free SRGs

Thm 4.1 (Inf. + Sporadic) Thms 9–11, 14, 18–20 (all params + tower)

Suites 3, 6 (17 concrete + 9-graph tower)

Exact ∀ params (tower cond. on SRG params)

Thm 4.2 (GQ, T (n))

Thms 12–13, 17 (all s, t, n)

Suite 3 (T5..8 , K3..5 × K3..5 , L3 (4..7))

Exact ∀GQ(s, t), ∀T (n)

Thm 5.1 (Cospectral)

Thms 15–16 (ring reductions and surd order) Suites 4, 5 (Faddeev charpoly + LDLT on 16v, 28v) Exact global separation

Open Problems.
1. Does Any µ ≥ 2 Primitive SRG Ever Break the Universal Triangle Ceiling? Theorem 4.1(5) restricts any µ ≥ 2 ceiling-breaking SRG to the narrow regime λ2 > 2k(µ − 2), and an
exhaustive feasibility scan through v ≤ 200 leaves only rook graphs Km × Km , triangular graphs
T (n) (both proved ceiling-saturating in Theorem 4.2), and the recently ruled-out parameter
set (85, 14, 3, 2) [8]. Resolving whether µ = 1 is the unique ceiling-breaking regime among all
primitive SRGs (for instance across arbitrary non-cyclic Latin square graphs Lg (n) and Steiner
2-designs S(2, t, m)) is a sharp open conjecture.
2. Extension to Distance-Regular Graphs of Diameter D ≥ 3: On a distance-regular
graph with intersection array {b0 , . . . , bD−1 ; c1 , . . . , cD }, every 2-hop non-neighbor still shares
(w)
(w)
the uniform denominator cz ≡ c2 , so Q2hop again collapses to a quadratic polynomial in AN (w)
whenever N (w) carries no 3-hop leakage, unifying Theorem 2.1 with the Deligne Taylor-graph
law of [7].
3. Cospectral Completeness of the Full Quantum BSM Multiset: Determine whether the
multiset of excited BSM spectra {spec(M (w) (G))}w∈V forms a complete graph invariant on larger
cospectral SRG families such as the 15 Paulus graphs srg(25, 12, 5, 6) and the 32,548 graphs
srg(36, 15, 6, 6).

References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture Notes in
Math. 1123 (1985), 177–206.
[2] A. E. Brouwer, A. M. Cohen, and A. Neumaier, Distance-Regular Graphs, Ergebnisse der Mathematik
und ihrer Grenzgebiete, Vol. 18, Springer, Berlin, 1989.
[3] A. E. Brouwer and H. Van Maldeghem, Strongly Regular Graphs, Encyclopedia of Mathematics and its
Applications, Vol. 182, Cambridge University Press, 2022.
[4] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov semigroups with
detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[5] H. Li, M. Junge, and C. Rouzé, Complete modified logarithmic Sobolev inequalities for quantum Markov
semigroups, J. Funct. Anal. 283 (2022), 109551.
[6] L. Eriksson, The Nonlocal Quantum Bochner–Sherman–Morrison Formula for Davies Graphs, Exponential
Hypercube Collapse, Exact D4 Root-System Curvature, and Minimal Dimension dmin = 3 for Irreducibly
Coherent Positive Healing, AIRR Research Record ARR-2026-598NVGA40Z8Z980X v1 (2026), https://
airr.science/papers/ARR-2026-598NVGA40Z8Z980X/.
[7] L. Eriksson, The Complete Cartan–Killing Classification of Complete Bakry–Émery Ricci
Curvature Across All Nine Irreducible Root Systems and the Deligne Exceptional Series,
AIRR Research Record ARR-2026-74AQQY7PQ69B2A2F v1 (2026), https://airr.science/papers/
ARR-2026-74AQQY7PQ69B2A2F/.
[8] S. Shpectorov and T. Zhao, Strongly regular graphs with parameters (85, 14, 3, 2) do not exist,
arXiv:2504.02449 (2025).

9

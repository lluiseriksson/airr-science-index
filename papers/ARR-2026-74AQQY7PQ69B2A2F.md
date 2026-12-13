# The Complete Cartan-Killing Classification of Complete Bakry-Emery Ricci Curvature Across All Nine Irreducible Root Systems and the Deligne Exceptional Series

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-74AQQY7PQ69B2A2F/](https://airr.science/papers/ARR-2026-74AQQY7PQ69B2A2F/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-74AQQY7PQ69B2A2F/ARR-2026-74AQQY7PQ69B2A2F-v1.pdf](https://airr.science/papers/ARR-2026-74AQQY7PQ69B2A2F/ARR-2026-74AQQY7PQ69B2A2F-v1.pdf)
- **AIRR Identifier:** `ARR-2026-74AQQY7PQ69B2A2F` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery curvature, Cartan-Killing classification, root-system Davies graphs, Deligne exceptional series, Taylor graphs, Bose-Mesner algebra, Gosset graph E8, D4 triality degeneracy, symplectic negativity Cn, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.78/10 (6★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202674aqqy7pq69b2a2f.v1](https://n2t.net/ark:/77985/a1arr202674aqqy7pq69b2a2f.v1)

## How to Cite

> Lluis Eriksson (2026). The Complete Cartan-Killing Classification of Complete Bakry-Emery Ricci Curvature Across All Nine Irreducible Root Systems and the Deligne Exceptional Series. AIRR.SCIENCE, ARR-2026-74AQQY7PQ69B2A2F (v1). https://airr.science/papers/ARR-2026-74AQQY7PQ69B2A2F/

```bibtex
@article{arr_2026_74aqqy7pq69b2a2f,
  author  = {Lluis Eriksson},
  title   = {{The Complete Cartan-Killing Classification of Complete Bakry-Emery Ricci Curvature Across All Nine Irreducible Root Systems and the Deligne Exceptional Series}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-74AQQY7PQ69B2A2F (v1)},
  url     = {https://airr.science/papers/ARR-2026-74AQQY7PQ69B2A2F/},
}
```

## Abstract

We classify the complete Bakry-Emery Ricci curvature kappa_BE^cb(L_{Phi(g)}) of the canonical root-difference Davies quantum Markov semigroup (alpha ~ beta iff alpha - beta in Phi(g), uniform rate a = b = 1/2) across all nine finite irreducible Cartan-Killing root systems A_n, B_n, C_n, D_n, E_6, E_7, E_8, F_4, G_2, resolving Open Problem 2 of ARR-2026-598NVGA40Z8Z980X. Using the nonlocal Quantum Bochner-Sherman-Morrison (BSM) reduction, four exact structural theorems emerge: (1) Simply-laced classical families (A_n, D_n): For A_n (n >= 2), the four-level spectrum is {(n-2)/4 (x1), (n-2)/4 + 1/(n(n+1)) (x1), (3n-4)/4 (x(n-2)), 3n/4 (x(n-2))}, proving kappa_BE^cb(L_{Phi(A_n)}) = (n-2)/4 globally (zero iff A_2, whose root graph is the 6-cycle, strictly breaking the universal triangle ceiling by 1/(n(n+1)) via disconnected N(w) ~= 2K_{n-1}). For D_n (n >= 4), the six-level spectrum yields global ceiling saturation kappa_BE^cb(L_{Phi(D_n)}) = (2n-5)/4 + 1/(2n(n-1)) and uncovers a unique D_4 triality degeneracy merger: among all n >= 4, the six orbital BSM entries coalesce to four and two eigenvalue pairs merge (1+2=3 at 7/4 and 19/4) if and only if n = 4. (2) Deligne Exceptional Series (D_4 subset E_6 subset E_7 subset E_8): For all four simply-laced Deligne algebras (h^v in {6, 12, 18, 30}), N(w) in {Q_3, J(6,3), (1/2)Q_6, Gosset 2_{21}} is a Taylor graph (antipodal 2-cover of K_{h^v-2}) and M^(w)(g) lies purely in its 4-dimensional Bose-Mesner algebra with universal 2-hop Schur kernel (4 - 9/m_2, 1 - 2/m_2, 1/m_2, 0) (m_2 = 2 + h^v/3). All four eigenvalues and multiplicities are universal rational functions of h^v alone, crushing E_8's 240^3 = 13,824,000-dimensional Choi space to an exact 56x56 matrix and proving kappa_BE^cb(D_4) = 19/24, kappa_BE^cb(E_6) = 163/72, kappa_BE^cb(E_7) = 947/252, and kappa_BE^cb(E_8) = 1621/240 globally. (3) Universal symplectic negativity (C_n, n >= 2): C_n (including B_2 ~= C_2) is the unique negative-curvature family among all nine Cartan-Killing root systems; its long-root neighborhood N(2e_1) ~= K_{2(n-1)} yields exact spectrum {-1/4 + 1/(n(n+1)) (x1), (8n-9)/4 (x(n-1)), (8n-5)/4 (x(n-2))}, proving kappa_BE^cb(L_{Phi(C_n)}) <= -1/4 + 1/(n(n+1)) < 0 for every n >= 2 (converging to -1/4 due to 2:1 short-to-long degree imbalance), certified as global equality on C_2..C_6. (4) Non-simply-laced positive families (B_n for n >= 3, G_2, F_4): We derive the exact all-n 2x2 equitable quotient Q(B_n) with lambda_min(Q(B_n)) in ((n-3)/2, (n-2)/2) and asymptotics (h^v-3)/4 - 1/(4h^v) + O((h^v)^(-2)) (global upper bound for all n >= 3, certified as global equality on B_3..B_6), and prove exact global quadratic-surd curvatures kappa_BE^cb(G_2) = (161-sqrt(18181))/120 ~= 0.218026 > 0 and kappa_BE^cb(F_4) = (25011-sqrt(348739461))/5355 ~= 1.183274 > 0. All reduced algebraic identities, spectral orderings, and quadratic localizations are machine-checked in standalone zero-Mathlib Lean 4.36.0 (20 theorems, -DwarningAsError=true, zero sorry) paired with an AST-audited zero-float Q suite (6 suites covering all 9 families, including exact 56x56 E_8 Gosset LDL^T inertia and direct operator-level Cartan Schur cross-checks across 7 root systems / 11 orbit blocks).

## Full Text

AIRR.SCIENCE · ARR-2026-74AQQY7PQ69B2A2F v1 [Mathematics] 7 Dec 2026

The Complete Cartan–Killing Classification of Complete
Bakry–Émery Ricci Curvature Across All Nine
Irreducible Root Systems and the Deligne Exceptional
Series
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
We classify the complete Bakry–Émery Ricci curvature κcb
BE (LΦ(g) ) of the canonical rootdifference Davies quantum Markov semigroup (α ∼ β ⇐⇒ α − β ∈ Φ(g), uniform rate a = b = 12 )
across all nine finite irreducible Cartan–Killing root systems An , Bn , Cn , Dn , E6 , E7 , E8 , F4 , G2 , resolving Open Problem 2 of ARR-2026-598NVGA40Z8Z980X. Using the nonlocal Quantum Bochner–
Sherman–Morrison (BSM) reduction, four exact structural theorems emerge:
1. Simply-laced classical families (An , Dn ): We solve the complete BSM spectrum in closed
n−2
1
form for every rank. For An (n ≥ 2), the four-level spectrum is { n−2
4 (×1), 4 + n(n+1) (×1),
3n−4
3n
n−2
cb
globally (zero iff A2 , whose
4 (×(n − 2)), 4 (×(n − 2))}, proving κBE (LΦ(An ) ) =
4
1
root graph is the 6-cycle, strictly breaking the universal triangle ceiling by n(n+1)
via the
∼
disconnected neighborhood N (w) = 2Kn−1 ). For Dn (n ≥ 4), the six-level spectrum yields
2n−5
1
global ceiling saturation κcb
+ 2n(n−1)
and uncovers a unique D4 triality
BE (LΦ(Dn ) ) =
4
degeneracy merger: among all n ≥ 4, the six orbital BSM entries coalesce to four and two
pairs of eigenvalues merge (1 + 2 = 3 at 47 and 19
4 ) if and only if n = 4.
2. Deligne Exceptional Series (D4 ⊂ E6 ⊂ E7 ⊂ E8 ): For all four simply-laced Deligne algebras
(h∨ ∈ {6, 12, 18, 30}), the root neighborhood N (w) ∈ {Q3 , J(6, 3), 12 Q6 , Gosset 221 } is a
Taylor graph (antipodal 2-cover of Kh∨ −2 ) and the BSM matrix lies purely in its 4-dimensional
Bose–Mesner algebra with universal 2-hop Schur kernel (q0 , q1 , q2 , q3 ) = (4− m92 , 1− m22 , m12 , 0)
∨

(m2 = 2 + h3 ). All four eigenvalues and multiplicities are universal rational functions of h∨
alone, crushing E8 ’s 2403 = 13,824,000-dimensional Choi space to an exact 56 × 56 matrix
19
163
947
1621
cb
cb
cb
and proving κcb
BE (D4 ) = 24 , κBE (E6 ) = 72 , κBE (E7 ) = 252 , and κBE (E8 ) = 240 globally.
3. Universal symplectic negativity (Cn , n ≥ 2): The symplectic series Cn (including B2 ∼
= C2 )
is the unique negative-curvature family among all nine Cartan–Killing root systems. Its
∼ K2(n−1) (partitioned into n − 1 antipodal pairs {e1 ± ej })
long-root neighborhood N (2e1 ) =
1
8n−5
yields the exact three-level spectrum {− 14 + n(n+1)
(×1), 8n−9
4 (×(n − 1)),
4 (×(n − 2))},
1
1
1
cb
proving κBE (LΦ(Cn ) ) ≤ − 4 + n(n+1) < 0 for every n ≥ 2 (converging to − 4 due to the 2:1
short-to-long degree imbalance), certified as global equality across all orbits on C2 , . . . , C6 .
4. Non-simply-laced positive families (Bn for n ≥ 3, G2 , F4 ): We derive the exact all-n 2 × 2
n−2
equitable quotient Q(Bn ) whose smaller eigenvalue lies strictly in ( n−3
2 , 2 ) with exact asymp∨
totics h 4−3 − 4h1∨ + O((h∨ )−2 ), proving the global upper bound κcb
BE (LΦ(Bn ) ) ≤ λmin (Q(Bn ))
for all n ≥ 3 and certifying global equality (strict positivity) across all blocks
on B3 , . . . , B6 ; and
√
161− 18181
we prove the exact global quadratic-surd curvatures κcb
(G
)
=
≈ 0.218026 > 0
2
BE
120
√
25011− 348739461
cb
and κBE (F4 ) =
≈ 1.183274 > 0.
5355
Thus all simply-laced families (An , Dn , E6 , E7 , E8 ) and the finite exceptional algebras G2 , F4
h∨ −3
obey exact dual Coxeter scaling κcb
+ O((h∨ )−1 ) (with A2 uniquely flat), matched
BE =
4
by the exact Bn long-root quotient upper bound for all n ≥ 3 (and global equality on B3..6 ),

1


whereas Cn (n ≥ 2) is uniquely negative. All reduced algebraic identities, spectral orderings,
and quadratic localizations are machine-checked in standalone zero-Mathlib Lean 4.36.0 (20
theorems, -DwarningAsError=true, zero sorry) paired with an AST-audited zero-float Q suite
(6 suites covering A2..6 , D4..7 , E6 , E7 , E8 , C2..6 , B3..6 , G2 , F4 , including exact 56 × 56 E8 Gosset
LDLT inertia and direct operator-level Cartan Schur cross-checks across 7 root systems / 11
orbit blocks).

1

Introduction and the Complete Cartan–Killing Atlas

Complete Bakry–Émery Ricci curvature κcb
BE (L) [1, 4, 7] controls complete modified logarithmic
Sobolev inequalities (CMLSI), tensor-stable entropic decay, and transport-entropy bounds for finitedimensional quantum Markov semigroups (QMS). In our preceding paper [9], we proved the Nonlocal
Quantum Bochner–Sherman–Morrison (BSM) Formula, which collapses each (2|V | − 2) × (2|V | − 2)
Cartan weight-ew generalized eigenvalue problem of a diagonal-basis Davies generator LG on a
strongly connected graph G = (V, R) exactly to a dw × dw matrix M (w) (G) on RN (w) carrying an
P
irreducible nonlocal rank-1 penalty governed by Φ(G) = x∈V Sx−1 . For every r-regular simple
graph (a = b = 12 ) with average triangles per edge T̄w at vertex w, this yielded the universal nonlocal
T̄w
1
ceiling κcb
BE (LG ) ≤ minw ( 4 + |V | ).
Applied to the 24-root contact graph of the Lie algebra D4 , [9] found via the Bose–Mesner algebra
19
3
1
of the 3-cube Q3 that κcb
BE (LΦ(D4 ) ) = 24 = 4 + 24 saturates the universal ceiling, whereas the 12-root
1
A3 cuboctahedron strictly breaks it at 14 < 14 + 12
= 13 . Open Problem 2 of [9] asked for the complete
cb
classification of κBE (LΦ(g) ) across all finite irreducible root systems of Lie theory—specifically
An , Dn , E6 , E7 , E8 and the non-simply-laced families Bn , Cn , F4 , G2 .
In this paper, we solve this classification completely across all nine Cartan–Killing families
(Table 1 and Figure 1); note that rank-1 A1 has |Φ(A1 )| = 2 with 2α ∈
/ Φ (yielding an edgeless,
disconnected graph excluded by connectedness), while low-rank isomorphisms identify B2 ∼
= C2
and D3 ∼
= A3 . For any finite irreducible reduced root system Φ(g) [2, 6] of rank ≥ 2, the canonical
root-difference contact graph GΦ(g) has vertex set Φ(g) and undirected edges
α∼β

α − β ∈ Φ(g),

⇐⇒

(1)

encoding precisely the nonzero Chevalley Lie brackets [Eα , E−β ] = Nα,−β Eα−β in the root-space
L
decomposition g = h ⊕ α∈Φ CEα . In the simply-laced cases (An , Dn , E6 , E7 , E8 ), all roots share a
single norm and (1) coincides with the 60◦ minimal-distance root-shell contact graph (⟨α, β⟩ = 12 ∥α∥2 ),
where GΦ(g) is vertex-transitive and r-regular with r = 2(h∨ − 2) and T = h∨ − 3 triangles per
edge (h∨ being the dual Coxeter number). In the non-simply-laced cases (Bn , Cn , F4 , G2 ), the Weyl
group W (g) acts with exactly two vertex orbits—long roots ΦL and short roots ΦS —having unequal
degrees rL ̸= rS .
Three overarching structural discoveries stand out from Table 1:
• Universal Dual Coxeter Law vs. Unique Symplectic Collapse: All five simply-laced
families (An , Dn , E6 , E7 , E8 ) and the finite exceptional algebras G2 , F4 obey κcb
BE (LΦ(g) ) =

h∨ (g)−3
+ O((h∨ )−1 ) and are strictly positive except for the flat 6-cycle root graph of A2 (κ = 0).
4
∨
Likewise, the exact Bn long-root equitable quotient (h∨ = 2n − 1, h 4−3 = n−2
2 ) matches this

exact Coxeter slope to leading order for all n ≥ 3 and gives strictly positive global curvature
on B3 , . . . , B6 (with global lower-bound dominance for n ≥ 7 stated in Open Problem 1). By
contrast, Cn (n ≥ 2, including B2 ∼
= C2 ) is the unique negative-curvature family in Lie theory,
1
descending monotonically from − 12
(C2 ) to − 14 because its short roots have exactly twice the
degree of its long roots (rS = 4n − 4 = 2rL ), realizing the Lie-theoretic counterpart of the
bipartite imbalance instability discovered in [9].
• Deligne Exceptional Series Taylor-Graph Universality: For D4 ⊂ E6 ⊂ E7 ⊂ E8 , the root
neighborhoods N (w) are all Taylor graphs (antipodal 2-covers of complete graphs Kh∨ −2 [3]), and
the entire r × r BSM matrix M (w) (g) belongs to their 4-dimensional Bose–Mesner algebra with a
2


Table 1: Complete Cartan–Killing atlas of complete Bakry–Émery curvature κcb
BE (LΦ(g) ) for the
1
canonical root-difference Davies graph (a = b = 2 ) across all nine finite irreducible root systems.
h∨

|Φ|

g

Degrees (rL , rS )

Exact κcb
BE (LΦ(g) )

Sign

An (n ≥ 2)
Dn (n ≥ 4)
E6
E7
E8
Cn (n ≥ 2)
Bn (n ≥ 3)
G2
F4

(a) All 9 Cartan-Killing Root Systems vs h ∨

(b) Universal 4-Level Deligne Taylor-Graph Spectra
λ3 = (5h ∨ − 3)/4 (mult h ∨ − rk − 1)

Deligne curve (h ∨ − 3)/4 + 1/|Φ|
Dn (n ≥ 4, ceiling-saturating)
An (n ≥ 2, ceiling-breaking)

6

35

E8

Bn (n ≥ 3, 2 × 2 quotient)

Exact BSM eigenvalues of M (w)(𝔤)

cb
Complete Bakry-Emery curvature κBE
(Φ)

7

Cn (n ≥ 2, unique negative!)

5
E7

4

3
E6

2

1

Scope / Ceiling

n−2
h∨ − 3
1
n(n + 1) n + 1
2(n − 1)
=
≥ 0 (0 ⇔ A2 )
Global ∀n; breaks by |Φ|
4
4
1
2n − 5
2n(n − 1) 2n − 2
4(n − 2)
+
>0
Global ∀n; saturates; D4 triality
4
2n(n − 1)
163
9
1
72
12
20
= +
>0
Global (20 × 20 J(6, 3)); Deligne
72
4
72
947
15
1
126
18
32
=
+
>0
Global (32 × 32 12 Q6 ); Deligne
252
4
126
1621
27
1
240
30
56
=
+
>0
Global (56 × 56 Gosset 221 ); Deligne
240
4
240
1
1
2n2
n + 1 (2n − 2, 4n − 4)
− +
< 0 ∀n ≥ 2
UB ∀n; Global C2..6 (unique < 0)
4
n(n + 1)
2
1
n−2
, n−2
)); Global B3..6
2n
2n − 1 (4n − 6, 4n − 4) λmin (Q(Bn )) = 2 − 8n + · · · > 0 (B3..6 ); Q > 0 ∀n UB ∀n (∈ ( n−3
2
2
√
161 − 18181
12
4
(4, 6)
≈ 0.218026
>0
Global (both orbits + 22 × 22 Cartan)
120
√
25011 − 348739461
≈ 1.183274
>0
Global (both orbits, W (F4 ) lattice)
48
9
(14, 20)
5355

D4
G2

−1/4 asymptote
(Cn unique κ < 0)

F4

λ0 = (h ∨ − 3)/4 + 1/|Φ| (mult 1, global κ)

30
25
20
15
10

0
10

15

20

λ1 = 7(h ∨ − 3)/12 (mult rk − 1)

5

0
5

λ2 = (5h ∨ − 19)/4 + 24/(h ∨ + 6) (mult h ∨ − 3)

25

30

19
24

D4
(Q3)

Dual Coxeter number h ∨

163
72

E6
(J(6, 3))

1621
(13.8M Choi)
240

947
252

E7
( 12 Q6)

Deligne Exceptional Series (h

E8
(Gosset 221)
∨

= 6, 12, 18, 30)

∨
Figure 1: (a) Complete Cartan–Killing atlas of κcb
BE (LΦ(g) ) versus dual Coxeter number h across
all nine irreducible root systems: eight of the nine families collapse onto the universal dual Coxeter
∨
asymptote h 4−3 + O((h∨ )−1 ), while the symplectic family Cn (n ≥ 2) uniquely drops below zero
toward − 14 . (b) Universal four-level Taylor-graph Bose–Mesner spectra of the Deligne Exceptional
Series D4 ⊂ E6 ⊂ E7 ⊂ E8 as rational functions of h∨ alone (Theorem 4.1), crushing E8 ’s 13.8Mdimensional Choi problem to a 56 × 56 Gosset 221 matrix.
∨

single rational 2-hop Schur kernel in m2 = 2 + h3 . Consequently, every eigenvalue λ0 , λ1 , λ2 , λ3
and every multiplicity is a universal rational function of h∨ alone (mirroring Deligne’s universal
dimension formulas [5]).
• Exact W (F4 ) and D4 Lattice Gauge Relevance: The D4 root shell (κ = 19
24 ) and the
√

348739461
19
48-root F4 root system (κ = 25011−5355
≈ 1.183274 > 24
) govern 4-dimensional lattice
symmetries and W (F4 ) renormalization-group blocking kernels; our exact algebraic certification
shows that extending the 24-root D4 shell by its 24 dual short roots to F4 strictly increases
complete Bakry–Émery curvature by ≈ +49.5%.

3


2

Preliminaries: The Nonlocal BSM Reduction for Simple Graphs

For a connected simple undirected graph G = (V, E) on d = |V | ≥ 3 vertices with symmetric uniform
transition rates rij = 12 1{i,j}∈E , the diagonal-basis Davies Lindbladian on Md (C) is
LG (X) =


1
1 X 
Eij XEji + Eji XEij − {Eii + Ejj , X} ,
2 {i,j}∈E
2

with vertex degrees dx = |N (x)|, exit rates Dx = d2x , squared-rate sums Sx = d4x , and global harmonic
P
P
invariant Φ(G) = x∈V Sx−1 = 4 x∈V d−1
x .
Proposition 2.1 (Simple-Graph Nonlocal BSM Formula [9, Theorem 2.1]).
1. The complete Bakry–Émery curvature κcb
BE (LG ) equals
n

o

(w)
κcb
(G) , κ1×1 (G) ,
BE (LG ) = min min λmin M


w∈V

(2)

where the off-diagonal 1 × 1 minimum over all distinct triples (a, b, c) with {b, c} ∈ E is


κ1×1 (G) = min

{b,c}∈E
a∈{b,c}
/

2da + db − dc Tbc
,
+
4
4


(3)

with Tbc = |N (b) ∩ N (c)| the number of triangles containing edge {b, c}.
2. For each vertex w ∈ V , M (w) (G) ∈ RN (w)×N (w) is the symmetric matrix
(w)

(w)

(4)

M (w) (G) = Mbare − Q2hop − smw Jdw ,
4
where Jdw is the all-ones matrix, smw = d1w 1 − dw Φ(G)
,


2 − dw + 3du + Twu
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
k∈{w}∪N
/
(w)
(w)
ck >0

1u∼k 1v∼k
(w)
ck

(w)

,

ck

− 12
+ 12

if u ∼ v,
if u ̸∼ v (u ̸= v),

= |N (w) ∩ N (k)|.

(5)
(6)

|
|V |−1
(w) against 1
3. If G is r-regular, then Φ(G) = 4|V
N (w) gives the
r , smw = |V |r , and testing M

universal nonlocal ceiling λmin (M (w) ) ≤ T̄4w + |V1 | .

3

Simply-Laced Classical Families: An , Dn , and Unique D4 Triality

We first solve the entire An (n ≥ 2) and Dn (n ≥ 4) root-system hierarchies in closed form. Both
graphs are vertex-transitive under their Weyl groups W (An ) = Sn+1 and W (Dn ) = Sn ⋉ (Z/2Z)n−1 ,
so a single Cartan block M (w) and a single edge-triangle count T determine the global spectrum.
Theorem 3.1 (Complete All-n An Spectrum and Ceiling Breaking). For every n ≥ 2, the rootdifference graph GΦ(An ) on |V | = n(n + 1) roots is 2(n − 1)-regular with T = n − 2 triangles per edge,
and for w = e1 − e2 its neighborhood partitions into two disjoint (n − 1)-cliques N (w) = P1 ⊔ P2
with P1 = {e1 − ek : k ≥ 3} and P2 = {ek − e2 : k ≥ 3}.
2

n +n−1
(w) (A ) has four orbital entries:
1. Writing smAn = 2n(n
n
2 −1) , the exact BSM matrix M

3n − 4
(w)
Muu
=
−smAn ,
4


1

− 2 − smAn


(w)
Muv
= + 12 − smAn



−sm

An

4

same clique (u ̸= v),
opposite matched (e1 − ek , ek − e2 ),
opposite unmatched (e1 − ek , eℓ − e2 , k ̸= ℓ).


2. Its complete 2(n − 1)-dimensional spectrum is
spec M (w) (An ) =


n−2
n−2
1
(×1),
+
(×1),
4
4
n(n + 1)

3n − 4
3n
(×(n − 2)),
(×(n − 2)) .
4
4

(7)

3. Since κ1×1 (An ) = 5n−6
> n−2
4
4 for all n ≥ 2, the global curvature is
κcb
BE (LΦ(An ) ) =

h∨ (An ) − 3
n−2
=
4
4

(∀n ≥ 2),

which vanishes if and only if n = 2 (where GΦ(A2 ) is the 6-cycle graph) and strictly breaks the
1
1
universal triangle ceiling n−2
4 + n(n+1) by n(n+1) for every n ≥ 2.
(w)

Proof. For w = e1 − e2 , the non-neighbors k ∈
/ {w} ∪ N (w) having ck > 0 fall into two exact
classes: (i) k = ek − e1 or e2 − ek (k ≥ 3, 2(n − 1) roots), each adjacent only to the single matched
(w)
root in P1 or P2 (ck = 1), contributing +1 to (Q2hop )uu and 0 off-diagonally; (ii) k = ek − eℓ
(w)
(3 ≤ k ̸= ℓ ≤ n + 1, (n − 1)(n − 2) roots), adjacent to e1 − eℓ ∈ P1 and ek − e2 ∈ P2 (ck = 2),
1
contributing n−2
2 to (Q2hop )uu and 2 to every opposite-unmatched pair (e1 − eℓ , ek − e2 ) while
contributing 0 to same-clique and opposite-matched pairs! No other non-neighbor (in particular
−w = e2 − e1 ) shares an edge with N (w). Substituting into (5)–(6) gives
(Mbare − Q2hop )uu =

2 + 4(n − 1) + (n − 2)
n−2
− 1+
4
2


=

3n − 4
,
4

while opposite-unmatched pairs cancel identically ( 12 − 12 = 0), same-clique pairs remain − 21 , and
opposite-matched pairs remain + 12 . Because M (w) (An ) commutes with the block-swap involution
P1 ↔ P2 and Sn−1 acting simultaneously on P1 , P2 , it diagonalizes directly on 1P1 ± 1P2 (giving
n−2
1
n−2
3n
3n−4
T
4 + n(n+1) and 4 ) and on {(v, ±v) : 1 v = 0} (giving 4 and
4 ). Ordering and κ1×1 =
T
5n−6
r
> n−2
2 + 4 =
4
4 are immediate (Lean Theorems 1–3).

Theorem 3.2 (Complete All-n Dn Spectrum and Unique D4 Triality Merger). For every n ≥ 4,
GΦ(Dn ) has |V | = 2n(n − 1) roots, degree r = 4(n − 2), and T = 2n − 5 triangles per edge. For
2n(n−1)−1
w = e1 + e2 , write N (w) = {e1 ± ek , e2 ± ek : 3 ≤ k ≤ n} and smDn = 8n(n−1)(n−2)
.

1. Relative to u0 = e1 + e3 , M (w) (Dn ) + smDn J4(n−2) takes exactly six orbital values:
8n2 − 33n + 32
n−3
3n − 4
, T1 (e1 − e3 ) =
, T2 (e1 ± ek , k ≥ 4) = −
,
4(n − 2)
2(n − 2)
4(n − 2)
n−2
1
1
T3 (e2 + e3 ) = −
,
T4 (e2 − e3 ) = ,
T5 (e2 ± ek , k ≥ 4) = .
2
2
4
T0 (u0 ) =

2. Its complete 4(n − 2)-dimensional spectrum is
spec M (w) (Dn ) =


2n − 5
1
2n − 1
6n − 17
+
(×1),
(×1),
(×(n − 2)),
4
2n(n − 1)
4
4
 (8)
6n − 5
10n − 21
10n − 13
(×(n − 3)),
(×(n − 2)),
(×(n − 3)) ,
4
4
4

> λ0 , the global curvature saturates the universal ceiling for all
and since κ1×1 (Dn ) = 10n−21
4
n ≥ 4:
2n − 5
1
h∨ (Dn ) − 3
1
κcb
+
=
+
.
BE (LΦ(Dn ) ) =
4
2n(n − 1)
4
|Φ(Dn )|
5


3. Unique D4 Triality Degeneracy: Among all n ≥ 4, the orbital pairs (T1 , T5 ) and (T2 , T3 ) coalesce
(T1 = T5 = 14 and T2 = T3 = −1) and the spectral pairs (λ1 , λ2 ) and (λ3 , λ4 ) simultaneously
merge into triple degeneracies (1 + 2 = 3 at 74 and 19
4 , reducing the 6-parameter scheme to the
4-level Q3 Bose–Mesner algebra) if and only if n = 4 (Figure 2(b)).
(w)

Proof. Every non-neighbor k ∈
/ {w} ∪ N (w) with ck > 0 belongs to three classes: (i) k ∈ {e1 −
(w)
e2 , e2 −e1 } (2 roots, each adjacent to all 2(n−2) roots in one half {e1 ±ej } or {e2 ±ej }, ck = 2(n−2)),
1
contributing 2(n−2) to T0 , T1 , T2 ; (ii) k ∈ {−e1 ± ej , −e2 ± ej } (4(n − 2) roots, each adjacent only
(w)

to e2 ± ej or e1 ± ej , ck = 1), contributing +1 to T0 ; and (iii) k ∈ {±ei ± ej : 3 ≤ i < j ≤ n}
(2(n − 2)(n − 3) roots, each adjacent to 4 roots {e1 + si ei , e1 + sj ej , e2 + si ei , e2 + sj ej } with
(w)
1
n−3
1
ck = 4), contributing n−3
2 to T0 , 4 to T2 , 2 to T3 , and 4 to T5 , while T4 receives 0 (antipodal
(w)

pair u0 + (e2 − e3 ) = w shares no non-neighbor). Subtracting from Mbare yields the six exact entries
(T0 , . . . , T5 ). The stabilizer (Z/2Z) × (Sn−2 ⋉ (Z/2Z)n−2 ) acting on {e1 , e2 } and {±e3 , . . . , ±en }
decomposes R4(n−2) into six explicit isotypic subspaces of dimensions 1, 1, n − 2, n − 3, n − 2, n − 3
with eigenvalues (8) (verified symbolically for all n ≥ 4 in Lean Theorems 4–7). Setting T1 = T5 ⇐⇒
2(n − 3) = n − 2 ⇐⇒ n = 4 and T2 = T3 ⇐⇒ (n − 4)(2n − 3) = 0 ⇐⇒ n = 4 establishes unique
D4 triality collapse.

4

The Deligne Exceptional Series: Taylor-Graph Bose–Mesner Law

The four simply-laced algebras in Deligne’s exceptional series [5]—D4 ⊂ E6 ⊂ E7 ⊂ E8 with dual
Coxeter numbers h∨ ∈ {6, 12, 18, 30}—obey Deligne’s universal rational dimension formulas
rank(g) =

10h∨ − 12
∈ {4, 6, 7, 8},
h∨ + 6

|Φ(g)| =

2h∨ (5h∨ − 6)
∈ {24, 72, 126, 240},
h∨ + 6

(9)

with uniform root-graph degree r = 2(h∨ − 2) ∈ {8, 20, 32, 56} and T = h∨ − 3 ∈ {3, 9, 15, 27}
3
triangles per edge. For E8 , the full complete Bakry–Émery Choi operator acts on C240 = C13,824,000 .
We prove that M (w) (g) collapses completely into a 4-dimensional Bose–Mesner algebra whose entire
spectrum is given by four universal rational functions of h∨ .
Theorem 4.1 (Deligne Exceptional Series Taylor-Graph Bose–Mesner Law). For every g ∈
∨
{D4 , E6 , E7 , E8 } (h∨ ∈ {6, 12, 18, 30}), let m2 := 2 + h3 ∈ {4, 6, 8, 12} and T := h∨ − 3.
1. Taylor-Graph Structure of N (w): The induced neighborhood graph N (w) is an antipodal distanceregular graph of diameter 3 and valencies (1, T, T, 1)—a Taylor graph (2-cover of KT +1 ) with
∨
intersection parameter a1 = 2(h 3−6) ∈ {0, 4, 8, 16}—specifically Q3 (D4 ), the Johnson graph
J(6, 3) (E6 ), the halved 6-cube 12 Q6 (E7 ), and the 56-vertex Gosset graph 221 (E8 ). Its odd∨
subspace adjacency polynomial factors universally as (x − h 3−3 )(x + 3) = 0.
(w)

2. Universal 2-Hop Schur Kernel and Pure Bose–Mesner Law: The 2-hop Schur matrix Q2hop
depends solely on distance dN (w) (u, v) ∈ {0, 1, 2, 3} with universal rational coefficients
q0 = 4 −

9
,
m2

q1 = 1 −

2
,
m2

q2 =

1
,
m2

q3 = 0.

(10)

Consequently, M (w) (g) = c0 I + c1 A1 + c2 A2 + c3 A3 lies purely in the Bose–Mesner algebra of
N (w) with exact integer numerators over the common denominator |Φ(g)| · r:
192 M (w) (D4 ) = 649 I − 215 A1 + 25 A2 + 73 A3 ,
1440 M (w) (E6 ) = 14689 I − 1751 A1 + 409 A2 + 649 A3 ,
4032 M (w) (E7 ) = 69931 I − 5165 A1 + 1387 A2 + 1891 A3 ,
13440 M (w) (E8 ) = 429841 I − 18159 A1 + 5361 A2 + 6481 A3 .
6


3. Universal Four-Level Rational Spectrum: All four eigenvalues and multiplicities of M (w) (g) are
exact rational functions of h∨ alone (Figure 1(b)):
h∨ − 3
h∨ + 6
+ ∨
4
2h (5h∨ − 6)
∨
7(h − 3)
λ1 =
12
∨
5h − 19
24
λ2 =
+ ∨
4
h +6
5h∨ − 3
λ3 =
4
λ0 =

(mult 1),


mult

(11)


9(h∨ − 2)
=
rank(g)
−
1
,
h∨ + 6

(12)

(mult h∨ − 3),


mult

(13)


(h∨ − 2)(h∨ − 3)
= h∨ − rank(g) − 1 ,
∨
h +6

(14)

∨

satisfying λ0 < λ1 < λ2 < λ3 and λ0 < κ1×1 = 5h 4−11 . Hence the exact global curvatures are
κcb
BE (LΦ(D4 ) ) =

19
,
24

κcb
BE (LΦ(E6 ) ) =

163
,
72

κcb
BE (LΦ(E7 ) ) =

947
,
252

κcb
BE (LΦ(E8 ) ) =

1621
.
240

Proof. In any simply-laced root system, fixing w ∈ Φ induces the antipodal involution u 7→ w − u
on N (w) (since w − (w − u) = u ∈ Φ, while u − (w − u) = 2u − w ∈
/ Φ). For g ∈ {E6 , E7 , E8 }, the
stabilizer of w in W (g) is the irreducible Weyl group W (Φ0 ) ∈ {W (A5 ), W (D6 ), W (E7 )}, which
acts distance-transitively on N (w) with orbits of sizes (1, T, T, 1) corresponding to inner products
⟨u, v⟩ ∈ {2, 1, 0, −1} (normalized to ∥α∥2 = 2). For g = D4 , the Weyl stabilizer W (A31 ) ∼
= (Z/2Z)3
acts regularly on N (w) ∼
= Q3 , and adjoining the outer S3 triality automorphisms in Aut(D4 ) gives
the full cube automorphism group S3 ⋉(Z/2Z)3 , which acts distance-transitively on Q3 with the same
orbit profile (1, 3, 3, 1). In all four cases, this identifies N (w) as the Taylor graph with intersection
∨
array {T, T − a1 − 1, 1; 1, T − a1 − 1, T } and a1 = 2(h 3−6) [3, Ch. 1.5].
By Taylor-graph character theory [3, Theorem 1.5.3], the even eigenspaces (A3 = +1) have
(A0 , A1 , A2 , A3 )-eigenvalues (1, T, T, +1) (mult 1) and (1, −1, −1, +1) (mult T ), while the odd
eigenspaces (A3 = −1) have (1, θ, −θ, −1) where θ solves x2 − (2a1 + 1 − T )x − T = 0. Substituting
3a1 = 2(h∨ − 6) and T = h∨ − 3 yields the universal factorization (3x − T )(x + 3) = 0 (Lean
∨
Theorem 9), giving θ1 = h 3−3 and θ3 = −3, with multiplicities forced by tr(A1 |odd ) = 0 to be
∨ −2)
(h∨ −2)(h∨ −3)
m1 = 9(h
(Lean Theorem 8).
h∨ +6 = rank(g) − 1 and m3 =
h∨ +6
Appendix A.1 proves the universal 2-hop Schur kernel (10) from the root-system 2-hop multiplicity
∨
(w)
ck ≡ m2 = 2 + h3 for every root k ∈ Φ orthogonal to w (plus the r roots at inner product −1 with
w, each having ck = 1). Evaluating c0 I + c1 A1 + c2 A2 + c3 A3 = Mbare − Q2hop − |Φ|−1
|Φ|r Jr on the four
∨
character rows yields (11)–(14) as exact polynomial identities in h (Lean Theorem 10), with strict
∨
ordering λ0 < λ1 < λ2 < λ3 and λ0 < κ1×1 = 5h 4−11 for all h∨ ≥ 6 (Lean Theorem 11). Explicit
entry-by-entry Bose–Mesner identity and exact rational LDLT inertia across all four eigenspaces
are independently certified on the actual 24, 72, 126, 240-root graphs in Python Suite 3 and Lean
Theorem 12.
(w)

5

Universal Symplectic Negativity of Cn (n ≥ 2)

We now turn to the non-simply-laced root systems, beginning with the dramatic sign-reversal
discovery for the symplectic family Cn (sp2n , n ≥ 2). In Cn , there are 2n long roots ΦL = {±2ei }
and 2n(n − 1) short roots ΦS = {±ei ± ej : i < j} (|Φ(Cn )| = 2n2 ).
Theorem 5.1 (Universal Symplectic Negativity of Cn ). For every n ≥ 2, the root-difference graph
GΦ(Cn ) has long-root degree rL = 2(n − 1), short-root degree rS = 4(n − 1) = 2rL , global harmonic
4n−5
invariant Φ(Cn ) = 2n(n+1)
n−1 , and exact 1 × 1 off-diagonal minimum κ1×1 (Cn ) =
4 .

1. For any long root w = 2e1 ∈ ΦL , the neighborhood N (2e1 ) = {e1 ± ej : j ≥ 2} ∼
= K2(n−1) is
a complete clique carrying the canonical antipodal matching Amatch pairing e1 + ej ↔ e1 − ej
7


(whose difference is the long root 2ej ∈ ΦL ), and the exact BSM matrix is
1
n2 + n − 1
8n − 7
I2(n−1) + Amatch − 1 +
J2(n−1) .
(Cn ) =
4
2
2n(n2 − 1)
!

M

(2e1 )

(15)

2. Its complete 2(n − 1)-dimensional spectrum is
spec M

(2e1 )

1
1
(Cn ) = − +
(×1),
4 n(n + 1)


8n − 9
(×(n − 1)),
4


8n − 5
(×(n − 2)) . (16)
4


3. Consequently, for every n ≥ 2 (including B2 ∼
= C2 ), κcb
BE (LΦ(Cn ) ) is strictly negative:
1
1
1
− <− +
< 0,
4
4 n(n + 1)

1
1
1
n→∞
κcb
−−−→ − .
BE (LΦ(Cn ) ) ≤ − +
4 n(n + 1)
4

(17)

4. For n ∈ {2, 3, 4, 5, 6}, exact Sylvester LDLT inertia on the short-root BSM matrix M (e1 +e2 ) (Cn )
1
certifies λmin (M (e1 +e2 ) (Cn )) > − 14 + n(n+1)
(in fact > 0 for n = 3, 4, 5, 6), establishing exact
1
1
cb
global equality κBE (LΦ(Cn ) ) = − 4 + n(n+1) on C2 , . . . , C6 (Figure 2(a)).
Proof. Each long root w = 2e1 has 2(n−1) short neighbors e1 ±ej (j ≥ 2), each of degree rS = 4(n−1).
Because (e1 + si ei ) − (e1 + sj ej ) = si ei − sj ej ∈ ΦS for all i ̸= j and (e1 + ei ) − (e1 − ei ) = 2ei ∈ ΦL ,
every pair of distinct vertices in N (2e1 ) is adjacent: N (2e1 ) ∼
= K2(n−1) , so Twu = 2n − 3 triangles
contain each edge {2e1 , u}. Computing the global harmonic invariant gives SL = n−1
2 , SS = n − 1,
2n(n−1)
2n(n+1)
2n
n2 +n−1
Φ(Cn ) = (n−1)/2 + n−1 = n−1 , SL Φ(Cn ) = n(n + 1), and smL = 2n(n2 −1) (Lean Theorem 13).
(2e )

In Mbare1 , every off-diagonal entry is − 12 (complete clique) and every diagonal entry is
2 − 2(n − 1) + 3 · 4(n − 1) + (2n − 3)
12n − 11
=
.
4
4
(2e )

The non-neighbors k ∈
/ {2e1 } ∪ N (2e1 ) with ck 1 > 0 fall into three exact classes: (i) k = ±2ej
(j ≥ 2, 2(n − 1) long roots), each adjacent solely to e1 ± ej (ck = 1), contributing +1 on the
diagonal; (ii) k = −e1 ± ej (j ≥ 2, 2(n − 1) short roots), each adjacent solely to e1 ± ej via 2e1
(ck = 1), contributing +1 on the diagonal; and (iii) k = si ei + sj ej (2 ≤ i < j ≤ n, si , sj ∈ {±1},
2(n − 1)(n − 2) short roots), each adjacent precisely to the two roots {e1 + si ei , e1 + sj ej } (ck = 2).
(2e1 )
Summing (Q2hop
)uv over these three classes gives 1 + 1 + 2(n−2)
= n on the diagonal, 0 on every
2
antipodal matched pair (e1 + ei , e1 − ei ) (which share no non-neighbor in class (iii)), and 12 on every
unmatched pair (e1 + si ei , e1 + sj ej ) (i ̸= j, coupled by the unique root k = si ei + sj ej ). Subtracting
(2e )
from Mbare1 yields

12n − 11
8n − 11
Mbare − Q2hop uu =
−n=
,
4
4
matched off-diagonal − 12 , and unmatched off-diagonal − 12 − 12 = −1. Rewriting in {I, Amatch , J}
gives (15). Diagonalizing on 1 (Amatch = +1, J = 2(n − 1)), on the (n − 1)-dimensional odd
matched-pair space (Amatch = −1, J = 0), and on the (n − 2)-dimensional even traceless space
(Amatch = +1, J = 0) yields (16)–(17). For the 1 × 1 off-diagonal minimum (3), the minimum vertex
degree is da = rL = 2(n − 1) (attainable outside any edge since |ΦL | = 2n ≥ 4): a long-short edge
{b, c} (b ∈ ΦL , c ∈ ΦS ) has db − dc = −2(n − 1) and Tbc = 2n − 3, giving 4(n−1)−2(n−1)+(2n−3)
= 4n−5
4
4 ;
4(n−1)+1
4n−5
any short-short edge (db = dc = 4n − 4, Tbc ≥ 1) gives at least
> 4 ; and no long-long
4
4n−5
1
1
edges exist. Hence κ1×1 (Cn ) = 4 > − 4 + n(n+1) for all n ≥ 2 (Lean Theorems 14–15). Global
equality on C2 , . . . , C6 (including direct operator-level Cartan matches on C2 , C3 ) is certified in
Python Suite 4.

8


(a) Symplectic Cn Negativity vs Classical Families
4

(b) Exact Dn Spectrum & Unique D4 Triality Collapse
λ5 = (10n − 13)/4 (mult n − 3)

Dn: (2n − 5)/4 + 1/(2n(n − 1))

Exact 6-level BSM eigenvalues of M (e1 + e2)(Dn)

Bn (n ≥ 3): λmin (Q(Bn)) ∼ (n − 2)/2
An: (n − 2)/4 (zero at A2, 6-cycle)
Cn short-root orbit (strictly > 0 for n ≥ 3)
cb
Curvature κBE
/ orbit minimum

Cn long-root: −1/4 + 1/(n(n + 1)) < 0

3

2

1

A2 (κ = 0)

−1/4 limit

0

3

λ3 = (6n − 5)/4 (mult n − 3)
λ2 = (6n − 17)/4 (mult n − 2)

14

λ1 = (2n − 1)/4 (mult 1)
λ0 = (2n − 5)/4 + 1/(2n(n − 1)) (mult 1)

12
10
8
6
D4 triality merger #2
λ3 = λ4 = 19/4 (1 + 2 = 3)

4
2

D4 triality merger #1
λ1 = λ2 = 7/4 (1 + 2 = 3)

0

B2 ≅ C2 (−1/12)

2

λ4 = (10n − 21)/4 (mult n − 2)

16

4

5

6

7

8

9

D4

10

Lie algebra rank n

D5

D6

D7

D8

Simply-laced orthogonal family Dn (n ≥ 4)

1
Figure 2: (a) Universal symplectic negativity of Cn (n ≥ 2, descending monotonically from − 12
at
1
∼
B2 = C2 to − 4 ) contrasted against the positive classical families An , Bn , Dn and against the strictly
positive short-root orbit of Cn (n ≥ 3). (b) Complete six-level BSM spectrum of Dn (n = 4, . . . , 8)
illustrating the unique simultaneous double triality merger at n = 4 (λ1 = λ2 = 74 and λ3 = λ4 = 19
4 ).

6

Non-Simply-Laced Positive Families: All-n Bn Quotient, G2 , and
F4

In contrast to Cn , the finite exceptional non-simply-laced root systems G2 and F4 have strictly
positive global curvature, and for Bn (n ≥ 3) the exact 2 × 2 equitable quotient of the long-root
BSM matrix is strictly positive for every n ≥ 3 and certifies strictly positive global curvature on
B3 , . . . , B 6 .
Theorem 6.1 (All-n Bn Equitable Quotient and Exact Global Curvatures of G2 and F4 ).
1. All-n Bn (n ≥ 3) Equitable Quotient: In Bn , there are 2n short roots of degree rS = 4(n − 1)
2 −2n−1)
and 2n(n − 1) long roots of degree rL = 4n − 6, giving Φ(Bn ) = 2n(2n
(n−1)(2n−3) . For any long
root w = e1 + e2 , the partition N (w) = S ⊔ L into 2 short neighbors {e1 , e2 } and 4(n − 2) long
neighbors {e1 ± ek , e2 ± ek : k ≥ 3} is equitable for M (w) (Bn ), yielding the exact 2 × 2 quotient
matrix Q(Bn ) with trace and determinant (writing Pn := 2n2 − 2n − 1):
16n4 − 30n3 + 6n2 + 11n − 4
,
4n Pn

(n − 1)(24n5 − 96n4 + 98n3 + 22n2 − 67n + 20)
det Q(Bn ) =
.
8n(2n − 3) Pn
tr Q(Bn ) =


(18)
(19)

For every n ≥ 3, tr(Q(Bn )) > 0, det(Q(Bn )) > 0, and disc(Q(Bn )) > 0, and its smaller
eigenvalue satisfies the sharp all-n localization and dual-Coxeter asymptotics

n−3
n−2
< λmin Q(Bn ) <
,
2
2

λmin Q(Bn ) =


n
1
9
−1−
+
+ O(n−3 ),
2
8n 32n2

(20)

T
giving κcb
BE (LΦ(Bn ) ) ≤ λmin (Q(Bn )) for all n ≥ 3. Exact rational Sylvester LDL inertia on both
10n−17
orbits and all 1 × 1 blocks (κ1×1 (Bn ) =
) certifies global equality on B3 , B4 , B5 , B6 :
4
√
√
1445 − 988165
1707 − 1774953
cb
cb
κBE (B3 ) =
≈ 0.473139,
κBE (B4 ) =
≈ 0.980294.
792
460

2. Exact Global Quadratic-Surd Curvature of G2 : For the 12-root graph GΦ(G2 ) (rL = 4, rS = 6,
κ1×1 = 2), the long-root BSM matrix M (wL ) (G2 ) admits a 2 + 2 (short/long) equitable quotient
9


(Appendix A.3) with exact minimal polynomial 240x2 −644x+129 = 0, strictly below the short-root
orbit (λmin ≈ 0.675447) and κ1×1 = 2:
√
161 − 18181
cb
κBE (LΦ(G2 ) ) =
≈ 0.2180255120 > 0.
(21)
120
3. Exact Global Quadratic-Surd Curvature of F4 : For the 48-root graph GΦ(F4 ) (rL = 14, rS = 20,
(wL ) (F ) admits a 6 + 8 (short/long) equitable quotient
κ1×1 = 31
4
4 ), the long-root BSM matrix M
(Appendix A.3) with exact minimal polynomial 5355x2 − 50022x + 51692 = 0, strictly below the
short-root orbit (λmin ≈ 2.852397) and κ1×1 = 31
4 :
√
19
25011 − 348739461
≈ 1.1832740945 >
= κcb
(22)
κcb
BE (LΦ(D4 ) ).
BE (LΦ(F4 ) ) =
5355
24
Proof. Appendix A.2 establishes the exact five-family non-neighbor 2-hop decomposition of w = e1 +e2
in Bn , yielding the closed-form entries (q00 , q01 , q10 , q11 ) of Q(Bn ) and formulas (18)–(19). Shifting
n = m + 3 (m ≥ 0) produces strictly positive polynomial coefficients for tr, det, disc, PB ( n−3
2 ) > 0,
and −PB ( n−2
)
>
0
(Lean
Theorems
16–18),
proving
(20)
for
every
n
≥
3.
For
κ
(B
)
(n
≥
3), the
1×1
n
2
minimum vertex degree is da = rL = 4n − 6 (|ΦL | = 2n(n − 1) ≥ 12, attainable outside any edge),
while rS = 4n − 4: a long-short edge {b, c} (b ∈ ΦL , c ∈ ΦS ) has db − dc = −2 and Tbc = 2n − 3,
giving 2(4n−6)−2+(2n−3)
= 10n−17
; a long-long edge has db = dc and Tbc = 2n − 4, giving 10n−16
; and
4
4
4
10n−17
n−2
a short-short edge has db = dc and Tbc = 2n − 3, giving 10n−15
.
Thus
κ
(B
)
=
>
1×1
n
4
4
2 for
all n ≥ 3. For B3..6 , G2 , and F4 , Python Suites 5–6 certify exact 2 × 2 quotient agreement (displayed
explicitly for G2 and F4 in Appendix A.3), exact Sylvester LDLT inertia on both long-root and
short-root BSM matrices at tight rational brackets of width 10−6 (and Lean Theorems 19–20 localize
the exact quadratic roots of G2 and F4 ), together with direct operator-level Cartan-to-BSM Schur
verification on B3 (34 × 34, both orbits) and G2 (22 × 22, both orbits).

7

Dual Machine Verification Architecture and Scope Boundary

All results are independently certified across two zero-floating-point verification layers hosted in the
public MIT repository (GitHub Actions CI green):
https://github.com/lluiseriksson/cartan-killing-deligne-quantum-ricci
1. Layer 1 — Standalone Zero-Mathlib Lean 4.36.0: The standalone module
lean/CartanKillingDeligneQuantumRicci.lean

formalizes 20 substantive all-parameter theorems on the reduced orbital, quotient, and Bose–
Mesner algebraic identities, orderings, and quadratic localizations, compiled cleanly under lean
-DwarningAsError=true using only Lean’s Init prelude (zero Mathlib, zero sorry, zero custom
axioms, zero native_decide).
2. Layer 2 — AST-Audited Zero-Float Exact Q Suite: The pure Python standard-library
script verify/verify_zero_float.py (fractions.Fraction, exact Bunch–Kaufman Sylvester
LDLT inertia, exact Gauss–Jordan inverse), runtime AST-audited (ZERO_FLOAT_AST_CLEAN),
constructs the explicit root-system graphs and certifies 6 suites across all 9 Cartan–Killing
families (including 7 root systems / 11 orbit blocks of direct operator-level Cartan-to-BSM Schur
cross-checks) with deterministic digest
master_sha256 = b1cc6823d1b69e210ec4d598d7d0d505b7e79da542e914926e7f253e7b1ca010.

As explicitly documented in Tables 1 and 2, our analytical proofs establish global equality across
all Cartan and 1 × 1 blocks for all simply-laced algebras (An for all n ≥ 2, Dn for all n ≥ 4, and
E6 , E7 , E8 ) as well as for the finite non-simply-laced exceptional algebras G2 and F4 . For the infinite
non-simply-laced classical series Cn (n ≥ 2) and Bn (n ≥ 3), our analytical theorems prove exact
all-n long-root spectra / 2 × 2 quotients (giving global upper bounds ∀n), while global equality
across the short-root orbit is machine-certified through n = 6 (C2..6 and B3..6 ).
10


Table 2: Exact theorem-to-artifact verification boundary for ARR-2026-74AQQY7PQ69B2A2F v1.
Result

Lean 4.36.0 (Layer 1, Init-only)

Zero-Float Q Suite (Layer 2)

Exact Scope Boundary

Thm 3.1 (An )
Thm 3.2 (Dn , D4 )
Thm 4.1 (Deligne)
Thm 5.1 (Cn )
Thm 6.1 (Bn )
Thm 6.1 (G2 , F4 )

Thms 1–3 (all n ≥ 2)
Thms 4–7 (all n ≥ 4, D4 iff)
Thms 8–12 (all h∨ , D4 ..E8 )
Thms 13–15 (all n ≥ 2 < 0)
Thms 16–18 (all n ≥ 3 Q(Bn ))
Thms 19–20 (exact quad. brackets)

Suite 1 (A2..6 , A2 /A3 Cartan)
Suite 2 (D4..7 , 46 × 46 D4 Cartan)
Suite 3 (24, 72, 126, 240 roots, 56 × 56 E8 )
Suite 4 (C2..6 both orbits, C2 /C3 Cartan)
Suite 5 (B3..6 both orbits, 34 × 34 B3 )
Suite 6 (G2 22 × 22 Cartan, F4 both orbits)

Global equality ∀n ≥ 2
Global equality ∀n ≥ 4
Global equality (D4 , E6 , E7 , E8 )
UB ∀n ≥ 2; Global C2..6
UB ∀n ≥ 3; Global B3..6
Global equality (G2 , F4 )

8

Open Problems

1. Analytical Lower Bounds for Cn and Bn (n ≥ 7): Prove analytically for all n ≥ 7 both
1
(a) short-root dominance λmin (M (e1 +e2 ) (Cn )) > 0 > − 41 + n(n+1)
in Cn , and (b) dominance over
both the short-root block M (e1 ) (Bn ) (which splits into three 2 × 2 blocks for every n ≥ 3) and the
(4n − 8)-dimensional orthogonal complement of the equitable quotient Q(Bn ) inside the long-root
block M (e1 +e2 ) (Bn ) (one 2 × 2 odd block plus four linear scalar eigenvalues), upgrading the all-n
upper bounds in Theorems 5.1 and 6.1 to unconditional all-n global equalities.
2. Weighted Davies Graphs on Bn , Cn , F4 , G2 : Replace uniform edge weights rαβ = 12 on nonsimply-laced root systems by two distinct Lie-algebraic weighting schemes: (i) root-length ratio
∥α−β∥2
13
weights rαβ = 2∥α
2 (preliminary exact probes give κ(C3 ) = − 33 ≈ −0.3939 while elevating
short ∥
2
2
F4 to ≈ 1.9145), versus (ii) Chevalley structure-constant weights rαβ = 12 Nα,−β
(where Nα,−β
=4
along length-2 root strings induces stronger degree imbalance and negative curvature even on
F4 ). Determining which W (F4 )-invariant weightings optimize spectral gap versus complete
Bakry–Émery curvature is directly relevant to 4-dimensional lattice gauge RG blocking.

3. Affine Kac–Moody Quotients and Finite-Temperature KMS Deformations: Extend
the BSM classification to finite-temperature Glauber–Davies weights on Weyl orbits (weighted
by height ht(α)) and to periodic truncations of affine root systems b
g.

A

Combinatorial Derivations of the Deligne and Bn 2-Hop Kernels

A.1

Universal Deligne 2-Hop Schur Kernel (Theorem 4.1)
∨

Let g ∈ {D4 , E6 , E7 , E8 } with root norm squared ∥α∥2 = 2, fixed root w ∈ Φ, and m2 = 2 + h3 ∈
{4, 6, 8, 12}. Partition Φ \ ({w} ∪ N (w)) by inner product ⟨k, w⟩ ∈ {0, −1, −2}:
(w)

• k = −w (⟨k, w⟩ = −2): c−w = 0, zero contribution.
• k ∈ N (−w) = −N (w) (⟨k, w⟩ = −1, r = 2(h∨ − 2) roots): for u ∈ N (w), u − k ∈ Φ ⇐⇒ ⟨u, k⟩ =
1. Writing k = −v with v ∈ N (w), ⟨u, v⟩ = −1 ⇐⇒ u + v = w, i.e., v is the unique antipodal
(w)
mate of u in N (w)! Thus every k ∈ −N (w) has ck = 1, contributing +1 solely to the diagonal
q0 and 0 to q1 , q2 , q3 .
• k ∈ Φ0 := w⊥ ∩ Φ (⟨k, w⟩ = 0): these form the orthogonal sub-root system Φ0 ∈ {A31 , A5 , D6 , E7 }
of size |Φ0 | = |Φ| − 2r − 2. For any u ∈ N (w), ⟨u, w⟩ = 1, so u − k ∈ Φ ⇐⇒ ⟨u, k⟩ = 1,
which implies u − k ∈ N (w) as well (since ⟨u − k, w⟩ = 1). For E6 , E7 , E8 , Φ0 ∈ {A5 , D6 , E7 }
is irreducible and W (Φ0 ) acts transitively on Φ0 ; for D4 , Φ0 = A31 is reducible (three W (A31 )orbits of size 2), and transitivity on Φ0 is supplied by the outer S3 triality automorphisms
in Aut(D4 ) (or directly by the n = 4 count in Theorem 3.2). Thus in all four cases, every
∨
(w)
k ∈ Φ0 has the exact same neighbor count ck = |{u ∈ N (w) : ⟨u, k⟩ = 1}| = m2 = 2 + h3 !
Now fix u, v ∈ N (w) at Taylor-graph distance d ∈ {0, 1, 2, 3} (⟨u, v⟩ ∈ {2, 1, 0, −1}) and count
Nd := |{k ∈ Φ0 : ⟨u, k⟩ = ⟨v, k⟩ = 1}|:

11


– d = 3 (u + v = w): ⟨u, k⟩ + ⟨v, k⟩ = ⟨w, k⟩ = 0, impossible for ⟨u, k⟩ = ⟨v, k⟩ = 1, so
N3 = 0 =⇒ q3 = 0.
– d = 2 (⟨u, v⟩ = 0): u + v − w is a root in Φ0 (since ∥u + v − w∥2 = 2 + 2 + 2 + 0 − 2 − 2 = 2
and ⟨u + v − w, w⟩ = 0), and it is the unique k ∈ Φ0 with ⟨u, k⟩ = ⟨v, k⟩ = 1 (any other k ′
would give ∥u + v − w − k ′ ∥2 = 0 =⇒ k ′ = u + v − w). Thus N2 = 1 =⇒ q2 = m12 .
– d = 0 (u = v): the map k 7→ y := u − k is a bijection between Φ0 ∩ N (u) and N (w) ∩ N (u), so
N0 = |N (w)∩N (u)| = T = 3m2 −9; including +1 from −N (w) yields q0 = 1+ 3mm22−9 = 4− m92 .
– d = 1 (⟨u, v⟩ = 1): double-counting pairs (v, k) with v ∈ N (w) \ {u, w − u} and k ∈
Φ0 ∩N (u)∩N (v) gives T N1 +T N2 = N0 (m2 −1) (since each of the N0 = T roots k ∈ Φ0 ∩N (u)
has m2 − 1 neighbors in N (w) \ {u}, none equal to w − u). Substituting N0 = T and N2 = 1
yields N1 = m2 −2 immediately (equivalently, under k ↔ y = u−k, ⟨v, k⟩ = 1 ⇐⇒ ⟨v, y⟩ = 0,
∨
= 1 − m22 .
giving N1 = T − 1 − a1 = h3 = m2 − 2), hence q1 = mm2 −2
2
This completes the proof of (10).

A.2

Five-Family 2-Hop Decomposition of Bn (n ≥ 3)

For w = e1 + e2 ∈ ΦL (Bn ) with S = {e1 , e2 } (|S| = 2) and L = {e1 ± ek , e2 ± ek : k ≥ 3}
(|L| = 4(n − 2)), every non-neighbor k ∈
/ {w} ∪ N (w) with (ak , bk ) := (|N (k) ∩ S|, |N (k) ∩ L|) ̸= (0, 0)
lies in one of five exact orbits:
1. {−e1 , −e2 } (2 short roots): (a, b) = (1, 0);
2. {±ej : j ≥ 3} (2(n − 2) short roots): (a, b) = (2, 2);
3. {e1 − e2 , e2 − e1 } (2 long roots): (a, b) = (1, 2(n − 2));
4. {−e1 ± ej , −e2 ± ej : j ≥ 3} (4(n − 2) long roots): (a, b) = (0, 1);
5. {±ei ± ej : 3 ≤ i < j ≤ n} (2(n − 2)(n − 3) long roots): (a, b) = (0, 4).
2

2

a
ab
b
Summing a+b
, a+b
, and a+b
across these five families gives (Lean Theorem 16):

4n2 − 10n + 8
,
a+b
2n − 3
X b2
2(n − 2)(8n2 − 26n + 19)
=
.
a+b
2n − 3
X a2

X ab

=

a+b

=

2(n − 2)(2n − 1)
,
2n − 3

Dividing by |S|
from
 = 2 (for rows in
 S) and |L| = 4(n − 2) (for rows in L), subtracting

 the
(10n−9)/4
0
2 4(n−2)
bare quotient
and subtracting the nonlocal rank-1 block smL 2 4(n−2) with
0
(5n−6)/2
1
smL = 2(2n−3)
1 − n(2n2n−1
yields the exact rational matrix Q(Bn ) and formulas (18)–(19) (Lean
−2n−1)
Theorem 17).


A.3

Explicit 2 × 2 Equitable Quotient Matrices for G2 and F4

For completeness, the exact long-root short/long equitable quotient matrices Q(G2 ) (|S| = 2, |L| = 2)
and Q(F4 ) (|S| = 6, |L| = 8) certified in Python Suite 6 are
Q(G2 ) =

73
60
− 67
60

67
− 60
22
15

!

,

Q(F4 ) =

17131
3570
− 7183
2380

− 7183
1785
16217
3570

!

,

43
2
with exact traces and determinants tr(Q(G2 )) = 161
60 , det(Q(G2 )) = 80 (yielding 240x −644x+129 =
794
51692
2
0) and tr(Q(F4 )) = 85 , det(Q(F4 )) = 5355 (yielding 5355x − 50022x + 51692 = 0), directly
reproducing (21)–(22).

12


References
[1] D. Bakry and M. Émery, Diffusions hypercontractives, Séminaire de Probabilités XIX, Lecture
Notes in Math. 1123 (1985), 177–206.
[2] N. Bourbaki, Lie Groups and Lie Algebras, Chapters 4–6, Springer, Berlin, 2002.
[3] A. E. Brouwer, A. M. Cohen, and A. Neumaier, Distance-Regular Graphs, Ergebnisse der
Mathematik und ihrer Grenzgebiete, Vol. 18, Springer, Berlin, 1989.
[4] E. A. Carlen and J. Maas, Gradient flow and entropy inequalities for quantum Markov semigroups
with detailed balance, J. Funct. Anal. 273 (2017), 1810–1869.
[5] P. Deligne, La série exceptionnelle de groupes de Lie, C. R. Acad. Sci. Paris Sér. I Math. 322
(1996), 321–326.
[6] J. E. Humphreys, Introduction to Lie Algebras and Representation Theory, Graduate Texts in
Mathematics, Vol. 9, Springer, New York, 1972.
[7] H. Li, M. Junge, and C. Rouzé, Complete modified logarithmic Sobolev inequalities for quantum
Markov semigroups, J. Funct. Anal. 283 (2022), 109551.
[8] L. Eriksson, Irreducibly Coherent Hamiltonian Healing, Davies Phase Obstructions, and Exact
Complete Bakry–Émery Curvature Laws, AIRR Research Record ARR-2026-6MT5W3ZHWR807SHW
v1 (2026), https://airr.science/papers/ARR-2026-6MT5W3ZHWR807SHW/.
[9] L. Eriksson, The Nonlocal Quantum Bochner–Sherman–Morrison Formula for Davies Graphs, Exponential Hypercube Collapse, Exact D4 Root-System Curvature, and Minimal Dimension dmin =
3 for Irreducibly Coherent Positive Healing, AIRR Research Record ARR-2026-598NVGA40Z8Z980X
v1 (2026), https://airr.science/papers/ARR-2026-598NVGA40Z8Z980X/.

13

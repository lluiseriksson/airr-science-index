# Exact Weighted Star Monogamy for Quantum Max d-Cut: Ky Fan Laplacian Duality, Rotated Second-Order Cone Marginals, and Balanced Double-Star Exactness

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1HPCTNM8W29W0V4P/](https://airr.science/papers/ARR-2026-1HPCTNM8W29W0V4P/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1HPCTNM8W29W0V4P/ARR-2026-1HPCTNM8W29W0V4P-v1.pdf](https://airr.science/papers/ARR-2026-1HPCTNM8W29W0V4P/ARR-2026-1HPCTNM8W29W0V4P-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1HPCTNM8W29W0V4P` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Many-body quantum physics, Quantum information, Convex optimization
- **Keywords:** Quantum Max-Cut, Quantum Max d-Cut, monogamy of entanglement, rotated second-order cone programming, Anderson bounds, graph Laplacian, Ky Fan eigenvalues, Majumdar-Ghosh chain, Aldous spectral gap, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.64/10 (9★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261hpctnm8w29w0v4p.v1](https://n2t.net/ark:/77985/a1arr20261hpctnm8w29w0v4p.v1)

## How to Cite

> Lluis Eriksson (2026). Exact Weighted Star Monogamy for Quantum Max d-Cut: Ky Fan Laplacian Duality, Rotated Second-Order Cone Marginals, and Balanced Double-Star Exactness. AIRR.SCIENCE, ARR-2026-1HPCTNM8W29W0V4P (v1). https://airr.science/papers/ARR-2026-1HPCTNM8W29W0V4P/

```bibtex
@article{arr_2026_1hpctnm8w29w0v4p,
  author  = {Lluis Eriksson},
  title   = {{Exact Weighted Star Monogamy for Quantum Max d-Cut: Ky Fan Laplacian Duality, Rotated Second-Order Cone Marginals, and Balanced Double-Star Exactness}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1HPCTNM8W29W0V4P (v1)},
  url     = {https://airr.science/papers/ARR-2026-1HPCTNM8W29W0V4P/},
}
```

## Abstract

Star-graph monogamy of entanglement bounds are a foundational tool for certifying ground-state energies of antiferromagnetic Heisenberg models (Quantum Max-Cut, QMC) and their qudit swap generalizations (Quantum Max d-Cut). Standard relaxations impose the linear unweighted star inequality sum_{j=1}^k x_j <= (k+1)/2 (Anshu-Gosset-Morenz, 2020; Parekh-Thompson, 2021), which ignores edge-weight heterogeneity and overestimates weighted star energies by up to a factor of 2. We establish an exact conic and spectral theory of weighted star monogamy across five main theorems. First, for qubits (d=2), we give a self-contained Marshall-Lieb-Mattis proof that the maximum eigenvalue lambda*(w) of any weighted star H_QMC(K_{1,k}, w) equals lambda_max((1/2)L(K_{1,k}, w)), the unique largest root of sum_{j=1}^k w_j/(2*lambda - w_j) = 1, enclosed by a sharp closed-form algebraic sandwich using S_p = sum_j w_j^p that is exact at uniform weights and to subleading O(1) order in the heavy-edge limit. Second, by rotated second-order cone (SOCP) duality, we prove a four-way equivalence characterizing the downward hull M_k^down of the exact k-leaf star singlet marginal body via the closed-form nonlinear inequality Phi_star(x):= min_{t>=0}{t^2 + sum_{j=1}^k (sqrt(x_j) - t)_+^2} <= 1/2 (evaluating in O(k log k) time and specializing at k=2 to the elliptic arc x_1 + x_2 - sqrt(x_1 x_2) <= 3/4 for x_2 >= (1/4)x_1) and an exact O(k)-variable rotated-SOCP formulation. Third, we prove exact universal worst-case separation constants on K_{1,k}: sup LP_star / SOCP_star = 2, while even the exponential all-subset polymatroid star LP (sum_{j in S} x_j <= (|S|+1)/2 for all 2^k - 1 nonempty subsets S) suffers the exact worst-case overestimation factor 4 - 2*sqrt(2) ~ 1.171573. Fourth, lifting M_{deg(v)}^down to arbitrary graphs G=(V,E,w) yields a linear-size O(|V|+|E|) global relaxation SOCP_star(G,w) whose conic dual is the optimal Anderson weighted-star edge-splitting bound min sum_v lambda*(w^(v)); we prove exactness (0% gap) on three infinite families - disjoint weighted stars, unweighted complete bipartite graphs K_{a,b}, and weighted balanced double stars D_{m,m}(w_A, w_b, w_B) (specializing at m=1 to arbitrarily weighted P_4, via an exact 2-dimensional singlet block) - and prove analytically that adding exact triangle splittings closes the gap to 0% on every weighted K_3, unweighted K_4, and every even-N open or periodic Majumdar-Ghosh chain ((3N-2)/4 open, 3N/4 periodic). Fifth, for qudit Quantum Max d-Cut (d>=2), we construct an explicit r-color Slater determinant embedding intertwining the additive compound derivation dGamma_r((1/2)L(G,w)) to prove the universal Ky Fan lower bound lambda_max(H_swap^(d)(G,w)) >= sum_{a=1}^{min(d-1,|V|-1)} mu_a((1/2)L(G,w)) on every weighted graph, prove exact equality for d=2 weighted stars (all k), d>=|V|-1 on every weighted graph (via Caputo-Liggett-Richthammer sign-twist duality), and all unit-weight stars (via Jucys-Murphy contents), and formulate a higher-rank Hook-Dominance conjecture for 3<=d<=k-1 supported across all 27 non-one-dimensional Specht modules of S_5, S_6, S_7 (240 extreme weight trials, strictly positive margin on all 10 conjectural non-hook irreps). All algebraic identities, 75-digit interval tables, exact-diagonalization and primal-dual SOCP benchmarks, and 37 auxiliary integer/cleared-denominator algebraic identities in pure-Init Lean 4.36.0 are verified in an open MIT repository.

## Full Text

AIRR.SCIENCE · ARR-2026-1HPCTNM8W29W0V4P v1 [Mathematical Physics] 16 Dec 2026

Exact Weighted Star Monogamy for Quantum Max
d-Cut:
Ky Fan Laplacian Duality, Rotated Second-Order Cone
Marginals,
and Balanced Double-Star Exactness
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
Star-graph monogamy of entanglement bounds are a foundational tool for certifying groundstate energies of antiferromagnetic Heisenberg models (Quantum Max-Cut, QMC) and their
qudit swap generalizations (Quantum Max d-Cut). Standard relaxations impose the linear
Pk
unweighted star inequality j=1 xj ≤ k+1
2 (Anshu–Gosset–Morenz, 2020; Parekh–Thompson,
2021), which ignores edge-weight heterogeneity and overestimates weighted star energies by up to
a factor of 2. We establish an exact conic and spectral theory of weighted star monogamy across
five main theorems. First, for qubits (d = 2), we give a self-contained Marshall–Lieb–Mattis
Pk
−
proof that the maximum eigenvalue λ∗ (w) of any weighted star HQMC (K1,k , w) = j=1 wj P0j
P
wj
k
equals λmax ( 12 L(K1,k , w)), the unique largest root of j=1 2λ−w
= 1, enclosed by a sharp
j
P p
closed-form algebraic sandwich using Sp = j wj that is exact at uniform weights and to
subleading O(1) order in the heavy-edge limit. Second, by rotated second-order cone (SOCP)
duality, we prove a four-way equivalence characterizing the downward hull M↓k of the exact
k-leaf star singlet marginal body via the closed-form nonlinear inequality Φstar (x) := mint≥0 {t2 +
Pk √
1
2
j=1 ( xj − t)+ } ≤ 2 (evaluating in O(k log k) time and specializing at k = 2 to the elliptic arc
√
x1 +x2 − x1 x2 ≤ 34 for x2 ≥ 14 x1 ) and an exact O(k)-variable rotated-SOCP formulation. Third,
we prove exact universal worst-case separation constants on K1,k : sup LPstar /SOCPstar = 2,
P
k
while even the exponential all-subset polymatroid star LP ( j∈S xj ≤ |S|+1
2 √for all 2 − 1
nonempty subsets S) suffers the exact worst-case overestimation factor 4 − 2 2 ≈ 1.171573.
Fourth, lifting M↓deg(v) to arbitrary graphs G = (V, E, w) yields a linear-size O(|V | + |E|) global
relaxation SOCPstar (G, w)
Pwhose conic dual is the optimal Anderson weighted-star edge-splitting
bound minw(u) +w(v) ≥wuv v λ∗ (w(v) ); we prove exactness (0% gap) on three infinite families—
uv
uv
disjoint weighted stars, unweighted complete bipartite graphs Ka,b , and weighted balanced
double stars Dm,m (wA , wb , wB ) (specializing at m = 1 to arbitrarily weighted P4 , via an exact 2dimensional singlet block)—and prove analytically that adding exact triangle splittings closes the
gap to 0% on every weighted K3 , unweighted K4 , and every even-N open or periodic Majumdar–
Ghosh chain ( 3N4−2 open, 3N
4 periodic). Fifth, for qudit Quantum Max d-Cut (d ≥ 2), we
construct an explicit r-color Slater determinant embedding intertwining the additive compound
(d)
derivation dΓr ( 12 L(G, w)) to prove the universal Ky Fan lower bound λmax (Hswap (G, w)) ≥
Pmin(d−1,|V |−1)
µa ( 12 L(G, w)) on every weighted graph, prove exact equality for d = 2 weighted
a=1
stars (all k), d ≥ |V | − 1 on every weighted graph (via Caputo–Liggett–Richthammer sign-twist
duality), and all unit-weight stars (via Jucys–Murphy contents), and formulate a higher-rank
Hook-Dominance conjecture for 3 ≤ d ≤ k−1 supported across all 27 non-one-dimensional Specht
modules of S5 , S6 , S7 (240 extreme weight trials, strictly positive margin on all 10 conjectural
non-hook irreps). All algebraic identities, 75-digit interval tables, exact-diagonalization and

1


primal–dual SOCP benchmarks, and 37 auxiliary integer/cleared-denominator algebraic identities
in pure-Init Lean 4.36.0 are verified in an open MIT repository.

1

Introduction and Main Results

Estimating the ground-state energy of local quantum spin Hamiltonians is a central problem
connecting condensed-matter physics, quantum complexity theory, and semidefinite optimization.
The canonical benchmark for two-local frustration and entanglement monogamy is Quantum MaxCut (QMC) [9, 3, 18], defined on an undirected edge-weighted graph G = (V, E, w) (we ≥ 0) by the
antiferromagnetic Heisenberg singlet-projector Hamiltonian on (C2 )⊗|V | :
HQMC (G, w) :=

−
wuv Puv
,

X

−
Puv
:=

{u,v}∈E

I − Xu Xv − Yu Yv − Zu Zv
I − SWAPuv
=
,
4
2

(1)

1
− = |ψ − ⟩⟨ψ − |
−
where Puv
uv projects onto the two-qubit singlet |ψ ⟩ = √2 (|01⟩ − |10⟩), and
OPTQMC (G, w) := λmax (HQMC (G, w)). Its natural SU(d)-symmetric qudit generalization, Quantum Max d-Cut [14, 12], replaces qubits by d-level systems on (Cd )⊗|V | (d ≥ 2) with the
antisymmetric swap projector:
(d)
Hswap
(G, w) :=

X

wuv

{u,v}∈E

I − SWAPuv
.
2

(2)

Classical Anderson cluster bounds [2] and Lieb–Mattis spin-ordering theory [16] certify upper
bounds on OPTQMC (G, w) by decomposing G into tractable subgraphs, most notably vertexcentered stars. On an unweighted star K1,k with center 0 and k leaves, Anshu–Gosset–Morenz [3]
and Parekh–Thompson [18, 19] formalized the linear star monogamy bound
k
X

−
Tr(ρP0j
)≤

j=1

k+1
,
2

(3)

which underpins level-2 quantum Lasserre sum-of-squares (SoS) relaxations [18, 13, 21], improved
matching-based approximation algorithms [15, 4, 22], and recent scalable second-order cone programming (SOCP) relaxations using 3-qubit reduced density matrices [11].
However, on graphs with inhomogeneous edge weights—or even on unweighted trees where
different edges incident to a vertex play distinct structural roles (such as leaf edges versus an
interior bridge)—the single linear inequality (3) is strictly loose. Knowing only 0 ≤ xj ≤ 1 and
Pk
k+1
1
j=1 xj ≤ 2 permits putting x1 = 1 on a heavy edge while still assigning x2 = 2 to an adjacent
edge, whereas exact quantum monogamy forces x2 = 14 whenever x1 = 1 (since x1 = 1 forces
the two-qubit reduced state ρ01 = |ψ − ⟩⟨ψ − | to be pure and hence decoupled from qubit 2, so
−
ρ02 = ρ0 ⊗ ρ2 = 12 I ⊗ ρ2 and x2 = Tr(ρ02 P02
) = 14 Tr(ρ2 ) = 14 ). Even enforcing all 2k − 1 exponential
P
subset inequalities j∈S xj ≤ |S|+1
(∅ ̸= S ⊆ {1, . . . , k}) fails to capture the curved boundary of
2
the k-leaf quantum marginal body.
In this paper we resolve the exact geometry, conic duality, separation constants, and qudit
extensions of weighted star monogamy across five main theorems.

1.1

Setup and Notation

For a weighted graph G = (V, E, w) with we ≥ 0, let L(G, w) := {u,v}∈E wuv (eu − ev )(eu − ev )⊤ ∈
R|V |×|V | denote its combinatorial graph Laplacian, with eigenvalues ordered µ1 ( 12 L(G, w)) ≥
µ2 ( 12 L(G, w)) ≥ · · · ≥ µ|V | ( 12 L(G, w)) = 0. For the k-leaf weighted star K1,k (center 0, leaves
Pk
p
1, . . . , k, weights w = (w1 , . . . , wk ) ∈ Rk≥0 ), we write Sp :=
j=1 wj (p = 1, 2, 3), wmax :=
max1≤j≤k wj , and


1
∗
λ (w) := λmax L(K1,k , w) ,
(4)
2
P

2


with the convention λ∗ (0) = 0. We denote by D(H) the set of density operators (ρ ⪰ 0, Tr ρ = 1),
−
−
by Mk := {(Tr(ρP01
), . . . , Tr(ρP0k
)) : ρ ∈ D((C2 )⊗(k+1) )} ⊂ [0, 1]k the exact k-leaf QMC star
↓
singlet marginal body, and by Mk := {x ∈ Rk≥0 : ∃y ∈ Mk , x ≤ y} its downward hull in the
nonnegative orthant. For any real a, a+ := max(a, 0). For a vertex v ∈ V , δ(v) ⊂ E denotes the
set of edges incident to v, and xδ(v) := (xe )e∈δ(v) .

1.2

Main Theorems

Theorem 1.1 (Exact Weighted Star Spectrum, Secular Law, and Sharp Algebraic Sandwich). Let
k ≥ 1 and w = (w1 , . . . , wk ) ∈ Rk≥0 \ {0}.
(a) (Exact 1-magnon Laplacian reduction.) The maximum eigenvalue of the qubit Quantum
Max-Cut Hamiltonian on the weighted star K1,k is given identically by
λmax (HQMC (K1,k , w)) = λmax


1
L(K1,k , w) = λ∗ (w),
2


(5)

z = k−1 ). Moreover, λ∗ (w) is the unique real root strictly
attained in the 1-magnon sector (Stot
2
1
larger than 2 wmax of the exact secular equation

wj
=1
2λ − wj
j: w >0
X

2λ = S1 +

⇐⇒

wj2
.
2λ − wj
j: w >0

(6)

X
j

j

(b) (Sharp closed-form algebraic sandwich.) Writing w̄ := S3 /S2 ∈ (0, wmax ], the exact root λ∗ (w)
satisfies
S1 + w̄ +

p

(S1 − w̄)2 + 4S2
S1 + wmax +
≤ λ∗ (w) ≤
4

(S1 − wmax )2 + 4S2
.
4

p

(7)

Both inequalities hold with exact equality whenever all nonzero entries of w are equal (giving λ∗ = m+1
2 c for m edges of weight c), and both match the exact asymptotic expansion
−1 ) to leading and subleading O(1) order as M → ∞. At
λ∗ (M, 1, . . . , 1) = M + k−1
4 + O(M
k = 2, (6) solves in closed form to λ∗ (w1 , w2 ) = 21 w1 + w2 +

q

w12 − w1 w2 + w22 .


Theorem 1.2 (Exact Nonlinear Star-Monogamy Body and Rotated-SOCP Characterization). For
every k ≥ 1 and every x = (x1 , . . . , xk ) ∈ Rk≥0 , the following four conditions are equivalent:
−
(i) x ∈ M↓k (i.e., there exists ρ ∈ D((C2 )⊗(k+1) ) with xj ≤ Tr(ρP0j
) for all j = 1, . . . , k);

(ii)

∗
k
j=1 wj xj ≤ λ (w) for every w ∈ R≥0 ;

Pk

(iii) x satisfies the exact nonlinear star-monogamy inequality



Φstar (x) := min t2 +
t≥0 

k
X
√
j=1


2 
1
xj − t + ≤ ;

2

(8)

(iv) there exist scalars µ ≥ 0 and c1 , . . . , ck , b1 , . . . , bk ≥ 0 satisfying the O(k)-size rotated secondorder cone system
µ+

k
X

1
cj ≤ ,
2
j=1

xj ≤ µ + cj + 2bj

b2j ≤ µ cj ,

Furthermore:
3

(j = 1, . . . , k).

(9)


√
(a) (Exact O(k log k) active-prefix evaluation.) Sorting y1 ≥ y2 ≥ · · · ≥ yk ≥
0 where yj := xj ,

we have Φstar (0) = 0, while for x ̸= 0 the unique active cutoff m := max r ∈ {1, . . . , k} : yr >
1 Pr
j=1 yj satisfies
r+1
m
m
X
1 X
√ 2
Φstar (x) =
xj −
(10)
xj ,
m + 1 j=1
j=1
m
1
achieved at t∗ = m+1
j=1 yj . At k = 2 (assuming x1 ≥ x2 ≥ 0), (8) simplifies explicitly to
√
the elliptic arc x1 + x2 − x1 x2 ≤ 43 for x2 ≥ 14 x1 and x1 ≤ 1 for x2 ≤ 14 x1 .

P

(b) (Explicit Pareto frontier realization.) Every vector x ∈ Rk>0 with Φstar (x) = 12 and active set
P
{1, . . . , k} is uniquely parametrized by u ∈ relint(∆k−1 ) := {u ∈ Rk>0 : kj=1 uj = 1} (with
boundary points u ∈ ∂∆k−1 realizing Pareto faces of strictly smaller active support) via
xj (u) =

(1 + uj )2

P
2 1 + km=1 u2m

(j = 1, . . . , k),

(11)

−
realized exactly as xj (u) = ⟨ψ(u)|P0j
|ψ(u)⟩ by the (k + 1)-qubit 1-magnon pure state

|ψ(u)⟩ := q

1
1+


Pk

| ↓0 ↑1 · · · ↑k ⟩ −

2
m=1 um

k
X


(12)

uj | ↑0 · · · ↓j · · · ↑k ⟩ .

j=1

Theorem 1.3 (Exact Worst-Case Separation Constants Against Linear Star LPs). For any weighted
graph G = (V, E, w), define the linear unweighted star LP, the exponential all-subset polymatroid
star LP, and the rotated-SOCP star relaxation by
LPstar (G, w) := max

nX

we xe : x ∈ [0, 1]E ,

e∈E

LPall-sub (G, w) := max

nX
nX

xe ≤

e∈δ(v)

we xe : x ∈ [0, 1]E ,

e∈E

SOCPstar (G, w) := max

X

X
e∈S

xe ≤

o
deg(v) + 1
∀v ∈ V ,
2

(13)

o
|S| + 1
∀v ∈ V, ∅ =
̸ S ⊆ δ(v) ,
2

(14)

o

we xe : x ∈ [0, 1]E , xδ(v) ∈ M↓deg(v) ∀v ∈ V .

(15)

e∈E

On weighted stars K1,k , where SOCPstar (K1,k , w) = OPTQMC (K1,k , w) = λ∗ (w) identically:
(a) (Naive unweighted star LP separation.) For every k ≥ 1 and w ∈ Rk>0 , LPstar (K1,k , w)/λ∗ (w) <
2, and this constant is sharp:
sup

k≥1, w∈Rk>0

LPstar (K1,k , w)
= 2,
SOCPstar (K1,k , w)

(16)

approached along odd k = 2m − 1 by m unit-weight edges and m − 1 edges of weight ε → 0+ ,
2m
which gives m+1
→ 2.
(b) (Exponential all-subset polymatroid star LP separation.) For every k ≥ 1 and w ∈ Rk≥0 \ {0},
LPall-sub (K1,k , w) = 12 (S1 + wmax ), and the exact universal worst-case ratio is
sup

k≥1, w∈Rk>0

√
LPall-sub (K1,k , w)
= 4 − 2 2 ≈ 1.171573,
SOCPstar (K1,k , w)

(17)

2
2
attained asymptotically as k → ∞ by the single-heavy-edge family w = 1, k−1
, . . . , k−1
.


Theorem 1.4 (Global Star-SOCP Duality and Exact Graph Families). Let G = (V, E, w) be any
finite graph with nonnegative edge weights we ≥ 0.
4


(a) (Soundness, linear conic size, and optimal Anderson star-splitting duality.) The relaxation
SOCPstar (G, w) is formulated with |V | + 5|E| scalar variables and 2|E| three-dimensional
rotated second-order cones, obeys the hierarchy
OPTQMC (G, w) ≤ SOCPstar (G, w) ≤ LPall-sub (G, w) ≤ LPstar (G, w),

(18)

and admits the exact conic dual representation as the optimal vertex-centered Anderson
weighted-star edge splitting:
SOCPstar (G, w) =

min
δ(v)

w(v) ∈R≥0
(u)

X

(∀v∈V )


λ∗ w(v) .

(19)

v∈V

(v)

wuv +wuv ≥wuv (∀{u,v}∈E)

(b) (Exactness on three infinite families.) Exact equality OPTQMC (G, w) = SOCPstar (G, w) (0%
relaxation gap) holds for:
(i) every disjoint union of arbitrarily weighted stars K1,k (w);
(ii) every unweighted complete bipartite graph Ka,b (1 ≤ a ≤ b), where OPTQMC (Ka,b , 1) =
(in particular C4 = K2,2 has exact value 3);
SOCPstar (Ka,b , 1) = a(b+1)
2
(iii) every weighted balanced double star Dm,m (wA , wb , wB ) (m ≥ 1, two hubs u, v linked
by a bridge of weight wb > 0 with m leaves of weight wA > 0 at u and m leaves of
A
weight wB > 0 at v), where the optimal dual bridge split α∗ = wAw+w
matches an exact
B
wb
2-dimensional Stot = 0 singlet block and yields (β := wA +wB )
OPTQMC Dm,m (wA , wb , wB ) = (wA +wB )


m + 1 + 2β +

p

(m + 1)2 − 4β + 4β 2
. (20)
4

Specializing to m = 1 covers every arbitrarily weighted 4-vertex path P4 (w1 , w2 , w3 )
(w1 , w2 , w3 > 0), giving
OPTQMC P4 (w1 , w2 , w3 ) =


w1 + w2 + w3 +

q

(w1 + w3 )2 − w2 (w1 + w3 ) + w22
2

, (21)

which notably depends on (w1 , w3 ) only through
w1 + w3 . At unit weights (wA =
√
2
wb = wB = 1), OPTQMC (Dm,m , 1) = m+2+ 2m +2m ; in particular, on the unweighted
√
6-vertex tree D2,2 , OPTQMC = SOCPstar = 2 + 2, strictly beating both LPall-sub =
3.5 (LPall-sub /OPT ≈ 1.02513) and
√ LPstar = 4 (realizing the exact separation ratio
4√
LPstar /OPTQMC = 2+ 2 = 4 − 2 2 on an unweighted tree).
(c) (Star+Triangle dual strengthening and exact Majumdar–Ghosh closure.) Augmenting (19)
with edge-weight splittings onto graph√triangles T = {i, j, k} using the exact weighted-triangle
eigenvalue λ△ (a, b, c) = 12 (a + b + c + a2 + b2 + c2 − ab − bc − ca) yields a sound upper bound
SOCPstar+△ (G, w) that is analytically exact (0% gap) on every weighted triangle K3 (a, b, c), on
the unweighted complete graph K4 (OPTQMC (K4 , 1) = 3), on every even-N open Majumdar–
Ghosh chain (N = 2p ≥ 4, J1 = 1, J2 = 12 , where OPTQMC = SOCPstar+△ = 3N4−2 ), and on
every even-N periodic Majumdar–Ghosh ring (N = 2p ≥ 6, where OPTQMC = SOCPstar+△ =
3N
4 ).
Theorem 1.5 (Qudit Quantum Max d-Cut: Universal r-Fermion Ky Fan Lower Bound and Exact
Regimes). Let d ≥ 2 and let G = (V, E, w) be any finite graph with n = |V | ≥ 2 and we ≥ 0. Set
r := min(d − 1, n − 1), and for any linear operator A on Cn let dΓr (A) denote its r-th additive
V
compound (fermionic derivation lift) on r Cn , defined on wedge products by
dΓr (A)(v1 ∧ · · · ∧ vr ) :=

r
X
a=1

5

v1 ∧ · · · ∧ (Ava ) ∧ · · · ∧ vr .

(22)


(a) (Universal r-fermion Ky Fan Laplacian lower bound.) There is an explicit isometric embedding
V
ιr : r Cn ,→ (Cd )⊗n of antisymmetrized r-color Slater determinants intertwining the additive
(d)
compound dΓr ( 12 L(G, w)) with Hswap (G, w), proving
min(d−1, n−1)


(d)
(G, w)
λmax Hswap


X

≥


µa

a=1

1
L(G, w) .
2


(23)

(b) (Exact regimes.) Equality holds in (23) in all three of the following complete regimes:
(i) d = 2 on every weighted star K1,k (k ≥ 1, w ∈ Rk≥0 , Theorem 1.1(a));
(ii) d ≥ n − 1 on every finite weighted graph G = (V, E, w) with n = |V | ≥ 2 (in particular,
d ≥ k on every weighted star K1,k ), proved for d = n − 1 as a sign-twist Schur–Weyl
corollary of the Caputo–Liggett–Richthammer theorem [7] on Aldous’s spectral gap
conjecture, and trivially for d ≥ n;
via
(iii) unit-weight stars K1,k (w = 1k ) for every d ≥ 2 and every k ≥ 1, giving k+min(d−1,k)
2
the Jucys–Murphy content bound.
By Schur–Weyl duality, (Cd )⊗(k+1) decomposes into Specht modules S λ of Sk+1 with at most
V
d rows (ℓ(λ) ≤ d). Since Ck+1 = C1 ⊕ 1⊥ decomposes as an Sk+1 -module into d−1 Ck+1 ∼
=
Vd−1 ⊥
Vd−2 ⊥ ∼ (k+2−d,1d−1 )
d−2 )
(k+3−d,1
(1 ) ⊕ (1 ∧
(1 )) = S
, and the top d − 1 eigenvectors of
⊕S
Vd−1 ⊥
d−1
L(K1,k , w) lie in 1⊥ , the hook Specht module S (k+2−d,1 ) ∼
(1 ) attains the exact Ky Fan
=
Pd−1
1
eigenvalue a=1 µa ( 2 L(K1,k , w)). Extending Theorem 1.5(b) to weighted stars in the remaining
intermediate regime 3 ≤ d ≤ k − 1 is equivalent, via the sign twist ν = λ′ , to a higher-rank Aldous
spectral comparison conjecture on weighted stars:
Conjecture 1.6 (Weighted Star Hook-Dominance / Higher-Rank Aldous Conjecture). For every
k ≥ 4, every d ∈ {3, . . . , k − 1}, every w ∈ Rk≥0 , and every partition λ ⊢ (k + 1) with ℓ(λ) ≤ d
(equivalently, every transpose partition ν = λ′ with first row ν1 ≤ d),


λmax Hswap (K1,k , w)


⇐⇒
where LIP (K1,k , w) :=

λmin


≤

Sλ

1
LIP (K1,k , w) ν
2
S


≥

d−1
X
a=1
k
X
a=d


1
L(K1,k , w)
2


1
L(K1,k , w) ,
2

µa
µa


(24)

j=1 wj (I − τ0j ) is the interchange-process Laplacian.

Pk

Remark 1.7 (Scope, Relation to Prior Work, and Verification Boundaries). Three scope boundaries
are stated explicitly. First, Theorem 1.1(a) is a self-contained specialization of the Marshall–Lieb–
Mattis spin-ordering principle [16] to weighted stars, paired with the exact arrowhead secular
equation and closed-form sandwich in Theorem 1.1(b); likewise, Theorem 1.5(b)(ii) is a sign-twist
Schur–Weyl corollary of Caputo–Liggett–Richthammer [7]. Second, Huber–Thompson–Parekh–
Gharibian [11] introduced scalable SOCP relaxations for QMC using 3-qubit reduced density
matrices (triangles and paths of length 2) alongside linear star constraints, whereas our Theorem 1.2
characterizes the exact k-leaf nonlinear star marginal body M↓k for arbitrary degree k ≥ 1 in O(k)
rotated-SOC constraints; the two mechanisms are complementary (as demonstrated by SOCPstar+△
on K4 and Majumdar–Ghosh chains in Theorem 1.4(c) and Table 4). Third, Conjecture 1.6 for
3 ≤ d ≤ k − 1 is an open problem (numerically audited across all 27 non-one-dimensional Specht
modules of S5 , S6 , S7 over 240 extreme weight draws, with strictly positive margin ≥ 1.29 × 10−5
on all 10 conjectural non-hook irreps in Table 5), and all operator-norm, Perron–Frobenius, conicduality, Slater-embedding, and representation-theoretic proofs in Sections 2–6 are established
analytically in this manuscript; our companion standalone pure-Init Lean 4.36.0 module (lean/S
tarMonogamySocp/CoreAlgebra.lean) formally machine-checks 37 auxiliary universal integer and
6


cleared-denominator algebraic identities strictly within {propext, Quot.sound}, complemented
by an AST-audited zero-float SymPy certifier (where AST=(0,0,0) denotes zero floating-point
literals, zero float()/Float() calls, and zero .evalf()/.n() calls in the script abstract syntax
tree), 75-digit mpmath.iv interval certificates, exact diagonalization, and primal–dual SOCP/LP
checks (Appendix A).

2

Proof of Theorem 1.1: Exact Weighted Star Spectrum and
Algebraic Sandwich

Proof of Theorem 1.1. Part (a). Removing any zero-weight leaf leaves both HQMC (K1,k , w) (up
to tensoring with I) and the nonzero spectrum of L(K1,k , w) unchanged; hence we may assume
without loss of generality that wj > 0 for all j = 1, . . . , k.
P
−
−
⃗0 · S
⃗j
Write H(w) := HQMC (K1,k , w) = kj=1 wj P0j
on (C2 )⊗(k+1) . Because each P0j
= 14 I − S
P
k
a =
a
commutes with the global SU(2) spin generators Stot
i=0 Si (a ∈ {x, y, z}), H(w) preserves
z
both the total magnetization Stot (equivalently the number n↓ ∈ {0, . . . , k + 1} of down spins) and
2 .
the total spin Casimir Stot
In the 1-magnon subspace H1 := span{|0⟩, |1⟩, . . . , |k⟩} (n↓ = 1), where |0⟩ := | ↓0 ↑1 · · · ↑k ⟩ and
−
|j⟩ := | ↑0 · · · ↓j · · · ↑k ⟩ (j = 1, . . . , k), direct action of P0j
= |ψ − ⟩⟨ψ − |0j gives
1
−
P0j
|0⟩ = (|0⟩ − |j⟩),
2

1
−
|j⟩ = (|j⟩ − |0⟩),
P0j
2

−
|m⟩ = 0
P0j

(m ∈
/ {0, j}).

Hence the matrix of H(w)|H1 in the orthonormal basis {|0⟩, |1⟩, . . . , |k⟩} is identically 12 L(K1,k , w),
which immediately yields λmax (H(w)) ≥ λmax ( 12 L(K1,k , w)) = λ∗ (w).
To prove equality on the full space (C2 )⊗(k+1) , note first that on n↓ = 0 and n↓ = k+1, H(w) = 0.

Fix any n↓ ∈ {1, . . . , k} and consider the weight space Hn↓ of dimension k+1
n↓ . Conjugate H(w)
by the diagonal unitary Marshall-sign operator U := Z0 (acting as +1 on | ↑0 ⟩ and −1 on | ↓0 ⟩):
e
H(w)
:= Z0 H(w)Z0 =

k
X
wj
j=1

2

I − Z0 SWAP0j Z0 .


On any computational basis state |s⟩ ∈ Hn↓ , if s0 = sj then (I − Z0 SWAP0j Z0 )|s⟩ = 0; if s0 ̸= sj
then swapping sites 0 and j flips s0 , so Z0 SWAP0j Z0 |s⟩ = −|s(0j) ⟩, whence the off-diagonal matrix
entry between |s⟩ and |s(0j) ⟩ equals + 12 wj > 0. Since the star transpositions {(0, j)}kj=1 generate
e
the full symmetric group Sk+1 , the nonnegative matrix H(w)|
Hn↓ is irreducible. By the Perron–
Frobenius theorem [10], its largest eigenvalue in Hn↓ is simple and admits a unique (up to positive
scalar) strictly positive eigenvector |ψ̃w ⟩.
P
−
2 − S2 − S2
Compare H(w) with the uniform-weight star H(1) = kj=1 P0j
= k4 I − 21 (Stot
0
leaves ).
k
1
2
⊗(k+1)
On (C )
, Sleaves ≤ 2 and Stot ≥ |Sleaves − 2 |, so Sleaves (Sleaves + 1) − Stot (Stot + 1) is
k+1
uniquely maximized when Sleaves = k2 and Stot = k−1
2 (giving λmax (H(1)) = 2 ). Since every
k−1
z | = | k+1 − n | ≤ k−1 , the S
n↓ ∈ {1, . . . , k} satisfies |Stot
tot = 2 eigenspace intersects Hn↓
↓
2
2
nontrivially; consequently, the unique strictly positive Perron–Frobenius top eigenvector |ϕ̃1 ⟩ of
k−1
e
H(1)|
Hn↓ satisfies Z0 |ϕ̃1 ⟩ ∈ H(Stot =
2 ) (following the classic Lieb–Mattis argument [16]).
Because both |ψ̃w ⟩ and |ϕ̃1 ⟩ have strictly positive entries in the computational basis of Hn↓ , their
inner product is strictly positive:
⟨Z0 ϕ̃1 |Z0 ψ̃w ⟩ = ⟨ϕ̃1 |ψ̃w ⟩ > 0.
2 , its eigenspaces decompose orthogonally by total spin S ; the
Since H(w) commutes with Stot
tot
non-orthogonality forces the simple top eigenvector Z0 |ψ̃w ⟩ of H(w)|Hn↓ to lie in the Stot = k−1
2

sector. By SU(2) invariance, the spectrum of H(w) on the Stot = k−1
2 sector is identical in every
7


z weight space |S z | ≤ k−1 and is therefore already completely realized in H (S z = k−1 ). This
Stot
1
tot
tot
2
2
proves (5).
For the secular equation (6), write 2λIk+1 − L(K1,k , w) in block arrowhead form:

!

2λIk+1 − L(K1,k , w) =

2λ − S1
w⊤
.
w
diag(2λ − w1 , . . . , 2λ − wk )

(25)

For any λ > 21 wmax , the lower-right diagonal block is strictly positive definite, so taking its Schur
complement gives
det 2λIk+1 − L(K1,k , w) =


k
Y

(2λ − wj )

j=1


2λ − S1 −

k
X

wj2 
.
2λ − wj
j=1

(26)

Pk
P
wj2
wj
wj 
= 2λ kj=1 2λ−w
, the Schur complement vanj=1 2λ−wj =
j=1 wj 1 + 2λ−wj
j
Pk
wj
1
ishes at λ > 2 wmax if and only if f (λ) := j=1 2λ−wj = 1. On ( 12 wmax , ∞), f is continuous
P
and strictly decreasing (f ′ (λ) = −2 j wj /(2λ − wj )2 < 0) with limλ→(wmax /2)+ f (λ) = +∞ and
limλ→+∞ f (λ) = 0; hence (6) has a unique root λ∗ (w) ∈ ( 12 wmax , ∞), which must be the largest eigenvalue of 12 L(K1,k , w) by Cauchy interlacing (removing row/column 0 leaves diag(w1 /2, . . . , wk /2),
forcing µ1 ≥ 12 wmax ≥ µ2 ).
Part (b). Let λ := λ∗ (w) > 12 wmax (assuming without loss of generality all wj > 0). For the
upper bound in (7), since 0 < wj ≤ wmax < 2λ implies (2λ − wj )−1 ≤ (2λ − wmax )−1 , the second

Since S1 +

Pk

form of (6) gives

2λ − S1 =

k
X

wj2
S2
≤
=⇒ (2λ − S1 )(2λ − wmax ) ≤ S2 .
2λ − wj
2λ − wmax
j=1

Solving this convex quadratic inequality for 2λ > wmax yields the upper bound in (7).
For the lower bound, the function ϕ(t) := (2λ − t)−1 is strictly convex on [0, 2λ) (ϕ′′ (t) =
2(2λ − t)−3 > 0). Applying Jensen’s inequality with probability weights pj := wj2 /S2 (whose mean
P
is kj=1 pj wj = S3 /S2 = w̄ ≤ wmax < 2λ) yields
2λ − S1 = S2

k
X
j=1

pj ϕ(wj ) ≥ S2 ϕ(w̄) =

S2
=⇒ (2λ − S1 )(2λ − w̄) ≥ S2 ,
2λ − w̄

and solving for 2λ > w̄ gives the lower bound in (7).
When all m nonzero weights equal c > 0, w̄ = wmax = c, S1 = mc, and S2 = mc2 , so
(S1 − c)2 + 4S2 = c2 ((m − 1)2 + 4m) = c2 (m + 1)2 , collapsing both bounds to m+1
2 c. For
w = (M, 1, . . . , 1) as M → ∞, S1 = M + k − 1, S2 = M 2 +pk − 1, wmax = M , and w̄ = M − (k −
−1 + O(M −2 ); substituting into both sides of (7) gives
1)M p
(S1 − wmax )2 + 4S2 = 2M + O(M −1 )
k−1
−1
2
and (S1 − w̄) + 4S2 = 2M + O(M ), yielding M + 4 + O(M −1 ) on both sides. At k = 2, (6)
reduces to 4λ2 − 4(w1 + w2 )λ + 3w1 w2 = 0, whose larger root is 12 (w1 + w2 +

3

q

w12 − w1 w2 + w22 ).

Proof of Theorem 1.2: Exact Nonlinear Star Monogamy and
Rotated-SOCP Duality

Proof of Theorem 1.2. (i) ⇐⇒ (ii). The set Mk ⊂ [0, 1]k is compact and convex (being the
continuous linear image of the compact convex set D((C2 )⊗(k+1) )), so Ck := Mk − Rk≥0 is closed
and convex, and M↓k = Ck ∩ Rk≥0 . For any x ∈ Rk≥0 , we have x ∈ M↓k ⇐⇒ x ∈ Ck . By the
Hahn–Banach separating hyperplane theorem [6], x ∈ Ck if and only if ⟨w, x⟩ ≤ supz∈Ck ⟨w, z⟩ for
every w ∈ Rk . Whenever w ∈
/ Rk≥0 , the recession cone −Rk≥0 of Ck makes supz∈Ck ⟨w, z⟩ = +∞, so
8


the inequality holds vacuously; hence it suffices to test w ∈ Rk≥0 . For w ∈ Rk≥0 , supz∈Ck ⟨w, z⟩ =
maxy∈Mk ⟨w, y⟩ = λmax (HQMC (K1,k , w)) = λ∗ (w) by Theorem 1.1(a).
(ii) ⇐⇒ (iv). Fix any w ∈ Rk≥0 . By the arrowhead Schur complement (25), 2λIk+1 −
L(K1,k , w) ⪰ 0 if and only if there exist slack variables s1 , . . . , sk ≥ 0 such that
∗

λ (w) =

min

λ, s1 ,...,sk ≥0

s.t. 2λ −

λ

k
X

wj −

j=1

k
X

sj ≥ 0,

j=1

sj
wj

wj
2λ − wj

!

⪰ 0 (j = 1, . . . , k). (27)

This conic program is strictly feasible (Slater’s condition holds at λ = k + S1 + 1 and sj = wj + 1 for
P
j = 1, . . . , k, where 2λ − S1 − kj=1 sj = k + 2 > 0, 2λ − wj > wj + 2 > 0, and sj (2λ − wj ) − wj2 >
P
P
(wj + 1)(wj + 2) − wj2 = 3wj + 2 > 0). Associating a dual scalar µ ≥ 0 to 2λ − wj − sj ≥ 0
and dual 2 × 2 PSD matrices Zj =
the Lagrangian is


aj −bj 
⪰ 0 (aj , cj ≥ 0, b2j ≤ aj cj ) to the k block constraints,
−bj cj

L(λ, s; µ, Z) = λ − µ 2λ −

k
X

wj −

j=1


= λ 1 − 2µ − 2

k
X

k
X


sj −

j=1


cj +

j=1

k
X

aj sj − 2bj wj + cj (2λ − wj )


j=1

k
X

sj (µ − aj ) +

j=1

k
X

wj (µ + cj + 2bj ).

j=1

By strong conic duality [6], finiteness of inf λ,s≥0 L requires 1 − 2µ − 2 j cj ≥ 0 (i.e. µ + j cj ≤ 12 )
and aj ≤ µ for all j. Since increasing aj to µ and taking bj ≥ 0 only relaxes b2j ≤ aj cj while
increasing µ + cj + 2bj , we obtain the exact dual identity
P

λ∗ (w) = max

k
nX

wj (µ + cj + 2bj ) : µ, cj , bj ≥ 0, µ +

j=1

k
X

o
1
cj ≤ , b2j ≤ µcj .
2
j=1

P

(28)

Let Kk ⊂ Rk≥0 denote the compact convex set of vectors x ∈ Rk≥0 satisfying (9). Then (28) states
precisely that maxx∈Kk ⟨w, x⟩ = λ∗ (w) for every w ∈ Rk≥0 . Since both Kk and M↓k are compact,
convex, and downward-closed in Rk≥0 with identical support function on Rk≥0 , we conclude Kk = M↓k ,
proving (ii) ⇐⇒ (iv).
√
√
(iv) ⇐⇒ (iii). Given (µ, c, b) satisfying (9), set t := µ ≥ 0 and rj := cj ≥ 0. Then
√
bj ≤ µcj = trj , so
xj ≤ µ + cj + 2bj ≤ (t + rj )2 =⇒

√

√
xj ≤ t + rj =⇒ rj ≥ ( xj − t)+ .

P
P
P
√
Squaring and summing yields t2 + kj=1 ( xj − t)2+ ≤ t2 + kj=1 rj2 = µ + kj=1 cj ≤ 21 , hence
P
√
√
Φstar (x) ≤ 12 . Conversely, if t ≥ 0 achieves t2 + kj=1 ( xj −t)2+ ≤ 21 , setting µ := t2 , cj := ( xj −t)2+ ,
P
√
√
and bj := t( xj − t)+ satisfies µ + cj ≤ 12 , b2j = µcj , and µ + cj + 2bj = (t + ( xj − t)+ )2 =
√
max( xj , t)2 ≥ xj , proving (9).
P
√
Part (a). Write yj := xj sorted y1 ≥ · · · ≥ yk ≥ 0 and h(t) := t2 + kj=1 (yj − t)2+ for t ≥ 0.
P
Clearly h is C 1 and strictly convex (h′ (t) = 2t − 2 kj=1 (yj − t)+ is continuous and strictly increasing
P
with h′ (0) = −2 yj ≤ 0 and limt→∞ h′ (t) = +∞). If x = 0, t∗ = 0 and Φstar (0) = 0. If x ̸= 0,
then h′ (0) < 0, so h has a unique global minimizer t∗ > 0 satisfying

t∗ =

(yj − t∗ ).

X
j: yj >t∗

m
1
∗
Let m := |{j : yj > t∗ }| ∈ {1, . . . , k}. Then t∗ = m+1
j=1 yj , with ym > t ≥ ym+1 (setting
P
r
1
yk+1 := 0). For each r ∈ {1, . . . , k}, set Ar := r+1
j=1 yj and observe the identity Ar+1 − Ar =
yr+1 −Ar
r+2 . Whenever yr ≤ Ar for some r, monotonicity yr+1 ≤ yr ≤ Ar gives Ar+1 ≤ Ar and
(r + 2)Ar+1 = (r + 1)Ar + yr+1 ≥ (r + 2)yr+1 , i.e. yr+1 ≤ Ar+1 . By upward induction, the set

P

9


{r : yr ≤ Ar } is an upper interval: it contains all r > m (since ym+1 ≤ Am =⇒ ym+1 ≤ Am+1 ) and
cannot contain any r ≤ m (otherwise upward induction would force ym ≤ Am = t∗ , contradicting
ym > t∗ ). Hence yr > Ar holds precisely for 1 ≤ r ≤ m, so m = max{r : yr > Ar } uniquely
identifies the active prefix, and evaluating h(t∗ ) gives
∗ 2

Φstar (x) = (t ) +

m
X

∗ 2

(yj − t ) =

j=1

m
X

yj2 − 2t∗

j=1

m
X

m
1 X
√ 2
yj + (m + 1)(t ) =
xj −
xj ,
m + 1 j=1
j=1
j=1
∗ 2

m
X

proving (10). At k = 2 (y1 ≥ y2 ≥ 0), m = 2 ⇐⇒ y2 > 13 (y1 + y2 ) ⇐⇒ y2 > 12 y1 ⇐⇒ x2 > 14 x1 ,
√
√
√
where Φstar (x) = x1 +x2 − 31 (x1 +x2 +2 x1 x2 ) = 23 (x1 +x2 − x1 x2 ) ≤ 12 ⇐⇒ x1 +x2 − x1 x2 ≤ 34 ;
for x2 ≤ 41 x1 , m = 1 and Φstar (x) = x1 − 21 x1 = 12 x1 ≤ 12 ⇐⇒ x1 ≤ 1.
√
1 Pk
Part (b). If Φstar (x) = 12 with active set {1, . . . , k}, then t∗ = k+1
j=1 xj > 0 satisfies
√
P
P
x
√
uj := t∗ j − 1 > 0 for all j, with kj=1 uj = t1∗ kj=1 xj − k = (k + 1) − k = 1. Moreover,
k


X
1
1
u2j =⇒ (t∗ )2 =
= Φstar (x) = (t∗ )2 1 +
,
Pk
2
2 1 + m=1 u2m
j=1

whence xj = (t∗ )2 (1 + uj )2 =

(1+uj )2

Pk

2(1+

u2 )
m=1 m

−
, proving (11). Direct evaluation of P0j
= 12 (|0⟩ −
(1−(−u ))2

−
|j⟩)(⟨0| − ⟨j|) on |ψ(u)⟩ in (12) gives ⟨ψ(u)|P0j
|ψ(u)⟩ = 12 1+P ju2 = xj (u).
m

4

m

Proof of Theorem 1.3: Exact Worst-Case Separation Constants

Proof of Theorem 1.3. Fix k ≥ 1 and sort w1 ≥ w2 ≥ · · · ≥ wk > 0.
P
Pk
Part (a). For any x ∈ [0, 1]k satisfying kj=1 xj ≤ k+1
j=1 wj xj is attained
2 , the maximum of
1
greedily by setting xj = 1 for 1 ≤ j ≤ ⌊(k + 1)/2⌋, x(k+2)/2 = 2 if k is even, and xj = 0 otherwise.
Letting r := ⌊(k + 1)/2⌋, we compare LPstar (K1,k , w) against the trivial lower bound λ∗ (w) > 12 S1
(indeed, from (6), 2λ∗ (w) = S1 +
LPstar (K1,k , w) ≤

wj2
∗
j=1 2λ∗ (w)−wj > S1 , and for k = 1, λ (w1 ) = w1 = LPstar ):

Pk

k
X

wj = S1 < 2λ∗ (w) =⇒

j=1

LPstar (K1,k , w)
< 2.
λ∗ (w)

To prove sharpness, take odd k = 2m − 1 (m ≥ 1) with w1 = · · · = wm = 1 and wm+1 = · · · =
w2m−1 = ε > 0. Since k+1
2 = m, the greedy LP solution puts x1 = · · · = xm = 1 and xm+1 = · · · =
x2m−1 = 0, giving LPstar = m. By continuity of the largest eigenvalue of 12 L(K1,2m−1 , w) as ε → 0+ ,
2m m→∞
∗
limε→0+ λ∗ (w) = λ∗ (1m ) = m+1
−−−→ 2, proving (16).
2 . Hence limε→0+ LPstar /λ (w) = m+1 −
P
1
Part (b). First we prove LPall-sub (K1,k , w) = 2 (S1 + w1 ) = w1 + 12 kj=2 wj . For primal
feasibility, the vector x̂ = (1, 12 , . . . , 12 ) satisfies j∈S x̂j ≤ 1 + |S|−1
= |S|+1
for every nonempty
2
2
P
k
1
S ⊆ {1, . . . , k}, achieving objective w1 + 2 j=2 wj . For the matching upper bound, write by Abel
summation (setting wk+1 := 0)
P

k
X
j=1

wj x j =

k
X

(wr − wr+1 )

r=1

r
X

xj .

j=1

Since wr − wr+1 ≥ 0 and the prefix constraint S = {1, . . . , r} enforces
k
X

k
X

Pr

j=1 xj ≤

k
r+1
1X
S 1 + w1
wj x j ≤
(wr − wr+1 )
= w1 +
wr =
.
2
2 r=2
2
r=1
j=1

10

r+1
2 ,


√
S1 +w1
Next, we prove the global upper bound 2λ
2 for every w1 ≥ · · · ≥ wk > 0. Keeping
∗ (w) ≤ 4 − 2
only the single j = 1 term in the secular equation (6) yields
2λ∗ (w) − S1 =

k
X

wj2
w12
≥
=⇒ (2λ∗ (w) − S1 )(2λ∗ (w) − w1 ) ≥ w12 .
∗ (w) − w
∗ (w) − w
2λ
2λ
j
1
j=1

Solving this quadratic for 2λ∗ (w) > w1 gives the clean lower bound
∗

λ (w) ≥
Setting t := (S1 − w1 )/w1 =

S1 + w1 +

q

(S1 − w1 )2 + 4w12
4

(29)

.

w1
1
j=2 (wj /w1 ) ≥ 0, dividing 2 (S1 + w1 ) = 2 (2 + t) by (29) yields

Pk

LPall-sub (K1,k , w)
2
2(2 + t)
√
√
=
.
≤
2
∗
λ (w)
2 + t + t2 + 4
1 + t +4
t+2

Because 2(t2 + 4) − (t + 2)2 = (t − 2)2 ≥ 0 for all t ≥ 0, we have
at t = 2), whence

√

t2 +4
√1
t+2 ≥ 2 (with equality uniquely

√
√
LPall-sub (K1,k , w)
2
√ = 2(2 − 2) = 4 − 2 2.
≤
∗
λ (w)
1 + 1/ 2
2
Finally, to prove asymptotic sharpness, take k ≥ 3 and w = (1, α, . . . , α) with α := k−1
∈ (0, 1],
3+1
so wmax = 1, S1 = 3, and LPall-sub (K1,k , w) = 2 = 2. The secular equation (6) reduces to the
quadratic
2
1
+
= 1 ⇐⇒ 4λ2 − 2(4 + α)λ + 2(1 + α) = 0,
2λ − 1 2λ − α
√
√
√
 k→∞
whose larger root is λ∗ (w) = 41 4 + α + 8 + α2 −−−→ 4+24 2 = 1 + 22 . Therefore

√
LPall-sub (K1,k , w)
2
√
=
=
4
−
2
2,
k→∞
λ∗ (w)
1 + 2/2
lim

establishing (17).

5

Proof of Theorem 1.4: Global Star-SOCP Duality and Exact
Graph Families

Proof of Theorem 1.4. Part (a). By Theorem 1.2, the local constraint xδ(v) ∈ M↓deg(v) at vertex
v introduces 1 + 2 deg(v) auxiliary variables (µv , {cv,e , bv,e }e∈δ(v) ) and deg(v) three-dimensional
P
rotated second-order cones b2v,e ≤ µv cv,e . Summing over v ∈ V using v deg(v) = 2|E| gives
|E| + |V | + 4|E| = |V | + 5|E| scalar variables and 2|E| rotated second-order cones.
For the hierarchy (18), any quantum state ρ ∈ D((C2 )⊗|V | ) induces xe := Tr(ρPe− ) ∈ [0, 1] whose
star marginals satisfy xδ(v) ∈ Mdeg(v) ⊆ M↓deg(v) for every v ∈ V , giving OPTQMC ≤ SOCPstar .
For any xδ(v) ∈ M↓deg(v) and any nonempty S ⊆ δ(v), applying Theorem 1.2(ii) with we = 1e∈S
gives e∈S xe ≤ λ∗ (1|S| ) = |S|+1
2 , proving SOCPstar ≤ LPall-sub ≤ LPstar .
To prove the Anderson star-splitting duality (19), note that SOCPstar (G, w) maximizes
P
↓
E
(v) ∈ M↓
e∈E we xe over x ∈ R≥0 subject to xδ(v) ∈ Mdeg(v) for all v ∈ V . Introduce copies y
deg(v)
P

(u)

(v)

at each vertex v linked by the linear inequalities xe ≤ ye and xe ≤ ye for each edge e = {u, v} ∈ E
(which is equivalent because M↓deg(v) is downward-closed and we ≥ 0). Assuming without loss of
(v)

1
generality E ̸= ∅ so ∆ := maxv deg(v) ≥ 1, Slater’s condition holds strictly at xe = 8∆
, ye

11

1
= 4∆


1
1
(certified in (9) by strictly positive µv = 18 , cv,e = 4∆
, bv,e = 16∆
, giving µv +
(v)

1
1
b2v,e = 256∆
2 < 32∆ = µv cv,e , and ye

< µv + cv,e + 2bv,e ).
(u)
(v)
(u)
(v)
wuv , wuv ≥ 0 to xuv ≤ yuv and xuv ≤ yuv , the Lagrangian is
X

(u)
(v)
xuv wuv − wuv
− wuv
+


P

3
1
e∈δ(v) cv,e ≤ 8 < 2 ,

Associating Lagrange multipliers

X X

we(v) ye(v) .

v∈V e∈δ(v)

{u,v}∈E

Maximizing over xuv ≥ 0 enforces wuv + wuv ≥ wuv , and maximizing over y (v) ∈ M↓deg(v) yields
(u)

(v)

∗
(v)
v∈V λ (w ) by Theorem 1.2(ii). Strong conic duality yields (19).

P

Part (b). (i) On a disjoint union of weighted stars, both OPTQMC and SOCPstar decompose
additively across components, and Theorem 1.1(a) gives exact equality on each star.
(ii) Let G = Ka,b with bipartition V = A ⊔ B, |A| = a ≤ b = |B|, and unit weights. In the
(u)
(v)
dual (19), assign full weight wuv = 1, wuv = 0 to the hubs u ∈ A for every edge {u, v} ∈ A×B. Each
a(b+1)
b+1
u ∈ A sees a unit-weight b-star of eigenvalue λ∗ (1b ) = b+1
2 , so SOCPstar (Ka,b , 1) ≤ a · 2 =
2 .
a
Conversely, coupling all spins in A symmetrically to SA = 2 , all spins in B symmetrically to
SB = 2b , and coupling (SA , SB ) to minimum total spin Stot = b−a
2 yields an exact eigenstate of
ab
⃗
⃗
HQMC (Ka,b , 1) = 4 I − SA · SB with eigenvalue
ab 1  b − a b − a + 2 a a + 2 b b + 2  a(b + 1)
−
−
−
,
=
4
2
2
2
2 2
2 2
2
proving OPTQMC (Ka,b , 1) = SOCPstar (Ka,b , 1) = a(b+1)
2 .
(iii) Consider the weighted balanced double star Dm,m (wA , wb , wB ) (m ≥ 1, wA , wb , wB > 0),
with hub u adjacent to leaf set A (|A| = m, weight wA ), hub v adjacent to leaf set B (|B| = m,
weight wB ), and bridge {u, v} of weight wb . (Setting m = 1 recovers the arbitrarily weighted
4-vertex path P4 (w1 , w2 , w3 ) with wA = w1 , wb = w2 , wB = w3 ; note that on the Stot = 0 singlet
P
P
−
−
block below, i∈A Pui
and j∈B Pvj
act identically, explaining why OPTQMC (P4 (w1 , w2 , w3 ))
depends on (w1 , w3 ) only through w1 + w3 .)
For the upper bound, set W := wA + wB , β := wb /W , and choose the dual bridge split
∗
α := wA /W ∈ (0, 1) in (19), assigning full leaf weights to their respective hubs. Then hub u sees
a star with weights (wA , . . . , wA , α∗ wb ) = wA · (1, . . . , 1, β) and hub v sees wB · (1, . . . , 1, β). By
positive homogeneity of λ∗ ,
SOCPstar Dm,m (wA , wb , wB ) ≤ (wA + wB ) λ∗ 1, . . . , 1, β .


| {z }
m

β
m
The secular equation 2λ−1
+ 2λ−β
= 1 expands to 4λ2 − 2(m + 1 + 2β)λ + (m + 2)β = 0, whose
larger root is
p

m + 1 + 2β + (m + 1)2 − 4β + 4β 2
∗
λ 1, . . . , 1, β =
,
4
establishing the upper bound in (20).
For the matching lower bound, restrict HQMC (Dm,m ) to the Stot = 0 singlet subspace inside the
SU(2)-invariant sector where the m leaves in A carry maximal spin SA = m
2 and the m leaves in B
m
m−1 m+1
carry maximal spin SB = 2 . Coupling (SA , Su ) yields total spin J1 ∈ { 2 , 2 } and coupling
m+1
(SB , Sv ) yields J2 ∈ { m−1
2 , 2 }; forming Stot = 0 requires J1 = J2 , so this invariant subspace V0
is exactly 2-dimensional, spanned by two orthonormal states:

P
−
−
m+1
m+1
i∈A Pui = 2 and
j∈B Pvj = 2 ;

• |e− ⟩ (J1 = J2 = m−1
2 coupled to Stot = 0), on which

P

• |e+ ⟩ (J1 = J2 = m+1
2 coupled to Stot = 0), on which

P

P
−
−
i∈A Pui = 0 and
j∈B Pvj = 0.

− restricted to V is a rank-1 projector |s ⟩⟨s |, where |s ⟩ :=
Moreover, the bridge projector Puv
0
uv
uv
uv
−
|ψ ⟩uv ⊗ |SAB = 0⟩ pairs (u, v) into a singlet and couples SA = SB = m
into
a
singlet.
Because
2

12


the reduced state of qubit u in |suv ⟩ is maximally mixed (ρu = 12 I), every leaf i ∈ A satisfies
P
−
−
⟨suv |Pui
|suv ⟩ = 14 , hence ⟨suv | i∈A Pui
|suv ⟩ = m
4 . Expanding |suv ⟩ = γ− |e− ⟩ + γ+ |e+ ⟩ with
2
2
|γ− | + |γ+ | = 1 (choosing phases so γ− , γ+ ≥ 0) gives
E
X
m D
m
−
2
2
2 m+1
·
Pui
suv = γ−
= suv
+ γ+
· 0 =⇒ γ−
=
,
4
2
2(m
+
1)
i∈A

2
γ+
=

m+2
.
2(m + 1)

Thus HQMC (Dm,m )|V0 has the exact 2 × 2 matrix
√



m+1
m
 2 W + 2(m+1) wb

M =

√

m(m+2)
2(m+1) wb



m(m+2)
2(m+1) wb 
m+2
2(m+1) wb

.

m+2
Its trace and determinant are Tr(M ) = m+1
2 W +wb and det(M ) = 4 W wb , so its larger eigenvalue
is

λmax (M ) =

m+1
2 W + wb +

=W

q

m + 1 + 2β +

2
m+1
− (m + 2)W wb
2 W + wb

p


2
(m + 1)2 − 4β + 4β 2
,
4

matching the dual Star-SOCP upper bound identically and proving
(20) (and (21) at m = 1).
√
1
m+2+ m2 +2m
At unit weights (W = 2, wb = 1, β = 2 ), (20) simplifies to
. On D2,2 (m = 2),
2
√
OPTQMC = SOCPstar = 2 + 2, while LPstar = 4 (assigning x = 1 to all 4 leaves and x = 0 to the
bridge) and LPall-sub = 3.5 (each hub’s 2-leaf subset is capped at 32 , leaving 21 for the bridge).
Part (c). On any weighted triangle K3 (a, b, c) (n = 3), the three-qubit Hilbert space decomposes
into Stot = 32 (where HQMC = 0) and two copies of Stot = 12 (where HQMC acts identically as the
2 × 2 restriction of 12 L(K3 , (a, b, c)) orthogonal to 1). Since Tr( 12 L) = a + b + c and the product
of the two nonzero eigenvalues of 12 L is 34 (ab + bc + ca), the maximum eigenvalue is λ△ (a, b, c) =
√
P
(u)
(v)
(T )
1
2
2
2
For any splitting we = we + we + T ∋e we , Weyl’s
2 (a + b + c + a + b + c − ab − bc − ca).
P
P
inequality guarantees OPTQMC (G, w) ≤ v λ∗ (w(v) ) + T λ△ (w(T ) ). On K3 (a, b, c), placing full
weight on the single triangle is exact; on K4 (1), splitting each of the 6 edges as 12 + 12 across the
two triangles containing it yields 4 · λ△ ( 12 , 12 , 12 ) = 4 · 43 = 3 = OPTQMC (K4 , 1) (attained by the
product of two disjoint singlets |ψ − ⟩12 |ψ − ⟩34 ).
For the open even-N Majumdar–Ghosh chain (N = 2p ≥ 4, nearest-neighbor edges (i, i + 1) of
weight 1 for 0 ≤ i ≤ N − 2, next-nearest-neighbor edges (i, i + 2) of weight 12 for 0 ≤ i ≤ N − 3),
decompose the Hamiltonian into the N − 2 consecutive triangles Ti = {i, i + 1, i + 2} (0 ≤ i ≤ N − 3):
assign each next-nearest-neighbor edge weight 12 to its unique triangle Ti , split each interior nearestneighbor edge (1 ≤ i ≤ N − 3) equally as 12 + 12 across Ti−1 and Ti , and assign full weight 1 to the
two boundary edges (0, 1) in T0 q
and (N − 2, N − 1) in TN −3 . Then T0 and TN −3 carry weights

(1, 12 , 12 ) with λ△ (1, 12 , 21 ) = 12 (2 + 14 ) = 54 , while the N − 4 interior triangles carry weights ( 12 , 12 , 12 )
with λ△ ( 12 , 12 , 12 ) = 43 , yielding the dual upper bound
SOCPstar+△ ≤ 2 ·

5
3
3N − 2
+ (N − 4) · =
.
4
4
4

−
Conversely, the dimer-product Majumdar–Ghosh state [17] |ΨMG ⟩ := p−1
r=0 |ψ ⟩2r, 2r+1 achieves
−
1
−
⟨P2r,2r+1 ⟩ = 1 on all p dimer edges and ⟨Pe ⟩ = 4 on all remaining edges (since qubits in distinct
pure singlets have two-qubit reduced state 14 I): p − 1 non-dimer nearest-neighbor edges of weight 1
p−1
and 2p − 2 next-nearest-neighbor edges of weight 12 , giving ⟨ΨMG |HQMC |ΨMG ⟩ = p + p−1
4 + 4 =
3p−1
= 3N4−2 . On the periodic even-N Majumdar–Ghosh ring (N = 2p ≥ 6, indices modulo N ),
2
splitting every nearest-neighbor edge as 12 + 12 across its two triangles gives N uniform triangles
p
p
3p
3N
( 12 , 12 , 21 ) of total dual value N · 34 = 3N
4 , matched identically by |ΨMG ⟩ (p + 4 + 4 = 2 = 4 ).

N

13


6

Proof of Theorem 1.5: Qudit r-Fermion Embedding and Exact
Regimes

Proof of Theorem 1.5. Part (a). Fix an orthonormal basis {|0⟩, |1⟩, . . . , |d − 1⟩} of Cd and set
r := min(d − 1, n − 1). For each r-element subset S = {i1 < i2 < · · · < ir } ⊆ {1, . . . , n}, define the
normalized r-color Slater determinant state in (Cd )⊗n by
r
O

1 X
sgn(σ)
|eS ⟩ := √
|σ(a)⟩ia ⊗ |0⟩⊗(V \S) .
r! σ∈Sr
a=1

(30)

Since distinct subsets S ̸= S ′ have disjoint computational-basis supports
(differing in which
n
sites carry color 0), {|eS ⟩ : |S| = r} is an orthonormal set spanning a r -dimensional subspace
V
Fr ⊂ (Cd )⊗n . Define the linear isometry ιr : r Cn → Fr by ιr (ei1 ∧ · · · ∧ eir ) := |eS ⟩.
anti := 1 (I − SWAP )
Fix any single edge e = {u, v} (u < v) and compare the action of Puv
uv
2
on |eS ⟩ with the additive compound derivation dΓr (Pe ) of the rank-1 edge Laplacian Pe :=
1
⊤
2 (eu − ev )(eu − ev ) on eS = ei1 ∧ · · · ∧ eir :
• Case 1 (u, v ∈
/ S): Both sites u, v carry color |0⟩ in every term of (30), so SWAPuv |eS ⟩ = |eS ⟩
anti
and Puv |eS ⟩ = 0 = dΓr (Pe )eS .
• Case 2 (u, v ∈ S): Swapping sites u and v exchanges two distinct nonzero colors in every term
of (30), which composes σ ∈ Sr with a transposition and flips sgn(σ). Thus SWAPuv |eS ⟩ = −|eS ⟩
anti |e ⟩ = |e ⟩. On Vr Cn , P e = 1 (e − e ) and P e = 1 (e − e ) while P e = 0 for
and Puv
e u
v
e v
u
e m
S
S
2 u
2 v
m∈
/ {u, v}, so
1
1
(Pe eu ) ∧ ev + eu ∧ (Pe ev ) = eu ∧ ev + eu ∧ ev = eu ∧ ev ,
2
2
anti
giving dΓr (Pe )eS = eS = ι−1
r Puv ιr eS .

• Case 3 (u ∈ S, v ∈
/ S, and symmetrically v ∈ S, u ∈
/ S): Let S ′ := (S \ {u}) ∪ {v}, sorted in
increasing order. Moving u to position v across the q := |{x ∈ S : u < x < v}| intervening
elements of S shifts its slot index by a (q + 1)-cycle (a product of q adjacent transpositions)
of sign (−1)q . In (30), SWAPuv moves the color at site u to site v (placing |0⟩ at u) while
leaving the relative order of all other colors unchanged; re-indexing the sum over σ ∈ Sr by the
corresponding (q + 1)-cycle multiplies sgn(σ) by (−1)q , giving SWAPuv |eS ⟩ = (−1)q |eS ′ ⟩ and
hence

1
anti
Puv
|eS ⟩ = |eS ⟩ − (−1)q |eS ′ ⟩ .
2
Vr n
1
On
C , replacing eu by Pe eu = 2 (eu − ev ) and moving ev past q factors to its sorted position
yields dΓr (Pe )eS = 12 (eS − (−1)q eS ′ ), matching identically.
(d)

Because A 7→ dΓr (A) is linear, summing over e ∈ E yields ι∗r Hswap (G, w)ιr = dΓr ( 12 L(G, w)) on
Vr n
C . If {u1 , . . . , un } is an orthonormal eigenbasis of 12 L(G, w) with eigenvalues µ1 ≥ · · · ≥ µn ,
then {ua1 ∧ · · · ∧ uar : 1 ≤ a1 < · · · < ar ≤ n} is an orthonormal eigenbasis of dΓr ( 12 L(G, w)) with
P
P
exact eigenvalues rs=1 µas (cf. [5]); hence its largest eigenvalue on Fr equals ra=1 µa ( 12 L(G, w)),
proving (23).
(d)
Part (b). By part (a), it suffices to prove the matching upper bound λmax (Hswap (G, w)) ≤
Pmin(d−1,n−1)
µa ( 12 L(G, w)) in each of the three regimes. By Schur–Weyl duality [20], the action of
a=1
the symmetric group Sn on (Cd )⊗n decomposes into irreducible Specht modules S λ (λ ⊢ n) with at
most d rows (ℓ(λ) ≤ d), so


(d)
λmax Hswap
(G, w)

where LIP (G, w) :=

P


= max λmax
λ⊢n
ℓ(λ)≤d


1
LIP (G, w) λ ,
2
S


e∈E we (I − τe ) is the interchange-process Laplacian on G.

14


(i) For d = 2 on G = K1,k , equality holds for all k ≥ 1 and all w ∈ Rk≥0 by Theorem 1.1(a).
(ii) Let G = (V, E, w) be any finite weighted graph with n = |V | ≥ 2 and write S1 :=
P
P
1
we = Tr( 12 L(G, w)) = n−1
n, min(d − 1, n − 1) = n − 1
e∈E
a=1 µa ( 2 L(G, w)). For d ≥ P
Pn−1
and a=1 µa ( 12 L(G, w)) = S1 , which trivially upper bounds e∈E we Peanti ⪯ S1 I.
For d = n − 1 (n ≥ 3), the condition ℓ(λ) ≤ n − 1 excludes only the 1-dimensional sign
′
representation λ = (1n ). Tensoring S λ with the sign representation maps S λ 7→ S λ (where
ν := λ′ ̸= (n) is a nontrivial irrep of Sn ) and maps every transposition τe 7→ −τe , yielding
the exact spectral identity
X
X
I + τe
1
1
I − τe
∼
we
= S1 I − LIP (G, w) ν .
LIP (G, w) λ =
we
=
λ
ν
2
2 S
2 S
2
S
S
e∈E
e∈E

By the Caputo–Liggett–Richthammer theorem [7] (resolving Aldous’s spectral gap conjecture
for every connected weighted graph; see also [8]), every nontrivial irrep ν ̸= (n) satisfies


λmin

1
LIP (G, w) ν
2
S


≥ λmin

1
LIP (G, w) (n−1,1)
2
S


= µn−1


1
L(G, w) .
2


(If G is disconnected after removing zero-weight edges, then µn−1 ( 12 L(G, w)) = 0 and the
Pn−1
bound S1 − 0 = S1 holds trivially.) Subtracting from S1 = a=1
µa ( 12 L(G, w)) yields


λmax

1
LIP (G, w) λ
2
S


≤ S1 − µn−1

n−2
X
1
1
µa L(G, w) ,
L(G, w) =
2
2
a=1


proving equality in (23) for d = n − 1 on every weighted graph G.
(iii) For unit-weight stars G = K1,k (n = k + 1, w = 1k ), kj=1 τ0j is the Jucys–Murphy element
Jk+1 of Sk+1 (placing the center at index k + 1). By Young’s branching rule [20], restricting
L
−
−
S λ to the leaf subgroup Sk decomposes S λ |Sk = λ− ⋖λ S λ , and on each summand S λ
corresponding to removing a corner box □ = (i, j) ∈ λ/λ− (row i, column j), Jk+1 acts as the
scalar content c(□) = j − i. Because ℓ(λ) ≤ d and |λ| = k + 1, every box (i, j) ∈ λ satisfies
i ≤ min(d, k + 1) and j ≥ 1, so c(□) ≥ 1 − min(d, k + 1) = − min(d − 1, k). Hence
P

k − c(□)
1
k + min(d − 1, k)
LIP (K1,k , 1k ) λ− =
I⪯
I.
2
2
2
S
1
Since the eigenvalues of 12 L(K1,k , 1k ) are k+1
2 (multiplicity 1), 2 (multiplicity k − 1), and 0
1
k+r
(multiplicity 1), the sum of the top r = min(d − 1, k) eigenvalues equals k+1
2 + (r − 1) 2 = 2 ,
completing the proof.

7

Certified Tables, Spin-Cluster Benchmarks, and Specht-Module
Audit

All analytical constants in Tables 1–3 are certified to 75-digit rigor via mpmath.iv interval arithmetic
(src/hp_certify.py), complementing the zero-float SymPy audit (src/verify_zero_float.py,
AST=(0,0,0)). All spin-cluster benchmarks in Tables 4–5 are fully specified below and reproducible
from the manuscript alone as well as from data/certificates.json.
Microscopic model specifications for Table 4. Every benchmark in Table 4 evaluates
P
− on n qubits (0-indexed) via exact diagonalization (ED), dual
HQMC (G, w) = {u,v}∈E wuv Puv
Star-SOCP (19) (with independently verified primal rotated-SOCP (9) matching to < 10−5 on
every row), dual Star+Triangle-SOCP (Theorem 1.4(c)), LPall-sub , and LPstar :
15


Table 1: Certified 75-dps interval enclosures for the weighted star secular root λ∗ (w) (Theorem 1.1(a)), the closed-form lower/upper algebraic sandwich (7) (LB/UB, with relative bracket
width (UB − LB)/λ∗ in percent), and the two linear relaxations LPall-sub and LPstar on six canonical
weighted stars.
Weighted Star K1,k (w)

LB

Exact λ∗

UB

Width

K1,2 (2, 1)
2.357584 2.366025 2.395644
1.61%
K1,3 (3, 2, 1)
4.200694 4.209416 4.265564
1.54%
K1,4 (5, 2, 1, 0.3)
6.094903 6.120056 6.189110
1.54%
K1,5 (5, 1, 1, 1, 1)
6.285233 6.311738 6.372281
1.38%
K1,5 (1, 1, 1, 0.01, 0.01)
2.007526 2.007528 2.007534 0.0004%
K1,6 (10, 3, 2, 1, 0.5, 0.25) 12.134212 12.183270 12.293370 1.31%

LPall-sub LPstar LPstar /λ∗
2.500
4.500
6.650
7.000
2.010
13.375

2.500
5.000
7.500
7.000
3.000
15.500

1.057×
1.188×
1.225×
1.109×
1.494×
1.272×

2
2
Table 2: Certified 75-dps convergence of the extremal star family w = 1, k−1
, . . . , k−1
(k ≥ 3,
√
LPall-sub = 2) to the universal separation constant 4 − 2 2 = 1.171572875 . . . (Theorem 1.3(b)).


2
Light weight α = k−1

Exact λ∗ (w)

LPall-sub

Ratio LPall-sub /λ∗

3
4
5
10
50
1000

1.000000
0.666667
0.500000
0.222222
0.040816
0.002002

2.000000
1.893150
1.843070
1.764841
1.717384
1.707607

2.000000
2.000000
2.000000
2.000000
2.000000
2.000000

∞

0+

1 + 22 ≈ 1.707107

1.000000
1.056440
1.085146
1.133246
1.164562
1.171229
√
4 − 2 2 ≈ 1.171573

k

√

2.000000

Table 3: Certified 75-dps exactness on unweighted balanced double stars Dm,m (n√= 2m + 2 qubits,
2
2m + 1 unit-weight edges, Theorem 1.4(b)(iii)): OPTQMC = SOCPstar = m+2+ 2m +2m (0% gap)
compared with LPall-sub = m + 32 and LPstar ( 52 for m = 1, m + 2 for m ≥ 2). At m = 2, D2,2
√
realizes the exact ratio LPstar /OPTQMC = 4 − 2 2 ≈ 1.171573 on an unweighted 6-qubit tree.
m

Qubits n

1
2
3
4
5
8
12

4
6
8
10
12
18
26

Exact = SOCPstar

LPall-sub

LPstar

LPall-sub /OPT

LPstar /OPT

2.366025
3.414214
4.436492
5.449490
6.458040
9.472136
13.480741

2.500
3.500
4.500
5.500
6.500
9.500
13.500

2.500
4.000
5.000
6.000
7.000
10.000
14.000

1.05662×
1.02513×
1.01431×
1.00927×
1.00650×
1.00294×
1.00143×

1.05662×
1.17157×
1.12702×
1.10102×
1.08392×
1.05573×
1.03852×

16


• Paths and trees: P4 (w1 , w2 , w3 ) has edges {(0, 1, w1 ), (1, 2, w2 ), (2, 3, w3 )}; P6 (unit) has {(i, i +
1, 1)}4i=0 ; D2,2 (wA , wb , wB ) has leaves (0, 1), (0, 2) of weight wA , bridge (0, 3) of weight wb , and
leaves (3, 4), (3, 5) of weight wB ; D3,3 (unit) has hubs 0, 4 with 3 unit leaves each and unit bridge
(0, 4); D1,3 (unbalanced, unit) has hub 0 with leaf (0, 1), hub 2 with leaves (2, 3), (2, 4), (2, 5),
and bridge (0, 2).
• Bipartite graphs and ladders: K2,3 has A = {0, 1}, B = {2, 3, 4} with unit weights or asymmetric
weights w02 = 4, w03 = 1, w04 = 0.5, w12 = 0.5, w13 = 3, w14 = 2; C4 is the 4-cycle; the 2 × 3
ladder has unit rungs (0, 3), (1, 4), (2, 5) and rails (0, 1), (1, 2), (3, 4), (4, 5).
• Frustrated graphs: K3 (3, 2, 1) has edges {(0, 1, 3), (1, 2, 2), (0, 2, 1)}; K4 (unit) is the unit 4-clique;
1D J1 –J2 (N = 6, open boundaries) has nearest-neighbor edges {(i, i + 1, 1)}4i=0 and nextnearest-neighbor edges {(i, i + 2, J2 )}3i=0 at the Majumdar–Ghosh point J2 = 0.50 [17] and at
J2 = 1.00.
Table 4: Exact diagonalization (OPTQMC ) vs. primal–dual certified SOCPstar (primal–dual gap
< 10−5 on every row), SOCPstar+△ (combining exact analytical triangle splittings with numerical
dual optimization; every feasible dual point is a sound upper bound, matching exact analytical
3.00000 on K4 and 4.00000 on N = 6 Majumdar–Ghosh by Theorem 1.4(c)), LPall-sub , and LPstar
across 16 spin-cluster benchmarks.
Graph G(w)

Exact OPT SOCPstar SOCPstar+△ LPall-sub

LPstar

SOCPstar+△
OPT

LPstar
OPT

P4 (unit)
P4 (3, 2, 1)
P4 (1, 3, 1)
P6 (unit)
D2,2 (unit)
D2,2 (2, 1.5, 1)
D3,3 (unit)
D1,3 (unbal., unit)

2.36603
4.73205
3.82288
3.74358
3.41421
5.12132
4.43649
3.34700

2.36603
4.73205
3.82288
3.82288
3.41421
5.12132
4.43649
3.40126

2.36603
4.73205
3.82288
3.82288
3.41421
5.12132
4.43649
3.40126

2.50000
5.00000
4.00000
4.00000
3.50000
5.25000
4.50000
3.50000

2.50000
5.00000
4.00000
4.00000
4.00000
6.00000
5.00000
3.50000

1.0000
1.0000
1.0000
1.0212
1.0000
1.0000
1.0000
1.0162

1.0566
1.0566
1.0463
1.0685
1.1716
1.1716
1.1270
1.0457

K2,3 (unit)
K2,3 (asym.)
C4 (unit)
2 × 3 ladder (unit)

4.00000
8.42515
3.00000
4.87939

4.00000
8.45643
3.00000
4.98705

4.00000
8.45643
3.00000
4.98705

4.00000
9.00000
3.00000
5.00000

4.00000
9.75000
3.00000
5.00000

1.0000
1.0037
1.0000
1.0221

1.0000
1.1572
1.0000
1.0247

K3 (3, 2, 1)
K4 (unit)
1D J1 –J2 (N = 6, J2 = 0.50 MG)
1D J1 –J2 (N = 6, J2 = 1.00)

3.86603
3.00000
4.00000
4.95872

4.50000
4.00000
4.73316
5.95390

3.86603
3.00000
4.00000
5.12996

4.50000
4.00000
5.00000
6.00000

4.50000
4.00000
5.50000
6.00000

1.0000
1.0000
1.0000
1.0345

1.1640
1.3333
1.3750
1.2100

Four quantitative takeaways emerge from Tables 1–5:
(1) Tightness of the closed-form sandwich: Across all six inhomogeneous weighted stars in Table 1,
the algebraic sandwich (7) brackets λ∗ (w) to within 0.0004%–1.61% relative width (without
solving any secular equation), whereas LPstar overestimates by 5.7%–49.4% and LPall-sub by up
to 10.9%.
(2) Exactness and dramatic tightening on bipartite and tree clusters: In Table 4, SOCPstar hits
exact 0% gap on every weighted P4 , every balanced double star Dm,m , C4 , and K2,3 (unit),
while cutting the asymmetric K2,3 gap from 15.72% (LPstar ) and 6.82% (LPall-sub ) down to
0.37% (8.45643 vs. exact 8.42515).
(3) Exact Majumdar–Ghosh closure: On the frustrated N = 6 1D J1 –J2 chain at the Majumdar–
Ghosh point J2 = 0.50 (OPTQMC = 4.00000), LPstar yields 5.50000 (+37.5%) and SOCPstar
yields 4.73316 (+18.3%), whereas SOCPstar+△ closes the gap completely to exact 4.00000 (0%,
a special case of Theorem 1.4(c) for all even-N Majumdar–Ghosh chains [17]).
17


Table 5: Qudit Quantum Max d-Cut (d ∈ {2, 3, 4}): exact ED vs. universal r-fermion Ky Fan
Laplacian lower bound (23) (top), and exhaustive Specht-module audit of Conjecture 1.6 across all
27 non-one-dimensional irreps (10 genuinely conjectural non-hook irreps with 3 ≤ ℓ(λ) ≤ k − 1) of
S5 , S6 , S7 over 240 extreme log-uniform weight draws wj ∼ exp(Unif[−4, 4]) (bottom), reporting
P
both the worst excess across all non-1D irreps and the minimum strict margin ℓ−1
a=1 µa − λmax |S λ
across all conjectural non-hook irreps.

Group Sn
S5
S6
S7

k
4
5
6

Graph G(w)

d

Exact λmax

Ky Fan LB

Gap

K1,3 (3, 2, 1)
K1,3 (3, 2, 1)
K1,4 (5, 2, 1, 0.3)
K1,4 (5, 2, 1, 0.3)
K1,4 (4, 2.5, 1.3, 0.6)
P4 (unit)
C4 (unit)
K4 (unit)
K2,3 (unit)

2
3
2
3
4
3
3
3
3

4.209416
5.402801
6.120056
7.509479
8.048145
2.707107
3.000000
4.000000
4.500000

4.209416
5.402801
6.120056
7.509479
8.048145
2.707107
3.000000
4.000000
4.000000

0.000000
0.000000
0.000000
0.000000
0.000000
0.000000
0.000000
0.000000
+0.500000

Non-1D Irreps
5
9
13

Conj. Non-Hook

Trials

1
3
6

100
80
60

Worst Excess (All)
−14

9.95 × 10
5.68 × 10−14
8.53 × 10−14

Min Conj. Margin
+1.33 × 10−5
+1.29 × 10−5
+1.66 × 10−5

(4) Qudit Ky Fan exactness and non-star separation: In Table 5, the r-fermion Ky Fan lower
bound (23) is exact on every weighted star across d ∈ {2, 3, 4} (including the conjectural
intermediate d = 3, k = 4 instance K1,4 (5, 2, 1, 0.3) at 7.509479) as well as on P4 , C4 , K4 at d = 3
(all proved exact by Theorem 1.5(b)(ii), since d = n − 1 = 3), while K2,3 (n = 5, d = 3 < n − 1)
exhibits a strict +0.500 gap (4.5 vs. 4.0, realized in the non-hook Specht module S (2,2,1) ).
Across all 27 non-one-dimensional Specht modules of S5 , S6 , S7 over 240 extreme weight draws,
Conjecture 1.6 holds to machine precision (≤ 9.95 × 10−14 ), with every one of the 10 conjectural
non-hook irreps staying strictly below the hook bound by at least +1.29 × 10−5 .

8

Discussion and Open Problems

We have established a sharp conic and spectral theory of weighted star monogamy for Quantum
Max-Cut and Quantum Max d-Cut, linking weighted star Laplacians, linear-size rotated-SOCP
marginals, optimal Anderson star splittings, exact balanced double-star and Majumdar–Ghosh
solvability, and r-fermion Ky Fan additive-compound bounds. Three open directions stand out:
(1) Resolution of Conjecture 1.6 for 3 ≤ d ≤ k − 1: Proving λmin ( 12 LIP (K1,k , w)|S ν ) ≥
Pk
1
a=d µa ( 2 L(K1,k , w)) for all ν ⊢ (k + 1) with ν1 ≤ d would complete the exact weighted-star
theory for all qudit dimensions d ≥ 2 and establish a sharp higher-rank refinement of Aldous’s
spectral gap theorem [7] and the Alon–Kozma spectral comparison order [1] on star graphs.
Under Conjecture 1.6, Ky Fan variational duality immediately yields an explicit polynomial-size
SDP/SOCP description of the d-qudit weighted star marginal body M↓k,d .
(2) Integration into rounding algorithms for weighted QMC: Combining our linear-size rotatedSOCP star constraints (9) with level-1 Pauli SDPs and 3-qubit triangle SOCP constraints [11]
gives a scalable relaxation strictly stronger than both unweighted star bounds and exponential
subset-star LPs; analyzing its worst-case rounding ratio under partially entangled matching
algorithms [15, 4] on heavily weighted graphs is a promising algorithmic direction.
(3) Exact characterization of SOCPstar -exact trees: Theorem 1.4(b) proves exactness on all weighted
stars, all weighted P4 , and all weighted balanced double stars Dm,m (wA , wb , wB ), while Table 4
18


reveals small strict gaps on P6 (2.12%) and unbalanced D1,3 (1.62%). Classifying all weighted
trees for which optimal Anderson star splitting is exact remains open.

A

Summary of Machine-Checked Verification Artifacts

The open MIT verification suite,
https://github.com/lluiseriksson/star-monogamy-socp-lean4,
provides four independent check layers:
• Layer 1 (SymPy zero-float, src/verify_zero_float.py): Enforces AST=(0,0,0) (zero
floating-point literals, float()/Float() calls, or .evalf()/.n() calls) and certifies 10/10
exact symbolic identities: 1-magnon star Laplacian isomorphism and secular determinant
(k = 1, 2, 3, 4); k = 2 closed form and elliptic Pareto arc; algebraic sandwich uniformity and
heavy-edge asymptotic match;
√ Pareto frontier and rotated-SOCP witnesses (k = 2, 3, 4); exact
separation constants 4 − 2 2 and 2; balanced double-star 2 × 2 √
singlet-block match for general
symbolic (m, wA , wb , wB ); P4 and unweighted D2,2 ratio 4 − 2 2; Ka,b Lieb–Mattis Casimir
formula; r-fermion additive-compound Slater embedding (n = 4, d = 4, r = 1, 2, 3); and unitweight qudit Ky Fan sum plus rank-1 Schur-complement identity.
• Layer 2 (75-dps mpmath.iv + primal–dual SOCP + ED + Specht audit, src/hp_certi
fy.py): Certifies Tables 1–5 into data/certificates.json, including rigorous interval bisection
of secular roots, primal–dual strong duality checks (< 10−5 gap) on all 16 spin clusters, and
240 extreme log-uniform Specht-module trials across S5 , S6 , S7 (27 non-1D irreps, 10 conjectural
non-hook irreps).
• Layer 3 (Lean 4.36.0 pure-Init, lean/StarMonogamySocp/CoreAlgebra.lean):
Machine-checks 37/37 auxiliary universal integer and cleared-denominator algebraic theorems strictly within [’Quot.sound’, ’propext’] (0 sorry, 0 native_decide, lake build
–wfail): finite-sum algebra (9 theorems); universal Lagrange identity, Cauchy–Schwarz,
1
strict positive-definiteness of Ik − k+1
11⊤ , and cleared-denominator Pareto frontier identity
(star_pareto_identity); rotated-SOCP witness identities (4 theorems); k = 2 secular
quadratic, discriminant nonnegativity, and elliptic arc (k2_elliptic_pareto); weighted
moment bound S3 ≤ wmax S2 , uniform √
sandwich discriminant, and exact algebraic core
(t − 2)2 = 2(t2 + 4) − (t + 2)2 for 4 − 2 2; balanced double-star trace, determinant, and
discriminant identities (double_star_discriminant_match); complete bipartite Casimir
identity; and unit-weight qudit Ky Fan and sign-twist identities.
• Layer 4 (Regression suite, tests/test_star_monogamy_socp.py): Runs 12/12 pytest -v
-W error checks including -O –check replays, 200 random weighted star ED/sandwich tests,
100 random Haar quantum state Φstar ≤ 12 tests, 50 random Pareto rotated-SOCP checks, 150
separation checks, 15 random balanced double-star ED checks, Ka,b exactness, 20 random graph
r-fermion Ky Fan checks, d = n−1 general weighted graph exactness checks, and LaTeX-vs-JSON
table consistency.

References
[1] G. Alon and G. Kozma, “Comparing with octopi,” arXiv:1305.5122 (2013); see also G. Alon,
“Spectral comparison on Specht modules and mixing of the interchange process,”
arXiv:2610.22151 (2026).
[2] P. W. Anderson, “Limits on the energy of the antiferromagnetic ground state,” Phys. Rev. 83,
1260 (1951).
19


[3] A. Anshu, D. Gosset, and K. Morenz, “Beyond product state approximations for a quantum
analogue of Max Cut,” in Proc. 15th Conf. Theory of Quantum Computation, Communication
and Cryptography (TQC 2020), LIPIcs 158, 7:1–7:15 (2020); arXiv:2003.14394.
[4] A. Apte, E. Lee, K. Marwaha, O. Parekh, and J. Sud, “Improved algorithms for Quantum
MaxCut via partially entangled matchings,” arXiv:2504.15276 (2025).
[5] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, Vol. 169, Springer, New York
(1997).
[6] S. Boyd and L. Vandenberghe, Convex Optimization, Cambridge University Press, Cambridge
(2004).
[7] P. Caputo, T. M. Liggett, and T. Richthammer, “Proof of Aldous’ spectral gap conjecture,” J.
Amer. Math. Soc. 23, 831–851 (2010); arXiv:0906.1238.
[8] A. B. Dieker, “Interlacings for random walks on weighted graphs and the interchange process,”
SIAM J. Discrete Math. 24, 191–206 (2010); arXiv:0906.1716.
[9] S. Gharibian and O. Parekh, “Almost optimal classical approximation algorithms for a
quantum generalization of Max-Cut,” in APPROX/RANDOM 2019, LIPIcs 145, 31:1–31:17
(2019); arXiv:1909.08846.
[10] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press,
Cambridge (2013).
[11] F. Huber, K. Thompson, O. Parekh, and S. Gharibian, “Second order cone relaxations for
quantum Max Cut,” arXiv:2411.04120 (2024).
[12] Z. Jorquera, A. Kolla, S. Kordonowy, J. S. Sandhu, and S. Wayland, “Monogamy of
entanglement bounds and improved approximation algorithms for qudit Hamiltonians,”
Quantum 10 (2026); arXiv:2410.15544.
[13] R. King, “An improved approximation algorithm for Quantum Max-Cut on triangle-free
graphs,” Quantum 7, 1180 (2023); arXiv:2209.02589.
[14] I. Klep, T. Štrekelj, and J. Volčič, “Quantum Max d-Cut via qudit swap operators,”
arXiv:2503.20942 (2025).
[15] E. Lee and O. Parekh, “An improved Quantum Max Cut approximation via matching,” in
Proc. 51st Int. Colloq. Automata, Languages, and Programming (ICALP 2024), LIPIcs 297,
105:1–105:16 (2024); arXiv:2401.03616.
[16] E. Lieb and D. Mattis, “Ordering energy levels of interacting spin systems,” J. Math. Phys. 3,
749–751 (1962).
[17] C. K. Majumdar and D. K. Ghosh, “On next-nearest-neighbor interaction in linear chain. I,”
J. Math. Phys. 10, 1388–1398 (1969).
[18] O. Parekh and K. Thompson, “Application of the level-2 quantum Lasserre hierarchy in
quantum approximation algorithms,” in Proc. 48th Int. Colloq. Automata, Languages, and
Programming (ICALP 2021), LIPIcs 198, 102:1–102:20 (2021); arXiv:2105.05698.
[19] O. Parekh and K. Thompson, “An optimal product-state approximation for 2-local quantum
Hamiltonians with positive terms,” arXiv:2206.08342 (2022).
[20] B. E. Sagan, The Symmetric Group: Representations, Combinatorial Algorithms, and
Symmetric Functions, 2nd ed., Graduate Texts in Mathematics, Vol. 203, Springer, New York
(2001).
20


[21] A. Bene Watts, A. Chowdhury, A. Epperly, J. W. Helton, and I. Klep, “Relaxations and exact
solutions to Quantum Max Cut via the algebraic structure of swap operators,” Quantum 8,
1352 (2024); arXiv:2307.15661.
[22] S. Wayland, Z. Jorquera, and A. Kolla, “Classical algorithms for bipartite Quantum Max-Cut
on dense expanders,” arXiv:2610.03670 (2026).

21

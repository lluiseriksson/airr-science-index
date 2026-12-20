# Graph Cohomology of First-Order Trotter Error Interference: Exact Linear-Gauge Obstructions, Minimax Cycle-Packing Constants, and Non-Perturbative Boundary-Dressed Upgrades

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6FDB8R1DZA9E19Q5/](https://airr.science/papers/ARR-2026-6FDB8R1DZA9E19Q5/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6FDB8R1DZA9E19Q5/ARR-2026-6FDB8R1DZA9E19Q5-v1.pdf](https://airr.science/papers/ARR-2026-6FDB8R1DZA9E19Q5/ARR-2026-6FDB8R1DZA9E19Q5-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6FDB8R1DZA9E19Q5` (`v1`) · **Date:** `2026-12-16` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematical physics, Quantum simulation, Many-body quantum physics, Quantum information
- **Keywords:** Trotter-Suzuki product formulas, quantum simulation, graph cohomology, Hodge Laplacian, network circulation duality, Duhamel formula, Floquet effective Hamiltonian, boundary dressing, spin chains, Lean 4
- **AIRR-RATING-1.4 Screening:** 8.27/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266fdb8r1dza9e19q5.v1](https://n2t.net/ark:/77985/a1arr20266fdb8r1dza9e19q5.v1)

## How to Cite

> Lluis Eriksson (2026). Graph Cohomology of First-Order Trotter Error Interference: Exact Linear-Gauge Obstructions, Minimax Cycle-Packing Constants, and Non-Perturbative Boundary-Dressed Upgrades. AIRR.SCIENCE, ARR-2026-6FDB8R1DZA9E19Q5 (v1). https://airr.science/papers/ARR-2026-6FDB8R1DZA9E19Q5/

```bibtex
@article{arr_2026_6fdb8r1dza9e19q5,
  author  = {Lluis Eriksson},
  title   = {{Graph Cohomology of First-Order Trotter Error Interference: Exact Linear-Gauge Obstructions, Minimax Cycle-Packing Constants, and Non-Perturbative Boundary-Dressed Upgrades}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6FDB8R1DZA9E19Q5 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6FDB8R1DZA9E19Q5/},
}
```

## Abstract

First-order Lie-Trotter product formulas S_1(t/r)^r exhibit strong destructive error interference across consecutive time steps, yet determining for general multi-term Hamiltonians H = sum_{k=1}^L H_k when the O(t^2/r) bulk drift can be removed by a linear-gauge unitary conjugation G_exp(tau;c) = exp(i tau sum_m c_m H_m) - and computing the exact irreducible drift constant when it cannot - has lacked a unified graph-theoretic characterization. We establish a graph-cohomological theory of linear-gauge first-order Trotter interference across five main theorems. First, we prove a sharp unitary-arc commutator bound ||[e^{iA}, V]|| <= 2 sin(min(pi/2, ||A||_span / 2)) (saturated on C^2) and an exact non-perturbative Duhamel bulk-boundary decomposition bounding ||S_1(t/r)^r - e^{-itH}|| by (t^2/r)||D_1(c)|| + (t^3/r^2) alpha_3(H,c) + 2 sin(min(pi/2, (t/(2r)) ||K(c)||_span)), together with a boundary-free Hausdorff Floquet spectral distance bound. Second, in the degree-2 component of the graph Lie algebra L_G, we prove D_1^free(c) = 0 iff the ordering 1-cochain omega_pi is exact ([omega_pi] = 0 in H^1(G;R)), iff every simple cycle C is balanced (n_+(C) = n_-(C)). This yields a complete topological trichotomy: forests (b_1=0) admit zero bulk drift for every ordering; bipartite graphs with cycles admit zero-drift orderings of oscillation 1/2 (recovering Layden's L=2 identity); and non-bipartite graphs carry a universal Z_2 odd-cycle parity obstruction ([omega_pi] != 0 for every ordering), explicitly realized on C^2 via H = lambda_1 X + lambda_2 Y + lambda_3 Z with exact trace identity (1/2) Tr(S_1(tau)) = prod cos(tau lambda_k) + prod sin(tau lambda_k), leading Floquet shift -lambda_1 lambda_2 lambda_3 tau / E, and a closed-form linear gauge c* globally minimizing ||D_1(c)|| over R^3 (3 sqrt(3) ~ 5.196x improvement over Childs et al. at (1,1,1)). Third, we establish exact primal-dual formulas for all three residual norms: l_1 circulation duality yielding Phi_1*(K_L, 1) = (1/2) floor((L-1)^2/4) certified by an explicit integer Toeplitz circulation f* in {-1,0,+1}^E, Phi_1*(K_3, w) = (1/2) min(w_12, w_23, w_13), and Phi_1*(C_n, 1; pi) = |I_pi|/2; l_inf exact cycle-imbalance minimax Phi_inf*(G; pi) = max_C |n_+(C)-n_-(C)|/(2|C|) giving Phi_inf*(K_L) = (L-2)/(2L); and l_2 Hodge projection giving Phi_2*(K_L, 1)^2 = (L-1)(L-2)/24. Fourth, we prove an open-chain vs. periodic-ring dichotomy and tabulate multi-layer lattice constants (2D honeycomb L=3, 2D square L=4, 2D triangular/3D cubic L=6, 4D hypercubic L=8). Fifth, replacing G_exp by a single-step product boundary dressing G_prod(tau; c) preserves the exact bulk reduction with an O(t^2/r^2) endpoint defect, upgrading arbitrary-ordering open-chain/forest circuits to O(1/r^2) scaling in r. All identities, 75-dps interval tables, many-body exact-diagonalization benchmarks (including an N=8 2D honeycomb torus, 1D XXZ and J_1-J_2 chains, and a 2D 2x3 LP-certified K_4 cluster), and 36 pure-Init Lean 4.36.0 theorems are verified in an open MIT repository.

## Full Text

AIRR.SCIENCE · ARR-2026-6FDB8R1DZA9E19Q5 v1 [Mathematical Physics] 16 Dec 2026

Graph Cohomology of First-Order Trotter Error
Interference:
Exact Linear-Gauge Obstructions, Minimax
Cycle-Packing Constants,
and Non-Perturbative Boundary-Dressed Upgrades
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 16, 2026

Abstract
First-order Lie–Trotter product formulas S1 (τ )r = (e−iτ HL · · · e−iτ H1 )r (τ = t/r) often
exhibit much smaller simulation errors than predicted by standard step-by-step triangleinequality bounds. For two-term decompositions (L = 2), Layden (2022) explained this
τ
τ
destructive interference via the exact conjugation S1 (τ )r = e−i 2 H2 S2rev (τ )r ei 2 H2 , reducing the
O(t2 /r) bulk error to a non-accumulating O(t/r) boundary term plus O(t3 /r2 ). For general
multi-term Hamiltonians (L ≥ 3), however, a non-perturbative theory characterizing when
linear gauge transformations eliminate first-order bulk drift—and quantifying the irreducible
residual when they cannot—has remained open.
Here we establish a graph-cohomologicalPtheory of first-order Trotter error interference for
L
any L-term Hermitian decomposition H = k=1 Hk with weighted non-commutativity graph
G = (V, E, w) (wjk = ∥[Hj , Hk ]∥) and term ordering π. First, using a self-contained numericalrange proof of the sharp unitary-arc commutator bound ∥[eiA , V ]∥ ≤ 2 sin(min(π/2, ∥A∥span /2)),
we derive a non-perturbative Duhamel bulk–boundary decomposition of S1 (t/r)r under any
PL
linear gauge K(c) = m=1 cP
m Hm , separating a non-accumulating boundary term from a gaugereduced bulk drift D1 (c) = j<k ( 12 − (ck − cj ))[Hk , Hj ] and an explicit double-commutator
O(t3 /r2 ) remainder α3 (H, c). Second, we prove that D1 (c) vanishes identically in the graph
Lie algebra if and only if the ordering 1-cochain ωπ is exact ([ωπ ] = 0 ∈ H 1 (G; R)), yielding
a sharp topological trichotomy: every ordering on a forest (b1 (G) = 0) has zero bulk drift;
every bipartite graph admits a zero-drift ordering of oscillation 12 (recovering Layden’s L = 2
identity); and every non-bipartite graph suffers a Z2 odd-cycle parity obstruction ([ωπ ] ̸= 0
for every π), which we realize on C2 via H = λ1 X + λ2 Y + λ3 Z with exact Floquet shift
−λ1 λ2 λ3 τ /E, where our closed-form linear gauge c∗ globally minimizes ∥D1 (c)∥ over R3 without
diagonalizing H. Third, we establish exact primal–dual formulas for all three gauge-residual
norms: ℓ1 circulation duality with Φ∗1 (KL , 1) = 12 ⌊(L − 1)2 /4⌋ (certified by an explicit integer
Toeplitz circulation in {−1, 0, +1}) and Φ∗1 (K3 , w) = 12 min(w12 , w23 , w13 ); exact ℓ∞ cycleimbalance minimax Φ∗∞ (G; π) = maxC |n+ (C) − n− (C)|/(2|C|) giving Φ∗∞ (KL ) = (L − 2)/(2L);
and exact ℓ2 Hodge projection Φ∗2 (KL , 1)2 = (L − 1)(L − 2)/24. Fourth, we prove an exact
open-chain vs. periodic-ring dichotomy and show that single-step product boundary dressing
Gprod (τ ; c)S1 (τ )r Gprod (τ ; c)∗ (O(1) step overhead independent of r) upgrades arbitrary-ordering
open-chain/forest S1 (τ )r (including sequential staircases, subject to O(m2 )/O(m3 ) system-size
prefactors) to O(1/r2 ) scaling while tightening non-bipartite 2D honeycomb (L = 3 commuting),
2D square (L = 4 commuting), and 1D J1 –J2 (3-block) drift constants by 3.0×–9.5× and
finite-r bounds by 2.7×–6.3×. All exact symbolic identities, 75-digit interval tables, spin-chain
exact diagonalization benchmarks, and 36 pure-Init Lean 4.36.0 combinatorial and algebraic
theorems are archived in an open MIT repository.

1


1

Introduction and Main Results

Simulating real-time quantum many-body dynamics U (t) = e−itH for a local Hamiltonian H =
PL
k=1 Hk via Trotter–Suzuki product formulas [21, 18, 19, 14, 7] remains a cornerstone of digital
quantum simulation and numerical time evolution. The modern commutator-scaling theory of
Childs, Su, Tran, Wiebe, and Zhu [4] replaced loose Baker–Campbell–Hausdorff (BCH) norm
estimates with tight additive bounds expressed directly in terms of nested commutators. For the
first-order Lie–Trotter formula
S1 (τ ) := e

−iτ HL

−iτ H2 −iτ H1

···e

e

=

1
Y

e−iτ Hk ,

τ :=

k=L
2

single-step variation-of-parameters yields ∥S1 (τ )−e−iτ H ∥ ≤ τ2
submultiplicativity (triangle inequality) over r steps gives
S1 (t/r)r − e−itH ≤

t
> 0,
r

(1)

1≤j<k≤L ∥[Hj , Hk ]∥, and standard

P

X
t2
∥[Hj , Hk ]∥.
2r 1≤j<k≤L

(2)

Yet empirical errors of S1 (t/r)r are frequently far smaller than (2), exhibiting destructive
error interference across steps. Tran, Chu, Su, Gorshkov, and Childs [20] proved sublinear error
accumulation in 1D bipartite lattice simulations using Lieb–Robinson and commutator arguments.
Subsequently, Layden [12] gave a transparent explanation for any two-term decomposition H =
H1 + H2 (L = 2): noting the exact identity
τ

τ

τ

r

τ

τ

τ

S1 (τ )r = (e−iτ H2 e−iτ H1 )r = e−i 2 H2 e−i 2 H2 e−iτ H1 e−i 2 H2 ei 2 H2 = e−i 2 H2 S2rev (τ )r ei 2 H2 ,

(3)

first-order Trotter on two terms is unitarily conjugate to second-order Strang splitting [18, 9], so its
O(τ ) error is purely a non-accumulating boundary conjugation rather than an O(t2 /r) bulk drift.
More recently, Chen [3] introduced commutant decomposition to split the exact Floquet effective
∥
error Ep (τ ) = Ep + Ep⊥ into a commuting (time-accumulating) component and an orthogonal
∥

(bounded) component, generalizing Floquet micromotion kick operators [6]; evaluating Ep and
⊥
the exact kick generator ad−1
H (Ep ) in that framework requires the spectral decomposition of the
full many-body Hamiltonian H to project onto its commutant and invert adH on its orthogonal
complement. In a complementary direction, Liu, Wei, Foss-Feig, Gorshkov, and Childs [15] recently
formulated ordering-aware bounds for higher-order (p ≥ 2) geometrically local product formulas
via minimum-mean cycles on de Bruijn graphs.
This raises three concrete mathematical questions for general multi-term Hamiltonians (L ≥ 3):
(i) Characterization of linear-gauge interference: For which interaction graphs G and term
P
2
orderings π can a gap-free linear gauge generator K(c) = L
m=1 cm Hm eliminate the O(t /r)
r
bulk drift of S1 (t/r) identically in the graph Lie algebra?
(ii) Exact irreducible linear-gauge constants: When a graph obstruction prevents exact cancellation (e.g., triangles, odd cycles, 2D honeycomb/square/triangular bond partitions, or
frustrated 1D J1 –J2 splittings), what are the exact sharp ℓ1 , ℓ∞ , and ℓ2 constants achievable
by linear gauges, and when do they match the true Floquet drift?
(iii) Non-perturbative boundary dressing: Can the boundary conjugation be realized nonperturbatively at finite (τ, r) with explicit double-commutator remainders and single-step
product-form boundary dressing?
We answer all three questions within the class of linear gauges K(c) = L
m=1 cm Hm by showing
that first-order linear-gauge error interference is governed by the first cohomology group H 1 (G; R)
of the non-commutativity graph G.
P

2


1.1

Global Setup and Notation

Throughout this paper, H denotes a finite-dimensional complex Hilbert space (the norm inequalities
in Theorems 1.1 and 1.5 extend to bounded Hermitian operators on separable Hilbert spaces
via Weyl approximate-eigenvector sequences and spectral measures, with ∥A∥span := sup σ(A) −
inf σ(A)), ∥·∥ := ∥·∥2→2 denotes the operator (spectral) norm, and for any Hermitian operator A we
P
denote its spectral span by ∥A∥span := λmax (A) − λmin (A). We fix a decomposition H = L
k=1 Hk
into L ≥ 2 Hermitian operators Hk = Hk∗ ordered by 1 < 2 < · · · < L (representing an arbitrary
ordering π ∈ SL after relabeling). Let G = (V, E) be the simple undirected non-commutativity
graph with vertex set V = {1, . . . , L} and edge {j, k} ∈ E if and only if [Hj , Hk ] ̸= 0, equipped
with positive edge weights wjk := ∥[Hj , Hk ]∥ > 0. The ordering 1 < · · · < L induces an acyclic
orientation of G directing each edge {j, k} ∈ E with j < k as e = (j → k). We define the ordering
1-cochain ωπ ∈ C 1 (G; R) by ωπ (j → k) = 12 (and ωπ (k → j) = − 21 ).
For any real potential (gauge vector) c = (c1 , . . . , cL ) ∈ RL , we define its coboundary
(d0 c)(j → k) := ck − cj , oscillation osc(c) := maxk ck − mink ck , Hermitian gauge generator
P
iτ K(c) , gauge-conjugated step
K(c) := L
m=1 cm Hm , exponential unitary gauge Gexp (τ ; c) := e
∗
Se1 (τ ; c) := Gexp (τ ; c) S1 (τ ) Gexp (τ ; c) , and gauge-reduced first-order drift operator
D1 (c) :=


X 1
1 X
[Hk , Hj ] − [K(c), H] =
− (ck − cj ) [Hk , Hj ].
2 1≤j<k≤L
2
1≤j<k≤L

(4)

{j,k}∈E

We also define H>j :=
α3 (H, c) :=

L 

X
X
1
1
1 k−1
[Hℓ , [Hk , K(c)]]
[K(c), [K(c), H]] +
[Hk , [Hk , K(c)]] +
6
6
3 ℓ=1
k=1

+

L−1
X
j=1

1.2

k=j+1 Hk and the explicit double-commutator constant

PL

j−1


1
1X
[Hj , [Hj , H>j ]] +
[Hℓ , [Hj , H>j ]] .
6
3 ℓ=1

(5)

Statements of the Main Theorems

Theorem 1.1 (Sharp Unitary-Arc Bound and Non-Perturbative Bulk–Boundary Decomposition).
(a) (Sharp spectral-arc commutator bound.) For every Hermitian operator A on H and every
unitary operator V on H,
[eiA , V ] = eiA V e−iA − V


 π ∥A∥
span

≤ 2 sin min

2

,

2

≤ min 2, ∥A∥span .


(6)

Equality holds in the first inequality for every ∆ ∈ [0, π] on C2 with A = ∆
2 σz and V = σx .
(b) (Non-perturbative bulk–boundary bound.) For every decomposition H =
t > 0, r ∈ Z≥1 (τ = t/r), and every gauge c ∈ RL ,

PL

k=1 Hk , every

t2
t3
D1 (c) + 2 α3 (H, c),
r
r

π t
 t2
t3
∥K(c)∥span +
≤ 2 sin min ,
D1 (c) + 2 α3 (H, c).
2 2r
r
r

Se1 (τ ; c)r − e−itH ≤

(7)

S1 (τ )r − e−itH

(8)

(c) (Boundary-free Floquet spectrum bound.) Let dH (σ(U ), σ(V )) denote the Hausdorff distance
between the spectra of unitaries U, V in C. For every τ > 0 and c ∈ RL ,
dH σ(S1 (τ )), σ(e−iτ H ) ≤ τ 2 D1 (c) + τ 3 α3 (H, c).


3

(9)


The boundary term in (8) scales as O(t/r) (non-accumulating in r at fixed τ , and independent
of t for fixed τ = t/r since τ ∥K(c)∥span has no factor of r), whereas the bulk drift scales as O(t2 /r).
Whenever D1 (c) = 0, the entire bulk error drops to O(t3 /r2 ) and the Floquet spectrum matches
e−iτ H to O(τ 3 ) (quasi-energies accurate to O(τ 2 )).
Theorem 1.2 (Graph-Cohomology Characterization and Exact su(2) Realization). Let LG =
L
(d)
d≥1 LG be the free Lie algebra on generators x1 , . . . , xL quotiented by the graph commutation
relations [xj , xk ] = 0 for {j, k} ∈
/ E, and let D1free (c) :=

(2)
1
{j,k}∈E, j<k ( 2 − (ck − cj ))[xk , xj ] ∈ LG .

P

(a) (Exact cohomological criterion.) There exists c ∈ RL with D1free (c) = 0 if and only if
[ωπ ] = 0 ∈ H 1 (G; R), equivalently if and only if every simple cycle C of G is balanced under
π:
Iπ (C) := n+ (C) − n− (C) = 0,
(10)
where n+ (C) and n− (C) count the edges of C oriented forward and backward relative to a
chosen traversal of C.
(b) (Topological trichotomy.)
(i) Forests (b1 (G) = 0): [ωπ ] = 0 for every ordering π ∈ SL . On each connected component
T , the exact potential cπ is unique up to an additive constant, and its oscillation equals
osc(cπ |T ) = 12 maxu,v∈T |netπ (Pu→v )|, where netπ (Pu→v ) is the signed forward-minusbackward edge sum along the unique tree path Pu→v .
(ii) Bipartite graphs with cycles (χ(G) = 2, b1 (G) ≥ 1): There exists an ordering π (placing
one bipartition class V1 before V2 ) with [ωπ ] = 0 and minimal oscillation osc(cπ ) = 12
(via c|V1 = 0, c|V2 = 12 ). However, non-balanced orderings exist on every simple even
cycle C2q (q ≥ 2; e.g., cyclic ordering 1 < · · · < 2q gives |Iπ (C2q )| = 2q − 2 > 0).
(iii) Non-bipartite graphs (χ(G) ≥ 3): Every ordering π ∈ SL satisfies [ωπ ] ̸= 0 ∈ H 1 (G; R),
P
because every odd cycle C2q+1 satisfies Iπ (C2q+1 ) ≡ 1 (mod 2), so e∈C2q+1 ωπ (e) ∈
Z + 21 never vanishes.
(c) (Exact su(2) realization and closed-form commutant matching on K3 .) Let H = λ1 X + λ2 Y +
λ3 Z on C2 with positive couplings λ1 , λ2 , λ3 > 0, energy scale E := (λ21 + λ22 + λ23 )1/2 , and
step S1 (τ ) = e−iτ λ3 Z e−iτ λ2 Y e−iτ λ1 X . Then:
(i) The eigenvalues e±iτ Eeff (τ ) of S1 (τ ) satisfy the exact identity

1
Tr S1 (τ ) = cos(τ λ1 ) cos(τ λ2 ) cos(τ λ3 ) + sin(τ λ1 ) sin(τ λ2 ) sin(τ λ3 ),
2
(11)
which yields the irreducible first-order Floquet quasi-energy shift

cos τ Eeff (τ ) =


Eeff (τ ) = E −

λ1 λ2 λ3
τ + O(τ 2 )
E

(τ → 0+ ).

(12)

Consequently, no unitary conjugation (linear or nonlinear) can remove the O(t2 /r) bulk
error of S1 (t/r)r .
(ii) The explicit linear gauge


c∗ = 0,

λ21 + λ22 λ21 + 2λ22 + λ23 
,
2E 2
2E 2

(13)

satisfies D1 (c∗ ) = − iλ1Eλ22 λ3 H, strictly parallel to H, and globally minimizes ∥D1 (c)∥
over all c ∈ R3 :
min D1 (c) = D1 (c∗ ) =

c∈R3

4

Eeff (τ ) − E
λ1 λ2 λ3
= lim
,
E
τ
τ →0+

(14)


matching the exact commutant projection [3] in closed form without diagonalizing H.
At√ λ1 = λ2 = λ3 = 1, this improves the standard constant (2) by the exact factor
3 3 ≈ 5.196.
Next we define the gauge-dependent ℓ1 drift functional Φ1 (c) := {j,k}∈E, j<k wjk | 12 − (ck − cj )|
P
(so Φ1 (0) = 12 {j,k}∈E wjk is the standard constant in (2)) and determine the exact sharp lineargauge constants for all three canonical norms of the cochain residual ωπ − d0 c on arbitrary weighted
non-commutativity graphs G = (V, E, w):
P

Φ∗1 (G, w; π) := min Φ1 (c) = min
c∈RL

c∈RL

Φ∗∞ (G; π) := min max

c∈RL {j,k}∈E
j<k

X

wjk

{j,k}∈E
j<k

1
− (ck − cj ) ,
2

(15)

1
− (ck − cj ) ,
2

(16)
1/2


 X

L
c∈R 

Φ∗2 (G, w; π) := min 

wjk

1

{j,k}∈E
j<k

2

2 



− (ck − cj ) 

(17)

.

Notice that ∥D1 (c)∥ ≤ Φ1 (c), so Φ∗1 (G, w; π) directly replaces Φ1 (0) inside (7)–(9), while Φ∗∞
controls the uniform worst-pair coefficient and Φ∗2 gives the unique Hodge-harmonic residual.
Theorem 1.3 (Exact Primal–Dual Theory of Linear-Gauge Trotter Constants). Let G = (V, E, w)
be a weighted non-commutativity graph (we > 0) with ordering π, and let d∗0 : C 1 (G; R) → C 0 (G; R)
denote the Euclidean adjoint of d0 , namely
(d∗0 f )(v) :=

f (j → v) −

X
j<v: {j,v}∈E

X

f (v → k).

(18)

k>v: {v,k}∈E

(a) (ℓ1 circulation duality and exact KL / weighted-K3 constants.) Strong linear-programming
(optimal-tension/circulation [16, 17]) duality yields the exact maximum-circulation identity
Φ∗1 (G, w; π) = max

n1 X

2 e∈E

o

(19)

,

(20)

f (e) : f ∈ ker(d∗0 ), |f (e)| ≤ we ∀e ∈ E .

In particular:
(i) On the unit-weighted complete graph KL (L ≥ 2),
1
Φ∗1 (KL , 1) =

(L − 1)2
2
4
$

%

1
=
2

!

!!

⌊L/2⌋
⌈L/2⌉
+
2
2

attained by the balanced Max-Cut step potential ck = 0 (k ≤ ⌊L/2⌋), ck = 12 (k >
⌊L/2⌋) with osc(c) = 12 , and certified by an explicit integer Toeplitz circulation f ∗ ∈
{−1, 0, +1}E . Relative to Φ1 (0) = L(L−1)
, this yields a factor ∞ at L = 2, 3.000× at
4
L ∈ {3, 4}, 2.500× at L ∈ {5, 6}, and ≥ 2.000× for all L ≥ 3.
(ii) On any weighted triangle K3 with edge weights (w12 , w23 , w13 ) ∈ R3>0 ,
Φ∗1 K3 , (w12 , w23 , w13 ) =


1
min(w12 , w23 , w13 ),
2

(21)

attained respectively by c = (0, 0, 12 ) when w12 is minimal (osc = 12 ), by c = (0, 12 , 12 )
when w23 is minimal (osc = 21 ), and by c = (0, 12 , 1) when w13 is minimal (osc = 1).

5


(iii) On any unit-weighted cycle Cn (n ≥ 3) with ordering imbalance Iπ = n+ − n− ,
Φ∗1 (Cn , 1; π) =

|Iπ |
.
2

(22)

(b) (ℓ∞ exact cycle-imbalance minimax theorem.) For every graph G and ordering π,
Φ∗∞ (G; π) =

max

C simple cycle of G

|n+ (C) − n− (C)|
,
2|C|

(23)

with the convention max∅ = 0 for forests. Consequently, for every L ≥ 2,
Φ∗∞ (KL ) =

L−2
1
1
= − ,
2L
2 L

(24)

(∞)

attained by the uniform ramp ck
= (k − 1)/L. For an odd cycle C2q+1 (q ≥ 1),
2q−1
1
minπ Φ∗∞ (C2q+1 ; π) = 2(2q+1)
(alternating ordering) vs. maxπ Φ∗∞ (C2q+1 ; π) = 2(2q+1)
(cyclic
staircase).
(c) (ℓ2 Hodge projection and exact KL / Cn formulas.) The unique (up to additive constants
per component) ℓ2 -optimal potential (as in graph HodgeRank [10, 13]) satisfies the weighted
graph-Laplacian normal equations LG,w c(2) = 12 δπ , where LG,w = d∗0 W d0 and δπ (v) :=
P
P
u<v: {u,v}∈E wuv −
u>v: {u,v}∈E wuv , giving
Φ∗2 (G, w; π)2 =

1
1X
we − δπ⊤ L+
G,w δπ .
4 e∈E
4

(25)

(2)

On KL (unit weights, L ≥ 2), ck = (2k − L − 1)/(2L) coincides up to shift with c(∞) and
yields
Φ∗2 (KL , 1)2 =

(L − 1)(L − 2)
24


exact gain


3L
in ℓ22 for L ≥ 3, ∞ at L = 2 ,
L−2

(26)

while on any unit-weighted cycle Cn with imbalance Iπ , Φ∗2 (Cn , 1; π)2 = Iπ2 /(4n).
Theorem 1.4 (Open-Chain vs. Periodic-Ring Dichotomy and Lattice Partition Constants).
(a) (Open 1D chain Pm .) For an open 1D nearest-neighbor chain H = m
j=1 Hj (G = Pm ,
b1 (Pm ) = 0, m ≥ 2), every ordering π ∈ Sm satisfies D1 (cπ ) = 0 for the unique (centered)
tree potential cπ , with oscillation satisfying
P

1
m−1
≤ osc(cπ ) ≤
.
2
2

(27)

The lower bound 12 is attained if and only if π induces an alternating orientation along Pm (a
linear extension of the bipartite/brickwall partial order), giving ∥K(cπ )∥span = O(m) under
uniformly bounded bond norms supj ∥Hj ∥ = O(1), whereas the upper bound m−1
is attained
2
if and only if π is monotone (sequential staircase 1 < 2 < · · · < m or its reverse), giving
cj = ± 2j−m−1
and ∥K(cπ )∥span = O(m2 ).
4
(b) (Periodic 1D ring CN .) Closing the chain into an N -bond periodic ring (G = CN , b1 (CN ) = 1)
with equal commutator weights (we = 1) changes the cohomological behavior discontinuously:
• Under cyclic staircase ordering (1 < 2 < · · · < N ), |Iπ (CN )| = N − 2, yielding an extensive
irreducible drift Φ∗1 (CN , 1; π) = N 2−2 (only N/(N − 2)× below Φ1 (0) = N2 ), attained with
minimal oscillation osc(c) = 12 by c = (0, . . . , 0, 12 ) and simultaneously across (Φ∗1 , Φ∗∞ , Φ∗2 )
by cj = (j − 1)/N (osc = NN−1 ).
6


• Under bipartite ordering on even rings C2m , Iπ = 0 and Φ∗1 = 0 (exact cancellation).
• Under alternating ordering on odd rings C2m+1 (placing {1, 3, . . . , 2m − 1} before
{2, 4, . . . , 2m, 2m + 1}), |Iπ | = 1, reducing the drift from O(N ) to Φ∗1 = 12 (an exact N -fold
reduction).
(c) (Multi-layer commuting partitions.) If H = L
α=1 Hα is partitioned into L mutually commuting
P
Q
bond layers Hα = e∈Lα he (e−iτ Hα = e∈Lα e−iτ he ) whose quotient non-commutativity graph
is KL —as in 2D honeycomb (L = 3), 2D square (L = 4), 2D triangular and 3D cubic (L = 6),
and 4D hypercubic (L = 8) nearest-neighbor bond lattices—then Theorem 1.3 applies at the
layer level:
P

• For isotropic (equal-weight) layers, Φ∗1 (KL , 1) = 12 ⌊(L − 1)2 /4⌋ is attained with osc(c) = 12 .
• For anisotropic L = 3 layers (or a coarse 3-block sub-Hamiltonian split such as 1D J1 –J2
P
with H3 = J2 j hj,j+2 , noting that commuting 2-local gates for 1D J1 –J2 require L = 4
layers since interior sites have degree 4), Φ∗1 (K3 , w) = 12 min(w12 , w23 , w13 ) is attained with
osc(c) ∈ { 12 , 1}.
• For anisotropic L ≥ 4 layers, Φ∗1 (KL , w) is computed exactly by the linear program (19),
while the balanced Max-Cut step yields an explicit osc(c) = 12 upper bound.
P

Finally, the exponential gauge Gexp (τ ; c) = eiτ m cm Hm used in Theorem 1.1 is an analytical
device that is not directly native to a product-formula circuit unless the terms with cm ̸= 0
commute. We show that replacing Gexp by a single-step product boundary dressing (one fractional
Trotter layer of length L at each endpoint, an O(1) gate overhead independent of r)
Gprod (τ ; c) :=

1
Y

eiτ cm Hm ,

S1dress (τ, r; c) := Gprod (τ ; c) S1 (τ )r Gprod (τ ; c)∗

(28)

m=L

preserves the exact bulk reduction with only an O(t2 /r2 ) non-accumulating endpoint defect.
Theorem 1.5 (Single-Step Product Boundary Dressing). For every H =
r ∈ Z≥1 (τ = t/r), and every gauge c ∈ RL :

k=1 Hk , every t > 0,

PL

(a) (Non-perturbative dressed error bound.) The boundary-dressed circuit (28) obeys
S1dress (τ, r; c) − e−itH ≤

t2
t3
t2 X
D1 (c) + 2 α3 (H, c) + 2
|cj ck | ∥[Hj , Hk ]∥.
r
r
r 1≤j<k≤L

(29)

(b) (Second-order scaling upgrade on forests and bipartite graphs.) Whenever D1 (c) = 0—in
particular for every ordering of an open 1D chain or tree (including sequential staircases)
and for bipartite orderings of any 2-colorable graph—prepending Gprod (τ ; c)∗ and appending
Gprod (τ ; c) eliminates both the O(t/r) boundary error and the O(t2 /r) bulk error, upgrading
S1 (τ )r to O(t3 /r2 +t2 /r2 ) scaling in r. On a length-m sequential staircase, because |cj | = O(m),
P
the prefactors scale as α3 (H, cstair ) = O(m2 ) and j<k |cj ck |wjk = O(m3 ) (compared to O(m)
and 0 on brickwall), so the dressed staircase bound improves upon Childs’s O(mt2 /r) bound
for r ≫ mt + m2 while carrying a larger m-prefactor than brickwall.
(c) (Exact bipartite specialization.) If G is bipartite (V = V1 ⊔ V2 ordered V1 < V2 ) and c|V1 = 0,
c|V2 = 12 , then every pair (j, k) with cj ck =
̸ 0 commutes ([Hj , Hk ] = 0), so the last term
in (29) vanishes identically, Gprod (τ ; c) = Gexp (τ ; c), and S1dress (τ, r; c) = S2rev (τ )r recovers
Layden’s identity (3).
Remark 1.6 (Scope, System-Size Prefactors, and Companion Verification). Three scope boundaries
deserve explicit emphasis. First, Theorem 1.2(a)–(b) characterizes vanishing of the bulk drift
7


under linear gauges K(c) = L
m=1 cm Hm in the graph Lie algebra LG ; in a specific Hilbertspace representation, additional algebraic identities or nonlinear generators K ∈
/ span{Hm }
can further reduce D1 , though Theorem 1.2(c) proves that on K3 the su(2) spectral shift is
irreducible under all unitary conjugations and is already globally minimized over R3 by our
linear gauge c∗ . Second, on non-bipartite or high-oscillation orderings (such as sequential 1D
staircases with osc(c) = O(m)), eliminating or reducing O(1/r) drift comes with larger systemsize prefactors in α3 (H, c) and the product-dressing defect; moreover, Gprod (τ ; c) is directly
a product of commuting 2-local gates only when each Hm with cm ̸= 0 consists of mutually
commuting local terms. Third, all operator-norm, Hilbert-space, complex-exponential, and linearprogramming proofs in Sections 2–5 are established analytically in this manuscript; our companion
pure-Init Lean 4.36.0 module (lean/TrotterCohomology/CoreAlgebra.lean) formally machinechecks 36 discrete, combinatorial, and cleared-denominator integer theorems (summarized in
Appendix A) strictly within the axioms propext and Quot.sound, complemented by AST-audited
zero-float SymPy scripts, 75-digit mpmath.iv interval certificates, and IEEE-754 spin-chain exact
diagonalization.
P

2

Proof of Theorem 1.1: Spectral-Arc Bound and Duhamel Splitting

We begin with the sharp unitary-arc commutator bound (Theorem 1.1(a)), which relies on an
elementary numerical-range sector argument related to multiplicative eigenvalue-angle inequalities
for unitary products [2, 8].
Proof of Theorem 1.1(a). Let ∆ := ∥A∥span = λmax (A) − λmin (A) ≥ 0. If ∆ ≥ π, then
min(π/2, ∆/2) = π/2 and the right-hand side of (6) equals 2, while ∥[eiA , V ]∥ = ∥eiA V e−iA − V ∥ ≤
∥eiA V e−iA ∥ + ∥V ∥ = 2 by the triangle inequality and unitary invariance.
Assume now that ∆ < π, and set λ0 := 12 (λmax (A) + λmin (A)), Ã := A − λ0 I, and α := ∆/2 ∈
[0, π/2). Since eiA = eiλ0 eiÃ , we have eiA V e−iA − V = eiÃ V e−iÃ − V , and multiplying on the right
by V ∗ preserves the operator norm:
[eiA , V ] = ∥W − I∥,

W := U1 U2 ,

U1 := eiÃ ,

U2 := V e−iÃ V ∗ .

(30)

Since W is unitary on the finite-dimensional space H, ∥W − I∥ = maxeiϕ ∈σ(W ) |eiϕ − 1| =
maxϕ 2 sin(|ϕ|/2) with ϕ ∈ (−π, π]. Pick a unit eigenvector ψ ∈ H with W ψ = eiϕ ψ. Then
U2 ψ = eiϕ U1∗ ψ, and taking the inner product with ψ yields
⟨ψ|U2 |ψ⟩ = eiϕ ⟨ψ|U1∗ |ψ⟩.

(31)

Both U1∗ = e−iÃ and U2 = V e−iÃ V ∗ are unitary with every eigenvalue eiθj satisfying θj ∈ [−α, α] ⊂
P
(−π/2, π/2). For any probability weights pj ≥ 0 ( j pj = 1) and angles θj ∈ [−α, α], the complex
P
number z = j pj eiθj satisfies
Re(z) =

X

pj cos θj ≥ cos α > 0,

j

and since sin α cos θj − | sin θj | cos α = sin(α − |θj |) ≥ 0, we have | Im(z)| ≤ j pj | sin θj | ≤
tan α · Re(z). Hence both z1 := ⟨ψ|U1∗ |ψ⟩ and z2 := ⟨ψ|U2 |ψ⟩ are nonzero and lie in the closed
sector {reiβ : r > 0, |β| ≤ α}. Writing z1 = r1 eiβ1 and z2 = r2 eiβ2 with |β1 |, |β2 | ≤ α < π/2,
equation (31) implies r2 = r1 and ϕ ≡ β2 − β1 (mod 2π). Because |β2 − β1 | ≤ 2α = ∆ < π
and ϕ ∈ (−π, π], there is no 2π wrap-around: ϕ = β2 − β1 , whence |ϕ| ≤ ∆. Consequently
|eiϕ − 1| = 2 sin(|ϕ|/2) ≤ 2 sin(∆/2), establishing (6).
Finally, on C2 with A = ∆
2 σz (∥A∥span = ∆ ∈ [0, π]) and V = σx , direct computation gives
0
ei∆ −1 
iA
−iA
e σx e
−σx = e−i∆ −1 0 , whose singular values both equal |ei∆ −1| = 2 sin(∆/2), achieving
exact equality.
P

8


We now prove the non-perturbative Duhamel bulk–boundary bound (Theorem 1.1(b)–(c)).
Proof of Theorem 1.1(b)–(c). Fix c ∈ RL and abbreviate K := K(c), U (s) := Se1 (s; c) =
eisK S1 (s)e−isK , and Vk (s) := eisH1 · · · eisHk−1 for k = 1, . . . , L (with V1 (s) = I). Differentiating
S1 (s) = e−isHL · · · e−isH1 gives
S1′ (s) =

L
X

e−isHL · · · e−isHk+1 (−iHk )e−isHk · · · e−isH1 = S1 (s)

k=1

L
X

Vk (s)(−iHk )Vk (s)∗ ,

k=1

using eisHk Hk e−isHk = Hk . Differentiating U (s) = eisK S1 (s)e−isK yields
U ′ (s) = iKeisK S1 (s)e−isK + eisK S1′ (s)e−isK − iU (s)K,
and multiplying on the left by U (s)∗ = eisK S1 (s)∗ e−isK gives


U (s)∗ U ′ (s) = eisK iS1 (s)∗ KS1 (s) − i

L
X


Vk (s)Hk Vk (s)∗ e−isK − iK.

k=1

Adding iH = eisK (ie−isK HeisK )e−isK to U (s)∗ U ′ (s), noting that i L
k=1 Hk − iH = 0 and
eisK (−iK)e−isK = −iK, and multiplying on the left by U (s) and on the right by eisH , we obtain
the exact identity
P


d
U (s)eisH = U (s) U (s)∗ U ′ (s) + iH eisH = U (s) eisK E(s) e−isK eisH ,
ds

(32)

where the generator defect E(s) decomposes into three exact operator differences:


L
X

}

k=1

E(s) := i S1 (s)∗ KS1 (s) − K −i
|

{z

E (1) (s)

Vk (s)Hk Vk (s)∗ − Hk +i e−isK HeisK − H .


{z

|

|

{z

}

E (3) (s)

}

E (2) (s)

(33)


For anyR Hermitian A, operator X, and s ≥ 0, the fundamental theorem of calculus gives AdeisA (X)−
X = i 0s AdeiuA ([A, X]) du, where AdW (X) := W XW ∗ . We telescope each piece of (33):
1. Setting Wk (s) := eisH1 · · · eisHk (W0 = I, WL = S1 (s)∗ , Wk−1 = Vk (s)),
E

(1)

(s) = i

L
X

∗

Vk (s) AdeisHk (K) − K Vk (s) = −


k=1

L Z s
X
k=1 0

AdVk (s)eiuHk ([Hk , K]) du.

Extracting the constant integrand gives − L
k=1 s[Hk , K] = +s[K, H], plus a remainder whose
norm is bounded by telescoping AdVk (s)eiuHk (X) − X:
P

E

(1)

(s) − s[K, H] ≤

L Z s
X
k=1 0

u [Hk , [Hk , K]] + s

k−1
X

[Hℓ , [Hk , K]]

L−1
XZ s
j=1

0

E

(s) + s

X
j<k

[Hk , Hj ] ≤

0

k=1

Pk−1
j=1

=

j

j=1 [Hj , H>j ] = −s

PL−1

L−1
X Z s
j=1

PL

AdV (s)eiuHj ([Hj , H>j ]) du.

Extracting the constant integrand gives +s
remainder bounded by
(2)

du.

ℓ=1

2. Telescoping Vk (s) = Wk−1 (s) across j = 1, . . . , k − 1 and interchanging
PL−1 PL
PL
k=j+1 (with H>j =
k=j+1 Hk ),
j=1
E (2) (s) = +


u [Hj , [Hj , H>j ]] + s

j−1
X
ℓ=1

9

1≤j<k≤L [Hk , Hj ], plus a

P

[Hℓ , [Hj , H>j ]]


du.


3. Directly applying the fundamental theorem of calculus to e−isK HeisK − H,
E

(3)

(s) =

Z s
0

Ade−iuK ([K, H]) du,

(3)

E

(s) − s[K, H] ≤

Z s
0

u [K, [K, H]] du.

Adding the three constant-integrand terms yields
s[K, H] − s


[Hk , Hj ] + s[K, H] = 2s [K, H] −

X

1≤j<k≤L


1 X
[Hk , Hj ] = −2s D1 (c).
2 1≤j<k≤L

Integrating
(32) from s = R0 to
τ and using unitary invariance of ∥ · ∥ together with
Rτ Rs
R
3 /6, and τ s s du ds = τ 3 /3, we obtain the single-step bound
u
du
ds
=
τ
0 0
0 0
Se1 (τ ; c) − e−iτ H = U (τ )eiτ H − I ≤

Z τ
0

Rτ

0 2s ds = τ

∥E(s)∥ ds ≤ τ 2 D1 (c) + τ 3 α3 (H, c).

2,

(34)

Applying the standard r-step unitary telescoping inequality ∥U r − V r ∥ ≤ r∥U − V ∥ with τ = t/r
yields (7). Writing
S1 (τ )r − e−itH = Gexp (τ ; c)∗ Se1 (τ ; c)r − e−itH Gexp (τ ; c) + Gexp (τ ; c)∗ e−itH Gexp (τ ; c) − e−itH ,
(35)
applying the triangle inequality, unitary invariance, (7), and Theorem 1.1(a) with A = −τ K(c)
and V = e−itH gives (8).
For part (c), since S1 (τ ) and Se1 (τ ; c) = Gexp (τ ; c)S1 (τ )Gexp (τ ; c)∗ are unitarily similar,
σ(S1 (τ )) = σ(Se1 (τ ; c)). For any two normal (in particular, unitary) operators U, V on H and any
unit eigenvector U ψ = λψ, the spectral theorem for V implies


dist(λ, σ(V )) = min |λ − µ| ≤ ∥(V − λI)ψ∥ = ∥(V − U )ψ∥ ≤ ∥U − V ∥.
µ∈σ(V )

Swapping U and V gives dH (σ(U ), σ(V )) ≤ ∥U − V ∥; substituting U = Se1 (τ ; c), V = e−iτ H ,
and (34) proves (9).

3

Proof of Theorem 1.2: Graph Cohomology and su(2) Realization
d

0
Recall the cochain complex 0 → C 0 (G; R) −→
C 1 (G; R) → 0 on the oriented graph G = (V, E) [5,
13], where C 0 (G; R) ∼
= RL consists of vertex potentials c, C 1 (G; R) ∼
= R|E| consists of antisymmetric
edge functions η(j → k) = −η(k → j), (d0 c)(j → k) = ck − cj , and the first cohomology group
is H 1 (G; R) = C 1 (G; R)/ im(d0 ). Its Euclidean adjoint d∗0 : C 1 (G; R) → C 0 (G; R) (defined
P
by ⟨d0 c, f ⟩ = ⟨c, d∗0 f ⟩) is the signed incidence operator (d∗0 f )(v) = j<v: {j,v}∈E f (j → v) −
P
∗
k>v: {v,k}∈E f (v → k), whose kernel ker(d0 ) is the cycle space spanned by signed indicator vectors
χC ∈ {−1, 0, +1}E of simple cycles C ⊂ G, of dimension b1 (G) = |E| − |V | + κ0 (G) (where κ0 (G)
is the number of connected components).

Proof of Theorem 1.2. Part (a). In the free Lie algebra L(x1 , . . . , xL ), the degree-2 homogeneous
component L(2) is naturally isomorphic to Λ2 (RL ) with basis {[xk , xj ] : 1 ≤ j < k ≤ L}. Because
the defining ideal of the graph Lie algebra LG is generated by the homogeneous quadratic elements
{[xj , xk ] : {j, k} ∈
/ E}, its degree-2 component is the quotient of L(2) by span{[xk , xj ] : {j, k} ∈
/ E},
which therefore has basis {[xk , xj ] : {j, k} ∈ E, j < k}. Consequently,
D1free (c) =

X 1
{j,k}∈E
j<k

2


− (ck − cj ) [xk , xj ] = 0

⇐⇒ ck − cj =

(2)

in LG

1
for all {j, k} ∈ E (j < k) ⇐⇒ ωπ = d0 c.
2
10


By the fundamental theorem of finite-dimensional linear algebra, ωπ ∈ im(d0 ) = (ker d∗0 )⊥ if
and only if ⟨ωπ , χC ⟩ = 0 for every simple cycle C of G. For any simple cycle C traversed in
a fixed orientation with n+ (C) edges agreeing with π and n− (C) edges opposing π, we have
⟨ωπ , χC ⟩ = 12 (n+ (C) − n− (C)) = 12 Iπ (C), proving (10).
Part (b). (i) If G is a forest, b1 (G) = 0 and ker(d∗0 ) = {0}, so im(d0 ) = C 1 (G; R) and [ωπ ] = 0
for every π ∈ SL . On each connected component (tree) T , fixing a root r0 ∈ T determines cπ (v) =
P
cπ (r0 ) + e∈Pr →v ωπ (e) uniquely up to cπ (r0 ), and for any u, v ∈ T , cπ (v) − cπ (u) = 12 netπ (Pu→v ),
0
giving the exact oscillation formula osc(cπ |T ) = 12 maxu,v∈T |netπ (Pu→v )|.
(ii) If G is bipartite with bipartition V = V1 ⊔ V2 (every edge connects V1 and V2 ), any ordering
π placing all vertices of V1 before all vertices of V2 directs every edge from V1 to V2 . Setting
c|V1 = 0 and c|V2 = 12 yields ck − cj = 12 on every edge with osc(c) = 12 (minimal possible whenever
E ̸= ∅, since every edge enforces |ck − cj | = 12 ). Conversely, on an even cycle C2q with cyclic
ordering 1 < 2 < · · · < 2q, traversing 1 → 2 → · · · → 2q → 1 has n+ = 2q − 1 and n− = 1, so
Iπ (C2q ) = 2q − 2 > 0 for q ≥ 2 and [ωπ ] ̸= 0.
(iii) By a standard graph-theoretic characterization, every non-bipartite graph (χ(G) ≥ 3)
contains a simple odd cycle C2q+1 (q ≥ 1). For every ordering π ∈ SL , n+ (C2q+1 ) + n− (C2q+1 ) =
2q + 1, so Iπ (C2q+1 ) = 2n+ (C2q+1 ) − (2q + 1) is an odd integer and therefore nonzero; hence
⟨ωπ , χC2q+1 ⟩ ∈ Z + 12 and [ωπ ] ̸= 0 ∈ H 1 (G; R).
q

Part (c). (i) For H = λ1 X + λ2 Y + λ3 Z (λ1 , λ2 , λ3 > 0, E = λ21 + λ22 + λ23 ), since
X 2 = Y 2 = Z 2 = I, we have e−iτ λ1 X = cos(τ λ1 )I − i sin(τ λ1 )X and analogously for Y, Z.
Expanding S1 (τ ) = e−iτ λ3 Z e−iτ λ2 Y e−iτ λ1 X and using Tr(X) = Tr(Y ) = Tr(Z) = Tr(XY ) =
Tr(Y Z) = Tr(ZX) = 0 together with ZY X = (−iX)X = −iI and (−i)3 (−i) = +1, we obtain

1
Tr S1 (τ ) = cos(τ λ1 ) cos(τ λ2 ) cos(τ λ3 ) + sin(τ λ1 ) sin(τ λ2 ) sin(τ λ3 ).
2

Since S1 (τ ) ∈ SU(2), its eigenvalues are e±iτ Eeff (τ ) with Eeff (τ ) ∈ [0, π/τ ], so 12 Tr(S1 (τ )) =
cos(τ Eeff (τ )), proving (11). Expanding (11) as τ → 0+ gives
cos τ Eeff (τ ) = 1 −


τ2 
2λ1 λ2 λ3
τ2 2
2
(λ1 + λ22 + λ23 ) + τ 3 λ1 λ2 λ3 + O(τ 4 ) = 1 − E 2 1 −
τ
+
O(τ
)
.
2
2
E2
2

Matching with 1 − τ2 Eeff (τ )2 + O(τ 4 ) yields Eeff (τ )2 = E 2 − 2λ1 λ2 λ3 τ + O(τ 2 ), and taking square roots gives (12). For any fixed t > 0 and any unitary W (linear or nonlinear),
W S1 (t/r)r W ∗ has eigenvalues e±itEeff (t/r) , whereas e−itH has eigenvalues e±itE . Setting δr :=
2
t(E − Eeff (t/r)) = λ1 λE2 λ3 tr + O(t3 /r2 ) > 0, the distance from eitEeff (t/r) = ei(tE−δr ) to {eitE , e−itE }
equals min(2 sin(δr /2), 2| sin(tE − δr /2)|). Whether tE ∈ πZ (where both arguments coincide) or
tE ∈
/ πZ (where | sin(tE)| > 0), for all sufficiently large r this minimum equals 2 sin(δr /2), so by
the normal-matrix Hausdorff spectral bound
∗

W S1 (t/r) W − e
r

−itH

≥ dH σ(S1 (t/r) ), σ(e
r

λ1 λ2 λ3 t2
t3
) = 2 sin(δr /2) =
+O 2
E
r
r

−itH 

!

,

proving an irreducible O(t2 /r) unitary error that no unitary conjugation can eliminate.
(ii) Using [Y, X] = −2iZ, [Z, X] = +2iY , and [Z, Y ] = −2iX, the gauge-reduced drift (4) for
c = (0, c2 , c3 ) is
D1 (c) = −2i

h 1

2


− (c3 − c2 ) λ2 λ3 X + c3 −

λ2 +λ2 λ2 +2λ2 +λ2 

1

i
1
λ1 λ3 Y +
− c2 λ1 λ2 Z .
2
2

λ2

λ2

λ2

1
2
1
2
3
Substituting c∗ = 0, 2E
gives 12 − c∗2 = 2E32 , c∗3 − 12 = 2E22 , and 12 − (c∗3 − c∗2 ) = 2E12 ,
2 ,
2E 2
whence
λ1 λ2 λ3
iλ1 λ2 λ3
D1 (c∗ ) = −2i ·
(λ1 X + λ2 Y + λ3 Z) = −
H.
2
2E
E2

11


Since ∥H∥ = E, we obtain ∥D1 (c∗ )∥ = λ1 λ2 λ3 /E, proving the identity in (14). Moreover, for every
c ∈ R3 and sufficiently small τ > 0 (so τ E, τ Eeff (τ ) < π/2), Theorem 1.1(c) and (12) imply

λ1 λ2 λ3 2
τ + O(τ 3 ) = eiτ Eeff (τ ) − eiτ E = dH σ(S1 (τ )), σ(e−iτ H ) ≤ τ 2 ∥D1 (c)∥ + τ 3 α3 (H, c);
E

dividing by τ 2 and letting τ → 0+ yields ∥D1 (c)∥ ≥ λ1 λ2 λ3 /E = ∥D1 (c∗ )∥, establishing global R3 optimality in (14). At λ1 = λ2 = λ3 = 1, the standard Childs constant is 12 (∥[X, Y ]∥ + ∥[Y, Z]∥ +
√
√
∗
∥[Z,
√ X]∥) = 3, whereas ∥D1 (c )∥ = 1/ 3, yielding the exact improvement ratio 3/(1/ 3) =
3 3.

4

Proof of Theorem 1.3: Exact ℓ1 , ℓ∞ , and ℓ2 Linear-Gauge Constants

4.1

Part (a): ℓ1 Circulation Duality, Exact KL Toeplitz Proof, and Weighted
K3

Proof of Theorem 1.3(a). General LP circulation duality (19). Introducing nonnegative slack
variables ue , ve ≥ 0 for each oriented edge e = (j → k) ∈ E with 12 − (ck − cj ) = ue − ve , the
minimization (15) is the linear program
min

X

c∈RL , u,v≥0

we (ue + ve )

subject to

d0 c + u − v = ωπ .

e∈E

This primal LP is feasible (c = 0, u = ωπ , v = 0) and bounded below by 0. Associating dual
variables f ∈ C 1 (G; R) to the equality constraint d0 c + u − v = ωπ , the dual LP [17] maximizes
P
⟨ωπ , f ⟩ = 12 e∈E f (e) subject to d∗0 f = 0 (stationarity in c) and −we ≤ f (e) ≤ we for all e ∈ E
(stationarity in ue , ve ≥ 0). Strong LP duality yields (19).
(i) Exact Φ∗1 (KL , 1) via constructive Toeplitz circulation. Let L ≥ 2, p := ⌊L/2⌋, and
q := ⌈L/2⌉ = L − p. Partition V = {1, . . . , L} into A = {1, . . . , p} and B = {p + 1, . . . , L}. For
the primal upper bound, set ck = 0 for k ∈ A and ck = 12 for k ∈ B. Every edge (a, b) ∈ A × B
has cb − ca = 12 and contributes 0, while every internal edge inside A or B has ck − cj = 0 and
contributes 12 , giving
1
Φ∗1 (KL , 1) ≤

2

!

!!

p
q
+
2
2

1 (L − 1)2
=
,
2
4
$

%

(36)

m
where the elementary identity p2 + 2q = ⌊(L − 1)2 /4⌋ holds directly for both L = 2m ( m
2 + 2 =
m
m+1
2
2
2
m(m − 1) = ⌊(2m − 1) /4⌋) and L = 2m + 1 ( 2 + 2 = m = (2m) /4).
For the matching dual lower bound, define an explicit integer edge flow f ∗ ∈ {−1, 0, +1}E on
edges (j → k) (1 ≤ j < k ≤ L) by:


• f ∗ (j → k) := +1 for all internal edges (1 ≤ j < k ≤ p or p < j < k ≤ L);
• across the cut A × B (a ∈ {1, . . . , p} and b = p + b′ with b′ ∈ {1, . . . , q}),
sgn(a − b′ ) ∈ {−1, 0, +1}
+1 if a ≥ b′ , −1 if a < b′

(
∗

′

f (a → p+b ) :=

if L = 2m is even (p = q = m),
(37)
if L = 2m + 1 is odd (p = m, q = m + 1).

Clearly |f ∗ (e)| ≤ 1 on every edge. We check flow conservation (d∗0 f ∗ )(v) =
P
∗
k>v f (v → k) = 0 at every vertex v:

P

j<v f

∗ (j → v) −

• Inside A, vertex a ∈ {1, . . . , p} has internal net inflow (a − 1) − (p − a) = 2a − p − 1, while
P
cross-cut edges (a → p + b′ ) leave a and contribute − qb′ =1 f ∗ (a → p + b′ ). If L = 2m, the
P
Toeplitz row sum is m
sgn(a − b′ ) = (a − 1) − (m − a) = 2a − m − 1 = 2a − p − 1; if
b′ =1 P
∗
′
L = 2m + 1, the row sum is m+1
b′ =1 f (a → m + b ) = a − (m + 1 − a) = 2a − m − 1 = 2a − p − 1.
∗
∗
Thus (d0 f )(a) = (2a − p − 1) − (2a − p − 1) = 0.
12


• Inside B, vertex b = p + b′ (b′ ∈ {1, . . . , q}) has internal net inflow (b′ − 1) − (q − b′ ) = 2b′ − q − 1,
P
while cross-cut edges (a → p + b′ ) enter b and contribute + pa=1 f ∗ (a → p + b′ ). If L = 2m,
Pm
Pm
′
′
′
′
′
∗
a=1 sgn(a−b ) = (m−b )−(b −1) = m+1−2b = q +1−2b ; if L = 2m+1,
a=1 f (a → m+
′
′
′
′
′
∗
∗
′
b ) = (m+1−b )−(b −1) = m+2−2b = q+1−2b . Thus (d0 f )(b) = (2b −q−1)+(q+1−2b′ ) = 0.
Hence f ∗ ∈ ker(d∗0 ) is dual-feasible. Moreover, the total cross-cut sum is
1
1X ∗
f (e) =
2 e∈E
2

!

!

p
q
+
+0
2
2

!

Pp

a=1 (2a − p − 1) = 0, so

1 (L − 1)2
,
=
2
4
$

%

matching (36) and proving (20).
(ii) Weighted K3 and (iii) Cycle Cn . On any graph with b1 (G) = 1 (a single simple cycle
C with unit cycle vector χC ∈ {−1, 0, +1}E ), ker(d∗0 ) = R χC . On weighted K3 (1 < 2 < 3),
χK3 = (+1, +1, −1) on edges ((1, 2), (2, 3), (1, 3)) satisfies d∗0 χK3 = 0; feasibility |t| ≤ we for all
three edges is |t| ≤ min(w12 , w23 , w13 ), and the dual objective is 12 (t + t − t) = 12 t, yielding (21)
(attained by c = (0, 0, 12 ), (0, 12 , 21 ), and (0, 12 , 1) according to whether w12 , w23 , or w13 is minimal).
On unit-weighted Cn , |t| ≤ 1 and ⟨ωπ , tχCn ⟩ = 12 tIπ , whose maximum over t ∈ [−1, 1] is |Iπ |/2,
proving (22).

4.2

Part (b): ℓ∞ Cycle-Imbalance Minimax Theorem

Proof of Theorem 1.3(b). Fix µ ≥ 0. A potential c ∈ RL satisfies | 12 − (ck − cj )| ≤ µ on every
oriented edge e = (j → k) ∈ E if and only if it satisfies the system of difference constraints
ck − cj ≤

1
+µ
2

and

1
cj − ck ≤ − + µ
2

∀(j → k) ∈ E.

(38)

⃗ µ with vertex set V and, for each e = (j → k) ∈ E, a forward
Form the bidirected auxiliary graph G
1
arc (j → k) of weight ℓµ (j → k) := 2 +µ and a backward arc (k → j) of weight ℓµ (k → j) := − 12 +µ.
By the classical shortest-path feasibility theorem for difference constraints [11, 1] (proved directly
⃗ µ has no negative directed
by adding a super-source s0 with zero-weight arcs to every v ∈ V : if G
cycle, setting cv to the minimum directed walk weight from s0 to v satisfies (38); conversely,
summing (38) along any directed cycle W forces ℓµ (W ) ≥ 0), the system (38) has a solution c ∈ RL
⃗ µ has nonnegative total weight ℓµ (W ) ≥ 0.
if and only if every directed simple cycle W in G
1
Every 2-cycle j → k → j has weight ( 2 + µ) + (− 12 + µ) = 2µ ≥ 0. Every simple directed cycle
W of length |W | ≥ 3 corresponds to a traversal of a simple undirected cycle C of G, using n+ (C)
forward arcs and n− (C) backward arcs (or, for the reverse traversal, n− (C) forward and n+ (C)
backward arcs). Its total weight is
ℓµ (W ) =

n+ (C) − n− (C)
+ µ|C|,
2

+ (C)
and for the reverse traversal ℓµ (W rev ) = n− (C)−n
+ µ|C|. Both are nonnegative if and only if
2
µ ≥ |n+ (C) − n− (C)|/(2|C|). Taking the maximum over all simple cycles C of G gives (23).
On KL (L ≥ 2), because π is acyclic, every simple cycle C of length k ∈ {3, . . . , L} contains
at least one forward edge and at least one backward edge, so |n+ (C) − n− (C)| ≤ k − 2, whence
|n+ (C)−n− (C)|
L−2
≤ k−2
2k
2k ≤ 2L . Equality is attained by the Hamiltonian cycle 1 → 2 → · · · → L → 1

(∞)

(n+ = L − 1, n− = 1), yielding (24). Explicitly, ck
(∞)
(∞)
[1/L, (L − 1)/L], so | 12 − (ck − cj )| ≤ L−2
2L .

(∞)

= (k − 1)/L satisfies ck

(∞)

− cj

= (k − j)/L ∈

For an odd cycle C2q+1 , |Iπ (C2q+1 )| is an odd
integer in {1, 3, . . . , 2q − 1}, attaining 1 under the alternating ordering (1 < 3 < · · · < 2q − 1 <
2 < 4 < · · · < 2q < 2q + 1, where n+ = q + 1, n− = q) and 2q − 1 under the cyclic staircase
(1 < · · · < 2q + 1).

13


4.3

Part (c): ℓ2 Hodge Harmonic Projection

Proof of Theorem 1.3(c). Let W = diag(we )e∈E be the positive diagonal edge-weight matrix. The
weighted ℓ22 objective F (c) := ⟨ωπ − d0 c, W (ωπ − d0 c)⟩ is convex quadratic in c, so its global
minimizers satisfy the normal equations
d∗0 W d0 c(2) = d∗0 W ωπ .
Here LG,w := d∗0 W d0 is the weighted graph Laplacian of G, and since (d0 c)(j → k) = ck − cj has
incidence entry +1 at k and −1 at j,
(d∗0 W ωπ )(v) =

X
X
1
1
1
wuv −
wuv = δπ (v)
2 u<v: {u,v}∈E
2 u>v: {u,v}∈E
2

is half the weighted in-degree minus out-degree at vertex v. Since δπ ⊥ ker(LG,w ), setting
c(2) = 21 L+
G,w δπ yields
Φ∗2 (G, w; π)2 = ⟨ωπ , W ωπ ⟩ − ⟨c(2) , LG,w c(2) ⟩ =

1
1X
we − δπ⊤ L+
G,w δπ ,
4 e∈E
4

proving (25).
On unit-weighted KL (L ≥ 2), LKL = LI − 11⊤ acts as multiplication by L on 1⊥ , and
(2)
δπ (k) = (k − 1) − (L − k) = 2k − L − 1 ∈ 1⊥ (for k = 1, . . . , L). Thus ck = 2k−L−1
satisfies
2L
(2)

(2)

ck − cj
gives

= (k − j)/L. Grouping pairs by d = k − j ∈ {1, . . . , L − 1} (each occurring L − d times)

Φ∗2 (KL , 1)2 =

L−1
X

1

d=1

2

(L−d)

−

2

d 2 L(L − 1) 1 L(L2 − 1) 1 L2 (L2 − 1)
(L − 1)(L − 2)
=
− ·
+ 2·
=
,
L
8
L
6
L
12
24
2

2

L(L −1)
L (L −1)
2
using L−1
and L−1
, proving (26). Finally, on any unitd=1 (L − d)d =
d=1 (L − d)d =
6
12
√
weighted cycle Cn , ker(d∗0 ) is 1-dimensional and spanned by the unit vector uC := χC / n; hence the
orthogonal projection of ωπ onto ker(d∗0 ) has squared norm |⟨ωπ , uC ⟩|2 = ( 12 Iπ )2 /n = Iπ2 /(4n).

P

5

P

Proofs of Theorems 1.4 and 1.5: Lattice Dichotomy and SingleStep Product Dressing

Proof of Theorem 1.4. (a) On the path Pm (edges {j, j + 1}, j = 1, . . . , m − 1), Theorem 1.2(b)(i)
yields a unique centered potential cπ obeying cπ (j + 1) − cπ (j) = + 12 if π −1 (j) < π −1 (j + 1) and − 12
otherwise. Since m ≥ 2, adjacent vertices differ by ± 12 , so osc(cπ ) ≥ 12 , with equality if and only if
the step signs strictly alternate (+, −, +, −, . . . or −, +, −, +, . . . ), i.e., π induces an alternating
orientation along Pm (a linear extension of the bipartite/brickwall partial order). At the opposite
extreme, summing m − 1 steps of magnitude 12 gives osc(cπ ) ≤ m−1
2 , with equality if and only if all
m − 1 signs coincide (sequential staircase 1 < 2 < · · · < m or its reverse), where cj = ± 2j−m−1
.
4
∗
(b) On the periodic ring CN with unit weights we = 1, Theorem 1.3(a)(iii) gives Φ1 (CN , 1; π) =
|Iπ |/2. Under cyclic staircase ordering 1 < 2 < · · · < N , edges (1, 2), . . . , (N −1, N ) are forward and
(1, N ) is backward along 1 → 2 → · · · → N → 1, so |Iπ | = N − 2 and Φ∗1 = N 2−2 ; c = (0, . . . , 0, 12 )
achieves Φ1 (c) = (N − 2) · 12 with minimal osc(c) = 12 , whereas cj = (j − 1)/N achieves Φ∗1 ,
−2
Φ∗∞ = N2N
, and Φ∗2 = 2N√−2
simultaneously with osc(c) = NN−1 . On even rings C2m , bipartite
N
ordering puts odd bonds before even bonds, giving n+ = n− = m and Φ∗1 = 0. On odd rings
C2m+1 , placing odd-indexed bonds {1, 3, . . . , 2m − 1} before {2, 4, . . . , 2m, 2m + 1} orients edges
(1, 2), (3, 4), . . . , (2m−1, 2m) and (2m, 2m+1) forward (m+1 edges) and (2, 3), . . . , (2m−2, 2m−1)
and (1, 2m + 1) backward (m edges), giving |Iπ | = 1 and Φ∗1 = 12 (a (2m + 1)-fold reduction relative
to 2m+1
2 ).
14


(c) Grouping mutually commuting terms into L Hermitian layer operators Hα = e∈Lα he
Q
P
preserves e−iτ Hα = e∈Lα e−iτ he identically and yields an L-term decomposition H = L
α=1 Hα
whose quotient non-commutativity graph on {1, . . . , L} is KL for the listed lattice partitions.
Applying Theorem 1.3(a)(i) gives the isotropic formula with osc(c) = 12 , Theorem 1.3(a)(ii) gives
the anisotropic L = 3 formula with osc(c) ∈ { 12 , 1} (applying equally to any coarse 3-block
sub-Hamiltonian split such as 1D J1 –J2 ), and the LP (19) gives exact weighted constants for
L ≥ 4.
P

Proof of Theorem 1.5. (a) Let Gexp := Gexp (τ ; c) = eiτ K(c) , Gprod := Gprod (τ ; c) =
and W := Gprod G∗exp . By definition,

Q1

m=L e

iτ cm Hm ,

S1dress (τ, r; c) = Gprod S1 (τ )r G∗prod = W Se1 (τ ; c)r W ∗ .
Writing S1dress (τ, r; c) − e−itH = W Se1 (τ ; c)r W ∗ − Se1 (τ ; c)r + Se1 (τ ; c)r − e−itH , the first term
satisfies


W XW ∗ − X = (W − I)XW ∗ + X(W ∗ − I) ≤ 2∥W − I∥ = 2 Gprod (τ ; c) − Gexp (τ ; c)
for any unitary X = Se1 (τ ; c)r . Because Gprod (τ ; c) =

Q1
e−iτ (−cm Hm ) is literally a singlePm=L
L

step first-order Lie–Trotter formula for Gexp (τ ; c) = e−iτ m=1 (−cm Hm ) , the standard single-step
commutator bound of Childs–Su–Tran–Wiebe–Zhu [4] gives
Gprod (τ ; c) − Gexp (τ ; c) ≤

τ2 X
τ2 X
[−cj Hj , −ck Hk ] =
|cj ck | ∥[Hj , Hk ]∥.
2 1≤j<k≤L
2 1≤j<k≤L

Multiplying by 2 and combining with Theorem 1.1(b), eq. (7), with τ = t/r yields (29).
(b)–(c) Part (b) is immediate from (29) when D1 (c) = 0. For part (c), when V = V1 ⊔ V2
(V1 < V2 ) and c|V1 = 0, c|V2 = 12 , every pairP(j, k) with cj ck ̸= 0 lies inside V2 ×V2 , where [Hj , Hk ] = 0
iτ

by bipartiteness; hence Gprod (τ ; c) = e 2

k∈V2

Hk

= Gexp (τ ; c) and S1dress (τ, r; c) = S2rev (τ )r .

Remark 5.1 (Symmetric Two-Half-Step Dressing). Replacing Gprod (τ ; c) by the symmetric product
Q
τ
i τ cm Hm Q1
Gsym (τ ; c) := ( L
)( m=L ei 2 cm Hm ) cancels the O(τ 2 ) product-gauge defect completely
m=1 e 2
(at constant O(1) gate overhead independent of r), improving the last term of (29) from O(t2 /r2 )
to O(t3 /r3 ) via the second-order Strang bound of [4].

6

Certified Tables and Quantum Many-Body Benchmarks

All analytical constants in Tables 1–2 are certified via exact zero-float SymPy/rational arithmetic
(src/verify_zero_float.py, AST=(0,0,0)) and 75-digit mpmath.iv interval arithmetic (src/hp_
certify.py). All quantum spin-chain benchmarks in Tables 3–5 are computed via IEEE-754 doubleprecision matrix exponentials (scipy.linalg.expm) and archived in data/certificates.json.
Three quantitative observations stand out from Tables 3–5:
(1) Exactness on K3 : In Table 3, our non-perturbative dressed bound (29) tracks the true unitary
error within 6%–17% across all four couplings (0.01232 vs. 0.01162 at (1, 1, 1); 0.00169 vs.
0.00144 at (1, 1, 0.1)), outperforming Childs’s bound (2) by 4.87×–14.20× at finite r = 200
and 5.20×–17.01× asymptotically.
(2) Staircase second-order upgrade: On the open N = 6 XXZ chain in sequential staircase ordering
(L = 5, Table 4), raw first-order Trotter error is 0.07887 at r = 160 (5× worse than brickwall
due to the O(m2 ) staircase boundary ramp). Prepending and appending our single-step
fractional layer Gprod (τ ; c∗ ) collapses the error by 117.7× to 0.00067 (with 3.99×–4.00× error
drops upon doubling r), and lowers the rigorous bound to 0.0110 (14.4× below Childs’s 0.1583).
15


Table 1: Exact 75-dps interval-certified linear-gauge constants on unit-weighted complete graphs
KL (Theorem 1.3): ℓ1 constant Φ∗1 (KL ) = 12 ⌊(L − 1)2 /4⌋ vs. standard Childs p
constant L(L−1)
, ℓ∞
4
L−2
1
∗
∗
minimax
constant
Φ
(K
)
=
vs.
,
and
ℓ
Hodge
constant
Φ
(K
)
=
(L
−
1)(L
−
2)/24
2
L
L
∞
2
2L
2
p
vs. L(L − 1)/8.
L

Std ℓ1

Φ∗1

Gain ℓ1

Φ∗∞

Gain ℓ∞

Std ℓ2

Φ∗2

Gain ℓ2

2
3
4
5
6
8
10
12

0.50
1.50
3.00
5.00
7.50
14.00
22.50
33.00

0.00
0.50
1.00
2.00
3.00
6.00
10.00
15.00

∞
3.000×
3.000×
2.500×
2.500×
2.333×
2.250×
2.200×

0.000000
0.166667
0.250000
0.300000
0.333333
0.375000
0.400000
0.416667

∞
3.000×
2.000×
1.667×
1.500×
1.333×
1.250×
1.200×

0.500000
0.866025
1.224745
1.581139
1.936492
2.645751
3.354102
4.062019

0.000000
0.288675
0.500000
0.707107
0.912871
1.322876
1.732051
2.140872

∞
3.000×
2.449×
2.236×
2.121×
2.000×
1.936×
1.897×

Table 2: Graph-cohomology classification of standard unit-weighted quantum lattice decompositions
(Theorems 1.2–1.4). Here osc(c) reports the minimum oscillation among ℓ1 -optimal gauges (for
CN cyclic staircase, c = (0, . . . , 0, 12 ) achieves Φ∗1 with osc = 12 , while cj = (j − 1)/N achieves
Φ∗1 , Φ∗∞ , Φ∗2 simultaneously with osc = NN−1 ). Anisotropic L = 3 and L = 4 benchmarks appear in
Table 5.
Lattice / Ordering

Graph G

Φ∗1

Φ∗∞

Φ∗2

1D chain (brickwall, L = 2)
1D open chain (staircase, m bonds)
1D periodic even ring C2m (brickwall)
1D periodic odd ring C2m+1 (alt.)
1D periodic ring CN (cyclic stair.)
2D honeycomb (L = 3 commuting layers)
2D square (L = 4 bond layers)
2D triangular / 3D cubic (L = 6)
4D hypercubic (L = 8 bond layers)

K2 (bipartite)
Pm (tree, b1 = 0)
C2m (bipartite)
C2m+1 (non-bip.)
CN (unbalanced)
K3 (non-bip.)
K4 (non-bip.)
K6 (non-bip.)
K8 (non-bip.)

0
0
0
1/2

0
0
0

0
0
0

N −2
2

1
4m+2
N −2
2N

2

√ 1
2m+1
N√
−2
2 √N

1/2
1
3
6

1/6
1/4
1/3
3/8

1/ 12
1/2
p
√ 5/6
7/2

osc(c)

ℓ1 Gain

1/2
∞
(m − 1)/2
∞
1/2
∞
1/2
2m + 1
N
1/2
N −2
1/2
3.000×
1/2
3.000×
1/2
2.500×
1/2
2.333×

Table 3: Exact su(2) K3 Pauli benchmark H = λ1 X + λ2 Y + λ3 Z (Theorem 1.2(c), t = 2.0,
r = 200). Left block: 75-dps interval verification of the Floquet shift slope λ1 λ2 λ3 /E (matching
(E − Eeff (τ ))/τ at τ = 10−12 to < 2.6 × 10−12 ) and asymptotic gain vs. Childs (2). Right block:
exact unitary errors of raw S1r and single-step dressed S1dress compared against our non-perturbative
dressed bound (29) and Childs (2).
(λ1 , λ2 , λ3 )

λ1 λ2 λ3
E

Asymp. Gain

Raw Err

Dressed Err

Dressed UB

Childs UB

Finite-r Gain

(1, 1, 1)
(2, 1, 1)
(3, 2, 1)
(1, 1, 0.1)

0.577350
0.816497
1.603567
0.070535

5.196×
6.124×
6.860×
17.013×

0.01199
0.02017
0.03672
0.00258

0.01162
0.01648
0.03258
0.00144

0.01232
0.01803
0.03824
0.00169

0.06000
0.10000
0.22000
0.02400

4.87×
5.55×
5.75×
14.20×

16


Table 4: 1D anisotropic XXZ spin-chain benchmarks (hj,j+1 = Xj Xj+1 + Yj Yj+1 + 0.7Zj Zj+1 ,
t = 1.5, dim = 64 for N = 6 and dim = 32 for N = 5). On open chains (b1 = 0), single-step product
dressing S1dress upgrades brickwall, sequential staircase, and arbitrary permutation [0, 3, 1, 4, 2] to
exact O(1/r2 ) scaling (halving τ reduces dressed error by 3.99×–4.00×; for permutation [0, 3, 1, 4, 2],
the centered tree potential cπ = (− 21 , 0, 21 , 0, 12 ) in bond index order acts only on the mutually
commuting even bonds {0, 2, 4}, so Gprod = Gexp identically). On the periodic odd ring C5 ,
alternating ordering cuts Φ∗1 by 3.0× and reduces dressed error by 2.95× at r = 160 relative to
cyclic staircase.
Regime

r Raw Err Exp-Dr. Err Prod-Dr. Err Undr. UB Prod-Dr. UB Childs UB

Open N = 6 brickwall (L = 2)

20
40
80
160

0.12813
0.06318
0.03142
0.01567

0.02825
0.00705
0.00176
0.00044

0.02825
0.00705
0.00176
0.00044

0.5765
0.2193
0.0923
0.0418

0.2776
0.0694
0.0174
0.0043

0.9886
0.4943
0.2472
0.1236

Open N = 6 staircase (L = 5)

20
40
80
160

0.62516
0.31534
0.15781
0.07887

0.02809
0.00699
0.00175
0.00044

0.04265
0.01067
0.00267
0.00067

1.3473
0.5107
0.2140
0.0966

0.7037
0.1759
0.0440
0.0110

1.2664
0.6332
0.3166
0.1583

Open N = 6 perm. [0, 3, 1, 4, 2]

40
160

0.16053
0.03987

0.00695
0.00043

0.00695
0.00043

0.3206
0.0622

0.0961
0.0060

0.6332
0.1583

Periodic C5 cyclic stair.

40
160
40
160

0.24495
0.06042
0.08934
0.02208

0.24458
0.06025
0.08259
0.02046

0.24458
0.06025
0.08261
0.02046

0.5213
0.1009
0.4914
0.0950

0.3988
0.0698
0.3094
0.0490

0.7915
0.1979
0.7915
0.1979

Periodic C5 alternating

Table 5: Non-bipartite frustrated many-body benchmarks (r = 120): (top) 2D isotropic honeycomb
torus (N = 8, dim = 256, t = 1.0, L = 3 mutually commuting 2-qubit bond matchings forming
exact isotropic K3 with c∗ = (0, 0, 12 ), where Gprod = Gexp identically); (middle) 1D frustrated
J1 –J2 Heisenberg chain (N = 6, dim = 64, t = 1.5, coarse 3-block sub-Hamiltonian split H1 odd
P
NN, H2 even NN, H3 = J2 j hj,j+2 , weighted K3 with optimal gauge from Theorem 1.3(a)(ii));
(bottom) 2D 2 × 3 transverse-field XXZ square cluster (N = 6, dim = 64, t = 1.5, L = 4 mutually
commuting layers forming weighted K4 : horizontal even/odd bonds, vertical rungs, and transverse
P
P
field 0.6 i Xi ). Here ℓ1 Ratio denotes Φ1 (0)/Φ1 (c) = ( 12 j<k wjk )/Φ1 (c); on the 2 × 3 K4 cluster,
LP (19) certifies that the Max-Cut step c = (0, 0, 12 , 12 ) is globally ℓ1 -optimal (Φ1 (c) = Φ∗1 ), whereas
the Hodge linear gauge is suboptimal in ℓ1 yet yields slightly smaller actual operator error due to
vector cancellation in D1 (c).
Model / Gauge

ℓ1 Ratio Raw Err Prod-Dr. Err Undr. UB Prod-Dr. UB Childs UB

2D honeycomb (N = 8, L = 3 comm.) 3.000×

0.11736

0.10233

0.2737

0.2070

0.5628

1D J1 –J2 3-block (J2 = 0.10)
1D J1 –J2 3-block (J2 = 0.25)
1D J1 –J2 3-block (J2 = 0.50, MG)
1D J1 –J2 3-block (J2 = 1.00)

9.520×
5.189×
3.746×
4.190×

0.02625
0.04345
0.09350
0.09345

0.00772
0.02439
0.07946
0.09158

0.0953
0.1487
0.2437
0.3321

0.0427
0.0914
0.1757
0.2572

0.2686
0.3660
0.5284
0.8532

2D 2 × 3 K4 (Max-Cut = LP opt.)
2D 2 × 3 K4 (Hodge linear)

4.571×
3.282×

0.07776
0.07776

0.07694
0.07233

0.2325
0.2688

0.1400
0.1570

0.5749
0.5749

17


(3) Frustrated non-bipartite gains: On the N = 8 (dim = 256) 2D honeycomb torus with
L = 3 mutually commuting bond matchings (Table 5), the isotropic K3 gauge c∗ = (0, 0, 12 )
achieves the exact 3.000× ℓ1 reduction, preserves Gprod = Gexp identically, and tightens the
finite-r bound 2.72× (0.2070 vs. 0.5628). On the 1D J1 –J2 3-block split at J2 = 0.10, the
weighted-K3 formula (21) cuts the ℓ1 drift constant by 9.520× and reduces actual error 3.4×
(0.02625 → 0.00772) with dressed bound 0.0427 (6.29× below Childs’s 0.2686). On the 2D
2 × 3 K4 cluster, LP (19) certifies the Max-Cut step gauge as globally ℓ1 -optimal (4.571×
ratio, 4.11× finite-r bound tightening: 0.1400 vs. 0.5749).

7

Discussion and Open Problems

We have established a complete graph-cohomological theory of linear-gauge first-order Trotter error
interference, connecting the non-commutativity topology H 1 (G; R) directly to non-perturbative
bulk–boundary decompositions, exact LP/minimax/Hodge constants, and single-step product
boundary dressing. Three open directions emerge naturally:
(1) Second-order and higher-order cohomological obstructions: For S2 (τ ), the leading O(τ 3 ) error
(3)
lies in the degree-3 component LG of the graph Lie algebra and can be modified by quadratic
P
gauges K2 = j<k βjk i[Hj , Hk ]. Determining the analogous 2-cochain obstruction and minimax
constants for S2 (τ )r remains open.
(2) Local-observable boundary locality on staircases: On an open 1D chain in staircase ordering,
the global gauge generator K(cstair ) has norm O(m2 ), yet shifting cj 7→ cj − cx leaves D1 (c)
invariant while making the local gauge near site x independent of m. Combining Theorem 1.1
with Lieb–Robinson bounds to prove an m-independent boundary error for local observables
on staircase circuits is a natural next step.
(3) Optimal term ordering for weighted non-bipartite graphs: While Theorem 1.3 gives the exact
Φ∗1 , Φ∗∞ , Φ∗2 for any fixed ordering π, minimizing Φ∗1 (G, w; π) or Φ∗∞ (G; π) over all π ∈ SL on
general weighted non-bipartite graphs (such as quantum-chemistry Hamiltonians) connects
Trotter scheduling to minimum feedback arc sets and cycle-imbalance optimization.

A

Summary of Machine-Checked Verification Artifacts

The open MIT verification suite,
https://github.com/lluiseriksson/trotter-cohomology-lean4,
provides four independent check layers:
• Layer 1 (SymPy zero-float, src/verify_zero_float.py): Enforces AST=(0,0,0) zero
floating-point usage and certifies 10/10 exact symbolic identities: O(s2 ) BCH gauge drift
(L = 2, 3, 4); C2 spectral-arc saturation 4 sin2 (∆/2); exact su(2) K3 trace, Eeff (τ ) Taylor
series, and commutant match D1 (c∗ ) = −i λ1Eλ22λ3 H; exact primal–dual Φ∗1 (KL , 1) with Toeplitz
circulation (L = 2, . . . , 12); weighted K3 in all three regimes; Φ∗∞ (KL ) and alternating odd cycles
(q = 1, . . . , 6); Hodge normal equations and closed-form Φ∗2 (KL )2 = (L − 1)(L − 2)/24 (both
L = 2, . . . , 12 and general symbolic L); path oscillation and cycle Hodge residuals; Duhamel
integral weights (1, 1/6, 1/3); and L = 2 Layden specialization.
• Layer 2 (75-dps mpmath.iv + ED, src/hp_certify.py): Certifies Tables 1–5 (including
the N = 8 dim = 256 commuting honeycomb torus and LP-certified 2 × 3 K4 cluster) and
verifies non-perturbative bounds (7), (8), and (29) across all spin-chain models.

18


• Layer 3 (Lean 4.36.0 pure-Init, lean/TrotterCohomology/CoreAlgebra.lean): Machinechecks 36/36 universal theorems strictly in [’Quot.sound’, ’propext’] (0 sorry, 0
native_decide, lake build –wfail): finite-sum algebra (finSum_congr, finSum_add,
finSum_sub, finSum_const, finSum_scale, finSum_telescope, finSum_mono); universal
Z2 odd-cycle obstruction (sign_sum_parity, odd_cycle_obstruction, cycle_coboundary_
zero); universal KL Toeplitz dual circulation boundedness, even/odd row and column sums,
zero total cross-cut sum, and balanced bipartition edge count (kl_bipartite_edge_count);
weighted K3 lower bound; universal KL ℓ∞ Hamiltonian-cycle lower bound and primal attainment; universal closed-form KL ℓ22 Hodge identity (kl_hodge_l2_closed); exact su(2) K3
commutant and norm identities; and universal gain/crossover bounds.
• Layer 4 (Regression suite, tests/test_trotter_cohomology.py): Runs 12/12 pytest -v
-W error tests including -O –check replays, 200 random spectral-arc tests, 60 random nonperturbative Duhamel/dressing tests, 40 random tree/odd-cycle LP tests, and LaTeX-vs-JSON
table consistency.

References
[1] R. K. Ahuja, T. L. Magnanti, and J. B. Orlin, Network Flows: Theory, Algorithms, and
Applications, Prentice Hall, Englewood Cliffs, NJ (1993).
[2] R. Bhatia, Matrix Analysis, Graduate Texts in Mathematics, Vol. 169, Springer, New York
(1997).
[3] Y.-H. Chen, “Trotter error time scaling separation via commutant decomposition,” Phys. Rev.
A 111, 022612 (2025); arXiv:2409.16634.
[4] A. M. Childs, Y. Su, M. C. Tran, N. Wiebe, and S. Zhu, “Theory of Trotter error with
commutator scaling,” Phys. Rev. X 11, 011020 (2021); arXiv:1912.08854.
[5] F. R. K. Chung, Spectral Graph Theory, CBMS Regional Conference Series in Mathematics,
Vol. 92, American Mathematical Society, Providence, RI (1997).
[6] N. Goldman and J. Dalibard, “Periodically driven quantum systems: effective Hamiltonians
and engineered gauge fields,” Phys. Rev. X 4, 031027 (2014); arXiv:1404.4373.
[7] N. Hatano and M. Suzuki, “Finding exponential product formulas of higher orders,” in
Quantum Annealing and Other Optimization Methods, Lecture Notes in Physics, Vol. 679,
pp. 37–68, Springer, Berlin (2005).
[8] R. A. Horn and C. R. Johnson, Matrix Analysis, 2nd ed., Cambridge University Press,
Cambridge (2013).
[9] T. Jahnke and C. Lubich, “Error bounds for exponential operator splittings,” BIT Numer.
Math. 40, 735–744 (2000).
[10] X. Jiang, L.-H. Lim, Y. Yao, and Y. Ye, “Statistical ranking and combinatorial Hodge theory,”
Math. Program. 127, 203–244 (2011).
[11] R. M. Karp, “A characterization of the minimum cycle mean in a digraph,” Discrete Math.
23, 309–311 (1978).
[12] D. Layden, “First-order Trotter error from a second-order perspective,” Phys. Rev. Lett. 128,
210501 (2022); arXiv:2107.08032.
[13] L.-H. Lim, “Hodge Laplacians on graphs,” SIAM Rev. 62, 685–715 (2020).
19


[14] S. Lloyd, “Universal quantum simulators,” Science 273, 1073–1078 (1996).
[15] Z. Liu, Z.-Y. Wei, M. Foss-Feig, A. V. Gorshkov, and A. M. Childs, “Ordering-aware theory
of Trotter error,” arXiv:2610.03672 (2026).
[16] R. T. Rockafellar, Network Flows and Monotropic Optimization, Wiley, New York (1984).
[17] A. Schrijver, Combinatorial Optimization: Polyhedra and Efficiency, Algorithms and
Combinatorics, Vol. 24, Springer, Berlin (2003).
[18] G. Strang, “On the construction and comparison of difference schemes,” SIAM J. Numer.
Anal. 5, 506–517 (1968).
[19] M. Suzuki, “General theory of fractal path integrals with applications to many-body theories
and statistical physics,” J. Math. Phys. 32, 400–407 (1991).
[20] M. C. Tran, S.-K. Chu, Y. Su, A. M. Gorshkov, and A. M. Childs, “Destructive error
interference in product-formula lattice simulation,” Phys. Rev. Lett. 124, 220502 (2020);
arXiv:1912.11047.
[21] H. F. Trotter, “On the product of semi-groups of operators,” Proc. Amer. Math. Soc. 10,
545–551 (1959).

20

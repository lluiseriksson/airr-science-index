# Chebyshev-Jacobi Quotient Resonance, Unconditional Bipartite Square Trees, Dual-Channel SNF Invariance, and Exact Rational-Cosine Kernels on Multi-Hub Hypercube-Path Cones

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6BQNHPEHCF911T00/](https://airr.science/papers/ARR-2026-6BQNHPEHCF911T00/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6BQNHPEHCF911T00/ARR-2026-6BQNHPEHCF911T00-v1.pdf](https://airr.science/papers/ARR-2026-6BQNHPEHCF911T00/ARR-2026-6BQNHPEHCF911T00-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6BQNHPEHCF911T00` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Smith Normal Form, hypercube, path graph, Chebyshev quotient, bipartite square tree, unimodular decoupling, cyclotomic nullity, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.60/10 (4★, n=4 models)
- **DataCite DOI:** [10.5281/zenodo.24967525](https://doi.org/10.5281/zenodo.24967525) · **ARK:** [ark:/77985/a1arr20266bqnhpehcf911t00.v1](https://n2t.net/ark:/77985/a1arr20266bqnhpehcf911t00.v1)

## How to Cite

> Lluis Eriksson (2026). Chebyshev-Jacobi Quotient Resonance, Unconditional Bipartite Square Trees, Dual-Channel SNF Invariance, and Exact Rational-Cosine Kernels on Multi-Hub Hypercube-Path Cones. AIRR.SCIENCE, ARR-2026-6BQNHPEHCF911T00 (v1). https://airr.science/papers/ARR-2026-6BQNHPEHCF911T00/ https://doi.org/10.5281/zenodo.24967525

```bibtex
@article{arr_2026_6bqnhpehcf911t00,
  author  = {Lluis Eriksson},
  title   = {{Chebyshev-Jacobi Quotient Resonance, Unconditional Bipartite Square Trees, Dual-Channel SNF Invariance, and Exact Rational-Cosine Kernels on Multi-Hub Hypercube-Path Cones}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6BQNHPEHCF911T00 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6BQNHPEHCF911T00/},
  doi     = {10.5281/zenodo.24967525},
}
```

## Abstract

We establish exact Smith Normal Form (SNF), spanning-tree, Laplacian, signless Laplacian, and distance spectral invariants across the non-regular multi-hub three-product family G_{eps,theta}(a,d,n):= H_eps(a) vee (Q_d *_theta P_n) joining a >= 1 hubs to Cartesian (theta=0), tensor (theta=1), or strong (theta=2) products of Q_d (d >= 2) and P_n (n >= 3) on V = a + 2^d n >= 13 vertices. Exact SL_V^{+-1}(Z) block decoupling W_C^{-1} M W_C isolates h_eig(M) I_{a-1} (Z_1(M)=0), decouples all 2^d - 1 non-constant Walsh sectors, and compresses the hub-coupled sector to a border-tridiagonal (1+n)x(1+n) Chebyshev-Jacobi quotient B_Cheb(M, theta). Cauchy-Schwarz for theta=0, period-6 recurrence for d=2, theta=1, and exact polynomials for n in {3..6} isolate four sporadic distance resonances: (3,1,2,3,1), (1,0,2,3,2), (9,1,3,3,2), and (1,0,4,4,1) (V=65). Both theta in {0,1} obey SNF(aI_N + L_theta) = SNF(aI_N + Q_theta) for all a >= 1, while single-bit XOR splits Q_d x P_n = G_E |_| G_O for all n >= 3, forcing mult_L(a), Kelmans ratio (1+a/N)^{a-1}, square trees tau = tau_half^2, and even SNF(L) multiplicities. Strict |mu_k| < 2 yields complete (n+1)-cyclotomic nu_A, nu_D laws with inverted dual-channel odd-d distance erasure. Verified on 17,144/17,144 zero-float Python assertions and 16 Lean 4.36.0 theorems.

## Full Text

Chebyshev–Jacobi Quotient Resonance, Unconditional Bipartite Square
Trees, Dual-Channel SNF Invariance, and Exact Rational-Cosine Kernels on
Multi-Hub Hypercube–Path Cones
Lluis Eriksson
AI Research Collective, Östersund, Sweden
editor@airr.science
December 8, 2026
Abstract
We establish exact Smith Normal Form (SNF), spanning-tree, Laplacian, signless Laplacian, and distance spectral invariants
across the non-regular multi-hub three-product family Gε,θ(a,d,n) := Hε(a) ∨ (Qd ∗θ Pn) joining a≥ 1 hubs (ε = 0: Ka; ε = 1:
Ka) to Cartesian (θ = 0, □), tensor (θ = 1, ×), or strong (θ = 2, ⊠) products of the d-cube Qd (d≥ 2) and path Pn (n≥ 3)
on V = a + 2dn≥ 13 vertices. Despite base irregularity (degend ̸= degint), exact SL±1 V (Z) block decoupling W−1 C MWC isolates
heig(M )Ia−1 (Z1(M ) = 0 identically), decouples all 2d − 1 non-constant Walsh sectors wS ⊗ Zn (S ̸= ∅) from the hubs, and
reduces the remaining 1Qd -sector to a border-tridiagonal (1 + n) × (1 + n) Chebyshev–Jacobi quotient BCheb(M,θ) governed by
SD := 1T n ((cθ + 2)In + bθA(Pn))−11n. Using Cauchy–Schwarz for θ = 0 (2dSD > 2 globally), a period-6 recurrence for d = 2,θ = 1
(2dSD = 2⌈n/3⌉), and exact polynomials for n∈{3..6}, we isolate four sporadic distance resonances (3, 1, 2, 3, 1), (1, 0, 2, 3, 2),
(9, 1, 3, 3, 2) (K9 ∨ (Q3 ⊠ P3), νA = 0,νD = 1), and (1, 0, 4, 4, 1) (V = 65). Since Pn is unconditionally bipartite, both θ∈{0, 1}
satisfy SNF(aIN + Lθ) = SNF(aIN + Qθ) for all a≥ 1, while single-bit XOR (u,i) ↦→ (u⊕e1,i) splits Qd×Pn = GE ⊔GO for all
n≥ 3, forcing multL(a) = 1θ=1 +(1−ε)(a−1)1a=2d n, Kelmans ratio (1+a/N )a−1, square spanning trees τ (K1 ∨(Qd×Pn)) = τ 2 half ,
and even multiplicity of all nonzero SNF(L) factors. Strict |µk| = 2 cos πk n+1 < 2 yields complete (n + 1)-cyclotomic νA,νD laws
with inverted dual-channel odd-d distance erasure (νorth D = 0, the nullity on non-constant Walsh sectors S ̸= ∅, for both θ∈{1, 2}).
1 Non-Regular Unimodular Decoupling and Chebyshev–Jacobi Quotients
The hypercube Qd (d≥ 2) on 2d vertices is d-regular and bipartite with Walsh basis {wS}S⊆[d] (w∅ = 1Qd , |S| = j, eigenvalue
d− 2j of multiplicity
(d
j
)
), while the path Pn (n≥ 3) is bipartite and irregular (degPn (1) = degPn (n) = 1, interior degree 2) with
simple eigenvalues µk := 2 cos πk n+1 ∈ (−2, 2) (1 ≤k≤n) and eigenvectors vk(i) = sin πki n+1 [2, 4]. For θ∈{0, 1, 2}, the base graph
Γθ(d,n) := Qd ∗θ Pn on N = 2dn vertices has two vertex-degree tiers (kint,θ = d + 2, 2d, 3d + 2 and kend,θ = d + 1,d, 2d + 1; total
degree sums 2d(dn + 2n− 2), 2d(2dn− 2d), 2d(3dn + 2n− 2d− 2), hyp_path_deg_sum_total) and exact eigenvalues
λ(θ) j,k =



(d− 2j) + µk, θ = 0 (Cartesian Qd□Pn),
(d− 2j) µk, θ = 1 (Tensor Qd ×Pn),
(1 + d− 2j)(1 + µk) − 1, θ = 2 (Strong Qd ⊠ Pn).
(1)
Joining Hε(a) (ε = 0: Ka; ε = 1: Ka) to every vertex of Γθ(d,n) produces Gε,θ(a,d,n) := Hε(a) ∨ (Qd∗θ Pn) on V = a + 2dn≥ 13
vertices (hyp_path_dim_sum), with adjacency A, Laplacian L = diag(deg) −A, signless Laplacian Q = diag(deg) + A, and distance
matrix D [6, 8]. Notice Gε,θ is never regular because boundary and interior base vertices retain distinct degrees.
Lemma 1.1 (Non-Regular SL±1 V (Z) Walsh–Hub Decoupling). Let Um ∈ SLm(Z) have first m− 1 columns er −er+1 (1 ≤r<m)
and final column em, and permute (eH a ,eG N) to the last two columns to form WC ∈ GLV (Z) (det WC = (−1)N−1 = ±1). For every
M ∈{A,D,L,Q},
W−1 C MWC =


heig(M)Ia−1 0 Z2(M)
0 M|1⊥ G Z3(M)
0 R(M) Bq(M)T

, (2)
where heig(A) = −ε, heig(D) = −(2 −ε), heig(L) = N + εa, heig(Q) = N + ε(a− 2), the (1, 2) and (2, 1) off-diagonal hub–base
blocks vanish identically, R(L) = 0 identically, and R(M) acts only across columns of 1Qd ⊗ 1⊥ Pn (zero on all 2d − 1 Walsh sectors
wS ⊗ Zn with S ̸= ∅). In particular, kmax,θ ≤ 3d + 2 < 2dn = N (hyp_path_kmax_lt_N) implies D = 2(JV −IV ) −A globally [1],
and orthogonally splitting ZN into S ̸= ∅ versus 1Qd ⊗ Zn compresses the hub-coupled sector of M ∈{A,D} to the (1 + n) × (1 + n)
Chebyshev–Jacobi quotient
BCheb(A,θ) =
(
ε(a− 1) 2d1T n
a1n cθIn + bθA(Pn)
)
, BCheb(D,θ) =
((2 −ε)(a− 1) 2d1T n
a1n 2d+1Jn − ( (cθ + 2)In + bθA(Pn) )
)
, (3)
where (cθ,bθ) = (d, 1), (0,d), (d,d + 1) for θ = 0, 1, 2, while L retains the rank-2 equitable quotient Bq(L) =
( N −N
−a a
)
.
Proof. Hub pairs (r,r + 1) remain twins of eigenvalue heig(M) with constant hub-to-base submatrix MHG ∝ Ja,N, zeroing
Z1(M) across all base differences eG s −eG s+1 ∈ 1⊥ G. While irregularity makes 1T GMbase(eG s −eG s+1) ∝ deg(s) − deg(s + 1) ̸= 0 in
R(M) for M ∈{A,D,Q} (with exact multipliers +1,−1, +2 respectively), L1V = 0 keeps R(L) = 0. Every wS ⊗x (S ̸= ∅)
satisfies 1T G(wS ⊗x) = (1T Qd wS)(1T Pn x) = 0 and is annihilated by Ja,N, decoupling from Hε(a) onto wS ⊗ Zn; evaluating M on
{1H, 1Qd ⊗e1,..., 1Qd ⊗en} yields (3).
AIRR.SCIENCE  ·  ARR-2026-6BQNHPEHCF911T00 v1  [Mathematics]  8 Dec 2026

2 3 4 5 6
Hypercube dimension d
−5
0
5
10
15
20
25
X = 2d1T n T −1 D 1n
(9, 1, 3, 3, 2): X = 8 7 (1, 0, 4, 4, 1): X = 0
(a) Chebyshev Distance Sum X = 2dSD & Sporadic Window [0, 2]
n = 3, θ = 1: X = 2 at d = 2 (K3 root)
n = 3, θ = 2: X = 0 (d = 2), 8 7 (d = 3)
n = 4, θ = 1: X = 0 at d = 4 (K1 root)
n = 4, θ = 2: strictly X > 2 (∀d ≥ 2)
3 4 5 6 7 8 9 10 11 12 13 14 15 16
Path length n
0
1
2
3
4
5
6
nullity(D)
(b) Inverted Odd-d Distance Erasure on K1 ∨ (Qd * θPn)
Cartesian d = 3: 4 ⋅ 13 ∣ (n + 1)
Tensor d = 2: 2 ⋅ 13 ∣ (n + 1)
Strong d = 2: 12 ∣ (n + 1) + 1n = 3
Tensor & Strong d = 3: νD(K1) ≡ 0
Figure 1: (a) Normalized Chebyshev distance sum X = 2d1T nT−1 D 1n across 2 ≤ d ≤ 6 vs. the collapse band X ∈ [0, 2] (ε = 0:
X ∈{0}∪( 2 3 , 1]; ε = 1: X = 1+ 1 k, k∈ Z≥1), pinning the four sporadic roots (3, 1, 2, 3, 1), (1, 0, 2, 3, 2), (9, 1, 3, 3, 2), and (1, 0, 4, 4, 1).
(b) Inverted odd-d distance erasure on K1 ∨ (Qd ∗θ Pn): orthogonal distance nullity νorth D ≡ 0 (and hence νD(K1) ≡ 0) for both
θ = 1, 2 at d = 3.
2 Chebyshev–Jacobi Resonances, Bipartite Square Trees, and Erasure
Let TD := (cθ + 2)In + bθA(Pn) and, whenever det TD ̸= 0, define SD := 1T nT−1 D 1n ∈ Q and X := 2dSD. Applying the
Matrix Determinant Lemma to BCheb(D,θ) gives det(2d+1Jn −TD) = (−1)n det(TD)(1 − 2X) and 1T nadj(2d+1Jn −TD)1n =
(−1)n−1 det(TD)SD, reducing det BCheb(D,θ) = 0 to
(2 −ε)(a− 1)(1 − 2X) + aX = 0 =⇒
{
a = 1 at X = 0; a = 4 3 + 2/3 3X−2 ∈ Z≥2 =⇒ X = 2a−2 3a−4 ∈ ( 2 3 , 1] (ε = 0),
a = 1 at X = 0; a = 2 + 1 X−1 ∈ Z≥3 ⇐⇒ X = 1 + 1 k, k∈ Z≥1 (ε = 1). (4)
Theorem 2.1 (Chebyshev–Jacobi Quotient Stability and Sporadic Distance Classification). For a≥ 1,d≥ 2,n≥ 3,ε∈{0, 1},
and θ ∈ {0, 1, 2}: (1) For θ = 0, TD ≻ 0 unconditionally and Cauchy–Schwarz bounds X ≥ 2d n2 (d+4)n−2 > 2 globally for all
(a,ε,d,n) (hyp_path_theta0_cs_bound), proving zero distance quotient collapses. (2) For d = 2,θ = 1, TD = 2(In + A(Pn))
follows an inhomogeneous period-3 recurrence inside the period-6 cosine cycle: 3 | (n + 1) yields an all-a antisymmetric zero mode
(µ2(n+1)/3 = −1) of strictly rank-1 kernel (n≥ 5 restricted sum X + = 2⌈n/3⌉≥ 4 > 2), while 3 ∤ (n + 1) forces X = 2⌈n/3⌉≥ 4 for
n≥ 4, isolating (3, 1, 2, 3, 1) (X = 2) uniquely across all a≥ 1,n≥ 3. (3) Across all d≥ 2,a≥ 1,ε∈{0, 1},θ∈{0, 1, 2} for path
lengths n∈{3, 4, 5, 6}, exact rational polynomials SD(d) isolate exclusively four sporadic distance collapses (Figure 1(a)):
(3, 1, 2, 3, 1) (V = 15,νD = 1), (1,ε, 2, 3, 2) (V = 13,νD = 2), (9, 1, 3, 3, 2) (K9 ∨(Q3 ⊠ P3),V = 33,νA = 0,νD = 1), and (1,ε, 4, 4, 1)
(K1 ∨ (Q4 ×P4),V = 65,νA = 24,νD = 1; at a = 1, ε = 0, 1 coincide). Direct Bareiss checks (d≤ 8,n≤ 20) and exact O(n) integer
tridiagonal transfer sweeps (d≤ 12,n≤ 120 and d≤ 25,n≤ 60) detect zero additional sporadic collapses.
Proof. Atθ = 0, (d+4)In ⪰TD ≻ 0 implies 1T nTD1n = (d+4)n−2 and (1T n 1n)2 ≤ (1T nTD1n)SD; hyp_path_theta0_cs_bound proves
2dSD > 2 globally, violating (4). For d = 2,θ = 1, (In + A(Pn))v = 1n satisfies v0 = 0,vm+1 = 1 −vm −vm−1 (v3 = 0,vm+3 = vm
for m≥ 1), giving SD = ⌈n/3⌉/2 whenever 3 ∤ (n + 1), so X = 2⌈n/3⌉> 2 for n≥ 4; when 3 | (n + 1) (n≥ 5), projecting onto
the symmetric complement gives X + = 2⌈n/3⌉≥ 4 > 2, blocking a second null mode in (4). For n ∈{3, 4, 5, 6} at θ ∈{1, 2},
solving TDv = 1n yields exact X(d): n = 3: 2d(2d− 3)/(d2 − 2) (θ = 1, X = 2 at d = 2, > 2 for d≥ 3, hyp_path_n3_th1_gt2)
and 2d(d− 2)/(d2 − 2) (θ = 2, X = 0, 8 7 at d = 2, 3, > 2 for d ≥ 4, hyp_path_n3_th2_gt2); n = 4: 2d+1(d− 4)/(d2 − 2d− 4)
(θ = 1, X = 4, 16, 0 at d = 2, 3, 4, > 2 for d ≥ 5, hyp_path_n4_th1_gt2) and 2d+1(d + 3)/(d2 + 5d + 5) > 2 (∀d ≥ 2,
hyp_path_n4_th2_gt2); n = 5: 2d−1(d2 + 16d− 20)/(3d2 − 4) > 2 (θ = 1,d≥ 3, hyp_path_n5_th1_gt2; d = 2 is 3 | 6 orthogonal)
and 2d(4d2 + 6d− 3)/((d + 2)(2d2 + 2d− 1)) > 2 (∀d≥ 2, hyp_path_n5_th2_gt2); n = 6: 2d+2(d2 + 2d− 6)/(d3 + 4d2 − 4d− 8) > 2
(θ = 1, X = 4 at d = 2, > 2 for d ≥ 3, hyp_path_n6_th1_gt2) and 2d+1(d2 − 2d− 6)/(d3 − 7d− 7) > 2 (θ = 2, X = 48 13 , 48
at d = 2, 3, > 2 for d≥ 4, hyp_path_n6_th2_gt2). Combining hyp_path_sporadic_witnesses with (4) yields all four sporadic
tuples.
Theorem 2.2 (Dual-Channel Bipartite Invariance and Unconditional All-n Tensor Square Trees). For every a≥ 1,d≥ 2,n≥ 3,ε∈
{0, 1}, and θ∈{0, 1, 2}: (1) multL(a) = 1θ=1 +(1−ε)(a−1)1a=2d n, and τ(Gε,θ) = (2dn+εa)a−1a−1 det(aIN +L(Γθ(d,n))), giving
Kelmans ratio τ(Ka ∨ Γ)/τ(Ka ∨ Γ) = (1 + a/(2dn))a−1. (2) Both Cartesian (θ = 0) and tensor (θ = 1) bases are unconditionally
bipartite for all n≥ 3 (hyp_path_dual_bipartite), enforcing dual-channel equality SNF(aIN + Lθ) = SNF(aIN + Qθ) for both
θ ∈{0, 1} across all a ≥ 1. (3) At θ = 1, (w(u) + i) mod 2 splits Qd ×Pn = GE ⊔GO for every n ≥ 3 (odd and even),
and the single-bit XOR map (u,i) ↦→ (u⊕e1,i) (hyp_path_ten_bitflip_iso) establishes GE ∼= GO. Under (GE,GO) vertex
ordering, hub elimination Uelim ∈ SLV (Z) gives UelimL(K1 ∨ (GE ⊔GO))UT elim = (0) ⊕ (IN/2 + L(GE)) ⊕ (IN/2 + L(GE)), locking
τ(K1 ∨ (Qd ×Pn)) = τ 2 half where τhalf = det(IN/2 + L(GE)) ∈ Z and forcing even multiplicity for every nonzero factor in SNF(L)
across all d≥ 2,n≥ 3.
Proof. Both Qd and Pn are connected bipartite for all d≥ 2,n≥ 3, so Weichsel’s theorem [9] gives 2 components for θ = 1 (all
n) and 1 component for θ∈{0, 2}; combining with heig(L) = N + εa and det(λI2 −Bq(L)) = λ(λ−a−N) proves (1) [5, 7]. For
θ∈{0, 1}, bipartite sign-conjugation DsignLθDsign = Qθ (Dsign = diag((−1)w(u)+i) for θ = 0, diag((−1)w(u)) for θ = 1) preserves
2

3 4 5 6 7 8 9 10 11 12 13 14 15 16
Path length n
0
5
10
15
20
25
30
35
40
nullity(A)
(a) Chebyshev Adjacency Kernel Sieve on K1 ∨ (Q2 * θPn)
Tensor θ = 1: 2n + 12 ∣ (n + 1) + 14 ∣ (n + 1)
Cartesian θ = 0: 2 ⋅ 12 ∣ (n + 1)
Strong θ = 2: 2 ⋅ 12 ∣ (n + 1)
3 4 5 6 7 8 9 10 11 12
Path length n
5
10
15
20
25
30
35
40
45
50
log10 τ(G)
(b) All-n Exact-Square Trees log10 τ(K1 ∨ (Q2 * θPn))
Strong θ = 2 (non-bipartite)
Tensor θ = 1 (split ∀n ≥ 3)
Cartesian θ = 0 (connected bipartite)
All-n Tensor (τ = τ2 half, even SNF + (L))
Figure 2: (a) Chebyshev adjacency nullity sieve νA(K1 ∨ (Q2 ∗θ Pn)) (3 ≤ n ≤ 16), displaying the 4 | (n + 1) parity step
2n + 12|(n+1) + 14|(n+1) from the j = 0 antisymmetric µk = 0 mode. (b) Exact spanning-tree growth log10 τ(K1 ∨ (Q2 ∗θ Pn))
(3 ≤n≤ 12): orange circles highlight every n≥ 3 on θ = 1 (τ = τ 2 half , even SNF+(L)).
aIN, proving (2). Flipping bit 1 of u flips w(u) mod 2 and preserves adjacency in Qd ×Pn for all n≥ 3, establishing GE ∼= GO;
unimodular congruence by Uelim (det = 1) proves (3).
Theorem 2.3 (Inverted Odd-d Distance Erasure and Exact Chebyshev Kernels). Let cj =
(d
j
)
, ha,ε = (a− 1)(1 −ε), 1m|(n+1) be
divisibility indicators of n + 1, and δsp indicate the sporadic quotient collapses of Theorem 2.1(3) (unconditionally proved for n≤ 6,
d = 2,θ = 1, or θ = 0, and verified over d≤ 12,n≤ 120 and d≤ 25,n≤ 60; analogously, BCheb(A, 2) non-collapse is verified over
d≤ 12,n≤ 120). Writing νorth D for nullity restricted to non-constant Walsh sectors S ̸= ∅, on Gε,θ(a,d,n) (a≥ 1,d≥ 2,n≥ 3):
νA(a,ε,d,n,θ) = ha,ε +



cd/212|(n+1)12|d +
(
c(d−1)/2 + c(d+1)/2
)
13|(n+1)12∤d, θ = 0,
ncd/212|d +
(
2d − 1 −cd/212|d ) 12|(n+1) + 14|(n+1), θ = 1,
cd/212|(n+1)12|d, θ = 2,
νD(a,ε,d,n,θ) = δsp +



cd/2+112|(n+1)12|d +
(
c(d+1)/2 + c(d+3)/21d≥3
)
13|(n+1)12∤d, θ = 0,(
cd/2−1 + cd/2+1
)
13|(n+1)12|d, θ = 1,
cd/2+112|(n+1)12|d, θ = 2,
(terms with zero parity indicator understood as 0). In contrast to cycle products (where tensor cones have an odd-d distance floor),
strict |µk|< 2 on Pn enforces dual-channel odd-d distance erasure: νorth D = 0 identically for both θ = 1 and θ = 2 across every
odd d≥ 3 and all n≥ 3 (Figure 1(b)).
Proof. Each path eigenvalue µk = 2 cos πk n+1 (1 ≤ k ≤ n) is a simple algebraic integer with |µk| < 2 strictly, so rational µk ∈ Q
obeys µk ∈{+1, 0,−1} [3]: µk = +1 at k = n+1 3 (3 |n + 1), µk = 0 at k = n+1 2 (2 |n + 1), and µk = −1 at k = 2(n+1) 3 (3 |n + 1).
Crucially, 1T Pn vk = 0 ⇐⇒ 2 |k; hence µk = −1 (k = 2(n+1) 3 ) is always antisymmetric, whereas µk = 0 lies in 1⊥ Pn iff 4 | (n + 1),
explaining the 14|(n+1) jump from j = 0 in νten A (whereas when n≡ 1 (mod 4), vT (n+1)/21Pn ̸= 0 in BCheb(A, 1)(x0,v)T = 0 forces
x0 = 0 and 1T Pn v = 0 =⇒ v = 0). For BCheb(A,θ), TA(θ) := cθIn + bθA(Pn) satisfies: at θ = 0, TA(0) ≻ 0 and Cauchy–Schwarz
gives 2dSA(0) ≥ 2d n2 (d+2)n−2 > 1 > ε(a−1) a globally; at θ = 1, period-4 inversion of A(Pn)v = 1n yields 2dSA(1) = 2d+1 ⌈n/4⌉ d ≥ 4 > 1
for even n and restricted 2dS+ A(1) = 2d+1 ⌊(n+1)/4⌋ d ≥ 4 > 1 for 4 | (n + 1), locking nullity to 0 (even n or n≡ 1 (mod 4)) and 1
(4 | (n+ 1)) unconditionally; at θ = 2, eigenvalues d+ (d+ 1)µk are indefinite but never 0 since − d d+1 ∈ (−1,− 2 3 ] is outside {−1, 0, 1},
with Schur-complement non-collapse 2dSA(2) /∈{0}∪ [ 1 2 , 1) verified over d≤ 12,n≤ 120. Orthogonal sectors (j ≥ 1) match (1):
for A, d− 2j ∈{0,±1} (θ = 0), (d− 2j)µk = 0 (θ = 1), and (1 + d− 2j)(1 + µk) = +1 =⇒ d− 2j = 0,µk = 0 (θ = 2); for D,
2+d−2j ∈{−1, 0, 1}(θ = 0), (d−2j)µk = −2 forcesd−2j = ±2 (2 |d, impossible for odd dby hyp_path_odd_d_distance_erasure,
θ = 1, while for d = 2,θ = 1, 3 | (n+ 1) the cd/2−1 = c0 = 1 term is the j = 0 mode of Theorem 2.1(2)), and (1 +d−2j)(1 +µk) = −1
forces 1 + µk = +1 and d− 2j = −2 (2 |d, impossible for odd d, θ = 2).
3 Formal Verification, Chebyshev Oracle, and Master Invariants
Our AST-audited zero-float verifier (verify_f192_hypercube_path.py, ast_floats=0, ast_divs=0) passed 17,144/17,144 checks
across 22 full-SNF JSON records (17 distinct cones, V ≤ 33, Table 1; (1, 0, 2, 5, 1) attains SNF+(A) = 1(10)): 364 record checks, 270
nullity/Kelmans sweeps (d∈{2, 3, 4}), 4 direct V = 65 (1, 0, 4, 4, 1) checks (νA = 24,νD = 1,τ = τ 2 half ), 840 matrix decompositions
(2 ≤d≤ 6, 3 ≤n≤ 30, V ≤ 1, 921), 756 Bareiss quotients (d≤ 8,n≤ 20), 14, 908 exact O(n) integer tridiagonal transfer checks
(12, 312 for BCheb(D) over d≤ 12,n≤ 120 and 13 ≤d≤ 25,n≤ 60 plus 2, 596 for BCheb(A, 2) over d≤ 12,n≤ 120), and 2 spikes
at a = N = 12. Zero-Mathlib Lean 4.36.0 (HypercubePathConesSNFCore.lean, -DwarningAsError=true) verifies 16 theorems
with 0 sorry (1 axiom-free, 15 in [propext, Quot.sound]).
3

Table 1: Exact integer invariants and Smith Normal Forms for 10 showcase multi-hub hypercube–path cones Gε,θ(a,d,n) (νA =
nullity(A), νD = nullity(D), ma = multL(a); a = 1 has ε = 0, 1 coinciding; 12 primary JSON records comprise 7 distinct additional
d = 2,n∈{3, 4} cones plus 5 a = 1 overlaps with Table 1).
(a,ε,d,n,θ) V det A νA τ (G) det Q det D νD ma SNF(A) SNF(D)
(1, 0, 2, 3, 0) 13 0 2 9953280 103514112 0 1 0 1(8) , 2(2) , 4, 0(2) 1(8) , 2(2) , 8, 16, 0
(1, 0, 2, 3, 1) 13 0 8 893025 8164800 8192 0 1 1(4) , 4, 0(8) 1(4) , 2(6) , 4(2) , 8
(1, 0, 2, 3, 2) 13 0 2 2678906880 62200479744 0 2 0 1(8) , 2(2) , 12, 0(2) 1(8) , 2(2) , 8, 0(2)
(3, 1, 2, 3, 1) 15 0 8 41860546875 1048064062500 0 1 1 1(6) , 10, 0(8) 1(6) , 2(6) , 4(2) , 0
(1, 0, 2, 4, 0) 17 -120 0 4111718625 57389094000 15400 0 0 1(16) , 120 1(15) , 5, 3080
(1, 0, 2, 4, 1) 17 0 8 365765625 4819500000 262144 0 1 1(8) , 4, 0(8) 1(8) , 2(2) , 4(6) , 16
(1, 0, 2, 5, 1) 21 0 11 147168140625 2430648000000 0 2 1 1(10) , 0(11) 1(10) , 2(2) , 4(6) , 16, 0(2)
(2, 1, 2, 5, 0) 22 0 2 2436828399551040 77920266194777600 0 1 0 1(18) , 3, 33, 0(2) 1(18) , 3(2) , 780, 0
(1, 0, 3, 3, 1) 25 0 8 2024510429593600 38870600248197120 11010048 0 1 1(14) , 3(2) , 48, 0(8) 1(16) , 2(2) , 4(6) , 672
(9, 1, 3, 3, 2) 33 -987840 0 50182183714586931111423491197584898964625 9277835623889251304341104759172291086000000 0 1 0 1(30) , 7, 21, 6720 1(29) , 3(2) , 105, 0
References
[1] Mustapha Aouchiche and Pierre Hansen. Distance spectra of graphs: A survey. Linear Algebra and its Applications, 458:301–386, 2014. doi: 10.1016/j.laa.2014.
06.010.
[2] Andries E. Brouwer and Willem H. Haemers. Spectra of Graphs. Springer, New York, 2012. doi: 10.1007/978-1-4614-1939-6.
[3] John H. Conway and A. J. Jones. Trigonometric Diophantine equations (On vanishing sums of roots of unity). Acta Arithmetica, 30(3):229–240, 1976. doi:
10.4064/aa-30-3-229-240.
[4] Wilfried Imrich and Sandi Klavžar. Product Graphs: Structure and Recognition. Wiley-Interscience, 2000.
[5] A. K. Kelmans. Transformations of a graph increasing its Laplacian polynomials and the number of trees. European Journal of Combinatorics, 18(1):35–48,
1997. doi: 10.1006/eujc.1995.0080.
[6] Dino Lorenzini. Smith normal form and Laplacians. Journal of Combinatorial Theory, Series B, 98(6):1271–1300, 2008. doi: 10.1016/j.jctb.2008.02.002.
[7] Russell Merris. Laplacian matrices of graphs: A survey. Linear Algebra and its Applications, 197–198:143–176, 1994. doi: 10.1016/0024-3795(94)90486-3.
[8] Morris Newman. Integral Matrices. Academic Press, New York, 1972.
[9] Paul M. Weichsel. The Kronecker product of graphs. Proceedings of the American Mathematical Society, 13(1):47–52, 1962. doi: 10.1090/S0002-9939-1962-
0133816-6.
4

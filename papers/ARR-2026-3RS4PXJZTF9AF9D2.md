# Exact 3x3 Star-Walsh Quotients, Quadratic-Line Distance Collapses, Pell-Lucas Cartesian Square Trees, and Cross-Channel Parity Inversion on Multi-Hub Hypercube-Star Cones

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-3RS4PXJZTF9AF9D2/](https://airr.science/papers/ARR-2026-3RS4PXJZTF9AF9D2/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-3RS4PXJZTF9AF9D2/ARR-2026-3RS4PXJZTF9AF9D2-v1.pdf](https://airr.science/papers/ARR-2026-3RS4PXJZTF9AF9D2/ARR-2026-3RS4PXJZTF9AF9D2-v1.pdf)
- **AIRR Identifier:** `ARR-2026-3RS4PXJZTF9AF9D2` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Smith Normal Form, hypercube, star graph, Walsh-Hadamard transform, Pell-Lucas sequence, spanning trees, distance matrix, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.83/10 (4★, n=4 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20263rs4pxjztf9af9d2.v1](https://n2t.net/ark:/77985/a1arr20263rs4pxjztf9af9d2.v1)

## How to Cite

> Lluis Eriksson (2026). Exact 3x3 Star-Walsh Quotients, Quadratic-Line Distance Collapses, Pell-Lucas Cartesian Square Trees, and Cross-Channel Parity Inversion on Multi-Hub Hypercube-Star Cones. AIRR.SCIENCE, ARR-2026-3RS4PXJZTF9AF9D2 (v1). https://airr.science/papers/ARR-2026-3RS4PXJZTF9AF9D2/

```bibtex
@article{arr_2026_3rs4pxjztf9af9d2,
  author  = {Lluis Eriksson},
  title   = {{Exact 3x3 Star-Walsh Quotients, Quadratic-Line Distance Collapses, Pell-Lucas Cartesian Square Trees, and Cross-Channel Parity Inversion on Multi-Hub Hypercube-Star Cones}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-3RS4PXJZTF9AF9D2 (v1)},
  url     = {https://airr.science/papers/ARR-2026-3RS4PXJZTF9AF9D2/},
}
```

## Abstract

We establish exact closed-form Smith Normal Form (SNF), spanning-tree, Laplacian, signless Laplacian, and distance invariants across the doubly non-regular multi-hub three-product family G_{eps,theta}(a,d,m):= H_eps(a) v (Q_d *_theta K_{1,m}) joining a hubs (a >= 1 for eps=0: K_a-bar; a >= 2 for eps=1: K_a) to Cartesian (theta=0), tensor (theta=1), or strong (theta=2) products of the d-cube Q_d (d >= 2) and m-leaf star K_{1,m} (m >= 2) on V = a + 2^d(m+1) >= 13 vertices. Exact SL_V^{+-1}(Z) block decoupling W_C^{-1} M W_C isolates h_eig(M)I_{a-1}, eliminates all 2^d(m-1) leaf-difference twin modes, splits non-constant Walsh modes over Q into 2x2 blocks, and compresses the hub-coupled sector to a 3x3 quotient B_Star(M,theta). Globally across (a,eps,d,m,theta), det B_Star(A,theta) != 0 unconditionally, while det B_Star(D,theta) = 0 is classified completely: Cartesian theta=0 yields the unique quadratic square family (2,1,d,(d+2)^2,0) (all d >= 2), tensor theta=1 yields the infinite m-invariant resonance line (3,1,2,m,1) (all m >= 2, with SNF_+(A) = (1^6, 10)), and strong theta=2 isolates four sporadic cones {(1,0,2,2,2), (5,0,2,3,2), (3,0,2,4,2), (9,1,3,2,2)}. Bipartiteness gives SNF(aI+L_theta) = SNF(aI+Q_theta) for theta in {0,1}, XOR parity gives square trees tau = tau_half^2 with even SNF_+(L) for K_1 v (Q_d x K_{1,m}), while K_1 v (Q_2 [] K_{1,m}) attains square trees with proved odd-multiplicity SNF_+(L) along both infinite Pell-Lucas branches m = L_{2r}-4 (3 nmid r) and m = 2 T_t(4) - 4. Finally, m = 4 exhibits cross-channel parity inversion in nu_D^orth: tensor fires iff d is odd, whereas strong fires iff d is even.

## Full Text

Exact 3 × 3 Star–Walsh Quotients, Quadratic-Line Distance Collapses,
Pell–Lucas Cartesian Square Trees, and Cross-Channel Parity Inversion on
Multi-Hub Hypercube–Star Cones
Lluis Eriksson
AI Research Collective, Östersund, Sweden
editor@airr.science
December 8, 2026
Abstract
We establish exact closed-form Smith Normal Form (SNF), spanning-tree, Laplacian, signless Laplacian, and distance invariants
across the doubly non-regular multi-hub three-product family Gε,θ(a,d,m) := Hε(a)∨(Qd∗θK1,m) joining a hubs (a≥ 1 for ε = 0:
Ka; a≥ 2 for ε = 1: Ka, as K1 ∼=K 1) to Cartesian (θ = 0, □), tensor (θ = 1, ×), or strong (θ = 2, ⊠) products of the d-cube
Qd (d≥ 2) and m-leaf star K1,m (m≥ 2) on V = a + 2d(m + 1) ≥ 13 vertices. Despite irregular star degrees (degctr ̸= degleaf ),
exact SL±1 V (Z) block decoupling W −1 C MWC isolates heig(M )Ia−1, eliminates all 2d(m− 1) leaf-difference twin modes (even on
S = ∅), splits the non-constant Walsh space (S ̸= ∅) over Q into 2 × 2 blocks, and compresses the entire hub-coupled sector to
a 3 × 3 quotient BStar(M,θ). Globally across (a,ε,d,m,θ), det BStar(A,θ) ̸= 0 unconditionally, whereas det BStar(D,θ) = 0 is
classified completely: Cartesian θ = 0 yields the unique quadratic square family (2, 1,d, (d + 2)2, 0) (∀d≥ 2), tensor θ = 1 yields
the infinite m-invariant resonance line (3, 1, 2,m, 1) (∀m≥ 2, where twin reduction proves SNF+(A) = 1(6), 10 constant for all
m≥ 2), and strong θ = 2 isolates four sporadic cones {(1, 0, 2, 2, 2), (5, 0, 2, 3, 2), (3, 0, 2, 4, 2), (9, 1, 3, 2, 2)}. Bipartiteness gives
SNF(aIN + Lθ) = SNF(aIN + Qθ) for θ∈{0, 1}, XOR parity (u,x) ↦→ (u⊕e1,x) gives τ (K1 ∨ (Qd ×K1,m)) = τ 2 half with even
SNF+(L), while Cartesian K1 ∨ (Q2□K1,m) attains square trees with proved odd-multiplicity SNF+(L) factors along all of both
infinite Pell–Lucas branches m = L2r − 4 (3 ∤ r: 3, 43, 119, 839,...) and m = 2Tt(4) − 4 (4, 58, 484,...). Finally, m = 4 exhibits
sharp cross-channel parity inversion in νorth D : tensor fires iff odd d, whereas strong fires iff even d.
1 Star–Walsh 3 × 3 Decoupling and Exact Tree / det Q Products
The hypercube Qd (d ≥ 2) on 2d vertices is d-regular with Walsh basis {wS}S⊆[d] (w∅ = 1Qd, |S| = j, eigenvalue sj := d− 2j
of multiplicity
(d
j
)
), while the m-leaf star K1,m (m≥ 2, order m + 1, bipartite between its center 0 and twin leaves {1,...,m})
has eigenvalues {+√m,−√m, 0(m−1)} [2, 4]. For θ ∈{0, 1, 2}, Γθ(d,m) := Qd ∗θ K1,m on N = 2d(m + 1) vertices has center
degrees (d + m, dm, d + m + dm), leaf degrees (d + 1, d, 2d + 1), total degree sums 2d(d(m + 1) + 2m), 2d(2dm), 2d((3d + 2)m + d)
(hyp_star_deg_sum_total), and exact eigenvalues
λ(θ) j,r =



(d− 2j) + µr, θ = 0 (Cartesian Qd□K1,m),
(d− 2j)µr, θ = 1 (Tensor Qd ×K1,m),
(1 + d− 2j)(1 + µr) − 1, θ = 2 (Strong Qd ⊠ K1,m),
µr ∈{+√m, 0(m−1),−√m}. (1)
Joining Hε(a) (a≥ 1 for ε = 0: Ka; a≥ 2 for ε = 1: Ka, adopting the convention ε = 0 when a = 1 since K1 ∼=K 1) to every vertex
of Γθ(d,m) yields Gε,θ(a,d,m) := Hε(a) ∨ (Qd ∗θ K1,m) on V = a + 2d(m + 1) ≥ 13 vertices (hyp_star_dim_sum), with adjacency
A, Laplacian L = diag(deg) −A, signless Laplacian Q = diag(deg) + A, and distance D [6, 8]. Notice kmax,θ ≤d + m + dm<N− 1
for every d≥ 2,m≥ 2 (hyp_star_kmax_lt_N), so diam(Gε,θ) = 2 and D = 2(JV −IV ) −A holds unconditionally [1].
Lemma 1.1 (Non-Regular 3 × 3 Star–Walsh Block Decoupling). Let Ua ∈ SLa(Z) have its first a− 1 columns in 1⊥ H (differences
er −er+1) and final column eH a , let UN ∈ SLN(Z) have its first N − 1 columns in 1⊥ G and final column eG N, and let WC ∈ GLV (Z)
(det WC = ±1) permute (eH a ,eG N) to the last two columns. For every M ∈{A,D,L,Q}, W−1 C MWC operates over Z, annihilates the
(1, 2) and (2, 1) hub–base blocks, isolates heig(M)Ia−1 (heig(A) = −ε, heig(D) = −(2−ε), heig(L) = N +εa, heig(Q) = N +ε(a−2)),
and terminates at Bq(M) ∈ Z2×2 with lower-left row R(M) acting on 1⊥ G; for M = L, L1V = 0 forces R(L) = 0 identically and
Bq(L) =
( N −a
−N a
)
. Splitting QN orthogonally into 2d(m−1) leaf-difference modes wS⊗(er−er+1) (including S = ∅, which decouple
from the hubs because 1T Qdw∅ = 2d while 1T K1,m(er −er+1) = 0), 2d− 1 Walsh–Star 2 × 2 blocks (S ̸= ∅) on {wS ⊗ectr,wS ⊗ 1leaf },
and the hub-coupled span {1H, 1Qd ⊗ectr, 1Qd ⊗ 1leaf } yields the exact 3 × 3 Star–Walsh quotients
BStar(A,θ) =


ε(a− 1) 2d 2dm
a cθ bθm
a bθ cθ

, BStar(D,θ) =


(2 −ε)(a− 1) 2d 2dm
a 2d+1 −cθ − 2 2d+1m−bθm
a 2d+1 −bθ 2d+1m−cθ − 2

, (2)
and BStar(Q,θ) =
(N +2ε(a−1) 2d 2dm
a δctr bθm
a bθ δleaf
)
, where (cθ,bθ) = (d, 1), (0,d), (d,d + 1), δctr = a + 2cθ + bθm, δleaf = a + 2cθ + bθ.
Proof. Twin hub pairs and twin leaf pairs yield 1T QdwS = 0 (S ̸= ∅) and 1T leaf (er −er+1) = 0, zeroing Ja,N across all non-constant
Walsh and leaf-difference modes; evaluating M ∈{A,D,Q,L} on {1H, 1Qd ⊗ectr, 1Qd ⊗ 1leaf } gives (2).
AIRR.SCIENCE  ·  ARR-2026-3RS4PXJZTF9AF9D2 v1  [Mathematics]  8 Dec 2026

2 3 4 5 6 7 8 9 10
Star leaf count m
2
4
6
8
10
Critical hub count acrit
 (9, 1, 3, 2, 2)
(5, 0, 2, 3, 2)
(a) Quotient Distance Collapses acrit(m) vs. Corridor Bounds
Tensor d = 2, ε = 1: a ≡ 3 (∀m ≥ 2)
Strong d = 2, ε = 0: hits a = 1, 5, 3; m ≥ 5 ∈ (2, 3)
Strong d = 3, ε = 1: hits a = 9 (m = 2); m ≥ 3 ∈ (4, 5)
2 3 4 5 6 7
Hypercube dimension d
0
20
40
60
80
Orthogonal νorth D
(b) Cross-Channel m = 4 Parity Inversion in νorth D
Tensor m = 4: fires iff odd d (2( d (d − 1)/2))
Strong m = 4: fires iff even d (3cd/2 + 1 + cd/2)
Strong m = 3: even-d leaves (2cd/2 + 1)
Tensor m ≠ 4: νorth D ≡ 0 (∀d)
Figure 1: (a) Critical hub multiplicity acrit(m) solving det BStar(D,θ) = 0: the m-invariant tensor line a ≡ 3 (d = 2,ε = 1),
strong sporadic hits (1, 0, 2, 2, 2), (5, 0, 2, 3, 2), (3, 0, 2, 4, 2), (9, 1, 3, 2, 2), and asymptotic non-integer corridors a∈ (2, 3) and (4, 5).
(b) Cross-channel m = 4 parity inversion in νorth D : tensor fires iff odd d, whereas strong fires iff even d.
2 Quadratic-Line Distance Collapses, Pell–Lucas Trees, and Parity Inversion
Because every star mode couples into a 2 × 2 or 3 × 3 quotient, all Diophantine collapses and determinants factor cleanly in closed
form over (a,ε,d,m,θ).
Theorem 2.1 (Global Quotient Stability and Quadratic-Line Distance Classification). For every d≥ 2,m≥ 2,θ∈{0, 1, 2}, and
either (a ≥ 1,ε = 0) or (a ≥ 2,ε = 1) (recall K1 ∼= K 1): (1) det BStar(A,θ) ̸= 0 unconditionally across the entire infinite 5-
parameter domain (hyp_star_ba_nonsingular_cart_eps0, cart_eps1, ten_eps1, strong). (2) Solutions to det BStar(D,θ) = 0
are completely classified into exactly two infinite families and four sporadic strong cones (Figure 1(a)):
• Cartesian (θ = 0): Zero ε = 0 collapses globally (hyp_star_bd_cart_eps0_no_root); at ε = 1, all 2d factors cancel
at a = 2 (hyp_star_bd_cart_eps1_a2_square_iff), isolating the infinite quadratic family (2, 1,d, (d + 2)2, 0) (∀d ≥ 2;
K2 ∨ (Qd□K1,(d+2)2 )), while a≥ 3 is barred globally (hyp_star_bd_cart_eps1_age3_no_root).
• Tensor (θ = 1): Zero ε = 0 collapses (8(2a− 3)(m− 1) ̸= 0 at d = 2; hyp_star_ten_dge3_u_gt_w for d≥ 3); at ε = 1,d = 2,
det BStar(D, 1) = 4(a− 3)(m− 1) (hyp_star_bd_ten_d2_eps1_line), locking the infinite m-invariant line (3, 1, 2,m, 1)
(∀m≥ 2), on which SNF+(A(K3 ∨ (Q2 ×K1,m))) = (1(6), 10) is constant across all m≥ 2, with zero collapses for d≥ 3.
• Strong (θ = 2): Asymptotic corridors a∈ (2, 3) (d = 2,ε = 0,m≥ 5; d≥ 4,ε = 1) and a∈ (4, 5) (d = 3,ε = 1,m≥ 3) isolate
exclusively four sporadic cones: (1, 0, 2, 2, 2), (5, 0, 2, 3, 2), (3, 0, 2, 4, 2), and (9, 1, 3, 2, 2) (K9 ∨ (Q3 ⊠ K1,2), V = 33).
Proof. Expanding det BStar(A,θ) gives: for θ = 0,ε = 0, −2da(dm + d− 2m) < 0 via dm + d− 2m ≥ 2; for θ = 0,ε = 1,
2da(dm + d− 2m) + (a− 1)m > (a− 1)d2; for θ = 1,ε = 0, 2d+1adm > 0; for θ = 1,ε = 1, dm(2d+1a− (a− 1)d) > 0; and for
θ = 2, det BStar(A, 2) = 2da((d + 2)m−d) −ε(a− 1)((d + 1)2m−d2) > 0 via hyp_star_ba_nonsingular_strong. For D: setting
U0 = 2d(d(m + 1) + 2), W0 = (d + 2)2 −m yields det BStar(D, 0) = −(3a− 4)U0 + 2(a− 1)W0 (ε = 0, nonzero since U0 > W0)
and −(a− 2)U0 + (a− 1)W0 (ε = 1, U0 > 2W0 kills a ≥ 3, leaving a = 2,m = (d + 2)2). At θ = 1, U1 = 2d((d− 1)m− 1),
W1 = d2m− 4: at d = 2, U1 = W1 = 4(m− 1) gives 8(2a− 3)(m− 1) ̸= 0 (ε = 0, hyp_star_bd_ten_d2_eps0_no_root) and
4(a− 3)(m− 1) = 0 ⇐⇒ a = 3 (ε = 1), while d ≥ 3 satisfies U1 > W1 forcing a ∈ (1, 2) (ε = 0) or a ∈ (2, 3) (ε = 1). Along
(3, 1, 2,m, 1), Q2 ×K1,m = K2,2m⊔K2,2m; subtracting twin centers (cA,2 −cA,1, cB,2 −cB,1) and 4m−2 twin leaves (ℓ·,r−ℓ·,1) zeroes
4m rows/columns via SLV (Z), collapsing A to C7 ⊕04m where C7 is the m-independent 7×7 core on {h1,h2,h3,cA,1,ℓA,1,cB,1,ℓB,1}
with det C7 = −10 and SNF(C7) = (1(6), 10) for all m≥ 2. At θ = 2, set M2 := 2d(d(m− 1) − 2) and W2 := (d + 1)2m− (d + 2)2,
giving det BStar(D, 2) = (2 −ε)(a− 1)(2M2 −W2) −aM2: at a = 1,ε = 0, −M2 = 0 ⇐⇒ (d,m) = (2, 2); at ε = 0,d≥ 3, M2 >W2
(hyp_star_strong_d34_sandwiches) forces a< 2 leaving zero a≥ 2 roots, while d = 2 solves a(6m− 16) = 14m− 32, yielding
a∈{5, 3}∪ (2, 3)m≥5 (m = 2 has 0 = −4, hyp_star_strong_tail_bounds); at ε = 1 (a≥ 2), d = 2 solves am = 16 − 7m≤ 2
(a≤ 1 < 2 at m = 2, < 0 for m≥ 3), d = 3 solves a = 4 + 5 8m−15 (9 at m = 2, in (4, 5) for m≥ 3), and d≥ 4 satisfies M2 > 2W2
(hyp_star_strong_d34_sandwiches), forcing a∈ (2, 3).
Theorem 2.2 (Closed-Form τ/ det Q, Tensor Even SNF+(L), and Pell–Lucas Cartesian Square Trees). For every d≥ 2,m≥
2,θ ∈{0, 1, 2}, and either (a ≥ 1,ε = 0) or (a ≥ 2,ε = 1) (with sj = d− 2j, cj =
(d
j
)
, N = 2d(m + 1)): (1) multL(a) =
1θ=1 + (1 −ε)(a− 1)1a=N, τ(Gε,θ) = (N + εa)a−1a−1 ∏d j=0 Bcj L,j,θ where BL,j,0 = (a + 2j)(a + 2j + m + 1)(a + 2j + 1)m−1,
BL,j,1 = ((a + dm)(a + d) −ms2 j)(a + d)m−1, and BL,j,2 = ((a + dm + d + m−sj)(a + 2d + 1 −sj) −m(1 + sj)2)(a + 2d + 1 −sj)m−1
(giving Kelmans ratio (1 + a/N)a−1), while det Q(Gε,θ) = (N + ε(a− 2))a−1 det BStar(Q,θ) ∏d j=0(ℓm−1 Q,j,θ)cj ∏d j=1 qcj 2,j,θ with ℓQ,j,0 =
a + d + 1 + sj, ℓQ,j,1 = a + d, ℓQ,j,2 = a + 2d + 1 + sj, q2,j,0 = (a + d + m + sj)(a + d + 1 + sj) −m, q2,j,1 = (a + dm)(a + d) −ms2 j,
and q2,j,2 = (a + d + m + dm + sj)(a + 2d + 1 + sj) −m(1 + sj)2. (2) Both θ∈{0, 1} satisfy SNF(aIN + Lθ) = SNF(aIN + Qθ)
for all a ≥ 1. At θ = 1, (u,x) ↦→ (u⊕e1,x) (hyp_star_ten_bitflip_iso) splits Qd ×K1,m = GE ⊔GO (GE ∼= GO), forcing
τ(K1 ∨ (Qd ×K1,m)) = τ 2 half (τhalf = det(IN/2 + L(GE)) ∈ Z) and strictly even multiplicity for every nonzero factor of SNF(L).
(3) (Pell–Lucas Cartesian Square Trees) On Cartesian K1 ∨ (Q2□K1,m) (d = 2,a = 1,θ = 0), τ has square-class kernel
2

2 3 4 5 6 7 8 9 10 11 12
Star leaf count m
5
10
15
20
25
30
35
40
45
log10 τ(K1 ∨ (Q2 * θK1, m))
(a) Exact-Square Trees: Unconditional Tensor vs. Pell–Lucas Cartesian (Q2, θ = 0)
Strong θ = 2 (non-bipartite)
Cartesian θ = 0 (mixed SNF + (L))
Tensor θ = 1 (τ = τ2 half ∀m ≥ 2)
Tensor GE ≅ GO (τ2 half, even SNF + (L))
Cartesian Pell–Lucas squares (m = 3, 4)
2 4 6 8 10 12 14 16
Star leaf count m
0
50
100
150
200
250
300
350
nullity(A)
m = 4: +8
m = 16: +1
(b) √ m -Square Resonance on K1 ∨ (Q4 * θK1, m)
Tensor θ = 1: 16(m − 1) + 12 (leaf kernel)
Cartesian θ = 0: 6(m − 1) + ∑
±, 1 ≤ j ± ≤ 4
( 4 j ± )
Strong θ = 2: 6(m − 1) + 4 ⋅ 1m = 4
Figure 2: (a) Exact-square tree comparison log10 τ(K1 ∨(Q2 ∗θK1,m)): unconditional θ = 1 XOR doubling (τ = τ 2 half , even SNF+(L))
vs. Cartesian Pell–Lucas square hits at m = 3, 4 (gold stars, mixed SNF+(L)). (b) √m-square resonance on K1 ∨ (Q4 ∗θ K1,m)
jumping at m = 4 (+8) and m = 16 (+1, excluding j = 0).
5 · 3m−1(m + 2)(m + 6) and is an exact integer square with at least one odd-multiplicity SNF+(L) invariant factor globally along
both infinite Pell–Lucas branches (hyp_star_pell_conic_identities, hyp_star_pell_mod4_even_t, Figure 2(a)):
m = L2r − 4 (r≥ 2, 3 ∤ r : m = 3, 43, 119, 839,... ) from (m + 4)2 − 5k2 = 4,
m = 2Tt(4) − 4 (t≥ 1 : m = 4, 58, 484,... ) from (m + 4)2 − 15k2 = 4.
Proof. Because K1,m has m− 1 leaf-difference twin vectors and 2 × 2 star quotient on {ectr, 1leaf } in every Walsh block wS,
Kirchhoff’s theorem and Bq(L) yield (1) and exact det Q product [5, 7, 9]. Bipartite sign-conjugation DsignLθDsign = Qθ preserves
aIN for θ∈{0, 1}; XOR bit-flip proves GE ∼= GO and unimodular congruence gives τ 2 half in (2) [6]. Setting d = 2,a = 1 in (1) turns
(j = 0) · (j = 2) into 5(m + 2)(m + 6) · 3m−1 · (□) [3]: odd m demands 5((m + 4)2 − 4) = y2 =⇒ m + 4 = L2r (3 ∤ r since Ln mod 2
has period 3), while even m demands 15((m + 4)2 − 4) = y2 =⇒ m + 4 = 2Tt(4) (Tt+1 = 8Tt −Tt−1). To prove odd-multiplicity
SNF+(L) globally across both branches: over Z(p) for odd primes p≥ 3, W2 ⊗Im+1 (det = ±22(m+1) ∈ Z× (p)) decomposes IN + L
into B0 ⊕B⊕2 1 ⊕B2 with exact invariant factors B0 : (1, 2(m−2), 2(m + 2)), B1 : (1, 4(m−2), 12(m + 4)), B2 : (1, 6(m−2), 30(m + 6)).
On the odd branch (3 ∤ r, m odd =⇒ gcd(m + 2,m + 6) = gcd(m + 4,m + 6) = 1 and (m + 2)(m + 6) = 5k2): if 5 | (m + 6),
v5(m + 2) = v5(m + 4) = 0 forces 5 to divide uniquely one invariant factor (sN); if 5 | (m + 2), then m + 6 = a2 ≥ 9 (a
odd) has an odd prime factor p | a (p ̸= 5, p ∤ (m + 2)(m + 4)), giving either a unique p-divisible invariant factor (p ≥ 7) or
v3(30(m + 6)) = 1 + 2v3(a) ≥ 3 > 1 = v3(6) ≥v3(12(m + 4)) at p = 3 (9 |m + 6 =⇒ 3 ∤ (m + 4), forcing unique 27 |sN). On
odd-t even-branch terms, Tt(4) ≡ 4 (mod 5) forces 5 | (m + 6) with 5 ∤ (m + 2)(m + 4), so 5 divides uniquely one invariant factor
(sN). On even-t even-branch terms, odd Tt(4) forces m≡ 2 (mod 4); reducing IN + L (mod 4) on centers {c0 + c3,c1 + c2,c3,c2}
and leaf slices {l0,i,l1,i,l3,i−l0,i,l2,i−l1,i} eliminates 2m + 4 units and 2m− 2 zeros, leaving Rm =
( 2m+2 m
m 2m+2
)
≡
( 2 2
2 2
)
(mod 4)
with SNFZ/4Z counts (1(2m+4), 2(1), 0(2m−1)), locking v2 = 1 (mult 1) and 4 |si (mult 2m− 1).
Theorem 2.3 (Quadratic √m-Resonance and Cross-Channel m = 4 Parity Inversion). Write cj = (d j ) , ha,ε = (a− 1)(1 −ε),
1□(m) for perfect-square indicator m = s2, and δsp for distance collapse membership in Theorem 2.1(2). Writing νorth D for nullity
on S ̸= ∅ Walsh blocks (d≥ 2,m≥ 2, with a≥ 1 for ε = 0 or a≥ 2 for ε = 1):
νA(a,ε,d,m,θ) = ha,ε +



(m− 1)cd/212|d + 1□(m) ∑
σ∈{±√m} c(d−σ)/212|(d−σ)11≤d−σ 2 ≤d, θ = 0,
2d(m− 1) + 2cd/212|d, θ = 1,
(m− 1)cd/212|d + cd/2+11m=412|d, θ = 2,
νD(a,ε,d,m,θ) = δsp +



(m− 1)cd/2+112|d + 1□(m) ∑
σ∈{±√m} c(d+2−σ)/212|(d−σ)11≤d+2−σ 2 ≤d, θ = 0,
(c(d−1)/2 + c(d+1)/2)1m=412∤d, θ = 1,
(m− 1)cd/2+112|d + cd/21m=412|d, θ = 2.
Specifically, m = 4 exhibits cross-channel parity inversion (Figure 1(b)): νorth D (Qd ×K1,m) ≡ 0 for all m̸= 4 and all even d,
igniting exclusively at m = 4 for odd d, whereas Qd ⊠ K1,4 ignites its 2 × 2 resonance strictly for even d.
Proof. By Lemma 1.1 and Theorem 2.1(1), hub-coupled adjacency never contributes nullity. Leaf differences yield eigenvalues sj
(θ = 0, 2) and 0 (θ = 1) for A (−2 −sj and −2 ̸= 0 for D). On j ≥ 1 2 × 2 blocks, (1) solves (d− 2j)2 = m or (d + 2 − 2j)2 = m
for θ = 0 (Figure 2(b)), −m(d− 2j)2 = 0 and (d− 2j)2m = 4 ⇐⇒ m = 4,d− 2j = ±1 (odd d) for θ = 1, and (1 + sj)2m = s2 j
(impossible for m≥ 2 except 1 + sj = −1 ⇐⇒ sj = −2,m = 4) / (1 + sj)2m = (2 + sj)2 ⇐⇒ sj = 0,m = 4 (even d) for θ = 2
(hyp_star_m4_cross_channel_parity).
3

Table 1: Exact integer invariants and Smith Normal Forms for 10 showcase multi-hub hypercube–star cones Gε,θ(a,d,m)
(νA = nullity(A), νD = nullity(D), ma = multL(a); 12 primary d = 2,m∈{2, 3} records stored in JSON).
(a,ε,d,m,θ) V det A νA τ (G) det Q det D νD ma SNF(A) SNF(D)
(1, 0, 2, 3, 0) 17 0 4 3657830400 50721914880 0 2 0 1(12) , 8, 0(4) 1(12) , 4(2) , 40, 0(2)
(1, 0, 2, 3, 1) 17 0 12 234365481 2499898464 524288 0 1 1(4) , 4, 0(12) 1(4) , 2(10) , 8(3)
(3, 1, 2, 3, 1) 19 0 12 103657060546875 3168444726562500 0 1 1 1(6) , 10, 0(12) 1(6) , 2(10) , 8(2) , 0
(3, 1, 2, 4, 1) 23 0 16 198074725341796875 6859025024414062500 0 1 1 1(6) , 10, 0(16) 1(6) , 2(14) , 12(2) , 0
(3, 1, 2, 5, 1) 27 0 20 317232799530029296875 11966943740844726562500 0 1 1 1(6) , 10, 0(20) 1(6) , 2(18) , 16(2) , 0
(1, 0, 2, 4, 0) 21 0 7 1223059046400 21134460321792 0 5 0 1(12) , 2(2) , 0(7) 1(12) , 4(3) , 12, 0(5)
(2, 1, 2, 4, 0) 22 0 7 1906108281000000 59861251800000000 0 5 0 1(14) , 8, 0(7) 1(14) , 4(2) , 12, 0(5)
(5, 0, 2, 3, 2) 21 0 8 539076284425175040000 33493296372504330240000 0 3 0 1(12) , 40, 0(8) 1(12) , 2(4) , 4(2) , 0(3)
(3, 0, 2, 4, 2) 23 0 9 1321256011117363200000 79281674913212006400000 0 6 0 1(12) , 2, 14, 0(9) 1(12) , 2(2) , 4(3) , 0(6)
(9, 1, 3, 2, 2) 33 -987840 0 50182183714586931111423491197584898964625 9277835623889251304341104759172291086000000 0 1 0 1(30) , 7, 21, 6720 1(29) , 3(2) , 105, 0
3 Formal Verification, Pure-Integer Oracle, and Master Invariants
Our AST-audited zero-float verifier (verify_f193_hypercube_star.py, ast_floats=0, ast_divs=0) passed 16,502/16,502
assertions across 22 full-SNF cones (V ≤ 33, Table 1; C7 twin core confirms SNF+(A) = 1(6), 10 for (3, 1, 2,m, 1), and (1, 0, 2, 3, 0)
exhibits square τ = 604802 with odd SNF+(L) multiplicities), 147 full-matrix sweeps, direct V = 70 (2, 1, 2, 16, 0), V = 41
(1, 0, 3, 4, 1), V = 257 (1, 0, 4, 15, 0) (νA = 84), and V = 273 (1, 0, 4, 16, 0) (νA = 91, confirming the +1 jump) checks, 13, 566
global 3 × 3 Diophantine quotient sweeps (d ≤ 20,m ≤ 120), 1, 999 Pell–Lucas square-tree checks (m ≤ 2000), and Z/4Z
SNF verifications at m∈{2, 6, 10, 58}. Zero-Mathlib Lean 4.36.0 (HypercubeStarConesSNFCore.lean, -DwarningAsError=true)
verifies 22 constructive theorems with 0 sorry (1 axiom-free, 21 strictly in [propext, Quot.sound]).
References
[1] Mustapha Aouchiche and Pierre Hansen. Distance spectra of graphs: A survey. Linear Algebra and its Applications, 458:301–386, 2014. doi: 10.1016/j.laa.
2014.06.010.
[2] Andries E. Brouwer and Willem H. Haemers. Spectra of Graphs. Springer, New York, 2012. doi: 10.1007/978-1-4614-1939-6.
[3] David M. Burton. Elementary Number Theory. McGraw-Hill, New York, 7th edition, 2011.
[4] Wilfried Imrich and Sandi Klavžar. Product Graphs: Structure and Recognition. Wiley-Interscience, 2000.
[5] A. K. Kelmans. Transformations of a graph increasing its Laplacian polynomials and the number of trees. European Journal of Combinatorics, 18(1):35–48,
1997. doi: 10.1006/eujc.1995.0080.
[6] Dino Lorenzini. Smith normal form and Laplacians. Journal of Combinatorial Theory, Series B, 98(6):1271–1300, 2008. doi: 10.1016/j.jctb.2008.02.002.
[7] Russell Merris. Laplacian matrices of graphs: A survey. Linear Algebra and its Applications, 197–198:143–176, 1994. doi: 10.1016/0024-3795(94)90486-3.
[8] Morris Newman. Integral Matrices. Academic Press, New York, 1972.
[9] Paul M. Weichsel. The Kronecker product of graphs. Proceedings of the American Mathematical Society, 13(1):47–52, 1962. doi: 10.1090/S0002-9939-1962-
0133816-6.
4

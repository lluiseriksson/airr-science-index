# Pascal-Fused Triple-Product Cones of Folded Hypercubes and Stars: Lucas-Catalan Twin-Pair Square Trees, Tri-Channel Clebsch Pell Hyperbolas, and Shifted Quotient Classifications

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-32XZVAKQZ49XCS73/](https://airr.science/papers/ARR-2026-32XZVAKQZ49XCS73/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-32XZVAKQZ49XCS73/ARR-2026-32XZVAKQZ49XCS73-v1.pdf](https://airr.science/papers/ARR-2026-32XZVAKQZ49XCS73/ARR-2026-32XZVAKQZ49XCS73-v1.pdf)
- **AIRR Identifier:** `ARR-2026-32XZVAKQZ49XCS73` (`v1`) · **Date:** `2026-12-08` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics
- **Keywords:** Smith Normal Form, folded hypercube, Clebsch graph, Pascal identity, Pell hyperbola, Catalan-Lucas parity, distance matrix, Lean 4 formalization
- **AIRR-RATING-1.4 Screening:** 3.40/10 (3★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr202632xzvakqz49xcs73.v1](https://n2t.net/ark:/77985/a1arr202632xzvakqz49xcs73.v1)

## How to Cite

> Lluis Eriksson (2026). Pascal-Fused Triple-Product Cones of Folded Hypercubes and Stars: Lucas-Catalan Twin-Pair Square Trees, Tri-Channel Clebsch Pell Hyperbolas, and Shifted Quotient Classifications. AIRR.SCIENCE, ARR-2026-32XZVAKQZ49XCS73 (v1). https://airr.science/papers/ARR-2026-32XZVAKQZ49XCS73/

```bibtex
@article{arr_2026_32xzvakqz49xcs73,
  author  = {Lluis Eriksson},
  title   = {{Pascal-Fused Triple-Product Cones of Folded Hypercubes and Stars: Lucas-Catalan Twin-Pair Square Trees, Tri-Channel Clebsch Pell Hyperbolas, and Shifted Quotient Classifications}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-32XZVAKQZ49XCS73 (v1)},
  url     = {https://airr.science/papers/ARR-2026-32XZVAKQZ49XCS73/},
}
```

## Abstract

We determine exact closed-form Smith Normal Form (SNF), spanning-tree, Laplacian, signless Laplacian, and distance invariants across the doubly non-regular multi-hub three-product family G_{eps,theta}^FQ(a,d,m):= H_eps(a) v (FQ_{d+1} *_theta K_{1,m}) joining a hubs to Cartesian (theta=0), tensor (theta=1), or strong (theta=2) products of the folded (d+1)-cube FQ_{d+1} (d >= 3) and m-leaf star K_{1,m} (m >= 2) on V = a + 2^d(m+1) >= 25 vertices. Adding antipodal edges fuses consecutive Walsh layers via Pascal's identity into s_t = d+1-4t of multiplicity C(d+1, 2t) and reverses bipartiteness parity: FQ_{d+1} is bipartite iff d is odd. Exact GL_V(Z) decoupling isolates h_eig(M)I_{a-1}, forces R(L) = 0, eliminates 2^d(m-1) twin modes, and compresses the hub-coupled sector to a 3x3 quotient B_Star^FQ(M,theta). Globally, det B_Star^FQ(A,theta) != 0, while det B_Star^FQ(D,theta) = 0 is classified completely: Cartesian theta=0 yields the shifted quadratic family (2,1,d,(d+3)^2,0) (all d >= 3), tensor theta=1 has zero distance collapses globally via U_1^FQ > 2 W_1^FQ, and strong theta=2 isolates exclusively (9,1,3,2,2) and (6,1,3,4,2). By Lucas's theorem mod 2, every twin pair (2q-1, 2q) at theta=0 shares an identical squarefree tree kernel; for all k >= 2 and d in {2^k-1, 2^k}, m = 2^{k+1} yields exact integer square trees with Z_{(p)} odd-multiplicity SNF_+(L) factors (all p | 2^{k+1}+1), while 2^3+1=3^2 unlocks odd-m square trees uniquely at k=3 (d=7,8), non-bipartite Clebsch FQ_5 (d=4) generates infinite Pell square-tree hyperbolas across all three channels theta in {0,1,2}, and m = 4 drives a four-phase mod-4 spectral resonance clock.

## Full Text

Pascal-Fused Triple-Product Cones of Folded Hypercubes and Stars:
Lucas–Catalan Twin-Pair Square Trees, Tri-Channel Clebsch Pell
Hyperbolas, and Shifted Quotient Classifications
Lluis Eriksson
AI Research Collective, Östersund, Sweden
editor@airr.science
December 8, 2026
Abstract
We determine exact closed-form Smith Normal Form (SNF), spanning-tree, Laplacian, signless Laplacian, and distance invariants
across the doubly non-regular multi-hub three-product family GFQ ε,θ (a,d,m) := Hε(a) ∨ (FQd+1 ∗θ K1,m) joining a hubs (a≥ 1
for ε = 0: Ka; a≥ 2 for ε = 1: Ka, as K1 ∼=K 1) to Cartesian (θ = 0, □), tensor (θ = 1, ×), or strong (θ = 2, ⊠) products of
the folded (d + 1)-cube FQd+1 (d ≥ 3) and m-leaf star K1,m (m ≥ 2) on V = a + 2d(m + 1) ≥ 25 vertices. Augmenting Qd
with antipodal edges fuses consecutive Walsh layers via Pascal’s identity into st := d + 1 − 4t of multiplicity
(d+1
2t
)
and reverses
bipartiteness parity opposite Qd: FQd+1 is bipartite iff d is odd. Exact GLV (Z) decoupling W −1 C MWC isolates heig(M )Ia−1,
forces R(L) = 0 via Bq(L), eliminates all 2d(m− 1) leaf-difference twin modes, and compresses the hub-coupled sector to
BFQ Star(M,θ) ∈ Z3×3. Globally, det BFQ Star(A,θ) ̸= 0, whereas det BFQ Star(D,θ) = 0 is classified completely: Cartesian θ = 0 gives
the shifted quadratic family (2, 1,d, (d + 3)2, 0) (∀d≥ 3), tensor θ = 1 has zero distance collapses globally via U FQ 1 > 2W FQ 1 ,
and strong θ = 2 isolates exclusively two sporadic cones (9, 1, 3, 2, 2) and (6, 1, 3, 4, 2). By Lucas’s theorem mod 2, every twin
pair (2q− 1, 2q) at θ = 0 shares an identical squarefree tree kernel; for all k≥ 2 and d∈{2k − 1, 2k}, m = 2k+1 yields an exact
integer square tree τ with Z(p) odd-multiplicity SNF+(L) invariant factors (∀p| 2k+1 + 1), while 23 + 1 = 32 unlocks odd-m
square trees uniquely at k = 3 (d = 7, 8) and non-bipartite Clebsch FQ5 (d = 4) produces infinite Pell square-tree hyperbolas
across all three channels θ∈{0, 1, 2}. Finally, m = 4 drives a four-phase mod 4 spectral resonance clock across FQd+1 ∗θ K1,4.
1 Pascal-Fused 3 × 3 Star–Walsh Decoupling and Exact Invariants
The folded hypercube FQd+1 (d≥ 3, 2d vertices {0, 1}d, edge u∼v ⇐⇒ wt(u⊕v) ∈{1,d}) is (d + 1)-regular; on the Walsh
basis {wS}S⊆[d] (|S| = j, w∅ = 1), adding the antipodal involution u↦→u⊕ 1d shifts the Qd eigenvalue d− 2j by (−1)j, fusing
adjacent degrees j ∈{2t− 1, 2t} via
( d
2t−1
)
+
(d
2t
)
=
(d+1
2t
)
into exact spectrum [2, 9]
sFQ t := d + 1 − 4t, mult(sFQ t ) =
(d + 1
2t
)
, 0 ≤t≤⌊(d + 1)/2⌋. (1)
Because smin = −(d + 1) occurs at 2t = d + 1 iff d is odd (whereas even d contains odd (d + 1)-cycles formed by d unit flips
plus one antipodal flip), FQd+1 is bipartite iff d is odd (Nat parity lemma fc_bipartite_iff_odd_d). Joining Hε(a) (a≥ 1 for
ε = 0: Ka; a≥ 2 for ε = 1: Ka, adopting ε = 0 when a = 1 since K1 ∼=K1) to every vertex of ΓFQ θ (d,m) := FQd+1 ∗θ K1,m on
N = 2d(m + 1) vertices (K1,m has eigenvalues {±√m, 0(m−1)} [2, 3]) yields GFQ ε,θ (a,d,m) on V = a + 2d(m + 1) ≥ 25 vertices (Nat
identity fc_dim_sum), with base degrees (ctr, leaf) equal to (d + m + 1,d + 2), ((d + 1)m,d + 1), and ((d + 2)m + d + 1, 2d + 3) for
θ = 0, 1, 2 (fc_deg_sum_total). Since kmax,θ ≤d+1+m+(d+1)m<N−1 for all d≥ 3,m≥ 2 (fc_kmax_lt_N), diam(GFQ ε,θ ) = 2
and D = 2(JV −IV ) −A holds unconditionally [1]. Supporting Nat/Int arithmetic lemmas for Theorems 2.1–2.3 appear in
FoldedCubeStarConesSNFCore.lean (Section 3).
Lemma 1.1 (Shifted Star–Pascal 3 × 3 Decoupling). Let Ua ∈ SLa(Z) and UN ∈ SLN(Z) span 1⊥ H ⊕ ZeH a and 1⊥ G ⊕ ZeG N, and
let WC ∈ GLV (Z) (det WC = ±1) permute (eH a ,eG N) last. For every M ∈{A,D,L,Q}, W−1 C MWC ∈ ZV×V annihilates the (1, 2),
(2, 1), and (3, 1) blocks, isolating heig(M)Ia−1 (heig(A) = −ε, heig(D) = −(2 −ε), heig(L) = N + εa, heig(Q) = N + ε(a− 2)) for
determinant, spectrum, and Q-nullity decoupling (note (1, 3) may be nonzero, e.g., [1, 2,...,a− 1]T when M = A,ε = 0,a≥ 2;
because the (3, 3) hub row eH a vanishes in its first a− 1 columns and couples orthogonally via 1H ⊕ QN, Q-nullity decouples cleanly
via orthogonal 1⊥ H⊕ (Q1H⊕ QN) splitting); for M = L, L1V = 0 forces the (3, 2) block R(L) = 0 identically and Bq(L) = ( N −a −N a ) .
Over QN, orthogonal splitting into 2d(m− 1) leaf-difference modes wS ⊗ (er −er+1) (including S = ∅), 2d − 1 Pascal-fused 2 × 2
blocks (t≥ 1) on {wS ⊗ectr,wS ⊗ 1leaf}, and {1H, 1FQ ⊗ectr, 1FQ ⊗ 1leaf} produces
BFQ Star(A,θ) =


ε(a− 1) 2d 2dm
a cθ bθm
a bθ cθ

, BFQ Star(D,θ) =


(2 −ε)(a− 1) 2d 2dm
a 2d+1 −cθ − 2 2d+1m−bθm
a 2d+1 −bθ 2d+1m−cθ − 2

, (2)
and BFQ Star(Q,θ) = (N+2ε(a−1) 2d 2dm a δctr bθm a bθ δleaf ) , where (cθ,bθ) = (d+1, 1), (0,d+1), (d+1,d+2), δctr = a+2cθ+bθm, and δleaf = a+2cθ+bθ.
AIRR.SCIENCE  ·  ARR-2026-32XZVAKQZ49XCS73 v1  [Mathematics]  8 Dec 2026

Figure 1: (a) Critical hub multiplicity acrit(m) for det BFQ Star(D,θ) = 0: Cartesian quadratic line (2, 1,d, (d + 3)2, 0) (d = 3,m = 36
curve plus isolated d = 4,m = 49 dot), total tensor erasure barred in (2, 3) (∀d≥ 3), and the two strong sporadic cones (9, 1, 3, 2, 2),
(6, 1, 3, 4, 2) trapped above the corridor (5, 6). (b) Four-phase mod 4 spectral clock at m = 4 across FQd+1 ∗θ K1,4 (3 ≤d≤ 10).
Proof. Because FQd+1 is (d+1)-regular with Walsh eigenvectors {wS}, 1T FQwS = 0 (S ̸= ∅) and 1T leaf(er−er+1) = 0 annihilate Ja,N
across all non-constant Walsh and leaf-difference modes; 1T HUa = (0,..., 0, 1) zeroes (1, 2), (2, 1), (3, 1) while any nonzero (1, 3) entry
from U−1 a 1H ̸= eH a is eliminated by row eH a / orthogonal QV splitting; evaluating M ∈{A,D,Q,L} on {1H, 1FQ⊗ectr, 1FQ⊗ 1leaf}
gives (2) [5, 8].
2 Quotient Classification, Lucas–Catalan Trees, and Mod-4 Clock
Theorem 2.1 (Global Quotient Stability, Tensor Erasure, and Shifted Distance Classification). For all d≥ 3, m≥ 2, θ∈{0, 1, 2},
and either (a ≥ 1,ε = 0) or (a ≥ 2,ε = 1): (1) det BFQ Star(A,θ) ̸= 0 unconditionally across the entire five-parameter domain
(fc_ba_nonsingular_cart_eps0, cart_eps1, ten, strong). (2) Every integer zero of det BFQ Star(D,θ) = 0 is classified completely
into one infinite Cartesian family and exactly two strong sporadic cones (Figure 1(a)), with rank(BFQ Star(D,θ)) ≥ 2 globally:
• Cartesian (θ = 0): No ε = 0 collapses occur (a = 1 gives UFQ 0 > 0; a≥ 2 in Nat lemma fc_bd_cart_eps0_no_root); at
ε = 1, a = 2 cancels every 2d term, isolating the shifted quadratic family (2, 1,d, (d+3)2, 0) (∀d≥ 3; K2 ∨(FQd+1□K1,(d+3)2 ),
fc_bd_cart_eps1_a2_square_iff), while a≥ 3 is barred globally (fc_bd_cart_eps1_age3_no_root).
• Tensor (θ = 1): Zero collapses occur globally. Via 2d+1d > 2(d + 1)2 (∀d≥ 3), UFQ 1 > 2W FQ 1 (fc_bd_ten_u_gt_2w)
locks acrit strictly inside (1, 2) (ε = 0) and (2, 3) (ε = 1), erasing even the d = 2 tensor line present on un-folded cubes Qd.
• Strong (θ = 2): Asymptotic corridors a ∈ (1, 2) (d = 3,ε = 0 and d ≥ 4,ε = 0), a ∈ (2, 3) (d ≥ 4,ε = 1), and a ∈ (5, 6)
(d = 3,ε = 1,m ≥ 5) isolate exclusively (9, 1, 3, 2, 2) (K9 ∨ (FQ4 ⊠ K1,2), V = 33) and (6, 1, 3, 4, 2) (K6 ∨ (FQ4 ⊠ K1,4),
V = 46).
Proof. For A: det BFQ Star(A, 0) = −2da((d− 1)m + d + 1) + ε(a− 1)((d + 1)2 −m) < 0 since 2d((d− 1)m + d + 1) > (d + 1)2;
det BFQ Star(A, 1) = (d+1)m(2d+1a−ε(a−1)(d+1)) > 0; and det BFQ Star(A, 2) = 2da((d+3)m−d−1)−ε(a−1)((d+2)2m−(d+1)2) > 0
via 2((d + 2)2) < 2d(d + 5) (fc_ba_nonsingular_strong). For D: set UFQ 0 := 2d((d + 1)(m + 1) + 2), W FQ 0 := (d + 3)2 −m;
det BFQ Star(D, 0) = −(3a− 4)UFQ 0 + 2(a− 1)W FQ 0 (ε = 0, nonzero via UFQ 0 > W FQ 0 ) and −(a− 2)UFQ 0 + (a− 1)W FQ 0 (ε = 1,
UFQ 0 > 2W FQ 0 kills a ≥ 3, leaving a = 2,m = (d + 3)2). At θ = 1, let UFQ 1 := 2d+1(dm− 1) and W FQ 1 := (d + 1)2m− 4;
then det BFQ Star(D, 1) = ((3 − 2ε)a− (4 − 2ε))UFQ 1 − (2 −ε)(a− 1)W FQ 1 . Induction on d ≥ 3 proves 2(d + 1)2 + 2d ≤ 2d+1d,
whence UFQ 1 > 2W FQ 1 holds globally (fc_bd_ten_u_gt_2w), forcing det < 0 at a≤ 1 + ε and det > 0 at a≥ 2 + ε. At θ = 2, set
MFQ 2 := 2d((d+1)(m−1)−2) andW FQ 2 := (d+2)2m−(d+3)2, yielding det BFQ Star(D, 2) = ((3−2ε)a−(4−2ε))MFQ 2 −(2−ε)(a−1)W FQ 2 .
At d = 3: ε = 0 solves a(23m− 36) = 3(13m− 20) ∈ (1, 2) (∀m≥ 2), while ε = 1 solves a(7m− 12) = 3(13m− 20) giving 9 (m = 2),
19/3 (m = 3), 6 (m = 4), and 5 + 4m 7m−12 ∈ (5, 6) (∀m≥ 5, fc_bd_strong_d3_corridors). For d≥ 4, 2(d + 2)2 < 2d(d + 1) and
base bound m = 2 yield MFQ 2 > 2W FQ 2 (fc_bd_strong_dge4_m2_gt_2w2), trapping every root inside (1, 2) or (2, 3). Finally, at
least one 2 × 2 right minor of BFQ Star(D,θ) never vanishes, ensuring rank ≥ 2.
Theorem 2.2 (Exact τ/ det Q, Odd-d Bipartite Doubling, Lucas–Catalan Twin-Pair Square Trees, and Clebsch Pell Hyperbolas).
Write r = d + 1, st = r − 4t, µt =
(r
2t
)
, tmax = ⌊r/2⌋, and N = 2d(m + 1). For all parameters in Theorem 2.1: (1)
multL(a) = 1θ=1, 2∤d+(1−ε)(a−1)1a=N, τ(GFQ ε,θ ) = (N +εa)a−1a−1 ∏tmax t=0 Bµt L,t,θ with BL,t,0 = (a+4t)(a+4t+m+1)(a+4t+1)m−1,
BL,t,1 = ((a+rm)(a+r)−ms2 t )(a+r)m−1, BL,t,2 = ((a+rm+r+m−st)(a+2r+1−st)−m(1+st)2)(a+2r+1−st)m−1 (Kelmans2

ratio (1 + a/N)a−1), while det Q(GFQ ε,θ ) = (N + ε(a− 2))a−1 det BFQ Star(Q,θ) ∏tmax t=0 (ℓm−1 Q,t,θ)µt ∏tmax t=1 qµt 2,t,θ with (ℓQ,t,0,ℓQ,t,1,ℓQ,t,2) =
(a + r + 1 + st,a + r,a + 2r + 1 + st) and q2,t,0 = (a + r + m + st)(a + r + 1 + st) −m, q2,t,1 = (a + rm)(a + r) −ms2 t,
q2,t,2 = (a + r + m + rm + st)(a + 2r + 1 + st) −m(1 + st)2. (2) For every odd d ≥ 3 and θ ∈{0, 1}, SNF(aIN + Lθ) =
SNF(aIN + Qθ) (∀a≥ 1), and (u,x) ↦→ (u⊕e1,x) (fc_ten_bitflip_iso) splits FQd+1 ×K1,m = GE⊔GO (GE ∼= GO), enforcing
τ(K1 ∨ (FQd+1 ×K1,m)) = τ 2 half and even multiplicity for every nonzero invariant factor in SNF+(L(K1 ∨ (FQd+1 ×K1,m)))
(a = 1). (3) (Lucas–Catalan Twin-Pair & Clebsch Square Trees) At a = 1:
• Twin-Pair Equivalence (∀q ≥ 2): Because
(2q
2t
)
≡
(2q+1
2t
)
≡
(q
t
)
(mod 2), the bipartite cube FQ2q and non-bipartite cube
FQ2q+1 share identical squarefree tree kernels sqfree(τ(K1 ∨ (FQd+1□K1,m))) across all m≥ 2 (yielding, e.g., the sporadic
hyperelliptic hit m = 8 on q = 6, (11, 12), where 1105 · 10 · 18 · 26 · 34 = 132602).
• Power-of-Two Universal Square Trees & Z(p) Odd Multiplicity: For every k≥ 2 and BOTH d∈{2k − 1, 2k}, Lucas mod 2
annihilates every intermediate layer t /∈{0, 2k−1}, compressing τ to sqfree ( (2k+1 +1)(2k+1)m−1(m+2)(m+2k+1 +2) ) . Conse-
quently: (i) m = 2k+1 gives an exact integer square tree ∀k≥ 2 (Nat identity fc_lucas_universal_square_identity),
on which SNF+(L) always possesses at least one odd-multiplicity invariant factor; (ii) while (2k + 1)m−1 is automatically
square for any odd m (yielding e.g. m = 241, 505 at k = 4,d = 15, 16), 23 + 1 = 32 at k = 2 (d = 3, 4) bars odd m and gives
exclusively even m = 2L2r − 6 (r≥ 2: 8, 30, 88, 240, 638,...), whereas Catalan’s identity 2k + 1 = a2 ⇐⇒ k = 3 (Nat lemma
fc_catalan_pow2_plus_one_square) [7] uniquely merges both parities at k = 3 (d = 7, 8) onto 17(m + 2)(m + 18) = □
(m = 16, 32, 151, 254, 423,...).
• Tri-Channel Clebsch (FQ5, d = 4): Breaking bipartiteness yields infinite Pell square-tree curves across all three channels
(Figure 2(b)): Cartesian θ = 0 (m = 2L2r − 6: 8, 30, 88,...), tensor θ = 1 (3(5m + 6)(7m + 2) = y2: m = 18, 528, 4464,...),
and strong odd-m θ = 2 ((6m + 7)(86m + 135) = y2: m = 53, 1319, 8739,...).
Proof. Kirchhoff’s theorem and Lemma 1.1 yield (1) and SNF+(L(K1 ∨ Γ)) = SNF(IN + L(Γ)) via subtracting/adding the base
row/column sums on L(K1 ∨ Γ) =
( N −1T N
−1N IN+L(Γ)
)
∼SLN +1 (Z) 0 ⊕ (IN + L(Γ)) [4–6]; at θ = 1, FQd+1 ×K1,m is disconnected
with LΓ-eigenvalue 0 on 1⊥ N iff d is odd. For odd d, FQd+1 is bipartite; Dsign conjugates Lθ to Qθ (θ ∈{0, 1}) and u↦→u⊕e1
commutes with antipodal complementation u ↦→ u⊕ 1d, proving GE ∼= GO and τ 2 half [10]. For (3), let Wd ∈{±1}2d×2d be the
Walsh–Hadamard matrix (det Wd = ±2d2d−1 ) and let U⋆ ∈ Z(m+1)×(m+1) be the star-layer basis {ectr, 1leaf,e1 −e2,...,em−1 −em}
(det U⋆ = ±m = ±2k+1). At d ∈{2k − 1, 2k} and m = 2k+1, t = 0 (ℓL,0 = 2, q2,0,0 = m + 2) and t = 2k−1 (4t = 2k+1,
ℓL,2k−1 = 2(2k + 1), det M2k−1 = (2k+1 + 1)(m + 2k+1 + 2)) are the sole odd-binomial layers; (m + 2) = 2(2k + 1) and
(m+ 2k+1 + 2) = 2(2k+1 + 1) square the product unconditionally. Picking any odd prime p| (2k+1 + 1) ≥ 9, gcd(2k + 1, 2k+1 + 1) = 1
places det(Wd ⊗U⋆) ∈±2Z, ℓL,0, q2,0,0, and ℓL,2k−1 inside Z× (p), so Wd ⊗U⋆ ∈ GLN(Z(p)) decouples IN + LΓ into scalars and
2 × 2 blocks Mt. Here M2k−1 (2 × 2 GCD = 1 via off-diagonal −1) has Z(p)-SNF (1,pe) (e = 2vp(2k+1 + 1) ≥ 2) occurring(d+1
2k
)
∈{1, 2k + 1} (odd) times vs. even (d+1 2t ) on all t /∈{0, 2k−1}; since all t /∈{0, 2k−1} can contribute only an even count
to any given invariant factor value, at least one distinct invariant factor in SNF+(L) occurs with odd multiplicity. At k = 2,
(m + 6)2 − 16 = y2 bars positive odd m, while even m reduces to 5((m + 6)2 − 16) = y2 =⇒ m = 2L2r − 6. For d = 4
({5, 1(10),−3(5)}), t ∈{0, 2} (θ = 1, 2) leaves 3(5m + 6)(7m + 2) = y2, i.e., (35m + 26)2 − 105(y/3)2 = 256 (since fundamental
Pell unit (41, 4) of u2 − 105v2 = 1 satisfies 412 ≡ 1 (mod 35), (41 + 4 √ 105)2r applied to seed m = 18 preserves u≡ 26 (mod 35),
yielding infinitely many m), and (6m + 7)(86m + 135) = y2, i.e., (258m + 353)2 − 129y2 = 522 (fundamental Pell unit (16855, 1484)
of u2 − 129v2 = 1 satisfies gcd(16855, 258) = 1, so powers (16855 + 1484 √ 129)λr with 16855λ ≡ 1 (mod 258) from seed m = 53
generate infinitely many odd m) [2].
Theorem 2.3 (Pascal-Fused √m-Resonance and Four-Phase Mod-4 Clock at m = 4). Write cFQ t := (d+1 2t ) when t∈ Z satisfies
1 ≤ t ≤⌊(d + 1)/2⌋ (zero otherwise), ha,ε = (a− 1)(1 −ε), 1□(m) for m = s2, and δsp ∈{0, 1} for collapse membership in
Theorem 2.1(2). Then across all parameters:
νA = ha,ε +



(m− 1)cFQ (d+1)/414|d+1 + 1□(m) ∑ σ=±√mcFQ (d+1−σ)/4, θ = 0,
2d(m− 1) + 2cFQ (d+1)/414|d+1, θ = 1,
(m− 1)cFQ (d+1)/414|d+1 + cFQ (d+3)/41m=414|d+3, θ = 2,
νD = δsp +



(m− 1)cFQ (d+3)/414|d+3 + 1□(m) ∑ σ=±√mcFQ (d+3−σ)/4, θ = 0,
(cFQ d/4 + cFQ (d+2)/4)1m=412|d, θ = 1,
(m− 1)cFQ (d+3)/414|d+3 + cFQ (d+1)/41m=414|d+1, θ = 2.
In particular, m = 4 drives a four-phase mod 4 spectral clock (Figure 1(b)): tensor νorth D ignites iff even d (d≡ 0, 2 (mod 4),
flipped opposite Qd), strong 2 × 2 νD ignites strictly at d ≡ 3 (mod 4) (st = 0), and strong 2 × 2 νA ignites strictly at d ≡ 1
(mod 4) (st = −2; s = 0, 1 arithmetic cases checked in fc_m4_mod4_clock).
Proof. By Lemma 1.1 and Theorem 2.1(1), hubs never add nullity beyond ha,ε or δsp (rank(BFQ Star(D,θ)) ≥ 2). Leaf differences yield
eigenvalues sFQ t (θ = 0, 2) and 0 (θ = 1) for A (−2 −sFQ t and −2 ̸= 0 for D). On t≥ 1 2 × 2 blocks, solving s2 t = m / (2 + st)2 = m
(θ = 0), ms2 t = 0 / ms2 t = 4 (θ = 1, firing iff m = 4,st = ±1 ⇐⇒ 2 |d), and s2 t = m(1 + st)2 / (2 + st)2 = m(1 + st)2 (θ = 2,
firing iff 1 + st = ±1 via gcd(st, 1 + st) = gcd(2 + st, 1 + st) = 1, and m = 4) establishes all four mod 4 phases.
3

Figure 2: (a) Lucas–Catalan twin-pair square trees (θ = 0, log-scale log10 τ) showing universal square hits at m = 2k+1 (m = 8, 16)
and m = 30, 32. (b) Tri-channel non-bipartite Clebsch FQ5 Pell hits (m = 8, 18, 30, 53) compared against bipartite odd-d tensor
doubling (FQ4, τ = τ 2 half).
Table 1: Exact integer invariants and Smith Normal Forms for 10 multi-hub folded-hypercube–star cones GFQ ε,θ (a,d,m) (νA =
nullity(A), νD = nullity(D), ma = multL(a); 18 full-SNF records through V = 49 stored in JSON).
(a,ε,d,m,θ) V det A νA τ(G) det Q det D νD ma SNF(A) SNF(D)
(1, 0, 3, 2, 0) 25 0 6 1651129712640000000 36202547773440000000 -11010048 0 0 1(16), 2(2), 224, 0(6) 1(16), 2(2), 4(6), 672
(1, 0, 3, 2, 1) 25 0 20 548178277587890625 10794895312500000000 2348810240 0 1 1(4), 4, 0(20) 1(4), 2(18), 4(2), 560
(1, 0, 3, 3, 1) 33 0 28 3325814726352691650390625 75124285583496093750000000 1511828488192 0 1 1(4), 4, 0(28) 1(4), 2(26), 4(2), 1408
(2, 1, 3, 3, 2) 34 0 12 1265262812585335468321859155953254400 132223813599181507764588607940591616000 -529072128 0 0 1(20), 11, 165, 0(12) 1(22), 2(8), 4(2), 12, 10764
(9, 1, 3, 2, 2) 33 0 6 996126026744126359330473852958470309937152 192120636973828753067597901178486149309530112 0 1 0 1(24), 2(2), 152, 0(6) 1(24), 2(2), 4(5), 84, 0
(6, 1, 3, 4, 2) 46 0 18 413591267788424268010889191331518921087265625000000000000 95356859638782620071103528420359282563750000000000000000000 0 7 0 1(26), 20, 540, 0(18) 1(26), 2(8), 4(2), 12(2), 24, 0(7)
(1, 0, 3, 4, 2) 41 0 18 1263640605150765854638080000000000000000000 136189457320198964458291200000000000000000000 0 6 0 1(20), 4, 20, 40, 0(18) 1(20), 2(10), 4(2), 12(2), 480, 0(6)
(1, 0, 3, 4, 1) 41 0 36 9913619541563093662261962890625 241703485965728759765625000000000 725677674332160 0 1 1(4), 4, 0(36) 1(4), 2(34), 4(2), 2640
(1, 0, 4, 2, 0) 49 3594008880 0 7452829425317891637510144000000000000000 482267226966425791607408500408320000000000 31758493382494704 0 0 1(44), 21(4), 18480 1(38), 7, 21(9), 5712
(1, 0, 4, 2, 1) 49 0 16 13260073016382231950964812368295208419328 530402920655289278038592494731808336773120 8084777718513664 0 0 1(23), 3(9), 480, 0(16) 1(32), 2(2), 4(9), 28(5), 448
3 Formal Verification, Pure-Integer Oracle, and Master Invariants
Our AST-audited zero-float verifier (verify_f194_folded_star.py, ast_floats=0, ast_divs=0) passed 37,201/37,201 asser-
tions across 18 full-SNF cones (V ≤ 49, Table 1, including direct nullity(L−aIV ) = multL(a) verification plus (24, 0, 3, 2,θ) at
a = N), direct full-SNF verifications of universal odd-multiplicity square trees at V = 73 (1, 0, 3, 8, 0) and V = 145 (1, 0, 4, 8, 0),
Clebsch m = 4 checks at V = 81, an explicit Z298 nullvector for (2, 1, 3, 36, 0), Lemma 1.1 GLV (Z) WC matrices (all θ∈{0, 1, 2}
including (2, 1, 4, 2,θ)), 16, 092 global 3 × 3 quotient sweeps (d≤ 20,m≤ 150), twin-pair (2q− 1, 2q) and Lucas–Catalan square-tree
sweeps (m≤ 3000, plus Z(p) odd-multiplicity checks for k∈{2,..., 7}), and odd-d XOR bit-flip τ = τ 2 half SNF checks. Zero-Mathlib
Lean 4.36.0 (FoldedCubeStarConesSNFCore.lean, -DwarningAsError=true) verifies 20 auxiliary Nat arithmetic, inequality, and
Diophantine lemmas (supporting the algebraic arguments above rather than defining graph matrices directly) with 0 sorry and 0
Classical.choice (1 axiom-free, 1 [propext], 18 [propext, Quot.sound]).
References
[1] Mustapha Aouchiche and Pierre Hansen. Distance spectra of graphs: A survey. Linear Algebra and its Applications, 458:301–386, 2014. doi: 10.1016/j.laa.
2014.06.010.
[2] Andries E. Brouwer and Willem H. Haemers. Spectra of Graphs. Springer, New York, 2012. doi: 10.1007/978-1-4614-1939-6.
[3] Wilfried Imrich and Sandi Klavžar. Product Graphs: Structure and Recognition. Wiley-Interscience, 2000.
[4] A. K. Kelmans. Transformations of a graph increasing its Laplacian polynomials and the number of trees. European Journal of Combinatorics, 18(1):35–48,
1997. doi: 10.1006/eujc.1995.0080.
[5] Dino Lorenzini. Smith normal form and Laplacians. Journal of Combinatorial Theory, Series B, 98(6):1271–1300, 2008. doi: 10.1016/j.jctb.2008.02.002.
[6] Russell Merris. Laplacian matrices of graphs: A survey. Linear Algebra and its Applications, 197–198:143–176, 1994. doi: 10.1016/0024-3795(94)90486-3.
[7] Preda Mihăilescu. Primary cyclotomic units and a proof of Catalan’s conjecture. Journal für die reine und angewandte Mathematik, 572:167–195, 2004. doi:
10.1515/crll.2004.048.
[8] Morris Newman. Integral Matrices. Academic Press, New York, 1972.
[9] Jacobus H. van Lint and Johan J. Seidel. Equilateral point sets in elliptic geometry. Indagationes Mathematicae, 69:335–348, 1966.
[10] Paul M. Weichsel. The Kronecker product of graphs. Proceedings of the American Mathematical Society, 13(1):47–52, 1962. doi: 10.1090/S0002-9939-1962-
0133816-6.
4

# Universal Complementary Cubic, Exponential-to-Chebyshev Layer Dichotomy, and Primal Even-Layer Collapse for Lovasz Theta of Generalized Mycielski Graphs

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1Y7C9E1ME99Q3TVW/](https://airr.science/papers/ARR-2026-1Y7C9E1ME99Q3TVW/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1Y7C9E1ME99Q3TVW/ARR-2026-1Y7C9E1ME99Q3TVW-v1.pdf](https://airr.science/papers/ARR-2026-1Y7C9E1ME99Q3TVW/ARR-2026-1Y7C9E1ME99Q3TVW-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1Y7C9E1ME99Q3TVW` (`v1`) · **Date:** `2026-12-10` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Combinatorics, Graph Theory, Optimization and Control, Formal Verification
- **Keywords:** Lovasz theta number, Schrijver theta number, generalized Mycielski graphs, semidefinite programming duality, Schur complement, even-layer collapse, Lean 4 formal verification, zero-float exact arithmetic
- **AIRR-RATING-1.4 Screening:** 4.20/10 (4★, n=3 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261y7c9e1me99q3tvw.v1](https://n2t.net/ark:/77985/a1arr20261y7c9e1me99q3tvw.v1)

## How to Cite

> Lluis Eriksson (2026). Universal Complementary Cubic, Exponential-to-Chebyshev Layer Dichotomy, and Primal Even-Layer Collapse for Lovasz Theta of Generalized Mycielski Graphs. AIRR.SCIENCE, ARR-2026-1Y7C9E1ME99Q3TVW (v1). https://airr.science/papers/ARR-2026-1Y7C9E1ME99Q3TVW/

```bibtex
@article{arr_2026_1y7c9e1me99q3tvw,
  author  = {Lluis Eriksson},
  title   = {{Universal Complementary Cubic, Exponential-to-Chebyshev Layer Dichotomy, and Primal Even-Layer Collapse for Lovasz Theta of Generalized Mycielski Graphs}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1Y7C9E1ME99Q3TVW (v1)},
  url     = {https://airr.science/papers/ARR-2026-1Y7C9E1ME99Q3TVW/},
}
```

## Abstract

We resolve exact algebraic formulas, asymptotic transitions, and primal parity laws for the complementary Lovasz theta number theta_bar(M_r(G)) = F_r(theta_bar(G)) and its primal Lovasz theta and Schrijver theta' counterparts on generalized Mycielski graphs M_r(G). First, for r=2 we establish the closed-form universal cubic delta^3 + (4t - 3)delta^2 + (2t - 1)(2t - 3)delta - 1 = 0 (delta = F_2(t) - t) with explicit rank-1 dual / rank-2 primal KKT witnesses for all t >= 2 and prove a universal rational sandwich delta_lo(t) < F_2(t) - t < ((2t-1)(2t-3))^{-1} in Init-only Lean 4.36.0; for (r,t)=(3,3) we certify an irreducible sextic via Groebner elimination on coupled rank-1/rank-1 dual blocks. Second, we separate the critical Chebyshev law at t=2 (M_r(K_2) = C_{2r+1}, F_r(2) = 1 + sec(pi/(2r+1))) from a coupled rank-1/rank-1 shooting recurrence for t > 2 with linearized contraction ratio rho(t) = ((t-1) - sqrt(t(t-2)))^2, backed by plateau-free exact rational LDL^T certificates down to 9.535e-9 at r=8, t=3. Third, we refute primal/Schrijver determinacy via a strict separation between 4-invariant-matched graphs K_2+K_1 and C_4 (<= 401/100 < 10389/2501), and prove unconditional all-k >= 1, all-t >= 3 even-layer collapse theta(M_{2k}(K_t)) = alpha(M_{2k}(K_t)) = kt via a closed-form dual c_{2k-1} = -(k-1), a tridiagonal Schur complement with constant pivots, Taussky irreducibility on Z_irrep, and a universal 4-term SOS identity in Lean 4.36.0.

## Full Text

AIRR.SCIENCE · ARR-2026-1Y7C9E1ME99Q3TVW v1 [Combinatorics] 13 Dec 2026

Exact Algebraic Laws, Exponential Layer Decay, and
Primal Even-Layer Collapse in Generalized
Mycielski–Lovász Theta Duality
Lluis Eriksson
Independent Research / ARR Sovereign Archive
https://airr.science

December 2026
Abstract
Let Mr (G) denote the r-layered generalized Mycielski graph of a finite simple graph G. While
Traverso Gianini recently established complementary determinacy—showing that ϑ̄(Mr (G)) =
Fr (ϑ̄(G)) via an (r + 1), r-block SDP reduction and noting its O(r−2 ) vs. exponential decay
dichotomy—explicit closed-form expressions and Lean-verified universal bounds for F2 (t), the
coupled rank-1 shooting recurrence underlying ρ(t) with plateau-free rational LDL⊤ certificates,
and the dual behavior of primal Lovász ϑ(Mr (G)) and Schrijver ϑ′ (Mr (G)) invariants motivated
by Csonka and Simonyi remained open.
Using symmetry-reduced semidefinite programming (Sm -cone decomposition and diagonal
rational congruence), exact rank-1 primal–dual KKT elimination, and fraction-free Bareiss
and Schur LDL⊤ certificates audited in an Init-only Lean 4.36.0 kernel, we establish three
structural results:
1. Exact r = 2 universal cubic and bounds: For every graph G with t = ϑ̄(G) ≥ 2, the
excess δ = F2 (t) − t is the unique positive root of
δ 3 + (4t − 3)δ 2 + (2t − 1)(2t − 3)δ − 1 = 0,
√
specializing to F2 (2) = 5, F2 (3) = 2 + sec(π/9) (λ3 − 12λ + 8 = 0), and satisfying the
−1
universal all-t ≥ 2 rational sandwich δlo (t) < δ < (2t−1)(2t−3)
verified in Lean 4.36.0.
At (r, t) = (3, 3), F3 (3) ≈ 3.00473526 satisfies an irreducible degree-6 polynomial over Q.
2. Critical-to-exponential layer dichotomy: For t = 2, Mr (K2 ) ∼
= C2r+1 yields Fr (2) =

π
π2
π2
−4
−3
1 + sec 2r+1
= 2 + 2(2r+1)
+
O(r
)
=
2
+
+
Θ(r
).
For
every
t > 2, reducing the
2
8r 2
⊤
complementary dual SDP via coupled
rank-1 blocks Zsym = ww and Zirrep = uu⊤ around
√
∗
∗
the fixed point (w , u ) = (0, t) yields an exact quartic transfer relation whose
p smallamplitude shooting linearization gives characteristic eigenvalues µ± = (t − 1) ± t(t − 2)
and contraction ratio ρ(t) = µ2− = e−2 arccosh(t−1) < 1, confirmed quantitatively down to
9.535 × 10−9 at r = 8, t = 3 by exact rational LDL⊤ dual certificates.
3. Primal non-determinacy and all-k, all-t ≥ 3 even-layer collapse: Unlike ϑ̄, primal
ϑ(Mr (G)) and ϑ′ (Mr (G)) are not functions of ϑ(G) or even of (α, ϑ, ϑ′ , ϑ̄): K2 + K1 and
C4 match across all four base invariants (2, 2, 2, 2) yet separate strictly under M2 (−),
with ϑ(M2 (K2 + K1 )) ≤ 401/100 < 10389/2501 ≤ ϑ′ (M2 (C4 )). On cliques Kt , parity
alternates sharply: for all integers k ≥ 1 and all t ≥ 3 (interpreted via the St -reduced
SDP continuation ϑe2k (t) for non-integer t), ϑ(M2k (Kt )) = kt via an exact rational dual
(c2k−1 = −(k − 1)) whose Schur complement Seven (k, t) is purely tridiagonal with constant
LDL⊤ pivots (kt, kt/4, . . . , kt/4, kt(t − 2)) and an exact 4-term sum-of-squares identity,
whereas five certified odd-layer instances satisfy ϑ(M2k+1 (Km )) > km + 1.

1

Introduction and Preliminaries

For a finite simple graph G = (V, E) on n = |V | vertices, the Lovász theta number ϑ(G) [5],
Schrijver’s strengthening ϑ′ (G) [7], and the complementary invariant ϑ̄(G) = ϑ(G) satisfy Knuth’s
1


sandwich inequalities [4]:
α(G) ≤ ϑ′ (G) ≤ ϑ(G) ≤ χ̄(G),

ω(G) ≤ ϑ̄(G) ≤ χf (G) ≤ χ(G),

(1)

where α, ω, χf , χ, and χ̄ denote independence, clique, fractional chromatic, chromatic, and clique
cover numbers, respectively.
Following Mycielski [6], Stiebitz [8], Tardif [9], and Csonka and Simonyi [2], the r-layered
generalized Mycielski graph Mr (G) (r ≥ 1) on N = rn + 1 vertices comprises r copies V0 , . . . , Vr−1
of V and one apex vertex z:
Definition 1.1 (Generalized
Mycielski graph Mr (G)). Let V (G) = {0, . . . , n−1}. Set V (Mr (G)) =

{0, . . . , r − 1} × V ∪ {z} with edges:
1. Base edges within layer 0: {(0, i), (0, j)} ∈ E(Mr (G)) whenever {i, j} ∈ E(G);
2. Interlayer edges: {(k, i), (k + 1, j)} ∈ E(Mr (G)) for 0 ≤ k ≤ r − 2 whenever {i, j} ∈ E(G);
3. Apex edges: {z, (r − 1, j)} ∈ E(Mr (G)) for every j ∈ V .
When G = K2 , Mr (K2 ) is bipartite-layered minus V0 ’s single edge and winds once around the
apex, making Mr (K2 ) ∼
= C2r+1 for every r ≥ 1. Under iterated generalized Mycielski constructions,
χ increases whereas χf (Mr (G)) decreases strictly toward χf (G) as r → ∞ [2, 9]. Resolving the
SDP analogue posed by Csonka and Simonyi, Traverso Gianini [10] proved exact complementary
determinacy via an (r + 1), r-block SDP reduction: for every graph G and depth r ≥ 1,
ϑ̄(Mr (G)) = Fr ϑ̄(G) ,


where Fr : [1, ∞) → [1, ∞) extends complete graphs G = Kt (t ∈ Z≥2 ) smoothly to all real t ≥ 1,
also noting the r = 3 sextic regime and the O(r−2 ) (t = 2) versus exponential (t > 2) decay
dichotomy.
Building upon that reduction, we contribute: (i) the explicit closed-form r = 2 cubic P2 (λ, t),
matching rank-1/rank-2 KKT witnesses for all t ≥ 2, and a universal all-t ≥ 2 rational sandwich
proved in Lean 4.36.0; (ii) explicit irreducible r = 3, t = 3 sextic certification and the exact coupled
rank-1/rank-1 shooting recurrence explaining ρ(t)r together with plateau-free exact rational LDL⊤
certificates up to r = 8; and (iii) on the primal/Schrijver side, strict separation on 4-invariantmatched graphs breaking primal determinacy and an exact all-k, all-t ≥ 3 even-layer collapse
theorem ϑ(M2k (Kt )) = kt backed by a universal 4-term Lean SOS identity [3].

2

Sm -Cone Decomposition and Rational Congruence

Let S N denote real symmetric N ×N matrices. Recall Lovász’s dual and primal SDP programs [5, 7]:
ϑ̄(H) = min λ : B ⪯ λIN , Buu = 1 ∀u, Buv = 1 ∀{u, v} ∈ E(H) ,

(2)


ϑ(H) = min λ : B ⪯ λIN , Buu = 1 ∀u, Buv = 1 ∀{u, v} ∈
/ E(H) ,

(3)

 ⊤

(4)


ϑ(H) = max 1 X1 : X ⪰ 0, Tr(X) = 1, Xuv = 0 ∀{u, v} ∈ E(H) ,

and ϑ′ (H) restricts (4) further to entrywise non-negative matrices X ≥ 0, whereas replacing H by
H in (4) expresses ϑ̄(H) as a maximization forcing Xuv = 0 on non-edges of H.
For H = Mr (Km ) (m ∈ Z≥2 ), the symmetric group Sm acts on {0, . . . , m − 1} simultaneously
across all r layers while fixing the apex z. By convexity and Sm -averaging [1], optimal feasible
matrices B and X lie in the Sm -commutant: every (m×m) block between layers k and l (0 ≤ k, l < r)
equals akl Im + bkl (Jm − Im ) (with akl = alk , bkl = blk ), and layer-k-to-apex couplings equal ck 1m .
Theorem 2.1 (Sm -block diagonalization and rational congruence). Under Rm = R1m ⊕ 1⊥
m , any
Sm -invariant matrix M on V (Mr (Km )) splits orthogonally into:
2


1. An (r + 1) × (r + 1) symmetric-mode matrix Msym on layer averages and the apex, with
entries
√
(Msym )rr = dapex ;
(Msym )kl = akl + (m − 1)bkl (0 ≤ k, l < r),
(Msym )k,r = m ck ,
2. An r × r standard-representation matrix Mirrep repeated with multiplicity m − 1, having entries
(Mirrep )kl = akl − bkl (0 ≤ k, l < r).
√
Pre- and post-multiplying λIr+1 − Msym by D = diag(1, . . . , 1, m) eliminates all square roots and
yields an equivalent PSD constraint over Q[m], defining a smooth continuation Fer (t) and ϑer (t)
for any real parameter t ≥ 1 (agreeing with ϑ̄(Mr (Kt )) and ϑ(Mr (Kt )) at integers t ∈ Z≥2 and
matching Traverso Gianini [10] on arbitrary bases t = ϑ̄(G)):
Zsym (t) =

!

(r)

λIr − Msym (t)
−t c
⊤
−t c
t(λ − dapex )

⪰ 0,

Proof. The normalized vector √1m 1m has inner product

Zirrep (t) = λIr − Mirrep (t) ⪰ 0.
√

(5)

m ck with ck 1m , while akl Im +bkl (Jm −Im )

scales 1m by akl + (m − 1)bkl and 1⊥
b .
m by akl −
√
√ kl
semidefiniteness for

m > 0 and removes every

Congruence A 7→ DAD preserves positive
m, leaving polynomial dependence on m 7→ t.

In (2) on Mr (Kt ), the edge constraints fix akk = 1, b00 = 1, bk,k+1 = 1 (0 ≤ k ≤ r − 2), cr−1 = 1,
and dapex = 1, leaving akl (k < l), non-adjacent bkl (|k − l| ≥ 2), bkk (k ≥ 1), and ck (k < r − 1)
unconstrained.

3

Exact Algebraic Laws and Universal Bounds for F2 (t) and F3 (3)

Theorem 3.1 (Universal cubic and strong duality for F2 (t)). For every graph G with t = ϑ̄(G) ≥ 2
(and every real continuation parameter t ≥ 2), λ = F2 (t) = ϑ̄(M2 (G)) is the unique real root > t of
P2 (λ, t) := λ3 + (t − 3)λ2 − (t2 + 2t − 3)λ − (t3 − 5t2 + 3t + 1) = 0.

(6)

Equivalently, with δ = λ − t = F2 (t) − t > 0, δ is the unique positive real root of
Q2 (δ, t) := δ 3 + (4t − 3)δ 2 + (2t − 1)(2t − 3)δ − 1 = 0.
(7)
√
In particular, F2 (2) = 5 (P2 (λ, 2) = (λ − 1)(λ2 − 5)) and F2 (3) = 2 + sec(π/9) ≈ 3.064177772476
(λ3 − 12λ + 8 = 0).
Proof. Expanding P2 (t + δ, t) over Z[t, δ] directly yields Q2 (δ, t) (formalized over Z in Lean 4.36.0 as
p2_shift_eq_q2_int). Because 4t−3 > 0 and (2t−1)(2t−3) > 0 on [2, ∞) while Q2 (0, t) = −1 < 0
and limδ→∞ Q2 (δ, t) = +∞, Q2 (·, t) has a unique
q positive root δ ∈ (0, 1/3) (refined below in
δt
Theorem 3.2). Set λ = t + δ > 2 and define sr := λ−1
> 0. We exhibit explicit matching rank-1
dual and complementary primal PSD solutions achieving objective λ:
√
p
p
⊤
Dual feasibility: Take v =
δ, − t/(λ − 1), t(λ − 1) ∈ R3 and set Zsym (t) = vv⊤ ⪰ 0.
Matching (0, 0) entry λ − t = δ, (2, 2) entry t(λ − 1), and (1, 2) entry −t holds identically, while
(0, 1), (1, 1), and (0, 2) determine exact dual parameters
λ − 1 − t/(λ − 1)
b11 =
,
t−1

s

a01 = sr − (t − 1),

c0 = −

δ(λ − 1)
.
t

!

λ
1 − a01
Notice b11 uses division by t − 1 ≥ 1. For Zirrep (t) =
, since λ > 0 it suffices
1 − a01 λ − 1 + b11
that det Zirrep (t) = 0. Substituting a01 = sr − (t − 1) (so 1 − a01 = t − sr ) and eliminating sr
against s2r (λ − 1) = δt yields the exact polynomial resultant
Ressr s2r (λ − 1) − δt, (t − 1) det Zirrep = t2 (δ − 1)(δ + t)2 Q2 (δ, t).


3


Since 0 < δ < 1/3 and t ≥ 2, the prefactor t2 (δ − 1)(δ + t)2 is strictly nonzero. Moreover, clearing

the λ − 1 denominator gives (λ − 1)(t − 1) det Zirrep (sr ) = (λ − 1) feven (s2r ) + 2t(t − 1)sr (with
+2t(t −√1)sr odd in sr ), so flipping +sr 7→ −sr shifts (t − 1) det Zirrep by −4t(t − 1)sr < 0; at t = 2
(sr = ( 5 − 1)/2, (1 − a01 ) > 0) the positive root +sr > 0 annihilates det Zirrep , and continuity of
the unique positive root branch δ(t) ∈ (0, 1/3) preserves det Zirrep (t) = 0 and (Zsym , Zirrep ) ⪰ 0 for
every t ≥ 2.
Matching primal witness: Conversely, in the primal cone of (2) (where non-edges vanish:
⊤
⊤
X
X
b
a01 = bX
and set
11 = c0 = 0), choose Xirrep = uu ⪰ 0 along ker Zirrep with u = 1 − a01 , −λ
s
s
2
b
b
x01 = −(t − 1)Xirrep,01 = (t − 1)λ(1 − a01 ) > 0, x11 = Xirrep,11 = λ . Solving the linear nullspace
b sym v = 0 with X
b sym,02 = 0 uniquely fixes
equations X
xs00 = −

v1 s
sr
x = (t − 1)λ(1 − a01 ) > 0,
v0 01
δ

xs12 = −

v0 xs01 + v1 xs11
,
v2

xs22 = −

v1 s
x ≥ 0,
v2 12

tλ
with determinant xs00 xs11 − (xs01 )2 = xs01 λ sr (λ−1)
− (t − 1)(t − sr ) > 0 (as sr (t − 1)(t − sr ) < t


−1
b
for t ≥ 2, δ < ((2t − 1)(2t
√ − 3)) ), making Xsym ⪰ 0 (rank 2, m1 , m2 > 0,sm3 =s 0). Rescaling
b sym D gives Tr(X) = x + x + txs + (t −
back by D = diag(1, 1, t) to uncongruent Xsym = DX
00
11
22
b sym ⟩ + (t − 1)⟨Zirrep , X
b irrep ⟩ = 0,
b irrep,00 + X
b irrep,11 ) > 0 and zero complementary gap ⟨Zsym , X
1)(X
proving 1⊤ X1/ Tr(X) = λ = t + δ. At t = 3, P2 (λ, 3) = λ3 − 12λ + 8; setting λ = 2 + sec θ yields
2 cos(3θ) − 1 = 0, satisfied at θ = π/9.

Theorem 3.2 (Universal all-t ≥ 2 rational sandwich for F2 (t)). Let d(t) := (2t − 1)(2t − 3) and
D(t) := d(t)2 + 4t − 3. For every rational (and real) t ≥ 2, define
δhi (t) :=

1
,
d(t)

δlo (t) :=

d(t)
1
.
=
D(t)
d(t) + 4t−3
d(t)

Then δlo (t) < F2 (t) − t < δhi (t) universally for all t ≥ 2. Iterating the fixed-point relation
−1
δ = d(t) + (4t − 3)δ + δ 2
inside this sandwich further gives
F2 (t) = t +

1
4t − 3
−
+ O(t−7 ).
4t2 − 8t + 3 (4t2 − 8t + 3)3

Proof. Clearing denominators in Q2 (δhi , t) yields d(t)3 Q2 (δhi , t) = 1 + (4t − 3)d(t) > 0, formalized
universally for all t = n/q ≥ 2 in Lean 4.36.0 (q2_upper_bound_pos_hom). For δlo = d/D, using
d2 − D = −(4t − 3) twice gives
D(t)3 Q2 (δlo , t) = d3 + (4t − 3)d2 D + d2 D2 − D3
= d3 − (4t − 3)2 d2 − (4t − 3)3 = − 12t2 − 16t + 6 d(t)2 − (4t − 3)3 < 0,


since 3(12t2 − 16t + 6) = (6t − 4)2 + 2 > 0 for all t (quad12_pos) and 4t − 3 > 0 for t ≥ 2.
Both this lower-bound identity and negativity Q2 (δlo , t) < 0 are proved universally over Z in
Lean 4.36.0 (q2_lower_bound_neg_hom). Strict monotonicity of Q2 (·, t) on R>0 gives δlo < δ < δhi .
−1
Substituting δ = d−1 +O(t−5 ) into δ = d+(4t−3)δ+δ 2
yields δ = d−1 −(4t−3)d−3 +O(t−7 ).
Proposition 3.3 (Exact r = 3, t = 3 sextic (C05)). At (r, t) = (3, 3), λ = F3 (3) ≈ 3.004735259199
satisfies the irreducible degree-6 polynomial over Q
−λ6 + 12λ5 − 36λ4 + 8λ3 + 96λ2 − 96λ − 64 = 0,
bracketed cleanly over Q in 30047352591
, 30047352593
and certified from above by the exact rational
1010
1010
1878
SDP witness λhi = 625 = 3.0048 (C05).


4


Proof.
At r = p
3, t = 3, imposing rank-1
PSD criticality on both blocks Z√sym (3) = ww⊤ (w0 =
√
p
λ − 3, w2 = 3/(λ − 1), w3 = − 3(λ − 1)) and Zirrep (3) = uu⊤ (u0 = λ, with non-adjacent
irrep off-diagonal bkl − akl = uk ul ̸= 0, e.g., b02 − a02 = u0 u2 ≈ 2.60526 in C05) yields the coupled
KKT elimination equations 2u2k + wk2 = 3(λ − 1) (k = 1, 2) and uk uk+1 = 3 + wk wk+1 (k = 0, 1).
Gröbner elimination of (w0 , u0 , w
, u , w , u ) over Q[λ] produces the univariate resultant factor
1 1 2 2
2
3
λ (λ − 4)(λ − 12λ + 8) −p6 (λ) , isolating p6 (λ) = −λ6 + 12λ5 − 36λ4 + 8λ3 + 96λ2 − 96λ − 64.
Substituting λ = 2y gives the monic integer polynomial −p6 (2y)/64 = y 6 − 6y 5 + 9y 4 − y 3 − 6y 2 +
3y +1 ≡ y 6 +y 4 +y 3 +y +1 (mod 2), which is irreducible in F2 [y] (likewise −p6 (λ) ≡ λ6 +λ5 +10λ4 +
5λ3 + 8λ2 + 5λ + 12 (mod 13) is irreducible
over F13 , F19 , and F37 ); hence p6 is irreducible over Q.

30047352593
Sign change on 30047352591
,
is
kernel-checked
in Lean (cert_c05_r3_sextic).
1010
1010
Figure 1(a) displays F2 (t) − t, the proved rational band [δlo (t), δhi (t)], and exact LDL⊤ dual
SDP certificates C03–C04; Table 1 summarizes C01–C05.

Figure 1: (a) Exact universal cubic root F2 (t) − t sandwiched inside [δlo (t), δhi (t)] (Theorem 3.2)
together with exact LDL⊤ dual SDP certificates C03–C04. (b) Critical algebraic decay at t = 2
π
π2
−4 ), C06) versus exponential decay at rate ρ(t)r for t ∈ {2.5, 3, 4, 5}
(sec( 2r+1
) − 1 = 2(2r+1)
2 + O(r
alongside C07 exact rational LDL⊤ SDP certificates at t = 3 (r = 2, . . . , 8, descending to 3 +
9.535 × 10−9 ).

Table 1: Verified exact polynomial root brackets and Sm -reduced SDP rational upper bounds
(C01–C05).
Cert

(r, t) Minimal Polynomial / Criterion

C01
(2, 2)
C01/C03 (2, 3)
C04
(2, 4)
C04
(2, 5)
C04
(2, 6)
C05
(3, 3)

4

3

2

λ − λ − 5λ + 5 = 0
λ3 − 12λ + 8 = 0
λ3 + λ2 − 21λ + 3 = 0
λ3 + 2λ2 − 32λ − 16 = 0
λ3 + 3λ2 − 45λ − 55 = 0
Sextic in Prop. 3.3

Rational Bracket / λhi

Decimal

Audit

−10

(λlo , λhi ) gap < 10
2.23606798
Lean
λhi = 1532339/500000
3.064678
Lean
λhi = 40283/10000
4.028300 AST LDL⊤
λhi = 50159/10000
5.015900 AST LDL⊤
λhi = 60101/10000
6.010100 AST LDL⊤
 30047352591
30047352593
1878
,
, 625 3.00473526
Lean
1010
1010

Critical Algebraic vs. Exponential Layer Decay

A sharp dichotomy separates t = 2 from t > 2 as the generalized Mycielski depth r → ∞.
Theorem 4.1 (Critical Chebyshev law at t = 2 (C06)). For every r ≥ 1, Mr (K2 ) ∼
= C2r+1 , and
therefore


Fr (2) = ϑ̄(C2r+1 ) = 1 + sec

π
2r + 1


=2+
5

π2
π2
−4
+
O(r
)
=
2
+
+ Θ(r−3 ).
2(2r + 1)2
8r2

(8)


π
Equivalently, c = cos 2r+1
is the largest root of the Chebyshev auxiliary polynomial Vr (c) = 0
defined by V0 (c) = 1, V1 (c) = 2c − 1, Vk+1 (c) = 2c Vk (c) − Vk−1 (c).


Proof. Ordering vertices around the K2 rungs and apex (0, 0)–(0, 1)–(1, 0)–. . . –(r −1, ·)–z–(r −1, ·)–
. . . –(0, 0) identifies Mr (K2 ) isomorphically with C2r+1 . Lovász’s cycle formula [5] ϑ(C2r+1 ) =
(2r+1) cos(π/(2r+1))
π
and ϑ(C2r+1 )ϑ̄(C2r+1 ) = 2r + 1 give Fr (2) = 1 + sec( 2r+1
). For Chebyshev
1+cos(π/(2r+1))
π
2
factoring, cos((2r + 1)θ) + 1 = (cos θ + 1)Vr (cos θ) gives Vr (cos( 2r+1 )) = 0, while expanding
2

2

2

2

π
π
−4 ) = 2 + π − π + O(r −4 ).
sec(θ) − 1 = θ2 + O(θ4 ) at θ = 2r+1
yields 2 + 2(2r+1)
2 + O(r
8r2
8r3

Certificate C06 brackets Vr (c) to 10−11 for r = 2, . . . , 10 (checked in Lean for r = 2, . . . , 7:
F2 (2) ≈ 2.236068, F3 (2) ≈ 2.1099163, F4 (2) ≈ 2.0641778, F7 (2) ≈ 2.0223406; note also F2 (3) =
2 + sec(π/9) = 1 + F4 (2)).
For every t > 2, by contrast, the complementary SDP collapses exponentially toward t:
Theorem 4.2 (Coupled rank-1 shooting reduction and ρ(t)r decay ansatz for t > 2). For every
t > 2, define the contraction ratio
ρ(t) := (t − 1) −

q

2

t(t − 2)

= e−2 arccosh(t−1) ∈ (0, 1).

(9)

Restricting Theorem 2.1’s dual variables to coupled rank-1 blocks Zsym = ww⊤ ⪰ 0 (w =
(w0 , . . . , wr−1 , wr )⊤ ) and Zirrep = uu⊤ ⪰ 0 (u = (u0 , . . . , ur−1 )⊤ , fixing free non-adjacent shifts
bkl − akl = uk ul ̸= 0) enforces the exact step recurrence for 0 ≤ k ≤ r − 2:
2
(t − 1)u2k+1 + wk+1
= t(λ − 1),
uk uk+1 = t + wk wk+1 ,
(10)
√
√
(δ = λ − t > 0) and apex boundary
with initial datap
w0 = δ, u0 = t + δ p
r−1
r
wr−1 = (−1)
t/(λ − 1), wr = (−1) t(λ − 1) (satisfying wr−1 wr = −t). Eliminating uk , uk+1
from (10) yields the exact algebraic layer relation
2
wk+1
+ 2(t − 1)wk wk+1 + wk2 = 2tδ +

2 ) − (t − 2)w 2 w 2
tδ 2 − δ(wk2 + wk+1
k k+1
.
t−1

(11)

√
Around the δ → 0+ equilibrium (w∗ , u∗ ) = 0, t (where bkl − akl → t ̸= 0 and ak,k+1 → −(t − 1)),
√
the small-amplitude rescaling wk = (−1)k δ yk (y0 = 1) obeys the linearized transfer
equation
p
2
yk+1
− 2(t − 1)yk yk+1 + yk2 = 2t + O(δ) with characteristic roots µ± = (t − 1) ± t(t − 2) solving
µ2 − 2(t − 1)µ + 1 = 0, predicting exponential excess decay δ = w02 ≍ µ−2r
= ρ(t)r . Any real
+
fixed-point root of (10) unconditionally certifies Fr (t) ≤ λ, and for finite parameter pairs (t, r) this
exponential contraction is rigorously certified via C07–C08.
Proof. In (5) on Mr (Kt ), the diagonal constraint akk = 1 implies (Zsym )kk +(t−1)(Zirrep )kk = t(λ−
1) for every k ≥ 1, while nearest-neighbor fixed edges bk,k+1 = 1 give (Zirrep )k,k+1 − (Zsym )k,k+1 =
(1 − ak,k+1 ) − (−(ak,k+1 + t − 1)) = t. Substituting Zsym = ww⊤ ⪰ 0 and Zirrep = uu⊤ ⪰ 0
directly produces (10) (while setting unconstrained non-adjacent variables akl , bkl for |k − l| ≥ 2 via
akl +(t−1)bkl = −wk wl and akl −bkl = −uk ul ), with w02 = λ−t = δ, u20 = λ = t+δ, and (Zsym )rr =
t(λ − 1) = wr2 , (Zsym )r−1,r = −t = wr−1 wr . Note that naively zeroing non-adjacent irrep shifts
π
(bkl −akl = 0, making Zirrep tridiagonal) would drive λmin (Zirrep ) → t(1−2 cos r+1
) < 0 for all r ≥ 3
tδ−w2

as ak,k+1 → −(t−1), so full rank-1 coupling bkl −akl = uk ul → t is essential. Writing u2k = t+ t−1 k
2
(which holds both for k ≥ 1 by (10) and identically at k = 0 since w02 = δ gives t + tδ−δ
t−1 = t + δ = u0 )
√
and expanding (uk uk+1 )2 = (t + wk wk+1 )2 yields (11). Setting wk = (−1)k δ yk with δ ≪ 1 and
2
wk2 ≪ 1 cancels all O(δ 2 ) and quartic terms to yield yk+1
− 2(t − 1)yk yk+1 + yk2 = 2t + O(δ)
p
2
(choosing the alternating
branch y1 = (t − 1) + (t − 1) + 2t − 1 = 2t − 1 at leading order and
q
yk+1 = (t − 1)yk + t(t − 2)yk2 + 2t > µ+ yk ), so yk grows asymptotically at rate µk+ ; matching the
Θt (1) terminal amplitude |wr−1 | =

p

r
t/(λ − 1) gives δ = w02 ≍ µ−2r
+ = ρ(t) .

6


Note that the linearized scaling δ ≍ ρ(t)r is a local asymptotic derivation matching Traverso
Gianini’s decay law [10] rather than a proof of global all-r discriminant positivity or matching
primal lower bounds. Unconditional upper bounds at fixed parameters are provided directly
by our rank-1 solver and rational LDL⊤ certificates: numerical barrier and rank-1 solves give
(Fr (t) − t)/ρ(t)r → 5.7295, 12.8616, 32.9420 at t = 2.5, 3, 4, while Certificates C07 (t = 3, r = 2..8)
and C08 (t ∈ {4, 5, 6}, r = 2..6) verify exact rational LDL⊤ upper bounds tracking this exponential
decay cleanly without plateau: at t = 3, C07 certifies λhi − 3 = 6.739 × 10−2 (r = 2), 4.972 × 10−3
(r = 3), 3.586 × 10−4 (r = 4), 2.576 × 10−5 (r = 5), 1.850 × 10−6 (r = 6), 1.328 × 10−7 (r = 7),
785943772991
and 9.535 × 10−9 at r = 8 (λhi = 261981256831
, Figure 1(b)).

5

Primal Non-Determinacy and Exact Even-Layer Collapse

In contrast to ϑ̄, primal ϑ(Mr (G)) and Schrijver ϑ′ (Mr (G)) fail determinacy—even on 4-invariantmatched graphs—while cliques obey an exact all-layer parity transition.

5.1

Explicit Independent Packings and All-k, All-t ≥ 3 Even Collapse

Proposition 5.1 (Combinatorial independent packings (C16)). For any integer t ≥ 2 and r ≥ 1,
the set
[

Ir,t :=
Vℓ ∪ {z} if r is odd
1≤ℓ≤r−1
ℓ≡1 (mod 2)

is an independent set in Mr (Kt ) of cardinality ⌊r/2⌋t + (r mod 2). Hence α(M2k (Kt )) ≥ kt and
α(M2k+1 (Kt )) ≥ kt + 1.
Proof. Layers ℓ ≥ 1 carry no internal edges, and non-consecutive odd layers have no edges between
them. When r = 2k is even, layer r − 1 = 2k − 1 belongs to I2k,t , so the apex z is adjacent to I2k,t
and excluded, giving |I2k,t | = kt. When r = 2k + 1 is odd, the highest layer included in I2k+1,t is
2k − 1 = r − 2, which has no edges to z, allowing z to join I2k+1,t for total size kt + 1.
Theorem 5.2 (All-k, all-t ≥ 3 exact even-layer collapse (C09–C10)). For every integer k ≥ 1 and
every real continuation parameter t ≥ 3, the St -reduced primal Lovász program satisfies ϑe2k (t) = kt.
Consequently, for every integer clique Kt with t ≥ 3 and every k ≥ 1,
ϑ M2k (Kt ) = α M2k (Kt ) = kt.


(12)

Proof. For integer t, Proposition 5.1 gives ϑ(M2k (Kt )) ≥ kt (and restricting the symmetric primal
witness Xsym to uniform indicator on I2k,t achieves kt for real t ≥ 3). For the matching upper
bound λ = kt, construct an explicit St -invariant dual matrix B in (3) with Buu = 1, non-edges
fixed at 1 (meaning aℓm = 1 throughout, bmm = 1 for m ≥ 1, non-adjacent bℓm = 1, and cℓ = 1 for
0 ≤ ℓ ≤ 2k − 2), and free edge parameters bℓm = 1 + xℓm (for V0 and interlayer pairs) and apex
coupling c2k−1 defined over Q by:
x00 = x01 = −

kt
,
t−1

x2j−1,2j = x2j,2j+1 = −

kt
2(t − 1)

(1 ≤ j ≤ k − 1),

c2k−1 = −(k − 1).

Under Theorem 2.1, (t − 1) cancels identically in Zsym (t), yielding a matrix free of (t − 1)
denominators:
1. Standard irrep Gershgorin bound (even_collapse_gershgorin_all_t): Because
aℓm = 1 identically, (Mirrep )ℓm = 1 − bℓm = −xℓm is supported solely on (0, 0), (0, 1),
2kt
and consecutive pairs (ℓ, ℓ + 1) (ℓ ≥ 1). Every row of Mirrep has absolute row sum at most t−1
2kt
3kt
kt
(row 0 sums to t−1
, intermediate rows sum to at most 2(t−1)
, and row 2k − 1 sums to 2(t−1)
kt
2kt
at k ≥ 2 or t−1
at k = 1). Whenever t ≥ 3, t−1
≤ kt, hence Zirrep (t) ⪰ 0 by Gershgorin’s
theorem.

7


2. Symmetric-mode parity Schur complement: Reordering layers into k odd layers
O = {1, 3, . . . , 2k − 1} and k + 1 even-plus-apex
indices E = {0, 2, . . . , 2k − 2} ∪ {z} (with
√
the congruence D = diag(1, . . . , 1, t) already absorbed into the z row and column of Zsym
in (5)), every O × O pair is a non-edge
(x = 0), so ZOO = ktIk − tJk has ker(ZOO ) = R1k

+
1
and pseudoinverse ZOO
= kt
Ik − k1 Jk . Crucially, ZEO 1k = 0 holds in every row:
• Row 0: (Zsym )0,1 = −t − (t − 1)x01 = (k − 1)t and remaining k − 1 entries are −t,
summing to 0.
• Row 2p (1 ≤ p ≤ k − 1): adjacent entries (2p, 2p ± 1) equal −t + kt
2 and the remaining
k − 2 entries equal −t, summing to 2(−t + kt/2) − (k − 2)t = 0.
• Apex row z: entry (z, 2k − 1) equals −t c2k−1 = (k − 1)t while the k − 1 remaining
entries (z, 1), . . . , (z, 2k − 3) equal −t, summing to (k − 1)t − (k − 1)t = 0!
+
1
Thus ZEO ZOO
ZOE = kt
ZEO ZOE , and the congruent Schur complement Seven (k, t) := ZEE −
1
is
a
purely
tridiagonal
(k + 1) × (k + 1) matrix whose 4×-scaled quadratic form
Z
Z
EO
OE
kt
on v = (v0 , . . . , vk−1 , vz ) equals:

4 v⊤ Seven (k, t) v = kt(2v0 − v1 )2 + kt

k−2
X

(vj − vj+1 )2 + kt(vk−1 − 2vz )2 + 4tk(t − 2) vz2 (13)

j=1

(reducing to 4t(v0 − vz )2 + 4t(t − 2)vz2 when k = 1). Moreover, its Gaussian elimination pivots
are
kt
d0 = kt,
d1 = d2 = · · · = dk−1 = ,
dk = kt(t − 2) > 0,
(14)
4
proved for all k ≥ 1, t ≥ 2 in Lean 4.36.0 via
even_collapse_matrix_eq_sos_k1, even_collapse_matrix_eq_sos,
and even_collapse_sos_nonneg, with 4Seven (k, t) Bareiss checks for k = 1..6, t = 3
(cert_c09_schur_k1..k6) and full (2k + 1) × (2k + 1) Zsym Schur reconstruction verified in
C09–C10.
Since ZOO ⪰ 0, ZEO 1k = 0, Seven (k, t) ≻ 0, and Zirrep (t) ⪰ 0 (strictly ≻ 0 for all t ≥ 3 by Taussky’s
theorem on irreducible diagonally dominant matrices, and explicitly verified in C09), we obtain
B ⪯ ktI2kt+1 .
Remark 5.3 (Sub-3 phase transition and odd-layer Lovász lifts). Notice that Theorem 5.2’s
fixed-parameter dual ansatz (c2k−1 = −(k − 1), x00 = −kt/(t − 1)) retains irrep feasibility down to
t = φ2 ≈ 2.61803 (phi2_bracket in C11), whereas re-optimizing x00 (e.g.,
x00 = −t/(t − 1)2 at
√
k = 1) extends exact collapse down to critical thresholds tc (2) = 1 + 2 ≈ 2.41421 (certified in
C11), tc (4) ≈ 2.44980, and tc (6) ≈ 2.45057 (computed numerically in Figure 2(b)), below which
Mirrep violates λmax ≤ kt. Conversely, at odd layers r = 2k + 1, we establish strict Lovász lifts
ϑ(M2k+1 (Km )) > km + 1 across five explicitly certified finite instances (3, 2), (3, 3), (3, 4), (3, 5),
and (5, 3) in C12 (matrix PSD and target_lb compiled in Lean; exact ratios in Table 2 and
Figure 2(a)), supporting the conjecture that strict odd lifts hold for all k ≥ 1, m ≥ 2.

8


Figure 2: (a) Alternating parity sawtooth ϑer (t) − ⌊r/2⌋t showing exact all-k collapse to 0 on even
depths r ∈ {2, 4, 6} for t ∈ {2.5, 3, 4} versus strict odd-layer lifts > 1 (circled: C12 exact rational
witnesses). (b) Critical even-layer collapse thresholds tc (2k) ≈ 2.414–2.451 vanishing identically
across all t ≥ 3.

Table 2: Exact rational primal/Schrijver PSD matrix witnesses (C11–C14) and non-complete
complementary duals (C15). For Lean-audited rows, bareissPosInt verifies X ≻ 0 and
checkPrimalMatrixInt verifies 1⊤ X1/ Tr(X) > target_lb in Lean, while the exact reduced
ratios above are verified on the same matrices in AST-pure Python.
Cert

Graph H

N

α(H) / Target Exact Certified Rational Bound

C11
M2 (K2 ) ∼
5
2
= C5
C12
M3 (K2 )
7
3
C12/C14
M3 (K3 )
10
4
C12
M3 (K4 )
13
5
C12
M3 (K5 )
16
6
C12
M5 (K3 )
16
7
C13
M2 (K2 + K1 )
7
ϑ ≤ 4.01
C13
M2 (C4 )
9
4 √
C15
M2 (P4 ), M2 (K2,3 ) 9, 11
F2√
(2) = 5
C15
M2 (C5 ), M2 (W5 ) 11, 11 F2 ( 5), F2 (3)

5.2

ϑ ≥ 8945/4001 ≈ 2.235691
ϑ ≥ 4740/1429 ≈ 3.317005
ϑ′ ≥ 27407/6673 ≈ 4.107148
ϑ ≥ 10117/2001 ≈ 5.055972
ϑ ≥ 24147/4003 ≈ 6.032226
ϑ ≥ 142243/20047 ≈ 7.095476
λhi = 401/100 = 4.01
ϑ′ ≥ 10389/2501 ≈ 4.153938
ϑ̄ ≤ 1119/500 = 2.238
ϑ̄ ≤ 2401/1000, 1533/500

Audit
Lean Bareiss
Lean Bareiss
Lean Bareiss
Lean Bareiss
Lean Bareiss
AST Bareiss
AST Bareiss
Lean Bareiss
AST Bareiss
AST Bareiss

Strict Matched-Base Separation Breaking Primal Determinacy

Theorem 5.4 (Matched-base primal and Schrijver separation (C13)). Both G1 = K2 + K1 (3
vertices) and G2 = C4 (4 vertices) satisfy
α(Gi ) = ϑ′ (Gi ) = ϑ(Gi ) = ϑ̄(Gi ) = 2
(i = 1, 2),
√
so ϑ̄(M2 (G1 )) = ϑ̄(M2 (G2 )) = F2 (2) = 5. Yet their primal Lovász and Schrijver numbers separate
strictly:


401
4 = α M2 (G1 ) ≤ ϑ′ M2 (G1 ) ≤ ϑ M2 (G1 ) ≤
= 4.01
100


10389
< 4.153938 <
≤ ϑ′ M2 (G2 ) ≤ ϑ M2 (G2 ) .
2501
∼
Proof. Since both K2 + K1 and C4 = K2,2 are bipartite with α = χ̄ = 2, Knuth’s sandwich

theorem [4] pins all four base invariants to 2. For M2 (K2 + K1 ) (7 vertices), certificate C13 supplies
an explicit symmetric integer dual matrix B1 (entries in {1, −3}) satisfying 401
100 I7 − B1 ≻ 0 via exact
Bareiss minors. For M2 (C4 ) (9 vertices), C13 supplies an entrywise non-negative rational PSD
matrix X2 ≥ 0 zeroed on edges of M2 (C4 ), compiled directly in Lean (cert_c13_m2_c4_schrijver
9


10389
⊤
checking X2 ≻ 0 and ratio > 4145
1000 ) with exact AST-pure Python ratio 1 X2 1/ Tr(X2 ) = 2501 >
4.1539.

Figure 3(a) contrasts this separation (∆ > 0.143) against the invariance of ϑ̄(Mr (G)), while
Figure 3(b) shows C15’s exact rational dual certificates for four non-complete base graphs
(P4 , K2,3 , C5 , W5 = K1 + C4 ) lying tightly on the universal F2 (t) cubic curve.

Figure 3: (a) √
Matched-base separation: K2 + K1 and C4 agree on (α, ϑ, ϑ′ , ϑ̄) = (2, 2, 2, 2) and
ϑ̄(M2 (G)) = 5, whereas ϑ(M2 (K2 + K1 )) ≤ 4.01 < 4.1539 < ϑ′ (M2 (C4 )) (C13, gap ∆ >
0.143), alongside ϑ′ (M3 (K3 )) > 4.107 (C14). (b) Non-complete base graphs P4 , K2,3 , C5 , W5 (C15)
confirming the universal F2 (t) envelope.

6

Formal Verification and Reproducibility Audit

Every computational and algebraic claim is backed by a two-layer audit executed on native Linux
(ovh-compute):
• AST-Pure Zero-Float Python (scripts/verify_mycielski_theta.py, pytest): An
AST walker forbids all floating-point literals, float() calls, and true-division / operators.
All 16 SHA-256-sealed JSON certificates (C01–C16) pass 69/69 parametrized pytest checks
enforcing matrix symmetry (M = M ⊤ ), exact Fraction arithmetic, fraction-free integer
Bareiss minor elimination, and full (2k + 1) × (2k + 1) congruent Zsym Schur reconstruction
in C09–C10.
• Lean 4.36.0 Init-Only Kernel (lean/MycielskiTheta49/*.lean): Compiled with
-DwarningAsError=true with zero Mathlib, zero sorry, and zero native_decide. Auditing all 38 theorems via #print axioms establishes: (i) 14 polynomial, Chebyshev, and
r = 2 Sylvester certificate theorems depend on no axioms whatsoever; (ii) 8 universal algebraic
theorems depend only on [propext, Quot.sound]:
– even_collapse_matrix_eq_sos_k1, even_collapse_matrix_eq_sos,
– even_collapse_gershgorin_all_t, sylvester2Pos_sound,
– p2_shift_eq_q2_int, q2_upper_bound_pos_hom,
– q2_lower_bound_neg_hom, and quad12_pos;
(iii) 16 theorems rely only on standard [propext, Classical.choice, Quot.sound] with
neither sorryAx nor Lean.ofReduceBool:
– even_collapse_sos_nonneg, even_collapse_matrix_nonneg_k1,
even_collapse_matrix_nonneg;
10


– 7 primal Bareiss PSD certificates (cert_c11_c5_primal,
cert_c12_*, cert_c13_*, cert_c14_*);
– 6 C09 Schur theorems (cert_c09_schur_k1..k6).
Soundness of sylvester2Pos is proved in Lean, while finite-list bareissPosInt
and sylvester3Pos evaluators are cross-checked against our AST-pure exact-Q verifier.

7

Conclusion and Open Questions

We have determined the closed-form cubic governing ϑ̄(M2 (G)), proved a universal all-t ≥ 2 rational
sandwich in Lean 4.36.0, characterized the critical Chebyshev-to-exponential ρ(t)r layer decay
transition, and uncovered a sharp parity phenomenon for primal ϑ(Mr (Kt ))—collapsing identically
to α(M2k (Kt )) = kt for all k ≥ 1, t ≥ 3 while separating 4-parameter-matched graphs K2 + K1
and C4 .
Three open questions invite further work: (i) proving the global limit limr→∞ (Fr (t) − t)/ρ(t)r =
C ∗ (t) uniformly for all t > 2, (ii) establishing strict odd-layer Lovász lifts ϑ(M2k+1 (Km )) > km + 1
for all k ≥ 1, m ≥ 2, and (iii) computing the exact limiting even-collapse threshold tc (∞) =
limk→∞ tc (2k) ≈ 2.451.

References
[1] Stephen Boyd and Lieven Vandenberghe. Convex Optimization. Cambridge University Press,
2004.
[2] Bence Csonka and Gábor Simonyi. Shannon capacity, Lovász theta number and the Mycielski construction. IEEE Transactions on Information Theory, 70(11):7632–7646, 2024.
arXiv:2312.09224.
[3] Leonardo de Moura and Sebastian Ullrich. The Lean 4 theorem prover and programming
language. CADE-28, Lecture Notes in Computer Science 12699, Springer, 2021.
[4] Donald E. Knuth. The sandwich theorem. Electronic Journal of Combinatorics, 1:A1, 1994.
[5] László Lovász. On the Shannon capacity of a graph. IEEE Transactions on Information
Theory, 25(1):1–7, 1979.
[6] Jan Mycielski. Sur le coloriage des graphes. Colloquium Mathematicum, 3(2):161–162, 1955.
[7] Alexander Schrijver. A comparison of the Delsarte and Lovász bounds. IEEE Transactions
on Information Theory, 25(4):425–429, 1979.
[8] Michael Stiebitz. Beiträge zur Theorie der färbungskritischen Graphen. Habilitationsschrift,
Technische Hochschule Ilmenau, 1985.
[9] Claude Tardif. The fractional chromatic number of cones over graphs. Journal of Graph
Theory, 38(2):87–94, 2001.
[10] Juan Pablo Traverso Gianini.
The Lovász theta number of generalized Mycielski graphs. Preprint (github.com/jtraverso/generalized-mycielski-theta; Palomar
PALOMAR-2026-12-10-000019), 2026. Establishes exact determinacy of complementary
ϑ̄(Mr (G)) = Fr (ϑ̄(G)) via (r + 1), r block SDP reduction, characterizes the r = 3 sextic, and
derives O(r−2 ) vs. exponential decay.

11

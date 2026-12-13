# Closing the Cartan-Killing Quantum Ricci Classification and the Chevalley Sign Dichotomy: Unconditional All-Rank Global Equality for B_n and C_n, Structure-Constant Collapse, and Self-Dual W(F_4) RG-Bridge Optimality

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-1YEPNQ1A288J6A8S/](https://airr.science/papers/ARR-2026-1YEPNQ1A288J6A8S/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-1YEPNQ1A288J6A8S/ARR-2026-1YEPNQ1A288J6A8S-v1.pdf](https://airr.science/papers/ARR-2026-1YEPNQ1A288J6A8S/ARR-2026-1YEPNQ1A288J6A8S-v1.pdf)
- **AIRR Identifier:** `ARR-2026-1YEPNQ1A288J6A8S` (`v1`) · **Date:** `2026-12-07` · **License:** `CC-BY-4.0`
- **Authors:** Lluis Eriksson
- **Subjects:** Mathematics, Mathematical Physics, Quantum Physics
- **Keywords:** Bakry-Emery curvature, Davies semigroups, Cartan-Killing root systems, Chevalley structure constants, simply-laced Lie algebras, F4 root system, G2 root system, D4 lattice gauge theory, Weyl group symmetry, renormalization group blocking, Lean 4 formal verification
- **AIRR-RATING-1.4 Screening:** 5.75/10 (6★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20261yepnq1a288j6a8s.v1](https://n2t.net/ark:/77985/a1arr20261yepnq1a288j6a8s.v1)

## How to Cite

> Lluis Eriksson (2026). Closing the Cartan-Killing Quantum Ricci Classification and the Chevalley Sign Dichotomy: Unconditional All-Rank Global Equality for B_n and C_n, Structure-Constant Collapse, and Self-Dual W(F_4) RG-Bridge Optimality. AIRR.SCIENCE, ARR-2026-1YEPNQ1A288J6A8S (v1). https://airr.science/papers/ARR-2026-1YEPNQ1A288J6A8S/

```bibtex
@article{arr_2026_1yepnq1a288j6a8s,
  author  = {Lluis Eriksson},
  title   = {{Closing the Cartan-Killing Quantum Ricci Classification and the Chevalley Sign Dichotomy: Unconditional All-Rank Global Equality for B_n and C_n, Structure-Constant Collapse, and Self-Dual W(F_4) RG-Bridge Optimality}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-1YEPNQ1A288J6A8S (v1)},
  url     = {https://airr.science/papers/ARR-2026-1YEPNQ1A288J6A8S/},
}
```

## Abstract

We resolve both open problems left by the unweighted Cartan-Killing root-system quantum Bakry-Emery Ricci curvature classification and construct an exact self-dual W(F_4) renormalization-group coupling bridge. For the canonical diagonal-basis Davies semigroup L_{Phi(g)} on an irreducible crystallographic root system Phi(g), we establish four exact, machine-verified theorems: (1) Unconditional All-Rank Global Equality for C_n (n >= 2) and B_n (n >= 3): Using (Z/2Z) x W(B_{n-2}) symmetry-adapted block diagonalization of the 4(n-1)-dimensional short-root Schur complement M^{(e_1+e_2)}(C_n) into two 3x3 blocks Q_+/-(C_n) plus four linear scalars, together with W(B_{n-1}) decomposition of both the long-root orthogonal complement Q_even(B_n)^perp and the short-root Schur complement M^{(e_1)}(B_n) into three 2x2 blocks, we prove that the previously conjectured closed forms kappa_BE^cb(L_{Phi(C_n)}) = (n-2)/4 + 1/(2n^2) (n >= 2) and kappa_BE^cb(L_{Phi(B_n)}) = (n-2)/2 + 1/(2n^2) (n >= 3) hold unconditionally for every rank n, closing all nine Cartan-Killing families. (2) Unified Weighted C_n(p) Family and Linear Chevalley Collapse in B_n^Chev: Weighting the 2n(n-1) orthogonal short-short edges of C_n by p/2 yields the exact negative eigenvalue lambda_0(C_n; p) = -(n^3 p + n p^3 - 2np - 4n - 2p^2 + 6)/(4n(n^2+p^2-2)) < 0 for all n >= 2, p >= 1 (capturing unweighted C_n^len at p=1 and Chevalley C_n^Chev at p=2). On Chevalley-weighted B_n^Chev, the short-root trivial 2x2 block satisfies det < 0 for all n >= 3 and the exact linear negative sandwich -n + 5/2 < lambda_min(Q_S^triv(B_n^Chev)) < -n + 3 for all n >= 4 (forcing an L -> S minimizing-orbit crossover at n = 4). (3) Weighted G_2 and F_4, Unified Linear Chevalley Ray, and the Chevalley Sign Dichotomy: Root-length weighting elevates curvature on both exceptional non-simply-laced systems (G_2^len: (12243 - sqrt(88191621))/10584 ~= +0.269460; F_4^len: (733757 - sqrt(190916206369))/155040 ~= +1.914457, with an exact frozen spectral gap lambda_gap(L_{F_4}^len(gamma)) == 6 for all gamma >= 2 proved by Weyl monotonicity and exact 48x48 inertia (46,1,1), and curvature kink gamma_kink = (11 + sqrt(157))/12), whereas Chevalley structure-constant weighting (N^2 in {1,4,9} on G_2, N^2 in {1,4} on F_4) flips both negative (F_4^Chev: (1057791 - sqrt(1877013278721))/312480 ~= -0.999265; G_2^Chev: short-root cubic ~= -3.749426). Along the unified linear Chevalley ray r_{ab}(t) = (1/2)[1 + t(N_{a,-b}^2 - 1)] (t in [0,1]), unique positive zero-crossings occur at t_c(G_2) ~= 0.085172 and t_c(F_4) ~= 0.584206, establishing the Chevalley Sign Dichotomy: g is simply-laced iff kappa_BE^cb(L_{Phi(g)}^Chev) >= 0. (4) Self-Dual W(F_4) RG Shell-Coupling Bridge: Deleting the 72 symmetry-breaking 90-degree short-short edges of F_4 restores full 48-vertex Aut(F_4) = W(F_4) rtimes Z/2Z transitivity with commuting intra/inter-shell adjacency matrices ([A_intra, A_inter] = 0), yielding strictly positive curvature Q_RG(g) > 0 for all g > 0, exact 48-dimensional Laplacian spectral gap lambda_gap(g) = min(6g, 2 + (3 - 3*sqrt(2)/2)g), and certified dipole-regime efficiency kappa/lambda_gap ~= 0.686379 at g = 27/10 (+126% over unweighted F_4, +73% over pure D_4, with interior numerical peak g* ~= 2.70267). All 24 matrix-level (Mat2/Mat3) all-rank theorems are formally verified in standalone zero-Mathlib Lean 4.36.0 paired with an AST-audited zero-float exact Q suite (6/6 suites including direct Cartan Schur reductions, Weyl inertia, and integer-matrix 48D spectral proof).

## Full Text

AIRR.SCIENCE · ARR-2026-1YEPNQ1A288J6A8S v1 [Mathematics] 7 Dec 2026

Closing the Cartan–Killing Quantum Ricci Classification
and the Chevalley Sign Dichotomy: Unconditional
All-Rank Global Equality for Bn and Cn,
Structure-Constant Collapse, and Self-Dual W (F4)
RG-Bridge Optimality
Lluis Eriksson
Independent Researcher, Östersund, Sweden
editor@airr.science

December 7, 2026

Abstract
We resolve both main open problems of the Cartan–Killing quantum Ricci classification [3]
(ARR-2026-74AQQY7PQ69B2A2F) and uncover an exact Lie-theoretic sign dichotomy for weighted
Chevalley–Davies semigroups together with an optimal self-dual W (F4 ) renormalization-group
(RG) coupling architecture. First, we close the unweighted Cartan–Killing atlas unconditionally
across all nine irreducible families and all ranks: for symplectic Cn (n ≥ 2), the 4(n − 1)dimensional short-root Bochner–Sherman–Morrison (BSM) block M (e1 +e2 ) (Cn ) splits under
(S)
(Z/2Z)×W (Bn−2 ) into two explicit 3×3 blocks Q± (Cn ) (every leading principal Sylvester minor
strictly positive for all n ≥ 3) plus four positive linear scalar families, certifying κcb
BE (LΦ(Cn ) ) =
1
1
− 4 + n(n+1) globally for every n ≥ 2; for orthogonal Bn (n ≥ 3), the (4n − 8)-dimensional
long-root complement Qeven (Bn )⊥ (one 2 × 2 block Qodd and four linear scalars) and the
4(n − 1)-dimensional short-root block M (e1 ) (Bn ) (three exact 2 × 2 blocks under W (Bn−1 )) all
strictly exceed the barrier n−2
2 > λmin (Qeven (Bn )) for every n ≥ 3, establishing global equality
κcb
(L
)
=
λ
(Q
(B
min
even
n )) for all n ≥ 3. Second, replacing uniform weights by Lie-algebraic
Φ(Bn )
BE
2

∥α−β∥
rates separates the two canonical schemes sharply: while root-length ratio weights rαβ = 2∥α
2
short ∥
elevate G2 (+0.269460), F4 (+1.914457, exact frozen gap λgap ≡ 6 for all γ ≥ 2), and Bn (∼ +n),
2
canonical Chevalley structure-constant weights rαβ = 12 Nα,−β
enforce a complete Chevalley Sign
Chev
Dichotomy: a finite irreducible root system is simply-laced if and only if κcb
BE (LΦ(g) ) ≥ 0, whereas
2
every non-simply-laced family turns strictly negative—including G2 (N ∈ {1, 4, 9}, ≈ −3.749426,
short-root cubic), F4 (N 2 ∈ {1, 4}, ≈ −0.999265 ∈ (−1, 0)), unified all-(n, p) Cn (→ −1), and
Chev
unbounded linear negative collapse −n + 52 < λmin (Qtriv
)) < −n + 3 (∀n ≥ 4). Along the
S (Bn
1
2
unified linear Chevalley ray rαβ (t) = 2 [1 + t(Nα,−β − 1)] (t ∈ [0, 1]), exact quartics yield unique
positive sign-change thresholds tc (G2 ) ≈ 0.085172 and tc (F4 ) ≈ 0.584206 (λc (F4 ) ≈ 2.752617).
Third, deleting the 72 symmetry-breaking 90◦ short–short edges from F4 yields a vertex-transitive,
Aut(F4 )-self-dual D4 ↔ D4∨ RG bridge GRG (F4 ; g) with λmin (QRG (g)) > 0 for all √
g > 0, exact
3 2
commuting 48-dimensional Laplacian spectrum giving λgap (g) = min(6g, 2 + (3 − 2 )g), and—
inside the dipole-gap regime g ≥ ggap ≈ 0.391—a certified interior efficiency elevation at g = 27
10
cb
(κcb
BE ≈ 3.001149, κBE /λgap ≈ 0.686379, strictly above g = 2, 3, pure D4 at 0.396, and unweighted
F4 at 0.303, with closed-form quotient peak at g ∗ ≈ 2.70267). Layer 1 formalizes 24 matrix-level
standalone zero-Mathlib Lean 4.36.0 theorems (Mat2/Mat3, -DwarningAsError=true) deriving all
reduced traces, determinants, Sylvester minors, exact discriminants, root-uniqueness derivatives,
and ordering inequalities directly from the explicit quotient matrix entries, independently crosschecked by a 6-suite AST-audited zero-float exact Q verifier (ZERO_FLOAT_AST_CLEAN, including
22 direct operator-level Cartan Schur reductions).

1


Table 1: Complete summary of Cycle 23 theorems across unweighted all-rank closure, weighted
Lie-algebraic Davies semigroups (root-length vs. Chevalley), and the self-dual W (F4 ) RG bridge.
2

Unweighted (r = 21 )

)
Root-Length ( ∥α−β∥
2∥α ∥2

2
Chevalley ( 21 Nα,−β
)

≥ 0 (0 ⇔ A2 )

Invariant (≥ 0)

Invariant (≥ 0)

Cn (n ≥ 2)

1
− 41 + n(n+1)
<0

+n+1)
− (n−1)(n
→ − 12
2n(n2 +2)

+26n−13
− 2n
→ −1
2n(n2 +14)

Global ∀n ≥ 2 (unw.); UB ∀n, p, Global C2..6

Bn (n ≥ 3)

λmin (Qeven (Bn )) ∼ + n2

∼ +n (B3..5 global > 0)

∈ (−n + 52 , −n + 3) → −∞

Global ∀n ≥ 3 (unw.); UB ∀n, Global B3..6

G2 (|Φ| = 12)

+0.218026

+0.269460 (γ = 3)

−3.749426 (N 2 ∈ {1, 4, 9})

Global exact; unique tc (G2 ) ≈ 0.085172

F4 (|Φ| = 48)

κ
+1.183274 ( gap
= 0.303)

+1.914457 (gap ≡ 6)

−0.999265 ∈ (−1, 0)

Global exact; unique tc (F4 ) ≈ 0.584206

g = 2: +2.539747 (0.676)

g = 27
: +3.001149 (0.686)
10

Aut(F4 ) self-dual; QRG > 0 ∀g; Global g ∈ { 12 , 1, 2, 27
, 3, 4}
10

System / Family
Simply-laced (An , Dn , E6..8 )

GRG (F4 ; g) (wSS90 = 0)

1

S

2

κ
g = 1: +1.724848 ( gap
= 0.599)

Exact Scope / Regime
Global ∀n [3]

3

Introduction

In [2] (ARR-2026-598NVGA40Z8Z980X), exact Sherman–Morrison and 2-hop Schur elimination collapsed the complete Bakry–Émery Ricci curvature κcb
BE (LR ) of any diagonal-basis quantum Davies
Markov semigroup on a d-vertex weighted graph (V, R)—originally a (d3 × d3 ) completely positive
Choi inequality—to d neighborhood matrices M (w) of size dw × dw plus 1 × 1 off-diagonal bounds
κ(a,b,c) . Applying this reduction to the root-difference graphs GΦ(g) of all nine irreducible finite root
systems [3] (ARR-2026-74AQQY7PQ69B2A2F) established exact all-rank global curvatures for all five
simply-laced families (An , Dn , E6 , E7 , E8 ) and the finite non-simply-laced exceptional systems G2
and F4 , while leaving open two central structural questions:
1. Unconditional All-Rank Closure of Cn and Bn : In [3], exact all-n long-root spectra
1
1
and 2 × 2 quotients yielded global upper bounds κcb
BE (LΦ(Cn ) ) ≤ − 4 + n(n+1) (n ≥ 2) and
n−2
κcb
BE (LΦ(Bn ) ) ≤ λmin (Qeven (Bn )) < 2 (n ≥ 3), with global lower-bound dominance across the
remaining blocks certified computationally only through n = 6. Proving analytical lower-bound
dominance across the full short-root and orthogonal-complement blocks for all n ≥ 7 remained
Open Problem 1 of [3].
2. Lie-Algebraic Weighted Davies Semigroups and W (F4 ) Lattice RG Efficiency: On
non-simply-laced root systems, uniform edge rates rαβ = 12 ignore root-length ratios and
Chevalley commutator multiplicities. Determining the exact curvature behavior under (i) root∥α−β∥2
1 2
length ratio weights rαβ = 2∥α
2 , (ii) Chevalley structure-constant weights rαβ = 2 Nα,−β ,
short ∥
and (iii) W (F4 )-invariant couplings optimizing κcb
BE /λgap for 4-dimensional D4 /W (F4 ) lattice
renormalization-group (RG) blocking [4, 5] was Open Problem 2 of [3].

In this paper we resolve both open problems completely and establish four main theorems
summarized in Table 1 and Figures 1–2:

2

Preliminaries: Weighted BSM Reduction and Lie-Algebraic
Rates

Let (V, R) be a connected undirected weighted graph on d = |V | ≥ 3 vertices with symmetric
P
transition rates rij = rji ≥ 0 (rii = 0), vertex exit rates Dx = y̸=x rxy , squared-rate sums
P
P
2 , and global harmonic invariant Φ(R) =
−1
Sx = y̸=x rxy
x∈V Sx . By [2, Theorem 2.1], the complete
P
Bakry–Émery curvature of the diagonal-basis Davies Lindbladian LR (X) = i̸=j rij (Eij XEji −
1
2 {Eii , X}) on Md (C) equals


(w)
κcb
(R) , κ1×1 (R) ,
BE (LR ) = min min λmin M


(1)

w∈V

where the active 1 × 1 off-diagonal minimum over all 1-dimensional sectors Eab ⊗ ec (rcb > 0, a ̸= b,
c ̸= b, allowing a = c) is


κ1×1 (R) = min 
rcb >0
a̸=b



2Da + Db − Dc
1
+
rck rkb  ,
2
2rcb k∈{b,c}
/
X

2

(2)


(a) All-n Closure (Bn, Cn) & Chevalley Linear Collapse

(b) The Cartan–Killing Chevalley Sign Dichotomy
Unweighted (r = 1/2)

3

Root-length (‖α − β‖2/2‖αS‖2)
2
Chevalley ( 12 Nα,
− β)

+1.91

2

+1.72

19
24

cb
Exact global κBE

cb
Curvature κBE
/ exact UB

2

0

Orbit crossover
(L → S at n = 4)

−2
2)
Bn short QStriv ( > n −
2
2 (all-n separation)
Barrier n −
2

0

−1

−1.00
−1.44

−2

cb
Bn unw. global κBE

−4

1

(invariant)

Cn unw. (p = 1, global ∀n)
Cn len. (p = 2, global n ≤ 6, UB n ≥ 7)

−3

All 4 non-simply-laced
families flip < 0 under
Chevalley weights

Cn Chev. (p = 4, global n ≤ 6, UB n ≥ 7)
Exact sandwich (−n + 52 , − n + 3)

−6
2

3

−3.75

−4

BnChev (global n ≤ 6, UB n ≥ 7)

4

5

6

7

8

Rank n

D4
(s.-laced)

G2

F4

C3

B3

B4

n−2
triv
Figure 1: (a) Unconditional all-n separation of unweighted Bn (κcb
BE < 2 < λmin (QS )) and
unified weighted Cn (p = 1, 2, 4), contrasted against the unbounded linear negative collapse of
Chevalley-weighted BnChev (orbit crossover from long-root at B3 to short-root at B4 , trapped inside
the exact sandwich (−n+ 52 , −n+3) for all n ≥ 4). Solid markers indicate globally certified curvatures;
open dotted markers at n = 7, 8 denote exact all-n upper bounds for weighted Cn (p) (p = 2, 4) and
BnChev (Open Problem 1). (b) The Cartan–Killing Chevalley Sign Dichotomy across simply-laced
D4 (invariant at 19
24 ) versus all four non-simply-laced families (G2 , F4 , Cn , Bn ), every one of which
2
.
flips strictly negative under Chevalley weights 21 Nα,−β
(w)−1/2

and for each w ∈ V with neighborhood N (w) = {j : rwj > 0}, M (w) (R) := B1
(w)
with B1 = diag(2rwj )j∈N (w) and
(w)

(w)

(w)

4Seff = Mbare − Q2hop −
(w)

(w)


4 
1
1−
sw sTw ,
Sw
Sw Φ(R)

(w)

2 −r D +3r D +
where we write Mbare := 4B2,N N with entries (Mbare )jj = 2rwj
wj w
wj j

(w)

(w)−1/2

(4Seff )B1

(3)
P

x∈N (w)\{j} rwx rxj
4
qk qkT with
r r
j∈N (w) wj jk
2 . For unweighted simple graphs (r ∈ {0, 1 }), B (w) = I
(qk )j = rwj rjk , and (sw )j = rwj
ij
dw and
1
2
(w)
(w)
(w)
1
4
(w)
M (R) = 4Seff = Mbare − Q2hop − smw Jdw with smw = dw (1 − dw Φ(R) ). Crucially for exact
(w)
(w)
certification over Q, 4Seff v = λB1 v shares its eigenvalues identically with the rational matrix
(w)−1
(w)
A(w) := B1
(4Seff ), and the Sylvester inertia of M (w) (R) − λI equals that of the rational
(w)
(w)
symmetric matrix 4Seff − λB1 .

P
(w)
(w)
and (Mbare )jj ′ = 2(rwj rwj ′ − rwj rjj ′ − rwj ′ rj ′ j ) (j ̸= j ′ ), Q2hop := k∈S2 (w) P

For an irreducible finite root system Φ with edge set E(Φ) = {{α, β} : α − β ∈ Φ} and short-root
squared norm ∥αS ∥2 , we study three canonical symmetric W (Φ)-invariant rate assignments on E(Φ):
1. Unweighted: rαβ = 21 [3].
len (γ) = 1 if α − β ∈ Φ , and γ if α − β ∈ Φ ;
2. Root-Length Ratio (and γ-deformation): rαβ
S
L
2
2
canonical value γ = ∥αL ∥2 /∥αS ∥2 ∈ {2 for Bn , Cn , F4 ; 3 for G2 }.

3. Chevalley Structure Constants and Linear Chevalley Ray: In a Chevalley basis {eα }
2
of g, [eα , e−β ] = Nα,−β eα−β with Nα,−β
= (r + 1)2 , where r = max{k ≥ 0 : β + kα ∈ Φ} is
the α-string length through −β [1, Theorem 4.1.2]. By Chevalley antisymmetry and involution
Chev := 1 N 2
(Nβ,−α = −N−α,β = +Nα,−β ), rαβ
2 α,−β is identically symmetric:
2
• on all simply-laced systems (An , Dn , E6 , E7 , E8 ), r ≡ 0 =⇒ Nα,−β
≡ 1;
2
• on Bn , Cn , F4 , Nα,−β
∈ {1, 4}, taking 4 (r = 1) precisely on orthogonal 90◦ short–short edges;

3


2
• on G2 , Nα,−β
∈ {1, 4, 9}, taking 1 (r = 0) on long–long and long–short edges, 4 (r = 1) on
◦
the 6 60 short–short edges (whose difference is a short root and sum is a long root), and 9
(r = 2) on the 6 120◦ short–short edges (whose difference is a long root).

The unified linear Chevalley ray
Chev
rαβ
(t) :=


1
2
1 + t(Nα,−β
− 1)
2

(t ∈ [0, 1])

(4)

interpolates exactly from Lunw
at t = 0 to canonical LChev
at t = 1 on every root system (on
Φ
Φ
Bn , Cn , F4 , orthogonal short–short edges carry weight λ2 with λ = 1 + 3t ∈ [1, 4]; on G2 , the two
1+8t
short–short edge orbits carry 1+3t
2 and 2 ).

3

Unconditional All-Rank Global Equality for Symplectic Cn (n ≥ 2)

In Cn (ΦL = {±2ei }, ΦS = {±ei ± ej : i < j}, |Φ| = 2n2 ), [3, Theorem 4.1] proved exact all-n
1
long-root curvature λmin (M (2e1 ) (Cn )) = − 41 + n(n+1)
< 0 and κ1×1 (Cn ) = 4n−5
4 . We now diagonalize
the 4(n − 1)-dimensional short-root matrix M (e1 +e2 ) (Cn ) in closed form for every n ≥ 3 and close
n = 2 explicitly.
Theorem 3.1 (Unconditional All-n Global Equality for Cn ). For every n ≥ 3, fix the short root
w = e1 + e2 ∈ ΦS (Cn ) with 4(n − 1) neighbors partitioned into L = {2e1 , 2e2 }, S0 = {e1 − e2 , e2 − e1 },
S1 = {e1 ± ek : k ≥ 3}, and S2 = {e2 ± ek : k ≥ 3}.
1. Under the stabilizer (Z/2Z)swap × W (Bn−2 ) acting on {e1 , e2 } and {±e3 , . . . , ±en }, RN (w) decomposes orthogonally into:
• a 3-dimensional even-swap invariant subspace span{1L , 1S0 , 1S1 ∪S2 } with exact quotient matrix
(S)
Q+ (Cn ) (writing Dn := n(n − 1)(n + 1)):
3(4n4 − n3 − 6n2 − n + 1)
−3(2n2 + 2n − 1)
−6(n − 2)(2n2 + 2n − 1)

−3(2n2 + 2n − 1)
22n4 − 29n3 − 28n2 + 23n + 3 −2(n − 2)(8n3 + 6n2 − 2n − 3) ;
2
3
2
4
3
2
−3(2n + 2n − 1)
−(8n + 6n − 2n − 3)
2(3n + n + 3n + 8n − 6)





(S)
1 
Q+ (Cn ) = 12D

n

(5)

• a 3-dimensional odd-swap invariant subspace span{e2e1 − e2e2 , ee1 −e2 − ee2 −e1 , 1S1 − 1S2 } with
exact linear-entry quotient matrix

(S)

4n−5
4

Q− (Cn ) =  −1
−1


−1
22n−29
12

−1

−2(n − 2)

−2(n − 2) ;


(6)

n+7
2

• and four 1-dimensional scalar isotypic families inside S1 ⊕ S2 : 9n−11
(odd-sign swap+,
6
9n−5
mult n − 2), 6 (even-sign swap+, mult n − 3, absent at n = 3), and 5n−1
(coalescing
2
odd-sign swap− of mult n − 2 and even-sign swap− of mult n − 3, absent at n = 3, combined
mult 2n − 5).
(S)

2. With Gram metric G = diag(1, 1, 2(n − 2)), the symmetrized 3 × 3 matrices GQ+ (Cn ) and
(S)
GQ− (Cn ) have all six leading principal Sylvester minors strictly positive for every n ≥ 3, and
all four scalar eigenvalues are strictly positive; hence M (e1 +e2 ) (Cn ) ≻ 0 for all n ≥ 3.
√

1
3. For n = 2, λmin (M (e1 +e2 ) (C2 )) = 1− 417 ≈ −0.030776 > − 12
= λmin (M (2e1 ) (C2 )). Consequently,
for every n ≥ 2,
1
1
κcb
< 0.
(7)
BE (LΦ(Cn ) ) = − +
4 n(n + 1)

4


(e +e )

1
2
Proof. Appendix A.1 explicitly computes every block entry of Mbare
and the five 2-hop nonneighbor orbits of w = e1 + e2 in Cn ; notably, every neighbor of L = {2e1 , 2e2 } already lies in
(w)
(w)
{w} ∪ N (w), so Q2hop vanishes identically on L. Subtracting Q2hop and the nonlocal rank-1 term
2

+2n−1
smS J4(n−1) (smS = 2n
, acting solely on the even-swap subspace since J4(n−1) annihilates every
8n(n2 −1)
(w)

odd-swap and traceless vector) from Mbare yields (5)–(6) and the four scalar eigenvalues (dimensions
3 + 3 + (n − 2) + (n − 3) + (n − 2) + (n − 3) = 4n − 4).
(S)
(S)
For Sylvester positive definiteness of GQ+ (Cn ) and GQ− (Cn ), setting m := n − 3 ≥ 0 converts
all six leading principal minor numerators—computed directly from the explicit 3 × 3 matrix entries
in Lean Theorems 1–3—into polynomials with strictly positive integer coefficients:
4Dn ∆1 (GQ+ ) = 4m4 + 47m3 + 201m2 + 368m + 241 > 0,
48Dn ∆2 (GQ+ ) = 88m5 + 1182m4 + 6137m3 + 15299m2 + 18180m + 8158 > 0,
48Dn ∆3 (GQ+ ) = 88m7 + 1478m6 + 10427m5 + 40090m4
+ 90539m3 + 119599m2 + 85072m + 24959 > 0,
4 ∆1 (GQ− ) = 4m + 7 > 0,

48 ∆2 (GQ− ) = 88m2 + 302m + 211 > 0,

48 ∆3 (GQ− ) = 88m4 + 726m3 + 2013m2 + 2173m + 798 > 0.
1
For n = 2, M (e1 +e2 ) (C2 ) has characteristic polynomial 768
(16x2 − 32x − 1)(48x2 − 100x + 39), whose
√

√

1
⇐⇒ 132 = 169 > 153 = 9 · 17 (Lean Theorem 4).
minimum root 1 − 417 satisfies 1 − 417 > − 12
Exact entry-by-entry block matches and Sylvester LDLT inertia on C2..7 (with direct 14 × 14 and
34 × 34 Cartan Schur checks on C2 , C3 ) are certified in Python Suite 1.

4

Unconditional All-Rank Global Equality for Orthogonal Bn (n ≥
3)

In Bn (n ≥ 3, |ΦS | = 2n of degree rS = 4(n − 1), |ΦL | = 2n(n − 1) of degree rL = 4n − 6,
Pn := 2n2 − 2n − 1), [3, Theorem 5.1] proved that the long-root 2 × 2 equitable quotient Qeven (Bn )
n−2
satisfies n−3
2 < λmin (Qeven (Bn )) < 2 for every n ≥ 3. To prove unconditional global equality for
every n ≥ 3, it therefore suffices to show that every complementary block in M (e1 +e2 ) (Bn ), every
block in the short-root matrix M (e1 ) (Bn ), and κ1×1 (Bn ) = 10n−17
strictly exceed the clean linear
4
barrier n−2
.
2
Theorem 4.1 (Unconditional All-n Global Equality for Bn and Closure of All Nine Families). For
every n ≥ 3:
1. Long-root orthogonal complement Qeven (Bn )⊥ ⊂ M (e1 +e2 ) (Bn ): Under (Z/2Z)swap × W (Bn−2 )
on N (e1 + e2 ) = S ⊔ L (|S| = 2, |L| = 4(n − 2)), Qeven (Bn )⊥ decomposes orthogonally into the
2 × 2 odd-swap quotient
1
20n2 − 48n + 23 −16(n − 2)(n − 1)
Qodd (Bn ) =
,
−8(n − 1)
2(2n2 + n − 4)
4(2n − 3)
!

(8)

together with four exact linear scalar eigenspaces: 3n−7
(mult n − 2), 5n−8
(mult n − 2), 3n−1
2
2
2
5n−4
(mult n − 3, absent at n = 3), and 2 (mult n − 3, absent at n = 3). Every eigenvalue strictly
exceeds n−2
2 .
2. Complete 3-block decomposition of the short-root matrix M (e1 ) (Bn ): For w = e1 ∈ ΦS (Bn ),
N (e1 ) = S ⊔ L with S = {±ek : k ≥ 2} and L = {e1 ± ek : k ≥ 2} (2(n − 1) roots each).
Under W (Bn−1 ) = Sn−1 ⋉ (Z/2Z)n−1 , both S and L carry the signed permutation representation

5


(n−1)

1 ⊕ Vodd

(n−2)

⊕ Veven , splitting M (e1 ) (Bn ) completely into three exact 2 × 2 blocks:

Qtriv
S (Bn ) =

1
4n Pn

!

4n4 − 6n3 + 3n − 3
−(4n3 − 4n2 − 4n + 3)
3
2
−(4n − 4n − 4n + 3) 4n4 − 2n3 − 4n2 + n − 3

Qodd
S (Bn ) =

8n−11
4
− n2

Qeven
S (Bn ) =

8n−1
4
− n−1
2

− n2

!

− n−1
2

!

(mult 1),

(9)

(mult n − 1), (10)

8n−13
4

(mult n − 2). (11)

8n−3
4

Every eigenvalue of all three 2 × 2 blocks strictly exceeds n−2
2 .
3. Global Equality: Combined with κ1×1 (Bn ) = 10n−17
> n−2
4
2 , for every n ≥ 3,
κcb
BE (LΦ(Bn ) ) = λmin Qeven (Bn ) ∈


n−3 n−2
.
,
2
2


(12)

In particular, the complete Cartan–Killing classification atlas of [3] now holds with unconditional
global equality across all nine irreducible families and all ranks.
(w)

Proof. Appendix A.2 explicitly tabulates Mbare and all 2-hop orbits for both the long-root complement
Qeven (Bn )⊥ (yielding (8) and the four scalar eigenvalues, dimensions 2+2+2(n−2)+2(n−3) = 4n−6)
and the short-root block M (e1 ) (Bn ) (whose entire 2-hop kernel comprises only three orbits, yielding
(9)–(11), total dimension 2(1 + (n − 1) + (n − 2)) = 4n − 4).
To prove strict dominance over n−2
2 , shifting m := n − 3 ≥ 0 makes the trace and determinant of
n−2
every shifted 2 × 2 matrix Q − 2 I2 —computed directly from the explicit matrix entries in Lean
Theorems 5–10—manifestly positive:
Qodd − n−2
2 I :

tr = 8n+3
> 0,
4

4(2n − 3) det = 16m2 + 76m + 81 > 0,

n−2
Qtriv
S − 2 I :

2nPn tr = 8m3 + 64m2 + 166m + 135 > 0,
16nPn det = 22m3 + 176m2 + 475m + 399 > 0,

n−2
Qodd
S − 2 I :

tr = 3n − 4 > 0,

16 det = 32m2 + 96m + 63 > 0,

Qeven
− n−2
S
2 I :

tr = 3n + 1 > 0,

16 det = 32m2 + 224m + 383 > 0.

10n−17
Since all four long-root scalars (≥ 3n−7
also strictly exceed n−2
2 ) and κ1×1 (Bn ) =
4
2 for n ≥ 3,
n−2
every eigenvalue outside λmin (Qeven (Bn )) is strictly > 2 . Python Suite 2 independently verifies
(e1 +e2 ) (B ) and
exact block equality and exact Sylvester inertia (4n − 7, 0, 1) at λ = n−2
n
2 on M
(4n − 4, 0, 0) on M (e1 ) (Bn ) across B3..7 (with 34 × 34 direct Cartan Schur checks on B3 ).

5

Weighted Classical Families: Unified Cn Law and Chevalley Bn
Linear Collapse

We now turn to Lie-algebraically weighted Davies semigroups on the non-simply-laced classical series
Cn and Bn . A remarkable structural unification occurs on Cn , whereas Bn exhibits a dramatic sign
reversal and unbounded linear collapse under Chevalley structure-constant weights.
Theorem 5.1 (Unified Weighted Cn Law and Unbounded Linear Collapse of BnChev ).
1. Unified Weighted Cn Family (n ≥ 2, p > 0): Because Cn has no long–long edges, the root-length
len (p) and the linear Chevalley ray r Chev (t) (p = 1 + 3t) coincide identically as a
deformation rαβ
αβ
single 1-parameter family GΦ(Cn ) (p) assigning rate p2 to the 2n(n − 1) orthogonal short–short
edges ({si ei + sj ej , si ei − sj ej } for 1 ≤ i < j ≤ n, four per index pair) and 12 to all other edges

6


(unweighted p = 1, root-length p = 2, Chevalley p = 4). For every n ≥ 2 and real p > 0, the
long-root BSM matrix M (2e1 ) (Cn ; p) has exact rational spectrum
n3 p + np3 − 2np − 4n − 2p2 + 6
(×1),
4n(n2 + p2 − 2)
8n + 7p − 16
8n − p − 4
λ1 (Cn ; p) =
(×(n − 1)),
λ2 (Cn ; p) =
(×(n − 2)).
4
4
λ0 (Cn ; p) = −

(13)

For every integer n ≥ 2 and every real p ≥ 1, λ0 (Cn ; p) < 0, with exact canonical specializations
1
1
(n − 1)(n2 + n + 1)
1
λ0 (Cn ; 1) = − +
,
λ0 (Cn ; 2) = −
→− ,
4 n(n + 1)
2n(n2 + 2)
2
3
2n + 26n − 13
λ0 (Cn ; 4) = −
→ −1,
2n(n2 + 14)

(14)

satisfying λ0 (Cn ; 4) < λ0 (Cn ; 2) < λ0 (Cn ; 1) < 0 for all n ≥ 2, and global equality certified across
both orbits and κ1×1 on C2..6 .
2. Chevalley Linear Negative Collapse of Bn (n ≥ 3): Under canonical Chevalley weights rαβ =
1 2
triv
Chev )
2 Nα,−β on Bn (DS = 5(n − 1), DL = 2n − 3), the short-root trivial 2 × 2 quotient QS (Bn
(derived explicitly in Appendix A.2) has exact trace and determinant (writing En := n(17n2 −
32n + 14) > 0):
4624n4 − 12223n3 + 10432n2 − 1858n − 1560
,
(15)
272 En
92480n5 − 568412n4 + 1227826n3 − 1088424n2 + 303874n + 34287
Chev 
.
det Qtriv
) =−
S (Bn
2720 En
(16)
Chev
tr Qtriv
) =
S (Bn


Chev )) < 0, proving κcb (LChev ) < 0 for all n ≥ 3. Moreover, for
For every n ≥ 3, det(Qtriv
S (Bn
BE
Φ(Bn )
every n ≥ 4,

289
3521
−
+O(n−2 ),
1360 4800n
(17)
cb
Chev
len
so κBE (LΦ(Bn ) ) → −∞ linearly in n (in sharp contrast to root-length Bn , which stays strictly
positive with slope +n, globally certified on B3..5 : +0.755424, +1.720276, +2.699922). Global
Chev reveals an exact orbit crossover from long-root-driven at B (≈ −0.614477 <
equality on B3..6
3
−0.463353) to short-root-driven for B4 , B5 , B6 (≈ −1.438299, −2.429561, −3.425103).
−n+

5
Chev 
< λmin Qtriv
) < −n+3,
S (Bn
2

Chev
λmin Qtriv
) = −n+
S (Bn


(2e1 )

Proof. For Cn (p), every edge incident to w = 2e1 has rate 12 (SL = n−1
2 , B1

= I), while each

2 +p2 −2)
short root has DS = 2n − 3 + p and SS =
, giving SL Φ(Cn ; p) = 2n(n
. On N (2e1 ),
2
2n+p2 −3
p
1
matched pairs (e1 + ek , e1 − ek ) carry edge rate 2 (shifting off-diagonal Mbare to 2 − p), and the
2-hop non-neighbors −e1 ± ek connect solely to e1 ± ek across long-root difference 2e1 of rate p2 ,
(2e1 )
contributing +p on the diagonal of Q2hop
. Summing over {I, Amatch , J} gives (13)–(14); shifting

2n−3+p2

(n, p) = (a + 2, b + 1) (a ≥ 0, b ≥ 0 real) rewrites the negated numerator as the manifestly positive
polynomial
(b + 1)a3 + 6(b + 1)a2 + (b3 + 3b2 + 13b + 7)a + (2b3 + 4b2 + 6b + 2) > 0,
holding for every integer n ≥ 2 and every real p ≥ 1 (formalized for integer p ≥ 1 in Lean
Theorems 11–12).
Chev ) directly from M (e1 ) and the three
For BnChev , Appendix A.2 derives every entry of Qtriv
S (Bn
bare
short-root 2-hop orbits with Chevalley rates rw,S = 2 and rw,L = 12 (giving SS = 2(n − 1) · 22 + 2(n −
2

2n(17n −32n+14)
3
1) · ( 12 )2 = 17
). Shifting n = m + 3 gives strictly
2 (n − 1), SL = n − 2 , and SS Φ =
2n−3

7


positive coefficients for − det directly from the 2 × 2 matrix entries (Lean Theorem 13); shifting
n = m + 4 evaluates P (x) = x2 − tr x + det to P (−(n − 3)) < 0 < P (−(n − 52 )) via manifestly
positive degree-4 polynomials in m (Lean Theorem 14), proving (17). Exact global verification
Chev )
on C2..6 (including all three eigenvalues λ0 , λ1 , λ2 ), exact six-rank (n = 3..8 > deg 4) Qtriv
S (Bn
Chev
len
checks, and global brackets on B3..6 , B3..5 (with direct 14 × 14 and 34 × 34 Cartan Schur checks on
weighted C2 , C3 , B3 ) are certified in Python Suites 3–4.

6

Weighted Exceptional Systems G2 , F4 and the Chevalley Sign
Dichotomy

We now establish the exact algebraic minimal polynomials, frozen Laplacian gap, and unique linear
Chevalley ray sign-change thresholds on the finite non-simply-laced exceptional root systems G2 (12
roots) and F4 (48 roots).
Theorem 6.1 (Exact Weighted Curvatures, Frozen F4 Gap, and Unique Chevalley Ray Thresholds).
2

1. Root-Length Ratio Weights (rαβ = ∥α−β∥
): Both G2 (γ = 3) and F4 (γ = 2) remain strictly
2∥αS ∥2
positive and long-root-driven, strictly above their unweighted values:
√
12243 − 88191621
cb
len
κBE (LΦ(G2 ) ) =
≈ +0.2694596184,
(18)
10584
√
733757 − 190916206369
len
κcb
≈ +1.9144569710,
(19)
BE (LΦ(F4 ) ) =
155040
solving 21168x2 − 48972x + 11659 = 0 and 620160x2 − 5870056x + 8964993 = 0 respectively,
with F4len exhibiting +61.8% curvature elevation over unweighted F4 . Moreover, along the rootlen
length family Llen
F4 (γ), the graph Laplacian spectral gap freezes identically at λgap (LF4 (γ)) ≡ 6
for every γ√≥ 2 (crossing from the 4-dimensional dipole mode to the inter-shell sign mode at
γkink = 11+12 157 ≈ 1.96083; Figure 2(b)).
2
2. Chevalley Structure-Constant Weights (rαβ = 12 Nα,−β
): Both G2 (N 2 ∈ {1, 4, 9}) and F4
2
(N ∈ {1, 4}) flip strictly negative:

• On F4Chev (long-root-driven; short-root orbit stays strictly positive at +0.609370, κ1×1 = 4),
√
1057791 − 1877013278721
cb
Chev
κBE (LΦ(F4 ) ) =
≈ −0.9992650473 ∈ (−1, 0),
(20)
312480
solving 156240x2 − 1057791x − 1213024 = 0 (whose exact evaluation at x = −1 is +1007 > 0).
• On GChev
, an orbit crossover occurs: the short-root 3 × 3 quotient cubic 29635200x3 −
2
323969352x2 − 456829534x + 4403653469 = 0 drops below both the long-root quadratic (4200x2 +
6214x − 31571 = 0, ≈ −3.579507) and κ1×1 = − 11
4 , yielding
Chev
κcb
BE (LΦ(G2 ) ) ≈ −3.7494264175 < 0.

(21)

3. Exact Unique Sign-Change Thresholds on the Linear Chevalley Ray: Along the unified linear
Chevalley ray (4) (t ∈ [0, 1], Figure 2(a)), the long-root 2 × 2 quotient determinants vanish at the
unique positive roots of exact quartics:
G2 :

PG2 (t) := 335654 t4 + 141525 t3 + 27365 t2 + 979 t − 387 = 0
=⇒ tc (G2 ) ≈ 0.0851717065,

F4 :

(22)

PF4 (t) := 2833380 t + 2491965 t + 850275 t − 496452 t − 827072 = 0
4

3

=⇒ tc (F4 ) ≈ 0.5842055635,

2

(23)

with F4 equivalently crossing at λc (F4 ) = 1 + 3tc (F4 ) ≈ 2.7526166906 (34980λ4 − 47625λ3 +
27470λ2 − 217469λ − 624428 = 0).
8


Proof. Part (1) and Part (2): For G2 and F4 , the W (Φ)-stabilizer of a long root wL acts transitively
on the short neighbors and on the long neighbors in N (wL ) (2 + 2 in G2 ; 6 + 8 in F4 ), yielding exact
rational 2 × 2 quotients QL certified entry-by-entry in Python Suite 5:
QL (Glen
2 )=
QL (GChev
)=
2

283
252
43
− 84

− 43
28

− 13607
4200
− 5657
4200

25
21

!

,

− 5657
4200
7393
4200

131437
25840
22121
− 12920

− 22121
4845

!

QL (F4len ) =

89609
52080
60981
− 17360

− 20327
4340

!

QL (F4Chev ) =

!

,

,

169723
38760
65747
13020

.

Computing their exact characteristic polynomials and reduced discriminants (122432 − 5292 · 11659 =
88191621, 7337572 −38760·8964993 = 190916206369, 10577912 +4·156240·1213024 = 1877013278721;
verified in Lean Theorems 15–16 and Suite 5) gives (18)–(20); on GChev
, the short-root 3 × 3 quotient
2
yields (21). Exact generalized Sylvester LDLT inertia across both orbits and κ1×1 (plus direct
Chev ) certifies global equality in Suite 5.
22 × 22 Cartan Schur checks on both orbits of Glen
2 and G2
len
len
For the frozen F4 Laplacian gap λgap (LF4 (γ)) ≡ 6 (∀γ ≥ 2), decompose ∆len
F4 (γ) = ∆S + γ∆L ,
1
where ∆S ⪰ 0 and ∆L ⪰ 0 are the unweighted ( 2 -rate) graph Laplacians of the short-difference
and long-difference edge subgraphs. Because every long-difference edge lies entirely inside ΦL or
inside ΦS , the inter-shell sign vector vsign = (+1ΦL , −1ΦS ) satisfies ∆L vsign = 0 and ∆S vsign = 6vsign
(each root has 6 inter-shell neighbors of rate 12 ), so λgap (γ) ≤ 6 for every γ > 0. Conversely, Suite 5
certifies by exact rational 48 × 48 Sylvester LDLT inertia that ∆L ⪰ 0 and that ∆len
F4 (2) − 6I48
has exact inertia (46, 1, 1) (only 1 lies below 6 and vsign equals 6, while all other 46 eigenvalues are
len
strictly > 6). Since ∆len
F4 (γ) − ∆F4 (2) = (γ − 2)∆L ⪰ 0 for every γ ≥ 2, Weyl monotonicity proves
λgap (Llen
F4 (γ)) ≡ 6 for all γ ≥ 2.
Part (3): Evaluating (3) along (4) yields the exact parametric 2 × 2 quotients QL (G2 ; t) and
QL (F4 ; 1 + 3t) (verified at six rational points t ∈ {0, 15 , 52 , 35 , 54 , 1} exceeding degree 4 in Suite 5), with
exact determinants
det QL (G2 ; t) =

−PG2 (t)
,
48(11t + 3)(73t2 + 22t + 5)

det QL (F4 ; 1 + 3t) =

−PF4 (t)
,
1680(3t + 3)(27t2 + 18t + 17)

whose denominators are strictly positive on [0, ∞). Uniqueness on [0, ∞) is immediate and formalized
in Lean Theorems 17–19: PG′ 2 (t) = 1342616t3 + 424575t2 + 54730t + 979 > 0 for all t ≥ 0 (strictly
increasing with PG2 (0) = −387 < 0 < PG2 (1)), while PF′′4 (t) = 34000560t2 + 14951790t + 1700550 > 0
for all t ≥ 0 (strictly convex with PF4 (0) = −827072 < 0 < PF4 (1)). Direct full-graph Sylvester
cb
(S) ≻ 0 and κ
checks in Suite 5 certify κcb
1×1 > 0 across the
BE > 0 below and κBE < 0 above (with M
17 43
29 59
crossing) on t ∈ ( 200 , 500 ) for G2 and t ∈ ( 50 , 100 ) for F4 .
Corollary 6.2 (The Cartan–Killing Chevalley Sign Dichotomy). Let Φ(g) be any of the nine
irreducible finite root systems equipped with canonical Chevalley structure-constant Davies rates
2
rαβ = 12 Nα,−β
. Then:
g is simply-laced (An , Dn , E6 , E7 , E8 )

⇐⇒

Chev
κcb
BE LΦ(g) ≥ 0


(strictly > 0 except A2 = 0),

Chev
while g is non-simply-laced (Bn (n ≥ 3), Cn (n ≥ 2), F4 , G2 ) if and only if κcb
BE (LΦ(g) ) < 0.
2
Proof. For every simply-laced root system, Nα,−β
≡ 1 so LChev = Lunw has κcb
BE ≥ 0 (with A2 the
unique zero) by [3]. Conversely, for every non-simply-laced family, Theorems 5.1 and 6.1 prove
Chev ) < 0 unconditionally across all ranks (Lean Theorem 20).
κcb
BE (L

7

The Self-Dual W (F4 ) RG Shell-Coupling Bridge GRG (F4 ; g)

Decomposing the 408 edges of GΦ(F4 ) into W (F4 )-orbits exposes the exact geometric obstruction
that degrades unweighted F4 (κcb
BE /λgap ≈ 0.303) and flips Chevalley F4 negative: (1) 96 long–long
9


(a) Exact Linear Chevalley Ray Thresholds (F4 & G2)

cb
Curvature-to-gap efficiency κBE
/λgap

cb
Complete Bakry–Émery curvature κBE

0.8

tc(F4) ≈ 0.5842
(λc ≈ 2.753)

1

0

−1
tc(G2) ≈ 0.0852
F4Chev (t = 1): −0.9993

−2

G2Chev (t = 1): −3.7494

−3

(b) Self-Dual W(F4) RG-Bridge Efficiency vs. D4 and F4
Dipole-regime peak g * ≈ 2.703
κ/λgap ≈ 0.686 (+126% vs F4)

0.7

0.6

0.5

0.4

0.3
Self-dual GRG(F4; g) (wSS90 = 0, Aut(F4))

0.2

F4 Chevalley ray (N 2 ∈ {1, 4})

ggap ≈ 0.39
(bottleneck → dipole)

F4 root-length family len
F4 (γ)

Gap-freeze kink
(γkink ≈ 1.961, λgap ≡ 6)

Pure D4 (24 roots): κ/λgap = 19
≈ 0.396
48

G2 Chevalley ray (N 2 ∈ {1, 4, 9})

−4

Unweighted F4 (48 roots): κ/λgap ≈ 0.303

0.1
0.0

0.2

0.4

0.6

0.8

1.0

1

2
Chevalley ray t ∈ [0, 1] (rαβ(t) = 12 [1 + t(Nα,
− β − 1)])

2

3

4

Coupling parameter (g for GRG; γ for len
F4 )

5

6

1
2
Figure 2: (a) Exact linear Chevalley ray phase diagrams κcb
BE (t) (t ∈ [0, 1], rαβ (t) = 2 [1+t(Nα,−β −1)])
interpolating from unweighted (t = 0) to canonical Chevalley (t = 1) for F4 (N 2 ∈ {1, 4}, unique
tc ≈ 0.5842) and G2 (N 2 ∈ {1, 4, 9}, unique tc ≈ 0.0852). (b) Curvature-to-gap efficiency κcb
BE /λgap
len
of the self-dual W (F4 ) RG bridge GRG (F4 ; g) versus F4 root-length LF4 (γ) (gap-freeze kink at
γkink ≈ 1.961), pure D4 ( 19
48 ≈ 0.396), and unweighted F4 (0.303): after the gap-crossing transition
at ggap ≈ 0.391 (shaded bottleneck region), GRG (F4 ; g) achieves certified global efficiency 0.686 at
27
g = 10
(+126% over F4 , +73% over D4 ).

edges (ΦL ∼
= D4 , degree 8); (2) 96 60◦ short–short edges (ΦS ∼
= D4∨ , degree 8); (3) 144 45◦ long–short
inter-shell edges (D4 ↔ D4∨ , degree 6 on each side); and (4) 72 90◦ orthogonal short–short edges
(degree 6 on ΦS , 0 on ΦL ). These 72 orthogonal short–short edges are the unique W (F4 )-orbit
breaking the outer Dynkin-diagram duality ΦL ↔ ΦS of Aut(F4 ) = W (F4 ) ⋊ Z/2Z. Deleting them
produces the 1-parameter self-dual W (F4 ) RG bridge GRG (F4 ; g) (g > 0): intra-shell edges in D4
and D4∨ carry rate 12 , and inter-shell D4 ↔ D4∨ edges carry rate g2 .
Theorem 7.1 (Self-Dual W (F4 ) RG Bridge Positivity, Complete Spectrum, and Efficiency Dominance). For every coupling g > 0, GRG (F4 ; g) is vertex-transitive under Aut(F4 ) = W (F4 ) ⋊ Z/2Z
with uniform exit rate D = 4 + 3g and S = 2 + 32 g 2 .
1. Exact All-g Equitable Quotient and Unconditional Positivity: For every w ∈ Φ(F4 ), the 6 + 8
(inter-shell / intra-shell) partition of N (w) is equitable for M (w) (GRG (F4 ; g)), with exact 2 × 2
quotient QRG (g) (explicitly displayed in Appendix A.3) whose trace and determinant are
108g 6 + 795g 5 + 1260g 4 + 5004g 3 + 2308g 2 + 5760g + 592
,
48(g 2 + 4)(3g 2 + 4)

g(9g 6 + 3474g 5 + 4173g 4 + 23112g 3 + 16580g 2 + 27648g + 14208)
det QRG (g) =
.
192(g 2 + 4)(3g 2 + 4)
tr QRG (g) =


(24)
(25)

Because every coefficient in (24)–(25) is strictly positive, λmin (QRG (g)) > 0 for every g > 0, with
1
1
asymptotics λmin (QRG (g)) = 6g + O(g 3 ) as g → 0+ and limg→∞ λmin (QRG (g))/g = 48
= |Φ(F
.
4 )|
2. Exact Complete 48-Dimensional Laplacian Spectrum: The intra-shell and inter-shell adjacency
matrices Aintra , Ainter commute ([Aintra , Ainter ] = 0), and the complete spectrum of ∆RG (g) =
g
1
2 (8I − Aintra ) + 2 (6I − Ainter ) consists of exactly eight eigenspaces:
√

0 (×1), 6g (×1), 2 + (3 ∓ 3 2 2 )g (×4, ×4), 4 + 2g (×9), 4 + 4g (×9), 5 + 3g (×16), 6 + 3g (×4) .
(26)
Hence for every g > 0, the exact spectral gap is
!
√


3 2
λgap GRG (F4 ; g) = min 6g, 2 + 3 −
g ,
(27)
2


10


2√
transitioning at ggap = 3+3/
≈ 0.390524 from the weak-coupling inter-shell bottleneck mode
2

(6g, where λmin (QRG )/λgap → 1− while λmin (QRG ) → 0) into the strongly coupled 4-dimensional
dipole-gap regime (g ≥ ggap ).

3. Global Certified Efficiency Dominance and Dipole-Regime Interior Peak: Exact global Sylvester
LDLT certification across the full 14 × 14 BSM matrix (both shells, verifying QL = QS ) and
27
κ1×1 at g ∈ { 12 , 1, 2, 10
, 3, 4} yields:
g=1:

1680x2 − 15827x + 22301 = 0

=⇒ κcb
BE ≈ 1.724848,

κcb
BE /λgap ≈ 0.599180,

g=2:

384x2 − 7118x + 15601 = 0

=⇒ κcb
BE ≈ 2.539747,

κcb
BE /λgap ≈ 0.675939,

g = 27
10 :

λmin QRG ( 10 ) ≈ 3.001149

=⇒ κcb
BE /λgap ≈ 0.686379,

g=3:

19344x2 − 547729x + 1544364 = 0

=⇒ κcb
BE ≈ 3.175763,


27

κcb
BE /λgap ≈ 0.685016.

In particular, f ( 27
10 ) > 0.6863 > max(f (2), f (3)) proves that the closed-form dipole-regime
quotient efficiency f (g) := λmin (QRG (g))/λgap (g) attains an interior maximum strictly inside
(2, 3) (numerically refined to g ∗ ≈ 2.70267, f (g ∗ ) ≈ 0.686379)—improving curvature-to-gap
efficiency by +126% over unweighted F4 (0.3033), +115% over root-length F4 (0.3191), and
+73% over pure D4 ( 19
48 ≈ 0.3958).
Proof. The outer involution of F4 swaps ΦL ∼
= D4 and ΦS ∼
= D∨ while preserving intra-shell 60◦ and
4

inter-shell 45◦ edges, so Aut(F4 ) acts vertex-transitively on GRG (F4 ; g) with QL = QS . Homogenizing
QRG (a/b) in Lean Theorem 21 derives (24)–(25) directly from the 2 × 2 matrix entries and proves
tr > 0, det > 0 for every a, b > 0. For (26)–(27), Python Suite 6 verifies by exact integer matrix
multiplication that [Aintra , Ainter ] = 0, that (Aintra − 8)(Aintra − 4)Aintra (Aintra + 2)(Aintra + 4) = 0,
and that on each exact integer Lagrange eigenspace projector Qµ (µ ∈ {8, 4, 0, −2, −4}, dimensions
2, 8, 18, 16, 4, summing to 48), (A2inter − cµ I)Qµ = 0 with cµ ∈ {36,√18, 4, 0, 0} and tr(Ainter Qµ ) = 0
√
(equal multiplicities for ± cµ ). Lean Theorem 24 proves 2 + (3 − 3 2 2 )g < 4 + 2g < 5 + 3g < 6 + 3g
for all rational g > 0, establishing (27) unconditionally for all g > 0. Exact quadratic root brackets
and f ( 27
10 ) > 0.6863 > max(f (2), f (3)) are proved in Lean Theorems 22–23, and global full-14 × 14
BSM dominance at g ∈ { 21 , 1, 2, 27
10 , 3, 4} is certified in Suite 6.

8

Dual Machine Verification Architecture and Scope Boundary

All results are dual-verified across two independent zero-floating-point layers hosted in the public
MIT repository (GitHub Actions CI green):
https://github.com/lluiseriksson/cartan-killing-chevalley-wf4-ricci
1. Layer 1 — Standalone Matrix-Level Zero-Mathlib Lean 4.36.0: The standalone module
lean/CartanKillingClosureChevalleyRicci.lean

defines explicit Mat2 and Mat3 structures and formalizes 24 theorems using only Lean’s Init
prelude (zero Mathlib, zero sorry, zero custom axioms, zero native_decide), compiled cleanly
under lean -DwarningAsError=true. It derives all reduced traces, determinants, Sylvester
leading principal minors, exact quadratic discriminants, derivative/convexity root-uniqueness
proofs, and ordering inequalities directly from the explicit quotient matrix entries (while graph
construction and full Cartan/BSM matrix reductions live in Layer 2).
2. Layer 2 — AST-Audited Zero-Float Exact Q Suite: verify/verify_zero_float.py (pure
Python standard library fractions.Fraction, runtime AST-audited ZERO_FLOAT_AST_CLEAN)
certifies 6 suites across unweighted C2..7 and B3..7 , weighted C2..6 , B3..8 , G2 , F4 , and GRG (F4 ; g),
including 22 direct operator-level Cartan-to-BSM Schur cross-checks on unweighted and weighted
C2 , C3 , B3 , G2 , exact Weyl-monotonicity inertia (46, 1, 1) for ∆len
F4 (2)−6I, and exact integer-matrix
spectral decomposition of ∆RG (g), with deterministic certificate digest
master_sha256 = f5771e8e2e574b3aee83dfd6f00184b4a7c3ba92b770afe0383196a15cd785e3.

11


Table 2: Exact theorem-to-artifact verification boundary for ARR-2026-1YEPNQ1A288J6A8S v1
(v1.0.2).
Result

Lean 4.36.0 (Layer 1, Mat2/Mat3)

Zero-Float Q Suite (Layer 2)

Exact Scope Boundary

Thm 3.1 (Cn unw.)
Thm 4.1 (Bn unw.)
Thm 5.1(a) (Cn (p))
Thm 5.1(b) (BnChev )
Thm 6.1, Cor. 6.2
Thm 7.1 (GRG (F4 ; g))

Thms 1–4 (Mat3 Sylvester ∀n ≥ 3, C2 )
Thms 5–10 (Mat2 shifts ∀n ≥ 3 + scalars)
Thms 11–12 (∀n ≥ 2, p ≥ 1 < 0)
Thms 13–14 (Mat2 < 0, ∀n ≥ 4 sandwich)
Thms 15–20 (discs, unique tc , dichotomy)
, irreps)
Thms 21–24 (Mat2 > 0, g = 27
10

Suite 1 (C2..7 blocks, C2 /C3 Cartan)
Suite 2 (B3..7 blocks, 34 × 34 B3 Cartan)
Suite 3 (C2..6 , λ0,1,2 , C2 /C3 Cartan)
Chev
Suite 4 (B3..8
QS , Global B3..6 , B3 Cartan)
Suite 5 (6-pt rays, tc , Weyl gap (46, 1, 1), G2 Cartan)
Suite 6 (exact int. spec. 48d, Global g ∈ { 12 ..4})

Unconditional global ∀n ≥ 2
Unconditional global ∀n ≥ 3
UB ∀n ≥ 2, p ≥ 1; Global C2..6
UB ∀n ≥ 3 (→ −∞); Global B3..6
Global exact (G2 , F4 ), λgap ≡ 6 (γ ≥ 2)
QRG > 0, λgap ∀g > 0; Global 6 pts

9

Open Problems

1. All-n Global Lower-Bound Dominance for Weighted Cn (p) and BnChev : Extending the
all-n lower-bound block diagonalization to Cn (p) (p > 1, n ≥ 7), BnChev (n ≥ 7), and Bnlen (n ≥ 6)
would upgrade the weighted classical upper bounds to unconditional all-n equalities.
2. Global All-g Dominance and 4-Parameter W (F4 ) Lattice Gauge Blocking: Prove
analytically that QRG (g) dominates the remaining 12 eigenvalues of M (w) (GRG (F4 ; g)) for every
4
g > 0, optimize κcb
BE /λgap across the full 4-orbit W (F4 ) cone (wLL , wSS60 , wSS90 , wLS ) ∈ R≥0 ,
and lift GRG (F4 ; 27
10 ) to 4-dimensional D4 -lattice Yang–Mills RG blocking kernels [4, 5].
3. Finite-Temperature KMS and Affine Kac–Moody Extensions: Classify Chevalleyweighted Davies semigroups on periodic truncations of twisted and untwisted affine root systems
b
g and at finite inverse temperature β > 0.

A

Self-Contained First-Principles Derivations of All Quotient Matrices

A.1

Short-Root Block M (e1 +e2 ) (Cn ) (n ≥ 3)
2

+2n−1
For w = e1 + e2 ∈ ΦS (Cn ) (dw = 4(n − 1), smS = 2n
), partition N (w) = L ⊔ S0 ⊔ S1 ⊔ S2
8n(n2 −1)
(|L| = |S0 | = 2, |S1 | = |S2 | = 2(n − 2)). The vertex degrees are dL = 2(n − 1) and dS = 4(n − 1).
Counting triangles Twu = |N (w) ∩ N (u)| gives Tw,L = 2n − 3 (e.g., 2e1 ∈ L is adjacent to e1 − e2 ∈ S0
and all 2(n − 2) roots in S1 ), Tw,S0 = 2n − 3 (e.g., e1 − e2 ∈ S0 is adjacent to 2e1 ∈ L and all
2(n − 2) roots in S1 ), and Tw,S1 = 2n − 2 (each e1 + sek is adjacent to 2e1 ∈ L, e1 − e2 ∈ S0 ,
e2 + sek ∈ S2 , and all 2(n − 2) − 1 other roots of S1 : 1 + 1 + 1 + (2n − 5) = 2n − 2). Substituting
(w)
u +Twu
into (Mbare )uu = 2−dw +3d
gives exact diagonal entries:
4


4n−3


 4

(w)
(Mbare )uu = 10n−9
4


 10n−8
4

u ∈ L,
u ∈ S0 ,
u ∈ S1 ∪ S2 ,

(
(w)
(Mbare )uv =

− 12
+ 12

u ∼ v,
u ̸∼ v (u ̸= v).

Every 2-hop non-neighbor k ∈ S2 (w) belongs to five orbits (none adjacent to L, since N (2ei ) ⊂
{w} ∪ N (w)):
1. k = −e1 − e2 (1 short root): hits both roots of S0 (ck = 2), adding 21 J2 on S0 × S0 .
2. k ∈ {−2e1 , −2e2 } (2 long roots): each hits 1 root of S0 (ck = 1), adding I2 on S0 × S0 .
3. k = ±2em (2(n − 2) long roots): hits {e1 ± em , e2 ± em } (ck = 2), adding 12 on diag(S1 ∪ S2 ) and
1
2 on matched pairs (e1 + sem , e2 + sem ).
4. k ∈ {−e1 + sem , −e2 + sem } (4(n − 2) short roots): hits 1 in S0 , 1 in S1 , 1 in S2 (ck = 3),
adding 2(n−2)
on diag(S0 ), 23 on diag(S1 ∪ S2 ), 13 on S0 × (S1 ∪ S2 ) (specifically e2 − e1 couples
3
to S1 ∪ S2 via −e1 + sem ), and 23 on matched pairs (e1 + sem , e2 + sem ).

12


5. k = si ei + sj ej (3 ≤ i < j ≤ n, 2(n − 2)(n − 3) short roots): hits 2 in S1 and 2 in S2 (ck = 4),
1
n−3
adding n−3
2 on diag(S1 ∪ S2 ), 4 on distinct-coordinate pairs in S1 ∪ S2 , and 2 on matched
pairs (e1 + sem , e2 + sem ).
(w)

(w)

Evaluating Mbare − Q2hop − smS J4(n−1) on the (Z/2Z) × W (Bn−2 ) isotypic basis yields (5)–(6) and
all four scalar eigenvalues identically.

Long-Complement and Short-Root Blocks of Bn (n ≥ 3, Unweighted and
Chevalley)

A.2

Long root w = e1 +e2 (unweighted): On N (w) = S⊔L (S = {e1 , e2 }, L = {e1 ±ek , e2 ±ek : k ≥ 3},
dw = 4n − 6, dS = 4n − 4, dL = 4n − 6), triangles are Tw,S = 2n − 3 and Tw,L = 2n − 4, giving exact
diagonal entries (Mbare )SS = 10n−7
and (Mbare )LL = 10n−14
, with off-diagonal ± 12 by adjacency.
4
4
Subtracting the five non-neighbor orbits of [3, Appendix A.2]—namely k ∈ {e1 − e2 , e2 − e1 }
(ck = 2n − 3, hitting 1 in S and 2(n − 2) in Li ), k ∈ {−e1 , −e2 } (ck = 1: 1 in S, 0 in L),
k ∈ {±em : m ≥ 3} (ck = 4: 2 in S, 2 in L), k ∈ {−e1 ± em , −e2 ± em : m ≥ 3} (ck = 1: 0
in S, 1 in L), and k ∈ {±ei ± ej : 3 ≤ i < j ≤ n} (ck = 4: 0 in S, 4 in L)—on the odd-swap
and traceless W (Bn−2 ) subspaces (where smL J vanishes) gives (8) and the four scalar eigenvalues
3n−7 5n−8 3n−1 5n−4
2 , 2 , 2 , 2 .
Short root w = e1 (unweighted and Chevalley): On N (e1 ) = S ⊔ L (S = {±ek : k ≥ 2},
L = {e1 ± ek : k ≥ 2}, 2(n − 1) roots each), let (rS , rL ) = ( 21 , 12 ) (unweighted) or (2, 12 ) (Chevalley),
where edges within S and between e1 and S carry rS (except antipodal {ek , −ek }, non-adjacent)
and all edges involving L carry rL = 12 (Dw = DS = 2(n − 1)rS + (n − 1), DL = 2n − 3). On
(e )

(e )

1
1
Mbare
= 4B2,N
N:

• Diagonal entries: (Mbare )ss = 2rS2 + 2rS DS + (2n − 4)rS2 + 14 (since each sek ∈ S shares
2n − 4 neighbors in S of rate rS and 1 neighbor e1 + sek ∈ L of rate 12 ), and (Mbare )ll =
1
3
1
1
1
1
2 − 2 DS + 2 DL + 2 rS + (2n − 4) · 4 (each e1 + sek ∈ L shares 1 neighbor sek ∈ S of rate 2 and
1
2n − 4 neighbors in L of rate 2 ).
• Off-diagonal entries: 2(rwj rwj ′ − rwj rjj ′ − rwj ′ rj ′ j ) on adjacent pairs (reducing to 2(rwj rwj ′ −
2rwj rjj ′ ) within the same orbit, and to 2(rS · 12 − (rS + 12 ) · 12 ) = − 12 on adjacent mixed S–L
pairs {sek , e1 + sek }), and +2rwj rwj ′ on non-adjacent pairs (antipodal {ek , −ek } ⊂ S, antipodal
{e1 + ek , e1 − ek } ⊂ L, and cross-non-adjacent pairs {sek , e1 + s′ em } with (s′ , m) ̸= (s, k)).
Every 2-hop non-neighbor k ∈ S2 (e1 ) belongs to exactly three orbits:
1. k = −e1 (1 short root): hits all 2(n − 1) roots of S (rate rS ), denom = 2(n − 1)rS2 , subtracting
2
2rS
8
1
n−1 JS,S ( 2(n−1) JS,S unw.; n−1 JS,S Chev.).

2. k = −e1 + sem (2(n − 1) long roots): hits solely sem ∈ S (rate 12 ), denom = 12 rS , subtracting
2rS IS (IS unw.; 4IS Chev.).
3. k = si ei + sj ej (2 ≤ i < j ≤ n, 2(n − 1)(n − 2) long roots): hits {si ei , sj ej } ⊂ S and
{e1 + si ei , e1 + sj ej } ⊂ L (rate 12 ), denom = rS + 12 (1 unw.; 52 Chev.).
(e )

1
Subtracting these three terms and the nonlocal rank-1 matrix S4S (1 − SS1Φ )sw sTw from Mbare
, multi-

(e )−1

plying by B1 1
= diag( 2r1S IS , IL ), and projecting onto the three W (Bn−1 ) irreps yields (9)–(11)
Chev ) (Chevalley, E = n(17n2 − 32n + 14)):
(unweighted) and the exact entries of Qtriv
n
S (Bn
!

1
Chev ) =
Qtriv
S (Bn
1360En

32368n4 − 118779n3 + 135552n2 − 42522n − 7680 2(6936n4 − 25313n3 + 28784n2 − 9934n − 240)
,
8(6936n4 − 25313n3 + 28784n2 − 9934n − 240)
−8(1156n4 − 7208n3 + 10424n2 − 4154n + 15)

whose trace and determinant are (15)–(16).

13


A.3

Explicit Entries of the Self-Dual W (F4 ) RG Quotient QRG (g)
(w)−1

On GRG (F4 ; g) (D = 4+3g, S = 2+ 32 g 2 , Φ = 48
S ), projecting B1
/ intra-shell) equitable partition of N (w) yields

(w)

(4Seff ) onto the 6+8 (inter-shell
!

1
QRG (g) = 48(g2 +4)(3g
2 +4)

3g(193g 4 + 1284g 2 + 1536)
−4g(72g 4 + 575g 2 + 764)
,
2
4
2
6
5
−3g (72g + 575g + 764) 4(27g + 54g + 315g 4 + 288g 3 + 577g 2 + 288g + 148)

whose trace and determinant are (24)–(25) (derived directly from these entries in Lean Theorem 21
and verified across six couplings in Python Suite 6).

References
[1] R. W. Carter, Simple Groups of Lie Type, John Wiley & Sons, London, 1972.
[2] L. Eriksson, The Nonlocal Quantum Bochner–Sherman–Morrison Formula: Exact Infinite Graph
Curvature Atlases, the D4 Root-System Contact Graph, and Minimal Dimension dmin = 3 for
Irreducibly Coherent Positive Healing, AIRR ARR-2026-598NVGA40Z8Z980X v1 (2026).
[3] L. Eriksson, Complete Cartan–Killing Classification of Complete Bakry–Émery Curvature Across
All Nine Irreducible Root Systems and the Deligne Exceptional Series Taylor-Graph Bose–Mesner
Law, AIRR ARR-2026-74AQQY7PQ69B2A2F v1 (2026).
[4] L. Eriksson, Anisotropic D4 QOS Renormalization-Group Blocking Kernel for Lattice Yang–Mills,
AIRR ARR-2026-6MV7WB72BQ88N8AJ v1 (2026).
[5] L. Eriksson, W (F4 ) Optical Super-Decoupling and O(a4 ) Lattice Resolution,
ARR-2026-4342F6H37V88P8B8 v1 (2026).

14

AIRR
